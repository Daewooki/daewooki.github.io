---
title: "Linode Cloud Manager/API 장애가 드러낸 컨트롤플레인 SLO와 자동화 방어선"
description: "프로덕션이 살아있어도 Cloud Manager/API가 죽으면 IaC와 오토스케일링이 멈춥니다. SLO 분리, 502 흡수, 상태페이지 기반 런북 전환을 정리합니다."
date: 2027-01-01 09:37:26 +0900
categories: ["News", "Cloud"]
tags: ["control-plane", "iac", "terraform", "circuit-breaker", "statuspage", "slo"]
render_with_liquid: false
---

## 2026-12-29 Linode Cloud Manager/API 장애 타임라인: 데이터플레인은 살아있었다

Linode Status의 사고 보고서에 따르면, 2026-12-29에 Compute Linode API와 Infrastructure primary database server에서 장애가 발생했고 고객은 API 요청에서 502를 경험했습니다. 근본 원인 서술은 특정 제품명이 아니라 **open source database software issue**로 표현되어 있으며, 트리거는 2026-12-02에 수행된 테이블 변경과 이후 update/delete 활동이 누적되며 테이블이 bad state로 들어간 것으로 정리돼 있습니다. DB를 16:47 UTC에 재시작하면서 완화됐고, 기존 인스턴스는 영향이 없었다고 명시돼 있습니다.[^1]

핵심 이벤트를 UTC와 KST로 같이 적으면 다음과 같습니다(한국은 UTC+9).

- 2026-12-29 16:00 UTC 전후(= 2026-12-30 01:00 KST 전후): Compute Linode API / Infrastructure primary DB 장애 시작으로 서술[^1]
- 2026-12-29 16:29 UTC(= 01:29 KST): Statuspage에 “Service Issue - Cloud Manager and API” 게시(Investigating)[^2]
- 2026-12-29 16:47 UTC(= 01:47 KST): DB restart로 완화(mitigated)[^1]
- 2026-12-29 17:54 UTC(= 02:54 KST): “correct the issue” 후 Monitoring 전환[^2]
- 2026-12-29 21:24 UTC(= 06:24 KST): Resolved[^2]
- 2026-12-30 16:10 UTC(= 2026-12-31 01:10 KST): Postmortem 게시(Edited)[^2]

여기서 애매한 부분이 하나 있습니다. 내가 확인하려던 1차 소스는 사용자가 준 사건 URL(incident detail page)이었는데, 이 글을 쓰는 과정에서 도구가 해당 URL을 직접 열지 못했습니다(접근 불가 오류). 대신 같은 Statuspage의 사건 히스토리 화면과, 내용이 그대로 복제된 캐시/아카이브(3rd party)가 제공하는 사건 본문을 교차 확인해 사실 관계를 맞췄습니다.[^2]

이 사건이 글감인 이유는 두 가지입니다.

1) **프로덕션 워크로드(데이터플레인)는 살아있었는데**, 운영 자동화가 의존하는 Cloud Manager/API(관리면·컨트롤플레인)가 무너졌다는 점.
2) DB 소프트웨어 버그 자체보다도, “과거의 테이블 변경(2026-12-02)”이 시간이 지난 뒤 트리거로 연결됐다는 점.

둘 다 시스템을 설계할 때 “가용성”을 단일 숫자로 다루면 놓치기 쉬운 함정입니다.

## “컨트롤플레인 장애”는 런타임을 바로 죽이지 않지만, 변화(automation)를 죽입니다

이 사고 보고서에 “Existing cloud instances were not impacted”라고 적혀 있습니다. 즉 인스턴스가 죽거나 네트워크가 끊긴 장애가 아니라, 관리 API와 포털이 의존하는 DB 계층이 장애를 일으켜서 API가 502로 무너진 케이스에 가깝습니다.[^1]

이 패턴은 Kubernetes를 운영해 본 팀이면 직관적으로 이해합니다. control plane(API server/etcd/scheduler)가 망가지면 새 Pod scheduling이나 변경 API 호출이 멈추지만, 이미 실행 중인 Pod는 계속 돌아갈 수 있습니다. Kubernetes 공식/커뮤니티 문서에서도 control plane과 data plane을 분리해서 고가용성을 설계하라고 반복합니다.[^3]

Linode의 Cloud Manager/API도 같은 식으로 봐야 합니다.

- data plane: 이미 떠 있는 Linode instance, 이미 붙은 IP, 이미 설정된 NodeBalancer/방화벽 규칙, 이미 구성된 DNS 레코드
- control/management plane: 인스턴스 생성/삭제/재부팅, LKE cluster/node pool 증감, 방화벽 변경, 키/토큰 발급, 상태 조회(automation polling), Terraform apply, 오토스케일링(새 노드 증설) 등

컨트롤플레인이 죽으면 “지금 트래픽”은 살아있을 수 있습니다. 대신 다음이 멈춥니다.

- IaC: plan/apply/destroy, drift remediation
- 오토스케일링: scale out 시점에 새 인스턴스를 못 띄움
- 운영 자동화: 이미지 롤링, 장애 시 재프로비저닝, 보안 패치, 단기 capacity burst
- 관측/운영: API 기반 인벤토리 수집, 비용/태그 정리 작업

결국 사용자가 느끼는 장애는 “지금 5xx가 나느냐”가 아니라 “30분 뒤 트래픽이 늘 때 확장할 수 있느냐”, “장애 대응이 더 악화되느냐”로 바뀝니다.

내가 예전에 Confluent Cloud sign-up 장애를 control plane 관점에서 정리했을 때도 결론은 같았습니다. 온보딩/관리면의 가용성은 data plane과 다른 성질의 위험을 만든다는 점입니다: [Confluent Cloud sign-up 장애가 보여준 온보딩 control plane의 실제 가용성](https://daewooki.github.io/posts/confluent-cloud-signup-control-plane-outage/)

## 사건의 트리거가 “한 달 전 테이블 변경”이었다는 점이 주는 교훈

Linode의 서술은 조심스럽습니다.

- 원인: open source database software issue[^1]
- 트리거: 2026-12-02에 altered 된 테이블, 이후 update/delete가 누적되며 bad state로 진입[^1]

여기서 DB가 무엇인지(예: MySQL, MariaDB, PostgreSQL)를 추정하는 건 의미가 없습니다. 벤더가 의도적으로 기술 디테일을 숨기는 경우도 있고, 실제로는 여러 구성요소(스토리지, replication, proxy, failover orchestration)가 엮여 있을 수 있습니다.

대신 운영 관점에서 중요한 포인트는 다음입니다.

- “스키마 변경(ALTER TABLE)”은 그 순간에만 리스크가 있는 게 아닙니다.
- 테이블이 특정 상태로 변한 뒤, workload 패턴(업데이트/삭제, vacuum/compaction, secondary index update, replication lag)이 누적되며 수주 뒤에 터질 수 있습니다.
- 컨트롤플레인 DB는 보통 multi-tenant이며, 한 테이블의 꼬임이 API 전체의 502로 전파되기 쉽습니다.

즉, 컨트롤플레인을 벤더가 운영한다 해도 소비자(우리)는 “컨트롤플레인 장애는 발생한다”를 가정해야 합니다. 그 장애가 data plane을 바로 죽이지 않아서 더 위험해지기도 합니다. 팀이 배포/증설/장애대응을 시도할수록 API에 부하를 올리고, 실패를 재시도하며, 더 큰 retry storm을 만들기 쉽기 때문입니다.

## (1) 컨트롤플레인 의존성을 별도 SLO로 분리하는 방법

SLO를 설계할 때 흔히 하는 실수는 “서비스 가용성(availability)” 하나로 모든 걸 덮는 것입니다. 이 사건처럼 data plane은 정상인데 control plane이 죽는 시나리오는 그 숫자 하나로는 표현이 안 됩니다.

### 두 개의 SLO: Runtime SLO vs Control-plane SLO

내 경우 다음처럼 분리하는 쪽으로 결정했습니다.

1) Runtime SLO (data plane)
- 예: 사용자 요청 성공률, p95 latency, 핵심 API의 5xx 비율
- 관측: 우리 APM + 외부 synthetic + LB/ingress 지표

2) Control-plane SLO (관리면)
- 예: “프로비저닝/변경”이 성공할 확률과 지연
- 관측: IaC 파이프라인 성공률, cloud provider API synthetic, status page 기반 상태

Kubernetes도 upstream SLO가 있고, EKS 문서에서도 upstream SLO와 managed service SLA가 독립임을 명확히 합니다. (여기서는 관점만 가져오면 됩니다. control plane 지표는 워크로드 지표와 독립으로 봐야 한다는 메시지입니다.)[^4]

AWS Well-Architected의 Reliability pillar에서는 “복구/완화 시 control plane operation을 최소화”하라고 직접적으로 언급합니다. 즉, 장애 시점에 API 호출을 잔뜩 해서 복구하려는 설계는 성공 확률이 떨어진다는 얘기입니다.[^5]

이 원칙을 그대로 Linode 같은 IaaS에도 적용할 수 있습니다.

### Control-plane SLI를 뭘로 잡을까

가장 현실적인 SLI는 세 가지입니다.

- Provisioning SLI: (성공한 create/update/delete 수) / (시도한 create/update/delete 수)
  - 예: “Linode instance create” 작업 성공률
  - Terraform apply 성공률도 이 범주로 묶을 수 있습니다.

- API Read SLI: (성공한 read/list 요청 수) / (시도한 read/list 요청 수)
  - 단순 healthcheck 용도로 list endpoints를 주기적으로 호출
  - 단, rate limit을 존중해야 합니다.

- Change Latency SLI: create 요청부터 실제 ready까지 걸린 시간(p95/p99)
  - 이 지표가 깨지면 오토스케일링은 사실상 무력해집니다.

Linode API는 rate limit 문서를 제공하고, 기본적으로 GET paginated operations는 200 requests/minute, 그 외는 1600 requests/minute라고 명시합니다.[^6]

이 숫자가 중요한 이유는 control-plane SLI를 측정하겠다고 synthetic을 돌리다가 역으로 우리 쪽이 provider를 두드리는 상황을 만들 수 있기 때문입니다.

### Control-plane SLO를 운영에 연결하는 방식

SLO를 분리한다고 끝이 아닙니다. 운영 정책까지 같이 분리해야 합니다.

- Runtime SLO가 깨지면: 트래픽 우회, 기능 degrade, 캐시 우회 금지 등 사용자 영향 최소화가 우선
- Control-plane SLO가 깨지면: 변화 중지(change freeze), scale-out 대신 buffer 사용, IaC 파이프라인 pause가 우선

이 분리가 있으면 incident commander가 더 빨리 결론을 내립니다.

- “서비스가 죽었다”가 아니라
- “서비스는 살아있지만, 변경 능력이 죽었다”로 정의가 바뀝니다.

정의가 바뀌면 대응도 바뀝니다.

## (2) provider API 502를 흡수하는 재시도/레이트리밋/서킷브레이커

Linode의 케이스는 “API 502”가 핵심 증상이었습니다. 502는 대개 reverse proxy나 gateway가 upstream으로부터 정상 응답을 못 받았을 때 나옵니다. 실제 원인이 DB든, 내부 서비스든, 네트워크든 소비자 입장에서는 동일한 결론으로 귀결됩니다.

- 지금 시점에 새로운 control-plane operation이 성공할 확률이 낮다.
- 무지성 재시도는 오히려 상황을 악화시킨다.

따라서 방어는 3겹이어야 합니다.

1) 재시도는 하되, backoff + jitter
2) 호출량 자체를 줄이는 rate limit(토큰 버킷)
3) 실패가 일정 수준을 넘으면 서킷브레이커로 “빨리 실패”

이 3개는 세트로 움직여야 합니다.

### 2.1 Retry: backoff/jitter가 없는 재시도는 retry storm이다

AWS SDK 문서에서는 500/502/503/504 같은 transient error를 retry 대상으로 분류한다고 명시합니다. (여기서 AWS가 정답이라서가 아니라, 대형 SDK들이 이 문제를 어떻게 다루는지 참고하는 용도입니다.)[^7]

하지만 “retry한다”와 “무한히 retry한다”는 다릅니다.

- time budget: 이 작업을 몇 초(몇 분)까지 기다릴 것인가
- attempt budget: 몇 번까지 시도할 것인가
- jitter: 여러 워커가 동시에 재시도 타이밍이 겹치지 않도록 랜덤성을 줄 것인가

IaC, 오토스케일러, 운영 봇은 종종 동일한 시간에 동시에 실패합니다. 여기서 jitter가 없으면 모두가 같은 리듬으로 재시도를 반복합니다.

### 2.2 Rate limit: provider의 제한을 “부드럽게” 지킨다

Linode API는 endpoint 별로 분당 제한을 명시합니다. 예를 들어 GET-based paginated collection은 200 req/min입니다.[^6]

여기서 중요한 건, 이 제한은 “정상 시”를 가정한 값이라는 점입니다. 장애 시에는 200 req/min도 provider 입장에서는 과부하일 수 있습니다.

그래서 내 쪽에서 rate limit을 더 낮게 잡는 게 안전합니다.

- 예: 우리 automation은 Linode API에 대해 1~2 rps 이하로 제한
- burst도 제한

이렇게 하면 장애 때도 provider에 불필요한 압력을 덜 줍니다.

### 2.3 Circuit breaker: 실패가 쌓이면, 더 이상 시도하지 않는다

서킷브레이커는 단순합니다.

- 최근 N건 중 실패율이 일정 비율 이상이면 Open
- Open 동안에는 즉시 실패(fail-fast)
- 일정 시간 후 Half-Open에서 소량만 재시도

효과는 두 가지입니다.

- 우리 시스템이 스스로를 보호합니다(큐 적체, 워커 폭주, 비용 증가 방지).
- provider 장애를 더 악화시키지 않습니다.

### 2.4 Terraform provider 내부 재시도와, 그 바깥의 재시도는 역할이 다르다

여기서 많은 팀이 놓치는 레이어링이 있습니다.

- provider 내부 재시도: “단일 API call”을 성공시키기 위한 짧은 재시도
- orchestration 레벨 재시도: “전체 apply”를 나중에 다시 시도

Linode Terraform provider 문서에는 `min_retry_delay_ms`, `max_retry_delay_ms` 같은 설정이 있습니다. provider가 API 요청을 retry할 때 backoff delay 범위를 제어하는 용도입니다.[^8]

하지만 이 값으로 4~5시간짜리 control-plane 장애를 흡수할 수는 없습니다. 그건 바깥 레이어(파이프라인/런북/배포 정책)가 책임져야 합니다.

### 2.5 Terraform/Tofu 실행 자체를 “조건부 재시도”하는 패턴(Terragrunt)

Terraform 자체는 provider가 리턴한 에러를 보고 “전체 apply를 자동 재시도”해주지 않습니다. 그래서 실무에서는 Terragrunt 같은 wrapper를 사용하거나, CI에서 스크립트로 감싸는 경우가 많습니다.

Terragrunt는 transient error 패턴을 기반으로 재시도하는 메커니즘을 제공합니다. `get_default_retryable_errors()` 함수는 네트워크 timeout, rate limit, provider registry 오류 같은 transient failure 정규식을 기본으로 제공합니다.[^9]

Linode 같은 provider API가 502를 뿜을 때는, 기본 패턴만으로는 매칭이 안 될 수 있습니다. 그래서 나는 명시적으로 502/Internal Server Error를 패턴으로 추가하는 쪽이 낫다고 봅니다.

