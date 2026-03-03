# Planner Task/Schedule 페이지 유즈케이스 의존성 맵

작성일: 2026-03-03  
대상 이슈: #185 (Day-Plan Schedule 분리 리팩토링)

---

## 1) 목적

- `TaskBasketStackPage`, `PlannerEditStackPage`가 페이지 레이어에서 API 유즈케이스(`Endpoint`, `useApiMutation`)를 직접 가지던 문제를 개선했는지 검증한다.
- 현재 의존성 경계를 FSD 기준으로 시각화한다.

---

## 2) 결론 요약

- 개선 완료.
- `pages`는 조립/흐름 제어 중심으로 유지되고, API 유즈케이스 정의는 `features/home/model/useScheduleMutations.ts`로 이관되었다.
- `Endpoint`와 `useApiMutation` 직접 의존은 페이지에서 제거되었다.

---

## 3) 현재 의존성 맵 (After)

```mermaid
flowchart LR
  subgraph Pages
    TBSP["TaskBasketStackPage"]
    PESP["PlannerEditStackPage"]
  end

  subgraph Features
    FHM["features/home/model/useScheduleMutations"]
  end

  subgraph Entities
    DPS["entities/day-plan-schedule\n(query key / query hook / model)"]
    DP["entities/day-plan\n(plan context store)"]
  end

  subgraph Shared
    UAM["shared/query/useApiMutation"]
    EP["shared/api/Endpoint"]
  end

  TBSP -->|"useDeleteScheduleMutation\nuseAiArrangeScheduleMutation\nuseScheduleChildrenMutation"| FHM
  PESP -->|"useDeleteScheduleMutation"| FHM
  TBSP --> DPS
  PESP --> DPS
  TBSP --> DP
  PESP --> DP
  FHM --> UAM
  FHM --> EP
```

---

## 4) 코드 근거 (라인 기준)

### 4.1 Page는 feature mutation hook만 사용

- `src/pages/home/ui/TaskBasketStackPage.tsx`
  - feature hook import: line 11-17
  - mutation 사용: line 101-109
- `src/pages/home/ui/PlannerEditStackPage.tsx`
  - feature hook import: line 7-12
  - mutation 사용: line 225-227

### 4.2 API 유즈케이스는 feature model로 이동

- `src/features/home/model/useScheduleMutations.ts`
  - `Endpoint` 의존: line 1, 19, 40, 58
  - `useApiMutation` 의존: line 2, 18, 35, 57

---

## 5) 설계 판단

- page 책임:
  - 화면 조립
  - 사용자 흐름 제어(모달/시트/토스트/스택 이동)
  - query 데이터 조합
- feature/model 책임:
  - 액션 시나리오 단위 mutation 정의
  - endpoint 선택
  - 인증/재시도/invalidate 정책 연결

해당 분리는 FSD의 `pages = composition`, `features = usecase` 원칙과 일치한다.

---

## 6) 관련 기준 문서

- [homeplanner-fsd-boundary](homeplanner-fsd-boundary)
- [fsd-store-placement-policy](fsd-store-placement-policy)
- [auth-boundary-adapter-guide](auth-boundary-adapter-guide)
- [auth-login-refresh-structure](auth-login-refresh-structure)
- [proxy-structure](proxy-structure)

---

## 7) 기능 분류

본 문서는 Planner 도메인 중 **Task/Schedule 액션 시나리오 경계** 문서다.  
`TaskBasketPage`와 `EditorPlannerPage` 공통 구조 변경 근거로 관리한다.
