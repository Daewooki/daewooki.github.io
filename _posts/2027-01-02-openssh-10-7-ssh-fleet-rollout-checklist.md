---
title: "OpenSSH 10.7: SSH 플릿 패치 롤아웃 체크리스트"
description: "OpenSSH 10.7의 클라이언트 UAF와 10.7p1/10.7p2 혼선을 계기로 ssh·멀티플렉싱·SFTP까지 포함한 롤아웃 순서를 정리합니다."
date: 2027-01-02 12:26:27 +0900
categories: ["News", "Security"]
tags: ["openssh", "ssh-client", "multiplexing", "sftp", "patch-rollout", "bastion"]
render_with_liquid: false
---

## 2026-12-28에 실제로 일어난 일: 릴리스와 보안 공지가 같은 날 붙었다

2026년 12월 28일 OpenSSH 10.7이 릴리스됐고, 같은 날 OpenSSH Security 페이지에 ssh(1) 쪽 취약점이 별도 항목으로 올라왔습니다. 릴리스 노트는 OpenSSH 10.7의 변경량이 매우 많고, 보안 영향이 있는 항목이 포함된다고 못 박습니다. 특히 “세 가지 이슈를 제외하면 현실적 위협 모델에서 영향이 제한적”이라고 적어 두었는데, 그 첫 번째가 이번 글의 주제인 ssh(1) multiplexing proxy mode use-after-free입니다.

