---
title: "GitHub Release Downloads 장애가 드러낸 배포 파이프라인 단일 의존성"
description: "Release asset 다운로드가 간헐적으로 실패할 때, clone은 멀쩡한데 CI/CD가 멈추는 경로와 미러·캐시·대체 배포 경로 런북을 정리합니다."
date: 2026-12-03 05:28:18 +0900
categories: ["News", "Tools"]
tags: ["github", "releases", "cicd", "resilience", "caching", "circuit-breaker"]
render_with_liquid: false
---

## 사건 요약: 618로 흔들린 Release Downloads (2026-12-01)

GitHub Status에 **Intermittent Issues with Release Downloads** 사건이 기록됐습니다. GitHub Status API 기준으로 사건의 시작 시각은 2026-12-01 18:47 UTC, 종료(Resolved)는 2026-12-01 20:27 UTC이며, 상태 업데이트 본문에는 “release assets fetch 시 intermittent 618 response code”가 명시돼 있습니다.[^1]

KST로 바꾸면 이 사건은 2026-12-02 03:47 KST(Investigating 시작)부터 05:27 KST(Resolved) 사이에 해당합니다(UTC+9). 파이프라인이 아침 시간대에 돌아가는 조직이라면, “전날 밤(UTC) 사건이 다음날 새벽(KST)에 CI를 멈추게” 만드는 형태로 체감됐을 가능성이 큽니다.[^1]

Status 업데이트의 흐름은 단순합니다.

- 18:47 UTC: impacted performance 조사 시작[^1]
- 18:47 UTC: Release asset fetch에 intermittent 618 발생 공지[^1]
- 19:19 UTC: mitigation 적용, release download success rate 회복 모니터링[^1]
- 19:38 UTC: degradation mitigated, 안정성 모니터링[^1]
- 20:27 UTC: Resolved, RCA는 추후 공유 예정[^1]

여기서 중요한 부분은 원인(RCA)이 아니라 “**release asset 다운로드**라는 특정 기능이 간헐적으로 실패했을 때, 많은 팀의 CI/CD가 그대로 멈출 수 있다”는 점입니다. 이 타입은 Git clone/checkout은 정상인데(소스는 내려받힘), 빌드/배포에 필요한 바이너리만 못 내려받는 형태로 재현됩니다.

같은 사건을 StatusGator 같은 2차 집계 서비스에서 보면, 탐지 시각과 duration이 GitHub 공식 타임라인과 다르게 보일 때가 있습니다(집계 주기, 상태 변경 감지 방식 차이). 이 글에서는 런북 작성이 목적이므로, 시간축은 GitHub Status API를 기준으로 잡는 편이 안전합니다.[^2]

## 왜 clone은 되는데 release asset만 안 내려받아지나

GitHub “소스 코드 접근”과 “Release asset 다운로드”는 겉으로는 같은 github.com 도메인을 쓰는 것처럼 보이지만, 실제로는 경로와 인프라 계층이 다를 수 있습니다. 운영 관점에서 가장 곤란한 유형은 아래 조합입니다.

- `actions/checkout`(git clone, fetch)는 정상
- `curl -L https://github.com/<org>/<repo>/releases/download/...` 형태의 asset 다운로드만 간헐 실패

Release asset을 내려받는 경로는 최소한 두 부류로 나뉩니다.

1) 브라우저/CI가 `browser_download_url`로 직접 내려받는 경로

- GitHub REST API에서 release asset 메타데이터를 조회하면 `browser_download_url`이 제공됩니다.[^3]

2) REST API로 asset 바이너리를 내려받는 경로

- GitHub는 release asset을 REST API로도 내려받을 수 있고, 이때 `Accept: application/octet-stream` 헤더를 사용하라고 문서에 명시합니다.[^4]

이 차이는 단순한 구현 디테일이 아니라, 장애 대응에서 선택지를 하나 더 만들어 줍니다.

