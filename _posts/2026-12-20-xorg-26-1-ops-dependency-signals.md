---
title: "X.Org Xserver 26.1.0이 데스크톱 운영에 던진 신호"
description: "meson-only 전환과 기본값 하드닝이 배포판 업그레이드·지원 티켓으로 번지는 지점을 운영 관점에서 정리합니다."
date: 2026-12-20 07:57:40 +0900
categories: ["News", "Systems"]
tags: ["xorg", "xwayland", "wayland", "meson", "linux-desktop", "packaging"]
render_with_liquid: false
---

## 26.1.0 릴리스의 사실 관계: 무엇이 나왔나

2026-12-16에 X.Org가 xorg-server 26.1.0을 공개했습니다. 공개 위치는 [X.Org 릴리스 아카이브의 xserver 디렉터리](https://xorg.freedesktop.org/releases/individual/xserver/)이고, 여기에는 `xorg-server-26.1.0.tar.xz`와 서명 파일(`.sig`)이 같이 올라와 있습니다.[^1]

이번 26.1.0은 지난 21.1 계열 이후 오랜만에 “메이저 버전 번호가 바뀐” 릴리스라는 점이 먼저 눈에 띕니다. 그리고 운영 관점에서는 다음 두 가지가 핵심입니다.

- **xorg-server는 “non-Xwayland 서버들 묶음”으로 정리**되었고, Xwayland는 별도 릴리스로 분리되어 같은 날 26.1.0이 따로 나왔습니다. 2026-12-16 타임스탬프 기준으로 아카이브에 `xwayland-26.1.0.tar.xz`가 따로 존재합니다.[^1]
- 빌드/보안 기본값 쪽에서 **패키징과 현장 호환성 티켓을 유발하기 쉬운 변화**가 함께 들어왔습니다. “autotools 제거에 따른 meson-only”, “byte-swapped client 기본 거부”, “font server 연결 기본 비활성” 같은 항목이 이 범주에 들어갑니다.[^2]

이 사실 관계는 2026-12-17자 LWN 요약에서도 같은 결을 확인할 수 있습니다(다만 LWN 본문은 접근 조건에 따라 열람이 제한될 수 있어서, 운영 문서에서는 X.Org 아카이브와 메일링 리스트 아카이브를 1차 근거로 두는 편이 안전합니다).[^3]

## Wayland 시대의 Xorg/Xwayland: 조직에서 남는 운영 의존성

내가 현장에서 자주 보는 데스크톱/워크스테이션 운영 모델은 이미 Wayland가 디폴트가 되어도, X11이 깔끔하게 사라지지 않는 형태입니다.

- 사용자 세션은 Wayland지만, 특정 레거시 툴(EDA, CAD, 산업용 HMI, 오래된 Java/Swing 앱, 구형 OpenGL 경로를 타는 앱, 특정 IME/키보드 훅에 의존하는 앱)이 X11을 요구해서 Xwayland가 항상 떠 있습니다.
- 원격 운영은 여전히 X11 forwarding(보통은 SSH 기반)으로 남아 있거나, 최소한 문제 재현/디버깅 경로에서 Xorg/Xvfb/Xephyr가 도구 체인으로 남아 있습니다.
- 엔터프라이즈 환경에서는 “지원 가능성” 때문에 최신으로 빨리 올리지 못하고, 대신 한번 올릴 때는 배포판 메이저 업그레이드로 크게 움직입니다. 그러면 **한 번의 업그레이드에서 빌드 체계 + 보안 기본값 + ABI/드라이버 조합이 같이 흔들립니다.**

나는 이걸 데스크톱 기술 선택의 문제가 아니라 **운영 의존성** 문제로 봅니다. Xorg/Xwayland가 “내가 좋아서 쓰는 구성요소”가 아니라 “없으면 장애 티켓이 쌓이는 구성요소”로 남아 있는 조직이라면, 이번 26.1.0은 기능 추가보다 **기본값/빌드 계약 변경**이 더 큰 사건입니다.[^2]

## Meson-only 전환: 패키징·빌드 파이프라인의 계약 변경

xorg-server 26.1.0에서 autotools(autoconf/automake 기반)가 제거되고 meson만 남았다는 사실 자체는 새롭지 않습니다. 21.1 시점부터 meson이 사실상 동급 경로였고, 업스트림은 오래전부터 meson으로 무게중심을 옮겨 왔습니다. 다만 **“지원되는 빌드 경로가 하나로 닫히는 순간”**은 얘기가 다릅니다.

- 배포판 패키저는 이미 meson을 쓰고 있었을 가능성이 높습니다. 문제는 엔터프라이즈 내부 빌드/재패키징, 혹은 오래된 스펙 파일/사내 포크에서 `./configure && make`가 아직 살아있는 경우입니다.
- CI/CD에서 “빌드 도구 체인”은 기술이 아니라 계약입니다. meson 버전, ninja 존재 여부, 그리고 meson 옵션 이름이 바뀌었을 때 실패 모드가 달라집니다.

예전에 systemd의 Rust 옵션 변화가 빌드 계약을 어떻게 흔드는지 정리한 글에서도 같은 포인트가 나왔는데, 결국 운영 이슈로 번지는 지점은 코드가 아니라 빌드 계약입니다.
- [systemd Rust 옵션 이후의 빌드 계약: -Drust=auto가 흔드는 지점](https://daewooki.github.io/posts/systemd-rust-auto-build-contract/)

xorg-server 26.1.0에서 meson-only가 의미하는 운영 신호는 다음입니다.

1) “빌드 실패”가 곧바로 “보안 업데이트 지연”으로 연결될 수 있음

xorg-server는 데스크톱 그래픽 스택에서 흔히 “눈에 띄지 않는 핵심”입니다. 이 계층의 업데이트가 지연되면, 보안 공지가 떠도 패치 적용이 미뤄지고, 취약점 대응의 평균 리드타임이 늘어납니다. 이번 릴리스가 기본값 하드닝을 같이 담은 것도, 업스트림이 “기본 보안 자세”를 올리는 쪽으로 프로젝트의 목표를 재정렬하고 있다는 신호로 봅니다.[^2]

2) “엔터프라이즈 데스크톱”에서 가장 까다로운 것은 패키징이 아니라 재현 가능성

