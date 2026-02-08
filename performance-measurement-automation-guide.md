# 성능 자동화 시나리오 가이드

## 목적

- 특정 도메인에 종속되지 않는 공통 방식으로 성능 측정 시나리오를 자동 실행한다.
- 수동 측정 편차를 줄이고, before/after 비교의 재현성을 높인다.

## 적용 범위

- Planner, Chat, Retro 등 페이지 도메인 공통
- 실행 단위: 동일 시나리오 + 동일 라벨(run) + 동일 산출물 세트

## 표준 측정 원칙

1. 시나리오는 코드로 고정한다.
2. 같은 run에서 Profiler JSON과 HAR를 함께 수집한다.
3. 결과 파일명은 `<timestamp>-<label>-r<run>` 규칙을 유지한다.
4. 비교는 같은 시나리오/같은 라벨 규칙에서만 수행한다.

## 권장 실행 흐름

1. 도메인별 측정 기준 문서(`*-measurement-spec`)를 먼저 확정
2. E2E 시나리오 실행
3. Profiler JSON + HAR + manifest 저장 확인
4. `*-results-log`에 해석 없는 결과만 누적
5. 해석은 `*-analysis`, 적용 결과는 `*-optimization`에 분리 기록

## 공통 실행 예시

```bash
PROFILE_LOGIN_EMAIL="<EMAIL>" \
PROFILE_LOGIN_PASSWORD="<PASSWORD>" \
E2E_BASE_URL="http://localhost:3000" \
PERF_LABEL="domain-perf" \
PERF_RUNS=3 \
pnpm test:e2e tests/e2e/perf-homeplanner.spec.ts
```

## 산출물 규칙

- HAR: `tmp/planner/network-<timestamp>-<label>-r<run>.har`
- Profiler JSON: `tmp/planner/profiling-data.<timestamp>-<label>-r<run>.json`
- Manifest: `tmp/planner/profile-manifest-<timestamp>-<label>.json`

## 문서 연결

- 공통 도구 사용법: [성능최적화-도구-사용법](성능최적화-도구-사용법)
- 공통 도구 가이드: [performance-tooling-guide](performance-tooling-guide)
- 공통 자동화 이슈: [performance-automation-troubleshooting](performance-automation-troubleshooting)
- Planner 성능 인덱스: [planner-performance-index](planner-performance-index)
