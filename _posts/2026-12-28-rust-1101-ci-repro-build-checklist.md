---
title: "Rust 1.101.0 릴리스가 CI 캐시·재현 빌드에 만드는 리스크 체크리스트"
description: "Cargo 기본 동작 변화(프로파일 기본값, trim-paths, git fetch)가 팀 빌드 산출물 재현성과 디버깅에 주는 회귀 포인트를 점검합니다."
date: 2026-12-28 08:58:53 +0900
categories: ["News", "Languages"]
tags: ["rust", "cargo", "ci", "reproducible-builds", "toolchain", "debugging"]
render_with_liquid: false
---

## 2026-12-24 Rust 1.101.0: 언어 기능보다 빌드 계약이 먼저 흔들린 릴리스

Rust 1.101.0은 2026-12-24(UTC)에 stable로 릴리스됐고, 공식 공지의 중심도 Cargo 동작 변화에 많이 걸려 있습니다.[^1] 단순히 컴파일러가 똑똑해졌다는 식의 업데이트가 아니라, 팀 단위로는 “같은 소스에서 같은 산출물이 나오나”, “CI에서 캐시 키가 의도대로 잡히나”, “debugging/profiling 워크플로가 깨지지 않나” 같은 빌드 계약을 다시 확인하게 만드는 항목이 섞여 들어왔습니다.

이번 릴리스에서 팀 빌드에 직접 영향을 주는 변화는 크게 네 갈래입니다.

- Cargo의 기본 프로파일 선택을 설정으로 바꿀 수 있게 됨: `build.profile`, `install.profile`[^1]
- 재현 빌드/프라이버시를 겨냥한 `trim-paths`가 안정화됨[^1]
- git dependency fetch가 기본적으로 `git` CLI를 타게 바뀜[^1]
- (의외로 실제 장애를 만들 수 있는) `OUT_DIR` 환경변수의 `cargo run` 누출이 차단됨[^2]

여기에 더해, per-function `#[optimize(...)]` 안정화는 직접적으로 “기본값 변화”는 아니지만, 조직에서는 의존성 업데이트만으로도 산출물이 달라지는 트리거가 될 수 있습니다(특히 LTO/PGO/프로파일링 체계를 가지고 있을 때).[^1]

나는 Rust 1.100 채택 때 “툴체인 계약 고정”을 먼저 걸어두는 쪽으로 정리한 적이 있는데, 이번 릴리스는 그 글을 반복하기보다는 “어떤 회귀가 실제로 생길 수 있는지”와 “업데이트 전에 무엇을 비교해야 하는지”에 집중합니다.

