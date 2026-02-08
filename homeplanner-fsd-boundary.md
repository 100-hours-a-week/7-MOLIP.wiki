# HomePlanner FSD 경계/승격 정리

## 관련 이슈

- Epic: #163 HomePlanner 구조 리팩토링
- Sub: #172 HomePlanner 위젯화(경계/승격 정리)

## 목적

- HomePlanner 리팩토링 과정에서 **entities / features / widgets 경계**를 명확히 정리한다.
- schedule/dayPlan 관련 API/타입의 **entities 승격 여부**를 결정하기 위한 근거를 남긴다.

---

## 관련 문서

- [HomePlanner API 리팩토링(EPIC-2 / sub-epic2-1)](./homeplanner-api-refactor.md)

---

## 현재 구조 요약

- UI가 `apiFetch`/query와 같은 데이터 책임을 일부 직접 수행
- `features/home` 내부에 dayPlan/schedule 관련 API/타입/쿼리키가 섞여 있음

---

## 경계 기준(요약)

### entities

- 도메인 데이터(예: schedule, dayPlan)의 **핵심 타입/쿼리/정합성 로직**
- feature/UI에 종속되지 않는 **재사용 가능한 데이터 규칙**

### features

- 사용자의 행동/유스케이스(조회/완료 토글/정렬 등)
- entities 데이터를 **어떻게 사용하는지**에 대한 흐름

### widgets

- 화면 조립(여러 feature/entity를 결합)
- 페이지 수준에서 **레이아웃/조합** 책임

---

## 승격 후보 체크리스트

- [ ] 해당 타입/쿼리가 **여러 feature에서 공통 사용**되는가?
- [ ] 도메인 규칙(검증/정합성)이 **UI와 무관하게 유지**되어야 하는가?
- [ ] API/쿼리키가 **특정 기능 흐름에 종속되지 않는가?**

**예시**  
schedule/dayPlan 관련 API/타입/쿼리키는 위 조건을 만족하면 entities 승격 대상으로 본다.

---

## HomePlanner 리팩토링 적용 가이드

- `useHomePlanner` 훅으로 UI의 데이터 책임을 이동
- `useCurrentScheduleQuery`와 같은 쿼리 훅을 model/api로 분리
- entities 승격이 확정되면:
  - 타입/쿼리키를 `entities/schedule`로 이동
  - features는 entities를 소비하는 형태로 재정렬

---

## Store 위치 기준 (FSD)

### 결론 요약

> “여러 곳에서 쓰인다”는 이유만으로 store를 `shared`로 내리면 안 된다.  
> store의 위치는 **재사용 범위가 아니라 ‘책임과 의미’**로 결정한다.

### FSD 기준 질문

> 이 store가 **“무엇”에 대한 상태인가?**

| 레이어 | 의미 |
| --- | --- |
| shared | 도메인 의미가 없는 순수 도구 |
| entities | 특정 도메인의 상태와 규칙 |
| features | 유스케이스 단위 상태 |
| widgets/pages | 조합만 담당 |

### shared store 허용 조건

아래를 **모두 만족**해야 한다.

- 특정 도메인(Planner/User/Task 등)에 속하지 않음
- 비즈니스 규칙이 없음
- UI 보조 상태 수준
- 이름만 봐도 도메인이 떠오르지 않음

예시:

```ts
// shared/store/useModalStore.ts
{ isOpen: boolean; open(); close(); }
```

```ts
// shared/store/useViewportStore.ts
{ width: number; height: number; }
```

### “여러 곳에서 쓰이니까 shared”가 위험한 이유

- 도메인 경계 붕괴: Planner 상태가 공용 상태로 퍼짐
- 분리 비용 증가: 나중에 다시 쪼개기 어려움
- 리렌더 악화: unrelated update로 화면 전체 영향

### entity store는 정상 구조

도메인 상태를 여러 feature가 공유한다면 **entity에 있는 것이 맞다.**

```text
entities/planner/model/planner.store.ts
```

### 추천 구조 (프로젝트 기준)

```text
shared/
  store/ui/
    useModalStore
    useBottomSheetStore

entities/
  planner/
    model/
      planner.store.ts

features/
  planner-edit/
    model/
      usePlannerEditState.ts
```

### 체크리스트

- [ ] 이름에 도메인 단어가 들어간다 → ❌ shared
- [ ] 비즈니스 규칙이 있다 → ❌ shared
- [ ] UI 열림/닫힘 정도다 → ✅ shared
- [ ] 다른 도메인이 알 필요 없다 → entity/feature
- [ ] 여러 feature가 읽기만 한다 → entity

### 한 줄 정리

> store는 재사용 횟수가 아니라 **도메인 의미와 책임 위치**로 결정한다.

---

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

---

## 결정 기록 (추가)

- [ ] 승격 여부 결정일:
- [ ] 결정자:
- [ ] 근거:
