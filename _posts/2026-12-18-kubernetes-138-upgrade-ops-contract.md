---
title: "Kubernetes 1.38 업그레이드: 깨지는 지점을 사전 검증 계약으로 고정하기"
description: "1.38 업그레이드에서 실제로 깨지는 지점을 Conformance·OPA·회귀 테스트 계약으로 바꾸는 접근을 정리합니다."
date: 2026-12-18 08:02:03 +0900
categories: ["News", "Infrastructure"]
tags: ["kubernetes", "upgrade", "conformance", "opa", "gatekeeper", "regression-testing"]
render_with_liquid: false
---

## 2026-12-16 릴리스: 연말 메이저 업그레이드 윈도우의 의미

Kubernetes 1.38.0은 2026-12-16에 정식 릴리스됐고, 2026-12-18 KST 기준으로는 릴리스 후 2일이 지난 상태입니다. 이 타이밍이 중요한 이유는 단순합니다. 연말엔 제품 기능 변경이 줄어드는 반면, 인프라 레이어는 오히려 업그레이드 리허설에 시간을 쓰기 좋아집니다. 특히 minor 업그레이드는 “언젠가 해야 하는 일”이 아니라 “해도 되는 창”이 열려 있을 때 계약을 업데이트해 두는 게 이득입니다.

공식 릴리스 사실관계는 다음 두 문서로 고정합니다.

- 1.38.0 릴리스 날짜와 1.38 시리즈 일정: [Kubernetes 1.38 릴리스 페이지](https://kubernetes.io/releases/1.38/)[^1]
- 업그레이드에 직접 영향을 주는 변경(removed API / removed feature gate / kubectl 동작 변경 등): [Kubernetes 1.38 CHANGELOG](https://raw.githubusercontent.com/kubernetes/kubernetes/master/CHANGELOG/CHANGELOG-1.38.md)[^2]

릴리스 블로그는 하이라이트 중심이라 운영자가 업그레이드 전 체크해야 할 실패 모드를 모두 커버하지 못합니다. 그래도 “이번 릴리스에서 무엇을 Stable/GA로 잠갔는지”의 맥락을 잡기엔 유용합니다. [Kubernetes v1.38 릴리스 블로그](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/)를 같이 봅니다.[^3]

여기까지가 “무슨 일이 있었는지”입니다. 이제부터는 그 사실을 운영 계약으로 변환하는 쪽으로 접근합니다.

## 요약이 아니라 계약: 업그레이드를 테스트 산출물로 만드는 방식

minor 업그레이드를 할 때 실제로 터지는 건 대개 세 부류입니다.

1) **부팅/시작이 막히는 실패**: kubelet이 올라오지 않거나 control plane 컴포넌트가 바로 CrashLoop로 들어가서 노드가 cluster에 못 붙습니다.

2) **API/스키마가 달라져서 생성이 막히는 실패**: 지금 돌아가는 리소스는 살아있는데 drain/rollout 이후 교체 Pod가 안 만들어지면서 장애가 뒤늦게 납니다.

3) **동작은 되는데 관측/자동화가 바뀌는 실패**: kubectl/CI가 갑자기 실패하거나, metrics/alert가 폭주하거나, HPA가 평소와 다르게 반응합니다.

이 세 부류를 “사전 검증 계약”으로 고정하면, 업그레이드는 릴리스 노트 읽기에서 끝나지 않고 다음 산출물로 남습니다.

- Conformance 계약: “클러스터가 Kubernetes로서 최소 보장을 계속 충족한다”를 증명
- OPA 계약: “우리 조직이 금지하는 구성은 업그레이드 전후로 동일하게 금지된다”를 증명
- Regression 계약: “우리 핵심 워크로드의 실패 모드가 업그레이드 후에도 재현되지 않는다”를 증명

나는 패치 릴리스를 운영 계약으로 바꾸는 쪽을 먼저 습관화했고(예전 글: [Kubernetes 1.35.10 패치 릴리스: 정기 패치를 운영 계약으로 바꾸는 법](https://daewooki.github.io/posts/kubernetes-patch-release-ops-contract/)), minor 업그레이드는 그 상위호환이라고 본다. 패치는 “같은 계약을 유지한다”에 가깝고, minor는 “계약 조항이 바뀐다”에 가깝습니다.

## 1.38에서 먼저 보는 지점: 부트 차단과 설정 파서 실패

### removed feature gate는 “무시”가 아니라 “프로세스 종료”로 이어집니다

1.38에서 눈에 띄는 건 기능 자체가 사라진 게 아니라, 오랫동안 GA로 잠겨 있던 feature gate 이름들이 정리됐다는 점입니다. 릴리스 블로그에서도 “기능은 계속 남고, 스위치만 제거됐다”고 명시합니다.[^3]

이게 운영에서 왜 위험하냐면, 많은 조직이 다음 형태로 “그냥 켜둔 플래그”를 장기간 방치하기 때문입니다.

- kubelet config에 featureGates를 누적
- kube-apiserver / kube-controller-manager / kube-scheduler static pod manifest에 feature-gates를 누적
- kubeadm-config ConfigMap에 extraArgs로 누적

1.36/1.37에서 경고만 찍히던 항목이, 1.38에서 “이제 그런 gate 이름은 없다”가 되면 컴포넌트가 시작 단계에서 죽습니다.

CHANGLEOG 기준으로 확인되는 대표 항목은 다음입니다.

- `NodeSwap` feature gate 제거[^2]
- `DynamicResourceAllocation` feature gate 제거[^2]
- `ExecProbeTimeout`, `SystemdWatchdog` 제거[^2]
- `SupplementalGroupsPolicy` 제거(설정에서 제거하지 않으면 더 이상 받아들이지 않는다고 명시)[^2]

이 계열은 “업그레이드 전에 grep 한 번”으로 잡히는 것처럼 보이지만, 실제로는 grep 범위가 넓습니다. 노드마다 `/var/lib/kubelet/config.yaml`이 다를 수 있고, 관리형 서비스는 user-data/AMI에 bake된 kubelet config가 있을 수 있습니다.

여기서 계약으로 바꾸는 방법은 단순합니다.

- (정적) 모든 설정 저장소(Repo, AMI 빌드, user-data, ConfigMap, node local file)에 대해 “removed gate 문자열이 존재하면 실패”라는 lint 계약을 추가
- (동적) 업그레이드 리허설에서 kubelet이 재시작되는 순간을 일부러 만들고, 노드가 정상 Ready로 복귀하는지 검증

정적 lint는 CI에서 돌고, 동적 검증은 staging에서 돌면 됩니다.

### container runtime과 cgroup driver: “kubelet이 먼저 뜨는 노드”가 위험해집니다

1.38 Sneak Peek 문서에는 kubelet이 container runtime이 제공하는 CRI `RuntimeConfig` 기반으로 cgroup driver를 알아내는 흐름을 전제로 하고, legacy 방식이 기본적으로 비활성화된다는 내용이 들어 있습니다.[^4]

이 부분은 노드 부팅 시퀀스( systemd unit ordering, runtime socket readiness, kubelet restart policy )에 따라 실제 현장에서만 재현되는 실패가 나옵니다. Kubernetes 문서에서도 CRI `RuntimeConfig` RPC 지원을 기대한다고 설명하고, 구형 runtime은 장기적으로 문제가 된다는 경고가 이미 있습니다.[^5]

이건 “업그레이드 전에 컨트롤 플레인만 올려보고 끝” 같은 리허설로는 못 잡습니다. 노드를 실제로 reboot하는 테스트가 들어가야 합니다.

- 노드 재부팅 시 runtime이 늦게 올라오면 kubelet이 먼저 떠서 초기화에 실패
- kubelet이 ExitLoop를 돌면 노드는 NotReady로 남고, 그 노드에 있던 Pod는 eviction/재스케줄링으로 연쇄 반응

여기서 계약은 “노드 부팅 계약”입니다.

- node pool/ASG 별로 1대 이상을 골라 실제 reboot → Ready 복귀 시간 SLO 측정
- `crictl info`로 runtime이 RuntimeConfig를 지원하는지(최소한 질의가 먹히는지) 확인
- kubelet 로그에서 cgroup driver 탐지 실패/재시도/최종 실패 패턴을 수집해서 알람 조건으로 승격

나는 etcd 업그레이드 리허설을 할 때도 “복구는 문서가 아니라 리허설로만 검증된다” 쪽으로 정리했는데(예전 글: [etcd v3.7.2 운영 리허설: 업그레이드·백업·복구·이미지 전략까지](https://daewooki.github.io/posts/etcd-372-kubernetes-ops-rehearsal/)), 노드 부팅도 마찬가지로 리허설 없이는 위험합니다.

## 1.38에서 늦게 터지는 지점: API 제거와 stricter validation

### 제거된 API: metrics.k8s.io/v1alpha1, apidiscovery.k8s.io/v2beta1

1.38에서 실제로 “사라진 API 버전”이 있습니다.

- `metrics.k8s.io/v1alpha1` 타입 제거[^2]
- `apidiscovery.k8s.io/v2beta1` 타입과 Go package(`k8s.io/api/apidiscovery/v2beta1`) 제거, 그리고 `AggregatedDiscoveryRemoveBetaType` gate 제거[^2]

이건 두 방향에서 터질 수 있습니다.

1) 클러스터 외부/내부의 client가 그 API 버전을 직접 호출

- 예: 오래된 SDK/클라이언트가 `Accept`나 path를 v1alpha1로 고정
- 예: discovery 관련 코드를 자체 구현했는데 v2beta1을 import

2) “빌드는 되는데 런타임에서 discovery가 달라져서” 간접적으로 터짐

- aggregated discovery 타입을 기대한 코드
- api-resources 캐시/갱신 로직이 미묘하게 깨지는 코드

이건 “kube-apiserver가 잘 뜨면 끝”이 아니라, 주변 생태계가 같이 검증돼야 합니다. 그래서 계약을 둘로 쪼갭니다.

- 소스 계약: Go/TS/Python 코드베이스에서 제거된 group/version을 문자열/Import 레벨에서 금지
- 트래픽 계약: staging에서 audit log로 실제 요청을 수집해서 제거된 API 호출이 0임을 증명

특히 audit log 기반 계약은, 개발팀이 “우리 코드는 안 쓴다”고 말해도 실제로는 써버리는 상황(외부 vendor agent, sidecar, 오래된 운영 스크립트)을 잡는 데 효과가 있습니다.

### StrictIPCIDRValidation GA: 이제 더 이상 opt-out이 아닙니다

`StrictIPCIDRValidation`이 1.38에서 GA로 올라가면서 “항상 적용”으로 들어갔습니다. CHANGELOG에 명시돼 있습니다.[^2]

릴리스 블로그는 이 변경이 기존에 허용하던 값(leading zero IPv4, IPv4-mapped IPv6인 `::ffff:x.x.x.x`, host bits가 있는 CIDR 등)을 이제 거절할 수 있다고 직접 언급합니다.[^3]

이 항목이 운영에서 악질인 이유는, “이미 저장된 값은 그대로 둔다” 류의 동작이 섞일 수 있기 때문입니다. 즉,

- 업그레이드 직후: 아무 문제 없어 보임
- 다음날: DaemonSet 롤아웃 또는 노드 drain 이후 새 Pod 생성에서 갑자기 실패
- 혹은: DR 복구(새 클러스터에 같은 manifest를 apply)에서만 실패

계약은 두 단계로 잡는 게 안전합니다.

1) Git 레벨 계약: helm values / kustomize overlay / manifest repo에서 leading-zero IPv4, `::ffff:` 패턴, CIDR host bit 패턴 등을 정규식으로 탐지

2) API server 레벨 계약: 1.38 staging에 전체 manifest를 `kubectl apply --dry-run=server`로 넣어보고, 거절되는 리소스 목록을 artifact로 저장

서버 사이드 dry-run은 Kubernetes 문서에서도 “정확한 검증”에 적합하다고 명시돼 있습니다.[^6]

## 1.38에서 툴링이 깨지는 지점: kubectl의 OpenAPI v2 종료와 WebSockets 고정

### kubectl은 더 이상 /openapi/v2를 “대신” 쓰지 않습니다

1.38에서 kubectl이 `/openapi/v2`에 기대던 fallback들이 정리됐습니다.

- `kubectl apply` / `create` / `replace`가 list document를 client-side로 검증하기 위해 v2 schema를 다운로드하던 동작 제거[^2]
- `kubectl explain`이 v3가 없을 때 v2로 떨어지던 fallback 제거, `--output=plaintext-openapiv2` 옵션 deprecated[^2]

이 변화는 “kubectl이 최신이면 좋아지는 것”에서 끝나지 않습니다.

- 오래된 apiserver(예: 업그레이드 중에 control plane / worker version skew가 있는 순간)와의 조합
- CI가 특정 버전 kubectl을 고정해 두었는데, 1.38부터 동작이 달라짐
- 사용자 문서/Runbook이 `kubectl explain --output=plaintext-openapiv2` 같은 옵션을 박아 둔 경우

여기서 계약은 “도구 체인 계약”입니다.

