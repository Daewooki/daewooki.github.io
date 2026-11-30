---
title: "WordPress RC에서 플러그인·테마 호환성 체크포인트 설계"
description: "WordPress 7.2 RC3를 기준으로, 회귀가 많이 나는 영역을 우선순위화하고 e2e·시각 회귀·DB 마이그레이션을 최소 세트로 묶어 CI 체크포인트로 굳히는 방법을 정리합니다."
date: 2026-11-30 16:41:46 +0900
categories: ["Backend", "WordPress"]
tags: ["wordpress", "ci", "e2e-testing", "visual-regression", "playwright", "php-matrix"]
render_with_liquid: false
---

## RC3를 릴리스 전 체크포인트로 고정해야 하는 이유

WordPress 7.2 RC3는 2026-11-24에 공개됐고, 최종 릴리스 예정일은 2026-12-08로 공지돼 있습니다.[^1] 이 구간은 기능을 새로 탐색하는 시간이라기보다, 조직이 “업그레이드로 인해 깨질 것”을 실제로 찾아낼 수 있는 마지막 구간에 가깝습니다. RC 단계에서의 테스트 요청은 대개 늦게 오고 급합니다. 그때마다 사람 손으로 체크리스트를 돌리면, 결과는 남지 않고 다음 릴리스에 재사용되지 않습니다.

그래서 RC 테스트를 **릴리스 전 체크포인트**로 격상시키는 쪽이 실전적입니다. 체크포인트라는 말에는 두 가지 의미를 같이 담습니다.

1) RC에서 한 번 통과하면, GA(정식 릴리스)에서도 같은 형태의 실패를 다시 겪지 않게 만드는 것
2) RC에서 실패하면, “업그레이드 보류/패치/롤백” 같은 운영 의사결정이 CI 결과만으로도 가능한 것

내 경우 이 접근을 Grafana나 systemd 같은 프로젝트의 패치 업그레이드/안정 릴리스 정책에서 가져와 WordPress에도 그대로 적용합니다.
- [Grafana 패치 업그레이드 검증 자동화 설계](https://daewooki.github.io/posts/grafana-patch-upgrade-automation/)
- [systemd 안정 릴리스와 운영 기준: 백포트 vs 자체 업그레이드](https://daewooki.github.io/posts/systemd-stable-backport-vs-upgrade-policy/)
- [Discourse 월간 릴리스에 맞춘 셀프호스팅 업그레이드 운영](https://daewooki.github.io/posts/discourse-monthly-release-selfhost-upgrade-automation/)

WordPress 7.2 RC3 공지에서 특히 눈여겨볼 대목은 두 가지입니다.

- RC2가 별도로 보이지 않았던 이유: WordPress 7.1.5의 변경이 7.2 RC2에 동시 적용됐다고 명시돼 있습니다.[^1] 즉, RC1→RC3 사이의 “추가 변경”이 생각보다 넓을 수 있습니다.
- 테스트 방법이 WP-CLI까지 공식으로 안내됩니다. `wp core update --version=7.2-RC3`가 공지 본문에 포함돼 있습니다.[^1] RC 테스트가 “개발자 로컬에서 잠깐”이 아니라 자동화 파이프라인에 들어오길 기대하는 신호로 봅니다.

이 글은 코어 변경점 나열 대신 테스트 설계에 초점을 둡니다.

- (1) RC3 시점에서 회귀가 많이 나는 영역을 우선순위화하는 방법
- (2) e2e/시각 회귀/DB 마이그레이션을 최소 세트로 묶는 방법
- (3) 프로덕션과 동일한 PHP/DB 조합 매트릭스를 운영하는 방법

## 7.2에서 회귀가 잘 터지는 경계면을 우선순위화하는 법

우선순위는 기능 중요도보다 “깨졌을 때 탐지 난이도”와 “깨지는 방식의 다양성”이 더 중요합니다. WordPress 업그레이드에서 위험한 회귀는 보통 아래 조건을 동시에 만족합니다.

- 플러그인/테마가 DOM/CSS selector나 내부 구현에 기대고 있다
- REST schema가 살짝 바뀌어도 클라이언트가 조용히 오동작한다
- 캐시/리라이트처럼 환경 의존적이다 (로컬에서는 멀쩡, 프로덕션에서만 터짐)
- DB/스토리지처럼 “부분 실패”가 생긴다 (성공으로 보이지만 데이터가 깨짐)

WordPress 7.2 Field Guide를 읽고 나면, 7.2는 특히 이런 경계면 변화가 많습니다.[^2]

여기서부터는 “우리 코드가 어디에 걸쳐 있나” 기준으로 회귀 영역을 6개 버킷으로 나눠 점수를 매기는 방식이 효율적입니다.

### 1) Editor/Block Editor: UI 컴포넌트·스타일링·Inspector 구조

7.2 Field Guide의 Editor 섹션은 테스트 우선순위를 정하기 좋게 힌트를 직접 줍니다.

- Options/View 메뉴가 `@wordpress/ui`의 `Menu` 컴포넌트로 교체됐고, selector/markup에 의존하는 테스트는 재검토하라고 경고합니다.[^2]
- `@wordpress/components`가 Emotion에서 SCSS Modules로 마이그레이션 완료됐습니다. Emotion 기반의 class name이나 런타임 동작에 기대던 플러그인이면 회귀 확률이 높습니다.[^2]
- CSS module class name collision 방지를 위해 `@wordpress/*` 패키지들의 빌드 프로세스가 바뀌었고, 플러그인이 번들링한 패키지를 업데이트하라고 버전까지 찍어 줍니다.[^2]
- Inspector가 DataForm 기반으로 재구성되면서 “DOM 조작으로 패널을 끼워 넣던” 방식의 플러그인은 구조적으로 불리해졌습니다. Field Guide 자체가 “DOM 조작 대신 API를 쓰라”는 방향을 반복합니다.[^2]

Editor 쪽 회귀는 크게 두 종류로 터집니다.

1) 기능은 동작하지만 UI가 깨진다: CSS module 충돌, className 변화, 메뉴 구조 변화
2) 기능 자체가 비활성화된다: deprecated prop 제거(`__experimentalGroup` 제거 등), event handler 전달 방식 변경

7.2에서 `__experimentalGroup` prop 제거는 Misc Editor Changes dev note로도 명시돼 있습니다.[^3] 이건 “렌더는 되는데 원래 패널이 아니라 기본 그룹으로 떨어져” QA가 발견하기 가장 애매한 유형입니다.

### 2) Interactivity API: 지시자 문법과 hydration 경계

Interactivity API는 7.2에서 세 가지 큰 변화가 있고, 그중 두 개는 회귀 형태가 치명적입니다.

- 새 `data-wp-html` 지시자 추가
- `core/router`의 navigation state 신호 변경
- deprecated 동작 제거(특히 `data-wp-ignore`, 두 개 하이픈 unique id, 함수 부정 표기)[^4]

여기서 회귀가 위험한 이유는 “프로덕션에서는 조용히 멈춘다”는 점입니다. 예를 들어 `data-wp-on--click--counter` 같은 패턴은 7.2에서 이벤트명이 달라져 클릭이 먹지 않을 수 있는데, 개발 모드가 아니면 경고도 못 보고 기능만 죽습니다.[^4]

따라서 Interactivity API 관련 플러그인은 e2e에서 사용자 액션 기반으로 반드시 커버해야 합니다. 정적 분석(grep)로 위험 패턴을 잡는 것도 효과가 좋습니다. (아래 CI 섹션에서 같이 묶습니다.)[^4]

### 3) REST API: schema 변화 + CORS 헤더 제어

REST는 “응답이 오긴 오는데 클라이언트가 다르게 해석”하는 회귀가 많습니다. 7.2 REST API dev note에서 바로 그런 케이스가 나옵니다.

- `/wp/v2/comments`의 `status` 파라미터가 단일 문자열에서 배열로 바뀝니다. sanitization 이후 `$request['status']`는 항상 배열이라고 명시돼 있습니다.[^5]
- CORS `Access-Control-Allow-Methods` 헤더를 제어할 수 있는 `rest_allowed_cors_methods` filter가 추가됩니다. 또한 response에서 세팅한 값을 더 이상 버리지 않는다고 명시돼 있습니다.[^5]

comments endpoint status 변경은 플러그인/테마보다는 headless/SPA, 관리자 도구, moderation 도구에서 자주 터집니다. 특히 `if ( 'hold' === $request['status'] )` 같은 코드가 있으면 7.2에서 매치가 영원히 안 됩니다.[^5]

CORS는 더 미묘합니다. 브라우저 preflight에서만 영향이 있고, 서버-서버 호출은 무시합니다. dev note도 “permission check가 아니다”라고 못 박습니다.[^5] 즉, RC 테스트에서는 “보안 강화 여부”가 아니라 “기존 헤더 조작 플러그인이 충돌 없이 돌아가나”를 봐야 합니다.

### 4) Database: sql_mode와 WordPress가 전제로 하는 escaping

7.2는 DB 레벨에서 꽤 중요한 변경이 하나 있습니다. `NO_BACKSLASH_ESCAPES`가 기본적으로 꺼지도록(정확히는 wpdb가 세션에서 제거하도록) 바뀝니다.[^6]

이 변경은 대부분의 사이트에선 “오히려 정상화”지만, 아래 상황에서는 회귀로 보일 수 있습니다.

- 운영 DB 서버가 글로벌로 `NO_BACKSLASH_ESCAPES`를 켜 둔 환경에서, 플러그인/테마가 그 전제에 맞춰서 SQL을 작성해 둔 경우
- `LIKE` escaping을 잘못 다루는 커스텀 쿼리(예: `\%` 같은 패턴)에 의존하는 경우
- plugins에서 DB 연결 직후 세션 값을 조작하려는 경우 (WordPress는 플러그인 로딩 전에 DB 연결을 만들기 때문에 타이밍이 맞지 않습니다)

공식 dev note는 “WordPress는 DB 연결 시 `wpdb::set_sql_mode()`가 세션의 sql_mode에서 `NO_BACKSLASH_ESCAPES`를 제거한다”, “플러그인 로딩 전에 연결되므로 필요하면 `db.php` drop-in에서 `incompatible_sql_modes` filter를 써라”고 설명합니다.[^6]

이건 RC 테스트에서 “DB 마이그레이션”에 반드시 포함돼야 하는 항목입니다. 스키마 마이그레이션만 돌리고 끝내면 놓치기 쉽습니다.

### 5) Rewrite/Cache: `/random/` 리다이렉트는 캐시와 충돌하기 쉽다

7.2는 `/random/` 엔드포인트를 추가합니다. 공개 dev note에서 on-by-default, rewrite/WP/WP_Query 기반이라고 명시돼 있습니다.[^7] 또한 Make/Test의 7.2 테스트 가이드에는 이 기능을 별도 섹션으로 빼고 테스트 스텝과 기대 동작(302 redirect, 랜덤성, 404 케이스 등)을 써 둡니다.[^8]

캐시 관점에서 `/random/`은 특히 위험합니다.

- page cache가 302 응답을 캐시하면, 랜덤이 고정됩니다.
- 랜덤 대상이 외부 host permalink인 경우 redirect가 스킵되고 200으로 떨어질 수 있다는 논의도 있습니다.[^9]

즉, RC 테스트에서 “기능 동작”만 보면 통과인데, 프로덕션 캐시 계층에서는 랜덤이 랜덤이 아니게 되는 전형적인 회귀가 나옵니다. 그래서 이 기능은 캐시가 있는 환경(또는 캐시를 흉내 낸 환경)에서 테스트하는 게 맞습니다.

### 6) PHP 8.6: 코어는 맞췄고, 플러그인이 따라와야 한다

WordPress and PHP 8.6 dev note는 2026-11-19에 PHP 8.6이 릴리스됐고, WordPress 7.2는 Beta 5 시점부터 PHP 8.6과 fully compatible이라고 설명합니다. 또한 minimum supported PHP는 7.4로 유지된다고 명시돼 있습니다.[^10]

여기서 핵심은 “코어가 돌아간다”와 “플러그인이 안전하다”는 다르다는 점입니다. dev note가 Action required를 직접 씁니다.

- 플러그인이 stream wrapper를 등록한다면 `stream_flush()`를 구현하라고 요구합니다. 구현이 없으면 PHP 8.6에서 `fclose()`/`file_put_contents()`/`copy()`가 실패로 떨어질 수 있습니다.[^10]
- GD 기반 이미지 flip이 PHP 8.6의 GD 업데이트로 깨져서, WordPress가 `imageflip()`으로 바꿨다는 설명도 있습니다.[^10]

미디어 업로드/변환/썸네일 생성 같은 경로는 플러그인(특히 오프로드 S3, 이미지 최적화, CDN)과 엮이기 쉬워서 RC에서 회귀 빈도가 높습니다. RC3 공지에서도 media handling 관련 fix를 따로 언급합니다.[^1]

## e2e + 시각 회귀 + DB 마이그레이션을 최소 세트로 묶는 법

여기서 목표는 “테스트를 많이”가 아니라, RC를 체크포인트로 삼을 수 있는 최소 세트를 만드는 것입니다. 최소 세트의 조건을 나는 이렇게 둡니다.

- e2e가 실패하면: 사용자 기능이 깨졌다고 말할 수 있어야 한다
- visual regression이 실패하면: QA가 재현 없이도 어디가 바뀌었는지 바로 볼 수 있어야 한다
- DB 마이그레이션이 실패하면: 업그레이드를 멈춰야 하는 근거가 남아야 한다

그리고 이 세 가지는 독립적으로 실행되지 않고, **한 번의 환경 프로비저닝**으로 같이 돌아가야 합니다. RC 구간은 시간과 비용이 가장 부족합니다.

아래 예시는 “RC3를 팀 단위 체크포인트로 굳히는” 데 필요한 정도의 현실적인 템플릿입니다.

### 실행 환경: Docker + WP-CLI + Playwright

- Docker/Compose로 WordPress + DB를 띄웁니다.
- WordPress 코어는 RC3 tarball을 직접 다운로드해 고정합니다.
- WP-CLI로 설치/업데이트/DB 점검을 자동화합니다.
- Playwright로 e2e와 스크린샷을 동시에 잡습니다.

WordPress 7.2 RC3 패키지는 WordPress release archive에 등재돼 있습니다.[^11] 바이너리는 도구가 직접 열진 못하지만, 다운로드 URL은 아래처럼 고정할 수 있습니다(코드 블록 내에서만 URL을 직접 씁니다).

```bash
# WordPress 7.2 RC3 archive (from wordpress.org/download/releases)
# https://wordpress.org/wordpress-7.2-RC3.tar.gz
# https://wordpress.org/wordpress-7.2-RC3.zip
```

### 레포 구조 예시

```text
wp72-rc-checkpoint/
  docker/
    Dockerfile
    entrypoint.sh
  compose.yaml
  scripts/
    provision.sh
    migrate-from-71.sh
    assert-sql-mode.sh
  e2e/
    package.json
    playwright.config.ts
    tests/
      smoke-admin-editor.spec.ts
      smoke-random-redirect.spec.ts
      smoke-rest-comments.spec.ts
  .github/workflows/wp-rc-checkpoint.yaml
```

### Dockerfile: RC3 코어를 컨테이너에 고정

여기서는 apache 기반을 쓰되(단순화 목적), PHP 버전은 build arg로 바꿀 수 있게 둡니다.

```dockerfile
# docker/Dockerfile
ARG PHP_VERSION=8.2
FROM php:${PHP_VERSION}-apache

# System deps
RUN apt-get update \
  && apt-get install -y --no-install-recommends \
     curl ca-certificates tar gzip unzip mariadb-client \
  && rm -rf /var/lib/apt/lists/*

# PHP extensions commonly needed by WordPress
RUN docker-php-ext-install mysqli \
  && docker-php-ext-install opcache

# WP-CLI
RUN curl -sSLo /usr/local/bin/wp https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar \
  && chmod +x /usr/local/bin/wp \
  && wp --info

# WordPress core (RC3 pinned)
ARG WP_TARBALL_URL=https://wordpress.org/wordpress-7.2-RC3.tar.gz
RUN curl -fsSL "$WP_TARBALL_URL" -o /tmp/wp.tgz \
  && tar -xzf /tmp/wp.tgz -C /var/www \
  && rm /tmp/wp.tgz \
  && rm -rf /var/www/html \
  && mv /var/www/wordpress /var/www/html

# Apache config
RUN a2enmod rewrite headers expires

COPY docker/entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]
CMD ["apache2-foreground"]
```

엔트리포인트에서 `wp-config.php`를 환경변수로 생성합니다.

```bash
# docker/entrypoint.sh
set -euo pipefail

if [ ! -f /var/www/html/wp-config.php ]; then
  cat > /var/www/html/wp-config.php <<'PHP'
<?php

define( 'DB_NAME', getenv('WORDPRESS_DB_NAME') );
define( 'DB_USER', getenv('WORDPRESS_DB_USER') );
define( 'DB_PASSWORD', getenv('WORDPRESS_DB_PASSWORD') );
define( 'DB_HOST', getenv('WORDPRESS_DB_HOST') );
define( 'DB_CHARSET', 'utf8mb4' );
define( 'DB_COLLATE', '' );

$table_prefix = 'wp_';

define( 'WP_DEBUG', getenv('WP_DEBUG') ? true : false );
define( 'SCRIPT_DEBUG', getenv('SCRIPT_DEBUG') ? true : false );

define( 'ABSPATH', __DIR__ . '/' );
require_once ABSPATH . 'wp-settings.php';
PHP

  chown -R www-data:www-data /var/www/html
fi

exec "$@"
```

### Compose: DB 이미지와 PHP 버전을 갈아끼우는 형태

```yaml
# compose.yaml
services:
  db:
    image: ${DB_IMAGE:-mariadb:10.11}
    environment:
      MARIADB_DATABASE: wp
      MARIADB_USER: wp
      MARIADB_PASSWORD: wp
      MARIADB_ROOT_PASSWORD: root
    ports:
      - "3306:3306"
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-proot"]
      interval: 3s
      timeout: 3s
      retries: 60

  wp:
    build:
      context: .
      dockerfile: docker/Dockerfile
      args:
        PHP_VERSION: ${PHP_VERSION:-8.2}
        WP_TARBALL_URL: ${WP_TARBALL_URL:-https://wordpress.org/wordpress-7.2-RC3.tar.gz}
    depends_on:
      db:
        condition: service_healthy
    environment:
      WORDPRESS_DB_NAME: wp
      WORDPRESS_DB_USER: wp
      WORDPRESS_DB_PASSWORD: wp
      WORDPRESS_DB_HOST: db
      WP_DEBUG: "1"
      SCRIPT_DEBUG: "1"
    ports:
      - "8080:80"
```

### 프로비저닝: 설치 + 플러그인/테마 활성화 + 기본 데이터

RC 체크포인트에서 프로비저닝은 “빠르게, 실패하면 바로 멈추게”가 중요합니다.

```bash
# scripts/provision.sh
set -euo pipefail

BASE_URL=${BASE_URL:-http://localhost:8080}
ADMIN_USER=${ADMIN_USER:-admin}
ADMIN_PASS=${ADMIN_PASS:-adminpass}
ADMIN_EMAIL=${ADMIN_EMAIL:-admin@example.com}
SITE_TITLE=${SITE_TITLE:-wp72-rc3}

# wait for WP bootstrap
until docker compose exec -T wp wp core is-installed --allow-root >/dev/null 2>&1; do
  echo "[provision] waiting wp..."
  sleep 1
  if docker compose exec -T wp wp core is-installed --allow-root >/dev/null 2>&1; then
    break
  fi

  # first install path
  if ! docker compose exec -T wp wp core is-installed --allow-root >/dev/null 2>&1; then
    docker compose exec -T wp wp core install \
      --url="$BASE_URL" \
      --title="$SITE_TITLE" \
      --admin_user="$ADMIN_USER" \
      --admin_password="$ADMIN_PASS" \
      --admin_email="$ADMIN_EMAIL" \
      --skip-email \
      --allow-root || true
  fi
done

echo "[provision] activate theme/plugin set"
# 예: 조직 표준 테마/플러그인
# docker compose exec -T wp wp theme install twentytwentyfive --activate --allow-root
# docker compose exec -T wp wp plugin install redis-cache --activate --allow-root

# 기본 컨텐츠: random redirect 테스트를 위해 최소 5개 포스트 생성
for i in $(seq 1 5); do
  docker compose exec -T wp wp post create \
    --post_title="Post $i" \
    --post_status=publish \
    --porcelain --allow-root >/dev/null
done

echo "[provision] done"
```

여기까지가 “테스트 환경을 한 번 띄우는 비용”이고, 이후 e2e/visual/DB 검증을 한 번에 묶습니다.

## 최소 e2e: 깨지면 바로 운영 이슈가 되는 경로만 고른다

e2e 범위를 넓히면 RC 구간에 유지보수할 수 없습니다. 대신 “회귀가 잦은 경계면”에만 쏩니다.

- Editor smoke: 로그인 → 새 글 작성 → 최소 블록 입력 → 발행
- Admin UI smoke: 메뉴 구조/툴바/내 플러그인 페이지 렌더
- Random redirect smoke: `/random/` 302 + 랜덤성
- REST smoke: comments endpoint `status` 케이스

### Playwright 구성

내가 WordPress용 e2e에서 중요하게 보는 건 “selector 안정성”입니다. Admin은 class가 자주 바뀌기 때문에 role 기반 locator를 선호합니다. (Playwright 업그레이드 체크리스트도 같은 이유로 운영합니다.)
- [Playwright 1.57 업그레이드 체크리스트: 테스트 러너 계약 점검](https://daewooki.github.io/posts/playwright-157-test-runner-contract/)

```json
// e2e/package.json
{
  "name": "wp72-rc-checkpoint-e2e",
  "private": true,
  "type": "module",
  "devDependencies": {
    "@playwright/test": "1.57.0"
  },
  "scripts": {
    "test": "playwright test",
    "test:update": "playwright test --update-snapshots"
  }
}
```

```ts
// e2e/playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  timeout: 60_000,
  retries: 0,
  use: {
    baseURL: process.env.BASE_URL || 'http://localhost:8080',
    screenshot: 'only-on-failure',
    trace: 'retain-on-failure'
  }
});
```

### e2e 1) Admin + Block Editor smoke

Editor 관련 변경은 7.2 Field Guide에서 가장 분량이 많고, 회귀도 가장 자주 납니다.[^2] 그래서 “글 한 개 발행”을 최소 스모크로 둡니다.

```ts
// e2e/tests/smoke-admin-editor.spec.ts
import { test, expect } from '@playwright/test';

const ADMIN_USER = process.env.ADMIN_USER || 'admin';
const ADMIN_PASS = process.env.ADMIN_PASS || 'adminpass';

test('admin login and publish a post', async ({ page, baseURL }) => {
  await page.goto(`${baseURL}/wp-login.php`);
  await page.getByLabel('Username or Email Address').fill(ADMIN_USER);
  await page.getByLabel('Password').fill(ADMIN_PASS);
  await page.getByRole('button', { name: 'Log In' }).click();

  await expect(page).toHaveURL(/wp-admin/);

  // Posts -> Add New
  await page.goto(`${baseURL}/wp-admin/post-new.php`);

  // Title
  await page.getByRole('textbox', { name: /Add title/i }).fill('RC3 checkpoint post');

  // Body: 첫 블록은 캔버스 클릭 후 입력으로 단순화
  await page.getByRole('document').click({ position: { x: 200, y: 400 } });
  await page.keyboard.type('Hello from RC3');

  // Publish
  await page.getByRole('button', { name: /^Publish/ }).click();
  await page.getByRole('button', { name: /^Publish/ }).click();

  await expect(page.getByText(/Post published/)).toBeVisible();
});
```

이 테스트는 “메뉴 마이그레이션/Inspector 구조”까지 직접 찌르진 않지만, 블록 에디터의 기본 렌더와 게시 플로우가 깨지면 바로 걸러냅니다.

### e2e 2) `/random/` 리다이렉트 + 캐시 관점의 최소 검증

`/random/`은 코어 기능이라기보다 “캐시 계층과 충돌하는 새 경로”라서 RC에서 잡는 게 가치가 큽니다. Make/Test 가이드의 테스트 스텝을 그대로 자동화하는 편이 낫습니다.[^8]

```ts
// e2e/tests/smoke-random-redirect.spec.ts
import { test, expect } from '@playwright/test';

test('random redirect returns 302 and changes target sometimes', async ({ request, baseURL }) => {
  const seen = new Set<string>();

  for (let i = 0; i < 5; i++) {
    const res = await request.get(`${baseURL}/random/`, { maxRedirects: 0 });
    expect(res.status()).toBe(302);

    const loc = res.headers()['location'];
    expect(loc).toBeTruthy();
    seen.add(loc);
  }

  // 랜덤성은 확률 문제라 5번 중 2개 이상이면 통과로 둔다
  expect(seen.size).toBeGreaterThanOrEqual(2);
});

test('random invalid archive returns 404 (no redirect)', async ({ request, baseURL }) => {
  const res = await request.get(`${baseURL}/random/category/does-not-exist/`, { maxRedirects: 0 });
  expect(res.status()).toBe(404);
});
```

이 정도가 최소입니다. 여기서부터는 조직의 캐시 구성(Varnish/NGINX cache/CDN)에 따라 “헤더 기대값”이 달라져서, 공통 템플릿으로는 과하게 규정하지 않는 편이 낫습니다. 다만 `/random/`이 200으로 떨어지는 케이스가 존재한다는 논의가 있으니(특히 host가 다른 permalink), 캐시가 있는 프로덕션과 최대한 비슷한 환경에서 한 번 더 확인하는 게 안전합니다.[^9]

### e2e 3) REST comments `status` 회귀를 계약 테스트로 박는다

REST dev note는 “After sanitization, `$request['status']` is always an array”라고 딱 잘라 말합니다.[^5] 그러면 이 변경을 “호환성 문제”가 아니라 “계약 변경”으로 보고, 계약 테스트를 추가하는 게 체크포인트로서 맞습니다.

여기서는 WordPress 내부가 아니라, 우리가 의존하는 클라이언트 코드/플러그인 코드가 이 변화에 안전한지 검증하는 형태가 실전적입니다.

- (클라이언트 관점) `status=approve,hold`가 통하는지
- (서버/플러그인 관점) request parsing이 array인 것을 가정하고 동작하는지

간단히는 REST를 직접 호출해 스키마가 예상대로 동작하는지만 봐도 “우리 쪽 코드가 깨질 가능성”을 크게 줄일 수 있습니다.

```ts
// e2e/tests/smoke-rest-comments.spec.ts
import { test, expect } from '@playwright/test';

// 이 예시는 단순화를 위해 unauthenticated로 approve만 본다.
// hold는 권한이 필요하므로, 실제 조직 템플릿에서는 Application Password 등으로 인증을 붙인다.

test('REST comments endpoint accepts comma separated statuses (approve only unauth)', async ({ request, baseURL }) => {
  const res = await request.get(`${baseURL}/wp-json/wp/v2/comments?status=approve`);
  expect(res.ok()).toBeTruthy();
});
```

인증 포함 버전은 조직별로 다르니 템플릿에서 완전히 고정하지 않는 편이 낫습니다. 대신 “우리 코드가 `status`를 string으로 비교하지 말라”는 룰을 lint/grep로 잡아내는 편이 더 재사용성이 좋습니다.

## 시각 회귀: Editor/테마는 스크린샷으로 잡는 편이 싸다

WordPress 7.2의 Editor 변화는 class name/markup/스타일링 체계 변화가 섞여 있어서, DOM 기반 assertion만으로는 비용 대비 효과가 떨어집니다. 특히 `@wordpress/components`가 Emotion에서 SCSS Modules로 넘어가면 “어디가 깨졌는지”를 텍스트 assertion으로 표현하기 어렵습니다.[^2]

그래서 시각 회귀는 아래 원칙이 좋습니다.

- 페이지 수를 최소화한다 (4~6장)
- “플러그인 UI가 얹히는 지점”을 찍는다
- 같은 해상도/같은 폰트/같은 locale로 고정한다

Playwright로 스크린샷을 스냅샷으로 관리하면, RC3에서 baseline을 만들고 GA까지 같은 기준으로 비교할 수 있습니다.

```ts
// e2e/tests/visual-baseline.spec.ts
import { test, expect } from '@playwright/test';

const ADMIN_USER = process.env.ADMIN_USER || 'admin';
const ADMIN_PASS = process.env.ADMIN_PASS || 'adminpass';

test('visual: dashboard', async ({ page, baseURL }) => {
  await page.setViewportSize({ width: 1280, height: 720 });
  await page.goto(`${baseURL}/wp-login.php`);
  await page.getByLabel('Username or Email Address').fill(ADMIN_USER);
  await page.getByLabel('Password').fill(ADMIN_PASS);
  await page.getByRole('button', { name: 'Log In' }).click();

  await page.goto(`${baseURL}/wp-admin/index.php`);
  await expect(page).toHaveScreenshot('admin-dashboard.png', { fullPage: true });
});
```

이 스냅샷은 “바뀌면 안 되는 UI”가 아니라 “바뀌면 사람이 판단할 수 있게 만드는 증거”입니다. RC 구간에서 가장 큰 낭비는 시각적 회귀를 글로 설명하다가 시간을 쓰는 것입니다.

## DB 마이그레이션: 스키마가 아니라 세션/쿼리 전제를 검증한다

WordPress 업그레이드에서 DB 마이그레이션 테스트를 “`wp core update-db` 성공”으로 끝내면, 7.2에서 중요한 변경을 놓치기 쉽습니다. 7.2의 DB 관련 핵심은 `NO_BACKSLASH_ESCAPES`가 세션에서 제거된다는 점이고, 이는 `wpdb::set_sql_mode()`가 실제로 sql_mode를 어떻게 다루는지에 달려 있습니다.[^6]

따라서 체크포인트의 DB 파트는 아래 3단으로 구성하는 게 좋습니다.

1) “업그레이드 수행” 자체를 자동화한다
2) 업그레이드 직후 핵심 전제(sql_mode 등)를 assertion으로 남긴다
3) 플러그인/테마의 커스텀 쿼리 경로를 한두 개라도 실제로 태워 본다

### 업그레이드 시나리오를 강제로 만든다

RC3를 테스트한다는 건 보통 7.1.x에서 올린다는 뜻입니다. RC3 공지에 RC2에 7.1.5 변경이 같이 들어갔다고 써 있으니, staging에서 “7.1.5 → 7.2-RC3”는 최소 한 번은 태우는 게 맞습니다.[^1]

단, 여기서는 “정확한 7.1.5 코어 tarball까지 템플릿에 박기”는 조직별 부담이 큽니다. 대신 원칙을 고정합니다.

- 마이그레이션 테스트는 ‘이전 메이저의 최신 패치’에서 출발한다
- 업그레이드 수단은 WP-CLI를 표준으로 둔다

WP-CLI 업그레이드는 RC3 공지에도 공식 테스트 방법으로 포함돼 있습니다.[^1]

### sql_mode assertion

```bash
# scripts/assert-sql-mode.sh
set -euo pipefail

MODE=$(docker compose exec -T wp wp eval 'global $wpdb; echo $wpdb->get_var("SELECT @@SESSION.sql_mode"), "\n";' --allow-root)

echo "[sql_mode] ${MODE}"

if echo "$MODE" | grep -q 'NO_BACKSLASH_ESCAPES'; then
  echo "NO_BACKSLASH_ESCAPES still present in SESSION sql_mode (unexpected for 7.2)" >&2
  exit 1
fi

echo "[sql_mode] ok"
```

기대 출력은 환경마다 다르지만, 핵심은 `NO_BACKSLASH_ESCAPES`가 문자열에 포함되지 않는 것입니다. 이게 7.2의 설계 의도입니다.[^6]

만약 여기서 실패한다면, 가장 흔한 원인은 두 가지입니다.

- WordPress 코어가 실제로 7.2가 아니라 다른 버전으로 떠 있다 (RC 고정 실패)
- drop-in(`wp-content/db.php`)에서 `incompatible_sql_modes`를 건드려서 의도적으로 모드를 유지하고 있다[^6]

이건 “테스트가 실패”라기보다 “운영 정책이 명시적으로 필요한 상태”입니다. 체크포인트가 필요한 이유가 여기 있습니다.

## 프로덕션과 동일한 PHP/DB 조합 매트릭스를 운영하는 방식

WordPress 호환성 얘기는 흔히 “최소 지원 버전”만 봅니다. 그런데 RC 체크포인트는 지원표가 아니라 우리 프로덕션을 위한 것입니다. 그래서 매트릭스는 **프로덕션 동일 조합이 1순위**이고, 그 다음이 “경계 조건”입니다.

### 선정 규칙

나는 보통 이 규칙으로 매트릭스를 고릅니다.

1) 프로덕션과 동일한 조합 1개 (PHP, DB, 확장, 캐시까지)
2) PHP 최소 지원 버전 (WordPress 7.0+의 최소 지원은 PHP 7.4)[^12]
3) PHP 최신 버전(이번 릴리스에서 중요한 버전): 7.2는 PHP 8.6 호환을 dev note로 다뤘고 Beta 5부터 fully compatible이라 명시돼 있으므로 포함[^10]
4) DB는 “MySQL 계열 1개 + MariaDB 계열 1개”로 단순화한다 (조직이 둘 다 쓰거나, 고객사가 섞여 있으면 특히)

WordPress Hosting Handbook의 compatibility 테이블은 “WordPress 버전별로 호환되는 PHP/MySQL/MariaDB 범위”를 정리해 둡니다.[^12] 다만 7.2의 hosting 문서는 작성 진행 중인 티켓이 보이고(Dec 8 이전 우선순위), 7.1까지가 안정적으로 표에 반영돼 있습니다.[^13] 그래서 7.2 RC 구간에서는 “우리 프로덕션 조합” 중심으로 가는 게 더 맞습니다.

### Compose를 CI 매트릭스로 돌리는 GitHub Actions 템플릿

```yaml
# .github/workflows/wp-rc-checkpoint.yaml
name: wp-rc-checkpoint

on:
  workflow_dispatch:
  schedule:
    - cron: '0 3 * * *'

jobs:
  checkpoint:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        php: [ '7.4', '8.2', '8.6' ]
        db: [ 'mariadb:10.11', 'mysql:8.4' ]

    env:
      PHP_VERSION: ${{ matrix.php }}
      DB_IMAGE: ${{ matrix.db }}
      WP_TARBALL_URL: https://wordpress.org/wordpress-7.2-RC3.tar.gz
      BASE_URL: http://localhost:8080
      ADMIN_USER: admin
      ADMIN_PASS: adminpass

    steps:
      - uses: actions/checkout@v4

      - name: Boot
        run: |
          docker compose up -d --build

      - name: Provision
        run: |
          bash scripts/provision.sh

      - name: Assert sql_mode
        run: |
          bash scripts/assert-sql-mode.sh

      - name: Install e2e deps
        working-directory: e2e
        run: |
          npm ci
          npx playwright install --with-deps

      - name: Run tests
        working-directory: e2e
        run: |
          npm test

      - name: Upload artifacts
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: artifacts-php${{ matrix.php }}-${{ matrix.db }}
          path: |
            e2e/test-results
            e2e/playwright-report

      - name: Shutdown
        if: always()
        run: |
          docker compose down -v
```

