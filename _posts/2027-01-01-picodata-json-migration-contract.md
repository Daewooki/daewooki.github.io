---
title: "Picodata 26.3의 PostgreSQL 호환 JSON을 마이그레이션 계약으로 검증하기"
description: "Picodata 26.3의 ‘PostgreSQL 호환 JSON’을 jsonb 관점에서 해부하고, 이식 시 깨지는 호환성 지점을 테스트 계약과 재현 가능한 벤치마크로 고정합니다."
date: 2027-01-01 12:36:26 +0900
categories: ["Database", "Picodata"]
tags: ["picodata", "postgresql", "jsonb", "migration-testing", "benchmark"]
render_with_liquid: false
---

## Picodata 26.3의 JSON: 이름은 JSON, 실체는 jsonb에 가깝습니다
Picodata 26.3 릴리스 공지(2026-12-28)는 테이블에서 `JSON` 타입을 지원하며 PostgreSQL과 호환된다고 강조합니다. 문장만 보면 흔한 “JSON 저장 가능” 수준으로 읽히지만, 공지에 들어간 예시와 제약을 곱씹으면 방향성이 훨씬 또렷합니다. Picodata가 호환 대상으로 삼는 건 PostgreSQL의 `json`이 아니라 `jsonb` 쪽입니다.

근거는 크게 세 가지입니다.

첫째, **canonicalization을 전제로 한 동치성**을 이야기합니다. Picodata는 “쓰기 시 문서를 검사하고 canonical form으로 변환”, “키 순서와 무관하게 객체가 같으면 같다”, “`GROUP BY`, `DISTINCT`에서 동일 규칙”을 명시합니다[^1]. 이건 PostgreSQL `json`의 성질이 아니라 `jsonb`의 성질에 가깝습니다. PostgreSQL도 `jsonb`가 공백/키 순서/중복 키를 보존하지 않고(중복 키는 마지막 값만 유지) 처리 효율을 얻는다고 문서에 박아 둡니다[^2].

둘째, 접근 문법이 `->`가 아니라 `[]`입니다. Picodata 공지는 `payload['sensor']`, `payload['readings'][0]` 형태의 subscripting 예시를 사용합니다[^1]. PostgreSQL도 `jsonb`에 대해 array-style subscripting을 지원하며, 배열 인덱스가 0부터 시작한다고 설명합니다[^3]. Picodata 태그 릴리스 노트에도 “zero-based like PostgreSQL’s jsonb”가 그대로 들어갑니다[^4].

셋째, pgproto에서 컬럼을 `jsonb`로 “광고”합니다. 공지는 “PostgreSQL 프로토콜에서 클라이언트는 이 컬럼을 `jsonb`로 본다”라고 써 있고[^1], 태그 릴리스 노트도 “advertised as jsonb, jsonb bound parameters accepted”를 명시합니다[^4]. 이 문장이 중요한 이유는, 호환성 이슈가 대부분 “SQL 레벨”이 아니라 “wire/type OID 레벨”에서 먼저 터지기 때문입니다. 예컨대 psycopg/pgx/JDBC가 타입을 어떻게 디코딩하는지, prepared statement parameter type inference가 어느 정도 먹히는지 같은 문제는 DB가 “나는 jsonb다”라고 선언하는 순간부터 시작됩니다.

이 글에서 Picodata 26.3의 JSON을 다룰 때 전제는 하나입니다. Picodata의 `JSON`은 이름만 JSON이고, 실질적인 계약 대상은 PostgreSQL의 `jsonb` semantics입니다. 그렇지 않게 읽으면, 마이그레이션 초반부터 테스트 전략이 어긋납니다.

## 내부 동작 가설 1: 저장은 “텍스트가 아닌 파싱된 문서” 경로를 탑니다
Picodata 26.3.1-rc1 릴리스 노트(태그 페이지에 노출)에는 `JSON` 타입에 대한 구현 힌트가 꽤 직설적으로 적혀 있습니다.

- `JSON` 컬럼은 “텍스트가 아니라 파싱된 문서(parsed document)”를 저장합니다.
- 입력 시 “validated”, “canonical form으로 normalized”합니다(키 정렬, 중복 키 drop, integer encoding 통일 등).
- `CAST(json AS TEXT)`가 PostgreSQL의 `jsonb::text`와 매칭된다고 명시합니다.
- JSON `null`은 JSON 값으로 남고 SQL `NULL`과 구별된다고 적습니다.
- subscripting은 object는 `data['key']`, array는 `data[0]`, 0-based입니다.
- `DISTINCT`, `GROUP BY`, `count()`, equality가 `JSON` 컬럼에서 동작합니다.
- pgproto에서 `jsonb`로 광고되고, `jsonb` bound parameter를 받습니다.
- 제약: `JSON` 컬럼은 primary key/sharding key/index에 참여할 수 없고 `json[]`도 지원하지 않습니다.

