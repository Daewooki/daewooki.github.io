---
title: "Android QPR2 패치 레벨로 플릿 준수율 계약 세우기"
description: "Android 17 QPR2 보안 릴리스가 SPL 2026-12-01을 ‘포함 범위’의 경계로 못 박았습니다. 이 표기를 운영 계약으로 삼아 MDM 신호, 벤더 지연 SLO, 예외 정책을 문서화합니다."
date: 2026-12-07 13:02:01 +0900
categories: ["News", "Mobile"]
tags: ["android", "security-patch-level", "qpr", "mdm", "fleet-compliance", "slo"]
render_with_liquid: false
---

## 무슨 일이 있었나: QPR2 문서가 SPL 경계를 단일 값으로 고정했다

Android 17 QPR2 Security Release Notes가 2026년 12월 1일에 공개됐고, 해당 문서가 이번 릴리스의 적용 범위를 **SPL 2026-12-01** 하나로 정의했습니다. “Android 17 QPR2 devices with a security patch level of 2026-12-01 or later are protected…”라는 문장 자체가 운영 관점에선 계약 문구에 가깝습니다.[^1]

보안팀/운영팀 입장에서는 “이번 달 패치를 적용했다” 같은 표현보다 “SPL이 2026-12-01 이상이다”가 훨씬 검증 가능하고, 감사 대응에서도 문서-신호-지표가 일직선으로 연결됩니다.

이번 릴리스에 포함된 취약점 수(85건)와 분포(예: System에 Critical 1건 포함) 같은 정량 요약은 2차 소스로도 충분히 확인할 수 있는데, 중요한 건 숫자보다 **SPL 기준선이 문서에 명시**됐다는 점입니다. SecurityWeek도 “Android devices running the Android 17 QPR2 release with a security patch level of 2026-12-01 or later contain fixes for all these vulnerabilities.”라고 재확인했습니다.[^2]

여기서 운영적으로 더 눈에 띄는 건 ‘인덱스 페이지의 공백’입니다. 2026-12-07 KST(월) 시점에 Android Security Bulletins 인덱스는 최신 항목이 2026년 11월까지로 보입니다.[^3] Pixel Update Bulletins 인덱스 역시 2026년 11월까지만 나열돼 있습니다.[^4]

정리하면, 문서상으로는 2026-12-01 SPL이 “적용 완료”의 경계로 확정됐고, 인덱스(월간 ASB, Pixel bulletin)는 같은 타이밍에 정렬되지 않았습니다. 이 비대칭 때문에 플릿 준수율을 계산할 때 “월간 ASB를 기준으로 한다” 같은 기존 습관이 그대로 통하지 않습니다.

## 패치 레벨을 운영 계약으로 삼으면 무엇이 바뀌나

