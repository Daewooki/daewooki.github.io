---
title: "Aurora Silicon 이후: Apple Silicon Linux 전력·GPU wake-up 계측 루틴"
description: "idle/스크린-idle/비디오/외부 모니터를 분리하고, GPU IRQ·디스플레이·슬립 전이를 실측으로 회귀 검증하는 루틴"
date: 2026-12-31 09:10:14 +0900
categories: ["Hardware", "AppleSilicon"]
tags: ["apple-silicon", "linux-power", "gpu-wakeups", "measurement", "ftrace", "aurora-silicon"]
render_with_liquid: false
---

Aurora Silicon이 2026년 12월 22일 Beta를 공개한 뒤, 배터리 수명 개선과 함께 “GPU wake-up 99.8% 감소” 같은 수치가 빠르게 퍼지고 있습니다. Beta 공지 자체가 2026-12-22로 박혀 있고, 지원 칩 범위를 M1~M6까지로 명시합니다.[^1]

문제는 수치가 진짜냐 가짜냐를 넘어, 같은 패치 묶음을 다른 기종/다른 커널/다른 compositor로 옮길 때 무엇이 깨졌는지를 잡아낼 계측 프레임이 없으면 논의가 금방 감정싸움으로 번진다는 점입니다. Aurora 쪽에서 공개한 M4 Max 측정 글도 ‘전부 방전 테스트’가 아니라 **배터리 센서(power_now)와 SMC rail을 2Hz로 12초 윈도우**에서 읽고, 안정화 후 평균 전력을 Wh로 나눠 시간으로 환산한 구조입니다.[^2]

따라서 여기서 필요한 건 “내 환경에서 몇 시간 간다”보다 아래 3가지를 동시에 만족하는 루틴입니다.

- 워크로드를 쪼개서 비교한다: static idle, screen-idle, windowed video, browser video, 외부 모니터/독 등
- 관측 대상을 분리한다: 배터리 전력, GPU wake-up(IRQ), 디스플레이 파이프/DPMS, suspend/resume 전이
- 패치 묶음을 한 번에 적용해도 회귀를 잡는다: 실행 가능한 체크리스트와 자동 비교

Aurora가 공개한 수치 자체는 참고 자료로만 두고, 같은 스타일의 계측을 재현 가능한 형태로 만드는 데 집중합니다.

## “GPU wake-up 99.8% 감소”를 수치가 아니라 구조로 이해하기
Aurora 측정 글에서 GPU wake-up은 “GPU가 CPU를 인터럽트하는 횟수(IRQ/s)”로 정의돼 있고, 예시로 windowed video에서 242/s → 0.6/s를 언급합니다.[^2]

여기서 중요한 포인트는 두 가지입니다.

첫째, GPU wake-up을 전력과 같은 층위로 보지 않는 게 좋습니다. 전력은 결과이고, wake-up은 원인(중 하나)입니다. wake-up이 줄어도 백라이트가 먹는 전력은 그대로일 수 있고, 반대로 wake-up이 많아도 전력은 낮을 수 있습니다. 실제로 Aurora 글은 “이제 idle에서는 화면이 가장 큰 비용”이라는 식으로 해석을 붙입니다.[^2]

둘째, “GPU wake-up”을 사용자 공간의 repaint 빈도와 동일시하면 망합니다. 같은 60fps video라도 (a) compositor가 매 프레임을 GPU로 blit하느냐, (b) 디스플레이 하드웨어가 underlay/overlay plane으로 받아서 GPU를 안 깨우느냐에 따라 IRQ 패턴이 완전히 달라집니다. Aurora가 windowed mpv에서 투명 hole + NV12 underlay plane으로 DCP가 스케일링하도록 바꿨다고 설명하는 대목이 이 지점입니다.[^2]

이 글에서 목표로 삼을 것은 “242→0.6이 되게 만들기”가 아니라, 어떤 패치 조합이 들어가면 **IRQ/s가 어느 워크로드에서 왜 변했는지**를 잡아내는 계측 루틴입니다.

## 워크로드를 쪼개지 않으면 전력 최적화가 항상 성공한 것처럼 보인다
워크로드 분리는 단순합니다. 그런데 실제 측정 단계로 들어가면, 분리 기준이 흔들리면서 비교가 무의미해지는 경우가 많습니다.

Aurora 측정 글이 제시하는 워크로드는 적어도 아래 축을 구분합니다.

- Static idle: 화면 켠 채로 아무것도 안 함(“Screen on, doing nothing”)[^2]
- Active desktop: 창/메뉴 업데이트(“Light desktop use”)[^2]
- Windowed video: mpv 1080p60[^2]
- Browser video: 브라우저 1080p60[^2]
- Nonstop scrolling: 120fps 스크롤[^2]

