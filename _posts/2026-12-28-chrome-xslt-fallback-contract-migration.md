---
title: "Chrome 160의 XSLT 중단: 레거시 XML을 폴백 계약으로"
description: "브라우저 XSLT 제거는 레거시 콘솔·리포팅·장비 UI를 바로 멈춥니다. 의존 구간을 탐지하고, OT/Policy/대체 변환의 선택 기준을 정리합니다."
date: 2026-12-28 11:35:53 +0900
categories: ["Web", "Chrome"]
tags: ["chrome", "xslt", "xml", "origin-trial", "enterprise-policy", "migration"]
render_with_liquid: false
---

## Chrome 160에서 터지는 게 아니라, 이미 Chrome 158에서 멈췄다
현장에서 혼동이 가장 많이 나는 지점부터 정리합니다. Chromium 계열 브라우저에서 클라이언트 사이드 XSLT는 “제거(removal)”가 아니라 “Stable에서 동작 중단” 형태로 먼저 들어왔습니다. Chrome for Developers 문서의 타임라인 기준으로 **Chrome 158 (2026-11-17)** 부터 Stable에서 XSLT가 기본적으로 동작하지 않습니다(Origin Trial 또는 Enterprise Policy 참여자만 예외).[^1]

- 제거 대상은 두 가지입니다.
  - JavaScript API인 `XSLTProcessor`
  - XML processing instruction인 `<?xml-stylesheet type="text/xsl" ...?>`

이건 Chrome 160에 “새로” 생긴 이슈라기보다, 조직이 업데이트/핀ning/Extended Stable/ChromeOS 지연 등으로 인해 **처음 체감하는 마일스톤이 160일 가능성이 높다**에 가깝습니다.

Chrome 160 자체는 Scheduled Stable Release가 **2027-01-05**로 잡혀 있습니다.[^2] 그리고 2026년 12월 초/중순에는 Early Stable로 일부 사용자에게 이미 160이 흘러 들어가고 있습니다(Desktop Early Stable).[^3]

요약하면, 2026-12-28 KST 시점(지금)에서:

- ChromeOS Stable은 2026-12-18 업데이트 기준 Browser version 158을 포함합니다. 즉, Chromebook 쪽은 이미 영향권에 들어왔습니다.[^4]
- Desktop은 대다수가 Stable 159를 쓰고 있어도, Early Stable로 160을 받는 소수가 존재합니다.[^3]
- “XSLT가 언제 끊기느냐”는 관점에서는 160이 아니라 158이 분기점입니다.[^1]

이 글의 관점은 그래서 이렇게 잡습니다.

1) Chrome 160 배포를 계기로 레거시 XML 파이프라인을 전수 조사(탐지)해서 업무 중단으로 번지는 구간을 잡아낸다.

2) 단기 연명 수단(Origin Trial / Enterprise Policy)을 “연장선”이 아니라 **폴백 계약(fallback contract)** 으로 재정의해, 브라우저 기능에 기대던 렌더링 책임을 명시적으로 애플리케이션/서버로 가져온다.

## 왜 XSLT를 끊나: “옛 표준”이 아니라 “방치된 C 코드 + 공격면” 문제
Chrome Enterprise 쪽 릴리스 노트와 Blink intent에서 반복되는 논리는 대체로 같습니다.

- 브라우저가 구현하는 XSLT는 XSLT 1.0(1999 표준)에 멈춰 있고, 웹 개발의 주류에서 밀려나 유지보수/검증 강도가 낮다.
- Chromium은 브라우저 내 XSLT에 `libxslt`를 사용해왔고, 오래된 C 코드베이스 특성상 메모리 안전 취약점 위험이 크다.
- “희귀 기능 + 높은 위험” 조합이라면 브라우저가 안고 갈 이유가 약하다.

Chrome Enterprise 릴리스 노트는 `libxslt`의 유지보수/보안 스크러티니가 낮은 상태에서 공격면이 된다는 점을 직접적으로 언급합니다.[^5] Blink-dev의 intent 스레드도 같은 맥락에서 “libxslt가 한동안 unmaintained였고, 공격면이며, 사용률이 낮다”는 논리를 깔고 갑니다.[^6]

Chrome for Developers 문서도 “더 안전한 브라우저를 위해 제거한다”를 제목부터 박아두고 있고, Stable에서 멈추는 시점(2026-11-17)과 Origin Trial/Enterprise Policy가 유지되는 종료점(Chrome 176)을 명시합니다.[^1]

여기서 중요한 결론이 하나 나옵니다.

클라이언트 사이드 XSLT는 “언젠가 다시 돌아올 기능”이 아니라, **브라우저 엔진들이 합의해 내려놓는 기능**입니다. “Chrome만의 변덕”으로 취급하고 버티면 비용만 늡니다.[^5]

## 조직 내 XSLT 의존 구간을 탐지하는 방법: 코드만 보면 절반만 잡힌다
XSLT 의존은 특성이 좀 독특합니다.

