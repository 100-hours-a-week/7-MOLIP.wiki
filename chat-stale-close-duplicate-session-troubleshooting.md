# Chat stale close 이후 CONNECT_DUPLICATE_SESSION 트러블슈팅

## 1. 로그 기반 결론

이번 케이스의 핵심 원인은 아래 흐름이다.

1. 첫 번째 WebSocket(STOMP) 연결은 정상 수립됨
2. 일정 시간(예: 약 65초) 이후 두 번째 `CONNECT` 발생
3. 서버가 기존 세션을 아직 정리하지 못한 상태에서 신규 연결을 중복 세션으로 판단
4. `CONNECT_DUPLICATE_SESSION` 반환

즉, 갑자기 끊긴 것이 아니라 조용한 끊김(stale close) 이후 자동 재연결이 붙으며 duplicate가 발생한 패턴이다.

---

## 2. 근거

- 첫 번째 연결은 `socket.connected` 및 `subscribed.room`까지 정상 완료
- 두 번째 `CONNECT`가 짧은 간격(약 65초 후)으로 재발
- `CONNECTED heart-beat:0,0`으로 heartbeat 협상이 꺼진 상태
- 두 번째 `CONNECT`의 토큰 값이 첫 연결과 동일(토큰 갱신 이슈 아님)

위 관찰로 `토큰 문제`보다는 `idle/stale close + 세션 정리 지연` 가능성이 높다.

---

## 3. 왜 바로 CONNECT_DUPLICATE_SESSION이 발생하는가

첫 연결이 비정상 종료되거나 idle 경계에서 끊기면 서버 세션 정리가 즉시 완료되지 않을 수 있다.
이 시점에 자동 재연결이 먼저 들어오면 서버는 기존 세션이 살아있다고 판단한다.

```text
stale close
-> auto reconnect
-> old session not cleaned yet
-> CONNECT_DUPLICATE_SESSION
```

### 3-1. Race Condition 관점 정리

이 문제의 핵심은 클로저 이슈가 아니라 비동기 이벤트 순서 충돌(Race Condition)이다.

핵심 키워드:

- Event Loop
- Task Queue / Microtask Queue
- Race Condition
- WebSocket Reconnect Strategy
- Connection Lifecycle Management

표현 가이드:

- `state`는 현재 상태(`CONNECTED`, `DISCONNECTED`)를 의미한다.
- `race condition`은 실행 순서 충돌 문제를 의미한다.
- 본 이슈는 state 자체보다 race condition으로 분류하는 것이 정확하다.

추천 키워드 표기:

- `Event Loop / WebSocket Reconnect / Race Condition`
- `Event Loop 기반 WebSocket Reconnect Race Condition`
- `WebSocket Connection Lifecycle & Race Condition Handling`

현상은 아래 순서 충돌로 설명할 수 있다.

```text
기존 세션 정리 완료
vs
신규 CONNECT 시도
```

신규 `CONNECT`가 먼저 실행되면 서버는 중복 세션으로 판단한다.

```text
old cleanup not finished
-> new CONNECT
-> CONNECT_DUPLICATE_SESSION
```

따라서 해결 포인트는 아래와 같다.

1. reconnect guard(`isReconnecting`, `startLock`)로 중복 실행 차단
2. backoff 재시도로 세션 정리 시간 확보
3. connection state 기반으로 `CONNECTING/CONNECTED/RECONNECTING` 전이 고정

요약:

```text
비동기 실행 순서 충돌을
상태 관리 + 재시도 전략으로 제어하는 문제
```

---

## 4. 우선 조치 순서

### 4-1. 서버 heartbeat 활성화 (최우선)

`CONNECTED`에서 `heart-beat:0,0`이 나오지 않도록 서버 heartbeat를 활성화한다.
idle 구간에서 조용한 끊김을 조기에 감지하도록 한다.

현재 관측된 설정:

```text
server: heart-beat 0,0
client: heart-beat 10000,10000
```

