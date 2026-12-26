---
title: "ClickHouse 업그레이드 리스크를 system.changelog로 SQL화하기"
description: "26.12에서 changelog가 system.changelog 테이블로 노출됐다. Backward Incompatible Change를 SQL로 추출해 CI 게이트로 만드는 운영 패턴을 정리합니다."
date: 2026-12-26 11:46:04 +0900
categories: ["Database", "ClickHouse"]
tags: ["clickhouse", "upgrade-risk", "backward-incompatible", "ci-gate", "system-tables", "sql-automation"]
render_with_liquid: false
---

## 릴리스 노트를 읽는 팀과 쿼리로 다루는 팀의 차이

26.12 릴리스 콜(2026-12-17)에서 가장 운영 친화적인 변화는 기능 자체보다도 **changelog가 system table로 들어온 것**이라고 봤습니다. 발표 자료에 그대로 “The changelog is now a table”이 들어가고, 업그레이드 시 주의해야 할 항목을 `system.changelog`에서 바로 뽑는 데모가 나옵니다.[^1]

연말 릴리스는 늘 그렇듯이 변화 폭이 큽니다. stable 태그도 2026-12-24~25 사이에 연달아 올라왔고(예: `v26.12.6.9-stable` 2026-12-24, `v26.12.7.8-stable` 2026-12-25), 공식 패키지 채널에서도 stable 최신이 `26.12.7.8`(released 2026-12-25)로 잡혔습니다.[^2]

내가 운영에서 겪는 업그레이드 실패는 대체로 두 부류입니다.

1) 릴리스 노트에 적혀 있었는데 읽지 못한 경우
2) 읽었는데도 “내 서비스에 해당되는지”를 사람 머리로 분류하다가 놓친 경우

첫 번째는 프로세스로 잡힙니다. 두 번째는 데이터로 잡아야 합니다. `system.changelog`는 그 두 번째를 현실적으로 만들어 줍니다. 운영팀이 업그레이드를 “문서 읽기”가 아니라 “쿼리로 추출/필터링/승인/차단”하는 형태로 바꾸기 좋습니다.

이 글은 예전에 썼던 회귀 테스트/리허설 쪽 글의 연장선에 있습니다. 회귀 테스트로 “성능/리소스 리스크”를 수치화했다면, 이번에는 “backward incompatible change”를 자동 스캔해서 CI 단계에서 걸러내는 쪽입니다.

