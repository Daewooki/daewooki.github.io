---
title: "Python 3.15.3·3.14.11 동시 배포: 런타임 공급망 체크리스트"
description: "동시 패치 릴리스는 언어 업데이트가 아니라 베이스 이미지·manylinux·OpenSSL까지 흔드는 런타임 공급망 변경입니다."
date: 2026-12-13 18:51:59 +0900
categories: ["News", "Languages"]
tags: ["python", "supply-chain", "docker", "manylinux", "openssl", "sbom"]
render_with_liquid: false
---

## 2026-12-08 동시 배포에서 실제로 바뀐 것

Python.org에 **2026-12-08** 날짜로 Python 3.15.3과 3.14.11 소스 릴리스가 함께 게시되어 있습니다. 소스 릴리스 목록에서도 같은 날짜로 두 버전이 나란히 노출됩니다[^1]. 문서 버전 페이지도 3.15.3과 3.14.11이 모두 2026년 12월 8일 릴리스로 올라와 있습니다[^2].

이걸 단순히 “최신 Python 패치 버전 나왔다”로 처리하면 놓치는 게 많습니다. 이번 동시 배포는 (1) CPython 코드/표준라이브러리 보안 수정, (2) 플랫폼별 번들드 서드파티 라이브러리 업데이트, (3) 릴리스 산출물의 서명/해시/SBOM 제공 방식, (4) Windows 설치 경험(install manager)과 배포 매니페스트까지 한 덩어리로 움직입니다. 즉, 언어 업데이트가 아니라 런타임 공급망 이벤트로 해석하는 편이 운영 비용을 줄입니다.

릴리스 페이지 자체가 이미 이 관점을 강하게 밀고 있습니다. 3.15.3과 3.14.11 릴리스 페이지의 파일 목록에는 각 산출물에 대해 **Sigstore** 아티팩트와 **SBOM**(SPDX) 링크가 같이 붙어 있고, SHA-256 체크섬이 테이블로 제공됩니다[^3][^4]. 3.15.3 쪽에는 Windows release manifest(설치 가능한 패키지 목록과 해시를 담은 JSON)까지 산출물로 같이 올라옵니다[^3].

이 순간부터 Python 업그레이드는 “pyproject.toml에서 requires-python 올리고 끝”이 아니라, 아래 레이어를 동시에 흔드는 작업이 됩니다.

- 베이스 이미지(Docker Official Image, 사내 base image)
- manylinux/musllinux로 만드는 wheel의 ABI/툴체인
- 내부 패키지 빌드 재현성과 provenance(누가 무엇을 어떤 입력으로 빌드했는지)
- TLS/mTLS 경계(특히 번들 OpenSSL, CA bundle, FIPS 모드, cipher suite 정책)

## 왜 ‘동시 패치 릴리스’가 공급망 이벤트가 되는가

내가 운영에서 Python 업그레이드를 위험 이벤트로 취급하게 되는 트리거는 대부분 “코드 변경”이 아니라 “산출물/의존성/도구체인 변경”에서 나옵니다. 이번 3.15.3·3.14.11 동시 배포는 그 조건을 꽤 많이 만족합니다.

1) 릴리스 산출물의 종류가 소스 tarball을 넘어섭니다. python.org는 소스 릴리스뿐 아니라 Windows installer/embeddable package, macOS installer, Android/iOS 산출물을 같은 릴리스 단위로 제공합니다[^3][^4]. 운영 환경이 컨테이너든 VM이든, CI에서 어떤 산출물을 소비하는지가 제각각이라서 “한 번에 같이 흔들리는 표면적”이 커집니다.

2) SBOM과 Sigstore가 릴리스 페이지의 1급 산출물로 들어왔다는 건, 앞으로 Python 런타임 자체도 조직의 attestation 체인에 편입시키라는 신호에 가깝습니다. Helm 4 업그레이드를 배포 증명 체인 관점에서 다뤘던 것과 같은 결입니다[^5].

3) “표준라이브러리 보안 수정”이 컨테이너 런타임/빌드 파이프라인에서 곧바로 영향을 줍니다. 예를 들어, 압축/아카이브 CLI 동작(gzip/tarfile/zipfile)이나 http cookie 처리 같은 수정은, 내부에서 운영툴로 돌아가는 Python 스크립트(백업, 로그 수집, 마이그레이션, artifact 처리)에도 즉시 반영됩니다[^6][^7].

