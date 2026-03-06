# 프론트엔드 성능 최적화 방법론 (측정 기반)

## 핵심 원칙

프론트엔드 성능 최적화는 코드부터 고치는 작업이 아니라, **측정 기반 실험**으로 수행해야 한다.

권장 순서:

```text
측정 -> 병목 확인 -> 구조 검증 -> 최적화 -> 재측정
```

공식 가이드도 동일한 원칙을 권장한다.

- web.dev: 최적화 전에 먼저 측정
- React Docs: 메모이제이션은 병목 확인 후 적용

## 1. 먼저 측정 (Measurement)

최적화 시작 전에 현재 상태를 수치로 고정한다.

### 1-1. Lighthouse

크롬 DevTools -> Lighthouse에서 아래 지표를 우선 확인한다.

| 지표 | 의미 | 권장 기준 |
| --- | --- | --- |
| LCP | 메인 콘텐츠 렌더링 속도 | < 2.5s |
| TBT | 메인 스레드 블로킹 시간 | < 200ms |
| CLS | 레이아웃 흔들림 | < 0.1 |

점수가 낮은 영역이 1차 최적화 대상이다.

### 1-2. React DevTools Profiler

React 앱은 Profiler 분석을 필수로 수행한다.

- 불필요한 리렌더링 컴포넌트
- 커밋별 렌더링 비용
- 특정 상태 변경이 전파되는 범위

예시:

```text
TodoList re-rendered 30 times
```

이 경우 상태 분리, 렌더 경계 분리, memo 적용 후보를 검토한다.

### 1-3. Network 탭

아래 항목을 함께 본다.

- JS 번들 크기
- API 응답 시간/중복 호출
- 이미지 용량

예시:

```text
main.js 1.5MB
```

해당 경우 코드 스플리팅과 lazy import가 우선 대상이다.

## 2. 의존 구조 확인 (Architecture Check)

성능 이슈는 구조 문제인 경우가 많으므로, 최적화 전에 구조를 먼저 검증한다.

Next.js App Router 기준 체크리스트:

- Server Component / Client Component 경계
- 데이터 fetch 위치(서버/클라이언트)
- Suspense boundary 위치
- Query 캐싱 전략
- 상태 관리 범위(전역/로컬)

안 좋은 예:

```text
page.tsx (Client)
  -> fetch
  -> heavy UI
```

개선 예:

```text
page.tsx (Server)
  -> fetch
  -> ClientComponent
```

## 3. 번들 분석 (Bundle Analysis)

번들 크기가 크면 초기 로딩과 상호작용 성능이 함께 저하된다.

Next.js에서는 `@next/bundle-analyzer`로 아래를 확인한다.

- 대용량 라이브러리
- 중복 라이브러리
- 불필요한 polyfill

대표 후보:

```text
moment.js
chart.js
three.js
```

필요 시 route-level 분리, dynamic import, 대체 라이브러리 검토를 수행한다.

## 4. 실제 최적화 (Optimization)

병목이 확인된 항목에만 선택적으로 적용한다.

### React

- `React.memo`
- `useMemo`
- `useCallback`
- virtualization (`react-window`)

### Next.js

- `dynamic import`
- Server Components
- ISR
- streaming

### Network/Infra

- CDN
- 이미지 최적화
- 캐싱 정책

## 5. 다시 측정 (Validation)

최적화 후 동일한 시나리오/동일한 환경으로 재측정한다.

```text
before: LCP 4.2s
after : LCP 1.9s
```

수치로 개선이 증명되지 않으면 최적화 완료로 보지 않는다.

## 실무 표준 실행 순서

```text
1) Lighthouse 측정
2) React Profiler 분석
3) Network 분석
4) 번들 분석
5) 구조 리팩토링
6) 렌더링 최적화
7) 캐싱/CDN 적용
```

## 흔한 실수 (금지 패턴)

병목 확인 전에 아래 기법을 일괄 적용하면 오히려 복잡도만 증가한다.

- `useMemo`
- `useCallback`
- `React.memo`

> "Memoization should only be used after identifying performance bottlenecks."

## 우리 프로젝트 적용 시작점 (Home 기준)

현재 스택(Next.js App Router + ISR + React Query + WebSocket + Proxy + CDN 고려)에서는 아래 순서가 가장 안전하다.

1. Home 페이지 dependency map 작성
2. Home/Planner/Todo/Calendar 리렌더링 Profiler 측정
3. `main.js`, `chunks`, `vendor` 번들 크기 분석

구조 검증 없이 최적화부터 시작하면 재작업 가능성이 높다.

## 관련 문서

- [성능 최적화 표준 진행 프로세스](performance-optimization-playbook)
- [성능/품질 도구 사용 가이드](performance-tooling-guide)
- [성능 & 품질 가이드](performance-and-quality-guide)
