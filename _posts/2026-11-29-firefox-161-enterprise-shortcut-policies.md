---
title: "Firefox 161 배포 체크: 단축키 커스터마이즈가 정책·지원 티켓을 바꾸는 지점"
description: "Firefox 161의 단축키·탭 그룹·built-in VPN 변화가 조직 배포에서 어떤 지원 비용으로 전환되는지 점검합니다."
date: 2026-11-29 15:40:07 +0900
categories: ["News", "Web"]
tags: ["firefox", "enterprise-deployment", "keyboard-shortcuts", "tab-groups", "ip-protection", "helpdesk"]
render_with_liquid: false
---

2026년 11월 24일에 Firefox 161.0이 Release 채널에 제공됐습니다[^1]. 릴리스 노트의 문장만 보면 “URL을 단축키로 복사”, “탭 그룹을 앱 메뉴에 노출”, “built-in VPN을 사이트별로 on/off”, “Classic themes 섹션 추가” 정도로 보입니다. 그런데 조직 배포 관점에서는 이 네 가지가 한 덩어리로 묶여 **정책 문서의 표준화 난이도**와 **헬프데스크 티켓 분류**를 동시에 흔듭니다.

특히 “단축키 커스터마이즈”는 사용자 경험 개선으로 끝나지 않습니다. 조직 표준 단축키가 있는 환경(예: 콜센터, 디자인팀, IDE/단축키 충돌이 잦은 개발 조직, 키보드 레이아웃이 혼재한 글로벌 조직)에서는, 단축키가 “바뀔 수 있다”는 사실 자체가 운영 모델을 바꿉니다. 가이드를 “외워라”에서 “어떻게 고정하고, 어떻게 예외를 처리하는가”로 재작성하게 되고, 지원 티켓도 “왜 안 돼요”에서 “왜 제 것만 달라요”로 이동합니다.

이 글은 기능 소개가 아니라, Firefox 161을 이번 주(기준 시각: 2026-11-29 KST)에 조직 배포 파이프라인에 태우는 입장에서 실제로 터지는 지점을 중심으로 점검 포인트를 정리한 것입니다. 과거 버전에서 다뤘던 계약/런북/배포 파이프라인 원칙은 반복하지 않고, 161에서 달라진 지원 비용 변수만 다룹니다. 맥락이 필요한 부분은 예전 글로 연결합니다.

- [Firefox 159 조직 배포: 기능보다 중요한 변화 포인트](https://daewooki.github.io/posts/firefox-159-enterprise-deployment-checklist/)
- [Firefox 160 배포를 위한 브라우저 업그레이드 계약 재작성](https://daewooki.github.io/posts/firefox-160-upgrade-contract/)

---

## Firefox 161에서 ‘지원 비용 변수’가 된 항목들

Firefox 161의 사용자-facing 변화 중, 조직 배포에서 의미가 큰 것은 다음 네 가지입니다.

1) **Copy current tab URL 단축키(기본 미할당)**

Firefox 161은 “현재 탭 URL을 키보드 단축키로 복사”할 수 있게 했고, 기본 단축키는 지정돼 있지 않아 사용자가 직접 조합을 정하도록 했습니다[^1]. 여기서 핵심은 “기본값이 없다”는 점입니다. 사용자별/팀별로 자연스럽게 파편화가 생길 조건을 브라우저가 제공한 셈입니다.

2) **탭 그룹이 앱 메뉴에 노출**

탭 그룹이 앱 메뉴에 “목록으로” 등장했습니다[^1]. 이건 UX 개선처럼 보이지만, 지원 관점에서는 “탭 그룹이 브라우저 데이터/세션 복구와 연결된 오브젝트”라는 사실이 더 많이 노출된다는 의미입니다. 결과적으로 사용자는 탭 그룹을 “기능”이 아니라 “업무 데이터”로 인식하기 시작합니다.

3) **Classic themes 섹션(Proton/OLED/solid colors)**

Add-ons Manager의 Themes 페이지에 Classic themes 섹션이 추가됐고 Proton theme(과거 디자인), OLED theme, 단색 테마들이 묶여서 보입니다[^1]. 조직에서 이 항목은 접근성(대비), 캡처/가이드 문서의 스크린샷 정합성, 내부 교육 자료의 유지 비용으로 이어집니다.

4) **built-in VPN의 사이트별 on/off(website rules)**

built-in VPN이 “특정 사이트에서는 켜고/끄는” 형태로 진화했습니다[^1][^2]. 이건 보안팀/네트워크팀이 기대하는 VPN(회사 VPN, ZTNA, proxy, DLP)이랑 용어가 충돌하기 쉬워서, 오해가 곧 티켓이 됩니다.

추가로 “enterprise admin이 체감하는 변경”은 Firefox admin docs의 엔터프라이즈 릴리스 노트에도 있습니다. Firefox 161에서는 `RelaunchRequired`, `WebsiteFilter`, `AllowedDomainsForApps` 같은 정책 기능의 버그 수정이 포함됐습니다[^3]. 겉으로는 사소하지만, 이런 건 “정책을 써도 가끔 새는 구멍”을 막아 주는 쪽이라 운영 비용을 떨어뜨립니다.

---

## 단축키 커스터마이즈: ‘가능해졌다’가 아니라 ‘표준화가 흔들린다’

Firefox의 단축키 커스터마이즈 자체는 147부터 실험적 기능으로 제공돼 왔고(`about:keyboard`), Mozilla Support에서도 “experimental feature”라고 명시합니다[^4]. 그래서 “161에서 갑자기 생긴 기능”은 아닙니다.

그런데 161에서 이 기능이 조직 배포 관점에서 더 민감해진 이유는, 릴리스 노트가 사용자에게 명시적으로 “단축키로 URL 복사가 가능하고, 기본은 비어 있으니 네가 정해라”라고 안내했기 때문입니다[^1]. 기능이 존재한다는 것과, “업무 플로우에 직접 연결되는 액션”이 사용자 선택으로 열렸다는 것은 다릅니다.

조직 표준화 입장에서 단축키는 대개 다음 세 층위로 관리됩니다.

- OS 전역 단축키(예: macOS App Shortcuts, Windows IME/보조기능, Linux DE 단축키)
- 애플리케이션 단축키(브라우저 자체)
- 애플리케이션 내부 확장/웹앱 단축키(extensions, SaaS 앱)

Firefox 161의 변화는 두 군데에서 동시에 들어옵니다.

1) Firefox 내부: `about:keyboard`에서 수십 개 단축키를 변경/삭제/리셋 가능[^4]
2) macOS 외부: Firefox 161부터는 macOS System Settings에 정의된 “App Shortcuts”가 Firefox 내장 단축키보다 우선하는 동작이 관찰됩니다(정확히는, Firefox 161부터 해당 단축키를 “respect”한다고 Bugzilla에서 설명합니다)[^5].

이 조합이 생기면 지원 티켓이 이렇게 바뀝니다.

- 이전: “Ctrl+L이 주소창 포커스가 안 돼요” → 대부분 확장/웹앱 충돌, OS 단축키 충돌로 끝
- 이후: “저는 Ctrl+Shift+C가 다르게 동작해요 / 팀원은 되는데 저는 안 돼요” → 사용자별 커스터마이즈/OS App Shortcut/프로필 이동/동기화 여부까지 확인해야 함

그리고 단축키는 한번 파편화되면, 되돌리는 비용이 큽니다. 사용자 경험상 “내가 만든 단축키”는 개인 생산성 자산처럼 취급되기 때문에, 어느 순간부터 헬프데스크가 “표준으로 돌아오세요”라고 말하기 어려워집니다.

이 지점에서 조직이 결정해야 하는 건 “허용/차단”이 아니라, 아래 두 문장 중 어느 운영 모델을 택할지입니다.

- 모델 A: 단축키 커스터마이즈를 업무 최적화 수단으로 인정하고, 조직 표준/예외/이관 방식을 문서화한다.
- 모델 B: 단축키 커스터마이즈를 지원 범위 밖으로 두고, 재현 불가 티켓을 줄이기 위해 변경을 억제한다(예: 설정 접근 제한, 표준 프로필 강제 등).

---

## 단축키 표준화가 필요한 조직에서 체크해야 할 세 가지 레이어

### 1) `about:keyboard`는 “기능”이 아니라 “프로필 데이터”다

Mozilla Support 문서가 말하는 단축키 커스터마이즈는 `about:keyboard` 페이지 기반입니다[^4]. 즉, 배포 관점에서는 “설정 UI”가 아니라 “프로필 안의 상태”로 봐야 합니다.

이걸 정책으로 1:1 매핑해서 강제할 수 있느냐는 별개의 문제입니다. Firefox enterprise policy는 브라우저 동작/보안/기능 노출을 제어하는 데 강하지만, 사용자별 단축키 매핑까지 커버하는지(그리고 어떤 스키마로 커버하는지)는 공식적으로 한 문장으로 정리돼 있지 않습니다. 그래서 현실적인 운영은 대개 다음 두 갈래 중 하나로 흘러갑니다.

- 표준 프로필(또는 표준 설정 번들)을 만들어서 “최초 실행 시”에 주입
- 사용자에게는 자유를 주되, 헬프데스크는 “표준 단축키는 이 문서 기준이고, 개인 커스터마이즈는 지원 범위 밖”으로 명확히 선 긋기

둘 다 장단점이 있습니다. 첫 번째는 배포 자동화가 가능하지만, 사용자 반발이 크고 “개인 생산성”을 빼앗는 느낌이 됩니다. 두 번째는 반발이 적지만 티켓의 재현성이 떨어집니다.

내 경험상, 조직의 업무 성격이 단축키 의존이 큰 편(개발자/디자이너/상담)이라면 모델 A로 가는 편이 총 지원 비용이 낮았습니다. 이유는 단순합니다. 어차피 사용자들은 커스터마이즈를 하게 돼 있고, 그 결과가 티켓으로 돌아옵니다.

### 2) macOS는 161부터 “OS 쪽 단축키가 브라우저를 덮는다”

Firefox 161부터 macOS의 System Settings > Keyboard > Keyboard Shortcuts > App Shortcuts에 정의된 단축키가 Firefox 내장 단축키보다 우선될 수 있다는 설명이 Bugzilla에 올라와 있습니다[^5]. 실제로 `Cmd+W`가 동작하지 않는 케이스가 “Firefox 업데이트 후 발생”으로 보고됐고, 원인은 OS 쪽에 “Close Tab”이 다른 키로 바인딩돼 있었기 때문이라고 정리됩니다.

조직 입장에서는 여기서부터 난이도가 급상승합니다.

- Firefox가 망가진 게 아니라, OS의 per-app shortcut이 오래전에 설정돼 있었는데 이제야 효력이 생김
- 동일 사용자라도 기기 마이그레이션/백업 복원/MDM 프로파일/개인 설정 동기화에 따라 OS 단축키 상태가 다름
- 따라서 “Firefox 버전만 맞추면 동일 동작”이라는 기대가 깨짐

