---
title: "Linux 7.4 릴리스: 배포 계약 관점 체크리스트"
description: "7.4-rc7에서 GA로 넘어가며 커널 커맨드라인·모듈·드라이버·하드웨어 플릿 계약이 깨지는 지점을 정리합니다."
date: 2026-12-23 11:57:54 +0900
categories: ["News", "Systems"]
tags: ["linux-kernel", "rollout", "drivers", "kernel-command-line", "regression-testing", "hardware-fleet"]
render_with_liquid: false
---

리눅스 커널 업그레이드를 운영 조직 관점에서 바라보면, 버전 숫자는 사건의 표면에 불과합니다. 실제 사고는 “내가 의존하던 것(부트 파라미터, 모듈, 드라이버 바인딩, 특정 장치의 동작, 펌웨어 로딩 경로)”이 암묵적으로 바뀌면서 터집니다. 나는 그 묶음을 **배포 계약**이라고 부르고, 커널의 RC 단계는 그 계약이 흔들리는 시간이고, GA는 계약이 다시 고정되는 순간입니다.

2026-12-23 KST 기준으로 Linux 7.4 GA는 2026-12-20에 mainline로 올라갔습니다. kernel.org/cdn.kernel.org의 “Latest Release”가 v7.4로 바뀐 시점이 바로 그 신호입니다.[^1]

## rc7에서 끝내면 생기는 착시: GA 주간은 드라이버와 KVM이 몰립니다
RC를 따라가며 회귀 테스트를 돌리는 조직이 흔히 하는 실수는 “rc7까지 통과했으니 됐다”에서 멈추는 것입니다. rc7은 종종 마지막 후보일 뿐이고, GA 직전 일주일은 드라이버/플랫폼/KVM 쪽의 늦은 수정이 몰리기 쉬운 구간입니다.

Linus Torvalds의 v7.4 릴리스 메일을 보면, 최종 주간이 크고(“big final week”), 내용은 대체로 드라이버(특히 networking/GPU)와 늦은 KVM 수정 및 selftest가 지배적이었다고 정리합니다. 이 코멘트가 운영에 주는 의미는 단순합니다.

* rc7에서 GA로 가는 구간은 “새 기능 추가”보다는 “막판 수정”이 많지만, 운영 장애 관점에서는 수정이든 기능이든 동일하게 리스크입니다.
* 특히 GPU/네트워크/KVM은 데이터센터에서도 빈도가 높은 영역이라, 이 구간 변경은 실서비스에 그대로 닿습니다.

이건 누구의 주관이 아니라 릴리스 메일에 적힌 사실입니다.[^2]

## 배포 계약이라는 프레임: 커널 버전 업은 네 가지 계약을 바꿉니다
내가 말하는 배포 계약은 거창한 문서가 아니라, 실제로 시스템이 부팅되고 서비스가 올라오게 만드는 “의존의 집합”입니다. Linux 7.4로 넘어갈 때 특히 확인해야 하는 계약은 네 가지입니다.

1) 커널 커맨드라인 계약
- GRUB/systemd-boot/pxe 템플릿에 박혀 있는 kernel cmdline
- 특정 파라미터의 의미(기본값 포함)
- 조합(예: 특정 디버그/마스킹 옵션이 다른 기능을 죽이는 경우)

2) 모듈 계약
- initramfs에 포함되는 모듈 목록, 모듈 로딩 순서
- modprobe.d 옵션과 alias, softdep
- DKMS/외부 모듈이 “같은 이름의 심볼/구조체/헤더”를 기대하는지

3) 드라이버/서브시스템 계약
- 드라이버가 바인딩되는 장치 범위
- 드라이버 내부의 default toggle (feature mask, 안전장치)
- IOMMU/메모리/네트워크 경로에서 새로운 iterator/path가 생겼는지

4) 하드웨어 플릿 계약
- “지원 추가” 자체는 좋은 소식이지만, 운영 입장에서는 새 PCI ID가 들어오거나 기본 동작이 바뀌는 순간이 리스크입니다.
- 서버는 headless가 많아도, 실제로는 BMC VGA/USB/스토리지/NIC/가속기까지 다양합니다.

