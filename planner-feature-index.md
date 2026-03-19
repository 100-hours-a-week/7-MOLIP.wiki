# Planner 도메인 허브 문서

> 이 문서는 **Planner 도메인 단일 진입점(Hub)** 이다.  
> Planner 관련 기능, 구조 기준, 구조 변경 결과, 페이지별 문서를 한 곳에서 탐색할 수 있도록 구성한다.

---

## 1. 도메인 개요 (WHAT)

- Planner 도메인은 일정 계획, 편집, 실행 흐름을 담당한다.
- 포함 페이지:
  - HomePlannerPage
  - EditorPlannerPage
  - TaskBasketPage
- 여러 페이지에서 공통으로 사용되는 상태/흐름은 Planner 도메인 관점에서 관리한다.

관련 문서

- 도메인 개요 상세: (작성 예정)

---

## 2. 구조 기준 및 설계 원칙 (WHY / RULE)

> Planner 도메인의 구조적 기준과 설계 원칙 문서들이다.  
> 기능 설명이나 변경 이력은 포함하지 않는다.

- Planner 도메인 구조 기준: (작성 예정)
- 의존성/레이어 구조 맵: [homeplanner-architecture-dependency-map](homeplanner-architecture-dependency-map)
- 도메인 타입 및 계약 정의: [homeplanner-domain-type-spec](homeplanner-domain-type-spec)
- FSD 경계 적용 사례: [homeplanner-fsd-boundary-application](homeplanner-fsd-boundary-application)

---

## 3. 현재 구조 상태 (Architecture Snapshot)

> Planner 도메인의 현재 구조를 한 눈에 파악하기 위한 문서들이다.

- Planner 전체 구조 맵: [homeplanner-architecture-dependency-map](homeplanner-architecture-dependency-map)
- Planner 구현 구조 맵(최신): [planner-architecture-map](planner-architecture-map)
- Planner Stack Page 의존성/FSD 구조: [planner-stack-page-dependency-architecture](planner-stack-page-dependency-architecture)
- Task/Schedule 페이지 유즈케이스 경계 맵: [planner-task-schedule-page-usecase-dependency-map](planner-task-schedule-page-usecase-dependency-map)
- 도메인 타입/계약 정의: [homeplanner-domain-type-spec](homeplanner-domain-type-spec)
- 페이지별 구조 스냅샷:
  - HomePlanner 구조 스냅샷: [planner-architecture-map](planner-architecture-map)
  - EditorPlanner 구조 스냅샷: (작성 예정)
  - TaskBasket 구조 스냅샷: (작성 예정)

---

## 4. 페이지별 기능 문서 (HOW)

### 4.1 HomePlannerPage

- 페이지 개요: (작성 예정)
- 기능/상태 규격: (작성 예정)
- 트러블슈팅:
  - [HomePlanner Prefetch 취소 요청 트러블슈팅](homeplanner-prefetch-troubleshooting)
  - [HomePlanner 성능 측정 자동화 트러블슈팅](homeplanner-perf-automation-troubleshooting)
- 변경 이력 문서:
  - API 리팩토링: [homeplanner-api-overview](homeplanner-api-overview)
  - 호출부/로그 정리: [homeplanner-callsite-logs-optimization](homeplanner-callsite-logs-optimization)
  - 위젯화 PR 보고서: [homeplanner-widgetization-optimization](homeplanner-widgetization-optimization)
  - 위젯화 ADR: [homeplanner-widgetization-adr](homeplanner-widgetization-adr)
  - 레거시 보고서: [homeplanner-pr-172-report](homeplanner-pr-172-report)

### 4.2 EditorPlannerPage

- 페이지 개요: (작성 예정)
- 기능/상태 규격: (작성 예정)
- 구조/의존성 근거:
  - [Planner Stack Page 의존성/FSD 구조](planner-stack-page-dependency-architecture)
  - [Task/Schedule 페이지 유즈케이스 경계 맵](planner-task-schedule-page-usecase-dependency-map)

### 4.3 TaskBasketPage

- 페이지 개요: (작성 예정)
- 기능/상태 규격: (작성 예정)
- 구조/의존성 근거:
  - [Planner Stack Page 의존성/FSD 구조](planner-stack-page-dependency-architecture)
  - [Task/Schedule 페이지 유즈케이스 경계 맵](planner-task-schedule-page-usecase-dependency-map)

### 4.4 WeeklyReportPage

- 페이지 개요: 주간 플래너 리포트(달성률/버틀러 대화) 화면
- 기능/상태 규격:
  - [주간 플래너 리포트 회귀 시나리오](planner-report-regression-scenarios)
  - [리포트 스트리밍 delta + 최종 sync 아키텍처](planner-report-streaming-final-sync-architecture)

---

## 5. 트러블슈팅 모음

> Planner 기능 구현/운영 과정에서 발생한 요청 폭증/자동화 측정 이슈를 모아둔다.

- Prefetch 취소/중복 요청 이슈: [HomePlanner Prefetch 취소 요청 트러블슈팅](homeplanner-prefetch-troubleshooting)
- HomePlanner 자동 측정 파이프라인 이슈: [HomePlanner 성능 측정 자동화 트러블슈팅](homeplanner-perf-automation-troubleshooting)
- 공통 성능 자동화 운영 이슈: [성능 측정 자동화 트러블슈팅](performance-automation-troubleshooting)

운영 원칙:

- 허브에는 링크와 맥락만 남기고, 재현 로그/측정 산출물은 각 트러블슈팅 문서에 보관한다.
- 성능 실험 결과 수치는 트러블슈팅 문서가 아닌 측정/결과 로그 문서로 분리한다.

---

## 6. 문서 운영 규칙

- 본 문서는 허브 역할만 수행하며 상세 설명을 직접 작성하지 않는다.
- 구조 기준이 변경되면 기준 문서(구조/타입/FSD 적용)를 먼저 수정한다.
- 구조 리팩토링은 구조 스냅샷 또는 변경 이력 문서로 분리한다.
- 성능 측정/최적화 문서는 `03. 성능 & 품질` 섹션 문서를 링크로만 연결한다.

---

## 7. 문서 성격 요약

- 문서 유형: 도메인 허브
- 주요 목적: Planner 도메인 문서 탐색 경로 제공
- 포함하지 않는 내용:
  - 성능 수치
  - 구현 상세 코드
  - PR diff 설명
