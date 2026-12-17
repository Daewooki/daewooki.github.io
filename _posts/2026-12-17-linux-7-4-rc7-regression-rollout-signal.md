---
title: "Linux 7.4-rc7이 커널 롤아웃 조직에 주는 신호"
description: "7.4-rc7의 스케줄러 회귀 수정은 벤치마크 숫자보다 ‘되돌릴 수 있는가’와 ‘얼마나 빨리 복구되는가’를 읽게 합니다."
date: 2026-12-17 11:52:54 +0900
categories: ["News", "Systems"]
tags: ["linux-kernel", "scheduler", "performance-regression", "canary-rollout", "rollback", "kpi"]
render_with_liquid: false
---

## v7.4-rc7 공개에서 읽히는 1차 신호: “큰 rc7”과 릴리스 직전의 정리 방식

Linux v7.4-rc7 태그는 2026-12-13 (미 서부 시간 기준) 생성됐고, Linus Torvalds가 같은 날 메일링리스트에 릴리스 안내를 올렸습니다[^1][^2].

메일 본문에서 눈에 띄는 표현은 두 가지입니다.

- rc7 치고 크기가 크다는 점(“big rc7”)
- 고립된 큰 변화가 아니라, setup/teardown ordering 같은 자잘한 edge case 수정이 넓게 퍼졌다는 점[^2][^3]

운영 조직 입장에서 이 조합은 단순히 “이번에 패치가 많다/적다”가 아닙니다. 릴리스 직전 주차에 커널이 어떤 형태로 안정화되는지, 즉 “중요 회귀가 발견되면 어떤 형태로 수습되는지”가 드러납니다. feature가 아니라 수습 패턴이 보입니다.

이번 rc7은 특히 스케줄러 쪽 성능 회귀가 “원인-보고-추적-수정-테스트”의 형태로 정리되어 들어왔다는 점이 중요합니다. 벤치마크 수치보다 운영 신뢰도를 가르는 건 **RC에서 회귀를 얼마나 빨리 되돌리나**이고, rc7은 그걸 직접 보여주는 타이밍입니다.

## “성능 회귀가 회귀로 취급된다”는 사실: SIS_UTIL 관련 스케줄러 수정

7.4-rc7 shortlog에는 `sched/fair: Expand SIS_UTIL scan depth for small LLC system`이 포함되어 있습니다[^2]. 이 변경의 배경은 꽤 선명합니다.

- 원인 후보로 지목된 변화는 `sched/fair: Add SIS_UTIL support to select_idle_capacity()`이며, tip 트리에서 2026-05-19에 머지된 커밋으로 안내되어 있습니다[^4].
- 이후 2026-11-24에 “[REGRESSION] … SIS_UTIL limit … leaves busy tasks on little CPUs while big CPUs are idle”라는 제목으로 성능 회귀가 보고됐고, v7.2부터 v7.1 대비 12~19% 느려졌다는 수치가 명시돼 있습니다[^5].
- 보고 메일 본문에는 `#regzbot introduced: 61ea17a63719` 같은 형태로 추적이 걸려 있습니다[^5].
- 2026-11-30에 해결 패치가 올라오며, “small LLC에서는 더 많이 스캔해도 비용이 크지 않고 work conservation이 더 중요하다”는 취지로 scan depth를 늘리자는 논리가 적혀 있습니다[^6].
- tip의 `sched/urgent`로 흘러 들어가며, 해당 패치가 실제로 테스트 결과 일부 개선(improved)과 함께 정리된 형태로 공유됩니다[^7].

여기서 운영 조직이 읽어야 하는 건 “성능이 몇 % 좋아졌다”가 아닙니다.

- 성능 저하(throughput 저하, 잘못된 CPU 선택으로 big CPU가 놀고 little CPU가 바쁘게 도는 형태)가 커널 커뮤니티에서 regression으로 인정받고,
- 추적 도구(regzbot)를 타고,
- 릴리스 직전(-rc7)까지 끌지 않고 비교적 짧은 시간 안에(11월 말 보고 → 12월 중순 rc7 반영) 수습된다는 점입니다.

이게 곧 “해당 릴리스의 스케줄러/성능 신뢰도”의 기반이 됩니다. 신뢰도는 결과 숫자보다 프로세스의 복구 능력에서 나옵니다.

## 왜 이 스케줄러 회귀는 운영에서 더 아프게 맞는다

