---
title: "Vercel 엣지 장애를 프론트에서 흡수하는 설계: 보안 챌린지·MFA·API 실패 패턴"
description: "Vercel CDN/Function 장애가 보안 챌린지·MFA·API 실패로 관측될 때, 재시도·캐시·서킷브레이커를 어디에 둘지 정리합니다."
date: 2026-12-26 09:16:04 +0900
categories: ["News", "Frontend"]
tags: ["vercel", "nextjs", "cdn", "resilience", "circuit-breaker"]
render_with_liquid: false
---

## 사건: CDN/Function 에러가 보안 챌린지로 튀어나온 날

2026년 12월 19일~20일(UTC 기준) 동안 Vercel의 CDN 요청과 Function 요청에서 에러율이 상승했고, 상태 페이지에는 “Dec 19 및 Dec 20 동안 하루 중 여러 윈도우에서 elevated error rate가 있었다”는 표현으로 정리됐습니다. 공지에 특이하게 적힌 문장이 하나 더 있는데, “간헐적으로 Vercel security challenge responses를 보았을 수 있다”는 대목입니다.[^1]

이 문장 하나 때문에, 프론트에서 관측되는 장애 모양이 단순한 5xx/timeout이 아니라 인증·보안 플로우까지 섞인 형태로 튀어나올 수 있습니다. SSR/CSR 여부와 무관하게, 브라우저가 받아야 할 JSON 대신 “보안 체크포인트 HTML”을 받거나, (사용자 입장에서는) MFA 설정/복구 코드 생성이 실패한 것으로 보이거나, 앱 내부 API 호출이 랜덤하게 실패하는 식입니다.

내 경험상 이런 유형은 플랫폼 장애를 앱 장애로 오인시키기 딱 좋은 모양새입니다. 연말에 Next.js/Vercel 기반 서비스가 많은 상황에서는, 장애 자체를 막을 수 없더라도 “앱이 더 나빠 보이지 않게” 만드는 설계 점검이 실질적으로 의미가 있습니다.

## 타임라인과 영향 범위: 공지에 나온 ‘여러 윈도우’는 어떻게 읽어야 하나

상태 페이지 incident는 제목이 **Elevated CDN request and function errors**였고, 업데이트는 두 번만 올라왔습니다.

- Monitoring 게시: 2026-12-20 20:19 UTC (KST 2026-12-21 05:19)
- Resolved 게시: 2026-12-20 23:29 UTC (KST 2026-12-21 08:29)

정작 영향 기간은 “Dec 19 및 Dec 20 여러 윈도우”로만 적혀 있고, 각 윈도우의 정확한 시작/종료 시각은 공개되지 않았습니다. 이건 꽤 중요합니다. 운영 관점에서는 “23:29 UTC에 해결됐으니 3시간짜리 사고”로 단정하기 쉽지만, 사용자 체감은 12/19~12/20 사이의 여러 번 튀는 장애로 남을 수 있기 때문입니다.[^1]

영향을 받은 컴포넌트는 CDN이며, 리전 리스트에 ICN1(Seoul)도 포함되어 있습니다. 즉, 한국 트래픽도 단순히 ‘먼 리전에서만’ 발생한 문제로 치부하기 어렵습니다.[^1]

여기서 프론트가 해야 할 일은 사후 분석 보고서를 기다리는 게 아니라, “이런 공지 형태(여러 윈도우, 원인 상세 비공개, 증상만 공개)에서도 앱이 덜 흔들리는가”를 기준으로 방어선을 설계하는 겁니다.

## 프론트에서 관측되는 세 가지 실패 모드

이 섹션은 실제로 Sentry/Datadog RUM/콘솔 로그에서 어떤 패턴으로 보이는지에 집중합니다. 핵심은 “Edge/CDN 오류”가 “보안 챌린지·MFA·API 실패”로 번역되어 관측된다는 점입니다.

### 1) Security Challenge 응답이 API 레이어로 유입

Vercel Firewall의 challenge 액션은 “JavaScript가 가능한 실제 브라우저인지”를 검증하는 보안 챌린지입니다. 사용자는 Vercel Security Checkpoint 화면을 보고, 브라우저가 JS 코드를 실행해 솔루션을 제출한 뒤 통과하면 세션이 만들어집니다. 이 세션은 1시간 유효로 문서에 명시돼 있습니다.[^2]

문제는 앱이 기대하는 응답 형태와 challenge 응답이 완전히 다르다는 겁니다.

- 기대: `application/json` + 200
- 현실: `text/html` (보안 체크포인트 페이지) + (상황에 따라) 200/403

이게 API 호출 레이어로 들어오면, 프론트에서는 보통 아래 중 하나로 깨집니다.

- `SyntaxError: Unexpected token < in JSON at position 0` (HTML을 JSON으로 파싱)
- GraphQL/REST client가 “응답 스키마 불일치”로 예외
- 에러 바운더리가 과하게 넓으면 화면 전체가 fallback으로 전환

