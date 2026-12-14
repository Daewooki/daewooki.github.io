---
title: "CloudNativePG 1.31.0: 기본값 강화와 선언형 권한, OTel 로그"
description: "1.31.0의 기본값 변경·권한 선언형·OTLP 로그가 Postgres on Kubernetes 운영 표준을 어떻게 바꾸는지, 업그레이드 점검표로 정리합니다."
date: 2026-12-14 19:18:57 +0900
categories: ["Infrastructure", "CloudNativePG"]
tags: ["postgresql", "kubernetes", "cloudnativepg", "backup", "opentelemetry", "rbac"]
render_with_liquid: false
---

## 1.31.0은 기능 릴리스가 아니라 운영 정책 릴리스에 가깝습니다

2026-12-10에 CloudNativePG 1.31.0이 릴리스됐고(오늘은 2026-12-14 KST), 릴리스 노트의 상당 부분이 “기능 추가”보다 “기본값/정책/운영 전제”를 다시 정의합니다. 이 성격이 중요한 이유는, Postgres on Kubernetes 운영을 표준화할 때 결국 마지막에 남는 것이 기능 목록이 아니라 **기본값과 디프리케이션, 그리고 그로 인한 운영 절차의 변형**이기 때문입니다.

1.31.0에서 눈에 띄는 변화는 네 묶음으로 정리됩니다.

- 백업: 내장 Barman Cloud(barmanObjectStore)가 “여전히 기본값”이지만 1.32.0부터 제거될 것이 확정됐고, 운영 모델을 CNPG-I(plugin) 쪽으로 밀어 붙입니다. 또, VolumeSnapshot 온라인 백업이 WAL 볼륨을 더 이상 스냅샷에 포함하지 않도록 바뀌면서(전용 WAL 볼륨을 쓰는 클러스터에서) 복구 전제가 달라집니다.[^1][^2][^3]
- 스위치오버/페일오버: Lease 기반 모델을 더 안전하게 다듬고, stuck 프로세스가 오래 살아남아 split-brain처럼 보이는 구간이 생기지 않도록 liveness probe의 termination grace period 기본을 바꿉니다. 또한 smart shutdown 기본값이 0으로 내려가면서(신규 클러스터) drain/rolling update의 시간 특성이 달라집니다.[^4][^5][^6]
- 권한: “DB 생성 후 SQL 스크립트로 GRANT/REVOKE”가 아니라 Database/DatabaseRole CRD로 privilege를 선언형으로 옮기려는 방향이 명확해졌고, 동시에 기본 보안 정책(예: PUBLIC CONNECT)을 더 보수적으로 바꿉니다.[^6][^7][^8]
- 관측성: 로그를 OTLP로 Collector에 직접 내보내는 경로가 “부가 기능”이 아니라 운영 표준 옵션으로 올라왔습니다(노드별 log collector 없이도 가능하다는 점이 포인트).[^9][^10]

여기서 핵심은, 1.31.0이 “Postgres를 K8s에 올린다”의 단계가 아니라 “K8s 위 Postgres의 운영 단위를 표준화한다”의 단계에 맞춰 설계됐다는 점입니다. 표준화 단위를 나는 보통 아래 네 개로 잡습니다.

- Backup / Recovery
- Switchover / Failover
- Privilege / Access Control
- Observability

이 네 단위로 보면 1.31.0은 각 단위의 경계가 더 선명해지고, 업그레이드 체크리스트가 단순 버전 확인이 아니라 “운영 전제 확인”으로 바뀝니다.

## 기본값 강화가 운영 모델을 바꾸는 지점

### PUBLIC CONNECT 기본 철회: “DB는 존재하지만 접속이 막힌다”가 정상 상태가 됩니다

1.31.0부터 operator가 생성하는 DB들에서 `PUBLIC`에 대한 `CONNECT`가 기본으로 revoke됩니다. 대상이 꽤 넓습니다.

- `initdb`로 부트스트랩한 신규 클러스터의 `postgres`, `template1`, 애플리케이션 DB
- `Database` 리소스로 새로 만든 모든 DB
- `recovery`/`pg_basebackup` 부트스트랩에서도, 소스에 애플리케이션 DB가 없어서 operator가 새로 만들면 동일 적용

그리고 중요한 예외는 하나입니다. 모니터링이 깨지지 않도록 `cnpg_metrics_exporter` role에는 `CONNECT`가 유지됩니다.[^6][^7]

이 변화는 운영에서 다음을 강제합니다.

- “DB를 만들면 일단 누구나 접속 가능”이라는 PostgreSQL의 관성(기본 privilege)을 더 이상 기대하면 안 됩니다.
- Pooler/sidecar/툴링이 `postgres` DB에 들어가서 무언가 하는 패턴(예: auth_query 기반 PgBouncer 커스텀 인증)이 있다면, 이제 명시적으로 `CONNECT`를 부여해야 합니다.[^6]

PostgreSQL 자체의 기본 동작을 생각하면 왜 이걸 operator 레벨에서 막는지 이해가 됩니다. PostgreSQL은 새로운 데이터베이스에 대해 `PUBLIC`에게 `CONNECT`와 `TEMPORARY`를 기본 부여합니다.[^11]

Kubernetes에서 namespace가 멀티테넌트가 되는 순간, 이 기본값은 “편의”가 아니라 “사고의 시작점”이 됩니다. DB/role을 선언형으로 만들고 GitOps로 굴리려면, 기본값이 안전 쪽으로 기울어야 합니다.

실무적으로는 이 변경이 “접속 장애”로 관측될 때가 있습니다. 신규 클러스터를 올려놓고, 앱 role이 애플리케이션 DB가 아니라 `postgres` DB를 먼저 찍는 코드(health check, migration, connection validation)가 있으면 `permission denied for database`가 뜹니다. 그 순간부터 “권한을 CR로 표준화할 것인가, 예전처럼 PUBLIC을 열어둘 것인가”를 선택해야 합니다.

- 예전 동작을 일부 복원하려면 `allowPublicConnectToPostgres: true`가 있습니다. 다만 이건 `postgres` DB 한정이며, 애플리케이션 DB는 `Database` 리소스로 `public` grant를 따로 걸어야 하고, `template1`은 SQL로 처리해야 합니다.[^6]

나는 운영 표준으로는 복원하지 않는 쪽을 잡습니다. 대신 “권한 선언형”을 강제하는 트리거로 씁니다.

### ServiceAccount token 자동 마운트 금지: sidecar 패턴이 흔들립니다

1.31.0부터 instance Pod에 `automountServiceAccountToken: false`가 기본으로 적용됩니다. (operator가 생성하는 ServiceAccount, major version upgrade Job에도 적용됩니다.)[^3]

의미는 단순합니다.

- CNPG가 Kubernetes API가 필요하면, 필요한 컨테이너에만 projected volume 형태로 토큰을 명시적으로 넣습니다.
- “Pod에 있으면 당연히 토큰이 있다”는 전제가 깨집니다.

이건 보안 관점에서는 좋은 기본값인데, 운영 관점에서 실제로 흔히 깨지는 케이스가 있습니다.

- DB Pod에 사이드카로 `kubectl` 넣어두고, 토큰으로 namespace 리소스를 읽어 무언가 하던 자동화
- 특정 백업/검증 스크립트가 K8s API 호출을 기대하던 구조

CNPG 관점에서 이런 패턴은 권장이라기보다는 우연히 동작하던 것에 가깝습니다. 1.31.0은 그 우연을 없애는 방향입니다.

### smartShutdownTimeout 기본값 0: drain/rolling update의 시간 특성이 바뀝니다

1.31.0부터 `.spec.smartShutdownTimeout`의 기본값이 신규 클러스터에 한해 180초 → 0초로 바뀝니다. 기존 클러스터는 이미 spec에 값이 저장돼 있으니 영향이 없지만, “기존 클러스터를 GitOps로 replace”하는 순간 새 기본값이 적용될 수 있다는 경고가 문서에 명시돼 있습니다.[^6][^5]

0초의 의미는 단순히 “좀 더 빨리 내려간다”가 아닙니다.

- smart shutdown은 기존 세션을 정리할 시간을 주는 대신, 노드 drain / rolling update를 늘어지게 만들 수 있습니다.
- K8s 환경에서 long-lived connection(PgBouncer/애플리케이션 커넥션 풀)이 있는 경우 smart phase가 완료되지 못하고 timeout만 소비하는 일이 흔합니다.

CNPG는 이걸 기본값으로는 포기했습니다. 신규 클러스터는 Pod termination 시 `CHECKPOINT` 후 빠르게 fast shutdown으로 넘어갑니다.[^5]

나는 이 변화를 “운영 표준의 명시화”로 받아들입니다.

- 연결 종료를 기다려야 하는 워크로드(예: 특정 배치/ETL이 커밋 중단에 민감)라면 smartShutdownTimeout을 값으로 고정해야 합니다.
- 그렇지 않다면 0초가 오히려 Kubernetes의 기대(빠른 drain, 빠른 롤링)와 맞습니다.

### liveness probe termination grace period 변경: stuck primary가 오래 버티는 구간을 줄입니다

1.31.0 업그레이드는 “모든 클러스터에서 1회 롤링 업데이트”를 유발합니다. 그 이유 중 하나가 liveness probe 정의 변경입니다.[^12][^3]

이 변화는 꽤 운영 친화적입니다.

- 이전에는 liveness probe로 컨테이너가 kill될 때 kubelet이 Pod-level grace period(기본 `.spec.stopDelay` 1800초)를 따라가면서, instance manager가 신호를 못 받는 이상한 상태에서 primary가 오래 살아남을 수 있었습니다.
- 1.31.0부터는 `postgres` 컨테이너의 liveness probe에 `terminationGracePeriodSeconds`가 기본으로 primary lease duration의 1/3(기본 15s lease라면 5s)로 내려갑니다.[^6]

나는 이걸 “K8s에서의 빠른 격리”로 봅니다. failover가 이미 시작됐는데 이전 primary가 어정쩡하게 살아 있는 시간은 짧을수록 좋습니다.

### 부트스트랩이 Job에서 init container로 이동: 운영 관측 지점이 바뀝니다

