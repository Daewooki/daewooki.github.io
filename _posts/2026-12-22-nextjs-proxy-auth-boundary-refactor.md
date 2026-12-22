---
title: "Next.js Proxy는 auth boundary가 아니다: 구조 리팩터링"
description: "Next.js가 Proxy(middleware) bypass를 더 이상 취약점으로 보지 않겠다고 선언했습니다. 이 변화에 맞춰 authorization을 데이터 근처로 이동시키는 코드 구조를 설계합니다."
date: 2026-12-22 12:25:39 +0900
categories: ["Frontend", "Next.js"]
tags: ["nextjs", "security", "proxy", "middleware", "authorization", "migration"]
render_with_liquid: false
---

## 2026-12-15 보안 릴리스의 핵심은 패치가 아니라 분류 정책 변화입니다

2026년 12월 15일 Next.js 팀은 보안 릴리스를 게시했고, 패치 버전은 Next.js 16 라인에서는 16.5.2, 15 라인에서는 15.5.31입니다.[^1]

이번에 내가 중요하다고 보는 지점은 취약점 목록 자체가 아닙니다. 같은 글에서 Next.js 팀이 **Proxy(middleware) bypass를 더 이상 vulnerability로 분류하지 않겠다**고 못 박았다는 점입니다. 즉 Proxy를 우회할 수 있는 경로가 발견되더라도 그것을 보안 권고/어드바이저리로 다루지 않고, 버그로 보고 일반 릴리스 프로세스로 처리하겠다는 선언입니다.[^1]

이 문장은 사실상 정책 문장이고, 정책은 아키텍처에 영향을 줍니다.

- 지금까지 많은 팀이 middleware(또는 16 이후의 proxy.ts)를 auth gate로 두고 “여기만 통과하면 안전하다”는 가정으로 서버 코드를 작성했습니다.
- Next.js 팀은 그 가정을 공식적으로 부정했습니다. “Proxy는 authorization boundary가 아니다”가 공식 문장으로 들어갔습니다.[^1]

내 경험상 이런 종류의 선언이 나오면, 프레임워크는 점점 더 빠르게 그 방향으로 최적화됩니다. proxy는 routing/traffic shaping/observability 쪽으로 기능이 정리되고, auth boundary라는 기대는 지원하지 않는 쪽으로 수렴합니다. 실제로 Next.js 16에서 middleware라는 이름 자체를 proxy로 바꾸며 네트워크 경계라는 성격을 더 강조했고, 문서에도 Middleware에 의존하지 말 것을 권장합니다.[^2]

그리고 현실적으로 더 큰 문제는 13/14 사용자의 처지입니다. Netlify는 “Next.js 13.x, 14.x에는 패치 버전이 없으니 15 또는 16으로 올려야 한다”는 안내를 공개적으로 했습니다.[^3]

패치 적용이 곧 업그레이드가 되고, 업그레이드는 곧 구조 개편 기회이자 리스크가 됩니다. 이 타이밍에 구조를 바꾸지 않으면, 다음 bypass류 이슈가 버그로만 처리되는 순간 “보안 릴리스에 맞춰 대응한다”는 운영 루틴 자체가 깨집니다.

## Proxy가 auth boundary가 되기 어려운 이유: entry point가 하나가 아닙니다

Proxy를 auth boundary로 착각하게 만드는 가장 큰 요인은 개발 경험입니다.

- 브라우저로 /dashboard 들어가면 proxy가 먼저 실행됩니다.
- 쿠키 확인하고 /login으로 redirect합니다.
- 그래서 “보호됐다”고 느낍니다.

하지만 Next.js의 실행 모델을 보면, 보호해야 할 entry point가 하나가 아닙니다.

- Server Components는 서버에서 렌더링되며, 데이터 접근이 여기서 직접 일어납니다.
- Route Handlers는 외부에서 직접 호출 가능한 HTTP endpoint입니다.
- Server Actions도 형태만 다를 뿐 외부에서 호출 가능한 endpoint로 취급해야 한다고 문서에 명시되어 있습니다.[^4]
- 같은 앱 내부에서도 redirect chain 같은 조합이 발생합니다(이번 보안 릴리스의 고 severity 항목 중 하나도 Server Action redirect chain에서 비롯됩니다).[^5]

이 구조에서 proxy만 통과하면 안전하다는 모델은 성립이 어렵습니다. proxy가 기술적으로 우회될 수 있다는 얘기를 하기 전에, “애초에 proxy가 실행되지 않는 경로가 정상 기능으로 존재한다”는 점이 치명적입니다.

대표적인 사례가 문서/샘플에서 흔히 보이는 matcher 설정입니다. Next.js의 인증 가이드에서도 proxy 예시의 matcher는 api, _next/static, _next/image 등을 제외합니다.[^6]

