---
title: "VRAMShare: 혼합 GPU 간 VRAM 공유의 현실적 제약과 운영 포인트"
description: "GPU 간 데이터 이동이 병목인 워크로드에서 system RAM 왕복을 dma-buf로 제거하는 VRAMShare의 동작 원리·제약·운영 체크리스트를 정리합니다."
date: 2026-12-16 01:33:37 +0900
categories: ["Hardware", "GPU"]
tags: ["vramshare", "dma-buf", "nvidia-drm", "amdgpu", "nccl", "pytorch"]
render_with_liquid: false
---

## system RAM 왕복이 병목이 되는 순간을 다시 정의하기

멀티 GPU 워크로드에서 느려지는 지점은 보통 두 갈래입니다. (1) compute가 부족해서, (2) 데이터가 제때 도착하지 않아서입니다. 로컬 워크스테이션 환경에서는 (2)가 생각보다 자주 발목을 잡습니다. 이유는 단순합니다. NVLink 없는 PCIe 기반 구성에서, 심지어 같은 벤더(NVIDIA)끼리도 조건이 맞지 않으면 GPU 간 이동이 “직접”이 아니라 system RAM staging을 포함한 우회 경로로 떨어지기 때문입니다.

Tom’s Hardware가 2026-12-14에 보도한 VRAMShare 사례는 이 병목을 수치로 보여줍니다. RTX 3080 12GB(NVIDIA) + RX 6800 XT(AMD) 구성에서 PyTorch DDP step time이 system RAM을 경유할 때 88ms였고, Radeon이 RTX 3080의 메모리로 바로 쓰는 경로에서는 71ms로 줄었다고 합니다(약 20% 개선). 또한 V100 + RTX 3090 구성에서 4바이트 복사가 system RAM 경유 시 17–20µs, 카드-카드 경로에서 2–3µs로 줄었다는 언급도 나옵니다. 이 숫자는 “대역폭”이라기보다 “왕복 지연”이 바뀌는 지점을 보여줍니다. 작은 메시지가 많고 동기화가 자주 일어나는 워크로드는 여기서 바로 체감이 납니다.[^1]

문제는, 이걸 해결하려고 CUDA P2P를 켜려 해도 현실이 녹록지 않다는 점입니다.

- 혼합 벤더(NVIDIA + AMD)는 CUDA P2P 대상 자체가 아닙니다.
- 같은 NVIDIA라도 세대/라인업 조합이나 드라이버 정책 때문에 P2P가 막히는 경우가 있습니다.
- NCCL은 P2P가 안 되면 SHM(공유 메모리) 등 host 기반 전송을 선택하는데, 이때 GPU↔RAM↔GPU 왕복이 생깁니다. NCCL 문서에서도 SHM transport가 “P2P가 안 될 때 host memory를 사용”한다고 설명합니다.[^2]

VRAMShare는 여기서 “CUDA P2P를 어떻게든 켜자”가 아니라, Linux의 buffer sharing 표준인 **dma-buf**로 VRAM 자체를 서로 주고받는 쪽으로 문제를 재정의합니다. Tom’s Hardware도 VRAMShare가 CUDA P2P를 켜지 않고 dma-buf를 쓴다고 명시합니다.[^1]

이 글의 초점은 “VRAMShare가 빠르다”가 아닙니다. GPU 간 데이터 이동이 병목인 워크로드에서, system RAM 왕복을 제거하는 실험적 경로가 어디까지 현실적인 최적화 카드가 될 수 있는지, 그리고 운영자가 반드시 확인해야 하는 제약이 무엇인지입니다.

## VRAMShare의 핵심 아이디어: dma-buf를 VRAM에 ‘붙들어 두고’ 서로 매핑한다

VRAMShare의 README는 동작을 짧게 요약합니다.

- NVIDIA Linux driver 중 소스 형태로 배포되는 `nvidia-drm`에 opt-in 옵션을 추가한다.
- 이 옵션이 켜지면 한 카드의 video memory를 dma-buf로 export/import할 수 있게 되고, Vulkan이 이를 이용해 다른 카드에서 import한다.
- 적용 범위는 NVIDIA driver branch 580/590/595/615/620에서 동작한다고 적혀 있습니다.
- driver core와 `libcuda`는 패치하지 않는다고 명시합니다.[^3]

여기서 dma-buf를 “파일 디스크립터로 건네는 공유 버퍼” 정도로만 이해하면, 왜 이게 GPU 간 직접 이동으로 이어지는지 감이 안 옵니다. 구현 디테일은 드라이버마다 다르지만, 커널 관점에서 dma-buf는 크게 세 가지 축으로 돌아갑니다.

1) exporter: 어떤 드라이버/디바이스가 자기 메모리(여기서는 VRAM)로 backing 되는 버퍼를 dma-buf로 외부에 내놓습니다.

2) importer(consumer): 다른 디바이스 드라이버가 그 dma-buf를 attach하고, 자기 쪽 DMA 주소공간에 매핑할 수 있으면 매핑해서 DMA 엔진으로 읽고/씁니다.

