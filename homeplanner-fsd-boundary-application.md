# HomePlanner FSD 경계 적용 사례

## 관련 이슈

- Epic: #163 HomePlanner 구조 리팩토링
- Sub: #172 HomePlanner 위젯화(경계/승격 정리)

## 목적

- HomePlanner 리팩토링 과정에서 실제로 어떤 경계 이슈가 발생했고, 어떤 기준으로 분리/승격했는지 기록한다.

## 관련 문서

- [HomePlanner API 리팩토링](homeplanner-api-overview)
- [FSD 경계 규칙 (공통)](homeplanner-fsd-boundary)
- [FSD Store 위치 정책](fsd-store-placement-policy)
- [Auth 경계 어댑터 패턴](auth-boundary-adapter-guide)

## 당시 구조 이슈

- UI가 `apiFetch`/query와 같은 데이터 책임을 일부 직접 수행
- `features/home` 내부에 dayPlan/schedule 관련 API/타입/쿼리키가 혼재
- 경계가 흐려져서 호출부 증가 시 변경 영향이 커지는 상태

## 적용한 경계 정리 방향

### entities 승격 대상

- schedule/dayPlan 도메인 API/타입/쿼리
- feature/UI에 종속되지 않는 데이터 정합성 규칙

### features 유지 대상

- 조회/완료 토글/정렬 같은 사용자 행동 흐름
- 도메인 데이터를 페이지 요구사항에 맞게 조합하는 로직

### widgets/pages 역할

- 화면 조합 및 라우팅 진입점 유지
- 데이터 규칙은 소유하지 않고 feature/entities 결과를 소비

## HomePlanner 적용 가이드

- `useHomePlanner` 훅으로 UI의 데이터 책임 이동
- 쿼리 훅(`useCurrentScheduleQuery` 등)을 model/api로 분리
- entities 승격 확정 시 타입/쿼리키를 entities 레이어로 이동

## store 경계 적용 사례

### 원칙

> "여러 곳에서 쓰인다"는 이유만으로 shared에 두지 않는다.  
> store 위치는 재사용 범위가 아니라 의미/책임으로 결정한다.

### 적용 예시

- 도메인 상태(store)는 entities로 이동
- UI 보조 상태만 shared store로 유지

## auth store 사례

### 문제

`auth.store.ts`가 shared에 있으면 사용자 도메인 의미가 분리되고 경계가 붕괴될 수 있음.

### 조치

- auth 상태를 user 도메인으로 승격
- shared는 직접 store 소유 대신 핸들러/어댑터 방식으로 연결

### 기대 효과

- 도메인 경계 명확화
- 전역 리렌더 확산 위험 감소
- 의존성 방향 관리 용이

## 결정 기록

- [ ] 승격 여부 결정일:
- [ ] 결정자:
- [ ] 근거:

