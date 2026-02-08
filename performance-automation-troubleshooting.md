# 성능 측정 자동화 트러블슈팅 (공통)

## 목적

- 도메인 공통 성능 자동화 과정에서 발생하는 실행/환경/산출물 이슈를 기록한다.
- 특정 도메인 문서와 분리해 재사용 가능한 해결 절차를 유지한다.

## 대표 증상

1. 동일 PR인데 before/after 지표 편차가 크게 발생
2. Profiler JSON 또는 HAR 중 하나만 누락
3. 라벨/회차 규칙 불일치로 비교 대상이 섞임
4. 실행 환경(로그인 상태/서버 상태) 차이로 결과 재현 실패

## 원인 패턴

1. 수동 시나리오 실행으로 입력 순서/타이밍이 달라짐
2. 단일 도구만 수집하여 교차 검증 불가
3. 파일명 규칙 미준수로 before/after 매칭 실패
4. 환경 변수/로그인 계정/기준 데이터 불일치

## 해결 절차

1. 시나리오를 E2E 코드로 고정
2. 같은 run에서 `Profiler JSON + HAR + manifest` 동시 수집
3. `PERF_LABEL`, `PERF_RUNS` 규칙 통일
4. 결과는 `results-log`에 누적, 해석은 `analysis/optimization`으로 분리
5. 이상치 run은 로그만 남기고 비교 집계에서 제외 기준 명시

## 재발 방지 규칙

1. PR 성능 비교는 자동화 측정 결과를 우선 근거로 사용
2. before/after는 같은 시나리오 문서와 같은 라벨 규칙 사용
3. HAR 단독/Profiler 단독 첨부 금지 (세트 첨부 원칙)
4. 새 도메인 측정 추가 시 먼저 `*-measurement-spec` 작성

## 관련 문서

- 자동화 시나리오 가이드: [performance-measurement-automation-guide](performance-measurement-automation-guide)
- 공통 도구 사용법: [성능최적화-도구-사용법](성능최적화-도구-사용법)
- Planner 성능 인덱스: [planner-performance-index](planner-performance-index)
