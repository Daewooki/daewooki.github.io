---
title: "VS Code 1.151: 상주 Agent Host가 만든 운영 경계와 Docker 없는 Dev Containers"
description: "GitHub environments GA와 클라이언트 없는 스케줄 자동화는 VS Code를 IDE가 아니라 상주 실행 호스트로 만든다. 권한·네트워크·업데이트·감사로그·비용 관점에서 운영 경계를 다시 본다."
date: 2026-12-19 11:25:38 +0900
categories: ["News", "Tools"]
tags: ["vscode", "agent-host", "github-environments", "dev-containers", "automation", "opsec"]
render_with_liquid: false
---

## 2026-12-15 Stable 배포에서 실제로 바뀐 것

VS Code 1.151.0 Stable은 2026년 12월 15일에 배포됐고, 릴리스 하이라이트의 중심이 “원격 에이전트 세션 지속”과 “백그라운드 스케줄 자동화”로 잡혔습니다.[^1]

이번 릴리스에서 운영 관점으로 가장 큰 변화는 기능 목록이 아니라 경계선입니다.

- GitHub environments가 **GA(Generally Available)**가 되면서, “내 노트북에서만 돌아가는 IDE”가 아니라 “내 개발 머신을 원격에서 쓰는 호스트”라는 모델이 정식 경로로 들어왔습니다. 세션은 호스트 머신에서 실행되며 호스트가 온라인 상태여야 계속 진행됩니다.[^1]
- Automations(Preview)에서 “스케줄 자동화가 클라이언트 연결 없이도 실행”되기 시작했습니다. 이를 위해 `code agent host`로 시작되는 호스트 프로세스를 백그라운드에 띄워 스케줄을 처리합니다.[^2]
- Dev Containers가 “Docker Desktop”에 묶이지 않는 방향으로 더 밀립니다. macOS 26+ Apple silicon에서는 Apple의 `container` CLI를 이용해 Agents window에서 Dev Containers를 실행할 수 있다고 문서화됐습니다(Experimental). Docker가 필수가 아닌 흐름을 VS Code가 기능으로 끌어올린 셈입니다.[^3]

뉴스로서의 포인트는 단순합니다. IDE 기능이 늘어난 게 아니라, 상주하는 호스트 프로세스(Agent Host)와 그 주변 운영 체계(정책/감사/네트워크/업데이트/비용)가 팀 표준의 일부가 됐습니다.[^4]

(예전에 정리했던 에이전트 워크플로 표준화/운영 관련 글은 맥락만 이어가고, 이번 글에서는 1.151이 만든 경계 이동 자체에 집중합니다: [VS Code 1.140의 에이전트 워크플로 표준화](https://daewooki.github.io/posts/vscode-agent-workflow-standardization/), [VS Code 1.142: 에이전트를 운영 가능한 기능으로 만드는 캔버스·채팅 이동·관리자 제어](https://daewooki.github.io/posts/vscode-1142-agent-operations-guide/), [Copilot Cloud agent sessions 장애가 드러낸 에이전트 IDE/CLI의 장애 전파 경로](https://daewooki.github.io/posts/copilot-agent-sessions-failure-propagation/))

## GitHub environments GA: “원격 접속”이 아니라 “호스트 공유”가 표준 경로가 됨

VS Code 문서에서 말하는 GitHub environments는 GitHub Actions의 Environments 기능을 IDE에 붙인 게 아닙니다. “내 개발 머신을 GitHub 계정으로 등록해, 지원되는 Copilot 클라이언트(예: 다른 VS Code, 브라우저 Agents window, GitHub Mobile 등)에서 같은 에이전트 세션을 이어서 쓰는” 호스트 공유 경로입니다.[^1]

GA가 되면서 조직 입장에서는 이제 이걸 “개발자 개인의 편의 기능”으로 치부하기가 어려워졌습니다. 왜냐하면 이 모델은 기본적으로 다음을 전제로 하기 때문입니다.

1) 세션 실행 권한은 호스트의 OS 권한을 상속합니다. 에이전트가 파일을 읽고 커맨드를 실행한다는 것은, 결국 호스트 사용자 계정으로 실행되는 프로세스가 하는 일입니다. Agent Host 아키텍처 문서도 “host가 workspace 옆에서 실행되고 파일 작업/커맨드를 workspace 근처에서 실행”한다고 명시합니다.[^4]

2) 원격 클라이언트는 “대화만 보는 UI”가 아니라, 세션/도구/워크스페이스 리소스에 대한 접근을 얻게 됩니다. 보안 가이드에는 GitHub environments로 연결하면 “세션, 도구, 워크스페이스 리소스에 대한 trusted-owner access”를 받는다고 적혀 있습니다.[^5]

3) 감사/보관 관점에서 대화/행동이 GitHub로 미러링되며, 대화 내용은 end-to-end encrypted가 아니라고 문서가 못 박습니다. 이건 데이터 분류/보관 정책(특히 소스코드/고객정보/비공개 설계 문서)을 가진 조직에서는 바로 검토 항목입니다.[^5]

여기서 흔히 나오는 오해가 “원격으로 접속하니까 VDI/Jumpbox랑 비슷한가?”입니다. 비슷해 보이지만 결이 다릅니다.

- VDI/Jumpbox는 원격 데스크톱으로 사람을 들여보내고, 네트워크/파일 반출 정책을 중앙에서 강제하는 쪽이 전형적인 설계입니다.
- GitHub environments 기반 Agent Host는 “사람 UI”가 아니라 “세션 제어 프로토콜(AHP) + 도구 실행”이 핵심입니다. 즉, 원격 접속 경로의 단위가 RDP 세션이 아니라 agent session이고, 그 session이 호출하는 shell/file/network/tool입니다.[^4]

결론적으로 GitHub environments GA는 IDE 기능이라기보다, 팀이 어느 머신을 “개발 머신”으로 인정할지(개인 워크스테이션 vs 관리형 빌드 박스 vs 전용 자동화 호스트)라는 표준을 건드립니다.[^1]

## ‘클라이언트 없이도’ 스케줄 자동화 실행: 상주 프로세스가 생기는 순간의 운영 현실

VS Code 1.151은 `chat.automations.runInBackground`(Preview)를 켜면, 스케줄된 automation이 실행될 때 더 이상 클라이언트를 붙들고 있을 필요가 없다고 설명합니다. 대신 호스트에 `code agent host`가 백그라운드로 떠서 스케줄을 처리합니다.[^2]

이 한 줄이 운영을 갈라놓습니다.

- 이전: 에이전트/자동화는 “사람이 IDE를 켜두는 동안”만 신뢰할 수 있는 실행 컨텍스트
- 이후: 에이전트/자동화는 “호스트 머신이 깨어 있고 Agent Host가 살아 있는 동안” 계속 실행되는 상주 워크로드

문서에는 “컴퓨터가 awake이고 operational이어야 한다”, “sleeping 컴퓨터를 깨우지 않는다”, “stopped host를 재시작하지 않는다” 같은 운영 전제도 같이 적혀 있습니다.[^1]

여기서부터는 IDE 기능 논의가 아니라 데몬/서비스 운영 논의입니다.

### 5분 idle shutdown, 그리고 runInBackground의 의미

공식 문서에 따르면 standalone 또는 remote Agent Host 서버(`code agent host`로 시작한 호스트, SSH나 dev tunnel 호스트 포함)는 마지막 클라이언트가 끊긴 뒤 약 5분 후에 종료되는 동작이 기본입니다. scheduled automation은 그 호스트가 떠 있어야 다시 실행됩니다. 이를 유지하기 위해 `chat.automations.runInBackground`를 켜면 “connected client 없이도 scheduled work가 남아 있으면 서버를 유지”합니다.[^6]

이 설정은 off-by-default이고, 켠다고 해서 컴퓨터를 깨우는 기능은 아닙니다. 따라서 “야간 자동화”를 하겠다고 이 기능을 켜는 순간, 팀은 슬립 정책/전원 정책/호스트 수명주기까지 같이 결정해야 합니다.

### 실제로 어떤 자동화를 돌리게 되는가

자동화 문서는 automation을 “saved prompt + session configuration”으로 정의하고, 스케줄(Hourly/Daily/Weekly/Cron) 또는 이벤트 기반(클라우드 automation)으로 실행한다고 설명합니다. 그리고 중요한 문장을 넣습니다. “Each run uses the selected agent and model, so account for recurring usage when choosing a schedule.”[^6]

즉 비용은 CI처럼 ‘빌드 시간’이 아니라 ‘토큰/모델 호출’로 새어 나갈 수 있고, 스케줄은 비용 모델의 일부가 됩니다.

## 권한 모델: “누가 무엇을 할 수 있는가”가 계층형으로 쪼개짐

상주 Agent Host 모델에서 권한은 최소 4계층으로 나뉩니다.

