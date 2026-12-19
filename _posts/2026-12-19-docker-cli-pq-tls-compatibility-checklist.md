---
title: "Docker CLI hybrid PQ TLS 기본 활성화: 호환성 점검"
description: "Docker CLI TLS 기본값이 hybrid post-quantum key exchange로 바뀌면서 프록시·MITM·사내 레지스트리 경로에서 깨지기 쉬운 지점을 관측/검증합니다."
date: 2026-12-19 07:55:38 +0900
categories: ["DevOps", "Docker"]
tags: ["docker", "tls", "post-quantum", "ml-kem", "proxy", "registry"]
render_with_liquid: false
---

## 바뀐 것은 cipher가 아니라 key exchange 그룹입니다

Docker Engine 29.10.2(릴리스 노트 기준 2026-12-10)에서 “Docker CLI가 만드는 연결에 대해 hybrid post-quantum TLS key exchange를 기본 활성화”가 들어갔습니다. 이 변경은 [Docker Engine 29 릴리스 노트](https://docs.docker.com/engine/release-notes/29/#29102) 한 줄로 끝나지만, 엔터프라이즈 네트워크에서는 파급이 꽤 큽니다.

핵심은 TLS 1.3에서 cipher suite가 바뀌는 게 아니라, (정확히는) `supported_groups` / `key_share` 확장에서 협상되는 key exchange group이 커지고(그리고 새로운 코드포인트가 등장하고) 그 결과로 ClientHello가 커진다는 점입니다. Docker가 “hybrid post-quantum”이라고 부르는 것은 문서상 `X25519MLKEM768`을 의미합니다[^1]. 이 group은 TLS 1.3의 PQ/T 하이브리드 키 합의를 표준화한 [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html)에 들어가 있습니다.

RFC 10024는 `X25519MLKEM768`을 협상할 때 클라이언트 key share가 1216 bytes(ML-KEM 부분 1184 + X25519 32)라고 명시합니다[^2]. 이 수치 하나가 왜 중요하냐면, **ClientHello 크기**가 늘어나는 순간부터 “서버 코드”뿐 아니라 “프록시/방화벽/IDS/SSL Inspection/로드밸런서/패킷 캡처 파이프라인”까지 연쇄적으로 흔들리기 때문입니다.

이건 암호 이론의 문제가 아니라 구현/상호운용성의 문제에 가깝습니다. Go 릴리스 노트도 “큰 레코드를 제대로 처리하지 못하는 서버에서 타임아웃이 날 수 있다”는 식으로, 사실상 middlebox/서버 버그를 전제로 언급합니다[^3].

## Docker CLI에서 왜 지금 터지나: Go의 GODEBUG 기본값 모델

Docker CLI가 TLS 라이브러리를 바꾼 게 아닙니다. PR 내용을 그대로 보면, “GOPATH 빌드가 vendor.mod는 Go 1.26을 가리키는데도 Go 1.20 호환 기본값으로 돌아가서, `cmd/docker`에서 GODEBUG baseline을 맞춘다”는 맥락입니다[^4]. 그 결과로 기본 활성화되는 것들이 PR 본문에 명확히 적혀 있습니다.

- `X25519MLKEM768`
- `SecP256r1MLKEM768`
- `SecP384r1MLKEM1024`

즉 “Docker가 PQC 라이브러리를 새로 넣었다”가 아니라 “Docker CLI 바이너리가 따라가는 Go 호환 기본값 레이어가 바뀌어서, 결과적으로 TLS 1.3에서 기본으로 제공하는 group이 늘었다”에 가깝습니다.

이 흐름을 이해하려면 Go의 GODEBUG 기본값 규칙을 알아야 합니다.

- Go는 (1) toolchain 기본값을 가져오고,
- (2) `go.mod`의 `go` 버전과 `godebug` 지시문으로 기본값을 조정한 다음,
- (3) 메인 패키지의 `//go:debug` 지시문으로 최종 기본값을 덮습니다.

이 메커니즘은 Go 문서에 자세히 정리돼 있습니다[^5]. Docker CLI PR에서 언급하는 “baseline”이 여기서 말하는 `default=go1.xx`를 의미합니다.

Go 쪽 변화도 같이 봐야 합니다.

- Go 1.24에서 `X25519MLKEM768`이 기본 활성화됐고, `GODEBUG=tlsmlkem=0`로 되돌릴 수 있다고 명시합니다[^3].
- Go `crypto/tls` 주석도 “Go 1.24부터 기본에 X25519MLKEM768이 포함되고, Go 1.26부터 SecP 계열도 포함된다”고 분명히 적고 있습니다[^6].

정리하면, Docker Engine 29.10.2의 CLI 변경은 “TLS 협상의 client default가 바뀌었다”로 이해해야 하고, 그 순간부터 호환성 이슈는 Docker가 아니라 네트워크 경로 전체의 문제로 바뀝니다.

## 영향 범위 맵: Docker CLI가 TLS로 닿는 지점

로컬 개발 환경에서 `docker`는 대부분 `/var/run/docker.sock`(또는 Windows named pipe)로 로컬 daemon에 붙습니다. 이 경우 TLS 자체가 없어서, 이번 변경이 체감되지 않을 수 있습니다.

하지만 다음 케이스에서는 CLI가 직접 TLS 클라이언트가 됩니다.

1) 원격 daemon을 TCP+TLS로 붙는 환경
- 예: `docker context`로 `tcp://host:2376`을 물고 `--tlsverify`를 쓰는 패턴

2) `docker login` 같이 CLI가 직접 HTTPS 요청을 만들 가능성이 있는 기능
- 인증/토큰 교환이 CLI 프로세스에서 발생하면, middlebox 호환성이 CLI에서 터집니다.

3) 네트워크에서 TLS inspection/프록시를 강제하는 환경
- 사내 outbound proxy가 모든 HTTPS를 MITM(사내 CA 재서명)하는 경우, ClientHello가 커지고 group 코드포인트가 늘어나는 것만으로도 “장비/정책/버전”에 따라 드랍/스톨이 발생할 수 있습니다.

여기에 “Docker가 제공하는 엔드포인트들도 이미 hybrid PQ를 켰다”는 점이 겹칩니다. Docker는 Docker Hub, login, 다운로드 사이트 등 여러 엔드포인트가 hybrid key exchange를 지원한다고 정리해 둡니다[^1]. 그리고 Docker 블로그도 “도구들이 기본으로 hybrid를 제공하고, 네트워크가 handshake를 막으면 끌 수 있는 설정을 제공하겠다”는 방향을 명시합니다[^7].

즉, Docker CLI만 얌전히 예전 방식으로 남아있기 어려운 흐름이고, 회사 네트워크가 브라우저 트래픽만 신경 썼다면 이제는 CLI/에이전트/데몬 트래픽도 같은 수준으로 진단해야 합니다.

## 관측 포인트: TLS 협상을 어디서 어떻게 “보는가”

### 1) 협상된 group을 강제로 확인하기

서버가 hybrid를 “지원하는지”는 다음처럼 강제로 확인하는 게 제일 깔끔합니다.

Docker는 OpenSSL 3.5+에서 `-groups X25519MLKEM768`로 강제하는 예시를 문서에 직접 올려놨습니다[^8].

```bash
# OpenSSL 3.5+ 필요
openssl version

# 서버가 X25519MLKEM768을 '받아줄 수 있는지'를 강제 확인
openssl s_client -tls1_3 -connect hub.docker.com:443 \
  -servername hub.docker.com \
  -groups X25519MLKEM768 </dev/null 2>&1 \
  | grep "Negotiated TLS1.3 group"
```

- 성공하면 `Negotiated TLS1.3 group: X25519MLKEM768`가 찍히고
- 실패하면 handshake failure류 알림이 나거나 group이 `<NULL>`로 나옵니다.

이 테스트는 “서버 지원 여부”를 보는 데는 충분하지만, “중간 장비가 hybrid ClientHello를 견디는지”까지는 분리해주지 못합니다. 기업 네트워크에서는 그게 더 큰 문제입니다.

### 2) 드랍/스톨의 형태가 “알림(alert)”인지 “타임아웃/리셋”인지 구분하기

TLS 1.3에서 서버가 모르는 group을 받으면, 정상 구현은 대개 classical group으로 내려가 협상을 계속합니다. 따라서 “깨끗한 alert”가 아니라 “조용한 타임아웃/리셋”이 나오면 middlebox 계열을 더 강하게 의심합니다.

이 현상은 이미 별도 이슈로 정리돼 있고, 대표적으로 **tldr.fail**은 “ClientHello가 커져서 TCP read 한 번에 다 못 읽는데도 한 번만 읽고 파싱하려고 하는 buggy 서버/장비가 연결을 깨트린다”는 식으로 문제를 설명합니다[^9].

