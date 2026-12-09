---
title: "Firefox 162와 MFSA 2026-136: 조직 배포 타이밍 재설계"
description: "Firefox 162 릴리스와 MFSA 2026-136을 동시에 읽고, 릴리스 노트 diff→엔터프라이즈 정책 매핑→회귀 테스트로 배포 타이밍을 다시 잡습니다."
date: 2026-12-09 16:31:26 +0900
categories: ["News", "Web"]
tags: ["firefox", "enterprise", "security-advisory", "release-management", "policy", "playwright"]
render_with_liquid: false
---

## 2026-12-08에 실제로 바뀐 것: Release 노트와 MFSA가 동시에 움직였다

Firefox 162.0은 2026-12-08에 Release 채널에 제공되었고, 같은 날짜에 보안 수정 공지인 **MFSA 2026-136**도 함께 게시되었습니다.[^1]  
릴리스 노트에서 눈에 띄는 사용자-facing 변화는 크게 다섯 가지로 요약됩니다.

- `--start-maximized` 커맨드라인 옵션 지원[^1]  
- Arc 브라우저에서 데이터 import 지원[^1]  
- macOS에서 텍스트 우클릭 시 포인터 아래 단어/링크를 선택하도록 동작 변경[^1]  
- 주소창 Suggest의 지역 확장(캐나다)[^1]  
- “현재 탭 URL 복사” 단축키에서 tracking parameter 제거 동작으로 변경[^1]  

여기에 Web Platform 쪽 변경이 꽤 묵직하게 같이 들어왔습니다. 특히 Fetch API streaming upload(ReadableStream request body) 기본 지원과 multiple import maps 기본 지원은, 프론트엔드 빌드/런타임이 복잡한 조직에서 회귀 테스트 범위를 늘리는 트리거가 됩니다.[^1]

보안 공지는 “Impact: high”로 묶여 있고, CanvasWebGL, XPCOM, Places, IndexedDB, DOM Navigation 등 폭이 넓습니다.[^2]  
조직 배포 일정 입장에서는 여기서부터 게임 룰이 바뀝니다. 기능 릴리스라면 단계적 rollout을 더 길게 가져갈 수 있는데, 같은 날 high 등급 취약점 번들이 함께 공개되면 “얼마나 천천히 굴릴 수 있나”가 아니라 “어떻게 빠르게 굴리되 사고 없이 굴릴 것인가”로 바뀝니다.

KST 기준으로 보면 2026-12-09에 해당하는 창에서 이 이슈를 처리하게 되지만, Mozilla 공지 기준일은 2026-12-08로 고정되어 있습니다.[^1]

## 보안 수정이 배포 타이밍을 당기는 이유: high 묶음의 구성

MFSA 2026-136은 Firefox 162에서 수정된 취약점 목록을 나열합니다. 공지 헤더 자체가 “Impact high”로 되어 있고, Fixed in은 Firefox 162로만 적혀 있습니다.[^2]  
목록을 보면 “use-after-free”, “sandbox escape”, “same-origin policy bypass”, “site isolation issue”, “privilege escalation” 같은 단어가 반복적으로 등장합니다. 예를 들어 다음이 같은 페이지 안에 같이 있습니다.

- CanvasWebGL 쪽 use-after-free / uninitialized memory / site isolation issue[^2]  
- DOM Navigation에서 same-origin policy bypass[^2]  
- XPCOM, IPC, Console 등에서 boundary condition 문제로 sandbox escape[^2]  
- Places, IndexedDB, SVG, Layout, JavaScript Engine/GC 등에서 use-after-free[^2]  

이 조합이 의미하는 바는 단순합니다.

1) “특정 웹앱 기능이 깨질 수 있다”의 범위를 넘어서, 브라우저 프로세스 경계/권한 경계 쪽 문제가 포함되어 있습니다.  
2) 원격 코드 실행처럼 한 줄 요약으로 끝나는 사고가 아니라, 조직 입장에서는 “데이터 탈취 가능성”과 “샌드박스 경계 붕괴”를 동시에 가정해야 합니다.

내가 배포 일정을 잡을 때는 MFSA를 기능 릴리스 노트보다 먼저 읽습니다. 기능은 일부 사용자에게만 노출되거나(특히 지역 제한), 설정으로 완화가 되거나, 단기적으로 disable 가능한 경우가 많습니다. 반면 MFSA에서 high 등급으로 묶인 취약점은 “노출 표면이 어디냐”에 따라 조직 위험을 바로 올려버립니다.

또 하나 현실적인 포인트는, 보안 공지가 나오는 날은 공격자도 같은 텍스트를 읽는다는 점입니다. MFSA는 종종 구체적 exploit 시나리오를 직접 설명하지 않더라도, 컴포넌트/키워드/버그 번호를 제공합니다.[^2]  
조직은 그날부터 “패치 전제의 운영”이 아니라 “패치 지연의 비용”을 계산해야 합니다.

## 릴리스 노트 diff에서 걸리는 기능 변화: 지원 티켓이 생기는 지점