- 릴리스: [OpenSSH 10.7 릴리스 노트](https://www.openssh.org/releasenotes.html)
- 원문 텍스트(자동화/검토에 유리): [release-10.7](https://www.openssh.org/txt/release-10.7)
- 보안 공지: [OpenSSH Security](https://www.openssh.org/security.html)
- 공개 메일링리스트 공지(다운스트림이 참조하는 원문): [oss-security 공지: OpenSSH 10.7 released](https://www.openwall.com/lists/oss-security/2026/12/28/5)

이 타이밍이 운영적으로 거슬리는 이유는 단순합니다. 연말/연초 배포 윈도우는 보통 “서버만 조심스럽게” 건드리고 끝내는 시기인데, 이번 건은 서버(sshd)보다 클라이언트(ssh)가 먼저 들어가야 안전해지는 종류의 이슈이기 때문입니다.

## 취약점의 위치가 sshd가 아니라 ssh(1)인 순간 운영 모델이 깨진다

OpenSSH Security 페이지는 이번 이슈를 이렇게 정의합니다.

- 대상: ssh(1)
- 영향 버전: 7.4 ~ 10.6 (inclusive)
- 조건: multiplexing proxy mode
- 트리거: trusted but malicious server
- 기본값 여부: 기본 모드가 아니고 `ssh -O proxy`를 명시적으로 줘야 함

해당 요약은 [OpenSSH Security](https://www.openssh.org/security.html)에 그대로 있습니다.

릴리스 노트 원문은 더 공격적으로 표현합니다. release-10.7의 Security 섹션 첫 항목은 “원격으로 악용 가능한 클라이언트 측 use-after-free”라고 적고, 조건으로 “session multiplexing이 비기본 `-O proxy` 모드에서 활성화”일 때라고 못 박습니다[^1].

이 지점에서 많은 팀의 패치 플로우가 흔들립니다.

- 평소 모델: “sshd는 인프라(서비스)다 → 서버 패치가 곧 보안 패치다”
- 이번 현실: **ssh(클라이언트)가 공격 표면이다 → 서버만 올리면 취약점은 그대로 남는다**

게다가 “trusted but malicious server”는 위협 모델에서 자주 빠지는 조합입니다. 외부 SaaS(GitHub/Bitbucket, CI에서 붙는 artifact 서버, 고객사/협력사 bastion, 서드파티 SFTP) 같은 대상은 운영자가 직접 통제하지 않지만, 관행적으로는 “trusted”로 분류됩니다. 이런 엔드포인트가 침해되면 그 순간부터는 “trusted but hostile”이 됩니다.

여기서 중요한 운영 판단은 하나입니다.

- 이 취약점은 인터넷의 임의 공격자가 바로 내 클라이언트를 두드리는 형태라기보다,
- 내가 이미 신뢰하고 연결하는 서버가 악의적으로 동작할 때, 특정 클라이언트 모드를 통해 메모리 안전성 문제를 터뜨릴 수 있는 형태입니다.

즉 패치 우선순위는 “인바운드 sshd 노출이 큰 서버부터”가 아니라 “아웃바운드로 신뢰 경계를 넘는 ssh 클라이언트부터”가 됩니다.

## SSH 플릿: sshd만 보는 순간 놓치는 구성 요소들

나는 SSH를 패키지 하나로 보지 않고, 운영 단위로는 SSH 플릿으로 봅니다. SSH 플릿은 대략 아래를 묶은 개념입니다.

- 실행 파일: `ssh`, `sshd`, `scp`, `sftp`, `sftp-server`, `ssh-agent`, `ssh-add`, `ssh-keygen`
- 설정/상태: `ssh_config`, `sshd_config`, `known_hosts`, `authorized_keys`, KRL, SSH certificate/CA
- “성능 최적화”로 들어오는 기능: ControlMaster/ControlPersist multiplexing, ProxyJump/ProxyCommand, agent forwarding
- 전송면: SFTP 계정(벤더 연동, 데이터 드롭존), bastion을 통한 jump
- 배포 형태: 서버 패키지(업데이트 윈도우가 분리됨), 개발자 노트북(자가 업데이트), CI 이미지(컨테이너/VM bake)

OpenSSH 10.7의 릴리스 노트는 딱 이 관점을 강제합니다. 보안 이슈 자체가 ssh(1) 쪽이기도 하지만, “보안이 아닌 변경”도 운영 사고로 직결되는 것들이 섞여 있습니다.

- ControlPath 토큰 `%C`, `%j` 계산 변경으로 “이전 릴리스가 만든 multiplexing 소켓과 매칭되지 않을 수 있다”는 경고가 들어갑니다[^1].
- host-key verification 리팩토링으로 KnownHostsCommand 호출 조건이 바뀌고, KnownHostsCommand 파싱/실행 실패가 fatal로 바뀝니다[^1].
- Linux에서 `sftp-server`가 기본으로 procfs 접근을 거부하고, 필요하면 `-O allow-procfs`로 되돌리게 바뀝니다[^1].
- forwarded agent에 대해 “원격이 FIDO 키 추가 / PKCS#11 provider 제거” 같은 고위험 동작을 기본으로 막고, 예외는 명시 옵션으로 풀도록 바뀝니다[^1].

이 조합은 “패치 = 바이너리만 교체”로 끝나지 않습니다. 설정/런북/인벤토리/자동화가 같이 움직여야 합니다. 이 부분은 예전에 [PowerShell 7.7 GA 롤아웃 설계](https://daewooki.github.io/posts/powershell-77-ga-operational-rollout/)에서 적었던 것과 동일한 결입니다. 배포 순서보다 더 중요한 건 검증 포인트의 설계입니다.

## 10.7p1/10.7p2 표기 혼선: 인벤토리와 롤백에 바로 영향을 준다

이번 릴리스는 내용보다 버전 문자열이 먼저 사람을 헷갈리게 만들었습니다.

공식 릴리스 노트에 다음이 명시돼 있습니다.

- portable OpenSSH 10.7이 “10.7p1”이 아니라 “10.7p2”로 자기 자신을 식별하는 oversight가 있었다
- 동일한 tarball을 두 이름(10.7p1/10.7p2)으로 배포했고
- git tag `V_10_7_P1`과 `V_10_7_P2`는 같은 commit을 가리킨다

이는 [OpenSSH 10.7 릴리스 노트](https://www.openssh.org/releasenotes.html)와 [release-10.7](https://www.openssh.org/txt/release-10.7) 서두에 그대로 들어 있습니다.

운영에서 문제가 되는 지점은 이런 곳입니다.

1) 취약점 관리/컴플라이언스 시스템이 `ssh -V` 출력에 의존하는 경우

- 자산 인벤토리 수집이 “패키지 버전”이 아니라 “실행 파일 자체의 self-report”를 긁는 방식이면 `OpenSSH_10.7p2`가 찍힙니다.
- 규정 준수 룰이 “10.7p1 이상”처럼 문자열 비교에 가까운 구현이면 의도치 않게 실패하거나, 반대로 잘못 통과할 수 있습니다.

2) 다운스트림 패키지의 backport 모델과 충돌하는 경우

- 배포판은 보통 보안 패치를 backport하고, 패키지 버전은 10.6대/10.5대로 남는 경우가 있습니다.
- 그래서 “업스트림 버전 숫자” 하나로 패치 여부를 판정하면 늘 틀립니다.

3) 롤백/재현에서 “동일한 소스인가”가 중요한 경우

- 10.7p1과 10.7p2가 정말 동일한지 확인해야 하는데, 공식 문서가 “identical tarballs”라고 말합니다[^2].

이 혼선은 단순한 해프닝으로 치부하면 안 됩니다. 패치/인벤토리/검증이 기계적으로 돌아가는 조직일수록, 버전 표기는 곧 정책 언어입니다. 정책 언어가 흔들리면 “취약점이 해결됐는데도 미해결로 남는 시스템”과 “미해결인데 해결로 찍히는 시스템”이 동시에 생깁니다.

나는 이럴 때 룰을 다음처럼 바꿉니다.

- 자산 인벤토리의 판정 입력을 `ssh -V` 같은 self-report 하나로 두지 않습니다.
- Linux라면 dpkg/rpm 같은 패키지 메타데이터와 함께 기록합니다.
- 소스 설치(`/opt/openssh-*`)라면 빌드 소스(다운로드한 tarball 이름, sha256, 서명 검증 결과)까지 함께 남깁니다.

## 이번 취약점이 “클라이언트 기능”인 이유: multiplexing proxy mode는 별개 경로다

ControlMaster를 쓰는 팀은 많습니다. CI 속도, bastion에서의 반복 접속 비용, monorepo에서 수십 개 호스트에 병렬로 붙는 배포 작업 같은 것들이 이유입니다.

하지만 `ssh -O proxy`는 그중에서도 더 특수합니다.

- 기본 multiplexing은 “추가 세션(채널)을 열어 달라”를 master가 대신 처리합니다.
- proxy mode는 attached client가 SSH channel 프로토콜을 직접 말하고, master가 server와 attached client 사이를 proxy합니다.

이 동작 차이가 취약점의 조건이 됩니다. OpenSSH 쪽 공식 문서에서 세부 구현까지 설명하지는 않지만, security 공지가 `-O proxy`를 조건으로 박아둔 것은 이 경로가 기본 multiplexing과 다르다는 뜻입니다[^3].

이런 기능이 운영 보안 범위에 들어오는 대표적 사례가 “bastion에서의 세션 공유/프록시”와 “CI runner에서의 multiplexing 최적화”입니다.

- bastion: 여러 팀이 공유하고, 한쪽은 내부 서버로 나가며, 다른 쪽은 외부(서드파티)에도 나갑니다.
- CI runner: base image가 한 번 만들어지면 수백/수천 job이 동일한 OpenSSH 클라이언트를 씁니다.

여기에 supply chain이 결합하면, “클라이언트 취약점”이 현실이 됩니다. 외부 endpoint 침해는 드물지 않고, 개발자 도구 체인의 변조는 이미 반복적으로 관측됩니다. 비슷한 맥락은 예전에 [Cursor 마켓플레이스 악성 Claude Code 확장 사고 분석](https://daewooki.github.io/posts/cursor-marketplace-claude-code-supply-chain/)에서도 결론이 같습니다. 내부가 안전해도, 연결하는 대상이 오염되면 클라이언트가 먼저 깨집니다.

## 배포 순서: 서버보다 먼저 올라가야 할 것들

이번 건을 “SSH 플릿”으로 보면, 업데이트 순서가 자연스럽게 정해집니다.

### 1) CI 이미지/빌드 러너: 가장 먼저 교체해야 하는 클라이언트 집합

CI는 두 가지 이유로 1순위입니다.

- 한 번 bake된 이미지가 오래 씁니다. 패치가 늦을수록 누적 노출이 커집니다.
- CI는 외부 네트워크/서드파티 리소스에 자주 붙습니다. Git fetch, artifact download, vendor SFTP, staging bastion 등 경계가 많습니다.

그리고 CI는 롤아웃이 쉽습니다.

- 새 이미지로 job을 점진 전환하면 되고
- 기존 runner를 그대로 건드리지 않아도 됩니다.

### 2) bastion/jump host: 인바운드 sshd보다 아웃바운드 ssh를 먼저 본다

bastion은 흔히 “sshd hardening”만 집중합니다. 하지만 bastion은 동시에 강력한 ssh 클라이언트입니다.

- 내부 운영자가 bastion에서 prod로 붙고
- 자동화가 bastion에서 여러 계정으로 퍼집니다.

이때 bastion의 `ssh`가 취약하면 “신뢰 경계가 모이는 지점”에서 메모리 취약점이 터집니다. 따라서 bastion은 sshd보다 ssh(클라이언트) 업데이트가 먼저입니다.

### 3) 개발자 노트북: 가장 분산되어 있고, 가장 오래 남는 취약점

개발자 노트북은 패치 시스템이 중앙 통제에서 벗어나기 쉽습니다. 패치 강제력이 낮은 조직일수록, 여기서 몇 달씩 뒤처진 버전이 남습니다.

그런데 “trusted but malicious server” 모델에서는 개발자 노트북이 오히려 1차 피해 지점이 됩니다.

- 외부 고객사/협력사 시스템
- 개인이 붙는 테스트 환경
- 오픈소스 미러/서드파티 인프라

여기에 multiplexing 최적화가 들어가면 조건은 쉽게 충족될 수 있습니다.

### 4) sshd(서버)는 2순위로 내려간다

서버 업데이트가 중요하지 않다는 말이 아닙니다. OpenSSH 10.7에는 sshd 쪽 보안/정합성 이슈도 들어 있습니다(예: Kerberos 관련 항목이 security 섹션 상단에 함께 나옵니다[^1]).

다만 이번 글의 주제(클라이언트 UAF)의 리스크를 줄이는 데 서버 업데이트는 직접적인 효과가 없습니다. “서버부터 패치” 습관을 그대로 가져오면, 가장 중요한 노출(클라이언트)은 그대로 남습니다.

## 롤아웃 체크리스트: “SSH 플릿” 기준으로 자산/설정/동작을 한 번에 잡는다

여기부터는 체크리스트를 “항목 나열”이 아니라, 실제로 어디서 터지는지(운영 사고 포인트) 중심으로 정리합니다.

### 1) 버전 수집은 3트랙으로 한다: 패키지 / self-report / 배포 아티팩트

- 패키지 기반(권장)
  - Debian/Ubuntu: `dpkg -l openssh-client openssh-server`
  - RHEL 계열: `rpm -q openssh-clients openssh-server`
- self-report(참고용)
  - `ssh -V` (stderr)
  - `sshd -V` (stderr)
- 소스 설치/커스텀 배포(필수)
  - tarball 이름(10.7p1/10.7p2), sha256, 서명 검증 로그

왜 3개가 필요하냐면, 이번 릴리스처럼 self-report가 흔들릴 수 있고(10.7p2), 배포판의 backport 때문에 패키지 버전만으로도 틀릴 수 있기 때문입니다.

10.7p1/10.7p2 혼선은 공식 문서에 “oversight”로 명시돼 있으니, 운영 문서에서도 이를 그대로 정책으로 흡수하는 게 맞습니다[^2].

### 2) `-O proxy` 사용 흔적을 코드/런북/CI에서 찾는다

취약점의 조건은 “multiplexing proxy mode가 활성화”입니다[^3]. 즉 `-O proxy`를 쓰지 않으면 급박함이 확 줄어듭니다.

문제는 조직이 `-O proxy`를 쓰고 있는지 모르는 경우가 많다는 점입니다.

- 과거에 누군가 성능 최적화 목적으로 넣어 둔 옵션
- 특정 wrapper tool이 내부적으로 `ssh -O proxy`를 쓰는 경우
- bastion에서 local proxy를 구성하기 위해 넣어 둔 스크립트

그래서 “패치부터”가 아니라 “사용 여부부터” 확인하는 게 비용 대비 효과가 큽니다.

내 경우는 아래 세 군데를 우선 스캔합니다.

- CI pipeline 정의(예: `.github/workflows`, GitLab CI, Jenkinsfile)
- bastion/runner에 깔린 배포 스크립트
- infra repo(Ansible, Terraform provisioner, Fabric 등)

### 3) ControlMaster/ControlPath는 “보안 기능”이 아니라 “상태를 가진 프로세스”다

OpenSSH 10.7은 `%C`, `%j` 토큰 계산 변경으로 “이전 릴리스의 ControlPath 소켓이 매칭되지 않을 수 있다”고 적어 둡니다[^1].

이건 성능 이슈가 아니라 운영 안전 이슈입니다.

- 매칭이 깨지면 multiplexing이 풀려서 연결이 새로 열립니다.
- 연결이 새로 열리면 KnownHostsCommand/HostKey 검증 경로가 다시 실행됩니다.
- 연결이 새로 열리면 jump chain에서 인증 프롬프트/agent forwarding 동작이 달라질 수 있습니다.

즉 “패치했는데 갑자기 배포가 느려졌다/프롬프트가 뜬다/호스트키 검증이 실패한다” 같은 사고가 나옵니다.

나는 그래서 ControlMaster 환경에서는 패치와 함께 아래를 같이 봅니다.

- `ControlMaster`, `ControlPersist`, `ControlPath` 설정이 어디서 들어오는지(전역/유저/Include)
- `ssh -O check`가 운영 스크립트에 박혀 있는지
- stale socket 정리 전략이 있는지(특히 CI runner에서)

### 4) KnownHostsCommand는 이제 실패하면 더 치명적이다

릴리스 노트는 host-key verification 리팩토링과 함께 KnownHostsCommand 호출 조건이 바뀌었고, KnownHostsCommand 파싱/실행 실패가 fatal이 됐다고 적습니다[^1].

KnownHostsCommand는 대개 아래 목적에 씁니다.

- 중앙 known_hosts 서비스
- SSH CA 기반 검증 보조
- 동적 호스트 등록(운영 자동화)

이런 환경에서 “command 실패 = 접속 실패”로 강해지면, 클라이언트 업데이트가 곧 장애가 됩니다. 특히 연말/연초에는 운영자 교대/휴가로 트러블슈팅 비용이 커집니다.

따라서 이번 릴리스는 ssh 바이너리만 바꾸는 게 아니라 KnownHostsCommand의 실패 모드를 확인해야 합니다.

- 타임아웃/에러코드/표준출력 형식이 OpenSSH가 기대하는 포맷인지
- 의존하는 DNS/HTTP/권한이 노트북/CI/bastion에서 동일하게 확보되는지

### 5) SFTP는 “파일 전송”이 아니라 “운영 인터페이스”인 경우가 많다

OpenSSH 10.7은 Linux에서 `sftp-server`가 procfs 접근을 기본으로 거부하도록 바꿨고, 필요하면 `-O allow-procfs`로 되돌리게 했습니다[^1].

이 항목은 보안적으로는 납득이 가는 hardening입니다.

- SFTP 계정이 의도치 않게 `/proc`을 읽게 되면, 프로세스/환경/커널 인터페이스가 파일 시스템처럼 노출됩니다.
- 특히 chroot SFTP 같은 격리 모델을 쓰는 팀은 `/proc`을 열어 두는 순간 격리 경계가 약해질 수 있습니다.

하지만 운영적으로는 역으로 사고가 납니다.

- 벤더가 “SFTP로 특정 경로를 열어야 한다”고 문서에 써 둔 게 사실상 `/proc` 기반 링크였던 경우
- 진단 자동화가 `/proc`를 통해 런타임 정보를 읽는 방식으로 구현돼 있던 경우

그래서 SFTP 롤아웃 체크리스트는 두 갈래로 나뉩니다.

- 원칙: procfs는 막는 것이 기본값이 맞다.
- 예외: 정말 필요하다면, Subsystem 커맨드라인에 `-O allow-procfs`를 붙이는 방식으로 최소 범위로 허용한다.

예를 들어 sshd_config에서 외부 SFTP 계정만 예외로 두려면 Match 블록을 활용해 분리하는 쪽이 안전합니다.

### 6) ssh-agent는 이제 “원격이 내 키를 바꾸는” 동작을 더 강하게 막는다

릴리스 노트는 forwarded agent의 클라이언트가 FIDO 키를 추가하거나 PKCS#11 provider를 제거하는 동작을 기본으로 막고, 필요하면 `ssh-agent -O allow-remote-fido`, `ssh-agent -O allow-remote-pkcs11`로 되돌리게 했다고 적습니다[^1].

agent forwarding은 원래부터 신뢰 경계 재설계가 필요한 기능입니다. 이번 변경은 “기본값을 보수적으로 바꾼” 것에 가깝고, 운영 관점에서는 환영할 만합니다.

다만 현실에서는 예외가 생깁니다.

- bastion에서만 키를 관리하고, 작업 서버로 agent forwarding을 강제하는 워크플로우
- FIDO/PKCS#11을 혼합해서 쓰는 개발 환경

이때 새 기본값이 작업을 막으면 “보안 기능이 장애를 만들었다”는 반발이 나옵니다. 그래서 롤아웃 전에, agent forwarding을 쓰는 팀/시스템을 분리해서 확인해 두는 편이 좋습니다.

참고로 agent forwarding은 과거에도 경계 문제를 일으켜 왔습니다. 나는 SSH 기능 플래그를 운영 경계로 다루는 쪽이 낫다고 보고, 비슷한 접근을 [Podman auto-update 신뢰 경계 체크리스트](https://daewooki.github.io/posts/podman-autoupdate-trust-boundary-checklist/)에서도 같은 톤으로 정리했습니다.

## 점검/수집을 자동화하는 스크립트: “클라이언트도 서버처럼” 다룬다

아래는 내가 이런 종류의 릴리스에서 최소한으로 돌리는 로컬 점검 스크립트 형태입니다.

목표는 하나입니다.

- sshd만 보지 않고
- ssh(클라이언트) + multiplexing + SFTP + ssh-agent 주변을
- 같은 리포트 포맷으로 남긴다

### Bash: openssh-fleet-audit.sh

- 의존성: bash, coreutils, grep, sed, awk (대부분 기본)
- 권한: 일반 유저로도 동작하지만, `sshd -T`는 root가 아니면 제한될 수 있습니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

# Usage:
#   ./openssh-fleet-audit.sh [PATH_TO_SCAN...]
# Example:
#   ./openssh-fleet-audit.sh /etc /usr/local/bin "$HOME/.ssh" "$HOME/src"

now_utc="$(date -u +'%Y-%m-%dT%H:%M:%SZ')"
host="$(hostname -f 2>/dev/null || hostname)"
user="$(id -un)"

get_ssh_v() {
  # ssh -V prints to stderr
  (ssh -V 2>&1 || true) | head -n 1
}

get_sshd_v() {
  # sshd -V prints to stderr; may exit non-zero
  if command -v sshd >/dev/null 2>&1; then
    (sshd -V 2>&1 || true) | head -n 1
  else
    echo "(sshd not found)"
  fi
}

pkg_versions() {
  if command -v dpkg >/dev/null 2>&1; then
    dpkg -l openssh-client openssh-server 2>/dev/null | awk 'NR==1{next} /^ii/{print $2"\t"$3}' || true
  elif command -v rpm >/dev/null 2>&1; then
    rpm -q openssh-clients openssh-server 2>/dev/null || true
  else
    echo "(no dpkg/rpm found)"
  fi
}

print_ssh_config_snippet() {
  local f="$1"
  if [[ -f "$f" ]]; then
    echo "--- $f"
    # Show only the knobs that matter for this release/issue
    grep -nEi '^(\s*Include\s+|\s*Host\s+|\s*ControlMaster\s+|\s*ControlPersist\s+|\s*ControlPath\s+|\s*ProxyJump\s+|\s*ProxyCommand\s+|\s*KnownHostsCommand\s+|\s*VerifyHostKeyDNS\s+|\s*HostKeyAlias\s+)' "$f" || true
  fi
}

scan_for_proxy_mode() {
  local p="$1"
  if [[ -e "$p" ]]; then
    # -O proxy is the trigger condition per OpenSSH Security page.
    grep -R --line-number --binary-files=without-match -E '\bssh\b.*\s-O\s+proxy\b|\s-O\s+proxy\b' "$p" 2>/dev/null || true
  fi
}

scan_for_controlmaster() {
  local p="$1"
  if [[ -e "$p" ]]; then
    grep -R --line-number --binary-files=without-match -E '^[[:space:]]*ControlMaster[[:space:]]+|\bControlMaster\b' "$p" 2>/dev/null || true
  fi
}

sshd_effective_config() {
  if command -v sshd >/dev/null 2>&1; then
    # sshd -T prints effective config; may require root depending on distro hardening
    (sshd -T 2>/dev/null || true) | grep -Ei '^(subsystem\s+sftp\s+|kerberosauthentication\s+|gssapiauthentication\s+|disableforwarding\s+|x11forwarding\s+|allowagentforwarding\s+|permituserenvironment\s+|pubkeyacceptedalgorithms\s+|kexalgorithms\s+|hostkeyalgorithms\s+|compression\s+)' || true
  fi
}

cat <<EOF
# OpenSSH Fleet Audit
# time_utc: $now_utc
# host: $host
# user: $user

## Versions
ssh:  $(get_ssh_v)
sshd: $(get_sshd_v)

## Package versions
$(pkg_versions)

## ssh_config highlights
EOF

print_ssh_config_snippet /etc/ssh/ssh_config
print_ssh_config_snippet "$HOME/.ssh/config"

cat <<EOF

## sshd effective config highlights
$(sshd_effective_config)
EOF

if [[ "$#" -gt 0 ]]; then
  echo
  echo "## Scan results"
  for p in "$@"; do
    echo
    echo "### Path: $p"
    echo "- hits: ssh -O proxy"
    scan_for_proxy_mode "$p" | head -n 50 || true
    echo "- hits: ControlMaster"
    scan_for_controlmaster "$p" | head -n 50 || true
  done
fi
EOF
```

실행 예시:

```bash
chmod +x ./openssh-fleet-audit.sh
./openssh-fleet-audit.sh /etc /usr/local/bin "$HOME/.ssh" "$HOME/src"
```

예상 출력(형태):

```text
## Versions
ssh:  OpenSSH_10.6p1, OpenSSL 3.0.2 ...
sshd: OpenSSH_10.6p1, OpenSSL 3.0.2 ...

## Package versions
openssh-client	1:10.6p1-...
openssh-server	1:10.6p1-...

## ssh_config highlights
--- /etc/ssh/ssh_config
23:ControlMaster auto
24:ControlPersist 10m
25:ControlPath ~/.ssh/cm-%C
...

## Scan results
- hits: ssh -O proxy
/path/to/script.sh:12:ssh -O proxy -S ...
```

이 리포트는 “취약점 존재/부재”를 판정하지 않습니다. 대신 실제 패치 플랜을 세울 때 필요한 근거(사용 여부, 상태 보유 기능, 영향 범위)를 남깁니다.

## 회의론과 반론: 비기본 옵션인데 패치가 그렇게 급한가

이 이슈는 조건이 붙습니다.

- `-O proxy`는 기본값이 아니고
- multiplexing proxy mode는 명시적으로 요청해야 하고
- 공격자는 “trusted but malicious server”여야 합니다[^3].

그래서 “우리랑 상관 없다”는 결론이 나올 수 있습니다. 이 반론이 성립하려면 전제가 필요합니다.

- 조직 내 어디에서도 `ssh -O proxy`를 쓰지 않는다.
- 쓰더라도 연결 대상은 전부 내가 통제하는 서버뿐이다.
- CI/개발자 노트북/공유 bastion에서 외부로 나가는 ssh 경로가 없다.

현실에서는 보통 셋 다 거짓입니다. 특히 `-O proxy`는 “내가 쓴 기억이 없는데 누군가 넣어둔” 형태로 남기 쉽습니다. CI나 bastion 스크립트는 개인 소유물이 아니라 조직 자산이고, 시간이 지나면 소유자가 사라집니다.

나는 그래서 이 반론을 이렇게 바꿉니다.

- 급한지 여부는 CVSS 숫자보다 “우리 플릿에 조건이 존재하느냐”로 판정한다.
- 조건이 없음을 증명할 수 있으면, 우선순위를 낮추는 게 맞다.
- 조건이 존재한다면, 서버가 아니라 클라이언트 업데이트를 최우선으로 잡는 게 맞다.

그리고 이번 릴리스는 “취약점 하나”가 아니라 “대규모 변경 + 운영 영향”이라는 성격도 있습니다. OpenSSH 팀은 AI 기반 리포트/스캐너 증가로 인해 더 자주 릴리스하겠다고 밝혔습니다[^1]. 릴리스 빈도가 올라가면, 개별 릴리스의 변경량이 작아져 안정적일 수도 있지만, 반대로 운영팀이 따라가야 할 사이클은 빨라집니다. 이때 필요한 건 기술적 공포 마케팅이 아니라, 롤아웃 체계 자체입니다.

## 다음 릴리스 대비까지 포함한 결론: ssh(클라이언트)는 이미 운영 보안 범위 안에 있다

OpenSSH 10.7은 단순한 “보안 패치 포함 릴리스”가 아니라, SSH를 둘러싼 운영 가정을 계속 흔드는 릴리스입니다.

- compression 제거를 향한 단계적 비활성화 예고가 들어가 있고[^1]
- classical key agreement를 더 공격적으로 끄겠다고 예고하며, “다음 릴리스에서 클라이언트의 finite field Diffie-Hellman을 기본으로 끈다”고 적었습니다[^1].
- ssh-keygen 기본 키 타입도 ed25519에서 P-384 ECDSA로 바뀌고, post-quantum composite signatures를 우선순위로 끌어올립니다[^1].

이 흐름을 보면, SSH는 더 이상 “서버에 깔린 데몬”이 아니라 “암호 민첩성 + 자동화 + 경계 기능”의 묶음으로 변하고 있습니다. 따라서 운영 보안 범위도 sshd에서 ssh(클라이언트), multiplexing, SFTP, agent까지 확대하는 쪽이 비용이 덜 듭니다. OpenSSH 10.7의 클라이언트 UAF는 그 변화를 강제하는 사건이고, 10.7p1/10.7p2 표기 혼선은 그 과정에서 인벤토리/정책/자동화가 얼마나 쉽게 흔들리는지 보여준 사례입니다.

## 참고 자료

- [OpenSSH 10.7 릴리스 노트](https://www.openssh.org/releasenotes.html)
- [OpenSSH 10.7 release-10.7 원문](https://www.openssh.org/txt/release-10.7)
- [OpenSSH Security](https://www.openssh.org/security.html)
- [oss-security 공지: OpenSSH 10.7 released](https://www.openwall.com/lists/oss-security/2026/12/28/5)
- [NVD: CVE-2026-161179](https://nvd.nist.gov/vuln/detail/CVE-2026-161179)
- [FreeBSD VuXML: OpenSSH multiple vulnerabilities (10.7 관련)](https://vuxml.freebsd.org/freebsd/ea380578-02ef-11f2-9212-bc241107513d.html)
- [GitHub Advisory Database: GHSA-9376-pfww-4rr9](https://github.com/advisories/GHSA-9376-pfww-4rr9)
- [PowerShell 7.7 GA: 운영 자동화 롤아웃 설계와 검증](https://daewooki.github.io/posts/powershell-77-ga-operational-rollout/)
- [Podman auto-update 신뢰 경계 재설계 체크리스트](https://daewooki.github.io/posts/podman-autoupdate-trust-boundary-checklist/)
- [Cursor 마켓플레이스 악성 Claude Code 확장 사고 분석](https://daewooki.github.io/posts/cursor-marketplace-claude-code-supply-chain/)
- [GitHub SSH에서 ssh-rsa(SHA-1) 차단이 남기는 운영 과제](https://daewooki.github.io/posts/github-ssh-rsa-sha1-block/)

[^1]: <https://www.openssh.org/txt/release-10.7>
[^2]: <https://www.openssh.org/releasenotes.html>
[^3]: <https://www.openssh.org/security.html>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
