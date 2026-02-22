# FSD Store 위치 정책

## 관련 이슈

- Epic: #163 HomePlanner 구조 리팩토링
- Related: #172 HomePlanner 위젯화(경계/승격 정리)

## 목적

- store를 `shared / entities / features` 어디에 둘지 일관된 기준을 정의한다.
- 재사용 범위가 아니라 도메인 책임 기준으로 위치를 결정한다.

## Store 위치 기준 (FSD)

### 결론 요약

> “여러 곳에서 쓰인다”는 이유만으로 store를 `shared`로 내리면 안 된다.  
> store의 위치는 **재사용 범위가 아니라 ‘책임과 의미’**로 결정한다.

### FSD 기준 질문

> 이 store가 **“무엇”에 대한 상태인가?**

| 레이어        | 의미                         |
| ------------- | ---------------------------- |
| shared        | 도메인 의미가 없는 순수 도구 |
| entities      | 특정 도메인의 상태와 규칙    |
| features      | 유스케이스 단위 상태         |
| widgets/pages | 조합만 담당                  |

### shared store 허용 조건

아래를 **모두 만족**해야 한다.

- 특정 도메인(Planner/User/Task 등)에 속하지 않음
- 비즈니스 규칙이 없음
- UI 보조 상태 수준
- 이름만 봐도 도메인이 떠오르지 않음

예시:

```ts
// shared/store/useModalStore.ts
{
  isOpen: boolean;
  open();
  close();
}
```

```ts
// shared/store/useViewportStore.ts
{
  width: number;
  height: number;
}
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

## 관련 문서

- [FSD 경계 규칙 (공통)](homeplanner-fsd-boundary)
- [Auth 경계 어댑터 패턴](auth-boundary-adapter-guide)
