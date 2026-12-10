---
title: "Grafana 13.4.0 업그레이드: 대시보드·프로비저닝 회귀를 계약 테스트로 묶기"
description: "Grafana 13.4.0을 바이너리 교체가 아니라 UX·프로비저닝·플러그인·알림·로그 탐색 회귀를 검증하는 계약 테스트로 다룹니다."
date: 2026-12-10 19:51:24 +0900
categories: ["Data", "Grafana"]
tags: ["grafana", "observability-as-code", "provisioning", "contract-testing", "regression-testing", "cve"]
render_with_liquid: false
---

## 13.4.0을 ‘보안 패치’로만 처리하면 남는 기술 부채

Grafana 13.4.0은 2026-12-08에 릴리스되었고[^1], 같은 날 보안 권고가 게시됐습니다[^2]. 그리고 2026-12-09에 Grafana Labs 블로그가 13.4 기능 하이라이트를 정리했습니다[^3].

이 조합이 운영을 어렵게 만듭니다.

- CVE가 포함되면 업그레이드 타이밍이 당겨집니다.
- 같은 릴리스에 대시보드 편집 UX 변화가 들어오면, 배포 직후부터 사람의 행동 패턴이 달라집니다.
- 같은 릴리스에 프로비저닝 동작 변화가 들어오면, “대시보드는 코드”라고 말해 놓고도 실제로는 동기화가 미묘하게 어긋납니다.

그래서 나는 Grafana 업그레이드를 **계약 테스트**로 재구성합니다. “13.4.0으로 올렸다”가 아니라, “우리 조직이 Grafana에 기대는 불변 조건(contract)이 13.4.0에서도 유지된다”를 자동으로 증명하는 방식입니다.

여기서 계약은 기능 목록이 아닙니다.

- 운영팀이 대시보드를 편집할 때 권한 흐름이 의도대로 제한되는가
- 파일/Git/Repository 기반 **프로비저닝**이 동일한 리소스 정체성(identity)을 유지하는가
- 플러그인·알림·로그 탐색이 업그레이드 후에도 실패 모드가 바뀌지 않았는가

이 글의 목표는 “13.4.0에 뭐가 추가됐나”가 아니라, 업그레이드가 시스템(사람+프로세스+리소스 저장소)에 주는 변화를 테스트 가능한 형태로 정리하는 것입니다.

## CVE-2026-88965: 패치 적용 여부를 ‘버전’이 아니라 ‘전제 조건’으로 판단하기

이번 릴리스 노트에는 “Security: Fix CVE-2026-88965” 한 줄만 들어가 있지만[^4], 보안 권고에는 영향 조건과 공격 시나리오가 명확히 적혀 있습니다[^2]. 핵심은 이렇습니다.

- signup completion endpoint가 요청에 포함된 email address에 대한 소유(control)를 검증하지 않았습니다.
- user signup이 활성화된 인스턴스에서, 인증되지 않은 공격자가 타인의 email address로 signup을 완료할 수 있었습니다.
- 해당 email address로 pending organization invitation이 걸려 있으면, invitation code 없이도 초대된 role(최대 Org Admin)을 얻을 수 있는 조건이 생깁니다.
- 기본 설정은 signup disabled라서(권고문에 명시) 기본값 그대로인 인스턴스는 영향이 없습니다.
- fix 버전 범위는 12.4.17, 13.0.15, 13.1.12, 13.2.8, 13.3.3, 13.4.0 이상으로 공지돼 있습니다[^2].

여기서 운영 관점의 포인트는 “우리 버전이 취약하다/아니다”가 아니라, 다음 전제 조건이 실제로 만족되는지입니다.

1) user signup을 켜 둔 적이 있는가

- 테스트/PoC에서 켜고 prod에 설정이 남아 있는 경우가 흔합니다.
- SSO를 붙여도 signup endpoint가 살아 있는지, allow/disable 흐름을 실제 설정으로 확인해야 합니다.

2) 조직 초대(invitation)를 어떤 운영 프로세스로 쓰고 있는가

- 외부 협력사/일시적 온콜/장애 대응을 invitation으로 처리하는 팀은 영향도가 커집니다.
- invitation이 “권한 부여 장치”라면 CVE는 곧 접근 통제 모델이 뚫리는 문제입니다.

3) 즉시 업그레이드가 불가능할 때의 임시 완화책이 무엇인가

권고문 기준으로는 signup disabled가 default이며, signup이 disabled면 영향이 없습니다[^2]. 이건 임시 완화책이기도 합니다.

다만 나는 이 지점에서 업그레이드를 “보안 때문에 일단 올리고 끝”으로 처리하지 않습니다. 보안 포함 릴리스는 보통 조직이 가장 바쁠 때 빨리 적용되고, 그 과정에서 UX/프로비저닝 변화가 테스트 없이 흘러 들어오기 때문입니다.

