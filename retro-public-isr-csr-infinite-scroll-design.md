# Retro Public 하이브리드 트러블슈팅 (ISR + CSR 무한스크롤)

기준 시점: 2026-02-22
관련 이슈: #216 (공개 회고 목록 ISR 데이터 패칭 및 revalidate)

---

## 1. 문제 상황 (Why this was a concern)

Public 회고 페이지에서 다음 두 요구가 동시에 필요했다.

- 초기 진입은 빠르고 SEO 친화적이어야 한다. (ISR)
- 목록이 길어질 때 무한 스크롤로 이어서 조회해야 한다. (CSR)

여기서 팀의 핵심 우려:

- 무한 스크롤(CSR 추가 요청)을 붙이면 ISR이 깨지지 않는가?
- 캐시 정책이 충돌하거나 hydration mismatch가 생기지 않는가?

---

## 2. 초기 가설과 위험 가정

초기에는 아래 위험을 의심했다.

- ISR 페이지에서 클라이언트가 추가 fetch를 하면 ISR 캐시가 무효화될 수 있다.
- page 1(ISR 시점)과 page 2+(CSR 시점)의 데이터 타이밍이 달라 목록 정합성이 깨질 수 있다.
- 정렬 기준이 바뀌면 페이지 경계에서 중복/누락이 생길 수 있다.

---

## 3. 분석 (What actually happens)

### 런타임 흐름

```text
요청 1
-> 서버 컴포넌트 실행
-> page=1 조회
-> HTML/RSC payload 생성 + 캐시(ISR)

이후 스크롤
-> 클라이언트 hydration 완료
-> 클라이언트가 page=2,3... 추가 요청
-> 기존 리스트에 병합
```

핵심 해석:

- ISR은 "초기 HTML(및 RSC 결과) 재생성 주기"에 관한 정책이다.
- 무한 스크롤의 추가 요청은 "클라이언트 런타임 요청"이며 ISR 캐시 대상과 레이어가 다르다.

즉,

> ISR이 깨지는 것이 아니라,
> CSR 추가 요청은 애초에 ISR 캐시 범위 밖에서 동작한다.

---

## 4. 설계 결정 (Decision)

하이브리드 구조를 채택한다.

- 서버(`app/(public)/retro/public/page.tsx`)
  - `revalidate=60`
  - `fetchPublicRetros(page=1,size=10)`
  - 초기 목록을 props로 전달
- 클라이언트(`RetroPublicFeedClient` 예정)
  - `useInfiniteScrollTrigger`
  - `usePublicRetrosQuery(page=2,3...)`
  - id 기준 병합/중복 제거

---

## 5. To-Be 구조

```mermaid
flowchart TD
  A["Public page.tsx (Server)"] --> B["fetchPublicRetros(page=1,size=10)"]
  B --> C["toPublicRetroListModel"]
  C --> D["RetroPublicFeedClient initialRetros 주입"]
  A --> I["revalidate=60 (ISR)"]

  D --> E["useInfiniteScrollTrigger"]
  E --> F["usePublicRetrosQuery(page=2,3,...)"]
  F --> G["fetchPublicRetros(isOpen=true,page,size)"]
  G --> H["merge by id (중복 제거)"]
  H --> D
```

---

## 6. 기술 근거 (Objective references)

- Next.js ISR:  
  https://nextjs.org/docs/app/building-your-application/data-fetching/incremental-static-regeneration
- Next.js Caching (App Router):  
  https://nextjs.org/docs/app/building-your-application/caching
- Route Segment Config `revalidate`:  
  https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config#revalidate

---

## 7. 핵심 리스크와 대응

1. 정렬 변경 리스크
- 위험: page 1과 page 2의 경계가 어긋나 중복/누락 발생
- 대응: 백엔드 정렬 기준 고정 + 클라이언트 id dedupe

2. revalidate 타이밍 차 리스크
- 위험: ISR로 받은 page 1 시점과 CSR page 2 시점이 달라 데이터 불일치 가능
- 대응: 화면 정책상 허용 가능한 eventual consistency로 정의, 병합 시 id 기준 안정화

3. 중복 데이터 리스크
- 위험: 페이지 경계 중복 아이템
- 대응: 병합 시 `Map(id)` 기준으로 중복 제거

4. hydration mismatch 우려
- 위험: 서버 렌더와 클라이언트 초기 상태 불일치
- 대응: 초기 렌더는 서버 props만 사용, 추가 fetch는 hydration 이후 시작

---

## 8. 구현 체크리스트

- [ ] `RetroPublicFeedClient` 분리 (`"use client"`)
- [ ] `initialRetros` props 기반 초기 상태 세팅
- [ ] `useInfiniteScrollTrigger` 연결
- [ ] `usePublicRetrosQuery`로 2페이지부터 조회
- [ ] id 병합(dedupe) 로직 적용
- [ ] empty/loading/error 정책 일관화

---

## 9. 현재 상태 (As-Is)

- 서버: Public 페이지는 `revalidate=60` + page=1 API 조회 적용됨
- 클라이언트: Public 페이지 무한 스크롤은 아직 미적용

