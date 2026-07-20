# API 사용 예시

| 항목 | 내용 |
| --- | --- |
| 대상 | DocMesh Document Service MVP |
| API 계약 | [공개 API Reference](api.md) |
| 설정 | [설정 정의서](config.md) |
| 최종 코드 대조일 | 2026-07-20 |

## 1. 실행 전 준비

예시는 서비스가 `http://127.0.0.1:8000`에서 실행되고 있다고 가정한다. reverse proxy에서 `ROOT_PATH=/dms`를 사용하면 `BASE_URL`에 `/dms`를 포함한다.

```bash
export BASE_URL=http://127.0.0.1:8000
export USERNAME='<username>'
export PASSWORD='<password>'
```

실제 credential과 access token을 source code, 문서, shell history 또는 Git에 저장하지 않는다. 자동화에서는 secret manager가 제공한 환경변수나 파일 descriptor를 사용한다.

## 2. 인증 예시

### EX-AUTH-001 — Token 발급

- 계약: [API-AUTH-001](api.md#api-auth-001-token-발급)
- 요구사항: SRS-ARC-001, SRS-SEC-005

```bash
TOKEN_RESPONSE="$(curl --fail-with-body --silent --show-error \
  --request POST "${BASE_URL}/token" \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode "username=${USERNAME}" \
  --data-urlencode "password=${PASSWORD}")"

export ACCESS_TOKEN="$(TOKEN_RESPONSE="${TOKEN_RESPONSE}" python -c \
  'import json, os; print(json.loads(os.environ["TOKEN_RESPONSE"])["access_token"])')"
```

대표 응답:

```json
{
  "access_token": "<redacted>",
  "refresh_token": "<redacted-or-null>",
  "token_type": "bearer"
}
```

### EX-AUTH-002 — 현재 사용자

- 계약: [API-AUTH-002](api.md#api-auth-002-현재-사용자)
- 요구사항: SRS-SEC-002~003

```bash
curl --fail-with-body --silent --show-error \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  "${BASE_URL}/user"
```

`/user`는 공개 `roles`와 `scopes`를 확인하는 용도다. hard delete 권한 판정은 인증 객체의 realm role, 모든 client role, OAuth scope 중 `document:delete:hard`가 있는지 검사한다.

## 3. 문서 lifecycle 예시

### EX-DOC-001 — 문서 업로드

- 계약: [API-DOC-001](api.md#api-doc-001-문서-업로드)
- 요구사항: SRS-API-001~003, SRS-SEC-004

호출자가 ID를 지정하는 예시:

```bash
curl --fail-with-body --silent --show-error \
  --request POST "${BASE_URL}/documents" \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  --header 'X-Correlation-ID: upload-contract-2026-0001' \
  --form 'file=@./contract.pdf;type=application/pdf' \
  --form 'document_id=contract-2026-0001' \
  --form-string 'metadata={"category":"contract","department":"legal"}' \
  --form 'checksum=sha256:abc123' \
  --dump-header -
```

SDK가 ID를 생성하게 하려면 `document_id`를 생략한다.

```bash
curl --fail-with-body --silent --show-error \
  --request POST "${BASE_URL}/documents" \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  --form 'file=@./contract.pdf;type=application/pdf' \
  --form-string 'metadata={"category":"contract"}'
```

성공하면 `201 Created`, `Location: /documents/{document_id}`, `X-Correlation-ID`와 public metadata를 반환한다. `created_by`는 form 값이 아니라 인증 사용자의 `sub`다.

대표 응답:

```json
{
  "document_id": "contract-2026-0001",
  "original_filename": "contract.pdf",
  "content_type": "application/pdf",
  "file_size": 1024,
  "status": "available",
  "created_at": "2026-07-20T09:00:00Z",
  "updated_at": "2026-07-20T09:00:00Z",
  "deleted_at": null,
  "created_by": "user-123",
  "checksum": "sha256:abc123",
  "metadata": {
    "category": "contract",
    "department": "legal"
  }
}
```

> `storage_key`는 공개 응답에 포함되지 않는다. `metadata`는 JSON object 문자열이어야 하며 `[]`, scalar, 잘못된 JSON은 `400 VALIDATION_ERROR`다.

### EX-DOC-002 — 문서 목록

- 계약: [API-DOC-002](api.md#api-doc-002-문서-목록)
- 요구사항: SRS-API-004, SRS-DOM-004

기본 pagination:

```bash
curl --fail-with-body --silent --show-error \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  "${BASE_URL}/documents"
```

활성 문서의 두 번째 page:

```bash
curl --fail-with-body --silent --show-error \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  "${BASE_URL}/documents?offset=100&limit=100&status=available"
```

soft-deleted metadata 조회:

```bash
curl --fail-with-body --silent --show-error \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  "${BASE_URL}/documents?status=deleted"
```

응답은 `DocumentMetadataResponse` 배열이다. `limit=0`, `offset=-1`, 알 수 없는 `status`는 400이다.

### EX-DOC-003 — Metadata 조회

- 계약: [API-DOC-003](api.md#api-doc-003-metadata-조회)
- 요구사항: SRS-API-005, SRS-DOM-004

```bash
export DOCUMENT_ID=contract-2026-0001

curl --fail-with-body --silent --show-error \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  "${BASE_URL}/documents/${DOCUMENT_ID}"
```

존재하지 않거나 soft-deleted인 문서는 동일하게 `404 DOCUMENT_NOT_FOUND`다.

### EX-DOC-004 — 전체 콘텐츠 조회

- 계약: [API-DOC-004](api.md#api-doc-004-전체-콘텐츠-조회)
- 요구사항: SRS-API-006

작은 파일을 stdout 대신 파일로 저장한다.

```bash
curl --fail-with-body --silent --show-error \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  --output ./contract-inline.pdf \
  "${BASE_URL}/documents/${DOCUMENT_ID}/content"
```

이 API는 본문 전체를 애플리케이션 메모리에 적재한다. 큰 파일은 streaming download를 사용한다.

### EX-DOC-005 — Streaming download

- 계약: [API-DOC-005](api.md#api-doc-005-streaming-download)
- 요구사항: SRS-API-007~008, SRS-NFR-001

```bash
curl --fail-with-body --silent --show-error \
  --location \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  --output ./contract.pdf \
  "${BASE_URL}/documents/${DOCUMENT_ID}/download?chunk_size=65536"
```

header만 점검한다.

```bash
curl --fail-with-body --silent --show-error \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  --dump-header - \
  --output /dev/null \
  "${BASE_URL}/documents/${DOCUMENT_ID}/download"
```

`chunk_size`는 1 이상이다. `0`은 다음 형태의 400 응답을 만든다.

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request is invalid.",
    "correlation_id": "..."
  }
}
```

### EX-DOC-006 — Soft delete

- 계약: [API-DOC-006](api.md#api-doc-006-soft-delete)
- 요구사항: SRS-DOM-002, 004, SRS-API-009

```bash
curl --fail-with-body --silent --show-error \
  --request DELETE \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  "${BASE_URL}/documents/${DOCUMENT_ID}"
```

대표 응답:

```json
{
  "document_id": "contract-2026-0001",
  "deleted": true,
  "hard_deleted": false,
  "status": "deleted"
}
```

삭제 후 metadata/content/download는 404다. metadata 보존 여부는 `GET /documents?status=deleted`로 확인한다.

### EX-DOC-007 — Hard delete

- 계약: [API-DOC-007](api.md#api-doc-007-hard-delete)
- 요구사항: SRS-SEC-003, SRS-DOM-003, SRS-API-009

```bash
curl --fail-with-body --silent --show-error \
  --request DELETE \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  "${BASE_URL}/documents/${DOCUMENT_ID}?hard=true"
```

대표 응답:

```json
{
  "document_id": "contract-2026-0001",
  "deleted": true,
  "hard_deleted": true,
  "status": "deleted"
}
```

permission이 없으면 SDK 삭제 호출 전에 `403 FORBIDDEN`이다. hard delete는 되돌릴 수 없으며 복구 API는 없다.

## 4. 오류와 추적 예시

### EX-ERR-001 — Correlation ID로 오류 추적

- 계약: [API-COM-003](api.md#api-com-003-correlation-id), [API-SCHEMA-003](api.md#api-schema-003-errorenvelope)
- 요구사항: SRS-API-010, SRS-ERR-001~004

```bash
curl --silent --show-error \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  --header 'X-Correlation-ID: document-read-0001' \
  --dump-header - \
  "${BASE_URL}/documents/does-not-exist"
```

대표 응답:

```http
HTTP/1.1 404 Not Found
X-Correlation-ID: document-read-0001
Content-Type: application/json

{"error":{"code":"DOCUMENT_NOT_FOUND","message":"Document was not found.","correlation_id":"document-read-0001"}}
```

운영 log 검색에는 같은 correlation ID를 사용한다. response message 대신 내부 오류 원문이나 credential을 노출하지 않는다.

### EX-ERR-002 — 인증·권한 오류 확인

Token 없이 문서 API 호출:

```bash
curl --silent --show-error --dump-header - \
  "${BASE_URL}/documents"
```

hard-delete permission이 없는 token으로 호출:

```bash
curl --silent --show-error --dump-header - \
  --request DELETE \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  "${BASE_URL}/documents/${DOCUMENT_ID}?hard=true"
```

예상 code는 각각 `UNAUTHENTICATED`, `FORBIDDEN`이다.

## 5. 운영 API와 문서 예시

### EX-OPS-001 — Liveness와 readiness

- 계약: [API-OPS-001](api.md#api-ops-001-liveness), [API-OPS-002](api.md#api-ops-002-readiness)
- 요구사항: SRS-OPS-001~004

```bash
curl --fail-with-body --silent --show-error \
  "${BASE_URL}/health/liveness"

curl --fail-with-body --silent --show-error \
  "${BASE_URL}/health/readiness"
```

Kubernetes 스타일 probe 예시:

```yaml
livenessProbe:
  httpGet:
    path: /health/liveness
    port: 8000
readinessProbe:
  httpGet:
    path: /health/readiness
    port: 8000
```

`ROOT_PATH=/dms` 환경에서 proxy 외부 probe를 사용하면 `/dms/health/...`를 사용하고, container 내부 ASGI server에 직접 probe하면 `/health/...`를 사용한다.

### EX-DOCS-001 — OpenAPI와 API UI

- 계약: API-DOCS-001~004
- 요구사항: SRS-NFR-008

```bash
curl --fail --silent --show-error \
  --output ./openapi.json \
  "${BASE_URL}/openapi.json"
```

Browser:

- Swagger UI: `${BASE_URL}/docs`
- ReDoc: `${BASE_URL}/redoc`

현재 runtime validation은 400 custom envelope지만 생성 schema에 기본 422가 남을 수 있다. 실제 오류 계약은 [API Reference 오류 계약](api.md#8-오류-계약)을 우선한다.

## 6. Hosting 예시

### EX-HOST-001 — 기본 ASGI 앱 실행

- 계약: [API-HOST-002](api.md#api-host-002-asgi-app)
- 요구사항: SRS-ARC-001

```bash
uv run python -m fastapi run docmesh_doc/main.py \
  --host 0.0.0.0 \
  --port 8000
```

또는 설치된 package entrypoint를 지정한다.

```bash
uv run python -m fastapi run \
  --entrypoint docmesh_doc.main:app \
  --host 0.0.0.0 \
  --port 8000
```

### EX-HOST-002 — 앱 factory 조립

- 계약: [API-HOST-001](api.md#api-host-001-create_application)
- 요구사항: SRS-ARC-001~006

기본 제품 앱:

```python
from docmesh_doc.application import create_application

app = create_application()
```

인증 route를 host가 별도로 제공하는 조립:

```python
from docmesh_doc.application import create_application

app = create_application(include_auth_router=False)
```

테스트나 embedding host가 SDK를 명시적으로 제공할 수 있다. 이 경우에도 앱이 managed resource lifecycle과 close를 소유한다.

```python
import dms
from docmesh_doc.application import create_application

sdk = dms.create_sdk_from_environment()
app = create_application(sdk=sdk)
```

`AppConfig`를 직접 전달하면 process 환경보다 우선한다.

```python
from fastapi_core.config import AppConfig
from docmesh_doc.application import create_application

config = AppConfig(
    root_path="/dms",
    token_url="/dms/token",
    cors_origins=["https://app.example.com"],
    cors_credentials=True,
    enabled_services=["keycloak"],
    required_services=["keycloak"],
)
app = create_application(config=config)
```

## 7. End-to-end lifecycle 확인

다음 순서로 전체 공개 계약을 빠르게 확인할 수 있다.

1. [EX-OPS-001](#ex-ops-001-liveness와-readiness)로 dependency 준비 상태 확인
2. [EX-AUTH-001](#ex-auth-001-token-발급)로 token 발급
3. [EX-AUTH-002](#ex-auth-002-현재-사용자)로 subject/permission 확인
4. [EX-DOC-001](#ex-doc-001-문서-업로드)로 upload
5. [EX-DOC-003](#ex-doc-003-metadata-조회)으로 public metadata 확인
6. [EX-DOC-005](#ex-doc-005-streaming-download)로 content 비교
7. [EX-DOC-006](#ex-doc-006-soft-delete) 후 단건 404와 deleted 목록 확인
8. 권한이 있는 별도 문서로 [EX-DOC-007](#ex-doc-007-hard-delete) 확인

## 8. 예시 추적성

| 예시 ID | API ID | 요구사항 | 자동화 근거 |
| --- | --- | --- | --- |
| EX-AUTH-001~002 | API-AUTH-001~002 | SRS-ARC-001, SEC-002~005 | `test_application.py`, integration conftest |
| EX-DOC-001 | API-DOC-001 | SRS-API-001~003 | `test_upload_api.py`, integration lifecycle |
| EX-DOC-002 | API-DOC-002 | SRS-API-004 | `test_read_api.py:19-45` |
| EX-DOC-003 | API-DOC-003 | SRS-API-005 | `test_read_api.py:11-16,81-108` |
| EX-DOC-004 | API-DOC-004 | SRS-API-006 | `test_read_api.py:67-108` |
| EX-DOC-005 | API-DOC-005 | SRS-API-007~008 | `test_read_api.py:48-64`, integration lifecycle |
| EX-DOC-006~007 | API-DOC-006~007 | SRS-API-009, SEC-003 | `test_delete_api.py`, integration lifecycle |
| EX-ERR-001~002 | API-COM-002~003, API-SCHEMA-003 | SRS-API-010, ERR-001 | `test_error_api.py`, `test_delete_api.py` |
| EX-OPS-001 | API-OPS-001~002 | SRS-OPS-001~004 | `test_application.py:70-116` |
| EX-DOCS-001 | API-DOCS-001~004 | SRS-NFR-008 | 현재 직접 테스트 없음 |
| EX-HOST-001~002 | API-HOST-001~002 | SRS-ARC-001~006 | `test_application.py` |
