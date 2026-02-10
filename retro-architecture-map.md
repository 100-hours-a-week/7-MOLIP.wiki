# Retro 구조/의존성 맵

기준 시점: 2026-02-10

## 목적

- Retro 도메인의 현재 FSD 레이어 구성과 의존성 경로를 고정한다.
- 회고 작성 스택의 조립 지점(`pages`)과 실행 로직(`features`) 경계를 명확히 한다.

## 구조 다이어그램 (레이어 기준)

```mermaid
flowchart TD
  subgraph App_Pages
    A["AppShellPage (Tab: retro)"]
    B["HomePage (FAB: 회고 작성)"]
    C["RetroPage"]
    D["RetroWriteStackPage (pages/retro/ui)"]
  end

  subgraph Widgets
    W1["useStackPage (push / setHeaderContent)"]
  end

  subgraph Feature_Retro
    F1["RetroWriteForm"]
    F2["useRetroCreateForm (RHF)"]
    F3["useRetroCreateMutation"]
    F4["toRetroCreateRequestDto (dtoFn)"]
    F5["retroCreateFormSchema"]
  end

  subgraph Entity_Retro
    E1["RETRO_VISIBILITY / RETRO_VISIBILITY_LABEL"]
    E2["RetroCreateResponseDto"]
  end

  subgraph Shared
    S1["formatYmdDate / parseDateInput"]
    S2["ActionButton / PrimaryButton / FixedActionBar / HorizontalImageAlbum"]
    S3["Endpoint.RETRO.BASE"]
    S4["useApiMutation / apiFetch"]
    S5["useToast / useMutationErrorEffect"]
  end

  A --> C
  B --> W1
  W1 --> D
  D --> W1
  D --> S1
  D --> F1

  F1 --> E1
  F1 --> F2
  F1 --> F3
  F1 --> S2
  F1 --> S5

  F2 --> F5
  F3 --> F4
  F3 --> E2
  F3 --> S3
  F3 --> S4
```

## 회고 생성 요청 파이프라인 (Form Model -> DTO)

```mermaid
flowchart LR
  A["User Input"]
  B["RetroCreateFormModel\nreflectionImageIds, content, visibility"]
  C["toRetroCreateRequestDto (dtoFn)"]
  D["RetroCreateRequestDto\nreflectionImageIds, content"]
  E["useApiMutation\nPOST /reflections"]
  F["RetroCreateResponseDto"]

  A --> B --> C --> D --> E --> F
```

## 현재 상태 메모

- 회고 이미지는 현재 로컬 미리보기 중심이며, 업로드 완료 후 `reflectionImageIds` 매핑은 TODO 상태다.
- `USERS / REFLECTIONS` 공통 이미지 업로드(프리사인 URL 발급, 조회 URL 발급, PUT 업로드)는 shared 레이어로 분리 예정이다.
