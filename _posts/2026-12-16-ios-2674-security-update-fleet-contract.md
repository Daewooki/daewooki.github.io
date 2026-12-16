---
title: "iOS 26.7.4 보안 업데이트와 플릿 운영 계약"
description: "보안 내용만 공개되는 iOS 업데이트일수록 배포 범위·재부팅·윈도우·MDM 강제·예외 승인을 계약으로 고정해야 합니다."
date: 2026-12-16 16:16:48 +0900
categories: ["News", "Mobile"]
tags: ["ios", "ipados", "mdm", "ddm", "sofa", "fleet-ops"]
render_with_liquid: false
---

## 2026-12-14에 나온 iOS 26.7.4 / iPadOS 26.7.4: 사실 관계부터 맞추기

Apple은 2026년 12월 14일에 iOS 26.7.4 및 iPadOS 26.7.4의 보안 업데이트 내용을 게시했습니다. Apple의 보안 문서는 CVE-ID 기준으로 항목을 나열하고, 기본적으로 패치 전까지 세부 내용을 공개하지 않는다는 원칙을 반복합니다. 이 문서가 말해주는 건 결국 두 가지입니다. **(1) 릴리스가 존재한다**, **(2) 무엇이 고쳐졌는지의 “목록”은 있다** 입니다.[^1]

이 릴리스는 Apple의 [Apple security releases](https://support.apple.com/en-us/100100) 페이지에도 같은 날짜(2026-12-14)로 등재되어 있고, 같은 날 iOS 27.3 / iPadOS 27.3도 함께 올라와 있습니다. 즉, 조직 입장에서는 “동일한 캘린더 날짜에 ‘최신 메이저’와 ‘이전 메이저 보안 백포트’가 동시에 나오는 날”을 다시 만난 셈입니다.[^2]

iOS 26.7.4 보안 문서에 포함된 항목은 꽤 많고(예: APFS, AppleJPEG, WebKit 등), 각각 Impact/Description/CVE가 붙습니다. 다만 이 형식은 운영 관점에서 결정적인 정보를 주지 않습니다.

- 이 중 무엇이 원격 코드 실행에 가까운지
- 실제 공격이 관측되었는지
- 우리 플릿에서 실제로 “업데이트 가능”한 단말이 몇 개인지
- 업데이트를 밀면(Deferral) 언제 보이기 시작하는지

이 공백이 커질수록, 배포 판단이 기술 문서가 아니라 **운영 계약**으로 넘어옵니다.

## 이번 릴리스가 특히 까다로운 지점: “배포 범위”가 공지 텍스트와 다를 수 있다

Apple 문서(보안 릴리스 노트)는 “Available for”를 넓게 적는 편입니다. iOS 26.7.4 / iPadOS 26.7.4 보안 문서는 iPhone 11 이상, 특정 세대 이상의 iPad 라인업을 “Available for”로 제시합니다.[^1]

그런데 SOFA(macadmins)가 같은 날짜 릴리스를 추적한 화면을 보면, iOS 26 계열에서 26.7.4는 “out for 14 devices only”로 표시됩니다. 그리고 “See which 14 devices”를 펼치면 실제로 어떤 모델 식별자들이 해당되는지가 드러납니다(예: iPad mini 5th gen, iPad Air 3rd gen, iPad Pro 11-inch 1st gen, iPad Pro 12.9-inch 3rd gen, iPad 8th gen의 Wi-Fi/Cellular 조합으로 14개).[^3]

이 차이를 단순히 “Apple이 틀렸다 / SOFA가 틀렸다”로 정리하면 운영은 실패합니다. 플릿 운영에서 더 중요한 건 다음 질문입니다.

- 우리 조직이 “iOS 26.7.4 대상”이라고 생각한 단말이 실제로는 iOS 27 트랙에서 관리되고 있는가
- MDM에서 설정한 deferral 때문에 26.7.4가 아직 보이지 않는 것인가
- Apple 서명/배포 정책 상, 특정 하드웨어는 해당 백포트 트랙에서만 업데이트가 가능한가

여기서부터는 기술 문서로는 답이 안 나오고, 운영 계약이 답이 됩니다. “적용 범위(scope)를 누가 어떤 근거로 확정하고, 그 확정값을 누가 승인하며, 예외는 어떻게 종료하는가”가 없으면, 릴리스 노트가 길어도 짧아도 똑같이 혼란이 납니다.

## SOFA가 주는 운영용 요약: CVE 수, deferral 타임라인, 그리고 버전 진실

SOFA는 Apple 업데이트를 사람이 읽는 대시보드로 보여주면서, 동시에 기계가 읽을 수 있는 JSON feed도 제공합니다. “최신 릴리스가 무엇이며, 얼마나 급한지”를 빠르게 판단하기 위한 구조를 의도적으로 만들었습니다.[^4]

이번 iOS 26.7.4에 대해 SOFA 화면이 던져주는 핵심 신호는 세 가지입니다.

1) 26.7.4 릴리스 자체는 2026-12-14에 존재한다

