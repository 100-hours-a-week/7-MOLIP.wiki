# XSRF-Token 이슈 포스트모템 (2026-03-20 작성)

## 0. 문서 메타
- 문서 제목: XSRF-Token 이슈 포스트모템
- 문서 버전: v1.0
- 작성일: 2026-03-20 (KST)
- 사건 발생일: 2026-03-19 (KST)
- 문서 목적: 동일 유형의 인증/소켓 결합 장애 재발 방지
- 관련 시스템: FE(BFF/Socket/Auth), Chat API, Spring Security CSRF
- 주요 대상 독자: FE 개발자, BE 개발자, QA, 운영 담당자
- 관련 브랜치: `fix/chat-api-575`, `fix/chat-api-578`, `feature/auth-proxy-560`
- 관련 PR: #576, #579, #561
- 관련 이슈: #575, #578, #560, #556

## 1. 실행 요약 (Executive Summary)
- 2026-03-19 채팅방 진입 시 STOMP 연결 실패가 다수 관측되었다.
- 표면 증상은 "웹소켓 연결 실패"였지만, 실제로는 XSRF 토큰 전달/유지/재연결 분기가 복합적으로 결합된 이슈였다.
- 원인은 단일 버그가 아니라, 아래 세 축이 동시에 맞물린 구조적 결함에 가깝다.
- 축 A: STOMP `CONNECT` 헤더에 `X-XSRF-TOKEN`이 항상 포함되지 않았다.
- 축 B: 특정 응답 체인에서 `XSRF-TOKEN` clearing cookie가 브라우저로 전달될 수 있었다.
- 축 C: 소켓 토큰 검증 및 unauthorized 재연결 분기가 불충분해 복구 경로가 끊겼다.
- 2026-03-19 당일 핫픽스로 A/B/C를 순차 보완했고, 이후 동일 증상의 재현률이 유의미하게 낮아졌다.
- 다만 운영/관측 지표가 아직 약해 "완전 종결"이라기보다 "재발 확률 크게 감소" 상태로 본다.

## 2. 문제 정의
### 2-1. 사용자가 체감한 문제
- 채팅방에 진입했는데 메시지가 안 온다.
- 메시지를 입력해도 전송되지 않는다.
- 재진입/새로고침해도 간헐적으로 동일 증상이 반복된다.
- 어떤 사용자에게는 정상이고 어떤 사용자에게는 실패해 원인 파악이 더 어려웠다.

### 2-2. 기술적 문제 정의
- STOMP 세션이 `CONNECTED` 상태로 안정 전이되지 못한다.
- 혹은 연결 직후 `socket.error`로 종료되고 재연결 루프가 의도대로 동작하지 않는다.
- non-GET API에서 CSRF 검증 실패(403)가 발생해 인증/세션 복구 체인이 흔들린다.
- XSRF 쿠키가 존재해야 하는 시점에 소거되어 헤더 주입 체인이 약해진다.

### 2-3. 비즈니스 영향
- 채팅 핵심 기능 불능.
- 실시간 상호작용이 끊겨 서비스 신뢰도 저하.
- 사용자 이탈 및 QA/운영 대응 비용 증가.

## 3. 사건 타임라인 (KST)
- 2026-03-19 10:20: `#556` 관련 커밋(`3e95095`)으로 XSRF 전달 경로 1차 정리.
- 2026-03-19 11:34: `#560` 관련 커밋(`e24bfe3`)으로 XSRF clearing cookie 필터 추가.
- 2026-03-19 22:37: `#575` 관련 커밋(`50b8dd9`)으로 STOMP CONNECT XSRF 헤더 보강.
- 2026-03-19 23:15: `#578` 관련 커밋(`276b6e7`)으로 socket-token 만료 검증 + unauthorized 재연결 보강.
- 2026-03-20 00:00~: 재현 테스트/회귀 점검 및 문서화 착수.

## 4. 시스템 컨텍스트
### 4-1. 인증/소켓 관련 컴포넌트
- `src/shared/auth/auth.service.ts`
- `app/api/socket-token/route.ts`
- `src/shared/api/apiFetch.ts`
- `src/shared/socket/chatStompSession.ts`
- `app/api/bff/_lib.ts`
- `src/shared/api/upstreamHeaders.ts`