여기서 중요한 건 “테스트 자체”보다 운영 방식입니다.

- RC3를 기준으로 baseline(스크린샷 포함)을 잡고, RC4/GA에서 diff가 나면 사람이 승인합니다.
- fail-fast를 끄고 매트릭스별 실패를 동시에 봅니다. WordPress 업그레이드 회귀는 특정 조합(PHP 8.6 + 특정 DB + 특정 확장)에서만 나는 경우가 많습니다.

## RC3 시점에서 특히 체크리스트에 넣을 항목들

이 섹션은 “코어 변경점 나열”이 아니라, 7.2 dev note/field guide에서 바로 테스트 항목으로 번역될 수 있는 것만 남깁니다.

### Editor 변경을 테스트로 바꾸는 요령

- 플러그인이 `PluginMoreMenuItem` 등을 써서 메뉴에 붙는다면, 메뉴 구조가 바뀐 뒤에도 노출되는지 확인합니다. Field Guide는 기존 API는 유지되지만 표시 위치가 Panels submenu로 이동한다고 언급합니다.[^2]
- 플러그인이 `@wordpress/components`를 번들링한다면, CSS module class name collision 관련 버전 요구(@wordpress/ui 0.26.0 등)를 CI에서 확인합니다.[^2]
- `__experimentalGroup`를 쓰는 InspectorControls 확장이 있으면, 7.2에서 동작이 바뀌므로(기본 그룹으로 떨어짐) UI 스냅샷과 함께 고정합니다.[^3]