이 구성은 사용자 경험을 위해 흔히 택하지만, 그 순간부터는 “UI 라우트는 보호되는데 API는 열려있는” 상태가 됩니다. 그리고 API는 공격자가 제일 좋아하는 entry point입니다.

여기에 더해서, proxy 내부에서 “조건부 matcher” 같은 트릭(쿼리 파라미터/헤더에 따라 allow/deny)을 넣기 시작하면 bypass 표면적이 빠르게 늘어납니다. 이번 릴리스에 포함된 항목 중 하나가 정확히 그 유형입니다. conditional query matcher 기반으로 proxy에서 authorization을 강제하는 앱에서, 중복 쿼리 파라미터를 반복해 넣어 proxy의 검사와 목적지의 해석을 엇갈리게 만들 수 있다고 설명합니다.[^7]

핵심은 Next.js 팀이 bypass 가능성을 부정하지 않는다는 것입니다. 오히려 “Proxy는 authorization boundary가 아니니, bypass돼도 노출되지 않도록 가까운 곳(Server Components/Server Actions/Route Handlers/DAO)에서 authorization을 하라”가 공식 권고입니다.[^1]

이 구조는 내가 예전에 LLM prompt injection을 다루면서 정리했던 관점과 닮았습니다. 경계(trust boundary)를 어디에 두느냐의 문제입니다. 경계를 proxy에 두면, proxy의 실행 여부 자체가 보안 가정이 됩니다. 경계를 데이터 접근 지점에 두면, proxy의 성공/실패는 UX/운영 품질 문제로 격하됩니다.[^8]

## Next.js가 Proxy라는 이름을 쓰는 이유가 설계 힌트입니다

Next.js 16 문서에서 proxy의 정의는 꽤 노골적입니다.

- proxy는 앱의 메인 runtime 밖에서 실행될 수 있고
- 앱에 도달하기 전에 요청을 다루는 네트워크 경계 성격이며
- 그래서 Express의 middleware 체인처럼 오해하지 말라고 합니다.[^2]

그리고 더 중요한 문장이 있습니다. “Middleware에 의존하지 말라”는 권고가 문서에 포함돼 있습니다.[^2]

이건 단순한 네이밍 변경이 아닙니다. 프레임워크가 앞으로 middleware를 어떤 계층으로 취급할지 선언한 것입니다.

- proxy는 요청 전처리 계층
- authorization은 애플리케이션 계층(데이터/도메인 계층)

이렇게 밀어붙이면 프레임워크가 security 모델을 단순하게 유지할 수 있습니다. proxy가 우회되더라도 “앱의 보호 자산은 data layer가 지킨다”는 모델을 전제로 하면, proxy bypass는 정보노출/권한상승 같은 security bug가 아니라 routing bug로 다루기 쉬워집니다.

## 구조 목표: authorization을 Server Components/Actions/Handlers/DAO에 두는 이유

내가 이번 리팩터링에서 목표로 잡는 구조는 이렇습니다.

1) Server Components: 페이지에 private data를 보여주는 순간, 거기서 authorization을 수행합니다.
2) Server Actions: mutation entry point이므로, action 함수 시작에서 authorization을 수행합니다.
3) Route Handlers: 외부 HTTP entry point이므로, handler 시작에서 authorization을 수행합니다.
4) DAO(Data Access Layer): 최종적으로 데이터 읽기/쓰기 함수 자체가 authorization context를 요구하거나, 내부에서 강제합니다.

이 패턴은 Next.js 문서가 명시적으로 추천하는 방향과 일치합니다.

- Authentication 가이드는 DAL을 만들고 authorization을 중앙화하라고 권장합니다.[^6]
- Server Actions는 public-facing API endpoint처럼 취급하라고 말합니다.[^4]

여기서 중요한 포인트는 “중앙화”가 proxy가 아니라 DAL이라는 점입니다. 중앙화 지점을 proxy로 잡으면 bypass 시 전부 무너집니다. 중앙화 지점을 DAL로 잡으면 bypass돼도 DAL에서 막힙니다.

나는 DAL에 다음 성질을 강제하는 편을 선호합니다.

- server-only로 클라이언트 번들로 새지 않게 만들기
- DTO를 통해 반환 필드를 좁히기(특히 Client Component로 넘어가는 데이터)
- auth context를 명시적으로 전달하거나, DAL 내부에서 매 호출마다 세션 검증하기

문서에서도 DTO를 언급합니다.[^6]

## Proxy 역할을 축소합니다: 관측/리다이렉트/레이트리밋 정도로 제한

Proxy를 버리자는 얘기가 아닙니다. 다만 역할을 바꿉니다.