이쯤 되면 Python 버전 업그레이드의 단위는 “애플리케이션”이 아니라 “런타임 공급망”이 됩니다.

## 변경점 1: 번들드 라이브러리 업데이트가 TLS/mTLS 경계를 흔든다

이번 릴리스의 가장 운영 친화적인 출발점은 changelog의 Security 섹션입니다. 3.15.3과 3.14.11 모두 2026-12-08 릴리스로, Android/iOS/Windows 빌드에서 zstd 1.6.0 업데이트(CVE 언급 포함), 번들 libexpat 2.11.0 업데이트(CVE들 언급 포함)가 들어갑니다[^6][^7].

여기서 중요한 포인트는 “Python 표준라이브러리만 고쳤다”가 아니라, **번들드 서드파티가 움직였다**는 점입니다. 이건 다음과 같은 형태로 실서비스에 반영됩니다.

- Windows/macOS에서 python.org 배포판을 쓰는 경우: OpenSSL이 번들로 들어가는 구조라서, OpenSSL 업데이트는 곧 TLS 스택 업데이트입니다.
- Docker Official Image를 쓰는 경우: Linux에서는 대개 OS 패키지(OpenSSL/libssl 등)에 의존하는 쪽이어서, Python patch 버전 업그레이드가 곧바로 OpenSSL 업그레이드를 의미하지는 않습니다. 대신 베이스 이미지(Debian/Alpine) 업데이트 정책과 결합될 때 같이 흔들립니다.
- 내부 빌드(자체 컴파일)라면: configure 옵션과 link 방식(정적/동적, rpath, FIPS provider 포함 여부)으로 TLS의 실제 구현이 달라집니다[^8].

특히 3.15 계열 changelog에는 Windows builds와 macOS installer가 OpenSSL 3.5.10을 사용하도록 업데이트됐다는 항목이 보입니다[^6]. 같은 문서에서 Android/iOS build scripts의 OpenSSL 버전 갱신도 함께 묶여 있습니다[^6].

mTLS는 대부분 “인증서/키만 맞으면 된다” 수준이 아니라, 다음이 일치해야 사고가 적습니다.

- OpenSSL의 major/minor에 따른 기본 보안 레벨/정책 차이
- 지원 cipher suite/curve 차이
- OCSP/CRL 처리 변화
- 신뢰 store(CA bundle) 위치와 갱신 정책 차이(특히 컨테이너)

내 경우 실서비스에서 제일 자주 터지는 건 “서버 인증서 교체”가 아니라 “클라이언트 런타임 업데이트로 핸드셰이크가 미묘하게 바뀌는 케이스”였습니다. Python patch 릴리스는 그걸 만들기 좋은 조건입니다.

### 런타임의 TLS 지문을 고정해서 비교하기

업그레이드를 준비할 때는, 코드 레벨 테스트보다 먼저 “런타임 지문”부터 찍어서 diff를 내는 게 빠릅니다. 아래 스크립트는 컨테이너/VM/서버 어디서든 실행 가능하고, 운영에서 의미 있는 값만 뽑습니다.

```bash
mkdir -p scripts
cat > scripts/runtime_fingerprint.py <<'PY'
import json
import os
import platform
import ssl
import sys
import sysconfig

out = {
    "python": sys.version.replace("\n", " "),
    "python_version": platform.python_version(),
    "implementation": platform.python_implementation(),
    "abi": sys.abiflags if hasattr(sys, "abiflags") else "",
    "platform": {
        "system": platform.system(),
        "release": platform.release(),
        "machine": platform.machine(),
        "platform": platform.platform(),
    },
    "openssl": {
        "openssl_version": ssl.OPENSSL_VERSION,
        "openssl_version_info": list(getattr(ssl, "OPENSSL_VERSION_INFO", ())),
        "default_verify_paths": {
            "cafile": ssl.get_default_verify_paths().cafile,
            "capath": ssl.get_default_verify_paths().capath,
            "openssl_cafile": ssl.get_default_verify_paths().openssl_cafile,
            "openssl_capath": ssl.get_default_verify_paths().openssl_capath,
        },
    },
    "sysconfig": {
        "CC": sysconfig.get_config_var("CC"),
        "CFLAGS": sysconfig.get_config_var("CFLAGS"),
        "LDFLAGS": sysconfig.get_config_var("LDFLAGS"),
        "CONFIG_ARGS": sysconfig.get_config_var("CONFIG_ARGS"),
    },
    "env": {
        "SSL_CERT_FILE": os.environ.get("SSL_CERT_FILE"),
        "SSL_CERT_DIR": os.environ.get("SSL_CERT_DIR"),
        "REQUESTS_CA_BUNDLE": os.environ.get("REQUESTS_CA_BUNDLE"),
    },
}

print(json.dumps(out, indent=2, sort_keys=True))
PY

python scripts/runtime_fingerprint.py | head -n 40
```

