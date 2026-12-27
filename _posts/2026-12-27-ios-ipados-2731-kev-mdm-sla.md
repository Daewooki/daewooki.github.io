---
title: "iOS/iPadOS 27.3.1 KEV 등재와 MDM 업데이트 SLA 재설계"
description: "MobileBackup SQLi가 실제 악용·KEV 등재로 격상되면서, iOS 업데이트를 버전 준수율(SLA)로 운영하는 기준을 다시 세웁니다."
date: 2026-12-27 11:21:37 +0900
categories: ["News", "Mobile"]
tags: ["ios", "ipados", "mdm", "kev", "mobilebackup", "vuln-management"]
render_with_liquid: false
---

## 사건 요약: 릴리스(12/21) → KEV(12/22) → due date(12/25)

이번 건은 기술적으로는 “MobileBackup에서 SQLite database를 처리하는 방식”의 취약점이지만, 운영 관점에서는 날짜가 전부입니다.

- Apple은 iOS/iPadOS **27.3.1을 2026-12-21에 릴리스**했고, MobileBackup 항목에서 CVE-2026-145459를 공개했습니다. 또한 “특정 표적을 대상으로 한 매우 정교한 공격에서 악용되었을 수 있다(may have been exploited…)”는 문장을 같이 붙였습니다. Apple이 동시에 밝힌 완화 방향은 “backup 중 SQLite database를 처리하는 폴더를 제한(restricting folders where SQLite databases are processed during backup)”입니다.[^1][^1]
- 다음 날인 2026-12-22, 캐나다 사이버 보안 센터 권고문도 CVE-2026-145459가 wild에서 악용된다고 명시했고, 같은 날 CISA가 KEV Catalog에 추가했다고 적었습니다.[^2][^2]
- KEV 데이터(공식 미러) 기준으로 CVE-2026-145459는 **dateAdded=2026-12-22, dueDate=2026-12-25, forensicTriage=Yes**입니다.[^3][^4]

오늘이 2026-12-27 KST라면, due date(2026-12-25)는 이미 지났습니다. “연말 휴가 시즌이라 다음 주로 미루자”가 통하지 않는 케이스로 분류해야 맞습니다.

## MobileBackup SQLi: 왜 ‘백업’이 공격면이 되나

Apple이 적은 Impact는 단순합니다.

- “maliciously crafted SQLite database를 처리(Processing)하면 arbitrary code execution으로 이어질 수 있다”

그리고 KEV shortDescription은 이를 한 문장으로 다시 씁니다.

- “MobileBackup에서 backup 중 maliciously crafted SQLite database를 처리할 때 SQL injection이 가능하고, 그 결과 arbitrary code execution으로 이어질 수 있다”

이 조합이 주는 운영상의 메시지는, 공격 입력이 네트워크 패킷이 아니라 **백업 입력 데이터(=SQLite 파일)**일 수 있다는 점입니다. 백업은 조직에서 가장 흔하게 일어나는 행위 중 하나입니다.

여기서 중요한 건 “SQLi”라는 CWE 라벨 자체보다, Apple이 fix를 설명할 때 선택한 문장입니다.

- “SQLite database를 처리하는 폴더를 제한했다”

이 표현은 보통 다음 중 하나(혹은 복합)로 읽힙니다.

1) 백업 과정에서 특정 경로의 파일을 SQLite로 열어보고(혹은 VACUUM/compaction 같은 maintenance를 수행하고), 그 과정에서 예상하지 못한 경로의 파일이 SQLite로 해석되는 문제가 있었다.

2) 공격자는 백업 대상 경로 어딘가에 “SQLite로 보이는 파일”을 심고, 백업 컴포넌트가 그 파일을 SQLite로 취급하도록 유도한다.

Apple 문서만으로는 “어떤 폴더가 원래 처리 대상이었고, 어떤 폴더가 원래는 제외됐어야 했는지”가 나오지 않습니다. 그래서 운영 관점에서는 이걸 기술 상세가 아니라 **정책 트리거**로 취급하는 편이 낫습니다. “backup path에 SQLite가 들어가면 안 되는 곳이 있다”라는 결론만으로도 정책을 만들 수 있습니다.[^1]

