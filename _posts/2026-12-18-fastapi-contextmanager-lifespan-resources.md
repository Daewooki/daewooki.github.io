---
title: "FastAPI @contextmanager 의존성으로 lifespan 리소스 공유 단순화"
description: "FastAPI 0.168.x에서 @contextmanager/@asynccontextmanager 의존성이 공식 지원되며 리소스 생성-주입-정리 패턴이 정리됐다."
date: 2026-12-18 11:04:03 +0900
categories: ["Backend", "FastAPI"]
tags: ["fastapi", "dependency-injection", "contextmanager", "lifespan", "max-concurrency", "python"]
render_with_liquid: false
---

## 0.168.x에서 바뀐 한 줄이 없애 준 중복

FastAPI 0.168.0(2026-12-11)에 추가된 기능은 문장으로는 짧습니다. `@contextlib.contextmanager` 또는 `@contextlib.asynccontextmanager`로 **이미 데코레이트된** 함수(즉, 표준 Python context manager 팩토리)를 `Depends()`에 그대로 넘길 수 있게 됐습니다.[^1]

이전에도 FastAPI는 `yield` 기반 dependency(일명 yield-dependency)를 지원했고, 내부적으로 context manager로 감싸서 “생성 → yield로 주입 → finally/exit에서 정리”를 보장했습니다.[^2]

그런데 팀 코드베이스가 커질수록 아래 형태의 중복이 늘었습니다.

- FastAPI 안에서 쓰기 위한 yield-dependency (데코레이터 없음)
- FastAPI 밖에서도 쓰기 위한 context manager 버전(데코레이터 있음)
- 혹은 둘을 감싸는 wrapper (FastAPI용 wrapper + 재사용 가능한 원본)

0.168.0 이후에는 “재사용 가능한 context manager 팩토리 1개”를 기준으로, FastAPI도 그대로 `Depends()`로 받아들이고, CLI/테스트/배치도 `with`/`async with`로 그대로 쓸 수 있습니다. 문서에도 “FastAPI만을 위해 쓴다면 데코레이터는 생략 가능하고, `with`/`async with`로도 호출하고 싶다면 데코레이터를 붙이라”는 가이드가 들어갔습니다.[^2]

또한 0.168.3(2026-12-17)에는 `Depends(max_concurrency=...)`가 postponed annotations 환경에서 깨질 수 있는 케이스를 수정한 패치가 들어갔습니다. 의존성 패턴을 손보는 타이밍에 같이 점검해야 하는 이유입니다.[^3]

---

## yield-dependency와 decorated context manager dependency의 차이

겉보기에는 “어차피 `yield`를 쓰는 건 똑같은데 뭐가 다르냐”로 보이기도 합니다. 실제로 `@contextmanager/@asynccontextmanager`는 내부적으로 generator(혹은 async generator)를 context manager 객체로 감싸는 표준 라이브러리 도구일 뿐이라서, 리소스 정리 시맨틱은 같습니다.

차이는 “함수 호출 결과의 타입”에서 시작합니다.

- 데코레이터가 **없는** yield-dependency
  - 함수를 호출하면 generator/async generator가 나옵니다.
  - FastAPI는 이걸 보고 내부에서 `contextlib.contextmanager/asynccontextmanager`로 감싸서 진입/정리를 구성합니다.
- `@contextmanager/@asynccontextmanager`가 **붙은** 함수
  - 함수를 호출하면 generator가 아니라 `AbstractContextManager` 또는 `AbstractAsyncContextManager` 구현 객체가 나옵니다.
  - 이전 FastAPI는 이 객체를 “generator로 풀어야 하는데 generator가 아니네?”로 취급해서 예외가 날 수 있었습니다.
  - 0.168.0은 이 결과가 context manager 인스턴스이면 “이미 wrap된 것으로 보고 그대로 enter/exit 하자”로 분기합니다. PR diff에 해당 분기가 명시돼 있습니다.[^4]

즉, 이제 FastAPI는 dependency 호출 결과가 `AbstractAsyncContextManager/AbstractContextManager`이면 그걸 manager로 사용하고, 아니면 기존처럼 generator callable 여부를 보고 내부 래핑을 합니다.[^4]

이 변화가 팀 개발 흐름에서 의미 있는 지점은 다음입니다.

- 리소스 팩토리를 FastAPI DI에만 종속시키지 않고, 일반 Python 코드로 분리할 수 있습니다.
- FastAPI 밖에서 재사용(배치/스크립트/테스트 픽스처)이 필요할 때 wrapper를 만들지 않아도 됩니다.
- DI 그래프가 복잡해질수록 “어디서 열고 어디서 닫히는가”를 함수 1개로 고정할 수 있어, 운영 장애(세션 누수, client 미종료, tracer flush 누락) 클래스가 줄어듭니다.

내가 예전에 정리했던 “DI + Lifespan 중심으로 아키텍처를 고정”하는 접근은 그대로 유효하지만, 이제 그 내부 구현에서 중복이 크게 줄어듭니다.

- [FastAPI 백엔드 베스트 프랙티스: “DI + Lifespan + Contract-First”로 아키텍처를 고정하라](https://daewooki.github.io/posts/2025-fastapi-di-lifespan-contract-first-2/)

---

## lifespan 리소스 공유를 다시 쪼개는 기준: pool과 session은 같은 문제가 아니다

FastAPI의 `scope="lifespan"`은 “애플리케이션 전체 수명” 단위로 dependency를 실행합니다. 따라서 `yield`(혹은 context manager)로 만든 리소스는 startup에서 한 번 생성되고 shutdown에서 정리됩니다. `Depends()` 문서 레퍼런스에도 “`scope="lifespan"`일 때는 FastAPI가 startup에 한 번 호출하고, `yield`가 있으면 shutdown에 cleanup을 실행한다”가 명시돼 있습니다.[^5]

여기서 실무에서 자주 터지는 혼동은 이것입니다.

- “DB session도 lifespan으로 공유하면 더 빠르지 않나?”

대부분의 경우 정반대입니다.

- DB engine/pool은 lifespan으로 공유하는 게 정상입니다.
- request 단위로 transaction/session을 잡는 레이어는 request(혹은 function) scope가 정상입니다.

즉, ‘공유할 것’과 ‘격리할 것’을 분리해야 합니다.

- 공유: HTTP connection pool, DB engine(pool), tracer/provider, config snapshot
- 격리: DB session/transaction, request-scoped unit-of-work, per-request correlation id

FastAPI 문서의 Lifespan Dependencies는 “route 중 하나라도 lifespan dependency를 쓰면 startup에서 초기화된다”는 점을 명시합니다. included router/메인 앱 관계에서도 startup 타이밍이 언제인지가 달라질 수 있어서, 의존성 그래프를 한 번 설계해두면 예상 가능한 운영을 할 수 있습니다.[^6]

이 글의 관점은 간단합니다.

- resource는 “생성-주입-정리”를 하나의 context manager로 만든다.
- 공유는 lifespan dependency로, 격리는 request/function dependency로 한다.
- FastAPI 밖에서도 써야 하는 resource factory는 `@contextmanager/@asynccontextmanager`로 고정한다.

---

## 실행 가능한 예제: HTTP client + async SQLAlchemy를 context manager dependency로 고정

아래 예제는 “GitHub API를 호출하는 HTTP client(공유)”와 “SQLite(예제로 로컬 실행 가능한 DB)에서 widget row를 쓰는 session(격리)”를 같이 다룹니다.

포인트는 두 가지입니다.

1) `@asynccontextmanager`를 붙인 함수 자체를 `Depends()`에 그대로 넘깁니다(0.168.0 핵심).[^2]
2) session dependency에는 `max_concurrency`를 걸고, 그 동작 방식/함정을 같이 확인합니다(0.168.3 수정과 연결).[^7]

### 환경

FastAPI 0.168.3은 PyPI 기준 2026-12-17 릴리스이고, Python 요구사항은 `>=3.11`입니다.[^8]

예제 의존성(직접 추가):

- `fastapi==0.168.3`
- `fastapi[standard]`를 쓰면 개발 실행이 간단하지만, 여기서는 버전 고정을 위해 명시합니다.
- SQLAlchemy async + aiosqlite
- httpx2(문서 예제에 맞춤)

### 프로젝트 구조

```text
.
├── pyproject.toml
├── app
│   ├── __init__.py
│   ├── main.py
│   └── deps
│       ├── __init__.py
│       ├── http.py
│       └── db.py
└── scripts
    └── seed.py
```

### 설치(uv 기준)

```bash
uv init --python 3.13
uv add "fastapi[standard]==0.168.3" sqlalchemy aiosqlite
# fastapi[standard]에 httpx2가 포함되는 구성이 일반적이지만,
# 환경에 따라 명시하고 싶으면 아래도 추가합니다.
uv add httpx2
```

FastAPI CLI는 PyPI 페이지 예시처럼 `fastapi dev`/`fastapi run`을 제공하므로, 로컬에서는 dev 모드를 씁니다.[^8]

### app/deps/http.py

```python
from __future__ import annotations

from contextlib import asynccontextmanager
from typing import Annotated, AsyncIterator

from fastapi import Depends
from httpx2 import AsyncClient

@asynccontextmanager
async def get_github_client() -> AsyncIterator[AsyncClient]:
    # connection pool을 포함한 client 자체를 lifespan으로 공유하는 게 목적입니다.
    async with AsyncClient(
        base_url="https://api.github.com",
        timeout=5.0,
        headers={"User-Agent": "fastapi-contextmanager-example"},
    ) as client:
        yield client

GitHubClientDep = Annotated[AsyncClient, Depends(get_github_client, scope="lifespan")]
```

여기서 핵심은 `get_github_client()`가 **이미 async context manager**라는 점이고, FastAPI 0.168.0부터는 이 함수를 그대로 `Depends(get_github_client, scope="lifespan")`로 연결할 수 있다는 점입니다. 문서 예제도 같은 방식으로 들어갔습니다.[^4]

### app/deps/db.py

```python
from __future__ import annotations

from contextlib import asynccontextmanager
from typing import Annotated, AsyncIterator

from fastapi import Depends
from sqlalchemy import text
from sqlalchemy.ext.asyncio import (
    AsyncEngine,
    AsyncSession,
    async_sessionmaker,
    create_async_engine,
)

DATABASE_URL = "sqlite+aiosqlite:///./app.db"

@asynccontextmanager
async def get_engine() -> AsyncIterator[AsyncEngine]:
    engine = create_async_engine(
        DATABASE_URL,
        pool_pre_ping=True,
    )
    try:
        # 예제 편의상 schema init을 engine 수명에 묶습니다.
        async with engine.begin() as conn:
            await conn.execute(
                text(
                    """
                    CREATE TABLE IF NOT EXISTS widget (
                        id INTEGER PRIMARY KEY AUTOINCREMENT,
                        name TEXT NOT NULL
                    )
                    """
                )
            )
        yield engine
    finally:
        await engine.dispose()

EngineDep = Annotated[AsyncEngine, Depends(get_engine, scope="lifespan")]

@asynccontextmanager
async def get_sessionmaker(engine: EngineDep) -> AsyncIterator[async_sessionmaker[AsyncSession]]:
    maker = async_sessionmaker(engine, expire_on_commit=False)
    yield maker

SessionMakerDep = Annotated[
    async_sessionmaker[AsyncSession],
    Depends(get_sessionmaker, scope="lifespan"),
]

@asynccontextmanager
async def get_session(maker: SessionMakerDep) -> AsyncIterator[AsyncSession]:
    async with maker() as session:
        # 여기서 session.begin()을 같이 잡을지 여부는 팀 스타일 문제입니다.
        # 예제는 "세션 제공"에만 집중합니다.
        yield session

# max_concurrency는 Depends에 걸어야 해서 Annotated alias를 만듭니다.
# 이 alias를 재사용하는 한 "같은 제한"을 공유합니다.
SessionDep = Annotated[
    AsyncSession,
    Depends(get_session, max_concurrency=10),
]
```

여기서도 `@asynccontextmanager`가 붙은 함수들(`get_engine/get_sessionmaker/get_session`)을 FastAPI dependency로 그대로 씁니다.

- `engine`과 `sessionmaker`는 lifespan 공유(애플리케이션 수명)
- `session`은 요청마다 새로 열고 닫힘