- “서비스 코드”에서 직접 쓰는 경우도 있지만,
- 사내 레거시 콘솔(서드파티 포함), 리포팅 페이지, 네트워크 장비/보안 장비 UI, 제품 매뉴얼 XML(사내 포털에 올린 문서), RSS/Atom 피드 뷰 같은 곳에서 숨어 있습니다.
- 프론트 코드가 아니라 “XML 응답의 processing instruction” 형태로 존재하면, 앱 소스 저장소 grep만으로는 놓칩니다.

탐지(Discovery)를 4단계로 나눠서 접근하는 게 제일 효율이 좋았습니다.

### 1) 정적 탐지: 저장소/아티팩트에서 ‘문자열’을 먼저 긁는다
1차는 싸고 빠른 grep입니다.

- `XSLTProcessor`
- `xml-stylesheet`
- `text/xsl`
- `.xsl` / `.xslt` 경로
- `application/xml`, `text/xml`, `+xml`

레포가 많으면 ripgrep + 소스 그래프를 씁니다.

```bash
# monorepo 기준 예시
rg -n --hidden --glob '!.git' 'XSLTProcessor|xml-stylesheet|text/xsl|\.xslt?\b' .

# 빌드 아티팩트(정적 리소스 번들)까지 같이 본다
rg -n 'xml-stylesheet|text/xsl|XSLTProcessor' dist/ build/ public/
```

이 단계의 한계는 명확합니다.

- 장비 UI처럼 “우리가 소스를 못 보는 곳”은 탐지 불가
- 백엔드가 XML을 내보내고 XSL은 CDN/정적 서버에만 있는데, 프론트 레포에서는 흔적이 희미할 수 있음

그래서 2차가 필요합니다.

### 2) 트래픽 기반 탐지: 프록시/게이트웨이에서 “XML + XSL PI”를 잡는다
조직에 이미 프록시(Bluecoat 계열, Zscaler, 사내 egress proxy)나 L7 게이트웨이가 있다면, 여기서 “XML 문서” 응답을 추출해 샘플링하고 PI를 찾는 게 효과가 큽니다.

핵심은 Content-Type만 보면 안 된다는 점입니다.

- 장비/레거시 서버는 `text/plain`으로 XML을 내려주기도 합니다.
- 반대로 `application/xml`이라고 다 XSLT를 쓰는 건 아닙니다.

가능하면 다음 조건으로 “후보 URL 목록”을 뽑습니다.

- 응답 헤더에 `Content-Type`이 `application/xml`, `text/xml`, `application/*+xml`
- 또는 응답 바디 앞부분(예: 최초 2~4KB)에 `<?xml-stylesheet` 문자열 존재

프록시에서 바디 인스펙션이 어렵다면, **내부 앱/장비의 대표 엔드포인트**만이라도 스크립트로 수집해 확인합니다.

```bash
# URL 목록을 기반으로 헤더/초반 바디를 긁어 PI 여부를 판별
# (내부망/장비 API는 인증이 걸려있을 수 있어, 사내 인증 토큰 방식에 맞춰 조정)
while read -r url; do
  echo "== $url"
  curl -fsSL "$url" \
    -H 'Accept: application/xml,text/xml,*/*' \
    -o /tmp/body.xml \
    -D /tmp/headers.txt || { echo "curl failed"; continue; }

  head -c 4096 /tmp/body.xml | tr -d '\r' | rg -n "<\?xml-stylesheet" && echo "PI found"
  rg -n "^Content-Type:" /tmp/headers.txt
done < urls.txt
```

이렇게 잡히는 것들은 대체로 다음 범주입니다.

- sitemaps, RSS/Atom, 장비 상태 페이지(측정값을 XML로 내리고 XSL로 보기 좋게 변환)
- 레거시 리포팅(서버는 XML만 만들고 브라우저가 렌더링 책임을 짊어짐)

### 3) 런타임 탐지: **XSLTEnabled**를 ‘끄는’ 정책으로 파일럿을 돌려 깨지는 곳을 찾는다
탐지에서 제일 강력한 방법은 역설적으로 “기능을 끄는 것”입니다.

Chromium 쪽 커밋 메시지에도 이 정책의 1번 용도가 “조기 비활성화로 사용처를 찾기”라고 적혀 있습니다.[^7]

정책 이름은 **XSLTEnabled** 입니다. Chromium의 policy definition에 “XSLTProcessor JS API + XSL processing instruction”을 통제하며, 임시 정책이고 M176에서 제거된다고 명시돼 있습니다.[^8] Microsoft Edge도 동일한 이름의 정책을 제공합니다.[^9]

여기서 운영 전략은 2가지로 갈립니다.

- (탐지 목적) 파일럿 그룹에 `XSLTEnabled = false`를 적용해 깨지는 앱/장비를 수집
- (응급 연명) 전체에 `XSLTEnabled = true`를 적용해 업무 중단을 먼저 막고, 그 사이에 마이그레이션

탐지는 전자를 말합니다. 브라우저 업데이트를 기다리지 않고도 “XSLT 끊기면 어디가 깨지는지”를 강제로 재현할 수 있습니다.

정책 적용 후에는 `chrome://policy`에서 값이 먹었는지 확인합니다(정책 전파 지연 때문에 여기서 시간을 많이 씁니다).[^10]

