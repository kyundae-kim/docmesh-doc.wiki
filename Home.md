# DocMesh Document Service Wiki

## Current contract: v0.5.0

현재 repository checkout `dms-core-v0.9.0`의 `docmesh_doc` 공개 surface는 다음 세 문서에서 같은 ID로 추적된다.

- [[API-Reference-v0.5.0]] — HTTP route, FastAPI support route, public schema, 오류, Python hosting entrypoint와 `API → 근거 → 구현 → 테스트 → 예시` matrix
- [[Configuration-v0.5.0]] — environment/programmatic configuration, storage ownership, readiness와 `CFG-*` matrix
- [[Examples-v0.5.0]] — 모든 `API-*`에 대응하는 curl/Python/ASGI 실행 예시와 `EX-*` 역추적

현재 문서 기준은 `docmesh_doc/` source와 `uv run pytest -q` 결과다. 인증/OAuth2, Keycloak, NATS를 포함한 이전 v0.4.0 설명은 현재 checkout의 계약이 아니며 historical snapshot으로만 보존한다.

## HTTP surface

| Method | Path | 목적 |
| --- | --- | --- |
| `POST` | `/documents` | multipart document upload |
| `GET` | `/documents` | cursor/status document list |
| `GET` | `/documents/{document_id}` | public metadata |
| `GET` | `/documents/{document_id}/content` | inline streaming content |
| `GET` | `/documents/{document_id}/download` | attachment streaming download |
| `DELETE` | `/documents/{document_id}` | soft delete (`hard=false`) |
| `DELETE` | `/documents/{document_id}?hard=true` | hard delete |
| `GET` | `/health/liveness` | process liveness |
| `GET` | `/health/readiness` | host/storage readiness |
| `GET` | `/openapi.json` | OpenAPI schema |
| `GET` | `/docs` | Swagger UI |
| `GET` | `/docs/oauth2-redirect` | Swagger support route |
| `GET` | `/redoc` | ReDoc |

모든 응답에는 `X-Correlation-ID`가 포함된다. 현재 application은 bearer authentication을 조립하지 않으므로 인증이 필요하면 외부 gateway에서 적용한다.

## 빠른 시작

### 환경

```bash
export DMS_METADATA_BACKEND=sqlite
export SQLITE_PATH=./data/docmesh.sqlite3
export MINIO_ENDPOINT=localhost:9000
export MINIO_ACCESS_KEY='<access-key>'
export MINIO_SECRET_KEY='<secret-key>'
export MINIO_BUCKET=documents
export MINIO_SECURE=false
```

PostgreSQL을 사용할 때는 `Configuration-v0.5.0`의 individual `POSTGRES_*` field를 사용한다. `POSTGRES_DSN`은 지원하지 않는다.

### 실행

```bash
uv sync
uv run fastapi run --host 0.0.0.0 --port 8000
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
  ├─ correlation-ID and product error envelope
  ├─ document routes and streaming response cleanup
  └─ liveness/readiness and lifespan policy
```

`create_application(sdk=...)` 또는 `create_application(runtime=...)`으로 주입한 자원은 caller-owned다. 둘 다 생략하면 application이 `DmsSettings`로 runtime을 만들고 자신의 lifespan에서 engine을 dispose한다.

## Historical snapshots

다음 페이지는 현재 계약으로 사용하지 않는 이전 release 기록이다.

- [[API-Reference-v0.4.0]]
- [[Configuration-v0.3.0]]
- [[Examples-v0.4.0]]
- `API-Reference-v0.2.0.md`, `API-Reference-v0.3.0.md`
- `Examples-v0.2.0.md`, `Examples-v0.3.0.md`

## Verification

repository root에서 실행한다.

```bash
uv run pytest -q
```

현재 baseline은 `21 passed`이며 Starlette/httpx 호환성 deprecation warning 1건이 남는다.