이 변화는 특히 macOS를 BYOD로 허용하는 조직에서 티켓을 늘립니다. “Firefox 161 업데이트 이후 단축키가 바뀌었다”는 내용이 들어오면, 브라우저 설정만 보지 말고 OS App Shortcuts까지 조사해야 합니다.

### 3) URL copy 단축키는 ‘표준화 싸움’의 도화선이다

Firefox 161 릴리스 노트는 “현재 탭 URL 복사 단축키”를 도입하면서, 기본값은 비어 있고 사용자가 직접 정한다고 안내합니다[^1].

조직에서 URL 복사는 생각보다 민감합니다.

- CRM/티켓 시스템에 URL을 붙여 넣는 행위가 업무 플로우의 핵심인 조직이 많음
- URL 복사 단축키는 브라우저/OS/스크린 캡처 도구/패스워드 매니저 단축키와 충돌이 잦음
- 충돌이 나면 사용자는 “내가 뭔가를 잘못 눌렀다” 정도로만 인식하고, 장기적으로 생산성이 떨어지다가 어느 순간 폭발해 티켓이 됨

따라서 표준화가 필요한 조직이라면, 다음 중 하나는 반드시 해야 합니다.

- (허용할 경우) “조직 권장 URL copy 단축키”를 정하고, 충돌 리스트(Teams, Slack, Zoom, 1Password 류, IDE, 스크린샷 도구)와 함께 문서화
- (허용하지 않을 경우) 커스터마이즈 자체를 “지원 범위 밖”으로 정의하고, 표준 단축키 목록을 고정

---

## 조직 배포에서 단축키를 다루는 현실적인 실행 단위

여기서 “정책” 얘기를 하면 흔히 Group Policy(Windows)나 MDM(macOS)을 바로 떠올리는데, Firefox 쪽 정책은 결국 JSON으로 귀결되는 경우가 많습니다. Firefox admin docs는 정책을 `policies.json` 또는 GPO/Intune/macOS profile로 적용할 수 있다고 정리합니다[^6].

다만 단축키 표준화는 Firefox enterprise policy의 영역이라기보다는 “프로필 데이터 관리” 영역에 가깝고, 이 부분은 조직이 원하는 수준의 강제력이 항상 나오지 않습니다. 그래서 실제로는 아래 단위로 운영 모델을 쪼개야 합니다.

1) **브라우저 기능 노출 제어(정책으로 해결)**
- 예: built-in VPN 같은 기능을 아예 숨기거나 사용 불가로 만들어 혼란을 줄이기

2) **프로필 데이터 표준화(배포 번들로 해결)**
- 예: 첫 실행 전 표준 프로필 템플릿 주입, 또는 특정 파일/설정 동기화

3) **헬프데스크 분기(지원 프로세스로 해결)**
- 예: “단축키가 다르다” 티켓이 들어왔을 때, 재현과 복구를 어디까지 해줄 것인지 정의

이 중 161에서 즉시 효과를 내는 건 1)과 3)입니다. 단축키 자체를 정책으로 잠그기보다, “단축키 커스터마이즈가 만들어낼 티켓을 어떻게 분류할지”를 먼저 정하는 게 보통 더 싸게 먹힙니다.

헬프데스크용 최소 체크리스트를 텍스트로 박아두면 다음과 같습니다.

- macOS인가? 그러면 OS App Shortcuts를 먼저 본다[^5].
- 사용자가 `about:keyboard`를 건드렸는가? Reset all shortcuts로 복구 가능한가[^4].
- 최신 버전 동일 증상인가? (161 이후에만 재현되는지)
- 팀 표준 단축키 문서가 있는가? 없다면 일단 “표준”이라는 말 자체를 티켓에서 빼야 한다.

---

## 탭 그룹: 앱 메뉴 노출이 만든 티켓의 성격 변화

Firefox 161은 탭 그룹을 앱 메뉴에 노출했습니다[^1]. 동시에 “탭 그룹이 존재하지 않을 때 세션 복원에서 일부 탭이 복원되지 않던 문제”를 수정했다고 릴리스 노트에 적었습니다[^1].

이 두 문장이 합쳐지면 조직 지원에서 중요한 포인트가 나옵니다.

- 탭 그룹은 단순 UI가 아니라 세션 복원(업무 복구)과 연결됨
- 앱 메뉴에 노출되면서 사용자들이 탭 그룹을 더 자주 생성/사용/복구하려고 시도함

Mozilla Support 문서 기준으로 탭 그룹은 드래그로 만들고, 이름/색상 지정이 가능하며, 그룹이 접혔을 때 hover로 프리뷰가 뜨는 식으로 동작합니다[^7]. 이 기능이 조직에 들어오면, 지원 티켓이 다음 방향으로 변합니다.

- “탭이 없어졌어요”가 “그룹이 없어졌어요”로 바뀜
- “세션 복구가 안 돼요”가 “그룹 복구가 안 돼요”로 바뀜
- 스크린샷/녹화 기반 가이드가 “탭 바”만 설명하면 부족해짐(앱 메뉴에서 그룹 접근 가능)

그리고 탭 그룹은 사용자 교육이 잘못되면, 오히려 사고를 냅니다.

- 사용자가 “그룹 해제”를 “그룹 삭제”로 오해
- 그룹이 업무 단위로 굳어지면, 브라우저 프로필 장애가 곧 업무 데이터 손실로 인식됨

