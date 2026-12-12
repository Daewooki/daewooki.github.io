---
title: "Podman auto-update 신뢰 경계 재설계 체크리스트"
description: "컨테이너 런타임보다 더 위험해질 수 있는 자동 업데이트 경로를 systemd·레이블 관점에서 다시 잠근다."
date: 2026-12-12 21:13:10 +0900
categories: ["Infrastructure", "Podman"]
tags: ["podman", "systemd", "container-security", "autoupdate", "hardening", "policy-as-code"]
render_with_liquid: false
---

Podman 다운로드 페이지가 최신 릴리스를 v6.2.1로 안내하고 있고[^1], GitHub 릴리스에서도 v6.2.1이 최신으로 올라와 있습니다[^2]. v6.2.1 자체는 bugfix 릴리스 성격이 강하지만, 최근 공개된 auto-update 관련 보안 이슈(CVE-2026-121885 / GHSA-55rm-rwr7-q2wr)가 v6.2.0에서 패치되었고[^3], 운영 현장에서는 런타임 업그레이드보다 **auto-update 경로**를 먼저 점검하는 편이 사고 방지에 더 직접적입니다.

내가 이 케이스를 위험하다고 보는 이유는 단순합니다. 컨테이너 런타임이 취약하다는 얘기가 아니라, 업데이트 자동화가 시스템 관리 영역(systemd)을 직접 건드리는 순간부터 공격 표면이 런타임 밖으로 확장되기 때문입니다. 이미지 풀링은 네트워크·레지스트리·정책(서명/다이제스트)·자격증명(auth.json)에 걸리고, 재시작은 systemd DBus 호출로 이어집니다. 이 연결부가 바로 신뢰 경계가 생기는 지점입니다.

## auto-update가 만드는 실행 경로: pull이 아니라 restart가 본체

Podman의 `podman auto-update`는 “이미지를 당겨서 컨테이너를 재생성”으로 끝나지 않습니다. 문서에 명확히 적혀 있듯, systemd 유닛 안에서 실행 중인 컨테이너/워크로드를 대상으로 하고, 업데이트가 감지되면 해당 컨테이너가 속한 systemd 유닛을 재시작해서 교체가 일어납니다[^4].

정리하면 데이터 흐름은 다음과 같습니다.

- 입력 1: 레지스트리(원격 이미지 다이제스트) 또는 로컬 스토리지(로컬 이미지 다이제스트)
- 입력 2: 컨테이너의 metadata(레이블/어노테이션) — auto-update 정책, systemd 유닛 식별
- 동작: pull/검증 → systemd 유닛 restart → unit 정의대로 새 컨테이너 실행

여기서 운영 사고는 pull 단계보다 restart 단계에서 더 자주 터집니다.

- 유닛 재시작이 곧 장애 전파입니다. 문서도 “같은 유닛/의존성으로 인해 필터에 매칭되지 않은 컨테이너도 재시작될 수 있다”고 말합니다[^4].
- rootful로 `podman-auto-update.service`가 돌아가는 환경이라면 “어떤 유닛을 재시작할 수 있나”가 곧 호스트 제어 권한과 연결됩니다.
- 결국 auto-update는 컨테이너 기능이라기보다 systemd orchestration 기능입니다.

그래서 이 글은 컨테이너 런타임 hardening보다 **신뢰 경계**(metadata → systemd restart)를 재설계하는 체크리스트에 집중합니다.

## CVE-2026-121885가 보여준 경계 붕괴: untrusted label → arbitrary unit restart

CVE-2026-121885 / GHSA-55rm-rwr7-q2wr의 핵심은 DoS 성격이지만, 운영 관점에서는 DoS만으로도 충분히 치명적입니다. GitHub Advisory Database의 요약은 “crafted metadata labels를 포함한 이미지를 통해 Podman auto-update가 어떤 systemd 서비스를 재시작할지 결정하는 과정이 부적절하게 신뢰되었다”는 것입니다[^5].

Podman 프로젝트 보안 권고(GHSA-55rm-rwr7-q2wr)는 조금 더 구체적으로 다음을 설명합니다.

