# 공개 API Reference v0.4.0

DocMesh Document Service v0.4.0의 외부 호환성 경계를 정의한다. 이 문서는 현재 애플리케이션 소스(`docmesh_doc/`), 생성된 OpenAPI, 단위/API 테스트와 통합 fixture를 함께 대조해 작성했다. 실행 가능한 호출은 [[Examples-v0.4.0]]에서 확인한다.

> 대조 기준일: 2026-08-04
>
> 기본 공개 앱: `docmesh_doc.main:app` (`create_application(include_auth_router=True)`)

## 1. 추적성 범위와 ID 규칙

이 문서의 `API-*` ID는 외부에서 호출하거나 import할 수 있는 계약이다. 같은 method/path라도 정책이 다르면 별도 ID를 부여한다. 따라서 `DELETE /documents/{document_id}`의 soft delete와 hard delete는 서로 다른 API ID를 가진다.

- `API-AUTH-*`: 인증 및 사용자 API
- `API-DOC-*`: 문서 lifecycle API
- `API-OPS-*`: health/readiness API
- `API-SYS-*`: OpenAPI 및 API UI 지원 endpoint
- `API-HOST-*`: Python factory와 ASGI hosting entrypoint
- `SCHEMA-*`: 독립 호출 대상은 아니지만 공개 request/response schema인 payload 계약

각 API는 다음 경로로 추적한다.

```text
API ID -> PRD/SRS 요구사항 -> 구현 symbol -> 테스트 근거 -> Examples ID
```

이 문서의 마지막 행렬은 축약 범위를 사용하지 않고 모든 API ID를 한 행씩 열거한다. 테스트가 없는 지원 endpoint와 hosting 경계는 `gap`으로 명시한다.

## 2. 공개 표면 요약

아래 표는 기본 앱(`include_auth_router=True`)에서 외부에 도달 가능한 전체 계약이다. `ROOT_PATH=/dms`이면 외부 URL의 앞에 `/dms`가 붙고, backend route의 의미는 바뀌지 않는다.

| API ID | Method / symbol | 공개 경로 또는 import | 인증 | 성공 |
| --- | --- | --- | --- | --- |
| `API-AUTH-001` | `POST` | `/token` | 없음 | `200` |
| `API-AUTH-002` | `GET` | `/user` | Bearer | `200` |
| `API-DOC-001` | `POST` | `/documents` | Bearer | `201` |
| `API-DOC-002` | `GET` | `/documents` | Bearer | `200` |
| `API-DOC-003` | `GET` | `/documents/{document_id}` | Bearer | `200` |
| `API-DOC-004` | `GET` | `/documents/{document_id}/content` | Bearer | `200` |
| `API-DOC-005` | `GET` | `/documents/{document_id}/download` | Bearer | `200` |
| `API-DOC-006` | `DELETE` | `/documents/{document_id}` (`hard=false`) | Bearer | `200` |
| `API-DOC-007` | `DELETE` | `/documents/{document_id}` (`hard=true`) | Bearer + `document:delete:hard` | `200` |
| `API-OPS-001` | `GET` | `/health/liveness` | 없음 | `200` |
| `API-OPS-002` | `GET` | `/health/readiness` | 없음 | `200` 또는 `503` |
| `API-SYS-001` | `GET` | `/openapi.json` | 없음 | `200` |
| `API-SYS-002` | `GET` | `/docs` | 없음 | `200` |
| `API-SYS-003` | `GET` | `/docs/oauth2-redirect` | 없음 | `200` |
| `API-SYS-004` | `GET` | `/redoc` | 없음 | `200` |
| `API-HOST-001` | Python | `docmesh_doc.application:create_application` | 해당 없음 | `FastAPI` |
| `API-HOST-002` | ASGI | `docmesh_doc.main:app` | 해당 없음 | ASGI app |

문서 및 `/user`는 OAuth2 bearer 인증을 요구한다. `/token`, health, OpenAPI/UI endpoint는 인증 없이 접근한다. FastAPI가 documentation route에 자동으로 추가하는 `HEAD`는 같은 `API-SYS-*` GET 지원 계약의 transport 변형이며 별도 business API ID로 세지 않는다.

`create_application(include_auth_router=False)`를 명시하면 `API-AUTH-001`과 `API-AUTH-002`는 해당 embedding/test 앱에서 조립되지 않는다. 이 문서와 기본 ASGI entrypoint의 inventory는 제품 기본값인 `True`를 기준으로 한다.

## 3. 공통 HTTP 계약

### 3.1 URL과 content type

- 기본 origin 예시: `http://127.0.0.1:8000`
- reverse proxy 외부 prefix는 `ROOT_PATH`로 설정한다. 예를 들어 `ROOT_PATH=/dms`이면 consumer는 `https://service.example.invalid/dms/documents`를 호출한다.
- JSON response는 UTF-8이다.
- 업로드는 `multipart/form-data`다.
- token 발급은 `application/x-www-form-urlencoded`다.
- 문서 본문 response는 저장된 `content_type`을 사용하고, body 전체를 메모리에 적재하지 않는 streaming 경로를 사용한다.

### 3.2 인증과 권한

- document API와 `GET /user`에는 `Authorization: Bearer <access-token>`이 필요하다.
- hard delete는 realm role, client role 또는 OAuth scope의 합집합에 `document:delete:hard`가 있어야 한다.
- 인증 실패는 `401`과 `WWW-Authenticate: Bearer`를 사용한다.
- 인증은 되었지만 hard-delete permission이 없으면 `403`이며 SDK delete는 호출하지 않는다.
- 업로드의 `created_by`는 request field가 아니라 인증 사용자의 `sub`에서 server-side로 설정된다.

### 3.3 Correlation ID

`X-Correlation-ID`가 유효하면 response header와 오류 envelope의 `correlation_id`에 같은 값을 사용한다. 헤더가 없거나 허용 형식이 아니면 framework가 새 값을 생성한다. 모든 응답에는 `X-Correlation-ID`가 포함된다.

```http
X-Correlation-ID: 550e8400-e29b-41d4-a716-446655440000
```

### 3.4 공통 오류 envelope

```json
{
  "error": {
    "code": "DOCUMENT_NOT_FOUND",
    "message": "Document was not found.",
    "correlation_id": "550e8400-e29b-41d4-a716-446655440000"
  }
}
```

`message`에는 credential, DSN, object storage key, 문서 본문, 내부 stack trace를 포함하지 않는다.

## 4. 인증 API

### `API-AUTH-001` — Token 발급

**Request**

```http
POST /token
Content-Type: application/x-www-form-urlencoded
```

| Field | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `username` | string | 예 | 인증 provider 사용자명 |
| `password` | string | 예 | 인증 provider 비밀번호 |
| `scope` | string | 아니오 | 공백으로 구분한 OAuth scope; 기본값은 빈 문자열 |
| `grant_type` | string | 아니오 | 제공할 경우 `password`만 허용 |
| `client_id` | string | 아니오 | OAuth2 form 호환을 위해 parse하지만 provider 호출에는 전달하지 않음 |
| `client_secret` | string | 아니오 | OAuth2 form 호환을 위해 parse하지만 provider 호출에는 전달하지 않음 |

**성공 response — `200 OK`**

```json
{
  "access_token": "<access-token>",
  "refresh_token": "<refresh-token-or-null>",
  "token_type": "bearer"
}
```

