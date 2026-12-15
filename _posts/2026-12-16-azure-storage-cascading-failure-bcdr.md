---
title: "Azure Storage 장애가 연쇄 확산한 이유와 BCDR 설계"
description: "Azure Storage 부분 장애와 뒤이은 DNS 이슈를 근거로, Storage 의존 서비스 분류와 운영 커뮤니케이션 BCDR를 정리합니다."
date: 2026-12-16 00:21:29 +0900
categories: ["News", "Cloud"]
tags: ["azure", "azure-storage", "bcdr", "incident-response", "front-door", "entra-id"]
render_with_liquid: false
---

## 2026-12-13~12-14 Azure Storage 다중 리전 장애: 공식 타임라인 정리

Azure 공식 상태 이력에는 2026년 12월 13일 17:20 UTC부터 12월 14일 04:30 UTC까지(약 11시간 10분) **다중 리전에서 Azure Storage 인프라의 일부(subset) 클러스터가 실패**하면서 일부 Storage 리소스가 사용할 수 없었다고 기록되어 있습니다. Tracking ID는 YG6T-SK8입니다.[^1]

KST로 바꾸면 다음처럼 해석하는 게 현장 운영에 유리합니다.

- 장애 시작: 2026-12-14 02:20 KST (2026-12-13 17:20 UTC)[^1]
- 97.8% 노드 복구(공식 중간 지표): 2026-12-14 09:28 KST (2026-12-14 00:28 UTC)[^1]
- 장애 종료(공식 완화 시점): 2026-12-14 13:30 KST (2026-12-14 04:30 UTC)[^1]

공식 설명에서 중요한 포인트는 두 가지입니다.

첫째, “지역 전체”가 아니라 “지역 내 일부 스토리지 클러스터”만 실패했다는 표현이 반복됩니다. 즉, 같은 region 안에서도 어떤 Storage account/스탬프/클러스터는 멀쩡하고, 어떤 쪽은 터지는 형태였다는 뜻입니다. 이 형태가 팀을 가장 괴롭힙니다. 대시보드나 자동화가 기대하는 단순한 failure domain(Region Down 같은)이 아니라, 더 작은 단위의 불규칙한 실패로 들어오기 때문입니다.[^1]

둘째, 영향이 Storage 자체에서 끝나지 않았습니다. Azure는 “virtual machines and database services” 같은 의존 서비스도 함께 영향이 있었다고 명시합니다. 이 말은 사용자가 만든 아키텍처가 멀티 리전/멀티 AZ라도, 기반이 되는 Storage 인프라 일부가 흔들리면 상위 서비스의 복구가 그 속도에 종속될 수 있음을 인정한 겁니다.[^1]

원인 분석은 진행 중이지만, 초동/중간 조사에서 **Host Agent(RDAgent)** 라는 컴포넌트가 비정상 종료하거나 시작에 실패했고, 그 결과 서버가 unhealthy가 되며 스토리지 요청을 처리하지 못했다고 합니다. 이후 memory corruption 징후를 확인했고, 실패를 촉발하는 활동을 중단했지만 “정확히 어떤 변경이 왜 memory corruption을 만들었는지”는 계속 조사 중이라고 적혀 있습니다. 또한 사이버 이벤트(공격) 증거는 초기 조사에서 발견하지 못했다고 합니다.[^1]

## 뒤이어 발생한 Azure DNS 이슈: Front Door/Entra/Graph가 같은 문장에 등장한 날

Azure 상태 이력에는 2026년 12월 14일 10:55~16:00 UTC(서유럽 중심) Azure DNS 문제가 따로 기록되어 있습니다. Tracking ID는 JR7S-M18입니다. KST로는 2026-12-14 19:55 KST부터 2026-12-15 01:00 KST까지입니다.[^2]

여기서 눈에 띄는 문장이 하나 있습니다.

- “Impacted services included, but were not limited to: Azure DNS, Azure Databricks, Azure Front Door, Managed identities for Azure resources, Microsoft Entra ID, and Microsoft Graph.”[^2]

이 문장 하나로 무엇이 드러나냐면, 운영 관점에서 “DNS 장애”는 곧 “edge / identity / API gateway 계층 장애”로 번질 수 있다는 점입니다. 특히 Managed Identity, Entra ID, Microsoft Graph는 애플리케이션의 인증·권한·운영 자동화에 직결되는 축이라서, 장애가 나면 단순히 사용자 트래픽만 문제가 되는 게 아니라 배포/복구/스케일링 같은 운영 행위 자체가 멈추는 방향으로 압력이 걸립니다.

중요한 주의점도 있습니다. Azure 상태 이력 텍스트만 놓고 보면, 12/13~12/14 Storage 이슈와 12/14 DNS 이슈가 “같은 원인으로 연쇄”였다고 단정할 근거는 없습니다. 공식은 각각을 별도 항목으로 쓰고 있고, DNS 이슈는 “resolver 인프라 노드가 임계치 도달 후 unhealthy”가 되었다고 설명합니다.[^2]

그럼에도 현장에서 연쇄 장애처럼 체감되는 이유는 간단합니다.

- 같은 하루(정확히는 KST로 12/14~12/15) 안에 Storage→(의존 서비스)→DNS→(Front Door/Identity 계열)로 장애 성격이 바뀌면서 파동이 이어졌고
- 팀 입장에서는 “원인”이 아니라 “장애 중에 무엇이 불가능해졌는지”가 더 급하기 때문입니다.

즉, 이번 케이스의 교훈은 “Storage가 무너지면 무엇이 죽나”만이 아니라 “Storage가 흔들리고, DNS가 흔들리고, identity가 흔들릴 때 우리 BCDR은 어떤 순서로 무너지나”까지 포함해야 합니다.

## BCDR 관점에서의 ‘Storage 의존성’ 분류: 내 서비스가 어디에 걸려 있는지부터 확정

여기서 말하는 의존성은 두 층으로 나눠 보는 게 현실적입니다.

- **명시적 의존성**: 내 시스템이 직접 Azure Storage data plane(Blob/Queue/Table/Files)을 호출한다.
- **비명시적 의존성**: 문서에는 잘 드러나지 않지만, 특정 Azure 관리형 서비스가 내부적으로 Storage 계층(혹은 그와 동급의 저장/메타데이터 계층)에 기대어 동작한다.

비명시적 의존성은 외부에서 100% 증명하기가 어렵습니다. 그래서 BCDR에서는 “정답 맞추기”보다 “실패했을 때 영향의 형태를 기준으로 분류”하는 편이 좋습니다. 이번 Azure 상태 이력 문구를 기반으로, 나는 다음 4분류가 실무적으로 쓸모가 있다고 봅니다.

### 1) Storage가 곧 서비스인 계층: Blob/ADLS/Queue/Table/Files

이 계층은 설명이 필요 없습니다. 내 애플리케이션이 blob.core.windows.net 같은 endpoint를 직접 때릴 때, Storage 부분 장애는 곧바로 기능 장애입니다.

BCDR 포인트는 “멀티 리전 복제”를 설정했다고 끝이 아니라, **어떤 종류의 redundancy를 선택했는지**가 런북을 결정한다는 점입니다.

Azure Storage redundancy 옵션(LRS/ZRS/GRS/RA-GRS/GZRS/RA-GZRS)에 대한 비교표와 가용성/내구성 파라미터가 문서에 정리되어 있고, Microsoft는 “높은 일관성·내구성·가용성·DR 복원력”이 필요하면 GZRS를 권장한다고도 적습니다.[^3]

또한 geo-redundant(예: RA-GRS, RA-GZRS) 구성에서 primary region이 불가용이 되면 **account failover가 write 가용성 복구에 필요**하다는 전제가 문서에 깔려 있습니다.[^3]

여기서 실무적으로 중요한 결론은 하나입니다.

- “Storage 장애 시 failover한다”는 문장만으로는 런북이 아니고
- planned/unplanned failover의 의미(데이터 손실 가능성, failback 시 제약)를 조직이 받아들일 수 있는 수준까지 구체화해야 런북이 됩니다.

Azure는 failover에 대해 planned/unplanned을 구분하고, unplanned failover에서는 **잠재적 데이터 손실을 예상해야 한다**고 명시합니다.[^4]

### 2) ‘Storage 인프라 사건’에 같이 흔들리는 계층: VM/Database 같은 상태 보유형 서비스

Azure 상태 이력은 이번 Storage 인프라 실패로 인해 “virtual machines and database services”가 함께 disruption을 겪었다고 적습니다.[^1]

여기서 말하는 dependency는 “내 앱이 Storage를 호출해서”가 아니라, 플랫폼이 제공하는 컴퓨트/DB가 내부적으로 저장 계층과 강하게 결합돼 있어서 생기는 형태일 가능성이 큽니다. 사용자 관점에서 중요한 건 원인 규명이 아니라, 장애 시 다음과 같은 현상이 반복된다는 점입니다.

- VM은 떠 있는데 디스크 I/O가 느리거나, 재시작/재배치가 실패한다
- DB endpoint는 살아 있으나 특정 shard/partition에서 timeout이 튄다
- 재시도하면 간헐적으로 성공해 모니터링이 혼란스러워진다

이 계층의 BCDR 포인트는 “멀티 리전 배치”보다 한 단계 더 내려가서, 다음 질문에 답하는 것입니다.

- 장애가 나면 내가 failover할 대상은 VM/DB가 아니라 ‘상태’인데, 그 상태의 RPO/RTO를 시스템이 감당할 수 있나
- stateful 계층이 흔들릴 때 stateless 계층을 먼저 복구해도 효과가 있나(대부분 없다)
- 운영 자동화(스케일/재배포)가 이 구간에서 어떤 식으로 실패하는가