- 컨테이너 시작 시 Podman이 image labels를 컨테이너로 복사한다.
- 이후 `podman auto-update`가 레이블을 기준으로 auto-update 활성화 여부와 “업데이트할 유닛”을 확인한다.
- 공격자는 이미지 config에 auto-update 관련 레이블을 심어두고, 사용자가 그 이미지를 실행하기만 하면 auto-update 타이머가 돌 때 임의의 systemd 유닛을 restart하도록 유도할 수 있다.
- 최악의 경우 root 권한으로 돌아가는 환경에서는 `poweroff.target` 같은 대상으로 가용성을 날릴 수 있다[^3].

영향 버전/패치 버전도 운영 체크리스트의 첫 항목으로 들어가야 합니다.

- Affected: `go.podman.io/podman/v6` 기준으로 `>= v1.8.2, < v6.2.0`
- Patched: v6.2.0
- v5.8 계열은 v5.8.10에서 패치[^3]

또한 이 권고는 패치 내용도 운영자 시각에서 이해하기 쉽게 적어놨습니다.

- “이미지에서 컨테이너로 레이블을 복사할 때 auto-update 관련 레이블을 무시하고 경고한다”[^3]

Red Hat의 CVE 페이지도 동일한 완화책을 제시합니다. 신뢰하지 않는 이미지에 대해 `podman image inspect`로 labels를 확인하고 `io.containers.autoupdate`, `PODMAN_SYSTEMD_UNIT`가 세팅돼 있지 않은지 보라고 합니다[^6].

이 취약점은 기능 자체를 막자는 결론이 아니라, 다음을 강제합니다.

1) auto-update가 “컨테이너의 것”이 아니라 “호스트의 것(systemd)”과 접합되는 순간부터, 이미지 metadata는 입력값 검증 대상으로 취급해야 한다.
2) systemd unit restart 대상은 기본적으로 allow-list 모델로 잠가야 한다.

## systemd 재시작 경로에서 생기는 신뢰 경계: unit name이 곧 권한이다

`podman auto-update`는 업데이트 후 “컨테이너를 재시작”하는 게 아니라 “유닛을 재시작”합니다[^4]. 그러면 논리적으로 다음 질문이 생깁니다.

- 이 컨테이너가 어떤 유닛에 속하는지, Podman은 어떻게 아는가?
- 그 유닛 문자열은 누가 통제하는가?

GHSA-55rm-rwr7-q2wr는 공격자가 이미지 레이블을 조작해 “업데이트할 유닛을 속이는” 시나리오를 명시합니다[^3]. 그리고 완화책에서 `PODMAN_SYSTEMD_UNIT` 레이블을 직접 언급합니다[^3].

즉, 운영자에게 중요한 건 “Podman이 내부적으로 어떤 키를 쓰나”가 아니라, 다음 사실입니다.

- auto-update가 참조하는 유닛 식별자는 컨테이너 metadata 어딘가에 저장된다.
- 그 metadata가 untrusted input(이미지 config 등)으로부터 오염될 수 있다.
- unit restart는 그 유닛이 가진 권한 범위로 즉시 연결된다.

여기서 rootless/system 유저 매니저의 차이가 실질적인 경계가 됩니다.

- rootless + `systemctl --user` 영역에서 auto-update를 돌리면, 기본적으로 user unit 범위 밖의 시스템 유닛을 재시작하기 어렵습니다.
- rootful + system instance에서 auto-update를 돌리면, 잘못된 유닛 문자열 하나가 곧 호스트 장애 조작입니다.

내 경우 “auto-update는 가능하면 rootless user instance에서만 허용”을 기본값으로 잡습니다. rootful이 필요하면(특정 네트워크/스토리지 이유) auto-update 자체를 끄고, 별도 파이프라인(서명 검증 + 점검 + 수동 재시작)으로 넘기는 편이 더 예측 가능합니다.

## 이미지 metadata 입력값 검증: label/annotation을 구성으로 승격시키면 안 된다

이번 이슈의 교훈은 간단합니다. 이미지 metadata는 데이터이지 구성(config)이 아닙니다. 그런데 auto-update는 metadata 일부를 구성처럼 취급해 systemd를 조작했습니다.

### 1) 이미지 레이블에서 차단해야 할 키

GHSA와 Red Hat CVE 문서가 직접 지목한 키는 최소 두 가지입니다.

- `io.containers.autoupdate`
- `PODMAN_SYSTEMD_UNIT`

패치(v6.2.0) 이후에는 “이미지에서 컨테이너로 복사할 때 무시 + 경고”가 들어갔다고 하지만[^3], 운영 정책은 패치보다 더 보수적으로 잡는 게 맞습니다.

