# Planner Report 스트리밍 delta + 최종 sync 아키텍처

## 목적

주간 리포트 생성/표시 과정에서 WebSocket chunk(delta) 스트리밍과 최종 데이터 정합(sync) 단계를 분리해 설명한다.

---

## 1. 전체 흐름

```text
1) 소켓으로 chunk(delta) 수신
2) 프론트에서 delta 이어 붙여 스트리밍 UI 표시
3) 스트림 종료 또는 chunk 정지 감지
4) 디바운스 후 최종 데이터 재조회
5) 서버 DB 기준 최종 상태로 정합성 동기화
```

---

## 2. 단계별 의미

### 2-1. 서버 -> chunk(delta) 전송

예:

```text
report.stream.chunk
delta: "오늘의 "
```

```text
report.stream.chunk
delta: "리포트는 "
```

```text
report.stream.chunk
delta: "좋습니다."
```

### 2-2. 프론트에서 이어 붙여 UI 스트리밍

```text
text += delta
```

결과:

```text
오늘의 리포트는 좋습니다.
```

사용자 입장에서는 텍스트가 생성되는 것처럼 보인다.

### 2-3. 스트리밍 중 상태는 임시 상태

스트리밍 중에는 다음 불일치가 발생할 수 있다.

```text
프론트 상태 != 서버 DB
```

원인:

- chunk 일부 누락
- 이벤트 순서 변동
- 서버 후처리
- DB 반영 시점 차이

### 2-4. 최종 sync로 정합성 보정

스트림 종료를 감지하면 최종 데이터를 재조회한다.

예:

```text
report.get
GET /report
```

서버는 DB에 저장된 최종 결과를 반환하고, 프론트는 이를 기준으로 상태를 확정한다.

---

## 3. 디바운스가 필요한 이유

chunk 수신마다 최종 재조회를 호출하면 API 호출이 과도해진다.

```text
chunk 멈춤 감지
-> 일정 시간 대기(debounce)
-> 최종 재조회 1회
```

---

## 4. 패턴 요약

```text
LLM stream
-> UI streaming(delta append)
-> final sync(server source of truth)
```

이 패턴은 AI 채팅/문서/코드/리포트 생성 UI에서 공통으로 사용된다.

---

## 5. 한 줄 정리

delta로 스트리밍 UI를 만들고, 마지막에 서버 DB 기준 최종 데이터로 상태를 동기화하는 패턴이다.