아래 예시는 Terragrunt의 `errors` 블록을 이용해, 502/429를 다른 sleep 전략으로 재시도하도록 구성한 것입니다. (버전은 Terragrunt 최신 문서 기준으로 블록 문법을 사용합니다.)[^10]

```hcl
# terragrunt.hcl

tf_binary = "terraform" # 또는 tofu

errors {
  # 네트워크/TLS/레지스트리 등 기본 transient 에러
  retry "default_transient" {
    retryable_errors   = get_default_retryable_errors()
    max_attempts       = 3
    sleep_interval_sec = 5
  }

  # provider API 5xx(특히 502)를 더 느리게 재시도
  retry "provider_5xx" {
    retryable_errors = [
      ".*\[502\].*",
      ".*502 Bad Gateway.*",
      ".*Internal server error.*",
    ]
    max_attempts       = 8
    sleep_interval_sec = 20
  }

  # 429는 보통 더 길게 쉬어야 합니다
  retry "provider_429" {
    retryable_errors = [
      ".*\b429\b.*",
      ".*Too Many Requests.*",
      ".*rate limit.*",
    ]
    max_attempts       = 10
    sleep_interval_sec = 30
  }
}
```

이 구성이 만능은 아닙니다.

- 장시간 outage면 결국 실패합니다.
- 재시도만으로 해결 가능한 문제(일시적 502)와, 기다려도 안 되는 문제(권한, quota, validation)를 섞으면 더 큰 사고가 납니다.

그래서 패턴 기반 재시도는 “매칭을 보수적으로” 가져가야 합니다.

### 2.6 호출 concurrency를 줄이는 옵션은 여전히 중요하다

Terraform은 기본적으로 병렬로 resource를 생성합니다. API가 불안정한 순간에 병렬도가 높으면 실패율이 급격히 올라갑니다.

HashiCorp Discuss에서도 provider별 세밀한 concurrency 제어는 Terraform CLI에서 제공되지 않는다는 취지로 이야기하며, 병렬도를 1로 낮추는 방법(`-parallelism=1`)이 rate limit 회피에 도움이 된다고 언급합니다.[^11]

장애 상황에서 내가 보통 택하는 값은 이렇습니다.

- 정상: 기본 병렬도
- control-plane degraded 감지: `-parallelism=1` 또는 파이프라인 pause

즉, 기술적 설정이 아니라 런북의 분기 조건으로 다루는 편이 낫습니다.

## (실행 가능한 예시) Linode API 502를 흡수하는 autoscaler형 컨트롤러

Terraform 재시도는 “사람이 실행하는 변경”을 흡수하는 데 좋습니다. 하지만 오토스케일링이나 운영 자동화는 더 자주, 더 자동으로 API를 호출합니다. 그래서 코드는 더 단단해야 합니다.

아래는 Linode API로 특정 tag를 가진 instance 수를 목표치로 맞추는 아주 단순한 컨트롤러입니다.

- token bucket rate limiter로 호출량 제한
- exponential backoff + jitter로 재시도
- circuit breaker로 실패율이 높아지면 fail-fast
- `--dry-run` 모드로 실제 생성 없이 실행 가능

API endpoint는 Linode 공식 문서의 List Linodes와 Create a Linode를 사용합니다. List는 `X-Filter` 헤더로 tags를 필터링할 수 있다는 점이 문서에 나옵니다.[^12]

### 준비

- Go 1.22+ (예시에서는 1.22 이상을 가정)
- 환경변수 `LINODE_TOKEN` 설정

```bash
export LINODE_TOKEN="<your-personal-access-token>"
```

### 코드

```bash
mkdir -p linode-scale-controller
cd linode-scale-controller

go mod init example.com/linode-scale-controller

go get golang.org/x/time@latest
go get github.com/sony/gobreaker@latest
```

`main.go`

