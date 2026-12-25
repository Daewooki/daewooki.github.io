---
title: "Confluent Cloud sign-up 장애가 보여준 온보딩 control plane의 실제 가용성"
description: "데이터 plane은 정상인데 신규 가입이 막히면 PoC·세일즈·IaC 자동화가 어떻게 깨지는지 SRE 관점에서 해부합니다."
date: 2026-12-25 11:36:04 +0900
categories: ["News", "Data"]
tags: ["confluent-cloud", "incident-analysis", "control-plane", "onboarding", "terraform", "sre"]
render_with_liquid: false
---

상태페이지에 찍힌 문장 하나가 플랫폼 도입의 리드타임을 멈춰 세울 때가 있습니다. 2026년 12월 22~24일(UTC) 동안 Confluent Cloud는 “New Confluent Cloud account sign-ups temporarily unavailable” 상태를 공지했고, 동일한 메시지로 업데이트가 이어졌습니다. 공지에는 “Existing organizations, clusters, and workloads are unaffected”가 반복됐습니다.[^1]

운영자 입장에서는 이 문장이 충분하지 않습니다. 데이터 plane이 살아 있는 것과, 고객이 플랫폼을 도입·확장할 수 있는 것은 다른 문제입니다. 특히 B2B SaaS에서는 신규 가입(sign-up)·결제·조직(organization) 생성 같은 온보딩 control plane이 죽는 순간, PoC가 끊기고 세일즈 파이프라인이 밀리며, Terraform/SCIM 같은 자동화 경로가 즉시 실패 모드로 들어갑니다.

## 사건 타임라인: UTC와 KST를 같이 봐야 하는 이유
Confluent Cloud 상태페이지에 표시된 업데이트 타임라인은 다음과 같습니다. (질문에서 “오늘”이 2026-12-25 KST이므로, KST 변환을 함께 적었습니다.)[^1]

| 상태페이지 이벤트 | UTC 시각 | KST 시각(UTC+9) | 의미 |
|---|---:|---:|---|
| Identified | 2026-12-22 00:26 | 2026-12-22 09:26 | 신규 가입 불가 공지 시작 |
| Update | 2026-12-22 23:40 | 2026-12-23 08:40 | 동일 메시지로 상태 유지 |
| Update | 2026-12-23 16:32 | 2026-12-24 01:32 | 동일 메시지로 상태 유지 |
| Update | 2026-12-23 21:11 | 2026-12-24 06:11 | 동일 메시지로 상태 유지 |
| Update | 2026-12-24 09:07 | 2026-12-24 18:07 | 동일 메시지로 상태 유지 |
| Update | 2026-12-24 21:03 | 2026-12-25 06:03 | 동일 메시지로 상태 유지 |

상태페이지의 “Past Incidents” 영역에는 12월 24일(UTC)에 “Unresolved incident”로 표시되어 있고, 12월 25일(UTC)은 “No incidents reported today.”로 보입니다. 이 조합은 “12/25 00:00 UTC가 지난 뒤 새 사건은 없지만, 기존 사건이 12/24 날짜로 열린 채 이어지고 있다”는 흔한 Statuspage 표시 패턴에 가깝습니다.[^1]

여기서 중요한 점은, 한국 시간 12월 25일 아침(예: 06:03 KST)에 업데이트가 있었고, 같은 날(12/25 KST) 업무를 시작한 팀에게는 이 이슈가 “오늘의 이슈”로 바로 체감된다는 것입니다. 온보딩·도입 업무는 대체로 근무시간에 진행되기 때문에, UTC만 보면 실제 체감 영향과 보고 타이밍이 어긋납니다.

## “기존 워크로드 무영향”이 사실이어도, 운영 리스크는 남습니다
상태페이지 문구 자체는 (문장 그대로만 보면) 두 가지를 말합니다.

1) 신규 가입이 불가하다.
2) 기존 조직/클러스터/워크로드는 정상 동작한다.