- 패치가 있다고 해서, 그 입력값이 운영 환경에서 더 이상 의미가 없어졌다는 보장은 없습니다(하위 호환/분기/툴링).
- 이미지 provenance가 불확실하면(개인 레지스트리, 3rd party 이미지, 리패키징 이미지) “레이블이 없는지 확인”이 여전히 효과적인 사전 차단입니다.

권고에 나온 그대로 이미지 config를 확인합니다.

```bash
podman image inspect --format '{{.Config.Labels}}' quay.io/someone/suspicious:latest
```

여기서 결과에 위 두 키가 보이면, 그 이미지는 auto-update 파이프라인에 절대 태우지 않는 쪽이 안전합니다[^3].

### 2) 컨테이너 레이블에서 확인해야 할 키: enablement와 unit binding

`podman auto-update`는 컨테이너가 auto-update 대상으로 설정돼 있는지 레이블 또는 Quadlet의 `AutoUpdate=`로 판단합니다[^4]. Quadlet은 `AutoUpdate=registry`를 `--label io.containers.autoupdate=registry`로 매핑합니다[^7].

즉 “이미지 레이블은 거부, 컨테이너 레이블은 허용(단, 우리가 만든 것만)”이 운영적으로 자연스럽습니다.

컨테이너가 실제로 어떤 레이블을 가지고 있는지 확인합니다.

```bash
podman container inspect --format '{{json .Config.Labels}}' mysvc | jq .
```

여기서 `io.containers.autoupdate`가 의도치 않게 켜져 있는 컨테이너를 종종 봅니다. Quadlet 파일을 복사하면서 `AutoUpdate=`를 무심코 따라 붙였거나, 예전 `podman run --label` 옵션이 스크립트에 남아 있는 케이스가 많았습니다.

### 3) Kubernetes YAML annotation은 더 위험하다

Podman은 Kubernetes YAML에서 Podman-specific annotations로 auto-update 정책을 설정할 수 있습니다[^4]. 예를 들면 다음 키들입니다.

- `io.containers.autoupdate`
- `io.containers.autoupdate/$container`

문제는 YAML은 이미지보다 더 쉽게 흘러 들어온다는 점입니다.

- GitOps 리포지토리에서 외부 PR
- Helm values/템플릿에서 유입
- 운영자가 “배포 파라미터”로 취급하면서 보안 리뷰 없이 merge

따라서 YAML에서 저 키들을 “허용된 몇 개의 workload에만” 쓸 수 있게 정책으로 잠가야 합니다. 단순히 이미지 레이블만 막으면 절반만 막은 셈입니다.

## 운영 hardening: 유닛 화이트리스트·실행 사용자·정책 테스트

이 단계부터는 기능을 부정하지 않고, 기능이 가진 권한을 줄이는 방향입니다.

### 1) **유닛 화이트리스트**를 auto-update 앞단에 둔다

Podman의 auto-update는 기본적으로 “컨테이너가 가리키는 유닛을 재시작”합니다[^4]. 그러면 운영자는 유닛 이름을 통제해야 합니다.

가장 단순한 형태의 방어는 “업데이트 실행 전 dry-run으로 유닛 목록을 뽑고, allow-list와 대조해 하나라도 벗어나면 실패”입니다. `podman auto-update`는 `--dry-run`과 `--format json`을 지원합니다[^4].

아래는 system instance에서도 user instance에서도 쓸 수 있는 guard 스크립트 예시입니다.

```bash
#!/usr/bin/env bash
# /usr/local/sbin/podman-auto-update-guard
set -euo pipefail

ALLOWLIST_FILE=${ALLOWLIST_FILE:-/etc/podman-auto-update/units.allow}

if [[ ! -f "$ALLOWLIST_FILE" ]]; then
  echo "allowlist not found: $ALLOWLIST_FILE" >&2
  exit 2
fi

# 1) dry-run으로 계획된 업데이트 목록을 JSON으로 얻습니다.
plan_json=$(podman auto-update --dry-run --format json)

# 2) 유닛 추출 (빈 값은 방어적으로 실패)
units=$(echo "$plan_json" | jq -r '.[].Unit' | sort -u)

if [[ -z "$units" ]]; then
  echo "no units found in plan (nothing to do or metadata missing)" >&2
  exit 0
fi

# 3) allowlist 로드
mapfile -t allowed < <(grep -Ev '^\s*($|#)' "$ALLOWLIST_FILE" | sort -u)

# 4) 비교
bad=0
while read -r u; do
  if ! printf '%s\n' "${allowed[@]}" | grep -Fxq "$u"; then
    echo "DENY: unit not in allowlist: $u" >&2
    bad=1
  fi
done <<< "$units"

if [[ $bad -ne 0 ]]; then
  exit 13
fi

# 5) 통과하면 실제 업데이트 수행
podman auto-update --format json
```

