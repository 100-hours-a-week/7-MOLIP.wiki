# Auth refresh 200 직후 후속 요청 401 레이스 트러블슈팅

## 문서 목적

`PUT /api/task/token`이 200으로 성공했는데도 직후 보호 API가 401로 실패하는 현상을
재현/원인/대응 관점으로 정리한다.

## TL;DR

- refresh 요청은 200으로 성공하고 `Set-Cookie`도 내려온다.
- 그런데 거의 동시에 시작된 보호 API 요청이 이전 인증 상태로 처리되어 401이 날 수 있다.
- single-flight는 refresh 요청끼리만 직렬화하므로, 보호 API 요청 타이밍 문제까지 막지는 못한다.
- 결과적으로 "refresh 성공 -> stale 401 도착 -> 재시도/clearAuth" 순서가 꼬이면 세션이 흔들린다.

## 레이스(race) 정의

레이스란 여러 비동기 작업이 거의 동시에 실행될 때,
완료 순서가 매번 달라져 최종 결과도 달라지는 현상이다.

이 이슈에서 레이스는 아래를 뜻한다.

- refresh는 성공(200)했지만
- 그 전에 이미 출발한 보호 API가 뒤늦게 401로 도착하고
- 그 401 처리 로직이 다시 refresh/clearAuth를 트리거해서 인증 상태를 깨뜨리는 상황

## 관측 사실 (2026-02-21)

- `PUT /api/task/token` 응답: 200, `Set-Cookie(refreshToken=...)` 확인
- 직후 `GET /api/task/day-plan/schedule?...`: 401
- 동일 시점에 `users`, `schedule` 등 보호 API에서 연쇄 401 관측

## 타임라인 (재현 시나리오)

1. 앱 초기 진입에서 bootstrap refresh 시작 (`AuthService.refresh`)
2. 거의 동시에 보호 API 쿼리(`schedule`, `users`)도 실행
3. refresh는 200으로 성공하고 AT/쿠키 갱신
4. 먼저 출발했던 보호 API가 이전 인증 상태 기준으로 401 반환
5. 401 처리에서 추가 refresh 또는 `clearAuth`가 실행
6. 최종적으로 사용자 입장에서는 "성공 직후 세션 끊김"으로 보임

## 왜 single-flight인데도 발생하는가

1. single-flight의 보호 범위는 `refresh` 호출 자체다.
2. 이미 실행된 보호 API 요청은 single-flight 대상이 아니다.
3. 따라서 `bootstrap refresh`와 "초기 보호 쿼리 실행"이 겹치면 stale 401이 남을 수 있다.

## 점검 포인트

- `AuthService.refresh()` 완료 전에 보호 쿼리가 실행되는지
- `refreshAndRetry`에서 stale 401을 즉시 `clearAuth`로 처리하는 조건이 과한지
- bootstrap 중 쿼리 게이트(`enabled`, suspense 경계, 초기 렌더 흐름)가 필요한지
- `/api/task/token`의 `Set-Cookie`가 다음 왕복에서 실제 반영되는지 (Network + Application 쿠키 탭 동시 확인)

## 개선 방향

1. bootstrap 인증 확인 중에는 핵심 보호 쿼리 실행을 지연한다.
2. refresh 성공 직후 도착한 stale 401에 대해 즉시 로그아웃하지 않도록 분기한다.
3. `schedule`, `users` 경로를 중심으로 cold-start 회귀 테스트를 추가한다.

## 관련 이슈

- [#269](https://github.com/100-hours-a-week/7-team-temporary-fe/issues/269)
- [#246](https://github.com/100-hours-a-week/7-team-temporary-fe/issues/246)
- [#228](https://github.com/100-hours-a-week/7-team-temporary-fe/issues/228)
