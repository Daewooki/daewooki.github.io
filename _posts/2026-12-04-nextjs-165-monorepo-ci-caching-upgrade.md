---
title: "Next.js 16.5: 모노레포 CI 비용을 줄이는 캐시·업그레이드"
description: "Turbopack 빌드 개선을 CI 병렬화와 연결하고, cross-deployment caching 키 경계를 운영 계약으로 고정하며, next upgrade --ci를 PR 자동화로 편입합니다."
date: 2026-12-04 09:41:54 +0900
categories: ["Frontend", "Next.js"]
tags: ["nextjs", "turbopack", "github-actions", "monorepo", "caching", "vercel"]
render_with_liquid: false
---

Next.js 16.5는 기능 추가보다 운영 비용 구조를 흔드는 쪽에 가깝습니다. 2026년 12월 2일 공개된 릴리스 노트에서 핵심을 세 줄로 요약하면 이렇습니다. Turbopack 기반 production build가 크게 빨라졌고, `'use cache: remote'`가 이전 배포의 remote cache를 재사용할 수 있게 되었고, `next upgrade --ci`로 CI가 스스로 업그레이드 PR을 여는 흐름이 공식화됐습니다.[^1]

이 셋을 “좋은 기능”으로만 받아들이면 팀에는 일이 더 늘어납니다. 반대로 모노레포/CI 비용 관점에서 작업 단위를 다시 쪼개고, 캐시 키의 경계를 팀 규칙으로 박아 넣고, 업그레이드 PR의 권한·감사 로그·리뷰 프로세스까지 포함해 표준화를 하면, 꾸준히 빠지는 비용을 구조적으로 줄일 수 있습니다.

아래 내용은 Next 기반 서비스(혹은 사내 템플릿)를 운영하는 팀이 16.5를 “도입했다”가 아니라 “워크플로에 녹였다”라고 말할 수 있게 만드는 쪽에 초점을 둡니다.

## 16.5에서 비용 구조가 바뀌는 지점: 더 빠른 빌드가 아니라 더 싼 병렬화

CI 비용을 잡아먹는 건 단일 `next build`의 실행 시간만이 아닙니다.

- PR마다 도는 검증 작업의 개수(린트/타입체크/테스트/빌드/번들 리포트)
- 모노레포에서 “영향 없는 앱”까지 같이 빌드되는 낭비
- 캐시 미스가 발생했을 때 리커버리 비용(재시도, 재실행, 개발자 대기 시간)
- 캐시가 잘못 맞았을 때의 장애 비용(스테일 데이터, 잘못된 설정이 섞인 결과)

16.5에서 Turbopack build 벤치마크가 크게 개선된 건 단순히 몇 분 아끼는 문제가 아니라, **빌드 컨테이너를 더 작게 쪼개 병렬화하는 선택지가 현실화**되는 게 포인트입니다.

릴리스 노트에서 Next.js 팀이 제시한 수치를 보면, Vercel 대시보드 컴파일 벤치마크(30코어/60GB 머신) 기준 cold compilation이 16.4.6의 183초에서 16.5.0의 44초로 줄었습니다. warm cache도 12.0초에서 4.4초로 감소했습니다. 메모리는 cold cache 기준 24.1GB에서 15.0GB로 줄었고, on-disk cache도 2.96GB에서 2.56GB로 감소했습니다.[^1]

이런 변화는 “한 번 빌드가 빨라졌다”로 끝내면 효과가 제한적입니다. 운영 관점에서는 아래처럼 연결해야 합니다.

1) 기존에는 빌드가 느리고 메모리를 많이 먹어서, 어차피 큰 러너 한 대에서 순차로 돌리는 편이 안전했습니다.

2) 16.5 이후에는 빌드와 캐시의 리소스 프로파일이 개선되면서, 작업을 더 많이 쪼개도(즉 병렬화를 더 공격적으로 해도) 러너 OOM이나 디스크 부족으로 실패하는 비율이 떨어집니다.[^1]

3) 병렬화가 가능해지면, 모노레포에서는 “영향 범위별로 잡을 나누는 것”이 곧 비용 최적화가 됩니다. 영향 없는 앱은 아예 빌드를 건너뛰고, 영향 있는 앱은 병렬로 빌드하며, 번들 리포트는 변경된 앱에만 생성하게 만들 수 있습니다.

내 경우 Next.js 16.4에서 Turbopack 캐시와 CI 비용을 한 번 정리해 둔 적이 있는데, 그 글은 “캐시를 어떻게 써야 CI가 싸지는가”의 큰 그림에 가깝습니다. 16.5에서는 그 그림을 더 강하게 밀 수 있는 근거(시간/메모리/캐시 크기)가 공식 수치로 제시됐고, cross-deployment caching과 upgrade automation이 들어오면서 표준화 범위가 넓어졌습니다.