1.31.0부터 신규 인스턴스 부트스트랩(`initdb`, recovery, `pg_basebackup`, join, volume snapshot restore)이 별도의 Kubernetes Job이 아니라 instance Pod의 init container에서 수행됩니다.[^3]

이 변화가 만드는 실제 차이는 다음입니다.

- “부트스트랩 Job을 감시하던” 모니터링/자동화는 더 이상 신호를 못 받습니다.
- 실패의 표현이 Job 상태가 아니라 Cluster status phase, Pod init container 상태로 이동합니다.

운영 표준을 만든다면, 이제 “부트스트랩 진행 상황을 어디서 본다”는 항목이 체크리스트에 들어가야 합니다.

## 선언형 권한: Postgres 운영을 SQL 스크립트가 아니라 리소스로 표준화하기

### DatabaseRole: 생성형/회전형 패스워드가 operator의 책임으로 들어옵니다

1.31.0에서 역할 관리의 포인트는 “role을 만들 수 있다”가 아니라 “패스워드 생성/회전을 operator의 reconcile 루프로 끌고 들어왔다”입니다.

- `DatabaseRole`에 `password` stanza가 추가되면서, operator가 password를 생성하고 `kubernetes.io/basic-auth` Secret에 저장할 수 있습니다.
- `duration`/`renewBefore`로 회전 주기까지 선언할 수 있고, Secret 기본 이름은 `<databaserole-name>-password`입니다.
- 기존 `passwordSecret`/`disablePassword`는 deprecated입니다.[^5][^8]

여기서 운영상 제일 중요한 리스크도 함께 생깁니다.

- PostgreSQL role은 패스워드가 하나뿐이라서 회전 시 기존 패스워드는 즉시 무효가 됩니다.
- 애플리케이션이 Secret 변경을 제때 반영하지 못하면 인증 장애가 됩니다.[^8]

그래도 이 모델을 추천하는 이유는, “DB 사용자 credential의 수명”이 이제 K8s 리소스의 수명/정책과 한 덩어리로 묶이기 때문입니다. 쿠버네티스에서 표준화를 한다는 건 결국 **수명주기를 리소스 reconcile로 묶는 것**입니다.

추가로 문서에 명확히 박혀 있는 운영 규칙이 하나 있습니다.

- `renewBefore`의 기본값은 operator의 `EXPIRING_CHECK_THRESHOLD`(기본 7일)이며, `duration`이 짧을 때 “만들자마자 회전 필요”가 되지 않도록 `duration`의 절반으로 cap됩니다.[^8]

이건 회전 정책을 표준화할 때 꽤 유용합니다. duration만 정해도 “회전 경보를 언제 울릴지”의 대략적인 규칙이 생깁니다.

또 하나, 이 기능을 도입할 때 RBAC을 대충 잡으면 안 됩니다.

- 문서에서 `DatabaseRole`에 대한 write 권한은 사실상 해당 namespace의 PostgreSQL에 대한 superuser급 권한과 동급이라고 못박습니다.[^13]

즉, “DBA만 role을 만들 수 있다”는 운영 규칙을 K8s RBAC으로 강제해야 합니다.

### Database: DB-level privilege를 CRD로 고정하고, 실행 순서를 표준화합니다

1.31.0의 `Database.spec.permissions`는 운영 표준을 만들기 좋은 이유가 두 가지 있습니다.

- DB-level privilege(`CONNECT`, `CREATE`, `TEMPORARY`)를 선언형으로 관리할 수 있습니다.
- 실제 적용 결과가 `status.permissions`에 남습니다. 또한 DB-level privilege는 “현재 privilege를 읽고 필요한 경우에만 GRANT/REVOKE”로 동작합니다.[^7][^5]

이게 실무에서 바꾸는 포인트는 “권한 적용 순서”입니다.

- `public` revoke와 특정 role grant를 함께 할 때, 문서에서 grant를 먼저 나열하라고 권합니다. grant가 실패해도 revoke는 적용되기 때문에(그리고 retry되기 때문에) 순서를 잘못 잡으면 의도치 않게 서비스가 먼저 끊길 수 있습니다.[^7]

또한 `cnpg_metrics_exporter`의 `CONNECT`는 신규 생성 DB에는 기본으로 들어가지만, 기존 DB를 `Database` 리소스로 “닫는” 순간에는 직접 grant를 같이 넣어야 할 수 있습니다. 설치/업그레이드 문서가 이걸 업그레이드 체크리스트로 명시합니다.[^6]

### Schema privilege: 선언형이지만 idempotency 모델이 다릅니다

Schema permissions(`USAGE`, `CREATE`)도 선언형으로 들어왔는데, 여기서 함정이 하나 있습니다.

- schema privilege는 “현재 상태를 읽어 동기화”가 아니라, `Database` spec이 변경될 때 적용만 합니다.
- 따라서 DB 안에서 직접 GRANT/REVOKE를 치면, CRD가 자동으로 원복시키지 않습니다.
- spec에서 grant 항목을 삭제해도 revoke되지 않습니다. revoke하려면 `type: revoke`를 유지해야 합니다.[^7]

이건 불편해 보이지만, 나는 오히려 운영 표준화에는 더 낫다고 봅니다.