이번 회귀 보고는 Orange Pi 6 같은 big.LITTLE arm64 보드라는 구체적인 시스템 구성을 전제로 하지만[^5], 운영 환경에서 이 유형의 문제는 “임베디드만의 문제”로 끝나지 않습니다.

1) 현대 서버도 비대칭이 늘었습니다. big.LITTLE 형태가 아니더라도, NUMA/CCD/LLC 공유 구조가 다양해지면서 “어떤 범위까지 idle CPU를 찾아볼 것인가” 같은 휴리스틱 변화는 tail latency나 CPU 효율에 직접 닿습니다.

2) 컨테이너/멀티테넌트 환경에서 회귀의 체감이 더 큽니다. 단일 워크로드 벤치마크는 평균이 오르기도 하지만, 스케줄링 결정이 조금만 바뀌어도 noisy neighbor 상황에서 p99가 무너지는 경우가 많습니다.

3) 운영 의사결정은 “그 커밋이 옳냐”보다 “롤아웃 중에 이상 신호를 빨리 포착해서 되돌릴 수 있냐”가 더 큽니다. 스케줄러/메모리/락킹 같은 영역은 장애가 터지면 애플리케이션 팀이 빠르게 완화할 수 있는 여지가 작습니다.

이 관점에서 rc7의 스케줄러 회귀 수정은 “성능 개선”이 아니라 운영 조직에게 다음을 알리는 사건입니다.

- 커널이 릴리스 직전에도 성능 회귀를 회귀로 간주하고 되돌릴 준비가 돼 있는가
- 수정이 큰 리라이트가 아니라 최소 변경으로 들어오는가
- 보고-수정-테스트 흔적이 남는가(누가 보고했고, 누가 테스트했고, 어떤 링크로 닫혔는지)

특히 tip-bot2 메일에는 `Tested-by`가 명시되고, `Fixes:` 및 `Closes:` 링크가 붙는 형태로 정리되어 있습니다[^7]. 이런 메타데이터는 운영팀이 “어느 범주의 리스크가 지금 줄었는지”를 판단할 때 생각보다 유용합니다.

## 커널 릴리스 신뢰도는 “벤치마크”가 아니라 “되돌리기 속도”로 만들어진다

나는 커널 롤아웃을 볼 때, 성능 그래프보다 먼저 두 가지를 봅니다.

- 회귀가 발견됐을 때, revert 또는 최소 수정으로 빨리 수습되는가
- 회귀의 정의가 일관적인가

Linux 커널 문서에서도 “We don't cause regressions”를 전면에 둡니다[^8]. 이 문서는 단순한 미사여구가 아니라, 커널 개발 모델이 운영 현실과 연결되는 지점입니다.

운영 조직이 체감하는 신뢰도는 결국 다음 식에 가깝습니다.

- 신뢰도 = (회귀를 빨리 찾을 확률) × (회귀를 빨리 고칠 확률) × (되돌릴 수 있는 설계)

여기서 벤치마크 수치는 첫 항을 조금 도와줄 뿐입니다. 실제로는 변동이 커서 “정말 회귀인지” 판정하기도 어렵습니다. 반면 “회귀가 들어오면 어느 주차에, 어떤 방식으로 정리되는지”는 조직의 롤아웃 비용을 크게 바꿉니다.