특히 agentic workload(에이전트/자동화가 호출 폭발을 만드는 형태)가 늘어나는 요즘, 플랫폼의 상태 계층이 흔들릴 때 재시도가 곧바로 2차 장애를 만드는 일이 많아졌습니다. 이 맥락 자체는 예전 글에서 다룬 바 있고, 이번처럼 “기반 계층 흔들림”이 곧 “상위 계층 폭주”로 이어지는 형태가 더 자주 나오게 됩니다[^5].

### 3) DNS/Edge 계층: Front Door가 단독 장애가 아니라 ‘복구 경로’까지 막는다

Azure Front Door는 origin group, health probe, routing method로 다중 origin에 트래픽을 분산하고 장애 시 다른 origin으로 우회시키는 구성을 권장합니다. Microsoft의 Well-Architected Framework 문서는 “redundant instances, multiple origins, health probes” 같은 접근을 정리하고 있습니다.[^6]

Front Door health probe는 edge location에서 주기적으로 origin을 때리며, edge가 전 세계로 분산되어 있기 때문에 probe volume이 커질 수 있다는 점도 문서에 명시돼 있습니다.[^7]

문제는 DNS/Front Door 계층이 흔들리면, 단순히 사용자 요청이 실패하는 것에 더해 다음이 동시에 터진다는 점입니다.

- 사용자 트래픽이 origin에 도달하지 않는다
- 우회시키려는 failover 자체가 정상적으로 동작하지 않는다(health probe, name resolution이 깨지면 판단이 불가능)
- 장애 원인이 origin인지 edge인지 구분하기 어렵다

그리고 12/14 DNS 이슈의 impacted services 목록에 Azure Front Door가 직접 들어가 있습니다.[^2]

BCDR에서 이 계층을 다룰 때는 “Front Door를 멀티 origin으로 구성했다”가 끝이 아닙니다. Front Door 자체가 흔들리는 경우, 우회 경로(예: 다른 CDN/다른 DNS 권한 서버)까지 준비되어 있어야 복구가 가능합니다.

### 4) Identity/Control 계층: Managed Identity, Entra ID, Graph가 깨지면 런북이 같이 죽는다

12/14 DNS 이슈 항목에는 Managed identities for Azure resources, Microsoft Entra ID, Microsoft Graph가 함께 impacted services로 명시돼 있습니다.[^2]

이 조합이 의미하는 바는 운영 관점에서 명확합니다.

- 토큰 발급/검증 계층이 흔들린다
- 사람(관리자)도, 워크로드(서비스)도 인증이 불안정해진다
- “문제 해결을 위해 뭔가를 실행”해야 하는데, 그 실행이 identity에 매달려 있으면 손발이 묶인다

Managed Identity의 기본 사용 패턴을 보면, VM 안에서 Instance Metadata Service(IMDS) endpoint인 169.254.169.254로 토큰을 요청하고, 그 토큰으로 ARM 같은 API를 호출합니다. Microsoft Learn에 이 엔드포인트와 호출 예제가 명시돼 있습니다.[^8]

이 구조에서 DNS 장애/Entra 장애는 “내 앱 로그인만 실패”가 아니라, 운영 자동화의 바닥을 흔들 수 있습니다.

- 배포 파이프라인이 Graph/Entra에 기대면 배포 자체가 멈춘다
- key rotation, secret retrieval 같은 운영 작업이 identity에 종속되면 수습이 늦어진다
- 특히 Azure 내부에서만 동작하는 런북(Automation Account, Functions 등)에 의존해 있으면 같은 장애 면에 함께 갇히기 쉽다

## 연쇄 확산을 막는 설계: ‘서비스 BCDR’이 아니라 ‘의존성 BCDR’로 재작성

BCDR을 “우리 서비스의 DR”로만 쓰면, 이번 같은 사건에서 항상 뒤처집니다. 이번 케이스는 “Storage 부분 장애”라는 단어가 출발점이었지만, 실제 운영 파장은 Storage 단어로 닫히지 않았습니다.[^1]

나는 BCDR 문서를 다음 3층으로 나눠 다시 쓰는 방식을 선호합니다.

1) Data plane BCDR: 사용자 트래픽을 어떻게 살릴 것인가
2) Control plane BCDR: 배포/스케일/구성 변경 같은 운영 행위를 어떻게 지속할 것인가
3) Operations plane BCDR: 커뮤니케이션/런북/권한/상황판이 죽었을 때 어떻게 협업할 것인가

이번 요청의 핵심은 2)와 3)입니다. 특히 “Status Page·지원 티켓·내부 알림이 모두 같은 클라우드에 있을 때 커뮤니케이션/런북이 같이 죽는 문제”는 3)에서 다뤄야 합니다.

