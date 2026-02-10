# Thin BFF Proxy Structure

## 요약

- 이 프로젝트의 프록시는 별도 서버가 아니라 Next.js App Router의 Route Handler로 동작한다.
- 브라우저는 백엔드 도메인을 직접 호출하지 않고 `/api/bff/**`만 호출한다.
- BFF는 인증 판단을 하지 않고 요청/응답/쿠키를 전달하는 통로 역할만 수행한다.

## 구조 다이어그램

```mermaid
flowchart LR
    Browser["Browser (Client App)"] -->|"/api/bff/**"| NextRoute["Next.js Route Handler\napp/api/bff/[...path]/route.ts"]
    NextRoute -->|buildBackendUrl| Util["BFF Utilities\napp/api/bff/_lib.ts"]
    NextRoute -->|fetch to upstream| Backend["Backend API\nAPI_PROXY_TARGET"]
    Backend -->|"Set-Cookie / JSON / status"| NextRoute
    NextRoute -->|"Forward headers + body"| Browser
```

## 요청 처리 흐름

```mermaid
sequenceDiagram
    participant B as Browser
    participant P as /api/bff/[...path]
    participant U as Upstream Backend

    B->>P: POST /api/bff/token (credentials include)
    P->>P: buildUpstreamRequestHeaders(req.headers)
    P->>U: POST /token (Cookie/Authorization 전달)
    U-->>P: 200 + Set-Cookie + payload
    P->>P: buildClientResponseHeaders(upstream.headers)
    P-->>B: status/body/Set-Cookie 재전달
```

## 파일 책임

- `/Users/ga/IdeaProjects/7-team-temporary-fe/app/api/bff/_lib.ts`
  - 업스트림 URL 생성
  - 요청 헤더 필터링
  - 응답 헤더 및 `Set-Cookie` 전달 보존
- `/Users/ga/IdeaProjects/7-team-temporary-fe/app/api/bff/[...path]/route.ts`
  - HTTP 메서드 엔트리(`GET/POST/PUT/PATCH/DELETE/HEAD/OPTIONS`)
  - 프록시 fetch 실행
  - 업스트림 응답을 브라우저로 반환

## 동작 조건

- `NEXT_PUBLIC_API_BASE_URL=/api/bff`
- `API_PROXY_TARGET=https://<backend>/api`
- 클라이언트 fetch는 항상 상대경로(`/api/bff/...`) 사용

## 용어 설명

- 업스트림(Upstream)
  - 프록시가 요청을 "넘겨주는 최종 백엔드 서버"를 뜻한다.
  - 이 프로젝트에서는 `API_PROXY_TARGET`에 적힌 서버가 업스트림이다.
- 업스트림 URL
  - 프록시가 실제로 호출하는 백엔드 주소다.
  - 예: 브라우저가 `/api/bff/token` 호출 -> 프록시 내부에서는 `https://stg.molip.today/api/token` 같은 업스트림 URL 호출
- BFF(Thin Proxy)
  - 브라우저와 백엔드 사이의 "얇은 중계층"이다.
  - 인증 판단/비즈니스 로직 없이 요청과 응답을 전달하는 역할만 한다.
- Route Handler
  - Next.js App Router에서 서버 요청을 처리하는 파일 기반 API 엔드포인트다.
  - 이 프로젝트에서는 `app/api/bff/[...path]/route.ts`가 프록시 엔드포인트다.
- `Set-Cookie`
  - 서버가 브라우저에 쿠키를 저장/삭제하라고 지시하는 응답 헤더다.
  - 로그인/리프레시/로그아웃 시 RT 쿠키 처리에 사용된다.
- `credentials: "include"`
  - 브라우저 fetch에서 쿠키를 요청에 포함하도록 지시하는 옵션이다.
  - 프론트 호출에서 설정해야 RT 쿠키가 같이 전송된다.
- 헤더 화이트리스트(allowlist)
  - 전달이 필요한 헤더만 명시적으로 허용하는 방식이다.
  - 불필요한 헤더 전달을 줄여 보안/호환성 리스크를 낮춘다.

## 로그인/리프레시 실제 예시

### 1) 로그인 (RT 쿠키 발급)

브라우저 -> BFF 요청:

```http
POST /api/bff/token HTTP/1.1
Host: app.molip.com
Content-Type: application/json
Accept: application/json

{"email":"user@example.com","password":"Abcd1234!@"}
```

BFF -> 업스트림 요청:

```http
POST https://stg.molip.today/api/token HTTP/1.1
Content-Type: application/json
Accept: application/json
```

업스트림 -> BFF 응답:

```http
HTTP/1.1 200 OK
Set-Cookie: refreshToken=eyJ...; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=1209600
Content-Type: application/json
```

BFF -> 브라우저 응답(JSON):

```json
{
  "status": "SUCCESS",
  "message": "로그인에 성공했습니다.",
  "data": {
    "accessToken": "eyJ..."
  }
}
```

### 2) 리프레시 (RT 쿠키로 AT 재발급)

브라우저 -> BFF 요청:

```http
PUT /api/bff/token HTTP/1.1
Host: app.molip.com
Cookie: refreshToken=eyJ...
Accept: application/json
```

BFF -> 업스트림 요청:

```http
PUT https://stg.molip.today/api/token HTTP/1.1
Cookie: refreshToken=eyJ...
Accept: application/json
```

업스트림 -> BFF 응답(쿠키 갱신 가능):

```http
HTTP/1.1 200 OK
Set-Cookie: refreshToken=eyJ...new; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=1209600
Content-Type: application/json
```

BFF -> 브라우저 응답(JSON):

```json
{
  "status": "SUCCESS",
  "message": "토큰이 재발급되었습니다.",
  "data": {
    "accessToken": "eyJ...new"
  }
}
```
