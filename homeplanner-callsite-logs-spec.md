# HomePlanner 호출부/로그 정리 보고서 (Issue #171)

## 관련 이슈

- Epic: #163 HomePlanner API 정리 및 위젯화 준비
- Sub: #171 HomePlanner 호출부/로그 정리

## 문서 역할

- `#171`의 목적/범위/완료 기준을 고정한다.
- `#170`(API/쿼리 정책)과 `#172`(위젯화/구조 분리) 사이에서,
  호출부 단순화와 로그 기준 정리를 별도로 추적한다.

## 목적

- HomePlanner 호출 지점을 단순화해 추적 포인트를 명확히 만든다.
- UI 컴포넌트 내부의 임시/중복 콘솔 로그를 제거하거나 기준을 통일한다.

## 범위

- 포함:
  - `src/pages/home/HomePage.tsx`의 `<HomePlanner />` 호출부
  - `src/features/home/ui/HomePlanner.tsx` 및 인접 UI의 로그 정리
  - 필요 시 `shared` 로깅 유틸 경로 통일
- 제외:
  - 쿼리 정책 튜닝(`#170`)
  - 위젯화/모듈 분리(`#172`)
  - 성능 수치 측정 자체(`#191`)

## 완료 기준

- HomePlanner 호출부가 단일 책임으로 정리됨
- 불필요한 console 로그 제거 또는 로깅 기준 문서화 완료
- 동작/UX 회귀 없음

## 확인 체크리스트

- [ ] HomePage에서 HomePlanner 호출 props가 실제 사용과 일치하는지
- [ ] HomePlanner 내부 `console.log/error`가 운영 노이즈를 유발하지 않는지
- [ ] 디버그가 필요하면 공통 채널(shared logger/debug)로 통일됐는지
- [ ] 로그 제거로 디버깅/운영 대응이 어려워지지 않았는지

## 타 이슈와의 연결

- `#170`: 호출부 정리 후 쿼리 정책 변경 영향 범위를 좁힐 수 있음
- `#172`: 호출부/로그가 정리돼야 위젯화 리팩토링 diff를 작게 유지 가능
- `#191`: 측정 시 불필요 로그 노이즈를 줄여 해석 오류를 방지

## 실행 결과 문서

- [HomePlanner 호출부/로그 정리 실행 보고서](homeplanner-callsite-logs-optimization)
