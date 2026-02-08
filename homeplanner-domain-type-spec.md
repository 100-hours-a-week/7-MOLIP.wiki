# Home 도메인 타입 정의 정리

## 관련 이슈

- Epic: #163 HomePlanner 구조 리팩토링
- Sub: #172 HomePlanner 위젯화(도메인 타입 정리)

## 목적

Home 도메인에서 사용하는 **API DTO / ViewModel / Store 상태 / Hook 옵션** 타입을 한곳에서 정리해
타입 위치와 책임을 명확히 한다.

## 범위

- API 응답/요청 DTO
- Home/Planner 화면에서 사용하는 ViewModel
- 상태(Store) 타입
- 쿼리 훅 옵션 타입

## 1) API DTO (서버 계약)

파일: `src/entities/day-plan/api/types.ts`

주요 타입:

- `DayPlanScheduleItemDto`
  - 서버에서 내려오는 **단일 일정 아이템** 원본 DTO
- `DayPlanScheduleResponseDto`
  - 페이지네이션 응답 DTO
- `CreateDayPlanScheduleRequestDto`
  - 일정 생성 요청 DTO
- `UpdateDayPlanSchedulePatchRequestDto`
  - 일정 수정 요청 DTO
- enum 계열
  - `DayPlanScheduleStatus`, `DayPlanScheduleType`, `DayPlanScheduleAssignedBy`
  - `DayPlanScheduleAssignmentStatus`, `DayPlanScheduleDuration`, `DayPlanScheduleFilterStatus`

## 2) ViewModel / UI Model

파일: `src/entities/day-plan/model/taskModels.ts`

주요 타입:

- `PlannerScheduleResponse`
  - UI/모델 레이어에서 사용하는 **스케줄 응답 형태**
  - API DTO를 UI에 맞게 그대로 반영한 형태
- `TaskItemModel`
  - HomePlanner / 리스트 UI에서 사용하는 **정규화된 태스크 모델**
  - UI 친화적 필드(`isFixedTime`, `timeType`, `isCompleted` 등) 포함
- `EditableTaskItemModel`
  - PlannerEdit에서 사용하는 모델 (`PlannerScheduleResponse` alias)
- `ExcludedTaskItemModel`
  - 제외 목록 렌더링용 모델
- `TodoCartTaskItemModel`
  - TaskBasket(또는 todo cart) 아이템 모델

### 매핑 규칙

파일: `src/entities/day-plan/model/taskMappers.ts`

```mermaid
flowchart TD
  A["DayPlanScheduleItemDto"] --> B["PlannerScheduleResponse"]
  B --> C["TaskItemModel"]
  D["TodoCartTaskItemModel"] --> C
```

- `toTaskItemModelFromHomeTask`:
  - 스케줄 응답 -> HomePlanner용 `TaskItemModel`
- `toTaskItemModelFromTodoCart`:
  - TaskBasket 응답 -> `TaskItemModel`

## 3) Store 타입

파일: `src/entities/day-plan/model/homePlan.store.ts`

- `HomePlanState`
  - `dayPlanId`, `date`, `aiUsageRemainingCount` 보관
  - Home 화면에서 현재 DayPlan 컨텍스트를 유지

## 4) Hook 옵션 타입

파일: `src/entities/day-plan/model/useDayPlanScheduleQuery.ts`

- `UseDayPlanScheduleQueryOptions`
  - `date`, `page`, `size`, `enabled`, `staleTime`, `gcTime`,
  - `refetchOnMount`, `refetchOnWindowFocus`

파일: `src/entities/day-plan/model/useCurrentScheduleQuery.ts`

- `UseCurrentScheduleQueryOptions`
  - `enabled`, `staleTime`, `gcTime`, `refetchOnMount`, `refetchOnWindowFocus`

## 5) UI 컴포넌트 Prop 타입 (로컬 유지)

UI 컴포넌트는 대부분 **파일 내부에서 로컬 Props를 정의**하고 있다.

대표 위치:

- `src/features/home/ui/WeekHeader.tsx`
- `src/features/home/ui/WeekDateSelector.tsx`
- `src/features/home/ui/TodoList.tsx`
- `src/features/home/ui/TodoCartTaskItem.tsx`

> 정책: UI Props는 **가급적 로컬 유지**하되, 여러 곳에서 재사용되면 model 타입으로 승격한다.

## 정리 기준 (권장)

1. API DTO는 `src/entities/day-plan/api/types.ts`에만 둔다.
2. UI/비즈니스 모델은 `src/entities/day-plan/model/taskModels.ts`에 둔다.
3. Store 상태 타입은 해당 store 파일 내에 정의한다.
4. UI Props는 로컬 유지하되, 재사용 시 model로 승격한다.
