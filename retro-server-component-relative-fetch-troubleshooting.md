# Next.js 서버 컴포넌트에서 상대경로 fetch 실패

## 배경
이 프로젝트는 API 요청 시 `NEXT_PUBLIC_API_TASK_BASE_URL` 환경변수를 사용하며, 미설정 시 `/api/task`(상대경로)를 기본값으로 사용한다. 프록시(nginx 등)가 `/api/task/*` 경로를 백엔드로 포워딩하는 구조다.

클라이언트(브라우저)에서는 상대경로 fetch가 정상 동작한다. 브라우저는 현재 페이지의 origin을 기준으로 상대경로를 자동 해석하기 때문이다.

## 문제
`app/(public)/retro/public/[retroId]/page.tsx`를 SSR 서버 컴포넌트로 구현하면서 `fetchPublicRetroById`를 서버에서 호출했을 때 아래 에러가 발생했다.

```txt
TypeError: Failed to parse URL from /api/task/reflections/7
```

## 원인
Node.js의 `fetch`는 상대경로를 지원하지 않는다.

| 환경 | `fetch('/api/task/...')` | 이유 |
| --- | --- | --- |
| 브라우저 | ✅ 동작 | 현재 페이지 origin을 기준으로 자동 해석 |
| Node.js (서버 컴포넌트) | ❌ 에러 | "현재 페이지"라는 개념이 없어 기준 URL이 없음 |

기존 목록 페이지(`/retro/public`)도 동일한 문제가 있었지만, `try/catch` fallback으로 빈 배열을 반환하고 클라이언트 React Query가 데이터를 채우는 구조라 표면적으로는 정상처럼 보였다.

## 고려한 대안

### 1. `NEXT_PUBLIC_API_TASK_BASE_URL`을 절대 URL로 설정
환경변수를 `https://api.example.com`으로 설정하면 서버 fetch가 바로 해결된다.

단점:
- 프록시를 경유하지 않고 백엔드에 직접 접근하므로 프록시 기반 인증/라우팅이 있다면 우회될 수 있다.
- 개발 환경에서는 백엔드 URL을 직접 알아야 한다.

### 2. 클라이언트 컴포넌트에서 React Query로 fetch (CSR)
서버는 HTML 껍데기만 내려주고, 데이터는 클라이언트에서 React Query로 요청한다.

단점:
- 페이지 로드 시 로딩 상태가 보인다.
- OG 메타데이터(`og:title`, `og:image` 등)를 서버에서 생성할 수 없어 소셜 공유 미리보기가 깨진다.
- 사용자 입장에서 SSR이 아닌 느낌.

### 3. `next.config.ts`에 rewrites 추가
Next.js의 rewrites로 `/api/task/*`를 백엔드로 포워딩하면, 서버 컴포넌트에서 `http://localhost:3000/api/task/...`로 요청해 Next.js 자신을 경유할 수 있다.

단점:
- 서버가 자기 자신에게 HTTP 요청을 보내는 셀프 루프 구조.
- 불필요한 네트워크 홉 추가.

## 채택한 해결책
`headers()`로 요청 host를 읽어 절대 URL을 동적으로 조합.

```ts
import { headers } from "next/headers";

async function getServerBaseUrl(): Promise<string> {
  const configured = process.env.NEXT_PUBLIC_API_TASK_BASE_URL?.trim().replace(/\/$/, "");
  const base = configured && configured.length > 0 ? configured : "/api/task";

  if (base.startsWith("http")) return base; // 이미 절대 URL

  // 상대경로 -> 현재 요청의 host 기반으로 조합
  const h = await headers();
  const host = h.get("host") ?? "localhost:3000";
  const proto =
    h.get("x-forwarded-proto") ??
    (process.env.NODE_ENV === "production" ? "https" : "http");

  return `${proto}://${host}${base}`;
}
```

| 환경 | 조합 결과 |
| --- | --- |
| 개발 (localhost) | `http://localhost:3000/api/task` |
| 프로덕션 (프록시) | `https://yourdomain.com/api/task` |
| 절대 URL 설정 시 | 설정값 그대로 사용 |

## 효과
- 프록시 경유 경로 그대로 유지.
- 환경변수를 바꾸지 않아도 동작.
- OG 메타데이터를 서버에서 생성 가능.
- 소셜 공유 미리보기 정상 동작.