## ‘실제 악용’과 ‘표적 공격’ 문구를 플릿 정책으로 번역하기

Apple이 쓰는 “extremely sophisticated attack against specific targeted individuals”는 흔히 이렇게 오해됩니다.

- 표적형이니 전체 플릿에는 영향이 없다.
- 우리 조직은 국가 지원 공격 대상이 아니니 우선순위가 낮다.

하지만 이번 건은 KEV에 들어갔습니다. KEV는 “실제 악용(evidence of exploitation in the wild)”을 전제로 하고, 목록에 들어간 순간부터는 (연방 기관 기준이긴 하지만) **패치 타임라인이 ‘권고’에서 ‘데드라인’으로 바뀝니다.**[^4]

게다가 MobileBackup 계열 취약점은 전파 방식이 보통의 remote RCE와 다릅니다. 공격자가 노리는 건 “지금 당장 인터넷에 노출된 서버”가 아니라, 

- 특정 인물의 디바이스에 데이터가 들어오게 만들고(attachment/파일/앱 데이터 등),
- 사용자가 평소처럼 백업을 하게 만들고,
- 백업 과정(종종 root/system context에서 수행되는)에 악성 SQLite가 들어가면서 code execution이 난다

같은 형태가 성립할 수 있습니다. 이 구조가 성립하면, 대규모 스캐닝보다 **특정 사용자/특정 이벤트에서만 터지는** 양상이 오히려 자연스럽습니다.

실제로 외부 CERT 분석에서도 Apple이 exploit 전제조건(예: user interaction 여부)을 공개하지 않았고, zero-click인지도 공개적으로 확인되지 않았다고 짚습니다. 이 말은 반대로, 조직은 “zero-click이 아니면 덜 위험”으로 결론 내릴 근거도 없다는 뜻입니다.[^5][^6]

운영 정책으로 번역하면 다음처럼 정리됩니다.

- “표적형”은 위험도가 낮다는 뜻이 아니라, **탐지·재현·가시성이 낮다**는 뜻으로 해석합니다.
- 백업 경로를 타는 공격은, 조직이 그동안 “사용자 편의 기능”으로 분류해 방치했던 워크플로우가 **권한 높은 코드 경로**로 이어질 수 있다는 신호입니다.

## MDM에서 최소 버전 강제: iOS 27에서 바뀐 전제

### 1) ‘신규 등록’에서의 최소 OS 강제는 ADE에서 이미 가능한 축

Apple 문서에는 Automated Device Enrollment(ADE)에서 “최소 OS 버전 강제”가 가능하다고 명확히 적혀 있습니다. OS가 최소 버전을 만족하지 못하면 Setup Assistant를 진행하기 전에 업데이트/업그레이드를 유도합니다.[^7][^7]

이건 신규 기기 도입 시점에 특히 강력합니다.

- 조직이 소유한 기기는 “등록 순간에 최소 버전 충족”을 강제할 수 있고,
- 결과적으로 생산성 앱, 인증서, VPN, SSO 같은 것을 넣기 전에 이미 baseline을 맞추게 됩니다.

여기서 내가 중요하게 보는 포인트는, 최소 버전 강제를 “보안팀의 요청사항”이 아니라 **조달/온보딩 체크리스트의 일부**로 박아 넣을 수 있다는 점입니다.

### 2) ‘운영 중 기기’는 Update 명령이 아니라 준수율(SLA)로 묶어야 한다

iOS 업데이트는 전통적으로 MDM에서 `ScheduleOSUpdate` 같은 명령으로 “푸시”할 수 있다는 기대가 있었습니다. 그런데 Apple Developer Documentation에는 `Schedule OS Update`가 deprecated이고, 제거되었으며, 대신 declarative management의 `com.apple.configuration.softwareupdate.enforcement.specific`을 쓰라고 적혀 있습니다.[^8][^8]

이 변화는 iOS/iPadOS 27 시점에서 특히 운영 리스크를 만듭니다.

- 어떤 MDM은 내부적으로 아직도 `ScheduleOSUpdate` 계열에 의존할 수 있고,
- OS가 명령 자체를 더 이상 받지 않는 시점이 오면(문서 기준으로는 “Removed”), “업데이트를 눌렀는데 아무 일도 안 일어나는” 상태가 생깁니다.

