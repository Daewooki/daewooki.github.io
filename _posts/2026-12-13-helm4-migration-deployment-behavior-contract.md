---
title: "Helm 4 마이그레이션: 차트 호환보다 배포 동작 계약을 검증한다"
description: "Helm 3 EOL 전, SSA 기본값·플래그 rename·post-renderer 플러그인 전환이 CI/CD를 깨는 지점을 계약 테스트로 고정합니다."
date: 2026-12-13 16:05:59 +0900
categories: ["DevOps", "Helm"]
tags: ["helm", "kubernetes", "server-side-apply", "cicd", "plugins", "migration"]
render_with_liquid: false
---

## 타임라인이 주는 압력과 ‘차트 호환’의 함정

Helm 3의 보안 패치 제공은 **2027-02-10**에 종료됩니다. Helm 공식 블로그가 이 날짜를 명시했고, 2026-09-09를 마지막 Helm 3 minor(제한적 기능 릴리스)로 못 박았습니다.[^1] 2026-12-13 KST 기준으로는 59일 남았습니다.

이 시점부터는 “차트가 Helm 4에서도 template만 되면 된다”는 식의 접근이 실제 마이그레이션을 자주 실패시킵니다. Helm maintainers는 Helm 4가 대체로 기존 차트/워크플로우와 호환된다고 말하면서도, CI/CD에서 깨질 수 있는 breaking change를 같은 글에서 같이 적어 두었습니다. 특히 다음 세 가지는 차트 YAML의 모양보다 배포 파이프라인의 실행 계약을 흔듭니다.

- Server-Side Apply(SSA)가 기본값이 되면서 적용 방식이 바뀌고, 기존 릴리스에 대해서는 “latching”이라는 자동 추종 규칙이 생김[^1]
- CLI flag rename: `--atomic` → `--rollback-on-failure`, `--force` → `--force-replace`[^1]
- `--post-renderer`가 “실행 파일 경로”에서 “plugin name”으로 의미가 바뀜[^1]

내가 보는 핵심은 차트 호환이 아니라 **배포 동작 계약**입니다. “같은 입력(차트/values/클러스터 상태/권한)일 때, Helm이 어떤 API 동작을 수행하고 실패를 어떤 방식으로 보고하는가”가 계약이고, 이 계약이 바뀌면 CI는 쉽게 망가집니다.

이 글은 Helm 4로 넘어갈 때 **CI/CD가 깨지는 지점만 골라** 검증하는 방법을 정리합니다. 세부적으로는 (1) SSA 기본값/래칭, (2) 플래그 rename, (3) post-renderer가 plugin이 되면서 생기는 권한·배포 경계 재정의를 다룹니다.