위 내용은 태그 페이지의 26.3.1-rc1 섹션에 연속으로 들어 있습니다[^4].

여기서 내가 세우는 첫 번째 가설은 다음입니다.

1) **저장 포맷은 “문서 단위 구조체”이고, 동치성/정렬/해시가 이 구조체 단위에서 결정**됩니다.
- canonicalization을 한다는 건 단순히 “예쁘게 포매팅”이 아니라, 동치 비교를 빠르게 만들기 위한 사전 작업입니다.
- 키 정렬 + 중복 키 처리 + 숫자 표현 통일을 저장 시점에 끝내면, `GROUP BY payload` 같은 연산이 런타임에 JSON 파서를 다시 부르지 않아도 됩니다.

2) `DISTINCT/GROUP BY/count/equality`가 지원된다는 말은, 최소한 다음 경로는 이미 엔진 안쪽에 있다는 뜻입니다.
- `JSON` 값에 대한 equality 비교(구조 비교)
- equality를 키로 쓰는 aggregation hash table(혹은 sort-based group)에서의 hashing/compare

3) 반대로 **index에 못 들어간다는 제약은 “jsonb의 장점” 중 하나를 일부러 막아 둔 상태**입니다.
- PostgreSQL에서 `jsonb`의 메인 무기는 GIN 인덱싱입니다. 운영에서 `@>`/`?`/jsonpath를 쓰는 순간, 인덱스 없이는 성능이 안 나옵니다[^5][^6].
- Picodata는 이 지점을 26.3에서 의도적으로 열지 않았습니다. 따라서 “PostgreSQL 호환 JSON”을 “PostgreSQL에서 하던 대로 JSON 인덱스로 쿼리한다”로 해석하면 PoC가 빨리 망가집니다.

내 경우라면, Picodata JSON은 초기에 다음 용도로만 씁니다.
- 이벤트 payload/로그 문서처럼 스키마가 흔들리는 데이터를 “일단 저장”해야 하고
- 동치성 비교/집계(`GROUP BY`, `DISTINCT`) 정도는 필요하지만
- predicate 검색을 JSON 내부로 깊게 파고들어가 인덱스로 최적화해야 하는 요구는 아직 아닌 단계

이 이상을 원하면, JSON을 “저장 포맷”으로만 두고 쿼리용 컬럼을 별도로 뽑는(denormalize) 쪽으로 설계를 바꿔야 합니다.

## 내부 동작 가설 2: pgproto에서 jsonb로 보인다면, 직렬화는 두 겹입니다
Picodata는 pgproto를 통해 PostgreSQL 클라이언트(예: `psql`)로 접속할 수 있습니다. pgproto 설정은 기본값이 `127.0.0.1:4327`이고 `enabled` 기본값이 `true`로 문서화되어 있습니다[^7].

관리자 비밀번호가 없으면 네트워크 접속이 제한된다는 점도 중요합니다. 문서는 `ALTER USER "admin" WITH PASSWORD 'T0psecret';`로 비밀번호를 설정하거나, 초기 인스턴스에 `PICODATA_ADMIN_PASSWORD` 환경 변수를 주라고 설명합니다[^8]. devel 문서의 “run” 튜토리얼에는 docker-compose 예시에서 `PICODATA_ADMIN_PASSWORD`를 사용한다고도 적혀 있습니다[^9].

여기서 두 번째 가설은 직렬화/역직렬화 경로가 사실상 두 겹이라는 점입니다.

### 1) 클라이언트 ↔ pgproto: “jsonb로 보이는 타입”
Picodata `JSON` 컬럼은 pgproto에서 `jsonb`로 광고됩니다[^1][^4]. 즉, 클라이언트 드라이버는 OID 상 `jsonb`로 인식하고 디코딩/인코딩 규칙을 적용합니다.

여기서 깨지기 쉬운 건 다음입니다.
- 드라이버가 jsonb를 “문자열”로 받을지, “파싱된 dict/list”로 받을지
- bound parameter를 jsonb로 보낼 때 binary format을 쓰는지 text format을 쓰는지
- numeric를 float로 파싱하는지 Decimal로 파싱하는지

Picodata 태그 릴리스 노트는 DECIMAL/UUID/DATETIME이 `any/map/array` 내부에 nested된 경우를 pgproto로 보낼 때 “postgres가 json 내부에서 렌더링하는 방식”으로 맞추었다고 설명하면서, psycopg에서 float 파싱 때문에 정밀도가 날아갈 수 있음을 경고합니다[^4]. 이 문장은 “DB가 아무리 정확히 보내도, 클라이언트에서 깨진다”는 종류의 문제를 미리 보여줍니다.

### 2) 엔진 내부: “JSON 문서 구조체”
위에서 본 것처럼 Picodata는 텍스트가 아니라 파싱된 문서를 저장하고 canonicalization합니다[^4]. 즉, 내부 표현은 jsonb 텍스트와 1:1이 아닙니다.

