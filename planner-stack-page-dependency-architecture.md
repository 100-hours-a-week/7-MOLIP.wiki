# Planner Stack Page 의존성/FSD 구조 정리

작성일: 2026-03-03  
대상 범위: `HomePage` -> `PlannerEditStackPage` -> `TaskBasketStackPage`

---

## 1. 문서 목적

- Home 탭에서 Planner 관련 Stack Page들이 어떤 순서로 의존/호출되는지 정리한다.
- FSD 아키텍처 기준으로 각 페이지의 책임(조립/시나리오/데이터 접근)을 코드 레벨에서 명확히 구분한다.

---

## 2. Stack Page 호출 체인

```mermaid
flowchart LR
  A["AppShellPage"] --> B["HomePage"]
  B --> C["PlannerEditStackPage"]
  C --> D["TaskBasketStackPage"]
```

코드 근거:
- `AppShellPage` -> `HomePage`: `src/pages/app-shell/AppShellPage.tsx:92`
- `HomePage` -> `PlannerEditStackPage`: `src/pages/home/HomePage.tsx:20-22`
- `PlannerEditStackPage` -> `TaskBasketStackPage`: `src/pages/home/ui/PlannerEditStackPage.tsx:165-167`

---

## 3. FSD 기준 페이지 책임

### 3.1 AppShellPage

- 레이어: `pages/app-shell`
- 책임:
  - 탭/스택 루트 조립
  - 각 도메인 페이지(Home/Retro/Room/Profile) 렌더 스위칭
- 특징:
  - 비즈니스 데이터 로직 없음
  - `widgets` 조합 중심

### 3.2 HomePage

- 레이어: `pages/home`
- 책임:
  - Home 위젯 조립
  - FAB 액션에 따른 Stack push 트리거
  - 회고 작성 가능 여부(reflection status) 게이트
- 특징:
  - 화면 단위 조립 + 내비게이션 트리거
  - 세부 유스케이스는 하위 StackPage로 위임

### 3.3 PlannerEditStackPage

- 레이어: `pages/home/ui`
- 책임:
  - 플래너 편집 시나리오 조립
  - 드래그/리사이즈/삭제/낙관적 캐시 처리 orchestration
  - TaskBasketStackPage 진입 트리거
- 특징:
  - 데이터 접근은 `entities/day-plan-schedule` query 및 `features/home` mutation hook을 조합
  - 복합 상호작용은 `widgets/planner-edit`에 위임

### 3.4 TaskBasketStackPage

- 레이어: `pages/home/ui`
- 책임:
  - TaskBasket 스택 시나리오 조립
  - Todo/AI 배치/작업 분할 플로우 연결
- 특징:
  - page는 조립 중심
  - 플로우 상태기계/로컬 UI는 `widgets/task-basket`으로 분리됨

---

## 4. TaskBasketStackPage 코드 레벨 구조

```mermaid
flowchart TB
  P["TaskBasketStackPage (page)"]

  subgraph Widgets
    W1["TaskBasketTodoSection"]
    W2["TaskBasketFlowBottomSheet"]
    W3["TaskBasketDeleteDialog"]
    W4["useTaskBasketFlow"]
  end

  subgraph Features
    F1["useAiArrangeScheduleMutation"]
    F2["useDeleteScheduleMutation"]
    F3["useScheduleChildrenMutation"]
    F4["TaskBasketAddSheet"]
  end

  subgraph Entities
    E1["useDayPlanScheduleByIdQuery"]
    E2["useHomePlanStore"]
  end

  P --> W1
  P --> W2
  P --> W3
  P --> W4
  P --> F1
  P --> F2
  P --> F3
  P --> F4
  P --> E1
  P --> E2
```

핵심 포인트:
- `page`는 "쿼리/뮤테이션 연결 + 위젯 조립" 중심
- 문자열/매직넘버 상수는 `widgets/task-basket/model/constants.ts`로 통합
- UI 조각은 `widgets/task-basket/ui/*`로 분리

---

## 5. 구조 적합성 체크

- `pages`가 `Endpoint`/`useApiMutation`를 직접 소유하지 않는다.
- 액션 유스케이스는 `features/home/model/*Mutation*`에서 관리한다.
- 엔티티 데이터는 `entities/*` query/model을 통해 조회한다.
- 페이지 로컬 UI 조각은 `widgets/*`로 분리한다.

---

## 6. 관련 기준 문서

- [homeplanner-fsd-boundary](homeplanner-fsd-boundary)
- [fsd-store-placement-policy](fsd-store-placement-policy)
- [auth-boundary-adapter-guide](auth-boundary-adapter-guide)
- [auth-login-refresh-structure](auth-login-refresh-structure)
- [proxy-structure](proxy-structure)

