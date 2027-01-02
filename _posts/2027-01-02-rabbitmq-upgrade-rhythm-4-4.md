---
title: "RabbitMQ 지원 종료일 중심으로 업그레이드 리듬 설계하기: 4.3에서 4.4로"
description: "RabbitMQ 4.3 커뮤니티 지원 종료(2027-01-31)를 SLO/BCP에 반영하고 4.4로 롤링 업그레이드하는 운영 정책을 정리합니다."
date: 2027-01-02 09:33:27 +0900
categories: ["Infrastructure", "RabbitMQ"]
tags: ["rabbitmq", "upgrade-policy", "rolling-upgrade", "lts", "slo-bcp", "quorum-queues"]
render_with_liquid: false
---

## 지원 종료일이 먼저인 시스템으로 RabbitMQ를 다룬다는 것

RabbitMQ 운영에서 제일 먼저 확정해야 하는 날짜는 장애 대응 당번표가 아니라 지원 종료일입니다. 이유는 단순합니다. 커뮤니티 지원이 끝나는 순간부터는 “모르는 CVE가 터져도, 버그를 밟아도, 고쳐 줄 공식 패치가 커뮤니티 채널로는 안 나온다”가 기본값이 되기 때문입니다. 이 상태는 기술 부채가 아니라 운영 리스크이고, SLO/BCP에 직접 들어가야 합니다.

RabbitMQ 공식 릴리스 정보 테이블 기준으로 4.3.x의 End of Community Support는 **2027-01-31**로 명시되어 있습니다.[^1] 같은 표에서 4.4.x는 End of Community Support가 2027-07-31입니다.[^1] endoflife.date도 같은 날짜를 재확인해 줍니다.[^2]

지금 날짜가 2027-01-02 KST라면, 4.3 커뮤니티 지원 종료(2027-01-31 KST 기준으로 한 달 이내)는 “다음 분기 계획”이 아니라 “이번 달 변경 캘린더”입니다. 게다가 4.4는 2026-10-20에 출시된 시리즈이고(예: 4.4.0)[^1] 2026-12-07에 4.4.2가 나와 있습니다.[^1] 즉, 최신 시리즈로 옮길 재료가 이미 준비된 상태에서, 남은 건 업그레이드 윈도우를 확보하는 일입니다.

여기서 흔히 쓰는 “4.4 LTS” 표현은 RabbitMQ 문서 맥락에서는 조심해서 써야 합니다. RabbitMQ 릴리스 정보 페이지는 “Long term support is available … commercial support license”라고 분명히 적고 있습니다.[^1] 오픈소스만 쓰는 조직이 체감하는 기준선은 LTS가 아니라 End of Community Support입니다. 다만 상업 지원 계약을 가진 조직이라면 같은 표에 있는 End of Commercial Support(4.4는 2028-10-31, 4.3은 2028-04-30)를 운영 목표로 삼을 수 있습니다.[^1]

## 지원 종료일을 SLO/BCP에 넣는 방식: “Lifecycle Compliance”를 SLI로 만들기

지원 종료일이 먼저인 시스템에서 내가 권하는 방식은 단순합니다.

1) 서비스 SLO(가용성/지연시간/처리량)와 별개로 “운영 적합성 SLO”를 둡니다.
2) 그 중 하나가 Lifecycle Compliance입니다.

정의는 어렵지 않습니다.

- SLI: `지원되는(community support 내) 버전으로 운영된 시간 / 전체 운영 시간`
- SLO: 예를 들어 99.5% 이상(한 분기 90일 기준 약 10시간 이하의 out-of-support 허용)처럼 잡습니다.

이걸 왜 굳이 숫자로 만드냐면, “지원 종료일이 지나도 서비스는 살아 있다”라는 착시를 깨야 하기 때문입니다. 서비스가 살아 있어도 다음 상황이 바로 BCP 영역으로 넘어갑니다.

- 취약점이 터졌는데, 커뮤니티 패치가 나오지 않는다.
- 특정 업그레이드 경로가 깨졌는데, 유지 보수 릴리스가 나오지 않는다.
- OS/Erlang/플러그인 조합에서 버그를 밟았는데, 공식 조합이 아니라고 한다.

