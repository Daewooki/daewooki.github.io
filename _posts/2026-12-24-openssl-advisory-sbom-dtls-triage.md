---
title: "OpenSSL 보안 권고 세 건을 DTLS·SBOM 기준으로 빠르게 분류하는 법"
description: "OpenSSL 2026-12-22 권고 3건을 ‘DTLS 사용 여부’와 ‘SBOM/이미지 역추적’으로 우선순위화하는 대응 플로우를 정리합니다."
date: 2026-12-24 09:40:44 +0900
categories: ["News", "Security"]
tags: ["openssl", "cve", "dtls", "sbom", "container-security", "supply-chain"]
render_with_liquid: false
---

## 2026-12-22 OpenSSL 보안 권고가 의미하는 것: “패치”보다 “분류”가 먼저입니다

KST 기준으로 2026-12-24(목)인 지금 시점에서, OpenSSL 공식 타임라인에는 2026-12-22 보안 권고가 올라와 있고, 세 개의 CVE가 함께 공개되었습니다: `CVE-2026-95690`, `CVE-2026-121481`, `CVE-2026-120664`.[^1]

이 권고의 첫 인상은 “Low severity 3개”입니다. 그런데 운영 관점에서는 여기서 끝나지 않습니다.

- 첫째, 세 이슈는 전부 OpenSSL을 “직접 링크해서 쓰는 애플리케이션”만 때리는 게 아닙니다. 언어 런타임, 프록시, 에이전트, 보안 제품, 관측/로깅 에이전트가 내부적으로 `libcrypto`/`libssl`을 품고 있을 수 있습니다.
- 둘째, `CVE-2026-95690`은 DTLS 쪽으로 스코프가 좁습니다. DTLS를 안 쓰면 영향을 거의 0으로 만들 수 있는데, 반대로 DTLS가 외부에 노출된 곳은 “Low”라도 운영 장애(메모리 고갈)로 바로 연결됩니다. 권고문은 “DTLS 아닌 TLS/QUIC는 영향을 받지 않는다”고 못 박습니다.[^2]
- 셋째, 세 이슈 모두 “코드가 GitHub에 공개로 머지됨” 상태라서, 벤더/배포판/컨테이너 이미지가 각자 다른 타이밍으로 backport를 내기 시작합니다. 즉, 지금 필요한 건 “전사 영향 범위”를 빠르게 확정하고, 연말 변경 동결 직전이라도 패치 윈도우를 확보할 수 있는 근거를 만드는 일입니다.

OpenSSL이 공개한 권고 텍스트는 “수정은 공개 저장소에 반영되었고, 해당 수정이 포함된 릴리스는 2027-01-26로 예정”이라고 적고 있습니다.[^2]

여기서 일정이 운영을 어렵게 만듭니다.

- 2026-12-22에 이슈가 공개되었고(연말)
- 공식 패치 릴리스 일정은 2027-01-26로 잡혀 있습니다.[^2]

연말 동결 때문에 당장 업그레이드가 어렵다면, 최소한 “내 서비스가 DTLS를 쓰는지/안 쓰는지”, “내 이미지가 OpenSSL 어느 계열(4.x/3.5/3.0/1.1.1)을 들고 있는지”, “내 프로세스가 실제로 어떤 `libcrypto`를 로드하는지”는 이번 주 안에 결론을 내야 합니다.

