---
title: "Exchange Server OWA XSS 제로데이(CVE-2026-145693) 운영 점검"
description: "패치 없이 CSP/URL Rewrite 완화로만 대응 중인 CVE-2026-145693에서 운영팀이 확인해야 할 적용 조건·IE mode 예외·로그 포인트를 정리합니다."
date: 2026-12-08 14:31:55 +0900
categories: ["News", "Security"]
tags: ["exchange-server", "outlook-on-the-web", "cve-2026-145693", "emergency-mitigation-service", "iis-url-rewrite", "xss"]
render_with_liquid: false
---

## 무슨 일이 있었는지: 패치가 아니라 ‘완화’만 배포된 Critical OWA XSS

Microsoft는 2026-12-06에 Exchange Server의 Outlook on the web(OWA)에서 발생하는 XSS 취약점 **CVE-2026-145693**를 공개했고, “Exploitation Detected”로 표기했습니다. 공격자는 메일박스에 특수하게 조작한 이메일을 보내고 사용자가 OWA에서 해당 메일을 열었을 때(그리고 Microsoft가 구체적으로 밝히지 않은 추가 상호작용 조건이 충족되면) 사용자의 브라우저 컨텍스트에서 임의 JavaScript를 실행할 수 있다고 설명합니다. 결과적으로 사용자의 세션에서 메일을 읽거나(기밀성) 사용자를 가장해 메일을 보낼 수 있는(무결성) 형태로 이어질 수 있습니다.[^1]

중요한 지점은 2026-12-08(사용자 기준 KST) 시점에서 Microsoft가 “영구적인 security update는 준비 중이며 추후 배포/공지하겠다”고만 밝혔고, 즉시 적용 가능한 대응은 ‘코드 패치’가 아닌 emergency mitigation(완화) 중심으로 안내되고 있다는 점입니다.[^2]

이 완화는 새로 만든 것이 아니라 2026년 5월에 공개된 CVE-2026-42897용 OWA CSP 완화를 재활성화한 것으로, 당시 완화를 아직 유지하고 있던 서버는 이번 CVE에도 이미 완화된 상태라고 Microsoft가 명시합니다.[^1]

## 배경과 맥락: 왜 ‘CSP/URL Rewrite’가 임시방편이 되는가

Microsoft가 제시한 완화의 골자는 IIS URL Rewrite(Outbound rule)를 이용해 OWA의 HTML 응답에 Content-Security-Policy(CSP) 헤더를 주입하는 방식입니다. EOMT(Exchange On-premises Mitigation Tool) 문서에서도 CVE-2026-145693/42897 완화를 “Outbound URL Rewrite adding Content-Security-Policy header to OWA HTML responses”로 설명합니다.[^3]

이 접근은 XSS의 exploit chain을 “서버가 입력을 완전히 sanitize한다”로 끊는 게 아니라, “브라우저가 인라인 스크립트/위험한 스크립트 실행을 거부하도록” 제약을 거는 쪽입니다. 그래서 다음 특성이 생깁니다.

* 취약점 자체가 사라지지 않습니다. 헤더 정책이 기대한 대로 적용되고, 클라이언트가 CSP를 제대로 지원하며, 정책이 우회되지 않는다는 전제에서만 위험을 낮춥니다.
* 기능 영향이 따라옵니다. Microsoft는 mitigation 적용 후 OWA Print Calendar 불가, Inline images 표시 문제, OWACalendar.Proxy healthset 비정상, published calendars 오류(500) 같은 이슈를 ‘Known issues’로 공개했습니다.[^2]

운영팀 관점에서는 “완화가 켜져 있느냐/없느냐”만큼 “완화가 켜져 있다고 믿고 있는 근거가 무엇이냐”와 “완화가 깨지는 예외 경로가 남아 있느냐”가 사고 유무를 가릅니다.

## 왜 중요한지: 운영팀에게는 ‘적용 조건’과 ‘예외 클라이언트’가 핵심 리스크가 된다

이 이슈가 운영 대응을 어렵게 만드는 포인트는 크게 3가지입니다.

