# HomePlanner 성능 개선 대안

## 관련 이슈

- Epic: #163 HomePlanner 구조 리팩토링
- Primary: #191 성능 지표 측정(전/후)
- Related: #170 HomePlanner API 정리 및 위젯화 준비

## 문서 목적

- 원인 분석 문서에서 분리된 개선 대안과 적용 우선순위를 정리한다.

## 해결 방안 (대안)

### 대안 1. 커밋 수 축소(최우선)

목표:
사용자 액션 1회당 커밋 1~2회로 수렴

방법:
연속 setState 통합, effect 내부 setState 분리 제거, 상태 구조 단순화

기대 효과:
`commit_count` 감소, 커밋 파편화 완화

### 대안 2. render 비용 감소

목표:
렌더 단계 5~8ms로 안정화

방법:
무거운 계산을 `useMemo`로 격리, 리스트 아이템 `React.memo`, 상위 연산 축소

기대 효과:
`p95_ms`, `max_ms` 하락

### 대안 3. Effect/Network 트리거 통제

목표:
요청은 의도된 시점에만 발생

방법:
`enabled` 조건 명시, dependency 최소화, invalidate 범위 축소

기대 효과:
중복 요청 수 감소, 렌더-요청 루프 차단

### 대안 4. 구조적 개선(중장기)

목표:
렌더 책임 분리와 데이터 흐름 명확화

방법:
상태와 계산 로직을 분리하고 UI는 렌더 중심으로 유지

기대 효과:
측정 결과의 재현성과 개선 효과 추적이 쉬워짐

## 문제 상황 흐름(As-Is)

```mermaid
flowchart TD
    A["User Action (페이지 진입 / 인터랙션)"] --> B["Render Phase (무거운 계산 포함)"]
    B --> C["Commit Phase (DOM 반영)"]
    C --> D["layout-effects"]
    D --> E["passive-effects"]

    E --> F["useEffect 실행"]
    F --> G["API Request"]
    G --> H["API Response"]
    H --> I["setState / Query Cache Update"]

    I --> B

    classDef hot fill:#ffe5e5,stroke:#ff5c5c,stroke-width:2px;
    B:::hot
    F:::hot
    G:::hot
```

## 커밋 관점(Profiler)

```mermaid
sequenceDiagram
    participant U as User
    participant R as React Render
    participant C as Commit
    participant E as Effect
    participant N as Network

    U->>R: Interaction
    R->>C: Commit #1
    C->>E: passive-effect
    E->>N: API 요청
    N->>E: 응답
    E->>R: setState

    R->>C: Commit #2
    C->>E: effect 재실행
    E->>R: setState

    R->>C: Commit #3
```

## 목표 흐름(To-Be)

```mermaid
flowchart TD
    A["User Action"] --> B["Render Phase (memoized 계산)"]
    B --> C["Commit Phase"]
    C --> D["Effect 실행 (조건부)"]

    D -->|필요한 경우만| E["API Request"]
    E --> F["API Response"]
    F --> G["단일 setState"]

    G --> B

    classDef good fill:#e6fffa,stroke:#2ecc71,stroke-width:2px;
    B:::good
    D:::good
```

## 결론

현재 성능 문제는 단일 병목이 아니라 커밋 과분해, render 비용 과다, effect 기반 루프가 동시에 발생한 복합 문제다. 우선은 커밋 수를 줄이고 렌더 책임을 분리한 뒤, 네트워크 트리거를 통제하는 방향으로 최적화를 진행한다.

## 다음 단계

1. 동일 시나리오 2~3회 추가 측정 후 중앙값 기준 확정
2. 대안 1~3 우선 적용 후 동일 시나리오 재측정
3. 개선 전후 `commit_count`, `p95_ms`, `duplicate_success_requests` 비교 기록

## 반복 측정 자동화

현재 기준 자동화는 Playwright E2E(`tests/e2e/perf-homeplanner.spec.ts`)를 표준으로 사용한다.  
측정 결과는 run 단위로 HAR + React Profiler JSON을 함께 저장한다.

### 표준 실행(E2E 기준)

```bash
PROFILE_LOGIN_EMAIL="<EMAIL>" \
PROFILE_LOGIN_PASSWORD="<PASSWORD>" \
E2E_BASE_URL="http://localhost:3000" \
PERF_LABEL="homeplanner-perf" \
PERF_RUNS=3 \
pnpm test:e2e tests/e2e/perf-homeplanner.spec.ts
```

### E2E 측정 시나리오(코드 고정)

- 파일: `tests/e2e/perf-homeplanner.spec.ts`
- 주간 이동: `next -> next -> prev -> prev`
- 날짜 확인: `2026-02-09 -> 2026-02-10 -> 2026-02-09 -> 2026-02-10 -> 2026-02-09`
- 각 단계마다 `/api/day-plan/schedule` 응답 + 홈 로딩 종료를 대기

### React Profiler JSON 수집 방식

- 파일: `src/features/home/ui/HomePlanner.tsx`
- `Profiler id="HomePlanner"`에서 onRender 이벤트를 수집
- `window.__MOLIP_PROFILE_CAPTURE__`가 켜진 경우 `window.__MOLIP_PROFILE_ENTRIES__`에 누적
- E2E 종료 시 DevTools 포맷 유사 JSON(`dataForRoots[].commitData`)으로 저장

### 주요 환경변수(E2E 측정)

- `E2E_BASE_URL` (기본: `http://localhost:3000`)
- `PERF_OUTPUT_DIR` (기본: `tmp/planner`)
- `PERF_LABEL` (기본: `homeplanner-perf`)
- `PERF_RUNS` (기본: `1`)
- `PERF_RECORD_MS` (기본: `3000`)
- `PERF_STEP_DELAY_MS` (기본: `700`)
- `PERF_WAIT_TIMEOUT_MS` (기본: `15000`)
- `PERF_REACT_ID` (기본: `HomePlanner`)
- `PROFILE_LOGIN_EMAIL` / `PROFILE_LOGIN_PASSWORD`

## 관련 문서

- [HomePlanner 성능 원인 분석 (Root Cause)](homeplanner-performance-analysis)
- [HomePlanner 성능 최적화 보고서](homeplanner-performance-optimization)
- [성능 자동화 시나리오 가이드](performance-measurement-automation-guide)
- [성능 측정 자동화 트러블슈팅 (공통)](performance-automation-troubleshooting)