여기서 커뮤니티 재현이 자주 실패하는 구간이 2개 있습니다.

### 1) idle과 screen-idle을 혼동한다
- idle: 시스템이 유휴인 상태(백그라운드 타이머/폴링/IRQ 포함)
- screen-idle: 화면이 켜져 있으나 정적 프레임(또는 낮은 refresh)로 유지

Aurora 글은 DPMS off(화면 꺼짐) 상태에서 “awake + Wi-Fi”가 1.05W라고 별도로 적고, 화면을 켜면 약 1.35W가 더해진다고 설명합니다.[^2]

즉, 화면이 켜져 있는지, backlight가 얼마인지, refresh rate가 얼마인지가 섞이면 최적화가 “idle 최적화”인지 “디스플레이 최적화”인지 구분이 사라집니다.

### 2) video를 “재생한다”로만 정의하면 compositor 차이가 전부를 덮는다
- fullscreen video
- windowed video
- windowed video + subtitles
- windowed video + 다른 창 위로 오버레이(알림, IME 후보창)

이 중 어떤 조합에서는 hardware underlay가 깨지고 다시 GPU composition으로 돌아갑니다. 그래서 “video 재생” 하나로 묶으면, GPU wake-up 회귀가 어디서 터졌는지 추적이 안 됩니다.

이 글의 루틴은 video를 최소 2개로 나눕니다.

- windowed mpv (가능하면 NV12/zero-copy 경로를 유지)
- browser video (브라우저/Wayland stack이 얼마나 잘 plane을 쓰는지 확인)

## 관측해야 할 신호를 먼저 정하고, 그 다음에 도구를 고른다
Apple Silicon Linux에서 “전력 최적화”를 얘기할 때, 관측 신호를 섞으면 답이 없습니다. 최소한 아래 4종을 분리해 기록해야 합니다.

1) 배터리 전력(power_now)
2) GPU wake-up의 대용치(IRQ/s)
3) 디스플레이 연결/DPMS/refresh 관련 상태
4) suspend/resume 전이 로그(성공/실패/지연)

### 배터리 전력: /sys/class/power_supply/*/power_now
Linux는 power_supply sysfs 인터페이스를 표준으로 갖고 있고, power_now/energy_now 같은 파일이 핵심입니다.[^3]

Aurora 측정도 배터리의 power_now를 직접 읽는다고 적습니다.[^2]

다만 현실에서는 다음 함정이 자주 나옵니다.

- 노트북마다 배터리 노드 이름이 다릅니다(BAT0, macsmc-battery 등)
- power_now가 내부적으로 smoothing 되는 경우가 있어 짧은 구간 평균이 왜곡될 수 있습니다[^4]

그래서 루틴은 ‘노드 자동 탐지 + 짧은 윈도우(12초) + 반복 측정 + 중앙값/최소값 기록’으로 갑니다.

### GPU wake-up: /proc/interrupts에서 GPU 관련 IRQ 라인을 샘플링
Aurora 글이 GPU wake-up을 “mailbox-recv IRQ 카운터”로 제시하는 것 자체가 좋은 힌트입니다.[^2]

핵심은 두 가지입니다.

- GPU가 항상 같은 인터럽트 이름으로 보이진 않습니다.
- IRQ/s는 GPU 내부 wake-up의 완전한 정의가 아닙니다. 그래도 회귀 감지에는 강합니다.

그래서 정답을 “완벽한 wake-up”으로 잡기보다, “같은 커널/같은 드라이버에서 비교 가능한 proxy”로 둡니다.

### 디스플레이 상태: DRM connector sysfs + DPMS 제어 기록
외부 모니터/독은 전력/IRQ 패턴을 크게 바꿉니다. 그래서 워크로드 분리의 기준에 “연결 상태”가 들어가야 합니다.

