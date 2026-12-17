---
title: "SQLite 3.55.0: SQLITE_LIMIT_CTES와 CLI safe mode 하드닝"
description: "SQLite 3.55.0의 SQLITE_LIMIT_CTES와 .safe를 이용해 호스트ile SQL 입력에 대한 방어선을 현실적으로 세웁니다."
date: 2026-12-17 09:17:54 +0900
categories: ["Database", "SQLite"]
tags: ["sqlite", "hardening", "dos-mitigation", "sqlite-cli", "embedded-database"]
render_with_liquid: false
---

## SQLite를 신뢰할 수 없는 입력을 처리하는 컴포넌트로 볼 때

SQLite를 임베디드/로컬 DB로 쓰다 보면, 어느 순간부터 SQLite는 단순한 라이브러리가 아니라 **신뢰할 수 없는 입력을 처리하는 컴포넌트**가 됩니다. 입력의 형태는 꼭 HTTP로 들어오는 SQL 문자열일 필요가 없습니다.

- 사용자가 앱 UI에서 “고급 필터”를 설정하고, 그 설정이 SQL로 컴파일되는 경우
- 플러그인/스크립트/템플릿 기능이 있고, 그 안에서 SQL을 실행하는 경우
- 로컬에 떨어진 *.db 파일을 열어 보고(또는 마이그레이션) 내부 데이터를 뽑아야 하는 경우
- 운영/복구 자동화에서 sqlite3 CLI를 파이프라인에 걸고, 외부에서 유입된 SQL 스크립트나 덤프를 태우는 경우
- AI IDE/CLI 에이전트가 터미널에서 sqlite3를 호출해 스크립트를 실행하는 흐름(자동화가 잘 될수록 입력의 출처가 넓어집니다)

내 경우도 “로컬 DB니까 안전하다”는 전제가 깨지는 시점이 있었습니다. 로컬은 네트워크가 아니라 파일과 스크립트가 공격면이 됩니다. 특히 sqlite3 CLI의 dot-command는 SQL이 아니라 “호스트에 손을 대는 기능”이 섞여 있고, 운영/복구 시나리오에서 자주 쓰입니다.

SQLite 3.55.0(릴리스: 2026-12-07)은 이 관점에서 반가운 변화가 들어왔습니다. 릴리스 노트에 하드닝 성격의 변경이 명시됐습니다.

- `SQLITE_LIMIT_CTES` 런타임 한도 추가: “호스트ile SQL inputs”에서의 DoS 하드닝 목적
- CLI에 `.safe` dot-command 추가: safe mode를 세션 내에서 전제할 수 있는 형태로 끌어올림
- CLI 스크립팅 지원 강화: `.if/.elseif/.else/.endif` 및 `capable(X)`

이 항목들은 3.55.0 릴리스 로그에 그대로 적혀 있습니다.[^1]

또한 SQLite 뉴스(2026-12-07)는 최근 두 달간 AI 생성 버그 리포트 폭증으로 코드 변경이 많았고, 그중 일부는 “unvetted SQL text and/or database files”를 받는 앱에서 업그레이드를 권할 만하다고 언급합니다. 결국 이 릴리스는 기능 추가보다도 방어/테스트/트리아지 쪽으로 무게가 실렸습니다.[^2]

운영에서 SQLite를 “DB 파일 + SQL 문자열”로만 취급하면, 방어선을 어디에 쳐야 하는지가 계속 흐려집니다. 3.55.0의 변화는 방어선을 코드 레벨(`sqlite3_limit`)과 운영 레벨(CLI safe mode)로 나눠서 분리해 놓았다는 점에서 의미가 큽니다.

## WITH/CTE가 공격 벡터가 되는 지점과 SQLITE_LIMIT_CTES

