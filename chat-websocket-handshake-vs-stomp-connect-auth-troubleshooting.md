# Chat WebSocket Handshake vs STOMP CONNECT 인증 트러블슈팅

# 1️⃣ 전체 흐름을 계층별로 다시 정리

```text
1. TCP 연결
2. (HTTPS면 TLS)
3. HTTP Upgrade (WebSocket handshake)
4. WebSocket 연결 성립
5. STOMP CONNECT 프레임 전송
6. 이후 STOMP 메시지 이벤트 통신
```

---

# 2️⃣ 핸드셰이크 때 HTTP가 왜 필요하냐?

WebSocket은 처음에 이렇게 시작한다:

```http
GET /ws HTTP/1.1
Upgrade: websocket
Connection: Upgrade
```

이건 **HTTP 요청**이다.

서버가:

```http
HTTP/1.1 101 Switching Protocols
```

를 보내면

→ 그 순간부터 HTTP가 아니라 WebSocket 프로토콜로 전환된다.

📌 즉:

> HTTP는 연결을 WebSocket으로 “업그레이드”하기 위해서만 필요하다.

---

# 3️⃣ 그 이후는 뭐냐?

101 이후에는 HTTP가 아니다.

이제는 WebSocket frame 기반 통신이다.

그 위에서 STOMP를 사용한다.

---

# 4️⃣ STOMP는 어디에 쓰이냐?

WebSocket은 단순히 “양방향 바이트 통로”다.

하지만 우리는:

- 채널 개념 필요 (`/topic/chat/1`)
- publish / subscribe 필요
- 인증 필요
- heartbeat 필요

이걸 STOMP가 해결한다.

---

# 5️⃣ 그래서 네 문장을 정확히 표현하면

다음 표현이 정확하다:

> HTTP는 WebSocket 연결을 만들기 위한 초기 단계이고,
> 연결이 성립된 이후에는 WebSocket 위에서 STOMP 프로토콜로 메시지를 주고받는다.

---

# 6️⃣ 구조를 시각적으로 정리

```text
HTTP 단계 (한 번만)
   ↓
WebSocket 연결 열림
   ↓
STOMP CONNECT (세션 시작)
   ↓
SUBSCRIBE
SEND
MESSAGE
(이후 계속 이벤트 기반 통신)
```

---

# 7️⃣ 중요한 차이 하나

HTTP는:

- 요청 → 응답 → 종료

WebSocket + STOMP는:

- 연결 유지
- 이벤트 기반
- 서버가 먼저 push 가능

---

# 8️⃣ 핵심 정리

> HTTP는 통로를 열기 위한 도어락
> WebSocket은 열린 통로
> STOMP는 통로 안에서 대화하는 규칙