내 경험상, 사내 재패키징이 존재하는 조직에서 제일 비용이 큰 구간은
- upstream tarball
- distro spec
- 사내 hardening flags / FIPS / toolchain
- 사내 patchset

이 네 가지가 조합되는 지점입니다. 빌드 시스템이 하나로 고정되면 표면상 단순해 보이지만, 실제로는 “예전에는 우연히 되던 것”이 이제는 “정식 경로로 해야만 됨”으로 바뀝니다. 그 순간에 숨겨진 의존성(예: python 버전/meson 버전, pkg-config 파일 경로, `--wrap-mode` 정책)이 지원 티켓으로 바뀝니다.

3) Xwayland가 분리된 것은 운영 문서의 소유권을 갈라놓음

xorg-server tarball이 “Xorg/Xvfb/Xephyr 등 non-Xwayland”로 정리되었다는 공지 자체가, 운영팀 문서의 구조를 바꿉니다. “X server 업데이트”라는 한 줄로 끝내기 어려워지고,
- Xorg(로그인 매니저/리커버리 경로)
- Xwayland(Wayland 세션 호환 레이어)

이 둘의 릴리스/패치/백포트 전략이 분리될 가능성이 커집니다. 같은 날 26.1.0이 나왔다는 사실은 오히려 “앞으로는 날짜가 갈라질 수 있다”는 전조로 보는 편이 안전합니다.[^3]

## 기본값 강화 1: byte-swapped client 기본 거부가 만드는 호환성 표면

byte-swapped client(서버와 클라이언트의 endian이 다른 경우)를 기본 거부하는 변화는, 대부분의 조직에서는 아무 일도 일으키지 않습니다. 문제는 “아무 일도 없어서 문서화가 안 되어 있다가, 몇 년에 한 번 특정 고객/특정 장비에서만 터지는” 유형이라는 점입니다.

왜 운영 티켓으로 번지나

- 레거시 장비(특히 특수 목적 장치)에서 X client가 돌아가고, 중앙 서버의 Xorg로 디스플레이를 띄우는 형태가 아직 남아 있을 수 있습니다.
- 조직 내부에서는 이 구성이 “아주 옛날에 누군가 만들고 그냥 굴러가는 것”이어서, 업그레이드 시점까지 소유자가 불명확한 경우가 흔합니다.
- 장애 형태가 미묘합니다. 앱이 죽는 게 아니라 “접속이 안 됨”이고, 네트워크/방화벽/SSH forwarding/권한 문제로 먼저 오인되기 쉽습니다.