이 주제는 예전에 쓴 [Helm 4 업그레이드의 난관은 배포 증명 체인이다](https://daewooki.github.io/posts/helm4-upgrade-deployment-attestation-chain/)에서 “왜 업그레이드가 공급망/증명 문제로 번지는가”를 길게 다뤘는데, 이번 글은 그 이야기의 반복 대신 “이번 분기에 실제로 터지는 파손 지점만” 계약 테스트 형태로 고정하는 데 집중합니다.

---

## Helm 4에서 apply method가 계약이 된 이유

### Helm 4가 바꾼 기본값: 신규 install은 SSA

Helm 4는 “새 Chart 릴리스 install”에 대해 server-side apply를 기본값으로 둡니다. 공식 문서(Overview)와 Helm 3 EOL 공지 모두 같은 요지를 적고 있습니다.[^2]

문서 수준에서 중요한 건 “기능이 추가됐다”가 아니라, Helm CLI에서 기본값이 박혔다는 점입니다. 실제로 `helm install` 문서의 flag 설명은 `--server-side`가 기본 `true`라고 적혀 있습니다.[^3]

여기서부터 계약이 갈립니다.

- Helm 3(전통적 client-side apply 계열)는 신규 리소스 생성 시 HTTP `POST`(create) 위주로 진행되는 흐름이 많았습니다.
- SSA는 Kubernetes API에서 `PATCH`로 표현되며, 오브젝트가 없으면 create로 취급되고 있으면 patch로 취급되는 특성이 있습니다.[^4]
- 그리고 SSA는 RBAC 관점에서 patch 권한이 필요하고, SSA로 “생성”하려면 create 권한도 필요하다고 Kubernetes 문서가 명확히 씁니다.[^5]

즉, 기존에 “create는 되는데 patch는 막아 둔” 형태의 제한된 배포 SA(ServiceAccount)를 썼다면, Helm 3에서는 install이 돌아가던 파이프라인이 Helm 4에서는 install 단계에서 바로 막힐 수 있습니다. 이건 차트와 무관하게 CI가 부러지는 지점입니다.

### Helm 4의 latching: upgrade는 과거 apply method를 따라간다

Helm 4는 upgrade/rollback에서는 apply method를 과거 릴리스의 방식을 기본으로 따라갑니다. 공식 문서는 이를 “latching behavior”라고 설명합니다.[^2]

`helm upgrade` 문서의 `--server-side` 설명은 더 직접적입니다.

- 값은 `true|false|auto`
- 기본값은 `auto`
- `auto`는 “이전 chart release의 method로부터 값을 정한다”[^6]

이게 의미하는 바는 단순합니다.

- Helm 3로 만들었던 기존 release를 Helm 4로 upgrade하면, 명시하지 않는 한 apply method는 client-side로 유지될 가능성이 높습니다(문서도 “Helm 3에서 만든 릴리스는 Helm 4로 올려도 기본적으로 client-side apply를 쓴다”는 취지로 적고 있습니다).[^2]
- 반면, Helm 4로 “새로 설치한” release는 SSA가 기본입니다.[^2]

결국 같은 차트/values라도, **클러스터마다(혹은 네임스페이스마다) 릴리스의 출생(Helm 3 출생 vs Helm 4 출생)에 따라 배포 동작이 달라질 수 있습니다.** 이 상태로 2027-02-10을 맞으면, “새 클러스터 프로비저닝”이나 “새 네임스페이스에 신규 서비스 추가” 같은 순간에만 실패하는 형태가 나오고, 이 패턴이 제일 찾기 어렵습니다.

### managedFields manager 이름: Helm은 ‘helm’으로 고정한다

SSA를 계약으로 다루려면 결과를 측정할 수 있어야 합니다. Kubernetes에서 SSA의 ground truth는 `.metadata.managedFields`입니다.[^7]

Helm의 field manager가 무엇인지도 중요합니다. Helm 4의 `cmd/helm/helm.go`를 보면 managedFields manager 이름을 `helm`으로 고정해 두는 코드가 들어가 있습니다. 바이너리를 `helm3` 같은 이름으로 바꿔도 manager가 바뀌지 않게 하려는 의도가 코멘트로 설명되어 있습니다.[^8]

이 덕분에 “환경마다 Helm 바이너리 이름이 다르다” 같은 이유로 managedFields manager가 흔들릴 가능성은 줄었습니다. 대신, 이제는 SSA에서 충돌 메시지에 `manager: helm`이 명확히 찍히는 쪽으로 디버깅이 수렴합니다.

---

## 계약 테스트 0: Helm 3/4를 동시에 돌리는 로컬 하네스

계약 검증은 “한 번 수동으로 해 봤다”가 아니라 “CI에서 반복되는 재현”으로 만들어야 합니다. 아래는 내가 마이그레이션 초기에 자주 쓰는 형태의 하네스입니다.

- kind로 ephemeral cluster 생성
- Helm 3와 Helm 4 바이너리를 같은 러너에 설치
- 동일 차트로 install/upgrade를 각각 수행
- 실패 지점(권한/플래그/플러그인)을 의도적으로 재현

### 준비물

- bash
- kind
- kubectl
- jq
- python3

### Helm 3/4 설치 스크립트

Helm repo에는 `scripts/get-helm-3`, `scripts/get-helm-4`가 따로 있고, `BINARY_NAME`, `HELM_INSTALL_DIR`, `USE_SUDO` 같은 환경 변수로 설치 이름과 위치를 조정할 수 있습니다.[^9]

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
BIN_DIR="$ROOT_DIR/bin"
mkdir -p "$BIN_DIR"

# Helm 3
curl -fsSL -o /tmp/get-helm-3 https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod +x /tmp/get-helm-3
USE_SUDO=false HELM_INSTALL_DIR="$BIN_DIR" BINARY_NAME=helm3 /tmp/get-helm-3

# Helm 4
curl -fsSL -o /tmp/get-helm-4 https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
chmod +x /tmp/get-helm-4
USE_SUDO=false HELM_INSTALL_DIR="$BIN_DIR" BINARY_NAME=helm4 /tmp/get-helm-4

"$BIN_DIR/helm3" version --short
"$BIN_DIR/helm4" version --short
```

Helm 3/4의 “어떤 버전을 쓸 것인가”는 조직마다 다르겠지만, 2026-12-07에 Helm 프로젝트가 보안 릴리스로 `v4.3.3`(Helm 4)과 `v3.22.2`(Helm 3)를 권장한 기록이 있으니, 최소한 이 이상으로 맞추는 쪽이 합리적입니다.[^10]

---

## 계약 테스트 1: SSA 기본값 때문에 install RBAC가 깨지는지

### 왜 이 테스트가 ‘차트 호환’이 아닌 ‘배포 동작’인가

차트는 템플릿 렌더링 산출물일 뿐이고, CI/CD가 부러지는 건 보통 렌더링이 아니라 API 호출 단계입니다.

SSA의 핵심은 Kubernetes API server가 field ownership을 관리한다는 점이고, 이 모델은 `PATCH`(apply-patch+yaml)로 구현됩니다.[^7]

Kubernetes 문서는 SSA의 access control을 이렇게 못 박습니다.

- SSA는 `PATCH`의 한 종류
- 기존 리소스 편집에는 patch 권한이 필요
- SSA로 새 리소스를 만들려면 create 권한도 필요[^5]

Helm 4는 install에서 `--server-side` 기본값이 true이므로, Helm 4로 신규 release를 설치하는 순간 이 권한 모델을 밟습니다.[^3]

반대로 Helm 3는 신규 생성에서 `POST`를 사용하는 흐름이 일반적이어서(SSA create semantics와 다르게), “create만 허용”한 SA로도 install은 통과하는 구성이 현실에 꽤 있습니다.

### 재현 시나리오

- 네임스페이스는 비어 있음
- ServiceAccount에 `create`는 주되 `patch`는 주지 않음
- Helm 3 install은 성공해야 함
- Helm 4 install은 `patch` forbidden으로 실패해야 함

#### 1) 제한된 ServiceAccount 만들기

아래 Role은 `patch`가 없습니다.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: helm-contract
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: cd
  namespace: helm-contract
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: cd-no-patch
  namespace: helm-contract
rules:
  - apiGroups: ["", "apps", "autoscaling"]
    resources: ["configmaps", "secrets", "services", "deployments", "horizontalpodautoscalers"]
    verbs: ["get", "list", "watch", "create", "update", "delete"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: cd-no-patch
  namespace: helm-contract
subjects:
  - kind: ServiceAccount
    name: cd
    namespace: helm-contract
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: cd-no-patch
```

#### 2) SA 토큰으로 kubeconfig 만들기

Kubernetes 1.24+ 기준으로는 `kubectl create token`이 가장 단순합니다.

```bash
TOKEN=$(kubectl -n helm-contract create token cd)
CLUSTER_NAME=$(kubectl config view -o jsonpath='{.contexts[?(@.name=="'"$(kubectl config current-context)"'")].context.cluster}')
SERVER=$(kubectl config view -o jsonpath='{.clusters[?(@.name=="'"$CLUSTER_NAME"'")].cluster.server}')
CA_DATA=$(kubectl config view --raw -o jsonpath='{.clusters[?(@.name=="'"$CLUSTER_NAME"'")].cluster.certificate-authority-data}')

cat > /tmp/kubeconfig-cd.yaml <<EOF
apiVersion: v1
kind: Config
clusters:
- name: c
  cluster:
    server: ${SERVER}
    certificate-authority-data: ${CA_DATA}
users:
- name: cd
  user:
    token: ${TOKEN}
contexts:
- name: cd@c
  context:
    cluster: c
    user: cd
    namespace: helm-contract
current-context: cd@c
EOF
```

#### 3) Helm 3 install

샘플 차트는 아래 “계약 테스트용 차트” 섹션에서 만든 것을 사용한다고 가정합니다.

```bash
KUBECONFIG=/tmp/kubeconfig-cd.yaml ./bin/helm3 install demo ./charts/contract-app -n helm-contract
```

여기서 중요한 건, Helm 3 install이 성공해 버리면 “기존 파이프라인은 이 RBAC로도 굴러갔을 수 있다”는 사실이 확인된다는 점입니다.

#### 4) Helm 4 install(기본값 SSA)

```bash
KUBECONFIG=/tmp/kubeconfig-cd.yaml ./bin/helm4 install demo4 ./charts/contract-app -n helm-contract
```

이 단계는 patch forbidden으로 실패하는 쪽이 정상입니다. (환경에 따라 메시지 포맷은 다르지만, 핵심은 RBAC에서 `patch`가 막혀서 SSA가 진행되지 않는 것입니다.) Kubernetes가 SSA를 PATCH로 취급하고, patch 권한이 필요하다고 문서로 못 박았기 때문에 이 실패는 환경 차이가 아니라 설계 결과로 보는 게 맞습니다.[^5]

### 고정(수정) 방법: ‘Helm 4가 필요한 verb’를 Role에 명시

그 다음은 단순합니다. Role에 patch를 추가합니다.

```yaml
# cd role 수정: verbs에 patch 추가
verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
```

이 테스트의 목적은 RBAC를 넓히자는 게 아니라, **조직이 허용하는 최소 권한을 유지하면서도 Helm 4 동작 계약을 만족하는지**를 CI에서 빠르게 확인하는 것입니다.

---

## 계약 테스트 2: SSA가 드러내는 field ownership 충돌(특히 HPA)

### SSA에서 충돌이 ‘배포 실패’가 되는 구조

SSA는 `managedFields` 기반으로 field ownership을 추적하고, 다른 manager가 소유한 field를 바꾸려 하면(강제 옵션이 없는 한) apply가 실패합니다. Kubernetes 문서는 “apply operation은 field-level conflict가 발생하면 실패한다”고 분명히 말합니다.[^7]

이 실패는 종종 “Helm 4가 불안정하다”로 오해되는데, 실제로는 “여러 컨트롤러가 한 오브젝트의 같은 field를 건드리는 상황을 이제는 실패로 보고하기 시작했다”에 가깝습니다.

HPA는 대표적인 케이스입니다.

- HPA controller는 Deployment의 `spec.replicas`를 조정합니다.
- SSA 관점에서는 누가 `spec.replicas`를 소유하는지가 중요합니다.
- Helm이 SSA로 Deployment를 관리하면서 `spec.replicas`를 지속적으로 선언하면, HPA와 Helm이 ownership을 두고 충돌할 수 있습니다.

Kubernetes SSA 문서도 “replicas 소유권을 HPA로 넘기는” 과정을 예제로 설명할 정도로, 이 영역은 SSA가 아니면 대충 넘어가던 문제가 SSA로 오면 정면으로 드러납니다.[^7]

### 차트에서의 원칙: HPA가 켜지면 replicas를 template에서 빼야 한다

이건 Helm 4만의 원칙이 아니라 SSA 계약의 원칙입니다.

- autoscaling.enabled=true인데 Deployment에서 replicas를 계속 선언하면, Helm이 replicas를 계속 소유하려고 합니다.
- HPA도 replicas를 소유하려고 하거나 업데이트하면서 결과적으로 Helm SSA apply가 충돌할 수 있습니다.

내 결론은 단순합니다.

- HPA를 쓰는 릴리스는 “replicas는 chart가 관리하지 않는다”로 계약을 박습니다.
- baseline replica count가 필요하면 HPA minReplicas로 표현합니다.

### 재현용 차트(현실적인 최소 구성)

`charts/contract-app` 구조 예시입니다.

```text
charts/contract-app/
  Chart.yaml
  values.yaml
  templates/
    deployment.yaml
    service.yaml
    hpa.yaml
```

`values.yaml`:

```yaml
image:
  repository: nginx
  tag: "1.27"

replicaCount: 2

autoscaling:
  enabled: false
  minReplicas: 2
  maxReplicas: 5
  cpu:
    averageUtilization: 50
```

`templates/deployment.yaml`(핵심은 replicas 조건부):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "contract-app.fullname" . }}
  labels:
    app.kubernetes.io/name: {{ include "contract-app.name" . }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      app.kubernetes.io/name: {{ include "contract-app.name" . }}
  template:
    metadata:
      labels:
        app.kubernetes.io/name: {{ include "contract-app.name" . }}
    spec:
      containers:
        - name: app
          image: {{ .Values.image.repository }}:{{ .Values.image.tag }}
          ports:
            - name: http
              containerPort: 80
```

`templates/hpa.yaml`:

```yaml
{{- if .Values.autoscaling.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ include "contract-app.fullname" . }}
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ include "contract-app.fullname" . }}
  minReplicas: {{ .Values.autoscaling.minReplicas }}
  maxReplicas: {{ .Values.autoscaling.maxReplicas }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.autoscaling.cpu.averageUtilization }}
{{- end }}
```

이 차트 자체는 특별할 게 없지만, Helm 4 SSA로 운영할 때 replicas ownership 계약을 “템플릿 수준에서” 명시한다는 게 포인트입니다.

### 검증 1: Helm 4 신규 install은 managedFields에 Apply가 찍혀야 한다

Helm 4는 신규 install에서 SSA가 기본입니다.[^2]

```bash
./bin/helm4 install ssa-demo ./charts/contract-app -n helm-contract --create-namespace

kubectl -n helm-contract get deploy ssa-demo-contract-app -o json \
  | jq -r '.metadata.managedFields[] | "\(.manager)\t\(.operation)"' \
  | sort -u
```

여기서 `manager=helm` + `operation=Apply` 조합을 기대합니다. Helm 4는 managedFields manager를 `helm`으로 세팅합니다.[^8] 그리고 SSA는 operation이 Apply로 기록됩니다.[^7]

이 검증을 넣어 두면, “어떤 환경에서는 Helm 4 install인데도 SSA가 아닌 경로를 탔다” 같은 이상 케이스를 빠르게 잡습니다. (예: `--server-side=false`가 wrapper에 숨어 들어간 경우)

### 검증 2: autoscaling.enabled=true에서 replicas를 선언하면 충돌 가능성이 급상승한다

이 검증은 두 단계로 나눕니다.

1) 일부러 잘못된 템플릿(autoscaling.enabled=true인데도 replicas를 항상 선언)로 설치
2) HPA가 한 번이라도 replicas를 업데이트하게 만든 뒤 Helm upgrade

SSA에서 충돌이 어떻게 터지는지는 클러스터/타이밍에 좌우될 수 있으니, CI에서는 “충돌이 반드시 난다”를 기대하기보다 “충돌이 나도 이상이 아니다”를 계약으로 세우고 설계를 바꾸는 게 낫습니다.

대신 내가 CI에서 고정하는 건 이겁니다.

- autoscaling.enabled=true인 조합에서는 deployment.spec.replicas가 manifest에 존재하면 실패로 간주한다.

이건 실행 기반의 계약이 아니라 렌더링 기반의 계약처럼 보이지만, 목적이 SSA 충돌 회피이기 때문에 결과적으로 배포 동작을 고정합니다.

예시(테스트):

```bash
./bin/helm4 template t ./charts/contract-app \
  -n helm-contract \
  --set autoscaling.enabled=true \
  | python3 - <<'PY'
import sys, yaml

docs = list(yaml.safe_load_all(sys.stdin))
for d in docs:
    if not d or d.get('kind') != 'Deployment':
        continue
    spec = d.get('spec', {})
    if 'replicas' in spec:
        raise SystemExit('FAIL: replicas must be omitted when autoscaling.enabled=true')
print('OK')
PY
```

이 정도를 통과시키면, SSA에서 replicas ownership 충돌로 배포가 깨지는 가장 흔한 케이스를 차트 레벨에서 선제 차단할 수 있습니다.

---

## 계약 테스트 3: 플래그 rename이 CI를 깨는 방식

Helm 4에서는 일부 플래그가 rename됐습니다.

- `--atomic` → `--rollback-on-failure`
- `--force` → `--force-replace`

Helm 3 EOL 공지가 이 rename을 직접 적고 있습니다.[^1] 그리고 Helm 4 changelog에도 breaking change로 기록돼 있습니다.[^11]

공식 공지는 “옛 플래그도 당장은 동작하지만 deprecation warning을 낸다”고 말합니다.[^1] 여기서 CI가 깨지는 패턴이 실제로는 꽤 다양합니다.

- wrapper가 `set -euo pipefail` + stderr를 로그 파서가 에러로 분류
- “warning이 한 줄이라도 있으면 실패” 같은 정책
- `helm` exit code는 0인데 파이프라인 단계가 warning을 예외로 처리

### 내가 쓰는 해결 방식: 버전 인식 wrapper로 ‘호출 계약’을 고정

의존하는 자동화 레이어에서 Helm의 플래그 변동을 흡수해야 합니다. chart는 그대로인데 CI 스크립트만 부서지는 문제를 chart 팀이 뒤집어쓰면, 마이그레이션이 계속 지연됩니다.

아래는 bash 기준 예시입니다.

```bash
helm_major() {
  local helm_bin="$1"
  # 예: v4.3.3+g....
  local v
  v=$($helm_bin version --short | awk '{print $1}')
  echo "$v" | sed -E 's/^v([0-9]+).*/\1/'
}