SOFA의 iOS 26 페이지 “Security history”에서 26.7.4는 2026-12-14로 기록됩니다.[^3]

2) 26.7.4는 “97 security issues”로 집계된다

SOFA는 26.7.4가 97 security issues를 다룬다고 표시합니다. 이 수치는 Apple 보안 문서의 CVE 나열을 사람이 손으로 세지 않아도 바로 ‘규모’를 판단할 수 있게 해 줍니다.[^3]

3) deferral(예: 14일/30일/60일/90일)에 따라 “언제 보이는지”를 타임라인으로 준다

SOFA는 iOS 26.7.4가 “No deferral: Dec 14”, “14-day: Dec 28”, “30-day: Jan 13”처럼 보이기 시작하는 시점을 보여줍니다. 이건 보안팀/운영팀이 항상 부딪히는 “패치가 나왔는데 왜 우리 기기엔 안 떠요?”라는 질문을, 설정값과 날짜로 즉시 종결시키는 도구입니다.[^3]

여기서 중요한 건 SOFA 자체가 “정답”이라서가 아닙니다. SOFA는 **버전 진실(source of truth)을 맞추는 도구**로 쓸 때 가치가 커집니다.

- Apple이 발표한 보안 문서(무엇을 고쳤는지)
- Apple security releases 목록(무엇이 최신으로 분류되는지)
- SOFA 집계(규모, 지연 노출, 지원 단말)
- 우리 플릿 인벤토리(실제 대상 수)

이 네 가지가 한 테이블에서 일치할 때, 업데이트는 기술이 아니라 운영이 됩니다.

## 릴리스 노트가 짧을수록 계약이 길어져야 한다: 5가지 조항이 빠지면 망한다

예전에 iOS 26.7.3 보안 업데이트를 다루면서 “릴리스 노트가 빈약할수록 플릿 운영 계약이 중요해진다”는 결론을 썼습니다[^5]. 이번 26.7.4는 그 명제가 더 직접적으로 증명되는 케이스입니다. 이유는 단순합니다. **배포 범위가 단말별로 갈릴 가능성이 커졌기 때문**입니다.[^3]

내가 계약(또는 운영 정책 문서)에서 최소로 고정해야 한다고 보는 항목은 아래 5가지입니다. 각 항목은 “기술”이 아니라 “분쟁 방지”가 목적입니다.

### 1) 적용 범위(scope): OS 버전 문자열이 아니라 ‘단말 집합’을 계약에 적는다

iOS 26.7.4는 “26.7.4라는 문자열”이 중요한 게 아닙니다. 실제로 중요한 건 다음입니다.

- iOS 26 트랙에 남아 있는 단말이 무엇인가
- iPadOS 26 트랙에서만 업데이트를 받는 단말(예: iPad mini 5th gen 등)이 무엇인가
- iOS 27 트랙 단말은 어떤 SLA로 별도 운영되는가

SOFA는 26.7.4가 14개 device identifier에 해당한다는 힌트를 제공합니다. 이런 힌트가 생기는 순간, 계약서의 scope는 “iOS 26.7.4 적용” 같은 문장으로 끝내면 안 됩니다. 모델 식별자(또는 내부 자산군)로 scope를 고정하고, 분기 기준을 명문화해야 합니다.[^3]