- [Next.js 16.4: Turbopack 캐시·번들 최적화로 모노레포 CI 비용 다시 보기](https://daewooki.github.io/posts/nextjs-164-turbopack-cache-ci-cost/)

## Turbopack 16.5 성능을 CI 병렬화 전략으로 환산하기

여기서 말하는 병렬화는 “잡을 무작정 늘리자”가 아니라, **비싼 잡을 줄이고 싼 잡을 늘리는** 구조로 가야 합니다. Next 모노레포에서 흔히 비싼 잡은 아래 세 가지입니다.

- production build (`next build`)
- e2e(Playwright 등)
- 타입체크/테스트가 전체 워크스페이스를 핥는 형태로 설계된 경우

16.5의 Turbopack 개선은 production build의 리소스 폭발 위험을 줄여 주므로(메모리 38% 감소, 디스크 캐시 14% 감소 같은 수치가 직접적으로 말해줍니다)[^1], 병렬화 설계를 조금 더 과감하게 가져갈 수 있습니다.

### 작업 단위를 “패키지”가 아니라 “배포 단위”로 쪼갭니다

모노레포에서 가장 흔한 실수는, lint/typecheck/test/build를 모두 “패키지 기준”으로 나누는 겁니다. 라이브러리는 배포 단위가 아니고, 앱이 배포 단위입니다. 비용을 줄이려면 최종적으로 “앱 단위”로 묶어서 판단해야 합니다.

- libs는 변경되면 앱에 영향을 주지만, libs 자체를 배포하지 않는다면 CI의 병목은 결국 앱 build에서 터집니다.
- 그러면 CI는 “어떤 앱이 영향을 받는지”를 먼저 계산하고, 영향을 받는 앱에만 build/번들 분석/e2e를 붙이는 형태가 됩니다.

Turbopack build가 빨라진 만큼, 앱 단위 병렬화를 도입할 때 “각 잡이 캐시가 없으면 너무 오래 걸린다”라는 반발이 약해집니다. cold compile이 4.2배 빨라졌다는 수치는 그 반발을 정면으로 반박하기 좋습니다.[^1]

### GitHub Actions에서 현실적인 병렬화 예시

아래는 “앱 단위로 build를 병렬화”하면서, 변경 없는 앱은 건너뛰는 형태의 워크플로 뼈대입니다. 핵심은 두 가지입니다.

- 변경 감지: `git diff` 기반이든, turborepo의 filter든, 사내 도구든 상관 없는데 결과는 결국 `AFFECTED_APPS=[...]` 형태로 만들면 됩니다.
- build 잡은 matrix로 분해하고, 각 matrix가 자기 앱만 빌드합니다.

```yaml
# .github/workflows/ci.yml
name: ci

on:
  pull_request:

jobs:
  detect:
    runs-on: ubuntu-latest
    outputs:
      apps: ${{ steps.detect.outputs.apps }}
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - id: detect
        shell: bash
        run: |
          # 예시: apps/ 아래 변경된 디렉터리만 추출
          set -euo pipefail
          BASE_SHA="${{ github.event.pull_request.base.sha }}"
          HEAD_SHA="${{ github.sha }}"

          CHANGED=$(git diff --name-only "$BASE_SHA" "$HEAD_SHA" || true)
          APPS=$(echo "$CHANGED" | awk -F/ '$1=="apps" {print $2}' | sort -u | jq -R -s -c 'split("\n")[:-1]')

          # 변경이 없으면 빈 배열
          if [ "$APPS" = "" ] || [ "$APPS" = "null" ]; then
            APPS="[]"
          fi

          echo "apps=$APPS" >> "$GITHUB_OUTPUT"

  build:
    needs: detect
    if: ${{ fromJson(needs.detect.outputs.apps)[0] != null }}
    strategy:
      fail-fast: false
      matrix:
        app: ${{ fromJson(needs.detect.outputs.apps) }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # 여기는 팀 표준에 맞게 pnpm/yarn/npm 설정
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: 'npm'

      - name: Install
        run: npm ci

      - name: Build (app only)
        run: |
          cd apps/${{ matrix.app }}
          npm run build

      - name: Bundle report (only on changed apps)
        run: |
          cd apps/${{ matrix.app }}
          npm run build -- --analyze
```

여기서 `next build --analyze`를 “번들 분석을 위해 한 번 더 컴파일”하지 않는 방식으로 바꿀 수 있다는 점이 16.5에 추가된 작은데 큰 변화입니다. 릴리스 노트에서는 `next build --analyze`로 production build의 컴파일 스텝에서 바로 번들 리포트를 생성한다고 명시합니다.[^1]

이걸 팀 워크플로에 붙일 때 중요한 건, 번들 리포트를 “항상 생성”이 아니라 “변경된 앱에만 생성”으로 제한하는 겁니다. 번들 리포트는 저장/업로드 비용도 있고, PR 코멘트로 요약할수록 개발자 시간이 들어갑니다. 병렬화는 잡을 늘리는 대신, 이런 부가 비용을 줄이는 쪽으로 균형을 잡아야 합니다.

### 디스크 캐시 cleanup이 기본값이 된 걸 CI 운영 규칙에 반영합니다

16.5에서는 Turbopack의 garbage collector가 기본 활성화되었다고 릴리스 노트에 적혀 있습니다.[^1]

이 변화가 팀 CI에서 의미 있는 이유는, 캐시가 “변경 횟수에 비례해서 끝없이 커지는 문제”가 줄어든다는 점입니다. 캐시를 잘 쓰는 팀일수록 `.next/cache` 또는 Turbopack 캐시 디렉터리를 러너에 보존하려는 욕심이 생기는데, 캐시가 누적되면서 오히려 IO/스토리지 비용이 늘고, 때로는 “캐시가 커져서 실패” 같은 자살골이 납니다.

GC 기본 활성화는 그 위험을 줄여 주지만, 동시에 운영 규칙을 정리해야 합니다.

- 캐시를 영구 자산처럼 다루지 않습니다. 캐시는 언제든 지워져도 되는 것으로 취급합니다.
- 캐시 손상/권한 문제로 읽기 실패가 발생할 수 있다는 전제로, 캐시 restore 실패 시에도 빌드가 진행되게 설계합니다.
- 캐시가 효과를 내는 구간(예: warm build)을 모니터링하고, 효과가 없으면 캐시 전략을 과감히 폐기합니다.

## Cross-deployment caching: 캐시 키 경계를 운영 계약으로 고정하기

16.5의 cross-deployment caching은 `'use cache: remote'`를 쓰는 팀에게는 성격이 완전히 다릅니다.

이전에는 새 버전 배포가 곧 remote cache reset에 가까웠습니다. 릴리스 노트에서도 “이전에는 build/deployment ID를 cache key에 포함했기 때문에, 재배포하면 캐시를 재사용하지 못했다”라고 설명합니다.[^1]

16.5에서는 Turbopack이 cached function과 그 dependencies를 스캔해서 cache key를 함수 자체, 의존 코드, 그리고 읽는 environment 값으로 구성한다고 명시합니다. 그리고 transitive imports나 읽는 env 값이 바뀌면 재사용을 중단한다고도 적혀 있습니다.[^1]

여기서 팀이 해야 할 일은 “이제 캐시 재사용되니까 빨라지겠네”가 아니라, 캐시 키의 경계를 **문서로 고정**하는 겁니다. 캐시 키 경계가 사람마다 다르게 이해되면, 어느 순간부터는 캐시가 비용을 줄이는 게 아니라 장애를 만드는 장치가 됩니다.

### 운영 계약 1: cached code에서 env를 읽는 방법을 제한합니다

릴리스 노트는 fallback 조건을 분명히 적어 둡니다. Turbopack이 함수가 의존하는 모든 것을 결정할 수 없으면 deployment-specific key로 fallback한다고 하고, 특히 `process.env`를 동적으로 접근하는 경우(`process.env[variable]` 또는 `parseConfig(process.env)`)가 그렇다고 합니다.[^1]

공식 문서의 `'use cache: remote'` 레퍼런스도 같은 방향으로 더 구체적으로 못을 박습니다.

- dynamic `process.env` access가 있으면 이전 배포의 entry를 재사용할 수 없습니다.
- webpack builds에서는 cache key에 build ID가 항상 포함됩니다.
- 재사용성을 유지하려면 cached code에서 env는 “이름으로 직접 읽어라”고 예시를 듭니다.[^2]

이걸 그대로 운영 계약으로 만들면 됩니다.

- cached function(또는 그 transitive import)에서 `process.env`를 읽을 수는 있지만, 반드시 `process.env.API_URL`처럼 정적 접근만 허용
- `process.env`를 통째로 넘겨서 파싱하는 유틸(`parseConfig(process.env)`) 금지
- region/tenant 같은 런타임 변동값은 env가 아니라 함수 인자(즉 cache key의 입력)로 모델링

문서에 있는 예시가 그대로 규칙의 근거가 됩니다.[^2]

#### 코드 레벨에서 강제하는 방법(현실적인 형태)

문서만 써 놓고 끝내면 안 지켜집니다. 내 경우는 보통 “팀 표준 config 모듈”을 하나 만들어서, cached code는 무조건 그 모듈만 통해 env를 읽게 만듭니다.

```ts
// packages/config/src/env.ts

export const ENV = {
  PRICING_API_URL: process.env.PRICING_API_URL ?? 'https://pricing.example.com',
  // 필요한 값만 명시적으로 나열
} as const
```

그리고 cached function에서는 `process.env`를 직접 만지지 않습니다.

```ts
// apps/web/app/catalog/data.ts
import { ENV } from '@acme/config/env'

export async function getProduct(id: string) {
  'use cache: remote'

  const res = await fetch(`${ENV.PRICING_API_URL}/products/${id}`, {
    cache: 'no-store',
  })

  if (!res.ok) throw new Error('pricing api error')
  return res.json()
}
```

이 패턴의 장점은 단순합니다.

- `ENV` 파일이 “정적 env 접근”만 가지도록 리뷰하기 쉬움
- cached function에서 실수로 `process.env[dynamic]`를 쓰는 걸 줄임
- env가 바뀌면 key가 바뀌어야 한다는 의도를 코드 구조로 드러냄

여기서 중요한 건, 이게 성능 최적화가 아니라 **캐시 키의 예측 가능성**을 확보하는 작업이라는 점입니다.

### 운영 계약 2: cache key에 포함시키면 안 되는 값을 정의합니다

`'use cache: remote'`는 함수 전체를 캐싱합니다. 문서에서도 cache key에 어떤 값을 포함할지 신중하라고 경고합니다. 값이 다양하면 entry가 쪼개져서 cache utilization이 떨어진다고 설명합니다.[^2]

이건 모노레포/CI 비용과도 연결됩니다.

- 캐시가 잘 먹으면, 배포 직후에도 DB/API 부하가 줄고, cold start나 백엔드 비용이 줄어듭니다.
- 캐시가 안 먹으면, 배포가 잦은 팀일수록 배포 후 캐시 워밍 때문에 동일 요청이 폭주합니다.
- entry가 과도하게 분산되면 hit rate가 떨어지고, 결국 캐시 인프라 비용만 남습니다.

따라서 “무엇을 key로 삼을지”는 애플리케이션 로직이 아니라 운영 비용의 문제입니다.

내 기준으로는 다음을 운영 계약에 넣는 편입니다.

- cache key의 파라미터는 최대 2~3개 수준으로 제한(예: `productId`, `currency` 정도)
- free-form 검색어, 정렬 옵션 같은 값은 remote function 캐시 대신 `fetch` cache(`force-cache` + tags)나 CDN 계층에서 처리
- 유저별 값(cookie에서 가져오는 preference 등)은 “유저 id”를 key에 넣지 않고, 공유 가능한 수준으로만 정규화(예: currency code)

문서 예시도 “쿠키에서 currency를 읽되, 캐시 키는 currency로 공유된다”는 방향의 패턴을 보여줍니다.[^2]

### 운영 계약 3: cross-deploy 재사용이 안 되는 상황을 ‘fallback’으로 명명합니다

릴리스 노트에서 가장 중요한 문장은 이것입니다.

- Turbopack이 의존성을 완전히 결정하지 못하면, Next.js는 deployment-specific key로 fallback한다.[^1]

이 fallback은 실패가 아닙니다. 정상 동작입니다. 문제는 팀이 fallback을 “모르게 되는 상황”입니다.

- 어떤 팀원은 cache가 cross-deploy로 공유된다고 믿고, 운영 계획(예: 배포 직후 트래픽 스파이크)을 세움
- 실제로는 특정 모듈에서 `parseConfig(process.env)`를 쓰고 있어서 매 배포마다 key가 달라짐
- 결과적으로 배포할 때마다 캐시가 미스 → DB 부하 → 장애

그래서 문서화할 때는 “cross-deploy caching이 된다/안 된다”가 아니라, **fallback 조건을 운영 계약으로 못 박아야** 합니다.

- fallback 트리거: dynamic env access, 분석 불가능한 의존성, webpack build 등[^2]
- fallback 발생 시 기대 효과가 사라지는 구간: 배포 직후(초기 hit rate), 비용(백엔드 트래픽), 지연(캐시 미스)
- fallback을 감지하는 방법: (가능하면) hit rate 모니터링과 배포 이벤트 상관관계로 확인

여기서 한 가지 현실적인 함정이 있습니다.

Vercel 문서의 Runtime Cache 페이지는 2026년 8월 28일 업데이트 기준으로 “Next.js 16의 `use cache: remote`는 새 배포 후 이전 배포의 entry를 읽을 수 없다(not readable after a new deployment today)”고 표기하고 있습니다.[^3]

반면 Next.js 16.5 릴리스 노트는 “이제 재사용할 수 있다”고 말합니다.[^1]

이 불일치는 누가 맞냐의 문제가 아니라, 팀 운영 계약에 이렇게 적어야 한다는 신호입니다.

- 플랫폼 문서가 릴리스와 동시에 업데이트되지 않을 수 있음
- 실제로 cross-deploy 재사용이 성립하려면 “Next가 쓰는 key 스킴”과 “플랫폼이 저장하는 스코프(owner/project/environment/item key)”가 함께 맞아야 함
- 따라서 배포 플랫폼(Vercel/자체 인프라/edge)별로 검증해야 함

Vercel 문서에는 Runtime cache가 “deployments across로 저장은 유지되며, storage scope는 owner/project/environment/item key에 의해 결정되고 deployment component는 없다”고 적혀 있습니다. 결국 읽을 수 있느냐는 프레임워크가 어떤 key로 쓰느냐에 달려 있습니다.[^3]

즉, 16.5의 변화는 Next 쪽의 key 스킴이 바뀌었다는 뜻이고, 팀은 이걸 ‘검증해야 하는 계약 변경’으로 받아들여야 합니다.

## 의존성 추적 실패와 동적 env로 인한 fallback을 방치하지 않는 방법

cross-deploy caching을 실전에 넣으면 결국 질문이 하나로 수렴합니다.

- “우리 서비스에서 이 캐시는 배포를 넘어 재사용되는가?”

프레임워크 내부 key를 사람이 직접 보긴 어렵고, 로컬에서는 remote cache 계층이 실제 프로덕션과 다를 수 있습니다. 그래서 나는 보통 아래 두 가지로 접근합니다.

### 1) 캐시를 성능 기능이 아니라 ‘트래픽 완충 장치’로 취급합니다

캐시의 목적을 “응답을 빠르게”가 아니라 “배포 직후 트래픽/비용 스파이크를 줄인다”로 정의하면, 관찰 지표도 달라집니다.

- 배포 직후 10~30분 동안의 DB QPS, 외부 API 호출 수
- 캐시 hit rate(가능한 경우)
- 배포 직후 p95/p99 latency

Vercel Runtime Cache 문서는 관찰 가능성(Observability) 섹션을 통해 hit rate 등을 볼 수 있다고 언급합니다.[^3]

### 2) fallback을 줄이는 PR은 성능 PR이 아니라 ‘운영 안정화 PR’로 분류합니다

예를 들어 `parseConfig(process.env)`를 없애고 env를 정적으로 읽게 고치는 작업은, 겉보기에는 리팩터링입니다. 하지만 16.5 이후에는 “배포 간 캐시 재사용”이라는 동작 계약에 직접 영향을 줍니다.

그래서 PR 템플릿에 체크 항목을 두는 게 낫습니다.

- cached code에서 env를 정적으로 읽는가
- transitive import가 런타임에 동적으로 바뀌지 않는가(예: 조건부 require, 동적 import로 설정 로딩)
- webpack build 경로로 돌아가지 않는가(문서상 webpack은 build ID를 key에 포함)[^2]

이걸 팀 규칙으로 만들면, cross-deploy caching은 도입 이후부터가 시작입니다.

## next upgrade --ci: ‘자동 업그레이드’가 아니라 ‘권한과 감사 로그를 갖춘 PR 발행’

16.5에서 `next upgrade --ci`는 릴리스 노트에 “GitHub Actions 워크플로를 설정하고, 새 릴리스가 나오면 코딩 에이전트가 업그레이드 PR을 연다”고 소개됩니다.[^1]

여기서 팀이 착각하기 쉬운 포인트가 하나 있습니다.

- 이건 “업그레이드를 자동으로 한다”가 아니라, “업그레이드 PR을 자동으로 발행한다”입니다.

리뷰/승인/배포는 여전히 사람의 영역이어야 하고, 그래야 감사 로그와 책임 경계가 명확해집니다.

### 설정 흐름에서 이미 드러나는 운영 요구사항

공식 문서 [Upgrade with a coding agent](https://nextjs.org/docs/app/guides/upgrading/agent-upgrade)에서 `--ci`의 요구사항을 구체적으로 적어 둡니다.[^4]

- `npx next@canary upgrade --ci`를 실행하면 GitHub CLI를 써서 워크플로를 추가하는 PR을 연다[^4]
- 설정을 위해서는 GitHub.com origin, `gh` 로그인, workflow 파일을 추가할 수 있는 권한이 필요[^4]
- “단일 app + 단일 lockfile”이 전제이며, workspaces는 지원하지 않고, Yarn 2+도 지원하지 않으며, Bun도 지원하지 않는다[^4]

이 마지막 항목이 모노레포 팀에게는 가장 중요합니다. Next.js가 제공하는 `--ci`는 현재 형태로는 전형적인 “pnpm workspace 기반 모노레포”와 바로 맞지 않습니다.

그래서 모노레포에서의 접근은 둘 중 하나로 갈립니다.

1) 사내 템플릿/레퍼런스 앱(단일 앱 레포)을 따로 운영하고, 거기서 `next upgrade --ci`로 업그레이드 PR을 먼저 받는다.
2) 모노레포에서는 `--ci`를 그대로 쓰지 않고, `--agent` 흐름을 참고해 팀이 별도 워크플로를 만든다.

