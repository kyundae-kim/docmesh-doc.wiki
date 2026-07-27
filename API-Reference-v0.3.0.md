# 공개 API Reference

DocMesh Document Service MVP의 외부 호환성 경계를 정의한다. 제품 요구사항은 [PRD](prd.md), 소프트웨어 요구사항은 [SRS](srs.md), 실행 가능한 호출은 [예시](examples.md), 환경별 동작은 [설정 정의서](config.md)를 참조한다.

## 1. 공통 계약

- 기본 origin 예시: `http://127.0.0.1:8000`
- `ROOT_PATH`가 `/dms`이면 외부 consumer URL은 `/dms` prefix를 사용한다. backend route 자체는 바뀌지 않는다.
- 문서 API와 `GET /user`는 OAuth2 bearer token을 요구한다.
- hard delete는 추가로 `document:delete:hard` permission을 요구한다. permission은 realm role, client role, OAuth scope에서 평가한다.
- JSON 응답은 UTF-8이다. 업로드는 `multipart/form-data`, token 발급은 `application/x-www-form-urlencoded`, 콘텐츠 응답은 저장된 media type을 사용한다.
- 모든 응답에는 `X-Correlation-ID`가 포함된다. 유효한 요청 `X-Correlation-ID`는 보존되고 유효하지 않은 값은 새 값으로 교체된다.
- 날짜·시간은 JSON 문자열로 직렬화된 timezone 포함 ISO 8601 값이다.

## 2. API ID 요약

| ID | Method / symbol | 공개 경로 또는 import | 인증 | 성공 |
| --- | --- | --- | --- | --- |
| `API-AUTH-001` | `POST` | `/token` | 없음 | `200` |
| `API-AUTH-002` | `GET` | `/user` | Bearer | `200` |
| `API-DOC-001` | `POST` | `/documents` | Bearer | `201` |
| `API-DOC-002` | `GET` | `/documents` | Bearer | `200` |
| `API-DOC-003` | `GET` | `/documents/{document_id}` | Bearer | `200` |
| `API-DOC-004` | `GET` | `/documents/{document_id}/content` | Bearer | `200` |
| `API-DOC-005` | `GET` | `/documents/{document_id}/download` | Bearer | `200` |
| `API-DOC-006` | `DELETE` | `/documents/{document_id}` | Bearer | `200` |
| `API-DOC-007` | `DELETE` | `/documents/{document_id}?hard=true` | Bearer + permission | `200` |
| `API-OPS-001` | `GET` | `/health/liveness` | 없음 | `200` |
| `API-OPS-002` | `GET` | `/health/readiness` | 없음 | `200` 또는 `503` |
| `API-SYS-001` | `GET` | `/openapi.json` | 없음 | `200` |
| `API-SYS-002` | `GET` | `/docs` | 없음 | `200` |
| `API-SYS-003` | `GET` | `/docs/oauth2-redirect` | 없음 | `200` |
| `API-SYS-004` | `GET` | `/redoc` | 없음 | `200` |
| `API-HOST-001` | Python | `docmesh_doc.application:create_application` | 해당 없음 | `FastAPI` |
| `API-HOST-002` | ASGI | `docmesh_doc.main:app` | 해당 없음 | ASGI app |

`ROOT_PATH`가 설정되면 외부 공개 경로의 앞에 그 값이 붙는다. OpenAPI의 `TOKEN_URL`은 OAuth2 client가 접근할 외부 token URL이며 실제 backend route `POST /token`을 변경하지 않는다.

## 3. 인증 API

### `API-AUTH-001` Token 발급

`POST /token`

Request body (`application/x-www-form-urlencoded`):

| 필드 | 필수 | 설명 |
| --- | --- | --- |
| `username` | 예 | Keycloak 사용자명 |
| `password` | 예 | Keycloak 비밀번호 |
| `scope` | 아니오 | 공백으로 구분한 OAuth scope |
| `grant_type` | 아니오 | 제공하면 정확히 `password`여야 함 |
| `client_id` | 아니오 | OAuth2 form 호환을 위해 parsing하지만 provider에는 전달하지 않음 |
| `client_secret` | 아니오 | OAuth2 form 호환을 위해 parsing하지만 provider에는 전달하지 않음 |

성공 응답:

```json
{
  "access_token": "<access-token>",
  "refresh_token": "<refresh-token-or-null>",
  "token_type": "bearer"
}
```

Token form validation 실패는 `400 VALIDATION_ERROR`, 자격 증명 실패는 `401 UNAUTHENTICATED`, 인증 구성 오류는 `500 INTERNAL_ERROR`, 일시적 Keycloak 오류는 `503 DEPENDENCY_UNAVAILABLE`, 그 밖의 Keycloak token 오류는 `502 HTTP_ERROR`로 제품 오류 envelope에 rendering된다. provider 실패 응답에는 `WWW-Authenticate: Bearer`가 포함된다. 예상하지 못한 오류는 `500 INTERNAL_ERROR`다. 상세 auth 오류는 upstream 구현과 live probe로 확인했지만 현재 제품 자동화가 모든 분기를 직접 고정하지는 않는다.

### `API-AUTH-002` 현재 사용자

`GET /user`

Header: `Authorization: Bearer <access-token>`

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

`email`, `name` 등 provider claim이 없는 선택 값은 `null`일 수 있다. 인증 실패는 `401`이다.

## 4. 문서 API

### `API-DOC-001` 문서 업로드

`POST /documents`

Request body (`multipart/form-data`):

| field | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `file` | file | 예 | 본문, trim 후 비어 있지 않은 filename 및 content type 필요 |
| `document_id` | string | 아니오 | 생략 또는 빈 값이면 SDK가 ID 생성 |
| `metadata` | JSON object text | 아니오 | 기본 `{}`; 배열·scalar·`null` 불가 |
| `checksum` | string | 아니오 | 생략 또는 빈 값이면 미지정 |

`created_by`는 입력 field가 아니며 인증 사용자의 `sub`로 결정된다.

`metadata`는 compact UTF-8 JSON 기준 최대 16,384 bytes, 최대 depth 8이며 모든 key는 문자열이고 값은 JSON 직렬화 가능해야 한다. 대소문자를 무시하고 `password`, `passwd`, `secret`, `token`, `api_key`, `apikey`, `access_token`, `refresh_token`, `authorization`, `credential`, `credentials`, `private_key` key를 모든 depth에서 거부한다.

성공: `201 Created`, `Location: <root-path>/documents/{document_id}`, `DocumentMetadataResponse`.

주요 실패: `400 VALIDATION_ERROR`, `409 DOCUMENT_ALREADY_EXISTS`, `413 DOCUMENT_TOO_LARGE`, `503 OBJECT_STORAGE_ERROR`, `503 METADATA_STORE_ERROR`.

### `API-DOC-002` 문서 목록

`GET /documents`

| query | 타입 | 기본값 | 규칙 |
| --- | --- | --- | --- |
| `cursor` | string 또는 생략 | 없음 | 불투명 cursor; 첫 page에서는 생략 |
| `limit` | integer | `100` | 1~1000 |
| `status` | enum 또는 생략 | 없음 | `uploaded`, `available`, `deleting`, `deleted`, `failed` |

```json
{
  "items": [],
  "next_cursor": null,
  "has_more": false
}
```

다음 page는 이전 응답의 `next_cursor`와 같은 `limit`·`status`를 사용한다. status를 생략하면 SDK 정책에 따라 `deleting`, `deleted` 항목은 숨겨진다.
목록 순서는 `created_at`, `document_id` 기준으로 안정적인 내림차순이다.

### `API-DOC-003` Metadata 조회

`GET /documents/{document_id}`

읽을 수 있는 문서의 `DocumentMetadataResponse`를 반환한다. 존재하지 않거나 soft-delete된 문서는 모두 `404 DOCUMENT_NOT_FOUND`다.

### `API-DOC-004` Inline 콘텐츠

`GET /documents/{document_id}/content`

본문은 chunk 단위로 streaming된다.

- `Content-Type`: 저장된 content type
- `Content-Length`: 저장된 byte 크기
- `Content-Disposition`: 안전한 RFC 5987 filename을 포함한 `inline`
- 공개 `chunk_size` query 없음
- 정상 완료, stream 오류, client disconnect에서 stream을 닫는다.

### `API-DOC-005` Attachment download

`GET /documents/{document_id}/download?chunk_size=65536`

