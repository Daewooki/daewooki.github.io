---
title: "Django 보안 릴리스 배포 런북: 패치와 캐시·세션 정합성까지"
description: "Django 6.1.4/6.0.11/5.2.20 보안 릴리스를 안전하게 배포하기 위한 운영 런북과 cache/session 무효화 체크리스트를 정리합니다."
date: 2026-12-11 18:16:35 +0900
categories: ["Backend", "Django"]
tags: ["django", "security-release", "deployment", "cache-invalidation", "session-rotation", "runbook"]
render_with_liquid: false
---

Django 프로젝트가 2026-12-02에 Django 6.1.4, 6.0.11, 5.2.20 보안 릴리스를 공지했습니다. 동일 날짜에 공개된 이 릴리스들은 총 7개의 CVE를 다루며, Django 보안 정책 기준으로 high 2개, moderate 1개, low 4개로 분류됩니다[^1].[^1]

이 글은 취약점 자체 분석보다, **패치 적용 후 운영 정합성(특히 cache, session)**까지 포함해서 “사고 없이” 배포하는 런북에 초점을 둡니다. 같은 프레임워크라도 보안 패치를 운영에서 어렵게 만드는 지점이 반복되는데, Django는 특히 다음 4가지가 한 번에 겹치기 쉽습니다.

- 어떤 버전 계열(6.1 / 6.0 / 5.2 LTS)에 속하는지와, 그 계열의 “정확히 어디까지 올려야 하는지”를 잘못 맞추면 패치가 적용되지 않습니다[^2].[^2]
- 의존성 pin이 강할수록(특히 lockfile이 엄격할수록) “Django만 올리는 배포”가 생각보다 자주 실패합니다.
- 이번 공지에는 **기존 cached response가 자동으로 invalidation되지 않으니 clear하라**는 문장이 들어가 있습니다. 이 한 문장이 운영 난이도의 대부분입니다[^1].[^1]
- “패치가 끝”이 아니라, 배포 전후로 WAF/로그에서 탐지·헌팅 포인트를 잡아두지 않으면 연말 트래픽 시즌에 확인이 느슨해집니다.

참고로 국내 공지 관점에서는 KISA 보호나라&KrCERT/CC도 2026-12-04에 “Django 제품 보안 업데이트 권고”를 게시했고, 2026-12-02 릴리스에서 다룬 CVE-2026-124827, CVE-2026-132092 등을 영향/해결 버전 표로 정리했습니다[^3].[^4]

## 2026-12-02 보안 릴리스가 고친 것과 운영 영향도
이번 릴리스(6.1.4, 6.0.11, 5.2.20)는 동일한 CVE 묶음을 각 안정 브랜치에 backport한 형태입니다[^5][^6][^7].[^5]

운영 관점에서 내가 중요하게 보는 건 “우리 서비스가 실제로 이 코드 경로를 쓰나”와 “배포 후 뭘 무효화해야 안전하나”입니다. 아래는 취약점별로 런북에 바로 넣을 수 있도록 정리한 표입니다.