- [ClickHouse 26.10: 회귀 테스트로 업그레이드 리스크를 수치화하는 법](https://daewooki.github.io/posts/clickhouse-26-10-regression-benchmark-plan/)
- [ClickHouse 26.11 stable 업그레이드 리허설 템플릿](https://daewooki.github.io/posts/clickhouse-26-11-stable-upgrade-rehearsal/)

## system.changelog가 해결하는 문제와, 해결 못 하는 문제

### 해결하는 문제: “깨지는 변경”을 SQL로 좁히고, 증분으로 관리

릴리스 콜의 데모 쿼리는 매우 직관적입니다.

- 카테고리를 `Backward Incompatible Change`로 고정
- 기준 버전(예: 26.8 LTS) 이후로 범위를 제한
- 설명문 `description`에 키워드(예: JSON)를 걸어 관련 항목만 추림

발표 자료의 예시는 아래 형태입니다.[^1]

```sql
SELECT version, description
FROM system.changelog
WHERE category = 'Backward Incompatible Change'
  AND version > (26, 8, 0)
  AND description ILIKE '%JSON%';
```

이 형태가 의미 있는 이유는, 업그레이드를 할 때 진짜 필요한 건 “릴리스 전체 요약”이 아니라 “내가 쓰는 기능/타입/설정/클라이언트에 영향 있는 backward incompatible change 목록”이기 때문입니다.

그리고 이 목록은 매달 바뀝니다. 사람이 매달 PDF/Markdown을 읽고 체크리스트에 옮겨 적는 순간, 그 체크리스트는 한 달 뒤부터 신뢰도가 떨어집니다. `system.changelog`는 이 과정을 “쿼리 템플릿 + 승인된 예외 목록”으로 바꾸게 해 줍니다.

### 해결 못 하는 문제: 영향도 판단까지 자동으로 끝내지는 못함

`system.changelog`가 테이블이라고 해서, “우리 서비스에 영향 있음/없음”이 자동으로 끝나지는 않습니다. 결국 최종 판단은 사람이 해야 합니다.

다만 사람의 판단 지점을 바꿀 수는 있습니다.

- 예전: 릴리스 노트 전체를 읽고, 중요한 것 같은 걸 사람이 추림
- 지금: backward incompatible change 후보를 SQL로 최대한 줄이고, 줄어든 목록만 사람이 리뷰

운영에서 중요한 건 자동화 그 자체가 아니라 “사람이 봐야 하는 범위를 줄이는 자동화”입니다.

## system.changelog 데이터 모델을 운영 관점에서 해석하기

릴리스 콜에서 설명한 `system.changelog`의 행 단위는 “changelog entry 하나”입니다. 그리고 컬럼으로 다음을 언급합니다.

- `version`, `release_date`, `is_lts`
- `category`, `description`
- `pull_requests`, `authors`, `merged_by`[^1]

이 구성이 운영 자동화에 유리한 포인트는 세 가지입니다.

### 1) `category`가 있어 “깨지는 변경”만 바로 집을 수 있음

내가 CI 게이트로 만들고 싶은 건 보통 “새 기능”이 아닙니다. “깨지는 변경”입니다. `category = 'Backward Incompatible Change'` 하나로 1차 필터가 됩니다.[^1]

### 2) `version`이 튜플 비교 가능한 형태라, 범위 쿼리가 쉬움

발표 쿼리에서 `version > (26, 8, 0)`이 동작합니다. 즉, 버전이 문자열이 아니라 비교 가능한 타입(튜플 또는 유사 구조)로 들어가 있다는 뜻입니다.[^1]

이건 운영에서 결정적입니다.

- “현재 운영 버전”을 기준으로
- “업그레이드 대상 버전”까지
- 범위를 증분으로 쿼리

이 패턴이 되면, 매달 업그레이드 자동화는 거의 비슷한 쿼리로 유지됩니다.

### 3) PR 메타데이터(`pull_requests`, `authors`, `merged_by`)가 있어 “승인/예외 관리”가 가능

CI 게이트 설계를 할 때 가장 어려운 부분이 “예외(allowlist)를 뭘로 key 잡을까”입니다.

- 단순히 `description` 문자열을 key로 잡으면 문구가 바뀌는 순간 깨집니다.
- 릴리스 문서의 bullet 순서나 anchor로 key를 잡아도 취약합니다.

PR 번호는 상대적으로 안정적인 key입니다. `pull_requests`가 배열로 들어온다면(릴리스 콜 설명 그대로라면), CI에서는 “이 PR은 이미 리뷰했다/안 했다”를 테이블로 관리할 수 있습니다.[^1]

다만 `system.changelog`의 실제 타입/제약은 버전별로 바뀔 수 있으니, 도입할 때는 아래를 먼저 확인하는 게 안전합니다.

```sql
DESCRIBE TABLE system.changelog;
SELECT * FROM system.changelog LIMIT 1 FORMAT Vertical;
SELECT DISTINCT category FROM system.changelog ORDER BY category;
```

여기서 출력이 내가 기대한 형태(특히 `pull_requests`가 Array인지, PR이 숫자인지 문자열인지)와 다르면, 뒤에서 소개하는 쿼리의 `ARRAY JOIN`/타입 캐스팅만 조정하면 됩니다.

## Backward Incompatible Change를 뽑는 기본 쿼리 패턴

여기서부터는 “26.8 LTS에서 26.12 stable로 업그레이드”를 기준으로 설명합니다. 2026-12-25 기준 공식 패키지 채널에서 LTS 최신은 `26.8.76.5`, stable 최신은 `26.12.7.8`입니다.[^3]

### 범위 기반 추출: 기준 버전 이후의 backward incompatible change

```sql
WITH
    (26, 8, 0) AS from_version
SELECT
    version,
    release_date,
    is_lts,
    description,
    pull_requests
FROM system.changelog
WHERE category = 'Backward Incompatible Change'
  AND version > from_version
ORDER BY version, release_date;
```

이 쿼리는 “최신 stable로 가는 과정에서”가 아니라 “기준 버전 이후로 어떤 깨지는 변경이 있었나”를 뽑습니다. 운영에서 이게 더 쓸모 있는 경우가 많습니다.

- 업그레이드가 26.8 → 26.12라고 해도
- 실제로는 26.9/26.10/26.11/26.12를 한 번에 건너뛰는 것이고
- 리스크는 중간 버전에서 발생한 backward incompatible change까지 포함됩니다.

### 키워드 기반 2차 필터: 내 서비스에 관련 있는 영역만 더 좁히기

릴리스 콜에서도 키워드 필터를 같이 씁니다. 예시는 JSON이었습니다.[^1]

```sql
WITH
    (26, 8, 0) AS from_version
SELECT
    version,
    description
FROM system.changelog
WHERE category = 'Backward Incompatible Change'
  AND version > from_version
  AND description ILIKE '%JSON%'
ORDER BY version;
```

발표 자료에는 위 쿼리 결과로 (26,9,0), (26,10,0) 버전에 JSON 관련 backward incompatible change가 매칭되는 형태가 언급됩니다.[^1]

내 경우 운영에서 특히 자주 거는 키워드는 아래입니다.

- 타입/포맷: `JSON`, `Dynamic`, `Variant`, `DateTime`, `Decimal`, `Nullable`, `LowCardinality`
- 엔진/스토리지: `MergeTree`, `ReplacingMergeTree`, `CollapsingMergeTree`, `Replicated`, `Keeper`
- 네트워크/보안: `TLS`, `OpenSSL`, `S3`, `GCS`, `credential`
- 실행 의미론: `JOIN`, `GROUP BY`, `aggregate`, `-Merge`, `compatibility`
- 성능/리소스: `memory`, `spill`, `limit`

키워드 필터는 false positive가 있어도 괜찮습니다. 목적은 “사람이 봐야 할 후보군을 줄이는 것”입니다.

### PR 번호를 펼쳐서(ARRAY JOIN) allowlist와 조인하기

CI 게이트의 핵심은 “리뷰된 breaking change는 통과, 리뷰되지 않은 breaking change는 실패”입니다.

이때 `pull_requests`가 배열이라면, 아래처럼 PR을 펼쳐서 조인하기가 편해집니다.

```sql
WITH (26, 8, 0) AS from_version
SELECT
    c.version,
    c.release_date,
    pr AS pull_request,
    c.description
FROM system.changelog AS c
ARRAY JOIN c.pull_requests AS pr
WHERE c.category = 'Backward Incompatible Change'
  AND c.version > from_version
ORDER BY c.version, pr;
```

이 결과를 `ci.approved_breaking_prs` 같은 테이블과 LEFT JOIN해서 `approved IS NULL`만 남기면, “아직 리뷰 안 된 breaking change 목록”이 됩니다.

## 26.12에서 특히 조심해야 하는 변화들을 system.changelog 관점으로 분해하기

`system.changelog`가 주제이긴 하지만, 26.12 업그레이드 체크리스트를 만들려면 26.12의 큰 변화 축을 알아야 필터가 설계됩니다.

여기서 내가 눈여겨보는 축은 두 가지입니다.

1) 압축/스토리지 동작 변화(기본값/자동 선택의 변화)
2) 쿼리 의미론 변화(집계 state merge, spill, 최적화 등)

