---
title: "IIS 긴급 패치와 접근제어 계약: CVE-2026-105519 런북"
description: "CVE-2026-105519은 패치 적용만으로 끝나지 않습니다. Forms auth와 web.config 접근 제한을 쓰는 앱을 찾아 WAF→패치→헌팅을 한 런북으로 묶어야 합니다."
date: 2026-12-11 20:56:35 +0900
categories: ["News", "Security"]
tags: ["iis", "cve-2026-105519", "aspnet-forms-auth", "waf-runbook", "config-scanning", "post-exploitation-hunting"]
render_with_liquid: false
---

## 사건 요약: 12월 10일 OOB, 같은 날 KEV, 마감 12월 13일

2026년 12월 10일(미국 시간) Microsoft는 IIS에 대한 out-of-band(OOB) 보안 업데이트를 공개했고, CVE-2026-105519을 Critical로 평가하며 active exploitation을 인지하고 있다고 명시했습니다. 문제의 핵심은 unauthenticated attacker가 “certain application access restrictions”를 우회할 수 있다는 점이고, 앱 구성에 따라 정보 노출부터 protected functionality 접근, DoS, 그리고 RCE까지 이어질 수 있다고 정리했습니다. 패치 우선순위를 “Internet-facing IIS”부터 재정렬하라는 가이던스도 같이 붙었습니다. [MSRC 고객 가이던스](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519).[^1]

같은 날 CISA KEV에도 CVE-2026-105519이 추가됐고, due date는 2026-12-13으로 찍혔습니다. KEV 엔트리에는 “IIS improper resolution of path equivalence”로 분류되며, 성공 조건으로 “ASP.NET Forms authentication + configuration-based access restrictions on a protected endpoint” 조합이 명확히 들어갑니다. 이건 단순히 IIS 서버를 패치하라는 얘기가 아니라, “어떤 앱이 위험군인가”를 구성 기반으로 분류하라는 의미로 읽어야 합니다. [CISA KEV JSON 엔트리](https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json).[^2]