(이 글에서 OpenSSL 3.0 EOL 이후 운영 설계를 어떻게 가져갔는지는 반복하지 않습니다. 다만 런타임/베이스 이미지 수명 주기를 어떻게 끊어냈는지 맥락이 필요하면 예전에 쓴 [OpenSSL 3.0 EOL 이후 런타임을 안전하게 퇴역시키는 운영 설계](https://daewooki.github.io/posts/retire-openssl-3-0-safely/)가 바로 이어집니다.)

## 세 CVE를 운영자 관점으로 재정의하기

OpenSSL 권고 텍스트(2026-12-22)는 세 이슈를 이렇게 설명합니다.[^2]

### CVE-2026-95690: DTLS 핸드셰이크 reassembly 메모리 할당 폭주

- 요약: out-of-sequence DTLS handshake fragment를 받으면, OpenSSL이 “선언된 메시지 길이” 기준으로 reassembly buffer를 먼저 크게 잡아버립니다. 실제 wire로 들어온 바이트는 작아도, 커다란 버퍼가 여러 개 잡힐 수 있습니다.[^2]
- 임팩트: 원격 공격자가 연결 하나당 대략 1.4MB 수준의 메모리를 잡게 만들 수 있고, 연결을 많이 열면 메모리 고갈 DoS로 이어질 수 있습니다. 권고문에 “156 bytes on the wire로 1.4MB hold”라는 수치가 직접 들어 있습니다.[^2]
- 스코프: DTLS만 해당합니다. TLS/QUIC는 영향을 받지 않는다고 명시합니다.[^2]
- 영향을 받는 라인: 4.1/4.0/3.5/3.0/1.1.1/1.0.2가 vulnerable로 적혀 있습니다.[^2]
- 수정 버전(권고문 기준): 4.1.2 / 4.0.5 / 3.5.11, 그리고 3.0.25 / 1.1.1zl / 1.0.2zu(프리미엄 지원 전용)로 안내합니다.[^2]

여기서 운영자가 실제로 해야 할 질문은 “OpenSSL이 깔려 있나?”가 아니라 “DTLS endpoint가 인터넷(혹은 비신뢰 네트워크)에 노출돼 있나?”입니다.

DTLS는 일반적인 웹 트래픽(브라우저↔웹서버)에서는 거의 등장하지 않습니다. 대신 VPN, IoT, 일부 실시간 미디어/WebRTC 계열, 게임/음성, 특수 프로토콜(UDP 위 보안 채널)에서 튀어나옵니다. 이 계열은 대체로 방화벽/로드밸런서에서 UDP를 열어야 하니, 노출면이 명확합니다.

### CVE-2026-121481: EVP_EncodeBlock base64 integer overflow (실무에서는 “잘못된 사용”에 가깝습니다)

- 요약: `EVP_EncodeBlock()`은 caller-supplied length(`int`에 가까운 스케일)를 받아 base64를 인코딩하는데, output size 계산식 `4*((len+2)/3)+1`이 `INT_MAX` 근처에서 signed integer overflow가 나서, 호출자가 문서대로 버퍼를 잡았다고 믿으면 OOB write가 날 수 있습니다.[^2]
- 임팩트: OpenSSL은 “공격자가 트리거할 수 있는 경로를 확인하지 못했다”고 적습니다. 즉, 원격에서 그냥 때리면 발화하는 취약점이 아니라, 애플리케이션이 “공격자 컨트롤 길이”를 그대로 넘기는 구조여야 합니다.[^2]
- 스코프: OpenSSL의 TLS/QUIC/CMS 구현은 이 경로를 쓰지 않는다고 적혀 있습니다. 커맨드라인 툴도 현실적으로 해당 크기의 입력을 만들기 어렵다고 설명합니다.[^2]
- 영향을 받는 라인: OpenSSL 4.1과 4.0만 vulnerable, 3.5/3.0/1.1.1/1.0.2는 not affected라고 명시합니다.[^2]

운영 우선순위로 보면, 이 이슈는 “4.x 계열을 채택했고 + 애플리케이션이 `EVP_EncodeBlock`를 직접 호출하거나, 그 위 래퍼를 잘못 짰다”가 겹쳐야 사고가 됩니다. 흔한 웹서버/프록시가 바로 맞는 유형은 아닙니다.

다만 공급망 관점에서는 의미가 있습니다. OpenSSL 4.x는 비교적 최신 계열이고(2026년에 본격 도입되는 조직이 많습니다), 내부 라이브러리/에이전트가 4.x를 정적 링크한 채로 들어왔을 가능성이 있습니다. “내가 직접 안 쓴다”는 말이 가장 위험한 타입이 이 구간입니다.

### CVE-2026-120664: RFC 3779 IPAddrBlocks 검증이 verify callback에 의해 CPU DoS로 증폭

- 요약: leaf certificate가 RFC 3779 `IPAddrBlocks` extension을 비정상(동일 address family 반복)으로 들고 있으면 검증 중 에러가 나야 정상인데, 애플리케이션이 verify callback에서 에러를 “전부 무시(accept all)”하는 구성일 때, path validation이 issuer마다 쓸데없이 비싼 일을 반복하게 됩니다.[^2]
- 임팩트: 권고문에 “100KiB 미만의 certificate chain 하나 검증에 약 1분 CPU”라는 수치가 들어 있습니다. 결과적으로는 체인이 reject되지만, 그 전에 CPU를 태워 DoS를 유발할 수 있습니다.[^2]
- 전제 조건: (1) verify callback이 에러를 받아주는 설정, (2) 공격자가 해당 extension을 포함한 인증서를 “신뢰된 CA로부터 서명 받았거나” 또는 “애플리케이션이 untrusted chain을 받아서 callback으로 통과시키는” 상황이 필요합니다. 권고문은 이런 callback 구성이 production에 권장되지 않는다고 명시합니다.[^2]
- 영향을 받는 라인: 4.1/4.0/3.5/3.0/1.1.1/1.0.2가 vulnerable로 적혀 있습니다.[^2]

이 이슈는 “OpenSSL의 인증서 검증을 커스터마이즈하는 코드”가 있는 조직에서 우선순위가 올라갑니다.

내 경험상 verify callback을 잘못 쓰는 전형적인 패턴이 있습니다.

- 사내 프록시/게이트웨이가 upstream 인증서 검증 실패를 “일단 통과시키고” 나중에 로그/정책으로 판단하려고 callback에서 무조건 `return 1`을 해버리는 경우
- 테스트용으로 만들어둔 옵션이 운영에 섞여 들어간 경우
- mTLS에서 client cert 검증을 애플리케이션 레벨로 미뤄버린 경우

이런 코드는 정적 분석/grep로도 발굴이 가능합니다. 중요한 건 OpenSSL을 쓰는지 여부가 아니라 “verify callback을 건드렸는지”입니다.

## “OpenSSL을 직접 안 쓴다”는 말이 통하지 않는 이유

컨테이너/마이크로서비스 환경에서 OpenSSL은 대체로 다음 셋 중 하나로 들어옵니다.

1) OS 패키지로 들어온 `libssl.so`, `libcrypto.so`
- Debian/Ubuntu 계열의 `libssl*` 패키지
- RHEL 계열의 `openssl-libs`

2) 특정 바이너리가 내부에 정적 링크하거나 vendor가 번들한 OpenSSL
- 에이전트(모니터링/보안)
- 데이터 플레인(프록시/게이트웨이)