- 관련 글: [Rust 1.100 채택 전략: 빌드·린트·포매팅 계약 고정](https://daewooki.github.io/posts/rust-1100-toolchain-contract/)

## Cargo 기본 프로파일 설정(`build.profile`)이 만드는 비대칭

Rust/Cargo를 오래 쓴 팀일수록 무의식적으로 이렇게 가정하는 경우가 많습니다.

- `cargo build` = `dev` 프로파일
- `cargo build --release` = `release` 프로파일
- `cargo test` = `test` 프로파일
- `cargo install` = 기본적으로 `release` 프로파일

이 가정은 여전히 기본 동작으로는 유효합니다. 다만 1.101부터는 “기본으로 어떤 프로파일을 쓸지”가 config로 지정 가능해졌고, 그 키가 `build.profile`입니다. 공식 발표도 `dev` 프로파일의 debuginfo 기본값을 미래에 조정할 수 있고, 디버거 의존이 크면 `build.profile = "debug"`로 고정하라는 문장을 넣었습니다.[^1]

여기서 팀 빌드 재현성 관점의 핵심은 **“동일한 커맨드 라인이 동일한 프로파일을 의미한다”**라는 전제가 약해진다는 점입니다.

- `build.profile`은 여러 레이어(워크스페이스 `.cargo/config.toml`, 사용자 `$CARGO_HOME/config.toml`, 환경변수, `cargo --config`)에서 덮일 수 있습니다.[^3]
- 문서상 기본값도 명시돼 있습니다: `cargo test`일 때 기본은 `test`, 그 외는 `dev`입니다.[^3]

즉, 어떤 개발자가 개인 설정으로 `build.profile = "debug"`를 넣기 시작하면, 같은 `cargo build`라도 팀 내에서 산출물이 달라질 수 있습니다. “개발자 로컬은 상관없고 CI만 같으면 된다”는 말은 절반만 맞습니다. 로컬에서 생성된 lockfile/생성 코드/formatter 결과가 PR에 섞여 들어오면 CI의 재현성은 나중 문제로 변합니다.

또 하나의 함정은 프로파일 이름입니다. Cargo에는 `dev`와 별도로 `debug` 프로파일이 존재하고(`inherits = "dev"`), 이건 “디버거를 붙이기 위한 프로파일”이라는 의도를 문서가 못 박고 있습니다.[^4] 이 구분을 팀이 이미 커스텀 프로파일로 쓰고 있었다면(예: `profiling`, `release-lto`, `release-symbols`), 1.101에서 추가된 “기본 프로파일 선택” 기능이 기존 규칙과 충돌할 여지가 생깁니다.

정리하면, 1.101에서 당장 기본값이 바뀐 건 아니지만, “기본값을 바꿀 수 있는 공식 손잡이”가 안정 채널로 들어왔고, 연말 배포 윈도우처럼 급할 때는 이 손잡이가 조용한 비대칭을 만듭니다.

## `trim-paths` 안정화: 재현 빌드의 시작이면서 디버깅 산출물의 분기점

Rust 1.101에서 가장 직접적으로 “산출물 내용”을 바꾸는 옵션은 `trim-paths`입니다. Cargo가 절대 경로를 산출물(패닉 문자열, debuginfo 등)에 남기지 않도록 sanitization을 해 주고, 이게 재현 빌드와 프라이버시에 유리하다는 취지입니다.[^1]

### 1) 팀 입장에서 얻는 이득: 경로가 달라서 해시가 달라지는 문제를 줄임

같은 커밋을 빌드했는데 개발자 A의 바이너리에는 `/Users/a/...`가, CI에는 `/home/runner/...`가 들어가서 바이너리 해시가 다르게 나오는 상황은 재현 빌드의 고질병입니다. `trim-paths`는 그 중 Cargo/rustc가 통제 가능한 범위의 경로를 remap해서, “경로 때문에 달라지는 차이”를 줄여줍니다. RFC 3127은 이걸 rustc의 `--remap-path-*`를 Cargo가 프로파일 옵션으로 감싼 것으로 설명합니다.[^5]

다만 이 이득은 “활성화했을 때”만 생깁니다. 1.101의 발표문도 예제로 `[profile.release] trim-paths = "object"`를 넣으라고 말할 뿐, 기본값으로 바꿨다고 말하지 않습니다.[^1]

### 2) 팀이 치르는 비용: 디버깅/프로파일링 도구가 기대한 경로를 잃을 수 있음

문제는 “경로를 지운다”는 행위가 디버거/프로파일러/크래시 리포터에게는 종종 “좌표계를 바꾼다”는 뜻이 된다는 점입니다. 공식 발표도 이 부분을 경고합니다. trimmed path 때문에 도구가 잘 동작하지 않으면 이슈를 올려달라고 말합니다.[^1]

rustc 문서도 remap의 한계를 명시합니다.

- Windows MSVC의 `.pdb`처럼 링커가 별도로 절대경로를 박는 경우, rustc의 remap만으로는 커버되지 않습니다.[^6]
- Apple 플랫폼의 OSO entry 같은 링커 생성 경로는 rustc remap 대상이 아니며 별도 처리(`-oso_prefix`)가 필요하다고 말합니다.[^6]

즉 “trim-paths를 켰는데도 경로가 남는다” 또는 “trim-paths를 켰더니 소스 매핑이 깨진다”는 두 방향의 문제가 모두 가능합니다.

### 3) 배포 산출물에 새로 생기는 동반 파일: `.trim-paths.json`

조직에서 더 조심해야 하는 지점이 하나 더 있습니다. `trim-paths`는 디버깅을 돕기 위해 unremap 파일을 생성하는 설계를 가지고 있고, 그 suffix가 `.trim-paths.json`입니다. Cargo 소스에도 상수로 박혀 있습니다.[^7]

Cargo book의 문서 diff에도 “이 파일을 배포 아티팩트에 같이 넣지 말라”는 뉘앙스가 드러납니다.[^8]

여기서 팀 배포 파이프라인은 보통 다음 같은 관성을 가지고 있습니다.

- `target/release/mybin*`을 통째로 artifact로 올림
- `dist/`에 산출물 glob 복사
- debuginfo bundle을 별도로 모으지 않고 “생기는 대로” 업로드

이런 파이프라인에서는 `trim-paths`를 켜는 순간, “바이너리에 절대경로가 사라진 대신, 옆의 `.trim-paths.json`이 절대경로를 다시 들고 나갈” 가능성이 생깁니다. 즉, 프라이버시/재현성 목적이 “artifact 패키징 습관” 때문에 반쯤 상쇄될 수 있습니다.

이건 기술적으로는 trim-paths의 문제가 아니라 배포 스크립트의 문제지만, 실제 장애/사고는 이런 접점에서 납니다.

### 4) MSRV가 실제로 올라가는 옵션이라는 점

`trim-paths`는 1.101에서 “stabilize”됐습니다.[^2] 팀에서 이 옵션을 `Cargo.toml`에 넣는 순간, 그 레포는 (정책상) 최소 1.101을 요구하게 됩니다. 실제로는 “구버전 Cargo가 이 키를 무시하면 괜찮다”가 아니라, 많은 팀이 `rust-toolchain.toml`로 툴체인을 고정하고, CI에서도 고정된 버전으로만 빌드하기 때문에, 프로파일 키 하나가 곧바로 도입 게이트가 됩니다.

이 포인트는 Rust 1.100 채택 전략에서 내가 강조했던 “빌드 계약 고정”과 바로 연결됩니다.

## git dependency fetch가 `git` CLI로 이동: 재현성은 네트워크 계층에서도 깨진다

Rust 1.101에서 Cargo는 git dependency를 fetch할 때 `git` CLI를 우선 사용하고, 없으면 내장 git 지원으로 fallback합니다.[^1] LWN도 이 변화를 짧게 짚습니다.[^9]

### 1) 좋아지는 점: “git clone은 되는데 cargo는 안 된다”류의 불만을 줄임

조직 네트워크(사내 프록시, SSH 인증서/known_hosts, credential helper, `insteadOf` rewrite 등)는 `git` CLI에 이미 표준적으로 녹아 있고, Cargo 내장 git이 이를 100% 재현하기는 어렵습니다. `git` CLI를 타게 되면 이런 설정을 더 많이 존중하게 됩니다. 공식 발표도 “SSH 구성과 인증을 포함한 git setup을 더 존중한다”고 말합니다.[^1]

이 변화 자체는 “CI가 더 잘 돈다”로 이어질 수 있습니다.

### 2) 나빠지는 점: fetch 결과가 아니라 fetch ‘행동’이 환경 의존이 됨

재현 빌드를 산출물 수준으로만 생각하면 놓치는 게 있는데, 실제로는 의존성 fetch 경로가 빌드 성공/실패와 lockfile의 유통에 영향을 줍니다.

- 어떤 개발자는 `~/.gitconfig`에 사내 미러로 rewrite가 걸려 있고
- 어떤 CI 환경은 그 설정이 없고
- 어떤 빌드 컨테이너는 `git` 자체가 없어서 fallback하고
- 어떤 머신은 `git` 버전/SSL 설정이 달라서 TLS handshake가 다르고

이런 차이는 “결국 같은 commit hash를 fetch하면 되는 것 아닌가”로 단순화되지 않습니다. 특히 git dependency를 branch로 물고 있는 레포, submodule이 끼어 있는 레포, private repo 인증이 필요한 레포는 fetch 단계 자체가 흔들리면 빌드 재현성 이전에 빌드가 갈라집니다.

Cargo config에는 `net.git-fetch-with-cli`가 오래전부터 있었고(기본값은 문서상 `false`), 이 값이 `true`면 `git` executable을 사용한다고 설명돼 있습니다.[^10] 그런데 1.101의 변화는 “설정을 켜면 그렇다”가 아니라 “설정 없이도 기본적으로 그렇게 해보겠다”에 가깝습니다. cargo changelog도 `❗️`로 강조합니다.[^2]

문제는 팀에서 “cargo fetch/빌드 단계는 hermetic하다”라고 믿고 있던 경우입니다. 앞으로는 git dependency가 있는 레포라면, CI 이미지의 `git` 유무, `GIT_SSH_COMMAND`, `known_hosts`, proxy 설정, credential helper 등이 빌드 입력값이 됩니다.

### 3) 임시 롤백 수단이 존재한다는 점 자체가 ‘회귀 가능성’ 신호

공식 발표는 문제가 있으면 `net.git-fetch-with-cli=false`로 잠시 되돌릴 수 있다고 말합니다.[^1] “되돌리는 스위치”가 공지에 박히는 변경은 대개 조직 업데이트에서 실제로 티가 납니다.

되돌릴 수 있다는 건 좋은데, 팀 입장에서는 두 가지가 동시에 생깁니다.

- 업데이트 직후: 되돌리는 스위치를 임시로 넣은 환경과 넣지 않은 환경이 혼재할 수 있음
- 몇 릴리스 뒤: Cargo가 `git`을 필수로 요구할 계획이 공지돼 있음[^1]

따라서 “이번만 끄고 지나가자”로 끝내기 어렵습니다. 오히려 지금이 사내 CI 이미지/베이스 컨테이너에 `git`을 명시적으로 포함시키고, 인증/프록시 설정을 코드화할 타이밍에 가깝습니다.

## `OUT_DIR` 누출 차단: 런타임이 ‘빌드 스크립트 흔적’에 의존했을 가능성

Cargo 1.101의 changelog에는 `OUT_DIR`이 `cargo run`에 누출되던 버그가 1.77.0부터 있었고, 1.101에서 이를 막았다고 적혀 있습니다.[^2]

이 항목은 언뜻 보면 “좋은 버그 픽스”인데, 팀 빌드 계약 측면에서는 더 까다롭습니다.

- 버그는 “일부 팀에서 사실상의 기능”이 됩니다.
- `cargo run`으로 띄우는 개발용 런타임이 `OUT_DIR`을 읽어 리소스를 찾거나, build.rs가 생성한 파일 경로를 추론하는 식의 꼼수가 조직 내 어딘가에 숨어 있을 수 있습니다.

특히 monorepo에서 “생성 코드/생성 리소스”를 `OUT_DIR` 아래로 만들고, 로컬에서는 `cargo run`만으로 통합 시나리오를 돌리는 팀은 이런 의존이 생기기 쉽습니다.

1.101에서 깨지는 형태는 보통 두 가지입니다.

1) 로컬 개발만 깨짐: CI는 `cargo test`로만 돌고, 개발자가 `cargo run`으로만 재현하던 기능이 멈춤
2) 개발 도구가 깨짐: IDE task runner가 `cargo run`을 감싸고 있었고, 내부에서 `OUT_DIR`을 기대

이런 회귀는 “컴파일이 실패한다”가 아니라 “프로세스가 런타임에서 조용히 다른 경로를 본다”로 나타날 수 있어 탐지 비용이 큽니다.

## 업데이트 전 체크리스트: pin → diff → freeze의 순서로만 안전해진다

이 섹션은 “새 기능 소개”가 아니라, 팀에서 Rust 1.101.0으로 올라갈 때 최소한 확인해야 하는 항목을 빌드/재현성 관점에서 정리한 것입니다. (같은 결론을 더 일반화한 글은 예전에 써둔 적이 있어, 여기서는 1.101 특이점만 남깁니다.)

- 관련 글: [systemd Rust 옵션 이후의 빌드 계약: -Drust=auto가 흔드는 지점](https://daewooki.github.io/posts/systemd-rust-auto-build-contract/)
- 관련 글: [ClickHouse 26.10: 회귀 테스트로 업그레이드 리스크를 수치화하는 법](https://daewooki.github.io/posts/clickhouse-26-10-regression-benchmark-plan/)

### 1) toolchain pin을 “컴파일러만”이 아니라 “행동까지” 묶기

Rust는 `rustc`만 고정해도 Cargo/Clippy/Rustfmt가 같이 딸려오는 구조라서 핀이 쉬운 편입니다. 하지만 1.101의 변화는 “버전이 같아도 config/환경에 따라 행동이 갈라질 수 있는” 지점이므로, 다음을 한 묶음으로 봐야 합니다.

- `rust-toolchain.toml`로 1.101.0을 고정
- CI에서 `rustup show active-toolchain` 같은 방식으로 실제 실행 툴체인을 로그에 남김
- CI 이미지에 `git`의 존재/버전도 로그로 남김(이번 릴리스의 핵심 변경 중 하나가 git fetch 경로이기 때문)

`rust-toolchain.toml` 예시는 아래처럼 “구성 요소까지” 고정합니다.

```toml
# rust-toolchain.toml
[toolchain]
channel = "1.101.0"
profile = "minimal"
components = ["clippy", "rustfmt"]
```

여기서 중요한 건 “툴체인 버전”이 아니라 “팀이 같은 구성 요소 조합을 쓰는가”입니다. 특히 formatter는 버전이 조금만 달라도 diff 노이즈가 커집니다.

### 2) `build.profile`로 인해 커맨드 의미가 바뀌는지 확인

조직에서 흔한 사고 패턴은 이런 형태입니다.

- 어떤 개발자는 로컬 빌드를 빠르게 하려고 `$CARGO_HOME/config.toml`에 `build.profile = "release"`를 넣음
- 다른 개발자는 기본값(dev)로 유지
- CI는 기본값(dev)로 유지
- 동일 커맨드 `cargo build`의 결과물/빌드 시간/디버깅 가능성이 사람마다 달라짐

이건 사람을 탓하기 어렵습니다. 1.101이 공식적으로 “기본 프로파일을 config로 바꿀 수 있다”를 권장하기 시작했기 때문입니다.[^1]

따라서 팀 레포에는 최소한 아래 둘 중 하나가 필요합니다.

- 레포 `.cargo/config.toml`에 `build.profile`을 명시해 팀 기본값을 고정
- 또는 CI에서 `cargo --config build.profile="dev" build` 같이 “CI는 dev로 고정”을 명시

Cargo config 레퍼런스는 `--config`로 덮어쓰는 예시를 문서에 포함합니다.[^3]

### 3) `trim-paths` 도입은 “옵션 한 줄”이 아니라 아티팩트 정책 변경

`trim-paths`를 도입할 때 확인해야 할 건 `Cargo.toml`의 한 줄이 아니라 “산출물 수집 정책”입니다.

- 릴리스 아티팩트에 `.trim-paths.json`이 같이 딸려 나가는지
- crash dump 심볼라이징 파이프라인이 경로 remap을 전제로 하고 있었는지
- coverage/profiling이 소스 위치를 못 찾는 회귀가 생기는지

rustc의 remap 문서가 말하듯, 링커/외부 도구가 경로를 추가하는 건 Cargo가 완전히 통제하지 못합니다.[^6] “trim-paths를 켰으니 경로가 0% 남는다”는 기대를 버리고, 실제 산출물에서 경로를 grep해 보는 게 빠릅니다.

### 4) git dependency가 있는 레포는 CI의 `git`/인증을 “필수 입력”으로 격상

이번 릴리스의 git fetch 변경은 “network 문제를 해결해준다”와 동시에 “빌드가 OS 레벨 git에 의존한다”를 뜻합니다.[^1]

- 베이스 이미지에 `git`이 없으면 fallback이 일어나고, 그때 경고가 나올 수 있습니다.[^2]
- 앞으로 Cargo가 git을 요구할 계획도 공지돼 있습니다.[^1]

팀 체크리스트로는 아래가 현실적입니다.

- CI 이미지에 `git --version`을 로그로 남기고, 없으면 실패 처리
- private git dependency가 있으면 “Cargo가 보는 SSH/HTTPS 인증이 무엇인지”를 문서화(예: deploy key, GitHub App token, 사내 Git 서버)
- 업데이트 직후 장애 대응으로만 `net.git-fetch-with-cli=false`를 쓰고, 장기적으로는 CI 이미지/인증 쪽을 고치는 계획을 분리

### 5) formatter/linter 버전 동결은 1.101에서도 여전히 가장 싸게 먹히는 보험

Rustfmt는 “포매팅 안정성 보장”을 문서에 명시하고 있고, 2024 Edition부터는 style edition이라는 개념으로 기본 포맷 규칙을 선택할 수 있게 됐습니다.[^11]

팀에서 포매팅 churn을 줄이는 포인트는 두 가지입니다.

- 툴체인을 고정한다(= rustfmt도 같이 고정된다)
- `rustfmt.toml`에 `style_edition`을 명시한다(에디터의 format-on-save가 `cargo fmt`와 다른 규칙을 쓰는 걸 막기 위함)[^11]

이 두 가지는 “Rust 1.101의 새 기능”은 아니지만, 1.101처럼 빌드/산출물 옵션이 새로 안정화되는 타이밍에 같이 정비하지 않으면 결국 PR마다 노이즈로 돌아옵니다.

## 실제 점검 스크립트: 산출물 해시·경로 누출·빌드 로그를 한 번에 비교

여기서는 특정 장난감 크레이트를 소개하지 않고, 팀 레포 어디에든 붙여서 “1.100.x → 1.101.0” 업그레이드 시 회귀를 빨리 잡는 데 쓸 수 있는 점검용 스크립트를 제시합니다. 핵심은 세 가지입니다.

1) 산출물 해시가 바뀌었는지(바뀌면 이유가 있어야 함)
2) 바이너리/심볼/로그에 절대경로가 남는지(재현성/프라이버시 목적)
3) 빌드 행동이 바뀌었는지(특히 git fetch, 프로파일)