`chunk_size` 기본값은 65,536 bytes, 허용 범위는 1~8,388,608 bytes다. 응답은 `API-DOC-004`와 같은 streaming 및 close 계약을 사용하되 `Content-Disposition`은 `attachment`다.

### `API-DOC-006` Soft delete

`DELETE /documents/{document_id}` 또는 `?hard=false`

본문 object를 제거하고 metadata를 `deleted` 상태로 보존한다.

```json
{
  "document_id": "contract-2026-0001",
  "deleted": true,
  "hard_deleted": false,
  "status": "deleted"
}
```

### `API-DOC-007` Hard delete

`DELETE /documents/{document_id}?hard=true`

`document:delete:hard` permission이 필요하다. object와 metadata를 제거한다. 권한 부족은 SDK 호출 전에 `403 FORBIDDEN`이다.

```json
{
  "document_id": "contract-2026-0001",
  "deleted": true,
  "hard_deleted": true,
  "status": "deleted"
}
```

## 5. 운영 및 문서 지원 API

### `API-OPS-001` Liveness

`GET /health/liveness`

```json
{
  "status": "ok",
  "details": null
}
```

프로세스 생존을 나타내며 저장소 사용 가능 여부는 readiness에서 판단한다.

### `API-OPS-002` Readiness

`GET /health/readiness`

- 모든 required check 정상: `200`, `status=ok`
- optional check만 실패: `200`, `status=degraded`
- DMS 등 required check 실패 또는 overall timeout: `503`, `status=error`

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

오류 detail 공개 여부는 framework의 redaction 정책을 따른다.
`HealthServiceDetail.ok`는 필수 boolean이다. `latency_ms`는 integer 또는 null, `error`는 string 또는 null이며 기본값은 각각 null이다. `required` 기본값은 false, `enabled` 기본값은 true다.

### Documentation support endpoints

- `API-SYS-001`: `GET /openapi.json` — OpenAPI 3 schema
- `API-SYS-002`: `GET /docs` — Swagger UI
- `API-SYS-003`: `GET /docs/oauth2-redirect` — Swagger UI OAuth callback
- `API-SYS-004`: `GET /redoc` — ReDoc

이 endpoint들은 FastAPI가 제공하며 OpenAPI schema는 자기 자신과 UI endpoint를 path 목록에 포함하지 않는다. 외부 공개 여부는 reverse proxy 정책으로 통제한다.

## 6. 공개 schema

### `DocumentMetadataResponse`

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `document_id` | string | 공개 문서 ID |
| `original_filename` | string | 업로드 원본 filename |
| `content_type` | string | 저장된 media type |
| `file_size` | integer | byte 크기 |
| `status` | `DocumentStatus` | `uploaded`, `available`, `deleting`, `deleted`, `failed` |
| `created_at` | date-time | 생성 시각 |
| `updated_at` | date-time | 갱신 시각 |
| `deleted_at` | date-time 또는 null | 삭제 시각; key는 필수 |
| `created_by` | string 또는 null | 인증 사용자 subject; key는 필수 |
| `checksum` | string 또는 null | checksum; key는 필수 |
| `metadata` | object | 사용자 정의 metadata |

11개 field key는 모두 필수다. nullable field도 응답에서 생략되는 optional key가 아니다. SDK 내부 필드 `storage_key`는 노출하지 않으며 SDK `extra_metadata`는 HTTP에서 `metadata`로 표현한다.

### `DocumentPageResponse`

`items: DocumentMetadataResponse[]`, `next_cursor: string|null`, `has_more: boolean`. 세 key는 모두 필수다.

### `DeleteDocumentResponse`

`document_id: string`, `deleted: boolean`, `hard_deleted: boolean`, `status: DocumentStatus`. 네 key는 모두 필수다.

### `ErrorResponse`

```json
{
  "error": {
    "code": "DOCUMENT_NOT_FOUND",
    "message": "Document was not found.",
    "correlation_id": "550e8400-e29b-41d4-a716-446655440000"
  }
}
```

## 7. 오류 매핑