실제로 브라우저 쪽에서도 `X25519MLKEM768` key share entry가 빠지면 성공하는데, 포함되면 제한된 버퍼 때문에 실패한다는 형태의 버그 리포트가 있습니다[^10].

Docker CLI 에러 메시지는 보통 다음 셋 중 하나로 수렴합니다.

- `remote error: tls: handshake failure` (서버가 명시적으로 끊는 경우)
- `net/http: TLS handshake timeout` (중간에서 조용히 드랍/스톨)
- `read: connection reset by peer` / `EOF` (중간 장비가 RST를 날리거나 서버가 세션을 강제로 끊음)

여기서 두 번째/세 번째는 “TLS 설정을 바꿔서 해결”이 아니라 “경로를 고쳐야 해결”인 경우가 많습니다.

### 3) 패킷 캡처에서 봐야 하는 필드

Wireshark/`tshark`에서 최소한 아래를 확인합니다.

- ClientHello의 `supported_groups`
- ClientHello의 `key_share` entry에 `X25519MLKEM768`가 들어가는지
- handshake가 1개의 TCP segment에 담기는지, 2개 이상으로 쪼개지는지

단, 캡처 환경이 Linux면 NIC offload로 인해 “MTU보다 큰 프레임”처럼 보이는 착시가 생길 수 있습니다. 이건 실제 wire 사이즈가 아니라, 커널이 NIC로 넘기기 전 덩어리가 캡처되는 케이스가 있습니다. 원인을 포함해서 정리한 글이 있어서 링크로 대신합니다[^11].

## 실험실 구성: Docker CLI ClientHello를 기록하는 TLS reverse proxy

여기서부터는 “실제 Docker CLI가 보내는 ClientHello를 관측”하는 쪽입니다. 장난감 서버에 OpenSSL만 붙여서는 Docker CLI의 실제 동작(컨텍스트, TLS 옵션, 인증서, 실제 HTTP 요청)을 같이 보기 어렵습니다.

구성 목표는 단순합니다.

- `docker` CLI → (TLS) → 내가 만든 `tlsprobe` → (unix socket) → 로컬 `dockerd`

이렇게 하면 Docker CLI 명령은 정상 동작하면서도, 내가 만든 서버가 `ClientHelloInfo`로 그룹 목록을 로깅할 수 있습니다.

아래 코드는 Go `net/http` + `crypto/tls` + `httputil.ReverseProxy`로 만든 현실적인 형태입니다.

### 1) CA / 서버 / 클라이언트 인증서 만들기

```bash
mkdir -p pq-lab && cd pq-lab

# CA
openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout ca.key -out ca.pem -days 30 \
  -subj "/CN=pq-lab-ca"

# 서버 키/CSR
openssl req -newkey rsa:2048 -nodes \
  -keyout server.key -out server.csr \
  -subj "/CN=localhost"

# SAN
cat > ext.cnf <<'EOF'
subjectAltName=IP:127.0.0.1,DNS:localhost
EOF

# 서버 인증서
openssl x509 -req -in server.csr -CA ca.pem -CAkey ca.key \
  -set_serial 4242 -days 30 -extfile ext.cnf -out server.pem

# 클라이언트 키/CSR
openssl req -newkey rsa:2048 -nodes \
  -keyout client.key -out client.csr \
  -subj "/CN=pq-lab-client"

# 클라이언트 인증서(extendedKeyUsage=clientAuth)
cat > client-ext.cnf <<'EOF'
extendedKeyUsage=clientAuth
EOF

openssl x509 -req -in client.csr -CA ca.pem -CAkey ca.key \
  -set_serial 4243 -days 30 -extfile client-ext.cnf -out client.pem
```

이 구성은 “클라이언트 인증서가 필요한 원격 dockerd” 패턴과 동일한 감각으로 테스트할 수 있습니다.

### 2) tlsprobe 코드

Go 1.24+를 기준으로 작성했습니다. `X25519MLKEM768` default 관련 동작을 직접 재현할 때도 Go 1.24 이후가 현실적입니다[^3].

