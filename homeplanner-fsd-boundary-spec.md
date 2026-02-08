# HomePlanner FSD 경계/승격 정리

## 관련 이슈

- Epic: #163 HomePlanner 구조 리팩토링
- Sub: #172 HomePlanner 위젯화(경계/승격 정리)

## 목적

- HomePlanner 리팩토링 과정에서 **entities / features / widgets 경계**를 명확히 정리한다.
- schedule/dayPlan 관련 API/타입의 **entities 승격 여부**를 결정하기 위한 근거를 남긴다.

---

## 관련 문서

- [HomePlanner API 리팩토링(EPIC-2 / sub-epic2-1)](homeplanner-api-overview)
- [FSD Store 위치 정책](fsd-store-placement-policy)
- [Auth 경계 어댑터 패턴](auth-boundary-adapter-guide)

---

## 현재 구조 요약

- UI가 `apiFetch`/query와 같은 데이터 책임을 일부 직접 수행
- `features/home` 내부에 dayPlan/schedule 관련 API/타입/쿼리키가 섞여 있음

---

## 경계 기준(요약)

### entities

- 도메인 데이터(예: schedule, dayPlan)의 **핵심 타입/쿼리/정합성 로직**
- feature/UI에 종속되지 않는 **재사용 가능한 데이터 규칙**

### features

- 사용자의 행동/유스케이스(조회/완료 토글/정렬 등)
- entities 데이터를 **어떻게 사용하는지**에 대한 흐름

### widgets

- 화면 조립(여러 feature/entity를 결합)
- 페이지 수준에서 **레이아웃/조합** 책임

---

## 승격 후보 체크리스트

- [ ] 해당 타입/쿼리가 **여러 feature에서 공통 사용**되는가?
- [ ] 도메인 규칙(검증/정합성)이 **UI와 무관하게 유지**되어야 하는가?
- [ ] API/쿼리키가 **특정 기능 흐름에 종속되지 않는가?**

**예시**  
schedule/dayPlan 관련 API/타입/쿼리키는 위 조건을 만족하면 entities 승격 대상으로 본다.

---

## HomePlanner 리팩토링 적용 가이드

- `useHomePlanner` 훅으로 UI의 데이터 책임을 이동
- `useCurrentScheduleQuery`와 같은 쿼리 훅을 model/api로 분리
- entities 승격이 확정되면:
  - 타입/쿼리키를 `entities/schedule`로 이동
  - features는 entities를 소비하는 형태로 재정렬

---

## 결정 기록 (추가)

- [ ] 승격 여부 결정일:
- [ ] 결정자:
- [ ] 근거:
