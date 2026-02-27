# AppShell 도메인 허브 문서

> 이 문서는 **AppShell 도메인 단일 진입점(Hub)** 이다.  
> 탭 전환, 공통 헤더, 스택 페이지 진입 동선과 관련된 문서를 한 곳에서 탐색할 수 있도록 구성한다.

---

## 1. 도메인 개요 (WHAT)

- AppShell 도메인은 앱의 루트 화면 레이아웃과 탭 전환 흐름을 담당한다.
- 포함 페이지/구성:
  - `AppShellPage`
  - `BottomNav`
  - `TabRoot` / `TabScope`
  - 공통 헤더(`AppHeader`)와 스택 진입(`Notification`, `Friend`)

관련 문서

- 도메인 개요 상세: (작성 예정)

---

## 2. 구조 기준 및 설계 원칙 (WHY / RULE)

- FSD 경계 규칙 (공통): [homeplanner-fsd-boundary](homeplanner-fsd-boundary)
- FSD Store 위치 정책: [fsd-store-placement-policy](fsd-store-placement-policy)
- 인증 경계 어댑터 규칙: [auth-boundary-adapter-guide](auth-boundary-adapter-guide)
- 로그인/리프레시 구조: [auth-login-refresh-structure](auth-login-refresh-structure)
- 프록시 구조: [proxy-structure](proxy-structure)

---

## 3. 현재 구조 상태 (Architecture Snapshot)

- AppShell 구조 스냅샷:
  - [AppShell 구조도 및 마운트 정책 (현재 코드 기준)](app-shell-architecture-map)
- 탭 마운트 정책 이슈/원인 분석:
  - [AppShell 비활성 탭 선요청 트러블슈팅](app-shell-inactive-tab-network-calls-troubleshooting)

---

## 4. 페이지별 기능 문서 (HOW)

### 4.1 AppShellPage

- 페이지 개요: (작성 예정)
- 기능/상태 규격: (작성 예정)
- 변경/운영 이슈:
  - [AppShell 구조도 및 마운트 정책 (현재 코드 기준)](app-shell-architecture-map)
  - [AppShell 비활성 탭 선요청 트러블슈팅](app-shell-inactive-tab-network-calls-troubleshooting)
  - [FriendList 무한 스크롤 재트리거 트러블슈팅](friend-list-infinite-scroll-retrigger-troubleshooting)

---

## 5. 문서 운영 규칙

- 본 문서는 허브 역할만 수행하며 상세 설명을 직접 작성하지 않는다.
- AppShell 변경 시 상세 설계/트러블슈팅 문서를 분리하고, 본 문서에는 링크만 유지한다.
- 탭 렌더링/마운트 정책 관련 이슈는 재발 방지 목적의 트러블슈팅 문서로 누적한다.

---

## 6. 문서 성격 요약

- 문서 유형: 도메인 허브
- 주요 목적: AppShell 도메인 문서 탐색 경로 제공
