# 03. Performance & Quality 가이드

## 목적

이 섹션은 기능 구현과 분리된 관점에서, 서비스의 성능과 품질을 어떻게 관찰하고 분석하고 개선했는지를 기록한다.

기능 문서가 "무엇을 만들었는가"를 다룬다면, 이 섹션은 "그 기능이 어떤 품질 상태에 있었고, 왜 문제였으며, 어떻게 개선되었는가"에 집중한다.

## 구성 원칙

성능/품질 문서는 도메인이 아니라 행위(목적) 기준으로 분류한다.

- 측정: 어떻게 관찰했는가
- 분석: 왜 문제가 발생했는가
- 개선: 무엇을 바꾸었는가
- 트러블슈팅: 과정에서 어떤 시행착오가 있었는가

## 03-1. 측정 & 관찰

성능 문제를 판단하기 전, 어떤 도구와 기준으로 상태를 관찰했는지를 기록한다.

- 성능 측정 시나리오
- 사용한 도구(Profiler, Metrics 등)
- 관찰 결과(해석 이전 단계)

### 포함 문서

- `homeplanner-structural-improvement-measurement`
- `homeplanner-profiler-overview`
- `homeplanner-rendering-profiler-analysis`
- `editorplanner-measurement-spec` (작성 예정)
- `performance-measurement-automation-guide`

## 03-2. 원인 분석

측정 결과를 바탕으로 성능 저하의 원인을 구조적으로 분석한다.

- 렌더링 구조 문제
- 상태 흐름 문제
- 아키텍처적 병목

### 포함 문서

- `homeplanner-performance-root-cause-analysis`
- `editorplanner-analysis` (작성 예정)

## 03-3. 최적화 & 개선

분석 결과를 바탕으로 실제로 적용한 개선 사항과 그 결과를 정리한다.

- 적용한 변경 사항
- 트레이드오프
- 개선 전/후 비교

### 포함 문서

- `homeplanner-performance-optimization`
- `editorplanner-improvement-options` (작성 예정)
- `editorplanner-optimization` (작성 예정)

## 03-4. 트러블슈팅 & 자동화

성능 측정 및 개선 과정에서 발생한 도구, 환경, 자동화 관련 문제와 해결 기록을 다룬다.

- 측정이 실패한 원인
- 자동화 과정에서의 이슈
- 재발 방지를 위한 정리

### 포함 문서

- `performance-automation-troubleshooting`
- `homeplanner-prefetch-troubleshooting`
- `editorplanner-troubleshooting` (작성 예정)

## 문서 활용 가이드

권장 읽기 순서:

1. `03-1 측정 & 관찰`에서 측정 기준을 먼저 확인
2. `03-2 원인 분석`에서 원인 구조를 해석
3. `03-3 최적화 & 개선`에서 실제 적용 변경과 결과 확인
4. `03-4 트러블슈팅 & 자동화`에서 운영 이슈/재발 방지 확인
