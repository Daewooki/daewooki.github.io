---
title: "Amazon Ergo 오픈웨이트 모델 운영 체크리스트: Bedrock 편"
description: "Ergo-1.0 공개 직후 PoC가 운영으로 넘어갈 때, Bedrock 모델 ID/데이터 보존·운영자 접근/라이선스 준수를 한 번에 점검합니다."
date: 2026-12-06 09:58:29 +0900
categories: ["News", "AI"]
tags: ["aws", "amazon-bedrock", "amazon-ergo", "open-weights", "governance", "finops"]
render_with_liquid: false
---

## 12월 1일 공개된 Ergo-1.0: 오픈웨이트 + Bedrock 제공 시작

AWS 공식 발표 기준으로 Amazon Ergo-1.0은 2026-12-01에 공개됐고, 같은 날 Amazon Bedrock에서 바로 사용할 수 있게 됐습니다. [AWS What’s New 공지](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/)가 2026-12-01 게시로 명시돼 있고, Bedrock의 [Amazon Ergo-1.0 모델 카드](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)에도 모델 launch date가 2026-12-01로 적혀 있습니다.[^1]

모델 카드에 적힌 사실만 먼저 정리하면 다음과 같습니다.

- Amazon Ergo-1.0은 MoE transformer이며 **총 1.1T parameters, 토큰당 55B active parameters**입니다.[^1]
- Bedrock에서의 성능/비용 포지셔닝이 명확합니다. Bedrock에서 초당 400+ output tokens로 동작한다고 적혀 있고, 가격은 (Global CRIS 기준) input $1.00/1M tokens, output $3.00/1M tokens입니다.[^1]
- 컨텍스트 윈도우는 1M tokens, max output tokens는 128K(131,072)입니다. 즉, 이 모델은 “긴 작업”을 전제로 설계돼 있습니다.[^1]
- knowledge cutoff는 2026년 5월입니다.[^1]
- Bedrock 상에서는 Zero Data Retention(ZDR)과 Zero Operator Access(ZOA)로 동작한다고 명시돼 있습니다.[^1]
- 오픈웨이트는 Hugging Face에서 다운로드 가능하며, Bedrock 밖에서 self-hosting도 가능하다고 모델 카드가 연결합니다.[^1]

이 조합이 의미하는 바는 단순합니다. “Bedrock에서 바로 써보고 싸면 운영으로”가 당장 가능한 가격대와 스펙(1M context)으로 모델이 나왔습니다. 그래서 PoC가 운영으로 미끄러져 들어가는 팀이 생기기 쉬운 타이밍입니다.

다만 오픈웨이트라는 표현이 주는 인상과 달리, 라이선스/배포/운영은 폐쇄형보다 단순해지기보다는 복잡해지는 구간이 생깁니다. Bedrock 위에서 쓰는지(Managed), weights를 내려받아 쓰는지(Self-hosted), 둘을 병행하는지(Hybrid)에 따라 준수해야 할 문서가 갈라지고, 같은 조직 내에서도 보안/법무/FinOps의 관심 포인트가 달라집니다.

