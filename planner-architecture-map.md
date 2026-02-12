# Planner 구조/의존성 맵

기준 시점: 2026-02-12

Mermaid Live: 아래 `mermaid` 블록은 `https://mermaid.live`에 그대로 붙여 넣어 확인할 수 있다.

## 목적

- 현재 구현 기준으로 Planner(Home) 도메인 구조를 FSD 레이어 관점에서 고정한다.
- `HomePage -> HomePlanner` 조회 흐름과 `hasPlan` 주간 조회 파이프라인을 명확히 추적한다.
- 최신 조회 컨벤션(`DTO -> Entity Model -> VM -> UI`)이 코드에 반영된 지점을 문서화한다.

## A. 홈 플래너 페이지 (`HomePage` / `HomePlanner`)

### A-1) 레이어 구조

```mermaid
flowchart LR
  subgraph P["Pages"]
    P1["pages/home/HomePage.tsx"]
  end

  subgraph W["Widgets"]
    W1["widgets/stack/useStackPage"]
  end

  subgraph F["Features"]
    F1["features/home/ui/HomePlanner.tsx"]
    F2["features/home/ui/HomeWeekSelector.tsx"]
    F3["features/home/model/useHomePlanner.ts"]
    F4["features/home/model/useHomePlannerQueries.ts"]
    F5["features/home/model/useMergedTasks.ts"]
    F6["features/home/model/usePlannerStatus.ts"]
    F7["features/home/model/planPresenceViewModel.ts"]
  end

  subgraph E["Entities"]
    E1["entities/day-plan/model/useDayPlanScheduleQuery.ts"]
    E2["entities/day-plan/model/useCurrentScheduleQuery.ts"]
    E3["entities/day-plan/model/useDayPlanPeriodSchedulesQuery.ts"]
    E4["entities/day-plan/model/periodScheduleMappers.ts"]
    E5["entities/day-plan/model/periodScheduleModels.ts"]
    E6["entities/day-plan/model/taskMappers.ts"]
    E7["entities/day-plan/model/homePlan.store.ts"]
    E8["entities/day-plan/api/dayPlan.api.ts"]
    E9["entities/day-plan/api/types.ts"]
  end

  subgraph S["Shared"]
    S1["shared/api/apiFetch.ts + Endpoint.DAY_PLAN.PERIOD_SCHEDULES"]
  end

  P1 --> W1
  P1 --> F1
  F1 --> F2
  F1 --> F3
  F3 --> F4
  F3 --> F5
  F3 --> F6
  F3 --> F7
  F3 --> E6
  F3 --> E7
  F4 --> E1
  F4 --> E2
  F4 --> E3
  E3 --> E4
  E4 --> E5
  E1 --> E8
  E2 --> E8
  E3 --> E8
  E8 --> E9
  E8 --> S1
```

### A-2) 리프 트리 (파일 단위)

```mermaid
flowchart TD
  A["HomePage.tsx"]
  A --> A1["HomePlanner.tsx"]
  A --> A2["PlannerEditStackPage push"]
  A --> A3["RetroWriteStackPage push"]

  A1 --> B["useHomePlanner.ts"]
  A1 --> C["HomeWeekSelector.tsx"]
  A1 --> D["HomeTaskItem list 렌더"]

  B --> B1["useHomePlannerCalendar.ts"]
  B --> B2["useHomePlannerQueries.ts"]
  B --> B3["useMergedTasks.ts"]
  B --> B4["usePlannerStatus.ts"]
  B --> B5["toHomeWeekPlanPresenceVM"]
  B --> B6["toTaskItemModelFromHomeTask"]

  B2 --> Q1["useDayPlanScheduleQuery(date,page,size)"]
  B2 --> Q2["useCurrentScheduleQuery()"]
  B2 --> Q3["useDayPlanPeriodSchedulesQuery(startDate,endDate)"]

  Q3 --> M1["toDayPlanPeriodSchedulesModel(dto)"]
  M1 --> VM1["DayPlanPeriodSchedulesModel"]
  VM1 --> B5
  B5 --> R1["hasPlanByDate(Map)"]
  R1 --> C
```

### A-3) 조회 파이프라인 (신규 hasPlan 포함)

```mermaid
flowchart LR
  State["Page State(weekStartDate/weekEndDate)"]
  Params["Query Params"]
  Query["useDayPlanPeriodSchedulesQuery"]
  Fetch["fetchDayPlanPeriodSchedules"]
  API["GET /day-plan/period/schedules"]
  DTO["DayPlanPeriodSchedulesResponseDto"]
  Entity["DayPlanPeriodSchedulesModel"]
  VM["HomeWeekPlanPresenceVM(hasPlanByDate)"]
  UI["HomeWeekSelector/WeekDateSelector 점표시"]

  State --> Params
  Params --> Query
  Query --> Fetch
  Fetch --> API
  API --> DTO
  DTO --> Entity
  Entity --> VM
  VM --> UI
```

## B. 변경 포인트 요약

- 기존 주간 점표시 로직의 날짜별 프리패치(`useQueries + size=1`)를 제거했다.
- 기간 API 1회 조회 결과를 Entity Model로 정규화한 뒤, feature VM(`hasPlanByDate`)으로 변환해 UI에 전달한다.
- 선택 날짜(`queryDate`)는 메인 목록 응답(`totalElements`)로 최종 보정해 표시 일관성을 유지한다.
