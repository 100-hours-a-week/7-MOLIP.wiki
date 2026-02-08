# HomePlanner 위젯화 아키텍처 의사결정(ADR)

## 관련 이슈

- Epic: #163 HomePlanner 구조 리팩토링
- Sub: #172 HomePlanner 위젯화

## 의사결정 배경

- HomePlanner 쿼리/파생 상태/조립 책임을 분리하는 과정에서, `useCurrentScheduleQuery`의 소유 위치를 결정해야 했다.

## 구조 선택 이유 (선택지 A)

`useCurrentScheduleQuery`를 `useHomePlannerQueries` 안에 포함한 이유는 다음과 같다.

- HomePlanner가 **“주간 선택 + 오늘 일정 + 지금 할 일”**을 한 화면 책임으로 소유하고 있어
  **동일 화면의 쿼리 정책을 한곳에서 관리**하는 것이 더 안정적이다.
- 쿼리 옵션과 의존성(`staleTime`, `refetchOnMount` 등)을 **한 지점에서 통제**하면
  중복 요청과 정책 불일치 위험을 줄일 수 있다.
- 향후 위젯 분리(선택지 B)를 하더라도 **쿼리 정책을 이 훅에서 재사용/주입**할 수 있어
  단계적 리팩토링이 가능하다.

즉, 현재 단계에서는 **쿼리 정책 통합이 리스크를 더 줄이는 방향**이라 판단했다.

## 대안 구조 (선택지 B)

향후 “지금 할 일” 섹션을 위젯으로 분리할 경우, `useCurrentScheduleQuery`를
해당 위젯 내부로 이동하는 구조가 더 자연스럽다.

의도:

- 섹션 단위 책임 분리
- `useCurrentScheduleQuery`의 생명주기를 “지금 할 일” UI에 맞춤
- HomePlanner의 의존성/리렌더 범위 축소

적용 시점:

- “지금 할 일” 섹션 위젯화가 진행될 때
- 또는 `useHomePlannerQueries`가 과도하게 비대해질 때

## 관련 문서

- [Issue #172 PR 보고서: HomePlanner 위젯화 (1차)](homeplanner-widgetization-optimization)
- [HomePlanner 구조/의존성 맵](homeplanner-architecture-dependency-map)