실무에서는 “MDM으로 업데이트 푸시하면 되지 않나?”가 아니라, **버전 준수율을 SLO/SLA로 관리**해야 합니다.

- 준수율을 정의한다: 전체 플릿 중 “27.3.1 이상” 비율
- 마감 시간을 정의한다: KEV due date 또는 그보다 빠른 내부 due date
- 예외를 정의한다: 특정 앱/업무 때문에 업데이트가 불가능한 기기의 승인 절차

이게 되어야 연말/연휴처럼 사람이 없는 기간에도 자동으로 굴러갑니다.

### 3) Conditional Access는 ‘OS 버전’을 단독으로 보지 말고 ‘컴플라이언스 상태’를 보게 해야 한다

MDM마다 UI는 다르지만, 패턴은 같습니다.

- OS 버전이 최소 기준보다 낮으면 non-compliant
- non-compliant이면 SSO/메일/VPN/업무앱 접근 차단

여기서 운영이 흔들리는 지점은 두 가지입니다.

1) “차단”은 보안의 승리처럼 보이지만, 실제로는 헬프데스크 폭탄으로 이어지기 쉽습니다.
2) 그래서 차단을 늦추는 순간, 업데이트 정책은 사실상 선언문이 됩니다.

내 경험상 해법은 “차단 여부”가 아니라 “링과 예외”를 먼저 설계하는 겁니다. 아래 KEV due date 기반 운영에서 이걸 같이 엮습니다.

## KEV due date 기반으로 롤아웃 링/예외 승인 체계를 만드는 방식

CISA BOD 26-04는 연방 기관을 대상으로 한 지침이지만, 기업 환경에서도 프레임워크로 쓰기 좋습니다. 핵심은 “모든 취약점 = 즉시 패치”가 아니라, 몇 가지 질문(노출, KEV 여부, 자동화, 기술 영향)을 통해 타임라인을 정한다는 점입니다.[^9][^10]

KEV entry 자체도 dueDate와 forensicTriage 여부를 제공합니다. CVE-2026-145459는 dueDate가 2026-12-25이고, forensicTriage=Yes입니다.[^4]

여기서 “dueDate는 연방 기관용이니 우리는 상관없다”로 끝내면, 결국 내부에서 다시 due date를 만들게 됩니다. 그럴 바에는, 외부 dueDate를 내부 SLA의 앵커로 쓰는 편이 운영 비용이 낮습니다.

### 링 설계 예시: due date에서 거꾸로 일정 만들기

내가 현실적으로 굴려본 링은 보통 4~5개입니다.

- Ring 0 (Canary): 보안/플랫폼팀 보유 기기, 릴리스+24h 이내
- Ring 1 (Pilot): IT/헬프데스크/업무 핵심 사용자, 릴리스+48h 이내
- Ring 2 (Broad): 일반 사용자, 릴리스+72h 이내
- Ring 3 (Lagging): 예외 후보군, due date 직전까지 유예
- Ring X (Quarantine): due date 이후에도 미준수인 기기. 접근 정책이 강제되는 구간

이번 케이스는 dateAdded=12/22, dueDate=12/25였기 때문에, “Broad를 due date 전에 끝낸다”가 아니라, Broad를 사실상 **12/24까지 완료**해야 맞습니다. 12/25는 항상 장애/휴일/배터리/스토리지/네트워크 문제가 터지는 날이기 때문입니다.

### 예외 승인: ‘업데이트를 못 한다’가 아니라 ‘언제까지 못 한다’를 계약으로 만든다

예외를 허용해야 하는 상황은 실제로 자주 옵니다.

- 특정 iOS 버전에서만 동작하는 레거시 MDM 에이전트
- 특정 VPN/보안앱이 업데이트 후 크래시
- BYOD에서 사용자 동의/시간이 필요

예외 승인서에 내가 꼭 넣는 항목은 다음 4개입니다.

1) 예외 대상 기기 식별(Serial/UDID/Owner)
2) 업무 영향(왜 지금 올리면 안 되는지)
3) 보완 통제(메일 차단, 사내 Wi-Fi만 허용, 특정 앱 제거 등)
4) 만료일(예외 종료 날짜)과 재승인 조건

