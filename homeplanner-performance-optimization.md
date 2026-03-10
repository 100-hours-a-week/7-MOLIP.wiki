# HomePlanner 성능 최적화 보고서

## 관련 이슈

- Epic: [#163 HomePlanner 구조 리팩토링](https://github.com/100-hours-a-week/7-team-temporary-fe/issues/161?issue=100-hours-a-week%7C7-team-temporary-fe%7C163)
- Primary: [#170 HomePlanner API 정리 및 위젯화 준비](https://github.com/100-hours-a-week/7-team-temporary-fe/issues/170)
- Related: [#191 성능 지표 측정(전/후)](https://github.com/100-hours-a-week/7-team-temporary-fe/issues/191)

## 목적

- `#170` 범위에서 수행한 네트워크/쿼리 정책 개선과 PR별 변경사항을 기록한다.
- 개선 전후 핵심 지표를 실행 관점에서 관리한다.

## 입력 자료

- React Profiler JSON: `tmp/planner/profiling-data.2026. 02. 07..21시 15분 26초.json`
- Network HAR: `tmp/planner/localhost network 21시 15분.har`
- 측정 기준 문서: `7-team-temporary-fe.wiki/homeplanner-measurement-spec.md`
- 원인 분석 문서: `7-team-temporary-fe.wiki/homeplanner-performance-analysis.md`
- 자동화/운영 문서: `7-team-temporary-fe.wiki/homeplanner-perf-automation-troubleshooting.md`
- 관련 트러블슈팅: `7-team-temporary-fe.wiki/homeplanner-prefetch-troubleshooting.md`
- 관련 에픽 문서: `docs/home-planner-refactor-epics.md`
- 이슈: `#170` HomePlanner API 정리 및 위젯화 준비

## 기준 시나리오

- 문서: `7-team-temporary-fe.wiki/homeplanner-measurement-spec.md`
- 시나리오 이름: HomePlanner Core v1

## Baseline (개선 전)

이 섹션은 개선 전 기준값만 기록한다. PR별 전/후는 아래 "PR별 기록"에 남긴다.

- Profiler JSON: `tmp/planner/profiling-data.2026. 02. 07..21시 15분 26초.json`
- HAR: `tmp/planner/localhost network 21시 15분.har`

핵심 기준값(요약):

- `HomePlanner` updater commit 수: 49
- `p95_ms`: 33.0
- `max_ms`: 56.3
- `duplicate_success_requests`: 8
- 중복 상위: `GET /api/day-plan/schedule?date=2026-02-07&page=1&size=10` (5회)
- 중복 상위: `GET /api/schedule` (3회)

## 개선 목표

- 네트워크 중복 요청 감소
- 커밋 수/커밋 p95 감소
- 동일 시나리오에서 렌더·이펙트 루프 억제

## 우선순위(네트워크 -> 렌더 순)

1. `useCurrentScheduleQuery()` 정책 조정
2. `refreshKey` 전역 invalidate 범위 축소
3. `useDayPlanScheduleQuery` 옵션 전달 정리
4. `useQueries(weekDays prefetch)` 정책 재검토
5. `IntersectionObserver(loadMoreRef)` 호출 조건 강화

## Stack 복귀 리프레시 패턴 정리 (왜 refreshKey가 생겼나)

스택 UI는 overlay가 떠 있는 동안에도 HomePage/HomePlanner가 언마운트되지 않는다.  
즉, “다시 마운트됨” 이벤트가 없어서 React Query가 자동으로 재조회하지 않을 수 있다.

이 때문에 현재는 다음 패턴을 사용한다.

- HomePage가 `useStackPage().depth` 변화를 보고 “복귀”를 감지
- 복귀 시점에 `refreshKey`를 +1
- HomePlanner는 `useEffect([refreshKey])`에서 `invalidateQueries`/`refetch` 실행

문제는 이 패턴이 “복귀 이벤트”에 의존한다는 점이다.  
실제로 필요한 건 “데이터 변경 시점”에 캐시를 갱신하는 것이다.

따라서 개선 방향은 아래와 같다.

- 동일 데이터를 보는 화면들(Home / Edit / TaskBasket)이 **같은 queryKey를 공유**
- mutation 성공 시점에 **해당 queryKey를 invalidate 또는 setQueryData**
- 이 구조가 정리되면 `refreshKey` 의존도는 낮아지고 제거 가능

## 쿼리키 통일 설계안 (우선순위 1)

목표: Home / Edit / TaskBasket가 **같은 데이터를 같은 키로** 보도록 맞춘다.  
그 결과, overlay 복귀와 무관하게 데이터 변경 시점에 UI가 즉시 갱신된다.

### 1) 기준 키(Canonical Key) 정의

**권장 기준 키**  
`dayPlanQueryKeys.dayPlanSchedule(date, page, size)`

이 키를 “리스트 화면의 기준 캐시”로 통일한다.

### 2) 현재 키 사용 현황

- Home: `dayPlanSchedule(date, page, size)`
- Edit/TaskBasket: `dayPlanScheduleById(dayPlanId, page, size)` 계열 사용 가능

문제는 동일 데이터라도 **키가 다르면 캐시가 분리**된다는 점이다.

### 3) 통일 전략(정책 준수 버전)

전제: **endpoint는 변경하지 않는다.**

- Edit/TaskBasket는 **dayPlanId endpoint 유지**
- Home은 **date endpoint 유지**

이 조건에서 “키 통일”을 직접적으로 하기 어렵기 때문에, 아래의 **브릿지 전략**을 사용한다.

- mutation 성공 시 **byId + byDate 키를 함께 invalidate/setQueryData**
  - dayPlanDate가 있을 때는 `dayPlanSchedule(date, ...)`도 갱신
  - dayPlanDate가 없으면 byId 키만 갱신
- invalidate 범위를 넓혀 “같은 데이터”를 보는 캐시를 동시에 정합화

즉, endpoint는 유지하면서 **캐시 갱신 범위로 동기화**한다.

### 4) 페이지/사이즈 쪼개짐 대응

키에 `page/size`가 포함되므로, 다음 중 하나를 선택한다.

- invalidate 범위를 넓게 설정: `dayPlanQueryKeys.dayPlanSchedule(date, ANY, ANY)` 패턴으로 묶기
- 또는 `useInfiniteQuery`로 일원화해 **한 키로 전체 페이지 관리**

### 5) refreshKey 단계적 제거

쿼리키 통일 + mutation 기반 invalidate가 안정되면:

1. refreshKey 트리거를 남겨 둔 채 영향 범위를 축소
2. 중복 요청이 제거되었는지 측정으로 확인
3. 최종적으로 refreshKey 제거

## PR별 기록

아래는 PR 단위로 **변경 의도/결론 요약**만 기록한다.  
PR별 before/after 상세 수치는 `homeplanner-measurement-results-log`의
`PR별 before/after 상세 로그 (Issue #170)` 섹션을 단일 소스로 참조한다.

- 상세 로그: [HomePlanner 실측 결과 로그](homeplanner-measurement-results-log)

### PR-1: `useCurrentScheduleQuery` 정책 정리

- 변경 요약: `useCurrentScheduleQuery` 기본 정책을 보수적으로 조정해 중복 재요청을 억제.
- 결론:
  `/api/schedule` 중복 요청이 제거되어 PR1의 핵심 목표는 달성됨. 다음 단계는 `day-plan/schedule` 중복을 줄이는 쿼리키/옵션 정리(PR-2)로 이어짐.

### PR-2: `useDayPlanScheduleQuery` 옵션 전달 정리

- 변경 요약: `useDayPlanScheduleQuery` 기본 옵션을 보수적으로 조정해 동일 `date/page/size` 재요청을 축소.
  - `staleTime: 5분`
  - `refetchOnMount: false`
  - `refetchOnWindowFocus: false`
- 결론:
  동일 `date/page/size` 중복 요청이 1건으로 줄었고, 자동 재요청이 안정화됨. 다음 단계는 스택 복귀/뮤테이션 경로에서의 캐시 정합성 보강(PR-3)로 이어짐.

### PR-3: `refreshKey` invalidate 범위 축소

- 변경 요약: Home 복귀 시 `refreshKey` 기반 전역 invalidate 패턴 제거.
- 결론:
  - 커밋 수, p95, max, 중복 요청 지표가 모두 개선됨.
  - `refreshKey` 기반 전역 invalidate 제거로 재렌더 스파이크가 완화되고 커밋 분포가 안정화됨.

### PR-4: 문서/측정 기준 업데이트

- 변경 요약:
- 문서 반영:
  - `7-team-temporary-fe.wiki/homeplanner-measurement-spec.md`
  - `7-team-temporary-fe.wiki/homeplanner-performance-optimization.md`

---

## 문서 분리 안내

이 문서는 `#170` 실행/개선 보고에 집중한다.
기존에 함께 포함되어 있던 상세 원인 분석/흐름 다이어그램/자동측정 운영 내용은 아래 문서로 분리했다.

- 원인 분석: `7-team-temporary-fe.wiki/homeplanner-performance-analysis.md`
- 자동측정 운영: `7-team-temporary-fe.wiki/homeplanner-perf-automation-troubleshooting.md`