### 1) Exchange EM Service가 ‘모든 서버에 자동 적용’이 아니다

Microsoft는 권장 옵션으로 Exchange Emergency Mitigation(EM) Service를 제시하지만, 조건이 있습니다. Exchange Team Blog는 “EM Service가 enable되어 있고, 서버가 2026년 6월 업데이트 이상”인 경우 자동 mitigation이 릴리스되었다고 명시합니다.[^2]

여기서 “왜 하필 2026-06 이후냐”는 운영에서 자주 놓치는 부분인데, Microsoft Support 문서에 따르면 2026년 7월부터 EMS/Flighting이 사용하는 서명 체인(issuer)이 바뀌었고, 2026년 6월 업데이트(또는 이후)를 설치하지 않은 Exchange는 이후 배포되는 mitigation을 처리하지 못하며 Application 로그에 Event ID 1008(unknown issuer/EKU mismatch) 오류가 남을 수 있습니다. 즉, EM Service가 켜져 있어도 ‘새 mitigation을 소화할 수 없는 빌드’가 현실적으로 존재합니다.[^4]

### 2) MitigationsApplied 값만 믿기 어렵다(“flapping”/표기 혼선)

Exchange Team Blog 댓글에서도 `Get-ExchangeServer | fl Name, MitigationsApplied` 결과가 PING1만 보였다가 M2.1.0이 보였다가 다시 사라지는 등 상태가 흔들려 보인다는 운영자 경험이 공유됐습니다. 그 댓글에서 실제 보호 여부는 IIS URL Rewrite 규칙 존재/활성화로 교차검증했다고 적고 있습니다.[^2]

운영에서 이 패턴이 위험한 이유는 단순합니다. “적용되어 있다”고 표시만 보고 멈추면, 실제로는 OWA 가상 디렉터리에 outbound rule이 없거나 disabled인 상태가 남을 수 있습니다. 반대로 표시가 흔들려도 실제 rule이 살아 있으면 당장 위험은 낮아집니다. 따라서 확인 포인트는 ‘표기’가 아니라 ‘실제 IIS 구성과 응답 헤더’여야 합니다.

### 3) **IE / Edge IE mode는 완화가 적용되어도 보호되지 않는다**

Microsoft는 이번 완화가 CSP 기반이며, Internet Explorer 또는 Microsoft Edge의 Internet Explorer mode로 OWA에 접속하는 경우 CSP가 동작하지 않아서 보호되지 않는다고 MSRC FAQ와 Exchange Team Blog 양쪽에서 명시합니다.[^1]

운영 관점에서는 여기서 사고가 많이 납니다.

* 서버는 “Mitigation Applied: True”이고
* 외부 취약점 점검도 “헤더가 보인다”로 통과했는데
* 내부 일부 사용자가 IE mode(또는 호환성 보기/레거시 임베디드 브라우저)로 OWA를 열고 있었다

이 조합이면 실제 공격은 그 사용자 세션을 통해 그대로 성립할 수 있습니다. 이 취약점이 “사용자가 OWA에서 메일을 열어야 한다” 조건(UI:R)을 갖는 만큼, 사용자 단말/브라우저 현실이 곧 공격 표면입니다.[^1]

## 반론과 회의론: CSP 헤더 하나로 버틸 수 있나

CSP 기반 완화는 공격 난이도를 높이는 효과가 있지만, 운영 입장에서는 다음 회의론이 자연스럽습니다.

### “XSS면 결국 bypass가 나오는 것 아닌가?”

일반론으로는 맞습니다. CSP는 강력하지만, 정책이 허용하는 도메인/inline 처리, 브라우저별 구현 차이, 제품 코드가 가진 기존 스크립트 동작과의 상호작용 때문에 예외가 생기기 쉽습니다. Microsoft가 ‘Known issues’를 공식적으로 열거한 것 자체가 “정상 기능도 일부 막는다”는 뜻이고, 기능을 막는다는 건 곧 정책이 공격면을 줄였다는 뜻이기도 합니다.[^2]