예외를 “한 번 승인하면 끝”으로 만들면, 업데이트 정책이 시간이 지나면서 구멍이 됩니다. 예외는 티켓으로 남기고 만료일이 지나면 자동으로 Quarantine 링으로 넘어가야 합니다.

### forensicTriage=Yes를 모바일에 적용하면 생기는 질문

CVE-2026-145459는 KEV 데이터에서 forensicTriage=Yes입니다.[^4]

연방 지침 문맥에서 forensic triage는 “패치만 하지 말고, 이미 뚫렸는지 확인하라”입니다. 구현 가이드는 triage step(스코핑, 증거 수집, 분석, 에스컬레이션 결정 등)을 제시합니다.[^11][^12]

모바일에서 이걸 그대로 구현하려면 비용이 큽니다. 그래서 나는 모바일에서는 forensicTriage를 “전수 포렌식”이 아니라, 아래 조건을 만족하는 **표본 기반/신호 기반 점검**으로 바꿉니다.

- 고위험 사용자(임원, 재무, 보안, 대외 협업) 기기
- 업데이트 지연/거부 패턴이 있는 기기
- 로컬 백업이 자주 수행되는 개발/테스트용 기기
- 의심스러운 백업 아티팩트가 관측된 케이스

이 글의 후반부에서 백업 워크플로우 점검을 코드로 연결합니다.

## 백업·포렌식 워크플로우에서 MobileBackup 경로 점검하기

Apple이 fix를 “SQLite database를 처리하는 폴더 제한”으로 설명했기 때문에, 백업 워크플로우에서 나는 두 가지를 확인합니다.

1) 조직의 백업/포렌식 파이프라인이 “SQLite가 들어오면 안 되는 경로”를 방치하고 있지 않은가
2) 이미 생성되어 보관 중인 로컬 백업들에, 이상한 SQLite 파일이 섞여 있지 않은가

여기서 전제부터 명확히 해야 합니다.

- 취약점은 ‘백업을 만드는 과정’에서 트리거될 가능성이 크고(Apple/KEV 표현이 그렇게 말합니다), 단순히 “백업 파일을 PC에서 열어보는 행위”가 취약점을 다시 트리거한다고 단정할 근거는 없습니다.[^1]
- 그럼에도 불구하고, 로컬 백업은 “그 당시 디바이스 파일 상태”의 스냅샷이기 때문에, 공격 입력(악성 SQLite)이 존재했는지 여부를 **사후에 발견할 단서**가 됩니다.

### iOS 로컬 백업 구조에서 내가 보는 지점

로컬 백업의 핵심은 `Manifest.db`입니다. `Manifest.db`는 SQLite DB이며, 어떤 파일이 백업에 포함되었는지 `domain`, `relativePath`로 매핑합니다.[^13][^13]

즉, “SMS attachment 경로 아래에 정체불명의 .db/.sqlite 파일이 있었다” 같은 걸 빠르게 찾을 수 있습니다.

### (코드) 로컬 백업에서 의심 SQLite 파일을 찾는 스캐너

아래 스크립트는 macOS/Windows에서 iOS 로컬 백업 폴더를 대상으로 다음을 수행합니다.

- 백업 폴더들(UDID 디렉터리)을 순회
- `Manifest.db`에서 `relativePath`에 `Library/SMS/Attachments/`가 포함된 레코드 중
  - 확장자가 `.db`, `.sqlite`, `.sqlite3`이거나
  - 실제 파일 헤더가 `SQLite format 3`로 시작하는 파일
- 해당 파일의 백업 저장 경로(해시 기반 저장)를 계산해, 실제 바이트를 확인

> 현실적으로 공격자가 꼭 `.db` 확장자를 사용할 필요는 없습니다. 그래서 확장자 필터만으로 끝내지 않고, SQLite 헤더까지 확인합니다.