## 대시보드 편집 UX 변화가 운영/권한 흐름을 바꾸는 방식

13.4는 “대시보드 편집이 더 쉬워졌다”로 요약되지만[^3], 운영에선 “편집이 더 쉬워졌으니 변경이 더 자주 일어난다”로 번역됩니다. 그 자체가 리스크입니다.

### Undo/Redo GA: 실수 복구 기능이 ‘편집 빈도’를 늘립니다

Undo/Redo는 13.4.0에서 GA로 들어갔고, 편집 세션에서 최대 100개 변경을 추적한다고 명시돼 있습니다[^5]. 대시보드 문서에도 동일하게 “최대 100 changes”가 들어갔습니다[^6].

이 기능은 UX 개선이지만, 운영팀 입장에선 이런 효과가 생깁니다.

- “일단 바꿔 보고, 되돌리면 되지”가 합리적인 선택이 됩니다.
- 편집 권한이 있는 사용자의 손이 더 자주 움직입니다.
- 결과적으로 변경 관리(change management)가 문서/승인 기반이 아니라 UI 기반으로 떠밀릴 수 있습니다.

내 경우 대시보드 변경을 Git Sync/리포지토리로 강제하는 조직에서는, Undo/Redo GA가 “UI 편집을 더 유혹하는 기능”이 됩니다. 프로비저닝이 write-back을 지원하더라도, PR 기반 리뷰를 강제하려면 테스트/정책이 필요합니다.

### Dashboard mode selector: ‘Edit 버튼’이 바뀌면 안내/Runbook이 깨집니다

13.4에는 dashboard mode drop-down이 들어갔습니다[^7]. 이건 단순 UI 변경 같지만, 운영에서는 자주 쓰는 Runbook/온보딩 문서가 깨지는 트리거입니다.

- “오른쪽 위 Edit 버튼 누르세요”가 더 이상 정확하지 않을 수 있습니다.
- 편집 상태/보기 상태를 구분하는 안내가 바뀌면, 권한 부족 이슈(왜 수정이 안 되냐)가 늘어납니다.

이런 문제는 기능 테스트로는 못 잡습니다. 실제 사용자 행위 경로를 테스트 케이스로 모델링해야 합니다.

### Query editor GA: panel 편집 비용이 내려가면, 표현식/변환이 더 자주 섞입니다

13.4에서 revamped query editor가 기본(default)이며 GA가 됐고, 필요하면 `queryEditorNext = false`로 classic editor를 유지할 수 있다고 공지돼 있습니다[^3].

운영에서 이 변화가 거슬리는 이유는, query editor가 “개별 쿼리”가 아니라 “데이터 파이프라인” 관점(queries/expressions/transformations/alert rules dependency)으로 사용자 인식을 바꾸기 때문입니다. 편집 UX가 좋아지면 이런 일이 생깁니다.

- 기존엔 PromQL만 바꾸던 사람이, expression/transformations까지 건드립니다.
- 알림 rule fingerprint 같은 내부 동작 변화가 섞이면(13.4 릴리스 노트에 Alerting fingerprint 변경이 들어감), 동일한 수정이라도 알림의 중복 제거/그룹핑 결과가 달라질 수 있습니다[^4].

나는 이런 변화를 “UX 변화로 인한 시스템 경계 이동”으로 봅니다. 단순히 UI가 예뻐진 게 아니라, 편집 가능한 표면적(surface area)이 넓어진 것입니다.

## 프로비저닝을 ‘파일 복사’가 아니라 Repository CRD 동기화로 취급해야 하는 이유

Grafana는 12.x~13.x에서 dashboard를 포함한 리소스를 Kubernetes 스타일 리소스 모델로 끌어오고 있습니다. 리소스 정의의 예시 자체가 `apiVersion`, `kind`, `metadata`, `spec`를 갖는 구조로 문서화돼 있습니다[^8].

대시보드 JSON도 이제 단일 모델이 아닙니다.

- Classic
- V1 Resource
- V2 Resource

이 세 가지 모델이 공존하고, V2가 “current schema”라고 명시돼 있습니다[^9]. 내부 변환 매트릭스와 지원 API 버전도 코드 레벨에서 관리됩니다[^10].

이 상황에서 “대시보드 JSON diff”로 회귀를 잡겠다는 접근은 실패하기 쉽습니다.

- 업그레이드로 spec 표현이 바뀌어도 기능적으로 동일할 수 있습니다.
- Grafana가 저장하면서 재정렬/기본값 주입을 합니다.
- schemaVersion 마이그레이션이 들어가면, 같은 대시보드가 다른 형태로 변환됩니다.