- CI에서 사용하는 kubectl 버전(그리고 플래그)을 고정하고, 1.38을 기준으로 통과하는지 회귀 테스트
- manifest 검증은 client-side가 아니라 server-side로 돌린다는 원칙을 문서/스크립트에 강제

개인적으로는, 이 변화가 오히려 좋은 신호라고 봅니다. Kubernetes API에서 authoritative schema는 apiserver이고, 결국 server-side validation/dry-run으로 가야 자동화가 안정됩니다.

### WebSockets 전환은 이제 환경변수로 되돌릴 수 없습니다

`kubectl exec/attach/cp/port-forward`의 WebSockets 전환이 GA가 되면서, opt-out 환경변수 두 개가 제거됐습니다.

- `KUBECTL_REMOTE_COMMAND_WEBSOCKETS`, `KUBECTL_PORT_FORWARD_WEBSOCKETS` 제거[^2]

이게 깨지는 지점은 보통 Kubernetes가 아니라 네트워크입니다.

- 기업 프록시/보안 장비가 WebSockets 업그레이드를 막음
- L7 LB가 특정 경로만 WebSockets 업그레이드를 허용하지 않음
- 사내 Bastion에서만 재현

그래서 계약도 Kubernetes 안쪽이 아니라 “경로 계약”으로 잡는 게 맞습니다.

- prod와 동일한 경로(동일한 프록시/LB/방화벽)를 경유해 staging에 `kubectl exec`와 `kubectl port-forward`를 수행
- 성공/실패를 자동화 테스트로 남기고, 실패 시 네트워크 팀과 공유 가능한 최소 재현 커맨드를 artifact로 남김

## 1.38에서 워크로드가 깨지는 지점: Pod-level resources, swap, ResourceQuota, init container

Kubernetes 1.38은 Pod-level resources와 in-place Pod-level resize가 Stable로 들어왔고(릴리스 블로그의 주요 하이라이트), 그 주변의 validation/기본값/버그 수정이 같이 들어왔습니다.[^3]

이 영역이 운영에서 까다로운 이유는 “기능을 우리가 쓰지 않아도” 영향이 올 수 있기 때문입니다.

- 플랫폼 팀이 sidecar/agent를 표준화하면서 일부 workload가 이미 `spec.resources`(Pod 레벨)를 쓰기 시작했을 수 있음
- 일부 admission/템플릿이 Pod-level resource를 생성하도록 바뀌었을 수 있음
- ResourceQuota가 빡빡한 네임스페이스에서 admission 경로가 달라질 수 있음

CHANGLEOG에 운영자가 신경 써야 하는 항목이 명시돼 있습니다.

- init container resource limit이 pod-level limit을 초과하지 않도록 validation 수정(기본 enable)[^2]
- `PodLevelResources`가 enable된 상태에서 ResourceQuota 관련 버그 수정: partial `spec.resources`는 남은 quota-required CPU/memory requests/limits를 Pod 레벨 또는 모든 container/init container에 명시해야 함[^2]

또한, LimitedSwap 노드에서 Pod-level resources를 사용할 때 swap limit 산정 방식이 바뀐다는 경고가 릴리스 블로그에 있습니다.[^3]

