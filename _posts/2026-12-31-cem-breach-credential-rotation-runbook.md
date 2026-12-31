---
title: "CEM 침해에서 MDM 런북이 터지는 이유와 회전 템플릿"
description: "CEM 침해 시 MDM/EMM이 보관한 자격증명을 인증 인프라로 보고 회전·검증·재발급 런북을 템플릿으로 정리합니다."
date: 2026-12-31 12:34:14 +0900
categories: ["News", "Cloud"]
tags: ["citrix", "mdm", "incident-response", "credential-rotation", "entra-id", "apple-business-manager"]
render_with_liquid: false
---

## 사건 타임라인과 Citrix가 요구한 고객 액션

이번 건은 단순히 “벤더 SaaS가 뚫렸다”로 끝나는 사건이 아닙니다. Citrix Endpoint Management(CEM) Cloud는 MDM/EMM control plane이고, control plane은 필연적으로 다른 control plane(Identity, PKI, Apple, Network Access)로 이어지는 비밀들을 들고 있습니다.

Citrix가 공개한 사실관계는 비교적 명확합니다.

- **침해 발생일**: 2026-12-24에 공격자가 CEM cloud service production environment에 무단 접근해 고객 데이터를 복사했다고 Citrix가 공지했습니다. 공지에는 서비스 자격증명, 고객 DB, 백업 데이터까지 언급됩니다. 또한 일부 고객이 영향 대상이며, 고객이 CEM에 저장한 데이터 성격에 따라 사용자 정보, 디바이스 정보(위치 이력 포함), 설정, 그리고 자격증명/토큰/인증서/키가 포함될 수 있다고 적고 있습니다. 특히 “암호화돼 저장된 값 포함”을 노출로 간주한다고 못 박습니다.[^1]
- **침투 경로**: CVE-2026-90436로 추적되는 Apache Axis 1.4의 알려진 취약점을 이용해 CEM cloud 서버 1대를 장악했고, 거기서 production environment의 다른 영역으로 확장(pivot)했다고 합니다.[^1]
- **Citrix의 조치**: 공격자 접근 차단, 포렌식 보존, 인프라 재빌드(모든 CEM cloud 고객이 새 서버로 이동), Citrix-managed secrets 교체, 취약 컴포넌트 제거 및 XenMobile Server 패치 제공(CTX697472)까지가 공지에 들어 있습니다.[^1]
- **고객에게 요구한 즉시 액션(7개)**: Citrix는 “연락을 받았든 아니든 모든 CEM cloud 고객에게 권고한다”는 톤으로 아래를 제시했습니다. ① CEM에 구성된 API key/access token 회전(Apple VPP/DEP token 포함) ② CEM instance 연계 인증서 갱신/교체(APNs certificate 등) ③ CEM을 통해 제공/중계된 AD/Entra ID 자격증명 reset(예: LDAP bind 계정) ④ Wi‑Fi/VPN 같은 device policy에 포함된 비밀번호 변경 ⑤ 2026-12-24 이후 디바이스/계정 활동 리뷰 ⑥ 피싱 주의 공지 ⑦ 개인정보 통지 의무 평가.[^1]
- **NHS England의 해석(운영 관점에서 중요)**: NHS England는 Threat ID CC-4932로 이 사건을 “High”로 분류하고, Citrix의 Recommended Customer Actions에 포함된 자격증명 회전을 24시간 내 수행하라고 강하게 적었습니다.[^2]

한편, 이번 이슈가 cloud 침해에만 국한되지 않는다는 점이 런북 범위를 더 키웁니다.

- Citrix는 별도 보안 권고 CTX697472에서 **on-prem XenMobile Server**에 대한 CVE-2026-90436 exploitation이 관측됐다고 말합니다. 그리고 고정 버전으로 10.15 Rolling Patch 15, 10.16 Rolling Patch 10(각각 hotfix 및 이후 릴리스)을 제시합니다. CTX697472는 2026-12-28 최초 게시로 기록돼 있습니다.[^3]
- 또, Citrix-managed cloud 서비스는 CVE remediation을 Citrix가 완료했으므로 “CVE 자체를 막기 위한 고객 패치 액션은 불필요”라고 CTX697472에 명시돼 있습니다. 그렇다고 고객이 할 일이 없어지는 게 아니라, 오히려 비밀 회전이 본게임이 됩니다.[^3]

여기서 핵심은 이것입니다. CEM이 들고 있던 값들은 흔히 말하는 application secret이 아니라, 조직의 인증 인프라를 구성하는 재료에 가깝습니다. 그래서 회전(runbook) 범위가 폭발합니다.

## CVE-2026-90436: “legacy Apache Axis”가 왜 통로가 됐나

CVE-2026-90436을 런북에 포함시키는 이유는 단순히 취약점 설명을 적기 위해서가 아닙니다. “왜 pre-auth 구간에서 class instantiation이 일어나며”, 그 결과 “가져갔을 가능성이 있는 데이터의 범위”가 어디까지인지 감을 잡아야 회전 우선순위를 잡을 수 있습니다.

Red Hat의 CVE 설명은 Axis 1.x의 동작 특성을 정확히 요약합니다.

- 공격자는 specially crafted SOAP fault message를 보내 insecure deserialization / class instantiation을 유발할 수 있고,
- **authentication handler가 평가되기 전에** 메시지가 파싱되고 클래스가 인스턴스화될 수 있으며,
- classpath에 적절한 gadget class가 존재할 경우 임의 코드 실행까지 이어질 수 있다는 구조입니다.[^4]

Apache Axis1 패치 커밋(41f3b4e)에도 같은 맥락이 더 노골적으로 적혀 있습니다.

- SOAP `<Fault>`의 `<detail>`에 포함된 `<exceptionName>` 때문에, Axis fault deserializer가 공격자 지정 클래스 이름을 로드하고 constructor 호출을 시도할 수 있었고,
- 타입 체크가 사실상 사후에 일어나거나(혹은 cast 실패를 조용히 무시하는 흐름), 중요한 건 “constructor가 먼저 돈다”는 점이며,
- 따라서 인증 전에 도달 가능한 RCE/class instantiation이 가능해진다는 설명입니다. 이 커밋은 로딩 시 초기화 방지 및 AxisFault subtype 검증으로 이 경로를 막습니다.[^5]

그리고 이 취약점이 더 위험한 이유는 “Apache Axis 1.4라는 유산” 그 자체입니다.

- Apache Axis 1.4는 2006년 릴리스가 마지막이었다는 기록이 ASF Axis board minutes에 등장합니다. “오래된 컴포넌트가 오래된 이유”가 명확합니다.[^6]
- Apache Axis 프로젝트 페이지도 Axis가 Axis2/CXF/Metro 같은 차세대 스택에 의해 largely superseded 됐다고 적고 있습니다. 즉, Axis1을 유지하는 순간 취약점 관리가 구조적으로 불리해집니다.[^7]
- Axis1에서 Axis2로의 migration guide가 별도로 있고, Axis2의 아키텍처 차이(phase, module, StAX 기반 등)를 설명합니다. “패치가 아니라 마이그레이션”이 장기적으로 필요한 그림이라는 뜻입니다.[^8]

이걸 런북 문맥으로 번역하면 다음과 같습니다.

- 침해가 “Axis endpoint 하나”에서 시작했더라도, 공격자는 그 지점에서 서비스 자격증명/DB/백업으로 이동할 수 있었다고 Citrix가 적었고, 따라서 “CEM 안에 있던 것 전부”를 회전 대상으로 보는 게 합리적입니다.[^1]
- 또한 CVE-2026-90436은 XenMobile Server(온프렘)에서도 exploitation이 관측됐다고 하니, CEM cloud 고객과 별개로 **온프렘 운영팀은 패치 런북**을 병렬로 돌려야 합니다.[^3]

## MDM/EMM이 보관·중계하는 건 “애플리케이션 비밀”이 아니다

CEM 같은 MDM/EMM은 보통 “엔드포인트 관리 도구”로 분류됩니다. 그런데 침해 사고가 나면 분류 체계가 의미가 없어집니다. MDM/EMM은 다음을 동시에 합니다.

1) 조직 Identity를 참조하거나(디렉터리 조회)
2) 기기 플랫폼 벤더(Apple/Google)에 푸시 채널을 열고
3) 네트워크 접근(Wi‑Fi/VPN)과 단말 인증서(PKI)를 배포하고
4) 각종 SaaS/내부 시스템과 API로 연동합니다.

Citrix 공지의 Recommended Customer Actions 목록은, CEM을 “비밀 저장/중계 허브”로 보고 있음을 그대로 드러냅니다. Apple VPP/DEP token, APNs certificate, AD/Entra ID credential, Wi‑Fi/VPN password를 한 묶음으로 회전하라고 말하는 제품은 흔치 않습니다.[^1]

여기서 관점을 바꿔야 합니다.

- Vault(예: HashiCorp Vault, Secrets Manager)에 들어 있는 값은 흔히 “앱이 DB에 붙기 위한 비밀번호”로 이해됩니다.
- 반면 MDM/EMM이 들고 있는 값은 “앱이 아니라 조직이 운영되기 위한 연결고리”인 경우가 많습니다.

내 기준으로는 MDM/EMM이 들고 있으면, 그건 **조직 인증 인프라**로 취급합니다. 이유는 두 가지입니다.

- 공격자가 훔쳤을 때, 피해가 단일 애플리케이션 경계를 넘습니다. (Identity → Network Access → Device Fleet)
- 회전 비용이 “secret 하나 교체”가 아니라 “fleet 재등록/재배포”로 튀는 경우가 실제로 생깁니다.

이번 Citrix 사건에서 회전 대상으로 언급된 항목을 “인프라 객체”로 다시 분류해보면 이렇습니다.

- Directory/Identity
  - LDAP bind 계정(또는 디렉터리 조회용 서비스 계정)
  - Entra ID credential(대개 app registration / service principal 기반일 가능성이 높음)
- Apple device management
  - Automated Device Enrollment(구 DEP) server token
  - Apps and Books(구 VPP) token
  - APNs certificate
- Endpoint configuration policy
  - Wi‑Fi PSK / EAP 관련 secret
  - VPN pre-shared key, VPN 계정 비밀번호, 또는 per-app VPN credential
- CEM integration
  - CEM 내부/외부 API key, access token
  - CEM이 붙어 있는 이메일/SMS 게이트웨이, PKI/SCEP, 게이트웨이 장비 등(조직마다 다름)

Citrix가 “암호화된 값도 노출로 간주한다”고 한 문장 때문에, 런북은 더 보수적으로 설계해야 합니다. 암호화 여부는 “유출 시 리스크 감소”에 도움은 되지만, “노출 가정 하의 회전 우선순위”를 뒤집을 근거가 되기 어렵습니다.[^1]

## MDM이 시크릿 금고가 될 때, 회전 범위가 폭발하는 메커니즘

회전 범위가 폭발하는 이유는 단순히 secret 종류가 많아서가 아닙니다. MDM/EMM secret은 보통 아래 3단계를 거쳐 확산됩니다.

1) Control plane(MDM 콘솔/클라우드)에 저장됨
2) MDM이 API 또는 push channel로 device에 “설정/프로파일/명령”을 내림
3) device가 그 설정을 적용하고, 결과적으로 네트워크/앱/인증서 상태가 바뀜

이 구조에서는 “MDM이 뚫렸으니 MDM의 secret만 회전”이 성립하지 않습니다. 이유는 다음과 같습니다.

- MDM은 디렉터리/Apple/네트워크로 가는 자격증명을 ‘보유’하고, 동시에 device에 보낼 ‘정책’도 만들기 때문에, 공격자는 **조직 인증 흐름을 재조립**할 수 있습니다.
- 회전이 끝났는지 검증하려면 MDM 내부 상태 뿐 아니라, 연동 대상(Entra/AD/Apple/PKI/VPN)에서 “옛 자격증명이 더 이상 통하지 않음”까지 확인해야 합니다.
- 최악의 경우(예: APNs certificate을 ‘renew’가 아니라 다른 Apple ID로 새로 만들어 교체)에는, 관리 채널 자체가 끊기며 device re-enrollment가 필요해질 수 있습니다. 이는 단일 secret 회전과는 차원이 다른 비용입니다. APNs 갱신은 반드시 같은 Apple ID로 해야 하며, 다른 Apple ID로 새로 만들면 기기들이 MDM과 통신을 잃고 재등록이 필요해질 수 있다는 문서가 여러 MDM 벤더 가이드에 반복해서 나옵니다.[^9]

또 하나의 폭발 지점은 “토큰의 성격”입니다.

- Entra app client secret 같은 credential은 보통 유효기간이 있고, 동시에 여러 개를 중첩 배치해서 무중단 회전이 가능합니다. Microsoft.Identity.Web 문서는 `ClientCredentials` 배열을 이용해 새 secret을 먼저 시도하고, 구 secret을 뒤로 두는 방식의 회전을 예로 듭니다.[^10]
- 반면 Apple ADE(DEP) server token은 Apple Developer 문서 기준으로 program web service와 통신하기 위한 server token이고, 이 토큰을 얻는 절차(키 페어 생성, ABM/ASM에서 MDM server 생성, 인증서 업로드, S/MIME 토큰 다운로드, 복호화 및 업로드)가 명시돼 있습니다. 토큰 파일은 운영적으로 “회전 대상”이지만, 회전 실패 시 enrollment 파이프라인이 막힙니다.[^11]

그래서 런북 관점에서 MDM 사건은 항상 이렇게 귀결됩니다.

- 회전은 기술적으로 가능하다.
- 그런데 조직이 감당해야 하는 건 “회전 자체”가 아니라 “회전이 유발하는 fleet side-effect(재배포/재등록/지원 티켓 폭증)”다.

이 감각은 IaC/PKI 사고에서도 반복됩니다. 예전에 정리한 [HCP Terraform 중단 런북 설계](https://daewooki.github.io/posts/hcp-terraform-incident-runbook-design/)가 ‘서비스 중단이 런북 범위를 강제로 키우는 방식’을 다뤘다면, 이번 건은 ‘secret 중계 계층이 런북 범위를 키우는 방식’에 가깝습니다.

## 회전 우선순위 모델: “보안”과 “재발급 비용”을 같이 점수화한다

CEM 침해 런북에서 제일 위험한 함정은 이것입니다.

- 모든 secret을 동일하게 “rotate ASAP”로 처리하면,
- 실제로는 재등록/재배포 파편들이 동시에 폭발하고,
- 그 와중에 진짜로 위험한 자격증명(예: directory bind, Entra credential)이 회전/검증에서 누락되거나, 로그 리뷰가 흐려집니다.

Citrix/NHS는 24시간 내 회전을 강하게 요구합니다.[^1]

현실적인 런북은 24시간이라는 시간 상자 안에서 “우선순위”를 더 촘촘히 쪼개야 합니다. 내 경험상은 다음 4개의 축이 유효합니다.

1) Blast radius: 유출 시 접근 가능한 자산 범위
2) Replay 가능성: 토큰/키가 재사용 가능한지(회전 전까지)
3) 회전 난이도: 무중단 회전 가능 여부, 의존성 수
4) 재발급 비용: 회전 실패 시 재등록/현장 대응이 필요한지

이걸 점수로 만들면 대략 이런 규칙이 나옵니다.

- P0(즉시, 선회전 후검증): Entra/AD credential, MDM API key/access token, 외부 연동 토큰(예: ITSM/IdP 연계) 중 “권한이 큰 것”. 이유는 replay 가능성이 높고 blast radius가 넓기 때문입니다.
- P1(즉시, 선검증 후회전): APNs certificate, ADE token, VPP token처럼 회전 절차 실수 시 fleet 관리가 끊길 수 있는 것. 즉, 보안 관점으로는 빠르게 돌려야 하지만, 운영 관점으로는 “정확한 회전”이 더 중요합니다.
- P2(동일일 내 계획회전): Wi‑Fi/VPN password. 변경은 필요하지만 변경 후 단말 적용 타이밍, 오프라인 단말, 출장/원격근무자 이슈가 따라옵니다. 다만 Citrix 권고 항목이기도 하니, 당일 실행 계획까지는 확정해야 합니다.[^1]

이 모델의 핵심은 “재발급 비용”을 보안 점수에 섞는 겁니다. 사고 직후엔 보안팀이 ‘빨리 돌리자’로 기울고, 운영팀은 ‘돌리다 망하면 끝장’으로 기울어 충돌합니다. 점수표로 합의점을 만들면 런북이 덜 찢어집니다.

## 런북 템플릿: CEM 침해를 ‘인증 인프라 사고’로 취급하기

아래 템플릿은 Citrix 공지의 7개 액션을 “회전-검증-재발급(필요 시)”까지 확장한 형태입니다. Citrix가 무엇을 저장했는지 고객별로 다르다고 했으므로, 템플릿은 범용 구조로 두고, 각 조직이 자기 항목을 채우는 방식이 맞습니다.[^1]

### 1) 워크스트림 분리(동시에 굴려야 하는 4개 트랙)

- Track A: Identity(AD/Entra)
- Track B: Apple(ADE/Apps and Books/APNs)
- Track C: Network Access(Wi‑Fi/VPN)
- Track D: CEM 자체 및 연동(CEM API keys, 토큰, 외부 커넥터)

이렇게 나누는 이유는 단순합니다. 한 팀이 순차로 처리하면 24시간 안에 끝내기 어렵고, 한 트랙의 실수가 다른 트랙을 블로킹하기 쉽습니다.

### 2) 공통 선행 단계(모든 트랙이 공유하는 준비물)

- 기준 시각 정의: “의심 활동 리뷰 시작점”을 2026-12-24 00:00 UTC 같은 형태로 박아두고(조직 표준), 모든 로그 쿼리/보고서에 동일 기준을 씁니다. Citrix도 2026-12-24 이후 활동 리뷰를 요구합니다.[^1]
- 자산 인벤토리: “CEM이 무엇과 연결되어 있었나” 목록을 CEM 콘솔에서 뽑아냅니다.
  - directory/IdP 연결 설정
  - Apple token/certificate 상태
  - 배포 중인 Wi‑Fi/VPN 프로파일 목록(비밀번호 포함 여부)
  - API 연동 목록
- 증거 보존: 가능하면 CEM audit/export 기능으로 “현재 설정”을 스냅샷으로 보관합니다. 회전이 시작되면 원복 포인트가 사라집니다.

### 3) 회전 대상별 런북 카드(runbook card)

각 자격증명/인증서/토큰을 아래 카드 형식으로 관리하면, 회전 중에 빠지는 항목이 줄어듭니다.

| 필드 | 내용 |
|---|---|
| ID | (예: ID-ENTRA-APP-001) |
| 종류 | password / certificate / token |
| 보관 위치 | CEM / Entra / ABM / PKI / VPN appliance |
| 권한 범위 | Graph scope, directory role, ABM role, VPN admin 등 |
| 회전 방식 | add-new-then-remove-old / replace-only / renew-only |
| 다운타임 | 0 / 예상 X분 / 사용자 개입 필요 |
| 실패 시 비용 | 재등록 필요 여부, 현장 지원 규모 |
| 검증 방법 | 로그, 실제 인증, 디바이스 체크인 |
| 롤백 | 가능한지/불가능한지(대부분 불가능) |
| 담당자 | 실행/검증/승인 |
| 완료 기준 | “old credential이 완전히 무효화되고, 신규로 정상 동작” |

이 카드가 중요한 이유는 “회전 방식”이 다르기 때문입니다.

- Entra app secret은 addPassword 후 removePassword로 무중단 회전이 가능합니다. Microsoft Graph는 `application: addPassword` 및 `application: removePassword` API를 제공합니다.[^12]
- APNs certificate는 사실상 renew-only에 가깝고, 잘못하면 기기 재등록이라는 큰 비용을 유발합니다. 같은 Apple ID로 renew해야 한다는 경고가 Meraki/IBM 문서에 반복됩니다.[^9]
- ADE server token은 “파일 교체”인데, Apple Developer 문서가 말하는 server token 획득 절차 자체가 꽤 길고(키 페어/인증서/암호화 토큰), 운영 실수 포인트가 많습니다.[^11]

### 4) 권고 우선순위(이번 사건에 맞춘 기본 오더)

Citrix 권고 1~7을 그대로 나열하면 실행이 어렵습니다. 기본 오더는 아래가 안전합니다.

1) CEM에 저장된 API key/access token 회전(가능하면 “원천 시스템에서 revoke”까지 같이)
2) AD/Entra 자격증명 reset(특히 LDAP bind/service account)
3) CEM instance 연계 인증서/토큰 중 “운영 실수 위험 낮은 것”부터 회전
4) APNs/ADE/VPP처럼 실수 비용이 큰 항목은 담당자/계정/절차를 먼저 고정하고, 그 다음 회전
5) Wi‑Fi/VPN password는 배포 플랜(오프라인 단말, 적용 유예, 실패 시 백업 SSID 등)을 만든 뒤 변경
6) 2026-12-24 이후 활동 리뷰(이건 사실 1~5와 병렬)

NHS가 24시간 내 회전하라고 못 박은 만큼, 최소한 1)~4)는 24시간 내 “회전 실행+검증 1차 통과”까지 가는 게 목표가 됩니다.[^2]

## Entra ID credential 회전: “MDM 연동 계정”을 service principal로 치환해두는 이유

Citrix는 “Reset the Active Directory and Microsoft Entra ID credentials provisioned to or through CEM”라고 씁니다. LDAP bind 계정까지 구체적으로 적었습니다.[^1]

여기서 실무적으로 갈리는 지점이 하나 있습니다.

- CEM이 Entra에 붙을 때, (1) 사람이 만든 user 계정 비밀번호를 넣어두었나
- 아니면 (2) app registration/service principal 기반으로 client secret/cert를 넣어두었나

(1)번이면 회전 비용은 낮을 수 있지만, 사고 후폭풍은 커집니다. user 비밀번호 변경은 다른 곳에서도 재사용됐을 확률이 있고, MFA/Conditional Access 예외를 줬을 가능성도 있습니다.

(2)번이면 회전 비용은 높을 수 있지만, 런북은 단정해집니다. “이 app registration의 credential만 회전하면 된다”로 귀결되기 때문입니다.

이번 사건처럼 “CEM에 저장된 값은 전부 노출로 간주” 상황에서는, Entra 연동이 user 기반이라면 이 기회에 service principal로 옮기는 게 맞는 경우가 많습니다. (당일에 migration까지 하긴 어렵고, 당일엔 일단 user credential 회전을 하고, 1~2주 내 구조 개선 작업으로 넘기는 식이 현실적입니다.)

### 무중단 회전의 기본 패턴(add-new → deploy → revoke-old)

Microsoft.Identity.Web 문서는 client secret의 한계를 지적하면서도, 운영 관점에서 “복수 credential을 나열해 회전”하는 패턴을 제시합니다.[^10]

MDM 연동이 결국 “client credential”이라면, 회전 패턴은 대체로 같습니다.

1) 신규 secret/cert 추가
2) 연동 시스템(CEM 포함)에 신규 값 반영
3) 기능 검증(토큰 발급/디렉터리 조회)
4) 구 secret/cert revoke(remove)

이 패턴을 자동화할 때 Microsoft Graph API의 `application: addPassword` / `application: removePassword`를 사용합니다.[^12]

### (실행 가능한 예시) Microsoft Graph PowerShell로 app secret 회전

아래 예시는 “MDM 연동용 app registration이 이미 있고, 그 client secret을 회전”하는 상황을 가정합니다. (CEM이 실제로 어떤 방식으로 Entra에 붙는지는 조직별로 다를 수 있으니, 이 코드는 런북에 넣을 수 있는 ‘도구’ 수준으로 봐야 합니다.)

- 의존성
  - PowerShell 7.x
  - Microsoft Graph PowerShell module
- 필요 권한
  - Application.ReadWrite.All 등(조직 정책에 맞춰 최소 권한으로 조정)

```bash
pwsh
```

```powershell
# 설치(최초 1회)
Install-Module Microsoft.Graph -Scope CurrentUser

# 로그인
Connect-MgGraph -Scopes "Application.ReadWrite.All"

# 대상 Application(Object ID)
$appObjectId = "00000000-0000-0000-0000-000000000000"  # 예시

# 1) 새 secret 추가
$newSecret = Add-MgApplicationPassword -ApplicationId $appObjectId -PasswordCredential @{ 
  displayName = "rotated-after-cem-incident" 
}

# secretText는 생성 직후에만 확인 가능
$newSecret.SecretText

# 2) 여기서 CEM(또는 연동 대상)에 새 secret을 반영
# - 이 단계는 제품별로 다르므로 런북 카드에 구체화

# 3) 검증(예: 토큰 발급, 디렉터리 조회 등)
# - 검증 완료 후에만 4)로 진행

# 4) 기존 secret 제거는 removePassword로 수행(필요 시)
# Microsoft Learn: application: removePassword API는 keyId(GUID)가 필요
# https://learn.microsoft.com/graph/api/application-removepassword?view=graph-rest-1.0
# (구 secret의 keyId를 확보한 뒤 호출)
```

`Add-MgApplicationPassword`는 Microsoft Learn에 문서화돼 있고, addPassword 동작을 PowerShell cmdlet로 래핑합니다.[^13]

또한 Graph의 `application: removePassword`는 keyId를 body로 받아 204 No Content를 반환하는 형태입니다.[^14]

이런 도구를 런북에 넣을 때 중요한 건 “코드”가 아니라 “승인/검증 게이트”입니다. 침해 대응 중에는 교체가 빨라지지만, 빨라질수록 잘못된 app에 잘못된 secret을 넣고, 그걸 다시 되돌리며 시간을 씁니다.

## Apple 토큰/인증서: 회전이 아니라 “정확한 갱신”이 핵심인 구간

Citrix 권고 액션에 Apple VPP/DEP token, APNs certificate가 들어 있는 순간, MDM 사고는 Identity 사고이면서 동시에 Apple 운영 사고가 됩니다.[^1]

Apple 쪽 항목은 공통적으로 특징이 있습니다.

- 회전 대상이 “문자열 secret”이 아니라 “파일(token) / 인증서”로 존재합니다.
- 절차 실수(다른 계정으로 renew, 잘못된 token 교체)는 바로 fleet 영향으로 이어집니다.

### APNs certificate: 같은 Apple ID로 ‘Renew’해야 하는 이유

여러 MDM 벤더 문서가 같은 경고를 합니다.

- Meraki 문서는 “It is only possible to renew … using the same Apple ID”를 명시하고, 잘못된 renewal(사실상 새 인증서 생성)에 의해 디바이스가 offline/out of compliance가 될 수 있음을 말합니다.[^9]
- IBM MaaS360 문서는 “같은 Apple ID로 renew하지 않으면 iOS/macOS 디바이스 제어를 잃을 수 있다”고 경고합니다.[^15]

침해 대응 런북 관점에선 이렇게 정리하는 게 맞습니다.

- APNs는 “빨리 바꾸자”가 아니라 “정확히 renew하자”입니다.
- 담당자 계정(어떤 Apple ID가 원래 소유자인지)을 회전 전에 확정해야 합니다.
- APNs를 새로 만드는 선택지는 “재등록 비용”을 받아들일 때만 열어야 합니다.

### ADE(DEP) server token: token 파일 교체는 가능하지만, 키 관리가 런북의 본체

Apple Developer 문서는 Automated Device Enrollment이 server token을 사용한다고 설명하고, token 획득을 위해 키 페어 생성/인증서 업로드/S/MIME token 다운로드/복호화/업로드 절차를 제시합니다.[^11]

이 절차를 런북 언어로 바꾸면 다음이 됩니다.

- “token을 갱신한다”는 말은 실제론
  - (a) ABM/ASM에서 token 파일을 새로 받아오고
  - (b) MDM(CEM)에 업로드하고
  - (c) device enrollment sync가 정상 동작하는지 확인하는 작업입니다.
- 그리고 더 중요한 건 **private key를 잃으면 끝난다**는 점입니다. Apple 문서에서 S/MIME token을 MDM이 자동 복호화하려면 private key를 가지고 있어야 한다고 했습니다.[^11]

침해 대응에서의 딜레마는 이것입니다.

- token이 노출됐을 가능성 때문에 갱신해야 하는데,
- 갱신 작업은 “ABM 권한/계정/키/MDM 업로드/동기화”를 요구하고,
- 이 과정에서 실수가 나오면 enrollment 파이프라인이 막힙니다.

그래서 Apple 트랙은 “회전”보다는 “담당자 고정 → 계정 접근 확인 → 절차 리허설(가능하면 테스트 테넌트) → 실행” 순서가 안전합니다.

### Apps and Books(VPP) token: MDM이 가진 건 결국 Apple Business Manager 연결 권한

Microsoft Intune 문서이긴 하지만, 운영 현실을 잘 드러내는 문장이 있습니다. VPP token(location token)을 renew해야 하는 조건으로 “Managed Apple ID 계정 변경(도메인 변경, 비밀번호 변경/만료, 계정 비활성화)” 등을 언급합니다. 즉 토큰은 ‘계정 상태’에 종속돼 있습니다.[^16]

CEM도 결국 같은 문제를 갖습니다.

- 토큰은 파일이고, 토큰을 만든 ABM 계정/역할이 중요합니다.
- 침해 대응에서 토큰을 교체하려면, ABM 계정 접근(권한)부터 점검해야 합니다.

## Wi‑Fi/VPN 정책 비밀번호: 회전의 끝은 결국 “단말 적용률”이다

Citrix 권고 액션 4번이 “Change the passwords set in device policies, such as Wi‑Fi and VPN passwords”입니다.[^1]

이 항목은 흔히 과소평가됩니다. 이유는 보안팀 시각에서는 “비밀번호 바꾸면 끝”으로 보이기 쉽기 때문입니다.

하지만 fleet 운영 시각에서 Wi‑Fi/VPN password 변경은 다음을 의미합니다.

- 변경 자체보다 “언제 단말이 새 프로파일을 받느냐”가 더 중요합니다.
- 오프라인 단말/장기 미접속 단말은 구 비밀번호를 계속 들고 있고, 그 상태로 현장 출근/출장을 맞으면 지원 이슈가 됩니다.
- VPN은 더 까다롭습니다. Wi‑Fi는 대체 SSID를 열어 임시 회복 경로를 만들 수 있지만, VPN은 원격근무자에게 사실상 생명줄입니다.

그래서 런북 카드에 최소한 다음이 들어가야 합니다.

- 적용 유예 기간(예: 4시간, 24시간)
- 이중화 정책(새 PSK를 가진 프로파일과 기존 프로파일을 일정 시간 공존시키는지)
- 단말 적용률 모니터링 지표(CEM에서 프로파일 버전/적용 상태를 볼 수 있는지)
- 지원 프로세스(원격으로 복구 가능한지, 현장 방문이 필요한지)

여기까지가 “회전”이고, 그 다음이 “검증”입니다.

- 구 비밀번호가 더 이상 인증되지 않는지(인증 서버/게이트웨이 로그)
- 새 비밀번호로 정상 인증되는지
- 오프라인 단말이 온라인이 됐을 때 자동 회복되는지

이 검증이 없으면, 비밀번호를 바꾸고도 공격자는 구 비밀번호로 한동안 계속 들어옵니다. 반대로 비밀번호를 너무 빨리 끊으면 사용자 업무가 멈춥니다. 런북은 이 간극을 관리하는 문서입니다.

## 온프렘 XenMobile Server: cloud 침해와 분리해서 패치 런북을 끝낸다

Citrix는 cloud incident 공지에서 “온프렘 XenMobile Server는 이번 데이터 인시던트에 포함되지 않았다”고 말하면서도, CTX697472 패치 설치를 강하게 권고합니다.[^1]

CTX697472의 핵심 문장은 3개입니다.

- unmitigated XenMobile Server에서 exploitation이 관측됐다
- 고정 버전(10.15 RP15, 10.16 RP10)을 제시한다
- NetScaler WAF signature 업데이트 언급이 있다[^3]

여기서 운영적으로 중요한 포인트는 “cloud breach 대응”과 “온프렘 패치 대응”을 한 문서로 뭉개지 않는 겁니다.

- cloud 고객은 패치가 아니라 secret rotation이 메인입니다(CTX697472도 cloud는 CVE remediation 액션 불필요라고 적음).[^3]
- 온프렘은 반대로 패치/격리/포렌식이 메인입니다.

두 작업을 하나의 워룸에서 다루면, 항상 패치가 우선순위를 잡아먹고 회전/검증이 밀리거나, 반대로 회전에 몰입하다 패치 타이밍을 놓칩니다. 트랙 분리로 끝내는 게 맞습니다.

## 반론과 회의론: “암호화돼 있었다면 괜찮은 거 아닌가”에 대한 답

이번 사건에서 Citrix가 한 가장 중요한 문장은 이것입니다.

- “We are treating every credential and key stored in the service for an affected customer as exposed, including values that were encrypted.”[^1]

현장에서는 늘 같은 회의론이 나옵니다.

1) “암호화돼 있었으면 공격자가 못 읽었을 텐데, 왜 다 돌리나?”
2) “Citrix가 재빌드했고 Citrix-managed secret도 돌렸는데, 왜 내가 더 하냐?”

둘 다 반은 맞고, 반은 틀립니다.

- 암호화는 ‘평상시’엔 강력한 통제입니다.
- 그런데 ‘침해 후’에는 암호화가 “노출 불가능”을 의미하지 않습니다.
  - 애플리케이션이 런타임에 복호화해야 하면, 공격자가 애플리케이션/환경을 장악했을 때 복호화 경로에 접근할 수 있습니다.
  - 백업/DB/설정 덤프가 유출된 경우, 키 관리 방식(테넌트별 키 분리, HSM, KMS 경계)에 따라 위험이 크게 달라집니다.

결국 고객 입장에서의 질문은 “암호화돼 있었나?”가 아니라 “회전하지 않았을 때 최악 시나리오를 감당할 수 있나?”입니다.

Citrix가 cloud breach 공지에서 customer action으로 directory credential reset, Wi‑Fi/VPN password 변경까지 포함시킨 이유가 여기 있습니다. 그 항목들이 단순히 “CEM 로그인 비밀번호” 수준이었다면 목록에 들어가지 않습니다.[^1]

## 앞으로 지켜볼 것: IoC보다 더 중요한 건 “회전 후 관측 가능성”이다

이번 타입의 사건에서 사람들이 찾는 건 보통 IoC(공격자 IP, 해시 등)입니다. 그런데 MDM/EMM 침해의 후폭풍은 IoC로만 잡히지 않습니다.

Citrix는 공지를 업데이트하겠다고만 말했고, 특정 위협 행위자 attribution도 없다고 했습니다.[^1]

따라서 조직이 당장 가져야 할 관측 포인트는 다음입니다.

- 회전한 identity의 sign-in/audit 로그에서 2026-12-24 이후 이상 징후가 있었는지
- 회전 전/후로 CEM이 수행한 “디바이스 등록/프로파일 배포/정책 변경”에서 낯선 변화가 있었는지
- Wi‑Fi/VPN password 변경 후 인증 실패가 급증하는지(정상 실패/공격 실패 구분)
- Apple 토큰/APNs 갱신 후 단말 체크인 비율이 떨어지는지(갱신 실수 조기 탐지)

IoC는 시간이 지나면 무력해지지만, 이 관측 포인트는 회전 품질을 직접적으로 말해줍니다. 런북이 필요한 이유도 결국 관측 가능성을 확보하기 위해서입니다.

## 오늘(2026-12-31 KST) 기준 실행 체크리스트

상황을 오늘 날짜로 고정해 적어두면, “언제까지 무엇을 했어야 하는가”가 덜 흐려집니다.

- 2026-12-24: CEM cloud production environment 무단 접근 및 고객 데이터 복사 발생( Citrix 공지 기준)[^1]
- 2026-12-28: CTX697472 최초 게시(온프렘 XenMobile Server 패치/영향/관측 exploitation 언급)[^3]
- 2026-12-29: BleepingComputer가 Citrix 권고(회전, 인증서 갱신, AD/Entra reset 등)를 재정리하며 보도[^17]
- 2026-12-30: NHS England가 CC-4932로 High 경보 및 24시간 내 회전 권고[^2]
- 2026-12-31 KST(오늘): 회전이 완료되지 않았다면 이미 늦은 편이며, “완료”의 정의를 회전+검증으로 재정의해야 합니다.

체크리스트는 아래 순서가 현실적입니다.

1) Citrix 공지의 Recommended Customer Actions 7개를 ‘내 조직 항목’으로 풀어쓴 목록을 만든다. (추상 항목 금지)
2) Entra/AD 연동 항목부터 회전한다. 특히 LDAP bind/service account를 분리해 회전 범위를 좁힌다.
3) CEM에 저장된 API key/access token을 원천 시스템에서 revoke 가능한지 확인하고, 가능한 것은 revoke를 우선한다.
4) APNs/ADE/VPP는 담당 Apple 계정 접근권을 확정하고, renew/download 절차를 실수 없이 수행한다. APNs는 같은 Apple ID로 renew해야 한다는 전제를 런북 첫 줄에 박는다.[^9]
5) Wi‑Fi/VPN password 변경은 “적용률 모니터링”과 “지원 플로우”를 함께 배포한다.
6) 2026-12-24 이후 기간을 대상으로, 회전한 identity/토큰이 실제로 악용됐는지 로그를 리뷰한다.
7) 온프렘 XenMobile Server가 있다면 CTX697472 고정 버전 적용 여부를 즉시 확인하고, 미적용이면 패치/격리 우선순위를 올린다.[^3]

런북 문서화 방식은 예전에 쓴 [Django 보안 릴리스 배포 런북](https://daewooki.github.io/posts/django-security-release-deployment-runbook/)에서 썼던 것처럼 “패치/회전 작업”과 “정합성 검증 작업”을 분리해 체크리스트를 두 줄로 쓰는 게 효과가 좋았습니다. 이번 건은 여기에 더해 “재발급 비용(재등록/재배포)”까지 문서에 포함시키지 않으면, 회전이 완료돼도 운영이 무너집니다.

MDM/EMM은 엔드포인트 관리 도구가 아니라 비밀을 들고 다니는 인증 인프라의 중계 계층이고, 그 계층이 침해되면 회전의 단위는 secret 문자열이 아니라 조직 운영 단위로 커집니다.

## 참고 자료

- [Notice of Security Incident: Citrix Endpoint Management Cloud Service](https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/)
- [Citrix Security Advisory for Impact of CVE-2026-90436 on Citrix Endpoint Management - XenMobile Server (CTX697472)](https://support.citrix.com/external/article/CTX697472)
- [Compromise of Citrix Endpoint Management (CEM) Cloud Service (CC-4932)](https://digital.nhs.uk/cyber-alerts/2026/cc-4932/cc-4932)
- [Citrix discloses breach, urges customers to rotate credentials](https://www.bleepingcomputer.com/news/security/citrix-urges-customers-to-rotate-api-keys-access-tokens-after-cloud-breach/)
- [CVE-2026-90436 (Red Hat Customer Portal)](https://access.redhat.com/security/cve/cve-2026-90436)
- [Prevent arbitrary class instantiation from SOAP fault exceptionName (Apache Axis1 patch commit)](https://github.com/apache/axis-axis1-java/commit/41f3b4e8d04e310ca81f86b92630ab2c11d608bd)
- [Apache Axis – About](https://axis.apache.org/axis/java/index.html)
- [Migrating from Apache Axis 1.x to Axis2](https://axis.apache.org/axis2/java/core/docs/migration.html)
- [Authenticating for Automated Device Enrollment (Apple Developer Documentation)](https://developer.apple.com/documentation/devicemanagement/authenticating-for-automated-device-enrollment)
- [Manage Apple Volume-Purchased Apps (Apple VPP tokens) - Microsoft Intune](https://learn.microsoft.com/en-us/intune/app-management/deployment/manage-vpp-apple)
- [Use client secrets with Microsoft.Identity.Web](https://learn.microsoft.com/en-us/entra/msidweb/authentication/client-secrets)
- [application: addPassword - Microsoft Graph v1.0](https://learn.microsoft.com/en-us/graph/api/application-addpassword)
- [application: removePassword - Microsoft Graph v1.0](https://learn.microsoft.com/graph/api/application-removepassword?view=graph-rest-1.0)
- [Add-MgApplicationPassword (Microsoft Graph PowerShell)](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.applications/add-mgapplicationpassword)
- [Apple MDM Push Certificate (APNS) (Cisco Meraki Documentation)](https://documentation.meraki.com/Platform_Management/SM_-_Endpoint_Management/Install_and_Get_Started/Device_Enrollment/Apple_MDM_Push_Certificate_%28APNS%29)
- [Renewing the APNs certificate (IBM MaaS360)](https://www.ibm.com/docs/en/maas360?topic=SS8H2S%2Fcom.ibm.mc.doc%2Fpag_source%2Ftasks%2Fpag_getstart_renew_apns_cert.htm)

[^1]: <https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/>
[^2]: <https://digital.nhs.uk/cyber-alerts/2026/cc-4932/cc-4932>
[^3]: <https://support.citrix.com/external/article/CTX697472>
[^4]: <https://access.redhat.com/security/cve/cve-2026-90436>
[^5]: <https://github.com/apache/axis-axis1-java/commit/41f3b4e8d04e310ca81f86b92630ab2c11d608bd>
[^6]: <https://apache.org/foundation/board/minutes/Axis.html>
[^7]: <https://axis.apache.org/axis/java/index.html>
[^8]: <https://axis.apache.org/axis2/java/core/docs/migration.html>
[^9]: <https://documentation.meraki.com/Platform_Management/SM_-_Endpoint_Management/Install_and_Get_Started/Device_Enrollment/Apple_MDM_Push_Certificate_%28APNS%29>
[^10]: <https://learn.microsoft.com/en-us/entra/msidweb/authentication/client-secrets>
[^11]: <https://developer.apple.com/documentation/devicemanagement/authenticating-for-automated-device-enrollment?changes=latest_ma__3___2&language=objc>
[^12]: <https://learn.microsoft.com/en-us/graph/api/application-addpassword>
[^13]: <https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.applications/add-mgapplicationpassword?view=graph-powershell-1.0>
[^14]: <https://learn.microsoft.com/graph/api/application-removepassword?view=graph-rest-1.0>
[^15]: <https://www.ibm.com/docs/en/maas360?topic=SS8H2S%2Fcom.ibm.mc.doc%2Fpag_source%2Ftasks%2Fpag_getstart_renew_apns_cert.htm>
[^16]: <https://learn.microsoft.com/en-us/intune/app-management/deployment/manage-vpp-apple>
[^17]: <https://www.bleepingcomputer.com/news/security/citrix-urges-customers-to-rotate-api-keys-access-tokens-after-cloud-breach/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