다만 여기서 운영 판단을 단순화하면 안 됩니다. 지금 국면의 목표는 “완벽한 방어”가 아니라 “패치가 나올 때까지, 대규모 자동화 공격/실사용 exploitation을 당장 줄이는 것”에 가깝습니다. MSRC가 Exploitation Detected를 표기한 상황에서 완화를 미적용으로 방치하는 쪽이 훨씬 위험합니다.[^1]

### “6월 이후 빌드만 EM Service가 먹히면, 최신으로 잘 올린 곳이 더 안전한가?”

원칙적으로는 그렇지만, 댓글에서 언급된 것처럼 “최신 SU인데 EOMT가 code fix로 판단해 mitigation을 스킵했다”는 식의 혼선은 실제 현장에서 나옵니다(특히 이번 완화가 과거 CVE와 동일한 mitigation을 재활성화하는 구조라서 더 그렇습니다).[^2]

여기서 결론은 하나입니다. 코드/버전/표기 논쟁보다, 아래를 직접 확인해야 합니다.

* OWA에 outbound URL Rewrite rule이 실제로 존재하고 enabled인지
* 외부에서 OWA HTML 응답에 CSP 헤더가 실제로 붙는지
* IE / IE mode 트래픽이 남아 있는지

## 앞으로 지켜볼 것: ‘영구 패치’가 나오기 전까지 변수 3가지

Microsoft는 Exchange Server SE용 security update를 “향후 릴리스/공지”하겠다고 했지만, 일정은 제시하지 않았습니다.[^2]

완화만으로 버티는 기간에 운영팀이 특히 추적해야 하는 변수는 3가지입니다.

1) **Mitigation 정의 파일(EEMS XML) 전파 상태**: Exchange Team Blog는 2026-12-07 업데이트로 “updated EEMS XML definition file이 WW service를 통해 propagate 되고 있다”고 적었습니다. 이 말은 곧 전파 지연/캐시/정의 파일 버전 차로 서버별 적용 타이밍이 달라질 수 있다는 뜻입니다.[^2]

2) Known issues의 운영 영향 범위: Print Calendar, Inline images, published calendars(500), OWACalendar.Proxy healthset 경고는 단순 UX 문제가 아니라 모니터링/헬프데스크/업무 프로세스에 직접 영향이 납니다. 특히 healthset 비정상은 “장애로 오인한 대응”을 유발합니다.[^2]

3) EM Service 수신 불가 서버의 존재: 앞서 언급한 2026년 6월 업데이트 미적용 서버는 7월 이후 mitigation을 처리 못 할 수 있고, 이번 이슈처럼 “즉시 mitigation이 필요한 시점”에 가장 큰 구멍이 됩니다.[^4]

## ‘완화만 있는 기간’ 운영팀 체크리스트

여기부터는 실제 점검 순서로 적습니다. 이상적으로는 “조직 전체 Exchange 서버 목록 → 빌드/EM Service 수신 가능 여부 → mitigation 차단 여부 → IIS rule/헤더 검증 → IE mode 트래픽 제거 → 탐지/로그 강화” 흐름이 깔끔합니다.

### 1) 영향을 받는 범위를 먼저 고정한다

Microsoft는 on-premises Exchange Server SE가 영향받고, Exchange Online은 영향받지 않는다고 했습니다. 또한 Exchange 2016/2019는 out of support로 영구 패치가 제공되지 않을 수 있으니 “permanently vulnerable로 간주”하라고 적었습니다.[^2]

따라서 범위는 다음처럼 나눠야 합니다.

* Exchange Server SE에서 OWA가 활성화된 서버(외부 공개/내부만 여부 무관)
* Exchange 2016/2019(있다면): 이번 완화가 임시로 도움이 될 수는 있어도, 운영 계획상 “언젠가 패치로 해결”이 불가능하다는 점을 별도로 취급

### 2) EM Service가 ‘새 mitigation을 받을 수 있는 빌드’인지 확인한다

EM Service가 켜져 있어도 서버가 2026년 6월 업데이트를 설치하지 않았으면, 2026년 7월 이후 배포되는 mitigation 정의 파일을 서명 검증 실패로 처리할 수 있습니다. 이 경우 Application 로그에 MSExchange Mitigation Service Event ID 1008이 남고, “unknown issuer / EKU mismatch” 오류가 기록될 수 있다고 Microsoft Support 문서가 설명합니다.[^4]