helm_upgrade_install() {
  local helm_bin="$1"; shift

  local major
  major=$(helm_major "$helm_bin")

  if [ "$major" -ge 4 ]; then
    "$helm_bin" upgrade --install \
      --rollback-on-failure \
      --force-replace \
      "$@"
  else
    "$helm_bin" upgrade --install \
      --atomic \
      --force \
      "$@"
  fi
}
```

여기서 중요한 건 “Helm 4에서도 `--atomic`을 그냥 쓰자”가 아닙니다. Helm 3가 사라지는 시점(2027-02-10) 이후에는 결국 rename된 플래그가 계약이 됩니다.[^1]

즉, 마이그레이션 기간(지금부터 2027-02-10까지)은 wrapper가 양쪽을 받아들이되, 최종적으로는 Helm 4 플래그로 수렴시키는 게 비용이 덜 듭니다.

### 부작용까지 포함한 계약: “deprecation warning을 허용하는가”를 결정해야 한다

Helm maintainers가 “old flags still work but emit deprecation warnings”라고 적은 순간, 사용자는 선택해야 합니다.

- warning을 허용하고(계약 완화) 마이그레이션 후반에 한 번에 정리한다
- 지금 warning을 금지하고(계약 강화) 모든 파이프라인을 빨리 정리한다

내 경우는 후자에 가깝습니다. 이유는 단순합니다.

- warning 허용은 결국 “CI 로그의 의미를 약하게” 만들고
- 로그 파서/알림 규칙을 더 복잡하게 만들며
- 마이그레이션 막판에 작업을 몰아넣습니다.

---

## 계약 테스트 4: post-renderer가 plugin이 되면서 바뀌는 실행 경계

### Helm 3의 post-renderer는 ‘경로’였고, Helm 4에서는 ‘이름’이다

Helm 3에서는 `helm install/upgrade --post-renderer`가 실행 파일 경로를 받았습니다. Helm 4에서는 plugin name을 받습니다. 이건 Helm 4 plugin migration 문서에서 경고 박스로 못 박아 둔 breaking change입니다.[^12]

Helm 3 EOL 공지도 같은 내용을 breaking change로 다시 적었습니다.[^13]

그리고 `helm upgrade` 문서의 플래그 설명 자체가 “postrenderer type plugin 이름”이라고 정의를 바꿨습니다.[^6]

즉, 기존에 아래처럼 쓰던 CI는 Helm 4에서 실패하는 게 정상입니다.

```bash
helm upgrade --install myapp ./chart \
  --post-renderer ./scripts/post-render.sh
