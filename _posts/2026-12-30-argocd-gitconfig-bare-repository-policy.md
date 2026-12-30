---
title: "Argo CD .git 심볼릭 링크 RCE를 정책으로 막는 법: safe.bareRepository=explicit"
description: "repo-server/commit-server의 Git 동작을 /etc/gitconfig로 고정하고, 저장소 스캔까지 포함한 방어 계약으로 공격면을 줄입니다."
date: 2026-12-30 12:03:53 +0900
categories: ["DevOps", "Argo CD"]
tags: ["argocd", "gitops", "kubernetes-security", "gitconfig", "supply-chain"]
render_with_liquid: false
---

## GitOps에서 repo-server는 배포 엔진이고, Git 저장소는 입력값입니다

Argo CD를 도입한 조직에서 가장 자주 생기는 착각은 Git 저장소를 신뢰할 수 있는 소스라고 전제하는 것입니다. 현실에서는 애플리케이션 팀이 push 권한을 가진 저장소가 곧 공격면이 됩니다. GitOps는 배포 권한을 Git 커밋으로 위임하는 구조이기 때문에, repo-server가 해석하는 Git의 의미(파일, symlink, repo boundary, Git config scope)가 바뀌면 배포 엔진의 신뢰 경계도 같이 움직입니다.

2026년 12월 15일(공개일 기준) Argo CD GitHub 보안 권고 GHSA-32j2-vqvw-hj3m은 이 지점을 정면으로 찌릅니다. 공격자가 `.git`로 향하는 심볼릭 링크를 커밋해 두면, repo-server(그리고 Source Hydrator를 켠 경우 commit-server)가 자신의 clone 내부에서 `.git/HEAD` 같은 파일을 덮어쓰게 만들 수 있고, 그 결과 다음 `git fetch`에서 공격자가 커밋한 Git configuration이 읽히면서 임의 명령이 실행될 수 있다는 내용입니다.[^1]

여기서 중요한 결론은 업그레이드 여부만이 아니라, repo-server/commit-server에서 실행되는 Git의 동작을 운영 표준으로 고정해야 한다는 점입니다. 이번 권고는 workaround까지 매우 구체적으로 제공하는데, 그 핵심이 `safe.bareRepository = explicit`를 system config로 강제하는 것입니다.[^1]