예상 출력(형식):

```json
{
  "openssl": {
    "openssl_version": "OpenSSL 3.x.y ...",
    "default_verify_paths": {
      "cafile": "...",
      "capath": "..."
    }
  },
  "python_version": "3.15.3",
  "platform": {
    "system": "Linux",
    "machine": "x86_64"
  }
}
```

여기서 내가 보는 핵심은 두 개입니다.

- `openssl.openssl_version`이 바뀌었는가
- `default_verify_paths`가 바뀌었는가

mTLS 장애의 상당수는, 코드가 아니라 “어느 CA bundle을 참조하는지”에서 시작합니다. 이 스크립트는 그걸 한 번에 보여줍니다.

## 변경점 2: 빌드 체인 업데이트는 재현성과 패키징 경계까지 건드린다

이번 동시 배포에서 겉으로 잘 안 보이는데 중요한 변화가 두 가지 있습니다.

### (1) `--with-build-details-suffix`와 `build-details.json` 충돌 문제

3.14 changelog와 3.15 changelog 모두에 `--with-build-details-suffix` configure 플래그가 언급됩니다. 목적은 “동일 트리(같은 prefix)에 여러 Python 버전을 공존 설치하는 배포판”에서 `build-details.json` 충돌을 피하도록 하는 것입니다[^7][^9].

이게 왜 공급망 이슈냐면, 조직이 Python 런타임을 다음 중 하나로 운영하는 순간부터입니다.

- 시스템 Python과 애플리케이션 Python을 같은 머신에서 관리
- 여러 minor(3.14/3.15)를 병행 운용(테스트, 점진 롤아웃)
- distro 패키지 + 자체 빌드 바이너리를 섞어 사용

이 경우 “어떤 Python이 어떤 옵션으로 빌드됐는지”가 나중에 사고 원인 분석의 핵심이 됩니다. build-details 계열 메타데이터가 충돌하면, 원인 분석이 느려집니다.

### (2) sysconfig 메타데이터의 파일화

3.15 changelog에는 표준라이브러리 디렉터리에 `sysconfig.get_config_vars()` 출력의 JSON 파일을 ship한다는 항목이 보입니다[^6].

운영 관점에서는 “빌드 플래그와 ABI 경계를 런타임이 더 명시적으로 외부로 노출한다”로 읽습니다. 즉, 앞으로 native extension 빌드/재빌드, 내부 wheel 재현성, provenance 생성에서 이 정보가 더 직접적으로 쓰일 가능성이 큽니다.

이 변화가 특히 민감한 지점은 `cryptography`, `grpcio`, `uvloop`, `orjson`, `pydantic-core` 같이 native code가 끼어 있는 의존성입니다. Python patch 릴리스에 맞춰 wheel을 다시 뽑는 순간, sysconfig/컴파일러/링커 플래그가 미묘하게 바뀌면 완전히 다른 바이너리가 나옵니다.

### (3) PEP 831: frame pointers 기본 활성화는 “옵저버빌리티의 ABI”를 만든다

Python 3.15의 변경점 중 PEP 831(프레임 포인터 기본 활성화)은 성능/옵저버빌리티/디버깅에 직접 영향을 줍니다[^10][^9][^8].

문제는 여기서부터입니다. CPython만 frame pointer가 살아 있고, 조직의 C/C++/Rust 확장 모듈이나 embedding 바이너리는 기존처럼 `-fomit-frame-pointer`로 빌드되면, 스택 언와인딩이 끊기거나 프로파일러/트레이서 결과가 반쯤만 신뢰 가능한 상태가 됩니다. PEP 831은 이걸 명시적으로 경고합니다[^10].