scope를 OS 버전 문자열로만 잡으면, 다음 두 부류가 모두 “규정 위반인지 아닌지” 판정이 불가능해집니다.

- 업데이트가 애초에 제공되지 않는 단말
- 업데이트는 제공되지만 deferral 때문에 아직 보이지 않는 단말

### 2) 재부팅(reboot): “업데이트 윈도우”와 같이 계약으로 묶인다

iOS/iPadOS는 업데이트 과정에서 재부팅이 들어가고, 그 동안 MDM이 응답을 못 받는 상황이 생깁니다. Apple의 MDM 문서도 업데이트 과정에서 재시작이 필요할 수 있고, 그 경우 기기가 응답하지 않으며, 서버가 재시도한다고 적습니다.[^6]

이게 중요한 이유는 재부팅이 “사용자 불편” 수준이 아니라 “업무 중단”으로 바로 이어지는 업종이 많기 때문입니다(현장 태블릿, POS, 키오스크, 병동 단말, 라스트마일 단말 등). 그래서 계약에는 최소한 아래가 들어가야 합니다.

- 재부팅이 업무에 미치는 영향(예: 네트워크 재연결, VPN 재수립, kiosk mode 재진입)
- 재부팅 실패/부트루프 같은 사고 시 롤백이 불가하다는 사실(Apple이 iOS/iPadOS는 다운그레이드를 못 한다고 명시)[^2]
- 장애 시 “교체/리프로비저닝”이 유일한 복구 플랜이라는 점

재부팅이 확정인 세계에서는, 패치 SLA를 얘기하기 전에 ‘재부팅을 허용하는 시간’을 합의해야 합니다.

### 3) 업데이트 윈도우(update window): TargetLocalDateTime 기준을 계약으로 채택한다

DDM(Declarative Device Management) 기반의 software update enforcement는 `TargetLocalDateTime`을 핵심 파라미터로 씁니다. 이 값은 타임존 오프셋이 없는 로컬 시간 문자열이며, 해당 시간까지 사용자가 업데이트를 트리거하지 않으면 강제 설치로 넘어갑니다.[^7]

여기서 운영이 자주 깨지는 지점은 “본사 표준 시간”과 “단말 로컬 시간”이 다르다는 사실입니다.

- 한국(KST) 기준으로 22시 윈도우를 잡았는데, 미국 현지 단말은 근무 시간에 맞물린다
- 야간에 강제 설치가 걸렸는데, 충전 상태가 아니라서 실제 설치가 미뤄진다(문서에도 조건을 만족할 때 강제된다고 적혀 있습니다)[^7]

계약에서 update window를 단순히 “야간”으로 적으면, 로컬 시간/충전/idle 조건 때문에 예외가 폭발합니다. TargetLocalDateTime을 계약 기준으로 삼아야, 나중에 분쟁이 줄어듭니다.

### 4) MDM 강제(enforcement): supervised / DDM 지원 여부를 ‘전제조건’으로 계약에 박는다

iOS 업데이트를 MDM으로 다루려면 “supervised”가 전제인 경우가 많습니다. Apple 문서도 ScheduleOSUpdate 같은 명령은 supervised에만 가능하다고 못 박습니다.[^6]

그리고 더 중요한 변화가 있습니다.

- `ScheduleOSUpdateCommand`는 deprecated로 표시되고, DDM의 `com.apple.configuration.softwareupdate.enforcement.specific`을 쓰라고 합니다.[^8]
- `AvailableOSUpdates` 같은 MDM 명령도 iOS에서 deprecated/removed 경로가 잡혀 있습니다(예: iOS에서 deprecated 26.0, removed 27.0).[^9]

즉, “우리는 MDM으로 강제 배포할 수 있다”는 말은 더 이상 문장 하나로 성립하지 않습니다.

- supervised로 등록돼 있는가
- DDM이 활성화돼 있는가
- OS 버전에 따라 legacy MDM 커맨드를 쓸 수 있는가
- enrollment 타입(Device Enrollment/Automated Device Enrollment)이 enforcement 요구사항과 맞는가

이건 기술팀의 구현 문제가 아니라, **계약 상의 책임 범위를 나누는 문제**입니다. 전제조건을 계약에 넣지 않으면, 배포가 안 되는 단말이 생겼을 때 책임 소재가 공중분해됩니다.