이 기본값 거부가 어떤 성격인지(보안 표면 축소, 테스트되지 않은 swapping 경로 제거)는 Fedora의 변경 제안 문서가 배경을 비교적 분명하게 설명합니다. swapping 코드는 공격 표면이 크고 테스트가 부족하다는 이유로 디폴트를 바꾸는 쪽으로 움직였고, 필요하면 설정이나 커맨드라인으로 다시 열 수 있다는 구조입니다.[^4]

재활성화의 운영 포인트

Xorg에서라면 `xorg.conf.d`에 ServerFlags를 추가해서 되돌리는 경로가 문서화되어 있습니다.

```conf
# /etc/X11/xorg.conf.d/20-compat-byteswap.conf
Section "ServerFlags"
    Option "AllowByteSwappedClients" "on"
EndSection
```

이 옵션 이름은 `xorg.conf` man page에도 반영되어 있고, 21.1.26과 26.1.0의 문서 차이에서도 확인됩니다.[^5]

여기서 운영팀이 놓치기 쉬운 포인트는 “Wayland 세션에서의 Xwayland”입니다. Xwayland가 byte-swapped client를 거부하기 시작하면, 이건 Xwayland를 exec하는 쪽(컴포지터, 디스플레이 매니저, 혹은 래퍼 스크립트)이 `+byteswappedclients`를 넘길 수 있어야 합니다. Fedora 변경 제안에서도 이 점(컴포지터별로 옵션 전달 경로가 필요함)이 리스크로 언급됩니다.[^4]

내 판단으로는, 엔터프라이즈 데스크톱 운영에서 이 변화의 실질적 의미는 “대부분 안전해졌지만, 정말 드문 구성을 쓰는 조직은 이제부터가 진짜 비용”입니다. 그리고 그 비용은 기술적 난이도보다 “구성 소유권 찾기”에서 터집니다.

## 기본값 강화 2: font server 연결 기본 비활성의 함정

X font server(xfs) 쪽은 더 함정입니다. 조직에서 “우리는 xfs 안 써요”라고 답하는 순간, 보통은 정말 안 씁니다. 그런데도 이 변화가 티켓으로 번질 수 있는 이유는 다음 두 가지입니다.

1) 구성의 잔재가 남아 있을 수 있음

- 오래된 `FontPath` 설정
- `tcp/fontserver:7100` 같은 경로
- 과거 thin client 환경에서 만들어진 템플릿

이런 것들이 xorg.conf.d 어딘가에 남아 있으면, 그동안은 조용히 동작하거나(혹은 실패해도 큰 문제를 안 만들거나), 담당자 없이 방치되어 왔을 수 있습니다. 26.1.0에서 “기본적으로 font server 연결을 안 한다”로 바뀌면, 그 순간부터는 설정이 갑자기 의미를 갖습니다.

2) 보안팀/감사 관점에서의 충돌

업스트림이 font server 연결을 디폴트로 막는 이유는 “거의 쓰이지 않고, 보안 취약점 소스가 될 수 있다”는 쪽에 가깝습니다. 실제 커밋 로그에서도 “코드가 font server를 사실상 신뢰하고 있고 체크가 적다”는 이유로 기본 비활성화가 들어갑니다.[^6]

즉 운영팀이 “호환성을 위해 다시 켠다”를 선택하면, 그건 단순 기능 토글이 아니라 보안 예외 정책이 됩니다. 조직의 정책 체계가 있는 곳에서는 이 지점이 결재/리뷰 대상으로 올라가고, 그 과정이 지원 지연으로 번지기 쉽습니다.

재활성화의 운영 포인트

`xorg.conf` 문서 변화에서 `FontServerConnections` 옵션이 “Disabled by default”로 들어간 것을 확인할 수 있습니다.[^5]

```conf
# /etc/X11/xorg.conf.d/21-compat-fontserver.conf
Section "ServerFlags"
    Option "FontServerConnections" "on"
EndSection
```

또는 커맨드라인으로 `+fontserverconnections`를 주는 방식이 존재합니다(업스트림 커밋 메시지에서도 이 플래그 언급이 나옵니다).[^6]

내가 여기서 운영 문서에 꼭 남기는 문장은 이겁니다.

- “재활성화는 기능 요구가 아니라 보안 예외다.”