3) synchronization: 동시에 접근해도 깨지지 않도록 fence가 붙습니다. Linux dma-buf 문서는 implicit fencing이 `struct dma_resv`(reservation object)에 저장되고, read/write fence 사용 규칙이 있으며 `dma_resv_add_fence()`와 `DMA_RESV_USAGE_READ/WRITE` 같은 usage가 존재한다고 설명합니다.[^4]

VRAMShare가 노리는 것은 2)의 “매핑”을 system RAM으로 내려서(즉, 스스로 buffer를 옮겨서) 해결하는 게 아니라, VRAM에 둔 채로 peer-to-peer DMA가 가능하도록 길을 여는 것입니다. 여기서 핵심은 “dma-buf를 쓴다”가 아니라 “dma-buf가 VRAM에 머물도록, 그리고 상대가 그 VRAM을 peer-to-peer로 접근하도록 허용한다”입니다.

Vulkan 쪽에서 dma-buf를 다루는 표준 인터페이스는 `VK_EXT_external_memory_dma_buf` 확장입니다. Vulkan 문서에도 `VK_EXTERNAL_MEMORY_HANDLE_TYPE_DMA_BUF_BIT_EXT`를 언급합니다. VRAMShare README가 Vulkan을 전제로 설명하는 것도 이 맥락과 맞습니다.[^5]

이 지점에서 “그럼 Vulkan만 가능한가?”라는 질문이 나옵니다. VRAMShare는 Vulkan 경로뿐 아니라, CUDA 프로그램이 주로 타는 NCCL 경로에 대해서도 별도의 접점을 제공합니다. README는 CUDA 프로그램(Pytorch DDP, vLLM, llama.cpp CUDA backend)이 NCCL을 통해 VRAMShare를 쓸 수 있도록 NCCL fork(드롭인 `libnccl.so.2`) 또는 CUDA layer를 제공한다고 적습니다.[^3]

## NVIDIA 쪽 변경점: nvidia-drm의 peer_vidmem_dmabuf 옵션은 무엇을 바꾸나

VRAMShare의 설치 가이드는 수정된 `nvidia-drm.ko`를 `insmod`로 올리면서 다음 파라미터를 줍니다.

- `modeset=1 fbdev=1 peer_vidmem_dmabuf=1`
- 그리고 `/sys/module/nvidia_drm/parameters/peer_vidmem_dmabuf`가 `Y`인지 확인합니다.[^6]

여기서 **peer_vidmem_dmabuf**는 NVIDIA 카드의 video memory를 dma-buf로 export해서 “다른 GPU가 import할 수 있는” 형태로 내주는 스위치라고 보는 편이 정확합니다. VRAMShare의 `volta-dmabuf.md`에는 커널 모듈 옵션 설명 문자열로 `Export video memory as dma-bufs another GPU can import (P2P through BAR1)` 같은 문구가 등장합니다. 즉, 단순히 dmabuf를 만들기만 하는 게 아니라, BAR1 경유 P2P를 염두에 둔 경로입니다.[^7]

VRAMShare가 “NVIDIA driver core는 건드리지 않는다”고 반복해서 강조하는 이유도 여기에 있습니다. 사용자 입장에서는 `nvidia.ko`나 `libcuda.so`를 패치하지 않고도, (적어도 특정 전송 방향/특정 워크로드에서) 카드-카드 복사를 성립시키는 것이 운영 리스크를 크게 낮춥니다. README는 이 옵션이 `nvidia-drm`에 추가되는 110~144라인 정도의 변경이라고까지 적습니다.[^3]

다만 이 선택은 트레이드오프도 분명합니다.

- `nvidia-drm`은 데스크톱 그래픽 스택과 맞물립니다. 가이드에도 display-manager를 멈추고 `rmmod nvidia_drm` 후 `insmod`를 하라고 적혀 있습니다. 즉, 그래픽 세션이 떠 있는 상태에서 무턱대고 바꾸면 시스템이 불안정해지기 쉽습니다.[^6]
- 가이드는 커널 크래시 시 자동 재부팅을 위해 `kernel.panic`/`kernel.panic_on_oops`를 설정하라고도 적습니다. 이 자체가 “실험 경로”임을 명확히 보여주는 운영 시그널입니다.[^6]

이 프로젝트가 VRAMShare라는 이름이지만, 실제 운영 관점에서는 “VRAM을 합쳐쓴다”보다 “특정 데이터 이동을 RAM staging 없이 처리한다”에 가까운 기술입니다. 여기서 기대치를 잘못 잡으면 도입 후 실망합니다.

## AMD 쪽 변경점: amdgpu_nv_peer, runtime PM, 그리고 ‘VRAM이 RAM으로 내려오는’ 이유

혼합 벤더에서 제일 까다로운 부분은 AMD 쪽입니다. Tom’s Hardware도 AMD driver가 “어떤 커널 플래그로 P2P 가능 디바이스인지 선언한 경우에만 VRAM을 빌려준다”는 식으로 서술합니다.[^1]

VRAMShare 문서에서 이 역할을 하는 것이 **amdgpu_nv_peer**입니다. `docs/amd.md`는 기대되는 dmesg 로그로 `amdgpu_nv_peer: NVIDIA importers of amdgpu dma-bufs get VRAM (peer2peer) ...` 같은 메시지를 제시합니다. 또한 이 모듈이 AMD 쪽에서 약 170라인 규모의 GPL 모듈이라고 적습니다.[^8]

