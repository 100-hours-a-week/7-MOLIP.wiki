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

## 3. 핵심 이해 요약

### 서버 컴포넌트가 하는 일

- 위치: `app/(public)/retro/public/page.tsx`
- 역할: 첫 화면 데이터 준비 + HTML 생성 + ISR 캐시
- 현재 코드: `revalidate=60`, `fetchPublicRetros(page=1,size=10)`

### 클라이언트 컴포넌트가 하는 일

- 위치: `src/widgets/retro-public-feed/ui/RetroPublicFeed.tsx` (또는 분리된 `Client` 버전)
- 역할: 스크롤 이벤트, 버튼 클릭, 추가 fetch 같은 브라우저 상호작용

### ISR -> CSR로 바뀌는 게 아님

- 정확히는 "초기 렌더는 ISR(서버)" + "추가 동작은 CSR(클라이언트)" 동시 사용
- 계층이 교체되는 것이 아니라 역할이 분담되는 구조

### 권장 계층 구조

- `Page(Server)`
- `initialRetros` props 전달
- `RetroPublicFeedClient(Client)`
- `useInfiniteScrollTrigger + usePublicRetrosQuery(page=2,3...)`

### 왜 이렇게 하나

- 초기 진입: 빠르고 SEO 유리(ISR)
- 이후 스크롤: 끊김 없는 UX(CSR)

---

## 4. 실제 동작 순서 (런타임)

### A. 초기 진입 (ISR 구간)

1. 사용자가 Public 회고 페이지에 진입한다.
2. 서버에서 `app/(public)/retro/public/page.tsx`가 실행된다.
3. 서버가 `fetchPublicRetros(page=1,size=10)`으로 첫 페이지 데이터를 조회한다.
4. 서버가 첫 화면 HTML을 만들어 응답한다.
5. 이 결과는 `revalidate=60` 정책으로 캐시된다.

### B. 상호작용 이후 (CSR 구간)

1. 브라우저에서 hydration이 완료된다.
2. 클라이언트 컴포넌트가 스크롤 감시를 시작한다. (`useInfiniteScrollTrigger`)
3. 사용자가 아래로 내려 sentinel이 노출되면 다음 페이지 요청이 발생한다.
4. 클라이언트가 `fetchPublicRetros(page=2)`를 호출한다.
5. 응답 데이터를 기존 리스트 뒤에 병합한다.
6. 동일한 방식으로 `page=3,4...`를 반복한다.

핵심:

- 첫 페이지는 서버(ISR), 이후 페이지는 클라이언트(CSR)가 담당한다.
- ISR과 CSR은 교체 관계가 아니라 시간 순서상 협업 관계다.

---

## 5. 현재 상태 (As-Is)

- `app/(public)/retro/public/page.tsx`
  - 서버 컴포넌트
  - `revalidate = 60` 설정
  - 공개 회고 API(`fetchPublicRetros`)로 1페이지 조회
- `src/widgets/retro-public-feed/ui/RetroPublicFeed.tsx`
  - 전달받은 `retros`만 렌더
  - 현재는 추가 페이지 로딩(무한 스크롤) 없음

---

## 6. 목표 구조 (To-Be)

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

## 7. 책임 분리 원칙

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

## 8. 캐시/일관성 메모

- ISR은 "초기 페이지 HTML" 캐시 정책이다.
- 무한 스크롤은 런타임 요청이므로 ISR 캐시 대상이 아니다.
- 따라서 두 전략은 충돌하지 않고, 역할이 다르다.

---

## 9. 구현 체크리스트 (예정)

- [ ] `RetroPublicFeed`를 클라이언트 확장 컴포넌트로 분리
- [ ] `initialRetros` 기반 초기 렌더 + 추가 페이지 병합 로직 구현
- [ ] `useInfiniteScrollTrigger` 연결
- [ ] empty/loading/error UI를 public 페이지 정책과 일관화
- [ ] 기존 `entities/retro` API/mapper 재사용 검증