- `browser_download_url`이 흔들려도, API 경유 다운로드는 멀쩡할 수 있고(혹은 반대),
- API 경유 다운로드는 인증 토큰을 붙여서 anonymous 트래픽 경로를 피할 수 있습니다.

실제로 GitHub는 2026-11-08의 다른 사건에서 “unauthenticated 요청의 오류율 상승”을 설명하며, release asset download 실패율이 unauthenticated 전체 실패율보다 훨씬 컸다고 수치로 남겼습니다(unauthenticated 요청 11.3% 실패 vs release asset download 요청 46.1% 실패). 즉, Release asset 다운로드는 인프라 경로상 약한 고리일 가능성이 높습니다.[^1]

또한 같은 사건 스트림에는 “anonymous call이면 CI jobs와 release downloads가 504 Gateway Timeout으로 실패할 수 있다”는 문구도 있습니다. 이 문구는 ‘토큰 없이 받는 다운로드’를 기본값으로 둔 파이프라인이 더 취약할 수 있다는 힌트입니다.[^1]

## 장애가 CI/CD를 멈추게 만드는 전형적인 경로

Release asset 장애는 사용자가 브라우저에서 다운로드 버튼을 누르는 UX 문제로 끝나지 않습니다. CI/CD에서는 다음 형태로 시스템적인 정지가 발생합니다.

### 1) “빌드에 필요한 도구”가 Release asset에 매달려 있을 때

예를 들면 이런 것들입니다.

- `protoc`, `buf`, `helm`, `terraform`, `grpcurl` 같은 CLI
- 사내에서 만들어 배포하는 codegen 바이너리, schema bundle, 정책 번들
- 특정 버전의 headless browser, 드라이버 바이너리

팀 내부에서는 “버전 고정이 편하고, GitHub Release에 올리면 CDN처럼 빨리 받겠지”라는 합리화로 시작하지만, CI의 관점에서는 외부 단일 의존성이 됩니다.

### 2) 캐시가 평소에는 문제를 숨기다가, cache miss 순간에 파이프라인을 멈춘다

대부분의 파이프라인은 ‘매번 다운로드’가 아니라 ‘필요할 때만 다운로드’입니다.

- runner 이미지에 이미 도구가 들어있음
- job-level cache가 살아있음
- 이전 step이 artifact로 넘겨줌

그러다 어느 날 lockfile이 바뀌거나, runner가 바뀌거나, 캐시가 eviction 되면(특히 새 브랜치/새 러너 풀) 갑자기 외부 fetch가 발생하고, 그 순간 외부 장애가 바로 파이프라인 정지로 번역됩니다.

이 현상은 내가 예전에 썼던 “자동화”를 넘어 “신뢰 가능한 배포”로 가는 얘기와 맞닿아 있습니다. 캐시/재시도/대체 경로는 속도 최적화가 아니라 신뢰성 제어 장치입니다.

- [GitHub Actions CI/CD 파이프라인: “자동화”를 넘어 “신뢰 가능한 배포”까지](https://daewooki.github.io/posts/2025-github-actions-cicd-2/)

### 3) 소스 clone은 정상이라 더 늦게 발견한다

clone이 실패하면 대부분 개발자가 즉시 알아차립니다. 반면 release asset 다운로드는 “특정 job”에서만 실행될 수 있습니다.

- main 브랜치에서만
- nightly에서만
- deploy job에서만

즉, 장애는 이미 시작됐는데 개발 조직은 한참 뒤에야 알 수 있습니다. 그리고 늦게 알수록 이미 큐에 쌓인 job들이 한꺼번에 실패하며 비용도 같이 튑니다.

## 재시도는 약이지만, 잘못 쓰면 재난 증폭기다

Release asset 다운로드 실패에 대한 1차 반응은 보통 retry입니다. 여기서 설계를 잘못하면 **재시도 폭풍**으로 변합니다.

- 모든 job이 같은 시간에 시작
- 모두가 같은 URL을 동시에 다운로드
- 네트워크/캐시 계층이 이미 불안정한데, retry가 부하를 더함

이 주제는 AWS Well-Architected에서도 아주 직접적으로 경고합니다. retry는 도움이 되지만, 무제한/무작정 retry는 작은 장애를 큰 장애로 키울 수 있고, exponential backoff + jitter + 최대 시도 횟수/시간 제한을 권장합니다. 또 “스택 여러 레이어에서 동시에 retry하면 storm이 된다”는 안티패턴을 명시합니다.[^5]

Google SRE 책에서도 cascading failure 맥락에서 retry가 overload를 증폭시키는 전형적인 패턴이라고 설명하고, randomized exponential backoff를 명시합니다.[^6]

여기서 실전적으로 중요한 결론은 3개입니다.

1) retry는 “한 레이어”에서만 한다

- bash 스크립트에서 retry하는데, HTTP client도 retry하고, workflow도 재시작 정책이 있으면 retry가 곱으로 늘어납니다.

2) backoff + jitter + cap을 반드시 넣는다

- 고정 1초 sleep retry는 동시성을 오히려 정렬시킵니다.

3) retry 대상으로 삼을 status code를 분리한다

- 401/403/404는 retry해도 안 낫습니다.
- 429/5xx/timeout/일부 vendor-specific code(이번 사건의 618처럼)는 retry 후보입니다.

curl만으로 처리하는 경우도 많아서, curl이 제공하는 retry 옵션을 정확히 알고 있어야 합니다. curl은 `--retry`를 지원하고, 지수 backoff를 기본으로 사용하며, `Retry-After`를 존중합니다.[^7]

다만 curl 문서에서 `--retry-all-errors`는 “sledgehammer”라고 경고합니다. 나는 이 경고를 동의하는 쪽입니다. download는 idempotent라서 위험이 덜하지만, 무차별 retry는 원인 분리를 흐리게 하고, 4xx까지 죄다 retry하면 오히려 탐지 신호가 늦어질 수 있습니다.[^7]

## GitHub Release를 원본으로 쓰더라도 단일 의존성을 피하는 배포 경로

나는 GitHub Release 자체를 무조건 쓰지 말자는 입장은 아닙니다. GitHub 문서도 release에 바이너리 asset을 붙이는 것을 기본 기능으로 안내하고, release의 총 크기나 bandwidth에 제한이 없다고 명시합니다.[^8]

문제는 “내 파이프라인이 그것만 바라보는 구조”입니다. 대안은 크게 3계열입니다.

### 1) Mirror: S3/Blob Storage에 미러를 둔다

가장 단순하고 강력합니다.

- 원본: GitHub Release asset
- 미러: S3(+CloudFront), Azure Blob(+CDN), GCS(+Cloud CDN)

장점

- 장애 도메인이 분리됩니다.
- 사내 egress 제어/캐시 정책을 세밀하게 걸 수 있습니다.
- checksum 검증을 붙이면 supply chain 방어도 같이 올라갑니다.

단점

- 미러 갱신 자동화(동기화 job)가 필요합니다.
- 사내에서 “배포 스토리지”를 운영하게 됩니다.

나는 “자주 바뀌지 않는 빌드 툴체인 바이너리”는 이 방식이 가장 납득 가능한 비용이라고 봅니다.

### 2) Package Registry: GitHub Packages를 배포 채널로 승격한다

Release asset은 사람이 클릭해서 받는 UX는 좋지만, CI 관점에서는 패키지 레지스트리 쪽이 더 맞습니다.

- npm/pypi/maven/nuget 등 언어 레지스트리
- Container registry (GHCR)

GitHub Packages 문서에는 “GitHub Actions가 `GITHUB_TOKEN`으로 패키지를 다운로드하면 data transfer가 usage에 잡히지 않는다”는 설명이 있습니다. 즉, Actions에서 쓰는 아티팩트라면 GitHub 내부 경로에서 효율이 좋아질 수 있습니다.[^9]

