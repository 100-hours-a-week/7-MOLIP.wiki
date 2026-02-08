# React Profiler 사용 가이드

## 목적

- 특정 도메인(HomePlanner/EditorPlanner/Chat 등)과 무관하게 React Profiler를 같은 방식으로 사용한다.
- 커밋 기준 성능 지표(`commit_count`, `p95`, `max`)를 일관된 규칙으로 해석한다.

## 핵심 개념

- `Render`: 컴포넌트 계산 단계
- `Commit`: 계산 결과를 실제 DOM에 반영한 1회 단위
- Profiler 기본 단위는 컴포넌트가 아니라 `커밋`이다.

## 화면 읽는 순서 (Ranked 기준)

1. 오른쪽 `Rendered at`의 `for xx.xms`로 커밋 전체 시간을 확인한다.
2. 왼쪽 Ranked 리스트로 해당 커밋에서 어떤 컴포넌트가 시간을 썼는지 확인한다.
3. `커밋 시간`과 `컴포넌트 시간`을 분리해서 해석한다.

## 지표 확인 방법

### 1) 커밋 수

- Profiler 상단 `현재번호 / 전체`에서 뒤 숫자
- 예: `10 / 66`이면 총 커밋 수는 `66`

### 2) max

- 오른쪽 `Rendered at` 목록의 `for xx.xms` 중 최대값

### 3) p95

- React DevTools 화면에는 직접 표시되지 않아 export JSON으로 계산
- 스크립트:

```bash
./scripts/profile-react-commit-stats.sh --file "tmp/planner/profiling-data....json"
./scripts/profile-react-commit-stats.sh --file "tmp/planner/profiling-data....json" -c HomePlanner --json
```

## 빠른 해석 기준

- `max`만 높고 나머지가 낮음: 일시적 스파이크 가능성
- `p95`도 높고 커밋 수가 많음: 구조적 반복 렌더 가능성
- 특정 updater 이벤트가 과도함: 해당 상태 흐름/이펙트 우선 점검

## 권장 판독 흐름

1. `measurement-spec`으로 시나리오를 고정한다.
2. 같은 run에서 Profiler JSON + HAR를 함께 수집한다.
3. 결과는 `results-log`에 누적한다.
4. 원인 해석은 `analysis`, 변경 결과는 `optimization`에 기록한다.

## 관련 문서

- 공통 도구 페이지: [성능최적화-도구-사용법](성능최적화-도구-사용법)
- 자동화 시나리오 가이드: [performance-measurement-automation-guide](performance-measurement-automation-guide)
- 공통 자동화 트러블슈팅: [performance-automation-troubleshooting](performance-automation-troubleshooting)
- [react docs](https://legacy.reactjs.org/docs/profiler.html#gatsby-focus-wrapper)