3) 런타임/언어 생태계가 간접 의존
- Python `ssl` 모듈은 OpenSSL에 링크됩니다(이건 “파이썬을 쓴다”가 곧 “OpenSSL을 쓴다”인 경우가 생깁니다).
- Node.js도 빌드 옵션/배포판에 따라 OpenSSL이 내장되거나 동적 링크됩니다.

이 때문에 취약점 공지가 떠도 “내 repo에서 OpenSSL dependency 없는데?”로 끝내면 높은 확률로 놓칩니다.

나는 요즘 이런 종류의 영향 범위 산정에서 소스코드 의존성 그래프보다, 컨테이너 이미지 기반 SBOM이 더 빠르고 정확하다고 봅니다. 이유는 단순합니다.

- 실제 배포 아티팩트(이미지) 안에 무엇이 들어있는지 본다.
- 실제 실행 프로세스가 어떤 `.so`를 로드하는지 본다.

이 둘을 합치면 “내가 의도하지 않았던 OpenSSL”이 튀어나오는 지점이 보입니다.

(런타임 공급망을 어떻게 운영 위험으로 해석했는지는 예전에 [Node.js 26.8.2 업그레이드를 공급망 위험으로 해석하기](https://daewooki.github.io/posts/nodejs-runtime-supply-chain-risk/)에서 다뤘고, Python 쪽은 [Python 3.15.3·3.14.11 동시 배포: 런타임 공급망 체크리스트](https://daewooki.github.io/posts/python-dual-maintenance-release-supply-chain/)에 적었습니다. 이번 글에서는 그 체크리스트를 OpenSSL CVE 대응 플로우로 좁혀 씁니다.)

## 이번 권고의 운영 우선순위: DTLS 여부로 먼저 둘로 나눕니다

OpenSSL 권고문은 DTLS 이슈에 대해 “Only DTLS endpoints reach this code. TLS, QUIC and applications that do not use DTLS are unaffected.”라고 직접 적습니다.[^2]

즉, 전사 대응을 이렇게 나누는 게 가장 싸고 빠릅니다.

### 1단계: DTLS를 쓰는 배포면(attack surface)이 있는가

- **있다**: `CVE-2026-95690`은 바로 P1로 올려야 합니다. severity는 Low지만, 공격 성공이 “메모리 리소스”를 갉아먹는 방식이라 관측 가능하고 장애로 이어지기 쉽습니다. 수치도 권고문에 박혀 있습니다(156 bytes → ~1.4MB).[^2]
- **없다**: `CVE-2026-95690`은 사실상 “정보 공유 + 이미지 내 OpenSSL 버전 확인” 정도로 낮출 수 있습니다.

여기서 중요한 함정이 하나 있습니다.

- “우리는 QUIC를 쓰니 UDP가 열려 있다”와 “우리는 DTLS를 쓴다”는 다릅니다.
- NGINX HTTP/3(QUIC)는 UDP를 쓰지만 DTLS가 아닙니다.

내 경우 HTTP/3 의존 취약점 대응은 NGINX 쪽 체크리스트로 별도 운영했고[^3], DTLS는 별도 위협 모델로 분리했습니다. 이번 권고도 마찬가지로 DTLS를 분리해야 대응 비용이 내려갑니다.

### 2단계: verify callback을 운영에서 쓰는가

`CVE-2026-120664`는 OpenSSL이 알아서 폭발하는 버그가 아니라 “callback으로 검증 에러를 무시하는 애플리케이션”에서 CPU DoS로 증폭되는 구조입니다.[^2]

따라서 “커스텀 인증서 검증”이 있는 팀(게이트웨이/SDK/에이전트)부터 우선 확인해야 합니다.

### 3단계: OpenSSL 4.x를 쓰는가

`CVE-2026-121481`은 OpenSSL 4.0/4.1만 영향이 있다고 권고문이 못 박습니다.[^2]

즉, 3.5 LTS 중심인 조직에서는 우선순위가 더 내려갑니다. 반대로 4.x를 일부라도 도입한 조직은 “어디에 4.x가 들어갔는지”부터 인벤토리 확정이 필요합니다.

## 권고문이 제공한 ‘사실’만으로 만든 요약 테이블

권고 텍스트(2026-12-22)만 기반으로 운영에 필요한 요소를 정리하면 아래처럼 떨어집니다.[^2]

| CVE | 유형 | 트리거 조건(운영 관점) | 영향 범위(권고문) | 수정 버전(권고문) |
|---|---|---|---|---|
| CVE-2026-95690 | DoS (메모리) | DTLS endpoint가 crafted out-of-sequence fragment를 받음 | DTLS만 / TLS·QUIC는 비영향 | 4.1.2 / 4.0.5 / 3.5.11 (+ 3.0.25, 1.1.1zl, 1.0.2zu는 premium)[^2] |
| CVE-2026-121481 | OOB write (정수 오버플로) | 애플리케이션이 `EVP_EncodeBlock`에 `INT_MAX` 근처 길이를 넘김(공격자 controllable 길이를 그대로 전달하는 구조) | 4.1·4.0만 영향 / 3.5·3.0·1.1.1·1.0.2는 비영향 | 4.1.2 / 4.0.5[^2] |
| CVE-2026-120664 | DoS (CPU) | verify callback이 검증 에러를 전부 수용 + 비정상 RFC3779 IPAddrBlocks 확장 포함 체인 | callback misconfig 필요 / “약 1분 CPU” 수치 명시 | 4.1.2 / 4.0.5 / 3.5.11 (+ premium 라인)[^2] |

테이블이 의미하는 건 단순합니다.

- 이번 권고는 “대부분의 웹서버가 바로 터지는” 종류가 아닙니다.
- 대신 조직 내부 어딘가에 DTLS endpoint가 있거나, verify callback을 느슨하게 쓰는 코드가 있으면, 연말이라도 빠르게 분류해서 패치 윈도우를 잡아야 합니다.

## SBOM과 컨테이너 이미지로 영향 범위를 역추적하는 실전 플로우

나는 영향 범위 산정을 “SBOM → 이미지 → 배포 오브젝트” 순서로 타는 편이 가장 덜 삽질한다고 봅니다. 이유는 취약점이 OpenSSL ‘패키지’로만 들어오는 게 아니라, vendor 번들/정적 링크 형태로도 들어오기 때문입니다.

여기서는 다음 두 가지 목표를 분리합니다.

- 목표 A: 이미지에 OpenSSL이 들어있는지(그리고 어느 버전인지) 식별
- 목표 B: 실제 실행 프로세스가 그 OpenSSL을 로드하는지(동적 링크라면) 확인

### 이미지 단위 SBOM 생성: syft 예시

아래는 컨테이너 이미지에서 SPDX JSON SBOM을 뽑고, OpenSSL 관련 패키지를 빠르게 찾는 예시입니다. syft는 이미지 레이어를 직접 스캔하므로, 소스코드 언어와 무관하게 “실제로 들어간 것”을 기준으로 잡아낼 수 있습니다.

```bash
# 0) 도구 준비 (로컬 개발 머신 기준)
# - syft: SBOM 생성
# - jq: JSON 질의
# 설치는 각 환경 패키지 매니저를 쓰는 게 낫습니다.

IMAGE="nginx:latest"

# 1) SBOM 생성 (SPDX JSON)
syft "$IMAGE" -o spdx-json=sbom.spdx.json

# 2) OpenSSL 관련 패키지/컴포넌트 필터링
jq -r '
  .packages[]
  | select(
      (.name|test("openssl";"i"))
      or (.name|test("libssl";"i"))
      or (.name|test("libcrypto";"i"))
    )
  | [.name, .versionInfo, .supplier] | @tsv
' sbom.spdx.json \
| sort -u
```

Snyk 같은 공개 스캐너 페이지를 보면 `nginx:latest` 같은 대표 이미지에서도 OpenSSL 패키지가 딸려 들어오는 케이스가 흔합니다(다만 “취약하다” 표시가 곧 “DTLS를 쓴다”는 뜻은 아닙니다).[^4]

여기서 중요한 건 “취약점 스캐너의 빨간불”이 아니라, **내 배포 아티팩트에 어떤 OpenSSL 계열이 섞였는지**를 숫자로 뽑는 것입니다.

- OpenSSL 4.0/4.1이 섞여 있으면 `CVE-2026-121481`까지 포함해 검토 범위가 넓어집니다.[^2]
- OpenSSL 3.5/3.0/1.1.1 계열이면 base64 이슈는 제외되고 DTLS/RFC3779 쪽만 남습니다.[^2]

### “openssl 패키지 없음”인데 OpenSSL이 있는 케이스: 파일 기반 확인

최종 이미지에 `openssl` CLI가 없다고 안심하면 안 됩니다. 라이브러리(`libcrypto.so`, `libssl.so`)만 들어있을 수 있습니다.

```bash
IMAGE="your-image:tag"

docker run --rm --entrypoint sh "$IMAGE" -lc '
  set -e
  echo "[libs]";
  (find / -maxdepth 4 -type f \( -name "libcrypto*.so*" -o -name "libssl*.so*" \) 2>/dev/null || true) | head -n 50;
  echo;
  echo "[openssl cli]";
  (command -v openssl && openssl version -a) || echo "openssl CLI not found";
'
```

이 결과가 1차 인벤토리입니다. 여기까지는 “존재 여부”이고, 다음은 “실제로 로드되나”입니다.

### 실행 중 프로세스가 로드한 libcrypto 확인

동적 링크 기반이라면 `/proc/<pid>/maps`에서 프로세스가 로드한 shared object를 확인할 수 있습니다.

```bash
# 컨테이너 내부에서 1번 PID(대개 메인 프로세스)가 로드한 libcrypto/libssl 확인
cat /proc/1/maps | egrep "libcrypto|libssl" || true

# 특정 바이너리의 동적 링크 의존 확인
ldd /usr/sbin/nginx 2>/dev/null | egrep "ssl|crypto" || true
```

이 단계가 끝나면 “이미지에 OpenSSL이 들어있다”와 “그걸 실제로 쓰고 있다”가 분리됩니다.

- sidecar에만 OpenSSL이 있고 내 앱은 안 쓰는 경우
- 내 앱은 정적 링크라서 `.so`가 안 보이는 경우
- base image의 OpenSSL이 들어 있지만 해당 프로세스가 로드하지 않는 경우

이 분리가 되어야 패치 우선순위를 합리적으로 잡을 수 있습니다.

## DTLS 사용 여부를 운영 데이터로 확인하는 방법

`CVE-2026-95690`의 핵심은 DTLS입니다. 권고문이 “DTLS만 해당”이라고 말하는 만큼, 나는 DTLS 사용 여부를 아래 순서로 확인합니다.[^2]

### 1) 네트워크 리스닝 포트에서 UDP endpoint를 잡되, QUIC와 분리해서 본다

- UDP 리스닝이 있다고 DTLS가 아닙니다.
- QUIC(HTTP/3)도 UDP를 씁니다.

그래서 “UDP를 열어놨다”가 아니라 “DTLS 핸드셰이크를 받는 프로세스다”로 내려가야 합니다.

실무적으로는 다음 조합이 제일 빠릅니다.

- 서비스 매니페스트(Helm values, Terraform, Ansible)에서 DTLS 관련 옵션 탐색
- L4/L7 로드밸런서 설정에서 DTLS/UDP passthrough 구간 확인
- 해당 워크로드의 바이너리/설정에서 `dtls`, `DTLSv1.2`, `DTLSv1.3` 문자열 탐색

### 2) OpenSSL 4.1 계열 도입 조직이면 DTLS 1.3 자체가 흔해집니다

OpenSSL 4.1은 DTLS 1.3을 주요 기능으로 가져갔습니다. (OpenSSL 블로그에서도 4.1에서 DTLS 1.3을 강조합니다.)[^5]

즉 4.1을 도입한 팀은 보통 “DTLS를 쓰기 위해” 도입한 경우가 많고, 그러면 `CVE-2026-95690`이 곧바로 우선순위 상단으로 올라갑니다. 같은 CVE라도 조직별 위험이 갈리는 지점이 여기입니다.

### 3) DTLS를 안 쓴다고 결론내릴 때 필요한 증거 형태

연말 동결 구간에서 보안팀/감사 대응까지 고려하면, “안 쓴다”는 결론도 증거가 필요합니다. 나는 보통 아래 중 2개 이상을 남깁니다.

- (증거1) production 이미지 SBOM에서 OpenSSL이 있어도, 프로세스 maps/ldd상 DTLS 코드 경로를 쓰는 바이너리가 없다는 기록
- (증거2) ingress/LB 레벨에서 DTLS로 해석 가능한 UDP 엔드포인트가 없다는 설정 스냅샷
- (증거3) 애플리케이션 설정에서 DTLS 옵션이 off라는 diff

이걸 남겨두면, 1월 패치 릴리스가 나왔을 때 “왜 그때까지 기다렸냐” 질문에 답이 생깁니다.

## verify callback이 있는 조직에서 CVE-2026-120664가 실제로 위험해지는 방식

`CVE-2026-120664`의 운영 리스크는 “잘못된 검증 에러 무시 패턴”과 결합할 때 생깁니다. OpenSSL 권고문은 이 구성을 production에 권장하지 않는다고 명시하고, `SSL_CTX_set_verify(3)` 문서/예시에서 언급되는 “오류를 무조건 waive하는 callback은 거의 항상 틀리다”는 취지로 경고합니다.[^2]

이 이슈가 특히 거슬리는 이유는 두 가지입니다.

1) 실패 모드가 “reject되지만 CPU는 태운다”입니다.
- 인증서 검증은 대개 request path에 붙습니다.
- 그러면 느린 요청이 아니라 “느린 핸드셰이크”가 됩니다.

2) 증폭 지점이 “issuer 수(verify depth)”입니다.
- 권고문은 TLS에서 비용이 certificate list size limit과 verify depth에 의해 제한되고, 약 1분은 기본 depth 100 기준이라고 적습니다.[^2]

따라서 조직 차원의 대응은 “OpenSSL 패치”만이 아니라 아래도 포함해야 합니다.

- verify callback이 정말 필요한지 재검토
- 필요하다면 “어떤 에러를 허용할지”를 whitelist로 좁히고, `X509_V_ERR_INVALID_EXTENSION` 같은 구조적 에러는 즉시 실패로 처리
- verify depth를 기본값으로 방치하지 말고, 서비스 특성에 맞춰 낮추는 정책 수립

이건 패치를 하더라도 남는 운영 부채입니다.

## 패치가 당장 어렵다면: 취약점별 완화책을 ‘운영 레버’로 번역하기

이번 건은 “모두 Low severity”라는 라벨 때문에 미뤄지기 쉬운데, 운영 완화책은 지금도 바로 적용 가능한 것들이 있습니다.

### CVE-2026-95690 (DTLS 메모리 DoS): 리소스/연결 제어가 1차 방어선

권고문 자체가 “buffered messages 수가 cap되어 있어서, 메모리 고갈은 많은 connection/peer가 필요하므로 severity가 Low”라고 설명합니다.[^2]

이 말은 뒤집으면 이런 뜻입니다.

- 공격자는 connection 수를 늘리면 된다.
- 그러면 방어자는 connection 수/생성 속도를 제한하면 된다.