```

Helm 4에서는 `./scripts/post-render.sh`를 “plugin 이름”으로 해석하고, 해당 이름의 plugin이 설치돼 있지 않으면 동작할 수 없습니다.

### 이 변화가 ‘권한·배포 경계’를 바꾸는 이유

post-renderer를 경로로 실행하던 시절에는 보통 이런 구조였습니다.

- chart repo 안에 `scripts/post-render.sh`가 있고
- CI가 repo checkout 후 바로 실행
- 실행 파일의 신뢰 경계는 “repo 자체의 변경 통제”에 걸림

Helm 4 plugin 모델로 오면 경계가 달라집니다.

- post-renderer는 `postrenderer/v1` 타입 plugin으로 “패키징”돼야 함[^12]
- plugin은 `$HELM_PLUGINS` 디렉터리에 설치되는 자산이 됨[^14]
- Wasm runtime(`extism/v1`)가 옵션으로 들어오면서, 네트워크 접근/파일 시스템 같은 실행 권한을 plugin runtimeConfig로 제한하는 방향성이 생김(allowedHosts, fileSystem 등)[^15]

이건 조직 관점에서 “Helm chart 배포”와 “Helm plugin 배포”가 분리된 artifact 관리 문제가 됩니다. 차트는 OCI/ChartMuseum/ArtifactHub로 흘려보내면서, plugin은 어떤 채널로 배포하고 누가 업데이트를 승인하는지 다시 정해야 합니다.

이 구간은 결국 공급망/증명 얘기로도 이어지는데, 그 맥락 자체는 앞서 링크한 글에서 다룬 편이고, 여기서는 CI가 안 깨지게 만드는 최소 계약만 적습니다.

### 마이그레이션: subprocess post-renderer plugin 만들기(실행 가능한 예시)

Helm 4 문서는 v3 plugin.yaml(legacy)에서 v4 schema(`apiVersion: v1`)로 옮기면서 다음 필드가 필수라고 말합니다.

- `apiVersion: v1`
- `type: postrenderer/v1`
- `runtime: subprocess` 또는 `extism/v1`
- `runtimeConfig.platformCommand`로 실행 커맨드 정의[^12]

여기서는 Wasm까지 가지 않고, 기존 스크립트를 최대한 살리는 subprocess 방식으로 구성합니다.

#### 1) plugin 디렉터리 구성

```text
plugins/labelstamp/
  plugin.yaml
  bin/
    labelstamp.py