Exchange SE 빌드 확인은 여러 방법이 있지만, 운영 자동화에서는 아래 정도가 가장 많이 씁니다.

```powershell
# Exchange 서버 빌드/버전(대표 문자열) 확인
Get-ExchangeServer | Select-Object Name,AdminDisplayVersion | Format-Table -AutoSize
```

그리고 최소 기준이 되는 “June 2026 업데이트(Exchange SE RTM Jun26SU)” 빌드는 Microsoft Learn의 build numbers 표에서 확인할 수 있습니다(예: 15.2.2562.43).[^5]

현장에서는 “버전 문자열이 June 이상인지”보다 “EM Service가 실제로 동작하고 있는지”를 같이 보는 게 낫습니다.

```powershell
# MSExchangeMitigation 서비스 상태
Get-Service MSExchangeMitigation | Format-List Status,Name,StartType

# 최근 48시간 동안 EM Service 관련 이벤트 확인 (성공/오류)
$since = (Get-Date).AddHours(-48)
Get-WinEvent -FilterHashtable @{LogName='Application'; ProviderName='MSExchange Mitigation Service'; StartTime=$since} |
  Select-Object TimeCreated, Id, LevelDisplayName, Message |
  Sort-Object TimeCreated
```

EM Service의 감사/로깅에 대해 Microsoft Learn은 Event 1005/1006을 성공 액션(예: mitigation 적용)으로, Event 1008을 오류(예: OCS 도달 실패)로 예시를 들고, 별도의 텍스트 로그가 `%ExchangeInstallPath%\V15\Logging\MitigationService` 폴더에 남는다고 적습니다.[^6]

여기서 “이벤트가 있다/없다”만 보지 말고, 1008류 오류가 반복되는 서버가 있는지(= 완화를 영원히 못 받는 구멍)를 먼저 제거해야 합니다.

### 3) MitigationsBlocked 때문에 재적용이 막혀 있지 않은지 확인한다

이번 CVE의 완화는 과거(CVE-2026-42897)와 동일한 mitigation(M2 계열) 재활성화입니다. CERT-EU는 “과거에 M2.1.0을 차단(MitigationsBlocked)해 둔 조직은 자동으로 복구되지 않을 수 있다”는 취지로 언급했고, 점검 명령 예시로 `Get-ExchangeServer | Format-List Name,MitigationsApplied,MitigationsBlocked`를 제시합니다.[^7]

```powershell
Get-ExchangeServer | Format-List Name,MitigationsApplied,MitigationsBlocked
```

`MitigationsBlocked`에 M2 또는 M2.1.0 같은 값이 남아 있으면, “서비스는 정상인데 규칙이 다시 안 깔리는” 상황을 스스로 만들어 둔 겁니다. 차단이 필요했던 사유(기능 영향)가 있었겠지만, 지금은 공격 진행 중인 zero-day 국면입니다. 차단을 유지할지 여부는 기능 영향과 침해 가능성을 같이 놓고 판단해야 하고, 적어도 “차단 때문에 안 깔린 상태”를 모른 채 방치하는 건 최악입니다.

Microsoft Learn 문서에는 mitigation을 차단하는 방법(`Set-ExchangeServer -MitigationsBlocked @("M2")`)과, 차단을 해제하면 다음 주기/서비스 재시작으로 재적용될 수 있다는 설명이 있습니다.[^8]

### 4) ‘표기’가 아니라 IIS의 outbound rule 존재/활성화로 검증한다

Exchange Team Blog 댓글에서처럼 `MitigationsApplied` 표기가 흔들릴 수 있으니, OWA 가상 디렉터리의 URL Rewrite outbound rule을 직접 확인하는 쪽이 더 안전합니다.[^2]

Microsoft Learn의 rollback 절차에서도 M2 완화가 `IIS:\Sites\Default Web Site\owa` 아래 outboundRules에 걸린 rule/precondition임을 전제로 제거 명령을 제공합니다. 즉, 이 위치에 rule이 있어야 “적용됐다”고 말할 수 있습니다.[^8]

