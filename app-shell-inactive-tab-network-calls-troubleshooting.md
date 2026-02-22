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
