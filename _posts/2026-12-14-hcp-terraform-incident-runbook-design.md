---
title: "HCSEC-2026-64와 HCP Terraform 중단: IaC 탈출구 런북 설계"
description: "HCP Terraform 무단 접근 공지와 서비스 중단이 드러낸 운영 리스크. 토큰·워크스페이스 시크릿 회전과 대체 플로우 설계 포인트를 정리합니다."
date: 2026-12-14 16:49:57 +0900
categories: ["News", "Cloud"]
tags: ["hcp-terraform", "terraform", "iac", "incident-response", "credential-rotation", "runbook"]
render_with_liquid: false
---

## 사건 타임라인: CI 침해 공지 → HCP Terraform 무단 접근 → 서비스 중단

이번 사건은 두 갈래가 겹쳐 있습니다. 하나는 HashiCorp CI 시스템에서의 악성 활동/자격증명 노출 가능성(공급망 이슈)이고, 다른 하나는 HCP Terraform(구 Terraform Cloud, Terraform SaaS) 환경에서의 무단 접근(호스티드 IaC 컨트롤 플레인 이슈)입니다. HashiCorp는 두 이슈를 같은 보안 공지(HCSEC-2026-64) 안에서 타임라인 형태로 업데이트했습니다.

- 2026-12-05: HashiCorp가 CI 시스템에서 악성 활동을 식별했다고 공지합니다.[^1]
- 2026-12-07 18:51 UTC (KST로 2026-12-08 03:51): HCSEC-2026-64 최초 게시. 신규 릴리스 제한을 포함한 대응이 언급됩니다. 동일 공지에서 고객에게 log 검토, dependency lock file 사용, 공식 채널 사용, 자동 업그레이드 일시 중단을 권고합니다.[^1]
- 2026-12-09 16:13 UTC (KST로 2026-12-10 01:13): HashiCorp가 **HCP Terraform 환경에서의 무단 접근을 확인**했고, 봉쇄(containment)를 위해 HCP Terraform 서비스를 중단(suspend)했다고 공지합니다. Self-managed/on-prem 제품은 영향 없다고 명시합니다.[^1][^2]
- 2026-12-11 18:25 UTC (KST로 2026-12-12 03:25): “영향 받은 소수 고객이 있으며 직접 통보했다”, 그리고 “서비스는 복구 준비를 위한 보안 하드닝 동안 계속 중단 상태”라는 업데이트가 추가됩니다.[^1][^3]

2026-12-14 KST 기준으로, Status 페이지는 HCP Terraform이 중단 상태이며 업데이트는 Status/보안 공지에서 제공된다고 적고 있습니다.[^4]

한편 외부 리서치/보도는, CI 쪽에서 GitHub Actions 등에서 비밀이 빠져나갔을 가능성을 강조하면서 “다음 릴리스가 진짜 리스크”라는 류의 경고를 확산시켰습니다.[^5]

여기까지가 확인 가능한 사실입니다. 이 사건을 운영자 관점에서 봤을 때 핵심은 “HCP Terraform이 멈췄다”가 아니라, “HCP Terraform을 운영 의존성으로 둔 조직이 어떤 종류의 비밀을 거기에 위임하고 있었는지”입니다.

## 배경과 맥락: IaC SaaS는 배포 도구가 아니라 신뢰 경계다

Terraform을 HCP Terraform으로 굴리면, 단순히 plan/apply를 SaaS가 대신 실행해주는 게 끝이 아닙니다. HCP Terraform은 다음을 한꺼번에 끌어안습니다.

- 실행(Compute): Remote operations / Agent 기반 실행
- 상태(State): 원격 state 저장과 state version 이력
- 입력(Secrets): workspace variables, variable sets, run environment로 주입되는 값
- 연동(Integrations): VCS 연결, private module registry, run tasks, notifications
- 권한(Access): 조직/팀/사용자 단위 권한과 API token

그래서 IaC SaaS 장애는 “배포 중단”이 1차 효과지만, 보안 사고가 섞이면 “신뢰 경계 붕괴”가 0차 효과가 됩니다. 이번 공지에서도 HashiCorp는 HCP Terraform 무단 접근을 별도로 언급했고, 봉쇄 조치로 서비스 중단을 택했습니다.[^1]

운영 관점에서 더 거슬리는 지점은 여기입니다.

- 서비스가 멈추면 UI/API 접근, run 실행, state 접근 자체가 막힐 수 있습니다.
- 그런데 동시에 “토큰/시크릿을 회전하라”는 압력이 발생합니다.
- 회전과 봉쇄를 하려면 평소에 외부 시스템(VCS, Cloud IAM, Secret Manager, IdP)에서 끊을 수 있는 차단점이 준비돼 있어야 합니다.

이런 맥락에서, IaC SaaS에 대한 비상 플랜은 “대체 실행기”가 아니라 “회전(run)과 복구(restore)를 분리한 탈출구”로 설계돼야 합니다.

## 왜 중요한가: ‘IaC SaaS가 멈추면 배포가 멈춘다’를 넘어서는 지점

이번 사건이 남긴 교훈을 한 문장으로 정리하면 이렇습니다.

**HCP Terraform이 멈추면 멈추는 것은 배포만이 아니라, 자격증명 회전의 표준 경로까지 같이 멈춘다.**

실제로 많은 조직이 다음 같은 형태로 HCP Terraform에 운영 핵심을 위임합니다.

1) Cloud 자격증명을 workspace environment variable로 저장
- AWS_ACCESS_KEY_ID / AWS_SECRET_ACCESS_KEY
- ARM_CLIENT_SECRET
- GOOGLE_CREDENTIALS(JSON)

2) VCS OAuth/GitHub App 연결에 의존
- PR merge → 자동 plan → 승인 후 apply

3) Policy / Run task / Notification 등으로 파이프라인을 확장

여기서 공격자가 얻는 가치(또는 운영팀이 잃는 신뢰)는 단일 요소가 아닙니다.

- 토큰이 유출되면 “HCP Terraform API” 권한이 아니라, “연동된 외부 시스템” 권한까지 줄줄이 이어집니다.
- state에는 인프라 리소스의 구조와 식별자가 들어있고, 구성에 따라 secret도 들어있습니다.
- HCP Terraform의 security model 문서 자체가 말하듯, 민감 정보가 plan/config/state에 존재할 수 있고 이를 악성 provider/module/run task가 유출할 가능성을 원천적으로 막을 수는 없습니다.[^6]

그래서 런북은 “어떤 값이 HCP Terraform에 있었는지”를 먼저 인벤토리화하고, 그 다음에 회전과 차단을 설계해야 합니다.

## 무엇을 회전해야 하는가: 토큰·워크스페이스 시크릿·연동 자격증명의 범주

사고 때마다 회전 목록이 길어지는 이유는, IaC SaaS가 다양한 종류의 credential을 중계하기 때문입니다. 이번 사건에서 HashiCorp가 고객별로 무엇을 회전하라고 직접 지시했다는 형태의 문구는 (내가 확인한 범위의 공지/Status에서는) 구체적으로 나오지 않습니다. 다만 운영자 입장에서 “노출 가능성이 있는 자산”은 구조적으로 분류할 수 있습니다.

### 1) HCP Terraform API token
HCP Terraform은 token 타입이 여러 가지입니다. 최소한 다음은 분리해서 봐야 합니다.

- user token: 유연하지만 사람 권한을 그대로 상속받는다는 게 장점이자 단점입니다.[^7]
- team token / organization token: 자동화 용도로 많이 쓰지만, 범위가 넓어지면 사고 대응이 어려워집니다.[^7]
- audit trails token: 감사 로그 수집 파이프라인이 별도 token으로 분리될 수 있습니다.[^8][^9]

회전에서 중요한 포인트는 “토큰을 회전한다”가 아니라 “토큰이 누구 손에 어디에 박혀 있는지”입니다.

- CI에 박혀 있으면: CI secret rotation
- 사용자 로컬에 있으면: terraform login 재실행 + credential 파일 관리[^10]
- 내부 서비스(예: audit log exporter)에 있으면: 서비스 재배포/재시작까지 포함

### 2) workspace variables / variable sets (시크릿 저장소로서의 HCP Terraform)
HCP Terraform은 workspace에 variables를 저장하고, variable set으로 공유합니다.[^11][^12]

여기서 런북 설계를 어렵게 만드는 사실이 하나 있습니다.

- variable을 sensitive로 마킹하면 write-only가 되고, UI나 API로 값을 다시 읽을 수 없습니다.[^12]

즉, 사고 직후에 “HCP Terraform에 뭐가 들어 있었지?”라는 질문에 HCP Terraform 자체로 답할 수 없습니다. 이 때문에 회전 runbook에는 반드시 별도의 source of truth가 필요합니다.

- Vault, AWS Secrets Manager, GCP Secret Manager 같은 외부 Secret Manager
- 최소한 GitOps로 관리되는 encrypted file(SOPS 등)

HCP Terraform은 주입 채널이지, 진짜 저장소가 되면 곤란합니다.

### 3) VCS 연결 토큰(GitHub App/OAuth), Webhook, SSH key
많은 조직에서 가장 치명적인 경로는 여기입니다.

- VCS 연결이 살아 있으면, HCP Terraform 복구 직후 대량의 run이 자동으로 재개될 수 있습니다.
- 반대로 VCS 연결을 VCS 측에서 revoke하면, HCP Terraform에 접근이 안 되는 상황에서도 “파이프라인 자동 재점화”를 차단할 수 있습니다.

이건 런북 관점에서 중요한 “외부에서 끊을 수 있는 차단점”입니다.

### 4) 연동된 Cloud credential
정적 키를 workspace env var로 넣었으면, HCP Terraform 문제가 곧 Cloud IAM 문제로 확장됩니다.

- AWS access key는 IAM User key 회전이 필요합니다.
- Azure는 service principal secret/cert 회전이 필요합니다.
- GCP는 service account key(JSON) 자체가 장기 키이므로 회전이 필요합니다.

이 구간은 IaC SaaS가 멈춰도 Cloud 콘솔/API로 회전은 할 수 있습니다. 그래서 runbook은 여기부터 먼저 움직이는 게 합리적입니다.

### 5) Agent token (self-hosted agent pool)
HCP Terraform agent는 조직과 연결된 token을 사용합니다. 설치 문서에서 TFC_AGENT_TOKEN을 환경변수로 주입하는 형태가 제시됩니다.[^13]

Agent를 쓴 조직은 “SaaS가 멈춰도 실행기는 우리 네트워크에 있으니 괜찮다”라고 착각하기 쉬운데, agent는 기본적으로 HCP Terraform 컨트롤 플레인에 outbound로 붙어 polling합니다. 컨트롤 플레인이 멈추면 agent도 할 일이 없습니다.[^14][^15]

따라서 agent token 회전은 필요하지만, agent가 곧 대체 실행기가 되지는 않습니다.

## 회전 순서(runbook) 설계: 먼저 끊고, 그 다음 되살린다

사고 대응에서 회전(rotation)은 “보안팀 체크리스트”가 아니라 “서비스 연속성 설계”입니다. 내 기준으로는 회전을 다음 3개의 wave로 나눠야 실무에서 안 터집니다.

### Wave 0: 자동화를 먼저 끊는다 (Split-brain 방지)
HCP Terraform이 복구되는 순간 가장 위험한 시나리오는 이겁니다.

- 공격자는 이미 뭔가를 심어뒀고
- 우리는 credential만 회전하려 했는데
- 복구 직후 VCS webhook/auto apply가 다시 붙으면서
- 예기치 않은 run이 연쇄적으로 돌아갑니다.

그래서 회전의 첫 액션은 “회전”이 아니라 “자동화 차단”이어야 합니다.

- VCS 쪽에서 OAuth/GitHub App 권한 revoke 또는 최소 scope로 축소
- 조직 내부 CI에서 HCP Terraform API 호출 중지
- apply가 자동으로 실행되는 구조라면 승인 플로우 강제(워크플로우 정책)

HashiCorp 공지가 “서비스를 중단(suspend)했다”고 말하는 것도, 이런 봉쇄 성격의 선택입니다.[^1]

### Wave 1: 외부 시스템에서 회전 가능한 키부터 돌린다
HCP Terraform이 down이면 HCP Terraform 내부에서 token을 지우는 게 어렵거나, 최소한 조직적으로 느립니다. 반면 Cloud IAM/VCS/IdP는 (대개) 평소 운영 채널로 즉시 조치가 가능합니다.

- Cloud IAM long-lived key 회전
- GitHub fine-grained token/GitHub App credential 회전 또는 revoke
- IdP에서 HCP Terraform 접근 경로에 대한 강제 재인증/세션 리셋

여기서 핵심은 “가장 큰 blast radius를 가진 키”를 먼저 잡는 것입니다.

- Cloud admin credential이 workspace variable로 들어 있었다면 최우선
- 여러 workspace에서 공유하는 variable set에 들어 있다면 그 다음

### Wave 2: HCP Terraform 내부 자산을 재발급/재연결한다
서비스가 복구되거나, 최소한 UI/API 접근이 가능해졌을 때 해야 할 단계입니다.

- user/team/org token 전수 재발급
- agent pool token 재발급 후 agent 재기동
- workspace variables 재주입
- run task integration secret 재발급

이 Wave 2는 시간이 걸립니다. 그래서 평소에 “어떤 workspace가 어떤 외부 credential을 쓰는지”를 외부 CMDB나 Git repository에서 관리해놔야 합니다. HCP Terraform만 보고는 sensitive variable의 원래 값을 확인할 수 없기 때문입니다.[^12]

### Wave 3: state에 포함됐을 수 있는 secret을 별도로 다룬다
state는 인프라의 현재 상태를 담기 때문에, secret이 들어갈 여지가 많습니다.

- provider가 어떤 값을 state에 기록하는지
- output이 sensitive라도 실제 state raw file에 포함되는지
- data source 결과가 남는지

이건 조직/모듈/리소스별로 케이스가 달라서 일반화가 어렵습니다. 그래서 내 결론은 단순합니다.

- “state에는 secret이 들어갈 수 있다”를 전제로
- DB password, API key 같은 애플리케이션 레벨 secret은 별도 시스템(Secret Manager)에서 발급/회전하고
- Terraform은 secret value를 직접 소유하지 않는 쪽으로 설계를 이동해야 합니다.

## 정적 키를 없애는 쪽으로: Dynamic provider credentials(OIDC)로 회전 비용을 구조적으로 줄인다

사고 때마다 “어떤 키를 rotate 해야 하나요?” 리스트를 늘려가면 언젠가 런북은 실행 불가능해집니다. 런북을 살리는 방법은 회전 항목을 줄이는 쪽으로 시스템을 바꾸는 겁니다.

HCP Terraform은 cloud provider에 대해 dynamic provider credentials를 지원합니다. 핵심은 OIDC 기반의 workload identity token을 run마다 발급하고, cloud가 HCP Terraform의 public signing key로 토큰을 검증한 뒤, 짧은 수명의 credential을 발급하는 구조입니다.[^16][^17]

AWS 관점에서도 이 접근을 권장하는 문서가 있습니다. HCP Terraform run마다 OIDC token을 발급받아 long-term key를 저장/회전하지 않게 만드는 방향입니다.[^18]

여기서 중요한 건 보안 향상만이 아닙니다.

- 사고 대응에서 “회전해야 할 정적 키”가 줄어듭니다.
- SaaS의 신뢰 경계가 흔들려도, credential은 run 수명으로 제한됩니다.
- workspace 단위로 권한을 쪼개기가 쉬워집니다.

물론 “HCP Terraform이 뚫렸는데 OIDC를 믿어도 되나?”라는 반문이 가능합니다. 이건 결국 threat model 문제입니다.

- 정적 키는 유출되면 그 즉시, 그리고 별도 조치 전까지 계속 유효합니다.
- OIDC는 유출되더라도 수명이 짧고, audience/claims 조건을 cloud 쪽에서 강제할 수 있습니다.[^16]

즉, 침해 가능성을 0으로 만들지는 못하지만 “회전 비용과 피해 지속 시간”을 줄이는 구조적 선택입니다.

## 대체 플로우 설계: HCP Terraform이 멈춰도 plan/apply를 해야 하는가

여기서부터가 진짜 운영 논쟁입니다. 사고로 SaaS가 멈췄는데도 apply를 해야 한다면, 그 조직은 이미 “IaC 컨트롤 플레인”을 제품 기능처럼 운영하는 상태입니다.

대체 플로우는 보통 3가지 옵션으로 갈립니다.

### 옵션 A: apply 중단을 원칙으로 한다 (가장 안전한 기본값)
가장 정직한 접근입니다.

- Terraform 변경은 중단
- 단, 장애 대응을 위해 필요한 변경은 별도 수동 절차로 수행(Cloud 콘솔/CLI)
- IaC 복구 후 drift를 받아들이고 정리

이 옵션은 기술적으로 단순하지만, 조직이 “장애 대응도 IaC로만 한다”는 운영 철학을 갖고 있으면 실현이 어렵습니다.

### 옵션 B: break-glass로 Terraform CLI를 돌린다 (하지만 state split-brain을 감당해야 한다)
HCP Terraform이 down이면, remote backend는 사실상 사용할 수 없습니다. 그래서 사람들이 떠올리는 건 이겁니다.

- 최근 state snapshot을 가져와서
- S3 backend 같은 self-managed backend에 seed하고
- 로컬/자체 CI에서 plan/apply 수행

이 접근의 문제는 두 가지입니다.

1) “최근 state”가 항상 있지 않습니다.
- 평소에 API로 주기적 백업을 안 해두면, 다운 시점에 state를 가져올 방법이 없습니다.

2) split-brain이 생깁니다.
- HCP Terraform이 복구된 뒤, 어느 쪽이 truth인지 결정을 해야 합니다.

그래서 옵션 B는 “정말 해야 할 때만” 쓰는 runbook로 격리해야 합니다.

### 옵션 C: Terraform Enterprise 등 self-managed 컨트롤 플레인을 별도로 둔다
HashiCorp 공지에 따르면 self-managed/on-prem 제품은 이번 무단 접근 범위 밖이라고 했습니다.[^1]

그래서 일부 조직은 “HCP Terraform이 죽으면 TFE로 failover” 같은 그림을 상상합니다. 하지만 이건 생각보다 어렵습니다.

- workspace, policy, variable set, VCS connection, agent pool 등 상태 동기화가 필요
- state authoritative source를 어떤 방식으로 이중화할지 결정해야 함

내 경험상 이건 ‘DR’이라기보다 ‘이중 운영’에 가깝고, 운영 인력과 비용을 먹습니다. 다만 IaC가 매출/가용성과 직결된 조직이면 고려할 가치가 있습니다.

## 상태(state)와 런북의 핵: 평소에 state snapshot을 빼놓는가

HCP Terraform이 멈추면 “state를 당장 내려받아 다른 데로 옮기자”가 불가능해질 수 있습니다. 그래서 탈출구 runbook에서 가장 중요한 건 평시 준비입니다.

HCP Terraform은 API로 state version을 조회하고, raw state를 다운로드할 수 있게 `hosted-state-download-url`을 제공합니다.[^19][^20]

또한 조직 내 workspace 목록도 API로 조회 가능합니다.[^21]

이 두 가지를 묶으면, “조직 전체 workspace의 최신 state를 정기적으로 백업”하는 스크립트를 만들 수 있습니다.

## 실행 가능한 예시: workspace 전수 state 백업 + 증적 남기기

아래는 내가 사고 대비용으로 선호하는 형태의 백업 스크립트 골격입니다.

- 요구 조건
  - `curl`, `jq`
  - 백업 파일 암호화를 위해 `age`(또는 GPG) 중 하나
  - 백업 저장은 예시로 로컬 디스크와 S3를 같이 보여줍니다(선택)
- 입력
  - HCP Terraform token (`TFC_TOKEN`)
  - 조직명 (`TFC_ORG`)

> 주의: state 파일은 그 자체로 민감 정보일 수 있습니다. 저장 위치와 접근 제어를 먼저 확정하고 실행해야 합니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

: "${TFC_TOKEN:?Need TFC_TOKEN}"
: "${TFC_ORG:?Need TFC_ORG}"

TFC_API_BASE="https://app.terraform.io/api/v2"
BACKUP_DIR="./tfc-state-backup-$(date -u +%Y%m%dT%H%M%SZ)"
mkdir -p "$BACKUP_DIR"

auth_header=(
  --header "Authorization: Bearer ${TFC_TOKEN}"
  --header "Content-Type: application/vnd.api+json"
)

# 1) List workspaces (paginated)
next_url="${TFC_API_BASE}/organizations/${TFC_ORG}/workspaces?page%5Bnumber%5D=1&page%5Bsize%5D=100"
workspace_jsonl="${BACKUP_DIR}/workspaces.jsonl"
: > "$workspace_jsonl"

echo "[1/4] Listing workspaces..."
while [[ -n "$next_url" && "$next_url" != "null" ]]; do
  resp="$(curl -sS "${auth_header[@]}" "$next_url")"
  echo "$resp" | jq -c '.data[] | {id: .id, name: .attributes.name}' >> "$workspace_jsonl"
  next_url="$(echo "$resp" | jq -r '.links.next // empty')"
  # API가 next를 relative로 주는 경우가 있어 보수적으로 처리
  if [[ -n "$next_url" && "$next_url" != "null" && "$next_url" != https://* ]]; then
    next_url="https://app.terraform.io${next_url}"
  fi
  sleep 0.2
done

count="$(wc -l < "$workspace_jsonl" | tr -d ' ')"
echo "Found $count workspaces"

# 2) For each workspace, fetch current-state-version and download raw state
#    Uses: GET /workspaces/:workspace_id/current-state-version
#    Then downloads from hosted-state-download-url

echo "[2/4] Downloading current state for each workspace..."
while IFS= read -r ws; do
  ws_id="$(echo "$ws" | jq -r '.id')"
  ws_name="$(echo "$ws" | jq -r '.name')"

  echo "- $ws_name ($ws_id)"

  csv_url="${TFC_API_BASE}/workspaces/${ws_id}/current-state-version"
  csv_resp="$(curl -sS "${auth_header[@]}" "$csv_url")"

  # hosted-state-download-url은 state raw 다운로드용 URL
  dl_url="$(echo "$csv_resp" | jq -r '.data.attributes."hosted-state-download-url"')"
  sv_id="$(echo "$csv_resp" | jq -r '.data.id')"

  ws_dir="${BACKUP_DIR}/${ws_name}"
  mkdir -p "$ws_dir"

  echo "$csv_resp" > "${ws_dir}/current-state-version.json"

  # raw state download
  curl -sS "$dl_url" -o "${ws_dir}/state-${sv_id}.tfstate"

  # checksum for integrity
  shasum -a 256 "${ws_dir}/state-${sv_id}.tfstate" > "${ws_dir}/state-${sv_id}.tfstate.sha256"

  sleep 0.2

done < "$workspace_jsonl"

# 3) Optional: encrypt the whole backup directory into a single archive
#    age recipients file example: ./age-recipients.txt
#    Each line: age1...

echo "[3/4] Archiving..."
archive="${BACKUP_DIR}.tar.gz"
tar -czf "$archive" "$BACKUP_DIR"

if [[ -f ./age-recipients.txt ]]; then
  echo "Encrypting archive with age..."
  age -R ./age-recipients.txt -o "${archive}.age" "$archive"
  rm -f "$archive"
  echo "Encrypted archive: ${archive}.age"
else
  echo "age-recipients.txt not found; keeping plaintext archive: ${archive}"
fi

# 4) Optional: upload to S3 (requires AWS CLI configured)
# S3_BUCKET="s3://my-secure-backup-bucket/tfc-state/"
# aws s3 cp "${archive}.age" "$S3_BUCKET" --sse aws:kms

echo "[4/4] Done"
```

예상 출력은 다음 정도입니다.

```text
[1/4] Listing workspaces...
Found 42 workspaces
[2/4] Downloading current state for each workspace...
- prod-network (ws-xxxx)
- prod-app (ws-yyyy)
...
[3/4] Archiving...
Encrypting archive with age...
Encrypted archive: ./tfc-state-backup-20261214T000000Z.tar.gz.age
[4/4] Done
```

이 스크립트가 주는 운영적 가치는 단순 백업이 아닙니다.

- “HCP Terraform이 죽었을 때, 우리가 가진 마지막 truth는 무엇인가”를 결정합니다.
- break-glass 옵션 B를 선택할 수 있는 최소 조건을 충족합니다.

반대로 이게 없으면, down 순간부터 선택지는 옵션 A(정지)로 사실상 고정됩니다.

## 변수/시크릿 회전의 함정: sensitive variable은 읽을 수 없다는 전제를 런북에 박아야 한다

회전 작업을 자동화하고 싶어서 API를 만지기 시작하면, 금방 벽을 만납니다.

- sensitive로 마킹된 variable은 UI/API에서 값을 볼 수 없습니다.[^12]

이 말은 즉시 다음을 의미합니다.

- 회전 runbook은 “기존 값을 읽어서 다른 곳으로 옮기는 작업”이 될 수 없습니다.
- runbook은 “외부 source of truth에서 새로운 값을 생성/조회해서 재주입” 형태여야 합니다.

그래서 나는 runbook 설계 시 다음 원칙을 강제합니다.

- HCP Terraform workspace variable은 주입 채널로만 사용
- 실제 secret value의 authoritative store는 별도로 둠
- variable set에 공용 credential을 넣는 설계는 가능한 한 제거

특히 variable set은 blast radius를 크게 만듭니다. 한번 회전하면 여러 workspace가 동시에 영향을 받습니다. 이건 보안에는 좋을 수 있지만(일괄 차단), 운영 장애를 만들기도 합니다. 따라서 공용 variable set은 OIDC/dynamic credential처럼 “회전이 필요 없는 방향”으로 유도하는 게 낫습니다.

## 서비스 복구 후 무엇을 확인해야 하나: run history와 audit trail로 재구성

HashiCorp 공지에서 HCP Terraform 무단 접근의 범위, 어떤 데이터가 접근됐는지는 공개적으로 자세히 나오지 않습니다(영향 고객에게는 별도 통보했다고만 되어 있습니다).[^1]

그래서 서비스가 복구되면 운영자가 해야 할 일은 “추측”이 아니라 “재구성”입니다.

- workspace별 run history에서 비정상적인 run(예: 예상치 못한 commit, 예상치 못한 actor, 실행 시각)을 찾기
- audit trail 수집 파이프라인이 있었다면 해당 기간 이벤트를 별도 보관/분석

HCP Terraform은 audit trails API를 제공합니다.[^8]

여기서 포인트는 “복구 후에 보자”가 아니라 “평소에 audit trail을 외부로 빼두자”입니다. 사고 시점에 SaaS 접근이 막히면, SaaS 내부 로그만 믿고 조사하기가 어렵습니다.

## 반론과 회의론: 소수 고객만 영향이라는데 우리도 이렇게까지 해야 하나

이 지점에서 조직 내부 설득이 제일 어려워집니다.

- “영향 고객이면 통보받았을 텐데?”
- “서비스가 중단됐으니 HashiCorp가 알아서 하드닝 중 아닌가?”

하지만 운영 관점에서 이 논리에는 구멍이 있습니다.

1) 통보 기준은 vendor가 정합니다.
- “직접 영향”과 “간접 노출 가능성”은 다릅니다.
- 무엇을 ‘영향’으로 정의했는지 우리는 알 수 없습니다.

2) 우리가 지켜야 하는 건 vendor의 SLA가 아니라 우리 시스템의 신뢰입니다.
- IaC toolchain은 인프라 변경 권한을 갖습니다.
- 이번 보안 공지는 CI 공급망 이슈와 HCP Terraform 무단 접근을 함께 다룹니다. 이 조합은 조직의 리스크 모델을 바꿉니다.[^1]

3) “자동 업그레이드 중단” 권고는 결국 운영자에게 비용을 전가합니다.
- HashiCorp가 dependency lock file로 pinning하라고 권고한 배경에는, 공급망 관점에서 무심코 들어오는 변경을 차단하라는 의도가 있습니다.[^1]
- 이 지점은 예전에 정리한 [Terraform 1.17.3: Go/toolchain 업데이트가 IaC 릴리스 링을 강제하는 이유](https://daewooki.github.io/posts/terraform-patch-rollout-rings/)에서 말한 “IaC 릴리스 링”과도 연결됩니다. pinning과 단계적 rollout이 없으면 사고 때 멈출 방법이 없습니다.

결국 문제는 “이번 사건이 우리에게 직접 피해를 줬나?”가 아니라, “우리가 IaC SaaS를 단일 장애점/단일 신뢰 경계로 두고 있었나?”입니다.

## 앞으로 지켜볼 것: 복구 타이밍보다 ‘무엇을 바꿔서 복구하는가’

Status 페이지 문구는 “hardening activities in preparation for service restoration” 쪽에 힘이 실려 있습니다.[^2]

복구 시점을 맞추는 것도 중요하지만, 운영자로서 더 중요한 질문은 다음입니다.

- 복구 후에 token/session이 강제 무효화되는가
- workspace variable 접근 경로(내부 권한/감사)가 바뀌는가
- run task / agent request forwarding 같은 확장 기능이 어떤 제약과 함께 돌아오는가
- audit trail 이벤트가 누락 없이 제공되는가

그리고 CI 공급망 축의 이슈는 별개로 지속 관찰이 필요합니다. 외부 보도는 “다음 릴리스가 진짜 위험”이라는 논리를 폅니다.[^5]

이건 운영 정책으로 번역하면 간단합니다.

- provider/module 업데이트를 무조건 자동화하지 말고
- lock file과 승인 절차(내부 릴리스 링)를 두고
- 공식 배포 채널만 쓰는 것을 강제

HashiCorp도 동일한 방향의 권고를 공지에 포함했습니다.[^1]

## 지금 할 수 있는 일: 탈출구 runbook을 설계할 때의 최소 단위

여기서 말하는 “지금”은 2026-12-14 KST 기준, HCP Terraform의 상태가 어떻든 간에 조직 내부에서 바로 정리할 수 있는 항목입니다.

1) 자산 인벤토리
- workspace 목록: API로 정기 export[^21]
- workspace별 credential 유형 분류(정적 키 vs OIDC vs Vault-backed)

2) state 백업 자동화
- 조직 전수 최신 state snapshot 주기적 백업
- 백업은 암호화 + 별도 접근 제어
- 백업 성공/실패를 모니터링

3) “외부에서 끊는 차단점”을 런북에 명시
- VCS 권한 revoke 절차
- Cloud IAM key disable/revoke 절차
- IdP 세션/토큰 강제 재인증 절차

4) 회전 전략을 wave로 나누기
- Wave 0: 자동화 차단
- Wave 1: 외부 시스템 회전
- Wave 2: HCP Terraform 내부 재연결
- Wave 3: state/리소스 레벨 secret 정리

5) 정적 키 제거 로드맵을 “보안”이 아니라 “운영 연속성”으로 설명
- dynamic provider credentials(OIDC)로 이동[^16]
- 장기 키를 workspace variable에 저장하는 설계를 줄이기

내가 이번 사건을 보면서 확신하게 된 결론은, IaC SaaS는 단순한 배포 도구가 아니라 조직의 credential 경로와 state truth를 묶어버리는 컨트롤 플레인이며, 따라서 runbook은 ‘대체 실행’보다 ‘차단·회전·복구’의 순서를 먼저 설계해야 한다는 점입니다.

## 참고 자료

- [HCSEC-2026-64 - Security Update Regarding HashiCorp CI Systems (Updated: December 11, 2026)](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-11-2026/78844/1)
- [HashiCorp Services Status](https://status.hashicorp.com/)
- [HashiCorp Status incident: unauthorized access within the HCP Terraform environment](https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W)
- [‘Hold off on new releases of affected projects’: Researchers issue alert after HashiCorp breach exposes credentials](https://www.itpro.com/cyber-resilience/data-breaches/hold-off-on-new-releases-of-affected-projects-researchers-issue-alert-after-hashicorp-breach-exposes-credentials)
- [Manage API tokens for HCP Terraform](https://developer.hashicorp.com/terraform/cloud-docs/users-teams-organizations/api-tokens)
- [HCP Terraform run environment](https://docs.hashicorp.com/terraform/cloud-docs/workspaces/run/run-environment)
- [Manage variables and variable sets in HCP Terraform](https://developer.hashicorp.com/terraform/cloud-docs/variables/managing-variables)
- [HCP Terraform security model](https://developer.hashicorp.com/terraform/cloud-docs/architectural-details/security-model)
- [Workspaces API reference for HCP Terraform](https://developer.hashicorp.com/terraform/cloud-docs/api-docs/workspaces)
- [State versions API reference for HCP Terraform](https://developer.hashicorp.com/terraform/cloud-docs/api-docs/state-versions)
- [Version remote state with the HCP Terraform API](https://developer.hashicorp.com/terraform/tutorials/cloud/cloud-state-api)
- [HCP Terraform agents](https://developer.hashicorp.com/terraform/cloud-docs/agents)
- [Install and run HCP Terraform agents](https://developer.hashicorp.com/terraform/cloud-docs/agents/agents)
- [Dynamic provider credentials in HCP Terraform](https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials)
- [Use dynamic credentials with the AWS provider in HCP Terraform](https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials/aws-configuration)
- [AWS Prescriptive Guidance: Security best practices for using the Terraform AWS Provider](https://docs.aws.amazon.com/prescriptive-guidance/latest/terraform-aws-provider-best-practices/security.html)
- [Audit trails API reference for HCP Terraform](https://developer.hashicorp.com/terraform/cloud-docs/api-docs/audit-trails)
- [Audit trail tokens API reference for HCP Terraform](https://developer.hashicorp.com/terraform/cloud-docs/api-docs/audit-trails-tokens)
- [Terraform CLI authentication: terraform login](https://docs.hashicorp.com/terraform/cli/auth)

[^1]: <https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-11-2026/78844/1>
[^2]: <https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W>
[^3]: <https://status.hashicorp.com/history>
[^4]: <https://status.hashicorp.com/>
[^5]: <https://www.itpro.com/cyber-resilience/data-breaches/hold-off-on-new-releases-of-affected-projects-researchers-issue-alert-after-hashicorp-breach-exposes-credentials>
[^6]: <https://developer.hashicorp.com/terraform/cloud-docs/architectural-details/security-model>
[^7]: <https://developer.hashicorp.com/terraform/cloud-docs/users-teams-organizations/api-tokens>
[^8]: <https://developer.hashicorp.com/terraform/cloud-docs/api-docs/audit-trails>
[^9]: <https://developer.hashicorp.com/terraform/cloud-docs/api-docs/audit-trails-tokens>
[^10]: <https://docs.hashicorp.com/terraform/cli/auth>
[^11]: <https://developer.hashicorp.com/terraform/cloud-docs/variables>
[^12]: <https://developer.hashicorp.com/terraform/cloud-docs/variables/managing-variables>
[^13]: <https://developer.hashicorp.com/terraform/cloud-docs/agents/agents>
[^14]: <https://developer.hashicorp.com/terraform/cloud-docs/agents>
[^15]: <https://docs.hashicorp.com/terraform/cloud-docs/workspaces/run/run-environment>
[^16]: <https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials>
[^17]: <https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials/aws-configuration>
[^18]: <https://docs.aws.amazon.com/prescriptive-guidance/latest/terraform-aws-provider-best-practices/security.html>
[^19]: <https://developer.hashicorp.com/terraform/cloud-docs/api-docs/state-versions>
[^20]: <https://developer.hashicorp.com/terraform/tutorials/cloud/cloud-state-api>
[^21]: <https://developer.hashicorp.com/terraform/cloud-docs/api-docs/workspaces>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
