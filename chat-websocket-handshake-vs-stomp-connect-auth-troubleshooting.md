# Chat WebSocket Handshake vs STOMP CONNECT 인증 트러블슈팅

## 문제 상황

현재 구조는 다음과 같다.

- `HTTP Upgrade -> WebSocket 연결 -> STOMP CONNECT에서 JWT 전달`

그런데 실제 런타임에서는 **WebSocket HTTP handshake 단계에서 401**이 발생하고,
STOMP CONNECT까지 도달하지 못한 채 연결이 끊어진다.

이 증상은 거의 항상 아래 의미를 가진다.

> 서버가 WebSocket HTTP Upgrade 단계에서 이미 인증을 요구하고 있다.

---

## 1. 401은 정확히 어디서 발생하는가?

WebSocket 연결 수립 순서는 아래와 같다.

```text
1. TCP handshake
2. HTTP GET /ws (Upgrade: websocket)
3. 101 Switching Protocols
4. 이후 WebSocket frame 통신
5. STOMP CONNECT frame
```

여기서 401이 보인다는 것은,

> 2번 HTTP Upgrade 요청에서 서버가 거부했다는 뜻이다.

즉, STOMP CONNECT 이전 단계에서 이미 실패한 상태다.

---

## 2. 왜 이런 일이 발생하는가?

클라이언트 의도는 다음과 같다.

- 인증은 STOMP CONNECT 프레임에서 처리한다.

하지만 서버 보안 설정이 아래 형태라면 HTTP 단계에서 먼저 차단된다.

```java
.anyRequest().authenticated()
```

또는

```java
/ws/** 경로도 인증 필요
```

이 경우 HTTP Upgrade 요청에 인증 정보가 없으면,
Spring Security가 STOMP 레이어로 보내기 전에 401을 반환한다.

---

## 3. WebSocket HTTP Upgrade 요청에는 무엇이 실리는가?

브라우저가 보내는 실제 handshake 요청은 보통 아래 형태다.

```http
GET /ws HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: ...
Sec-WebSocket-Version: 13
Origin: https://example.com
```

이 단계의 핵심 포인트:

- 기본적으로 `Authorization` 헤더가 없다.
- 브라우저 WebSocket API는 임의 커스텀 헤더를 넣을 수 없다.
- 따라서 STOMP `connectHeaders`는 이 단계와 무관하다.

---

## 4. 인증을 통과시키는 방법은 무엇인가?

### 방법 1. 쿠키 기반 인증 (권장)

로그인 시 아래처럼 `HttpOnly` 쿠키를 발급하는 구조라면,

```http
Set-Cookie: accessToken=...; HttpOnly; Secure
```

브라우저는 WebSocket handshake에도 쿠키를 자동 포함한다.

결과:

- 서버는 handshake 단계에서 쿠키로 인증 가능
- 401 없이 101로 업그레이드 가능

운영에서 가장 표준적이고 안전한 방식이다.

### 방법 2. Query String 토큰 전달

```text
wss://example.com/ws?accessToken=...
```

서버에서 `HandshakeInterceptor`로 토큰을 읽어 검증할 수 있다.

주의사항:

- URL 로그에 토큰이 남을 수 있다.
- 히스토리/모니터링 시스템에 유출될 수 있어 보안상 불리하다.

### 방법 3. STOMP CONNECT에서만 인증

이 방식이 성립하려면 전제가 있다.

> HTTP Upgrade 단계는 인증 없이 통과시켜야 한다.

예시:

```java
.antMatchers("/ws/**").permitAll()
```

그리고 이후 STOMP CONNECT frame에서 JWT를 검증해야 한다.

---

## 5. 현재 증상에 대한 판정

현재 관측값:

- handshake 시점에서 401

이 관측값으로 도출되는 판정:

- 서버가 HTTP Upgrade 단계에서 인증 요구 중
- 프론트는 STOMP CONNECT에서만 토큰 전달 중
- 따라서 STOMP 레이어에 도달하기 전에 연결이 차단됨

---

## 6. 즉시 전달 가능한 조치안

### 6-1. 쿠키 기반 인증을 쓰는 경우

원칙적으로 프론트에서 추가 작업이 필요 없다.
브라우저가 자동 전송한다.

단, 아래 항목은 반드시 확인한다.

- `SameSite` 설정
- `Secure` 설정
- 쿠키 도메인/서브도메인 일치

### 6-2. 쿠키 기반이 아닌 경우

HTTP Upgrade 단계에서 서버가 읽을 수 있는 위치로 토큰을 전달해야 한다.

```ts
new WebSocket(`wss://example.com/ws?accessToken=${token}`)
```

SockJS를 쓴다면:

```ts
new SockJS(`/ws?accessToken=${token}`)
```

---

## 7. STOMP connectHeaders는 어느 단계인가?

`connectHeaders`는 아래 위치에서만 사용된다.

```text
WebSocket 연결 성공 이후
-> STOMP CONNECT frame
-> { accessToken: ..., deviceId: ... }
```

즉,

- handshake 401 해결에는 직접 영향이 없다.
- handshake가 먼저 통과되어야 connectHeaders가 의미를 가진다.

---

## 8. 프론트엔드 체크리스트 (Next.js + Spring 기준)

1. 로그인 토큰 저장 위치 확인
- `localStorage`인지, 쿠키인지

2. 쿠키 사용 시 속성 확인
- `SameSite=None` 필요 여부
- `Secure` 활성화 여부
- 요청 도메인 일치 여부 (`localhost`, `staging`, `prod`)

3. 서버 보안 설정 확인
- `WebSecurityConfig`에서 `/ws` 또는 `/ws/**`가 `permitAll`인지
- 아니라면 handshake 단계에서 어떤 인증 수단을 요구하는지

---

## 9. 가장 흔한 원인 3가지

1. `/ws` 경로가 Spring Security 보호 대상이라 handshake 단계에서 401
2. 쿠키 도메인 불일치 (`localhost` vs `staging` 등)
3. `SameSite=Lax` 상태에서 cross-site handshake가 발생

---

## 10. 결론

프론트에서 STOMP CONNECT payload로 전달하는 아래 값은,

```json
{
  "accessToken": "Bearer ...",
  "deviceId": "uuid"
}
```

**STOMP CONNECT 이후 단계용 인증 정보**다.

현재 401은 그 이전인 handshake 단계에서 발생하므로,
근본 해결 조건은 아래 한 줄로 정리된다.

> HTTP Upgrade 단계 인증을 먼저 통과해야 STOMP CONNECT 인증 로직이 실행된다.