게다가 challenge는 “세션 밖에서 직접 API 호출은 실패한다”는 제한이 있습니다. 즉, 백그라운드 fetch(예: prefetch, analytics, feature flag fetch, A/B config) 같이 UI 렌더링과 직접 연결되지 않은 호출이 먼저 깨지면서, “앱이 뭔가 이상한데?”라는 인상을 먼저 줍니다.[^2]

이번 incident 공지의 “intermittent security challenge responses”는, 운영자가 의도적으로 challenge를 켰다는 의미가 아니라도(그건 공지로 확인 불가), 사용자 측에서는 동일한 형태로 관측될 수 있다는 얘기입니다.[^1]

### 2) MFA/계정 액션이 실패하는 것처럼 보임

공식 incident 본문은 MFA를 직접 언급하지는 않지만, Vercel 상태 페이지 상단 “Past Incidents”에 같은 주간(12/15)에 “notifications 실패로 MFA 설정/복구 코드/계정 삭제 요청에도 영향”이 있었다는 기록이 보입니다.[^3]

여기서 포인트는 “사용자가 장애를 MFA 실패로 기억한다”는 겁니다. 프론트 관점에서 다음이 동시에 일어나면, 사용자는 앱 자체의 보안 설계가 불안하다고 느낍니다.

- 로그인/세션 갱신이 간헐적으로 실패
- MFA 등록/검증 단계에서 API가 간헐적으로 실패
- 실패 응답이 401/403이 아니라, HTML challenge 혹은 5xx

따라서 프론트는 “인증 플로우의 실패”와 “플랫폼/네트워크 플로우의 실패”를 구분해 보여줘야 하고, 재시도 정책도 다르게 가져가야 합니다.

### 3) 평범한 5xx/네트워크 실패 + 지역 편차

CDN/Edge 계층의 장애는 흔히 아래 형태로 섞입니다.

- CDN 레이어에서 5xx
- Function invocation 자체 실패(결과적으로 5xx)
- TLS handshake/connection reset/timeout
- 특정 POP에서만 치우친 에러

여기서 프론트가 할 수 있는 가장 현실적인 관측 수단 중 하나가 `x-vercel-id`와 `x-vercel-cache`입니다.

- `x-vercel-cache`: HIT/MISS/STALE/PRERENDER/REVALIDATED/BYPASS 등을 통해 “CDN 캐시가 살렸는지”를 간접적으로 봅니다.[^4]
- `x-vercel-id`: 요청이 어떤 리전을 타고 함수가 어디서 실행됐는지 힌트를 줍니다.[^4]

이 두 헤더를 프론트에서 수집할지(가능한 범위 내에서), 아니면 서버 로그에서만 볼지에 따라 대응 품질이 달라집니다.

## 왜 Edge/CDN 장애가 보안·MFA·API 문제로 보이나

원인은 단순합니다. 브라우저는 “내가 호출한 URL”만 알고, 그 뒤에 있는 실행 경로(CDN 캐시 → WAF → routing → function → upstream)는 모릅니다.

- Edge에서 오류가 나면, 브라우저는 “API가 오류”라고 관측합니다.
- WAF가 challenge를 돌리면, 브라우저는 “API가 HTML을 돌려줬다”로 관측합니다.
- 인증은 대부분 앱의 가장 잦은 API 호출과 결합돼 있으니, 체감은 “보안이 깨졌다”로 남습니다.

이 패턴은 예전에 Cloudflare IAD 성능 이슈가 애플리케이션 전역 에러로 번졌던 사례와 결이 같습니다. 다만 이번 건은 “보안 챌린지 응답”이라는 형태가 섞여서, 프론트의 파싱/에러 핸들링이 더 쉽게 깨진다는 점이 다릅니다.

- [Cloudflare IAD 성능 이슈가 전 서비스 에러로 번지는 패턴](https://daewooki.github.io/posts/cloudflare-iad-incident-resilience/)

## 어디에서 흡수할지: Retry/Cache/Circuit Breaker의 배치

프론트에서 장애를 흡수한다고 하면 보통 “재시도”부터 떠올리는데, 이 사건 유형에서는 재시도만으로는 부족합니다. 오히려 무분별한 재시도는 장애 시 부하를 키우고, 사용자는 계속 흔들리는 UI를 보게 됩니다.

내 기준으로는 흡수 장치를 세 층으로 나눕니다.

1) Vercel CDN 캐시(HTTP cache)로 마지막 성공을 최대한 오래 들고 가기
2) Next.js 서버 레이어(BFF)에서 응답 형태를 정규화하고(가능하면) 서버 쪽에서 한 번 더 흡수
3) 브라우저 데이터 레이어에서 “재시도할 실패 vs 멈춰야 할 실패”를 구분하고, **circuit breaker**로 폭주를 막기

### 브라우저(React)에서: 재시도는 하되, 상한과 예외를 둔다

브라우저 재시도의 핵심은 “모든 실패에 같은 정책을 쓰지 않는다”입니다.

- 재시도 대상
  - 네트워크 에러/timeout
  - 502/503/504 같은 일시 장애 가능성이 높은 응답
  - (제한적으로) HTML challenge 의심 응답: 짧게 1회만 재시도 후 중단