작년 내가 정리했던 업그레이드 압박의 맥락(클라우드 네이티브 생태계가 보안/호환성 이슈로 인해 업데이트가 일상화되는 흐름)과도 연결됩니다. 배포 엔진의 하부 구성 요소(Git, Helm, Kustomize)가 빈번히 바뀌는 환경에서, 정책으로 고정하지 않은 기본 동작은 언젠가 다시 취약점의 발화점이 됩니다. [Kubernetes·Docker·클라우드 네이티브 판이 “업그레이드 압박” 국면으로 들어간 이유](https://daewooki.github.io/posts/2025-12-kubernetesdocker-1/)

## GHSA-32j2-vqvw-hj3m의 메커니즘: HEAD를 망가뜨려 worktree를 bare repo로 오인시키기

권고의 Impact 설명은 꽤 직설적입니다.

- 공격자는 repo-server(그리고 Source Hydrator 사용 시 commit-server)가 **자기 clone 내부에서** `.git` 디렉터리로 향하는 심볼릭 링크를 따라가도록 만들 수 있습니다.
- 그 링크를 통해 `.git/HEAD` 같은 파일이 덮어써지면, Git은 더 이상 해당 디렉터리를 정상적인 worktree clone으로 인식하지 못하고, 체크아웃된 파일 트리를 bare repository로 취급할 수 있습니다.
- bare repository로 취급되는 순간, 공격자가 저장소에 커밋해 둔 Git config가 읽히게 되고, 다음 fetch에서 그 설정에 의해 임의 명령이 실행될 수 있습니다.[^1]

권고는 “어디에서 write가 발생하는가”도 명확히 짚습니다.

- repo-server 쪽 write 지점
  - inline Kustomize patches를 사용할 때(repo 내 `.argocd-source.yaml` 또는 Application 설정), repo-server가 `kustomization.yaml`에 내용을 추가하고 다시 파일을 씁니다. `kustomization.yaml`이 `.git`로 향하는 symlink이면 `.git` 안으로 write가 들어갑니다.
  - Helm chart dependencies를 빌드한 뒤 repo-server가 chart 디렉터리에 marker 파일을 씁니다. 이 파일도 symlink로 `.git`로 유도할 수 있습니다.
  - 기존 symlink check가 repo 밖으로 나가는 링크는 막았지만 `.git` 안으로 들어가는 링크는 막지 못했습니다.[^1]

- commit-server 쪽 write 지점
  - Source Hydrator가 hydrated branch를 checkout한 뒤 `hydrator.metadata`, `README.md`, `manifest.yaml`, `.gitattributes`를 씁니다.
  - write는 clone 내부에 제한되어 있지만 `.git`도 clone 내부이기 때문에, 이 파일들이 `.git`로 향하는 symlink이면 그대로 따라가서 `.git`을 덮어씁니다.[^1]

공격자 프로필도 3가지로 구분해 적어 둔 점이 인상적입니다.

- Kustomize route: Argo CD에서 Application 1개를 볼 수 있는(readonly 같은) 권한 + 추적 중인 Git 저장소에 임의 branch push 권한이 있으면, Argo CD API를 통해 crafted revision의 manifests 요청을 반복해서 공격할 수 있습니다.
- Helm route: 두 개의 Helm Application이 같은 저장소를 추적하고, 공격자가 그 저장소에 push만 할 수 있으면 Argo CD 계정 없이도 가능하다고 설명합니다(경쟁 조건이 붙지만 webhook으로 동시에 refresh하면 레이스가 성립하기 쉬워진다고 적혀 있습니다).
- Source Hydrator route: Hydrator가 write하는 branch(또는 그 branch가 아직 없으면 sync branch)에 push 가능한 사람이면 Argo CD 계정 없이도 가능하고, 레이스 없이 다음 hydration 시점에 실행된다고 합니다.[^1]

여기서 **운영자가 통제해야 하는 것은 “Argo CD가 추적하는 저장소”가 아니라 “앱 팀이 push 가능한 저장소 전체가 repo-server 입력값이 되는 방식”**이라는 점입니다. repo-server는 GitOps의 렌더링 엔진이고, 입력값의 신뢰성은 조직 구조(권한/프로세스)에 의해 흔들립니다.

패치 버전은 Argo CD v3.4.19, v3.5.13, v3.6.7로 공지되어 있습니다.[^1]

한편 GitHub 권고에는 공개 당시 CVE가 없다고 적혀 있지만, NVD에는 CVE-2026-159562로 등재되어 있습니다. 조직 내부 취약점 트래킹은 보통 CVE 키를 기준으로 움직이기 때문에 둘을 함께 적어 두는 편이 운영상 안전합니다.[^1]

## repo-server/commit-server의 Git 실행 모델: clone, 캐시, 그리고 write가 섞이는 순간

이번 이슈는 “repo-server는 read-only로 Git에서 읽기만 한다”라는 직관이 깨진 순간에 폭발했습니다. repo-server는 단순한 `git clone && helm template` 컨테이너가 아닙니다.

repo-server에 대해서 Argo CD 문서는 이렇게 요약합니다.

- repository server는 Git 저장소의 로컬 캐시를 유지하고, config management tool을 사용해 manifests를 생성해 반환하는 내부 서비스입니다.[^2]
- HA 문서에서는 repo-server가 저장소를 `/tmp`(또는 `TMPDIR`)에 clone하며, Helm/Kustomize/custom plugin으로 manifest generation을 수행한다고 적습니다.[^3]

여기서 핵심은 두 가지입니다.

1) clone이 짧게 존재하는 임시 디렉터리가 아니라, repo-server replica의 lifecycle과 함께 움직이는 캐시라는 점

`/tmp`에 clone하고 캐시하면 빠르지만, 한 번 망가진 clone이 자동으로 복구되지 않는 문제가 생깁니다. 권고문도 “덮어쓴 clone은 자동으로 수리되지 않고, clone을 제거하기 전까지 이후 fetch에서 명령이 반복 실행될 수 있다”고 명시합니다.[^1]

2) repo-server가 “생성 과정에서 파일을 쓰는” 기능을 가진다는 점

권고문에 나온 inline Kustomize patches와 Helm dependency marker는 repo-server가 로컬 clone을 수정하는 케이스입니다. 이 수정이 symlink를 타고 `.git`으로 흐르면, Git의 신뢰 경계가 무너집니다.[^1]

commit-server는 더 노골적으로 Git write path를 공식 기능으로 갖습니다.

- Source Hydrator는 v3.5.0부터 beta 기능이며, hydrated manifests를 Git에 push한 뒤 sync하는 rendered manifest pattern을 구현합니다.
- 이를 위해 commit-server 컴포넌트를 활성화하고, `argocd-cmd-params-cm`에 `hydrator.enabled: "true"`를 설정해야 한다고 문서에 적혀 있습니다.[^4]
- commit-server 자체는 “hydrated manifests를 Git 저장소에 commit/push하기 위한 gRPC 서비스”로 제안 문서에 정의되어 있습니다.[^5]

게다가 Source Hydrator는 “동작하려면 write access가 필요하다”는 점이 제품 문서/가이드에도 반복적으로 등장합니다. AWS EKS 가이드는 Source Hydrator 사용 시 hydration 대상 저장소에 write 권한이 필요하고, repository-write 유형 secret이 필요하다고 적습니다.[^6]

이번 권고문이 commit-server를 별도로 강조한 이유는 간단합니다. commit-server는 repo-server보다 더 고가치 credential을 다루기 쉽고, write 권한이 얹히는 순간 공격 면적이 커지기 때문입니다. 권고문은 commit-server에서 명령이 실행될 때 repository write credentials를 획득할 수 있고, 표준 manifests에서는 unrestricted egress를 가진다고까지 적습니다.[^1]

## safe.bareRepository=explicit가 왜 유효한가: Git의 implicit bare repo 발견을 차단하기

이 취약점의 분기점은 `.git/HEAD`가 덮어써진 이후입니다. Git이 더 이상 “여기는 정상적인 worktree clone이다”라고 인식하지 못하게 되면, Git은 다른 방식으로 저장소를 찾으려고 합니다. 이때 “현재 디렉터리가 bare repository처럼 보이는가”를 암묵적으로 판단해 들어가는 경로가 생깁니다.

Git은 이를 막기 위한 옵션을 이미 제공합니다.

- `safe.bareRepository`는 Git이 어떤 bare repository를 허용할지 결정하는 설정입니다.
- 기본값은 `all`이며(Git 2.x의 기본), `explicit`로 설정하면 top-level `--git-dir` 옵션 또는 `GIT_DIR` environment variable로 지정한 bare repo만 허용합니다.
- 문서에는 Git 3.0에서 기본값이 `explicit`이 될 것이라고도 적혀 있습니다.[^7]

이 설정이 결정적으로 중요한 이유는, 공격자가 커밋한 저장소 내부의 config가 이 값을 덮어써서 방어를 무력화할 수 없기 때문입니다. Git 문서는 `safe.bareRepository`가 protected configuration에서만 존중된다고 명시합니다. 즉 system/global 같은 보호된 scope에서만 적용되고, untrusted repository가 자기 repo config로 이 값을 바꾸지 못합니다.[^7]

또 하나의 운영 포인트는 Git 버전입니다.

- `safe.bareRepository`는 Git v2.38에서 도입되었습니다.
- Git v2.38 release notes에도 “safe.barerepository 설정 변수를 도입해 bare repository discovery를 금지할 수 있다”고 명시되어 있습니다.[^8]

따라서 Argo CD에서 이 workaround를 운영 표준으로 삼으려면, repo-server/commit-server 이미지 안의 Git이 최소 2.38 이상이라는 전제를 같이 관리해야 합니다.

## Argo CD는 왜 /etc/gitconfig를 표준 경로로 삼는가: HOME=/dev/null

Argo CD Git configuration 문서는 이 부분을 단호하게 박아둡니다.

- Argo CD는 base image(Ubuntu)의 Git을 사용하고, system config는 `/etc/gitconfig`에 존재합니다.
- 이 파일은 Git LFS 필터 설정만 최소로 포함한다고 설명합니다.
- Argo CD는 Git을 실행할 때 `HOME=/dev/null`로 설정하기 때문에 global Git configuration은 지원하지 않는다고 명시합니다.
- 따라서 Git 설정을 바꾸려면 `/etc/gitconfig`를 ConfigMap으로 마운트하거나 custom image로 bake-in하는 방식이 됩니다.[^9]

이번 GHSA의 workaround가 “system Git configuration의 `safe.bareRepository = explicit`”로 고정된 이유는 이 문서와 정확히 같은 맥락입니다. global config를 기대하면 아무 것도 바뀌지 않습니다.

또 한 가지 놓치기 쉬운 디테일이 있습니다. Argo CD Dockerfile은 `git lfs install --skip-repo --system`으로 system gitconfig를 초기화해 LFS 필터가 활성화되도록 한다고 적어 둡니다. 즉 `/etc/gitconfig`를 통째로 덮어쓰면 LFS가 깨질 수 있습니다.[^10]

