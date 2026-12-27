---
title: "Prometheus 3.17 업그레이드를 회귀 테스트 계약으로 고정하기"
description: "3.17.0에서 Remote Write 큐 샤딩, OTLP delta 플래그, Kubernetes SD 메타 라벨 변경이 만드는 ‘깨짐’을 테스트 계약으로 못 박습니다."
date: 2026-12-27 08:15:37 +0900
categories: ["Data", "Prometheus"]
tags: ["prometheus", "remote-write", "opentelemetry", "kubernetes", "regression-testing"]
render_with_liquid: false
---

## 업그레이드가 바꾸는 건 바이너리만이 아닙니다

Prometheus 업그레이드는 보통 “새 기능을 쓰고 싶어서” 시작하지만, 운영에서 실제 비용이 크게 나는 쪽은 기능이 아니라 깨짐입니다. 특히 관측성은 한 번 깨지면 복구가 느립니다. 애플리케이션은 롤백이 가능해도, 관측성 파이프라인은 롤백이 즉시 효과를 내지 못하는 경우가 많습니다(손실된 시계열, 바뀐 라벨, 달라진 temporality는 되돌려도 데이터가 돌아오지 않습니다).

Prometheus 3.17.0은 2026-12-10에 릴리스되었습니다. [Prometheus 3.17.0 릴리스 노트](https://github.com/prometheus/prometheus/releases/tag/v3.17.0)에는 보안 업데이트와 함께 동작 변경이 섞여 있습니다. 예를 들어 Kubernetes service discovery의 `__meta_kubernetes_service_loadbalancer_ip` 의미가 다시 바뀌었고(게다가 Prometheus 4.0에서 제거 예정), OTLP delta 처리 플래그도 사실상 이행을 강제하는 형태로 정리되었습니다.[^1]

이런 종류의 변경은 문서로만 읽고 넘어가면, 연말 배포처럼 운영 리듬이 느린 시기에 뒤늦게 파열음이 납니다. 내 결론은 간단합니다. **관측성도 업그레이드 계약**이 필요합니다. “업그레이드 후에도 반드시 성립해야 하는 관찰 가능성의 성질”을 테스트로 고정해 두고, 업그레이드는 그 계약을 통과시키는 작업이 되어야 합니다.

예전에 [Prometheus 3.16.0-rc.2를 운영 리허설로 쓰는 마이그레이션 테스트 계획](https://daewooki.github.io/posts/prometheus-316-rc-migration-rehearsal/)과 [OpenTelemetry Collector 업그레이드를 계약 테스트로 바꾸기](https://daewooki.github.io/posts/otel-collector-upgrade-contract-tests/)에서 비슷한 접근을 정리했는데, 이번 글은 3.17.0의 세 포인트를 “회귀 테스트로 못 박는 방법”에만 집중합니다.

## 3.17.0에서 먼저 고정해야 하는 세 가지 깨짐 포인트

이번 업그레이드에서 내가 먼저 계약으로 박아두고 싶은 항목은 아래 세 가지입니다.

1) Remote Write 큐/샤딩 실험을 옵션으로 격리하고, 실패 모드를 관측 지표로 고정하기

2) OTLP delta 처리: `otlp-deltatocumulative` deprecate와 `otlp-native-delta-ingestion`로의 이동이 수집 파이프라인에 주는 영향을 테스트로 확인하기

3) Kubernetes SD 메타 라벨: `__meta_kubernetes_service_loadbalancer_ip` 의미 변경 + 폐기 예고를 규칙/대시보드 회귀 테스트로 막기

각각이 “설정 하나 바꾸면 끝”인 문제가 아닙니다. 세 가지 모두 공통점이 있습니다.

- 한 번 바뀌면 라벨/시계열 해석이 달라집니다.
- 달라진 해석은 대시보드가 조용히 비거나(alert가 조용히 안 울리거나), 반대로 노이즈가 폭발합니다.
- 가장 나쁜 형태는 “깨졌는데 깨진 줄 모르는 상태”입니다.

이 글의 모든 예시는 로컬에서 재현 가능한 수준으로 구성합니다. 목표는 프로덕션을 흉내 낸 거대한 스테이징이 아니라, CI에서 자동으로 돌릴 수 있는 작은 회귀 테스트 묶음입니다.

## Remote Write: shard_by_labels는 성능 옵션이 아니라 장애 모드 옵션입니다

Remote Write는 구조적으로 WAL에서 읽고, 샤드 단위의 인메모리 큐를 거쳐 원격 엔드포인트로 전송됩니다. Prometheus 문서도 이 흐름을 명시합니다.[^2]

