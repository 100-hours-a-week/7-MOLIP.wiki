프론트엔드 성능을 분석할 때 가장 먼저 확인하는 것 중 하나는 **JavaScript 번들 크기**다.

JS 번들이 크다는 것은 단순히 파일 용량이 크다는 의미가 아니라, **브라우저가 페이지를 렌더링하기 전에 처리해야 할 JavaScript의 양이 많다**는 뜻이다.

- 브라우저가 페이지에 그림을 그리기 위한 과정

```jsx
JS 다운로드
→ JS 파싱 (parsing)
→ JS 실행 (execute)
→ React hydration
→ 화면 렌더링
```

이 과정에서 JS 번들이 크면 **메인 스레드 점유 시간이 증가**하고, 결과적으로 LCP (Largest Contentful Paint), TBT (Total Blocking Time) 지표에 영향을 줄 수 있다.

번들 크기는 **초기 렌더링 성능과 직접적으로 연결된다.**

js 번들 크기가 크다 : 브라우저가 페이지를 그리기 전에 처리해야할 JS 양이 많다. → 하이드레이션 비용증가 → 렌더링 지연(LCP, TBT 악화)

# Next.js 빌드 결과로 번들 구조 확인하기

먼저 Next.js build 결과를 통해 페이지별 JS 번들 크기를 확인했다.

### 번들 확인

```jsx
Route (app)                                 Size  First Load JS  Revalidate  Expire
┌ ○ /                                    1.23 kB         353 kB
├ ○ /_not-found                            352 B         223 kB
├ ƒ /api/bff/[...path]                     352 B         223 kB
├ ƒ /api/chat/[...path]                    351 B         223 kB
├ ƒ /api/example                           352 B         223 kB
├ ƒ /api/sentry-example-api                352 B         223 kB
├ ƒ /api/task/[...path]                    352 B         223 kB
├ ○ /chat                                  352 B         223 kB
├ ƒ /chat/[roomId]                         351 B         223 kB
├ ○ /chat/create                           353 B         223 kB
├ ○ /chat/search                           353 B         223 kB
├ ƒ /health                                351 B         223 kB
├ ○ /home                                 145 kB         616 kB
├ ○ /login                                 352 B         437 kB
├ ○ /manifest.webmanifest                  352 B         223 kB
├ ○ /retro/public                        1.64 kB         404 kB          1m      1y
├ ƒ /retro/public/[retroId]              1.47 kB         377 kB
├ ○ /sentry-example-page                 5.37 kB         235 kB
├ ○ /sign-up                               352 B         437 kB
└ ○ /sign-up/intro                         355 B         437 kB
+ First Load JS shared by all             222 kB
  ├ chunks/1195-7c3dd4d210dcbb63.js       128 kB
  ├ chunks/1601c696-ec094c8f4e3a5fdb.js  54.4 kB
  ├ chunks/f60664a3-c9ad847badf08856.js  37.2 kB
  └ other shared chunks (total)           2.9 kB

```

> **First Load JS**
>
> 페이지 최초 방문 시 브라우저가 다운로드해야 하는 JavaScript 총량

### 가장 큰 번들 /home

```jsx
├ ○ /home                                 145 kB         616 kB
```

`/home` 페이지는 **616KB**로 가장 큰 번들을 가지고 있었다.

First Load JS : shared bundle + home 전용 코드

- `/home` 페이지 전용 코드 : /home First Load JS (616KB) - 공통번들 (222KB) = 약 **394KB**
  **→ 개선 필요**

성능 최적화 **1순위 대상**

## 그룹별 번들 크기 분석

### auth 페이지

```jsx
├ ○ /login
├ ○ /sign-up                               352 B         437 kB
└ ○ /sign-up/intro                         355 B         437 kB                                352 B         437 kB
```

auth 페이지의 First Load JS는 **437KB**이다.

437KB - 222KB(shared bundle) = 약 215KB