```bash
cat > go.mod <<'EOF'
module example.com/tlsprobe

go 1.24
EOF

cat > main.go <<'EOF'
package main

import (
	"context"
	"crypto/tls"
	"crypto/x509"
	"flag"
	"fmt"
	"io"
	"log"
	"net"
	"net/http"
	"net/http/httputil"
	"net/url"
	"os"
	"strings"
	"time"
)

func curveName(id tls.CurveID) string {
	switch id {
	case tls.X25519:
		return "X25519"
	case tls.CurveP256:
		return "P-256"
	case tls.CurveP384:
		return "P-384"
	case tls.CurveP521:
		return "P-521"
	case tls.X25519MLKEM768:
		return "X25519MLKEM768"
	case tls.SecP256r1MLKEM768:
		return "SecP256r1MLKEM768"
	case tls.SecP384r1MLKEM1024:
		return "SecP384r1MLKEM1024"
	default:
		return fmt.Sprintf("0x%04x", uint16(id))
	}
}

func main() {
	listen := flag.String("listen", "127.0.0.1:2376", "listen address")
	upstreamUnix := flag.String("upstream-unix", "/var/run/docker.sock", "dockerd unix socket")
	certFile := flag.String("cert", "server.pem", "server cert")
	keyFile := flag.String("key", "server.key", "server key")
	caFile := flag.String("client-ca", "ca.pem", "client CA bundle")
	pqOnly := flag.Bool("pq-only", false, "only accept PQ hybrid group")
	flag.Parse()

	caPEM, err := os.ReadFile(*caFile)
	if err != nil {
		log.Fatalf("read client CA: %v", err)
	}
	caPool := x509.NewCertPool()
	if !caPool.AppendCertsFromPEM(caPEM) {
		log.Fatalf("append client CA failed")
	}

	tlsCfg := &tls.Config{
		MinVersion: tls.VersionTLS13,
		ClientAuth: tls.RequireAndVerifyClientCert,
		ClientCAs:  caPool,
		GetConfigForClient: func(chi *tls.ClientHelloInfo) (*tls.Config, error) {
			groups := make([]string, 0, len(chi.SupportedCurves))
			for _, g := range chi.SupportedCurves {
				groups = append(groups, curveName(g))
			}
			log.Printf("client offered supported_groups=%s", strings.Join(groups, ","))
			return nil, nil
		},
	}
	if *pqOnly {
		// 서버 쪽에서 PQ hybrid만 받아서, 클라이언트가 hybrid를 제공하지 않으면 확실히 실패하게 만든다.
		tlsCfg.CurvePreferences = []tls.CurveID{tls.X25519MLKEM768}
	}

	target := &url.URL{Scheme: "http", Host: "docker"}
	proxy := httputil.NewSingleHostReverseProxy(target)
	proxy.Transport = &http.Transport{
		DialContext: func(ctx context.Context, _, _ string) (net.Conn, error) {
			return (&net.Dialer{Timeout: 5 * time.Second}).DialContext(ctx, "unix", *upstreamUnix)
		},
		ForceAttemptHTTP2: false,
	}
	proxy.ErrorHandler = func(w http.ResponseWriter, r *http.Request, e error) {
		log.Printf("proxy error: %v", e)
		w.WriteHeader(http.StatusBadGateway)
		_, _ = io.WriteString(w, "bad gateway\n")
	}

	srv := &http.Server{
		Addr:      *listen,
		Handler:   proxy,
		TLSConfig: tlsCfg,
	}

	log.Printf("listening on https://%s pq-only=%v upstream=%s", *listen, *pqOnly, *upstreamUnix)
	log.Fatal(srv.ListenAndServeTLS(*certFile, *keyFile))
}
EOF

go build -o tlsprobe .
```

### 3) tlsprobe 실행 + Docker CLI로 접속

```bash
./tlsprobe -listen 127.0.0.1:2376 -upstream-unix /var/run/docker.sock \
  -cert server.pem -key server.key -client-ca ca.pem
```

다른 터미널에서:

```bash
docker -H tcp://127.0.0.1:2376 \
  --tlsverify \
  --tlscacert $PWD/ca.pem \
  --tlscert   $PWD/client.pem \
  --tlskey    $PWD/client.key \
  version
```

성공하면 `tlsprobe` 로그에 `supported_groups`가 찍힙니다. Docker Engine 29.10.2 이후의 CLI 기본값이 기대대로라면, `X25519MLKEM768`(그리고 Go 1.26+ 기본이면 SecP 계열) 후보가 상단에 포함되는 형태가 정상입니다. 이 라인업은 Go `crypto/tls` 기본값이 어떤지에 의해 결정되므로, 관측 결과가 곧 “실제 배포 바이너리의 동작”입니다.

### 4) 강제 실패로 원인 분리(pq-only)

서버가 PQ hybrid만 받도록 한 뒤, 클라이언트가 hybrid를 제공하는지 여부로 “정확히 어떤 토글이 작동하는지”를 분리할 수 있습니다.