즉, out-of-support는 장애가 아니라 “장애를 복구할 부품 공급망이 끊긴 상태”입니다. BCP에 넣을 때는 기술적인 대응보다 의사결정 트리(운영 중단/우회/유료 지원 전환/기능 축소)를 먼저 문서화하는 게 효과가 큽니다.

이 관점은 내가 예전에 systemd 안정 릴리스 정책(백포트 vs 자체 업그레이드)을 정리할 때의 결론과도 같은 결입니다. vendor가 정한 지원 정책을 외면하면 결국 업그레이드가 아니라 긴급 이주가 됩니다. [systemd 안정 릴리스와 운영 기준: 백포트 vs 자체 업그레이드](https://daewooki.github.io/posts/systemd-stable-backport-vs-upgrade-policy/)

## 2027-01-31을 기준으로 업그레이드 윈도우를 역산하기

RabbitMQ 4.3 커뮤니티 지원 종료일은 2027-01-31입니다.[^1] 업그레이드 캘린더는 이 날짜를 T로 놓고 역산해야 합니다.

내가 운영 일정으로 자주 쓰는 기본 템플릿은 이렇습니다.

- T-28 ~ T-21: 리허설(테스트/스테이징)에서 “롤링 업그레이드가 끝까지 간다”를 확인
- T-21 ~ T-14: 클라이언트/SDK 호환성 점검, 기능 플래그/정책/플러그인 확인
- T-14 ~ T-7: 프로덕션 canary (가능하면 1개 클러스터/1개 AZ부터)
- T-7 ~ T-0: 프로덕션 전체 롤링
- T+0 이후: feature flag 활성화/리밸런싱/관측 지표 기준선 재학습

지금이 2027-01-02이면 T-29입니다. 즉, 오늘이 “T-28 ~ T-21 구간을 확정해야 하는 날”에 가깝습니다.

여기서 중요한 운영적 결론은 두 가지입니다.

- (1) 변경 관리 프로세스를 통과시킬 시간을 남겨 둬야 합니다. 기술적으로 하루 만에 롤링이 끝나도, 승인/점검/공지/대기 인력이 하루 만에 끝나는 경우는 거의 없습니다.
- (2) 업그레이드 자체보다 “업그레이드가 실패했을 때의 선택지”가 일정의 대부분을 잡아먹습니다.

RabbitMQ는 롤링 업그레이드를 공식 문서로 적극 가이드합니다.[^3] 하지만 “롤백”은 항상 동등하게 쉽지 않습니다. 4.4.0 릴리스 노트에는 classic queue의 shared message store에 v2 on-disk 포맷(`.sqs`)이 도입되며, v2 파일이 생긴 노드는 `4.3.x` 또는 그 이전으로 downgrade할 수 없다고 명시되어 있습니다.[^4] 이 한 줄 때문에, 4.3 → 4.4 업그레이드는 사실상 “커밋형 변경”으로 취급하는 게 안전합니다.

## 어떤 업그레이드 경로가 지원되는지부터 확인하기

업그레이드 정책을 세울 때 제일 먼저 보는 문서는 릴리스 노트보다 업그레이드 경로 표입니다.

RabbitMQ 공식 업그레이드 가이드는 롤링 업그레이드 지원 경로를 명시합니다.

- 4.3.x → 4.4.x 롤링 업그레이드 지원[^5]
- 4.2.x → 4.4.x도 직접 가능[^5]
- 3.13.x, 4.0.x, 4.1.x는 먼저 4.2.x로 올라간 다음 4.3/4.4로 가야 한다는 경고[^5]

운영 정책으로 번역하면 다음과 같습니다.

- “지원되는 업그레이드 경로”는 변경 관리에서의 hard gate입니다.
- 경로가 끊기면 in-place rolling이 아니라 blue-green으로 바뀌고, 필요한 인프라/운영 시간이 갑자기 커집니다.

blue-green이 무엇인지도 RabbitMQ는 별도 문서로 가이드합니다. blue-green은 in-place가 아니고, 신규 환경(green)을 만들어 트래픽을 넘기는 방식이며, 업그레이드 불가능한 버전 조합(예: 3.13 Khepri enabled → 4.x)에서도 사용할 수 있다고 설명합니다.[^6]

## 롤링 업그레이드를 “노드 재시작”이 아니라 “쿼럼 유지 작업”으로 보기

RabbitMQ 4.x에서 운영의 중심은 quorum queue와 stream을 어떻게 안전하게 유지하느냐입니다. 롤링 업그레이드는 노드를 하나씩 내리면서도, Raft 기반 구성요소(쿼럼 큐/스트림/메타데이터 스토어)가 online majority를 잃지 않는지 확인하는 작업입니다.

이 관점에서 업그레이드 절차는 다음 체크리스트로 바뀝니다.

### 1) 업그레이드 전에 해야 하는 것: stable feature flags

RabbitMQ 업그레이드 문서는 “모든 stable feature flags를 enable한 뒤에 롤링 업그레이드를 해야 하며, 그렇지 않으면 업그레이드가 실패할 수 있다”고 못 박습니다.[^5]

운영 정책으로는 이렇게 정의하는 게 좋습니다.

- 업그레이드 시작 조건: `rabbitmqctl list_feature_flags` 결과에서 stable인데 disabled인 항목이 없어야 한다.
- 예외 처리: 플래그를 enable할 수 없는 사유(플러그인 비호환 등)가 있으면 rolling을 포기하고 blue-green으로 전환한다.

### 2) 노드를 내리기 전에 해야 하는 것: quorum critical health check

grow-then-shrink 문서에 “노드를 제거하기 전에, 해당 노드가 quorum critical인지 health check로 확인해야 한다”가 명시되어 있고, 그 명령이 `rabbitmq-diagnostics check_if_node_is_quorum_critical`입니다.[^7]

이 체크는 grow-then-shrink에만 의미가 있는 게 아닙니다. rolling에서도 노드 shutdown 직전에 똑같이 유용합니다. “오늘 내릴 노드가 지금 리더/팔로워 분포에서 빠지면 어떤 큐/스트림이 majority를 잃는가”를 사전에 알려 주기 때문입니다.

### 3) 롤링 중에 서비스가 흔들리는 이유를 SLO 관점으로 번역하기

클러스터 파티션 문서는 Raft 기반 기능에서 리더가 사라졌을 때 몇 초 동안 write가 거부되거나 지연될 수 있고, publisher confirm이 늦거나 `basic.nack`가 날 수 있다고 설명합니다.[^8]

이걸 애플리케이션 SLO로 번역하면 다음과 같습니다.

- 업그레이드 윈도우 동안 producer는 publish retry/backoff가 있어야 한다.
- consumer는 at-least-once를 기본값으로 설계해야 한다(중복 수신 가능).[^8]
- “업그레이드로 인한 몇 초 지연”이 허용되지 않는 워크로드라면, rolling 자체가 SLO 위반을 만들 수 있으므로 blue-green + drain로 바꿔야 한다.

## grow-then-shrink를 함부로 쓰면 안 되는 이유: I/O 스파이크가 업그레이드가 아니라 장애를 만든다

노드를 추가했다가 빼는 grow-then-shrink는 얼핏 안전해 보이지만, RabbitMQ 공식 문서가 위험을 강하게 경고합니다.

- quorum queues와 streams의 데이터셋이 크면 rolling in-place에는 없는 “상당한 network traffic과 disk I/O spikes”가 생긴다.[^7]
- streams는 replica identity change가 잦은 환경을 전제로 설계되지 않았다.[^7]

운영 정책으로 정리하면 다음과 같습니다.

- in-place rolling이 가능한 버전 간격이면 grow-then-shrink는 기본 선택지가 아닙니다.
- grow-then-shrink는 (1) 노드 교체가 강제되고 (2) 메시지 보관량이 작고 (3) 네트워크/스토리지가 넉넉하고 (4) 모니터링 데이터 단절을 감수할 수 있을 때만 제한적으로 씁니다.

## 4.4로 올릴 때 운영자가 알아야 하는 “되돌리기 어려운 변화”

4.4.0 릴리스 노트에서 운영 관점으로 제일 중요한 줄은 classic queue 스토리지 포맷 변경과 downgrade 불가입니다.

- classic queue shared message store에 v2 포맷(`.sqs`)이 도입되며, v2 파일이 있으면 `4.3.x`로 downgrade할 수 없다[^4]

이건 단순히 “classic queue 쓰지 말자” 문제가 아닙니다.

- classic queue를 쓰지 않는다고 생각해도, 내부적으로 classic queue가 남아 있는 환경이 있습니다(예: 특정 플러그인/임시 큐/관리 작업).
- “롤백은 4.3로 다시 내리면 된다”는 계획이 계획이 아니게 됩니다.

따라서 4.3 → 4.4 업그레이드의 BCP는 롤백이 아니라 “전진형 복구”가 기본이 됩니다.

- 재시도: 같은 버전(4.4.x) 내에서 패치 레벨을 올려 해결
- 우회: 문제 기능을 비활성화하거나 설정을 변경
- 전환: 최후의 수단으로 blue-green으로 새 클러스터를 만들고 이주

참고로 4.4.2 릴리스 노트에는 mixed-version cluster에서 quorum queue 관련 버그(리더가 지원하지 않는 Raft machine version으로 새 큐가 시작되는 문제 등)가 언급됩니다.[^9] 롤링 업그레이드는 본질적으로 mixed-version 상태를 잠깐 만들기 때문에, “목표는 4.4.2 같은 최신 패치로 빠르게 통일”이 합리적입니다.

## Erlang/OTP를 함께 업그레이드할지 결정하는 규칙

Erlang은 RabbitMQ 업그레이드에서 가장 흔한 숨은 변수입니다. 내가 선호하는 규칙은 둘 중 하나입니다.

- 컨테이너(공식 이미지) 기반이면 Erlang은 이미지에 포함되므로, RabbitMQ 버전만으로 운영 정책을 단순화한다.
- OS 패키지 기반이면, RabbitMQ 지원 매트릭스에서 “현재/목표 버전에 공통으로 지원되는 Erlang”이 있는지 먼저 본다.

RabbitMQ의 Erlang Version Requirements 문서는 지원 매트릭스를 제공합니다. 예를 들어 4.4.x는 최소 Erlang 27.0, 최대 Erlang 29.x 지원으로 정리되어 있고, 4.4.0/4.3.7부터 Erlang 29 지원이 시작되었다고 밝힙니다.[^10]

또한 같은 문서에는 “Erlang 28은 brand new clusters에는 지원되지만, Erlang 27에서 Erlang 28로 올리는 과정이 mixed-version cluster/rolling upgrades에 영향을 주는 알려진 이슈가 있다”는 경고가 있습니다.[^10]

4.4.0 릴리스 노트는 한 단계 더 나아가 “이 버전은 Erlang 28과 29를 new clusters와 rolling upgrade 시나리오 모두에서 fully supports”라고 적습니다.[^4]

운영 결론은 다음입니다.

- 4.3 → 4.4로 가면서 Erlang까지 동시에 바꾸는 건 리스크를 키웁니다.
- 다만 4.4.0이 Erlang 28/29 rolling을 fully support한다고 명시한 만큼, (1) 컨테이너 기반이거나 (2) 충분히 리허설했다면 “동시 변경”도 선택지에 들어옵니다. 여기서도 결정의 키는 SLO입니다. 업그레이드 윈도우 동안 재시도/복구 시간을 감당할 수 있느냐가 기준입니다.

## 클라이언트 라이브러리 호환성: 서버 업그레이드보다 더 자주 깨지는 곳

메시징은 “서버만 최신이면 된다”가 통하지 않습니다. 실제 운영에서 더 자주 문제를 만드는 건 클라이언트 라이브러리의 수명입니다.

### AMQP 0-9-1 vs AMQP 1.0: 업그레이드 리듬에 미치는 영향

RabbitMQ 문서는 새 애플리케이션에는 AMQP 1.0을 권장하는 방향을 반복해서 드러냅니다(예: .NET 클라이언트 페이지에서 AMQP 1.0을 권장).[^11]

이걸 운영 정책으로 바꾸면 두 갈래입니다.

- 기존 워크로드가 AMQP 0-9-1 중심이면, “서버 업그레이드 리듬”과 “클라이언트 업그레이드 리듬”을 분리해서 가져가야 합니다.
- 신규 개발/대규모 리팩터링이 들어가는 구간에서는 AMQP 1.0로 이동하는 게 장기적으로 운영 비용을 낮출 수 있습니다. (다만 프로토콜 변경은 조직의 기능 변경과 같은 급의 프로젝트가 되기 쉽습니다.)

### Java/.NET 클라이언트 지원 정책을 운영 룰로 내리기

RabbitMQ는 Java 라이브러리 지원 타임라인을 별도 페이지로 제공합니다. AMQP 1.0/Stream/AMQP 0.9.1/JMS 클라이언트들이 “Currently supported”로 관리되고, JDK LTS를 완전 지원한다는 식의 기준도 명시합니다.[^12]

.NET은 더 직관적입니다.

- .NET client release series 표에서 7.x만 supported이고 6.x 이하가 end of life로 정리되어 있습니다.[^11]

운영 정책으로는 이렇게 가져가면 깔끔합니다.

- 서버 업그레이드 변경 요청서에 “클라이언트 최소 지원 버전” 항목을 강제합니다.
- 예: “RabbitMQ 4.4로 올리는 변경의 Definition of Done은, 프로덕션 트래픽의 95% 이상이 .NET client 7.x / Java AMQP 0.9.1 5.x 이상” 같은 식으로요.
- 남는 5%는 예외로 승인하되, 예외는 만료일을 적습니다. 만료일을 적지 않은 예외는 영구 운영 부채가 됩니다.

### mixed-version 구간을 견디는 건 결국 클라이언트의 재연결 능력

RabbitMQ는 rolling upgrade 자체를 “mixed version clusters” 메커니즘으로 설명하며, 이런 상태는 롤링을 위한 것이지 오래 유지하는 게 목적이 아니라는 취지의 설명이 릴리스 노트들에서 반복됩니다(예: mixed-version 관련 이슈 언급).[^9]

운영적으로는 클라이언트가 아래를 제대로 구현하고 있어야 합니다.

- connection retry/backoff
- topology recovery(큐/익스체인지/바인딩 재선언) 여부와 전략
- publisher confirm 기반의 재전송

AMQP 1.0 클라이언트 라이브러리 가이드는 “RabbitMQ 팀이 지원하는 AMQP 1.0 라이브러리”와 사용 방식을 정리하면서, durable entities/persistent messages 같은 안전 기본값을 강조합니다.[^13] 이런 문서가 있다는 것 자체가, 운영 정책에서 “클라이언트 스펙”을 표준화하는 근거가 됩니다.

## 롤링 업그레이드 표준 절차: ‘다운타임 최소화’가 아니라 ‘쿼럼 손실 방지’

RabbitMQ rolling upgrade 문서는 Kubernetes StatefulSet 롤링 업데이트 예시로 노드를 하나씩 내리고 올리는 흐름을 설명합니다. 한 노드가 재시작된 뒤 메타데이터를 동기화하고 quorum queue/stream 멤버를 시작하며 빠르게 따라잡는다는 식의 설명이 있습니다.[^3]

이 문서가 주는 운영적 힌트는 다음입니다.

- 업그레이드 중에는 연결과 큐 리더가 재배치되어 부하가 치우칩니다. 업그레이드 가이드도 “한 노드가 내려간 상태로 워크로드를 감당할 수 있어야 한다”고 말합니다.[^5]
- 업그레이드가 끝나면 feature flag enable, cluster rebalance 같은 후속 작업이 남습니다. 롤링 자체가 끝이 아닙니다.[^3]

내 기준으로 프로덕션 롤링 표준 절차는 이렇게 고정해 둡니다.

1) 업그레이드 대상 버전 확정(가능하면 최신 패치: 4.4.2)[^9]
2) 사전 점검
   - stable feature flags enabled[^5]
   - alarms 없음, replica sync 없음(모니터링 기반)
   - `check_if_node_is_quorum_critical`로 오늘 내릴 노드 검증[^7]
