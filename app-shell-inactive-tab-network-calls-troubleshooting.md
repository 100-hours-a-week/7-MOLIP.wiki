# AppShell 비활성 탭 선요청 트러블슈팅

관련 이슈: #282

## 1. 문제 정의

현재 앱 쉘에서 하단 탭(`home`, `retro`, `profile`)이 전환형 UI처럼 보이지만, 실제로는 비활성 탭이 **언마운트되지 않고 `hidden`만 적용된 채 마운트 유지**되고 있다.  
이로 인해 사용자가 해당 탭으로 진입하지 않았는데도 각 탭의 초기 데이터 훅이 실행되어 네트워크 요청이 선행 발생한다.

- 관련 코드:  
`src/pages/app-shell/AppShellPage.tsx:81`  
`src/pages/app-shell/AppShellPage.tsx:87`  
`src/pages/app-shell/AppShellPage.tsx:93`  
`src/widgets/tab-stack/ui/TabScope.tsx:22`

관측된 증상은 다음과 같다.

- 활성 탭이 아닌데도 홈/회고/프로필 데이터 요청이 동시에 발생
- 실제 로그 예시:  
`GET /api/task/users`  
`GET /api/task/schedule`  
`GET /api/task/fcm-tokens`  
`GET /api/chat/reflections/me?page=1&size=10` (실패 시 재시도로 반복 관측)

요청 발생 지점은 다음과 같이 확인된다.

- 프로필 탭 미진입 상태에서도 `useMyProfileQuery()` 실행  
`src/pages/profile/ProfilePage.tsx:18`
- 홈 탭 쿼리(`schedule`, `day-plan/schedule`)가 마운트 즉시 실행  
`src/features/home/model/useHomePlannerQueries.ts:42`  
`src/features/home/model/useHomePlannerQueries.ts:53`
- 회고 탭의 내 회고 조회(`/reflections/me`)가 기본 섹션 기준으로 즉시 실행  
`src/features/retro/model/useRetroSection.ts:31`

기대 동작과 실제 동작의 차이는 아래와 같다.

- 기대:  
현재 활성 탭 페이지에서만 초기 API 요청이 발생해야 함
- 실제:  
비활성 탭도 마운트되어 요청이 함께 발생함

이 문제는 단순한 “요청 수 증가”를 넘어 다음 리스크를 만든다.

- 불필요한 API 부하 및 초기 렌더 구간 네트워크 혼잡
- 실패 API의 자동 재시도로 인한 오류 로그 노이즈 확대
- 탭 진입 시점 기준 데이터 페칭 정책 예측 불가
- 사용자 체감 성능 저하(필요 없는 요청과 상태 업데이트 동시 발생)

즉, 본 이슈의 핵심 문제는  
**“탭 비활성 상태를 UI 숨김으로만 처리하여, 마운트 기반 데이터 훅이 탭 진입 여부와 무관하게 실행되는 구조적 불일치”**이다.

## 2. 우려 지점 / 가설

- [검증된 사실] `AppShellPage`는 3개 탭 페이지를 모두 렌더링하고, `TabScope`는 비활성 탭을 `hidden` 처리만 한다.
- [검증된 사실] 각 탭 페이지의 데이터 훅은 마운트 시점에 실행되어 비활성 탭에서도 API 요청이 발생한다.
- [검증된 사실] `FCM 토큰 등록` 요청은 탭 컴포넌트가 아니라 전역 `Providers` effect에서 실행된다.
- [가설 1] `/api/chat/reflections/me` 반복 호출은 500 응답 후 React Query 재시도 정책으로 증폭된다.
- [가설 2] 코드 분할(`lazy`)만 적용하면 요청 선실행 문제가 해결될 수 있다고 오해하기 쉽다.

## 3. 런타임 분석

1. 앱 진입 시 `AppShellPage`가 `HomePage`, `RetroPage`, `ProfilePage`를 모두 렌더한다.  
`src/pages/app-shell/AppShellPage.tsx:81`  
`src/pages/app-shell/AppShellPage.tsx:87`  
`src/pages/app-shell/AppShellPage.tsx:93`
2. `TabScope`는 `isActive ? "block" : "hidden"`만 적용하고 children 언마운트를 하지 않는다.  
`src/widgets/tab-stack/ui/TabScope.tsx:22`
3. 결과적으로 탭 전환 전에도 각 페이지 훅이 마운트되어 API 요청이 실행된다.
4. Profile: `useMyProfileQuery()`가 즉시 실행되어 `/api/task/users`를 요청한다.  
`src/pages/profile/ProfilePage.tsx:18`
5. Home: `useHomePlannerQueries()` 내부에서 `schedule`, `day-plan/schedule` 계열 조회가 실행된다.  
`src/features/home/model/useHomePlannerQueries.ts:42`  
`src/features/home/model/useHomePlannerQueries.ts:53`
6. Retro: 기본 섹션이 MY_PAGE이며 `useMyRetrosQuery(enabled: isMyPage)`가 true로 시작되어 `/api/chat/reflections/me`를 요청한다.  
`src/features/retro/model/useRetroSection.ts:29`  
`src/features/retro/model/useRetroSection.ts:31`
7. 별도로 `fcm-tokens`는 전역 `Providers`에서 `accessToken + Notification.permission=granted` 조건 충족 시 자동 등록된다.  
`app/providers.tsx:85`  
`app/providers.tsx:96`