### 압축: 26.12부터 “codec 추천”이 달라진다

ClickHouse 공식 문서의 compression 가이드는 26.12를 기점으로 추천이 갈립니다.

- 26.12 이상: codec을 명시하지 말고 기본 codec + adaptive codec selection에 맡기라는 쪽이 1순위 추천으로 올라옵니다.
- 26.12 이전: adaptive codec selection이 기본 활성화가 아니었다고 명시합니다.[^4]

문서에는 “26.12 이후에는 merges 동안 adaptive codec selection이 integers/dates/decimals에 `T64`, floats에 `ALP` 등을 시도한다”는 취지로 서술되어 있고, “26.12 이전에는 기본으로 켜져 있지 않았다”는 점도 분명하게 적혀 있습니다.[^4]

릴리스 콜에서도 같은 변화가 데모로 등장합니다. `CODEC`를 선언하지 않은 테이블에서 `mergeTreeCodecBlockCounts`로 substream별로 어떤 codec이 적용됐는지 보여주고, 3 million rows 예시에서 26.11 대비 26.12 저장 용량이 크게 줄었다는 흐름으로 설명합니다.[^1]

이게 “깨지는 변경”이냐는 논쟁이 있을 수 있지만, 운영에서는 깨질 수 있습니다.

- 디스크 사용량이 급변하면 capacity planning이 깨집니다.
- CPU 사용량이 달라지면 ingest/query latency budget이 깨집니다.
- merges에서 codec selection이 바뀌면 background merge 부하 패턴이 달라집니다.

그래서 나는 backward incompatible change만 보지 않고, `system.changelog`에서 `description` 키워드로 `codec`, `compression`, `ZSTD`, `LZ4`, `T64`, `ALP` 같은 것을 같이 스캔하는 편입니다.

### 26.12의 새 codec들은 settings gate 뒤에 있다

26.12에서 Wallaby/MinLZ/MISA77 같은 codec이 언급되는데, 운영에서 중요한 건 “기본 활성화냐, opt-in이냐”입니다.

설정 파일(소스) 기준으로는 26.12에서 `enable_minlz_codec`, `enable_misa77_codec`, `enable_t64_codec_mask_variants` 같은 새로운 설정이 추가된 흔적이 보입니다.[^5]

즉, 적어도 MinLZ/MISA77은 settings로 gate되는 실험적 기능에 가깝고, 업그레이드 리스크 관점에서는 “기본값이 바뀌어서 갑자기 쓰이기 시작한다” 타입보다는 “누군가 enable 했을 때 운영 이슈가 난다” 타입입니다.

이런 류는 CI 게이트에서 “무조건 차단”보다 “감지 + 라벨링”이 더 실용적입니다.

- 운영 정책상 experimental 기능 사용을 금지한다면: enable settings 탐지로 차단
- 운영 정책상 부분 허용이라면: enable settings 사용 PR만 리뷰 대상으로 올림

`system.changelog`는 설정 변화까지 직접 구조화해주진 않지만(그건 `system.settings`/설정 히스토리 쪽 문제), 릴리스 단위로 어떤 기능이 들어왔는지 PR 기준으로 추적할 수 있는 발판은 됩니다.

## CI 게이트로 만들 때의 설계 원칙

내가 추천하는 형태는 아래입니다.

- CI에서 ClickHouse 26.12 컨테이너를 띄움
- `system.changelog`에서 “기준 버전 이후 backward incompatible change”를 쿼리
- 결과를 PR 단위로 펼침
- 리포지토리 안에 커밋되는 allowlist(승인 테이블)과 조인
- allowlist에 없는 항목이 1개라도 있으면 실패

여기서 중요한 건 “실패 조건”을 기술적으로 엄격하게 만드는 게 아닙니다. 실패 조건을 운영 프로세스와 붙이는 게 중요합니다.

- 실패 = 업그레이드 금지
- 실패 = 체크리스트 업데이트 필요
- 실패 = 업그레이드 리허설에서 검증 항목 추가 필요

팀 문화에 따라 선택이 달라집니다. 내 경우는 “업그레이드 브랜치의 CI에서는 실패”, “메인 브랜치에서는 경고(artifact로 리스트 남김)” 정도로 시작하는 편입니다.

## 실행 가능한 예제: Docker Compose + SQL 게이트

아래 예제는 2026-12-25 기준 stable 최신인 `26.12.7.8`로 고정합니다. 공식 패키지 채널의 stable 최신이 `26.12.7.8`인 점은 `packages.clickhouse.com`에서 확인할 수 있습니다.[^3]