```bash
./tlsprobe -pq-only \
  -listen 127.0.0.1:2376 -upstream-unix /var/run/docker.sock \
  -cert server.pem -key server.key -client-ca ca.pem
```

이 상태에서 Docker CLI가 hybrid를 제공하지 않으면 TLS handshake 자체가 실패합니다.

## 프록시·MITM 장비 호환성: 깨지는 패턴과 관찰 신호

기업 네트워크에서 터지는 케이스는 대체로 다음 네 가지로 묶입니다.

### 1) split ClientHello를 못 읽는 구현(tldr.fail 계열)

ClientHello가 1 TCP segment로 들어오는 걸 가정해 `read()` 한 번만 호출하는 구현은, ClientHello가 커지는 순간 취약해집니다. 이 문제는 이미 PQC 전환의 대표 장애물로 정리돼 있고, 원인/증상을 매우 직설적으로 설명한 페이지가 있습니다[^9].

관찰 신호는 보통 다음입니다.

- 서버가 TLS alert를 보내지 않고
- 클라이언트는 `TLS handshake timeout` 또는 `EOF`로 끝나며
- 패킷 캡처에서는 ClientHello가 2개 이상의 TCP segment로 쪼개진 뒤, 응답이 오지 않습니다.

이 케이스는 “Docker CLI 설정을 조정해 classical로 내리면 일단 통과”할 수 있지만, 근본 원인은 서버/장비의 TCP/TLS 구현 문제라 장기적으로는 반드시 다시 터집니다.

### 2) 고정 길이 버퍼/파서가 터지는 middlebox

split read를 넘어서, 아예 특정 길이 이상의 ClientHello를 버그로 처리하는 케이스도 있습니다. 브라우저 쪽 Bugzilla에 “ClientHello에 `X25519MLKEM768` key share entry(1216 bytes)가 포함되면 제한된 내부 버퍼 때문에 실패한다”는 리포트가 올라와 있습니다[^10].

이 케이스는 드랍/리셋이 섞여 나오며, 네트워크 장비 로그가 없으면 “서버가 죽었다”처럼 보이는 게 문제입니다.

### 3) TLS inspection에서 group 코드포인트/확장 파싱이 깨지는 경우

SSL inspection 장비는 ClientHello를 파싱해 정책(차단/허용/복호화 여부)을 결정합니다. 여기서 새 group 코드포인트(예: RFC 10024의 `X25519MLKEM768`)가 추가되면 파서가 덜 성숙한 장비에서 예외 처리가 누락될 수 있습니다.

이때 특징은 “같은 서버에 브라우저는 잘 붙는데, 특정 CLI/에이전트만 실패”처럼 보일 수 있다는 점입니다. 브라우저는 이미 hybrid를 켠 지 시간이 지났고, 장비가 브라우저 트래픽을 기준으로 튜닝되어 있으면 도리어 문제가 덜 보일 수도 있습니다. 반대로, “사내에서 브라우저는 예외 처리(화이트리스트)되어 있고 자동화 트래픽은 더 강하게 검사”하는 정책이면 CLI만 먼저 터집니다.

### 4) MITM 인증서 품질 문제(사내 CA, serial, chain)

TLS inspection은 내부 CA로 서버 인증서를 재서명합니다. 이때 인증서 체인/serial/확장 값이 표준과 어긋나면 클라이언트가 거부합니다.

Docker CLI는 “컨텍스트 메타데이터로 GODEBUG를 주입할 수 있는 escape hatch”를 이미 가지고 있습니다. 코드 주석에는 `x509negativeserial=1` 같은 옵션이 레거시 호환성 목적으로 있다는 경고까지 들어가 있습니다[^12].

이건 좋은 기능이지만, 네트워크 문제를 “클라이언트만 약하게 만들어서” 덮어버리기 쉬운 위험도 있습니다. 예전에 TLS 1.1 이하 차단 준비를 하면서 트래픽을 계측하고 단계적으로 종료했던 경험이 있는데, 이런 유형의 전환은 결국 관측/분리를 먼저 해두는 팀이 손해가 적습니다[^13].

## 사내 레지스트리와 insecure-registries 정책: 편의가 부채가 되는 지점

Docker 생태계에서 레지스트리 연결 문제를 만났을 때 흔히 등장하는 우회가 `insecure-registries`입니다. 이 옵션은 daemon(`dockerd`) 설정이며, “TLS를 아예 안 쓰거나(HTTP), TLS를 쓰되 인증서 검증을 무시하는” 레지스트리를 허용합니다[^14].

