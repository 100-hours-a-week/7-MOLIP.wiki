# 회고 공개 상세 SSR: `Failed to parse URL` 발생과 URL 역할 분리로 해결한 과정

> 단순 URL 오류처럼 보였지만, 실제로는 "이 API가 왜 프록시를 경유해야 하는가"를 다시 분해해서 URL 전략 자체를 정리한 사례다.

---

## 배경

공개 회고 목록에서 아이템을 클릭하면 상세 페이지로 이동한다. 이 상세 페이지(`/retro/public/[retroId]`)는 Next.js App Router 서버 컴포넌트로 구현되어 있으며, 서버에서 회고 데이터를 가져와 HTML을 렌더링한다.

---

## 문제 상황

상세 페이지 진입 시 "페이지를 찾을 수 없습니다"가 출력됐다. 서버 로그에는 아래 오류가 기록됐다.

```
TypeError: Failed to parse URL from /api/task/reflections/7
    at Object.fetch (node:internal/deps/undici/undici:...)
```

문제 위치: `app/(public)/retro/public/[retroId]/page.tsx`에서 `fetchPublicRetroById` 호출 시점.

---

## 원인 분석

### 1차: `isOpen` 분기 오류

초기 코드에서 `isOpen`이 `undefined`일 때도 `null`을 반환하는 문제가 있었다.

```ts
// 문제: undefined도 falsy로 처리됨
if (!dto.isOpen) return null;

// 수정: 명시적 비교
if (dto.isOpen === false) return null;
```

이 부분은 실제 오류가 맞았지만, 핵심 에러는 별개였다.

---

### 2차: 진짜 원인 — 브라우저와 서버의 fetch 동작 차이

기존 엔드포인트 설정:

```ts
const TASK_API_BASE_URL = "/api/task"; // 상대 경로
```

| 실행 환경 | `fetch('/api/task/reflections/7')` | 이유 |
|---|---|---|
| 브라우저 | ✅ 동작 | `window.location.origin`을 기준으로 절대 URL 조합 |
| Node.js 서버 컴포넌트 | ❌ 에러 | 기준 origin 개념이 없어 URL 파싱 불가 |

서버 컴포넌트는 Node.js 환경에서 실행되므로 **절대 URL이 반드시 필요**하다.

---

## 고민: 그냥 절대 URL로 통일하면 안 되나?

`NEXT_PUBLIC_API_TASK_BASE_URL`을 `https://api.example.com`처럼 절대 URL로 바꾸는 것이 가장 빠른 해결책처럼 보였다.

그런데 이 프로젝트에서 BFF 프록시(`/api/task`, `/api/chat`)를 도입한 이유를 다시 살펴봤다.

- **인증 API는 프록시 경유 필수**: AT/RT 쿠키를 Authorization 헤더로 변환하는 로직이 BFF에 있다.
- `NEXT_PUBLIC_API_TASK_BASE_URL`을 백엔드 직접 주소로 바꾸면 인증 API까지 프록시를 우회하게 되어 쿠키 기반 인증이 깨진다.

즉, **모든 API를 하나의 base URL로 통일하는 접근은 인증 구조를 파괴**한다.

---

## 핵심 판단: 인증 API와 공개 API는 URL 전략이 달라야 한다

| 구분 | 특성 | URL 전략 |
|---|---|---|
| 인증 API | AT/RT 처리 필요 | BFF 프록시 경유 (상대 경로) |
| 공개 API | 인증 불필요 | 백엔드 직접 접근 (절대 URL) |

회고 둘러보기, 공개 상세 조회는 비로그인 사용자도 접근하는 **비인증 공개 API**다. 쿠키/토큰 처리가 필요 없으므로 BFF 프록시를 경유하지 않아도 된다.

이 분리를 적용하면:
1. 서버 컴포넌트의 절대 URL 문제 해결
2. 인증 API의 프록시 경유 정책 유지

---

## 최종 설계

### 환경변수 분리

```env
# 인증 API — BFF 프록시 경유 (상대 경로, 브라우저/서버 공통)
NEXT_PUBLIC_API_TASK_BASE_URL=/api/task

# 공개 API — 백엔드 직접 접근 (절대 URL, 서버 컴포넌트 SSR에서 필수)
NEXT_PUBLIC_API_TASK_PUBLIC_BASE_URL=https://백엔드주소
```

`NEXT_PUBLIC_API_TASK_PUBLIC_BASE_URL`을 설정하지 않으면 아래 우선순위 체인으로 자동 폴백되어 기존 환경에서도 점진 적용이 가능하다.

### 공개 API base URL 우선순위 체인

```ts
const PUBLIC_TASK_API_BASE_URL = (
  configuredTaskPublicApiBaseUrl          // 1순위: NEXT_PUBLIC_API_TASK_PUBLIC_BASE_URL
    ?? process.env.API_PROXY_TASK_TARGET  // 2순위: 서버 전용 실제 백엔드 주소 (BFF가 사용하는 값)
    ?? process.env.API_PROXY_TARGET       // 3순위: 통합 타깃 폴백
    ?? TASK_API_BASE_URL                  // 4순위: 기존 상대 경로 (브라우저에서만 동작)
)
```

**2순위 포인트**: `API_PROXY_TASK_TARGET`은 BFF가 내부적으로 백엔드를 호출할 때 쓰는 서버 전용 환경변수다. 서버 컴포넌트에서도 이 값이 존재하므로 절대 URL 확보가 가능하다. 공개 API는 인증이 필요 없으므로 직접 접근을 허용할 수 있다.

### 엔드포인트 함수 분리

```ts
const taskPath = (endpoint: string) => `${TASK_API_BASE_URL}${endpoint}`;       // 인증 필요
const publicTaskPath = (endpoint: string) => `${PUBLIC_TASK_API_BASE_URL}${endpoint}`; // 공개

export const Endpoint = {
  RETRO: {
    // 인증 필요 (BFF 프록시 경유)
    BASE: taskPath("/reflections"),
    UPDATE: (id: number) => taskPath(`/reflections/${id}`),
    DELETE: (id: number) => taskPath(`/reflections/${id}`),
    LIKE: (id: number) => taskPath(`/reflections/${id}/like`),

    // 비인증 공개 (백엔드 직접)
    PUBLIC_LIST: publicTaskPath("/reflections"),
    BY_ID: (id: number) => publicTaskPath(`/reflections/${id}`),
  },
}
```

### 서버 컴포넌트 단순화

이전에 시도했던 `headers()`로 host를 읽어 URL을 동적 조합하는 우회 로직이 제거됐다. `page.tsx`는 그냥 공개 API를 호출하면 된다.

```ts
// Before: headers() 읽어서 origin 조합 → 복잡
const headersList = await headers();
const host = headersList.get("x-forwarded-host") ?? headersList.get("host");
const baseUrl = `https://${host}`;

// After: publicTaskPath가 이미 절대 URL 반환
const dto = await fetchPublicRetroById(id); // 그냥 호출
```

---

## 검토했던 대안들

| 대안 | 장점 | 채택하지 않은 이유 |
|---|---|---|
| `NEXT_PUBLIC_API_TASK_BASE_URL` 전체 절대 URL화 | 빠른 수정 | 인증 API까지 프록시 우회 → 쿠키 기반 인증 파괴 |
| CSR 전환 (useEffect로 클라이언트에서 fetch) | 서버 fetch 문제 회피 | 로딩 UX 저하, OG 메타 생성 불가 |
| Next.js rewrites로 자기 자신 경유 | 동작은 가능 | 셀프 호출 구조 + 불필요한 네트워크 홉 추가 |
| `headers()`로 런타임 host 읽어 URL 조합 | 별도 env 불필요 | 복잡도 증가, 배포 환경 의존성 |

결론: **URL 역할 분리**가 가장 구조적으로 명확하고 유지보수하기 쉽다.

---

## 변경된 파일

| 파일 | 변경 내용 |
|---|---|
| `src/shared/api/endpoints.ts` | `PUBLIC_TASK_API_BASE_URL` 우선순위 체인 도입, `publicTaskPath` 함수 분리, 공개 엔드포인트 경로 분리 |
| `src/entities/retro/api/retro.api.ts` | `fetchPublicRetros`, `fetchPublicRetroById`에서 공개 경로 사용 |
| `app/(public)/retro/public/[retroId]/page.tsx` | 서버 base URL 동적 조합 코드 제거, 공개 상세 조회 직접 호출 |

---

## 결과

- 공개 상세 페이지 SSR fetch 정상화
- 인증 API 프록시 경유 정책 유지
- 우회 코드 제거로 서버 컴포넌트 단순화
- 소셜 공유 OG 메타 정상 생성

---

## 이번 이슈에서 얻은 기준

fetch 에러가 서버 컴포넌트에서 발생하면, 아래 순서로 확인한다.

1. **호출 주체 확인**: 브라우저인가, 서버(Node.js)인가?
2. **URL 형태 확인**: 상대 경로라면 서버에서 동작하지 않는다.
3. **API 성격 확인**: 인증이 필요한가, 공개인가?
4. **해결 방향**: 우회로 덮지 말고, 역할 분리로 해결할 수 있는지 먼저 검토한다.

이번 케이스는 "fetch 파싱 에러"가 겉문제였고, 진짜 정답은 **URL 책임 분리**였다.
