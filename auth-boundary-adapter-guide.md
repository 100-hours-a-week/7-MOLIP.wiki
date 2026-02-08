# Auth 경계 어댑터 패턴

## 관련 이슈

- Epic: #163 HomePlanner 구조 리팩토링
- Related: FSD 경계 정리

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

## 관련 문서

- [FSD Store 위치 정책](fsd-store-placement-policy)
- [HomePlanner FSD 경계/승격 정리](homeplanner-fsd-boundary-spec)
