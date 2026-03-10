# Next.js 정적 리소스 요청 최적화: Service Worker Cache-First 전략 적용

## 문제 상황

/home 페이지 진입 시 초기 렌더링 과정에서 \_next/static/\* 경로의 정적 리소스가 반복적으로 네트워크 요청되는 현상이 발생했다.

Chrome DevTools Network 패널 분석 결과, 동일한 배포 버전에서 재방문 시에도 다음과 같은 리소스들이 다시 요청되고 있었다.

```/_next/static/css/82c4dcbf7bb67e1c.css
/_next/static/chunks/*.js
fonts/*.woff2
```

CSS 파일은 render blocking resource로 작동하고 있었다. => 82c4dcbf7bb67e1c.css

렌더링 경로는

```HTML 파싱
→ CSS 다운로드
→ CSSOM 생성
→ Render Tree 생성
→ 화면 렌더링
```

때문에, CSS 요청이 발생할 경우 초기 렌더링 시간이 직접적으로 영향을 받는다.

## 원인 분석

Chrome DevTools 분석 결과 정적 리소스 요청의 특징

> **Encoded data (from cache)** 또는 **network request**

브라우저 HTTP 캐시가 일부 활용되긴 했지만,

- 동일 배포 버전에서도 네트워크 요청이 발생할 수 있음
- HTTP Cache는 서버의 Cache-Control 정책에 의존함
- 때문에, 캐시 전략을 프론트엔드에서 직접 제어하기 어려움

HTTP Cache의 동작 방식이다.

> Browser Request -> Browser HTTP Cache -> Network

Service Worker를 사용할 경우 요청을 더 앞단에서 제어할 수 있다.

Browser Request -> Service Worker -> Cache Storage -> HTTP Cache -> Network
Service Worker는 **웹 애플리케이션과 네트워크 사이에서 동작하는**프로그래밍 가능한 프록시이다.

![alt text](<스크린샷 2026-03-10 13.34.22.png>)

## 해결 전략

Next.js의 \_next/static/\* 파일은 content hash 기반 파일이다.

82c4dcbf7bb67e1c.css 의 특징

1. 파일 내용이 변경되면 hash가 변경된다
2. 동일 hash 파일은 항상 동일한 내용이다

- 즉 immutable resource(불변 리소스)이다.

캐시 퍼스트도 동일한 캐시가 있을 경우 먼저 캐시에서 가져오는 방식인 Cache-First Strategy에 적합하다고 생각했다.

동작 방식

1. 요청 발생
2. Cache Storage 확인
3. 캐시 존재 → 즉시 반환
4. 캐시 없음 → 네트워크 요청 후 캐시 저장

## 설계 의도

- `/_next/static/*`는 content hash 기반 불변 파일이기 때문에, Cache-First로 캐싱하면 방문시 CSS 폰트 JS 전부 즉시 응답을 하기 때문에, 궁합이 잘 맞는다고 생각했다.
- 서비스 워커 캐시 대상
  - 폰트
  - CSS
  - 부분적 JS
- CSS 10KB → 네트워크 0ms (캐시에서)
- 폰트 2MB → 네트워크 0ms (캐시에서)

- 결과
- 19ms → 7.73ms로 단축됐음.

## 이슈 : disk, memory cache와의 차이

- 어느 샌가 부터 service worker의 캐시를 사용하지 않고, from disk, memory라고 표시된다.
- from disk는 http 브라우저 캐시로, 브라우저가 네트워크 요청을 보낼때 http 캐시에 캐싱이 되어있는 리소스라면 가져오는다.
- 서비스워커가 제일 클라이언트 브라우저와 가까운 위치에 있음에도, http 캐시를 타는지 원인 파악중. (2026.03.10)