```go
package main

import (
	"bytes"
	"context"
	"encoding/json"
	"errors"
	"flag"
	"fmt"
	"io"
	"math/rand"
	"net/http"
	"os"
	"strconv"
	"strings"
	"time"

	"github.com/sony/gobreaker"
	"golang.org/x/time/rate"
)

type LinodeInstance struct {
	ID     int      `json:"id"`
	Label  string   `json:"label"`
	Region string   `json:"region"`
	Type   string   `json:"type"`
	Status string   `json:"status"`
	Tags   []string `json:"tags"`
}

type ListInstancesResponse struct {
	Data []LinodeInstance `json:"data"`
}

type CreateInstanceRequest struct {
	Region   string   `json:"region"`
	Type     string   `json:"type"`
	Image    string   `json:"image"`
	Label    string   `json:"label"`
	RootPass string   `json:"root_pass"`
	Tags     []string `json:"tags"`
}

type Client struct {
	HTTP    *http.Client
	Token   string
	Limiter *rate.Limiter
	CB      *gobreaker.CircuitBreaker
}

func NewClient(token string, rps float64, burst int) *Client {
	st := gobreaker.Settings{
		Name:        "linode-api",
		MaxRequests: 3,                 // half-open에서 허용할 최대 요청 수
		Interval:    30 * time.Second,  // closed 상태에서 카운터 리셋 주기
		Timeout:     60 * time.Second,  // open 상태 유지 시간
		ReadyToTrip: func(counts gobreaker.Counts) bool {
			// 최근 실패가 일정 수준 이상이면 open.
			// 너무 공격적으로 열리면 정상 회복에도 방해가 되니 기준을 보수적으로 둡니다.
			if counts.Requests < 10 {
				return false
			}
			failureRatio := float64(counts.TotalFailures) / float64(counts.Requests)
			return failureRatio >= 0.6
		},
	}

	return &Client{
		HTTP: &http.Client{Timeout: 15 * time.Second},
		Token: token,
		Limiter: rate.NewLimiter(rate.Limit(rps), burst),
		CB: gobreaker.NewCircuitBreaker(st),
	}
}

func (c *Client) do(ctx context.Context, req *http.Request) (*http.Response, error) {
	if err := c.Limiter.Wait(ctx); err != nil {
		return nil, err
	}

	// circuit breaker를 통과한 요청만 실제로 보냅니다.
	resAny, err := c.CB.Execute(func() (any, error) {
		req.Header.Set("Authorization", "Bearer "+c.Token)
		req.Header.Set("Accept", "application/json")
		resp, err := c.HTTP.Do(req)
		if err != nil {
			return nil, err
		}
		// 5xx는 서킷브레이커 실패로 간주
		if resp.StatusCode >= 500 {
			b, _ := io.ReadAll(resp.Body)
			_ = resp.Body.Close()
			return nil, fmt.Errorf("server error: status=%d body=%s", resp.StatusCode, strings.TrimSpace(string(b)))
		}
		return resp, nil
	})
	if err != nil {
		return nil, err
	}
	return resAny.(*http.Response), nil
}

func backoff(attempt int, base time.Duration, max time.Duration) time.Duration {
	// exponential backoff + full jitter
	exp := base * time.Duration(1<<attempt)
	if exp > max {
		exp = max
	}
	j := time.Duration(rand.Int63n(int64(exp)))
	return j
}

func (c *Client) ListByTag(ctx context.Context, tag string) ([]LinodeInstance, error) {
	filter := map[string]any{"tags": map[string]any{"+contains": tag}}
	filterJSON, _ := json.Marshal(filter)

	req, _ := http.NewRequestWithContext(ctx, "GET", "https://api.linode.com/v4/linode/instances", nil)
	req.Header.Set("X-Filter", string(filterJSON))

	var lastErr error
	for attempt := 0; attempt < 7; attempt++ {
		resp, err := c.do(ctx, req.Clone(ctx))
		if err == nil {
			defer resp.Body.Close()
			if resp.StatusCode != 200 {
				b, _ := io.ReadAll(resp.Body)
				return nil, fmt.Errorf("unexpected status=%d body=%s", resp.StatusCode, string(b))
			}
			var out ListInstancesResponse
			if err := json.NewDecoder(resp.Body).Decode(&out); err != nil {
				return nil, err
			}
			return out.Data, nil
		}

		lastErr = err
		// 4xx는 재시도 가치가 낮으니 바로 실패
		if strings.Contains(err.Error(), "status=4") {
			break
		}
		time.Sleep(backoff(attempt, 500*time.Millisecond, 20*time.Second))
	}
	return nil, lastErr
}

func (c *Client) Create(ctx context.Context, region, typ, image, label, rootPass string, tags []string) error {
	payload := CreateInstanceRequest{
		Region:   region,
		Type:     typ,
		Image:    image,
		Label:    label,
		RootPass: rootPass,
		Tags:     tags,
	}
	b, _ := json.Marshal(payload)

	req, _ := http.NewRequestWithContext(ctx, "POST", "https://api.linode.com/v4/linode/instances", bytes.NewReader(b))
	req.Header.Set("Content-Type", "application/json")

	var lastErr error
	for attempt := 0; attempt < 7; attempt++ {
		resp, err := c.do(ctx, req.Clone(ctx))
		if err == nil {
			defer resp.Body.Close()
			if resp.StatusCode != 200 && resp.StatusCode != 201 {
				bb, _ := io.ReadAll(resp.Body)
				return fmt.Errorf("create failed: status=%d body=%s", resp.StatusCode, string(bb))
			}
			return nil
		}
		lastErr = err
		// auth/quota/validation 같은 4xx는 재시도하지 않습니다.
		if strings.Contains(err.Error(), "status=4") {
			break
		}
		time.Sleep(backoff(attempt, 800*time.Millisecond, 30*time.Second))
	}
	return lastErr
}

func mustEnv(key string) string {
	v := strings.TrimSpace(os.Getenv(key))
	if v == "" {
		panic("missing env: " + key)
	}
	return v
}

func main() {
	rand.Seed(time.Now().UnixNano())

	tag := flag.String("tag", "autoscale-demo", "Linode tag to match")
	want := flag.Int("count", 2, "desired number of instances")
	region := flag.String("region", "us-east", "region")
	typ := flag.String("type", "g6-standard-1", "linode type")
	image := flag.String("image", "linode/ubuntu24.04", "image id")
	dryRun := flag.Bool("dry-run", true, "do not create instances")

	// API 보호를 위해 보수적으로 제한합니다.
	rps := flag.Float64("rps", 1.0, "client-side rate limit")
	burst := flag.Int("burst", 2, "client-side burst")

	flag.Parse()

	token := mustEnv("LINODE_TOKEN")
	rootPass := os.Getenv("LINODE_ROOT_PASS")
	if !*dryRun && rootPass == "" {
		panic("LINODE_ROOT_PASS is required when dry-run=false")
	}

	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Minute)
	defer cancel()

	c := NewClient(token, *rps, *burst)
	instances, err := c.ListByTag(ctx, *tag)
	if err != nil {
		fmt.Println("list error:", err)
		os.Exit(2)
	}

	fmt.Printf("matched tag=%s current=%d desired=%d\n", *tag, len(instances), *want)
	for _, ins := range instances {
		fmt.Printf("- id=%d label=%s status=%s region=%s type=%s\n", ins.ID, ins.Label, ins.Status, ins.Region, ins.Type)
	}

	need := *want - len(instances)
	if need <= 0 {
		fmt.Println("no scale-out needed")
		return
	}

	for i := 0; i < need; i++ {
		label := *tag + "-" + strconv.FormatInt(time.Now().Unix(), 10) + "-" + strconv.Itoa(i)
		fmt.Printf("scale-out: create label=%s region=%s type=%s image=%s\n", label, *region, *typ, *image)
		if *dryRun {
			continue
		}
		if err := c.Create(ctx, *region, *typ, *image, label, rootPass, []string{*tag}); err != nil {
			fmt.Println("create error:", err)
			// 장애 시에는 연속 생성보다 fail-fast가 더 낫습니다.
			if errors.Is(err, gobreaker.ErrOpenState) {
				fmt.Println("circuit open: stop creating")
				break
			}
			os.Exit(3)
		}
	}
}
```