Linux 7.4에서 바로 티가 나는 변화 몇 개는 “기능 추가”처럼 보이지만, 실제로는 계약을 흔드는 형태로 나타납니다. 대표적으로 AMDGPU HDMI 2.1의 기본값 전환, Binder 구현의 C 코드 제거, io_uring과 DMA-BUF/블록 계층의 결합이 그렇습니다.[^3]

## 체크포인트 1: AMDGPU HDMI 2.1 FRL 기본값 전환은 ‘화면이 나오는가’의 문제가 아닙니다
Linux 7.4에서 가장 눈에 띄는 변화 중 하나는 “AMDGPU에서 HDMI 2.1 FRL을 기본으로 켠다”는 점입니다. KernelNewbies 요약에도 prominent feature로 잡혀 있고, 단순히 FRL만이 아니라 VRR(FreeSync over HDMI 포함)과 ALLM까지 언급됩니다.[^3]

운영 조직 관점에서 이게 위험한 이유는, 이 변화가 ‘새 옵션이 추가됐다’가 아니라 ‘기본 동작이 바뀌었다’이기 때문입니다.

### 계약이 깨지는 방식
가장 흔한 케이스는 과거에 “기본으로는 꺼져 있으니, 우리가 커맨드라인/모듈 파라미터로 켰다”가, 7.4부터는 “기본이 켜진 상태에서 우리의 오버라이드가 남아 있다”로 바뀌는 경우입니다.

Phoronix 쪽 기사에서는 amdgpu.dcfeaturemask 같은 모듈 파라미터로 비활성화가 가능하다고 언급합니다.[^4]

그리고 실제 패치 내용을 보면, FRL(bit 10)이 enabled by default로 바뀌면서 amdgpu_dc_feature_mask 기본값이 FRL을 포함하도록 설정됩니다. 즉, GA로 넘어오면서 “아무것도 안 해도 켜지는 상태”가 됩니다.[^5]

여기서 배포 계약 관점으로 분해하면 확인 포인트가 정리됩니다.

1) kernel cmdline / modprobe.d에 남아 있는 amdgpu 관련 feature mask 오버라이드
- 과거 실험적 기능을 켜기 위해 넣어둔 값이 이제는 불필요하거나, 오히려 다른 기능을 막는 형태가 될 수 있습니다.
- mask 기반 옵션은 특히 위험합니다. “특정 비트를 켠다”가 아니라 “허용하는 비트 집합을 재정의한다” 형태로 쓰인 구성은, 커널 버전이 올라가며 비트의 의미가 늘어날 때 사고가 납니다.

2) 부팅 콘솔/로그인 경로의 의존
- 화면이 안 나오면 운영 절차가 멈추는 환경(현장 KVM, 로컬 콘솔 접근, 원격지에서 HDMI 캡처 장비로만 보는 장비)이 있습니다.
- 서버라고 해도, GPU가 달린 노드(VDI, 렌더링, AI) 중 일부는 “장애 시 물리 콘솔로만 복구” 같은 규칙이 남아 있는 경우가 많습니다.

3) 모니터/TV 같은 sink 쪽의 다양성
- FRL은 link training/협상 쪽이 바뀌기 때문에, GPU만 바뀌는 문제가 아니라 sink까지 조합 폭발이 납니다.

### 롤아웃 조직이 바로 해야 하는 점검
여기서는 특정 데스크톱 환경(xrandr, Wayland, KMS 상태)을 나열하는 대신, “배포 계약” 형태로 체크 가능한 것만 적습니다.

- (A) 이미지 템플릿 레벨: GRUB/systemd-boot 항목에 들어간 amdgpu 관련 파라미터를 일괄 스캔하고, 7.4에서는 삭제/완화 가능한 항목을 식별합니다.
- (B) 플릿 레벨: 실제 AMD GPU가 달린 노드를 inventory로 뽑아 “이 노드는 디스플레이가 연결된 장비인가”까지 태깅합니다. headless GPU 노드와 현장 콘솔 의존 노드는 테스트 우선순위가 달라야 합니다.

이건 rc 단계 회귀 파이프라인에서 이미 자동화했다면 쉽게 붙일 수 있습니다. 내 블로그의 [Linux 7.3 RC 회귀 테스트·드라이버 검증 자동화 설계](https://daewooki.github.io/posts/linux-kernel-rc-regression-pipeline/)에서 다룬 방식 자체는 반복하지 않고, GA 전환에 맞춰 baseline을 다시 고정하는 쪽으로만 접근합니다.

## 체크포인트 2: Binder C 구현 제거는 ‘런타임’보다 ‘빌드 계약’을 먼저 깨뜨립니다
KernelNewbies의 prominent feature 중 하나가 “binder driver written in C 제거”입니다. 요지는 간단합니다.

- Rust로 작성된 Binder 구현이 이미 있었고,
- C 구현은 남아 있었지만 더 이상 적극 개발되지 않았으며,
- 7.4에서 C 구현이 제거되어 Rust 구현만 남았습니다.[^3]

운영 조직에서 이걸 런타임 기능 변화로만 보면 오판하기 쉽습니다. 실제로는 다음 두 종류의 조직에서 더 크게 터집니다.

1) 자체 커널 빌드를 하는 조직
- 사내 하드닝 커널, 특정 패치셋, eBPF 옵션, 스케줄링 옵션 때문에 mainline을 직접 빌드하는 팀
- CI에서 kernel build가 깨지면, 그 즉시 롤아웃 일정이 미끄러집니다.

2) “커널은 배포판이 주지만, 모듈은 우리가 빌드한다” 조직
- DKMS에 얹힌 외부 모듈이 Android/binder 관련 헤더/심볼/구현 세부를 간접 의존하는 경우
- 혹은 컨테이너 기반 Android(예: Waydroid 류)를 운영 이미지에 포함하고, 커널 설정을 커스터마이즈하는 경우

