---
title: "DoorDash 주문 처리 장애: 재시도 폭풍이 코어 DB로 번지는 길"
description: "수요 스파이크가 앱 타임아웃·재시도로 증폭되고 위치 서비스와 코어 DB를 연쇄 과부하로 몰아가는 전염 경로를 SRE 관점에서 재구성합니다."
date: 2026-12-30 09:28:53 +0900
categories: ["News", "Infrastructure"]
tags: ["incident-postmortem", "retry-storm", "circuit-breaker", "bulkhead", "load-shedding", "capacity-planning"]
render_with_liquid: false
---

## 사건 요약과 공개된 사실
DoorDash는 2026년 12월 27일(PT) 12:05 PM부터 12:51 PM까지 약 46분간 신규 주문을 수락하고 이행하는 것이 불가능한 장애를 겪었습니다. DoorDash가 공개한 포스트모템의 핵심 문장은 세 개입니다.

- 수요 스파이크로 인해 특정 시스템에서 준비된 computing capacity가 부족했습니다.
- 앱 요청이 timeout 되었고, 이 요청들이 반복 retry 되면서 location services에 추가 load를 만들었습니다.
- 그 load가 core order flows를 지탱하는 database 중 하나를 압도했고, 국소 장애가 플랫폼 전반 outage로 확산되었습니다.

원문은 DoorDash status page의 incident 항목에 포스트모템 형태로 게시되어 있습니다. [Doordash Order Health Impacted (Incident & Postmortem)](https://www.doordashstatus.com/incidents/34168kw6d70j).[^1]

여기서 중요한 제약도 같이 확인됩니다.

- 어떤 서비스가 capacity readiness가 부족했는지(예: API gateway인지, order orchestration인지, 특정 region인지) 공개되지 않았습니다.
- location services가 어떤 형태로 주문 경로에 끼어드는지(예: ETA 계산, 배달 반경 검증, 주소 정규화/지오코딩, 드라이버 매칭용 거리 계산) 공개되지 않았습니다.
- “one of the databases”가 어떤 DB 엔진/토폴로지인지(예: sharded MySQL, PostgreSQL, DynamoDB, Spanner 유사 계열, cache+DB 조합) 공개되지 않았습니다.

따라서 이 글에서는 DoorDash가 확정적으로 말한 사실(시간, 원인 흐름, 복구 방식)만 고정점으로 두고, 그 사이를 SRE 관점에서 가장 그럴듯한 전염 경로로 재구성합니다. 재구성은 추측이 섞일 수밖에 없으니, 추측은 추측으로 표시하고 설계 체크리스트 쪽은 범용 패턴으로 정리합니다.

## 타임라인: KST로 다시 맞추기
한국에서 운영/대응 관점으로 사건을 이해하려면, status page의 PT/PST 타임스탬프를 KST로 다시 맞춰두는 편이 실용적입니다.

- 장애 시작: 2026-12-27 12:05 PM PT → 2026-12-28 05:05 KST
- 장애 종료: 2026-12-27 12:51 PM PT → 2026-12-28 05:51 KST
- 포스트모템 게시: 2026-12-29 10:45 PST → 2026-12-30 03:45 KST

시간 자체는 status page 포스트모템에 명시되어 있습니다.[^1]

상태 페이지의 incident 업데이트 흐름도 같이 중요합니다.

- 12:32 PST Investigating
- 12:52 PST Identified (fix implement)
- 13:08 PST Monitoring
- 13:19 PST Resolved

복구 자체는 12:51에 끝났다고 포스트모템에 적혀 있으나, 커뮤니케이션/상태 반영은 그 뒤로 수 분~수십 분의 지연이 있습니다. 이건 “복구 완료”의 정의가 단일하지 않기 때문입니다. 주문 플랫폼에서 “복구”는 보통 아래 중 무엇을 만족하느냐로 달라집니다.

- edge에서 주문 생성 API가 2xx를 돌려주기 시작
- 주문 생성은 되지만 fulfillment/assignment가 backlog를 해소할 만큼 따라잡음
- backlog 해소 후 end-to-end 성공률/latency가 정상 구간에 재진입

DoorDash는 “restore service by reducing the load on the affected database”라고만 밝혔기 때문에, 12:51에 의미한 것은 적어도 “신규 주문 수락/이행 불가” 상태는 벗어났다는 뜻으로 읽는 게 안전합니다.[^1]

## 전염 경로 재구성: 수요 스파이크가 retry storm으로 바뀌는 순간
DoorDash 포스트모템의 문장 순서 자체가 전염 경로의 골격입니다. 다만 이걸 실제 서비스 체인으로 내리면 훨씬 구체적인 체크 포인트가 보입니다.

아래는 공개된 사실을 기반으로 한 “가능한 한 단순한” 전염 모델입니다.

1) 수요 스파이크 발생
2) 특정 시스템(혹은 특정 dependency)에서 준비된 capacity가 부족해 latency가 상승
3) edge/app에서 timeout 발생
4) 클라이언트가 retry (동기/비동기, 즉시/백오프 여부는 미공개)
5) retry 트래픽이 location services에 load를 추가
6) location services가 의존하는 핵심 DB(혹은 order platform의 core DB 중 하나)가 병목에 도달
7) 국소 장애가 플랫폼-wide로 확산
8) DB로 유입되는 load를 줄여 복구