CTE(Common Table Expression)는 `WITH ... AS (...)`로 시작하는 이름 붙은 서브쿼리 묶음입니다. 앱 개발자 입장에서는 가독성과 재사용성 때문에 좋아하고, 쿼리 빌더나 리포팅 쿼리에서 자연스럽게 늘어납니다.

문제는 CTE가 “복잡도 증폭 장치”로도 기능한다는 점입니다. SQLite 문서(런타임 limit 카테고리)에는 `SQLITE_LIMIT_CTES`를 다음처럼 정의합니다.

- 단일 SQL statement에서 허용되는 CTE의 최대 개수
- nested joins of CTEs에서 “required cursors”가 지수적으로(exponential) 늘어날 가능성을 제한하기 위한 목적
- 한도는 절대 상한이며, 단순히 한도에 근접하는 수준에서도 컴파일을 거부할 수 있음
- 0으로 설정하면 제한을 끔

이 설명이 중요한 이유는 “CTE 개수 제한”이 단순한 파서 보호가 아니라, 내부 리소스(커서/VM 리소스) 폭발을 실용적으로 막기 위한 장치라는 점을 직접 언급하기 때문입니다.[^3]

여기서 말하는 DoS는 보통 다음 같은 형태로 나타납니다.

1) **컴파일 시간/메모리 폭증**

SQLite는 prepare 단계(`sqlite3_prepare_v2`)에서 SQL을 파싱하고, 계획을 세우고, VM(VDBE) 프로그램을 만듭니다. 공격자가 의도적으로 CTE를 대량으로 만들거나, CTE 간의 결합 구조를 복잡하게 만들면 “실행” 전에 이미 비용을 치를 수 있습니다.

2) 실행 시간 폭증

실행 단계에서 무한 재귀 CTE 같은 고전적 패턴이 아니라, “커서/조인 조합이 비정상적으로 많아지는 형태”도 DoS가 됩니다. `SQLITE_LIMIT_CTES`는 특히 이 커서 폭발 가능성을 직접 겨냥합니다.[^3]

3) 정상 기능과 공격이 형태가 유사함

CTE는 정상 쿼리에서도 늘어나기 쉬워서, 단순 휴리스틱(문자열 길이 제한, WITH 키워드 금지)으로 막기 어렵습니다. 그래서 엔진 레벨의 limit가 필요합니다.

SQLite 3.55.0의 릴리스 노트는 이 한도가 “hostile SQL inputs”에서의 DoS 하드닝이라고 못 박습니다.[^1]

### 기본값이 50,000인 이유와, 그 자체가 방어가 아닌 이유

SQLite 포럼 스레드에서 Richard Hipp는 `SQLITE_LIMIT_CTES`의 기본값이 50,000이며, 0으로 설정하면 무제한이라고 밝힙니다. 또한 실제 쿼리의 cutoff가 17,500 정도였다는 코멘트도 있습니다.[^4]

또 소스 트리의 limit 헤더에는 `SQLITE_MAX_CTES 50000`가 잡혀 있습니다.[^5]

이 기본값을 그대로 두면 어떤 일이 생기냐면, “완전 무제한”보다는 낫지만, 대부분의 제품 코드 관점에서는 방어선이 너무 바깥에 있습니다.

- 정상 쿼리가 CTE 수백~수천을 쓰는 경우는 드뭅니다.
- 공격자는 50,000까지 갈 필요가 없습니다. 비용이 기하급수적으로 커질 수 있는 구조라면 훨씬 적은 수에서도 타격을 줄 수 있습니다.

즉 `SQLITE_LIMIT_CTES`는 (기본값 기준으로는) 방어 기능이라기보다 “엔진이 완전히 망가지는 것”을 피하기 위한 상한선에 가깝습니다. 호스트ile 입력을 처리하는 컴포넌트라면, 앱 정책에 맞춰 더 낮추는 게 보통 합리적입니다.

## sqlite3_limit()로 CTE 한도 적용하기: 임베디드 서비스 예제

