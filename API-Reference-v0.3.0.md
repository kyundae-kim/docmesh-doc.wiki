# 공개 API Reference

| 항목 | 내용 |
| --- | --- |
| 제품 | DocMesh Document Service |
| 대상 릴리스 | MVP (`docmesh-doc` 0.3.0) |
| 기준 코드 | `dms-core` 0.5.0, `fastapi-core` 0.5.0, `docmesh-py-core` 0.4.0 |
| 최종 코드 대조일 | 2026-07-20 |
| 상위 요구사항 | [PRD](prd.md), [SRS](srs.md) |
| 실행 예시 | [API 사용 예시](examples.md) |
| 설정 | [설정 정의서](config.md) |

## 1. 문서 범위와 추적 규칙

이 문서는 외부 소비자가 사용할 수 있는 다음 공개 경계를 모두 정의한다.

1. 문서, 인증, health HTTP API
2. OpenAPI 및 API UI endpoint
3. 애플리케이션을 조립·호스팅하는 Python API
4. 공개 request/response schema와 오류 계약

각 계약에는 안정된 `API-*` ID를 부여한다. `API ID → SRS ID → 구현 → 테스트 → 실행 예시` 순서로 추적할 수 있다. upstream이 제공하는 인증·health route도 제품 기본 앱에 포함되므로 공개 API에 포함한다. 반면 `document_http.py`의 helper와 route callable은 package export가 아닌 내부 구현이다.

## 2. 공통 HTTP 계약

### API-COM-001 — Base URL과 root path

- 직접 실행 기본 주소: `http://127.0.0.1:8000`
- API path는 아래 표의 URI를 사용한다.
- `ROOT_PATH`는 reverse proxy가 제거하지 않고 전달하는 ASGI mount prefix다. 예를 들어 `ROOT_PATH=/dms`이면 외부 consumer URL은 `https://host/dms/documents`가 된다.
- `TOKEN_URL`은 OpenAPI OAuth2 URL만 바꾸며 실제 token route는 항상 `POST /token`이다.
- 근거: SRS-CFG-003; 구현은 `fastapi_core.create_app()`에 전달되는 [`AppConfig`](../docmesh_doc/application.py#L16-L36); 설정은 [CFG-APP-001, CFG-APP-002](config.md#31-fastapi-애플리케이션).

### API-COM-002 — 인증과 권한

- `/documents` 아래의 모든 route는 `Authorization: Bearer <access-token>`을 요구한다.
- 인증 실패는 `401 UNAUTHENTICATED`, 권한 부족은 `403 FORBIDDEN`이다.
- hard delete는 realm role, client role 또는 OAuth scope의 합집합에 `document:delete:hard`가 있어야 한다.
- 근거: SRS-SEC-001~005; 구현: [`router` 공통 dependency](../docmesh_doc/router.py#L17-L21), [`require_hard_delete`](../docmesh_doc/dependencies.py#L10-L14); 테스트: [`test_delete_api.py`](../test_docmesh_doc/test_delete_api.py#L6-L32).

### API-COM-003 — Correlation ID

- 모든 응답은 `X-Correlation-ID` header를 제공한다.
- 요청의 `X-Correlation-ID`가 유효하면 보존하고, 없거나 유효하지 않으면 안전한 ID를 생성한다.
- 오류 body의 `error.correlation_id`는 응답 header 값과 같다.
- 근거: SRS-API-010, SRS-OPS-005; 구현: `fastapi-core` middleware와 [`render_error`](../docmesh_doc/errors.py#L65-L77); 테스트: [`test_upload_api.py`](../test_docmesh_doc/test_upload_api.py#L6-L31), [`test_error_api.py`](../test_docmesh_doc/test_error_api.py#L6-L31).

### API-COM-004 — Content negotiation

- JSON 응답은 `application/json`이다.
- 파일 업로드는 `multipart/form-data`, token 발급은 `application/x-www-form-urlencoded`다.
- content/download 응답의 media type은 업로드 시 저장한 `content_type`이다.
- 날짜·시간은 JSON에서 ISO 8601 문자열로 직렬화한다.

## 3. Endpoint 요약

| API ID | Method | Path | 인증 | 성공 |
| --- | --- | --- | --- | --- |
| API-AUTH-001 | `POST` | `/token` | 없음 | `200 TokenResponse` |
| API-AUTH-002 | `GET` | `/user` | Bearer | `200 UserInfo` |
| API-DOC-001 | `POST` | `/documents` | Bearer | `201 DocumentMetadataResponse` |
| API-DOC-002 | `GET` | `/documents` | Bearer | `200 DocumentMetadataResponse[]` |
| API-DOC-003 | `GET` | `/documents/{document_id}` | Bearer | `200 DocumentMetadataResponse` |
| API-DOC-004 | `GET` | `/documents/{document_id}/content` | Bearer | `200 bytes` |
| API-DOC-005 | `GET` | `/documents/{document_id}/download` | Bearer | `200 streaming body` |
| API-DOC-006 | `DELETE` | `/documents/{document_id}` | Bearer | `200 DeleteDocumentResponse` |
| API-DOC-007 | `DELETE` | `/documents/{document_id}?hard=true` | Bearer + permission | `200 DeleteDocumentResponse` |
| API-OPS-001 | `GET` | `/health/liveness` | 없음 | `200 HealthResponse` |
| API-OPS-002 | `GET` | `/health/readiness` | 없음 | `200` 또는 `503 HealthResponse` |
| API-DOCS-001 | `GET` | `/openapi.json` | 없음 | OpenAPI JSON |
| API-DOCS-002 | `GET` | `/docs` | 없음 | Swagger UI |
| API-DOCS-003 | `GET` | `/docs/oauth2-redirect` | 없음 | OAuth2 redirect page |
| API-DOCS-004 | `GET` | `/redoc` | 없음 | ReDoc UI |

운영 환경에서 `API-DOCS-*`를 외부에 공개할지는 reverse proxy 정책으로 통제한다.

## 4. 인증 API

### API-AUTH-001 — Token 발급

`POST /token`

`fastapi-core` auth router를 포함한 기본 앱에서 제공한다. form은 OAuth2 password grant의 `username`, `password`를 받으며 provider 설정에 따라 선택 OAuth field를 받을 수 있다.

성공 schema:

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `access_token` | string | Bearer access token |
| `refresh_token` | string 또는 null | provider가 발급한 refresh token |
| `token_type` | string | 일반적으로 `bearer` |

- 요구사항: FR-APP-001; SRS-ARC-001, SRS-SEC-005
- 조립: [`create_application(include_auth_router=True)`](../docmesh_doc/application.py#L16-L36)
- 테스트: [`test_application.py`](../test_docmesh_doc/test_application.py#L58-L67), [`integration/conftest.py`](../test_docmesh_doc/integration/conftest.py)
- 예시: [EX-AUTH-001](examples.md#ex-auth-001-token-발급)

### API-AUTH-002 — 현재 사용자

`GET /user`

유효한 bearer token을 인증한 사용자의 `sub`, `username`, `email`, `name`, `roles`, `scopes`를 반환한다. 실제 값은 token claim과 Keycloak 설정에 따른다. 권한 판정에서는 이 공개 응답과 별개로 인증 객체의 realm role, 모든 client role, OAuth scope를 사용한다.

- 요구사항: FR-APP-001, FR-SEC-001; SRS-ARC-001, SRS-SEC-002~003
- 조립: [`create_application`](../docmesh_doc/application.py#L16-L36)
- 테스트: [`integration/conftest.py`](../test_docmesh_doc/integration/conftest.py)
- 예시: [EX-AUTH-002](examples.md#ex-auth-002-현재-사용자)

`include_auth_router=False`로 host 앱을 만들면 `API-AUTH-001`, `API-AUTH-002`는 포함되지 않지만 문서 route의 bearer 인증 dependency는 유지된다.

## 5. 문서 API

### API-DOC-001 — 문서 업로드

`POST /documents`

Request (`multipart/form-data`):

| Field | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `file` | file | 예 | 본문이 비어 있지 않고 filename/content type이 유효해야 한다. |
| `document_id` | string | 아니오 | 빈 값은 미지정으로 정규화하며 SDK가 ID를 생성한다. |
| `metadata` | JSON object 문자열 | 아니오 | 기본 `{}`; 배열·scalar·잘못된 JSON은 400이다. |
| `checksum` | string | 아니오 | 빈 값은 미지정으로 정규화한다. |

`created_by`는 request field가 아니다. 인증 사용자의 `sub`가 저장된다. 성공 시 `201`, `Location: /documents/{document_id}`, `DocumentMetadataResponse`를 반환한다.

- 요구사항: FR-DOC-001, 002, 009, 010; SRS-API-001~003, SRS-SEC-004
- 구현: [`upload_document`](../docmesh_doc/router.py#L24-L49), [`validate_upload_file`](../docmesh_doc/document_http.py#L19-L29)
- 테스트: [`test_upload_api.py`](../test_docmesh_doc/test_upload_api.py), [`integration/test_document_lifecycle.py`](../test_docmesh_doc/integration/test_document_lifecycle.py)
- 예시: [EX-DOC-001](examples.md#ex-doc-001-문서-업로드)

### API-DOC-002 — 문서 목록

`GET /documents`

| Query | 타입 | 기본값 | 규칙 |
| --- | --- | --- | --- |
| `offset` | integer | `0` | 0 이상 |
| `limit` | integer | `100` | 1 이상 |
| `status` | enum | 미지정 | `available`, `deleting`, `deleted`, `failed` 중 하나 |

공개 metadata 배열을 반환한다. cursor pagination은 공개하지 않는다. soft-deleted metadata는 `status=deleted`로 명시 조회할 수 있다.

- 요구사항: FR-DOC-004, 007; SRS-API-004, SRS-DOM-004
- 구현: [`list_documents`](../docmesh_doc/router.py#L52-L59)
- 테스트: [`test_read_api.py`](../test_docmesh_doc/test_read_api.py#L19-L45)
- 예시: [EX-DOC-002](examples.md#ex-doc-002-문서-목록)

### API-DOC-003 — Metadata 조회

`GET /documents/{document_id}`

활성 문서의 `DocumentMetadataResponse`를 반환한다. 존재하지 않거나 soft-deleted 문서는 모두 `404 DOCUMENT_NOT_FOUND`이며 내부 `storage_key`를 노출하지 않는다.

- 요구사항: FR-DOC-003, 007; SRS-API-005, SRS-DOM-004, SRS-STO-007
- 구현: [`get_document_metadata`](../docmesh_doc/router.py#L62-L67), [`require_readable_document`](../docmesh_doc/document_http.py#L32-L39)
- 테스트: [`test_read_api.py`](../test_docmesh_doc/test_read_api.py#L11-L16), [`test_read_api.py`](../test_docmesh_doc/test_read_api.py#L81-L108)
- 예시: [EX-DOC-003](examples.md#ex-doc-003-metadata-조회)

### API-DOC-004 — 전체 콘텐츠 조회

`GET /documents/{document_id}/content`

본문을 한 번에 메모리에 적재해 반환한다. 작은 파일에만 사용한다.

Response headers:

- `Content-Type`: 저장된 content type
- `Content-Length`: 저장된 byte 크기
- `Content-Disposition: inline; filename*=UTF-8''...`

존재하지 않음, soft delete 또는 읽을 수 없음은 외부 not-found 정책에 따라 처리한다. 대용량 파일은 `API-DOC-005`를 사용한다.

- 요구사항: FR-DOC-005, 007; SRS-API-006, SRS-DOM-004, 006
- 구현: [`get_document_content`](../docmesh_doc/router.py#L70-L76)
- 테스트: [`test_read_api.py`](../test_docmesh_doc/test_read_api.py#L67-L108)
- 예시: [EX-DOC-004](examples.md#ex-doc-004-전체-콘텐츠-조회)

### API-DOC-005 — Streaming download

`GET /documents/{document_id}/download`

| Query | 타입 | 기본값 | 규칙 |
| --- | --- | --- | --- |
| `chunk_size` | integer | `65536` | 1 이상 |

본문을 chunk 단위로 전달한다. `Content-Type`, `Content-Length`, attachment `Content-Disposition`을 반환하고 완료·예외·연결 종료 시 stream을 닫는다.

- 요구사항: FR-DOC-006, 007; SRS-API-007~008, SRS-NFR-001~002
- 구현: [`download_document`](../docmesh_doc/router.py#L79-L94)
- 테스트: [`test_read_api.py`](../test_docmesh_doc/test_read_api.py#L48-L64), [`integration/test_document_lifecycle.py`](../test_docmesh_doc/integration/test_document_lifecycle.py)
- 예시: [EX-DOC-005](examples.md#ex-doc-005-streaming-download)

### API-DOC-006 — Soft delete

`DELETE /documents/{document_id}` 또는 `?hard=false`

object를 삭제하고 metadata를 `deleted` 상태로 보존한다. 이후 단건 metadata/content/download는 404이며 `GET /documents?status=deleted` 목록으로 상태를 확인할 수 있다.

- 요구사항: FR-DOC-007; SRS-DOM-002, 004, SRS-API-009
- 구현: [`delete_document`](../docmesh_doc/router.py#L97-L107)
- 테스트: [`test_delete_api.py`](../test_docmesh_doc/test_delete_api.py#L35-L42)
- 예시: [EX-DOC-006](examples.md#ex-doc-006-soft-delete)

### API-DOC-007 — Hard delete

`DELETE /documents/{document_id}?hard=true`

`document:delete:hard` permission이 필요하다. object와 metadata를 영구 삭제한다. 복구 API는 제공하지 않는다.

- 요구사항: FR-DOC-008, FR-SEC-002; SRS-SEC-003, SRS-DOM-003, SRS-API-009
- 구현: [`delete_document`](../docmesh_doc/router.py#L97-L107), [`require_hard_delete`](../docmesh_doc/dependencies.py#L14)
- 테스트: [`test_delete_api.py`](../test_docmesh_doc/test_delete_api.py#L6-L32), [`integration/test_document_lifecycle.py`](../test_docmesh_doc/integration/test_document_lifecycle.py)
- 예시: [EX-DOC-007](examples.md#ex-doc-007-hard-delete)

## 6. Health API

### API-OPS-001 — Liveness

`GET /health/liveness`

정상 프로세스는 `200`과 `status="ok"`를 반환한다. 외부 저장소 사용 가능 여부는 readiness로 판단한다.

- 요구사항: FR-APP-004; SRS-OPS-001
- 조립: [`create_application`](../docmesh_doc/application.py#L22-L36)
- 테스트: [`test_application.py`](../test_docmesh_doc/test_application.py#L70-L72)
- 예시: [EX-OPS-001](examples.md#ex-ops-001-liveness와-readiness)

### API-OPS-002 — Readiness

`GET /health/readiness`

| 조건 | Status | `status` |
| --- | --- | --- |
| check 없음 또는 모두 성공 | 200 | `ok` |
| optional check만 실패 | 200 | `degraded` |
| required DMS/서비스 실패 | 503 | `error` |
| overall timeout | 503 | `error` |

DMS는 required managed resource `dms`로 표시된다. 외부 응답은 내부 endpoint·credential·원문 저장소 오류를 노출하지 않는다.

- 요구사항: FR-APP-004, FR-OPS-002; SRS-STO-005, SRS-OPS-002~004
- 구현: [`ManagedResource.healthcheck`](../docmesh_doc/application.py#L25-L34)
- 테스트: [`test_application.py`](../test_docmesh_doc/test_application.py#L83-L116)
- 예시: [EX-OPS-001](examples.md#ex-ops-001-liveness와-readiness)

대표 응답:

```json
{
  "status": "ok",
  "details": {
    "dms": {
      "ok": true,
      "required": true
    }
  }
}
```

`details`에는 framework version에 따라 `enabled`, latency 등 추가 공개 필드가 있을 수 있다. consumer는 알려지지 않은 필드를 허용해야 한다.

## 7. 공개 schema

### API-SCHEMA-001 — DocumentMetadataResponse

| 필드 | 타입 | Null | 설명 |
| --- | --- | --- | --- |
| `document_id` | string | 아니오 | 공개 document ID |
| `original_filename` | string | 아니오 | 원본 filename |
| `content_type` | string | 아니오 | 저장 media type |
| `file_size` | integer | 아니오 | byte 크기 |
| `status` | string | 아니오 | 문서 상태 |
| `created_at` | datetime string | 아니오 | 생성 시각 |
| `updated_at` | datetime string | 아니오 | 마지막 갱신 시각 |
| `deleted_at` | datetime string | 예 | soft delete 시각 |
| `created_by` | string | 예 | 인증 사용자 subject |
| `checksum` | string | 예 | 제공·계산된 checksum |
| `metadata` | object | 아니오 | 사용자 metadata |

내부 `storage_key`는 절대 포함하지 않는다. SDK의 `extra_metadata`는 HTTP의 `metadata`로 변환한다.

- 구현: [`DocumentMetadataResponse`](../docmesh_doc/schemas.py#L7-L20)
- 요구사항: SRS §3.4, SRS-STO-006~007

예시:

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
  "metadata": {"category": "contract"}
}
```

### API-SCHEMA-002 — DeleteDocumentResponse

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `document_id` | string | 삭제 대상 ID |
| `deleted` | boolean | 삭제 처리 여부 |
| `hard_deleted` | boolean | 영구 삭제 여부 |
| `status` | string | 삭제 결과 상태 |

- 구현: [`DeleteDocumentResponse`](../docmesh_doc/schemas.py#L23-L29)
- 요구사항: SRS-API-009

### API-SCHEMA-003 — ErrorEnvelope

```json
{
  "error": {
    "code": "DOCUMENT_NOT_FOUND",
    "message": "Document was not found.",
    "correlation_id": "request-1"
  }
}
```

내부 stack trace, credential, DSN, storage key, 문서 본문은 포함하지 않는다.

## 8. 오류 계약

| HTTP | Code | 의미 | 주요 발생 API |
| --- | --- | --- | --- |
| 400 | `VALIDATION_ERROR` | form/query/body 검증 실패 | upload, list, download |
| 401 | `UNAUTHENTICATED` | bearer token 없음·무효 | 문서 API, `/user` |
| 403 | `FORBIDDEN` | 권한 부족 | hard delete |
| 404 | `DOCUMENT_NOT_FOUND` | 문서 없음 또는 soft-deleted | metadata/content/download/delete |
| 404 | `UPLOAD_OPERATION_NOT_FOUND` | DMS upload 작업 없음 | 향후 해당 SDK 작업 노출 시 |
| 404 | `NOT_FOUND` | 일반 route 없음 | 모든 path |
| 409 | `DOCUMENT_ALREADY_EXISTS` | document ID 중복 | upload |
| 409 | `IDEMPOTENCY_CONFLICT` | 멱등성 key 충돌 | 향후 해당 SDK 작업 노출 시 |
| 409 | `IDEMPOTENCY_IN_PROGRESS` | upload 진행 중 | 향후 해당 SDK 작업 노출 시 |
| 503 | `SERVICE_CONFIGURATION_ERROR` | 저장소·서비스 구성 오류 | startup/요청 경계 |
| 503 | `DEPENDENCY_UNAVAILABLE` | required dependency/health 실패 | readiness/요청 경계 |
| 503 | `OBJECT_STORAGE_ERROR` | object storage 실패 | upload/read/delete |
| 503 | `METADATA_STORE_ERROR` | metadata store 실패 | upload/list/read/delete |
| 500 | `DOCUMENT_CONSISTENCY_ERROR` | object/metadata 정합성 보장 실패 | upload/read/delete |
| 500 | `INTERNAL_ERROR` | 분류되지 않은 내부 오류 | 모든 API |

매핑 구현은 [`ERRORS`](../docmesh_doc/errors.py#L11-L52)와 [`STATUS_CODES`](../docmesh_doc/errors.py#L54-L62)에 있다. 안전한 상세 문자열만 외부에 반환한다.

> 현재 생성 OpenAPI에는 FastAPI 기본 422 schema가 남을 수 있지만 런타임 request validation 계약은 `400 VALIDATION_ERROR`다. custom 오류 schema/code와 hard-delete permission도 현재 OpenAPI에 완전히 표현되지 않는다. 이 차이는 [SRS-NFR-008](srs.md#37-품질-게이트)의 알려진 gap이다.

## 9. Hosting/Python API

### API-HOST-001 — `create_application`

```python
create_application(
    sdk: dms.DefaultDocumentManagementSDK | None = None,
    *,
    config: fastapi_core.config.AppConfig | None = None,
    include_auth_router: bool = True,
) -> fastapi.FastAPI
```

- `sdk=None`: application startup에서 `dms.create_sdk_from_environment()`를 호출한다.
- `sdk=<instance>`: host/test가 제공한 SDK를 managed resource로 소유한다.
- `config=None`: `fastapi-core`의 환경 기반 `AppConfig`를 사용한다.
- `include_auth_router=True`: `/token`, `/user`를 포함한다.
- DMS resource는 이름 `dms`, required readiness check와 shutdown close를 가진다.
- 제품 오류 renderer와 DMS/FastAPI validation mapper를 등록하고 문서 router를 포함한다.

- 구현: [`docmesh_doc.application.create_application`](../docmesh_doc/application.py#L16-L41)
- 요구사항: SRS-ARC-001~006, SRS-NFR-002, 006
- 테스트: [`test_application.py`](../test_docmesh_doc/test_application.py)
- 예시: [EX-HOST-001, EX-HOST-002](examples.md#ex-host-001-기본-asgi-앱-실행)

### API-HOST-002 — ASGI app

`docmesh_doc.main:app`은 `create_application()`으로 생성된 기본 배포 entrypoint다.

- 구현: [`docmesh_doc/main.py`](../docmesh_doc/main.py)
- package 설정: [`pyproject.toml`](../pyproject.toml#L13-L14)
- 예시: [EX-HOST-001](examples.md#ex-host-001-기본-asgi-앱-실행)

`docmesh_doc.router.router`, endpoint 함수, schema/helper module은 현재 package root에서 재export되지 않는다. 안정된 Python 소비 경계는 `create_application`과 `docmesh_doc.main:app`이다.

## 10. 추적성 행렬

| API ID | 요구사항 | 구현 | 핵심 테스트 | 예시 |
| --- | --- | --- | --- | --- |
| API-AUTH-001, API-AUTH-002 | SRS-ARC-001, SEC-002~005 | `application.py:16-36` + upstream auth router | `test_application.py:58-67`, integration conftest | EX-AUTH-001~002 |
| API-DOC-001 | SRS-API-001~003, SEC-004 | `router.py:24-49` | `test_upload_api.py` | EX-DOC-001 |
| API-DOC-002 | SRS-API-004, DOM-004 | `router.py:52-59` | `test_read_api.py:19-45` | EX-DOC-002 |
| API-DOC-003 | SRS-API-005, DOM-004 | `router.py:62-67` | `test_read_api.py:11-16,81-108` | EX-DOC-003 |
| API-DOC-004 | SRS-API-006, DOM-006 | `router.py:70-76` | `test_read_api.py:67-108` | EX-DOC-004 |
| API-DOC-005 | SRS-API-007~008, NFR-001~002 | `router.py:79-94` | `test_read_api.py:48-64`, integration lifecycle | EX-DOC-005 |
| API-DOC-006, API-DOC-007 | SRS-API-009, DOM-002~003, SEC-003 | `router.py:97-107` | `test_delete_api.py` | EX-DOC-006~007 |
| API-COM-003 | SRS-API-010, OPS-005 | `errors.py:65-77` + middleware | upload/error tests | EX-ERR-001 |
| API-OPS-001, API-OPS-002 | SRS-OPS-001~004, STO-005 | `application.py:25-34` | `test_application.py:70-116` | EX-OPS-001 |
| API-HOST-001, API-HOST-002 | SRS-ARC-001~006 | `application.py`, `main.py` | `test_application.py` | EX-HOST-001~002 |
| API-DOCS-001, API-DOCS-002, API-DOCS-003, API-DOCS-004 | SRS-NFR-008 | FastAPI route assembly | 현재 직접 테스트 없음 | EX-DOCS-001 |

## 11. 현재 검증 gap

추적성은 구현 여부와 검증 누락을 함께 드러내야 한다. 현재 주요 gap은 다음과 같다.

- 문서 route의 실제 unauthenticated 401 계약 테스트
- content 성공 body/header 전체 계약 테스트
- stream iterator 예외·client disconnect close 테스트
- 실제 저장소 soft-delete lifecycle 및 권한 있는 hard-delete integration 검증
- consistency/cleanup 실패 주입 테스트
- optional degraded·timeout readiness 테스트
- OpenAPI의 400 custom error, binary response, hard-delete permission, 오류 code 문서화
- `docmesh_doc.main:app` import/startup smoke test

세부 품질 기준은 SRS-NFR-003~008을 따른다.
