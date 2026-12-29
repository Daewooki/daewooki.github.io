---
title: "Apache HTTP Server 2.4.72 보안 업데이트: HTTP/2·TLS 노출면 점검 플로우"
description: "2.4.72 패치 자체보다 중요한 건 httpd가 어디에 숨어 있고, HTTP/2·TLS 경로가 실제로 열려 있는지 증명하는 일입니다."
date: 2026-12-29 10:30:03 +0900
categories: ["Web", "Apache httpd"]
tags: ["apache-httpd", "http2", "mod-ssl", "cve", "proxy-chain", "security-ops"]
render_with_liquid: false
---

## 2.4.72에서 실제로 위험한 축: HTTP/2와 TLS가 만나는 지점

Apache HTTP Server 2.4.72는 2026-12-09에 릴리스됐고, 2.4 계열에서 14개의 보안 이슈를 한 번에 정리했습니다. 릴리스 공지와 공식 취약점 목록이 같은 날 갱신됐습니다.[^1]

이번 묶음에서 운영자가 먼저 분리해서 봐야 하는 축은 2개입니다.

- HTTP/2를 처리하는 mod_http2 경로
- TLS를 처리하는 mod_ssl 경로

둘 다 켜져 있어도 항상 취약한 건 아니고, 반대로 프록시 체인에서 외부에서 보이는 HTTP/2가 곧바로 Apache까지 HTTP/2로 이어진다는 보장도 없습니다. 2026-12 중순에 공지/요약 글이 쏟아졌던 이유는, 조건부이긴 해도 critical 급이 HTTP/2 경로에 걸려 있고, PoC 언급까지 같이 따라왔기 때문입니다. NHS England Digital의 CC-4917 알림은 CVE-2026-137827에 대해 DoS 크래시를 재현하는 공개 PoC가 있고, NHS 쪽 평가는 exploitation likely라고 적었습니다.[^2]

### 핵심 CVE 3개를 “구성 조건”으로 해석하기

운영 가이드로 만들려면 CVE 이름을 외우는 게 아니라, 내 시스템에서 그 조건이 성립하는지 빠르게 판별할 수 있어야 합니다.

1) **CVE-2026-137827 (critical)**

- 내용: mod_http2의 동기화 문제로 heap corruption/크래시, RCE 가능성까지 언급
- 영향 조건(공식 설명): HTTP/2가 enabled이고, 클라이언트 주소에 대한 reverse DNS lookup이 수행되는 구성에서만 영향
- 예시로 언급된 reverse DNS 트리거: `Require host`, `HostnameLookups On`

공식 취약점 페이지/CHANGES_2.4.72 모두 같은 조건을 명시합니다.[^3]

여기서 중요한 운영 포인트는 reverse DNS가 “로그를 보기 위해 HostnameLookups를 켰을 때만” 생기는 게 아니라는 점입니다. Apache core 문서에는 `mod_authz_host`로 hostname 기반 접근제어를 하면 HostnameLookups 설정과 무관하게 double reverse lookup이 수행된다고 적혀 있습니다.[^4]

즉, HostnameLookups는 Off인데도 `Require host some.corp.example` 같은 규칙이 있으면 조건이 성립할 수 있습니다.

2) **CVE-2026-130807 (important, 그러나 영향은 무겁게 봐야 함)**

- 내용: mod_ssl UAF, HTTP/2 연결 진행 중 TLS protocol error를 던지는 방식으로 크래시 또는 code execution 가능성
- 영향 조건: HTTP/2 over TLS, 즉 Apache가 `Protocols h2`로 HTTPS에서 HTTP/2를 직접 처리하는 형태

Red Hat CVE 페이지는 “HTTP/2 enabled over TLS(Protocols h2)”를 조건으로 명시합니다.[^5]

Okta 보안 블로그도 2026-12-15자 글에서 CVE-2026-130807을 대표 이슈로 언급하면서, active HTTP/2 connection에서 TLS protocol error를 보내 트리거한다고 요약했습니다.[^6]

3) **CVE-2026-121991 (important)**

- 내용: mod_ssl UAF로 per-directory `SSLVerifyClient`를 쓰는 구성에서 인증서 기반 접근제어 우회 가능성까지 언급
- 영향 조건: per-directory context에서 SSLVerifyClient가 바뀌는 구성(디렉터리/Location 단위 mTLS 같은 운영 패턴)

CHANGES_2.4.72에는 “per-directory SSLVerifyClient” 및 UAF, 그리고 “certificate identity 기반 access control bypass”가 정리돼 있습니다.[^7]

mod_ssl 공식 문서도 `SSLVerifyClient`가 per-server와 per-directory에서 다르게 동작하며, per-directory에서는 request를 읽은 뒤 response 전에 SSL renegotiation을 강제한다고 설명합니다.[^8]

이 3개만 봐도 결론이 하나 나옵니다.

- 2.4.72로 업그레이드(또는 벤더 backport 적용)는 장기적으로 필요하다.
- 하지만 연말 freeze로 당장 재시작/업그레이드가 막혀 있어도, **HTTP/2와 TLS가 Apache에서 실제로 열려 있는지**는 지금 바로 증명할 수 있다.

## 단순 업그레이드가 실패하는 이유: httpd는 자주 “내 소유가 아닌 형태”로 들어온다

운영 현장에서 Apache httpd는 대개 3가지로 섞여 들어옵니다.