이 상태에서는 heartbeat 기대치가 양쪽에서 맞지 않아 keepalive 기반 상태 감지가 제대로 동작하지 않는다.
해결은 서버/클라이언트 heartbeat 정책을 동일 기준으로 맞추는 것이다.

권장 정렬 예:

```text
server: 10000,10000
client: 10000,10000
```

### 4-2. 서버 세션 교체 정책 적용

same user/device 신규 연결 시 기존 세션을 강제 정리 후 신규 연결을 허용한다.
또는 `retryAfterMs`를 내려 클라이언트 재시도 타이밍을 제어한다.

### 4-3. 클라이언트 keepalive ping 추가 (선택)

필요 시 앱 레벨 ping(20~30초)을 추가해 idle timeout 환경에서 연결 생존성을 높인다.

---

## 5. 요약

핵심은 아래 한 줄이다.

```text
끊김(stale) -> 자동 재연결 -> old 세션 미정리 -> duplicate
```

따라서 문제 해결은 다음 순서로 접근한다.

1. heartbeat 활성화
2. 서버 세션 교체/정리 정책 명확화
3. 필요 시 클라이언트 keepalive 및 재연결 제어 강화

---

## 6. `heart-beat:0,0` 의미와 재연결 트리거 구분

지금 항목들은 재연결이 필요한 상황을 설명하는 내용이고, `heart-beat:0,0` 자체의 의미와는 다른 개념이다.
따라서 문서에서는 두 개를 분리해 설명한다.

### 6-1. `CONNECTED heart-beat:0,0`의 정확한 의미

`heart-beat:0,0`은 STOMP heartbeat 협상 결과를 의미한다.

```text
heart-beat:cx,sy
```

| 값 | 의미 |
| -- | --- |
| `cx` | client -> server heartbeat |
| `sy` | server -> client heartbeat |

따라서

```text
heart-beat:0,0
```

의 의미는 다음과 같다.

```text
client -> server heartbeat 없음
server -> client heartbeat 없음
```

즉 STOMP keepalive 비활성화 상태다.

이 값 자체는 오류도 아니고 재연결 트리거도 아니다.

### 6-2. WebSocket 재연결이 필요한 상황

다음 상황에서는 WebSocket 연결이 끊어질 수 있으므로 재연결 로직이 필요하다.

#### 네트워크 단절

예:

```text
wifi change
mobile network switch
vpn change
```

이 경우 TCP connection이 끊어진다.

#### 서버 재시작 / 배포

서버가 restart되면

```text
모든 websocket connection 종료
```

된다.

#### heartbeat timeout

heartbeat가 활성화된 경우

```text
일정 시간 ping/pong 없음
-> connection dead 판단
```

으로 reconnect가 필요하다.

하지만

```text
heart-beat:0,0
```

이면 이 timeout은 발생하지 않는다.

#### 토큰 재발급 성공 직후

토큰이 바뀌면 기존 소켓은

```text
old token
```

을 사용하고 있기 때문에 보통

```text
disconnect
-> reconnect(new token)
```

을 수행한다.

#### 앱 / 브라우저 resume

예:

```text
sleep -> wake
background -> foreground
```

이 경우

```text
socket ghost connection
```

이 발생할 수 있기 때문에 reconnect가 필요할 수 있다.

### 6-3. 문서 구조 권장안

문서에서는 아래 두 항목을 분리해 관리하는 것이 정확하다.

#### STOMP Heartbeat

`heart-beat:0,0`

- client -> server heartbeat 없음
- server -> client heartbeat 없음
- keepalive 비활성화 상태

#### WebSocket 재연결 트리거

다음 상황에서는 재연결 로직이 필요하다.

- 네트워크 일시 단절
- 서버 재시작 / 배포
- heartbeat timeout
- 토큰 재발급 후
- 브라우저 resume

### 6-4. 운영 포인트

현재 로그처럼

```text
heart-beat:0,0
```

