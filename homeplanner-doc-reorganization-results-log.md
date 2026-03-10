# HomePlanner 문서 재정리 로그

## 목적

- `7-team-temporary-fe.wiki` 문서를 "한 페이지 = 한 주제" 원칙으로 정리한 변경 내역을 추적한다.
- 내용 누락 여부를 검증할 수 있도록, 이동/분리 기록을 남긴다.

## 재정리 원칙

1. 내용 삭제 금지
2. 혼합 주제는 문서 분리
3. 각 문서에 `관련 이슈`를 명시
4. 이슈별 문서 진입점은 `README.md`, `homeplanner-issue-document-map.md`에서 제공

## 이동/분리 내역

### `homeplanner-performance-optimization.md`

- 변경 전:
  - `#170 실행 보고` + `#191 원인 분석/반복성 증명/자동측정 운영`이 한 문서에 혼재
- 변경 후:
  - `#170 실행 보고` 중심으로 유지
  - 아래 섹션을 신규 문서로 분리

분리된 신규 문서:

- `homeplanner-performance-analysis.md`
  - `현재 상황 요약`
  - `문제 분석`
  - `지표 -> 코드 -> 에픽 연결`
  - `반복성 증명`
  - `As-Is/To-Be 흐름`
  - `반복 측정 자동화`

### `README.md`

- 이슈별 그룹(163/170/171/172/191)으로 재편
- 대표 문서와 보조 문서를 분리해 탐색 경로를 단순화

### `homeplanner-issue-document-map.md`

- `관련 문서` 나열에서 `대표 보고서/기준/트러블슈팅` 역할 구분 방식으로 정리
- 신규 문서(`homeplanner-performance-analysis.md`) 매핑 추가

## 누락 방지 체크

- [x] 기존 `homeplanner-performance-optimization.md` 상세 분석 내용은 신규 문서로 이동됨
- [x] 기존 문서에서 이동 경로 링크 제공
- [x] 이슈별 진입점(`README.md`, `homeplanner-issue-document-map.md`) 갱신
