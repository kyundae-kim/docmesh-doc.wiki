# 설정 정의서

DocMesh Document Service의 process environment, programmatic factory 설정, secret 및 배포 정책을 정의한다. 공개 계약 ID는 [API Reference](api.md), 실행 방법은 [예시](examples.md), 복사 가능한 template은 [`.env.example`](../.env.example)을 참조한다.

## 1. 설정 소유권

```text
process environment
  ├─ fastapi-core AppConfig와 service runtime
  │    ├─ root path, OAuth2 URL, CORS, logging
  │    ├─ Keycloak auth client
  │    └─ readiness/service policy
  └─ dms.create_sdk_from_environment()
       ├─ PostgreSQL 또는 SQLite metadata store
       ├─ MinIO object store
       └─ DMS aggregate health
```

PostgreSQL과 MinIO는 DMS managed resource가 조립한다. 따라서 fastapi-core service runtime에는 기본 제품 기준으로 `keycloak`만 활성화하며 PostgreSQL·MinIO를 중복 등록하지 않는다.

`.env.example`은 자동 로드 파일이 아니다. shell export, container environment, orchestrator secret 또는 동등한 mechanism으로 process environment에 주입해야 한다.

## 2. 설정 group

- `CFG-APP`: HTTP 위치, CORS, correlation/logging 정책
- `CFG-AUTH`: Keycloak 인증
- `CFG-DMS`: DMS backend 선택과 조립 정책
- `CFG-STORAGE`: PostgreSQL/SQLite/MinIO
- `CFG-RUNTIME`: startup/readiness/service runtime
- `CFG-PROGRAMMATIC`: Python factory 주입

## 3. Production baseline

### `CFG-APP`

| 변수 | 타입 | upstream 기본값 | 제품 requiredness | secret | 소비자 / 설명 |
| --- | --- | --- | --- | --- | --- |
| `ROOT_PATH` | string | `""` | 배포별 | 아니오 | ASGI root path. route 자체를 변경하지 않음 |
| `TOKEN_URL` | string | `/token` | 배포별 | 아니오 | OpenAPI OAuth2 token URL. 실제 route는 `/token` |
| `CORS_ORIGINS` | CSV string | `*` | 운영 명시 | 아니오 | 허용 origin. credential 사용 시 wildcard 금지 |
| `CORS_CREDENTIALS` | boolean | `false` | 운영 명시 | 아니오 | credential CORS 여부 |
| `DOCMESH_LOG_LEVEL` | string/null | `WARNING` | 운영 권장 | 아니오 | application log level |
| `APP_LOG_PATH` | path/null | 없음 | 선택 | 아니오 | 미설정 시 console 중심; container에서는 보통 미설정 |
| `APP_LOG_JSON` | boolean | `true` | 운영 권장 | 아니오 | JSON logging |
| `APP_LOG_FORCE` | boolean | `false` | 선택 | 아니오 | 기존 logging 강제 재구성 |
| `ACCESS_LOG_ENABLED` | boolean | `true` | 운영 명시 | 아니오 | 일반 access log |
| `ACCESS_LOG_HEALTH_ENABLED` | boolean | `false` | 운영 명시 | 아니오 | health probe access log |

`ROOT_PATH=/dms`를 사용하는 reverse proxy는 외부 요청 `/dms/...`에서 prefix를 적절히 처리해야 한다. `TOKEN_URL=/dms/token`은 OpenAPI client용 외부 URL이며 backend route를 `/dms/token`으로 재등록하지 않는다.

### `CFG-AUTH`

기본 `create_application()`은 auth router를 포함하므로 confidential Keycloak client 기준 아래 네 값이 필요하다.