- 완전한 drift correction 모델은, 결국 “누가 DB에서 직접 손댈 수 있는가”를 더 좁히는 방향으로 가야 합니다.
- 대부분의 조직에서는 그 전 단계로, “권한 변경은 리소스 변경으로만 한다”를 만들고, DB 직접 수정을 운영 규칙으로 금지하는 게 먼저입니다.

CNPG의 schema permission 모델은 이 전환을 강하게 유도합니다.

## 실전 구성: 권한/OTel 로그를 포함한 최소 운영 표준 셋업

아래는 “실제로 돌아가는” 수준으로 만든 데모 구성입니다.

- kind 위에 CNPG 1.31.0 설치
- OpenTelemetry Collector를 클러스터 내부에 띄움
- CNPG Cluster가 로그를 stdout(JSON) + OTLP로 Collector에 export
- DatabaseRole로 reporting role을 생성하고 패스워드를 생성/회전형으로 관리
- Database로 CONNECT를 선언형으로 부여하고, schema permission도 일부 설정

### 1) kind 클러스터 생성

```bash
kind create cluster --name cnpg-131
kubectl cluster-info
```

### 2) CloudNativePG 1.31.0 설치

CNPG는 1.31.0 기준 설치 매니페스트를 공식 문서에서 raw URL로 제공합니다.[^14]

```bash
kubectl apply --server-side -f \
  https://raw.githubusercontent.com/cloudnative-pg/cloudnative-pg/release-1.31/releases/cnpg-1.31.0.yaml

kubectl rollout status deployment -n cnpg-system cnpg-controller-manager
```

### 3) OpenTelemetry Collector 설치(로그만 받아서 stdout으로 내보내기)

관측성 표준의 포인트는 “DB 로그를 어디서든 동일한 형태로 모은다”입니다. CNPG는 JSON stdout을 기본으로 유지하면서, 추가로 OTLP export를 지원합니다.[^9]

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: observability
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: otel-collector-config
  namespace: observability
data:
  config.yaml: |
    receivers:
      otlp:
        protocols:
          grpc:
          http:

    exporters:
      logging:
        verbosity: detailed

    service:
      pipelines:
        logs:
          receivers: [otlp]
          exporters: [logging]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: otel-collector
  namespace: observability
spec:
  replicas: 1
  selector:
    matchLabels:
      app: otel-collector
  template:
    metadata:
      labels:
        app: otel-collector
    spec:
      containers:
        - name: otel-collector
          image: otel/opentelemetry-collector:0.120.0
          args: ["--config=/etc/otel/config.yaml"]
          ports:
            - name: otlp-grpc
              containerPort: 4317
            - name: otlp-http
              containerPort: 4318
          volumeMounts:
            - name: config
              mountPath: /etc/otel
      volumes:
        - name: config
          configMap:
            name: otel-collector-config
---
apiVersion: v1
kind: Service
metadata:
  name: otel-collector
  namespace: observability
spec:
  selector:
    app: otel-collector
  ports:
    - name: otlp-grpc
      port: 4317
      targetPort: 4317
    - name: otlp-http
      port: 4318
      targetPort: 4318
```

```bash
kubectl apply -f otel-collector.yaml
kubectl rollout status -n observability deploy/otel-collector
```

### 4) 로그 OTLP export 환경 변수(Cluster 단위로 주입)

CNPG의 OTLP 로그 export는 표준 `OTEL_*` 환경 변수로 제어됩니다. operator/instance manager/Pooler 각각 자기 환경 변수에서 읽습니다.[^9]

데모라서 TLS 없이 gRPC를 쓰되, 실운영에서는 문서가 권고하는 것처럼 `https` endpoint + `OTEL_EXPORTER_OTLP_CERTIFICATE`를 기본으로 잡는 편이 낫습니다.[^9]

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: db
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: cnpg-otel-env
  namespace: db
data:
  OTEL_EXPORTER_OTLP_ENDPOINT: http://otel-collector.observability.svc:4317
  OTEL_EXPORTER_OTLP_PROTOCOL: grpc
  OTEL_EXPORTER_OTLP_INSECURE: "true"
  OTEL_SERVICE_NAME: cnpg-instance
  OTEL_RESOURCE_ATTRIBUTES: k8s.namespace.name=db
```

```bash
kubectl apply -f cnpg-otel-env.yaml
```

### 5) CNPG Cluster 생성

여기서 일부 필드는 “기본값에 맡기지 않고 운영 표준으로 고정”하는 의미로 명시합니다.

- `smartShutdownTimeout`: 신규 클러스터 기본이 0이므로, 의도에 따라 명시
- `envFrom`: OTLP export를 위해

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: app-pg
  namespace: db
spec:
  instances: 3

  # 운영 표준으로 명시: 1.31.0 신규 클러스터 기본은 0
  # - 0: drain/rollout을 빠르게, 연결은 앱이 책임
  # - 180: 연결 정리 시간을 주되, 롤아웃이 늘어질 수 있음
  smartShutdownTimeout: 0

  storage:
    size: 2Gi

  envFrom:
    - configMapRef:
        name: cnpg-otel-env

  bootstrap:
    initdb:
      database: appdb
      owner: app

  postgresql:
    parameters:
      "log_destination": "csvlog"
      "logging_collector": "on"
      "log_statement": "none"
```

```bash
kubectl apply -f cluster.yaml
kubectl get pods -n db -l cnpg.io/cluster=app-pg
```

이 시점부터 CNPG 인스턴스 로그는 stdout으로 JSON이 나오고, 동시에 OTLP로 Collector에도 들어갑니다. CNPG는 “stdout은 unchanged”를 보장합니다.[^9]

Collector에서 확인:

```bash
kubectl logs -n observability deploy/otel-collector --tail=50
```

### 6) DatabaseRole로 reporting 계정 생성 + 패스워드 생성/회전 선언

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: DatabaseRole
metadata:
  name: app-pg-reporting
  namespace: db
spec:
  cluster:
    name: app-pg
  name: reporting
  login: true

  password:
    mode: generate
    duration: 720h      # 30일
    renewBefore: 72h    # 3일
```

```bash
kubectl apply -f reporting-role.yaml
kubectl get databaserole -n db
kubectl get secret -n db app-pg-reporting-password -o yaml
```

여기서 기억해야 할 운영 규칙이 있습니다.

- rotation이 실제로 돌기 시작하면, 애플리케이션은 Secret reload를 반드시 자동화해야 합니다.
- 이걸 표준화하려면, 앱 프레임워크 레벨에서 “DB credential은 Secret을 watch하고 갱신”이 기본이 되어야 합니다.

### 7) Database로 CONNECT/CREATE/TEMPORARY를 선언형으로 부여

1.31.0의 기본 정책 때문에, 지금 `appdb`는 PUBLIC CONNECT가 막혀 있습니다. app role은 owner라서 들어갈 수 있지만, reporting은 못 들어가는 상태가 정상입니다. 이제 Database 리소스로 CONNECT를 부여합니다.

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Database
metadata:
  name: app-pg-appdb
  namespace: db
spec:
  cluster:
    name: app-pg
  name: appdb
  owner: app

  permissions:
    connect:
      - name: cnpg_metrics_exporter
        type: grant
      - name: reporting
        type: grant
      - name: public
        type: revoke

    temporary:
      - name: reporting
        type: revoke
```

```bash
kubectl apply -f database-permissions.yaml
kubectl get database -n db app-pg-appdb -o yaml
```

`status.permissions`에 적용 결과가 남고, role 미존재 같은 실패도 메시지로 남습니다.[^7]

### 8) schema permissions까지 일부 선언형으로 고정

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Database
metadata:
  name: app-pg-appdb-schema
  namespace: db
spec:
  cluster:
    name: app-pg
  name: appdb
  owner: app

  schemas:
    - name: analytics
      owner: app
      ensure: present
      permissions:
        usage:
          - name: reporting
            type: grant
          - name: public
            type: revoke
        create:
          - name: reporting
            type: revoke
```

schema permission은 spec 변경 시점에만 적용되며, DB 안에서 직접 바꾸면 자동 원복되지 않습니다. 삭제=revocation이 아니라는 점도 동일합니다.[^7]

### 9) 실제 접속 검증

reporting 패스워드를 Secret에서 뽑고, 임시 psql Pod로 접속합니다.

```bash
export REPORTING_PW=$(kubectl get secret -n db app-pg-reporting-password -o jsonpath='{.data.password}' | base64 -d)

kubectl run -n db psql --rm -it --restart=Never \
  --image=ghcr.io/cloudnative-pg/postgresql:19.0-system-trixie \
  --env="PGPASSWORD=${REPORTING_PW}" \
  --command -- psql \
  -h app-pg-rw \
  -U reporting \
  -d appdb \
  -c "select current_user, current_database();"
```

예상 출력은 대략 아래 형태입니다.

```text
 current_user | current_database
--------------+-----------------
 reporting    | appdb
(1 row)
```

`TEMPORARY`를 revoke했으면, 임시 테이블 생성이 막히는지도 같이 확인합니다.

```bash
kubectl run -n db psql --rm -it --restart=Never \
  --image=ghcr.io/cloudnative-pg/postgresql:19.0-system-trixie \
  --env="PGPASSWORD=${REPORTING_PW}" \
  --command -- psql \
  -h app-pg-rw -U reporting -d appdb \
  -c "create temporary table t(x int);"
```

## 백업/복구 표준화: 1.31.0에서 반드시 짚고 넘어갈 디프리케이션

### barmanObjectStore는 “여전히 기본값”이지만, 제거 날짜가 확정됐습니다

1.31 문서 기준으로 백업 method는 세 가지로 정리됩니다.

- `plugin` (CNPG-I)
- `volumeSnapshot`
- `barmanObjectStore` (native Barman Cloud)

여기서 핵심은, `barmanObjectStore`가 1.26부터 deprecated였고, **1.32.0부터 제거**됩니다. 1.31은 “native 지원이 들어있는 마지막 minor”입니다.[^1][^2]

또 하나 위험한 포인트는, `Backup.spec.method`의 기본값이 문서상 `barmanObjectStore`입니다.[^1]

즉, 운영 표준을 재정의할 때 다음이 체크리스트로 고정돼야 합니다.

- “우리는 object store 백업을 어떤 인터페이스로 표준화할 것인가”
  - 1.31에서 native로 계속 갈지(단기)
  - CNPG-I plugin으로 갈지(중장기)
- `method`를 명시했는가 (기본값 의존 제거)

연말에 이걸 재정의하기 좋은 이유는 단순합니다. 1.32로 넘어가면 “마이그레이션을 결정하는 회의”가 아니라 “장애 대응”이 됩니다.

### VolumeSnapshot 온라인 백업에서 WAL 볼륨이 빠집니다: 복구 전제가 바뀝니다

1.31.0부터 전용 WAL 볼륨(`.spec.walStorage`)을 쓰는 클러스터에서, 온라인 VolumeSnapshot 백업은 WAL 볼륨을 스냅샷에 포함하지 않습니다. 문서가 이유를 명확히 말합니다.

- 온라인 백업 복구에는 어차피 WAL archive가 필요하니 WAL 볼륨을 스냅샷에 포함하는 것이 실익이 낮다.
- cold backup은 기존처럼 WAL 볼륨까지 포함한다.
- 업그레이드 이후 만들어진 온라인 snapshot 기반 Backup의 `.status.snapshotBackupStatus.elements`에서 `PG_WAL` 엔트리가 사라진다.

[^3][^15]

이 변화는 “백업이 깨진다”가 아니라, **복구 자동화 스크립트가 깨질 확률**이 높습니다.

- 다른 리전에 snapshot copy를 하던 절차
- `PG_WAL` snapshot을 당연히 존재한다고 가정하고 복구하던 코드

운영 표준을 네 단위로 나누면, 이건 Backup/Recovery 단위의 ‘전제 변경’에 해당합니다. 스위치오버나 권한과 달리, 백업은 “가끔”만 실행되기 때문에 변경을 눈치채기 더 어렵습니다.

## 스위치오버/페일오버: 안전장치가 강해지는 대신, 알람 조건이 바뀝니다

### observed sync replicas 메트릭의 의미 변경: 경보 조건을 바꿔야 합니다

1.31.0에서 `cnpg_collector_sync_replicas` 메트릭의 `observed` 의미가 바뀝니다.

- 이전: `synchronous_standby_names` 설정(요청된 값) 기반
- 이후: `pg_stat_replication.sync_state` 기반(실제 붙어 있는 synchronous standby 수)

그래서 quorum 기반 replication(`method: any`)에서는 `observed`가 `expected`보다 커질 수 있고, 경보는 `observed != expected`가 아니라 `observed < expected`로 바꾸라고 문서가 명시합니다.[^6][^4]

운영에서 이건 실제로 중요합니다.

- `!=` 알람은 “정상인데도 경보”를 만들고, 결국 경보를 무시하게 됩니다.
- `<`로 바꾸면 “원하는 내구성 조건을 못 만족”하는 순간만 잡습니다.

### legacy synchronous replication 설정 디프리케이션

`.spec.minSyncReplicas`, `.spec.maxSyncReplicas`, `.spec.postgresql.syncReplicaElectionConstraint` 기반의 legacy 방법은 1.31에서 deprecated이고 1.33에서 제거 예정입니다.[^5][^6]

표준화 관점에서는 이건 좋은 소식입니다.

- 스펙 필드가 줄어드는 방향이고,
- “동기 복제의 운영 의도”를 `.spec.postgresql.synchronous`로 모으는 쪽이 정책화하기 쉽습니다.

## 관측성: stdout(JSON) 유지 + OTLP 로그 export로 파이프라인이 단순해집니다

CNPG의 로그 모델은 처음부터 일관적이었습니다.

- PostgreSQL 로그 포함 전체 로그를 JSON으로 stdout에 찍고,
- 저장소에 persist하지 않는 것을 보안 상 이유로 선택합니다.[^9]

여기에 1.31 전후로 “OTLP 로그 export”가 운영 옵션으로 올라옵니다.

- operator, instance manager, Pooler의 PgBouncer instance manager가 OTLP로 Collector에 직접 전송 가능
- 노드마다 log collector를 깔지 않아도 됨
- stdout은 unchanged라서 기존 로깅 스택과 병행 가능
- `wal-archive`, `wal-restore` 같은 서브커맨드 로그까지 포함

[^9][^10]

나는 여기서 운영 표준을 다음처럼 잡습니다.

- “stdout 수집”은 Kubernetes 플랫폼 표준(Fluent Bit/Vector/whatever)로 유지
- “OTLP export”는 DB 팀의 표준 디버깅 파이프라인으로 추가
  - DB 장애에서 제일 필요한 건 application trace가 아니라, DB 내부/백업/복구/스위치오버 이벤트 로그를 한 덩어리로 보는 능력입니다.