여기서 중요한 운영 포인트는 “성공했는지”를 단순히 속도로만 보지 말고, VRAM이 진짜 VRAM에 남아 있는지 확인하는 것입니다. 그 이유는 runtime power management 때문입니다.

`docs/amd.md`는 AMD 카드가 idle이면 약 5초 뒤 runtime suspend가 걸리고, 이때 `amdgpu`가 video memory를 system RAM으로 복사하기 시작한다고 적습니다. 그리고 VRAM에 올린 게 RAM 여유보다 크면 OOM으로 터질 수 있다고 경고합니다. 즉, ‘VRAMShare로 RAM 왕복을 줄이자’가 오히려 ‘VRAM이 RAM으로 쏟아져서 시스템이 죽는’ 역효과로 돌아올 수 있습니다.[^8]

이게 문서 레벨의 경고가 아니라 커널 코드 레벨에서도 설명 가능한 동작이라는 점이 더 무섭습니다. Debian에서 제공하는 `amdgpu_dma_buf.c` 일부를 보면, attachment의 `peer2peer`가 참일 때 `pm_runtime_get_if_active()`로 exporter 디바이스가 active인지 확인하고, active가 아니면 `attach->peer2peer = false;`로 떨어뜨리는 로직이 보입니다. 즉, exporter가 suspend 상태면 P2P를 계속 허용하지 않겠다는 방향성이 코드로 박혀 있습니다.[^9]

또 하나의 현실 제약은 “모든 VRAM이 P2P에 안전하지 않다”는 점입니다. 같은 파일에 GFX12+에서 DCC-enabled VRAM surface는 P2P로 안전하게 접근할 수 없으니 fallback 하라는 주석과 함께 조건부로 `peer2peer=false`로 내리는 로직이 있습니다. 이건 곧, 카드/아키텍처/메모리 속성에 따라 dma-buf로 공유해도 VRAM에 남지 못하고 host staging으로 되돌아갈 수 있다는 뜻입니다.[^9]

혼합 GPU에서 “VRAMShare가 된다/안 된다”는 이처럼 단일 스위치 문제가 아니라, (1) runtime PM 상태, (2) buffer 속성, (3) 드라이버가 판단하는 토폴로지(pci_p2pdma_distance 등), (4) 커널 config까지 포함한 조합 문제로 변합니다.

## CUDA/NCCL/PyTorch/vLLM/llama.cpp를 VRAMShare에 붙이는 방식: fork vs layer

VRAMShare의 현실적인 가치는 “내 코드 전체를 갈아엎지 않고, 데이터 이동만 바꾸는가”에 달려 있습니다. VRAMShare는 이 지점을 의식적으로 공략합니다.

### NCCL fork: drop-in libnccl.so.2

VRAMShare README와 guide는 CUDA 프로그램이 주로 NCCL로 데이터 이동을 하고, NCCL fork를 드롭인으로 교체하면 프로그램 수정 없이 card-to-card 경로를 탈 수 있다고 설명합니다.[^3]

가이드에는 prebuilt release tarball을 받아서 `LD_PRELOAD`로 `libnccl.so.2`를 끼우는 절차가 문서화돼 있습니다. 그리고 `NCCL_DEBUG=INFO` 기준으로 `VRAMShare fork:`로 시작하는 로그가 나오는 것을 기대 출력으로 제시합니다.[^10]

이 방식의 장점은 운영 관점에서 단순합니다.

- PyTorch DDP, vLLM 등 “NCCL을 내부적으로 쓰는” 대부분의 CUDA 스택에 꽂을 수 있습니다.
- 실패하면 `LD_PRELOAD`를 빼는 것으로 원복이 빠릅니다.

대신 단점도 뚜렷합니다.

- libnccl을 교체하므로, 프레임워크/컨테이너/배포 방식에 따라 “내가 원하는 NCCL이 실제로 로딩되는가”가 새로운 운영 변수로 생깁니다.
- NCCL은 environment variable이 많고, NVIDIA도 문서에서 env var 강제는 실험/디버깅 목적이 아니면 장기적으로 문제를 일으킬 수 있다고 경고합니다. VRAMShare 쪽에서 NCCL 설정을 바꾸거나 강제하는 경우, 이 경고를 그대로 떠안는 셈입니다.[^2]

### CUDA layer: stock NCCL을 유지하면서 앞단에서 우회

VRAMShare는 fork가 부담스러운 사용자를 위해 **CUDA layer**도 제공합니다. `docs/cuda-layer.md`는 “NVIDIA’s own NCCL, PyTorch and vLLM card to card, without the fork”를 표방하고, `LD_LIBRARY_PATH`에 layer를 먼저 두고 그 다음에 NVIDIA 제공 `libnccl.so.2` 경로를 두는 방식으로 동작시킨다고 적습니다.[^11]

또한 이 layer가 특정 NCCL 관련 설정(예: `NCCL_P2P_DIRECT_DISABLE`)을 자체적으로 세팅한다고도 적혀 있습니다. 이때 어떤 변수가 의미하는 바는 NCCL 공식 문서에서 확인하는 게 안전합니다. 예컨대 `NCCL_P2P_DIRECT_DISABLE`는 “같은 프로세스의 GPU 간 P2P에서 user buffer를 직접 접근하는 것을 금지”한다고 설명됩니다.[^2]