예전 글에서 Android Security Bulletin을 “패치 레벨 기반 계약”으로 쓰는 흐름은 이미 정리했습니다.
- [Android Security Bulletin 패치 레벨로 플릿 업데이트 운영하기](https://daewooki.github.io/posts/android-spl-fleet-operations/)
- [Android Security Bulletin 패치 레벨을 플릿 운영 계약으로 굳히는 법](https://daewooki.github.io/posts/android-asb-fleet-contract-policy/)

이번에 다시 정리하는 이유는 QPR2가 ‘분기 릴리스’ 형태로 나오면서, 운영 계약의 시작 시점과 준수율 산정 시점이 더 빨리 당겨졌기 때문입니다.

### 1) 계약의 기준이 “배포일”이 아니라 “문서 공개일”로 이동한다

Android Security Bulletins 인덱스는 원칙적으로 “첫 번째 월요일”에 게시된다고 밝힙니다.[^3] 그런데 QPR2 Security Release Notes는 2026-12-01(화)에 게시됐습니다.[^1]

운영 계약을 문서에 고정하면, 준수율(coverage) 관리의 출발점은 OTA가 내 단말에 도착한 날이 아니라 “문서가 공개된 날”이 됩니다. 이 차이는 SLO를 만들 때 특히 중요합니다. 문서 공개 후 며칠이 지났는지에 따라, 같은 준수율 숫자라도 의미가 완전히 달라집니다.

### 2) SPL은 ‘날짜처럼 보이지만’, 정책상 “커버리지 경계값”이다

SPL(YYYY-MM-DD)은 종종 배포일로 오해됩니다. 실제 운영에서 자주 보는 혼선이 “오늘이 12/3인데 보안 패치 날짜가 12/5로 찍혔다” 같은 케이스입니다. 이건 미래에서 온 업데이트가 아니라, SPL이 ‘릴리스/패치 묶음의 타깃 날짜’라는 설계 때문입니다(커뮤니티에서도 같은 혼선이 반복됩니다).[^5]

즉 SPL을 계약으로 쓰면, 날짜를 달력 이벤트로 해석하지 않고 “이 값 이상이면 해당 문서에 나열된 이슈를 모두 포함한다”로 해석하게 됩니다.

### 3) 단일 준수율이 아니라 ‘세그먼트 준수율’이 된다

QPR2 문구는 “Android 17 QPR2 devices…”로 시작합니다.[^1] 이건 운영적으로 중요한 제한입니다.

내 플릿이 Android 17만 있는 조직은 드뭅니다. 대부분 Android 15/16/17이 공존하고, 일부는 레거시(업데이트 종료 직전)도 섞입니다. 이때 QPR2 문서 하나로 “전 플릿이 2026-12-01 SPL 이상이어야 한다”라고 단정하면, 정책은 깔끔해지지만 실제론 불가능하거나(레거시), 의미가 흐려집니다(다른 브랜치의 백포트가 동일 범위를 보장하는지 확신하기 어렵기 때문).

그래서 준수율을 “전 플릿 단일 숫자”가 아니라 다음처럼 쪼개야 합니다.

- Android 17(QPR2 트랙) 코호트: SPL >= 2026-12-01
- Android 16 이하(월간 ASB 트랙) 코호트: ‘해당 월간 ASB가 실제로 게시된 시점’의 SPL 정책(보통 -05까지 포함) 또는 조직 내부 기준선
- 예외(통신사 펌웨어, EoL, 특수 단말): 별도 정책 문서로 분리

이 분리가 돼야 “플릿 준수율”이라는 숫자가 의사결정에 쓸모가 생깁니다.

## MDM/EMM에서 수집 가능한 신호: SPL 하나로 부족한 이유와 보강 방법

운영 계약을 SPL로 잡을 때, 실제로 MDM/EMM이 어떤 신호를 줄 수 있는지부터 문서화해야 합니다. 신호를 모르면, SLO도 예외도 결국 사람의 말로 굴러갑니다.

여기서는 ‘수집 가능’과 ‘운영에 쓰기 적합’을 분리해서 봅니다. 가능한 걸 다 모으는 게 아니라, 감사/사고 대응에서 재현 가능한 신호를 우선합니다.

### 1) Android Management API: securityPatchLevel은 기본값이고, systemUpdateInfo가 운영을 바꾼다

Android Management API의 Device 리소스는 `securityPatchLevel`을 1차 신호로 제공합니다(예: `2016-05-01` 형태).[^6]

이 값만으로도 “계약 준수 여부”는 계산할 수 있습니다. 다만 운영에서는 항상 같은 질문이 따라옵니다.

- “업데이트가 떴는데 사용자가 안 했다”인가?
- “아직 그 단말/통신사에 업데이트가 안 풀렸다”인가?
- “MDM이 못 봤다”인가?

이때 중요한 게 같은 리소스에 포함되는 `systemUpdateInfo`입니다. Device Trust Signals 문서에 따르면 `SystemUpdateInfo#getUpdateStatus()`(업데이트 상태)와 `getUpdateReceivedTime()`(업데이트가 처음 가능해진 시각)이 신호로 제공됩니다.[^7]

운영 문서에는 최소한 아래를 넣는 편이 좋습니다.

- 준수율(coverage): SPL 기준
- 도달가능성(reachability): updateReceivedTime 기준으로 “업데이트가 풀린 단말 중 미적용”을 별도 지표로 분리

이 분리를 하지 않으면, 벤더/통신사 지연이 사용자 탓으로 오염되거나, 반대로 사용자 미적용이 벤더 탓으로 숨습니다.

### 2) Device Trust Signals: SYSTEM/KERNEL/SYSTEM_MODULES 분해는 ‘예외 정책’의 근거가 된다

Google의 Device Trust Signals 문서는 보안 패치 레벨을 컴포넌트 단위로 나눠 볼 수 있게 설명합니다. `SoftwareInfo#getDeviceSecurityPatchInfos()`가 `SYSTEM`, `KERNEL`, `SYSTEM_MODULES`(mainline modules)로 분해된 security patch level을 반환할 수 있다는 점이 핵심입니다.[^7]

내 경우, 이 신호를 쓰는 이유는 “레거시 단말을 예외로 두더라도, 적어도 mainline이 살아 있으면 리스크가 다르다”를 문서로 남길 수 있기 때문입니다. 예외 정책은 결국 ‘왜 이 예외가 합리적인가’를 써야 하고, 그 근거가 숫자로 남아야 합니다.

다만 이 신호는 Android 버전/관리 상태에 따라 가용성이 달라질 수 있습니다(문서에도 Android 15 이상에서 더 보편적으로 가능하다고 적혀 있습니다).[^7] 따라서 운영 계약에서 “필수 신호”와 “있으면 좋은 신호”를 나눠야 합니다.

### 3) Intune 같은 EMM은 ‘최소 SPL’을 정책으로 박을 수 있지만, SLO까지는 대신 못 한다

Intune은 Android Enterprise 컴플라이언스 정책에 “Minimum security patch level”을 제공합니다. 설정 자체는 단순합니다. 지정한 날짜보다 SPL이 낮으면 noncompliant 처리합니다.[^8]

여기서 함정은 두 가지입니다.

- 정책은 “커트라인”만 제공하고, 벤더/통신사 지연을 고려한 SLO(며칠 유예, 어떤 코호트는 예외)를 표현하는 힘이 약합니다.
- Conditional Access까지 엮이면, “벤더가 아직 안 풀었다”가 곧 “업무 차단”으로 번역됩니다.

즉, Intune의 Minimum security patch level은 ‘계약의 기계적 집행’에는 좋지만, ‘현실적인 운영 계약’(벤더 지연/코호트/예외)을 그대로 표현하긴 어렵습니다. 이 갭은 결국 내부 문서(정책) + 지표(대시보드)로 메워야 합니다.

### 4) 파티션별 security_patch: “SPL 하나면 끝”이라는 주장을 깨는 근거

AOSP 문서에는 AVB(Verified Boot) 속성에 들어가는 `com.android.build.${partition}.security_patch` 형식(YYYY-MM-DD)과, 제조사가 `BOOT_SECURITY_PATCH`, `VENDOR_SECURITY_PATCH` 등을 설정한다는 설명이 있습니다.[^9]

운영적으로 이게 의미하는 바는 단순합니다.

- 화면에 찍힌 SPL 하나가 “모든 파티션/펌웨어가 같은 수준으로 패치됐다”를 자동으로 보장하지 않습니다.
- 특히 통신사 펌웨어/커스텀 이미지가 끼면, SPL만으로는 설명이 부족한 경우가 생깁니다.

그래서 예외 정책에서 “이 단말은 SPL은 낮지만 mainline은 최신이다” 같은 분해 논리가 필요해집니다.

## 벤더별 배포 지연을 감안한 SLO: ‘한 줄 계약’을 ‘현실 계약’으로 바꾸는 방법

SPL 계약을 실제 운영 계약으로 만들려면 SLO가 필요합니다. 여기서 SLO는 단순히 “30일 이내 적용” 같은 선언이 아니라, 어떤 지연을 ‘정상 변동’으로 인정하고 어떤 지연부터 ‘사고’로 본다는 기준입니다.

### 1) Google Pixel은 “OTA가 전 단말에 도달하는 데 약 1.5주”를 문서에 못 박는다

Pixel Update Bulletins 인덱스 페이지는 “일반적으로 OTA가 모든 Google device에 도달하는 데 약 1.5 calendar weeks가 걸린다”고 적습니다.[^4]

이 문장 하나로 Pixel 코호트 SLO의 뼈대를 만들 수 있습니다.

- 문서 공개일(D0)부터 10~14일은 정상 분산 구간
- 2주를 넘기면 “사용자 미적용” 또는 “특정 통신사 지연”으로 조사

이번 달은 Pixel 인덱스에 12월 항목이 아직 없지만(2026-12-07 KST 기준), Pixel 커뮤니티 공지로는 2026-12-02에 12월 업데이트 롤아웃을 시작했다고 합니다.[^10] 운영에선 이런 ‘공지 기반 시작일’도 별도 메타데이터로 저장하는 편이 좋습니다.

### 2) 다른 OEM은 “측정해서 계약에 반영”하는 게 유일하게 재현 가능한 접근이다

삼성/모토로라/샤오미처럼 대규모 플릿에서 흔한 OEM은 업데이트 정책이 계속 바뀌고, 통신사/지역/모델에 따라 지연 분포가 갈라집니다. 외부 기사에서 “삼성은 보통 X일” 같은 숫자를 가져오면, 다음 분기에 바로 틀릴 확률이 높습니다.

그래서 SLO는 외부 평균이 아니라 내부 관측치로 만드는 쪽이 안전합니다.

- (관측) 매월 bulletin 공개일(D0)과 각 단말이 목표 SPL에 처음 도달한 날짜(D1)의 차이를 기록
- (요약) OEM/모델/통신사 단위로 p50/p90/p95 지연을 산출
- (계약) p90을 기준으로 “정상 지연”을 정의하고, p95 이상을 “이상”으로 분류

이렇게 하면 다음이 가능해집니다.

- 준수율(coverage)을 “현재 미준수”로만 보지 않고 “정상 지연 구간” vs “이상 지연”으로 분리
- 통신사 펌웨어 예외를 ‘사후 핑계’가 아니라, 지표 기반의 정책으로 문서화

### 3) SLO는 ‘코호트 단위의 시간함수’로 쓰는 게 운영에서 덜 깨진다

내가 선호하는 형태는 아래처럼 “D+n 시점에 최소 몇 %”로 표현하는 방식입니다.

- D+3: 업데이트 도달(available) 단말 기준 적용률 30% 이상
- D+10: 적용률 70% 이상
- D+14: 적용률 90% 이상
- D+21: 적용률 95% 이상

여기서 “업데이트 도달 단말 기준”이라는 문구가 중요합니다. 앞에서 말한 updateReceivedTime을 쓰지 않으면, 벤더 지연과 사용자 미적용이 한 지표에 섞여서 SLO가 바로 정치가 됩니다.

## 예외(레거시/통신사 펌웨어) 정책을 문서로 남기는 방법

예외 정책은 “막아야 하는데 못 막았다”의 기록이 아니라, 운영 계약의 일부로 문서화돼야 합니다. 예외를 문서로 남기는 이유는 세 가지입니다.

1) 감사 대응: 왜 예외가 허용됐는지 근거가 있어야 합니다.
2) 비용 관리: 예외가 늘어나면 운영 비용이 폭발합니다.
3) 보안 사고 대응: 사고 시점에 “알고도 놔뒀다”와 “정책대로 분류돼 있었다”는 완전히 다릅니다.

### 1) 예외는 ‘유형’으로 먼저 분류해야 정책이 줄어든다

내가 보통 쓰는 분류는 다음 정도로 충분합니다.

- EoL 예외: 더 이상 제조사 보안 업데이트가 없는 단말
- 통신사 지연 예외: 업데이트가 아직 도달하지 않았고, updateReceivedTime으로 입증 가능한 단말
- 업무 종속 예외: 특정 앱/하드웨어(바코드 스캐너, 키오스크 런처 등) 때문에 OS 업데이트가 기능 리스크를 만드는 단말
- 관측 불가 예외: BYOD 일부 모드처럼 SPL 신호가 정확히 수집되지 않는 단말

이 분류는 곧 “어떤 추가 통제”를 붙일지로 이어집니다.

- EoL 예외는 네트워크 격리/업무 범위 제한이 핵심
- 통신사 지연 예외는 ‘유예 기간’과 ‘재평가 날짜’가 핵심
- 업무 종속 예외는 교체 로드맵/회피 설계가 핵심

### 2) 예외 정책 문서에 반드시 들어가야 하는 필드

예외 티켓/문서에 아래 필드를 강제하면, 나중에 지표로 바꾸기 쉽습니다.

- 대상 코호트(모델, OEM, 통신사, managementMode)
- 목표 SPL과 현재 SPL
- 예외 사유 유형(EoL/통신사/업무 종속/관측 불가)
- 보완 통제(예: VPN 강제, work profile 제한, 네트워크 세그먼트 제한)
- 만료일(expiry)과 다음 리뷰 날짜
- 승인자(보안/운영/현업)와 승인일