### 5) 예외 승인(exception): “임시 승인 + 종료 조건”을 세트로 계약에 넣는다

보안 전용 업데이트는 기능 변화가 적어서 “빨리 깔아야 한다”는 압력이 커집니다. 반대로 현업은 “업데이트로 앱이 깨질까봐” 미루고 싶어 합니다. 이 충돌을 해결하는 유일한 방법은 예외를 허용하되, 종료 조건을 계약으로 강제하는 것입니다.

예외 승인에 아래를 같이 묶어두면 운영이 덜 흔들립니다.

- 예외 유효기간(예: 7일/14일)
- 예외 허용 사유의 타입(업무 크리티컬 앱 호환성, 현장 무선망 제약, 배터리/충전 제약 등)
- 종료 시점에 취할 조치(강제 업데이트, 단말 교체, 업무망 격리, 접근 차단)

Android에서 SPL(Security Patch Level) 기반으로 계약을 세우는 방법은 이미 별도로 정리해 둔 적이 있습니다[^10][^11]. iOS는 SPL 같은 단일 문자열이 없기 때문에, 오히려 scope/윈도우/예외를 계약으로 더 강하게 고정해야 합니다.

## DDM enforcement를 설계할 때 ‘문서에 적혀 있지만 놓치기 쉬운’ 운영 사실

DDM 기반 software update enforcement(`com.apple.configuration.softwareupdate.enforcement.specific`)은 “MDM 서버가 계속 푸시해서 설치시키는” 느낌과 다릅니다. 선언형으로 정책을 내려놓고, 단말이 자율적으로 상태를 맞춰 가는 모델에 가깝습니다.

이 모델에서 계약/정책이 흔들리기 쉬운 포인트는 아래입니다.

### TargetLocalDateTime은 타임존 오프셋이 없다

Apple의 declaration 스펙은 `TargetLocalDateTime`을 `yyyy-mm-ddThh:mm:ss` 형식으로 규정하고, 타임존 오프셋이 없다고 명시합니다. 이 값은 단말의 로컬 시간으로 해석됩니다.[^7]

따라서 본사에서 “2026-12-20 23:00 KST” 같은 기준을 그대로 밀어 넣으면, 해외 지사/출장 단말/로밍 단말에서 그대로 사고가 납니다. update window는 조직 표준 시간이 아니라, 단말 로컬 시간 기준으로 재정의해야 합니다.

### 지정 버전이 GDMF에 없으면 enforcement가 동작하지 않는다

Apple의 declaration 스펙은, `TargetOSVersion`/`TargetBuildVersion`이 **GDMF에서 제공되는 업데이트와 매칭되지 않으면** 구성은 남아있더라도 업데이트를 못 한다고 설명합니다. 그리고 device management service는 `https://gdmf.apple.com/v2/pmv`를 통해 가용 업데이트를 파악해야 한다고 적습니다.[^7]

즉 “26.7.4로 올려라”라는 정책을 작성하는 순간, 그 정책은 외부 의존성을 갖습니다.

- Apple이 그 버전을 얼마나 오래 배포/서명하는지
- 특정 단말군에서만 제공되는지
- deferral/가용성 조건이 무엇인지

이 의존성을 계약이 받아들이지 않으면, 배포 실패는 곧바로 분쟁이 됩니다.

### 조건(배터리 등)을 만족해야 강제 설치가 진행될 수 있다

스펙은 “타겟 시간에 단말이 켜져 있지 않으면, 재시작 1시간 후 또는 최소 배터리 같은 조건을 만족할 때 강제된다”고 적습니다.[^7]

현장 태블릿 환경에서는 이 문장 한 줄이 실제로는 다음 의미가 됩니다.

- 야간에 강제하도록 설정했지만 충전이 안 된 단말은 아침 근무 시작 즈음에야 업데이트가 걸릴 수 있다
- 결국 “업데이트 윈도우 = 실제 재부팅 시점”이 아닐 수 있다

그래서 계약에는 “deadline”과 “실제 적용 완료”를 동일시하지 않는 문장이 반드시 들어가야 합니다.

### SoftwareUpdateSettings로 알림 노출을 조정할 수 있다

