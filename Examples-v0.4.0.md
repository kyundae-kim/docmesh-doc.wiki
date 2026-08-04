# 공개 API 사용 예시 v0.4.0

[[API-Reference-v0.4.0]]의 모든 `API-*` 계약을 호출할 수 있는 복사 가능한 예시다. 아래 순서대로 실행하면 업로드한 문서를 목록·조회·streaming·삭제까지 확인할 수 있다.

> 이 문서는 실제 credential을 포함하지 않는다. `<...>` placeholder를 배포 환경의 값으로 바꾼다.
>
> `ROOT_PATH=/dms`인 reverse proxy 환경에서는 `BASE_URL`에 외부 prefix를 포함한다.

## 1. 공통 준비

### 1.1 실행 환경과 URL

```bash
export BASE_URL='http://127.0.0.1:8000'
export USERNAME='<username>'
export PASSWORD='<password>'
export DOCUMENT_ID='contract-2026-0001'
export CORRELATION_ID='550e8400-e29b-41d4-a716-446655440000'
```

예시 서버의 metadata/object/auth 설정은 source repository의 `.env.example`와 `docs/config.md`를 기준으로 주입한다. `.env` 파일을 만들기만 해서는 자동으로 로드되지 않는다.

### 1.2 테스트 문서 준비

```bash
printf '%s\n' 'DocMesh example document' > /tmp/docmesh-example.txt
```

아래 예시는 같은 shell에서 순서대로 실행하는 흐름이다. 다른 순서로 실행할 경우 `DOCUMENT_ID`가 실제 존재하는 문서를 가리키도록 바꾼다.

## 2. 인증 API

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

응답 shape는 다음과 같다.

```json
{
  "access_token": "<access-token>",
  "refresh_token": null,
  "token_type": "bearer"
}
```

이후 document API에 사용할 token을 추출한다.

```bash
export ACCESS_TOKEN="$({
  printf '%s' "${TOKEN_RESPONSE}" | \
    python -c 'import json, sys; print(json.load(sys.stdin)["access_token"])'
})"
```

`username` 또는 `password`가 없거나 `grant_type`이 `password`가 아니면 runtime response는 `400 VALIDATION_ERROR`다. provider 인증 실패는 `401`이다.

### `EX-AUTH-002` — `API-AUTH-002` 현재 사용자

```bash
curl --fail --silent --show-error \
  --header "Authorization: Bearer ${ACCESS_TOKEN}" \
  "${BASE_URL}/user"
```

응답에는 `sub`, `username`, `roles`, `scopes`와 provider claim에 따른 `email`, `name`이 포함된다.

## 3. 문서 lifecycle API

### `EX-DOC-001` — `API-DOC-001` 호출자 지정 ID 업로드

```bash
curl --fail --silent --show-error \
  --request POST "${BASE_URL}/documents" \
  --header "Authorization: Bearer ${ACCESS_TOKEN}" \
  --header "X-Correlation-ID: ${CORRELATION_ID}" \
  --form 'file=@/tmp/docmesh-example.txt;type=text/plain' \
  --form "document_id=${DOCUMENT_ID}" \
  --form-string 'metadata={"category":"contract","revision":1}'
```

성공 status는 `201`이며 `Location: /documents/${DOCUMENT_ID}`와 공개 metadata response를 반환한다. `created_by`는 form field로 보내지 않고 token의 subject에서 결정된다. `checksum` form field도 보내지 않는다. 내부 `storage_key`는 response에 없다.

### `EX-DOC-002` — `API-DOC-001` 서버 생성 ID 업로드

```bash
GENERATED_RESPONSE="$({
  curl --fail --silent --show-error \
    --request POST "${BASE_URL}/documents" \
    --header "Authorization: Bearer ${ACCESS_TOKEN}" \
    --form 'file=@/tmp/docmesh-example.txt;type=text/plain' \
    --form-string 'metadata={}'
})"
printf '%s\n' "${GENERATED_RESPONSE}"
export GENERATED_DOCUMENT_ID="$({
  printf '%s' "${GENERATED_RESPONSE}" | \
    python -c 'import json, sys; print(json.load(sys.stdin)["document_id"])'
})"
```