참고로, Chrome Enterprise 도움말 문서 쪽에는 XSLT 정책이 “until M164”로 표기된 버전도 보이는데, Chromium 정책 정의(YAML)에는 M176이라고 박혀 있습니다. 문서 간 불일치가 있을 때는 소스 트리의 policy definition을 더 신뢰하는 편이 안전합니다.[^11]

### 4) 자동화 탐지: Playwright로 “XSLTProcessor가 undefined인 환경”을 CI에서 상시 감시
조직에서 XSLT가 남아있는 구간은 대개 “서비스 품질 지표”로 드러나지 않습니다. 내부 콘솔/장비 UI는 APM이 없고, 깨져도 SLO가 안 울립니다.

그래서 나는 브라우저 기능 제거류 이슈는 Playwright로 회귀 테스트를 한 겹 더 두는 편입니다.

아래는 “내부 URL 목록”을 돌면서 다음을 확인하는 예시입니다.

- `typeof XSLTProcessor`가 `undefined`인지(= 브라우저가 XSLT를 제공하지 않는 상태인지)
- 콘솔 에러에 `XSLTProcessor is not defined`가 찍히는지
- 화면에 “raw XML wall”이 뜨는지(대표적으로 최상단에 XML 트리만 보이는 케이스)

> 전제: Playwright는 기본적으로 번들된 Chromium을 씁니다. 조직이 실제로 쓰는 Chrome 채널(Stable/Beta/Early Stable)과 1:1 대응이 아니라서, “채널별 버전 고정 실행”은 별도로 맞추는 게 좋습니다. 이 글에서는 탐지 파이프라인 패턴만 보여줍니다.

`package.json`

```json
{
  "name": "xslt-usage-scan",
  "private": true,
  "type": "module",
  "dependencies": {
    "playwright": "^1.49.0"
  }
}
```

`scan.mjs`

```js
import { chromium } from 'playwright';
import fs from 'node:fs';

const urls = fs.readFileSync('urls.txt', 'utf-8')
  .split('\n')
  .map(s => s.trim())
  .filter(Boolean);

const browser = await chromium.launch({ headless: true });
const context = await browser.newContext({ ignoreHTTPSErrors: true });

for (const url of urls) {
  const page = await context.newPage();

  const consoleMessages = [];
  page.on('console', (msg) => {
    if (msg.type() === 'error' || msg.type() === 'warning') {
      consoleMessages.push(`${msg.type()}: ${msg.text()}`);
    }
  });

  try {
    await page.goto(url, { waitUntil: 'domcontentloaded', timeout: 30_000 });

    const xsltProcessorType = await page.evaluate(() => typeof globalThis.XSLTProcessor);
    const contentType = await page.evaluate(() => document.contentType);
    const first2k = await page.evaluate(() => document.documentElement?.outerHTML?.slice(0, 2048) ?? '');

    const suspects = [];

    if (xsltProcessorType !== 'undefined') {
      suspects.push(`XSLTProcessor present (${xsltProcessorType})`);
    }

    if (first2k.includes('<?xml-stylesheet') || first2k.includes('text/xsl')) {
      suspects.push('xml-stylesheet PI string found');
    }

    if (consoleMessages.some(m => m.includes('XSLTProcessor') || m.includes('XSLT'))) {
      suspects.push('console mentions XSLT');
    }

    // XML 문서 자체는 유지되므로 contentType이 XML이면 후보로 표시
    if (contentType && contentType.includes('xml')) {
      suspects.push(`document.contentType=${contentType}`);
    }

    if (suspects.length) {
      console.log(JSON.stringify({ url, suspects, consoleMessages }, null, 2));
    }
  } catch (e) {
    console.log(JSON.stringify({ url, error: String(e) }, null, 2));
  } finally {
    await page.close();
  }
}

await context.close();
await browser.close();
```

실행:

```bash
npm i
node scan.mjs > report.jsonl
```

이 리포트는 “XSLT를 쓰는지 확정”이라기보다, 사람이 확인해야 할 후보를 줄 세우는 용도입니다. 그 다음 단계가 마이그레이션 설계입니다.

## Origin Trial / Enterprise Policy / 대체 변환 중 무엇을 선택할지: 판단 축을 먼저 고정한다
선택지를 기능적으로 나열하면 쉽지만, 현장에서는 “어떤 걸 먼저 깔아야 오늘 업무가 안 멈추는가”와 “6개월 뒤에도 의미 있는가”가 엉켜서 결정이 흐려집니다.

나는 판단 축을 4개로 고정합니다.

1) 트래픽 주체가 관리 단말인가(BYOD/외부 파트너 포함인가)
2) XML/XSLT를 우리가 고칠 수 있는가(장비/서드파티/펌웨어 포함)
3) 변환 결과의 안정성이 중요한가(리포트/감사/정산 등)
4) 보안팀이 허용할 수 있는가(WASM, 확장 프로그램, 정책 예외 등)

이 축으로 보면 결론이 대체로 정해집니다.

