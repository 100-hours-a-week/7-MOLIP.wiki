# Auth/BFF 완전 쉽게 이해하기 (task/chat 분리 버전)

## 0) 한 줄 요약

- 우리 앱은 백엔드에 바로 가지 않고, 먼저 **BFF(중간 안내소)** 를 지난다.
- 이제 길이 2개다.
  - `task` 길: `"/api/task/*"`
  - `chat` 길: `"/api/chat/*"`

---

## 1) 등장인물 (진짜 쉽게)

- **브라우저(사용자 앱)**: "요청 보내는 사람"
- **BFF(안내소)**: "어디로 갈지 안내하고 전달하는 사람"
- **Task 서버**: 일정/유저/알림 같은 일반 기능 담당
- **Chat 서버**: 채팅/AI 같은 기능 담당

비유하면:

- 브라우저 = 택배 보내는 사람
- BFF = 택배 분류 센터
- Task/Chat 서버 = 실제 목적지 건물

---

## 2) 왜 `task`/`chat`으로 나눴나?

- 서버가 2개로 분리됐기 때문이다.
- 한 길만 쓰면(예전 `/api/bff/*`) 어디 서버로 가야 하는지 헷갈린다.
- 길을 분리하면 운영/장애 확인도 쉬워진다.

---

## 3) 지금 실제 요청 경로

### 3.1 Task로 가는 요청

- 예: 로그인, 유저, 일정, 알림, 회고 등
- 프론트 경로: `"/api/task/..."`
- 업스트림: `API_PROXY_TASK_TARGET` (예: `https://stg.molip.today/api/task`)

### 3.2 Chat으로 가는 요청

- 예: AI 자동 배치
- 프론트 경로: `"/api/chat/..."`
- 업스트림: `API_PROXY_CHAT_TARGET` (예: `https://stg.molip.today/api/chat`)

### 3.3 예전 경로(`/api/bff/*`)는?

- **호환용으로 아직 살아있다.**
- 현재는 내부적으로 `task` 타깃으로 연결된다.
- 즉, 옛 코드는 당장 안 깨지게 두고, 점진적으로 `task/chat`으로 이관하는 상태다.

---

## 4) 요청이 움직이는 순서

예시: 사용자가 일정 관련 API를 호출할 때

1. 브라우저가 `"/api/task/..."` 호출
2. Next.js Route Handler(`app/api/task/[...path]/route.ts`)가 받음
3. 공통 프록시 로직(`app/api/_proxy/route-handler.ts`)이 실행됨
4. 실제 서버(`API_PROXY_TASK_TARGET`)로 전달
5. 응답(본문/헤더/쿠키)을 다시 브라우저에 전달

채팅/AI도 동일하고, 경로만 `"/api/chat/..."`, 타깃만 `API_PROXY_CHAT_TARGET`으로 바뀐다.

---

## 5) 쿠키/토큰은 어떻게 처리하나?

- 브라우저의 쿠키(`cookie`)를 업스트림으로 전달한다.
- 업스트림이 준 `set-cookie`를 다시 브라우저에 전달한다.
- 그래서 로그인/재발급 때 쿠키가 유지된다.
- localhost 개발 환경에서는 쿠키 저장 거부를 줄이기 위한 보정도 들어가 있다.

---

## 6) 코드 위치 빠른 지도

- 공통 프록시 처리: `app/api/_proxy/route-handler.ts`
- 업스트림 URL/헤더/쿠키 유틸: `app/api/bff/_lib.ts`
- task 라우트: `app/api/task/[...path]/route.ts`
- chat 라우트: `app/api/chat/[...path]/route.ts`
- legacy bff 라우트: `app/api/bff/[...path]/route.ts`
- 프론트 API 엔드포인트 맵: `src/shared/api/endpoints.ts`

---

## 7) 환경변수 (필수)

- `NEXT_PUBLIC_API_TASK_BASE_URL=/api/task`
- `NEXT_PUBLIC_API_CHAT_BASE_URL=/api/chat`
- `API_PROXY_TASK_TARGET=https://.../api/task`
- `API_PROXY_CHAT_TARGET=https://.../api/chat`

레거시 호환용(선택):

- `API_PROXY_TARGET=https://.../api/task`

---

## 8) 문제 생기면 여기부터 확인

1. 프론트 호출 경로가 맞는지 (`/api/task` vs `/api/chat`)
2. 타깃 환경변수가 비어있지 않은지
3. 쿠키 전달(`cookie`, `set-cookie`)이 응답에서 유지되는지
4. `/api/bff`가 아직 쓰이고 있다면 어떤 API가 남아있는지

---

## 9) 기억할 핵심 3개

- BFF는 "판단자"가 아니라 "전달자"다.
- 이제 길은 2개다: `task`, `chat`.
- 옛길 `/api/bff`는 임시 호환용이다.
