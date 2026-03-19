# Chat 도메인 허브 문서

> 이 문서는 **Chat 도메인 단일 진입점(Hub)** 이다.  
> Chat 관련 기능, 구조 기준, 페이지별 문서를 한 곳에서 탐색할 수 있도록 구성한다.

---

## 1. 도메인 개요 (WHAT)

- Chat 도메인은 실시간 채팅 상호작용 및 대화 흐름을 담당한다.
- 포함 페이지:
  - ChatRoomPage

관련 문서

- 도메인 개요 상세: (작성 예정)

---

## 2. 구조 기준 및 설계 원칙 (WHY / RULE)

- Chat 도메인 구조 기준: (작성 예정)
- WebSocket 연결 전략 설계 검토: [WebSocket 연결 전략 검토](chat-websocket-connection-strategy-design)
- HTTP 프록시 vs WebSocket base URL 트러블슈팅: [Chat WebSocket base URL vs HTTP 프록시 트러블슈팅](chat-websocket-base-url-vs-http-proxy-troubleshooting)
- Handshake vs STOMP CONNECT 인증 트러블슈팅: [Chat WebSocket Handshake vs STOMP CONNECT 인증 트러블슈팅](chat-websocket-handshake-vs-stomp-connect-auth-troubleshooting)
- XSRF-Token 장애 포스트모템: [XSRF-Token 이슈 포스트모템 (2026-03-20)](chat-xsrf-token-incident-postmortem-2026-03-20)
- STOMP/WebSocket 세션 충돌 처리 정책: [WebSocket / STOMP 세션 충돌 처리 정책](chat-duplicate-session-reconnect-troubleshooting)
- Stale close 이후 duplicate session 트러블슈팅: [Chat stale close 이후 CONNECT_DUPLICATE_SESSION 트러블슈팅](chat-stale-close-duplicate-session-troubleshooting)
- Heartbeat 비용 오해와 소켓 생명주기 최적화: [Chat heartbeat 비용 오해와 소켓 생명주기 최적화](chat-heartbeat-vs-socket-lifecycle-troubleshooting)
- RoomFeed 내 메시지 미리보기 미갱신 트러블슈팅: [Chat RoomFeed 내 메시지 미리보기 미갱신 트러블슈팅](chat-self-message-preview-not-updating-troubleshooting)
- 소켓 연결 구조 맵: [Chat 소켓 연결 구조 맵](chat-socket-connection-structure-map)
- 메시지 목록 조합 구조 맵: [Chat 메시지 목록 조합 구조 맵](chat-message-feed-composition-structure-map)
- 실시간 이벤트 전달 아키텍처 트레이드오프: [Chat 실시간 이벤트 전달 아키텍처 트레이드오프](chat-realtime-event-delivery-architecture-tradeoff)
- 의존성/레이어 구조 맵: (작성 예정)
- 도메인 타입 및 계약 정의: (작성 예정)

---

## 3. 현재 구조 상태 (Architecture Snapshot)

- Chat 전체 구조 맵: [Chat 소켓 연결 구조 맵](chat-socket-connection-structure-map)
- Chat 메시지 조합 구조 맵: [Chat 메시지 목록 조합 구조 맵](chat-message-feed-composition-structure-map)
- 도메인 타입/계약 정의: (작성 예정)
- 페이지별 구조 스냅샷:
  - ChatRoom 구조 스냅샷: (작성 예정)

---

## 4. 페이지별 기능 문서 (HOW)

### 4.1 ChatRoomPage

- 페이지 개요: (작성 예정)
- 기능/상태 규격: (작성 예정)
- 설계 문서: [WebSocket 연결 전략 검토](chat-websocket-connection-strategy-design)
- 구조 맵 문서: [Chat 소켓 연결 구조 맵](chat-socket-connection-structure-map)
- 구조 맵 문서: [Chat 메시지 목록 조합 구조 맵](chat-message-feed-composition-structure-map)
- 설계 문서: [Chat 실시간 이벤트 전달 아키텍처 트레이드오프](chat-realtime-event-delivery-architecture-tradeoff)
- 트러블슈팅: [Chat WebSocket base URL vs HTTP 프록시 트러블슈팅](chat-websocket-base-url-vs-http-proxy-troubleshooting)
- 트러블슈팅: [Chat WebSocket Handshake vs STOMP CONNECT 인증 트러블슈팅](chat-websocket-handshake-vs-stomp-connect-auth-troubleshooting)
- 트러블슈팅: [Chat stale close 이후 CONNECT_DUPLICATE_SESSION 트러블슈팅](chat-stale-close-duplicate-session-troubleshooting)
- 트러블슈팅: [Chat heartbeat 비용 오해와 소켓 생명주기 최적화](chat-heartbeat-vs-socket-lifecycle-troubleshooting)
- 트러블슈팅: [Chat RoomFeed 내 메시지 미리보기 미갱신 트러블슈팅](chat-self-message-preview-not-updating-troubleshooting)
- 트러블슈팅: [XSRF-Token 이슈 포스트모템 (2026-03-20)](chat-xsrf-token-incident-postmortem-2026-03-20)
- 정책: [WebSocket / STOMP 세션 충돌 처리 정책](chat-duplicate-session-reconnect-troubleshooting)
- 변경 이력 문서: (작성 예정)

---

## 5. 트러블슈팅 모음

> Chat 기능 구현/운영 중 발생한 실시간 인증/연결/복구 이슈를 모아둔다.

- 소켓 베이스 URL/프록시 불일치: [Chat WebSocket base URL vs HTTP 프록시 트러블슈팅](chat-websocket-base-url-vs-http-proxy-troubleshooting)
- STOMP CONNECT 인증 분기: [Chat WebSocket Handshake vs STOMP CONNECT 인증 트러블슈팅](chat-websocket-handshake-vs-stomp-connect-auth-troubleshooting)
- 중복 세션 복구 정책: [WebSocket / STOMP 세션 충돌 처리 정책](chat-duplicate-session-reconnect-troubleshooting)
- stale close 이후 중복 세션: [Chat stale close 이후 CONNECT_DUPLICATE_SESSION 트러블슈팅](chat-stale-close-duplicate-session-troubleshooting)
- heartbeat/lifecycle 최적화: [Chat heartbeat 비용 오해와 소켓 생명주기 최적화](chat-heartbeat-vs-socket-lifecycle-troubleshooting)
- 메시지 미리보기 미갱신: [Chat RoomFeed 내 메시지 미리보기 미갱신 트러블슈팅](chat-self-message-preview-not-updating-troubleshooting)
- XSRF-Token 장애 대응: [XSRF-Token 이슈 포스트모템 (2026-03-20)](chat-xsrf-token-incident-postmortem-2026-03-20)

운영 원칙:

- 허브에는 링크와 한 줄 맥락만 유지하고 상세 로그/원인 분석은 개별 문서에 기록한다.
- 장애 재현/복구 분기가 변경되면 관련 트러블슈팅 문서를 먼저 갱신하고 허브 링크를 유지한다.

---

## 6. 문서 운영 규칙

- 본 문서는 허브 역할만 수행하며 상세 설명을 직접 작성하지 않는다.
- 구조 기준/타입/맵 문서가 생성되면 본 문서에서 링크로만 연결한다.
- 성능 측정/최적화 문서는 `03. 성능 & 품질` 섹션에서 관리한다.

---

## 7. 문서 성격 요약

- 문서 유형: 도메인 허브
- 주요 목적: Chat 도메인 문서 탐색 경로 제공
