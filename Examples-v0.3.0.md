# 공개 API 사용 예시

[API Reference](api.md)의 모든 API ID에 대한 복사 가능한 예시다. 먼저 [설정 정의서](config.md)와 [`.env.example`](../.env.example)을 사용해 서비스를 실행한다.

## 1. 공통 준비

```bash
export BASE_URL='http://127.0.0.1:8000'
export USERNAME='<username>'
export PASSWORD='<password>'
export DOCUMENT_ID='contract-2026-0001'
```

Reverse proxy가 `/dms`로 노출하면 `BASE_URL='https://service.example.invalid/dms'`처럼 외부 prefix를 포함한다.

## 2. 인증

### `EX-AUTH-001` — `API-AUTH-001` Token 발급

```bash
TOKEN_RESPONSE="$({
  curl --fail --silent --show-error \
    --request POST "${BASE_URL}/token" \
    --header 'Content-Type: application/x-www-form-urlencoded' \
    --data-urlencode "username=${USERNAME}" \
    --data-urlencode "password=${PASSWORD}"
})"
printf '%s\n' "${TOKEN_RESPONSE}"
```

응답의 `access_token`을 JSON 도구로 읽어 이후 예시에 사용한다.

```bash
export ACCESS_TOKEN="$({
  printf '%s' "${TOKEN_RESPONSE}" | \
    python -c 'import json, sys; print(json.load(sys.stdin)["access_token"])'
})"
```

### `EX-AUTH-002` — `API-AUTH-002` 현재 사용자

```bash
curl --fail --silent --show-error \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  "${BASE_URL}/user"
```

## 3. 문서 lifecycle

예제 파일을 준비한다.

```bash
printf '%s\n' 'DocMesh example document' > /tmp/docmesh-example.txt
```

### `EX-DOC-001` — `API-DOC-001` 호출자 지정 ID 업로드

```bash
curl --fail --silent --show-error \
  --request POST "${BASE_URL}/documents" \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  --header 'X-Correlation-ID: 550e8400-e29b-41d4-a716-446655440000' \
  --form 'file=@/tmp/docmesh-example.txt;type=text/plain' \
  --form "document_id=${DOCUMENT_ID}" \
  --form-string 'metadata={"category":"contract","revision":1}' \
  --form 'checksum=sha256:example'
```

`created_by`를 form으로 보내지 않는다. 응답에는 `storage_key`가 없고 `Location` header는 생성된 metadata 경로를 가리킨다.

### `EX-DOC-002` — `API-DOC-001` 서버 생성 ID 업로드

```bash
curl --fail --silent --show-error \
  --request POST "${BASE_URL}/documents" \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  --form 'file=@/tmp/docmesh-example.txt;type=text/plain' \
  --form-string 'metadata={}'
```

### `EX-DOC-003` — `API-DOC-002` 목록, cursor, status

첫 page:

```bash
curl --fail --silent --show-error \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  "${BASE_URL}/documents?limit=25&status=available"
```

후속 page에서는 응답의 `next_cursor`와 같은 `limit`, `status`를 사용한다.

```bash
export NEXT_CURSOR='<opaque-next-cursor>'
curl --fail --silent --show-error \
  --get "${BASE_URL}/documents" \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  --data-urlencode "cursor=${NEXT_CURSOR}" \
  --data-urlencode 'limit=25' \
  --data-urlencode 'status=available'
```

### `EX-DOC-004` — `API-DOC-003` Metadata 조회

```bash
curl --fail --silent --show-error \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  "${BASE_URL}/documents/${DOCUMENT_ID}"
```

### `EX-DOC-005` — `API-DOC-004` Inline 콘텐츠

```bash
curl --fail --silent --show-error \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  --output /tmp/docmesh-inline.txt \
  "${BASE_URL}/documents/${DOCUMENT_ID}/content"
```

### `EX-DOC-006` — `API-DOC-005` Streaming download

```bash
curl --fail --silent --show-error --location \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  --output /tmp/docmesh-download.txt \
  "${BASE_URL}/documents/${DOCUMENT_ID}/download?chunk_size=65536"
```

### `EX-DOC-007` — `API-DOC-006` Soft delete

```bash
curl --fail --silent --show-error \
  --request DELETE \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  "${BASE_URL}/documents/${DOCUMENT_ID}"
```

삭제 후 단건 metadata, content, download는 `404 DOCUMENT_NOT_FOUND`다. 삭제 metadata 목록이 필요한 권한 있는 운영 흐름에서는 `GET /documents?status=deleted`를 사용한다.

### `EX-DOC-008` — `API-DOC-007` Hard delete

먼저 별도 문서를 만들고, `document:delete:hard` permission을 가진 token으로 실행한다.

```bash
export HARD_DELETE_ID='hard-delete-example'
curl --fail --silent --show-error \
  --request POST "${BASE_URL}/documents" \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  --form 'file=@/tmp/docmesh-example.txt;type=text/plain' \
  --form "document_id=${HARD_DELETE_ID}" \
  --form-string 'metadata={"purpose":"hard-delete-example"}'

curl --fail --silent --show-error \
  --request DELETE \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  "${BASE_URL}/documents/${HARD_DELETE_ID}?hard=true"
```