1) 호스트 OS 권한: 파일/프로세스/네트워크는 결국 host user가 가진 권한입니다.
2) VS Code/Agent Host 정책: 예를 들면 GitHub environments 공유 자체를 정책으로 막거나, 특정 harness를 막거나, 도구 카테고리를 비활성화하는 장치 정책이 존재합니다.[^7]
3) Copilot enterprise-managed settings: permissions rule list(allow/ask/deny), sandbox 같은 런타임 통제는 Copilot harness(Agent Host)에서만 enforced된다고 문서가 구분합니다.[^7]
4) 세션 권한(permissions mode)과 도구 승인: 같은 사용자라도 세션마다 승인 모델이 달라질 수 있습니다.

이게 왜 중요하냐면, 운영자가 “정책을 걸었다”고 믿는 레이어와 실제 실행이 강제되는 레이어가 다를 수 있기 때문입니다.

### 정책과 구현의 틈: GitHub environments 차단이 어디까지 적용되는가

VS Code는 GitHub environments 공유를 막기 위한 장치 정책(`ChatAgentHostGitHubEnvironments`)을 제공하고, `chat.agentHost.githubEnvironments.enabled`를 정책으로 제어할 수 있다고 문서에 적습니다.[^7]

그런데 2026년 12월 3일에 등록된 이슈에서는, UI에서 정책으로 GitHub environments를 막아도 `code agent host --github-environment` 경로가 동일한 정책을 적용하지 않아서 등록이 진행될 수 있다는 리포트가 있습니다(이슈 본문은 device `remoteControl` 정책과 account preview-features 매핑 사이의 불일치를 지적).[^8]

이 이슈가 앞으로 어떻게 해결될지는 별개로, 운영자가 지금 당장 가져가야 할 결론은 간단합니다.

- “정책이 있으니 괜찮다”가 아니라, **CLI 경로까지 포함해서** 차단이 강제되는지 검증해야 합니다.
- 개발자에게 `code` CLI가 있는 환경에서는, UI 가드만 믿고 정책 준수를 가정하면 빈틈이 생길 수 있습니다.

### 클라이언트가 제공하는 도구는 연결이 끊기면 사라진다

Agent Host 아키텍처 문서는 중요한 제약을 같이 말합니다. “Connected clients can contribute tools(extensions나 browser tools). 이런 도구 호출은 그 도구를 제공한 client로 라우팅되며, 그 client가 연결돼 있어야 한다.”[^4]

즉 “클라이언트 없이도 스케줄 실행”은 만능이 아닙니다.

- 호스트에 설치된 tool(파일/쉘/호스트 내 리소스)은 계속 가능
- 클라이언트가 제공하는 tool(특정 extension tool, 브라우저 상호작용 등)은 끊기면 불가

스케줄 automation을 설계할 때, 도구 의존성이 “호스트 내장”인지 “클라이언트 제공”인지 분리하지 않으면, 특정 시간대에만 실패하는 형태가 됩니다.

## 네트워크 모델: localhost 토큰 보호 + dev tunnel/relay, 그리고 방화벽 현실

`code agent host`는 기본적으로 localhost에 바인딩하고 connection token으로 보호한다고 문서에 적혀 있습니다.[^4]

이건 안전한 기본값이지만, 운영을 시작하면 곧바로 다음 질문을 만나게 됩니다.

- 호스트를 어디까지 원격에서 접근 가능하게 할 것인가
- 접근 경로를 dev tunnel로 할 것인가, GitHub environments relay로 할 것인가
- 방화벽/프록시/SSL inspection 환경에서 WebSocket 기반 AHP 연결이 어떻게 동작하는가

### connection token은 어디에 붙는가

VS Code 소스 트리의 문서(LOCAL_ENDPOINT.md)에는 로컬 endpoint에 WebSocket으로 연결할 때 query parameter로 `?tkn=<connectionToken>`을 제공하고, 토큰이 없거나 틀리면 WebSocket upgrade 단계에서 HTTP 403으로 거절된다고 설명돼 있습니다.[^9]

여기서 운영 이슈는 두 가지입니다.

- 토큰이 URL로 흘러다닙니다. URL이 로그/프록시/브라우저 히스토리/스크린샷에 남는 환경이면 그 자체가 사고가 됩니다.
- 토큰 회전/폐기/수명주기 관리가 필요합니다. “개발자 편의”로 시작한 호스트 공유가 “상주 호스트 계정의 원격 제어 토큰”으로 성격이 바뀌기 때문입니다.