### Origin Trial: “우리 오리진의 웹앱”에는 유효하지만, 통제면이 좁다
Origin Trials는 토큰을 발급받아, 페이지의 `<meta http-equiv="origin-trial" ...>` 또는 `Origin-Trial` 응답 헤더로 기능을 임시로 켜는 프레임워크입니다.[^12]

장점:

- 브라우저를 조직 정책으로 만지지 않아도, 특정 origin에 대해서만 임시 복구 가능
- 외부 사용자(BYOD 포함)도 해당 사이트를 방문하면 적용될 수 있음(토큰이 올바르고, 해당 Chrome 버전에서 trial이 유효하면)

단점:

- “우리 오리진” 범위 밖(장비 UI의 로컬 IP, 서드파티 SaaS, 펌웨어에서 내려주는 XML)에는 적용 불가
- 토큰 갱신/만료 관리가 운영 부담
- 어디까지나 유예이며, Chrome 문서 기준 OT/Enterprise Policy 모두 **Chrome 176에서 종료**됩니다.[^1]

Origin Trial을 선택하는 조건은 명확합니다.

- 소스 수정/배포가 가능한 웹앱이고
- 외부 사용자 영향이 커서 Enterprise Policy로 덮을 수 없고
- 서버사이드 변환으로 옮기는 데 시간이 더 필요할 때

토큰 삽입 자체는 문서 그대로 하면 됩니다.[^12]

### Enterprise Policy: 조직 안에서는 가장 빠르게 멈춤을 막지만, “관리 단말” 밖은 못 막는다
조직에서 Chrome/Edge가 관리되고 있다면, 제일 즉시성 있는 레버는 Enterprise Policy입니다.

- Chrome: `XSLTEnabled` 정책[^8]
- Edge도 동일하게 `XSLTEnabled`를 제공합니다.[^9]

이건 “응급조치”로서 매우 강합니다.

- 중앙에서 일괄 적용 가능
- 앱 수정 없이 바로 복구 가능

하지만 이 정책은 임시 수단이고, Chromium 정책 정의에는 **M176에서 제거**된다고 적혀 있습니다.[^8] 즉, 이걸로 시간을 벌어도 최종 목적지는 “XSLT 없는 세상에서 동작하는 파이프라인”입니다.

그리고 더 큰 함정은 커버리지입니다.

- 사내망이더라도 외부 협력사/개인 단말로 접속하는 콘솔이라면 정책으로 막지 못합니다.
- 장비 UI를 볼 때, 장비가 제공하는 페이지가 내부 DNS가 아니라 로컬 IP일 수도 있는데, 단말 관리가 안 되어 있으면 그대로 터집니다.

정책은 “조직 통제면” 안에서만 효력이 있습니다.

### 대체 변환(서버사이드 / WASM / 사전 변환): 여기부터가 ‘폴백 계약’의 본체다
대체 변환은 단순히 “XSLT를 다른 라이브러리로 바꾸기”가 아닙니다. 브라우저가 해주던 일을 시스템이 책임지도록 계약을 바꿔야 합니다.

선택지는 3갈래입니다.

- 서버사이드 변환: HTML을 서버에서 만들어 내려준다.
- WASM 기반 polyfill: 브라우저에서 계속 변환하되, 내장 XSLT 대신 WASM 런타임으로 돌린다.
- 사전 변환: 변환 결과를 빌드/배치 단계에서 만들어 저장하고, 런타임에는 정적 결과만 서빙한다.

이 셋 중 무엇을 고를지는 성능보다 “통제 가능성”이 더 중요합니다.

- 레거시 콘솔/리포팅처럼 “화면이 업무의 일부”면 서버사이드가 유리합니다(재현성/감사/캐시).
- 장비 UI처럼 “원본을 못 고치는 XML + XSL PI”면 브라우저 extension/polyfill이 현실적인 경우가 있습니다. Chrome 문서도 embedded devices 케이스에서 extension을 언급합니다.[^1]

## 폴백 계약(fallback contract): XSLT를 ‘기능’이 아니라 ‘옵션’으로 격하시킨다
레거시 XSLT 기반 파이프라인의 암묵적 계약은 보통 이렇습니다.

- 서버는 XML만 준다.
- 브라우저가 XSLT로 HTML을 만든다.
- 사용자/업무는 “HTML 화면”을 기대한다.

브라우저가 XSLT를 내려놓으면, “서버는 XML만 준다”가 더 이상 성립하지 않습니다. 여기서 선택지는 두 가지입니다.

1) 사용자에게 “이제 XML을 직접 보라”고 강제한다.
2) 시스템이 “HTML을 보장한다”고 다시 계약한다.

대부분의 조직은 2)로 가야 합니다. 그리고 2)로 가는 순간, XSLT는 ‘핵심 경로’가 아니라 폴백이 됩니다.

나는 다음 형태를 폴백 계약의 최소 단위로 봅니다.

- 주 경로: `/report`는 HTML을 반환한다.
- 보조 경로: `/report.xml`은 기계용 XML을 반환한다.
- 호환 레이어(과도기): 기존 `/report.xml`을 사람이 열면 HTML로 리다이렉트하거나, 최소한 “다운로드/보기” UX를 제공한다.

