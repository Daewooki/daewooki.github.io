---
title: "Cloudflare Network Route Leak이 R2 장애로 번지는 경로"
description: "외부 BGP route leak이 Anycast·CDN·오브젝트 스토리지·애플리케이션 오류로 전파되는 고리를 SRE 체크리스트로 정리합니다."
date: 2026-12-29 13:29:03 +0900
categories: ["News", "Networking"]
tags: ["bgp", "route-leak", "cloudflare", "r2", "sre", "multi-cdn"]
render_with_liquid: false
---

## 사건 정리: 35분짜리 route leak이 남기는 운영 비용
Cloudflare Status에는 **Network Route Leak** 사건이 `Resolved`로 기록되어 있습니다. 시작 시각은 2026-12-28 17:35 UTC, 종료 시각은 2026-12-28 18:10 UTC로 표기되어 35분간 지속됐습니다.[^1]

KST(UTC+9)로 환산하면 2026-12-29 02:35 KST부터 03:10 KST까지입니다. 사용자가 적어둔 “오늘: 2026-12-29 KST”라는 맥락에서 보면, 이 사건은 한국 시간으로는 사실상 오늘 새벽에 일어난 라우팅 이슈입니다.

Cloudflare가 공개한 본문 업데이트는 한 줄뿐입니다.

- “One of Cloudflare's peers experienced a route leak, affecting network performance in South America. We have mitigated impact.”[^1]

그리고 Affected services는 `R2` 하나로 표시됩니다.[^1]

여기서 중요한 제약이 있습니다.

- Cloudflare Status만 보면 “어떤 peer였는지”, “어떤 prefix가 어떤 형태로 leak됐는지”, “어떤 ASN/지역/ISP가 얼마나 영향을 받았는지”, “패킷 로스/지연/리라우팅이 어느 정도였는지” 같은 디테일은 확인할 수 없습니다.
- 그러므로 이 글에서 사건 원인을 특정 ASN/사업자/설정 실수로 단정하는 것은 불가능합니다.

그 대신, IETF가 정의하는 route leak의 작동 방식과 Anycast 서비스의 트래픽 수렴 방식, 그리고 오브젝트 스토리지(R2)가 애플리케이션에 들어오는 경로를 연결해서 “외부 라우팅 사고를 전제로 한 설계 점검”으로 번역하는 게 더 생산적이라고 봅니다.

## BGP route leak은 무엇이고, 왜 네트워크 성능 문제로 먼저 보이나
IETF RFC 7908은 route leak을 “의도된 범위를 넘어선 라우팅 announcement의 전파”로 정의합니다. 즉, 어떤 AS가 학습한 경로를 정책상 내보내면 안 되는 이웃에게 내보내는 종류의 사고를 포함합니다.[^2]

이 정의가 운영 관점에서 중요한 이유는 두 가지입니다.

첫째, route leak은 반드시 완전한 단절(blackhole)로만 나타나지 않습니다. RFC 7908도 결과가 “unintended path로의 트래픽 redirection”일 수 있고, overload/blackhole이 동반될 수도 있고 아닐 수도 있다고 설명합니다.[^2]

둘째, route leak은 네트워크 정책/사업자 관계(provider/customer/peer) 가정이 깨지면서 발생하는 경우가 많습니다. 그래서 “패킷은 가는데 느리다”, “특정 대륙만 느리다”, “특정 ISP만 터진다”, “Anycast catchment가 갑자기 바뀐다”처럼 애매한 형태로 시작합니다. 이게 SRE에게 더 까다롭습니다. 장애가 5xx로 시작하지 않고 RTT 증가, TCP retransmission 증가, TLS handshake 지연 같은 형태로 시작하기 때문입니다.

여기에 Anycast가 겹치면 증상이 더 다양해집니다. Cloudflare는 Anycast를 기반으로 트래픽을 가까운 data center로 유도한다는 점을 Fundamentals 문서에서 명시합니다.[^3]

Anycast는 “클라이언트가 어디 PoP로 들어오느냐”가 고정된 규칙이 아니라, BGP가 선택한 경로의 결과물입니다. 즉 route leak은 곧 Anycast 서비스의 트래픽 분배 함수 자체를 흔듭니다.

Cloudflare Connect 세션(Anycast prefix advertisement 전략을 다루는 발표)에서도, 상호접속/정책/광고 전략에 따라 특정 지역 트래픽이 의도치 않게 먼 PoP로 라우팅될 수 있다는 취지의 설명이 나옵니다.[^4]

이 지점부터는 네트워크 팀만의 일이 아닙니다. “정상 라우팅”을 전제로 짠 애플리케이션/캐시/헬스체크/타임아웃/재시도 정책이 한 번에 의미를 잃을 수 있습니다.