fork vs layer는 성능의 절대 비교보다 “내 배포 모델에서 무엇이 덜 위험한가”로 판단하는 편이 낫습니다.

- fork는 동작 방식이 명시적이고(교체), 로그로 확인도 쉽습니다.
- layer는 교체를 피하지만, 동적 링커/라이브러리 우선순위/컨테이너 런타임과 섞이면서 디버깅이 더 어려워질 수 있습니다.

### llama.cpp 관점: NCCL은 build-time 선택이라는 현실

llama.cpp는 multi-gpu 문서에서 NCCL 선택이 runtime flag가 아니라 build time(`-DGGML_CUDA_NCCL=ON`)이라고 적습니다. 컴파일 시 NCCL을 넣어야 tensor mode에서 cross-GPU reduction에 NCCL을 사용합니다.[^12]

즉, llama.cpp를 VRAMShare NCCL fork와 결합하려면 “내가 쓰는 llama.cpp binary가 어떤 NCCL을 링크/로드하는지”를 더 명시적으로 관리해야 합니다. 반대로 말하면, 로컬 서빙 파이프라인에서 llama.cpp를 스스로 빌드해 쓰는 쪽은 VRAMShare를 실험하기가 상대적으로 쉽습니다.

## 실행 가능한 재현 절차: 모듈 로딩부터 PyTorch all-reduce 벤치까지

아래 절차는 VRAMShare 문서가 제공하는 설치/검증 흐름을 “운영자가 빠뜨리기 쉬운 확인 포인트” 중심으로 다시 정리한 것입니다. 커널 모듈을 내리고 올리는 단계가 포함되므로, 원격 접속/복구 경로 없이 작업하면 곤란해질 수 있습니다.

### 1) 사전 조건을 ‘버전’이 아니라 ‘구성’으로 체크

VRAMShare 자체가 먼저 제공하는 것은 `tools/which-setup.py`로, 내 머신이 어떤 경로(CUDA P2P, VRAMShare 등)에 해당하는지 가늠하게 하는 방식입니다. README에 이 스크립트 실행이 소개돼 있습니다.[^13]

```bash
curl -sO https://raw.githubusercontent.com/Cinderella-Man/vramshare/main/tools/which-setup.py
python3 which-setup.py
```

이 결과가 “VRAMShare” 쪽으로 안내되더라도, 곧바로 성능 기대치를 세우면 안 됩니다. 최소한 다음 두 개를 먼저 확인해야 합니다.

- PCIe slot 토폴로지(칩셋 뒤인지, CPU lane인지): Tom’s Hardware도 “양방향 card-to-card가 오히려 느려진 사례”를 언급하는데, 이런 역전은 대부분 PCIe 토폴로지에서 나옵니다.[^1]
- AMD runtime PM이 개입할 여지가 있는지: `docs/amd.md`는 idle 5초 suspend와 VRAM→RAM 복사를 강하게 경고합니다.[^8]

### 2) nvidia-drm에 peer_vidmem_dmabuf를 켠 모듈을 올리고, sysfs로 확인

VRAMShare 가이드는 `nvidia-drm`을 교체 로딩하는 과정에서 다음을 제시합니다.

- display-manager 중지
- `rmmod nvidia_drm`
- `insmod ... peer_vidmem_dmabuf=1`
- `/sys/module/nvidia_drm/parameters/peer_vidmem_dmabuf` 확인

또한 커널 oops 시 재부팅을 유도하기 위해 sysctl을 세팅합니다.[^6]

```bash
sudo sysctl kernel.panic=10 kernel.panic_on_oops=1
sudo systemctl stop display-manager
sudo rmmod nvidia_drm

# 예: nv580-src에 빌드된 nvidia-drm.ko를 올리는 형태
sudo insmod ~/nv580-src/nvidia-drm.ko modeset=1 fbdev=1 peer_vidmem_dmabuf=1

sudo cat /sys/module/nvidia_drm/parameters/peer_vidmem_dmabuf
```

예상 출력은 가이드에 따르면 `Y`입니다.[^6]

### 3) 부팅마다 적용되게 만들면, “원복 경로”부터 확보

가이드는 `scripts/vramshare-boot`로 boot-time 설치를 제시합니다. `install --dry-run`을 먼저 하라고 안내하고, 설치 후 `vramshare-boot check`가 `BOOT INSTALL OK`로 끝나는 것을 기대 출력으로 둡니다. 또한 원복은 `uninstall --yes` 후 reboot라고 명시합니다.[^6]

```bash
cd ~/vramshare
sudo scripts/vramshare-boot install --dry-run
sudo scripts/vramshare-boot install --yes
sudo reboot

sudo cat /sys/module/nvidia_drm/parameters/peer_vidmem_dmabuf
sudo vramshare-boot check
```

운영적으로는 이 단계가 중요합니다. 실험 중 가장 흔한 사고가 “잘 되다가 커널/드라이버 업데이트 후에 조용히 원상복귀”인데, VRAMShare는 이를 스크립트로 붙잡으려 합니다.

### 4) NCCL fork를 LD_PRELOAD로 붙여서 DDP all-reduce를 ‘전송 병목’ 형태로 재현

