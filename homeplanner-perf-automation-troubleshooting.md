# HomePlanner 성능 측정 자동화 트러블슈팅

## 관련 이슈

- Epic: #163 HomePlanner 구조 리팩토링
- Sub: #191 성능 지표 측정(전/후)
- 연계: #170 HomePlanner API 정리 및 위젯화 준비
- 연계: #172 HomePlanner 위젯화

## 배경

HomePlanner 성능 개선을 진행하면서 before/after를 수동으로 측정했다.  
하지만 수동 측정은 실행자/타이밍/동작 순서에 따라 결과 편차가 커서, 지표 비교의 신뢰도가 낮아졌다.

## 문제 정의

수동 측정 방식의 핵심 문제는 아래 4가지였다.

1. 시나리오 편차

- 날짜 클릭 순서, 클릭 간격, 주 이동 횟수가 매번 달라짐

2. 계측 누락

- Profiler JSON만 저장하거나 HAR만 저장하는 경우가 발생

3. 비교 불가능성

- 같은 PR인데도 서로 다른 시나리오/환경으로 측정되어 before/after 비교가 왜곡됨

4. 재실행 비용

- 동일 절차를 반복 수행하는 데 시간이 많이 들고 실수 가능성이 높음

## 목표

아래 조건을 만족하는 자동화 측정 파이프라인을 만든다.

1. 고정된 시나리오를 코드로 실행
2. run 단위로 `React Profiler JSON + HAR`를 동시에 수집
3. 출력 파일명을 규칙화해 비교 대상을 명확히 유지
4. 동일 명령으로 반복 측정 가능

## 해결 전략

Playwright 기반 통합 측정 테스트를 도입했다.

- 시나리오 실행: `tests/e2e/perf-homeplanner.spec.ts`
- 산출물 저장: `tmp/planner/*.har`, `tmp/planner/profiling-data.*.json`, `tmp/planner/profile-manifest-*.json`
- Profiler 수집 연결: `src/features/home/ui/HomePlanner.tsx`의 `React.Profiler` onRender 이벤트

핵심은 "동일 시나리오를 코드로 강제하고", "동일 run에서 HAR/Profiler를 함께 저장"하는 것이다.

## 구현 내용

### 1) 고정 시나리오 실행 (E2E)

`tests/e2e/perf-homeplanner.spec.ts`에서 아래 시나리오를 고정 실행한다.

- 홈 진입/로딩 대기
- 주 이동: `next -> next -> prev -> prev`
- 날짜 확인: `2026-02-09 -> 2026-02-10 -> 2026-02-09 -> 2026-02-10 -> 2026-02-09`
- 단계별 `/api/day-plan/schedule` 응답 및 홈 로딩 종료 대기

이 구조로 측정 절차 편차를 제거했다.

### 2) React Profiler JSON 수집

`src/features/home/ui/HomePlanner.tsx`에서 `Profiler id="HomePlanner"`를 사용한다.

- 측정 플래그: `window.__MOLIP_PROFILE_CAPTURE__`
- 누적 버퍼: `window.__MOLIP_PROFILE_ENTRIES__`
- 수집 항목: `phase`, `actualDuration`, `baseDuration`, `startTime`, `commitTime`

E2E 종료 시 버퍼를 DevTools 유사 포맷(`dataForRoots[].commitData`)으로 변환해 JSON으로 저장한다.

### 3) HAR 동시 수집

Playwright `browser.newContext({ recordHar })`를 사용해 같은 run의 네트워크를 HAR로 저장한다.

즉, 한 run에서 렌더(commit)와 네트워크를 항상 함께 분석할 수 있다.

### 4) 반복 실행/라벨링

환경변수(`PERF_LABEL`, `PERF_RUNS`)로 라벨과 반복 횟수를 제어한다.  
파일명에 `<timestamp>-<label>-r<run>`을 포함해 비교 대상을 추적 가능하게 만들었다.

## 실행 가이드

```bash
PROFILE_LOGIN_EMAIL="<EMAIL>" \
PROFILE_LOGIN_PASSWORD="<PASSWORD>" \
E2E_BASE_URL="http://localhost:3000" \
PERF_LABEL="homeplanner-perf" \
PERF_RUNS=3 \
pnpm test:e2e tests/e2e/perf-homeplanner.spec.ts
```

## 산출물

아래 3종을 한 세트로 사용한다.

1. HAR

- `tmp/planner/network-<timestamp>-<label>-r<run>.har`

2. React Profiler JSON

- `tmp/planner/profiling-data.<timestamp>-<label>-r<run>.json`

3. 실행 매니페스트

- `tmp/planner/profile-manifest-<timestamp>-<label>.json`

## 개선 효과

1. 재현성 확보

- 측정자에 관계없이 같은 시나리오를 반복 실행 가능

2. 해석 정확도 향상

- 동일 run 기준으로 렌더(commit)와 네트워크를 교차 검증 가능

3. PR 비교 품질 향상

- before/after에 대해 `commit_count`, `p95/max`, 중복 요청 수를 같은 조건으로 비교 가능

4. 운영 비용 절감

- 수동 측정 대비 누락/실수 감소, 재측정 속도 개선

## 운영 규칙

1. PR 성능 비교는 E2E 자동측정 결과를 우선 근거로 사용
2. before/after 모두 같은 `PERF_LABEL` 규칙과 시나리오를 유지
3. 지표 보고 시 HAR 단독/Profiler 단독이 아닌 세트(HAR+Profiler+manifest)로 첨부

## 한계와 다음 단계

1. 외부 네트워크/백엔드 상태에 따른 편차는 여전히 존재
2. 필요 시 CI 환경에서 정해진 시간대/고정 데이터로 반복 측정 파이프라인 구축
3. PR 템플릿에 성능 측정 결과 섹션을 추가해 누락 방지

## 관련 문서

- [HomePlanner 측정 결과 로그](homeplanner-measurement-results-log)