| 변수 | 타입 | 기본값 | 제품 requiredness | secret | 설명 |
| --- | --- | --- | --- | --- | --- |
| `KEYCLOAK_URL` | string | 없음 | 필수 | 아니오 | Keycloak base URL |
| `KEYCLOAK_REALM` | string | 없음 | 필수 | 아니오 | realm |
| `KEYCLOAK_CLIENT_ID` | string | 없음 | 필수 | 아니오 | client ID |
| `KEYCLOAK_CLIENT_SECRET` | string | 없음 | confidential client 필수 | 예 | 외부 secret 주입 |
| `KEYCLOAK_CLIENT_PUBLIC` | boolean | `false` | 선택 | 아니오 | 의도적 public client에서만 `true` |
| `KEYCLOAK_VERIFY_SSL` | boolean | `true` | 운영 `true` | 아니오 | TLS certificate 검증 |
| `KEYCLOAK_AUDIENCE` | string/null | 없음 | token 정책별 | 아니오 | JWT audience 검증 |
| `KEYCLOAK_TOKEN_GRANT_TYPE` | `password`/`client_credentials` | `password` | 기본 앱 `password` | 아니오 | provider token flow. HTTP form의 선택 `grant_type`은 제공 시 항상 `password`만 허용 |
| `KEYCLOAK_TOKEN_SCOPE` | string/null | 없음 | 선택 | 아니오 | upstream token 요청 scope |
| `KEYCLOAK_REQUEST_TIMEOUT_SECONDS` | integer ≥1 | `10` | 선택 | 아니오 | 요청 timeout |
| `KEYCLOAK_MAX_RETRIES` | integer ≥0 | `3` | 선택 | 아니오 | retry 횟수 |
| `KEYCLOAK_JWKS_CACHE_TTL_SECONDS` | integer ≥0 | `300` | 선택 | 아니오 | JWKS cache TTL |

`KEYCLOAK_TOKEN_USERNAME`, `KEYCLOAK_TOKEN_PASSWORD`는 일반 운영 API의 필수값이 아니며 통합 테스트용 고정 사용자 credential로 분리한다.

`KEYCLOAK_TOKEN_GRANT_TYPE=client_credentials`는 upstream provider 설정으로는 허용되지만 `POST /token`의 OAuth2 password form shape는 그대로 유지되어 `username`, `password`가 필수다. 해당 mode의 제품 사용 계약은 현재 자동화가 고정하지 않으므로 기본 문서 서비스는 `password`를 사용한다.

### `CFG-DMS`

| 변수 | 타입 | 기본값 | 제품 requiredness | secret | 설명 |
| --- | --- | --- | --- | --- | --- |
| `DMS_METADATA_BACKEND` | `postgresql`/`sqlite` | 자동 선택 | 명시 필수 권장 | 아니오 | 운영 `postgresql`, 로컬 개발 `sqlite` |
| `DMS_CONFIGURATION_STRICT` | boolean | `false` | 운영 `true` | 아니오 | 모호하거나 알 수 없는 DMS 구성 거부 |
| `DOCMESH_ENV` | string | `development` | 운영 명시 | 아니오 | 환경 이름 |
| `DOCMESH_SECURITY_MODE` | `development`/`production` | alias 판정 | 운영 명시 권장 | 아니오 | 명시값이 환경 alias보다 우선 |
| `DOCMESH_PRODUCTION_ALIASES` | CSV | `prod,production` | 선택 | 아니오 | custom 운영 환경 이름 |
| `DOCMESH_HEALTHCHECK_ENABLED` | boolean | App `false`, DMS `true` | 반드시 명시 | 아니오 | DMS factory와 managed-resource startup check가 서로 다른 기본값을 가지므로 명시 |

운영 `DOCMESH_SECURITY_MODE=production`에서는 최소 `KEYCLOAK_VERIFY_SSL=true`, `MINIO_SECURE=true`, `MINIO_CERT_CHECK=true`가 필요하며 placeholder endpoint/credential이 거부될 수 있다.

### `CFG-STORAGE` — PostgreSQL

운영 및 integration release gate는 PostgreSQL이다.