allowlist 파일은 이런 식으로 운영자가 통제합니다.

```text
# /etc/podman-auto-update/units.allow
web.service
api.service
metrics.service
```

이 방식의 장점은 명확합니다.

- unit name을 입력값으로 취급하고 검증 단계로 격리합니다.
- Podman 내부 구현이 바뀌어도 결과 `.Unit`만 맞으면 정책은 유지됩니다.

한계도 있습니다.

- Podman 문서가 언급하듯 같은 유닛/의존성으로 인해 다른 컨테이너가 함께 재시작될 수 있습니다[^4]. allowlist를 “서비스 단위”로 잡으면 이 부작용은 감수해야 합니다.
- allowlist가 너무 세밀하면 운영 피로도가 올라가고, 너무 넓으면 보안 효과가 약해집니다.

내 결론은 “auto-update는 컨테이너 단위가 아니라 systemd 서비스 단위로 승인”이 맞습니다. 컨테이너는 바뀌어도 서비스는 운영 계약의 단위로 남습니다.

### 2) 실행 사용자/권한: rootless가 기본, rootful은 예외

`podman auto-update`는 systemd 유닛 재시작을 수행합니다[^4]. 그러면 어떤 systemd 매니저에 붙는지에 따라 권한이 갈립니다.

- rootless 환경에서는 `systemctl --user`로 돌리는 구성이 자연스럽습니다. 문서 예시도 user daemon reload 및 user 서비스 실행을 보여줍니다[^4].
- rootful 환경(system units)에서 auto-update를 돌리면, unit restart 권한이 곧 시스템 제어 권한이 됩니다. 이번 CVE의 최악 시나리오가 바로 이 경우입니다[^3].

운영 체크리스트는 다음 질문으로 시작해야 합니다.

- `podman-auto-update.service`가 system instance에서 실행되는가, user instance에서 실행되는가?
- 실행되는 UID는 누구인가?
- 그 UID가 재시작 가능한 유닛 범위는 어디까지인가?

단순 확인은 아래로 시작합니다.

```bash
systemctl status podman-auto-update.service
systemctl cat podman-auto-update.service
```

RHEL 문서는 `podman-auto-update.service`의 `ExecStart=/usr/bin/podman auto-update`를 그대로 보여줍니다[^8].

user instance라면:

```bash
systemctl --user status podman-auto-update.service
systemctl --user cat podman-auto-update.service
```

### 3) systemd sandboxing: auto-update 유닛을 공격자 모델로 잠근다

auto-update는 네트워크·스토리지·DBus(systemd)와 붙기 때문에 완전 격리는 불가능합니다. 그렇더라도 “호스트 파일시스템/커널 인터페이스 접근 축소”는 효과가 큽니다.

systemd의 hardening directive는 [systemd.exec](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec) 매뉴얼이 기준입니다. 예를 들어 `ProtectSystem=strict`는 전체 트리를 read-only로 마운트하는 강한 옵션이고, 예외는 `ReadWritePaths=` 등으로 지정합니다[^9].

아래는 system instance의 `podman-auto-update.service`에 drop-in으로 적용하는 예시입니다.

```ini
# /etc/systemd/system/podman-auto-update.service.d/10-hardening.conf
[Service]
# auto-update는 long-running daemon이 아니라도, privilege escalation 방어는 의미가 큽니다.
NoNewPrivileges=yes

PrivateTmp=yes
ProtectSystem=strict
ProtectHome=yes
ProtectKernelTunables=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes

# 레지스트리 통신이 필요하면 AF_INET/AF_INET6, systemd와 통신하려면 AF_UNIX는 필요합니다.
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6

# 구현/배포판에 따라 너무 빡세게 잡으면 podman pull이 깨질 수 있어 단계적으로 적용합니다.
# SystemCallFilter=는 환경별 튜닝이 필요합니다.
```

여기서 중요한 포인트는 “가능한 하드닝을 최대치로 넣기”가 아닙니다.

- auto-update가 실제로 해야 하는 행위(네트워크, 이미지 저장소 쓰기, systemd와 통신)를 기준으로 최소 권한을 설계해야 합니다.
- `ProtectSystem=strict`를 켜면 `/tmp`가 writable로 남을 수 있다는 식의 예외도 문서에 명시돼 있으니, 디렉터리 단위로 관찰하면서 조정해야 합니다[^9].

systemd hardening 자체는 예전에 쓴 systemd 운영 글들과 겹치는 내용이 많아서 반복하지 않겠습니다. 대신 auto-update 유닛은 “이미지 풀링 + systemd 조작”이라는 특수성이 있으니, 시스템 서비스 하드닝을 그대로 복붙하면 실패할 가능성이 높습니다.

- [systemd 안정 릴리스와 운영 기준: 백포트 vs 자체 업그레이드](https://daewooki.github.io/posts/systemd-stable-backport-vs-upgrade-policy/)
- [systemd v263-rc1의 execve 체크/정책 변화와 CI 선제 검증](https://daewooki.github.io/posts/systemd-263-rc1-execve-policy-ci/)

### 4) 정책 테스트: 사람이 보는 체크리스트를 CI에서 실패 조건으로 바꾼다

auto-update는 한 번 켜두면 “언제 실행됐는지”보다 “무슨 조건에서 위험해지는지”가 더 중요해집니다. 그래서 운영 체크리스트는 텍스트 문서로 두면 금방 무너집니다. policy-as-code가 필요합니다.

아래는 내가 실제로 적용하는 형태의 최소 테스트 스위트 예시입니다.

#### (A) Podman 버전 게이트

GHSA 기준으로 v6는 v6.2.0 미만이 affected이고 v6.2.0에서 patched입니다[^3]. 따라서 v6.2.1을 쓰는 환경이라도 “6.2.0 이상이어야 한다”는 게이트는 유지하는 게 맞습니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

ver=$(podman --version | awk '{print $3}')
# 아주 러프하지만, 운영에서 아예 미검증 버전을 걸러내는 1차 필터로는 충분합니다.
python3 - <<'PY'
import os
from packaging.version import Version
ver=os.environ['VER']
if Version(ver) < Version('6.2.0'):
    raise SystemExit(f'Podman too old for auto-update policy: {ver}')
print(f'OK podman version: {ver}')
PY
```

실행:

```bash
VER="$ver" ./policy/check_podman_version.sh
```

#### (B) 이미지 레이블 금지 키 검증

GHSA와 Red Hat이 제시한 완화책을 그대로 자동화합니다[^3][^6].

```bash
#!/usr/bin/env bash
# policy/deny_image_labels.sh
set -euo pipefail

img="$1"
labels=$(podman image inspect --format '{{json .Config.Labels}}' "$img")

# 이미지에 Labels 자체가 없는 경우 null이 나올 수 있어 방어적으로 처리합니다.
if [[ "$labels" == "null" ]]; then
  exit 0
fi

echo "$labels" | jq -e 'has("io.containers.autoupdate") | not' >/dev/null \
  || { echo "DENY: image sets io.containers.autoupdate: $img" >&2; exit 10; }

echo "$labels" | jq -e 'has("PODMAN_SYSTEMD_UNIT") | not' >/dev/null \
  || { echo "DENY: image sets PODMAN_SYSTEMD_UNIT: $img" >&2; exit 11; }
```

#### (C) 컨테이너 레이블 정책: auto-update 허용 대상만 enable

운영 중인 컨테이너 전체를 검사해 “auto-update enable 컨테이너 수가 정책 범위 안인지”를 확인합니다.

```bash
#!/usr/bin/env bash
# policy/audit_running_containers.sh
set -euo pipefail

# 운영 계약: auto-update는 *이 프리픽스*의 서비스만 허용
UNIT_PREFIX_RE='^(web|api|metrics)\.service$'

# 업데이트 대상 컨테이너 목록 (json)
json=$(podman ps --format json)

# 컨테이너별로 inspect해서 label을 보는 건 비용이 크니,
# 여기서는 예시로 이름 기반으로 좁힌 뒤 inspect합니다.

names=$(echo "$json" | jq -r '.[].Names[]' | sort -u)

bad=0
while read -r name; do
  labels=$(podman container inspect --format '{{json .Config.Labels}}' "$name")
  au=$(echo "$labels" | jq -r '."io.containers.autoupdate" // empty')

  if [[ -n "$au" ]]; then
    unit=$(echo "$labels" | jq -r '."PODMAN_SYSTEMD_UNIT" // empty')

    # unit 값이 비어 있으면 auto-update 자체가 실패하거나 이상 동작으로 이어질 수 있습니다.
    if [[ -z "$unit" ]]; then
      echo "DENY: autoupdate enabled but unit label missing: $name" >&2
      bad=1
      continue
    fi

    if ! [[ "$unit" =~ $UNIT_PREFIX_RE ]]; then
      echo "DENY: unit not allowed: container=$name unit=$unit" >&2
      bad=1
    fi
  fi

done <<< "$names"

exit $bad
```

여기서 `PODMAN_SYSTEMD_UNIT`를 inspect하는 이유는, 이번 이슈의 핵심이 “unit binding이 metadata에 저장되어 있고 그게 악용될 수 있다”는 점이기 때문입니다[^3].

## 현실적인 구성 예시: Quadlet + auto-update + allowlist guard

`podman auto-update`는 systemd unit 기반이 전제입니다[^4]. 운영에서 지금 시점의 기본값은 Quadlet로 잡는 편이 낫습니다. Quadlet의 `AutoUpdate=`는 공식 문서에 있고, `AutoUpdate=registry`가 `io.containers.autoupdate=registry` 레이블로 매핑된다는 것도 명시돼 있습니다[^7].

여기서는 장난감 예제가 아니라 “로그를 남기고, 헬스체크를 하고, auto-update는 켜지만 unit restart는 통제”하는 형태로 구성합니다.

### 1) Quadlet 파일 작성

```ini
# ~/.config/containers/systemd/api.container
[Container]
Image=quay.io/acme/api:stable
ContainerName=acme-api

# 애플리케이션 실행
Exec=/usr/local/bin/api-server

# auto-update
AutoUpdate=registry

# 운영에서 흔히 필요한 기본 옵션들(예시)
Environment=PORT=8080
PublishPort=8080:8080

# SDNOTIFY를 쓰면 rollback 판단이 더 정확해집니다.
# podman auto-update도 sdnotify 기반 실패 감지를 권장합니다.
# (애플리케이션이 systemd-notify를 호출하거나 바인딩을 사용해야 의미가 있습니다.)
SDNotify=container
```

`AutoUpdate=registry`는 fully-qualified image reference를 요구합니다[^4]. 여기서 `quay.io/...`처럼 registry까지 명시한 이유가 그 운영 계약입니다.

### 2) systemd user daemon reload 및 서비스 기동

문서 예시 흐름을 따릅니다[^4].

```bash
systemctl --user daemon-reload
systemctl --user enable --now api.service
```

컨테이너가 떠 있는지 확인합니다.

```bash
podman ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}"
```

예상 출력(예시):

```text
NAMES      IMAGE                  STATUS
acme-api   quay.io/acme/api:stable Up 10 seconds
```

### 3) auto-update timer 활성화

`podman auto-update`는 기본적으로 `podman-auto-update.service`/`.timer`를 제공합니다[^4]. 타이머는 자정에 트리거된다고 문서에 명시돼 있습니다[^4].

```bash
systemctl --user enable --now podman-auto-update.timer
```

### 4) dry-run으로 실제 재시작 대상 유닛 확인

이 단계는 운영에서 거의 필수입니다. `--dry-run`과 `--format`은 공식 옵션입니다[^4].

```bash
podman auto-update --dry-run --format "{{.Unit}} {{.Image}} {{.Updated}}"
```

예상 출력(예시):

```text
api.service quay.io/acme/api:stable pending
```

여기서 `.Unit`가 내가 기대한 유닛인지 확인합니다. 이게 “사람이 보는 마지막 안전장치”가 아니라, 앞에서 만든 allowlist guard로 자동화돼야 합니다.

## v6 계열에서 같이 점검할 운영 부채: import path 변경과 내부 툴링 영향

이 글의 중심은 auto-update지만, v6 계열로 넘어오면서 운영팀/플랫폼팀이 같이 겪는 문제 하나가 있습니다. Go로 Podman bindings를 쓰는 내부 도구(예: 이미지 프리플라이트 체크, 릴리스 승인, 배포 도구)가 있다면 import path가 바뀌었습니다.

릴리스 노트에는 Podman import path가 `github.com/containers/podman/v5`에서 `go.podman.io/podman/v6`로 바뀌었다고 명시돼 있습니다[^10]. 실제 `go.mod`도 `module go.podman.io/podman/v6`입니다[^11].

이게 왜 auto-update 점검과 연결되냐면, 많은 조직에서 “auto-update 대상 이미지/유닛/서명 정책”을 검증하는 부분을 Go 기반 내부 도구로 만들어두기 때문입니다. 런타임을 업데이트했는데 내부 검증기가 import path 문제로 깨져서 배포 파이프라인의 검증이 무력화되는 경우를 몇 번 봤습니다.

즉, v6.2.1로 런타임만 올려서 CVE 패치만 챙기고 끝내면 불완전합니다.

- 런타임 패치로 “이미지 레이블 복사” 경로는 막혔을 수 있습니다[^3].
- 하지만 운영자가 구축해 둔 “사전 차단 정책”이 import path/의존성 문제로 꺼져 있으면 전체 방어가 빈약해집니다.

## 지금 시점의 결론: auto-update는 편의가 아니라 신뢰 경계 설계다

v6.2.1이 최신 릴리스로 배포되고 있고[^1], auto-update가 잘 돌아가는 환경을 쉽게 만들 수 있게 문서/Quadlet 예시도 잘 정리돼 있습니다[^4]. 그런데 CVE-2026-121885가 드러낸 건, 이 기능이 단순히 컨테이너 편의 기능이 아니라 “metadata를 매개로 systemd를 조작하는 경로”라는 사실입니다[^5].

운영 체크리스트의 우선순위는 다음 순서가 맞습니다.

- 패치 버전 게이트(v6.2.0 이상 / v5.8.10 이상)로 취약 경로를 구조적으로 제거[^3]
- 이미지/YAML metadata를 입력값으로 보고 금지 키를 검증[^6]
- systemd restart 대상은 allowlist로 승인 단위를 서비스로 고정
- 가능하면 rootless user instance로 권한 경계를 강제
- 마지막으로 systemd hardening과 정책 테스트로 반복 가능하게 잠금

이 순서를 지키면, auto-update는 운영의 편의 기능이 아니라 통제 가능한 배포 메커니즘으로 남고, 그렇지 않으면 단 한 번의 메타데이터 오염으로 호스트 가용성까지 같이 흔들리게 됩니다.

## 참고 자료

- [Podman GitHub Releases](https://github.com/podman-container-tools/podman/releases)
- [Podman 다운로드](https://podman.io/downloads)
- [podman-auto-update(1)](https://docs.podman.io/en/latest/markdown/podman-auto-update.1.html)
- [podman-systemd.unit(5)](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html)
- [GHSA-55rm-rwr7-q2wr](https://github.com/podman-container-tools/podman/security/advisories/GHSA-55rm-rwr7-q2wr)
- [CVE-2026-121885 (GitHub Advisory DB)](https://github.com/advisories/GHSA-7fhf-8vg3-7vrp)
- [Red Hat CVE-2026-121885](https://access.redhat.com/security/cve/cve-2026-121885)
- [Podman RELEASE_NOTES.md](https://fossies.org/linux/podman/RELEASE_NOTES.md)
- [Podman go.mod](https://github.com/podman-container-tools/podman/blob/main/go.mod)
- [systemd.exec](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec)
- [RHEL: porting containers to systemd](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/building_running_and_managing_containers/porting-containers-to-systemd-using-podman)

[^1]: <https://podman.io/downloads>
[^2]: <https://github.com/podman-container-tools/podman/releases>
[^3]: <https://github.com/podman-container-tools/podman/security/advisories/GHSA-55rm-rwr7-q2wr>
[^4]: <https://docs.podman.io/en/latest/markdown/podman-auto-update.1.html>
[^5]: <https://github.com/advisories/GHSA-7fhf-8vg3-7vrp>
[^6]: <https://access.redhat.com/security/cve/cve-2026-121885>
[^7]: <https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html>
[^8]: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/building_running_and_managing_containers/porting-containers-to-systemd-using-podman>
[^9]: <https://www.freedesktop.org/software/systemd/man/latest/systemd.exec>
[^10]: <https://fossies.org/linux/podman/RELEASE_NOTES.md>
[^11]: <https://github.com/podman-container-tools/podman/blob/main/go.mod>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