- 재시도 금지/최소화 대상
  - 400/422 (클라이언트 버그에 가까움)
  - 401/403 (인증/권한 문제일 확률이 높고, 재시도는 lockout/추가 챌린지를 유발할 수 있음)
  - 결제/주문 같은 non-idempotent mutation

TanStack Query(React Query)는 기본적으로 실패한 query를 여러 번 재시도하고, backoff를 적용합니다. 이건 평시에는 편하지만, 장애 시에는 “사용자가 조용히 장애 트래픽을 증폭시키는” 기본값이 될 수 있습니다. 문서에도 기본 재시도(기본 3회) 및 backoff가 명시돼 있습니다.[^5]

SWR도 유사하게 에러 시 exponential backoff로 재시도하며, `errorRetryInterval`, `dedupingInterval`, `isPaused()` 같은 제어 포인트가 있습니다.[^6]

따라서 라이브러리를 쓰더라도 “challenge 의심 응답, 인증 응답, 5xx”를 분리해서 retry 조건을 함수로 넣는 게 필요합니다.

### Next.js 서버 레이어에서: BFF로 정상 JSON만 내려보내기

보안 챌린지 HTML이 API 클라이언트까지 들어오는 순간, 파싱 단계에서 터지는 경우가 많습니다. 그래서 나는 가능한 한 “브라우저가 직접 외부/불안정 엔드포인트를 치지 않게” BFF(Route Handler)로 감싸는 편입니다.

- 브라우저 → `/api/*` (내 도메인, 내 통제)
- 서버(Route Handler) → upstream

서버에서 할 수 있는 이점은 다음입니다.

- `Content-Type`을 강제하고, HTML이 오면 명시적으로 에러로 바꿔서 내려보낼 수 있음
- timeout/재시도/폴백을 서버 쪽에서 한 번 더 적용 가능
- 관측 헤더(`x-vercel-id`, `x-vercel-cache`)를 서버 로그로 더 안정적으로 남길 수 있음

이게 만능은 아닙니다. 플랫폼 자체가 흔들리면 BFF도 같이 흔들립니다. 다만 실패 형태를 “항상 JSON 에러로 정규화”하는 것만으로도 프론트의 품질이 좋아집니다.

### Vercel CDN에서: stale-while-revalidate + stale-if-error로 마지막 성공을 지킨다

이 사건에서 가장 즉시성 있는 개선은 캐시 헤더 설계입니다.

Vercel은 Function 응답에 `Cache-Control` 계열 헤더를 설정해서 CDN 캐시 동작을 제어할 수 있고, 문서에 `s-maxage`, `stale-while-revalidate`, `stale-if-error` 의미와 예제가 상세히 나와 있습니다. 특히 `stale-if-error`는 “500, 네트워크 실패, DNS 에러 등 오류가 발생하면 에러 대신 stale 응답을 서빙”하도록 합니다.[^7]

- `s-maxage`: CDN에서 fresh로 간주하는 시간[^7]
- `stale-while-revalidate`: stale을 서빙하면서 백그라운드 갱신[^7]
- `stale-if-error`: 갱신 실패 시 stale로 버팀[^7]

표준 관점에서도 `stale-if-error`/`stale-while-revalidate`는 HTTP 캐시 확장으로 정의돼 있고, 공유 캐시에서 stale를 생성하지 말아야 하는 기본 규칙과 예외가 RFC에 정리돼 있습니다.[^8]

여기서 중요한 제약은 “공유 캐시에 안전한 응답만 캐시해야 한다”는 점입니다. 개인화된 응답을 `s-maxage`로 캐시하면, 다른 사용자에게 잘못된 응답이 섞일 수 있습니다. Vercel 문서도 per-user는 `private`를 쓰라고 못 박습니다.[^7]

즉, 캐시 전략은 보통 아래처럼 양분됩니다.

- 공개 데이터(상품 리스트, 가격표, 공지, 검색 결과의 일부): CDN 캐시 + stale-if-error 적극 활용
- 개인화 데이터(내 계정, 내 주문, 내 권한): CDN 캐시는 피하고, 브라우저 캐시/로컬 폴백/서버 캐시(권한 스코프 분리)로 해결

### Next.js 자체 캐시: “재검증이 실패하면 마지막 성공을 계속 서빙”을 이해하고 쓰기

Next.js Data Cache는 revalidate 과정에서 에러가 나면 “마지막 성공 데이터를 계속 서빙하고, 다음 요청에서 재시도”한다고 문서에 명시돼 있습니다. 이 성질은 플랫폼 장애에서 UI 품질을 지키는 데 꽤 강력합니다.[^9]

다만 이것만 믿고 CDN 캐시를 비워두면, CDN/Function 장애 시 “재생성 요청이 전부 origin으로 몰리는” 형태가 되기 쉽습니다. Next.js 서버 캐시와 Vercel CDN 캐시는 역할이 다르고, 둘 다 설계해야 합니다.