AHP 스펙은 “AHP endpoint 자체의 access control은 transport layer concern”이라고 명시합니다. 즉 토큰/인증은 구현과 운영이 책임집니다.[^10]

### dev tunnel은 ‘편리한 대신’ 네트워크 경계를 바꾼다

Agent Host 문서에는 `--tunnel` 옵션으로 dev tunnel을 통해 노출할 수 있다고 적혀 있습니다.[^4]

문제는 dev tunnel이 편리할수록 조직 경계가 흐려진다는 점입니다.

- 사내망에서만 접근 가능하던 개발 자산이 “GitHub 계정 기반 원격 접근”으로 바뀌면, 인증/SSO/단말 신뢰/조건부 접근 같은 계층이 같이 따라와야 합니다.
- 보안 문서에서도 “only connect from clients and devices you trust”, “protect the account used to register the host”처럼 계정 보안이 곧 호스트 보안이 되는 구조를 전제로 합니다.[^5]

결국 네트워크 관점에서는 Agent Host를 ‘원격 개발’의 한 변형으로 취급하면 안 되고, “원격에서 shell/file/network가 실행되는 프로세스”로 취급해야 합니다.

## 업데이트/패치/수명주기: IDE 업데이트가 아니라 ‘호스트 런타임’ 업데이트가 된다

상주 프로세스가 되면, 업데이트는 더 이상 “개발자 로컬 IDE 최신화”로 끝나지 않습니다.

- 호스트 런타임과 CLI(`code agent host`)가 보안 패치/프로토콜 업데이트/AHP 호환성에 민감해집니다.
- 호스트가 팀의 자동화를 돌리는 순간, 업데이트는 배포 파이프라인의 일부가 됩니다(예: “업데이트 후 자동화가 멈춤”은 곧 업무 중단).

GitHub 릴리스 페이지는 1.151.0 태그/커밋이 릴리스됐음을 보여주고(서명된 커밋), 공식 업데이트 페이지로 연결합니다.[^11]

macOS 쪽에서는 Homebrew cask도 1.151.0을 최신 버전으로 표기합니다.[^12]

운영 관점에서 중요한 건 “어떤 채널을 표준으로 고정할 것인가”입니다.

- 개인 워크스테이션: 자동 업데이트 허용이 흔함
- 공유 호스트(팀 공용): 자동 업데이트가 곧 예기치 않은 동작 변화가 됨

여기서 VS Code는 전통적인 서버 소프트웨어와 달리 “개발자 앱”의 UX를 가져갑니다. 그래서 업데이트 전략을 팀이 별도로 세우지 않으면, 스케줄 자동화 같은 기능이 조직의 배포 표준을 우회하는 형태로 들어옵니다.

## 감사로그/가시성: OpenTelemetry가 사실상 ‘운영 가능성’의 핵심이 됨

상주 프로세스가 되면 “무슨 작업이 언제 실행됐는지”를 IDE UI로만 추적하는 건 불가능해집니다. 1.151 시점의 문서 흐름에서, Microsoft/GitHub가 제시하는 관측 수단은 사실상 OpenTelemetry입니다.

VS Code 문서는 Agent Host 세션에서 `chat.agentHost.otel.*` 설정으로 OTel export를 구성할 수 있고, 토큰 사용량/도구 실행/LLM 호출을 trace/metric/event로 내보낼 수 있다고 설명합니다.[^13]

더 중요한 건 “조직이 중앙에서 강제할 수 있느냐”인데, GitHub Changelog에는 enterprise-managed settings의 `telemetry` 블록으로 VS Code와 CLI(Agent Host 프로세스 포함)의 OTel export 목적지를 조직이 지정할 수 있다는 설명이 있습니다.[^14]

이게 의미하는 바는 명확합니다.

- 스케줄 자동화가 ‘밤에 혼자’ 돌아가는 순간부터, 실행 이력은 보안/감사 대상입니다.
- 로컬 호스트에서 실행된 에이전트가 파일을 읽고 네트워크를 호출했다면, 나중에 사후 분석이 가능해야 합니다.

보안 문서는 “conversation content는 end-to-end encrypted가 아니다”라고 적고, OTel 문서는 content capture는 기본 off라고 적습니다. 즉, 운영자는 “대화 내용까지 수집”과 “메타데이터만 수집”을 구분해서 설계를 해야 합니다.[^5]

## 비용: ‘자동화’가 들어오면 토큰/호스트/전력/네트워크가 비용 항목이 된다

