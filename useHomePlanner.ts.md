## 1차 역할 기반 리팩토링

```mermaid
flowchart LR
  A["HomePage"] -->|"refreshKey 전달"| B["HomePlanner"]
  A -->|"FAB 클릭"| C["PlannerEditStackPage"]

  B --> D["useHomePlanner"]
  B --> E["WeekHeader / WeekdayLabels / WeekDateSelector / HomeTaskItem"]

  D --> F["useDayPlanScheduleQuery(date,page,size)"]
  D --> G["useCurrentScheduleQuery()"]
  D --> H["useQueries(weekDays prefetch)"]
  D --> I["toTaskItemModelFromHomeTask"]
  D --> J["useHomePlanStore.setHomePlan"]
  D --> K["IntersectionObserver(loadMoreRef)"]

  F --> L["fetchDayPlanSchedule"]
  H --> L
  G --> M["fetchCurrentSchedule"]

  D --> N["derived state: tasks/currentTask/statusMessage/currentTaskStatus/hasPlan"]
  N --> B

```

`vercel-react-best-practices` 기준으로 `useHomePlanner.ts` 성능 리뷰 결과입니다.

1. [High] 날짜 변경 시 불필요한 중복 요청이 발생합니다.  
   `src/features/home/model/useHomePlanner.ts:93`, `src/features/home/model/useHomePlanner.ts:106`, `src/features/home/model/useHomePlanner.ts:136`  
   `queryDate`가 바뀌는 첫 렌더에서 이전 `currentPage`로 먼저 요청하고, 이후 `useEffect`에서 `currentPage=1`로 리셋되어 다시 요청합니다. 날짜/주 이동마다 1회 추가 네트워크 비용이 생깁니다.

2. [High] `refreshKey` 처리에서 과한 invalidation + 추가 refetch가 겹칩니다.  
   `src/features/home/model/useHomePlanner.ts:224`, `src/features/home/model/useHomePlanner.ts:226`, `src/features/home/model/useHomePlanner.ts:227`  
   `homeQueryKeys.all` 전체 invalidation으로 이미 활성 쿼리 재요청이 가능한데, `refetchCurrentSchedule()`를 별도로 호출해 중복 fetch 가능성이 있습니다. 또한 범위가 너무 넓어(홈 전체) fan-out이 큽니다.

3. [Medium] `hasMore` 계산이 상태 동기화 한 템포 늦어 불필요한 다음 페이지 요청을 유발할 수 있습니다.  
   `src/features/home/model/useHomePlanner.ts:142`, `src/features/home/model/useHomePlanner.ts:236`, `src/features/home/model/useHomePlanner.ts:243`  
   `totalPages`를 effect로 나중에 반영해서, 잠깐 `hasMore=true`가 되어 sentinel 관찰 시 page 증가가 먼저 일어날 수 있습니다.

4. [Medium] `weekPlanQueries` 전체 객체를 memo dependency로 잡아 파생 계산이 매 렌더 재생성됩니다.  
   `src/features/home/model/useHomePlanner.ts:161`, `src/features/home/model/useHomePlanner.ts:173`, `src/features/home/model/useHomePlanner.ts:174`  
   `planPresenceByDate`와 `hasPlan`의 참조가 자주 바뀌어 하위 컴포넌트 최적화가 깨질 수 있습니다 (`rerender-dependencies` 관점).

5. [Low] `completionOverrides`가 세션 동안 누적되어 메모리 사용이 증가할 수 있습니다.  
   `src/features/home/model/useHomePlanner.ts:90`, `src/features/home/model/useHomePlanner.ts:136`  
   날짜 전환 시 맵 정리가 없어 taskId가 계속 쌓일 수 있습니다.

가정/확인 필요:

1. `dayPlanSchedule` 응답의 `totalPages`는 항상 신뢰 가능한가요? 가능하면 로컬 `totalPages` 상태를 제거하고 즉시 파생 계산이 더 안전합니다.
2. `refreshKey`가 “홈 전체 강제 새로고침” 의도인지, “현재 날짜/현재 할 일”만 갱신 의도인지 확인이 필요합니다.

요약:

- 가장 큰 건 `queryDate 변경 시 이중 요청`과 `refresh 시 과한 재요청`입니다.
- 이 둘만 정리해도 체감 네트워크/렌더 비용이 꽤 줄어듭니다.