### Storage 부분 장애에서 특히 위험한 시나리오 3가지

#### 시나리오 A: 같은 region 내 ‘부분 장애’로 인한 잘못된 판단

이번 Storage 이슈는 region 전체가 아니라 subset of storage clusters였습니다.[^1]

이 형태에서는 대시보드가 다음처럼 거짓 신호를 만들기 쉽습니다.

- 샘플링한 health check는 성공하는데, 특정 테넌트/계정/스탬프는 실패
- 재시도하면 성공률이 올라가서 “일시적”으로 보임
- 장애 대응이 늦어지고, 그 사이에 큐 적체/재처리/재시도 폭주가 발생

대응 설계에서는 “region 장애 감지”가 아니라 “내 리소스 장애 감지”로 내려와야 합니다. Azure도 Azure Status(글로벌)보다 Azure Service Health(테넌트/구독 맞춤)가 더 정확하다고 설명합니다.[^9]

#### 시나리오 B: failover 버튼이 있지만, 누르면 데이터 손실이 현실화

Azure는 unplanned failover에서 데이터 손실을 예상해야 한다고 말합니다.[^4]

따라서 런북에는 최소한 다음이 들어가야 합니다.

- 어떤 데이터가 손실되어도 되는지(도메인 별) 
- 어떤 데이터는 손실되면 안 되는지(결제/권한/감사 로그 같은 Tier-0 데이터)
- “failover 후 재정합”을 어떤 절차로 수행하는지

여기서 자주 놓치는 포인트는, failover는 기술 절차가 아니라 **비즈니스 의사결정**이라는 겁니다. 기술팀이 장애 시간에 처음으로 합의하려고 하면 늦습니다.

#### 시나리오 C: identity가 흔들려서 failover/복구 자동화가 실행 불가

12/14 DNS 이슈에서 identity 계열이 impacted services로 올라온 사실은, “인증이 흔들릴 때 운영 자체가 멈춘다”는 걸 공식 텍스트가 인정한 셈입니다.[^2]

따라서 중요한 자동화는 다음 중 하나를 만족해야 합니다.

- identity가 흔들려도 최소한의 기능(읽기, 롤백)이 가능하도록 설계
- 또는 identity가 흔들릴 때는 자동화가 멈추도록 설계하고, 사람이 수행 가능한 수동 절차(단, 사람 인증도 막힐 수 있다)를 준비

이 대목이 어렵습니다. 보안·컴플라이언스 때문에 “우회 계정/우회 인증”을 만들면 그 자체가 리스크가 됩니다. 그래서 나는 “우회 인증”보다는 “운영 행위를 줄이는 방향(변경 최소화)”과 “사전 합의된 fail-safe 모드”가 더 낫다고 봅니다.

## 커뮤니케이션/런북 BCDR: 포털이 안 열릴 때부터 시작하는 설계

Azure는 장애 커뮤니케이션 채널을 크게 두 가지로 나눕니다.

- Azure Status: 광범위한(widespread) 장애에 대한 글로벌 뷰[^10]
- Azure Service Health: 내 구독/테넌트에 맞춘 영향 정보, 그리고 PIR/알림/티켓 연계[^9]

문서적으로는 “Service Health 알림은 이메일, SMS, webhook 등”으로 구성 가능하다고 반복 안내합니다. Azure 상태 이력 페이지도 Service Health alert 구성을 직접 링크합니다.[^1]

그런데 이번 글의 관점은 여기서 한 단계 더 갑니다.

- Status Page도 Microsoft 소유 인프라 위에 있고
- Service Health도 Azure portal 안에 있고
- 지원 티켓 생성도 Azure portal 절차에 의존하며[^11]
- 내부 알림도 Teams/Microsoft 365 같은 동일 벤더 영역에 종속되는 조직이 많습니다.

이 구성이 의미하는 바는 명확합니다.

- 장애가 특정 벤더 도메인에 걸리면, “서비스 장애 대응을 위한 소통”이 같은 장애 면에서 함께 죽을 수 있습니다.

따라서 BCDR에는 Operations plane의 분리가 들어가야 합니다.

### 운영 커뮤니케이션을 ‘아예 다른 failure domain’으로 분리

내가 선호하는 최소 세트는 다음입니다.

- 1차: 사내 메신저(예: Teams)
- 2차: 외부 메신저(벤더가 다른 것)
- 3차: 전화/SMS 기반 전화 트리
- 4차: 오프라인 연락처/런북(프린트 또는 로컬 암호화 저장소)

이건 교과서 같은 얘기인데, 실제로 구현해 보면 가장 어려운 건 기술이 아니라 습관입니다. “평소에 쓰는 채널이 편해서” 결국 1차만 쓰게 됩니다.

그래서 런북에 기술 문장 대신 동작 문장을 넣는 게 도움이 됩니다.