`document_id`를 생략하거나 빈 문자열로 보내면 SDK가 충돌 없는 ID를 생성한다.

### `EX-DOC-003` — `API-DOC-002` 목록과 cursor page

첫 page에서는 `cursor`를 생략한다.

```bash
LIST_RESPONSE="$({
  curl --fail --silent --show-error \
    --header "Authorization: Bearer ${ACCESS_TOKEN}" \
    --get "${BASE_URL}/documents" \
    --data-urlencode 'limit=25' \
    --data-urlencode 'status=available'
})"
printf '%s\n' "${LIST_RESPONSE}"
export NEXT_CURSOR="$({
  printf '%s' "${LIST_RESPONSE}" | \
    python -c 'import json, sys; print(json.load(sys.stdin).get("next_cursor") or "")'
})"
```

`NEXT_CURSOR`가 비어 있지 않으면 같은 `limit`과 `status`를 유지해 다음 page를 조회한다.

```bash
if [ -n "${NEXT_CURSOR}" ]; then
  curl --fail --silent --show-error \
    --header "Authorization: Bearer ${ACCESS_TOKEN}" \
    --get "${BASE_URL}/documents" \
    --data-urlencode "cursor=${NEXT_CURSOR}" \
    --data-urlencode 'limit=25' \
    --data-urlencode 'status=available'
fi
```

cursor는 opaque 값으로 해석하거나 수정하지 않는다. `limit`은 `1`~`1000`이고, `status`는 `uploaded`, `available`, `deleting`, `deleted`, `failed` 중 하나다.

### `EX-DOC-004` — `API-DOC-003` Metadata 조회

```bash
curl --fail --silent --show-error \
  --header "Authorization: Bearer ${ACCESS_TOKEN}" \
  "${BASE_URL}/documents/${DOCUMENT_ID}"
```

공개 response에는 `document_id`, filename, content type/size, status, timestamps, creator, checksum, user metadata가 포함되며 `storage_key`는 포함되지 않는다.

### `EX-DOC-005` — `API-DOC-004` Inline 콘텐츠

```bash
curl --fail --silent --show-error \
  --header "Authorization: Bearer ${ACCESS_TOKEN}" \
  --output /tmp/docmesh-inline.txt \
  "${BASE_URL}/documents/${DOCUMENT_ID}/content"
```

응답은 저장된 content type과 `Content-Length`를 유지하고 `Content-Disposition: inline`을 사용한다. stream은 정상 완료·producer 오류·client disconnect에서 닫힌다.

### `EX-DOC-006` — `API-DOC-005` Attachment streaming download

```bash
curl --fail --silent --show-error --location \
  --header "Authorization: Bearer ${ACCESS_TOKEN}" \
  --output /tmp/docmesh-download.txt \
  "${BASE_URL}/documents/${DOCUMENT_ID}/download?chunk_size=65536"
```

`chunk_size`는 1~8388608 범위에서 지정한다. 지정하지 않으면 65536 bytes를 사용하고, 범위를 벗어나면 `400 VALIDATION_ERROR`다.

### `EX-DOC-007` — `API-DOC-006` Soft delete

```bash
curl --fail --silent --show-error \
  --request DELETE \
  --header "Authorization: Bearer ${ACCESS_TOKEN}" \
  "${BASE_URL}/documents/${DOCUMENT_ID}"
```

성공 response의 `hard_deleted`는 `false`다. object는 삭제되고 metadata는 `deleted` 상태로 보존된다. 이후 단건 metadata/content/download는 `404 DOCUMENT_NOT_FOUND`이고, 삭제 metadata를 목록으로 확인하려면 다음과 같이 명시적 status filter를 사용한다.

