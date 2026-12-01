---
title: "Ref-CAS로 분리한 Git 스토리지: 내 서비스로 번역하기"
description: "GitHub의 Ref-CAS·Blob Storage·virtual replica를 분해해 Ref 일관성, 캐시·컴팩션 분리, 조직 내 artifact/monorepo/agentic CI 패턴으로 재구성합니다."
date: 2026-12-02 00:03:11 +0900
categories: ["Architecture", "Git"]
tags: ["git", "distributed-systems", "object-storage", "ci", "cas"]
render_with_liquid: false
---

## 동시 push가 폭발할 때, Git에서 진짜로 싸우는 지점
Git은 겉보기와 다르게 동시성에 유리한 데이터 모델을 이미 갖고 있습니다. 핵심은 object가 immutable이라는 점입니다. Git object는 내용으로 이름이 정해지는 content-addressed storage(CAS)이고, 동일한 object를 두 명이 동시에 업로드해도 결과는 같아집니다. GitHub도 이 관찰을 새 아키텍처의 출발점으로 잡았습니다. “object는 합의가 필요 없고, 참조만 합의가 필요하다”는 구분입니다.[^1]

문제가 되는 건 ref입니다. ref는 mutable이고, 규모가 커질수록 몇 개 ref에 트래픽이 몰립니다. 특히 trunk-based 개발 + merge queue + 대규모 CI + agent가 붙으면, 특정 ref(예: `refs/heads/main`)가 사실상 단일 병목이 됩니다. GitHub도 이 부분을 정면으로 언급합니다. ref update는 작지만 동시 update 경쟁이 생기고, 그게 push의 순서와 가시성을 결정합니다.[^1]

여기서 중요한 구분이 하나 더 생깁니다.

- object 업로드는 “저장만 되면” 됩니다. 이후 누가 그 object를 참조하느냐가 문제입니다.
- ref update는 “가시성” 문제입니다. 한 번 서버가 update를 받아들였으면, 그 이후 어떤 클라이언트도 더 옛날 값을 보면 안 됩니다.

GitHub가 Ref-CAS로 ref를 분리한 이유는, 결국 이 가시성 문제를 **가장 좁은 경계로 축소**하려는 선택으로 읽힙니다.

출처: [Inside GitHub’s new Git storage architecture](https://github.blog/engineering/architecture-optimization/inside-githubs-new-git-storage-architecture/)[^1]

## Ref 일관성을 CAS 로그로 떼어낸 이유: “조건부 write”의 한계가 빨리 온다
GitHub는 Blob Storage(Azure Blob Storage)를 durable layer로 쓰는 건 직관적이라고 인정합니다. 비용/내구성/복제/스케일이 이미 해결된 레이어이기 때문입니다. 그리고 실제로 새 아키텍처에서 durable한 것 대부분을 Blob Storage에 넣습니다. packs/indexes 뿐 아니라 multi-pack index, reachability bitmap 같은 read accelerator, compaction/GC가 남기는 기록과 lease, 반복되는 fetch의 cached response, ref checkpoint까지 광범위합니다.[^1]

그런데 ref state를 object storage에 그대로 두면 두 가지 프로토타입이 금방 벽에 부딪혔다고 합니다.

1) repository 전체 ref를 하나의 blob에 write-ahead log처럼 두고 conditional write로 CAS를 구현

- 읽기는 싸집니다. “안 바뀌었으면 끝”이 가능해집니다.
- 쓰기는 곧바로 ceiling을 맞습니다. 모든 ref update가 한 키로 몰리기 때문입니다. object storage는 키가 분산될 때 강합니다.

2) ref를 여러 segment blob으로 쪼개서 ref name을 hash로 분산

- 쓰기 ceiling은 올라갑니다.
- 읽기가 비싸집니다. read가 모든 segment를 확인해야 하고, 결국 가장 느린 segment가 tail latency를 결정합니다. read:write 비율이 큰 Git 환경에서 이건 손해가 큽니다.

GitHub는 이 trade-off를 “둘 다 만족 못 해서 다른 걸 만들었다”로 정리합니다. 그리고 만든 것이 Ref-CAS입니다.[^1]

Ref-CAS는 “Reference Compare-and-Swap”이라는 이름 그대로, ref update를 compare-and-swap 트랜잭션으로 처리하는 replicated log service입니다. 중요한 디테일이 몇 가지 있습니다.

- 트랜잭션은 “건드리는 ref만” 잠그고, 기대값이 그대로인지 확인한 뒤 append 됩니다.[^1]
- 각 commit에는 LSN(log sequence number)이 붙고, repository version은 최신 LSN으로 정의됩니다.[^1]
- reader(virtual replica)는 자신이 가진 ref version을 보내고, 최신이면 ref를 다시 받지 않습니다. “한 번의 비교”로 unchanged를 처리합니다.[^1]
- Ref-CAS는 object data를 들고 있지도, validate 하지도 않습니다. pointer만 들고 있습니다. 중요한 불변 조건은 “ref가 가리키는 object는 이미 durable”이어야 한다는 점이고, GitHub는 push path에서 pack을 Blob Storage에 업로드한 뒤 ref 트랜잭션을 commit하게 만듭니다.[^1]

이 구조를 내 서비스로 번역할 때 핵심은, Ref-CAS가 단순히 “metadata store”가 아니라는 점입니다.

- Ref-CAS는 ref에 대한 linearizability를 제공하는 경계입니다.
- 동시에 “read의 빠른 no-op”을 가능하게 하는 버전 시스템(LSN)을 제공합니다.
- 그리고 object storage가 제공하기 어려운 workload(핫 키, 작은 write, 높은 경쟁)를 흡수합니다.

Blob Storage가 제공하는 optimistic concurrency primitive(ETag 기반 If-Match)나 lease는 단일 blob에 대한 원자적 제약을 걸 수 있지만, GitHub가 원하는 것은 “ref 단위의 초고속 경쟁 처리 + 버전 기반 read 최소화”에 가깝습니다. Azure Blob Storage도 ETag/conditional request로 optimistic concurrency를 하거나 lease로 배타적 write를 할 수 있다고 문서화합니다.[^2]

이 지점에서 “그럼 etcd로 ref를 두면 되나?” 같은 생각이 나오는데, GitHub는 ref update에 특화된 로그로 좁힌 겁니다. 범용 KV를 들고 오면 기능은 많아지지만, 결국 성능/운영/일관성 비용이 ref 문제에 비해 과해질 가능성이 큽니다. 내 경험상 조직 내부 플랫폼에서도 이런 문제가 자주 생깁니다. 범용 메타데이터 플랫폼을 만들고 싶은 유혹이 생기는데, 실제 병목은 몇 가지 mutable pointer라서 시스템이 과설계로 굳어버립니다.

## virtual replica: 정합성을 디스크에서 떼어내고 캐시로 바꾸는 순간
GitHub의 virtual replica는 “repo를 담고 있는 서버”가 아니라 “요청을 처리하는 compute”에 가깝습니다. 로컬 디스크는 authoritative가 아니고, 언제든 버려도 되는 cache입니다.[^1]

여기서 설계가 갑자기 단순해집니다.

- compute는 요청량에 맞춰 수평 확장
- durable state는 Blob Storage + Ref-CAS
- 캐시는 correctness의 일부가 아님

이 패턴은 Git이 아니라도 매우 재사용성이 높습니다. 내가 “artifact store + CI”를 설계할 때도 비슷한 분리를 여러 번 했습니다.

- artifact 자체는 immutable로 저장하고(해시 키)
- 최신 artifact를 가리키는 포인터(예: `latest`, `main-success`, `pr-123-last-green`)만 강한 일관성으로 관리
- 워커는 캐시를 갖되, 캐시가 틀려도 시스템이 깨지지 않게 만든다

GitHub는 read path를 이렇게 묘사합니다.

- virtual replica는 Ref-CAS에서 ref version을 확인
- 뒤처져 있으면 필요한 pack을 Blob Storage에서 cache로 당겨옴
- cache에서 응답 제공[^1]

핵심은 “뒤처진 정도를 LSN으로 측정하고, 필요한 것만 당겨온다”는 점입니다. 이게 없으면 분리형 아키텍처는 금방 운영 지옥이 됩니다. 캐시 warm-up, read-after-write, 장애 복구 때 폭발적인 rehydrate가 발생하기 때문입니다.

## 컴팩션/GC를 serving path에서 분리: background 유지보수의 ‘소유권’이 바뀐다
Git storage에서 compaction은 필수입니다. push가 늘수록 pack이 늘고, pack 수가 늘수록 lookup 비용이 커집니다. Git 자체도 pack 수가 많아지면 성능이 떨어지고, 그 문제를 완화하기 위해 multi-pack-index(MIDX) 같은 메커니즘을 제공합니다. MIDX는 여러 pack에 대한 object lookup을 O(log N)으로 만들고, pack이 많아도 lookup을 유지하기 위한 데이터 구조입니다.[^3]

reachability bitmap은 history walk를 줄이기 위한 구조입니다. bitmap-format 문서가 말하듯 bitmaps는 pack 또는 MIDX에 대해 reachability 정보를 담고, fetch나 object 탐색을 빠르게 합니다.[^4]

commit-graph는 merge-base 같은 그래프 연산을 가속합니다. repo가 커질수록 이게 체감 병목이 됩니다.[^5]

GitHub가 흥미로운 건, 이런 “read accelerator”를 Blob Storage에 두고, virtual replica는 필요할 때 가져오게 한다는 점입니다. ref와 무관하게 유지보수로 만들어지는 파생 데이터도 durable layer에 둘 수 있으니, 유지보수와 serving을 강하게 분리할 수 있습니다.[^1]

또 하나 중요한 변화가 있습니다. compaction을 “각 replica에서 수행”하는 방식에서 “별도 compaction node가 Blob Storage에 직접 수행”하는 방식으로 바뀝니다.[^1]

GitHub는 compaction node가 shard에 대해 lease를 잡고 작업을 수행한다고 설명합니다. 그리고 open segment를 모아 pack을 합치고, 새 pack이 input과 동일한 object 집합인지 확인한 뒤 업로드하고 manifest에 추가한 다음, 두 번째 트랜잭션으로 input을 manifest에서 제거합니다.[^1]