`max_concurrency`를 `get_session`에 건 이유는 “세션 발급 자체”가 제한 대상이기 때문입니다. FastAPI 문서도 `max_concurrency`는 `Depends()` 파라미터이고, yield dependency라면 cleanup까지 slot을 유지한다는 점, `scope`에 따라 cleanup 타이밍이 달라진다는 점을 명시합니다.[^5]

### app/main.py

```python
from __future__ import annotations

from fastapi import FastAPI
from sqlalchemy import text

from app.deps.db import SessionDep
from app.deps.http import GitHubClientDep

app = FastAPI()

@app.get("/github/latest-release")
async def github_latest_release(client: GitHubClientDep) -> dict:
    # 문서 예제의 "릴리스 태그" 요청을 그대로 사용합니다.
    # 실제 운영에서는 ETag 캐시나 rate limit 대응이 필요합니다.
    resp = await client.get("/repos/fastapi/fastapi/releases/latest")
    resp.raise_for_status()
    data = resp.json()
    return {"tag_name": data.get("tag_name"), "name": data.get("name")}

@app.post("/widgets")
async def create_widget(name: str, session: SessionDep) -> dict:
    await session.execute(text("INSERT INTO widget(name) VALUES (:name)"), {"name": name})
    await session.commit()
    return {"ok": True, "name": name}

@app.get("/widgets")
async def list_widgets(session: SessionDep) -> dict:
    rows = (await session.execute(text("SELECT id, name FROM widget ORDER BY id DESC LIMIT 20"))).all()
    return {"items": [{"id": r[0], "name": r[1]} for r in rows]}
```

### 실행

```bash
uv run fastapi dev app/main.py
```

PyPI 예시처럼 dev 모드가 뜨면서 `/docs`가 열립니다.[^8]

다른 터미널에서:

```bash
curl -s http://127.0.0.1:8000/github/latest-release | jq
curl -s -X POST 'http://127.0.0.1:8000/widgets?name=alpha' | jq
curl -s http://127.0.0.1:8000/widgets | jq
```

예상 출력(일부는 환경마다 달라질 수 있음):

- `/github/latest-release`는 FastAPI repo의 최신 릴리스 tag/name 일부
- `/widgets`는 방금 insert한 name 포함

이 예제에서 중요한 건 결과 JSON이 아니라, 다음 사실입니다.

- `get_github_client()`는 startup 때 한 번 열리고 shutdown 때 닫힙니다(HTTP connection pool 재사용).[^2]
- `get_session()`은 요청마다 열리고 요청 완료 시점에 정리됩니다(기본 `scope`는 request).[^5]

---

## FastAPI 밖에서 같은 리소스 팩토리를 그대로 재사용하기

위 예제에서 `get_engine()`과 `get_session()`은 FastAPI dependency이면서 동시에 “일반 async context manager”입니다.

0.168.0 이전에는 “데코레이터를 붙인 버전”을 FastAPI가 그대로 받지 못하는 경우가 있었기 때문에, 보통 다음 중 하나로 갈라졌습니다.

- FastAPI용 yield-dependency를 따로 두고, 외부용 context manager를 또 둠
- 외부용 context manager를 만들고, FastAPI용 wrapper를 따로 둠

이제는 `scripts/seed.py` 같은 코드에서 **같은 함수**를 바로 쓸 수 있습니다.

### scripts/seed.py

```python
from __future__ import annotations

import asyncio

from sqlalchemy import text

from app.deps.db import get_engine, get_sessionmaker, get_session

async def main() -> None:
    async with get_engine() as engine:
        async with get_sessionmaker(engine) as maker:
            async with get_session(maker) as session:
                await session.execute(text("INSERT INTO widget(name) VALUES ('seed-from-cli')"))
                await session.commit()

if __name__ == "__main__":
    asyncio.run(main())
```

실행:

```bash
uv run python scripts/seed.py
curl -s http://127.0.0.1:8000/widgets | jq
```

여기서 내가 중요하게 보는 운영상의 이점은 이것입니다.