DDM에는 enforcement 알림 노출을 제어하는 `SoftwareUpdateSettings`도 있습니다. 예를 들어 알림을 모두 보여줄지, 1시간 전과 카운트다운만 보여줄지 같은 설정이 가능합니다.[^12]

조직에 따라 “사용자에게 너무 이르게 알림이 떠서 문의 폭주”가 더 큰 비용일 때가 있고, 반대로 “충분히 알려야 충전/대기 상태를 만들어 enforcement가 제때 걸린다”가 더 중요할 때가 있습니다. 이건 UX가 아니라 비용 문제라서, 정책으로 명문화하는 편이 결과가 좋습니다.

## SOFA로 버전 진실을 맞추는 흐름: 사람이 보는 대시보드가 아니라 ‘집계’가 핵심이다

SOFA는 웹 UI만 있는 프로젝트가 아닙니다. 핵심은 machine-readable feed입니다. “feed URL, ETag, Cache-Control” 같은 운영 지침이 문서로 제공되고, v2 feed(`https://sofafeed.macadmins.io/v2/ios_data_feed.json`)를 기본으로 권장합니다.[^4]

이게 왜 계약까지 바꾸는가 하면, 보안 업데이트의 릴리스 노트가 짧을수록 조직 내부에서 다음 질문이 반복되기 때문입니다.

- 최신 버전이 뭐지?
- 최신이 여러 개인 것 같은데(26 트랙, 27 트랙), 우리 대상은 어디지?
- CVE가 몇 개인지, exploited가 있는지 누가 집계해 줘?

그 질문에 “사람이 Apple 페이지를 읽고 회의에서 설명한다”로 대응하면, 조직 규모가 커질수록 운영 비용이 선형이 아니라 기하급수로 증가합니다. 반면 SOFA feed를 source of truth로 삼으면, 계약이 다음처럼 바뀝니다.

- “최신 버전”은 회의에서 결정하지 않고, feed에서 자동 확정한다
- “적용 범위”는 인벤토리와 feed를 조인해서 자동 확정한다
- “예외”는 자동 확정된 범위에서만 승인 대상이 된다

계약이 ‘문장’에서 ‘데이터 모델’로 넘어가는 순간, 릴리스 노트가 짧아도 운영은 안정됩니다.

## (실행 가능) SOFA feed로 iOS 26.7.4 대상 단말과 준수율을 집계하는 스크립트

뉴스 분석이긴 하지만, 이 이슈는 결국 “집계가 되는가”로 갈립니다. 아래는 SOFA v2 iOS feed를 받아서 iOS 26.7.4의 릴리스 메타데이터(릴리스 날짜, build, CVE 수)와 지원 단말(모델 식별자)을 가져오고, 내부 인벤토리 CSV와 비교해 준수율을 계산하는 예시입니다.

SOFA의 feed 문서가 URL과 예절(User-Agent, ETag)을 명시하고 있어서, 그 지침을 그대로 따릅니다.[^4]

### 준비물

- Python 3.11+
- `requests`

```bash
python -m venv .venv
source .venv/bin/activate
pip install requests
```

### 인벤토리 CSV 예시

파일명: `inventory.csv`

- `asset_id`: 내부 자산 ID
- `platform`: ios / ipados (현실적으로는 iPad가 섞이면 iPadOS로 분리하는 편이 낫습니다)
- `model_identifier`: iPad11,7 같은 Apple 모델 식별자(ABM/MDM에서 얻는 값)
- `os_version`: 단말이 보고한 현재 OS 버전

```csv
asset_id,platform,model_identifier,os_version
KIOSK-001,ipados,iPad11,6,26.7.3
KIOSK-002,ipados,iPad11,7,26.7.3
FIELD-101,ipados,iPad8,6,27.3
FIELD-102,ipados,iPad8,5,26.7.4
FIELD-103,ipados,iPad8,7,26.7.2
OPS-201,ipados,iPad11,1,26.7.3
OPS-202,ipados,iPad11,2,26.7.4
```

### 스크립트

파일명: `sofa_ios26_674_audit.py`

