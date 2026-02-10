# FSD 경계 규칙

## 참고 링크

- [TIL: FSD 레이어 정의](https://github.com/100-hours-a-week/KTB_RAN_TIL/blob/main/React/Architecture/%EB%A0%88%EC%9D%B4%EC%96%B4.md)

## 문서 목적

- 프로젝트 전반에서 `app -> pages -> widgets -> features -> entities -> shared` 경계를 동일 기준으로 적용하기 위한 공통 규칙을 정의한다.
- 특정 도메인(HomePlanner 등)의 구현 상세가 아니라, 코드 리뷰/리팩토링 시 공통 판정 기준을 제공한다.

## 적용 범위

- 본 문서는 모든 페이지 도메인(Planner/Chat/Retro 등)에 공통 적용한다.
- 도메인 특화 적용 사례는 별도 문서로 분리한다.

## 레이어 참조 순서(고정)

`app -> pages -> widgets -> features -> entities -> shared`

### 의존성 원칙

- 상위 레이어는 하위 레이어를 참조할 수 있다.
- 하위 레이어는 상위 레이어를 참조할 수 없다.
- 동일 레이어 수평 의존은 금지한다. (`features/A -> features/B`, `entities/user -> entities/task` 금지)

## 레이어 책임(참조 순서 기준)

### 1) app

- 앱 전역 설정/초기화/Provider 구성
- 런타임 공통 정책(로그/모니터링/전역 설정)
- 비즈니스 유스케이스 구현 금지

### 2) pages

- 라우팅 진입점
- 페이지 단위 오케스트레이션(여러 widgets/features 조합)
- 공통 재사용 목적이 없는 화면 전용 흐름

### 3) widgets

- 재사용 가능한 화면 조합 블록
- entities/features를 묶어 UI 섹션 단위로 제공
- 도메인 핵심 규칙 소유 금지

### 4) features

- 사용자 행동/유스케이스 단위 흐름
- 여러 entities를 조합한 비즈니스 상호작용
- 단일 페이지 전용 흐름은 pages 우선

### 5) entities

- 도메인 데이터 모델, 쿼리, 정합성 규칙
- 여러 feature에서 재사용되는 도메인 로직
- 엔티티 간 직접 수평 참조는 원칙적으로 금지

### 6) shared

- 도메인 의미가 없는 공용 유틸/인프라/저수준 UI
- 전역 헬퍼/공통 라이브러리 래퍼
- 비즈니스 규칙 포함 금지

## 허용/금지 예시

- 허용: `pages -> features`, `features -> entities`, `entities -> shared`
- 금지: `shared -> entities`, `entities -> features`, `features -> widgets`, `pages -> app`
- 금지: 동일 레이어 수평 의존(예: `features/home -> features/chat`)

## 배치 기준(판단 템플릿)

아래 순서대로 판단한다.

1. 앱 전역 설정/초기화인가? -> `app`
2. 특정 라우트/페이지 오케스트레이션인가? -> `pages`
3. 재사용 가능한 화면 조합 블록인가? -> `widgets`
4. 사용자 행동(유스케이스)인가? -> `features`
5. 도메인 모델/정합성인가? -> `entities`
6. 어느 도메인에도 속하지 않는 공용 도구인가? -> `shared`

## 경계 판단 질문

1. 이 코드는 도메인 의미를 갖는가?
2. 여러 페이지/유스케이스에서 재사용되는가?
3. UI 조합 책임인가, 도메인 규칙 책임인가?
4. 특정 페이지에만 종속되는가?
5. 이 의존성이 참조 순서(`app -> ... -> shared`)를 역행하는가?

## 승격/이동 체크리스트

- [ ] 여러 features/pages에서 공통으로 쓰이는 도메인 타입/쿼리인가?
- [ ] 도메인 정합성 규칙을 UI와 분리해야 하는가?
- [ ] 특정 화면 흐름에 종속되지 않는가?
- [ ] shared에 두었을 때 도메인 경계가 무너질 위험은 없는가?
- [ ] 레이어 참조 순서를 위반하지 않는가?
- [ ] 동일 레이어 수평 의존을 만들지 않았는가?

## PR 리뷰 체크포인트

- [ ] 신규 파일 배치가 본 문서의 배치 기준과 일치한다.
- [ ] import 방향이 참조 순서 규칙을 위반하지 않는다.
- [ ] 도메인 상태/store가 shared에 새로 추가되지 않았다.
- [ ] 페이지 전용 로직을 features로 과승격하지 않았다.
- [ ] 변경된 경계가 관련 문서(맵/리포트)에 반영되었다.

## store 위치 원칙

- store 위치는 재사용 횟수가 아니라 **도메인 의미와 책임**으로 결정한다.
- 도메인 상태 store를 shared에 두지 않는다.
- 상세 기준은 아래 문서를 따른다.

- [FSD Store 위치 정책](fsd-store-placement-policy)
- [Auth 경계 어댑터 패턴](auth-boundary-adapter-guide)

## 도메인별 적용 사례

- HomePlanner 경계 적용 사례/이행 기록:
  - [HomePlanner FSD 경계 적용 사례](homeplanner-fsd-boundary-application)