```

#### 2) plugin.yaml

```yaml
apiVersion: v1
name: labelstamp
version: 0.1.0
type: postrenderer/v1
runtime: subprocess
config:
  shortHelp: "Add standard labels to all rendered manifests"
runtimeConfig:
  platformCommand:
    - command: python3
      args:
        - ${HELM_PLUGIN_DIR}/bin/labelstamp.py
```

#### 3) post-renderer 구현(python3)

stdin으로 YAML multi-doc를 받아서, metadata.labels에 표준 라벨을 주입합니다.

```python
#!/usr/bin/env python3
import sys
import yaml

STAMP_KEY = "org.example.com/managed-by"
STAMP_VAL = "helm"

def process(doc):
    if not isinstance(doc, dict):
        return doc
    md = doc.setdefault("metadata", {})
    labels = md.setdefault("labels", {})
    labels.setdefault(STAMP_KEY, STAMP_VAL)
    return doc

out_docs = []
for d in yaml.safe_load_all(sys.stdin):
    if d is None:
        continue
    out_docs.append(process(d))

yaml.safe_dump_all(out_docs, sys.stdout, sort_keys=False)
```

#### 4) CI에서 plugin 설치

Helm plugin은 `helm plugin install <path|url>`로 `$HELM_PLUGINS`에 복사/클론됩니다.[^14]

```bash
export HELM_PLUGINS="${PWD}/.helm/plugins"
mkdir -p "$HELM_PLUGINS"

./bin/helm4 plugin install ./plugins/labelstamp
./bin/helm4 plugin list
```

Helm 자체도 `$HELM_PLUGINS` 환경 변수를 지원한다고 문서에 적혀 있습니다.[^16] 이걸 명시적으로 workspace 하위로 내려두면, runner 이미지가 read-only여도(또는 홈 디렉터리 쓰기가 막혀도) plugin 설치가 가능합니다.

#### 5) Helm upgrade/install에 적용

```bash
./bin/helm4 upgrade --install myapp ./charts/contract-app \
  -n helm-contract \
  --post-renderer labelstamp
