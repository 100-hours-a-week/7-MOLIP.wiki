# WebSocket / STOMP 세션 충돌 처리 정책

**문서 목적**

STOMP 기반 WebSocket 연결에서 `CONNECT_DUPLICATE_SESSION` 오류가 발생할 경우 안정적인 재연결을 수행하기 위한 세션 관리 정책과 상태 흐름을 정의한다.

이 문서는 다음을 다룬다.

- 세션 충돌 원인
- `CONNECT_DUPLICATE_SESSION` 처리 정책
- 재연결(backoff) 전략
- 토큰 갱신 정책
- 구독 재등록 순서
- 구현 시 상태 관리 규칙

---

## 0. 구조 정리: 새로고침 시 세션 충돌 흐름

### 1. 새로고침 시 실제 흐름

브라우저에서 새로고침을 하면 다음 일이 거의 동시에 일어난다.

```text
old page unload
↓
기존 websocket close 시도
↓
새 페이지 로드
↓
새 websocket connect 시도
```

문제는 old socket 정리와 new socket 연결 사이의 타이밍이다.

### 2. 서버 관점에서 보이는 상태

서버 입장에서 보면 다음과 같은 상태가 된다.

```text
client A (old socket) -> 아직 연결 상태
client A (new socket) -> 새 CONNECT 요청
```

서버 정책이 "한 유저는 한 세션만 허용"이면

```text
이미 연결 있음
↓
CONNECT_DUPLICATE_SESSION 반환
```

즉 서버가 소켓을 열 수 없는 것이 아니라 정책적으로 거부하는 것이다.

### 3. 그래서 클라이언트에서 하는 처리

`CONNECT_DUPLICATE_SESSION`을 받으면 클라이언트는 다음 순서를 수행한다.

```text
현재 소켓 deactivate
↓
disconnect frame 전송
↓
기존 accessToken 그대로 재연결
```

여기서 중요한 점

```text
토큰 문제 아님
세션 충돌 문제
```

그래서 refresh 하지 않는다.

### 4. 왜 기존 소켓을 끊는가

새로고침한 브라우저는 old socket을 직접 제어할 수 없다.

왜냐하면

```text
old socket = 이전 JS runtime
new socket = 새로운 JS runtime
```

즉

```text
old tab context
!=
new tab context
```

그래서 보통 다음 중 하나가 발생한다.

1. 서버가 old socket timeout으로 정리
2. 클라이언트 reconnect backoff로 재시도
3. 서버가 기존 세션을 kill

그래서 백오프 재연결이 필요한 것이다.

### 5. 실제 시간 흐름 예시

```text
t=0 refresh
t=10ms old websocket close 요청
t=50ms new websocket connect
t=80ms server sees old session
t=90ms CONNECT_DUPLICATE_SESSION
t=1s reconnect
t=1.1s old session cleanup 완료
t=1.2s reconnect 성공
```

이게 실무에서 가장 흔한 패턴이다.

### 6. 핵심 개념 정리

정확한 이해는 다음이다.

```text
새로고침
↓
새 socket connect
↓
서버는 기존 socket을 아직 alive로 인식
↓
duplicate session 반환
↓
클라이언트가 backoff 후 reconnect
↓
기존 session 정리 후 연결 성공
```

즉

```text
서버가 새 소켓을 못 여는 게 아니라
기존 세션 정책 때문에 거부하는 것
```

### 7. 이 구조가 존재하는 이유

채팅 시스템에서 중복 세션을 허용하면 문제가 발생한다.

예

```text
user A
socket1
socket2
```

이러면

```text
message duplicate
presence 오류
typing 상태 충돌
```

그래서 대부분 시스템이 다음 정책을 둔다.

```text
1 user = 1 session
```

### 8. 한 줄로 정리

새로고침 시 발생하는 `CONNECT_DUPLICATE_SESSION`의 본질은

```text
old socket cleanup < new connect
```

타이밍 문제이다.

그래서 해결책이

```text
disconnect
+ exponential backoff reconnect
```

이다.

---

## 1. 세션 충돌(CONNECT_DUPLICATE_SESSION) 개념

`CONNECT_DUPLICATE_SESSION`은 동일 사용자 세션이 이미 활성화되어 있을 때 발생하는 서버 응답 코드이다.

일반적으로 다음 상황에서 발생한다.

- 동일 계정으로 여러 WebSocket 연결 시도
- 기존 연결이 서버에 남아있는 상태에서 새 연결 생성
- 네트워크 불안정으로 인해 소켓 종료 이벤트가 정상 전달되지 않은 경우

따라서 이 오류는 토큰 문제가 아니라 세션 충돌 문제이다.

즉,

```text
CONNECT_DUPLICATE_SESSION != 인증 문제
CONNECT_DUPLICATE_SESSION = 세션 충돌 문제
```

따라서 토큰 refresh를 수행하면 안 된다.

---

## 2. CONNECT_DUPLICATE_SESSION 처리 정책

`CONNECT_DUPLICATE_SESSION` 수신 시 다음 정책을 따른다.

### 처리 순서

1. 현재 소켓을 강제 종료
2. 토큰 refresh 없이 동일 accessToken으로 재연결
3. 즉시 재연결 금지 (Backoff 적용)
4. 병렬 재연결 방지

### 처리 절차

```text
CONNECT_DUPLICATE_SESSION 발생
        ↓
현재 소켓 deactivate
        ↓
disconnect frame 전송
        ↓
backoff 대기
        ↓
같은 accessToken으로 재연결
```

---

## 3. 재연결 Backoff 정책

재연결은 즉시 수행하지 않고 지수 백오프(exponential backoff) 방식으로 진행한다.

### 3-1. 지수 백오프(Exponential Backoff) 정의

지수 백오프(exponential backoff)는 재시도(retry)를 할 때 대기 시간을 지수적으로 증가시키는 재시도 전략이다.

즉, 실패할 때마다 다음 재시도까지 기다리는 시간을 늘린다.

예시:

```text
1초 -> 2초 -> 4초 -> 8초 -> 16초
```

일반적인 공식:

```text
delay = base * 2^retryCount
```

예시 (`base = 1s`)

| retry | delay |
| ----- | ----- |
| 0 | 1s |
| 1 | 2s |
| 2 | 4s |
| 3 | 8s |
| 4 | 16s |

### 3-2. 왜 지수 백오프를 사용하는가

지수 백오프는 분산 시스템과 네트워크 시스템에서 표준적인 재시도 전략이다.

대표적으로 다음 시스템에서 사용된다.

- WebSocket reconnect
- HTTP retry
- TCP congestion control
- AWS SDK retry
- Google Cloud API retry

공식 문서에서도 권장된다.

예: Google Cloud Architecture