문서가 친절하게도 “더 안전하게 하려면 `--insecure-registry`를 켜지 말고, CA를 시스템 신뢰 목록에 추가하라”고 적어둡니다[^14].

여기서 이번 이슈와의 충돌 포인트가 생깁니다.

- Docker CLI의 PQ hybrid 기본값 변경은 “TLS를 쓰는 연결”에서만 의미가 있습니다.
- 그런데 사내 레지스트리 운영이 `insecure-registries`로 굴러가고 있다면, PQ hybrid로 인한 호환성 이슈가 “발견되지 않은 채로” 묻힐 수 있습니다.
- 나중에 보안 강화를 위해 insecure를 제거하고 정식 TLS로 전환하는 순간, (1) 인증서 체인 문제와 (2) hybrid ClientHello 문제와 (3) 프록시/MITM 문제까지 동시에 터질 수 있습니다.

내 경우, 이런 전환은 한 번에 하면 거의 항상 사고로 이어집니다. 예전에 신뢰 체인 운영(내부 CA 배포/갱신/검증) 자체를 절차로 잡아두는 게 중요하다고 정리했는데, 여기서도 똑같습니다[^15].

따라서 이번 Docker CLI 변경을 계기로, insecure-registries를 “편의 옵션”이 아니라 “기술 부채”로 재분류하는 게 맞습니다. 그리고 부채는 이번처럼 ‘클라이언트 기본값 변화’가 들어오는 구간에서 가장 비싸게 청구됩니다.

## 체크리스트: (1) 협상 관측, (2) 프록시/MITM, (3) insecure-registries 충돌

아래는 Docker Engine 29.10.2 전후(또는 Docker CLI 29.10.2 전후)에 내가 실제로 확인하는 순서입니다. 목적은 단 하나입니다. “문제가 TLS group 협상인지, 인증서 체인인지, middlebox 드랍인지”를 당일 안에 분리하는 것.

### A. TLS 협상/사이퍼/핸드셰이크 관측 체크

1) Docker CLI가 PQ hybrid를 제공하는지(바이너리 자체)
- `tlsprobe` 같은 서버로 `supported_groups`를 기록
- 또는 바이너리의 DefaultGODEBUG를 확인(Go 툴체인이 설치돼 있어야 함)

2) 대상 엔드포인트가 hybrid를 “받을 수 있는지”(서버 능력)
- OpenSSL 3.5+에서 `-groups X25519MLKEM768` 강제
- Docker가 문서로 제공하는 명령 그대로 재사용[^8]

3) 실패가 “정상 alert”인지 “스톨/리셋”인지
- alert면 서버/설정/버전 협상 문제
- 스톨이면 middlebox 또는 서버 구현 버그(tldr.fail류) 가능성이 커짐[^9]

4) 캡처에서 ClientHello가 segment 분할되는지
- 분할되면, 그 순간부터 path MTU / VPN / 장비 버퍼 / 파서 등이 변수가 됨

### B. 프록시·MITM 장비 호환성 체크

1) 사내 HTTPS inspection이 적용되는지 경로를 먼저 고정
- “회사 밖으로 나가는 트래픽만 inspection”인지
- “사내 east-west도 inspection”인지
- CI runner/배포 에이전트가 어느 존에 붙는지

2) 장비 로그에서 TLS handshake 레벨 이벤트를 볼 수 있는지
- 실제 문제는 대부분 L7 파싱/정책에서 발생
- 패킷 캡처만으로는 ‘누가 드랍했는지’가 안 나오는 케이스가 많음

3) “임시 대응”과 “근본 해결”을 분리
- 임시 대응: 특정 클라이언트에서 `tlsmlkem=0`로 classical-only로 낮추기
- 근본 해결: 장비/프록시 업데이트 또는 정책 예외 처리

4) MITM 인증서 품질 점검
- 사내 CA 배포가 제대로 돼 있는지
- chain이 중간에서 끊기는지
- serial/확장 값이 표준에서 벗어나는지

### C. 로컬 레지스트리(insecure-registries) 정책 충돌 체크

1) `insecure-registries`가 운영환경에 남아 있는지
- `dockerd` 설정에서 `insecure-registries`를 찾고, “왜 남아있는지”를 문서화
- dockerd 문서가 경고하듯, 테스트용이 아니라면 CA 신뢰 경로로 바꾸는 게 정상입니다[^14].