다만 이 방식은 “패키지화”가 가능한 대상에만 적용됩니다. 단일 파일 바이너리 배포는 여전히 awkward할 수 있습니다.

### 3) OCI Artifact: 바이너리를 OCI registry에 artifact로 푸시한다

이건 최근 몇 년간 현실적인 선택지가 됐습니다.

- Docker Hub는 OCI artifact를 지원한다고 문서화했고, `oras push` 예시를 제공합니다.[^10]
- ORAS 문서는 remote registry로 GitHub Container Registry를 예시로 들면서 registry를 범용 artifact 저장소로 쓰는 방법을 제공합니다.[^11]

장점

- 배포/캐시/프록시(Nexus, Artifactory, Harbor)가 OCI 단위로 성숙해 있습니다.
- digest 기반 식별이 자연스럽습니다.

단점

- 팀 내 학습 비용이 있습니다.
- 런타임/도구(oras, registry 정책)가 추가됩니다.

나는 “컨테이너 이미지를 이미 쓰고 있고, 레지스트리 프록시 운영 경험이 있는 팀”이라면 OCI artifact 쪽으로 가는 게 장기적으로 정리감이 좋다고 봅니다.

## 런북: Release asset 다운로드 실패가 CI/CD를 멈출 때의 체크리스트

이 섹션은 재현과 완화를 위한 체크리스트입니다. 618이든 5xx든 형태가 같으면 그대로 적용됩니다.

### A. 지금 이게 우리 문제인지, GitHub 쪽 문제인지 빠르게 가른다

1) job log에서 HTTP status code를 추출합니다.

- `curl`이면 `-w '%{http_code}'`를 붙여서 항상 코드가 남게 만듭니다.
- GitHub Status에서 언급된 vendor-specific code(이번엔 618)는 “retry 후보”로 분류합니다.[^1]

2) GitHub Status API로 incident 유무를 확인합니다.

GitHub는 Statuspage 기반이라 JSON API를 제공합니다. endpoints 목록이 공식 문서에 있습니다.[^12]

```bash
curl -fsSL https://www.githubstatus.com/api/v2/summary.json | jq '.incidents[] | {name,status,created_at,updated_at}'
```

이 결과가 “Release Downloads” 계열 incident와 맞물리면, 불필요한 내부 디버깅 시간을 줄입니다.

3) 동일 다운로드를 로컬/다른 네트워크에서 재현해 봅니다.

- 특정 리전에만 발생할 수 있습니다(GitHub가 영향을 받은 region을 항상 명시하진 않습니다).[^13]
- runner가 특정 NAT IP를 공유하는 구조면, 그 IP 대역만 문제가 될 수도 있습니다.

### B. 즉시 완화: 재시도 정책을 안전하게 고친다

1) retry는 “다운로드 함수 1곳”으로 모읍니다.

AWS Well-Architected가 지적하는 retry storm의 흔한 원인이 “여러 레이어 retry 중첩”입니다. workflow 재시작, 스크립트 retry, HTTP client retry를 동시에 켜지 않습니다.[^14]

2) exponential backoff + jitter + cap

- cap은 “최대 시도 횟수” 또는 “총 소요 시간” 둘 중 하나는 반드시 둡니다.
- GitHub Actions처럼 동시 실행이 기본인 환경에서는 jitter가 특히 중요합니다.[^14]

3) 동시성을 낮춥니다.

- 같은 repo의 여러 job이 같은 바이너리를 동시에 받지 않게 “다운로드 전용 job”을 만들고 artifact로 전달하는 구조가 가장 깔끔합니다.

### C. 즉시 우회: fallback 경로를 태운다

우회 경로는 런북에 “우회 조건”까지 포함해야 합니다.

- N회 실패하면 mirror로 전환
- GitHub Status에 해당 incident가 open이면 mirror로 고정
- 특정 status code(618/504/5xx)일 때만 mirror