- proxy는 optimistic redirect: 로그인 안 된 사용자를 /login으로 보내 UX를 만든다.
- proxy는 coarse filtering: 특정 국가/ASN 차단, bot 신호 기반 차단 같은 운영 정책.
- proxy는 rate limit / abuse control: 인증과 무관하게 트래픽을 관리한다.
- proxy는 observability: request id 부여, 헤더로 trace context 전달.

반대로 proxy에서 하지 말아야 할 일은 명확합니다.

- 데이터 접근 권한을 proxy 조건문 하나로 보장하려는 시도
- 쿼리 파라미터/헤더 기반으로 세밀한 권한 분기를 하고, 목적지(Route Handler/Server Action)가 그 결과를 신뢰하는 구조

이번 릴리스의 GHSA-v3w4-h9c5-whmh는 proxy에서 query matcher로 authorization을 강제할 때 어떤 방식으로 깨질 수 있는지 구체적으로 설명합니다. 중복 쿼리 파라미터가 들어왔을 때 proxy가 검사한 값과 목적지가 소비한 값이 달라질 수 있다는 얘기인데, 이런 류의 차이는 프록시/앱 어디서든 재현됩니다.[^7]

정리하면 proxy는 “막아주는 곳”이 아니라 “앞에서 정리해주는 곳”으로 격하시켜야 합니다.

## 실행 가능한 예제: Next.js 16.5.2에서 auth boundary를 코드로 강제하기

예제는 Next.js 16.5.2(App Router), Prisma(SQLite), jose(JWT) 조합입니다. proxy.ts는 (1) 로그인 UX 리다이렉트 (2) 매우 단순한 rate limit만 수행합니다. 실제 authorization은 Route Handler와 Server Action과 DAL에서 처리합니다.

이 예제의 목적은 auth 라이브러리 비교가 아닙니다. 어떤 auth 라이브러리를 쓰더라도 “경계의 위치”는 동일하게 설계할 수 있다는 점을 보여주는 쪽입니다.

### 의존성 및 실행 환경

- Node.js 20.9+
- Next.js 16.5.2 이상(보안 패치 포함 버전)[^1]
- Prisma 6.x(예시)

`package.json`:

```json
{
  "name": "next-proxy-not-auth-boundary",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "db:migrate": "prisma migrate dev",
    "db:seed": "tsx prisma/seed.ts"
  },
  "dependencies": {
    "@prisma/client": "^6.0.0",
    "jose": "^5.9.0",
    "next": "16.5.2",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "server-only": "^0.0.1",
    "zod": "^3.25.0"
  },
  "devDependencies": {
    "prisma": "^6.0.0",
    "tsx": "^4.19.0",
    "typescript": "^5.1.0"
  }
}
```

환경 변수(`.env`):

```bash
DATABASE_URL="file:./dev.db"
SESSION_JWT_SECRET="change-me-to-32bytes-or-more"
```

### Prisma 스키마

`prisma/schema.prisma`:

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")
}

model User {
  id        String   @id @default(cuid())
  email     String   @unique
  createdAt DateTime @default(now())
  posts     Post[]
}

model Post {
  id        String   @id @default(cuid())
  userId    String
  title     String
  body      String
  createdAt DateTime @default(now())

  user User @relation(fields: [userId], references: [id])

  @@index([userId, createdAt])
}
```

Seed(`prisma/seed.ts`):

```ts
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

async function main() {
  const user = await prisma.user.upsert({
    where: { email: 'dev@example.com' },
    update: {},
    create: { email: 'dev@example.com' },
  })

  await prisma.post.createMany({
    data: [
      { userId: user.id, title: 'hello', body: 'first post' },
      { userId: user.id, title: 'security', body: 'proxy is not auth boundary' },
    ],
    skipDuplicates: true,
  })

  console.log({ user })
}

main()
  .catch((e) => {
    console.error(e)
    process.exit(1)
  })
  .finally(async () => {
    await prisma.$disconnect()
  })
```

실행:

```bash
pnpm i
pnpm db:migrate
pnpm db:seed
pnpm dev
```

예상 출력(일부):

```text
{ user: { id: 'clx...', email: 'dev@example.com', createdAt: ... } }
```

### 세션: HttpOnly 쿠키에 JWT를 저장하고, 검증 함수는 server-only에 둡니다

`app/lib/auth/session.ts`:

```ts
import 'server-only'

import { SignJWT, jwtVerify } from 'jose'
import { cookies } from 'next/headers'

const COOKIE_NAME = 'session'

function getSecretKey() {
  const raw = process.env.SESSION_JWT_SECRET
  if (!raw || raw.length < 32) {
    throw new Error('SESSION_JWT_SECRET must be at least 32 chars')
  }
  return new TextEncoder().encode(raw)
}

