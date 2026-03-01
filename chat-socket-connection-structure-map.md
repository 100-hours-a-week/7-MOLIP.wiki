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
flowchart LR
  A[Login 성공<br/>useAuthStore.accessToken 설정] --> B[Providers]
  B -->|accessToken 존재| C[chatStompSession.start]
  B -->|accessToken 없음| D[chatStompSession.stop]

  C --> E[STOMP Client 생성]
  E --> F[CONNECT Handshake]
  F -->|headers.accessToken = Bearer ...| G[STOMP Broker]
  F -->|headers.deviceId = uuid| G

  G --> H[onConnect]
  H --> I[SUBSCRIBE /user/queue/socket.connected]
  H --> J[PUBLISH /pub/socket.connect]
  J --> K[body: accessToken + deviceId]
```

---

## 4. 인증 요청/응답 시퀀스

```mermaid
sequenceDiagram
  participant P as Providers
  participant S as chatStompSession
  participant B as STOMP Broker
  participant A as AuthService

  P->>S: start(accessToken)
  S->>B: STOMP CONNECT<br/>headers(accessToken, deviceId)
  B-->>S: CONNECTED
  S->>B: SUBSCRIBE /user/queue/socket.connected
  S->>B: SEND /pub/socket.connect<br/>{accessToken, deviceId}
  B-->>S: socket.connected (성공 또는 코드)

  alt CONNECT_TOKEN_EXPIRED
    S->>A: refresh()
    A-->>S: new accessToken
    S->>B: reconnect
  else CONNECT_UNAUTHORIZED / CONNECT_INVALID_PAYLOAD
    S->>S: stop()
  end

  P->>S: stop() (logout/token clear/unmount)
```

---

## 5. 에러 코드 처리 정책

- `CONNECT_TOKEN_EXPIRED`
  - `AuthService.refresh()` 호출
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
