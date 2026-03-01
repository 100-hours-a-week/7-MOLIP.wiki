# Chat WebSocket base URL vs HTTP 프록시 트러블슈팅

## 1. 문제 정의

로컬 개발 환경에서 HTTP API 호출은 Next.js BFF 프록시(`/api/chat/*`)를 통해 안정화했는데,  
WebSocket 연결에서도 동일하게 프록시를 거쳐야 하는지 혼선이 발생했다.

혼선의 핵심은 다음 두 경로를 같은 문제로 인식한 데 있다.

- HTTP fetch 인증: 쿠키 기반 인증 + SameSite 영향
- WebSocket(STOMP) 인증: CONNECT frame 헤더 기반 토큰 전달

결과적으로 "HTTP에서 프록시가 필요했으니 WebSocket도 프록시가 필요하다"는 가정이 생겼다.

## 2. 우려 지점 / 가설

- [가설 1] WebSocket도 HTTP handshake를 사용하므로 SameSite 이슈가 동일하게 발생할 수 있다.
- [가설 2] WebSocket도 Next.js BFF(`/api/*`)로 프록시하면 인증/도메인 이슈를 같이 해결할 수 있다.
- [검증된 사실] 현재 WebSocket 인증은 쿠키가 아니라 STOMP CONNECT 헤더(`accessToken`, `deviceId`)를 사용한다.
- [검증된 사실] 현재 Next.js Route Handler 기반 BFF는 fetch 요청/응답 파이프라인이며, WebSocket upgrade 스트림 유지 역할과 다르다.

## 3. 런타임 분석

1. HTTP API 호출 시 브라우저는 same-origin인 BFF(`/api/chat`)로 요청을 보낸다.
2. BFF는 브라우저 쿠키를 수신하고, 업스트림(`stg.molip.today`)으로 전달하거나 Authorization 헤더로 변환한다.
3. 이 경로는 쿠키 저장/전송 정책(SameSite, Secure) 영향을 낮추는 데 목적이 있다.
4. WebSocket은 `wss://...` base URL로 직접 handshake 후 STOMP CONNECT frame을 전송한다.
5. 현재 인증 값은 CONNECT frame 헤더에 포함되며, 쿠키 자동 전송에 의존하지 않는다.
6. 따라서 현재 구조에서 WebSocket 인증 실패 원인은 SameSite보다 토큰 값, CONNECT 헤더, 서버 측 CORS/Origin 허용 정책에서 먼저 점검해야 한다.

## 4. 기술적 근거

- HTTP 프록시 경로의 본질:
  - 요청/응답 단위 처리
  - 브라우저 쿠키 정책 회피 및 서버 측 헤더 제어
- WebSocket 연결의 본질:
  - Upgrade 이후 장기 양방향 스트림 유지
  - 인증은 handshake 헤더 또는 STOMP CONNECT frame 헤더 방식으로 분리 가능
- 현재 프로젝트 적용 방식:
  - HTTP: BFF 프록시 사용
  - WebSocket: 백엔드 소켓 엔드포인트 direct 연결 + STOMP CONNECT 헤더 인증
- 인프라 레벨 WebSocket 프록시 가능 범위:
  - Nginx, ALB, Cloudflare, Node.js custom server의 upgrade 처리에서는 가능
  - Next.js Route Handler(fetch 기반 BFF)를 HTTP 프록시처럼 재사용하는 방식과는 역할이 다르다.

## 5. 결론 및 설계 결정

현재 구조의 결론은 아래와 같다.

- HTTP fetch는 BFF 프록시를 유지한다.
- WebSocket은 프록시를 추가하지 않고 백엔드 `wss` base URL로 직접 연결한다.
- WebSocket 인증은 STOMP CONNECT 헤더(`accessToken`, `deviceId`)를 표준 경로로 사용한다.

즉, 이 문제는 "교체"가 아니라 "역할 분담"으로 정리해야 한다.

- BFF는 쿠키/HTTP 인증 안정화 책임
- WebSocket direct 연결은 실시간 스트림 유지 책임

## 6. 리스크 및 고려사항

- 리스크 1: WebSocket에서 토큰 갱신 시점이 어긋나면 CONNECT 실패 또는 구독 끊김이 발생할 수 있다.
- 리스크 2: 백엔드 CORS/Origin 허용 설정이 배포 환경별로 불일치하면 로컬에서는 되고 스테이징에서 실패할 수 있다.
- 리스크 3: HTTP와 WebSocket 인증 경로가 분리되어 있어 관측 지표/로그가 분산되면 원인 추적 시간이 증가할 수 있다.

완화 전략:

- 소켓 연결 전 최신 accessToken 보장 로직과 재연결 정책을 명시한다.
- 환경별(`local/staging/prod`) WebSocket Origin 허용 목록을 체크리스트로 관리한다.
- HTTP(BFF) 로그와 WebSocket(STOMP CONNECT/ERROR) 로그를 동일 트레이스 ID 또는 세션 ID로 묶어 관측한다.

## 7. 최종 요약

HTTP BFF 프록시는 쿠키 기반 인증의 SameSite 문제를 완화하기 위한 경로이고,  
WebSocket은 STOMP CONNECT 헤더 기반 인증을 사용하므로 현재 구조에서는 동일 문제로 취급하지 않는다.  
따라서 `HTTP=프록시`, `WebSocket=직접 wss 연결`로 책임을 분리하는 것이 가장 일관된 설계 결정이다.