GHSA 권고문이 “Git LFS를 쓰면 이미지의 기존 `/etc/gitconfig`에 들어있는 LFS filter 설정을 유지하라”고 콕 집어 말하는 것도 이 때문입니다.[^1]

## 운영 표준으로 고정하는 설계: ConfigMap으로 /etc/gitconfig를 강제 마운트

여기서 목표는 단순히 한 번 workaround를 적용하는 것이 아니라, 다음 조건을 만족하는 운영 표준을 만드는 것입니다.

- repo-server와 commit-server(사용 시) 모두에 동일한 Git 정책이 적용됩니다.
- Argo CD 업그레이드와 무관하게 정책이 유지됩니다.
- Git LFS 설정 같은 이미지 기본값이 깨지지 않습니다.
- Git 버전이 조건을 만족하지 않으면, 탐지되고 실패하도록 만듭니다(조용히 무시되는 구성을 피합니다).

구체적으로는 `argocd` namespace에 ConfigMap 하나(예: `argocd-system-gitconfig`)를 두고, repo-server/commit-server Pod에서 `/etc/gitconfig`를 그 ConfigMap key로 마운트합니다.

### 1) 현재 이미지의 /etc/gitconfig를 추출한 뒤, safe.bareRepository를 덧붙이기

LFS 설정을 내가 외워서 재작성하는 방식은 실수가 나기 쉽습니다. 나는 항상 “현재 배포된 이미지에서 파일을 뽑아 복사한 뒤 덧붙이는 방식”을 기본값으로 둡니다.

아래는 Kubernetes 클러스터에서 repo-server에 들어가 현재 `/etc/gitconfig`를 추출하고, `safe.bareRepository = explicit`를 추가한 파일을 만든 다음 ConfigMap을 적용하는 절차입니다.

```bash
# 1) 현재 repo-server가 쓰는 system gitconfig 추출
kubectl -n argocd exec deploy/argocd-repo-server -c argocd-repo-server -- \
  sh -c 'cat /etc/gitconfig' > ./gitconfig.base

# 2) safe.bareRepository 정책 추가 (중복 추가 방지까지는 조직 스타일에 맞게)
cat >> ./gitconfig.base <<'EOF'

[safe]
	bareRepository = explicit
EOF

# 3) ConfigMap 생성/적용
kubectl -n argocd create configmap argocd-system-gitconfig \
  --from-file=gitconfig=./gitconfig.base \
  -o yaml --dry-run=client | kubectl apply -f -
```

예상 출력은 `configmap/argocd-system-gitconfig created` 또는 `configured` 같은 형태입니다.

이 절차가 안전한 이유는 두 가지입니다.

- Argo CD가 LFS를 위해 system gitconfig를 초기화한다는 점이 Dockerfile에 명시되어 있고, 그 내용을 그대로 보존한 채 방어 설정만 추가합니다.[^10]
- GHSA 권고문 자체가 LFS 설정 보존을 workaround 조건으로 올려둡니다.[^1]

### 2) repo-server Deployment에 /etc/gitconfig 마운트 추가

Kubernetes에서는 파일 단위로 덮어쓰려면 `subPath` 마운트를 쓰는 편이 단순합니다.

Kustomize overlay에서 repo-server Deployment를 패치하는 예시입니다.

```yaml
# patches/repo-server-gitconfig-mount.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: argocd-repo-server
  namespace: argocd
spec:
  template:
    spec:
      volumes:
        - name: system-gitconfig
          configMap:
            name: argocd-system-gitconfig
            items:
              - key: gitconfig
                path: gitconfig
      containers:
        - name: argocd-repo-server
          volumeMounts:
            - name: system-gitconfig
              mountPath: /etc/gitconfig
              subPath: gitconfig
              readOnly: true
```

repo-server가 `/tmp`에 clone을 유지한다는 점을 감안하면, 이 패치를 적용한 뒤에는 Pod recreation이 같이 일어나야 합니다. 권고문은 덮어쓴 clone이 자동 복구되지 않으며 clone이 제거될 때까지 이후 fetch에서 명령이 반복 실행될 수 있다고 적습니다.[^1]

즉, 이미 공격이 들어왔는지 확신할 수 없는 상황이라면 rollout restart 수준이 아니라 Pod를 갈아엎어 `/tmp` 캐시를 초기화하는 방향으로 runbook을 잡는 편이 낫습니다.