내 기준에서는 이 시점부터 frame pointer는 “옵션”이 아니라 “빌드 체인 계약”이 됩니다. 언어 기능이 아니라 공급망 규약에 더 가깝습니다.

아래처럼 런타임에서 sysconfig를 찍어, frame pointer 플래그가 들어왔는지 확인해두면 사고가 줄었습니다.

```bash
python - <<'PY'
import sysconfig
cflags = sysconfig.get_config_var('CFLAGS') or ''
print('CFLAGS:', cflags)
print('has_frame_pointer_flag:', any(x in cflags for x in ['-fno-omit-frame-pointer', '-mno-omit-leaf-frame-pointer']))
PY
```

예상 출력(형식):

```text
CFLAGS: ... -fno-omit-frame-pointer ...
has_frame_pointer_flag: True
```

## 변경점 3: Docker Official Image는 ‘Python 태그’가 아니라 ‘공급망 포인터’다

동시 릴리스가 뜨면, 대부분의 팀은 `python:3.15` 같은 태그를 자동으로 따라가게 됩니다. 여기서 중요한 건 “Python 버전”이 아니라 “어느 소스를 어떤 체크섬으로 가져왔고, 어떤 베이스 OS 변형으로 빌드됐는지”입니다.

Docker Official Image 쪽 메타데이터를 보면 3.14는 3.14.11, 3.15는 3.15.3으로 올라가 있고, 각 버전에 대해 source tarball의 sha256과(그리고 Windows 쪽은 python.org의 exe URL과 sha256까지) 명시되어 있습니다[^11]. Docker Hub의 python 공식 이미지 페이지에서도 3.14.11 태그가 확인됩니다[^12].

이걸 공급망 관점으로 바꾸면 다음 결론이 나옵니다.

- `python:3.15`는 “Python 3.15.x”가 아니라 “docker-library/python이 선택한 최신 3.15.x + 그들이 빌드한 베이스 조합”입니다.
- 같은 3.15.3이라도 `-bookworm`, `-trixie`, `-alpine` 변형은 TLS/CA bundle/패키지 버전이 다르고, 결과적으로 mTLS 장애 양상이 달라집니다.
- 그러니 업그레이드 단위는 태그가 아니라 digest로 고정해야 합니다.

내 경우는 사내 base image를 만들 때 아래 3단계를 고정합니다.

1) Python patch 버전(예: 3.15.3)
2) 변형(예: `slim-bookworm`)
3) digest(pin)

### 베이스 이미지를 digest로 pinning하기

```bash
# 로컬에 메타데이터 확인 도구가 있다는 가정(docker buildx)
docker buildx imagetools inspect python:3.15.3-slim-bookworm | sed -n '1,120p'
```

예상 출력(형식):

```text
Name:      docker.io/library/python:3.15.3-slim-bookworm
MediaType: application/vnd.oci.image.index.v1+json
Digest:    sha256:...
Manifests:
  Name: docker.io/library/python:3.15.3-slim-bookworm@sha256:...
  Platform: linux/amd64
  ...
```

이 digest를 사내 Dockerfile에 박아 넣으면, “오늘 빌드한 이미지와 내일 빌드한 이미지가 같은가”가 훨씬 명확해집니다.

## 변경점 4: manylinux는 Python 업그레이드의 시간표를 강제로 바꾼다

Python 런타임 업그레이드가 힘든 이유는 Python 자체보다도 “wheel 생태계” 때문입니다. 특히 조직 내부 패키지에 C/C++/Rust 확장이 섞이면, Python patch 버전이 바뀌는 순간부터 빌드가 다시 돌아야 합니다.

여기서 manylinux는 단순한 태그가 아니라 “배포 가능 범위”를 결정하는 정책입니다. manylinux 프로젝트는 `manylinux2014`, `manylinux_2_28`, `manylinux_2_34` 등 여러 이미지를 지원하고, 각 이미지가 어떤 glibc 기준과 어떤 툴체인인지 문서로 공개합니다[^13]. manylinux의 큰 방향성은 PEP 600이 설명하는 `manylinux_x_y` 규약 쪽입니다[^14].

이 조합에서 내가 실제로 겪는 운영 문제는 대체로 다음 둘 중 하나였습니다.

- 런타임은 올렸는데, 내부 바이너리 wheel이 해당 Python ABI를 아직 못 따라옴
- manylinux 정책을 올렸는데, 고객/사내 레거시 런타임(glibc 낮은 구간)이 못 따라옴