- 내가 직접 설치/운영하는 httpd (VM/베어메탈의 패키지, 또는 내 Dockerfile에서 설치)
- 임베디드/벤더 번들 (상용 제품, 어플라이언스, 특정 솔루션의 내부 구성요소)
- 사이드카/유사-사이드카 (서비스 메쉬/보안 에이전트/프록시가 붙으면서, 앱 컨테이너와 별개로 웹서버가 섞인 형태)

이때 취약점 대응이 흔히 깨지는 지점은 “자산 목록”이 서버/배포 단위로만 있고, 바이너리/모듈 단위로 내려가지 않는다는 것입니다.

- Kubernetes에서 이미지 태그만 보고 넘어가면, 베이스 이미지에 httpd가 들어 있는지 놓칩니다.
- 동일 Pod 안에 app + httpd가 같이 들어 있는 구성(예: vendor image)에서는, 애플리케이션 담당 팀이 httpd 존재 자체를 모르는 경우도 있습니다.
- ingress가 Nginx/Envoy라서 우리는 Apache를 안 쓴다고 생각했는데, 내부 특정 워크로드가 `httpd:2.4` 같은 베이스를 쓰는 경우도 있습니다.

Docker Official Image로도 httpd 2.4.72 태그가 이미 올라와 있고(`2.4.72`, `latest` 등), 이 말은 “업그레이드된 이미지가 존재한다”는 의미이자 “반대로 2.4.71 이하를 고정한 이미지가 남아 있을 확률도 높다”는 의미입니다.[^9]

따라서 이번 대응의 1단계는 패치 공지 정리가 아니라, **httpd가 실제 어디에 있는지 찾는 것**입니다.

## 1단계: 임베디드/사이드카/벤더 번들까지 httpd 인벤토리 만들기

여기서는 두 가지 접근을 같이 씁니다.

- 빠른 탐색: 실행 중인 런타임에서 프로세스/바이너리로 확인
- 넓은 탐색: 이미지/아티팩트를 SBOM으로 스캔

둘 중 하나만 하면 구멍이 생깁니다.

- 런타임 스캔만 하면: 배포는 되어 있지만 트래픽이 없어 스케일 0인 워크로드, 또는 DR 환경을 놓칩니다.
- 이미지 스캔만 하면: 런타임에서 실제로 어떤 설정으로 HTTP/2가 켜졌는지, 어떤 프록시 체인에 붙었는지 판단이 안 됩니다.

### (A) Kubernetes 기준: 클러스터에서 이미지 목록 뽑기

```bash
kubectl get deploy,statefulset,daemonset -A -o json \
  | jq -r '.items[]
    | .metadata.namespace as $ns
    | .metadata.name as $name
    | .spec.template.spec.containers[]?
    | "\($ns)\t\($name)\t\(.name)\t\(.image)"' \
  | sort -u > images.tsv

head -n 20 images.tsv
```

예상 출력(형식):

```text
default	payments	web	registry.example.com/payments/web:2026.12.18
security	waf-sidecar	waf	registry.example.com/vendor/waf:4.9.2
...
```

이 파일이 이후 SBOM 스캔의 입력이 됩니다.

### (B) SBOM 기반: 이미지에서 httpd/apache2 패키지 및 바이너리 흔적 찾기

Syft 같은 SBOM 도구는 “내가 설치했다고 생각하지 않는 컴포넌트”를 찾아내는 데 유용합니다. 여기서는 Syft JSON을 파싱해서, 이미지별로 httpd 흔적을 뽑는 스크립트를 사용합니다.

#### 의존성

- Python 3.11+
- syft (Anchore)
- jq
- docker 또는 containerd 기반 환경(이미지를 pull할 수 있어야 함)

#### 스크립트: `audit_httpd_inventory.py`

```python
#!/usr/bin/env python3
import argparse
import json
import subprocess
import sys
from dataclasses import dataclass

NEEDLE_NAMES = {
    "apache2", "apache2-bin", "apache2-utils",
    "httpd", "httpd-tools", "apache-httpd",
}

@dataclass
class Finding:
    image: str
    name: str
    version: str
    purl: str

def run(cmd: list[str]) -> str:
    p = subprocess.run(cmd, stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True)
    if p.returncode != 0:
        sys.stderr.write(p.stderr)
        raise SystemExit(p.returncode)
    return p.stdout

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--images", required=True, help="images.txt (one image ref per line)")
    ap.add_argument("--syft", default="syft")
    args = ap.parse_args()

    images = [l.strip() for l in open(args.images) if l.strip() and not l.startswith("#")]
    findings: list[Finding] = []

    for img in images:
        # syft <image> -o json
        out = run([args.syft, img, "-o", "json"])
        doc = json.loads(out)
        for art in doc.get("artifacts", []):
            name = (art.get("name") or "").lower()
            if name in NEEDLE_NAMES:
                findings.append(Finding(
                    image=img,
                    name=art.get("name", ""),
                    version=art.get("version", ""),
                    purl=art.get("purl", ""),
                ))

    # Print as TSV
    print("image\tpackage\tversion\tpurl")
    for f in findings:
        print(f"{f.image}\t{f.name}\t{f.version}\t{f.purl}")

if __name__ == "__main__":
    main()
```

#### 실행

1) 이미지 목록 파일 만들기

```bash
cut -f4 images.tsv | sort -u > images.txt
```

2) 스캔

```bash
python3 audit_httpd_inventory.py --images images.txt \
  | tee httpd-inventory.tsv
```

예상 출력(형식):

```text
image	package	version	purl
registry.example.com/legacy/web:1.8.4	httpd	2.4.69	pkg:rpm/httpd@2.4.69-...
registry.example.com/vendor/appliance:7.2.1	apache2	2.4.71	pkg:deb/debian/apache2@2.4.71-...
...
```

여기서부터는 2가지 분기가 생깁니다.

- 패키지 이름/버전이 명확히 나온다 → 우선순위 산정이 쉽다
- 패키지로 안 나오고 바이너리만 들어있다(정적 번들, /opt 아래 설치 등) → 런타임/파일시스템 기반 추가 탐색이 필요

### (C) 런타임 기준: 프로세스에서 httpd 존재를 확인

컨테이너/서버에 따라 `apache2ctl`이 없을 수도 있으니, 프로세스-우선으로 봅니다.

```bash
# 리눅스 호스트
ps auxww | egrep '(^|/)(httpd|apache2)(\s|$)' | grep -v egrep

# systemd 기반
systemctl status httpd --no-pager || true
systemctl status apache2 --no-pager || true
```

컨테이너 내부에서는 아래 정도가 현실적입니다.

```bash
docker exec -it <container> sh -lc '
  ps auxww | egrep "(^|/)(httpd|apache2)(\s|$)" | grep -v egrep || true
  command -v httpd && httpd -v || true
  command -v apache2ctl && apache2ctl -v || true
'
```

여기서 버전 문자열이 2.4.71 이하로 나오면 2.4.72(또는 벤더 backport) 적용 후보로 바로 올라갑니다.

다만 이 시점부터는 “버전”만 보면 안 됩니다. 다음 단계는 HTTP/2·TLS 노출면이 실제로 열려 있는지를 구성으로 판별해야 합니다.

## 2단계: HTTP/2·TLS 경로만 영향받는 구성을 식별하기

Apache에서 HTTP/2는 자동으로 켜지지 않습니다. mod_http2 문서는 HTTP/2를 쓰려면 `Protocols`로 명시적으로 활성화해야 한다고 적습니다.[^10]

또한 `Protocols`에 `h2`/`h2c`가 없으면 HTTP/2 preamble 자체를 검사하지 않으므로, 연결이 HTTP/2로 들어올 경로가 닫힙니다.[^11]

즉, 운영 점검의 축은 아래처럼 정리됩니다.

- (1) Apache가 HTTP/2를 받는가? (`Protocols h2` 또는 `Protocols h2c`)
- (2) Apache가 reverse DNS lookup을 수행하는가? (`HostnameLookups` 또는 hostname 기반 접근제어)
- (3) Apache가 TLS를 직접 처리하는가? (HTTPS vhost, mod_ssl)
- (4) per-directory mTLS 같은 “디렉터리 단위 SSLVerifyClient”를 쓰는가?

이 4개에 따라 CVE-2026-137827 / 130807 / 121991의 도달 가능성이 갈립니다.

### (A) 설정 파일에서 HTTP/2 enable 여부를 잡아내는 방법

HTTP/2 enable 여부는 결국 `Protocols`로 귀결됩니다.

Apache core 문서의 `Protocols` 설명은 기본값이 `http/1.1`이고, HTTP/2를 지원하려면 예시처럼 `Protocols h2 http/1.1`을 추가하라고 되어 있습니다.[^12]

실전에서는 “어느 vhost에만 켜져 있는지”가 중요합니다. `Protocols`는 server config에도, vhost에도 들어갈 수 있고, vhost에 있는 값이 base server 설정을 대체할 수 있습니다.[^12]

그래서 grep는 두 단계가 필요합니다.

```bash
# Debian/Ubuntu 계열(관례)
grep -RIn --exclude-dir=mods-enabled --exclude-dir=mods-available \
  -E '^[[:space:]]*Protocols[[:space:]]+' /etc/apache2 \
  || true

# RHEL 계열(관례)
grep -RIn -E '^[[:space:]]*Protocols[[:space:]]+' /etc/httpd \
  || true
```

그리고 결과를 이렇게 읽습니다.

- `Protocols h2 http/1.1` → HTTPS에서 Apache가 HTTP/2를 직접 협상(ALPN)할 수 있음
- `Protocols h2 h2c http/1.1` → HTTPS + HTTP(평문) 모두에서 HTTP/2가 들어올 수 있음
- `Protocols http/1.1` 또는 Protocols 라인 자체가 없음 → HTTP/2 경로 닫힘

### (B) reverse DNS lookup이 실제로 발생하는 조건

CVE-2026-137827의 조건인 reverse DNS lookup은 다음 두 갈래로 발생합니다.

1) HostnameLookups 자체를 On/Double로 켜는 경우

`HostnameLookups`는 client IP에 대한 DNS lookup을 수행하도록 하는 core directive입니다.[^4]

2) hostname 기반 접근제어(Require host 등)가 있는 경우

여기가 함정입니다. Apache core 문서는 `mod_authz_host`로 hostname 기반 접근제어를 쓰면 HostnameLookups 설정과 무관하게 double reverse lookup이 수행된다고 못 박습니다.[^4]

