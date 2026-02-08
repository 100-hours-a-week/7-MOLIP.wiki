# HomePlanner 렌더링 프로파일 분석 (2026-02-07)

## 1. 측정 환경

- 도구: React DevTools Profiler
- 페이지: `Home / HomePlanner` (`localhost:3000/home`)
- 시나리오: 로그인 후 홈 진입 → 날짜 클릭 → 주 이동
- 측정 데이터: `tmp/planner/profiling-data.2026. 02. 07..19시 11분 37초.json`

---

## 2. 관측 결과 요약

- `HomePlanner` 단일 render 비용은 `max 6ms`로 크지 않음
- 짧은 시간 내 재렌더가 연속 발생하는 패턴 확인
- UI 체감 변화가 작은 구간에서도 commit이 누적됨

---

## 3. 정량 결과

### 커밋 기준

- 총 commit: `66`
- 최장 commit: `#10 = 28.4ms` (초기 진입 구간)
- `HomePlanner` updater commit:
  - `36개`
  - 누적 `317.5ms`
  - 평균 `8.8ms`
  - `p50 6.3ms / p90 13.8ms / p95 23.1ms / max 26.9ms`

### 컴포넌트 render measure

- `HomePlanner`: `count 37 / total 79.9ms / avg 2.16ms / max 6ms`
- `WeekDateSelector`: `count 31 / total 57.4ms / avg 1.85ms / max 4.1ms`
- `HomeTaskItem`: `count 34 / total 23.3ms / avg 0.69ms / max 2.2ms`
- `DateSwapText(render)`: `count 230 / total 41.0ms / avg 0.18ms / max 0.8ms`

### 상태 업데이트 이벤트

- `DateSwapText` `schedule-state-update`: `68회`
- `HomePlanner` `schedule-state-update`: `34회`
- passive effect 스파이크:
  - commit `#30`: `18.6ms`
  - commit `#45`: `9.2ms`

---

## 4. Flamegraph 구조 분석

- 관찰 경로:
  - `AppShellPage -> StackPageRoot -> Context.Provider -> ... -> HomePage -> HomePlanner`
- 상위 Provider/레이아웃 변경이 `HomePlanner`까지 전파되는 구조
- 개별 컴포넌트 비용보다 구조적 재렌더 전파 영향이 더 큼

---

## 5. 판단

- 단순 `memo` 적용만으로는 해결되지 않는 유형
- 상위 상태/Context 전파 + 하위 애니메이션 상태 업데이트가 결합된 구조적 렌더링 문제로 판단

---

## 6. 개선 방향 (가설)

1. `HomePlanner` 상위 Context 분리 또는 구독 경계 축소
2. 빈번히 변하는 상태를 하위로 이동
3. `DateSwapText` 등 animation 컴포넌트 렌더 범위 축소
4. page 단위 Provider 재배치 검토
5. 주간 `useQueries` 분산 반영을 결합 반영 방식으로 단순화

---

## 7. 관련 코드 포인트

- `src/features/home/model/useHomePlanner.ts`
- `src/features/home/ui/HomePlanner.tsx`
- `src/features/home/ui/WeekDateSelector.tsx`
- `src/shared/ui/DateSwapText.tsx`