이 문서 구조는 예전 글에서 말한 “패치 레벨 계약”을 실제로 굴리기 위한 최소 골격입니다. (위의 기존 글 링크와 개념은 연결되지만, 여기서는 QPR2로 인해 ‘시점 정렬’이 무너졌을 때의 운영 보강에 초점을 둡니다.)

### 3) 통신사 펌웨어 예외는 “유예”가 아니라 “관측 가능한 지연”이어야 한다

통신사 지연 예외를 단순히 “캐리어라 어쩔 수 없음”으로 쓰면, 다음 달부터는 예외가 상수가 됩니다. updateReceivedTime이 있으면 “이 단말은 아직 업데이트가 도착하지 않았다”를 증명할 수 있고, 이 증명이 되면 예외는 ‘운영 상태’가 됩니다.

Device Trust Signals가 제공하는 updateReceivedTime은 이 지점에서 특히 쓸모가 큽니다.[^7]

## QPR2(SPL 2026-12-01) 기준으로 플릿 준수율을 다시 계산하는 모델

여기서 말하는 재계산은 “숫자 다시 뽑기”가 아니라, 지표의 정의 자체를 바꾸는 작업입니다.

### 1) 준수율의 정의를 3층으로 나눈다

내 기준에서 최소 3개 지표가 필요합니다.