```python
import csv
import datetime
import sys
from collections import defaultdict

import requests

SOFA_IOS_V2_FEED = "https://sofafeed.macadmins.io/v2/ios_data_feed.json"
USER_AGENT = "fleet-audit/1.0 (+https://daewooki.github.io)"

def load_sofa_ios_feed():
    r = requests.get(
        SOFA_IOS_V2_FEED,
        headers={"User-Agent": USER_AGENT},
        timeout=30,
    )
    r.raise_for_status()
    return r.json()

def find_release(feed, major_version: str, target_version: str):
    """Return release dict and major block.

    SOFA v2 feed shape (high level):
      { "OSVersions": [
          { "OSVersion": "27", "Latest": {...}, "SecurityReleases": [...] },
          { "OSVersion": "26", "Latest": {...}, "SecurityReleases": [...] },
          ...
      ] }
    """
    majors = feed.get("OSVersions", [])
    major_block = None
    for m in majors:
        if str(m.get("OSVersion")) == str(major_version):
            major_block = m
            break
    if not major_block:
        raise RuntimeError(f"SOFA feed does not include OSVersion={major_version}")

    for rel in major_block.get("SecurityReleases", []):
        if rel.get("ProductVersion") == target_version:
            return major_block, rel

    raise RuntimeError(
        f"SOFA feed OSVersion={major_version} has no ProductVersion={target_version}"
    )

def load_inventory(path: str):
    devices = []
    with open(path, newline="", encoding="utf-8") as f:
        for row in csv.DictReader(f):
            devices.append(row)
    return devices

def main():
    if len(sys.argv) != 2:
        print("Usage: python sofa_ios26_674_audit.py inventory.csv", file=sys.stderr)
        sys.exit(2)

    inventory_path = sys.argv[1]

    feed = load_sofa_ios_feed()
    major_block, rel = find_release(feed, major_version="26", target_version="26.7.4")

    # Basic release metadata
    release_date = rel.get("ReleaseDate")
    builds = rel.get("Build", None)
    all_builds = rel.get("AllBuilds", [])
    unique_cves = rel.get("UniqueCVEsCount")

    # Supported models in v2 feed are exposed under OSVersions[].Latest + model mapping.
    # However the web UI also surfaces per-release supported devices.
    # v2 feed provides a "Devices" map (boardIDs/models) and per-release may include SupportedDevices.
    supported = set(rel.get("SupportedDevices", []) or [])

    print("=== SOFA release ===")
    print(f"OSVersion: {major_block.get('OSVersion')}")
    print(f"ProductVersion: {rel.get('ProductVersion')}")
    print(f"ReleaseDate: {release_date}")
    if builds:
        print(f"Build: {builds}")
    if all_builds:
        print(f"AllBuilds: {', '.join(all_builds)}")
    print(f"UniqueCVEsCount: {unique_cves}")

    inv = load_inventory(inventory_path)

    # Decide scope: devices whose model_identifier is in SupportedDevices OR
    # devices already running 26.x (because some orgs scope by track).
    # Here we use SupportedDevices if present; if the set is empty, we fall back to os_version prefix.
    in_scope = []
    for d in inv:
        model = d.get("model_identifier", "")
        os_version = d.get("os_version", "")

        if supported:
            if model in supported:
                in_scope.append(d)
        else:
            if os_version.startswith("26."):
                in_scope.append(d)

    compliant = [d for d in in_scope if d.get("os_version") == "26.7.4"]
    non_compliant = [d for d in in_scope if d.get("os_version") != "26.7.4"]

    print("\n=== Scope summary ===")
    print(f"Inventory total: {len(inv)}")
    print(f"In-scope devices: {len(in_scope)}")
    print(f"Compliant (26.7.4): {len(compliant)}")
    print(f"Non-compliant: {len(non_compliant)}")

    # Breakdown by current version
    by_version = defaultdict(int)
    for d in in_scope:
        by_version[d.get("os_version")] += 1

    print("\n=== In-scope breakdown by os_version ===")
    for ver in sorted(by_version.keys()):
        print(f"{ver}: {by_version[ver]}")

    print("\n=== Non-compliant list ===")
    for d in non_compliant:
        print(",".join(
            [
                d.get("asset_id", ""),
                d.get("platform", ""),
                d.get("model_identifier", ""),
                d.get("os_version", ""),
            ]
        ))

if __name__ == "__main__":
    main()
```