여기서 중요한 포인트는 circuit breaker의 형태를 가져가는 겁니다. 연속 실패 상황에서 계속 GitHub를 두드리면, 내 파이프라인만 힘든 게 아니라 상대 시스템 회복에도 방해가 됩니다. Circuit breaker는 의존성이 불안정할 때 연쇄 붕괴를 막기 위한 패턴으로 잘 알려져 있습니다.[^15]

### D. 재발 방지: 캐시/미러/대체 채널을 구조로 박는다

1) Actions cache로 “외부 바이너리 fetch”를 캐시한다

`actions/cache`는 key/restore-keys, cache-hit, repo당 10GB 제한과 eviction 규칙을 문서화하고 있습니다.[^16]

2) 캐시와 무관하게 checksum 검증을 기본값으로 둔다

GitHub release asset 메타데이터에는 `digest`(예: sha256)가 포함됩니다. 즉, “다운로드 후 digest 검증”은 충분히 자동화할 수 있습니다.[^3]

3) anonymous download를 기본값으로 두지 않는다

GitHub가 다른 사건에서 “anonymous call이면 CI jobs와 release downloads가 504로 실패할 수 있다”는 문구를 남긴 적이 있습니다. 토큰을 붙인 API 다운로드 경로를 우회 옵션으로 준비해 두면, 장애면적을 줄일 수 있습니다.[^1]

## 실제 구성 예시: GitHub → 캐시 → S3 미러 + backoff/jitter + circuit breaker

여기서는 “릴리스 바이너리 하나”를 받아서 빌드에서 쓰는 상황을 가정합니다.

- 1차: GitHub Release asset
- 2차: GitHub REST API download (token 기반)
- 3차: S3 mirror
- 로컬 캐시: Actions cache

### 1) 다운로드 스크립트 (Python + httpx)

의존성

- Python 3.12+
- `pip install httpx==0.28.1`

설치

```bash
python -m venv .venv
. .venv/bin/activate
pip install httpx==0.28.1
```

`fetch_asset.py`

- 기능
  - GitHub URL에서 먼저 시도
  - 실패 시 status code를 보고 retry/backoff
  - 일정 횟수 이상 실패하면 circuit breaker를 열고(해당 실행 동안) mirror로 전환
  - `--sha256`로 무결성 검증

