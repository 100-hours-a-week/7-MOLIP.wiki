# HomePlanner 실측 결과 로그

## 관련 이슈

- Epic: #163 HomePlanner 구조 리팩토링
- Sub: #191 성능 지표 측정(전/후)

## 목적

- 측정 규격(`homeplanner-measurement-spec.md`)에 따라 수집한 실측 결과를 누적 기록한다.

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

---

## PR별 before/after 상세 로그 (Issue #170)

아래 섹션은 `homeplanner-performance-optimization`에서 분리한 **PR 단위 상세 수치 로그**다.  
최적화 보고서에는 요약만 남기고, 상세 수치는 본 문서를 단일 소스로 유지한다.

### PR-1: `useCurrentScheduleQuery` 정책 정리 (네트워크)

- 측정 파일: `tmp/planner/localhost 21시 15분 PR1.har`
- `duplicate_success_requests`: 8 -> 2
- 중복 상위: `GET /api/schedule` 3회 -> 0회
- 중복 상위: `GET /api/day-plan/schedule?date=2026-02-08&page=1&size=10` 2회
- 중복 상위: `GET /api/day-plan/schedule?date=2026-02-15&page=1&size=10` 2회
- 결론: `/api/schedule` 중복 요청이 제거되어 PR1 목표 달성.

### PR-2: `useDayPlanScheduleQuery` 옵션 전달 정리 (네트워크)

- 측정 파일 (before): `tmp/planner/localhost 21시 15분 PR2 before.har`
- 측정 파일 (after): `tmp/planner/localhost 21시 15분 PR2 after.har`
- 시나리오: 로그인 후 `8일 -> 7일 -> 8일 -> 7일 -> 8일`
- `duplicate_success_requests`: 4 -> 1
- 중복 상위(before):
  - `GET /api/day-plan/schedule?date=2026-02-08&page=1&size=10` 4회
  - `GET /api/day-plan/schedule?date=2026-02-07&page=1&size=10` 2회
- 중복 상위(after):
  - `GET /api/day-plan/schedule?date=2026-02-08&page=1&size=10` 2회
- `home_first_core_completion.duration_ms`: 152ms -> 99.9ms
- `home_first_core_completion.request_count`: 9 -> 5
- 결론: 동일 `date/page/size` 중복 요청 감소 및 자동 재요청 안정화.

### PR-3: `refreshKey` invalidate 범위 축소 (Profiler + Network)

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
- Network(after only) HAR: `tmp/planner/localhost 21시 15분 PR3 after.har`
  - 총 API 요청: 15 (성공 10)
  - duplicate_success_groups: 0 (중복 성공 요청 없음)
  - 상위 요청(성공) 1: `POST /api/token` 1회
  - 상위 요청(성공) 2: `POST /api/fcm-tokens` 1회
  - 상위 요청(성공) 3: `GET /api/day-plan/schedule?date=2026-02-08&page=1&size=10` 1회
- 결론:
  - 커밋 수 감소(34 -> 31), p95 개선(38.6ms -> 33.0ms)
  - max 개선(60.1ms -> 35.3ms), 스파이크 완화
  - HomePlanner p95/max 안정화(49.7/60.1ms -> 33.0/33.5ms)

## 관련 문서

- [HomePlanner 구조개선 전후 측정 기준](homeplanner-measurement-spec)
- [HomePlanner 측정 해설 (입문용)](homeplanner-measurement-guide)
