# 설정 정의서

| 항목 | 내용 |
| --- | --- |
| 제품 | DocMesh Document Service |
| 대상 릴리스 | MVP (`docmesh-doc` 0.3.0) |
| 기준 dependency | `fastapi-core` 0.5.0, `dms-core` 0.5.0, `docmesh-py-core` 0.4.0 |
| 최종 코드 대조일 | 2026-07-20 |
| API | [공개 API Reference](api.md) |
| 실행 예시 | [API 사용 예시](examples.md) |

## 1. 범위와 설정 소유권

이 문서는 제품 동작에 영향을 주는 공개 환경설정 계약을 `CFG-*` ID로 추적한다.

```text
process environment
  ├─ fastapi-core AppConfig
  │    ├─ ASGI/CORS/readiness/logging
  │    └─ ServiceRuntime: Keycloak
  └─ dms.create_sdk_from_environment()
       ├─ PostgreSQL metadata store
       └─ MinIO object store
```

핵심 경계:

- 제품 앱 조립은 [`create_application()`](../docmesh_doc/application.py#L16-L41)에서 수행한다.
- PostgreSQL·MinIO는 DMS SDK가 조립한다. `DOCMESH_SERVICES`에 `postgres,minio`를 넣어 중복 조립하지 않는다.
- 기본 앱의 `/token`, `/user`와 문서 인증을 위해 Keycloak은 `fastapi-core` ServiceRuntime에서 선택한다.
- `.env` 파일은 자동으로 로드되지 않는다. shell export, container `env_file`, orchestrator 또는 secret manager로 process environment에 주입한다.
- secret 값은 문서, source, Git, log, response에 저장하지 않는다.

## 2. 필수 운영 baseline

PostgreSQL + MinIO + Keycloak을 사용하는 기본 제품 앱의 최소 예시다. placeholder를 실제 secret으로 대체하되 파일을 Git에 추가하지 않는다.

```env
DOCMESH_ENV=production
DOCMESH_SECURITY_MODE=production

ROOT_PATH=/dms
TOKEN_URL=/dms/token
CORS_ORIGINS=https://app.example.com
CORS_CREDENTIALS=true

DOCMESH_SERVICES=keycloak
READINESS_REQUIRED_SERVICES=keycloak
DOCMESH_HEALTHCHECK_ENABLED=true
DOCMESH_STARTUP_FAILURE_MODE=fail
READINESS_PARALLEL=false
READINESS_TIMEOUT_SECONDS=5
READINESS_OVERALL_TIMEOUT_SECONDS=15

DMS_METADATA_BACKEND=postgresql
DMS_CONFIGURATION_STRICT=true
POSTGRES_HOST=postgres
POSTGRES_PORT=5432
POSTGRES_DB=docmesh
POSTGRES_USER=docmesh
POSTGRES_PASSWORD=<secret>

MINIO_ENDPOINT=minio.example.com:9000
MINIO_ACCESS_KEY=<secret>
MINIO_SECRET_KEY=<secret>
MINIO_BUCKET=documents
MINIO_SECURE=true

KEYCLOAK_URL=https://keycloak.example.com
KEYCLOAK_REALM=docmesh
KEYCLOAK_CLIENT_ID=docmesh-document-service
KEYCLOAK_CLIENT_SECRET=<secret>
KEYCLOAK_CLIENT_PUBLIC=false
KEYCLOAK_VERIFY_SSL=true
```

`ROOT_PATH` 없이 직접 노출하면 `ROOT_PATH`를 제거하고 `TOKEN_URL=/token`을 사용한다. credential을 허용하는 CORS에서는 `CORS_ORIGINS=*`를 사용하지 않는다.

## 3. 설정 Reference

표의 **필수성**은 upstream model이 아니라 이 제품의 기본 배포 계약을 기준으로 한다.

- 필수: 기본 제품 앱에 항상 필요
- 조건부: 특정 기능·배포 정책을 활성화할 때 필요
- 선택: 생략 시 기본값 사용
- 금지: 설정하면 조립을 거부해야 함

### 3.1 FastAPI 애플리케이션

| Config ID | 환경변수 | 타입 | 기본값 | 필수성 | Secret | 제품 효과 | SRS |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CFG-APP-001 | `ROOT_PATH` | string | `""` | 조건부 | 아니오 | ASGI root path; proxy prefix | SRS-CFG-003 |
| CFG-APP-002 | `TOKEN_URL` | string | `/token` | 조건부 | 아니오 | OpenAPI OAuth2 URL; 실제 route는 `/token` 고정 | SRS-CFG-003 |
| CFG-APP-003 | `CORS_ORIGINS` | CSV | `*` | 운영 필수 | 아니오 | 허용 origin | SRS-CFG-003, SEC-006 |
| CFG-APP-004 | `CORS_CREDENTIALS` | bool | `false` | 선택 | 아니오 | credential 포함 CORS 허용 | SRS-CFG-003, SEC-006 |
| CFG-APP-005 | `READINESS_PARALLEL` | bool | `false` | 선택 | 아니오 | readiness check 병렬 실행 | SRS-CFG-003, OPS-002~004 |
| CFG-APP-006 | `READINESS_TIMEOUT_SECONDS` | float 또는 미지정 | `None` | 선택 | 아니오 | check별 timeout; 지정 시 양수 | SRS-CFG-003, OPS-003 |
| CFG-APP-007 | `READINESS_OVERALL_TIMEOUT_SECONDS` | float 또는 미지정 | `None` | 선택 | 아니오 | 전체 readiness timeout; 지정 시 양수 | SRS-CFG-003, OPS-003 |
| CFG-APP-008 | `DOCMESH_SERVICE_ALTERNATIVES` | 그룹 문자열 | 빈 목록 | 선택 | 아니오 | `;` 그룹, `,` 대안; 제품 baseline은 미사용 | SRS-CFG-004 간접 |
| CFG-APP-009 | `DOCMESH_HEALTHCHECK_ENABLED` | bool | FastAPI `false`, DMS 미지정 시 활성 | **필수** | 아니오 | managed-resource startup check와 DMS factory startup check | SRS-ARC-005, STO-005 |
| CFG-APP-010 | `DOCMESH_STARTUP_FAILURE_MODE` | `fail` 또는 `report` | `fail` | 운영 권장 | 아니오 | service runtime startup 실패 정책 | SRS-ARC-005 |
| CFG-APP-011 | `DOCMESH_STARTUP_HEALTHCHECK_ATTEMPTS` | integer | `1` | 선택 | 아니오 | startup check 최대 시도; 1 이상 | SRS-ARC-005 간접 |
| CFG-APP-012 | `DOCMESH_STARTUP_HEALTHCHECK_RETRY_DELAY_SECONDS` | float | `0` | 선택 | 아니오 | startup retry 지연; 0 이상 | SRS-ARC-005 간접 |
| CFG-APP-013 | `DOCMESH_LOG_LEVEL` | string | `WARNING` | 선택 | 아니오 | root log level | SRS-ERR-003~004 |
| CFG-APP-014 | `APP_LOG_PATH` | string 또는 미지정 | `None` | 선택 | 아니오 | log file path; 미사용 시 변수 제거 | SRS-ERR-004 |
| CFG-APP-015 | `APP_LOG_JSON` | bool | `true` | 운영 권장 | 아니오 | JSON formatter | SRS-ERR-003~004, OPS-005 |
| CFG-APP-016 | `APP_LOG_FORCE` | bool | `false` | 선택 | 아니오 | 기존 handler 강제 재구성 | SRS-ERR-004 간접 |
| CFG-APP-017 | `DOCMESH_SERVICES` | CSV | 빈 목록 | **필수** | 아니오 | 제품은 `keycloak`; `postgres,minio` 금지 | SRS-CFG-004, SEC-001~002 |
| CFG-APP-018 | `READINESS_REQUIRED_SERVICES` | CSV | 빈 목록 | 정책상 필수 | 아니오 | 보통 `keycloak`; enabled의 부분집합 | SRS-CFG-004, OPS-003~004 |

형식:

- bool truthy/falsy는 dependency parser 규칙을 따른다.
- `CORS_ORIGINS`, `DOCMESH_SERVICES`, `READINESS_REQUIRED_SERVICES`는 CSV다.
- `DOCMESH_SERVICE_ALTERNATIVES=postgres,sqlite;minio,milvus`처럼 그룹은 `;`, 대안은 `,`다.
- `READINESS_REQUIRED_SERVICES`의 모든 서비스는 `DOCMESH_SERVICES`에도 있어야 한다.
- `TOKEN_URL`은 OAuth2 schema만 바꾸고 `POST /token` path는 바꾸지 않는다.

### 3.2 공통 runtime과 DMS 선택

| Config ID | 환경변수 | 값/기본값 | 필수성 | Secret | 제품 효과 | SRS |
| --- | --- | --- | --- | --- | --- | --- |
| CFG-COMMON-001 | `DOCMESH_ENV` | `development` | 운영 필수 | 아니오 | 실행 환경 이름 | SRS-CFG-001, STO-004 |
| CFG-COMMON-002 | `DOCMESH_SECURITY_MODE` | `development`, `production`, 미지정 | 운영 권장 | 아니오 | 명시적 보안 검증 mode | SRS-CFG-001, STO-004 |
| CFG-COMMON-003 | `DOCMESH_PRODUCTION_ALIASES` | `prod,production` | 선택 | 아니오 | production 환경 alias | SRS-CFG-001 간접 |
| CFG-DMS-001 | `DMS_METADATA_BACKEND` | `postgresql`, `sqlite`, 자동 | **필수** | 아니오 | 승인 배포는 `postgresql` | SRS-STO-001~002 |
| CFG-DMS-002 | `DMS_CONFIGURATION_STRICT` | `false` | 운영 권장 | 아니오 | PostgreSQL/SQLite 모호성 거부 | SRS-CFG-001, STO-002 |
| CFG-DMS-003 | `DOCMESH_HEALTHCHECK_ENABLED` | 미지정 시 DMS factory 활성 | **필수** | 아니오 | SDK 조립 startup health | SRS-STO-005 |

DMS metadata store 선택 순서:

1. `DMS_METADATA_BACKEND=postgresql|sqlite`가 있으면 해당 backend만 선택한다.
2. 미지정이고 `POSTGRES_*`가 하나라도 있으면 PostgreSQL을 선택한다.
3. PostgreSQL 설정이 없고 `SQLITE_PATH`가 있으면 SQLite를 선택한다.
4. 둘 다 있고 strict=false이면 PostgreSQL + warning이다.
5. 둘 다 있고 strict=true이면 조립 오류다.

운영 baseline은 자동 선택에 기대지 않고 `DMS_METADATA_BACKEND=postgresql`, `DMS_CONFIGURATION_STRICT=true`를 명시한다.

### 3.3 PostgreSQL metadata store

| Config ID | 환경변수 | 타입/기본값 | 필수성 | Secret | 설명 | SRS |
| --- | --- | --- | --- | --- | --- | --- |
| CFG-PG-001 | `POSTGRES_HOST` | string | 필수 | 아니오 | PostgreSQL host | SRS-STO-001~002 |
| CFG-PG-002 | `POSTGRES_PORT` | integer, `5432` | 선택 | 아니오 | port | SRS-STO-001 |
| CFG-PG-003 | `POSTGRES_DB` | string | 필수 | 아니오 | database | SRS-STO-001~002 |
| CFG-PG-004 | `POSTGRES_USER` | string | 필수 | 민감 식별자 | 계정 | SRS-STO-001, CFG-001 |
| CFG-PG-005 | `POSTGRES_PASSWORD` | string | 필수 | **예** | password | SRS-STO-001, CFG-002 |
| CFG-PG-006 | `POSTGRES_SSLMODE` | string, `prefer` | 선택 | 아니오 | SSL mode | SRS-STO-002 |
| CFG-PG-007 | `POSTGRES_CONNECT_TIMEOUT_SECONDS` | integer, `10` | 선택 | 아니오 | connection timeout | SRS-STO-002, OPS-003 |
| CFG-PG-008 | `POSTGRES_POOL_SIZE` | integer, `5` | 선택 | 아니오 | connection pool size | SRS-STO-002 간접 |
| CFG-PG-009 | `POSTGRES_MAX_OVERFLOW` | integer, `10` | 선택 | 아니오 | pool overflow | SRS-STO-002 간접 |
| CFG-PG-010 | `POSTGRES_DSN` | 지원하지 않음 | **금지** | **예** | 발견 시 조립 전에 거부 | SRS-STO-001 |

`POSTGRES_DSN`은 단독·개별 필드 병용 모두 지원하지 않는다. URL/DSN 전체를 log나 오류 응답에 노출하지 않는다.

### 3.4 MinIO object store

| Config ID | 환경변수 | 타입/기본값 | 필수성 | Secret | 설명 | SRS |
| --- | --- | --- | --- | --- | --- | --- |
| CFG-MINIO-001 | `MINIO_ENDPOINT` | string | 필수 | 아니오 | `host:port` endpoint | SRS-STO-003~004 |
| CFG-MINIO-002 | `MINIO_ACCESS_KEY` | string | 필수 | **예** | access key | SRS-STO-003, CFG-002 |
| CFG-MINIO-003 | `MINIO_SECRET_KEY` | string | 필수 | **예** | secret key | SRS-STO-003, CFG-002 |
| CFG-MINIO-004 | `MINIO_BUCKET` | string | **필수** | 아니오 | document bucket | SRS-STO-003~004 |
| CFG-MINIO-005 | `MINIO_SECURE` | bool, `true` | 운영 명시 권장 | 아니오 | TLS 사용 여부 | SRS-STO-004 |
| CFG-MINIO-006 | `MINIO_REGION` | string 또는 미지정 | 선택 | 아니오 | region | SRS-STO-003 간접 |
| CFG-MINIO-007 | `MINIO_REQUEST_TIMEOUT_SECONDS` | integer, `30` | 선택 | 아니오 | 요청 timeout | SRS-OPS-003 간접 |
| CFG-MINIO-008 | `MINIO_MAX_RETRIES` | integer, `3` | 선택 | 아니오 | 최대 retry | SRS-OPS-003 간접 |

`fastapi-core` 서비스 model에서는 `MINIO_BUCKET`이 optional일 수 있지만 DMS factory와 제품 계약에서는 항상 필수다. filename, `created_by`, 사용자 metadata는 MinIO object metadata에 저장하지 않는다.

### 3.5 Keycloak 인증

기본 `create_application()`은 auth router를 포함하고 문서 API는 인증을 요구하므로 기본 제품 앱에서 Keycloak 설정은 필수다.

| Config ID | 환경변수 | 타입/기본값 | 필수성 | Secret | 설명 | SRS |
| --- | --- | --- | --- | --- | --- | --- |
| CFG-KC-001 | `KEYCLOAK_URL` | string | 필수 | 아니오 | base URL | SRS-CFG-001, SEC-001~002 |
| CFG-KC-002 | `KEYCLOAK_REALM` | string | 필수 | 아니오 | realm | SRS-CFG-001, SEC-002 |
| CFG-KC-003 | `KEYCLOAK_CLIENT_ID` | string | 필수 | 아니오 | OAuth client ID | SRS-CFG-001, SEC-002 |
| CFG-KC-004 | `KEYCLOAK_CLIENT_SECRET` | string 또는 미지정 | confidential client 조건 | **예** | client secret | SRS-CFG-002 |
| CFG-KC-005 | `KEYCLOAK_CLIENT_PUBLIC` | bool, `false` | 선택 | 아니오 | public/confidential client | SRS-SEC-002 |
| CFG-KC-006 | `KEYCLOAK_VERIFY_SSL` | bool, `true` | 운영 명시 권장 | 아니오 | TLS 인증서 검증 | SRS-CFG-001 |
| CFG-KC-007 | `KEYCLOAK_AUDIENCE` | string 또는 미지정 | 정책 조건 | 아니오 | token audience | SRS-SEC-002~003 |
| CFG-KC-008 | `KEYCLOAK_TOKEN_GRANT_TYPE` | string, `password` | 선택 | 아니오 | `/token` grant type | SRS-ARC-001 |
| CFG-KC-009 | `KEYCLOAK_TOKEN_SCOPE` | string 또는 미지정 | 정책 조건 | 아니오 | 기본 token scope | SRS-SEC-003 |
| CFG-KC-010 | `KEYCLOAK_TOKEN_USERNAME` | string 또는 미지정 | service password grant 조건 | **예** | service username | SRS-CFG-002 간접 |
| CFG-KC-011 | `KEYCLOAK_TOKEN_PASSWORD` | string 또는 미지정 | 위 조건 | **예** | service password | SRS-CFG-002 |
| CFG-KC-012 | `KEYCLOAK_REQUEST_TIMEOUT_SECONDS` | integer, `10` | 선택 | 아니오 | 요청 timeout | SRS-OPS-003~004 |
| CFG-KC-013 | `KEYCLOAK_MAX_RETRIES` | integer, `3` | 선택 | 아니오 | 최대 retry | SRS-OPS-003~004 |
| CFG-KC-014 | `KEYCLOAK_JWKS_CACHE_TTL_SECONDS` | integer, `300` | 선택 | 아니오 | JWKS cache TTL | SRS-SEC-002 |

Hard delete permission 문자열은 `document:delete:hard`다. realm role, 모든 client role, OAuth scope의 합집합에서 평가한다.

### 3.6 선택 Keycloak provisioning

제품 runtime에 필수는 아니지만 `keycloak` service config가 인식하는 공개 설정이다.

| Config ID | 환경변수 | 기본값 | Secret | 규칙 |
| --- | --- | --- | --- | --- |
| CFG-KCP-001 | `KEYCLOAK_PROVISIONING_ENABLED` | `false` | 아니오 | realm/client provisioning 활성화 |
| CFG-KCP-002 | `KEYCLOAK_PROVISIONING_DRY_RUN` | `false` | 아니오 | 변경 없는 검증 |
| CFG-KCP-003 | `KEYCLOAK_ADMIN_REALM` | `master` | 아니오 | 관리자 realm |
| CFG-KCP-004 | `KEYCLOAK_ADMIN_CLIENT_ID` | `admin-cli` | 아니오 | 관리자 client ID |
| CFG-KCP-005 | `KEYCLOAK_ADMIN_CLIENT_SECRET` | `None` | **예** | service-account 관리자 인증 |
| CFG-KCP-006 | `KEYCLOAK_ADMIN_USERNAME` | `None` | **예** | password 관리자 인증 |
| CFG-KCP-007 | `KEYCLOAK_ADMIN_PASSWORD` | `None` | **예** | password 관리자 인증 |
| CFG-KCP-008 | `KEYCLOAK_REALM_ENABLED` | `true` | 아니오 | realm 활성화 |
| CFG-KCP-009 | `KEYCLOAK_REALM_DISPLAY_NAME` | `None` | 아니오 | 표시 이름 |
| CFG-KCP-010 | `KEYCLOAK_CLIENT_REDIRECT_URIS` | 빈 목록 | 아니오 | CSV redirect URI |
| CFG-KCP-011 | `KEYCLOAK_CLIENT_WEB_ORIGINS` | 빈 목록 | 아니오 | CSV web origin |
| CFG-KCP-012 | `KEYCLOAK_REALM_ROLES` | 빈 목록 | 아니오 | CSV realm role |
| CFG-KCP-013 | `KEYCLOAK_CLIENT_ROLES` | 빈 목록 | 아니오 | CSV client role |

관리자 인증은 client secret 방식 또는 username/password 방식 중 하나만 선택한다. provisioning을 사용하지 않으면 이 변수들을 제거한다.

## 4. Readiness와 startup 정책

### CFG-POL-001 — DMS health 이중 소비

`DOCMESH_HEALTHCHECK_ENABLED`는 하나의 변수를 두 계층이 소비한다.

| 계층 | 미지정 기본 | 효과 |
| --- | --- | --- |
| `fastapi-core AppConfig` | `false` | managed-resource startup health 선실행 |
| `dms.create_sdk_from_environment()` | 활성 | SDK factory 내부 startup health |

해석 차이를 피하기 위해 모든 배포에서 `true` 또는 `false`를 명시한다. 값과 무관하게 DMS runtime readiness check는 required로 등록된다.

### CFG-POL-002 — Readiness 판정

| 상태 | HTTP |
| --- | --- |
| DMS 및 required service 정상 | `200 status=ok` |
| optional service만 실패 | `200 status=degraded` |
| DMS 또는 required service 실패 | `503 status=error` |
| overall timeout | `503 status=error` |

DMS aggregate health와 Keycloak service-runtime health를 중복하거나 대체하지 않는다.

### CFG-POL-003 — CORS

- `CORS_CREDENTIALS=true`이면 explicit origin을 사용한다.
- production에서 wildcard origin과 credential 조합을 사용하지 않는다.
- Keycloak web origin/redirect URI와 application CORS origin을 함께 맞춘다.

## 5. Reverse proxy

Traefik이 `/dms` prefix로 외부 노출하는 예:

```env
ROOT_PATH=/dms
TOKEN_URL=/dms/token
CORS_ORIGINS=https://app.example.com
```

- 외부 document URL: `https://api.example.com/dms/documents`
- 내부 route: `/documents`
- 외부 token URL: `https://api.example.com/dms/token`
- 실제 application route: `/token`

현재 upload 성공 `Location`은 `/documents/{id}` 형식이며 `ROOT_PATH`를 포함하지 않는다. client는 base URL과 상대 경로를 조합할 때 이 제한을 고려한다.

## 6. Docker Compose 적용

[`docker-compose.yml`](../docker-compose.yml)은 다음 외부 준비를 요구한다.

- `.release/.env`
- external network `docmesh-infra_net`
- 해당 network에서 접근 가능한 Traefik, MinIO, Keycloak

`postgres` service의 환경변수는 `document` container에 자동 전달되지 않는다. `.release/.env`에 `POSTGRES_HOST=postgres`와 같은 DB/user/password를 별도로 주입해야 한다.

권장 secret 적용 예시:

```yaml
services:
  postgres:
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
```

현재 Compose의 고정 `postgres/postgres` credential은 production secret 정책에 적합하지 않다. 배포 시 secret manager나 CI/CD protected variable로 override해야 한다. `depends_on`은 PostgreSQL health 완료를 기다리지 않으므로 application startup health와 restart 정책으로 준비 지연을 처리해야 한다.

## 7. 범위 밖 또는 대안 설정

### 7.1 SQLite 개발 대안

제품 승인 배포는 PostgreSQL이지만 DMS SDK는 개발용 SQLite metadata store를 지원한다. MinIO는 여전히 필요하다.

| Config ID | 환경변수 | 기본값/필수 |
| --- | --- | --- |
| CFG-SQLITE-001 | `SQLITE_PATH` | SQLite 선택 시 필수 |
| CFG-SQLITE-002 | `SQLITE_READONLY` | `false` |
| CFG-SQLITE-003 | `SQLITE_ENABLE_WAL` | `false` |
| CFG-SQLITE-004 | `SQLITE_BUSY_TIMEOUT_MS` | `5000` |

사용 시 `POSTGRES_*`를 제거하고 다음을 명시한다.

```env
DMS_METADATA_BACKEND=sqlite
SQLITE_PATH=/data/docmesh.db
```

### 7.2 선택하지 않는 fastapi-core 서비스

`fastapi-core`는 `postgres`, `sqlite`, `minio`, `milvus`, `ollama`, `langfuse`, `nats`도 ServiceRuntime에서 지원하지만 이 제품 baseline에서 선택하는 서비스는 `keycloak`뿐이다.

- DMS용 PostgreSQL·MinIO는 이미 DMS factory가 소유하므로 `DOCMESH_SERVICES`에서 제외한다.
- Milvus, Ollama, Langfuse, NATS는 PRD MVP 범위 밖이다.
- 특히 NATS를 선택해도 문서 이벤트 publish/subscribe API가 생기지 않는다.
- 해당 서비스가 제품 범위에 추가되기 전에는 그 환경변수를 이 문서의 지원 배포 계약으로 간주하지 않는다.

### 7.3 테스트 전용 변수

`FASTAPI_CORE_TEST_SCOPE`, `FASTAPI_CORE_TEST_INVALID_TOKEN`은 upstream integration test 전용이며 production 설정이 아니다.

## 8. 시작 전 검증 체크리스트

1. `POSTGRES_DSN`이 없는가?
2. `DMS_METADATA_BACKEND=postgresql`과 `DMS_CONFIGURATION_STRICT=true`가 명시됐는가?
3. PostgreSQL 필수 개별 필드가 비어 있지 않은가?
4. MinIO endpoint/access/secret/bucket이 모두 있고 `MINIO_SECURE`가 실제 TLS와 맞는가?
5. `DOCMESH_SERVICES=keycloak`이고 `READINESS_REQUIRED_SERVICES`가 그 부분집합인가?
6. Keycloak URL/realm/client ID와 client 유형에 필요한 secret이 있는가?
7. `DOCMESH_HEALTHCHECK_ENABLED`를 명시했는가?
8. proxy prefix와 `ROOT_PATH`, `TOKEN_URL`이 일치하는가?
9. credential CORS에서 wildcard origin을 제거했는가?
10. secret이 source, Compose 고정값, log, API response에 없는가?
11. `/health/readiness`가 `200 status=ok`인가?

DMS 설정을 연결 없이 진단할 때는 upstream `dms.diagnose_environment(env)` 결과의 `missing_required_keys`, `unsupported_keys`, `warnings`를 사용한다. secret 값 자체를 출력하지 않는다.

## 9. 설정 추적성

| Config 범위 | 요구사항 | 소비 구현 | 검증 근거 |
| --- | --- | --- | --- |
| CFG-APP-001~018 | SRS-CFG-003~004, SEC-006, OPS-002~004 | `create_application` → `fastapi_core.create_app` | `test_application.py` + upstream AppConfig tests |
| CFG-COMMON-001~003 | SRS-CFG-001, STO-004 | fastapi-core/DMS runtime validation | upstream v0.5.0 configuration |
| CFG-DMS-001~003 | SRS-STO-001~005 | `dms.create_sdk_from_environment()` | `test_application.py:13-39,119-131` |
| CFG-PG-001~010 | SRS-STO-001~002, CFG-001~002 | DMS PostgreSQL factory | integration conftest/lifecycle |
| CFG-MINIO-001~008 | SRS-STO-003~006, CFG-001~002 | DMS MinIO factory | integration conftest/lifecycle |
| CFG-KC-001~014 | SRS-SEC-001~005, CFG-001~002 | fastapi-core ServiceRuntime/auth router | `test_application.py:58-67`, integration conftest |
| CFG-KCP-001~013 | 선택 기능 | docmesh-py-core Keycloak config | upstream configuration |
| CFG-POL-001~003 | SRS-STO-005, SEC-006, OPS-002~004 | managed resource/readiness/CORS | `test_application.py:83-116` |
| CFG-SQLITE-001~004 | 비운영 대안 | DMS SQLite factory | upstream DMS configuration |

## 10. 권위 근거

이 제품 계약은 다음 순서로 해석한다.

1. [SRS](srs.md)의 제품 요구사항
2. 제품 구현과 고정 dependency version
3. 저장소에 수집된 upstream 문서
   - [`fastapi-core` v0.5.0 Configuration](../wiki/raw/articles/fastapi-core-wiki-configuration-v0.5.0.md)
   - [`fastapi-core` v0.5.0 env example](../wiki/raw/articles/fastapi-core-env-example-v0.5.0.md)
   - [`dms-core` v0.5.0 Configuration](../wiki/raw/articles/dms-core-wiki-configuration-v0.5.0.md)
   - [`dms-core` v0.5.0 env example](../wiki/raw/articles/dms-core-env-example-v0.5.0.md)

upstream의 optional/default와 제품 필수성이 다르면 이 문서의 **필수성** 열을 따른다. 대표적인 차이는 `MINIO_BUCKET`과 `DOCMESH_HEALTHCHECK_ENABLED`다.