이 한 줄이 없으면, 나중에 동일한 구성이 다른 팀/다른 지역에서 재현될 때, 똑같은 논쟁(호환성 vs 보안)이 반복됩니다.

## Xwayland 26.1.0의 변화가 데스크톱 운영에 닿는 지점

xorg-server 26.1.0만 보면 “이제 Xorg는 서서히 줄어드는 구성요소”처럼 보일 수 있습니다. 하지만 Wayland 디폴트 환경에서 실제로 매일 쓰이는 건 Xwayland입니다. 이번 릴리스에서 LWN이 강조한 변화도 Xwayland 쪽이 섞여 있습니다.[^3]

특히 운영 의존성 관점에서 눈여겨볼 항목은 두 가지였습니다.

1) rootful fullscreen의 기본 해상도 정책 변경

Xwayland rootful은 “Wayland 데스크톱 안에 X 데스크톱을 통째로 한 창으로 띄우는” 형태로 자주 쓰이진 않지만, 테스트/리커버리/원격 지원에서 등장합니다. 이 모드에서 fullscreen 시 해상도가 640x480 기준 스케일업 같은 형태로 잡히던 문제는, 지원 티켓에서 굉장히 자주 “화질이 이상하다”, “전체화면이 왜 이렇냐”로 보고됩니다.

Xwayland 26.1.0 RC 공지에서 rootful fullscreen이 “실제 output 해상도”로 기본값을 잡도록 바뀌는 점이 명시되어 있습니다.[^7]

운영팀 입장에서는 이 변화가 좋은 뉴스이면서도, 동시에 “스크린샷/가이드 문서가 갑자기 안 맞을 수 있다”는 신호입니다. 특히 원격 지원 절차에서 “이 버튼을 누르면 이런 화면이 나온다”류의 문서가 있으면, 640x480 기반 UI 레이아웃 가정이 깨질 여지가 있습니다.

2) system bell이 Wayland 프로토콜로 연결될 수 있음

X11 앱이 `XBell` 같은 경로로 울리는 소리가, Wayland 컴포지터가 제공하는 system-bell 프로토콜로 넘어갈 수 있습니다. RC 공지에서 xdg-system-bell 언급이 들어가 있습니다.[^7]

이게 왜 운영 이슈냐면, 엔터프라이즈 데스크톱에서 소리는 단순 UX가 아니라 정책이 되는 경우가 있기 때문입니다.

- 무음 정책(교육장/콜센터)
- 접근성 정책(알림음 필수)
- 원격 세션에서의 소리 전달 정책

기술적으로는 사소해 보여도, 지원 부서의 표준 운영 절차에서는 의외로 민감하게 걸리는 지점입니다.

## 배포판 업그레이드에서 터지는 유형: ABI, 입력 드라이버, 로그 경로

26.1.0 자체의 변경과 별개로, “메이저 X server 업데이트”는 주변 패키지들과 함께 움직일 때 사고가 납니다. 이건 업스트림 탓이라기보다, Xorg 생태계의 구조적 특성(드라이버 모듈, ABI, 디스플레이 매니저와의 결합) 때문입니다.

1) 입력 드라이버/모듈 ABI 재빌드 타이밍

Xorg 서버가 바뀌면, 입력/비디오 드라이버 모듈이 같은 ABI에 맞춰 재빌드되어야 하는 구간이 생깁니다. 이 과정에서 “미러가 아직 동기화 안 됐다” 같은 이유로, 서버만 올라가고 모듈이 안 올라가면 로그인 화면에서 키보드/마우스가 먹통이 되는 식의 사건이 생깁니다.

26.1.0 직후 Arch 계열 커뮤니티에서 입력이 얼어붙는 사례가 보고된 것도 이런 범주로 읽을 수 있습니다(공식 RCA가 아니라 사용자 보고이므로, 운영 문서에서는 ‘관찰된 패턴’ 정도로만 적는 게 맞습니다).[^8]

2) non-root 로그 경로 변화는 “장애 분석 플레이북”을 깨뜨린다

릴리스 요약들에서 공통으로 언급되는 변화 중 하나가 “non-root 사용자의 로그가 `$XDG_STATE_HOME/xorg`로 이동”입니다.[^2]

이 변화 자체가 나쁘다는 뜻이 아닙니다. 문제는 운영 조직이 이미
- `/var/log/Xorg.0.log` 수집
- `journalctl` 기반 수집
- 디스플레이 매니저 로그와 조인

