# Proxy 관측/배포/롤백 운영 가이드

---

Domain: Auth
Page: Proxy
Category: 아키텍처 및 규칙 / 운영 가이드
Related Issues:

- #203
- #200
  Related PRs:
- (작성 예정)

---

## 1. 목적

- Proxy 운영 중 장애를 빠르게 탐지하고, 원인 파악 후 안전하게 롤백하기 위한 공통 실행 문서를 정의한다.
- 운영자/개발자가 같은 기준으로 사용할 로그 필드 표준과 모니터링 지표를 명시한다.

## 2. 적용 범위

- 프록시 엔드포인트: `/api/bff/**`
- 인증 핵심 경로: `/api/bff/token`
- 주요 관련 파일:
  - `app/api/bff/[...path]/route.ts`
  - `app/api/bff/_lib.ts`
  - `src/shared/auth/auth.service.ts`

## 3. 로그 필드 표준

아래 필드를 프록시 계층 로그의 최소 공통 스키마로 사용한다.

| 필드                 | 타입             | 필수 | 설명                                                                   |
| -------------------- | ---------------- | ---- | ---------------------------------------------------------------------- |
| `timestamp`          | string(ISO-8601) | Y    | 로그 발생 시각                                                         |
| `requestId`          | string           | Y    | 요청 단위 추적 ID                                                      |
| `path`               | string           | Y    | 클라이언트 요청 경로 (`/api/bff/...`)                                  |
| `method`             | string           | Y    | HTTP 메서드                                                            |
| `upstreamUrl`        | string           | Y    | 업스트림 최종 호출 URL                                                 |
| `upstreamStatus`     | number           | Y    | 업스트림 응답 status                                                   |
| `durationMs`         | number           | Y    | 프록시 요청 처리 시간                                                  |
| `cookieForwarded`    | boolean          | Y    | 업스트림 요청에 `Cookie` 전달 여부                                     |
| `setCookieForwarded` | boolean          | Y    | 클라이언트 응답에 `Set-Cookie` 전달 여부                               |
| `errorType`          | string           | N    | 실패 유형(`upstream_4xx`,`upstream_5xx`,`network_error`,`proxy_error`) |
| `userAgentHash`      | string           | N    | UA 원문 대신 해시(PII 최소화)                                          |

권장 규칙:

- 로그에는 토큰/쿠키 원문 값을 남기지 않는다.
- 사용자 식별자는 원문 대신 해시/익명화 값만 사용한다.

### 3.1 로그 예시

성공 예시:

```json
{
  "timestamp": "2026-02-10T10:30:12.123Z",
  "requestId": "bff-9f1c4f5f",
  "path": "/api/bff/token",
  "method": "PUT",
  "upstreamUrl": "https://stg.molip.today/api/token",
  "upstreamStatus": 200,
  "durationMs": 142,
  "cookieForwarded": true,
  "setCookieForwarded": true
}
```

실패 예시:

```json
{
  "timestamp": "2026-02-10T10:31:44.240Z",
  "requestId": "bff-86d7a99d",
  "path": "/api/bff/token",
  "method": "PUT",
  "upstreamUrl": "https://stg.molip.today/api/token",
  "upstreamStatus": 401,
  "durationMs": 101,
  "cookieForwarded": true,
  "setCookieForwarded": false,
  "errorType": "upstream_4xx"
}
```

## 4. 모니터링 지표 정의

| 지표                            | 정의                             | 집계 구간 | 기준/알림                    |
| ------------------------------- | -------------------------------- | --------- | ---------------------------- |
| `bff_proxy_request_count`       | `/api/bff/**` 총 요청 수         | 5분       | 추세 확인용                  |
| `bff_proxy_error_rate`          | `(5xx + network_error) / total`  | 5분       | 3% 초과 10분 지속 시 경고    |
| `bff_proxy_p95_latency_ms`      | 프록시 처리시간 p95              | 5분       | 800ms 초과 10분 지속 시 경고 |
| `bff_auth_refresh_401_rate`     | `/api/bff/token` PUT 중 401 비율 | 15분      | 30% 초과 시 조사             |
| `bff_cookie_forward_miss_count` | `cookieForwarded=false` 건수     | 15분      | 1건 이상 발생 시 즉시 조사   |

운영 메모:

- V2에서는 자동 대시보드가 없어 수동 로그 집계를 허용한다.
- 최소 주기: 배포일 + 익일 1회, 이슈 대응 시 수시.

## 5. 배포 체크리스트

배포 전:

- `NEXT_PUBLIC_API_BASE_URL`이 `/api/bff`인지 확인
- `API_PROXY_TARGET`이 올바른 백엔드(`/api` 포함)인지 확인
- `/api/bff/token` 로그인/리프레시 수동 호출 점검

배포 직후(30분 내):

- `bff_proxy_error_rate` 급증 여부 확인
- `bff_auth_refresh_401_rate` 급증 여부 확인
- 로그인/새로고침/보호 API 1회씩 스모크 확인

## 6. 롤백 절차

### 6.1 롤백 트리거

- `bff_proxy_error_rate`가 기준 초과 상태로 10분 이상 지속
- `/api/bff/token` 5xx 또는 비정상 응답이 다수 발생
- 사용자 영향(로그인 불가/세션 복원 불가) 다수 확인

### 6.2 실행 순서

1. 현재 배포 버전 및 발생 시각 기록
2. 임시 우회 적용

- `NEXT_PUBLIC_API_BASE_URL`을 직통 경로로 전환 가능한 환경이면 임시 우회 적용

3. 직전 안정 버전으로 롤백 배포
4. 롤백 후 스모크 테스트

- 로그인, 새로고침 복원, 보호 API 호출 확인

5. 이슈/문서에 원인 및 복구 시각 기록

## 7. 장애 대응 시나리오 (탐지 -> 원인 파악 -> 롤백)

### 시나리오 A: refresh 401 비율 급증

탐지:

- `bff_auth_refresh_401_rate` 급증

원인 파악:

- RT 쿠키 Path/SameSite/Secure 설정 확인
- `cookieForwarded` 값 확인

대응:

- 쿠키 설정 이슈면 서버 설정 롤백 또는 핫픽스
- 영향이 크면 롤백 절차 수행

### 시나리오 B: 프록시 5xx 급증

탐지:

- `bff_proxy_error_rate` 급증

원인 파악:

- `API_PROXY_TARGET` 오설정 여부 확인
- 업스트림 상태코드/네트워크 오류 분류 확인

대응:

- 환경변수 수정 후 재배포
- 복구 지연 시 롤백 수행

### 시나리오 C: 지연 시간 급증

탐지:

- `bff_proxy_p95_latency_ms` 급상승

원인 파악:

- 특정 path 편중 여부 확인
- 업스트림 응답 지연 여부 확인

대응:

- 트래픽 높은 경로를 우선 분리 조사
- 필요 시 프록시 경로 임시 축소 또는 롤백

## 8. 관련 문서

- [proxy-structure](proxy-structure)
- [proxy-cookie-forwarding-troubleshooting](proxy-cookie-forwarding-troubleshooting)
- [auth-login-refresh-structure](auth-login-refresh-structure)
- [proxy-v2-evidence](proxy-v2-evidence)