DoorDash가 “localized issue → platform-wide outage”라고 표현한 부분이 특히 중요합니다. “처음엔 한 조각이었는데, 보호장치가 없어서 연결된 모든 조각이 같이 넘어졌다”는 신호이기 때문입니다.[^1]

이 전염이 가능한 이유를, SRE가 흔히 보는 세 가지 자원 관점에서 분해해보면 더 명확해집니다.

### CPU/worker 자원: timeout이 늘어날수록 동시성이 자란다
수요 스파이크 자체보다 위험한 것은 “처리 시간이 길어지는 상태에서의 동시 요청 증가”입니다.

- 평소: 요청 1개는 50ms 안에 끝나니 worker가 금방 반환됨
- 이상 상태: 요청 1개가 2s~5s로 늘어나 worker가 오래 점유됨
- 그 사이 신규 요청이 계속 들어오면 in-flight가 누적되고, 큐가 길어지며 tail latency가 더 증가

이때 timeout이 걸리면, 시스템은 일을 끝내기도 전에 “실패로 간주”됩니다. 실패로 간주된 요청이 retry로 되돌아오면, 아직 끝나지 않은 원래 요청 + retry 요청이 동시에 존재하게 됩니다.

Google SRE Book도 retry가 낮은 오류율을 트래픽 증폭으로 바꿔 cascading failure로 이어질 수 있음을 반복해서 경고합니다. [Service Best Practices](https://sre.google/sre-book/service-best-practices/)와 [Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)는 “retries can amplify”와 함께 구체적인 곱셈 폭발(예: 여러 레이어에서 3번씩 retry하면 4^3=64 시도)을 예로 듭니다.[^2]

### connection pool/DB 커넥션: retry는 짧은 시간에 커넥션을 쏟아붓는다
DB 병목을 만들기 쉬운 패턴은 대체로 두 가지입니다.

- 요청당 쿼리 수가 증가(예: 위치 계산/검증 로직이 예외 경로로 빠지며 추가 조회)
- 쿼리 수는 그대로인데, 동시에 실행되는 쿼리 수가 증가(= 커넥션 풀 잠식)

retry storm은 보통 두 번째를 바로 터뜨립니다. 앱에서 timeout이 나면, 대부분의 클라이언트는 “다시 보내면 되지”를 선택합니다. 그 순간 DB는 동일 트랜잭션 의미를 가진 요청을 중복 처리하거나, 최소한 “처리 시도”를 중복으로 받습니다.

또 하나의 함정은, upstream이 이미 timeout으로 포기했더라도 downstream(DB)은 계속 일하고 있을 수 있다는 점입니다. 그 위에 retry가 덮이면 DB는 “취소되지 않는 일”을 계속 쌓습니다. AWS 쪽 문서도 전체 deadline과 내부 retry가 충돌하면, 이미 caller는 떠났는데 downstream은 quota와 자원을 retry에 써버리는 문제가 생긴다고 강조합니다. [Exponential Backoff and Jitter: Timeouts and Retries on AWS](https://builder.aws.com/content/3NBjkneiEt3JRTVmJ6k9pgeotJa/exponential-backoff-and-jitter-timeouts-and-retries-on-aws).[^3]

### 의존성 그래프: location service는 “증폭기”가 되기 쉽다
DoorDash가 location services를 중간 단계로 명시한 건, location이 주문 생성/이행의 critical path에 걸려 있다는 뜻입니다.[^1]

여기서 흔한 구조는 아래 중 하나입니다(추측이지만 업계에서 반복되는 형태입니다).

- Order API → Address normalization/geocoding → delivery eligibility(배달 가능 여부) → pricing/fee → dispatch/assignment
- Order API → ETA 계산 → fee/price 조정 → checkout confirm

location 계열은 다음 특징 때문에 retry storm의 증폭기가 됩니다.

1) 호출 빈도가 높습니다. 주문 생성뿐 아니라 cart, store browsing, delivery fee preview, ETA preview 등에서 불립니다.
2) 계산보다 “조회+캐시+DB” 조합이 많습니다. 지오코딩/그리드 인덱스/상점 폴리곤/배달권역 같은 데이터는 읽기 경로라도 DB 접근이 섞이기 쉽습니다.
3) 결과가 다른 downstream을 부릅니다. location이 늦어지면 order 전체가 늦어지고, order가 늦어지면 더 많은 retry가 들어옵니다.

DoorDash가 “location services에 load가 추가되었고, 그게 core order flows를 지원하는 DB를 overwhelmed”라고 말한 흐름은, location이 단순히 느려진 정도가 아니라 DB를 같이 끌고 넘어졌다는 의미로 읽힙니다.[^1]

## 왜 재시도는 정상 트래픽보다 위험한가
재시도는 신뢰성의 도구이면서 동시에, overload 상황에서는 공격 트래픽과 비슷한 형태로 변합니다. 이걸 제대로 다루려면 “재시도는 착한 기능”이라는 전제를 버리고, 자원 모델로 다시 봐야 합니다.

### 1) retry는 대개 동기적이고, 동기적이면 동시성을 늘린다
사용자가 앱에서 주문 버튼을 눌렀는데 화면이 멈추면, 앱은 즉시 재시도하거나 사용자가 다시 누릅니다. 자동 retry가 아니라 사람 retry도 본질적으로 같은 문제를 만듭니다.