### 실행(드라이런)

```bash
go run . \
  --tag prod-web \
  --count 6 \
  --region us-east \
  --type g6-standard-2 \
  --image linode/ubuntu24.04 \
  --dry-run=true
```

예상 출력 예시(계정 상태에 따라 달라집니다).

```text
matched tag=prod-web current=4 desired=6
- id=123 label=prod-web-... status=running region=us-east type=g6-standard-2
...
scale-out: create label=prod-web-173...-0 region=us-east type=g6-standard-2 image=linode/ubuntu24.04
scale-out: create label=prod-web-173...-1 region=us-east type=g6-standard-2 image=linode/ubuntu24.04
```

이 코드는 autoscaler의 정답이 아닙니다. 다만 502가 났을 때 “더 많은 요청을 보내는 방식으로 실패를 증폭시키지 않게” 만드는 최소 장치를 보여줍니다.

- retry는 짧게
- rps는 낮게
- 실패율이 올라가면 서킷 오픈

그리고 이 모든 정책은 control-plane SLO와 연결돼야 합니다.

## (3) 상태 페이지 이벤트를 트리거로 런북을 자동 전환하는 패턴

컨트롤플레인 장애에서 제일 위험한 순간은 “사람들이 원인을 모르고 계속 apply/scale을 시도하는 시간”입니다. 그 시간 동안 실패한 automation이 중첩되며, 결국 사용자 장애로 이어집니다.

따라서 상태 페이지를 단순 참고용이 아니라, 런북 분기 입력으로 쓰는 편이 낫습니다.

### 3.1 Statuspage는 webhook 구독을 지원한다

Atlassian Statuspage는 incident 생성/업데이트/해결 시 webhook으로 알림을 보낼 수 있습니다.[^13]

이 방식의 장점은 polling보다 반응이 빠르고, CI/CD나 오토스케일러가 즉시 정책을 바꿀 수 있다는 점입니다.

단점도 명확합니다.

- webhook endpoint가 죽으면 의미가 없습니다.
- allowlist 기반 보안을 하려면 Statuspage의 IP가 고정이 아니라는 점을 감안해야 합니다(문서에 “IP addresses are subject to change”가 명시돼 있습니다).[^13]

그래서 내 경우는 webhook + 저주기 polling(backup)을 같이 둡니다.

### 3.2 Linode Status는 공개 Status API 엔드포인트를 제공한다

Linode Status는 Statuspage 기반이며, summary/status/incidents 같은 v2 JSON endpoint를 문서로 제공합니다.[^14]

즉, 다음 둘 중 하나로 “컨트롤플레인 장애 감지”를 자동화할 수 있습니다.

- webhook: incident update를 push로 받기
- polling: `summary.json` / `incidents/unresolved.json`을 pull로 읽기

### 3.3 런북 자동 전환의 구체적인 스위치들

내가 실제로 써 본 패턴(그리고 앞으로도 유지할 패턴)은 이런 스위치입니다.

- Change freeze flag
  - GitOps 레포에 `freeze/control-plane=true` 같은 값을 커밋하거나
  - feature flag 시스템에 “infra changes disabled”를 올림

- Autoscaling mode
  - scale-out을 중지하고 buffer(미리 떠 있는 노드 풀)로 버팀
  - 혹은 workload 레벨에서 shed(요청 제한, 큐 길이 제한)로 전환

- IaC pipeline gate
  - Terraform/Terragrunt job을 fail-fast로 바꾸거나, 아예 queue에만 쌓아두고 실행을 멈춤
  - 상태 회복 후 재개(재개 시에도 병렬도 제한)

- Incident comms
  - Slack/Teams 알림은 물론이고, on-call이 “원인 미상”으로 디버깅을 시작하지 않게 정보를 붙임

여기서 중요한 건, “상태 페이지가 degraded면 무조건 중지” 같은 단순 룰이 아닙니다.

- 영향을 받는 컴포넌트가 Cloud Manager/API인지
- 우리 시스템이 지금 scale-out을 필요로 하는지
- 이미 프로비저닝된 capacity buffer가 있는지

이런 조건이 같이 들어가야 합니다.

Statuspage의 컴포넌트 개념은 incident가 어떤 영역에 영향을 주는지 구분하기 위해 설계돼 있습니다. 이건 사람이 읽으라고 있는 정보가 아니라, 자동화가 읽으라고 있는 정보에 더 가깝습니다.[^15]

### 3.4 Polling 기반 런북 스위처(최소 구성)

webhook이 부담스러우면 polling으로 시작해도 됩니다. Statuspage는 요약 endpoint를 제공합니다.[^16]

아래는 1분마다 summary를 읽고, 전체 indicator가 `major` 이상이면 change freeze 파일을 생성하는 가장 단순한 예시입니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

STATUS_URL="https://status.linode.com/api/v2/status.json"
OUT_FILE="./runtime/control-plane-freeze"

indicator=$(curl -fsSL "$STATUS_URL" | jq -r '.status.indicator')

case "$indicator" in
  none|minor)
    rm -f "$OUT_FILE"
    echo "control-plane ok: $indicator"
    ;;
  major|critical)
    mkdir -p "$(dirname "$OUT_FILE")"
    date -u +"%Y-%m-%dT%H:%M:%SZ" > "$OUT_FILE"
    echo "control-plane freeze: $indicator"
    ;;
  *)
    echo "unknown indicator=$indicator" >&2
    ;;