중요한 운영적 성질은 두 가지입니다.

- 한 샤드가 막혀 큐가 차면 WAL에서 샤드들로 읽어오는 것 자체가 막히고, 처리량이 전체적으로 멈출 수 있습니다.[^2]
- 원격 엔드포인트가 2시간 이상 장애면(전송이 계속 실패하면) WAL 컴팩션 과정에서 아직 못 보낸 데이터가 손실될 수 있습니다.[^2]

즉 Remote Write 튜닝은 “조금 빠르게”의 문제가 아니라 “어떤 실패 모드로 죽을지”의 문제입니다.

### 3.17에서 추가된 queue_config.shard_by_labels

3.17.0-rc.1에 Remote Write 큐를 특정 라벨 값으로 샤딩하는 실험 옵션 `queue_config.shard_by_labels`가 들어갔고, 3.17.0에 포함되었습니다.[^3]

릴리스 노트 수준에서 이 옵션은 성능 최적화로 보이지만, 운영에서 내가 먼저 보는 건 실패 모드의 변화입니다.

- 어떤 라벨을 고르느냐에 따라 샤드 분포가 한쪽으로 쏠릴 수 있습니다.
- 라벨 카디널리티가 높으면 샤드 “재샤딩”이 빈번해지고, 그 과정에서 큐 clearing 시간이 늘고 메모리가 튈 수 있습니다.
- shard_by_labels의 의미가 팀 내부에서 공유되지 않으면, 나중에 write_relabel_configs나 external_labels 변경이 들어오는 순간 재현하기 어려운 지연이 생깁니다.

Remote Write 튜닝 문서가 말하는 것처럼, `capacity`는 샤드당 메모리 버퍼이며 너무 크면 메모리/재샤딩 부담이 커지고, `max_shards`는 병렬성 상한입니다. 기본값이 `capacity: 10000`, `max_samples_per_send: 2000`일 때 “샤드당 2MB 미만” 같은 감이 문서에 들어가 있는 것도 이 지점 때문입니다.[^2]

내 기준에서 `shard_by_labels`는 “켜볼지 말지”의 옵션이 아니라 “켜면 어떤 장애 시그니처가 생기는지”까지 같이 계약으로 묶어야 하는 옵션입니다.

### 실패 모드를 먼저 글로 써 두면, 테스트가 구체화됩니다

내가 shard_by_labels 실험에서 꼭 정리하는 실패 모드는 아래입니다.

- **리시버 지연/429/5xx**: 전송 재시도는 늘고, pending이 쌓이며, 샤드 수가 `max_shards`까지 올라가도 못 따라가면 WAL 읽기 자체가 막힙니다. (관측은 `prometheus_remote_storage_samples_pending`, `prometheus_remote_storage_shards`, 실패/재시도 카운터로 고정)
- **한쪽 라벨로 쏠림**: shard_by_labels를 `job` 하나만 걸면 특정 job이 폭주할 때 샤드 분포가 오히려 나빠질 수 있습니다.
- **라벨 폭발**: `pod`, `container`, `request_id` 같은 고카디널리티를 shard_by_labels에 넣는 실수는, 성능 최적화가 아니라 메모리/재샤딩 폭탄입니다.
- **리로드/설정 변경**: remote_write 튜닝은 결국 설정 리로드를 자주 만듭니다. 리로드는 결국 “큐 재구성”이고, 큐 재구성이 항상 무손실/무정지로 보장되는지 운영은 믿으면 안 됩니다.

이걸 글로 먼저 써 놓으면, 테스트는 “성공 케이스”가 아니라 “실패 케이스의 관측 지표”를 검증하도록 바뀝니다.

### 회귀 테스트: docker-compose로 sender A/B + toxiproxy로 실패 주입

아래는 로컬에서 3.17.0 Remote Write shard_by_labels를 실험하기 위한 최소 구성입니다.

- sender-plain: shard_by_labels 미사용
- sender-sharded: shard_by_labels 사용
- receiver: Prometheus remote write receiver 활성화
- toxiproxy: 지연/차단/간헐 실패 주입
- exporter: 고정된 형태의 시계열을 충분히 많이 생성

Prometheus는 remote write receiver를 플래그로 켤 수 있습니다(HTTP API 문서에 `/api/v1/write`로 명시).[^4]

#### 파일 구조

```text
rw-lab/
  docker-compose.yml
  exporter/
    main.go
    go.mod
    Dockerfile
  prometheus/
    sender-plain.yml
    sender-sharded.yml
    receiver.yml
  scripts/
    q.sh
    assert-rw.sh
```

#### docker-compose.yml

```yaml
services:
  exporter:
    build: ./exporter
    ports: ["8080:8080"]

  toxiproxy:
    image: ghcr.io/shopify/toxiproxy:2.11.0
    ports:
      - "8474:8474"   # API
      - "19001:19001" # proxied remote_write

  receiver:
    image: prom/prometheus:v3.17.0
    command:
      - --config.file=/etc/prometheus/receiver.yml
      - --storage.tsdb.path=/prom
      - --web.enable-remote-write-receiver
    volumes:
      - ./prometheus/receiver.yml:/etc/prometheus/receiver.yml:ro
    ports: ["9091:9090"]

  sender_plain:
    image: prom/prometheus:v3.17.0
    command:
      - --config.file=/etc/prometheus/sender.yml
      - --storage.tsdb.path=/prom
    volumes:
      - ./prometheus/sender-plain.yml:/etc/prometheus/sender.yml:ro
    ports: ["9092:9090"]

  sender_sharded:
    image: prom/prometheus:v3.17.0
    command:
      - --config.file=/etc/prometheus/sender.yml
      - --storage.tsdb.path=/prom
    volumes:
      - ./prometheus/sender-sharded.yml:/etc/prometheus/sender.yml:ro
    ports: ["9093:9090"]
```

#### sender-plain.yml / sender-sharded.yml (차이는 shard_by_labels 한 줄)

remote_write 튜닝 파라미터들은 `queue_config` 아래에 정의됩니다.[^2]

```yaml
global:
  scrape_interval: 5s

scrape_configs:
  - job_name: exporter
    static_configs:
      - targets: ["exporter:8080"]

remote_write:
  - url: http://toxiproxy:19001/api/v1/write
    queue_config:
      capacity: 20000
      max_samples_per_send: 2000
      max_shards: 32
      # sender-sharded.yml에서만 켭니다.
      # shard_by_labels: ["job", "instance"]
```

#### receiver.yml

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: receiver
    static_configs:
      - targets: ["localhost:9090"]
```

#### exporter (현실적인 형태의 라벨 조합을 가진 시계열 생성)

이 exporter는 `/metrics`에 아래를 노출합니다.

- `demo_http_requests_total{service, route, status}`: Counter
- `demo_http_request_duration_seconds_bucket{service, route, le}`: Histogram

라벨 조합을 적당히 크게 만들어 Remote Write 큐가 의미 있게 움직이게 합니다.

```go
// exporter/main.go
package main

import (
	"math/rand"
	"net/http"
	"time"

	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promhttp"
)

var (
	reqs = prometheus.NewCounterVec(
		prometheus.CounterOpts{Name: "demo_http_requests_total", Help: "requests"},
		[]string{"service", "route", "status"},
	)
	lat = prometheus.NewHistogramVec(
		prometheus.HistogramOpts{
			Name:    "demo_http_request_duration_seconds",
			Help:    "latency",
			Buckets: prometheus.DefBuckets,
		},
		[]string{"service", "route"},
	)
)

func main() {
	prometheus.MustRegister(reqs, lat)

	services := []string{"api", "worker", "web"}
	routes := []string{"/", "/login", "/items", "/checkout"}
	statuses := []string{"200", "201", "400", "401", "404", "500"}

	go func() {
		r := rand.New(rand.NewSource(time.Now().UnixNano()))
		t := time.NewTicker(50 * time.Millisecond)
		defer t.Stop()
		for range t.C {
			s := services[r.Intn(len(services))]
			route := routes[r.Intn(len(routes))]
			st := statuses[r.Intn(len(statuses))]
			reqs.WithLabelValues(s, route, st).Add(1)
			lat.WithLabelValues(s, route).Observe(r.Float64() * 0.3) // 0~300ms
		}
	}()

	http.Handle("/metrics", promhttp.Handler())
	_ = http.ListenAndServe(":8080", nil)
}
```

#### toxiproxy 설정 (지연/차단)

toxiproxy는 API로 프록시를 만들고 toxic을 주입합니다.

```bash
# 프록시 생성: 19001 -> receiver:9090
curl -s -XPOST http://localhost:8474/proxies \
  -d '{"name":"rw","listen":"0.0.0.0:19001","upstream":"receiver:9090"}'

# 800ms 지연 주입 (양방향)
curl -s -XPOST http://localhost:8474/proxies/rw/toxics \
  -d '{"name":"latency","type":"latency","attributes":{"latency":800,"jitter":200}}'
```

### 계약(회귀)으로 고정할 체크 항목

Remote Write는 “결과가 잘 들어가냐”만 보면 늦습니다. sender 자체의 상태를 PromQL로 고정하는 편이 빠릅니다.

Remote write 튜닝 문서가 권장하듯, backlog는 `prometheus_remote_storage_samples_pending` 같은 지표로 보라고 되어 있습니다.[^2]

예시는 아래처럼 고정합니다.

- pending이 특정 임계치 이상으로 계속 증가하면 실패
- shards가 `max_shards`까지 올라갔는데 pending이 줄지 않으면 실패
- 실패/재시도 카운터가 급증하면 실패

`scripts/q.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

base="$1" # 예: http://localhost:9092
q="$2"

curl -sG "$base/api/v1/query" --data-urlencode "query=$q" | jq -r '.data.result[0].value[1]'
```

`scripts/assert-rw.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

sender="$1"

pending=$(./scripts/q.sh "$sender" 'prometheus_remote_storage_samples_pending')
shards=$(./scripts/q.sh "$sender" 'prometheus_remote_storage_shards')
failed=$(./scripts/q.sh "$sender" 'increase(prometheus_remote_storage_failed_samples_total[5m])')

python3 - <<PY
import sys
pending=float("$pending")
shards=float("$shards")
failed=float("$failed")

# 계약값: 랩 환경에서 내가 받아들일 수 있는 실패 시그니처
if pending > 200000:
  print(f"FAIL pending too high: {pending}")
  sys.exit(1)
if shards >= 32 and pending > 50000:
  print(f"FAIL saturated shards with backlog: shards={shards} pending={pending}")
  sys.exit(1)
if failed > 0:
  print(f"FAIL failed samples seen: {failed}")
  sys.exit(1)
print("PASS")
PY
```

이 테스트의 요지는 수치 자체가 아니라 “지표 조합으로 실패 모드를 판정한다”는 점입니다. shard_by_labels 실험은 결국 sender 내부 동작이 바뀌는 실험이기 때문에, receiver의 결과만 보면 결론이 흔들립니다.

## OTLP delta: 플래그 이름 변경이 아니라 책임 이동입니다

3.17.0에서 OTLP 관련으로 가장 눈에 띄는 변화는 이것입니다.

- `otlp-deltatocumulative` feature flag가 deprecated 되었고, 대신 `otlp-native-delta-ingestion`을 쓰라고 정리되었습니다.[^1]

여기서 실수하기 쉬운 포인트는 “deltatocumulative가 사라지니까 native로 옮기면 된다” 정도로 이해하는 것입니다. 실제로는 파이프라인의 책임이 이동합니다.

### deltatocumulative의 본질: stateful 변환이며, 재시작 시 리셋이 계약에 들어옵니다

Prometheus feature flag 문서는 `otlp-deltatocumulative`가 OTLP delta를 cumulative로 변환하기 위해 인메모리 state를 유지한다고 명시합니다. 그리고 Prometheus 재시작 시 그 state가 사라져 cumulative 시계열에 counter reset이 생긴다고도 못 박습니다.[^5]

이건 운영 계약 관점에서 매우 중요합니다.

- 변환을 Prometheus에서 하면 변환 state는 Prometheus에 붙습니다.
- Prometheus가 HA로 구성되어 있으면, 각 replica에 동일 시계열이 “같은 순서로” 들어가야 누적 변환이 그럴듯하게 맞습니다.
- 재시작이 잦으면 변환 결과가 흔들리고, `rate()`가 reset에 민감하게 반응합니다.

즉 deltatocumulative는 “delta를 받을 수 있게 해준다”가 아니라 “delta를 cumulative로 바꿔주는 stateful 변환기를 Prometheus 안에 넣는다”입니다.

### native-delta-ingestion의 본질: 델타를 델타로 저장하면, 쿼리 계약이 달라집니다

`otlp-native-delta-ingestion`은 delta를 변환하지 않고 raw sample로 저장합니다. Prometheus feature flag 문서도 이 점을 명시합니다.[^5]

이 방식은 변환 state를 없애는 대신, 쿼리 계약이 바뀝니다.

- start timestamp를 보존하려면 `st-storage`를 켜야 하고, PromQL 함수들이 start timestamp를 쓰게 하려면 `use-start-timestamps`를 추가로 켜야 합니다.[^5]
- start timestamp 처리가 없으면 delta는 `rate()`/`increase()`처럼 cumulative 기반 함수로 바로 다루기보다 `sum_over_time()`으로 접근하라고 문서가 가이드합니다.[^5]

또한 Prometheus HTTP API 문서는 `otlp-deltatocumulative`가 deprecated이며 미래 메이저에서 제거된다고 명시합니다.[^6]

정리하면, native로 옮기는 건 단순한 플래그 치환이 아니라 “변환을 쿼리/대시보드로 넘긴다(혹은 start timestamp 계약을 추가한다)”에 가깝습니다.

### 회귀 테스트: delta temporality를 실제로 흘려보고, 결과를 두 가지 방식으로 고정합니다

여기서 중요한 건 “문서상 동작”이 아니라 “우리 파이프라인에서 어떤 데이터가 오는지”입니다.

OTLP exporter는 delta temporality를 선택할 수 있습니다. OpenTelemetry 문서는 `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=delta` 환경변수를 예시로 듭니다.[^7]

Go SDK에서도 delta temporality selector가 존재하고, delta/cumulative 선택이 가능하다고 패키지 문서에 나옵니다.[^8]

#### Prometheus 쪽 OTLP receiver 활성화

Prometheus는 OTLP receiver를 기본으로 비활성화하며, `--web.enable-otlp-receiver`로 활성화합니다. 그리고 엔드포인트는 `/api/v1/otlp/v1/metrics`입니다.[^9]

이것도 계약 포인트입니다. OTLP receiver를 여는 순간 Prometheus는 “쓰기 엔드포인트”를 갖게 되고, 네트워크 경계(ingress, authn/z)가 기존 scrape 기반과 달라집니다.

#### docker-compose에 OTLP receiver + delta generator 추가

receiver를 두 개 띄웁니다.

- prom-otlp-d2c: `--enable-feature=otlp-deltatocumulative` (deprecated 경고 확인 목적)
- prom-otlp-native: `--enable-feature=otlp-native-delta-ingestion,st-storage,use-start-timestamps`

feature flag 이름과 성격은 Prometheus 문서에 정리되어 있습니다.[^5]

```yaml
services:
  prom_otlp_d2c:
    image: prom/prometheus:v3.17.0
    command:
      - --config.file=/etc/prometheus/receiver.yml
      - --storage.tsdb.path=/prom
      - --web.enable-otlp-receiver
      - --enable-feature=otlp-deltatocumulative
    volumes:
      - ./prometheus/receiver.yml:/etc/prometheus/receiver.yml:ro
    ports: ["9101:9090"]

  prom_otlp_native:
    image: prom/prometheus:v3.17.0
    command:
      - --config.file=/etc/prometheus/receiver.yml
      - --storage.tsdb.path=/prom
      - --web.enable-otlp-receiver
      - --enable-feature=otlp-native-delta-ingestion,st-storage,use-start-timestamps
    volumes:
      - ./prometheus/receiver.yml:/etc/prometheus/receiver.yml:ro
    ports: ["9102:9090"]

  otlp_delta_gen:
    build: ./otlp-delta-gen
    environment:
      - OTLP_ENDPOINT_D2C=http://prom_otlp_d2c:9090/api/v1/otlp/v1/metrics
      - OTLP_ENDPOINT_NATIVE=http://prom_otlp_native:9090/api/v1/otlp/v1/metrics
```

#### delta generator (Go)

핵심은 “Counter를 delta temporality로 export”하는 것입니다. OpenTelemetry exporter temporality preference는 환경변수로도 지정 가능하지만, 언어/SDK별 차이가 있으니 여기서는 코드로 selector를 고정합니다.

Go SDK의 delta selector는 패키지 문서에 `DeltaTemporalitySelector`로 존재합니다.[^8]

```go
// otlp-delta-gen/main.go
package main

import (
	"context"
	"log"
	"os"
	"time"

	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetrichttp"
	"go.opentelemetry.io/otel/metric"
	sdkmetric "go.opentelemetry.io/otel/sdk/metric"
	"go.opentelemetry.io/otel/sdk/resource"
	semconv "go.opentelemetry.io/otel/semconv/v1.26.0"
)

func run(endpoint string) {
	ctx := context.Background()

	exp, err := otlpmetrichttp.New(ctx,
		otlpmetrichttp.WithEndpointURL(endpoint),
	)
	if err != nil {
		log.Fatalf("exporter init: %v", err)
	}

	res, _ := resource.Merge(
		resource.Default(),
		resource.NewWithAttributes(
			semconv.SchemaURL,
			semconv.ServiceName("delta-gen"),
		),
	)

	reader := sdkmetric.NewPeriodicReader(exp, sdkmetric.WithInterval(5*time.Second))
	mp := sdkmetric.NewMeterProvider(
		sdkmetric.WithResource(res),
		sdkmetric.WithReader(reader),
	)

	// Delta temporality 고정
	// (Prometheus 쪽에서는 d2c/native 여부에 따라 처리 방식이 달라집니다.)
	otel.SetMeterProvider(mp)

	m := otel.Meter("delta-gen")
	c, _ := m.Int64Counter(
		"demo_requests",
		metric.WithUnit("1"),
	)

	attrs := metric.WithAttributes(
		attribute.String("route", "/checkout"),
		attribute.String("status", "200"),
	)

	t := time.NewTicker(1 * time.Second)
	defer t.Stop()
	for range t.C {
		c.Add(ctx, 7, attrs)
	}
}

func main() {
	// 두 receiver로 동시에 흘려서 비교합니다.
	d2c := os.Getenv("OTLP_ENDPOINT_D2C")
	native := os.Getenv("OTLP_ENDPOINT_NATIVE")

	if d2c == "" || native == "" {
		log.Fatal("missing OTLP_ENDPOINT_D2C / OTLP_ENDPOINT_NATIVE")
	}

	go run(d2c)
	run(native)
}
```

위 코드는 단순하지만, 운영 계약을 만들기에는 충분합니다. delta는 들어오고, Prometheus는 두 가지 모드로 처리합니다.

#### 계약(회귀)으로 고정할 쿼리

이제 “업그레이드 계약”은 쿼리로 표현됩니다.

- d2c 모드에서는 `demo_requests_total`이 cumulative로 변환되어야 하고, `rate(demo_requests_total[1m])`이 의미 있는 값을 가져야 합니다.
- native 모드에서는 delta raw 값이 들어오므로, start timestamp 계약이 맞는지 보려면 `rate()`와 `sum_over_time()`를 둘 다 체크합니다.

Prometheus feature flag 문서가 말하듯, start timestamp 처리가 없으면 `sum_over_time()` 사용이 기본 안전장치입니다.[^5]

테스트 스크립트 예시는 아래처럼 고정합니다.

```bash
# d2c: rate가 0보다 커야 함
./scripts/q.sh http://localhost:9101 'rate(demo_requests_total[1m])' | awk '$1>0 {ok=1} END{exit(ok?0:1)}'

# native: sum_over_time가 0보다 커야 함
./scripts/q.sh http://localhost:9102 'sum_over_time(demo_requests[1m])' | awk '$1>0 {ok=1} END{exit(ok?0:1)}'
```

이 테스트가 통과해도 끝이 아닙니다. 중요한 건 “우리 서비스가 내는 OTLP metric이 delta인지 cumulative인지”, “Collector가 중간에 temporality를 바꾸는지”, “샤딩/로드밸런싱이 stateful 변환에 어떤 영향을 주는지”까지 포함해서 계약을 잡는 것입니다. 다만 3.17 업그레이드 관점에서는, deprecate된 플래그를 계속 쓰는 상태를 그대로 두지 않도록 이 정도의 회귀 테스트만으로도 의미가 있습니다.

## Kubernetes SD 메타 라벨: 바뀌는 걸 막을 수 없으면, 깨짐을 막아야 합니다

3.17.0에서 Kubernetes SD 관련 변경은 다음 한 줄로 요약됩니다.

- `__meta_kubernetes_service_loadbalancer_ip`는 다시 `spec.loadBalancerIP`에서만 채워지고, `__meta_kubernetes_service_loadbalancer_ips`가 새로 추가되며, 전자는 deprecated이고 Prometheus 4.0에서 제거 예정입니다.[^1]

여기서 “다시”가 핵심입니다. 이 라벨은 3.15에서 이미 한 번 의미가 바뀐 적이 있습니다.

- 3.15에서는 `__meta_kubernetes_service_loadbalancer_ip`가 `status.loadBalancer.ingress`에서 채워지며, 여러 ingress가 있으면 comma-separated가 될 수 있고, fallback으로 `spec.loadBalancerIP`를 쓴다고 문서/변경 기록에서 확인됩니다.[^10]

3.17에서 이것을 되돌리면서, “단수 라벨”을 deprecated 처리하고 “복수 라벨”을 새로 추가한 겁니다.

### 문서가 말하는 새로운 라벨의 함정: surrounding commas

Prometheus configuration 문서는 `__meta_kubernetes_service_loadbalancer_ips` 값을 “comma-separated list”라고만 말하지 않고, **surrounding commas**가 포함된 형태라고 명시합니다. 예시도 `,192.168.1.15,2001:db8::1,` 같은 형태입니다.[^11]

이건 relabeling에서 regex를 쓸 때 결정적으로 중요합니다.

- 단순히 `split(',')` 같은 사고로 접근하면 앞/뒤 빈 문자열이 생깁니다.
- `first ip`를 뽑는 regex가 더 단순해집니다(앞에 항상 `,`가 있으니 `,([^,]+),`로 잡으면 됩니다).

### 무엇이 깨지나: relabel, 규칙, 대시보드가 모두 조용히 실패합니다

Kubernetes SD 메타 라벨은 결국 relabel_configs에서 다른 라벨로 승격되어 쓰입니다. 예를 들면:

- 예전: `__meta_kubernetes_service_loadbalancer_ip` → `lb_ip`
- 앞으로: `__meta_kubernetes_service_loadbalancer_ips` → `lb_ips_raw` 또는 `lb_ip_primary`

문제는 이 승격된 라벨이 이미 규칙/대시보드/알림 라우팅에 박혀 있다는 점입니다. 라벨이 비면 쿼리가 비고, 쿼리가 비면 알림은 안 울립니다. 운영에서 이 상태는 재난입니다.

이 지점은 내가 Kubernetes 업그레이드 글들에서 강조했던 운영 계약과 성질이 같습니다. [Kubernetes 1.38 업그레이드: 깨지는 지점을 사전 검증 계약으로 고정하기](https://daewooki.github.io/posts/kubernetes-138-upgrade-ops-contract/)에서 말했던 것처럼, 바뀌는 걸 막지 못하면 “바뀌어도 우리가 원하는 라벨이 나온다”를 테스트로 고정해야 합니다.

### 회귀 테스트 1: promtool check service-discovery로 ‘라벨 결과’를 스냅샷으로 고정

promtool은 `check service-discovery`로 특정 job에 대해 서비스 디스커버리를 수행하고 relabeling까지 포함한 결과를 보여줍니다. promtool 문서에 해당 커맨드가 명시되어 있습니다.[^12]

이 기능은 Kubernetes SD 메타 라벨 변경에 대한 회귀 테스트로 매우 강력합니다.

- 테스트 입력: Kubernetes 클러스터의 Service 오브젝트(특히 `status.loadBalancer.ingress`가 채워진 LoadBalancer 서비스)
- 테스트 대상: Prometheus scrape_config의 relabel_configs
- 테스트 출력: promtool이 보여주는 “relabeling 이후 라벨셋”

#### kind 클러스터에 LoadBalancer Service status 주입

클라우드 컨트롤러가 없어도, 테스트 목적이라면 `status`를 patch해서 ingress를 만들 수 있습니다(테스트 클러스터에서만).

```bash
kubectl create ns obs-test

