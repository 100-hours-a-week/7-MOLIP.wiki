# HomePlanner 구조개선 전후 측정 기준

## 관련 이슈

- Epic: #163 HomePlanner 구조 리팩토링
- Sub: #191 성능 지표 측정(전/후)

## 관련 문서

- [HomePlanner 측정 해설 (입문용)](homeplanner-measurement-guide)
- [HomePlanner 실측 결과 로그](homeplanner-measurement-results-log)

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