```python
#!/usr/bin/env python3
import argparse
import hashlib
import os
import random
import sys
import time
from dataclasses import dataclass

import httpx

TRANSIENT_HTTP = {408, 425, 429, 500, 502, 503, 504, 522, 524, 598, 599, 618}

@dataclass
class AttemptResult:
    ok: bool
    status_code: int | None
    err: str | None

def sha256_file(path: str) -> str:
    h = hashlib.sha256()
    with open(path, "rb") as f:
        for chunk in iter(lambda: f.read(1024 * 1024), b""):
            h.update(chunk)
    return h.hexdigest()

def download_once(client: httpx.Client, url: str, out_path: str, headers: dict[str, str]) -> AttemptResult:
    try:
        with client.stream("GET", url, headers=headers, follow_redirects=True, timeout=60.0) as r:
            status = r.status_code
            if status >= 400:
                return AttemptResult(False, status, f"http {status}")

            tmp = out_path + ".tmp"
            with open(tmp, "wb") as f:
                for chunk in r.iter_bytes():
                    f.write(chunk)
            os.replace(tmp, out_path)
            return AttemptResult(True, status, None)
    except Exception as e:
        return AttemptResult(False, None, repr(e))

def backoff_sleep(attempt: int, base: float, cap: float) -> None:
    # full jitter: sleep = random(0, min(cap, base * 2^attempt))
    upper = min(cap, base * (2 ** attempt))
    time.sleep(random.random() * upper)

def main() -> int:
    p = argparse.ArgumentParser()
    p.add_argument("--primary", required=True)
    p.add_argument("--api", required=False)
    p.add_argument("--token", required=False)
    p.add_argument("--mirror", required=False)
    p.add_argument("--out", required=True)
    p.add_argument("--sha256", required=True)
    p.add_argument("--max-attempts", type=int, default=8)
    p.add_argument("--base", type=float, default=0.5)
    p.add_argument("--cap", type=float, default=20.0)
    args = p.parse_args()

    expected = args.sha256.lower()
    breaker_open = False

    headers_primary: dict[str, str] = {}
    headers_api: dict[str, str] = {}

    # API download은 GitHub 문서대로 octet-stream을 받는 헤더를 둔다.
    # (요지는 “API download 경로를 준비해 둘 것”이지, 이 코드가 만능이라는 뜻은 아니다.)
    if args.token:
        headers_api["Authorization"] = f"Bearer {args.token}"
    headers_api["Accept"] = "application/octet-stream"

    with httpx.Client(http2=True) as client:
        for attempt in range(args.max_attempts):
            if os.path.exists(args.out):
                got = sha256_file(args.out)
                if got == expected:
                    print(f"OK (cached): {args.out}")
                    return 0
                else:
                    os.remove(args.out)

            if breaker_open and args.mirror:
                print("circuit-open -> mirror")
                r = download_once(client, args.mirror, args.out, headers={})
                if r.ok and sha256_file(args.out) == expected:
                    print("OK (mirror)")
                    return 0
                raise SystemExit(f"mirror failed: {r}")

            # 1차: primary
            r1 = download_once(client, args.primary, args.out, headers=headers_primary)
            if r1.ok and sha256_file(args.out) == expected:
                print("OK (primary)")
                return 0

            # 2차: API 경유 (옵션)
            if args.api:
                r2 = download_once(client, args.api, args.out, headers=headers_api)
                if r2.ok and sha256_file(args.out) == expected:
                    print("OK (api)")
                    return 0

            # transient 판단
            code = r1.status_code
            transient = (code in TRANSIENT_HTTP) or (code is None)
            print(f"attempt={attempt} primary={r1.err} code={code} transient={transient}")

            # 3회 연속 실패면 breaker open
            if attempt >= 2:
                breaker_open = True

            if not transient:
                raise SystemExit(f"non-transient failure: {r1}")

            backoff_sleep(attempt=attempt, base=args.base, cap=args.cap)

    raise SystemExit("exhausted attempts")

if __name__ == "__main__":
    sys.exit(main())
```

실행 예시

```bash
export GH_TOKEN="..."  # GitHub Actions에서는 secrets.GITHUB_TOKEN 또는 PAT
python fetch_asset.py \
  --primary "https://github.com/org/repo/releases/download/v1.2.3/tool-linux-amd64" \
  --api "https://api.github.com/repos/org/repo/releases/assets/123456" \
  --token "$GH_TOKEN" \
  --mirror "https://my-mirror.example.com/tool/v1.2.3/tool-linux-amd64" \
  --out ".cache/tool-linux-amd64" \
  --sha256 "<EXPECTED_SHA256>"
```

예상 출력(정상)

```text
OK (primary)
```

예상 출력(간헐 장애로 primary 실패 후 mirror 성공)

```text
attempt=0 primary=http 618 code=618 transient=True
attempt=1 primary=http 618 code=618 transient=True
attempt=2 primary=http 618 code=618 transient=True
circuit-open -> mirror
OK (mirror)
```

이 예제는 618을 transient로 취급하도록 넣어 둔 것입니다. GitHub가 618을 언급했기 때문에(이번 사건), “vendor-specific code도 분류 테이블에 넣어야 한다”는 교훈을 코드로 고정해 두는 게 목적입니다.[^1]

### 2) GitHub Actions workflow: Actions cache + 다운로드 스크립트

`actions/cache`는 repo 단위 10GB 제한과 eviction 규칙이 있고, cache-hit을 통해 분기할 수 있습니다.[^16]