점검은 다음처럼 할 수 있습니다.

```powershell
# OWA(기본 사이트 기준)에 걸린 outbound rule 목록 확인
Get-WebConfiguration -PSPath 'IIS:\Sites\Default Web Site\owa' -Filter 'system.webServer/rewrite/outboundRules/rule' |
  Select-Object name, enabled

# 예상되는 룰 이름(대표): EEMS M2.1 OWA CSP - outbound
# precondition(대표): EEMS M2.1 OWA SPA HTML shell - precondition
```

규칙 이름은 Microsoft Learn rollback 예시에서 `EEMS M2.1 OWA CSP - outbound` 및 `EEMS M2.1 OWA SPA HTML shell - precondition`로 등장합니다.[^8]

여기서 운영팀이 꼭 챙겨야 하는 함정은 두 가지입니다.

* rule이 있어도 `enabled=False`면 무의미합니다.
* rule이 “비슷한 이름”으로 존재하는데 실제 동작이 다르면(과거 수동 수정/중복 적용/부분 롤백) EOMT가 CONFLICT로 판단할 수 있습니다(EOMT 문서에도 “Rule Name Match conflict” 시 롤백 후 재적용을 안내).[^3]

추가로, 실제 응답 헤더에서도 확인해야 합니다. reverse proxy/WAF가 헤더를 덮어쓰거나, 특정 경로만 헤더가 빠지는 구성 실수는 생각보다 자주 나옵니다.

```bash
# (운영자 워크스테이션/점프박스에서) OWA 로그인 페이지 응답 헤더 확인
# 인증이 없어도 logon 페이지는 내려오는 경우가 많아서 확인 용도로 쓸 수 있습니다.
# -k 는 테스트 환경에서 인증서 체인이 완벽하지 않을 때만 사용합니다.

curl -k -I https://mail.example.com/owa/auth/logon.aspx | findstr /i "Content-Security-Policy"
```

결과에 `Content-Security-Policy:` 헤더가 아예 없다면, “MitigationsApplied가 뭐라고 나오든” 현재 OWA는 완화가 빠진 상태로 보는 편이 맞습니다.

### 5) EM Service가 안 되는(또는 신뢰가 안 되는) 서버는 EOMT로 강제 적용/검증한다

Microsoft는 EM Service가 최선이라고 했지만, 현실은 네트워크 분리(air-gapped), 프록시 문제, 빌드 조건 미충족, 서비스 오류 등으로 수동 적용이 필요할 때가 있습니다. 그때 쓰는 것이 EOMT(Exchange On-premises Mitigation Tool)입니다.[^2]

EOMT는 Microsoft CSS-Exchange 리포지터리에서 제공하며, “완화는 임시이며 Exchange security update 설치만이 완전한 보호”라고 명확히 적습니다. 또한 요구사항으로 PowerShell 3+, 관리자 권한, IIS 7.5+, Exchange Server SE, 지원 Windows Server(2019/2022/2025)를 제시합니다.[^3]

Exchange Team Blog(2026-12-07 업데이트 반영)에서는 CVE-2026-145693를 직접 지정해 실행하는 예시를 제공합니다.[^2]

```powershell
# 단일 서버(로컬) 적용
.\EOMT.ps1 -CVE "CVE-2026-145693"

# 조직 내 모든 Exchange 서버(Edge 제외)에 파이프라인으로 적용
Get-ExchangeServer | Where-Object { $_.ServerRole -ne "Edge" } | .\EOMT.ps1 -CVE "CVE-2026-145693"
```

적용 자체보다 운영에서 유용한 건 “상태 점검”입니다. EOMT 문서는 `-ShowMitigationStatus`로 Code Fix(패치 설치 여부)와 Mitigation(룰 존재/활성화 여부)을 같이 보고, rule conflict/disabled 같은 위험 상태를 빨간색으로 띄운다고 설명합니다.[^3]