### 1) 점검 준비: 동일 소스를 서로 다른 작업 디렉터리에서 두 번 빌드

재현 빌드 이슈는 “같은 커밋을 다른 경로에서 빌드했더니 달라짐”으로 드러나는 경우가 많아서, 의도적으로 경로를 바꿔 두 번 빌드합니다.

아래는 Linux 기준 예시이고, macOS/Windows에서도 큰 틀은 같습니다(다만 `strings`, `sha256sum` 등 명령이 다를 수 있습니다).

```bash
#!/usr/bin/env bash
set -euo pipefail

TOOLCHAIN="1.101.0"
WORKSPACE_ROOT="$(pwd)"
PKG_BIN=""  # 비워두면 workspace에서 바이너리 후보를 안내만 하고 종료
PROFILE="release"  # dev/release/test 등

# 0) 툴체인 고정
rustup toolchain install "${TOOLCHAIN}" --profile minimal >/dev/null
export RUSTUP_TOOLCHAIN="${TOOLCHAIN}"

echo "== toolchain =="
rustc -V
cargo -V

echo "== git =="
if command -v git >/dev/null; then
  git --version
else
  echo "git: NOT FOUND (this is a risk for Rust 1.101 cargo git fetch defaults)"
fi

# 1) 바이너리 타겟 선택(팀 레포마다 다르므로, 명시하지 않으면 안내)
if [[ -z "${PKG_BIN}" ]]; then
  echo "Set PKG_BIN to a binary name (e.g. api-server)"
  echo "Hint: list candidates via: cargo metadata --no-deps --format-version 1 | jq ..."
  exit 2
fi

# 2) 두 개의 서로 다른 경로에 같은 소스를 복제(단, .git은 제외)
A_DIR="/tmp/rust-1101-check-A"
B_DIR="/tmp/rust-1101-check-B"
rm -rf "${A_DIR}" "${B_DIR}"
mkdir -p "${A_DIR}" "${B_DIR}"

# rsync가 없으면 cp -a로 대체 가능
rsync -a --delete --exclude '.git' "${WORKSPACE_ROOT}/" "${A_DIR}/" >/dev/null
rsync -a --delete --exclude '.git' "${WORKSPACE_ROOT}/" "${B_DIR}/" >/dev/null

build_one() {
  local dir="$1"
  echo "== build in ${dir} =="
  (cd "${dir}" \
    && cargo --locked --config build.profile="${PROFILE}" build --profile "${PROFILE}" -vv \
    |& tee "${dir}/.cargo-build.log" >/dev/null)

  local bin_path
  bin_path="${dir}/target/${PROFILE}/${PKG_BIN}"
  if [[ ! -f "${bin_path}" ]]; then
    echo "Binary not found: ${bin_path}"
    exit 3
  fi

  echo "-- sha256 --"
  sha256sum "${bin_path}" | tee "${dir}/.sha256"

  echo "-- absolute path leak scan (best-effort) --"
  # workspace 경로 일부가 바이너리에 남는지
  strings "${bin_path}" | rg -n "${dir}" || true

  echo "-- trim-paths sidecar files --"
  find "${dir}/target/${PROFILE}" -maxdepth 1 -name "*.trim-paths.json" -ls || true
}

build_one "${A_DIR}"
build_one "${B_DIR}"

echo "== compare =="
diff -u "${A_DIR}/.sha256" "${B_DIR}/.sha256" || true

echo "== done =="
```