### 실행

```bash
python sofa_ios26_674_audit.py inventory.csv
```

### 예상 출력(예시)

```text
=== SOFA release ===
OSVersion: 26
ProductVersion: 26.7.4
ReleaseDate: 2026-12-14
AllBuilds: 23H6226, 23H226
UniqueCVEsCount: 97

=== Scope summary ===
Inventory total: 7
In-scope devices: 5
Compliant (26.7.4): 2
Non-compliant: 3

=== In-scope breakdown by os_version ===
26.7.2: 1
26.7.3: 2
26.7.4: 2

=== Non-compliant list ===
KIOSK-001,ipados,iPad11,6,26.7.3
KIOSK-002,ipados,iPad11,7,26.7.3
FIELD-103,ipados,iPad8,7,26.7.2
```

이 정도 집계가 가능해지면, 계약 문구도 더 구체적으로 바꿀 수 있습니다.

- “26.7.4 적용률 95%” 같은 모호한 KPI가 아니라
- “SOFA SupportedDevices에 포함된 모델 식별자 집합 기준 26.7.4 적용률 95%”처럼 **범위를 데이터로 고정**할 수 있습니다.

그 순간부터 업데이트 준수율은 설득이 아니라 정산이 됩니다.

## 반론과 회의론: 보안 전용 업데이트에 SLA를 걸면 더 느려지지 않나

보안 업데이트를 계약으로 조이면 조직이 더 느려진다는 반론은 현실적입니다. 특히 iOS/iPadOS는 다운그레이드가 불가하고, 현장 단말은 재부팅 비용이 커서, “빨리 깔자”가 항상 정답이 아닐 때가 있습니다.[^2]

다만 보안 전용 릴리스에서 SLA를 계약으로 고정하는 목적은 ‘무조건 빠르게’가 아닙니다. 내가 보는 목적은 두 가지입니다.

1) scope를 확정해서 “누락”을 줄인다

SOFA가 보여준 것처럼(26.7.4가 14 devices only로 보이는 상황) 업데이트는 모든 단말에 일괄로 떨어지지 않을 수 있습니다. 이때 scope 정의가 없으면, 팀마다 서로 다른 표본을 들고 준수율을 말하게 됩니다.[^3]

2) deadline을 확정해서 “영원한 연기”를 줄인다

DDM enforcement는 `TargetLocalDateTime`이라는 형태로 deadline을 모델에 내장하고 있습니다. 사람의 결재 흐름이 느리더라도, 최소한 deadline과 예외 종료 조건은 계약으로 고정할 수 있습니다.[^7]

즉 계약은 속도를 떨어뜨리는 장치가 아니라, 느려지더라도 “언제까지 무엇을 끝낼지”를 기술 대신 문서로 확정하는 장치에 가깝습니다.

## 앞으로 지켜볼 것: Apple의 업데이트 관리가 ‘커맨드’에서 ‘선언’으로 넘어간다

Apple의 device management 문서 흐름을 보면, 업데이트 관리는 점점 더 DDM 쪽으로 이동하고 있습니다.

- `ScheduleOSUpdateCommand`가 deprecated로 표시되고, `com.apple.configuration.softwareupdate.enforcement.specific`로 옮기라고 합니다.[^8]
- `AvailableOSUpdates` 같은 커맨드도 iOS에서 deprecated/removed 경로가 잡혀 있습니다.[^9]

이 변화는 운영 계약에도 영향을 줍니다.

- “서버가 밀면 단말이 따른다”가 아니라
- “서버가 선언하면 단말이 조건을 만족할 때 스스로 맞춘다”가 됩니다.

그럼 책임 소재가 달라집니다. 네트워크 조건, 충전 조건, 로컬 시간, enrollment 타입 같은 ‘전제조건’이 계약의 본문으로 올라오게 됩니다.

동시에 SOFA 같은 집계 도구의 역할도 커집니다. Apple이 제공하는 문서는 “정확하지만 운영에 직접 쓰기 어렵게” 작성되는 경향이 있고, SOFA는 그 간극을 “수치와 타임라인”으로 메웁니다.[^4]

