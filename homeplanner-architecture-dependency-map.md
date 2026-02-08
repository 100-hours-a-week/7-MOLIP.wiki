# HomePlanner 구조/의존성 맵

## 관련 이슈

- Epic: #163 HomePlanner 구조 리팩토링
- Sub: #172 HomePlanner 위젯화

## 목적

- HomePlanner의 레이어별 구조와 의존성 루트를 다이어그램으로 고정한다.

## 구조 다이어그램 (레이어 기준)

```mermaid
flowchart TD
  subgraph Page
    A["HomePage"]
  end

  subgraph Feature_UI
    B["HomePlanner"]
    C["HomeWeekSelector"]
    C1["WeekHeader"]
    C2["WeekdayLabels"]
    C3["WeekDateSelector"]
  end

  subgraph Feature_Model
    D["useHomePlanner"]
    E["useHomePlannerCalendar"]
    F["useHomePlannerQueries"]
  end

  subgraph Entity_Model
    F1["useDayPlanScheduleQuery"]
    F2["useQueries(weekDays prefetch)"]
    F3["useCurrentScheduleQuery"]
    G1["dayPlanQueryKeys.dayPlanSchedule"]
    G3["dayPlanQueryKeys.currentSchedule"]
  end

  subgraph Entity_API
    H1["fetchDayPlanSchedule"]
    H2["fetchCurrentSchedule"]
  end

  subgraph Shared
    S1["apiFetch"]
    S2["Endpoint"]
  end

  A --> B
  B --> C
  B --> D

  C --> C1
  C --> C2
  C --> C3

  D --> E
  D --> F

  F --> F1
  F --> F2
  F --> F3

  F1 --> G1
  F3 --> G3

  F1 --> H1
  F3 --> H2

  H1 --> S1
  H2 --> S1
  S1 --> S2
```

## useHomePlanner 의존성 루트 (레이어별)

```mermaid
flowchart TD
  subgraph Feature_Model
    A["useHomePlanner"]
    B["useHomePlannerCalendar"]
    C["useHomePlannerQueries"]
    D["useMergedTasks"]
    E["usePlannerStatus"]
  end

  subgraph Entity_Model
    Q1["useDayPlanScheduleQuery"]
    Q2["useQueries(weekDays prefetch)"]
    Q3["useCurrentScheduleQuery"]
    K1["dayPlanQueryKeys.dayPlanSchedule"]
    K2["dayPlanQueryKeys.currentSchedule"]
    M1["TaskItemModel"]
    M2["toTaskItemModelFromHomeTask"]
    S1["useHomePlanStore"]
  end

  subgraph Entity_API
    API1["fetchDayPlanSchedule"]
    API2["fetchCurrentSchedule"]
  end

  subgraph Shared
    SH1["apiFetch"]
    SH2["Endpoint"]
    SH3["AuthService"]
  end

  A --> B
  A --> C
  A --> D
  A --> E
  A --> S1

  C --> Q1
  C --> Q2
  C --> Q3

  Q1 --> K1
  Q3 --> K2

  Q1 --> API1
  Q2 --> API1
  Q3 --> API2

  API1 --> SH1
  API2 --> SH1
  SH1 --> SH2
  SH1 --> SH3

  D --> M1
  D --> M2
  E --> M1
```

### Entity 범주 정리

- `day-plan` entity
  - API: `fetchDayPlanSchedule`, `fetchCurrentSchedule`
  - Query: `useDayPlanScheduleQuery`, `useCurrentScheduleQuery`, `dayPlanQueryKeys`
  - Model: `TaskItemModel`, `toTaskItemModelFromHomeTask`, `useHomePlanStore`

## 관련 문서

- [Issue #172 PR 보고서: HomePlanner 위젯화 (1차)](homeplanner-widgetization-optimization)
- [HomePlanner 위젯화 아키텍처 의사결정(ADR)](homeplanner-widgetization-adr)