### 관측 가능성: x-vercel-id/x-vercel-cache를 로그에 넣는 이유

장애가 났을 때 프론트 로그가 “fetch failed”만 남기면, 플랫폼/네트워크/앱 버그를 구분하기 어렵습니다.

- `x-vercel-cache`로 HIT/STALE 여부를 남기면, 캐시가 사용자 경험을 살렸는지 바로 보입니다.[^4]
- `x-vercel-id`를 남기면, 특정 리전 편향이 있었는지 가늠할 수 있습니다.[^4]

브라우저에서 cross-origin 응답의 커스텀 헤더를 못 읽는 경우가 있으니, 가능하면 BFF가 그 값을 읽어 서버 로그로 남기고, 클라이언트에는 “region hint / cache hint” 정도로만 내려주는 편이 안전합니다.

## 실행 가능한 예제: Challenge/5xx를 구분해 재시도·차단·폴백하기

아래 예제는 실제 Vercel 장애를 재현하는 게 아니라, 프론트가 겪는 “형태”를 재현합니다.

- upstream이 정상 JSON을 주기도 하고
- 간헐적으로 HTML(challenge처럼 보이는 페이지)을 주기도 하고
- 가끔 503을 주기도 하는 상황을 만들어

브라우저에서

1) HTML 의심 응답을 감지
2) 재시도 정책을 분기
3) circuit breaker가 열리면 로컬 캐시로 폴백

까지 한 번에 확인합니다.

### 구성과 실행

요구사항(Next.js 문서 기준): Node.js는 최소 버전 요구가 올라간 적이 있으니, 로컬은 Node 20.9+로 잡는 편이 안전합니다.[^10]

```bash
mkdir vercel-edge-resilience-demo
cd vercel-edge-resilience-demo

pnpm init
pnpm add next react react-dom @tanstack/react-query
pnpm add -D typescript @types/node @types/react @types/react-dom

pnpm exec next telemetry disable
```

`package.json`

```json
{
  "name": "vercel-edge-resilience-demo",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "@tanstack/react-query": "^5.0.0",
    "next": "^16.0.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "@types/react": "^19.0.0",
    "@types/react-dom": "^19.0.0",
    "typescript": "^5.0.0"
  }
}
```

Next.js/React 버전 호환은 계속 변합니다. Next.js는 React 19를 권장하고(버전에 따라 요구가 달라질 수 있음), 지원 정책/메시지 문서가 따로 있으니 CI에서 버전 업그레이드 시 한 번은 확인하는 게 좋습니다.[^11]

### 1) 실패를 주입하는 upstream 시뮬레이터

`app/api/upstream/route.ts`

```ts
export const runtime = 'nodejs'

function randomPick<T>(items: Array<{ weight: number; value: T }>): T {
  const sum = items.reduce((a, b) => a + b.weight, 0)
  let r = Math.random() * sum
  for (const it of items) {
    r -= it.weight
    if (r <= 0) return it.value
  }
  return items[items.length - 1].value
}

export async function GET(request: Request) {
  const url = new URL(request.url)
  const mode = url.searchParams.get('mode')

  const picked = mode ?? randomPick([
    { weight: 80, value: 'ok' },
    { weight: 10, value: 'html-challenge' },
    { weight: 10, value: '503' },
  ])

  if (picked === '503') {
    return new Response(JSON.stringify({ message: 'upstream overloaded' }), {
      status: 503,
      headers: { 'Content-Type': 'application/json' },
    })
  }

  if (picked === 'html-challenge') {
    const html = `<!doctype html>
<html>
  <head><meta charset="utf-8" /><title>Security Checkpoint</title></head>
  <body>
    <h1>Security Checkpoint</h1>
    <p>This is a simulated HTML response that breaks JSON clients.</p>
  </body>
</html>`

    // 일부 WAF/챌린지 구현은 200으로도 HTML을 내려보내기 때문에, 200으로 둡니다.
    return new Response(html, {
      status: 200,
      headers: { 'Content-Type': 'text/html; charset=utf-8' },
    })
  }

  const payload = {
    updatedAt: new Date().toISOString(),
    products: [
      { id: 'p1', name: 'Keyboard', price: 99000 },
      { id: 'p2', name: 'Mouse', price: 49000 },
    ],
  }

  return new Response(JSON.stringify(payload), {
    status: 200,
    headers: { 'Content-Type': 'application/json' },
  })
}
```

### 2) CDN 캐시 헤더를 포함한 BFF Route Handler

`app/api/catalog/route.ts`