핵심은 “사람이 열어보는 경로”에서 브라우저 기능 제거의 영향을 받지 않도록 경계를 다시 긋는 것입니다.

## 서버사이드 변환 구현: FastAPI + lxml로 ‘레거시 콘솔’을 안전하게 감싼다
여기서는 현실적인 시나리오로 예제를 잡습니다.

- `/device/status.xml` : 장비 또는 레거시 백엔드가 XML을 내려줌
- 과거에는 XML 상단의 `<?xml-stylesheet ...?>` 또는 프론트 JS의 `XSLTProcessor`로 화면 렌더링
- 이제는 `/device/status`가 HTML을 내려주도록 “뷰 레이어”를 서버로 이동

Python `lxml`은 내부적으로 libxml2/libxslt 기반이라 브라우저 내장 XSLT를 대체하기에 구현 난이도가 낮습니다. 다만 “보안 이유로 브라우저에서 제거된 걸 서버에서 다시 쓴다”는 느낌이 꺼림칙할 수 있는데, 브라우저 내장과 서버사이드는 리스크 모델이 다릅니다.

- 브라우저 내장은 불특정 원본의 XML을 사용자가 열기만 해도 공격면이 됩니다.
- 서버는 입력을 우리가 통제하고(또는 통제해야 하고), 패치/격리/관측을 우리가 걸 수 있습니다.

### 디렉터리 구조

```text
xslt-gateway/
  app.py
  requirements.txt
  xslt/
    status.xsl
  samples/
    status.xml
  Dockerfile
```

### 예제 XML (samples/status.xml)
장비 상태 페이지류에서 흔한 패턴으로 잡습니다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<status generatedAt="2026-12-28T00:00:00Z">
  <device>
    <model>edge-switch-48p</model>
    <serial>SW-2020-001122</serial>
    <firmware>3.14.7</firmware>
  </device>
  <interfaces>
    <iface name="ge-0/0/1" link="up" rxMbps="812.3" txMbps="77.1" />
    <iface name="ge-0/0/2" link="down" rxMbps="0" txMbps="0" />
  </interfaces>
  <alerts>
    <alert severity="warning">Port ge-0/0/2 link down</alert>
  </alerts>
</status>
```

### XSLT (xslt/status.xsl)
XSLT 1.0 기준의 단순 템플릿입니다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="1.0"
  xmlns:xsl="http://www.w3.org/1999/XSL/Transform">

  <xsl:output method="html" encoding="UTF-8" indent="yes" />

  <xsl:template match="/">
    <html>
      <head>
        <title>Device Status</title>
        <meta charset="utf-8" />
        <style>
          body { font-family: system-ui, -apple-system, sans-serif; margin: 24px; }
          table { border-collapse: collapse; width: 100%; }
          th, td { border: 1px solid #ddd; padding: 8px; text-align: left; }
          .up { color: #0a7; font-weight: 600; }
          .down { color: #c33; font-weight: 600; }
          .warning { background: #fff3cd; padding: 10px; border: 1px solid #ffeeba; }
        </style>
      </head>
      <body>
        <h1>Device Status</h1>

        <h2>Device</h2>
        <ul>
          <li>Model: <xsl:value-of select="status/device/model" /></li>
          <li>Serial: <xsl:value-of select="status/device/serial" /></li>
          <li>Firmware: <xsl:value-of select="status/device/firmware" /></li>
          <li>GeneratedAt: <xsl:value-of select="status/@generatedAt" /></li>
        </ul>

        <h2>Interfaces</h2>
        <table>
          <thead>
            <tr>
              <th>Name</th>
              <th>Link</th>
              <th>Rx (Mbps)</th>
              <th>Tx (Mbps)</th>
            </tr>
          </thead>
          <tbody>
            <xsl:for-each select="status/interfaces/iface">
              <tr>
                <td><xsl:value-of select="@name" /></td>
                <td>
                  <span>
                    <xsl:attribute name="class">
                      <xsl:value-of select="@link" />
                    </xsl:attribute>
                    <xsl:value-of select="@link" />
                  </span>
                </td>
                <td><xsl:value-of select="@rxMbps" /></td>
                <td><xsl:value-of select="@txMbps" /></td>
              </tr>
            </xsl:for-each>
          </tbody>
        </table>

        <h2>Alerts</h2>
        <xsl:for-each select="status/alerts/alert">
          <div>
            <xsl:attribute name="class">
              <xsl:value-of select="@severity" />
            </xsl:attribute>
            <xsl:value-of select="." />
          </div>
        </xsl:for-each>

      </body>
    </html>
  </xsl:template>
</xsl:stylesheet>
```

### FastAPI 애플리케이션 (app.py)
포인트는 3가지입니다.