| 변수 | 타입 | 기본값 | 제품 requiredness | secret | 설명 |
| --- | --- | --- | --- | --- | --- |
| `POSTGRES_HOST` | string | 없음 | 필수 | 아니오 | DB host |
| `POSTGRES_PORT` | integer ≥1 | `5432` | 선택 | 아니오 | DB port |
| `POSTGRES_DB` | string | 없음 | 필수 | 아니오 | database |
| `POSTGRES_USER` | string | 없음 | 필수 | credential | DB user |
| `POSTGRES_PASSWORD` | string | 없음 | 필수 | 예 | DB password |
| `POSTGRES_SSLMODE` | string | `prefer` | 운영 정책별 | 아니오 | PostgreSQL SSL mode |
| `POSTGRES_CONNECT_TIMEOUT_SECONDS` | integer ≥1 | `10` | 선택 | 아니오 | connect timeout |
| `POSTGRES_POOL_SIZE` | integer ≥1 | `5` | 선택 | 아니오 | pool size |
| `POSTGRES_MAX_OVERFLOW` | integer ≥0 | `10` | 선택 | 아니오 | overflow connections |
| `POSTGRES_POOL_PRE_PING` | boolean | `false` | 선택 | 아니오 | checkout 전 연결 검사 |
| `POSTGRES_POOL_RECYCLE_SECONDS` | integer ≥-1 | `-1` | 선택 | 아니오 | connection recycle |
| `POSTGRES_ECHO` | boolean | `false` | 개발 진단 전용 권장 | 아니오 | SQL log; 운영 활성화 금지 권장 |
| `POSTGRES_APPLICATION_NAME` | string/null | 없음 | 선택 | 아니오 | DB 관측성 이름 |

`POSTGRES_DSN`은 dms-core v0.6.0에서 지원하지 않는다. 단독 또는 개별 `POSTGRES_*`와 병용하지 않는다.

### `CFG-STORAGE` — MinIO

모든 metadata backend에서 MinIO가 필요하다. upstream 공통 설정과 달리 DMS 제품 factory에서는 `MINIO_BUCKET`도 필수다.

| 변수 | 타입 | 기본값 | 제품 requiredness | secret | 설명 |
| --- | --- | --- | --- | --- | --- |
| `MINIO_ENDPOINT` | string | 없음 | 필수 | 아니오 | `host:port` 또는 지원 endpoint |
| `MINIO_ACCESS_KEY` | string | 없음 | 필수 | 예 | access credential |
| `MINIO_SECRET_KEY` | string | 없음 | 필수 | 예 | secret credential |
| `MINIO_BUCKET` | string | 없음 | 필수 | 아니오 | 문서 object bucket |
| `MINIO_SECURE` | boolean | `true` | 운영 `true` | 아니오 | TLS 사용 |
| `MINIO_CERT_CHECK` | boolean | `true` | 운영 `true` | 아니오 | 인증서 검증 |
| `MINIO_REGION` | string/null | 없음 | 선택 | 아니오 | region |
| `MINIO_REQUEST_TIMEOUT_SECONDS` | integer ≥1 | `30` | 선택 | 아니오 | 요청 timeout |
| `MINIO_MAX_RETRIES` | integer ≥0 | `3` | 선택 | 아니오 | retry 횟수 |

### `CFG-RUNTIME`

| 변수 | 타입 | 기본값 | 제품 requiredness | secret | 설명 |
| --- | --- | --- | --- | --- | --- |
| `DOCMESH_SERVICES` | CSV | 빈 목록 | 기본 앱 `keycloak` | 아니오 | fastapi-core service runtime. PostgreSQL/MinIO는 넣지 않음 |
| `READINESS_REQUIRED_SERVICES` | CSV | 빈 목록 | 기본 앱 `keycloak` | 아니오 | enabled service의 부분집합이어야 함 |
| `DOCMESH_SERVICE_ALTERNATIVES` | `a,b;c,d` | 빈 목록 | 선택 | 아니오 | `;` group, `,` alternatives |
| `DOCMESH_STARTUP_FAILURE_MODE` | `fail`/`report` | `fail` | 운영 `fail` | 아니오 | service runtime startup failure 정책 |
| `DOCMESH_STARTUP_HEALTHCHECK_ATTEMPTS` | integer ≥1 | `1` | 선택 | 아니오 | service runtime retry 시도 |
| `DOCMESH_STARTUP_HEALTHCHECK_RETRY_DELAY_SECONDS` | number ≥0 | `0` | 선택 | 아니오 | retry 간격 |
| `READINESS_PARALLEL` | boolean | `false` | 선택 | 아니오 | readiness 병렬 실행 |
| `READINESS_TIMEOUT_SECONDS` | positive number/null | 없음 | 선택 | 아니오 | check별 timeout |
| `READINESS_OVERALL_TIMEOUT_SECONDS` | positive number/null | 없음 | 선택 | 아니오 | 전체 readiness timeout |