VS Code automations 문서에 “각 실행은 선택된 agent와 model을 사용하므로 recurring usage를 고려하라”는 경고가 들어간 시점에서, 비용은 기능의 일부입니다.[^6]

여기서 비용은 4종류로 나뉩니다.

1) 모델 비용: Copilot 플랜/추가 과금/외부 모델(BYOK) 사용량
2) 호스트 비용: 항상 켜져 있어야 하는 머신(워크스테이션/서버/미니PC/클라우드 VM)
3) 운영 비용: 패치/정책/감사/장애 대응
4) 기회비용: 잘못된 automation이 계속 실패하거나 잘못된 변경을 쌓는 비용

특히 2) 호스트 비용은 조직을 흔듭니다. 지금까지는 “개발 PC는 사람이 쓰는 동안만” 켜져 있으면 됐는데, 이제는 “야간 automation을 위해” 켜져 있어야 하는 순간이 생깁니다. 이때 선택지가 갈립니다.

- 개인 워크스테이션 상주: 싸지만 통제가 약함(권한/데이터/감사/퇴사/분실)
- 팀 공유 호스트: 통제는 쉬워지지만 계정/권한 분리가 어렵고, 결국 작은 서버 운영이 됨
- 클라우드 세션/클라우드 automation으로 전환: 호스트 가용성은 서비스가 관리하지만, 데이터 반출/권한/비용 모델이 바뀜[^5]

VS Code가 기능을 밀어붙일수록, “어디서 실행할 것인가”가 비용/보안/생산성의 공통 분모가 됩니다.

## 현실적인 실행 예시: ‘스케줄 자동화’를 팀 호스트로 돌릴 때 필요한 최소 구성

여기서는 장난감이 아니라 실제로 팀에서 나오는 업무를 대상으로 잡습니다.

- 매일 밤(업무 시간 외) 특정 monorepo에서 변경된 OpenAPI 스펙을 탐지
- 관련 SDK 패키지의 코드젠 결과가 최신인지 확인
- 결과를 PR 코멘트/이슈로 정리하거나, 최소한 리포트 파일을 생성

이 작업은 CI로도 할 수 있지만, “로컬 개발 도구/자격증명/사내 네트워크 접근”이 필요한 경우가 있어서 호스트 기반 automation이 유리한 케이스가 있습니다. 이때 VS Code 1.151의 조합이 들어옵니다.

### 1) 호스트 머신 전제

- 호스트는 깨어 있어야 합니다(절전/슬립 정책 확인)
- VS Code Stable 1.151.0이 설치되어 있어야 합니다[^1]
- GitHub environments로 공유할 거면, `chat.agentHost.githubEnvironments.enabled`가 정책/설정으로 막혀 있지 않아야 합니다[^15]

### 2) (선택) standalone Agent Host를 띄우는 방식

문서상 standalone Agent Host는 다음 명령으로 시작합니다.

```bash
code agent host
```

기본값은 localhost 바인딩 + connection token 보호입니다.[^4]

실제로는 `code agent ps`, `code agent kill` 같은 관리 커맨드가 배너에 노출되는 형태로 구현돼 있고, 관련 이슈에도 출력 예시가 올라와 있습니다.[^16]

여기서 중요한 운영 포인트는 “이 프로세스가 서비스처럼 관리되어야 한다”는 점입니다. 개발자가 터미널에서 띄워놓는 형태로 시작하면, OS 재부팅/세션 로그아웃/업데이트에서 바로 끊깁니다.

### 3) GitHub environments를 통한 원격 접속(세션 지속)

공식 가이드는 Agents window에서 Remote Connections 메뉴를 통해 GitHub environments로 호스트를 공유하고, 다른 클라이언트에서 같은 GitHub 계정으로 접속하는 플로우를 설명합니다.[^17]

보안 문서가 강조하듯, 이 단계는 “대화를 공유”가 아니라 “호스트 리소스 접근”을 열어주는 것입니다.[^5]

### 4) Automations 설정: 원격에서 관리 + 클라이언트 없이 실행

원격에서 호스트의 automation을 관리하려면 `chat.automations.githubEnvironments.enabled`(Experimental)을 클라이언트/호스트 양쪽에서 켜야 하고, 호스트에서는 명시적으로 true가 필요하다고 AI settings reference가 적고 있습니다.[^15]

그리고 핵심인 “클라이언트 없이도 스케줄 실행”은 다음 설정입니다.

- `chat.automations.runInBackground`: scheduled automation을 connected client 없이 실행하기 위해 `code agent host`를 백그라운드로 유지[^2]