탭 그룹을 조직 표준 기능으로 허용할지 여부는 “기능 선호”가 아니라 “업무 복구 책임”의 문제입니다. 허용한다면 최소한 아래 항목은 정책 문서(또는 헬프데스크 매뉴얼)에서 정의해야 합니다.

- 탭 그룹이 프로필에 종속되는지(대체로 그렇다고 사용자는 받아들임)
- 프로필 초기화/재생성 시 탭 그룹이 어떻게 되는지
- 세션 복원/프로필 마이그레이션을 지원 범위로 볼지

탭 그룹 자체의 UX는 좋아졌지만, 앱 메뉴 노출은 “사용자는 이제 이걸 핵심 기능으로 쓴다”는 신호입니다. 신호를 무시하면 지원팀이 비용을 냅니다.

---

## Classic themes: 테마 다양화는 문서/지원의 파편화다

Firefox 161은 Add-ons Manager의 Themes 페이지에 Classic themes 섹션을 추가했고, Proton theme, OLED theme, solid-colored themes를 제공한다고 적었습니다[^1].

조직에서 테마는 보통 “취향”으로 분류되지만, 실제로는 다음 비용이 발생합니다.

1) 교육 자료/가이드 스크린샷 유지 비용
- 브라우저 UI는 테마/밀도/사이드바/vertical tabs 같은 옵션에 따라 화면이 크게 달라집니다.
- Classic themes 섹션은 사용자가 테마 설정을 더 쉽게 바꾸게 만들고, 결과적으로 “가이드와 내 화면이 다르다” 티켓을 늘립니다.

2) 접근성/대비 관련 이슈
- OLED theme 같이 극단적인 대비는 사용자에게는 장점이지만, 조직 표준 색상/로고/내부 웹앱 CSS와 충돌할 수 있습니다.
- QA가 UI 캡처 비교(픽셀 단위) 같은 것을 한다면, 테마 차이는 곧 false-positive를 만들 수 있습니다.

3) “Firefox가 바뀌었다”는 인식 강화
- 161은 기능이 여러 개 한꺼번에 들어왔고(단축키/탭 그룹/테마/VPN), 테마가 바뀌면 사용자는 그것을 “업데이트가 컸다”로 인식합니다.
- 업데이트가 컸다는 인식은 곧 “업무 장애와 연관”되기 쉬워서, 실제 장애와 무관한 문의도 늘어납니다.

테마는 정책으로 제한할 수도 있고(혹은 extension 설치를 제어), 그냥 풀어둘 수도 있습니다. 중요한 건 “테마 변경”을 지원 티켓의 분류 코드에 넣어두는 겁니다. 그래야 2주 뒤에 티켓 통계를 보고 “업데이트 후 문의 증가”를 기능별로 나눌 수 있습니다.

---

## built-in VPN: 보안 오해를 줄이는 게 배포의 핵심이다

### 1) built-in VPN은 ‘회사 VPN’이 아니다

Mozilla Support는 built-in VPN을 “브라우저 트래픽을 secure proxy server로 라우팅해 IP를 마스킹”하는 기능이라고 설명하면서, Mozilla VPN(별도 앱)과 구분합니다. 특히 “Mozilla VPN은 device 전체를 보호하지만, built-in VPN은 Firefox에서 발생한 트래픽만 마스킹한다”라고 명시합니다[^8].

조직에서 이 문장이 중요한 이유는 단 하나입니다. 사용자는 VPN이라는 단어를 보면 보안 범위를 과대평가합니다.

- “VPN 켰으니 회사 보안 정책을 만족한다”
- “VPN 켰으니 회사 네트워크에서 안전하다”
- “VPN 켰으니 DLP/프록시를 우회해도 된다/안 걸린다”

이런 오해는 기술적 사실과 무관하게 지원 티켓을 만들고, 더 나쁘면 보안 사고 보고서에 등장합니다. 따라서 조직 배포 관점에서는 기능 자체보다 “단어 충돌”을 먼저 처리해야 합니다.

내가 운영 문서에서 쓰는 방식은 간단했습니다.

- 회사 VPN: corporate network access(업무망 접속)
- Firefox built-in VPN: browser IP masking feature

같은 VPN이라는 용어를 공유하지 않게 만드는 게 우선입니다.

### 2) progressive rollout, region 제한, 계정 로그인: “왜 나는 안 보이냐” 티켓의 삼종 세트

built-in VPN은 progressive rollout으로 단계적으로 제공되며, selected regions에만 제공되고, Mozilla account 로그인도 필요하다고 Support 문서에 적혀 있습니다[^8]. 또한 50GB 월간 데이터 제한이 있다는 점도 문서에 명시돼 있습니다[^8].

즉, 조직에서 built-in VPN을 허용하든 차단하든, 어떤 사용자는 보일 것이고 어떤 사용자는 안 보일 수 있습니다. 이 불균일성이 지원 티켓을 만듭니다.

- “동료는 보이는데 나는 없어요”
- “집에서는 보이는데 회사에서는 없어요”
- “어제는 됐는데 오늘은 50GB 제한 걸렸어요”

조직이 built-in VPN을 공식 지원하지 않는다면, 이 기능을 “불균일하게 보이는 상태”로 두면 곤란합니다. 보이기 시작하는 순간 문의가 들어오고, 문의를 받는 순간 조직은 이미 간접 지원을 하는 셈입니다.