1) Contract compliance
- 정의: 현재 SPL >= 목표 SPL
- 용도: 감사/정책 준수

2) Reachable compliance
- 정의: updateReceivedTime이 존재하고, updateReceivedTime 이후 N일이 지났음에도 SPL이 목표 미달인 단말 비율
- 용도: 사용자 미적용/운영 커뮤니케이션/강제 업데이트 정책

3) Exception-adjusted compliance
- 정의: 예외로 등록된 단말을 정책 정의에 따라 분모/분자에서 조정한 준수율
- 용도: 경영/보안 KPI(예외가 KPI를 오염시키지 않게)

이렇게 분리하면, “준수율 60%” 같은 숫자 하나로 싸우지 않아도 됩니다.

### 2) Android 17(QPR2) 코호트 판별: OS 버전이 아니라 ‘타깃 계약’을 기준으로 묶는다

QPR2 문서는 Android 17 QPR2를 명시합니다.[^1] 따라서 전 플릿에 동일 목표 SPL을 강제하는 대신, 다음처럼 ‘타깃 계약’을 분리합니다.

- Track A (Android 17 QPR2 적용 대상): 목표 SPL = 2026-12-01
- Track B (그 외): “해당 월간 ASB가 게시되기 전까지”는 이전 계약 유지 또는 내부 보수적 기준 유지

2026-12-07 KST 시점에 월간 ASB 인덱스가 11월까지 보이는 상태라면, 운영 문서에 “이번 달은 Track A만 선반영하고 Track B는 인덱스/월간 ASB 게시 후 갱신한다” 같은 문장을 넣는 편이 정직합니다.[^3]

### 3) 계산 입력 데이터: MDM에서 최소 이 정도는 뽑아야 한다

현실적인 입력 스키마 예시는 아래 정도입니다.

- device_id (MDM 내부 키)
- last_seen_at (마지막 체크인)
- oem / model / carrier
- management_mode (Fully managed, COPE, Work profile 등)
- android_version
- security_patch_level (SPL)
- update_status / update_received_time (가능하면)
- exception_tag (없으면 null)

Android Management API를 쓰면 `securityPatchLevel`, `systemUpdateInfo` 같은 값이 기본으로 들어옵니다.[^6] Intune을 쓰면 최소 SPL 기반 noncompliant 집행은 가능하지만, 지연 분해는 별도 데이터 파이프라인이 필요합니다.[^8]

## 실제로 동작하는 재계산 코드: DuckDB + Python으로 일 단위 스냅샷을 지표로 바꾸기

여기서는 “MDM에서 매일 CSV/Parquet로 인벤토리를 덤프한다”는 전제를 둡니다. 특정 EMM 제품의 API 호출 예제는 인증/권한/테넌트마다 달라서 재현성이 떨어지고, 운영 글로서 가치가 낮습니다. 대신 파일 기반 파이프라인은 대부분의 조직에서 그대로 적용됩니다.

### 디렉터리 구조

```text
fleet-metrics/
  snapshots/
    2026-12-05.parquet
    2026-12-06.parquet
    2026-12-07.parquet
  policy/
    slo.yaml
    exceptions.csv
  compute_compliance.py
```

### Parquet 스키마(필수 컬럼)

- `snapshot_date` (DATE)
- `device_id` (STRING)
- `oem` (STRING)
- `model` (STRING)
- `carrier` (STRING)
- `management_mode` (STRING)
- `android_version` (STRING)
- `security_patch_level` (DATE)
- `update_received_time` (TIMESTAMP, nullable)
- `exception_tag` (STRING, nullable)

`security_patch_level`은 Android Management API의 `securityPatchLevel`과 같은 의미로 맞춥니다.[^6]

### slo.yaml 예시

아래 숫자는 예시입니다. 핵심은 “벤더별로 다르다”를 코드에 반영할 수 있는 형태로 남기는 것입니다.

```yaml
published_date: 2026-12-01
tracks:
  android17-qpr2:
    target_spl: 2026-12-01
    cohort_filter:
      android_major: 17

slo_days_by_oem:
  Google: 14   # Pixel OTA 분산(약 1.5주)을 보수적으로 반영[^4]
  Samsung: 21
  default: 30

stale_device_days: 14   # 14일 이상 체크인 없으면 준수율 분모에서 제외(예시)
```

### exceptions.csv 예시

```csv
device_id,exception_tag,expires_on,reason
A1B2C3,EOL,2027-03-31,Vendor support ended
D4E5F6,CARRIER_DELAY,2026-12-21,Update not available yet
```

### compute_compliance.py

```python
#!/usr/bin/env python3
import glob
import sys
from dataclasses import dataclass
from datetime import date, datetime, timedelta

import duckdb
import pandas as pd
import yaml

@dataclass
class Track:
    name: str
    target_spl: date
    android_major: int

def parse_date(s: str) -> date:
    return datetime.strptime(s, "%Y-%m-%d").date()

def load_policy(path: str):
    with open(path, "r", encoding="utf-8") as f:
        obj = yaml.safe_load(f)

    published_date = parse_date(obj["published_date"])

    tracks = []
    for name, t in obj["tracks"].items():
        tracks.append(
            Track(
                name=name,
                target_spl=parse_date(t["target_spl"]),
                android_major=int(t["cohort_filter"]["android_major"]),
            )
        )

    slo_days_by_oem = obj["slo_days_by_oem"]
    stale_device_days = int(obj.get("stale_device_days", 14))

    return published_date, tracks, slo_days_by_oem, stale_device_days

def main():
    policy_path = "policy/slo.yaml"
    if len(sys.argv) >= 2:
        policy_path = sys.argv[1]

    published_date, tracks, slo_days_by_oem, stale_device_days = load_policy(policy_path)

    files = sorted(glob.glob("snapshots/*.parquet"))
    if not files:
        raise SystemExit("No snapshots/*.parquet")

    con = duckdb.connect(database=":memory:")

    # 여러 Parquet을 한 번에 읽어 union view로 만든다.
    con.execute(
        """
        CREATE VIEW fleet AS
        SELECT * FROM read_parquet($1)
        """,
        [files],
    )

    # 가장 최신 스냅샷 기준으로 '현재 상태'를 정의
    latest = con.execute("SELECT max(snapshot_date) AS d FROM fleet").fetchdf().iloc[0]["d"]
    latest_date = pd.to_datetime(latest).date()

    # 오래 체크인 안 한 단말 제외(분모 오염 방지)
    cutoff = latest_date - timedelta(days=stale_device_days)

    # android_version에서 major만 추출(17.0.0 같은 형태를 가정)
    con.execute(
        """
        CREATE VIEW current AS
        SELECT
          * EXCLUDE(android_version),
          android_version,
          CAST(regexp_extract(android_version, '^(\\d+)', 1) AS INTEGER) AS android_major
        FROM fleet
        QUALIFY snapshot_date = (SELECT max(snapshot_date) FROM fleet)
        """
    )

    # exceptions.csv를 left join하여 최신화
    con.execute(
        """
        CREATE VIEW exc AS
        SELECT * FROM read_csv_auto('policy/exceptions.csv', header=true)
        """
    )

    con.execute(
        """
        CREATE VIEW cur AS
        SELECT
          c.*,
          e.exception_tag,
          CAST(e.expires_on AS DATE) AS exception_expires_on
        FROM current c
        LEFT JOIN exc e
        USING(device_id)
        """
    )

    results = []

    for tr in tracks:
        target = tr.target_spl

        df = con.execute(
            """
            SELECT
              $track AS track,
              oem,
              carrier,
              count(*) AS devices,
              sum(CASE WHEN security_patch_level >= $target THEN 1 ELSE 0 END) AS compliant,
              sum(
                CASE
                  WHEN security_patch_level < $target
                       AND update_received_time IS NOT NULL
                       AND CAST(update_received_time AS DATE) <= $latest
                  THEN 1 ELSE 0
                END
              ) AS reachable_noncompliant,
              sum(CASE WHEN exception_tag IS NOT NULL AND exception_expires_on >= $latest THEN 1 ELSE 0 END) AS active_exceptions
            FROM cur
            WHERE
              last_seen_at >= $cutoff
              AND android_major = $android_major
            GROUP BY 1,2,3
            ORDER BY devices DESC
            """,
            {
                "track": tr.name,
                "track": tr.name,
                "target": target,
                "latest": latest_date,
                "cutoff": cutoff,
                "android_major": tr.android_major,
            },
        ).fetchdf()

        # OEM별 SLO 위반(예: published_date + slo_days를 넘겼는데 미준수인 단말)
        # 여기서는 단순화를 위해 '오늘이 D+SLO를 넘겼는지'를 track 단위로 계산하고,
        # 넘겼다면 OEM별 noncompliant를 별도 컬럼으로 표시한다.
        days_since = (latest_date - published_date).days

        df["days_since_published"] = days_since
        df["target_spl"] = str(target)

        def slo_for_oem(oem: str) -> int:
            if oem in slo_days_by_oem:
                return int(slo_days_by_oem[oem])
            return int(slo_days_by_oem.get("default", 30))

        df["slo_days"] = df["oem"].apply(slo_for_oem)
        df["slo_breached"] = df.apply(lambda r: days_since > int(r["slo_days"]) and r["compliant"] < r["devices"], axis=1)

        results.append(df)

    out = pd.concat(results, ignore_index=True)

    # 보기 좋은 요약
    out["compliance_rate"] = (out["compliant"] / out["devices"]).round(4)
    out["reachable_noncompliant_rate"] = (out["reachable_noncompliant"] / out["devices"]).round(4)

    print(out.to_string(index=False))

if __name__ == "__main__":
    main()
```