예를 들어 호스트의 settings.json(머신 스코프/프로필 스코프 정책을 팀 기준으로 결정)에는 이런 값이 들어가게 됩니다.

```json
{
  "chat.automations.enabled": true,
  "chat.automations.githubEnvironments.enabled": true,
  "chat.automations.runInBackground": true
}
```

스케줄 자체는 “호스트가 깨어 있고, Agent Host가 떠 있어야 한다”는 제약이 그대로 적용됩니다. missed schedule에 대해 catch-up run이 “한 번” 일어날 수 있다는 동작도 문서에 적혀 있어, 정확한 배치 처리를 기대하면 함정이 됩니다.[^6]

### 5) 실패 모드(운영자가 실제로 겪는 것)

- 호스트 sleep 진입 → 스케줄 누락 → 다음날 아침 catch-up 1회 → 업무 시간에 갑자기 리포트 생성/커밋 시도
- 클라이언트 제공 tool(특정 extension tool)에 의존 → 야간에는 클라이언트 미연결 → automation은 실행되지만 중간에 도구 호출이 막혀 실패
- 정책/UI에서 GitHub environments 차단했는데, CLI 경로로 host 등록이 되는지 여부 같은 틈 → 통제 불능 이슈로 번짐[^8]

이걸 막으려면 결국 “스케줄 자동화를 돌릴 전용 호스트”를 분리하고, 그 호스트의 권한/네트워크/업데이트/감사를 별도 운영하는 방향으로 갑니다.

## Dev Containers를 Docker 없이: Apple container experimental은 ‘비용/정책’ 이슈를 정면으로 건드린다

VS Code 1.151 릴리스 노트는 macOS 26+ Apple silicon에서 Agents window의 Dev Containers가 Apple의 `container` CLI로 실행될 수 있고, Docker가 필요 없다고 적습니다(Experimental). 또한 Docker Compose 기반 Dev Container 구성은 지원하지 않고, terminal sandboxing도 지원하지 않는다고 명시합니다.[^3]

이 흐름은 macOS만의 기능 추가가 아니라, 조직 운영 관점에서 꽤 큰 함의를 가집니다.

### Docker Desktop 라이선스/배포/보안 이슈를 우회하려는 자연스러운 압력

기업에서 Dev Containers 확산을 막는 요소는 보통 기술이 아니라 배포/정책입니다.

- Docker Desktop 라이선스/승인
- 커널 확장/보안 에이전트와의 충돌
- 네트워크 프록시/인증서/레지스트리 접근 정책

VS Code가 “컨테이너 엔진 선택”을 기능으로 올리고, Windows에서는 WSL의 `wslc`, macOS에서는 Apple `container`를 대안으로 문서화한 건, 이 압력을 제품 로드맵으로 받아들였다는 신호에 가깝습니다.[^3]

### Apple container의 성격: 경량 VM 기반, 그리고 요구사항의 날카로움

Apple container는 오픈소스 프로젝트로 GitHub에 공개돼 있고, 커맨드 레퍼런스 문서가 존재합니다.[^18]

VS Code 문서는 Apple container 사용 조건을 “macOS 26+ Apple silicon”으로 고정했고, 첫 시작 시 커널 다운로드로 초기 startup이 느릴 수 있고, 설치/업데이트는 macOS Installer를 통해 admin password를 요구할 수 있다고 설명합니다.[^3]

이건 팀 표준에 그대로 영향을 줍니다.

- 개발자 Mac이 macOS 26으로 올라가 있지 않으면, Docker-less Dev Containers 전략이 성립하지 않습니다.
- 반대로 말하면, 조직이 OS 업그레이드를 강제하는 이유가 “보안 패치”에서 “개발 표준”으로 확대될 수 있습니다.

### ‘Docker가 없다’가 곧 ‘격리가 강하다’는 뜻은 아니다

VS Code는 Apple container/WSL containers에서는 terminal sandboxing이 지원되지 않는다고 명시합니다.[^3]

즉 컨테이너를 쓰지만, VS Code가 제공하던 일부 안전장치(명령 제한/샌드박스)에 기대고 있다면 오히려 후퇴할 수 있습니다.

추가로 Dev Containers 문서에는 credential forwarding(예: Git config/credentials, SSH agent, GPG agent)을 전달하는 기능이 있고, 이를 끌 수 있는 설정도 언급됩니다.[^3]