Windows Server 2025 기준으로는 KB5143580이 2026-12-10 OOB 누적 업데이트로 배포됐고, 개선 항목에 IIS 보안 수정으로 CVE-2026-105519이 명시됩니다. 이 업데이트는 누적(cumulative)이며, 2026-12-08 Patch Tuesday의 이전 내용도 포함한다고 설명합니다. [KB5143580](https://support.microsoft.com/en-au/servicing/os/windows-server/2026/12/kb5143580-windows-server-2025-security-update).[^3]

KEV 마감이 2026-12-13이라는 말은 연방 기관 SLA에 가깝지만, 내 경험상 민간도 이 템포를 벗어나면 인터넷 노출 자산은 바로 “사후수습 모드”로 넘어갑니다. 이 사건은 “패치를 언제 하느냐”를 묻는 게 아니라, WAF 룰과 탐지 룰로 시간을 벌면서도 실제 위험군 앱을 찾아서 패치를 강제하고, 동시에 이미 뚫렸을 가능성을 기준선으로 두고 포스트 익스플로잇 헌팅까지 이어가는 운영 사건입니다.

## CVE-2026-105519을 ‘웹앱 접근제어 계약’으로 보는 이유

이 취약점은 “IIS가 대신 이행해주던 접근제어 계약이 깨진 사건”으로 보는 게 운영에 도움이 됩니다. 여기서 계약(contract)은 법적 계약이 아니라, 운영팀과 개발팀이 web.config와 배포 규칙으로 합의한 보안 경계를 말합니다.

많은 classic ASP.NET(.NET Framework) 앱은 보안 경계를 코드로만 구현하지 않습니다. 보통 다음 조합으로 “경계”를 만듭니다.

- authentication: `<authentication mode="Forms">` 로 로그인 세션을 만들고
- authorization: `<authorization><deny users="?" /></authorization>` 같은 규칙으로 익명 접근을 막거나
- `<location path="...">` 로 특정 폴더/엔드포인트만 더 빡세게 잠그고
- (필요하면) cookieless 토큰이나 URL Rewrite와 섞어서 레거시 클라이언트를 맞춥니다.

이런 접근 제한은 개발자가 매 요청에서 직접 `if (!User.Identity.IsAuthenticated)` 같은 체크를 넣어서 이행하는 게 아니라, IIS/ASP.NET 런타임이 URL path를 해석하고 그 결과에 따라 “이 요청은 보호 대상인지”를 판단해서 대신 집행해주는 모델입니다.

CVE-2026-105519은 바로 이 지점—path equivalence의 해석—에서 틈이 생겨, “보호 대상 endpoint인데도 보호가 안 걸리는 형태로 도달”할 수 있다는 의미로 읽힙니다. MSRC 고객 가이던스는 “unauthenticated attacker가 application access restrictions를 bypass”할 수 있다고 표현합니다. [MSRC 고객 가이던스](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519).[^1]

KEV 엔트리도 같은 프레임으로 설명합니다. “Improper resolution of path equivalence”이고, 성공 조건으로 Forms auth와 config 기반 접근 제한 조합을 명시합니다. [CISA KEV JSON 엔트리](https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json).[^2]

이 관점이 중요한 이유는 간단합니다.

- 패치 배포 대상은 “IIS 서버”지만,
- 진짜 위험도(impact)와 우선순위는 “IIS 위에서 어떤 계약으로 접근 제어를 구현한 앱이 올라가 있느냐”에 의해 갈립니다.

같은 Windows Server 2025 + IIS라도,
- 정적 컨텐츠만 서빙하는 서버
- reverse proxy로만 쓰는 서버
- Windows Auth만 쓰는 내부 인트라넷
- Forms auth + `<authorization>`로 admin 폴더 잠그는 인터넷 노출 레거시 앱

이 넷은 패치의 급함이 다릅니다. 그래서 이번 사건은 구성 스캐닝(configuration scanning) 기반으로 앱을 분류하고, 런북을 그 분류 단위로 굴리는 게 맞습니다.

## 영향을 받는 ‘위험군 앱’ 정의: Forms auth + config 접근 제한

KEV가 요구 조건을 써 줬기 때문에, 런북의 첫 줄은 “위험군 앱 정의”여야 합니다.

캐나다 Cyber Centre 경보는 성공 조건을 더 구체적으로 씁니다. “Successful exploitation requires an affected application to use ASP.NET Forms authentication and configuration-based access restrictions on a protected endpoint.” [캐나다 Cyber Centre Alert(AL26-031)](https://www.cyber.gc.ca/en/alerts-advisories/al26-031-vulnerability-impacting-microsoft-internet-information-services-iis-cve-2026-105519).[^4]

운영 관점에서 이 문장을 그대로 정책으로 바꾸면 다음과 같습니다.

- Forms auth 사용: `web.config`(또는 상위 `web.config`)에 `<authentication mode="Forms">`가 존재
- config 기반 접근 제한: `<authorization>`의 deny/allow 조합이 존재하거나, `<location>`에 authorization이 붙어 특정 path를 잠금
- protected endpoint: 실제로 외부에서 접근 가능한 URL 중 “익명 접근이 막혀 있어야 하는” URL이 존재

이 조건을 만족하는 앱은 “계약형 접근제어”를 IIS/ASP.NET 런타임에 위임한 앱이고, 이번 취약점은 그 위임이 깨질 수 있는 종류입니다.

여기서 흔히 생기는 착각이 하나 있습니다.

- “우리 앱은 Forms auth를 쓰지만, 접근 제한은 코드에서만 한다”

이 경우는 이번 KEV 설명대로면 위험군 정의에서 벗어날 수 있습니다. 다만 현장에서는 대개 둘이 섞여 있습니다.

- 전체는 `<deny users="?" />`로 잠그고
- login 페이지만 `<location path="login.aspx">`로 예외를 열어주고
- admin 폴더는 `<location path="Admin">`로 role 기반 allow를 걸고
- 일부 API는 익명 허용

이런 혼합은 오히려 일반적입니다. 그리고 혼합형일수록 URL path 정규화에 의존하는 면적이 넓어서, 분류 시 “어디서 접근 제한이 걸리느냐”를 정확히 읽어야 합니다.

## 구성 스캐닝으로 탐지/분류하기: web.config를 자산 인벤토리로 만들기

이 단계의 목표는 “IIS 서버 목록”이 아니라 “IIS 앱 목록 + 위험군 분류 + 우선순위”입니다.

- 서버 단위: 어느 OS/빌드/KB가 필요한가
- 사이트/앱 단위: Forms auth + authorization 조합이 존재하는가
- 엔드포인트 단위: 어느 path가 보호 계약의 대상인가(`location path`, 폴더 web.config)

여기서 중요한 전제가 하나 있습니다.

- MSRC 가이던스/KEV는 “구성에 따라 영향이 달라진다”고 말합니다.

그럼 런북은 구성(=web.config)을 읽어야 합니다. 로그만 보면 이미 늦고, 취약점 스캐너만으로는 “Forms auth + config 접근 제한”이라는 앱 수준 조건을 제대로 뽑기 어렵습니다.

### 분류 기준(내가 쓰는 최소 스키마)

분류는 너무 세분화하면 운영이 안 돌아갑니다. 이번 사건에서는 최소한 아래 정도면 런북이 돌아갑니다.

- Tier-0
  - Internet-facing
  - Forms auth 사용
  - `<authorization>` 또는 `<location>`으로 보호 endpoint 존재
  - admin 기능/민감 데이터 존재
- Tier-1
  - Internet-facing
  - Forms auth 사용
  - 접근 제한이 있지만 민감도 낮음(정보 노출 정도)
- Tier-2
  - Internal-only
  - Forms auth + 접근 제한
- Tier-3
  - Forms auth 미사용 또는 config 접근 제한 미사용

Internet-facing 판별은 네트워크 자산 인벤토리/로드밸런서/공인 DNS 기준으로 따로 붙여야 하고, 여기서는 “앱이 어떤 계약으로 접근 제한을 구현하는지”만 파악합니다.

### 스캐닝 구현 1: IIS 메타데이터로 앱 루트 찾기

IIS가 실제로 어디에 배포했는지부터 알아야 합니다. 배포 폴더를 하드코딩해서 `C:\inetpub\wwwroot`만 뒤지면 놓치는 앱이 항상 생깁니다.

PowerShell에서 WebAdministration 모듈로 사이트/앱의 physicalPath를 뽑고, 각 루트에서 `web.config`를 파싱하는 방식이 현실적입니다.

아래 스크립트는 “서버 한 대에서 실행”을 기준으로 작성했습니다. 운영에서는 WinRM/PSRemoting으로 서버 리스트에 대해 원격 실행하고 결과 JSON만 중앙으로 모읍니다.

```powershell
# requires: IIS + WebAdministration module
Import-Module WebAdministration

function Get-WebConfigFindings {
  param(
    [Parameter(Mandatory=$true)][string]$RootPath
  )

  $result = [ordered]@{
    rootPath = $RootPath
    findings = @()
  }

  if (-not (Test-Path $RootPath)) {
    return $result
  }

  # root web.config + 하위 폴더 web.config 모두 스캔
  $configs = @()
  $rootConfig = Join-Path $RootPath "web.config"
  if (Test-Path $rootConfig) { $configs += $rootConfig }

  $configs += Get-ChildItem -Path $RootPath -Filter "web.config" -Recurse -File -ErrorAction SilentlyContinue |
             Select-Object -ExpandProperty FullName

  $configs = $configs | Select-Object -Unique

  foreach ($cfg in $configs) {
    try {
      [xml]$xml = Get-Content -Path $cfg -Raw -Encoding UTF8

      $authMode = $null
      $authNode = $xml.configuration.'system.web'.authentication
      if ($authNode -and $authNode.mode) {
        $authMode = [string]$authNode.mode
      }

      $hasAuthorization = $false
      $authzNode = $xml.configuration.'system.web'.authorization
      if ($authzNode) {
        # allow/deny 규칙이 하나라도 있으면 true
        if ($authzNode.allow -or $authzNode.deny) { $hasAuthorization = $true }
      }

      # <location> 기반 제한도 흔해서 같이 본다
      $locationProtected = @()
      $locations = $xml.configuration.location
      if ($locations) {
        foreach ($loc in @($locations)) {
          $path = $loc.path
          $locAuthz = $loc.'system.web'.authorization
          if ($locAuthz -and ($locAuthz.allow -or $locAuthz.deny)) {
            $locationProtected += [string]$path
          }
        }
      }

      # Forms auth + (authorization 존재 또는 location 보호 존재)면 위험군 후보
      $isForms = ($authMode -eq "Forms")
      $isContracted = ($hasAuthorization -or ($locationProtected.Count -gt 0))

      $result.findings += [ordered]@{
        configPath = $cfg
        authenticationMode = $authMode
        hasAuthorizationSection = $hasAuthorization
        protectedLocations = $locationProtected
        formsAuthPlusConfigAccessControl = ($isForms -and $isContracted)
      }
    }
    catch {
      $result.findings += [ordered]@{
        configPath = $cfg
        error = $_.Exception.Message
      }
    }
  }

  return $result
}

$apps = @()

# Sites
$sites = Get-Website
foreach ($s in $sites) {
  $apps += [ordered]@{
    kind = "site"
    name = $s.Name
    state = $s.State.ToString()
    physicalPath = $s.physicalPath
    scan = (Get-WebConfigFindings -RootPath $s.physicalPath)
  }
}

# Applications (virtual apps)
foreach ($s in $sites) {
  $siteName = $s.Name
  $webApps = Get-WebApplication -Site $siteName -ErrorAction SilentlyContinue
  foreach ($a in $webApps) {
    $apps += [ordered]@{
      kind = "application"
      site = $siteName
      path = $a.Path
      physicalPath = $a.PhysicalPath
      scan = (Get-WebConfigFindings -RootPath $a.PhysicalPath)
    }
  }
}

$apps | ConvertTo-Json -Depth 10
```

이 스크립트는 다음을 합니다.

- IIS가 알고 있는 배포 루트(physicalPath)를 기준으로 스캔 범위를 정합니다.
- 루트 `web.config` 뿐 아니라 하위 폴더의 `web.config`도 전부 읽습니다.
- `<authentication mode="Forms">` 여부
- `<authorization>`의 allow/deny 규칙 존재 여부
- `<location path="...">` 아래 authorization 존재 여부

그리고 최종적으로 `formsAuthPlusConfigAccessControl` 플래그를 만들어 위험군 후보를 표시합니다.

이 플래그가 true인 앱이 “KEV가 말한 성공 조건”에 걸릴 가능성이 가장 높습니다. KEV/공식 경보가 이 조건을 직접 언급하기 때문에, 분류에 이것보다 더 중요한 신호는 많지 않습니다. [CISA KEV JSON 엔트리](https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json).[^2]

### 스캐닝 구현 2: “어느 URL이 보호 대상인가”를 역으로 추출하기

`<authorization>`은 두 가지 스타일이 있습니다.

1) 앱 전체 잠금

```xml
<system.web>
  <authorization>
    <deny users="?" />
  </authorization>
</system.web>
```

2) location/폴더 단위 잠금

