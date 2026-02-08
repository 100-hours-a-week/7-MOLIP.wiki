# HomePlanner 측정 결과 로그

## 관련 이슈

- Epic: #163 HomePlanner 구조 리팩토링
- Sub: #191 성능 지표 측정(전/후)

## 목적

- `homeplanner-structural-improvement-measurement`
- `homeplanner-performance-optimization`
- `homeplanner-performance-root-cause-analysis`

위 3개 문서에 분산된 측정 수치를 **실측 로그 형식으로 누적 보관**한다.

## 로그 기록 규칙

- 해석/결론 없이 `시점 + 입력 파일 + 지표`만 기록한다.
- 같은 시나리오의 before/after는 같은 블록에서 함께 기록한다.
- 지표 출처가 문서인 경우 출처 문서를 같이 남긴다.

---

## Run Log A (2026-02-07 19:11, Profiler)

- 출처 문서: `homeplanner-structural-improvement-measurement`
- 입력 파일: `tmp/planner/profiling-data.2026. 02. 07..19시 11분 37초.json`

| Metric | Value |
| --- | ---: |
| all_commits_count | 66 |
| longest_commit_ms | 28.4 |
| homeplanner_updater_commit_count | 36 |
| homeplanner_updater_total_ms | 317.5 |
| homeplanner_updater_avg_ms | 8.8 |
| homeplanner_updater_p50_ms | 6.3 |
| homeplanner_updater_p90_ms | 13.8 |
| homeplanner_updater_p95_ms | 23.1 |
| homeplanner_updater_max_ms | 26.9 |

---

## Run Log B (2026-02-07 21:15, Baseline)

- 출처 문서:
  - `homeplanner-structural-improvement-measurement`
  - `homeplanner-performance-optimization`
- 입력 파일:
  - Profiler: `tmp/planner/profiling-data.2026. 02. 07..21시 15분 26초.json`
  - HAR: `tmp/planner/localhost network 21시 15분.har`

### Profiler - HomePlanner updater

| Metric | Value |
| --- | ---: |
| commit_count | 49 |
| p95_ms | 33.0 |
| p99_ms | 45.8 |
| max_ms | 56.3 |
| avg_ms | 11.4 |

### Profiler - DateSwapText updater

| Metric | Value |
| --- | ---: |
| commit_count | 8 |
| p95_ms | 11.5 |
| max_ms | 11.5 |
| avg_ms | 5.6 |
| sum_ms | 44.7 |

### Profiler - 전체 commit

| Metric | Value |
| --- | ---: |
| all_commits_count | 65 |
| p95_ms | 33.0 |
| p99_ms | 45.8 |
| max_ms | 56.3 |
| avg_ms | 9.9 |

### Network - baseline

| Metric | Value |
| --- | ---: |
| total_entries | 107 |
| backend_api_total | 53 |
| backend_api_business_total | 45 |
| backend_api_success_total | 36 |
| backend_api_non_success_total | 9 |
| unique_success_endpoint_params | 28 |
| duplicate_success_requests | 8 |
| home_first_core_completion_ms | 142.8 |

중복 상위 요청:

- `5x` `GET /api/day-plan/schedule?date=2026-02-07&page=1&size=10`
- `3x` `GET /api/schedule`
- `2x` `GET /api/day-plan/schedule?date=2026-02-14&page=1&size=10`
- `2x` `GET /api/day-plan/schedule?date=2026-02-08&page=1&size=10`

---

## Run Log C (PR-1 네트워크 전/후)

- 출처 문서: `homeplanner-performance-optimization`
- 입력 파일: `tmp/planner/localhost 21시 15분 PR1.har`

| Metric | Before | After |
| --- | ---: | ---: |
| duplicate_success_requests | 8 | 2 |
| `GET /api/schedule` duplicate | 3 | 0 |

---

## Run Log D (PR-2 네트워크 전/후)

- 출처 문서: `homeplanner-performance-optimization`
- 입력 파일:
  - before: `tmp/planner/localhost 21시 15분 PR2 before.har`
  - after: `tmp/planner/localhost 21시 15분 PR2 after.har`
- 시나리오: `8일 -> 7일 -> 8일 -> 7일 -> 8일`

