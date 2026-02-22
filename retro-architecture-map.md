# Retro 구조/의존성 맵

기준 시점: 2026-02-22

Mermaid Live: 아래 `mermaid` 블록은 `https://mermaid.live`에 그대로 붙여 넣어 확인할 수 있다.

## 목적

- 현재 구현 기준으로 Retro 조회/작성 구조를 FSD 레이어 관점에서 고정한다.
- `RetroPage`(조회)와 `RetroWriteStackPage`(생성)의 리프 트리까지 추적 가능하게 만든다.
- 조회 기준으로 `MY_PAGE`(API), `EXPLORE`(mock) 경계를 명확히 표시한다.

## A. 회고 피드 페이지 (바텀 네비 진입: `RetroPage`)

### A-0) API 연결 버전 (A 바로 아래 요약)

```mermaid
flowchart LR
  A["RetroPage / RetroFeed"] --> B["useRetroSection"]
  B -->|"MY_PAGE"| C["useMyRetrosQuery"]
  B -->|"EXPLORE"| D["EXPLORE_RETRO_MOCKS"]
  C --> E["fetchMyRetros"]
  E --> F["AuthService.refreshAndRetry + apiFetch"]
  F --> G["/api/bff/reflections/me?page&size"]
  G --> H["Backend GET /reflections/me"]
  H --> I["toMyRetroListModel -> MyRetroCardVM[]"]
  I --> B
  B --> J["useInfiniteScrollTrigger(loadMore)"]
```

참고: 상세 의존성/레이어 맵은 아래 `A-3) API 연결 확장 맵`을 기준으로 본다.

### A-1) 레이어 구조

```mermaid
flowchart LR
  subgraph P["Pages"]
    P1["pages/retro/RetroPage.tsx"]
  end

  subgraph W["Widgets"]
    W1["widgets/retro-feed/ui/RetroFeed.tsx"]
    W2["widgets/retro-feed/ui/RetroSectionTabs.tsx"]
  end

  subgraph F["Features"]
    F1["features/retro/model/useRetroSection.ts"]
    F2["features/retro/ui/RetroListItemCard.tsx"]
  end

  subgraph E["Entities"]
    subgraph EM["entities/retro/model/list.ts"]
      E1a["RetroCoreItem"]
      E1b["MyRetroCardVM"]
      E1c["PublicRetroCardVM"]
      E1b -->|"extends"| E1a
      E1c -->|"extends"| E1a
    end
    E2["entities/retro/model/mock.ts"]
    E3["entities/retro/ui/RetroCardView.tsx"]
    E4["entities/retro/ui/RetroContentText.tsx"]
  end

  subgraph S["Shared"]
    S1["shared/ui/button/MoreButton.tsx + IconButton.tsx"]
    S2["shared/ui/image/HorizontalImageAlbum.tsx"]
    S3["shared/ui/icon/Icon.tsx"]
    S4["shared/ui/bottom-sheet/MoreActionSheet.tsx"]
    S5["shared/ui/bottom-sheet/BottomSheet.tsx"]
  end

  P1 --> W1
  W1 --> W2
  W1 --> F1
  W1 --> F2
  W2 --> E1a
  F1 --> E1b
  F1 --> E1c
  F1 --> E2
  F2 --> E1b
  F2 --> E1c
  F2 --> E3
  F2 --> S4
  E3 --> E4
  E3 --> S1
  E3 --> S2
  E3 --> S3
  S4 --> S5
```

### A-2) 리프 트리 (파일 단위)

```mermaid
flowchart TD
  A["RetroPage.tsx"]
  A --> B["RetroFeed.tsx"]

  B --> C["useRetroSection.ts"]
  B --> D["RetroSectionTabs.tsx"]
  B --> E["retros.map -> RetroListItemCard.tsx (vm prop)"]

  C --> C1["RETRO_SECTION (list.ts)"]
  C --> C2["useMyRetrosQuery.ts (MY_PAGE)"]
  C --> C3["EXPLORE_RETRO_MOCKS (EXPLORE)"]
  C --> C4["currentPage + hasMore + loadMore"]
  C --> C5["retros: (MyRetroCardVM | PublicRetroCardVM)[]"]

  D --> D1["RETRO_SECTION.MY_PAGE / EXPLORE"]

  E --> E1["vm.isMine 기반 분기 + like optimistic state"]
  E --> E2["RetroCardView.tsx"]
  E --> E3["MoreActionSheet.tsx"]

  E2 --> E21["RetroContentText.tsx"]
  E2 --> E22["MoreButton.tsx"]
  E2 --> E23["HorizontalImageAlbum.tsx"]
  E2 --> E24["Icon.tsx"]

  E3 --> E31["BottomSheet.tsx"]
  E3 --> E32["공유하기 (always)"]
  E3 --> E33["수정/삭제 (isMine=true only)"]
```

### A-3) API 연결 확장 맵 (현재 코드 기준)