### 3) Source Hydrator를 쓰면 commit-server에도 동일하게 적용

GHSA 권고문은 workaround 적용 대상을 repo-server뿐 아니라 commit-server까지 명시합니다. Source Hydrator가 켜져 있으면 commit-server도 같은 공격 모델에 노출된다고 설명합니다.[^1]

commit-server가 클러스터에 존재하는지 여부는 조직마다 다릅니다. Source Hydrator는 beta이며 기본 off이고, enable하려면 `hydrator.enabled`와 commit-server 컴포넌트 활성화가 필요합니다.[^4]

Helm chart(argo-helm)를 쓰는 환경이라면 commit server에 `extraVolumes`, `extraVolumeMounts`를 넣을 수 있습니다. chart README가 commitServer에 이 옵션들을 제공한다고 명시합니다.[^11]

values.yaml 패치 예시는 아래처럼 잡습니다.

```yaml
repoServer:
  extraVolumes:
    - name: system-gitconfig
      configMap:
        name: argocd-system-gitconfig
        items:
          - key: gitconfig
            path: gitconfig
  extraVolumeMounts:
    - name: system-gitconfig
      mountPath: /etc/gitconfig
      subPath: gitconfig
      readOnly: true

commitServer:
  enabled: true  # Source Hydrator를 쓰는 경우에만
  extraVolumes:
    - name: system-gitconfig
      configMap:
        name: argocd-system-gitconfig
        items:
          - key: gitconfig
            path: gitconfig
  extraVolumeMounts:
    - name: system-gitconfig
      mountPath: /etc/gitconfig
      subPath: gitconfig
      readOnly: true
```

repoServer 쪽도 chart README에 다양한 설정 키가 있고, repoServer에 `env`, `extraArgs`, `extraContainers` 같은 확장 포인트가 제공됩니다.[^11]

### 4) “업그레이드하면 됨”이 아니라 “정책이 이미지 위에 얹힌다”가 운영 표준입니다

GHSA 패치 버전(3.4.19/3.5.13/3.6.7)부터는 이미지와 Argo CD가 실행하는 Git command 양쪽에서 “bare repo는 explicit일 때만 쓰도록” 구성했다고 설명합니다.[^1]

하지만 나는 이걸 “업그레이드하면 workaround는 빼도 된다”로 해석하지 않습니다.

- 조직은 커스텀 이미지, vendor 배포판, operator 기반 설치 등으로 인해 표준 이미지의 system config가 그대로 유지된다는 보장을 쉽게 잃습니다.
- repo-server/commit-server는 본질적으로 untrusted input(Git 저장소)을 처리하는 엔진이고, Git의 기본값은 Git 2.x에서는 `safe.bareRepository=all`입니다.[^7]

따라서 `safe.bareRepository=explicit`는 한 번의 incident response가 아니라, repo-server/commit-server에 대한 보안 베이스라인으로 고정하는 편이 맞습니다.

## 적용 검증: Git 버전, system config, 그리고 동작 probe

검증은 “설정이 들어갔다”와 “실제로 동작한다”를 분리하는 편이 낫습니다. Git은 버전이 낮으면 설정이 조용히 무시될 수 있고, 컨테이너 이미지 교체로 `/etc/gitconfig`가 바뀌는 경우도 있습니다.

### 1) Git 버전이 2.38 이상인지 확인

`safe.bareRepository`는 Git 2.38에 도입됐습니다.[^8]

```bash
kubectl -n argocd exec deploy/argocd-repo-server -c argocd-repo-server -- \
  git --version
```

예상 출력은 `git version 2.xx.y` 형태입니다.

### 2) system config에 값이 설정됐는지 확인

```bash
kubectl -n argocd exec deploy/argocd-repo-server -c argocd-repo-server -- \
  sh -c 'git config --system --get safe.bareRepository || true'
```

예상 출력은 `explicit`입니다.

Git 문서상 `safe.bareRepository`는 protected configuration에서만 존중된다고 했는데, system config가 대표적인 protected 영역이므로 이 위치에서 확인하는 것이 의미가 있습니다.[^7]

### 3) 동작 probe: bare repo를 암묵적으로 쓰는 경로가 막히는지 확인

의도는 단순합니다.

- `cd`로 bare repo 디렉터리 안에 들어간 뒤 Git이 bare repo를 암묵적으로 인식해 동작하는지(기존 기본값에서는 동작)
- `--git-dir`로 명시하면 동작하는지(정상 경로)