2) insecure를 꺼도 되는 레지스트리인지 사전 테스트
- 사내 레지스트리 endpoint에 대해 OpenSSL 3.5+로 TLS 1.3/hybrid 수용 여부 확인
- 실패 시, ‘서버가 hybrid를 못 함’인지 ‘경로가 못 견딤’인지 분리

3) “TLS를 끄는 해결책”을 금지하고 “CA 배포”로 수렴
- insecure-registries는 문제를 숨기고, 나중에 더 비싸게 터뜨리는 쪽에 가깝습니다.

## 예외 처리 전략: 전체 off가 아니라 컨텍스트 단위로 묶기

29.10.2에서 기본값이 바뀌었다고 해서, 조직 전체에서 일괄로 PQ hybrid를 끄는 방향은 추천하지 않습니다. 이미 브라우저/런타임/라이브러리는 같은 방향으로 움직이고 있고, 결국 언젠가 다시 켜야 합니다.

다만 “사내 특정 망/특정 프록시/특정 레지스트리”만 문제라면, 예외를 컨텍스트 단위로 좁히는 게 맞습니다.

여기서 Docker CLI의 설계가 꽤 실용적입니다.

- Docker context는 `~/.docker/contexts/` 아래에 `meta.json`으로 저장됩니다[^16].
- Docker CLI는 (기본 컨텍스트가 아닌 경우) context metadata의 `GODEBUG` 값을 읽어 환경변수로 주입하는 escape hatch를 갖고 있습니다[^12].

즉, “문제 있는 특정 원격 daemon/특정 네트워크 경로”에 대해서만 `tlsmlkem=0`을 걸 수 있습니다.

### 컨텍스트 단위로 hybrid를 끄는 절차(현실적인 방식)

1) 문제 구간을 대표하는 context를 분리합니다.

```bash
docker context create legacy-net --docker "host=tcp://10.10.10.10:2376"
```

2) `meta.json`을 찾아서 `Metadata`에 `GODEBUG`를 추가합니다.

Docker 문서가 말하듯 컨텍스트는 `~/.docker/contexts/` 아래에 저장됩니다[^16].

`meta.json`의 형태는 설치/버전에 따라 조금 다를 수 있으니, 원본을 백업한 뒤 수정합니다.

예시(핵심은 `"GODEBUG": "tlsmlkem=0"`):

```json
{
  "Name": "legacy-net",
  "Metadata": {
    "GODEBUG": "tlsmlkem=0"
  }
}
```

3) 해당 컨텍스트로 명령을 실행해 재현/회피가 되는지 확인합니다.

```bash
docker --context legacy-net version
```

여기서 중요한 점은 Go의 GODEBUG가 “과거 호환성”을 위해 존재한다는 사실입니다. 이 메커니즘 자체는 Go가 공식 문서로 운영 모델을 설명하고 있습니다[^5]. 따라서 임시로 낮추는 건 가능하지만, 장기적으로는 경로/장비/서버를 수선하는 게 비용이 덜 듭니다.

## 도입 판단 기준: 무엇을 고치고, 무엇을 임시로 낮출지

이 변화는 (Docker만의 변화라기보다) 인터넷 전체가 겪는 전환의 일부입니다. 따라서 “일단 다 끄자”는 선택은 장기적으로 실패 확률이 높습니다.

내가 권하는 기준은 다음입니다.

- 원격 dockerd를 TLS로 붙는 조직이라면, 29.10.2 업그레이드 전에 `docker context`별로 smoke test(`docker version`, `docker info`, `docker ps`)를 자동화해 두는 게 이득입니다. 실패 형태(alert vs timeout/reset)를 분류해서 네트워크팀/보안팀에 넘길 근거가 생깁니다.
- 사내 TLS inspection이 있다면, “브라우저가 이미 해내는 handshake를 CLI가 못 한다”는 상황이 나올 수 있고, 그건 클라이언트를 약하게 만드는 것보다 장비/정책/버전을 고치는 게 정공법입니다. tldr.fail류 이슈는 결국 다른 프로토콜/라이브러리에서도 반복됩니다[^9].
- 사내 레지스트리가 `insecure-registries`에 기대고 있다면, 이번을 계기로 ‘TLS를 끄는 운영’을 끝내는 게 맞습니다. dockerd 문서도 같은 방향을 권합니다[^14].