- XSLT 변환은 CPU를 먹으니 캐시가 필요합니다(여기서는 ETag + 메모리 캐시 예시).
- XSLT가 `document()`나 외부 include를 끌어오면 SSRF/데이터 유출 위험이 생깁니다. 내부 전용 XSLT만 쓰고, 외부 리소스 참조를 허용하지 않는 방향이 안전합니다.
- XML 파싱은 entity 관련 취약점(XXE)을 피하려고 기본 파서를 조심해야 합니다. `lxml`은 옵션으로 제어 가능하고, 입력을 신뢰할 수 없다면 별도 방어가 필요합니다.

```python
from fastapi import FastAPI, Response
from fastapi.responses import HTMLResponse, PlainTextResponse
from lxml import etree
import hashlib
import time

app = FastAPI()

# 매우 단순한 in-memory 캐시 (프로덕션이면 Redis/적절한 캐시로 대체)
_cache = {
    "etag": None,
    "html": None,
    "ts": 0,
}
CACHE_TTL_SEC = 10  # 장비 상태 페이지라면 수 초 단위로도 충분히 유효

XSLT_PATH = "xslt/status.xsl"
XML_PATH = "samples/status.xml"  # 데모에서는 파일, 실제는 장비/백엔드에서 fetch

def _load_xslt():
    xslt_doc = etree.parse(XSLT_PATH)
    return etree.XSLT(xslt_doc)

def _load_xml_bytes() -> bytes:
    with open(XML_PATH, "rb") as f:
        return f.read()

@app.get("/device/status.xml")
def status_xml():
    # 기계/연동용 원본 XML은 계속 제공
    xml_bytes = _load_xml_bytes()
    return Response(content=xml_bytes, media_type="application/xml; charset=utf-8")

@app.get("/device/status", response_class=HTMLResponse)
def status_html(if_none_match: str | None = None):
    now = time.time()

    xml_bytes = _load_xml_bytes()
    etag = hashlib.sha256(xml_bytes).hexdigest()

    if if_none_match and if_none_match.strip('"') == etag:
        return Response(status_code=304)

    # TTL 내면 캐시 반환
    if _cache["etag"] == etag and _cache["html"] is not None and (now - _cache["ts"]) < CACHE_TTL_SEC:
        return HTMLResponse(
            content=_cache["html"],
            headers={"ETag": f'"{etag}"', "Cache-Control": "private, max-age=0"},
        )

    transformer = _load_xslt()

    # XML 파싱: 데모는 단순 parseFromString.
    # 외부 입력이라면 huge_tree, resolve_entities 등을 엄격히 끄는 방향을 검토.
    xml_doc = etree.fromstring(xml_bytes)
    result_tree = transformer(xml_doc)

    html = str(result_tree)

    _cache["etag"] = etag
    _cache["html"] = html
    _cache["ts"] = now

    return HTMLResponse(
        content=html,
        headers={"ETag": f'"{etag}"', "Cache-Control": "private, max-age=0"},
    )

@app.get("/")
def index():
    return PlainTextResponse("Try /device/status (HTML) or /device/status.xml (XML)\n")
```

### requirements.txt

```text
fastapi==0.115.6
uvicorn[standard]==0.34.0
lxml==5.3.0
```

### Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    libxml2-dev \
    libxslt1-dev \
  && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py ./app.py
COPY xslt ./xslt
COPY samples ./samples

EXPOSE 8000
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 실행

```bash
docker build -t xslt-gateway .
docker run --rm -p 8000:8000 xslt-gateway
```

검증:

```bash
curl -i http://localhost:8000/device/status | head
```

예상되는 응답(요지):

- `HTTP/1.1 200 OK`
- `content-type: text/html; charset=utf-8`
- 바디에 `<html><head>...`가 포함

이 방식의 장점은 브라우저 엔진의 변화와 무관해진다는 겁니다. Chrome/Edge/Firefox/Safari가 무엇을 제거하든, 최종 사용자에게는 HTML만 내려주면 됩니다.

## WASM polyfill로 버티는 선택지: CSP와 성능/호환의 비용을 정확히 본다
Chrome 측 문서에는 WASM 기반 polyfill이 공식적으로 언급됩니다.[^1] 그리고 `xslt-polyfill`은 npm 패키지로도 배포되고 있으며, 동작 방식/제약이 README에 비교적 상세히 적혀 있습니다.[^13]

polyfill은 대체로 이런 식으로 씁니다.

- XML 문서 루트 아래에 `<script src="xslt-polyfill.min.js" xmlns="http://www.w3.org/1999/xhtml"></script>` 한 줄을 추가
- 또는 확장 프로그램이 content script 형태로 주입

여기서 함정은 3개가 큽니다.

### 1) CSP: `wasm-unsafe-eval`이 막히면 조용히 망가진다
`xslt-polyfill`은 WASM 모듈을 페이지에서 컴파일합니다. 그래서 CSP의 `script-src`에 `'wasm-unsafe-eval'`이 없으면 실패합니다.[^13]

현장에서 자주 보는 사고 흐름은 이렇습니다.

- 레거시 앱이 CSP를 강하게 걸고 있음
- polyfill을 심었는데 일부 페이지만 안 됨
- 원인은 CSP 위반인데, 내부 콘솔 사용자들은 개발자도구를 안 열어봄

