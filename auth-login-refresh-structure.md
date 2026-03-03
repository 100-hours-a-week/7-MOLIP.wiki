# 로그인/토큰 갱신 구조 (BFF + 쿠키)

## 목적

- 현재 프로젝트의 로그인, 토큰 갱신, 새로고침 세션 복원 흐름을 한 문서에서 설명한다.
- 왜 `refreshToken`을 JS 상태에 저장하지 않는지와, 어떤 조건에서 복원이 실패하는지 정리한다.

## 관련 이슈 (BFF)

- Root Epic: `epic-7-frontend-proxy-root` ([V2] Frontend Proxy 도입)
- Sub Epic: `epic-7-1-proxy-foundation` ([V2] Proxy 기반/경계 설계 및 1차 적용)
- Task: `sub-epic7-1-1-cookie-header-forwarding`
- Task: `sub-epic7-1-2-auth-api-proxy-migration`
- Task: `sub-epic7-1-3-observability-rollout-guide`

## 핵심 규칙

- Access Token(AT): 클라이언트 메모리(Zustand)에 저장
- Refresh Token(RT): 브라우저 HttpOnly 쿠키로 저장
- 브라우저는 백엔드를 직접 호출하지 않고 `/api/bff/**`만 호출
- BFF는 인증 판단 없이 전달만 수행
- refresh 요청은 프론트에서 single-flight로 직렬화해 동시 다발 재발급을 막는다

## 구성 요소

- 클라이언트 API 래퍼: `/Users/ga/IdeaProjects/7-team-temporary-fe/src/shared/api/apiFetch.ts`
- 토큰 서비스: `/Users/ga/IdeaProjects/7-team-temporary-fe/src/shared/auth/auth.service.ts`
- 인증 가드: `/Users/ga/IdeaProjects/7-team-temporary-fe/src/features/auth/guard/ui/AuthRouteWatcher.tsx`
- 인증 부트스트랩: `/Users/ga/IdeaProjects/7-team-temporary-fe/app/providers.tsx`
- BFF 라우트: `/Users/ga/IdeaProjects/7-team-temporary-fe/app/api/bff/[...path]/route.ts`

## 1) 로그인 성공 흐름

```mermaid
sequenceDiagram
    participant B as "Browser"
    participant F as "BFF (/api/bff/token)"
    participant U as "Backend (/token)"
    participant S as "Zustand Auth Store"

    B->>F: "POST /api/bff/token (email, password)"
    F->>U: "POST /token"
    U-->>F: "200 + JSON(accessToken) + Set-Cookie(refreshToken)"
    F-->>B: "200 + JSON(accessToken) + Set-Cookie(refreshToken)"
    B->>S: "setAuthenticated(accessToken)"
```

설명:

- 로그인은 응답 JSON의 `accessToken`으로 즉시 성공한다.
- `refreshToken`은 JS에서 읽지 않고 브라우저가 쿠키로 관리한다.

### 프록시 기반 로그인 요청 라우팅

```mermaid
flowchart LR
    Browser["Browser (localhost:3000)"] -->|POST "/api/bff/token"| BFF["Next Route Handler\napp/api/bff/[...path]/route.ts"]
    BFF -->|buildBackendUrl + forward headers/body| Upstream["Backend API\nhttps://stg.molip.today/api/token"]
    Upstream -->|200 + Set-Cookie(refreshToken) + JSON(accessToken)| BFF
    BFF -->|status/body/headers 그대로 전달| Browser
    Browser -->|HttpOnly 쿠키 자동 저장| CookieStore["Browser Cookie Store"]
    Browser -->|accessToken 저장| Zustand["Zustand Auth Store"]
```

## 2) 새로고침 후 세션 복원 흐름

```mermaid
sequenceDiagram
    participant B as "Browser (Reload)"
    participant P as "Providers bootstrap"
    participant A as "AuthService.refresh()"
    participant F as "BFF (/api/bff/token)"
    participant U as "Backend (/token)"
    participant G as "AuthRouteWatcher"

    B->>P: "앱 시작"
    P->>A: "refresh 1회 시도"
    A->>F: "PUT /api/bff/token"
    F->>U: "PUT /token (RT 쿠키 전달)"
    U-->>F: "200 + JSON(new accessToken)"
    F-->>A: "200 + JSON(new accessToken)"
    A-->>P: "setAuthenticated(new accessToken)"
    P-->>G: "isAuthChecking=false"
    G-->>B: "리다이렉트 없이 보호 페이지 유지"
```