내 경우 re:Invent 이후 글에서는 “Agent + 거대 컨텍스트 + 운영 거버넌스”가 서비스 경쟁의 축이 된다는 얘기를 여러 번 했는데(예: [AI 에이전트·벡터·관측성으로 재편되는 클라우드 신서비스 전쟁](https://daewooki.github.io/posts/ai-2025-12-aws-reinvent-1/)), 이번 Ergo는 그 축을 가격과 배포 모델(오픈웨이트)까지 밀고 온 케이스입니다.

## 오픈웨이트가 늘리는 선택지, 줄이지 않는 책임

Amazon의 공식 소개 글은 Ergo를 “frontier open-weights model”로 정의하고, enterprise agent 및 software development에 맞춰 설계했다고 말합니다. 동시에 DeepSWE, AutomationBench-AA 같은 agentic/coding benchmark에서의 결과도 공개했습니다. [Introducing Amazon Ergo 공식 글](https://www.aboutamazon.com/amazon-ergo)은 2026-12-01 게시입니다.[^2]

오픈웨이트는 선택지를 늘립니다.

- Bedrock에서 바로 호출(운영 부담 최소)
- Hugging Face에서 weights를 내려받아 사내 GPU/타 클라우드/온프레에서 운영(데이터 경계·비용·성능을 직접 컨트롤)
- Bedrock을 기본으로 하되, 일부 워크로드만 self-host로 이동(예: 규제/지연/고정비 최적화)

하지만 이 선택지 자체가 운영 체크리스트를 늘립니다. 폐쇄형 API만 쓰면 “서비스 약관 + 데이터 정책 + 비용 + 모델 버전” 중심으로 끝나던 게, 오픈웨이트에서는 아래가 추가됩니다.

- 배포 형태별로 서로 다른 법적 문서 집합
  - Bedrock에서 쓰는 경우: AWS Customer Agreement / Service Terms 중심[^3]
  - weights를 내려받는 경우: Amazon Ergo Open-Weights License + Acceptable Use Policy 준수[^4]
- “오픈”이지만 “무제한 자유”가 아니라는 현실
  - MaaS(Model-as-a-Service) 비즈니스를 하면 매출 조건(US$20M) 충족 시 별도 서면 계약이 필요합니다.[^3]
- 안전장치 책임이 CSP에서 사용자로 이동하는 구간
  - Bedrock에서만 쓰면 Guardrails, IAM, 로그/모니터링 등 AWS 도구 체계를 그대로 얹을 수 있습니다.[^1]
  - self-host로 가면 guardrails, abuse 대응, 접근통제, 키관리, 배포 자동화, 모델 업데이트 전략까지 직접 설계해야 합니다. (이건 문서가 아니라 경험상 현실입니다.)

결론적으로, 오픈웨이트는 “탈출구”이지 “단순화”가 아닙니다. 특히 PoC가 운영으로 갈 때는 오픈웨이트의 장점을 취하면서도, 라이선스/배포/로그/데이터 보존 정책이 서로 충돌하지 않게 설계해야 합니다.

## Bedrock에서 헷갈리기 쉬운 Model ID와 Inference Profile

Ergo-1.0을 Bedrock에서 호출할 때 가장 먼저 부딪히는 건 “modelId를 뭘로 넣어야 하지?”입니다.

모델 카드에는 Programmatic Access 항목으로 다음이 제시됩니다.

- base Model ID: `amazon.ergo-1.0`
- US Geo inference ID: `us.amazon.ergo-1.0`
- Global inference ID: `global.amazon.ergo-1.0`[^1]

여기서 핵심은, Ergo는 **In-Region inference가 지원되지 않고** cross-Region inference(US Geo 또는 Global)만 된다는 점입니다. 모델 카드에 “In-Region inference is not supported”가 명시돼 있습니다.[^1]

그리고 Bedrock의 코딩 도구 설정 문서는 더 직설적으로 말합니다.

- API 호출에는 inference profile ID를 써야 하고, base model ID `amazon.ergo-1.0`은 직접 호출할 수 없다고 적혀 있습니다.[^5]

이 차이가 운영에서 왜 중요하냐면, 다음이 한 번에 엮이기 때문입니다.

1) **IAM 권한 범위**를 어떻게 좁힐지(모델 단위, 프로파일 단위)

코딩 도구 문서에는 inference profile ARN 예시가 나옵니다.

- `arn:aws:bedrock:*:*:inference-profile/us.amazon.ergo-1.0`
- `arn:aws:bedrock:*:*:inference-profile/global.amazon.ergo-1.0`

그리고 foundation model ARN도 같이 등장합니다.[^6]

2) **SCP/리전 통제**를 어떻게 가져갈지

cross-Region inference 문서에 따르면,

- Geographic Cross-Region은 지리 경계(예: US) 내에서 라우팅
- Global Cross-Region은 전 세계 상용 리전 중 라우팅
- Global은 비용이 “약 10% 절감”된다고 적혀 있습니다.[^7]

즉, 같은 모델이라도 `us.amazon.ergo-1.0`을 쓰느냐 `global.amazon.ergo-1.0`을 쓰느냐는 단순히 latency 문제가 아니라, 데이터 레지던시/비용/조직 정책(SCP)까지 한 번에 바뀌는 선택입니다.

3) CloudTrail에서 “실제로 어디서 추론이 처리됐는지”를 추적해야 합니다.

cross-Region inference 문서에 따르면 CloudTrail에서 `additionalEventData.inferenceRegion` 필드로 처리 리전을 식별할 수 있다고 되어 있습니다.[^7]

### 현실적인 권한 설계 예시

PoC에서 운영으로 갈 때 흔한 실패는 “일단 잘 되게 AdministratorAccess 붙이고 시작”입니다. 이 상태로 agent가 돌아가기 시작하면 비용 폭주, 데이터 경계 붕괴, 감사 로그 부실이 같이 터집니다.

아래는 최소권한을 위한 방향성 예시입니다.

- 애플리케이션 런타임 role에는 `bedrock-runtime:Converse` / `bedrock-runtime:InvokeModel` 같은 실행 권한만 주고
- Resource는 inference profile ARN만 허용(가능하면 `global`과 `us` 중 하나만)
- cross-Region 라우팅을 허용할지(Global) 제한할지(US Geo)는 조직 정책(SCP)과 같이 결정

(정확한 Action 이름/세부 조건은 조직의 호출 API(Converse/InvokeModel/OpenAI-compatible API)와 계정 구조에 따라 달라집니다. 다만 “profile 단위로 Resource를 자르는 것” 자체가 핵심입니다.)

## ZDR/ZOA는 “기본값”이지 “자동 완성”이 아니다

Ergo-1.0 모델 카드는 Bedrock에서 ZDR과 ZOA로 동작한다고 명시합니다.[^1]

그리고 Bedrock 자체도 ZOA를 서비스 핵심 보안 모델로 설명합니다.

- Bedrock 제품 페이지는 ZOA가 기본이며, hardware-isolated environment에서 AWS operator가 prompts/responses/logs를 볼 수 없다고 설명합니다.[^8]
- Mantle(차세대 inference engine)의 ZOA 설계를 다룬 글은 “AWS operators가 고객 데이터(추론 prompts/completions)에 접근할 기술적 수단이 없다”는 식으로 설명합니다.[^9]
- cross-Region inference 관련 글에서도 “ZOA는 chip에서 강제된다”는 표현이 나옵니다.[^10]

여기까지 읽으면 “그럼 데이터는 안전하네”로 결론 내리기 쉬운데, 운영에서는 반대로 생각해야 합니다.

- ZOA는 “AWS 운영자가 못 본다”는 의미에 가깝습니다.
- ZDR은 “AWS가 durable storage에 저장하지 않는다”는 의미에 가깝습니다.

하지만 조직이 실제로 사고를 내는 지점은 보통 AWS 쪽이 아니라 **내가 켜는 기능(로그/관측/디버깅/데이터레이크)** 쪽입니다.

### Bedrock의 Data retention 모드는 계정/프로젝트/리전 단위로 갈라집니다

Bedrock의 [Data retention 문서](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)는 꽤 중요한 포인트를 여러 개 박아 둡니다.

- data retention은 리전 단위 설정이며 다른 리전으로 전파되지 않습니다.
- 설정하지 않은 리전은 `inherit`로 남고 모델 default로 fallback합니다.
- `none`은 Zero data retention이며 durable storage에 쓰지 않습니다.
- `default`는 모델 정책을 따르며, AWS가 safety/abuse-prevention 목적으로 retain할 수 있다고 적혀 있습니다.
- 중요한 문장: `store=false`가 곧 ZDR을 보장하지는 않으며, 보장이 필요하면 `data_retention_mode`를 `none`으로 설정하라고 되어 있습니다.[^11]

즉 “PoC는 us-west-2에서 했는데 운영은 us-east-1에서 돌렸더니 설정이 다르게 적용” 같은 사고가 설계상 가능합니다. 오픈웨이트/폐쇄형을 떠나, Bedrock에서 운영할 때 제일 먼저 계정 구조(Organizations), 리전 사용 정책, data retention 모드 강제가 정리돼 있어야 합니다.

### Bedrock는 기본적으로 prompts/responses를 저장하지 않지만, 내가 저장할 수 있습니다

Bedrock는 기본적으로 prompts/responses를 저장하지 않는다는 식의 설명이 많습니다. 하지만 관측을 위해 **Model invocation logging**을 켜면 얘기가 완전히 바뀝니다.

- [Model invocation logging 문서](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html)는 “invocation logs, model input data, model output data”를 수집할 수 있고, 대상은 CloudWatch Logs 또는 S3라고 명시합니다.[^12]
- AWS Security Blog의 [least privilege 가이드](https://aws.amazon.com/blogs/security/implementing-least-privilege-access-for-amazon-bedrock/)도 “Bedrock doesn’t store prompts or responses”라는 전제 위에, invocation logging으로 input/output을 수집할 수 있다고 설명합니다.[^13]

ZDR/ZOA는 “Bedrock 서비스 레이어에서의 기본값”이고, 로그를 켜는 순간 **내 계정의 S3/CloudWatch에 프롬프트/응답이 떨어지는 구조**가 됩니다. 이때부터는 내가 데이터 보존/삭제/접근통제/키관리/마스킹까지 책임집니다.

### 운영자 접근 정책은 AWS operator만 보면 반쪽입니다

ZOA는 “AWS operator가 못 본다”는 이야기지만, 실제 컴플라이언스에서 더 자주 문제 되는 건 내부 운영자(DevOps/SRE/데이터팀/외주)의 접근입니다.

- CloudWatch Logs는 기본적으로 조회가 쉽고, 조직에서 이미 많은 사람이 권한을 갖고 있을 가능성이 큽니다.
- S3는 bucket policy, KMS key policy, Lake Formation, Athena workgroup 등으로 통제면을 더 두껍게 만들 수 있지만, 그만큼 설계가 필요합니다.

따라서 Ergo를 Bedrock에서 ZDR/ZOA로 쓴다는 결론을 내리더라도, 실제 체크리스트는 “invocation logging을 켤 것인가/어느 범위로 켤 것인가/텍스트를 저장할 것인가/마스킹을 어디서 할 것인가”가 됩니다.

## 커스텀 라이선스: acceptable use와 MaaS 조항이 운영을 흔든다

오픈웨이트 모델을 도입할 때 법무 체크가 길어지는 이유는 단순합니다. MIT/Apache-2.0 같은 익숙한 오픈소스 라이선스가 아니라, 모델 별 커스텀 라이선스를 들고 오는 경우가 많기 때문입니다.

Ergo는 Hugging Face에 LICENSE.md 형태로 [Amazon Ergo Open-Weights License](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md)가 올라와 있고, Bedrock 문서도 그 링크를 공식으로 연결합니다.[^3]

라이선스/준수 관점에서 운영에 직접 영향 주는 조항을 사실 기반으로만 뽑으면 다음입니다.

### 1) “오픈웨이트”가 허용하는 행위 범위는 넓지만 조건이 붙습니다

LICENSE.md는 무료로 사용/배포/수정/상업적 이용까지 폭넓게 허용하되, 조건을 겁니다.

- 사본/실질적 부분을 배포할 때 라이선스를 포함해야 합니다.
- 법령 준수 + Exhibit A로 붙는 Acceptable Use Policy(AUP)를 따라야 합니다.[^4]

이건 self-host에서 특히 중요합니다. Bedrock에서 쓰면 AWS 약관 체계로 정리되지만, weights를 내려받아 사내에서 재배포(예: 내부 모델 레지스트리, 사내 플랫폼에 탑재)하는 순간 “라이선스 포함” 같은 소프트웨어 배포 체크리스트가 그대로 들어옵니다.

### 2) MaaS 비즈니스 조항은 “사업 모델”에 직접 영향입니다

Bedrock 문서의 [Amazon Ergo License FAQs](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html)에는 다음이 명시돼 있습니다.

- Ergo weights를 다운로드해서 MaaS(Model-as-a-Service)로 제공하고,
- 본인 및 affiliate 합산 매출이 연속 12개월 기준 US$20M을 넘으면,
- MaaS 제공 전에 Amazon과 별도 서면 계약이 필요합니다.[^3]

이 조항은 “우리는 SaaS를 하는데 LLM API를 외부에 열어줄 계획이 있다/없다”와 바로 연결됩니다. 특히 멀티테넌트 SaaS에서 고객별로 커스텀 모델 endpoint를 제공하려는 경우(= MaaS 해석 여지가 커짐)는 기술 의사결정이 아니라 제품/매출/계약 구조까지 같이 들어갑니다.

### 3) AUP(acceptable use policy)는 운영 정책으로 번역돼야 합니다

Exhibit A의 AUP는 금지 항목을 꽤 구체적으로 나열합니다. 예를 들어 불법/사기, 의도적 disinformation, 타인 권리/프라이버시 침해, 폭력/자해 조장, 미성년자 대상 harm/abuse, 보안 침해, IP 침해, 스팸, 안전장치 우회 등이 금지로 적혀 있습니다.[^4]

AUP는 문서로 끝나지 않고, 운영 정책으로 번역돼야 합니다.

- 제품 약관/사용정책에 반영(고객이 금지 행위를 하면 차단/해지할 근거)
- abuse 대응(runbook)과 연결(탐지 → 보존 → 차단 → 신고)
- Guardrails나 필터링, rate limit, 테넌트 별 키 분리 같은 기술 통제와 결합

Bedrock에서 Ergo를 쓰더라도, weights를 내려받아 “언젠가” self-host할 가능성이 있다면 AUP를 미리 운영 관점으로 내리는 게 낫습니다. 나중에 self-host로 넘어가면 법무/보안이 뒤늦게 붙어서 일정이 터지기 쉽습니다.

## 비용/쿼터/캐시: 1M context는 공짜가 아니다

Ergo-1.0은 1M context가 가장 눈에 띄지만, 운영에서는 “쓸 수 있다”와 “써도 된다”는 다릅니다.

### Bedrock 가격표에서 봐야 하는 건 input/output만이 아닙니다

모델 카드의 Pricing 표는 on-demand 1M tokens 기준으로 아래를 제공합니다.

- Global CRIS(Standard tier): input $1.00, output $3.00
- US CRIS(Standard tier): input $1.10, output $3.30
- cache read / cache write(TTL 30 mins) 단가도 같이 적혀 있습니다.[^1]

여기서 함정은 “Global이 싸다(약 10% 절감)”가 데이터 레지던시와 맞교환이라는 점입니다. cross-Region inference 문서가 그 트레이드오프를 공식으로 적고 있습니다.[^7]

### prompt caching은 비용 절감 장치이지만, TTL/트래픽 패턴을 타야 합니다

Ergo 모델 카드는 cache read/write 단가를 제공하고 TTL 30 minutes라고 적었습니다.[^1]

Bedrock의 [Prompt caching 문서](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html)는 TTL 설정과 토큰 카운팅 방식이 API 레벨에서 어떻게 반영되는지 설명합니다(예: Responses API에서 `input_tokens`, `cached_tokens`, `cache_write_tokens` 등).[^14]

agentic workflow에서는 “매 turn마다 시스템 프롬프트/정책/툴 스키마” 같은 큰 prefix가 반복됩니다. 이런 구조는 캐시 이득이 잘 나옵니다. 반면 사용자마다 prefix가 크게 달라지는 고객 지원 챗봇 계열은 생각만큼 이득이 안 나올 수 있습니다.

### 쿼터와 latency는 “output limit” 설계에 크게 좌우됩니다

Ergo 코딩 도구 문서에는 운영적으로 중요한 문장이 있습니다.

- Ergo는 항상 reasoning을 하며, reasoning effort가 `none`이면 400 에러가 납니다.
- output limit를 최소 8,192 tokens 이상으로 잡으라고 되어 있습니다.
- 더 중요한 문장: 각 요청이 계정 쿼터에서 output limit 전체를 예약(reserve)하므로, `limit.output`은 필요한 만큼만 잡으라고 적혀 있습니다.[^5]

1M context/128K output을 “최대치로 열어두고” 운영하면, 비용뿐 아니라 처리량(throughput)과 동시성에서 병목이 생길 수 있습니다. 특히 agent가 병렬로 tool call을 돌리기 시작하면 예약량이 쌓이면서 rate limit에 빨리 걸립니다.

### 비용 감각을 잡는 산술 예시

Global CRIS 기준(입력 $1.00 / 출력 $3.00 per 1M tokens)으로 계산해 보면:

- 한 번의 agent 작업이 input 200k tokens, output 20k tokens를 쓴다면
  - 입력: 0.2 * $1.00 = $0.20
  - 출력: 0.02 * $3.00 = $0.06
  - 합: $0.26

작업 1,000건이면 $260입니다. 여기까지는 싸게 느껴질 수 있습니다.

문제는 실제 agent는 “반복”과 “재시도”가 있고, 1M context가 가능해지면서 입력이 200k가 아니라 600k~900k로 올라가는 사례가 금방 나옵니다. 그리고 output을 넉넉히 잡아둔 설계는 쿼터 예약 때문에 동시성에서 더 빨리 막힙니다. 그래서 FinOps 관점에서는 토큰 단가보다 **워크로드 설계(캐시/컨텍스트 관리/재시도 정책/툴 출력 제한)**가 더 큰 비용 레버가 됩니다.

## Bedrock에서 Ergo를 호출하는 최소 코드(운영 전제 포함)

모델 카드에는 boto3로 `converse`와 `invoke_model` 예시가 있습니다.[^1]

아래는 운영 PoC에서 바로 쓸 수 있는 형태로, `Converse` 호출 + (가능하면) region을 `us-west-2` 같은 소스 리전으로 고정하고, 모델은 profile ID로 호출하는 예시입니다.

- Python 3.11
- boto3 최신(환경에 맞게)
- AWS credential은 IAM role 또는 `~/.aws/config`(SSO 포함)로 주입

```bash
python -V
# Python 3.11.9

pip install -U boto3
```

```python
# ergo_converse.py
import json
import boto3

REGION = "us-west-2"  # 호출을 날리는 source Region
MODEL_ID = "global.amazon.ergo-1.0"  # 또는 "us.amazon.ergo-1.0"

client = boto3.client("bedrock-runtime", region_name=REGION)

resp = client.converse(
    modelId=MODEL_ID,
    messages=[
        {
            "role": "user",
            "content": [
                {"text": "You are helping with a production readiness review. Summarize risks of enabling model invocation logging."}
            ],
        }
    ],
    inferenceConfig={
        "maxTokens": 8192,
        "temperature": 0.2,
    },
)

# 응답 포맷은 모델/SDK 버전에 따라 구조가 다를 수 있어 raw로 저장하는 게 안전합니다.
print(json.dumps(resp, indent=2)[:2000])
```

```bash
python ergo_converse.py | head
```

예상 출력은 최소한 다음을 포함합니다.

- assistant 메시지 content
- token usage(있다면)
- requestId(트러블슈팅용)

여기서 운영 포인트는 두 가지입니다.

1) `MODEL_ID`는 `amazon.ergo-1.0`이 아니라 `global.amazon.ergo-1.0` 또는 `us.amazon.ergo-1.0`이어야 합니다.[^5]
2) `maxTokens`는 너무 크게 잡지 않습니다. Ergo는 reasoning을 쓰고, output limit 예약이 쿼터/동시성에 영향을 주기 때문입니다.[^5]

