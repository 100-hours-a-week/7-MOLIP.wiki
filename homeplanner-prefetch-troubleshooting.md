# HomePlanner Prefetch 취소 요청 트러블슈팅

## 관련 이슈

- Epic: #163 HomePlanner 구조 리팩토링
- Sub: #170 HomePlanner API 정리 및 위젯화 준비
- Sub: #191 성능 지표 측정(전/후)

## 목적

Network 탭에서 `schedule?date=...&size=1` 요청이 **취소(canceled)** 로 보이는 현상을 설명하고, 원인 분리 및 대응 방향을 정리한다.

## 증상 요약

- `schedule?date=YYYY-MM-DD&page=1&size=1` 요청이 다수 발생
- 일부 요청이 `canceled`로 종료됨
- 오늘이 아닌 날짜도 요청됨

증상 캡처:

![prefetch-canceled](../../tmp/img/image%20copy.png)

## 왜 오늘이 아닌 날짜가 호출되나

HomePlanner는 주간 캘린더 점 표시(해당 날짜에 일정 존재 여부)를 위해 **일주일치 prefetch**를 수행한다.

관련 위치:

- `src/features/home/model/useHomePlanner.ts`
  - `useQueries(weekDays...)`
  - `fetchDayPlanSchedule(date, page=1, size=1)`

즉, 오늘이 아니어도 **주간 표시를 위한 의도된 요청**이다.

## 왜 “취소(canceled)”로 보이나

취소는 **요청이 시작된 뒤 중단된 것**이다. “요청이 안 나간 것”이 아니다.

취소가 생기는 대표 원인:

1. 동일 쿼리가 짧은 시간에 다시 생성됨
2. React Query가 새 요청을 우선시하며 이전 요청을 **Abort**
3. 리렌더/의존성 변화로 `useQueries`가 재생성됨

## 진짜 문제는 무엇인가

취소 자체보다 **중복 요청이 발생하는 구조**가 문제다.

- 불필요한 네트워크 비용
- 렌더/이펙트 반복 유발
- 커밋 수 증가 가능성

## 대응 방향(우선순위)

### 1) Prefetch 범위 축소 (안전)

- 현재: 주간 7일 전부 요청
- 변경: **선택된 날짜 ±2일** 정도만 요청

효과:

- 요청 수 감소
- 취소 현상 감소

적용:

- `src/features/home/model/useHomePlanner.ts`
  - `PREFETCH_RANGE_DAYS = 2`
  - 선택 날짜 기준 범위 내에서만 `useQueries` 활성화

### 2) `staleTime` 확대 + 자동 refetch 제한

주간 점 표시는 자주 바뀌지 않으므로 `staleTime`을 길게 설정해 재요청을 줄인다.

예시:

- `staleTime: 5 * 60 * 1000` (5분)

적용:

- `src/entities/day-plan/model/useDayPlanScheduleQuery.ts`
  - `staleTime` 기본값 `5분`
  - `refetchOnMount: false`
  - `refetchOnWindowFocus: false`

### 3) Prefetch API 통합 (장기)

백엔드에서 “주간 일정 존재 여부”를 한 번에 내려주는 API가 있으면 가장 효과적이다.

### 4) 쿼리 생성 조건 안정화

`useQueries`가 불필요하게 재생성되지 않도록 의존성을 줄이고, 메모이제이션을 강화한다.

## 확인 방법

- Network 탭에서 `schedule?date=...&size=1` 요청 수 비교
- `duplicate_success_requests` 지표 비교
- Profiler에서 `HomePlanner` updater commit 수 비교

## Devtools로 확인하는 법

React Query Devtools에서 다음을 확인한다.

![react-query-devtools](../../tmp/img/2026-02-08-16-35-25-TQ.png)

1. 쿼리 키
   예: `["home","day-plan-schedule","2026-02-08",1,10]` (메인 리스트)
   예: `["home","day-plan-schedule","2026-02-02",1,1]` (prefetch)

2. Status

- `disabled`는 `enabled: false` 상태로 요청이 나가지 않음
- `fresh`인데 요청이 나가면 invalidate 영향 가능성
- `stale`이면 재요청이 정상 동작

3. Observers

- `1` 이상이면 현재 화면에서 구독 중
- `0`이면 캐시만 남아 있는 상태

## 참고: 캐시가 있는데도 재요청이 나가는 이유

- 쿼리 키가 다르면 캐시가 분리됨
  - `date/page/size`가 다르면 다른 캐시로 인식됨
- `invalidateQueries`가 호출되면 staleTime과 무관하게 재요청
- `enabled`가 false -> true로 전환되면 새 요청 발생

## 구조: useDayPlanScheduleQuery 호출 트리