호스트가 상주 에이전트 실행 머신이 되는 구조에서 credential forwarding은 생산성 기능이면서 동시에 가장 위험한 기능이 됩니다. “컨테이너 안에서만 돌아가니 안전”이 아니라, “컨테이너 안에서 내 자격증명을 사용할 수 있다”가 되는 순간이기 때문입니다.

## 반론과 회의론: 이걸 ‘서버 운영’까지 할 가치가 있나

회의론은 충분히 타당합니다.

1) 스케줄 자동화는 이미 CI에서 잘 되는데, 왜 개발 머신을 상주시켜야 하나
2) 호스트를 공유하면 계정/권한/감사/네트워크까지 다 끌려 들어오는데, IDE 기능으로 감당 가능한가
3) Apple container는 Experimental이고, Compose 미지원/샌드박스 미지원이면 실전성이 떨어지는 것 아닌가

이 반론에 대한 내 결론은 “케이스가 명확히 갈린다”입니다.

- CI로 가능한 작업(레포 이벤트 기반, 테스트/빌드/배포, 외부 접근 제한 필요): 원칙적으로 CI가 맞습니다.
- 호스트 환경이 필요한 작업(사내망 접근, 로컬 도구 체인, GPU/특수 하드웨어, 사내 프록시/인증서, 대화형 디버깅까지 포함한 장시간 agent 작업): 이런 케이스는 결국 ‘호스트 실행’이 필요하고, VS Code가 그걸 제품으로 밀어넣는 흐름입니다.[^4]

Apple container도 마찬가지입니다. Compose가 필요한 팀은 Docker 계열을 계속 쓸 가능성이 큽니다. 반대로 “단일 컨테이너 기반 Dev Container + 표준 툴체인” 정도로도 가치가 나오는 팀은 Docker Desktop을 배제하는 게 오히려 운영/보안 승인이 쉬워질 수 있습니다.[^3]

## 앞으로 지켜볼 것: ‘호스트 상주’가 커지면 필연적으로 생기는 제품 요구

VS Code가 1.151에서 “상주 호스트 + 자동화”를 릴리스 하이라이트로 걸었다는 건, 이제부터 요구가 운영 쪽으로 쏠린다는 뜻입니다.

1) 정책 일관성: UI/CLI/host daemon 경로가 동일한 정책을 적용해야 합니다(앞서 본 이슈 같은 틈).[^8]
2) 감사 기본값: OTel을 옵션이 아니라, 조직이 “기본 메타데이터 감사”를 강제할 수 있는 형태가 더 전면으로 나올 가능성이 큽니다.[^14]
3) 호스트 수명주기 도구: `code agent host`가 사실상 서버라면, 서비스 설치/업데이트/롤백/헬스체크가 필요합니다. 지금은 문서와 CLI가 분산되어 있고, 운영자 친화적이라고 보긴 어렵습니다.
4) Docker-less 컨테이너 엔진의 성숙도: Apple container와 WSL containers 흐름은 “Docker Desktop 의존을 줄이려는” 방향이지만, 샌드박스/Compose/네트워크 기능이 어디까지 올라오느냐에 따라 실전 도입이 갈립니다.[^3]

## 지금 할 수 있는 일: 팀 표준을 다시 정의하는 체크리스트

VS Code 1.151을 “개발자 개인 업그레이드”로 처리하면, 기능은 조용히 켜지고 운영 이슈는 나중에 폭발합니다. 지금 같은 타이밍(2026-12-19 KST)에는 오히려 정리하기 좋습니다.

1) 호스트 유형을 정합니다.

- 개인 워크스테이션을 GitHub environment로 공유해도 되는가
- 공유 호스트(점프박스/빌드박스)를 둘 것인가
- 클라우드 세션/클라우드 automation으로 보내야 하는가[^6]

2) 정책 레이어를 매핑합니다.

- 장치 정책으로 GitHub environments를 열거나 닫을지(`ChatAgentHostGitHubEnvironments`)[^7]
- enterprise-managed settings로 harness/tool/permissions를 어디까지 강제할지[^7]
- CLI 경로까지 동일하게 막히는지 검증합니다(특히 `code agent host --github-environment`).[^17]

3) 네트워크 접근 원칙을 정합니다.

- localhost only + dev tunnel only + GitHub environments only 중 무엇을 허용할지
- connection token 취급(보관/회전/폐기)과 로그 노출 가능성을 점검합니다.[^9]

4) 자동화의 비용과 가시성을 정합니다.