Firefox 162는 161과 비교했을 때, 조직 배포 관점에서 ‘기능 자체’보다 ‘운영상 마찰’이 생길 만한 포인트가 몇 개 있습니다. 161.0은 2026-11-24에 Release 채널 제공, 162.0은 2026-12-08 제공으로, 텀이 2주 수준입니다.[^3]

### `--start-maximized`: VDI/키오스크/업무 런처에서 바로 쓰인다

`--start-maximized`는 릴리스 노트에 “Firefox now supports the --start-maximized command-line option”로 들어갔고, Firefox Source Docs의 command line parameter 목록에도 “Start the browser with the window maximized”로 올라와 있습니다.[^1]  

조직 환경에서는 이게 생각보다 큰 변화입니다.

- Windows에서 shortcut 속성의 “Run: Maximized” 같은 OS 기능으로 커버가 되는 경우도 있지만, 모든 배포/런처가 그 옵션을 동일하게 지원하지 않습니다.
- Citrix/VMware VDI, 전용 런처(업무 포털, 콜센터 thin client), RPA 실행 스크립트는 브라우저를 커맨드라인으로 띄우는 비중이 높습니다.
- “최대화로 시작”이 표준 옵션으로 들어가면, 팀마다 제각각 하던 우회(예: 시작 후 단축키로 최대화, Win32 API로 창 조작, AutoHotkey 등)를 정리할 수 있습니다.

이 변화는 장기적으로 운영 비용을 줄이지만, 배포 직후에는 반대로 “왜 이제 최대화되냐” 혹은 “최대화가 안 된다” 같은 티켓을 만들기도 합니다. 원인이 OS/런처/파라미터 인코딩/프로파일 충돌 등으로 분산되기 때문입니다.

### Arc import: 데이터 이동은 개인정보/감사 범위로 확장된다

Firefox 162가 Arc 브라우저에서 import를 지원합니다.[^1]  
개인 사용자라면 편의 기능인데, 조직에서는 브라우저 간 데이터 이동이 곧 정책 이슈가 됩니다.

- “즐겨찾기/북마크”는 비교적 무해하지만, “spaces/favorites” 같은 개념이 조직에서 업무 분류 체계와 섞이면 공유 범위 문제가 생깁니다.
- 무엇이 import 대상인지, import UI가 어떤 조건에서 노출되는지에 따라 지원팀의 표준 답변이 바뀝니다.

이 부분은 정책으로 막을 수 있는지(예: import UI 차단, 특정 브라우저에서만 허용) 여부를 함께 확인해야 합니다. 릴리스 노트만 보면 기능은 보이는데, 조직은 정책 문서에서 통제 수단을 찾아야 합니다.

### URL 복사 단축키의 tracking parameter 제거: QA 기준을 바꾼다

Firefox 161에서 “현재 탭 URL 복사” 단축키 기능이 들어갔고, 162에서 그 단축키가 “tracking parameters를 제거한 URL을 복사”로 바뀌었습니다.[^3]  

이건 UX 차원에서는 좋은 변화지만, 조직의 테스트/지원 기준에는 파문이 있습니다.

- 특정 SaaS가 URL query를 통해 상태를 encode하는 경우(캠페인 파라미터가 아니라, 실제 기능 파라미터) 오탐으로 제거되면 공유 링크가 깨질 수 있습니다.
- 반대로, 내부 보안 가이드에서 “URL 공유 시 불필요한 parameter 제거”를 요구하는 조직이라면, 사용자 교육 없이도 baseline이 좋아집니다.

여기서 중요한 건 “기능이 좋아졌다/나빠졌다”가 아니라, 조직의 회귀 테스트 케이스 중 “URL 공유”가 포함되어 있다면 expectation을 업데이트해야 한다는 점입니다.

## Web Platform 변경이 실제 서비스에 주는 영향: 162는 프론트엔드 런타임을 건드린다

Firefox 162의 developer release notes(MDN)는 이번 버전이 Web Platform 쪽을 꽤 손본 릴리스라는 걸 드러냅니다. Firefox 162가 2026-12-08에 릴리스되었다는 날짜도 MDN에 명시되어 있습니다.[^4]

조직 배포에서 Web Platform 변화는 “개발자만 알면 되는 이야기”로 끝나지 않습니다. 사내 포털/업무 시스템이 SPA + microfrontend + polyfill 조합으로 돌아가는 경우가 흔하고, 브라우저 런타임이 바뀌면 장애가 ‘사용자 화면’에서 터집니다.

### multiple import maps 지원: 예상치 못한 override가 가능해진다

Firefox 162는 multiple `<script type="importmap">`를 기본 지원하며, import map을 document order로 merge하고, 동일 specifier는 뒤의 항목이 override한다고 설명합니다.[^4]  

이 변화는 표준에 가까운 동작으로 가는 길이지만, 현실에서는 다음이 리스크가 됩니다.

- 조직 내 제품 중 일부는 “Firefox에서는 어차피 import map이 하나만 먹는다”는 전제 하에, A/B 테스트 스크립트나 특정 플러그인이 import map을 추가로 삽입해도 무시되는 상태였을 수 있습니다.
- 이제는 그 삽입이 실제 override로 작동할 수 있습니다. 의도된 기능 플래그라면 좋은데, 서드파티 스니펫이 끼어들어 dependency를 바꿔버리면 즉시 장애가 됩니다.