export type SessionPayload = {
  userId: string
}

export async function setSessionCookie(payload: SessionPayload) {
  const token = await new SignJWT(payload)
    .setProtectedHeader({ alg: 'HS256' })
    .setIssuedAt()
    .setExpirationTime('7d')
    .sign(getSecretKey())

  ;(await cookies()).set({
    name: COOKIE_NAME,
    value: token,
    httpOnly: true,
    sameSite: 'lax',
    secure: process.env.NODE_ENV === 'production',
    path: '/',
  })
}

export async function clearSessionCookie() {
  ;(await cookies()).set({ name: COOKIE_NAME, value: '', maxAge: 0, path: '/' })
}

export async function getSessionPayload(): Promise<SessionPayload | null> {
  const token = (await cookies()).get(COOKIE_NAME)?.value
  if (!token) return null

  try {
    const { payload } = await jwtVerify(token, getSecretKey())
    if (typeof payload.userId !== 'string') return null
    return { userId: payload.userId }
  } catch {
    return null
  }
}
```

이 파일을 server-only로 고정해두면, 실수로 Client Component에서 import하는 순간 빌드 타임에 터집니다. authorization boundary를 “파일 단위”로도 강제할 수 있다는 점이 크고, 팀 단위 개발에서 효과가 좋습니다.

### auth context: entry point마다 명시적으로 끌어오고, 거기서부터는 userId를 인자로 흘립니다

`app/lib/auth/require-user.ts`:

```ts
import 'server-only'

import { redirect } from 'next/navigation'
import { getSessionPayload } from './session'

export async function requireUserIdOrRedirect() {
  const session = await getSessionPayload()
  if (!session?.userId) redirect('/login')
  return session.userId
}

export async function requireUserIdOrNull() {
  const session = await getSessionPayload()
  return session?.userId ?? null
}
```

Server Components는 redirect가 자연스럽습니다. 반대로 Route Handler에서는 redirect 대신 401이 자연스럽습니다. 같은 require 함수로 다 해결하려고 하면, 결국 boundary가 애매해지고 호출자가 예외 처리로 지저분해집니다.

### DAL: 데이터 읽기/쓰기 함수가 userId를 요구하도록 합니다

`app/lib/db/prisma.ts`:

```ts
import 'server-only'

import { PrismaClient } from '@prisma/client'

const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient }

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: process.env.NODE_ENV === 'development' ? ['warn', 'error'] : ['error'],
  })

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma
```

`app/lib/db/posts-dao.ts`:

```ts
import 'server-only'

import { prisma } from './prisma'
import { z } from 'zod'

const CreatePostInput = z.object({
  title: z.string().min(1).max(80),
  body: z.string().min(1).max(2000),
})

export type PostDTO = {
  id: string
  title: string
  body: string
  createdAt: string
}

export async function listMyPosts(userId: string): Promise<PostDTO[]> {
  const rows = await prisma.post.findMany({
    where: { userId },
    orderBy: { createdAt: 'desc' },
    select: { id: true, title: true, body: true, createdAt: true },
  })

  return rows.map((r) => ({
    ...r,
    createdAt: r.createdAt.toISOString(),
  }))
}

export async function createMyPost(userId: string, input: unknown): Promise<PostDTO> {
  const parsed = CreatePostInput.parse(input)

  const row = await prisma.post.create({
    data: {
      userId,
      title: parsed.title,
      body: parsed.body,
    },
    select: { id: true, title: true, body: true, createdAt: true },
  })

  return { ...row, createdAt: row.createdAt.toISOString() }
}
```

여기서 중요한 점은 “posts API”가 아니라 “내 글 API”입니다. 함수 이름과 시그니처 자체가 authorization 모델을 드러냅니다.

- `listMyPosts(userId)`는 userId가 없으면 호출할 수 없고
- 실수로 `listPosts()` 같은 함수를 추가하더라도 코드 리뷰에서 바로 걸립니다.

이 방식은 서비스 레이어/도메인 레이어까지 발전시키기도 쉽습니다.

### Route Handler: 401을 반환하면서도 DAL을 그대로 사용합니다

`app/api/posts/route.ts`:

```ts
import { NextResponse } from 'next/server'
import { requireUserIdOrNull } from '@/app/lib/auth/require-user'
import { createMyPost, listMyPosts } from '@/app/lib/db/posts-dao'

export async function GET() {
  const userId = await requireUserIdOrNull()
  if (!userId) {
    return NextResponse.json({ error: 'unauthorized' }, { status: 401 })
  }

  const posts = await listMyPosts(userId)
  return NextResponse.json({ posts })
}

