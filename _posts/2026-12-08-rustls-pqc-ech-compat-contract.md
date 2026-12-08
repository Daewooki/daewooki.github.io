---
title: "rustls 기본 PQC 전환과 ECH 이슈를 테스트 계약으로 묶기"
description: "rustls 0.23.48의 PQC 기본값 변화와 ECH 보안 이슈를 한 번에 흡수하기 위한 호환성 테스트 계약을 정리합니다."
date: 2026-12-08 17:23:55 +0900
categories: ["Networking", "TLS"]
tags: ["rustls", "tls", "pqc", "ech", "aws-lc-rs", "compatibility-testing"]
render_with_liquid: false
---

## 0.23.48에서 “업그레이드”가 아니라 “기본값 계약 변경”이 된 지점

rustls 0.23.48(2026-12-03 릴리스)은 릴리스 노트 한 줄로 요약하기 어렵습니다. 이유는 코드 변경 자체보다 **기본값의 의미가 바뀌었기** 때문입니다. 여기서부터는 “버전 올리고 끝”이 아니라, 운영 환경과 의존성 그래프 전체를 상대로 “이 기본값을 받아들여도 되는가”를 증명해야 합니다.

가장 큰 변화는 PQC(정확히는 hybrid key exchange)가 더 이상 “옵션을 켜면 되는 기능”이 아니라, aws-lc-rs provider를 쓰는 순간 **우선순위 1번으로 고정되는 기본 동작**이 되었다는 점입니다. 0.23.48 릴리스 노트에는 aws-lc-rs provider가 이제 crate feature와 무관하게 `X25519MLKEM768`을 선호한다고 명시되어 있습니다. 예전에는 `prefer-post-quantum` feature가 필요했고, `default-features = false` 같은 설정에서 쉽게 빠졌는데 이제 그 경로가 사실상 닫혔습니다. 또한 `prefer-post-quantum` feature는 호환성 목적만 남고 효과가 거의 없다고 정리되어 있습니다(aws_lc_rs를 켜는 것 외에는 의미가 없다는 취지). 이 부분은 릴리스 노트와 crate 소스/문서 쪽에서 함께 확인됩니다. 

- rustls 0.23.48 릴리스 노트: aws-lc-rs provider는 feature와 무관하게 `X25519MLKEM768`을 선호, `prefer-post-quantum`은 실수로 빠지던 문제를 제거. 또한 `rustls::crypto::ring::default_provider()`는 PQC 미지원 때문에 deprecated. (`ring`의 “사실상 후퇴”를 공식화한 셈입니다.)
  - 출처: [rustls v/0.23.48 릴리스 노트](https://github.com/rustls/rustls/releases/tag/v%2F0.23.48)[^1]
- `prefer-post-quantum` feature는 obsolete로 문서/소스에 남아 있고 “효과가 없다”고 명시되어 있습니다.
  - 출처: [rustls crate 소스(lib.rs)에서 feature 설명](https://docs.rs/rustls/latest/src/rustls/lib.rs.html)[^2]

두 번째 변화는 classical key exchange의 우선순위 자체가 바뀐 점입니다. 0.23.48은 “classical fallback은 X25519가 먼저”라는 감각과 달리, P-384를 X25519/P-256보다 앞에 두었습니다(aws-lc-rs와 ring 둘 다). 이 결정은 Mozilla 쪽 배경 설명을 직접 링크하고 있고, Mozilla는 “hybrid가 불가능한 곳에서는 P-384를 적극 권장”한다고 공개적으로 말합니다.

- rustls: “P-384가 X25519/P-256보다 우선”으로 기본 그룹 재정렬, 단 aws-lc-rs에서는 여전히 `X25519MLKEM768`이 1순위.
  - 출처: [rustls v/0.23.48 릴리스 노트](https://github.com/rustls/rustls/releases/tag/v%2F0.23.48)[^1]
- Mozilla: Firefox는 hybrid(X25519MLKEM768)를 계속 선호하되, hybrid가 불가할 때는 P-384를 X25519/P-256보다 앞에 두도록 재구성하겠다고 밝힘.
  - 출처: [Mozilla 블로그: post-quantum transition 관련 글](https://blog.mozilla.org/en/mozilla/post-quantum-transition/)[^3]

세 번째는 ECH입니다. rustls 0.23.48 “릴리스 노트 본문”에 ECH 관련 GHSA가 직접 들어가 있지는 않지만(해당 GHSA는 0.23.46에서 패치된 건으로 알려져 있고), 질문에서 말한 대로 “이번 사이클에서 ECH 관련 보안 수정(GHSA)까지 한 번에 소화해야 하는” 상태가 맞습니다. 특히 이 이슈는 스펙 위반(‘ech_required’ alert를 보내기 전에 application data를 보내면 안 됨)이라는 성격이라, 보안팀/리스크 관점에서 설명과 재발 방지가 필수입니다.

- GHSA-vp88-798v-h67f: ECH가 거절(reject)된 경우, handshake 전에 buffer된 application data가 outer server(`public_name`)로 흘러갈 수 있었던 문제.
  - 출처: [GitHub Security Advisory: GHSA-vp88-798v-h67f](https://github.com/rustls/rustls/security/advisories/GHSA-vp88-798v-h67f)[^4]
- RustSec Advisory는 patched 버전을 `>=0.23.46`으로 명시합니다.
  - 출처: [RustSec RUSTSEC-2026-0347](https://rustsec.org/advisories/RUSTSEC-2026-0347)[^5]

이제 결론은 단순합니다.

1) rustls를 올리면 PQC/hybrid가 “될 수도 있음”이 아니라 “될 가능성이 매우 높음”이 됩니다.
2) ECH를 켠 클라이언트는 “API 사용 습관”이 데이터 누출 사고로 바로 이어질 수 있었습니다(구버전).
3) 그러면 업그레이드는 기술 작업이 아니라 **호환성 테스트 계약**이 됩니다.

내 경우, 이런 종류의 업그레이드는 예전에 Java 27 업그레이드 때 정리했던 것처럼(업그레이드 전략을 “한 방”이 아니라 “계약과 런북”으로 나누는 방식) 접근하는 편이 사고가 덜 났습니다. 접근법 자체는 동일하고, 이번에는 대상이 TLS 스택이라는 차이만 있습니다.

- 관련 글: [Java 27 GA: PQC·성능·프리뷰가 섞인 릴리스에서 업그레이드 전략을 나누는 법](https://daewooki.github.io/posts/java-27-upgrade-runbook-strategy/)

---

## “호환성 테스트 계약”으로 정의해야 하는 항목

여기서 말하는 계약은 문서가 아니라, 테스트/계측/배포 게이트를 의미합니다. TLS 업그레이드는 특히 “성공/실패” 이분법이 아닙니다. 연결은 되는데 특정 middlebox에서만 실패하거나, 연결은 되는데 지연이 튀거나, 연결은 되는데 기대한 암호군이 아닌 상태로 조용히 협상될 수 있습니다.

rustls 0.23.48 + PQC/hybrid + ECH를 한 번에 다룰 때 계약 항목을 나는 다음처럼 쪼갭니다.

### 1) Negotiation 계약: 무엇이 협상되는가

- TLS 버전(TLS 1.2/1.3)
- cipher suite (TLS 1.3 기준 AES-256 vs AES-128 vs CHACHA20 순서/선호)
- key exchange group(중요): `X25519MLKEM768`(hybrid) vs P-384 vs X25519 vs P-256
- ALPN(h2, http/1.1 등)

rustls 문서가 기본 cipher suite 선택(예: AES-256 선호)을 왜 그렇게 했는지까지 적어둔 것은, 운영자가 “이걸 바꿔야 하는 환경”을 분리하기 좋다는 장점이 있습니다.

- rustls 기본값 rationale: AES-256 선호는 post-quantum security level 관점에선 의미가 있고, 성능 비용(약 40% 느림)을 인정하면서도 “보수적 선택”으로 둔다는 설명이 들어 있습니다.
  - 출처: [rustls manual: defaults](https://docs.rs/rustls/latest/rustls/manual/_05_defaults/index.html)[^6]

이 계약은 단순히 “연결 성공”이 아니라, “우리의 기대와 같은 조합으로 협상됐는가”까지 포함해야 합니다.

### 2) Middlebox 계약: 경로 중간 장비가 무엇을 깨는가

PQC/hybrid는 ClientHello가 커지고, ECH는 extension 구성이 달라집니다. 실제 장애는 보통 endpoint보다 경로에서 납니다. rustls 문서가 `X25519MLKEM768`에 대해 “예상치 못한 연결 실패가 있을 수 있다”고 직접 말하는 건, 이게 현실에서 흔하다는 신호로 봅니다.

- rustls manual: `X25519MLKEM768` 사용 시 예상치 못한 connection failure가 있을 수 있고, 사례로 특정 사이트(tldr.fail)를 언급하며 제보를 요청합니다.
  - 출처: [rustls manual: defaults](https://docs.rs/rustls/latest/rustls/manual/_05_defaults/index.html)[^6]

Middlebox 계약은 “실패하면 빠르게 classical로 내려가나?” 같은 fallback 정책까지 포함됩니다. 단, fallback이 항상 정답은 아닙니다. Harvest-now-decrypt-later를 막으려면 애초에 downgrade를 쉽게 만들면 안 됩니다. 그래서 fallback은 ‘정책’으로 선언해야지, 자연발생적으로 일어나게 두면 운영자가 나중에 추적하기 어렵습니다.

### 3) 성능/지연 계약: 비용이 어디에서 터지는가

PQC/hybrid는 CPU와 네트워크 모두 비용이 들어갑니다. 비용이 “조금 늘었다” 같은 표현으로 끝나면, 배포 후에 누군가가 장애로 인식합니다. 계약으로 만들려면 최소한 아래 정도는 수치로 남겨야 합니다.

- handshake latency: p50/p95/p99
- handshake bytes: ClientHello 크기, 전체 handshake 송수신 바이트
- CPU time: 서버 측 accept rate가 떨어지는지

### 4) 보안 계약: 스펙 위반이 실제 사고로 이어지는 구간

이번 ECH GHSA는 “인증이 깨지는 취약점”이라기보다는, **원래 숨기려던 inner name 대상 데이터가 outer로 흘러가는 스펙 위반**입니다. 이게 실제 사고로 이어지는 이유는 다음 두 가지가 동시에 맞물릴 수 있기 때문입니다.

- ECH는 outer SNI에 `public_name`을 두는 구조가 권장됩니다(RFC 9849).
- 애플리케이션이 handshake 전에 `writer()`로 데이터를 써서 buffer할 수 있습니다.

결국 “개발자가 평소 하던 습관”이 스펙 위반과 결합하면서 데이터가 의도치 않은 endpoint로 흘러갈 수 있었습니다.

---

## 0.23.48의 PQC 기본값 전환: aws-lc-rs로 몰리는 생태계

rustls가 PQC/hybrid를 “기본값”으로 끌어올릴 수 있었던 이유는 provider 구조 때문입니다. rustls 자체가 PQC를 구현하는 게 아니라, provider(대표적으로 aws-lc-rs)가 제공하는 key exchange group을 기본값에 포함시키고 우선순위를 조정합니다.

0.23.48에서 관찰해야 하는 변화는 세 갈래입니다.

### aws-lc-rs에서 `X25519MLKEM768` 우선순위가 기능 플래그를 넘어섬

릴리스 노트가 직접 말하는 핵심은 이겁니다.

- 예전: `prefer-post-quantum` feature가 켜졌을 때만 aws-lc-rs provider의 기본 key exchange group 순서가 hybrid 우선으로 바뀜.
- 지금(0.23.48): aws-lc-rs provider는 feature와 무관하게 `X25519MLKEM768`을 선호.

즉, “transitive dependency에서 default-features를 끄는 순간 PQC가 조용히 꺼진다” 같은 함정이 줄어듭니다. 반대로 말하면 “내가 모르는 사이에 PQC가 켜질 수 있다”는 의미도 됩니다.

- 출처: [rustls v/0.23.48 릴리스 노트](https://github.com/rustls/rustls/releases/tag/v%2F0.23.48)[^1]

### `ring`의 위치가 사실상 ‘레거시 provider’로 재정의됨

0.23.48에서 `rustls::crypto::ring::default_provider()`를 deprecated 처리한 이유가 명확합니다. “ring은 PQC 알고리즘을 지원하지 않기 때문”입니다.

이게 생태계에 주는 메시지는 단순합니다.

- rustls를 최신으로 따라가면서 PQC/hybrid를 목표로 하면 aws-lc-rs 쪽으로 이동해야 한다.
- ring을 고수한다면(예: 빌드/플랫폼 제약), 최소한 “PQC를 포기한 선택”임을 운영 문서/리스크 모델에 명시해야 한다.

- 출처: [rustls v/0.23.48 릴리스 노트](https://github.com/rustls/rustls/releases/tag/v%2F0.23.48)[^1]

### classical fallback의 우선순위가 P-384 중심으로 재정렬됨

P-384 우선순위 상승은 “PQC가 안 되는 환경을 어떻게 다룰 것인가”의 답변으로 읽힙니다. Mozilla가 hybrid가 불가한 곳에서 P-384를 권장하고, rustls가 그 방향으로 기본값을 맞춘 형태입니다.

- rustls: P-384를 X25519/P-256보다 우선
  - 출처: [rustls v/0.23.48 릴리스 노트](https://github.com/rustls/rustls/releases/tag/v%2F0.23.48)[^1]
- Mozilla: hybrid가 불가하면 P-384를 앞쪽으로
  - 출처: [Mozilla 블로그 글](https://blog.mozilla.org/en/mozilla/post-quantum-transition/)[^3]

여기서 중요한 운영 포인트는 “P-384가 좋아 보이니 켜자”가 아닙니다. **우리 트래픽의 경로에서 이 그룹들이 실제로 협상되는지**가 핵심입니다. 즉, 측정과 계약이 필요합니다.

---

## Rust Foundation이 “기본값 전환”을 직접 언급한 이유

Rust Foundation 글이 흥미로운 건, 단순 공지 수준이 아니라 “downstream consumer가 무엇을 점검해야 하는지”를 커맨드로 제공한다는 점입니다. 이건 재단이 보기에도 이 변화가 rustls 팀만의 변화가 아니라 **Rust 생태계 전체의 운영 이슈**로 번질 수 있다고 판단했다는 뜻으로 해석합니다.

Rust Foundation 글의 톤은 사실상 다음을 요구합니다.

- rustls downstream consumer는 0.23.48로 업데이트하라.
- 의존성 그래프에서 `prefer-post-quantum`이 꺼진 rustls를 찾는 방법을 제공한다.
- ring 사용 여부를 `cargo tree`로 점검하는 방법도 제공한다.

- 출처: [Rust Foundation: Rust, Post-Quantum Cryptography, and You](https://rustfoundation.org/media/rust-post-quantum-cryptography-and-you/)[^7]

내가 이걸 “파급이 크다”고 보는 이유는 두 가지입니다.

1) Rust의 네트워킹 스택은 hyper/reqwest/SDK 같은 공용 부품 비중이 높고, 이 계층에서 TLS 설정이 굳어지면 애플리케이션 개별 팀이 바꾸기 어렵습니다.
2) PQC/hybrid는 “보안팀이 좋아하는 변화”이면서 동시에 “SRE가 싫어할 수 있는 변화(지연/호환성 비용)”입니다. 이 둘의 충돌은 중앙 가이드가 없으면 조직에서 소모전이 됩니다.

즉, 기술적으로는 rustls 릴리스 노트 한 줄이지만, 운영적으로는 ‘조직 간 계약’이 됩니다.

---

## ECH 보안 이슈(GHSA-vp88-798v-h67f): 스펙 위반이 데이터 경로를 바꾼다

ECH는 개념 설명보다 “실패했을 때 무슨 일이 일어나야 하는가”가 훨씬 중요합니다. 이번 이슈도 그 지점에서 터졌습니다.

### ECH에서 outer/inner, 그리고 ‘ech_required’의 의미

ECH는 TLS 1.3에서 ClientHello의 민감한 부분(SNI 등)을 암호화해 관찰자에게 호스트네임을 숨기려는 메커니즘입니다. 클라이언트는 ECH를 제공할 때 실 ECH extension을 넣거나, 설정이 없으면 GREASE ECH를 보낼 수 있습니다. RFC 9849는 이 두 동작을 명시합니다.

- 출처: [RFC 9849: TLS Encrypted Client Hello](https://www.rfc-editor.org/rfc/rfc9849.html)[^8]

핵심은 “서버가 ECH를 받아들이지 않았을 때”입니다. RFC 9849는 ECH가 거절되었고(handshake는 outer로 진행되어 인증도 성공했을 때) 클라이언트가 **application data를 보내기 전에** ‘ech_required’ alert로 연결을 중단해야 한다고 요구합니다. GHSA 본문도 이 문장을 직접 인용합니다.

- GHSA가 지적한 스펙 요구사항(요지): ECH rejection 이후 인증이 성공하더라도, 클라이언트는 application data를 보내기 전에 ‘ech_required’로 abort해야 함.
  - 출처: [GHSA-vp88-798v-h67f](https://github.com/rustls/rustls/security/advisories/GHSA-vp88-798v-h67f)[^4]

### 취약점의 실제 메커니즘: buffer → encrypt queue → alert queue 순서 문제

GHSA가 설명하는 취약점 메커니즘은 개발자 관점에서 굉장히 구체적입니다.

- 영향을 받는 버전: rustls 0.23.44, 0.23.45
- 조건(세 가지가 모두 만족해야 함)
  1) `EchMode::Enable` 사용(GREASE는 비영향)
  2) handshake 완료 전에 application data를 write해서 buffer함
  3) 서버가 ECH config를 거절(reject)함(예: config stale)

그리고 가장 중요한 순서가 이겁니다.

- handshake 마지막에 rustls가 `ClientConnection::writer()`로 buffer된 plaintext를 `start_traffic()`에서 먼저 암호화/큐잉
- 그 다음에야 ECH reject 상태를 확인하고 ‘ech_required’ alert를 큐잉
- 애플리케이션은 handshake 실패를 에러로 받지만, fatal alert를 보내려고 `write_tls()`를 호출하면 “alert + 이미 큐잉된 application data”가 같이 전송될 수 있었음

- 출처: [GHSA-vp88-798v-h67f](https://github.com/rustls/rustls/security/advisories/GHSA-vp88-798v-h67f)[^4]

이건 공격자가 MITM으로 인증을 깨고 데이터를 훔치는 종류가 아닙니다. advisory가 강조하듯, outer server(`public_name`)는 정상적으로 인증된 서버입니다. 하지만 ECH의 목적(“inner name 대상으로 보내려던 데이터는 outer로 보내면 안 된다”)을 정면으로 위반합니다.

### 패치 버전과 운영 대응

RustSec는 patched 버전을 `>=0.23.46`으로 명시합니다. rustls 0.23.48까지 올리면 이 건은 “버전 레벨”에서는 정리됩니다.

- 출처: [RUSTSEC-2026-0347](https://rustsec.org/advisories/RUSTSEC-2026-0347)[^5]

다만 내 경험상, 이런 종류의 이슈는 “패치됐다”로 끝내면 재발합니다. 이유는 root cause가 “개발자가 handshake 전에 write하면 buffer되는 API”와 맞닿아 있기 때문입니다. 즉, 보안 계약의 일부로 아래를 문서화해야 합니다.

- ECH를 Enable로 사용하는 클라이언트에서는 handshake 완료 전 application data write를 금지(혹은 반드시 queue가 비어 있음을 보장)
- 라이브러리 업그레이드로 패치됐더라도, 애플리케이션 레벨에서 “handshake 완료 후 write”를 기본 규칙으로 고정

rustls는 별도의 API로 plaintext를 쓰는 `Connection::write()`를 제공하는데, 문서에 따르면 handshake가 완료되지 않으면 “키가 없으니 application data 암호화가 불가해서 실패한다”고 설명되어 있습니다. 이 API를 쓰는 방식은 “buffer를 만들지 않겠다”는 의도를 코드로 강제할 수 있습니다.

- 출처: [rustls Connection::write 문서](https://rustls.dev/docs/rustls/struct.Connection.html)[^9]

---

## PQC/hybrid의 기술적 실체: X25519 + ML-KEM-768, 그리고 ‘hybrid’라는 보험

0.23.48에서 기본으로 밀어주는 그룹 이름이 길어서 감각이 잘 안 옵니다. `X25519MLKEM768`은 사실상 “X25519(ECDH) + ML-KEM-768(KEM)”을 동시에 수행하고 두 결과를 결합하는 hybrid 구성입니다.

rustls manual은 이것을 “post-quantum-secure”로 분류하면서도 hybrid를 굳이 쓰는 이유를 적어둡니다. PQ 쪽이 깨졌을 때를 대비해 classical과 함께 묶어 hedge로 삼는다는 설명입니다.

- 출처: [rustls manual: defaults (X25519MLKEM768 설명)](https://docs.rs/rustls/latest/rustls/manual/_05_defaults/index.html)[^6]

여기서 ML-KEM-768은 NIST 표준(FIPS 203)으로 들어간 그 알고리즘입니다.

- 출처: [NIST FIPS 203 (ML-KEM 표준)](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf)[^10]

그리고 rustls는 aws-lc-rs provider에서 ML-KEM 계열을 별도 그룹(`MLKEM768`)로도 제공하지만, “보수적으로” 기본값에서는 hybrid를 우선으로 두고 pure ML-KEM은 기본 enable을 하지 않는다고 적어둡니다.

- 출처: [rustls manual: defaults (MLKEM768 별도 제공/기본 비활성)](https://docs.rs/rustls/latest/rustls/manual/_05_defaults/index.html)[^6]

이 지점이 운영에서 중요한 이유는, TLS 협상은 “클라이언트가 하고 싶은 것”이 아니라 “서버도 받을 수 있는 것”의 교집합으로 결정되기 때문입니다. 따라서 계약은 “클라이언트가 offer했는가”가 아니라 “실제로 negotiated 되었는가”여야 합니다.

---

## 업그레이드를 ‘계약’으로 만드는 실행 가능한 코드: negotiated 결과 + 지연 측정

여기서는 다음을 목표로 하는 작은 도구를 만듭니다.

- rustls 0.23.48로 TLS 서버/클라이언트를 직접 구동
- 연결마다 negotiated protocol/cipher suite/key exchange group을 출력
- 여러 번 반복해 handshake 지연을 측정

이 코드는 “장난감 echo” 수준에서 멈추지 않도록, HTTP/1.1 요청을 실제로 보내고 응답 바이트를 읽는 흐름까지 포함합니다. 또한 “우리는 어떤 조합으로 협상되었는지”를 로그로 남겨서, 업그레이드 전후 비교가 가능하게 만듭니다.

### 사전 준비: 로컬 테스트 인증서 생성

서버용 self-signed 인증서를 만듭니다.

```bash
mkdir -p certs
openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout certs/server.key \
  -out certs/server.crt \
  -days 30 \
  -subj "/CN=localhost"
```

### Cargo 프로젝트 구성

```bash
cargo new rustls_contract --bin
cd rustls_contract
mkdir -p src/bin
```

`Cargo.toml`은 rustls 0.23.48만 사용합니다.

```toml
[package]
name = "rustls_contract"
version = "0.1.0"
edition = "2024"

[dependencies]
rustls = "0.23.48"
```

> rustls의 provider 선택은 “크레이트 feature + 프로세스 기본 provider 설치”의 조합으로 결정되는 경우가 많습니다. 이 글의 코드는 aws-lc-rs provider를 명시적으로 설치합니다.

### TLS 서버: negotiated 결과를 출력하고 HTTP 응답을 반환

`src/bin/tls_server.rs`

```rust
use std::io::{Read, Write};
use std::net::{TcpListener, TcpStream};
use std::sync::Arc;
use std::thread;

use rustls::pki_types::{CertificateDer, PrivateKeyDer};
use rustls::pki_types::pem::PemObject;
use rustls::{ServerConfig, ServerConnection, StreamOwned};

fn handle_client(mut tcp: TcpStream, cfg: Arc<ServerConfig>) -> Result<(), Box<dyn std::error::Error>> {
    let mut conn = ServerConnection::new(cfg)?;
    let mut tls = StreamOwned::new(conn, tcp);

    // complete_io()는 내부적으로 read/write를 반복하면서 handshake를 진행합니다.
    tls.conn.complete_io(&mut tls.sock)?;

    // 여기서부터 계약의 핵심: "무엇이 협상됐는지"를 로그로 남깁니다.
    let version = tls.conn.protocol_version();
    let suite = tls.conn.negotiated_cipher_suite();
    let kx = tls.conn.negotiated_key_exchange_group();

    eprintln!("[server] negotiated: version={version:?} suite={suite:?} kx={:?}", kx.map(|g| g.name()));

    // 간단한 HTTP/1.1 처리
    let mut req = Vec::new();
    let mut buf = [0u8; 4096];

    // 요청을 대충 읽되, 실제 운영에서는 반드시 파서를 써야 합니다.
    let n = tls.read(&mut buf)?;
    req.extend_from_slice(&buf[..n]);

    let body = b"ok\n";
    let resp = format!(
        "HTTP/1.1 200 OK\r\nContent-Length: {}\r\nConnection: close\r\n\r\n",
        body.len()
    );

    tls.write_all(resp.as_bytes())?;
    tls.write_all(body)?;
    tls.flush()?;

    Ok(())
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // rustls 0.23.48의 방향성은 aws-lc-rs(provider) + hybrid 우선입니다.
    // 프로세스 기본 provider를 초기에 고정합니다.
    rustls::crypto::aws_lc_rs::default_provider().install_default();

    let certs = CertificateDer::pem_file_iter("certs/server.crt")
        .map_err(|e| format!("failed to read cert: {e}"))
        .collect::<Result<Vec<_>, _>>()?;

    let key = PrivateKeyDer::from_pem_file("certs/server.key")
        .map_err(|e| format!("failed to read key: {e}"))?;

    let cfg = ServerConfig::builder()
        .with_no_client_auth()
        .with_single_cert(certs, key)?;

    let cfg = Arc::new(cfg);

    let listener = TcpListener::bind("127.0.0.1:8443")?;
    eprintln!("[server] listening on https://127.0.0.1:8443");

    for stream in listener.incoming() {
        let tcp = stream?;
        let cfg = cfg.clone();
        thread::spawn(move || {
            if let Err(e) = handle_client(tcp, cfg) {
                eprintln!("[server] error: {e}");
            }
        });
    }

    Ok(())
}
```

이 코드가 계약에서 중요한 이유는, negotiated 결과를 서버가 직접 남긴다는 점입니다. 클라이언트에서만 보면 “클라이언트가 생각하는 협상 결과”이고, 서버 로그까지 같이 남겨야 middlebox/재시도/세션 재개 같은 변수를 분리하기 쉬워집니다.

참고로 negotiated 값을 얻는 API는 rustls가 공개하고 있고, `negotiated_cipher_suite()` / `negotiated_key_exchange_group()` 같은 메서드가 문서에 명시되어 있습니다.

- 출처: [rustls Connection API 문서(negotiated_cipher_suite / negotiated_key_exchange_group)](https://rustls.dev/docs/rustls/struct.Connection.html)[^9]

### TLS 클라이언트: 반복 연결 + 지연 측정 + negotiated 결과 출력

`src/bin/tls_probe.rs`

```rust
use std::io::{Read, Write};
use std::net::TcpStream;
use std::sync::Arc;
use std::time::{Duration, Instant};

use rustls::pki_types::{CertificateDer, ServerName};
use rustls::pki_types::pem::PemObject;
use rustls::{ClientConfig, ClientConnection, RootCertStore, StreamOwned};

fn one_request(cfg: Arc<ClientConfig>, host: &str, port: u16) -> Result<(Duration, usize), Box<dyn std::error::Error>> {
    let start = Instant::now();

    let tcp = TcpStream::connect((host, port))?;
    tcp.set_nodelay(true)?;

    let server_name = ServerName::try_from("localhost")?;
    let mut conn = ClientConnection::new(cfg, server_name)?;
    let mut tls = StreamOwned::new(conn, tcp);

    // handshake
    tls.conn.complete_io(&mut tls.sock)?;

    let version = tls.conn.protocol_version();
    let suite = tls.conn.negotiated_cipher_suite();
    let kx = tls.conn.negotiated_key_exchange_group();
    eprintln!("[client] negotiated: version={version:?} suite={suite:?} kx={:?}", kx.map(|g| g.name()));

    // 애플리케이션 데이터는 반드시 handshake 이후에 보냅니다.
    // (ECH 이슈를 겪은 조직이라면 이 규칙을 계약으로 박아두는 편이 안전합니다.)
    let req = b"GET / HTTP/1.1\r\nHost: localhost\r\nConnection: close\r\n\r\n";
    tls.write_all(req)?;
    tls.flush()?;

    let mut resp = Vec::new();
    tls.read_to_end(&mut resp)?;

    let elapsed = start.elapsed();
    Ok((elapsed, resp.len()))
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    rustls::crypto::aws_lc_rs::default_provider().install_default();

    // self-signed를 신뢰하기 위해 서버 인증서를 RootCertStore에 넣습니다.
    let mut roots = RootCertStore::empty();
    let server_cert = CertificateDer::from_pem_file("certs/server.crt")?;
    roots.add(server_cert)?;

    let cfg = ClientConfig::builder()
        .with_root_certificates(roots)
        .with_no_client_auth();

    let cfg = Arc::new(cfg);

    let mut times = Vec::new();
    let mut bytes = Vec::new();

    for _ in 0..30 {
        let (t, b) = one_request(cfg.clone(), "127.0.0.1", 8443)?;
        times.push(t);
        bytes.push(b);
    }

    times.sort();
    let p50 = times[times.len() / 2];
    let p95 = times[times.len() * 95 / 100];
    let min = times[0];
    let max = times[times.len() - 1];

    let avg = times.iter().map(|d| d.as_micros() as u128).sum::<u128>() / times.len() as u128;

    eprintln!("[summary] n={} min={:?} p50={:?} p95={:?} max={:?} avg={}us", times.len(), min, p50, p95, max, avg);
    eprintln!("[summary] resp_bytes(avg)={} ", bytes.iter().sum::<usize>() / bytes.len());

    Ok(())
}
```

### 실행

터미널 1:

```bash
cargo run --bin tls_server
```

터미널 2:

```bash
cargo run --bin tls_probe
```

이제 업그레이드 전/후, 혹은 provider/feature 구성을 바꾼 전/후에 다음을 비교할 수 있습니다.

- negotiated kx group이 `X25519MLKEM768`인지, P-384로 내려갔는지
- cipher suite이 AES-256 쪽으로 갔는지
- handshake 지연 분포(p50/p95)가 얼마나 변했는지

이게 “호환성 테스트 계약”의 최소 단위입니다. 연결이 되냐 안 되냐만 보면, 배포 후에 바뀐 기본값을 추적할 방법이 없습니다.

---

## ECH를 Enable로 켤 때의 개발 규칙: “handshake 완료 전 write 금지”를 코드로 강제

이번 GHSA는 패치 버전으로 올리면 정리되지만, 나는 조직 규칙을 바꾸는 계기로 삼는 편이 낫다고 봅니다. 실제로는 다음이 동시에 일어납니다.

- 어떤 팀은 ECH를 Enable로 켭니다(내부 프록시/프라이빗 PKI/특정 도메인 등).
- 어떤 팀은 HTTP 클라이언트를 wrapper로 감싸고, “연결 생성과 동시에 첫 요청을 write”하는 패턴을 씁니다.

이 패턴은 rustls가 내부적으로 plaintext를 buffer하는 `writer()` 계열 API와 결합되면 위험해질 수 있습니다. GHSA가 문제로 지적한 것도 바로 “handshake 전에 buffer된 application data”입니다.

- 출처: [GHSA-vp88-798v-h67f](https://github.com/rustls/rustls/security/advisories/GHSA-vp88-798v-h67f)[^4]

내가 선호하는 대응은 두 단계입니다.

1) 애플리케이션 레벨에서는 `complete_io()` 혹은 handshake 완료 여부를 확인한 뒤에만 application write를 허용하는 wrapper를 제공합니다.
2) 가능하면 `Connection::write()`처럼 “handshake 전에는 실패”하는 API를 선택해, buffer가 생기지 않도록 설계합니다.

rustls 문서에서도 `Connection::write()`는 handshake가 끝나지 않으면 실패한다고 명시합니다.

- 출처: [rustls Connection::write 문서](https://rustls.dev/docs/rustls/struct.Connection.html)[^9]

이 규칙은 ECH를 안 쓰는 팀에도 도움이 됩니다. handshake 상태가 불명확한 상태에서 애플리케이션 데이터 write를 허용하는 건, TLS 1.3 0-RTT(early data) 같은 다른 복잡성까지 불러오는 출발점이 되기 때문입니다.

---

## cipher suite / key exchange / QUIC까지 포함하는 “업그레이드 계약서” 체크리스트

여기부터는 내가 실제로 계약서 형태로 정리하는 항목입니다. 팀마다 환경이 달라서 그대로 복붙하긴 어렵지만, 최소한 이 관점으로 쪼개야 업그레이드가 덜 흔들립니다.

### 1) Key exchange 계약

- [ ] 클라이언트에서 실제 negotiated kx group을 로깅한다 (`negotiated_key_exchange_group()`)
- [ ] 서버에서도 동일하게 로깅한다
- [ ] `X25519MLKEM768`이 협상되지 않는 비율(%)을 대시보드로 만든다
- [ ] fallback이 발생했을 때 원인 분류(서버 미지원 / middlebox / 오래된 클라이언트 / 특정 ASN/리전)

rustls 0.23.48이 기본값으로 P-384를 X25519/P-256 앞에 둔 사실은 “fallback은 P-384로 모으겠다”는 신호입니다.

- 출처: [rustls v/0.23.48 릴리스 노트](https://github.com/rustls/rustls/releases/tag/v%2F0.23.48)[^1]

### 2) cipher suite 계약

rustls 기본값은 AES-256을 선호하도록 구성되어 있고, 문서에서 성능 비용(약 40%)까지 적어둡니다. 이건 실제로 비용이 될 수 있으니, 계약에 들어가야 합니다.

- [ ] negotiated cipher suite 로깅
- [ ] 특정 플랫폼(AES 가속이 약한 환경)에서는 CHACHA20 우선으로 재정렬이 필요한지 확인

- 출처: [rustls manual: defaults (AES-256 vs AES-128 성능/보안 트레이드오프)](https://docs.rs/rustls/latest/rustls/manual/_05_defaults/index.html)[^6]

### 3) provider 계약

- [ ] 의존성 그래프에서 ring이 켜져 있는지 점검
- [ ] 프로세스 시작 시 `install_default()`를 명시적으로 호출해 provider를 고정
- [ ] provider가 바뀌면(예: 테스트 바이너리/서브커맨드) negotiated 결과가 어떻게 달라지는지 비교

0.23.48에서 ring provider가 deprecated 된 건 단지 경고가 아니라, “PQC/hybrid를 목표로 하면 provider를 선택해야 한다”는 강제입니다.

- 출처: [rustls v/0.23.48 릴리스 노트](https://github.com/rustls/rustls/releases/tag/v%2F0.23.48)[^1]

Rust Foundation 글은 `cargo tree` 기반 점검 커맨드까지 제공합니다. 이건 실전에서 그대로 쓸 수 있습니다.

- 출처: [Rust Foundation 글(점검 커맨드 포함)](https://rustfoundation.org/media/rust-post-quantum-cryptography-and-you/)[^7]

### 4) ECH 계약

ECH는 “켜면 좋은 기능”이 아니라 “운영 계약이 필요한 기능”입니다.

- [ ] ECH Enable을 켠 클라이언트는 handshake 전 write를 금지
- [ ] ECH rejection을 메트릭으로 수집(재시도 비율, retry_configs 변화)
- [ ] ECH가 실패할 때 데이터가 outer로 나가면 안 된다는 요구사항을 보안 계약에 명시

GHSA가 지적한 스펙 위반은 RFC 9849의 요구사항을 직접 위반합니다.

- 출처: [RFC 9849](https://www.rfc-editor.org/rfc/rfc9849.html)[^8]
- 출처: [GHSA-vp88-798v-h67f](https://github.com/rustls/rustls/security/advisories/GHSA-vp88-798v-h67f)[^4]

### 5) QUIC 계약(해당되는 경우)

0.23.48 릴리스 노트에는 QUIC 관련 API 체크 강화가 포함되어 있습니다. QUIC을 쓰는 클라이언트/서버는 “provider가 QUIC 호환 cipher suite(TLS13_AES_128_GCM_SHA256)를 갖고 있는지” 같은 전제조건이 깨질 수 있고, 이 경우는 배포 게이트에서 막아야 합니다.

- 출처: [rustls 릴리스 노트(0.23.48 요약 중 QUIC API 체크)](https://github.com/rustls/rustls/releases)[^1]

---

## “업그레이드가 어려운 환경”을 먼저 분리하는 기준

PQC/hybrid를 기본값으로 받아들이기 어려운 환경은 분명 있습니다. 중요한 건 “우리도 PQC 해야 한다”는 구호가 아니라, 어떤 환경을 예외로 두는지 기준을 세우는 겁니다.

내가 예외로 분리하는 대표 케이스는 다음입니다.

1) 빌드/플랫폼 제약으로 aws-lc-rs가 현실적으로 부담인 타깃(임베디드, 일부 모바일 크로스컴파일 파이프라인 등)
2) 중간 장비가 TLS ClientHello 크기/확장에 취약해서 장애가 반복되는 네트워크 구간
3) 라이선스 정책 상 aws-lc-rs 사용을 조직적으로 꺼리는 경우

세 번째 케이스는 조직마다 다르지만, 실제로 “aws-lc-rs 라이선스 때문에 피하고 싶다”는 니즈가 있음을 보여주는 문서/크레이트들이 존재합니다.

- 출처: [rustls_pq_addon 문서(aws-lc-rs 라이선스 회피 니즈 언급)](https://docs.rs/rustls-pq-addon/latest/rustls_pq_addon/)[^11]

이런 예외 케이스가 존재하더라도, 0.23.48 이후의 방향성은 명확합니다. ring provider는 PQC 미지원 때문에 deprecated 되었고, 기본값은 hybrid를 선호합니다.

- 출처: [rustls v/0.23.48 릴리스 노트](https://github.com/rustls/rustls/releases/tag/v%2F0.23.48)[^1]

따라서 예외를 인정하더라도 “예외를 위한 별도 계약(예: classical-only 구간, 별도 모니터링, 별도 위험 승인)”이 필요합니다.

---

## 정리: rustls 0.23.48을 올리는 순간, 테스트의 대상이 TLS가 아니라 ‘경로’가 된다

rustls 0.23.48은 `X25519MLKEM768` 선호를 기본값으로 끌어올리면서, PQC/hybrid를 “일부 실험 기능”에서 “생태계 표준 경로”로 바꿨습니다. 동시에 ring provider를 PQC 미지원 이유로 deprecated 처리하면서, provider 선택을 기술 선택이 아니라 제품 선택처럼 만들었습니다. 

ECH 쪽은 반대로 “새 기능이 위험해질 수 있는 경계”를 보여줍니다. 이번 GHSA는 인증이 깨지는 문제가 아니라, ECH가 숨기려던 inner 대상 데이터가 outer(`public_name`)로 흘러갈 수 있었던 스펙 위반이었고, 그 트리거는 handshake 완료 전 write라는 개발 습관이었습니다. 

그래서 이 업그레이드는 라이브러리 버전 업이 아니라, cipher suite / key exchange / middlebox / 성능까지 포함한 호환성 테스트 계약으로 다루는 편이 맞습니다.

- E2E로 negotiated 결과를 로그/메트릭으로 남기고
- 실패를 “연결 실패”가 아니라 “계약 위반”으로 분류하고
- 예외 케이스는 예외 계약으로 따로 격리하는 것

이렇게 정리해야 0.23.48의 변화(기본값의 변화)를 운영이 흡수할 수 있습니다.

---

## 참고 자료

- [rustls v/0.23.48 릴리스 노트](https://github.com/rustls/rustls/releases/tag/v%2F0.23.48)
- [rustls 릴리스 목록](https://github.com/rustls/rustls/releases)
- [Rust Foundation: Rust, Post-Quantum Cryptography, and You](https://rustfoundation.org/media/rust-post-quantum-cryptography-and-you/)
- [GitHub Security Advisory: GHSA-vp88-798v-h67f](https://github.com/rustls/rustls/security/advisories/GHSA-vp88-798v-h67f)
- [RustSec Advisory: RUSTSEC-2026-0347](https://rustsec.org/advisories/RUSTSEC-2026-0347)
- [RFC 9849: TLS Encrypted Client Hello](https://www.rfc-editor.org/rfc/rfc9849.html)
- [Mozilla: Accelerating Mozilla's post-quantum cryptography transition](https://blog.mozilla.org/en/mozilla/post-quantum-transition/)
- [rustls manual: defaults](https://docs.rs/rustls/latest/rustls/manual/_05_defaults/index.html)
- [NIST FIPS 203 (ML-KEM)](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf)
- [rustls Connection API 문서](https://rustls.dev/docs/rustls/struct.Connection.html)
- [AWS SDK for Rust 문서(기본 TLS provider가 rustls+aws-lc-rs임을 언급)](https://docs.aws.amazon.com/sdk-for-rust/latest/dg/http.html)

[^1]: <https://github.com/rustls/rustls/releases>
[^2]: <https://docs.rs/rustls/latest/src/rustls/lib.rs.html>
[^3]: <https://blog.mozilla.org/en/mozilla/post-quantum-transition/>
[^4]: <https://github.com/rustls/rustls/security/advisories/GHSA-vp88-798v-h67f>
[^5]: <https://rustsec.org/advisories/RUSTSEC-2026-0347>
[^6]: <https://docs.rs/rustls/latest/rustls/manual/_05_defaults/index.html>
[^7]: <https://rustfoundation.org/media/rust-post-quantum-cryptography-and-you/>
[^8]: <https://www.rfc-editor.org/rfc/rfc9849.html>
[^9]: <https://rustls.dev/docs/rustls/struct.Connection.html>
[^10]: <https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf>
[^11]: <https://docs.rs/rustls-pq-addon/latest/rustls_pq_addon/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