이걸 운영 관점에서 풀려면 CSP Report-Only + 보고 파이프라인을 붙여야 합니다. 다만 여기서 중요한 점은, CSP report로 “XSLT 사용”을 잡는 게 아니라 “polyfill이 WASM 때문에 막히는 실패”를 잡는 쪽이 더 실용적이라는 점입니다.

### 2) 리소스 로딩 제약: same-origin fetch로 막히는 케이스가 생각보다 많다
`xslt-polyfill`은 XSLT와 include/import/document() 등을 `fetch()`로 가져오며 same-origin 모드로 제한하고, cross-origin/data URL은 차단한다고 명시합니다.[^13]

브라우저 내장 XSLT를 쓰던 레거시 자산들은:

- XSL이 다른 도메인(예: 예전 CDN)에서 로드되거나
- `<xsl:include>`가 상대경로인데, 원본 문서의 base URI가 애매하거나
- 사내 프록시/인증 때문에 fetch가 예상대로 안 되거나

이런 이유로 polyfill 적용이 단순하지 않은 경우가 많습니다.

### 3) 성능: 브라우저에서 XSLT를 계속 돌리면 “CPU 비용의 위치”만 바뀐다
브라우저 내장 XSLT가 빠르냐/느리냐보다 중요한 건, 변환 비용이 클라이언트 단말 CPU로 남는다는 점입니다.

- 대규모 리포팅(수천 row)을 XSLT로 찍어내던 조직은, polyfill로 옮겨도 결국 느립니다.
- 서버사이드 변환은 캐시가 먹히고, 비용을 서버로 모을 수 있습니다.

결론적으로 polyfill은 “우리가 XML/XSL을 못 바꾸는 경우” 또는 “아주 짧은 유예”에 더 잘 맞습니다.

## Origin Trial과 Enterprise Policy를 “연명 수단”으로만 쓰면 망한다
현장에서 가장 흔한 실패는 이것입니다.

- 정책으로 다시 켠다 (`XSLTEnabled = true`).
- 당장의 장애는 사라진다.
- 프로젝트 우선순위에서 밀린다.
- 정책이 종료되는 마일스톤(M176) 직전에 다시 불이 난다.

Chrome 문서가 이미 종료점을 박아둔 상태에서(OT/EP 모두 Chrome 176에서 종료) “나중에 보자”는 선택은 기술 부채가 아니라 장애 예약에 가깝습니다.[^1]

그래서 정책/OT를 선택하더라도, 운영 정책을 이렇게 바꿔야 합니다.

- OT/Policy는 ‘기능 유지’가 아니라, 마이그레이션 기간 동안만 허용되는 ‘예외 계약’
- 예외 계약에는 만료일(Chrome 176)과 제거 계획(폴백 계약 완료)을 명시

## 의사결정 기준: 어떤 대체 경로가 맞는가
정리하면 이렇게 떨어집니다.

### 1) 사내 레거시 콘솔/리포팅(우리가 코드/서버를 가진다)
- 1순위: 서버사이드 변환 + HTML 서빙(폴백 계약)
- 2순위: 과도기 OT(외부 사용자 커버가 필요하면)
- 응급: Enterprise Policy(관리 단말 한정)

이 범주는 “업무 화면”이 핵심이기 때문에, 브라우저 기능에 렌더링을 맡기는 구조 자체를 걷어내는 게 맞습니다.

### 2) 서드파티 SaaS/패키지(우리가 코드를 못 고친다)
- 1순위: 벤더 패치/업그레이드 일정 확인
- 2순위: (조직 단말이면) Enterprise Policy로 시간 벌기
- 3순위: 벤더가 고칠 때까지 브라우저 전환(단, 장기 전략이 되기 어렵다)

실제로 HCL Connections 같은 제품군은 “Chrome 158부터 XSLT가 안 된다”를 전제로 영향을 설명하고, Enterprise Policy를 워크어라운드로 제시합니다.[^14]

### 3) 서드파티 장비 UI(펌웨어/장비가 XML+XSLT로 UI를 만든다)
- 1순위: 장비 펌웨어/관리 UI 업데이트가 가능한지 확인
- 2순위: 업데이트가 불가하거나 현실적으로 느리면 polyfill extension(조직 표준 브라우저 확장 배포)
- 3순위: (관리 단말 한정) Enterprise Policy

Chrome 문서가 embedded devices 케이스에서 extension을 직접 언급하는 이유가 여기에 있습니다.[^1]

## 업데이트 운영 관점: “브라우저 릴리스”는 이미 배포 파이프라인이다
이 이슈가 더 위험한 이유는, 브라우저 업데이트가 “OS 업데이트”보다 훨씬 자주, 더 자동으로 들어오기 때문입니다.

- Chrome은 이미 2주 단위 cadence를 굴리고 있고(조직에선 보통 ring으로 완화), “어느 날 갑자기”는 대체로 ring 설계가 부실했을 때 발생합니다.
- Early Stable이 존재하기 때문에, 정식 Stable 날짜보다 먼저 소수가 맞을 수 있습니다.[^3]