그래서 Python patch 릴리스 동시 배포 같은 이벤트가 오면, 나는 업그레이드 윈도우를 이렇게 재설계합니다.

- 런타임 업그레이드(컨테이너/VM)와 wheel rebuild를 같은 스프린트로 묶지 않는다.
- wheel을 먼저 dual-publish(예: cp314/cp315) 가능하게 만들고, 런타임을 천천히 따라간다.
- manylinux 정책 변경은 Python 업그레이드와 분리한다.

manylinux README에는 OpenSSL 같은 시스템 의존 패키지가 이미지마다 설치 방식이 달라진다는 예시가 직접 들어 있습니다[^13]. 운영 입장에서는 이게 “wheel 빌드 스크립트가 배포판/이미지 정책에 결합된다”는 뜻입니다. 공급망 관점으로 안 보면 계속 같은 실수를 반복합니다.

## Windows 배포 경험 재설계: install manager와 release manifest

이번 동시 배포에서 Windows 쪽 변화는 언어 기능보다 더 큰 의미가 있습니다. Python Insider의 릴리스 공지에는 Windows installer가 새로운 install manager로 대체되는 흐름이 명시되어 있고, Windows release manifest(JSON)가 “설치 가능한 패키지 목록과 URL, 해시”를 담고 있다는 설명이 들어 있습니다[^15].

Windows 문서에서도 install manager가 전면에 등장하고, 배포/프로비저닝 관점의 내용(WinGet 다운로드, 엔터프라이즈 배포 수단 힌트 등)이 이미 문서화되어 있습니다[^16].

이 변화는 Windows에서 Python을 쓰는 조직에게는 단순 편의 기능이 아닙니다.

- 런타임 설치가 “사람이 exe 더블클릭”에서 “매니페스트 기반 설치”로 이동합니다.
- 산출물 해시가 공식적으로 제공되면서, 조직의 allowlist/승인 플로우를 만들 근거가 생깁니다.
- 반대로 말하면, install manager/manifest를 추적하지 않으면 “어느 런타임이 언제 깔렸는지”가 더 불투명해질 수 있습니다.

내가 Windows 런타임을 운영할 때는, install manager 도입을 “개발자 편의”로만 보면 실패하고 “런타임 공급망 메타데이터를 표준화하는 사건”으로 보면 성공 확률이 올라갔습니다.

## 반론과 회의론: 패치 릴리스는 원래 자주 나오지 않나

패치 릴리스가 자주 나오는 건 맞습니다. PEP 745도 3.14가 대략 두 달 주기로 bugfix 업데이트를 받는다고 적고 있고, 이후에는 security fix(source only)로 전환된다는 일정까지 설명합니다[^17].

그런데 이번 케이스에서 “그냥 패치 릴리스”로 보기 어려운 이유는, 패치 릴리스의 주기가 아니라 패치 릴리스가 움직이는 공급망 표면적이 커졌기 때문입니다.

- 릴리스 파일에 Sigstore/SBOM이 기본으로 붙어 나옵니다[^3][^4].
- Windows는 install manager와 release manifest라는 새 배포 경로가 같이 움직입니다[^15].
- OpenSSL 같은 핵심 의존성이 번들 형태로 Windows/macOS 산출물에 영향을 줍니다[^6].

이 조건이 갖춰지면, 패치 릴리스도 CI/CD 관점에서는 “릴리스 열차가 도착했다”가 아니라 “공급망의 새로운 스냅샷이 배포됐다”가 됩니다.

내가 예전에 Python security-only 릴리스에서도 공급망이 흔들리는 포인트를 따로 정리했던 이유가 여기에 있습니다[^18].

## 앞으로 지켜볼 것: 3.14/3.15 병행 운영이 기본값이 되는 구간

동시 배포 자체는 이상한 이벤트가 아닐 수 있습니다. 다만 조직이 3.14와 3.15를 동시에 지원해야 하는 시기는 더 길어질 가능성이 큽니다.

- 릴리스 스케줄상 3.14는 bugfix 기간과 security-only 기간을 거치며 장수합니다[^17].
- 동시에 최신 기능/성능/옵저버빌리티는 3.15로 당겨질 가능성이 큽니다(PEP 831 같은 변화는 특히 그렇습니다)[^10].