`SQLITE_LIMIT_CTES`는 다른 limit들과 동일하게 `sqlite3_limit()`로 설정합니다. SQLite의 런타임 limit 카테고리 리스트에 `SQLITE_LIMIT_CTES`가 포함되어 있고, “run-time using sqlite3_limit()”로 낮출 수 있다고 명시합니다.[^3]

여기서 핵심은 “낮출 수 있다”는 표현입니다. 보안/하드닝 관점에서 limit는 올리는 게 아니라 낮추는 게 기본입니다.

### 시나리오: 사용자 정의 리포트 기능(로컬)에서 SQL 텍스트를 받아 실행

- 앱은 로컬 SQLite DB를 사용합니다.
- 사용자는 리포트를 만들기 위해 제한된 SQL 템플릿을 입력할 수 있습니다.
- 완전한 SQL sandbox를 만들기 어렵고, 결국 엔진에 텍스트를 넘겨야 합니다.

이때 필요한 기본 방어선은 다음처럼 계층화됩니다.

- 입력 검증(가능하면): 허용 구문 제한
- 실행 자원 제한: statement timeout/progress handler(이번 글 주제 밖)
- **컴파일/계획 단계의 복잡도 제한: `SQLITE_LIMIT_CTES`**

아래 코드는 “정상 앱 코드에 들어갈 법한 형태”를 목표로 했습니다.

- DB open
- `SQLITE_LIMIT_CTES`를 정책값으로 낮춤
- statement prepare
- 실패 시 에러 메시지와 함께 빠르게 종료

#### cte_limit_demo.c

```c
// cte_limit_demo.c
// build: cc -O2 -Wall cte_limit_demo.c sqlite3.c -o cte_limit_demo

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "sqlite3.h"

static char *build_many_cte_sql(int n_cte){
  // WITH c1 AS (SELECT 1), c2 AS (SELECT 1), ... SELECT count(*) FROM c1, c2, ...;
  // 의도: "컴파일 단계에서" CTE/커서 조합 비용을 유발할 수 있는 입력을 흉내냄

  if(n_cte < 1) n_cte = 1;

  size_t cap = (size_t)n_cte * 64 + 256;
  char *sql = (char*)malloc(cap);
  if(!sql) return NULL;

  size_t off = 0;
  off += (size_t)snprintf(sql + off, cap - off, "WITH ");

  for(int i = 1; i <= n_cte; i++){
    off += (size_t)snprintf(sql + off, cap - off,
      "c%d AS (SELECT %d)%s", i, i, (i == n_cte) ? " " : ", ");
  }

  off += (size_t)snprintf(sql + off, cap - off, "SELECT count(*) FROM ");
  for(int i = 1; i <= n_cte; i++){
    off += (size_t)snprintf(sql + off, cap - off,
      "c%d%s", i, (i == n_cte) ? ";" : ", ");
  }

  return sql;
}

int main(int argc, char **argv){
  int n_cte = 2000;
  int limit_ctes = 500; // 정책값: 기본 50000이 아니라, 애플리케이션 요구에 맞춰 낮춤

  if(argc >= 2) n_cte = atoi(argv[1]);
  if(argc >= 3) limit_ctes = atoi(argv[2]);

  sqlite3 *db = NULL;
  int rc = sqlite3_open(":memory:", &db);
  if(rc != SQLITE_OK){
    fprintf(stderr, "open failed: %s\n", sqlite3_errmsg(db));
    return 1;
  }

  // SQLITE_LIMIT_CTES: 0이면 unlimited. (하드닝 목적이면 0은 피하는 게 보통 맞음)
  int old = sqlite3_limit(db, SQLITE_LIMIT_CTES, limit_ctes);
  printf("SQLITE_LIMIT_CTES old=%d new=%d\n", old, limit_ctes);

  char *sql = build_many_cte_sql(n_cte);
  if(!sql){
    fprintf(stderr, "OOM building SQL\n");
    sqlite3_close(db);
    return 1;
  }

  sqlite3_stmt *stmt = NULL;
  rc = sqlite3_prepare_v2(db, sql, -1, &stmt, NULL);
  if(rc != SQLITE_OK){
    fprintf(stderr, "prepare failed (n_cte=%d, limit=%d): %s\n",
      n_cte, limit_ctes, sqlite3_errmsg(db));
    free(sql);
    sqlite3_close(db);
    return 2;
  }

  rc = sqlite3_step(stmt);
  if(rc == SQLITE_ROW){
    sqlite3_int64 v = sqlite3_column_int64(stmt, 0);
    printf("result=%lld\n", (long long)v);
  }else{
    fprintf(stderr, "step failed: rc=%d msg=%s\n", rc, sqlite3_errmsg(db));
    sqlite3_finalize(stmt);
    free(sql);
    sqlite3_close(db);
    return 3;
  }

  sqlite3_finalize(stmt);
  free(sql);
  sqlite3_close(db);
  return 0;
}
```

