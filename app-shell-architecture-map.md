# AppShell 구조도 및 마운트 정책 (현재 코드 기준)

관련 이슈: #282

## 1. 목적

- AppShell의 현재 계층 구조와 탭 마운트 정책을 한 문서에서 빠르게 확인한다.
- 비활성 탭 네트워크 선호출 이슈 이후 적용된 정책(언마운트 + enabled 가드 + 전역 정책 분리)을 명시한다.

## 2. AppShell 계층 구조

```mermaid
flowchart TD
  A["app/(protected)/home/page.tsx"] --> B["pages/app-shell/AppShellPage.tsx"]
  B --> C["widgets/tab-stack/TabRoot"]
  C --> D["AppShellContent"]
  D --> E["AppShellHeader"]
  D --> F["TabScope(home)"]
  D --> G["TabScope(retro)"]
  D --> H["TabScope(profile)"]
  D --> I["widgets/tab-stack/BottomNav"]

  F --> F1["pages/home/HomePage"]
  G --> G1["pages/retro/RetroPage"]
  H --> H1["pages/profile/ProfilePage"]

  B --> J["widgets/stack/StackPageRoot + StackPageScope"]
  B --> K["widgets/app-header/ReportSheet"]
```

## 3. 탭 마운트 정책

```mermaid
flowchart LR
  A["activeTab"] --> B{"TabScope(tab) isActive?"}
  B -- "true" --> C["children mount"]
  B -- "false && keepMounted=false" --> D["return null (unmount)"]
  B -- "false && keepMounted=true" --> E["hidden 상태로 유지"]
```

- 기본 정책: `keepMounted=false`
- 구현 위치: `src/widgets/tab-stack/ui/TabScope.tsx`
- 결과: 비활성 탭은 렌더 트리에서 제거되어 마운트 시점 훅이 실행되지 않음

## 4. 데이터 요청 가드 정책

```mermaid
flowchart TD
  A["AppShellContent activeTab"] --> B["HomePage enabled=(activeTab==='home')"]
  A --> C["RetroPage enabled=(activeTab==='retro')"]
  A --> D["ProfilePage enabled=(activeTab==='profile')"]

  B --> B1["useHomePlanner -> useHomePlannerQueries(enabled)"]
  C --> C1["useRetroSection(enabled) -> my/public query enabled"]
  D --> D1["useMyProfileQuery({ enabled })"]
```

- 구조적 방어선: 각 탭 페이지의 최상위에서 `enabled` 전달
- 훅 방어선: 실제 query 훅에서도 `enabled`로 요청 차단

## 5. 전역 정책 분리 (FCM)

```mermaid
flowchart LR
  A["app/providers.tsx"] --> B{"accessToken && Notification.permission==='granted'"}
  B -- "true" --> C["registerFcmToken()"]
  B -- "false" --> D["skip"]
  E["AppShell activeTab"] -. "independent" .-> A
```

- `fcm-tokens` 등록은 탭 마운트 정책과 분리된 전역 세션 정책이다.
- 구현 위치: `app/providers.tsx`

## 6. 런타임 흐름 (탭 전환 시)

```mermaid
sequenceDiagram
  participant U as User
  participant N as BottomNav
  participant T as TabContext(activeTab)
  participant S as TabScope
  participant P as Page(Home/Retro/Profile)
  participant Q as Query Hook

  U->>N: 탭 클릭
  N->>T: activeTab 변경
  T->>S: 현재 탭만 isActive=true
  S->>P: 활성 탭 children mount
  S-->>P: 비활성 탭 children unmount
  P->>Q: enabled=true인 쿼리만 실행
```

## 7. 요약

- AppShell은 현재 **비활성 탭 언마운트**가 기본이다.
- 데이터 요청은 **activeTab 기반 enabled 가드**로 이중 보호된다.
- `fcm-tokens`는 탭 정책과 독립된 **전역 정책**으로 유지된다.