```python
#!/usr/bin/env python3
import argparse
import os
import sqlite3
from pathlib import Path

SQLITE_MAGIC = b"SQLite format 3\x00"

def guess_backup_file_path(backup_dir: Path, file_id_hex: str) -> Path:
    # iOS 10+ 백업 포맷: <backup>/<first2>/<fileID>
    return backup_dir / file_id_hex[:2] / file_id_hex

def is_sqlite_file(p: Path) -> bool:
    try:
        with p.open("rb") as f:
            head = f.read(len(SQLITE_MAGIC))
        return head == SQLITE_MAGIC
    except FileNotFoundError:
        return False

def scan_one_backup(backup_dir: Path) -> list[dict]:
    manifest = backup_dir / "Manifest.db"
    if not manifest.exists():
        return []

    conn = sqlite3.connect(str(manifest))
    conn.row_factory = sqlite3.Row

    # Files(fileID TEXT PRIMARY KEY, domain TEXT, relativePath TEXT, flags INTEGER, file BLOB)
    # 블로그/포렌식 자료에서 널리 관측되는 스키마 형태를 가정합니다.
    q = """
    SELECT fileID, domain, relativePath
    FROM Files
    WHERE relativePath LIKE '%Library/SMS/Attachments/%'
    """

    hits = []
    for row in conn.execute(q):
        file_id = row["fileID"]
        rel = row["relativePath"] or ""

        ext = rel.lower().split(".")[-1] if "." in rel else ""
        ext_suspect = ext in {"db", "sqlite", "sqlite3"}

        file_path = guess_backup_file_path(backup_dir, file_id)
        magic = is_sqlite_file(file_path)

        if ext_suspect or magic:
            hits.append(
                {
                    "fileID": file_id,
                    "domain": row["domain"],
                    "relativePath": rel,
                    "backupStoredPath": str(file_path),
                    "sqliteMagic": magic,
                    "extSuspect": ext_suspect,
                }
            )

    conn.close()
    return hits

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument(
        "--root",
        required=True,
        help="백업 루트 (예: macOS ~/Library/Application Support/MobileSync/Backup)",
    )
    args = ap.parse_args()

    root = Path(os.path.expanduser(args.root)).resolve()
    if not root.exists():
        raise SystemExit(f"not found: {root}")

    any_hit = False
    for child in sorted(root.iterdir()):
        if not child.is_dir():
            continue
        # UDID 디렉터리 형태를 엄밀히 검증하지 않고, Manifest.db 존재로 판단
        hits = scan_one_backup(child)
        if hits:
            any_hit = True
            print(f"=== backup: {child.name} ===")
            for h in hits:
                print(
                    "-",
                    f"{h['relativePath']} | domain={h['domain']} | sqliteMagic={h['sqliteMagic']} | stored={h['backupStoredPath']}",
                )

    if not any_hit:
        print("no suspicious SQLite artifacts under Library/SMS/Attachments")

if __name__ == "__main__":
    main()
```

실행 예시는 다음입니다.

```bash
# macOS (Finder/iTunes 계열)
python3 scan_ios_backup_mobilebackup.py \
  --root "$HOME/Library/Application Support/MobileSync/Backup"

# Windows (전통적인 iTunes 경로 예시)
python scan_ios_backup_mobilebackup.py \
  --root "%APPDATA%\Apple Computer\MobileSync\Backup"
```

이 스캐너는 “CVE-2026-145459 악용 여부를 확정”하지 않습니다. 대신 조직 입장에서 더 중요한, 

- 백업에 들어가서는 안 될 위치에 SQLite 파일이 섞여 있는지
- 포렌식/분석 파이프라인에서 그걸 자동으로 표식할 수 있는지

를 확인하는 도구입니다.

### MobileBackup 경로 점검을 ‘운영 통제’로 바꾸는 방식

내가 정책으로 가져가는 형태는 보통 이렇습니다.

- 로컬 백업이 생성되는 엔드포인트(포렌식 랩 PC, 개발자 Mac, 헬프데스크 PC)에서
  - “최신 iOS(iOS 27.3.1+) 디바이스만 백업 허용” 또는
  - “백업 수행 전 OS 버전 검사”
- 백업 아카이브가 저장되는 위치(사내 NAS/증거 보관소)에 대해
  - `Manifest.db` 기반의 주기 스캔
  - `Library/SMS/Attachments` 아래 SQLite 관측 시 티켓 자동 생성