> Exponential backoff increases the delay between retries to avoid overwhelming the service.  
> [https://cloud.google.com/storage/docs/retry-strategy](https://cloud.google.com/storage/docs/retry-strategy)

### 3-3. 지수 백오프가 필요한 이유

#### 1. 서버 보호 (Thundering Herd 방지)

문제가 발생했을 때 수천 개 클라이언트가 동시에 재연결하면 서버가 죽는다.

예시 상황

```text
서버 restart
↓
모든 클라이언트 reconnect
↓
동시에 요청 폭주
↓
서버 다시 다운
```

이 현상을 Thundering Herd Problem이라고 한다.

지수 백오프를 적용하면

```text
client A 1s
client B 2s
client C 4s
client D 8s
```

재연결 시점이 자연스럽게 분산된다.

#### 2. 네트워크 복구 시간 확보

소켓이 끊어진 원인이 보통 다음이기 때문이다.

- 서버 재시작
- 네트워크 단절
- 로드밸런서 세션 문제

이 경우 즉시 재연결해도 대부분 실패한다.

예시

```text
t=0 server restart
t=0.1 reconnect
t=0.2 reconnect
t=0.3 reconnect
```

서버가 아직 올라오지 않았기 때문에 계속 실패한다.

지수 백오프는 복구 시간을 기다리게 한다.

#### 3. 네트워크 트래픽 감소

즉시 재시도 방식

```text
retry every 100ms
```

10초 동안

```text
100회 reconnect
```

지수 백오프

```text
1s
2s
4s
8s
```

10초 동안

```text
4회 reconnect
```

네트워크 부하가 크게 줄어든다.

### 3-4. WebSocket에서 지수 백오프가 중요한 이유

WebSocket은 연결 상태 기반 프로토콜이다.

즉, 연결 실패 시 다음 문제가 발생할 수 있다.

- 세션 충돌
- reconnect 폭주
- 서버 overload

특히 채팅 시스템에서 다음 패턴이 매우 흔하다.

```text
client connect
↓
network drop
↓
reconnect
↓
duplicate session
↓
reconnect loop
```

지수 백오프를 사용하면

```text
connect 실패
↓
1s wait
↓
2s wait
↓
4s wait
```

세션 정리 시간이 확보된다.

### 3-5. 선형 백오프 vs 지수 백오프

#### 선형 백오프

```text
1s
2s
3s
4s
5s
```

증가 폭이 작다.

문제

- 재시도 횟수 많음
- 트래픽 증가

#### 지수 백오프

```text
1s
2s
4s
8s
16s
```

증가 폭이 빠르다.

장점

- 서버 보호
- 트래픽 감소
- 안정적 복구

### 3-6. WebSocket reconnect에서 일반적인 설정

실무에서 자주 사용하는 설정

```text
baseDelay = 1s
maxDelay = 30s
maxRetry = 5~10
```

예시

```text
1s
2s
4s
8s
16s
```

### 3-7. 채팅 시스템에서 지수 백오프를 쓰는 이유

특히 `CONNECT_DUPLICATE_SESSION` 같은 경우 문제 원인은 다음과 같다.

```text
old socket 아직 서버에 살아있음
```

즉시 reconnect하면

```text
duplicate
duplicate
duplicate
```

반복된다.

지수 백오프를 적용하면

```text
old socket cleanup
↓
reconnect 성공
```

### 3-8. 핵심 정리

지수 백오프를 사용하는 이유

1. 서버 트래픽 보호
2. Thundering Herd 방지
3. 네트워크 복구 시간 확보
4. reconnect loop 방지
5. 분산 시스템 안정성 확보

재시도 기본 정책

```text
1s -> 2s -> 4s -> 8s
최대 5 ~ 8회
성공 시 retryCounter reset
```

---

## 4. 병렬 재연결 방지 정책

여러 reconnect 시도가 동시에 발생하면 세션 충돌이 더 심해진다.

따라서 다음 제어 변수를 사용한다.

| 변수 | 역할 |
| --- | --- |
| `isReconnecting` | 재연결 루프 실행 여부 |
| `retryTimer` | backoff 타이머 |
| `startLock` | `start()` 중복 실행 방지 |

### 정책

```text
start() 중복 호출 금지
재연결 루프는 하나만 실행
```

---

## 5. Token Refresh 정책

토큰 refresh는 다음 상황에서만 수행한다.

### TOKEN_EXPIRED

```text
socket.reconnectRequired(code=TOKEN_EXPIRED)
      ↓
refresh()
      ↓
새 accessToken 발급
      ↓
start(newToken)
```

### DUPLICATE_SESSION

```text
refresh 금지
기존 accessToken 그대로 재연결
```

### 정책 정리

| 오류 코드 | 처리 |
| --- | --- |
| `TOKEN_EXPIRED` | refresh 후 재연결 |
| `CONNECT_DUPLICATE_SESSION` | refresh 없이 재연결 |

---

## 6. 방 재구독 정책

WebSocket 연결 이후 구독 순서가 중요하다.

### 올바른 순서

```text
socket connect
      ↓
handshake 성공
      ↓
socket.connected = true
      ↓
subscribe.room
```

### 금지 패턴

```text
connect 시도
   ↓
subscribe.room 즉시 실행
```

이 경우

```text
세션 충돌 가능성 증가
```

---

## 7. 권장 상태 머신

세션 상태는 다음 상태 머신으로 관리한다.

```text
IDLE
  ↓
CONNECTING
  ↓
CONNECTED
  ↓
ERROR
  ↓
RECONNECTING (backoff)
  ↓
CONNECTING
```

`CONNECT_DUPLICATE_SESSION` 발생 시

```text
CONNECTED
   ↓
ERROR
   ↓
RECONNECTING
   ↓
CONNECTING
```

---

## 8. 구현 가이드 (`chatStompSession.ts`)

구현 시 다음 로직이 필요하다.

### 재연결 가드

```ts
if (isReconnecting) return;
```

### start 중복 방지

```ts
if (this.startLock) return;
```

### backoff 재연결

```ts
setTimeout(() => {
  start(accessToken);
}, backoff);
```

---

## 9. 핵심 요약

세션 충돌 처리의 핵심 원칙은 다음과 같다.

1. `CONNECT_DUPLICATE_SESSION` 발생 시 refresh 금지
2. 현재 소켓만 종료 후 재연결
3. 지수 백오프 재연결
4. 병렬 reconnect 방지
5. handshake 이후에만 구독 수행

관련 트러블슈팅:

- [Chat stale close 이후 CONNECT_DUPLICATE_SESSION 트러블슈팅](chat-stale-close-duplicate-session-troubleshooting)

---

## 10. 브라우저 unload와 서버 세션 정리 타이밍

브라우저는 페이지 unload 시 WebSocket을 닫으려고 시도한다.
하지만 서버 입장에서는 기존 세션이 즉시 정리되지 않기 때문에 새 연결이 들어오면 `CONNECT_DUPLICATE_SESSION`이 발생할 수 있다.

즉 문제의 핵심은 브라우저가 안 끊는 것이 아니라 서버가 아직 세션을 정리하지 못한 상태에서 재연결이 들어오는 것이다.

아래 순서로 이해하면 정확하다.

### 10-1. 브라우저 새로고침 시 실제로 일어나는 일

브라우저에서 `F5` 또는 `location.reload()`를 하면 다음 흐름이 발생한다.

```text
page unload
↓
WebSocket close frame 전송 시도
↓
TCP connection close
↓
페이지 새로 로드
↓
새 WebSocket 연결 시도
```

즉 브라우저는 WebSocket을 닫으려고 한다.

MDN WebSocket API 문서에서도 명시되어 있다.

> When a page is closed or navigated away from, the browser will close the WebSocket connection.  
> [https://developer.mozilla.org/en-US/docs/Web/API/WebSocket](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket)

### 10-2. 그런데 왜 duplicate session이 발생하는가

문제는 서버 관점의 타이밍 문제다.

새로고침 타임라인을 보면 다음과 같다.

```text
t=0   page refresh
t=1   browser sends websocket close
t=2   server 아직 세션 cleanup 안됨
t=3   client 새 websocket connect
t=4   server sees existing session
t=5   CONNECT_DUPLICATE_SESSION
```

즉

```text
old socket cleanup < new connect
```

이 순서가 되면 duplicate session이 발생한다.

특히 다음 상황에서 더 자주 발생한다.

- STOMP broker
- load balancer
- Redis session store
- clustered websocket server

세션 정리가 수백 ms ~ 몇 초 늦을 수 있다.

### 10-3. 의도적으로 disconnect 해야 하는가

대부분의 경우 필수는 아니다.

하지만 다음 상황에서는 권장된다.

SPA 라우팅 환경(React/Next.js)에서는 페이지 전환 시 unload가 발생하지 않을 수 있다.

```text
page change
```

이 경우 소켓이 살아있을 수 있다.

```text
socket 살아있음
```

따라서 다음 패턴이 필요하다.

```text
component unmount
↓
socket.deactivate()
```

STOMP 공식 라이브러리도 이를 권장한다.

> Call client.deactivate() to gracefully disconnect.  
> [https://stomp-js.github.io/api-docs/latest/classes/Client.html](https://stomp-js.github.io/api-docs/latest/classes/Client.html)

### 10-4. 실무에서 사용하는 해결 방법

채팅 시스템에서는 보통 3가지 전략을 동시에 사용한다.

#### 1. reconnect backoff

duplicate 발생 시

```text
1s -> 2s -> 4s -> 8s
```

지수 백오프 후 reconnect

#### 2. duplicate session 처리

```text
CONNECT_DUPLICATE_SESSION
↓
disconnect current socket
↓
same token reconnect
```

#### 3. reconnect lock

중복 reconnect 방지

```text
isReconnecting
retryTimer
startLock
```

### 10-5. Slack/Discord 같은 서비스도 동일 문제 있음

실시간 채팅 서비스에서 duplicate session은 매우 흔하다.

대표적인 원인

```text
refresh
network glitch
mobile network switch
tab duplication
```

그래서 대부분 다음 구조를 사용한다.

```text
WebSocket Manager
   ↓
Connection State Machine
   ↓
Backoff Reconnect
```

### 10-6. 핵심 정리

정확한 원인은 다음이다.

```text
브라우저가 소켓을 안 닫아서가 아님
```

정확히는

```text
old socket cleanup이 늦어서
new connect가 먼저 들어오기 때문
```

그래서 해결 방법은 다음 3가지다.

1. duplicate session backoff reconnect
2. reconnect lock
3. subscribe timing control

추가 참고:

```ts
useEffect(() => {
  socket.start();
}, []);
```

위 패턴은 React StrictMode, HMR, `start()` 중복 호출과 결합되면 duplicate session 빈도를 높일 수 있다.