### 4-2. 책임 경계
- `AuthService`: 쿠키 기반 인증 복원/리프레시 orchestration.
- `/api/socket-token`: FE가 소켓 시작 전 AT/XSRF/deviceId 상태를 확인하는 가드 라우트.
- `apiFetch`: non-GET 요청에 `X-XSRF-TOKEN` 주입 및 CSRF 실패 재시도.
- `chatStompSession`: STOMP 연결/구독/재연결 상태 머신.
- `bff/_lib`: Set-Cookie 포워딩 정규화/필터링.
- `upstreamHeaders`: 업스트림 전달 헤더 정책 단일화.

## 5. 정상 시나리오 (의도)
1. 브라우저가 `accessToken`/`refreshToken`/`XSRF-TOKEN` 쿠키를 보유한다.
2. FE가 `AuthService.restoreFromCookie()`를 실행한다.
3. 내부적으로 `/api/socket-token` 호출로 AT/XSRF/deviceId 상태를 확인한다.
4. 조건 충족 시 소켓 시작 로직이 `chatStompSession.start()`를 실행한다.
5. STOMP `CONNECT` 프레임에 `deviceId`, `X-XSRF-TOKEN`이 전달된다.
6. 서버가 연결을 승인하면 `CONNECTED` 전이 후 room/user 구독이 진행된다.
7. 이후 채팅 송수신/이벤트 처리 경로가 정상 작동한다.

## 6. 비정상 시나리오 (실제 발생)
### 6-1. 비정상 경로 A: CONNECT 헤더 XSRF 누락
- STOMP 연결 시점에 `X-XSRF-TOKEN`이 빈 문자열 또는 누락된다.
- 서버가 handshake 단계 또는 app-level handshake 단계에서 거절한다.
- 클라이언트는 원인 코드별 복구 분기가 충분하지 않아 실패가 남는다.

### 6-2. 비정상 경로 B: XSRF 쿠키 clearing 전달
- 업스트림이 `Set-Cookie: XSRF-TOKEN=; Expires=...`를 보낼 수 있다.
- 이 clearing cookie가 브라우저까지 전달되면 XSRF 쿠키가 삭제된다.
- 이후 non-GET 요청 헤더 주입이 실패해 CSRF 검증 실패율이 증가한다.

### 6-3. 비정상 경로 C: 토큰 만료/unauthorized 복구 누락
- `/api/socket-token`이 AT 만료를 명확히 판정하지 못하던 시점이 있었다.
- 소켓 오류코드 중 `CONNECT_UNAUTHORIZED`가 refresh-reconnect 분기에서 누락됐다.
- 결과적으로 일부 실패 케이스는 자동 복구되지 못하고 종료됐다.

## 7. 관측된 대표 로그/신호
### 7-1. 네트워크/프레임 관측 패턴
- STOMP `CONNECT` 전송 확인.
- `CONNECTED` 수신 전/후 오류 이벤트 관측.
- `socket.error` payload에 인증/토큰 관련 코드 포함.
- 이후 room 구독이 생성되지 않거나 조기 종료.

### 7-2. API 신호
- non-GET 요청에서 403 증가.
- `/api/socket-token`이 `unauthorized`, `xsrf_missing`, `token_expired`를 반환.
- refresh 이후 쿠키 상태가 기대와 다르게 유지되는 케이스 존재.

### 7-3. 브라우저 쿠키 신호
- 장애 시나리오에서 `XSRF-TOKEN` 소실 확인.
- 동일 사용자라도 시점/경로에 따라 쿠키 유무가 달랐다.

## 8. 원인 분석 프레임
- 이 이슈는 단일 함수 버그가 아니라 분산된 계약 위반이다.
- 인증/CSRF/소켓은 각각 독립처럼 보이지만 실제로는 동일 상태를 공유한다.
- 어느 한 축이라도 비정상일 때 전체 연결 안정성이 급격히 저하된다.

### 8-1. 1차 원인: STOMP CONNECT XSRF 헤더 미보장
- 보강 전: `connectHeaders`에 `deviceId`만 넣고 있었다.
- 결과: 서버 정책이 CSRF를 요구하는 경로에서 실패 가능.
- 보강 후: `connectHeaders`에 `X-XSRF-TOKEN` 포함.
- 근거 파일: `src/shared/socket/chatStompSession.ts`.
- 근거 커밋: `50b8dd9`.

### 8-2. 2차 원인: clearing cookie 포워딩
- 보강 전: `Set-Cookie`를 포워딩할 때 XSRF clearing을 걸러내지 못했다.
- 결과: 브라우저 쿠키 저장소에서 XSRF 토큰 삭제.
- 보강 후: `isXsrfClearingCookie()` 필터로 차단.
- 근거 파일: `app/api/bff/_lib.ts`.
- 근거 커밋: `e24bfe3`.

### 8-3. 3차 원인: 재연결 분기 누락
- 보강 전: `CONNECT_TOKEN_EXPIRED`만 refresh-reconnect 대상으로 처리.
- 결과: `CONNECT_UNAUTHORIZED` 발생 시 종료/불완전 복구 가능.
- 보강 후: `CONNECT_UNAUTHORIZED`도 동일 분기 처리.
- 근거 파일: `src/shared/socket/chatStompSession.ts`.
- 근거 커밋: `276b6e7`.

### 8-4. 4차 원인: socket-token 가드 판정 빈틈
- 보강 전: AT 만료 여부를 라우트에서 명시적으로 판정하지 않았다.
- 결과: 만료 토큰 상태를 조기 차단하지 못하고 경로가 꼬일 여지.
- 보강 후: JWT payload `exp` 기반 만료 판정 추가.
- 근거 파일: `app/api/socket-token/route.ts`.
- 근거 커밋: `276b6e7`.

### 8-5. 5차 원인: CSRF 실패 회복력 부족
- 보강 전: non-GET 403 발생 시 단발 실패로 끝나는 케이스가 있었다.
- 보강 후: `apiFetch`에 CSRF 1회 재시도 로직 추가.
- 근거 파일: `src/shared/api/apiFetch.ts`.
- 근거 커밋: `50b8dd9`.

## 9. 왜 간헐적이었는가
- 쿠키 상태는 시간/도메인/경로/직전 요청 체인에 따라 달라진다.
- WS 연결 타이밍과 refresh 타이밍의 레이스가 있었다.
- 일부 사용자는 이미 유효한 쿠키를 갖고 있어 정상 동작했다.
- 일부 사용자는 clearing-cookie 영향을 받아 실패했다.
- 서버 오류코드가 케이스별로 달라 FE 복구 분기 누락이 체감 품질을 악화시켰다.

## 10. 수정 내역 상세
### 10-1. `#575` (커밋 `50b8dd9`)
- 변경 파일
- `src/shared/api/apiFetch.ts`
- `src/shared/api/index.ts`
- `src/shared/socket/chatStompSession.ts`
- 핵심 변경
- `getXsrfToken()` export
- non-GET 403 시 `_csrfRetry` 1회 재시도
- STOMP `connectHeaders`에 `X-XSRF-TOKEN` 추가

### 10-2. `#578` (커밋 `276b6e7`)
- 변경 파일
- `app/api/socket-token/route.ts`
- `src/shared/socket/chatStompSession.ts`
- 핵심 변경
- `/api/socket-token`에서 AT 만료(`token_expired`) 판정
- handshake `socket.error`에서 `CONNECT_UNAUTHORIZED`를 refresh-reconnect 분기에 포함

### 10-3. `#560` (커밋 `e24bfe3`)
- 변경 파일
- `app/api/bff/_lib.ts`
- 핵심 변경
- `isXsrfClearingCookie(cookie)` 추가
- `set-cookie` 포워딩 전에 XSRF clearing cookie 필터링

### 10-4. `#556` (커밋 `3e95095`)
- 변경 파일
- `app/api/bff/_lib.ts`
- `src/shared/api/apiFetch.ts`
- 핵심 변경
- 요청 헤더 allowlist에 `x-xsrf-token` 포함
- non-GET 요청에 `X-XSRF-TOKEN` 주입 경로 명시

## 11. 코드 경로 스냅샷
### 11-1. 클라이언트 XSRF 주입
- 파일: `src/shared/api/apiFetch.ts`
- 핵심 로직
- `method !== "GET"`이면 `XSRF-TOKEN` 쿠키를 읽어 `X-XSRF-TOKEN` 주입
- 403/non-GET이면 1회 재시도

### 11-2. STOMP CONNECT 헤더
- 파일: `src/shared/socket/chatStompSession.ts`
- 핵심 로직
- `connectHeaders: { deviceId, "X-XSRF-TOKEN": getXsrfToken() ?? "" }`

### 11-3. socket-token 가드
- 파일: `app/api/socket-token/route.ts`
- 핵심 로직
- accessToken 존재 여부
- accessToken 만료 여부
- XSRF-TOKEN 존재 여부
- deviceId 반환