### 3) 엔터프라이즈 환경에서는 ‘원천 차단’이 오히려 문서 비용을 줄인다

Support 문서에는 “Enterprise note: This feature is not available in enterprise environments and is not being rolled out to users with enterprise policies”라고 명시돼 있습니다[^8]. 또한 수동 enable을 막기 위해 `BlockAboutConfig` 정책을 언급하고, built-in VPN 자체를 비활성화하려면 `IPProtectionAvailable` 정책을 쓰라고 안내합니다[^8].

`IPProtectionAvailable`은 Firefox admin docs의 정책 레퍼런스에도 “Prevent the built-in VPN from being available to users”로 정리돼 있고, `false`로 설정하면 사용 불가가 됩니다[^9].

이 지점이 Firefox 161의 사이트별 VPN 규칙(website rules)과 맞물립니다. Firefox 161부터는 built-in VPN에서 “Always on/Always off” website rules가 제공된다고 Mozilla Connect가 설명합니다[^2].

조직 입장에서는 이 기능이 잘못 알려질 위험이 큽니다.

- 사용자가 “은행/업무 사이트만 VPN always on” 같은 규칙을 만든다
- 그런데 enterprise 네트워크/프록시/인증서/SSO/접근통제가 있는 환경에서 VPN 토글이 예외 상황을 만든다
- 그 예외 상황이 “업무 사이트 접속이 안 된다” 티켓이 된다

게다가 Connect 글에는 “VPN이 규칙 적용이 깨질 때 rules를 모두 pause하는 동작(Continue without VPN 등)이 있고, 이건 blunt fix라 개선 예정”이라는 설명도 있습니다[^2]. 이런 종류의 동작은 헬프데스크에서 재현이 어려워서 비용이 커집니다.

정리하면, 조직이 built-in VPN을 지원/허용할 생각이 없다면 161에서 더더욱 “보이기 전에 차단”이 맞는 선택이 됩니다. 반대로 허용할 생각이 있다면, 이제는 단순 on/off가 아니라 website rules(Always on/off)까지 포함한 보안/지원 가이드를 써야 합니다.

### 4) 예시: `policies.json`으로 built-in VPN을 확실히 차단하는 최소 구성

아래는 “built-in VPN은 조직에서 지원하지 않는다”는 전제를 코드로 고정하는 예시입니다. 핵심은 `IPProtectionAvailable: false`로 기능 자체를 unavailable로 만드는 것입니다[^9]. 그리고 Support 문서가 언급하듯 `BlockAboutConfig`를 사용하면 사용자 수동 enable 시도를 더 줄일 수 있습니다[^8].

`policies.json` 배치는 Firefox admin docs의 정책 구성 가이드를 따릅니다[^6].

```json
{
  "policies": {
    "IPProtectionAvailable": false,
    "BlockAboutConfig": true
  }
}
```

이 정도만 해도, 161의 per-site website rules 같은 “사용자 설정 확장”이 조직 안에서 의미를 갖지 못하게 만들 수 있습니다.

---

## Firefox Enterprise 161 / Admin docs에서 확인되는 ‘운영 관점’ 수정들

Firefox 161의 엔터프라이즈 릴리스 노트(관리자용)에는 정책 기능의 버그 수정이 올라와 있습니다[^3]. 내가 눈여겨보는 건 다음 세 가지였습니다.

1) `RelaunchRequired` 알림 노출 타이밍
- “relaunch notification이 이미 열려 있던 창에만 뜨고, 나중에 열린 창에는 뜨지 않던 문제”가 수정됐다고 되어 있습니다[^3].
- 조직 배포에서 “재시작 강제/데드라인”은 UX 마찰의 핵심인데, 알림이 일관되게 뜨지 않으면 사용자는 랜덤 장애로 받아들입니다.

2) `WebsiteFilter`의 URL 정규화
- `WebsiteFilter`의 `Block`/`Exceptions` 패턴이 percent-encoding이나 repeated slashes가 있는 path에서 매칭 실패할 수 있었고, 이제 URL을 normalize한 후 매칭한다고 적혀 있습니다. 또한 “패턴은 normalize하지 않으니 unencoded로 쓰라”는 구체적인 예시가 같이 있습니다[^3].
- 이건 보안팀이 URL 차단 정책을 썼는데 “어떤 URL은 뚫린다” 같은 케이스로 티켓이 터지는 유형을 줄여 줍니다.

3) `AllowedDomainsForApps`와 trailing dot
- Google host 뒤에 trailing dot이 붙은 케이스(`mail.google.com.`)에서 restriction이 적용되지 않던 문제를 수정했다고 되어 있습니다[^3].
- 이런 류는 실제 공격/우회와 직접 연결될 수도 있어서, 단순 버그 픽스가 아니라 정책 신뢰성 개선으로 봅니다.

또 한 가지, Firefox admin docs 전체 릴리스 노트에는 “프로필이 enterprise policy로 관리되는지 여부를 baseline telemetry ping의 `policies.is_enterprise`로 보고한다”는 변경이 명시돼 있습니다[^10]. 이건 조직 내부에서 “정책 적용 여부 확인”을 자동화하는 쪽으로 활용 여지가 있습니다. 텔레메트리를 조직에서 어떻게 다루는지는 별도 논의가 필요하지만, 최소한 “관리 상태가 더 명시적으로 표면화된다”는 점은 지원팀에도 영향을 줍니다.

---

## Firefox 161 Enterprise 빌드의 ‘계정 버튼 항상 숨김’과 VPN/지원의 연결