```powershell
# 변경 없이 상태만 점검
.\EOMT.ps1 -ShowMitigationStatus -CVE "CVE-2026-145693" -SkipDisclaimer
```

이 출력에서 운영팀이 집중해야 하는 문자열은 화려한 색상이 아니라 의미입니다.

* `Mitigation: True` : URL Rewrite 완화가 켜져 있음
* `Mitigation: False — ACTION REQUIRED` : 즉시 조치 필요
* `CONFLICT — rollback then re-apply` / `DISABLED — rollback then re-apply` : “있다고 믿으면 더 위험한” 상태

### 6) **IE / Edge IE mode 트래픽이 남아 있는지 반드시 계량한다**

MSRC와 Exchange Team Blog 모두 “IE 또는 Edge IE mode에서는 CSP 기반 완화가 보호하지 못한다”고 명시합니다.[^1]

운영에서 중요한 건 “우리 조직은 IE 안 쓴다” 같은 선언이 아니라, 실제 트래픽에 IE 계열 User-Agent가 남아 있는지 계량하는 겁니다.

#### IIS 로그로 IE 계열 User-Agent 빠르게 찾기

IIS W3C 로그 경로는 환경마다 다르지만, 일반적으로 `%SystemDrive%\inetpub\logs\LogFiles\W3SVC*` 아래에 있습니다. 아래는 최근 7일 로그에서 `MSIE` 또는 `Trident/`(IE 엔진) 흔적을 찾는 예시입니다.

```powershell
# 최근 7일 IIS 로그에서 IE 계열 UA 흔적 찾기
$since = (Get-Date).AddDays(-7)
$logRoot = "$env:SystemDrive\inetpub\logs\LogFiles"

Get-ChildItem -Path $logRoot -Filter "u_ex*.log" -Recurse |
  Where-Object { $_.LastWriteTime -ge $since } |
  ForEach-Object {
    Select-String -Path $_.FullName -Pattern "MSIE|Trident/" -SimpleMatch:$false
  } |
  Select-Object -First 200
```

여기서 `cs-uri-stem`이 `/owa/` 계열이고, `cs(User-Agent)`에 `Trident/7.0` 같은 문자열이 보이면 “완화를 적용했다”와 무관하게 취약 경로가 남아 있다고 봐야 합니다.

#### HttpProxy OWA 로그도 같이 본다

Exchange 쪽 로그는 HttpProxy 로그가 더 해석하기 쉬운 경우가 많습니다. Microsoft의 ExchangeLogCollector 문서는 OWA 관련 로그 위치로 `V15\Logging\HttpProxy\Owa`, `Logging\HttpProxy\OwaCalendar`, `V15\Logging\OWA` 등을 명시합니다.[^9]

또한 Microsoft Support 문서 예시에서도 `C:\Program Files\Microsoft\Exchange Server\V15\Logging\HttpProxy\Owa` 경로가 직접 등장합니다.[^10]

IE/IE mode를 완전히 제거하지 못하면, 최소한 OWA 접근 정책(프록시/WAF/리버스 프록시에서 UA 기반 차단, 또는 Enterprise Mode Site List에서 OWA 도메인 제거 등)을 통해 “그 브라우저로는 OWA를 못 열게” 만들어야 합니다. 이건 보안 통제라기보다, CSP라는 기술적 전제조건을 현실 트래픽에 맞추는 운영 작업입니다.

### 7) EMS 적용 여부를 ‘이벤트/로그’로 남기고, 탐지 포인트를 정한다

패치가 없는 구간에서는 “우리가 뭘 했는지”가 곧 증적이고, 사고 분석의 출발점입니다. EM Service는 Windows Application Event Log에 기록을 남기고, 별도의 MitigationService 로그 파일도 남긴다고 문서화돼 있습니다.[^6]

#### EM Service 로그 파일

```powershell
# EM Service 자체 로그 파일 위치(기본)
$mitLog = Join-Path $env:ExchangeInstallPath "V15\Logging\MitigationService"
Get-ChildItem $mitLog | Sort-Object LastWriteTime -Descending | Select-Object -First 20
```

여기서는 “M2가 언제 적용/롤백됐는지”, “정의 파일 fetch/parse 실패가 있었는지”가 핵심입니다.