이 둘은 동시에 참일 수 있습니다. 문제는 많은 조직에서 **프로덕션 안정성**을 “현재 트래픽이 잘 흐르는가”로만 정의하는 습관입니다. 데이터 플랫폼에서는 특히 그 습관이 위험합니다. 프로덕션이란 “현재의 데이터 흐름”뿐 아니라 “데이터 흐름을 바꿀 수 있는 능력”까지 포함합니다.

- 신규 조직을 만들 수 없다 → 신규 사업부 PoC, 신규 고객 테넌트 분리, 신규 리전 분산 같은 변화가 멈춥니다.
- 결제가 막힌다 → 엔터프라이즈 플랜 전환, 크레딧 충전, 한도 상향 같은 상업적 스위치가 멈춥니다.
- IAM/조직 생성이 막힌다 → SSO/SCIM/role binding의 부트스트랩이 막히고, 자동화는 “권한이 없어서 실패”가 아니라 “조직이 존재하지 않아서 실패”로 바뀝니다.

이건 단순히 “매출/세일즈 문제”로 축소되지 않습니다. SRE 관점에서는 (a) 변경 실패로 인한 릴리즈 지연, (b) 임시 우회 운영으로 인한 보안/감사 품질 저하, (c) IaC 파이프라인이 실패하면서 CI/CD 신뢰성이 떨어지는 문제로 곧장 연결됩니다.

## control plane과 data plane은 분리돼도, 고객의 여정은 분리되지 않습니다
Confluent Cloud는 control plane과 data plane을 구분하는 아키텍처를 강하게 가져갑니다. Confluent Cloud의 resilience 문서에서는 control plane과 data plane 간 통신을 위해 “mothership Kafka”를 사용하고, Postgres의 변경을 Debezium으로 캡처해 mothership으로 보내며, 그 이벤트를 바탕으로 data plane의 마이크로서비스가 상태를 관리하는 흐름을 설명합니다.[^2]

이 문서가 말해주는 핵심은, control plane이 단순한 “관리 UI”가 아니라는 점입니다.

- control plane은 “상태의 진실(source of truth)”에 가깝습니다(조직/계정/권한/프로비저닝/정책).
- data plane은 “데이터 전송과 처리”에 최적화된 실행 영역입니다(Kafka broker, storage, networking, compute).

그리고 Confluent Cloud 계정 생성 문서에는 더 노골적인 문장이 있습니다. “Creating your account also creates your organization”이라고 적혀 있고, 최초 사용자는 OrganizationAdmin 권한을 자동으로 받는다고 명시합니다.[^3]

즉, sign-up이 막히면 “로그인만 안 되는 것”이 아니라 “조직 자체가 만들어지지 않는 것”입니다. 또 multiple organizations 문서에서는 조직 생성이 sign-up 페이지를 통해서만 가능하다고 적어, 조직 생성 경로가 사실상 온보딩 control plane에 강하게 고정되어 있음을 드러냅니다.[^4]

이 지점이 이번 사건의 교훈과 직결됩니다.

- data plane이 멀쩡해도, 조직이 새로 만들어지지 않으면 고객 입장에서는 플랫폼 도입이 불가능합니다.
- “control plane과 data plane 분리”는 장애 격리를 돕지만, 고객의 end-to-end 여정까지 자동으로 격리해주지는 않습니다.

내가 예전에 control/data plane 분리 패턴을 AI 앱 아키텍처에서 다룰 때도, 분리는 운영을 쉽게 만들지만 “분리된 plane 사이를 잇는 여정”의 SLO를 별도로 정의하지 않으면 장애가 다른 형태로 나타난다고 정리한 적이 있습니다. (내용 반복은 피하되 맥락상 링크만 남깁니다.) [서버리스 챗봇은 끝났다: Stateful Agent + Control/Data Plane 분리로 가는 패턴 지도](https://daewooki.github.io/posts/2026-7-stateful-agent-controldata-plane--1/)

## B2B 도입·PoC·세일즈 파이프라인에 생기는 1차/2차 피해
신규 가입 장애가 “신규 고객만 손해”로 끝나는 경우는 드뭅니다. 특히 다음 케이스에서 2차 피해가 빠르게 번집니다.

### 1) PoC가 자동화된 조직일수록 더 크게 다칩니다
요즘 PoC는 문서와 샘플만 주고 끝내지 않습니다. 고객사 네트워크(VPC peering/PrivateLink), RBAC, audit log, connector, Flink/ksqlDB 같은 주변 서비스를 함께 엮어야 PoC가 설득력을 가집니다.

Confluent는 Terraform provider를 공식적으로 권장하고, 환경(environment), Kafka cluster, 토픽, ACL/RBAC, 네트워킹까지 Terraform으로 관리할 수 있다고 문서에서 말합니다.[^5]

문제는 Terraform이 “새 조직을 만들기 위한 도구”가 아니라는 점입니다. Terraform provider는 Confluent Cloud API key 기반으로 작동하고, 그 API key는 이미 존재하는 조직의 보안 경계 안에서 발급됩니다. 결국 PoC 자동화의 맨 앞단에는 항상 “조직 생성/최초 관리자 확보/초기 결제·플랜 선택” 같은 사람이 개입하는 단계가 남습니다.

이 단계가 sign-up에 강하게 묶여 있는데 sign-up이 죽으면, 뒤에 있는 IaC 자동화는 아무리 완벽해도 출발하지 못합니다.

### 2) 기존 고객도 “새 조직 필요” 패턴에서 막힙니다
Confluent Cloud는 여러 조직을 운용하는 패턴을 지원하지만, 리소스는 조직 간 이동이 불가능하다고 제한사항에 명시합니다.[^4]

그래서 현실에서는 다음 같은 요구가 자주 나옵니다.

- 운영 조직과 개발 조직을 분리하고 싶다(보안/비용/감사 분리).
- 계열사나 사업부 분리 회계 때문에 조직 단위로 쪼개야 한다.
- 고객 데이터 격리를 “클러스터”가 아니라 “조직”으로 하고 싶다.

이런 요구는 “기존 워크로드”와 무관하게, sign-up/조직 생성이 막히는 순간 멈춥니다. 세일즈 파이프라인에서 계약은 이미 끝났는데, 실제 딜리버리가 막히는 형태가 됩니다.

### 3) “전환”이 멈추면 운영의 부채가 쌓입니다
신규 도입뿐 아니라, 무료 트라이얼에서 유료로 넘어가는 전환, 플랜 업그레이드, support plan 변경 같은 상업적 변경이 control plane에 포함되는 경우가 많습니다.

상태페이지 문구에는 결제/플랜 영향이 명시되어 있지 않아서 단정할 수는 없지만, 온보딩 control plane 장애는 보통 계정·조직·청구 시스템 계열과 얽힐 가능성이 큽니다. 원인이 무엇이든 “신규 가입이 막힌다”는 현상만으로도, 도입과 확장 자동화의 실패 모드를 점검할 충분한 근거가 됩니다.

## Terraform/SCIM 관점에서 보는 “온보딩 장애”의 실패 모드
이번 사건을 계기로 내가 다시 정리하게 된 포인트는 “온보딩은 한 번만 일어나는 이벤트가 아니라, 반복되는 운영 기능”이라는 점입니다. 특히 Terraform과 SCIM이 들어오면, 온보딩이 재현 가능한 프로세스로 바뀌고, 따라서 장애도 재현 가능하게 터집니다.

### 1) Bootstrap credential이 단일 장애점이 되는 순간
Terraform provider 문서는 API key 기반 설정으로 시작하는 예시를 제공합니다.[^5]

하지만 API key를 만들려면:

- 조직이 존재해야 하고[^3]
- 최소 한 명의 관리자(예: OrganizationAdmin)가 있어야 하며[^3]
- 그 관리자가 콘솔/CLI/API로 key를 발급해야 합니다[^6]

여기서 조직 생성이 sign-up에 묶여 있으니[^4], sign-up 장애는 “Terraform이 실패했다”가 아니라 “Terraform이 시작할 수 없다”로 나타납니다.

실무에서는 이게 가장 치명적입니다. 파이프라인은 준비됐고, 고객사 네트워크도 열었고, PoC 킥오프 날짜도 잡았는데, 최초 조직이 안 만들어져서 모든 자동화가 대기 상태가 됩니다.

### 2) SCIM/SSO 도입 조직은 “사람 초대”라는 우회로가 막힐 수 있습니다
SCIM 문서에는 중요한 제약이 있습니다. SCIM이 켜지면 SSO 사용자 계정 관리는 SCIM이 우선하며, Confluent Cloud에서 더 이상 SSO 사용자를 invite할 수 없고, IdP를 통해 새 사용자를 프로비저닝해야 한다고 명시합니다.[^7]

또 SCIM 활성화와 토큰 관리는 OrganizationAdmin만 가능하다고 되어 있습니다.[^7]

이 조합은 다음의 “온보딩 런북”을 강제합니다.

1) 조직이 생성된다.[^3]
2) 최초 OrganizationAdmin이 SSO를 설정한다.[^4]
3) SCIM을 켜고 토큰을 만든다.[^7]
4) IdP 쪽에서 그룹/유저를 밀어 넣는다.

sign-up 장애로 1)이 안 되면 2)~4)는 아무 의미가 없습니다. 더 나쁜 경우는 “조직은 있으나, 신규 테넌트를 추가로 만들 수 없어 분리 전략 자체가 막힌다”입니다.

### 3) 재시도(retry) 전략이 독이 되는 구간이 존재합니다
data plane 장애라면 클라이언트 재시도(backoff)로 상당 부분을 흡수할 수 있습니다. Confluent 문서도 데이터 내구성과 failover를 강조하며, multi-zone에서 replication factor, ISR 요구, RTO를 설명합니다.[^2]

반면 온보딩 control plane은 특성이 다릅니다.

- sign-up은 “생성(create)” 호출이어서 멱등성(idempotency)을 보장하기 어렵습니다.
- 이메일 인증, 약관 동의, 결제 인증 같은 휴먼/외부 시스템이 끼면 재시도는 중복 레코드/중복 청구/락 경합을 유발할 수 있습니다.
- 조직 생성이 실패한 시점에 “조직이 부분 생성(partial)됐는지” 판단하기 어렵습니다.

그래서 이 영역에서는 “무조건 재시도”가 아니라 “재시도 전에 상태 확인”이 필요합니다. 그런데 상태 확인 역시 control plane API 의존성이어서 같이 죽을 수 있습니다. 결국 운영자는 재시도 정책을 호출 단위로 다르게 가져가야 합니다.

## SRE 관점: 온보딩 control plane을 별도 Tier로 취급해야 합니다
이번 사건에서 내가 가장 불편하게 느낀 부분은, 상태페이지 문구가 “기존 워크로드 무영향”으로만 안정감을 전달하려는 톤이라는 점입니다. 기존 트래픽 보호는 물론 중요합니다. 다만 B2B SaaS에서 신규 가입/조직 생성은 수익과 도입 리드타임의 임계 경로이고, 동시에 보안 경계의 시작점입니다.

SRE 관점에서 이건 사실상 별도의 제품입니다.

- Availability target도 달라야 합니다. data plane은 초당 수만~수십만 요청이지만, sign-up은 요청량이 적어도 “성공률=거의 100%”를 요구받습니다.
- Observability도 달라야 합니다. Kafka produce/consume latency를 아무리 잘 봐도, sign-up funnel은 보이지 않습니다.
- Incident classification도 달라야 합니다. “Partial Outage”가 맞더라도 고객 영향은 “온보딩 완전 불가”라서 체감 severity가 더 큽니다.

Confluent의 status page가 Atlassian Statuspage 기반이라는 점은 페이지에 명시적으로 드러납니다(구독/Slack/webhook 안내와 Statuspage 약관 링크가 함께 보임).[^1] 이 말은 곧, SRE 팀이 vendor status를 기계적으로 받아들이기 좋은 형태로 데이터가 공개된다는 뜻이기도 합니다.

### Synthetic transaction을 “sign-up까지” 가져가기는 어렵지만, “sign-up 불가 상태 감지”는 가능합니다
실제로 sign-up 플로우는 reCAPTCHA, 이메일 인증, 결제 인증이 엮이기 때문에 완전한 synthetic sign-up은 과합니다. 대신 나는 보통 다음 수준에서 멈춥니다.

- 상태페이지의 incident 제목/본문에서 키워드를 감지해 “온보딩이 막힌다”는 시그널을 파이프라인에 전달
- IaC 파이프라인에서 “조직 생성/계정 생성이 선행 조건”인 job을 빠르게 실패시켜 사람의 확인을 유도(무한 재시도 방지)

아래 코드는 status.confluent.cloud HTML을 직접 긁어 최신 incident 블록을 파싱하는 형태입니다. JSON API가 존재하더라도(문서상 존재) 네트워크 정책이나 도구 제약으로 막힐 수 있기 때문에, HTML 스크레이핑을 fallback으로 두는 쪽이 운영 실전에서는 더 튼튼합니다.

#### 실행 가능한 예시: status page에서 sign-up incident 감지
- Python 3.12 기준
- 의존성: `requests==2.32.*`, `beautifulsoup4==4.12.*`

```bash
python -m venv .venv
source .venv/bin/activate
pip install "requests>=2.32,<2.33" "beautifulsoup4>=4.12,<4.13"

python confluent_status_signup_guard.py
```

```python
# confluent_status_signup_guard.py
# 목적: Confluent Cloud status page에서 'sign-ups temporarily unavailable' incident를 감지해
#       CI/CD 파이프라인의 온보딩/프로비저닝 작업을 빠르게 중단시키기

from __future__ import annotations

import sys
from dataclasses import dataclass

import requests
from bs4 import BeautifulSoup

STATUS_URL = "https://status.confluent.cloud/"
KEYWORDS = [
    "sign-ups temporarily unavailable",
    "account sign-ups",
]

@dataclass
class Incident:
    title: str
    updates: list[str]

def fetch_html(url: str) -> str:
    resp = requests.get(url, timeout=10)
    resp.raise_for_status()
    return resp.text

def parse_incidents(html: str) -> list[Incident]:
    soup = BeautifulSoup(html, "html.parser")

    # Statuspage의 마크업은 변동될 수 있으므로, 안정적인 선택자를 고집하지 않고
    # 페이지 텍스트 구조를 기반으로 최대한 보수적으로 파싱합니다.
    incidents: list[Incident] = []

    # incident 제목은 보통 h* 태그/링크로 노출됩니다.
    # 여기서는 'New Confluent Cloud account sign-ups temporarily unavailable' 같은 텍스트가
    # 페이지에 존재하는지를 먼저 보고, 주변 텍스트를 긁는 방식으로 갑니다.
    page_text = soup.get_text("\n", strip=True)

    # 빠른 탐지용: 키워드가 없으면 종료
    if not any(k.lower() in page_text.lower() for k in KEYWORDS):
        return []

    # 상세 추출(간단 버전): 제목 후보를 찾아 그 라인 주변을 수집
    # 완벽한 구조 파싱이 목적이 아니라, '지금 온보딩이 막혔다'는 신호가 목적입니다.
    lines = [ln.strip() for ln in page_text.split("\n") if ln.strip()]

    # 제목 후보
    for i, ln in enumerate(lines):
        if "sign-ups" in ln.lower() and "unavailable" in ln.lower():
            title = ln
            # 뒤 몇 줄이 보통 업데이트 문구/타임스탬프이므로 적당히 수집
            tail = lines[i + 1 : i + 15]
            incidents.append(Incident(title=title, updates=tail))
            break

    return incidents

def main() -> int:
    html = fetch_html(STATUS_URL)
    incidents = parse_incidents(html)

    if not incidents:
        print("OK: no sign-up incident found on Confluent Cloud status page")
        return 0

    inc = incidents[0]
    print("BLOCK: sign-up related incident found")
    print(f"title: {inc.title}")
    print("updates:")
    for u in inc.updates:
        print(f"  - {u}")

    # CI에서는 exit code로 job을 fail 처리
    return 2

if __name__ == "__main__":
    raise SystemExit(main())
```

2026-12-25 KST 시점(상태페이지에 2026-12-24 21:03 UTC 업데이트가 보이는 상태)이라면 출력은 대략 이런 형태가 됩니다. 상태페이지 문구가 반복 업데이트라 업데이트 내용은 큰 변화가 없을 수 있습니다.[^1]

```text
BLOCK: sign-up related incident found
title: New Confluent Cloud account sign-ups temporarily unavailable
updates:
  - Update - New Confluent Cloud account sign-ups are temporarily unavailable. Existing organizations, clusters, and workloads are unaffected and continue to operate normally.
  - Dec `24`, `2026` - `21:03` UTC
  - Update - New Confluent Cloud account sign-ups are temporarily unavailable. Existing organizations, clusters, and workloads are unaffected and continue to operate normally.
  - Dec `24`, `2026` - `09:07` UTC
  - ...
```

이 스크립트를 “신규 테넌트 생성/PoC 프로비저닝” 파이프라인의 가장 앞단에 붙이면, 장애 기간 동안 불필요한 Terraform apply 재시도와 사람의 시간을 줄일 수 있습니다.

## 반론과 회의론: sign-up은 낮은 QPS인데 왜 이렇게까지 보나
온보딩 장애를 과대평가하지 말자는 의견도 충분히 이해합니다.

- “신규 가입은 자주 하지 않는다.”
- “기존 고객이 대부분이라면 영향이 제한적이다.”
- “상태페이지에 기존 워크로드 무영향이라고 했다.”[^1]

하지만 B2B 환경에서는 sign-up QPS가 낮다는 이유로 중요도가 낮아지지 않습니다. 오히려 반대입니다.

- QPS가 낮다는 것은 대개 “부하로 인한 장애”가 아니라 “의존성/데이터 정합성/권한 체계” 쪽에서 장애가 났을 확률이 높다는 뜻이고, 그 유형의 장애는 복구 시간이 길어질 때가 많습니다.
- 도입/확장 시점은 대체로 외부 일정(고객 킥오프, 계약일, 분기 마감, 규제 감사)에 맞춰져 있어, 단 몇 시간의 블로킹도 파급이 큽니다.
- IaC/SCIM/SSO가 들어간 조직은 “사람이 콘솔로 뚝딱 만들면 되지”가 성립하지 않습니다. 통제와 감사가 강화될수록 우회가 어렵습니다.[^7]

결국 온보딩 control plane은 “낮은 부하의 웹 폼”이 아니라 “계정/조직/권한/청구/컴플라이언스의 합성 시스템”입니다. 낮은 트래픽은 단지 모니터링을 소홀히 만드는 함정일 뿐입니다.

## 앞으로 지켜볼 것: RCA보다 먼저 봐야 하는 신호
이번 사건은 상태페이지상 원인(RCA)이 아직 보이지 않습니다. 그래서 원인을 추측하는 대신, 운영자가 확인해야 할 신호를 정리하는 편이 더 생산적입니다.

1) 상태페이지가 컴포넌트를 더 쪼개서 보여주는지
- 현재 사건은 “Confluent Cloud” 단일 컴포넌트 수준으로만 보입니다.[^1]
- sign-up/console/API/IAM/billing 같은 control plane 영역이 분리되어야, 고객도 자기 영향도를 판단할 수 있습니다.

2) 업데이트의 정보 밀도
- 이번 사건 업데이트는 동일 문구 반복에 가깝습니다.[^1]
- “Existing workloads unaffected”는 필요하지만, 신규 가입이 어떤 단계에서 실패하는지(폼 제출, 이메일 인증, 조직 생성, 결제 단계) 정도는 힌트가 있으면 운영자의 대응이 달라집니다.

3) 엔터프라이즈 도입 경로의 대안 존재 여부
- multiple organizations 문서에서 조직 생성은 sign-up 페이지를 사용해야 한다고 명시합니다.[^4]
- 이 말은 곧 API 기반 조직 생성이 제한적이거나 고객에게 공개되지 않았다는 의미로 읽힙니다.
- 엔터프라이즈 고객에게는 별도 온보딩 채널(예: 지원 티켓 기반 수동 프로비저닝)이 있는지, 공식화되어 있는지가 중요합니다.

## 지금 할 수 있는 일: 도입 자동화가 깨졌을 때 운영자가 선택할 수 있는 옵션
온보딩 control plane 장애는 vendor가 고쳐야 끝나는 문제지만, 사용자(도입하는 조직)도 운영 측면에서 손볼 수 있는 부분이 있습니다.

- 신규 조직 생성이 필요한 자동화를 “평상시”에 미리 해두고, 장애 시에는 조직 내부 리소스 프로비저닝만 수행하도록 쪼갭니다. 조직 생성이 sign-up에 고정되어 있다는 제한은 문서에도 드러납니다.[^4]
- Terraform 파이프라인을 두 단계로 분리합니다.
  - Stage A: 조직/계정/결제/최초 관리자 같은 휴먼 스텝(또는 별도 계약 채널)
  - Stage B: provider API key 기반의 리소스 프로비저닝(환경, 클러스터, 네트워크, RBAC)
  Confluent Terraform provider가 다루는 범위는 B에 가깝습니다.[^5]
- SCIM/SSO를 쓰는 조직은 “초기 Break-glass 관리자 계정”을 설계합니다.
  - SCIM을 켜면 초대 경로가 제한되고, OrganizationAdmin이 토큰을 다뤄야 합니다.[^7]
  - 장애 시에도 최소한의 관리자 접근이 유지되도록 계정 정책을 분리하는 편이 안전합니다.
- vendor status를 사람에게만 전달하지 않고, CI/CD와 티켓 시스템에도 전달합니다.
  - Statuspage는 webhook/Slack 구독 같은 전달 채널을 제공합니다.[^1]
  - 단, 외부 webhook은 Slack webhook을 직접 지원하지 않는다는 제약도 명시되어 있어(Atlassian 문서 기준) 연동 설계에서 확인이 필요합니다.[^8]

정리하면, 이번 사건은 “data plane은 멀쩡한데 온보딩이 죽는” 형태가 충분히 현실적이며, 그 영향은 단지 신규 사용자의 불편이 아니라 IaC/SCIM 기반의 B2B 도입 체계 전체에 전파된다는 점을 다시 확인시켜 줍니다.

## 참고 자료
- [Confluent Cloud Status: New Confluent Cloud account sign-ups temporarily unavailable](https://status.confluent.cloud/)
- [Resilience in Confluent Cloud](https://docs.confluent.io/cloud/current/clusters/resilience.html)
- [Create and Manage Your Confluent Cloud Account](https://docs.confluent.io/cloud/current/get-started/create-and-manage-account.html)
- [Manage Multiple Organizations on Confluent Cloud](https://docs.confluent.io/cloud/current/security/access-control/hierarchy/organizations/multiple-organizations.html)
- [Confluent Terraform Provider for Confluent Cloud](https://docs.confluent.io/cloud/current/clusters/terraform-provider.html)
- [SCIM User Provisioning on Confluent Cloud](https://docs.confluent.io/cloud/current/security/authenticate/user-identities/user-idps/sso/scim.html)
- [Confluent Cloud Status API (Statuspage API endpoint 목록)](https://status.confluent.cloud/api)
- [Atlassian Statuspage: Enable webhook notifications](https://support.atlassian.com/statuspage/docs/enable-webhook-notifications/)

[^1]: <https://status.confluent.cloud/>
[^2]: <https://docs.confluent.io/cloud/current/clusters/resilience.html>
[^3]: <https://docs.confluent.io/cloud/current/get-started/create-and-manage-account.html>
[^4]: <https://docs.confluent.io/cloud/current/security/access-control/hierarchy/organizations/multiple-organizations.html>
[^5]: <https://docs.confluent.io/cloud/current/clusters/terraform-provider.html>
[^6]: <https://docs.confluent.io/cloud/current/security/authenticate/workload-identities/service-accounts/api-keys/manage-api-keys.html>
[^7]: <https://docs.confluent.io/cloud/current/security/authenticate/user-identities/user-idps/sso/scim.html>
[^8]: <https://support.atlassian.com/statuspage/docs/enable-webhook-notifications/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