- ‘장애 인지 후 3분 내’ 외부 채널로 incident room 생성
- ‘장애 인지 후 10분 내’ 전화 트리 1차 발신 완료
- ‘장애 인지 후 15분 내’ 고객 공지 템플릿 초안 배포

이런 식의 SLO를 커뮤니케이션에도 둬야 합니다.

최근 보안/레질리언스 업계에서도 out-of-band 커뮤니케이션, 오프라인 응답 계획과 연락처 확보의 중요성을 반복해서 이야기합니다.[^12]

### 런북 저장소도 BCDR 대상이다

런북을 Wiki(클라우드) 한 곳에만 두면, 장애 때 런북이 사라집니다. 보안 이슈 대응에서 “외부 노출 인스턴스 운영 런북”을 오프라인 관점으로 정리한 적이 있는데[^13], 클라우드 장애에서도 결론은 비슷합니다.

- 런북은 접근성(availability)과 기밀성(confidentiality)의 트레이드오프 문제이고
- 둘 중 하나만 챙기면 사고가 납니다.

내 결론은 다음입니다.

- Tier-0 런북(연락망, 의사결정 권한, 고객 공지 템플릿, DNS/인증 장애 시 절차)은 오프라인에서도 열 수 있어야 하고
- Tier-1 런북(세부 명령어, 스크립트, 구성 파일)은 온라인 저장소에 두되 읽기 복제본을 분리해 둡니다.

## 의존성 기반 런북 설계: ‘무엇을 복구할지’가 아니라 ‘무엇이 가능해졌는지’로 전환

이번 케이스를 기준으로, 런북을 다음 6개 묶음으로 쪼개는 편이 효과적이었습니다.

### 1) 관측(Observability) 런북: 내부 신호가 아니라 외부 신호로 시작

Azure portal이 느려지거나, Service Health 접근이 불안정할 때를 가정하면, “내부 대시보드”보다 “외부에서 본 내 endpoint”가 더 믿을 만합니다.

- 사용자 트래픽 관점: 내 서비스의 public endpoint
- DNS 관점: authoritative/recursive resolution 지연 및 실패율
- TLS 관점: handshake 실패/지연

12/14 DNS 이슈가 “DNS resolution failures and timeouts”로 기록된 점을 보면, 외부에서 DNS부터 체크하는 게 순서상 맞습니다.[^2]

### 2) ‘Storage 부분 장애’ 런북: 재시도 폭주를 먼저 멈춘다

Storage가 부분적으로 죽으면, 대부분의 SDK/라이브러리는 재시도를 기본으로 갖고 있습니다. 재시도는 평소에는 선하지만, 부분 장애에서는 분모를 키워서 장애를 확장시키는 방향으로 움직입니다.

런북 첫 줄은 보통 이것입니다.

- 큐/배치 작업의 concurrency를 즉시 낮춘다
- retry budget을 낮춘다(또는 circuit breaker를 켠다)
- 데이터 쓰기(write) 경로를 안전 모드로 내린다(예: 임시로 read-only)

Storage DR은 redundancy 선택과 failover 가능성까지 연결됩니다. 관련 문서는 redundancy 옵션과 failover 가이드를 함께 보게 됩니다.[^3]

### 3) ‘DNS/Front Door’ 런북: 우회가 가능한지부터 확정

Front Door는 origin 다중화와 probe 기반 failover를 권장합니다.[^6]

하지만 DNS/Front Door 자체가 흔들리면 그 메커니즘이 무력화됩니다. 이때 런북은 기술적으로 2갈래입니다.

- 같은 벤더 내 우회: Traffic Manager 같은 다른 글로벌 라우팅 계층(단, 이번 글의 초점은 “같은 클라우드에 몰림”이 리스크라는 점이라 여기만 믿으면 안 됩니다)
- 벤더 외 우회: 다른 DNS 제공자/다른 CDN으로 cutover

우회가 없다면 런북은 “원인 파악”이 아니라 “커뮤니케이션과 피해 최소화”로 즉시 전환되어야 합니다.

### 4) ‘Identity 흔들림’ 런북: 운영 자동화를 멈출 조건을 명시

Managed Identity는 VM에서 IMDS endpoint로 토큰을 얻는 패턴이 일반적입니다.[^8]

그런데 Entra/Graph가 흔들리면, 다음이 함께 흔들릴 수 있습니다.

- 배포 도구의 로그인
- IaC 적용(ARM/Bicep/Terraform provider 인증)
- 비상 시 secret rotation

여기서 런북이 “계속 시도”로 쓰여 있으면 사고가 커집니다. 나는 런북에 ‘Stop condition’을 명시해 두는 편입니다.

- Entra 토큰 발급이 5분 이상 불안정하면, 변경 작업을 전면 중단
- 고객 영향이 있는 상태에서 인프라 변경(특히 네트워크/DNS)은 금지