```xml
<location path="Admin">
  <system.web>
    <authorization>
      <deny users="?" />
    </authorization>
  </system.web>
</location>
```

Microsoft Learn 문서들도 같은 패턴을 안내합니다. Forms auth를 쓰는 ASP.NET 앱에서 `<authorization>`로 익명 사용자를 막는 방법과, `<location>`으로 특정 폴더/리소스를 별도 정책으로 잠그는 방법이 공식적으로 소개돼 있습니다. [Forms 기반 인증 가이드](https://learn.microsoft.com/en-us/troubleshoot/developer/webapps/aspnet/development/forms-based-authentication), [Web.config로 접근 제한하기](https://learn.microsoft.com/en-us/troubleshoot/developer/webapps/aspnet/configuration/restrict-users-access-web-resource), [authorization에 location 적용](https://learn.microsoft.com/en-us/troubleshoot/developer/webapps/aspnet/www-authentication-authorization/authorization-permissions).[^5]

운영 런북에서 중요한 건, “이 앱은 보호 URL이 있다/없다”를 넘어서 “보호 URL 리스트”를 뽑아 WAF 룰/탐지 룰/테스트 케이스로 연결하는 것입니다.

- 앱 전체 잠금이면 보호 URL은 사실상 전부입니다.
- location/폴더 잠금이면 `location path`가 보호 계약의 핵심 목록입니다.

위 스크립트에서 `protectedLocations`를 리스트로 저장한 이유가 여기 있습니다. 이 리스트를 기반으로 다음 단계(탐지/차단, 패치 후 회귀 테스트, 포스트 익스플로잇 헌팅 범위)를 좁힙니다.

## WAF/탐지 룰: ‘계약 위반’ 시도를 HTTP 레벨에서 걸기

MSRC는 패치를 대체할 수 있는 완화책은 아니라고 선을 긋지만, 패치가 완료되기 전까지 시간을 벌기 위한 perimeter control로 Azure Front Door WAF를 언급합니다. [MSRC 고객 가이던스](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519).[^1]

Microsoft의 Azure Network Security Blog 글은 더 직접적으로 “탐지/차단을 위한 custom rule” JSON을 제공합니다. 여기서 중요한 건, Microsoft가 exploit pattern을 전부 공개하지 않아도 “최소한 이것들은 위험하다”는 형태를 룰로 내려줬다는 점입니다.

### Azure WAF: managed rules + custom rule 조합

TechCommunity 글은 다음 두 가지를 같이 하라고 씁니다.

- 기존 WAF managed rules 930100, 930110 활성화
- CVE-2026-105519용 custom rule 추가

그리고 custom rule은 `RequestUri`에 정규식을 걸고, `UrlDecode`, `Lowercase` 변환을 적용한 뒤 block 합니다. [Azure WAF 완화 가이드](https://techcommunity.microsoft.com/blog/azurenetworksecurityblog/addressing-cve-2026-105519-upgrade-guidance-and-azure-waf-mitigations/4581166).[^6]

문서에 나온 Azure Front Door용 룰은 아래 형태입니다(원문 JSON을 그대로 유지합니다).

```json
{
  "name": "CVE2026105519",
  "priority": 10,
  "enabledState": "Enabled",
  "ruleType": "MatchRule",
  "action": "Block",
  "rateLimitThreshold": 0,
  "rateLimitDurationInMinutes": 1,
  "matchConditions": [
    {
      "matchVariable": "RequestUri",
      "operator": "RegEx",
      "negateCondition": false,
      "matchValue": [
        "^[^?]*[/\\\\][(][a-z][(][^?]*[/\\\\][.][.][?]"
      ],
      "transforms": [
        "UrlDecode",
        "Lowercase"
      ]
    }
  ]
}
```

여기서 운영자가 읽어야 하는 포인트는 정규식 문자열 자체보다 “무슨 클래스의 우회가 문제인가”입니다.

- URL decode를 한 번 더 먹여서 매칭한다는 건, 인코딩/디코딩 레이어 차이를 악용하는 류의 공격을 전제로 한다는 뜻입니다.
- `[/\\]` 를 같이 보는 건 slash/backslash path equivalence를 건드립니다.
- `[(][a-z][(]` 는 cookieless 토큰 스타일(`(S(...))` 같은) 변형을 떠올리게 하는 부분입니다.
- `[/\\][.][.][?]` 는 `..`(상위 디렉터리) 계열의 path traversal 성격을 나타냅니다.

이 네 가지가 결합돼 있다는 사실만으로도, 이번 사건을 “URL path 정규화/동등성 판단의 균열”로 보는 게 자연스럽습니다.

### WAF 룰은 ‘전체 인터넷’이 아니라 ‘위험군 앱의 보호 URL’에 걸어야 한다

WAF를 아무 데나 걸면 false positive로 바로 꺼집니다. 그래서 앞 단계에서 뽑은 `protectedLocations`가 의미가 있습니다.

- 위험군 앱(Forms auth + config 접근 제한)이 아닌 곳에는 룰을 얇게 하거나 로그 모드로만 둡니다.
- 위험군 앱 중에서도 보호 URL(예: `/Admin`, `/BackOffice`, `/Reports`) 트래픽에 룰 우선순위를 높입니다.

Azure Front Door WAF 커스텀 룰 자체는 “어떤 match variable과 operator를 쓸 수 있는지”, “priority가 충돌하면 어떻게 되는지”가 문서로 정리돼 있습니다. 운영 환경에서는 룰을 코드로 배포할 때 이 부분이 사고 포인트가 됩니다. [Azure Front Door WAF custom rules 문서](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-custom-rules).[^7]

내 경우는 다음 순서로 합니다.

1) WAF policy에 룰을 넣되 action은 처음엔 `Log`
2) 30분~2시간 정도 로그를 봐서 정상 트래픽이 매칭되는지 확인
3) 보호 URL의 정상 호출 패턴(특히 legacy client)을 확인
4) 그 다음에 `Block`으로 올립니다