- -rc4 즈음이면 운영 조직은 회귀 테스트 일정을 당겨야 한다는 신호를 받습니다(이건 예전에 [Linux 7.4-rc4 공개가 배포 조직의 회귀 테스트 일정을 앞당겨야 하는 이유](https://daewooki.github.io/posts/linux-7-4-rc4-regression-rollout/)에서 이미 정리해 둔 흐름입니다).
- -rc7에서는 “마지막 순간에 큰 되돌림이 들어오는지, 아니면 이미 발견된 회귀를 깔끔하게 닫는지”가 보입니다.

이번 케이스는 최소 변경(실제로는 몇 줄 수준)으로 회귀를 닫는 방향입니다[^6][^7]. 운영 관점에서 이건 좋은 신호입니다. 릴리스 직전의 대규모 리팩터링은 롤아웃 비용을 폭발시키지만, 최소 수정은 “카나리로 감시하면서 확장”이 가능해지기 때문입니다.

## rc7의 변화가 카나리·KPI·rollback 의사결정에 주는 실제 신호

여기부터는 “7.4-rc7이 좋은가/나쁜가”가 아니라, 운영 프로세스가 어떤 형태로 반응해야 비용이 줄어드는지에 관한 얘기입니다.

### 1) 카나리의 목적을 ‘성능 향상 확인’에서 ‘회귀 탐지’로 다시 고정해야 합니다

스케줄러 변경은 성능을 올릴 수도 내릴 수도 있습니다. 중요한 건 평균이 아니라 “운영 KPI를 깨는 방향의 꼬리”입니다.

- CPU-bound 서비스라면 throughput보다 tail latency가 먼저 깨집니다.
- 배치 워크로드라면 throughput이 떨어지고 비용이 오릅니다.
- 멀티테넌트 노드라면 noisy neighbor가 더 악화될 수 있습니다.

이번 회귀 보고 자체가 “idle big CPU가 있는데 little CPU에 태스크가 쌓인다”는 종류입니다[^5]. 이런 문제는 단일 서비스의 평균 TPS가 아니라, 특정 코어/클러스터/LLC에 부하가 몰릴 때 KPI가 깨지는 형태로 튀어나옵니다.

카나리는 그걸 보려고 하는 겁니다.

### 2) KPI는 “애플리케이션 지표 + 커널 근접 지표”의 짝으로 둬야 합니다

스케줄러 회귀는 애플리케이션 지표만으로는 원인 분리가 늦습니다. 최소한 다음 짝을 같이 봐야 커널 롤백 판단이 빨라집니다.

- 애플리케이션: p95/p99 latency, error rate, saturation(큐 길이)
- 커널 근접: run queue length, context switch rate, CPU migration rate, LLC miss rate

이번 이슈가 LLC와 idle scan depth에 닿아 있으니, LLC miss 같은 하드웨어 이벤트를 같이 보는 게 특히 유리합니다. “왜 느려졌는지”가 아니라 “느려진 게 스케줄링 의사결정 변화 때문인지”를 더 빨리 판정할 수 있습니다.

### 3) rollback 기준은 “원인 규명”이 아니라 “영향 상한”으로 잡는 게 맞습니다

운영에서 커널 업데이트는 원인 규명이 끝난 뒤 움직이면 이미 늦습니다. 커널은 영향 반경이 커서, 이상 징후가 보이면 먼저 되돌려야 손실이 작습니다.

이건 내 블로그에서 stable 롤아웃을 다룰 때 반복해서 쓰는 패턴인데, 내용은 여기서 다시 반복하지 않겠습니다. 대신 연결만 해 둡니다.

- 작은 패치라도 운영에서 리스크가 커지는 구조: [Linux 7.2.6 stable 릴리스: 작은 패치가 운영에선 큰 리스크가 되는 이유](https://daewooki.github.io/posts/linux-kernel-stable-rollout-contract/)
- stable 롤아웃 체크리스트 관점: [Linux stable 커널 롤아웃 체크리스트: 7.2.4](https://daewooki.github.io/posts/linux-stable-kernel-rollout-checklist-724/)
- 메인라인 이후 GA 검증 항목: [Linux 커널 7.3 메인라인 이후 GA 롤아웃 검증 체크리스트](https://daewooki.github.io/posts/linux-kernel-73-ga-rollout-validation/)
- EOL과 롤아웃 계약의 관점: [Linux stable 브랜치 EOL과 커널 롤아웃 계약](https://daewooki.github.io/posts/post-ga-stable-kernel-rollout/)

rc7의 스케줄러 회귀 수정이 주는 운영 신호는 명확합니다.

- 커널 자체는 회귀를 “릴리스 전에 닫아야 하는 것”으로 다룹니다[^8].
- 운영 조직은 그 전제를 활용해서 “카나리에서 이상이 보이면 빨리 되돌리고, 다음 rc 또는 stable의 회귀 정리를 기다린다”는 계약을 설계할 수 있습니다.

## 지금 시점(2026-12-17 KST)에 rc7을 어떻게 다뤄야 비용이 줄어드나

이 섹션은 “rc7을 반드시 써라”가 아니라, rc7을 확인하는 최소 비용 절차입니다. 스케줄러/성능 회귀 수정이 들어온 rc7은 특히 “내 환경이 이 범주에 걸리는지”를 먼저 빨리 판정하는 게 이득입니다.

### 1) 내 fleet이 ‘small LLC(≤32 CPUs/LLC)’ 범주에 가까운지 확인

회귀 수정 패치의 핵심 문구가 “systems with fewer than 32 CPUs per LLC behave like a 32-CPU system”입니다[^6]. 그러면 1차 필터는 단순합니다.

아래 스크립트는 sysfs의 cache 공유 정보를 읽어서 LLC(index3가 아니어도, 가장 큰 index를 LLC로 가정) 단위로 공유 CPU 수를 계산합니다. Ubuntu/Debian 계열 기준으로 `python3`만 있으면 실행됩니다.

```bash
cat > llc_topology.py <<'PY'
#!/usr/bin/env python3
import glob
import os

CPU_CACHE = "/sys/devices/system/cpu/cpu{cpu}/cache/index{idx}"

def read(path):
    with open(path, "r", encoding="utf-8") as f:
        return f.read().strip()

def parse_cpu_list(s):
    # "0-3,8-11" 같은 형태 처리
    cpus = set()
    for part in s.split(','):
        part = part.strip()
        if not part:
            continue
        if '-' in part:
            a, b = part.split('-', 1)
            for x in range(int(a), int(b) + 1):
                cpus.add(x)
        else:
            cpus.add(int(part))
    return cpus

# 시스템에 있는 cpu 번호 추출
cpu_dirs = sorted(glob.glob("/sys/devices/system/cpu/cpu[0-9]*"))
cpus = sorted(int(os.path.basename(d)[3:]) for d in cpu_dirs)

# 각 cpu의 cache index 중 가장 큰 index를 LLC로 가정
llc_groups = {}
for cpu in cpus:
    idx_dirs = sorted(glob.glob(f"/sys/devices/system/cpu/cpu{cpu}/cache/index*"))
    if not idx_dirs:
        continue

    max_idx = max(int(os.path.basename(d)[5:]) for d in idx_dirs)
    shared = read(CPU_CACHE.format(cpu=cpu, idx=max_idx) + "/shared_cpu_list")
    group = tuple(sorted(parse_cpu_list(shared)))
    llc_groups.setdefault(group, set()).add(cpu)

print("Detected LLC shared_cpu_list groups:")
for group in sorted(llc_groups.keys(), key=lambda g: (len(g), g)):
    print(f"  LLC group size={len(group)} cpus={list(group)}")

max_llc = max((len(g) for g in llc_groups.keys()), default=0)
print(f"Max CPUs per LLC group: {max_llc}")

if max_llc and max_llc <= 32:
    print("NOTE: This system looks like 'small LLC (<=32 CPUs per LLC)'.")
PY

python3 llc_topology.py
```

예상 출력 예시는 아래처럼 나옵니다(숫자는 시스템마다 다릅니다).

```text
Detected LLC shared_cpu_list groups:
  LLC group size=8 cpus=[0, 1, 2, 3, 4, 5, 6, 7]
Max CPUs per LLC group: 8
NOTE: This system looks like 'small LLC (<=32 CPUs per LLC)'.
```

이 결과가 small LLC로 나온다면, 이번 rc7의 스케줄러 회귀 수정은 “남 얘기일 확률”이 낮습니다.

### 2) rc6 ↔ rc7 A/B 비교는 ‘완벽한 벤치마크’가 아니라 ‘KPI를 깨는지’만 보면 됩니다

회귀 보고에 나온 워크로드는 CPU-bound multi-threaded workload이며, SIS_UTIL을 끄면 속도가 회복된다는 관찰도 있습니다[^5]. 운영 조직이 이걸 그대로 재현할 필요는 없습니다.

내 경험상 커널 롤아웃 의사결정에 필요한 건 보통 두 가지입니다.

- (1) 내 서비스 KPI를 깨는지
- (2) 커널 근접 지표가 “스케줄링이 이상한 방향으로 바뀌었다”는 흔적을 주는지

아래는 현실적인 최소 실험입니다.

- 커널은 rc6/rc7 두 개를 빌드해서 번갈아 부팅
- 동일한 컨테이너/서비스를 띄운 상태에서 부하(운영과 유사한 수준의 동시성)
- `perf stat`로 context switch / migrations / LLC 관련 이벤트를 함께 수집

`perf`는 배포판 패키지에 포함되는 경우가 많습니다.

```bash
# Ubuntu/Debian 예시
sudo apt-get update
sudo apt-get install -y linux-tools-common linux-tools-generic perf

# 30초 동안 전체 시스템 관찰(권한 필요할 수 있음)
sudo perf stat -a -d -- sleep 30
```

출력은 대략 이런 형태이며, 여기서 “absolute 값”이 아니라 커널 간 비교가 목적입니다.

```text
 Performance counter stats for 'system wide':

        12,345.67 msec task-clock                # ... CPUs utilized
         1,234,567      context-switches         # ...
            98,765      cpu-migrations           # ...
        ...
```

small LLC에서 SIS_UTIL 관련 변경이 영향을 줬다면, 상황에 따라 context switch나 migrations가 줄거나 늘 수 있고, 무엇보다 애플리케이션 KPI의 꼬리가 움직입니다. 그게 rollback 트리거입니다.

### 3) rollback은 “부팅 항목의 즉시 전환”이 핵심입니다

커널 롤아웃에서 되돌리기가 느리면, 어떤 성능 회귀도 곧 장애 비용으로 전환됩니다. 이건 메인라인/rc에서 더 그렇습니다.

최소한 “다음 부팅 한 번만 새 커널로 부팅했다가, 문제가 있으면 즉시 이전 커널로 되돌아오는” 동작이 자동화되어야 합니다. GRUB를 쓰는 환경이라면 `grub-reboot`/`grub-set-default` 같은 방식으로 one-shot 부팅을 구성할 수 있습니다(배포판/부트로더 구성에 따라 다릅니다).

이 관점에서 rc7이 주는 신호는 다음입니다.

- 릴리스 직전에도 회귀는 들어오고, 들어온 회귀는 정리돼서 들어옵니다[^2].
- 따라서 운영 조직은 “회귀를 0으로 만들겠다”가 아니라 “회귀가 나와도 피해를 제한하는 롤아웃 계약”에 집중해야 합니다.

## 반론과 회의론: rc7에서 성능 회귀를 고쳤다는 게 불안 신호일 수도 있다

rc7에 회귀 수정이 들어왔다는 사실 자체를 불안 신호로 해석하는 시각도 있습니다. 이건 합리적입니다.

- “v7.2부터 존재한 12~19% 성능 회귀가 v7.4 사이클 중후반까지 남아있었다”는 건, 특정 토폴로지/워크로드에서 상당한 기간 영향이 있었다는 뜻입니다[^5].
- 수정이 최소 변경이라도, 스케줄러 휴리스틱은 부작용이 뒤늦게 나오는 경우가 많습니다. 내 워크로드에서는 좋아졌는데 다른 곳에서는 나빠지는 식입니다.
- Linus가 말한 것처럼 rc7이 크고, 작은 수정이 넓게 퍼져 있으면(-rc7에 “정리성 커밋”이 많이 들어오면) 운영 조직의 테스트 매트릭스는 오히려 더 필요해집니다[^3].

그래도 운영 관점에서 이걸 “무조건 불안”으로만 보면 곤란합니다. 중요한 건 회귀의 존재가 아니라, 회귀가 드러났을 때 처리되는 방식입니다.

- regzbot로 추적이 걸리고[^5],
- Fixes/Closes/Reported-by/Tested-by가 달린 형태로 들어오면[^7],
- 운영 조직은 “내가 감지할 수 있는 회귀”를 더 빨리 분리해낼 수 있습니다.

즉, rc7의 회귀 수정은 “문제가 있었다”는 신호이면서 동시에 “문제가 발견되면 이런 속도로 닫힌다”는 신호입니다. 후자가 롤아웃 비용을 결정합니다.

## 앞으로 지켜볼 것: stable 직전의 잔여 회귀 목록과 backport 흐름

오늘이 2026-12-17 KST라면, rc7 태그(2026-12-13 생성) 이후 안정 릴리스까지는 많아야 1~2주 범위입니다[^1].

운영 조직이 이 기간에 봐야 하는 건 “새 기능”이 아니라 다음입니다.

1) rc8이 나오는지, 나온다면 왜 나오는지
- rc8은 종종 남은 회귀가 있어서 나옵니다. rc8이 있다는 것 자체보다 “rc8에서 뭘 처리했는지”가 중요합니다.

2) 회귀 수정이 stable/LTS로 어떻게 흘러가는지
- Phoronix 등 일부 매체는 해당 수정이 backport될 수 있음을 언급합니다[^9]. 다만 backport는 항상 보장되는 게 아니니, 운영 계획에서는 “가능성” 정도로만 잡는 편이 맞습니다.

3) 회귀의 정의/처리 원칙이 흔들리지 않는지
- 커널 문서의 회귀 처리 원칙은 꽤 단호합니다[^8]. 이 원칙이 실제 릴리스 주차에 어떻게 적용되는지가 운영 신뢰도의 핵심입니다.

그리고 이 흐름을 좀 더 체계적으로 읽고 싶다면, Thorsten Leemhuis의 회귀 추적 노력(regression tracking) 자체가 무엇을 목표로 하는지 보는 것도 도움이 됩니다[^10]. 운영 조직 관점에서는 “커널 개발 프로세스 안에서 회귀가 어떻게 가시화되는지”를 이해하는 게 곧 롤아웃 비용 절감으로 연결됩니다.

## 결론: rc7의 스케줄러 회귀 수정은 ‘성능 개선’이 아니라 ‘운영 계약의 신뢰도’다

7.4-rc7에서 중요한 건 “수치가 올랐다”가 아니라, 성능 회귀가 회귀로 선언되고(regression report), 추적되고(regzbot), 최소 수정으로 정리되고(Fixes/Closes/Tested-by) 릴리스 직전 주차에 반영되는 일련의 흔적입니다[^5][^7][^2].

운영 조직의 커널 롤아웃 의사결정은 결국 **카나리 KPI**와 **rollback**의 속도에 의해 결정됩니다. rc7의 회귀 수정은 “이번 릴리스가 안전하다”의 증명이 아니라, “문제가 생겼을 때 이 생태계가 어떤 속도로 복구하는지”를 보여주는 증거입니다. 그 신호가 벤치마크 한 장보다 더 실무적입니다.

## 참고 자료

- [v7.4-rc7 태그(googlesource, torvalds/linux)](https://linux.googlesource.com/linux/kernel/git/torvalds/linux.git/+/refs/tags/v7.4-rc7)
- [v7.4-rc7 태그 생성 커밋(Makefile EXTRAVERSION -rc7)](https://linux.googlesource.com/linux/kernel/git/torvalds/linux.git/+/0c2bc7e77f8a46125d6da37a048612fe7dd4be24^!/)
- [Linus Torvalds: Linux 7.4-rc7 (LKML 아카이브)](https://lkml.iu.edu/2612.1/15607.html)
- [Linux 7.4-rc7 (LWN 아카이브)](https://lwn.net/Articles/1113866/)
- [[REGRESSION] sched/fair: SIS_UTIL limit … (openwall linux-kernel)](https://lists.openwall.net/linux-kernel/2026/11/24/1454)
- [[PATCH] sched/fair: Expand SIS_UTIL scan depth for small LLC system (openwall linux-kernel)](https://lists.openwall.net/linux-kernel/2026/11/30/876)
- [tip-bot2: sched/fair: Expand SIS_UTIL scan depth for small LLC system (sched/urgent)](https://lkml.iu.edu/hypermail/linux/kernel/2612.0/17831.html)
- [tip-bot2: sched/fair: Add SIS_UTIL support to select_idle_capacity() (61ea17a63719)](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2605.2/07625.html)
- [Handling regressions (Linux kernel documentation)](https://kernel.org/doc/html/v7.2/process/handling-regressions.html)
- [About the Linux kernel regression tracking efforts (Thorsten Leemhuis)](https://linux-regtracking.leemhuis.info/about/)
- [Linux 7.4-rc7 To Fix An LLC Scheduling Performance Regression (Phoronix)](https://www.phoronix.com/news/Linux-7.4-rc7-Sched-Perf-Fix)

[^1]: <https://linux.googlesource.com/linux/kernel/git/torvalds/linux.git/+/refs/tags/v7.4-rc7>
[^2]: <https://lkml.iu.edu/2612.1/15607.html>
[^3]: <https://lwn.net/Articles/1113866/>
[^4]: <https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2605.2/07625.html>
[^5]: <https://lists.openwall.net/linux-kernel/2026/11/24/1454>
[^6]: <https://lists.openwall.net/linux-kernel/2026/11/30/876>
[^7]: <https://lkml.iu.edu/hypermail/linux/kernel/2612.0/17831.html>
[^8]: <https://kernel.org/doc/html/v7.2/process/handling-regressions.html>
[^9]: <https://www.phoronix.com/news/Linux-7.4-rc7-Sched-Perf-Fix>
[^10]: <https://linux-regtracking.leemhuis.info/about/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