esac
```

이 스크립트가 완벽한 이유는 없습니다. 그래도 “장애 때 사람이 클릭해서 중지”가 아니라 “장애를 입력으로 자동 전환”하는 첫 단추로는 충분합니다.

## 반론과 회의론: 컨트롤플레인 SLO를 따로 가져가면 과하다는 주장

컨트롤플레인 SLO 분리, 서킷브레이커, 상태페이지 기반 런북 전환은 팀 규모가 작으면 과해 보일 수 있습니다.

- Linode API가 4~5시간 죽어도, 우리 서비스는 그 시간 동안 변경이 필요 없었다.
- 우리는 오토스케일링을 안 쓰고, capacity를 항상 넉넉하게 잡아둔다.
- IaC apply는 사람이 하는데, 그날만 운이 없었던 것뿐이다.

이 주장은 절반만 맞습니다.

- 변경이 필요 없었던 건 “우연”일 수 있습니다.
- capacity를 넉넉히 잡아두는 건 이미 비용으로 문제를 해결하고 있는 것입니다.
- 사람이 apply한다고 해도, 장애 시점에는 사람이 더 자주 시도합니다. 그 순간이 retry storm의 시작점입니다.

그리고 무엇보다, 컨트롤플레인 장애는 “발생 빈도”보다 “발생 시 손실”이 큽니다. 오토스케일이 멈춘 상태에서 트래픽이 증가하면, 그 순간 data plane도 함께 무너집니다.

## 앞으로 지켜볼 것: 벤더가 공개하지 않는 디테일이 실제로 중요한 부분

Linode 포스트모템은 “open source database software issue”라는 수준에서 멈추고, 테이블 변경과 bad state의 연결을 밝히는 선에서 정리돼 있습니다.[^1]

이 정도 정보만으로도 소비자 관점에서 얻을 수 있는 결론은 충분합니다.

- 컨트롤플레인 DB는 단일 장애점이 될 수 있다.
- 스키마 변경은 지연 트리거를 만들 수 있다.
- 결과는 502로 관측될 수 있다.

다만 운영자 관점에서 더 궁금한 건 다음입니다.

- “테이블이 bad state”가 의미하는 정확한 일관성 깨짐은 무엇이었나
- 왜 해당 상태를 사전에 탐지하지 못했나(무결성 체크, background validation)
- 왜 DB restart가 mitigation이 됐나(캐시/락/replication state)
- 같은 유형의 테이블 변경이 다시 발생할 때 재현되는가

이 디테일이 공개될 가능성은 높지 않습니다. 그래서 소비자는 디테일을 기다리기보다, “502로 컨트롤플레인이 멈춘다”는 사실을 전제로 설계를 바꿔야 합니다.

## 지금 할 수 있는 일: 관리면 장애를 전제로 자동화를 다시 자르는 작업

이 사건을 보고 내가 즉시 정리한 체크리스트는 다음입니다.

1) Control-plane SLO를 별도로 선언
- runtime SLO와 분리된 error budget을 둠
- IaC 성공률/프로비저닝 지연을 지표로 포함

2) 모든 자동화에 3단 방어선을 적용
- retry(backoff+jitter)
- rate limit(token bucket)
- circuit breaker(fail-fast)

3) 상태 페이지를 런북 입력으로 연결
- Statuspage webhook 또는 polling으로 “change freeze” 트리거
- freeze 동안은 병렬도 제한, apply 중지, autoscaling 모드 전환

4) Terraform 레이어에서는 provider/runner를 분리해 다룸
- Linode provider의 retry delay 설정은 “요청 단위” 튜닝으로 취급[^8]
- apply 단위 재시도는 Terragrunt나 CI wrapper에서 처리[^9]

5) 관측 파이프라인도 컨트롤플레인 장애를 전제로 준비
- OTLP 기반 모니터링 파이프라인 관점에서는 “수집 자체는 되는데 리소스 변경이 안 되는” 모드를 명확히 구분해야 합니다. 이쪽은 예전에 체크리스트로 따로 정리해 둔 내용과 이어집니다: [Telemetry API 이후 Cloud Monitoring OTLP 메트릭 파이프라인 체크리스트](https://daewooki.github.io/posts/otlp-metrics-cloud-monitoring-checklist/)

결론은 단순합니다. 프로덕션이 살아있는지(데이터플레인)와 운영이 가능한지(컨트롤플레인)를 같은 가용성으로 취급하면, 장애 시점에 자동화가 스스로를 무너뜨리는 구조가 됩니다.

## 참고 자료

- [Linode Status 사고 보고서(Cloud Manager and API, incident qj2ql2rznjsk)](https://linode.statuspage.io/incidents/qj2ql2rznjsk)
- [Linode Status 사건 히스토리(Dec 29, 2026 업데이트 포함)](https://linode.statuspage.io/)
- [캐시된 포스트모템 텍스트(3rd party 아카이브)](https://rewindex.com/company/linode-akamai/incidents/qj2ql2rznjsk)
- [Linode API Rate limits](https://techdocs.akamai.com/linode-api/reference/rate-limits)
- [Linode API: List Linodes](https://techdocs.akamai.com/linode-api/reference/get-linode-instances)
- [Linode API: Filtering and sorting(X-Filter)](https://techdocs.akamai.com/linode-api/reference/filtering-and-sorting)
- [Linode API: Create a Linode](https://techdocs.akamai.com/linode-api/reference/post-linode-instance)
- [Terraform Registry의 Linode Provider 문서](https://registry.terraform.io/providers/linode/linode/latest/docs)
- [Terraform Plugin SDK v2: Retries and Customizable Timeouts](https://docs.hashicorp.com/terraform/plugin/sdkv2/resources/retries-and-customizable-timeouts)
- [Terragrunt: get_default_retryable_errors](https://docs.terragrunt.com/reference/hcl/functions/get_default_retryable_errors/)
- [Atlassian Statuspage: Enable webhook notifications](https://support.atlassian.com/statuspage/docs/enable-webhook-notifications/)
- [Atlassian Developer Status API 문서(summary/incidents endpoint 예시)](https://developer.status.atlassian.com/api)
- [AWS Well-Architected Reliability Pillar(복구 시 control plane operation 최소화)](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/reliability-pillar/wellarchitected-reliability-pillar.pdf)
- [Kubernetes 공식 문서: Running in multiple zones(control plane 복제)](https://kubernetes.io/docs/setup/best-practices/multiple-zones/)
- [Managing Kubernetes: control plane failure는 data plane에 즉시 영향이 없을 수 있음](https://tikam02.github.io/DevOps-Guide/Books/Managing_Kubernetes.pdf)
- [Confluent Cloud sign-up 장애가 보여준 온보딩 control plane의 실제 가용성](https://daewooki.github.io/posts/confluent-cloud-signup-control-plane-outage/)
- [Telemetry API 이후 Cloud Monitoring OTLP 메트릭 파이프라인 체크리스트](https://daewooki.github.io/posts/otlp-metrics-cloud-monitoring-checklist/)

[^1]: <https://rewindex.com/company/linode-akamai/incidents/qj2ql2rznjsk>
[^2]: <https://linode.statuspage.io/>
[^3]: <https://kubernetes.io/docs/setup/best-practices/multiple-zones/>
[^4]: <https://docs.aws.amazon.com/eks/latest/best-practices/kubernetes_upstream_slos.html>
[^5]: <https://docs.aws.amazon.com/pdfs/wellarchitected/latest/reliability-pillar/wellarchitected-reliability-pillar.pdf#page=201>
[^6]: <https://techdocs.akamai.com/linode-api/reference/rate-limits>
[^7]: <https://docs.aws.amazon.com/pdfs/sdk-for-python/v4/guide/aws-sdk-guide-python.pdf#page=68>
[^8]: <https://registry.terraform.io/providers/linode/linode/latest/docs>
[^9]: <https://docs.terragrunt.com/reference/hcl/functions/get_default_retryable_errors/>
[^10]: <https://docs.terragrunt.com/migrate/deprecated-attributes/>
[^11]: <https://discuss.hashicorp.com/t/per-provider-parallelism-options-for-disabling/57479>
[^12]: <https://techdocs.akamai.com/linode-api/reference/get-linode-instances>
[^13]: <https://support.atlassian.com/statuspage/docs/enable-webhook-notifications/>
[^14]: <https://status.linode.com/api>
[^15]: <https://www.atlassian.com/incident-management/tutorials/incident-communication>
[^16]: <https://developer.status.atlassian.com/api>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