이 스크립트의 의도는 “완전 재현 빌드 보장”이 아니라, 업그레이드 직후에 아래를 빠르게 발견하는 것입니다.

- 작업 디렉터리 경로만 바꿨는데 바이너리 해시가 달라짐
- `trim-paths`를 켰다고 생각했는데 여전히 절대 경로가 남음
- `.trim-paths.json`이 새로 생겨 artifact glob에 빨려 들어갈 위험이 있음

`.trim-paths.json` 자체는 Cargo가 suffix로 고정하고 있는 파일입니다.[^7] 따라서 “이 파일이 생기는지”를 보는 건 1.101 이후부터 의미가 커집니다.

### 2) `trim-paths`를 켰을 때의 산출물 정책(artifact exclude)을 같이 바꾸기

`trim-paths`의 값은 RFC에서 `none/macro/diagnostics/object/all` 같은 스코프 개념으로 설명되고, `object`는 실행파일/라이브러리 내부를 sanitize하는 데 초점이 맞춰져 있습니다.[^5]

실무에서 첫 도입은 보통 아래 한 줄로 시작합니다.

```toml
# Cargo.toml (workspace root)
[profile.release]
trim-paths = "object"
```

그 다음이 진짜입니다.

- 릴리스 artifact 수집 단계에서 `*.trim-paths.json`를 제외
- (macOS 등) split debuginfo를 쓰는 팀은 “경로가 어디에 남는지”를 실제로 확인