설명:

- 새로고침 시 메모리의 AT는 사라진다.
- 그래서 앱 시작 시 `refresh()`를 먼저 시도해 AT를 복원한다.
- 복원 중(`isAuthChecking=true`)에는 라우트 가드가 리다이렉트를 보류한다.

## 3) 401 자동 재시도 흐름

```mermaid
sequenceDiagram
    participant C1 as "Request A"
    participant C2 as "Request B"
    participant R as "AuthService.refresh()"
    participant S as "shared refreshPromise"
    participant F as "BFF (/api/bff/token)"
    participant U as "Backend (/token)"

    C1->>R: "401 후 refresh 호출"
    R->>S: "in-flight promise 생성"
    R->>F: "PUT /api/bff/token (1회)"
    C2->>R: "거의 동시에 refresh 호출"
    R->>S: "기존 promise 합류(join)"
    F->>U: "PUT /token"
    U-->>F: "200 + new accessToken"
    F-->>R: "200 + new accessToken"
    R-->>S: "resolve"
    S-->>C1: "결과 공유"
    S-->>C2: "결과 공유"
    C1->>U: "원요청 재시도"
    C2->>U: "원요청 재시도"
```

설명:

- `refreshAndRetry`는 401 시 `AuthService.refresh()`를 호출한다.
- `AuthService.refresh()`는 내부 `refreshPromise`를 공유해 동시에 여러 요청이 와도 refresh 네트워크 호출은 1회만 보낸다.
- 이 방식으로 RT 회전 시점의 레이스(이전 RT로 추가 refresh 요청이 나가는 문제)를 줄인다.
- refresh 실패 시 `clearAuth()` 후 에러를 전파하고, 가드가 최종 라우팅을 담당한다.

## 3-1) refresh single-flight 구조 (코드 레벨)

핵심 변수는 `src/shared/auth/auth.service.ts`의 아래 1개다.

- `let refreshPromise: Promise<string> | null = null`

### 상태 전이

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE: refreshPromise = null
    IDLE --> IN_FLIGHT: 첫 refresh() 호출
    IN_FLIGHT: refreshPromise = Promise<string>
    IN_FLIGHT --> IN_FLIGHT: 동시 refresh() 호출은 join
    IN_FLIGHT --> IDLE: 응답 완료 후 finally에서 null 복구
```

### 실행 흐름 (요청 관점)

```mermaid
flowchart TD
    A["보호 API 요청"] --> B{"401 발생?"}
    B -->|"아니오"| C["응답 반환"]
    B -->|"예"| D["refreshAndRetry(request)"]
    D --> E["AuthService.refresh()"]
    E --> F{"refreshPromise 존재?"}
    F -->|"없음"| G["refreshPromise 생성 + PUT /api/bff/token 1회 호출"]
    F -->|"있음"| H["기존 refreshPromise join"]
    G --> I["refresh 완료 대기"]
    H --> I
    I --> J["원요청 request() 1회 재시도"]
    J --> K{"재시도도 401?"}
    K -->|"예"| L["clearAuth() 후 에러 전파"]
    K -->|"아니오"| M["정상 응답 반환"]
```

### 코드로 보면 이렇게 동작

```ts
let refreshPromise: Promise<string> | null = null;