| CVE | Django 평가 | 대략적 성격 | 운영에서 확인할 것 | 배포 후 무효화/정리 |
|---|---:|---|---|---|
| CVE-2026-124827 | high | GeoDjango `RasterField`에 user-controlled `name` + non-default `driver` 지정 시 GDAL이 파일을 attacker-controlled location에 write 가능. driver에 따라 RCE 가능성 언급 | GeoDjango 사용 여부, PostGIS 사용 여부, `RasterField`가 admin/ModelForm/serializer로 “쓰기 가능”인지 | 코드 변경 없이도 패치로 기본 동작이 바뀜(`editable=False`). admin/폼 동작 변화 점검 필요 | 
| CVE-2026-132092 | high | 특정 조건(aliases 또는 key transform에 `%` 포함 등)에서 `__range`, `__in` lookup이 SQL injection 가능 | ORM query에서 alias/key transform을 동적으로 조합하는지, 특히 사용자 입력을 alias로 쓰는 패턴이 있는지 | DB는 직접 clear 대상은 아니지만, 배포 직후 error spike(lookup 검증 강화) 관찰 필요 |
| CVE-2026-115868 | moderate | `truncatechars_html` 및 `Truncator.chars(html=True)`에서 특정 입력 길이 조건일 때 HTML attribute context에서 XSS 가능 | 템플릿에서 `truncatechars_html`을 attribute 안쪽에 넣는지(주로 `title=`, `aria-label=`) | template fragment cache를 쓰면 해당 fragment를 재생성해야 함(명시적 clear 권장) |
| CVE-2026-125673 | low | request path에 `.`/`..` dot segment가 섞일 때 `build_absolute_uri()` 정규화 버그로 cache poisoning 가능. **기존 캐시는 invalidation되지 않으므로 clear 권고** | `UpdateCacheMiddleware`, `cache_page()` 사용 여부 + reverse proxy가 path를 어떻게 전달하는지 | **Django/Redis/Memcached/CDN 포함해 cache key가 될 수 있는 계층을 의도적으로 무효화** |
| CVE-2026-119642 | low | admin changelist에서 `pk` alias를 이용한 열거 가능(특정 OneToOneField PK 케이스) | admin에 민감 데이터가 있고 view permission 범위가 넓은지 | 특별한 clear보다는 권한 점검/로그 관찰 |
| CVE-2026-127929 | low | admin changelist에서 reverse relation 기반 열거 가능(특정 regression 언급) | 위와 동일 | 위와 동일 |
| CVE-2026-132809 | low | `OGRGeometry.wkb`에서 64-bit 환경에서 4GB 초과 geometry 처리 시 undersized buffer로 crash/UB 가능 | 매우 큰 geometry/raster를 다루는 배치/업로드가 있는지 | 배포 후 crash/worker restart 관찰 |

표의 내용 중 핵심은 두 가지입니다.

1) **cache poisoning(CVE-2026-125673)은 “패치만 배포하면 끝”이 아닙니다.** Django 공지 자체가 “Existing cached responses are not invalidated… clear caches”를 명시합니다[^1][^8].[^1]

2) GeoDjango가 걸려 있으면 high severity가 “코드 실행 가능성”으로 번역됩니다. 특히 `RasterField`가 `CharField` form field로 fallback 되면서 admin/ModelForm/쓰기 가능한 serializer 경로로 기본 도달 가능하다고 설명되어 있어, “우리 서비스는 GeoDjango 쓰지만 raster는 안 쓴다” 같은 낙관이 위험합니다[^1].[^1]

## 버전 계열 매칭: “Django 최신”이 아니라 “내가 속한 안정 브랜치의 패치”를 고릅니다
운영에서 가장 흔한 실수는 “최신 버전(6.1.4)로 올리자”가 아니라, **내 서비스가 이미 6.0 계열인데 6.1로 올려버리는** 케이스입니다. 이건 보안 패치의 범위를 넘어서 feature release 업그레이드가 되어버려서, 연말 트래픽 시즌에는 실패 확률이 급격히 올라갑니다.

2026-12-11 기준 Django 다운로드 페이지가 보여주는 supported series의 latest는 다음과 같습니다.

- 6.1 series: 6.1.4
- 6.0 series: 6.0.11
- 5.2 LTS series: 5.2.20

[^2][^2]

이번 보안 공지도 “Affected supported versions: main, 6.1, 6.0, 5.2”를 명시하고, 각 series에 대해 해당 patch release가 발행되었다고 정리합니다[^1].[^1]

여기서 런북의 결론은 단순합니다.

- 이미 6.1.x를 운영 중이면 6.1.4로 올립니다.
- 이미 6.0.x를 운영 중이면 6.0.11로 올립니다.
- 이미 5.2.x(LTS)를 운영 중이면 5.2.20으로 올립니다.
- 5.1 이하(또는 지원이 끝난 4.2 등)를 운영 중이면, 이 글의 런북만으로는 부족합니다. Django 보안 정책은 “지원 버전만 조사/패치한다”고 명시합니다[^9].[^9]

참고로 PyPI에도 6.1.4가 2026-12-02에 게시된 것이 확인됩니다[^10].[^10]

## “실제로 돌고 있는 Django 버전”을 확인하는 절차를 런북 앞에 둡니다
보안 패치는 “배포했다”가 아니라 “프로덕션 트래픽을 처리하는 프로세스가 새 wheel/새 image로 떠 있다”가 진짜 상태입니다. 특히 컨테이너/오토스케일 환경에서는 아래 같은 케이스가 자주 나옵니다.

- CI는 requirements를 올렸는데, 런타임은 base image layer 캐시 때문에 옛 wheel을 들고 있음
- sidecar/worker(예: Celery)가 웹보다 늦게 롤아웃되면서 버전이 섞임
- `pip`와 `python`이 다른 interpreter를 가리켜서, 확인 커맨드가 거짓 양성을 줌

런북에서는 확인을 “한 번”이 아니라 “세 지점”에서 합니다.

### 1) 빌드 산출물에서 확인 (wheel / lockfile)
가장 먼저 lockfile/requirements에 목표 버전이 들어갔는지 확인합니다.

- pip-tools를 쓰면 `requirements.txt`에 정확히 `Django==6.0.11` 같은 형태가 남습니다.
- Poetry/PDM을 쓰면 lockfile에서 `django`가 목표 버전인지 확인합니다.

이 단계의 목적은 “소스가 목표 버전을 지시한다”를 확보하는 것입니다.

### 2) 이미지 내부에서 확인 (컨테이너를 띄워서 import)
컨테이너 이미지가 만들어졌다면, 이미지 내부에서 확인합니다.

```bash
# image를 로컬에서 실행할 수 있는 환경이라는 가정

docker run --rm myapp-web:2026-12-11 \
  python -c "import django; print(django.get_version())"

docker run --rm myapp-web:2026-12-11 \
  python -c "from importlib.metadata import version; print(version('Django'))"
```

`django.get_version()`과 `importlib.metadata.version()`을 같이 찍는 이유는, 환경이 복잡할수록 “import는 됐는데 메타데이터는 다른 패키지 경로를 가리키는” 이상 상태를 빨리 잡기 위해서입니다.

### 3) 프로덕션 프로세스에서 확인 (pod/VM에 들어가서 확인)
쿠버네티스라면 최종 확인은 결국 `kubectl exec`입니다.

```bash
kubectl exec -it deploy/myapp-web -- \
  python -c "import django; print(django.get_version())"

kubectl exec -it deploy/myapp-worker -- \
  python -c "import django; print(django.get_version())"
```

여기서 웹/워커를 나눠 확인하는 것을 런북에 고정해두면, “웹만 패치되고 워커는 취약 버전” 같은 사고를 예방할 수 있습니다.

## 배포 전 코드/설정 점검: 취약점별로 ‘우리 서비스가 밟는 경로’만 빠르게 체크합니다
보안 공지의 7개 CVE를 전부 깊게 파는 건 연말 배포 리듬에서는 비효율적입니다. 대신 “내 서비스가 밟을 수 있는 경로인지”만 빠르게 판별하고, 판별 결과에 따라 배포 후 조치를 다르게 가져갑니다.

### GeoDjango RasterField 사용 여부 (CVE-2026-124827)
Django 공지는 `RasterField`에 raster definition을 assign할 때, user-controlled `name`과 non-default `driver`가 섞이면 GDAL이 파일을 쓰게 될 수 있다고 설명합니다. 그리고 `RasterField`가 admin/ModelForm/writable serializer로 기본 도달 가능했다고 명시합니다[^1][^5].[^1]

런북에서 나는 아래 3가지를 체크합니다.

- `django.contrib.gis`를 실제로 쓰는지
- 모델에 `RasterField`가 존재하는지
- admin/serializer/ModelForm에서 해당 필드를 write path로 열어두었는지

코드베이스가 크면 grep로 1차 스캔을 걸어두는 게 빠릅니다.

```bash
rg "RasterField" -S .
rg "django\.contrib\.gis" -S .
```

패치 이후에는 `RasterField`가 기본적으로 `editable=False`가 되어 ModelForm에서 제외되는 동작 변화가 있습니다[^1]. 운영에서는 “보안 패치가 폼 동작을 바꿨다”가 장애로 번역될 수 있으니, raster를 진짜로 입력받는 기능이 있으면 사전에 UI/관리자 플로우 테스트를 붙입니다.[^1]

### ORM lookup 패턴 스캔 (CVE-2026-132092)
공지에 따르면 `range`와 `in` lookups가 특정 조건에서 SQL injection 가능했고, 수정으로 `range` lookup은 RHS 값이 정확히 2개여야 한다고 합니다[^1][^11].[^1]

여기서 중요한 운영 포인트는 “패치 후에 숨겨져 있던 버그가 드러날 수 있다”입니다. 예를 들어 `__range`에 값 3개를 넣던 코드가 (정상 동작처럼 보이다가) 패치 이후 예외를 낼 수 있습니다.