VRAMShare 문서가 제공하는 NCCL fork는 release에서 다운로드 가능합니다. how-to-enable-p2p-on-nvidia-gpus 문서에는 tarball 다운로드, sha256 검증, `LD_PRELOAD` 설정, vLLM용 `VLLM_NCCL_SO_PATH` 설정까지 예시가 들어 있습니다.[^10]

```bash
R=https://github.com/Cinderella-Man/nccl-vramshare/releases/download/v2.32.7-vramshare.5
A=nccl-vramshare-2.32.7-ddf53fb-cuda12.9-x86_64   # 또는 cuda13.5 빌드
wget $R/$A.tar.xz $R/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS

tar xf $A.tar.xz
export LD_PRELOAD=$PWD/$A/lib/libnccl.so.2
export VLLM_NCCL_SO_PATH=$LD_PRELOAD
```

이제 “compute”가 아니라 “통신”을 일부러 병목으로 만든 DDP 벤치를 돌립니다.

`ddp_allreduce_bench.py`:

```python
import os
import time
import torch
import torch.distributed as dist

def main():
    dist.init_process_group(backend="nccl")
    rank = dist.get_rank()
    world = dist.get_world_size()

    # 256 MiB 텐서 (fp16 -> 2 bytes)
    n_bytes = 256 * 1024 * 1024
    n_elems = n_bytes // 2

    device = torch.device(f"cuda:{rank}")
    x = torch.empty(n_elems, device=device, dtype=torch.float16)
    x.fill_(1)

    # 워밍업
    for _ in range(5):
        dist.all_reduce(x)
    torch.cuda.synchronize(device)

    iters = int(os.environ.get("ITERS", "50"))
    t0 = time.perf_counter()
    for _ in range(iters):
        dist.all_reduce(x)
    torch.cuda.synchronize(device)
    t1 = time.perf_counter()

    dt = (t1 - t0) / iters
    # all-reduce는 단순 copy가 아니지만, 운영 관점에서는 step당 통신 시간을 보는 게 목적
    if rank == 0:
        print(f"world={world} avg_allreduce={dt*1e3:.3f} ms")

    dist.destroy_process_group()

if __name__ == "__main__":
    main()
```

실행(2-GPU 예시):

```bash
export NCCL_DEBUG=INFO
export NCCL_DEBUG_SUBSYS=INIT,COLL

torchrun --nproc_per_node=2 ddp_allreduce_bench.py
```

예상 출력은 “성능 수치”가 아니라 “fork가 실제로 로딩되고, VRAMShare route가 선택됐는지”입니다. 문서 기준으로는 NCCL이 초기화 로그에서 `NCCL version 2.32.7`가 찍히고, `VRAMShare fork:`로 시작하는 라인이 보여야 합니다.[^10]

이 벤치가 중요한 이유는 따로 있습니다.

- 실제 학습/서빙 파이프라인에서는 compute와 통신이 겹쳐질 수 있어, 체감 개선이 흐려질 수 있습니다.
- 반대로 all-reduce 같은 집단 통신이 자주/규칙적으로 튀어나오는 모델 병렬에서는 통신이 그대로 step time을 잠식하기도 합니다.

Tom’s Hardware의 DDP step time(71ms vs 88ms)도 결국 이 축(통신 경로)이 영향을 준 사례로 봐야 합니다.[^1]

## 혼합 벤더(NVIDIA + AMD)에서 “RAM 왕복 제거”가 특히 까다로운 이유

혼합 GPU는 두 가지 이유로 난도가 올라갑니다.

1) 사용자 공간 스택이 둘로 갈라진다

`docs/amd.md`는 “CUDA 프로그램은 AMD 카드에서 돌 수 없다”를 전제로, NVIDIA가 읽고 AMD가 저장하는 등의 역할 분담을 전제합니다. 그리고 PyTorch/vLLM 같은 케이스에서 CUDA build(엔비디아)와 ROCm build(AMD)를 각 카드별로 따로 띄우는 구성을 언급합니다.[^8]

즉, 단일 프로세스 안에서 device를 cuda:0, cuda:1로만 나눠 쓰는 “평범한 멀티 GPU” 운영이 아니라,

- 프로세스 2개
- 런타임 2개(CUDA / ROCm)
- 통신 계층을 NCCL API 형태로 맞추되 내부는 브리지

같은 구조로 갑니다. VRAMShare README가 HetCCL을 아이디어 출처로 언급하는 것도 이 맥락입니다. HetCCL 논문은 NCCL API를 유지해 기존 애플리케이션 변경 없이 heterogeneous GPU 통신을 가능하게 한다고 설명합니다.[^3]

2) “P2P 가능” 판정이 드라이버 내부 정책에 묶인다

앞서 본 것처럼 amdgpu는 attachment 시점에 peer2peer를 조건부로 끄고, runtime PM 상태에 따라 P2P를 허용하지 않기도 합니다.[^9]

운영자 입장에서는 이것이 가장 다루기 어렵습니다.

- 애플리케이션 로그에는 단순히 느려졌다고만 보일 수 있습니다.
- 실제로는 어느 순간부터 buffer가 VRAM에 남지 않고 host로 내려간 “안전한” 경로로 돌아갔을 수 있습니다.
- 이 전환은 커널/드라이버 업데이트, power policy, 화면 꺼짐, idle 타이머, 다른 프로세스의 GPU 사용 패턴 같은 외부 요인에 영향을 받습니다.