현실적으로는 아래 순서가 제일 즉효입니다.

- DTLS를 안 쓰는 워크로드면: UDP ingress 자체를 닫습니다.
- DTLS를 써야 하는 워크로드면:
  - L4 앞단에서 source 기반 rate limit / connection limit(또는 세션 유사 개념)을 겁니다.
  - 워크로드 메모리 limit을 보수적으로 잡고, OOM이 나더라도 blast radius가 좁게 설계합니다.

이 패턴은 예전에 gzip bomb 같은 “자원 고갈형 DoS” 대응에서도 동일하게 먹혔습니다. (원리/운영 패턴 자체는 [OpenStack Ironic configdrive gzip bomb DoS를 막는 운영 패턴](https://daewooki.github.io/posts/ironic-configdrive-dos-resource-limits/)과 결이 같습니다.)

### CVE-2026-120664 (RFC3779 검증 DoS): verify callback을 “최종 판단 지연” 용도로 쓰지 않는다

이 이슈의 핵심 전제는 “verify callback이 검증 에러를 받아준다”입니다.[^2]

따라서 완화는 코드/설정 레벨에서 가능합니다.

- callback에서 무조건 `return 1` 하지 않는다.
- 특정 에러(구조적 에러, 확장 invalid 등)는 통과시키지 않는다.
- 운영에서 필요 없으면 callback 자체를 제거한다.

패치가 나와도 “검증을 느슨하게 쓰는 습관”은 남습니다. 이건 이번 기회에 정리하는 게 맞습니다.

### CVE-2026-121481 (EVP base64 overflow): 4.x 도입 조직은 내부 호출 여부를 확인한다

OpenSSL 권고문은 “공격자가 트리거하는 경로를 찾지 못했다”고 했고, caller가 이미 2GB 근처 버퍼를 들고 있어야 한다고 설명합니다.[^2]

즉 외부 입력으로 바로 터지는 전형적인 RCE 이슈와는 거리가 있습니다.

그런데도 내가 이 이슈를 체크리스트에 넣는 이유는 하나입니다.

- OpenSSL 4.x 도입 조직은 “OpenSSL API를 직접 쓰는 C/C++ 코드(또는 그 래퍼)”가 있을 확률이 높습니다.

이때는 소스코드 grep 한 번이 싸게 먹힙니다.

```bash
# repo 전체에서 EVP_EncodeBlock 직접 호출을 찾는다
rg -n "EVP_EncodeBlock\(" .

# OpenSSL base64 유틸 래퍼가 있는지 찾는다
rg -n "EncodeBlock|base64" src/ include/ .
```

발견되면 “길이를 공격자가 컨트롤 가능한가”만 판단하면 됩니다.

## ‘릴리스가 아직인데 벌써 fixed 버전이 나온 것처럼 보이는’ 정보 혼선을 다루는 법

이번 권고는 일정이 분명합니다.

- 권고 텍스트에는 “수정이 GitHub에 들어갔고, 해당 수정이 포함된 릴리스는 2027-01-26 예정”이라고 적혀 있습니다.[^2]
- OpenSSL 로드맵 문서도 보안 패치 릴리스가 일정 기반으로 돌아가며(대략 2개월 주기), 2027-01-26 같은 예정일이 테이블에 잡혀 있음을 설명합니다.[^6]

그런데 외부 기관 경보 중에는 “이미 4.1.2/4.0.5/3.5.11 등이 릴리스됐다”처럼 서술한 문서도 보입니다.[^7]

이럴 때 나는 다음 규칙으로 정리합니다.

- 소스 오브 트루스는 OpenSSL 공식 타임라인/권고 텍스트다.[^1]
- 외부 기관 경보는 “대응을 촉구하는 2차 문서”로만 취급한다.
- 실제로 릴리스가 나왔는지는 OpenSSL 공식 릴리스 채널(예: `openssl/openssl` GitHub releases, 공식 타임라인)을 교차 확인한다.[^8]

연말엔 이런 혼선이 특히 자주 생깁니다. 이럴수록 1차 소스 문장(권고 텍스트)만 붙잡고 운영 결정을 내리는 게 사고가 적습니다.

## 반론과 회의론: Low severity인데 이렇게까지 해야 하나

이 권고를 두고 나올 만한 회의론은 크게 세 가지입니다.

### “DTLS를 안 쓰면 끝인데, 전사 대응은 과하다”

DTLS를 안 쓰는 게 사실이라면, 맞는 말입니다. 문제는 “안 쓴다”는 결론이 문서/증거 없이 회의실에서만 합의되는 순간입니다.

OpenSSL을 직접 쓰지 않는다고 생각하는 서비스에서, sidecar/에이전트가 DTLS를 열고 있었던 걸 뒤늦게 발견하는 시나리오는 공급망에서 흔합니다. 그래서 DTLS 여부를 “조직의 사실”로 만드는 작업(SBOM + 실행 프로세스 확인)이 필요합니다.

### “CVE-2026-121481은 공격 경로도 없고 2GB 버퍼가 필요하다”

권고문 그대로입니다. OpenSSL도 severity를 Low로 둔 이유를 설명합니다.[^2]

다만 4.x 도입 조직에서 `EVP_EncodeBlock` 호출이 존재한다면, 그 코드가 “원격 입력 길이”를 그대로 들고 오는 순간 논리가 바뀝니다. 그 가능성을 0으로 만들려면, 호출 여부를 확인하는 데 몇 분을 쓰는 게 싸게 먹힙니다.

### “CVE-2026-120664는 verify callback이 잘못된 사람만 당한다”

맞습니다. 그래서 이 이슈의 본질은 취약점 자체보다 “검증을 느슨하게 쓰는 습관”입니다.

나는 이런 류의 건에서 패치보다 ‘구성/코드 관행’을 더 중요하게 봅니다. 패치는 언젠가 되지만, verify callback은 조직에 남아서 또 다른 취약점을 증폭시킵니다.

## 앞으로 지켜볼 것: 다운스트림 패치, backport, 그리고 3.0 이후 라인

이번 권고는 “수정은 공개 repo에 들어갔고, 릴리스는 2027-01-26 예정”이라는 형태라서, 다운스트림이 각자 다른 속도로 움직입니다.[^2]

내가 보는 관측 포인트는 다음입니다.

- 주요 배포판(Debian/Ubuntu/RHEL 계열)이 3.5 LTS에 대해 어떤 backport를 내는지
- 보안 제품/에이전트 벤더가 정적 링크 OpenSSL을 언제 교체하는지
- OpenSSL 3.0/1.1.1/1.0.2 라인처럼 premium-only로 안내되는 버전들을 조직이 여전히 들고 있는지

권고문은 3.0/1.1.1/1.0.2는 premium support 고객에게만 업그레이드 버전을 안내합니다.[^2]

이 문장을 운영 언어로 번역하면 다음과 같습니다.

- 그 라인을 계속 들고 있으면, 앞으로도 “패치 조달”이 매번 문제가 된다.
- 이번 이슈가 당장 터지지 않더라도, 다음 이슈에서 조직이 같은 비용을 반복해서 낸다.

## 지금 할 수 있는 일: ‘영향도 분류 → 패치 윈도우 확보’ 체크리스트

연말 동결 직전이라도 할 수 있고, 해야 하는 일만 남깁니다.

### 1) SBOM을 기준으로 “OpenSSL이 들어간 이미지 목록”을 만든다

- production 배포 이미지 전체(앱 + sidecar + 에이전트)에서 SBOM을 뽑는다.
- OpenSSL 계열(4.x/3.5/3.0/1.1.1)을 라벨링한다.

이 단계 결과물은 “패치가 가능해지면 누구부터 올릴지”의 순서표가 됩니다.

### 2) DTLS endpoint 존재 여부로 1차 우선순위를 확정한다

- DTLS가 외부에 노출된 워크로드가 있으면 `CVE-2026-95690`을 P1로 올린다.[^2]
- DTLS가 없다면, 해당 이슈는 ‘비영향’ 근거를 문서화한다.

### 3) verify callback 사용 여부를 코드/설정에서 발굴한다

- OpenSSL 기반 C/C++ 컴포넌트: `SSL_CTX_set_verify` 사용 여부부터 찾는다.[^9]
- 프록시/SDK/에이전트: “인증서 검증을 커스터마이즈한다”는 기능 요구사항이 있었는지 역추적한다.

### 4) OpenSSL 4.x 도입 구간은 `EVP_EncodeBlock` 호출 여부를 확인한다

- 호출이 없으면 사실상 리스크는 급감합니다.
- 호출이 있으면 입력 길이가 공격자에게 통제되는지 확인합니다.

### 5) 2027-01-26(예정일) 전후로 패치 윈도우를 선점한다

권고문이 예정일을 밝혔기 때문에, 동결이 끝나는 즉시 올릴 수 있는 시간대를 미리 잡아두는 게 낫습니다.[^2]

이 작업이 늦어지면, 1월 말에는 “다른 보안 패치”와 충돌해서 또 미뤄집니다. 결국 위험은 취약점 자체보다 조직의 일정 충돌에서 커집니다.

이번 건은 DTLS 여부로 대응 비용이 크게 갈리는 타입이고, SBOM/컨테이너 기준으로 영향 범위를 숫자로 확정할수록 연말에도 덜 흔들립니다.

## 참고 자료

- [OpenSSL Release and Advisory Timeline](https://www.openssl-library.org/news/timeline/)
- [OpenSSL Security Advisory 2026-12-22 (secadv/20261222.txt)](https://openssl-library.org/news/secadv/20261222.txt)
- [oss-security 메일링리스트 원문: OpenSSL 3 Low severity fixes merged publicly](https://www.openwall.com/lists/oss-security/2026/12/22/22)
- [OpenSSL vulnerabilities (3.0 라인 페이지)](https://www.openssl-library.org/news/vulnerabilities-3.0/)
- [OpenSSL Roadmap / Release Strategy](https://www.openssl-library.org/roadmap/)
- [Red Hat CVE-2026-95690 분석 페이지](https://access.redhat.com/security/cve/cve-2026-95690)
- [NVD: CVE-2026-121481](https://nvd.nist.gov/vuln/detail/cve-2026-121481)
- [OpenSSL 문서: SSL_CTX_set_verify / SSL_set_verify](https://docs.openssl.org/master/man3/SSL_set_verify/)
- [BoringSSL Advisory 2026-12-22 (OpenSSL advisory 관련 정리)](https://boringssl.googlesource.com/boringssl/+/refs/heads/main/docs/advisories/2026-12-22.md)
- [Red Hat Bugzilla: CVE-2026-120664](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2026-120664)
- [Red Hat Bugzilla: CVE-2026-95690](https://bugzilla.redhat.com/show_bug.cgi?id=2576156)
- [GitHub Advisory Database: GHSA (CVE-2026-121481)](https://github.com/advisories/GHSA-83xj-7xh4-4p7x)

[^1]: <https://www.openssl-library.org/news/timeline/>
[^2]: <https://openssl-library.org/news/secadv/20261222.txt>
[^3]: <https://daewooki.github.io/posts/nginx-http3-quic-cve-mitigation-checklist/>
[^4]: <https://snyk.io/test/docker/nginx?tab=issues>
[^5]: <https://openssl-library.org/post/index.html>
[^6]: <https://www.openssl-library.org/roadmap/>
[^7]: <https://www.govcert.gov.hk/en/alerts_detail.php?id=2274>
[^8]: <https://github.com/openssl/openssl/releases>
[^9]: <https://docs.openssl.org/master/man3/SSL_set_verify/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
