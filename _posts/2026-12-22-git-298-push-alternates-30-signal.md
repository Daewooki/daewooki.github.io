---
title: "Git 2.98: 대형 레포 push 병목 완화와 Git 3.0 전조"
description: "push 경로의 connectivity check와 alternates 성능 병목을 줄인 Git 2.98 변화가 CI·캐시·업그레이드 정책에 남기는 운영 규칙을 정리합니다."
date: 2026-12-22 09:50:39 +0900
categories: ["News", "OpenSource"]
tags: ["git", "monorepo", "ci-cd", "performance", "alternates", "release-notes"]
render_with_liquid: false
---

## 2.98이라는 버전 점프가 의미하는 것

Git 2.98.0은 2026-12-21에 릴리스됐고, GitHub는 같은 날 [Highlights from Git 2.98](https://blog.github.com/open-source/git/highlights-from-git-2-98/)로 변경점을 요약했습니다.[^1]

이번 릴리스가 운영 관점에서 중요한 이유는 두 가지입니다.

첫째, **push 경로에서 “레포 크기”가 그대로 비용으로 환산되던 구간**(connectivity check)을 구조적으로 줄였습니다. GitHub 측정치로는 11개 대형 monorepo에서 connectivity check CPU가 68%~98% 줄었고, push 처리 시간 중앙값이 몇 개 레포에서 1.5~3.3초 감소했다고 합니다.[^1]

둘째, 2.56에서 2.98로의 버전 스킵 자체가 Git 3.0 준비 신호입니다. GitHub 설명은 “2.98은 정상 기능 릴리스, 다음은 2.99 기능 릴리스, 그다음은 동일한 버그픽스를 담되 기본값을 바꾼 3.0.0과 기본값을 바꾸지 않은 2.99.1을 함께 내는” 형태를 제시합니다.[^1] 이 모델은 팀 단위 업그레이드에서 흔히 실패하는 포인트(서버/클라이언트 버전 매트릭스, 툴링 호환성, 빌드 환경)를 미리 점검하라는 메시지에 가깝습니다.

Git 3.0에서 바뀔 가능성이 큰 항목으로 GitHub는 SHA-256 기본화, reftable 기본화, 빌드에 Rust toolchain 필요 등을 예시로 들었습니다.[^1] Git 자체는 “향후 큰 버전 경계에서 켜질 breaking change를 미리 켠 빌드”라는 문서를 제공하고 있고, 2.98 시점의 내용은 [BreakingChanges 문서](https://git-scm.com/docs/BreakingChanges/2.98.0)에 정리돼 있습니다.[^2]

이 글은 Git 2.98을 “성능 좋아졌다” 수준으로 끝내지 않고, 대형 monorepo/대용량 바이너리/오브젝트 공유(alternates, shared object storage) 조직에서 push가 병목이 되는 순간을 기준으로 운영 규칙이 어떻게 달라져야 하는지로 정리합니다.

## push가 느린 조직의 공통 구조: receive-pack의 연결성 검증이 레포 전체를 훑는다

push의 체감 병목은 대개 세 덩어리로 나뉩니다.

- 클라이언트: pack-objects(델타 생성, 압축, 대형 파일 처리), 업로드 대역폭
- 서버: quarantine에 pack을 받아둔 뒤, connectivity check + hooks(pre-receive) + ref update
- 후처리: commit-graph/bitmap 갱신, GC, 외부 인덱싱(검색/코드 인텔리전스)

이 중 “조금만 바꿔도 항상 비싸게 나오는” 구간이 서버의 connectivity check였습니다. 원리는 간단합니다. 서버는 클라이언트가 보내온 새 tip들이 가리키는 모든 오브젝트(commit/tree/blob)가 로컬(또는 promised)로 존재하는지 확인합니다. 이 검증이 없으면 잘린(pack이 일부만 전달됨) 전송이나 악의적 전송이 레포를 망가뜨릴 수 있습니다. Git 기술 문서도 이 검증의 목적을 같은 방향으로 설명합니다.[^3]

문제는 “검증의 안전성 요구” 때문에 구현이 레포 전체 규모에 비례해 커지기 쉬웠다는 점입니다. monorepo에서는 한 커밋이 바꾸는 경로가 작아도, 상위 트리 구조가 거대한 경우가 흔합니다. 전통적인 방식이 boundary commit의 트리를 사실상 넓게 훑는 구조라면, push 1개가 레포의 디렉토리 트리 전체를 건드리는 형태가 됩니다. GitHub는 “한 파일만 바꾸는 1-commit push인데도 부모 커밋의 디렉토리 트리를 전부 읽는다”는 현상을 명시적으로 짚습니다.[^1]

운영에서 이게 문제가 되는 순간은 다음과 같습니다.

- 레포가 크고(파일 수가 많고 tree fan-out이 큼) push 빈도가 높다.
- hidden refs가 많다(대규모 PR refs, refs/changes, refs/pull 등). 수십만 refs는 충분히 현실적이다.
- CI가 shared clone + alternates를 쓰고 shallow/partial clone을 섞는다.
- 서버 hooks가 엄격해 push latency budget이 빡빡하다(예: 3~5초 내 반환을 전제로 tooling이 설계됨).

Git 2.98의 핵심은 이 중 “서버가 어차피 해야 하는 검증을 더 싸게 만드는 방법”을 넣고, alternates 주변의 불필요한 작업을 제거했다는 점입니다.

## Git 2.98의 핵심: transfer.connectivityCheck=incremental/auto

### 무엇이 추가됐나

Git 2.98은 object transfer 시의 connectivity check 알고리즘을 선택하는 설정 `transfer.connectivityCheck`를 도입했고, 기본값은 기존 방식인 `full`이며, 새 알고리즘 `incremental`과 선택 모드 `auto`를 제공합니다. 이 설정은 fetch와 push 모두에 적용된다고 설명됩니다.[^4]

공식 설정 문서의 핵심은 다음입니다.

- `full`(기본): boundary commits의 전체 object closure를 걷는다.
- `incremental`: 들어오는 커밋의 tree를 부모 tree와 diff해 바뀐 엔트리만 재귀적으로 내려가며 검증한다.
- 단, clone/빈 레포로의 push/deepening fetch에서는 `full`로 fallback한다.[^4]

GitHub가 밝힌 구현 디테일은 운영 설계에 직결됩니다.

- incremental은 “oldest to newest”로 커밋을 방문하며, top-level tree를 비교하고, object id가 바뀐 엔트리만 하위로 내려갑니다. 즉 “변경되지 않은 거대한 서브디렉토리”는 비교 1번으로 끝납니다.[^1]
- `auto`는 기본적으로 1,000개 이하 incoming commits에서 incremental을 쓰고, 그 이상이면 full로 바꿉니다. cutoff는 `auto=<n>`으로 조정 가능합니다.[^1]

이 동작은 [connectivity-check 기술 문서](https://www.kernel.org/pub/software/scm/git/docs/technical/connectivity-check.html)에도 더 구체적으로 정리돼 있습니다.[^3]

### 왜 push가 빨라지나

incremental이 먹히는 전형적인 상황은 “단일 커밋/짧은 커밋열이 거대한 트리의 일부만 바꾸는” 케이스입니다.

- monorepo에서 서비스 A의 소스만 바꾸는 PR
- 대형 레포에서 생성물/벤더 디렉토리는 그대로 두고 일부만 바꾸는 커밋
- codegen 결과가 일부 경로에만 집중되는 작업

이때 full은 바뀌지 않은 디렉토리도 일단 tree를 열어야 비용이 나가고(특히 tree object를 해제하며 내려가는 경로), incremental은 바뀐 엔트리만 내려갑니다. GitHub가 공개한 synthetic benchmark도 이 패턴(200k files/200 dirs에서 1-file change)을 전제로 하고 있고, full 68~72ms 대비 incremental 19~20ms로 측정합니다.[^1]

서버 운영에서는 이 “수십 ms”가 더 큰 비용으로 증폭되는 경우가 많습니다.

- 동시에 push가 몰리면 CPU queue가 길어지면서 tail latency가 튄다.
- connectivity check는 push의 임계 경로에 들어가며, hooks와 겹치면 전체 SLA를 흔든다.
- 호스팅/내부 Git 서비스는 레포 단위 isolation이 아니기 때문에 noisy neighbor가 된다.

GitHub가 “push 처리 시간 중앙값이 1.5~3.3초 감소”라고 말하는 지점은, 단순 알고리즘 개선 이상의 “운영 비용”을 암시합니다.[^1]

### 언제 느려질 수 있나: incremental의 역풍

GitHub도 트레이드오프를 명시합니다. incremental은 incoming commits 각각을 개별로 검사하므로 “커밋 묶음이 매우 큰 push”에서는 기존 방식보다 느릴 수 있습니다.[^1]

현업에서 이 조건이 나오는 순간은 생각보다 흔합니다.

- 오래 방치된 장기 브랜치를 한 번에 밀어 넣는 경우
- rebase/stack을 한 번에 push하는 워크플로
- 대규모 subtree 이동/리네임이 포함된 경우(변경 엔트리가 폭발)

그래서 서버에서는 `incremental`을 고정하기보다 `auto`로 시작하는 편이 합리적입니다. GitHub도 GitHub 내부 배포는 `auto`로 했다고 밝혔습니다.[^1]

운영 규칙 측면에서는 “대규모 batch push가 빈번한 팀”과 “짧은 PR push가 대부분인 팀”을 분리해서 cutoff를 잡는 게 핵심이 됩니다. cutoff를 1,000에서 올릴지 내릴지는 레포 특성 + 개발 문화의 합성 결과입니다.

## alternates/shared object storage: 속도가 애매하게 느린 이유가 stat()였던 조직

alternates는 대형 조직에서 CI/캐시 비용을 줄이는 거의 유일한 수단으로 쓰입니다.

- `git clone --reference`, `git clone --shared`
- runner가 중앙 mirror(또는 object pool)를 alternates로 물고 job workspace를 빠르게 세팅
- hosting 서비스에서 fork storage를 공유

GitHub는 alternates 메커니즘을 “`objects/info/alternates`에 다른 object directory를 적어두면 그 오브젝트를 자기 것처럼 쓴다”로 요약합니다.[^1] (이 파일 자체의 개념은 오래된 Git 내부 문서/서적에서도 반복해서 등장합니다.[^5])

Git 2.98은 이 shared object storage 경로에서 세 가지 종류의 낭비를 줄입니다. GitHub는 이를 “Atlassian/GitLab/Spotify 환경에서 나온 보고/패치”라고 묶었습니다.[^1]

### (1) packs-first lookup 복원: alternates가 pack 위주일 때의 불필요한 stat()

Git은 오브젝트를 loose(개별 파일)로도 저장하고 pack(묶음)으로도 저장합니다. loose lookup은 파일시스템 `stat()` 비용을 발생시키는 반면, pack lookup은 index 기반이라 상대적으로 싸게 끝납니다.[^1]

GitHub 설명에 따르면, Git 2.53의 내부 storage refactor 이후 “한 디렉토리에서 pack을 보고, 그다음 loose를 보고, 다음 디렉토리로 넘어가는” 순서가 되면서 alternates가 pack 위주인 환경에서 거의 매 lookup마다 불필요한 `stat()`이 들어갔습니다. Git 2.98에서 Patrick Steinhardt가 packs-first 순서를 복원했고, Wolfgang Kritzinger의 보고가 계기였다고 명시합니다.[^1]

벤치마크 수치도 구체적으로 공개됐습니다. alternates로 git.git 히스토리를 읽는 `git cat-file --batch-check --unordered`가 179ms에서 95ms로(약 1.89배) 빨라졌다고 합니다.[^1]

운영에서 이 개선은 단순히 “cat-file이 빨라졌다”가 아닙니다.

- connectivity check는 내부적으로 object lookup을 매우 많이 한다.
- server hooks나 서버 사이드 분석(예: 일부 정책 검사)이 object lookup을 추가로 호출한다.
- partial clone/promisor 경로에서도 존재 여부 판정이 많다.

즉 alternates가 pack 위주일 때의 잔잔한 lookup 낭비가 push/fetch tail latency를 키우는 구조를 정면으로 건드립니다.

### (2) shallow/deepening fetch와 alternates의 지뢰: --depth=1이 alternates 전체 히스토리를 걷던 버그

CI에서 “한 번 큰 clone을 받아두고, job마다 얕게 갱신”하는 구조가 있습니다. 예를 들면:

- runner host에 중앙 bare mirror가 있고
- job workspace는 `--reference`로 alternates를 물고
- job은 `git fetch --depth=1` 같은 형태로 shallow boundary를 재설정한다

이 조합에서 Git은 fetch 후 connectivity check를 하면서 기존에 갖고 있던 stopping point를 활용해야 하는데, deepening fetch는 boundary를 새로 만들기 때문에 기존 refs에서 멈추면 안 됩니다. GitHub 설명은 “stopping point를 드롭하는 과정이 alternates refs를 starting point로 바꿔버려 alternates 전체 히스토리를 걷게 만들었다”고 말합니다.[^1]

GitHub는 실제 사례로, 7-million-object alternate를 가진 CI runner에서 `git fetch --depth 1`이 빈 pack을 1초 내로 받고도 connectivity check에 227초를 썼다고 적었습니다.[^1] 이 케이스는 lore 메일링 리스트 패치에서도 같은 수치(7M objects, 227s)가 반복됩니다.[^6]

Git 2.98에서 이 문제가 수정돼, 같은 상황에서 check가 즉시 끝난다고 합니다.[^1]

운영 규칙으로 바뀌는 부분은 명확합니다.

- shallow를 “속도 최적화”가 아니라 “정합성/검증 비용”과 엮어서 봐야 한다.
- alternates 기반 캐시를 쓰는 조직에서 shallow/deepen 전략은 Git 버전 업그레이드와 한 덩어리로 관리해야 한다.

특히 self-hosted runner가 여러 Git 버전(호스트 Git, 컨테이너 이미지 Git, 서버 Git)을 섞어 쓰는 경우, 어디에서 227초가 터지는지 관측이 어려웠습니다. 이 버그는 “CI가 갑자기 느려짐”으로 보이고, 많은 조직이 네트워크나 storage를 의심하다가 시간을 버립니다.

### (3) push quarantine + alternates + hidden refs: push마다 refs를 두 번 읽는 낭비 제거

Git receive-pack은 push를 받으면 곧바로 본 object store에 합치지 않고 quarantine 디렉토리에 임시로 둡니다. connectivity check와 `pre-receive`가 통과한 뒤에야 main object store로 migrate합니다. 이 흐름은 receive-pack 문서에도 “push가 실패하면 on-disk 데이터를 남기지 않는다”는 식으로 설명됩니다.[^7]

GitHub는 이 quarantine 디렉토리의 object store가 레포의 main object directory를 alternate로 삼는다고 설명합니다.[^1] 그 결과 connectivity check가 레포 자신의 refs를 “alternate refs”로 다시 한 번 나열했고, `receive.hideRefs`로 숨긴 refs까지 다시 로딩되는 문제가 있었다고 합니다.[^1]

이 문제는 숨긴 refs(예: 대량의 PR refs/메타 refs)를 가진 레포에서 push latency를 악화시키는 전형적인 요인입니다. GitHub가 공개한 테스트는 “약 200,000 hidden refs가 있는 레포에 1 commit push”에서 0.29s→0.10s로 개선됐다고 합니다.[^1]

호스팅 서비스뿐 아니라 내부 Git 서버에서도 hidden refs를 많이 쓰는 조직은 점점 늘고 있습니다.

- 코드 리뷰 시스템이 refs 기반으로 메타데이터를 누적
- 대규모 자동화(예: ephemeral integration refs)를 refs로 남김
- migration 과정에서 legacy refs를 숨기고 보관

2.98에서 “레포 자신의 refs를 alternate refs로 취급하지 않도록” 고친 건, 이런 운영 패턴을 사실상 공식적으로 인정하고 최적화한 셈입니다. (릴리스 노트에도 같은 취지의 항목이 들어가 있습니다.[^8])

## CI 규칙이 바뀌는 지점: shallow/partial clone, alternates, 그리고 connectivity check

대형 조직에서 Git 성능 이슈는 “레포가 크다”보다 “레포가 크고, 오브젝트를 공유하고, 얕게 가져오며, push가 잦다”에서 터집니다. Git 2.98은 그 교차점에 손을 댔기 때문에, CI 운영 규칙도 같이 업데이트돼야 합니다.

### deepening fetch는 여전히 full로 간다: auto/incremental 도입 시 기대치 조정

`transfer.connectivityCheck=incremental`은 clone/빈 레포 push/deepening fetch에서 `full`로 fallback합니다.[^4]

여기서 deepening fetch는 단지 `--depth`를 늘리는 동작만이 아닙니다. shallow boundary를 “새로 세팅”하는 옵션들이 들어가면 대체로 그 범주에 걸립니다. GitHub도 “`--depth`, `--deepen` 등 새 shallow boundary를 설정하는 fetch는 항상 full”이라고 씁니다.[^1]

운영적으로는 다음 결론이 나옵니다.

- Git 2.98을 올려도 shallow를 적극적으로 만지는 CI는 connectivity check 비용이 여전히 남는다.
- 다만 2.98에서 alternates+deepening fetch의 “멈춤점이 시작점이 되는 버그”가 해결됐기 때문에, full check가 실행되더라도 불필요하게 alternates 전체를 걷지는 않게 된다.[^1]

즉 “deepening fetch는 full이라 개선이 없다”가 아니라, “deepening fetch에서도 최악의 폭발이 제거됐다”가 정확합니다.

### partial clone/promisor와 connectivity check: promised objects의 경계

`transfer.connectivityCheck`는 “incoming tips에서 reachable한 오브젝트가 로컬에 있거나, partial clone이라면 promisor remote에 의해 promised 되었는지”를 검증한다고 문서에 적혀 있습니다.[^4]

여기서 promisor는 결국 “없으면 나중에 가져올 수 있다”는 계약인데, 서버는 push를 받는 동안 임의로 네트워크 fetch를 수행하기 어렵습니다(보안/훅/설정 실행 문제). GitLab 글도 “upload-pack은 serving 중 promisor fetch를 하지 않는다”는 취지의 제약을 언급합니다.[^9]

그래서 partial clone 기반 CI는 다음처럼 재정의할 필요가 있습니다.

- fetch 경로: promised object를 허용하는 쪽으로 설계 가능
- push/서버 경로: promised object를 전제로 하지 않거나(서버에 항상 완전한 object store), quarantine/hook 정책에서 명확히 차단

Git 2.98은 connectivity check 자체를 바꾸지만, “partial clone을 서버에서 어떻게 안전하게 다룰 것인가”는 여전히 별도의 운영 문제입니다.

### alternates 기반 캐시 전략: 이제 ‘shallow가 느린 이유’를 버전으로 설명 가능해졌다

기존에는 alternates+shallow+fetch의 느려짐을 관측해도 “왜 갑자기 check가 227초냐”를 설명하기 어려웠습니다. 2.98은 그 현상을 GitHub가 공식 글에서 수치로 박아버렸고(7M objects, 227s), 메일링 리스트 패치에서도 같은 수치가 재현됩니다.[^1]

이건 운영 커뮤니케이션에서 의미가 큽니다.

- 느린 이유를 storage IOPS나 네트워크 탓으로 돌리기 전에, Git 버전과 옵션 조합을 먼저 체크하는 룰이 생긴다.
- “runner base image의 git 버전이 뒤처져 있다” 같은 사실이 이제 성능 장애의 1차 원인이 된다.

내 경우 CI 최적화 이슈는 대개 “cache hit rate”나 “LFS”로만 논의되는데, 2.98 이후에는 “connectivity check가 alternates refs를 걷고 있는가”가 체크리스트 최상단으로 올라옵니다.

## 서버/클라이언트 버전 매트릭스: push 병목 개선은 서버 업그레이드가 본체

Git 성능 튜닝을 이야기하면 클라이언트 옵션만 만지는 경우가 많습니다. 그런데 이번 릴리스의 핵심인 “push가 빨라짐”은 주로 서버의 `git-receive-pack`이 수행하는 connectivity check에 달려 있습니다.

- 클라이언트가 최신이어도 서버가 오래되면 push 경로의 비용은 줄지 않는다.
- 반대로 서버만 2.98+로 올려도, push를 받는 쪽에서 `transfer.connectivityCheck=auto` 같은 설정을 적용하면 효과가 난다. (설정은 fetch에도 적용되지만, push 성능 문제의 직접 비용은 서버에 있다.)[^4]

여기서 팀 단위 운영 규칙이 추가됩니다.

### (1) 서버 Git 버전의 “최소선”을 성능 이유로도 못 박아야 한다

보안/기능이 아니라 성능 때문에 서버 Git 최소 버전을 정하는 건 그동안 설득이 어려웠습니다. Git 2.98은 설득 재료가 됩니다.

- monorepo에서 connectivity check CPU 68%~98% 감소(서버 운영비)
- 일부 레포 push 처리 시간 중앙값 1.5~3.3초 감소(개발 경험)

이 두 수치가 GitHub라는 대규모 운영자가 공개한 숫자라는 점이 중요합니다.[^1]

### (2) runner/컨테이너 이미지의 Git 버전도 “서버와 별개로” 끌어올려야 한다

shallow fetch + alternates의 227초 케이스는 CI runner 쪽에서 터졌습니다.[^1] 서버를 올려도 runner 이미지가 구버전이면 같은 낭비가 남습니다.

여기서 흔한 함정은 “호스트에 Git이 있고, 컨테이너에도 Git이 있다” 같은 이중 구조입니다. 어떤 Git이 실제로 fetch를 수행하는지, 그리고 그 Git이 alternates 파일 경로를 어떻게 해석하는지(특히 Windows runner나 path 변환이 있는 환경)는 별도 이슈로 남습니다.

### (3) config 배포 방식: global vs repo-local vs server template

`transfer.connectivityCheck`는 config 항목입니다.[^4]

- 서버(bare repo)에서 repo-local로 넣으면 “push를 받는 쪽”에만 강제 적용된다.
- 클라이언트 global에 넣으면 fetch/push 모두 영향을 받지만, 조직 내 다양한 레포의 특성을 하나의 cutoff로 묶게 된다.

대형 조직에서 안전한 배포는 대개 server-side template(새로 생성되는 bare repo에 기본으로 config를 넣는 방식) + 점진 적용(핵심 monorepo부터)입니다. 이건 예전에 [Vite 초고빈도 릴리스 대응: minor 고정과 릴리스 링](https://daewooki.github.io/posts/vite-release-rings-minor-pinning/)에서 적었던 “릴리스 링” 모델과도 결이 비슷합니다. 성능/호환성 변화는 항상 일부 레포에서 먼저 터집니다.

## 추가로 눈에 띄는 변경: fetch.writeCommitGraph 최적화, receive-report hook

Git 2.98을 “push만 빨라졌다”로 요약하면 아쉽습니다. 대형 조직에서 병목은 push와 fetch가 서로 증폭합니다.

### fetch.writeCommitGraph의 비용 폭발을 줄인다

GitHub는 `fetch.writeCommitGraph`가 켜진 환경에서, 기존에는 commit-graph 갱신 시작점으로 “레포의 모든 refs를 스캔”했다고 설명합니다. 그런데 fetch가 refs 하나만 움직여도 스캔은 전체를 돈다는 게 문제였고, 2.98에서 “업데이트된 refs만으로 seed”하도록 바꿨다고 합니다.[^1]

GitHub가 공개한 벤치마크는 매우 직관적입니다.

- 약 206,000 refs가 있는 git.git 사본
- 1개 ref만 업데이트하는 fetch
- graph-write 단계 중앙값 357ms → 9.3ms[^1]

이 수치는 전체 fetch 시간이 아니라 “graph-write step만”이라는 단서가 붙지만, refs가 많은 레포에서 post-fetch 비용이 체감되던 조직에는 운영 규칙이 하나 생깁니다.

- commit-graph를 켠다면, Git 2.98 미만에서는 “refs 수가 곧 고정 비용”이었고
- Git 2.98 이상에서는 “단일 remote fetch 경로에서 훨씬 싸게” 바뀐다

`fetch.writeCommitGraph` 설정의 존재 자체는 git-fetch 문서에도 있습니다.[^10]

### receive-report hook: push 결과를 서버에서 가공하는 마지막 관문

2.98 릴리스 노트에는 `git receive-pack`에 새로운 훅 `report`가 추가됐다고 적혀 있고(문서에서는 `receive-report`로 설명), “refs 업데이트 후, 클라이언트에 status report를 보내기 전”에 실행된다고 합니다.[^11]

[githooks 문서의 receive-report](https://git-scm.com/docs/githooks/2.98.0)는 이 훅이 pkt-line 인코딩된 status report 전체를 stdin으로 받고, stdout으로 내보낸 내용이 클라이언트로 전송된다고 설명합니다. 또한 stdout은 receive-pack이 전부 버퍼링한 뒤 클라이언트로 보내므로, 훅의 exit status를 알 수 있다는 점까지 포함합니다.[^12]

이 훅은 성능 개선과는 직접적 연관이 없지만, “push 정책을 어디에서 enforce할 것인가”라는 운영 설계에서 옵션을 하나 늘립니다.

- pre-receive는 거부/검증 중심(여기서 실패하면 ref 업데이트가 일어나지 않는다)
- receive-report는 ref 업데이트 이후 결과를 가공한다

GitLab 글도 “Git은 ref 업데이트를 롤백하지 않으므로, 이 훅은 업데이트를 숨겼다가 확인하는 서버에서만 유용하다”는 취지의 주석을 달아둡니다.[^9]

내가 이 훅을 주목하는 이유는, 대형 조직에서 push의 임계 경로에 있는 건 pre-receive이고, 많은 팀이 여기서 온갖 정책 검사(보안 스캐닝, 대형 파일 차단, 메타데이터 검증)를 때려 넣다가 push latency를 망가뜨리기 때문입니다. receive-report는 그 문제를 해결해주지 않지만, “거부하지는 않되 클라이언트 메시지를 더 정확히 만든다” 같은 운영적 타협을 가능하게 합니다.

## 재현 가능한 실험: 2.98에서 push 병목이 어디까지 내려가는지 확인하기

아래는 “Git 2.98의 `transfer.connectivityCheck`가 실제로 push 경로 병목을 줄이는지”를 로컬에서 확인하는 실험입니다. 장난감 예제를 피하려고, 파일 수를 크게 만들고, refs도 많이 만드는 시나리오를 씁니다.

실험은 두 가지 관측을 합니다.

1) tree가 큰 레포에서 1-file change push가 빨라지는지
2) hidden refs가 많은 레포에서 quarantine/alternate refs 중복 로딩이 줄어드는지

### 준비: Docker로 Git 2.98 환경 만들기

로컬 머신에 Git 2.98이 이미 있어도, “서버 Git 버전”과 “클라이언트 Git 버전”을 분리하는 게 목적이라 컨테이너를 씁니다.

```bash
# macOS/Linux 공통 가정
mkdir -p /tmp/git-298-bench && cd /tmp/git-298-bench

cat > Dockerfile <<'EOF'
FROM ubuntu:26.04

RUN apt-get update && apt-get install -y \
    build-essential ca-certificates curl gettext libssl-dev perl \
    zlib1g-dev libpcre2-dev \
    && rm -rf /var/lib/apt/lists/*

# Git 2.98 소스 가져와 빌드
# (공식 태그 v2.98.0은 git.git에 존재)
RUN curl -L -o /tmp/git.tar.gz https://www.kernel.org/pub/software/scm/git/git-2.98.0.tar.gz \
    && cd /tmp \
    && tar -xzf git.tar.gz \
    && cd git-2.98.0 \
    && make configure \
    && ./configure --prefix=/usr \
    && make -j$(nproc) \
    && make install

RUN git --version
EOF

docker build -t git:2.98 .
```

위 tarball 경로는 kernel.org의 Git 배포 구조를 따릅니다. Git 2.98의 릴리스 자체는 메일링 리스트 announce에도 올라와 있습니다.[^13]

### 데이터셋 생성: “파일이 많은 monorepo” 흉내

```bash
docker run --rm -it -v "$PWD":/work -w /work git:2.98 bash -lc '
set -euo pipefail

rm -rf mono server client
mkdir mono && cd mono

git init

git config user.name bench
git config user.email bench@example.com

# 200 디렉토리 * 1000 파일 = 200,000 files
for d in $(seq -w 1 200); do
  mkdir -p "dir-$d"
  for f in $(seq -w 1 1000); do
    printf "seed %s %s\n" "$d" "$f" > "dir-$d/file-$f.txt"
  done
done

git add .
git commit -m "seed 200k files"

# bare 서버 생성
cd ..
git clone --bare mono server

# 클라이언트 작업공간

git clone server client
'
```

이 형태는 GitHub가 공개한 synthetic benchmark(200,000 files, 200 directories)와 의도적으로 유사하게 맞춘 것입니다.[^1]

### 케이스 A: connectivityCheck full vs incremental vs auto 비교

```bash
docker run --rm -it -v "$PWD":/work -w /work git:2.98 bash -lc '
set -euo pipefail

cd server
# 서버 쪽 설정: push 받는 경로에서 connectivity check 알고리즘 선택
# 기본(full) -> incremental -> auto 비교

git config --local --unset-all transfer.connectivityCheck || true

cd ../client

echo "change" >> dir-001/file-0001.txt
git add dir-001/file-0001.txt
git commit -m "one file change"

run_push() {
  label="$1"
  (cd ../server && git config --local transfer.connectivityCheck "$2")

  # push 시간 측정
  start=$(date +%s%3N)
  git push origin HEAD:refs/heads/bench-$label >/dev/null
  end=$(date +%s%3N)
  echo "$label push_ms=$((end-start))"
}

run_push full full
run_push incremental incremental
run_push auto auto
'
```

예상되는 관측 포인트는 다음입니다.

- full 대비 incremental/auto의 감소 폭이 눈에 보이는가
- 레포/파일시스템/CPU에 따라 ms 단위 차이가 초 단위로 증폭되는가

GitHub가 공개한 수치에서는 동일한 종류의 워크로드에서 full 68~72ms vs incremental 19~20ms였습니다.[^1] 여기서는 절대 수치는 달라도 “비율”이 핵심입니다.

### 케이스 B: hidden refs가 많은 서버에서 push 비용이 내려가는지

GitHub가 설명한 “200,000 hidden refs 레포에서 push 0.29s→0.10s” 개선은, push quarantine의 connectivity check가 레포 refs를 alternate refs로 재나열하던 낭비를 제거한 결과입니다.[^1]

이걸 흉내 내면 다음과 같습니다.

```bash
docker run --rm -it -v "$PWD":/work -w /work git:2.98 bash -lc '
set -euo pipefail

cd server

# refs를 대량 생성한 뒤 숨김 처리
# (현실에서는 refs/pull/* 같은 namespace를 receive.hideRefs로 숨기는 경우가 많다)

for i in $(seq 1 200000); do
  printf "ref: refs/heads/master\n" | git hash-object -t commit --stdin >/dev/null 2>&1 || true
  # 위는 커밋을 제대로 만들지 않으므로, 실제로는 update-ref로 임의 sha를 넣으면 안 된다.
  # 대신: 기존 master를 가리키는 tag/ref를 대량으로 만든다.
  sha=$(git rev-parse refs/heads/master)
  git update-ref "refs/hidden/bench/$i" "$sha"
  if (( i % 10000 == 0 )); then echo "created $i"; fi
done

# 숨김 설정

git config --local --add receive.hideRefs refs/hidden/

git config --local transfer.connectivityCheck auto

cd ../client

echo "change2" >> dir-002/file-0001.txt
git add dir-002/file-0001.txt
git commit -m "second change"

start=$(date +%s%3N)
git push origin HEAD:refs/heads/bench-hidden >/dev/null
end=$(date +%s%3N)

echo "push_with_hidden_refs_ms=$((end-start))"
'
```

위 스크립트는 refs를 만드는 방식이 조잡해 보일 수 있는데, 목적은 “refs가 많을 때 receive-pack이 무슨 비용을 치르는지”를 관측하는 것입니다. 실제 조직에서는 PR refs나 자동화 refs가 이런 규모로 누적됩니다.

이 실험에서 중요한 건 수치 그 자체보다, Git 2.98 이전/이후 비교를 할 수 있는 형태로 벤치마크를 갖추는 것입니다. 이번 릴리스는 “push가 느린 이유”를 Git 내부 동작으로 설명할 수 있게 만들었고, 그 설명이 config 한 줄과 연결됩니다.

## 반론과 회의론: 이것만으로 push 병목이 사라지지 않는 이유

Git 2.98의 변경은 분명히 크지만, 조직의 push 병목이 즉시 사라진다고 보는 건 위험합니다.

### 1) connectivity check가 병목이 아닌 조직도 많다

대용량 바이너리(특히 LFS 미사용) 레포에서는 병목이 네트워크 업로드나 pack-objects 델타 생성으로 넘어갑니다. connectivity check가 빨라져도 “서버에 도착하기 전”이 이미 느립니다.

### 2) hooks와 외부 통합이 임계 경로를 잡아먹는다

많은 조직에서 pre-receive에 보안 스캐닝, 규칙 검사, 메타데이터 동기화가 들어갑니다. quarantine/검증 비용이 내려가도 hook이 3~10초를 먹으면 push는 그대로 느립니다.

이런 조직에서 2.98의 개선은 “남는 예산을 hook에 더 쓸 수 있다”로 해석될 수도 있고, 반대로 “hook이 더 상대적으로 문제로 부각된다”로도 해석됩니다.

### 3) incremental은 일부 패턴에서 느릴 수 있다

앞에서 말했듯, 많은 커밋이 한 번에 들어오면 incremental이 손해를 볼 수 있습니다. GitHub도 그 트레이드오프를 인정하고 `auto`를 제공합니다.[^1]

운영 정책이 “대규모 batch push 금지”라면 auto cutoff를 공격적으로 높일 수도 있지만, 그런 정책은 현실적으로 항상 지켜지지 않습니다. 결국 관측(telemetry) 없이는 cutoff를 확정하기 어렵습니다.

### 4) alternates는 성능 최적화이면서 동시에 복잡도 부채다

Git 2.98이 alternates 경로를 손본 건 “alternates가 이제 일반적인 운영 패턴”이 됐다는 뜻이기도 합니다. 하지만 alternates는 다음 문제를 늘 같이 가져옵니다.

- 파일 경로 해석(상대경로/절대경로)과 컨테이너/호스트 경계
- object pool GC 정책(누가 언제 prune하는가)
- 보안 경계(다른 레포 오브젝트를 신뢰하는가)

이번 릴리스가 alternates 성능을 개선해도, alternates 자체를 운영하는 비용이 사라지지는 않습니다. 나는 alternates를 “성능 옵션”이 아니라 “스토리지 아키텍처 선택”으로 취급하는 편입니다. 그 관점은 예전에 [Ref-CAS로 분리한 Git 스토리지: 내 서비스로 번역하기](https://daewooki.github.io/posts/ref-cas-design-patterns/)에서 적었던 것과도 맞닿습니다.

## Git 3.0 준비 신호로서 2.98: 지금 시작해야 하는 호환성 점검

GitHub는 3.0에서 기본값을 바꾸는 항목으로 SHA-256 기본, reftable 기본, Rust 빌드 의존성을 언급했습니다.[^1] GitLab도 비슷한 목록을 반복합니다.[^9]

Git 2.98의 의미는 “2.98이 빠르다”보다 “2.99/3.0을 팀 단위로 받는 프로세스를 지금부터 만들어야 한다”에 가깝습니다.

호환성 점검에서 특히 위험한 영역은 다음입니다.

- refs를 디스크에서 직접 읽는 툴(예: `.git/refs/*` 스캔, packed-refs 파싱)
- SHA-1을 전제로 oid 길이를 고정해둔 툴
- Git을 소스에서 빌드하는 환경(빌드 시스템에 Rust toolchain이 없는 경우)

GitHub가 “SHA-1 또는 디스크 상 refs를 직접 읽는 툴을 유지한다면 지금 SHA-256/reftable로 테스트하라”는 취지로 언급한 것도 같은 맥락입니다.[^1]

또한 Git은 “breaking changes를 미리 켠 빌드”를 제공하고, 해당 빌드가 어떤 의미인지 BreakingChanges 문서가 설명합니다.[^2]

대형 조직에서는 이런 전환이 대개 “Git 업그레이드”가 아니라 “사내 개발 플랫폼 업그레이드”입니다. Git이 3.0을 예고하는 방식(2.99.1과 3.0.0 병행)은, 조직에 “기능은 같고 기본값만 다른 두 세계를 동시에 운영”할 시간을 주는 형태로 해석할 수 있습니다.[^1]

## 지금의 운영 규칙에 추가되는 것: 성능 최적화가 아니라 정책의 문제로 다뤄야 한다

Git 2.98의 변경을 반영하면, 대형 monorepo/alternates 조직에서 운영 규칙은 대략 다음으로 수렴합니다.

### 1) push 병목은 서버 설정과 함께 표준화한다

- 서버 bare repo 템플릿에 `transfer.connectivityCheck=auto`를 기본으로 넣는 방향이 합리적이다.[^4]
- cutoff 튜닝은 “incoming commit 수 분포”를 기반으로 한다. (대부분 PR은 적은 커밋, release merge는 많다.)

### 2) CI에서 alternates+shallow를 섞는 팀은 Git 최소 버전을 정책으로 가진다

- 2.98 미만 Git이 runner 경로에 남아 있으면 alternates+deepening fetch에서 최악의 폭발(227초)을 다시 볼 수 있다.[^1]
- runner 이미지의 Git 버전은 애플리케이션 이미지와 별개로 추적해야 한다(“빌드가 reproducible”이어도 Git이 다르면 fetch가 달라진다).

### 3) commit-graph는 “켜면 끝”이 아니라, refs 규모와 함께 관리한다

- refs가 많은 레포에서 `fetch.writeCommitGraph`를 켠 조직은 2.98 이후 체감이 달라질 수 있다. GitHub는 refs 206,000개 레포에서 graph-write step이 357ms→9.3ms로 줄었다고 공개했다.[^1]
- 반대로 2.98 미만에서는 이 옵션이 fetch tail latency를 악화시켰을 가능성이 높다.

### 4) alternates는 “pack 위주”가 기본이라는 전제에서 튜닝한다

- alternates object pool이 pack 위주일 때 packs-first 복원으로 불필요한 stat()이 줄어든다.[^1]
- 이 개선은 결국 object lookup이 많은 경로(connectivity check, cat-file batch, 일부 hooks)에 누적된다.

### 5) receive-report 훅은 “성능 개선”이 아니라 “정책 메시징” 도구로 분류한다

- receive-report는 status report(pkt-line)를 서버가 가공할 수 있게 한다.[^12]
- 다만 ref 업데이트 롤백이 없다는 제약 때문에, 사용처는 제한적이다.[^9]

이 정리는 결국 “Git 2.98을 올리면 빨라진다”가 아니라, “Git 2.98을 기준으로 CI/캐시/서버 설정의 표준선이 다시 그어진다”로 귀결됩니다.

## 정리

Git 2.98(2026-12-21)은 대형 레포에서 push가 병목이 되는 가장 흔한 지점(connectivity check)을 `transfer.connectivityCheck`로 제어 가능하게 만들고, incremental/auto라는 현실적인 선택지를 넣었습니다.[^4] alternates 기반 shared object storage에서의 불필요한 lookup 비용과, shallow/deepening fetch에서 alternates 전체를 걷던 버그(7M objects에서 227초)를 함께 정리하면서, “CI 캐시를 잘 쓰는 조직이 더 크게 얻는” 성격이 강해졌습니다.[^1]

그리고 2.56→2.98 버전 스킵은 Git 3.0을 향한 절차(2.99 기능 릴리스 이후 2.99.1/3.0.0 동시 릴리스)를 공개적으로 못 박은 이벤트입니다.[^1] 성능 개선만 보고 지나가면, 3.0 기본값 변화(SHA-256, reftable, Rust toolchain)에서 팀 단위로 다시 한 번 발이 걸릴 가능성이 큽니다.[^1]

결국 Git 2.98은 “push를 더 빠르게”가 아니라 “대형 조직의 Git 운영 규칙을 새로 정렬하는 릴리스”로 보는 편이 맞습니다.

## 참고 자료

- [Highlights from Git 2.98](https://blog.github.com/open-source/git/highlights-from-git-2-98/)
- [Git 2.98.0 Release Notes](https://git-scm.com/docs/RelNotes/2.98.0)
- [git-config 2.98.0: transfer.connectivityCheck](https://git-scm.com/docs/git-config/2.98.0)
- [Connectivity checking 기술 문서](https://www.kernel.org/pub/software/scm/git/docs/technical/connectivity-check.html)
- [BreakingChanges (2.98.0)](https://git-scm.com/docs/BreakingChanges/2.98.0)
- [githooks 2.98.0: receive-report](https://git-scm.com/docs/githooks/2.98.0)
- [ANNOUNCE: Git v2.98.0](https://lkml.iu.edu/2612.2/13736.html)
- [GitLab: What’s new in Git 2.98.0?](https://about.gitlab.com/blog/whats-new-in-git-2-98-0/)
- [Git 2.56.0: 충돌 해결을 안전하게 만드는 팀 워크플로](https://daewooki.github.io/posts/git-2-56-resolved-conflict-workflow/)
- [Ref-CAS로 분리한 Git 스토리지: 내 서비스로 번역하기](https://daewooki.github.io/posts/ref-cas-design-patterns/)
- [Vite 초고빈도 릴리스 대응: minor 고정과 릴리스 링](https://daewooki.github.io/posts/vite-release-rings-minor-pinning/)

[^1]: <https://blog.github.com/open-source/git/highlights-from-git-2-98/>
[^2]: <https://git-scm.com/docs/BreakingChanges/2.98.0>
[^3]: <https://www.kernel.org/pub/software/scm/git/docs/technical/connectivity-check.html>
[^4]: <https://git-scm.com/docs/git-config/2.98.0>
[^5]: <https://www.cdslab.org/ICP2017F/lecture/0/progit.en.pdf#page=230>
[^6]: <https://gitlist.dev/t/66531>
[^7]: <https://www.kernel.org/pub/software/scm/git/docs/git-receive-pack.html>
[^8]: <https://code.googlesource.com/git/%2B/refs/heads/master/Documentation/RelNotes/2.98.0.adoc>
[^9]: <https://about.gitlab.com/blog/whats-new-in-git-2-98-0/>
[^10]: <https://git-scm.com/docs/git-fetch>
[^11]: <https://code.googlesource.com/git/%2B/6948b044581f0f1e397c5b95580c01974c7c77e2/Documentation/RelNotes/2.98.0.adoc>
[^12]: <https://git-scm.com/docs/githooks/2.98.0>
[^13]: <https://lkml.iu.edu/2612.2/13736.html>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