| 원인 | HTTP | code | 현재 route 도달성 |
| --- | ---: | --- | --- |
| 요청/SDK validation | 400 | `VALIDATION_ERROR` | 도달 가능 |
| 인증 없음/실패 | 401 | `UNAUTHENTICATED` | 도달 가능 |
| permission 부족 | 403 | `FORBIDDEN` | 도달 가능 |
| 문서 없음 또는 deleted | 404 | `DOCUMENT_NOT_FOUND` | 도달 가능 |
| 중복 문서 | 409 | `DOCUMENT_ALREADY_EXISTS` | 도달 가능 |
| payload 제한 초과 | 413 | `DOCUMENT_TOO_LARGE` | 도달 가능 |
| DMS 구성 오류 | 503 | `SERVICE_CONFIGURATION_ERROR` | startup 또는 runtime |
| DMS health 실패 | 503 | `DEPENDENCY_UNAVAILABLE` | readiness/runtime |
| object store 오류 | 503 | `OBJECT_STORAGE_ERROR` | 도달 가능 |
| metadata store 오류 | 503 | `METADATA_STORE_ERROR` | 도달 가능 |
| 정합성 오류 | 500 | `DOCUMENT_CONSISTENCY_ERROR` | 도달 가능, 실패 주입 test gap |
| idempotency 충돌 | 409 | `IDEMPOTENCY_CONFLICT` | mapper 등록, 현재 HTTP 입력에서 미노출 |
| idempotency 진행 중 | 425 | `IDEMPOTENCY_IN_PROGRESS` | mapper 등록, 현재 HTTP 입력에서 미노출 |
| upload operation 없음 | 404 | `UPLOAD_OPERATION_NOT_FOUND` | mapper 등록, operation route 미노출 |
| 그 밖의 DMS 오류 | 500 | `INTERNAL_ERROR` | fallback |

Framework HTTP 오류는 status에 따라 `VALIDATION_ERROR`, `UNAUTHENTICATED`, `FORBIDDEN`, `NOT_FOUND`, `CONFLICT`, `PAYLOAD_TOO_LARGE`, `TOO_EARLY`, `INTERNAL_ERROR`, `DEPENDENCY_UNAVAILABLE` 또는 `HTTP_ERROR` code를 사용한다.

## 8. Hosting API

### `API-HOST-001` Application factory

```python
from docmesh_doc.application import create_application

app = create_application()
```

Signature:

```text
create_application(
    sdk: dms.DefaultDocumentManagementSDK | None = None,
    *,
    config: fastapi_core.config.AppConfig | None = None,
    include_auth_router: bool = True,
    auth_provider: Any | None = None,
) -> fastapi.FastAPI
```

- `sdk`: 생략 시 `dms.create_sdk_from_environment()`로 lifespan에서 생성한다. 테스트/embedding에서는 준비된 SDK를 주입할 수 있다. 주입된 SDK도 lifecycle 소유권이 애플리케이션으로 이전되어 shutdown 시 `aclose()` 또는 `close()`된다.
- `config`: 생략 시 process environment에서 `AppConfig`를 구성한다.
- `include_auth_router`: 제품 기본값 `True`; `False`이면 `/token`, `/user`를 제외한다.
- `auth_provider`: 인증 runtime을 명시적으로 교체하는 embedding/test hook이다.

### `API-HOST-002` ASGI app

`docmesh_doc.main:app`은 기본 environment factory를 사용하는 배포 entrypoint다. `pyproject.toml`의 FastAPI entrypoint도 이 symbol을 가리킨다.

그 밖의 `docmesh_doc.router`, `dependencies`, `document_http`, `errors`, `schemas` 내부 symbol은 구현 세부사항이며 독립적인 호환성 보장을 하지 않는다.

## 9. 추적성