## 지금 할 수 있는 일: 보안-only 릴리스를 ‘배포 가능’으로 바꾸는 체크리스트

- Apple 보안 문서를 그대로 링크 가능한 형태로 보관하고(감사 대응), 릴리스 날짜를 절대 날짜로 기록한다(2026-12-14 같은 형태).[^1]
- SOFA의 “릴리스 규모(UniqueCVEsCount)”와 “deferral 타임라인”을 변경관리(Change Management) 입력값으로 고정한다.[^3]
- scope를 OS 문자열이 아니라 단말 집합으로 정의한다(모델 식별자, 자산군, enrollment 타입).
- update window를 TargetLocalDateTime의 로컬 시간 의미로 재정의한다.[^7]
- 예외 승인을 “유효기간 + 종료 조건”으로만 발급한다.

보안 전용 업데이트일수록 조직이 부족해지는 건 정보가 아니라 합의된 운영 모델이고, 그 운영 모델은 결국 계약과 데이터 모델에서 결정됩니다.

## 참고 자료

- [iOS 26.7.4 및 iPadOS 26.7.4 보안 업데이트 내용](https://support.apple.com/en-us/150142)
- [Apple security releases](https://support.apple.com/en-us/100100)
- [SOFA iOS 26 페이지](https://sofa.macadmins.io/ios/26/)
- [SOFA feed 사용법과 v2/v1 URL 안내](https://sofa.macadmins.io/feed/)
- [SOFA: How SOFA Works(파이프라인/스케줄)](https://sofa.macadmins.io/how-it-works)
- [Apple Developer Documentation: Schedule OS Update command](https://developer.apple.com/documentation/devicemanagement/schedule-os-update-command)
- [Apple device-management GitHub: softwareupdate.enforcement.specific declaration 스펙](https://github.com/apple/device-management/blob/release/declarative/declarations/configurations/softwareupdate.enforcement.specific.yaml)
- [Apple Platform Deployment: Software Update declarative configuration](https://support.apple.com/guide/deployment/software-update-declarative-configuration-depca14ecd4d/web)
- [Apple Support: Know the phases of Apple software update enforcement](https://support.apple.com/ta-in/guide/deployment/dep225c4b7d4/web)
- [Apple Support: Use Apple products on enterprise networks(gdmf.apple.com 용도)](https://support.apple.com/en-us/101555)
- [SOFA GitHub README](https://github.com/macadmins/sofa/blob/main/README.md)
- [iOS 26.7.3 보안 업데이트: 릴리스 노트가 빈약할수록 플릿 운영 계약이 중요해진다](https://daewooki.github.io/posts/ios-2673-silent-security-rollout/)
- [Android Security Bulletin 패치 레벨로 플릿 업데이트 운영하기](https://daewooki.github.io/posts/android-spl-fleet-operations/)
- [Android Security Bulletin 패치 레벨을 플릿 운영 계약으로 굳히는 법](https://daewooki.github.io/posts/android-asb-fleet-contract-policy/)

[^1]: <https://support.apple.com/en-us/150142>
[^2]: <https://support.apple.com/en-us/100100?is=1ef7934f6635b02395adcab09a0c1b24bf0ea745b648bfe87189de8aadc7300b>
[^3]: <https://sofa.macadmins.io/ios/26/>
[^4]: <https://sofa.macadmins.io/feed/>
[^5]: <https://daewooki.github.io/posts/ios-2673-silent-security-rollout/>
[^6]: <https://developer.apple.com/documentation/devicemanagement/schedule-os-update-command>
[^7]: <https://github.com/apple/device-management/blob/release/declarative/declarations/configurations/softwareupdate.enforcement.specific.yaml>
[^8]: <https://developer.apple.com/documentation/devicemanagement/scheduleosupdatecommand>
[^9]: <https://github.com/apple/device-management/blob/release/mdm/commands/system.update.available.yaml>
[^10]: <https://daewooki.github.io/posts/android-spl-fleet-operations/>
[^11]: <https://daewooki.github.io/posts/android-asb-fleet-contract-policy/>
[^12]: <https://developer.apple.com/documentation/devicemanagement/softwareupdatesettings>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