이 포인트는 내가 예전에 [Linux 7.2.6 stable 릴리스: 작은 패치가 운영에선 큰 리스크가 되는 이유](https://daewooki.github.io/posts/linux-kernel-stable-rollout-contract/)에서 말했던 “커널 변경은 코드가 아니라 계약 변경”이라는 결론과 일치합니다. 다만 이번엔 stable point release가 아니라 mainline GA에서 “구현이 통째로 사라지는 유형”이라, 파급이 더 직접적입니다.

### GA 전환에서의 체크리스트
- 커널 빌드 파이프라인에 Rust toolchain이 ‘선택’이 아니라 ‘필수’로 들어가는지 확인합니다.
- 빌드 아티팩트에서 binder 관련 모듈/설정이 어떤 식으로 포함되는지, initramfs와 함께 점검합니다.
- 사용자 공간에서 binder를 쓰는 서비스(또는 제품 기능)가 있다면, “커널 업데이트 후에도 /dev 경로와 mount(binderfs)가 그대로인지”를 회귀 테스트 케이스로 고정합니다.

여기서 중요한 건 “7.4가 binder를 Rust로 바꿨다”가 아니라, “기존에 관성적으로 굴러가던 빌드/설정 방식이 더 이상 성립하지 않을 수 있다”는 점입니다.

## 체크포인트 3: io_uring + DMA-BUF + NVMe는 기능 추가처럼 보이지만 경계면을 새로 만듭니다
Linux 7.4의 prominent feature로 “GPU memory와 NVMe block device 사이를 io_uring과 DMA-BUF로 직접 옮긴다”가 들어갔습니다. KernelNewbies 요약에도 포함되어 있고, Phoronix는 이 기능이 mainline에 materialize 되었다고 정리합니다.[^3]

이건 얼핏 보면 “AI/가속 워크로드에 좋은 신기능”인데, 배포 계약 관점에서는 위험한 질문이 먼저 나옵니다.

- 블록 계층에 DMA-BUF 경로가 추가되면, 그 경로는 누가/어떻게 테스트하고 있는가?
- 기존 io_uring 사용 서비스가 ‘의도치 않게’ 새로운 경로를 타는가?
- IOMMU, NVMe 드라이버, GPU 드라이버, DMA-BUF 프레임워크가 동시에 걸린 경로에서 운영 사고가 나면, 디버깅 난이도는 어떻게 되는가?

다행히 이 기능은 Phoronix가 인용한 설명대로 opt-in이며, 파일(디바이스) 쪽의 새로운 file operation 구현이 있어야 하고, 초기에는 NVMe block device만 지원하는 형태로 출발합니다.[^6]

즉, 당장 모든 서버가 갑자기 이 경로를 타는 유형은 아닙니다. 그런데 운영 사고는 “전체에 넓게”가 아니라 “일부에 깊게” 터지는 경우가 더 많습니다. 예를 들면,

- 특정 GPU 노드에서만 GPU→NVMe dump/스냅샷을 하거나,
- 특정 팀이 실험적으로 io_uring registered buffers 기반 코드를 넣었거나,
- 벤더 스택이 이 기능을 빨리 흡수해서 backport로 내려오거나,

같은 식으로 플릿의 일부에서만 계약이 새로 생깁니다.

### GA 전환에서의 체크리스트
- “우리 조직이 io_uring을 쓴다”가 아니라, “우리 조직이 registered buffers를 쓰는가, 그리고 가속기 메모리(DMA-BUF)를 사용자 공간에서 만지는가”까지 내려가서 inventory를 잡아야 합니다.
- NVMe 드라이버/펌웨어 조합(특히 특정 모델)에서만 문제가 나는 패턴이 생길 수 있으니, 플릿을 NVMe 모델로도 분류해 두는 편이 안정적입니다.

이 체크는 커널 기능을 시험 삼아 켜보는 문제가 아니라, 경계면이 생겼을 때 대응 가능한 상태를 만드는 문제입니다.

## 체크포인트 4: steal_governor와 sched_ext는 ‘성능 기능’이 아니라 ‘스케줄링 계약’입니다
Linux 7.4 prominent feature에 steal_governor가 들어갔습니다. KernelNewbies의 설명은 “steal time(하이퍼바이저에 의해 빼앗긴 시간)을 관측해 vCPU를 동적으로 backoff 해서 CPU contention을 줄인다”는 쪽이고, LWN/공식 문서 링크가 같이 달려 있습니다.[^3]

또한 sched_ext 쪽에서 proxy execution과 lazy preemption 지원이 들어갔다고 정리되어 있습니다. KernelNewbies 설명에 따르면 proxy execution은 mutex에 막힌 태스크가 자신 컨텍스트를 lock holder에 donate 해서 lock이 더 빨리 풀리도록 하는 메커니즘이고, lazy preemption은 유저 스페이스 복귀나 다음 tick까지 선점을 늦추는 형태로 문맥 전환을 줄이는 방향입니다.[^3]

운영 조직에서 이걸 기능 이름으로만 보면 대개 이렇게 결론이 납니다.

- “우린 BPF 스케줄러 안 쓰는데요?”
- “우리 VM 성능이 좀 좋아지겠네요.”

그런데 배포 계약으로 보면 관점이 바뀝니다.

- VM 게스트 커널을 우리가 관리하는가?
- 게스트에 CPU pinning/affinity 정책이 있는가?
- 특정 워크로드가 lock contention에 민감한가?
- 성능을 위해 스케줄링 계층을 바꾸는 순간, tail latency 계약은 누가 책임지는가?

steal_governor는 “좋은 기능”일 수 있지만, 운영 조직에게는 “스케줄링 정책이 달라질 수 있음”이라는 계약 변경입니다. 특히 멀티테넌시 환경에서 이 계열 변경은 성능을 올리기도 하지만, 특정 서비스의 p99.9가 튈 조건을 만들기도 합니다.

여기서 결론은 단순합니다. 스케줄링 계열 변화는 커널 기능 목록에 넣지 말고, 운영 SLO 계약 목록에 넣어야 합니다.

## 체크포인트 5: 커맨드라인은 점점 ‘정책 입력’이 됩니다
KernelNewbies changelog를 보다 보면 “kernel command line에 event filtering logic 추가” 같은 항목이 보입니다.[^3]

이건 그 자체로 운영을 깨뜨리는 유형이라기보다는, 커널 커맨드라인이 단순 부트 플래그를 넘어 “정책 입력”으로 점점 확장되는 방향이라는 신호로 봅니다.

운영 조직에서 커맨드라인이 위험한 이유는 세 가지입니다.

- 이미지가 아니라 부트로더 템플릿에 박혀서, 변경 추적이 어려운 형태로 남기 쉽습니다.
- 커널이 버전업되며 파라미터 의미/기본값이 바뀌면, 동일 문자열이 다른 결과를 만듭니다.
- 서버 플릿이 클수록 “특정 랙/특정 세대만 다른 파라미터” 같은 drift가 생기고, drift는 장애 시 재현을 어렵게 만듭니다.

그래서 GA 전환 시점에 해야 하는 작업은 “새 옵션을 배우기”가 아니라, 커맨드라인을 계약으로 고정하고 drift를 없애는 쪽입니다.

## rc→GA 전환 타이밍에 기준선을 다시 잡아야 하는 이유
오늘이 2026-12-23 KST라면, GA(2026-12-20) 릴리스 이후 첫 72시간 구간입니다. 이 시점은 롤아웃 기준선을 다시 잡기에 좋습니다.

- upstream는 GA 태그(v7.4)를 기준으로 stable(7.4.y)를 뽑기 시작합니다.
- 배포판과 벤더는 “rc 기반의 임시 backport”보다 “GA 기반의 backport”로 갈아타기 시작합니다.
- 조직 내부에서는 rc 테스트 결과가 이미 있으니, “무엇이 달라졌는지”만 비교해 재검증 범위를 좁힐 수 있습니다.

kernel.org의 tarball/patch/view diff가 가리키는 기준이 rc가 아니라 v7.4로 고정된 것이 핵심입니다.[^1]

이 지점에서의 운영 전략은 한 가지로 수렴합니다.

- RC 파이프라인을 버리지 않습니다.
- 다만 RC에서 멈추지 않고, GA 태그를 “새 계약의 정본(canonical)”으로 삼아 스냅샷과 비교를 다시 만듭니다.

내가 예전에 [Linux 7.4-rc4 공개가 배포 조직의 회귀 테스트 일정을 앞당겨야 하는 이유](https://daewooki.github.io/posts/linux-7-4-rc4-regression-rollout/)에서 “일정이 당겨지는 구조”를 썼는데, GA 직후에는 반대로 “기준선이 고정되는 구조”가 생깁니다. 이 두 타이밍을 구분하지 않으면 테스트는 했는데도 사고가 납니다.

## 실무용: 배포 계약 스냅샷/비교 스크립트(실행 가능)
아래는 내가 플릿 리허설에서 실제로 쓰는 유형의 스냅샷 방식입니다. 장난감 예제가 아니라, 커널 업그레이드 전후에 “어떤 계약이 바뀌었는지”를 diff로 뽑는 데 목적이 있습니다.

- 의존성: bash, coreutils, util-linux(lsmod), pciutils(lspci), python3
- 권한: 일부 항목(dmidecode 등)은 root가 더 낫지만, 여기서는 root 없이도 의미 있는 데이터만 수집합니다.

### 1) 스냅샷 수집
```bash
#!/usr/bin/env bash
set -euo pipefail

OUT_DIR=${1:-"./kernel-contract-$(hostname)-$(date -u +%Y%m%dT%H%M%SZ)"}
mkdir -p "$OUT_DIR"

uname -a | tee "$OUT_DIR/uname-a.txt" >/dev/null
cat /proc/version | tee "$OUT_DIR/proc-version.txt" >/dev/null
cat /proc/cmdline | tee "$OUT_DIR/proc-cmdline.txt" >/dev/null

# 모듈 계약: 로딩된 모듈/버전
(lsmod || true) | tee "$OUT_DIR/lsmod.txt" >/dev/null

# 하드웨어 플릿 계약: PCI 디바이스와 드라이버 바인딩
(lspci -nn || true) | tee "$OUT_DIR/lspci-nn.txt" >/dev/null
(lspci -nnk || true) | tee "$OUT_DIR/lspci-nnk.txt" >/dev/null

# 부팅 로그 요약(너무 크면 운영에서 다루기 힘들어서 warning/error 중심으로)
(dmesg -T --level=err,warn || true) | tee "$OUT_DIR/dmesg-warn-err.txt" >/dev/null

# 커널 설정은 배포판마다 접근 경로가 달라서 둘 다 시도
if [[ -r /proc/config.gz ]]; then
  zcat /proc/config.gz > "$OUT_DIR/kernel-config.txt"
elif [[ -r "/boot/config-$(uname -r)" ]]; then
  cat "/boot/config-$(uname -r)" > "$OUT_DIR/kernel-config.txt"
else
  echo "kernel config not found" > "$OUT_DIR/kernel-config.txt"
fi

echo "OUT_DIR=$OUT_DIR" | tee "$OUT_DIR/README.txt" >/dev/null
```

실행:
```bash
chmod +x ./snapshot-kernel-contract.sh
./snapshot-kernel-contract.sh
```

예상 출력(마지막 줄):
```text
OUT_DIR=./kernel-contract-host123-20261223T030012Z
```

여기서 핵심은 스냅샷의 내용이 아니라 “이 디렉터리가 업그레이드 전/후에 1:1로 존재하게 만드는 것”입니다.

### 2) 스냅샷 비교(전/후 계약 diff)
```python
#!/usr/bin/env python3
import sys
from pathlib import Path
import difflib

KEY_FILES = [
    "proc-cmdline.txt",
    "lsmod.txt",
    "lspci-nnk.txt",
    "dmesg-warn-err.txt",
]

def read_text(p: Path) -> list[str]:
    if not p.exists():
        return [f"<missing: {p.name}>\n"]
    return p.read_text(errors="replace").splitlines(keepends=True)

def main(before_dir: str, after_dir: str):
    b = Path(before_dir)
    a = Path(after_dir)

    if not b.exists() or not a.exists():
        print("usage: compare_contract.py <before_dir> <after_dir>", file=sys.stderr)
        sys.exit(2)

    for fn in KEY_FILES:
        bp = b / fn
        ap = a / fn
        b_lines = read_text(bp)
        a_lines = read_text(ap)

        diff = list(difflib.unified_diff(
            b_lines,
            a_lines,
            fromfile=str(bp),
            tofile=str(ap),
            n=3,
        ))

        print("".join(["="*80, "\n", fn, "\n", "="*80, "\n"]))
        if diff:
            sys.stdout.writelines(diff)
        else:
            print("(no changes)")

if __name__ == "__main__":
    if len(sys.argv) != 3:
        print("usage: compare_contract.py <before_dir> <after_dir>", file=sys.stderr)
        sys.exit(2)
    main(sys.argv[1], sys.argv[2])
```

실행:
```bash
python3 ./compare_contract.py ./kernel-contract-before ./kernel-contract-after > ./contract.diff
```

이 diff에서 내가 먼저 보는 순서는 고정입니다.

1) cmdline이 바뀌었나: 커널 파라미터 drift가 있는지
2) lsmod가 바뀌었나: 드라이버가 모듈로 남아 있는지/내장으로 바뀌었는지/아예 안 올라오는지
3) lspci -nnk에서 커널 드라이버 바인딩이 바뀌었나: 같은 장치가 다른 드라이버로 붙는지
4) dmesg warning/error가 늘었나: 특히 GPU/NVMe/IOMMU/KVM 키워드가 있는지