- /sys/class/drm/*/status 로 connected/disconnected를 기록
- wlroots 계열(Hyprland 등)이면 dpms on/off를 커맨드로 강제하고, 그 시점을 로그에 남깁니다

### suspend/resume: tracefs(power tracepoint) + journalctl
suspend/resume은 “되냐/안 되냐”도 중요하지만, 전이 과정에서 어떤 phase가 늘어졌는지가 회귀 포인트가 됩니다.

Linux 커널은 power trace event를 문서화하고 있고, cpuidle/cpufreq/suspend 같은 전이를 tracepoint로 뽑을 수 있다고 설명합니다.[^5]

실제로 suspend/resume 세부 phase를 ftrace로 뽑아 timeline을 만들기 위한 스크립트(analyze_suspend.py, sleepgraph.py)가 커널 트리 안에 존재합니다.[^6]

이 루틴은 (a) 운영 로그(journalctl)와 (b) tracefs 이벤트를 함께 남겨서 “전이 성공/실패 + 전이 패턴”을 같이 봅니다.

## 계측 환경을 고정하지 않으면 패치가 아니라 날씨를 측정하게 된다
Aurora 측정 글은 설정을 구체적으로 박아 둡니다. 예를 들어 내부 mini-LED 디스플레이 밝기를 bl=30/1000으로 고정했다고 명시합니다.[^2]

또한 “매 테스트 안정화 후 배터리 센서와 SMC rail을 2Hz로 12초 윈도우에서 읽었다”고 적습니다.[^2]

재현 루틴에서도 최소한 아래는 고정해야 합니다.

- 화면 밝기(가능하면 raw 단계, 예: apple-panel-bl 같은 값)
- 키보드 백라이트
- refresh rate(60/120)
- 전원 프로파일(governor)
- Wi-Fi on/off(최소한 on/off는 고정)
- 외부 모니터 연결 여부
- compositor 종류(GNOME/KDE/Hyprland)

여기서 “powertop를 켜서 튜닝한다”는 접근은 계측 루틴과 분리하는 게 낫습니다. powertop는 문제 진단에 유용하지만, auto-tune은 시스템 상태를 바꿔 버립니다. powertop 자체가 power 진단 도구라는 건 manpage에서도 분명히 말합니다.[^7]

루틴은 ‘측정’과 ‘튜닝’을 분리합니다.

## 12초 윈도우 2Hz 샘플러: 그대로 재현 가능한 최소 도구 세트
Aurora가 사용한 방식(2Hz, 12초, 안정화 후 측정)을 그대로 가져오면 커뮤니티 비교가 쉬워집니다.[^2]

아래 코드는 “실제로 돌아가는” 수준을 목표로 합니다.

- Python 3.11+ (표준 라이브러리만 사용)
- root 권한은 가능하면 최소화(필요할 때만 sudo)

디렉터리 구조는 이렇게 둡니다.

```text
powerlab/
  tools/
    sample_power.py
    sample_irqs.py
    probe_env.sh
  scenarios/
    idle.sh
    dpms_off.sh
    video_mpv_window.sh
    external_monitor_probe.sh
  run_suite.sh
  out/
```

### 1) 배터리 power_now 샘플러 (tools/sample_power.py)

```python
#!/usr/bin/env python3
import argparse
import glob
import os
import statistics
import time
from pathlib import Path

def read_int(p: Path) -> int:
    return int(p.read_text().strip())

def find_battery_power_now() -> Path:
    # 1) Apple Silicon 계열에서 자주 보이는 이름 우선
    candidates = []
    for p in glob.glob("/sys/class/power_supply/*"):
        pp = Path(p)
        t = (pp / "type")
        if not t.exists():
            continue
        if t.read_text().strip() != "Battery":
            continue
        pn = pp / "power_now"
        if pn.exists():
            candidates.append(pn)

    # name 힌트
    for pn in candidates:
        if "macsmc" in str(pn) or "battery" in str(pn):
            return pn

    if candidates:
        return candidates[0]

    raise RuntimeError("Battery power_now node not found under /sys/class/power_supply")

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--hz", type=float, default=2.0)
    ap.add_argument("--seconds", type=float, default=12.0)
    ap.add_argument("--node", type=str, default="")
    args = ap.parse_args()

    node = Path(args.node) if args.node else find_battery_power_now()
    interval = 1.0 / args.hz

    samples_uw = []
    t0 = time.time()
    while True:
        now = time.time()
        if now - t0 >= args.seconds:
            break
        samples_uw.append(read_int(node))
        time.sleep(interval)

    # µW -> W
    samples_w = [x / 1_000_000 for x in samples_uw]

    out = {
        "node": str(node),
        "hz": args.hz,
        "seconds": args.seconds,
        "n": len(samples_w),
        "mean_w": sum(samples_w) / len(samples_w),
        "median_w": statistics.median(samples_w),
        "min_w": min(samples_w),
        "max_w": max(samples_w),
        "stdev_w": statistics.pstdev(samples_w),
    }

    # JSON을 예쁘게 찍고 싶으면 jq에 넘기는 쪽이 낫습니다.
    import json
    print(json.dumps(out, indent=2, sort_keys=True))

if __name__ == "__main__":
    main()
```

실행 예시는 이렇게 잡습니다.

```bash
cd powerlab
python3 tools/sample_power.py --hz 2 --seconds 12 | jq
```

예상 출력 형태(값은 환경마다 다릅니다).

```json
{
  "hz": 2.0,
  "max_w": 3.12,
  "mean_w": 3.04,
  "median_w": 3.03,
  "min_w": 2.98,
  "n": 24,
  "node": "/sys/class/power_supply/macsmc-battery/power_now",
  "seconds": 12.0,
  "stdev_w": 0.03
}
```

여기서 mean/median/min을 같이 기록하는 이유는 짧은 윈도우에서 생기는 센서 흔들림을 ‘한 숫자’로 덮어버리면 회귀를 놓치기 때문입니다. 또한 일부 장치에서는 배터리 power_now가 smoothing 될 수 있다는 관찰이 있습니다.[^4]

### 2) GPU IRQ/s 샘플러 (tools/sample_irqs.py)

Aurora가 제시한 wake-up 정의가 GPU IRQ 카운터 기반이므로, 이 방식으로 회귀를 잡는 게 빠릅니다.[^2]

```python
#!/usr/bin/env python3
import argparse
import re
import time
from pathlib import Path

def read_proc_interrupts() -> str:
    return Path("/proc/interrupts").read_text(errors="replace")

def parse_irq_counts(txt: str, pattern: re.Pattern):
    # /proc/interrupts format은 아키텍처마다 조금씩 다르지만,
    # 공통적으로 '설명 문자열'이 라인 끝에 붙습니다.
    hits = {}
    for line in txt.splitlines():
        if not pattern.search(line):
            continue
        # 숫자 카운터는 cpu별로 여러 개가 나열됩니다.
        parts = line.split()
        # 예: "123:  10  20  30  name" 형태를 가정
        # 앞쪽에서 ':'로 끝나는 토큰을 찾고, 그 다음 숫자들을 합산
        try:
            idx = next(i for i,p in enumerate(parts) if p.endswith(":"))
        except StopIteration:
            continue
        counts = []
        for p in parts[idx+1:]:
            if p.isdigit():
                counts.append(int(p))
            else:
                break
        hits[line.strip()] = sum(counts)
    return hits

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--grep", type=str, default=r"mailbox-recv|drm_aurora|drm_asahi|gpu")
    ap.add_argument("--seconds", type=float, default=12.0)
    args = ap.parse_args()

    pat = re.compile(args.grep)

    t0 = time.time()
    a = parse_irq_counts(read_proc_interrupts(), pat)
    time.sleep(args.seconds)
    b = parse_irq_counts(read_proc_interrupts(), pat)
    t1 = time.time()

    dt = t1 - t0
    out = []
    for k, cb in b.items():
        ca = a.get(k)
        if ca is None:
            continue
        out.append({
            "line": k,
            "delta": cb - ca,
            "per_sec": (cb - ca) / dt,
        })

    out.sort(key=lambda x: x["per_sec"], reverse=True)

    import json
    print(json.dumps({"seconds": dt, "matches": out}, indent=2))

if __name__ == "__main__":
    main()
```

실행 예시:

```bash
python3 tools/sample_irqs.py --seconds 12 | jq
```

이 스크립트는 “GPU wake-up”을 **IRQ proxy**로 봅니다. Aurora 글도 같은 방식으로 “mailbox-recv GPU IRQ counters”를 함께 샘플링했다고 명시합니다.[^2]

### 3) 환경 스냅샷 (tools/probe_env.sh)

전력 회귀는 생각보다 자주 “패치”가 아니라 “세팅”에서 나옵니다. 특히 Beta 단계에서는 더 그렇습니다. Aurora도 Beta 공지에서 버그/회귀 가능성을 전면에 깔고 있습니다.[^1]

그래서 측정 결과 디렉터리에 ‘환경’ 텍스트를 같이 떨어뜨립니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

out_dir="${1:-out}"
mkdir -p "$out_dir"

{
  echo "=== date ==="
  date -Is
  echo

  echo "=== uname ==="
  uname -a
  echo

  echo "=== cmdline ==="
  cat /proc/cmdline || true
  echo

  echo "=== power_supply nodes ==="
  for d in /sys/class/power_supply/*; do
    [ -f "$d/type" ] || continue
    echo "--- $d ---"
    cat "$d/type" || true
    ls -1 "$d" | sed 's/^/  /'
  done
  echo

  echo "=== drm connectors ==="
  for s in /sys/class/drm/*/status; do
    echo "$s: $(cat "$s" 2>/dev/null || true)"
  done
  echo

  echo "=== cpu freq drivers ==="
  grep -R . /sys/devices/system/cpu/cpufreq/policy*/scaling_driver 2>/dev/null || true
  echo
} > "$out_dir/env.txt"
```

## 시나리오 러너: idle / DPMS off / windowed mpv / 외부 모니터
시나리오의 목표는 “사람이 보기엔 같은 상태”가 아니라, **측정 가능하게 동일한 상태**로 만드는 것입니다.

중요한 룰 두 개만 지키면 됩니다.

- 각 시나리오마다 settle time을 둔다(예: 15~30초)
- 측정 윈도우는 짧게 유지하되(12초), 반복 측정해 분포를 본다

### scenarios/idle.sh

```bash
#!/usr/bin/env bash
set -euo pipefail

