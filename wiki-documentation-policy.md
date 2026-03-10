# Wiki 문서 구조/네이밍 컨벤션 정책

## 목적

- `7-team-temporary-fe.wiki` 문서를 페이지 단위 도메인 + 행위(Action) 기준으로 일관되게 운영한다.
- 문서 확장 시 상위 구조는 유지하고, 문서 추가만으로 확장 가능하도록 고정 규칙을 둔다.
- 작성자/리뷰어가 문서 책임(scope)과 위치를 빠르게 판단하도록 표준 체크리스트를 제공한다.

## 핵심 원칙

1. 도메인은 기능 묶음이 아니라 페이지 단위다.

- 예: `HomePlannerPage`, `EditorPlannerPage`, `TaskBasketPage`, `ChatRoomPage`, `RetroPage`

2. 성능/품질 문서는 도메인 폴더가 아니라 행위 기준으로 분류한다.

- `Measurement & Observability`
- `Analysis & Root Cause`
- `Optimization & Improvement`
- `Troubleshooting & Automation`

3. 상위 사이드바 구조는 고정하고, 확장은 문서 추가로만 수행한다.
4. Epic 이슈는 최소 1개 이상의 위키 문서(설계/아키텍처/운영 기준 중 하나)를 반드시 남긴다.
5. Epic 종료 전, 이슈 본문 또는 댓글에 해당 위키 문서 링크를 명시해야 한다.

## `_Sidebar.md` 권장 구조 예시

```md
### Wiki Index

- [Home](Home)

### 00. 프로젝트 개요

- [서비스 정의](service-overview)
- [기술 스택](tech-stack)

### 01. 아키텍처 및 규칙

- [FSD 경계 규칙](fsd-boundary-policy)
- [스토어 위치 정책](store-placement-policy)

### 01-1. 공통 가이드 & 도구

- [성능/품질 도구 가이드](performance-tooling-guide)

### 02. 기능 문서 (페이지 단위 도메인)

- HomePlannerPage
  - [개요](homeplanner-overview)
  - [기능/상태 규격](homeplanner-spec)
- EditorPlannerPage
  - [개요](editorplanner-overview)
  - [기능/상태 규격](editorplanner-spec)
- TaskBasketPage
  - [개요](taskbasket-overview)
  - [기능/상태 규격](taskbasket-spec)
- ChatRoomPage
  - [개요](chatroom-overview)
  - [기능/상태 규격](chatroom-spec)
- RetroPage
  - [개요](retropage-overview)
  - [기능/상태 규격](retropage-spec)

### 03. 성능 & 품질

#### 03-1. Measurement & Observability

- [HomePlanner 측정 기준](homeplanner-measurement-spec)
  - [HomePlanner 측정 결과 로그](homeplanner-results-log)
- [EditorPlanner 측정 기준](editorplanner-measurement-spec)

#### 03-2. Analysis & Root Cause

- [HomePlanner 원인 분석](homeplanner-analysis)
  - [HomePlanner 구조/의존성 맵](homeplanner-map)

#### 03-3. Optimization & Improvement

- [HomePlanner 개선 옵션](homeplanner-improvement-options)
- [HomePlanner 최적화 결과](homeplanner-optimization)

#### 03-4. Troubleshooting & Automation

- [HomePlanner 트러블슈팅](homeplanner-troubleshooting)
  - [HomePlanner 자동화 트러블슈팅](homeplanner-perf-automation-troubleshooting)

### 04. 회고 & 프로세스

- [리팩토링 회고](refactor-retrospective)
- [문서 재구성 로그](doc-reorganization-log)

### 99. Archive

- [Archive Index](archive-index)
```

## 파일명 규칙

- 성능/품질 문서는 prefix로 페이지 도메인을 구분한다.
- 예: `homeplanner-*`, `editorplanner-*`, `taskbasket-*`, `chatroom-*`, `retropage-*`

| suffix                     | 책임                          | 포함 금지 항목            |
| -------------------------- | ----------------------------- | ------------------------- |
| `*-overview.md`            | 페이지/도메인 개요            | 원인 분석, 성능 수치 결과 |
| `*-spec.md`                | 고정 기준/규격/계약           | 실행 결과, 누적 로그      |
| `*-analysis.md`            | 원인 분석                     | 적용 결과, PR 결과 보고   |
| `*-improvement-options.md` | 개선안 후보/트레이드오프      | 실제 적용 결과            |
| `*-optimization.md`        | 실제 적용 변경 + 전/후 결과   | 옵션 비교만 있는 문서     |
| `*-results-log.md`         | 회차별 결과 누적 로그         | 원인 해석, 결론           |
| `*-troubleshooting.md`     | 단일 이슈 해결 기록           | 전사 전략/정책            |
| `*-adr.md`                 | 아키텍처 의사결정 기록        | 실행 결과/성능 수치 보고  |
| `*-policy.md`              | 공통 정책/규칙 문서           | 특정 PR 결과              |
| `*-map.md`                 | 구조/의존성/레이어 다이어그램 | 회고, 수치 해석           |
| `*-guide.md`               | 도구/운영/읽는 법 가이드      | 정책 확정, 결과 결론      |

## 분리/개명 규칙

### 언제 문서를 분리해야 하는가

- 한 문서에 서로 다른 행위가 섞인 경우
- 예: `spec + results-log`, `analysis + optimization`, `policy + troubleshooting`

### 언제 suffix를 변경해야 하는가

- 문서 주 책임이 현재 suffix와 다를 때
- 예: 결과 수치가 중심인데 `*-analysis.md`로 되어 있으면 `*-results-log.md` 또는 `*-optimization.md`로 변경

### 규칙 위반 판단 기준

- 문제 정의 + 실행 결과 + 트러블슈팅이 한 문서에 함께 있는 경우
- 정책 문서에 특정 PR 수치/실험 결과가 포함된 경우
- 결과 로그 문서에 원인 결론이 들어간 경우

## 문서 추가 체크리스트

1. 문서가 단일 책임(한 행위)인지 확인
2. prefix가 페이지 도메인과 일치하는지 확인
3. suffix가 책임과 일치하는지 확인
4. 상위 카테고리(`02`, `03-1`~`03-4`)를 먼저 확정
5. 보조 문서(`map`, `guide`, `adr`)는 상위 문서 아래 들여쓰기 배치
6. `7-team-temporary-fe.wiki/Home.md`와 이슈-문서 매핑(`homeplanner-issue-document-map.md`) 동시 갱신
7. Wiki 동기화 전에 dry-run으로 변경 파일 확인
8. Epic 이슈라면 설계/아키텍처 위키 문서 최소 1건 작성 및 링크 확인

## 실제 반영 절차 (7-team-temporary-fe.wiki -> GitHub Wiki)

1. `7-team-temporary-fe.wiki` 문서 수정/추가
2. 인덱스/매핑 문서 갱신

- `7-team-temporary-fe.wiki/Home.md`
- `7-team-temporary-fe.wiki/homeplanner-issue-document-map.md`

3. dry-run 확인

```bash
./scripts/sync-github-wiki.sh 100-hours-a-week/7-team-temporary-fe --dry-run
```

4. 실제 동기화

```bash
./scripts/sync-github-wiki.sh 100-hours-a-week/7-team-temporary-fe -m "docs(wiki): 문서 구조/네이밍 컨벤션 반영"
```

5. Wiki `Home`/`_Sidebar` 노출 확인

## 관련 문서

- [Wiki Index](README)
- [03. Performance & Quality 가이드](performance-and-quality-guide)
- [성능/품질 도구 사용 가이드](performance-tooling-guide)