Cargo/rustc는 링커가 넣는 경로를 모두 통제하지 못한다고 이미 문서로 못 박았습니다.[^6] 따라서 “설정은 켰으니 끝”이 아니라, 산출물 grep과 심볼라이저 테스트까지가 한 묶음입니다.

### 3) CI 캐시 관점에서 같이 묶어 볼 것: `CARGO_INCREMENTAL`과 debuginfo

Rust 1.101 공지에서 `dev` 프로파일을 더 빠르게 만들기 위해 debuginfo 기본값을 바꿀 수도 있다는 뉘앙스를 줬습니다.[^1] 이게 실제로 기본값 변화로 들어오는 시점이 오면, CI 캐시와 로컬 개발의 기대치가 다시 흔들립니다.

이미 Cargo 쪽에서는 “dev 프로파일에서 debuginfo를 줄이면 빌드 성능/디스크 사용이 좋아진다”는 가이드를 제공하고 있고, 그 트레이드오프(디버깅을 위해서는 rebuild가 필요함)도 적어뒀습니다.[^12]

또 CI에서는 incremental compilation이 오히려 캐싱 효율을 떨어뜨릴 수 있어 끄는 가이드를 쉽게 찾을 수 있습니다.[^13]

이건 1.101의 직접 변경은 아니지만, 1.101에서 `build.profile`이 들어오면서 “dev/debug 분리”가 팀 규칙으로 더 자주 채택될 가능성이 커졌습니다. 결국 CI 캐시 키 설계는 다음을 더 명시적으로 포함해야 합니다.