바꿔 말하면, 이 구간의 런북은 기술 절차보다 변경 관리 정책에 가깝습니다.

### 5) ‘지원 티켓/벤더 커뮤니케이션’ 런북: Tracking ID 중심으로 움직인다

Azure 상태 이력은 Tracking ID(YG6T-SK8, JR7S-M18)를 제공했고, Azure Service Health 및 지원 요청(support request)과 연결해서 보라고 유도합니다.[^1]

Azure Service Health FAQ도 incident 완화 도움이나 RCA 문서가 필요하면 지원 티켓을 열 수 있다고 설명합니다.[^9]

현장에서는 포털이 안 열릴 때를 대비해서, 다음이 런북에 들어가야 합니다.

- 계약 형태(Unified/Premier 등)별로 전화/메일 escalation 경로
- 벤더에 전달할 최소 증거(시간대 UTC/KST, 영향 지역, request ID, 실패율)
- Tracking ID를 제목에 포함하는 규칙

### 6) 고객 공지 런북: 원인보다 ‘영향 범위/대체 경로/다음 업데이트 시간’

이번 Azure 공식 텍스트도 초기에는 “사이버 이벤트 아님”, “subset”, “복구율 97.8%” 같은 운영적 사실을 먼저 공유합니다.[^1]

고객 공지도 같은 구조가 낫습니다.

- 무엇이 안 되는지
- 어떤 사용자가 영향인지
- 우회가 있는지
- 다음 업데이트 시각(절대시각)

## 실행 가능한 예시: ‘의존성 카나리’로 DNS/Graph/Storage를 동시에 감시

장애 때 가장 쓸모 있는 건, “우리 쪽 로그”보다 “외부에서 본 실패”를 빠르게 얻는 것입니다. Azure 안에만 감시를 두면, Azure 장애에서 감시도 같이 죽을 수 있습니다.

아래 스크립트는 AWS/GCP/온프레미스 어디서든 실행 가능한 단순 카나리입니다.

- DNS resolution 시간
- TCP connect 시간
- HTTPS GET 상태 코드(인증 없는 endpoint만)

여기서는 예시로 다음을 넣습니다.

- Microsoft Graph 문서 루트(접근성 확인): https://learn.microsoft.com/graph/ 자체는 문서지만, 실제 업무에서는 graph.microsoft.com 같은 API endpoint에 붙이는 구성이 일반적입니다. Graph 자체가 impacted로 올라온 사건을 봤을 때, “Graph endpoint reachability”를 별도로 보는 게 낫습니다.[^2]
- login.microsoftonline.com (Entra 로그인 엔드포인트 접근성)
- 내 Front Door 도메인
- 내 Storage account blob endpoint

### requirements

```bash
python -m venv .venv
source .venv/bin/activate
pip install requests
```

### canary.py

```python
import socket
import ssl
import time
import requests
from dataclasses import dataclass
from urllib.parse import urlparse

@dataclass
class CheckResult:
    name: str
    url: str
    dns_ms: float
    tcp_ms: float
    tls_ms: float
    http_ms: float
    status: str

def now_ms():
    return time.perf_counter() * 1000

def resolve(host: str):
    t0 = now_ms()
    infos = socket.getaddrinfo(host, 443, type=socket.SOCK_STREAM)
    t1 = now_ms()
    # pick first
    addr = infos[0][4][0]
    return addr, (t1 - t0)

def tcp_tls_connect(ip: str, host: str, timeout=5.0):
    # TCP
    t0 = now_ms()
    sock = socket.create_connection((ip, 443), timeout=timeout)
    t1 = now_ms()

    # TLS
    ctx = ssl.create_default_context()
    t2 = now_ms()
    ssock = ctx.wrap_socket(sock, server_hostname=host)
    ssock.do_handshake()
    t3 = now_ms()

    ssock.close()
    return (t1 - t0), (t3 - t2)

def http_get(url: str, timeout=8.0):
    t0 = now_ms()
    r = requests.get(url, timeout=timeout, headers={"User-Agent": "dependency-canary/1.0"})
    t1 = now_ms()
    return r.status_code, (t1 - t0)

def check(name: str, url: str) -> CheckResult:
    parsed = urlparse(url)
    host = parsed.hostname

    try:
        ip, dns_ms = resolve(host)
    except Exception as e:
        return CheckResult(name, url, -1, -1, -1, -1, f"DNS_FAIL: {e}")

    try:
        tcp_ms, tls_ms = tcp_tls_connect(ip, host)
    except Exception as e:
        return CheckResult(name, url, dns_ms, -1, -1, -1, f"TCP_TLS_FAIL: {e}")

    try:
        code, http_ms = http_get(url)
        return CheckResult(name, url, dns_ms, tcp_ms, tls_ms, http_ms, f"HTTP_{code}")
    except Exception as e:
        return CheckResult(name, url, dns_ms, tcp_ms, tls_ms, -1, f"HTTP_FAIL: {e}")

def main():
    targets = [
        ("entra-login", "https://login.microsoftonline.com/common/v2.0/.well-known/openid-configuration"),
        ("graph", "https://graph.microsoft.com/v1.0/$metadata"),
        # replace with your endpoints
        ("front-door", "https://<your-frontdoor-hostname>/health"),
        ("storage-blob", "https://<yourstorageaccount>.blob.core.windows.net/"),
    ]

    for name, url in targets:
        r = check(name, url)
        print(
            f"{r.name}\t{r.status}\t"
            f"dns={r.dns_ms:.1f}ms tcp={r.tcp_ms:.1f}ms tls={r.tls_ms:.1f}ms http={r.http_ms:.1f}ms\t{r.url}"
        )

if __name__ == "__main__":
    main()
```

### 실행

```bash
python canary.py
```

### 예상 출력 형태

```text
entra-login    HTTP_200  dns=12.4ms tcp=31.0ms tls=55.2ms http=210.8ms  https://login.microsoftonline.com/common/v2.0/.well-known/openid-configuration
graph          HTTP_200  dns=10.1ms tcp=29.9ms tls=52.3ms http=180.4ms  https://graph.microsoft.com/v1.0/$metadata
front-door     HTTP_200  dns=8.8ms  tcp=27.0ms tls=49.1ms http=75.5ms   https://<your-frontdoor-hostname>/health
storage-blob   HTTP_403  dns=9.2ms  tcp=28.1ms tls=48.7ms http=60.0ms   https://<yourstorageaccount>.blob.core.windows.net/
```

여기서 중요한 해석은 이겁니다.

- Storage root는 인증 없이 접근하면 403이 정상일 수 있습니다. 즉 “HTTP 200이 아니면 장애” 같은 단순 조건을 쓰면 안 됩니다.
- 대신 장애 때는 403이 아니라 timeout/5xx/DNS_FAIL 같은 형태가 나타납니다.
- DNS_FAIL이 먼저 발생하면 12/14 Azure DNS 이슈처럼 name resolution 계층의 문제일 가능성이 큽니다.[^2]

이 카나리를 “Azure 바깥”과 “Azure 안(같은 region, 다른 region)”에서 동시에 돌리면, failure domain을 훨씬 빨리 좁힐 수 있습니다.

## 반론과 회의론: ‘Storage가 DNS/Entra까지 연쇄 확산’은 어디까지가 사실인가

이번 주제는 자칫하면 “Storage 장애가 모든 걸 다 죽였다”로 과장되기 쉽습니다. 공식 문장만 놓고 보면 분리해서 읽어야 합니다.

- 12/13~12/14: Azure Storage 인프라 subset 실패 → 일부 storage 리소스 불가용 + VM/DB disruption[^1]
- 12/14: Azure DNS(서유럽 중심) resolver 인프라 문제 → DNS timeouts + Front Door/Managed Identity/Entra/Graph 포함 여러 서비스 영향[^2]

따라서 “Storage 장애가 DNS/Entra까지 기술적으로 연쇄 원인”이었다고 결론 내리면 안 됩니다. 내가 이번 글에서 강조한 건 원인 연결이 아니라, **운영 대응이 연쇄로 무너지는 패턴**입니다.

- 첫 번째 장애로 이미 조직의 피로도/변경 여력이 고갈된 상태에서
- 두 번째 장애가 다른 계층(DNS/identity)을 건드리면
- 팀의 커뮤니케이션/런북/자동화가 같은 벤더 의존성으로 동시에 흔들릴 수 있습니다.

이건 원인 분석과 독립적으로 성립하는 리스크입니다.

## 앞으로 지켜볼 것: PIR가 나와야 바뀌는 질문들

Azure 상태 이력은 Storage 이슈에 대해 “72시간 내 preliminary PIR, 이후 final PIR”을 언급합니다.[^1]

PIR가 공개되면 아래를 확인해야 합니다.

- memory corruption을 만든 “정확한 change”의 성격(배포 파이프라인, rollout 범위, 안전장치)
- subset failure가 어떤 단위(스탬프/클러스터/스케일 유닛)에서 어떻게 격리되었는지
- 복구 절차가 “agent state clear + restart + health reset”으로 요약되는데, 왜 재부팅 없이 가능했는지, 그리고 왜 tooling/permission 이슈로 자동화가 늦었는지[^1]
- DNS 이슈는 operational thresholds 도달이 트리거로 적혀 있는데, 임계치 설계/트래픽 우회 정책이 어떤 기준이었는지[^2]

이 디테일이 나와야, 고객(우리) 쪽에서 “어떤 의존성은 분리로 해결되고, 어떤 건 결국 멀티클라우드/오프클라우드까지 가야 하는지”의 비용-효과 계산이 가능합니다.