#### OWA/HttpProxy 로그

공격 자체가 “메일 내용 기반 XSS”라서 서버 로그에 깔끔한 단일 IoC가 남는다고 기대하면 곤란합니다. 대신, 아래 같은 “후속 행동”을 탐지 포인트로 잡는 쪽이 현실적입니다.

* 특정 사용자/특정 IP에서 OWA 관련 endpoint 호출이 급증
* 정상 브라우저 UA/정상 지리 위치와 다른 패턴
* 단기간에 대량의 “메일 보내기” 동작(조직에 따라 SMTP/Transport 로그나 Message Tracking으로 상관분석)

로그 위치 자체는 ExchangeLogCollector 문서에 정리된 경로가 기준이 됩니다(예: `V15\Logging\HttpProxy\Owa*`).[^9]

### 8) mitigation 적용 후 기능 영향(known issues)을 운영 체계에 반영한다

Microsoft가 공식적으로 밝힌 Known issues는 다음과 같습니다.

* OWA Print Calendar 동작 불가
* Inline images가 OWA reading pane에서 안 보일 수 있음
* OWACalendar.Proxy healthset unhealthy로 경고/알림 유발
* published calendars가 error 500으로 실패할 수 있음

이는 Exchange Team Blog에 CVE-2026-145693 mitigation 적용 후 증상으로 명시돼 있습니다.[^2]

운영에서 이걸 가볍게 보면 안 되는 이유는 두 가지입니다.

1) 헬프데스크 티켓 폭증 포인트가 됩니다. 사용자 영향이 아니라 운영 마비가 먼저 옵니다.
2) 모니터링 경고가 “진짜 장애”를 가릴 수 있습니다. 특히 OWACalendar.Proxy healthset 경고를 기존과 동일한 severity로 유지하면, 보안 대응 중에 불필요한 장애 대응을 병렬로 하게 됩니다.

내 경우 이런 유형의 emergency mitigation이 걸리면, 모니터링 룰에 “해당 mitigation이 적용된 서버에서만 발생하는 알려진 경고는 suppression(조건부 억제)한다”를 같이 넣습니다. 보안 완화가 걸린 상태 자체가 평시가 아니기 때문에, 평시 관측치를 그대로 유지하면 운영자가 알람에 무뎌지고 결국 더 큰 사고를 부릅니다.

### 9) 롤백/차단은 ‘순서’를 지킨다(특히 재적용 방지)

기능 영향 때문에 M2를 롤백해야 하는 상황이 생길 수 있습니다. 다만 롤백은 항상 “재적용 방지(차단) → 롤백” 순서로 움직여야 합니다. 그렇지 않으면 한 시간 단위 주기에서 다시 깔리거나(혹은 재적용/중복 적용이 엉키거나) 운영자가 원인을 놓칩니다.

Microsoft Learn은 M2 완화 롤백을 위한 예시 명령을 제공하며, 먼저 `web.config` 백업을 만든 뒤 IIS 구성에서 outbound rule과 precondition을 제거하는 절차를 보여줍니다.[^8]

```powershell
# (주의) 완화가 더 이상 필요 없다고 확신할 때만 고려해야 하는 롤백 예시입니다.
# 실제 롤백 전에는 MitigationsBlocked로 재적용 방지를 먼저 걸어야 합니다.

Copy-Item -Path "$env:ExchangeInstallPath\FrontEnd\HttpProxy\owa\web.config" `
  -Destination "$env:ExchangeInstallPath\FrontEnd\HttpProxy\owa\web.config.$((Get-Date).ToString('yyyyMMdd-HHmmss')).bak"

Remove-WebConfigurationProperty -PSPath "IIS:\Sites\Default Web Site\owa" `
  -Filter "system.webServer/rewrite/outboundRules" -Name "." -AtElement @{name="EEMS M2.1 OWA CSP - outbound"}

Remove-WebConfigurationProperty -PSPath "IIS:\Sites\Default Web Site\owa" `
  -Filter "system.webServer/rewrite/outboundRules/preConditions" -Name "." -AtElement @{name="EEMS M2.1 OWA SPA HTML shell - precondition"}
