---
title: "ClickHouse 26.11 stable 업그레이드 리허설 템플릿"
description: "26.11 stable을 분기 업그레이드 대상으로 볼지, 운영 리스크를 줄이는 리허설 템플릿으로 재평가합니다."
date: 2026-12-02 00:29:35 +0900
categories: ["News", "Database"]
tags: ["clickhouse", "upgrade", "operations", "rollback", "query-plan", "regression-test"]
render_with_liquid: false
---

2026-12-02 KST 기준으로 보면, ClickHouse 26.11 라인이 막 열렸고(메이저 릴리스 2026-11-24), stable 채널 패키지가 2026-11-28에 26.11.5.8로 표기되면서 바로 배포 판단 구간에 들어왔습니다.[^1]

다만 이 글을 쓰는 시점(2026-12-02 KST)에 [ClickHouse packages 페이지](https://packages.clickhouse.com/)에서 stable 최신이 **26.11.7.10 (released 2026-12-01)** 로 한 번 더 움직였습니다. “26.11.5.8을 올릴지”라는 질문은 사실상 “26.11 라인을 이번 분기 업그레이드 대상으로 올릴지, 올린다면 패치를 어떻게 따라갈지”로 재정의하는 편이 맞습니다.[^2]

여기서 중요한 포인트는 릴리스 노트의 기능 목록이 아니라, 운영자가 실서비스 업그레이드를 ‘재현 가능한 절차’로 만들 수 있느냐입니다. 특히 26.11은 JOIN order optimizer 같은 플랜 변화 요인이 있고, static binary/격리 같은 배포 모델 변화도 포함되어 있어, 업그레이드 리허설 없이 감으로 올리기에는 부담이 큽니다.[^3]

아래는 내가 26.11을 “이번 분기 업그레이드” 후보로 재평가할 때, 실제로 쓰는 리허설 템플릿입니다.

## 26.11 업그레이드 윈도우가 열렸다는 신호

업그레이드 윈도우가 열렸다는 판단은 보통 세 가지 신호로 합니다.

첫째, 메이저 릴리스가 공식 채널(영상/슬라이드/블로그)로 발표되어 “이 버전이 이번 달의 본선”이라는 컨센서스가 생겼을 때입니다. 26.11은 발표 슬라이드에 2026-11-24 날짜가 찍혀 있고(Thanksgiving Release), 웨비나 페이지에서도 26.11의 큰 변화 방향(성능/보안/운영 도구)을 한 덩어리로 설명합니다. [Release 26.11 Call 슬라이드](https://presentations.clickhouse.com/2026-release-26.11/), [ClickHouse v26.11 Release Webinar](https://clickhouse.com/videos/clickhouse-release-26-11).[^3]

둘째, 패키지 저장소가 메이저 라인의 stable 최신을 가리키기 시작했을 때입니다. 패키지 사이트는 stable/lts 최신 버전과 릴리스 날짜를 표로 노출합니다. 이 표가 바뀌는 순간이 운영 관점에서는 가장 명확한 “이제 올릴 수 있다/올려야 한다” 신호입니다. [ClickHouse packages](https://packages.clickhouse.com/).[^2]

셋째, 지원/보안 업데이트의 관점에서 “이 라인이 지원되는 라인인지”를 확인했을 때입니다. GitHub의 보안 정책 페이지는 보안 업데이트가 제공되는 브랜치 목록을 따로 유지합니다. [ClickHouse security 정책](https://github.com/ClickHouse/ClickHouse/security).[^4]

여기까지 확인되면, 그 다음은 “올릴 가치가 있나”가 아니라 “올린다면 어떤 방식으로 리스크를 가격표로 만들 건가”가 남습니다.

## 패키지 채널 전략: stable과 lts는 ‘안정성’이 아니라 ‘업데이트 리듬’이다

[ClickHouse packages 페이지](https://packages.clickhouse.com/)는 stable과 lts를 동시에 제공합니다. stable은 최신 정기 릴리스 라인을, lts는 LTS 브랜치를 따라갑니다. 또한 tgz/sha512를 같이 제공하고, repo-archive(메타데이터 스냅샷)도 제공합니다. 운영자가 좋아하는 형태의 공급망입니다.[^2]

여기서 stable을 쓴다는 건 “안정적이라서”라기보다는 “변화량이 큰 기능 개선/성능 개선을 빠르게 흡수하겠다”는 의미가 더 큽니다. 반대로 lts는 “업데이트 속도를 늦추겠다”에 가깝습니다.

지원 기간을 계약/정책 문서 관점에서 보면, ClickHouse Support Services Policy에는 OSS Software에 대해 Regular Stable Release와 Long-Term Supported Release를 나눠 지원 범위를 설명합니다. OSS의 Regular Stable은 “현재 + 이전 2개”를 최소 3개월, LTS는 “현재 + 이전 1개”를 최소 1년 같은 방식으로 정리되어 있습니다. (정확한 표현은 원문을 참고하는 편이 안전합니다.) [ClickHouse Support Services Policy PDF](https://clickhouse.com/uploads/Click_House_Support_Services_Policy_URL_Version_v20260624_f4513e22e6.pdf).[^5]

여기서 내가 중요하게 보는 운영 결론은 하나입니다.

**stable을 선택한 순간부터는 ‘패치 레이스’를 전제로 리허설과 배포 자동화가 필요**합니다.

26.11.5.8이 2026-11-28에 stable로 찍혔는데, 2026-12-01에 stable 최신이 26.11.7.10으로 또 움직였습니다. stable을 따라가면, “한 번 올리고 끝”이 아니라 “같은 메이저에서 패치가 짧은 간격으로 계속 지나간다”를 운영 설계에 넣어야 합니다.[^2]

### 운영에서 자주 터지는 채널/패키지 함정

1) repo를 stable로 걸어두고 `apt upgrade`/`yum update`를 열어두면, 의도치 않게 patch가 튀는 문제가 생깁니다. ClickHouse는 server/client/common-static이 같이 움직이는 구성이 많고, “클라이언트만 올라가도 되는가” 같은 질문이 생깁니다.

2) 운영자가 정확히 제어하려면, APT/YUM을 “버전 핀용”으로 쓰기보다, tgz + sha512 검증으로 아티팩트를 고정해두고 설치하는 방식이 더 단순한 경우가 많습니다. packages 페이지에 그 설치 방법이 그대로 있습니다.[^2]

3) Kubernetes라면 clickhouse-operator의 `upgradeChannel` 같은 설정이 사실상 “채널 정책”입니다. stable/lts/특정 브랜치 문자열을 넣는 방식이 문서화되어 있습니다. [clickhouse-operator configuration 가이드](https://github.com/ClickHouse/clickhouse-operator/blob/main/docs/guides/configuration.mdx).[^6]

이 글의 리허설 템플릿은 “stable을 쓰되, 버전을 내가 통제한다”는 전제에서 설계합니다.

## 26.11에서 운영 리스크가 커지는 지점: 쿼리 플랜과 배포 모델

운영 관점에서 26.11의 핵심은 대략 두 축입니다.

- 플랜이 달라져서, 같은 SQL이 다른 리소스 프로파일을 만들 가능성
- 보안/격리/바이너리 형태가 달라져서, 배포와 장애 대응의 가정이 바뀔 가능성

### JOIN order optimizer는 “빨라질 수 있다”가 아니라 “회귀가 숨을 곳이 줄어든다”

26.11 슬라이드에는 DPsub 기반 JOIN order optimizer가 기본으로 들어오고, 더 다양한 JOIN 타입을 reorder할 수 있다고 설명합니다. 이 변화는 ‘최적화 여지’이기도 하지만, 운영자에게는 “쿼리 플랜이 예전과 달라질 수 있다”로 읽힙니다. [Release 26.11 Call](https://presentations.clickhouse.com/2026-release-26.11/).[^3]

이게 중요한 이유는 간단합니다.

- OLAP 쿼리는 느려도 통과하면 되지만
- 실서비스에서는 tail latency, 메모리 스파이크, 동시성 저하가 사고로 연결됩니다.

JOIN reorder는 성능을 올리기도 하지만, 잘못 맞으면 intermediate row 폭발로 메모리를 태우는 방식으로 죽기도 합니다. 따라서 26.11 업그레이드 리허설에서는 “결과가 같은가”보다 “플랜이 바뀌었는가/리소스 상한이 바뀌었는가”를 더 앞에 둬야 합니다.

### 보안 하드닝은 운영 가정을 바꾼다

26.11 발표 자료/웨비나에는 fully static Linux binaries, filesystem isolation 같은 보안 관련 변경이 포함되어 있습니다. 운영에서는 다음 두 가지 질문으로 환원됩니다.

- 기존에 OS 라이브러리/동적 로딩/패치 전략에 기대던 관측/대응이 있었나
- 파일시스템 접근을 좁히는 정책을 쓸 때, 우리가 실제로 접근해야 하는 경로(디스크 설정, certificates, tmp, dictionaries, user files)를 명확히 알고 있나

이 부분은 “좋은 변화”지만, 기본값 변화가 사고를 만드는 전형적인 영역이기도 합니다. [ClickHouse v26.11 Release Webinar](https://clickhouse.com/videos/clickhouse-release-26-11), [Release 26.11 Call](https://presentations.clickhouse.com/2026-release-26.11/).[^7]

## 롤링 업그레이드에서 실제로 깨지는 것들: DDL, 리더, 혼합 버전

ClickHouse에서 “롤링 업그레이드가 가능하다”는 말은 대개 ReplicatedMergeTree + Keeper/ZooKeeper 조합과 같이 옵니다. 논문/기술 문서에서도 replication log/coordination layer로 Keeper를 설명합니다. [ClickHouse 관련 자료 PDF(keeper/raft 언급 포함)](https://clickhouse.com/uploads/Click_House_Schulze_1_c12ecfaed4.pdf).[^8]

하지만 롤링 업그레이드의 실패 모드가 “서버가 안 뜬다” 형태로 친절하게 오지 않는다는 게 문제입니다. 오래된 발표 자료지만, 롤링 업그레이드에서 얻은 교훈을 다음처럼 요약해 둔 슬라이드가 있습니다.

- DDL을 막지 않으면 ReplicatedMergeTree가 인식 불가능한 엔트리에 걸려 ingestion이 멈출 수 있다
- 새 인스턴스가 leader가 되면 merge를 공격적으로 잡고, 구 인스턴스가 OOM 날 수 있다
- distributed query는 새 인스턴스로 보내야 correct results를 얻는 경우가 있다

[Things we learned in rolling upgrade 슬라이드](https://presentations.clickhouse.tech/meetup47/practice_and_contributions.pdf).[^9]

이걸 2026년 현재의 운영 언어로 번역하면 다음처럼 됩니다.

1) **DDL window를 분리**합니다.
   - 업그레이드 동안 `ON CLUSTER` DDL, migration, materialized view 변경 같은 “메타데이터를 움직이는 작업”을 동결합니다.
   - 롤링 업그레이드 중에는 버전 혼합 상태가 필연이므로, 메타데이터 변경이 섞이면 관찰/복구 난이도가 급격히 올라갑니다.

2) shard/replica 순서를 명시합니다.
   - “한 노드씩”이 아니라 “한 shard의 replica들을 어떤 순서로”가 중요합니다.
   - 특히 distributed query 라우팅이 섞인 환경에서는, 쿼리 엔드포인트/프록시가 어떤 버전을 밟는지 예측 가능해야 합니다.

3) 업그레이드 중 관측 지표를 ‘시스템 테이블 쿼리’로 고정합니다.
   - ClickHouse는 `system.query_log`, `system.part_log`, `system.replicas`, `system.replication_queue` 같은 테이블로 내부 상태를 SQL로 꺼낼 수 있습니다.
   - “대시보드 눈대중”이 아니라 “리허설에서 썼던 동일 SQL”을 prod에서도 돌려서 조건을 만족하면 다음 단계로 가는 방식이 맞습니다.

system table을 통한 디버깅은 ClickHouse가 공식 블로그로도 강조해온 접근입니다. [System tables로 문제를 디버깅하는 글](https://clickhouse.com/blog/clickhouse-debugging-issues-with-system-tables).[^10]

### 롤링 업그레이드 preflight에 넣는 SQL (실서비스용)

아래 쿼리는 “업그레이드 시작 가능 상태”를 최소한으로 확인하는 용도로 씁니다. 환경마다 컬럼/뷰 구성이 다를 수 있으니, 핵심은 형태입니다.

```sql
-- 1) 최근 복제 지연/에러가 없는지
SELECT
  database,
  table,
  is_leader,
  is_readonly,
  is_session_expired,
  future_parts,
  parts_to_check,
  queue_size,
  inserts_in_queue,
  log_max_index - log_pointer AS log_lag
FROM system.replicas
WHERE is_readonly = 1
   OR is_session_expired = 1
   OR queue_size > 0
ORDER BY queue_size DESC
LIMIT 50;

-- 2) replication queue가 '오래된 엔트리'를 들고 있지 않은지
SELECT
  database,
  table,
  replica_name,
  count() AS entries,
  min(create_time) AS oldest,
  max(create_time) AS newest
FROM system.replication_queue
GROUP BY database, table, replica_name
HAVING oldest < now() - INTERVAL 5 MINUTE
ORDER BY oldest ASC
LIMIT 50;
```

이 두 쿼리가 “완전히 안전”을 보장하지는 않습니다. 그렇더라도 업그레이드 절차를 자동화하려면, 이런 식으로 게이트를 SQL로 못 박아야 사람이 덜 다칩니다.

## 다운그레이드/리플레이 설계: 패키지 downgrade가 아니라 데이터 경로를 되돌린다

ClickHouse 업그레이드에서 가장 위험한 환상은 “문제 생기면 yum downgrade 하면 되지”입니다. 

실제로 운영에서 복구에 필요한 건 “바이너리 버전”이 아니라 “데이터 디렉터리가 어떤 버전의 포맷/메타데이터로 한 번이라도 열렸는가”입니다. 업그레이드가 디스크 포맷이나 시스템 테이블을 어떤 방식으로든 바꿨다면, 단순 downgrade는 **롤백**이 아니라 “미지의 조합으로 재기동”이 됩니다.

clickhousectl 쪽 릴리스 노트에서도, 예전에는 `stop` 후 `start`가 기본 버전을 잘못 잡아서 데이터 디렉터리를 다른 버전으로 열어 “silent upgrade/downgrade”가 날 수 있었다는 류의 문제를 직접 언급합니다. 이건 도구의 버그이기도 하지만, 동시에 데이터 디렉터리를 다른 버전으로 여는 행위 자체가 얼마나 위험한지 보여주는 사례이기도 합니다. [clickhousectl v0.6.0 변경점](https://clickhouse.com/blog/clickhousectl-v0-6-0).[^11]

그래서 리허설 템플릿의 롤백은 다음 3단계 우선순위로 잡습니다.

1) 트래픽 스위치로 되돌리기 (blue/green)
   - 업그레이드를 “기존 클러스터를 덮어쓰기”로 보지 않고, “새 클러스터에 동일 데이터/동일 ingest를 붙여놓고 라우팅을 전환”으로 봅니다.
   - 문제가 생기면 라우팅만 되돌리면 됩니다.

2) 스토리지 스냅샷으로 되돌리기
   - LVM/ZFS/EBS snapshot 같은 레벨에서 `/var/lib/clickhouse`를 통째로 되돌릴 수 있어야 합니다.
   - 이 경우에도 “노드 단위” 복구가 되므로, 클러스터 정합성까지 포함한 리허설이 필요합니다.

3) 리플레이로 재구축하기
   - Kafka/object storage/ETL 결과물처럼 “원천 데이터를 재주입할 수 있는 경로”를 확보해 둡니다.
   - ClickHouse는 immutable/append 패턴에서 강점을 가지므로, 리플레이 파이프라인을 갖고 있으면 복구 전략이 단순해집니다.

이 우선순위는 기술적으로 더 멋져서가 아니라, 실제 사고에서 사람/시간/검증 비용을 가장 덜 쓰는 방향이기 때문입니다.

## 쿼리 플랜 회귀를 ‘리허설 자동화’로 내리는 핵심: EXPLAIN json + EXPLAIN ANALYZE

26.11 업그레이드 리허설에서 내가 가장 많이 쓰는 도구는 `EXPLAIN`입니다. 이유는 단순합니다.

- “느리다/빠르다”는 재현이 어렵지만
- “플랜이 바뀌었다”는 재현이 쉽습니다.

그리고 ClickHouse 문서는 `EXPLAIN`을 JSON으로 뽑는 기능과, 실제 실행 결과를 붙이는 `EXPLAIN ANALYZE`를 명확히 제공합니다.

- `EXPLAIN PLAN`은 다양한 옵션(`indexes`, `actions`, `pretty`, `json`)을 갖고
- `EXPLAIN ANALYZE`는 실제로 쿼리를 실행하고(결과는 버림) 런타임 지표를 붙입니다.

[EXPLAIN 문서](https://clickhouse.com/docs/reference/statements/explain).[^12]

여기서 운영자가 반드시 알아야 하는 디테일이 몇 가지 있습니다.

1) `EXPLAIN PLAN indexes = 1`은 설정 조합에 따라 출력이 의미 없을 수 있습니다.
   - 문서에 “ClickHouse >= v25.9부터는 `use_query_condition_cache = 0`, `use_skip_indexes_on_data_read = 0`일 때만 reasonable output”이라는 식으로 못 박혀 있습니다.[^13]

2) `json = 1`은 출력 파싱을 자동화하는 데 좋지만, pretty 기본값이 자동 적용되지 않는 옵션들이 있습니다.
   - 문서에 `json`/`distributed`는 `pretty` 기본값을 켜주지 않으니 필요하면 `actions=1`을 명시하라고 되어 있습니다.[^12]

3) `EXPLAIN ANALYZE`는 실제로 쿼리를 실행합니다.
   - 쿼리 비용/쿼터/리밋에 그대로 걸리며, 스트리밍 읽기 같은 케이스는 지원하지 않는다고 문서에 적혀 있습니다.[^12]

이 3가지만 정확히 잡아도, 업그레이드 리허설은 “벤치마크 행사”가 아니라 “회귀 탐지 파이프라인”이 됩니다.

### 플랜 비교는 텍스트 diff가 아니라 JSON 정규화가 맞다

ClickHouse는 버전별로 pretty 출력이 변할 수 있고, 노드 id suffix 같은 불안정한 값도 섞일 수 있습니다. 그래서 내가 쓰는 방식은:

- `EXPLAIN json=1`으로 뽑고
- `jq`로 불안정 필드를 삭제/정렬해서
- canonical JSON을 만들어서 diff합니다.

이 방식은 “대충 빠르다” 같은 감상보다 훨씬 운영 친화적입니다.

## 실서비스 업그레이드 리허설 템플릿 (26.11용)

이 템플릿은 “릴리스 노트 요약”이 아니라, 실서비스에서 재현 가능한 리허설 절차를 목적 함수로 둡니다. 아래 구성은 내가 ClickHouse 26.10 업그레이드 회귀 테스트 글에서 정리한 벤치마크/회귀 개념을(중복 설명은 생략하고) ‘업그레이드 전체 절차’로 확장한 형태입니다.

- [ClickHouse 26.10: 회귀 테스트로 업그레이드 리스크를 수치화하는 법](https://daewooki.github.io/posts/clickhouse-26-10-regression-benchmark-plan/)

또한 커널/systemd/Discourse/Grafana 업그레이드 운영 글에서 썼던 “체크리스트 + 자동화 + 게이트” 접근을 ClickHouse에도 그대로 가져옵니다.

- [Linux stable 커널 롤아웃 체크리스트: 7.2.4](https://daewooki.github.io/posts/linux-stable-kernel-rollout-checklist-724/)
- [systemd 안정 릴리스와 운영 기준: 백포트 vs 자체 업그레이드](https://daewooki.github.io/posts/systemd-stable-backport-vs-upgrade-policy/)
- [Discourse 월간 릴리스에 맞춘 셀프호스팅 업그레이드 운영](https://daewooki.github.io/posts/discourse-monthly-release-selfhost-upgrade-automation/)
- [Grafana 패치 업그레이드 검증 자동화 설계](https://daewooki.github.io/posts/grafana-patch-upgrade-automation/)

### 디렉터리 레이아웃

```text
clickhouse-upgrade-rehearsal/
  artifacts/
    versions.env
    sha512sums.txt
  sql/
    00_gate.sql
    10_capture_workload.sql
    20_capture_plans.sql
    30_validate_after.sql
  scripts/
    01_fetch_tgz.sh
    02_install_tgz.sh
    10_export_queries.sh
    20_explain_json.sh
    30_normalize_plan_json.sh
    40_diff_plans.sh
    50_explain_analyze_canary.sh
  runbooks/
    upgrade.md
    rollback.md
```

### 0) versions.env: 버전 선언을 한 곳에 고정

여기서부터가 핵심입니다. stable을 쓴다고 해도 “오늘 stable 최신”을 바로 올리는 게 아니라, 내가 올릴 빌드를 선언해야 합니다.

```bash
# artifacts/versions.env
# OLD: 현재 운영 버전
OLD_VERSION="26.10.x.y"   # 예: version() 결과로 기록

# NEW: 이번 리허설 대상
# 26.11.5.8이든 26.11.7.10이든, '정확히' 고정합니다.
NEW_VERSION="26.11.7.10"

# 채널은 '참고'로만 남겨둡니다.
CHANNEL="stable"
```

26.11.5.8이 stable로 찍힌 날짜(2026-11-28) 자체는 의미가 있지만, 실제 배포 판단은 “내가 어떤 patch를 올리는가”로 결정됩니다. packages 페이지 기준으로는 2026-12-01에 stable이 26.11.7.10으로 이동했습니다. [ClickHouse packages](https://packages.clickhouse.com/).[^2]

### 1) 아티팩트 확보: tgz + sha512로 공급망을 닫는다

packages 페이지의 tgz 설치 예제를 그대로 쓰되, 다운로드와 설치를 분리합니다.

```bash
#!/usr/bin/env bash
# scripts/01_fetch_tgz.sh
set -euo pipefail

source "$(dirname "$0")/../artifacts/versions.env"

mkdir -p artifacts/tgz
cd artifacts/tgz

ARCH="amd64"
# aarch64면 arm64로 맞춥니다.

for PKG in clickhouse-common-static clickhouse-server clickhouse-client clickhouse-keeper
do
  curl -fO "https://packages.clickhouse.com/tgz/${CHANNEL}/${PKG}-${NEW_VERSION}-${ARCH}.tgz"
  curl -fO "https://packages.clickhouse.com/tgz/${CHANNEL}/${PKG}-${NEW_VERSION}-${ARCH}.tgz.sha512"
  sha512sum -c "${PKG}-${NEW_VERSION}-${ARCH}.tgz.sha512"
  echo "OK ${PKG}-${NEW_VERSION}-${ARCH}.tgz" | tee -a ../sha512sums.txt
done
```

tgz와 sha512를 같은 호스트/같은 네트워크에서 검증할 수 있다는 점이 운영에서는 중요합니다. packages 페이지가 “이 페이지에 링크된 건 전부 packages.clickhouse.com에서 서빙된다”는 식으로 설명하는 것도 이 맥락에서 장점입니다. [ClickHouse packages](https://packages.clickhouse.com/).[^2]

### 2) 설치/업그레이드 방식 선택: in-place rolling vs blue/green

여기서 리허설이 갈립니다.

- in-place rolling: 같은 클러스터의 노드를 한 대씩 올림
- blue/green: 새 클러스터를 만들고 트래픽을 옮김

26.11처럼 플랜 변화가 큰 버전은, 나는 가능하면 blue/green을 우선으로 둡니다. 이유는 downgrade를 운영 절차에서 제거할 수 있기 때문입니다.

in-place rolling을 해야 하는 상황이라면, 앞서 언급한 “DDL 동결/리더 선출/분산 쿼리 라우팅”까지 포함해서 설계해야 합니다. [rolling upgrade 교훈 슬라이드](https://presentations.clickhouse.tech/meetup47/practice_and_contributions.pdf).[^9]

### 3) 워크로드 추출: system.query_log에서 ‘대표 쿼리 세트’를 만든다

대표 쿼리 세트는 성능팀의 “벤치마크 쿼리”가 아니라, 실제 트래픽에서 뽑아야 합니다.

아래 SQL은 예시이고, 핵심은 `normalizedQueryHash(query)`로 같은 패턴을 그룹핑한 뒤 상위 N개를 뽑는 구조입니다. system table 기반 쿼리 분석은 ClickHouse에서도 공식적으로 권장하는 방식입니다. [System tables 글](https://clickhouse.com/blog/clickhouse-debugging-issues-with-system-tables).[^10]

```sql
-- sql/10_capture_workload.sql
SYSTEM FLUSH LOGS;

WITH
  now() - INTERVAL 7 DAY AS since
SELECT
  normalizedQueryHash(query) AS nqhash,
  count() AS executions,
  quantile(0.50)(query_duration_ms) AS p50_ms,
  quantile(0.95)(query_duration_ms) AS p95_ms,
  max(memory_usage) AS max_memory,
  sum(read_rows) AS total_read_rows,
  anyHeavy(substring(query, 1, 10000)) AS sample_query
FROM system.query_log
WHERE event_time >= since
  AND type = 'QueryFinish'
  AND is_initial_query = 1
  AND startsWith(lowerUTF8(trimLeft(query)), 'select')
GROUP BY nqhash
ORDER BY p95_ms DESC
LIMIT 200
FORMAT JSONEachRow;
```

이 결과(JSONEachRow)를 파일로 저장해, 리허설에서 old/new에 동일 입력으로 씁니다.

### 4) 플랜 캡처: EXPLAIN json=1을 기본 포맷으로

26.11에서 가장 중요한 건 “플랜이 달라졌는지”입니다. 그래서 `EXPLAIN json=1`을 기본으로 잡고, 인덱스 분석은 문서가 요구하는 SETTINGS를 강제로 붙입니다. [EXPLAIN 문서](https://clickhouse.com/docs/reference/statements/explain).[^12]

```bash
#!/usr/bin/env bash
# scripts/20_explain_json.sh
set -euo pipefail

CLICKHOUSE_CLIENT=${CLICKHOUSE_CLIENT:-clickhouse-client}
HOST=${HOST:-127.0.0.1}
PORT=${PORT:-9000}
USER=${USER:-default}
PASSWORD=${PASSWORD:-}

QUERY_FILE=${1:?"path to workload JSONEachRow"}
OUT_DIR=${2:?"output dir"}

mkdir -p "$OUT_DIR"

# jq로 sample_query만 뽑아 실행합니다.
# 쿼리에 개행/따옴표가 들어가도 JSON 기반이면 안전하게 다룰 수 있습니다.

jq -r '.sample_query' "$QUERY_FILE" | nl -ba | while read -r idx q; do
  out="$OUT_DIR/plan_${idx}.json"

  "$CLICKHOUSE_CLIENT" \
    --host "$HOST" --port "$PORT" --user "$USER" --password "$PASSWORD" \
    --multiquery --format TSVRaw \
    --query "EXPLAIN json = 1, actions = 0, description = 1, indexes = 1 ${q} SETTINGS use_query_condition_cache = 0, use_skip_indexes_on_data_read = 0" \
    > "$out"

done
```

여기서 `actions=0`은 diff 노이즈를 줄이기 위한 선택입니다. 특정 회귀(표현식 변형)가 의심되면 `actions=1`로 올리고, 문서가 말하듯 `json=1`에서는 pretty 기본이 자동으로 켜지지 않을 수 있으니 `actions`는 명시합니다.[^12]

### 5) 플랜 정규화와 diff

Node Id처럼 suffix가 달라질 수 있는 필드를 지우고, 배열을 정렬해 canonical JSON으로 만든 뒤 diff합니다.

```bash
#!/usr/bin/env bash
# scripts/30_normalize_plan_json.sh
set -euo pipefail

IN_DIR=${1:?"input dir"}
OUT_DIR=${2:?"output dir"}

mkdir -p "$OUT_DIR"

for f in "$IN_DIR"/*.json; do
  base=$(basename "$f")
  jq -S 'del(.. | .["Node Id"]?)' "$f" > "$OUT_DIR/$base"
done
```

```bash
#!/usr/bin/env bash
# scripts/40_diff_plans.sh
set -euo pipefail

OLD_DIR=${1:?"old normalized"}
NEW_DIR=${2:?"new normalized"}

diff -ruN "$OLD_DIR" "$NEW_DIR" | sed -n '1,200p'
```

이 diff 결과를 보고 “무슨 기능이 추가됐네”를 말하는 게 아니라, 다음 질문으로 바로 들어갑니다.

- ReadFromMergeTree의 Indexes/Granules가 달라졌나
- JOIN step의 순서가 바뀌었나
- Aggregating/Sorting/Limit의 위치가 달라졌나
- 분산 쿼리라면 fragment/exchange 형태가 바뀌었나

이 질문은 리허설 템플릿이 없으면 사고 때 절대 못 합니다.

### 6) EXPLAIN ANALYZE canary: 측정값으로 tail risk를 본다

플랜 diff가 “바뀌었다”를 알려주면, 다음은 “얼마나 위험한 바뀜인가”를 봐야 합니다. 이때 `EXPLAIN ANALYZE`는 강력하지만, 실제 실행이므로 리허설 환경에서만 씁니다. 문서에도 실제 쿼리처럼 비용/리밋/쿼터가 적용된다고 못 박혀 있습니다. [EXPLAIN ANALYZE 문서](https://clickhouse.com/docs/reference/statements/explain).[^12]

```bash
#!/usr/bin/env bash
# scripts/50_explain_analyze_canary.sh
set -euo pipefail

CLICKHOUSE_CLIENT=${CLICKHOUSE_CLIENT:-clickhouse-client}
HOST=${HOST:-127.0.0.1}
PORT=${PORT:-9000}
USER=${USER:-default}
PASSWORD=${PASSWORD:-}

QUERY=${1:?"SQL"}

"$CLICKHOUSE_CLIENT" \
  --host "$HOST" --port "$PORT" --user "$USER" --password "$PASSWORD" \
  --format PrettyCompactMonoBlock \
  --query "EXPLAIN ANALYZE ${QUERY}" \
  | sed -n '1,120p'
```

26.11에서 JOIN optimizer 관련 변화가 있다면, `EXPLAIN ANALYZE` 출력에서 join 단계별 estimated vs actual 같은 힌트를 얻을 수 있습니다(문서에 join metrics가 언급됩니다).[^12]

## 반론과 회의론: 26.11을 ‘지금’ 올리는 게 맞나

26.11은 발표 자료만 봐도 변화량이 큽니다(기능/성능/버그픽스 수치를 공개적으로 강조합니다). 변화량이 큰 버전은 실서비스에서 성공하면 이득이 크지만, 실패하면 회복 비용도 큽니다. [Release 26.11 Call](https://presentations.clickhouse.com/2026-release-26.11/), [ClickHouse v26.11 Release Webinar](https://clickhouse.com/videos/clickhouse-release-26-11).[^3]

그래서 “지금 올릴 거면” 전제가 붙습니다.

- stable 채널을 쓸수록 patch cadence가 빠르다
- 그 cadence를 버틸 배포/검증 체계가 있다

이 체계가 없다면, lts로 한 템포 늦추는 게 운영적으로 더 낫습니다. packages 페이지는 lts 최신도 같이 노출하고, stable/lts를 바꿔 끼우는 것은 URL의 경로 수준에서 단순합니다. [ClickHouse packages](https://packages.clickhouse.com/).[^2]

## 앞으로 지켜볼 것: 26.11을 올린 뒤에 남는 운영 변수

1) 26.11 patch의 이동 속도
   - stable 최신이 며칠 단위로 움직이면, “분기 업그레이드”가 아니라 “상시 업그레이드”가 됩니다.

2) JOIN order optimizer 회귀 케이스 축적
   - 성능 개선은 케이스가 다양하고, 회귀는 더 다양한 형태로 옵니다. 플랜 diff 자동화 없이는 운영자가 학습할 방법이 없습니다.

3) 보안 기능의 정책화
   - filesystem isolation 같은 기능은 켜는 순간부터 운영 정책입니다. 켜기 전/후로 파일 접근 경로와 장애 시 복구 절차가 달라집니다.

## 지금 시점의 결론: 26.11은 ‘업그레이드 대상’이 맞고, 조건은 리허설이다

내 판단은 이렇습니다.

- 26.11은 이번 분기 업그레이드 후보로 충분히 올릴 가치가 있습니다. JOIN optimizer 같은 변화는 장기적으로 따라갈 수밖에 없는 흐름입니다.[^3]
- 대신 26.11을 “올릴지 말지”가 아니라 “업그레이드를 리허설 가능한 절차로 만들 수 있는지”가 선결 조건입니다.
- 그리고 패키지 채널 기준 stable이 빠르게 움직인다면, 26.11.5.8 같은 특정 patch 자체를 목표로 삼기보다, 26.11 라인에서 우리가 고정할 patch를 선언하고(예: 26.11.7.10), 그 버전에 대해 리허설→canary→확대의 템플릿을 돌리는 게 맞습니다.[^2]

운영에서 업그레이드는 기술 이벤트가 아니라 절차 자산입니다.

## 참고 자료

- [ClickHouse packages 페이지](https://packages.clickhouse.com/)
- [ClickHouse v26.11 Release Webinar](https://clickhouse.com/videos/clickhouse-release-26-11)
- [Release 26.11 Call 슬라이드](https://presentations.clickhouse.com/2026-release-26.11/)
- [ClickHouse GitHub Releases (v26.11.5.8-stable 포함)](https://github.com/ClickHouse/ClickHouse/releases)
- [ClickHouse security 지원 브랜치 안내](https://github.com/ClickHouse/ClickHouse/security)
- [EXPLAIN 문서](https://clickhouse.com/docs/reference/statements/explain)
- [System tables로 디버깅하는 방법](https://clickhouse.com/blog/clickhouse-debugging-issues-with-system-tables)
- [rolling upgrade 교훈 슬라이드](https://presentations.clickhouse.tech/meetup47/practice_and_contributions.pdf)
- [clickhouse-operator upgradeChannel 문서](https://github.com/ClickHouse/clickhouse-operator/blob/main/docs/guides/configuration.mdx)
- [clickhousectl v0.6.0 변경점(버전 혼선 관련 언급 포함)](https://clickhouse.com/blog/clickhousectl-v0-6-0)
- [ClickHouse Support Services Policy PDF](https://clickhouse.com/uploads/Click_House_Support_Services_Policy_URL_Version_v20260624_f4513e22e6.pdf)
- [ClickHouse 관련 자료 PDF(keeper/raft 언급 포함)](https://clickhouse.com/uploads/Click_House_Schulze_1_c12ecfaed4.pdf)

[^1]: <https://endoflife.date/clickhouse>
[^2]: <https://packages.clickhouse.com/>
[^3]: <https://presentations.clickhouse.com/2026-release-26.11/>
[^4]: <https://github.com/clickhouse/clickhouse/security>
[^5]: <https://clickhouse.com/uploads/Click_House_Support_Services_Policy_URL_Version_v20260624_f4513e22e6.pdf?_rsc=ImGw_-M0g93ou1_U#page=3>
[^6]: <https://github.com/ClickHouse/clickhouse-operator/blob/main/docs/guides/configuration.mdx>
[^7]: <https://clickhouse.com/videos/clickhouse-release-26-11>
[^8]: <https://clickhouse.com/uploads/Click_House_Schulze_1_c12ecfaed4.pdf#page=6>
[^9]: <https://presentations.clickhouse.tech/meetup47/practice_and_contributions.pdf>
[^10]: <https://clickhouse.com/blog/clickhouse-debugging-issues-with-system-tables>
[^11]: <https://clickhouse.com/blog/clickhousectl-v0-6-0>
[^12]: <https://clickhouse.com/docs/reference/statements/explain>
[^13]: <https://clickhouse.com/docs/sql-reference/statements/explain>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
