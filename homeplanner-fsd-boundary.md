# FSD 경계 규칙 (공통)

## 문서 목적

- 프로젝트 전반에서 `shared / entities / features / widgets / pages` 경계를 동일 기준으로 적용하기 위한 공통 규칙을 정의한다.
- 특정 도메인(HomePlanner 등)의 구현 이슈가 아니라, 문서/코드 리뷰 시 공통 판단 기준을 제공한다.

## 적용 범위

- 본 문서는 모든 페이지 도메인(Planner/Chat/Retro 등)에 공통 적용한다.
- 도메인 특화 사례는 별도 문서로 분리한다.

## 레이어 책임

### shared

- 도메인 의미가 없는 공용 유틸/인프라/저수준 UI
- 비즈니스 규칙 포함 금지

### entities

- 도메인 데이터 모델, 쿼리, 정합성 규칙
- 여러 feature에서 재사용되는 도메인 로직

### features

- 사용자 행동/유스케이스 단위 흐름
- entities를 조합해서 실제 기능 수행

### widgets

- 화면 조합/레이아웃 책임
- 여러 feature/entities를 페이지에 맞게 묶는 계층

### pages

- 라우팅 진입점
- 위젯 조합과 페이지 단위 정책 적용

## 경계 판단 기준

아래 질문으로 위치를 결정한다.

1. 이 코드가 특정 도메인 의미를 갖는가?
2. 여러 유스케이스에서 공통 재사용되는가?
3. UI 조합 책임인가, 도메인 규칙 책임인가?
4. 특정 페이지에만 종속되는가?

## 승격/이동 체크리스트

- [ ] 여러 feature에서 공통으로 쓰이는 도메인 타입/쿼리인가?
- [ ] 도메인 정합성 규칙을 UI와 분리해야 하는가?
- [ ] 특정 화면 흐름에 종속되지 않는가?
- [ ] shared에 두었을 때 도메인 경계가 무너질 위험은 없는가?

## store 위치 원칙 (요약)

- store 위치는 재사용 횟수가 아니라 **도메인 의미와 책임**으로 결정한다.
- 도메인 상태 store를 shared에 두지 않는다.
- 상세 기준은 아래 문서를 따른다.

- [FSD Store 위치 정책](fsd-store-placement-policy)
- [Auth 경계 어댑터 패턴](auth-boundary-adapter-guide)

## 도메인별 적용 사례

- HomePlanner 경계 적용 사례/이행 기록:
  - [HomePlanner FSD 경계 적용 사례](homeplanner-fsd-boundary-application)