```

현재 국면(패치 미공개 + exploitation detected)에서는 “기능이 불편해서 롤백”은 보안 리스크를 직접 키우는 선택이 됩니다. 롤백이 불가피했다면, OWA를 외부에서 차단하거나 접근 범위를 극도로 줄이는 보상 통제가 같이 있어야 일관성이 생깁니다.

### 10) 결론: 지금은 ‘적용 유무’가 아니라 ‘적용을 증명하는 체계’가 차이를 만든다

CVE-2026-145693는 XSS 자체보다 “패치 없이 완화만 배포”라는 운영 조건이 더 위험합니다. EM Service가 자동으로 해준다 해도 빌드 조건(특히 2026년 6월 업데이트 전후), MitigationsBlocked 잔재, MitigationsApplied 표기 혼선 같은 운영 변수가 겹치면 실제로는 비어 있는 서버가 생깁니다. 여기에 IE/IE mode 예외까지 얹히면 “완화했다고 생각했는데 뚫리는” 전형적인 사고 형태가 됩니다. 결국 운영팀이 해야 할 일은 URL Rewrite rule과 CSP 헤더를 직접 검증하고, EM Service 이벤트/로그로 적용을 증명하며, IE mode 트래픽을 수치로 제거하는 쪽으로 정리됩니다.

## 참고 자료

- [Microsoft Security Response Center advisory: CVE-2026-145693](https://msrc.microsoft.com/update-guide/en-US/advisory/CVE-2026-145693)
- [Exchange Team Blog: Addressing the Exchange Server December 2026 vulnerability CVE-2026-145693](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588)
- [Microsoft Learn: Exchange Emergency Mitigation Service (Exchange EM Service)](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-emergency-mitigation-service?view=exchserver-2019)
- [Microsoft CSS-Exchange: Exchange On-premises Mitigation Tool (EOMT)](https://microsoft.github.io/CSS-Exchange/Security/EOMT/)
- [Microsoft Learn: Exchange Server build numbers and release dates](https://learn.microsoft.com/en-us/exchange/new-features/build-numbers-and-release-dates)
- [Microsoft Support: Exchange mitigation and flighting services fail because of an "unknown issuer" error](https://support.microsoft.com/en-au/servicing/exchange/server/hotfix/2026/exchange-mitigation-and-flighting-services-fail-because-of-an-unknown-issuer-error)
- [CERT-EU Security Advisory 2026-023: Critical Zero-Day Vulnerability in Microsoft Exchange Server](https://cert.europa.eu/publications/security-advisories/2026-023/)
- [CERT-EU Security Advisory 2026-023 PDF](https://cert.europa.eu/publications/security-advisories/2026-023/pdf)
- [Microsoft CSS-Exchange: ExchangeLogCollector (로그 위치 참고)](https://microsoft.github.io/CSS-Exchange/Diagnostics/ExchangeLogCollector/)

[^1]: <https://msrc.microsoft.com/update-guide/en-US/advisory/CVE-2026-145693>
[^2]: <https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588>
[^3]: <https://microsoft.github.io/CSS-Exchange/Security/EOMT/>
[^4]: <https://support.microsoft.com/en-au/servicing/exchange/server/hotfix/2026/exchange-mitigation-and-flighting-services-fail-because-of-an-unknown-issuer-error>
[^5]: <https://learn.microsoft.com/en-us/exchange/new-features/build-numbers-and-release-dates>
[^6]: <https://learn.microsoft.com/exchange/exchange-emergency-mitigation-service>
[^7]: <https://www.cert.europa.eu/publications/security-advisories/2026-023/pdf#page=2>
[^8]: <https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-emergency-mitigation-service?view=exchserver-2019>
[^9]: <https://microsoft.github.io/CSS-Exchange/Diagnostics/ExchangeLogCollector/>
[^10]: <https://support.microsoft.com/en-us/servicing/exchange/troubleshooting/users-cannot-access-mailboxes-in-owa-or-eas-when-mailbox-database-is-removed>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