```mermaid
flowchart TD
  A["useDayPlanScheduleQuery(date,page,size)"] --> B["useQuery(...)"]
  B --> C["queryKey: dayPlanQueryKeys.dayPlanSchedule(date,page,size)"]
  C --> C1["queryKeyFactory('home')"]
  C1 --> C2["['home','day-plan-schedule',date,page,size]"]
  B --> D["queryFn: fetchDayPlanSchedule({date,page,size,signal})"]
  D --> E["AuthService.refreshAndRetry(...)"]
  E --> F["apiFetch(url,{authRequired:true,signal})"]
  F --> G["Endpoint.DAY_PLAN.SCHEDULE + URLSearchParams"]
  G --> H["NEXT_PUBLIC_API_BASE_URL + /day-plan/schedule"]
  F --> I["fetch(...)"]
  I --> J["응답 파싱 + 에러 처리"]
```

이 구조에서 재요청 여부는 아래 두 가지가 핵심이다.

- `queryKey`가 동일한지 (`date/page/size`가 동일해야 같은 캐시)
- `staleTime` 내인지 또는 `invalidateQueries`로 무효화됐는지

## 추가로 진행한 변경(요약)

1. `refreshKey` invalidate 범위 축소

- 이전: `dayPlanQueryKeys.all` 전체 무효화
- 현재: `dayPlanSchedule(queryDate, 1, PAGE_SIZE)`만 무효화
- 효과: 홈 복귀 시 불필요한 전 범위 stale 감소

관련 위치:

- `src/features/home/model/useHomePlanner.ts`

2. 스택 복귀 시 재요청 문제 기록

문제:

- TaskBasket에서 일정 생성 후 스택을 닫고 홈으로 복귀하면
  홈 화면이 **불필요하게 재요청**을 시작하는 현상이 발생
- Editor/TaskBasket에서 task를 만든 직후, Devtools 상 `fresh` 상태로 보이는 쿼리도
  `refreshKey` invalidate 때문에 다시 네트워크 호출이 발생

원인:

- `HomePage`에서 스택 depth 감소를 감지해 `refreshKey`를 증가시키고
  `useHomePlanner`에서 이를 근거로 invalidate/refetch를 수행

대응:

- 홈 화면에서 `refreshKey` 패턴 제거
- 캐시 정합성은 mutation 단계에서 `invalidate/setQueryData`로 해결하는 방향

관련 위치:

- `src/pages/home/HomePage.tsx`
- `src/features/home/model/useHomePlanner.ts`

3. Devtools 기반 확인 흐름 정리

- `dataUpdatedAt`이 최근인지 확인
- `isInvalidated` 여부로 stale 원인 분리
- `Observers`로 활성 구독 수 확인

## 결론

`canceled` 표시는 “요청 자체가 없었다”가 아니라 “중복 요청이 발생해 취소되었다”는 신호다.  
핵심은 **prefetch 요청 수를 줄이고 재생성 빈도를 낮추는 것**이다.

## 개선 완료 요약

- 홈 복귀 트리거(`refreshKey`) 제거로 불필요한 invalidate/refetch 차단
- `staleTime` 확대 + `refetchOnMount/windowFocus` 비활성화로 동일 날짜 재요청 감소
- 주간 prefetch 범위를 선택 날짜 ±2일로 제한해 네트워크 폭발 완화

기대 효과:

- 동일 날짜 이동 시 캐시 재사용
- 스택 복귀 시 의도치 않은 재요청 제거
- Network 탭의 `schedule?date=...&size=1` 요청 수 감소

## PR-2 세션 변경 트리(코드 반영 요약)

아래는 이번 세션에서 PR-2에 해당하는 변경이 **어떤 코드 경로에 적용되었는지**를 트리로 정리한 것이다.

```mermaid
flowchart TD
  A["HomePage"] --> B["HomePlanner"]
  B --> C["useHomePlanner"]
  C --> D["useDayPlanScheduleQuery(date,page,size)"]
  C --> E["useQueries(weekDays prefetch)"]

  D --> D1["queryKey: dayPlanQueryKeys.dayPlanSchedule(date,page,size)"]
  D --> D2["staleTime: 5분"]
  D --> D3["refetchOnMount: false"]
  D --> D4["refetchOnWindowFocus: false"]

  E --> E1["prefetch 범위: 선택 날짜 ±2일"]
  E --> E2["size=1, staleTime=60s"]
```

### 적용된 코드 위치

- `src/entities/day-plan/model/useDayPlanScheduleQuery.ts`
  - 기본 정책 변경: `staleTime`, `refetchOnMount`, `refetchOnWindowFocus`
- `src/features/home/model/useHomePlanner.ts`
  - `PREFETCH_RANGE_DAYS = 2`
  - 선택 날짜 기준 범위 내에서만 prefetch 활성화
- `src/pages/home/HomePage.tsx`
  - `refreshKey` 제거 (스택 복귀 트리거 제거)
- `src/features/home/ui/HomePlanner.tsx`
  - `refreshKey` prop 제거 및 `useHomePlanner()` 직접 호출

### 변경이 의도한 효과

- 동일 `date/page/size` 요청의 중복 감소
- 스택 복귀 시 강제 invalidate 제거
- prefetch로 인한 불필요한 요청 폭 축소
