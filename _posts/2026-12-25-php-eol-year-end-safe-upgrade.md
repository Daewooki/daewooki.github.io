---
title: "PHP 8.2 EOL 앞두고 연말 안전 업그레이드 체크리스트"
description: "PHP 8.2 보안지원 종료를 운영 계약 변경으로 보고, 런타임 진실·호환성 게이트·롤백 링까지 한 번에 묶는다."
date: 2026-12-25 09:00:04 +0900
categories: ["Backend", "PHP"]
tags: ["php", "eol", "docker", "composer", "upgrade-rollout", "backend-ops"]
render_with_liquid: false
---

PHP 8.2는 php.net 기준으로 security support가 **2026-12-31**에 종료 예정입니다. 같은 페이지에서 PHP 지원 정책(2년 active + 2년 security-only)과 각 브랜치의 지원 종료일을 확인할 수 있습니다. [PHP Supported Versions](https://www.php.net/supported-versions.php)

그리고 2026-12-17에 8.2/8.3/8.4/8.5/8.6 전 브랜치 보안 릴리스(8.2.37, 8.3.38, 8.4.29, 8.5.14, 8.6.1)가 배포됐습니다. php.net 공지에서 “These are security releases”로 못 박고 업그레이드를 권고합니다. [PHP 8.2.37, 8.3.38, 8.4.29, 8.5.14, 8.6.1 Released](https://www.php.net/news/2026-12-17-1/php-8-2-37-php-8-3-38-php-8-4-29-php-8-5-14-and-php-8-6-1-released)

2026-12-25 KST 기준으로 8.2 EOL까지 남은 시간은 6일입니다. 이 시점의 업그레이드는 기능 개발이 아니라 운영 계약을 바꾸는 작업에 가깝습니다. “우리는 앞으로도 보안 패치를 받는다”라는 계약에서 “이제부터는 못 받는다”로 바뀌기 때문입니다. 이 글은 그 계약 변경을 팀 단위로 안전하게 통과시키는 체크리스트를, 런타임 진실 맞추기 → 호환성 게이트 → 롤백 가능한 배포 링 설계 순서로 한 번에 묶어 정리합니다.

## EOL을 운영 계약으로 해석해야 하는 이유

EOL을 단순히 “취약점이 위험하니 올리자”로만 보면, 업그레이드 범위가 계속 흔들립니다. 특히 PHP는 실행 경로가 여러 갈래입니다.

- container image 안의 php 바이너리
- 서버(호스트 OS 패키지)의 php-cli
- 웹 요청을 받는 SAPI(mod_php / PHP-FPM / php-cgi / 그 외)
- CI에서 composer install을 돌린 php

한 군데만 올려도 사람은 마음이 편해지는데, 실제로는 런타임 진실이 계속 어긋나면서 운영 사고가 납니다. php-cli가 8.6인데 PHP-FPM은 8.2인 상태, 혹은 web 서버는 8.6인데 background worker는 8.2인 상태가 생각보다 흔합니다.

게다가 2026-12-17 릴리스의 변경은 “새 기능”이 아니라 “보안 릴리스”라는 점이 중요합니다. 공지에서 전 브랜치 사용자가 해당 패치 버전으로 업그레이드하라고 했고, 실제 변경 내역은 ChangeLog에 기록됩니다. [PHP 8 ChangeLog](https://www.php.net/ChangeLog-8.php)

예를 들어 8.6.1에는 Apache 모듈 관련 use-after-free/memory corruption 등 보안 수정이 포함되어 있습니다. [PHP 8 ChangeLog: 8.6.1](https://www.php.net/ChangeLog-8.php)

이걸 운영 계약으로 번역하면, 연말 업그레이드는 다음 3가지를 동시에 충족해야 합니다.

1) 우리가 실제로 운영 중인 런타임(요청 처리/배치/CLI/CI)이 무엇인지 증명 가능해야 합니다.
2) 업그레이드 후보(8.4/8.5/8.6)에 대해 extension, base image, Composer 의존성 호환성 검증을 자동화된 게이트로 묶어야 합니다.
3) “문제가 생기면 원복”이 구호가 아니라, 링 설계(rollout plan)로 구현돼야 합니다.

내 경우 OpenSSL 3.0 EOL 대응 때도 결론은 동일했습니다. 런타임 버전을 바꾸는 일은 패키지 교체가 아니라 운영 설계를 교체하는 일입니다. 당시 정리해 둔 내용은 여기 있고, 이번 글에서는 중복을 피하고 PHP 업그레이드에만 집중합니다. [OpenSSL 3.0 EOL 이후 런타임을 안전하게 퇴역시키는 운영 설계](https://daewooki.github.io/posts/retire-openssl-3-0-safely/)

## 목표 버전 선택: 8.4/8.5/8.6 중 무엇이 연말에 안전한가

php.net 지원표만 놓고 보면 답은 간단합니다.

- PHP 8.2: security support until 2026-12-31
- PHP 8.3: security support until 2027-12-31
- PHP 8.4: active support until 2026-12-31, security support until 2028-12-31
- PHP 8.5: security support until 2029-12-31
- PHP 8.6: security support until 2030-12-31

근거는 [PHP Supported Versions](https://www.php.net/supported-versions.php) 표에 모두 있습니다.

다만 “지원 기간이 길다”와 “연말에 안전하다”는 같은 말이 아닙니다. 연말(특히 남은 시간이 1주 미만인 상황)에는 생태계 호환성이 안전을 좌우합니다.

- 8.6은 장기적으로 가장 유리하지만, 폐쇄형/외부 의존 extension(OCI8, IMAP, 특정 APM 에이전트, ionCube 같은 로더류)이 뒤따라오지 못하면 일정이 깨집니다.
- 8.4는 2027년부터 security-only로 내려가지만 2028-12-31까지 보안 패치는 이어집니다. 연말 급행 업그레이드에서는 “8.2 → 8.4”가 현실적인 타협이 되는 경우가 많습니다.

결론만 먼저 적으면, 나는 조직적으로는 다음 순서를 선호합니다.

- 1차 목표: 8.2에서 벗어나 “지원되는 브랜치”로 옮긴다(대개 8.4 또는 8.5).
- 2차 목표: 8.6은 별도 트랙에서 호환성 검증을 끝내고 다음 분기 초에 링을 넓힌다.

이게 소극적으로 들릴 수 있는데, 실제로는 운영 사고 확률을 크게 줄입니다. 업그레이드 한 번에 모든 걸 끝내려다 extension/빌드/배포가 한꺼번에 터지면, 결국 “8.2로 되돌아가자” 같은 최악의 의사결정이 나옵니다. 2027-01-01 이후에는 그 선택 자체가 운영 계약 위반(보안 패치 공백)입니다.

## 1) 런타임 버전 ‘진실’ 맞추기: 컨테이너/서버/CI가 같은 말을 하게 만들기

런타임 버전 진실을 맞춘다는 말은 감으로 `php -v`를 보는 게 아니라, “운영이 실제로 사용 중인 PHP”를 증명하는 절차를 만드는 것입니다. 여기서 핵심은 **웹 요청 경로에서 확인**하는 것입니다.

Composer를 돌리는 php, SSH 접속해서 보는 php-cli, 실제 요청을 처리하는 php-fpm은 다를 수 있습니다.

### 웹 요청으로 런타임을 증명하는 엔드포인트

아래는 production에 상시 노출하지 않고(ACL 또는 내부 네트워크에서만), 배포 링/카나리 검증에만 쓰는 런타임 증명 엔드포인트 예시입니다.

`public/__runtime.php`:

```php
<?php
// public/__runtime.php
// 내부망/운영자만 접근하도록 라우팅/ACL로 보호하는 전제입니다.

header('Content-Type: application/json; charset=utf-8');

$info = [
    'php_version' => PHP_VERSION,
    'php_version_id' => PHP_VERSION_ID,
    'sapi' => PHP_SAPI,
    'loaded_ini_file' => php_ini_loaded_file(),
    'scanned_ini_files' => php_ini_scanned_files(),
    'extensions' => get_loaded_extensions(),
    'opcache_enabled' => function_exists('opcache_get_status') ? (opcache_get_status(false) !== false) : null,
];

echo json_encode($info, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_PRETTY_PRINT);
```

이 엔드포인트로 확인해야 하는 것은 버전 숫자 자체보다도 다음입니다.

- SAPI가 무엇인지(PHP_FPM인지 apache2handler인지 cli인지)
- 실제 로딩되는 ini 파일이 무엇인지
- extension이 무엇이 켜져 있는지

업그레이드 사고는 대부분 버전 숫자보다 extension/ini 차이에서 시작합니다.

### 컨테이너 이미지에서의 진실: 태그가 아니라 digest로 식별하기

공식 PHP Docker image는 변형이 많습니다(cli/fpm/apache, Debian/Alpine 등). Docker Hub 문서에 변형/extension 설치 방식이 정리되어 있습니다. [php - Official Image](https://hub.docker.com/_/php)

여기서 운영 계약 관점의 요지는 두 가지입니다.

- 태그(`php:8.6.1-fpm`)는 시간이 지나면 다른 이미지를 가리킬 수 있습니다.
- digest pinning(`@sha256:...`)은 재현성은 주지만, 보안 패치를 자동으로 흡수하지 못합니다.

연말 리허설(업그레이드 검증)에는 digest pinning이 유리하고, 연말 이후 정상 운영에는 “패치가 나오면 자동 rebuild 되도록” 태그 전략을 가져가는 편이 낫습니다. 이 구분을 섞으면, 재현성과 패치 적용이 둘 다 깨집니다.

또 하나. 공식 문서에서 extension 설치 방식(`docker-php-ext-install`, `pecl`, `docker-php-source`)과 주의사항(PECL 버전 고정 권장)이 명확합니다. [docker-library/docs: PHP README](https://github.com/docker-library/docs/blob/master/php/README.md)

### CI의 진실: composer가 해결한 의존성은 ‘어떤 PHP’를 가정했는가

Composer는 실행 환경을 platform package로 모델링합니다. 그리고 `config.platform`으로 “프로덕션을 가정한 PHP/extension 버전”을 강제할 수 있습니다. 다만 이것만 믿으면 위험하고, 공식 문서도 `check-platform-reqs`를 같이 돌리라고 말합니다.

- `config.platform` 설명: [Composer Config: platform](https://getcomposer.org/doc/06-config.md)
- `check-platform-reqs`가 `config.platform`을 무시하고 실제 플랫폼을 검사한다는 점: [Composer CLI: check-platform-reqs](https://getcomposer.org/doc/03-cli.md)

연말 업그레이드에서 이 조합은 사실상 필수입니다.

- 개발자 노트북은 8.6인데 운영은 8.4인 상황
- CI는 8.5인데 production은 8.4인 상황

이런 상태에서 `composer update`가 돌아가면, 운영에서 설치 불가능한 패키지 조합이 lock에 박힙니다.

## 2) 호환성 게이트 설계: 확장/이미지/Composer를 한 번에 걸러내기

호환성 게이트는 “테스트가 통과하면 배포” 정도가 아니라, 최소한 아래 3종을 묶어야 합니다.

- base image 교체(예: `php:8.2-fpm` → `php:8.6-fpm`)가 가능해야 한다
- extension이 동일하게 빌드/로드되어야 한다
- Composer lock이 새 PHP에서 설치 가능하고, 실제 런타임에서도 platform requirements가 만족돼야 한다

여기서 중요한 함정이 하나 있습니다. PHP 8.4부터 일부 extension이 core에서 빠져 PECL로 이동했습니다.

- PHP 8.4 릴리스 공지에 IMAP/OCI8/PDO_OCI/pspell unbundled가 포함돼 있습니다. [PHP 8.4 Release Announcement](https://www.php.net/releases/8.4/en.php)
- IMAP은 매뉴얼에서 “as of PHP 8.4.0 no longer bundled, moved to PECL”로 명시합니다. [PHP Manual: IMAP Installation](https://www.php.net/manual/en/imap.installation.php)

즉 “8.2에서는 이미지 빌드가 됐는데 8.6에서는 안 된다”의 원인이 코드가 아니라 빌드 체인일 수 있습니다.

### 게이트의 출력물을 ‘증거’로 남기기

연말 업그레이드에서 팀이 흔히 실패하는 패턴은, 누군가 로컬에서 성공한 뒤 “됩니다”라고 말하고 끝나는 것입니다. 운영 계약 변경은 개인의 성공이 아니라 조직의 재현성으로 증명해야 합니다.

그래서 게이트의 산출물은 로그가 아니라 다음을 남겨야 합니다.

- 빌드된 이미지 digest
- `php -v`, `php -m` 출력(컨테이너 안에서)
- `composer check-platform-reqs --lock` 결과
- `composer audit --locked` 결과
- 런타임 엔드포인트(`/__runtime.php`) 응답 샘플

### 실행 가능한 예시: PHP-FPM + Nginx + Postgres + Redis로 8.2→8.6 리허설

아래 구성은 장난감 예제가 아니라, 실제 운영에서 흔한 조합을 최소한의 파일로 재현합니다.

- Nginx가 정적 파일/라우팅 담당
- PHP-FPM이 요청 처리
- Postgres/Redis는 외부 의존성 대표(네트워크, extension, 설정 차이 노출)

#### 디렉터리 구조

```text
.
├── Dockerfile
├── docker-compose.yml
├── composer.json
├── composer.lock
└── public
    ├── index.php
    └── __runtime.php
```

#### composer.json (현실적인 최소)

```json
{
  "name": "example/php-eol-rehearsal",
  "type": "project",
  "require": {
    "php": ">=8.2",
    "ext-pdo": "*",
    "ext-pdo_pgsql": "*",
    "ext-redis": "*",
    "monolog/monolog": "^3.0"
  },
  "config": {
    "platform": {
      "php": "8.2.37"
    },
    "platform-check": true
  },
  "autoload": {
    "psr-4": {
      "App\\": "src/"
    }
  }
}
```

- `config.platform`은 “현재 운영 기준”을 박아두는 용도로 씁니다. 설명은 공식 문서에 있습니다. [Composer Config: platform](https://getcomposer.org/doc/06-config.md)
- 다만 이 설정은 어디까지나 “의존성 해결(해석)” 단계의 가정입니다. 실제 서버가 그 조건을 만족하는지는 `check-platform-reqs`로 확인해야 합니다. [Composer CLI: check-platform-reqs](https://getcomposer.org/doc/03-cli.md)

업그레이드 리허설에서는 다음처럼 단계적으로 바꿉니다.

- 1단계(리허설 시작): platform.php를 8.2.37로 고정하고, 8.4/8.5/8.6 이미지를 빌드해도 의존성 설치가 되는지 본다.
- 2단계(목표 버전 확정): platform.php를 목표(예: 8.4.29)로 올리고 lock을 갱신한다.

이 과정을 분리하지 않으면, 업그레이드 중간에 lock이 크게 흔들리고 원인 추적이 어려워집니다.

#### Dockerfile (patch 버전까지 박아서 리허설 재현성 확보)

```dockerfile
# syntax=docker/dockerfile:1

ARG PHP_VERSION=8.2.37

FROM php:${PHP_VERSION}-fpm AS base

# OS 패키지 + PHP core extension
RUN apt-get update \
  && apt-get install -y --no-install-recommends \
    git \
    unzip \
    libpq-dev \
  && docker-php-ext-install -j$(nproc) pdo_pgsql \
  && pecl install redis \
  && docker-php-ext-enable redis \
  && rm -rf /var/lib/apt/lists/*

WORKDIR /var/www/html

# Composer는 "같은 PHP" 위에서 돌리는 쪽이 운영 사고가 적습니다.
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

COPY composer.json composer.lock ./
RUN composer install --no-dev --prefer-dist --no-interaction \
  && composer check-platform-reqs --no-dev --lock \
  && composer audit --locked --no-dev

COPY public ./public

# PHP-FPM 기본 포트
EXPOSE 9000
CMD ["php-fpm", "-F"]
```

여기서 눈여겨볼 점.

- 공식 PHP Docker 이미지 문서에서 `pecl install`은 버전 고정을 권장합니다. 다만 연말 리허설에서는 “우선 빌드가 깨지는지”를 빨리 보는 목적이라 버전 미고정을 허용했고, 운영으로 가져갈 때는 버전 고정으로 전환하는 편이 낫습니다. 근거는 공식 문서에 있습니다. [docker-library/docs: PECL 버전 고정 권장](https://github.com/docker-library/docs/blob/master/php/README.md)
- `composer check-platform-reqs`는 `config.platform`을 무시하고 실제 컨테이너의 PHP/extension을 검사합니다. 이 성질 때문에 “로컬에서만 되는 lock”을 초기에 걸러낼 수 있습니다. [Composer CLI: check-platform-reqs](https://getcomposer.org/doc/03-cli.md)
- `composer audit`는 설치된 패키지를 보안 정책(주로 advisories)과 대조합니다. CI 게이트에 넣을 가치가 있습니다. [Composer CLI: audit](https://getcomposer.org/doc/03-cli.md)

#### docker-compose.yml

```yaml
services:
  nginx:
    image: nginx:1.27
    ports:
      - "8080:80"
    volumes:
      - ./public:/var/www/html/public:ro
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - app

  app:
    build:
      context: .
      dockerfile: Dockerfile
      args:
        PHP_VERSION: "8.2.37"
    environment:
      DATABASE_URL: "pgsql:host=db;port=5432;dbname=app;user=app;password=app"
      REDIS_HOST: "redis"

  db:
    image: postgres:17
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app

  redis:
    image: redis:7
```

`nginx.conf`는 FastCGI 설정만 최소로 둡니다.

```nginx
server {
  listen 80;
  server_name _;

  root /var/www/html/public;
  index index.php;

  location / {
    try_files $uri /index.php?$query_string;
  }

  location ~ \.php$ {
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    fastcgi_pass app:9000;
  }
}
```

#### public/index.php (DB/Redis 헬스체크)

```php
<?php

require __DIR__ . '/../vendor/autoload.php';

$path = parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH);

if ($path === '/healthz') {
    header('Content-Type: application/json; charset=utf-8');

    $dbOk = false;
    $redisOk = false;
    $err = [];

    try {
        $pdo = new PDO(getenv('DATABASE_URL'));
        $dbOk = ($pdo->query('SELECT 1')->fetchColumn() == 1);
    } catch (Throwable $e) {
        $err['db'] = $e->getMessage();
    }

    try {
        $redis = new Redis();
        $redis->connect(getenv('REDIS_HOST') ?: '127.0.0.1', 6379, 1.0);
        $redisOk = ($redis->ping() === '+PONG');
    } catch (Throwable $e) {
        $err['redis'] = $e->getMessage();
    }

    echo json_encode([
        'ok' => $dbOk && $redisOk,
        'db' => $dbOk,
        'redis' => $redisOk,
        'php' => PHP_VERSION,
        'sapi' => PHP_SAPI,
        'errors' => $err,
    ], JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES);

    exit;
}

http_response_code(404);
echo "not found\n";
```

#### 실행 명령과 예상 출력

```bash
# 1) 8.2.37로 리허설 환경 기동
docker compose up --build

# 2) 런타임 진실 확인
curl -s http://localhost:8080/__runtime.php | jq '.php_version, .sapi'

# 3) 외부 의존성(DB/Redis)까지 포함한 헬스 확인
curl -s http://localhost:8080/healthz | jq
```

예상 출력(형태):

- `__runtime.php`는 `"8.2.37"`, `"fpm-fcgi"` 같은 값을 줍니다.
- `/healthz`는 `ok: true`를 줘야 합니다.

이 상태에서 PHP 버전만 바꿔가며 리허설을 반복합니다.

```bash
# 8.4.29
docker compose build --build-arg PHP_VERSION=8.4.29 app

# 8.5.14
docker compose build --build-arg PHP_VERSION=8.5.14 app

# 8.6.1
docker compose build --build-arg PHP_VERSION=8.6.1 app
```

2026-12-17 보안 릴리스 버전들은 ChangeLog에 각각 기록돼 있습니다. [PHP 8 ChangeLog](https://www.php.net/ChangeLog-8.php)

이 루프를 돌리면 대개 다음 중 하나에서 터집니다.

- extension 빌드 실패(특히 PECL)
- OS 라이브러리 의존성(libpq, libcurl, libxml, openssl 등)
- Composer 의존성(php constraint가 따라오지 않음)
- 런타임의 deprecated/BC break가 로그를 오염시키거나 예외로 승격됨

터지는 지점을 “코드 문제”로 단정하지 않고, 운영 계약 변경에 필요한 작업(이미지, extension, 빌드 체인, 배포)을 분리해 처리하는 게 핵심입니다.

## 3) extension/이미지/Composer 호환성에서 자주 깨지는 지점

### 3.1 8.4에서 core → PECL로 빠진 extension

8.4 릴리스 공지에 IMAP/OCI8/PDO_OCI/pspell이 PECL로 이동했다고 나옵니다. [PHP 8.4 Release Announcement](https://www.php.net/releases/8.4/en.php)

IMAP은 매뉴얼에도 명시돼 있습니다. [PHP Manual: IMAP Installation](https://www.php.net/manual/en/imap.installation.php)

이 변화는 코드보다 운영에 큰 영향을 줍니다.

- 지금까지는 `docker-php-ext-install imap` 같은 루틴으로 해결되던 것이
- 앞으로는 PECL 빌드(또는 별도 패키지)로 넘어가고
- PHP 마이너/패치 버전에 정확히 맞춰 재빌드해야 합니다

OCI8 같은 케이스는 PECL 페이지에서 지원 PHP 버전을 직접 확인해야 합니다. [PECL oci8](https://pecl.php.net/package/oci8)

연말 업그레이드 체크리스트에 반드시 들어가야 하는 질문은 이것입니다.

- 우리 서비스는 “core에 번들된 extension만” 쓰는가
- 아니면 “외부 라이브러리/벤더 클라이언트가 필요한 extension”을 쓰는가

후자라면 8.6으로 직행하는 일정은 보수적으로 잡는 편이 낫습니다.

### 3.2 Alpine vs Debian: libc 문제는 업그레이드 때만 튀어나온다

공식 이미지 문서는 Alpine 변형이 musl libc 기반이라는 점을 caveat로 적어두고 있습니다. [php - Official Image](https://hub.docker.com/_/php)

평소에는 “가볍다”로만 소비되는데, 업그레이드 시점에는 다음 형태로 비용이 튑니다.

- 기존에 잘 되던 PECL extension이 musl 환경에서 빌드가 깨짐
- 이미지는 빌드되는데 런타임에서 native crash
- 특정 바이너리(예: APM 에이전트)가 glibc 가정

연말 리허설에서는 base OS까지 바꾸는 업그레이드는 분리하는 편이 안전합니다. 즉, 8.2-alpine을 쓰고 있다면 “8.6-alpine”으로 먼저 가고, “8.6-bookworm” 같은 이동은 다음 단계로 빼는 전략이 사고를 줄입니다.

### 3.3 Composer platform의 양날: 해석을 고정하되, 검증은 실제로

`config.platform`은 의존성 해결을 재현 가능하게 만드는 장치입니다. 공식 문서도 “프로덕션을 에뮬레이션하거나 target platform을 정의”한다고 설명합니다. [Composer Config: platform](https://getcomposer.org/doc/06-config.md)

하지만 이 기능은 어디까지나 “해석”이고, 실제 컨테이너/서버가 조건을 만족하는지는 `check-platform-reqs`로 확인해야 합니다. 그리고 이 커맨드는 `config.platform`을 무시하고 실제 platform package를 검사합니다. [Composer CLI: check-platform-reqs](https://getcomposer.org/doc/03-cli.md)

이 조합을 게이트로 묶으면 좋은 점이 하나 더 있습니다.

- 개발자가 로컬에서 최신 PHP로 `composer update`를 해도
- CI(또는 빌드 이미지)에서 `check-platform-reqs --lock`이 실패하면
- 운영에서 깨질 가능성이 높은 변경을 조기에 차단할 수 있습니다.

### 3.4 공식 PHP Docker 이미지의 extension 설치 전략을 그대로 따른다

연말에 커스텀 빌드 체인을 새로 만들면, 업그레이드가 아니라 빌드 시스템 개발이 됩니다.

공식 문서가 제공하는 범위에서 최대한 끝내는 편이 낫습니다.

- core extension: `docker-php-ext-install`
- PECL: `pecl install` + `docker-php-ext-enable`
- PHP 소스: 필요할 때만 `docker-php-source extract/delete`

이 흐름은 문서에 그대로 있습니다. [docker-library/docs: PHP README](https://github.com/docker-library/docs/blob/master/php/README.md)

## 4) 롤백 가능한 배포 링 설계: “원복”을 기능이 아니라 구조로 만든다

PHP 업그레이드에서 롤백이 어려워지는 원인은 대개 두 가지입니다.

1) 데이터베이스 마이그레이션이 비가역적이다
2) 런타임 변경이 한 번에 전 트래픽에 적용된다

이 문제는 PHP 버전과 무관하게 반복됩니다. 그래서 업그레이드 체크리스트에는 코드/패키지보다 배포 링이 들어가야 합니다.

### 링 모델(예시)

- Ring 0: 내부 운영자/스태프만 (또는 단일 AZ/단일 pod)
- Ring 1: 전체 트래픽 1% (고객 영향 최소)
- Ring 2: 10%
- Ring 3: 50%
- Ring 4: 100%

링을 나누는 방법은 조직마다 다르지만, 핵심은 같아야 합니다.

- 각 링은 “서로 다른 이미지 태그(또는 digest)”를 가리킨다
- 각 링에서 `/__runtime.php`, `/healthz` 같은 증명 엔드포인트로 런타임/extension/외부 의존성을 확인한다
- Ring 1에서의 실패는 Ring 0으로 즉시 수렴시킨다

내 경우 Drupal 코어 보안 릴리스를 정기 배포 이벤트로 만들 때도 같은 구조를 썼습니다. 그 글은 배포 이벤트 운영에 집중했고, 여기서는 PHP 런타임 자체의 계약 변경에 맞춰 변형한 형태로 적용합니다. [Drupal 코어 보안 릴리스를 정기 배포 이벤트로 운영하기](https://daewooki.github.io/posts/drupal-core-security-release-rollout-playbook/)

### “롤백”의 정의를 바꾼다: 다운그레이드가 아니라 트래픽 스위치

연말 업그레이드에서 롤백을 “PHP 8.6 → 8.2로 되돌리기”로 정의하면, 2027-01-01 이후 그 선택지는 사라집니다. EOL 이후 8.2는 보안 패치를 받지 못하기 때문입니다. [PHP Supported Versions](https://www.php.net/supported-versions.php)

그래서 운영 계약 관점의 롤백은 보통 이렇게 정의하는 편이 낫습니다.

- 8.2 → (최소) 8.3 또는 8.4로 올려서 “지원되는 상태”를 확보
- 그 다음 8.6은 링을 좁게 유지하며 검증
- 문제가 생기면 8.6에서 8.4로 트래픽을 되돌린다

즉, 롤백 대상은 “지원 종료된 8.2”가 아니라 “지원되는 차선(예: 8.4)”이어야 합니다.

### 배포 링에 붙는 최소한의 자동화

- 이미지 태그 정책: `app:php-8.4.29-<gitsha>` 같은 형태로 “PHP 버전 + 앱 버전”을 같이 표시
- 배포 직후 검증: 링별로 `/__runtime.php`를 호출해 PHP 버전이 기대값인지 확인
- worker 재시작 검증: PHP-FPM은 재시작이 안 되면 patch가 적용되지 않습니다. 업그레이드 공지/사고 대응에서 반복되는 지점입니다.

이 지점은 과거 PHP 런타임 결함(PHP2Shell) 긴급 패치 때도 운영을 강제한 대표 케이스였습니다. 당시에는 결함 대응 런북 자체가 목적이었고, 이번 글에서는 그 경험을 “EOL 업그레이드 리허설”로 일반화합니다. [PHP2Shell 긴급 패치 런북: PHP 런타임 결함이 운영을 강제할 때](https://daewooki.github.io/posts/php2shell-runtime-patch-runbook/)

## 5) 남은 6일을 리허설로 쓰는 일정표

2026-12-25 KST부터 2026-12-31까지는 짧습니다. 그래서 일정은 “모든 걸 완성”이 아니라 “운영 계약 변경을 통과할 최소 조건”에 맞춰야 합니다.

### Day 0 (12/25): 인벤토리 확정과 8.2 최종 패치 적용

- 운영 전 영역에서 PHP 런타임 버전 수집
  - 웹 요청 경로(실제 트래픽)에서 확인
  - worker/cron/queue consumer도 확인
  - CI 빌드 이미지/runner도 확인
- 가능한 한 8.2 최신 보안 패치(8.2.37)로 올려서 “리허설 기간 자체”를 안전하게 만든다
  - 2026-12-17에 8.2.37이 보안 릴리스로 배포되었습니다. [PHP 8.2.37, 8.3.38, 8.4.29, 8.5.14, 8.6.1 Released](https://www.php.net/news/2026-12-17-1/php-8-2-37-php-8-3-38-php-8-4-29-php-8-5-14-and-php-8-6-1-released)
  - 변경 내역은 ChangeLog에 있습니다. [PHP 8 ChangeLog](https://www.php.net/ChangeLog-8.php)

여기서 포인트는 “EOL이 다가오니 버전 업”이 아니라, “EOL까지 남은 기간도 보안 릴리스는 따라가면서 안전하게 리허설”입니다.

### Day 1 (12/26): 게이트 구현

- Dockerfile에서 `ARG PHP_VERSION`으로 버전 교체 가능하게 만들기
- `composer install → check-platform-reqs → audit`를 빌드 단계에서 강제
  - `check-platform-reqs`: [Composer CLI](https://getcomposer.org/doc/03-cli.md)
  - `audit`: [Composer CLI](https://getcomposer.org/doc/03-cli.md)

이 단계에서 빌드가 깨지는 팀은 대부분 extension이 원인입니다. 특히 8.4부터 PECL로 빠진 extension(예: IMAP)이 있으면 여기서 바로 드러납니다. [PHP 8.4 Release Announcement](https://www.php.net/releases/8.4/en.php)

### Day 2 (12/27): 스테이징에서 8.4/8.5/8.6 3종 리허설

- 동일한 앱 소스, 동일한 설정으로 이미지만 바꿔서 스테이징 기동
- `/__runtime.php`, `/healthz`를 기준으로 “정상”을 정의
- 장애가 나면 코드 수정인지/extension인지/이미지 빌드인지 원인을 라벨링

이 작업을 3버전 병렬로 돌려야 “8.6에서 터질 것”과 “8.4에서도 터질 것”을 분리할 수 있습니다. 분리하지 않으면 8.6 하나에 모든 이슈가 몰려 보이고, 결정이 왜곡됩니다.

### Day 3 (12/28): 프로덕션 Ring 0

- Ring 0에만 목표 버전(현실적으로는 8.4 또는 8.5)을 배포
- 요청 기반 런타임 진실(`/__runtime.php`)로 기대 버전 일치 확인
- error log에서 deprecated 폭증 여부 확인

### Day 4 (12/29): Ring 1(1%) + 롤백 리허설

- 1% 트래픽에서 latency, error rate, queue lag 관찰
- 의도적으로 한 번은 롤백(트래픽 스위치)을 실행해 본다
  - 롤백이 실제로 가능한지 확인하지 않은 상태에서 “원복 가능”은 의미가 없습니다.

### Day 5 (12/30): Ring 2/3

- 10% → 50%까지 확대
- 새 버전에서만 발생하는 이슈(특히 extension 누락/ini 설정 차이)를 수정

### Day 6 (12/31): 100% 전환과 잔존 8.2 제거

- 트래픽 100% 전환
- 더 이상 8.2가 요청을 처리하지 않도록 배포 대상에서 제거
- CI/빌드 이미지에서도 8.2를 기본값에서 제거

여기서 “제거”는 상징적 행동이 아니라, 2027-01-01부터는 8.2가 security support를 받지 못한다는 사실에 대한 운영적 반응입니다. [PHP Supported Versions](https://www.php.net/supported-versions.php)

## 6) 트레이드오프: 올해 연말 업그레이드를 망치는 선택들

### 패치 버전 고정 vs 마이너 라인 고정

- `php:8.6.1-fpm`처럼 패치 버전까지 고정하면 재현성은 좋아집니다.
- `php:8.6-fpm`처럼 마이너 라인을 고정하면 보안 패치 흡수는 편해집니다.

연말 리허설은 패치 고정으로 재현성을 확보하고, 연말 이후 운영은 마이너 라인 고정 + 정기 rebuild로 패치 흡수를 자동화하는 식으로 나누는 편이 낫습니다. 공식 이미지의 변형과 사용법은 Docker Hub 문서에 정리돼 있습니다. [php - Official Image](https://hub.docker.com/_/php)

### 공식 이미지 위에 Debian 패키지로 PHP를 또 설치하는 실수

공식 문서는 Debian 패키지로 PHP를 추가 설치하는 접근이 충돌을 만들 수 있다고 경고합니다. [docker-library/docs: PHP README](https://github.com/docker-library/docs/blob/master/php/README.md)

이 실수는 업그레이드 때만 사고로 드러납니다. 평소엔 “어쨌든 돌아가니까” 묻히는데, 버전을 올리면 어느 PHP가 실제로 실행되는지부터 불명확해집니다.

### 8.6으로 직행하려면 먼저 extension 의존성을 계약으로 문서화해야 한다

8.6은 지원 기간이 길고 매력적입니다. php.net 릴리스 공지에도 신기능이 정리돼 있습니다. [PHP 8.6 Release Announcement](https://www.php.net/releases/8.6/en.php)

하지만 운영 계약 관점에서는 “우리 서비스는 어떤 extension을 어떤 방식으로 공급받는가”가 먼저입니다.

- core 번들인지
- PECL인지
- 외부 벤더 클라이언트가 필요한지(OCI8 등)
- 폐쇄형/상용 로더/에이전트가 끼는지

OCI8처럼 PECL 페이지에서 지원 범위를 확인해야 하는 extension은 업그레이드 의사결정에 직접 영향을 줍니다. [PECL oci8](https://pecl.php.net/package/oci8)

## 7) 업그레이드 결정을 내리는 기준

연말 안전 업그레이드의 목적은 “최신 PHP”가 아니라 “지원되는 PHP로 안정적으로 이동”입니다. 그래서 나는 결정 기준을 단순화합니다.

1) 2027-01-01 이후에도 보안 패치를 받을 수 있어야 한다
- 8.2는 불가, 8.3 이상 필요. [PHP Supported Versions](https://www.php.net/supported-versions.php)

2) 우리 서비스의 extension/이미지/Composer 게이트가 자동으로 통과해야 한다
- `composer check-platform-reqs --lock`는 필수에 가깝습니다. [Composer CLI](https://getcomposer.org/doc/03-cli.md)
- `composer audit --locked`도 같이 묶어 “올려놓고 나서 취약 라이브러리 발견”을 줄입니다. [Composer CLI](https://getcomposer.org/doc/03-cli.md)

3) 롤백은 다운그레이드가 아니라 링 스위치로 구현돼야 한다
- 8.2로 돌아가는 롤백은 2027년부터는 운영 계약상 의미가 없습니다.

이 기준을 적용하면, 연말에는 대개 8.4 또는 8.5로 먼저 옮기고(운영 계약 변경 통과), 8.6은 extension/벤더 의존성이 정리된 뒤에 링을 넓히는 방식이 결과적으로 가장 안전합니다.

## 참고 자료

- [PHP Supported Versions](https://www.php.net/supported-versions.php)
- [PHP 8.2.37, 8.3.38, 8.4.29, 8.5.14, 8.6.1 Released](https://www.php.net/news/2026-12-17-1/php-8-2-37-php-8-3-38-php-8-4-29-php-8-5-14-and-php-8-6-1-released)
- [PHP 8 ChangeLog](https://www.php.net/ChangeLog-8.php)
- [PHP 8.4 Release Announcement](https://www.php.net/releases/8.4/en.php)
- [PHP Manual: IMAP Installation](https://www.php.net/manual/en/imap.installation.php)
- [php - Official Image](https://hub.docker.com/_/php)
- [docker-library/docs: PHP README](https://github.com/docker-library/docs/blob/master/php/README.md)
- [Composer Config: platform](https://getcomposer.org/doc/06-config.md)
- [Composer CLI: check-platform-reqs, audit](https://getcomposer.org/doc/03-cli.md)
- [PECL oci8](https://pecl.php.net/package/oci8)
- [OpenSSL 3.0 EOL 이후 런타임을 안전하게 퇴역시키는 운영 설계](https://daewooki.github.io/posts/retire-openssl-3-0-safely/)
- [Drupal 코어 보안 릴리스를 정기 배포 이벤트로 운영하기](https://daewooki.github.io/posts/drupal-core-security-release-rollout-playbook/)
- [PHP2Shell 긴급 패치 런북: PHP 런타임 결함이 운영을 강제할 때](https://daewooki.github.io/posts/php2shell-runtime-patch-runbook/)
- [Playwright 1.57 업그레이드 체크리스트: 테스트 러너 계약 점검](https://daewooki.github.io/posts/playwright-157-test-runner-contract/)
- [Matomo 6 업그레이드에서 운영이 깨지는 지점들](https://daewooki.github.io/posts/matomo-6-selfhost-upgrade-pitfalls/)

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
