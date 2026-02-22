# Retro Public 페이지 ISR + 무한 스크롤 하이브리드 설계

기준 시점: 2026-02-22  
관련 이슈: #216 (공개 회고 목록 ISR 데이터 패칭 및 revalidate)

---

## 1. 문제 정의

Public 회고 페이지(`app/(public)/retro/public/page.tsx`)에서도 목록이 길어지면 무한 스크롤이 필요하다.  
동시에 이 페이지는 초기 진입 성능과 캐시 효율을 위해 ISR 정책(`revalidate`)을 유지해야 한다.

주요 질문:

- 무한 스크롤을 붙이면 ISR이 깨지는가?

---

## 2. 결론

ISR과 무한 스크롤은 함께 사용할 수 있다.

- 초기 1페이지: 서버 컴포넌트에서 ISR로 렌더
- 2페이지 이후: 클라이언트 컴포넌트에서 무한 스크롤로 추가 조회

즉, "초기 진입은 ISR", "추가 상호작용은 CSR"의 하이브리드 구조를 사용한다.

---

## 3. 현재 상태 (As-Is)

- `app/(public)/retro/public/page.tsx`
  - 서버 컴포넌트
  - `revalidate = 60` 설정
  - 공개 회고 API(`fetchPublicRetros`)로 1페이지 조회
- `src/widgets/retro-public-feed/ui/RetroPublicFeed.tsx`
  - 전달받은 `retros`만 렌더
  - 현재는 추가 페이지 로딩(무한 스크롤) 없음

---

## 4. 목표 구조 (To-Be)

```mermaid
flowchart TD
  A["Public page.tsx (Server Component)"] --> B["fetchPublicRetros(page=1,size=10)"]
  B --> C["toPublicRetroListModel"]
  C --> D["RetroPublicFeedClient (Client Component) 초기값 주입"]

  D --> E["useInfiniteScrollTrigger"]
  E --> F["usePublicRetrosQuery(page=2,3,...)"]
  F --> G["fetchPublicRetros(isOpen=true,page,size)"]
  G --> H["toPublicRetroListModel"]
  H --> D

  A --> I["revalidate=60 (ISR)"]
```

---

## 5. 책임 분리 원칙

- 서버(`page.tsx`)
  - 첫 응답 데이터 준비
  - ISR 캐시 정책 선언
- 클라이언트(`RetroPublicFeedClient`)
  - 스크롤 이벤트 처리
  - 추가 페이지 상태(페이지, hasMore, isFetching) 관리
  - 목록 누적 및 중복 제거(id 기준)
- 데이터 계층(`entities/retro`)
  - API 호출, DTO -> VM 매핑 재사용

---

## 6. 캐시/일관성 메모

- ISR은 "초기 페이지 HTML" 캐시 정책이다.
- 무한 스크롤은 런타임 요청이므로 ISR 캐시 대상이 아니다.
- 따라서 두 전략은 충돌하지 않고, 역할이 다르다.

---

## 7. 구현 체크리스트 (예정)

- [ ] `RetroPublicFeed`를 클라이언트 확장 컴포넌트로 분리
- [ ] `initialRetros` 기반 초기 렌더 + 추가 페이지 병합 로직 구현
- [ ] `useInfiniteScrollTrigger` 연결
- [ ] empty/loading/error UI를 public 페이지 정책과 일관화
- [ ] 기존 `entities/retro` API/mapper 재사용 검증