```yaml
name: build
on:
  push:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Prepare cache dir
        run: mkdir -p .cache

      - name: Cache external tools
        id: tool-cache
        uses: actions/cache@v6
        with:
          path: .cache
          key: tool-linux-amd64-v1.2.3-sha256-<EXPECTED_SHA256>

      - name: Set up Python
        uses: actions/setup-python@v6
        with:
          python-version: "3.12"

      - name: Install downloader deps
        run: pip install httpx==0.28.1

      - name: Fetch tool (GitHub -> API -> mirror)
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          python fetch_asset.py \
            --primary "https://github.com/org/repo/releases/download/v1.2.3/tool-linux-amd64" \
            --api "https://api.github.com/repos/org/repo/releases/assets/123456" \
            --token "$GH_TOKEN" \
            --mirror "https://my-mirror.example.com/tool/v1.2.3/tool-linux-amd64" \
            --out ".cache/tool-linux-amd64" \
            --sha256 "<EXPECTED_SHA256>"

      - name: Use tool
        run: |
          chmod +x .cache/tool-linux-amd64
          ./.cache/tool-linux-amd64 --version
```

여기서 핵심은 “다운로드 step이 실패해도 재시도/우회가 스크립트에 내장돼 있다”는 점과 “cache key에 digest를 넣어 무결성/버전/캐시를 한 번에 고정했다”는 점입니다.

### 3) OCI artifact로 바꿔서 배포 경로를 정리하는 방법

OCI artifact는 레지스트리(예: GHCR)를 범용 artifact 저장소로 사용하게 해 줍니다. Docker Hub는 OCI artifact 지원과 `oras push` 예시를 문서로 제공합니다.[^10]

ORAS 문서도 remote registry로 GHCR를 사용한 흐름을 제공합니다.[^11]

개념적으로는 아래와 같습니다.

- build 결과 바이너리 `tool-linux-amd64`를 OCI artifact로 `ghcr.io/<org>/tools/tool:v1.2.3`에 push
- CI는 `oras pull`로 pull
- 사내에 Nexus/Artifactory/Harbor가 있으면 pull-through cache 또는 proxy로 방어

이렇게 하면 “GitHub Release asset 다운로드”라는 특정 기능에 덜 매달리게 됩니다. Release는 changelog/사람용 배포 페이지로 두고, CI는 registry를 바라보게 정리할 수 있습니다.

## 반론과 회의론: 굳이 여기까지 해야 하나

이 정도까지 대비하면 당연히 비용이 듭니다.

- 미러 스토리지 비용
- 동기화 job 유지보수
- artifact 서명/검증(선택)
- CI 구성 복잡도 증가

그래도 나는 “빌드/배포가 멈추면 매출/신뢰/개발 속도가 같이 깨지는 제품 조직”이라면 이 비용이 더 싸다고 봅니다. 특히 Release asset 다운로드는 GitHub 문서상 제한이 없다고 해서 곧바로 SLA 성격의 보장을 의미하진 않습니다.[^8]

또 하나의 현실적인 논점은 “GitHub도 장애가 잦다”가 아니라 “장애의 모양이 다양하다”입니다. 예컨대 2026-11-08 사건에서 release asset 다운로드 실패율이 46.1%까지 올라간 사례는, release 다운로드 경로가 구조적으로 취약한 순간이 있을 수 있다는 근거로 충분합니다.[^1]

그리고 retry를 단순히 늘리는 방식은 오히려 회복을 늦출 수 있다는 것도 이미 잘 알려져 있습니다(AWS Well-Architected와 SRE 문서가 같은 결론을 반복합니다).[^14]

따라서 결론은 “대비를 할 거면 retry만 늘리지 말고, 캐시/미러/대체 채널까지 포함해서 구조를 바꿔야 한다”입니다.

## 앞으로 지켜볼 것: RCA보다 중요한 관측 포인트

GitHub는 이번 incident의 Resolved 메시지에서 “detailed root cause analysis를 공유하겠다”고 적었습니다.[^1]

RCA가 공개되면 원인 자체도 흥미롭겠지만, 런북 관점에서는 아래가 더 중요합니다.

1) 618의 의미가 무엇이었는지