로그인 페이지는 일반적으로 UI 구조가 단순하기 때문에, 기능페이지인 /chat 보다 번들이 큰 점은 구조적으로 한번 확인해볼필요가 있다.

---

### ISR 페이지

```jsx
├ ○ /retro/public                        1.64 kB         404 kB Revalidate 1m
```

- `Revalidate 1m` : **ISR (Incremental Static Regeneration)** 페이지

1분마다 HTML 재생성하지만, CDN 캐싱이 적용되기 때문에 실제 사용자 입장에서 **HTML 이 캐싱**되어있어 **빠른 응답**이 가능하다.

따라서 번들이 **404KB로 비교적 큰 편이지만**, ISR 캐싱이 적용되어 있기 때문에 실제 체감 성능은 크게 나쁘지 않을 가능성이 있다.

---

## 성능 개선을 위한 우선순위 선정

번들 크기 분석 기반 성능 개선 우선순위

1. home
2. login
3. signup
4. retro

---

## Lighthouse와 Performance 분석을 통한 `/home` 페이지 성능 병목 분석

성능 분석은 **Lighthouse와 Chrome DevTools Performance 탭을 함께 활용**하여 진행하였다.

[localhost_3000-20260306T175717.html](attachment:978311ef-ed92-4f1f-81d5-f51a66209cdc:localhost_3000-20260306T175717.html)

![image.png](first-performance-optimization-metrics-check.assets/9da8ab94-3a7e-49f0-b75b-be50772d163b.png)

### 주요 개선 항목

- Main Thread 작업 최소화
- JavaScript 번들 사이즈 감소

---

### 2. LCP(Largest Contentful Paint) 분석

```jsx
div.flex.items-center.gap-3.px-2.py-2
```

화면에서 가장 크게 렌더링되는 요소는 **홈 플래너 카드 영역**

![image.png](first-performance-optimization-metrics-check.assets/71a00a43-d39c-4435-a821-e1cc47926870.png)

### 주요 개선 항목

- Main Thread 작업 최소화
  ![image.png](first-performance-optimization-metrics-check.assets/37e5579d-44ae-4358-acd6-e53718e1ea18.png)
- JavaScript 번들 사이즈 감소
  ![image.png](first-performance-optimization-metrics-check.assets/d767421b-bc27-4abe-8cf4-39d71669f075.png)
- **FCP 와 LCP 사이**
  퍼포먼스 타임라인의 노란색의 부분은 CPU(메인 스레드)를 할애한 정도를 뜻한다.
  ![image.png](first-performance-optimization-metrics-check.assets/6eb668e2-cc5b-4aaf-8e6b-1606473366d8.png)
  Chrome DevTools Performance 분석 결과, script evaluation(스크립트 실행) 단계에서 188ms 이상의 long task가 발생하였다.
  ![image.png](first-performance-optimization-metrics-check.assets/75b40a24-db15-4a6d-8487-72a7f57bb7bc.png)

  ### Long Task

  브라우저에서 50ms 이상의 task는 Long Task로 분류되며 Long Task는 **Main Thread를 블로킹**하여 **렌더링을 지연**시킬 수 있다.

  **메인 스레드가 블로킹** 되면 **렌더링이 지연**되고, **사용자 입력이 지연**된다.
  때문에 Long Task가 많을 수록 TBT, INP, FCP, LCP가 악화된다.

  First Load JS가 현재 600kb 이상이다.

  home 페이지 최초 방문 시 다운로드되는 JavaScript 총량이 600kb라는 뜻이다.

  JS다운로드 → 파싱 → 실행 → 하이드레이션 이 과정이 모두 메인스레드에서 실행되는데, 번들 크기가 커지면 **파싱 비용이 증가 → execution 비용 증가 → 하이드레이션 비용**이 증가하여 **결과적으로** **메인스레드를 블로킹된다.**

  Performance 분석에서도 Script Evaluation 단계에서 **188ms 이상의 Long Task**가 발생했으며 **JavaScript 실행 비용 증가로 인한 메인 스레드 병목**으로 판단할 수 있다.

  ### TBT

  ![image.png](first-performance-optimization-metrics-check.assets/40d3de09-93cc-4f29-a0d9-5094c17322af.png)
  - Task1 = 188 - 50 = 138ms
  - Task2 = 111 - 50 = 61ms
  - Task3 = 75 - 50 = 25ms
  → 138 + 61 + 25 = 224ms
    <aside>
    
    > **Lighthouse Main Thread Work 분석 결과**
    > 
    
    전체 메인 스레드 작업 시간은 약 2.3초였다.
    
    **작업 분해 결과**
    
    JavaScript 실행(Script Evaluation)이 1,198ms로 전체 메인 스레드 작업의 약 52%를 차지했다.
    
    Script Parsing & Compilation 153ms를 포함하면 JavaScript 처리 비용은 총 1.35초로
    
    메인 스레드 작업의 약 59%를 차지한다.
    
    따라서 현재 성능 병목은 **JavaScript 번들 실행 비용**으로 판단된다.
    
    </aside>
    
    인사이트 : 이 구간에서 **Total Blocking Time(TBT)**이 높게 나타났고, 분석 결과 대부분의 병목이 **스크립트 실행으로 인해 발생**하고 있음을 확인하였다.

