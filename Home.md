# DocMesh Document Service Wiki

## Current contract: v0.6.0

현재 repository checkout `dms-core-v0.10.0`의 `docmesh_doc` 공개 surface는 다음 세 문서에서 같은 `API-*`, `EX-*`, `CFG-*` ID로 양방향 추적된다.

- [[API-Reference-v0.6.0]] — 26개 DMS HTTP operation, health/docs support route, Python hosting API, public schema/error와 `API → 근거 → 구현 → 테스트 → 예시 → 설정` matrix
- [[Configuration-v0.6.0]] — environment/programmatic configuration, storage ownership, trusted context, readiness/lifecycle와 `CFG-*` reverse matrix
- [[Examples-v0.6.0]] — 모든 공개 API에 대응하는 curl/Python/ASGI 실행 예시와 `EX-*` 역추적

페이지 버전은 `pyproject.toml`의 project version `0.6.0`이다. 현재 runtime FastAPI/OpenAPI `info.version`은 `0.5.0`이므로 두 버전의 차이를 API 문서에 명시했다.

## HTTP surface 요약

| 영역 | 표면 |
| --- | --- |
| Document | `/documents`, `/documents/bytes`, `/documents/file`, `/documents/page`, `/documents/iterator` |
| Content | `/{document_id}`, `/content`, `/content/eager`, `/content/async`, `/chunks`, `/copy`, `/download` |
| Delete | `DELETE /documents/{document_id}`, `/soft`, `/hard` |
| Upload operation | `GET /upload-operations/{idempotency_key}` |
| Management | `/management/documents/*`, `/management/recovery-candidates*`, `/management/reconciliations*`, `/management/data*` |
| Operations | `/health/liveness`, `/health/readiness` |
| FastAPI support | `/openapi.json`, `/docs`, `/docs/oauth2-redirect`, `/redoc` |

전체 path, request/response, status/error, source/test/example/config mapping은 [[API-Reference-v0.6.0]]을 기준으로 한다.

> 현재 application은 bearer authentication/OAuth2/Keycloak middleware를 조립하지 않는다. 특히 management와 hard-delete route는 외부 gateway/host authorization 뒤에 배치해야 한다.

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
```

PostgreSQL을 사용할 때는 [[Configuration-v0.6.0]]의 individual `POSTGRES_*` fields를 사용한다. `POSTGRES_DSN`은 지원하지 않는다.

### 실행

```bash
uv run --frozen fastapi run --host 0.0.0.0 --port 8000
```

명시적 ASGI entrypoint는 `docmesh_doc.main:app`이다.

### 확인

```bash
curl --fail http://127.0.0.1:8000/health/liveness
curl --fail http://127.0.0.1:8000/health/readiness
curl --fail http://127.0.0.1:8000/openapi.json -o /tmp/docmesh-openapi.json
```

## 소유권 경계

```text
Host application
  ├─ SQLAlchemy Engine
  ├─ MinIO client + bucket
  └─ DmsRuntime / DMS SDK injection
          │
          ▼
DocMesh FastAPI application
  ├─ request validation and public schemas
  ├─ trusted operation-context conversion
  ├─ correlation-ID and product error envelope
  ├─ document/management routes and stream cleanup
  └─ liveness/readiness and lifespan policy
```

`create_application(sdk=...)` 또는 `create_application(runtime=...)`으로 주입한 자원은 caller-owned다. 둘 다 생략하면 application이 `DmsSettings`로 runtime을 만들고 자신의 lifespan에서 engine을 dispose한다.

## Historical snapshots

다음 페이지는 현재 계약으로 사용하지 않는 이전 release 기록이다. 삭제하지 않고 historical snapshot으로 보존한다.

- [[API-Reference-v0.5.0]]
- [[Configuration-v0.5.0]]
- [[Examples-v0.5.0]]
- [[API-Reference-v0.4.0]]
- `API-Reference-v0.2.0.md`, `API-Reference-v0.3.0.md`
- `Examples-v0.2.0.md`, `Examples-v0.3.0.md`

## Verification

repository root에서 실행한다.

```bash
uv run --frozen pytest -q
```

현재 baseline은 `43 passed, 1 warning`이며 Starlette/httpx TestClient deprecation warning 1건이 남는다. 전체 route/OpenAPI inventory와 docs support route probe는 `API-Reference-v0.6.0`에 기록되어 있다.