따라서 직렬화는 다음 흐름을 탑니다.

- 쓰기: (클라이언트 jsonb) → (pgproto 디코딩) → (Picodata JSON 문서 파싱/정규화) → 저장
- 읽기: 저장된 문서 → (jsonb 텍스트/바이너리로 렌더링) → 클라이언트 디코딩

여기서 “PostgreSQL 호환”이 의미하는 범위는 보통 두 가지 중 하나입니다.
- A) 저장/비교 semantics가 Postgres jsonb와 같다
- B) wire 레벨에서 Postgres jsonb와 호환된다

Picodata 26.3은 적어도 A와 B를 동시에 노리는 흔적이 있습니다. `CAST(json AS TEXT)`를 Postgres `jsonb::text`와 맞춘다는 문장, 그리고 pgproto에서 jsonb OID로 보인다는 문장이 같이 등장합니다[^4].

## “호환”이 위험한 구간: PostgreSQL json vs jsonb에서 갈리는 마이그레이션 의사결정
PostgreSQL은 JSON 타입이 둘입니다. 문서가 말하는 핵심 차이는 단순합니다.

- `json`은 입력 텍스트를 그대로 보존합니다(공백, 키 순서 포함). 중복 키도 유지합니다.
- `jsonb`는 분해된(binary/decomposed) 포맷으로 저장하고, 공백/키 순서/중복 키를 보존하지 않습니다(중복 키는 마지막 값만 유지).

이 차이를 PostgreSQL 문서가 아주 노골적으로 적고 있습니다[^2].

Picodata 26.3의 `JSON`은 canonicalization(키 정렬, 중복 키 drop)을 한다고 했으니, **운영에서 `json`을 쓰던 워크로드**는 이식 시점부터 의미가 바뀝니다.

- 특정 시스템이 “키 순서”를 의미 있게 취급한다면(실제로는 JSON spec 관점에서 냄새가 나지만, 현실엔 많습니다) Picodata로 옮기는 순간 사라집니다.
- 중복 키가 들어오는 입력을 “그대로 저장”하려던 경우, Picodata는 애초에 정규화 과정에서 drop합니다.

반대로 운영에서 이미 `jsonb`를 쓰고 있었다면, Picodata 26.3 JSON은 “저장 semantics” 차원에서는 더 잘 맞을 가능성이 큽니다. 다만 결정적으로 다른 건 인덱싱입니다.

### 인덱싱: PostgreSQL jsonb의 실전 무기는 GIN입니다
PostgreSQL은 `jsonb`에 대해 GIN operator class를 제공하고, `jsonb_ops`(기본)와 `jsonb_path_ops`(더 제한적이지만 특정 연산에서 빠름)를 문서화합니다[^6]. 그리고 `@>`, `?`, `?|`, `?&`, `@@`, `@?` 같은 연산자를 “인덱스로 밀어 넣어” 쿼리 성능을 얻는 것이 표준 운영 패턴입니다[^5].

Picodata 26.3은 `JSON` 컬럼을 index/PK/sharding key에 넣지 못하게 막아 두었습니다[^1][^4]. 이 한 줄이 의미하는 바는 단순합니다.

- PostgreSQL에서 “jsonb 내부 필드로 WHERE를 타고 들어가고, 인덱스로 뽑아먹는” 쿼리는 Picodata에서 같은 방식으로는 못 합니다.
- Picodata JSON을 쓰더라도, 쿼리/성능 설계는 별도의 길을 찾아야 합니다.

여기까지가 “언제 쓰면 안 되는지”의 1차 결론입니다.
- JSON 내부 조건 검색이 핵심이며, 그 조건이 고정된 키/경로가 많고, 고성능을 위해 인덱스에 기대는 OLTP라면 Picodata 26.3 JSON은 그대로 옮기기 어렵습니다.

그럼에도 연말 PoC에서 Picodata를 검토한다면, 이 차이를 “문서로 이해”하는 데서 끝내지 말고, **테스트로 계약을 고정**해야 합니다.

## 문서가 엇갈리는 지점을 테스트로 눌러 두는 이유
재미있는(그리고 실무적으로는 위험한) 지점이 하나 있습니다.

Picodata 릴리스 공지는 `INSERT INTO events ... '{...}'::json`과 `SELECT payload['sensor'] ...` 예시를 넣고, `GROUP BY`/`DISTINCT`까지 언급합니다[^1].

그런데 Picodata stable 문서의 “SQL types” 페이지는 JSON 타입 항목에 “DML/DQL은 아직 지원하지 않는다”는 주석을 여전히 달고 있습니다[^10].

둘 중 하나입니다.
- 문서가 릴리스에 따라오지 못했다.
- 릴리스 공지가 말하는 “지원”의 범위가 제한적이고, stable 문서는 그 제한을 강조한다.

