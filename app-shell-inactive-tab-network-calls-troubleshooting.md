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

## 5. 결론 및 설계 결정

- 결론: 문제의 본질은 **코드 로딩 방식**이 아니라 **마운트 정책**이다.
- 설계 결정:
  1. 탭 페이지는 “숨김”이 아니라 “비활성 시 언마운트”를 기본 정책으로 한다.
  2. 쿼리 훅은 구조적 방어선으로 `enabled`를 활성 탭 기준으로 한 번 더 제한한다.
  3. `fcm-tokens`는 전역 정책이므로 탭 이슈와 분리해 관리한다.
  4. `lazy/dynamic`은 번들 최적화 수단으로 병행 가능하지만, 본 이슈의 1차 해결책으로 사용하지 않는다.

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