- timeout이 3초
- retry를 2번
- 사용자도 1번 더 탭

이면, 동일한 intent가 최대 1(원시도)+2(자동)+1(수동)=4번의 시도가 됩니다. 이게 수 만 명 단위로 동시에 발생하면, retry는 “트래픽 증폭기”로 동작합니다.

Google SRE Book의 cascading failures 장이 말하는 요지는 단순합니다. 여러 레이어에서 retry가 겹치면 곱셈 폭발이 나고, DB 같은 공유 자원은 그걸 버티지 못합니다. [Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/).[^4]

### 2) retry는 실패율이 낮을수록 더 교묘하다
실패율이 1%일 때는 retry가 “숨겨진 트래픽”이 됩니다.

- 1% 실패를 1회 retry로 만회하면 성공률은 올라가 보입니다.
- 하지만 전체 트래픽은 1%만큼 증가합니다.
- 장애가 시작되어 실패율이 10%가 되면, 트래픽은 10%가 아니라 그 이상으로 튑니다(동시 timeout, 동시 retry, 백오프 없는 retry 등).

그리고 장애가 진짜 무서운 구간은 “실패율이 0%→1%→3%로 오르는 초반”입니다. 이때 retry는 사용자 체감 문제를 잠깐 가려주면서, dependency에 도착하는 트래픽을 서서히 늘립니다. 증상이 늦게 보이니 대응도 늦습니다.

### 3) backoff가 있어도, 동시 장애에서는 jitter 없이는 동기화된다
exponential backoff를 적용해도, 모두가 같은 시각에 실패하면 retry 타이밍이 모입니다. jitter가 필요한 이유가 여기입니다.

AWS는 오래전부터 “exponential backoff + jitter를 기본으로 봐야 한다”고 말해왔고, 2023년 업데이트에서도 그 입장을 재확인했습니다. [Exponential Backoff and Jitter (AWS Architecture Blog)](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/).[^5]

## **retry budget**: 다시 해보기를 예산으로 바꾸는 방법
retry를 완전히 금지할 수는 없습니다. 네트워크는 흔들리고, 모바일은 더 흔들립니다. 대신 “허용 가능한 retry 총량”을 명시적으로 제한해야 합니다.

Google SRE Book은 cascading failures 문맥에서 per-process retry budget의 예를 아주 직접적으로 듭니다(예: 분당 60회 retry만 허용하고 그 이상이면 retry하지 말고 실패를 반환). [Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/).[^4]

현장에서 이걸 설계할 때는 두 개의 축으로 나누는 편이 안전합니다.

### (A) per-request budget: 한 요청은 몇 번까지 시도할 수 있나
가장 흔한 실수는 “service 간 호출은 3회 retry” 같은 조직 표준을 정해놓고, 전체 호출 체인의 레이어 수를 고려하지 않는 것입니다.

- 앱 → edge → Order API → Location → DB

이 체인에서 앱도 retry하고 edge도 retry하고 Order API도 retry하면, 실패 시도 수는 기하급수로 늘어납니다.

정리하면 다음 규칙이 실용적입니다.

- retry는 한 레이어에서만 합니다(나머지는 fast-fail로 에러를 올립니다).
- per-request max attempts(원시도 포함)를 2~3으로 고정하고, 특정 status code/exception에만 허용합니다.
- deadline을 넘겼다면 retry하지 않습니다. 이건 기술적으로는 “남은 시간 예산” 계산 문제입니다.