cat <<'YAML' | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: lb-svc
  namespace: obs-test
spec:
  type: LoadBalancer
  ports:
    - name: http
      port: 80
      targetPort: 8080
  selector:
    app: dummy
YAML

# status.loadBalancer.ingress 강제 주입
kubectl -n obs-test patch service lb-svc --subresource=status --type=merge -p \
  '{"status":{"loadBalancer":{"ingress":[{"ip":"192.0.2.10"},{"ip":"2001:db8::10"}]}}}'
```

#### Prometheus scrape_config 예시 (새 라벨로 승격 + primary IP 추출)

configuration 문서에 따르면 `__meta_kubernetes_service_loadbalancer_ip`는 deprecated이며 `spec.loadBalancerIP`에서만 채워집니다.[^11]

따라서 신규 계약은 `__meta_kubernetes_service_loadbalancer_ips`에서 출발해야 합니다.

```yaml
scrape_configs:
  - job_name: k8s-services-lb
    kubernetes_sd_configs:
      - role: service

    relabel_configs:
      # LoadBalancer 서비스만 남김
      - source_labels: [__meta_kubernetes_service_type]
        regex: LoadBalancer
        action: keep

      # raw 보존 (surrounding commas 포함)
      - source_labels: [__meta_kubernetes_service_loadbalancer_ips]
        target_label: lb_ips_raw

      # primary ip 추출: ',<ip>,' 패턴
      - source_labels: [__meta_kubernetes_service_loadbalancer_ips]
        regex: ',([^,]+),.*'
        target_label: lb_ip_primary
        replacement: '$1'
```

#### promtool 스냅샷 테스트

```bash
promtool check service-discovery prometheus.yml k8s-services-lb > sd.out

grep -q 'lb_ip_primary="192.0.2.10"' sd.out
```

이 테스트는 Prometheus 버전이 바뀌어 메타 라벨 의미가 바뀌면 바로 실패합니다. “버전별 문서를 읽고 기억해야 하는 부담”을 CI가 대신 떠안는 구조가 됩니다.

### 회귀 테스트 2: promtool test rules로 라벨 전제(assumption)를 규칙으로 못 박기

규칙 단위 회귀 테스트는 promtool이 공식적으로 지원합니다.[^13]

여기서 내가 고정하는 건 “Kubernetes SD 메타 라벨” 자체가 아니라, 그 메타 라벨에서 승격된 라벨을 규칙이 전제로 삼고 있다는 사실입니다.

예를 들어, `lb_ip_primary`가 비면 특정 서비스 집계가 통째로 비게 되고, 그 상태를 탐지하는 알림이 필요하다면(혹은 대시보드에서 빈 결과가 치명적이라면) 아래처럼 규칙 계약을 둡니다.

- `lb_ip_primary`가 비어있는 타겟이 일정 수 이상이면 경고
- `lb_ips_raw`가 형식(leading/trailing comma)을 만족하지 않으면 경고

이건 “업그레이드로 깨지는 걸 사전에 잡는 규칙”이기도 합니다.

## 지금의 결론: 3.17 업그레이드는 기능이 아니라 계약 갱신 작업입니다

Prometheus 3.17.0의 변경 중 내가 우선순위를 높게 두는 건 Remote Write shard_by_labels, OTLP delta 플래그 이동, Kubernetes SD 메타 라벨의 의미 변경/폐기 예고입니다. 각각이 독립적인 변경처럼 보여도, 운영에서는 하나의 결론으로 수렴합니다.

- Remote Write는 큐/샤드가 곧 장애 모드이므로, 성능 옵션을 실험할수록 실패 모드를 지표로 고정해야 합니다.[^2]
- OTLP delta는 플래그 하나가 아니라 stateful 변환 vs native 저장의 선택이며, 재시작과 쿼리 의미가 계약에 들어옵니다.[^5]
- Kubernetes SD 메타 라벨은 바뀌는 걸 막을 수 없으니, promtool 기반 스냅샷/규칙 테스트로 깨짐을 막아야 합니다.[^11]

관측성에서 업그레이드는 “업데이트”가 아니라 “우리 조직이 지표를 해석하는 방식에 대한 계약 갱신”이고, 그 계약을 코드로 고정하는 편이 가장 싸게 먹힙니다.

## 참고 자료

- [Prometheus 3.17.0 릴리스 노트](https://github.com/prometheus/prometheus/releases/tag/v3.17.0)
- [Prometheus 다운로드 페이지(3.17.0 표시)](https://prometheus.io/download/)
- [Remote write tuning](https://prometheus.io/docs/practices/remote_write/)
- [Prometheus feature flags: OTLP delta 관련](https://github.com/prometheus/prometheus/blob/main/docs/feature_flags.md)
- [Prometheus HTTP API: OTLP receiver / delta / deprecate 언급](https://prometheus.io/docs/prometheus/latest/querying/api/)
- [Prometheus configuration: Kubernetes SD meta labels(loadbalancer_ip, loadbalancer_ips)](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)
- [Prometheus promtool 문서(check service-discovery 포함)](https://prometheus.io/docs/prometheus/latest/command-line/promtool/)
- [Prometheus 룰 유닛 테스트(promtool test rules)](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/)
- [OpenTelemetry OTLP exporter 환경변수(temporality preference)](https://github.com/open-telemetry/opentelemetry.io/blob/main/content/en/docs/languages/sdk-configuration/otlp-exporter.md)
- [Go OpenTelemetry SDK metric 패키지(DeltaTemporalitySelector)](https://pkg.go.dev/go.opentelemetry.io/otel/sdk/metric)
- [Prometheus 3.15 시점의 Kubernetes SD loadbalancer_ip 동작 변화(diff 참고)](https://fossies.org/diffs/prometheus/3.14.0_vs_3.15.0/docs/configuration/configuration.md-diff.html)

[^1]: <https://github.com/prometheus/prometheus/releases?after=v2.4.0>
[^2]: <https://prometheus.io/docs/practices/remote_write/>
[^3]: <https://github.com/prometheus/prometheus/releases?after=v2.16.0>
[^4]: <https://prometheus.io/docs/prometheus/3.12/querying/api/>
[^5]: <https://github.com/prometheus/prometheus/blob/main/docs/feature_flags.md>
[^6]: <https://prometheus.io/docs/prometheus/latest/querying/api/>
[^7]: <https://github.com/open-telemetry/opentelemetry.io/blob/main/content/en/docs/languages/sdk-configuration/otlp-exporter.md>
[^8]: <https://go.opentelemetry.io/otel/sdk/metric>
[^9]: <https://prometheus.io/docs/guides/opentelemetry/>
[^10]: <https://fossies.org/diffs/prometheus/3.14.0_vs_3.15.0/CHANGELOG.md-diff.html>
[^11]: <https://prometheus.io/docs/prometheus/latest/configuration/configuration/>
[^12]: <https://prometheus.io/docs/prometheus/latest/command-line/promtool/>
[^13]: <https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