```mermaid
flowchart LR
  subgraph P["Pages / Widgets"]
    P1["pages/retro/RetroPage.tsx"]
    P2["widgets/retro-feed/ui/RetroFeed.tsx"]
    P3["shared/hooks/useInfiniteScrollTrigger.ts"]
  end

  subgraph F["Features"]
    F1["features/retro/model/useRetroSection.ts"]
  end

  subgraph E["Entities (Query -> Mapper -> VM)"]
    E1["entities/retro/model/useMyRetrosQuery.ts"]
    E2["entities/retro/model/queryKeys.ts"]
    E3["@tanstack/react-query useQuery"]
    E4["entities/retro/api/retro.api.ts fetchMyRetros"]
    E5["entities/retro/model/mappers.ts toMyRetroListModel"]
    E6["entities/retro/model/list.ts MyRetroCardVM"]
    E7["entities/retro/model/mock.ts EXPLORE_RETRO_MOCKS"]
  end

  subgraph S["Shared / Auth / API"]
    S1["shared/api/endpoints.ts Endpoint.RETRO.ME"]
    S2["shared/api/apiFetch"]
    S3["shared/auth/auth.service.ts AuthService.refreshAndRetry"]
  end

  subgraph B["Next API Proxy"]
    B1["app/api/bff/[...path]/route.ts (legacy)"]
    B2["app/api/_proxy/route-handler.ts"]
    B3["app/api/bff/_lib.ts getProxyTarget('legacy' -> task target)"]
  end

  subgraph U["Backend"]
    U1["GET /reflections/me?page&size"]
    U2["Response DTO: MyRetroListResponseDto"]
  end

  P1 --> P2
  P2 --> P3
  P2 --> F1
  F1 -->|"MY_PAGE"| E1
  F1 -->|"EXPLORE"| E7
  E1 --> E2
  E1 --> E3
  E3 --> E4
  E4 --> S3
  E4 --> S1
  S3 --> S2
  S2 -->|"default: /api/bff/reflections/me"| B1
  B1 --> B2
  B2 --> B3
  B3 --> U1
  U1 --> U2
  U2 --> E5
  E5 --> E6
  E6 --> F1
  F1 -->|"page merge + dedupe(id)"| P2
```

참고:
- `MY_PAGE` 탭은 API를 사용하고, `EXPLORE` 탭은 현재 mock(`EXPLORE_RETRO_MOCKS`)을 사용한다.
- `Endpoint.RETRO.ME`는 `NEXT_PUBLIC_API_BASE_URL` 기준으로 생성되며, 미설정 시 기본값은 `/api/bff/reflections/me`다.
- 인증 실패(401) 시 `AuthService.refreshAndRetry`가 토큰 갱신 후 동일 요청을 1회 재시도한다.

## B. 회고 생성 페이지 (`RetroWriteStackPage`)

### B-1) 레이어 구조

```mermaid
flowchart LR
  subgraph P["Pages"]
    P1["pages/retro/ui/RetroWriteStackPage.tsx"]
  end

  subgraph W["Widgets"]
    W1["widgets/stack/useStackPage"]
  end

  subgraph F["Features"]
    F1["features/retro/ui/RetroWriteForm.tsx"]
    F2["features/retro/model/useRetroCreateForm.ts"]
    F3["features/retro/model/useRetroCreateMutation.ts"]
    F4["features/retro/model/schema.ts"]
    F5["features/retro/model/dto.ts"]
    F6["features/retro/model/types.ts"]
  end

  subgraph E["Entities"]
    E1["entities/retro/model/types.ts"]
  end

  subgraph S["Shared"]
    S1["shared/lib/formatYmdDate, parseDateInput"]
    S2["shared/api/uploadImageAndResolveViewUrl"]
    S3["shared/query/useApiMutation, useMutationErrorEffect"]
    S4["shared/ui/button/PrimaryButton, FixedActionBar"]
    S5["shared/ui/retro/RetroContentField, RetroVisibilityToggle"]
    S6["shared/ui/image/HorizontalImageAlbum"]
    S7["shared/ui/toast/useToast"]
    S8["shared/api/Endpoint.RETRO.BASE"]
  end

  P1 --> W1
  P1 --> S1
  P1 --> F1
  F1 --> F2
  F1 --> F3
  F1 --> S2
  F1 --> S3
  F1 --> S4
  F1 --> S5
  F1 --> S6
  F1 --> S7
  F2 --> F4
  F2 --> F6
  F3 --> F5
  F3 --> S3
  F3 --> S8
  F3 --> E1
```

### B-2) 리프 트리 (파일 단위)

```mermaid
flowchart TD
  A["RetroWriteStackPage.tsx"]
  A --> A1["useStackPage (header 설정)"]
  A --> A2["formatYmdDate / parseDateInput"]
  A --> B["RetroWriteForm.tsx"]

  B --> B1["useRetroCreateForm.ts"]
  B --> B2["useRetroCreateMutation.ts"]
  B --> B3["uploadImageAndResolveViewUrl"]
  B --> B4["useToast / useMutationErrorEffect"]
  B --> B5["RetroContentField.tsx"]
  B --> B6["RetroVisibilityToggle.tsx"]
  B --> B7["HorizontalImageAlbum.tsx"]
  B --> B8["PrimaryButton / FixedActionBar"]

  B1 --> C1["schema.ts"]
  B1 --> C2["types.ts"]

  B2 --> D1["dto.ts"]
  B2 --> D2["useApiMutation"]
  B2 --> D3["Endpoint.RETRO.BASE"]
  B2 --> D4["entities/retro/model/types.ts"]
```

## 5) Mock 사용 상태와 전환 포인트

- 조회 목록은 `features/retro/model/useRetroSection.ts`에서 탭 기준으로 분기한다.
- `MY_PAGE`는 `useMyRetrosQuery -> fetchMyRetros -> /reflections/me` API를 사용한다.
- `EXPLORE`는 현재 `EXPLORE_RETRO_MOCKS`를 사용한다.
- `EXPLORE` API 연동 시 교체 대상은 `useRetroSection`의 explore 분기 데이터 소스이며, UI 계층(`RetroFeed`, `RetroListItemCard`, `RetroCardView`)은 `MyRetroCardVM | PublicRetroCardVM` 계약을 유지하면 변경을 최소화할 수 있다.
