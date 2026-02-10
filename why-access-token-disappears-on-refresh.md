# 새로고침 시 Access Token이 사라지는 이유

## 한 줄 요약

- 현재 프로젝트의 Access Token(AT)은 메모리(Zustand)에 저장되므로, 새로고침 시 브라우저가 JS 실행 환경을 다시 만들 때 함께 초기화된다.

## 페이지 컨텍스트란?

- "현재 탭에서 실행 중인 웹앱의 런타임 환경"을 의미한다.
- 포함 항목:
  - React 컴포넌트 상태
  - Zustand 같은 메모리 스토어 상태
  - 이벤트 핸들러/런타임 변수
- 새로고침 시 이 컨텍스트는 폐기되고 새로 생성된다.

## 왜 AT만 사라지고 RT는 남는가

- AT 저장 위치: 메모리(Zustand) -> 새로고침 시 초기화
- RT 저장 위치: 브라우저 쿠키 저장소(HttpOnly) -> 새로고침 후에도 유지

```mermaid
flowchart LR
    Reload["브라우저 새로고침"] --> RuntimeReset["JS 런타임/페이지 컨텍스트 재생성"]
    RuntimeReset --> ATLost["AT(메모리) 초기화"]
    Reload --> CookiePersist["RT(HttpOnly 쿠키) 유지"]
    CookiePersist --> Refresh["PUT /api/bff/token (refresh)"]
    Refresh --> Reissue["새 AT 재발급"]
```

## 현재 프로젝트의 복원 전략

1. 앱 시작 시 `AuthService.refresh()` 1회 호출
2. 복원 중(`isAuthChecking=true`)에는 라우트 리다이렉트 보류
3. refresh 성공 시 새 AT를 Zustand에 저장
4. 이후 보호 API 요청 진행

관련 파일:

- `/Users/ga/IdeaProjects/7-team-temporary-fe/src/shared/auth/auth.service.ts`
- `/Users/ga/IdeaProjects/7-team-temporary-fe/app/providers.tsx`
- `/Users/ga/IdeaProjects/7-team-temporary-fe/src/features/auth/guard/ui/AuthRouteWatcher.tsx`

## 자주 묻는 질문

- Q. AT를 localStorage에 저장하면 안 사라지지 않나?
  - A. 기술적으로 가능하지만 XSS 공격면이 커져 보안 리스크가 증가한다. 현재 구조는 보안 우선으로 AT를 메모리에 유지한다.

- Q. refresh가 실패하면?
  - A. 401 상태 유지 후 로그인 페이지로 이동한다. 이 경우 보통 RT 만료/폐기/백엔드 검증 실패를 확인해야 한다.