런북에서는 아래처럼 스캔을 둡니다.

```bash
# 자주 나오는 lookup 패턴 1차 스캔
rg "__range" -S .
rg "__in" -S .

# annotate/alias/extra 같은 키워드가 나오면 수동 리뷰 우선순위
rg "annotate\(" -S .
rg "alias\(" -S .
```

이 스캔은 완전하지 않습니다. 대신 “배포 후 어떤 종류의 에러가 급증할 수 있는지”를 미리 상상할 수 있게 해줍니다.

### cache middleware / cache_page 사용 여부 (CVE-2026-125673)
이번 런북의 중심입니다. 공지에 따르면 `UpdateCacheMiddleware`와 `cache_page()`가 `build_absolute_uri()` 정규화 버그 때문에 cache poisoning에 노출될 수 있었고, 수정 후에도 **기존 cached response는 invalidation되지 않으니 clear하라**고 명시합니다[^1][^6].[^1]

런북에서는 코드에서 다음을 체크합니다.

- `django.middleware.cache.UpdateCacheMiddleware` / `FetchFromCacheMiddleware` 사용 여부
- `@cache_page(...)` 데코레이터 사용 여부
- CDN/리버스 프록시에서 path 정규화 규칙(특히 dot segment 처리)이 Django와 불일치할 여지가 있는지

캐시를 전혀 쓰지 않으면(또는 cache middleware/page cache를 안 쓰면) 이 CVE는 운영 조치의 우선순위가 내려갑니다. 반대로 page cache를 쓴다면 패치+캐시 무효화를 한 묶음으로 봐야 합니다.

## 배포 런북(1): 의존성 pin과 롤아웃을 “패치 단위”로 끝내는 절차
여기부터는 내가 실제로 쓰는 운영 런북 형태로 적습니다. (이 글의 체크리스트는 [Drupal 코어 보안 릴리스를 정기 배포 이벤트로 운영하기](https://daewooki.github.io/posts/drupal-core-security-release-rollout-playbook/)에서 다뤘던 방식과 유사한데, Django는 특히 cache invalidation을 런북 중앙에 둡니다.)

### 체크리스트 A — 브랜치/버전 선택
- [ ] 현재 프로덕션에서 돌아가는 Django의 major.minor(예: 6.0.x)를 확인합니다.
- [ ] 해당 series의 보안 패치 버전을 선택합니다: 6.1.4 / 6.0.11 / 5.2.20[^1][^2].[^1]

### 체크리스트 B — requirements/lock 갱신
핵심은 “Django만 정확히 올리고, 나머지는 의도적으로 최소 변경”입니다.

#### pip-tools 예시
```bash
# requirements.in에 Django를 명시적으로 pin
# Django==6.0.11

python -m pip install -U pip pip-tools

pip-compile --generate-hashes -o requirements.txt requirements.in
pip-sync requirements.txt

python -c "import django; print(django.get_version())"
```

#### Poetry 예시
```bash
poetry add "Django==6.0.11"
poetry lock
poetry install

poetry run python -c "import django; print(django.get_version())"
```

여기서 중요한 건 “transitive dependency가 바뀌면서 장애가 난다”를 피하기 위해, 팀이 평소 쓰는 lock 전략을 그대로 유지하는 것입니다. lock이 엄격한 팀은 오히려 이런 패치 배포에서 성공률이 높습니다(대신 lock 갱신이 실패하면 배포 자체가 막힙니다).

### 체크리스트 C — 테스트 범위를 ‘보안 패치에 맞게’ 재구성
이번 릴리스는 7개 CVE 중 2개가 high입니다. 내 경험상 이럴 때 테스트를 “전부 다”로 늘리면 연말에는 오히려 배포 창을 놓칩니다. 대신 아래를 우선합니다.

- (GeoDjango 사용 시) raster 입력/관리 UI 플로우 smoke test
- cache middleware/page cache 사용 시 cache hit path smoke test
- admin changelist 주요 모델 몇 개에 대한 기능 테스트(권한/필터/검색)

릴리스 노트 자체는 보안 이슈 외에도 일부 bugfix를 포함합니다[^7].[^7]

## 배포 런북(2): 패치 직후 반드시 하는 cache invalidation 설계
이번 공지에서 가장 운영 친화적인 문장이자 가장 무서운 문장이 이것입니다.

- “Existing cached responses are not invalidated, so users should clear any potentially affected caches after upgrading.”

[^1][^5][^1]

이 문장을 운영 런북으로 번역하면 다음과 같습니다.

- 패치 배포 전에 cache invalidation 방식을 결정합니다.
- 배포 창에 cache invalidation을 포함합니다.
- invalidation이 “어디까지”인지(앱 캐시만? CDN까지?)를 체크리스트로 고정합니다.

내가 선호하는 접근은 두 가지입니다.

1) 가능하면 cache storage를 flush하지 않고 **key prefix/version을 bump**해서 논리적으로 무효화합니다.
2) 어쩔 수 없이 delete/flush해야 하면, shared Redis/Memcached에서 blast radius를 최소화하는 절차를 둡니다.