3) 노드 1개씩 drain/재시작/복구 확인
4) mixed-version 상태를 오래 끌지 않기(업그레이드 속도를 늦출수록, 그 구간의 장애 표면적이 커짐)
5) 전체 업그레이드 완료 후에만 새 feature flags 활성화(가능하면 별도 변경으로 분리)

## 실행 가능한 리허설: Docker Compose 3노드 클러스터를 4.3.9에서 4.4.2로 롤링하기

아래 리허설은 “4.3 → 4.4 롤링 업그레이드가 실제로 끝까지 간다”를 확인하는 용도입니다. 운영 환경이 Kubernetes든 VM이든, 검증해야 하는 핵심은 같습니다.

- 노드 하나를 내렸을 때 quorum queue가 계속 동작하는가
- 리더 선출/confirm/ack가 어떻게 흔들리는가
- 업그레이드 후 downgrade가 어려운 변화(스토리지 포맷 등)를 감지했는가

### 사전 준비

- Docker Engine + Docker Compose v2
- 로컬 디스크 여유(볼륨 3개)

RabbitMQ 공식 Docker 이미지 태그는 4.3.9-management, 4.4.2-management가 존재합니다.[^14]

### 1) docker-compose.yml

```yaml
services:
  rmq1:
    image: rabbitmq:4.3.9-management
    hostname: rmq1
    container_name: rmq1
    environment:
      RABBITMQ_ERLANG_COOKIE: supersecretcookie
      RABBITMQ_NODENAME: rabbit@rmq1
    ports:
      - "15671:15672"  # management
      - "5671:5672"    # amqp
    volumes:
      - rmq1-data:/var/lib/rabbitmq
    networks: [rmqnet]

  rmq2:
    image: rabbitmq:4.3.9-management
    hostname: rmq2
    container_name: rmq2
    environment:
      RABBITMQ_ERLANG_COOKIE: supersecretcookie
      RABBITMQ_NODENAME: rabbit@rmq2
    ports:
      - "15672:15672"
      - "5672:5672"
    volumes:
      - rmq2-data:/var/lib/rabbitmq
    networks: [rmqnet]

  rmq3:
    image: rabbitmq:4.3.9-management
    hostname: rmq3
    container_name: rmq3
    environment:
      RABBITMQ_ERLANG_COOKIE: supersecretcookie
      RABBITMQ_NODENAME: rabbit@rmq3
    ports:
      - "15673:15672"
      - "5673:5672"
    volumes:
      - rmq3-data:/var/lib/rabbitmq
    networks: [rmqnet]

networks:
  rmqnet:

volumes:
  rmq1-data:
  rmq2-data:
  rmq3-data:
```