Docker 이미지 태그 역시 `clickhouse/clickhouse-server:26.12.7.8` 및 `26.12.7.8-alpine` 같은 태그가 올라와 있습니다.[^6]

### 1) docker-compose.yaml

```yaml
services:
  ch:
    image: clickhouse/clickhouse-server:26.12.7.8
    ports:
      - "8123:8123"
      - "9000:9000"
    environment:
      CLICKHOUSE_DB: default
      CLICKHOUSE_USER: ci
      CLICKHOUSE_PASSWORD: ci
    ulimits:
      nofile:
        soft: 262144
        hard: 262144

  client:
    image: clickhouse/clickhouse-server:26.12.7.8
    depends_on:
      - ch
    entrypoint: ["bash", "-lc", "sleep infinity"]
```

서버와 클라이언트를 같은 이미지로 두는 이유는 단순합니다.

- 버전 mismatch가 줄어듭니다.
- CI에서 추가 패키지 설치가 줄어듭니다.

### 2) 승인(allowlist) 파일: approved_breaking_prs.csv

PR 번호를 key로 쓰는 형태를 추천합니다. `system.changelog`에 `pull_requests` 컬럼이 있다고 명시되어 있기 때문입니다.[^1]

```csv
pr,reviewed_at,owner,note
125570,2026-12-26,platform,"TLS verification default change reviewed"
```

이 파일은 운영팀이 “breaking change를 읽고, 우리 영향도를 판단하고, 대응/완화책을 기록했다”는 증거가 됩니다.

### 3) 게이트 쿼리: gate.sql

아래 쿼리는 다음을 합니다.

- 기준 버전(여기서는 26.8.0)을 잡음
- `Backward Incompatible Change`를 대상
- PR을 펼침
- allowlist에 없는 PR만 남김
- 남은 행이 있으면 CI 실패로 처리할 수 있게 출력

```sql
-- gate.sql

CREATE DATABASE IF NOT EXISTS ci;

DROP TABLE IF EXISTS ci.approved_breaking_prs;
CREATE TABLE ci.approved_breaking_prs
(
    pr UInt32,
    reviewed_at Date,
    owner LowCardinality(String),
    note String
)
ENGINE = TinyLog;

-- CSV를 stdin으로 넣을 것이므로, INSERT는 CI 스크립트에서 실행합니다.

WITH
    (26, 8, 0) AS from_version
SELECT
    c.version,
    c.release_date,
    pr AS pull_request,
    c.description
FROM system.changelog AS c
ARRAY JOIN c.pull_requests AS pr
LEFT JOIN ci.approved_breaking_prs AS a
    ON a.pr = pr
WHERE c.category = 'Backward Incompatible Change'
  AND c.version > from_version
  AND a.pr IS NULL
ORDER BY c.version, pr
FORMAT PrettyCompact;
```

`FORMAT PrettyCompact`는 사람이 CI 로그에서 읽기 쉬워서 붙였고, 머신 처리용이면 `FORMAT JSONEachRow`를 선호합니다.

### 4) CI에서 실행하는 bash 스크립트: ci_gate.sh