- 특정 CDN/캐시 계층에서 생성된 코드인지
- 특정 리전/edge에서만 나타났는지
- 인증 여부와 상관이 있었는지

2) mitigation이 무엇이었는지

- 트래픽 우회
- 캐시 재시작
- rate limit 조정

3) 재발 시 우리가 얻을 수 있는 신호

- Status API로 어떤 문구/패턴이 나오는지
- “release download success rate” 같은 내부 지표가 공개 업데이트에 다시 등장하는지[^1]

나는 incident를 볼 때, 원인도 보지만 “다음번에 status text만 보고도 우리 런북이 자동으로 맞게 움직일까”를 더 봅니다. 이 글의 체크리스트는 그 자동화를 위해 최소한으로 고정해 둬야 할 항목들입니다.

## 참고 자료

- [GitHub Status API: incidents endpoint 안내](https://www.githubstatus.com/api)
- [GitHub Status API v2 incidents.json (실시간 사건 목록)](https://www.githubstatus.com/api/v2/incidents.json)
- [GitHub REST API: Release assets endpoints](https://docs.github.com/en/rest/releases/assets)
- [GitHub Docs: About releases (release 크기/대역폭 제한 관련 문구 포함)](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)
- [actions/cache 리포지토리 문서(캐시 제한/동작)](https://github.com/actions/cache)
- [GitHub Docs: Dependency caching reference](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching)
- [AWS Well-Architected: Control and limit retry calls (backoff/jitter/cap)](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel05-bp03.html)
- [Google SRE Book: Addressing cascading failures (retry/backoff 관점)](https://sre.google/sre-book/addressing-cascading-failures/)
- [curl manpage: retry 옵션과 주의사항](https://curl.se/docs/manpage.html)
- [Martin Fowler: Circuit Breaker pattern](https://martinfowler.com/bliki/CircuitBreaker.html)
- [Docker Docs: Software artifacts on Docker Hub (OCI artifacts, oras 예시)](https://docs.docker.com/docker-hub/repos/manage/hub-images/oci-artifacts/)
- [ORAS 문서: Distributing OCI Artifacts to Remote Registries](https://oras.land/docs/how_to_guides/remote_registries/)
- [StatusGator: GitHub outage history (2차 집계)](https://statusgator.com/services/github/outage-history)
- [GitHub Actions CI/CD 파이프라인: “자동화”를 넘어 “신뢰 가능한 배포”까지](https://daewooki.github.io/posts/2025-github-actions-cicd-2/)
- [Copilot Cloud agent sessions 장애가 드러낸 에이전트 IDE/CLI의 장애 전파 경로](https://daewooki.github.io/posts/copilot-agent-sessions-failure-propagation/)

[^1]: <https://www.githubstatus.com/api/v2/incidents.json>
[^2]: <https://statusgator.com/services/github/outage-history>
[^3]: <https://docs.github.com/en/rest/releases/assets?ref=blog.mergify.com>
[^4]: <https://docs.github.com/en/rest/releases/assets>
[^5]: <https://docs.aws.amazon.com/wellarchitected/2024-06-27/framework/rel_mitigate_interaction_failure_limit_retries.html>
[^6]: <https://sre.google/sre-book/addressing-cascading-failures/>
[^7]: <https://curl.se/docs/manpage.html>
[^8]: <https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases>
[^9]: <https://docs.github.com/en/billing/concepts/product-billing/github-packages>
[^10]: <https://docs.docker.com/docker-hub/repos/manage/hub-images/oci-artifacts/>
[^11]: <https://oras.land/docs/how_to_guides/remote_registries/>
[^12]: <https://www.githubstatus.com/api>
[^13]: <https://statuswall.dev/incident/0e4fdc39e7b2c863>
[^14]: <https://docs.aws.amazon.com/wellarchitected/latest/framework/rel05-bp03.html>
[^15]: <https://martinfowler.com/bliki/CircuitBreaker.html?trk=public_post_comment-text>
[^16]: <https://github.com/actions/cache>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