취약점이 백업 중 SQLite 처리를 타고 들어오는 구조라면, “백업을 자주 수행하는 사용자/조직”이 오히려 공격면이 넓습니다.

## (코드) KEV due date를 받아서 내부 롤아웃 링 일정을 산출하기

KEV는 운영에 바로 꽂을 수 있는 데이터입니다.

- dateAdded: 카운트다운 시작점
- dueDate: 최소한의 외부 기준 데드라인
- forensicTriage: triage 필요 여부

CISA 사이트가 환경에 따라 접근/레이트리밋 이슈가 생길 수 있어서, 나는 GitHub의 공식 미러(`cisagov/kev-data`)를 소스로 씁니다.[^3]

아래 스크립트는 KEV JSON에서 CVE 하나를 찾아서 링별 권장 마감일을 계산합니다.

```python
#!/usr/bin/env python3
import argparse
import datetime as dt
import json
import sys
import urllib.request

KEV_URL = "https://raw.githubusercontent.com/cisagov/kev-data/refs/heads/develop/known_exploited_vulnerabilities.json"

def d(s: str) -> dt.date:
    return dt.date.fromisoformat(s)

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--cve", required=True)
    ap.add_argument(
        "--today",
        default=None,
        help="YYYY-MM-DD (미지정 시 UTC 오늘)",
    )
    args = ap.parse_args()

    today = d(args.today) if args.today else dt.datetime.utcnow().date()

    with urllib.request.urlopen(KEV_URL, timeout=30) as r:
        data = json.load(r)

    vulns = data["vulnerabilities"]
    hit = next((v for v in vulns if v.get("cveID") == args.cve), None)
    if not hit:
        print("not found in KEV:", args.cve)
        return 2

    date_added = d(hit["dateAdded"])
    due = d(hit["dueDate"])

    # 링 정책(예시): dateAdded 기준
    ring0 = date_added + dt.timedelta(days=1)
    ring1 = date_added + dt.timedelta(days=2)
    ring2 = date_added + dt.timedelta(days=3)

    print("cve:", hit["cveID"])
    print("name:", hit["vulnerabilityName"])
    print("vendor/product:", hit["vendorProject"], "/", hit["product"])
    print("dateAdded:", date_added.isoformat())
    print("dueDate:", due.isoformat())
    print("forensicTriage:", hit.get("forensicTriage"))
    print("knownRansomwareCampaignUse:", hit.get("knownRansomwareCampaignUse"))

    print("\nrollout plan (example):")
    print("- Ring0(canary) deadline:", ring0.isoformat())
    print("- Ring1(pilot)  deadline:", ring1.isoformat())
    print("- Ring2(broad)  deadline:", ring2.isoformat())
    print("- Hard stop (dueDate):     ", due.isoformat())

    if today > due:
        print("\nstatus: OVERDUE (today is after dueDate)")
    elif today == due:
        print("\nstatus: DUE TODAY")
    else:
        print("\nstatus: within window")

    return 0

if __name__ == "__main__":
    sys.exit(main())
```

오늘 날짜를 2026-12-27로 넣으면, 이번 건은 즉시 “OVERDUE”로 떨어져야 합니다.

```bash
python3 kev_rollout_plan.py --cve CVE-2026-145459 --today 2026-12-27
```

이 계산은 조직 상황에 맞게 조정하되, 중요한 건 “업데이트를 권고한다”가 아니라 “업데이트 **데드라인을 계산해 시스템이 강제한다**”로 만드는 겁니다.

## 외부 기술 분석(비공식 재현)에서 읽을 수 있는 것과, 읽으면 안 되는 것

Apple은 기술 상세를 거의 공개하지 않습니다. 그래서 외부에서는 재현/추정 문서가 빠르게 쌓입니다.

예를 들어 한 GitHub 리포지터리는 CVE-2026-145459를 “MobileBackup path issue”로 규정하고, `Library/SMS/Attachments` 아래에 심은 DB가 BackupAgent2의 SQLite 처리 경로로 들어가면서 문제가 된다는 가설을 제시합니다. 다만 그 리포지터리의 체인은 CVE-2026-145459 단독이 아니라, 별도의 SQLite FTS5 취약점(overflow)을 결합했다고 스스로 명시합니다.[^14][^14]

여기서 운영자가 얻어야 할 건 “exploit 코드”가 아니라 다음 두 가지뿐입니다.

1) 공격 입력이 “SMS attachment 경로 같은, 백업 대상이면서 사용자가 외부 입력을 받기 쉬운 위치”로 들어올 수 있다는 가능성
2) 백업 컴포넌트가 높은 권한(시스템 데몬)에서 SQLite compaction/VACUUM 같은 경로를 탈 수 있다는 가능성

반대로, 읽으면 안 되는 건 이것입니다.

- 특정 리포지터리의 체인이 곧바로 wild exploit의 실제 체인이라고 단정하는 것
- “이 경로만 막으면 된다”로 범위를 축소하는 것

Apple이 실제로 어떤 경로 제한을 넣었는지, 그리고 iCloud backup과 로컬 backup에서 동일하게 트리거되는지는 공개 정보만으로 확정하기 어렵습니다. 그래서 운영은 “추정 기반 차단”이 아니라 “최소 버전 강제”로 가야 합니다.

## 반론과 회의론: MDM 강제 업데이트는 늘 부작용이 따른다

강제 업데이트 정책을 세우면 항상 다음 반론이 나옵니다.

- 업무 앱이 깨지면 누가 책임지나
- 연말에 기기 재부팅/대역폭 폭주가 나면 더 큰 장애 아닌가
- 표적 공격인데 왜 전사 강제가 필요한가

이 반론들은 대체로 사실입니다. 그래서 나는 “강제 업데이트”를 단일 스위치로 보지 않습니다. **링 운영 + 예외 승인 + 차단 정책의 점진적 강화**가 한 세트입니다.

- Ring 0/1에서 앱 호환성 리스크를 먼저 확인하고
- Ring 2에서 대규모 전개를 하되
- due date가 가까워질수록 차단 정책을 강화하고
- 예외는 티켓으로만 살아남게 만들고
- 예외 만료 시 자동으로 Quarantine으로 이동

이게 갖춰지면, 강제 업데이트의 부작용은 “우발적 장애”가 아니라 “예상된 비용”이 됩니다.

## 연말 휴가 시즌에 ‘정책/차단 규칙’을 먼저 확정해야 하는 이유

연휴에는 사람이 없어서 배포를 못 하는 게 아니라, 사람이 없어서 “승인”과 “예외 판단”이 멈춥니다.

iOS 보안 업데이트를 운영에서 진짜로 굴리려면, 릴리스 당일에 아래가 미리 정해져 있어야 합니다.

- 최소 버전(이번 건은 27.3.1)
- 준수율 목표와 마감 시간(KEV due date 또는 내부 기준)
- 예외 승인자와 승인 조건
- due date 이후 접근 정책(메일/VPN/SSO/업무앱 차단 범위)
- 포렌식/백업 아티팩트 점검의 범위(누가, 무엇을, 어디까지)

이번 건은 KEV 데이터에 “forensicTriage=Yes”까지 들어가 있기 때문에, 조직이 high-risk 사용자군을 별도로 다루고 있다면 “업데이트 지연 기기”는 곧바로 triage 대상군으로 끌어올려야 합니다.[^4]

## 이번 건을 계기로 다시 쓰는 MDM 운영 기준

내 기준에서 iOS 보안 업데이트를 ‘버전 준수율(SLA)’로 운영한다는 말은 다음 3가지를 동시에 만족시키는 겁니다.

1) MDM에서 최소 버전 강제
- ADE 신규 등록 시 최소 OS 버전 강제는 기본값으로 둡니다.[^7]
- 운영 중 기기는 “업데이트 푸시”보다 “컴플라이언스 기반 차단”이 중심이 됩니다.
- iOS 27부터 MDM 명령 모델이 바뀌는 지점(`ScheduleOSUpdate` 제거/대체)을 반드시 감안합니다.[^8]

