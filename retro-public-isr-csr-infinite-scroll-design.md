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

## 4. 경계 기반 이해 (핵심 설명)

핵심은 페이지 루트가 서버인지 여부다.

1. `app/(public)/retro/public/page.tsx`가 서버 컴포넌트이고 `revalidate=60`이 있으면 ISR 대상 유지
2. 자식인 `RetroPublicFeed`가 `use client`여도 ISR 자체는 깨지지 않음
3. `page.tsx`에서 초기 데이터(page=1)를 fetch해서 props로 넘기면 초기 HTML/SEO 유지
4. 클라이언트는 hydration 후 page=2부터 무한스크롤(CSR)만 담당

되는 이유는 경계(boundary)가 다르기 때문이다.

- ISR은 `app` 라우트 세그먼트(`page.tsx`)의 서버 렌더/캐시 정책
- `use client`는 해당 컴포넌트 이하를 브라우저에서 실행한다는 경계 표시

즉,

1. `page.tsx`(서버)에서 `revalidate=60` + data fetch로 초기 HTML 생성
2. 결과를 클라이언트 컴포넌트(`RetroPublicFeed`)에 props 전달
3. hydration 이후 클라이언트가 추가 동작(무한스크롤) 수행

한 줄 요약:

- 서버가 첫 화면을 만들고 캐시한다(ISR)
- 클라이언트는 그 화면 위에서 이후 행동만 담당한다(CSR)
- 둘은 충돌이 아니라 역할 분담이다.

### 전체 구조 (시각화)

```text
app/(public)/retro/public/page.tsx   <- Server Component (ISR 적용)
  |- fetch(page=1)                    <- 서버 실행
  |- <RetroPublicFeed initialList={...} />
        ^ "use client"                <- 브라우저 상호작용
```

### 요청 시 실제 동작

```text
[요청]
  -> [Next 서버] page.tsx 실행
  -> fetch(page=1)
  -> HTML 생성 + revalidate=60 캐시
  -> 브라우저 전달
  -> hydration
  -> RetroPublicFeed가 page=2부터 추가 fetch
```

---

## 5. ISR이 깨지는 경우 (예외 조건)

1. `page.tsx` 자체를 `use client`로 바꾸는 경우
- 서버 렌더 경계가 사라져 ISR 대상에서 벗어남

2. `dynamic = "force-dynamic"`으로 강제 dynamic 처리하는 경우
- 매 요청 서버 실행, 캐시 기반 ISR 아님

3. `fetch(..., { cache: "no-store" })` 등으로 no-store를 강제한 경우
- 해당 데이터는 캐시를 사용하지 않음

---

## 6. 설계 결정 (Decision)

하이브리드 구조를 채택한다.

- 서버(`app/(public)/retro/public/page.tsx`)
  - `revalidate=60`
  - `fetchPublicRetros(page=1,size=10)`
  - 초기 목록을 props로 전달
- 클라이언트(`RetroPublicFeed`)
  - `useInfiniteScrollTrigger`
  - `usePublicRetrosQuery(page=2,3...)`
  - id 기준 병합/중복 제거

---

## 7. To-Be 구조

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

## 8. 기술 근거 (Objective references)

- Next.js ISR:  
  https://nextjs.org/docs/app/building-your-application/data-fetching/incremental-static-regeneration
- Next.js Caching (App Router):  
  https://nextjs.org/docs/app/building-your-application/caching
- Route Segment Config `revalidate`:  
  https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config#revalidate

---

## 9. 핵심 리스크와 대응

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

## 10. 구현 체크리스트

- [x] `RetroPublicFeed`를 클라이언트 컴포넌트로 사용 (`"use client"`)
- [x] `initialList` props 기반 초기 상태 세팅
- [x] `useInfiniteScrollTrigger` 연결
- [x] `usePublicRetrosQuery`로 2페이지부터 조회
- [x] id 병합(dedupe) 로직 적용
- [x] empty/loading/error 정책 일관화

---

## 11. 현재 상태 (As-Is)

- 서버: `page.tsx`에서 `revalidate=60` + page=1 API 조회 적용
- 클라이언트: `RetroPublicFeed`에서 page=2부터 무한 스크롤(CSR) 적용