## “오픈웨이트 도입 체크리스트”를 Bedrock 운영 언어로 번역하기

여기부터는 내가 이번 Ergo 케이스를 보면서, PoC→운영 전환 시점에 체크리스트로 고정해둘 만하다고 본 항목들입니다. 오픈웨이트의 장점(통제/이식성)을 살리려면, Bedrock 운영 옵션을 “대충 안전하다”가 아니라 “문서로 보증되는 경계”로 다시 써야 합니다.

### 1) Bedrock 모델 ID/프로파일: 아키텍처 문서에 박아야 하는 것

- 어떤 프로파일을 쓸지(`us.amazon.ergo-1.0` vs `global.amazon.ergo-1.0`)를 데이터 레지던시 정책과 같이 결정
- CloudTrail에서 `additionalEventData.inferenceRegion`로 실제 처리 리전을 감사 가능하게 만들기[^7]
- 애플리케이션은 base model ID가 아니라 inference profile ID로만 호출하도록 SDK wrapper로 강제[^5]

이건 단순 코딩 컨벤션이 아니라, 나중에 법무/보안 감사에서 “데이터가 어디서 처리되나” 질문에 바로 답할 수 있는 형태로 남겨야 합니다.

### 2) 데이터 보존/운영자 접근: ZDR/ZOA를 ‘정책+구현’으로 만들기

- Bedrock의 ZOA는 강력하지만, 내가 켜는 invocation logging은 별개의 데이터 파이프라인입니다.[^12]
- Data retention 모드는 리전 단위이며, 미설정 리전은 `inherit`로 fallback합니다. 운영 계정이 여러 리전을 쓰면 사고가 납니다.[^11]
- `store=false`는 ZDR 보장이 아니라고 문서에 적혀 있습니다. ZDR이 규정이면 `data_retention_mode: none`으로 강제해야 합니다.[^11]
- Mantle ZOA 설계 글은 “AWS operator가 prompts/completions를 볼 수 없다”는 성격의 보안을 설명합니다. 이건 내부 운영자 접근 통제 설계와 같이 봐야 합니다.[^9]

#### invocation logging을 운영에서 쓰려면: “텍스트 저장”을 기본으로 하지 않습니다

관측은 필요합니다. 특히 agentic workload는 디버깅이 로그 없이는 불가능한 구간이 많습니다.

다만 로그 전략은 계층화하는 쪽이 낫습니다.

- 기본: 토큰 수/latency/에러 코드/모델 ID/호출자 principal 같은 메타데이터만
- 필요 시: 샘플링된 요청에 대해서만 텍스트 저장(사전 마스킹 또는 별도 격리 계정)

그리고 “일단 켜기”가 위험한 이유는, Bedrock invocation logging이 **model input/output을 수집할 수 있다**고 공식 문서에 명시돼 있기 때문입니다.[^12]

아래는 AWS CLI로 invocation logging을 설정하는 진입점 예시입니다(명령 자체는 CLI 문서에 있습니다).[^15]

```bash
# 예시: CloudWatch로만 보내되, text 데이터는 꺼서(=프롬프트/응답 텍스트 미저장) 메타 위주로 시작
aws bedrock put-model-invocation-logging-configuration \
  --region us-west-2 \
  --logging-config '{
    "cloudWatchConfig": {
      "logGroupName": "/aws/bedrock/model-invocations",
      "roleArn": "arn:aws:iam::123456789012:role/BedrockInvocationLogsWriter"
    },
    "textDataDeliveryEnabled": false
  }'
```

실제 필드(예: S3 설정, large data delivery, KMS, 이미지/임베딩 포함 여부)는 [CLI 레퍼런스](https://docs.aws.amazon.com/cli/latest/reference/bedrock/put-model-invocation-logging-configuration.html)와 [Bedrock 문서](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html)의 스펙에 맞춰 조직 표준으로 고정하는 편이 안전합니다.[^15]

### 3) 커스텀 라이선스 준수: 제품 정책과 기술 통제를 같이 묶기

오픈웨이트는 “다운로드해서 쓰면 끝”이 아니라 “다운로드하는 순간 배포물”이 됩니다.

- 모델을 내부 레지스트리에 복제하면 LICENSE.md 포함 여부가 체크리스트로 들어가야 합니다.[^4]
- AUP는 제품의 acceptable use와 정렬돼야 합니다(금지행위를 기술적으로 막거나, 막지 못하면 계약/정책과 운영 대응이 있어야 함).[^4]
- MaaS 조항(US$20M/12개월) 때문에, “API로 모델을 재판매” 성격이 있는지 제품 구조를 확정해야 합니다.[^3]

여기서 중요한 건, Bedrock에서 Ergo를 호출하는 것 자체는 AWS 약관 체계로 들어가지만, weights를 내려받아 self-host 또는 타 클라우드로 옮기는 순간 **전혀 다른 계약/준수**가 시작된다는 점입니다. 그래서 Hybrid를 고려한다면 처음부터 두 트랙을 같이 검토해야 일정이 덜 흔들립니다.

## 반론과 회의론: “오픈웨이트면 편해진다”는 착시

이번 케이스에서 흔한 착시는 세 가지입니다.

1) 오픈웨이트 = 오픈소스 = 제약 없음

Ergo 라이선스는 상업적 이용/수정/재배포까지 허용하지만, AUP와 MaaS 조항 같은 제약이 붙습니다.[^4]

2) ZDR/ZOA = 로그/데이터 문제 끝

Bedrock 상에서 ZDR/ZOA가 명시돼도, 운영에서 invocation logging, prompt/response 저장, 데이터레이크 구축을 시작하면 데이터는 내 S3/CloudWatch로 흘러갑니다. 그때부터는 내부 접근통제와 보존 정책이 본게임입니다.[^12]

3) 1M context = 품질과 생산성 자동 상승

1M context는 agent에게 “더 많이 넣을 수 있는” 능력이지, “더 잘 요약하고 더 잘 판단하는” 능력이 아닙니다. 오히려 컨텍스트를 무제한으로 태우면 비용/지연이 품질을 이기게 됩니다. Ergo 코딩 도구 문서가 output limit 설계를 강하게 요구하는 것도 같은 맥락입니다.[^5]

결국 오픈웨이트는 기술 자유도를 주지만, 조직 관점에서는 **운영 표준화 부담**이 늘어납니다. Bedrock에서 시작하면 이 부담을 많이 줄일 수 있지만, 그 대신 Bedrock의 프로파일/데이터 보존/로그 기능을 “대충”이 아니라 “정책”으로 만들어야 합니다.

## 앞으로 지켜볼 변화

공식 문서 기준으로도, 지금 Ergo에는 운영에서 민감한 관찰 포인트가 남아 있습니다.

- In-Region inference 미지원: 지금은 US Geo / Global cross-Region만 됩니다. 규제 산업(특정 리전 고정)이면 제약입니다.[^1]
- license FAQ가 2026-12-02 업데이트로 찍혀 있습니다. 초기에는 라이선스/FAQ가 빠르게 변할 수 있습니다.[^3]
- ZOA/ZDR은 서비스의 핵심 마케팅 포인트가 됐고, Bedrock 전체 보안 모델의 핵심으로 계속 강조되고 있습니다. Mantle 설계가 더 확장될수록 “어디까지가 operator 접근 불가인가”의 경계가 더 구체화될 가능성이 큽니다.[^9]

개인적으로는, 오픈웨이트 모델이 Bedrock에서 늘어날수록 “모델 자체의 성능”보다 “조직이 준수/관측/비용 통제를 얼마나 자동화했는가”가 더 큰 경쟁력이 될 거라고 봅니다. Ergo는 그 변화를 빠르게 촉발시키는 트리거로 보입니다.

## 참고 자료

- [AWS What’s New: Amazon Ergo open weight foundation model is now available on Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/)
- [Amazon Ergo 공식 소개: Introducing Amazon Ergo](https://www.aboutamazon.com/amazon-ergo)
- [Amazon Bedrock 모델 카드: Amazon Ergo-1.0](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
- [Amazon Bedrock 문서: Use Amazon Ergo-1.0 with coding tools](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-coding-tools.html)
- [Amazon Bedrock 문서: Data retention](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)
- [Amazon Bedrock 문서: Model invocation logging](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html)
- [Amazon Bedrock 문서: cross-Region inference](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html)
- [Amazon Ergo License FAQs](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html)
- [Hugging Face LICENSE.md: Amazon Ergo Open-Weights License](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md)
- [AWS 블로그: Exploring the zero operator access design of Mantle](https://aws.amazon.com/blogs/machine-learning/exploring-the-zero-operator-access-design-of-mantle/)
- [AWS CLI 레퍼런스: put-model-invocation-logging-configuration](https://docs.aws.amazon.com/cli/latest/reference/bedrock/put-model-invocation-logging-configuration.html)

[^1]: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html>
[^2]: <https://www.aboutamazon.com/amazon-ergo>
[^3]: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html>
[^4]: <https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md>
[^5]: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-coding-tools.html>
[^6]: <https://docs.aws.amazon.com/hi_in/bedrock/latest/userguide/model-card-amazon-ergo-1-0-coding-tools.html>
[^7]: <https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html>
[^8]: <https://aws.amazon.com/bedrock/?pos=2&sec=aiapps>
[^9]: <https://aws.amazon.com.cdn.amazon.com/blogs/machine-learning/exploring-the-zero-operator-access-design-of-mantle/>
[^10]: <https://aws.amazon.com.cdn.amazon.com/blogs/machine-learning/introduce-cross-region-inference-for-openai-gpt-5-6-models-on-amazon-bedrock/>
[^11]: <https://docs.aws.amazon.com/hi_in/bedrock/latest/userguide/data-retention.html>
[^12]: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html>
[^13]: <https://aws.amazon.com.cdn.amazon.com/blogs/security/implementing-least-privilege-access-for-amazon-bedrock/>
[^14]: <https://docs.aws.amazon.com/us_en/bedrock/latest/userguide/prompt-caching.html>
[^15]: <https://docs.aws.amazon.com/cli/latest/reference/bedrock/put-model-invocation-logging-configuration.html>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