#### 실행 예

```bash
# sqlite3.c/sqlite3.h는 SQLite amalgamation을 같은 디렉터리에 둔다는 가정
cc -O2 -Wall cte_limit_demo.c sqlite3.c -o cte_limit_demo

# (요청 CTE 수=2000, limit=500) -> prepare 단계에서 실패하는 게 기대 결과
./cte_limit_demo 2000 500

# (요청 CTE 수=200, limit=500) -> 성공하는 게 기대 결과
./cte_limit_demo 200 500
```

예상 출력은 시스템/버전에 따라 달라질 수 있지만, 의도는 명확합니다.

- limit를 낮게 잡으면 “호스트ile 입력”이 prepare에서 빠르게 잘립니다.
- 정상 쿼리(CTE 수가 적은)는 그대로 통과합니다.

여기서 중요한 운영 포인트는 두 가지입니다.

1) limit를 “기본값”에 맡기지 않고, 앱의 위협 모델에 맞춘 정책값으로 박아 넣는 것

2) 실패를 에러로만 보지 않고, 방어 성공으로 취급하는 것

SQLite 3.55.0은 이 방어선을 공식 API로 제공합니다. “DoS hardening”이라는 동기를 릴리스 노트에 포함시킨 것도 정책 결정을 돕습니다.[^1]

## CLI safe mode와 .safe: 운영 스크립트를 호스트ile 입력 관점으로 재정의

sqlite3 CLI는 SQL만 실행하는 도구가 아닙니다. dot-command는 파일 I/O, 외부 프로세스 실행, DB 파일 열기/바꾸기 같은 동작을 수행합니다. 그래서 “외부에서 받은 SQL 스크립트”를 sqlite3에 넣는 행위는, SQL을 실행하는 동시에 (의도치 않게) 호스트 작업을 실행할 수도 있는 구조입니다.

SQLite CLI는 이를 위해 `--safe` 옵션을 제공합니다. 문서에서 `--safe`는 다음 목표를 밝힙니다.

- 메인 DB 파일을 제외하고 호스트 컴퓨터에 변화를 줄 수 있는 기능을 비활성화
- 신뢰할 수 없는 대형 SQL 스크립트를 돌려도, exploit 위험을 줄이기 위한 의도

그리고 실제로 `--safe`가 비활성화하는 항목들이 구체적으로 나열돼 있습니다.[^6]

- `.open` 제한(특정 경우 제외)
- `ATTACH` SQL 차단
- `edit()`, `fts3_tokenizer()`, `load_extension()`, `readfile()`, `writefile()` 같은 부작용 가능 함수 차단
- `.import`, `.load`, `.archive`, `.backup/.save`, `.log` 등 비활성화
- `.shell`, `.system` 비활성화
- `.output`, `.once`, `.excel` 같은 출력 리다이렉션 계열 비활성화

요약하면 “메인 DB 파일 외의 디스크 파일을 읽거나 쓰는 기능”이 대부분 막힙니다.[^6]

이 safe mode는 운영 복구 자동화에서 특히 유용합니다. 예를 들어 외부로부터 유입된 SQL 덤프를 검증 목적으로 돌려 본다거나, 고객이 제공한 DB 파일을 열어 `.recover`를 수행해야 하는 경우가 있습니다.

### `.safe` dot-command가 들어온 의미

SQLite 3.55.0 릴리스 노트에는 다음이 들어 있습니다.

- “New `.safe` dot-command puts the CLI into safe mode.”
- “The script generated by `.recover` now begins with `.safe`.”

둘 다 3.55.0의 공식 변경 사항으로 기록돼 있습니다.[^1]

여기서 실무적으로 중요한 건 첫 문장보다 두 번째 문장입니다.

- `.recover`는 손상 DB를 텍스트 스크립트로 재구성하는 기능이고, CLI 문서/별도 문서에서도 대표적인 수동 복구 방법으로 안내합니다.[^7]
- 그런데 이제 `.recover` 결과물의 첫 줄이 `.safe`로 시작합니다. 즉 복구 스크립트는 “safe mode가 기본 전제”가 됩니다.[^1]

이 변화는 운영/복구 스크립트에서 자주 보이는 안티패턴을 정리하게 만듭니다.

- 복구 스크립트가 `.output`으로 파일을 떨구고, `.shell`로 압축을 하고, 다른 파일을 `.read`로 합치는 식의 파이프라인
- 그 파이프라인이 어느 날 외부 입력을 타게 되면서, dot-command가 공격면으로 바뀌는 상황

`.safe`가 들어오면서 “복구 스크립트는 safe mode 기준으로 먼저 통과해야 한다”는 기준을 잡기 쉬워졌습니다. 이건 기능이 아니라 운영 규율입니다.

### safe mode 예외 처리: `.nonce`는 최후의 수단

CLI 문서에는 safe mode를 특정 명령만 예외로 풀어 주는 메커니즘도 설명돼 있습니다.

- `--nonce NONCE` 옵션을 주고
- 스크립트 내에서 `.nonce NONCE`를 넣으면
- 다음 한 번의 SQL/dot-command가 safe 제한을 우회할 수 있음

다만 문서는 이 방식이 위험하며, 실수로 호스트ile 스크립트에 구멍을 내는 결과가 될 수 있으니 신중하게 쓰라고 경고합니다.[^8]

운영 스크립트 하드닝 관점에서는 `.nonce`를 다음처럼 취급하는 게 맞습니다.

- 자동화 기본 경로에는 넣지 않는다.
- 사람이 감사를 끝낸 “정말 필요한 한 줄”에만 붙인다.
- NONCE는 길고 임의성이 큰 값으로 잡고(재사용하지 않고), 외부 입력이 절대 건드릴 수 없는 경로에서만 주입한다.

## `.recover`가 `.safe`로 시작한다는 것의 파급

`.recover` 자체는 손상된 DB에서 데이터를 최대한 건져내기 위한 기능입니다. `.dump`가 “정상 SQL 인터페이스로 읽다가 문제 생기면 중단”이라면, `.recover`는 페이지를 직접 훑어 최대한 재조립합니다. CLI 문서도 이 차이를 명시합니다.[^6]

복구 프로세스는 보통 아래 형태로 굴러갑니다.

1) 손상 DB에서 SQL 스크립트를 생성
2) 새 DB에 그 스크립트를 먹여서 복구 DB를 생성

SQLite 복구 문서도 CLI를 사용한 수동 복구 예로 `sqlite3 recovered.db <data.sql` 형태를 보여 줍니다.[^7]

이 흐름에서 `.safe`가 기본 전제가 되면, 운영자가 얻는 이점이 있습니다.

