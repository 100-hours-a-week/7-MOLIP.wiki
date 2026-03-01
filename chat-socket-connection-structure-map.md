# Chat 소켓 연결 구조 맵

## 1. 문서 목적

- 로그인 이후 Chat 소켓(STOMP) 연결 흐름을 빠르게 파악하기 위한 구조 맵 정리
- 연결 시작 지점, 인증 payload 전송 지점, 에러 코드 처리 지점 명시

---

## 2. 핵심 구성 요소

- 진입점: `app/providers.tsx`
- 세션 매니저: `src/shared/socket/chatStompSession.ts`
- 토큰 갱신: `src/shared/auth/auth.service.ts`
- 인증 상태: `src/entities/user/model/auth.store.ts`

---

## 3. 연결 구조 맵

```mermaid
flowchart TD
  A[Login 성공<br/>useAuthStore.accessToken 설정] --> B[Providers]
  B -->|accessToken 존재| C[chatStompSession.start]
  B -->|accessToken 없음| D[chatStompSession.stop]

  C --> E[WebSocket 연결 시도<br/>wss://.../api/chat/ws]
  E --> F[STOMP CONNECT 프레임]
  F -->|connectHeaders.accessToken| G[Chat STOMP Server]
  F -->|connectHeaders.deviceId| G
  G --> H[CONNECTED 수신 후]
  H --> I[SUBSCRIBE /user/queue/socket.connected]
  H --> J[SEND /pub/socket.connect]
  J --> K[body: accessToken + deviceId]
  K --> L[socket.connected 응답 코드]
  L -->|CONNECT_TOKEN_EXPIRED| M[AuthService.refresh 후 재연결]
  L -->|CONNECT_UNAUTHORIZED/INVALID_PAYLOAD| N[stop]
  Z[브라우저 WebSocket 핸드셰이크는<br/>커스텀 HTTP 인증 헤더 직접 주입 불가] -.-> E
```

---

## 4. 인증 구조 시퀀스 (핸드셰이크 vs STOMP)

```mermaid
sequenceDiagram
  participant P as Providers
  participant S as chatStompSession
  participant B as Chat STOMP Server
  participant A as AuthService(Task Token API)

  P->>S: start(accessToken)
  S->>B: WebSocket Upgrade (wss://.../api/chat/ws)
  Note over S,B: 브라우저는 WebSocket HTTP 커스텀 인증 헤더 직접 주입 불가
  S->>B: STOMP CONNECT\nconnectHeaders(accessToken, deviceId)
  B-->>S: CONNECTED
  S->>B: SUBSCRIBE /user/queue/socket.connected
  S->>B: SEND /pub/socket.connect\n{accessToken, deviceId}
  B-->>S: socket.connected (성공 또는 코드)

  alt CONNECT_TOKEN_EXPIRED
    S->>A: refresh()
    A-->>S: new accessToken
    S->>B: reconnect with new token
  else CONNECT_UNAUTHORIZED / CONNECT_INVALID_PAYLOAD
    S->>S: stop()
  end

  P->>S: stop() (logout/token clear/unmount)
```

---

## 5. 에러 코드 처리 정책

- `CONNECT_TOKEN_EXPIRED`
  - `AuthService.refresh()` 호출 (`Endpoint.TOKEN.REFRESH`)
  - 재발급 성공 시 reconnect 재시도
- `CONNECT_UNAUTHORIZED`
  - 세션 종료(`stop`)
- `CONNECT_INVALID_PAYLOAD`
  - 세션 종료(`stop`)

---

## 6. 환경 변수

- `NEXT_PUBLIC_CHAT_STOMP_BROKER_URL`
- `NEXT_PUBLIC_CHAT_SOCKET_CONNECT_DEST` (기본: `/pub/socket.connect`)
- `NEXT_PUBLIC_CHAT_SOCKET_CONNECTED_DEST` (기본: `/user/queue/socket.connected`)
- `NEXT_PUBLIC_CHAT_SOCKET_RECONNECT_DELAY_MS` (기본: `5000`)

---

## 7. 확인 체크포인트

- 로그인 직후 콘솔에서 `[chat-socket] socket.connect published` 로그 확인
- `socket.connected` 수신 payload의 코드 여부 확인
- 토큰 만료 상황에서 refresh 후 재연결 로그 확인
- `NEXT_PUBLIC_CHAT_STOMP_BROKER_URL`이 `ws://` 또는 `wss://` 형식인지 확인

---

## 8. 관련 트러블슈팅

- [chat-websocket-handshake-vs-stomp-connect-auth-troubleshooting](chat-websocket-handshake-vs-stomp-connect-auth-troubleshooting)
