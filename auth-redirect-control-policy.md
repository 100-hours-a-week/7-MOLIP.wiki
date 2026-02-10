# Auth 리다이렉트/재발급 제어 정책

## 목적

- 인증 리다이렉트 제어 지점을 단일화해 새로고침 시 라우팅 레이스를 줄인다.
- `AT 없음 -> RT 기반 재발급 -> 복원` 플로우를 기준으로 실패/성공 시점을 명확히 분리한다.
- `"/login"` 하드코딩 이동을 API 레이어에서 제거하고 가드/미들웨어로 책임을 모은다.

## 변경 배경

- 기존에는 `apiFetch`의 401 처리에서 즉시 `window.location.assign("/login")`을 실행했다.
- 이 방식은 `refreshAndRetry` 재시도보다 먼저 화면 전환이 일어나 깜빡임/오동작을 만들 수 있었다.
- 특히 새로고침 직후 초기 쿼리에서 401이 먼저 발생하면, AT 복원 성공 전에 로그인으로 이동하는 레이스가 발생했다.

## 최종 책임 분리

### 1) Middleware (서버 경계 1차 보호)

- 파일: `middleware.ts`
- 책임:
  - `refreshToken` 쿠키가 없는 보호 경로 요청 차단
  - 로그인/회원가입 같은 공개 경로는 통과
- 비책임:
  - 공개 경로에서 홈으로 강제 이동하지 않음
  - RT 유효성 자체 판단(백엔드 검증)은 하지 않음

### 2) Auth Bootstrap + Route Watcher (클라이언트 라우팅 제어 단일 지점)

- 부트스트랩: `app/providers.tsx`
  - 앱 시작 시 `AuthService.refresh()` 1회 호출
  - 완료 시 `isAuthChecking=false`
- 가드: `src/features/auth/guard/ui/AuthRouteWatcher.tsx`
  - `isAuthChecking=true` 동안 리다이렉트 보류
  - 최종 상태에서만 라우팅 수행
    - 보호 경로 + AT 없음 -> 로그인 이동
    - 공개 경로 + AT 있음 -> 홈 이동

### 3) AuthService (401 재시도 + 최종 인증 종료)

- 파일: `src/shared/auth/auth.service.ts`
- 규칙:
  - 첫 401: `refreshAndRetry`에서 refresh 1회 시도
  - refresh 성공: 원 요청 1회 재시도
  - 재시도도 401: `clearAuth()` 후 에러 전파
  - refresh 자체 401: `refresh()` 내부에서 `clearAuth()` 후 에러 전파

### 4) apiFetch (순수 HTTP 에러 전달)

- 파일: `src/shared/api/apiFetch.ts`
- 규칙:
  - 401 포함 모든 HTTP 실패는 `ApiError`로 throw
  - 인증 상태 변경/라우팅 변경은 수행하지 않음

## 인증 경로 상수

- 파일: `src/shared/auth/auth.routes.ts`
- 목적:
  - `"/login"`, `"/sign-up"`, `"/home"` 경로 상수화
  - 미들웨어/가드가 같은 기준 함수(`isAuthPublicPath`)를 사용하도록 통일

## 시나리오별 동작

### 시나리오 A: 보호 페이지 새로고침, RT 유효

1. AT는 메모리 초기화됨
2. bootstrap refresh 성공
3. AT 저장 후 보호 페이지 유지

### 시나리오 B: 보호 페이지 새로고침, RT 없음

1. middleware가 요청 단계에서 로그인으로 리다이렉트
2. 클라이언트 가드 단계까지 가지 않음

### 시나리오 C: 보호 API 호출 중 401

1. `refreshAndRetry`가 refresh 시도
2. 성공 시 재요청
3. 재요청도 401이면 `clearAuth` 후 가드가 로그인 이동

### 시나리오 D: 로그인 페이지 진입, RT 쿠키는 있으나 무효

1. middleware는 공개 경로를 통과시킴
2. bootstrap refresh 실패 -> `clearAuth`
3. 로그인 페이지 유지(루프 없음)

## 운영 규칙

- 인증 관련 라우팅은 `AuthRouteWatcher`와 `middleware`에서만 수행한다.
- API 유틸(`apiFetch`)에서 `window.location` 직접 이동을 금지한다.
- 인증 경로 문자열은 `auth.routes.ts` 상수만 사용한다.
- BFF는 인증 판단을 하지 않고 전달 계층으로 유지한다.

## 관련 문서

- [Auth 경계 어댑터 패턴](auth-boundary-adapter-guide)
- [로그인/토큰 갱신 구조 (BFF + 쿠키)](auth-login-refresh-structure)
- [새로고침 시 Access Token이 사라지는 이유](why-access-token-disappears-on-refresh)
- [Thin BFF 프록시 구조](thin-bff-proxy-structure)
- [FSD 경계 규칙 (공통)](homeplanner-fsd-boundary)
- [FSD Store 위치 정책](fsd-store-placement-policy)