예전에 정리해둔 Chrome 배포 리듬 글들(2주 Stable 운영, 승격 후 48시간 리듬, 제로데이 주간 운영)은 여기서 다시 의미가 커집니다.

- [Chrome Stable 2주 릴리스가 바꾸는 업데이트 운영](https://daewooki.github.io/posts/chrome-two-week-stable-ring-design/)
- [Chrome 157 Stable 승격 후 48시간 배포 리듬 재설계](https://daewooki.github.io/posts/chrome-157-stable-enterprise-rollout-pattern/)
- [Chrome 제로데이 주간에 브라우저 업데이트를 배포 파이프라인으로 굴리는 방법](https://daewooki.github.io/posts/chrome-zero-day-rollout-pipeline/)

이 글의 주제(XSLT 제거)는 보안 이슈와 맞물려 움직였고, 결과적으로 “레거시 기능 하나”가 업무 중단을 만들 수 있음을 보여줍니다. Chrome Enterprise/Education 릴리스 노트도 XSLT 중단을 ‘Upcoming change’로 계속 노출하면서, OT/Policy가 임시이고 종료점이 있음을 같이 적고 있습니다.[^5]

내 결론은 단순합니다.

- XSLT 의존 탐지는 “grep + 트래픽 후보 + 정책으로 강제 비활성화 + 자동화 스캔” 4겹으로 해야 누락이 줄어듭니다.
- OT/Enterprise Policy는 마이그레이션을 미루는 도구가 아니라, 폴백 계약을 완성할 시간을 사는 도구입니다.
- 최종적으로는 XML을 유지하더라도 “사람이 보는 화면”은 서버가 HTML로 책임지는 쪽이 운영 비용과 장애 비용을 동시에 줄입니다.

## 참고 자료
- [Previous release notes - Chrome Enterprise and Education Help](https://support.google.com/chrome/a/answer/10314655?hl=EN)
- [Chrome Enterprise release notes (Upcoming: Deprecate and remove XSLT)](https://chromeenterprise.google/resources/release-notes/?featId=5196169004318720&ver=157)
- [Removing XSLT for a more secure browser](https://developer.chrome.com/docs/web-platform/deprecating-xslt)
- [Intent to Deprecate and Remove: Deprecate and remove XSLT (blink-dev)](https://groups.google.com/a/chromium.org/g/blink-dev/c/CxL4gYZeSJA/m/Q9OWM0QiCgAJ)
- [Chromium policy definition: XSLTEnabled.yaml](https://chromium.googlesource.com/chromium/src/+/main/components/policy/resources/templates/policy_definitions/Miscellaneous/XSLTEnabled.yaml)
- [Add enterprise policy to control XSLT (Chromium commit)](https://chromium.googlesource.com/chromium/src/+/089ae32bf2adeb77bd0afd067c006ce02707f548)
- [Chrome Releases (Early Stable Update for Desktop, Dec 2026)](https://chromereleases.googleblog.com/2026/12/)
- [Chrome 160 Release Notes (Chrome Platform Status)](https://chromestatus.com/release-notes)
- [Get started with origin trials](https://developer.chrome.com/docs/web-platform/origin-trials)
- [Troubleshoot Chrome origin trials](https://developer.chrome.com/docs/web-platform/origin-trial-troubleshooting)
- [Microsoft Edge policy: XSLTEnabled](https://learn.microsoft.com/deployedge/microsoft-edge-policies/XSLTEnabled)
- [xslt-polyfill (npm)](https://www.npmjs.com/package/xslt-polyfill)
- [Google Chrome removes XSLT support (HCL Connections 영향 사례)](https://support.hcl-software.com/csm?id=kb_article&sysparm_article=KB0135422)

[^1]: <https://developer.chrome.com/docs/web-platform/deprecating-xslt?hl=en>
[^2]: <https://chromestatus.com/release-notes>
[^3]: <https://chromereleases.googleblog.com/?hl=en_US>
[^4]: <https://chromereleases.googleblog.com/>
[^5]: <https://chromeenterprise.google/resources/release-notes/?featId=5196169004318720&ver=157>
[^6]: <https://groups.google.com/a/chromium.org/g/blink-dev/c/CxL4gYZeSJA/m/Q9OWM0QiCgAJ>
[^7]: <https://chromium.googlesource.com/chromium/src/%2B/089ae32bf2adeb77bd0afd067c006ce02707f548>
[^8]: <https://chromium.googlesource.com/chromium/src/%2B/main/components/policy/resources/templates/policy_definitions/Miscellaneous/XSLTEnabled.yaml>
[^9]: <https://learn.microsoft.com/deployedge/microsoft-edge-policies/XSLTEnabled>
[^10]: <https://storage.googleapis.com/support-kms-prod/vB6e8QUlyKUJmlVUMpOrLhTzUrzZA5G7O71t#page=26>
[^11]: <https://support.google.com/chrome/a/answer/2657289>
[^12]: <https://developer.chrome.com/docs/web-platform/origin-trials?authuser=1>
[^13]: <https://www.npmjs.com/package/xslt-polyfill>
[^14]: <https://support.hcl-software.com/csm?id=kb_article&sysparm_article=KB0135422>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