- 어떤 프로파일로 빌드했는가
- incremental이 켜져 있는가
- debuginfo 레벨이 무엇인가
- (가능하면) `rustc -Vv` 출력

## `#[optimize]` 안정화가 팀 산출물 재현성에 미치는 간접 효과

Rust 1.101.0은 per-function 최적화 힌트 `#[optimize(size|speed|none)]`를 안정화했습니다.[^1] 공식 공지도 “이건 힌트일 뿐 결과는 보장되지 않는다”고 선을 긋습니다.[^1]

이 기능은 “기본값 변화”가 아니라서, 단독으로는 조직 업데이트의 위험도가 낮습니다. 그런데 팀 빌드 관점에서는 두 가지 이유로 간접 리스크가 있습니다.

1) 의존성 업데이트만으로 산출물이 달라질 수 있음
- 어떤 크레이트가 1.101부터 `#[optimize]`를 도입하면, 그 크레이트가 빌드되는 프로파일/최적화 플래그 조합에 따라 코드 생성이 달라질 수 있습니다.

2) 디버깅 계약을 더 세분화하고 싶어지는 유혹
- “release 빌드인데 특정 함수만 `#[optimize(none)]`로 디버깅 가능하게 하자” 같은 패턴이 생길 수 있습니다.
- 이건 디버깅 효율을 올릴 수 있지만, 프로파일링/성능 측정에서 “동일 바이너리인가”를 더 조심해야 합니다.

이 항목은 1.101을 올리기 전에 반드시 해야 하는 체크리스트라기보다, “1.101 이후 산출물 변화를 해석할 때” 새로운 원인이 하나 늘었다는 정도로 잡는 게 맞습니다.

## 반론과 회의론: 이번 변경은 ‘기본값 변화’가 아니라 ‘옵션 추가’에 가깝다

회의적으로 보면, 1.101에서 팀 빌드에 위험한 건 대부분 “옵션이 생겼다/안정화됐다”이고, 당장 모든 레포에서 산출물이 바뀌는 건 아닙니다.

- `build.profile`은 기본값을 바꾸는 옵션이지만, 기본값 자체가 1.101에서 즉시 바뀌었다고 공지하진 않았습니다.[^1]
- `trim-paths`도 안정화됐지만, opt-in 예시로 제공됩니다.[^1]

이 반론은 맞습니다. 다만 조직에서의 문제는 “기본값이 바뀌었는가”보다 “같은 커맨드가 더 이상 같은 의미가 아니게 되는가”에서 더 많이 터집니다.

- 팀원이 개인 설정으로 기본 프로파일을 바꾸기 시작하면, `cargo build`는 더 이상 “dev”의 동의어가 아닙니다.[^3]
- `trim-paths`는 켜는 순간 산출물 패키징 정책까지 같이 바뀌어야 하고, 그렇지 않으면 sidecar 파일이 정책의 구멍으로 빠져나갑니다.[^7]
- git fetch는 “환경 의존 제거”가 아니라 “환경 의존 지점 이동”일 수 있습니다.