async function refresh() {
  if (!refreshPromise) {
    refreshPromise = (async () => {
      try {
        const res = await apiFetch<{ accessToken: string }>(Endpoint.TOKEN.REFRESH, {
          method: "PUT",
          credentials: "include",
        });
        setAuthenticated(res.accessToken);
        return res.accessToken;
      } finally {
        // 성공/실패와 무관하게 in-flight 슬롯 정리
        refreshPromise = null;
      }
    })();
  }
  // 이미 in-flight면 같은 Promise를 그대로 반환
  return refreshPromise;
}
```

### 이해 포인트 3개

1. single-flight 범위는 `refresh()` 호출에 한정된다.
2. 이미 서버로 나간 보호 API 요청 자체는 single-flight로 되감기지 않는다.
3. 그래서 refresh가 성공해도 "이미 날아간 요청의 stale 401"은 후속으로 관찰될 수 있다.

## 4) 전체 인증 플로우 (로그인/새로고침/401 재시도/로그아웃)

```mermaid
sequenceDiagram
    participant U as "User"
    participant B as "Browser"
    participant M as "Middleware"
    participant P as "Providers"
    participant G as "AuthRouteWatcher"
    participant A as "AuthService"
    participant F as "BFF (/api/bff/*)"
    participant S as "Backend (/token, protected APIs)"
    participant Z as "Auth Store (Zustand)"

    rect rgb(240,248,255)
    Note over U,Z: "1) 로그인"
    U->>B: "로그인 제출"
    B->>F: "POST /api/bff/token"
    F->>S: "POST /token"
    S-->>F: "200 + accessToken + Set-Cookie(refreshToken)"
    F-->>B: "200 + accessToken + Set-Cookie(refreshToken)"
    B->>Z: "setAuthenticated(accessToken)"
    G-->>B: "공개경로 + AT 있음 -> 홈 이동"
    end

    rect rgb(245,255,245)
    Note over U,Z: "2) 새로고침/앱 재진입"
    B->>M: "보호경로 요청"
    alt "refreshToken 쿠키 없음"
        M-->>B: "/login 리다이렉트"
    else "refreshToken 쿠키 있음"
        M-->>B: "통과"
        B->>P: "앱 부트스트랩 시작"
        P->>A: "refresh() 1회 시도"
        A->>F: "PUT /api/bff/token (credentials include)"
        F->>S: "PUT /token (RT 쿠키 검증)"
        alt "재발급 성공"
            S-->>F: "200 + new accessToken (+ Set-Cookie rotated RT)"
            F-->>A: "200"
            A->>Z: "setAuthenticated(new accessToken)"
            P->>Z: "isAuthChecking=false"
            G-->>B: "보호페이지 유지"
        else "재발급 실패 (401/503 등)"
            S-->>F: "401/503"
            F-->>A: "error"
            A->>Z: "clearAuth()"
            P->>Z: "isAuthChecking=false"
            G-->>B: "보호경로 + AT 없음 -> /login 이동"
        end
    end
    end

    rect rgb(255,248,240)
    Note over U,Z: "3) 보호 API 호출 중 401"
    par "Request A"
        B->>F: "보호 API 호출 A"
        F->>S: "A 전달"
        S-->>B: "401 (ApiError)"
        B->>A: "refreshAndRetry(A)"
    and "Request B"
        B->>F: "보호 API 호출 B"
        F->>S: "B 전달"
        S-->>B: "401 (ApiError)"
        B->>A: "refreshAndRetry(B)"
    end
    A->>A: "single-flight(refreshPromise) 체크"
    A->>F: "PUT /api/bff/token (실제 1회)"
    F->>S: "PUT /token"
    S-->>F: "200 + new accessToken"
    F-->>A: "200"
    A-->>B: "A/B 모두 refresh 결과 공유"
    B->>F: "원요청 A/B 각각 1회 재시도"
    F->>S: "재시도 전달"
    alt "재시도 성공"
        S-->>B: "200"
    else "재시도도 401"
        S-->>B: "401"
        A->>Z: "clearAuth()"
        G-->>B: "/login 이동"
    end
    end

    rect rgb(255,245,245)
    Note over U,Z: "4) 로그아웃"
    U->>B: "로그아웃 클릭"
    B->>A: "logout()"
    A->>F: "DELETE /api/bff/token"
    F->>S: "DELETE /token"
    S-->>F: "200/204 (또는 에러)"
    A->>Z: "clearAuth() (finally)"
    G-->>B: "보호경로면 /login 이동"
    end
```

## 왜 refreshToken을 저장하지 않는가

- RT는 `HttpOnly` 쿠키라 JS에서 접근/저장이 불가능하다.
- 이 제약이 보안 목적(스크립트 탈취 방지)이며 정상 동작이다.
- 프론트는 RT 값을 다루지 않고, `credentials: "include"`로 쿠키 자동 전송만 보장하면 된다.

## 자주 헷갈리는 포인트

- 네트워크 탭에서 로그인 요청의 `Response Cookies`에 RT가 보이는 것은 정상이다.
- 같은 로그인 요청의 `Request Cookies`에 RT가 없는 것도 정상이다(첫 로그인 시점).
- 복원 실패 시 먼저 확인할 값:
  - `NEXT_PUBLIC_API_BASE_URL=/api/bff`
  - `API_PROXY_TARGET` 유효성
  - 백엔드 `Set-Cookie`의 `Path`가 `/api/bff/token` 요청과 호환되는지