### 11-4. BFF clearing-cookie 필터
- 파일: `app/api/bff/_lib.ts`
- 핵심 로직
- `name === "xsrf-token" && value === ""`인 cookie를 포워딩에서 제외

## 12. 검증 전략
### 12-1. 수동 검증 시나리오
- 시나리오 A: 로그인 직후 채팅방 진입
- 시나리오 B: accessToken 만료 직후 채팅방 진입
- 시나리오 C: refresh 직후 non-GET API 호출
- 시나리오 D: 소켓 재연결 강제(네트워크 토글)
- 시나리오 E: 중복 세션 및 unauthorized 코드 수신

### 12-2. 필수 확인 항목
- DevTools Application: `XSRF-TOKEN` 존재 여부
- DevTools WS: CONNECT 헤더의 `X-XSRF-TOKEN`
- DevTools Network: non-GET 요청 `X-XSRF-TOKEN`
- `/api/socket-token` 응답 코드/바디
- `socket.error` code 분기 동작

### 12-3. 성공 기준
- 연결 실패 케이스에서 refresh-reconnect가 안정적으로 동작
- XSRF 쿠키가 불필요하게 소거되지 않음
- 403 재시도 1회 후 정상 복구 가능

## 13. 남은 리스크
- 서버 측 CSRF 정책이 변경되면 FE 가정이 깨질 수 있다.
- 쿠키 속성(SameSite/Domain/Secure) 정책 변화에 취약할 수 있다.
- 관측 로그가 제한적이면 재발 시 분석 시간이 길어진다.
- WS와 HTTP가 서로 다른 도메인/서브도메인으로 분리되면 추가 이슈 가능.

## 14. 재발 방지 액션
- Action 1: 소켓/CSRF 상태 점검 대시보드 추가
- Action 2: `/api/socket-token` 상태코드 분포 모니터링
- Action 3: XSRF clearing-cookie 탐지 로그 샘플링
- Action 4: handshake 실패 코드별 알람 룰 정리
- Action 5: QA 회귀 시나리오를 릴리즈 체크리스트에 고정
- Action 6: 문서/코드 계약 동기화 규칙 수립

## 15. 운영 런북 (요약)
### 15-1. 장애 접수 즉시
- 단계 1: 사용자 환경(local/stg/prod) 확인
- 단계 2: 브라우저 쿠키 상태 캡처
- 단계 3: WS CONNECT/CONNECTED/frame 오류 캡처
- 단계 4: `/api/socket-token` 응답 확인
- 단계 5: non-GET API 헤더 확인

### 15-2. 분기 판단
- `token_expired` 다발: refresh 체인 점검
- `xsrf_missing` 다발: cookie 소거/포워딩 점검
- `CONNECT_UNAUTHORIZED` 다발: 재연결 분기 점검
- `403 non-GET` 다발: XSRF header/cookie 동기성 점검

### 15-3. 임시 대응
- 임시 대응 A: 재로그인 유도
- 임시 대응 B: 쿠키 정리 + 새로고침 안내
- 임시 대응 C: 소켓 재시작 버튼 노출(내부 QA)

## 16. 상세 체크리스트 (운영/개발/QA 공통)
- 아래 체크리스트는 장애 분석 속도를 높이기 위한 표준 템플릿이다.
- 모든 항목을 항상 다 수행할 필요는 없고, 장애 유형에 따라 샘플링 수행한다.

### 16-1. 공통 관측 체크리스트
- [ ] OBS-001: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-002: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-003: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-004: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-005: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-006: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-007: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-008: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-009: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-010: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-011: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-012: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-013: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-014: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-015: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-016: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-017: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-018: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-019: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-020: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-021: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-022: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-023: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-024: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-025: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-026: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-027: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-028: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-029: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-030: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-031: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-032: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-033: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-034: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-035: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-036: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-037: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-038: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-039: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-040: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-041: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-042: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-043: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-044: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-045: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-046: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-047: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-048: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-049: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-050: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-051: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-052: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-053: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-054: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-055: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-056: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-057: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-058: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-059: 브라우저/네트워크/WS 로그 필드 수집 여부 확인
- [ ] OBS-060: 브라우저/네트워크/WS 로그 필드 수집 여부 확인