여기서 내가 뽑는 패턴은 세 가지입니다.

1) background 유지보수는 “작업자 수평 확장”이 가능해야 합니다.

- compaction은 IO/CPU가 크고, 바쁜 repo에서는 상시로 돌려야 합니다.
- serving과 같은 노드에서 돌리면 tail latency를 망칩니다.

2) 작업 단위에 대한 소유권을 lease로 관리합니다.

- 한 shard를 동시에 두 노드가 compaction하면 비용이 바로 2배로 뛸 수 있습니다.
- object storage는 트랜잭션이 없어서, 작업 소유권을 별도로 정의해야 합니다.

3) publish는 manifest 업데이트로 합니다.

- 새 pack 업로드는 “준비 단계”
- manifest에 들어가는 순간 “가시성 단계”
- 입력 pack 제거는 “정리 단계”

Azure Blob Storage의 lease는 “write/delete에 대한 배타권”을 제공하고, duration을 두거나 무기한으로도 만들 수 있습니다.[^6]

GitHub 내부 구현이 Azure lease를 그대로 쓴 것인지는 글만으로 단정할 수 없지만, lease라는 개념 자체가 “object storage에서 background 작업 소유권을 어떻게 정의하느냐”의 전형적인 해결책입니다.

## 내 서비스로 번역: Ref-CAS·Blob Storage·virtual replica를 일반화한 설계 패턴
GitHub 사례를 그대로 따라 하는 건 대부분의 팀에 과합니다. 다만 구성 요소를 패턴으로 분해하면 재사용할 수 있는 부품이 많습니다.

### 패턴 1: immutable payload는 content-addressed로, mutable pointer는 CAS로
내 조직에서 가장 흔한 형태는 artifact store입니다.

- payload: 빌드 결과물, 테스트 결과 raw log bundle, SBOM, model checkpoint, agent가 만든 patch bundle
- pointer(ref): `main/latest-green`, `release/1.2.3-candidate`, `pr/123/last-evaluated`, `agent/42/checkpoint`

payload는 “이미 있는 걸 또 올려도 괜찮은” 형태로 만드는 게 운영을 단순하게 만듭니다. object storage는 이런 workload에 최적입니다.

반대로 pointer는 작은데 경쟁이 발생합니다. 그래서 여기에만 강한 일관성을 줍니다. GitHub가 ref에만 consensus를 좁힌 것과 같은 이유입니다.[^1]

여기서 포인트는 “CAS는 기능이 아니라 인터페이스”입니다.

- `CAS(key, expected, next) -> ok | conflict`
- conflict는 정상 경로입니다. retry는 시스템 설계의 일부입니다.

이 인터페이스만 유지하면 backing store는 바뀔 수 있습니다.

- etcd 같은 consensus KV
- RDB의 serializable transaction + row lock
- 전용 replicated log

GitHub는 전용 replicated log(Ref-CAS)를 만들었고, commit마다 LSN을 발급해서 version check를 싸게 만듭니다.[^1]

### 패턴 2: 캐시를 correctness에서 제외하면, 장애 모델이 바뀐다
virtual replica처럼 compute를 disposable하게 만들면, 장애 시나리오가 “서버가 죽었다”가 아니라 “캐시가 날아갔다”로 바뀝니다.[^1]

내가 이런 구조를 선호하는 이유는 두 가지입니다.

- 운영 관점에서 MTTR이 내려갑니다. 디스크 복구, 데이터 복구가 아니라 cache refill입니다.
- capacity planning이 쉬워집니다. replica 수 = 비용/내구성이 아니라, replica 수 = QPS/latency가 됩니다.

GitHub도 “compute-worker를 잃는 것은 cache miss에 가깝다”는 방향으로 설계를 설명합니다.[^7]

### 패턴 3: background 유지보수는 별도 워커 + lease + manifest publish
artifact store에서도 compaction/GC에 대응되는 작업이 있습니다.

- dedup index rebuild
- old artifact expire
- warm tier → cold tier migrate
- delta pack 생성(예: patch bundle을 base + delta로 압축)

이걸 serving path에 섞으면 결국 CI tail latency가 무너집니다. GitHub는 compaction과 GC를 virtual replica에서 떼어내고, compaction node가 durable storage를 직접 다루게 했습니다.[^1]

이때 작업 단위를 lease로 잡고(소유권), 결과를 manifest에 publish합니다.[^1]

### 패턴 4: “변경 없음”을 싸게 만드는 버전 체크
대부분 시스템은 read:write가 크고, 변경 없는 read가 압도적입니다. GitHub는 repo version(LSN) 비교로 unchanged를 빠르게 처리합니다.[^1]

내 서비스로 옮기면,

- client/worker가 `known_version`을 보내고
- 최신이면 payload 없이 끝내는 API

이게 캐시 hit율보다 더 중요해질 때가 있습니다. 캐시 hit는 운이 섞이지만, version check는 설계로 보장됩니다.