이건 기능과 무관하게, 회귀 테스트에서 “module resolution이 변했는가”를 검증해야 한다는 뜻입니다.

### Fetch streaming request bodies: 업로드 경로를 최적화하지만, 프록시/보안장비 호환성은 별개다

Firefox 릴리스 노트와 MDN 모두, Fetch API에서 `ReadableStream`을 request body로 전달하는 streaming upload 지원을 언급합니다.[^1]  

조직 환경에서는 업로드가 다음과 연결됩니다.

- DLP(콘텐츠 분석) 제품이 브라우저 네트워크 스택과 어떤 방식으로 결합되는지
- 프록시가 chunked transfer / streaming body를 정상 처리하는지
- 특정 인증 게이트웨이(SSO) 뒤에서 large upload가 timeout 없이 진행되는지

Firefox 162에서 “지원한다”는 사실 자체가 즉시 장애를 의미하진 않습니다. 다만 사내 앱이 이 기능을 활용하도록 업데이트되거나(또는 이미 활용하고 있었는데 Firefox가 따라오는 상황), 네트워크 장비가 스트리밍을 이상 처리하면 그때는 브라우저 업그레이드와 장애가 한 덩어리로 묶여 버립니다.

### `blocking="render"`, ARIA role, CSS Typed OM 기본 활성화: 프레임워크/테스팅 툴의 가정이 흔들린다

MDN에는 다음 항목도 같이 적혀 있습니다.

- `<link>`, `<script>`, `<style>`에서 `blocking="render"` 지원[^4]  
- `sectionheader`, `sectionfooter` ARIA role 지원[^4]  
- CSS Typed OM이 기본 활성화[^4]  

이런 변화는 “신기능이니까 쓰자”보다 “기존 코드가 우연히 rely하던 undefined behavior가 바뀌는가”를 보는 게 더 중요합니다. 특히 e2e 테스트가 DOM 접근/스타일 계산을 많이 한다면, Typed OM 노출 여부가 테스트 코드의 분기(또는 polyfill 로딩 조건)에 영향을 줄 수 있습니다.

## Enterprise 문서에서 확인되는 정책/관리 변화: 162는 관리자의 체크리스트도 바꾼다

Firefox Enterprise 관리 문서에는 Firefox 162의 변경점이 별도로 정리되어 있습니다. 문서에는 “These changes apply to Firefox 162 and Firefox Enterprise 162”라고 명시되어 있고, 같은 날 Firefox ESR 153.9.0이 나오지만 policy change는 없다고 적혀 있습니다.[^5]  

이 한 문장이 조직 배포 타이밍을 재설계하게 만듭니다.

- Release 채널(162)로 빠르게 따라가는 조직은 정책 변경까지 같이 따라잡아야 합니다.
- ESR 153을 쓰는 조직은 같은 날 security update를 적용해도, 정책 표면은 바뀌지 않습니다. 즉 “정책 검증 부담”을 더 낮추고 “보안 패치만” 가져가는 선택지가 됩니다.

### AIControls: CustomWidgets가 추가되고, Smart Window는 Enterprise에서 상시 차단으로 고정

Firefox 162 enterprise release notes에는 다음이 들어 있습니다.

- `AIControls`: `CustomWidgets` 추가[^5]  
- Firefox Enterprise에서 Smart Window는 항상 blocked(사용자가 켤 수 없게 됨), 따라서 `AIControls`의 `SmartWindow` 옵션이 더 이상 필요 없다고 명시[^5]  

정책 레퍼런스 문서의 `AIControls` 페이지에는 `CustomWidgets`가 “Available since 162”로 표시되어 있습니다.[^6]  
이 조합이 의미하는 건 다음입니다.

- 정책 코드를 템플릿으로 관리하는 조직은, 162부터 새 키(`CustomWidgets`)를 lint 대상으로 추가해야 합니다.
- 반대로 “불필요해진 키”(`SmartWindow`)는 제거 후보입니다. 남겨둬도 동작은 할 수 있지만(혹은 무시될 수 있고), 정책이 점점 커질수록 ‘무시되는 설정’은 사고의 씨앗이 됩니다. 정책 파일에 쌓인 dead config는 운영자가 실제 상태를 오판하게 만들기 때문입니다.

AIControls 자체는 레지스트리(GPO) 경로와 영향을 주는 preferences까지 문서에 정리되어 있습니다.[^6]

### Containers: `robot` 아이콘 추가는 사소하지만, 템플릿/디자인 시스템과 닿는다

Containers 정책 문서에는 `robot` 아이콘이 Firefox 162부터 가능하다고 적혀 있습니다.[^7]  
사소해 보이지만, 실무에서는 이런 변경이 “정책 배포 코드가 버전 조건을 갖게 되는 순간”을 만듭니다.

- 조직에서 Containers를 정책으로 강제하고, icon set을 표준화해두었다면
- 161 이하에서는 `robot`이 invalid value가 될 수 있고
- 162 이상에서는 valid가 됩니다.