그래서 계약을 “표현”이 아니라 “행동/정체성/소유권”으로 둬야 합니다.

### file provisioning (local)도 Git Sync와 같은 Repository 리소스로 묶입니다

Grafana 문서는 file provisioning이 Git Sync와 같은 `Repository` CRD를 사용한다고 명시합니다[^11]. 그리고 이 설정은 `gcx`로 push할 수 있다고 안내합니다[^11].

- `spec.type: local`
- `spec.local.path`
- `spec.sync.target: folder|folderless`
- `spec.workflows`로 write 여부

또한 로컬 경로는 `permitted_provisioning_paths`에 의해 허용 경로가 제한됩니다[^11]. 기본값이 `devenv/dev-dashboards|conf/provisioning`이라는 것도 defaults.ini에 들어 있습니다[^12].

이 제약은 업그레이드 시에 “예전에는 됐는데 지금은 안 됨”을 만들기 쉬운 지점입니다.

- 컨테이너에서 bind mount 경로를 바꾸면 허용 경로와 어긋납니다.
- 로컬 repo 경로를 절대경로로 줄지 상대경로로 줄지에 따라 동작이 달라질 수 있습니다(문서는 permitted list가 working directory 기준으로 해석된다고 설명합니다).[^11]

### 13.4.0 릴리스에서 provisioning 관련 변경이 여러 개 들어왔습니다

13.4.0 릴리스 노트에는 provisioning 관련 항목이 연속으로 들어가 있습니다. 예를 들면 다음과 같습니다.

- “Always create and maintain folder metadata”
- “Preserve existing folder identities when creating children”
- “Retire provisioningFolderMetadata feature flag”
- “Filter repository resources by type”

이건 13.4.0 버전의 changelog에 그대로 나옵니다[^13].

이런 종류의 변경은 기능이 아니라 “정체성”을 흔듭니다.

- folder metadata가 항상 생성/유지되면, 폴더 UID/annotation이 예전과 달라질 여지가 생깁니다.
- “기존 folder identity 유지”는 긍정적인 변화처럼 보이지만, 실제로는 이전 버전에서 identity가 흔들렸던 케이스가 있었다는 뜻이기도 합니다.

운영에서는 이런 질문으로 번역됩니다.

- 업그레이드 후 폴더 UID가 바뀌지 않는가
- Git Sync가 관리하는 폴더/대시보드가 “관리됨(managed)” 상태로 유지되는가
- UI에서 저장한 변경이 다음 sync에 의해 덮어써지는 흐름이 여전히 동일한가

이 질문들이 바로 테스트 케이스가 됩니다.

## ‘업그레이드 회귀’를 계약으로 정의하는 방식

나는 Grafana 업그레이드에서 계약을 3층으로 정의합니다.

1) Identity contract: 같은 리소스가 같은 식별자로 남아야 한다

- folder UID, dashboard UID
- (가능하면) stable URL slug

2) Ownership contract: 누가 리소스를 관리하는지 추적 가능해야 한다

Grafana는 managed/provisioned 리소스에 대해 annotation으로 소유권과 source 정보를 기록합니다[^14].

- `grafana.app/managedBy`, `grafana.app/managerId` 같은 manager annotation
- `grafana.app/sourcePath`, `grafana.app/sourceChecksum`, `grafana.app/sourceTimestamp` 같은 source annotation

업그레이드로 provisioning 파이프라인이 바뀌면, 이 annotation 체계가 어긋날 수 있습니다. 회귀 테스트는 “UI에서 보이는 상태”가 아니라 “annotation이 의미를 유지하는지”를 보는 게 더 강합니다.

3) Behavior contract: 사용자가 하는 핵심 작업이 동일하게 성공/실패해야 한다

- 대시보드 렌더(패널 쿼리 + 변환 + 표시) 성공
- 알림/annotation API 호출 성공
- 로그 탐색에서 쿼리/스크롤 같은 핵심 동작 성공
- 플러그인 로딩 정책 유지

대시보드 regression에서 가장 강한 behavior contract는 “render 결과를 얻는다”입니다. Grafana가 실제 데이터를 끌고 와서 panel을 계산해야 하고, 플러그인도 로드돼 있어야 하며, (설정에 따라) 렌더링 서비스도 정상이어야 합니다.

이 부분은 image rendering이 특히 중요해졌습니다. Grafana 13부터 grafana-image-renderer 플러그인 지원이 제거됐다고 별도 공지가 나왔고[^15], 렌더링은 별도 서비스로 구성해야 한다는 문서가 있습니다[^16].

## 업그레이드 랩을 프로덕션과 같은 실패 모드로 만들기

