# HomePlanner API 리팩토링(EPIC-2 / sub-epic2-1)

## 관련 이슈

- Epic: #163 HomePlanner 구조 리팩토링
- Sub: #170 HomePlanner API 정리 및 위젯화 준비

## 목적

- `HomePlanner`의 props 계약을 실제 사용 기준으로 최소화한다.
- UI 컴포넌트에 몰려 있던 **조회/파생/캐시/매핑 책임**을 model 훅으로 이동해 유지보수성을 높인다.
- “지금 할 일(current schedule)” 조회처럼 UI에서 직접 호출하던 API를 model/api로 분리해 경계를 명확히 한다.

---

## 관련 문서

- [HomePlanner FSD 경계/승격 정리](./homeplanner-fsd-boundary.md)
- [HomePlanner 호출부/로그 정리 보고서 (Issue #171)](./homeplanner-callsite-logs-refactor.md)

---

## 배경(기존 문제)

- `HomePage`는 `<HomePlanner onOpenPlannerEdit refreshKey />` 형태로 호출했지만, `onOpenPlannerEdit`는 `HomePlanner`에서 실제로 사용되지 않아 **API 계약이 깨진 상태**였다.
- `HomePlanner` 단일 파일에 다음 책임이 과도하게 집중되어 있었다.
  - 일정 목록 조회/주간 프리패치(week plan queries)
  - “지금 할 일(current schedule)” 조회(직접 `apiFetch`)
  - DTO → ViewModel 매핑(`toTaskItemModelFromHomeTask`)
  - pagination/merge용 로컬 캐시(`fetchedTasks`, `currentPage`, `totalPages`)
  - 완료 토글용 로컬 상태(`completionOverrides`)
  - `refreshKey` 기반 invalidate/refetch

---

## 변경 요약(무엇을 했나)

- `HomePlanner`를 “렌더 중심”으로 두고, 데이터/파생 상태를 `useHomePlanner`로 이동했다.
- `HomePlanner` props에서 미사용 prop(`onOpenPlannerEdit`)을 제거하고 `refreshKey`만 남겼다.
- “지금 할 일” 조회를 model 훅으로 분리했다.
  - API 함수: `fetchCurrentSchedule`
  - query 훅: `useCurrentScheduleQuery`
- `HomePage`의 `HomePlanner` 호출부를 단순화했다.

---

## 구조(전/후)

### 기존

```mermaid
flowchart TB
  HomePage -->|"props: onOpenPlannerEdit, refreshKey"| HomePlanner
  HomePlanner -->|"local state + queries"| LocalState["UI 내부 로컬 상태/쿼리"]
  HomePlanner -->|"direct apiFetch"| SharedApi["shared/api"]
  HomePlanner -->|"task mapper"| TaskMapper["entities/day-plan/model/taskMappers.ts"]
  HomePlanner -->|"unused prop"| DeadProp["onOpenPlannerEdit (dead)"]
```

### 변경 후

```mermaid
flowchart TB
  HomePage -->|"props: refreshKey"| HomePlanner
  HomePlanner -->|"data/derived state"| UseHomePlanner["features/home/model/useHomePlanner.ts"]
  UseHomePlanner -->|"list query"| DayPlanQuery["useDayPlanScheduleQuery"]
  UseHomePlanner -->|"week prefetch"| WeekQueries["useQueries(dayPlanSchedule(date,1,1))"]
  UseHomePlanner -->|"current schedule"| UseCurrent["useCurrentScheduleQuery"]
  UseCurrent -->|"api"| FetchCurrent["fetchCurrentSchedule (dayPlan.api.ts)"]
  UseHomePlanner -->|"mapper"| TaskMapper["entities/day-plan/model/taskMappers.ts"]
  UseHomePlanner -->|"completionOverrides (local)"| Completion["Map<number, boolean>"]
  HomePlanner -->|"render only"| HomePlanner
```

---

## 변경 상세

### 1) props 계약 정리

- 제거: `onOpenPlannerEdit` (미사용)
- 유지: `refreshKey?: number` (복귀 시점 invalidate/refetch 트리거로 아직 사용 중)

### 2) “지금 할 일” 조회 경로 분리

- 기존: `HomePlanner` UI에서 `apiFetch(Endpoint.SCHEDULE.BASE, ...)` 직접 호출
- 변경:
- `src/entities/day-plan/api/dayPlan.api.ts`에 `fetchCurrentSchedule` 이동
- `src/entities/day-plan/model/useCurrentScheduleQuery.ts`에서 `dayPlanQueryKeys.currentSchedule()`로 조회
  - `useHomePlanner`가 해당 훅을 사용하고, UI는 결과만 렌더

### 3) UI → model로 책임 이동

- 조회/파생/상태를 `useHomePlanner`로 모으고 `HomePlanner`는 UI 렌더만 담당하도록 정리
- `completionOverrides`는 “화면 단위 로컬 상태”로 유지(스토어로 올리지 않음)

---

## 변경된 파일

- `src/pages/home/HomePage.tsx`
- `src/features/home/ui/HomePlanner.tsx`
- `src/features/home/model/useHomePlanner.ts`
- `src/entities/day-plan/model/useCurrentScheduleQuery.ts`
- `src/entities/day-plan/api/dayPlan.api.ts`
- `src/entities/day-plan/api/index.ts`

---

## 후속 작업(다음 단계)

- 로그/호출부 정리: `sub-epic2-2-callsite-logs`
- pagination/merge 로컬 캐시 구조 단순화(예: infinite query 일원화) → “mutation 캐시 정합성”으로 전환하기 위한 기반 작업
