# Chat RoomFeed 내 메시지 미리보기 미갱신 트러블슈팅

## 문제 요약

채팅방 목록(RoomFeed)에서 `다른 사람이 보낸 메시지`는 최신 미리보기가 갱신되는데, `내가 보낸 메시지`는 갱신되지 않는 문제가 발생했다.

## 팀 공유용 요약

- 내가 보낸 메시지는 서버가 `unreadChanged`를 안 주는 경우가 있어 프론트가 직접 미리보기를 갱신해야 했다.
- 안 보인 이유:
  - 채팅방 목록 카드는 `unreadChanged` 이벤트를 기준으로 갱신된다.
  - `unreadChanged`는 보통 "다른 사람에게 unread가 생길 때" 내려오므로 발신자 본인에게는 누락될 수 있다.
- 현재 대응:
  - `message.sendAccepted`가 오면 항상 `chatRoomQueryKeys.listAll()`을 `invalidate`한다.
  - 동시에 self-message는 로컬 캐시에 `lastMessage`/`lastMessageAt`를 즉시 패치한다.
- `listAll invalidate` 이후 동작:
  - 목록 쿼리는 stale 상태가 된다.
  - active observer가 있으면 재조회가 실행되고, 서버 응답으로 최종 수렴한다.
  - `lastMessage`/`lastMessageAt` "즉시 반영"은 invalidate 자체가 아니라 위의 로컬 패치 경로가 담당한다.

## 증상

- 채팅방 상세에서 메시지 전송 성공(`message.sendAccepted`) 로그는 보임
- 방 스트림(`/sub/room/{roomId}`)에서 `message.created`도 수신됨
- 하지만 RoomFeed 카드의 `lastMessage`, `lastMessageAt`가 이전 값으로 남아 있음

## 원인

1. RoomFeed 요약 갱신은 주로 `unreadChanged` 이벤트를 통해 이뤄진다.
2. `unreadChanged`는 일반적으로 "다른 참여자에게 unread가 생기는 경우" 중심으로 내려오므로, 발신자인 본인에게는 누락될 수 있다.
3. 따라서 self-message 시나리오는 프론트에서 별도 보정 경로가 필요하다.

## 대응 전략

### 1) self-message 즉시 반영(optimistic patch)

- `message.sendAccepted` 수신 시:
  - pending 메시지를 제거
  - RoomFeed 캐시에 해당 방 `lastMessage`, `lastMessageAt`를 즉시 패치

- `message.created` 수신 시(발신자 = 나):
  - 동일하게 RoomFeed 캐시를 패치
  - ACK 지연/누락 케이스를 보완

### 2) 서버 정합성 수렴(invalidate)

- `message.sendAccepted` 수신 시 항상 `chatRoomQueryKeys.listAll()`를 `invalidate`한다.
- 의미:
  - 목록 쿼리를 stale로 표시
  - active observer가 있는 경우 재조회
  - 최종적으로 서버 응답값으로 수렴

## 구현 포인트

- self-message patch + invalidate 진입점:
  - `src/pages/room/ui/useChatRoomStackPageModel.ts`
- RoomFeed realtime patch merge 지점:
  - `src/widgets/room-feed/ui/RoomFeed.tsx`

## 왜 이렇게 구성했는가

- 서버 이벤트만 기다리면 self-message 케이스가 비어 보일 수 있음
- 전부 optimistic만 쓰면 서버와 불일치가 누적될 수 있음
- 따라서 `즉시 패치 + invalidate 재검증` 조합이 UX와 정합성 균형이 가장 좋다.

## 활용 방안: 전송 시점 3단계 동기화

메시지 전송 UX는 아래 3단계를 함께 적용하면 안정적이다.

1. 즉시 반영 (Optimistic)
   - 전송 버튼 직후 pending 메시지를 로컬 목록에 추가한다.
   - 사용자 입장에서는 "보내자마자 보이는" 반응성을 확보한다.

2. 이벤트 확정 (WebSocket)
   - `message.created` 또는 `message.sendAccepted` 수신 시 pending을 정리한다.
   - 내 화면에서도 WebSocket 이벤트를 기준으로 최종 상태를 맞춘다.

3. 서버 재검증 (Refetch/Invalidate)
   - 전송 직후 메시지 목록 쿼리를 재요청한다.
   - 최종 데이터는 서버 응답 기준으로 수렴시켜 정합성을 보장한다.

## 점검 체크리스트

1. 내 메시지 전송 직후 카드 미리보기 텍스트/시간이 즉시 변경되는가
2. 몇 초 내 목록 재조회 후에도 동일 값이 유지되는가
3. 네트워크 탭에서 목록 API 재조회가 실제로 발생하는가
4. 서버 응답의 `lastUserMessagePreview`, `lastUserMessageSentAt`가 최신값인가

## 여전히 미갱신이면

프론트 보정 이후에도 미갱신이면 서버 측 목록 집계 타이밍 이슈일 가능성이 크다.

- 확인 대상 API: `GET /chat-rooms/participants`
- 확인 필드:
  - `lastUserMessagePreview`
  - `lastUserMessageSentAt`
- 필요 조치: 메시지 저장 직후 목록 요약 갱신 타이밍 보정
