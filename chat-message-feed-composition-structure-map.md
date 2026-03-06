# Chat 메시지 런타임 구조 맵

## 1. 문서 목적

- 채팅방 메시지가 **언제 UI에 보이고**, **어떤 API를 호출하며**, **어떤 시점에 소켓 이벤트를 받는지**를 런타임 기준으로 정리한다.
- 실제 구현 기준 파일/이벤트/엔드포인트를 함께 명시한다.

---

## 2. 핵심 구현 위치

- 페이지 세션 모델: `src/features/chat-room-session/model/useChatRoomSessionModel.ts`
- 실시간 수신 훅: `src/entities/chat-room/model/useChatRoomRealtime.ts`
- 소켓 세션: `src/shared/socket/chatStompSession.ts`
- 메시지 이력 조회 API: `src/entities/chat-room/api/chatRoom.api.ts`
- 렌더 UI: `src/widgets/chat-room-message-feed/*`

---

## 3. 메시지가 UI에 보이는 방식

메시지 피드는 세 가지 소스를 조합해서 렌더한다.

1. REST 이력 메시지
- `useChatRoomMessagesInfiniteQuery` → `GET /chat-rooms/{roomId}/message`

2. WebSocket 실시간 메시지
- `useChatRoomRealtime`가 `/sub/room/{roomId}`의 `message.created`를 수신

3. Pending(낙관적) 메시지
- 사용자가 전송 버튼 누르는 즉시 `pendingMessages`에 추가

최종 `messages` 조합 순서:
- `chatMessagesQuery.messages`
- `newRealtimeMessages` (REST와 중복 제거)
- `pendingMessages`

---

## 4. 언제 API 요청을 보내는가

### 4.1 방 진입 직후

- 메시지 이력 조회
  - `GET /chat-rooms/{roomId}/message`

### 4.2 이미지 메시지 전송 시

- presigned URL 발급 + 업로드
  - `requestPresignedUrl("MESSAGES")`
  - `uploadToPresignedUrl(...)`

### 4.3 소켓 전송 실패/타임아웃 시 HTTP fallback

- 메시지 전송 fallback
  - `POST /chat-rooms/{roomId}/messages`
- 읽음(lastSeen) fallback
  - `PATCH /chat-rooms/participants/{participantId}/message`

---

## 5. 언제 소켓으로 받는가

### 5.1 구독 시작 조건

- `useChatRoomRealtime`는 아래 조건을 만족할 때만 구독한다.
  - `enabled === true`
  - `roomId > 0`
  - `participantId`가 확인됨

### 5.2 수신 이벤트

- 방 브로드캐스트(`/sub/room/{roomId}`)
  - `message.created` → 실시간 메시지 append
  - `participant.joined`, `participant.left`, `lastSeenUpdated`

- 사용자 큐(`/user/queue/room`)
  - `message.sendAccepted` / `message.sendRejected` / `message.sendFailed`
  - pending 정리 및 fallback 트리거 판단

---

## 6. 시퀀스 다이어그램 (입장 ~ 렌더)

```mermaid
sequenceDiagram
  autonumber
  participant U as User
  participant S as ChatRoomSessionModel
  participant Q as useChatRoomMessagesInfiniteQuery
  participant R as REST API
  participant RT as useChatRoomRealtime
  participant WS as chatStompSession
  participant B as STOMP Broker
  participant UI as ChatMessageFeed

  U->>S: 채팅방 진입
  S->>Q: 이력 조회 시작
  Q->>R: GET /chat-rooms/{roomId}/message
  R-->>Q: 이력 메시지 DTO
  Q-->>S: chatMessagesQuery.messages

  Note over S: participantId 확인 후
  S->>RT: 실시간 구독 시작
  RT->>WS: subscribeToRoom(roomId, participantId)
  WS->>B: /sub/room/{roomId} 구독 + subscribe.room publish

  S->>S: messages = REST + realtime + pending
  S-->>UI: 렌더 데이터 전달
```

---

## 7. 시퀀스 다이어그램 (전송 ~ 확정/실패)

```mermaid
sequenceDiagram
  autonumber
  participant U as User
  participant S as ChatRoomSessionModel
  participant WS as chatStompSession
  participant B as STOMP Broker
  participant R as REST API
  participant UI as ChatMessageFeed

  U->>S: 전송 클릭
  S->>S: pendingMessages append
  S-->>UI: pending 즉시 렌더

  S->>WS: sendMessage(idempotencyKey,...)
  WS->>B: message.send publish

  alt 전송 승인
    B-->>WS: /user/queue/room message.sendAccepted
    WS-->>S: onMessageSendAccepted
    S->>S: pending 제거
    B-->>WS: /sub/room/{roomId} message.created
    WS-->>S: onMessageCreated
    S-->>UI: 확정 메시지 렌더
  else 전송 실패/거절
    B-->>WS: message.sendFailed or message.sendRejected
    WS-->>S: 실패 이벤트 전달
    S->>S: pending 제거 + 토스트
    opt retryable 또는 소켓 미연결
      WS->>R: POST /chat-rooms/{roomId}/messages (fallback)
    end
  end
```

---

## 8. 보조 동기화

- 읽음 처리(lastSeen)
  - 최신 메시지 ID 기준으로 `sendLastSeenUpdate` publish
  - 필요 시 `PATCH /chat-rooms/participants/{participantId}/message` fallback
- RoomFeed 최신 메시지/unread는 세션 모델에서 낙관적 패치 후 필요 시 invalidate

---

## 9. 관련 문서

- [Chat 소켓 연결 구조 맵](chat-socket-connection-structure-map)
- [Chat 실시간 이벤트 전달 아키텍처 트레이드오프](chat-realtime-event-delivery-architecture-tradeoff)
- [Chat RoomFeed 내 메시지 미리보기 미갱신 트러블슈팅](chat-self-message-preview-not-updating-troubleshooting)