### Cache 무효화 범위를 분해합니다
Django를 운영하면 캐시가 한 계층이 아닌 경우가 많습니다.

- Django cache backend(예: Redis/Memcached)
- Django per-site cache middleware(`UpdateCacheMiddleware`)
- `cache_page()`로 만든 view-level cache
- template fragment cache
- CDN cache / reverse proxy cache

CVE-2026-125673은 “request path dot segment 정규화”와 “캐시 키”가 얽힙니다. 그래서 내가 보는 invalidate 범위는 “Django 내부 캐시만”으로 끝나지 않습니다. Django가 만든 cache key가 upstream cache key에 영향을 주는 구성(예: upstream이 origin의 header/URL 조합을 키로 삼는 경우)이면, upstream cache도 함께 날아가야 정합성이 맞습니다.

### 체크리스트 D — 캐시 무효화 방식 선택(권장 순서)
- [ ] Redis/Memcached가 서비스 전용인지(shared인지) 확인합니다.
- [ ] shared라면 flush는 금지하고 prefix bump를 기본으로 잡습니다.
- [ ] prefix bump가 어려우면, prefix 기반 delete(키 스캔 삭제)를 사용합니다.
- [ ] 마지막 수단으로 flushdb/flushall을 선택합니다(운영 위험을 문서화하고 승인 라인을 둡니다).

### Prefix bump 패턴: “삭제하지 말고 버전을 올립니다”
Django cache는 설정에서 key prefix나 versioning을 걸 수 있습니다. 런북에서 내가 원하는 건 “이번 배포에서 cache를 비우는 행위”가 Redis 운영 이슈로 확장되지 않는 것입니다.

예시(개념 코드):

```python
# settings.py
CACHES = {
    "default": {
        "BACKEND": "django.core.cache.backends.redis.RedisCache",
        "LOCATION": "redis://redis:6379/0",
        "KEY_PREFIX": "myapp:v20261202",  # 배포마다 변경
    }
}

# cache middleware를 쓴다면 별도 prefix를 분리하는 것도 고려합니다.
CACHE_MIDDLEWARE_KEY_PREFIX = "pagecache:v20261202"
```

이 방식은 무효화가 즉시 적용되고, rollback을 해도 “이전 prefix를 다시 쓰면” 캐시를 되살릴 수도 있습니다(물론 cache poisoning 가능성을 생각하면 rollback 전략은 따로 설계해야 합니다).

### Prefix 기반 delete 패턴: shared cache에서 flush를 피합니다
shared Redis에서 `FLUSHDB`는 사고로 이어질 확률이 높습니다. 그래서 prefix를 강제하고, 런북에는 “prefix로 스캔해서 지운다”를 넣어둡니다.

```bash
# 위험: 키가 많으면 오래 걸립니다. 배포 창에 포함시키려면 사전 리허설이 필요합니다.
# SCAN은 cursor 기반이므로 반복 실행 형태가 됩니다.

PREFIX="pagecache:v202611"

# redis-cli --scan은 환경에 따라 지원이 다릅니다.
redis-cli -h redis -p 6379 --scan --pattern "${PREFIX}*" | \
  xargs -r redis-cli -h redis -p 6379 del
```

이 커맨드는 “대충 되는 예시”가 아니라, 실제로 운영에 넣을 수는 있지만 주의점이 명확합니다.

- 키가 많으면 삭제가 길어지고, 배포 창이 길어집니다.
- 삭제 중에도 트래픽이 들어오면 키가 다시 생깁니다.