따라서 점검은 HostnameLookups만 보면 부족하고, 접근제어 규칙까지 같이 봐야 합니다.

```bash
# reverse DNS를 트리거할 수 있는 설정 흔적 찾기
# - HostnameLookups
# - Require host
# - (구형) Allow from domain / Deny from domain
#   이건 mod_access_compat 경로지만, hostname 기반이면 결국 rDNS 비용/위험이 생깁니다.

grep -RIn -E '^[[:space:]]*HostnameLookups[[:space:]]+' /etc/apache2 /etc/httpd 2>/dev/null || true

grep -RIn -E '^[[:space:]]*Require[[:space:]]+host[[:space:]]+' /etc/apache2 /etc/httpd 2>/dev/null || true

grep -RIn -E '^[[:space:]]*(Allow|Deny)[[:space:]]+from[[:space:]]+[^0-9]+' /etc/apache2 /etc/httpd 2>/dev/null || true
```

이때 운영적으로는 “해당 규칙이 실제로 HTTP/2 요청이 들어오는 vhost/Location에 적용되는가”까지 좁혀야 합니다.

- `Require host`가 오직 내부 관리자망(/admin)에서만 쓰인다
- 그리고 그 /admin vhost는 HTTP/2를 켜지 않았다

같은 경우는 우선순위가 내려갑니다.

### (C) TLS가 Apache에서 종료되는지 확인하기

CVE-2026-130807 / 121991는 mod_ssl 경로가 전제입니다. 즉, TLS를 Apache가 직접 받는 경우가 문제입니다.

- ALB에서 TLS 종료 → 백엔드 Apache는 HTTP만 받음 → mod_ssl 이슈는 도달 불가
- NLB(TCP)로 TLS 패스스루 → 백엔드 Apache가 TLS 종료 → mod_ssl 이슈 도달 가능
- Envoy/Nginx가 재암호화(re-encrypt) → Apache가 내부에서도 TLS를 받음 → 도달 가능

구성 파일 관점에서는 아래를 찾습니다.

```bash
# TLS vhost 흔적
# 관례적으로 :443 VirtualHost, SSLEngine on, SSLCertificateFile 등

grep -RIn -E '<VirtualHost[^>]*:443>|^[[:space:]]*SSLEngine[[:space:]]+on|^[[:space:]]*SSLCertificateFile[[:space:]]+' \
  /etc/apache2 /etc/httpd 2>/dev/null || true

# 모듈 로딩 확인(가능한 경우)
apache2ctl -M 2>/dev/null | egrep 'ssl|http2' || true
httpd -M 2>/dev/null | egrep 'ssl|http2' || true
```

### (D) per-directory SSLVerifyClient를 쓰는지 확인하기

mod_ssl 문서에 따르면 `SSLVerifyClient`는 per-directory context에서 SSL renegotiation을 강제합니다.[^8]

CVE-2026-121991는 바로 이 운영 패턴(특정 URL만 mTLS 적용)이 흔한 환경에서 영향이 커질 수 있습니다.

```bash
# per-directory SSLVerifyClient 흔적 (Location/Directory/Files 블록 안 포함 여부까지는 추가 분석 필요)
grep -RIn -E '^[[:space:]]*SSLVerifyClient[[:space:]]+' /etc/apache2 /etc/httpd 2>/dev/null || true
```

여기까지가 “Apache 내부 구성”만으로 가능한 판별입니다.

하지만 이 글의 관점에서는 한 단계가 더 중요합니다. 프록시 체인에서 실제로 HTTP/2가 Apache까지 도달하느냐입니다.

## 3단계: 프록시 체인(Envoy/Nginx/ALB 뒤)에서 취약 경로가 열려 있는지 검증하기

외부에서 `curl --http2`가 성공했다고 해서 Apache가 HTTP/2를 처리하고 있다는 결론을 내리면, 거의 항상 틀립니다.

- Nginx는 보통 클라이언트와는 HTTP/2로 말해도, upstream은 HTTP/1.1로 프록시합니다.
- F5/NGINX 쪽에서도 과거 문서에서 `proxy_pass`로 HTTP/2 upstream을 구성할 수 있다는 식의 잘못된 문장이 있었고, 정정 코멘트가 붙어 있습니다.[^13]

즉, 체인 점검은 “Downstream(클라이언트→엣지)”와 “Upstream(엣지→Apache)”를 분리해야 합니다.

내가 예전에 프록시 체인 보안 이슈를 다룰 때도 이 분리가 핵심이었고, 이번에도 똑같이 적용됩니다.

