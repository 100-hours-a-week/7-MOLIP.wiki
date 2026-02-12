# RetroSectionTabs 레이어 배치 근거

기준 시점: 2026-02-12

## 배경

`RetroSectionTabs`는 현재 `src/widgets/retro-feed/ui/RetroSectionTabs.tsx`에 위치해 있다.
질문은 "왜 feature가 아니라 widget에 두는가?"이다.

## 결론

현 시점에서는 `widget` 배치가 타당하다.

## 판단 근거

1. `RetroSectionTabs`는 `RetroFeed` 내부에서만 사용되는 로컬 조합 UI다.
2. 탭 자체가 독립 사용자 시나리오(액션 흐름)를 완성하지 않는다.
3. 상태 소유권은 `useRetroSection`과 `RetroFeed` 조합에 있고, 탭은 상태 표시/전환 트리거 역할만 한다.
4. `entities`처럼 도메인 데이터 표현을 담당하는 순수 표현 컴포넌트도 아니다.

## 레이어 선택 기준

- `widget` 유지:
  - 단일 위젯(`RetroFeed`) 내부 전용으로만 사용할 때
  - 페이지 조립용 UI 조각일 때
- `feature` 승격:
  - 다른 페이지/위젯에서도 같은 탭 전환 동작을 재사용할 때
  - 탭 전환 자체에 별도 정책/비즈니스 규칙(권한, 로깅, 실험 분기 등)이 붙을 때

## 현재 관련 파일

- `src/widgets/retro-feed/ui/RetroFeed.tsx`
- `src/widgets/retro-feed/ui/RetroSectionTabs.tsx`
- `src/features/retro/model/useRetroSection.ts`

## 관련 문서

- [retro-feature-index](retro-feature-index)
- [retro-architecture-map](retro-architecture-map)