| Metric | Before | After |
| --- | ---: | ---: |
| duplicate_success_requests | 4 | 1 |
| `GET /api/day-plan/schedule?date=2026-02-08&page=1&size=10` | 4 | 2 |
| `GET /api/day-plan/schedule?date=2026-02-07&page=1&size=10` | 2 | - |
| home_first_core_completion.duration_ms | 152.0 | 99.9 |
| home_first_core_completion.request_count | 9 | 5 |

---

## Run Log E (PR-3 Profiler 전/후)

- 출처 문서: `homeplanner-performance-optimization`
- 입력 파일:
  - before: `tmp/planner/profiling-data.2026. 02. 08..17시 40분 34초-PR3.json`
  - after: `tmp/planner/profiling-data.2026. 02. 08..23시 37분 45초-PR3after.json`

### 전체 commit

| Metric | Before | After |
| --- | ---: | ---: |
| all_commits_count | 34 | 31 |
| p95_ms | 38.6 | 33.0 |
| max_ms | 60.1 | 35.3 |

### HomePlanner 포함 commit

| Metric | Before | After |
| --- | ---: | ---: |
| homeplanner_commit_count | 21 | 19 |
| homeplanner_p95_ms | 49.7 | 33.0 |
| homeplanner_max_ms | 60.1 | 33.5 |

### PR-3 after network

- 입력 파일: `tmp/planner/localhost 21시 15분 PR3 after.har`

| Metric | Value |
| --- | ---: |
| total_api_requests | 15 |
| success_requests | 10 |
| duplicate_success_groups | 0 |

---

## Run Log F (HomePlanner Core v2, 2026-02-08 15:42)

- 출처 문서: `homeplanner-structural-improvement-measurement`
- 입력 파일:
  - Profiler: `tmp/planner/profiling-data.2026-02-08T15-42-19-181Z-homeplanner-perf-r1.json`
  - HAR: `tmp/planner/network-2026-02-08T15-42-19-181Z-homeplanner-perf-r1.har`

### Profiler - HomePlanner updater

| Metric | Value |
| --- | ---: |
| commit_count | 37 |
| p95_ms | 6.4 |
| p99_ms | 6.7 |
| max_ms | 7.1 |
| avg_ms | 2.9 |
| sum_ms | 108.0 |

### Profiler - 전체 commit

| Metric | Value |
| --- | ---: |
| all_commits_count | 37 |
| p95_ms | 6.4 |
| p99_ms | 6.7 |
| max_ms | 7.1 |
| avg_ms | 2.9 |
| sum_ms | 108.0 |

### Network

| Metric | Value |
| --- | ---: |
| total_entries | 68 |
| backend_api_total | 20 |
| backend_api_business_total | 20 |
| backend_api_success_total | 15 |
| backend_api_non_success_total | 5 |
| unique_success_endpoint_params | 15 |
| duplicate_success_requests | 0 |

---

## Run Log G (Raw Trace Snapshot, Root Cause 문서 기준)

- 출처 문서: `homeplanner-performance-root-cause-analysis`
- 입력 파일: `060deb76-2aab-4b39-af95-62d546f1224b.json`
- 기준 필드: `batchUID`, `type`, `duration`, `lanes`

| batchUID | lane | render_ms | commit_ms | passive_effects_ms |
| ---: | ---: | ---: | ---: | ---: |
| 19 | 2 | 20.5 | 27.8 | 25.0 |
| 22 | 2 | 6.7 | 1.1 | 0.4 |
| 33 | 2 | 8.8 | 1.0 | - |
| 44 | 2 | 18.4 | 13.5 | 11.9 |
| 49 | 2 | 9.2 | 0.5 | 0.3 |
| 51 | 2 | 8.8 | 0.9 | 0.3 |
| 52 | 2 | 8.0 | 1.0 | - |
| 53 | 2 | 30.3 | 1.7 | - |
| 54 | 2 | 57.0 | 4.8 | 3.2 |
| 57 | 2 | 20.4 | 6.6 | 4.9 |

## 관련 문서

- [HomePlanner 구조개선 전후 측정 기준](homeplanner-structural-improvement-measurement)
- [HomePlanner 성능 최적화 보고서](homeplanner-performance-optimization)
- [HomePlanner 성능 원인 분석 (Root Cause)](homeplanner-performance-root-cause-analysis)