이건 “수정”이 아니라 “깨졌을 때 바로 아는” 게 목표입니다.

### Interactivity API: 정적 분석 + e2e를 같이 둔다

Interactivity API dev note는 깨지는 패턴을 grep로 찾는 방법까지 제공합니다.[^4] 이것은 RC 체크포인트에 넣기 좋습니다.

```bash
# scripts/check-interactivity-patterns.sh
set -euo pipefail

# Lifecycle directives with a suffix (two-hyphen unique id)
grep -rnE 'data-wp-(watch|init|run)--[^-]' wp-content/plugins || true

# Event directives with a unique ID after two hyphens
grep -rnE 'data-wp-on(-window|-document)?--[^ "=]*[^- "=]--[^-]' wp-content/plugins || true
```

이 스크립트는 “발견 즉시 실패”로 할 수도 있지만, 나는 처음에는 경고로 두고(artifact로 남김) RC 구간에서 고치는 편이 비용이 덜 들었습니다. 이 패턴은 회귀가 나면 프로덕션에서 조용히 죽는 유형이라, 결국은 gate로 올리는 게 맞습니다.

### REST API: comments status / CORS는 계약 테스트로 남긴다

- comments `status`는 array로 바뀌므로, 관련 플러그인에서 request 파라미터를 string 비교하는 부분이 없는지 확인합니다.[^5]
- CORS 헤더를 플러그인에서 조작한다면, `rest_allowed_cors_methods` filter 추가로 인해 기존 해더 세팅이 덮이지 않는지 확인합니다.[^5]

이 두 개는 “기능 테스트”보다 “계약 테스트” 성격이 강합니다.

### Database: NO_BACKSLASH_ESCAPES는 ‘마이그레이션 성공’과 별개로 본다

- `@@SESSION.sql_mode`에서 `NO_BACKSLASH_ESCAPES`가 제거되는지 assertion을 둡니다.[^6]
- 만약 조직이 의도적으로 이 모드를 유지해야 한다면, 플러그인이 아니라 `db.php` drop-in에서 `incompatible_sql_modes` filter를 써야 한다는 점이 테스트 설계에 반영돼야 합니다.[^6]

이 항목은 체크포인트에 넣을 가치가 큽니다. 실패하면 운영 정책을 결정해야 하는 문제로 바로 연결되기 때문입니다.

### `/random/`은 캐시와 함께 본다

Make/Test 가이드의 스텝을 자동화한 e2e를 기본으로 두고, 캐시 계층이 있는 staging에서는 다음을 추가로 봅니다.

- 302가 캐시되는지 (랜덤이 고정되면 실패)
- 랜덤 base 변경(`/surprise/`)이 캐시 키와 충돌하는지[^8]

이건 WordPress 코어 품질이라기보다 “우리 운영 계층과의 궁합” 문제라서, 체크포인트로 만들면 매 릴리스마다 반복 비용을 크게 줄입니다.

### PHP 8.6 조합을 매트릭스에 넣는 이유

WordPress 코어는 7.2에서 PHP 8.6 호환을 맞췄고 Beta 5부터 fully compatible이라고 공지합니다.[^10] 그러면 RC 구간에서 남은 리스크는 플러그인/테마 쪽입니다.

- stream wrapper를 쓰는 스토리지/백업/오프로드 플러그인은 `stream_flush()` 미구현이 실제 장애로 이어질 수 있습니다.[^10]
- 이미지 처리 플러그인(특히 GD 기반)을 쓰면, flip/EXIF orientation 같은 경로가 간접적으로 영향을 받을 수 있습니다.[^10]

PHP 8.6은 “지원표에 적힌 최신 버전”이 아니라, 이번 릴리스에서 공식적으로 개발 노트가 붙은 변화입니다. 이런 경우는 RC 체크포인트 매트릭스에 넣는 게 비용 대비 효과가 좋았습니다.

## 함정과 트레이드오프

### 1) 스냅샷은 늘 ‘귀찮음’을 만든다

시각 회귀를 도입하면 스냅샷 업데이트가 귀찮습니다. 다만 RC 체크포인트의 목적은 “업데이트 귀찮음”이 아니라 “변화를 통제”하는 것입니다. 스냅샷 리뷰를 사람이 승인하도록 흐름을 만들면, 귀찮음은 일정 비용으로 고정되고, 회귀는 불확실 비용으로 폭발하지 않습니다.