AWS Builder Center 문서가 말하는 “explicit timeout on every remote call”과 “retry only transient errors at a single layer of your stack”은 결국 같은 방향입니다. [Exponential Backoff and Jitter: Timeouts and Retries on AWS](https://builder.aws.com/content/3NBjkneiEt3JRTVmJ6k9pgeotJa/exponential-backoff-and-jitter-timeouts-and-retries-on-aws).[^3]

### (B) per-client(또는 per-process) budget: 한 프로세스가 retry에 쓸 수 있는 총량은 얼마인가
per-request를 2~3으로 잡아도, 수요 스파이크에서는 retry가 동시에 발생합니다. 그래서 “프로세스 전체 retry 비율”을 제한해야 합니다.

Google의 overload handling 문서에는 per-request budget과 per-client budget을 같이 다루는 힌트가 나옵니다. 클라이언트가 최근 요청에서 quota 초과가 많아지면 self-regulation을 걸고 outgoing traffic을 cap하는 방식입니다. [Handling Overload](https://sre.google/sre-book/handling-overload/).[^6]

내가 현장에서 자주 쓰는 형태는 아래 중 하나입니다.

- 토큰 버킷: retry는 토큰을 소모, 성공/시간 경과로 토큰 회복
- 비율 제한: 최근 1분 동안 전체 요청 중 retry 비율이 X%를 넘으면 retry 중단

gRPC 쪽은 retry throttling policy를 표준 문서로 제공하고, 토큰 카운트 기반으로 실패 시 토큰을 깎는 형태를 설명합니다. [Request Hedging (gRPC)](https://grpc.io/docs/guides/request-hedging/).[^7]

### retry budget 체크리스트
- retry를 “성공률 향상 기능”이 아니라 “추가 부하를 발생시키는 비용”으로 회계 처리합니다.
- max attempts를 전사 표준으로 고정하기 전에, 호출 체인의 레이어 수를 먼저 셉니다.
- retry 허용 조건을 명확히 합니다(예: connect timeout, 503, 429, 특정 gRPC status).
- idempotency가 불분명하면 retry를 금지하거나, idempotency key를 강제합니다.
- retry는 딱 한 레이어에서만 수행하고, 나머지는 overload를 올려보내는 역할만 합니다.

## **circuit breaker**와 overload signaling: 느린 실패를 빠른 실패로 바꾸기
DoorDash 사건의 문맥에서 circuit breaker는 목적이 분명합니다.

- location service가 느려졌을 때
- order path가 timeout으로 실패하고
- 앱이 retry를 시작하기 전에
- 서버 쪽에서 더 이상 일을 받지 않도록 “빨리 실패”시키는 장치

### circuit breaker가 막는 것은 “실패”가 아니라 “자원 고갈”이다
Martin Fowler가 정리한 Circuit Breaker 패턴의 문제 정의는 간단합니다. 원격 호출은 실패하거나 hang될 수 있고, 많은 caller가 unresponsive supplier를 계속 두드리면 critical resource가 고갈되어 cascading failure로 이어집니다. [Circuit Breaker (Martin Fowler)](https://martinfowler.com/bliki/CircuitBreaker.html).[^8]

여기서 핵심은 “타임아웃은 이미 너무 늦은 실패”라는 점입니다.

- 타임아웃이 3초면, 그 3초 동안 thread/connection은 이미 소비되었습니다.
- breaker는 그 소비를 시작하지 않도록 막아야 합니다.

### overload 에러는 애매하면 안 된다: retry할지 말지를 결정해야 한다
SRE 관점에서 에러 코드는 단순한 실패 표시가 아니라 “다음 행동 지시”입니다.

- retry해도 되는 transient 실패
- retry하면 안 되는 overload

Google의 overload handling 문서에는 backend가 “overloaded; don’t retry” 응답을 돌려주어 retry를 멈추게 하는 아이디어가 등장합니다. [Handling Overload](https://sre.google/sre-book/handling-overload/).[^6]

gRPC는 server pushback(재시도 지시/금지)을 metadata로 내려보내는 메커니즘을 설명합니다. [Request Hedging (gRPC)](https://grpc.io/docs/guides/request-hedging/).[^7]

HTTP 환경에서도 같은 철학으로 설계할 수 있습니다.

- 429 + Retry-After: 지금은 받지 않겠으니 나중에
- 503 + 특정 헤더(조직 표준): overload이니 retry 금지
- 5xx를 뭉뚱그려 주지 말고, retryable/non-retryable을 분리

### 프록시/메시에 breaker를 두면, 앱 코드의 편차를 줄인다
Envoy는 upstream circuit breaking을 네트워크 레벨에서 강제할 수 있고, 문서에서 “일반적으로 retry budget을 권장하지만, 정적 circuit breaking을 쓰려면 retries를 공격적으로 차단해야 한다”는 취지의 설명이 나옵니다. [Circuit breaking (Envoy docs)](https://www.envoyproxy.io/docs/envoy/v1.30.6/intro/arch_overview/upstream/circuit_breaking).[^9]

이게 의미 있는 이유는 하나입니다. 장애 때 가장 믿기 어려운 것이 “모든 클라이언트가 올바르게 retry를 구현했다”는 가정이기 때문입니다. 모바일 앱은 배포/업데이트가 늦고, 조직 내 서비스는 언어도 프레임워크도 제각각입니다. SRE Book도 mobile clients의 retry가 특히 troublesome하다고 직접 언급합니다. [Service Best Practices](https://sre.google/sre-book/service-best-practices/).[^2]

## **격리** 설계: location과 코어 DB를 같이 죽지 않게 만드는 방법
DoorDash 사건에서 가장 교훈적인 부분은 “location services에 추가 load가 갔다”가 아니라 “그 load가 core order DB까지 넘어갔다”입니다. 즉, 격리선이 얇았거나, 격리선이 있어도 우회로가 있었거나, 격리선이 capacity보다 늦게 발동했다는 뜻입니다.[^1]

격리를 설계할 때는 보통 세 축을 같이 봅니다.

### 1) Bulkhead: thread pool/connection pool을 서비스별로 나눈다
Microsoft의 Bulkhead 패턴은 장애가 한 부분에서 다른 부분으로 전파되지 않게 pool을 분리하는 것을 핵심으로 설명합니다. ship bulkhead 비유 그대로입니다. [Bulkhead pattern (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead).[^10]

DoorDash의 문맥으로 번역하면 이런 형태입니다.

- Order API의 worker를 주문 처리/정산/조회로 무차별 공유하지 말고, 주문 생성 critical path에 전용 worker/pool을 둔다.
- location 호출용 connection pool을 별도로 두어, location이 느려져도 다른 dependency 호출이 같이 굶지 않게 한다.
- DB 커넥션 풀도 “모든 쿼리를 한 풀”로 쓰지 말고, 핵심 write path와 부가 조회를 분리한다.

이걸 안 하면 장애 때 흔히 보이는 현상이 나옵니다.

- location이 느려짐
- location 호출이 thread를 오래 잡음
- thread가 부족해져서 DB write도 못 들어감
- 결과적으로 주문 생성 자체가 막힘

### 2) Quota: location을 쓰는 트래픽을 클래스별로 나눈다
DoorDash 같은 서비스는 “주문 생성”만 있는 게 아닙니다.

- 홈 화면/리스트/가게 탐색
- cart에서 fee/ETA 미리보기
- 주문 생성

이들 모두가 location을 부를 수 있는데, 장애 시엔 반드시 우선순위를 갈라야 합니다. 이 우선순위를 코드로 강제하는 방식이 quota입니다.

- 주문 생성/결제 확정: high priority quota
- 미리보기/탐색: low priority quota

quota의 본질은 공정성이 아니라 생존성입니다. 장애 시에도 핵심 경로가 남도록 만드는 게 목적입니다.

### 3) Queue-based load leveling: burst를 흡수하고 처리율을 고정한다
동기 체인에서 가장 취약한 부분이 “순간 burst”입니다. burst를 흡수하려면 큐가 필요합니다.

Microsoft는 Queue-Based Load Leveling 패턴을 “버퍼를 만들어 간헐적 heavy load가 서비스 실패/timeout으로 이어지지 않게 한다”고 설명합니다. [Queue-Based Load Leveling pattern (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling).[^11]

여기서 자주 놓치는 트레이드오프도 문서에 같이 언급됩니다.

- 큐로 평탄화해도, 결국 downstream이 공유 자원을 같이 쓰면 contention이 늘어 큐의 효과가 떨어질 수 있습니다.

즉, 큐는 격리의 만능키가 아니고, bulkhead/connection 격리와 같이 설계되어야 합니다.[^11]

DoorDash의 incident 문맥으로는, location 계산/조회 중 일부를 async화할 수 있는지(예: 주문 생성에 반드시 필요한 것과 나중에 보정 가능한 것을 분리)도 격리 수단이 됩니다. 다만 DoorDash가 어떤 연산을 location에 얹고 있는지 공개하지 않았기 때문에, 여기서는 “분리 가능성이 있다” 수준에서만 적어둡니다.

## 재시도 폭풍을 실제로 재현해보면 보이는 것들
상용 시스템에서 관측되는 retry storm은 대체로 아래 다섯 가지 신호로 나타납니다.

1) RPS가 늘었는데, 유입(ingress)이 아니라 내부(service-to-service) 트래픽이 더 가파르게 증가
2) latency가 늘면서 timeout이 늘고, timeout이 늘면서 retry가 늘어나는 양의 피드백
3) downstream의 5xx보다 upstream의 timeout 비율이 먼저 튀는 경우(느려짐 → 포기)
4) DB는 CPU보다 connection/lock/queue 쪽이 먼저 터지는 경우가 많음
5) 부분 장애가 “가장 바쁜 경로”가 아니라 “가장 많이 공유되는 자원”을 따라 전파

이 패턴은 Google SRE의 cascading failures 설명과 AWS의 timeout/retry 설명을 같이 놓고 보면 일관됩니다. 특히 “여러 레이어에서 retry하지 말라”는 경고는 경험적으로도 가장 값이 큽니다. [Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/), [Exponential Backoff and Jitter (AWS Architecture Blog)](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/).[^4]

아래는 로컬에서 DoorDash가 묘사한 경로(수요 스파이크 → timeout/retry → location → DB)를 축소 재현하는 미니 랩입니다. 실제 서비스와 같을 수는 없지만, “어떤 설계가 어떤 형태의 전염을 막는가”를 눈으로 확인할 정도는 됩니다.

### 구성
- order-service: 주문 생성 API. location-service를 호출한 뒤 Postgres에 write.
- location-service: 평상시엔 빠르지만, 토글로 delay를 걸 수 있음.
- Postgres: core DB 역할.
- k6: 짧은 시간에 트래픽을 밀어 넣는 부하 도구.

### 실행 파일
#### 1) docker-compose.yml
```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_USER: postgres
      POSTGRES_DB: orders
    ports:
      - "5432:5432"

  location:
    build: ./location
    environment:
      - DELAY_MS=0
    ports:
      - "8001:8000"

  order:
    build: ./order
    environment:
      - DATABASE_URL=postgresql://postgres:postgres@postgres:5432/orders
      - LOCATION_URL=http://location:8000
      # off: 무제한 retry에 가까운 동작(고의로 위험)
      # on: retry budget + jitter + bulkhead + fast-fail
      - PROTECTION=on
    depends_on:
      - postgres
      - location
    ports:
      - "8000:8000"
```

#### 2) 공통 Dockerfile (order/Dockerfile, location/Dockerfile)
```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

COPY . ./

CMD ["python", "-m", "uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

#### 3) requirements.txt (order/requirements.txt, location/requirements.txt)
```txt
fastapi==0.115.6
uvicorn==0.32.1
httpx==0.28.1
asyncpg==0.30.0
```

#### 4) location/app.py
```python
import os
import asyncio
from fastapi import FastAPI

app = FastAPI()

DELAY_MS = int(os.getenv("DELAY_MS", "0"))

@app.get("/resolve")
async def resolve(addr: str):
    # addr 정규화/지오코딩이 실제론 훨씬 복잡하지만,
    # 여기서는 delay로 tail latency를 흉내냅니다.
    if DELAY_MS > 0:
        await asyncio.sleep(DELAY_MS / 1000.0)
    return {"addr": addr, "lat": 37.5, "lng": 127.0}
```

#### 5) order/app.py
```python
import os
import time
import random
import asyncio
import asyncpg
import httpx
from fastapi import FastAPI, HTTPException

app = FastAPI()

DATABASE_URL = os.environ["DATABASE_URL"]
LOCATION_URL = os.environ["LOCATION_URL"]
PROTECTION = os.getenv("PROTECTION", "on")

# --- protection knobs ---
# bulkhead: 동시에 location을 때릴 수 있는 수를 제한
LOCATION_CONCURRENCY = 50
location_sem = asyncio.Semaphore(LOCATION_CONCURRENCY)

# retry budget: 1초 윈도우에서 retry에 쓸 수 있는 토큰
# (여기서는 간단히 구현하지만, 실제는 sliding window/EMA가 더 낫습니다.)
RETRY_TOKENS_PER_SEC = 200
retry_tokens = RETRY_TOKENS_PER_SEC
last_refill = time.monotonic()
retry_lock = asyncio.Lock()

async def refill_tokens():
    global retry_tokens, last_refill
    now = time.monotonic()
    elapsed = now - last_refill
    if elapsed >= 1.0:
        retry_tokens = RETRY_TOKENS_PER_SEC
        last_refill = now

async def take_token() -> bool:
    global retry_tokens
    async with retry_lock:
        await refill_tokens()
        if retry_tokens <= 0:
            return False
        retry_tokens -= 1
        return True

async def call_location(client: httpx.AsyncClient, addr: str):
    # 모든 원격 호출에 timeout을 둡니다.
    timeout = httpx.Timeout(connect=0.3, read=0.8, write=0.3, pool=0.3)

    # 위험한 모드: 짧은 timeout + 즉시 retry(동기화 폭발 유도)
    if PROTECTION == "off":
        for attempt in range(5):
            try:
                r = await client.get(f"{LOCATION_URL}/resolve", params={"addr": addr}, timeout=timeout)
                r.raise_for_status()
                return r.json()
            except Exception:
                # backoff/jitter 없이 즉시 재시도
                continue
        raise RuntimeError("location failed")

    # 보호 모드: 제한된 attempts + retry budget + jitter backoff
    max_attempts = 2  # 1 retry만 허용
    base_backoff = 0.05

    for attempt in range(max_attempts):
        try:
            async with location_sem:
                r = await client.get(f"{LOCATION_URL}/resolve", params={"addr": addr}, timeout=timeout)
                r.raise_for_status()
                return r.json()
        except Exception as e:
            if attempt == max_attempts - 1:
                raise

            # retry budget 초과면 바로 실패(업스트림이 빨리 포기하게)
            ok = await take_token()
            if not ok:
                raise RuntimeError("retry budget exceeded") from e

            # jittered exponential-ish backoff
            sleep = base_backoff * (2 ** attempt)
            sleep = random.random() * sleep
            await asyncio.sleep(sleep)

@app.on_event("startup")
async def startup():
    app.state.pool = await asyncpg.create_pool(DATABASE_URL, min_size=5, max_size=30)
    async with app.state.pool.acquire() as conn:
        await conn.execute("""
          CREATE TABLE IF NOT EXISTS orders (
            id bigserial PRIMARY KEY,
            addr text NOT NULL,
            created_at timestamptz NOT NULL DEFAULT now()
          );
        """)

@app.post("/orders")
async def create_order(addr: str):
    async with httpx.AsyncClient() as client:
        try:
            loc = await call_location(client, addr)
        except Exception as e:
            # overload를 모르는 클라이언트가 retry하기 쉬운 500을 피하고 싶지만,
            # 여기서는 단순화합니다.
            raise HTTPException(status_code=503, detail=f"location unavailable: {type(e).__name__}")

    # core DB write (주문 생성의 본질)
    try:
        async with app.state.pool.acquire() as conn:
            await conn.execute("INSERT INTO orders(addr) VALUES($1)", loc["addr"])
    except Exception as e:
        raise HTTPException(status_code=503, detail=f"db unavailable: {type(e).__name__}")

    return {"ok": True}
```

#### 6) k6 스크립트 (load.js)
```javascript
import http from 'k6/http';
import { sleep } from 'k6';

export const options = {
  scenarios: {
    spike: {
      executor: 'ramping-arrival-rate',
      startRate: 50,
      timeUnit: '1s',
      preAllocatedVUs: 200,
      maxVUs: 500,
      stages: [
        { target: 300, duration: '30s' },
        { target: 300, duration: '30s' },
        { target: 50, duration: '10s' },
      ],
    },
  },
};

export default function () {
  const url = 'http://localhost:8000/orders?addr=somewhere';
  http.post(url, null);
  sleep(0.05);
}
```

### 실행 방법
```bash
docker compose up --build

# 다른 터미널에서 location을 느리게 만들기(예: 700ms)
# docker compose exec location sh -lc 'export DELAY_MS=700'
# 이 예제는 env를 재주입하기 쉽지 않으니, 실제로는 compose 재시작이 깔끔합니다.

# load
k6 run load.js
```

### 기대 관찰 포인트
- PROTECTION=off에서 location delay를 걸면, order-service가 빠르게 503을 내기보다 thread/connection을 잡고 버티다가 더 크게 무너지는 쪽으로 진행됩니다.
- PROTECTION=on에서는 성공률이 떨어질 수는 있지만, DB가 완전히 잠기는 형태(플랫폼-wide로 번지는 형태)를 피하는 쪽으로 진행됩니다. retry를 제한하고 bulkhead로 동시성을 상한선에 묶기 때문입니다.

여기서 중요한 결론은 하나입니다. 장애에서 “성공률을 최대화”하는 전략과 “시스템을 살리는” 전략은 다를 수 있고, DoorDash 포스트모템이 말하는 ‘localized → platform-wide’ 확산은 대개 성공률 최적화(공격적 retry)가 생존성 최적화를 이긴 결과로 나타납니다.

## 반론과 회의론: 결국 capacity만 늘리면 되는 문제인가
DoorDash 포스트모템의 첫 문장은 capacity readiness 부족입니다. 이 문장을 곧이곧대로 읽으면 “capacity만 더 준비했으면 됐다”가 됩니다.[^1]

하지만 이 결론에는 두 가지 반론이 붙습니다.

### 1) capacity는 무한히 준비할 수 없고, 준비의 대상도 항상 바뀐다
연말 트래픽은 예측 가능해 보이지만, 실제로는 프로모션/날씨/경쟁사 이슈/결제 이슈 같은 외생 변수로 급격히 튑니다. 그리고 DoorDash처럼 multi-service로 쪼개진 시스템에서 bottleneck은 매번 다른 지점에서 터집니다.

Google SRE Book이 “3개월 전에 X대면 Y QPS 처리했는데, 지금도 그런가”를 load testing으로 확인하라고 강조하는 이유가 여기에 있습니다. [Service Best Practices](https://sre.google/sre-book/service-best-practices/).[^2]

### 2) capacity가 부족해도 전파를 막는 설계라면, 플랫폼-wide outage로 확산되진 않는다
DoorDash 사건의 핵심은 수요 스파이크가 아니라 전염 경로입니다.

- timeout
- retry
- shared dependency
- core DB

이 경로는 “용량이 작아서 생긴 문제”라기보다 “용량이 작아지는 순간의 동작이 공격적으로 설계된 문제”로 보는 편이 실전에서 재발 방지에 더 유리합니다.

즉, capacity readiness는 필요조건이고, retry/격리/overload signaling은 충분조건에 가깝습니다.

## 앞으로 지켜볼 것: DoorDash가 말한 ‘changes’의 해석 범위
DoorDash는 “재발 방지를 위한 변경을 했다”고만 밝혔고 구체 항목은 공개하지 않았습니다.[^1]

이런 경우 외부에서 확인 가능한 것은 보통 두 가지입니다.

1) 같은 형태의 incident가 반복되는지(특히 피크 시즌)
2) status page에서 “원인 서술의 어휘”가 달라지는지(예: overload/timeout/retry 언급의 반복 여부)

다만 더 중요한 것은 내부적으로 어떤 변경이었는지의 성격입니다. 내가 SRE 관점에서 “효과가 크다”고 보는 변경은 대체로 아래 네 부류입니다.

- 모바일/edge의 retry 정책 변경(백오프+jitter+상한, 또는 retry 금지)
- 서버의 overload signaling 강화(“don’t retry”를 명확히)
- location과 core DB 사이의 격리선 추가(bulkhead/쿼터/캐시/별도 저장소)
- core DB 보호(큐/쓰기 경로 제한/우선순위)

반대로 “효과가 제한적”인 변경은 이런 쪽입니다.

- 단순 autoscaling 상향(다음 피크에서 다른 지점이 터질 확률이 높음)
- timeout만 늘리기(사용자 체감이 나빠지고, 자원 점유 시간이 길어져 더 큰 장애로 이어질 수 있음)

이 사건이 연말 트래픽 대비 관점에서 의미 있는 이유는, 첫 번째 그룹이 얼마나 실행됐느냐에 따라 내년 피크에서도 같은 패턴이 재현될 수 있기 때문입니다.

## 재시도 예산·서킷브레이커·격리 설계 체크리스트
아래 체크리스트는 DoorDash 사건을 특정하지 않아도, “수요 스파이크 → timeout/retry → 연관 서비스 → core DB” 패턴 전반에 그대로 적용됩니다.

### 1) retry budget
- retry는 한 레이어에서만 수행합니다(앱/edge/백엔드 중 1곳).
- max attempts는 원시도 포함 2~3을 넘기지 않습니다.
- retry budget을 per-request와 per-process로 분리합니다.
- jitter 없는 backoff는 동시 장애에서 동기화되므로, jitter를 기본값으로 둡니다. [Exponential Backoff and Jitter (AWS Architecture Blog)](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/).[^5]
- retry할 수 있는 error와 retry하면 안 되는 error를 분리합니다(특히 overload).

### 2) circuit breaker / fast-fail
- timeout을 기다리지 말고, dependency 상태가 나쁘면 즉시 실패합니다. [Circuit Breaker (Martin Fowler)](https://martinfowler.com/bliki/CircuitBreaker.html).[^8]
- breaker는 애플리케이션 레벨과 네트워크 레벨(Envoy 등) 중 최소 한 곳에는 반드시 둡니다. [Circuit breaking (Envoy docs)](https://www.envoyproxy.io/docs/envoy/v1.30.6/intro/arch_overview/upstream/circuit_breaking).[^9]
- overload signaling을 구체화합니다(HTTP 429/503 + Retry-After/커스텀 헤더, gRPC pushback 등). [Handling Overload](https://sre.google/sre-book/handling-overload/), [Request Hedging (gRPC)](https://grpc.io/docs/guides/request-hedging/).[^6]

### 3) 격리(bulkhead/quota/queue)
- thread pool과 connection pool을 dependency별로 분리합니다. [Bulkhead pattern (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead).[^10]
- 동일한 dependency를 호출하더라도 트래픽 클래스를 나눕니다(주문 생성 vs 탐색/미리보기).
- burst를 흡수해야 하는 경로에는 큐를 두고 처리율을 고정합니다. [Queue-Based Load Leveling pattern (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling).[^11]

### 4) 관측과 런북
- retry rate(요청당 attempt 수 분포)를 SLI로 수집합니다. Google SRE 문서가 retries가 cascading failure로 이어질 수 있음을 반복해 언급하는 이유가 여기에 있습니다. [Service Best Practices](https://sre.google/sre-book/service-best-practices/).[^2]
- location 같은 “중간 증폭기” 서비스에 대해, upstream별(앱/웹/내부 서비스) QPS/latency/error를 분해해서 봅니다.
- core DB는 CPU보다 먼저 터질 수 있는 지표(connection pool wait, lock wait, queue depth)를 우선순위로 올립니다.

이 체크리스트는 내가 예전에 정리한 장애 글 두 편과도 연결됩니다. 하나는 SLO 관점에서 “짧은 시간의 오류율 상승이 어떻게 예산을 태우는지”를 다룬 글이고[^12], 다른 하나는 “게이트웨이 SPOF” 관점에서 전파를 보는 글입니다[^13]. DoorDash 건은 SLO/게이트웨이보다 한 단계 아래, retry와 shared dependency가 전염을 만든 전형적인 케이스로 읽힙니다.

## 정리
DoorDash가 공개한 문장만 놓고 보면 이번 장애는 흔한 형태의 연쇄 전염입니다. 수요 스파이크가 capacity readiness를 넘어서는 순간 latency가 오르고, timeout이 늘면서 retry가 폭발하고, 그 retry가 중간 서비스(location)를 증폭기로 만들어 core DB를 압도하면서 플랫폼-wide로 번집니다. DoorDash는 DB로 유입되는 load를 줄여 복구했습니다.[^1]

이 패턴은 새롭지 않지만, 피크 트래픽이 몰리는 시기에는 같은 구조가 매우 쉽게 재현됩니다. 재발 방지의 중심은 “더 큰 서버”가 아니라 retry를 예산화하고, overload를 빠르고 명확하게 신호로 만들며, location 같은 공유 서비스를 bulkhead/quota/queue로 격리하는 쪽에 있어야 합니다.

## 참고 자료
- [Doordash Order Health Impacted (Incident & Postmortem)](https://www.doordashstatus.com/incidents/34168kw6d70j)
- [Google SRE Book: Service Best Practices](https://sre.google/sre-book/service-best-practices/)
- [Google SRE Book: Handling Overload](https://sre.google/sre-book/handling-overload/)
- [Google SRE Book: Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
- [AWS Architecture Blog: Exponential Backoff and Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- [AWS Builder Center: Exponential Backoff and Jitter: Timeouts and Retries on AWS](https://builder.aws.com/content/3NBjkneiEt3JRTVmJ6k9pgeotJa/exponential-backoff-and-jitter-timeouts-and-retries-on-aws)
- [Martin Fowler: Circuit Breaker](https://martinfowler.com/bliki/CircuitBreaker.html)
- [Microsoft Learn: Bulkhead pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead)
- [Microsoft Learn: Queue-Based Load Leveling pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling)
- [Envoy docs: Circuit breaking](https://www.envoyproxy.io/docs/envoy/v1.30.6/intro/arch_overview/upstream/circuit_breaking)
- [gRPC: Request Hedging (Retry throttling & pushback)](https://grpc.io/docs/guides/request-hedging/)
- [39분 ChatGPT 오류율 상승이 SLO를 태우는 방식](https://daewooki.github.io/posts/chatgpt-plus-pro-incident-slo/)
- [Microsoft 365 장애가 드러낸 네트워킹 게이트웨이 SPOF](https://daewooki.github.io/posts/m365-gateway-outage-bcp-checklist/)

[^1]: <https://www.doordashstatus.com/incidents/34168kw6d70j>
[^2]: <https://sre.google/sre-book/service-best-practices/>
[^3]: <https://builder.aws.com/content/3NBjkneiEt3JRTVmJ6k9pgeotJa/exponential-backoff-and-jitter-timeouts-and-retries-on-aws>
[^4]: <https://sre.google/sre-book/addressing-cascading-failures/>
[^5]: <https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/?trk=article-ssr-frontend-pulse_little-text-block>
[^6]: <https://sre.google/sre-book/handling-overload/>
[^7]: <https://grpc.io/docs/guides/request-hedging/>
[^8]: <https://martinfowler.com/bliki/CircuitBreaker.html?trk=public_post_comment-text>
[^9]: <https://www.envoyproxy.io/docs/envoy/v1.30.6/intro/arch_overview/upstream/circuit_breaking>
[^10]: <https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead>
[^11]: <https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling>
[^12]: <https://daewooki.github.io/posts/chatgpt-plus-pro-incident-slo/>
[^13]: <https://daewooki.github.io/posts/m365-gateway-outage-bcp-checklist/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