# idle 측정 중에는 불필요한 출력/애니메이션을 줄이는 게 좋습니다.
# 단, 시스템 상태를 바꾸는 튜닝(예: powertop --auto-tune)은 이 루틴 밖에서 합니다.

sleep 1
```

### scenarios/dpms_off.sh (wlroots/Hyprland 가정)

Aurora 측정 글은 DPMS off 상태 전력을 별도 언급합니다.[^2]

환경에 따라 DPMS 제어는 달라지므로 “가능하면”만 자동화합니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

if command -v hyprctl >/dev/null 2>&1; then
  # Hyprland: dpms off
  hyprctl dispatch dpms off
  sleep 3
  exit 0
fi

# 다른 compositor는 여기서 확실한 공통 제어가 어렵습니다.
# 최소한 실패해도 시나리오가 죽지 않도록 둡니다.
exit 0
```

### scenarios/video_mpv_window.sh
Aurora 예시는 mpv 1080p60 windowed video입니다.[^2]

현실적으로 “정확히 1080p60 + 같은 코덱 + 같은 hwdec”를 강제하려면 준비물이 늘어납니다. 대신, 다음 원칙만 지킵니다.

- local 파일(네트워크 변수 제거)
- windowed 재생(plane/offload 조건 확인)
- 일정 시간 재생 유지

```bash
#!/usr/bin/env bash
set -euo pipefail

video="${1:-/var/tmp/test-1080p60.mp4}"

if [ ! -f "$video" ]; then
  echo "video file not found: $video" >&2
  echo "prepare a local 1080p60 file first" >&2
  exit 1
fi

# mpv는 환경마다 hwdec 옵션이 다를 수 있습니다.
# 일단 --hwdec=auto로 두고, 실측(IRQ/전력)으로 경로가 바뀌었는지 판단합니다.
mpv \
  --no-terminal \
  --geometry=50%:50% \
  --loop \
  --hwdec=auto \
  --mute \
  "$video" &

pid=$!

# 워크로드 안정화
sleep 20

# 측정 윈도우 동안 유지한 뒤 종료
sleep 20
kill "$pid" || true
wait "$pid" 2>/dev/null || true
```

### scenarios/external_monitor_probe.sh
외부 모니터 자체는 자동으로 “연결”할 수 없으니, 연결 상태를 기록하고 워크로드 라벨로만 씁니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

for s in /sys/class/drm/*/status; do
  conn=$(basename "$(dirname "$s")")
  st=$(cat "$s" 2>/dev/null || echo "?")
  echo "$conn $st"
done
```

## run_suite.sh: 측정 실행, 결과를 CSV/JSON으로 남기기
측정은 (1) 환경 스냅샷, (2) 시나리오 실행, (3) settle, (4) 12초 power/IRQ 측정, (5) 결과 저장 순서로 갑니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

out_dir="out/$(date -Is | tr ':' '_')"
mkdir -p "$out_dir"

echo "[1/5] snapshot"
bash tools/probe_env.sh "$out_dir"

measure_once() {
  local label="$1"
  shift

  echo "=== $label ===" | tee -a "$out_dir/summary.txt"

  # scenario
  "$@" > "$out_dir/${label}.scenario.log" 2>&1 || true

  # settle
  sleep 15

  # power
  python3 tools/sample_power.py --hz 2 --seconds 12 > "$out_dir/${label}.power.json"

  # irqs
  python3 tools/sample_irqs.py --seconds 12 > "$out_dir/${label}.irqs.json"

  # 요약(사람이 빠르게 보기)
  jq -r '"power_mean_w=\(.mean_w) power_median_w=\(.median_w) power_min_w=\(.min_w)"' \
    "$out_dir/${label}.power.json" | tee -a "$out_dir/summary.txt"

  jq -r '.matches[0] | "top_irq_per_sec=\(.per_sec)"' \
    "$out_dir/${label}.irqs.json" | tee -a "$out_dir/summary.txt" || true

  echo | tee -a "$out_dir/summary.txt"
}

measure_once "idle" bash scenarios/idle.sh
measure_once "dpms_off" bash scenarios/dpms_off.sh
measure_once "video_mpv_window" bash scenarios/video_mpv_window.sh

bash scenarios/external_monitor_probe.sh > "$out_dir/drm_status.txt"

echo "done: $out_dir"
```

이 정도만 해도, 패치 번들 전/후를 비교할 때 다음 질문에 답할 수 있습니다.

- static idle에서 전력이 내려갔나, 아니면 video에서만 내려갔나?
- 전력 변화와 GPU IRQ/s 변화가 같이 움직였나?
- DPMS off에서 전력 floor가 어디까지 내려가나?

Aurora 글이 실제로 “DPMS off는 1.05W, 화면 켜면 +1.35W”처럼 floor 분석을 붙이는 이유가 여기에 있습니다.[^2]

## GPU wake-up을 IRQ/s로 재현할 때의 함정과 보정
Aurora가 GPU wake-up을 IRQ/s로 정의한 건 실무적으로 좋은 선택입니다. 커널/드라이버가 달라도 /proc/interrupts는 대부분 남고, 회귀가 발생하면 ‘갑자기 튄다’는 형태로 보입니다.

하지만 그대로 믿으면 위험한 지점이 있습니다.

### 1) “GPU IRQ” 라인이 무엇인지 환경마다 다르다
Aurora 예시는 `28a600000.mailbox-recv` 라인을 직접 보여줍니다.[^2]

다른 기종/다른 드라이버에서는 이름이 바뀔 수 있습니다. 그래서 루틴에서는 정규식 매칭으로 후보를 여러 개 잡고, 상위 per_sec를 출력합니다.

실제로는 측정 대상 패키지에 “이 기종에서의 GPU IRQ 라벨”을 적어두는 게 가장 깔끔합니다.

- 예: `GPU_IRQ_GREP='28a600000.mailbox-recv'`

### 2) IRQ/s가 0이 된다고 해서 GPU가 완전히 꺼졌다는 뜻은 아니다
IRQ는 CPU를 깨우는 이벤트입니다. GPU 내부에서 클럭이 살아 있거나, 디스플레이 쪽에서 파이프를 유지하는 비용은 IRQ만으로 알 수 없습니다.

그래서 이 루틴은 항상 power_now와 같이 봅니다. Aurora 글도 GPU wake-up 표와 함께 배터리 power_now, board total(PSTR), rail(PHPC/PSVR/PMVC 등)을 같이 놓습니다.[^2]

즉, 실제 회귀 체크는 아래 조합으로 합니다.

- power_mean_w가 올라가는데 IRQ/s도 같이 오르면: compositor/plane 경로 회귀 가능성
- power_mean_w가 올라가는데 IRQ/s는 그대로면: backlight/refresh/외부 모니터/메모리 패브릭 쪽 회귀 가능성
- IRQ/s만 올랐는데 power가 그대로면: ‘깨우긴 하는데 비용은 작다’거나, 센서 스무딩/윈도우 문제일 수 있음

### 3) 짧은 윈도우는 좋은데, 안정화(settle)가 없으면 독이 된다
Aurora도 “각 워크로드가 settle된 뒤 샘플링”했다고 못 박습니다.[^2]

12초 윈도우 자체는 짧습니다. 대신 아래를 지켜야 합니다.

- 시나리오 시작 직후 10~30초는 버린다
- 같은 시나리오를 5번 반복하고 median/min/max를 같이 본다

배터리 센서가 smoothing 되는 사례가 있다는 점을 감안하면, 단발 12초 결과만으로 퍼센트를 확정하는 건 피하는 게 낫습니다.[^4]

## 디스플레이/슬립 전이를 관측하는 루틴: tracefs + sleepgraph
전력 최적화가 어느 정도 자리 잡으면, 마지막으로 남는 회귀가 “잠들었다가 깨어나는 것”과 “외부 모니터 연결 시 이상 소비”입니다.

Aurora 쪽도 deep sleep을 강하게 푸시합니다. Beta 공지에서도 “real deep sleep”을 주요 기능으로 넣고, Neo에서 lid closed deep sleep이 약 0.05W라고 강조합니다.[^1]

이 영역은 단순 전력 숫자보다 상태 전이를 같이 봐야 합니다.

### 1) journalctl 기반의 1차 판정
가장 싸고 빠른 방식입니다.

```bash
journalctl -k -b | grep -E "PM: suspend|PM: resume|suspend|resume" | tail -n 200
```

성공/실패/리부트 여부는 대개 여기서 1차로 잡힙니다.

### 2) tracefs(power tracepoint)로 전이 이벤트를 남기기
Linux 커널 문서는 power trace event가 suspend(S-state), cpuidle(C-state), cpufreq(P-state) 전이를 캡처한다고 설명합니다.[^5]

tracefs가 켜져 있다면(대부분 `/sys/kernel/tracing`), 다음처럼 이벤트를 켜고 trace를 덤프할 수 있습니다.

```bash
sudo -s
cd /sys/kernel/tracing

# 전체 초기화
echo 0 > tracing_on
echo > trace

# power 관련 이벤트 켜기
echo 1 > events/power/enable

# 필요하면 더 세분화해서 켭니다.
# 예: echo 1 > events/power/suspend_resume/enable

echo 1 > tracing_on

# 자동 wake를 걸어둔 뒤 suspend (20초 후 wake)
rtcwake -m mem -s 20

echo 0 > tracing_on
cat trace > /var/tmp/trace-power.txt
```

이 방식의 장점은 “전이 자체가 일어났는지”를 이벤트로 남긴다는 점입니다. 단점은, 커널/플랫폼에 따라 suspend 중 tracing이 제약될 수 있고, 너무 많은 이벤트를 켜면 오버헤드가 생깁니다.

### 3) sleepgraph(커널 tools)로 timeline을 뽑기
커널 트리에는 suspend/resume ftrace 로그를 파싱해 타임라인을 그리는 스크립트가 존재합니다.[^8]

배포판에 따라 패키지로 들어오지 않을 수 있으니, 보통은 커널 소스에서 `tools/power/pm-graph/`를 꺼내 씁니다.

이건 “깊게” 파고들 때 쓰는 도구입니다. 이번 계측 루틴에서는 다음 정도만 정리해도 충분합니다.

- suspend 시간이 갑자기 늘었는지
- 특정 device phase(noirq/freezer 등)에서 멈추는지
- 외부 모니터/독 연결 상태에서만 특정 phase가 늘어지는지

## 패치 묶음 적용 시 회귀를 잡는 실측 체크리스트
Aurora 쪽의 변화는 ‘커널 한 군데’가 아닙니다. 공개된 M4 Max 측정 글은 18 battery fixes + GPU driver + desktop 작업의 결합이라고 명시합니다.[^2]

또한 같은 페이지의 changelog에는 여러 레이어의 PR이 열려 있거나(OPEN), 일부는 MERGED로 표시돼 있습니다.[^2]

그래서 패치 묶음을 가져다 쓰려면, 다음 체크리스트가 없으면 회귀를 ‘어쩔 수 없는 것’으로 처리하게 됩니다.

### A. 측정 전 고정(필수)
- 배터리 전원에서 측정(충전기/독 제거)
- 화면 밝기 고정(가능하면 raw 단계로)
- refresh rate 고정(60/120 중 하나)
- Wi-Fi 상태 고정(on/off 중 택1)
- 외부 모니터 연결 여부 고정(연결/미연결 중 택1)
- compositor 고정

Aurora도 “배터리에서, Wi-Fi on, 매우 낮은 밝기, 키보드 라이트 off” 같은 조건을 명시합니다.[^2]

### B. 워크로드 4종 최소 세트(권장)
1) static idle(화면 on)
2) DPMS off(화면 off, awake)
3) windowed mpv video
4) 외부 모니터 연결 상태에서 1)~3) 반복(가능하면)

Aurora 글에서 windowed mpv는 GPU IRQ/s를 극적으로 바꾸는 대표 워크로드입니다.[^2]

### C. 기록물(없으면 재현 불가)
- env.txt (uname, cmdline, power_supply 노드)
- 각 시나리오별 power.json
- 각 시나리오별 irqs.json
- drm_status.txt
- (선택) journalctl -k 일부, trace-power.txt

### D. 회귀 판정 규칙(숫자보다 패턴)
- static idle에서 power_mean_w가 올라갔다면: 가장 먼저 밝기/refresh/외부 모니터/백그라운드 폴링을 의심
- windowed mpv에서 IRQ/s가 튀었다면: plane/offload 경로 회귀 가능성이 큼
- DPMS off에서 power floor가 올라갔다면: 화면이 진짜로 꺼졌는지부터 확인(커맨드는 성공했는데 실제로는 on인 경우가 흔함)

Aurora가 windowed video에서 “GPU가 프레임마다 copy하던 것을, 디스플레이 하드웨어 underlay로 돌렸다”고 설명하는 부분이 바로 2번 회귀의 전형입니다.[^2]

### E. 패치 묶음이 커질수록 ‘부분 롤백’이 가능해야 한다
Aurora-feed changelog처럼 PR 단위로 변화가 추적되는 환경이라면, 묶음의 절반을 빼고 다시 측정하는 식으로 원인 범위를 줄일 수 있습니다.[^2]

실무적으로는 다음 단위로 쪼개는 게 비용 대비 효율이 좋습니다.

- 디스플레이(DCP/DRM) 계열
- GPU kernel driver / Mesa
- compositor(특히 damage tracking, overlay promotion)
- 백그라운드 daemon 폴링(키보드 라이트, 센서, uhid 등)

Aurora-feed changelog에도 kbd-light polling 주기 같은 배경 폴링 이슈가 PR로 올라와 있는 게 보입니다.[^2]

## 숫자 해석에서 자주 터지는 문제들
마지막으로, “내가 재현 못 했으니 거짓이다” 또는 “재현했으니 내 환경에 그대로 적용하면 된다” 둘 다 위험합니다.

### 1) power_now는 ‘진짜 순간 전력’이 아닐 수 있다
배터리 power_now가 smoothing 되는 관찰이 있고, 이를 역으로 복구하는 시도도 있습니다.[^4]

그래서 회귀 체크에서는

- 동일한 윈도우/동일한 샘플링으로 비교
- 반복 측정 후 median/min로 판단

이 두 가지가 핵심입니다.

### 2) 12초 윈도우는 벤치마크가 아니라 회귀 센서에 가깝다
Aurora가 2Hz, 12초 윈도우로 측정했다고 명시한 건, 실무적으로 “시간을 너무 쓰지 말고 빠르게 반복하라”는 의미에 가깝습니다.[^2]

따라서 장시간 배터리 테스트(실사용)와 동일시하면 안 됩니다. 다만 패치 번들의 회귀 감지에는 아주 잘 맞습니다.

### 3) 외부 모니터는 디스플레이 파이프뿐 아니라 전원 레일까지 흔든다
독/HDMI/DP 변환기/USB4 터널링은 그 자체로 rail을 먹습니다. Aurora-feed는 HDMI 포트 전력 같은 세부 항목도 언급합니다.[^2]

그래서 외부 모니터 워크로드는 “옵션”이 아니라, 가능하면 필수에 가깝습니다. 특히 ‘video + 외부 모니터’는 underlay/overlay 조건이 깨지기 쉬운 조합이라 GPU IRQ 회귀가 잘 드러납니다.

### 4) Beta 단계에서는 회귀가 정상이다
Aurora는 Beta 공지에서 버그/회귀 가능성을 명시하고, 일부 기능은 하드웨어 검증 보드 상태에 따라 빠질 수 있다고 경고합니다.[^1]

그러니 “한 번 측정해서 결론”이 아니라, 같은 루틴으로 반복해 추세를 보는 쪽이 안전합니다.

## 정리
Aurora Silicon의 “GPU wake-up 99.8% 감소”는 숫자 자체보다, (1) 워크로드를 세분화하고, (2) GPU IRQ/s 같은 proxy를 정의해 반복 측정하며, (3) 디스플레이/슬립 전이를 함께 관측하는 방식이 재사용 가능한 자산입니다. Aurora가 측정 조건(2Hz, 12초 윈도우, settle 후 샘플링)과 GPU wake-up의 정의를 공개한 덕분에, 커뮤니티가 같은 프레임으로 회귀를 잡을 수 있는 길이 열렸습니다.[^2]

결국 배터리 개선은 벤치마크 그래프가 아니라, “어느 워크로드에서 어떤 전이/IRQ 패턴이 바뀌었는지”를 실측으로 고정해두는 쪽이 더 오래 갑니다.

## 참고 자료
- [The Aurora Beta is here](https://aurorasilicon.org/blog/aurora-beta/)
- [Hello World, Hello Neo ft. Linux](https://aurorasilicon.org/blog/hello-neo/)
- [M4 Max on Linux: up to 2.8× the battery life](https://axxzywastaken.github.io/aurora-feed/)
- [Aurora Silicon Download 문서](https://aurorasilicon.org/docs/download/)
- [Subsystem Trace Points: power (Linux Kernel documentation)](https://origin.kernel.org/doc/html/v6.11/trace/events-power.html)
- [powertop(8) — Arch manual pages](https://man.archlinux.org/man/powertop.8.en)
- [Linux sysfs power_supply ABI 문서](https://github.com/torvalds/linux/blob/master/Documentation/ABI/testing/sysfs-class-power)
- [Recovering real-time battery power readings on Linux](https://www.amas.sh/power-readings-desmoothed)
- [Open-source Linux project nearly triples battery life on M4 Max MacBook Pro (Tom's Hardware)](https://www.tomshardware.com/software/linux/open-source-linux-on-mac-project-claims-1-5-2-8x-battery-life-improvement-on-m4-max-macs-aurora-silicon-linux-found-the-biggest-gains-from-dropping-gpu-wakes-by-99-8-percent)

[^1]: <https://aurorasilicon.org/blog/aurora-beta/>
[^2]: <https://axxzywastaken.github.io/aurora-feed/>
[^3]: <https://github.com/torvalds/linux/blob/master/Documentation/ABI/testing/sysfs-class-power>
[^4]: <https://www.amas.sh/power-readings-desmoothed>
[^5]: <https://origin.kernel.org/doc/html/v6.11/trace/events-power.html>
[^6]: <https://kernel.googlesource.com/pub/scm/linux/kernel/git/jesper/cris/%2B/refs/heads/linux-next/scripts/analyze_suspend.py>
[^7]: <https://man.archlinux.org/man/powertop.8.en>
[^8]: <https://code.googlesource.com/linux/torvalds/linux/%2B/68ff4a3ccda9f98c74f23c70c8c7c581f9eee931/tools/power/pm-graph/sleepgraph.py>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
