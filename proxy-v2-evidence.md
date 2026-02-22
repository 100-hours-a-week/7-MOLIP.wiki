# Proxy V2 대체 증빙 리포트

---

Domain: Auth
Page: Proxy
Category: 아키텍처 및 규칙 / 증빙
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

- Proxy V2 범위(#199~#203)의 산출물을 테스트 코드 없이 검증하기 위한 대체 증빙 문서다.
- Cloud 팀과의 합의에 따라 자동화 테스트(단위/통합) 항목은 예외로 처리하고, 구현 근거 + 수동 검증 로그로 대체한다.

## 2. 테스트 제외 합의

- 합의 주체: FE + Cloud 팀
- 합의 내용: V2 범위에서 단위/통합 테스트 코드는 작성하지 않고 수동 검증 + 운영 문서로 대체
- 합의 링크: (이슈 코멘트 또는 회의록 링크 입력)
- 합의 일시: 2026-02-10

## 3. 구현 근거 (코드 증빙)

| 항목                                               | 근거 파일                                            |
| -------------------------------------------------- | ---------------------------------------------------- |
| 업스트림 URL 조합 (`API_PROXY_TARGET`)             | `app/api/bff/_lib.ts:40`                             |
| 요청 헤더 allowlist 전달                           | `app/api/bff/_lib.ts:3`                              |
| 응답 hop-by-hop 제거 + `Set-Cookie` 보존           | `app/api/bff/_lib.ts:75`                             |
| 공통 프록시 라우트 핸들러                          | `app/api/bff/[...path]/route.ts:18`                  |
| 프록시 실패 시 502 fallback                        | `app/api/bff/[...path]/route.ts:42`                  |
| FE API 기본 경로를 `/api/bff`로 고정               | `src/shared/api/endpoints.ts:1`                      |
| refresh 요청 시 쿠키 포함 (`credentials: include`) | `src/shared/auth/auth.service.ts:19`                 |
| 401 처리 책임을 `AuthService`로 집중               | `src/shared/auth/auth.service.ts:44`                 |
| `apiFetch`에서 하드 리다이렉트 제거                | `src/shared/api/apiFetch.ts:79`                      |
| 미들웨어 보호 경로 1차 차단(쿠키 기준)             | `middleware.ts:5`                                    |
| 앱 시작 시 refresh 1회 부트스트랩                  | `app/providers.tsx:50`                               |
| 클라이언트 라우트 가드 단일화                      | `src/features/auth/guard/ui/AuthRouteWatcher.tsx:16` |

## 4. 수동 검증 로그 (대체 검증)

검증 일시: 2026-02-10

### 4.1 프록시 경유 refresh 호출 응답 확인

- 실행 명령:

```bash
curl -i -X PUT http://localhost:3000/api/bff/token \
  -H 'Content-Type: application/json' \
  -H 'Cookie: refreshToken=<redacted>'
```

- 관찰 결과:
  - HTTP 401 응답 수신
  - 본문: `{"status":"UNAUTHORIZED","message":"유효하지 않은 토큰입니다.","data":null}`
  - 결론: 요청은 FE -> BFF -> Upstream 경로로 정상 전달되며, 실패 원인은 프록시 차단이 아닌 업스트림 토큰 검증 단계

### 4.2 업스트림 직접 호출 비교

- 실행 명령:

```bash
curl -i -X PUT https://stg.molip.today/api/token \
  -H 'Content-Type: application/json' \
  -H 'Cookie: refreshToken=<redacted>'
```

- 관찰 결과:
  - 동일한 401 응답과 메시지 반환
  - 결론: BFF 계층과 무관하게 업스트림에서 토큰을 invalid 처리

### 4.3 보호 경로 접근 정책 확인

- 정책 근거:
  - 비공개 경로 + `refreshToken` 미보유 -> 로그인 리다이렉트 (`middleware.ts:9`)
  - 공개 경로(`/login`, `/sign-up`)는 통과 (`src/shared/auth/auth.routes.ts:1`)

## 5. 운영 문서 근거

- 아키텍처: [proxy-structure](proxy-structure)
- 쿠키 전달 트러블슈팅: [proxy-cookie-forwarding-troubleshooting](proxy-cookie-forwarding-troubleshooting)
- 로그인/토큰 갱신 흐름: [auth-login-refresh-structure](auth-login-refresh-structure)
- 인증 리다이렉트 정책: [auth-redirect-control-policy](auth-redirect-control-policy)
- 관측/배포/롤백 가이드: [proxy-observability-rollout-guide](proxy-observability-rollout-guide)
- 후속 확장 범위(API 목록): [proxy-api-expansion-scope](proxy-api-expansion-scope)

## 6. 잔여 리스크

- refresh 401 상황에서 RT 무효화(`Set-Cookie Max-Age=0`) 여부는 백엔드 정책에 의존
- 정량 지표(실패율/지연) 자동 집계가 아직 없어 수동 관찰 기반 운영이 필요
- 테스트 제외 합의 링크가 이슈 코멘트에 남지 않으면 DoD 예외 근거가 부족해질 수 있음

## 7. 결론

- 테스트 코드 없이도 구현 근거와 수동 검증 로그로 V2 범위의 동작/경계는 증빙 가능
- 이슈 close 시에는 반드시 "테스트 제외 합의 링크 + 본 문서 링크"를 함께 첨부해야 한다