```bash
curl --fail --silent --show-error \
  --header "Authorization: Bearer ${ACCESS_TOKEN}" \
  --get "${BASE_URL}/documents" \
  --data-urlencode 'status=deleted' \
  --data-urlencode 'limit=100'
```

### `EX-DOC-008` — `API-DOC-007` Hard delete

hard delete에는 `document:delete:hard` permission이 있는 token이 필요하다. soft-deleted 문서와 구분되는 별도 document를 먼저 만든다.

```bash
export HARD_DELETE_TOKEN='<token-with-document:delete:hard>'
export HARD_DELETE_ID='hard-delete-example'

curl --fail --silent --show-error \
  --request POST "${BASE_URL}/documents" \
  --header "Authorization: Bearer ${HARD_DELETE_TOKEN}" \
  --form 'file=@/tmp/docmesh-example.txt;type=text/plain' \
  --form "document_id=${HARD_DELETE_ID}" \
  --form-string 'metadata={"purpose":"hard-delete-example"}'

curl --fail --silent --show-error \
  --request DELETE \
  --header "Authorization: Bearer ${HARD_DELETE_TOKEN}" \
  "${BASE_URL}/documents/${HARD_DELETE_ID}?hard=true"
```

permission이 없으면 `403 FORBIDDEN`이며 SDK delete는 호출되지 않는다. 성공 response의 `hard_deleted`는 `true`다.

## 4. 오류 동작 예시

### `EX-ERR-001` — `API-DOC-005` 잘못된 chunk size

`--fail`을 사용하지 않아 오류 envelope를 확인한다.

```bash
curl --silent --show-error \
  --header "Authorization: Bearer ${ACCESS_TOKEN}" \
  --header "X-Correlation-ID: ${CORRELATION_ID}" \
  --write-out '\nHTTP %{http_code}\n' \
  "${BASE_URL}/documents/${DOCUMENT_ID}/download?chunk_size=0"
```

예상 response:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request is invalid.",
    "correlation_id": "550e8400-e29b-41d4-a716-446655440000"
  }
}
```

### `EX-ERR-002` — `API-DOC-003` 인증 없이 metadata 조회

```bash
curl --silent --show-error \
  --write-out '\nHTTP %{http_code}\n' \
  "${BASE_URL}/documents/${DOCUMENT_ID}"
```

예상 status는 `401`이고 response code는 `UNAUTHENTICATED`다.

### `EX-ERR-003` — `API-DOC-007` hard-delete permission 부족

```bash
curl --silent --show-error \
  --request DELETE \
  --header "Authorization: Bearer ${ACCESS_TOKEN}" \
  --write-out '\nHTTP %{http_code}\n' \
  "${BASE_URL}/documents/${DOCUMENT_ID}?hard=true"
```

`ACCESS_TOKEN`에 `document:delete:hard`가 없으면 예상 status는 `403`이며 document는 삭제되지 않는다.

## 5. 운영 endpoint

### `EX-OPS-001` — `API-OPS-001` Liveness

```bash
curl --fail --silent --show-error "${BASE_URL}/health/liveness"
```

정상 process는 `200`과 `{"status":"ok",...}`를 반환한다. 저장소 장애는 liveness 결과가 아니라 readiness에서 확인한다.

### `EX-OPS-002` — `API-OPS-002` Readiness

정상 상태 확인:

```bash
curl --fail --silent --show-error "${BASE_URL}/health/readiness"
```

required dependency 장애의 `503` body까지 확인하려면 `--fail`을 생략한다.

```bash
curl --silent --show-error \
  --write-out '\nHTTP %{http_code}\n' \
  "${BASE_URL}/health/readiness"
```

정상은 `status=ok`, optional failure는 `status=degraded`, required DMS health failure 또는 overall timeout은 `503`과 `status=error`다.

## 6. API 문서 endpoint

### `EX-SYS-001` — `API-SYS-001` OpenAPI schema

```bash
curl --fail --silent --show-error \
  --output /tmp/docmesh-openapi.json \
  "${BASE_URL}/openapi.json"