```ts
export const runtime = 'nodejs'

class UpstreamError extends Error {
  name = 'UpstreamError'
  constructor(message: string, public detail?: unknown) {
    super(message)
  }
}

function isJsonResponse(res: Response) {
  const ct = res.headers.get('content-type') ?? ''
  return ct.includes('application/json')
}

export async function GET(request: Request) {
  const url = new URL(request.url)
  const mode = url.searchParams.get('mode')

  const upstreamUrl = new URL('/api/upstream', url.origin)
  if (mode) upstreamUrl.searchParams.set('mode', mode)

  const res = await fetch(upstreamUrl, {
    headers: {
      // 데모에서는 의미 없지만, 실제로는 JSON을 강제하는 힌트가 될 수 있습니다.
      Accept: 'application/json',
    },
  })

  // “정상 JSON만 클라이언트에 준다”가 BFF의 역할입니다.
  if (!res.ok) {
    throw new UpstreamError(`upstream http error: ${res.status}`, {
      status: res.status,
    })
  }
  if (!isJsonResponse(res)) {
    throw new UpstreamError('upstream returned non-json (possible challenge/html)', {
      contentType: res.headers.get('content-type'),
    })
  }

  const data = await res.json()

  return new Response(JSON.stringify(data), {
    status: 200,
    headers: {
      'Content-Type': 'application/json',

      // Vercel에서 동작할 때:
      // - s-maxage / stale-while-revalidate / stale-if-error를 조합해
      //   “마지막 성공”을 최대한 오래 유지합니다.
      // Vercel Cache-Control 문서에 의미와 예제가 정리되어 있습니다.
      // (로컬에서는 헤더만 보이고 동작은 단순합니다.)
      'Vercel-CDN-Cache-Control': 's-maxage=30, stale-while-revalidate=300, stale-if-error=86400',

      // 브라우저 캐시는 짧게(혹은 꺼도 됨). 여기선 예시로 0.
      'Cache-Control': 'max-age=0',
    },
  })
}
```

Vercel은 `stale-if-error`를 “500, 네트워크 실패, DNS 에러” 등의 상황에서 stale을 서빙하는 용도로 설명합니다. CDN/Function 장애 시 체감 품질을 지키는 가장 쉬운 레버가 이 조합입니다.[^7]

### 3) resilient fetcher + circuit breaker

`lib/resilient-fetch.ts`

```ts
type BreakerState =
  | { state: 'CLOSED' }
  | { state: 'OPEN'; until: number; reason: string }

export class CircuitBreaker {
  private failures: number[] = [] // timestamps
  private current: BreakerState = { state: 'CLOSED' }

  constructor(
    private readonly opts: {
      windowMs: number
      failureThreshold: number
      openMs: number
      key: string
    },
  ) {}

  snapshot() {
    return this.current
  }

  canRequest(now = Date.now()) {
    if (this.current.state === 'OPEN') {
      if (now >= this.current.until) {
        this.current = { state: 'CLOSED' }
        this.failures = []
        return true
      }
      return false
    }
    return true
  }

  recordFailure(reason: string, now = Date.now()) {
    const windowStart = now - this.opts.windowMs
    this.failures = this.failures.filter((t) => t >= windowStart)
    this.failures.push(now)

    if (this.failures.length >= this.opts.failureThreshold) {
      this.current = {
        state: 'OPEN',
        until: now + this.opts.openMs,
        reason: `[${this.opts.key}] ${reason}`,
      }
    }
  }

  recordSuccess() {
    this.current = { state: 'CLOSED' }
    this.failures = []
  }
}

export class ChallengeLikeResponseError extends Error {
  name = 'ChallengeLikeResponseError'
  constructor(public readonly contentType: string) {
    super(`non-json response (content-type=${contentType})`)
  }
}

export class HttpError extends Error {
  name = 'HttpError'
  constructor(public readonly status: number) {
    super(`http error: ${status}`)
  }
}

export class TimeoutError extends Error {
  name = 'TimeoutError'
  constructor() {
    super('timeout')
  }
}

function looksLikeJson(res: Response) {
  const ct = res.headers.get('content-type') ?? ''
  return ct.includes('application/json')
}

async function sleep(ms: number) {
  await new Promise((r) => setTimeout(r, ms))
}

export async function fetchJsonWithGuard<T>(
  url: string,
  opts: {
    timeoutMs: number
    breaker: CircuitBreaker
    // HTML(challenge 의심) 응답은 장애 시 한 번 튀는 경우가 있어 1회만 빠르게 재시도
    retryHtmlOnceMs: number
  },
): Promise<T> {
  if (!opts.breaker.canRequest()) {
    const snap = opts.breaker.snapshot()
    throw new Error(
      snap.state === 'OPEN'
        ? `circuit open until=${new Date(snap.until).toISOString()} reason=${snap.reason}`
        : 'circuit blocked',
    )
  }

  // 1차 시도
  const attempt = async () => {
    const ac = new AbortController()
    const t = setTimeout(() => ac.abort(), opts.timeoutMs)

    try {
      const res = await fetch(url, {
        signal: ac.signal,
        headers: { Accept: 'application/json' },
      })

      if (!res.ok) {
        throw new HttpError(res.status)
      }

      if (!looksLikeJson(res)) {
        throw new ChallengeLikeResponseError(res.headers.get('content-type') ?? 'unknown')
      }

      return (await res.json()) as T
    } catch (e: any) {
      // AbortError는 런타임마다 이름이 조금씩 달라서 메시지에 의존하지 않게 별도 매핑
      if (e?.name === 'AbortError') throw new TimeoutError()
      throw e
    } finally {
      clearTimeout(t)
    }
  }

  try {
    const v = await attempt()
    opts.breaker.recordSuccess()
    return v
  } catch (e: any) {
    // HTML 의심 응답은 빠르게 1회만 재시도 후 실패 처리
    if (e instanceof ChallengeLikeResponseError) {
      opts.breaker.recordFailure(`challenge-like: ${e.contentType}`)
      await sleep(opts.retryHtmlOnceMs)

      try {
        const v2 = await attempt()
        opts.breaker.recordSuccess()
        return v2
      } catch (e2: any) {
        opts.breaker.recordFailure(`challenge-like(second): ${String(e2?.name ?? e2)}`)
        throw e2
      }
    }

    if (e instanceof TimeoutError) {
      opts.breaker.recordFailure('timeout')
      throw e
    }

    if (e instanceof HttpError) {
      // 5xx는 breaker failure로 기록
      if (e.status >= 500) opts.breaker.recordFailure(`http-${e.status}`)
      throw e
    }

    opts.breaker.recordFailure(`unknown: ${String(e?.name ?? e)}`)
    throw e
  }
}
```