이건 “업그레이드 직후 장애”보다 “다음 rollout에서 교체 Pod가 admission에서 막힘” 패턴이 더 흔합니다. 그래서 여기서의 핵심 계약은 다음입니다.

- 서버 사이드 dry-run 계약: 기존 workload 템플릿(Deployment/DaemonSet/Job/CronJob/StatefulSet)을 전부 `--dry-run=server`로 통과시키고, 실패 리소스는 업그레이드 전에 수정
- OPA 계약: 조직이 Pod-level resources를 사용할지 말지 결정하기 전까지는 금지하거나(일시 금지), 사용할 거면 “Pod-level + container-level 혼합 규칙”을 강제
- 회귀 테스트 계약: swap을 쓰는 워크로드(캐시, JVM, 대형 inference server)가 실제로 메모리 압박 상황에서도 기대한 방식으로 degrade 되는지 확인

## Conformance·OPA·회귀 테스트를 하나의 파이프라인으로 묶는 템플릿

여기서부터는 “실행 가능한 산출물” 형태로 정리합니다. 목표는 하나입니다.

- 1.38 업그레이드가 성공했는지 여부를 사람 감으로 판단하지 않고, 테스트 결과물로 남기는 것

### 디렉터리 구조

아래 구조를 하나의 repo(혹은 기존 infra repo의 하위 폴더)로 잡으면 운영 계약이 코드로 남습니다.

```text
k8s-ops-contracts/
  Makefile
  tools/
    install.sh
  clusters/
    kind-137.yaml
    kind-138.yaml
  manifests/
    platform/
      gatekeeper/
      resourcequota/
    workloads/
      api-with-sidecars/
  contracts/
    static/
      banned-strings.txt
      scan-banned-strings.sh
    admission/
      gatekeeper-constraints/
        k8s138-ip-cidr.rego
        k8s138-podlevel-resources.rego
    regression/
      dryrun-all.sh
      rollout-smoke.sh
  conformance/
    sonobuoy.sh
```

이 템플릿에서 중요한 건 “1.38이 나왔으니 체크”가 아니라, **버전이 바뀌면 계약이 업데이트된다**는 형태가 되는 겁니다.

- 1.39가 나오면 `k8s139-*` 계약 파일이 늘어납니다.
- 1.38에서 추가된 규칙은 삭제하지 않고, “왜 생겼는지”가 계약 히스토리로 남습니다.