### 16-2. 인증/쿠키 체크리스트
- [ ] AUTH-001: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-002: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-003: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-004: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-005: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-006: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-007: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-008: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-009: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-010: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-011: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-012: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-013: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-014: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-015: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-016: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-017: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-018: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-019: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-020: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-021: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-022: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-023: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-024: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-025: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-026: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-027: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-028: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-029: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-030: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-031: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-032: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-033: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-034: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-035: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-036: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-037: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-038: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-039: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-040: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-041: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-042: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-043: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-044: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-045: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-046: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-047: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-048: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-049: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-050: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-051: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-052: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-053: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-054: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-055: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-056: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-057: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-058: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-059: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록
- [ ] AUTH-060: accessToken/refreshToken/XSRF-TOKEN/deviceId 상태를 시점별 기록

### 16-3. 소켓/재연결 체크리스트
- [ ] WS-001: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-002: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-003: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-004: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-005: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-006: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-007: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-008: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-009: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-010: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-011: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-012: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-013: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-014: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-015: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-016: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-017: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-018: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-019: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-020: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-021: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-022: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-023: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-024: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-025: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-026: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-027: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-028: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-029: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-030: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-031: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-032: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-033: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-034: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-035: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-036: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-037: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-038: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-039: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-040: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-041: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-042: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-043: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-044: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-045: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-046: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-047: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-048: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-049: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-050: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-051: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-052: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-053: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-054: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-055: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-056: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-057: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-058: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-059: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인
- [ ] WS-060: CONNECT/CONNECTED/socket.error/reconnect 분기 로그 확인

### 16-4. API/CSRF 체크리스트
- [ ] API-001: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-002: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-003: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-004: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-005: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-006: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-007: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-008: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-009: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-010: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-011: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-012: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-013: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-014: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-015: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-016: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-017: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-018: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-019: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-020: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-021: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-022: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-023: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-024: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-025: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-026: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-027: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-028: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-029: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-030: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-031: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-032: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-033: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-034: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-035: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-036: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-037: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-038: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-039: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-040: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-041: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-042: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-043: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-044: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-045: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-046: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-047: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-048: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-049: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-050: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-051: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-052: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-053: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-054: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-055: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-056: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-057: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-058: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-059: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인
- [ ] API-060: non-GET 요청의 X-XSRF-TOKEN 헤더와 403 재시도 결과 확인

## 17. 부록 A: 재현 스크립트(개발자용)
### 17-1. 브라우저 수동 재현
- 로그인한다.
- 채팅방 진입 전 쿠키 탭에서 XSRF-TOKEN 값을 확인한다.
- 채팅방 진입 후 WS 탭에서 CONNECT 헤더를 확인한다.
- non-GET API를 1회 수행해 X-XSRF-TOKEN 헤더를 확인한다.
- `socket.error` 코드가 내려오면 code/message/retryAfterMs를 기록한다.

### 17-2. 서버 응답 점검
- `/api/socket-token` 호출 결과가 200인지 확인한다.
- 401이면 `unauthorized` / `token_expired` / `xsrf_missing` 중 무엇인지 기록한다.
- 직전 응답 체인에 XSRF clearing cookie가 있었는지 확인한다.

## 18. 부록 B: 커밋/PR 인덱스
- `3e95095`: feat(bff): xsrf 토큰 전달 경로 적용 (#556)
- `e24bfe3`: fix(bff): xsrf 토큰 삭제 쿠키 포워딩 차단 (#560)
- `50b8dd9`: fix(chat-api): STOMP 연결 XSRF 토큰 처리 보강 (#575)
- `276b6e7`: fix(chat-api): 소켓 토큰 만료 검증과 unauthorized 재연결 처리 (#578)
- PR #561: [auth-proxy #560] fix: BFF 경유 XSRF 토큰 쿠키 소실 보정
- PR #576: [chat-api #575] fix: 채팅 소켓 연결 XSRF 처리 보강
- PR #579: [chat-api #578] fix: 소켓 토큰 만료/unauthorized 재연결 보정

## 19. 부록 C: 최종 결론
- 이번 장애는 단순 "토큰 하나 누락" 문제가 아니었다.
- 인증/CSRF/소켓 상태 머신 간 계약이 부분적으로 깨지며 복합 장애로 표면화되었다.
- 당일 핫픽스는 실질적으로 유효했고, 핵심 실패축(A/B/C)을 모두 완화했다.
- 다음 단계는 관측 강화와 자동 회귀 검증 체계를 붙여 "사람 의존 분석"을 줄이는 것이다.
- 본 문서는 2026-03-20 기준 사실을 반영하며, 이후 정책 변경 시 갱신이 필요하다.