정책 템플릿을 단일 소스로 쓰는 조직이라면, “버전별 정책 스키마 차이”를 흡수하는 레이어(예: 정책 렌더러/린터)가 필요해집니다.

### FirefoxSuggest: 지역 확장과 정책 통제는 같이 봐야 한다

Firefox 162 릴리스 노트에는 Suggest의 캐나다 제공이 적혀 있습니다.[^1]  
Enterprise policy 레퍼런스의 `FirefoxSuggest` 문서는 `WebSuggestions`, `SponsoredSuggestions`, `OnlineEnabled`, `Locked` 등을 제어하며, `Locked=true`일 때 사용자가 변경하지 못한다고 명시합니다.[^8]  
또한 이 정책이 “일부 지역/locale에서만 가능”하다는 주석도 있습니다.[^8]

여기서 조직이 얻어야 하는 결론은 하나입니다.

- 기능 릴리스 노트에서 지역 확장을 봤다면, 정책 문서에서 통제 수단과 지역 제한 주석까지 같이 확인해야 합니다.
- “우리 조직은 US가 아니라서 상관 없다”라고 넘기면, 해외 지사/출장자/다국어 OS 환경에서 예상치 못한 표면이 생깁니다.

### Enterprise 전용 수정: Admin Console 프록시/인증서 경로는 실제 장애로 이어진다

Firefox Enterprise 162 릴리스 노트에는 Access Connector 텔레메트리 이벤트 추가와, Admin Console 연결이 프록시 설정을 따르도록 고친 항목이 들어 있습니다.[^9]  
또한 Admin Console이 특정 인증서 정책으로만 접근 가능할 때 sign-in 직후 브라우저가 종료되는 문제를 수정했다고 적혀 있습니다.[^9]

이 영역은 기능 릴리스 노트보다 우선순위가 올라갑니다.

- 사내 네트워크가 “프록시 필수”인 곳은 여전히 많습니다.
- 인증서 배포가 정책(SecurityDevices/Certificates)로 자동화된 조직도 많습니다.

즉, 162 배포 타이밍을 잡을 때는 “새 기능”보다 “우리 조직에서 실제로 꺾이던 경로가 이번에 복구되는가”를 먼저 확인해야 합니다.

## ‘기능/보안/정책’ 3가지를 한 번에 검증하는 방식: 빠른 릴리스에서 버티는 유일한 패턴

Release 채널 기반의 브라우저 배포는 릴리스 주기가 짧고, 공지 텍스트가 여러 군데로 흩어져 있습니다.

- 사용자-facing 릴리스 노트(fox.com)[^1]  
- 개발자 영향(MDN)[^4]  
- 보안 공지(MFSA)[^2]  
- Enterprise 변경(firefox-admin-docs + enterprise 릴리스 노트)[^5]

이걸 따로따로 읽으면 반드시 놓칩니다. 그래서 나는 배포 전 검증을 아래처럼 하나의 파이프라인으로 묶습니다.

1) **릴리스 노트 diff**: 161→162에서 “새로 등장한 문장”을 기계적으로 뽑아냅니다. (사람이 눈으로 읽는 시간을 줄이고, 누락을 줄이기 위함)  
2) 엔터프라이즈 정책 매핑: diff에서 나온 키워드를 policy reference에 연결합니다. 기능은 UI에 있지만, 통제는 정책에 있습니다.  
3) 회귀 테스트: 정책이 바뀐 경로(프록시/인증서/AIControls)와 Web Platform이 바뀐 경로(import map/Fetch)를 우선순위로 삼아 자동 테스트를 돌립니다.

