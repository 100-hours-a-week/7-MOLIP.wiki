# Chat 메시지 목록 조합 구조 맵

## 1. 문서 목적

- ChatRoom 화면의 메시지 목록이 어떤 데이터 소스를 어떤 순서로 조합하는지 명확히 정리한다.
- "왜 페이지 모델에서 조합하는가?"에 대한 책임 경계를 문서화한다.

---

## 2. 핵심 요약

- 메시지 목록 조합 위치는 `src/pages/room/ui/useChatRoomStackPageModel.ts` 이다.
- 최종 렌더 데이터는 아래 3개를 합쳐 만든다.
  - REST 이력 메시지 (`useChatRoomMessagesInfiniteQuery`)
  - WebSocket 실시간 메시지 (`useChatRoomRealtime`)
  - 전송 직후 pending 메시지 (로컬 상태)

---

## 3. 데이터 소스 구조

### 3.1 REST 이력

- 훅: `src/entities/chat-room/model/useChatRoomMessagesInfiniteQuery.ts`
- 역할:
  - 최초 진입 시 과거 메시지 로드
  - 커서 기반으로 이전 메시지 페이징 로드

### 3.2 WebSocket 실시간

- 훅: `src/entities/chat-room/model/useChatRoomRealtime.ts`
- 세션/구독:
  - `chatStompSession.subscribeToRoom({ roomId, ... })`
  - 서버 `message.created` 수신 시 VM으로 변환하여 `realtimeMessages`에 append

### 3.3 Pending(낙관적)

- 위치: `useChatRoomStackPageModel` 내부 `pendingMessages` (`Map<idempotencyKey, ChatMessageItemVM>`)
- 역할:
  - 전송 직후 즉시 UI 표시
  - `message.sendAccepted`/`message.sendRejected`/`message.sendFailed` 시 정리

---

## 4. 조합 알고리즘

1. REST 이력 메시지의 `messageId` 집합(`historicalMessageIds`)을 만든다.
2. 실시간 메시지 중 REST 이력에 이미 포함된 항목은 제거한다.
3. 최종 `messages`는 아래 순서로 병합한다.
   - `chatMessagesQuery.messages`
   - `newRealtimeMessages`
   - `Array.from(pendingMessages.values())`

핵심 구현 지점:

- `historicalMessageIds` 계산
- `newRealtimeMessages` 필터
- `messages` 최종 병합
- 모두 `src/pages/room/ui/useChatRoomStackPageModel.ts`에 위치

---

## 5. 시퀀스 맵

```mermaid
flowchart TD
  A[방 진입] --> B[REST 이력 조회]
  A --> C[WS /sub/room/{roomId} 구독]

  C --> D[message.created 수신]
  D --> E[realtimeMessages append]

  F[사용자 전송] --> G[pendingMessages append]
  G --> H[/pub/room/message 전송]
  H --> I[message.sendAccepted/Rejected/Failed]
  I --> J[pendingMessages 정리]

  B --> K[REST messages]
  E --> L[newRealtimeMessages]
  J --> M[pendingMessages]
  K --> N[페이지 모델에서 최종 messages 조합]
  L --> N
  M --> N
  N --> O[ChatMessageFeed 렌더]
```

---

## 6. 책임 분리 기준

- Entity/Model 훅은 "단일 소스 데이터 제공" 책임을 가진다.
  - REST 조회 훅
  - WS 수신 훅
- Page Model은 "화면 시점 상태 조합" 책임을 가진다.
  - 중복 제거
  - pending 병합
  - 읽음 기준점(lastSeen) 업데이트 트리거
- UI(`ChatMessageFeed`)는 전달받은 `messages`를 렌더만 한다.

---

## 7. 관련 문서

- [Chat 소켓 연결 구조 맵](chat-socket-connection-structure-map)
- [Chat 실시간 이벤트 전달 아키텍처 트레이드오프](chat-realtime-event-delivery-architecture-tradeoff)
- [Chat RoomFeed 내 메시지 미리보기 미갱신 트러블슈팅](chat-self-message-preview-not-updating-troubleshooting)