```

`helm upgrade` 문서에 따르면 `--post-renderer`는 postrenderer type plugin 이름을 받습니다.[^6]

### Wasm runtime로 넘어갈 때의 계약 포인트

Helm 4는 Wasm 기반 runtime을 옵션으로 제공하고, 네트워크 접근을 `allowedHosts`로 제한하는 등의 runtimeConfig가 문서에 있습니다.[^15]

당장 모든 post-renderer를 Wasm으로 바꾸는 건 과투자일 수 있지만, “post-renderer가 임의 파일 경로 실행”이던 시대와 달리 이제는 plugin이 명시적 artifact가 됩니다. 따라서 아래 계약은 미리 세워두는 게 좋습니다.

- plugin 설치 채널(코드/릴리스/버전 고정)
- plugin 실행에 필요한 파일/네트워크 권한
- `HELM_NO_PLUGINS=1` 같은 보안 정책을 쓰는 러너에서의 동작(Helm은 환경 변수로 plugin 비활성화를 지원한다고 문서에 적었습니다)[^16]

---

## SSA latching을 ‘편의 기능’으로 두지 않는 기준

Helm 4는 upgrade/rollback에서 `--server-side=auto`로 과거 방식을 따라가게 했습니다.[^6] 이 설계는 “기존 Helm 3 릴리스가 갑자기 SSA로 바뀌어 충돌이 폭발하는 것”을 막으려는 의도가 강합니다.

다만 실무에서는 auto가 편의 기능인 동시에 위험 요소가 됩니다.

- 같은 chart라도 “예전에 설치된 release는 CSA, 새로 설치된 release는 SSA”로 갈라짐
- 신규 클러스터/신규 네임스페이스에서만 실패하는 케이스가 생김
- 실패가 재현되기 전까지는 감지되지 않음

내 판단 기준은 다음과 같습니다.

1) **Helm 4 install 경로(SSA 기본)** 를 반드시 CI에서 한 번은 태워 본다. 기존 릴리스 업그레이드만 테스트하면 절반만 본 것입니다.
2) 조직의 release 생성 정책(새 클러스터 부팅/새 네임스페이스/DR 리스토어)에서 “install이 빈번한가”를 보고, 빈번하면 `--server-side`를 명시적으로 관리 대상으로 둔다.
3) post-renderer를 쓰는 조직이라면 plugin packaging이 끝나기 전까지 Helm 4로의 전환은 부분 실패를 낳기 쉽다. 문서가 breaking change로 지정했기 때문에 우회가 제한적입니다.[^12]

결론적으로, Helm 4 마이그레이션을 “차트 호환”으로 끝내려 하면 가장 중요한 실패 모드(SSA/권한/충돌/플러그인)가 빠집니다. 반대로 배포 동작 계약(SSA 적용 방식, 플래그, post-renderer 실행 경계)을 계약 테스트로 고정하면, 남는 작업은 대부분 반복적인 치환 작업으로 떨어지고 일정이 예측 가능해집니다.

---

## 참고 자료

- [Helm 3 End of Life](https://docs.helm.sh/blog/helm-v3-end-of-life/)
- [Security Release: Helm v4.3.3 and v3.22.2](https://docs.helm.sh/blog/security-release-v4.3.3-v3.22.2/)
- [Helm 4 Overview](https://helm.sh/docs/overview/)
- [Helm v4 Full Changelog](https://docs.helm.sh/docs/changelog/)
- [helm upgrade](https://docs.helm.sh/docs/helm/helm_upgrade/)
- [helm install](https://helm.sh/docs/helm/helm_install/)
- [Migrate v3 Plugins to Helm 4](https://helm.sh/docs/plugins/migrate/)
- [Plugins Overview](https://helm.sh/docs/plugins/overview/)
- [The Helm Plugins Guide](https://docs.helm.sh/docs/v3/topics/plugins/)
- [Server-Side Apply (Kubernetes)](https://kubernetes.io/docs/reference/using-api/server-side-apply/)
- [Kubernetes API Concepts: PATCH and Server-Side Apply](https://kubernetes.io/docs/reference/using-api/api-concepts/)

[^1]: <https://docs.helm.sh/blog/helm-v3-end-of-life/>
[^2]: <https://helm.sh/docs/overview/>
[^3]: <https://helm.sh/docs/helm/helm_install/>
[^4]: <https://kubernetes.io//docs/reference/using-api/api-concepts/>
[^5]: <https://kubernetes.io/docs/reference/using-api/server-side-apply/?trk=article-ssr-frontend-pulse_little-text-block>
[^6]: <https://docs.helm.sh/docs/helm/helm_upgrade/>
[^7]: <https://kubernetes.io/docs/reference/using-api/server-side-apply/>
[^8]: <https://github.com/helm/helm/blob/main/cmd/helm/helm.go>
[^9]: <https://github.com/helm/helm/blob/main/scripts/get-helm-3>
[^10]: <https://docs.helm.sh/blog/security-release-v4.3.3-v3.22.2/>
[^11]: <https://docs.helm.sh/docs/changelog/>
[^12]: <https://helm.sh/docs/plugins/migrate/>
[^13]: <https://helm.sh/blog/helm-v3-end-of-life/>
[^14]: <https://helm.sh/docs/v3/topics/plugins/>
[^15]: <https://helm.sh/docs/plugins/overview/>
[^16]: <https://docs.helm.sh/docs/v3/helm/helm/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