## monorepo·agentic CI에 적용할 때 달라지는 설계 포인트
agent가 늘어나면 CI 시스템의 상식이 몇 가지 깨집니다.

- 동시 push는 burst가 아니라 sustained가 됩니다. GitHub도 busy repo가 “짧은 burst”에서 “지속적인 rate”로 바뀔 거라고 봤고, 그걸 전제로 2 orders of magnitude를 목표로 잡았습니다.[^1]
- push 한 번이 수천 번의 read로 fan-out 됩니다. GitHub는 “각 push가 수천 reads로 증폭된다”를 아키텍처 요구사항으로 적습니다.[^7]

이 조건에서 monorepo 팀이 겪는 문제는 대략 세 가지로 묶입니다.

1) `main`에 merge되는 순간부터 CI가 read 폭탄을 만든다
2) branch/PR마다 agent가 checkpoint를 만든다
3) artifact가 커지고, 캐시 invalidate가 잦아진다

GitHub의 새 아키텍처는 “read를 compute로 수평 확장하고, durable storage는 공용으로 둔다”로 해법을 가져갑니다.[^7]

내 블로그에서 GitHub Actions를 다룰 때는 주로 파이프라인 재사용/권한/OIDC/캐시 전략을 다뤘습니다. 이 글에서는 그 얘기를 반복하지 않습니다. 다만 agentic CI가 늘면, Actions나 self-hosted runner 설계는 결국 “저장소/아티팩트 read 모델”과 붙어서 다시 재설계가 필요해집니다.