2) 백업·포렌식 워크플로우에서 MobileBackup 경로 점검
- 로컬 백업 저장소는 `Manifest.db` 기반으로 빠르게 스캔할 수 있습니다.[^13]
- `Library/SMS/Attachments` 등 외부 입력이 섞이기 쉬운 경로 아래 SQLite 아티팩트를 표식해서, “업데이트 지연 + 의심 아티팩트” 조합을 우선 조사 대상으로 올립니다.

3) KEV due date 기반으로 링/예외 승인 체계 구성
- KEV는 “우선순위”가 아니라 “달력”입니다. dateAdded부터 카운트다운을 시작하고 dueDate를 hard stop으로 둡니다.[^4]
- 예외는 허용하되, 만료일과 보완 통제를 계약으로 남깁니다.

CVE-2026-145459는 Apple이 ‘실제 악용 가능성’을 명시했고, KEV에서 dueDate까지 박혔습니다. 이 조합은 연말이든 평일이든 해석이 동일합니다. iOS 업데이트를 “권고”로 남겨두는 순간, 백업 같은 일상 워크플로우가 공격면이 되는 쪽으로 조직이 진화합니다.

## 참고 자료

- [About the security content of iOS 27.3.1 and iPadOS 27.3.1](https://support.apple.com/en-us/150281)
- [Apple security advisory (AV26-1294) - Update 1](https://www.cyber.gc.ca/en/alerts-advisories/apple-security-advisory-av26-1294)
- [CISA KEV 데이터 저장소(공식 미러): CISAGov/kev-data](https://github.com/CISAGov/kev-data)
- [CISA BOD 26-04: Prioritizing Security Updates Based on Risk](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk)
- [BOD 26-04 Implementation Guidance: Prioritizing Security Updates Based on Risk](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- [NVD: CVE-2026-145459](https://nvd.nist.gov/vuln/detail/cve-2026-145459)
- [Apple 배포 가이드: Enforce a minimum version of iOS, iPadOS, macOS, and visionOS](https://support.apple.com/guide/deployment/automated-device-enrollment-management-dep73069dd57/web)
- [Apple Developer Documentation: Schedule OS Update](https://developer.apple.com/documentation/DeviceManagement/Schedule-OS-Update-Command)
- [Transparent iOS backups (Manifest.db 구조 참고)](https://dariusf.github.io/blog/ios-backups/)
- [비공식 재현 시도 리포지터리: acheong08/CVE-2026-145459](https://github.com/acheong08/CVE-2026-145459)
- [Pakistan National CERT Advisory (CVE-2026-145459 관련)](https://pkcert.gov.pk/advisory/26/35.pdf)
- [내 이전 글: iOS 26.7.3 보안 업데이트와 플릿 운영 계약](https://daewooki.github.io/posts/ios-2673-silent-security-rollout/)
- [내 이전 글: iOS 26.7.4 보안 업데이트와 플릿 운영 계약](https://daewooki.github.io/posts/ios-2674-security-update-fleet-contract/)

[^1]: <https://support.apple.com/en-us/150281>
[^2]: <https://www.cyber.gc.ca/en/alerts-advisories/apple-security-advisory-av26-1294>
[^3]: <https://github.com/CISAGov/kev-data>
[^4]: <https://raw.githubusercontent.com/cisagov/kev-data/refs/heads/develop/known_exploited_vulnerabilities.json>
[^5]: <https://pkcert.gov.pk/advisory/26/35.pdf>
[^6]: <https://pkcert.gov.pk/advisory/26/35.pdf#page=1>
[^7]: <https://support.apple.com/guide/deployment/automated-device-enrollment-management-dep73069dd57/web>
[^8]: <https://developer.apple.com/documentation/DeviceManagement/Schedule-OS-Update-Command>
[^9]: <https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk>
[^10]: <https://www.dejavu.org/cgi-bin/get.cgi?url=https%3A%2F%2Fwww.cisa.gov%2Fnews-events%2Fdirectives%2Fbod-26-04-prioritizing-security-updates-based-risk&ver=93>
[^11]: <https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk>
[^12]: <https://unmasked.goodfriends.workers.dev/megan-https-us-cert.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk>
[^13]: <https://dariusf.github.io/blog/ios-backups/>
[^14]: <https://github.com/acheong08/CVE-2026-145459>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