Firefox Enterprise 161.0 릴리스 노트에는 “Firefox account 버튼(툴바)과 앱 메뉴의 account row가 항상 hidden이며, `identity.fxaccounts.toolbar.enabled`가 locked off”라는 변경이 들어 있습니다[^11].

이건 built-in VPN과 바로 연결됩니다. Support 문서상 built-in VPN은 Mozilla account 로그인이 필요합니다[^8]. 조직에서 Enterprise 빌드를 쓰는 경우(혹은 Enterprise 관리 하에 account 노출이 제한되는 경우), 사용자는 다음 식으로 오해하기 쉽습니다.

- “built-in VPN을 쓰려면 계정 로그인하라는데, 계정 버튼이 없다”
- “회사에서 기능을 막았다”
- “Firefox가 버그다”

결론적으로 지원팀은 “계정 기능이 숨겨진 것이 정상인 배포”와 “built-in VPN이 rollout/region/정책 때문에 없는 것”을 구분해서 설명해야 합니다. 기능 자체를 차단하는 전략(`IPProtectionAvailable: false`)을 택하면 이 설명 비용이 크게 줄어듭니다[^9].

---

## Web 개발/테스트 관점: 161의 플랫폼 변화가 ‘브라우저 지원 정책’에 주는 잔잔한 파문

이 글의 중심은 엔터프라이즈 배포이지만, 도메인을 Web로 잡은 이상 161의 개발자 변경도 “조직 지원 비용”에 연결되는 지점만 짚고 넘어가는 게 맞습니다.

Firefox 161의 개발자 릴리스 노트(MDN)에는 SVG의 `referrerpolicy` 지원 확대, CSS `random()` 함수 지원 같은 변화가 들어 있습니다[^12]. 또 CSS Typed OM Level 1이 161에서 default로 enable될 계획이라는 글이 dev-platform 메일 아카이브와 외부 블로그(예: Igalia 블로그)에도 언급돼 있습니다[^13][^14].

조직 환경에서 이런 변화가 왜 “지원 비용”이 되느냐 하면, 다음 경로로 흘러가기 때문입니다.

- 사내 웹앱이 특정 브라우저 버전에서만 재현되는 UI 이슈를 낸다
- 사용자/헬프데스크는 먼저 “Firefox가 업데이트돼서”라고 결론을 낸다
- 실제 원인은 web platform 변화(혹은 테스트 코드의 브라우저 판별 분기)인 경우가 꽤 있다

Firefox 161에서 `random()` 같은 CSS 기능이 들어오면, 레이아웃 스냅샷 테스트(visual regression) 쪽에서 flakiness가 올라갈 수 있습니다. Typed OM default enable도 마찬가지로, 사내 프론트엔드 라이브러리나 polyfill이 “Firefox는 Typed OM이 없다”를 가정해 두고 있으면 분기가 꼬일 수 있습니다. 이런 것들은 개발팀이 기능 탐지(feature detection)로 고쳐야 하는데, 최초 티켓은 보통 헬프데스크로 들어옵니다.

즉, 161을 배포하는 주에 “브라우저 업데이트와 무관한 웹앱 티켓”이 늘어나는 건 자연스러운 현상입니다. 운영 모델이 성숙한 조직은 이걸 개인 경험담으로 처리하지 않고, 릴리스 주간에 웹앱팀과 브라우저 배포팀이 공동으로 triage하는 프로세스를 갖습니다. 이 원칙은 [Firefox 160 배포를 위한 브라우저 업그레이드 계약 재작성](https://daewooki.github.io/posts/firefox-160-upgrade-contract/)에서 이미 다뤘던 계약/에스컬레이션 흐름으로 연결됩니다.

---

## 반론과 회의론: “이게 왜 이슈냐”에 대한 현실적인 답

### “단축키 커스터마이즈는 147부터 있었는데, 161에서 새삼?”

맞습니다. 기능 자체는 147부터였고, 지금도 Support 문서에서는 experimental로 분류합니다[^4].

그런데 161은 (1) 릴리스 노트에 “URL copy 단축키(기본 미할당)”를 크게 걸어 사용자 행동을 유도했고[^1], (2) macOS에서 OS 단축키가 Firefox 단축키를 덮는 동작이 표면화된 시점입니다[^5].

조직 지원 비용은 “기능이 존재하느냐”보다 “사용자가 그 기능을 실제로 쓰기 시작하느냐”에 더 민감합니다.

### “built-in VPN은 enterprise 환경에 없다고 했으니 무시해도 되는 것 아닌가?”

Support 문서에 따르면 enterprise policies가 있는 사용자에게는 rollout되지 않는다고 되어 있습니다[^8]. 하지만 현장에서는 다음 케이스가 자주 나옵니다.

- 일부 조직은 전사 정책을 강하게 걸지 않고, 설치만 표준화하는 형태로 Firefox를 배포한다
- 개인 기기(BYOD)에서 회사 리소스를 쓰는 혼합 환경이 있다
- 팀 단위로만 정책이 걸려 있어 조직 내부가 불균일하다

이런 환경에서는 “기능이 안 나와야 정상”이라는 가정이 깨지면서 오히려 티켓이 늡니다. 그래서 무시가 아니라 “원천 차단 또는 공식 허용” 중 하나로 결정을 내려야 비용이 줄었습니다.

### “탭 그룹/테마는 사용자 취향이니 두면 된다”

두면 됩니다. 다만 그 결정의 대가로 문서 파편화와 “화면이 달라요” 티켓을 감당하게 됩니다. 특히 탭 그룹이 앱 메뉴에 노출되면서 사용자에게는 기능의 존재감이 커졌고[^1], 탭 그룹은 세션 복원/업무 복구 인식과 연결되기 쉽습니다.

---

## 앞으로 지켜볼 것: 161 이후 조직 배포에서 리스크가 커지는 방향

Firefox 161의 변화는 공통적으로 “사용자별 상태”를 강화합니다.

- 단축키: 기본값이 비어 있는 신규 액션이 생김[^1]
- 탭 그룹: 접근 경로가 늘어 기능 사용량이 증가할 가능성[^1][^7]
- built-in VPN: 사이트별 규칙(Always on/off)이 도입돼 설정 상태가 복잡해짐[^2][^8]

조직 지원 비용은 “상태 공간(state space)”에 비례해서 늘어납니다. 같은 증상이라도 원인이 달라지기 때문입니다.

따라서 161 이후에 지켜볼 포인트는 기능의 추가보다 다음입니다.

1) 단축키 커스터마이즈의 배포/이관 단위가 어떻게 안정화되는지
- 사용자 프로필 마이그레이션, OS 단축키 우선순위, 확장 단축키와의 충돌을 어디까지 표준화할지

2) built-in VPN의 enterprise 정책/가이드가 더 촘촘해지는지
- 이미 `IPProtectionAvailable` 같은 정책이 존재합니다[^9]. 161의 website rules가 들어오면서 “규칙의 sync/서브도메인 처리/예외 동작” 같은 이슈가 더 커질 수 있습니다[^2].

3) progressive rollout이 더 많아지는지
- 릴리스 노트에 “progressive roll out”이 반복되면, 조직은 버전 기반 테스트만으로는 동일 경험을 보장하기 어려워집니다[^1].

---

## 지금 배포에서 바로 반영해야 하는 점검표(정책/가이드/헬프데스크)

여기부터는 내가 실제로 배포 체크리스트에 넣는 항목을 161 기준으로 재구성한 것입니다. “해보세요”가 아니라 “이렇게 안 하면 어떤 티켓이 생긴다” 순서로 적습니다.

### 1) 헬프데스크 스크립트: 단축키 이슈 1차 분기 문장 고정

Firefox 161 이후 단축키 관련 티켓의 1차 분기 문장은 바뀌어야 합니다.

- (macOS) OS App Shortcuts에 Firefox 메뉴 항목 단축키가 지정돼 있으면 Firefox 기본 단축키가 동작하지 않을 수 있다[^5].
- (공통) `about:keyboard`에서 단축키를 변경/삭제했는지 확인하고, Reset all shortcuts로 복구할 수 있다[^4].

이 두 문장을 상담원이 그대로 읽어도 될 정도로 “정형화”해두면, 재현 불가 티켓의 평균 처리 시간이 내려갑니다.

### 2) URL copy 단축키: 표준을 정하지 않으면 3개월 뒤 비용을 낸다

Firefox 161은 URL copy 단축키를 제공하면서 기본값이 없다고 못 박았습니다[^1]. 이건 방치하면 사용자별로 제각각 생깁니다.

- 조직 표준을 정하면: 초기 문서 비용이 들지만, 장기적으로 “팀원 간 페어 작업/교육” 비용이 줄어듭니다.
- 조직 표준을 안 정하면: 초기 비용은 0이지만, 장기적으로 “내 단축키가 안 먹는다/바뀌었다” 티켓이 늘어납니다.

단축키는 한번 문화가 만들어지면 되돌리기 어렵습니다. 그래서 나는 보통 “정할 거면 빨리 정하고, 안 정할 거면 아예 지원 범위 밖으로 제외”로 이분화합니다.

### 3) 탭 그룹: 데이터로 인식되기 시작한 기능은 복구 책임이 생긴다

탭 그룹이 앱 메뉴에 노출되면서 사용자가 기능을 더 자주 발견할 수 있게 됐습니다[^1]. Support 문서만 봐도 탭 그룹은 이름/색상/미리보기 같은 “상태”를 갖습니다[^7].

그러면 사용자 심리에서 탭 그룹은 곧 업무 컨텍스트가 됩니다. 이걸 허용하는 순간, 프로필 장애/초기화/재설치가 “업무 데이터 손실”로 인식될 여지가 커집니다.

내 결론은 간단합니다.

- 탭 그룹을 허용한다면: 프로필 백업/복구의 지원 범위를 문서로 명시한다.
- 탭 그룹을 적극 안내하지 않을 거라면: 교육 자료에서 탭 그룹을 언급하지 않고, “지원하지 않는 사용자 상태”로 분류한다.

### 4) built-in VPN: 조직이 지원하지 않으면 `IPProtectionAvailable`로 끊는다

built-in VPN은 Firefox 트래픽만 마스킹하며 Mozilla VPN(디바이스 전체)과 다릅니다[^8]. 161에서 website rules가 들어오면서 상태가 더 복잡해졌습니다[^2].

조직이 이것을 공식 지원하지 않는다면, 정책으로 기능 자체를 unavailable로 만드는 게 문서/지원 비용이 가장 낮습니다[^9].

이 결정을 내리면 보안팀은 “브라우저 VPN” 오해를 줄일 수 있고, 지원팀은 “왜 내 Firefox에 VPN이 있어요/없어요” 같은 티켓을 줄일 수 있습니다.

### 5) admin docs의 정책 버그 픽스는 ‘조용히’ 반영한다