여기서 중요한 건 “테스트 환경이 잘 뜬다”가 아니라, “프로덕션에서 겪는 실패 모드”를 그대로 재현하는 겁니다.

- 같은 DB 엔진(PostgreSQL/MySQL)을 씁니다.
- 같은 플러그인 디렉터리를 붙입니다.
- 같은 provisioning 방식(클래식 파일 provisioning + Repository 기반 provisioning 중 실제 쓰는 것)을 그대로 둡니다.

특히 13.4 업그레이드 가이드에는 DB migration 관련 주의사항이 들어 있습니다. annotation 테이블에 `alert_uid` 컬럼과 인덱스를 추가하고, 큰 annotation 테이블이면 startup이 길어지고, PostgreSQL에서는 인덱스 빌드 동안 annotation 테이블 write가 막힐 수 있다고 명시돼 있습니다[^17].

이건 “Grafana가 느려질 수 있다” 수준이 아니라, HA 구성을 포함하면 장애로 번역될 수 있는 종류입니다.

- rolling upgrade 중 일부 인스턴스가 migration lock에 막힙니다.
- alert state annotation 기록이 지연됩니다.
- 운영팀은 “업그레이드 했더니 알림이 이상하다”로 체감합니다.

그래서 나는 업그레이드 랩에서 다음을 꼭 같이 돌립니다.

- annotation 데이터가 많은 DB 스냅샷(가능하면 프로덕션에서 복제)
- alert evaluation이 실제로 돌아가는 규칙 세트

## 실전 코드: ‘대시보드/데이터소스/로그 탐색’ 회귀를 한 번에 검증하는 스모크 테스트

아래 코드는 의도가 분명한 형태로 구성했습니다.

- Grafana 13.4.0 컨테이너
- Prometheus + node-exporter
- Loki(선택) + 간단한 로그 생산기
- Grafana provisioning으로 data source와 dashboard를 주입
- Python 스크립트로 계약을 검증

완전히 모든 조직에 맞는 형태는 아닙니다. 대신 “어디를 바꿔야 우리 조직의 계약이 되느냐”가 명확하게 보이도록 만들었습니다.

### docker-compose.yml

```yaml
services:
  grafana:
    image: grafana/grafana:13.4.0
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin
      # file provisioning / repository 기반 provisioning을 함께 쓰는 조직은 이 값이 회귀 포인트가 됩니다.
      - GF_PATHS_PROVISIONING=/etc/grafana/provisioning
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - grafana-data:/var/lib/grafana
    depends_on:
      - prometheus
      - loki

  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro

  nodeexporter:
    image: prom/node-exporter:latest
    ports:
      - "9100:9100"

  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"
    command: -config.file=/etc/loki/local-config.yaml

volumes:
  grafana-data:
```

- Grafana 13.4.0 버전은 다운로드 페이지 기준으로 확인합니다[^1].
- Loki/Prometheus 이미지 tag를 고정하는 건 조직 표준에 맞춰 결정합니다. 업그레이드 랩은 재현성이 우선이라서, 나는 보통 내부 registry로 고정 tag를 미러링합니다.

### Prometheus 설정

`prometheus/prometheus.yml`

```yaml
global:
  scrape_interval: 5s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["prometheus:9090"]

  - job_name: nodeexporter
    static_configs:
      - targets: ["nodeexporter:9100"]
```

### Grafana provisioning: data sources

`grafana/provisioning/datasources/datasources.yml`

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true

  - name: Loki
    type: loki
    access: proxy
    url: http://loki:3100
```

프로비저닝의 기본 동작(파일로 정의된 data source를 startup에 적용)은 공식 provisioning 문서에서 설명합니다[^18].

### Grafana provisioning: dashboards

클래식 파일 provisioning은 `provisioning/dashboards`에 provider YAML을 둡니다.

`grafana/provisioning/dashboards/providers.yml`

```yaml
apiVersion: 1

providers:
  - name: "upgrade-lab"
    orgId: 1
    folder: "Upgrade Lab"
    type: file
    disableDeletion: false
    updateIntervalSeconds: 30
    allowUiUpdates: false
    options:
      path: /etc/grafana/provisioning/dashboards/json
      foldersFromFilesStructure: false