어느 쪽이든 16.5가 바꾼 건 “업그레이드가 귀찮다”가 아니라, “업그레이드 PR 발행을 시스템으로 만들 수 있다”입니다.

### secrets와 권한: 최소 권한을 ‘문서’가 아니라 ‘토큰 형태’로 강제합니다

공식 문서는 `--ci` 설정 과정에서 GitHub Actions secrets 두 개를 등록한다고 적습니다.[^4]

- `NEXT_UPGRADE_AGENT_CREDENTIAL`: Codex/Claude Code를 위한 API key 또는 Vercel AI Gateway key 등[^1]
- `NEXT_UPGRADE_PUBLISH_TOKEN`: repository에 대해 Contents/Pull requests 읽기/쓰기 권한을 갖는 fine-grained personal access token[^4]

여기서 운영 포인트는 세 가지입니다.

1) publish token은 반드시 “머신 유저”로 발급합니다. 개인 토큰을 넣으면 퇴사/권한 변경/2FA 정책 등으로 깨질 확률이 높습니다.

2) fine-grained token은 범위를 레포 단위로 제한합니다. GitHub 공식 문서도 fine-grained token의 권한 모델과 관리 방법을 안내합니다.[^5]

3) 토큰 만료/로테이션을 워크플로에 포함합니다. 자동 업그레이드가 멈추는 이유는 대부분 코드가 아니라 토큰 만료입니다.

