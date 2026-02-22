## 현재 문제

현재 `src/pages/home/HomePage.tsx`에서 드러나는 문제점을 “왜 문제가 되는지/어떤 리스크가 생기는지” 관점으로 정리한 내용입니다.

---

## 1) 현재 HomePage의 “스택 복귀 리프레시” 동작 요약

- `HomePage`는 `useStackPage()`의 `depth`를 보고, **overlay가 닫혀서 `depth === 0`으로 돌아오는 순간**에만 `refreshKey`를 `+1` 합니다. (`prevDepthRef`로 감소 감지)
- `HomePage`는 그 `refreshKey`를 `HomePlanner`에 prop으로 내려보냅니다.

현재 구조

useStackPage()의 depth는 “지금 스택(overlay 페이지)이 몇 장 쌓여있는지” 숫자예요.

depth = 0 : 홈만 보임(overlay 없음)
depth = 1 : 홈 위에 overlay 1장(예: PlannerEditStackPage)이 올라옴
depth = 2 : overlay가 2장 올라옴 … 이런 식
[HomePage.tsx](app://-/index.html#) 코드는 이걸 이용해서 “방금 overlay에서 뒤로 돌아왔는지”를 잡아냅니다.

prevDepthRef에 “이전 depth”를 저장해둠
depth가 바뀔 때마다
이전 값(prevDepth)과 지금 값(depth)을 비교함
조건이 prevDepth > depth && depth === 0이면
“아까는 overlay가 있었는데(깊이가 더 컸는데), 지금은 다 닫혀서 홈으로 완전히 복귀했다”는 뜻
그래서 refreshKey를 +1 해서 HomePlanner에게 “복귀했으니 새로고침해” 신호를 보냄
예시로 보면:

처음 홈: depth 0
편집 화면 열기(push): depth 1
뒤로 닫기(pop): depth 0
이 순간에만 refreshKey + 1이 실행됩니다.

왜 이런 구조가 발생했나?

“PlannerEditStackPage 같은 overlay에서 데이터를 수정하고 홈으로 돌아왔을 때, 홈 화면(HomePlanner)이 자동으로 다시 데이터를 안 불러올 수 있어서 ‘복귀 시점’을 감지해 강제로 갱신하려고 만든 패턴”이에요.

왜 자동으로 안 불러오냐면:

이 스택 UI(StackPageScope)는 overlay를 홈 위에 덮는 방식이라서, overlay가 떠 있는 동안에도 HomePage/HomePlanner가 언마운트되지 않고 계속 살아있습니다.
React Query는 컴포넌트가 “다시 마운트됨” 같은 명확한 이벤트가 없으면, 그리고 캐시가 아직 유효하면, 그냥 기존 캐시를 계속 보여줄 수 있어요.
그런데 overlay(플래너 수정 화면)에서 일정 추가/삭제/수정이 일어나면, 홈에 보이는 “오늘 일정/지금 할 일”이 바뀌어야 정상이죠.

요약

- 스택 UI는 오버레이가 떠있는 동안에도 언마운트 되지 않는다.
- 복귀시 다시 마운트 되었다는 신호가 없다.
  -> 오버레이 페이지에서 발생한 이벤트에 동기화가 되지 않을 수 있음.

때문에 여기서 생각해볼수있는 문제 대안

1. 지금 오버레이를 닫고 복귀했다.

- depth 비교(prevDepth > depth && depth === 0)

2. 복귀를 감지했을 때 HomePlanner 쪽에서 쿼리 invalidate/refetch를 실행시키는 트리거( 0 -> 1)

- refreshKey(숫자 증가)예요. 숫자가 바뀌면 HomePlanner의 useEffect([refreshKey])가 실행되니까요.

3. 보통 오버레이에서 발생하는 이벤트가 아래 오버레이에서 갱신되려면 같은 데이터를 썼다는건데, 그렇다면 같은 쿼리키에 보관되는 캐시라면? 해당 mutation이 성공하면 query 조회할때 A 캐시를 active 관찰 중이기 때문에 invalidationQuery가 재조회하게 된다면 refreshkey가 필요없지 않을까?

- 오버레이(편집 화면)에서 mutation 성공 시 홈이 보고 있는 바로 그 queryKey들을 setQueryData로 업데이트하거나 invalidateQueries로 무효화하면 overlay를 닫았을 때 홈이 “이미 갱신된 상태”로 보일 수 있어요
  → 이 경우 refreshKey 같은 “복귀 트리거”는 필요가 줄어듭니다.
  하지만 지금 코드에서는 이게 깔끔하게 안 되는 이유가 있어요.

“같은 데이터”라도 쿼리키가 다르면 캐시가 다름
HomePlanner는 주로 homeQueryKeys.dayPlanSchedule(date, page, size) + homeQueryKeys.currentSchedule()을 봅니다.
PlannerEditStackPage는 dayPlanScheduleById(dayPlanId, 1, 10) 같은 다른 키도 씁니다.
오버레이에서 A를 업데이트/무효화해도 홈이 B를 보고 있으면 홈은 안 바뀝니다.
홈 쿼리는 “페이지/사이즈”가 키에 들어가서 업데이트 대상이 여러 개
예: 홈이 dayPlanSchedule(date, 2, 10)을 보고 있으면, 오버레이가 dayPlanSchedule(date, 1, 10)만 invalidate 해서는 부족할 수 있어요.
이런 경우 “어떤 키들을 같이 갱신해야 하는지” 규칙이 필요합니다.
홈 화면은 쿼리 결과를 그대로 쓰지 않고, fetchedTasks 같은 로컬 누적 상태를 따로 들고 있음
캐시가 바뀌어도 로컬 상태 병합 로직 때문에 “즉시 기대한 모양”으로 안 바뀌는 케이스가 생길 수 있어요(특히 pagination/merge).

refreshKey는 데이터가 아니라 “복귀했으니 새로고침해”라는 신호용 장치고, 이런 구조는 “overlay 방식이라 홈이 살아있어서 자동 갱신이 보장되지 않음” 때문에 생겼습니다.

- 1,2,3번 요약
  (1) depth 비교 = “복귀했다”를 감지하는 방법
  (2) refreshKey = 그 감지를 HomePlanner에 전달해서 invalidate/refetch를 실행시키는 트리거
  → 둘이 합쳐져서 “복귀 시 리프레시” 패턴이 됩니다.
  (3) mutation에서 캐시 업데이트/무효화 = 복귀 여부와 상관없이, “데이터가 바뀐 순간”에 홈이 보고 있는 캐시를 갱신하는 데이터 정합성 기반 패턴

- 3번을 선택한 이유
  결국 동일한 데이터를 가져오고(ViewModel도 그 데이터에서 파생된다면)

- 네비게이션(복귀 이벤트)에 의존하지 않고, 변경 원인(mutation)에서 정합성을 끝냄
- 홈이 떠 있든/뒤에 깔려 있든 상관없이 같은 queryKey를 보고 있으면 즉시 반영 가능 (setQueryData) 또는 활성 쿼리만 재조회(invalidateQueries)
  -> “복귀했는데 왜 갱신되지?” 같은 타이밍 문제를 줄임

다만 지금 코드에서 3번이 ‘바로’ 완벽히 먹히지 않는 포인트가 네가 정리한 3가지(쿼리키 불일치, page/size로 키가 쪼개짐, HomePlanner의 로컬 누적 상태)라서, 아래 내용을 함께 정리하게 됨.

오버레이 mutation이 홈이 실제로 구독 중인 queryKey 범위 전체를 invalidate(또는 setQueryData) 하도록 키 설계를 맞추기
HomePlanner의 fetchedTasks/currentPage 같은 로컬 캐시가 있으면, 캐시 업데이트만으로는 “기대 UI”가 안 나올 수 있으니 구조를 단순화(예: infinite query로 일원화)하거나 갱신 규칙을 명확히 하기

-> 해당 부분 수정을 먼저 진행하기 위해서 Epic 2번을 먼저 진행함.

- refreshKey는 React에서 “강제로 리프레시가 필요하다”는 신호를 숫자로 전달하는 관용 패턴이에요.
  - 스택에서 “복귀”했다고 판단되는 순간(depth가 줄고, 최종적으로 depth === 0)에 refreshKey를 +1 합니다.
  - [HomePlanner.tsx](app://-/index.html#)에서는 useEffect(() => { ... }, [refreshKey])로 그 변화를 감지해서
  - [invalidateQueries(...)](app://-/index.html#)로 캐시를 무효화하고
    currentScheduleQuery.refetch()로 재요청
    을 수행합니다.
    즉 refreshKey 자체가 데이터가 아니라, “지금 다시 불러와/캐시 비워”라는 트리거(이벤트)를 prop으로 흉내 낸 것입니다.
- `HomePlanner`는 `refreshKey`가 바뀌면 내부에서:
  - `queryClient.invalidateQueries({ queryKey: homeQueryKeys.dayPlanSchedule(queryDate, 1, PAGE_SIZE) })`
  - `currentScheduleQuery.refetch()`
    를 수행합니다. (`src/features/home/ui/HomePlanner.tsx`)

즉, “복귀 이벤트 감지”는 `HomePage`, “무엇을 갱신할지”는 `HomePlanner`에 흩어져 있습니다.

---

## 2) HomePage 관점 핵심 문제점 (Issue #183의 ‘현재 문제점’에 해당)

### (1) 리프레시 트리거가 Page 로컬 상태(`refreshKey`)로 박혀 있음

- `refreshKey`는 사실상 “스택 복귀 이벤트”를 표현하기 위한 신호인데, 이게 `HomePage` 내부 상태로 고정되어 있어 **다른 페이지에서도 같은 요구가 생기면 그대로 복붙될 가능성이 큽니다.**
- #183에서 말하는 “depth 기반 refreshKey 증가 로직이 확장 시 중복될 가능성”이 정확히 이 지점입니다.

### (2) “복귀 감지(HomePage)”와 “갱신 대상(HomePlanner)”이 분산돼 정합성 관리가 어려움

- HomePage는 “언제 갱신할지”만 결정하고,
- HomePlanner는 “무엇을 갱신할지(invalidate/refetch)”를 결정합니다.
- 결과적으로 **갱신 대상 쿼리가 늘어날수록**(예: week preview 쿼리, 다른 섹션 쿼리 등) “어디에 로직을 넣어야 하지?”가 애매해지고, 페이지/피처 간 계약이 암묵적으로 됩니다.

### (3) `refreshKey` 방식은 의도가 불명확하고 확장 포인트가 빈약함

- `refreshKey`는 “왜 갱신이 필요한지(어떤 화면에서 돌아왔는지 / 어떤 변경이 있었는지)”를 담지 못합니다.
- 결국 “복귀하면 일단 갱신” 같은 과잉 갱신으로 흐르거나, 반대로 특정 화면에서는 갱신이 누락되는 식으로 진화하기 쉽습니다.

### (4) 현재 invalidate 스코프가 애매해서 “갱신이 안 된 것처럼 보일” 여지가 있음

`HomePlanner`는 `invalidateQueries`를 `dayPlanSchedule(queryDate, 1, PAGE_SIZE)` **(page=1)** 로만 때립니다.

- `HomePlanner`의 실제 쿼리는 `useDayPlanScheduleQuery({ date, page: currentPage, size: PAGE_SIZE })` 구조라서,
  사용자가 이미 “더보기”로 `currentPage > 1` 상태라면 **현재 보고 있는 page 쿼리는 invalidate 대상이 아닐 수 있습니다.**
- 또한 HomePlanner 내부 state(`fetchedTasks`, `currentPage`, `totalPages`)는 refreshKey로 리셋되지 않아서, “돌아왔는데 리스트가 그대로다/일부만 바뀐다” 같은 UX를 만들 가능성이 있습니다.

### (5) FSD/책임 관점에서 Page ↔ Feature 결합이 생김

- HomePage의 navigation(스택) 이벤트를 Feature(HomePlanner)가 `refreshKey`라는 형태로 간접 의존합니다.
- Feature가 “Page/Navigation 정책”을 알아야 하는 구조라서, 장기적으로는 **재사용성/테스트 용이성**이 떨어집니다.
- #183의 목표(전용 훅/명시적 invalidate 패턴으로 표준화)와 반대 방향의 결합입니다.

### (6) (부가) `onOpenPlannerEdit` prop이 사실상 죽어있음

- `HomePage`는 `HomePlanner`에 `onOpenPlannerEdit`를 내려주지만,
  `HomePlanner`는 이를 `_onOpenPlannerEdit`로 rename만 하고 **사용하지 않습니다.** (`src/features/home/ui/HomePlanner.tsx`)
- 결과적으로 “플래너 수정 진입”은 HomePage의 FAB에만 걸려 있고, 컴포넌트 인터페이스는 혼란스러운 상태입니다.
- Epic-6 목표(“HomePage는 조립+핸들러 수준”) 관점에서도 정리가 필요한 냄새가 납니다.

---

## 3) 기존 구조(현재) Mermaid

```mermaid
flowchart TB
  Stack["StackPageScope<br/>(Base page always mounted)"]

  Stack --> HomePage["HomePage.tsx<br/>- watch depth<br/>- prevDepthRef<br/>- refreshKey state"]
  HomePage -->|push()| PlannerEdit["PlannerEditStackPage (overlay)"]
  HomePage -->|refreshKey prop| HomePlanner["HomePlanner.tsx (feature)"]

  HomePage -->|depth: n → 0| RefreshKeyInc["setRefreshKey(prev+1)"]

  RefreshKeyInc --> HomePlanner
  HomePlanner -->|invalidateQueries(dayPlanSchedule(date,1,size))| QueryClient["React Query Client"]
  HomePlanner -->|currentScheduleQuery.refetch()| CurrentSchedule["currentSchedule query"]

  PlannerEdit -->|mutations invalidateKeys| QueryClient
```

---

원하면, 위 내용을 #183 이슈 본문 템플릿(“현재 문제점/작업 목표/완료 기준”) 형태로 그대로 재작성해서 붙여넣기 좋게 다듬어줄까요?

## Before

- HomePlannerPage 하나의 컴포넌트에서
  - UI
  - 상태
  - 도메인 로직
  - 사이드 이펙트(API 호출)
    가 혼재되어 있었음
- 렌더링 시점 기준으로 어떤 로직이 영향을 주는지 추적 어려움

## Problem

- LCP/TBT 지표가 어디서 발생하는지 코드 단위로 분리 불가능
- 부분적 메모이제이션, lazy 적용의 기준점이 없음

## After (Refactor 방향)

- 페이지 컴포넌트는 orchestration 역할만 담당
- 상태/도메인/UI 레이어 분리
- 렌더 트리 기준으로 책임을 명확히 나눔

## Expected Effect

- 성능 측정 시 개선 지점을 명확히 식별 가능
- 이후 최적화 작업의 기준점 역할