이 구현은 의도적으로 보수적입니다.

- HTML(challenge 의심) 응답은 “빠르게 1회만” 재시도하고 멈춥니다.
- 5xx/timeout이 연속되면 circuit을 OPEN으로 전환하고 일정 시간 동안 요청 자체를 차단합니다.

실서비스에서는 breaker를 엔드포인트 키 단위(`/api/catalog`, `/api/me`, `/api/orders`)로 쪼개고, 인증 관련은 threshold를 더 낮추거나(더 빨리 멈춤) 아예 정책을 분리합니다.

### 4) TanStack Query에 붙이기 (retry 조건 분리)

`app/providers.tsx`

```tsx
'use client'

import { QueryClient, QueryClientProvider } from '@tanstack/react-query'

export function Providers({ children }: { children: React.ReactNode }) {
  const client = new QueryClient({
    defaultOptions: {
      queries: {
        // TanStack Query 문서에 기본 retry/backoff가 설명되어 있습니다.
        // 여기서는 실패 타입에 따라 retry를 더 줄입니다.
        retry: (failureCount, error: any) => {
          const name = error?.name

          // HTML(challenge 의심) 응답은 retry를 짧게 1~2회 수준에서 멈추는 게 낫습니다.
          if (name === 'ChallengeLikeResponseError') return failureCount < 1

          // timeout/5xx는 제한적으로 재시도
          if (name === 'TimeoutError') return failureCount < 2
          if (name === 'HttpError') {
            const status = error?.status
            if (status >= 500) return failureCount < 2
            return false
          }

          // 그 외는 기본적으로 재시도하지 않음
          return false
        },
        refetchOnWindowFocus: false,
      },
    },
  })

  return <QueryClientProvider client={client}>{children}</QueryClientProvider>
}
```

TanStack Query는 기본적으로 실패한 query를 재시도하고, backoff delay를 적용합니다. 장애 시 “기본값이 트래픽 증폭기”가 되지 않게, retry를 함수로 바꾸는 게 최소 방어선입니다.[^5]

`app/page.tsx`

```tsx
'use client'

import { useMemo } from 'react'
import { useQuery } from '@tanstack/react-query'
import { CircuitBreaker, fetchJsonWithGuard } from '../lib/resilient-fetch'

type Catalog = {
  updatedAt: string
  products: Array<{ id: string; name: string; price: number }>
}

const LS_KEY = 'catalog:last-success'

function readFallback(): Catalog | undefined {
  try {
    const raw = localStorage.getItem(LS_KEY)
    if (!raw) return undefined
    return JSON.parse(raw)
  } catch {
    return undefined
  }
}

function writeFallback(v: Catalog) {
  try {
    localStorage.setItem(LS_KEY, JSON.stringify(v))
  } catch {
    // ignore
  }
}

export default function Page() {
  const breaker = useMemo(
    () =>
      new CircuitBreaker({
        key: 'catalog',
        windowMs: 30_000,
        failureThreshold: 5,
        openMs: 20_000,
      }),
    [],
  )

  const q = useQuery({
    queryKey: ['catalog'],
    queryFn: async () => {
      const v = await fetchJsonWithGuard<Catalog>('/api/catalog', {
        timeoutMs: 1500,
        breaker,
        retryHtmlOnceMs: 200,
      })
      writeFallback(v)
      return v
    },
    initialData: typeof window === 'undefined' ? undefined : readFallback(),
    staleTime: 10_000,
  })

  const snap = breaker.snapshot()

  return (
    <main style={{ fontFamily: 'system-ui', padding: 24 }}>
      <h1>Catalog</h1>

      <div style={{ marginBottom: 12, padding: 12, background: '#f5f5f5' }}>
        breaker: {snap.state}
        {snap.state === 'OPEN' ? ` (until=${new Date(snap.until).toISOString()})` : ''}
      </div>

      {q.isLoading && <p>loading...</p>}

      {q.error && (
        <pre style={{ color: 'crimson' }}>
          error: {String((q.error as any)?.name ?? q.error)}\n
          {String((q.error as any)?.message ?? '')}
        </pre>
      )}

      {q.data && (
        <>
          <p>updatedAt: {q.data.updatedAt}</p>
          <ul>
            {q.data.products.map((p) => (
              <li key={p.id}>
                {p.name} - {p.price}
              </li>
            ))}
          </ul>
        </>
      )}

      <hr />

      <p>
        실패 모드 강제:
        <a href="/"> random</a> | <a href="/?mode=ok"> ok</a> |{' '}
        <a href="/?mode=html-challenge"> html-challenge</a> | <a href="/?mode=503"> 503</a>
      </p>
    </main>
  )
}
```