이건 개발 문화 문제라기보다, **감사 로그와 사고 대응**의 문제입니다. 누가 어떤 권한으로 브랜치를 만들고 PR을 열었는지가 분명해야, 업그레이드 과정에서 사고가 났을 때 원인을 추적할 수 있습니다.

### PR 리뷰 프로세스: 업그레이드 PR을 “보통 PR”로 만들면 실패합니다

자동 업그레이드 PR은 일반 기능 PR과 성격이 다릅니다.

- 변경 범위가 프레임워크/빌드 도구/런타임까지 흔듭니다.
- diff가 커지고, 단순 코드 리뷰로 안전성을 담보하기 어렵습니다.

그래서 나는 업그레이드 PR에는 별도 규칙을 둡니다.

- CODEOWNERS로 프레임워크 업그레이드 관련 파일(`package.json`, lockfile, `next.config.*`, `middleware`, `instrumentation`, `app/`의 RSC 경계)에 리뷰어를 강제
- 업그레이드 PR이 열리면 CI는 “전체 테스트 + 빌드 + 번들 리포트”를 강제 실행(일반 PR보다 엄격)
- merge는 squash가 아니라 merge commit을 선호(감사 로그에서 한 눈에 찾기 쉬움)

이런 규칙은 `next upgrade --ci` 자체가 해결해 주지 않습니다. `--ci`는 PR을 열어 줄 뿐이고, 팀은 그 PR이 통과해야 하는 관문을 정해야 합니다.

### AGENTS.md와 업그레이드 리마인더를 팀 규칙에 편입합니다

Next.js 문서/소스에서는 `experimental.agentUpgrade` 옵션이 업그레이드 정책과 리마인더를 제어하며, `next dev`나 `next build` 과정에서 관리되는 블록을 `AGENTS.md`에 쓴다고 설명합니다.[^6]

이게 실전에서는 은근히 중요합니다.

- 개발자가 로컬에서 작업하다가 “취약점이 있으니 업그레이드하라”는 리마인더를 받는 흐름이 생깁니다.
- 그 리마인더를 무시할지, 즉시 대응할지, `--ci` PR을 기다릴지 팀 합의가 필요합니다.

내 경우는 다음처럼 정리했습니다.

- `experimental.agentUpgrade` 기본값은 `security`로 두고(문서에서도 기본이 `security`라고 설명)[^6], 안정적으로 “취약점 대응”만 자동화 레일에 먼저 올립니다.
- `latest`는 별도 트랙(예: 주 1회)으로 운영합니다. 최신 릴리스 추종은 취향이 아니라 릴리스 리스크 관리 문제라서, 팀이 감당할 수 있는 빈도로 가져가야 합니다.

## Safe image optimization: 이미지 디코딩을 ‘앱 프로세스의 책임’에서 분리하기