결국 이번 릴리스의 위험은 컴파일 에러 형태보다 “조용한 비대칭” 형태로 나타날 가능성이 큽니다.

## 앞으로 지켜볼 것: dev 프로파일, trim-paths 기본화, git 필수화

1.101 공지문에는 “미래에 dev 프로파일의 debuginfo 기본값을 바꿀 수 있다”는 방향성이 들어 있습니다.[^1] Cargo 쪽에서도 dev/debug 분리, 빌드 성능을 둘러싼 논의가 오래 이어져 왔습니다.[^14]

또한 `trim-paths`는 “일부 built-in 프로파일에서 `object`를 기본값으로 만드는 것”을 고려 중이라고 밝혔습니다.[^1] 이게 실제로 들어오면 “업데이트만 했는데 산출물 문자열이 바뀌었다”가 현실이 됩니다.

마지막으로 git fetch는 아예 `git`을 요구할 계획이라고 공지돼 있습니다.[^1] 따라서 1.101에서 문제가 없더라도, 조직 CI 베이스 이미지에서 `git`을 “우연히 들어 있는 도구”가 아니라 “빌드 입력값의 일부”로 승격시키는 게 자연스럽습니다.

이 세 가지는 전부 “언젠가”의 이야기처럼 들리지만, 연말 배포 윈도우처럼 변경을 미루기 어려운 시점에는 ‘미리 고정해둔 계약’이 가장 싸게 먹힙니다.

## 참고 자료

- [Announcing Rust 1.101.0](https://blog.rust-lang.org/2026/12/24/Rust-1.101.0/)
- [Rust version 1.101.0 released (LWN.net)](https://lwn.net/Articles/1116414/)
- [Cargo 1.101 Changelog](https://doc.rust-lang.org/nightly/cargo/CHANGELOG.html)
- [Cargo Configuration: net.git-fetch-with-cli](https://doc.rust-lang.org/cargo/reference/config.html#netgit-fetch-with-cli)
- [Cargo Configuration: build.profile](https://github.com/rust-lang/cargo/blob/master/doc/book/src/reference/config.md#buildprofile)
- [RFC 3127: trim-paths](https://rust-lang.github.io/rfcs/3127-trim-paths.html)
- [rustc book: Remap source paths](https://doc.rust-lang.org/nightly/rustc/remap-source-paths.html)
- [Rust 1.101.0 Release (rust-lang/rust)](https://github.com/rust-lang/rust/releases/tag/1.101.0)
- [releases.rs: Rust 1.101.0](https://releases.rs/docs/1.101.0/)
- [Rustfmt: Style edition (Edition Guide)](https://doc.rust-lang.org/stable/edition-guide/rust-2024/rustfmt-style-edition.html)
- [Cargo source: trim-paths unremap suffix](https://doc.rust-lang.org/stable/nightly-rustc/src/cargo/compiler/trim_paths.rs.html)

[^1]: <https://blog.rust-lang.org/2026/12/24/Rust-1.101.0/>
[^2]: <https://doc.rust-lang.org/nightly/cargo/CHANGELOG.html>
[^3]: <https://github.com/rust-lang/cargo/blob/master/doc/book/src/reference/config.md>
[^4]: <https://doc.rust-lang.org/cargo/reference/profiles.html?highlight=build-override>
[^5]: <https://rust-lang.github.io/rfcs/3127-trim-paths.html>
[^6]: <https://doc.rust-lang.org/nightly/rustc/remap-source-paths.html>
[^7]: <https://doc.rust-lang.org/stable/nightly-rustc/src/cargo/compiler/trim_paths.rs.html>
[^8]: <https://fossies.org/diffs/rustc/1.100.1_vs_1.101.0/src/tools/cargo/doc/book/src/reference/profiles.md-diff.html>
[^9]: <https://lwn.net/Articles/1116414/>
[^10]: <https://doc.rust-lang.org/cargo/reference/config.html>
[^11]: <https://doc.rust-lang.org/stable/edition-guide/rust-2024/rustfmt-style-edition.html>
[^12]: <https://doc.rust-lang.org/cargo/guide/build-performance.html>
[^13]: <https://rustprojectprimer.com/archived/corrode-faster-rust-compile-times.pdf#page=26>
[^14]: <https://blog.rust-lang.org/inside-rust/2024/12/13/this-development-cycle-in-cargo-1.84/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