`app/layout.tsx`

```tsx
import { Providers } from './providers'

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  )
}
```

실행:

```bash
pnpm dev
```

예상 동작:

- `/?mode=ok`: 정상 렌더링, localStorage에 마지막 성공 저장
- `/?mode=html-challenge`: 첫 요청에서 HTML 감지 → 빠른 1회 재시도 → 계속 HTML이면 에러 노출 + breaker 실패 카운트 증가
- `/?mode=503`: HttpError(503)로 실패 → retry 정책에 따라 제한적으로만 재시도 → 연속 실패 시 breaker OPEN
- breaker OPEN 상태에서는 요청 자체를 차단하므로, UI는 `initialData`로 내려온 마지막 성공 데이터를 계속 보여주고(혹은 별도 “일시적 장애” 배너) 흔들림이 줄어듭니다.

이 예제는 단순하지만, “보안 챌린지처럼 보이는 HTML 응답”을 별도 실패 클래스로 분리해 취급하는 것만으로도 운영 중 혼란이 크게 줄어듭니다.

## 함정과 트레이드오프

1) 재시도는 장애를 악화시킬 수 있습니다.

라이브러리 기본 재시도는 대개 합리적이지만, Edge 장애(특히 여러 윈도우로 튀는 장애)에서는 사용자를 “조용한 부하 생성기”로 만들 수 있습니다. 그래서 나는 (a) retry 횟수를 줄이고, (b) 실패 타입에 따라 retry를 막고, (c) breaker로 아예 요청을 멈추는 방향을 기본으로 둡니다.[^5]

2) 캐시는 정답을 훼손할 수 있습니다.

`stale-if-error`는 강력하지만, 그만큼 stale을 오래 서빙합니다. 결제/재고/권한처럼 “틀리면 사고”인 데이터에 걸면 사고가 납니다. 공개 데이터라도 ‘가격’은 정책적으로 민감할 수 있습니다. 캐시 TTL을 줄이는 것보다 “무엇을 캐시하지 않을지”가 먼저 결정되어야 합니다.

3) Challenge를 장애로만 보면 보안을 망칩니다.

Vercel Firewall의 challenge는 원래 보안 목적 기능입니다. 문서에 “API는 challenge 세션 내에서만 접근 가능” 같은 제한이 명시돼 있고, automation은 bypass를 쓰라고 가이드합니다.[^2]

따라서 프론트의 처리도 “challenge = 무조건 재시도”가 아니라,

- 정말 공격/보안 상황이면 사용자에게 인터랙션(페이지 refresh/재로그인)이 필요하고
- 이번 incident처럼 플랫폼 이슈로 튀는 challenge는 짧게 1회만 재시도 후 중단

처럼 양쪽을 모두 고려해야 합니다.

4) Next.js Data Cache와 CDN 캐시를 혼동하면 효과가 반감됩니다.

Next.js는 revalidate 실패 시 마지막 성공을 계속 서빙하는 성질이 있습니다.[^9]

하지만 이게 곧바로 CDN에서 stale-if-error로 버틴다는 뜻은 아닙니다. 둘은 캐시 계층이 다르고, purge/revalidate 모델도 다릅니다. 사고가 나면 결국 “가장 바깥의 캐시”가 사용자 경험을 살립니다.

## 이번 사건에서 내가 체크할 항목들

1) API 클라이언트가 `Content-Type`을 확인하는지

- JSON 파서에 들어가기 전에 `content-type` 검증
- HTML이면 “challenge 의심”으로 분류

2) 인증/계정/MFA 플로우의 retry 정책이 따로 있는지

- 로그인/토큰 갱신/2FA verify는 retry를 최소화
- UI는 “플랫폼 장애 가능성”을 암시할 수 있어야 함(무조건 “비밀번호가 틀렸습니다”는 최악)

3) CDN 캐시 헤더가 “공개 데이터”에 대해 제대로 설계되어 있는지

- `Vercel-CDN-Cache-Control` 또는 `Cache-Control`로 `s-maxage`/`stale-while-revalidate`/`stale-if-error` 조합
- per-user 응답은 `private`로 분리[^7]

4) 관측 지표가 “Edge 장애”와 “앱 버그”를 분리할 수 있는지

- 서버 로그에 `x-vercel-id`, `x-vercel-cache` 남기기[^4]
- 프론트 에러 이벤트에 “challenge 의심” 분류 태그 추가