- 복구 스크립트를 실행하는 행위 자체가 “호스트 변경을 최소화”하는 모드로 수렴
- 복구 스크립트에 포함될 수 있는 dot-command의 영향이 줄어듦
- 복구 스크립트를 다른 자동화 파이프라인에 붙이더라도, 안전 기본값이 더 강해짐

반대로 새로운 함정도 생깁니다.

- 오래된 sqlite3 CLI(3.55.0 이전)에서 `.safe`는 **unknown dot-command**가 될 수 있습니다.
- 따라서 복구 스크립트를 다양한 환경(개발 PC, CI, 서버, 고객 환경)에서 재사용한다면 “버전/기능 차이”가 바로 장애로 연결됩니다.

이 지점에서 3.55.0의 또 다른 변경 사항(조건 분기 dot-command)이 실무 가치를 갖습니다.

## 테스트/CI에서 `.if` / `capable(X)`로 dot-command 분기하기

SQLite 3.55.0은 CLI에 다음을 추가합니다.

- `.if`, `.elseif`, `.else`, `.endif` dot-command
- 스크립트가 컴파일 옵션과 기능을 판별하기 위한 SQL 함수 `capable(X)`

목적은 “pure CLI script로 테스트를 쓰기 쉽게” 만드는 것이라고 릴리스 노트에 적혀 있습니다.[^1]

이 기능이 테스트 프레임워크 관점에서만 의미 있는 게 아닙니다. 운영/복구 자동화에서도 다음 문제가 반복됩니다.

- 배포 환경마다 sqlite3 CLI 빌드 옵션이 다르고
- OS가 다르고
- 안전 모드가 켜져 있는지 여부에 따라 허용되는 dot-command가 갈리고
- 그 차이를 흡수하기 위해 bash/python 같은 바깥 레이어에서 분기 로직이 점점 커짐

CLI 스크립트가 스스로 분기할 수 있으면, “검증된 동일 스크립트를 여러 환경에 배포”하는 모델이 쉬워집니다. 특히 CI에서 sqlite3 버전/옵션 매트릭스를 돌릴 때 유리합니다.

### 현실적인 사용 패턴: 스크립트가 환경 차이를 흡수하고, CI는 실패를 신호로 해석

3.55.0에서 `.check`가 강화되고 `--runtests` 옵션이 추가되는 등, CLI 기반 테스트가 대폭 늘었다는 설명도 릴리스 노트에 포함돼 있습니다.[^9]

실무 CI에서는 다음 구조가 깔끔합니다.

- sqlite3 CLI를 실행할 때는 `--safe`를 기본값으로 준다.
- 스크립트는 safe mode에서 동작해야 한다.
- 특정 환경에서만 필요한 예외(예: 확장 로드)는 `.nonce`로 좁게 열되, CI에서는 그 예외 사용 자체를 테스트로 관리한다.

### `.if`/`capable(X)`를 이용한 분기 스켈레톤

아래는 “운영 스크립트/테스트 스크립트가 어떤 형태로 짜여야 하는가”에 대한 스켈레톤입니다. 3.55.0 릴리스 노트가 의도한 사용 흐름(기능 판별 → `.if`로 분기)을 그대로 반영합니다.[^1]

```sql
-- script.sql (SQLite 3.55.0+ CLI를 전제로 함)

.safe

-- 예시: 환경/컴파일 옵션/기능에 따라 분기해야 하는 블록
.if capable('some_feature')
  -- 해당 기능이 있을 때만 실행할 SQL/검증
.elseif capable('other_feature')
  -- 대체 경로
.else
  -- 어떤 환경에서도 최소로 통과해야 하는 공통 경로
.endif

-- DoS 하드닝이 목적이면, 실행 전에 한도 값을 고정해 두는 것도 패턴이 된다.
-- (CLI에는 .limit dot-command가 존재하며 SQLITE_LIMIT 값을 표시/변경할 수 있다고 문서에 나와 있다.)
-- .limit CTES 500
```

