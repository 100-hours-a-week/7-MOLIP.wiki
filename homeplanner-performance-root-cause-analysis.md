# HomePlanner 성능 원인 분석 (Root Cause)

## 관련 이슈

- Epic: [#163 HomePlanner 구조 리팩토링](https://github.com/100-hours-a-week/7-team-temporary-fe/issues/161?issue=100-hours-a-week%7C7-team-temporary-fe%7C163)
- Primary: [#170 HomePlanner API 정리 및 위젯화 준비](https://github.com/100-hours-a-week/7-team-temporary-fe/issues/170)
- Related: [#191 성능 지표 측정(전/후)](https://github.com/100-hours-a-week/7-team-temporary-fe/issues/191)

## 문서 목적

- 성능 저하를 커밋/렌더/네트워크 관점에서 분리해 원인을 설명한다.
- 개선 우선순위를 결정하기 위한 근거를 보존한다.

## 문서 출처

- 기존 `7-team-temporary-fe.wiki/homeplanner-performance-optimization.md`에 혼재되어 있던
  상세 원인 분석/흐름 다이어그램/반복성 증명 섹션을 분리했다.
- 문서 분리 목적은 `#170 실행 보고`와 `#191 분석 근거`의 주제 경계를 명확히 하는 것이다.

## 현재 상황 요약

### React Profiler 관점

- 커밋 시간이 20ms 이상으로 치솟는 구간이 반복된다.
- 한 번의 사용자 의도에 대해 커밋이 여러 번 분해되어 발생한다.
- 특정 컴포넌트가 느리기보다, 커밋 전체 비용이 높은 구간이 누적된다.

참고 이미지(로컬):

![Profiler Ranked](../../tmp/img/profiler-ranked-rendered-at.png)
![Profiler Flamegraph](../../tmp/img/profiler-flamegraph-structure.png)

### Network HAR 관점

- 동일 endpoint + params 요청이 짧은 시간에 반복된다.
- 요청 완료 이후에도 렌더/이펙트가 다시 트리거되는 흐름이 보인다.

중복 요청 예시(측정 기준값):

- `GET /api/day-plan/schedule?date=2026-02-07&page=1&size=10` 5회
- `GET /api/schedule` 3회

## 문제 분석

### 문제 1. 커밋 단위 과분해

- 증상: 커밋 수 증가, 동일 시나리오에서 연쇄 커밋 발생
- 근거: `HomePlanner` updater 커밋 수 49회(21:15 기준)
- 가설 원인: setState 또는 effect가 연쇄적으로 트리거되는 구조

## 지표 -> 코드 -> 에픽 연결

이 섹션은 측정 지표가 실제 코드 위치와 어떤 에픽 작업으로 연결되는지 정리한다.

### 1) Network 중복 요청: `GET /api/schedule` 3회

- 지표 근거: HAR 중복 성공 요청 상위.
- 관련 코드: `src/entities/day-plan/model/useCurrentScheduleQuery.ts:7`
  - `staleTime: 0`, `gcTime: 0`, `refetchOnMount: "always"`, `refetchOnWindowFocus: "always"`
  - 마운트/포커스마다 강제 재요청 유발.
- 연결 에픽: **EPIC-2 (HomePlanner API 정리 및 위젯화 준비)**
  - 쿼리 정책(현재 일정) 정리 항목으로 편입.

### 2) Network 중복 요청: `GET /api/day-plan/schedule?date=...&page=1&size=10` 5회

- 지표 근거: 동일 date/page/size 요청이 짧은 간격으로 반복.
- 관련 코드: `src/features/home/model/useHomePlanner.ts:106`
  - `useDayPlanScheduleQuery`가 `queryDate` 변경에 따라 반복 호출.
- 관련 코드: `src/features/home/model/useHomePlanner.ts:224`
  - `refreshKey` 변화 시 `dayPlanQueryKeys.all` 전역 invalidate 발생.
- 연결 에픽: **EPIC-2**
  - invalidate 범위 축소/refreshKey 정책 정리 필요.

### 3) 커밋 수 과다 및 p95 33ms

- 지표 근거:
  - `HomePlanner` updater commit 수 49회
  - `p95 33ms`, `max 56.3ms`
- 관련 코드: `src/features/home/model/useHomePlanner.ts:136`
  - `queryDate` 변경 시 연쇄 `setState` 발생.
- 관련 코드: `src/features/home/model/useHomePlanner.ts:112`
  - `useQueries`로 주간 6개 쿼리 동시 실행, 응답마다 렌더 유발.
- 연결 에픽:
  - **EPIC-2**: HomePlanner API 및 데이터 흐름 단순화
  - **EPIC-4**: FSD 레이어 정리 후 구조적 개선

### 4) 개발 모드 중복(보조 요인)

- 지표 해석 시 주의: dev 환경 StrictMode는 초기 렌더/요청을 2회 유발 가능.
- 관련 코드: `next.config.ts:4` `reactStrictMode: true`
- 연결 에픽: 직접 개선보다는 측정 기준 명시 항목에 포함.

## 반복성 증명 (Profiler Raw Trace 기반)

이 섹션은 "느낌"이 아니라 "로그 상 반복"을 근거로 정리한다. 아래 내용은 Profiler commit timeline raw trace에서 `batchUID`, `type`, `duration`, `lanes`를 기준으로 확인한 결과를 서술한다.

### 기준 데이터 범위

- 파일: `060deb76-2aab-4b39-af95-62d546f1224b.json`
- 데이터: React Profiler commit timeline raw trace
- 핵심 필드: `batchUID`, `type`, `timestamp`, `duration`, `lanes`

### 반복 판단의 정량 근거

#### 1) 동일 lane에서 유사 비용의 render -> commit 패턴이 연속 등장

관측된 예시 (lane = 2):

| batchUID | render (ms) | commit (ms) | passive-effects (ms) |
| -------- | ----------: | ----------: | -------------------: |
| 19       |        20.5 |        27.8 |                 25.0 |
| 22       |         6.7 |         1.1 |                  0.4 |
| 33       |         8.8 |         1.0 |                    - |
| 44       |        18.4 |        13.5 |                 11.9 |
| 49       |         9.2 |         0.5 |                  0.3 |
| 51       |         8.8 |         0.9 |                  0.3 |
| 52       |         8.0 |         1.0 |                    - |
| 53       |        30.3 |         1.7 |                    - |
| 54       |        57.0 |         4.8 |                  3.2 |
| 57       |        20.4 |         6.6 |                  4.9 |

판단 이유:

- `render >= 8ms`가 짧은 간격으로 반복된다.
- 일부 커밋은 `commit >= 10ms` 또는 `passive-effects >= 10ms`에 해당한다.
- 동일 lane에서 연쇄적으로 발생한다는 점이 "반복 구조"의 근거다.

#### 2) Idle -> Render -> Commit 패턴이 짧은 간격으로 반복

예시 (batch 51 -> 52 -> 53):

```text
batch 51: render-idle 9.7ms, render 8.8ms, commit 0.9ms
batch 52: render-idle 9.1ms, render 8.0ms, commit 1.0ms
batch 53: render-idle 32.0ms, render 30.3ms, commit 1.7ms
```

해석:

- `render-idle`이 존재한다는 것은 "이전 커밋 이후에도 추가 작업이 예약됨"을 의미한다.
- 즉, 한 커밋이 끝난 뒤 곧바로 다음 렌더가 예정되는 구조다.

### 실제 문제를 만든 지점 (phase별)

#### 1) render 단계가 반복적으로 비쌈

근거:

- `render`가 8~57ms로 반복적으로 발생한다.
- `render >= 16ms`는 프레임 드랍 위험, 30ms 이상은 체감 지연 가능.

의미:

- 커밋 문제가 아니라 렌더 자체가 병목인 구간이 다수 존재한다.

#### 2) passive-effects가 다시 렌더를 예약

근거:

- `passive-effects`가 11~25ms로 나타나는 커밋이 있다.
- passive-effect 이후 `render-idle -> render`가 다시 등장한다.

의미:

- effect 내부의 setState 또는 invalidate/refetch가 다음 렌더를 예약하고 있다.

#### 3) commit 자체도 비싼 구간 존재

근거:

- `commit`이 13~27ms로 튀는 구간이 존재한다.

의미:

- DOM 변경량이 크거나 layout 비용이 발생했을 가능성이 크다.

### 종합 판단

단일 커밋 1회가 아닌 다음 조건이 동시에 충족되었기 때문에 반복 구조로 판단한다.

- 동일 lane에서 render 고비용 커밋이 연속적으로 발생
- passive-effects 이후 다시 render-idle이 등장
- 일부 구간은 render, commit, passive-effects가 모두 높은 비용을 가짐

결론적으로, "render -> commit -> effect -> setState -> render" 구조가 자기 증식 루프 형태로 반복되고 있다고 판단한다.

### 문제 2. render 비용 과다

- 증상: 커밋 p95가 33ms로 높음
- 근거: 단일 커밋 max 56.3ms(21:15 기준)
- 가설 원인: 렌더 단계에서 파생 계산/리스트 연산이 누적

### 문제 3. Effect → Network → State 루프

- 증상: 동일 요청 반복 + 렌더 재발생
- 근거: HAR에서 중복 성공 요청 8건
- 가설 원인: 넓은 invalidate 범위, refetch 정책 과다, dependency 변화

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
  대체값: `E2E_EMAIL` / `E2E_PASSWORD`

### 출력 파일(E2E)

- `tmp/planner/network-<timestamp>-<label>-r<run>.har`
- `tmp/planner/profiling-data.<timestamp>-<label>-r<run>.json`
- `tmp/planner/profile-manifest-<timestamp>-<label>.json`

### 보조 수집 스크립트(선택)

빠른 단발 측정은 `scripts/profile-capture-har-profiler.mjs`(`pnpm profile:collect`)로도 가능하다.  
단, PR 비교 지표는 시나리오 고정이 쉬운 E2E 결과를 기준으로 기록한다.
