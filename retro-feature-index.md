# Retro 도메인 허브 문서

> 이 문서는 **Retro 도메인 단일 진입점(Hub)** 이다.  
> Retro 관련 기능, 구조 기준, 페이지별 문서를 한 곳에서 탐색할 수 있도록 구성한다.

---

## 1. 도메인 개요 (WHAT)

- Retro 도메인은 회고 작성/조회/정리 흐름을 담당한다.
- 포함 페이지:
  - RetroPage

관련 문서

- 도메인 개요 상세: (작성 예정)

---

## 2. 구조 기준 및 설계 원칙 (WHY / RULE)

- FSD 경계 규칙 (공통): [homeplanner-fsd-boundary](homeplanner-fsd-boundary)
- FSD Store 위치 정책: [fsd-store-placement-policy](fsd-store-placement-policy)
- 인증 경계 어댑터 규칙: [auth-boundary-adapter-guide](auth-boundary-adapter-guide)
- 로그인/리프레시 구조: [auth-login-refresh-structure](auth-login-refresh-structure)
- 프록시 구조: [proxy-structure](proxy-structure)
- 의존성/레이어 구조 맵: [retro-architecture-map](retro-architecture-map)
- Public 페이지 ISR+무한스크롤 트러블슈팅: [retro-public-isr-csr-infinite-scroll-design](retro-public-isr-csr-infinite-scroll-design)
- 도메인 타입 및 계약 정의: (작성 예정)

---

## 3. 현재 구조 상태 (Architecture Snapshot)

- Retro 전체 구조 맵: [retro-architecture-map](retro-architecture-map)
- 레이어 배치 근거:
  - [RetroSectionTabs widget 배치 근거](retro-section-tabs-widget-placement)
- 도메인 타입/계약 정의: (작성 예정)
- 페이지별 구조 스냅샷:
  - Retro 구조 스냅샷: [retro-architecture-map](retro-architecture-map)
  - Public 페이지 하이브리드 트러블슈팅: [retro-public-isr-csr-infinite-scroll-design](retro-public-isr-csr-infinite-scroll-design)

---

## 4. 페이지별 기능 문서 (HOW)

### 4.1 RetroPage

- 페이지 개요: (작성 예정)
- 기능/상태 규격: (작성 예정)
- 변경 이력 문서: (작성 예정)
- 트러블슈팅:
  - [좋아요/공개 토글 후 S3 이미지 재조회 트러블슈팅](retro-like-visibility-image-refetch-troubleshooting)
  - [Next.js 서버 컴포넌트 상대경로 fetch 실패 트러블슈팅](retro-server-component-relative-fetch-troubleshooting)

---

## 5. 문서 운영 규칙

- 본 문서는 허브 역할만 수행하며 상세 설명을 직접 작성하지 않는다.
- 구조 기준/타입/맵 문서가 생성되면 본 문서에서 링크로만 연결한다.
- 성능 측정/최적화 문서는 `03. 성능 & 품질` 섹션에서 관리한다.

---

## 6. 문서 성격 요약

- 문서 유형: 도메인 허브
- 주요 목적: Retro 도메인 문서 탐색 경로 제공