이 패턴은 이전 글에서 다룬 “배포 계약/런북” 계열(예: [Firefox 160 배포를 위한 브라우저 업그레이드 계약 재작성](https://daewooki.github.io/posts/firefox-160-upgrade-contract/), [Firefox 157 Nova와 MFSA 동시 배포 런북](https://daewooki.github.io/posts/firefox-157-nova-mfsa-runbook/))과 같은 철학 위에 있습니다. 다만 162에서는 Web Platform 변화가 두드러져서, Web 팀과 Enterprise 팀의 경계에서 테스트가 더 필요합니다.

## 구현 예시: release note diff → policy lint → Playwright 회귀 테스트

아래 예시는 “조직 배포 준비용 리포지토리”라는 현실적인 전제를 두고 작성했습니다.

- 브라우저 릴리스 노트/보안 공지를 자동 수집해서 변경점을 남깁니다.
- 조직의 `policies.json`(혹은 정책 소스)을 정적 분석해서 162에서 의미가 바뀐 키를 잡아냅니다.
- 사내 웹앱(예: 포털/그룹웨어)에 대해 Firefox로 Playwright 회귀 테스트를 돌립니다.

정책 강제 방식 자체는 Mozilla 문서에서 `policies.json` 배포 또는 GPO를 언급합니다.[^10]  
여기서는 “정책 배포 방법”이 아니라 “정책이 바뀐 사실을 배포 전에 자동으로 잡아내는 방법”에 집중합니다.

### 디렉터리 구조

```text
browser-release-gate/
  tools/
    fetch_firefox_notes.py
    diff_notes.py
    policy_lint.py
  policies/
    policies.json
  e2e/
    package.json
    playwright.config.ts
    tests/
      portal-login.spec.ts
      importmap-resolution.spec.ts
  snapshots/
    firefox-161.json
    firefox-162.json
  Makefile
```

### 1) 릴리스 노트 수집: firefox.com + MDN + MFSA URL을 스냅샷으로 고정

`tools/fetch_firefox_notes.py`

```python
#!/usr/bin/env python3
import json
import sys
from dataclasses import dataclass
from datetime import datetime, timezone
from typing import List, Dict

import requests
from bs4 import BeautifulSoup

@dataclass
class Section:
    title: str
    bullets: List[str]

def _extract_bullets_from_firefox_com(html: str) -> Dict[str, List[str]]:
    """firefox.com release notes는 DOM이 자주 바뀌므로, 섹션별로 bullet 텍스트만 뽑아 저장한다."""
    soup = BeautifulSoup(html, "html.parser")

    result: Dict[str, List[str]] = {}
    # release notes 페이지는 h3(###) 스타일 섹션 제목이 많다.
    # 여기서는 단순히 h3 이후의 li를 모으는 방식으로 처리한다.
    for h in soup.find_all(["h2", "h3"]):
        title = h.get_text(" ", strip=True)
        if not title:
            continue

        bullets: List[str] = []
        node = h
        # 다음 제목(h2/h3)을 만날 때까지 li 수집
        while True:
            node = node.find_next_sibling()
            if node is None:
                break
            if node.name in ("h2", "h3"):
                break
            for li in node.find_all("li"):
                t = li.get_text(" ", strip=True)
                if t:
                    bullets.append(t)

        # 너무 긴 섹션이나 네비게이션은 걸러낸다
        if bullets and len(bullets) <= 80:
            result[title] = bullets

    return result

def fetch(url: str) -> str:
    r = requests.get(url, timeout=30)
    r.raise_for_status()
    return r.text

def main(out_path: str):
    sources = {
        "firefox_release_notes": "https://www.firefox.com/en-US/firefox/162.0/releasenotes/",
        "mdn_dev_notes": "https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/162",
        "mfsa": "https://www.mozilla.org/en-US/security/advisories/mfsa2026-136/",
    }

    raw = {k: fetch(v) for k, v in sources.items()}

    parsed = {
        "meta": {
            "generated_at": datetime.now(timezone.utc).isoformat(),
            "sources": sources,
        },
        "firefox_com": _extract_bullets_from_firefox_com(raw["firefox_release_notes"]),
        # MDN/MFSA는 구조가 더 복잡하니 우선 raw html을 저장해두고,
        # 필요한 경우 별도 파서로 확장한다.
        "mdn_html_bytes": len(raw["mdn_dev_notes"].encode("utf-8")),
        "mfsa_html_bytes": len(raw["mfsa"].encode("utf-8")),
    }

    with open(out_path, "w", encoding="utf-8") as f:
        json.dump(parsed, f, ensure_ascii=False, indent=2)

    print(f"[ok] wrote {out_path}")

if __name__ == "__main__":
    out = sys.argv[1] if len(sys.argv) >= 2 else "snapshots/firefox-162.json"
    main(out)
```

의존성:

```text
# tools/requirements.txt
requests==2.32.3
beautifulsoup4==4.12.3
```

실행:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r tools/requirements.txt
python tools/fetch_firefox_notes.py snapshots/firefox-162.json
```

예상 출력:

```text
[ok] wrote snapshots/firefox-162.json
```

여기서 포인트는 “정교한 파싱”이 아니라 “스냅샷을 고정해두는 것”입니다. firefox.com/MDN/MFSA는 문서 구조가 바뀔 수 있고, 문장이 수정될 수 있습니다. 배포 검토는 언제나 “내가 검토한 시점의 텍스트”가 남아 있어야 합니다.

### 2) 릴리스 노트 diff: 161→162의 문장 단위 변화만 뽑아내기

`tools/diff_notes.py`

```python
#!/usr/bin/env python3
import json
import sys
from typing import Dict, List, Set, Tuple

def load(path: str) -> Dict:
    with open(path, "r", encoding="utf-8") as f:
        return json.load(f)

def flatten_sections(d: Dict[str, List[str]]) -> Set[str]:
    out: Set[str] = set()
    for _sec, bullets in d.items():
        for b in bullets:
            out.add(" ".join(b.split()))
    return out

def main(old_path: str, new_path: str):
    old = load(old_path)
    new = load(new_path)

    old_set = flatten_sections(old.get("firefox_com", {}))
    new_set = flatten_sections(new.get("firefox_com", {}))

    added = sorted(new_set - old_set)
    removed = sorted(old_set - new_set)

    print("== Added (new in 162) ==")
    for a in added[:80]:
        print(" +", a)

    print("\n== Removed (present in 161, gone in 162) ==")
    for r in removed[:80]:
        print(" -", r)

    print(f"\n[summary] added={len(added)} removed={len(removed)}")

if __name__ == "__main__":
    main(sys.argv[1], sys.argv[2])
```

실행:

```bash
python tools/diff_notes.py snapshots/firefox-161.json snapshots/firefox-162.json
```

예상 출력(샘플):

```text
== Added (new in 162) ==
 + Firefox now supports the --start-maximized command-line option, which opens Firefox in a maximized window.
 + Firefox can now import data from the Arc browser, bringing Arc spaces and favorites over as bookmarks.
 ...

[summary] added=XX removed=YY
```

이 diff 결과가 배포 검증의 입력이 됩니다. 사람이 모든 릴리스 노트를 매번 정독하는 건 결국 누락을 만들고, 누락은 사고로 이어집니다.

### 3) 정책 매핑/린트: 162에서 의미가 바뀐 키를 정적 분석으로 잡기

Firefox 162 enterprise release notes에는 “Smart Window는 Firefox Enterprise에서 항상 blocked, SmartWindow 옵션은 더 이상 필요 없음”이 명시되어 있습니다.[^5]  
AIControls 문서에는 `CustomWidgets`가 162부터 지원이라고 적혀 있습니다.[^6]  
Containers 문서에는 `robot` icon이 162부터 지원이라고 적혀 있습니다.[^7]

`tools/policy_lint.py`

```python
#!/usr/bin/env python3
import json
import sys
from typing import Any, Dict, List

def fail(msg: str) -> None:
    print(f"[fail] {msg}")
    raise SystemExit(2)

def warn(msg: str) -> None:
    print(f"[warn] {msg}")

def ok(msg: str) -> None:
    print(f"[ok] {msg}")

def main(policy_path: str) -> None:
    with open(policy_path, "r", encoding="utf-8") as f:
        policy = json.load(f)

    policies: Dict[str, Any] = policy.get("policies", {})

    # 1) AIControls.SmartWindow: 162 enterprise notes에 따르면 더 이상 필요 없음
    aic = policies.get("AIControls")
    if isinstance(aic, dict):
        if "SmartWindow" in aic:
            warn("AIControls.SmartWindow is present. Firefox Enterprise 162 notes say it is no longer needed; consider removing to avoid dead config.")

        # 2) CustomWidgets: 162부터 키가 생김. 조직에서 AI 전면 차단이면 여기까지 막는지 확인
        if "CustomWidgets" not in aic and aic.get("Default", {}).get("Value") == "blocked":
            warn("AIControls.Default is blocked but CustomWidgets key is not explicitly set. Decide whether you want explicit coverage for new keys.")

    # 3) Containers icon value lint: robot은 162+에서만 유효
    containers = policies.get("Containers")
    if isinstance(containers, dict):
        default = containers.get("Default")
        if isinstance(default, list):
            for idx, c in enumerate(default):
                if not isinstance(c, dict):
                    continue
                icon = c.get("icon")
                if icon == "robot":
                    warn("Containers.Default uses icon=robot. This requires Firefox 162+. Make sure rollout rings won't include <162.")

    ok("policy lint completed")

if __name__ == "__main__":
    main(sys.argv[1] if len(sys.argv) > 1 else "policies/policies.json")
```

실행:

```bash
python tools/policy_lint.py policies/policies.json
```

예상 출력(샘플):

```text
[warn] AIControls.SmartWindow is present. Firefox Enterprise 162 notes say it is no longer needed; consider removing to avoid dead config.
[ok] policy lint completed
```

이 린트는 브라우저를 띄우지 않아도 됩니다. “정책 표면이 바뀌었다”는 사실을 문서에서 가져와서, 정책 코드에 반영하는 게 목적입니다.

### 4) Playwright 회귀 테스트: Firefox 162에서 바뀐 Web Platform 가정 확인

여기서는 “조직 내 포털” 같은 실제 시나리오를 가정합니다.

- 로그인(SSO든 폼이든) 이후 특정 화면이 열려야 함
- import map 기반 모듈 로딩이 기대한 specifier로 resolve되어야 함

`e2e/package.json`

```json
{
  "name": "e2e",
  "private": true,
  "type": "module",
  "scripts": {
    "test": "playwright test --project=firefox",
    "install:browsers": "playwright install --with-deps firefox"
  },
  "devDependencies": {
    "@playwright/test": "^1.50.0",
    "typescript": "^5.7.0"
  }
}
```

`e2e/playwright.config.ts`

```ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  timeout: 60_000,
  use: {
    headless: true,
    baseURL: process.env.PORTAL_BASE_URL || 'https://portal.example.internal',
  },
  projects: [
    {
      name: 'firefox',
      use: {
        browserName: 'firefox',
      },
    },
  ],
});
```

`e2e/tests/importmap-resolution.spec.ts`

```ts
import { test, expect } from '@playwright/test';