혼합 벤더에서 VRAMShare가 제공하는 `tools/amd/park` 계열이 중요한 이유도 여기 있습니다. `vramshare_park.py`는 CUDA 텐서 형태로 AMD 메모리에 “park”하고, 필요 시 copy engine을 선호해 `copy_`를 수행하며, 옵션으로 push(AMD가 NVIDIA 쪽 landing buffer에 write)까지 제공합니다. 즉, “항상 안정적으로 direct read가 빠르다”가 아니라 “토폴로지/방향/런타임 상태에 따라 read보다 write가 낫다” 같은 현실을 받아들이고 도구를 제공하는 방향입니다.[^14]

## 운영 체크리스트: 커널/드라이버/BIOS/토폴로지/관측

VRAMShare는 “실험 가능한 상태”까지 문서화가 잘 된 편이지만, 운영 관점에서 놓치기 쉬운 체크 포인트가 몇 가지 있습니다.

### 1) 토폴로지: “대역폭”보다 “경로의 공유 여부”를 본다

Tom’s Hardware는 양방향 card-to-card가 system RAM보다 느려진 사례를 언급하면서, 두 스트림이 CPU의 I/O die를 공유하기 때문이라고 설명합니다. DDP step이 94ms로 느려졌다는 수치까지 나옵니다.[^1]

이 유형의 역전은 다음 조건에서 흔합니다.

- 한쪽이 칩셋 뒤(PCIe switch/칩셋 uplink)로 붙어 있고,
- 다른 쪽은 CPU lane에 붙어 있으며,
- 양방향으로 큰 트래픽이 동시에 흐를 때,
- 칩셋 uplink나 CPU 내부 I/O가 병목이 된다.

이때 최적화는 “더 직접”이 아니라 “한 방향만 direct로 바꾸거나, push/pull 방향을 바꾸거나, 통신 패턴을 바꾸는 것”이 될 수 있습니다.

### 2) BIOS/플랫폼: Re-Size BAR가 ‘필수’로 승격되는 순간

`docs/amd.md`는 bifurcation(스플리터 카드 등) 환경에서 Re-Size BAR가 꺼져 있으면 RX 470이 부팅/링크업 자체가 불안정했고, 켜면 동작했다고 적습니다. 이건 VRAMShare 자체의 요구라기보다, “P2P에 필요한 주소 매핑/리소스”가 플랫폼 자원 배치와 엮이는 전형적인 케이스입니다.[^8]

### 3) 커널 config: CONFIG_PCI_P2PDMA, CONFIG_DMABUF_MOVE_NOTIFY

`docs/amd.md`는 Ubuntu 커널이 `CONFIG_PCI_P2PDMA`와 `CONFIG_DMABUF_MOVE_NOTIFY`가 켜져 있다고 적습니다. 이 둘은 혼합 벤더에서 “VRAM에 남아 있게 하기”에 영향을 주는 요소로 자주 언급됩니다. 특히 dmabuf가 이동(move)되는 상황에서 notify가 없으면, 안전 경로(system memory)로 돌아갈 가능성이 커집니다. 이 부분은 배포판 커널을 그대로 쓰는지, 커스텀 커널인지에 따라 리스크가 달라집니다.[^8]

### 4) 안정성: display stack, DKMS, 업데이트 이후의 재빌드

VRAMShare 가이드는 boot-time 설치 스크립트로 “커널/드라이버 업데이트 후 재빌드”까지 커버하려고 합니다. 이건 실전에서 굉장히 중요합니다. 커널이 바뀌면 out-of-tree 모듈은 언제든 깨지고, 그 순간 시스템은 조용히 stock 경로로 돌아가거나(성능 회귀), 더 나쁘면 부팅이 깨집니다.[^6]

### 5) 관측: VRAM이 늘어난 게 아니라 ‘이동이 바뀐 것’이다

VRAMShare는 VRAM을 풀링하는 기술이 아닙니다. 따라서 운영자가 봐야 할 지표는 “총 VRAM”이 아니라 다음입니다.

- GPU 간 copy/all-reduce의 latency/bandwidth
- system RAM 사용량(특히 AMD runtime PM으로 VRAM이 RAM에 spill 되는 상황)
- 프로세스 단위 VRAM 누수/파편화(실험 중 가장 흔한 실패 요인)

VRAM 누수/파편화 관측은 예전에 정리한 [gputaskman으로 프로세스 단위 VRAM 누수를 재현 가능하게 만들기](https://daewooki.github.io/posts/gputaskman-vram-snapshot-diff-patterns/)에서 다룬 접근이 그대로 유효합니다.

## 보안 경계: dma-buf는 ‘핸들’이 아니라 ‘권한’이다

dma-buf는 사용자 공간에서는 file descriptor로 표현됩니다. 이 사실 하나만으로도 보안 경계가 생깁니다.

Linux kernel dma-buf 문서는 O_CLOEXEC를 설정하지 않으면 exec() 시 FD leak이 생기고, 이는 단순 자원 누수가 아니라 security hole이 될 수 있다고 경고합니다. “새로 exec된 애플리케이션이 원래 접근하면 안 되는 버퍼에 접근하게 될 수 있다”는 식의 설명이 문서에 명시되어 있습니다.[^15]

즉, VRAMShare를 운영에 올리려면 “성능”보다 먼저 다음을 합의해야 합니다.

- 어떤 프로세스가 dmabuf fd를 만들고 넘길 권한이 있는가
- 컨테이너 환경에서 `/dev/dri`(DRM)와 `/dev/nvidia*` 권한을 어디까지 열 것인가
- 서로 다른 신뢰 경계(예: 멀티테넌트, 사용자별 세션)에서 dmabuf 공유를 허용할 것인가

일반적인 로컬 워크스테이션은 “단일 사용자, 단일 신뢰 경계”인 경우가 많아서 이 논의가 생략되기 쉽지만, 로컬에서도 브라우저/전자서명/업무 에이전트 같은 외부 바이너리가 함께 돌아간다면 FD leak은 실제 위협이 됩니다.

또 한 가지는, 커널 모듈 자체가 높은 권한을 갖는다는 점입니다. VRAMShare는 AMD 쪽에 추가 모듈을 로드합니다. 커널 모듈 로딩은 기본적으로 root 권한이 필요하므로(모듈 자체가 공격 표면), 이 경로를 자동화할수록 공급망/배포 신뢰가 중요해집니다.

## 회의론: ‘직접 공유’가 항상 빠르지 않은 이유와, 빠르더라도 전체가 안 바뀌는 이유

VRAMShare의 숫자를 보면 자극적인 구간이 있습니다.

- 4바이트 copy가 17–20µs에서 2–3µs로 줄었다는 언급
- 256MiB all-reduce가 1.9GB/s에서 2.7GB/s로 올랐다는 표(README)

이런 수치는 분명 의미가 있습니다. 특히 작은 메시지가 촘촘히 오가며 동기화가 잦은 상황에서는 “지연”이 성능을 좌우합니다.[^1]

그렇다고 해서 “GPU 간 이동 병목 = VRAMShare로 해결”로 단순화하면 실패합니다. 실제로는 다음의 반례가 바로 튀어나옵니다.

1) 워크로드가 이미 통신을 숨기고 있다

VRAMShare README는 llama.cpp의 newer tensor-parallel code가 데이터 이동 시간을 많이 숨긴다고 적습니다. 이런 경우, 통신 경로를 개선해도 end-to-end 개선이 작을 수 있습니다.[^3]

2) PCIe 토폴로지 병목이 바뀌지 않는다

system RAM staging을 제거해도, 결국 트래픽은 PCIe를 탄다는 점이 같습니다. 칩셋 uplink나 CPU I/O die가 이미 포화면, direct가 오히려 서로의 트래픽을 더 직접적으로 충돌시키는 결과가 나올 수도 있습니다. Tom’s Hardware가 보여준 94ms 사례가 이런 종류의 경고등입니다.[^1]

3) 드라이버가 안전을 이유로 fallback 한다

앞서 본 amdgpu 코드처럼, 특정 surface(DCC 등)나 runtime PM 상태에서는 peer2peer를 끄고 fallback 할 수 있습니다. 이때 운영자가 “지금도 direct일 것”이라고 믿고 튜닝하면 오진으로 이어집니다.[^9]

## 도입 판단: ‘GPU 간 데이터 이동’이 병목인 워크로드에서 바뀌는 지점

VRAMShare를 도입할 가치가 커지는 조건을 내 기준으로 정리하면 다음과 같습니다.

1) 멀티 GPU를 쓰지만 CUDA P2P가 구조적으로 안 된다

- 혼합 벤더(NVIDIA + AMD)
- 같은 NVIDIA라도 세대 혼합/제약 조합

이 경우 VRAMShare는 “대안이 없어서”가 아니라 “대안이 RAM staging뿐이라서” 의미가 생깁니다. Tom’s Hardware도 CUDA P2P를 억지로 켜는 대신 dma-buf 경로로 간다고 요약합니다.[^1]

2) 통신 패턴이 자주, 작게, 동기화가 빡빡하다

4바이트 복사 지연이 10µs 단위로 바뀌는 이야기는 “작은 메시지 + 동기화”에서만 의미가 커집니다. 반대로 large batch로 compute가 두꺼운 워크로드는 개선이 묻힙니다.

3) 워크스테이션 운영 현실이 ‘실험적 커널 모듈’까지 감당 가능하다

가이드가 커널 oops 대응을 먼저 쓰는 프로젝트를, “프로덕션” 서버에 무심코 올리기는 어렵습니다. 로컬 워크스테이션에서도 주 작업 환경을 같이 쓰면 리스크가 큽니다. 가장 현실적인 시작점은 듀얼 부팅/별도 NVMe/별도 루트 파일시스템까지 포함한 격리입니다.

4) 관측과 원복이 설계돼 있다

실험이 길어질수록 VRAM 누수, runtime PM에 따른 예기치 않은 RAM 폭증, NCCL 로딩 꼬임 같은 운영 이슈가 쌓입니다. 이런 이슈를 단순 감으로 잡기 시작하면 프로젝트는 금방 포기됩니다. 이 프로젝트가 `vramshare-boot` 같은 원복 가능한 부팅 설치를 제공하는 것도 결국 운영 비용을 낮추려는 의도입니다.[^6]