### 2) e2e는 selector가 곧 비용이다

WordPress 에디터는 DOM이 자주 바뀝니다. Field Guide 자체가 selector 의존을 경고할 정도입니다.[^2] 그래서 e2e는 “깊게”가 아니라 “짧게, 자주”가 맞습니다. 깊은 테스트는 플러그인 내부 단위 테스트로 가져가는 게 유지보수성이 낫습니다.

### 3) 매트릭스는 커지면 의미가 퇴색한다

PHP×DB를 늘리면 커버리지는 늘지만, RC 구간에 사람이 읽을 수 없는 결과가 나오기 시작합니다. 그래서 매트릭스는 3×2 정도가 상한이었습니다.

- 1개는 프로덕션 동일
- 1개는 PHP 최소
- 1개는 PHP 최신
- DB는 MySQL/MariaDB 각 1개

이 이상은 “테스트를 돌리는 만족감”만 커지고, 체크포인트로서의 판단력은 오히려 떨어졌습니다.

### 4) Beta에서 들어왔다가 빠진 기능에 낚이지 않는다

7.2의 Secrets API는 dev note에 “2026-11-17 업데이트: WordPress 7.2에 shipping하지 않게 됐다”고 적혀 있습니다.[^14] 이런 케이스는 RC 구간에서 흔합니다. 테스트 설계는 “있을 줄 알고 설계”가 아니라 “RC3 기준으로 존재하는 것만”을 대상으로 해야 합니다.

## 도입 판단 기준: RC 테스트를 체크포인트로 만드는 조건

조직 차원에서 RC 테스트를 CI 체크포인트로 만들려면, 아래 조건을 만족하면 됩니다.

- RC3 tarball(또는 WP-CLI 버전 지정)로 코어를 고정한다[^1]
- Editor/REST/DB/Rewrite 같은 경계면을 우선순위로 삼는다[^2]
- e2e/시각 회귀/DB assertion이 같은 환경에서 한 번에 돌아간다
- PHP/DB 매트릭스는 지원표가 아니라 프로덕션 동일 조합을 중심으로 3×2 내로 유지한다[^10]

이 정도까지 갖추면 RC3는 일회성 QA가 아니라, 다음 릴리스에서도 그대로 재사용되는 운영 자산이 됩니다. 나는 WordPress 업그레이드를 사람의 기억에서 CI의 결과물로 옮기는 편이 결국 가장 싸다고 결론 내렸습니다.

## 참고 자료

- [WordPress 7.2 Release Candidate 3](https://wordpress.org/news/2026/11/wordpress-7-2-release-candidate-3/)
- [WordPress Release Archive](https://wordpress.org/download/releases/)
- [WordPress 7.2 Field Guide](https://make.wordpress.org/core/2026/11/20/wordpress-7-2-field-guide/)
- [REST API changes in WordPress 7.2](https://make.wordpress.org/core/2026/11/17/rest-api-changes-in-wordpress-7-2/)
- [Changes to the Interactivity API in WordPress 7.2](https://make.wordpress.org/core/2026/11/17/changes-to-the-interactivity-api-in-wordpress-7-2/)
- [NO_BACKSLASH_ESCAPES SQL mode is now turned off by default in WordPress 7.2](https://make.wordpress.org/core/2026/10/09/no_backslash_escapes-sql-mode-is-now-turned-off-by-default-in-wordpress-7-2/)
- [Preparing for jQuery 4 with WordPress 7.2](https://make.wordpress.org/core/2026/11/17/preparing-for-jquery-4-with-wordpress-7-2/)
- [Help Test WordPress 7.2](https://make.wordpress.org/test/2026/10/20/help-test-wordpress-7-2/)
- [Your Content Is Going To Get More Random!](https://make.wordpress.org/core/2026/11/05/your-content-is-going-to-get-more-random/)
- [WordPress and PHP 8.6](https://make.wordpress.org/core/2026/11/23/wordpress-and-php-8-6/)
- [WordPress Compatibility (Hosting Handbook)](https://make.wordpress.org/hosting/handbook/compatibility/)
- [wpdb::set_sql_mode() (Developer Resources)](https://developer.wordpress.org/reference/classes/wpdb/set_sql_mode/)
- [Grafana 패치 업그레이드 검증 자동화 설계](https://daewooki.github.io/posts/grafana-patch-upgrade-automation/)
- [WordPress 업그레이드 윈도우 TOCTOU RCE: 업데이트 순간을 공격면으로 보지 않기](https://daewooki.github.io/posts/wordpress-upgrade-window-rce-defense/)
- [Playwright 1.57 업그레이드 체크리스트: 테스트 러너 계약 점검](https://daewooki.github.io/posts/playwright-157-test-runner-contract/)

[^1]: <https://wordpress.org/news/2026/11/wordpress-7-2-release-candidate-3/>
[^2]: <https://make.wordpress.org/core/2026/11/20/wordpress-7-2-field-guide/>
[^3]: <https://make.wordpress.org/core/2026/11/18/miscellaneous-editor-changes-in-wordpress-7-2/>
[^4]: <https://make.wordpress.org/core/2026/11/17/changes-to-the-interactivity-api-in-wordpress-7-2/>
[^5]: <https://make.wordpress.org/core/2026/11/17/rest-api-changes-in-wordpress-7-2/>
[^6]: <https://make.wordpress.org/core/page/6/>
[^7]: <https://make.wordpress.org/core/page/4/>
[^8]: <https://make.wordpress.org/test/2026/10/20/help-test-wordpress-7-2/>
[^9]: <https://make.wordpress.org/core/2026/11/05/your-content-is-going-to-get-more-random/>
[^10]: <https://make.wordpress.org/core/2026/11/23/wordpress-and-php-8-6/>
[^11]: <https://wordpress.org/download/releases/>
[^12]: <https://make.wordpress.org/hosting/handbook/compatibility/>
[^13]: <https://make.wordpress.org/hosting/>
[^14]: <https://make.wordpress.org/core/2026/11/11/the-secrets-api-in-wordpress-7-2/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
