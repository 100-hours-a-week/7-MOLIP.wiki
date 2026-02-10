# Thin BFF 이슈 Close 매핑표 (테스트 제외 합의 버전)

---
Domain: Auth
Page: Thin BFF
Category: 아키텍처 및 규칙 / 이슈 매핑
Related Issues:
- #199
- #200
- #201
- #202
- #203
Related PRs:
- (작성 예정)
---

## 1. 목적

- Thin BFF 트랙 오픈 이슈(#199~#203)의 DoD 충족 여부를 한 화면에서 판단한다.
- 자동화 테스트 항목은 Cloud 팀 합의에 따른 예외 처리 여부를 명시한다.

## 2. 공통 전제

- 테스트 제외 합의 링크: (필수 입력)
- 대체 증빙 문서: [thin-bff-v2-evidence](thin-bff-v2-evidence)

## 3. 이슈별 매핑

### Issue #201 [Task] Thin BFF 쿠키/헤더 전달 규칙 구현

| DoD 항목 | 상태 | 근거 |
|---|---|---|
| 헤더 화이트리스트 정의 | 충족 | `app/api/bff/_lib.ts:3` |
| `Set-Cookie` 전달 정책 | 충족 | `app/api/bff/_lib.ts:75` |
| 쿠키 누락/차단 시 분류 규칙 | 부분 충족 | [thin-bff-cookie-forwarding-troubleshooting](thin-bff-cookie-forwarding-troubleshooting) |
| 공통 유틸/API 준비 | 충족 | `app/api/bff/_lib.ts:56`, `app/api/bff/[...path]/route.ts:18` |
| 단위/통합 테스트 | 예외 | 테스트 제외 합의 링크 필요 |

판정: 조건부 close 가능

### Issue #202 [Task] 인증 API 프록시 경유 1차 전환

| DoD 항목 | 상태 | 근거 |
|---|---|---|
| 1차 전환 API 목록 | 충족 | [auth-login-refresh-structure](auth-login-refresh-structure) |
| FE 호출 경로 프록시 전환 | 충족 | `src/shared/api/endpoints.ts:1` |
| 보호 API/refresh 회귀 수동 확인 | 충족 | [thin-bff-v2-evidence](thin-bff-v2-evidence) |
| 실패 시 사용자 영향 점검 | 부분 충족 | [auth-redirect-control-policy](auth-redirect-control-policy) |
| 인증 실패율/재시도율 개선 여부 | 미충족 | 정량 지표 문서 추가 필요 |

판정: 부분 close 후보  
주요 보완: 개선 지표(수동 집계라도) 1회 기록

### Issue #203 [Task] Thin BFF 관측/배포/롤백 가이드 정리

| DoD 항목 | 상태 | 근거 |
|---|---|---|
| 운영 실행 문서 | 부분 충족 | [thin-bff-proxy-structure](thin-bff-proxy-structure) |
| 장애 대응/롤백 절차 | 부분 충족 | [thin-bff-v2-evidence](thin-bff-v2-evidence) (잔여 리스크) |
| Root/Sub Epic 링크 정리 | 충족 | [auth-login-refresh-structure](auth-login-refresh-structure) |
| 로그 필드/모니터링 지표 명세 | 미충족 | 별도 운영 가이드 문서 필요 |

판정: close 보류 권장

### Issue #200 [Epic] Thin BFF 기반/경계 설계 및 1차 적용

| DoD 항목 | 상태 | 근거 |
|---|---|---|
| 서브이슈 3개 완료 | 미충족 | #203 미완료 |
| 쿠키 이슈 해결 근거 | 충족 | [thin-bff-cookie-forwarding-troubleshooting](thin-bff-cookie-forwarding-troubleshooting) |
| 성능/장애 영향 문서화 | 부분 충족 | [thin-bff-v2-evidence](thin-bff-v2-evidence) |
| 후속 확장 범위 제시 | 부분 충족 | 추가 항목 명시 필요 |

판정: close 보류

### Issue #199 [Root Epic] Frontend Thin BFF 도입

| DoD 항목 | 상태 | 근거 |
|---|---|---|
| 하위 Epic/Task 완료 | 미충족 | #200 미완료 |
| 최소 1개 인증 시나리오 안정 동작 | 조건부 충족 | 토큰 유효 케이스 운영 확인 필요 |
| 위키 문서 링크 정리 | 충족 | [Home](Home) |

판정: close 보류

## 4. close 순서 제안

1. #201 조건부 close (합의 링크 첨부)
2. #202 부분 보완 후 close
3. #203 운영 문서 보강 후 close
4. #200 close
5. #199 close

## 5. 체크리스트

- [ ] Cloud 팀 테스트 제외 합의 링크 첨부
- [ ] `thin-bff-v2-evidence` 문서 링크 첨부
- [ ] 이슈별 코멘트에 잔여 리스크/후속 액션 명시