```

- `allowUiUpdates: false`는 “대시보드를 UI에서 고치지 말라”는 정책을 기술적으로 표현한 값입니다.
- `updateIntervalSeconds`가 10 이하일 때 filesystem watch 이벤트 의존으로 인해 환경에 따라 갱신이 누락될 수 있다는 경고가 문서에 들어 있습니다[^18]. 업그레이드 랩에서는 일부러 polling으로 만들어 실패 모드를 단순화하는 편입니다.

대시보드 JSON은 최소 1개는 “패널 렌더가 실제 쿼리를 실행하는지”를 검증할 수 있어야 합니다.

`grafana/provisioning/dashboards/json/contract-dashboard.json`

```json
{
  "dashboard": {
    "id": null,
    "uid": "contract-prometheus",
    "title": "Contract: Prometheus",
    "timezone": "browser",
    "schemaVersion": 39,
    "version": 1,
    "refresh": "10s",
    "panels": [
      {
        "type": "timeseries",
        "title": "up",
        "id": 1,
        "gridPos": {"x": 0, "y": 0, "w": 24, "h": 9},
        "targets": [
          {"refId": "A", "expr": "up", "legendFormat": "{{job}}/{{instance}}"}
        ]
      }
    ]
  },
  "folderUid": "",
  "overwrite": true
}
```

여기서 schemaVersion은 예시입니다. 실제 조직 대시보드에선 dashboard schema 모델이 여러 형태로 섞여 있을 수 있고, API 버전에 따라 표현이 달라집니다[^9]. 나는 업그레이드 회귀를 JSON diff가 아니라 behavior로 잡으려고 하기 때문에, JSON은 “실제로 쿼리가 실행되는 최소 단위”만 확보합니다.

### Python 계약 테스트 스크립트

`tests/requirements.txt`

```txt
requests==2.32.3
```

`tests/grafana_contract_test.py`

```python
import sys
import time
import requests

GRAFANA = "http://localhost:3000"
AUTH = ("admin", "admin")

def wait_health(timeout_sec: int = 120) -> None:
    deadline = time.time() + timeout_sec
    last = None
    while time.time() < deadline:
        try:
            r = requests.get(f"{GRAFANA}/api/health", timeout=3)
            last = (r.status_code, r.text)
            if r.status_code == 200:
                return
        except Exception as e:
            last = repr(e)
        time.sleep(2)

    raise RuntimeError(f"Grafana health check failed: {last}")

def require_datasource(name: str) -> dict:
    r = requests.get(f"{GRAFANA}/api/datasources", auth=AUTH, timeout=10)
    r.raise_for_status()
    for ds in r.json():
        if ds.get("name") == name:
            return ds
    raise RuntimeError(f"Datasource not found: {name}")

def prometheus_query(ds: dict, promql: str) -> None:
    # Grafana가 proxy로 Prometheus를 호출하는 경로를 태웁니다.
    r = requests.get(
        f"{GRAFANA}/api/datasources/proxy/{ds['id']}/api/v1/query",
        params={"query": promql},
        auth=AUTH,
        timeout=10,
    )
    r.raise_for_status()
    body = r.json()
    if body.get("status") != "success":
        raise RuntimeError(f"Prometheus query failed: {body}")
    data = body.get("data", {}).get("result", [])
    if not data:
        raise RuntimeError(f"Prometheus query returned empty result: {promql}")

def require_dashboard_uid(uid: str) -> None:
    r = requests.get(
        f"{GRAFANA}/api/dashboards/uid/{uid}",
        auth=AUTH,
        timeout=10,
    )
    r.raise_for_status()
    body = r.json()
    if body.get("dashboard", {}).get("uid") != uid:
        raise RuntimeError(f"Dashboard UID mismatch: expected={uid} got={body}")

def main() -> int:
    wait_health()

    prom = require_datasource("Prometheus")
    loki = require_datasource("Loki")

    # behavior contract 1: 핵심 datasource 쿼리가 Grafana proxy 경로로 성공한다.
    prometheus_query(prom, "up")

    # Loki는 랩 환경에서 로그를 반드시 넣지 않아도 헬스체크 용도로 readiness만 확인합니다.
    # (실서비스에선 여기 대신 특정 label/query를 고정해서 결과를 assert하는 편이 강합니다.)
    r = requests.get(
        f"{GRAFANA}/api/datasources/proxy/{loki['id']}/ready",
        auth=AUTH,
        timeout=10,
    )
    if r.status_code not in (200, 204):
        raise RuntimeError(f"Loki readiness failed: {r.status_code} {r.text}")

    # behavior contract 2: provisioning된 대시보드 UID가 유지된다.
    require_dashboard_uid("contract-prometheus")

    print("OK: contracts satisfied")
    return 0

if __name__ == "__main__":
    raise SystemExit(main())
```

실행

```bash
docker compose up -d
python -m venv .venv
source .venv/bin/activate
pip install -r tests/requirements.txt
python tests/grafana_contract_test.py
```

예상 출력

```txt
OK: contracts satisfied
```

이 스크립트는 일부러 단순하게 만들었습니다. 핵심은 “업그레이드 후에도 Grafana가 proxy 경로로 Prometheus를 질의하고 결과가 나온다”, “provisioning된 dashboard UID를 읽을 수 있다”를 빠르게 확인하는 겁니다.

여기까지가 최소 단위이고, 실제 조직에선 다음을 추가합니다.

- folder/folderUid 정책이 있으면 folder API로 identity를 추가 검증
- 특정 패널이 특정 기간에서 반환해야 하는 결과 shape을 고정(예: 95p latency는 series가 1개 이상)
- 변환/표현식이 섞인 패널을 포함
- Alert rule API를 통해 ruleset을 export/import 하며 결과를 검증

대시보드 API는 `/apis/dashboard.grafana.app/*` 체계로 문서화돼 있고, v1/v2 schema를 지원하며 Grafana가 변환해 읽어준다는 점이 명시돼 있습니다[^19]. 나는 업그레이드 계약 테스트에서 `/api/dashboards/uid/*` 같은 레거시도 계속 씁니다. 다만 장기적으로는 `/apis` 전환이 확실히 필요합니다.

## 플러그인 회귀: “서버가 떴다”가 아니라 “플러그인이 정책대로 로드됐다”를 본다

플러그인은 업그레이드 회귀에서 가장 자주 놓치는 부분입니다. 서버가 뜨더라도 특정 패널/데이터소스/앱 플러그인이 빠지면, 사용자는 “대시보드가 깨졌다”로만 인식합니다.

Grafana는 플러그인 signature verification을 기본 보안 메커니즘으로 두고, startup 시 모든 플러그인 signature를 검사하며, unsigned 플러그인은 로드/시작하지 않는다고 문서에 명시합니다[^20].

그래서 업그레이드 계약에 다음을 포함시키는 편이 안전합니다.

- startup 로그에 플러그인 검증 실패가 없는지
- `/api/plugins` 또는 UI 기반으로 signature 상태가 의도대로인지
- 필수 플러그인이 로드되지 않았을 때 테스트가 실패하게 만들기

13.4 업그레이드 가이드는 업그레이드 후 `grafana cli plugins update-all`로 플러그인 업데이트를 권장합니다[^17]. 나는 이걸 수동으로 하지 않고, 랩 단계에서 업데이트 후 contract test를 돌려서 “플러그인 업데이트가 오히려 깨는 것”까지 포함해 잡습니다.

## 알림/annotation 회귀: API breaking change를 ‘grep’과 ‘통합 테스트’로 같이 잡기

13.4.0에는 breaking change가 하나 명시돼 있습니다.

- Annotations API에서 deprecated `alertId` query parameter를 drop하고 `alertUID`를 지원합니다[^13].

여기서 문제는 Grafana UI가 아니라 외부 스크립트/운영툴입니다.

- incident timeline을 annotation으로 찍는 도구
- alert와 annotation을 연동하는 자체 서비스
- Grafana API를 때리는 오래된 자동화

나는 이 케이스를 다음 순서로 처리합니다.

1) 코드베이스 전체에서 `alertId`를 grep

- 대시보드 JSON
- 운영 자동화 스크립트
- Terraform/provider 설정

2) annotation 호출을 하는 경로가 있으면, 랩에서 실제로 13.4.0에 요청을 날려서 실패 형태를 캡처

그리고 장기적으로는 annotation API 자체가 `/api/annotations`에서 `/apis/annotation.grafana.app/v0alpha1`로 이동하고 있다는 공지가 있습니다[^21]. 그래서 나는 “이번 업그레이드에서 alertId만 바꾸고 끝”이 아니라, annotation 호출 레이어를 한 번 추상화해 두는 쪽을 택합니다.

## 로그 탐색 회귀: UI 개선 항목도 테스트 포인트로 번역해야 합니다

13.4.0 릴리스 노트에는 Logs 관련 개선이 여럿 들어가 있습니다(예: infinite scrolling, stack trace fullscreen, displayed fields controls deprecate 등)[^4].

이런 항목은 기능 테스트가 아니라 “사용자 경험 회귀”로 터지기 쉽습니다.

- 무한 스크롤이 들어가면, 백엔드 호출 패턴이 바뀝니다.
- 필드 표시 UI가 deprecated되면, 팀 내부 교육 자료가 깨지고, 탐색 루틴이 달라집니다.

나는 로그 탐색 회귀를 다음처럼 계약화합니다.

- “Loki query가 Grafana proxy를 통해 특정 시간 구간에서 200으로 응답하고, result type/shape가 기대와 같다”
- “Explore/Logs drilldown을 쓰는 팀이면, 해당 엔드포인트/플러그인이 로드돼 있다”

이 레이어는 UI 테스트(Playwright)로도 잡을 수 있지만, 우선순위를 낮추고 API/데이터 계약으로 먼저 고정하는 쪽이 비용 대비 효율이 좋았습니다.

## HA 클러스터에서는 13.4의 embedded NATS가 ‘업그레이드 리스크’이자 ‘업그레이드 보상’입니다

13.4에서 눈여겨볼 항목 중 하나가 embedded NATS입니다.

- 13.4+에서 `[nats]` 설정으로 embedded NATS message bus를 켤 수 있고, unified storage watches가 DB polling 대신 bus를 통해 변경을 전달받는다고 설명합니다[^22].
- HA 문서에서도 “13.4 이후 embedded NATS를 켜서 DB polling 부하를 줄일 수 있다”고 연결합니다[^23].
- 별도 가이드에서는 embedded NATS가 public preview이고, 포트/롤링 재시작 전략, watch가 Expired(HTTP 410)로 끝날 수 있는 동작 변화까지 구체적으로 설명합니다[^24].

이 기능은 업그레이드 회귀의 원인이 될 수도 있습니다.

- watch 기반 컴포넌트(Git Sync 포함)가 “폴링”을 가정하고 있으면, watch Expired 처리 방식 때문에 재동기화 패턴이 바뀔 수 있습니다.
- 네트워크 포트(기본 6222) 오픈이 필요하고, 이게 빠지면 클러스터 동작이 예기치 않게 바뀝니다[^24].

그래서 나는 embedded NATS는 업그레이드와 동시에 켜지 않습니다.

- 13.4.0 업그레이드 계약 테스트를 먼저 통과
- 그 다음 embedded NATS를 별도의 변경으로 분리
- 두 번째 변경에서 watch/동기화 관련 계약을 추가

이렇게 해야 실패 원인 추적이 단순해집니다.

## 반론과 회의론: “Grafana는 어차피 UI 툴인데 테스트까지 해야 하나”

이 반론은 현실적입니다. Grafana를 “대시보드 툴”로만 쓰는 조직이라면, 업그레이드를 테스트 자동화로 끌고 오는 게 과합니다.

다만 아래 조건 중 하나라도 해당되면 얘기가 달라집니다.

- Git Sync/file provisioning으로 대시보드를 제품처럼 배포한다
- 대시보드 변경이 장애 대응의 핵심 루틴이다
- 플러그인이 많고, 플러그인 업데이트가 잦다
- 알림 규칙을 Grafana에 강하게 결합했다

내 경험상, 이 조건을 만족하는 조직은 이미 Grafana를 “UI 툴”이 아니라 “운영 플랫폼”으로 쓰고 있습니다. 운영 플랫폼을 바이너리 교체로만 업그레이드하면, 결국 사람의 기억과 수작업 점검에 비용을 지불하게 됩니다.

예전에 나는 patch 업그레이드 자동화 설계를 따로 정리했는데[^25], minor 업그레이드는 여기에 UX/프로비저닝 층이 더 강하게 얹힙니다. 13.4.0은 그 전형에 가깝습니다.

## 결론: 13.4.0 업그레이드는 ‘바이너리 교체’가 아니라 ‘운영 계약의 재정의’입니다

13.4.0은 CVE-2026-88965를 포함한 보안 릴리스이고[^2], 동시에 대시보드 편집 UX 변화(Undo/Redo GA, mode selector, query editor GA)를 밀어 넣은 릴리스입니다[^3][^5][^7].

이런 릴리스는 “빨리 올려야 한다”와 “조심해야 한다”가 동시에 요구됩니다. 해결책은 체크리스트가 아니라 계약입니다.

- 대시보드 UX 변화는 권한/변경관리 흐름을 바꿉니다.
- provisioning 변화는 리소스 정체성과 소유권을 흔듭니다.
- 플러그인/알림/로그 탐색은 사용자 체감 장애로 이어집니다.

그래서 업그레이드를 “빌드/배포”가 아니라 “계약의 자동 검증”으로 재구성하는 편이 장기적으로 비용이 덜 듭니다.

## 참고 자료

- [Grafana 13.4 기능 정리 블로그](https://grafana.com/blog/grafana-13-4-release-all-the-latest-features/)
- [Grafana 13.4.0 다운로드 페이지](https://grafana.com/grafana/download/13.4.0?edition=oss&platform=linux)
- [Grafana v13.4.0 GitHub 릴리스](https://github.com/grafana/grafana/releases)
- [Grafana v13.4.0 변경 목록](https://changelogs.us/grafana/updates/v13.4.0/)
- [CVE-2026-88965 보안 권고](https://grafana.com/security/security-advisories/cve-2026-88965/)
- [What’s new in Grafana v13.4](https://grafana.com/docs/grafana/latest/whatsnew/whats-new-in-v13/whats-new-in-v13-4/)
- [Upgrade to Grafana v13.4](https://grafana.com/docs/grafana/latest/upgrade-guide/upgrade-v13/upgrade-v13.4/)
- [Set up file provisioning](https://grafana.com/docs/grafana/latest/as-code/provision-resources/file-path-setup/)
- [Set up Git Sync as code](https://grafana.com/docs/grafana/latest/as-code/git-sync/git-sync-setup/set-up-code/)
- [Work with managed resources](https://grafana.com/docs/grafana/latest/as-code/resources/manage-resources/)
- [Resources in Grafana](https://grafana.com/docs/grafana/latest/as-code/resources/)
- [Plugin signatures](https://grafana.com/docs/grafana/latest/administration/plugin-management/plugin-sign/)
- [Image Renderer plugin support removed](https://grafana.com/whats-new/2026-04-14-grafana-image-renderer-plugin-support-removed/)
- [Set up image rendering](https://grafana.com/docs/grafana/latest/setup-grafana/image-rendering/)
- [Dashboard HTTP API](https://grafana.com/docs/grafana/latest/developer-resources/api-reference/http-api/dashboard/)
- [Configure Grafana - nats](https://grafana.com/docs/grafana/latest/setup-grafana/configure-grafana/)
- [Set up Grafana for high availability](https://grafana.com/docs/grafana/latest/setup-grafana/set-up-for-high-availability/)
- [Set up NATS for high availability](https://grafana.com/docs/grafana/latest/setup-grafana/set-up-nats-for-high-availability/)
- [Legacy Annotations API deprecation notice](https://grafana.com/whats-next/2026-10-29-deprecation-notice-for-the-legacy-annotations-api/)
- [Dashboard JSON model 문서](https://github.com/grafana/grafana/blob/main/docs/sources/visualizations/dashboards/build-dashboards/view-dashboard-json-model/index.md)
- [dashboard migration README](https://github.com/grafana/grafana/blob/main/apps/dashboard/pkg/migration/README.md)
- [defaults.ini](https://github.com/grafana/grafana/blob/main/conf/defaults.ini)
- [Provision Grafana](https://grafana.com/docs/grafana/latest/administration/provisioning/)

[^1]: <https://grafana.com/grafana/download/13.4.0?edition=oss&platform=linux>
[^2]: <https://grafana.com/security/security-advisories/cve-2026-88965/>
[^3]: <https://grafana.com/blog/grafana-13-4-release-all-the-latest-features/>
[^4]: <https://github.com/grafana/grafana/releases>
[^5]: <https://grafana.com/whats-new/2026-12-02-undo-and-redo-dashboard-changes-is-now-generally-available/>
[^6]: <https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/create-dashboard/>
[^7]: <https://grafana.com/docs/grafana/latest/whatsnew/whats-new-in-v13/whats-new-in-v13-4/>
[^8]: <https://grafana.com/docs/grafana/latest/as-code/resources/>
[^9]: <https://github.com/grafana/grafana/blob/main/docs/sources/visualizations/dashboards/build-dashboards/view-dashboard-json-model/index.md>
[^10]: <https://github.com/grafana/grafana/blob/main/apps/dashboard/pkg/migration/README.md>
[^11]: <https://grafana.com/docs/grafana/latest/as-code/provision-resources/file-path-setup/>
[^12]: <https://github.com/grafana/grafana/blob/main/conf/defaults.ini>
[^13]: <https://changelogs.us/grafana/updates/v13.4.0/>
[^14]: <https://grafana.com/docs/grafana/latest/as-code/resources/manage-resources/>
[^15]: <https://grafana.com/whats-new/2026-04-14-grafana-image-renderer-plugin-support-removed/>
[^16]: <https://grafana.com/docs/grafana/latest/setup-grafana/image-rendering/>
[^17]: <https://grafana.com/docs/grafana/latest/upgrade-guide/upgrade-v13/upgrade-v13.4/>
[^18]: <https://grafana.com/docs/grafana/latest/administration/provisioning/>
[^19]: <https://grafana.com/docs/grafana/latest/developer-resources/api-reference/http-api/dashboard/>
[^20]: <https://grafana.com/docs/grafana/latest/administration/plugin-management/plugin-sign/>
[^21]: <https://grafana.com/whats-next/2026-10-29-deprecation-notice-for-the-legacy-annotations-api/>
[^22]: <https://grafana.com/docs/grafana/latest/setup-grafana/configure-grafana/>
[^23]: <https://grafana.com/docs/grafana/latest/setup-grafana/set-up-for-high-availability/>
[^24]: <https://grafana.com/docs/grafana/latest/setup-grafana/set-up-nats-for-high-availability/>
[^25]: <https://daewooki.github.io/posts/grafana-patch-upgrade-automation/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