service runtime의 failure/retry 설정은 DMS `ManagedResource` startup check에 자동 적용되지 않는다.

## 4. 개발 및 테스트 대안

### `CFG-STORAGE` — SQLite metadata backend

`DMS_METADATA_BACKEND=sqlite`일 때만 사용한다. MinIO 설정은 계속 필수다.

| 변수 | 타입 | 기본값 | requiredness | 설명 |
| --- | --- | --- | --- | --- |
| `SQLITE_PATH` | string | 없음 | 필수 | 파일 경로 또는 개발용 `:memory:` |
| `SQLITE_READONLY` | boolean | `false` | 선택 | read-only mode |
| `SQLITE_ENABLE_WAL` | boolean | `false` | 선택 | WAL |
| `SQLITE_BUSY_TIMEOUT_MS` | integer ≥0 | `5000` | 선택 | busy timeout |
| `SQLITE_CHECK_SAME_THREAD` | boolean | `false` | 선택 | sqlite thread check |
| `SQLITE_ECHO` | boolean | `false` | 선택 | SQL log |

PostgreSQL과 SQLite 설정을 동시에 둔 자동선택은 피한다. strict mode에서는 모호한 구성을 거부한다.

### Integration test credential

| 변수 | 타입 | secret | 설명 |
| --- | --- | --- | --- |
| `KEYCLOAK_TOKEN_USERNAME` | string | credential | 통합 테스트 `/token` 사용자 |
| `KEYCLOAK_TOKEN_PASSWORD` | string | 예 | 통합 테스트 비밀번호 |

일반 운영 container에 고정 사용자 비밀번호를 주입하지 않는다.

## 5. Programmatic configuration

### `CFG-PROGRAMMATIC`

`API-HOST-001`의 factory는 다음 값을 직접 받을 수 있다.

| parameter | 타입 | 기본값 | 역할 |
| --- | --- | --- | --- |
| `sdk` | `DefaultDocumentManagementSDK | None` | `None` | 주입된 SDK 또는 environment factory 사용 |
| `config` | `AppConfig | None` | `None` | HTTP/runtime config 직접 주입 또는 environment load |
| `include_auth_router` | `bool` | `True` | `/token`, `/user` 포함 여부 |
| `auth_provider` | `Any | None` | `None` | 명시적 auth provider 주입 |

Programmatic injection은 embedding/test 경계다. 기본 production ASGI entrypoint는 environment에서 필수 DMS 및 auth 구성을 검증한다.

## 6. 현재 제품 범위 밖의 upstream 설정

다음 upstream service는 현재 문서 서비스 공개 제품 계약이 아니다. 활성화하면 별도 제품 결정, API/보안/health 문서와 테스트가 필요하다.

- Milvus (`MILVUS_*`): 검색/vector 기능 범위 밖
- Ollama (`OLLAMA_*`): 생성/embedding 기능 범위 밖
- Langfuse (`LANGFUSE_*`): tracing integration 범위 밖
- NATS (`NATS_*`): 문서 event publish/subscribe 계약 범위 밖
- Keycloak provisioning (`KEYCLOAK_PROVISIONING_*`, admin credential, realm/client role bootstrap): 제품은 인증 소비자이며 provisioning service가 아님

이 변수들을 제품 `.env.example`에 활성 설정으로 추가하지 않는다.

## 7. 금지 및 보안 정책

- `POSTGRES_DSN`을 설정하지 않는다.
- 실제 secret을 `.env.example`, source, Docker image, API response 또는 log에 기록하지 않는다.
- production에서 `MINIO_SECURE=false`, `MINIO_CERT_CHECK=false`, `KEYCLOAK_VERIFY_SSL=false`를 사용하지 않는다.
- `CORS_CREDENTIALS=true`와 `CORS_ORIGINS=*`를 함께 사용하지 않는다.
- production에서 placeholder secret, localhost/example endpoint, `POSTGRES_ECHO=true`를 사용하지 않는다.
- `DOCMESH_SERVICES`에 `postgres,minio`를 추가해 DMS SDK 저장소 조립을 중복하지 않는다.
- `.release/.env` 같은 실제 배포 secret 파일은 Git에 commit하지 않는다.

## 8. API 역추적 행렬

| API ID | 직접 또는 간접 설정 group |
| --- | --- |
| `API-AUTH-001` | `CFG-APP`, `CFG-AUTH`, `CFG-RUNTIME` |
| `API-AUTH-002` | `CFG-APP`, `CFG-AUTH`, `CFG-RUNTIME` |
| `API-DOC-001` | `CFG-APP`, `CFG-AUTH`, `CFG-DMS`, `CFG-STORAGE`, `CFG-RUNTIME` |
| `API-DOC-002` | `CFG-APP`, `CFG-AUTH`, `CFG-DMS`, `CFG-STORAGE`, `CFG-RUNTIME` |
| `API-DOC-003` | `CFG-APP`, `CFG-AUTH`, `CFG-DMS`, `CFG-STORAGE`, `CFG-RUNTIME` |
| `API-DOC-004` | `CFG-APP`, `CFG-AUTH`, `CFG-DMS`, `CFG-STORAGE`, `CFG-RUNTIME` |
| `API-DOC-005` | `CFG-APP`, `CFG-AUTH`, `CFG-DMS`, `CFG-STORAGE`, `CFG-RUNTIME` |
| `API-DOC-006` | `CFG-APP`, `CFG-AUTH`, `CFG-DMS`, `CFG-STORAGE`, `CFG-RUNTIME` |
| `API-DOC-007` | `CFG-APP`, `CFG-AUTH`, `CFG-DMS`, `CFG-STORAGE`, `CFG-RUNTIME` |
| `API-OPS-001` | `CFG-APP`, `CFG-RUNTIME` |
| `API-OPS-002` | `CFG-APP`, `CFG-DMS`, `CFG-STORAGE`, `CFG-RUNTIME` |
| `API-SYS-001` | `CFG-APP`, `CFG-AUTH` |
| `API-SYS-002` | `CFG-APP`, `CFG-AUTH` |
| `API-SYS-003` | `CFG-APP`, `CFG-AUTH` |
| `API-SYS-004` | `CFG-APP` |
| `API-HOST-001` | `CFG-PROGRAMMATIC`, `CFG-APP`, `CFG-DMS`, `CFG-STORAGE`, `CFG-AUTH`, `CFG-RUNTIME` |
| `API-HOST-002` | `CFG-APP`, `CFG-DMS`, `CFG-STORAGE`, `CFG-AUTH`, `CFG-RUNTIME` |

## 9. 시작 전 점검

1. `.env.example`을 복사하되 실제 secret은 secret manager 또는 안전한 배포 파일로 교체한다.
2. PostgreSQL 또는 SQLite 중 하나를 명시하고 MinIO bucket 접근 권한을 확인한다.
3. `DOCMESH_HEALTHCHECK_ENABLED`를 명시한다.
4. `DOCMESH_SERVICES=keycloak`과 `READINESS_REQUIRED_SERVICES=keycloak`의 부분집합 조건을 확인한다.
5. production TLS, CORS, root path, token URL을 확인한다.
6. startup 후 `API-OPS-001`, `API-OPS-002`, `API-SYS-001`을 probe한다.