```bash
kubectl -n argocd exec deploy/argocd-repo-server -c argocd-repo-server -- sh -c '
  set -e
  rm -rf /tmp/probe.git
  git init -q --bare /tmp/probe.git

  echo "[1] implicit bare repo should be blocked" >&2
  (cd /tmp/probe.git && git rev-parse --is-bare-repository) && exit 1 || true

  echo "[2] explicit --git-dir should work" >&2
  git --git-dir=/tmp/probe.git rev-parse --is-bare-repository
'
```

예상 출력(성공 시)은 마지막 줄에 `true`가 찍히는 형태입니다. 첫 번째 테스트는 실패해야 정상이고, 실패 메시지는 Git 버전에 따라 다를 수 있습니다.

이 테스트가 GHSA에 직접적으로 연결되는 이유는, 공격 시나리오가 “worktree가 망가진 뒤 Git이 해당 디렉터리를 bare repo로 취급하면서 공격자가 커밋한 config를 읽는 경로”를 이용하기 때문입니다. `safe.bareRepository=explicit`는 그 암묵적 bare repo 취급을 원천적으로 줄입니다.[^1]

## 방어 계약: Git 정책 고정 + 저장소 스캔을 하나의 세트로 묶기

`safe.bareRepository=explicit`는 강력하지만, 이것만으로 “Git 저장소 입력값을 어떻게 취급할 것인가”라는 계약이 완성되지는 않습니다. 이번 GHSA는 repo-server/commit-server가 저장소 내부 파일을 **쓰기까지** 한다는 사실을 보여줬고, 이건 symlink류 취약점이 반복적으로 나올 수 있는 구조입니다.

나는 이 지점에서 플랫폼 팀과 앱 팀 사이에 아래 2개의 계약을 명확히 두는 편이 효과가 좋았습니다.

### 계약 A: 플랫폼 팀이 보장하는 것

1) repo-server/commit-server의 system Git configuration을 코드로 고정합니다.

- Argo CD는 global gitconfig를 지원하지 않고(`HOME=/dev/null`), `/etc/gitconfig`를 system configuration로 쓴다고 문서에 명시합니다.[^9]
- GHSA의 workaround도 이 경로(`/etc/gitconfig`)로 제시되어 있습니다.[^1]

2) Source Hydrator를 켠다면 commit-server까지 동일한 정책을 확장합니다.

- GHSA는 commit-server도 영향 범위에 포함하고, Source Hydrator 사용 시 commit-server까지 적용하라고 씁니다.[^1]

3) Git 버전 조건을 운영 표준에 포함합니다.

- `safe.bareRepository`는 Git 2.38에서 도입되었습니다.[^8]

### 계약 B: 앱 팀이 보장하는 것

1) Argo CD가 렌더링 대상으로 삼는 저장소(또는 Hydrator가 write하는 저장소)에 심볼릭 링크를 넣지 않습니다.

- GHSA는 `.git`로 향하는 symlink를 커밋해 두는 것 자체가 공격의 시작점이라고 적습니다.[^1]

2) 특히 Argo CD가 write할 수 있는 파일명에 대한 금지 규칙을 둡니다.

이번 GHSA에서 명시된 write 타겟은 다음과 같습니다.

- `kustomization.yaml` (inline Kustomize patches 사용 시)
- Helm dependency marker file (dependency 빌드 후)
- Source Hydrator 경로의 `hydrator.metadata`, `README.md`, `manifest.yaml`, `.gitattributes`[^1]

이 파일들이 symlink일 경우 write primitive가 `.git`으로 흐를 수 있다는 점이 취약점의 핵심이었습니다.

3) 저장소 merge gate 단계에서 symlink를 자동 스캔합니다.

사람 리뷰로 symlink를 잡는 것은 실패합니다. GitHub UI에서도 symlink는 파일처럼 보이고, diff에서 목적지를 제대로 인지하기 어렵습니다.

## 저장소 스캔 구현: “.git로 향하는 symlink”와 “Argo CD가 쓰는 파일”을 잡기

아래 스크립트는 “작업 디렉터리 내부의 symlink를 모두 순회하면서, 최종 해석 경로가 `.git` 디렉터리 내부로 들어가는지”를 검사합니다. 목표는 파일명을 추측하는 것이 아니라, symlink를 통한 `.git` 접근을 일반화해서 차단하는 것입니다.

Python으로 적는 이유는 CI에서 OS별 `readlink -f` 호환성 문제를 줄이기 위해서입니다.