`refresh_token`은 provider가 반환하지 않으면 `null`일 수 있다. form validation은 runtime에서 `400 VALIDATION_ERROR`로 rendering된다. 인증 실패는 `401`, 인증 service 구성 오류는 `500`, 일시적인 provider 오류는 `503`, 그 밖의 provider 오류는 `502`이며 모두 제품 오류 envelope과 `WWW-Authenticate: Bearer`를 사용한다. 생성 OpenAPI에는 framework 기본 `422` validation response가 남아 있는 차이가 있으므로 [OpenAPI 차이](#10-생성-openapi와-runtime-검증)를 확인한다.

구현 owner는 `fastapi-core`의 auth router이며 제품 factory가 `include_auth_router=True`로 포함한다.

### `API-AUTH-002` — 현재 사용자

**Request**

```http
GET /user
Authorization: Bearer <access-token>
```

**성공 response — `200 OK` (`UserInfo`)**

```json
{
  "sub": "user-id",
  "username": "alice",
  "email": "alice@example.invalid",
  "name": "Alice",
  "roles": ["document:delete:hard"],
  "scopes": ["openid"]
}
```

`sub`와 `username`은 required다. `email`과 `name`은 provider claim이 없으면 `null`일 수 있고, `roles`와 `scopes`는 인증 claim에서 계산된다. 인증 실패는 `401 UNAUTHENTICATED`다.

## 5. 문서 lifecycle API

### `API-DOC-001` — 문서 업로드

**Request**

```http
POST /documents
Authorization: Bearer <access-token>
Content-Type: multipart/form-data
```

| Field | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `file` | file | 예 | 본문이 비어 있지 않아야 하며 trim 후 filename과 content type이 필요 |
| `document_id` | string | 아니오 | 생략 또는 빈 문자열이면 DMS SDK가 ID를 생성 |
| `metadata` | JSON object text | 아니오 | 기본값 `{}`; object가 아닌 배열/scalar/`null`은 거부 |

v0.7 stream request에는 client-supplied `checksum` multipart field가 없다. checksum은 DMS가 stream 본문에서 파생해 metadata에 기록한다. `created_by`를 form으로 보내지 않으며 인증된 subject가 사용된다.

**성공 response — `201 Created`**

- `Location: <root-path>/documents/{document_id}`
- body: `DocumentMetadataResponse`
- response에는 내부 `storage_key`가 없다.

주요 오류는 `400 VALIDATION_ERROR`, `409 DOCUMENT_ALREADY_EXISTS`, `413 DOCUMENT_TOO_LARGE`, `503 OBJECT_STORAGE_ERROR`, `503 METADATA_STORE_ERROR`다.

### `API-DOC-002` — 문서 목록

`GET /documents`는 cursor page를 반환한다.

| Query | 타입 | 기본값 | 규칙 |
| --- | --- | --- | --- |
| `cursor` | string 또는 생략 | 없음 | opaque cursor; 첫 page에서는 생략 |
| `limit` | integer | `100` | `1` 이상 `1000` 이하 |
| `status` | enum 또는 생략 | 없음 | `uploaded`, `available`, `deleting`, `deleted`, `failed` |

**성공 response — `200 OK`**

```json
{
  "items": [],
  "next_cursor": "<opaque-next-cursor-or-null>",
  "has_more": false
}
```

후속 요청은 이전 `next_cursor`를 해석하지 말고 opaque 값 그대로 전달한다. 동일한 `limit`과 `status`를 유지해야 한다. status를 생략하면 SDK 정책에 따라 `deleting`과 `deleted`가 숨겨질 수 있으며, 명시적인 `status=deleted` 목록은 단건 not-found 정책과 다르다.

`limit` 범위 밖 또는 알 수 없는 `status`는 SDK 호출 전에 `400 VALIDATION_ERROR`다.

### `API-DOC-003` — Metadata 조회

```http
GET /documents/{document_id}
Authorization: Bearer <access-token>
```

읽을 수 있는 문서의 `DocumentMetadataResponse`를 반환한다. 존재하지 않거나 soft-deleted 문서는 모두 `404 DOCUMENT_NOT_FOUND`로 처리한다. route는 SDK의 readability 판정에 위임하며 삭제 판정을 위해 중복 metadata 조회를 하지 않는다.

### `API-DOC-004` — Inline 콘텐츠

```http
GET /documents/{document_id}/content
Authorization: Bearer <access-token>
```

응답은 SDK `DocumentContentStream`을 `ManagedStreamingResponse`에 연결한다.

- status: `200 OK`
- `Content-Type`: 저장된 content type
- `Content-Length`: 저장된 byte 크기
- `Content-Disposition`: RFC 5987 UTF-8 filename을 포함한 `inline`
- 공개 `chunk_size` query 없음; SDK 기본값 사용
- 정상 완료, producer 오류, client disconnect 모두에서 stream resource를 닫음

### `API-DOC-005` — Attachment streaming download

```http
GET /documents/{document_id}/download?chunk_size=65536
Authorization: Bearer <access-token>
```

`API-DOC-004`와 같은 stream/close 계약을 사용하되 다음이 다르다.

- `Content-Disposition`: RFC 5987 UTF-8 filename을 포함한 `attachment`
- `chunk_size` 기본값: `65536` bytes (64 KiB)
- 허용 범위: `1` ~ `8388608` bytes (8 MiB)
- 범위를 벗어난 값은 SDK 호출 전에 `400 VALIDATION_ERROR`

### `API-DOC-006` — Soft delete

```http
DELETE /documents/{document_id}
Authorization: Bearer <access-token>
```

`hard` query를 생략하거나 `false`로 두면 `sdk.soft_delete_document(document_id)`를 호출한다. object 본문은 삭제하고 metadata는 `deleted` 상태와 `deleted_at`으로 보존한다.

**성공 response — `200 OK`**

```json
{
  "document_id": "contract-2026-0001",
  "deleted": true,
  "hard_deleted": false,
  "status": "deleted"
}
```

삭제 후 metadata/content/download 단건 API는 `404 DOCUMENT_NOT_FOUND`다. 명시적 `GET /documents?status=deleted` 목록은 보존된 metadata를 확인하는 별도 흐름이다.

### `API-DOC-007` — Hard delete

```http
DELETE /documents/{document_id}?hard=true
Authorization: Bearer <access-token>
```

`document:delete:hard` permission이 필요하다. 권한 검사는 SDK 호출 전에 수행하며, 성공하면 object와 metadata를 제거한다.

**성공 response — `200 OK`**

```json
{
  "document_id": "contract-2026-0001",
  "deleted": true,
  "hard_deleted": true,
  "status": "deleted"
}
```

permission이 없으면 `403 FORBIDDEN`이고 SDK delete는 실행되지 않는다.

## 6. 운영 및 문서 지원 API

### `API-OPS-001` — Liveness

```http
GET /health/liveness
```

정상 process는 `200 OK`와 `status=ok`를 반환한다. 저장소 접근성은 liveness가 아니라 readiness에서 판단한다.

```json
{
  "status": "ok",
  "details": null
}
```

### `API-OPS-002` — Readiness

```http
GET /health/readiness
```

DMS SDK의 aggregate health가 required managed resource check로 연결된다.

| 조건 | Status | `status` |
| --- | ---: | --- |
| 모든 required check 정상 | `200` | `ok` |
| optional check만 실패 | `200` | `degraded` |
| DMS 등 required check 실패 또는 overall timeout | `503` | `error` |

정상 response의 예시는 다음과 같다.

```json
{
  "status": "ok",
  "details": {
    "dms": {
      "ok": true,
      "latency_ms": 1,
      "error": null,
      "required": true,
      "enabled": true
    }
  }
}
```

오류 문자열은 framework redaction 정책에 따라 내부 endpoint와 secret을 숨긴다.

### Documentation support endpoints

| API ID | Endpoint | 설명 |
| --- | --- | --- |
| `API-SYS-001` | `GET /openapi.json` | OpenAPI 3 schema JSON |
| `API-SYS-002` | `GET /docs` | Swagger UI HTML |
| `API-SYS-003` | `GET /docs/oauth2-redirect` | Swagger UI OAuth callback HTML |
| `API-SYS-004` | `GET /redoc` | ReDoc HTML |

이 endpoint들은 FastAPI가 `create_app` assembly에서 제공한다. OpenAPI schema의 `paths`에는 자기 자신의 schema/UI route가 포함되지 않으므로 생성된 path만 읽어 전체 public surface라고 판단하면 안 된다. 외부 공개 여부는 reverse proxy 정책으로 통제한다.

## 7. 공개 schema

아래 schema는 route response 또는 framework route가 외부에 반환하는 payload다. `storage_key`, credential, DSN과 같은 내부 field는 공개 schema에 없다.

### `SCHEMA-DOC-001` — `DocumentMetadataResponse`

| Field | 타입 | Required | 설명 |
| --- | --- | --- | --- |
| `document_id` | string | 예 | 공개 document ID |
| `original_filename` | string | 예 | 원본 filename |
| `content_type` | string | 예 | 저장된 media type |
| `file_size` | integer | 예 | byte 크기 |
| `status` | `DocumentStatus` | 예 | `uploaded`, `available`, `deleting`, `deleted`, `failed` |
| `created_at` | date-time | 예 | 생성 시각 |
| `updated_at` | date-time | 예 | 갱신 시각 |
| `deleted_at` | date-time 또는 null | 예 | 삭제 시각; null이어도 key는 존재 |
| `created_by` | string 또는 null | 예 | 인증 subject; null이어도 key는 존재 |
| `checksum` | string 또는 null | 예 | DMS가 stream에서 파생한 checksum; null이어도 key는 존재 |
| `metadata` | object | 예 | 사용자 정의 metadata; SDK `extra_metadata`의 HTTP 이름 |

### `SCHEMA-DOC-002` — `DocumentPageResponse`

- `items`: `DocumentMetadataResponse[]`
- `next_cursor`: `string | null`
- `has_more`: boolean

세 key 모두 response에 존재한다.

### `SCHEMA-DOC-003` — `DeleteDocumentResponse`

- `document_id`: string
- `deleted`: boolean
- `hard_deleted`: boolean
- `status`: `DocumentStatus`

네 key 모두 response에 존재한다.

### `SCHEMA-ERR-001` — `ErrorResponse`

```json
{
  "error": {
    "code": "DOCUMENT_NOT_FOUND",
    "message": "Document was not found.",
    "correlation_id": "<correlation-id>"
  }
}
```

### `SCHEMA-AUTH-001` — `TokenResponse`

`access_token`은 required string이고, `refresh_token`은 string 또는 null, `token_type` 기본값은 `bearer`다.

### `SCHEMA-AUTH-002` — `UserInfo`

`sub`, `username`은 required string이다. `email`, `name`은 nullable string이며 `roles`, `scopes`는 string array다.

### `SCHEMA-OPS-001` — `HealthResponse`

`status`는 `ok`, `degraded`, `error` 중 하나이고 `details`는 service별 `HealthServiceDetail` map 또는 null이다. service detail의 `ok`는 required boolean이며 `latency_ms`와 `error`는 nullable이다.

## 8. 오류 매핑

제품 renderer는 모든 오류를 `ErrorResponse`로 변환한다. 아래는 현재 application mapper와 framework status fallback을 합친 공개 오류 분류다.

| 원인/상황 | HTTP | code | 도달성 |
| --- | ---: | --- | --- |
| form, query, multipart validation | `400` | `VALIDATION_ERROR` | 도달 가능 |
| bearer token 없음/무효 | `401` | `UNAUTHENTICATED` | 도달 가능 |
| hard-delete permission 부족 | `403` | `FORBIDDEN` | 도달 가능 |
| 문서 없음 또는 soft-deleted 문서 | `404` | `DOCUMENT_NOT_FOUND` | 도달 가능 |
| unknown route | `404` | `NOT_FOUND` | 도달 가능 |
| 중복 문서 | `409` | `DOCUMENT_ALREADY_EXISTS` | 도달 가능 |
| idempotency 충돌 | `409` | `IDEMPOTENCY_CONFLICT` | mapper 등록; 현재 HTTP form에 idempotency key 미노출 |
| payload 제한 초과 | `413` | `DOCUMENT_TOO_LARGE` | 도달 가능 |
| idempotency operation 진행 중 | `425` | `IDEMPOTENCY_IN_PROGRESS` | mapper 등록; 현재 HTTP operation route 미노출 |
| DMS configuration 오류 | `503` | `SERVICE_CONFIGURATION_ERROR` | startup/runtime |
| required health 실패 | `503` | `DEPENDENCY_UNAVAILABLE` | readiness/runtime |
| object store 오류 | `503` | `OBJECT_STORAGE_ERROR` | 도달 가능 |
| metadata store 오류 | `503` | `METADATA_STORE_ERROR` | 도달 가능 |
| document consistency 오류 | `500` | `DOCUMENT_CONSISTENCY_ERROR` | mapper 도달 가능; failure-injection test gap |
| 그 밖의 DMS 오류 | `500` | `INTERNAL_ERROR` | fallback |
| 인증 provider 구성 오류 | `500` | status fallback `INTERNAL_ERROR` | auth router |
| 인증 provider 일시 오류 | `503` | `DEPENDENCY_UNAVAILABLE` | auth router |
| 인증 provider 기타 오류 | `502` | `HTTP_ERROR` | auth router |
| upload operation 없음 | `404` | `UPLOAD_OPERATION_NOT_FOUND` | mapper 등록; operation route 미노출 |

`WWW-Authenticate: Bearer`가 필요한 auth provider 오류와 `401` 응답에 유지된다. 내부 예외의 원문은 response로 전달하지 않는다.

## 9. Hosting API

### `API-HOST-001` — Application factory

```python
from docmesh_doc.application import create_application

app = create_application()
```

현재 signature는 다음과 같다.

```text
create_application(
    sdk: dms.DefaultDocumentManagementSDK | None = None,
    *,
    config: fastapi_core.config.AppConfig | None = None,
    include_auth_router: bool = True,
    auth_provider: Any | None = None,
) -> fastapi.FastAPI
```

| Parameter | 의미 |
| --- | --- |
| `sdk` | 생략하면 `docmesh_doc.dms_factory.create_dms_sdk()`가 host-owned 설정과 client를 조립한다. 전달한 SDK도 managed resource lifecycle에 포함되어 shutdown 시 close된다. |
| `config` | `fastapi-core` `AppConfig`를 주입한다. 생략 시 application config boundary가 process environment를 사용한다. |
| `include_auth_router` | 기본값 `True`; `False`이면 `/token`, `/user`를 조립하지 않는다. |
| `auth_provider` | auth runtime을 명시적으로 교체하는 test/embedding hook이다. production의 필수 저장소·인증 구성을 우회하는 용도로 사용하지 않는다. |

factory는 `documents` `DomainModule`, required DMS `ManagedResource`, 공통 health route와 제품 오류 renderer를 한 앱으로 조립한다. 내부 DMS SDK와 storage client를 route에서 직접 만들지 않는다.

### `API-HOST-002` — ASGI entrypoint

`docmesh_doc.main:app`은 기본 environment-backed factory를 사용하는 ASGI object다. `pyproject.toml`의 `[tool.fastapi] entrypoint`도 같은 symbol을 가리킨다.

```bash
uv run python -m fastapi run docmesh_doc/main.py \
  --host 0.0.0.0 \
  --port 8000
```

### 비계약 내부 symbol

다음은 구현에 필요한 내부 adapter/helper이며 독립적인 public compatibility contract로 문서화하지 않는다.

- `docmesh_doc.router.router`
- `docmesh_doc.router._stream_document`
- `docmesh_doc.document_http.validate_upload_file`
- `docmesh_doc.document_http.content_disposition`
- `docmesh_doc.dms_factory.create_dms_sdk`
- `docmesh_doc.dependencies.DMS_RESOURCE`, `DmsSdk`, `CurrentUser`
- `docmesh_doc.errors.ERRORS`, `map_dms_error`, `map_validation_error`, `render_error`
- `docmesh_doc.schemas.*` class 자체의 constructor API (HTTP payload schema로만 안정화)

## 10. 생성 OpenAPI와 runtime 검증

2026-08-04에 `FakeSDK`, `AppConfig(enabled_services=[], required_services=[])`, `include_auth_router=True`로 application을 조립해 생성 schema와 live route를 대조했다.

### 생성된 OpenAPI `paths`

```text
POST /token
GET  /user
POST /documents
GET  /documents
GET  /documents/{document_id}
DELETE /documents/{document_id}
GET  /documents/{document_id}/content
GET  /documents/{document_id}/download
GET  /health/liveness
GET  /health/readiness
```

OpenAPI schema 자체에는 다음 support route가 제외된다.

```text
GET /openapi.json
GET /docs
GET /docs/oauth2-redirect
GET /redoc
```

### Live support probe

| Endpoint | Observed status | Content type |
| --- | ---: | --- |
| `/openapi.json` | `200` | `application/json` |
| `/docs` | `200` | `text/html` |
| `/docs/oauth2-redirect` | `200` | `text/html` |
| `/redoc` | `200` | `text/html` |
| `/health/liveness` | `200` | `application/json` |
| `/health/readiness` | `200` (healthy fake SDK) | `application/json` |

### OpenAPI와 runtime의 알려진 차이

- `/token` form validation은 runtime에서 `400 VALIDATION_ERROR`로 rendering되지만 generated OpenAPI에는 framework 기본 `422` response가 남는다.
- `/health/readiness`가 required dependency 실패로 `503`을 반환할 수 있지만 generated OpenAPI에는 `200`만 선언된다.
- `/documents/{document_id}/content`와 `/download`의 generated OpenAPI `200` content schema는 비어 있는 JSON schema로 보일 수 있지만 runtime은 저장된 media type의 binary streaming response를 반환한다.
- support endpoint는 OpenAPI `paths` 비교에 포함하지 말고 실제 route probe로 별도 검증해야 한다.

## 11. API 추적성 행렬

`CFG-*`는 현재 저장소 `docs/config.md`에서 정의한 설정 ownership을 가리키는 추적 label이다.

- `CFG-APP`: root path, token URL, CORS 및 application logging
- `CFG-AUTH`: Keycloak/provider와 auth router runtime
- `CFG-DMS`: metadata backend 선택과 strict configuration
- `CFG-STORAGE`: PostgreSQL/SQLite metadata store와 MinIO object store
- `CFG-READINESS`: required/optional health와 readiness policy
- `CFG-HOST`: `create_application`의 programmatic parameter

| API ID | PRD/SRS 요구사항 | 구현 owner | 테스트 근거 | Examples ID | Config labels | 상태 |
| --- | --- | --- | --- | --- | --- | --- |
| `API-AUTH-001` | SRS-ARC-001, SRS-SEC-002, SRS-SEC-005 | `fastapi-core` auth router; `docmesh_doc.application.create_application` | `test_application.py::test_application_explicitly_controls_the_auth_router`; integration fixture token exchange | `EX-AUTH-001` | `CFG-APP`, `CFG-AUTH` | implemented; token error branch direct unit gap |
| `API-AUTH-002` | SRS-ARC-001, SRS-SEC-002, SRS-SEC-005 | `fastapi-core` auth router; `get_current_user` | auth-router contract; integration fixture `_wait_for_authenticated_user` | `EX-AUTH-002` | `CFG-APP`, `CFG-AUTH` | implemented; live provider coverage conditional |
| `API-DOC-001` | SRS-API-001~003, SRS-SEC-001, SRS-SEC-004 | `docmesh_doc.router.upload_document` | `test_upload_api.py::test_upload_streams_multipart_to_sdk_request_and_hides_storage_key`; metadata validation tests | `EX-DOC-001`, `EX-DOC-002` | `CFG-DMS`, `CFG-STORAGE`, `CFG-AUTH`, `CFG-APP` | implemented and unit/API tested |
| `API-DOC-002` | SRS-API-004, SRS-SEC-001 | `docmesh_doc.router.list_documents` | `test_read_api.py::test_list_documents_passes_pagination_and_status_to_sdk`; invalid query test | `EX-DOC-003` | `CFG-DMS`, `CFG-STORAGE`, `CFG-AUTH` | implemented and API tested |
| `API-DOC-003` | SRS-API-005, SRS-SEC-001 | `docmesh_doc.router.get_document_metadata` | `test_read_api.py::test_metadata_response_uses_dms_public_metadata_boundary`; deleted/not-found tests | `EX-DOC-004`, `EX-ERR-002` | `CFG-DMS`, `CFG-STORAGE`, `CFG-AUTH` | implemented and API tested |
| `API-DOC-004` | SRS-API-006, SRS-API-008, SRS-SEC-001 | `docmesh_doc.router.get_document_content` and `_stream_document` | `test_read_api.py::test_inline_content_is_streamed_and_closed`; disconnect/SDK delegation tests | `EX-DOC-005` | `CFG-DMS`, `CFG-STORAGE`, `CFG-AUTH` | implemented and lifecycle tested |
| `API-DOC-005` | SRS-API-007~008, SRS-SEC-001 | `docmesh_doc.router.download_document` and `_stream_document` | chunk bound, download close, disconnect tests in `test_read_api.py` | `EX-DOC-006`, `EX-ERR-001` | `CFG-DMS`, `CFG-STORAGE`, `CFG-AUTH` | implemented and lifecycle tested |
| `API-DOC-006` | SRS-API-009, SRS-DOM-002, SRS-SEC-001 | `docmesh_doc.router.delete_document` (`hard=false`) | `test_delete_api.py::test_soft_delete_calls_explicit_sdk_method` | `EX-DOC-007` | `CFG-DMS`, `CFG-STORAGE`, `CFG-AUTH` | implemented and API tested |
| `API-DOC-007` | SRS-API-009, SRS-SEC-003, SRS-DOM-003 | `docmesh_doc.router.delete_document` + `dependencies.require_hard_delete` | hard-delete permission, role/scope and delegation tests in `test_delete_api.py`; conditional integration test | `EX-DOC-008`, `EX-ERR-003` | `CFG-DMS`, `CFG-STORAGE`, `CFG-AUTH` | implemented; real role path conditional |
| `API-OPS-001` | SRS-OPS-001, SRS-SEC-006 | `fastapi-core` health router | `test_application.py::test_application_preserves_fastapi_core_health_contract`; live probe | `EX-OPS-001` | `CFG-APP`, `CFG-READINESS` | implemented and contract tested |
| `API-OPS-002` | SRS-OPS-002~004, SRS-OPS-005 | `fastapi-core` readiness router + `application.py` required DMS resource | readiness healthy/unhealthy tests in `test_application.py`; integration readiness test | `EX-OPS-002` | `CFG-DMS`, `CFG-STORAGE`, `CFG-READINESS` | implemented; OpenAPI 503 declaration gap |
| `API-SYS-001` | SRS-NFR-008 | FastAPI `create_app` OpenAPI route | `test_application.py::test_application_openapi_matches_document_contract`; live probe | `EX-SYS-001` | `CFG-APP`, `CFG-AUTH` | implemented and schema tested |
| `API-SYS-002` | SRS-NFR-008 | FastAPI `create_app` Swagger UI route | live probe only; direct repository test gap | `EX-SYS-002` | `CFG-APP`, `CFG-AUTH` | implemented; direct test gap |
| `API-SYS-003` | SRS-NFR-008 | FastAPI `create_app` Swagger OAuth redirect route | live probe only; direct repository test gap | `EX-SYS-003` | `CFG-APP`, `CFG-AUTH` | implemented; direct test gap |
| `API-SYS-004` | SRS-NFR-008 | FastAPI `create_app` ReDoc route | live probe only; direct repository test gap | `EX-SYS-004` | `CFG-APP` | implemented; direct test gap |
| `API-HOST-001` | SRS-ARC-001~008, SRS-CFG-001 | `docmesh_doc.application.create_application` | assembly, managed resource, auth opt-in, startup failure and shutdown tests in `test_application.py` | `EX-HOST-001` | `CFG-HOST`, `CFG-APP`, `CFG-DMS`, `CFG-STORAGE`, `CFG-AUTH` | implemented and assembly tested |
| `API-HOST-002` | SRS-ARC-001, SRS-CFG-008 | `docmesh_doc.main.app`; `pyproject.toml` FastAPI entrypoint | import/assembly covered indirectly; direct deployed ASGI smoke test gap | `EX-HOST-002` | `CFG-APP`, `CFG-DMS`, `CFG-STORAGE`, `CFG-AUTH` | implemented; deployment smoke gap |

## 12. 이전 문서와의 관계

`API-Reference-v0.2.0.md`와 `API-Reference-v0.3.0.md`는 과거 release snapshot으로 보존한다. 현재 v0.4.0 source contract를 사용할 때는 이 문서와 [[Examples-v0.4.0]]을 함께 사용한다.
