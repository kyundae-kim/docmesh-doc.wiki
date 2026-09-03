# DocMesh Document Service Wiki

## Current contract: v0.7.0

현재 repository checkout `dms-core-v0.11.0`의 `docmesh_doc` 공개 surface는 다음 세 문서에서 같은 `API-*`, `EX-*`, `CFG-*` ID로 양방향 추적된다.

- [[API-Reference-v0.7.0]] — 30개 product/health HTTP operation, 4개 FastAPI support route, 5개 Python hosting API, public schema/error와 `API → 근거 → 구현 → 테스트 → 예시 → 설정` matrix
- [[Configuration-v0.7.0]] — environment/programmatic configuration, fixed application partition, storage ownership, readiness/lifecycle와 `CFG-*` reverse matrix
- [[Examples-v0.7.0]] — 모든 공개 API에 대응하는 curl/Python/ASGI 실행 예시와 `EX-*` 역추적

페이지 version은 이 repository의 project version `0.7.0`이다. upstream `dms-core` dependency version `0.11.0`과는 별도다. 생성된 OpenAPI `info.version`도 `0.7.0`이다.

기준 implementation commit: `14cef6e25943ed5ab9f7f0c56b5948c130b69c7e`

## HTTP surface 요약

| 영역 | surface | API IDs |
| --- | --- | --- |
| Document/upload | `/documents`, `/documents/bytes`, `/documents/file`, `/documents/page`, `/documents/iterator` | `API-DOC-001`–`API-DOC-006` |
| Metadata/content | `/{document_id}`, `/content`, `/content/eager`, `/content/async`, `/chunks`, `/copy`, `/download` | `API-DOC-007`–`API-DOC-009`, `API-DOC-011`–`API-DOC-014` |
| Delete | `DELETE /documents/{document_id}`, `/soft`, `/hard` | `API-DOC-010`, `API-DOC-015`, `API-DOC-016` |
| Upload operation | `GET /upload-operations/{idempotency_key}` | `API-UPLOAD-001` |
| Management | `/management/documents/*`, `/management/recovery-candidates*`, `/management/reconciliations*`, `/management/data*` | `API-MGMT-001`–`API-MGMT-011` |
| Operations | `/health/liveness`, `/health/readiness` | `API-OPS-001`, `API-OPS-002` |
| FastAPI support | `/openapi.json`, `/docs`, `/docs/oauth2-redirect`, `/redoc` | `API-SYS-001`–`API-SYS-004` |

전체 path, request/response, status/error, source/test/example/config mapping은 [[API-Reference-v0.7.0]]을 기준으로 한다.

> 현재 application은 bearer authentication/OAuth2/Keycloak middleware를 조립하지 않는다. 모든 DMS 작업은 `DMS_APPLICATION_USER_ID`에서 만든 하나의 personal partition과 `admin` access context를 사용한다. request identity header는 이를 덮어쓰지 않는다. management, reset, hard-delete route는 외부 gateway/host authorization 뒤에 배치해야 한다.

## 빠른 시작

### 환경

SQLite metadata + MinIO local alternative:

```bash
export DMS_METADATA_BACKEND=sqlite
export SQLITE_PATH=./data/docmesh.sqlite3
export MINIO_ENDPOINT=localhost:9000
export MINIO_ACCESS_KEY='<access-key>'
export MINIO_SECRET_KEY='<secret-key>'
export MINIO_BUCKET=documents
export MINIO_SECURE=false
export DMS_APPLICATION_USER_ID=docmesh-local
```

PostgreSQL을 사용할 때는 [[Configuration-v0.7.0]]의 individual `POSTGRES_*` fields를 사용한다. `POSTGRES_DSN`은 지원하지 않는다. `.env.example`은 자동으로 읽히지 않는다.

### 실행

```bash
uv run --frozen fastapi run --host 0.0.0.0 --port 8000
```

명시적 ASGI entrypoint는 `docmesh_doc.main:app`이다. Docker Compose local alternative는 SQLite `:memory:`와 healthcheck가 있는 MinIO를 사용한다.

```bash
docker compose up -d
```

### 확인

```bash
curl --fail http://127.0.0.1:8000/health/liveness
curl --fail http://127.0.0.1:8000/health/readiness
curl --fail http://127.0.0.1:8000/openapi.json -o /tmp/docmesh-openapi-v070.json
```

## 소유권 경계

```text
Host application
  ├─ DmsSettings / process environment
  ├─ SQLAlchemy Engine
  ├─ MinIO client + bucket
  └─ DmsRuntime / dms-core SDK injection
          │
          ▼
DocMesh FastAPI application
  ├─ fixed personal partition + AccessContext
  ├─ request validation and public schemas
  ├─ correlation-ID and product error envelope
  ├─ document/management routes and stream cleanup
  └─ liveness/readiness and lifespan policy
```

`create_application(sdk=...)` 또는 `create_application(runtime=...)`으로 주입한 자원은 caller-owned다. 둘 다 생략하면 application이 `DmsSettings`로 runtime을 만들고 자신의 lifespan에서 application-owned engine을 dispose한다.

## Release changes from v0.6.0

- project/application/OpenAPI version을 `0.7.0`으로 정렬했다.
- `dms-core` `0.11.0`의 partition-required facade로 migration했다.
- `DmsOperationContext`/scoped facade와 request-derived identity header contract를 제거했다.
- public metadata에 `partition`을 추가하고 `user_id`를 제거했다.
- configured personal partition 전용 reset/data-load route를 추가했다.
- Docker multi-stage/non-root/healthcheck 및 pre-built/dev Compose 구성을 갱신했다.

## Historical snapshots

아래 페이지는 현재 계약으로 사용하지 않는 이전 release 기록이다. 삭제하지 않고 historical snapshot으로 보존한다.

- [[API-Reference-v0.6.0]] · [[Configuration-v0.6.0]] · [[Examples-v0.6.0]]
- [[API-Reference-v0.5.0]] · [[Configuration-v0.5.0]] · [[Examples-v0.5.0]]
- [[API-Reference-v0.4.0]] · [[Examples-v0.4.0]]
- `API-Reference-v0.2.0.md` · `API-Reference-v0.3.0.md`
- `Examples-v0.2.0.md` · `Examples-v0.3.0.md`

## Verification

repository root에서 실행한다.

```bash
uv run --frozen pytest -q
```

현재 v0.7.0 baseline은 `48 passed, 1 warning`이다. warning은 Starlette/httpx TestClient deprecation이며 기능 실패가 아니다. OpenAPI path와 support-route probe, 모든 API/example ID coverage는 `API-Reference-v0.7.0`과 `Examples-v0.7.0`에 명시했다.