이미지 최적화는 기능이 아니라 공격 표면입니다. 특히 self-hosting 환경에서 Next의 image optimizer를 직접 돌리는 팀은, “이미지 디코딩이 Node 프로세스 안에서 돈다”는 사실 자체가 부담입니다.

16.5 릴리스 노트는 safe mode를 다음처럼 설명합니다.

- `next/image` 최적화의 새로운 experimental 구현
- sandboxing과 memory-safe image decoders를 사용해서 untrusted image 처리의 보안 리스크를 낮춤[^1]

설정은 `experimental.imgOptSafeMode: true`로 켜라고 안내합니다.[^1]

```ts
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  experimental: {
    imgOptSafeMode: true,
  },
}

export default nextConfig
```

또 중요한 문장이 하나 더 있습니다.

- Vercel 같은 플랫폼이 자체 이미지 최적화 서비스를 제공하는 경우, 이 옵션은 production에서 무시될 수 있다(이미 플랫폼에서 유사한 보호를 제공한다)[^1]

즉, 이건 “모든 팀이 당장 켜야 하는 옵션”이 아니라, **어디서 이미지 최적화를 실행하고 있는지**에 따라 위험 모델이 달라지는 옵션입니다.

### safe mode의 내부 안전 모델을 ‘운영 정책’으로 바꾸는 포인트

safe mode는 내부적으로 `@next/safe-image-optimization` 프로젝트와 연결되어 있고, 그 safety 모델 문서는 꽤 구체적입니다.

- 메모리 안전 Rust 디코더(image-rs 생태계)를 사용해 JPEG/PNG/WebP/GIF/TIFF 등을 디코딩한다고 설명합니다.
- AVIF는 `avif-decode`를 사용한다고 적혀 있고, SVG는 `resvg`로 렌더링하며 외부 파일/네트워크 URL은 로드하지 않고 `<image>`는 inline `data:`만 허용한다고 명시합니다.
- SVG는 기본적으로 거부되고, 명시적으로 허용할 때만 받는다고 설명합니다.[^7]

이건 단지 구현 설명이 아니라, 운영 정책으로 바로 치환됩니다.

- 외부 URL 이미지를 최적화하는 제품(예: 유저가 URL을 붙여넣는 기능)이 있다면 safe mode 도입 우선순위가 높습니다.
- SVG를 허용하는 제품이라면 “SVG를 왜 받아야 하는지”부터 재검토해야 합니다. safe mode도 SVG를 기본적으로 거부하는 방향을 택하고 있습니다.[^7]

그리고 safety.md는 seccomp 실패 시 동작 같은 운영적인 예외도 언급합니다(예: seccomp 필터 설치 실패 시 worker가 종료되고 `ERR_WORKER_SPAWN`으로 실패한다는 식).[^7]

이런 정보는 “옵션을 켰더니 prod에서 일부 요청이 실패한다” 같은 상황에서 진짜로 필요해집니다. safe mode를 켜는 팀은 반드시 다음도 함께 준비해야 합니다.

- 이미지 최적화 실패 시 fallback(원본 제공, placeholder 제공, unoptimized 전환 등)
- 장애 시 빠른 롤백 플래그(옵션 토글)와 영향 범위(어느 런타임에서 실행되는가)

내 결론은 간단합니다. Vercel에 올려서 플랫폼 최적화를 쓰는 팀은 “이 옵션이 무시될 수 있다”는 문장 때문에 당장 효과를 체감하지 못할 수도 있습니다.[^1] 하지만 self-hosting 팀은 16.5의 safe mode를 “보안 투자 대비 효과가 큰 변화”로 봐야 합니다.

## 표준화 문서로 남겨야 하는 것: 기능이 아니라 계약과 책임 경계

16.5의 세 축(Turbopack build, cross-deployment caching, upgrade automation)은 모두 팀 내부에 계약이 없으면 부작용이 커집니다. 그래서 나는 표준화를 다음 네 문서로 끝냅니다.

### 1) CI 병렬화 정책: 무엇을 병렬화하고 무엇을 묶는가

- 앱 단위로 build를 쪼갠다
- 번들 리포트는 변경된 앱에만 생성한다(`next build --analyze`)[^1]
- 캐시는 언제든 날아가도 되는 것으로 취급한다(GC 기본 활성화도 같은 방향)[^1]

### 2) Cross-deployment caching 계약: 캐시 키 경계와 fallback 조건

- cached code에서 env는 정적 접근만 허용한다[^2]
- dynamic env access가 있으면 deployment-specific key로 fallback한다는 걸 명시한다[^1]
- webpack build에서는 build ID가 포함되어 cross-deploy 재사용이 안 된다는 걸 명시한다[^2]

여기에 “플랫폼 문서가 뒤처질 수 있다”는 사실도 계약에 포함시키는 편이 낫습니다. Vercel 문서가 2026년 8월 기준으로 Next 16의 `use cache: remote`를 새 배포 후 읽을 수 없다고 쓰고 있기 때문입니다.[^3]

### 3) Upgrade PR 운영 규칙: 누가, 어떤 권한으로, 어떤 검증을 통과하는가

- `next upgrade --ci`는 PR을 열 뿐이며, 팀은 merge 규칙을 정해야 합니다.[^1]
- secrets 두 개(`NEXT_UPGRADE_AGENT_CREDENTIAL`, `NEXT_UPGRADE_PUBLISH_TOKEN`)를 머신 유저로 운영하고 최소 권한으로 제한합니다.[^4]
- fine-grained token 운영은 GitHub 공식 문서의 모델에 맞춰 권한을 문서화합니다.[^5]

### 4) 이미지 최적화 위험 모델: 어디서 디코딩이 수행되는가

- Vercel 등 플랫폼 제공 최적화를 쓰는지, self-hosting으로 Next image optimizer를 돌리는지에 따라 대응이 달라집니다. 옵션이 무시될 수 있다는 문장 때문에 더더욱 그렇습니다.[^1]
- safe mode의 안전 모델(메모리 안전 디코더, SVG 처리 정책, seccomp 등)을 서비스 정책으로 번역합니다.[^7]

## 도입 판단: 16.5를 ‘올릴지’가 아니라 ‘표준화할지’의 문제

16.5를 적용할 가치가 있는 팀은 대체로 명확합니다.

- 모노레포에서 PR당 CI 잡이 많고, 영향 없는 앱까지 같이 빌드하는 비용이 크다
- 배포가 잦고, 배포 직후 캐시 미스로 인한 트래픽 스파이크가 반복된다
- 프레임워크 업그레이드가 늘 뒤로 밀리고, 보안 패치가 늦어진다
- self-hosting 환경에서 이미지 최적화의 공격 표면을 줄이고 싶다

반대로 16.5의 핵심 기능은 “토글 켜면 끝”이 아닙니다.

- cross-deployment caching은 캐시 키의 경계를 팀 계약으로 만들어야 효과가 나오고, dynamic env access 같은 fallback 조건을 코드 구조로 강제해야 합니다.[^1]
- `next upgrade --ci`는 권한/토큰/감사 로그/리뷰 정책을 먼저 설계하지 않으면 자동화가 위험해집니다.[^4]
- safe image optimization은 런타임 배치 구조에 따라 무시될 수 있으므로, “우리 시스템에서 실제로 어디가 최적화를 수행하는지”부터 확인해야 합니다.[^1]

내 결론은 이렇습니다. 16.5는 성능 릴리스가 아니라 운영 릴리스입니다. 모노레포/CI 비용을 줄이려면 Turbopack 수치 개선을 병렬화 설계로 환산하고, cross-deployment caching의 캐시 키 경계를 운영 계약으로 못 박고, 업그레이드 PR 발행을 권한과 감사 로그까지 포함한 프로세스로 다뤄야 합니다.

## 참고 자료

- [Next.js 16.5 릴리스 노트](https://nextjs.org/blog/next-16-5)
- [use cache: remote 문서](https://nextjs.org/docs/app/api-reference/directives/use-cache-remote)
- [Upgrade with a coding agent 문서](https://nextjs.org/docs/app/guides/upgrading/agent-upgrade)
- [Vercel Runtime Cache 문서](https://vercel.com/docs/runtime-cache)
- [next-safe-image-optimization 저장소](https://github.com/vercel-labs/next-safe-image-optimization)
- [next-safe-image-optimization safety 모델 문서](https://github.com/vercel-labs/next-safe-image-optimization/blob/main/docs/safety.md)
- [GitHub fine-grained personal access token 관리 문서](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)
- [이전 글: Next.js 16.4 Turbopack 캐시와 CI 비용](https://daewooki.github.io/posts/nextjs-164-turbopack-cache-ci-cost/)

[^1]: <https://nextjs.org/blog/next-16-5>
[^2]: <https://nextjs.org/docs/app/api-reference/directives/use-cache-remote>
[^3]: <https://vercel.com/docs/runtime-cache>
[^4]: <https://nextjs.org/docs/app/guides/upgrading/agent-upgrade>
[^5]: <https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens>
[^6]: <https://github.com/vercel/next.js/blob/canary/docs/01-app/03-api-reference/05-config/01-next-config-js/agentUpgrade.mdx>
[^7]: <https://github.com/vercel-labs/next-safe-image-optimization/blob/main/docs/safety.md>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