다만 이번 건은 KEV due date가 2026-12-13이라 시간이 없습니다. 그래서 Tier-0(인터넷 노출 + 민감 앱)에서는 처음부터 `Block`으로 가고, false positive가 확인되면 예외(exclusion)가 아니라 룰을 보호 URL 범위로 더 좁히는 방식이 낫습니다.

### 탐지 룰(로그 관점): path equivalence 시도 자체를 IOC처럼 다루기

캐나다 Cyber Centre는 “unusual encoded characters in URL paths”를 모니터링하라고 제안합니다. [캐나다 Cyber Centre Alert(AL26-031)](https://www.cyber.gc.ca/en/alerts-advisories/al26-031-vulnerability-impacting-microsoft-internet-information-services-iis-cve-2026-105519).[^4]

이 문장은 매우 운영적입니다.

- 취약점 디테일을 몰라도
- exploit 코드가 공개되지 않아도

정상 트래픽에서 보기 어려운 “인코딩된 경로/구분자/상위 디렉터리 조합”을 계약 위반 시도 신호로 볼 수 있습니다.

IIS 로그에서 최소한 다음 필드를 수집해야 합니다.

- `cs-uri-stem`, `cs-uri-query`
- `cs(User-Agent)`, `c-ip`, `cs(Referer)`
- 상태코드 `sc-status`, `sc-substatus`, `sc-win32-status`

그리고 탐지 키워드는 과하게 복잡하게 만들 필요가 없습니다.

- `%2f`, `%5c` (slash/backslash 인코딩)
- `%2e%2e` 또는 `..` (상위 디렉터리)
- `(`, `)` 가 path에 포함되는 경우(특히 UrlDecode 이후)

WAF의 정규식이 이미 방향을 제시했기 때문에, 최소한 그 룰에 매칭되는 요청은 모두 “계약 위반 시도”로 보고 보관(retention)과 상관 분석을 우선해야 합니다.

## 패치 런북: WAF→패치→재기동→검증을 끊기지 않게 연결하기

MSRC는 OOB 릴리스 이유를 “publicly disclosed + actively exploited”로 설명하고, 고객에게는 (1) 노출 시스템 우선 패치 (2) Windows와 .NET Framework 모두 최신 (3) required restart 완료 (4) 배포 검증 순서로 적었습니다. [MSRC 고객 가이던스](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519).[^1]

Windows Server 2025 기준 KB5143580 문서에도 CVE-2026-105519이 IIS에서 access restriction bypass를 허용할 수 있다고 적습니다. 또한 이 OOB 업데이트가 누적 업데이트이며 12월 8일 업데이트 내용을 포함한다는 점을 명시합니다. [KB5143580](https://support.microsoft.com/en-au/servicing/os/windows-server/2026/12/kb5143580-windows-server-2025-security-update).[^3]

Windows Server 2022도 동일한 성격의 OOB 누적 업데이트(KB5143584)로 배포됐고, .NET Framework의 다른 취약점(CVE-2026-142748)과는 별개라 둘 다 설치하라고 문서에 분리해서 씁니다. “.NET만 패치하면 되겠지”가 통하지 않는다는 점이 문서에 박혀 있습니다. [KB5143584](https://support.microsoft.com/en-us/servicing/os/windows-server/2026/12/kb5143584-windows-server-2022-security-update).[^8]

### 런북 단계 0: 대상 확정(서버)과 위험군 확정(앱)을 동시에 굴리기

이 사건에서 흔히 망하는 패턴은 “서버 패치 대상 리스트부터 만들자”입니다.

- 서버 패치 대상은 CMDB/WSUS/SCCM/Intune에서 금방 뽑힙니다.
- 하지만 KEV 성공 조건은 앱 구성입니다.

그래서 실제로는 두 트랙을 병렬로 굴려야 합니다.

- Track A(서버): OS 버전/KB 매핑, 배포, 재기동, 설치 검증
- Track B(앱): Forms auth + authorization 조합을 쓰는 앱 목록/보호 URL 목록/인터넷 노출 여부

Track B가 늦어지면 Tier-0를 놓칩니다. Track A가 늦어지면 WAF로 버티다가 변종에 당합니다.

내가 예전에 GitLab KEV 사건에서 “외부 노출 인스턴스 런북”을 따로 잡았던 이유도 결국 같은 구조입니다. 자산은 서버가 아니라 서비스이기 때문입니다. [GitLab CVE-2026-85706 야생 악용: 외부 노출 인스턴스 운영 런북](https://daewooki.github.io/posts/gitlab-cve-2026-85706-ops-runbook/).

### 런북 단계 1: 즉시 가능한 완화책을 먼저 올리기

패치 배포가 오늘(2026-12-11 KST)에 끝나지 않는 조직이 많습니다. 이때 “아무것도 안 하고 패치만 기다리는 시간”이 제일 위험합니다.

- Azure Front Door를 이미 쓰고 있다면, MSRC가 직접 링크한 WAF 가이드를 따라 custom rule을 우선 적용합니다. [MSRC 고객 가이던스](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519), [Azure WAF 완화 가이드](https://techcommunity.microsoft.com/blog/azurenetworksecurityblog/addressing-cve-2026-105519-upgrade-guidance-and-azure-waf-mitigations/4581166).[^1]
- Azure Front Door가 없다면, “이 룰이 무엇을 겨냥하는지”를 참고해 타 WAF/프록시에도 유사 룰을 넣습니다. 이때는 완벽한 차단이 목적이 아니라, exploit 성공률을 떨어뜨려 패치 창을 버는 게 목적입니다.

### 런북 단계 2: OOB 패치 배포(서버) + 재기동을 ‘한 단위’로 취급하기

누적 업데이트는 “설치됨”과 “효력 발생” 사이에 재기동이 끼어 있습니다. MSRC도 required restarts를 강조합니다. [MSRC 고객 가이던스](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519).[^1]

운영 절차에서는 다음을 하나의 원자적 작업으로 묶는 게 좋습니다.

- 배포 승인
- 설치
- 재기동
- 서비스 warm-up
- 기능 검증(로그인/보호 URL)

이걸 쪼개면 “설치만 하고 재기동을 주말로 미루는” 사고가 거의 항상 나옵니다.

### 런북 단계 3: 검증은 ‘KB 설치 여부’가 아니라 ‘보호 URL 회귀 테스트’로 끝내기

이번 사건은 접근 제한 우회가 핵심이기 때문에, 패치 검증은 두 층으로 해야 합니다.

1) 서버 층
- KB 설치 확인
- 재기동 완료 확인

2) 앱 층
- Forms auth 로그인 페이지 정상 동작
- 보호 URL이 익명에서 차단되는지
- role 기반 location 정책이 유지되는지

앱 층 검증은 구성 스캐닝 때 뽑은 `protectedLocations` 목록을 그대로 테스트 케이스로 씁니다.

- 익명 요청 → 302(loginUrl) 또는 401/403 등 예상된 동작
- 인증 후 요청 → 200

여기서 중요한 건 “패치가 접근 제한을 깨지 않았는가”가 아니라 “원래의 계약이 여전히 이행되는가”입니다. 계약 기반 접근제어의 장점은 이렇게 테스트 케이스로 떨어진다는 점이고, 단점은 취약점이 계약 자체를 우회할 수 있다는 점입니다.

## 머신키(machineKey): 패치 후에도 남는 ‘지속성’ 리스크를 런북에 포함하기

MSRC 고객 가이던스는 별도 섹션으로 “침해가 의심되면 classic ASP.NET(.NET Framework) 서버에서 ASP.NET machine keys 노출 여부를 조사하고, 노출됐으면 rotate 하라”고 적습니다. 그리고 공격자가 stolen machine keys로 패치 이후에도 접근을 유지할 수 있다고 못 박습니다. [MSRC 고객 가이던스](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519).[^1]

이건 런북 설계에서 의미가 큽니다.

- “패치 완료”가 사건 종료 조건이 아니라
- “패치 완료 + 키/세션/토큰 신뢰경계 재설정”이 종료 조건이 됩니다.

특히 Forms auth는 인증 티켓이 결국 machineKey에 의해 보호되는 구조라서(서명/암호화), 키가 유출되면 패치 이후에도 인증 우회/위조가 가능한 잔존 위험이 생깁니다.

Microsoft Threat Intelligence가 과거에 공개한 machineKey 관련 글은, 키가 노출되거나 공개된 키를 복붙한 경우 ViewState 코드 인젝션 같은 공격으로 이어질 수 있으며, 키를 정기적으로 rotate하고 공개된 키를 쓰지 말라고 권고합니다. 또한 키를 바꾸는 절차(IIS Manager 또는 PowerShell 기반 키 생성/적용)를 구체적으로 제공합니다. [ASP.NET machine keys 관련 Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/2025/02/06/code-injection-attacks-using-publicly-disclosed-asp-net-machine-keys/).[^9]

이번 사건에서도 “키를 훔쳐서 패치 뒤에도 남는다”는 문장이 공식 가이던스에 들어갔기 때문에, 최소한 Tier-0에 대해서는 다음이 런북에 들어가야 합니다.

- 침해 징후가 있으면 machineKey rotate를 검토
- 웹팜이면 전 서버 동기화된 rotate 계획 필요
- rotate는 auth/session, ViewState, 보호 데이터에 영향이 있으니 변경 윈도우/롤백 플랜 필요

키 rotate는 수술이고, 패치는 봉합입니다. 봉합만 하면 체내에 남는 게 있을 수 있다는 얘기라서, 사건 종료 기준을 패치로만 잡으면 안 됩니다.

## 포스트 익스플로잇 헌팅: ‘이미 뚫렸을 수 있다’는 가정으로 좁혀가기

KEV 엔트리에는 forensicTriage가 Yes로 찍혀 있습니다. 즉, CISA 관점에서는 “패치만 하고 끝내지 말고 포렌식/헌팅을 염두에 두라”는 톤입니다. [CISA KEV JSON 엔트리](https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json).[^2]

MSRC 가이던스도 같은 방향으로 씁니다.

- 침해 의심/탐지 시 machineKey 노출 여부 조사
- 노출 시 rotate
- rotate만으로 attacker access가 제거되는 건 아니다

이건 “사후 헌팅을 런북에 넣으라”는 말입니다. [MSRC 고객 가이던스](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519).[^1]

### 헌팅 범위 1: IIS 로그에서 ‘계약 위반 시도’ 타임라인 만들기

가장 먼저 할 일은, WAF/프록시/IIS 로그에서 다음을 시간순으로 묶는 것입니다.

- 의심 path 패턴 요청(UrlDecode 후에도 이상한 형태)
- 같은 IP/UA가 보호 URL을 연속 스캔하는지
- 302/401/403이 갑자기 200으로 바뀌는 순간이 있는지

공격이 성공했다면 “보호 URL인데 익명으로 200이 나오는” 순간이 찍힐 수 있습니다. 물론 앱 구현에 따라 200이 아니어도 성공할 수 있으니(예: 기능 트리거, SSRF), 상태코드만으로 단정하면 안 됩니다. 다만 계약 기반 접근제어가 정상이라면 보호 URL의 익명 접근에서 200이 나오는 건 흔치 않습니다.

### 헌팅 범위 2: IIS 워커(w3wp.exe)에서 ‘웹서버가 하면 안 되는 일’ 찾기

MSRC는 Microsoft Defender 제품군에서 탐지/보호가 배포돼 있다고 나열합니다. 그 목록에는 “IIS worker process loaded suspicious .NET assembly”, “Possible IIS web shell” 같은 항목이 포함됩니다. [MSRC 고객 가이던스](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519).[^1]

벤더 탐지 명칭을 그대로 따라갈 필요는 없지만, 방향은 명확합니다.

- w3wp.exe가 평소와 다른 child process를 만든다
- 웹루트/임시폴더에 실행 파일/스크립트가 떨어진다
- .NET 어셈블리가 메모리 로드된다

내가 실제로 IIS 사건을 처리할 때 가장 신뢰하는 휴리스틱도 결국 이쪽입니다.

- 웹서버 프로세스는 “웹서빙”만 해야 합니다.
- 운영체제 명령 실행, 다운로드, 권한 상승, lateral movement는 전부 이상행동입니다.

### 헌팅 범위 3: web.config 및 관련 민감 설정 파일 접근 흔적

MSRC는 침해가 의심되면 machineKey 노출을 보라고 했습니다. machineKey는 보통 web.config 또는 관련 구성 저장소에 존재합니다.

Microsoft Threat Intelligence 글은 구성 파일 접근에 대한 모니터링(Windows Security Event Log 4663 등)과, 키가 노출되면 rotate만으로 충분하지 않을 수 있다는 점을 함께 언급합니다. [ASP.NET machine keys 관련 Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/2025/02/06/code-injection-attacks-using-publicly-disclosed-asp-net-machine-keys/).[^9]

이번 사건에서 운영 런북으로 현실적으로 할 수 있는 건 다음입니다.

- (가능하면) web.config, machine.config, applicationHost.config 접근 감사 정책 활성화
- 이미 감사가 켜져 있지 않았다면, 지금부터라도 켜서 “패치 이후 접근”을 남긴다
- 사건 기간(대략 2026-12-10 공개 전후) 동안 web.config가 변경되었는지(파일 타임스탬프/배포 기록/무결성 모니터링) 확인

무결성 모니터링을 안 하고 있었다면, 최소한 Tier-0 자산은 “클린 재배포” 또는 “서버 재이미징”까지 염두에 두는 게 맞습니다. KEV에서 forensicTriage가 Yes인 사건은 대체로 그쪽으로 갑니다.

## 우선순위 재정렬을 자동화하기: KEV dueDate를 운영 일정으로 번역

이번 사건이 긴급한 이유는 단순히 Critical이라서가 아니라,

- 2026-12-10에 OOB 공개
- 같은 날 KEV 추가
- dueDate 2026-12-13

이 3개가 한 번에 겹치기 때문입니다. [CISA KEV JSON 엔트리](https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json).[^2]

이 일정은 운영팀에게 이렇게 번역됩니다.

- D+0(12/10): WAF 룰 배포, 인터넷 노출 Tier-0 패치 윈도우 확보
- D+1(12/11): Tier-0 패치+재기동 완료, 보호 URL 회귀 테스트 완료
- D+2(12/12): Tier-1/2 확장, 헌팅/포렌식 triage 본격화
- D+3(12/13): “미적용/미재기동” 잔존분 0을 목표로 마감

여기서 포인트는 “패치 적용률”이 아니라, 위험군 앱 분류(Forms auth + config 접근 제한)를 반영한 적용률이어야 한다는 점입니다.

이 접근은 예전에 KEV 기반으로 패치 우선순위 엔진을 만들 때 정리했던 것과 동일한 결론으로 이어집니다.

- KEV는 CVSS보다 운영 신호가 강합니다.
- 다만 KEV만으로는 내 환경의 ‘어디’가 취약한지(앱 구성)는 알 수 없습니다.
- 그래서 KEV + 구성 스캐닝 + 런북이 세트로 돌아야 합니다.

[CISA KEV로 패치 우선순위 엔진 만들기](https://daewooki.github.io/posts/kev-patch-priority-engine/).

## 결론: 이번 사건의 종료 조건은 ‘패치 완료’가 아니라 ‘계약 복구’입니다

CVE-2026-105519은 IIS에 OOB 패치가 나왔고, KEV dueDate가 2026-12-13으로 짧게 잡힌 active exploitation 사건입니다. 공식 가이던스가 공통으로 말하는 건 “인터넷 노출 IIS부터 빨리 패치하고, 재기동까지 끝내라”입니다. [MSRC 고객 가이던스](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519), [KB5143580](https://support.microsoft.com/en-au/servicing/os/windows-server/2026/12/kb5143580-windows-server-2025-security-update).[^1]

하지만 운영 관점에서 더 중요한 문장은 KEV가 박아준 성공 조건입니다.

- Forms auth + config 기반 접근 제한을 쓰는 앱이 위험군이다.

그래서 이 사건을 제대로 닫으려면,

- (WAF/탐지) path equivalence 계열 계약 위반 시도를 HTTP 레벨에서 먼저 줄이고
- (패치) OOB 누적 업데이트 적용과 재기동을 한 단위로 처리하고
- (검증) KB 설치 확인을 넘어 보호 URL 회귀 테스트로 계약이 복구됐는지 확인하고
- (헌팅) forensicTriage가 필요한 KEV 사건으로 보고 침해 흔적과 machineKey 노출 가능성을 같이 점검해야 합니다.

이걸 한 문장으로 줄이면, CVE 대응을 “서버 패치 작업”으로 환원하지 않고 “웹앱 접근제어 계약의 복구 작업”으로 다뤄야 끝이 납니다.

## 참고 자료

- [Customer guidance for the out-of-band IIS security update CVE-2026-105519](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519)
- [CISA Catalog of Known Exploited Vulnerabilities JSON](https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json)
- [December 10, 2026—KB5143580 (OS Build 26100.34034) Out-of-band](https://support.microsoft.com/en-au/servicing/os/windows-server/2026/12/kb5143580-windows-server-2025-security-update)
- [December 10, 2026—KB5143584 (OS Build 20348.6019) Out-of-band](https://support.microsoft.com/en-us/servicing/os/windows-server/2026/12/kb5143584-windows-server-2022-security-update)
- [Addressing CVE-2026-105519: Upgrade guidance and Azure WAF mitigations](https://techcommunity.microsoft.com/blog/azurenetworksecurityblog/addressing-cve-2026-105519-upgrade-guidance-and-azure-waf-mitigations/4581166)
- [Alert AL26-031: Vulnerability impacting Microsoft IIS - CVE-2026-105519](https://www.cyber.gc.ca/en/alerts-advisories/al26-031-vulnerability-impacting-microsoft-internet-information-services-iis-cve-2026-105519)
- [Use ASP.NET forms-based authentication](https://learn.microsoft.com/en-us/troubleshoot/developer/webapps/aspnet/development/forms-based-authentication)
- [Restrict users from accessing to web resources - ASP.NET](https://learn.microsoft.com/en-us/troubleshoot/developer/webapps/aspnet/configuration/restrict-users-access-web-resource)
- [Control authorization permissions in an ASP.NET application](https://learn.microsoft.com/en-us/troubleshoot/developer/webapps/aspnet/www-authentication-authorization/authorization-permissions)
- [Custom rules for Azure Web Application Firewall on Azure Front Door](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-custom-rules)
- [Code injection attacks using publicly disclosed ASP.NET machine keys](https://www.microsoft.com/en-us/security/blog/2025/02/06/code-injection-attacks-using-publicly-disclosed-asp-net-machine-keys/)

[^1]: <https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519>
[^2]: <https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json>
[^3]: <https://support.microsoft.com/en-au/servicing/os/windows-server/2026/12/kb5143580-windows-server-2025-security-update>
[^4]: <https://www.cyber.gc.ca/en/alerts-advisories/al26-031-vulnerability-impacting-microsoft-internet-information-services-iis-cve-2026-105519>
[^5]: <https://learn.microsoft.com/en-us/troubleshoot/developer/webapps/aspnet/development/forms-based-authentication>
[^6]: <https://techcommunity.microsoft.com/blog/azurenetworksecurityblog/addressing-cve-2026-105519-upgrade-guidance-and-azure-waf-mitigations/4581166>
[^7]: <https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-custom-rules>
[^8]: <https://support.microsoft.com/en-us/servicing/os/windows-server/2026/12/kb5143584-windows-server-2022-security-update>
[^9]: <https://www.microsoft.com/en-us/security/blog/2025/02/06/code-injection-attacks-using-publicly-disclosed-asp-net-machine-keys/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