이면 다음 문제가 발생하기 쉽다.

```text
ghost websocket
```

예:

```text
wifi 끊김
-> socket 죽음
-> 클라이언트는 모름
-> reconnect 안함
```

그래서 채팅 서비스에서는 보통 아래처럼 heartbeat를 활성화한다.

```text
heart-beat:10000,10000
```

### 6-5. 한 줄 정리

```text
heart-beat:0,0 = heartbeat 비활성화 상태
```

현재 항목들은 heartbeat 의미 설명이 아니라 WebSocket 재연결이 필요한 상황에 대한 설명이다.

---

## 7. heartbeat 사용 필요성

### 7-1. heartbeat가 없는 경우 발생하는 상태

heartbeat가 없으면 연결 상태를 확인할 메커니즘이 없다.

```text
client <-> server websocket 연결
```

네트워크가 끊겨도

```text
wifi drop
```

```text
TCP connection close 이벤트 없음
```

상태가 될 수 있다.

즉 아래처럼 양쪽 모두 연결된 것으로 오인할 수 있다.

```text
client: 연결된 줄 앎
server: 연결된 줄 앎
실제로는 연결 끊김
```

이 상태를 ghost connection이라고 본다.

### 7-2. ghost connection이 만드는 문제

#### 1. 메시지 전달 실패

```text
client -> send message
```

```text
network dead
```

```text
server 못 받음
```

그런데 클라이언트는

```text
socket.connected = true
```

로 알고 있을 수 있다.

#### 2. reconnect 트리거 부재

보통 reconnect는 아래 이벤트에서 발생한다.

```text
socket close
socket error
heartbeat timeout
```

하지만

```text
heartbeat 없음
close 이벤트 없음
```

이면

```text
reconnect trigger 없음
```

상태가 되어 reconnect가 장시간 발생하지 않을 수 있다.

#### 3. 서버 세션 잔존으로 duplicate 증가

네트워크가 끊겨도 서버가 세션을 alive로 보는 경우가 생긴다.

```text
새 websocket connect
-> CONNECT_DUPLICATE_SESSION
```

즉 duplicate session 문제와 직접 연결된다.

#### 4. presence 정확도 저하

연결 기반 presence를 쓰는 채팅 시스템에서는 아래 불일치가 생긴다.

```text
user 실제로 offline
server는 online으로 인식
```

### 7-3. heartbeat가 필요한 이유

heartbeat는 연결 생존 확인 메커니즘이다.

```text
client -> ping
server -> pong
```

일정 시간 동안 응답이 없으면 dead로 판단해 연결을 정리하고 재연결한다.

예:

```text
heartbeat interval = 10s
10초 동안 메시지 없음
-> ping
-> ping 응답 없음
-> socket close
-> reconnect
```

### 7-4. heartbeat가 없을 때의 fallback 한계

heartbeat가 없으면 결국 TCP keepalive/timeout에 의존한다.
환경에 따라 감지 시간이 길어질 수 있다.

```text
30초
2분
5분
```

실시간 서비스 입장에서는 늦다.

### 7-5. 채팅 서비스 권장 설정

채팅 시스템에서는 빠른 상태 감지/재연결/presence 정확성을 위해 heartbeat를 활성화한다.

```text
heart-beat:10000,10000
```

### 7-6. 핵심 정리

`heart-beat:0,0`이면 다음 문제가 발생할 수 있다.

1. ghost websocket connection
2. reconnect 트리거 부재
3. 메시지 손실
4. duplicate session 증가
5. online presence 오류

한 줄 요약:

```text
heartbeat가 없으면 연결이 죽어도 모른다.
```

즉 ghost connection 확률이 올라가고, old session cleanup 지연과 결합하면 duplicate session 빈도도 높아질 수 있다.

관련 문서:

- [Chat heartbeat 비용 오해와 소켓 생명주기 최적화](chat-heartbeat-vs-socket-lifecycle-troubleshooting)