## Anycast·CDN에서 route leak이 서비스 장애로 번지는 전파 경로
Cloudflare Status의 표현은 “network performance”입니다.[^1] 여기서 실전 전파 경로를 애플리케이션 관점으로 풀면 보통 아래 순서로 진행됩니다.

### 1) Catchment 변화: 사용자 ↔ PoP 매칭이 바뀐다
Anycast 서비스는 같은 IP prefix를 여러 PoP에서 광고합니다. 평상시에는 사용자가 가까운 PoP에 붙습니다. 그런데 route leak이 발생하면, 일부 AS/지역에서 특정 PoP로 가는 경로가 갑자기 더 “좋은” 경로처럼 보이거나(예: 더 짧은 AS_PATH), 기존 경로가 밀려나면서 트래픽이 예상 밖의 PoP로 쏠릴 수 있습니다.

이때의 문제는 단순히 거리 문제가 아닙니다.

- RTT 증가로 TCP slow start가 길어집니다.
- TLS handshake 왕복이 늘어나고, 특히 모바일/고지연 환경에서 체감이 폭발합니다.
- L7에서 timeout(예: 2s)을 촘촘하게 잡은 서비스는 “에러율”이 먼저 올라갑니다.

### 2) PoP 내부 자원 병목: CPU보다 먼저 네트워크 큐가 차는 유형
트래픽이 특정 PoP로 쏠리면, 그 PoP의 네트워크/conntrack/커널 큐/로드밸런서 계층에서 먼저 흔들립니다. 이건 애플리케이션 CPU 스케일 아웃으로 해결이 안 됩니다.

그리고 Anycast 서비스의 장점(분산)이 route leak 상황에서는 반대로 “쏠림을 증폭”시키기도 합니다. 특정 PoP가 더 선호되는 경로로 선택되면, 그 PoP는 더 많은 트래픽을 받으면서 더 혼잡해지고, 혼잡이 더 많은 retransmission을 만들고, 결국 더 많은 동시 연결/재시도를 유도해 병목을 강화합니다.

### 3) 헬스체크의 착시: 내부에서는 정상, 외부에서는 장애
여기서부터 SRE가 흔히 겪는 착시가 발생합니다.

- PoP 내부에서 오리진으로 가는 egress는 멀쩡할 수 있습니다.
- 오리진에서 PoP로 오는 트래픽도 멀쩡할 수 있습니다.
- 그런데 특정 지역 사용자의 ingress 경로만 깨져서, 사용자는 장애를 겪습니다.

이게 “regional partial outage”의 전형입니다. 그래서 Cloudflare Load Balancing 문서가 따로 “Regional health”라는 기능을 만들고, 전역 단일 헬스 판정이 지역별 reachability 차이를 가릴 수 있다는 점을 경고합니다.[^5]

### 4) L7 재시도/타임아웃이 장애를 확대한다
route leak이 만드는 건 흔히 “느림”인데, 애플리케이션은 느림을 “실패”로 취급하고 재시도를 시작합니다.

- 클라이언트 SDK 재시도
- API Gateway/Ingress 재시도
- Worker/Function 재시도
- 백엔드 내부 호출 재시도

이게 겹치면, 35분짜리 라우팅 이벤트가 2~3시간짜리 시스템 불안정으로 번집니다. 느림은 에러율보다 먼저 관측되는데, 운영은 에러율을 기준으로 동작하는 경우가 많아서(오토스케일, 알람, 장애 선언 등) 반응이 늦어집니다.

## R2가 껴 있을 때 전파가 더 복잡해지는 이유
Cloudflare Status는 영향을 받은 컴포넌트를 R2로 표시했습니다.[^1] R2는 단순한 “스토리지”가 아니라 Cloudflare 네트워크 위에 얹힌 분산 구성입니다.

Cloudflare R2 문서(How R2 works)는 R2 아키텍처를 다음 구성요소로 설명합니다.

- R2 Gateway: 모든 API 요청의 entry point이며 인증/라우팅 로직을 담당, Cloudflare Workers를 통해 글로벌 네트워크에 배포[^6]
- Metadata Service: Durable Objects 기반의 분산 레이어로 강한 일관성을 위한 메타데이터 저장/관리[^6]
- Tiered Read Cache: Cloudflare Tiered Cache를 사용해 읽기를 사용자 가까이에서 서빙[^6]

이 구조는 장점이 많지만, route leak 같은 “인터넷 경로 이상”이 끼면 애플리케이션 관점의 실패 모드가 다양해집니다.

### 1) 오브젝트 읽기(read)가 느려져도 앱은 전체가 느려진다
오브젝트 스토리지는 애플리케이션의 핫패스에 들어오기 쉽습니다.

- HTML에서 참조하는 JS/CSS/image
- API가 반환하는 presigned URL
- 프로필 이미지/첨부파일
- feature flag/모델 파일 같은 런타임 의존 리소스

특히 웹은 한 페이지가 30~100개의 오브젝트에 의존하는 경우가 흔합니다. 오브젝트 한두 개의 tail latency가 전체 페이지 실패율을 끌어올립니다.

### 2) 일관성(strong consistency) 모델이 장애 시 복구 비용을 키운다
R2는 strong consistency를 강조합니다.[^6] strong consistency는 정상 시에는 단순하지만, 부분 장애에서는 “쓰기(write)가 실패했을 때의 의미”를 더 엄격하게 정의해야 합니다.

- write가 실패하면 롤백 가능한가
- 재시도 시 idempotency가 보장되는가
- 멀티 스토리지(예: R2+S3)로 dual-write할 때 충돌을 어떻게 다룰 건가

이건 네트워크 팀이 해결할 수 있는 문제가 아니라, 애플리케이션 설계 문제입니다.

### 3) 캐시는 살았는데, 오리진 우회가 막혀서 장애가 커지는 패턴
R2 자체에 tiered read cache가 있고[^6], Cloudflare Tiered Cache도 별도 기능으로 존재합니다.[^7] 그런데 route leak 같은 상황에서는 “cache hit은 괜찮은데 miss가 폭발적으로 느려지는” 현상이 자주 나옵니다.

- 평소: miss 비율이 낮아서 문제가 감춰짐
- 이벤트: 라우팅이 꼬이면서 miss 경로(upper tier fetch/origin fetch)의 RTT가 증가
- 결과: 특정 파일이 cold 상태인 지역/PoP에서만 장애

그래서 캐시 히트율만으로는 위험을 평가하기 어렵고, miss 경로의 SLO를 따로 잡는 쪽이 운영 비용이 적게 듭니다.

## 설계 체크리스트로 번역 1: 멀티 CDN/멀티 오리진을 “전환 가능한 상태”로 만들기
멀티 CDN이 유행어처럼 소비될 때가 있는데, route leak을 겪고 나면 멀티 CDN은 유행어가 아니라 운영 기술 부채가 됩니다. 핵심은 “계약서에 멀티 벤더가 있다”가 아니라, 전환이 자동화되어 있고 전환 후에도 서비스가 의미 있는 품질로 동작하느냐입니다.

### DNS 기반 전환의 현실: TTL과 캐시 때문에 느리게 움직인다
DNS routing은 구현 난이도가 낮지만, DNS는 본질적으로 캐시가 존재합니다. Google Cloud DNS 문서도 resolver 캐시 때문에 steering이 부정확할 수 있다고 명시합니다.[^8]

AWS Route 53 FAQ는 DNS Failover를 쓸 때 TTL을 60초 이하로 권장합니다.[^9] 이 말은 뒤집어 보면, TTL을 길게 잡으면 장애 시 전환이 더 느리다는 뜻입니다.

route leak은 35분 같은 짧은 이벤트도 가능합니다.[^1] TTL 300s~600s로 운영하면, 감지→판단→변경→전파가 사실상 늦습니다. 그래서 DNS 전환이 필요하면 “짧은 TTL을 감당할 수 있는지(쿼리 비용/권한/레이트리밋/레코드 운영)”를 먼저 계산해야 합니다.

### steering 정책은 “latency 최적화”보다 “실패 모드 최소화”가 우선이다
Cloudflare Load Balancing은 pool weights, steering, fallback pool, 지역 매칭(pool sets) 같은 기능을 제공합니다.[^10] 이런 기능을 잘 쓰면 성능 최적화도 가능하지만, route leak 같은 사고에서는 우선순위가 바뀝니다.

- 최적화: 지연이 가장 낮은 CDN으로 보낸다
- 회복력: 지연/실패가 비정상인 경로를 빨리 버리고, “충분히 괜찮은” 경로로 보낸다

둘을 동시에 달성하려고 하면 정책이 복잡해지고, 복잡도 자체가 장애 원인이 됩니다.

### 전환 단위는 “도메인”이 아니라 “기능”이어야 한다
멀티 CDN 설계에서 자주 놓치는 건 전환 단위입니다.

- `www.example.com` 전체를 한 번에 전환하면 blast radius가 큽니다.
- 정적 asset 도메인(`static.example.com`)만 전환 가능하면 페이지 완전 장애를 피할 수 있습니다.
- API 도메인과 asset 도메인을 분리하면, route leak이 asset에만 영향을 줄 때 API는 살릴 수 있습니다.

Cloudflare R2를 직접 public endpoint로 서빙하는 경우, asset 도메인 분리+fallback은 특히 효과가 큽니다. R2가 영향을 받아도 API는 살아 있고, API가 살아 있으면 “부분 기능 저하”로 바꿀 수 있기 때문입니다.

## 설계 체크리스트로 번역 2: 리전/PoP 가중치와 regional health를 운영 도구로 쓰기
Cloudflare Status는 “South America network performance”를 언급합니다.[^1] 즉, 전 세계 동시 장애가 아니라 특정 대륙/경로 중심 이슈였을 가능성이 높습니다(정확한 범위는 Status만으로 알 수 없습니다).

이런 사건에서 중요한 건 “전역 failover”가 아니라 “지역별 회피”입니다.

Cloudflare Load Balancing 문서의 Regional health는 지역마다 다른 reachability를 빠르게 반영해, 전역 판정이 바뀌지 않아도 특정 지역에서만 우회할 수 있다고 설명합니다.[^5]

이 기능을 Cloudflare만의 얘기로 보면 아깝습니다. 패턴은 일반화할 수 있습니다.

- 관측: 지역 A에서만 실패율이 상승한다
- 판정: 지역 A 트래픽은 endpoint X로 보내지 않는다
- 지속: 지역 B/C는 정상 경로 유지

이게 멀티 리전 멀티 오리진에서 가장 비용 효율적인 회복력입니다. 전체를 전환하면 정상 구간까지 함께 흔들리기 때문입니다.

또한 Cloudflare Load Balancing의 pool sets는 지역/국가/region code 매칭으로 “지역별 다른 steering 정책”을 줄 수 있다고 설명합니다.[^11] 이 역시 개념만 보면, 어떤 Global Traffic Manager든 결국 “정책의 공간 분할”이 핵심이라는 뜻입니다.

## 설계 체크리스트로 번역 3: 헬스체크는 라우팅 사고를 감지할 수 있어야 한다
라우팅 사고에서 헬스체크가 무력해지는 이유는 “헬스체크가 보는 인터넷”과 “사용자가 보는 인터넷”이 다를 수 있기 때문입니다.

### 내부 헬스체크만으로는 부족하다
데이터센터 내부에서 오리진이 살아 있는지 확인하는 건 중요하지만, route leak에서는 거기까지 트래픽이 도달하지 못하거나(혹은 비정상 경로로 느리게 도달) 문제가 발생합니다.

그래서 헬스체크는 최소 3개의 층으로 나누는 편이 안전합니다.

1) origin health: 오리진 애플리케이션/DB 관점
2) edge-to-origin health: CDN/PoP에서 오리진으로의 경로 관점
3) user-to-edge health: 사용자가 edge에 붙는 경로 관점

3)은 보통 synthetic probe를 여러 ASN/지역에서 쏘는 형태가 됩니다. 이게 구현이 어렵다는 이유로 빠지는데, 이번 사건 같은 상황에서는 3)이 없으면 “장애인지 아닌지” 자체가 불명확해집니다.

### vendor status는 신호지만, 자동화의 트리거로 쓰려면 API를 붙여야 한다
Cloudflare는 Status API를 제공하고, HTML scraping 대신 API 사용을 권고합니다.[^12]

여기서 중요한 건 “Status를 보면 된다”가 아니라, Status를 운영 자동화의 데이터로 쓸지 말지입니다.

- 라우팅 사고는 내 서비스에도 영향을 줄 수 있고, 안 줄 수도 있습니다.
- 그래서 vendor status만으로 바로 전환하면 오탐 전환이 늘 수 있습니다.

내 경우는 vendor status를 “전환 조건”이 아니라 “관측 강화 조건”으로 씁니다.

- Status에서 네트워크/라우팅 계층 사건이 열리면
- synthetic probe 샘플링 레이트를 올리고
- 일부 기능을 방어적으로 바꾸는(예: write를 큐에 넣고 ack를 늦추지 않기) 식입니다.

전환을 자동화하려면 “내 관측 지표로도 실패가 확인될 때만”이 안전합니다.

## 설계 체크리스트로 번역 4: 캐시/오리진 우회, 그리고 stale 전략
route leak은 많은 경우 “느려짐”이므로, 캐시가 가진 힘이 커집니다. 캐시 전략은 성능이 아니라 가용성 전략이 됩니다.

### stale-if-error는 네트워크 사건에 가장 현실적인 방어막이다
RFC 5861은 stale-if-error와 stale-while-revalidate 같은 HTTP cache-control 확장을 정의합니다. stale-if-error는 5xx나 네트워크 오류가 발생했을 때 stale 응답을 반환할 수 있게 해 가용성을 높인다고 설명합니다.[^13]

Cloudflare 문서도 Cache-Control의 stale-if-error를 설명하고, 5xx(500/502/503/504)에서 stale 사용이 트리거된다고 명시합니다.[^14]

이때 운영 포인트는 한 가지입니다.

- stale은 “장애를 숨긴다”가 아니라 “장애의 모양을 바꾼다”입니다.

stale이 켜져 있으면 에러율은 줄지만, 관측이 어려워질 수 있습니다. Workers 캐시 디버깅 문서는 `Cf-Cache-Status: STALE`이 Worker 실패를 가릴 수 있고, 로깅으로 구분하라고 설명합니다.[^15]

즉, stale을 켜려면 STALE을 관측 지표로 승격해야 합니다.