이 블로그에서 OTel trace 중심으로 정리했던 글들(예: [LLM 앱이 “느려졌는데 왜 느려졌는지”를 OTel Trace로 끝까지 추적하는 법](https://daewooki.github.io/posts/llm-otel-trace-2026-8-2/))은 애플리케이션 계층 얘기였고, CNPG의 OTLP 로그는 인프라 계층 얘기입니다. 둘을 합치면 “장애의 원인”이 아니라 “장애의 결정 과정(왜 그 선택을 했는지)”까지 함께 남길 수 있는 쪽으로 운영이 진화합니다.

## 업그레이드 사전 점검표: 백업/스위치오버/권한/관측성 단위로 나눠서 본다

아래 체크리스트는 “1.31.0으로 올리기 전”과 “1.32+까지 염두에 둔 표준 재정의”를 같이 포함합니다.

### A. Backup / Recovery

1) `barmanObjectStore` 사용 여부 확인

- 1.31은 마지막 minor
- 1.32부터 제거
- `method` 기본값이 barmanObjectStore

```bash
kubectl get cluster -A -o yaml | grep -n "barmanObjectStore" -n
kubectl get scheduledbackup -A -o yaml | grep -n "method:" -n
```

관련 근거:[^1][^2]

2) VolumeSnapshot 기반 백업 + 전용 WAL 볼륨 사용 여부

```bash
kubectl get cluster -A -o yaml | grep -n "walStorage" -n
kubectl get scheduledbackup -A -o yaml | grep -n "volumeSnapshot" -n
```

- 해당 조합이면 1.31.0 이후 온라인 snapshot backup이 `PG_WAL`을 포함하지 않음
- 복구 자동화가 `PG_WAL` snapshot 존재를 가정하는지 점검

관련 근거:[^3][^15]

3) “WAL archive가 진짜로 동작”하는지

1.31.0 변경은 결국 “복구는 WAL archive가 전제”라는 방향입니다. snapshot이든 object store든, WAL archive가 불안정하면 Recovery 표준이 흔들립니다.

### B. Switchover / Failover

1) one-time rolling update 계획

1.31.0 업그레이드는 Pod 정의가 바뀌는 요소(토큰 마운트, liveness probe grace period) 때문에 1회 롤링 업데이트를 동반합니다.[^12][^3]

- maintenance window 확보
- `primaryUpdateStrategy`/Spread upgrades 전략 점검(클러스터 수가 많을 때)

2) 경보 룰 수정

- `cnpg_collector_sync_replicas`의 `observed` 의미 변경
- `observed < expected`로 변경

근거:[^6]

3) legacy synchronous replication 필드 사용 여부

```bash
kubectl get cluster -A -o yaml | egrep -n "minSyncReplicas|maxSyncReplicas|syncReplicaElectionConstraint"
```

- 1.33에서 제거 예정이므로 마이그레이션 계획을 백로그에 넣어야 합니다.

근거:[^5]

4) smartShutdownTimeout 명시 여부(특히 GitOps replace를 하는 팀)

문서가 말하는 위험은 “기존 클러스터도 replace하면 새 기본값이 들어올 수 있다”입니다.[^6]

```bash
kubectl get cluster -A -o jsonpath='{range .items[*]}{.metadata.namespace}/{.metadata.name} {" smartShutdownTimeout="}{.spec.smartShutdownTimeout}{"\n"}{end}'
```

### C. Privilege / Access Control

1) PUBLIC CONNECT 철회 영향 분석

- 신규 클러스터/신규 DB에서만 기본 적용이지만
- 기존 클러스터에서도 새 `Database` 리소스로 만든 DB는 동일 정책

근거:[^6]

2) PgBouncer auth_query/툴링이 `postgres` DB에 접속하는지

- `postgres`/`template1`은 `Database` 리소스로 관리 불가
- 필요한 role에 SQL로 `GRANT CONNECT`가 필요할 수 있음

근거:[^6]

3) “metrics exporter가 접근할 DB”를 닫을 때

- 기존 DB에서 `public` revoke로 DB를 닫는다면, `cnpg_metrics_exporter` grant를 같이 선언

근거:[^6]

4) DatabaseRole RBAC 재점검

- namespace 내 `DatabaseRole` write 권한을 누가 갖는지
- CI/CD가 마음대로 role/password를 만들 수 있는 구조인지

근거:[^13]

### D. Observability

1) OTLP 로그 export 표준 채택 여부

- stdout(JSON) 파이프라인은 유지
- OTLP는 DB 운영 이벤트(backup/switchover/restore)를 묶어서 보는 표준으로 채택할지 결정

근거:[^9]

2) OTEL 환경 변수 주입 방식 표준화

- Cluster별로 `envFrom`를 ConfigMap/Secret로 주입
- Secret을 `env`에 직접 넣지 말라는 문서 경고를 따름

근거:[^9]

## 반론과 회의론: 표준화가 늘 좋은 건 아닙니다

1) PUBLIC CONNECT 철회는 “보안 기본값”이지만, 제품팀 속도를 늦출 수 있습니다.

- 개발 초기에는 psql로 이것저것 붙어보는 일이 많고, DB 권한 모델이 정리되기 전에는 불편합니다.
- 하지만 그 불편을 초기에 받아들이지 않으면, 결국 운영에서 더 크게 치르게 됩니다.

2) 패스워드 자동 회전은 “보안”이 아니라 “운영 자동화 성숙도”를 요구합니다.