Linux 7.4의 핵심 변화들은 전부 이 네 파일 중 최소 하나에 흔적을 남깁니다.

- AMDGPU FRL default 전환은 cmdline(오버라이드 존재 여부)과 dmesg에 힌트를 남길 가능성이 높습니다.[^3]
- Binder 구현 변화는 커널 빌드 조직이면 build log에서 먼저 터지지만, 운영 이미지에선 모듈/설정 흔적로도 확인이 됩니다.[^3]
- io_uring DMA-BUF/NVMe 경로는 해당 워크로드가 있다면 dmesg warning/error로 처음 신호가 잡히는 경우가 많습니다.[^6]

## 반론과 회의론: 메인라인 GA를 왜 배포 조직이 신경 써야 하나
현실적으로 많은 조직은 mainline을 바로 올리지 않습니다. RHEL 계열은 더더욱 그렇고, Ubuntu LTS도 HWE/GA 커널 정책이 섞여 있습니다. 그래서 “mainline 7.4는 뉴스일 뿐”이라는 회의론이 늘 나옵니다.

그런데 나는 이 회의론이 절반만 맞다고 봅니다.

- 맞는 부분: 당장 내 서버가 v7.4로 부팅하지는 않을 수 있습니다.
- 틀리는 부분: 배포판/벤더가 backport를 시작하는 기준은 rc가 아니라 GA인 경우가 많고, default toggle/드라이버 제거/새 경로 추가 같은 변화는 backport되기 쉽습니다.