- “DB 연결/세션을 여는 방식”과 “정리 방식”이 프레임워크 경계를 넘어 단일화됩니다.
- 장애 분석 시에도 “정리가 누락되는 경로”가 줄어듭니다.
  - FastAPI 안에서는 DI가 정리하고
  - 밖에서는 `async with`가 정리합니다.
- 테스트 픽스처도 `pytest`의 async fixture로 같은 팩토리를 재사용할 수 있습니다.

이게 단순히 코드 라인 수가 줄어드는 문제가 아니라, 리소스 라이프사이클의 단일 소유권을 만들 수 있는 방향이라서 가치가 큽니다.

---

## max_concurrency를 붙일 때 자주 생기는 착시와 실제 동작

`Depends(max_concurrency=...)`는 0.168에 새로 생긴 기능이 아니라, 이미 문서에 “dependency concurrency limit”로 존재합니다. `Depends()` 레퍼런스에도 파라미터로 명시돼 있고, Advanced Dependencies에는 더 긴 설명이 있습니다.[^5]

핵심 규칙만 추리면 아래입니다.

1) `max_concurrency`는 “그 dependency 호출이 동시에 몇 개까지 실행될 수 있는지”를 제한합니다.[^5]
2) dependency가 `yield`(또는 context manager)라면, slot은 **cleanup이 끝날 때까지** 유지됩니다. cleanup 타이밍은 `scope`가 결정합니다.[^5]
3) 제한을 “여러 route가 공유”하려면, 같은 `Depends()` 객체를 재사용해야 합니다. `Annotated` alias로 빼두는 게 가장 안전합니다.[^7]
4) worker process마다(그리고 event loop마다) 제한은 분리됩니다. 즉, gunicorn/uvicorn worker를 늘리면 총 동시성 상한도 늘어납니다.[^5]

### 함정 1: 같은 함수에 max_concurrency를 걸었는데도 제한이 안 걸린다

원인은 보통 이것입니다.

- route마다 `Depends(get_session, max_concurrency=10)`를 “새로 생성”해서 쓰고 있음

문서에 적혀 있듯이, `Depends()`는 객체고, 새 객체는 새 제한을 만듭니다.[^7]

따라서 제한 공유가 목표라면 아래처럼 alias로 고정하는 편이 안전합니다.

```python
SessionDep = Annotated[AsyncSession, Depends(get_session, max_concurrency=10)]

@app.get("/a")
async def a(session: SessionDep):
    ...

@app.get("/b")
async def b(session: SessionDep):
    ...
```

### 함정 2: max_concurrency=1인데도 같은 요청에서 교착이 난다

Advanced Dependencies에는 “한 요청이 같은 제한을 가진 dependency를 두 번 요구할 때” 교착이 날 수 있는 시나리오를 설명합니다. 예시로 `Depends(get_session, max_concurrency=1, use_cache=False)`를 같은 요청에서 두 번 호출하면, 첫 번째 세션이 요청이 끝나야 닫히는데(기본 request scope), 두 번째 호출이 그 닫힘을 기다리게 되어 요청 자체가 멈출 수 있습니다.[^7]

이건 `@asynccontextmanager`를 썼느냐 `yield`를 썼느냐와 무관합니다. cleanup 타이밍과 “리소스 획득 순서”가 문제입니다.

내 기준으로는 해결책이 두 갈래입니다.

- 한 요청에서 동일 리소스를 중복 획득하지 않도록 의존성 그래프를 정리한다.
  - session은 최상위에서 한 번만 만들고 하위 dependency는 그 session을 재사용하게 만든다.
- 중복 획득이 설계상 불가피하면, `scope="function"`으로 정리 타이밍을 앞당길지 검토한다.
  - 다만 response 생성 이후에 session이 필요해지는 케이스(streaming, background, lazy load)와 충돌할 수 있습니다.

`Depends()` 문서에서 `scope`는 `"function" | "request" | "lifespan"`이며, `"function"`은 path operation 함수 종료 직후(응답 전)에 exit code를 실행한다고 설명합니다.[^5]

### 함정 3: lifespan 리소스에 max_concurrency를 걸어두고 “DB 동시성”을 막았다고 생각한다