// 사내 포털이 import map으로 microfrontend를 로드한다고 가정합니다.
// 162에서 multiple import maps가 merge되기 시작했으므로,
// "어떤 specifier가 어떤 URL로 resolve되는지"를 스냅샷으로 고정해 둡니다.

test('import map resolution is stable', async ({ page }) => {
  await page.goto('/app');

  // 앱이 자신의 빌드 정보를 window에 박는 패턴은 실무에서 흔합니다.
  const build = await page.evaluate(() => (window as any).__BUILD_INFO__);
  expect(build).toBeTruthy();
  expect(build.app).toBe('portal');

  // 실제 resolve 결과는 시스템마다 다르니, 여기서는 "canary override가 끼지 않는다" 같은 조건을 봅니다.
  const resolved = await page.evaluate(async () => {
    // eslint-disable-next-line @typescript-eslint/ban-ts-comment
    // @ts-ignore
    const url = await import('@org/ui/version');
    return url.version;
  });

  expect(typeof resolved).toBe('string');
  expect(resolved).toMatch(/^\d+\./);
});
```

실행:

```bash
cd e2e
npm install
npm run install:browsers
PORTAL_BASE_URL=https://portal.example.internal npm test
```

예상 출력(샘플):

```text
Running 1 test using 1 worker
  ✓  1 [firefox] › importmap-resolution.spec.ts:8:1 › import map resolution is stable (4.2s)

  1 passed (5.0s)