5) breaker가 열렸을 때의 사용자 경험이 준비되어 있는지

- 마지막 성공 데이터(로컬/메모리)로 폴백
- 최소한 skeleton/empty 상태로 흔들리며 반복 요청하지 않기

## 반론과 회의론: 프론트가 플랫폼 장애를 다 떠안아야 하나

플랫폼을 쓰는 이유가 “이런 걸 안 하려고”인데, 결국 프론트가 흡수하면 플랫폼의 가치를 깎는 것처럼 느껴질 수 있습니다. 이건 절반만 맞습니다.

- 장애를 **막는** 건 플랫폼 책임에 가깝습니다.
- 장애가 사용자 경험에 **번역되는 방식**을 제어하는 건 앱 책임입니다.

이번 incident처럼 공지에 “security challenge responses가 보였다”가 적힐 정도면, 사용자 경험은 단순 네트워크 오류를 넘어섭니다. 이건 프론트가 품질을 지키지 않으면 곧바로 “우리 서비스 보안이 이상하다”로 전가됩니다.

따라서 프론트에서 하는 흡수는 플랫폼을 불신해서가 아니라, 플랫폼 장애가 앱 신뢰도로 번역되는 경로를 차단하는 작업에 가깝습니다.

## 앞으로 지켜볼 것

1) incident 후속 공지(원인/재발 방지)가 더 공개되는지

현재 상태 페이지 텍스트만으로는 root cause를 단정할 수 없습니다. “여러 윈도우”라는 표현과 “challenge 응답”이라는 관측 증상만 확인됩니다.[^1]

2) Vercel Firewall/Challenge가 앱 관측에서 어떤 시그니처로 드러나는지

문서에는 동작 원리(세션 1시간, API 제한, bypass 필요)가 설명돼 있습니다.[^2]

하지만 실제 장애 상황에서 어떤 status code/헤더/바디 형태로 튀는지는 제품 변경에 따라 달라질 수 있습니다. 결국 앱 쪽에서는 “HTML이 섞여 들어오는 상황”을 일반화해서 방어해야 합니다.

3) 캐시 계층의 설계를 바꿨을 때 비용/정확도가 어떻게 변하는지

`stale-if-error`는 트래픽/비용에도 영향을 줍니다. 캐시가 더 오래 살아남으면 origin 부담은 줄지만, stale이 길어질 수 있습니다. 무엇을 희생해 무엇을 얻는지 팀이 합의해야 합니다.

## 참고 자료

- [Vercel Status: Elevated CDN request and function errors (incident)](https://www.vercel-status.com/incidents/lvsvjh9pl9wm)
- [Vercel Status (past incidents 목록)](https://www.vercel-status.com/)
- [Vercel Documentation: Firewall concepts (Challenge 동작/세션/제한)](https://vercel.com/docs/vercel-firewall/firewall-concepts)
- [Vercel Documentation: Cache-Control headers (s-maxage, stale-while-revalidate, stale-if-error)](https://vercel.com/docs/caching/cache-control-headers)
- [Vercel Documentation: Response headers (x-vercel-cache, x-vercel-id)](https://vercel.com/docs/headers/response-headers)
- [Next.js Documentation: Data Fetching, Caching, and Revalidating (revalidate 에러 시 마지막 성공 서빙)](https://nextjs.org/docs/13/app/building-your-application/data-fetching/fetching-caching-and-revalidating)
- [TanStack Query Docs: Query Retries](https://tanstack.com/query/latest/docs/framework/react/guides/query-retries)
- [SWR Docs: Error Handling](https://swr.vercel.app/docs/error-handling)
- [SWR Docs: API (errorRetryInterval, dedupingInterval, isPaused)](https://swr.vercel.app/docs/api)
- [RFC 5861: HTTP Cache-Control Extensions for Stale Content](https://www.rfc-editor.org/rfc/rfc5861)
- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.pdf)
- [Next.js Docs: React Version Support](https://nextjs.org/docs/messages/react-version)
- [Next.js Support Policy](https://nextjs.org/support-policy)

[^1]: <https://www.vercel-status.com/incidents/lvsvjh9pl9wm>
[^2]: <https://vercel.com/docs/vercel-firewall/firewall-concepts>
[^3]: <https://www.vercel-status.com/>
[^4]: <https://vercel.com/docs/headers/response-headers>
[^5]: <https://tanstack.com/query/latest/docs/framework/react/guides/query-retries?from=reactQueryV3>
[^6]: <https://swr.vercel.app/docs/error-handling>
[^7]: <https://vercel.com/docs/caching/cache-control-headers>
[^8]: <https://www.rfc-editor.org/rfc/pdfrfc/rfc5861.txt.pdf#page=3>
[^9]: <https://nextjs.org/docs/13/app/building-your-application/data-fetching/fetching-caching-and-revalidating>
[^10]: <https://nextjs.org/learn/react-foundations/installation>
[^11]: <https://nextjs.org/docs/messages/react-version>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