- [Apache httpd 2.4.69: HTTP/2 패치가 프록시 체인에 미치는 영향](https://daewooki.github.io/posts/apache-httpd-2469-proxy-chain-security/)
- [NGINX HTTP/2 치명 결함 공지 이후, 영향이 갈리는 지점들](https://daewooki.github.io/posts/nginx-http2-cve-inventory-mitigation/)

### (A) 외부에서 보이는 HTTP/2는 “엣지까지의 사실”일 뿐이다

먼저 도메인 기준으로 HTTP/2 협상 여부를 확인합니다.

```bash
# 1) TLS ALPN으로 h2 협상 확인
openssl s_client -connect example.com:443 -servername example.com -alpn h2 -tls1_2 < /dev/null 2>/dev/null \
  | egrep -i 'alpn protocol|subject=|issuer=' || true

# 2) curl로 실제 프로토콜 확인
curl -sS -o /dev/null -D- --http2 https://example.com/ \
  | head -n 20
```

여기서 `HTTP/2 200` 같은 응답을 봤다면, 적어도 엣지(ALB/CloudFront/Nginx/Envoy)는 HTTP/2를 받고 있습니다.

하지만 이번 CVE들, 특히 CVE-2026-137827 / 130807은 “Apache가 HTTP/2를 처리할 때”의 이야기입니다. 따라서 다음 질문이 필요합니다.

- 엣지가 Apache로 보낼 때도 HTTP/2인가?

### (B) ALB 뒤에 Apache가 있는 경우: target group ProtocolVersion이 핵심

AWS ALB는 기본적으로 targets로 HTTP/1.1을 보냅니다. 다만 target group의 protocol version 설정으로 HTTP/2나 gRPC로도 보낼 수 있습니다. AWS 문서에 “기본은 HTTP/1.1이고, protocol version으로 HTTP/2 또는 gRPC를 targets로 보낼 수 있다”고 명시돼 있습니다.[^14]

이건 Apache 입장에서 엄청 중요한 차이를 만듭니다.

- ALB → targets가 HTTP1이면: Apache mod_http2 경로가 아예 안 열릴 수 있음
- ALB → targets가 HTTP2이면: Apache mod_http2 경로가 열릴 수 있음(backend까지 HTTP/2)

AWS CLI에서 `ProtocolVersion`을 직접 확인할 수 있습니다. CLI 레퍼런스는 `ProtocolVersion` 값이 `HTTP1`, `HTTP2`, `GRPC`라고 설명합니다.[^15]

```bash
aws elbv2 describe-target-groups --target-group-arns <tg-arn> \
  --query 'TargetGroups[0].{Protocol:Protocol,ProtocolVersion:ProtocolVersion,Port:Port,Health:HealthCheckProtocol}' \
  --output table
```

예상 출력(형식):

```text
----------------------------------------------
|              DescribeTargetGroups          |
+----------------+--------------------------+
|     Health     |  HTTP                    |
|     Port       |  80                      |
|     Protocol   |  HTTP                    |
| ProtocolVersion|  HTTP1                   |
+----------------+--------------------------+
```

이 표에서 `ProtocolVersion`이 `HTTP2`로 보이면, 엣지에서 Apache까지 HTTP/2가 이어질 가능성이 생깁니다.

반대로 `HTTP1`이면, 설령 도메인이 HTTP/2를 지원하더라도 Apache는 HTTP/2 요청을 받지 않을 수 있습니다.

### (C) Envoy 사이드카/게이트웨이 뒤에 Apache가 있는 경우: upstream http2 설정을 찾는다

Envoy는 upstream으로 HTTP/2를 쓰려면 cluster에 `http2_protocol_options` 같은 설정이 들어가야 합니다.

Envoy 공식 문서에는 “TLS에서 ALPN을 쓰더라도 http2_protocol_options를 지정해야 Envoy가 upstream이 HTTP/2를 지원한다고 가정한다”는 문장이 있습니다.[^16]

즉, 점검은 아래처럼 합니다.

- xDS/정적 설정에서 backend cluster에 HTTP/2 옵션이 들어가 있는가
- 들어가 있다면, 그 cluster가 향하는 endpoint가 Apache인가

실전 grep는 대개 이 정도로 시작합니다.

```bash
# envoy config dump를 받을 수 있는 환경(예: admin endpoint, 파일 기반 설정)에서
# http2_protocol_options 유무를 1차로 본다.

grep -RIn 'http2_protocol_options' /etc/envoy /etc/istio /var/lib/envoy 2>/dev/null || true
```

그리고 “가능하면” 런타임에서 Envoy의 config_dump로 확정합니다.

```bash
curl -sS http://127.0.0.1:15000/config_dump \
  | jq '.. | objects | select(has("http2_protocol_options"))' \
  | head
```

여기서 http2_protocol_options가 보이면, Apache backend가 HTTP/2 요청을 받을 수 있습니다. 그 다음은 Apache 쪽에서 `Protocols h2c`(평문) 또는 `Protocols h2`(TLS)가 실제로 매칭되는지 확인해야 합니다.

### (D) Nginx 뒤의 Apache: 대부분은 upstream이 HTTP/1.1이다

Nginx를 HTTP/2로 켜면(`listen 443 ssl http2;`) 클라이언트는 HTTP/2로 들어올 수 있지만, 일반적인 `proxy_pass` upstream은 HTTP/1.1입니다. 이 때문에 외부에서 HTTP/2가 보이더라도 Apache의 mod_http2 취약 경로가 열려 있지 않은 경우가 많습니다.[^13]

여기서 운영자가 확인해야 하는 것은 Nginx가 Apache에 무엇으로 붙는지입니다.

- Nginx → Apache가 HTTP/1.1이면: CVE-2026-137827 / 130807의 “HTTP/2 도달”은 상당히 낮아집니다
- Nginx → Apache가 HTTPS로 재암호화면: mod_ssl 관련 CVE는 도달 가능성이 다시 생깁니다

Nginx 설정에서는 upstream TLS 여부, gRPC 사용 여부, 그리고 Apache가 443을 받는지(내부 TLS)를 함께 봐야 합니다.

## 4단계: “도달 가능성”을 증명하는 실전 점검 플로우

여기서는 체크리스트가 아니라, 내가 실제로 현장에서 돌리는 흐름을 형태로 정리합니다.

### 0) 우선순위 라벨링

아래 중 하나라도 해당하면 “연말 freeze라도 점검은 오늘(2026-12-29 KST)에 끝내는” 쪽으로 잡는 편이 낫습니다.

- 인터넷에서 직접 Apache가 HTTPS를 받고 있고, `Protocols h2`가 켜져 있다
- 내부이든 외부이든 Apache가 HTTP/2 요청을 받는 정황이 있다(Envoy upstream HTTP/2, ALB target group HTTP2)
- Apache 설정에 `Require host` 또는 기타 hostname 기반 접근제어가 있다
- per-directory `SSLVerifyClient`를 사용한다(일부 경로 mTLS)

이 중 첫 번째/두 번째는 CVE-2026-130807, 세 번째는 CVE-2026-137827의 조건과 바로 연결됩니다.[^5]

### 1) Apache가 HTTP/2를 받는지: Protocols와 실제 협상으로 이중 확인

- 설정 확인: `Protocols` grep
- 런타임 확인: 해당 포트로 직접 붙어서 ALPN/응답 프로토콜 확인

중요한 건 “직접”입니다. 엣지 뒤에 있으면 외부에서 붙지 말고, VPC 내부/클러스터 내부에서 backend endpoint로 붙습니다.

Kubernetes라면 임시 pod 하나 띄우는 게 가장 빠릅니다.

```bash
kubectl run -n <ns> -it --rm netshoot \
  --image=nicolaka/netshoot -- sh
```

pod 안에서:

```bash
# (예) service DNS로 Apache backend에 직접 붙기
curl -sS -o /dev/null -D- --http2-prior-knowledge http://apache-backend.<ns>.svc.cluster.local:8080/ | head

# TLS라면
openssl s_client -connect apache-backend.<ns>.svc.cluster.local:8443 -servername apache-backend.<ns>.svc.cluster.local -alpn h2 < /dev/null 2>/dev/null \
  | egrep -i 'alpn protocol|subject=|issuer=' || true
```

`--http2-prior-knowledge`가 성공한다는 것은, upstream이 h2c(평문 HTTP/2 prior knowledge)를 기대하고 있다는 뜻입니다. 이 경우 Apache 설정에 `Protocols h2c`가 들어있는지와 맞물려 봐야 합니다. mod_http2 문서는 `Protocols h2 h2c http/1.1` 같은 구성을 예시로 들면서, h2c는 TCP 위 평문 HTTP/2라고 명확히 구분합니다.[^10]

### 2) reverse DNS 조건이 성립하는지: HostnameLookups가 아니라 “hostname 기반 Require”까지 본다

CVE-2026-137827은 reverse DNS가 조건입니다. 공식 설명에 `Require host`, `HostnameLookups On`이 예시로 나옵니다.[^3]

이 단계에서 내가 실제로 보는 순서는 이렇습니다.

1) HostnameLookups On/Double이 있는지
2) `Require host`가 있는지
3) `Allow from domain`/`Deny from domain` 같은 hostname 기반 규칙이 남아있는지
4) 그 규칙이 HTTP/2가 켜진 vhost/Location에 걸리는지

그리고 core 문서의 문장(Require hostname 접근제어는 HostnameLookups와 무관하게 double reverse lookup 수행)을 근거로, “HostnameLookups Off니까 안전” 같은 자기합리화를 금지합니다.[^4]

### 3) TLS가 Apache에서 종료되는지: 프록시 체인 설계로 확정한다

CVE-2026-130807은 “HTTP/2 연결에서 TLS protocol error”로 트리거된다고 설명돼 있습니다. 즉, Apache가 TLS를 처리하면서 HTTP/2도 처리하는 형태일 때 의미가 큽니다.[^5]

그래서 내가 최종적으로 적는 결론 문장은 보통 이런 형태입니다.

- 외부 클라이언트 → ALB(HTTPS, HTTP/2 on)
- ALB → target group ProtocolVersion = HTTP1
- target → Apache (HTTP/1.1 only)

이 경우 CVE-2026-130807은 Apache에 도달하지 않습니다(HTTP/2+TLS 조건이 안 맞음). 대신 2.4.72에 포함된 다른 CVE는 여전히 고려 대상이라, 패치 자체는 분리해서 계획합니다.

반대로 이런 형태면 우선순위가 급등합니다.

- 외부 클라이언트 → NLB(TCP 443) 패스스루
- target → Apache (HTTPS, Protocols h2)

이 경우 mod_ssl 경로가 직접 열려 있고, HTTP/2도 켜져 있으면 CVE-2026-130807 조건이 성립할 수 있습니다.

### 4) per-directory SSLVerifyClient를 쓰는지: mTLS를 “일부 URL에만” 적용했는지 확인한다

CVE-2026-121991는 per-directory SSLVerifyClient 운영 패턴에서 위험해질 수 있습니다. CHANGES_2.4.72가 per-directory SSLVerifyClient를 명시합니다.[^7]

그리고 mod_ssl 문서는 per-directory에서 renegotiation을 강제한다고 설명합니다.[^8]

이 조합은 운영에서 흔합니다.

- 전체 사이트는 공개
- `/internal` 또는 `/admin`만 mTLS