즉, mainline GA는 곧바로 “내 커널 버전”이 아닐 수 있어도, “내가 앞으로 받게 될 계약 변경의 원본”이라는 점에서 중요합니다. kernel.org가 v7.4를 mainline 최신으로 가리키기 시작한 순간부터, 대화의 기준선은 바뀝니다.[^1]

## 앞으로 지켜볼 것: regressions는 GA 이후에도 계속 발견됩니다
RC 기간에 regressions를 다 잡고 GA로 간다는 이상적인 그림은, 대형 릴리스에선 특히 성립하기 어렵습니다. 7.4-rc7 이후 회귀를 정리하는 메일 스레드에서 “fix가 있는 regression만 일부 언급했고, 더 많은 regression을 알고 있다”는 식의 문장을 볼 수 있습니다.[^7]

운영 관점에서 이 말의 의미는 다음입니다.

- GA로 올라왔다고 “안전”이 되는 게 아니라,
- GA로 올라온 뒤부터가 “stable로 고쳐지는 변화가 들어오기 시작하는 시점”입니다.

따라서 롤아웃 조직이 지켜봐야 하는 대상은 ‘v7.4’ 하나가 아니라, 이후 7.4.y stable 스트림과 배포판 백포트의 교집합입니다. 이건 운영 방식의 문제고, 개별 기능의 우열 문제가 아닙니다.