```

여기서 핵심은 “Firefox 162의 multiple import maps 지원”을 읽고[^4]  
해당 변경이 영향을 줄 수 있는 조직 코드 경로(import map/microfrontend)를 테스트로 묶는 것입니다.

## 반론과 회의론: Release 채널을 이렇게까지 빡세게 따라가야 하나

이 지점에서 늘 나오는 반론이 있습니다.

- “ESR로 가면 되지 않나?”
- “보안 수정은 중요하지만, 릴리스 노트에 다양한 security fixes가 늘 적히지 않나?”

162에서는 이 반론을 정교하게 나눠야 합니다.

### ESR 153.9.0이 같은 날 나오고, 정책 변화가 없다는 사실

Enterprise 문서에는 “Firefox ESR 153.9.0 ships the same day with no policy changes”라고 적혀 있습니다.[^5]  

이 말은 즉, 조직이 ‘기능/정책 변동 비용’을 최소화하면서 ‘같은 날의 패치 흐름’을 타는 선택지가 있다는 뜻입니다. Release 채널의 속도를 따라가면서도, 정책 검증을 단순화할 수 있는 전략이 됩니다.

다만 모든 조직이 ESR로만 갈 수는 없습니다. Web 팀 입장에서 보면, 브라우저 차이를 줄이려면 최신 Release를 테스트 대상으로 삼는 게 자연스러운 경우가 많고, 새 Web Platform 기능을 이용해야 하는 제품도 존재합니다.

### MFSA 2026-136이 “high 번들”이라는 사실

이번 MFSA는 헤더에 Impact high로 명시되어 있고, 목록도 광범위합니다.[^2]  
이건 “천천히 가자”는 반론을 완전히 무력화하진 않지만, 적어도 배포 타이밍의 상한선을 만들지는 않습니다. 즉, 느리게 가려면 그만큼의 compensating control(예: 공격 표면 축소, 특정 기능 차단, 네트워크 제약)을 같이 설계해야 합니다.

### 다음 릴리스 텀이 5주로 늘어난다는 정보

Enterprise release notes에는 Firefox 163이 2027-01-12에 예정되어 있고, usual 2주 대신 5주 텀이라고 적혀 있습니다.[^5]  
이건 운영 측면에서 꽤 유용한 정보입니다.

- 162로 올라간 뒤 “안정화 기간”을 조금 더 길게 가질 수 있습니다.
- 반대로 162를 늦추면, 다음 릴리스가 금방 덮어쓰지 않기 때문에 162를 더 오래 들고 가게 됩니다.

즉, 162를 빨리 검증해서 올리든, ESR로 방향을 틀든, 결정을 미루는 게 가장 비용이 커집니다.

## 앞으로 지켜볼 것: 162는 기능보다 ‘통제면’이 넓어진 릴리스다

162에서 내가 특히 경계하는 포인트는 세 가지입니다.

1) Web Platform 변화가 크기 때문에, “우리 웹앱이 브라우저의 비표준/비지원 동작에 기대고 있었는지”가 뒤늦게 드러날 수 있습니다. multiple import maps 지원은 그 대표 케이스입니다.[^4]

2) AIControls의 키가 늘어나는 속도는 조직 정책의 유지보수 비용을 올립니다. `CustomWidgets`처럼 새 키가 추가되는 순간, “Default=blocked면 충분하다”라는 전제가 흔들릴 수 있습니다. 문서에는 Default와 개별 키의 관계가 명시되어 있습니다.[^6]

3) Smart Window가 Enterprise에서 상시 차단으로 고정되면, 사용자 지원/제품 문서가 분기됩니다. 같은 Firefox 162라도 Enterprise 빌드에서는 UI 토글이 무의미하거나 숨겨질 수 있고, 릴리스 노트 기반의 사용자 가이드가 그대로 통하지 않을 수 있습니다.[^5]

## 지금 할 수 있는 일: 배포 타이밍을 다시 잡는 체크리스트

여기서 “배포 타이밍”은 단순히 날짜를 바꾸는 일이 아니라, 검증의 순서를 다시 짜는 일입니다.

- 릴리스 노트/MDN/MFSA/Enterprise 문서를 한 번에 스냅샷으로 고정합니다. 162는 텍스트가 흩어져 있고, 서로 다른 팀(보안/플랫폼/엔터프라이즈)이 각자 문서를 씁니다.[^1]  
- MFSA에서 컴포넌트 키워드(CanvasWebGL, XPCOM, DOM Navigation 등)를 뽑아서, 조직 내 “고위험 웹 사용 패턴”(예: 외부 사이트 열람, 파일 다운로드, 내부 시스템 접근)과 연결해 우선순위를 잡습니다.[^2]
- 정책 소스를 lint합니다. 162에서 의미가 바뀐 키(예: Enterprise에서 불필요해진 `AIControls.SmartWindow`)를 제거하거나, 새 키(`CustomWidgets`)에 대한 의사결정을 정책 코드에 반영합니다.[^5]  
- Web 팀 회귀 테스트는 “기능 추가”보다 “가정 변화”를 겨냥합니다. multiple import maps, Fetch streaming body처럼 런타임 semantics가 바뀌는 항목이 최우선입니다.[^4]
- 운영/지원 관점에서는 `--start-maximized`처럼 바로 운영 편의로 연결되는 옵션을 표준화합니다. 문서가 공식 파라미터로 올라온 시점이기 때문에, 조직 내부 런처/스크립트의 우회 코드를 걷어낼 명분이 생깁니다.[^11]

Firefox 162는 기능 릴리스처럼 보이지만, 실제로는 보안 공지(high 번들)와 Web Platform 런타임 변경, 그리고 엔터프라이즈 정책 표면이 동시에 움직인 릴리스입니다. 세 축을 따로 검증하면 반드시 빈 구멍이 생기고, 그 구멍은 배포 후 장애나 보안 사고로 되돌아옵니다. 한 번에 묶어 검증하는 게 비용을 줄이는 쪽입니다.

## 참고 자료

- [Firefox 162.0 Release Notes](https://www.firefox.com/en-US/firefox/162.0/releasenotes/)
- [Firefox 162 release notes for developers (MDN)](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/162)
- [MFSA 2026-136: Security Vulnerabilities fixed in Firefox 162](https://www.mozilla.org/en-US/security/advisories/mfsa2026-136/)
- [Firefox 162 release notes for enterprise admins](https://firefox-admin-docs.mozilla.org/release-notes/version/firefox-162/)
- [Firefox Enterprise 162.0 Release Notes](https://www.firefox.com/en-US/firefox/enterprise/162.0/releasenotes/)
- [AIControls policy reference](https://firefox-admin-docs.mozilla.org/reference/policies/aicontrols/)
- [Containers policy reference](https://firefox-admin-docs.mozilla.org/reference/policies/containers/)
- [FirefoxSuggest policy reference](https://firefox-admin-docs.mozilla.org/reference/policies/firefoxsuggest/)
- [Command Line Parameters (Firefox Source Docs)](https://source.firefox.dev/docs/browser/CommandLineParameters.html)
- [Enforce policies on Firefox for Enterprise](https://support.mozilla.org/en-US/kb/enforcing-policies-firefox-enterprise)
- [Firefox 161.0 Release Notes](https://www.firefox.com/en-US/firefox/161.0/releasenotes/)
- [Firefox 159 조직 배포: 기능보다 중요한 변화 포인트](https://daewooki.github.io/posts/firefox-159-enterprise-deployment-checklist/)
- [Firefox 157 Nova와 MFSA 동시 배포 런북](https://daewooki.github.io/posts/firefox-157-nova-mfsa-runbook/)
- [Firefox 160 배포를 위한 브라우저 업그레이드 계약 재작성](https://daewooki.github.io/posts/firefox-160-upgrade-contract/)
- [Firefox 161 배포 체크: 단축키 커스터마이즈가 정책·지원 티켓을 바꾸는 지점](https://daewooki.github.io/posts/firefox-161-enterprise-shortcut-policies/)

[^1]: <https://www.firefox.com/en-US/firefox/162.0/releasenotes/>
[^2]: <https://www.mozilla.org/en-US/security/advisories/mfsa2026-136/>
[^3]: <https://www.firefox.com/en-US/firefox/161.0/releasenotes/>
[^4]: <https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/162>
[^5]: <https://firefox-admin-docs.mozilla.org/release-notes/version/firefox-162/>
[^6]: <https://firefox-admin-docs.mozilla.org/reference/policies/aicontrols/>
[^7]: <https://firefox-admin-docs.mozilla.org/reference/policies/containers/>
[^8]: <https://firefox-admin-docs.mozilla.org/reference/policies/firefoxsuggest/>
[^9]: <https://www.firefox.com/en-US/firefox/enterprise/162.0/releasenotes/>
[^10]: <https://support.mozilla.org/en-US/kb/enforcing-policies-firefox-enterprise>
[^11]: <https://source.firefox.dev/docs/browser/CommandLineParameters.html>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