export async function POST(req: Request) {
  const userId = await requireUserIdOrNull()
  if (!userId) {
    return NextResponse.json({ error: 'unauthorized' }, { status: 401 })
  }

  const body = await req.json()
  const created = await createMyPost(userId, body)
  return NextResponse.json({ post: created }, { status: 201 })
}
```

이렇게 하면 proxy가 우회되든, matcher에서 누락되든, API는 독립적으로 안전합니다.

### Server Action: form에서 호출하더라도 동일하게 시작에서 authorization을 합니다

`app/actions/posts.ts`:

```ts
'use server'

import { requireUserIdOrRedirect } from '@/app/lib/auth/require-user'
import { createMyPost } from '@/app/lib/db/posts-dao'

export async function createPostAction(formData: FormData) {
  const userId = await requireUserIdOrRedirect()

  const title = String(formData.get('title') ?? '')
  const body = String(formData.get('body') ?? '')

  await createMyPost(userId, { title, body })
}
```

Server Actions는 호출 경로가 UI에만 묶여있다고 착각하기 쉽습니다. Next.js 문서가 Server Actions를 public-facing endpoint처럼 취급하라는 이유는, 결국 boundary는 “호출자가 누구냐”가 아니라 “서버가 무엇을 하냐”에 있기 때문입니다.[^4]

### Server Component: 페이지 렌더링도 entry point이므로 여기서도 authorization을 합니다

`app/dashboard/page.tsx`:

```tsx
import { requireUserIdOrRedirect } from '@/app/lib/auth/require-user'
import { listMyPosts } from '@/app/lib/db/posts-dao'
import { createPostAction } from '@/app/actions/posts'

export default async function DashboardPage() {
  const userId = await requireUserIdOrRedirect()
  const posts = await listMyPosts(userId)

  return (
    <main style={{ padding: 24, fontFamily: 'system-ui' }}>
      <h1>Dashboard</h1>

      <form action={createPostAction} style={{ display: 'grid', gap: 8, maxWidth: 480 }}>
        <input name="title" placeholder="title" />
        <textarea name="body" placeholder="body" rows={4} />
        <button type="submit">Create</button>
      </form>

      <hr />
      <ul>
        {posts.map((p) => (
          <li key={p.id}>
            <strong>{p.title}</strong>
            <div>{p.body}</div>
            <small>{p.createdAt}</small>
          </li>
        ))}
      </ul>
    </main>
  )
}
```

여기서 중요한 점은, proxy redirect가 없어도 Server Component 자체가 로그인 없는 접근을 redirect한다는 사실입니다. 즉 proxy는 UX 레이어이고, 실제 경계는 데이터 접근/표시 레이어에 있습니다.

### Login endpoint: 데모용으로 매우 단순하게 만듭니다

`app/api/login/route.ts`:

```ts
import { NextResponse } from 'next/server'
import { prisma } from '@/app/lib/db/prisma'
import { setSessionCookie } from '@/app/lib/auth/session'

export async function POST(req: Request) {
  const { email } = (await req.json()) as { email?: string }

  if (!email) {
    return NextResponse.json({ error: 'email required' }, { status: 400 })
  }

  const user = await prisma.user.findUnique({ where: { email } })
  if (!user) {
    return NextResponse.json({ error: 'user not found' }, { status: 404 })
  }

  await setSessionCookie({ userId: user.id })
  return NextResponse.json({ ok: true })
}
```

실서비스라면 당연히 password/OAuth/2FA 등이 붙어야 하지만, 이 글의 논점은 “로그인이 얼마나 강하냐”가 아니라 “authorization 체크가 어디에 존재하냐”입니다.

### Proxy: redirect와 rate limit만 합니다

`proxy.ts`:

```ts
import { NextRequest, NextResponse } from 'next/server'
import { requireUserIdOrNull } from '@/app/lib/auth/require-user'

// 아주 단순한 in-memory limiter (로컬 데모 용도)
const hits = new Map<string, { count: number; resetAt: number }>()

function rateLimit(key: string, limit: number, windowMs: number) {
  const now = Date.now()
  const cur = hits.get(key)
  if (!cur || cur.resetAt <= now) {
    hits.set(key, { count: 1, resetAt: now + windowMs })
    return { ok: true, remaining: limit - 1 }
  }
  if (cur.count >= limit) return { ok: false, remaining: 0 }
  cur.count += 1
  return { ok: true, remaining: limit - cur.count }
}