### 병목 정리

1**. 번들 크기 분석 :** /home 페이지 First Load JS 616kb 확인

2. **Lighthouse 분석 :** LCP 31s 발생하여 performance 확인

3. **Performance timeline :** script evaluation단계에서 long task 발생 (ms)

4. **JS parsing / execution 비용**이 **메인 스레드를 블로킹**했고 이로 인해 **렌더링을 지연**시킨 것으로 판단

즉, 결과적으로 현재 성능 문제의 핵심은 **JavaScript 번들 구조**이다.

## Script Evaluation 병목 분석: 어떤 JS가 메인 스레드를 막고 있을까?

Lighthouse와 Performance 분석을 통해 `/home` 페이지에서 **Script Evaluation 단계의 Long Task**가 발생한다는 것을 확인했다.

### 왜 Script Evaluation 시간이 길어질까?

1. **Shared Bundler가 큰 경우**

   Next.js build 결과를 보면 shared bundle이 약 **222KB**이다.

   Shared bundle이 커질 경우 모든 페이지에서 동일한 JavaScript가 실행되기 때문에 **Script Evaluation 비용이 증가**할 수 있다.

2. **Client Component가 많을 경우**

   Next.js App Router 환경에서는 **Client Component가 많아질수록 hydration 비용이 증가**한다.
   - **Server Component** → JS 실행 없음
   - **Client Component** → CSR을 위해 JS 다운로드 → hydration → 실행

3. 상태라이브러리 (zustand, react-query)문제인가?
   - 다음과 같은 상태 관리 라이브러리도 초기화 비용이 존재한다.
     - Zustand
     - React Query
       - 특히 React Query는 QueryClient 초기화와 캐시 관리 코드가 포함되기 때문에 번들에 일정 비용을 추가한다.
4. 무거운 라이브러리가 있는가?
   - 날짜 라이브러리
   - 캘린더
   - 애니메이션
   - drag & drop

   다음과 같은 라이브러리는 번들의 크기를 크게하고, Script Evaluation 비용도 증가한다.

위의 가설 중 어떤 것이 실제 원인인지 확인하기 위해 LCP 이전에 실행된 JS를 추적하기로 했다.

1. 퍼포먼스 탭에서 **LCP 이전 메인 스레드 작업 확인**
2. CPU 사용량이 높은 **URL 확인**
3. 해당 URL이 **어떤 JS chunk인지 확인**
4. **chunk 내부 모듈 분석**

→ 해당 순서대로 분석을 진행했다.

### URL 기준으로 JS 실행 추적

Performance 탭에서 URL 기준으로 그룹화하여 분석을 진행했다. 평균치를 확인하기 위해 3번의 과정을 동일하게 로드했다.

1. 첫번째 추적

![image.png](first-performance-optimization-metrics-check.assets/e3e6ac15-d328-4ddb-a407-1d08517ab967.png)

1. 두번째 추적

![image.png](first-performance-optimization-metrics-check.assets/39cdae28-871f-4930-87dc-2f556ed29606.png)

1. 세번째 추적

![image.png](first-performance-optimization-metrics-check.assets/627f0c81-d369-4f82-bc63-179b6a1cd7a1.png)

**인사이트 : 다음 chunk들이 공통적으로 LCP 이전 메인 스레드에서 실행되고 있었다.**

- /\_next/static/chunks/webpack-2915...js
- /\_next/static/chunks/1195-7c3d...js
- /\_next/static/chunks/1601c696-...js
- /\_next/static/chunks/f60664a3-...js

→ LCP 이전 스크립트를 확인하고 있는 이유 : js가 실행되어야하는 시간동안 누가 이렇게 많은 시간동안 execute 단계에서 할애하고있었는지 확인하기 위해

**CPU 실행시간을 내림차순으로 확인**

![image.png](first-performance-optimization-metrics-check.assets/a8c24a32-4e20-433c-a3a0-2a65dff728ef.png)

1. webpack 패스
2. 두번째로 큰 1195
   1. 호출트리에서 스크립트 평가/함수 호출로 어디서 시간이 쓰였는지

      → 1195가 스크립트 평가/함수 호출에서 CPU를 점유

      ![image.png](first-performance-optimization-metrics-check.assets/79eabf3a-4cdc-4653-ab83-8925baee8f43.png)

   2. 1195의 정체를 알기 위한 빌드 + 파일 존재 확인
      - 해시 파일명(1195) 자체를 쫓지 말고, 소스맵/매니페스트로 내부 구성 확인.
      - 즉 “누가 들어있나”를 봄: next/runtime, sentry, project code.

   ```bash
   pnpm build
   ls -lh .next/static/chunks/1195-*.js*
   ```

   > **결과**

   ```jsx
   -rw-r--r--@ 1 ga  staff   403K Mar  6 21:59 .next/static/chunks/1195-38d7ff9efa645bae.js
   -rw-r--r--@ 1 ga  staff   1.8M Mar  6 21:59 .next/static/chunks/1195-38d7ff9efa645bae.js.map
   ```

   1. `1195` 소스맵에서 “무슨 모듈이 들어있는지” 카운트

   ```bash
   node - <<'NODE'
   const fs=require('fs');
   const map=JSON.parse(fs.readFileSync('.next/static/chunks/1195-38d7ff9efa645bae.js.map','utf8'));
   const buckets={project_src:0,sentry:0,next:0,react:0,other_node_modules:0,other:0};
   for(const s of map.sources){
     if(/node_modules\\/@sentry\\//.test(s)) buckets.sentry++;
     else if(/node_modules\\/next\\//.test(s)) buckets.next++;
     else if(/node_modules\\/react/.test(s)) buckets.react++;
     else if(/node_modules\\//.test(s)) buckets.other_node_modules++;
     else if(s.startsWith('webpack://_N_E/./')||s.startsWith('./')) buckets.project_src++;
     else buckets.other++;
   }
   console.table(buckets);
   NODE
   ```

   ```jsx

   ┌────────────────────┬────────┐
   │ (index)            │ Values │
   ├────────────────────┼────────┤
   │ project_src        │ 0      │
   │ sentry             │ 128    │
   │ next               │ 23     │
   │ react              │ 0      │
   │ other_node_modules │ 42     │
   │ other              │ 166    │
   └────────────────────┴────────┘
   ```

   분석 결과 **Sentry 관련 코드가 상당한 비중을 차지**하고 있었다.

   <aside>

   ### Next.js에서 Chunk란 무엇인가?

   Next.js는 빌드 시 JavaScript를 하나의 파일로 묶지 않는다. 여러 개의 파일로 나누어 전송하는데, 이때 이 파일 단위를 보통 chunk(청크)라고 본다.
   - app code
   - shared code
   - vendor code

   이렇게 나누는 이유는 **코드 스플리팅(Code Splitting)** 때문이다.

   필요한 코드만 다운로드하도록 하기 위해 JavaScript를 여러 chunk로 나눈다.

   ### Next.js build 결과에서 표시되는 값

   Route (app) First Load JS : 해당 라우트 진입 시 필요한 모든 **chunk의 총량**(shared 포함)

   > **인사이트**
   - 브라우저가 실제로 처리하는 단위는 **JS 번들이 아니라 chunk**
   - **chunk 로드 비용 + chunk Script Evaluation 비용**

   → 청크를 찾는이유는 nextjs가 청크로 보내주기 때문에 청크 url 을 찾고 있는것이다.

   </aside>

   **성능 분석 과정 흐름**
   1. Lighthouse로 성능 문제 발견
   2. Performance 탭으로 Script Evaluation 확인
   3. LCP 이전 실행된 JS URL 추적
   4. chunk가 공통(shared)인지, 특정 페이지 전용인지 분석
   5. source map으로 내부 모듈 확인
   6. 그다음 코드 레벨 최적화(동적 import, 초기화 지연, 번들 분리)로 내려감

   인사이트 : 결국 브라우저가 받는 js단위는 청크의 크기 : 지금 보고있는것도 청크 이슈 → 그 청크들의 로드/평가 비용이다.

### 다음단계는 shared bundle중 누가 큰지 확인하기

1. **A/B 측정**
   - [x] instrumentation-client.ts에서 replayIntegration() 임시 제거
     - 결과
       - 결과 :
         - First Load JS shared by all 184 kB ← 기존 (222) : 222 - 184 :
       - 이유 :
         - replayIntegration()을 넣으면 Sentry Replay 관련 코드 (@sentry/replay)가 클라이언트 번들에 포함됩니다.
         - LCP 원인 후보 중 하나였던 script evaluation에서 Replay 기여도를 분리해서 보려고
         - sentry 사용이 적어서 끔
         - ![image.png](first-performance-optimization-metrics-check.assets/db7e8447-39b8-40ca-90f4-1a829eec0590.png)
2. **공통 로딩 코드부터 줄이기**
   - app/providers.tsx는 거의 모든 라우트에서 로드되므로 여기 있는 무거운 로직은 shared chunk를 키운다.
   - 홈 전용 성격 로직(스토어 정리/소켓/특정 기능)은 가능하면 전역 Provider에서 분리
     - 즉, public X private O → 분리가 안되어있다면 분리 필요
3. **HomePage 정적 import를 지연 로딩으로 전환**
   - RetroWriteStackPage, WeeklyReportStackPage, PlannerEditStackPage를 클릭 시 import()로 불러오면 초기 평가 비용이 줄어듭니다.
4. **원인 모듈 매핑 정밀화**
   - next.config.ts에 임시로 productionBrowserSourceMaps: true 켜고 재빌드 후 프로파일링하면, 1195 같은 청크 내부 모듈 식별이 쉬워집니다.
5. setAuthenticated

   ![image.png](first-performance-optimization-metrics-check.assets/2c8f83ec-1345-4c90-80ce-f8b5bb231a6c.png)
   - setAuthenticated가 뜬 건 **인증 갱신 흐름**이 실행됐다는 뜻입니다.
   - 실제 경로:
     1. [app/providers.tsx](https://file+.vscode-resource.vscode-cdn.net/Users/ga/.cursor/extensions/openai.chatgpt-26.304.20706-darwin-arm64/webview/#) bootstrapAuth 실행
     2. [src/shared/auth/auth.service.ts](https://file+.vscode-resource.vscode-cdn.net/Users/ga/.cursor/extensions/openai.chatgpt-26.304.20706-darwin-arm64/webview/#) AuthService.refresh()
     3. [src/entities/user/model/auth.store.ts](https://file+.vscode-resource.vscode-cdn.net/Users/ga/.cursor/extensions/openai.chatgpt-26.304.20706-darwin-arm64/webview/#) setAuthenticated()
     4. 구독 컴포넌트 리렌더 + 마이크로태스크/타이머 실행

   → 2번과 같은 provider 글로벌 레이아웃의 임포트 문제

### 초기 번들 사이즈 줄이기: 사용되지 않는 JavaScript 분석

**“사용하지 않는 JS 141KiB”** = 다운로드한 JS 중 초기 렌더에서 실제로 실행되지 않은 코드가 많다

→ 해당 문제는 현재 /home 의 청크 크기가 큰 이유와 연결된다고 생각했다.

![image.png](first-performance-optimization-metrics-check.assets/d767421b-bc27-4abe-8cf4-39d71669f075.png)

초기 렌더링에 필요하지 않은 JS까지 함께 다운로드 및 실행(execute)되면서 메인 스레드 작업이 증가하여 TBT가 증가했을 가능성이 있다. 곧 LCP TBT INP 모두에게 영향이 간다.

**분석 결과**

1. **1195 Chunk 분석**
   1. Next.js runtime 및 공용 라이브러리 코드가 포함된 번들.

      이전에 소스맵 분석 결과로 구성 비율을 확인할수있었다. sentry, next runtime의 모듈수가 많았기 때문에 1195 chunk의 역할은 NextJs runtime + Sentry SDK + 공통 node_modules

      → 해당 chunk는 **완전히 제거할 수 있는 번들은 아니며 공용 runtime 성격을 가진다.**

      → Sentry Replay 초기 렌더 이후 초기화 Sentry init → Replay lazy init

2. **8524 Chunk 분석**
   1. **서드파티 무거운 묶음**(GSAP ScrollTrigger/CSSPlugin, framer-motion, Radix 계열, tailwind-merge) 비중이 큼.

      → 대부분 애니메이션과 UI 관련 코드 : 초기 렌더링에 반드시 필요한 코드가 아닐 가능성이 높다. **: <개선 필요> → 컴포넌트 단위 지연 로딩(lazy loading)**

3. Home Page 번들 구조 문제 :
   1. home/page 청크에 AppShell에 있는 **chat/room/profile chunk코드까지 같이 들어온다.**

      원인을 확인해보니 `AppShellPage.tsx`에서 다음과 같이 **정적 import**로 페이지들을 불러오고 있었다.

      ```tsx
      import HomePage from "@/pages/home";
      import RetroPage from "@/pages/retro";
      import RoomPage from "@/pages/room";
      import ProfilePage from "@/pages/profile";
      ```

      Next.js가 해당 페이지들을 (import) **모두 동일한 번들에 포함**시키게 된다.

      즉 실제로는 `/home` 페이지에 진입했지만 다음 코드들이 함께 다운로드된다.

      **→ AppShell 탭 페이지 Dynamic Import 로 분리 :** 각 페이지 **필요할 때만 로드되는 별도의 chunk**로 분리

   > **사용되는 최적화 전략**
   >
   > - Dynamic import
   > - 코드 스플리팅
   > - 서드파티 라이브러리 지연로딩

## 폰트 Preload로 인해 발생한 초기 네트워크 비용 분석

Lighthouse 분석 결과 초기 렌더링 구간에서 **네트워크 요청량이 큰 원인 중 하나가 폰트 preload**라는 것을 확인할 수 있었다.

![image.png](first-performance-optimization-metrics-check.assets/5c1f9b8f-4b0e-446d-83b4-0b1d29a0ed96.png)

**현재 코드**

- Pretendard 6개 weight(300~800)를 localFont로 등록

  ```tsx
  // app/fonts.ts
  import localFont from "next/font/local";

  export const pretendard = localFont({
    src: [
      { path: "./Pretendard-Light.woff2", weight: "300" },
      { path: "./Pretendard-Regular.woff2", weight: "400" },
      { path: "./Pretendard-Medium.woff2", weight: "500" },
      { path: "./Pretendard-SemiBold.woff2", weight: "600" },
      { path: "./Pretendard-Bold.woff2", weight: "700" },
      { path: "./Pretendard-ExtraBold.woff2", weight: "800" },
    ],
  });
  ```

  - [l](https://file+.vscode-resource.vscode-cdn.net/Users/ga/.cursor/extensions/openai.chatgpt-26.304.20706-darwin-arm64/webview/#)ayout에서 전역 body에 적용

- next/font/local 기본값 때문에 6개가 preload되어 한 번에 내려옵니다.
  ```tsx
  <body className={pretendard.className}>
    <Providers>{children}</Providers>
  </body>
  ```
- 문제: 폰트 preload로 인한 초기 네트워크 비용 증가
  next/font/local은 preload가 활성화되어있기 때문에 HTML 로드 → 폰트 프리로드 요청 → 모든 weight 다운로드된다.
  각 폰트 파일 크기는 약 730KB ~ 757KB
  ![image.png](first-performance-optimization-metrics-check.assets/a69031d3-ef82-4102-a1d3-33eedbf457cc.png)
  때문에 각 초기 로딩 시 다운로드 되는 폰트 용량은 6 × 700KB ≈ 4MB+
  즉 **페이지 진입 시 약 4MB 이상의 폰트가 preload 되는 구조**
  → 문제 발생 원인 : 초기 네트워크 비용증가 → CSS 렌더링 차단 → 메인스레드 블로킹
  1. **빠른 확인:** preload: false로 바꿔서 초기 네트워크/LCP 차이 측정
  2. **근본 개선:** Pretendard Variable(1파일)로 교체
  3. **차선:** weight를 400/500/700만 남기고 300/800 제거

### Lighthouse 렌더링 차단 요청 분석

![image.png](first-performance-optimization-metrics-check.assets/c1142450-c7a1-4da8-9577-d5dad8189ade.png)

1. .../css/405ee94e650338cf.css (.next 기준 약 46KB)
   1. 8955...css(81B)는 크기가 작기때문에 무시해도 괜찮다.
2. 1번의 CSS는 루트에서 불러오는 [globals.css](https://file+.vscode-resource.vscode-cdn.net/Users/ga/.cursor/extensions/openai.chatgpt-26.304.20706-darwin-arm64/webview/#) + 폰트 스타일(pretendard)이 합쳐진 결과라 [app/layout.tsx](https://file+.vscode-resource.vscode-cdn.net/Users/ga/.cursor/extensions/openai.chatgpt-26.304.20706-darwin-arm64/webview/#) 경로에서 항상 초기 렌더를 막는다.

- **바로 할 일**:
  1. globals.css에서 비핵심(애니메이션, stack-page, 특정 화면 전용 클래스) 분리
     1. globals.css→ reset→ color variables→ base styles
  2. 전역은 reset + 색 변수 + 최소 base만 남기기
  3. 폰트 weight 줄이기(예: 400/600만) 또는 protected/public 레이아웃으로 범위 축소

> **인사이트**
>
> **폰트 preload + 전역 CSS 구조**
>
> 해당 두 요소가 초기 렌더링 네트워크 비용을 증가시킨다.

---

<aside>

Lighthouse의 역할

- 역할 : 문제가 있는지 메트릭을 알려줌
- 하지만 왜 그런지 정확한 실행흐름은 안알려줌

Performance의 역할

- 역할 : 브라우저가 실제로 무엇을 했는지 보여줌
  **→ LCP 문제는 퍼포먼스 탭**으로 분석해야한다.

</aside>

### 번들 크기

번들크기가 너무 크다. → 코드 스플리팅 필요가 있다고 느낌.

---

이후 진행

작업 편집 하는 dnd 페이지 : 퍼포먼스 탭으로 LCP 확인 ← 라이트하우스로 불가능

---

# 이번 성능최적화 분석 인사이트

1. **번들 크기는 단순한 파일 크기 문제가 아니다**

   JS 번들 크기가 크다는 것은 단순히 다운로드 용량이 크다는 의미가 아니라 **브라우저가 페이지 렌더링 전에 처리해야 할 JavaScript 실행 비용이 증가한다는 의미**이다.

   ```
   JS 다운로드
   → JS 파싱
   → JS 실행
   → hydration
   → 화면 렌더
   ```

   이 과정이 모두 **메인 스레드에서 실행**되기 때문에 번들이 커질수록 LCP , TBT , INP에 영향을 준다.
   - 즉, **번들 구조는 초기 렌더링 성능과 직접적으로 연결된다.**

2. **Script Evaluation : 성능 병목은 번들이 아니라 Script Evaluation**

   Lighthouse 분석 결과 `/home` 페이지의 주요 병목은 스크립트 실행/함수 호출이었다.

   Long Task가 발생하면 **Main Thread Blocking → 렌더링 지연 → 사용자 입력 지연**
   - 즉,**TBT와 INP가 증가**

3. **chunk : 실제 병목은 번들이 아니라 chunk 단위에서 발생한다**

   Next.js에서 브라우저가 처리하는 단위는 **bundle이 아니라 chunk**다.

   Next.js는 빌드 시 JavaScript를 여러 chunk로 나누어 전송한다.

   때문에 **chunk 다운로드 비용 + chunk Script Evaluation** 비용의 영향을 받는다.

4. **LCP가 발생하기 전, 어떤 JavaScript가 실행되고 있었는가?**

   **분석 순서**
   1. LCP 이전 메인 스레드 작업 확인
   2. CPU 사용량 높은 URL 확인
   3. 해당 URL의 chunk 확인
   4. source map으로 내부 모듈 분석

5. **shared chunk에는 제거할 수 없는 코드도 있다**

   ```tsx
   Next runtime
   Sentry SDK
   shared node_modules
   ```

   즉 **공용 런타임 chunk**이기 때문에 완전히 제거할 수 있는 번들이 아니다.

   **초기 실행 코드 감소, 초기 chunk 평가 비용 감소**

6. **코드 스플리팅 :** 번들 문제의 실제 원인은 **코드 구조**

   실제 `/home` 번들 크기가 커진 원인은 코드 구조였다.

   AppShell 구조에서 Home Retro Room Profile 페이지를 정적 import 하고 있었다.

   이 구조에서는 Next.js가 해당 페이지들을 **모두 동일한 chunk에 포함**시킨다.

7. **lazy loading, dynamic import : 서드파티 라이브러리는 초기 번들을 크게 만든다**

   GSAP / Framer / Motion / Radix UI / tailwind-merge 는 초기 렌더링에 반드시 필요한 코드가 아니다. → lazy loading, dynamic import를 사용해야한다.

8. **폰트 preload**는 초기 네트워크 비용을 크게 만든다.

   **과도한 preload는** 네트워크 비용 증가 → CSS 렌더 차단 → 초기 렌더링 지연

9. **전역 구조**는 **shared chunk**를 키운다

   Auth refresh , chat socket , FCM register는 앱시작시 실행되고 있다.

   **shared chunk 증가 + Script Evaluation 증가**