Firefox 161 엔터프라이즈 릴리스 노트의 `WebsiteFilter` 정규화 같은 수정은, 현장에서 “가끔 정책이 샌다” 류의 티켓을 줄입니다[^3]. 이런 건 기능 홍보는 안 되지만, 배포 파이프라인에서는 가치가 큽니다.

이런 픽스가 들어오는 버전에서는 “기능 변화 없는 보안/정책 신뢰성 릴리스”로도 배포 명분을 만들 수 있습니다. 특히 정책의 정확도 이슈는 운영 신뢰를 갉아먹기 때문에, 조용히 반영하는 게 맞습니다.

---

## 정리

Firefox 161(2026-11-24 Release)은 겉으로는 편의 기능이 늘어난 릴리스지만, 조직 배포에서는 “사용자별 상태”를 한꺼번에 확장한 릴리스입니다[^1].

- 단축키 커스터마이즈는 URL copy 같은 실무 액션이 들어오면서 표준화/지원 범위를 강제로 재정의하게 만들었고[^4], macOS에서는 OS App Shortcuts가 Firefox 단축키를 덮는 변화가 겹치면서 티켓 재현성을 더 낮췄습니다[^5].
- 탭 그룹은 앱 메뉴 노출로 사용량이 늘 가능성이 커졌고, 그 순간부터는 “업무 컨텍스트 데이터”로 인식되기 때문에 복구 책임과 맞물립니다[^7].
- built-in VPN은 161의 website rules로 더 복잡한 상태를 갖게 됐고[^2], 지원하지 않는 조직이라면 `IPProtectionAvailable`로 끊는 편이 문서/지원 비용이 낮습니다[^9].

161의 핵심은 “기능 추가”가 아니라 “지원 모델 선택을 미룰 수 없게 됐다”는 점입니다. 이 선택을 이번 주 배포 단계에서 끝내는 쪽이, 다음 분기 지원 비용을 예측 가능하게 만듭니다.

---

## 참고 자료
- [Firefox 161 release notes](https://www.firefox.com/en-US/firefox/161.0/releasenotes/)
- [Firefox Enterprise 161 release notes](https://www.firefox.com/en-US/firefox/enterprise/161.0/releasenotes/)
- [Firefox 161 release notes for enterprise admins](https://firefox-admin-docs.mozilla.org/release-notes/version/firefox-161/)
- [Firefox Release Notes for Enterprise](https://firefox-admin-docs.mozilla.org/release-notes/)
- [Configuring policies](https://firefox-admin-docs.mozilla.org/guides/policies-configuration/)
- [IPProtectionAvailable policy](https://firefox-admin-docs.mozilla.org/reference/policies/ipprotectionavailable/)
- [Use built-in VPN in Firefox](https://support.mozilla.org/en-US/kb/built-in-vpn)
- [Coming in Firefox 161: choose which websites always use the built-in VPN](https://connect.mozilla.org/t5/discussions/coming-in-firefox-161-choose-which-websites-always-use-the-built/td-p/147674)
- [Customize keyboard shortcuts in Firefox](https://support.mozilla.org/en-US/kb/customize-keyboard-shortcuts-firefox)
- [Tab groups in Firefox](https://support.mozilla.org/en-US/kb/tab-groups)
- [Bug 2097346: Cmd-W no longer closes a tab in 161.0 (aarch64) on macOS](https://bugzilla.mozilla.org/show_bug.cgi?id=2097346)
- [Firefox 161 release notes for developers (MDN)](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/161)
- [Intent to ship: CSS Typed OM Level 1 (dev-platform mail archive)](https://www.mail-archive.com/dev-platform%40mozilla.org/msg01931.html)
- [CSS Typed OM in Firefox: Ready to ride the trains](https://blogs.igalia.com/jvarga/css-typed-om-in-firefox-ready-to-ride-the-trains/)
- [Firefox 160 배포를 위한 브라우저 업그레이드 계약 재작성](https://daewooki.github.io/posts/firefox-160-upgrade-contract/)
- [Firefox 159 조직 배포: 기능보다 중요한 변화 포인트](https://daewooki.github.io/posts/firefox-159-enterprise-deployment-checklist/)

[^1]: <https://www.firefox.com/en-US/firefox/161.0/releasenotes/>
[^2]: <https://connect.mozilla.org/t5/discussions/coming-in-firefox-161-choose-which-websites-always-use-the-built/td-p/147674>
[^3]: <https://firefox-admin-docs.mozilla.org/release-notes/version/firefox-161/>
[^4]: <https://support.mozilla.org/en-US/kb/customize-keyboard-shortcuts-firefox>
[^5]: <https://bugzilla.mozilla.org/show_bug.cgi?id=2097346>
[^6]: <https://firefox-admin-docs.mozilla.org/guides/policies-configuration/>
[^7]: <https://support.mozilla.org/en-US/kb/tab-groups>
[^8]: <https://support.mozilla.org/en-US/kb/built-in-vpn>
[^9]: <https://firefox-admin-docs.mozilla.org/reference/policies/ipprotectionavailable/>
[^10]: <https://firefox-admin-docs.mozilla.org/release-notes/>
[^11]: <https://www.firefox.com/en-US/firefox/enterprise/161.0/releasenotes/>
[^12]: <https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/161>
[^13]: <https://www.mail-archive.com/dev-platform%40mozilla.org/msg01931.html>
[^14]: <https://blogs.igalia.com/jvarga/css-typed-om-in-firefox-ready-to-ride-the-trains/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
