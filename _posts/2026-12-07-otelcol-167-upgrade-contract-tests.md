---
title: "Collector v0.167.0 업그레이드: 조용한 변경을 계약 테스트로 차단"
description: "feature gate 제거·semconv 기본값 전환·Helm 템플릿 변화를 파이프라인 계약 테스트로 묶어 업그레이드 리스크를 줄입니다."
date: 2026-12-07 10:15:01 +0900
categories: ["Data", "OpenTelemetry"]
tags: ["opentelemetry", "otel-collector", "contract-tests", "semantic-conventions", "helm", "kubernetes"]
render_with_liquid: false
---

## v0.167.0에서 조용히 깨지는 변경의 형태

Collector 업그레이드는 보통 세 가지 축에서 사고가 납니다.

첫째, feature gate 제거입니다. 릴리스 노트에 한 줄로 지나가고, 이전 버전에서 살아 있던 `--feature-gates=-something`이 새 버전에서는 곧장 startup error를 만들 수 있습니다. 이건 파이프라인 데이터가 잘못 나오는 문제가 아니라 **Collector 자체가 안 뜨는 문제**라서, 배포 템플릿에 한 번 박혀 있으면 롤아웃 순간에 터집니다.

둘째, semantic conventions(semconv) 기본값 전환입니다. 이건 더 악질입니다. Collector는 잘 뜨고, 데이터도 흐르는데, tag/label/attribute 이름이 바뀌어 대시보드·알람·SLO가 조용히 무력화됩니다. 특히 Prometheus 쪽은 label rename이 한 번 나가면, 쿼리는 그대로인데 결과가 0이 되는 형태로 나타납니다.

셋째, Helm/배포 템플릿이 릴리스 사이클과 어긋나는 문제입니다. 이미지 태그를 느슨하게 잡거나(예: `latest`, `nightly`), 차트가 내부적으로 deprecated component name을 rewrite하는 동작을 할 때, 내가 의도한 Collector 버전과 실제 실행 바이너리가 불일치하기 쉽습니다.

이 글에서의 결론은 간단합니다.

- feature gate 제거/기본값 전환을 릴리스 노트에서 사람이 읽고 대응하는 문제로 두지 않습니다.
- 파이프라인을 하나의 제품으로 보고, 업그레이드를 **계약 테스트(contract test)**로 바꿉니다.

이 글의 기본 방향은 예전에 정리했던 [OpenTelemetry Collector 업그레이드를 계약 테스트로 바꾸기](https://daewooki.github.io/posts/otel-collector-upgrade-contract-tests/)와 동일하지만, v0.167.0에서 특히 위험도가 올라가는 포인트(제거되는 gate/semconv 기본값 전환/배포 설계)를 릴리스 당일 기준으로 다시 묶어 봅니다.

## v0.167.0의 상태: 일정은 확정, 산출물은 지연될 수 있음

OpenTelemetry Collector는 공식적으로 릴리스 스케줄을 유지합니다. `v0.167.0`의 날짜는 `2026-12-07`로 잡혀 있습니다.

- [Collector release schedule 문서](https://github.com/open-telemetry/opentelemetry-collector/blob/main/docs/release.md?plain=1)

다만 이 날짜는 릴리스 매니저가 움직이는 기준일이지, 내가 원하는 시점에 GitHub Releases/패키지/Helm chart가 모두 동시에 정리돼 있다는 뜻은 아닙니다. 실제 운영에서는 릴리스 당일에 이미 nightly 이미지가 먼저 올라와 있고, 태그/릴리스 노트는 몇 시간~하루 정도 늦게 정돈되는 경우가 있습니다.

v0.167.0도 비슷합니다. Docker Hub 기준으로 `0.167.0-nightly.*` 태그는 이미 보입니다.

- [otel/opentelemetry-collector Docker tags](https://hub.docker.com/r/otel/opentelemetry-collector/tags)
- [otel/opentelemetry-collector-contrib Docker tags](https://hub.docker.com/r/otel/opentelemetry-collector-contrib/tags)

또한 GHCR 쪽(공식 releases 컨테이너 패키지)에서도 `0.167.0-nightly.*`가 올라오는 흐름을 확인할 수 있습니다.

- [opentelemetry-collector-releases/opentelemetry-collector 패키지 버전 목록](https://github.com/open-telemetry/opentelemetry-collector-releases/pkgs/container/opentelemetry-collector-releases%2Fopentelemetry-collector/versions?filters%5Bversion_type%5D=tagged)
- [opentelemetry-collector-releases/opentelemetry-collector-contrib 패키지 버전 목록](https://github.com/open-telemetry/opentelemetry-collector-releases/pkgs/container/opentelemetry-collector-releases%2Fopentelemetry-collector-contrib/versions?filters%5Bversion_type%5D=tagged)

이 상태에서 내가 원하는 건 두 가지입니다.

1) 릴리스 노트가 나오기 전이라도, 업그레이드로 깨질 가능성이 큰 축(feature gate/semconv)을 먼저 자동 검증합니다.
2) 릴리스가 확정되면, nightly를 release tag로 바꿔 끼우는 작업을 최소화합니다(이미 검증이 끝난 상태이므로).

## feature gate 제거는 부팅 계약으로 처리하는 게 가장 싸게 끝남

Collector의 feature gate는 CLI flag로 제어합니다. 문서에 명시된 형태는 다음과 같습니다.

- [Collector feature gate 문서](https://github.com/open-telemetry/opentelemetry-collector/blob/main/featuregate/README.md)

핵심은 lifecycle입니다.

- alpha: 기본 OFF, 켜야 적용
- beta: 기본 ON, 끌 수 있음
- stable: 영구 ON, 끄면 에러(혹은 최소한 강한 피드백)
- deprecated/removed: 지정 자체가 실패로 이어질 수 있음

여기서 운영 사고를 만드는 패턴은 보통 이겁니다.

- 과거에 무언가를 보수적으로 유지하려고 `--feature-gates=-X`를 설정해 둠
- X가 stable이 되어 더 이상 disable이 허용되지 않거나, 제거 버전에 도달해 gate 자체가 사라짐
- 업그레이드 후 Collector가 startup error로 죽음

v0.167.0과 직접 연결되는 구체 사례로는 Prometheus exporter 쪽에서 gate 제거 일정이 언급된 변경이 있습니다. `exporter.prometheusexporter.DisableAddMetricSuffixes`가 stable로 승격되면서, `--feature-gates`에서 해당 gate를 disable하려는 시도가 startup error가 되고, 이후 v0.167.0에서 제거될 예정이라는 안내가 나옵니다.

- [OpenTelemetry Collector Contrib 변경 요약(what’s new)](https://whatsnew.fyi/product/opentelemetry-collector-contrib)

내가 이걸 릴리스 노트 소비로 해결하지 않는 이유는 단순합니다.

- 릴리스 노트는 길고, 내가 쓰지 않는 컴포넌트 얘기가 더 많습니다.
- 반대로, feature gate는 내가 설정한 것만 보면 됩니다.
- 즉, 내 배포 템플릿에서 gate 목록만 뽑아서 새 이미지로 부팅 테스트를 하면, 이 클래스의 문제는 거의 0원에 차단됩니다.

### 스캔 대상 정의: 어디에 feature gate가 숨어 있나

현실적으로 feature gate는 여기저기에 흩어집니다.

- Helm values의 `extraArgs`
- Deployment/DaemonSet의 container args
- Operator가 제공하는 env var(예: `FEATURE_GATES` 같은 이름)
- Terraform/ArgoCD/Kustomize overlay

내 경우 Helm chart를 쓴다면, 결국 `helm template` 결과물(Kubernetes manifest)에 다 들어갑니다. 그러면 스캔의 입력은 Helm template 출력으로 고정하는 편이 가장 단단합니다.

### 계약 정의 1: 새 버전에서 Collector가 최소 1회는 정상 부팅해야 함

여기서 계약(contract)은 단순하게 잡습니다.

- 내가 렌더링한 config + args + env로 Collector 컨테이너가 뜬다.
- `validate` 커맨드로 config가 통과한다.

이 두 개만 통과해도 feature gate 제거로 인한 startup error는 대부분 걸러집니다.

Collector는 config validate/print-config 같은 명령을 제공합니다.

- [Collector configuration 문서](https://opentelemetry.io/docs/collector/configuration/)

특히 `print-config`는 최종 merge된 설정을 보는 데 유용한데, 현재 문서에서는 `otelcol.printInitialConfig` 같은 feature gate를 함께 요구하는 흐름이 있습니다. 나는 운영에서 `print-config`를 상시 쓰진 않지만, CI에서 config를 해석한 결과를 남기는 용도로는 꽤 쓸 만합니다.

### 구현: Helm 템플릿 기반 gate/args 스캔 + 컨테이너 validate

아래는 내가 실제로 쓰는 형태에 가깝게 만든 예시입니다. 핵심은 3단계입니다.

1) `helm template`로 manifest를 만든다.
2) manifest에서 Collector 컨테이너 args/env를 추출한다.
3) 새 이미지로 `otelcol-contrib validate`를 실행한다.

#### 디렉터리 구조

```text
repo/
  helm/
    values.yaml
  otel/
    collector.yaml
  ci/
    contract/
      extract-collector-args.sh
      run-validate.sh
  Makefile
```

#### `ci/contract/extract-collector-args.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

MANIFEST_FILE=${1:?manifest yaml path}

# 1) --feature-gates 플래그(있으면)
FEATURE_GATES=$(grep -oE -- "--feature-gates=[^\" ]+" "$MANIFEST_FILE" | head -n1 || true)

# 2) config 경로(차트마다 다르므로, 여기서는 가장 흔한 패턴 몇 가지를 우선)
CONFIG_ARG=$(grep -oE -- "--config(=| )[^
 ]+" "$MANIFEST_FILE" | head -n1 || true)

# 3) 결과를 env 파일 형태로 출력 (후속 스크립트에서 source)
{
  echo "FEATURE_GATES_ARG=${FEATURE_GATES}"
  echo "CONFIG_ARG=${CONFIG_ARG}"
} 
```

이 스크립트는 완벽한 YAML 파서가 아니라 grep 기반입니다. 대신 계약 테스트의 목적에 맞게, 실패 케이스(추출 실패)가 생기면 곧장 CI에서 깨지도록 만들면 됩니다. YAML 파싱을 제대로 하고 싶으면 `yq`로 `spec.template.spec.containers[] | select(.name==...)`을 타는 편이 낫습니다.

#### `ci/contract/run-validate.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

IMAGE=${1:?collector image}
CONFIG_FILE=${2:?collector config file path on host}
ARGS_ENV=${3:?env file path produced by extractor}

# shellcheck disable=SC1090
source "$ARGS_ENV"

# CONFIG_ARG가 없으면 우리가 정한 기본 경로를 강제로 씁니다.
# (차트/이미지에 따라 /etc/otelcol-contrib/config.yaml, /conf/collector.yaml 등 다양합니다)
CONFIG_MOUNT_DST="/etc/otelcol-contrib/config.yaml"

EXTRA_ARGS=()
if [[ -n "${FEATURE_GATES_ARG:-}" ]]; then
  EXTRA_ARGS+=("$FEATURE_GATES_ARG")
fi

docker run --rm \
  -v "${CONFIG_FILE}:${CONFIG_MOUNT_DST}:ro" \
  "$IMAGE" \
  otelcol-contrib validate --config="file:${CONFIG_MOUNT_DST}" \
  "${EXTRA_ARGS[@]}"
```

이 테스트는 feature gate가 제거되어 있으면 validate 단계에서 바로 실패합니다. 내가 원하는 건 이 실패가 릴리스 당일 production이 아니라 CI에서 먼저 터지는 것입니다.

### v0.167.0에서 특히 이 테스트가 이득인 이유

feature gate는 설계상 장기 API가 아닙니다. stable 이후 제거까지의 경로가 문서화돼 있고, 실제로 stable 단계에서는 disable 시 에러를 내도록 되어 있습니다.

- [feature gate lifecycle 설명](https://github.com/open-telemetry/opentelemetry-collector/blob/main/featuregate/README.md)
- [StageStable 동작(코드)](https://github.com/open-telemetry/opentelemetry-collector/blob/main/featuregate/stage.go)

즉, 업그레이드 때마다 제거되는 gate가 하나쯤 나오는 건 이상한 일이 아닙니다. 이상한 건 그걸 production에서 처음 보는 것입니다.

## semconv 기본값 전환은 출력 계약으로 처리해야 한다

feature gate 제거는 Collector가 죽으니 티가 납니다. semconv 기본값 전환은 반대로 티가 잘 안 납니다.

- 데이터는 들어옵니다.
- exporter도 성공합니다.
- 그런데 backend에서 쿼리 결과가 비거나, label join이 깨지고, cardinality가 달라집니다.

이 클래스의 문제는 릴리스 노트에서 모든 항목을 사람이 읽고 대응하는 방식으로는 비용이 감당이 안 됩니다. 대신 내가 실제로 보장해야 하는 출력(contract)을 작게 정의하고, snapshot/diff로 잡습니다.

### semconv 전환이 feature gate로 모델링되는 방식

Collector 쪽에는 semconv 전환을 feature gate로 다루는 RFC가 있습니다. 핵심은 `EmitV1*` / `DontEmitV0*` 두 개의 gate를 쌍으로 움직여서, v0/v1을 단독 혹은 병행(double publish)할 수 있게 만드는 방식입니다.

- [semconv feature gates RFC(문서 사본)](https://sources.debian.org/src/golang-opentelemetry-collector/0.152.0-1/docs/rfcs/semconv-feature-gates.md)

이 구조에서 실제 운영 사고는 보통 beta 승격 시점에 납니다.

- alpha: 기본 v0
- beta: 기본 v1

beta로 올라가면서 기본값이 바뀌고, 나는 아무 설정을 안 바꿨는데 output key가 바뀝니다.

실제 릴리스 노트/변경 요약에서도 이런 패턴이 계속 등장합니다. 예를 들어 `processor/k8sattributes`는 v1 semconv attribute name으로 전환하는 gate를 beta로 올려 기본 ON으로 만드는 안내가 있고, legacy name에 의존한 사용자는 gate를 꺼서 시간을 벌거나 dual emission으로 마이그레이션하라고 권합니다.

- [Collector Contrib 릴리스 노트 스니펫(예: k8sattributes semconv 전환)](https://github.com/open-telemetry/opentelemetry-collector-contrib/releases?after=receiver%2Fjmxreceiver%2Fv0.15.0)

또 다른 예로 `pkg/azurelogs`는 semconv 버전 의존성을 정리하면서 `EmitV1LogConventions`/`DontEmitV0LogConventions`류의 gate를 두고 전환을 유도합니다.

- [Collector Contrib CHANGELOG-API(azurelogs semconv 전환 언급 포함)](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/CHANGELOG-API.md)

v0.167.0에서 어떤 컴포넌트가 기본값 전환을 포함할지는 최종 릴리스 노트로 확정되지만, 내 관점에서는 그게 핵심이 아닙니다. 중요한 건, 기본값 전환은 앞으로도 계속 일어나고, 그때마다 내 파이프라인의 출력이 깨지지 않는다는 보장을 자동화하는 것입니다.

### 계약 정의 2: 내가 의존하는 attribute/label이 유지되어야 한다

이걸 크게 잡으면 끝이 없습니다. 나는 다음의 원칙으로 범위를 줄입니다.

- APM/SLO에 직접 연결되는 key만 계약으로 잡습니다.
- 나머지는 diff로만 기록하고, 실패 조건으로는 두지 않습니다.

예를 들어 내 조직에서 아래가 직접적으로 중요한 축이라면:

- `service.name` (리소스)
- `deployment.environment.name` 혹은 legacy key
- Kubernetes workload 식별(예: `k8s.namespace.name`, `k8s.pod.name` 등)
- HTTP server span의 status code key
- Prometheus 쿼리에 박혀 있는 label set

이런 것만 최소 계약으로 잡습니다. 이 글에서는 데이터 도메인 관점에서 label/attribute 변경이 실제로 분석 파이프라인을 깨는 케이스를 중점으로 보므로, Prometheus exporter와 fileexporter를 사용해 회귀 테스트를 구성합니다.

## 실행 가능한 파이프라인 계약 테스트: docker compose + file exporter 스냅샷

계약 테스트를 CI에서 돌릴 때, Kubernetes 클러스터까지 끌고 오는 건 비용이 큽니다. 대신 다음 조건만 만족하면 됩니다.

- Collector 이미지를 실제로 띄운다.
- OTLP로 테스트 데이터를 넣는다.
- exporter 바깥에서 관찰 가능한 형태로 스냅샷을 남긴다.

이때 file exporter가 유용합니다. 공식 문서의 설정 예시에도 `exporters: file: path: ./filename.json` 형태가 나옵니다.

- [Collector configuration 예시(파일 exporter 포함)](https://opentelemetry.io/docs/collector/configuration/)

Contrib의 `fileexporter`는 rotation/group_by/native compression 같은 운영 기능도 들어가 있어, 테스트 용도뿐 아니라 debugging에서도 쓸 만합니다.

- [fileexporter README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/exporter/fileexporter/README.md)

### 테스트 시나리오: semconv 영향이 큰 구간을 일부러 건드리기

내가 자주 쓰는 시나리오는 이렇습니다.

- traces: HTTP server span 1개
- logs: 서비스 로그 1개
- metrics: counter 1개(특정 label을 달아둠)

그리고 중요한 건 두 가지를 동시에 확인하는 겁니다.

1) key rename이 발생했는가
2) rename이 발생했더라도 내가 원한 마이그레이션 모드(dual publish 혹은 v1 only)대로 나왔는가

### docker compose 예시

아래 예시는 `otel/opentelemetry-collector-contrib:0.167.0-nightly.*` 이미지를 대상으로 합니다. Docker Hub에 nightly 태그가 올라오는 건 확인할 수 있습니다.

- [otel/opentelemetry-collector-contrib Docker tags](https://hub.docker.com/r/otel/opentelemetry-collector-contrib/tags)

`docker-compose.yml`:

```yaml
services:
  otelcol:
    image: otel/opentelemetry-collector-contrib:0.167.0-nightly.2de63ae
    command:
      - "--config=file:/etc/otelcol-contrib/config.yaml"
      # 여기에 실제 운영에서 쓰는 --feature-gates를 그대로 꽂습니다.
      # - "--feature-gates=-exporter.prometheusexporter.DisableAddMetricSuffixes"
    volumes:
      - ./collector.yaml:/etc/otelcol-contrib/config.yaml:ro
      - ./out:/out
    ports:
      - "4317:4317"

  telemetrygen:
    # telemetrygen은 OTLP 클라이언트라 Collector와 1:1로 버전이 맞을 필요는 없습니다.
    # 문서/사례에서 ghcr 이미지가 사용됩니다.
    # 실제 운영에서는 조직 표준에 맞춰 pin 하는 편이 낫습니다.
    image: ghcr.io/open-telemetry/opentelemetry-collector-contrib/telemetrygen:v0.105.0
    depends_on:
      - otelcol
    entrypoint: ["/bin/sh", "-lc"]
    command:
      - |
        set -e
        telemetrygen traces \
          --otlp-endpoint=otelcol:4317 \
          --otlp-insecure \
          --service="checkout" \
          --spans=1 \
          --duration=50ms \
          --attributes "deployment.environment.name=prod,http.request.method=GET,http.route=/api/orders" 
        telemetrygen logs \
          --otlp-endpoint=otelcol:4317 \
          --otlp-insecure \
          --service="checkout" \
          --logs=1 \
          --attributes "deployment.environment.name=prod" 
        telemetrygen metrics \
          --otlp-endpoint=otelcol:4317 \
          --otlp-insecure \
          --service="checkout" \
          --metrics=1 \
          --attributes "deployment.environment.name=prod" 
        echo "done"
```

telemetrygen 컨테이너 사용 예시는 Google Cloud 문서에서도 확인할 수 있습니다.

- [Google Cloud: Collector on COS 예시(telemetrygen 이미지 사용)](https://docs.cloud.google.com/stackdriver/docs/instrumentation/opentelemetry-collector-cos)

### Collector 설정: file exporter로 스냅샷 고정

`collector.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317

processors:
  batch:

exporters:
  file/snapshot:
    path: /out/snapshot.json

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [file/snapshot]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [file/snapshot]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [file/snapshot]
```

여기서는 의도적으로 단순화했습니다. 실제로는 production pipeline과 동일한 processor(예: `k8sattributes`, `resource`, `transform`, `attributes`, `routing`, `tail_sampling`)를 넣고 스냅샷을 뜨는 편이 가치가 큽니다.

예전에 OTLP JSON 파싱 강제 변화가 파이프라인을 어떻게 깨는지 정리했던 것처럼, 관측 파이프라인은 입력/출력 스키마 변화에 취약합니다.

- [OTLP JSON 엄격 파싱이 Collector 파이프라인을 깨는 방식](https://daewooki.github.io/posts/otlp-json-strict-parsing-breaks-pipeline/)

### 검증 로직: diff는 기록, 실패 조건은 최소 key로만

스냅샷을 그대로 diff하면 노이즈가 많습니다. timestamp, trace id, span id 같은 필드는 매번 바뀝니다. 그래서 나는 보통 두 단계를 둡니다.

1) 스냅샷에서 key set만 뽑아낸다.
2) 그 key set에 대해 최소 계약을 검사한다.

예시(`jq`를 쓴다고 가정):

```bash
#!/usr/bin/env bash
set -euo pipefail

SNAP=./out/snapshot.json

# 1) 모든 attribute key를 뽑아 key set으로 만든다.
# 실제 file exporter 포맷/구조에 맞춰 jq 경로는 조정해야 합니다.
# 여기서는 개념만 보여줍니다.

jq -r '.. | objects | .attributes? // empty | keys[]' "$SNAP" \
  | sort -u > ./out/attr-keys.txt

# 2) 최소 계약: service.name과 deployment.environment.name이 존재해야 한다.
# (service.name은 resource에 있거나 signal별로 전달될 수 있으니, 파이프라인에 맞춰 조건을 맞춥니다)

grep -q '^deployment.environment.name$' ./out/attr-keys.txt

# 3) 전환 구간 계약: legacy/v1 중 최소 하나는 존재해야 한다.
# 예: 어떤 semconv 전환에서 old_key -> new_key가 된다면,
# 마이그레이션 기간에는 둘 중 하나가 유지되는지 확인하고,
# dual publish 모드라면 둘 다 존재하는지 확인합니다.

# grep -qE '^(old_key|new_key)$' ./out/attr-keys.txt
```

여기서 포인트는 실패 조건을 작게 두는 겁니다. 전환기에는 v0/v1이 섞여 나오는 게 정상일 때도 많고, Collector 내부 구현이 바뀌면서 attribute가 이동(resource -> span 등)하기도 합니다. 그래서 나는 보통 다음 형태로 계약을 나눕니다.

- Must: 파이프라인의 라우팅/샤딩/인덱싱에 핵심인 key
- Should: 대시보드가 의존하지만 대체 경로가 있는 key
- Observe-only: diff는 기록하지만 실패시키지 않는 key

이 방식은 DB 업그레이드 때 OTel로 회귀를 잡는 것과 동일한 접근입니다.

- [MongoDB 9.0 업그레이드 리스크와 Queryable Encryption·OTel 검증](https://daewooki.github.io/posts/mongodb-9-upgrade-otel-qe-validation/)

## v0.167.0에서 semconv 회귀 테스트가 특히 필요한 구간

v0.167.0에서 실제로 어떤 기본값 전환이 들어올지는 최종 릴리스 노트로 확정되지만, 지금 시점에서 선제적으로 방어해야 하는 구간은 이미 드러나 있습니다.

- semconv 전환은 `EmitV1*`/`DontEmitV0*` 패턴으로 계속 확장되는 중입니다. (RFC 구조상 앞으로도 계속 늘어납니다.)
  - [semconv feature gates RFC](https://sources.debian.org/src/golang-opentelemetry-collector/0.152.0-1/docs/rfcs/semconv-feature-gates.md)
- Collector Contrib 쪽에서는 semconv 버전 정리/이행이 기능으로 계속 들어오고, azure logs처럼 명시적으로 feature gate로 제어합니다.
  - [Collector Contrib CHANGELOG-API](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/CHANGELOG-API.md)

여기서 내가 보는 실전 위험은 세 가지입니다.

1) label/attribute rename으로 쿼리 결과가 0이 되는 형태
2) dual publish로 cardinality가 폭증하는 형태(대시보드가 아니라 비용이 터짐)
3) backend 인덱싱/파티셔닝 키가 바뀌어 hot shard가 생기는 형태

그래서 semconv 회귀 테스트는 단순히 key 존재 여부뿐 아니라, 적어도 다음은 같이 봅니다.

- 특정 key의 distinct value 개수 변화(카디널리티)
- 특정 metric의 series 수 변화
- exporter에서 실패/드랍이 생기는지(특히 Prometheus remote write, Elasticsearch, Kafka)

이건 Collector 단독으로도 일부는 확인할 수 있습니다. Collector 자체 metric을 보고 파이프라인 실패를 감시하는 방식입니다.

## Helm/배포 템플릿: 버전 핀 + 카나리 롤아웃이 계약 테스트와 맞물려야 한다

계약 테스트가 CI에서 업그레이드 리스크를 줄여도, 배포 템플릿이 느슨하면 운영에서 다시 터집니다. 특히 Helm chart는 업그레이드 문서에서 내부 rewrite 동작을 명시적으로 다룹니다.

- [opentelemetry-collector Helm chart UPGRADING](https://github.com/open-telemetry/opentelemetry-helm-charts/blob/main/charts/opentelemetry-collector/UPGRADING.md?plain=1)

이 문서에는 `rewriteDeprecatedComponentNames` 같은 플래그가 deprecated component name을 자동 rewrite하는 동작을 설명합니다. 예시로 `filelog` receiver가 `file_log`로 rename된 이후, 플래그가 켜져 있으면 차트가 config를 자동으로 바꿔치기합니다. 이건 편의 기능이지만, 이미지 버전과 차트 버전이 엇갈리면 반대로 사고를 냅니다.

또한 chart가 Kubernetes distro(예: otelcol-k8s)로 정렬되는 과정에서, 이미지 repository를 명시적으로 설정하도록 요구하는 흐름도 문서에 나옵니다.

내가 여기서 취하는 전략은 세 가지입니다.

### 1) image는 tag만 핀하지 말고 digest까지 핀한다

nightly든 release든, 태그는 움직일 수 있습니다. 특히 official releases repo는 태그가 릴리스를 트리거하는 용도라 신뢰 기반이 다릅니다.

- [opentelemetry-collector-releases repo의 태그 주의사항](https://github.com/open-telemetry/opentelemetry-collector-releases)

그래서 나는 canary 단계에서는 반드시 digest pin을 붙입니다.

- CI가 검증한 이미지 digest = 배포가 실제로 띄울 이미지 digest

Helm values 예시:

```yaml
image:
  repository: otel/opentelemetry-collector-contrib
  tag: 0.167.0-nightly.2de63ae
  # digest: sha256:...
```

digest는 Docker Hub/GHCR 어디를 쓰든 확보 가능합니다.

### 2) canary는 트래픽 분할이 아니라 배포 대상 분할로 한다

Collector를 gateway 형태로 쓰면 트래픽 분할(예: Service 두 개, 일부 클라이언트만 canary로)도 가능합니다. 다만 내 경험상 더 안정적인 패턴은 배포 대상 분할입니다.

- DaemonSet 기반이면 canary node pool(혹은 label이 붙은 노드)에만 canary DaemonSet을 띄운다.
- Deployment 기반 gateway면, canary Deployment를 별도로 띄우고 특정 namespace만 endpoint를 바꿔 준다.

이렇게 하면, 업그레이드로 attribute가 바뀌었을 때 영향 범위가 명확합니다.

### 3) 차트의 rewrite 기능은 꺼두고, config는 내가 통제한다

차트의 rewrite는 업그레이드 편의를 주지만, Collector 업그레이드 리스크를 감추는 효과도 있습니다. 계약 테스트를 하려면 입력이 고정돼야 합니다.

- `rewriteDeprecatedComponentNames` 같은 자동 rewrite는 꺼두는 편이 테스트 신뢰성이 높습니다.
- 대신 조직 내에서 deprecated component name을 쓰지 않도록 lint/테스트를 둡니다.

이건 결국, 차트가 해주는 자동 변환을 신뢰할지, 내가 관리하는 config 계약을 신뢰할지의 선택입니다. 나는 후자를 택합니다.

## 릴리스 당일 운영 플로우: nightly로 선검증, release로 재핀

v0.167.0처럼 릴리스 날짜가 확정된 경우, 나는 보통 아래 순서로 움직입니다.

1) 릴리스 전날~당일 오전: `0.167.0-nightly.<commit>` 이미지로 계약 테스트를 먼저 통과시킨다.
   - 부팅 계약: validate/boot
   - 출력 계약: 스냅샷 key set / 최소 계약
2) canary 배포: digest pin으로 24시간 정도 흘려본다.
3) 공식 `0.167.0` 릴리스 태그가 나오면, 동일 digest인지 확인한다.
   - 동일하면 tag만 바꿔도 되지만, 나는 보통 digest를 계속 유지합니다.
   - 다르면, 새 digest로 계약 테스트를 다시 돌리고 canary를 한 번 더 태웁니다.

이 프로세스의 장점은 하나입니다.

- 릴리스 노트가 길든 짧든, 내가 실제로 잃으면 안 되는 관측 계약을 먼저 통과시킨다.

LLM/GenAI tracing처럼 관측 스키마가 더 빠르게 움직이는 영역에서는 이 방식이 더 중요합니다. semconv 전환은 앞으로도 계속 일어납니다.

- [LLM 앱은 왜 느린지가 아니라 왜 그런 선택을 했는지 추적해야 한다](https://daewooki.github.io/posts/llm-2026-opentelemetry-genai-tracing-1/)

## 정리

v0.167.0에서 신경 써야 할 포인트를 릴리스 노트 항목으로 외우는 건 확장성이 없습니다. 대신 업그레이드 리스크를 두 부류로 나누고, 각각을 테스트로 고정하는 편이 운영 비용이 가장 낮습니다.

- feature gate 제거/승격은 부팅 계약으로 막습니다.
- semconv 기본값 전환은 출력 계약(스냅샷/diff + 최소 key 보장)으로 막습니다.
- Helm/배포 템플릿은 image pin(digest)과 canary 대상 분할을 기본으로 설계합니다.

이렇게 하면 릴리스 당일에 할 일은 릴리스 노트를 정독하는 것이 아니라, 통과한 계약 테스트 결과를 확인하고 배포 버튼을 누르는 것으로 바뀝니다.

## 참고 자료

- [Collector release schedule 문서](https://github.com/open-telemetry/opentelemetry-collector/blob/main/docs/release.md?plain=1)
- [Collector feature gate 문서](https://github.com/open-telemetry/opentelemetry-collector/blob/main/featuregate/README.md)
- [featuregate Stage 구현](https://github.com/open-telemetry/opentelemetry-collector/blob/main/featuregate/stage.go)
- [Collector configuration 문서](https://opentelemetry.io/docs/collector/configuration/)
- [fileexporter README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/exporter/fileexporter/README.md)
- [Collector Contrib CHANGELOG-API](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/CHANGELOG-API.md)
- [semconv feature gates RFC(문서 사본)](https://sources.debian.org/src/golang-opentelemetry-collector/0.152.0-1/docs/rfcs/semconv-feature-gates.md)
- [opentelemetry-collector Helm chart UPGRADING](https://github.com/open-telemetry/opentelemetry-helm-charts/blob/main/charts/opentelemetry-collector/UPGRADING.md?plain=1)
- [otel/opentelemetry-collector Docker tags](https://hub.docker.com/r/otel/opentelemetry-collector/tags)
- [otel/opentelemetry-collector-contrib Docker tags](https://hub.docker.com/r/otel/opentelemetry-collector-contrib/tags)
- [opentelemetry-collector-releases repository](https://github.com/open-telemetry/opentelemetry-collector-releases)
- [OpenTelemetry Collector Contrib 변경 요약(what’s new)](https://whatsnew.fyi/product/opentelemetry-collector-contrib)
- [Google Cloud: Collector on COS 예시(telemetrygen 이미지 사용)](https://docs.cloud.google.com/stackdriver/docs/instrumentation/opentelemetry-collector-cos)
- [OpenTelemetry Collector 업그레이드를 계약 테스트로 바꾸기](https://daewooki.github.io/posts/otel-collector-upgrade-contract-tests/)
- [OTLP JSON 엄격 파싱이 Collector 파이프라인을 깨는 방식](https://daewooki.github.io/posts/otlp-json-strict-parsing-breaks-pipeline/)
- [MongoDB 9.0 업그레이드 리스크와 Queryable Encryption·OTel 검증](https://daewooki.github.io/posts/mongodb-9-upgrade-otel-qe-validation/)
- [LLM 앱은 왜 느린지가 아니라 왜 그런 선택을 했는지 추적해야 한다](https://daewooki.github.io/posts/llm-2026-opentelemetry-genai-tracing-1/)

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