## 지금 시점의 결론: ‘서비스’가 아니라 ‘운영 능력’의 BCDR을 분리해야 한다

이번 2026-12-13~12-14 Azure Storage 장애는 공식적으로도 “다중 리전, subset 클러스터 실패, VM/DB 영향”이라는 형태였고, 바로 다음날 Azure DNS 이슈는 Front Door/Managed Identity/Entra/Graph까지 같은 문장에 올려 놓았습니다.[^1]

여기서 내가 가져가는 결론은 하나입니다.

- 아키텍처의 BCDR만으로는 부족하고, 운영(커뮤니케이션/런북/권한/상황판)의 BCDR을 다른 failure domain으로 분리하지 않으면 장애 대응이 같은 벤더 의존성 위에서 같이 멈춘다.

Storage 의존성은 단순히 “Blob을 쓰는가”의 문제가 아니라, 상태 보유형 서비스·DNS/edge·identity/control이 얽힌 체계적인 의존성 문제로 취급해야 정직한 대응 설계가 됩니다.

## 참고 자료

- [Azure status history (2026-12-13 Storage, Tracking ID: YG6T-SK8)](https://azure.status.microsoft/status/history/?eventId=11223)
- [Azure status history (2026-12-14 Azure DNS, Tracking ID: JR7S-M18)](https://azure.status.microsoft/en-gb/status/history)
- [Azure status history mirror (status-prd-load.trafficmanager.net)](https://status-prd-load.trafficmanager.net/en-us/status/history/)
- [Data redundancy - Azure Storage (LRS/ZRS/GRS/GZRS/RA-*)](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy-lrs)
- [Initiate a storage account failover](https://learn.microsoft.com/azure/storage/common/storage-initiate-account-failover)
- [Azure storage disaster recovery planning and failover](https://learn.microsoft.com/azure/storage/common/storage-disaster-recovery-guidance)
- [Azure Storage failover FAQ](https://learn.microsoft.com/en-us/azure/storage/common/storage-failover-faq)
- [Architecture best practices for Azure Front Door](https://learn.microsoft.com/azure/well-architected/service-guides/azure-front-door)
- [Origins and origin groups - Azure Front Door](https://learn.microsoft.com/en-us/azure/frontdoor/front-door-backend-pool)
- [Health Probes - Azure Front Door](https://learn.microsoft.com/en-in/azure/frontdoor/health-probes)
- [Use managed identities on a virtual machine to acquire access token (IMDS 169.254.169.254)](https://learn.microsoft.com/en-in/entra/identity/managed-identities-azure-resources/how-to-use-vm-token)
- [Azure Service Health FAQ (Azure Status vs Service Health)](https://learn.microsoft.com/azure/service-health/service-health-faq)
- [What to Do During an Azure Service Disruption (Azure reliability incident response)](https://learn.microsoft.com/en-us/azure/reliability/incident-response)
- [Send Azure Service Health notifications via webhooks](https://learn.microsoft.com/en-us/azure/service-health/service-health-alert-webhook-guide)
- [Microsoft Graph documentation](https://learn.microsoft.com/en-us/graph/)
- [AI Agent + 크로스클라우드 관점에서 본 클라우드 경쟁 구도 (관련 글)](https://daewooki.github.io/posts/12-ai-agent-aws-reinvent-2025-gcpazure-1/)
- [외부 노출 인스턴스 운영 런북 (관련 글)](https://daewooki.github.io/posts/gitlab-cve-2026-85706-ops-runbook/)

[^1]: <https://azure.status.microsoft/status/history/?eventId=11223>
[^2]: <https://azure.status.microsoft/en-gb/status/history>
[^3]: <https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy-lrs>
[^4]: <https://learn.microsoft.com/azure/storage/common/storage-initiate-account-failover>
[^5]: <https://daewooki.github.io/posts/12-ai-agent-aws-reinvent-2025-gcpazure-1/>
[^6]: <https://learn.microsoft.com/azure/well-architected/service-guides/azure-front-door>
[^7]: <https://learn.microsoft.com/en-in/azure/frontdoor/health-probes>
[^8]: <https://learn.microsoft.com/en-in/entra/identity/managed-identities-azure-resources/how-to-use-vm-token>
[^9]: <https://learn.microsoft.com/azure/service-health/service-health-faq>
[^10]: <https://learn.microsoft.com/azure/service-health/azure-status-overview>
[^11]: <https://learn.microsoft.com/en-us/azure/azure-supportability/how-to-create-azure-support-request>
[^12]: <https://www.itpro.com/cyber-resilience/incident-response/the-latest-microsoft-outage-wont-be-the-last-incident-response-must-catch-up>
[^13]: <https://daewooki.github.io/posts/gitlab-cve-2026-85706-ops-runbook/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