### 2) 클러스터 조인 스크립트(join.sh)

```bash
#!/usr/bin/env bash
set -euo pipefail

# rmq1을 seed로 두고 rmq2/rmq3를 조인
for n in rmq2 rmq3; do
  echo "==> join $n"
  docker exec $n rabbitmqctl stop_app
  docker exec $n rabbitmqctl reset
  docker exec $n rabbitmqctl join_cluster rabbit@rmq1
  docker exec $n rabbitmqctl start_app
  docker exec $n rabbitmqctl cluster_status
done
```

실행:

```bash
docker compose up -d
bash join.sh
```

예상 확인 포인트:

```bash
docker exec rmq1 rabbitmq-diagnostics status | grep -E "RabbitMQ version|Erlang"
```

예상 출력(형식 예시):

```text
RabbitMQ version: 4.3.9
Erlang/OTP: 27.x
```

### 3) quorum queue 생성 및 메시지 적재

management 플러그인 이미지에는 `rabbitmqadmin`이 들어 있습니다.

```bash
# quorum queue 생성
docker exec rmq1 rabbitmqadmin declare queue name=orders durable=true \
  arguments='{"x-queue-type":"quorum"}'

# 메시지 100개 publish
for i in $(seq 1 100); do
  docker exec rmq1 rabbitmqadmin publish exchange=amq.default routing_key=orders payload="order-$i"
done

# 큐 상태 확인
docker exec rmq1 rabbitmqadmin list queues name messages consumers arguments
```

여기서 중요한 건 “messages가 쌓인 상태”를 만들어 두는 겁니다. 롤링 중에 리더가 바뀌면서 publish/consume 지연이 어떻게 튀는지 관측할 수 있습니다.

### 4) 노드별 quorum critical 체크 후 롤링 업그레이드

노드를 내리기 전에 다음을 실행합니다.

```bash
docker exec rmq3 rabbitmq-diagnostics check_if_node_is_quorum_critical
```

이 명령은 quorum/stream/내부 컴포넌트가 다수결을 잃으면 non-zero exit로 실패하도록 설계된 health check로 문서화되어 있습니다.[^7]

이제 rmq3부터 4.4.2로 올립니다.

1) docker-compose.yml에서 rmq3 이미지 태그만 바꿉니다.

```diff
-    image: rabbitmq:4.3.9-management
+    image: rabbitmq:4.4.2-management
```

2) rmq3만 재생성합니다.

```bash
docker compose up -d --no-deps --force-recreate rmq3
```

3) 버전 확인:

```bash
docker exec rmq3 rabbitmq-diagnostics status | grep -E "RabbitMQ version|Erlang"
```

예상 출력(형식 예시):

```text
RabbitMQ version: 4.4.2
```

4) 클러스터 상태와 큐 상태 확인:

```bash
docker exec rmq1 rabbitmqctl cluster_status
docker exec rmq1 rabbitmqadmin list queues name messages
```

같은 방식으로 rmq2, 마지막으로 rmq1을 올립니다.

### 5) 업그레이드 완료 후에만 볼 것: 혼합 버전 구간 최소화와 패치 레벨 통일

4.4.2 릴리스 노트에 mixed-version clusters에서 quorum queue 관련 버그가 언급됩니다.[^9] 이 말은 반대로, mixed-version 구간을 길게 가져가면 그 버그 표면을 밟을 확률이 올라간다는 뜻이기도 합니다.

운영 정책으로는 “N개 노드 중 1개만 업그레이드된 상태로 오래 두지 않는다(예: 30분 이내)” 같은 제한을 두는 편이 낫습니다.

## 업그레이드 리듬 만들기: 릴리스 주기 → 검증 창 → 변경 창 → 운영 표준화

4.3이 2026-04-23 출시, 4.4가 2026-10-20 출시로 표에 정리되어 있습니다.[^1] 대략 반년 단위로 새 시리즈가 나온다는 감각을 갖기 좋습니다.

이걸 조직의 업그레이드 리듬으로 바꾸면, 내가 보통은 아래처럼 고정합니다.

### 1) “시리즈 업그레이드”와 “패치 업그레이드”를 분리

- 패치 업그레이드(4.4.0 → 4.4.2 같은): 매월/격월로 고정 창을 둡니다.
- 시리즈 업그레이드(4.3 → 4.4 같은): 반기 1회(또는 지원 종료일에 맞춰 강제)로 둡니다.

이렇게 나누면 변경 위험이 균질해지고, 메시징 계층이 매번 ‘특별 이벤트’가 되는 걸 막을 수 있습니다. Grafana 패치 업그레이드 검증 자동화 설계를 정리했던 글도 같은 구조를 취합니다. [Grafana 패치 업그레이드 검증 자동화 설계](https://daewooki.github.io/posts/grafana-patch-upgrade-automation/)

### 2) 업그레이드 윈도우를 지원 종료일이 아니라 “지원 종료일의 60~90일 전”에 두기

4.3처럼 community support window가 짧은 경우, 종료일에 맞춰 움직이면 항상 급해집니다. end-of-support는 일정의 끝이 아니라 “지원되는 상태를 보장하기 위한 마지막 데드라인”이 되어야 합니다.

- 목표: End of Community Support 최소 60일 전에는 다음 시리즈로 이동 완료
- 현실: 조직이 느리면 30일 전이라도 강제

이번 케이스는 이미 2027-01-31이 30일 이내라, 60일 룰을 못 지켰다는 뜻입니다. 이건 기술 문제가 아니라 운영 프로세스 문제로 분류해야 합니다. 다음 사이클에서 같은 일이 반복되면, 메시징 계층은 상시 비상 변경 대상이 됩니다.

### 3) 변경의 Definition of Done을 “서버 버전”이 아니라 “운영 표준”으로 정의

4.3 → 4.4 업그레이드가 끝났다는 조건을 다음처럼 잡으면, 다음 업그레이드가 쉬워집니다.

- 클러스터 전체가 동일 패치 레벨(예: 4.4.2)[^9]
- `check_if_node_is_quorum_critical`를 변경 자동화 파이프라인에 포함[^7]
- stable feature flags 정책 준수[^5]
- 클라이언트 최소 버전 표준화(.NET 7.x 등)[^11]
- “downgrade 불가” 항목을 BCP에 반영(4.4 classic queue 포맷)[^4]

이게 쌓이면, RabbitMQ 업그레이드는 기능 프로젝트가 아니라 정기 점검이 됩니다.

## 4.3 커뮤니티 지원 종료를 이번에 넘기면 무엇이 달라지는가

지원 종료일을 넘기는 순간 달라지는 건 RabbitMQ의 기능이 아니라 조직의 대응 방식입니다.

- “취약점/버그가 나오면 그때 가서 올리자”가 더 이상 성립하지 않습니다.
- 업그레이드가 계획 변경이 아니라 장애 대응으로 취급되기 시작합니다.
- BCP는 ‘클러스터 장애’가 아니라 ‘패치 공급망 장애’를 다루게 됩니다.

4.3의 End of Community Support가 2027-01-31로 고정되어 있는 이상[^1], 이 날짜는 회의로 밀어낼 수 있는 종류의 일정이 아닙니다. 4.4로 옮기면 End of Community Support가 2027-07-31로 늘어납니다.[^1] 이 6개월은 기능이 아니라 운영 여유를 사는 것입니다.

## 참고 자료

- [RabbitMQ Release Information](https://www.rabbitmq.com/release-information)
- [RabbitMQ end-of-life dates on endoflife.date](https://endoflife.date/rabbitmq)
- [RabbitMQ Upgrading Guide](https://www.rabbitmq.com/docs/upgrade)
- [RabbitMQ Rolling (in-place) Upgrade](https://www.rabbitmq.com/docs/rolling-upgrade)
- [RabbitMQ Grow-then-Shrink Upgrade](https://www.rabbitmq.com/docs/grow-then-shrink-upgrade)
- [RabbitMQ Blue-Green Upgrade Strategy](https://www.rabbitmq.com/docs/blue-green-upgrade)
- [Erlang Version Requirements for RabbitMQ](https://blog.rabbitmq.com/docs/which-erlang)
- [RabbitMQ 4.4.0 Release Notes](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.4.0)
- [RabbitMQ 4.4.2 Release Notes](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.4.2)
- [RabbitMQ Quorum Queues Documentation](https://www.rabbitmq.com/docs/quorum-queues)
- [Clustering and Network Partitions](https://www.rabbitmq.com/docs/partitions)
- [RabbitMQ Java Libraries Support Timeline](https://www.rabbitmq.com/client-libraries/java-versions)
- [RabbitMQ .NET/C# Client Library](https://www.rabbitmq.com/client-libraries/dotnet)
- [RabbitMQ Docker Official Image tags](https://hub.docker.com/_/rabbitmq/tags?name=management)

[^1]: <https://www.rabbitmq.com/release-information>
[^2]: <https://endoflife.date/rabbitmq>
[^3]: <https://www.rabbitmq.com/docs/rolling-upgrade>
[^4]: <https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.4.0>
[^5]: <https://www.rabbitmq.com/docs/upgrade>
[^6]: <https://www.rabbitmq.com/docs/blue-green-upgrade>
[^7]: <https://www.rabbitmq.com/docs/grow-then-shrink-upgrade>
[^8]: <https://www.rabbitmq.com/docs/partitions>
[^9]: <https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.4.2>
[^10]: <https://blog.rabbitmq.com/docs/which-erlang>
[^11]: <https://www.rabbitmq.com/client-libraries/dotnet>
[^12]: <https://www.rabbitmq.com/client-libraries/java-versions>
[^13]: <https://www.rabbitmq.com/client-libraries/amqp-client-libraries>
[^14]: <https://github.com/docker-library/docs/blob/master/rabbitmq/README.md?plain=1>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