## 4. 운영 endpoint

### `EX-OPS-001` — `API-OPS-001` Liveness

```bash
curl --fail --silent --show-error "${BASE_URL}/health/liveness"
```

### `EX-OPS-002` — `API-OPS-002` Readiness

```bash
curl --fail --silent --show-error "${BASE_URL}/health/readiness"
```

`curl --fail`은 required dependency 실패의 `503`을 non-zero exit로 만든다. 장애 body까지 확인하려면:

```bash
curl --silent --show-error \
  --write-out '\nHTTP %{http_code}\n' \
  "${BASE_URL}/health/readiness"
```

## 5. API 문서 endpoint

### `EX-SYS-001` — `API-SYS-001` OpenAPI schema

```bash
curl --fail --silent --show-error \
  --output /tmp/docmesh-openapi.json \
  "${BASE_URL}/openapi.json"
python -m json.tool /tmp/docmesh-openapi.json > /dev/null
```

### `EX-SYS-002` — `API-SYS-002` Swagger UI

```bash
curl --fail --silent --show-error \
  --output /tmp/docmesh-swagger.html \
  "${BASE_URL}/docs"
```

### `EX-SYS-003` — `API-SYS-003` Swagger OAuth redirect

Swagger UI가 OAuth callback으로 호출하는 지원 endpoint다.

```bash
curl --fail --silent --show-error \
  --output /tmp/docmesh-oauth-redirect.html \
  "${BASE_URL}/docs/oauth2-redirect"
```

### `EX-SYS-004` — `API-SYS-004` ReDoc

```bash
curl --fail --silent --show-error \
  --output /tmp/docmesh-redoc.html \
  "${BASE_URL}/redoc"
```

## 6. Hosting

### `EX-HOST-001` — `API-HOST-001` Programmatic factory

```python
from fastapi_core.config import AppConfig

from docmesh_doc.application import create_application

app = create_application(
    config=AppConfig(root_path="/dms", token_url="/dms/token"),
    include_auth_router=True,
)
```

테스트나 embedding 환경은 준비된 `DefaultDocumentManagementSDK`와 명시적 `auth_provider`를 주입할 수 있다. production startup의 필수 저장소/인증 검증을 우회하는 용도로 사용하지 않는다.

### `EX-HOST-002` — `API-HOST-002` ASGI 실행

개발:

```bash
uv run python -m fastapi dev docmesh_doc/main.py
```

운영:

```bash
uv run python -m fastapi run docmesh_doc/main.py \
  --host 0.0.0.0 \
  --port 8000
```

설치된 package의 명시적 entrypoint:

```bash
uv run --no-project python -m fastapi run \
  --entrypoint docmesh_doc.main:app \
  --host 0.0.0.0 \
  --port 8000
```

## 7. 예상 오류

### Validation — `API-DOC-005`

```bash
curl --silent --show-error \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  --write-out '\nHTTP %{http_code}\n' \
  "${BASE_URL}/documents/${DOCUMENT_ID}/download?chunk_size=0"
```

예상 body:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request is invalid.",
    "correlation_id": "<correlation-id>"
  }
}
```

### 인증 없음 — `API-DOC-003`

```bash
curl --silent --show-error \
  --write-out '\nHTTP %{http_code}\n' \
  "${BASE_URL}/documents/${DOCUMENT_ID}"
```

예상 status는 `401`이다.

### Hard-delete 권한 부족 — `API-DOC-007`

```bash
curl --silent --show-error \
  --request DELETE \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  --write-out '\nHTTP %{http_code}\n' \
  "${BASE_URL}/documents/${DOCUMENT_ID}?hard=true"
```

permission이 없으면 예상 status는 `403`이다.

### Not found — `API-DOC-003`

```bash
curl --silent --show-error \
  --oauth2-bearer "${ACCESS_TOKEN}" \
  --write-out '\nHTTP %{http_code}\n' \
  "${BASE_URL}/documents/does-not-exist"
```

```json
{
  "error": {
    "code": "DOCUMENT_NOT_FOUND",
    "message": "Document was not found.",
    "correlation_id": "<correlation-id>"
  }
}
```

## 8. 역추적 행렬

| API ID | 예시 |
| --- | --- |
| `API-AUTH-001` | `EX-AUTH-001` |
| `API-AUTH-002` | `EX-AUTH-002` |
| `API-DOC-001` | `EX-DOC-001`, `EX-DOC-002` |
| `API-DOC-002` | `EX-DOC-003` |
| `API-DOC-003` | `EX-DOC-004` |
| `API-DOC-004` | `EX-DOC-005` |
| `API-DOC-005` | `EX-DOC-006` |
| `API-DOC-006` | `EX-DOC-007` |
| `API-DOC-007` | `EX-DOC-008` |
| `API-OPS-001` | `EX-OPS-001` |
| `API-OPS-002` | `EX-OPS-002` |
| `API-SYS-001` | `EX-SYS-001` |
| `API-SYS-002` | `EX-SYS-002` |
| `API-SYS-003` | `EX-SYS-003` |
| `API-SYS-004` | `EX-SYS-004` |
| `API-HOST-001` | `EX-HOST-001` |
| `API-HOST-002` | `EX-HOST-002` |