그래서 나는 연말 트래픽 시즌에서는 prefix bump를 더 선호합니다.

### CDN / reverse proxy cache 무효화까지 포함합니다
Django 공지는 “potentially affected caches”라고만 말합니다[^1].[^1]

운영에서는 이를 “Django의 local cache store”로 축소하면, dot segment로 유입된 오염된 콘텐츠가 CDN에 남을 수 있습니다. CDN 무효화는 비용/지연/리스크가 크니, 런북에 최소한 아래 2개 결정을 미리 둡니다.

- (결정 1) 이번 배포에서 CDN purge를 할지 말지(전체 purge vs path purge)
- (결정 2) purge를 한다면 “정확히 어느 path 범위”를 날릴지

서비스마다 다르기 때문에 범용 정답은 없지만, 적어도 purge를 배포 이벤트의 일부로 취급해야 한다는 것만은 고정합니다.

## 배포 런북(3): session/SECRET_KEY rotation은 ‘필수’가 아니라 ‘조건부’로 둡니다
이번 7개 CVE는 cache poisoning, admin info leak, GeoDjango file-write, SQL injection 등이어서 “패치만으로 원칙적으로 충분”합니다. 그럼에도 런북에서 session/키 rotation을 다루는 이유는 두 가지입니다.

- cache clear를 하다 보면 session이 같은 store에 섞여 있는 경우가 많고, 그때 사용자 로그아웃/인증 실패가 발생합니다.
- high severity 이슈(파일 write/RCE 가능성 언급, SQL injection)는 “혹시 이미 뚫렸나?”라는 질문을 부르고, 이 질문이 나오면 키 rotation은 운영 의제로 올라옵니다.

Django 문서에는 `SECRET_KEY`가 무엇을 무효화하는지와, rotation을 위해 `SECRET_KEY_FALLBACKS`를 쓰는 방법이 명시되어 있습니다[^12][^13].[^12]

특히 문서가 명시하는 `SECRET_KEY` 영향 범위는 운영에서 굉장히 큽니다.

- cache backend가 아닌 session backend를 쓰는 경우 session 전체
- cookie message storage
- password reset token
- cryptographic signing 전반

[^12][^12]

즉, `SECRET_KEY`를 무심코 바꾸면 대규모 로그아웃/토큰 무효화/비밀번호 재설정 링크 무효화가 발생합니다.

### 체크리스트 E — session/키 조치 의사결정
- [ ] 이번 취약점에 대해 “실제 공격 징후”가 있는가? (아래 WAF/로그 섹션과 함께 판단)
- [ ] session store가 cache store와 분리되어 있는가?
- [ ] `SECRET_KEY` rotation을 하면 비즈니스적으로 감당 가능한가? (대규모 로그아웃, CS 대응)

내 기준에서,

- “패치 적용 전 공격 징후가 없다”면: session/키 rotation은 보통 하지 않습니다.
- “공격 징후가 있고, 침해 가능성이 실재한다”면: `SECRET_KEY_FALLBACKS`를 포함한 rotation을 검토합니다.

### `SECRET_KEY_FALLBACKS`로 ‘단절’이 아니라 ‘전환’으로 회전합니다
문서가 제안하는 rotation 방식은 “새 키를 `SECRET_KEY`로 두고, 예전 키를 `SECRET_KEY_FALLBACKS`에 넣어 일정 기간 검증을 허용한 뒤 제거”입니다[^12].[^12]

```python
# settings.py (예시)
SECRET_KEY = os.environ["CURRENT_SECRET_KEY"]
SECRET_KEY_FALLBACKS = [
    os.environ["OLD_SECRET_KEY"],
]
```

이 방식은 즉시 전부 로그아웃시키지 않고 점진적으로 오래된 서명을 만료시킬 수 있습니다. 다만 fallback key가 많아질수록 서명 검증 비용이 늘어난다는 점도 문서에 경고되어 있습니다[^12].[^12]

### session clear를 한다면, 범위를 명시합니다
session clear는 기술적으로는 쉽고 운영적으로는 어렵습니다. “유저를 로그아웃시키는 작업”이기 때문입니다.

- DB session backend면 `django_session` 테이블 정리(또는 `clearsessions`)로 제어합니다.
- cache 기반 session이면 cache invalidation과 같은 문제를 공유합니다.

이 글의 주제는 “무조건 session을 날려라”가 아니라, cache clear를 설계할 때 session이 섞여 있으면 어떤 영향이 있는지까지 런북에 써두는 것입니다.

## WAF/로그 기반 탐지: 취약점별로 ‘연말에 현실적으로 보는 시그널’만 고릅니다
보안 패치를 배포하면 팀의 심리가 “이제 끝”으로 기울기 쉽습니다. 하지만 운영팀 관점에서 더 중요한 건 “패치 전후로 공격이 있었는지/있는지”를 짧은 시간 안에 판단하는 것입니다.

이번 묶음에서 내가 우선순위를 두는 탐지 포인트는 두 가지입니다.

1) dot segment(`./`, `../`)가 들어간 path 요청이 갑자기 늘어나는지
2) admin changelist에서 비정상적으로 반복되는 querystring 패턴이 있는지

### (1) dot segment path 요청 탐지 (CVE-2026-125673)
취약점 설명 자체가 request path의 `.`/`..` dot segment를 전제로 합니다[^1][^8].[^1]

그래서 최소 탐지는 단순합니다.

- raw request line에서 `/./`, `/../` 또는 URL-encoded 변종이 있는지 집계

이게 곧 exploit 확정은 아닙니다. 하지만 “캐시 키를 교란하려는” 트래픽이 들어오는지 감을 잡는 데는 충분합니다. 연말 트래픽 시즌에는 정교한 탐지보다 이런 단순 집계가 더 유효한 경우가 많습니다.

WAF 룰은 서비스마다 다르지만, 운영 런북에는 적어도 “dot segment 요청은 비정상 트래픽 후보”로 태깅해서, 배포 전 7일과 배포 후 7일을 비교하는 절차를 둡니다.

### (2) admin changelist의 반복 필터/검색 요청 (CVE-2026-119642, CVE-2026-127929)
두 CVE는 공통적으로 “admin changelist에서 staff user가 querystring을 조작해 열거(enumeration)할 수 있었다”는 류입니다[^1].[^1]

여기서 런북에 넣는 현실적인 포인트는 다음입니다.

- `/admin/.../` 경로에서 동일 계정이 짧은 시간에 필터 파라미터를 바꿔가며 반복 호출하는 패턴
- referer 없이 admin list를 반복해서 긁는 패턴

이건 외부 공격자보다 내부 계정 탈취/오남용 탐지에 더 가깝습니다. 그래서 연말에는 “권한이 넓은 staff 계정의 세션 보호(2FA, IP 제한 등)”까지 같이 점검하는 편이 낫습니다.

## 배포 후 검증: 버전/캐시/보안 체크를 ‘관측 가능한 출력’으로 남깁니다
배포 후 검증은 말로 “확인했다”가 아니라, 로그/대시보드/티켓에 남길 수 있어야 합니다.

### 체크리스트 F — 배포 직후 30분 내 확인
- [ ] 웹/워커/스케줄러 등 트래픽 처리 프로세스에서 Django 버전 문자열을 채증합니다(앞의 `kubectl exec` 등).
- [ ] cache invalidation이 실제로 수행되었는지 확인합니다(prefix가 바뀌었는지, purge 작업이 성공했는지).
- [ ] 에러율을 봅니다. 특히 ORM 쿼리 예외(lookup RHS 검증 강화)와 admin 관련 500이 튀는지 확인합니다.

### `manage.py check --deploy`는 배포 파이프라인에 붙여둡니다
Django 문서는 배포 전 체크로 `manage.py check --deploy`를 제안합니다[^13].[^13]

보안 릴리스 배포 때 이걸 다시 강조하는 이유는 단순합니다. 연말에는 환경변수/시크릿/설정이 흔들리기 쉽고, cache clear나 키 변경(특히 `SECRET_KEY` 회전)을 했다면 보안 관련 설정이 같이 흔들릴 가능성이 커집니다.

런북에는 최소한 다음을 고정합니다.

```bash
python manage.py check --deploy --settings=config.settings.production
```

## 롤백을 런북에서 분리합니다: cache clear가 들어가면 롤백이 ‘그냥’ 되지 않습니다
cache poisoning 계열 대응에서 롤백은 특히 조심해야 합니다.

- 패치 적용 후 cache를 무효화했는데, 롤백으로 취약 버전으로 돌아가면 “취약 코드 + 새 캐시” 조합이 됩니다.
- 반대로 롤백을 하면서 예전 캐시를 되살리면(예: prefix를 되돌리면) “오염된 캐시”를 되살릴 수도 있습니다.

그래서 런북에는 롤백을 배포와 같은 레벨의 “별도 이벤트”로 둡니다.

- 롤백이 필요해지면, 취약점 관점(특히 CVE-2026-125673)에서 허용 가능한지 먼저 판단합니다.
- 롤백이 불가피하면, 롤백 이후에도 dot segment 트래픽/캐시 적중률/비정상 응답을 더 강하게 모니터링하도록 런북을 바꿉니다.

## 운영 판단 정리: 이번 릴리스는 ‘패치+캐시 무효화’를 한 작업으로 묶어야 합니다
2026-12-02 Django 보안 릴리스는 high severity가 포함된 전형적인 “즉시 업그레이드” 케이스입니다[^1][^2].[^1]

그런데 운영 난이도를 만드는 핵심은 CVE-2026-125673의 특성입니다. Django가 직접 “기존 cached response는 자동으로 invalidation되지 않는다”고 말했기 때문에, 이 배포는 “Django만 올리는 배포”가 아니라 **패치와 캐시 무효화를 묶은 배포**로 취급해야 안전합니다[^6][^1].[^6]

세션/키 회전은 이번 공지의 필수 조치는 아니지만, cache clear의 여파(로그아웃)와 침해 의심 시나리오를 고려하면 런북에 조건부 절차로 들어가야 합니다. 특히 `SECRET_KEY_FALLBACKS`를 이용한 회전은 Django 문서가 공식적으로 제시하는 방식이므로, 침해 대응까지 포함하는 조직이라면 런북에 넣어두는 편이 운영적으로 안정적입니다[^12][^13].[^12]

## 참고 자료
- [Django security releases issued: 6.1.4, 6.0.11, and 5.2.20](https://www.djangoproject.com/weblog/2026/dec/02/security-releases/)
- [Download Django (Supported Versions)](https://www.djangoproject.com/download/)
- [Django 6.1.4 release notes](https://docs.djangoproject.com/en/dev/releases/6.1.4/)
- [Django 6.0.11 release notes](https://docs.djangoproject.com/en/dev/releases/6.0.11/)
- [Django 5.2.20 release notes](https://docs.djangoproject.com/en/dev/releases/5.2.20/)
- [Django’s security policy](https://docs.djangoproject.com/en/6.1/internals/security/)
- [Django 6.0 settings: SECRET_KEY and SECRET_KEY_FALLBACKS](https://docs.djangoproject.com/en/6.0/ref/settings/)
- [Deployment checklist (Django 6.1)](https://docs.djangoproject.com/en/6.1/howto/deployment/checklist/)
- [KISA 보호나라&KrCERT/CC: Django 제품 보안 업데이트 권고](https://www.krcert.or.kr/kr/bbs/view.do?bbsId=B0000133&menuNo=205020&nttId=73299)
- [Red Hat Bugzilla: CVE-2026-125673](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2026-125673)
- [Red Hat Bugzilla: CVE-2026-132092](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2026-132092)
- [Django 6.1.4 on PyPI](https://pypi.org/project/Django/6.1.4/)

[^1]: <https://www.djangoproject.com/weblog/2026/dec/02/security-releases/>
[^2]: <https://www.djangoproject.com/download/>
[^3]: <https://www.krcert.or.kr/kr/bbs/view.do?bbsId=B0000133&menuNo=205020&nttId=73299>
[^4]: <https://www.krcert.or.kr/kr/bbs/view.do?bbsId=B0000133&categoryCode=&menuNo=205020&nttId=73299&pageIndex=1&searchCnd=&searchWrd=>
[^5]: <https://docs.djangoproject.com/en/dev/releases/6.0.11/>
[^6]: <https://docs.djangoproject.com/en/dev/releases/5.2.20/>
[^7]: <https://docs.djangoproject.com/en/dev/releases/6.1.4/>
[^8]: <https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2026-125673>
[^9]: <https://docs.djangoproject.com/en/6.1/internals/security/>
[^10]: <https://pypi.org/project/Django/6.1.4/>
[^11]: <https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2026-132092>
[^12]: <https://docs.djangoproject.com/en/6.0/ref/settings/>
[^13]: <https://docs.djangoproject.com/en/6.1/howto/deployment/checklist/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