여기서 `.limit`는 CLI의 기존 dot-command로 “특정 SQLITE_LIMIT 값을 표시하거나 변경”하는 용도로 문서 목록에 포함돼 있습니다.[^8]

`capable(X)`의 세부 키워드 셋은 빌드/버전 의존성이 있을 수 있으니(릴리스 노트도 “available features”라고만 표현), 핵심은 “분기 자체를 CLI 스크립트 내부로 끌고 들어올 수 있다”는 점입니다.[^1]

### 에이전트 기반 터미널 자동화와의 접점

터미널 자동화가 늘수록 sqlite3는 더 자주, 더 다양한 입력을 받습니다. 이 흐름은 내 블로그에서 여러 번 다뤘던 “터미널 자동화 워크플로”와 그대로 맞닿습니다.

- [Claude Code × Codex CLI 에이전트, “터미널 자동화 워크플로”로 써먹는 법](https://daewooki.github.io/posts/claude-code-codex-cli-2026-4-2/)
- [터미널에서 “코드 리뷰→수정 PR→릴리즈 노트”까지: Claude Code × Codex CLI 에이전트 자동화 워크플로 심층 가이드](https://daewooki.github.io/posts/pr-2026-6-claude-code-codex-cli-1/)

에이전트가 sqlite3를 호출하는 순간, sqlite3는 사용자가 직접 치는 도구가 아니라 파이프라인의 한 컴포넌트가 됩니다. 컴포넌트는 신뢰 경계가 필요하고, 그 경계를 만드는 방법은 “에이전트 프롬프트”가 아니라 엔진/도구의 강제 장치여야 합니다. 3.55.0에서 추가된 limit와 safe mode는 그 강제 장치에 가깝습니다.

## 도입 기준: 한도 값 산정, 운영 기본값, 회귀 테스트

### `SQLITE_LIMIT_CTES` 정책값은 얼마나 낮춰야 하나

정답은 없고, 위협 모델과 제품 기능이 결정합니다. 다만 방향은 명확합니다.

- 앱이 외부 SQL 텍스트를 직접 받거나(리포트/플러그인/스크립트), SQL 템플릿이 사용자 입력에 의해 크게 확장될 수 있다면: 낮춘다.
- 앱이 내부 고정 쿼리만 쓰고, 쿼리 텍스트가 신뢰 경계 밖에서 들어오지 않는다면: 기본값을 유지해도 실익이 작을 수 있다.

기본값 50,000은 SQLite 개발 측면에서 회귀를 피하는 현실적인 값입니다. 포럼 코멘트에서 cutoff 17,500 같은 이야기가 나오는 것도 “정상 쿼리인데도 CTE가 매우 많은” 케이스가 실제로 존재하기 때문입니다.[^4]

하지만 대부분의 제품에서는 CTE 수십~수백을 넘어가는 쿼리가 드뭅니다. 그래서 내 판단 기준은 이렇습니다.

- “정상 기능에서 필요한 최대 CTE 수”를 측정한다.
- 그 값에 2~5배 정도 버퍼를 둔다.
- limit에 걸리면 에러를 사용자에게 노출하기보다, 기능 제약(예: 리포트 정의가 너무 복잡함)으로 처리한다.

`SQLITE_LIMIT_CTES`는 0으로 설정하면 제한이 꺼집니다. 문서도 그렇게 말합니다.[^3]

호스트ile 입력 방어가 목적이라면 0은 선택지에서 제외하는 게 보통 맞습니다.

### CLI safe mode를 운영 기본값으로 둘 때의 트레이드오프

`--safe`는 강합니다. 그래서 운영에서 자주 쓰던 것들이 막힙니다.

- `.output`/`.once`로 파일로 떨구던 패턴이 막힙니다.[^6]
- `.import`로 외부 CSV를 로드하는 패턴도 막힙니다.[^6]
- `.load`로 extension을 붙이는 패턴도 막힙니다.[^6]

하지만 이 불편함이 바로 “운영 기본값으로 safe mode를 두는 가치”입니다. 운영/복구 스크립트가 파일 시스템과 상호작용하는 경로는, 거의 항상 입력 검증이 허술해지기 때문입니다.

3.55.0에서 `.recover` 결과 스크립트가 `.safe`로 시작하는 것은, SQLite 쪽에서 운영/복구 시나리오조차 “기본은 safe mode”로 재정의했다는 신호로 읽힙니다.[^1]

### 회귀 테스트에서 확인해야 할 것

SQLite 3.55.0 자체가 테스트/트리아지 목적의 변화가 많습니다. 뉴스에서도 최근 변경이 많았다고 설명합니다.[^2]

그래서 하드닝 기능을 켠 뒤에는 다음을 회귀 테스트에 포함시키는 게 안전합니다.

- 앱의 대표 리포트/필터 쿼리가 `SQLITE_LIMIT_CTES` 정책값에서 정상 동작하는지
- 특정 고객/데이터셋에서 생성되는 쿼리가 limit에 걸리는지(걸린다면 기능 제약으로 수용 가능한지)
- sqlite3 CLI를 운영 파이프라인에 쓰는 경우, `--safe` 또는 `.safe` 전제에서 스크립트가 깨지지 않는지
- `.recover` 기반 복구를 자동화한 경우, 생성된 스크립트가 3.55.0 이전 CLI에서도 돌아가야 한다면 별도의 호환성 레이어가 필요한지

`SQLITE_LIMIT_CTES`는 엔진 레벨, `.safe`는 운영 레벨입니다. 둘은 서로 다른 층에서 같은 종류의 문제(호스트ile 입력)를 다루고, 같이 적용할 때 설계가 단순해집니다.

## 참고 자료

- [SQLite 3.55.0 릴리스 로그](https://www.sqlite.org/releaselog/3_55_0.html)
- [SQLite 최신 릴리스 로그(current)](https://www.sqlite.org/releaselog/current.html)
- [SQLite 뉴스: 2026-12-07 Version 3.55.0](https://www.sqlite.org/news.html)
- [Run-Time Limit Categories (SQLITE_LIMIT_CTES 설명 포함)](https://www2.sqlite.org/c3ref/c_limit_attached.html)
- [Command Line Shell: --safe 옵션과 제한 목록](https://www.sqlite.org/cli.html)
- [SQLite 포럼: SQLITE_LIMIT_CTES 기본값 50000 언급](https://sqlite.org/forum/forumpost/7d53404b3ffb38b05eda22d52f962a6c42d5c6b334ab5ff89ba16743563ef4a9)
- [Recovering Data From A Corrupt SQLite Database (.recover 사용 예)](https://www.sqlite.org/recovery.html)
- [SQLite 3.55.0 download 안내](https://www2.sqlite.org/download.html)

[^1]: <https://www.sqlite.org/releaselog/current.html>
[^2]: <https://www.sqlite.org/news.html>
[^3]: <https://www2.sqlite.org/c3ref/c_limit_attached.html>
[^4]: <https://sqlite.org/forum/forumpost/7d53404b3ffb38b05eda22d52f962a6c42d5c6b334ab5ff89ba16743563ef4a9?t=c>
[^5]: <https://chromium.googlesource.com/external/github.com/sqlite/sqlite/%2B/03c38c992ae0f01fd88957a1b55c254bc0d0f9bc/src/sqliteLimit.h>
[^6]: <https://www.sqlite.org/cli.html>
[^7]: <https://www.sqlite.org/recovery.html>
[^8]: <https://sqlite.org/cli.html>
[^9]: <https://www.sqlite.org/releaselog/3_55_0.html>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