- [GitHub Actions로 “안전하고 빠른” CI/CD 파이프라인 구축하는 법 (캐시 v2·OIDC·권한 최소화까지)](https://daewooki.github.io/posts/2025-github-actions-cicd-v2oidc-2/)

여기서 내가 가져가는 구체적 번역은 다음입니다.

### `main` 하나에 다 걸지 말고, pointer를 분리한다
GitHub가 per-reference ordering으로 병목을 줄인 것처럼, 내부 플랫폼에서도 “모든 상태를 하나의 최신 값”으로 관리하면 경쟁이 폭발합니다.

예를 들어 merge queue가 있는 조직이라면, `main` 하나 말고 최소한 다음을 분리해야 합니다.

- `refs/merge-queue/head` (큐의 현재 head)
- `refs/merge-queue/candidate/<id>` (각 후보)
- `refs/main` (최종)

artifact store에서도 마찬가지입니다.

- `artifact/latest-green` 하나만 두면 모든 job이 거기로 경쟁합니다.
- `artifact/run/<run_id>`처럼 disjoint key로 분산시키면 CAS 충돌이 떨어지고, 최종 publish만 좁은 ref로 모입니다.

### 캐시는 ‘최적화’가 아니라 ‘정상 동작 모델’이 된다
virtual replica가 disposable cache라는 전제에서는, cache miss가 잦아져도 시스템이 버팁니다. 대신 cold start 비용이 SLA에 들어옵니다.

- cache warm-up이 오래 걸리면, burst에 autoscale을 붙여도 효과가 늦습니다.
- 그래서 “부분 fetch”가 중요해집니다.

Git 쪽에서는 partial clone이 이런 방향을 갖고 있습니다. 필요한 object만 받고 나머지는 promisor remote에서 나중에 가져오는 모델입니다.[^8]

GitHub가 “work without a clone”을 fast-follow로 언급한 것도 같은 맥락입니다.[^9]

내부 플랫폼으로 옮기면,

- worker가 전체 artifact를 매번 받는 구조를 버리고
- 필요한 조각만 가져오게 API/manifest를 설계해야 합니다.

### read accelerator는 ‘로컬 파일’이 아니라 ‘재생성 가능한 파생물’로 취급한다
Git은 commit-graph, bitmap, MIDX 같은 파생 데이터를 통해 read를 빠르게 합니다.[^5]

이걸 플랫폼 관점으로 읽으면,

- 파생물은 원본(payload)과 별개 lifecycle을 갖습니다.
- 파생물은 cache와 durable 사이 어딘가에 둡니다.
- 파생물을 잃어도 correctness는 유지되어야 합니다.

GitHub는 read accelerator도 Blob Storage에 둡니다. 즉 “잃어도 되지만, 재생성 비용이 크니 durable에 둔다”에 가깝습니다.[^1]

## 실행 가능한 미니 구현: Postgres Ref-CAS + MinIO Blob + virtual replica 캐시
GitHub의 구현을 복제할 생각은 없습니다. 대신 Ref-CAS/Blob Storage/virtual replica를 내부 서비스에 가져올 때 부딪히는 경계들을, 로컬에서 직접 깨볼 수 있는 형태로 최소 구현합니다.

구성:

- Blob Storage: MinIO(S3 호환)로 immutable pack(여기서는 bundle)을 저장
- Ref-CAS: Postgres로 CAS 트랜잭션 + LSN 발급 + version check API 제공
- virtual replica: 로컬 디스크 캐시를 가진 read worker
- writer: concurrent push 시뮬레이터(동시에 여러 ref update + bundle 업로드)

이 구현은 Git pack format을 직접 다루지 않습니다. 다만 “immutable bundle 업로드 후 CAS로 pointer를 publish한다”는 핵심 경로는 동일하게 유지합니다.

### 1) docker-compose

```yaml
# docker-compose.yml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_USER: postgres
      POSTGRES_DB: refcas
    ports:
      - "5432:5432"

  minio:
    image: minio/minio:RELEASE.2026-10-15T00-00-00Z
    environment:
      MINIO_ROOT_USER: minio
      MINIO_ROOT_PASSWORD: minio12345
    command: server /data --console-address ":9001"
    ports:
      - "9000:9000"
      - "9001:9001"

  create-bucket:
    image: minio/mc:RELEASE.2026-10-15T00-00-00Z
    depends_on:
      - minio
    entrypoint: ["/bin/sh", "-c"]
    command: |
      mc alias set local http://minio:9000 minio minio12345
      mc mb -p local/bundles || true
```

### 2) Python 의존성

```txt
# requirements.txt
fastapi==0.115.6
uvicorn[standard]==0.34.0
psycopg[binary]==3.2.3
boto3==1.35.88
pydantic==2.10.3
```

로컬 실행 환경:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

docker compose up -d
```

### 3) 스키마/초기화

```python
# migrate.py
import psycopg

DDL = """
create table if not exists repo_refs (
  repo text not null,
  ref_name text not null,
  oid text not null,
  lsn bigint not null,
  primary key (repo, ref_name)
);

create table if not exists repo_manifest (
  repo text not null,
  pack_key text not null,
  added_lsn bigint not null,
  removed_lsn bigint,
  primary key (repo, pack_key)
);

create table if not exists refcas_commits (
  repo text not null,
  lsn bigserial primary key,
  ts timestamptz not null default now(),
  refs_json jsonb not null,
  packs_json jsonb not null
);
"""

def main():
  with psycopg.connect("postgresql://postgres:postgres@localhost:5432/refcas") as conn:
    with conn.cursor() as cur:
      cur.execute(DDL)
      conn.commit()

if __name__ == "__main__":
  main()
```

```bash
python migrate.py
```

### 4) Ref-CAS 서비스

```python
# refcas_service.py
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import psycopg
from psycopg.rows import dict_row

app = FastAPI()

def db():
  return psycopg.connect(
    "postgresql://postgres:postgres@localhost:5432/refcas",
    row_factory=dict_row,
  )

class RefUpdate(BaseModel):
  ref_name: str
  expected_oid: str | None
  new_oid: str

class Txn(BaseModel):
  repo: str
  updates: list[RefUpdate]
  add_packs: list[str] = []

class TxnResult(BaseModel):
  lsn: int

@app.post("/v1/txns", response_model=TxnResult)
def commit_txn(txn: Txn):
  # 핵심: ref들만 잠그고 CAS를 수행한 뒤, 새 LSN을 발급한다.
  with db() as conn:
    with conn.cursor() as cur:
      cur.execute("begin")
      # 먼저 대상 ref row를 잠근다(없으면 만들어야 하므로, 안정적으로 처리하기 위해 repo 전체 advisory lock을 간단히 둔다).
      cur.execute("select pg_advisory_xact_lock(hashtext(%s))", (txn.repo,))

      # 현재값 읽기
      current = {}
      cur.execute("select ref_name, oid, lsn from repo_refs where repo=%s", (txn.repo,))
      for r in cur.fetchall():
        current[r["ref_name"]] = (r["oid"], r["lsn"])

      # CAS 검증
      for u in txn.updates:
        if u.ref_name in current:
          cur_oid, _ = current[u.ref_name]
          if u.expected_oid is not None and cur_oid != u.expected_oid:
            cur.execute("rollback")
            raise HTTPException(status_code=409, detail={
              "reason": "ref_conflict",
              "ref": u.ref_name,
              "current_oid": cur_oid,
              "expected_oid": u.expected_oid,
            })
        else:
          # 생성 케이스
          if u.expected_oid is not None:
            cur.execute("rollback")
            raise HTTPException(status_code=409, detail={
              "reason": "ref_missing",
              "ref": u.ref_name,
            })

      # 커밋 레코드 추가(LSN 발급)
      refs_json = [{"ref": u.ref_name, "new": u.new_oid} for u in txn.updates]
      packs_json = [{"pack_key": k} for k in txn.add_packs]

      cur.execute(
        "insert into refcas_commits (repo, refs_json, packs_json) values (%s, %s::jsonb, %s::jsonb) returning lsn",
        (txn.repo, str(refs_json).replace("'", '"'), str(packs_json).replace("'", '"')),
      )
      lsn = cur.fetchone()["lsn"]

      # ref 업데이트
      for u in txn.updates:
        if u.ref_name in current:
          cur.execute(
            "update repo_refs set oid=%s, lsn=%s where repo=%s and ref_name=%s",
            (u.new_oid, lsn, txn.repo, u.ref_name),
          )
        else:
          cur.execute(
            "insert into repo_refs (repo, ref_name, oid, lsn) values (%s, %s, %s, %s)",
            (txn.repo, u.ref_name, u.new_oid, lsn),
          )

      # manifest 업데이트(add-only; compaction/GC는 별도 워커에서 removed_lsn을 채우는 모델)
      for k in txn.add_packs:
        cur.execute(
          "insert into repo_manifest (repo, pack_key, added_lsn) values (%s, %s, %s) on conflict do nothing",
          (txn.repo, k, lsn),
        )

      cur.execute("commit")
      return TxnResult(lsn=lsn)

@app.get("/v1/state")
def get_state(repo: str, after_lsn: int = 0):
  with db() as conn:
    with conn.cursor() as cur:
      cur.execute("select coalesce(max(lsn), 0) as max_lsn from refcas_commits where repo=%s", (repo,))
      max_lsn = cur.fetchone()["max_lsn"]
      if after_lsn >= max_lsn:
        return {"lsn": max_lsn, "changed": False, "refs": [], "packs": []}

      cur.execute("select ref_name, oid, lsn from repo_refs where repo=%s", (repo,))
      refs = cur.fetchall()

      cur.execute(
        "select pack_key, added_lsn from repo_manifest where repo=%s and removed_lsn is null",
        (repo,),
      )
      packs = cur.fetchall()
      return {"lsn": max_lsn, "changed": True, "refs": refs, "packs": packs}
```

실행:

```bash
uvicorn refcas_service:app --port 8088
```

### 5) bundle writer: immutable 업로드 후 CAS로 publish

```python
# writer.py
import os
import json
import time
import hashlib
import random
import string
import boto3
import requests

S3_ENDPOINT = "http://localhost:9000"
S3_BUCKET = "bundles"
S3_ACCESS = "minio"
S3_SECRET = "minio12345"
REFCAS = "http://localhost:8088"

s3 = boto3.client(
  "s3",
  endpoint_url=S3_ENDPOINT,
  aws_access_key_id=S3_ACCESS,
  aws_secret_access_key=S3_SECRET,
  region_name="us-east-1",
)

def rand_oid():
  return "".join(random.choice("0123456789abcdef") for _ in range(40))

def push(repo: str, ref: str, agent_id: str, loops: int = 50):
  expected = None
  for i in range(loops):
    payload = os.urandom(256 * 1024)  # 256KiB
    sha = hashlib.sha256(payload).hexdigest()
    key = f"packs/{sha}.bundle"

    # 업로드는 멱등하게
    try:
      s3.put_object(Bucket=S3_BUCKET, Key=key, Body=payload)
    except Exception as e:
      raise

    new_oid = rand_oid()
    body = {
      "repo": repo,
      "updates": [{"ref_name": ref, "expected_oid": expected, "new_oid": new_oid}],
      "add_packs": [key],
    }

    r = requests.post(f"{REFCAS}/v1/txns", json=body, timeout=5)
    if r.status_code == 409:
      # 충돌이면 최신 상태를 읽고 retry
      st = requests.get(f"{REFCAS}/v1/state", params={"repo": repo, "after_lsn": 0}, timeout=5).json()
      for rr in st["refs"]:
        if rr["ref_name"] == ref:
          expected = rr["oid"]
      time.sleep(0.01)
      continue

    r.raise_for_status()
    expected = new_oid

if __name__ == "__main__":
  import sys
  repo = sys.argv[1]
  ref = sys.argv[2]
  agent_id = sys.argv[3]
  push(repo, ref, agent_id)
```

동시에 여러 agent가 각자 branch(ref)에 push한다고 가정하면, ref 경쟁은 줄고(서로 다른 ref니까), durable payload 업로드는 object storage에서 잘 분산됩니다.

실행 예시:

```bash
# 터미널 여러 개에서
python writer.py monorepo refs/heads/agent-1 a1
python writer.py monorepo refs/heads/agent-2 a2
python writer.py monorepo refs/heads/agent-3 a3
```

### 6) virtual replica: version check 후 필요한 pack만 캐시

```python
# replica.py
import os
import requests
import boto3

S3_ENDPOINT = "http://localhost:9000"
S3_BUCKET = "bundles"
S3_ACCESS = "minio"
S3_SECRET = "minio12345"
REFCAS = "http://localhost:8088"

s3 = boto3.client(
  "s3",
  endpoint_url=S3_ENDPOINT,
  aws_access_key_id=S3_ACCESS,
  aws_secret_access_key=S3_SECRET,
  region_name="us-east-1",
)

class Replica:
  def __init__(self, repo: str, cache_dir: str):
    self.repo = repo
    self.cache_dir = cache_dir
    self.lsn = 0
    os.makedirs(cache_dir, exist_ok=True)

  def sync(self):
    st = requests.get(f"{REFCAS}/v1/state", params={"repo": self.repo, "after_lsn": self.lsn}, timeout=5).json()
    if not st["changed"]:
      return 0

    self.lsn = st["lsn"]
    downloaded = 0
    for p in st["packs"]:
      key = p["pack_key"]
      local = os.path.join(self.cache_dir, key.replace("/", "__"))
      if os.path.exists(local):
        continue
      os.makedirs(os.path.dirname(local), exist_ok=True)
      obj = s3.get_object(Bucket=S3_BUCKET, Key=key)
      with open(local, "wb") as f:
        f.write(obj["Body"].read())
      downloaded += 1
    return downloaded

if __name__ == "__main__":
  import time
  r = Replica("monorepo", "./cache")
  while True:
    n = r.sync()
    print(f"lsn={r.lsn} downloaded={n}")
    time.sleep(0.5)
```

실행:

```bash
python replica.py
```

예상 출력(변경이 없으면 다운로드 0):

```text
lsn=0 downloaded=0
lsn=12 downloaded=12
lsn=12 downloaded=0
lsn=23 downloaded=11
```

이게 GitHub의 “unchanged repository costs a single comparison”을 로컬에서 가장 단순하게 흉내 낸 형태입니다.[^1]

이 구현으로 확인할 수 있는 운영 감각은 아래입니다.

- ref update 충돌은 “같은 ref를 건드릴 때만” 생깁니다.
- payload 업로드는 키가 분산되면 상당히 잘 버팁니다.
- replica는 캐시를 버려도 된다(다시 받으면 된다)라는 전제가 성립합니다.
- 대신 cache refill 폭발을 막기 위한 “필요한 것만 받기”가 중요해집니다.

## 함정과 트레이드오프: GitHub가 선택한 경계는 공짜가 아니다
이 구조는 멋있지만, 그대로 가져오면 보통은 실패합니다. 함정이 명확합니다.

### 1) GC의 correctness는 ref보다 어렵다
ref만 linearizable하게 처리하면 끝이 아닙니다. payload(object)는 immutable이지만 “언제 지워도 되는가”는 어렵습니다.

- 어떤 ref에서도 더 이상 reachable하지 않은 object를 지워야 비용이 줄어듭니다.
- 그런데 reachability는 history/graph 연산이고, repo가 커질수록 비용이 비쌉니다.

Git 쪽에서는 bitmap/commit-graph 같은 파생 구조가 이 비용을 줄입니다.[^4]

artifact store로 번역하면,

- “어떤 run이 이 artifact를 참조하는가” 그래프가 필요하고
- deletion은 그 그래프의 스냅샷과 묶여야 합니다.

GitHub가 compaction node와 manifest로 publish 단계를 명확히 나눈 것도 결국 이 종류의 문제를 통제하기 위한 장치로 보입니다.[^1]

### 2) object storage의 일관성/지연은 SLA를 갉아먹는다
GitHub는 pack을 Blob Storage에 업로드한 뒤 ref를 commit하게 해서 “ref가 가리키는 object는 이미 durable”을 보장합니다.[^1]

내부 서비스에서도 동일한 불변 조건이 필요합니다.

- pointer가 가리키는 payload는 반드시 존재해야 한다
- 존재하지 않으면 read path는 즉시 깨진다

그래서 쓰기 경로는 보통 2-phase가 됩니다.

1) payload 업로드
2) ref/pointer commit

그리고 실패 시나리오는 1)에서 죽은 경우 orphan payload가 남는 걸로 귀결됩니다. orphan 정리는 background로 넘겨야 하고, 그것도 결국 운영 비용입니다.

### 3) “캐시를 버려도 된다”는 말은 “캐시를 다시 채울 수 있다”가 있어야 성립한다
virtual replica는 disposable compute입니다.[^1]

이걸 내부 플랫폼에 적용할 때 흔한 실수가, 캐시 refill 경로가 단일 스토리지로 몰리도록 만드는 겁니다.

- object storage에서 대량 read가 나가면 egress 비용/요청 비용이 튈 수 있습니다.
- 단일 region에서만 refill하면 cross-region latency가 tail을 만듭니다.

Git은 partial clone과 promisor remote를 통해 “여러 promisor remote”도 구상하고 있습니다. 가까운 캐시 서버를 두고 origin은 마지막에 시도하는 모델입니다.[^8]

artifact store로 옮기면 CDN/edge cache/region-local cache가 거의 필수입니다.

### 4) 구현 복잡도는 ‘저장’이 아니라 ‘메타데이터 수명 주기’에서 폭발한다
내가 여러 플랫폼에서 봤던 실패는 대부분 여기에 있습니다.

- pack manifest(또는 artifact manifest)가 언제/어떻게 업데이트되는지
- compaction이 input을 지우는 타이밍
- reader가 어떤 버전을 기준으로 무엇을 다운로드해야 하는지

GitHub는 LSN 기반 version check + manifest pointer를 ref 트랜잭션에 같이 담아서, reader가 필요한 다운로드를 결정할 수 있게 만듭니다.[^1]

이걸 내부 서비스로 가져오면 “manifest는 pointer와 같은 트랜잭션으로 커밋”이 기본이 됩니다. 분리하면 reader가 두 저장소를 조합해야 하고, 그 순간부터 장애 대응이 어려워집니다.

## 도입 판단 기준: 우리 조직에선 어디까지가 적정선인가
GitHub의 스케일과 우리 조직의 스케일은 다릅니다. 그렇다고 이 글이 구경거리로 끝나면 아깝습니다. 패턴을 축소해서 적용해야 합니다.

내가 현실적으로 쓰는 체크리스트는 아래입니다.

### 1) “동시 write의 독립성”이 실제로 있는가
GitHub는 대부분의 agent가 자기 branch로 push하니 ref 경합이 낮고, per-ref locking이 잘 먹힌다고 봅니다.[^1]

우리 조직도 비슷해야 합니다.

- artifact publish가 사실상 `latest` 하나만 갱신한다면 per-ref 분리가 의미가 없습니다.
- publish 포인트를 여러 ref로 쪼갤 수 있어야 합니다.

### 2) read fan-out이 write를 압도하는가
GitHub는 read:write가 100~1000:1이라고 전제하고, unchanged read를 비교 1번으로 줄이려 합니다.[^10]

내부 CI도 보통은 그렇습니다.

- PR merge 1번에 CI fetch가 수백~수천 번
- 보안 스캐너, 인덱서, preview 배포, agent 분석 등이 추가로 read를 붙임

이 구조에서 “compute 캐시 수평 확장 + durable 단일화”는 비용 효율이 나옵니다.

### 3) background 유지보수가 serving을 망치고 있는가
repo나 artifact가 커지면, 유지보수는 언젠가 SLA를 먹습니다.

- repack/compaction
- index rebuild
- GC
- cold storage 이동

GitHub는 maintenance를 별도 fleet로 분리한다고 명시합니다.[^1]

이게 이미 문제라면, Ref-CAS까지는 아니더라도 “maintenance 분리 + manifest publish”만 먼저 적용해도 효과가 큽니다.

### 4) ‘강한 일관성’이 필요한 데이터는 정말 ref 뿐인가
이 질문을 끝까지 밀어붙이면 시스템이 가벼워집니다.

- payload는 immutable
- 파생물(accelerator)은 재생성 가능
- mutable pointer만 강한 일관성

이 경계가 명확하면, 구현 언어/스토리지/캐시 전략이 바뀌어도 시스템의 중심이 흔들리지 않습니다.

GitHub가 2026-11-05에 공개한 새 Git 스토리지 아키텍처를 내가 지금 중요하게 보는 이유도 여기에 있습니다. agent가 늘면서 저장소에 걸리는 압력은 “더 빠른 clone” 같은 기능 개선으로는 안 풀립니다. 결국 시스템이 합의를 어디까지 하느냐, 캐시를 어느 위치로 밀어내느냐, 유지보수를 어떤 소유권 모델로 분리하느냐의 문제로 수렴합니다.[^1]

결론적으로, GitHub의 Ref-CAS·Blob Storage·virtual replica는 Git 전용 트릭이 아니라, immutable payload + mutable pointer를 다루는 시스템에서 합의 비용을 최소화하는 설계 패턴입니다.

## 참고 자료
- [Inside GitHub’s new Git storage architecture](https://github.blog/engineering/architecture-optimization/inside-githubs-new-git-storage-architecture/)
- [The bridge to agent-scale Git infrastructure](https://github.blog/engineering/architecture-optimization/the-bridge-to-agent-scale-git-infrastructure/)
- [Building Git infrastructure for agent-scale development](https://github.blog/engineering/architecture-optimization/building-git-infrastructure-for-agent-scale-development/)
- [Git multi-pack-index documentation](https://git-scm.com/docs/multi-pack-index)
- [Git bitmap-format documentation](https://git-scm.com/docs/bitmap-format.html)
- [Git commit-graph documentation](https://git-scm.com/docs/commit-graph)
- [Git partial-clone documentation](https://git-scm.com/docs/partial-clone)
- [Manage concurrency in Blob Storage](https://learn.microsoft.com/azure/storage/blobs/concurrency-manage)
- [Specifying conditional headers for Blob service operations](https://learn.microsoft.com/en-us/rest/api/storageservices/specifying-conditional-headers-for-blob-service-operations)
- [Lease Blob (REST API)](https://learn.microsoft.com/rest/api/storageservices/lease-blob)
- [GitHub Actions로 “안전하고 빠른” CI/CD 파이프라인 구축하는 법 (캐시 v2·OIDC·권한 최소화까지)](https://daewooki.github.io/posts/2025-github-actions-cicd-v2oidc-2/)

[^1]: <https://github.blog/engineering/architecture-optimization/inside-githubs-new-git-storage-architecture/>
[^2]: <https://learn.microsoft.com/azure/storage/blobs/concurrency-manage>
[^3]: <https://git-scm.com/docs/multi-pack-index>
[^4]: <https://git-scm.com/docs/bitmap-format.html>
[^5]: <https://git-scm.com/docs/commit-graph>
[^6]: <https://learn.microsoft.com/rest/api/storageservices/lease-blob>
[^7]: <https://github.blog/engineering/architecture-optimization/building-git-infrastructure-for-agent-scale-development/>
[^8]: <https://git-scm.com/docs/partial-clone>
[^9]: <https://github.blog/engineering/architecture-optimization/inside-githubs-new-git-storage-architecture/?trk=article-ssr-frontend-pulse_little-text-block>
[^10]: <https://github.blog/engineering/architecture-optimization/the-bridge-to-agent-scale-git-infrastructure/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