python -m json.tool /tmp/docmesh-openapi.json > /dev/null
```

`openapi.json`의 `paths`에는 `/token`, `/user`, document route와 health route가 포함되지만 `/openapi.json`, `/docs`, `/docs/oauth2-redirect`, `/redoc` 자신은 포함되지 않는다.

### `EX-SYS-002` — `API-SYS-002` Swagger UI

```bash
curl --fail --silent --show-error \
  --output /tmp/docmesh-swagger.html \
  "${BASE_URL}/docs"
```

### `EX-SYS-003` — `API-SYS-003` Swagger OAuth redirect

Swagger UI가 OAuth callback으로 사용하는 지원 endpoint다.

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

## 7. Hosting API

### `EX-HOST-001` — `API-HOST-001` Programmatic factory

```python
from fastapi_core.config import AppConfig

from docmesh_doc.application import create_application

app = create_application(
    config=AppConfig(root_path="/dms", token_url="/dms/token"),
    include_auth_router=True,
)
```

`create_application()`은 DMS `DomainModule`, required managed resource, health, auth(선택), 오류 renderer를 조립한다. `sdk`를 주입하면 test/embedding에서 host-owned SDK를 사용할 수 있지만 shutdown lifecycle 소유권도 application으로 넘어간다. production 필수 저장소와 인증 검증을 생략하기 위한 우회로로 사용하지 않는다.

### `EX-HOST-002` — `API-HOST-002` ASGI 실행

개발 서버:

```bash
uv run python -m fastapi dev docmesh_doc/main.py
```

운영 서버:

```bash
uv run python -m fastapi run docmesh_doc/main.py \
  --host 0.0.0.0 \
  --port 8000
```

설치된 package의 명시적 ASGI symbol:

```bash
uv run --no-project python -m fastapi run \
  --entrypoint docmesh_doc.main:app \
  --host 0.0.0.0 \
  --port 8000
```

## 8. 역추적 행렬

아래 행렬은 API 문서의 모든 `API-*` ID를 한 행씩 열거한다. 각 `EX-*` ID는 이 문서에서 정의된 heading이다.

| API ID | Example ID |
| --- | --- |
| `API-AUTH-001` | `EX-AUTH-001` |
| `API-AUTH-002` | `EX-AUTH-002` |
| `API-DOC-001` | `EX-DOC-001`, `EX-DOC-002` |
| `API-DOC-002` | `EX-DOC-003` |
| `API-DOC-003` | `EX-DOC-004`, `EX-ERR-002` |
| `API-DOC-004` | `EX-DOC-005` |
| `API-DOC-005` | `EX-DOC-006`, `EX-ERR-001` |
| `API-DOC-006` | `EX-DOC-007` |
| `API-DOC-007` | `EX-DOC-008`, `EX-ERR-003` |
| `API-OPS-001` | `EX-OPS-001` |
| `API-OPS-002` | `EX-OPS-002` |
| `API-SYS-001` | `EX-SYS-001` |
| `API-SYS-002` | `EX-SYS-002` |
| `API-SYS-003` | `EX-SYS-003` |
| `API-SYS-004` | `EX-SYS-004` |
| `API-HOST-001` | `EX-HOST-001` |
| `API-HOST-002` | `EX-HOST-002` |

## 9. 실행 전 확인

- `BASE_URL`이 reverse proxy의 외부 `ROOT_PATH`를 포함하는지 확인한다.
- token의 scope/role에 따라 `/user`와 hard delete 결과가 달라진다.
- `POSTGRES_DSN`은 설정하지 않고 개별 `POSTGRES_*` 필드를 사용한다.
- MinIO는 PostgreSQL 또는 SQLite 선택과 관계없이 필요하다.
- `curl --fail`은 `400`, `401`, `403`, `404`, `503` response를 shell 오류로 만들므로 오류 envelope를 확인하는 예시에서는 `--fail`을 생략한다.