### 실행 방법

```bash
python -m venv .venv
source .venv/bin/activate
pip install duckdb pandas pyarrow pyyaml
python compute_compliance.py policy/slo.yaml
```

### 예상 출력 형태(예시)

```text
          track    oem   carrier  devices  compliant  reachable_noncompliant  active_exceptions  days_since_published  target_spl  slo_days  slo_breached  compliance_rate  reachable_noncompliant_rate
 android17-qpr2  Google Unlocked     1200       620                    110                12                   6 2026-12-01       14        False          0.5167                    0.0917
 android17-qpr2 Samsung Verizon      800       120                    260                40                   6 2026-12-01       21        False          0.1500                    0.3250
```

2026-12-07 KST 기준이면 게시일(2026-12-01)로부터 6일차입니다. 이 시점의 준수율이 낮게 나오는 건 정상이며, 이 숫자를 가지고 바로 “운영 실패”로 몰아가면 SLO의 의미가 사라집니다. 대신 reachable_noncompliant(업데이트가 도달했는데 미적용)을 분리하면, 같은 15% 준수율이라도 ‘벤더 지연’인지 ‘사용자 미적용’인지가 갈립니다.

## 반론과 회의론: SPL을 계약으로 쓰는 방식이 항상 정답은 아니다

SPL 계약은 강력하지만, 만능은 아닙니다. 오히려 계약으로 삼을수록 약점도 같이 문서화해야 합니다.

### 1) “SPL 하나면 충분”은 파티션/펌웨어 현실에서 깨진다

AOSP 문서가 말하듯 제조사는 여러 파티션에 서로 다른 security_patch를 설정할 수 있고, `VENDOR_SECURITY_PATCH` 같은 값은 제조사가 결정합니다.[^9]

SPL(화면의 보안 패치 레벨)만으로 vendor/bootloader/radio까지 완전히 동일 수준이라고 말하기는 어렵습니다. 그래서 통신사 펌웨어 예외나, 특정 SoC 이슈(모뎀 등)가 걸리면 SPL 계약만으로는 부족해집니다.

### 2) 월간 ASB/Pixel bulletin 인덱스가 비는 구간에는 ‘정렬 비용’이 생긴다

이번처럼 QPR2 문서는 있는데 인덱스가 즉시 따라오지 않는 구간에서는(2026-12-07 KST 기준), 운영 문서가 “무엇을 기준으로 한다”를 더 자세히 써야 합니다.[^3]

인덱스가 비어도 운영은 멈추지 않습니다. 다만 그때는 ‘근거 문서’ 링크를 QPR2 Security Release Notes로 잡고, Track 분리를 분명히 해야 합니다.

### 3) EMM의 ‘최소 SPL 정책’은 쉬운데, 그 쉬움이 조직을 경직시킨다

Intune 같은 제품이 제공하는 Minimum security patch level은 운영의 난이도를 낮춥니다.[^8] 하지만 이건 동시에 “정책=차단”으로 직결될 수 있습니다. 벤더 지연을 고려하지 않고 커트라인만 올리면, 취약점 대응이 아니라 업무 마비를 만들 수 있습니다.

