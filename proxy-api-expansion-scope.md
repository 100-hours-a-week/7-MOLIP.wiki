# Proxy 후속 확장 범위 (API 목록)

---

Domain: Auth
Page: Proxy
Category: 아키텍처 및 규칙 / 확장 계획
Related Issues:

- #200
- #199
  Related PRs:
- (작성 예정)

---

## 1. 목적

- Proxy 1차 적용(인증 중심) 이후, 후속으로 프록시 안정화/확장할 API 범위를 명확히 제시한다.
- 이 문서는 `#200` 완료 기준의 "후속 확장 범위(API 목록)" 증빙 문서다.

## 2. 현재 1차 적용 상태

- 기준 경로: `NEXT_PUBLIC_API_BASE_URL=/api/bff`
- 1차 검증 완료 범위:
  - 로그인/토큰 재발급 (`/token`)
  - 인증 가드/세션 복원 흐름
- 관련 근거:
  - [auth-login-refresh-structure](auth-login-refresh-structure)
  - [auth-redirect-control-policy](auth-redirect-control-policy)

## 3. 후속 확장 대상 API 목록

| 우선순위 | 도메인        | API 그룹           | 대표 경로                                                      | 목표                                  |
| -------- | ------------- | ------------------ | -------------------------------------------------------------- | ------------------------------------- |
| P1       | User          | 사용자 정보/프로필 | `/users`, `/users/image`, `/users/nickname`, `/users/password` | 사용자 계정 플로우 안정화             |
| P1       | Terms         | 약관 조회/동의     | `/terms`, `/terms-sign`, `/terms-sign/{id}`                    | 회원가입/온보딩 경로 정합성 확보      |
| P1       | Notifications | 알림               | `/notifications`, `/fcm-tokens`                                | 로그인 이후 핵심 사용자 플로우 안정화 |
| P2       | Planner       | Day Plan           | `/day-plan/**`                                                 | 대용량 호출 구간의 프록시 성능 확인   |
| P2       | Planner       | Schedule           | `/schedule/**`                                                 | 수정/이동/자식 일정 흐름 회귀 방지    |
| P3       | Issue         | 이슈 등록          | `/issue`                                                       | 운영성 기능 전환 마무리               |
| P3       | Images        | 이미지 처리        | `/images`, `/images/{imageKey}`                                | presigned URL/조회 경로 점검          |

## 4. 웨이브별 전환 계획

### Wave 1 (P1)

- 범위: User + Terms + Notifications
- 완료 조건:
  - 각 그룹별 대표 API 1회 이상 수동 스모크 성공
  - 401/403/500 에러 처리 경로 문서화

### Wave 2 (P2)

- 범위: Day Plan + Schedule
- 완료 조건:
  - 읽기/쓰기/수정 시나리오 회귀 확인
  - p95 지연 및 실패율 1차 관찰 기록

### Wave 3 (P3)

- 범위: Issue + Images
- 완료 조건:
  - 이미지/업로드 관련 헤더 전달 확인
  - 운영 문서에 장애 대응 포인트 추가

## 5. 각 웨이브 공통 DoD

- 엔드포인트 호출 경로가 `/api/bff/**` 기준으로 동작
- 주요 실패 케이스(401, 403, 5xx) 재현/대응 근거를 문서에 기록
- 배포 후 모니터링 결과를 최소 1회 남김

## 6. 리스크 및 선행 조건

- 백엔드 쿠키 정책 변경 시 인증 경로 동작 재검증 필요
- 업스트림 지연이 큰 구간(Planner)은 지연 기준선 수동 계측 필요
- 자동화 테스트 제외 정책 유지 시, 수동 검증 기록의 누락 리스크 존재

## 7. 관련 문서

- [proxy-observability-rollout-guide](proxy-observability-rollout-guide)
- [proxy-v2-evidence](proxy-v2-evidence)
- [proxy-issue-close-mapping](proxy-issue-close-mapping)