나는 DB 업그레이드에서 회귀 테스트를 템플릿화할 때도 같은 방식을 썼고(예전 글: [ClickHouse 26.10: 회귀 테스트로 업그레이드 리스크를 수치화하는 법](https://daewooki.github.io/posts/clickhouse-26-10-regression-benchmark-plan/)), Kubernetes도 결국 같은 문제를 더 큰 반경에서 풀 뿐입니다.

### kind로 1.37과 1.38 클러스터를 나란히 만들어 dry-run 계약을 돌립니다

Kubernetes 공식 릴리스 페이지 기준으로 1.38.0은 2026-12-16 릴리스입니다.[^1]

아래 예시는 로컬에서 두 클러스터(1.37, 1.38)를 동시에 띄워 “똑같은 manifest가 어디서부터 거절되는지”를 diff로 남기는 방식입니다.

`clusters/kind-138.yaml`

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: k138
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

`Makefile`

```makefile
KIND ?= kind
KUBECTL ?= kubectl

.PHONY: cluster-138
cluster-138:
	$(KIND) create cluster --config clusters/kind-138.yaml --image kindest/node:v1.38.0

.PHONY: delete-138
delete-138:
	$(KIND) delete cluster --name k138

.PHONY: dryrun-138
dryrun-138:
	KUBECONFIG="$$(kind get kubeconfig --name k138)" bash contracts/regression/dryrun-all.sh
```

실행:

```bash
make cluster-138
make dryrun-138
```

예상 출력(성공 케이스):

```text
[DRYRUN] namespace/platform ... ok
[DRYRUN] manifests/workloads/api-with-sidecars ... ok
[SUMMARY] total=42 ok=42 fail=0
```

예상 출력(실패 케이스 예: StrictIPCIDRValidation에 걸리는 경우):

```text
[FAIL] service/api
error: Service "api" is invalid: spec.loadBalancerSourceRanges[0]: Invalid value: "012.0.0.1/32": must be a valid CIDR
```

이 dry-run 계약의 장점은 두 가지입니다.

- manifest repo가 크면 클수록 사람이 릴리스 노트를 읽는 건 의미가 없어지고, apiserver가 거절하는지 여부가 진짜 신호가 됩니다.
- “이미 존재하는 오브젝트는 계속 돌아가는” 유형의 변경도, 다음 rollout에서 새로 생성되는 순간을 미리 재현할 수 있습니다.

`contracts/regression/dryrun-all.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT="$(cd "$(dirname "$0")/../.." && pwd)"

fail=0
ok=0

dryrun_dir() {
  local dir="$1"
  echo "[DRYRUN] ${dir}"
  if kubectl apply --dry-run=server --server-side -f "$dir" >/dev/null; then
    ok=$((ok+1))
    echo "  ok"
  else
    fail=$((fail+1))
    echo "  fail"
  fi
}

# platform 먼저
for d in "$ROOT/manifests/platform"/*; do
  [ -d "$d" ] || continue
  dryrun_dir "$d"
done

# workloads
for d in "$ROOT/manifests/workloads"/*; do
  [ -d "$d" ] || continue
  dryrun_dir "$d"
done

echo "[SUMMARY] ok=${ok} fail=${fail}"
[ "$fail" -eq 0 ]
```

여기서 `--server-side`를 같이 주는 이유는, kubectl이 OpenAPI v2 fallback을 줄이는 방향으로 갔고(1.38 CHANGELOG에도 명시), 결국 진실은 apiserver admission 경로에 있기 때문입니다.[^2]

### OPA(Gatekeeper)로 “조직 정책”을 1.38 호환으로 업데이트합니다

StrictIPCIDRValidation은 apiserver가 거절해 주지만, Pod-level resources 같은 건 조직마다 허용 범위가 다릅니다.

- 팀 A는 Pod-level resources로 sidecar budget을 공유하고 싶을 수 있음
- 팀 B는 디버깅 복잡도 때문에 전면 금지하고 싶을 수 있음

이걸 릴리스마다 말로 합의하면 끝이 없습니다. OPA 계약으로 남기는 편이 낫습니다.

예를 들어, 1.38에서 init container limit이 Pod-level limit을 넘으면 거절되는 방향으로 validation이 강화됐습니다.[^2]

이 실패는 “1.38에서 갑자기 생긴 게 아니라, 원래도 위험한 구성”입니다. 그러면 정책은 이렇게 잡을 수 있습니다.

- Pod-level resources를 허용하는 조직이라면, init container limit이 Pod-level limit을 넘지 않도록 OPA로 선제 차단
- Pod-level resources를 아직 도입하지 않는 조직이라면, `spec.resources` 자체를 일단 금지

아래는 Gatekeeper ConstraintTemplate 수준의 예시 Rego(현실적으로는 조직 표준 템플릿/라이브러리로 관리하는 게 낫습니다).

`contracts/admission/gatekeeper-constraints/k8s138-podlevel-resources.rego`

```rego
package k8s138.podlevel

# 목적:
# - Pod spec.resources(=Pod-level resources)를 금지하거나,
# - 허용한다면 init container limit이 Pod-level limit을 넘는 구성을 차단

violation[{"msg": msg}] {
  pod := input.review.object
  pod.kind == "Pod"

  # 1) Pod-level resources 자체를 금지하는 모드(조직 정책에 따라 토글)
  deny_podlevel := true
  deny_podlevel
  pod.spec.resources

  msg := "Pod-level resources (spec.resources) is not allowed by org policy"
}

violation[{"msg": msg}] {
  pod := input.review.object
  pod.kind == "Pod"

  # 2) Pod-level resources를 허용한다고 가정했을 때의 안전장치
  pod.spec.resources.limits.memory

  some i
  ic := pod.spec.initContainers[i]
  ic.resources.limits.memory

  # 단순 비교(실무에선 quantity 파싱이 필요하지만, 최소 계약으로는 문자열 비교 대신
  # 파서 helper를 둡니다. 여기선 개념을 보여주기 위해 메시지에만 남깁니다.)
  msg := sprintf("initContainer %v memory limit must not exceed pod-level memory limit", [ic.name])
}
```

이 코드는 quantity 비교가 빠져 있어서 그대로 production에 쓰면 안 됩니다. 다만 “업그레이드에서 깨지는 지점”을 “조직 정책으로 승격”한다는 관점이 핵심입니다.

quantity 비교까지 제대로 하려면 Gatekeeper의 라이브러리(또는 외부 helper)를 붙이거나, 아예 이 케이스는 dry-run 계약에 맡기고 OPA는 “Pod-level resources 사용 금지”처럼 더 명확한 정책만 담당하게 하는 편이 깔끔합니다.

내 경우에는 dry-run이 잡아줄 수 있는 건 dry-run에게 맡기고, OPA는 조직 규칙(예: hostNetwork 금지, privileged 금지, 이미지 레지스트리 allowlist 강제)처럼 “Kubernetes 버전과 무관하게 지속되는 정책” 위주로 둡니다.

### Conformance는 “업그레이드 성공”의 최소 조건으로 둡니다

Conformance는 보통 “우리 클러스터는 CNCF 인증” 같은 마케팅으로 소비되지만, 운영 관점에선 다른 의미가 있습니다.

- 네트워크 플러그인/CNI 교체
- kube-proxy 모드 변경
- cloud controller, CSI 등 확장 컴포넌트 변경

이런 작업이 minor 업그레이드와 겹치면, 장애 원인 분리가 더 어려워집니다. Conformance는 “Kubernetes 자체의 바닥이 흔들리지 않았다”는 최소 근거가 됩니다.

Sonobuoy를 예로 들면:

`conformance/sonobuoy.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

SONOBUOY=${SONOBUOY:-sonobuoy}

$SONOBUOY run --mode=certified-conformance
$SONOBUOY status --wait
$SONOBUOY retrieve
$SONOBUOY results
```

예상 출력(요지):

```text
Plugin: e2e
Status: complete
Result: passed
```

Conformance 자체는 오래 걸리니 “매일” 돌기보다는, 업그레이드 리허설 마일스톤마다 1회씩 돌리고 결과 artifact(타임스탬프, 클러스터 빌드 정보, 이미지 digest)를 저장해 두는 편이 운영적으로 쓸모가 있습니다.

## 반론과 회의론: minor 업그레이드를 이렇게까지 해야 하나

여기까지 하면 보통 이런 반론이 나옵니다.

- “Kubernetes minor 업그레이드는 원래 자주 한다. 대형 계약 시스템은 과하다.”
- “관리형 Kubernetes면 control plane은 CSP가 해주고, 우리는 worker만 올리면 된다.”

둘 다 절반만 맞습니다.

관리형이라도 결국 터지는 건 worker 쪽입니다.

- kubelet config에 남아 있는 removed feature gate 때문에 kubelet이 못 뜨는 케이스
- 노드 부팅 시퀀스에서 runtime readiness 때문에 노드가 NotReady로 남는 케이스
- drain 이후 새 Pod가 admission에서 막히는 케이스

그리고 “자주 한다”는 말은 “자주 깨진다”는 말과 같은 문장입니다. 자주 깨지는데 매번 사람 손으로 복기하면, 조직은 업그레이드를 회피하게 됩니다. 업그레이드를 회피하면 나중엔 한 번에 여러 minor를 뛰게 되고, 그때부터는 정말로 재앙이 됩니다.

그래서 나는 minor 업그레이드 계약을 “이번 한 번을 위한 과투자”로 보지 않습니다.

- 다음 minor에서 또 재사용됩니다.
- 다음 클러스터(신규 리전, 신규 환경)에서도 재사용됩니다.
- DR 복구 리허설에서도 그대로 쓰입니다.

## 앞으로 지켜볼 것: 1.38.1, 그리고 FutureConformance

1.38 릴리스 페이지에는 1.38.1 일정이 같이 올라와 있습니다(1.38.1 target date: 2027-01-12).[^1]

연말/연초는 보통 patch가 비교적 조용하긴 하지만, 업그레이드를 실제로 1.38.0에 바로 얹을지 1.38.1을 기다릴지는 조직 성향에 따라 갈립니다. 중요한 건 “기다릴지 말지”가 아니라, 기다리는 동안에도 계약은 먼저 만들어 둘 수 있다는 점입니다.

또 하나 눈여겨볼 건 CHANGELOG에 들어간 FutureConformance 표기입니다. 예를 들어 특정 e2e 테스트가 `[FutureConformance]`로 라벨링되면서 “언제부터 Conformance 요구사항이 될지”가 힌트로 들어갑니다.[^2]

이건 서드파티 구현(특히 Service proxy, 네트워크 계층, 일부 스토리지 구현) 쪽에 영향을 줍니다. 지금 당장 1.38 업그레이드가 목적이라도, 1.41 같은 미래 시점의 요구사항이 미리 심어지는 걸 보면 “Conformance는 한 번 통과하고 끝”이 아니라, 계속 업데이트되는 계약이라는 게 더 명확해집니다.

## 결론: 1.38 업그레이드는 릴리스 노트를 읽는 작업이 아니라 계약을 업데이트하는 작업입니다

Kubernetes 1.38.0(2026-12-16)은 기능 하이라이트보다 운영자 관점의 변화가 더 중요합니다.

- removed feature gate는 시작 실패로 직결될 수 있고[^2]
- removed API 버전은 주변 도구/라이브러리까지 영향을 퍼뜨리고[^2]
- StrictIPCIDRValidation GA는 재생성/복구 시점에 뒤늦게 터지기 쉽고[^2]
- kubectl의 OpenAPI v2 종료는 CI/자동화의 검증 경로를 server-side로 강제하는 계기가 됩니다[^2]

이 변화들을 한 번에 다 외우는 건 의미가 없습니다. 대신, 깨지는 지점을 Conformance·OPA·회귀 테스트로 쪼개서 사전 검증 계약으로 고정하면, 업그레이드는 반복 가능한 절차가 됩니다. 연말 업그레이드 윈도우가 열렸을 때 남는 건 “업그레이드했다”가 아니라 “다음 업그레이드를 더 싸게 할 수 있는 계약”입니다.

## 참고 자료

- [Kubernetes 1.38 릴리스 페이지](https://kubernetes.io/releases/1.38/)
- [Kubernetes v1.38 릴리스 블로그](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/)
- [Kubernetes v1.38 Sneak Peek](https://kubernetes.io/blog/2026/11/23/kubernetes-v1-38-sneak-peek/)
- [Kubernetes 1.38 CHANGELOG](https://raw.githubusercontent.com/kubernetes/kubernetes/master/CHANGELOG/CHANGELOG-1.38.md)
- [Kubernetes Feature Gates (removed)](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates-removed/)
- [Kubernetes Container Runtimes 문서](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [KEP-4858: IP/CIDR Validation Improvements](https://www.kubernetes.dev/resources/keps/4858/)
- [KEP-2837: Pod Level Resource Specifications](https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/2837-pod-level-resource-spec/README.md)
- [Linux Node Swap Behaviors](https://kubernetes.io/docs/reference/node/swap-behavior/)
- [Swap memory management](https://kubernetes.io/docs/concepts/cluster-administration/swap-memory-management/)
- [Kubernetes API: server-side dry-run 설명](https://kubernetes.io/docs/concepts/overview/kubernetes-api/)

[^1]: <https://kubernetes.io/releases/1.38/>
[^2]: <https://raw.githubusercontent.com/kubernetes/kubernetes/master/CHANGELOG/CHANGELOG-1.38.md>
[^3]: <https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/>
[^4]: <https://kubernetes.io/blog/2026/11/23/kubernetes-v1-38-sneak-peek/>
[^5]: <https://kubernetes.io/docs/setup/production-environment/container-runtimes/?from=20421&from_column=20421>
[^6]: <https://kubernetes.io/docs/concepts/overview/kubernetes-api/?source=post_page--------------------------->

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