export default async function proxy(req: NextRequest) {
  // 1) 관측/운영 목적의 rate limit (인증과 분리)
  const ip = req.headers.get('x-forwarded-for')?.split(',')[0]?.trim() ?? 'local'
  const rl = rateLimit(ip, 120, 60_000)
  if (!rl.ok) {
    return NextResponse.json({ error: 'rate_limited' }, { status: 429 })
  }

  // 2) UX 목적의 optimistic redirect
  const path = req.nextUrl.pathname
  const isAppRoute = path.startsWith('/dashboard')

  if (isAppRoute) {
    const userId = await requireUserIdOrNull()
    if (!userId) {
      const url = req.nextUrl.clone()
      url.pathname = '/login'
      url.searchParams.set('next', path)
      return NextResponse.redirect(url)
    }
  }

  const res = NextResponse.next()
  res.headers.set('x-rate-limit-remaining', String(rl.remaining))
  return res
}

export const config = {
  // API 포함 모든 경로에서 동작시키되, static asset은 제외
  matcher: ['/((?!_next/static|_next/image|favicon.ico).*)'],
}
```

여기서 의도적으로 proxy가 API를 제외하지 않도록 matcher를 잡았습니다. 그래도 Route Handler에서 authorization을 하므로, matcher를 잘못 잡아도 안전해야 합니다. proxy는 어디까지나 부가 레이어입니다.

또한 이 limiter는 서버리스/멀티 인스턴스에서 제대로 동작하지 않습니다. 그 점 자체가 proxy를 보안 경계로 삼기 어려운 이유 중 하나입니다. proxy는 네트워크 앞단에서 실행될 수 있고 메인 runtime과 분리될 수 있다고 문서가 말하는데, 분리된 레이어에 stateful한 보안 결정을 과하게 싣기 시작하면 설계가 빠르게 무너집니다.[^2]

### curl로 확인: proxy가 있든 없든 API는 독립적으로 막힙니다

1) 로그인 없이 posts 조회:

```bash
curl -i http://localhost:3000/api/posts
```

예상 응답:

```text
HTTP/1.1 401 Unauthorized
...
{"error":"unauthorized"}
```

2) 로그인 후 cookie를 들고 posts 조회:

```bash
# 로그인하여 Set-Cookie를 받기
curl -i -c cookie.txt \
  -H 'content-type: application/json' \
  -d '{"email":"dev@example.com"}' \
  http://localhost:3000/api/login

