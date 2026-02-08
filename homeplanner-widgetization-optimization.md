# Issue #172 PR 보고서: HomePlanner 위젯화 (1차)

## 관련 이슈

- Epic: #163 HomePlanner 구조 리팩토링
- Sub: #172 HomePlanner 위젯화

## 목적

HomePlanner 내부 UI 조립 책임을 줄이고, **위젯 단위로 재사용 가능한 구조**를 만든다.

## 변경 요약

- 주간 헤더/요일 라벨/날짜 선택 UI를 하나의 위젯으로 분리
- HomePlanner는 위젯을 사용하도록 단순화
- 위젯을 `features/home` export로 노출
- 캘린더 계산 로직을 전용 훅으로 분리
- 데이터 쿼리 묶음을 전용 훅으로 분리
- Tasks merge/override 로직을 전용 훅으로 분리
- 상태 메시지/표시 텍스트 파생 로직을 전용 훅으로 분리
- DayPlan/Schedule API + DTO를 entities 레이어로 이동

## 변경 상세

### 1) 신규 위젯 추가

- 파일: `src/features/home/ui/HomeWeekSelector.tsx`
- 구성: `WeekHeader` + `WeekdayLabels` + `WeekDateSelector`
- 입력:
  - `monthIndex`, `weekDays`, `selectedDate`, `today`
  - `onSelectDate`, `onPrevWeek`, `onNextWeek`
  - `hasPlan`

### 2) HomePlanner 단순화

- 파일: `src/features/home/ui/HomePlanner.tsx`
- 변경:
  - 기존 조립 코드 제거
  - `HomeWeekSelector` 사용으로 책임 축소

### 3) Export 추가

- 파일: `src/features/home/index.ts`
- 변경:
  - `HomeWeekSelector` export

### 4) 캘린더 계산 로직 분리

- 파일: `src/features/home/model/useHomePlannerCalendar.ts`
- 이동된 책임:
  - `today`, `weekDays`, `headerMonthIndex`
  - `selectedDate` 상태 및 이동(`handleMoveWeek`)
- HomePlanner 훅은 캘린더 훅을 호출해 결과만 사용

### 5) 데이터 쿼리 묶음 분리

- 파일: `src/features/home/model/useHomePlannerQueries.ts`
- 묶인 쿼리:
  - `useDayPlanScheduleQuery`
  - `useQueries(weekDays prefetch)`
  - `useCurrentScheduleQuery`
- 목적:
  - 쿼리 의존성/옵션을 한곳에서 관리
  - 호출부 렌더 책임 감소

### 6) Tasks merge/override 로직 분리

- 파일: `src/features/home/model/useMergedTasks.ts`
- 분리 대상:
  - `baseTasks` → `fetchedTasks` 병합
  - `completionOverrides` 합성
  - `hasMore` 계산
- 목적:
  - 파생 상태를 전용 훅으로 격리
  - 렌더 의존성 단순화

### 7) 상태 메시지/표시 텍스트 분리

- 파일: `src/features/home/model/usePlannerStatus.ts`
- 분리 대상:
  - `statusMessage`
  - `currentTaskStatus`
  - `todayScheduleLabel`
- 목적:
  - 파생 텍스트 계산을 분리해 리렌더 영향 축소

### 8) API + DTO 레이어 이동

- 이동 전: `src/features/home/api/*`
- 이동 후: `src/entities/day-plan/api/*`
- 대상:
  - `dayPlan.api.ts`
  - `types.ts`
  - `index.ts`
- 목적:
  - DayPlan/Schedule 데이터를 **도메인(entity) 레벨**로 승격
  - Home/TaskBasket/PlannerEdit 등 다수 feature에서 재사용 가능한 구조 확보

## 구조 개선점 (기존 대비)

### 기존 구조(문제점 중심)

- **UI/모델/API 경계가 흐림**
  - `HomePlanner`와 `useHomePlanner`에 UI 조립, 쿼리, 파생 상태, API 호출이 혼재
  - 동일 도메인 데이터(DayPlan/Schedule)가 feature 내부에 고정되어 재사용성이 낮음
- **파생 상태와 네트워크 의존성이 분산**
  - 캘린더 계산/쿼리 호출/병합 로직이 한 훅에 응집되어 변경 시 리렌더 영향 범위가 큼
- **쿼리 정책의 일관성 관리가 어려움**
  - 동일 화면의 쿼리 설정이 여러 위치에 흩어져 중복/정합성 이슈 대응이 늦음

### 현재 구조(분리 후)

- **UI 조립은 위젯으로, 데이터/파생은 훅으로 분리**
  - `HomeWeekSelector`로 UI 조립 책임 분리
  - `useHomePlannerCalendar` / `useHomePlannerQueries` / `useMergedTasks` / `usePlannerStatus`로 역할 분해
- **DayPlan/Schedule 도메인 승격**
  - API/DTO/쿼리키/스토어/쿼리훅이 `src/entities/day-plan/*`에 집중
  - Home/TaskBasket/PlannerEdit에서 동일 도메인 데이터 재사용 가능
- **쿼리 정책을 한 지점에서 통제**
  - `useHomePlannerQueries`가 Home 화면 쿼리 정책을 단일 창구로 관리
  - 정책 변경/측정/튜닝 범위가 좁아짐

### 개선 효과(기존 대비)

- **리렌더 영향 범위 축소**
  - 파생 상태와 텍스트 계산을 전용 훅으로 분리해 상위 훅의 불필요한 재계산 감소
- **유지보수성 향상**
  - 책임 분해로 변경 지점이 명확해지고 코드 탐색 경로가 짧아짐
- **FSD 정합성 강화**
  - 도메인 데이터는 entity, UI 조립은 feature/widget로 분리되어 경계가 명확해짐

Vercel React 기준 매핑:

- `rerender-derived-state-no-effect`: 파생 상태(merge/override, status 텍스트)를 별도 훅으로 분리
- `rerender-dependencies`: 캘린더/쿼리 의존성을 전용 훅으로 분리해 상위 훅 의존성 축소
- `client-swr-dedup`: 쿼리 정책을 한 곳에서 관리해 중복 요청 및 정책 불일치 위험 감소

## 기대 효과

- HomePlanner 렌더 책임 축소 → 추적 포인트 명확화
- 위젯 단위 재사용 준비 (추후 widgets 레이어 이동 가능)
- UI 레이아웃 조립 로직 단순화
- 캘린더/쿼리 로직의 단일 책임화 → 유지보수성 향상
- 파생 상태(병합/메시지) 분리로 의존성 단순화
- API/DTO 이동으로 도메인 책임 분리 강화

## 개선 관점 (설계/성능 기준)

- **조립 책임 분리**: 한 컴포넌트에 있던 UI 조립을 위젯으로 분리해 렌더 책임을 축소
- **재사용성 강화**: 주간 선택 UI를 독립 위젯으로 만들어 재사용/이동 가능성 확보
- **리렌더 영향 축소**: 상위 컴포넌트(HomePlanner)에서 파생 UI를 분리해 변경 영향 범위를 줄임
- **쿼리 의존성 안정화**: 쿼리 호출을 전용 훅으로 묶어 의존성 변화 범위를 축소

Vercel React 기준(요약 적용):

- `rerender-derived-state` 관점: 파생된 UI 조립을 상위에서 분리
- `rendering-conditional-render` 관점: 위젯 단위로 조건/조립을 명확화
- `client-swr-dedup` 관점: 쿼리 옵션/의존성 통합으로 중복 요청 위험 축소
- `rerender-dependencies` 관점: 쿼리/캘린더 의존성을 전용 훅으로 격리
- `rerender-derived-state-no-effect` 관점: tasks 병합/override 파생 로직 분리
- `rerender-derived-state` 관점: 상태 메시지/표시 텍스트 파생 분리

## 영향 범위

- HomePlanner UI 조립부
- HomePage 및 상위 호출부 동작은 동일
- HomePlanner 모델 훅 내부 구조 (캘린더/쿼리 분리)
- 기능/UX 변화 없음

## 검증

- [ ] 주간 헤더/요일 라벨/날짜 선택 동작 동일
- [ ] 주간 이동(Prev/Next) 정상
- [ ] 날짜 선택 시 일정 조회 정상

## 추후 작업 제안

- 위젯 레이어(`widgets/home`)로 이동 여부 검토
- HomePlanner 다른 섹션(“지금 할 일”, “오늘 일정”) 위젯화 확장
- 데이터 병합/상태 메시지 로직 추가 모듈화 검토

## 분리된 설계 문서

- [HomePlanner 구조/의존성 맵](homeplanner-architecture-dependency-map)
- [HomePlanner 위젯화 아키텍처 의사결정(ADR)](homeplanner-widgetization-adr)