그래서 “하나의 Python으로 통일”이 아니라 “멀티 런타임 운영”이 비용을 줄이는 국면이 옵니다. 이 방향성 자체는 이미 여러 번 겪었습니다[^19].

## 이번 동시 배포를 ‘런타임 공급망 이벤트’로 처리하는 체크리스트

아래 체크리스트는 애플리케이션 포팅 체크가 아니라, 런타임/이미지/빌드체인 관점의 최소 점검 목록입니다. 나는 이 순서대로 확인하면 업그레이드 후 mTLS/빌드 장애의 재현 시간이 짧아졌습니다.

### 1) “업그레이드 대상 런타임”을 산출물 단위로 쪼개기

- 소스 tarball로 빌드하는가, python.org 바이너리를 쓰는가
- Docker Official Image를 쓰는가, 사내 base image를 만드는가
- Windows/macOS 개발자 환경은 python.org 배포판인가, 패키지 매니저인가

릴리스 페이지에서 파일 목록을 보고 산출물 단위를 먼저 확정하는 게 빠릅니다[^3][^4].

### 2) 소스 tarball 체크섬을 CI에서 강제하기

docker-library/python이 관리하는 versions.json에도 3.15.3/3.14.11 소스 tarball sha256이 들어 있습니다[^11]. 이 값은 내부 재현 빌드에서도 그대로 쓸 수 있습니다.

```bash
cat > scripts/verify_cpython_tarball.sh <<'SH'
set -euo pipefail

ver="$1"           # 3.15.3
sha_expected="$2"  # sha256

url="https://www.python.org/ftp/python/${ver}/Python-${ver}.tar.xz"
file="Python-${ver}.tar.xz"

curl -fsSLo "$file" "$url"
sha_actual="$(sha256sum "$file" | awk '{print $1}')"

if [ "$sha_actual" != "$sha_expected" ]; then
  echo "SHA256 mismatch: expected=$sha_expected actual=$sha_actual" >&2
  exit 2
fi

echo "OK: $file sha256=$sha_actual"
SH
chmod +x scripts/verify_cpython_tarball.sh

# 3.15.3 (xz) sha256는 versions.json과 python.org 릴리스 페이지에 노출됨
./scripts/verify_cpython_tarball.sh 3.15.3 56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8

# 3.14.11 (xz)
./scripts/verify_cpython_tarball.sh 3.14.11 700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
```

예상 출력:

```text
OK: Python-3.15.3.tar.xz sha256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
OK: Python-3.14.11.tar.xz sha256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
```

### 3) OpenSSL 경계 점검(특히 mTLS)

- `ssl.OPENSSL_VERSION` 확인
- CA bundle 경로 확인(`ssl.get_default_verify_paths()`)
- 서비스가 요구하는 cipher suite/프로토콜 버전/클라이언트 인증서 포맷이 런타임에 의해 바뀌지 않는지 확인

Windows/macOS 배포판은 번들 OpenSSL 업데이트가 changelog에 직접 보입니다[^6].

### 4) 베이스 이미지 태그를 patch+digest로 고정

- `python:3.15` 대신 `python:3.15.3-<variant>@sha256:...`
- 사내 base image로 한 번 더 감싸고, 애플리케이션은 사내 base image를 참조

Docker Official Image가 어떤 버전을 참조하는지 versions.json으로 확인할 수 있습니다[^11].

### 5) 내부 wheel 빌드 재현성: manylinux 정책과 Python 업그레이드를 분리

- manylinux 이미지/정책을 먼저 확정하고(pypa/manylinux 문서 기준), Python 버전을 그 안에서 병행 지원
- `manylinux2014` → `manylinux_2_28` 같은 점프는 런타임 업그레이드와 같은 스프린트에 넣지 않기

manylinux의 지원 범위와 이미지 목록은 README에 정리되어 있습니다[^13]. 정책 자체는 PEP 600이 배경입니다[^14].

### 6) 빌드 메타데이터 충돌/드리프트 방지

- 여러 Python을 같은 prefix에 놓는 구조라면 `build-details.json` 충돌 가능성을 가정
- configure 플래그(`--with-build-details-suffix`)를 distro/빌드 시스템에 반영할지 검토

changelog와 What’s new에 이 플래그가 언급됩니다[^7][^9].

### 7) 옵저버빌리티 체인 점검(PEP 831)

