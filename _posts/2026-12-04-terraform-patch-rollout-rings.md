---
title: "Terraform 1.17.3: Go/toolchain 업데이트가 IaC 릴리스 링을 강제하는 이유"
description: "Terraform 1.17.3의 Go 빌드 버전 변경은 패치라도 TLS 신뢰·plan 계약·원격 실행 롤아웃을 운영 이벤트로 만든다."
date: 2026-12-04 06:19:54 +0900
categories: ["News", "DevOps"]
tags: ["terraform", "iac", "rollout-rings", "go-toolchain", "contract-testing", "hcp-terraform"]
render_with_liquid: false
---

## 2026-12-02에 공지된 Terraform 1.17.3의 본질: 기능 변경이 아니라 실행 바이너리 교체

2026-12-04(KST) 시점에서 확인되는 1차 소스 기준으로, HashiCorp는 2026-12-02에 Terraform v1.17.3 릴리스를 공지했고 요지는 두 가지였습니다. (1) dependency 업데이트, (2) Terraform binary를 빌드하는 Go 버전을 Go v1.26.11로 올림. 공지문 자체가 짧아서 오히려 더 위험 신호로 읽힙니다. 변경 사항을 읽고 기능 영향을 판단하기보다, 이 릴리스는 실행 파일의 기반(toolchain)이 바뀌었다는 사실만으로 운영 이벤트가 됩니다.

- [Terraform v1.17.3 released 공지](https://discuss.hashicorp.com/t/terraform-v1-17-3-released/78810)[^1]

Go v1.26.11은 Go 릴리스 히스토리 상 2026-11-10에 릴리스된 패치 버전입니다. Go 쪽 패치 릴리스는 대부분 보안/버그 픽스를 포함하고, 특히 `net/http`, `crypto/tls`, `crypto/x509`가 자주 등장합니다. 즉 Terraform 1.17.3은 Terraform의 “기능”이 아니라 Terraform이 의존하는 표준 라이브러리의 네트워크/암호 동작이 바뀔 수 있는 릴리스입니다.

- [Go Release History](https://go.dev/doc/devel/release)[^2]

Terraform 저장소에서도 “go: bump to 1.26.11” 같은 형태로 Go 버전 업데이트 PR이 존재하고, PR 코멘트에는 Go 공지/다수 CVE가 직접 연결됩니다. Terraform 1.17.3이 어떤 CVE를 해결하는지까지 공지문에 적혀 있지 않더라도, 이 클래스의 패치 릴리스가 왜 조직 내 change window를 강제하는지(보안팀/플랫폼팀이 관심을 가질 수밖에 없는지)는 충분히 설명됩니다.

- [go: Bump version to 1.26.11 (#39523)](https://github.com/hashicorp/terraform/pull/39523)[^3]

여기서 중요한 포인트는 **패치 릴리스도 운영 이벤트**라는 운영 모델입니다. IaC를 GitOps처럼 “코드만 바뀌면 된다”로 관리하는 조직일수록 Terraform core patch를 시스템 패키지 업데이트처럼 취급하는 순간, 실행 환경(특히 TLS/CA) 변화가 뒤통수를 칩니다.

이 감각은 1.17.0 릴리스 노트의 NOTES가 아주 노골적으로 보여줍니다. Terraform 1.17.0은 Go 1.26.10으로 빌드되며 “특정(침해된) intermediate CA를 더 이상 신뢰하지 않는다”는 변경을 명시했는데, 이런 변경은 Terraform language와 무관하게 네트워크가 끊깁니다.

- [Terraform 1.17.0 릴리스 노트(Go 1.26.10, CA 신뢰 변경 언급 포함)](https://github.com/hashicorp/terraform/releases?after=v0.15.4)[^4]

## Go/toolchain 업데이트가 왜 TLS/CA 신뢰 문제로 번역되는가

Terraform core는 Terraform Registry에서 provider를 다운로드하고, module source를 다운로드하고, backend가 HTTPS 기반이면 state를 읽고 쓰고, 원격 실행을 쓰면 API를 호출합니다. 이 모든 경로에서 Terraform core는 Go의 `net/http` + `crypto/tls` + `crypto/x509` 조합에 기대고 있습니다. 그래서 “Go로 빌드된 바이너리”의 업그레이드는 곧 TLS 클라이언트의 업그레이드입니다.

문제는 TLS 장애가 대부분 “내 코드가 바뀌어서”가 아니라 “상대가/중간이/신뢰체인이 바뀌어서” 발생한다는 점입니다.

- 회사 프록시/SSL inspection 장비가 중간에서 인증서를 재발급한다.
- private CA를 쓰는데 중간 인증서 체인이 애매하거나, 운영 중에 교체가 발생한다.
- 사내 Git 서버, Artifactory, private module registry, Terraform Enterprise/HCP Terraform endpoint 등에 특정 CA 체인이 강하게 결합돼 있다.

Go의 인증서 루트 로딩은 플랫폼별로도 민감합니다. `SSL_CERT_FILE`, `SSL_CERT_DIR`로 root를 오버라이드할 수 있고, macOS/Windows처럼 시스템 API를 통한 검증을 기본으로 쓰는 플랫폼에서는 오버라이드의 의미가 더 복잡해집니다. 같은 Terraform 버전이라도 실행 OS/런타임 이미지가 바뀌면 “어제는 되던 init이 오늘은 실패”가 됩니다.

- [Go crypto/x509 문서(SystemCertPool, SSL_CERT_FILE/SSL_CERT_DIR 동작)](https://pkg.go.dev/crypto/x509)[^5]

여기에 Go 패치 릴리스에서 자주 나오는 변화가 보안/취약점 대응입니다. 1.26.11 자체는 릴리스 히스토리에서 `net/http`, `crypto/tls` 등 여러 패키지의 수정이 포함되어 있다고만 요약하지만, 운영 관점에서는 그것으로 충분합니다. 네트워크 계층의 보안 픽스는 “정상 트래픽을 거부하도록 강화”를 포함할 때가 많고, 이런 종류의 강화는 대개 레거시 TLS 종단이나 중간자 장비부터 먼저 깨집니다.

- [Go 1.26.11 릴리스(2026-11-10) 요약](https://go.dev/doc/devel/release)[^2]

이런 이유로 나는 Terraform core의 patch를 올릴 때마다 다음을 “필수 smoke test”로 둡니다.

1) provider download 경로: `registry.terraform.io` 또는 내부 mirror
2) module download 경로: Git HTTPS, SSH, 사내 Git
3) backend 경로: S3/GCS/AzureRM/HTTP/Terraform Cloud/Enterprise remote backend 등
4) 원격 실행 경로: HCP Terraform/Enterprise API

테스트 자체는 복잡할 필요가 없습니다. 중요한 건 “TLS handshake가 되는지”를 Terraform이 실제로 쓰는 클라이언트로 확인하는 것입니다.

아래는 내 쪽에서 쓰는 형태의 preflight 스크립트 예시입니다. 핵심은 `terraform init`를 **backend=false**로 돌려 네트워크 의존성을 provider/module 쪽으로만 좁히고, 별도의 job에서 backend init을 한 번 더 검증하는 방식입니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

# 의존성
# - Terraform v1.17.3
# - bash

TF="${TF:-terraform}"
ROOTS=(
  "infra/envs/dev"
  "infra/envs/stage"
  "infra/envs/prod"
)

for dir in "${ROOTS[@]}"; do
  echo "[preflight] ${dir}"
  (
    cd "${dir}"

    # lockfile이 CI에서 슬쩍 바뀌는 순간을 막는다.
    # init이 lockfile을 고치려고 한다면 '이미 뭔가가 달라졌다'는 뜻.
    ${TF} init -backend=false -lockfile=readonly -no-color

    # provider schema 로딩까지는 가게 해서 plugin 실행/동적 로딩을 건드린다.
    ${TF} providers schema -json >/dev/null
  )
done

echo "[preflight] OK"
```

이 스크립트는 “provider 다운로드가 성공하는가”만 확인하는 것처럼 보이지만, Go/toolchain 업데이트의 첫 번째 폭발 지점이 정확히 여기입니다. CA 체인 문제, 프록시 MITM 문제, `net/http` 계열 동작 변경이 가장 먼저 터지는 경로가 init이기 때문입니다.

## plan/apply 결과 차이를 계약으로 고정하는 방법: JSON을 고정하고, 테스트를 CI 자산으로 만든다

Terraform patch 업그레이드에서 또 하나의 자주 터지는 지점은 “plan이 달라졌다”입니다. 여기서 말하는 plan 차이는 꼭 리소스 변경이 아니라, JSON 출력/로그 메시지/표현 방식/정렬 방식 같은 “소비자 입장에서의 계약”을 포함합니다. 나는 이미 예전에 plan JSON의 `format_version`을 계약으로 다루는 쪽을 정리해 둔 적이 있는데, 이번 1.17.3 같은 릴리스는 그 필요성이 더 커집니다.

- [Terraform plan JSON: format_version 계약과 소비자 테스트](https://daewooki.github.io/posts/terraform-plan-json-format-version-contract/)

Terraform은 공식 문서에서 plan/state를 JSON으로 출력할 때 `format_version`을 포함하고, minor 버전이 증가할 수 있으며, forward-compatible하게 unknown field를 무시하라고 말합니다. 즉 소비자가 “고정된 스키마”를 기대하면 안 된다는 뜻이면서 동시에, 소비자가 스스로 계약 범위를 좁혀 테스트해야 한다는 의미입니다.

- [Terraform JSON output format 문서](https://developer.hashicorp.com/terraform/internals/json-format)[^6]

Terraform CLI 튜토리얼에서도 plan JSON에 `terraform_version`과 `format_version`이 들어가며, apply 시 동일한 버전을 쓰는 것이 안전하다는 뉘앙스를 분명히 줍니다. plan file(binary)은 opaque 포맷이고 내부적으로 Terraform 버전 정보가 붙어 있기 때문에, plan/apply를 서로 다른 runner 이미지에서 수행하는 조직일수록 “patch 릴리스가 곧 파이프라인 장애”로 번역됩니다.

- [Create a Terraform plan 튜토리얼(plan JSON의 terraform_version/format_version)](https://developer.hashicorp.com/terraform/tutorials/cli/plan)[^7]
- [terraform plan command reference(-out은 opaque format)](https://developer.hashicorp.com/terraform/cli/commands/plan)[^8]

내가 쓰는 접근은 두 겹입니다.

1) **plan/apply 계약 테스트**: plan 결과(리소스 액션/교체 여부/민감한 필드 제외한 핵심 속성)를 “golden file”로 고정하고, Terraform core 업그레이드 시 diff를 강제한다.
2) Terraform 자체 테스트 러너(`terraform test`)를 이용해 “출력 포맷”이 아니라 “의도”를 검증한다.

Terraform test는 module 작성자용으로 소개되지만, root module에도 적용할 수 있고, `plan`/`apply`를 run block 단위로 실행하며 조건(assertion)을 걸 수 있습니다. 무엇보다 이 테스트는 팀이 합의한 계약을 코드로 남길 수 있다는 점이 큽니다.

- [terraform test command reference](https://developer.hashicorp.com/terraform/cli/commands/test)[^9]
- [Terraform Tests 문서](https://developer.hashicorp.com/terraform/language/tests)[^10]

### 실행 가능한 수준의 “plan 계약 테스트” 구성

아래 예시는 cloud 계정 없이도 파이프라인에서 그대로 실행되는 시나리오를 잡았습니다. 현실 조직에서 Terraform을 “리소스 생성”뿐 아니라, 배포 파이프라인에 넘길 artifact(정책 JSON, 설정 파일, 패키징 결과)를 만들기 위해 쓰는 경우가 많고, 이런 구성은 plan/apply 결과의 안정성이 특히 중요합니다.

구성 목표:

- provider는 `hashicorp/local`, `hashicorp/archive`를 사용
- local file과 zip artifact를 생성
- Terraform 업그레이드 전후에 plan JSON의 핵심 요약이 동일한지 비교

#### 1) versions.tf

```hcl
terraform {
  required_version = "= 1.17.3"

  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
    archive = {
      source  = "hashicorp/archive"
      version = "~> 2.6"
    }
  }
}
```

`required_version`을 = 로 고정한 이유는 단순합니다. patch도 운영 이벤트라면, 파이프라인은 버전을 “허용”하는 게 아니라 “선언”해야 합니다. 버전 허용은 rollout ring의 바깥 경계에서만 의미가 있고, 링 내부의 실행은 고정이 맞습니다.

버전 제약이 왜 이 정도로 단단해야 하는지는 예전에 1.16.x 업그레이드 때도 비슷한 취지로 정리했습니다.

- [Terraform 1.16.2 업그레이드 체크리스트: 버전 고정만으로는 부족하다](https://daewooki.github.io/posts/terraform-1-16-2-upgrade-window-checklist/)

#### 2) main.tf (artifact 생성)

```hcl
locals {
  app_name = "internal-policy-bundle"
  out_dir  = "${path.module}/.out"
}

resource "local_file" "policy" {
  filename = "${local.out_dir}/policy.json"

  # 예시는 단순하지만, 실제로는 IAM policy / OPA bundle metadata 같은 걸 여기서 만든다.
  content = jsonencode({
    version = 1
    name    = local.app_name
    rules = [
      {
        id     = "deny-public-s3"
        effect = "deny"
      }
    ]
  })
}

data "archive_file" "bundle" {
  type        = "zip"
  source_file = local_file.policy.filename
  output_path = "${local.out_dir}/${local.app_name}.zip"
}

output "bundle_path" {
  value = data.archive_file.bundle.output_path
}

output "bundle_sha256" {
  value = data.archive_file.bundle.output_sha256
}
```

이 코드는 실제 조직에서도 흔히 나오는 형태입니다.

- policy JSON을 Terraform으로 렌더링
- zip으로 묶어 다른 시스템(배포 파이프라인, 보안 스캐너, 아티팩트 저장소)에 전달

이 패턴에서 Terraform patch는 “artifact 내용이 달라지지 않는지”가 핵심 계약이 됩니다.

#### 3) plan JSON을 요약해 golden file로 고정

`terraform show -json` 출력 전체를 그대로 고정하면 너무 자주 깨집니다. 그래서 나는 jq로 요약을 만듭니다. 아래는 리소스 변경(action), 교체(replace), outputs의 key 정도만 보되, 값 자체는 민감하거나 환경 의존적일 수 있어 제외하는 스타일입니다.

`scripts/plan_contract.jq`:

```jq
{
  terraform_version: .terraform_version,
  format_version: .format_version,

  resource_actions: (
    (.resource_changes // [])
    | map({
        address: .address,
        mode: .mode,
        type: .type,
        name: .name,
        actions: .change.actions,
        replace_paths: (.change.replace_paths // [])
      })
    | sort_by(.address)
  ),

  outputs: (
    (.planned_values.outputs // {})
    | keys
    | sort
  )
}
```

`Makefile`:

```makefile
TF ?= terraform
OUT := .out

.PHONY: init
init:
	$(TF) init -lockfile=readonly

.PHONY: plan-json
plan-json: init
	mkdir -p $(OUT)
	$(TF) plan -out=$(OUT)/tfplan.bin
	$(TF) show -json $(OUT)/tfplan.bin > $(OUT)/tfplan.json

.PHONY: contract
contract: plan-json
	jq -f scripts/plan_contract.jq $(OUT)/tfplan.json > $(OUT)/tfplan.contract.json
	@echo "wrote $(OUT)/tfplan.contract.json"

.PHONY: contract-verify
contract-verify: contract
	@diff -u contracts/tfplan.contract.json $(OUT)/tfplan.contract.json
	@echo "contract OK"
```

최초 1회는 아래처럼 baseline을 만듭니다.

```bash
make contract
cp .out/tfplan.contract.json contracts/tfplan.contract.json
```

이후 Terraform patch 업그레이드(예: 1.17.2 → 1.17.3)를 하면 `make contract-verify`가 실패할 수 있고, 실패는 “검토해야 할 변경”으로 강제됩니다. 이때 변경이 (a) Terraform 버전 문자열만 바뀐 것인지, (b) action이 바뀐 것인지, (c) replace_paths가 바뀐 것인지가 한 번에 보입니다.

여기서 핵심은, plan 계약 테스트는 “plan이 바뀌면 안 된다”가 아니라 “plan이 바뀌면 반드시 리뷰 이벤트가 된다”에 가깝습니다.

### terraform test로 “의도”를 고정

plan JSON 계약 테스트는 파이프라인/툴링 소비자에 대한 계약이고, terraform test는 IaC의 의도에 대한 계약입니다. 예를 들어 위 artifact 예시는 apply 후에 파일이 존재하고 zip이 생성됐으며 output이 비어 있지 않다는 것을 테스트로 고정할 수 있습니다.

`tests/artifact.tftest.hcl`:

```hcl
run "apply_and_assert" {
  command = apply

  assert {
    condition     = output.bundle_path != ""
    error_message = "bundle_path must not be empty"
  }

  assert {
    condition     = output.bundle_sha256 != ""
    error_message = "bundle_sha256 must not be empty"
  }
}
```

실행:

```bash
terraform test -no-color
```

예상 출력(성공 시):

```text
1 passed, 0 failed.
```

이 방식은 “plan 출력 형식이 바뀌었다” 같은 변화에 덜 민감하고, 대신 “정말로 apply가 기대한 결과를 만들었는지”에 집중할 수 있습니다.

## provider 잠금, plugin cache, mirror: Terraform core 변경과 provider 공급망을 분리한다

Terraform core patch 업그레이드가 무서운 이유는 흔히 두 가지가 동시에 움직이기 때문입니다.

- Terraform core 자체 변경(이번 케이스는 Go/toolchain)
- provider 설치/해석 변경(의도치 않은 provider 업그레이드, OS/arch별 checksum 추가 등)

이 둘을 분리하지 않으면, 장애가 났을 때 원인을 좁히기가 거의 불가능해집니다.

### 1) `.terraform.lock.hcl`을 “팀의 실행 계약”으로 취급

Terraform의 dependency lock file은 provider 선택과 checksum을 기록합니다. Terraform은 `terraform init` 때 lock file을 생성/업데이트하고, 이 파일을 VCS에 커밋하라고 명시합니다.

- [Dependency Lock File 문서](https://developer.hashicorp.com/terraform/language/files/dependency-lock)[^11]

운영에서 중요한 포인트는 두 가지입니다.

1) CI에서 lock file이 바뀌면 즉시 실패해야 한다.
2) “내 노트북(macOS)에서 만든 lock file”이 “apply가 도는 linux runner”의 checksum을 포함하도록 강제해야 한다.

1)은 `terraform init -lockfile=readonly`로 강제할 수 있습니다.

- [terraform init -lockfile=readonly 문서](https://developer.hashicorp.com/terraform/cli/commands/init)[^12]

2)는 `terraform providers lock -platform=...`로 pre-populate할 수 있습니다.

- [terraform providers lock command reference(-platform)](https://developer.hashicorp.com/terraform/cli/commands/providers/lock)[^13]

내 경험상 이 두 개를 제대로 걸어두면 Terraform core patch 업그레이드가 “provider 업그레이드 사고”로 번지는 빈도가 확 줄어듭니다.

### 2) plugin cache는 속도 최적화가 아니라 롤아웃 제어 포인트다

Terraform CLI config에는 `plugin_cache_dir`가 있고, 환경 변수 `TF_PLUGIN_CACHE_DIR`로도 켤 수 있습니다. 캐시는 Terraform이 provider를 다운로드한 뒤 공유 디렉터리에 보관하고, 다음 init에서 재사용하는 구조입니다.

- [Terraform CLI configuration file(plugin_cache_dir, TF_PLUGIN_CACHE_DIR)](https://docs.hashicorp.com/terraform/cli/config/config-file)[^14]

보통은 “init 빨라진다” 정도로만 이야기하는데, 운영에서는 캐시가 rollout ring 설계의 일부가 됩니다.

- ring 0(카나리) runner만 새로운 Terraform core(1.17.3)를 설치한다.
- 하지만 provider 공급(다운로드/서명검증/압축해제)은 기존 캐시/미러를 그대로 쓴다.

이렇게 하면 1.17.3에서 문제가 터졌을 때 “Go/toolchain 문제인지, provider 공급망 문제인지”를 분리하기 쉬워집니다.

다만 HashiCorp 문서에서도 경고하듯 plugin cache는 concurrency safe를 보장하지 않습니다. 여러 init이 동시에 도는 CI runner에서 공유 캐시를 쓸 때는 lock 전략(예: runner 단위 분리, job 단위 분리)을 별도로 잡아야 합니다.

- [Terraform CLI config: plugin cache 주의사항(동시성/삭제 정책)](https://docs.hashicorp.com/terraform/cli/config/config-file)[^14]

### 3) filesystem/network mirror는 “링 내부 표준 런타임”을 만든다

조직이 성숙해질수록 provider 다운로드를 공용 인터넷에 의존하지 않게 됩니다. 이때 `terraform providers mirror`로 mirror 디렉터리를 구성하고, CLI config의 `provider_installation`으로 mirror를 강제할 수 있습니다.

- [terraform providers mirror command reference](https://docs.hashicorp.com/terraform/cli/commands/providers/mirror)[^15]
- [CLI config: provider_installation](https://docs.hashicorp.com/terraform/cli/config/config-file)[^14]

이걸 rollout ring 관점으로 보면, “새 Terraform core를 설치하는 것”과 “새 provider zip을 mirror에 반영하는 것”을 서로 다른 change로 나눌 수 있습니다. 결국 IaC에서 가장 비싼 비용은 장애 자체가 아니라 장애 원인 분석 시간인데, 이 구조가 그 시간을 줄여줍니다.

## 원격 실행(HCP Terraform/Terraform Enterprise)에서는 링이 더 노골적으로 필요해진다

로컬 실행은 그래도 “내가 설치한 terraform 바이너리”가 전부라서 단순합니다. HCP Terraform/Terraform Enterprise의 remote operations로 들어가면 얘기가 달라집니다.

HCP Terraform은 disposable worker 환경에서 Terraform runs를 수행하는 실행 플랫폼이고, 로컬 CLI는 remote workspace에 대해 사실상 API client처럼 동작합니다.

- [HCP Terraform run environment](https://docs.hashicorp.com/terraform/enterprise/workspaces/run/run-environment)[^16]
- [Remote operations in HCP Terraform](https://developer.hashicorp.com/terraform/cloud-docs/workspaces/run/remote-operations)[^17]

이 모델에서 Terraform patch 업그레이드는 다음 중 하나로 나타납니다.

- workspace가 사용하는 Terraform version을 바꾸는 설정 변경
- agent execution mode를 쓰는 경우, agent 이미지/호스트의 Terraform 버전 변경

Terraform Enterprise 쪽 문서에는 workspace 설정에 “Terraform version” 항목이 명시되어 있습니다.

- [Terraform Enterprise workspace settings(Terraform version)](https://developer.hashicorp.com/terraform/enterprise/workspaces/settings)[^18]

또한 workspace 생성/버전 설정을 API로 다루는 가이드도 존재합니다. 즉 조직이 정말로 링을 구현하려면, UI 클릭이 아니라 API/코드로 “어떤 링이 어떤 Terraform 버전을 쓰는지”를 선언하고 drift를 감시해야 합니다.

- [워크스페이스 Terraform 버전 설정 API 가이드](https://support.hashicorp.com/hc/en-us/articles/4407663318035-How-to-set-a-Workspace-Terraform-version-using-the-API)[^19]

내가 보는 원격 실행에서의 링 설계 포인트는 세 가지입니다.

### 1) 링의 단위는 “workspace/project”가 된다

HCP Terraform에는 Projects 개념이 있고, execution mode(Remote/Agent 등)가 분리됩니다.

- [HCP Terraform Projects 문서](https://docs.hashicorp.com/terraform/cloud-docs/projects)[^20]

링을 구현할 때 가장 쉬운 방법은, prod/non-prod를 나누는 것에서 한 단계 더 나아가 “Terraform core 버전 후보를 먼저 굴리는 workspace 묶음”을 별도로 두는 것입니다. 링 0에서 1.17.3을 붙이고, 링 1은 1.17.2를 유지한 채로 계약 테스트/네트워크 스모크를 통과시키고, 이후에 workspace 버전을 이동시키는 흐름이 됩니다.

### 2) TLS/CA 문제는 remote worker/agent 이미지에서 먼저 터진다

로컬에서 `terraform init`이 되더라도 remote worker에서는 실패할 수 있습니다. 이유는 간단합니다.

- OS 이미지의 CA bundle이 다름
- 프록시 환경변수/네트워크 egress 경로가 다름
- 기업 환경에서는 remote worker가 통과해야 하는 보안 장비가 더 많음

Go의 x509 루트 로딩이 환경변수/플랫폼 API에 영향을 받는다는 사실은 “어디서 실행되느냐”가 곧 신뢰체인이란 뜻입니다.

- [Go crypto/x509: SSL_CERT_FILE/SSL_CERT_DIR과 플랫폼 API 상호작용](https://pkg.go.dev/crypto/x509)[^5]

그래서 Terraform patch 업그레이드를 로컬에서만 검증하고 remote로 올리는 건, 내가 보기에는 반쪽짜리 검증입니다.

### 3) provider 잠금/캐시/미러를 remote 실행까지 끌고 들어가야 한다

remote worker는 “일관된 run environment”를 장점으로 내세우지만, 그 일관성은 “HashiCorp가 제공하는 기본 환경”에 대한 일관성입니다. 조직의 실행 계약(어떤 provider zip을 신뢰하는가, 어떤 mirror를 쓰는가, 어떤 lock file을 적용하는가)은 여전히 별도 설계가 필요합니다.

여기서 `.terraform.lock.hcl`과 `-lockfile=readonly` 같은 메커니즘이 링의 경계선이 됩니다. 링 0에서 lock file 업데이트가 발생했다면, 그 자체가 릴리스 이벤트가 됩니다.

## “패치라서 안전”에 대한 반론: 전부 틀린 말은 아니고, 전제가 다르다

Terraform 문서에는 version constraint 예시로 `~> 1.7.5` 같은 형태를 들면서 “patch version updates should be non-disruptive”라는 문장을 넣습니다. 이 말이 의미하는 바는 Terraform이 semantic versioning 약속을 지키려 한다는 것이고, Terraform language/CLI UX 관점에서 많은 경우 사실입니다.

- [Terraform 버전 관리 튜토리얼(패치 업데이트 비파괴 기대)](https://docs.hashicorp.com/terraform/tutorials/configuration-language/versions)[^21]

하지만 이 전제는 “Terraform binary가 수행하는 외부 세계와의 통신”을 다 포함하지 않습니다.

- Go/toolchain 업데이트로 TLS 핸드셰이크가 바뀐다.
- CA 신뢰가 바뀌어 특정 인증서 체인이 갑자기 거부된다.
- `terraform version -json` 같은 출력 JSON이 필드 추가로 바뀐다. 실제로 terraform-json 라이브러리에서도 version output에 `format_version`이 v1.17에서 추가됐음을 코드로 명시합니다.

- [terraform-json VersionOutput: format_version이 v1.17에서 추가](https://github.com/hashicorp/terraform-json/blob/main/version.go)[^22]
- [terraform version -json 문서](https://docs.hashicorp.com/terraform/cli/commands/version)[^23]

따라서 “patch는 안전”은 Terraform 내부 기능에 대한 기대이고, IaC 운영에 대한 기대가 되려면 링/계약/실행환경을 같이 설계해야 합니다.

## 1.17.3을 계기로 내가 바꾼 운영 단위: 릴리스 링 + 계약 테스트 + 실행환경 고정

이번 1.17.3은 공지문이 짧습니다. dependency 업데이트 + Go 1.26.11로 빌드. 하지만 그 짧음 때문에 오히려 결론이 선명해집니다.

- Terraform core patch도 결국 “새 바이너리 배포”다.
- 새 바이너리는 곧 TLS 클라이언트가 바뀐다는 뜻이다.
- TLS 클라이언트가 바뀌면 CA 신뢰/프록시/레거시 종단에서 장애가 날 수 있다.

그래서 나는 Terraform patch 업그레이드를 다음 단위로 처리하게 됐습니다.

1) 링 0에서만 새 Terraform binary로 preflight (`init -backend=false -lockfile=readonly`)를 먼저 돌린다.
2) plan 계약 테스트(plan JSON 요약 diff)로 “변경을 리뷰 이벤트”로 만든다.
3) terraform test로 “의도”를 고정한다.
4) provider lock은 `terraform providers lock -platform=...`로 CI/원격 실행 플랫폼까지 미리 채운다.
5) 원격 실행(HCP Terraform/Enterprise)은 workspace Terraform version을 링 단위로 분리하고, API로 drift를 감시한다.

정리하면, Terraform 1.17.3 같은 릴리스는 기능 릴리스가 아니어도 **Go/toolchain** 변경만으로 조직에 rollout ring을 강제하는 순간이 되고, 링이 없으면 결국 연말 동결 같은 이벤트에서 패치 하나가 배포 파이프라인 전체의 리스크로 부풀어 오릅니다. 이런 구조에서는 “패치라서 안전”이 아니라 “패치라서 더 자주 오니 자동화된 링이 필요”로 결론이 바뀝니다.

## 참고 자료

- [Terraform v1.17.3 released 공지](https://discuss.hashicorp.com/t/terraform-v1-17-3-released/78810)
- [Go Release History](https://go.dev/doc/devel/release)
- [go: Bump version to 1.26.11 (#39523)](https://github.com/hashicorp/terraform/pull/39523)
- [Terraform 1.17.0 릴리스 노트(Go 1.26.10, CA 신뢰 변경 언급 포함)](https://github.com/hashicorp/terraform/releases?after=v0.15.4)
- [Go crypto/x509 문서(SystemCertPool, SSL_CERT_FILE/SSL_CERT_DIR)](https://pkg.go.dev/crypto/x509)
- [Terraform JSON output format 문서](https://developer.hashicorp.com/terraform/internals/json-format)
- [Create a Terraform plan 튜토리얼](https://developer.hashicorp.com/terraform/tutorials/cli/plan)
- [terraform plan command reference](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [terraform init command reference](https://developer.hashicorp.com/terraform/cli/commands/init)
- [Dependency Lock File 문서](https://developer.hashicorp.com/terraform/language/files/dependency-lock)
- [terraform providers lock command reference](https://developer.hashicorp.com/terraform/cli/commands/providers/lock)
- [Terraform CLI configuration file(plugin_cache_dir, provider_installation)](https://docs.hashicorp.com/terraform/cli/config/config-file)
- [terraform providers mirror command reference](https://docs.hashicorp.com/terraform/cli/commands/providers/mirror)
- [terraform test command reference](https://developer.hashicorp.com/terraform/cli/commands/test)
- [Terraform Tests 문서](https://developer.hashicorp.com/terraform/language/tests)
- [HCP Terraform run environment](https://docs.hashicorp.com/terraform/enterprise/workspaces/run/run-environment)
- [Remote operations in HCP Terraform](https://developer.hashicorp.com/terraform/cloud-docs/workspaces/run/remote-operations)
- [Terraform Enterprise workspace settings(Terraform version)](https://developer.hashicorp.com/terraform/enterprise/workspaces/settings)
- [워크스페이스 Terraform 버전 설정 API 가이드](https://support.hashicorp.com/hc/en-us/articles/4407663318035-How-to-set-a-Workspace-Terraform-version-using-the-API)
- [Terraform 버전 관리 튜토리얼](https://docs.hashicorp.com/terraform/tutorials/configuration-language/versions)
- [terraform-json VersionOutput: format_version이 v1.17에서 추가](https://github.com/hashicorp/terraform-json/blob/main/version.go)
- [terraform version -json 문서](https://docs.hashicorp.com/terraform/cli/commands/version)
- [Terraform 1.16.2 업그레이드 체크리스트: 버전 고정만으로는 부족하다](https://daewooki.github.io/posts/terraform-1-16-2-upgrade-window-checklist/)
- [Terraform 1.16.1 import/panic 버그와 IaC 파이프라인 방어](https://daewooki.github.io/posts/terraform-import-panic-pipeline-guardrails/)
- [Terraform plan JSON: format_version 계약과 소비자 테스트](https://daewooki.github.io/posts/terraform-plan-json-format-version-contract/)
- [Terraform 1.17 RC2: provider 요구사항 변수화와 minimal refresh](https://daewooki.github.io/posts/terraform-provider-requirements-minimal-refresh/)
- [Grafana의 운영 단위를 대시보드에서 Notebooks로 옮기는 법](https://daewooki.github.io/posts/grafana-cross-dashboard-variables-notebooks-ops/)

[^1]: <https://discuss.hashicorp.com/t/terraform-v1-17-3-released/78810>
[^2]: <https://go.dev/doc/devel/release>
[^3]: <https://github.com/hashicorp/terraform/pull/39523>
[^4]: <https://github.com/hashicorp/terraform/releases?after=v0.15.4>
[^5]: <https://pkg.go.dev/crypto/x509>
[^6]: <https://developer.hashicorp.com/terraform/internals/json-format>
[^7]: <https://developer.hashicorp.com/terraform/tutorials/cli/plan>
[^8]: <https://developer.hashicorp.com/terraform/cli/commands/plan>
[^9]: <https://developer.hashicorp.com/terraform/cli/commands/test>
[^10]: <https://developer.hashicorp.com/terraform/language/tests>
[^11]: <https://developer.hashicorp.com/terraform/language/files/dependency-lock>
[^12]: <https://developer.hashicorp.com/terraform/cli/commands/init>
[^13]: <https://developer.hashicorp.com/terraform/cli/commands/providers/lock>
[^14]: <https://docs.hashicorp.com/terraform/cli/config/config-file>
[^15]: <https://docs.hashicorp.com/terraform/cli/commands/providers/mirror>
[^16]: <https://docs.hashicorp.com/terraform/enterprise/workspaces/run/run-environment>
[^17]: <https://developer.hashicorp.com/terraform/cloud-docs/workspaces/run/remote-operations?trk=article-ssr-frontend-pulse_little-text-block>
[^18]: <https://developer.hashicorp.com/terraform/enterprise/workspaces/settings>
[^19]: <https://support.hashicorp.com/hc/en-us/articles/4407663318035-How-to-set-a-Workspace-Terraform-version-using-the-API>
[^20]: <https://docs.hashicorp.com/terraform/cloud-docs/projects>
[^21]: <https://docs.hashicorp.com/terraform/tutorials/configuration-language/versions>
[^22]: <https://github.com/hashicorp/terraform-json/blob/main/version.go>
[^23]: <https://docs.hashicorp.com/terraform/cli/commands/version>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
