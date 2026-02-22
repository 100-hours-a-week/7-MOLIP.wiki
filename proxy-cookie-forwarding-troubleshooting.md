# Proxy 쿠키 전달 트러블슈팅 (개선 조치 + 검증 로그)

## 문서 목적

인증 쿠키 전달 이슈를 재현/분석/조치/검증 관점으로 정리한다.
핵심은 아래 두 가지다.

- 쿠키가 브라우저 -> 프록시 -> 업스트림으로 안정적으로 전달되는가
- refresh 요청이 동시 발생해도 토큰 회전 충돌 없이 직렬화되는가

## TL;DR

- 쿠키 수신 주체를 FE 프록시로 고정해 same-site 컨텍스트에서 저장/전달 안정성을 확보했다.
- 프록시에서 `cookie`/필수 헤더를 allowlist 기반으로 업스트림에 전달한다.
- `AuthService.refresh()`에 single-flight를 적용해 동시 refresh를 1회 호출로 수렴시켰다.
- 401 반복 케이스는 프록시 전달 문제와 백엔드 토큰 검증 실패를 분리해서 확인해야 한다.

## 증상

- `PUT /api/bff/token` 호출에서 401이 간헐적으로 반복됐다.
- refresh 직후 다음 refresh에서 이전 `refreshToken`이 섞여 전송되는 케이스가 관찰됐다.
- 같은 시점에 bootstrap refresh와 401 재시도 refresh가 겹치면 실패율이 올라갔다.

## 원인 정리

### 1) 쿠키 전달 경로 리스크

cross-site 컨텍스트에서는 브라우저 정책(SameSite 등) 영향으로 RT 쿠키 저장/전달이 불안정할 수 있다.

### 2) refresh 동시 호출 레이스

토큰 회전 정책에서는 동일 시점의 다중 refresh가 충돌을 만든다.
먼저 성공한 요청이 RT를 갱신하면, 뒤늦은 요청은 이전 RT로 검증되어 401이 날 수 있다.

## 적용한 조치

### 1) 프록시 경유 경로 고정

기본 경로를 `브라우저 -> FE Proxy(/api/bff/*) -> Backend`로 통일했다.

### 2) 쿠키/헤더 전달 규칙 명시

- allowlist에 `cookie` 포함: `app/api/bff/_lib.ts:8`
- 브라우저 헤더를 allowlist 기준으로 업스트림 전달: `app/api/bff/_lib.ts:56`
- 업스트림 `fetch`에서 전달 헤더 사용: `app/api/bff/[...path]/route.ts:18`

### 3) refresh single-flight 적용

- 구현 위치: `src/shared/auth/auth.service.ts:15`
- in-flight 합류 로그: `src/shared/auth/auth.service.ts:37`
- bootstrap refresh 호출 지점: `app/providers.tsx:52`

효과:

- 같은 시점 refresh 네트워크 호출은 1회만 실행
- 후속 refresh 호출은 기존 Promise에 합류
- 쿠키 갱신/재시도 흐름이 한 줄로 정리되어 레이스 빈도를 낮춤

## 실제 요청 캡처 (2026-02-10, 민감정보 마스킹)

아래는 `PUT /api/bff/token` 요청의 대표 헤더다.
`Cookie`에 `refreshToken`, `deviceId`가 포함되어 프록시로 들어오는 것을 확인했다.

```http
PUT /api/bff/token HTTP/1.1
Host: localhost:3000
Origin: http://localhost:3000
Referer: http://localhost:3000/home
Cookie: ...; refreshToken=<redacted>; deviceId=<redacted>
```

이 상태라면 프록시 계층은 구현상 업스트림 전달이 가능해야 한다.

## 반복 호출 검증 결과 (2026-02-10)

동일 쿠키로 BFF 경유/업스트림 직접 호출을 각각 5회 실행했다.

| 구간                           | 결과 요약                                        |
| ------------------------------ | ------------------------------------------------ |
| BFF 경유 `PUT /api/bff/token`  | 5회 중 대부분 401, 일시적 503 1회 관찰           |
| 업스트림 직접 `PUT /api/token` | 5회 모두 401                                     |
| 재검증(HTTP + Set-Cookie)      | BFF/업스트림 모두 5회 연속 401, `Set-Cookie` 0건 |

해석:

- 업스트림 직접 호출도 동일 401이면, 프록시 전달 이전에 백엔드 토큰 검증 단계에서 거부되는 가능성이 높다.
- 503은 인프라/업스트림 일시 장애 신호로 분리 관찰한다.

## 401 반복 시 판단 순서

1. 요청 헤더에 `Cookie: refreshToken=...`가 실제 포함됐는지 확인
2. BFF 경유와 업스트림 직접 호출 결과가 같은지 비교
3. 백엔드 검증 조건(`deviceId`, `jti`, `tv`, 재사용 감지 정책) 확인
4. single-flight 로그(`refresh start`, `refresh join`)로 동시성 제어 정상 동작 여부 확인

## 백엔드 공유용 최소 정보

- 발생 시각(타임존 포함)
- 요청 경로/메서드 (`PUT /api/bff/token`)
- 마스킹한 요청 헤더(`Cookie`, `deviceId`)
- BFF 경유 vs 업스트림 직접 호출 비교 결과
- 응답 상태/본문/`Set-Cookie` 유무

## 참고 문서

- [로그인/토큰 갱신 구조 (프록시 + 쿠키)](auth-login-refresh-structure)
- [프록시 구조](proxy-structure)
- [프록시 관측/배포/롤백 운영 가이드](proxy-observability-rollout-guide)
- [Single Flight TIL](https://github.com/100-hours-a-week/KTB_RAN_TIL/blob/main/React/Architecture/Single-Flight.md)