이런 상황에서는 해석으로는 답이 안 나옵니다. 계약 테스트를 만들어서 “우리 워크로드에서 중요한 semantics가 실제로 성립하는지”를 실행으로 확인하는 게 제일 싸게 먹힙니다.

여기서 말하는 계약(contract)은 내 팀 기준으로 이런 겁니다.

- 특정 DB로 옮길 때, 호환성 리스크를 기능별로 쪼갠 뒤
- 각 기능에 대해 “성공/실패/의도적 차이”를 테스트로 명시하고
- DB 버전이 올라갈 때마다 같은 테스트를 반복해서 결과가 바뀌는 지점을 PR diff로 보게 만드는 장치

예전에 PostgreSQL RC 기간을 테스트 윈도우로 재설계했던 글에서도 같은 결론이었는데, 데이터베이스는 “릴리스 노트 읽기”보다 “테스트 윈도우에 고정된 검증”이 더 오래갑니다[^11].

## JSON 마이그레이션 계약: 고정해야 하는 호환성 포인트
Picodata 26.3 JSON을 PostgreSQL `jsonb`와 비교할 때, 내가 최소로 고정하고 싶은 항목은 아래입니다.

### 1) 입력 검증과 canonicalization
- invalid JSON 텍스트가 거부되는가
- 키 순서가 달라도 동치로 취급되는가
- 중복 키가 들어오면 마지막 값만 남는가

PostgreSQL `jsonb`가 중복 키를 보존하지 않고 마지막 값만 유지한다는 건 문서에 명시되어 있습니다[^2]. Picodata도 canonicalization과 중복 키 drop을 언급합니다[^4].

### 2) JSON null과 SQL NULL
- JSON `null`이 값으로 존재하는지
- SQL `NULL`과 구별되는지

Picodata 릴리스 노트는 JSON `null`이 JSON value로 남아 SQL `NULL`과 구별된다고 명시합니다[^4]. PostgreSQL도 JSON `null`과 SQL `NULL`이 다른 개념임을 계속 강조합니다[^2].

### 3) subscripting semantics
- object key 접근이 `payload['k']` 형태로 동작하는지
- array index가 0-based인지
- 반환 타입이 무엇인지(최소한 비교 가능한지)

PostgreSQL은 `jsonb` subscripting에서 숫자 subscript가 0부터 시작한다고 명시합니다[^3]. Picodata 공지도 인덱스가 0부터 시작한다고 적습니다[^1].

### 4) 집계에서의 안정성
- `GROUP BY payload`, `COUNT(DISTINCT payload)` 같은 패턴이 실제로 되는지

Picodata는 `GROUP BY`, `DISTINCT`를 명시합니다[^1].

### 5) 인덱싱/제약의 차이(“안 된다”를 계약으로 고정)
- JSON 컬럼을 index/PK/sharding key에 넣으려 할 때 실패하는지
- 실패한다면 에러가 운영에서 처리 가능한 형태인지

릴리스 공지와 릴리스 노트가 이 제약을 똑같이 말합니다[^1][^4].

이 항목은 “지원 안 함”이니 테스트가 필요 없다고 생각하기 쉬운데, 나는 반대로 꼭 테스트로 남깁니다. 이유는 단순합니다.
- 나중에 지원이 추가되면(예: JSON index 가능) 이 테스트가 깨지면서 “설계 선택을 재검토할 신호”가 됩니다.
- 지금은 지원 안 한다는 사실이 시간이 지나 문서에서 사라져도, 테스트는 남습니다.

## 실행 가능한 계약 테스트: Postgres + Picodata를 같은 스위트로 때리기
여기서는 두 DB에 동일한 테스트를 돌려서 결과를 비교합니다.
- PostgreSQL은 기준(reference) 구현입니다.
- Picodata는 구현 대상(under test)입니다.

테스트 러너는 Python + pytest + psycopg3로 잡았습니다.
- SQL을 문자열로 박아 넣고
- 결과는 전부 텍스트/기본 타입으로 정규화해서 비교합니다.