결론적으로, Docker Engine 29.10.2의 “클라이언트 기본값 변화”는 단일 컴포넌트 변경이 아니라 네트워크 경로 전체의 상호운용성 점검 트리거로 보는 게 맞고, 예외 처리는 컨텍스트 단위로 좁히되 근본 원인은 middlebox/프록시/레지스트리의 TLS 구현과 운영 정책에서 제거하는 쪽이 총비용이 낮습니다.

## 참고 자료

- [Docker Engine 29 릴리스 노트(29.10.2)](https://docs.docker.com/engine/release-notes/29/#29102)
- [docker/cli#7581: cmd/docker: use Go 1.26 compatibility defaults](https://github.com/docker/cli/pull/7581)
- [Docker and the move to post-quantum cryptography](https://www.docker.com/blog/docker-and-the-move-to-post-quantum-cryptography/)
- [Post-quantum key exchange at Docker](https://docs.docker.com/reference/post-quantum-cryptography/)
- [RFC 10024: Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3](https://www.rfc-editor.org/rfc/rfc10024.html)
- [Go 1.24 릴리스 노트(crypto/tls: X25519MLKEM768 기본 활성화, tlsmlkem)](https://go.googlesource.com/website/+/show/eaecc125980d6869aef71e2177a745d3bc8d4c12/_content/doc/go1.24.md)
- [Go GODEBUG 문서](https://go.dev/doc/godebug)
- [Go crypto/tls common.go 주석(기본 CurvePreferences와 tlsmlkem/tlssecpmlkem)](https://github.com/golang/go/blob/master/src/crypto/tls/common.go?name=release)
- [tldr.fail: TLS post-quantum ClientHello가 커질 때 깨지는 구현](https://tldr.fail/)
- [Mozilla Bug 2042495: X25519MLKEM768 key share로 ClientHello가 커질 때 실패](https://bugzilla.mozilla.org/show_bug.cgi?id=2042495)
- [Docker contexts 문서(meta.json 저장 위치)](https://docs.docker.com/engine/manage-resources/contexts/)
- [Docker CLI setGoDebug 구현(컨텍스트 메타데이터로 GODEBUG 주입)](https://chromium.googlesource.com/external/github.com/docker/cli/+/65b90d88884f67bab4c1e87eff1b1a337fe9daa6/cli/command/cli.go)
- [dockerd 문서: Insecure registries](https://docs.docker.com/reference/cli/dockerd/#insecure-registries)
- [The ClientHello Got Bigger: 측정 시 offload 주의](https://michealgarner.co.uk/blog/the-clienthello-got-bigger-what-post-quantum-tls-does-to-packet-sizes-mss-and-mi/)
- [App Engine(Go)의 TLS 1.1 이하 차단 대비(관련 글)](https://daewooki.github.io/posts/app-engine-tls11-cutoff-traffic-audit/)
- [Rundeck 6.3.0: Docker 신뢰 체인 운영(관련 글)](https://daewooki.github.io/posts/rundeck-630-conditional-logic-trust-chain/)

[^1]: <https://docs.docker.com/reference/post-quantum-cryptography/>
[^2]: <https://www.rfc-editor.org/rfc/rfc10024.html>
[^3]: <https://go.googlesource.com/website/+/show/eaecc125980d6869aef71e2177a745d3bc8d4c12/_content/doc/go1.24.md>
[^4]: <https://github.com/docker/cli/pull/7581>
[^5]: <https://go.dev/doc/godebug>
[^6]: <https://github.com/golang/go/blob/master/src/crypto/tls/common.go?name=release>
[^7]: <https://www.docker.com/blog/docker-and-the-move-to-post-quantum-cryptography/>
[^8]: <https://docs.docker.com/reference/post-quantum-cryptography/#check-a-connection>
[^9]: <https://tldr.fail/>
[^10]: <https://bugzilla.mozilla.org/show_bug.cgi?id=2042495>
[^11]: <https://michealgarner.co.uk/blog/the-clienthello-got-bigger-what-post-quantum-tls-does-to-packet-sizes-mss-and-mi/>
[^12]: <https://chromium.googlesource.com/external/github.com/docker/cli/+/65b90d88884f67bab4c1e87eff1b1a337fe9daa6/cli/command/cli.go>
[^13]: <https://daewooki.github.io/posts/app-engine-tls11-cutoff-traffic-audit/>
[^14]: <https://docs.docker.com/reference/cli/dockerd/#insecure-registries>
[^15]: <https://daewooki.github.io/posts/rundeck-630-conditional-logic-trust-chain/>
[^16]: <https://docs.docker.com/engine/manage-resources/contexts/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
