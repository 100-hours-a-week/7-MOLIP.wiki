# HomePlanner 구조개선 전후 측정 기준

## 관련 이슈

- Epic: #163 HomePlanner 구조 리팩토링
- Sub: #191 성능 지표 측정(전/후)

## 이것도 렌더링과 관련 있나?

- 관련 있다. 다만 `직접 렌더 최적화`가 아니라 `데이터 흐름/요청 구조 변경`을 통해 렌더 패턴이 간접적으로 바뀌는 유형이다.
- 예: 중복 요청 감소 -> 상태 업데이트 횟수 감소 -> commit 수 감소

---

## 사람이 이해하는 설명 (로그/수치 최소화)

이 섹션은 "수치 이해"가 목적이 아니라, 나중에 다시 봐도 한 번에 이해되는 설명을 목표로 한다.

### 1) “반복된다”는 말의 의미

> 화면이 한 번 바뀌어도 되는 상황인데, React가 같은 화면을 여러 번 다시 만들고 있었다는 뜻이다.

### 2) 정상적인 경우(이상적 흐름)

```text
사용자 행동 1번
→ 화면 계산 1번
→ 화면에 반영 1번
→ 끝
```

즉, render 1회 + commit 1회로 끝난다.

### 3) 실제로 관측된 흐름(문제 상황)

```text
사용자 행동 1번
→ 화면 계산
→ 화면 반영
→ useEffect 실행
→ 상태 변경
→ 화면 계산(다시)
→ 화면 반영
→ useEffect 실행
→ 상태 변경
→ 화면 계산(또 다시)
→ 화면 반영
```

즉, 한 번만 해도 되는 일을 3~5번 반복하는 구조였다.

### 4) 왜 “구조 문제”라고 판단했나

핵심은 "큰 숫자"가 아니라 "연속으로 반복"이다.

- 20ms 한 번은 문제 아님
- 20ms가 연속으로 반복되면 구조 문제

### 5) 반복이 생기는 가장 흔한 이유

React가 “아직 할 일이 남았다”고 판단하는 경우다. 보통 원인은 둘 중 하나다.

1. `useEffect` 안에서 `setState`
2. API 응답 후 `setState`

즉, 화면을 그린 뒤에 “아, 이것도 바꿔야지” 하면서 다시 렌더를 예약하는 코드가 있다.

### 6) 한 줄 요약(이해 포인트)

> 화면을 다 그린 뒤에 다시 화면을 바꾸는 코드가 있어서 React가 여러 번 렌더하고 있었다.

### 7) 비유로 보면

정상:

```text
도면 그리고 → 집 짓기 → 끝
```

현재:

```text
도면 그리고 → 집 짓기
→ 아 창문 위치 바꿀게
→ 도면 다시 그림 → 집 다시 짓기
→ 아 문도 바꿀게
→ 도면 다시 그림 → 집 다시 짓기
```

집을 못 짓는 게 아니라, 괜히 여러 번 짓고 있었던 것이다.

### 8) 지금 단계에서 이것만 기억

- 숫자를 외울 필요 없음
- "render가 몇 ms"는 지금은 중요하지 않음

이 한 문장만 기억하면 된다.

> 화면을 그린 뒤에 다시 바꾸는 코드가 있어서 React가 여러 번 렌더했다.

---

## 전/후 비교 시 최소 측정 항목

1. React Profiler

- 총 commit 수
- 대상 컴포넌트 updater commit 수 (`HomePlanner`, 필요 시 `DateSwapText`)
- commit `p95`, `max`

2. 네트워크/API

- 시나리오별 총 요청 수
- 중복 요청 수(같은 endpoint/같은 파라미터)
- 첫 화면 진입 시 필요한 핵심 요청 완료까지 시간

3. 쿼리/데이터 정합성

- 동일 액션에서 invalidate/refetch 횟수
- 화면 복귀 시 재조회 횟수(과다 refetch 여부)

---

## 지표 정의 (Profiler)

아래 지표는 `commit 단위` 기준이다. 즉, "컴포넌트 렌더 시간"이 아니라 "커밋 전체 비용"이다.

- `commit_count`
  동일 시나리오에서 발생한 커밋 수. 많을수록 UI 업데이트가 자주 발생했다는 의미.
- `updater commit_count`
  특정 컴포넌트가 참여한 커밋 수. 렌더 전파 빈도를 보는 지표.