이 패턴을 쓴다면, 설령 외부 트래픽이 그 URL로 잘 안 온다고 해도 “취약 경로가 존재한다”는 사실 자체는 변하지 않습니다.

## 연말 변경 동결에서 할 수 있는 현실적 조치: 업그레이드 대신 노출면을 닫는 방법

내 경험상 연말 freeze에서 의미 있는 작업은 두 가지입니다.

- 증명 가능한 점검 산출물 만들기(어느 서비스가 조건을 만족하는지)
- 고위험 경로를 구성 변경으로 닫기(가능하면)

이때 조치는 CVE별로 갈라서 봅니다.

### (1) CVE-2026-137827 완화: reverse DNS lookup을 없애거나 HTTP/2를 끈다

공식 설명이 reverse DNS + HTTP/2 조건을 요구하므로, 완화는 둘 중 하나를 끊는 방향이 됩니다.[^3]

- HTTP/2 끄기: `Protocols http/1.1`로 제한
- reverse DNS 끄기: HostnameLookups Off 유지 + hostname 기반 접근제어 제거(또는 IP 기반으로 변경)

운영적으로는 “HTTP/2를 끄는 게 더 명확한 완화”인 경우가 많습니다. reverse DNS는 설정의 여기저기에서 트리거될 수 있어서, 제거했다고 믿었는데 남아 있는 경우가 생깁니다.

Apache HTTP/2는 `Protocols`로 켜야 한다는 점이 오히려 완화에 유리합니다.[^12]

### (2) CVE-2026-130807 완화: Apache에서 HTTP/2 over TLS 경로를 닫는다

Red Hat의 설명 기준으로는 `Protocols h2`가 조건에 들어갑니다.[^5]

따라서 Apache가 TLS를 직접 처리하는 서버라면,

- `Protocols h2 http/1.1` → `Protocols http/1.1`

같은 조치가 “업그레이드 없이 가능한 노출면 축소”가 됩니다.

다만 이 조치는 성능/커넥션 모델 변화(특히 브라우저 트래픽)로 이어질 수 있으니, freeze에서 적용할지는 조직 정책에 따라 갈립니다. 적용하지 못해도 “현재 HTTP/2 경로가 열려 있다/닫혀 있다”를 증명하는 것만으로도 패치 우선순위 결정이 빨라집니다.

### (3) CVE-2026-121991 완화: per-directory mTLS 구성을 우선 점검 대상으로 올린다

이 이슈는 운영 패턴과 직결됩니다.

- per-directory SSLVerifyClient 사용 여부
- TLS 1.2 renegotiation 또는 TLS 1.3 post-handshake authentication이 트리거되는지

세부 조건은 환경마다 다르지만, “일부 URL만 mTLS”를 쓰는 서버는 대개 정책이 빡세서, 침해 시 영향도도 큽니다. 그래서 나는 per-directory SSLVerifyClient 흔적이 있으면 우선순위를 올립니다.[^7]

## 업그레이드 검증에서 자주 터지는 함정: 버전 문자열과 패치 적용은 다르다

2.4.72 릴리스 자체는 명확합니다(2026-12-09).[^1]

그런데 실제 운영 서버는 다음이 섞입니다.

- 업스트림 Apache tarball을 직접 빌드해서 올린 httpd
- Debian/Ubuntu/RHEL 계열 패키지(버전 스트링이 업스트림과 다름)
- vendor 이미지/번들(버전 표시가 숨겨져 있거나, 패치만 백포트)

이 때문에 나는 업그레이드 완료 조건을 “2.4.72로 숫자가 바뀌었냐”가 아니라 아래로 잡습니다.

- 취약 CVE가 vendor 기준으로 fixed라고 표시되는가(벤더 CVE 트래커/errata)
- 프로세스 재시작이 완료돼서, 런타임에서 실제 로딩된 바이너리가 패치된 빌드인가

예를 들어 CVE-2026-130807 / CVE-2026-137827은 Debian 트래커에도 올라와 있고(설명/출처 링크 포함), 이걸로 최소한 “내 배포판이 이 CVE를 인지하고 있는지”를 확인할 수 있습니다.[^17]

Red Hat 환경이면 Red Hat Customer Portal의 CVE 페이지에서 영향을 받는 조건을 먼저 확인하고, errata 적용 여부를 별도로 확인하는 흐름이 됩니다.[^5]

## 지금 당장 운영팀이 만들 수 있는 산출물: 서비스별 노출면 판정표

연말 freeze에서 가장 가치 있는 결과물은 “패치해야 한다”는 일반론이 아니라, 서비스별로 아래를 채운 표입니다.

- httpd 존재 여부(어디에 있는지: host package / container image / vendor bundle)
- Apache가 HTTP/2를 받는지(Protocols h2/h2c)
- reverse DNS 조건이 성립하는지(HostnameLookups, Require host 등)
- Apache가 TLS를 종료하는지(mod_ssl 경로가 있는지)
- per-directory SSLVerifyClient 사용 여부
- 프록시 체인에서 Apache까지 HTTP/2가 도달하는지(ALB ProtocolVersion, Envoy upstream 설정 등)

NHS 알림처럼 PoC가 DoS를 먼저 증명하고 exploitation likely라고 평가되는 경우, 이런 판정표가 있으면 “취약 경로가 외부에서 도달 가능한 서비스”부터 패치 윈도우를 예외 승인받기가 쉬워집니다.[^2]