```python
#!/usr/bin/env python3
# scripts/scan_symlinks_into_dotgit.py

import os
import sys
from pathlib import Path

ROOT = Path(sys.argv[1] if len(sys.argv) > 1 else ".").resolve()

# repo root 아래의 .git 디렉터리 자체는 보통 존재하지 않습니다(Argo CD가 clone한 워킹 카피에는 존재).
# 하지만 공격은 "clone 내부의 .git"로 향하는 symlink를 이용합니다.
# 개발자가 만든 저장소에는 .git이 없더라도, "어떤 symlink가 .git이라는 경로 세그먼트를 가리키는지"는 검사할 수 있습니다.

DENY_SEGMENT = ".git"

bad = []

for p in ROOT.rglob("*"):
    try:
        if not p.is_symlink():
            continue

        target = os.readlink(p)
        # 상대경로/절대경로 모두 처리
        resolved = (p.parent / target).resolve()

        # 1) 목적지 경로에 .git 세그먼트가 포함되면 차단
        #    (clone 기준으로는 .git 내부 overwrite가 문제이므로, 목적지가 .git 내부로 들어가는 형태를 거부)
        if DENY_SEGMENT in resolved.parts:
            bad.append((str(p.relative_to(ROOT)), target, str(resolved)))
            continue

        # 2) symlink가 ".git" 자체를 가리키는 경우도 차단
        if resolved.name == DENY_SEGMENT:
            bad.append((str(p.relative_to(ROOT)), target, str(resolved)))
            continue

    except OSError as e:
        bad.append((str(p.relative_to(ROOT)), "<unreadable>", f"error: {e}"))

if bad:
    print("Found symlinks resolving into .git paths:")
    for src, raw, resolved in bad:
        print(f"- {src} -> {raw} (resolved: {resolved})")
    sys.exit(1)

print("OK: no symlinks resolving into .git")
```

예상 출력은 다음 중 하나입니다.

- 정상: `OK: no symlinks resolving into .git`
- 실패: `Found symlinks resolving into .git paths:` 이하에 목록 출력

이 스캔은 GHSA-32j2-vqvw-hj3m에만 묶여 있지 않습니다. repo-server/commit-server가 로컬 clone에 write할 수 있는 구조에서는 “symlink를 따라가서 보호해야 할 경로를 덮어쓴다”는 패턴이 반복될 가능성이 높습니다.

## 트레이드오프: safe.bareRepository=explicit가 깨뜨릴 수 있는 것과, 깨뜨려야 하는 것

`safe.bareRepository=explicit`는 Git의 기본 동작 일부를 제한합니다. Git 문서도 “bare repository를 자주 쓰는 workflow라면 Git 3.0 이후에도 `all`로 유지해야 한다”는 식으로 경고합니다.[^7]

repo-server/commit-server에서는 오히려 이 제한이 장점으로 작동합니다.

- repo-server의 정상 동작은 worktree clone을 전제로 합니다.
- commit-server도 hydration을 위해 clone을 만들고, 특정 branch에 push하는 흐름이므로 bare repo를 암묵적으로 발견해 들어갈 이유가 없습니다.

다만 조직에서 Config Management Plugin을 쓰고, 그 plugin이 내부에서 bare repo를 다루며 `cd` 기반으로 Git을 호출하는 스크립트를 갖고 있다면 깨질 수 있습니다. 이런 경우는 plugin 내부에서 `--git-dir` 또는 `GIT_DIR`를 명시하도록 고쳐야 합니다. Git의 의도는 bare repo를 쓰려면 의도를 코드로 표현하라는 쪽에 가깝습니다.

또 다른 함정은 “/etc/gitconfig를 마운트하면 모든 Git 연산이 영향을 받는다”라고 과신하는 것입니다.

Argo CD는 일부 Git 연산을 go-git으로 수행할 수 있고, 이 경로는 gitconfig의 `credential.helper` 같은 설정을 읽지 않는다는 논의가 공개되어 있습니다. 즉 system gitconfig는 Git CLI 호출에만 영향을 주고, go-git 경로에는 직접적인 효과가 없을 수 있습니다.[^12]

이번 GHSA는 Git CLI가 repo 상태를 해석하는 과정에서 공격자-controlled config가 읽히며 명령 실행으로 이어지는 흐름이기 때문에 `safe.bareRepository`가 정확히 대응합니다. 반대로, go-git 기반 취약점이 따로 생긴다면 다른 완화가 필요해집니다. 그래서 정책 고정과 저장소 스캔을 한 세트로 두는 편이 낫습니다.

