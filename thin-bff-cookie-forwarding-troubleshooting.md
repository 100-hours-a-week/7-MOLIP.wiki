# Thin BFF 쿠키 전달 트러블슈팅 (개선 조치 + 실제 전송 캡처)

## 문서 목적

이 문서는 cross-site 인증 쿠키 누락 이슈에 대해,
개선 조치와 실제 요청 전송 근거를 함께 기록한다.

## 개선 조치 요약

원래는 브라우저가 백엔드로부터 Refresh Token 쿠키를 직접 수신해야 하지만,
cross-site 컨텍스트에서는 브라우저 보안 정책(SameSite)으로 인해 쿠키 영구 저장이 제한될 수 있다.

따라서 쿠키를 수신하는 응답 주체를 프론트엔드 서버(BFF)로 이동시켜,
브라우저가 same-site 컨텍스트에서 쿠키를 저장할 수 있도록 요청/응답 경로를 재구성한다.

## 적용 원칙

- 브라우저 -> FE(BFF) -> Backend 경유 구조를 기본 경로로 사용한다.
- BFF는 인증에 필요한 쿠키/헤더 전달 규칙을 중앙에서 관리한다.

## refresh 시 RT도 재발급하는 설계 이유

백엔드가 `PUT /token` 성공 시 새 `refreshToken`을 `Set-Cookie`로 다시 내려주는 이유는 아래와 같다.

1. 탈취/재사용 리스크 감소
- RT를 고정값으로 오래 쓰지 않고 회전(rotating)하면, 이전 RT가 유출되어도 사용 가능 시간이 짧아진다.

2. 일회성에 가까운 세션 갱신 정책 유지
- 재발급 성공 시점마다 이전 RT를 폐기하고 새 RT를 발급하면, "이전 RT 재사용"을 서버에서 거부할 수 있다.

3. 서버 세션 상태와 클라이언트 상태 동기화
- 토큰 버전(`tv`), `jti`, `deviceId` 기반 검증 정책을 쓰는 경우, 회전 발급으로 서버 기준 최신 세션을 강제할 수 있다.

4. 징후 탐지 및 이상 요청 차단 용이
- 이미 회전된 RT가 다시 들어오면 서버에서 비정상 재사용으로 판별해 401 처리할 수 있다.

즉, 이 정책에서는 refresh 요청 성공 시 `Set-Cookie(refreshToken=...)`가 응답에 포함되는 것이 정상 동작이다.
반대로 401 케이스에서는 서버가 재발급 자체를 거부했기 때문에 `Set-Cookie`가 없을 수 있다.

## 실제 전송 캡처 (2026-02-10, 민감정보 마스킹)

아래는 `PUT /api/bff/token` 요청에서 실제로 관측된 헤더 예시다.
핵심은 `Cookie` 헤더에 `refreshToken`과 `deviceId`가 포함되어 전송된다는 점이다.

```http
PUT /api/bff/token HTTP/1.1
Accept: */*
Accept-Encoding: gzip, deflate, br, zstd
Accept-Language: ko-KR,ko;q=0.9,en-US;q=0.8,en;q=0.7
Connection: keep-alive
Content-Length: 0
Content-Type: application/json
Cookie: Idea-a4d0000f=<redacted>; ph__<posthog>=<redacted>; __next_hmr_refresh_hash__=10; refreshToken=<redacted>; deviceId=c9446093-43e8-4271-9b28-cc7b1e98887e
Host: localhost:3000
Origin: http://localhost:3000
Referer: http://localhost:3000/home
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/144.0.0.0 Safari/537.36
sec-ch-ua: "Not(A:Brand";v="8", "Chromium";v="144", "Google Chrome";v="144"
sec-ch-ua-mobile: ?0
sec-ch-ua-platform: "macOS"
```

## BFF 전달 근거 (코드)

- `cookie` 헤더는 BFF allowlist에 포함됨: `app/api/bff/_lib.ts:8`
- 브라우저 헤더를 allowlist 기준으로 업스트림에 전달: `app/api/bff/_lib.ts:56`
- 실제 업스트림 fetch에 전달 헤더 사용: `app/api/bff/[...path]/route.ts:18`

즉, 위 캡처처럼 `Cookie`가 프론트 요청에 존재한다면,
BFF 계층은 이를 업스트림으로 전달하도록 구현되어 있다.

## 추가 트러블슈팅: RT 갱신 직후 이전 RT가 다시 전송되는 레이스

### 현상

- 브라우저 저장소에는 RT가 갱신된 것이 확인되는데, 다음 `PUT /api/bff/token` 요청에서 이전 RT가 섞여 전송되는 케이스가 간헐적으로 발생했다.
- 결과적으로 refresh 401이 간헐적으로 반복되거나, 업스트림 상태에 따라 503과 섞여 보일 수 있었다.