### Tiered Cache는 miss 경로의 비용을 줄이지만, miss SLO는 별도로 봐야 한다
Cloudflare Tiered Cache는 lower-tier가 miss일 때 upper-tier를 통해 origin fetch를 집중시켜 origin 부하를 줄이는 구조를 설명합니다.[^7] 이 구조는 평상시 비용을 줄여주지만, 라우팅 사고에서는 “upper-tier 경로가 길어지는” 문제가 생길 수 있습니다.

그래서 운영적으로는 아래를 분리해서 봐야 합니다.

- cache HIT latency / error
- cache MISS latency / error

둘을 합치면 “평소 HIT 비율이 높아서 안전해 보이는 착시”가 생깁니다.

### 오리진 우회는 기능 단위로 설계해야 한다
오브젝트 스토리지가 흔들릴 때 모든 기능을 살리려 하면 비용이 폭발합니다. 대신 기능을 나눠야 합니다.

- 로그인/결제/쓰기(write) 기능은 강한 일관성을 요구한다
- 정적 리소스/읽기(read) 기능은 stale로도 버틸 수 있다

R2 같은 스토리지가 흔들릴 때 읽기는 stale/대체 CDN으로 우회하고, 쓰기는 큐/비동기로 흡수하는 식이 더 현실적입니다.

내가 예전에 Cloudflare 장애를 “애플리케이션 SLO 관점에서 어떻게 전 서비스 에러로 번지는지”로 풀었던 글들이 있는데, 이번 사건은 그 패턴의 네트워크 계층 버전이라고 보는 쪽이 이해가 빠릅니다.

