---
title: "RFC 10085 FlowSpec redirect-to-IP: VRF 없이 DDoS 우회 라우팅을 설계하는 법"
description: "FlowSpec을 필터링에서 PBR로 확장할 때 redirect-to-IP가 주는 단순화와, 오남용·관측·롤백 관점의 새 가드레일을 정리합니다."
date: 2026-12-21 08:24:43 +0900
categories: ["Networking", "BGP FlowSpec"]
tags: ["bgp", "flowspec", "redirect-to-ip", "ddos-mitigation", "pbr", "rfc10085"]
render_with_liquid: false
---

## FlowSpec을 필터링에서 PBR로 쓰기 시작하면 생기는 공백

FlowSpec을 처음 도입할 때 대부분은 discard(=traffic-rate 0)나 rate-limit 같은 필터링 액션으로 시작합니다. DDoS 런북도 흔히 “대상 prefix에 대한 UDP/ICMP를 드롭” 같은 형태로 굳습니다.

그 다음 단계가 “드롭 대신 우회/수거”입니다. 공격 트래픽을 스크러빙 장비로 보내거나(redirect), 정상 트래픽은 유지한 채로 **복제(copy)** 해서 관측 파이프라인에 태우고 싶어집니다. 이 순간 FlowSpec은 단순 필터링이 아니라 정책 기반 포워딩(PBR) 제어면으로 변합니다.

문제는 기존 표준에서 이 PBR을 정석으로 하려면 redirect-to-VRF(FlowSpec의 rt-redirect)가 사실상 전제 조건처럼 따라붙었다는 점입니다. 이 경로는 MPLS L3VPN(또는 그에 준하는 VRF 설계/운영)이 없으면 구현이 번거롭고, 특히 “평소엔 VRF를 안 쓰는 네트워크”에서 런북에 넣기 어렵습니다. RFC 10085가 노린 빈자리가 여기입니다.[^1]

## RFC 10085 발행 시점과 ‘표준화’가 의미하는 것

RFC 10085는 2026년 12월 Standards Track(Proposed Standard)로 발행되었습니다. RFC Editor 라이브러리 공개를 알리는 IETF announce 메일은 2026-12-16 17:35 UTC(= 2026-12-17 02:35 KST)에 올라와 있고, 작성 시점(2026-12-21 KST) 기준으로 딱 “런북 업데이트를 정당화하기 좋은” 타이밍입니다.[^2]

표준화의 실질적 의미는 두 가지입니다.

1) 조직 내 가드레일을 만들 때 “벤더 독자 기능”이 아니라 “합의된 프로토콜 행위”를 근거로 삼을 수 있습니다.

2) 상호운용성 질문(예: 컨트롤러는 ExaBGP/GoBGP, 수신기는 상용 라우터/FRR 혼합)에서 ‘정의된 wire format’과 ‘수신기 동작’을 문서로 맞춰볼 수 있습니다.

RFC 10085는 RFC 8955(FlowSpec v2)가 이미 정의해 둔 redirect-to-VRF가 VRF 인프라 없는 환경에서 부담이 크다는 점을 명시하고, 더 단순한 redirect-to-IP 액션을 표준으로 추가합니다.[^1]

## redirect-to-IP의 핵심 동작: “target IP를 LPM으로 resolve해서 그 결과로 포워딩”

RFC 10085의 redirect-to-IP는 FlowSpec NLRI(매치 조건) + Extended Community(액션) 조합이라는 큰 틀은 그대로 유지합니다. 달라지는 건 액션이 “VRF 선택”이 아니라 “IP 주소(타깃 주소) 선택”이라는 점입니다.

수신기의 기대 동작은 다음 문장으로 요약됩니다.

- FlowSpec 경로가 best path로 선택되면, 매치되는 패킷을 타깃 주소로 redirect(C=0) 또는 copy(C=1) 합니다.
- 타깃 주소는 수신기가 next-hop resolve에 쓰는 데이터베이스(대개 RIB/FIB)에서 longest-prefix-match로 lookup해서, 그 lookup 결과(타깃 라우트)로 포워딩합니다.
- 타깃 주소가 invalid 또는 unreachable이면 해당 Extended Community는 무시되어야 합니다.

이 동작은 운영 관점에서 중요한 함의를 갖습니다.

- “스크러빙 장비로 보내는 방법”이 터널/VRF 같은 별도 구조물이 아니라, 결국 라우터가 평소 하던 IP 포워딩(또는 그에 준하는 터널 캡슐화 결과)로 귀결됩니다.
- 스크러빙 센터를 하나의 anycast(또는 ECMP 가능한 주소 집합)로 만들고, 라우팅으로만 도달성을 관리할 수 있습니다.

RFC 본문에 이 행위가 명시되어 있습니다.[^3]

## 와이어 포맷: IPv4는 Type 0x01 + Sub-Type 0x0c, IPv6는 Type 0x000c

RFC 10085는 redirect-to-IP를 위해 새로운 Extended Community 코드를 할당합니다.

- IPv4: “Transitive IPv4-Address-Specific Extended Community” Type(첫 옥텟) 0x01, Sub-Type 0x0c가 redirect-to-IPv4로 등록됩니다. IANA 레지스트리에도 0x0c가 “Flow Specification Redirect-to-IPv4”로 올라가 있습니다.[^1]
- IPv6: “Transitive IPv6-Address-Specific Extended Community Types”에서 Type 0x000c가 redirect-to-IPv6로 등록됩니다.[^1]

또 하나 중요한 비트가 C(copy) 비트입니다. Local Administrator의 LSB(마지막 1비트)가 C이며, C=1이면 원래 트래픽을 바꾸지 않고 “복제본”만 타깃으로 보냅니다.[^4]

이 C 비트는 운영·보안 양쪽에서 양날입니다.

- 운영: 장애를 내지 않고 가시성을 확보(관측/샘플링)할 수 있습니다.
- 보안: 정상 포워딩은 유지되기 때문에, 공격자가 C=1을 악용하면 트래픽 가로채기(특히 내부 트래픽 복제)가 더 은밀해질 수 있습니다.

RFC 10085는 이 위협을 Security Considerations에서 직접 언급합니다.[^1]

## redirect-to-VRF(rt-redirect)와의 차이: “VRF 선택” vs “IP 선택”

RFC 8955의 redirect-to-VRF(rt-redirect)는 Route Target을 실어 보내고, 수신기는 그 RT를 import하는 VRF 인스턴스를 찾아 거기로 트래픽을 보냅니다. RFC 8955 섹션 7.4에서 이 동작과 인코딩(0x8008/0x8108/0x8208 계열)이 정의되어 있습니다.[^5]

반면 redirect-to-IP는:

- VRF를 “선택”하지 않습니다.
- 특정 IP 주소(타깃)를 “resolve”합니다.
- resolve 결과가 ECMP이면 그 ECMP로 로드쉐어 하도록 권고합니다.

그리고 RFC 10085는 redirect-to-VRF와 redirect-to-IP가 동시에 붙은 경우의 상호작용도 규정합니다.

- redirect-to-IP는 redirect-to-VRF로 선택된 target VRF의 FIB 컨텍스트에서 수행되어야 합니다.
- 구현이 “redirect-to-VRF 후 redirect-to-IP”를 지원하지 못하면 redirect-to-VRF를 우선하고, target VRF에서 일반 LPM만 하도록 해야 합니다.

즉, redirect-to-IP는 VRF를 대체하는 액션이 아니라, “VRF가 있으면 그 안에서”, “없으면 기본 VRF에서” IP 기반 steering을 가능하게 하는 액션입니다.[^1]

여기서 실전 포인트가 하나 나옵니다.

- VRF가 없는 환경에서 redirect-to-IP는 도입 장벽을 크게 낮춥니다.
- VRF가 있는 환경에서도 redirect-to-IP는 “VRF 안에서의 next-hop 선택”을 더 표현력 있게 만들 수 있습니다(단, 벤더 구현이 이 규정을 얼마나 따르는지는 별도 검증이 필요합니다).

## 설계 포인트 1: target address를 ‘장비 IP’로 둘지, ‘서비스 IP’로 둘지

redirect-to-IP의 가장 중요한 설계는 “타깃 주소가 무엇을 대표하느냐”입니다. 선택지는 크게 두 가지입니다.

### 1) 타깃 주소 = 스크러빙 장비의 단일 IP

가장 직관적입니다. 라우터가 그 IP로 포워딩하면 됩니다.

- 장점: 단순하고 디버깅이 쉽습니다.
- 단점: RFC가 경고하듯, 많은 수신기들이 한 next hop으로 몰리면 그 장비를 과부하로 터뜨리는 DoS 트리거가 됩니다.[^1]

이 단점은 “의도한 동작”이기도 합니다(스크러빙으로 몰아넣는 것). 문제는 실수/오남용/권한 남용 시의 폭발 반경이 커진다는 점입니다.

### 2) 타깃 주소 = anycast/ECMP 가능한 서비스 IP

타깃 주소를 “스크러빙 서비스 VIP”로 두고, 라우팅으로 여러 스크러버로 분산되게 하는 방식입니다.

RFC 10085는 타깃 라우트가 ECMP이면 수신기가 ECMP 구성에 따라 로드쉐어 할 것을 권고합니다.[^3]

- 장점: 스케일과 장애 내성이 좋아집니다.
- 단점: 관측이 어려워집니다. 어느 FlowSpec rule이 어느 스크러버로 분산되는지, 장비별 해시 편차는 어떤지, 트래픽이 한쪽으로 쏠릴 때 원인이 FlowSpec인지 IGP/BGP인지 추적이 까다로워집니다.

내 경우라면 DDoS 런북의 1차 목표가 “즉시 차단/즉시 우회”라서, 초기 도입은 단일 IP로 시작하고(운영과 디버깅 우선), 그 다음 단계에서 anycast/VIP로 가는 식이 현실적이었습니다.

## 설계 포인트 2: Validation이 설계의 중심이 됩니다(특히 cross-AS)

redirect-to-IP가 운영을 단순화하는 대신, 보안 경계는 오히려 더 중요해집니다. 이유는 단순합니다.

- redirect-to-VRF는 “내가 만든 VRF(내가 import하는 RT)”라는 로컬 제약이 있습니다.
- redirect-to-IP는 “라우팅으로 도달 가능한 IP”면 타깃이 됩니다.

RFC 10085는 이 위험을 줄이기 위해, redirect-to-IP Extended Community에 대해 추가 validation 규칙을 기본으로 적용해야 한다고 요구합니다. 핵심 규칙은 다음입니다.

- 타깃 주소를 resolve하는 best-match unicast route가 BGP route일 경우, FlowSpec route의 origin AS와 타깃 주소 route의 origin AS가 일치하지 않으면 invalid로 보고 Extended Community를 무시해야 합니다.
- FlowSpec의 AS_PATH가 AS_SET/AS_CONFED_SET을 포함하면 invalid로 봅니다.

이 validation 절은 운영 가드레일로 그대로 옮겨야 합니다.[^1]

여기서 런북/정책으로 결정할 지점이 생깁니다.

### (A) redirect-to-IP를 iBGP 내부(단일 AS)로만 제한

가장 강한 가드레일입니다.

- DDoS 컨트롤러가 FlowSpec을 iBGP로만 뿌립니다.
- eBGP로 넘어가지 않게 합니다.
- Route leak/정책 실수로 인터넷에 퍼질 가능성을 원천적으로 줄입니다.

RFC 10085는 redirect-to-IP가 AS 경계를 넘을 때의 DoS 위험을 직접 언급합니다.[^1]

### (B) 타깃 주소는 “non-BGP route로 resolve되는 대역”으로만 사용

예를 들어,

- 스크러빙 장비는 라우터와 직접 연결된 링크넷에 둡니다(connected route).
- 또는 정적으로만 설치되는 인프라 prefix에 둡니다.

이러면 “타깃 라우트가 BGP로 들어오는 상황” 자체를 줄일 수 있고, validation/디버깅도 단순해집니다.

### (C) 중앙 컨트롤러 모델을 쓴다면 RFC 9117까지 같이 본다

FlowSpec은 원래 “데이터 패스 상에 있는 장비만 FlowSpec을 originate해야 한다”는 validation 철학이 있었습니다. 하지만 현실은 중앙 컨트롤러에서 originate하고 싶습니다. RFC 9117은 이 중앙 컨트롤러 시나리오를 위해 RFC 8955의 validation 절차를 완화하는 방향을 정의합니다.[^6]

DDoS 런북이 “탐지(보안팀) → 광고(컨트롤러) → 설치(엣지 라우터)” 형태라면, redirect-to-IP 도입은 RFC 10085만이 아니라 RFC 9117 기반의 조직 정책(누가 originate 권한을 갖는가)과 붙습니다.

## 설계 포인트 3: 관측 가능성(visibility)을 ‘기능’이 아니라 ‘요구사항’으로 둔다

redirect-to-IP는 라우팅/resolve 상태에 따라 동적으로 행동이 바뀔 수 있습니다. RFC 10085의 Operational Considerations는 이 점을 강조합니다.

- 라우팅 변화로 validation 상태가 바뀔 수 있으니, 왜 validate/invalid인지 진단 가능해야 합니다.
- 타깃 주소 resolve 성공/실패와 그 포워딩 결과가 운영 시스템에 보이도록 해야 합니다.
- logging은 churn이 많을 수 있으니 rate-limit 준비가 필요합니다.

이 문단은 그대로 “운영 요구사항”이 됩니다.[^1]

실전에서는 다음 질문에 대답할 수 있어야 합니다.

- 이 FlowSpec rule이 지금 redirect되고 있나, 아니면 타깃 unreachable이라서 무시되고 있나?
- redirect되고 있다면 어느 next hop(ECMP 중 어느 쪽)으로 얼마나 가고 있나?
- C=1(copy)을 켰나? 켰다면 복제본이 어디로 가고 있나?

상용 장비는 대개 show/debug/telemetry로 풀겠지만, 최소한 “규정된 진단 포인트”는 런북에 명시해야 합니다.

## 설계 포인트 4: copy(C=1)는 관측의 도구이면서, 유출의 도구입니다

C=1의 운영적 가치는 큽니다.

- 서비스에 영향 없이 공격 패턴을 수집할 수 있습니다.
- 스크러버/IDS/패킷 캡처 장비로 미러링해서 signature를 만들 수 있습니다.

하지만 RFC 10085가 말하듯, C=1은 정상 포워딩을 깨지 않기 때문에 탐지하기 더 어려운 interception 벡터가 됩니다.[^1]

따라서 copy를 런북에 넣을 때는 기술 설계보다 권한 설계가 먼저입니다.

- copy 목적지(타깃 주소)는 내부 통제 하의 수집 엔드포인트로 한정합니다.
- FlowSpec originate 권한을 세분화합니다(redirect와 copy를 같은 권한으로 두지 않는 편이 안전합니다).
- change log와 승인 체계를 남깁니다.

벤더 구현 차이도 있습니다. 예를 들어 어떤 구현은 redirect/copy 동시 로드쉐어를 못 하면 C=0을 무시하고 copy를 우선하도록 권고합니다(운영 가시성 우선). 이런 규정은 “왜 redirect가 안 되지?” 같은 혼란을 만들 수 있어, 사전에 동작을 확인해야 합니다.[^3]

## 설계 포인트 5: “VRF 없이 단순해진 것”과 “단순해져서 새로 생긴 위험”을 같이 적는다

redirect-to-IP가 VRF 없는 환경에서 단순해지는 지점은 명확합니다.

- MPLS L3VPN/VRF import 정책/RT 설계가 없어도 됩니다.
- 스크러빙으로 보내는 경로를 “그냥 라우팅”으로 만들 수 있습니다.

반면 새로 커지는 위험도 같이 적어야 합니다.

- 타깃 주소가 일반 라우팅으로 resolve되기 때문에, 라우팅 실수/누출이 곧 DDoS 런북 실패로 이어집니다.
- 어떤 FlowSpec rule이든 “대량 트래픽을 특정 next hop으로 몰아넣는 트리거”가 될 수 있습니다. RFC 10085는 이 위험을 Security Considerations에서 직접 경고합니다.[^1]
- copy(C=1)는 트래픽 유출 경로가 될 수 있습니다.

결론적으로 redirect-to-IP는 “네트워크 설계를 단순화”하는 대신 “라우팅과 권한의 중요도”를 올립니다.

## 설계 포인트 6: 롤백 모델을 FlowSpec 자체에 내장하지 말고, 런북으로 고정한다

FlowSpec은 본질적으로 분산 컨트롤 플레인입니다. 룰의 설치/삭제/갱신이 순간적으로 불일치할 수 있습니다. redirect-to-IP는 여기에 라우팅 의존성이 추가됩니다.

따라서 롤백은 다음처럼 “두 단계”로 설계하는 편이 안전합니다.

1) FlowSpec rule withdraw(또는 더 높은 우선순위 룰로 덮기)
2) 타깃 주소 라우팅(도달성) 확인 및 필요 시 타깃 라우트 자체를 차단/격리

Operational Considerations가 말하는 “resolve 성공/실패를 가시화”하는 요구는, 롤백에도 그대로 적용됩니다. 롤백 중에는 특히 로그 폭주가 생길 수 있으니 rate-limit까지 포함해야 합니다.[^1]

## 구현 참고: 벤더 문서에서 보이는 동작 차이(표준과 다를 수 있는 지점)

표준은 표준이고, 실전은 구현입니다. 런북에는 “우리는 어떤 장비/OS 조합에서 어떤 동작을 확인했는가”가 남아야 합니다.

- Nokia SR OS는 FlowSpec redirect-to-IPv4에 대한 validation 옵션(validate-redirect-ip)을 CLI로 노출합니다. “FlowSpec route의 origin AS”와 “타깃 IPv4를 resolve하는 IP route의 origin AS”가 다르면 invalid로 보고 설치하지 않는다는 설명이 문서에 있습니다.[^7]
- Junos 문서에는 redirect-to-IP 기능이 DDoS 완화에 유용하다는 설명과 함께, 구현/모드에 따라 IPv6 지원이 제약될 수 있다는 언급이 보입니다(문서 기준). 이 부분은 장비 릴리스에 따라 바뀔 수 있어, 런북에는 “우리 버전에서 검증한 사실”만 남기는 게 맞습니다.[^8]
- Cisco 쪽 FlowSpec 문서에는 redirect-to-IP/next-hop 관련 구현 설명이 등장합니다(제품/버전에 따라 인코딩/동작 차이가 있을 수 있습니다).[^9]

redirect-to-IP는 기존에도 드래프트 기반으로 구현이 퍼져 있었고, RFC 10085는 그걸 “표준화된 액션”으로 정리한 성격이 강합니다. 이 말은, 이미 구현이 있는 장비라도 “RFC 10085의 세부 규칙(특히 상호작용/validation/관측 요구)을 다 지키는가”는 별개라는 뜻입니다.

## SR Policy 같은 상위 기능의 ‘기본 블록’이 된다는 점

재미있는 포인트는 redirect-to-IP가 단지 DDoS 우회만이 아니라, 더 일반적인 traffic steering의 부품으로 쓰이기 시작했다는 점입니다.

예를 들어 IETF 드래프트 중 “FlowSpec과 SR Policy를 결합한 traffic steering” 문서는 FlowSpec route가 Redirect-to-IP Extended Community를 들고 있는 경우를 스코프에 포함시킵니다. 즉, redirect-to-IP가 “서비스 체이닝/스티어링”의 기본 동작으로 채택되는 흐름이 보입니다.[^10]

이 흐름을 따라가면 조직 내에서도 같은 질문이 다시 나옵니다.

- DDoS 대응에서 쓸 것인가?
- 트래픽 엔지니어링(특정 앱 플로우를 특정 보안 서비스로 체이닝)에도 확장할 것인가?

범위가 넓어질수록 권한·감사·관측의 요구가 강해집니다. DDoS 런북에 넣는 지금이 가드레일을 같이 박아 넣기 좋은 시점입니다.

## 재현 가능한 Lab: FRR(수신) + ExaBGP(컨트롤러)로 redirect-to-IP/copy 테스트

아래는 “VRF 없이 redirect-to-IP로 우회”를 로컬에서 재현하는 최소 구성입니다. FRR은 FlowSpec rule을 수신해 Linux Netfilter/ip rule로 PBR을 설치하는 모델을 사용합니다. FRR FlowSpec 문서가 이 구조(ipset/iptables/ip rule)와 local-install(특정 인터페이스에만 적용) 같은 운영 포인트를 설명합니다.[^11]

### 토폴로지

- attacker: UDP 트래픽 생성
- router: FRR + ip_forward, FlowSpec 수신 및 PBR 설치
- victim: 공격 대상(서버)
- scrubber: 우회 대상(패킷을 받아서 tcpdump로 확인)
- controller: ExaBGP, FlowSpec route originate

네트워크는 3개로 쪼갭니다.

- net-in: attacker ↔ router
- net-out: router ↔ victim
- net-mgmt: router ↔ controller ↔ scrubber

이렇게 하면 “타깃 주소(스크러버 IP)가 connected route로 resolve”되도록 만들 수 있고, RFC 10085 validation 관점에서도 단순합니다.[^1]

### 1) docker-compose.yml

```yaml
services:
  router:
    image: frrouting/frr:9.1.0
    privileged: true
    sysctls:
      - net.ipv4.ip_forward=1
    networks:
      net_in:
        ipv4_address: 10.10.0.1
      net_out:
        ipv4_address: 10.20.0.1
      net_mgmt:
        ipv4_address: 10.30.0.1
    volumes:
      - ./frr/daemons:/etc/frr/daemons
      - ./frr/frr.conf:/etc/frr/frr.conf

  controller:
    image: exabgp/exabgp:6.0.0
    networks:
      net_mgmt:
        ipv4_address: 10.30.0.100
    volumes:
      - ./exabgp/exabgp.conf:/etc/exabgp/exabgp.conf
    command: ["exabgp", "/etc/exabgp/exabgp.conf"]

  attacker:
    image: alpine:3.20
    networks:
      net_in:
        ipv4_address: 10.10.0.10
    command: ["sh", "-c", "apk add --no-cache iperf3 && sleep infinity"]

  victim:
    image: alpine:3.20
    networks:
      net_out:
        ipv4_address: 10.20.0.20
    command: ["sh", "-c", "apk add --no-cache iperf3 tcpdump && iperf3 -s -p 5201"]

  scrubber:
    image: alpine:3.20
    networks:
      net_mgmt:
        ipv4_address: 10.30.0.30
    command: ["sh", "-c", "apk add --no-cache tcpdump && tcpdump -ni eth0 udp port 5201"]

networks:
  net_in:
    ipam:
      config:
        - subnet: 10.10.0.0/24
  net_out:
    ipam:
      config:
        - subnet: 10.20.0.0/24
  net_mgmt:
    ipam:
      config:
        - subnet: 10.30.0.0/24
```

### 2) FRR 설정

FRR FlowSpec은 기본 VRF에서만 설정 가능하다고 문서에 적혀 있고, local-install로 특정 인터페이스에만 적용하는 게 운영상 중요하다고 강조합니다.[^11]

`./frr/daemons` 예시:

```text
bgpd=yes
zebra=yes
staticd=yes
```

`./frr/frr.conf` 예시:

```text
frr version 9.1
frr defaults traditional
hostname router
service integrated-vtysh-config
!
interface eth0
 ip address 10.10.0.1/24
!
interface eth1
 ip address 10.20.0.1/24
!
interface eth2
 ip address 10.30.0.1/24
!
router bgp 65001
 bgp router-id 10.30.0.1
 neighbor 10.30.0.100 remote-as 65001
 neighbor 10.30.0.100 description flowspec-controller
 !
 address-family ipv4 unicast
  neighbor 10.30.0.100 activate
 exit-address-family
 !
 address-family ipv4 flowspec
  neighbor 10.30.0.100 activate
  local-install eth0
 exit-address-family
!
line vty
```

포인트는 세 가지입니다.

- flowspec 세션은 같은 BGP 세션에서 AFI/SAFI만 활성화합니다.
- local-install을 eth0(=ingress)로 제한합니다. 멀티 인터페이스 라우터에서 전역 적용은 트래픽을 두 번 잡거나 성능을 깎을 수 있다는 경고가 FRR 문서에 있습니다.[^11]
- target address(스크러버 10.30.0.30)는 router의 eth2에 붙은 connected network이므로 resolve가 단순합니다.

### 3) ExaBGP 설정(FlowSpec originate)

ExaBGP 6.x는 redirect-to-IP를 IETF redirect-to-IP Extended Community(IPv4는 0x010c)로 실어 보낸다고 문서에 명시되어 있습니다.[^12]

`./exabgp/exabgp.conf`:

```text
neighbor 10.30.0.1 {
  router-id 10.30.0.100;
  local-address 10.30.0.100;
  local-as 65001;
  peer-as 65001;

  family {
    ipv4 unicast;
    ipv4 flow;
  }

  flow {
    route ddos-udp-redirect {
      match {
        destination 10.20.0.20/32;
        protocol udp;
        destination-port =5201;
      }
      then {
        redirect 10.30.0.30;
      }
    }

    route ddos-udp-copy {
      match {
        destination 10.20.0.20/32;
        protocol udp;
        destination-port =5201;
      }
      then {
        copy 10.30.0.30;
      }
    }
  }
}
```

- `redirect <ip>`는 divert(C=0)
- `copy <ip>`는 mirror(C=1)

ExaBGP의 FlowSpec 커맨드 레퍼런스에도 `redirect <ip>` 액션이 정의되어 있습니다.[^13]

### 4) 실행

```bash
docker compose up -d
```

세션 확인(컨트롤러):

```bash
docker logs -f controller
```

세션 확인(라우터):

```bash
docker exec -it router vtysh -c 'show bgp summary'
docker exec -it router vtysh -c 'show bgp ipv4 flowspec'
```

예상 출력 예시(라우터):

```text
router# show bgp ipv4 flowspec detail
BGP flowspec entry: (flags 0x418)
  Destination Address 10.20.0.20/32
  IP Protocol = 17
  Destination Port = 5201
  FS:redirect IP 10.30.0.30
  received for 00:00:12
  installed in PBR (match0x....)
```

FRR은 설치 결과를 PBR 관점에서 확인할 수 있습니다.

```bash
docker exec -it router vtysh -c 'show pbr iptable'
docker exec -it router vtysh -c 'show pbr ipset'
```

FRR 문서에는 FlowSpec rule이 ipset/iptables/ip rule로 내려가고, show pbr iptable로 table/fwmark 매핑을 확인하는 흐름이 예시로 나와 있습니다.[^11]

### 5) 트래픽 생성 및 효과 확인

victim 서버는 이미 `iperf3 -s -p 5201`로 대기 중입니다.

attacker에서 UDP flood(실험 수준)를 보냅니다.

```bash
docker exec -it attacker sh
iperf3 -c 10.20.0.20 -p 5201 -u -b 50M -t 20
```

- redirect rule이 활성화된 상태라면, victim에서 수신이 줄거나 0이 될 수 있고, scrubber tcpdump에 패킷이 찍힙니다.
- copy rule이 활성화된 상태라면, victim 수신은 유지되면서 scrubber에도 패킷이 찍힙니다.

이 차이가 바로 C=0과 C=1의 운영적 의미입니다. RFC 10085는 C=1이 “원래 트래픽은 정상 포워딩, 동시에 복사본만 타깃으로”라는 점을 명확히 합니다.[^4]

## DDoS 런북에 넣을 때의 체크리스트(redirect-to-IP 기준)

이 블로그에서 예전에 썼던 [RFC 10069 멀티패스 QUIC 구현 체크리스트와 운영 설계](https://daewooki.github.io/posts/rfc10069-multipath-quic-checklist/)도 결론은 체크리스트였습니다. 표준을 읽고 구현을 붙이면, 마지막은 “누가, 언제, 무엇을 확인하고, 어떻게 되돌릴 것인가”로 떨어집니다.

redirect-to-IP를 런북에 넣을 때는 아래 항목이 실제로 중요합니다.

### 1) 스코프 제한

- eBGP 외부 전파 차단(iBGP 내부 전용)
- 적용 인그레스 인터페이스 제한(local-install 같은 기능 활용)

FRR은 local-install로 “어떤 인터페이스에서 들어오는 트래픽에만 적용”하는 운영을 권장합니다.[^11]

### 2) 타깃 주소 설계

- 타깃은 connected/static로 resolve되는 대역을 우선
- anycast/ECMP로 확장할 계획이면 관측/용량계획을 같이 설계

RFC 10085는 ECMP일 때 로드쉐어를 권고합니다. 이건 성능에는 좋지만, 운영자는 반드시 “분산이 어떻게 되는지”를 관측할 수 있어야 합니다.[^14]

### 3) Validation 정책과 예외 처리

- origin AS 매칭 실패 시 무시되는지(장비 기본값/옵션)
- 타깃 unreachable일 때 rule이 어떻게 처리되는지(무시/설치 유지/알람)

RFC 10085의 validation 절차는 매우 구체적입니다. 이 규칙을 런북/테스트에 그대로 반영해야 합니다.[^1]

### 4) copy(C=1) 사용 기준

- 평상시: copy 금지 또는 제한(권한/승인)
- 사고 시: “증거 수집/시그니처 생성” 목적에 한해 제한적으로 허용

RFC 10085는 C=1이 더 탐지하기 어려운 interception이 될 수 있음을 지적합니다. 이 경고는 문서가 아니라 운영 정책으로 바뀌어야 합니다.[^1]

### 5) 롤백 절차(필수)

- FlowSpec withdraw를 자동화(타임아웃/만료 포함)
- 타깃 라우팅 차단 플랜(오남용/오류 시 피해 최소화)

RFC 10085는 “resolve/validation 상태 변화가 동적”일 수 있음을 전제로 합니다. 정적 룰처럼 취급하면 롤백 때 반드시 사고가 납니다.[^1]

## 반론과 회의론: VRF가 없어도 결국 복잡해지는 지점

redirect-to-IP는 VRF 없이도 우회가 되지만, VRF를 쓸 때 자연스럽게 얻던 성질을 잃기도 합니다.

- VRF는 논리적 격리 경계입니다. redirect-to-VRF는 “격리된 라우팅 도메인으로 보내기”가 기본이라 blast radius가 줄어듭니다.
- redirect-to-IP는 기본 VRF 컨텍스트에서 동작하면, 같은 라우팅 도메인 안에서 우회가 일어나고, 루프/비대칭/정책 충돌이 더 쉽게 발생할 수 있습니다.

또한 FlowSpec 액션끼리의 상호작용은 구현이 다르면 운영이 흔들립니다. RFC 10085는 redirect-to-IP가 다른 filtering action을 short-circuit할 수 있음을 언급합니다. 즉, “rate-limit도 같이 걸었는데 왜 안 걸리지?” 같은 문제가 생길 수 있습니다.[^1]

결국 redirect-to-IP는 만능이 아니라, VRF가 없는 환경에서 “할 수 있는 최선의 단순화”입니다. VRF가 가능한 환경이라면 redirect-to-VRF를 포함한 구조가 여전히 더 안전할 때가 많습니다.

## 앞으로 지켜볼 것

1) 벤더별 “RFC 10085 세부 규정 준수” 격차
- redirect-to-VRF와 redirect-to-IP 동시 부착 시의 처리
- multipath/ADD-PATH와 결합될 때의 동작

RFC 10085는 ADD-PATH 같은 메커니즘으로 동일 NLRI에 대한 다중 경로가 있을 때 로드쉐어를 언급합니다. 컨트롤러/라우터 구현이 어디까지 따라오는지 봐야 합니다.[^3]

2) SR Policy, 서비스 체이닝과의 결합
- redirect-to-IP가 traffic steering의 기본 블록이 되면, DDoS 런북 기능이 곧 TE/보안 체이닝 기능이 됩니다. 스코프를 어디까지 허용할지 정책 결정을 피할 수 없습니다.[^10]

3) IPv6 parity
- RFC는 IPv6에 대해서도 타입을 정의했지만, 구현 문서에서 IPv6 지원 제약이 보이는 경우가 있습니다(문서 기준). 실 네트워크는 듀얼스택이 기본이라, IPv6 redirect-to-IP가 빠지면 런북이 반쪽이 됩니다.[^8]

redirect-to-IP는 “VRF 없는 조직이 FlowSpec을 PBR로 확장할 수 있는 표준화된 레버”를 제공합니다. 대신 라우팅 의존성과 C=1의 보안 위험이 커지므로, 도입의 핵심은 기능 자체가 아니라 validation·관측·권한·롤백의 가드레일을 런북에 같이 박는 데 있습니다.

## 참고 자료

- [RFC 10085: BGP Flow Specification Redirect-to-IP Action](https://www.rfc-editor.org/rfc/rfc10085.html)
- [RFC 10085 PDF](https://www.rfc-editor.org/rfc/rfc10085.pdf)
- [IETF announce: RFC 10085 발행 공지 메일(2026-12-16 UTC)](https://mailarchive.ietf.org/arch/msg/ietf-announce/LsPmAw5zkLTHYzrFkFc7wmrnnI0/)
- [RFC 8955: Dissemination of Flow Specification Rules](https://www.rfc-editor.org/rfc/rfc8955.html)
- [RFC 8956: Dissemination of Flow Specification Rules for IPv6](https://www.rfc-editor.org/rfc/rfc8956.html)
- [RFC 9117: Revised Validation Procedure for BGP Flow Specifications](https://www.rfc-editor.org/rfc/rfc9117.html)
- [IANA: BGP Extended Communities 레지스트리](https://www.iana.org/assignments/bgp-extended-communities)
- [FRRouting FlowSpec 문서](https://github.com/FRRouting/frr/blob/master/doc/user/flowspec.rst)
- [ExaBGP FlowSpec Actions Reference(redirect-to-IP 설명 포함)](https://github.com/exa-networks/exabgp/wiki/Actions-Reference)
- [ExaBGP Command Reference: announce flow / redirect <ip>](https://github.com/exa-networks/exabgp/wiki/Command-Reference)
- [GoBGP FlowSpec 문서: redirect-to-ip 액션](https://github.com/osrg/gobgp/blob/master/docs/sources/flowspec.md)
- [Nokia SR OS 문서: validate-redirect-ip](https://documentation.nokia.com/sr/26-7/7750-sr/cli-books/classic-cli-command-reference/classic-v-commands.html)
- [IETF Internet-Draft: Traffic Steering using BGP FlowSpec with SR Policy](https://www.ietf.org/archive/id/draft-ietf-idr-ts-flowspec-srv6-policy-22.html)
- [Juniper 문서: BGP Flow Specification Redirect to IP(문서 기준)](https://www.juniper.net/documentation/us/en/software/junos/bgp/topics/topic-map/multiprotocol-bgp.html)
- [Cisco 문서: Implementing BGP Flowspec(redirect 관련 설명 포함)](https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/26xx/routing/configuration/guide/b-routing-cg-asr9000-26xx/implementing-bgp-flowspec.pdf)

[^1]: <https://www.rfc-editor.org/rfc/rfc10085.pdf#page=1>
[^2]: <https://mailarchive.ietf.org/arch/msg/ietf-announce/LsPmAw5zkLTHYzrFkFc7wmrnnI0/>
[^3]: <https://www.rfc-editor.org/rfc/rfc10085.html>
[^4]: <https://www.rfc-editor.org/rfc/rfc10085.pdf#page=3>
[^5]: <https://www.rfc-editor.org/rfc/rfc8955.html>
[^6]: <https://www.rfc-editor.org/rfc/rfc9117.html>
[^7]: <https://documentation.nokia.com/sr/26-7/7750-sr/cli-books/classic-cli-command-reference/classic-v-commands.html>
[^8]: <https://www.juniper.net/documentation/us/en/software/junos/bgp/bgp.pdf#page=1200>
[^9]: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/26xx/routing/configuration/guide/b-routing-cg-asr9000-26xx/implementing-bgp-flowspec.pdf#page=10>
[^10]: <https://www.ietf.org/archive/id/draft-ietf-idr-ts-flowspec-srv6-policy-22.html>
[^11]: <https://github.com/FRRouting/frr/blob/master/doc/user/flowspec.rst>
[^12]: <https://github.com/exa-networks/exabgp/wiki/Actions-Reference>
[^13]: <https://github.com/exa-networks/exabgp/wiki/Command-Reference>
[^14]: <https://www.ietf.org/ietf-ftp/rfc/rfc10085.pdf#page=5>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
