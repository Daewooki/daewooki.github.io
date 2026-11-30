---
title: "Matomo 6 업그레이드에서 운영이 깨지는 지점들"
description: "Matomo 6.0.0의 요구사항 상향과 스크립트 제거가 셀프호스팅 업그레이드 절차를 어떻게 바꾸는지 정리합니다."
date: 2026-11-30 13:34:46 +0900
categories: ["News", "OpenSource"]
tags: ["matomo", "self-hosting", "php", "mysql", "upgrade"]
render_with_liquid: false
---

## Matomo 6.0.0에서 운영이 먼저 깨지는 변경들

2026-11-23에 Matomo 6.0.0이 공개됐습니다. 공식 changelog가 명시하는 첫 번째 메시지는 기능이 아니라 바닥 조건입니다. Matomo 6은 PHP 8.1+와 MySQL 8.0 또는 MariaDB 10.6을 요구합니다. 업그레이드 자체도 `log_visit`에 consent 컬럼을 추가하고 `log_page_view_time` 테이블을 만드는 스키마 변경을 포함합니다. 큰 설치에서는 이 단계가 가장 오래 걸릴 수 있다고 문서가 못 박습니다. [Matomo 6.0.0 changelog](https://matomo.org/changelog/matomo-6-0-0/)

운영 자동화 측면에서 더 눈에 띄는 건 제거입니다. 오래 쓰이던 `./misc/cron/archive.sh`가 삭제됐고, deprecated Git console commands도 같이 정리됐습니다. 문구 자체가 직설적입니다. `archive.sh` 대신 `core:archive`를 쓰라고 안내합니다. 그리고 `glob()`가 `disable_functions`에 들어 있으면 안 된다고까지 명시합니다. 이건 보안 하드닝 템플릿을 그대로 끌고 온 조직에서 실제로 걸리는 함정입니다. [Matomo 6.0.0 changelog](https://matomo.org/changelog/matomo-6-0-0/)

요약하면 **업그레이드 난이도가 코드 변경이 아니라 런타임/DB/자동화 절차 변경으로 이동**했습니다. 기능 추가는 릴리스 노트 읽고 넘어가면 되지만, 삭제와 요구사항 상향은 운영팀의 일정과 장애 예산을 직접 건드립니다.

## 업그레이드 수요가 한 번에 몰리는 구조

Matomo 쪽도 이 릴리스를 오래 쌓아 올린 메이저로 포지셔닝합니다. Matomo 6.0.0은 2023-12 이후 첫 메이저 릴리스라고 적혀 있습니다. [Matomo 6.0.0 changelog](https://matomo.org/changelog/matomo-6-0-0/)

여기서 기준점이 되는 이전 메이저는 Matomo 5.0.0이고, 날짜는 2023-12-19입니다. [Matomo 5.0.0 changelog](https://matomo.org/changelog/matomo-5-0-0/)

메이저 릴리스 공백이 길면 업그레이드 수요가 두 가지 형태로 쌓입니다.

1) 보안/컴플라이언스 압박이 누적됩니다. Matomo 공식 블로그도 Matomo 6 업그레이드를 보안과 통제의 관점에서 설명하면서 Matomo 5는 security와 critical bug fixes만 받는다고 말합니다. [Matomo 6 블로그 글](https://matomo.org/blog/2026/11/matomo-6-new-version-numbers-trust-faster/)

2) 플러그인/테마 생태계가 메이저에 맞춰 한 번에 움직입니다. 조직 내부 플러그인이든 Marketplace 플러그인이든, 메이저는 호환성 검증을 새로 해야 하고, 그 순간 운영 변경이 동반됩니다.

또 하나 현실적인 압박은 Cloud와 On-Premise 사이의 시간차입니다. Matomo는 Cloud가 2026-09-28부터 이미 Matomo 6을 쓰고 있다고 공개했고, On-Premise는 2026-11-23부터 이용 가능하다고 정리했습니다. Cloud는 공급자가 업그레이드를 대신해주지만, 셀프호스팅은 그 차액만큼 운영자가 떠안습니다. [Matomo 6 블로그 글](https://matomo.org/blog/2026/11/matomo-6-new-version-numbers-trust-faster/)

## PHP 8.1+ 강제: 런타임 업그레이드가 배포 전략을 바꾼다

Matomo 6의 PHP 8.1+ 요구는 단순히 `php -v`를 올리는 문제가 아닙니다. 셀프호스팅에서 PHP는 대개 다음 중 하나로 존재합니다.

- OS 패키지로 설치된 PHP-FPM + Nginx/Apache 구성
- Docker 이미지(공식 `matomo` 이미지)로 PHP가 같이 들어온 구성
- Kubernetes에서 PHP-FPM 컨테이너 + web 컨테이너 조합

여기서 첫 번째 케이스가 가장 고통스럽습니다. OS 업그레이드(또는 외부 저장소 도입), PHP extension 재설치, FPM 설정 차이, OPcache 기본값 변화, `disable_functions` 정책 재검토까지 이어집니다.

Matomo는 Matomo 6에서 PHP 8.1+를 강제한다고 티켓 번호까지 걸어두었습니다. 이건 선택지가 아니라 차단 조건입니다. [Matomo 6.0.0 changelog](https://matomo.org/changelog/matomo-6-0-0/)

운영에서 중요해지는 포인트는 두 가지입니다.

- **배포 단위가 애플리케이션이 아니라 런타임 묶음**으로 바뀝니다. Matomo만 따로 업데이트할 수 없고, PHP 업그레이드가 같이 가야 합니다.
- 장애가 나면 롤백도 런타임 롤백이 됩니다. PHP minor 차이로도 serialization/extension 동작이 바뀔 수 있어, 단순히 Matomo 디렉터리만 되돌리는 방식이 덜 안전해집니다.

내 경우 이런 상황에서는 PHP를 OS와 분리하는 쪽(컨테이너화)으로 결정을 내리는 편입니다. Matomo 자체가 웹 애플리케이션이고, PHP 런타임이 강하게 엮이기 때문에, OS 패키지 체인을 따라가면 다음 메이저에서도 같은 종류의 비용을 또 내게 됩니다.

### 업그레이드 전 런타임 점검 명령

아래는 운영자가 실제로 남겨야 하는 출력입니다. 스테이징/프로덕션 비교에도 그대로 씁니다.

```bash
# 현재 PHP
php -v
php -m | sort

# Matomo 설치 디렉터리에서
sudo -u www-data ./console core:version
sudo -u www-data ./console diagnostics:run
```

`diagnostics:run`은 Matomo가 제공하는 전체 진단 커맨드이고, 플러그인/권한/확장/아카이빙 상태를 한 번에 보여주는 쪽이라 업그레이드 전후 비교에 적합합니다. [Matomo Console Command Reference](https://matomo.org/faq/general/faq_21827/)

## MySQL 8.0 / MariaDB 10.6 요구: DB 업그레이드가 사실상 본작업

Matomo 6의 DB 요구사항은 MySQL 8.0 또는 MariaDB 10.6입니다. 운영에서 이 한 줄이 의미하는 건, Matomo 애플리케이션 업그레이드보다 DB 마이그레이션이 먼저라는 뜻입니다. [Matomo 6.0.0 changelog](https://matomo.org/changelog/matomo-6-0-0/)

Matomo는 여기서 한 번 더 나갑니다. 이제 DB 서버 타입을 실제로 검증하고, MariaDB Enterprise/Community를 구분하며, 실험적 TiDB schema를 제거했다고 밝힙니다. 기존에 우회 구성이나 비표준 DB를 얹어두었던 설치는 업그레이드가 아니라 설계 변경으로 취급해야 합니다. [Matomo 6.0.0 changelog](https://matomo.org/changelog/matomo-6-0-0/)

운영 리스크는 보통 세 덩어리로 나뉩니다.

1) **DB 메이저 업그레이드 자체의 위험**: 인증 플러그인 기본값, charset/collation, optimizer 변화, replication 호환성 등.
2) Matomo 6이 수행하는 스키마 변경의 잠재 비용: `ALTER TABLE`이 대용량 테이블에서 잠금을 유발할 수 있습니다. Matomo도 `log_visit` 변경이 오래 걸릴 수 있다고 명시합니다. [Matomo 6.0.0 changelog](https://matomo.org/changelog/matomo-6-0-0/)
3) 아카이빙 워크로드의 변화: page report 아카이빙 방식 변경(기본 적용 범위는 신규 설치 중심)이 성능/스토리지 패턴을 바꿀 수 있습니다. 이 부분은 수치가 아니라 리소스를 흔듭니다. [Matomo 6 블로그 글](https://matomo.org/blog/2026/11/matomo-6-new-version-numbers-trust-faster/)

### 컨테이너 기반이라면: DB 이미지를 먼저 올리는 리허설이 이득

Docker/Compose로 Matomo를 운영하는 경우, Matomo 컨테이너를 올리기 전에 DB 컨테이너부터 올려서 데이터 디렉터리 업그레이드 절차를 리허설할 수 있습니다. 여기서 실수하면 Matomo까지 같이 죽는 게 아니라 DB 레이어에서 멈추기 때문에 원인 분리가 됩니다.

아래는 MariaDB 10.6을 쓰는 Matomo 6 예시입니다. 핵심은 DB 버전을 Matomo 6 요구사항에 맞춰 고정하는 겁니다.

```yaml
# docker-compose.yml
services:
  db:
    image: mariadb:10.6
    environment:
      MARIADB_ROOT_PASSWORD: ${MARIADB_ROOT_PASSWORD}
      MARIADB_DATABASE: matomo
      MARIADB_USER: matomo
      MARIADB_PASSWORD: ${MARIADB_PASSWORD}
    volumes:
      - ./data/db:/var/lib/mysql

  matomo:
    image: matomo:6.0.0-fpm
    environment:
      MATOMO_DATABASE_HOST: db
      MATOMO_DATABASE_ADAPTER: mysql
      MATOMO_DATABASE_TABLES_PREFIX: matomo_
      MATOMO_DATABASE_USERNAME: matomo
      MATOMO_DATABASE_PASSWORD: ${MARIADB_PASSWORD}
      MATOMO_DATABASE_DBNAME: matomo
    volumes:
      - ./data/matomo:/var/www/html
    depends_on:
      - db
```

Matomo 6.0.0 공식 이미지 태그는 `matomo:6.0.0-fpm`, `matomo:6.0.0-apache`, `matomo:6.0.0` 형태로 제공됩니다. 운영에서는 `latest` 대신 릴리스 태그 고정이 더 안전합니다. [Matomo Docker tags](https://hub.docker.com/_/matomo/tags)

DB 업그레이드 리허설에서 확인해야 하는 건 단순 기동 여부가 아닙니다.

- DB 컨테이너가 기존 데이터 디렉터리를 마이그레이션하는 동안 생성하는 로그
- 업그레이드 후 `SELECT` latency가 튀는 구간
- replication을 쓰고 있다면 replica 재구성/재동기화 절차

이 작업이 Matomo 업그레이드보다 오래 걸리는 경우가 흔합니다. 그러면 전체 업그레이드의 크리티컬 패스가 Matomo 릴리스가 아니라 DB 윈도우로 바뀝니다.

## archive.sh 제거: cron 한 줄이 사라졌을 뿐인데

Matomo 운영에서 제일 자주 자동화되는 건 archiving입니다. 트래픽이 조금만 올라가도 브라우저 트리거 아카이빙을 끄고 백그라운드 archiving을 돌리는 구성이 표준이기 때문입니다.

그동안 많은 설치가 `./misc/cron/archive.sh`를 cron에서 호출해왔는데, Matomo 6에서 이 스크립트가 제거됐습니다. [Matomo 6.0.0 changelog](https://matomo.org/changelog/matomo-6-0-0/) 또한 개발자 문서도 deprecated archiving script가 삭제됐다고 명시합니다. [Matomo Developer Changelog](https://developer.matomo.org/changelog)

대체 경로는 문서가 정해줍니다. `./console core:archive`입니다. 공식 FAQ도 cron 예시를 `core:archive`로 제공합니다. [Auto-Archiving FAQ](https://matomo.org/faq/on-premise/how-to-set-up-auto-archiving-of-your-reports/)

문제는 대체 커맨드가 있다는 사실이 아니라, 운영 자동화가 흔히 다음처럼 굳어 있다는 점입니다.

- 서버 provisioning 템플릿에 `archive.sh` 경로가 하드코딩돼 있음
- `archive.sh` 출력 포맷을 파싱해 모니터링 메트릭을 만들었음
- 여러 Matomo 인스턴스를 한 서버에서 굴리면서 스크립트가 제공하던 편의 기능에 기대고 있었음

Matomo 6 업그레이드는 이런 자동화를 한꺼번에 재작성하게 만듭니다. 나는 이런 종류의 변화가 기능 추가보다 장애로 더 직결된다고 봅니다.

### core:archive로 바꾸면서 같이 고쳐야 하는 설정

cron archiving을 안정적으로 돌리려면, 브라우저 트리거 아카이빙을 단순히 끄는 정도로 끝내면 안 됩니다. Matomo는 `browser_archiving_disabled_enforce = 1` 설정을 권장합니다. 공식 FAQ에도 이 설정이 등장합니다. [Auto-Archiving FAQ](https://matomo.org/faq/on-premise/how-to-set-up-auto-archiving-of-your-reports/)

이 변화는 upgrade 작업 순서를 바꿉니다.

- 먼저 `core:archive`가 실제로 잘 돌도록 스케줄링을 구성
- 그 다음에 브라우저 트리거를 enforce로 막음

순서를 바꾸면 대시보드/리포트가 갑자기 느려지거나, 특정 segment 리포트가 열릴 때마다 실시간 아카이빙이 폭발하는 상황을 피할 수 있습니다.

### systemd timer로 core:archive를 운영하는 예시

cron이 나쁘다는 얘기가 아니라, 장애 대응과 관측성이 systemd timer 쪽이 더 낫게 나오는 경우가 많습니다. 특히 셀프호스팅에서 archiving은 CPU/IO를 지속적으로 쓰는 배치이기 때문에, journald 로그와 종료 코드가 자연스럽게 남는 구성이 디버깅 시간을 줄입니다.

아래 예시는 Matomo가 `/var/www/matomo`에 있고, URL이 `https://analytics.example.com/`인 케이스입니다.

`/etc/systemd/system/matomo-archive.service`

```ini
[Unit]
Description=Matomo core:archive
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
User=www-data
WorkingDirectory=/var/www/matomo
ExecStart=/usr/bin/php /var/www/matomo/console core:archive --url=https://analytics.example.com/
# 실패하면 systemd가 non-zero를 기록합니다.
```

`/etc/systemd/system/matomo-archive.timer`

```ini
[Unit]
Description=Run Matomo archiving periodically

[Timer]
OnBootSec=5min
OnUnitActiveSec=5min
AccuracySec=30s
Persistent=true

[Install]
WantedBy=timers.target
```

적용:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now matomo-archive.timer
sudo systemctl list-timers --all | grep matomo-archive
sudo journalctl -u matomo-archive.service -n 200 --no-pager
```

Matomo 문서가 Docker 기준으로도 `core:archive`를 300초마다 돌리는 구성을 예시로 보여주는 걸 보면, 이 워크로드는 짧은 주기로 돌리는 쪽이 일반적입니다. 다만 트래픽/사이트 수/segment 수에 따라 5분이 과한 경우도 있으니, 실행 시간이 주기보다 길어지면 주기를 늘리는 쪽으로 조정합니다. [Install Matomo with Docker FAQ](https://matomo.org/faq/how-to-install/install-matomo-with-docker/)

## 제거된 커맨드/폴리필이 만드는 배포 자동화의 빈틈

Matomo 6에서 제거된 건 `archive.sh`만이 아닙니다.

- deprecated Git console commands 제거
- 오래된 PHP polyfills 제거
- jQuery UI `liveWidget` 제거(대체는 Vue 컴포넌트)

이 중 운영에 직접 걸리는 건 Git console commands 쪽입니다. 조직에 따라 Matomo 설치 디렉터리를 git checkout으로 관리하고, 배포 파이프라인에서 Matomo 내부의 `git:*` 커맨드를 호출해 업데이트하는 경우가 있습니다. Matomo가 제공하던 편의 커맨드가 사라지면, 배포가 멈추는 게 아니라 더 나쁜 형태로 변합니다.

- 업데이트는 된 줄 알았는데, 실제로는 코드가 안 바뀌었다
- 플러그인 업데이트만 되고 코어는 그대로다
- 권한/소유자가 섞여서 다음 업데이트부터 깨진다

이 유형은 장애가 바로 터지지 않고, 다음 배치(core:archive)에서 조용히 누적되다가 리포트가 늦게 갱신되는 방식으로 표면화됩니다.

또 한 가지는 `glob()` 제약입니다. Matomo 6.0.0 changelog에 `glob()`을 `disable_functions`에서 빼라고 명시돼 있습니다. PHP hardening 템플릿에서 관성적으로 막아두는 함수라 실제로 자주 걸립니다. 업그레이드 체크리스트에 넣지 않으면, 릴리스 후에야 이유 모를 에러로 시간을 버립니다. [Matomo 6.0.0 changelog](https://matomo.org/changelog/matomo-6-0-0/)

### diagnostics:unexpected-files를 업그레이드 절차에 포함시키는 이유

메이저 업그레이드에서 흔히 겪는 문제는 반쯤 업그레이드된 파일 상태입니다. 수동 업그레이드를 했다가 중단되거나, 권한 문제로 일부 파일이 덮어쓰기 실패하면 UI에서는 애매한 에러만 보입니다.

Matomo는 `diagnostics:unexpected-files`를 공식 보안 체크리스트에서도 언급합니다. 업그레이드 직후(그리고 롤백 직후)에는 이 커맨드로 잔여 파일을 확인하는 게 운영적으로 낫습니다. [Matomo Security Checklist PDF](https://matomo.org/wp-content/uploads/2026/02/GUIDE-Matomo-Security-Checklist.pdf)

```bash
sudo -u www-data ./console diagnostics:unexpected-files
```

자동 삭제 옵션도 있지만, 운영에서 이걸 상시 자동화하는 건 위험합니다. Matomo 디렉터리에 배포 편의용 파일을 일부러 떨어뜨리는 조직도 있고, 그 파일까지 unexpected로 잡힐 수 있기 때문입니다.

## 플러그인·테마 호환성: 기능보다 빌드 체인이 위험하다

셀프호스팅 Matomo에서 플러그인과 테마는 기능 그 자체이기도 하지만, 업그레이드 리스크의 대부분이기도 합니다. Matomo 6은 플러그인 개발자 관점에서 deprecated API를 정리했고, 프론트엔드 빌드 체인을 Vue CLI에서 Vite로 옮겼습니다. Node 24 요구도 같이 따라옵니다. [Matomo 5→6 Plugin Migration Guide](https://developer.matomo.org/guides/migrate-matomo-5-to-6) [Matomo 6.0.0 changelog](https://matomo.org/changelog/matomo-6-0-0/)

운영자가 여기서 신경 써야 하는 포인트는 두 가지입니다.

1) Marketplace 플러그인은 결국 각 플러그인 릴리스 속도에 종속됩니다. Matomo가 메이저를 냈다고 해서 모든 플러그인이 그날 호환되는 게 아닙니다. Matomo 공식 블로그도 업그레이드 체크리스트에 third-party plugin 업데이트/준비 여부를 포함합니다. [Matomo 6 블로그 글](https://matomo.org/blog/2026/11/matomo-6-new-version-numbers-trust-faster/)

2) 사내 플러그인/커스텀 테마가 있다면 더 복잡해집니다. 빌드 체인 변경은 CI 이미지부터 건드리게 만들고, Node 버전/빌드 옵션/산출물 경로까지 연쇄적으로 흔듭니다.

특히 Matomo 6은 Vite로 옮기면서 `vue:build` 산출물에서 unminified UMD 번들을 더 이상 만들지 않는다고 문서에 적었습니다. 리포지터리에 과거 산출물을 커밋해두던 팀이라면 이 변화가 diff 폭탄을 만들 수도 있습니다. [Matomo 5→6 Plugin Migration Guide](https://developer.matomo.org/guides/migrate-matomo-5-to-6)

운영 관점에서는 호환성 검증의 출발점을 플러그인 인벤토리로 잡는 게 낫습니다.

```bash
# 플러그인 목록 덤프 (업그레이드 전/후 비교용)
sudo -u www-data ./console plugin:list
```

`plugin:list`는 Matomo 공식 CLI 레퍼런스에 포함돼 있고, 업그레이드 계획/디버깅에 유용한 커맨드로 소개됩니다. [Matomo Console Command Reference](https://matomo.org/faq/general/faq_21827/)

여기서 중요한 건 플러그인 목록을 보는 게 아니라, 업그레이드 실패 시 롤백 플랜에 플러그인까지 같이 포함시키는 겁니다. 코어만 내리고 플러그인은 그대로 두면, DB 마이그레이션과 맞물려 더 애매해지는 경우가 생깁니다.

## 스테이징→카나리→전면: 검증 순서와 체크포인트

삭제/요구사항 상향이 들어간 메이저는 기능 검증보다 운영 검증 순서가 중요해집니다. 내가 권하는 순서는 스테이징→카나리→전면입니다. 이 순서 자체는 흔하지만, Matomo 6에서는 무엇을 우선 검증할지가 달라집니다.

이 주제는 예전에 Discourse 월간 릴리스나 Grafana 패치 업그레이드 검증 자동화를 다루면서 반복해서 느꼈던 결론과 맞닿아 있습니다. 업그레이드 자동화는 도구 선택이 아니라, 검증 경로를 설계하는 일에 더 가깝습니다.

- [Discourse 월간 릴리스에 맞춘 셀프호스팅 업그레이드 운영](https://daewooki.github.io/posts/discourse-monthly-release-selfhost-upgrade-automation/)
- [Grafana 패치 업그레이드 검증 자동화 설계](https://daewooki.github.io/posts/grafana-patch-upgrade-automation/)

### 1) 스테이징: 업그레이드 자체가 끝까지 가는지부터 확인

스테이징에서의 첫 목표는 UI가 뜨는 게 아닙니다.

- DB 요구사항을 만족하는 환경에서
- Matomo 6 파일을 배포하고
- 업그레이드 마이그레이션이 끝까지 완료되며
- `core:archive`가 정상 종료하는지

여기까지가 1차 목표입니다.

스테이징 체크리스트를 커맨드 기반으로 고정하면, 사람의 기억에 덜 의존하게 됩니다.

```bash
set -euo pipefail

sudo -u www-data ./console core:version
sudo -u www-data ./console diagnostics:run

# archiving이 실제로 돈다는 증거를 남깁니다.
# --url은 Matomo base URL이어야 합니다.
sudo -u www-data ./console core:archive --url=https://staging-analytics.example.com/
```

`diagnostics:run`은 UI의 System Check와 비슷한 진단을 CLI에서 돌려주는 커맨드로 소개돼 있습니다. 업그레이드 직후 UI가 깨져도 이걸로 상태를 잡을 수 있습니다. [Matomo Console Command Reference](https://matomo.org/faq/general/faq_21827/)

스테이징에서 특히 봐야 하는 지표는 `core:archive` 실행 시간입니다. 아카이빙이 주기(예: 5분)보다 길어지면, 프로덕션에서는 결국 backpressure가 쌓이고 리포트가 뒤처집니다. Matomo FAQ도 실행 시간이 길어지면 cron 주기를 늘리라고 직접 언급합니다. [Auto-Archiving FAQ](https://matomo.org/faq/on-premise/how-to-set-up-auto-archiving-of-your-reports/)

### 2) 카나리: 기능이 아니라 운영 경로를 한 번만 현실 트래픽에 태운다

Matomo는 특성상 사용자-facing 서비스라기보다 내부 지표 서비스인 경우가 많습니다. 그래서 카나리 배포를 건너뛰기 쉬운데, Matomo 6에서는 카나리가 의미가 있습니다.

- core:archive가 프로덕션 데이터 규모에서 어떻게 흔들리는지
- DB 마이그레이션 이후 쿼리 패턴이 어떻게 변했는지
- 플러그인/테마가 특정 리포트 진입 시점에만 터지는지

이건 스테이징의 샘플 데이터로 재현이 잘 안 됩니다.

카나리는 트래픽 라우팅이 아니라, 사이트 단위 분리로도 구현됩니다. Matomo는 여러 site id를 운영하는 경우가 흔하니, 특정 site id만 Matomo 6 인스턴스에 붙여 보는 방식이 가능합니다. 여기서 중요한 건, Matomo 6이 숫자 계산 방식이나 bot filtering 변화로 수치가 바뀔 수 있다고 공지하고 있다는 점입니다. 카나리는 수치 비교가 아니라, 시스템 안정성과 처리량을 보는 단계로 두는 편이 낫습니다. [Matomo 6 블로그 글](https://matomo.org/blog/2026/11/matomo-6-new-version-numbers-trust-faster/)

### 3) 전면: 롤백의 단위가 DB까지 포함되는지 확정

Matomo 6 업그레이드에서 가장 위험한 롤백 환상은 Matomo 디렉터리만 되돌리면 된다고 믿는 겁니다.

- DB 메이저 업그레이드가 선행됐다면 롤백은 이미 DB 레벨에서 복잡해집니다.
- Matomo 6이 추가한 스키마 변경이 적용됐다면, Matomo 5로 내릴 때 호환이 보장되지 않습니다.

따라서 전면 배포의 조건은 단순합니다.

- DB 백업/스냅샷으로 특정 시점 복구가 실제로 가능한 상태
- 복구 시나리오 리허설 완료

이건 systemd 안정 릴리스/백포트 정책을 정할 때도 같은 결론으로 귀결됐습니다. 되돌릴 수 없는 업그레이드라면 정책부터 달라져야 합니다.

- [systemd 안정 릴리스와 운영 기준: 백포트 vs 자체 업그레이드](https://daewooki.github.io/posts/systemd-stable-backport-vs-upgrade-policy/)

## 앞으로 지켜볼 것: Matomo 6.0 이후 패치라인과 생태계 반응

Matomo 6.0.0은 요구사항 상향과 제거가 한꺼번에 들어간 메이저입니다. 이런 릴리스는 보통 6.0.1~6.0.x에서 운영자들이 실제로 밟은 지뢰가 빠르게 반영되는지 보는 게 중요합니다.

특히 플러그인 생태계는 Matomo 코어 일정과 다르게 움직입니다.

- Marketplace 플러그인의 Matomo 6 호환 릴리스 속도
- 커스텀 테마가 의존하는 Less 변수/프론트엔드 빌드 체인 변화의 여파
- 기존 자동화가 의존하던 스크립트/커맨드 제거에 대한 현장 사례

운영 관점에서는 메이저 당일 업그레이드보다, 최소한 첫 패치 릴리스 이후(그리고 주요 플러그인의 호환 버전이 정리된 이후)로 타이밍을 잡는 편이 비용이 덜 드는 경우가 많습니다. 다만 Matomo 6은 아예 런타임/DB floor를 바꿨기 때문에, 미루는 동안에도 결국 같은 비용을 미래로 이월하는 셈입니다.

## 지금 시점의 결론

Matomo 6.0.0(2026-11-23)은 기능 릴리스라기보다 운영 모델 재정의에 가깝습니다. PHP 8.1+와 MySQL 8.0/MariaDB 10.6 요구는 애플리케이션 업그레이드를 인프라 업그레이드로 바꾸고, `archive.sh` 제거는 자동화 자산의 재작성 비용을 강제합니다. 플러그인/테마는 이제 API 호환성만이 아니라 빌드 체인까지 함께 검증해야 하는 대상으로 커졌습니다. 

결국 Matomo 6 업그레이드는 버전만 올리는 작업이 아니라, 스테이징→카나리→전면으로 검증 경로를 설계하고, DB까지 포함한 롤백 가능성을 확정한 뒤에 진행해야 하는 운영 작업입니다.

## 참고 자료

- [Matomo 6.0.0 changelog](https://matomo.org/changelog/matomo-6-0-0/)
- [Matomo 6: numbers you can trust, answers you get faster](https://matomo.org/blog/2026/11/matomo-6-new-version-numbers-trust-faster/)
- [Matomo 5.0.0 changelog](https://matomo.org/changelog/matomo-5-0-0/)
- [Matomo Developer Changelog](https://developer.matomo.org/changelog)
- [Migrate Plugin from Matomo 5.X to Matomo 6](https://developer.matomo.org/guides/migrate-matomo-5-to-6)
- [How to set up Auto-Archiving (CRON) of your reports](https://matomo.org/faq/on-premise/how-to-set-up-auto-archiving-of-your-reports/)
- [Matomo Console Command Reference](https://matomo.org/faq/general/faq_21827/)
- [Install Matomo with Docker](https://matomo.org/faq/how-to-install/install-matomo-with-docker/)
- [Matomo Docker Official Image tags](https://hub.docker.com/_/matomo/tags)
- [Matomo Security Checklist](https://matomo.org/wp-content/uploads/2026/02/GUIDE-Matomo-Security-Checklist.pdf)
- [Discourse 월간 릴리스에 맞춘 셀프호스팅 업그레이드 운영](https://daewooki.github.io/posts/discourse-monthly-release-selfhost-upgrade-automation/)
- [Grafana 패치 업그레이드 검증 자동화 설계](https://daewooki.github.io/posts/grafana-patch-upgrade-automation/)
- [systemd 안정 릴리스와 운영 기준: 백포트 vs 자체 업그레이드](https://daewooki.github.io/posts/systemd-stable-backport-vs-upgrade-policy/)

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
