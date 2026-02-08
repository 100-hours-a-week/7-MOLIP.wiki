# HomePlanner 성능 최적화 보고서 (Issue #170)

## 관련 이슈

- Epic: #163 HomePlanner 구조 리팩토링
- Sub: #170 HomePlanner API 정리 및 위젯화 준비
- Sub: #191 성능 지표 측정(전/후)

## 목적

React Profiler JSON과 네트워크 HAR를 기준으로 현재 성능 문제를 구조적으로 요약하고, 원인을 분리 분석한 뒤, 개선 대안을 단계별로 정리한다.

## 입력 자료

- React Profiler JSON: `tmp/planner/profiling-data.2026. 02. 07..21시 15분 26초.json`
- Network HAR: `tmp/planner/localhost network 21시 15분.har`
- 상세 측정 지표 정의: `docs/wiki/homeplanner-structural-improvement-measurement.md`
- 관련 트러블슈팅: `docs/wiki/homeplanner-prefetch-troubleshooting.md`
- 관련 에픽 문서: `docs/home-planner-refactor-epics.md`
- 이슈: `#170` HomePlanner API 정리 및 위젯화 준비

## 기준 시나리오

- 문서: `docs/wiki/homeplanner-structural-improvement-measurement.md`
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

아래는 PR 단위로 변경점과 전/후를 짧게 기록한다.

### PR-1: `useCurrentScheduleQuery` 정책 정리

- 변경 요약:
  `useCurrentScheduleQuery`의 기본 정책을 보수적으로 조정(중복 재요청 감소 목적).
- 전/후 지표(네트워크):
  - 측정 파일: `tmp/planner/localhost 21시 15분 PR1.har`
  - `duplicate_success_requests`: 8 -> 2
  - 중복 상위: `GET /api/schedule` 3회 -> 0회
  - 중복 상위: `GET /api/day-plan/schedule?date=2026-02-08&page=1&size=10` 2회
  - 중복 상위: `GET /api/day-plan/schedule?date=2026-02-15&page=1&size=10` 2회
- 결론:
  `/api/schedule` 중복 요청이 제거되어 PR1의 핵심 목표는 달성됨. 다음 단계는 `day-plan/schedule` 중복을 줄이는 쿼리키/옵션 정리(PR-2)로 이어짐.

### PR-2: `useDayPlanScheduleQuery` 옵션 전달 정리

- 변경 요약:
- `useDayPlanScheduleQuery` 기본 옵션을 보수적으로 조정해 동일 `date/page/size` 재요청을 줄임
  - `staleTime: 5분`
  - `refetchOnMount: false`
  - `refetchOnWindowFocus: false`
- 전/후 지표:
  - 측정 파일 (before): `tmp/planner/localhost 21시 15분 PR2 before.har`
  - 측정 파일 (after): `tmp/planner/localhost 21시 15분 PR2 after.har`
  - 시나리오: 로그인 후 `8일 -> 7일 -> 8일 -> 7일 -> 8일` 이동
  - `duplicate_success_requests`: 4 -> 1
  - 중복 상위(before):
    - `GET /api/day-plan/schedule?date=2026-02-08&page=1&size=10` 4회
    - `GET /api/day-plan/schedule?date=2026-02-07&page=1&size=10` 2회
  - 중복 상위(after):
    - `GET /api/day-plan/schedule?date=2026-02-08&page=1&size=10` 2회
  - `home_first_core_completion.duration_ms`: 152ms -> 99.9ms
  - `home_first_core_completion.request_count`: 9 -> 5
- 결론:
  동일 `date/page/size` 중복 요청이 1건으로 줄었고, 자동 재요청이 안정화됨. 다음 단계는 스택 복귀/뮤테이션 경로에서의 캐시 정합성 보강(PR-3)로 이어짐.

### PR-3: `refreshKey` invalidate 범위 축소

- 변경 요약:
- Home 복귀 시 `refreshKey` 기반 전역 invalidate 패턴 제거
- 전/후 지표:
  - before (PR3 적용 전)
  - Profiler JSON: `tmp/planner/profiling-data.2026. 02. 08..17시 40분 34초-PR3.json`
  - 전체 커밋 수: 34
  - 전체 커밋 p95/max(ms): 38.6 / 60.1
  - HomePlanner 포함 커밋 수: 21
  - HomePlanner 커밋 p95/max(ms): 49.7 / 60.1
  - after (PR3 적용 후)
  - Profiler JSON: `tmp/planner/profiling-data.2026. 02. 08..23시 37분 45초-PR3after.json`
  - 전체 커밋 수: 31
  - 전체 커밋 p95/max(ms): 33.0 / 35.3
  - HomePlanner 포함 커밋 수: 19
  - HomePlanner 커밋 p95/max(ms): 33.0 / 33.5