그래서 실제 운영 계약은 “MDM 정책 한 줄”이 아니라, SLO와 예외, 그리고 reachable/non-reachable 분해 지표까지 포함한 문서가 돼야 합니다.

## 앞으로 지켜볼 것: 계약 문서의 빈칸이 메워지는 순간이 정책 전환점이다

1) Android Security Bulletins 인덱스에 QPR2/12월 항목이 어떤 형태로 반영되는지
- 현재 인덱스에는 11월까지만 보입니다.[^3]

2) Pixel Update Bulletins 인덱스에 12월 항목이 언제/어떤 SPL로 게시되는지
- 현재 인덱스에는 11월까지만 보입니다.[^4]

3) “SPL 2026-12-05” 같은 추가 레벨이 나오는지
- QPR2 Security Release Notes는 2026-12-01만 명시합니다.[^1] (추가 레벨이 나오면, 계약이 다시 -01/-05 이중화될 수 있습니다.)

## 지금 할 수 있는 일: 준수율을 ‘숫자’가 아니라 ‘운영 상태’로 만든다

- 정책 문서에 Track A/Track B를 분리하고, Track A는 QPR2 문서를 1차 근거로 링크합니다.[^1]
- 준수율 대시보드는 contract compliance 1개가 아니라 reachable compliance를 반드시 분리합니다. (updateReceivedTime 기반)[^7]
- 벤더/통신사 지연을 감안한 SLO는 외부 평균이 아니라 내부 관측치(p90)로 고정하고, 다음 분기에도 같은 방식으로 업데이트합니다.
- 예외는 유형(EoL/통신사/업무 종속/관측 불가)으로만 허용하고, 만료일이 없는 예외는 허용하지 않습니다.

결국 QPR2의 메시지는 단순합니다. 문서가 SPL 경계를 단일 값으로 못 박는 순간, 플릿 운영은 그 값을 ‘공지’가 아니라 계약으로 다뤄야 합니다. 다만 계약을 진짜 계약으로 만들려면 SPL 한 줄에 모든 의미를 집어넣지 말고, 신호(도달 가능 여부), SLO(정상 지연), 예외(근거와 만료)를 분해해서 같은 문서 체계로 묶는 쪽이 비용 대비 가장 덜 깨집니다.

## 참고 자료

- [Android 17 QPR2 Security Release Notes](https://source.android.com/docs/security/bulletin/android-17-qpr2)
- [Android Security Bulletins 인덱스(asb-overview)](https://source.android.com/docs/security/bulletin/asb-overview)
- [Pixel Update Bulletins 인덱스](https://source.android.com/docs/security/bulletin/pixel)
- [Android Management API: enterprises.devices (securityPatchLevel, systemUpdateInfo)](https://developers.google.com/android/management/reference/rest/v1/enterprises.devices)
- [Device Trust from Android Enterprise: Available signals (security patch level, updateReceivedTime)](https://developers.google.com/android/management/device-trust-signals)
- [Intune Android Enterprise compliance settings: Minimum security patch level](https://learn.microsoft.com/en-us/intune/device-security/compliance/ref-android-enterprise-settings)
- [AVB properties의 partition security_patch 포맷과 제조사 설정 항목](https://source.android.com/docs/core/architecture/bootloader/version-info-avb)
- [Android’s December updates 요약(SecurityWeek)](https://www.securityweek.com/androids-december-2026-updates-patch-vulnerabilities-improve-protections/)
- [Google Pixel Update - December 2026(롤아웃 공지)](https://support.google.com/pixelphone/thread/479958812/google-pixel-update-december-2026)

[^1]: <https://source.android.com/docs/security/bulletin/android-17-qpr2?hl=en>
[^2]: <https://www.securityweek.com/androids-december-2026-updates-patch-vulnerabilities-improve-protections/amp/>
[^3]: <https://source.android.com/docs/security/bulletin/asb-overview>
[^4]: <https://source.android.google.cn/docs/security/bulletin/pixel?hl=en>
[^5]: <https://www.reddit.com/r/pixel_phones/comments/1ybrhfa/security_update_from_the_future/>
[^6]: <https://developers.google.com/android/management/reference/rest/v1/enterprises.devices>
[^7]: <https://developers.google.com/android/management/device-trust-signals>
[^8]: <https://learn.microsoft.com/en-us/intune/device-security/compliance/ref-android-enterprise-settings>
[^9]: <https://source.android.com/docs/core/architecture/bootloader/version-info-avb?authuser=834768478>
[^10]: <https://support.google.com/pixelphone/thread/479958812/google-pixel-update-december-2026?hl=en-GB>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