## 도입 판단 기준: “취약점 대응”이 아니라 “배포 엔진의 입력값 계약”으로 격상하기

이번 GHSA의 가치가 큰 이유는, 취약점의 workaround가 단순한 설정 한 줄이 아니라 Git의 보안 모델(implicit bare repo 발견을 막는 정책)을 repo-server/commit-server에 강제하는 형태로 정리되어 있다는 점입니다. Argo CD 팀도 패치에서 “Git을 explicit로 지정된 bare repo만 쓰게 설정했다”고 설명합니다.[^1]

나는 `safe.bareRepository=explicit`를 다음 기준에 해당하면 운영 표준으로 고정하는 쪽이 맞다고 봅니다.

- Argo CD가 운영하는 repo-server가 여러 팀의 저장소를 처리하고 있다.
- 저장소에 push 가능한 주체가 넓다(팀/봇/외주/협력사 포함).
- Source Hydrator를 쓰거나, 향후 쓸 가능성이 있다(즉 commit-server가 생길 수 있다).
- repo-server/commit-server가 접근하는 credentials(저장소 credential, Redis credential)가 환경 변수나 파일로 노출될 수 있다.

GitOps는 배포 엔진이 Git 입력값을 얼마나 엄격하게 해석하느냐에 의해 보안이 결정됩니다. 이번 건을 계기로 repo-server/commit-server의 Git 동작을 정책으로 고정하고, 저장소 스캔까지 포함한 계약으로 올려두는 편이 장기적으로 비용이 적게 듭니다.

## 참고 자료

- [Symlinks into .git let a repository run commands on the repo-server (GHSA-32j2-vqvw-hj3m)](https://github.com/argoproj/argo-cd/security/advisories/GHSA-32j2-vqvw-hj3m)
- [Argo CD Git Configuration 문서](https://argo-cd.readthedocs.io/en/stable/operator-manual/git_configuration/)
- [Argo CD Source Hydrator 문서](https://github.com/argoproj/argo-cd/blob/master/docs/user-guide/source-hydrator.md)
- [Argo CD Commit Server 제안 문서](https://argo-cd.readthedocs.io/en/latest/proposals/manifest-hydrator/commit-server/)
- [Git safe.bareRepository 설정 문서](https://github.com/git/git/blob/master/Documentation/config/safe.adoc)
- [Git v2.38 Release Notes](https://github.com/git/git/blob/master/Documentation/RelNotes/2.38.0.adoc)
- [Git BreakingChanges: safe.bareRepository 기본값 변경 배경](https://git-scm.com/docs/BreakingChanges.html)
- [argo-helm Argo CD chart README: repoServer/commitServer extraVolumes/extraVolumeMounts](https://github.com/argoproj/argo-helm/blob/main/charts/argo-cd/README.md)
- [Argo CD Dockerfile: git lfs install --system로 /etc/gitconfig 초기화](https://github.com/argoproj/argo-cd/blob/master/Dockerfile)
- [NVD: CVE-2026-159562](https://nvd.nist.gov/vuln/detail/cve-2026-159562)

[^1]: <https://github.com/argoproj/argo-cd/security/advisories/GHSA-32j2-vqvw-hj3m>
[^2]: <https://github.com/argoproj/argo-cd/blob/master/docs/operator-manual/architecture.md>
[^3]: <https://github.com/argoproj/argo-cd/blob/master/docs/operator-manual/high_availability.md>
[^4]: <https://github.com/argoproj/argo-cd/blob/master/docs/user-guide/source-hydrator.md>
[^5]: <https://argo-cd.readthedocs.io/en/latest/proposals/manifest-hydrator/commit-server/>
[^6]: <https://docs.aws.amazon.com/us_us/eks/latest/userguide/argocd-create-application.html>
[^7]: <https://github.com/git/git/blob/master/Documentation/config/safe.adoc>
[^8]: <https://github.com/git/git/blob/master/Documentation/RelNotes/2.38.0.adoc>
[^9]: <https://argo-cd.readthedocs.io/en/stable/operator-manual/git_configuration/>
[^10]: <https://github.com/argoproj/argo-cd/blob/master/Dockerfile>
[^11]: <https://github.com/argoproj/argo-helm/blob/main/charts/argo-cd/README.md>
[^12]: <https://github.com/argoproj/argo-cd/discussions/28436>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
