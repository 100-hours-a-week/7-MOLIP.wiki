# Proxy 이슈 Close 매핑표 (테스트 제외 합의 버전)

---

Domain: Auth
Page: Proxy
Category: 아키텍처 및 규칙 / 이슈 매핑
Related Issues:

- #199
- #200
- #201
- #202
- #203
  Related PRs:
- #225
- #226

---

## 1. 목적

- Proxy 트랙 이슈(#199~#203)의 DoD 충족 상태를 한 화면에서 점검한다.
- 테스트 제외 합의(단위/통합 미작성) 하에서 문서/수동 검증 근거를 함께 관리한다.

## 2. 공통 전제

- 테스트 제외 합의 링크: (필수 입력)
- 대체 증빙 문서: [proxy-v2-evidence](proxy-v2-evidence)

## 3. 이슈별 매핑

### Issue #201 [Task] Proxy 쿠키/헤더 전달 규칙 구현

| DoD 항목                    | 상태 | 근거                                                                               |
| --------------------------- | ---- | ---------------------------------------------------------------------------------- |
| 헤더 화이트리스트 정의      | 충족 | `app/api/bff/_lib.ts:3`                                                            |
| `Set-Cookie` 전달 정책      | 충족 | `app/api/bff/_lib.ts:75`                                                           |
| 쿠키 누락/차단 시 분류 규칙 | 충족 | [proxy-cookie-forwarding-troubleshooting](proxy-cookie-forwarding-troubleshooting) |
| 공통 유틸/API 준비          | 충족 | `app/api/bff/_lib.ts:56`, `app/api/bff/[...path]/route.ts:18`                      |
| 단위/통합 테스트            | 예외 | 테스트 제외 합의 링크 필요                                                         |

판정: close 완료

### Issue #202 [Task] 인증 API 프록시 경유 1차 전환

| DoD 항목                        | 상태 | 근거                                                                   |
| ------------------------------- | ---- | ---------------------------------------------------------------------- |
| 1차 전환 API 목록               | 충족 | [auth-login-refresh-structure](auth-login-refresh-structure)           |
| FE 호출 경로 프록시 전환        | 충족 | `src/shared/api/endpoints.ts:1`                                        |
| 보호 API/refresh 회귀 수동 확인 | 충족 | [proxy-v2-evidence](proxy-v2-evidence)                                 |
| 실패 시 사용자 영향 점검        | 충족 | [auth-redirect-control-policy](auth-redirect-control-policy)           |
| 인증 실패율/재시도율 관측 기준  | 충족 | [proxy-observability-rollout-guide](proxy-observability-rollout-guide) |

판정: close 완료

### Issue #203 [Task] Proxy 관측/배포/롤백 가이드 정리

| DoD 항목                     | 상태 | 근거                                                                                                                 |
| ---------------------------- | ---- | -------------------------------------------------------------------------------------------------------------------- |
| 운영 실행 문서               | 충족 | [proxy-observability-rollout-guide](proxy-observability-rollout-guide)                                               |
| 장애 대응/롤백 절차          | 충족 | [proxy-observability-rollout-guide](proxy-observability-rollout-guide) (6~7절)                                       |
| Root/Sub Epic 링크 정리      | 충족 | [auth-login-refresh-structure](auth-login-refresh-structure), [proxy-api-expansion-scope](proxy-api-expansion-scope) |
| 로그 필드/모니터링 지표 명세 | 충족 | [proxy-observability-rollout-guide](proxy-observability-rollout-guide) (3~4절)                                       |

판정: close 가능

### Issue #200 [Epic] Proxy 기반/경계 설계 및 1차 적용

| DoD 항목              | 상태      | 근거                                                                                                           |
| --------------------- | --------- | -------------------------------------------------------------------------------------------------------------- |
| 서브이슈 3개 완료     | 부분 충족 | #201, #202 완료 / #203 close 대기                                                                              |
| 쿠키 이슈 해결 근거   | 충족      | [proxy-cookie-forwarding-troubleshooting](proxy-cookie-forwarding-troubleshooting)                             |
| 성능/장애 영향 문서화 | 충족      | [proxy-v2-evidence](proxy-v2-evidence), [proxy-observability-rollout-guide](proxy-observability-rollout-guide) |
| 후속 확장 범위 제시   | 충족      | [proxy-api-expansion-scope](proxy-api-expansion-scope)                                                         |

판정: #203 close 후 즉시 close 가능

### Issue #199 [Root Epic] Frontend Proxy 도입

| DoD 항목                         | 상태      | 근거                                                                                                 |
| -------------------------------- | --------- | ---------------------------------------------------------------------------------------------------- |
| 하위 Epic/Task 완료              | 부분 충족 | #200 close 대기                                                                                      |
| 최소 1개 인증 시나리오 안정 동작 | 충족      | [auth-login-refresh-structure](auth-login-refresh-structure), [proxy-v2-evidence](proxy-v2-evidence) |
| 위키 문서 링크 정리              | 충족      | [auth-feature-index](auth-feature-index)                                                             |

판정: #200 close 후 close 가능

## 4. close 순서 제안

1. #203 close
2. #200 close
3. #199 close

## 5. 체크리스트

- [ ] Cloud 팀 테스트 제외 합의 링크 첨부
- [ ] `proxy-v2-evidence` 링크 첨부
- [ ] `proxy-observability-rollout-guide` 링크 첨부
- [ ] `proxy-api-expansion-scope` 링크 첨부
