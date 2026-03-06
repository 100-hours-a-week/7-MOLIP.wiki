# 첫번째 성능최적화 메트릭 확인 (기술 블로그 정리)

원본 노션 페이지를 기준으로, Home 경로 성능 병목을 **번들 -> Lighthouse -> Performance Timeline** 순서로 추적한 기록이다.

- 원본: https://wide-legend-7e1.notion.site/318ee90a967f8035823aee69cf3aefcd
- 작성일: 2026-03-06
- 대상 라우트: `/home`

## TL;DR

이번 1차 측정의 결론은 단순하다.

1. `/home` 초기 JS가 크다. (`First Load JS 616kB`)
2. LCP/TBT가 악화된 구간에서 Script Evaluation long task가 관측된다.
3. 메인 스레드 병목의 중심은 JavaScript 실행 비용이며, 전역 초기화/공용 청크/대형 서드파티 로딩이 결합되어 있다.

## 1) 왜 이 순서로 분석했나

최적화는 감으로 들어가면 실패 확률이 높다.
그래서 이번에는 다음 순서를 고정했다.

```text
번들 크기 확인
-> Lighthouse 메트릭 확인
-> Performance Timeline으로 실행 병목 특정
-> 코드 단위 가설 도출
```

## 2) 1차 측정에서 확인한 숫자

### 번들 관점

- `/home` First Load JS: `616kB`
- shared by all: `222kB`
- `/login`, `/sign-up`: `437kB`
- `/retro/public`: `404kB` (ISR revalidate 1m)

핵심 해석:

- `/home`가 가장 무겁고, auth 계열 라우트도 예상 대비 크다.
- 공용(shared) 번들이 큰 편이라 라우트별 코드 경계 점검이 필요하다.

### Lighthouse + Main Thread 관점

- LCP: 약 `31s` (측정 세션 기준)
- Long task 관측: `188ms`, `111ms`, `75ms`
- TBT 환산 예시: `(188-50) + (111-50) + (75-50) = 224ms`
- Main Thread Work: 약 `2.3s`
- Script Evaluation: `1,198ms` (약 52%)
- Script Parsing/Compilation 포함 JS 처리: 약 `1.35s` (약 59%)

핵심 해석:

- 병목은 네트워크 한 점이 아니라, **초기 JS 실행 비용 누적**이다.
- "다운로드 -> 파싱 -> 실행 -> 하이드레이션" 단계 중 실행/평가 비용이 지배적이다.

## 3) 병목 가설을 코드 관점으로 내리기

문서에서 정리한 가설 축은 다음과 같다.

1. shared bundle 오염
2. Client/Server 경계 설정 이슈
3. 루트 레벨 전역 초기화 과다
4. 대형 서드파티 청크의 초기 로드

관측된 주요 후보:

- `/_next/static/chunks/1195-*.js`
- `/_next/static/chunks/1601c696-*.js`
- `/_next/static/chunks/f60664a3-*.js`
- (추가로) 대형 서드파티 청크 계열

## 4) 우선순위 (이번 문서 기준)

원문에서 정리된 전체 액션 중, 효과 대비 우선순위는 다음 순서가 적절하다.

```text
1 -> 3 -> 4 -> 5 -> 7
```

의미:

1. 폰트 전송량/초기 preload 구조 정리
2. (3) 루트 Provider 초기 실행 축소 (auth/socket/fcm)
3. (4) AppShell 탭 정적 import 분리 (dynamic import)
4. (5) Sentry Replay 지연 초기화
5. (7) 대형 서드파티 청크 lazy loading

## 5) 다음 실험 제안 (A/B 고정)

한 번에 하나씩 끄고 켜며 0ms~LCP 구간을 다시 측정한다.

- `replayIntegration()` on/off
- 루트 초기화 로직 즉시 실행 vs 지연 실행
- AppShell 탭 정적 import vs dynamic import
- 폰트 weight 다중 preload vs 최소/variable 폰트

동일 시나리오에서 아래 3개를 같이 비교해야 한다.

- LCP
- TBT
- Script Evaluation 시간

## 원본 캡처 아카이브 (로컬 저장)

아래 이미지는 원본 노션 페이지의 이미지 자산을 로컬에 저장한 파일이다.
(빌드/배포 포함 방지를 위해 `.local-assets/`는 git ignore 처리)

![img-01](.local-assets/performance-metrics-check-01/image-01.png)
![img-02](.local-assets/performance-metrics-check-01/image-02.png)
![img-03](.local-assets/performance-metrics-check-01/image-03.png)
![img-04](.local-assets/performance-metrics-check-01/image-04.png)
![img-05](.local-assets/performance-metrics-check-01/image-05.png)
![img-06](.local-assets/performance-metrics-check-01/image-06.png)
![img-07](.local-assets/performance-metrics-check-01/image-07.png)
![img-08](.local-assets/performance-metrics-check-01/image-08.png)
![img-09](.local-assets/performance-metrics-check-01/image-09.png)
![img-10](.local-assets/performance-metrics-check-01/image-10.png)
![img-11](.local-assets/performance-metrics-check-01/image-11.png)
![img-12](.local-assets/performance-metrics-check-01/image-12.png)
![img-13](.local-assets/performance-metrics-check-01/image-13.png)
![img-14](.local-assets/performance-metrics-check-01/image-14.png)
![img-15](.local-assets/performance-metrics-check-01/image-15.png)
![img-16](.local-assets/performance-metrics-check-01/image-16.png)
![img-17](.local-assets/performance-metrics-check-01/image-17.png)
![img-18](.local-assets/performance-metrics-check-01/image-18.png)
![img-19](.local-assets/performance-metrics-check-01/image-19.png)

## 참고

- 후속 분석 문서(예정): LCP 이전 JS 실행 시간 상위 청크 모듈 분해
- 후속 실행 문서(예정): 우선순위 1, 3, 4, 5, 7 적용 전/후 비교