### 원인

- refresh 재발급이 동시에 여러 경로에서 트리거될 수 있었다.
- 예: 앱 부트스트랩 refresh(`app/providers.tsx`)와 보호 API의 401 재시도 refresh(`refreshAndRetry`)가 겹치는 경우.
- RT 회전 정책에서는 먼저 성공한 요청이 RT를 갱신하고, 뒤늦은 요청은 이전 RT로 검증되어 401이 날 수 있다.

### 조치

- `AuthService.refresh()` 자체에 [single-flight](https://github.com/happy7yong/RAN_TIL/blob/main/React/Architecture/Single-Flight.md)를 적용해, 동시에 refresh 요청이 와도 네트워크 호출은 1회만 수행하도록 변경했다.
- 진행 중인 refresh가 있으면 후속 호출은 같은 Promise에 join 하도록 통일했다.

코드 근거:

- single-flight 적용: `src/shared/auth/auth.service.ts:15`
- in-flight 합류 로그: `src/shared/auth/auth.service.ts:37`
- 부트스트랩 refresh 호출 지점: `app/providers.tsx:52`

### 확인 포인트

- 동시 요청 상황에서 콘솔에 `refresh start` 1회 + `refresh join in-flight request` 로그가 출력되는지 확인
- `PUT /api/bff/token`이 중복으로 동시에 다발 호출되는지 Network 탭에서 확인
- 재현 시 BFF 로그(`app/api/bff/[...path]/route.ts`)에서 `requestHasRefreshToken`, `responseSetCookieCount`를 함께 확인

### 개선 사항 (Single Flight 제어 원칙)

아래 항목은 401 + refresh 꼬임 이슈 재발 방지를 위한 운영 기준이다.

1. 같은 목적의 refresh 요청은 항상 1회만 실행한다.
- 동시에 여러 API가 401을 받아도 refresh 네트워크 요청은 단일 Promise로 공유한다.

2. refresh 중복 호출을 금지한다.
- 첫 호출이 `refreshPromise`를 생성하면, 후속 호출은 새 요청을 보내지 않고 join 한다.

3. retry는 refresh 완료 이후에만 실행한다.
- refresh 성공 전 원요청 재시도를 금지해 이전 RT/AT 상태로 재요청이 나가지 않도록 한다.

4. refresh 실패 결과는 대기 중인 요청에 동일하게 전파한다.
- 일부 요청만 성공/실패로 갈라지지 않도록 실패 상태를 일관 처리한다.

5. 쿠키 기반 + RT rotation 환경에서는 single-flight를 필수 규칙으로 본다.
- HttpOnly 쿠키 + Set-Cookie 회전 정책에서 중복 refresh는 이전 RT 재사용으로 즉시 401을 유발할 수 있다.

6. 점검 체크리스트를 고정 운영한다.
- interceptor/서비스 레이어에서 refresh Promise 공유 여부
- refresh 실패 시 대기 요청 전체 실패 전파 여부
- 동시 상황에서 refresh 네트워크 요청이 1회만 발생하는지
- Network 탭에서 refresh 중복 요청 존재 여부

## 실제 시도 로그 (5회 반복 테스트)

테스트 일시: 2026-02-10  
동일한 `refreshToken + deviceId` 쿠키로 아래 두 경로를 각각 5회 호출했다.

### A. BFF 경유 호출 (`PUT http://localhost:3000/api/bff/token`)

| 회차 | HTTP | time_total(s) | 응답 요약 |
|---|---:|---:|---|
| 1 | 401 | 0.311940 | `UNAUTHORIZED: 유효하지 않은 토큰입니다.` |
| 2 | 401 | 0.309019 | `UNAUTHORIZED: 유효하지 않은 토큰입니다.` |
| 3 | 401 | 0.249416 | `UNAUTHORIZED: 유효하지 않은 토큰입니다.` |
| 4 | 401 | 0.246737 | `UNAUTHORIZED: 유효하지 않은 토큰입니다.` |
| 5 | 503 | 0.244032 | nginx `Service Temporarily Unavailable` HTML |

원문(대표):
```json
{"status":"UNAUTHORIZED","message":"유효하지 않은 토큰입니다.","data":null}
```

### B. 업스트림 직접 호출 (`PUT https://stg.molip.today/api/token`)

| 회차 | HTTP | time_total(s) | 응답 요약 |
|---|---:|---:|---|
| 1 | 401 | 0.042199 | `UNAUTHORIZED: 유효하지 않은 토큰입니다.` |
| 2 | 401 | 0.039864 | `UNAUTHORIZED: 유효하지 않은 토큰입니다.` |
| 3 | 401 | 0.037044 | `UNAUTHORIZED: 유효하지 않은 토큰입니다.` |
| 4 | 401 | 0.037690 | `UNAUTHORIZED: 유효하지 않은 토큰입니다.` |
| 5 | 401 | 0.045390 | `UNAUTHORIZED: 유효하지 않은 토큰입니다.` |

원문 헤더/본문(대표):
```http
HTTP/1.1 401
Server: nginx/1.24.0 (Ubuntu)
Date: Tue, 10 Feb 2026 07:09:07 GMT
Content-Type: application/json
```

```json
{"status":"UNAUTHORIZED","message":"유효하지 않은 토큰입니다.","data":null}
```

### 로그 기반 결론

- 동일 쿠키로 업스트림 직접 호출도 5회 모두 401이므로, 핵심 원인은 프론트/BFF 전달 이전의 백엔드 토큰 검증 단계일 가능성이 높다.
- BFF 경유 1회 503은 인프라/업스트림 일시 장애 가능성이 있는 별도 신호로 분리해서 관찰한다.

## 추가 재검증 로그 (2026-02-10 08:01 UTC)

동일한 테스트 쿠키(마스킹)로 `curl`을 다시 실행해,
`HTTP 상태 + 응답 Set-Cookie 존재 여부`를 함께 확인했다.

### A. BFF 경유 호출 (`PUT http://localhost:3000/api/bff/token`) 5회

| 회차 | HTTP | Set-Cookie 개수 | 비고 |
|---|---:|---:|---|
| 1 | 401 | 0 | `UNAUTHORIZED: 유효하지 않은 토큰입니다.` |
| 2 | 401 | 0 | `UNAUTHORIZED: 유효하지 않은 토큰입니다.` |
| 3 | 401 | 0 | `UNAUTHORIZED: 유효하지 않은 토큰입니다.` |
| 4 | 401 | 0 | `UNAUTHORIZED: 유효하지 않은 토큰입니다.` |
| 5 | 401 | 0 | `UNAUTHORIZED: 유효하지 않은 토큰입니다.` |

대표 응답:

```http
HTTP/1.1 401 Unauthorized
content-type: application/json
```

```json
{"status":"UNAUTHORIZED","message":"유효하지 않은 토큰입니다.","data":null}
```

### B. 업스트림 직접 호출 (`PUT https://stg.molip.today/api/token`) 5회

| 회차 | HTTP | Set-Cookie 개수 | 비고 |
|---|---:|---:|---|
| 1 | 401 | 0 | `UNAUTHORIZED: 유효하지 않은 토큰입니다.` |
| 2 | 401 | 0 | `UNAUTHORIZED: 유효하지 않은 토큰입니다.` |
| 3 | 401 | 0 | `UNAUTHORIZED: 유효하지 않은 토큰입니다.` |
| 4 | 401 | 0 | `UNAUTHORIZED: 유효하지 않은 토큰입니다.` |
| 5 | 401 | 0 | `UNAUTHORIZED: 유효하지 않은 토큰입니다.` |

대표 응답:

```http
HTTP/1.1 401
Content-Type: application/json
```

```json
{"status":"UNAUTHORIZED","message":"유효하지 않은 토큰입니다.","data":null}
```

### 추가 재검증 결론

- 이번 재검증에서는 BFF/업스트림 모두 5회 연속 401이며, 응답 `Set-Cookie`도 0건이었다.
- 즉, 이 케이스에서는 서버가 RT 회전 발급(`Set-Cookie`)을 수행하지 않았고, 재발급 요청이 백엔드 토큰 검증 단계에서 거부된 상태로 해석된다.

## 401 반복 발생 시 해석 가이드

`PUT /api/bff/token`에서 401이 반복될 때는 아래 순서로 분류한다.

1. 쿠키 전달 누락 여부
- 네트워크 캡처에서 `Cookie: refreshToken=...` 존재 확인

2. 업스트림 토큰 검증 실패 여부
- BFF 경유 호출과 업스트림 직접 호출이 동일 401이면, 백엔드 검증 단계 이슈 가능성이 높음

3. 백엔드 검증 조건 불일치
- `deviceId`, `jti`, 토큰 버전(`tv`), 재사용 감지 정책, 서버측 블랙리스트/회전 정책 확인 필요

## 백엔드 협업 시 전달할 최소 정보

- 발생 시각(타임존 포함)
- 요청 경로/메서드 (`PUT /api/bff/token`)
- 마스킹된 요청 헤더 캡처 (`Cookie`, `deviceId` 포함)
- BFF 경유/업스트림 직접 호출 비교 결과
- 응답 본문 (`UNAUTHORIZED` 메시지 등)

## 참고 링크

- [로그인/토큰 갱신 구조 (BFF + 쿠키)](auth-login-refresh-structure)
- [Thin BFF 프록시 구조](thin-bff-proxy-structure)
- [Thin BFF 관측/배포/롤백 운영 가이드](thin-bff-observability-rollout-guide)