- [Cloudflare IAD 성능 이슈가 전 서비스 에러로 번지는 패턴](https://daewooki.github.io/posts/cloudflare-iad-incident-resilience/)
- [Cloudflare Ashburn(IAD) 구간 5xx 급증이 SLO를 깨는 방식](https://daewooki.github.io/posts/cloudflare-iad-pop-outage-slo/)

여기서는 내용을 반복하지 않고, “라우팅 사건 가정”에 맞게 체크리스트를 바꾸는 데 집중합니다.

## 작은 실험: route leak성 장애를 L7에서 빨리 버리고 우회하기
네트워크 계층의 route leak을 로컬에서 그대로 재현하기는 어렵습니다. 대신 애플리케이션에 중요한 건 “특정 upstream이 갑자기 도달 불가능/극단적으로 느림”이 되는 실패 모드입니다. 이 실패 모드에 대해, L7 프록시가 outlier detection과 circuit breaking으로 빠르게 우회하는지 확인하는 실험을 구성할 수 있습니다.

여기서는 Envoy를 예로 듭니다.

- outlier detection은 연속 5xx뿐 아니라 timeout/TCP reset 같은 local origin failure도 감지해 endpoint를 eject할 수 있다고 Envoy 아키텍처 문서가 설명합니다.[^16]
- outlier detection의 consecutive 5xx 기본값(5), interval(10s), base ejection time(30s) 같은 동작은 Envoy API 문서에 정의돼 있습니다.[^17]
- circuit breaking은 네트워크 레벨에서 기본적으로 켜져 있고, modest default(예: 클러스터당 1024 connections)가 있다고 Envoy 문서가 설명합니다.[^18]

### 구성 목표
- `primary`(가짜 CDN A)와 `secondary`(가짜 CDN B) 두 upstream을 둡니다.
- Envoy는 둘 중 하나가 실패하면 다른 쪽으로 트래픽을 보냅니다.
- 장애 유도는 `primary` 컨테이너를 멈추는 방식으로 합니다.

이 실험은 멀티 CDN의 본질(“한쪽이 도달 불가능해도 다른 쪽으로 전환”)을 최소 구성으로 확인하는 용도입니다.

### 디렉터리 구조
```text
route-leak-lab/
  docker-compose.yml
  envoy.yaml
  primary/
    nginx.conf
    index.html
  secondary/
    nginx.conf
    index.html
```

### docker-compose.yml
```yaml
services:
  envoy:
    image: envoyproxy/envoy:v1.29.10
    ports:
      - "8080:8080"
      - "9901:9901" # admin
    volumes:
      - ./envoy.yaml:/etc/envoy/envoy.yaml:ro
    command: ["envoy", "-c", "/etc/envoy/envoy.yaml", "--log-level", "info"]
    depends_on:
      - primary
      - secondary

  primary:
    image: nginx:1.27-alpine
    volumes:
      - ./primary/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./primary/index.html:/usr/share/nginx/html/index.html:ro

  secondary:
    image: nginx:1.27-alpine
    volumes:
      - ./secondary/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./secondary/index.html:/usr/share/nginx/html/index.html:ro
```

### primary/nginx.conf, secondary/nginx.conf
둘 다 동일하게 두고, index.html만 다르게 둡니다.

```nginx
events {}
http {
  server {
    listen 80;

    location = /health {
      add_header Content-Type text/plain;
      return 200 "ok\n";
    }

    location / {
      root /usr/share/nginx/html;
      index index.html;
      add_header Cache-Control "max-age=60";
    }
  }
}
```

### primary/index.html
```html
primary
```

### secondary/index.html
```html
secondary
```

### envoy.yaml
아래 포인트만 보고 넘어가면 됩니다.

- cluster `cdn_pool`에 `primary:80`, `secondary:80` 두 endpoint를 등록
- active health check `/health`
- outlier_detection로 연속 실패 시 endpoint eject

```yaml
static_resources:
  listeners:
    - name: listener_http
      address:
        socket_address:
          address: 0.0.0.0
          port_value: 8080
      filter_chains:
        - filters:
            - name: envoy.filters.network.http_connection_manager
              typed_config:
                "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
                stat_prefix: ingress_http
                route_config:
                  name: local_route
                  virtual_hosts:
                    - name: vhost
                      domains: ["*"]
                      routes:
                        - match: { prefix: "/" }
                          route:
                            cluster: cdn_pool
                http_filters:
                  - name: envoy.filters.http.router
                    typed_config:
                      "@type": type.googleapis.com/envoy.extensions.filters.http.router.v3.Router

  clusters:
    - name: cdn_pool
      type: STRICT_DNS
      connect_timeout: 0.5s
      lb_policy: ROUND_ROBIN

      load_assignment:
        cluster_name: cdn_pool
        endpoints:
          - lb_endpoints:
              - endpoint:
                  address:
                    socket_address:
                      address: primary
                      port_value: 80
              - endpoint:
                  address:
                    socket_address:
                      address: secondary
                      port_value: 80

      health_checks:
        - timeout: 0.2s
          interval: 1s
          unhealthy_threshold: 2
          healthy_threshold: 1
          http_health_check:
            path: /health

      outlier_detection:
        consecutive_gateway_failure: 2
        interval: 1s
        base_ejection_time: 10s
        max_ejection_percent: 50

admin:
  access_log_path: /tmp/admin_access.log
  address:
    socket_address:
      address: 0.0.0.0
      port_value: 9901
```

`consecutive_gateway_failure`는 502/503/504 및 connection issue를 포함하는 “gateway errors” 계열을 기준으로 endpoint를 eject하는 설정이고, 이런 종류의 실패는 timeout/TCP reset 등 local origin failure를 포함할 수 있다고 Envoy 문서가 설명합니다.[^16]

### 실행
```bash
docker compose up -d

# 정상 상태: primary/secondary가 번갈아 나올 수 있습니다.
for i in $(seq 1 6); do curl -s localhost:8080/; done
```

예상 출력(순서는 달라질 수 있음):
```text
primary
secondary
primary
secondary
...
```

이제 primary를 멈춥니다.
```bash
docker compose stop primary

for i in $(seq 1 6); do curl -s localhost:8080/; done
```

예상 출력(대부분 secondary로 수렴):
```text
secondary
secondary
secondary
...
```

이 실험이 말해주는 건 단순합니다.

- 라우팅 사고는 upstream “불통/극단적 지연”을 만든다
- 애플리케이션은 그 upstream을 계속 두드리면 죽는다
- 그러므로 실패를 감지하고 빨리 버리고 우회하는 계층(L7 proxy, client, SDK)이 필요하다

멀티 CDN을 DNS만으로 풀면 TTL 때문에 이런 “초 단위 전환”은 어렵습니다. 대신 L7에서 한 번 더 안전장치를 두는 게 실전에서 자주 먹힙니다.

## 회의론: 멀티 CDN, 지역별 steering이 항상 정답은 아니다
회의론도 정리해 둬야 합니다. 이유는 간단합니다. 이 작업은 비용이 크고, 성공 기준이 모호해지기 쉽습니다.

- 멀티 CDN은 캐시 purge/invalidation, header 호환성, WAF 룰, bot 관리, 로그 파이프라인까지 “운영 표면적”을 두 배로 늘립니다.
- 오브젝트 스토리지의 멀티 벤더는 consistency/latency/cost의 삼각형을 더 어렵게 만듭니다.
- 지역별 steering은 정책이 늘어날수록 디버깅이 어려워지고, 사고 시에 사람이 이해하지 못하는 시스템이 됩니다.

그래서 내 기준에서 멀티 CDN은 “모든 트래픽”이 아니라, 다음 중 하나를 만족할 때만 들어갑니다.

- 장애 시 매출/신뢰 손실이 복잡도 증가 비용보다 크다
- 단일 벤더 장애가 실제로 여러 번 있었고, 그때마다 회복이 늦었다
- 서비스가 정적/읽기 중심이라 데이터 일관성 문제가 작다

이 조건 없이 멀티 CDN을 하면, 장애를 줄이려다가 장애를 늘립니다.

## 앞으로 지켜볼 것: route leak 대응이 표준으로 내려오는 속도
route leak은 기술적으로는 오래된 문제인데, 인터넷 규모에서 “강제 가능한 표준”으로 내려오는 속도는 느립니다.

- route leak의 정의/분류는 RFC 7908에 정리되어 있고[^2]
- eBGP 이웃 간 역할(provider/customer/peer) 합의를 프로토콜로 싣는 방식의 예방/탐지 접근은 RFC 9234로 표준화되어 있습니다[^19]
- origin validation은 RFC 6811이 정의합니다[^20]

여기에 MANRS 같은 업계 이니셔티브는 RPKI Route Origin Validation 같은 컨트롤을 체크리스트로 만들고 있습니다.[^21]

다만, 이런 표준/이니셔티브가 있다고 해서 내 서비스의 장애가 없어지는 건 아닙니다. 최종 사용자는 여전히 “어딘가의 peer에서 leak이 났다”는 이유로 내 서비스를 못 쓰게 됩니다. 그러므로 SRE 관점에서는 표준의 보급을 기다리기보다는, 표준이 보급되지 않았다는 가정을 시스템 설계에 반영해야 합니다.

## 지금 점검할 것: 라우팅 사고 가정 기반 체크리스트
이번 Cloudflare 사건은 35분짜리였고, South America의 network performance에 영향을 줬으며, R2가 표시됐습니다.[^1] 사건 자체의 디테일은 제한적이지만, 연말 트래픽/변경 창을 감안하면 “재현 비용이 큰 타입”이라는 건 확실합니다.

여기서부터는 팀이 당장 실행 가능한 형태로 정리합니다.

### 1) 외부 라우팅 이상 시나리오를 SLO 문장으로 바꾸기
- “Cloudflare가 죽으면”이 아니라
- “특정 대륙/특정 ASN에서 RTT가 3배, packet loss 2%가 30분 지속” 같은 문장으로 바꿔야 합니다.

그래야 캐시/타임아웃/재시도 정책을 조정할 수 있습니다.

### 2) 의존성별로 ‘우회 가능한가’를 답할 수 있게 만들기
R2를 예로 들면 아래 질문에 답이 나와야 합니다.

- 읽기(read) 트래픽은 stale로 버틸 수 있는가(RFC 5861 수준의 의미)[^13]
- 쓰기(write)는 큐잉/지연 ack/비동기로 버틸 수 있는가
- R2가 느릴 때 API가 타임아웃으로 같이 죽지 않는가(스레드 풀, 커넥션 풀, 백프레셔)

### 3) “전역 헬스”와 “지역 헬스”를 분리한다
Cloudflare Load Balancing 문서가 말하는 regional health의 문제의식은 일반적입니다. 전역 단일 판정은 지역별 도달성 차이를 숨깁니다.[^5]

- 지역별 synthetic probe
- 지역별 에러 버짓
- 지역별 우회 정책

이 3개가 같이 가야 합니다.

### 4) steering 전환의 속도를 숫자로 확인한다
DNS steering을 쓴다면 TTL, resolver 캐시, health check 주기까지 포함해서 “전환이 몇 분 걸리는지”를 실측해야 합니다.

- Google Cloud DNS는 캐시 때문에 steering이 부정확할 수 있음을 경고합니다[^8]
- AWS Route 53은 failover 시 TTL 60초 이하 권장을 명시합니다[^9]

전환이 10분 걸린다면, 35분짜리 route leak은 이미 반쯤 끝난 뒤에야 트래픽이 움직입니다.

### 5) Status API는 “사고 인지”를 빠르게 하지만, “전환 자동화”는 신중해야 한다
Cloudflare Status API는 public이고, scraping 대신 API 사용을 권고합니다.[^12]

- Status open → 관측 강화
- 내 지표로 영향 확인 → 제한적 우회/전환

이 순서를 지키면 오탐 전환을 줄일 수 있습니다.

### 6) 캐시는 가용성 레이어로 취급한다
Cloudflare는 캐시 무효화 문서에서 `stale-while-revalidate`, `stale-if-error` 동작을 상세히 다룹니다.[^22] 캐시 정책을 성능 튜닝으로만 다루면, route leak에서 손쓸 게 없습니다.

- 정적 리소스는 stale로 버티는 시간을 늘린다
- STALE을 관측 지표로 올린다[^15]
- miss 경로를 따로 관측한다

이렇게 해두면, 라우팅 사고가 “즉시 전면 장애”로 번지는 확률이 낮아집니다.

정리하면, route leak은 네트워크 팀의 티켓으로 끝나지 않습니다. Anycast 기반 서비스에서는 라우팅 정책의 작은 이상이 트래픽 수렴을 바꾸고, 그 변화가 곧바로 애플리케이션의 타임아웃/재시도/캐시 miss 비용으로 번져 장애가 됩니다. 이 연결고리를 끊는 설계가 결국 운영 비용을 줄이는 쪽입니다.

## 참고 자료
- [Cloudflare Status: Network Route Leak 사건 페이지](https://www.cloudflarestatus.com/incidents/kxgowb1vekx6)
- [Cloudflare Status: Incident & Issue History](https://www.cloudflarestatus.com/history?page=1)
- [Cloudflare Status API 안내](https://www.cloudflarestatus.com/api)
- [RFC 7908: Problem Definition and Classification of BGP Route Leaks](https://datatracker.ietf.org/doc/html/rfc7908)
- [RFC 9234: Route Leak Prevention and Detection Using Roles in UPDATE and OPEN Messages](https://www.rfc-editor.org/rfc/rfc9234.html)
- [RFC 6811: BGP Prefix Origin Validation](https://datatracker.ietf.org/doc/html/rfc6811)
- [MANRS+ Controls: Routing Security](https://manrs.org/wp-content/uploads/2025/02/MANRS-Controls-20250204.pdf)
- [Cloudflare Fundamentals: Traffic flow through Cloudflare](https://developers.cloudflare.com/fundamentals/concepts/traffic-flow-cloudflare/)
- [Cloudflare R2 문서: How R2 works](https://developers.cloudflare.com/r2/how-r2-works/)
- [Cloudflare Load Balancing 문서: Regional health](https://developers.cloudflare.com/load-balancing/understand-basics/regional-health/)
- [Cloudflare Load Balancing 문서: Pool sets](https://developers.cloudflare.com/load-balancing/understand-basics/traffic-steering/pool-sets/)
- [Cloudflare Cache 문서: Tiered Cache](https://developers.cloudflare.com/cache/how-to/tiered-cache/)
- [RFC 5861: HTTP Cache-Control Extensions for Stale Content](https://datatracker.ietf.org/doc/html/rfc5861)
- [Google Cloud DNS 문서: DNS routing policies and health checks](https://docs.cloud.google.com/dns/docs/routing-policies-overview)
- [Amazon Route 53 FAQ](https://aws.amazon.com/route53/faqs/)
- [Envoy 문서: Outlier detection 아키텍처](https://www.envoyproxy.io/docs/envoy/v1.29.10/intro/arch_overview/upstream/outlier)
- [Envoy API: outlier_detection.proto](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/cluster/v3/outlier_detection.proto)
- [Envoy 문서: Circuit breaking](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/circuit_breaking.html)
- [Cloudflare IAD 성능 이슈가 전 서비스 에러로 번지는 패턴](https://daewooki.github.io/posts/cloudflare-iad-incident-resilience/)
- [Cloudflare R2 503 장애 대응: 객체 스토리지 의존성 분해](https://daewooki.github.io/posts/r2-503-outage-app-resilience-patterns/)

[^1]: <https://www.cloudflarestatus.com/incidents/kxgowb1vekx6>
[^2]: <https://datatracker.ietf.org/doc/html/rfc7908>
[^3]: <https://developers.cloudflare.com/fundamentals/concepts/traffic-flow-cloudflare/>
[^4]: <https://www.cloudflare.com/connect/2026/session/advertising-prefixes-for-fun-and-profit-how-to-anycast/>
[^5]: <https://developers.cloudflare.com/load-balancing/understand-basics/regional-health/>
[^6]: <https://developers.cloudflare.com/r2/how-r2-works/>
[^7]: <https://developers.cloudflare.com/cache/how-to/tiered-cache/>
[^8]: <https://docs.cloud.google.com/dns/docs/routing-policies-overview>
[^9]: <https://aws.amazon.com/route53/faqs//>
[^10]: <https://developers.cloudflare.com/load-balancing/understand-basics/traffic-steering/origin-level-steering/>
[^11]: <https://developers.cloudflare.com/load-balancing/understand-basics/traffic-steering/pool-sets/>
[^12]: <https://www.cloudflarestatus.com/api>
[^13]: <https://datatracker.ietf.org/doc/html/rfc5861>
[^14]: <https://developers.cloudflare.com/cache/concepts/cache-control/>
[^15]: <https://developers.cloudflare.com/workers/cache/debugging/>
[^16]: <https://www.envoyproxy.io/docs/envoy/v1.29.10/intro/arch_overview/upstream/outlier>
[^17]: <https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/cluster/v3/outlier_detection.proto>
[^18]: <https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/circuit_breaking.html?highlight=circuit>
[^19]: <https://www.rfc-editor.org/rfc/rfc9234.html>
[^20]: <https://datatracker.ietf.org/doc/html/rfc6811>
[^21]: <https://manrs.org/wp-content/uploads/2025/02/MANRS-Controls-20250204.pdf#page=1>
[^22]: <https://developers.cloudflare.com/cache/guides/invalidate-cache/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