- `p95_ms`
  커밋 시간의 95퍼센타일. "최악은 아니지만 자주 느려지는 수준"을 의미.
- `p99_ms`
  커밋 시간의 99퍼센타일. 희귀하지만 체감 가능한 끊김 구간.
- `max_ms`
  단일 커밋의 최대 시간. 최악 구간이 얼마나 느렸는지 확인.
- `avg_ms`
  커밋 평균 시간. 평균이 낮아도 `p95/p99`가 높으면 체감 끊김이 생길 수 있음.
- `sum_ms`
  모든 커밋 시간 합. "전체 렌더 비용 총량"에 가깝다.

해석 기준(권장):

- 16ms 이하: 60fps 기준 안전
- 20ms 이상: 프레임 드랍 가능
- 30ms 이상: 체감 끊김 가능

주의:

- `updater`의 `p95/max`는 "그 커밋 전체 비용"이다. 컴포넌트 단독 비용이 아니다.
- 개발 모드(StrictMode) 측정은 중복 커밋/중복 요청이 섞일 수 있다.

---

## 지표 정의 (Network)

- `total_entries`
  HAR에 기록된 전체 네트워크 이벤트 수(정적 리소스 포함).
- `backend_api_total`
  API 호스트에 대한 전체 요청 수.
- `backend_api_business_total`
  OPTIONS/preflight를 제외한 "실제 비즈니스 API" 요청 수.
- `backend_api_success_total`
  2xx 응답만 집계한 성공 요청 수.
- `backend_api_non_success_total`
  2xx가 아닌 응답 수. 실패/리트라이 가능성 확인.
- `unique_success_endpoint_params`
  성공 요청을 `method + full URL` 기준으로 유니크 집계한 수.
- `duplicate_success_requests`
  성공 요청 중 동일 `method + full URL`이 반복된 횟수.
- `home_first_core_completion_ms`
  홈 첫 진입에서 핵심 요청들이 완료될 때까지의 시간.
  스크립트는 "홈 렌더에 필요한 핵심 API 묶음"의 첫 요청 시작부터 마지막 응답까지를 측정한다.

해석 기준(권장):

- `duplicate_success_requests`가 0에 가까울수록 구조 개선 효과가 크다.
- `home_first_core_completion_ms`는 낮을수록 첫 진입 체감이 좋아진다.

---

## 측정 시나리오 고정 (HomePlanner Core v1)

아래 순서를 before/after에서 동일하게 수행한다.

1. 로그인

- 로그인 완료 후 홈 화면 진입 대기

2. 홈 조회

- 홈 최초 로딩(스켈레톤/로딩 문구) 종료 대기

3. 주간 플랜 이동

- `next` 2회 -> `prev` 2회
- 각 클릭마다 렌더/로딩 종료 후 다음 동작 수행

4. `2026-02-08` 확인

- 날짜 선택 후 해당 날짜 데이터 로딩 종료 대기

5. `2026-02-07` 확인 + 무한스크롤 1회

- 날짜 선택 후 리스트 하단 sentinel이 노출되도록 스크롤
- load more 1회 완료 대기

6. `2026-02-08` 재확인

- 다시 날짜 선택 후 로딩 종료 대기

7. `2026-02-07` 재확인

---

## 측정 시나리오 고정 (HomePlanner Core v2)

Playwright 기반 perf 시나리오 (tests/e2e/perf-homeplanner.spec.ts)

1. 로그인

- 로그인 완료 후 홈 화면 진입 대기

2. 홈 조회

- 홈 진입 후 로딩 종료 대기

3. 주간 플랜 이동

- `next` 2회 -> `prev` 2회
- 각 클릭마다 렌더/로딩 종료 후 다음 동작 수행

4. 날짜 확인 시퀀스

- `2026-02-09` -> `2026-02-10` -> `2026-02-09` -> `2026-02-10` -> `2026-02-09`
- 각 클릭마다 로딩 종료 대기

---

## 문서에 남길 결과 포맷

- before/after 표 1개로 고정
- 항목: `commit 수 / p95 / max / 총 API 요청 수 / 중복 요청 수`
- 결론 1줄: `개선됨/유지/회귀`

---

## 실측 결과 (2026-02-07 21:15, 단일 측정)

분석 파일:

- 기준값: `tmp/planner/profiling-data.2026. 02. 07..21시 15분 26초.json`

사용 스크립트:

```bash
./scripts/profile-react-commit-stats.sh -f "tmp/planner/profiling-data.2026. 02. 07..21시 15분 26초.json" -c HomePlanner --json
./scripts/profile-react-commit-stats.sh -f "tmp/planner/profiling-data.2026. 02. 07..21시 15분 26초.json" -c DateSwapText --json
./scripts/profile-react-commit-stats.sh -f "tmp/planner/profiling-data.2026. 02. 07..21시 15분 26초.json"
./scripts/profile-har-network-stats.sh -f "tmp/planner/localhost network 21시 15분.har"
```

### 1) HomePlanner updater 기준값

| Metric       | Value (21:15) |
| ------------ | ------------: |
| commit_count |            49 |
| p95_ms       |          33.0 |
| max_ms       |          56.3 |
| avg_ms       |          11.4 |
| p99_ms       |          45.8 |

### 2) DateSwapText updater 기준값

| Metric       | Value (21:15) |
| ------------ | ------------: |
| commit_count |             8 |
| p95_ms       |          11.5 |
| max_ms       |          11.5 |
| avg_ms       |           5.6 |
| sum_ms       |          44.7 |

### 3) 전체 commit 기준값

| Metric            | Value (21:15) |
| ----------------- | ------------: |
| all_commits_count |            65 |
| p95_ms            |          33.0 |
| max_ms            |          56.3 |
| avg_ms            |           9.9 |
| p99_ms            |          45.8 |

### 4) Network baseline (HAR, 21:15)

분석 파일:

- `tmp/planner/localhost network 21시 15분.har`

| Metric                                    | Value (21:15) |
| ----------------------------------------- | ------------: |
| total_entries                             |           107 |
| backend_api_total                         |            53 |
| backend_api_business_total (OPTIONS 제외) |            45 |
| backend_api_success_total                 |            36 |
| backend_api_non_success_total             |             9 |
| unique_success_endpoint_params            |            28 |
| duplicate_success_requests                |             8 |
| home_first_core_completion_ms             |         142.8 |

중복 상위 요청:

- `5x` `GET /api/day-plan/schedule?date=2026-02-07&page=1&size=10`
- `3x` `GET /api/schedule`
- `2x` `GET /api/day-plan/schedule?date=2026-02-14&page=1&size=10`
- `2x` `GET /api/day-plan/schedule?date=2026-02-08&page=1&size=10`

### 해석 (단일 측정)

- 이 값들은 `before/after 비교`가 아닌 `기준값(baseline)`이다.
- 다음 구조개선 이후 동일 시나리오로 다시 측정해, 이 기준값과 비교한다.

### 다음 액션

1. 동일 시나리오로 2~3회 추가 측정 후 중앙값 기준 확정

2. 구조개선 후 같은 시나리오 재측정

- 이 섹션의 기준값과 동일 항목 비교

3. Network 지표 동시 수집

- 총 요청 수/중복 요청 수/핵심 요청 완료 시간을 함께 기록해 원인 구분

---

## 실측 결과 (HomePlanner Core v2, 2026-02-08 15:42, 단일 측정)

분석 파일:

- Profiler: `tmp/planner/profiling-data.2026-02-08T15-42-19-181Z-homeplanner-perf-r1.json`
- HAR: `tmp/planner/network-2026-02-08T15-42-19-181Z-homeplanner-perf-r1.har`

### 1) HomePlanner updater (Core v2)

| Metric       | Value (15:42) |
| ------------ | ------------: |
| commit_count |            37 |
| p95_ms       |           6.4 |
| p99_ms       |           6.7 |
| max_ms       |           7.1 |
| avg_ms       |           2.9 |
| sum_ms       |         108.0 |

### 2) 전체 commit (Core v2)

| Metric            | Value (15:42) |
| ----------------- | ------------: |
| all_commits_count |            37 |
| p95_ms            |           6.4 |
| p99_ms            |           6.7 |
| max_ms            |           7.1 |
| avg_ms            |           2.9 |
| sum_ms            |         108.0 |

### 3) Network (HAR, Core v2)

| Metric                                    | Value (15:42) |
| ----------------------------------------- | ------------: |
| total_entries                             |            68 |
| backend_api_total                         |            20 |
| backend_api_business_total (OPTIONS 제외) |            20 |
| backend_api_success_total                 |            15 |
| backend_api_non_success_total             |             5 |
| unique_success_endpoint_params            |            15 |
| duplicate_success_requests                |             0 |
