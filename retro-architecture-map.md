# Retro 구조/의존성 맵

기준 시점: 2026-02-12

Mermaid Live: 아래 `mermaid` 블록은 `https://mermaid.live`에 그대로 붙여 넣어 확인할 수 있다.

## 목적

- 현재 구현 기준으로 Retro 조회/작성 구조를 FSD 레이어 관점에서 고정한다.
- `RetroPage`(조회)와 `RetroWriteStackPage`(생성)의 리프 트리까지 추적 가능하게 만든다.
- API 미구현 구간에서 mock 사용 지점을 명확히 표시한다.

## A. 회고 피드 페이지 (바텀 네비 진입: `RetroPage`)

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
  C --> C2["MY_PAGE_RETRO_MOCKS (mock.ts)"]
  C --> C3["EXPLORE_RETRO_MOCKS (mock.ts)"]
  C --> C4["retros: (MyRetroCardVM | PublicRetroCardVM)[]"]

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

- 조회 목록은 현재 `features/retro/model/useRetroSection.ts`에서 `MY_PAGE_RETRO_MOCKS`, `EXPLORE_RETRO_MOCKS`를 선택해 사용한다.
- API 연동 시 교체 대상은 `useRetroSection` 내부 데이터 소스이며, UI 계층(`RetroFeed`, `RetroListItemCard`, `RetroCardView`)은 동일 VM 유니온(`MyRetroCardVM | PublicRetroCardVM`) 계약을 유지하면 변경을 최소화할 수 있다.
