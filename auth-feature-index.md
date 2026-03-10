# Auth 도메인 허브 문서

> 이 문서는 **Auth 도메인 단일 진입점(Hub)** 이다.  
> Auth 관련 기능, 구조 기준, 인증 흐름 문서를 한 곳에서 탐색할 수 있도록 구성한다.

---

## 1. 도메인 개요 (WHAT)

- Auth 도메인은 로그인/회원가입/로그아웃/토큰 재발급/세션 복원 흐름을 담당한다.
- 포함 페이지/기능:
  - Login
  - Signup
  - AuthRouteWatcher(보호 라우트 진입 제어)
  - App bootstrap 기반 세션 복원

관련 문서

- 도메인 개요 상세: [로그인/토큰 갱신 구조 (BFF + 쿠키)](auth-login-refresh-structure)

---

## 2. 구조 기준 및 설계 원칙 (WHY / RULE)

> Auth 도메인의 구조/경계/전달 규칙 문서만 연결한다.

- Auth 경계/레이어 기준: [Auth 경계 어댑터 패턴](auth-boundary-adapter-guide)
- 인증 프록시 아키텍처: [프록시 구조](proxy-structure)
- 쿠키 전달 운영 원칙: [Proxy 쿠키 전달 트러블슈팅](proxy-cookie-forwarding-troubleshooting)
- 토큰 수명/새로고침 원리: [새로고침 시 Access Token이 사라지는 이유](why-access-token-disappears-on-refresh)
- 공통 레이어 규칙: [FSD 경계 규칙 (공통)](homeplanner-fsd-boundary)
- 공통 스토어 배치 규칙: [FSD Store 위치 정책](fsd-store-placement-policy)

---

## 3. 현재 구조 상태 (Architecture Snapshot)

> 현재 인증 경로와 세션 복원 흐름을 빠르게 파악하는 스냅샷 문서만 연결한다.

- 로그인/리프레시 전체 시퀀스: [로그인/토큰 갱신 구조 (BFF + 쿠키)](auth-login-refresh-structure)
- 프록시 라우팅/헤더 전달: [프록시 구조](proxy-structure)
- 쿠키 Path/전송 오류 점검: [Proxy 쿠키 전달 트러블슈팅](proxy-cookie-forwarding-troubleshooting)

---

## 4. 페이지별 기능 문서 (HOW)

### 4.1 Login

- 로그인 + RT 쿠키 발급 흐름: [로그인/토큰 갱신 구조 (BFF + 쿠키)](auth-login-refresh-structure)
- 프록시 경유 구조: [프록시 구조](proxy-structure)

### 4.2 Signup

- 페이지 개요: (작성 예정)
- 기능/상태 규격: (작성 예정)

### 4.3 Session Restore / Guard

- 앱 시작 시 세션 복원: [로그인/토큰 갱신 구조 (BFF + 쿠키)](auth-login-refresh-structure)
- 경계/스토어 책임 기준: [Auth 경계 어댑터 패턴](auth-boundary-adapter-guide)
- AT SessionStorage 저장 정책: [Access Token SessionStorage 저장 정책](auth-access-token-session-storage-policy)
- AT 휘발 동작 원리: [새로고침 시 Access Token이 사라지는 이유](why-access-token-disappears-on-refresh)

### 4.4 Auth/BFF 상세 설계·운영 문서

- [Auth/BFF 완전 쉽게 이해하기 (task/chat 분리)](auth-bff-easy-guide)
- [Auth 경계 어댑터 패턴](auth-boundary-adapter-guide)
- [로그인/토큰 갱신 구조 (BFF + 쿠키)](auth-login-refresh-structure)
- [Access Token SessionStorage 저장 정책](auth-access-token-session-storage-policy)
- [Auth 리다이렉트/재발급 제어 정책](auth-redirect-control-policy)
- [프록시 구조](proxy-structure)
- [Proxy 관측/배포/롤백 운영 가이드](proxy-observability-rollout-guide)
- [Proxy V2 대체 증빙 리포트](proxy-v2-evidence)
- [Proxy 이슈 Close 매핑표](proxy-issue-close-mapping)
- [Proxy 후속 확장 범위 (API 목록)](proxy-api-expansion-scope)
- [Auth refresh 200 직후 후속 요청 401 레이스 트러블슈팅](auth-refresh-200-followup-401-race-troubleshooting)
- [Task/Chat 분리 환경 JWT 검증 불일치 트러블슈팅](auth-task-chat-jwt-validation-alignment)
- [새로고침 시 Access Token이 사라지는 이유](why-access-token-disappears-on-refresh)

### 4.5 Proxy 이슈 증빙 묶음

- Epic: [#200](https://github.com/100-hours-a-week/7-team-temporary-fe/issues/200)
- Task: [#203](https://github.com/100-hours-a-week/7-team-temporary-fe/issues/203)
- 증빙 문서:
  - [Proxy 관측/배포/롤백 운영 가이드](proxy-observability-rollout-guide)
  - [Proxy 후속 확장 범위 (API 목록)](proxy-api-expansion-scope)
  - [Proxy V2 대체 증빙 리포트](proxy-v2-evidence)
  - [Proxy 이슈 Close 매핑표](proxy-issue-close-mapping)

---

## 5. 트러블슈팅 모음

> Auth 기능 구현/운영 중 실제로 발생한 이슈와 대응 기록을 모아둔다.

- 쿠키 전달/재발급 이슈: [Proxy 쿠키 전달 트러블슈팅](proxy-cookie-forwarding-troubleshooting)
- refresh 성공 직후 후속 요청 401 레이스: [Auth refresh 200 직후 후속 요청 401 레이스 트러블슈팅](auth-refresh-200-followup-401-race-troubleshooting)
- task/chat JWT 검증 불일치 401: [Task/Chat 분리 환경 JWT 검증 불일치 트러블슈팅](auth-task-chat-jwt-validation-alignment)
- 새로고침 후 AT 휘발 원인 분석: [새로고침 시 Access Token이 사라지는 이유](why-access-token-disappears-on-refresh)
- 리다이렉트/재시도 제어 기준: [Auth 리다이렉트/재발급 제어 정책](auth-redirect-control-policy)

운영 원칙:

- 트러블슈팅 상세는 개별 문서에 작성하고, 허브에는 링크와 요약만 유지한다.
- 증상/원인/재현/조치가 분리된 문서만 여기에 추가한다.

---

## 6. 문서 운영 규칙

- 본 문서는 허브 역할만 수행하며 상세 구현은 개별 문서에서 관리한다.
- Auth 경계/프록시 규칙 변경 시 먼저 `WHY / RULE` 섹션 문서를 갱신한다.
- 인증 실패/복원 실패 사례는 트러블슈팅 문서로 분리하고 본 문서에서는 링크만 유지한다.

---

## 7. 문서 성격 요약

- 문서 유형: 도메인 허브
- 주요 목적: Auth 도메인 문서 탐색 경로 제공
- 포함하지 않는 내용:
  - 성능 수치
  - 구현 상세 코드
  - PR diff 설명
