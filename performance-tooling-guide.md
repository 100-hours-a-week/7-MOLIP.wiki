# 성능/품질 도구 사용 가이드

## 목적

- HomePlanner를 포함한 페이지 도메인의 성능/품질 측정을 동일한 방식으로 수행하기 위한 공통 가이드다.
- 측정 도구 사용법을 기능 문서와 분리해, 도메인 확장 시에도 동일 절차를 재사용한다.

## 도구 범위

- React DevTools Profiler (커밋/렌더 관찰)
- HAR(Network) 수집 (요청 수/중복 요청/완료 시간 관찰)
- E2E 기반 반복 측정 스크립트 (`tests/e2e/perf-homeplanner.spec.ts`)
- 프로파일 + HAR 동시 수집 스크립트 (`scripts/profile-capture-har-profiler.mjs`)

## 운영 원칙

1. 측정 시나리오는 먼저 `*-measurement-spec.md`에 고정한다.
2. 실측 결과 원본(JSON/HAR)은 `tmp/planner`에 보관한다.
3. 해석 없는 결과는 `*-results-log.md`에 누적한다.
4. 원인 해석은 `*-analysis.md`, 적용 결과는 `*-optimization.md`에만 기록한다.
5. 자동화 실패/환경 이슈는 `*-troubleshooting.md`로 분리한다.

## 문서 연결 규칙

- Profiler 사용 가이드(공통): `profiler-tooling-overview`
- 페이지별 측정 기준: `homeplanner-measurement-spec`
- 누적 결과 로그: `homeplanner-measurement-results-log`
- 자동화 시나리오 가이드: `performance-measurement-automation-guide`
- 자동화 이슈: `performance-automation-troubleshooting`
- 성능 분류 기준: `performance-and-quality-guide`
- 전체 문서 규칙: `wiki-documentation-policy`

## 실제 실행/동기화 경로

1. 측정/분석 문서를 `docs/wiki`에 작성한다.
2. `README.md`와 `homeplanner-issue-document-map.md` 링크를 함께 갱신한다.
3. 아래 스크립트로 위키를 동기화한다.

```bash
./scripts/sync-github-wiki.sh 100-hours-a-week/7-team-temporary-fe --dry-run
./scripts/sync-github-wiki.sh 100-hours-a-week/7-team-temporary-fe -m "docs(wiki): 성능/품질 도구 가이드 반영"
```