내 기준에선 이 시점에 회귀 테스트 기준선을 잡는 방법은 두 가지 중 하나입니다.

- (1) 배포판 커널을 기준선으로 고정하고, backport 단위로 계약 diff를 추적한다.
- (2) mainline GA(v7.4)를 기준선으로 잡고, 배포판 패치셋이 만드는 drift를 별도 레이어로 관리한다.

둘 다 비용이 있습니다. 다만 7.4처럼 기본값 전환과 구현 제거 같은 변화가 섞인 릴리스에서는, 어느 쪽을 택하든 “계약 스냅샷/비교” 없이는 운영이 흔들립니다.

## 정리: 7.4 GA 전환은 ‘기능 소개’가 아니라 ‘계약 재서명’의 타이밍입니다
Linux 7.4에서 눈에 띄는 변화는 몇 줄의 릴리스 노트로 끝나지 않습니다.

- AMDGPU HDMI 2.1 FRL 기본값 전환은 디스플레이/부트 경로의 계약을 바꿉니다.[^3]
- Binder C 구현 제거는 Android 계열 런타임 이슈라기보다 커널 빌드/설정 계약을 먼저 흔듭니다.[^3]
- io_uring과 DMA-BUF, NVMe를 잇는 경로는 opt-in이라도 경계면을 새로 만들고, 일부 플릿에서 깊게 터질 수 있는 종류입니다.[^6]
- steal_governor와 sched_ext 변화는 “성능 기능”이 아니라 스케줄링 계약으로 다뤄야 합니다.[^3]

rc 단계에서 회귀를 끝내지 말고 GA에서 계약 스냅샷을 다시 고정하는 것이 7.4 롤아웃의 핵심입니다.

## 참고 자료
- [The Linux Kernel Archives: Linux 7.4 mainline(2026-12-20)](https://cdn.kernel.org/)
- [Linus Torvalds: Linux v7.4 릴리스 메일(LWN 아카이브)](https://lwn.net/Articles/1115195/)
- [Linux 7.4 changelog(KernelNewbies)](https://kernelnewbies.org/Linux_7.4)
- [Steal Governor 공식 문서(docs.kernel.org)](https://docs.kernel.org/driver-api/steal-governor.html)
- [AMDGPU: Enable HDMI FRL by default 패치(lore-kernel 미러)](https://lore-kernel.gnuweeb.org/amd-gfx/20260827155409.1426730-1-jerry.zuo@amd.com/T/)
- [io_uring dma-buf support for 7.4 pull request(lore 미러)](https://lore.gnuweeb.org/io-uring/d38042c3-75f6-41fd-8998-da38f9420354@kernel.dk/t/)
- [Phoronix: AMD Preparing To Enable HDMI 2.1 FRL Support By Default For Linux](https://www.phoronix.com/news/AMDGPU-HDMI-2.1-FRL-Default)
- [Phoronix: Linux 7.4 Introduces DMA-BUF Support To I/O Path With IO_uring](https://www.phoronix.com/news/DMA-BUF-IO-uring-Linux-7.4)
- [brief and rough regression report post 7.4-rc7(lore-kernel 미러)](https://lore-kernel.gnuweeb.org/lkml/2026121910-collapse-unbeaten-104d@gregkh/T/)
- [Git at Google: refs/tags/v7.4](https://linux.googlesource.com/linux/kernel/git/torvalds/linux/+/refs/tags/v7.4)
- [Bootlin: Linux 7.4 released, Bootlin contributions](https://bootlin.com/blog/linux-7-4-released-bootlin-contributions/)
- [Network World: Linux 7.4 networking 관련 요약](https://www.networkworld.com/article/4262743/linux-7-4-boosts-tcp-performance-and-advances-network-hardware-offload.html)
- [Linux 7.4 RC 회귀 테스트·드라이버 검증 자동화 설계(내 블로그)](https://daewooki.github.io/posts/linux-kernel-rc-regression-pipeline/)
- [Linux 7.4-rc4 공개가 배포 조직의 회귀 테스트 일정을 앞당겨야 하는 이유(내 블로그)](https://daewooki.github.io/posts/linux-7-4-rc4-regression-rollout/)
- [Linux 7.2.6 stable 릴리스: 작은 패치가 운영에선 큰 리스크가 되는 이유(내 블로그)](https://daewooki.github.io/posts/linux-kernel-stable-rollout-contract/)
- [Linux stable 커널 롤아웃 체크리스트: 7.2.4(내 블로그)](https://daewooki.github.io/posts/linux-stable-kernel-rollout-checklist-724/)

[^1]: <https://cdn.kernel.org/>
[^2]: <https://lwn.net/Articles/1115195/>
[^3]: <https://kernelnewbies.org/Linux_7.4>
[^4]: <https://www.phoronix.com/news/AMDGPU-HDMI-2.1-FRL-Default>
[^5]: <https://lore-kernel.gnuweeb.org/amd-gfx/20260827155409.1426730-1-jerry.zuo@amd.com/T/>
[^6]: <https://www.phoronix.com/news/DMA-BUF-IO-uring-Linux-7.4>
[^7]: <https://lore-kernel.gnuweeb.org/lkml/2026121910-collapse-unbeaten-104d@gregkh/T/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