같은 형태로 장애 분석 플레이북을 만들어 둔 경우가 많고, 거기에 “로그 파일 위치”가 하드코딩되어 있다는 점입니다.

내가 실제로 겪는 티켓 흐름은 대체로 이렇게 됩니다.

- “로그가 없어요” → “로그 수집 에이전트 장애인가요?” → “권한 문제인가요?” → “아, 경로가 바뀌었네”

이건 기술적 난이도와 무관하게, MTTR을 늘리는 방향으로 작동합니다.

3) Xorg-server 패키지 업데이트는 로그인 매니저 장애로 바로 번질 수 있음

KDE Plasma 쪽에서 X11 세션 퇴역이 운영 전략을 어떻게 바꾸는지도 예전에 따로 정리했는데, 내 결론은 “로그인 매니저/greeter 경로가 X11을 타는 한, Xorg는 조직의 장애 도메인에서 빠지지 않는다”였습니다.
- [KDE Plasma 6.8의 X11 세션 퇴역이 바꾸는 데스크톱 운영 전략](https://daewooki.github.io/posts/plasma-68-x11-retirement-ops/)

이 맥락에서 xorg-server 26.1.0 메이저 업데이트는 “유저 세션이 Wayland니까 괜찮다”로 넘길 수 있는 일이 아닙니다. 로그인 단계, 원격 지원 단계, 재현 테스트 단계에서 Xorg/Xvfb가 남아 있으면, 여기서 한 번만 깨져도 운영 이슈가 됩니다.

## 반론과 회의론: “그냥 Wayland로 가면 되지 않나”의 빈틈

이 릴리스를 두고 가장 흔한 반응은 “아직도 Xorg를?”입니다. 부분적으로 맞습니다. 다만 운영 관점에서는 이 반론이 자주 빗나갑니다.

- Wayland로 전환하는 의사결정은 앱 호환성/드라이버/원격 지원/정책 준수까지 얽힌 프로젝트가 되고, 보통 분기 단위가 아니라 연 단위로 움직입니다.
- 그 사이의 현실은 Xwayland가 “호환 레이어”를 넘어 사실상 운영 구성요소가 된 상태입니다. 이번에 Xwayland가 별도 릴리스로 분리되어 26.1.0이 나온 것 자체가, X11 호환 계층이 장기적으로 유지될 가능성이 높다는 신호로 해석할 여지가 있습니다.[^1]

또 다른 회의론은 “어차피 엔터프라이즈는 21.1.x만 백포트해서 쓸 거다”입니다. 이건 조직마다 다릅니다. 다만 26.1.0에서 기본값 하드닝이 들어온 이상, 보안 관점에서 backport 압력도 커질 수 있습니다. byte-swapped client 거부가 공격 표면 축소라는 논리로 정리되어 있고, 실제로 이전에도 advisory 문서에서 swapping 관련 취약점과 디폴트 정책이 언급되어 왔습니다.[^9]

결국 운영팀은 “언젠가 Wayland로 간다”와 “지금 Xorg/Xwayland가 운영 의존성이다”를 동시에 참으로 놓고 움직여야 합니다.

## 앞으로 지켜볼 것: 배포판 반영 타이밍, 분리된 릴리스, 추가 하드닝

내가 26.1.0 이후로 모니터링 대상으로 잡을 포인트는 세 갈래입니다.

1) 배포판이 26.1.0을 어떤 저장소 단계에서 받는지

예를 들어 Arch는 이미 extra 저장소에 26.1.0 패키지가 올라와 있습니다. 이건 “최신을 빨리 받는” 배포판이 어떤 리스크를 먼저 밟는지 보여주는 관측 지점입니다.[^10]

엔터프라이즈 표준 배포판 계열은 보수적으로 움직일 텐데, 문제는 그 보수성이 “변화의 폭을 줄이는 것”이 아니라 “변화를 한 번에 몰아서 맞는 것”이 될 수 있다는 점입니다.

2) xorg-server와 xwayland의 릴리스 리듬이 실제로 갈라지는지

같은 날 26.1.0이 나온 건 시작일 뿐입니다. 운영 문서/테스트 플랜을 설계할 때는 “다음부터는 Xwayland만 먼저 업데이트되는 상황”도 가정해 두는 편이 안전합니다. tarball이 분리되어 있다는 것은, 패치/백포트/보안 업데이트도 분리될 여지가 생겼다는 뜻입니다.[^1]