- 어떤 automation을 로컬 호스트에서 돌릴지, 어떤 것은 GitHub 클라우드 automation으로 보낼지
- OTel export를 켤지, 켠다면 content capture 없이 메타데이터만 수집할지[^13]

5) Docker 없는 Dev Containers는 ‘가능 여부’가 아니라 ‘지원 범위’로 판단합니다.

- macOS 26+ Apple silicon이 표준인가
- Docker Compose 기반 Dev Container가 필요한가
- terminal sandboxing이 필요한가[^3]

VS Code 1.151은 “에이전트가 IDE 기능”이라는 프레이밍을 벗기고, 에이전트 실행을 운영 가능한 호스트 프로세스로 밀어붙인 릴리스입니다. 이 경계 이동을 받아들이는 순간, 개발 환경 표준은 IDE 설정이 아니라 호스트 운영 정책으로 완성됩니다.[^1]

## 참고 자료

- [Visual Studio Code 1.151 릴리스 노트](https://code.visualstudio.com/updates/v1_151)
- [microsoft/vscode 릴리스 1.151.0](https://github.com/microsoft/vscode/releases)
- [Agent Host architecture](https://code.visualstudio.com/docs/agents/concepts/agent-host)
- [Run and manage remote agent sessions](https://code.visualstudio.com/docs/agents/run/remote-agent-sessions)
- [Secure development with AI in VS Code](https://code.visualstudio.com/docs/agents/run/security)
- [Create and manage agent automations](https://code.visualstudio.com/docs/agents/run/automations)
- [Understand agent automations](https://code.visualstudio.com/docs/agents/concepts/automations)
- [AI settings reference](https://code.visualstudio.com/docs/agents/reference/ai-settings)
- [Manage AI settings in enterprise environments](https://code.visualstudio.com/docs/enterprise/manage-ai-settings)
- [Monitor agent usage with OpenTelemetry](https://code.visualstudio.com/docs/agents/guides/monitoring-agents)
- [Enterprise-managed OpenTelemetry export for VS Code and CLI](https://blog.github.com/changelog/2026-07-08-enterprise-managed-opentelemetry-export-for-vs-code-and-cli/)
- [Work with agents in Dev Containers](https://code.visualstudio.com/docs/agents/run/dev-containers)
- [apple/container command reference](https://github.com/apple/container/blob/main/docs/command-reference.md)
- [vscode/src/vs/platform/agentHost/LOCAL_ENDPOINT.md](https://github.com/microsoft/vscode/blob/main/src/vs/platform/agentHost/LOCAL_ENDPOINT.md)
- [Agent host ignores policies that disable GitHub Environments (이슈)](https://github.com/microsoft/vscode/issues/351717)
- [Agent Host CLI output is garbled… (이슈)](https://github.com/microsoft/vscode/issues/333375)

[^1]: <https://code.visualstudio.com/updates/v1_151>
[^2]: <https://code.visualstudio.com/updates/v1_151/>
[^3]: <https://code.visualstudio.com/docs/agents/run/dev-containers>
[^4]: <https://code.visualstudio.com/docs/agents/concepts/agent-host>
[^5]: <https://code.visualstudio.com/docs/agents/run/security>
[^6]: <https://code.visualstudio.com/docs/agents/run/automations>
[^7]: <https://code.visualstudio.com/docs/enterprise/manage-ai-settings>
[^8]: <https://www.personscan.online/?_=%2Fmicrosoft%2Fvscode%2Fissues%2F351717%23jQvmX2kWYmD2G1%2FPg3t6Q4oS>
[^9]: <https://github.com/microsoft/vscode/blob/main/src/vs/platform/agentHost/LOCAL_ENDPOINT.md>
[^10]: <https://microsoft.github.io/agent-host-protocol/specification/transport>
[^11]: <https://github.com/microsoft/vscode/releases>
[^12]: <https://formulae.brew.sh/cask/visual-studio-code>
[^13]: <https://code.visualstudio.com/docs/agents/guides/monitoring-agents>
[^14]: <https://blog.github.com/changelog/2026-07-08-enterprise-managed-opentelemetry-export-for-vs-code-and-cli/>
[^15]: <https://afd-vscode-site-fd-prod-dvgdfjcmaka5a3fq.z01.azurefd.net/docs/agents/reference/ai-settings>
[^16]: <https://github.com/Microsoft/vscode/issues/333375>
[^17]: <https://code.visualstudio.com/docs/agents/run/remote-agent-sessions>
[^18]: <https://github.com/apple/container/blob/main/docs/command-reference.md>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
