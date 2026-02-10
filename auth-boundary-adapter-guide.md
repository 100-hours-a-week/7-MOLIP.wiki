# Auth 경계 어댑터 패턴

## 관련 이슈

- Root Epic: `epic-7-frontend-thin-bff-root` ([V2] Frontend Thin BFF 도입)
- Sub Epic: `epic-7-1-thin-bff-foundation` ([V2] Thin BFF 기반/경계 설계 및 1차 적용)
- Task: `sub-epic7-1-1-cookie-header-forwarding`
- Task: `sub-epic7-1-2-auth-api-proxy-migration`
- Task: `sub-epic7-1-3-observability-rollout-guide`

## 목적

- `shared` 레이어가 `entities/user`에 직접 의존하지 않도록 auth 경계 패턴을 정리한다.

## 사례: shared/auth store 위치 문제

### 결론

`auth.store.ts`가 `shared`에 있는 구조는 **의미적으로 애매하고 위험**하다.  
현재 구조에서는 `entities/user`로 옮기는 것이 더 자연스럽다.

### 왜 shared가 아니냐

`auth.store`가 보통 들고 있는 상태:

- accessToken / refreshToken
- isAuthenticated
- userId / userRole

→ 이는 **사용자(user) 도메인의 상태**다.  
즉 “auth = user 상태의 일부”로 보는 게 맞다.

### shared로 두면 생기는 문제

- **도메인 경계 붕괴**: auth와 user 상태가 분리되어 동기화 비용 증가
- **전역 접근 위험**: 어떤 도메인도 auth 상태에 직접 접근 가능
- **리렌더 확산**: unrelated 화면이 auth 상태 변화에 반응

### 권장 구조

```text
entities/
  user/
    model/
      user.store.ts        ← user + auth 상태
      user.selectors.ts
    api/
      auth.api.ts
```

shared에는 **도메인 의미 없는 UI 보조 store**만 둔다.

```text
shared/
  store/ui/
    useModalStore
    useBottomSheetStore
```

### 체크 포인트

- store 이름에 도메인 단어가 들어가면 shared 금지
- 비즈니스 규칙이 있으면 shared 금지

## 토큰 재발급 시 쿠키 전송 규칙

- 이 프로젝트의 RT(refreshToken)는 HttpOnly 쿠키로만 관리한다.
- 프론트는 RT 값을 직접 읽거나 저장하지 않는다.
- 토큰 재발급(`PUT /api/bff/token`) 요청 시 브라우저가 쿠키를 자동 첨부하도록 `credentials: "include"`를 사용한다.
- 즉, 재발급 성공 조건은 "프론트 메모리 상태"가 아니라 "요청에 RT 쿠키가 실제 전송되는지"에 달려 있다.

```mermaid
flowchart LR
    Req["401 발생한 보호 API 요청"] --> Refresh["AuthService.refresh()"]
    Refresh --> Fetch["PUT /api/bff/token + credentials include"]
    Fetch --> Cookie["Browser가 refreshToken 쿠키 자동 첨부"]
    Cookie --> Reissue["서버가 새 accessToken 재발급"]
```

## 관련 문서

- [FSD Store 위치 정책](fsd-store-placement-policy)
- [FSD 경계 규칙 (공통)](homeplanner-fsd-boundary)
- [로그인/토큰 갱신 구조 (BFF + 쿠키)](auth-login-refresh-structure)
- [새로고침 시 Access Token이 사라지는 이유](why-access-token-disappears-on-refresh)