| API ID | 요구사항 | 구현 | 테스트 근거 | 예시 | 설정 |
| --- | --- | --- | --- | --- | --- |
| `API-AUTH-001` | SRS-ARC-001, SRS-SEC-002 | `fastapi_core.routers.auth`, `application.py` | `test_application.py::test_application_explicitly_controls_the_auth_router`; integration auth fixture | `EX-AUTH-001` | `CFG-APP`, `CFG-AUTH`, `CFG-RUNTIME` |
| `API-AUTH-002` | SRS-ARC-001, SRS-SEC-002 | `fastapi_core.routers.auth`, `application.py` | auth-router test; integration authenticated-user fixture | `EX-AUTH-002` | `CFG-APP`, `CFG-AUTH`, `CFG-RUNTIME` |
| `API-DOC-001` | SRS-API-001~003 | `router.py::upload_document` | `test_upload_api.py` upload/validation tests | `EX-DOC-001`, `EX-DOC-002` | `CFG-APP`, `CFG-DMS`, `CFG-STORAGE`, `CFG-AUTH`, `CFG-RUNTIME` |
| `API-DOC-002` | SRS-API-004 | `router.py::list_documents` | `test_read_api.py::test_list_documents_passes_pagination_and_status_to_sdk` | `EX-DOC-003` | `CFG-APP`, `CFG-DMS`, `CFG-STORAGE`, `CFG-AUTH`, `CFG-RUNTIME` |
| `API-DOC-003` | SRS-API-005 | `router.py::get_document_metadata` | metadata boundary/deleted tests | `EX-DOC-004` | `CFG-APP`, `CFG-DMS`, `CFG-STORAGE`, `CFG-AUTH`, `CFG-RUNTIME` |
| `API-DOC-004` | SRS-API-006, SRS-API-008 | `router.py::get_document_content` | inline streaming/close tests | `EX-DOC-005` | `CFG-APP`, `CFG-DMS`, `CFG-STORAGE`, `CFG-AUTH`, `CFG-RUNTIME` |
| `API-DOC-005` | SRS-API-007~008 | `router.py::download_document` | chunk validation/close/disconnect tests | `EX-DOC-006` | `CFG-APP`, `CFG-DMS`, `CFG-STORAGE`, `CFG-AUTH`, `CFG-RUNTIME` |
| `API-DOC-006` | SRS-API-009 | `router.py::delete_document` | soft-delete delegation test | `EX-DOC-007` | `CFG-APP`, `CFG-DMS`, `CFG-STORAGE`, `CFG-AUTH`, `CFG-RUNTIME` |
| `API-DOC-007` | SRS-SEC-003, SRS-API-009 | `router.py::delete_document`, `dependencies.py` | hard-delete permission/delegation tests | `EX-DOC-008` | `CFG-APP`, `CFG-DMS`, `CFG-STORAGE`, `CFG-AUTH`, `CFG-RUNTIME` |
| `API-OPS-001` | SRS-OPS-001 | `fastapi_core.routers.health` | health contract test | `EX-OPS-001` | `CFG-APP`, `CFG-RUNTIME` |
| `API-OPS-002` | SRS-OPS-002~004 | health router, `application.py` managed resource | DMS readiness success/failure tests | `EX-OPS-002` | `CFG-APP`, `CFG-DMS`, `CFG-STORAGE`, `CFG-RUNTIME` |
| `API-SYS-001` | SRS-NFR-008 | FastAPI/`create_app` | OpenAPI contract test | `EX-SYS-001` | `CFG-APP`, `CFG-AUTH` |
| `API-SYS-002` | SRS-NFR-008 | FastAPI/`create_app` | 직접 probe test gap | `EX-SYS-002` | `CFG-APP`, `CFG-AUTH` |
| `API-SYS-003` | SRS-NFR-008 | FastAPI/`create_app` | 직접 probe test gap | `EX-SYS-003` | `CFG-APP`, `CFG-AUTH` |
| `API-SYS-004` | SRS-NFR-008 | FastAPI/`create_app` | 직접 probe test gap | `EX-SYS-004` | `CFG-APP` |
| `API-HOST-001` | SRS-ARC-001~007 | `application.py::create_application` | `test_application.py` lifecycle/assembly tests | `EX-HOST-001` | `CFG-PROGRAMMATIC`, `CFG-APP`, `CFG-DMS`, `CFG-STORAGE`, `CFG-AUTH`, `CFG-RUNTIME` |
| `API-HOST-002` | SRS-ARC-001 | `main.py::app`, `pyproject.toml` | import/startup factory tests; live deployment test gap | `EX-HOST-002` | `CFG-APP`, `CFG-DMS`, `CFG-STORAGE`, `CFG-AUTH`, `CFG-RUNTIME` |

직접 테스트가 없다고 표시한 support/hosting 경계는 구현 및 live route/OpenAPI probe로 확인하되, 자동화 coverage가 있는 것으로 간주하지 않는다.