## 4. 기술적 근거

- 탭 렌더 정책 근거:
  - `AppShellPage`에서 탭별 페이지를 동시 렌더하는 구조다.  
    `src/pages/app-shell/AppShellPage.tsx:81-98`
  - `TabScope`는 display 제어만 수행한다.  
    `src/widgets/tab-stack/ui/TabScope.tsx:21-26`
- 데이터 훅 호출 근거:
  - Profile API 호출 시작점: `useMyProfileQuery()`  
    `src/pages/profile/ProfilePage.tsx:18`
  - Home API 호출 시작점: `useHomePlannerQueries()`  
    `src/features/home/model/useHomePlannerQueries.ts:42-53`
  - Retro API 호출 시작점: `useMyRetrosQuery()`  
    `src/features/retro/model/useRetroSection.ts:31-35`
- 전역 사이드이펙트 근거:
  - `fcm-tokens` 호출은 탭 활성 여부와 무관하게 Providers effect에서 실행된다.  
    `app/providers.tsx:85-107`
- 재시도 관련 근거:
  - QueryClient 기본 옵션에 `retry` 명시가 없고, 500 에러 구간에서 동일 요청이 반복 관측된다.  
    `app/providers.tsx:22-27`

## 5. 결론 및 설계 결정 (개선 방안 상세)

- 결론: 문제의 본질은 **코드 로딩 방식**이 아니라 **마운트 정책**이다.
- 개선 방향: “탭 렌더 정책”과 “쿼리 실행 정책”을 동시에 고쳐 단일 실패 지점을 없앤다.

### 5.1 개선 1: TabScope 기본 정책을 언마운트로 전환

- 적용 목적:
  - 비활성 탭 컴포넌트가 렌더 트리에 남아 마운트 훅이 실행되는 문제를 구조적으로 차단한다.
- 적용 전:
  - `isActive ? "block" : "hidden"`로 표시만 제어했고, children은 계속 마운트 상태였다.
- 적용 후:
  - `keepMounted=false`를 기본값으로 두고, 비활성 탭은 `return null`로 언마운트한다.
  - 필요 시에만 `keepMounted=true`로 이전 동작을 선택할 수 있게 했다.
- 반영 코드:
  - `src/widgets/tab-stack/ui/TabScope.tsx:10`
  - `src/widgets/tab-stack/ui/TabScope.tsx:17`
  - `src/widgets/tab-stack/ui/TabScope.tsx:21`

### 5.2 개선 2: AppShell에서 activeTab 기반 enabled 전달

- 적용 목적:
  - 탭 마운트 정책 변경과 별개로, 데이터 요청도 탭 활성 여부를 명시적으로 따르도록 만든다.
- 적용 방식:
  - `AppShellContent`에서 `activeTab`을 읽어 각 페이지에 `enabled`를 내려준다.
  - `HomePage enabled={activeTab === "home"}`
  - `RetroPage enabled={activeTab === "retro"}`
  - `ProfilePage enabled={activeTab === "profile"}`
- 반영 코드:
  - `src/pages/app-shell/AppShellPage.tsx:69`
  - `src/pages/app-shell/AppShellPage.tsx:80`
  - `src/pages/app-shell/AppShellPage.tsx:86`
  - `src/pages/app-shell/AppShellPage.tsx:92`

### 5.3 개선 3: Home 조회 파이프라인 enabled 전파

- 적용 목적:
  - Home 도메인 내부의 다중 쿼리(`schedule`, `period`, `current`)를 한 번에 제어한다.
- 적용 방식:
  1. `HomePage`가 `enabled`를 `HomePlanner`로 전달
  2. `HomePlanner`가 `useHomePlanner({ enabled })` 호출
  3. `useHomePlannerQueries`가 하위 3개 쿼리에 `enabled`를 전달
  4. 무한 스크롤 트리거도 `enabled`로 비활성 탭에서 동작하지 않도록 제한