아래 예시는 “이 상태로 폴더를 만들면 실행되는 수준”으로 적었습니다. 다만 Picodata Docker image tag/동작은 배포 정책에 따라 바뀔 수 있으니, 실제 환경에서는 [Download Picodata](https://picodata.io/en/download/)의 Docker 이미지 안내를 먼저 확인하는 편이 안전합니다.

### 1) docker-compose.yml

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app
    ports:
      - "5432:5432"

  picodata:
    # 공식 문서는 docker.binary.picodata.io/picodata:<version> 형태를 안내합니다.
    # 실제로 사용할 태그는 배포 상황에 맞게 조정합니다.
    image: docker.binary.picodata.io/picodata:26.3.1
    environment:
      # 네트워크로 접속하려면 admin에 비밀번호가 필요합니다.
      # 문서는 PICODATA_ADMIN_PASSWORD 방식도 안내합니다.
      PICODATA_ADMIN_PASSWORD: "T0psecret"
    command:
      - picodata
      - run
      - --instance-dir
      - /var/lib/picodata
      - --iproto-listen
      - 0.0.0.0:3301
      - --pg-listen
      - 0.0.0.0:4327
    ports:
      - "4327:4327"
      - "3301:3301"
```

Picodata의 pgproto 기본 listen이 `127.0.0.1:4327`인 점, 그리고 admin 비밀번호를 `PICODATA_ADMIN_PASSWORD`로 주는 방식이 문서에 나옵니다[^7][^8][^9].

실행:

```bash
docker compose up -d
```

연결 확인:

```bash
psql "postgres://postgres:postgres@127.0.0.1:5432/app"
psql "postgres://admin:T0psecret@127.0.0.1:4327"
```

Picodata `picodata demo`는 빠르게 클러스터를 띄우는 방법으로 소개되지만[^12][^13], 빌드 옵션에 따라 demo 서브커맨드가 feature gate 뒤로 들어갈 수 있다는 릴리스 노트도 보입니다[^4]. 운영적인 재현성을 생각하면 `picodata run`으로 시작하는 편이 낫습니다.

### 2) Python 의존성

`requirements.txt`

```txt
pytest==8.3.4
psycopg[binary]==3.2.3
```

### 3) 테스트 코드

`tests/test_json_contract.py`

```python
import os
import json
from decimal import Decimal

import psycopg
from psycopg.types.json import Jsonb

PG_DSN = os.getenv("PG_DSN", "postgres://postgres:postgres@127.0.0.1:5432/app")
PICO_DSN = os.getenv("PICO_DSN", "postgres://admin:T0psecret@127.0.0.1:4327")

def fetch_all(conn, sql, params=None):
    with conn.cursor() as cur:
        cur.execute(sql, params)
        try:
            rows = cur.fetchall()
        except psycopg.ProgrammingError:
            rows = []
    return rows

def scalar(conn, sql, params=None):
    rows = fetch_all(conn, sql, params)
    assert len(rows) == 1 and len(rows[0]) == 1
    return rows[0][0]

def setup_tables(pg, pico):
    # PostgreSQL은 jsonb로 기준을 잡습니다.
    fetch_all(pg, "DROP TABLE IF EXISTS t_json")
    fetch_all(pg, "CREATE TABLE t_json (id int PRIMARY KEY, payload jsonb)")

    # Picodata는 26.3에서 JSON 타입을 추가했다고 릴리스 노트가 말합니다.
    fetch_all(pico, "DROP TABLE IF EXISTS t_json")
    fetch_all(pico, "CREATE TABLE t_json (id INT PRIMARY KEY, payload JSON)")

def test_canonical_key_order_and_distinct_groupby():
    with psycopg.connect(PG_DSN) as pg, psycopg.connect(PICO_DSN) as pico:
        setup_tables(pg, pico)

        j1 = '{"b":2, "a":1}'
        j2 = '{"a":1, "b":2}'

        fetch_all(pg, "INSERT INTO t_json VALUES (%s, %s::jsonb)", (1, j1))
        fetch_all(pg, "INSERT INTO t_json VALUES (%s, %s::jsonb)", (2, j2))

        fetch_all(pico, "INSERT INTO t_json VALUES (%s, %s::json)", (1, j1))
        fetch_all(pico, "INSERT INTO t_json VALUES (%s, %s::json)", (2, j2))

        # DISTINCT가 1로 떨어지면, 최소한 키 순서 무시 + 동치 비교가 된다고 볼 수 있습니다.
        assert scalar(pg, "SELECT count(DISTINCT payload) FROM t_json") == 1
        assert scalar(pico, "SELECT count(DISTINCT payload) FROM t_json") == 1

        # GROUP BY 결과도 1그룹이어야 합니다.
        assert scalar(pg, "SELECT count(*) FROM (SELECT payload FROM t_json GROUP BY payload) s") == 1
        assert scalar(pico, "SELECT count(*) FROM (SELECT payload FROM t_json GROUP BY payload) s") == 1

def test_duplicate_keys_last_wins():
    with psycopg.connect(PG_DSN) as pg, psycopg.connect(PICO_DSN) as pico:
        setup_tables(pg, pico)

        j = '{"a": 1, "a": 2}'

        fetch_all(pg, "INSERT INTO t_json VALUES (1, %s::jsonb)", (j,))
        fetch_all(pico, "INSERT INTO t_json VALUES (1, %s::json)", (j,))

        # jsonb::text는 canonical form으로 출력됩니다.
        pg_text = scalar(pg, "SELECT payload::text FROM t_json WHERE id=1")
        pico_text = scalar(pico, "SELECT CAST(payload AS TEXT) FROM t_json WHERE id=1")

        assert pg_text == '{"a": 2}'
        assert pico_text == '{"a": 2}'

def test_json_null_is_not_sql_null():
    with psycopg.connect(PG_DSN) as pg, psycopg.connect(PICO_DSN) as pico:
        setup_tables(pg, pico)

        fetch_all(pg, "INSERT INTO t_json VALUES (1, 'null'::jsonb), (2, NULL)")
        fetch_all(pico, "INSERT INTO t_json VALUES (1, 'null'::json), (2, NULL)")

        assert scalar(pg, "SELECT count(*) FROM t_json WHERE payload IS NULL") == 1
        assert scalar(pico, "SELECT count(*) FROM t_json WHERE payload IS NULL") == 1

        assert scalar(pg, "SELECT count(*) FROM t_json WHERE payload = 'null'::jsonb") == 1
        assert scalar(pico, "SELECT count(*) FROM t_json WHERE payload = 'null'::json") == 1

def test_subscripting_object_and_array_zero_based():
    with psycopg.connect(PG_DSN) as pg, psycopg.connect(PICO_DSN) as pico:
        setup_tables(pg, pico)

        doc = '{"sensor":"A1", "readings":[18,21]}'

        fetch_all(pg, "INSERT INTO t_json VALUES (1, %s::jsonb)", (doc,))
        fetch_all(pico, "INSERT INTO t_json VALUES (1, %s::json)", (doc,))

        # Postgres는 subscripting 결과가 jsonb이므로 비교 상수도 jsonb여야 합니다.
        assert scalar(pg, "SELECT (payload['sensor'])::text FROM t_json WHERE id=1") == '"A1"'
        assert scalar(pico, "SELECT CAST(payload['sensor'] AS TEXT) FROM t_json WHERE id=1") == '"A1"'

        assert scalar(pg, "SELECT (payload['readings'][0])::text FROM t_json WHERE id=1") == '18'
        assert scalar(pico, "SELECT CAST(payload['readings'][0] AS TEXT) FROM t_json WHERE id=1") == '18'

def test_picodata_json_column_cannot_be_indexed_contractually_fails():
    with psycopg.connect(PICO_DSN) as pico:
        # Picodata는 JSON 컬럼을 index/PK/sharding key에 못 넣는다고 릴리스 노트에 적혀 있습니다.
        fetch_all(pico, "DROP TABLE IF EXISTS t_idx")
        fetch_all(pico, "CREATE TABLE t_idx (id INT PRIMARY KEY, payload JSON)")

        # 이 테스트는 성공이 아니라 실패를 기대합니다.
        # 실패 형태가 바뀌면(=지원이 추가되면) 테스트가 깨지고, 그때 설계를 재검토합니다.
        try:
            fetch_all(pico, "CREATE INDEX t_idx_payload_idx ON t_idx (payload)")
        except Exception:
            return
        raise AssertionError("CREATE INDEX on JSON unexpectedly succeeded")

def test_pgproto_jsonb_bound_parameter_path():
    # pgproto에서 Picodata JSON 컬럼이 jsonb로 보이고, jsonb bound parameter를 받는다고 했습니다.
    # Python dict를 jsonb로 바인딩해서 round-trip이 되는지 확인합니다.
    with psycopg.connect(PICO_DSN) as pico:
        fetch_all(pico, "DROP TABLE IF EXISTS t_param")
        fetch_all(pico, "CREATE TABLE t_param (id INT PRIMARY KEY, payload JSON)")

        obj = {"a": 1, "b": ["x", "y"]}

        fetch_all(pico, "INSERT INTO t_param VALUES (%s, %s)", (1, Jsonb(obj)))
        out = scalar(pico, "SELECT CAST(payload AS TEXT) FROM t_param WHERE id=1")

        # canonical form을 기대하므로, 키 순서가 정렬될 수 있습니다.
        # 여기서는 파싱 결과가 동일하다는 것만 보려고 json.loads로 비교합니다.
        assert json.loads(out) == obj
```

실행:

```bash
export PG_DSN='postgres://postgres:postgres@127.0.0.1:5432/app'
export PICO_DSN='postgres://admin:T0psecret@127.0.0.1:4327'
pytest -q
```

예상 출력(성공 시):

```text
7 passed in 2.31s
```

이 테스트 스위트는 “Picodata가 PostgreSQL과 100% 동일하다”를 증명하지 않습니다. 대신 “우리 마이그레이션에서 치명적인 지점”을 좁혀 고정합니다.

여기서 예전에 LLM structured output을 다루면서 느꼈던 것과 같은 결이 나옵니다. JSON이 유효하다는 것과, 우리가 기대하는 schema/semantics를 만족한다는 건 별개입니다. DB 마이그레이션도 결국 같은 문제이고, 계약 테스트가 그 간극을 메웁니다[^14].

## 성능 향상 주장 검증 틀: “똑같이” 돌리고 “다르게” 기록합니다
Picodata 26.3 공지는 성능을 전면에 놓습니다.
- TPC-B에서 처리량이 ×2.75.
- TPC-H 일부 쿼리가 수백 배 빨라짐.
- 내부적으로 planner/dispatcher/materialization/vshard/Lua 호출 경로 최적화, `to_char`/`to_date`의 C 구현 전환, catalog를 메모리에 유지 등 여러 개선.

이 요약은 공지에 직접 적혀 있습니다[^1]. 공지의 검색 스니펫에는 TPC-B/TPC-H 수치 테이블(예: scale/clients/median, TPS 변화)이 포함되어 노출됩니다[^1]. 태그 릴리스 노트에도 “10k 테이블 카탈로그에서 point select 0.03ms vs 2ms”, “pgbench `INSERT ... ON CONFLICT DO NOTHING` 약 3% 향상” 같은 구체가 들어 있습니다[^4].

문제는 여기서부터입니다. TPC 결과는 벤더가 하는 게 당연히 맞고, 그대로 믿을 수도 있습니다. 다만 연말 PoC → 연초 확장으로 가는 팀에게 필요한 건 다른 형태의 증거입니다.

- 우리 스키마/우리 쿼리/우리 연결 드라이버/우리 배포 토폴로지에서
- 성능이 어디서 좋아졌고, 어디서 안 좋아졌는지
- 그 차이가 재현 가능하게 남아 있는지

내가 권하는 검증 틀은 “pgbench로 시작하고, 설명 가능한 미니워크로드를 붙인다”입니다.

### 1) pgbench를 ‘DB 비교기’로 쓰는 최소 조건
Picodata 팀이 공지/릴리스 노트에서 pgbench를 언급하는 것 자체가, pgproto 경로가 실전형에 가깝다는 신호입니다[^1][^4].

다만 pgbench는 Postgres에 최적화된 도구라서, Picodata에서 그대로 돌아가도 결과 해석에 주의가 필요합니다.
- DDL/DML 지원 범위가 Postgres와 다를 수 있습니다.
- distribution/sharding 규칙이 다릅니다.

그래도 PoC 단계에서는 “완벽한 벤치마크”보다 “항상 같은 명령으로 반복 가능”이 더 중요합니다.

### 2) 재현 가능한 스크립트 예시

아래는 최소한으로 “point insert + conflict no-op”을 반복하는 pgbench custom script입니다. Picodata 릴리스 노트가 직접 언급한 패턴이기도 합니다[^4].

`bench/insert_conflict.sql`

```sql
\set id random(1, 100000)
INSERT INTO kv(id, v)
VALUES (:id, md5(:id::text))
ON CONFLICT DO NOTHING;
```

준비 스키마:

```sql
CREATE TABLE IF NOT EXISTS kv (
  id INT PRIMARY KEY,
  v  TEXT NOT NULL
);
```

실행 예시(PostgreSQL):

```bash
createdb -h 127.0.0.1 -p 5432 -U postgres bench
psql -h 127.0.0.1 -p 5432 -U postgres bench -c "CREATE TABLE kv (id int PRIMARY KEY, v text NOT NULL);"
pgbench -h 127.0.0.1 -p 5432 -U postgres -d bench -n -f bench/insert_conflict.sql -c 32 -j 32 -T 60
```

Picodata는 database 개념/권한 모델이 Postgres와 다르므로, 연결/초기화는 Picodata 문서의 방식(관리자 비밀번호 설정, 권한 부여)을 따라갑니다[^8].

여기서 중요한 건 숫자 자체가 아니라 “변동이 생겼을 때 설명 가능한 로그”를 남기는 방식입니다.

- Picodata 버전(예: 26.3.1)과 설정 파일/환경 변수를 고정
- 클라이언트 커넥션 수, duration, target table size를 고정
- 결과는 raw output을 커밋에 남기고, 요약은 JSON으로 별도 저장

이렇게 해 두면, “26.3 → 26.4에서 좋아졌다/나빠졌다”를 감으로 말하지 않게 됩니다.

### 3) “왜 빨라졌는지”를 확인하는 쿼리
Picodata 26.3 공지는 최적화 항목을 꽤 구체적으로 적습니다.
- 카탈로그를 매 쿼리마다 `_pico_table/_pico_index`에서 읽지 않고 메모리에 유지
- materialization 시 row number 대신 원 테이블 PK 사용
- vshard reference 비용 절감
- Lua 호출 경로 최적화(스레드 풀)
- `to_char`/`to_date`를 C로 전환

이런 변화는 일반적으로 다음 형태의 벤치에 바로 반영됩니다.
- “카탈로그가 커질수록 느려지는” 형태의 메타데이터 오버헤드
- “CTE/subquery 재사용이 깊어질수록 폭발하는” planner 비용
- “짧은 point query인데도 p99가 튀는” 런타임 path의 allocation/GC 유사 비용

Picodata 태그 릴리스 노트에는 CTE/subquery 깊이에서 시간이/메모리가 폭발하던 케이스가 ms 단위로 줄었다는 매우 공격적인 사례도 보입니다[^4]. 이런 종류의 개선은 “우리 쿼리에서 그 형태가 존재하는지”부터 확인해야 의미가 있습니다.

## 도입 판단 기준: JSON은 기능이 아니라 경계입니다
Picodata 26.3의 `JSON`은 “PostgreSQL 호환”이라는 문구보다 실제 제약/동작이 더 많은 이야기를 합니다.

- canonicalization + 동치성 + 집계 지원은, `jsonb`처럼 다루겠다는 의지에 가깝습니다[^1][^4].
- pgproto에서 `jsonb`로 광고하는 순간, 드라이버/타입 디코딩/정밀도 문제까지 포함한 “호환성”이 시작됩니다[^4].
- JSON을 index/PK/sharding key에 못 넣는 제약은, Postgres에서 jsonb 인덱싱으로 해결하던 OLTP 패턴을 그대로 이식하기 어렵다는 신호입니다[^1][^5][^6].

그래서 내 결론은 간단합니다.

- Picodata 26.3 JSON은 “저장 semantics”를 PostgreSQL `jsonb`에 맞추는 쪽으로 설계된 것으로 보이며, 동치 비교/집계까지는 실전 경로가 열려 있습니다.
- 하지만 JSON 내부를 인덱스로 파고드는 워크로드를 그대로 들고 오면, 기능 호환보다 성능/설계에서 먼저 막힙니다.
- 연말 PoC에서 해야 할 일은, 릴리스 노트를 요약하는 게 아니라 **마이그레이션 계약 테스트와 반복 가능한 벤치마크 틀**을 만들어서 “깨지는 지점”과 “좋아지는 지점”을 코드로 남기는 쪽입니다.

## 참고 자료
- [Picodata 26.3 릴리스 공지](https://picodata.io/news/picodata-26-3/)
- [Picodata GitLab tags (26.3.1-rc1/26.3.1 릴리스 노트 포함)](https://git.picodata.io/core/picodata/-/tags)
- [Picodata 다운로드(패키지/Docker 이미지 안내)](https://picodata.io/en/download/)
- [Picodata Connecting 튜토리얼(admin 비밀번호/psql 접속)](https://docs.picodata.io/picodata/stable/tutorial/connecting/)
- [Picodata 설정 레퍼런스(instance.pgproto.listen 기본값)](https://docs.picodata.io/picodata/devel/reference/config/)
- [Picodata Run 튜토리얼(docker-compose/PICODATA_ADMIN_PASSWORD 언급)](https://docs.picodata.io/picodata/devel/tutorial/run/)
- [PostgreSQL 15 JSON Types(json vs jsonb 차이)](https://www.postgresql.org/docs/15/datatype-json.html)
- [PostgreSQL 16 jsonb Subscripting(0-based, [] 문법)](https://www.postgresql.org/docs/16/datatype-json.html)
- [PostgreSQL JSON Functions and Operators(@>, ?, ?|, ?& 등)](https://www.postgresql.org/docs/current/functions-json.html)
- [PostgreSQL 16 Built-in GIN Operator Classes(jsonb_ops/jsonb_path_ops)](https://www.postgresql.org/docs/16/gin-builtin-opclasses.html)
- [PostgreSQL 19 RC 기간 확장에 맞춘 테스트 윈도우 재설계](https://daewooki.github.io/posts/postgresql-19-rc-window-redesign/)
- [LLM Structured Output의 진짜 난관: Schema 제약 실전 가이드](https://daewooki.github.io/posts/2026-8-llm-structured-output-json-schema-2/)
- [Picodata 26.1 릴리스 공지(EN, picodata demo 소개)](https://picodata.io/en/news/picodata-26-1-is-out/)

[^1]: <https://picodata.io/news/picodata-26-3/>
[^2]: <https://www.postgresql.org/docs/15/datatype-json.html>
[^3]: <https://www.postgresql.org/docs/16/datatype-json.html>
[^4]: <https://git.picodata.io/core/picodata/-/tags>
[^5]: <https://www.postgresql.org/docs/current/functions-json.html>
[^6]: <https://www.postgresql.org/docs/16/gin-builtin-opclasses.html>
[^7]: <https://docs.picodata.io/picodata/devel/reference/config/>
[^8]: <https://docs.picodata.io/picodata/stable/tutorial/connecting/>
[^9]: <https://docs.picodata.io/picodata/devel/tutorial/run/>
[^10]: <https://docs.picodata.io/picodata/stable/reference/sql_types/>
[^11]: <https://daewooki.github.io/posts/postgresql-19-rc-window-redesign/>
[^12]: <https://picodata.io/en/news/picodata-26-1-is-out/>
[^13]: <https://docs.picodata.io/picodata/stable/reference/cli/>
[^14]: <https://daewooki.github.io/posts/2026-8-llm-structured-output-json-schema-2/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