```bash
#!/usr/bin/env bash
set -euo pipefail

CH_HOST="ch"
CH_USER="ci"
CH_PASS="ci"

# ClickHouse가 뜰 때까지 대기
for i in {1..60}; do
  if clickhouse-client --host "$CH_HOST" --user "$CH_USER" --password "$CH_PASS" --query "SELECT 1" >/dev/null 2>&1; then
    break
  fi
  sleep 1
  if [ "$i" -eq 60 ]; then
    echo "ClickHouse is not ready" >&2
    exit 2
  fi
done

# 승인 테이블 생성 + 게이트 쿼리 실행 준비
clickhouse-client --host "$CH_HOST" --user "$CH_USER" --password "$CH_PASS" < gate.sql >/dev/null

# allowlist 주입
clickhouse-client --host "$CH_HOST" --user "$CH_USER" --password "$CH_PASS" \
  --query "INSERT INTO ci.approved_breaking_prs FORMAT CSVWithNames" \
  < approved_breaking_prs.csv

# 미승인 breaking change 추출
RESULT=$(clickhouse-client --host "$CH_HOST" --user "$CH_USER" --password "$CH_PASS" \
  --query "WITH (26, 8, 0) AS from_version
           SELECT count()
           FROM system.changelog AS c
           ARRAY JOIN c.pull_requests AS pr
           LEFT JOIN ci.approved_breaking_prs AS a ON a.pr = pr
           WHERE c.category = 'Backward Incompatible Change'
             AND c.version > from_version
             AND a.pr IS NULL")

if [ "$RESULT" -ne 0 ]; then
  echo "Unreviewed backward incompatible changes detected: $RESULT" >&2
  echo "Listing:" >&2
  clickhouse-client --host "$CH_HOST" --user "$CH_USER" --password "$CH_PASS" \
    --query "WITH (26, 8, 0) AS from_version
             SELECT c.version, c.release_date, pr, c.description
             FROM system.changelog AS c
             ARRAY JOIN c.pull_requests AS pr
             LEFT JOIN ci.approved_breaking_prs AS a ON a.pr = pr
             WHERE c.category = 'Backward Incompatible Change'
               AND c.version > from_version
               AND a.pr IS NULL
             ORDER BY c.version, pr
             LIMIT 200
             FORMAT PrettyCompact" >&2
  exit 1
fi

echo "OK: no unreviewed backward incompatible changes"
```

이 스크립트의 expected behavior는 명확합니다.

- 미승인 항목 0개: exit 0
- 미승인 항목 1개 이상: 목록 출력 후 exit 1

CI에서 gate로 쓰려면 exit code만 확실하면 됩니다.

### 5) 로컬 실행

```bash
docker compose up -d

docker compose exec -T client bash -lc "./ci_gate.sh"
```

내가 실제로는 여기서 한 단계 더 가서,

- `from_version`을 하드코딩하지 않고 운영 버전에서 읽거나
- 업그레이드 PR에 “from_version/to_version”을 명시하고
- 그 값을 CI 입력으로 넣습니다.

그렇게 하면 “매번 같은 26.8 기준으로 스캔”이 아니라, “내가 지금 올리는 업그레이드 범위만 스캔”이 됩니다.

## 범위를 더 정확히 잡기: 26.8 LTS에서 26.12 stable로 가는 경우

현실에서는 “운영이 정확히 26.8.0이냐”가 아닙니다. 운영은 `26.8.XX.YY`처럼 패치가 계속 붙습니다. 2026-12-25 기준 LTS 채널 최신도 `26.8.76.5`입니다.[^3]

그래서 나는 `from_version`을 보통 세 가지 중 하나로 잡습니다.

1) 운영에서 `SELECT version()`으로 읽어온 현재 버전
2) “우리가 지원하는 최소 버전”(예: 26.8 LTS의 최소)
3) 업그레이드 경로에서 실제로 밟는 staging 버전

`system.changelog`가 튜플 비교를 지원하니까, 운영 버전을 튜플로 변환만 할 수 있으면 1)도 충분히 가능합니다.

## 함정과 트레이드오프

### 1) category 분류가 100% 완벽하다고 가정하면 안 된다

`Backward Incompatible Change`로 분류되지 않았지만 실질적으로 깨질 수 있는 변화는 항상 있습니다.

예를 들어 compression 쪽은, 공식 문서에서 26.12를 기준으로 추천과 기본 동작이 달라졌음을 명시합니다.[^4]

이런 류는 category로만 잡히지 않을 수 있으니, 운영에서는 두 단계로 보는 쪽이 낫습니다.

- 1차: category 기반(정확도 높음)
- 2차: 키워드 기반(재현율 높임)

CI 게이트는 1차만 “차단”으로 쓰고, 2차는 “리포트”로 쓰는 구성이 현실적입니다.

### 2) PR 단위 allowlist는 “한 번 리뷰하면 끝”이 아니다

PR 하나가 backward incompatible change 하나에 1:1로 대응한다는 보장은 없습니다.

- 하나의 PR이 여러 변경을 포함할 수 있고
- 같은 종류의 breaking change가 후속 PR에서 보완/수정될 수 있습니다.

그래도 PR allowlist가 실용적인 이유는, 운영 체크리스트가 어차피 100% 자동화되지 않기 때문입니다. “최소 단위의 추적 가능성”이 중요합니다.

내 경우는 allowlist 행에 `note`를 길게 적습니다.

- 어떤 기능이 영향인지
- 어떤 쿼리/테이블/클라이언트가 해당되는지
- 완화책(예: 특정 setting, compatibility 옵션, 테스트 추가)

### 3) mixed-version cluster에서의 적용 위치

`system.changelog`로 “업그레이드 대상 버전의 breaking change”를 읽어야 한다면, 그 쿼리는 어디서 실행해야 할까요?

- 운영 클러스터(업그레이드 전): 아직 26.12가 아니라서 `system.changelog`가 없을 수 있음
- 업그레이드 후 클러스터: 이미 업그레이드가 끝난 뒤라 gate 의미가 없음

그래서 CI 게이트는 “대상 버전 컨테이너”를 따로 띄우는 방식이 가장 단순합니다. 이 글의 Docker Compose 예제가 그 모델입니다.

## 도입 판단 기준

`system.changelog`를 CI 게이트로까지 밀어붙일 가치가 있는 팀은 보통 아래 조건을 가집니다.

- ClickHouse를 핵심 시스템으로 쓰고, 업그레이드가 정기적으로 발생한다.
- 운영 리스크가 단순 장애를 넘어 데이터 정확성/보안 설정 변화까지 포함된다.
- 업그레이드 체크리스트가 문서로만 존재하고, 최신성이 떨어진다.
- 업그레이드 실패 비용이 크고, 실패를 “사전에 발견”하는 쪽이 싸다.

반대로 ClickHouse 버전을 거의 올리지 않거나(예: 1년에 한 번), 업그레이드 때마다 충분한 수동 리허설을 하되 규모가 작아서 문서로 커버가 되는 조직이라면, CI 게이트까지는 과할 수 있습니다.

내 결론은 단순합니다. backward incompatible change는 사람이 읽어야 하지만, 사람이 읽기 전에 SQL이 먼저 걸러줘야 운영이 굴러갑니다.

## 참고 자료

- [ClickHouse: Release 26.12 Call 발표 자료(2026-12-17)](https://presentations.clickhouse.com/2026-release-26.12/)
- [ClickHouse GitHub Releases (26.12 stable 태그 게시 시점 확인)](https://github.com/clickhouse/clickhouse/releases)
- [ClickHouse packages: stable 26.12.7.8 / lts 26.8.76.5 (released 2026-12-25)](https://packages.clickhouse.com/)
- [clickhouse/clickhouse-server Docker tags (26.12.7.8 등 이미지 태그)](https://hub.docker.com/r/clickhouse/clickhouse-server/tags)
- [Compression in ClickHouse 공식 문서(26.12 이후 추천 및 adaptive codec selection 언급)](https://clickhouse.com/docs/guides/clickhouse/data-modelling/compression/compression-in-clickhouse)
- [ClickHouse Settings.cpp (26.12에서 MinLZ/MISA77 관련 설정 추가 흔적)](https://fossies.org/linux/ClickHouse/src/Core/Settings.cpp)
- [ClickHouse 2026 Changelog (공식 changelog 문서)](https://clickhouse.com/docs/resources/changelogs/oss/2026)

[^1]: <https://presentations.clickhouse.com/2026-release-26.12/>
[^2]: <https://github.com/clickhouse/clickhouse/releases>
[^3]: <https://packages.clickhouse.com/>
[^4]: <https://clickhouse.com/docs/guides/clickhouse/data-modelling/compression/compression-in-clickhouse>
[^5]: <https://fossies.org/linux/ClickHouse/src/Core/Settings.cpp>
[^6]: <https://hub.docker.com/r/clickhouse/clickhouse-server/tags>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