- 반영 코드:
  - `src/pages/home/HomePage.tsx:8`
  - `src/widgets/home-planner/ui/HomePlanner.tsx:12`
  - `src/features/home/model/useHomePlanner.ts:43`
  - `src/features/home/model/useHomePlanner.ts:139`
  - `src/features/home/model/useHomePlannerQueries.ts:7`
  - `src/features/home/model/useHomePlannerQueries.ts:44`
  - `src/features/home/model/useHomePlannerQueries.ts:57`

### 5.4 개선 4: Retro 조회 파이프라인 enabled 전파

- 적용 목적:
  - 회고 탭의 기본 MY_PAGE 조회가 비활성 탭에서 실행되는 것을 차단한다.
- 적용 방식:
  1. `RetroPage` -> `RetroFeed`로 `enabled` 전달
  2. `useRetroSection(RETRO_SECTION.MY_PAGE, { enabled })`로 훅 옵션 전달
  3. 훅 내부에서 `my/public` 쿼리 각각 `enabled && 섹션조건`으로 실행 제한
  4. `loadMore`도 `enabled`일 때만 동작하도록 가드 추가
- 반영 코드:
  - `src/pages/retro/RetroPage.tsx:3`
  - `src/widgets/retro-feed/ui/RetroFeed.tsx:8`
  - `src/widgets/retro-feed/ui/RetroFeed.tsx:24`
  - `src/features/retro/model/useRetroSection.ts:17`
  - `src/features/retro/model/useRetroSection.ts:28`
  - `src/features/retro/model/useRetroSection.ts:41`
  - `src/features/retro/model/useRetroSection.ts:48`
  - `src/features/retro/model/useRetroSection.ts:77`

### 5.5 개선 5: Profile 조회 훅 enabled 가드 추가

- 적용 목적:
  - 프로필 탭 비활성 상태에서 `useMyProfileQuery()` 선호출을 막는다.
- 적용 방식:
  - `ProfilePage` props에 `enabled`를 추가하고 `useMyProfileQuery({ enabled })`로 변경
- 반영 코드:
  - `src/pages/profile/ProfilePage.tsx:16`
  - `src/pages/profile/ProfilePage.tsx:20`
  - `src/pages/profile/ProfilePage.tsx:22`

### 5.6 개선 6: FCM 토큰 등록은 전역 정책으로 유지

- 적용 목적:
  - 탭 정책 이슈와 전역 세션 정책을 분리해 책임 경계를 명확히 유지한다.
- 적용 방식:
  - `Providers`의 FCM auto-register effect는 유지하고, 탭 정책과 무관함을 코드 주석으로 명시했다.
- 반영 코드:
  - `app/providers.tsx:90`

### 5.7 적용 후 기대 동작

- 앱 진입 직후:
  - 활성 탭의 쿼리만 실행
  - 비활성 탭 쿼리는 마운트/enabled 이중 가드로 차단
- 탭 전환 시:
  - 이전 탭은 언마운트
  - 새 활성 탭만 마운트 및 쿼리 실행
- 전역 정책:
  - `fcm-tokens`는 accessToken/권한 조건 만족 시 전역에서만 실행

## 6. 리스크 및 고려사항

- 리스크 1: 비활성 탭 언마운트 시 탭 내부 UI 로컬 상태(스크롤 위치, 임시 입력값)가 초기화될 수 있다.
- 리스크 2: 탭 재진입 시 매번 마운트되어 첫 진입 지연이 체감될 수 있다.
- 리스크 3: 구조 변경 없이 `enabled`만 적용하면 향후 신규 훅에서 동일 문제가 재발할 수 있다.
- 완화 전략:
  - 유지해야 하는 상태는 페이지 로컬 state가 아닌 store/query cache로 승격한다.
  - 탭 재진입 성능은 캐시 `staleTime`/`gcTime`과 사전 fetch 정책으로 보완한다.
  - 최종적으로는 `언마운트 + enabled 가드`를 함께 적용해 구조와 호출을 이중으로 보호한다.

## 7. 최종 요약

본 이슈는 탭 전환 UI의 표시 상태와 실제 컴포넌트 생명주기가 불일치하면서 발생했다. 현재 구조는 비활성 탭도 마운트되어 초기 데이터 훅이 실행되므로, 사용자가 진입하지 않은 탭의 API까지 동시에 호출된다. 해결의 중심은 lazy 도입이 아니라 탭 마운트 정책 정렬(비활성 탭 언마운트)이며, 재발 방지를 위해 쿼리 `enabled` 가드를 병행하는 것이 합리적이다.