마지막으로, 2.4.72의 변경점은 CVE만이 아니라 보안 수정이 다수 포함된 묶음입니다. CHANGES_2.4.72에도 2.4.72에 포함된 여러 mod_http2/mod_ssl 이슈가 연속으로 정리돼 있어, HTTP/2를 쓰는 서버는 단일 CVE만 보고 판단하면 위험합니다.[^7]

결국 이번 작업의 목표는 2.4.72로 숫자를 맞추는 게 아니라, 내 시스템에서 HTTP/2·TLS 경로가 어디서 열리고 닫히는지 끝까지 추적해 “도달 가능한 취약 경로”를 줄이는 데 있습니다.

## 참고 자료

- [Apache HTTP Server 2.4.72 릴리스 공지](https://dist.apache.org/repos/dist/release/httpd/Announcement2.4.html)
- [Apache HTTP Server 다운로드 페이지(2.4.72 릴리스 일자 포함)](https://httpd.apache.org/download.cgi)
- [Apache HTTP Server 2.4 취약점 목록(2.4.72에서 수정된 CVE 포함)](https://httpd.apache.org/security/vulnerabilities_24.html)
- [CHANGES_2.4.72(2.4.72 보안 수정 항목 원문)](https://archive.apache.org/dist/httpd/CHANGES_2.4.72)
- [oss-security 메일: Apache HTTP Server 2.4.72 14개 보안 수정 요약](https://www.openwall.com/lists/oss-security/2026/12/09/29)
- [NHS England Digital CC-4917: Apache HTTP Server 2.4.72 보안 알림(PoC 언급 포함)](https://digital.nhs.uk/cyber-alerts/2026/cc-4917)
- [Okta Security: Apache HTTP Server Vulnerabilities (CVE-2026-130807)](https://sec.okta.com/articles/2026/12/apache-http-server-vulnerabilities-cve-2026-130807-advisory/)
- [Red Hat CVE-2026-130807 설명(HTTP/2 over TLS 조건 포함)](https://access.redhat.com/security/cve/cve-2026-130807)
- [Debian Security Tracker: CVE-2026-130807](https://security-tracker.debian.org/tracker/CVE-2026-130807)
- [Debian Security Tracker: CVE-2026-137827](https://security-tracker.debian.org/tracker/CVE-2026-137827)
- [Apache core directive 문서: HostnameLookups(Require hostname 접근제어 시 double reverse lookup)](https://httpd.apache.org/docs/current/mod/core.html)
- [Apache mod_http2 문서: Protocols로 HTTP/2 활성화(h2/h2c)](https://httpd.apache.org/docs/2.4/mod/mod_http2.html)
- [Apache mod_ssl 문서: SSLVerifyClient의 per-directory 동작(renegotiation)](https://httpd.apache.org/docs/current/en/mod/mod_ssl.html)
- [AWS ALB target group 문서: targets로 HTTP/2 전송 가능(Protocol version)](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html)
- [AWS CLI: describe-target-groups(ProtocolVersion HTTP1/HTTP2/GRPC)](https://docs.aws.amazon.com/cli/latest/reference/elbv2/describe-target-groups.html)
- [Envoy 문서: cluster http2_protocol_options 필요](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/cluster/v3/cluster.proto.html)
- [NGINX HTTP/2 모듈 관련 글(업스트림 HTTP/2 구성 관련 정정 코멘트 포함)](https://www.f5.com/company/blog/nginx/http2-module-nginx)
- [내 글: Apache httpd 2.4.69 HTTP/2 패치와 프록시 체인](https://daewooki.github.io/posts/apache-httpd-2469-proxy-chain-security/)
- [내 글: NGINX HTTP/2 취약점 공지 이후 영향 분기](https://daewooki.github.io/posts/nginx-http2-cve-inventory-mitigation/)

[^1]: <https://dist.apache.org/repos/dist/release/httpd/Announcement2.4.html>
[^2]: <https://digital.nhs.uk/cyber-alerts/2026/cc-4917>
[^3]: <https://httpd.apache.org/security/vulnerabilities_24.html>
[^4]: <https://httpd.apache.org/docs/current/mod/core.html>
[^5]: <https://access.redhat.com/security/cve/cve-2026-130807>
[^6]: <https://sec.okta.com/articles/2026/12/apache-http-server-vulnerabilities-cve-2026-130807-advisory/>
[^7]: <https://archive.apache.org/dist/httpd/CHANGES_2.4.72>
[^8]: <https://httpd.apache.org/docs/current/en/mod/mod_ssl.html>
[^9]: <https://hub.docker.com/_/httpd>
[^10]: <https://httpd.apache.org/docs/2.4/mod/mod_http2.html>
[^11]: <https://httpd.apache.org/docs/current/en/mod/mod_http2.html>
[^12]: <https://httpd.apache.org/docs/2.4/mod/core.html>
[^13]: <https://www.f5.com/company/blog/nginx/http2-module-nginx>
[^14]: <https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html>
[^15]: <https://docs.aws.amazon.com/cli/latest/reference/elbv2/describe-target-groups.html>
[^16]: <https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/cluster/v3/cluster.proto.html?highlight=cluster>
[^17]: <https://security-tracker.debian.org/tracker/CVE-2026-130807>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