- 결론:
  - before 대비 after에서 전체 커밋 수가 감소(34 -> 31)했고, 커밋 p95가 낮아짐(38.6ms -> 33.0ms).
  - 최대 커밋 시간은 크게 줄어듦(60.1ms -> 35.3ms)으로, 스파이크성 커밋이 완화됨.
  - HomePlanner 포함 커밋도 감소(21 -> 19)했고, HomePlanner p95/max가 크게 안정화됨(49.7/60.1ms -> 33.0/33.5ms).
  - 해석: `refreshKey` 기반 전역 invalidate 제거가 과도한 재렌더/커밋 스파이크를 줄였고, 커밋 분포가 안정화됨.
  - Network(after only) HAR: `tmp/planner/localhost 21시 15분 PR3 after.har`
    - 총 API 요청: 15 (성공 10)
    - duplicate_success_groups: 0 (중복 성공 요청 없음)
    - 상위 요청(성공) 1: `POST /api/token` 1회
    - 상위 요청(성공) 2: `POST /api/fcm-tokens` 1회
    - 상위 요청(성공) 3: `GET /api/day-plan/schedule?date=2026-02-08&page=1&size=10` 1회

### PR-4: 문서/측정 기준 업데이트

- 변경 요약:
- 문서 반영:
  - `docs/wiki/homeplanner-structural-improvement-measurement.md`
  - `docs/wiki/homeplanner-performance-optimization.md`

---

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

Profiler JSON + HAR 반복 저장 작업은 아래 스크립트로 자동화할 수 있다.

- 스크립트: `scripts/profile-capture-har-profiler.mjs`
- npm 실행(React Profiler + 로그인): `pnpm profile:collect -- --url http://localhost:3000/home --label PR3after --profiler react --react-id HomePlanner --login-email "<EMAIL>" --login-password "<PASSWORD>" --runs 3 --record-ms 3000`
- node 직접 실행(CPU): `node scripts/profile-capture-har-profiler.mjs --url http://localhost:3000 --label PR3after --profiler cpu --runs 3`
- 날짜 이동 시나리오 포함: `pnpm profile:collect -- --url http://localhost:3000/home --profiler react --react-id HomePlanner --date-sequence 8,7,8,7,8 --step-delay-ms 700 --label PR3after --runs 3`

지원 옵션:

- `--url <url>`: 측정 대상 URL (필수)
- `--label <name>`: 파일명 라벨 suffix
- `--runs <n>`: 반복 측정 횟수
- `--record-ms <ms>`: 페이지 로드 후 추가 기록 시간
- `--out-dir <path>`: 결과 저장 경로 (기본: `tmp/planner`)
- `--profiler <cpu|react>`: 프로파일 종류 선택
- `--react-id <id>`: React Profiler id 필터 (`react` 모드에서 사용, 기본: `HomePlanner`)
- `--login-email <email>` / `--login-password <pw>`: 자동 로그인 계정
- `--login-url <url>`: 로그인 페이지 URL (기본: 대상 origin + `/login`)
- `--date-sequence <csv>`: 날짜 클릭 시퀀스 (`8,7,8,7,8`)
- `--step-delay-ms <ms>`: 단계 클릭 후 대기 시간
- `--headless`: 헤드리스 실행 (기본은 headed)

환경변수로도 로그인 정보 전달 가능:

- `PROFILE_LOGIN_EMAIL`
- `PROFILE_LOGIN_PASSWORD`
- `E2E_EMAIL` / `E2E_PASSWORD` (기존 e2e 테스트와 동일 키, fallback 지원)
- `PROFILE_DATE_SEQUENCE` (예: `8,7,8,7,8`)

출력 파일:

- `tmp/planner/network-<timestamp>-<label>-r<run>.har`
- `tmp/planner/profiling-data.<timestamp>-<label>-r<run>.json` (`react` 모드)
- `tmp/planner/cpu-profile-<timestamp>-<label>-r<run>.json` (`cpu` 모드)
- `tmp/planner/profile-manifest-<timestamp>-<label>.json`