3) 기본값 하드닝이 계속 진행되는지

- byte-swapped client 디폴트 거부[^4]
- font server 연결 디폴트 비활성[^6]

이 두 축은 “기본값을 더 안전하게”라는 방향성이 분명합니다. 이런 변화는 다음에도 반복될 가능성이 큽니다. 운영팀은 “기본값이 바뀌면 호환성 티켓이 온다”가 아니라, “기본값이 바뀌는 게 정상이고, 예외만 관리한다”로 태도를 바꾸는 게 비용이 덜 듭니다.

## 지금 할 수 있는 일: 영향도 문서화 체크리스트와 재현 가능한 빌드

여기부터는 실제로 내가 조직 내부 위키에 남기는 형태로 정리합니다. 핵심은 “누가 이걸 담당하는지 모르는 구성”을 줄이는 것입니다.

### 1) 영향도 체크리스트(운영 티켓 예방용)

1. Xorg가 직접 실행되는 경로가 있는가
   - 디스플레이 매니저(greeter)
   - 리커버리 모드/세이프 모드
   - 원격 지원 도구가 Xvfb/Xephyr를 쓰는지

2. Xwayland 실행 옵션을 통제할 수 있는가
   - 컴포지터가 Xwayland 옵션을 전달하는 설정 경로를 제공하는지(조직 표준 컴포지터 기준)
   - `+byteswappedclients` 같은 예외 옵션이 필요한 조직이 있는지(거의 없겠지만, “없다”를 문서로 남기는 게 중요)

3. 로그 수집 에이전트가 Xorg 로그 경로를 하드코딩하는가
   - `$XDG_STATE_HOME/xorg` 경로 변화에 대응하는지[^2]

4. xorg.conf.d에 레거시 FontPath / font server 흔적이 있는가
   - 발견되면 “왜 남아 있는지”를 먼저 설명할 수 있어야 함
   - 필요하면 `FontServerConnections` 예외를 정책으로 등록[^5]

### 2) meson-only 전환을 “실제로” 확인하는 빌드 레시피

아래는 **소스 tarball 기반으로 xorg-server 26.1.0을 빌드하고, 최소 동작 확인(Xvfb 기동)**까지 하는 예시입니다. 목적은 개발용이 아니라 “패키징/CI에서 바뀔 지점”을 눈으로 확인하는 것입니다.

- 전제
  - 컨테이너 런타임: podman 또는 docker
  - 빌드 툴: meson, ninja
  - 확인 도구: Xvfb, xdpyinfo

#### Containerfile

배포판마다 패키지 이름이 달라서, 이 예시는 Debian 계열 기준으로 적었습니다. 조직에서 RPM 계열을 쓰면 패키지 이름만 대응시키면 됩니다.

```Dockerfile
FROM debian:stable

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates curl xz-utils \
    build-essential pkg-config \
    meson ninja-build \
    python3 \
    libpixman-1-dev libxfont2-dev libfreetype6-dev \
    libx11-dev libxext-dev libxau-dev libxdmcp-dev libxcb1-dev \
    libxshmfence-dev libxkbfile-dev libxkbcommon-dev \
    libepoxy-dev libdrm-dev \
    libpciaccess-dev \
    x11-utils \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /work
```

여기서 중요한 포인트는 두 가지입니다.

- `meson`/`ninja`가 필수라는 것(autotools 경로가 제거됨)[^2]
- `libpciaccess`는 업스트림에서 특정 수정이 0.19+를 전제로 한다는 언급이 있었던 만큼, 조직의 기준 이미지에서 버전이 너무 낮으면(혹은 -dev 패키지가 없으면) 릴리스 업그레이드가 막힐 수 있다는 것(이건 실제 배포판/조직별로 확인이 필요합니다).[^11]

#### 빌드 및 최소 실행 확인 스크립트

```bash
#!/usr/bin/env bash
set -euo pipefail

XORG_VER=26.1.0
BASE_URL="https://xorg.freedesktop.org/releases/individual/xserver"

curl -fsSLO "${BASE_URL}/xorg-server-${XORG_VER}.tar.xz"

tar -xf "xorg-server-${XORG_VER}.tar.xz"
cd "xorg-server-${XORG_VER}"

meson setup build \
  --prefix=/usr/local \
  -Ddefault_library=shared

meson compile -C build
meson install -C build

# 최소 동작 확인: Xvfb 기동 + xdpyinfo
/usr/local/bin/Xvfb :99 -screen 0 1280x720x24 &
XVFB_PID=$!

sleep 1
DISPLAY=:99 xdpyinfo | sed -n '1,25p'

kill "$XVFB_PID"
wait "$XVFB_PID" 2>/dev/null || true
```

예상 출력(환경에 따라 다르지만, 최소한 다음을 확인합니다)

- `xdpyinfo`가 서버에 연결된다
- vendor / version 정보에 빌드한 X server가 뜬다

이 정도까지만 통과해도, “meson-only로 빌드가 성립하는지”, “런타임 링크에서 바로 깨지는지”는 빠르게 걸러집니다.

### 3) 호환성 예외는 ‘기술 설정’이 아니라 ‘운영 정책’으로 등록

내 기준으로는 아래 두 항목은 무조건 예외 정책으로 분류합니다.

- byte-swapped client 허용 (`AllowByteSwappedClients` / `+byteswappedclients`)[^4]
- font server 연결 허용 (`FontServerConnections` / `+fontserverconnections`)[^6]

예외를 켜야 하는 조직이 있다면 “어떤 서비스/어떤 고객/어떤 장비 때문에 켰는지”를 문서로 남기고, 그 문서가 없으면 기본값을 유지하는 쪽이 비용이 덜 듭니다.

이 릴리스는 기능적으로는 큰 사건이 아닐 수 있지만, 운영 관점에서는 Xorg/Xwayland가 앞으로도 한동안 배포판/엔터프라이즈 데스크톱의 실패 모드에 남아 있을 거라는 점을 재확인시킨 사건입니다.

## 참고 자료

- [X.Org 릴리스 아카이브: xserver 디렉터리](https://xorg.freedesktop.org/releases/individual/xserver/)
- [LWN 요약: X.Org Xservers 26.1.0 released](https://lwn.net/Articles/1114733/)
- [xorg-server 26.1.0 공지(메일 아카이브 미러)](https://yavchn.com/story/hn/50925118)
- [xwayland 26.1.0 RC1 공지(메일 아카이브 미러)](https://www.mail-archive.com/xorg-announce%40lists.x.org/msg01949.html)
- [Fedora 변경 제안: X Server Prohibits Byte-swapped Clients](https://fedoraproject.org/wiki/Changes/XServerProhibitsByteSwappedClients)
- [xorg.conf man page diff: 21.1.26 vs 26.1.0](https://fossies.org/diffs/xorg-server/21.1.26_vs_26.1.0/hw/xfree86/man/xorg.conf.man-diff.html)
- [업스트림 커밋 미러: Disable font server connections by default](https://repo.or.cz/xserver.mirror.git/commit/7770acd00923575c3ad2b964fd47324d487ae1ba)
- [Arch 패키지 정보: xorg-server 26.1.0-4](https://archlinux.org/packages/extra/x86_64/xorg-server/)
- [systemd Rust 옵션 이후의 빌드 계약 글](https://daewooki.github.io/posts/systemd-rust-auto-build-contract/)
- [KDE Plasma 6.8의 X11 세션 퇴역 글](https://daewooki.github.io/posts/plasma-68-x11-retirement-ops/)

[^1]: <https://xorg.freedesktop.org/releases/individual/xserver/>
[^2]: <https://www.phoronix.com/news/X.Org-Server-26.1>
[^3]: <https://prodcs.lwn.net/Articles/1114733/>
[^4]: <https://fedoraproject.org/wiki/Changes/XServerProhibitsByteSwappedClients>
[^5]: <https://fossies.org/diffs/xorg-server/21.1.26_vs_26.1.0/hw/xfree86/man/xorg.conf.man-diff.html>
[^6]: <https://repo.or.cz/xserver.mirror.git/commit/7770acd00923575c3ad2b964fd47324d487ae1ba>
[^7]: <https://www.mail-archive.com/xorg-announce%40lists.x.org/msg01949.html>
[^8]: <https://www.reddit.com/r/arch/comments/1ynn9ab/random_update_broke_my_inputs/>
[^9]: <https://www.mail-archive.com/xorg-announce%40lists.x.org/msg01706.html>
[^10]: <https://archlinux.org/packages/extra/x86_64/xorg-server/>
[^11]: <https://www.altusintel.com/public-yyr690/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