- Python 3.15+에서 frame pointer 기본 활성화가 들어오면, native extension/embedding 바이너리의 빌드 플래그까지 같이 맞추는 게 비용이 적습니다.

근거는 PEP 831과 공식 문서에 있습니다[^10][^8].

### 8) 릴리스 산출물의 서명/메타데이터를 감사 이벤트로 취급

- 릴리스 페이지가 Sigstore/SBOM 링크를 제공한다는 사실 자체가, 조직의 정책(allowlist, SBOM 수집, provenance)과 결합될 포인트입니다.

3.15.3과 3.14.11 릴리스 페이지 모두 파일별 Sigstore/SBOM 링크가 포함되어 있습니다[^3][^4].

### 9) Windows는 install manager/manifest를 별도 트랙으로 운영

- install manager 도입은 “개발자 설치 UX”가 아니라 “런타임 배포 체계” 변경입니다.
- release manifest(JSON)는 내부 승인/캐시/프록시 체계에 연결될 수 있습니다.

릴리스 공지에서 이 의도가 비교적 명확하게 드러납니다[^15].

### 10) 결론: 업그레이드 계획의 주어를 ‘Python’에서 ‘런타임 공급망’으로 바꾸기

3.15.3·3.14.11 동시 배포는 “3.15를 올릴까 말까”가 아니라 “조직이 Python 런타임을 어떤 공급망 스냅샷으로 소비할지”를 결정하는 이벤트였습니다. 이 관점으로 바꾸면, 베이스 이미지와 manylinux, 내부 wheel 재현성과 mTLS 경계 점검이 업그레이드의 본체가 됩니다.

## 참고 자료

- [Python Source Releases](https://www.python.org/getit/source/)
- [Python documentation by version](https://www.python.org/doc/versions/)
- [Python 3.15.3 release page](https://www.python.org/downloads/release/python-3153/)
- [Python 3.14.11 release page](https://www.python.org/downloads/release/python-31411/)
- [Python 3.15.3 changelog](https://docs.python.org/3/whatsnew/changelog.html)
- [Python 3.14.11 changelog](https://docs.python.org/3.14/whatsnew/changelog.html)
- [Python Insider 공지](https://blog.python.org/2026/12/python-3153-31411/)
- [docker-library/python](https://github.com/docker-library/python)
- [docker-library/python versions.json](https://github.com/docker-library/python/blob/master/versions.json)
- [python Docker Official Image](https://hub.docker.com/_/python)
- [pypa/manylinux README](https://github.com/pypa/manylinux/blob/main/README.rst)
- [PEP 600](https://peps.python.org/pep-0600/)
- [PEP 745](https://peps.python.org/pep-0745/)
- [PEP 831](https://peps.python.org/pep-0831/)
- [What’s new in Python 3.15](https://docs.python.org/3.15/whatsnew/3.15.html)
- [Configure Python](https://docs.python.org/3/using/configure.html)
- [Using Python on Windows](https://docs.python.org/3/using/windows.html)

[^1]: <https://www.python.org/getit/source/>
[^2]: <https://www.python.org/doc/versions/>
[^3]: <https://www.python.org/downloads/release/python-3153/>
[^4]: <https://www.python.org/downloads/release/python-31411/>
[^5]: <https://daewooki.github.io/posts/helm4-upgrade-deployment-attestation-chain/>
[^6]: <https://docs.python.org/3/whatsnew/changelog.html>
[^7]: <https://docs.python.org/3.14/whatsnew/changelog.html>
[^8]: <https://docs.python.org/3/using/configure.html>
[^9]: <https://docs.python.org/3.15/whatsnew/3.15.html>
[^10]: <https://peps.python.org/pep-0831/>
[^11]: <https://github.com/docker-library/python/blob/master/versions.json>
[^12]: <https://hub.docker.com/_/python>
[^13]: <https://github.com/pypa/manylinux/blob/main/README.rst>
[^14]: <https://peps.python.org/pep-0600/>
[^15]: <https://blog.python.org/2026/12/python-3153-31411/>
[^16]: <https://docs.python.org/3/using/windows.html>
[^17]: <https://peps.python.org/pep-0745/>
[^18]: <https://daewooki.github.io/posts/python-security-only-source-release-supply-chain/>
[^19]: <https://daewooki.github.io/posts/python-multi-runtime-lifecycle-upgrade/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
