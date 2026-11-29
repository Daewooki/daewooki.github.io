---
title: "NVIDIA Studio Driver 621.40에서 드라이버 롤아웃 링이 운영 필수인 이유"
description: "GPU 드라이버를 개발자 PC 업데이트가 아니라 프로덕션 런타임으로 취급할 때 필요한 롤백·핫픽스 전환·검증 매트릭스 운영법."
date: 2026-11-29 12:23:07 +0900
categories: ["Hardware", "NVIDIA Driver"]
tags: ["nvidia", "gpu-driver", "rollout-rings", "windows", "operations"]
render_with_liquid: false
---

## 621.40이 보여준 패턴: 핫픽스가 먼저 오고, WHQL이 뒤따라오는 구조

2026년 11월 24일 전후로 NVIDIA Studio Driver 621.40(WHQL)이 다운로드 페이지에 게시됐고, 같은 타이밍에 릴리스 노트 PDF도 공개됐습니다. 릴리스 노트의 문서 헤더에는 날짜가 명시돼 있습니다(“November 24, 2026”). [NVIDIA RTX / Quadro Release Notes (v621.40)](https://us.download.nvidia.com/Windows/Quadro_Certified/621.40/621.40-win10-win11-nvidia-rtx-quadro-release-notes.pdf)

이 릴리스 노트에서 “Fixed Issues”로 강조되는 항목은 단순합니다. `nvlog.nvlgstg` 파일에 대한 과도한 백그라운드 쓰기(excessive writes) 이슈가 수정됐다고 적혀 있습니다. [NVIDIA RTX / Quadro Release Notes (v621.40)](https://us.download.nvidia.com/Windows/Quadro_Certified/621.40/621.40-win10-win11-nvidia-rtx-quadro-release-notes.pdf)

중요한 지점은 “정식(WHQL) 릴리스가 올라오기 전”에, 같은 이슈를 겨냥한 Hotfix 드라이버가 먼저 배포되는 흐름이 반복된다는 점입니다. NVIDIA Customer Care에 올라온 621.35 Hotfix 문서는 업데이트 시각이 2026-11-24로 찍혀 있고, Hotfix가 다루는 항목도 동일하게 `nvlog.nvlgstg` 과도 쓰기 문제 하나를 명시합니다. [GeForce Hotfix Display Driver version 621.35](https://nvidia.custhelp.com/app/answers/detail/a_id/5940/)

Hotfix 문서가 직접 밝히는 성격도 운영 관점에서 핵심입니다. Hotfix는 “beta, optional, as-is”이며 “abbreviated QA”를 거쳤고, 가장 안전한 선택은 다음 WHQL certified driver를 기다리는 것이라고 못 박습니다. [GeForce Hotfix Display Driver version 621.35](https://nvidia.custhelp.com/app/answers/detail/a_id/5940/)

즉, 팀이 체감하는 현실은 이런 형태가 됩니다.

- P0/P1급 운영 이슈(예: 스토리지 write amplification처럼 시스템 레벨로 번지는 문제)가 발생
- 벤더가 우선 Hotfix로 급히 막음(단, QA는 축약)
- 며칠~수 주 뒤에 WHQL 정식 릴리스로 같은 수정이 “공식화”됨

이때 GPU 드라이버를 “개발자 PC 업데이트”로 취급하면, 의사결정이 개인의 체감(“내 PC는 괜찮다”)으로 흐르고, 반대로 “프로덕션 런타임”으로 취급하면, 롤아웃과 롤백이 Fleet 운영 문제로 바뀝니다.

내가 이 주제를 지금 정리하는 이유도 여기 있습니다. 이슈 자체보다 더 위험한 건, Hotfix/정식 릴리스가 반복될 때 팀이 매번 임기응변으로 움직이게 되는 구조입니다.

## 드라이버는 운영 런타임이다: 커널 모드 코드, 서명, 그리고 실패 반경

Windows에서 GPU 드라이버는 단순 라이브러리 업데이트가 아닙니다. 커널 모드 구성요소가 포함되는 “드라이버 패키지”이고, 서명/배포/설치 정책의 영향을 받습니다.

WHQL(정확히는 Microsoft의 Hardware Certification Program을 통한 release signature) 관점에서 보면, WHQL 서명은 HLK 테스트를 통과한 드라이버 패키지를 Microsoft가 서명해 주는 프로세스입니다. [WHQL Release Signature](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/whql-release-signature)

서명 카테고리/설치 동작도 운영 실무와 직결됩니다. Windows는 “Microsoft Windows signing authority에 의해 서명된 드라이버(WHQL 등)”를 신뢰 범주로 취급합니다. [Signature Categories and Driver Installation](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/signature-categories-and-driver-installation)

이걸 GPU 드라이버에 대입하면 결론이 단순해집니다.

- GPU 드라이버는 **커널 신뢰 경계** 안으로 들어오는 업데이트입니다.
- 실패하면 앱 하나가 죽는 게 아니라 시스템 전체의 안정성이 흔들립니다.
- 특히 그래픽/컴퓨팅이 “메인 업무 경로”에 붙어 있는 팀(게임, 영상/3D, CUDA 기반 개발, LLM 프로토타이핑)은 드라이버가 곧 런타임입니다.

GPU 쪽 장애 양상도 앱 레벨 예외로 끝나지 않습니다. Windows의 WDDM에는 TDR(Timeout Detection and Recovery) 메커니즘이 있고, GPU가 응답하지 않으면 OS가 리셋을 시도하며 앱은 Direct3D device를 재생성해야 한다고 명시합니다. [WDDM Support for Timeout Detection and Recovery (TDR)](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/timeout-detection-and-recovery)

TDR은 “복구”를 제공하지만, 운영 현장에서 체감은 다릅니다.

- 영상 인코딩 파이프라인이면 프레임 드랍/인코딩 실패로 이어집니다.
- 게임/실시간 렌더링이면 순간 프리즈나 크래시가 됩니다.
- CUDA 작업이면 커널 실패/컨텍스트 리셋으로 태스크가 날아갑니다.
- 최악의 경우 “드라이버 업데이트가 촉발한” 이상 동작이 스토리지/전력/발열 같은 하드웨어 운영 문제로 번집니다.

621.35/621.40의 `nvlog.nvlgstg` 이슈가 주목받은 이유도, 문제가 “성능”이 아니라 “백그라운드 쓰기”였기 때문입니다. NVIDIA도 Hotfix와 정식 릴리스 노트에서 같은 문장으로 이슈를 적어 두었습니다. [GeForce Hotfix Display Driver version 621.35](https://nvidia.custhelp.com/app/answers/detail/a_id/5940/) / [NVIDIA RTX / Quadro Release Notes (v621.40)](https://us.download.nvidia.com/Windows/Quadro_Certified/621.40/621.40-win10-win11-nvidia-rtx-quadro-release-notes.pdf)

이 지점부터 드라이버 업데이트는 개인 설정이 아니라 Fleet change가 됩니다.

## Hotfix와 WHQL 사이의 현실: QA 수준이 다르고, 배포 수명도 다르다

Hotfix 문서에 운영 정책에 바로 써먹을 수 있는 문장이 있습니다.

- Hotfix는 “이전 릴리스와 거의 같고 소수의 targeted fix만 추가”
- “abbreviated QA”
- “beta, optional and provided as-is”
- “다음 official driver release에 포함될 것이며, 그 시점에 Hotfix는 내려간다”
- “가장 안전한 옵션은 다음 WHQL certified driver를 기다리는 것”

이게 의미하는 바는 명확합니다.

1) Hotfix는 배포 수명이 짧습니다. 조직 표준으로 오래 고정하기 어렵습니다.

2) Hotfix는 리스크가 낮을 것 같지만(변경 폭이 작아서), QA가 축약되어 있습니다. “변경 폭이 작다”와 “안전하다”는 동의어가 아닙니다.

3) WHQL은 “버그가 없다”는 보증이 아닙니다. 다만, Windows 인증 프로세스/서명/배포 체인에서의 안정성 신호로 활용할 수 있습니다. [WHQL Release Signature](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/whql-release-signature)

운영 관점에서 **hotfix**와 **WHQL**을 구분하는 가장 실용적인 기준은 “기술적 우열”이 아니라 “변경 관리 비용”입니다.

- Hotfix: 빠르게 막을 수 있으나 표준화 비용이 큼(짧은 수명, 축약 QA, 내부 재검증 부담)
- WHQL: 늦을 수 있으나 표준화 비용이 상대적으로 낮음(조직 표준/이미지에 넣기 쉬움)

621.35 → 621.40 흐름은 이 구도를 교과서처럼 보여줍니다. Hotfix 621.35는 `nvlog.nvlgstg` 쓰기 문제를 겨냥했고, 621.40 릴리스 노트의 fixed issue도 같은 이슈 하나를 적어 둡니다. [GeForce Hotfix Display Driver version 621.35](https://nvidia.custhelp.com/app/answers/detail/a_id/5940/) / [NVIDIA RTX / Quadro Release Notes (v621.40)](https://us.download.nvidia.com/Windows/Quadro_Certified/621.40/621.40-win10-win11-nvidia-rtx-quadro-release-notes.pdf)

## 왜 ‘플릿 롤아웃 링’이 필요한가: 드라이버는 한번에 올리면 안 된다

Microsoft는 Windows 업데이트 배포에서 ring 기반 배포가 잘 작동한다고 명시하고, deployment rings를 “초기 pilot 후 점진적 확산”을 위한 장치로 정의합니다. [Create a deployment plan](https://learn.microsoft.com/en-us/windows/deployment/update/create-deployment-plan) / [Windows client updates, channels, and tools](https://learn.microsoft.com/windows/deployment/update/waas-quick-start)

Intune 문서도 update rings를 “test/pilot/production 같은 단계적 배포”로 설명합니다. [Manage Windows Update Ring Policies - Microsoft Intune](https://learn.microsoft.com/en-us/intune/intune-service/protect/windows-10-update-rings)

GPU 드라이버는 OS 업데이트보다 더 ring이 필요해지는 경우가 많습니다.

- OS 업데이트는 조직에서 어느 정도 표준 프로세스가 있지만, GPU 드라이버는 개발자 개인이 올리거나, NVIDIA App/GeForce Experience가 알아서 올리거나, 팀마다 제각각인 경우가 흔합니다.
- GPU 드라이버는 업무 소프트웨어 스택(3D DCC, NLE, 게임 엔진, CUDA, Vulkan, DirectX)과 직접 결합됩니다.
- 벤더가 Hotfix를 통해 빠르게 수정하는 대신, QA를 축약한 “선택지”를 던지는 순간이 생깁니다.

이 상황에서 링이 없으면 선택지는 둘 중 하나로 고정됩니다.

- 전원 업데이트: 빨리 고치지만, Fleet 전체가 실험장이 됨
- 전원 동결: 안전해 보이지만, 이미 발생한 이슈를 못 막고, 다음 이슈 때도 동일한 혼란 반복

링은 이 양극단을 깨기 위한 운영 장치입니다.

## GPU 드라이버에 맞춘 4-링 모델: Canary/Pilot/Production/Frozen

내가 권하는 기본 형태는 4개 링입니다. 이름은 조직마다 달라도 되지만, “역할”이 분리돼야 합니다.

### Ring 0: Canary (변경 감지)

- 구성: GPU 의존도가 높은 파워유저 중에서도, 장애 대응/로그 수집이 가능한 사람 + QA 머신 + 자동화 테스트 러너
- 목표: 드라이버가 배포되면 가장 먼저 설치해 “새로운 실패 모드”를 발견
- 원칙: 문제가 나면 사람을 갈아 넣어 해결하는 곳이 아니라, 문제를 정의하고 재현 절차를 남기는 곳

Hotfix는 원칙적으로 Ring 0에만 먼저 들어갑니다. Hotfix는 NVIDIA가 beta/optional/as-is라고 규정한 대상이기 때문입니다. [GeForce Hotfix Display Driver version 621.35](https://nvidia.custhelp.com/app/answers/detail/a_id/5940/)

### Ring 1: Pilot (업무 흐름 검증)

- 구성: 팀의 핵심 업무 흐름을 대표하는 소수(예: 영상 인코딩 담당, Unreal/Unity 빌드 담당, CUDA 개발 담당)
- 목표: Canary에서 발견하지 못한 “현업 워크로드 특이 케이스” 검증
- 기준: 실패하면 조직 생산성이 직접 떨어지는 워크플로우를 여기에서 반드시 통과시켜야 함

### Ring 2: Production (Fleet 표준)

- 구성: 나머지 전사/전팀
- 목표: 표준 버전 고정 + 예측 가능한 변경
- 원칙: Ring 2는 실험 링이 아닙니다. Ring 2에 들어가는 드라이버는 “이미 정책/절차/롤백 플랜이 준비된 상태”여야 합니다.

### Ring 3: Frozen (장기 고정 / 외부 의존)

- 구성: 특정 장비/툴체인/고객사 요구로 인해 고정이 필요한 워크스테이션, 전시/촬영/방송/행사 장비처럼 다운타임이 치명적인 머신
- 목표: 기능 최신화가 아니라 안정성 유지
- 원칙: Frozen 링은 “기술적 뒤처짐”이 아니라 “운영 계약”입니다.

이 구조는 내가 커널 stable 롤아웃을 다루면서 정리했던 ‘롤아웃 계약’ 사고방식과 동일한 결입니다. 작은 패치가 운영에서는 큰 리스크로 바뀐다는 점만 같고, 대상이 Linux kernel에서 GPU driver로 바뀌었을 뿐입니다.

- [Linux stable 커널 롤아웃 체크리스트: 7.2.4](https://daewooki.github.io/posts/linux-stable-kernel-rollout-checklist-724/)
- [Linux stable 브랜치 EOL과 커널 롤아웃 계약](https://daewooki.github.io/posts/post-ga-stable-kernel-rollout/)

## 롤백 기준을 문서화하는 방법: “이상 징후”가 아니라 “중단 조건”

드라이버 롤백은 기술적으로는 쉬워 보이는데(이전 버전 설치하면 끝), 운영 프로세스로 들어오면 갑자기 어려워집니다. 이유는 간단합니다.

- 무엇을 근거로 “업데이트 중단”을 선언할지 정해져 있지 않은 경우가 많습니다.
- 누구의 재현에서 롤백을 결정할지 합의가 없습니다.
- 어떤 증상이 드라이버 탓인지, OS/앱/펌웨어 탓인지 즉시 분리하기 어렵습니다.

그래서 롤백 기준은 “증상 리스트”가 아니라 “중단 조건(Stop-the-line)”으로 써야 합니다. 아래는 GPU 드라이버에 맞춘 형태입니다.

### 1) 스토리지 write amplification 계열

621.35/621.40에서 실제로 다뤄진 `nvlog.nvlgstg` 과도 쓰기 문제는 이 카테고리에 들어갑니다. Hotfix 문서와 릴리스 노트가 동일한 이슈를 적습니다. [GeForce Hotfix Display Driver version 621.35](https://nvidia.custhelp.com/app/answers/detail/a_id/5940/) / [NVIDIA RTX / Quadro Release Notes (v621.40)](https://us.download.nvidia.com/Windows/Quadro_Certified/621.40/621.40-win10-win11-nvidia-rtx-quadro-release-notes.pdf)

- 중단 조건 예시
  - idle 상태(사용자 입력 없음, GPU util 낮음)에서도 NV 관련 프로세스가 지속적으로 디스크 쓰기를 발생
  - 일정 시간(예: 30분) 동안 write bytes가 임계치를 초과
  - 다수(예: Ring 0의 2대 이상, 또는 Ring 1의 1대 이상)에서 재현

여기서 핵심은 “SSD 수명” 같은 하드웨어 논쟁을 붙이지 않는 것입니다. 운영은 논문이 아니라 의사결정입니다. 관측 가능한 지표(프로세스 I/O 카운터, 파일 mtime, 로그 파일 size delta)로 중단을 선언해야 합니다.

### 2) TDR/그래픽 스택 리셋 계열

Windows는 GPU timeout이 나면 TDR로 복구를 시도하고, 앱은 D3D device를 재생성해야 한다고 명시합니다. [WDDM Support for Timeout Detection and Recovery (TDR)](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/timeout-detection-and-recovery)

- 중단 조건 예시
  - 특정 워크로드(예: 렌더/게임/인코딩)에서 TDR 이벤트가 급증
  - 업무 앱이 “자동 복구”에 실패해 반복 크래시
  - 모니터 연결/해상도 변경/멀티 모니터 등 주변부 동작에서 재현성 있는 화면 깜빡임/신호 끊김

### 3) 성능 회귀 계열

성능 회귀는 가장 다루기 까다롭습니다. “몇 % 느려졌다”가 바로 Fleet 롤백으로 연결되면, 드라이버 업데이트는 영원히 못 합니다.

- 중단 조건 예시
  - 동일 환경/동일 프로젝트/동일 입력에서 p95 렌더 타임이 기준선 대비 X% 이상 악화(예: 10% 이상)
  - 빌드/테스트/인코딩 파이프라인의 wall-clock이 SLA를 위반
  - 특정 GPU 모델군에서만 반복(하드웨어 세그먼트 단위 중단)

### 4) 설치/업데이트 실패 계열

드라이버는 “업데이트가 실패해도 PC가 켜진다”로 끝나지 않습니다. Display driver 설치 실패가 곧 개발자 경험 붕괴로 이어집니다.

- 중단 조건 예시
  - silent install의 exit code가 비정상(재현)
  - NVIDIA Control Panel/NVIDIA App 구성요소가 조직 표준에서 요구되는데 설치가 깨짐

드라이버 설치 자동화 자체는 NVIDIA도 문서로 제공합니다. Windows에서 `setup.exe -s` 형태의 silent install을 안내하는 KB가 있고, `-n` 같은 옵션도 문서화돼 있습니다. [How can I perform a silent install of the GPU driver?](https://nvidia.custhelp.com/app/answers/detail/a_id/2985/kw/installing%20linux) / [NVIDIA Driver Installation Guide (Windows)](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/latest/windows.html)

## Hotfix→WHQL 전환 시점: “기술적으로 더 좋은 드라이버”가 아니라 “운영 비용이 낮은 시점”

Hotfix를 Ring 2(Production)에 넣는 순간, 조직은 벤더가 스스로 “beta, optional, as-is”라고 규정한 아티팩트를 표준으로 채택하게 됩니다. 이 자체가 위험이라기보다, 이후에 따라오는 운영 비용이 큽니다.

- 표준 이미지/골든 이미지 갱신
- 헬프데스크 대응 스크립트 갱신
- 신규 입사자 온보딩 문서 변경
- 문제 발생 시 “왜 beta를 깔았냐”는 설명 비용

그래서 전환 시점을 이렇게 잡는 편이 현실적입니다.

### 원칙 1: Hotfix는 Ring 0, 많아도 Ring 1까지만

Hotfix의 존재 이유는 “다음 정식 릴리스까지 기다리기 힘든 이슈를 빠르게 완화”입니다. NVIDIA도 Hotfix 설명에서 다음 WHQL에 포함될 것이며 Hotfix는 내려간다고 적습니다. [GeForce Hotfix Display Driver version 621.35](https://nvidia.custhelp.com/app/answers/detail/a_id/5940/)

즉, Hotfix를 Fleet 표준으로 만들면 표준이 사라집니다.

### 원칙 2: WHQL로 ‘공식화’되는 순간에 Ring 2를 움직인다

621.40은 릴리스 노트에서 fixed issue로 `nvlog.nvlgstg` 문제를 적고, “no open issues to highlight”라고 적습니다. [NVIDIA RTX / Quadro Release Notes (v621.40)](https://us.download.nvidia.com/Windows/Quadro_Certified/621.40/621.40-win10-win11-nvidia-rtx-quadro-release-notes.pdf)

이 시점이 운영적으로 의미 있는 이유는 다음입니다.

- Hotfix에서 정식 릴리스로 동일 수정이 포함되며, 벤더의 배포 체인이 “정식”으로 바뀜
- 팀 내부 문서에서 “이 버전이 표준”이라고 적을 명분이 생김

### 원칙 3: 예외는 “운영 손실이 Hotfix 리스크를 초과”할 때만

예외를 허용하려면 예외 조건을 문서로 만들어야 합니다.

- Ring 2에서 이미 발생한 장애의 완화가 Hotfix에만 존재
- 장애 비용이 시간당 얼마인지 계산 가능
- Hotfix를 Ring 2에 넣는 대신, rollout speed를 강하게 제한(예: 1일 최대 N대)

## 검증 매트릭스: 앱/게임/툴체인별이 아니라 ‘실패 모드’ 중심으로 재구성

대부분의 팀이 검증 매트릭스를 만들면 “앱 리스트”로 시작합니다.

- Unreal, Unity
- Blender, Maya
- DaVinci, Premiere
- PyTorch, TensorFlow
- OBS
- 주요 게임 5개

이 방식은 초반에 그럴듯해 보이지만, 드라이버 회귀의 실체를 잘 못 잡습니다. 드라이버는 앱 이름이 아니라 API 경로/코덱 경로/메모리 경로에서 실패하는 경우가 많습니다.

621.40 릴리스 노트에서도 “지원 API”를 명시합니다(OpenCL 3.0, OpenGL 4.6, Vulkan 1.4, DirectX 11/12, CUDA 13.5). [NVIDIA RTX / Quadro Release Notes (v621.40)](https://us.download.nvidia.com/Windows/Quadro_Certified/621.40/621.40-win10-win11-nvidia-rtx-quadro-release-notes.pdf)

그래서 매트릭스를 다음처럼 “실패 모드” 기반으로 다시 자르는 편이 낫습니다.

### 분류 축 1: 그래픽 경로

- DirectX 12: UE/게임/툴 뷰포트에서 흔한 경로
- Vulkan: 일부 엔진/툴/에뮬/프로툴
- OpenGL: 구형 툴/특정 DCC 플러그인

### 분류 축 2: 비디오 경로

- NVENC 인코딩(실시간 스트리밍, 프록시 생성, 트랜스코딩)
- 디코딩(특히 MJPEG, AV1 같은 포맷은 릴리스 노트에서 효율/압축 개선을 언급) [NVIDIA RTX / Quadro Release Notes (v621.40)](https://us.download.nvidia.com/Windows/Quadro_Certified/621.40/621.40-win10-win11-nvidia-rtx-quadro-release-notes.pdf)

### 분류 축 3: 컴퓨트 경로

- CUDA: 드라이버-런타임-툴체인 삼각관계
- WDDM vs 다른 모드(엔터프라이즈/데이터센터 구성에서는 더 복잡해짐)

### 분류 축 4: 시스템 운영 경로

- idle I/O(621.35/621.40 케이스처럼)
- sleep/hibernate/멀티 모니터
- RDP/원격 접속/가상화(조직마다 중요도가 다름)

이 축으로 매트릭스를 만들면 장점이 있습니다.

- “앱이 늘어나도” 매트릭스가 폭발하지 않습니다. 앱은 어느 분류에 속하는지만 추가하면 됩니다.
- 실패를 재현할 때, 원인이 “DirectX12 경로인지”, “NVENC 경로인지” 분류가 빨라집니다.
- 링 간 승격 조건이 명확해집니다(각 실패 모드의 스모크 테스트 통과).

아래는 Ring 운영을 염두에 둔 샘플 매트릭스입니다.

| 실패 모드 | Ring 0 (Canary) | Ring 1 (Pilot) | Ring 2 (Production) | 관측/판정 기준 |
|---|---:|---:|---:|---|
| idle 디스크 쓰기(NV 관련 프로세스) | 필수 | 필수 | 차단 조건 | 30분 관측, write bytes delta 임계치 초과 시 중단 |
| TDR 발생 | 필수 | 필수 | 필수 | 작업 2시간 중 TDR 0건(업무 워크로드 기준) |
| NVENC 인코딩 안정성 | 필수 | 선택(해당자) | 선택(해당자) | 1시간 인코딩 무중단, 출력 무결성 샘플링 |
| DX12 뷰포트/게임 엔진 | 필수 | 필수(대표 프로젝트) | 선택 | 대표 프로젝트 씬/맵 로딩-플레이-빌드 |
| CUDA 툴체인 | 필수 | 필수(모델/빌드) | 선택 | 드라이버 버전/런타임 호환 + 대표 워크로드 |

## 운영 자동화 예제: 버전 수집, I/O 감시, 설치, 롤백

아래 코드는 “운영 팀이 실제로 들고 다닐 수 있는 형태”를 목표로 구성했습니다. 장난감 예제를 피하려면, 최소한 다음을 해야 합니다.

- 어떤 드라이버가 깔렸는지(버전/디바이스) 수집
- 문제가 되는 증상(여기서는 NV 프로세스의 디스크 쓰기)을 수치로 수집
- 설치를 silent로 수행
- 롤백을 Windows driver store 기반으로 수행

### 사전 조건

- Windows 10/11
- PowerShell 7 권장(Windows PowerShell 5.1에서도 대부분 동작)
- 관리자 권한
- 드라이버 설치 파일은 사내 파일 서버(예: `\\fileserver\drivers\nvidia\621.40\`)에 미리 적재

silent install 스위치는 NVIDIA 문서에 근거합니다.

- `setup.exe -s` 형태의 silent install: [How can I perform a silent install of the GPU driver?](https://nvidia.custhelp.com/app/answers/detail/a_id/2985/kw/installing%20linux)
- `setup.exe -s -n ...` 형태의 옵션(Windows 드라이버 설치 가이드): [NVIDIA Driver Installation Guide (Windows)](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/latest/windows.html)

드라이버 제거/롤백은 pnputil 기반이 안전합니다. Microsoft는 driver store에서 패키지를 제거할 때 `pnputil /delete-driver <Published Name> /uninstall`를 안내합니다. [Using Device Manager to Uninstall Devices and Driver Packages](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/using-device-manager-to-uninstall-devices-and-driver-packages) / [PnPUtil Command Syntax](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax)

### 1) 현재 GPU/드라이버 상태 수집 (inventory)

`collect-gpu-inventory.ps1`

```powershell
#requires -RunAsAdministrator
Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

$timestamp = Get-Date -Format "yyyy-MM-dd_HH-mm-ss"
$outDir = Join-Path $env:ProgramData "GpuDriverOps\inventory\$timestamp"
New-Item -ItemType Directory -Force -Path $outDir | Out-Null

# 1) WMI 기반 드라이버 정보
$video = Get-CimInstance Win32_VideoController |
  Select-Object Name, PNPDeviceID, DriverVersion, DriverDate, AdapterRAM

$video | ConvertTo-Json -Depth 5 | Out-File (Join-Path $outDir "win32_videocontroller.json") -Encoding utf8

# 2) NVIDIA SMI가 있으면 추가 정보 수집(드라이버 설치 환경에 따라 없을 수도 있음)
$smi = Join-Path $env:ProgramFiles "NVIDIA Corporation\NVSMI\nvidia-smi.exe"
if (Test-Path $smi) {
  & $smi --query-gpu=name,driver_version,pci.bus_id --format=csv,noheader | Out-File (Join-Path $outDir "nvidia-smi.csv") -Encoding utf8
}

# 3) dxdiag 수집(그래픽 스택 문제 재현 시 아주 자주 필요)
$dxdiagOut = Join-Path $outDir "dxdiag.txt"
Start-Process -FilePath "dxdiag.exe" -ArgumentList "/t `"$dxdiagOut`"" -Wait

Write-Host "Inventory saved to: $outDir"
```

실행:

```powershell
pwsh -File .\collect-gpu-inventory.ps1
```

예상 출력:

- `C:\ProgramData\GpuDriverOps\inventory\2026-11-29_...\win32_videocontroller.json`
- (환경에 따라) `nvidia-smi.csv`
- `dxdiag.txt`

이 단계 산출물은 “링 승격”과 “롤백” 모두에서 근거가 됩니다. 누가 어떤 GPU/드라이버 조합에서 문제를 봤는지 남지 않으면, 운영은 감정싸움으로 끝납니다.

### 2) NV 프로세스 디스크 쓰기 감시 (621.35/621.40 이슈 대응용)

`monitor-nv-container-io.ps1`

```powershell
Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

param(
  [int]$Seconds = 1800,
  [int]$Interval = 5,
  [string]$CsvPath = ""
)

if ([string]::IsNullOrWhiteSpace($CsvPath)) {
  $ts = Get-Date -Format "yyyy-MM-dd_HH-mm-ss"
  $CsvPath = Join-Path $env:ProgramData "GpuDriverOps\telemetry\nv-io-$ts.csv"
}

New-Item -ItemType Directory -Force -Path (Split-Path $CsvPath -Parent) | Out-Null

"timestamp,process,ioWriteBytes" | Out-File $CsvPath -Encoding utf8

$end = (Get-Date).AddSeconds($Seconds)
while ((Get-Date) -lt $end) {
  $now = Get-Date -Format o

  $procs = Get-Process -ErrorAction SilentlyContinue |
    Where-Object { $_.ProcessName -in @('NVDisplay.Container','NVIDIA Share','NVIDIA Web Helper') }

  foreach ($p in $procs) {
    "$now,$($p.ProcessName),$($p.IOWriteBytes)" | Out-File $CsvPath -Append -Encoding utf8
  }

  Start-Sleep -Seconds $Interval
}

Write-Host "Saved: $CsvPath"
```

실행(30분 관측):

```powershell
pwsh -File .\monitor-nv-container-io.ps1 -Seconds 1800 -Interval 5
```

판정은 CSV에서 `IOWriteBytes`의 증가량을 보면 됩니다. 여기서 중요한 운영 포인트는 “어느 정도면 과도한가”를 조직이 정해 둬야 한다는 점입니다. NVIDIA는 이 문제가 “excessive writes”라고만 표현하고, 수치 기준은 제공하지 않습니다. [GeForce Hotfix Display Driver version 621.35](https://nvidia.custhelp.com/app/answers/detail/a_id/5940/)

그래서 기준은 내부에서 정해야 합니다.

- Ring 0: 문제 탐지 목적이므로 기준을 낮게 잡아도 됨(민감도 우선)
- Ring 2: 중단 조건이므로 기준을 높게 잡되, “재현 + 영향”이 명확하면 빠르게 멈춰야 함

### 3) 링 기반 드라이버 설치(사내 배포)

여기서는 “사내 파일 서버에 드라이버를 올려두고, 링별로 다른 버전을 설치”하는 운영을 가정합니다.

`install-nvidia-driver.ps1`

```powershell
#requires -RunAsAdministrator
Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

param(
  [Parameter(Mandatory=$true)]
  [ValidateSet('ring0','ring1','ring2','ring3')]
  [string]$Ring,

  [Parameter(Mandatory=$true)]
  [string]$RepoRoot # 예: \\fileserver\drivers\nvidia
)

# 링별 목표 버전(예시)
$target = switch ($Ring) {
  'ring0' { '621.40' }   # 최신 WHQL을 먼저 탐지
  'ring1' { '621.40' }
  'ring2' { '621.40' }   # 표준
  'ring3' { '617.42' }   # Frozen 예시(조직 사정에 맞게)
}

$pkgDir = Join-Path $RepoRoot $target
$setup = Join-Path $pkgDir 'setup.exe'

if (-not (Test-Path $setup)) {
  throw "setup.exe not found: $setup"
}

Write-Host "Installing NVIDIA driver $target for $Ring from $pkgDir"

# NVIDIA 문서 기반 silent install
# -s : silent
# -n : suppress reboot prompt
# (구체 옵션은 패키지/제품군에 따라 달라질 수 있어, 조직 표준 옵션을 별도로 고정하는 편이 안전)
$proc = Start-Process -FilePath $setup -ArgumentList '-s -n' -Wait -PassThru

Write-Host "ExitCode: $($proc.ExitCode)"
Write-Host "Done. Reboot may still be required depending on changes."
```

실행:

```powershell
pwsh -File .\install-nvidia-driver.ps1 -Ring ring1 -RepoRoot \\fileserver\drivers\nvidia
```

silent install 자체는 NVIDIA가 공식 KB/가이드에서 안내하는 영역입니다. [How can I perform a silent install of the GPU driver?](https://nvidia.custhelp.com/app/answers/detail/a_id/2985/kw/installing%20linux) / [NVIDIA Driver Installation Guide (Windows)](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/latest/windows.html)

다만 조직 표준으로 쓰려면 “무조건 NVIDIA App을 깔 것인지”, “Control Panel 배포 방식(DCH)” 같은 이슈가 같이 묶여 들어옵니다. 이런 것까지 링에 포함시키지 않으면, 드라이버만 링으로 굴려도 Fleet 상태가 갈라집니다.

### 4) pnputil 기반 롤백(드라이버 스토어 정리 포함)

드라이버 롤백을 “NVIDIA 설치 관리자에서 이전 버전 다시 설치”로만 처리하면, driver store에 여러 버전이 쌓이고 장기적으로는 예측이 어려워집니다.

Microsoft는 pnputil로 driver store의 패키지를 제거하는 방식(`pnputil /delete-driver ... /uninstall`)을 문서화합니다. [Using Device Manager to Uninstall Devices and Driver Packages](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/using-device-manager-to-uninstall-devices-and-driver-packages) / [PnPUtil Command Syntax](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax)

`rollback-nvidia-driver.ps1` (주의: 실제 적용 전 반드시 테스트 환경에서 검증)

```powershell
#requires -RunAsAdministrator
Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

# 1) driver store에서 NVIDIA 패키지 후보를 나열
$drivers = pnputil /enum-drivers

# pnputil 출력은 텍스트라 파싱이 번거롭습니다.
# 운영에서는 (a) 표준 이미지에 포함된 oem*.inf 목록을 별도 관리하거나,
# (b) 설치 직후 기록해 둔 Published Name을 사용합니다.

Write-Host $drivers
Write-Host "---"
Write-Host "Find the NVIDIA display driver package (Published Name like oem42.inf), then run:"
Write-Host "  pnputil /delete-driver oemXX.inf /uninstall /force"
```

이 스크립트를 “완전 자동”으로 만들 수도 있지만, Display driver는 잘못 지우면 원격 접속/화면 출력 문제로 이어질 수 있어, 최소한 Ring 0/1 단계에서는 수동 확인을 남겨 두는 편이 운영 사고를 줄입니다.

## 릴리스 노트에서 운영 힌트를 뽑는 법: ‘무슨 기능이 추가됐나’보다 ‘무엇이 끊겼나’

621.40 릴리스 노트에서 운영 관점으로 특히 중요한 부분은 fixed issue 자체보다도, “지원 종료/제한” 구간입니다.

- Release 620이 Windows 10 OS를 지원하는 마지막 branch라고 명시합니다. [NVIDIA RTX / Quadro Release Notes (v621.40)](https://us.download.nvidia.com/Windows/Quadro_Certified/621.40/621.40-win10-win11-nvidia-rtx-quadro-release-notes.pdf)
- 동시에 “tested with”로 Windows 11과 Windows 10 64-bit(22H2 and later)를 적고 있습니다. [NVIDIA RTX / Quadro Release Notes (v621.40)](https://us.download.nvidia.com/Windows/Quadro_Certified/621.40/621.40-win10-win11-nvidia-rtx-quadro-release-notes.pdf)

이 조합은 운영에 이런 질문을 강제합니다.

- 우리 Fleet에 Windows 10이 남아 있나?
- 남아 있다면, GPU 드라이버 표준 버전은 “Windows 10 마지막 지원”을 고려해 별도 트랙이 필요한가?
- Windows 11 전환과 GPU driver branch 전환을 같은 Change window로 묶을 건가, 분리할 건가?

드라이버 링을 운영하면 이런 질문이 자연스럽게 “정책”으로 내려옵니다.

- Ring 3(Frozen)에 Windows 10 머신을 묶고, Windows 11 전환 전까지 드라이버 branch를 고정
- Ring 2는 Windows 11 표준 + Release 620 계열 표준
- Ring 0/1만 최신을 탐지

이렇게 하면 “업데이트를 할지 말지”가 아니라 “어느 링을 어떤 속도로 이동시킬지”가 논의가 됩니다.

## 반론과 회의론: 링 운영은 과한가?

링 운영은 비용이 듭니다. 특히 팀 규모가 작고, GPU 사용 패턴이 단순하면 과할 수 있습니다.

- 모든 사람이 동일한 노트북/동일한 GPU/동일한 앱만 쓴다
- 드라이버 문제의 영향이 제한적이다(업무가 중단되지 않는다)
- 드라이버 업데이트가 강제되지 않는다(규제/고객/보안 요구 없음)

이 조건이면 “링” 대신 “업데이트 금지 + 분기별 1회 일괄 검증” 같은 더 단순한 정책이 이길 때도 있습니다.

다만 621.35/621.40 같은 흐름이 반복되는 조직(핫픽스 공지에 반응하고, 며칠 뒤 WHQL로 또 움직이는 조직)이라면, 이미 링 운영 비용을 비공식적으로 지불하고 있는 상태입니다.

- 어떤 사람은 Hotfix를 깔고
- 어떤 사람은 WHQL을 기다리고
- 어떤 사람은 자동 업데이트로 올라가고
- 장애가 나면 원인을 못 찾고
- 결국 “당분간 업데이트 금지”로 끝나는 패턴

이건 링을 안 굴리는 게 아니라, 통제 없는 링을 굴리는 셈입니다.

## 결론: 드라이버 업데이트는 ‘버전 올리기’가 아니라 ‘Fleet을 이동’시키는 일이다

621.40의 fixed issue는 한 줄로 끝납니다(`nvlog.nvlgstg` excessive writes). Hotfix 621.35도 같은 한 줄을 해결하기 위해 존재합니다. [GeForce Hotfix Display Driver version 621.35](https://nvidia.custhelp.com/app/answers/detail/a_id/5940/) / [NVIDIA RTX / Quadro Release Notes (v621.40)](https://us.download.nvidia.com/Windows/Quadro_Certified/621.40/621.40-win10-win11-nvidia-rtx-quadro-release-notes.pdf)

그런데 운영 난이도는 한 줄짜리 이슈와 무관하게 폭발할 수 있습니다. 이유는 GPU 드라이버가 개발자 PC의 취향이 아니라, 커널 모드 구성요소를 포함한 프로덕션 런타임이기 때문입니다. [WHQL Release Signature](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/whql-release-signature)

그래서 필요한 건 더 많은 테스트가 아니라, 테스트가 흘러가는 통로를 만드는 것입니다.

- 롤백 기준을 “체감”이 아니라 중단 조건으로 문서화
- Hotfix는 Ring 0/1에서만 흡수하고, Ring 2는 WHQL에서 표준화
- 앱 리스트가 아니라 실패 모드 중심으로 검증 매트릭스를 유지
- 수집/설치/롤백을 스크립트로 고정해 재현성을 확보

핫픽스/정식 릴리스가 반복될수록, 드라이버 롤아웃 링은 선택이 아니라 운영의 기본 구성요소가 됩니다.

## 참고 자료

- [NVIDIA RTX / Quadro Release Notes (v621.40)](https://us.download.nvidia.com/Windows/Quadro_Certified/621.40/621.40-win10-win11-nvidia-rtx-quadro-release-notes.pdf)
- [GeForce Hotfix Display Driver version 621.35](https://nvidia.custhelp.com/app/answers/detail/a_id/5940/)
- [WHQL Release Signature](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/whql-release-signature)
- [Signature Categories and Driver Installation](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/signature-categories-and-driver-installation)
- [WDDM Support for Timeout Detection and Recovery (TDR)](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/timeout-detection-and-recovery)
- [Create a deployment plan](https://learn.microsoft.com/en-us/windows/deployment/update/create-deployment-plan)
- [Windows client updates, channels, and tools](https://learn.microsoft.com/windows/deployment/update/waas-quick-start)
- [Manage Windows Update Ring Policies - Microsoft Intune](https://learn.microsoft.com/en-us/intune/intune-service/protect/windows-10-update-rings)
- [How can I perform a silent install of the GPU driver?](https://nvidia.custhelp.com/app/answers/detail/a_id/2985/kw/installing%20linux)
- [NVIDIA Driver Installation Guide (Windows)](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/latest/windows.html)
- [Using Device Manager to Uninstall Devices and Driver Packages](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/using-device-manager-to-uninstall-devices-and-driver-packages)
- [PnPUtil Command Syntax](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax)
- [Linux stable 커널 롤아웃 체크리스트: 7.2.4](https://daewooki.github.io/posts/linux-stable-kernel-rollout-checklist-724/)
- [Linux stable 브랜치 EOL과 커널 롤아웃 계약](https://daewooki.github.io/posts/post-ga-stable-kernel-rollout/)

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