`scope="lifespan"` dependency는 startup에 한 번만 실행됩니다. 따라서 여기에 concurrency limit을 거는 건 의미가 거의 없습니다.

동시성 문제는 보통 “요청마다 열리는” 리소스에서 발생합니다.

- engine/pool은 공유
- session/transaction 발급은 제한

Advanced Dependencies 문서도 “pool을 lifespan으로 공유하고 session 동시성을 제한하고 싶다면, `scope="lifespan"` dependency가 아니라 요청마다 session을 주는 dependency에 `max_concurrency`를 걸라”는 취지로 설명합니다.[^7]

---

## postponed annotations + max_concurrency: 0.168.3 패치가 의미하는 것

0.168.3 릴리스 노트의 핵심 수정은 “postponed annotations 환경에서 `Depends(max_concurrency=...)`가 깨지는 문제”입니다. GitHub 릴리스에도 그대로 올라가 있고 PR #16974로 연결됩니다.[^3]

이게 왜 이 글의 주제(리소스 수명주기 패턴 정리)와 같이 묶여야 하냐면, 실무에서 `@asynccontextmanager` 기반으로 dependency를 정리하는 순간 아래를 동시에 하는 경우가 많기 때문입니다.

- dependency를 `Annotated[...]`로 정리(타입/계약을 고정)
- alias 재사용으로 limit 공유
- `from __future__ import annotations`를 프로젝트 전역에 적용(혹은 Python 3.14+의 stringified annotation 흐름)

PR diff에 따르면, `from __future__ import annotations` 하에서 같은 파라미터 annotation을 여러 번 inspect하면 “inline `Depends()` 객체가 두 개 만들어져 concurrency limit이 분리될 수 있다”는 코멘트가 들어가 있습니다.[^9]

의미를 운영 관점으로 번역하면 이렇습니다.

- 우리는 `max_concurrency=10`으로 막았다고 생각했는데
- 실제로는 같은 논리적 dependency가 두 개의 limiter로 쪼개져서
- 제한이 기대보다 느슨해질 수 있습니다(동시성 제한 상한이 무너짐).

0.168.3은 이를 막기 위해 “parameter 단위로 limit을 캐시해서 재사용”하는 형태의 보정 로직이 들어간 것으로 보입니다. diff에는 `_parameter_limits`라는 `WeakValueDictionary` 캐시와 “owner/annotation/name/max_concurrency로 key를 구성”하는 흐름이 보입니다.[^9]

또한 테스트 파일이 추가되어, `from __future__ import annotations` 환경에서 “반복 inspection은 같은 inline limit을 공유해야 한다” 같은 성질을 검증합니다.[^9]

이 패치를 굳이 깊게 보는 이유는 하나입니다.

- `max_concurrency`는 “코드 상에서 선언해두면 끝”이 아니라, 내부적으로는 “Depends 객체 정체성(identity)을 바탕으로 semaphore/limit을 공유”합니다.
- 즉, 팀이 의존성 패턴을 `Annotated` 기반으로 정리할수록 “동일한 Depends를 재사용한다”는 규칙을 더 엄격하게 지켜야 하고, postponed annotations 같은 언어 기능이 그 규칙을 깨뜨릴 수 있습니다.

0.168.3은 그 틈을 막아주는 방향의 패치로 이해하는 게 안전합니다.[^3]

---

## 내가 정리한 권장 패턴: 리소스는 3층으로 나눠 고정한다

이번 기능을 반영해서, 나는 FastAPI에서 리소스를 아래 3층으로 나눠 고정하는 쪽을 선호합니다.

1) **Factory (context manager)**
   - `@contextmanager/@asynccontextmanager`로 “생성-정리”를 함수 하나에 묶는다.
   - FastAPI 밖에서도 그대로 호출 가능해야 한다.

2) **DI alias (Annotated + Depends)**
   - “어떤 scope로 공유할 것인지”와 “동시성을 제한할 것인지(max_concurrency)”를 alias에 고정한다.
   - route 함수는 alias 타입만 보게 만든다.

3) **Usage (endpoint/service layer)**
   - session을 직접 열고 닫는 코드가 나오지 않게 한다.
   - 테스트는 factory를 직접 `async with`로 써서 빠르게 구성하고, 통합 테스트는 DI 경로를 그대로 검증한다.

이렇게 가면 0.168.0의 의미가 최대화됩니다.

- Factory를 FastAPI에 종속시키지 않으면서
- FastAPI DI에서 lifecycle을 잃지 않고
- 팀이 `lifespan` 공유/요청 격리/동시성 제한을 “정책 객체(alias)”로 합의할 수 있습니다.

---

## 도입 판단: 언제 @contextmanager 의존성을 쓰고, 언제 굳이 안 써도 되는가

정리하면 선택 기준은 간단합니다.

- FastAPI에서만 쓸 의존성이고, 외부 재사용 계획이 없다면
  - 굳이 `@asynccontextmanager`를 붙일 필요가 없습니다.
  - 기존 yield-dependency 형태로도 충분하고, 문서도 “FastAPI가 내부적으로 wrap하니 데코레이터는 필수는 아니다”에 가깝습니다.[^2]

- FastAPI 밖에서도 같은 리소스 팩토리를 쓰고 싶다면
  - `@contextmanager/@asynccontextmanager`를 붙여서 표준 인터페이스로 고정하는 편이 낫습니다.
  - 0.168.0부터 FastAPI가 그 함수를 `Depends()`로 그대로 받아들입니다.[^1]

- 동시에 `max_concurrency`까지 사용할 계획이라면
  - alias 재사용 규칙을 먼저 강제하고(인라인 `Depends(...)` 남발 금지)
  - postponed annotations 환경(`from __future__ import annotations`)을 쓰는 팀이라면 0.168.3 이상에서 검증하는 게 맞습니다.[^3]

결론적으로 FastAPI 0.168.x에서 `@contextmanager/@asynccontextmanager` dependency 지원은 단순 편의 기능이 아니라, “리소스 lifecycle을 프레임워크 경계 밖으로 옮기면서도 DI의 정리 보장을 유지”하게 해 주는 변화입니다. 여기에 `max_concurrency`까지 엮이면 정책이 `Depends` 객체 정체성에 기대는 부분이 커지므로, alias 중심으로 규율을 세우는 쪽이 운영 안정성에 유리합니다.

---

## 참고 자료

- [FastAPI 0.168.0 GitHub 릴리스](https://github.com/fastapi/fastapi/releases/tag/0.168.0)
- [FastAPI 0.168.3 GitHub 릴리스](https://github.com/fastapi/fastapi/releases/tag/0.168.3)
- [PR #16904: @contextmanager/@asynccontextmanager dependencies 지원](https://github.com/fastapi/fastapi/pull/16904)
- [PR #16974: postponed annotations에서 Depends(max_concurrency=...) 수정](https://github.com/fastapi/fastapi/pull/16974)
- [FastAPI 문서: Dependencies with yield](https://fastapi.tiangolo.com/tutorial/dependencies/dependencies-with-yield/)
- [FastAPI 문서: Depends() 레퍼런스](https://fastapi.tiangolo.com/reference/dependencies/)
- [FastAPI 문서: Advanced Dependencies - Limit dependency concurrency](https://fastapi.tiangolo.com/advanced/advanced-dependencies/)
- [FastAPI 문서: Lifespan Dependencies](https://fastapi.tiangolo.com/advanced/lifespan/)
- [PyPI: fastapi 0.168.3](https://pypi.org/project/fastapi/0.168.3/)

[^1]: <https://github.com/fastapi/fastapi/releases/tag/0.168.0>
[^2]: <https://fastapi.tiangolo.com//tutorial/dependencies/dependencies-with-yield/>
[^3]: <https://github.com/fastapi/fastapi/releases/tag/0.168.3>
[^4]: <https://github.com/fastapi/fastapi/pull/16904/files>
[^5]: <https://fastapi.tiangolo.com/reference/dependencies/>
[^6]: <https://fastapi.tiangolo.com//advanced/lifespan/>
[^7]: <https://fastapi.tiangolo.com/advanced/advanced-dependencies/>
[^8]: <https://pypi.org/project/fastapi/0.168.3/>
[^9]: <https://github.com/fastapi/fastapi/pull/16974/files>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