- Secret 갱신을 앱이 못 따라오면 장애가 됩니다.
- 표준화를 하려면 앱 런타임이 Secret reload를 지원하는지(또는 롤링 재배포가 가능한지)까지 같이 묶어야 합니다.

3) schema permission은 drift correction이 아니라 “변경 트리거형 적용”입니다.

- 선언형이라서 무조건 GitOps와 잘 맞을 거라고 생각하면 실망합니다.
- 대신 운영 규율(직접 SQL로 만지지 않는다)을 만들고, 권한 변경은 spec 변경으로만 한다는 규칙을 세우면 충분히 쓸 만합니다.

4) OTLP 로그는 로그 파이프라인을 단순화할 수 있지만, 이중 수집 비용이 생깁니다.

- stdout 수집 + OTLP export를 동시에 하면 네트워크/스토리지 비용이 증가할 수 있습니다.
- 다만 DB 운영 이벤트는 “후행 분석 비용”이 훨씬 비싸기 때문에, 비용을 이유로 관측성을 희생하면 결국 더 큰 비용을 냅니다.

## 결론: 1.31.0은 “운영 단위 표준화”를 강제하는 릴리스입니다

CloudNativePG 1.31.0의 변화는 개별 기능보다, 운영 모델의 전제를 바꾸는 쪽에 가깝습니다.

- Backup/Recovery는 CNPG-I로 표준화되는 방향이 확정됐고, native barmanObjectStore는 마지막 minor라는 타임라인이 명확해졌습니다.
- Switchover/Failover는 stuck 상황에서의 격리를 빠르게 가져가고, 경보 룰이 그에 맞게 바뀌어야 합니다.
- Privilege는 PUBLIC CONNECT 철회를 계기로 “접속 가능은 기본, 차단은 옵션”에서 “차단이 기본, 허용은 선언”으로 완전히 뒤집힙니다.
- Observability는 stdout(JSON) 유지 + OTLP export로, 인프라 로그를 OTel 파이프라인에 편입시키는 선택지가 운영 표준에 들어옵니다.

연말에 Postgres on Kubernetes 운영 표준을 재정의하기 좋은 트리거라는 판단은 그대로이고, 1.31.0은 그 재정의의 기준점을 제공하는 릴리스입니다.

## 참고 자료

- [CloudNativePG 1.31.0 and 1.30.3 Released!](https://cloudnative-pg.io/releases/cloudnative-pg-1-31.0-released/)
- [CloudNativePG 1.31 Release Notes](https://cloudnative-pg.io/docs/1.31/release_notes/v1.31/)
- [Installation and upgrades (current)](https://cloudnative-pg.io/documentation/current/installation_upgrade/)
- [Installation and upgrades (1.31)](https://cloudnative-pg.io/docs/1.31/installation_upgrade/)
- [Backup (1.31)](https://cloudnative-pg.io/docs/1.31/backup/)
- [Supported releases policy](https://cloudnative-pg.io/docs/devel/supported_releases/)
- [Declarative role management](https://cloudnative-pg.io/docs/devel/declarative_role_management/)
- [Declarative database management](https://cloudnative-pg.io/docs/devel/declarative_database_management/)
- [Logging](https://cloudnative-pg.io/docs/devel/logging/)
- [Operator capability levels](https://cloudnative-pg.io/docs/devel/operator_capability_levels/)
- [Security](https://cloudnative-pg.io/docs/devel/security/)
- [Appendix: Backup on volume snapshots](https://cloudnative-pg.io/docs/devel/appendixes/backup_volumesnapshot/)
- [PostgreSQL 17 Documentation (Privileges defaults)](https://www.postgresql.org/files/documentation/pdf/17/postgresql-17-US.pdf)
- [GitHub Releases: cloudnative-pg/cloudnative-pg](https://github.com/cloudnative-pg/cloudnative-pg/releases)

[^1]: <https://cloudnative-pg.io/docs/1.31/backup/>
[^2]: <https://cloudnative-pg.io/docs/devel/supported_releases/>
[^3]: <https://cloudnative-pg.io/docs/1.31/installation_upgrade/>
[^4]: <https://cloudnative-pg.io/releases/cloudnative-pg-1-31.0-released/>
[^5]: <https://cloudnative-pg.io/docs/1.31/release_notes/v1.31/>
[^6]: <https://cloudnative-pg.io/documentation/current/installation_upgrade/>
[^7]: <https://cloudnative-pg.io/docs/devel/declarative_database_management/>
[^8]: <https://cloudnative-pg.io/docs/devel/declarative_role_management/>
[^9]: <https://cloudnative-pg.io/docs/devel/logging/>
[^10]: <https://cloudnative-pg.io/docs/devel/operator_capability_levels/>
[^11]: <https://www.postgresql.org/files/documentation/pdf/17/postgresql-17-US.pdf>
[^12]: <https://cloudnative-pg.io/docs/devel/release_notes/v1.31/>
[^13]: <https://cloudnative-pg.io/docs/devel/security/>
[^14]: <https://cloudnative-pg.io/docs/devel/installation_upgrade/>
[^15]: <https://cloudnative-pg.io/docs/devel/appendixes/backup_volumesnapshot/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