# 세션 쿠키로 조회
curl -i -b cookie.txt http://localhost:3000/api/posts
```

예상 응답:

```text
HTTP/1.1 200 OK
...
{"posts":[...]} 
```

이 확인이 중요한 이유는, UI(/dashboard)에서 proxy가 redirect해준다는 사실과 무관하게 API는 자기 방어를 해야 한다는 걸 눈으로 확인하기 위해서입니다.

## 함정: React cache로 auth를 감싸면 “중앙화된 것처럼 보이지만” entry point에서 빠집니다

Next.js 인증 가이드는 DAL 예제에서 React의 `cache()`를 소개하면서도, Server Actions와 Route Handlers는 render pass가 아니므로 `cache` wrapper가 dedupe에 도움이 되지 않는다고 명시합니다.[^6]

여기서 실무에서 자주 일어나는 실수는 다음입니다.

- `verifySession = cache(async () => ...)`를 만들고
- 모든 auth가 중앙화됐다고 착각하고
- Route Handler/Server Action에서는 그냥 호출하니까 괜찮겠지라고 넘어갑니다.

기술적으로는 동작합니다. 다만 “cache로 감쌌으니 비용이 줄겠지” 같은 잘못된 기대가 들어가고, 결국 proxy에서 세션을 미리 읽어서 헤더로 넘기자는 식의 설계로 이어집니다. 그 순간부터 proxy가 또 boundary처럼 되기 시작합니다.

내 경우 cache는 Server Component 내부에서만 “render pass 최적화”로 사용하고, Route Handler/Server Action에서는 auth 비용을 당연한 것으로 받아들이는 편이 안정적이었습니다. 최적화할 대상은 auth 함수 호출 수가 아니라 DB round trip과 DTO 크기인 경우가 대부분이었습니다.

## 13/14에 패치가 없을 때 업그레이드 경로를 어떻게 설계할지

이번 릴리스에서 운영상 골치 아픈 포인트는 “13/14를 그대로 두고 patch만 적용”이 안 된다는 점입니다. Netlify는 13.x/14.x에는 패치 버전이 없다고 명확히 말합니다.[^3]

즉, 선택지는 둘 중 하나입니다.

- 기능 리스크를 감수하고 15 또는 16으로 올린다.
- 보안 리스크를 감수하고 13/14에 머문다.

나는 대부분의 제품 팀에서 후자는 선택지에서 제외된다고 봅니다. 결국 업그레이드는 해야 합니다. 그러면 남는 문제는 “어떤 순서로 올리면 구조 리팩터링 비용과 릴리스 리스크를 줄일 수 있냐”입니다.

### 1단계: 버전 업그레이드 전에 boundary를 옮깁니다

가장 먼저 할 일은 Next 버전 업이 아닙니다. 코드 구조를 먼저 바꿉니다.

- middleware/proxy에서 하던 auth check를 Server Actions/Route Handlers/DAL로 이동
- middleware/proxy는 redirect만 남기고, 나머지는 제거
- Route Handler와 Server Action을 외부에서 직접 때릴 수 있다고 가정하고 401/403을 제대로 내보내기

이 순서의 장점은, 구조 변경이 기존 버전에서도 대부분 가능하다는 점입니다. 업그레이드와 리팩터링을 한 PR에 섞으면, 실패했을 때 원인 분리가 안 됩니다.

### 2단계: Next.js 14 → 15로 올릴 때는 “패치 버전 고정”이 핵심입니다

공식 문서의 15 업그레이드 가이드는 codemod를 제공하며, 수동으로 올릴 경우 next/react/react-dom/eslint-config-next를 최신으로 올리라고 안내합니다.[^9]

하지만 보안 대응 관점에서 더 중요한 건 “15.x 중에서도 패치가 포함된 최소 버전”을 명확히 잡는 것입니다.

- 15 라인을 유지한다면 15.5.31 이상이 필요합니다.[^1]

이때 조직 내 릴리스 프로세스가 느리면, `next@latest` 같은 범용 정책은 오히려 위험합니다. 최신을 받는 과정에서 추가적인 변경이 섞일 수 있어서입니다. 보안 릴리스 대응은 “최신”이 아니라 “패치 포함 최소 버전 이상”이 목표인 편이 안정적입니다.

### 3단계: Next.js 15 → 16은 proxy 전환과 함께 진행합니다

Next.js 16 업그레이드 가이드는 middleware 관례를 proxy로 마이그레이션하는 항목을 포함합니다.[^10]

또한 proxy 문서 자체가 codemod(`middleware-to-proxy`)를 제공합니다.[^2]

이 전환은 단순 rename 같지만, 팀 커뮤니케이션 측면에서 효과가 큽니다.

- 파일명이 `middleware.ts`일 때는 “여기서 다 처리할 수 있지 않나”라는 착각이 계속 나옵니다.
- 파일명이 `proxy.ts`가 되면 “이건 네트워크 앞단 처리”라는 메시지가 코드베이스에 각인됩니다.

이름 하나가 아키텍처 문화를 바꿉니다.

### Netlify 같이 어댑터/플러그인이 끼는 경우는 추가 확인이 필요합니다

Netlify는 이번 이슈 중 하나(GHSA-v3w4-h9c5-whmh)가 Netlify 어댑터에도 수정이 필요해서 `@netlify/plugin-nextjs` 업데이트가 필요하다고 안내합니다.[^3]

이건 중요한 운영 포인트입니다.

- Next.js 버전만 올렸는데 배포 환경 특성 때문에 완전히 해결되지 않는 경우가 생깁니다.
- 그래서 boundary를 proxy에 두면, “배포 어댑터 업데이트 여부”까지 authorization 모델에 끼어들게 됩니다.

반면 boundary가 DAL에 있으면, 어댑터 이슈는 트래픽/라우팅 품질 문제로 분리됩니다.

## 회의론: proxy에서 막으면 빠른데 왜 굳이 DAL까지 내려가야 하나

실무에서 나오는 반론을 정리하면 대체로 이렇습니다.

1) proxy에서 막으면 페이지 렌더링도 줄고 비용이 줄지 않나
2) route handler마다 auth 넣으면 중복이 심해지지 않나
3) data access layer까지 가면 코드가 과하게 커지지 않나

내 결론은, 비용과 복잡도 모두 proxy에 경계를 두는 쪽이 장기적으로 더 커집니다.

- proxy에서 막는 건 “렌더링 비용”을 줄이는 최적화고, auth boundary는 “데이터 유출/권한 상승을 막는” 안전장치입니다. 둘은 목적이 다릅니다.
- 중복은 wrapper/유틸로 해결할 수 있지만, 경계의 위치는 유틸로 해결이 안 됩니다. 경계를 잘못 잡으면 유틸이 오히려 위험을 중앙화합니다.
- DAL은 커지기 쉽습니다. 그래서 나는 DAL을 처음부터 거창한 레이어로 만들지 않고, server-only + DTO + userId 강제 정도만 먼저 잡고 시작합니다. 이 정도만으로도 proxy bypass 계열 문제 대부분은 “있어도 영향 없음” 상태가 됩니다.

Next.js가 이번에 분류 정책을 바꾼 것도 같은 맥락입니다. Proxy bypass를 취약점으로 취급하지 않겠다는 말은, 앞으로도 proxy 계층을 보안 경계로 강화하는 방향의 투자를 하지 않겠다는 신호로 읽힙니다.[^1]

## 도입 판단 기준: 이 구조가 필요한 팀, 굳이 안 해도 되는 팀

이 구조가 특히 필요한 경우:

- 외부 연동이 많고 Route Handlers가 다양한 경우(웹훅, 업로드, 파트너 API)
- Server Actions를 적극적으로 쓰는 경우
- monorepo/멀티팀 환경에서 boundary 실수(클라이언트로 데이터 새는 실수, auth 누락)가 반복되는 경우
- 배포 환경이 Vercel/Netlify/자가 호스팅 등으로 섞여 있어 proxy 동작이 환경별로 달라질 수 있는 경우

반대로 이 구조가 과할 수 있는 경우도 있습니다.

- 데이터가 거의 없고 public 콘텐츠 중심의 사이트
- 인증은 있지만 authorization이 단순(로그인 여부만 체크)하고 private 데이터가 적은 경우

다만 “지금은 단순하다”는 이유로 proxy에 경계를 두면, 나중에 authorization이 복잡해질 때 구조를 갈아엎게 됩니다. 이번 릴리스는 그 시점을 앞당긴 이벤트에 가깝습니다.

내가 이번 보안 릴리스를 계기로 정리한 결론은 하나입니다. Proxy는 UX/운영 레이어로 남기고, authorization은 데이터에 가까운 코드(Server Components/Server Actions/Route Handlers/DAO)로 옮겨야 합니다.

## 참고 자료

- [December 2026 Security Release](https://nextjs.org/blog/december-2026-security-release)
- [Netlify Security Update: Multiple vulnerabilities in Next.js (December 2026)](https://main--www.netlify.com/changelog/2026-12-15-nextjs-security-vulnerabilities/)
- [Authorization bypass in Next.js middleware (proxy) via duplicate query parameters (GHSA-v3w4-h9c5-whmh)](https://github.com/vercel/next.js/security/advisories/GHSA-v3w4-h9c5-whmh)
- [Platform credential disclosure via Server Action redirect chains in Next.js App Router (GHSA-4f2j-f7g9-g3gf)](https://github.com/vercel/next.js/security/advisories/GHSA-4f2j-f7g9-g3gf)
- [Unsafe distDir exposes private build artifacts and Server Action encryption keys (GHSA-rq6j-fh97-5944)](https://github.com/vercel/next.js/security/advisories/GHSA-rq6j-fh97-5944)
- [Unauthenticated denial of service in Next.js automatic HEAD handling of streaming Route Handlers (GHSA-88fg-wmqf-r2vf)](https://github.com/vercel/next.js/security/advisories/GHSA-88fg-wmqf-r2vf)
- [proxy.js API Reference](https://nextjs.org/docs/app/api-reference/file-conventions/proxy)
- [How to implement authentication in Next.js](https://nextjs.org/docs/app/guides/authentication)
- [How to upgrade to version 15](https://nextjs.org/docs/app/guides/upgrading/version-15)
- [How to upgrade to version 16](https://nextjs.org/docs/app/guides/upgrading/version-16)
- [Next.js 16.5: 모노레포 CI 비용을 줄이는 캐시·업그레이드](https://daewooki.github.io/posts/nextjs-165-monorepo-ci-caching-upgrade/)
- [프롬프트 인젝션은 신뢰 경계를 설계하는 문제다: LLM Guardrail 심층 분석](https://daewooki.github.io/posts/trust-boundary-2026-6-llm-guardrail-1/)

[^1]: <https://nextjs.org/blog/december-2026-security-release>
[^2]: <https://nextjs.org/docs/app/api-reference/file-conventions/proxy>
[^3]: <https://main--www.netlify.com/changelog/2026-12-15-nextjs-security-vulnerabilities/>
[^4]: <https://nextjs.org/docs/13/app/building-your-application/data-fetching/server-actions-and-mutations>
[^5]: <https://github.com/vercel/next.js/security/advisories/GHSA-4f2j-f7g9-g3gf>
[^6]: <https://nextjs.org/docs/app/guides/authentication>
[^7]: <https://github.com/vercel/next.js/security/advisories/GHSA-v3w4-h9c5-whmh>
[^8]: <https://daewooki.github.io/posts/trust-boundary-2026-6-llm-guardrail-1/>
[^9]: <https://nextjs.org/docs/app/guides/upgrading/version-15>
[^10]: <https://nextjs.org/docs/app/guides/upgrading/version-16>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
