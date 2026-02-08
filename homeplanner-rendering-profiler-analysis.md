# HomePlanner 렌더링 프로파일 분석 (2026-02-07)

## 관련 이슈

- Epic: #163 HomePlanner 구조 리팩토링
- Sub: #191 성능 지표 측정(전/후)

## 가이드 문서

- 처음 읽는 경우: [HomePlanner Profiler 처음 보는 사람용 개요](./homeplanner-profiler-overview.md)

---

## 목적

- `HomePlanner` 렌더링 비용을 React DevTools Profiler 기준으로 정리한다.
- “개별 컴포넌트 비용” vs “구조적 렌더 전파”를 구분해 개선 우선순위를 잡는다.

---

## 측정 환경

- 도구: React DevTools Profiler
- 페이지: `localhost:3000/home` (`HomePlanner`)
- 시나리오: 로그인 후 홈 진입 → 날짜 클릭 → 주 이동
- 빌드 모드: 개발 모드(`pnpm dev`) 기반 측정

---

## 입력 데이터

- Profiler export JSON:
  - `tmp/planner/profiling-data.2026. 02. 07..19시 11분 37초.json`
- 총 커밋 수: `66`

---

## 요약 결론

- `HomePlanner` 단일 render 자체는 크지 않다(`max 6ms`).
- 문제는 “한 번의 무거운 렌더”보다 “짧은 렌더가 연속 발생하는 패턴”이다.
- 상위 트리(`AppShellPage -> StackPageRoot -> Context.Provider`)의 전파성 렌더가 기본 비용을 만들고, 상호작용 구간에서는 `DateSwapText` 상태 업데이트와 홈 쿼리 업데이트가 추가 연쇄를 만든다.
- 따라서 `memo`만으로 해결하기 어렵고, 상태/구독 경계 재배치가 우선이다.

---

## 정량 관측

![HomePlanner Profiler Ranked 캡처](../../tmp/img/image.png)

### 1) 커밋 기준

- 최장 커밋: `#10 = 28.4ms` (최초 진입 구간)
- `HomePlanner`가 updater로 잡힌 커밋:
  - `36개`
  - 누적 `317.5ms`
  - 평균 `8.8ms`
  - `p50 6.3ms / p90 13.8ms / p95 23.1ms / max 26.9ms`

### 2) 컴포넌트 render measure 기준

- `HomePlanner`: `count 37 / total 79.9ms / avg 2.16ms / max 6ms`
- `WeekDateSelector`: `count 31 / total 57.4ms / avg 1.85ms / max 4.1ms`
- `HomeTaskItem`: `count 34 / total 23.3ms / avg 0.69ms / max 2.2ms`
- `DateSwapText(render)`: `count 230 / total 41.0ms / avg 0.18ms / max 0.8ms`

### 3) 상태 업데이트 이벤트

- `DateSwapText`의 `schedule-state-update`: `68회`
- `HomePlanner`의 `schedule-state-update`: `34회`
- 큰 passive effect 스파이크:
  - commit `#30`: `passive 18.6ms`
  - commit `#45`: `passive 9.2ms`

---

## Flamegraph 구조 관찰

- 관찰된 주요 경로:
  - `AppShellPage -> StackPageRoot -> Context.Provider -> ... -> HomePage -> HomePlanner`
- 상위 Provider/레이아웃 체인 변경이 홈 영역 렌더로 전파되는 구조다.
- 즉, `HomePlanner` 내부 최적화만으로는 전파 비용을 모두 흡수하기 어렵다.

---

## 원인 가설

1. 상위 Provider 전파

- 탭/스택/레이아웃 컨텍스트 변경이 홈 트리까지 리렌더를 유발.

2. 날짜 전환 애니메이션 상태 연쇄

- `DateSwapText`가 값 변경 시 내부 state + timeout 기반으로 추가 커밋 생성.
- 관련 코드: `src/shared/ui/DateSwapText.tsx`

3. 홈 주간 구독 분산

- 주간 `useQueries`(7일) 결과가 분산 반영되며 렌더 트리거가 잦아짐.
- 관련 코드: `src/features/home/model/useHomePlanner.ts`

---

## 개선 방향 (우선순위)

1. 상태/구독 경계 축소

- `HomePlanner`를 섹션 단위로 분리하고, 주간 헤더/일정 리스트 구독 경계를 분리.

2. 애니메이션 렌더 범위 축소

- `DateSwapText`를 선택된 날짜만 애니메이션하거나, state 기반 전환을 CSS 전환 중심으로 단순화.

3. 주간 쿼리 반영 단순화

- 주간 상태 업데이트를 한 번에 반영되도록 `useQueries` 결합(또는 API 통합) 검토.

4. Provider 재배치 검토

- 페이지 단위로 자주 변하는 상태를 하위로 내려 상위 트리 전파를 줄인다.

---

## 재측정 체크리스트

- 동일 시나리오(진입 → 날짜 클릭 → 주 이동) 재녹화
- 확인 지표:
  - `HomePlanner` updater 커밋 수 감소
  - `DateSwapText schedule-state-update` 횟수 감소
  - 상위 95퍼센타일 커밋 시간(`p95`) 감소
