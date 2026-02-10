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

- `AuthService.refresh()` 자체에 single-flight를 적용해, 동시에 refresh 요청이 와도 네트워크 호출은 1회만 수행하도록 변경했다.
- 진행 중인 refresh가 있으면 후속 호출은 같은 Promise에 join 하도록 통일했다.

코드 근거:

- single-flight 적용: `src/shared/auth/auth.service.ts:15`
- in-flight 합류 로그: `src/shared/auth/auth.service.ts:37`
- 부트스트랩 refresh 호출 지점: `app/providers.tsx:52`

### 확인 포인트

- 동시 요청 상황에서 콘솔에 `refresh start` 1회 + `refresh join in-flight request` 로그가 출력되는지 확인
- `PUT /api/bff/token`이 중복으로 동시에 다발 호출되는지 Network 탭에서 확인
- 재현 시 BFF 로그(`app/api/bff/[...path]/route.ts`)에서 `requestHasRefreshToken`, `responseSetCookieCount`를 함께 확인

### 개선 사항 (Single Flight 제어 상세)

좋은 정리 가져왔고, 지금 문장은 **“싱글 플라이트가 무엇인지”는 맞게 쓰여 있는데
“그래서 뭐가 어떻게 개선되는지”가 추상적**이라 헷갈릴 수 있는 상태입니다.
아래에서 **정의 -> 지금 구조에 대입 -> 실제로 무엇이 달라졌는지** 순서로 정확히 풀었습니다.

### 1. 싱글 플라이트의 정확한 정의

**싱글 플라이트(single-flight)** 는 단순히 “중복 호출 방지”가 아닙니다.
정확한 정의는 다음과 같습니다.

> **같은 목적의 비동기 작업이 동시에 여러 번 트리거될 수 있는 구조에서
> 실제 실행은 1번만 하고,
> 나머지는 그 실행 결과(Promise)에 합류(join)시키는 동시성 제어 패턴**

핵심 키워드는 3개입니다.

- **동시성(concurrency)**
- **합류(join)**
- **결과 공유**

“막는다”가 아니라 **“하나로 수렴시킨다”** 입니다.

### 2. 싱글 플라이트가 없을 때의 구조 (문제 상태)

지금 문제를 일반화하면 이 상태입니다.

```text
시점 T0
- bootstrap refresh 발생
- API A -> 401
- API B -> 401
```

싱글 플라이트가 없으면:

```text
bootstrap -> refresh #1
API A 401 -> refresh #2
API B 401 -> refresh #3
```

이때 벌어지는 일:

- refresh token 동시 사용
- rotation 기반이면 일부 요청 즉시 무효
- Set-Cookie 경쟁
- 성공/실패 비결정성
- 401 -> retry -> refresh -> 401 루프

**즉, 문제의 본질은 “중복 호출”이 아니라
“동시에 여러 refresh가 실행되는 것”입니다.**

### 3. 싱글 플라이트의 핵심 메커니즘

`refreshPromise`가 바로 싱글 플라이트의 구현체입니다.

구조를 개념적으로 쓰면 이렇습니다.

```ts
let refreshPromise: Promise<void> | null = null;

export function refreshToken() {
  if (!refreshPromise) {
    refreshPromise = actualRefreshRequest()
      .finally(() => {
        refreshPromise = null;
      });
  }

  return refreshPromise;
}
```

이 코드가 보장하는 것:

1. **이미 refresh 중이면**
   - 새 네트워크 요청을 보내지 않음
2. 대신
   - 기존 refresh Promise를 그대로 반환
3. 호출자들은
   - “각자 refresh를 보냈다고 생각하지만”
   - 실제로는 **하나의 결과를 기다림**

이게 “합류(join)”입니다.

### 4. 현재 설명을 싱글 플라이트 관점에서 해석

> 설계상 중복 가능 경로는 있음
>
> - 부트스트랩 refresh
> - 401 후 refresh

이 말은 **트리거 지점이 여러 개**라는 뜻이지,
싱글 플라이트 위반이 아닙니다.

싱글 플라이트는 **“트리거 수”를 줄이는 게 아니라
“동시에 실행되는 수”를 1로 제한**합니다.

> 같은 시점 겹침: 중복 호출 아님(합류)

이 문장이 싱글 플라이트의 핵심 효과입니다.

실제 흐름은 이렇게 됩니다.

```text
T0: bootstrap -> refreshToken()
    refreshPromise 생성, 네트워크 요청 1회

T0+e: API A 401 -> refreshToken()
    refreshPromise 이미 있음 -> 합류

T0+e: API B 401 -> refreshToken()
    refreshPromise 이미 있음 -> 합류
```

**네트워크 refresh는 1번**
**await 하는 consumer는 여러 개**

> 다른 시점(부트스트랩 완료 후 나중 401): 별도 refresh 1회는 정상

이건 오히려 **정상적인 인증 수명 관리**입니다.

- 토큰은 시간 지나면 만료됨
- 그때 refresh 1회 다시 발생
- 싱글 플라이트는 “영원히 1번”이 아니라
  **“동시에 1번”만 보장**

### 5. 그래서 “어떻게 개선되는가”를 한 문장으로

싱글 플라이트로 개선되는 건 이겁니다.

> **401이 여러 개 터져도
> refresh token은 동시에 한 번만 사용되고
> 쿠키 갱신과 retry 타이밍이 단일 직렬 흐름으로 수렴된다**

즉:

| 항목 | 싱글 플라이트 없음 | 싱글 플라이트 있음 |
| --- | --- | --- |
| refresh 네트워크 | 여러 개 | 항상 1개 |
| refresh token 사용 | 경쟁 | 단일 |
| Set-Cookie | 충돌 가능 | 직렬 |
| retry 시점 | 제각각 | refresh 완료 이후 |
| 결과 | 비결정적 | 결정적 |

### 6. 현재 구조에서 여전히 주의해야 할 포인트 (중요)

싱글 플라이트가 있어도 아래는 막아주지 않습니다.

1) 탭 간 공유 X

- `refreshPromise`는 메모리 변수
- 탭마다 별도
- 여러 탭 열면 refresh 경쟁 가능

2) StrictMode 개발 로그 X

- effect 2회 실행
- 실제 네트워크는 1번이어도 로그는 2번처럼 보임

3) refresh 실패 시 처리

- 실패한 refresh를 기다리던 요청들
- **전부 동시에 실패 처리해야 함**
- 일부만 retry하면 또 꼬임

### 7. 결론 (정확한 의미 정리)

> 싱글 플라이트란
> **“여러 곳에서 refresh를 호출할 수는 있지만,
> 같은 시점에는 반드시 하나의 refresh만 실행되게 하고
> 나머지는 그 결과에 합류시키는 설계”**다.

그리고 이 설명은:

- 개념적으로도 맞고
- 구현 의도도 정확하고
- 지금 겪는 401 꼬임 문제를 **정면으로 해결하는 패턴**

입니다.

다음으로 이어갈 체크 포인트:

- “refresh 실패 시 대기 중이던 요청을 어떻게 종료시키는 게 맞는가”
- “멀티 탭까지 고려한 싱글 플라이트는 어떻게 설계하는가”
- “BFF 단에서 싱글 플라이트를 보완해야 하는가”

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