VRAMShare는 “로컬 AI 워크스테이션이 늘었다”는 트렌드 위에서, GPU 간 데이터 이동 병목을 정면으로 건드리는 드문 시도입니다. 다만 그 병목을 풀기 위해 OS/드라이버/토폴로지/보안 경계를 한꺼번에 건드려야 하고, 그만큼 운영 체크리스트가 기술의 본체가 됩니다. 결국 이 기술은 빨라지는 기술이 아니라, 어떤 워크로드에서 느려지는 이유를 system RAM 왕복으로 단정할 수 있을 때만 의미 있게 작동하는 카드입니다.

## 참고 자료

- [Tom’s Hardware 기사: VRAMShare 오픈소스 공개 및 20% 개선 사례](https://www.tomshardware.com/pc-components/gpus/devs-open-source-program-lets-nvidia-and-amd-gpus-share-vram-directly-in-one-pc-rtx-3080-and-radeon-rx-6800-xt-train-an-ai-model-20-percent-faster-by-skipping-system-ram-using-vramshare)
- [VRAMShare GitHub README](https://github.com/Cinderella-Man/vramshare/blob/main/README.md)
- [VRAMShare 설치 가이드(guide.md)](https://github.com/Cinderella-Man/vramshare/blob/main/docs/guide.md)
- [VRAMShare AMD 측 문서(amd.md)](https://github.com/Cinderella-Man/vramshare/blob/main/docs/amd.md)
- [VRAMShare CUDA layer 문서(cuda-layer.md)](https://github.com/Cinderella-Man/vramshare/blob/main/docs/cuda-layer.md)
- [Linux Kernel 문서: dma-buf(Buffer Sharing and Synchronization)](https://www.kernel.org/doc/html/latest/driver-api/dma-buf.html)
- [Linux Kernel 레거시 문서: dma-buf-sharing.txt(O_CLOEXEC 경고 포함)](https://kernel.googlesource.com/pub/scm/linux/kernel/git/rt/linux-stable-rt/%2B/refs/tags/v4.9.121/Documentation/dma-buf-sharing.txt)
- [Debian 소스: amdgpu_dma_buf.c(peer2peer, runtime PM 관련 로직)](https://sources.debian.org/src/linux/7.2.14-1/drivers/gpu/drm/amd/amdgpu/amdgpu_dma_buf.c)
- [NVIDIA NCCL 문서: Environment Variables(NCCL_P2P_DIRECT_DISABLE 등)](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html)
- [Vulkan 문서: VK_EXT_external_memory_dma_buf](https://docs.vulkan.org/refpages/latest/refpages/source/VK_EXT_external_memory_dma_buf.html)
- [llama.cpp 문서: multi-gpu와 NCCL build 옵션](https://github.com/ggml-org/llama.cpp/blob/master/docs/multi-gpu.md)
- [HetCCL 논문(arXiv): NCCL API 유지 기반 heterogeneous GPU 통신](https://arxiv.org/abs/2601.22585)
- [이전 글: gputaskman으로 프로세스 단위 VRAM 누수 재현](https://daewooki.github.io/posts/gputaskman-vram-snapshot-diff-patterns/)
- [이전 글: LoRA/QLoRA 파인튜닝에서 VRAM 한계 다루기](https://daewooki.github.io/posts/2026-4-loraqlora-vram-1/)

[^1]: <https://www.tomshardware.com/pc-components/gpus/devs-open-source-program-lets-nvidia-and-amd-gpus-share-vram-directly-in-one-pc-rtx-3080-and-radeon-rx-6800-xt-train-an-ai-model-20-percent-faster-by-skipping-system-ram-using-vramshare>
[^2]: <https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html>
[^3]: <https://github.com/Cinderella-Man/vramshare/blob/main/README.md>
[^4]: <https://www.kernel.org/doc/html/latest/driver-api/dma-buf.html>
[^5]: <https://docs.vulkan.org/refpages/latest/refpages/source/VK_EXT_external_memory_dma_buf.html>
[^6]: <https://github.com/Cinderella-Man/vramshare/blob/main/docs/guide.md>
[^7]: <https://github.itlym.cn/Cinderella-Man/vramshare/blob/main/docs/volta-dmabuf.md>
[^8]: <https://github.itlym.cn/Cinderella-Man/vramshare/blob/main/docs/amd.md>
[^9]: <https://sources.debian.org/src/linux/7.2.14-1/drivers/gpu/drm/amd/amdgpu/amdgpu_dma_buf.c>
[^10]: <https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus/blob/main/docs/procedure.md>
[^11]: <https://github.itlym.cn/Cinderella-Man/vramshare/blob/main/docs/cuda-layer.md>
[^12]: <https://github.com/ggml-org/llama.cpp/blob/master/docs/multi-gpu.md>
[^13]: <https://github.com/Cinderella-Man/vramshare>
[^14]: <https://github.itlym.cn/Cinderella-Man/vramshare/blob/main/tools/amd/park/vramshare_park.py>
[^15]: <https://kernel.org/doc/html/next/driver-api/dma-buf.html>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
