# HomePlanner Profiler 처음 보는 사람용 개요

## 관련 이슈

- Epic: #163 HomePlanner 구조 리팩토링
- Sub: #191 성능 지표 측정(전/후)

## 공통 도구 가이드

- 도메인 공통 성능 측정 도구 사용법: [성능최적화 도구 사용법](성능최적화-도구-사용법)

## 커밋 수가 뭐예요?

- 여기서 말하는 `커밋(commit)`은 Git 커밋이 아니라, React가 화면 변경을 실제 반영한 1회 단위다.
- `총 커밋 수: 66`은 측정 시나리오(진입 → 날짜 클릭 → 주 이동) 동안 화면 반영이 66번 일어났다는 의미다.
- 이 수치가 과도하게 크면, “한 번이 느린 문제”가 아니라 “작은 렌더가 너무 자주 반복되는 문제”일 가능성이 높다.

---

## 이 문서 읽는 순서

1. `요약 결론`을 먼저 읽고 병목 유형을 파악한다.
2. `정량 관측 > 1) 커밋 기준`에서 `max / p95 / 커밋 수`를 본다.
3. `정량 관측 > 3) 상태 업데이트 이벤트`에서 업데이트를 많이 만드는 컴포넌트를 확인한다.
4. `원인 가설`과 `개선 방향`으로 수정 우선순위를 잡는다.

---

## 용어 미니 가이드

- `duration`: commit 1회의 전체 렌더 시간(ms)
- `updater`: 그 commit을 발생시킨 상태 업데이트 주체
- `passive effect`: `useEffect` 후처리 구간 시간
- `p95`: 느린 순으로 봤을 때 상위 5% 구간이 시작되는 지점(95%는 이 값 이하)

---

## 최적화 개요

React Profiler에서 컴포넌트의 렌더링 시간은
해당 컴포넌트 자체의 렌더링 시간뿐 아니라,
그 하위 자식 컴포넌트들이 렌더링되는 데 소요된 시간이 모두 포함된 값이다.
따라서 트리 상단에 위치한 컴포넌트는 가장 많은 렌더링 비용을 포함하는
서브트리의 루트를 의미하며, 실제 성능 병목은 하위 컴포넌트에 존재하는 경우가 많다.

-> 상단의 루트는 아래 자식 컴포넌트의 렌더 시간을 모두 포함한다. 자식 컴포넌트가 렌더링이 되어야 상위 컴포넌트가 렌더가 될 수 있기 때문이다.
![React Profiler Ranked 예시](../../tmp/img/profiler-ranked-rendered-at.png)

---

## max / p95 / 커밋 수 확인 방법

- 상단 `10 / 66`:
  - 현재 선택한 commit은 `10번`, 전체 commit 수는 `66`
- 오른쪽 `Rendered at` 목록:
  - `for xx.xms` 값들 중 가장 큰 값이 `max`
  - 예시 화면에서는 `28.4ms`가 `max`

### 1) 커밋 수

- Profiler 상단 `현재번호 / 전체`에서 뒤 숫자가 커밋 수다.
- 예: `10 / 66`이면 총 커밋 수는 `66`.

### 2) max

- 오른쪽 `Rendered at` 목록의 `for xx.xms` 중 가장 큰 값을 본다.
- 예: `... for 28.4ms`가 가장 크면 `max = 28.4ms`.

### 3) p95

- React DevTools 화면에는 p95가 직접 표시되지 않아서 export JSON으로 계산해야 한다.
- 권장: 아래 스크립트 사용

```bash
./scripts/profile-react-commit-stats.sh --file "tmp/planner/profiling-data....json"
./scripts/profile-react-commit-stats.sh --file "tmp/planner/profiling-data....json" -c DateSwapText --json
```

- 아래 명령은 `HomePlanner` updater 커밋 기준으로 `커밋 수 / max / p95`를 출력한다.

```bash
FILE=$(ls tmp/planner/profiling-data*.json | head -n 1)

FILE="$FILE" node -e '
const fs=require("fs");
const f=process.env.FILE;
const data=JSON.parse(fs.readFileSync(f,"utf8"));
const list=data.dataForRoots[0].commitData
  .filter(c => (c.updaters||[]).some(u => u && u.displayName==="HomePlanner"))
  .map(c => c.duration)
  .sort((a,b)=>a-b);
const p95=list[Math.floor((list.length-1)*0.95)];
console.log({
  commit_count:list.length,
  max_ms:+list[list.length-1].toFixed(1),
  p95_ms:+p95.toFixed(1)
});
'
```

---

## 숫자 해석 빠른 기준

1. `max`만 크고 나머지가 낮으면: 일시적 스파이크 가능성
2. `p95`도 높고 커밋 수가 많으면: 구조적 재렌더 가능성
3. 특정 `updater` 이벤트가 과도하면: 해당 상태 흐름부터 줄이는 게 우선

---

## Ranked 화면 읽는 법 (실전)

### 0) 지금 보고 있는 화면이 뭔지부터

- 지금 화면은 `React DevTools Profiler > Ranked` 탭이다.
- 이 탭의 목적은 `이 커밋에서 어떤 컴포넌트가 시간을 많이 썼는지`를 순위로 보여주는 것이다.

### 1) 제일 먼저 봐야 할 것 (오른쪽 패널)

오른쪽 예시:

```text
Why did this render?
Rendered at:
5.9s for 28.4ms
```

- `5.9s`: 프로파일 시작 후 시점(언제 발생했는지)
- `28.4ms`: 이 커밋 1회 전체 시간

첫 판단 기준:

- `16ms 이하`: 60fps 기준 상대적으로 안전
- `20ms 초과`: 프레임 드랍 가능성
- `30ms 전후`: 체감 끊김 가능성 높음

### 2) 그 다음 봐야 할 것 (왼쪽 Ranked 리스트)

왼쪽 예시:

```text
HomePlanner (6ms)
```

- 해석: 이 커밋에서 `HomePlanner`가 `6ms` 사용
- 핵심: 이 값은 전체가 아니라 `해당 커밋 내부 기여 시간`

### 3) 자주 생기는 질문

```text
커밋은 28.4ms인데 HomePlanner는 6ms밖에 안 쓰네?
```

- 이 질문이 핵심이고, 제대로 보고 있다는 신호다.

### 4) Ranked 리스트 보는 순서

1. 맨 위 컴포넌트를 먼저 본다 (`HomePlanner (6ms)`)
2. 아래 컴포넌트들을 본다

```text
motion.span (2.1ms)
WeekDateSelector (1.8ms)
AppShellPage (1.1ms)
...
```

3. 상위 항목을 더해도 커밋 총시간(예: 28.4ms)에 못 미치면 구조/전파성 비용을 의심한다.

### 5) 여기서 알 수 있는 사실

- `HomePlanner가 느리다`가 아니라 `커밋 자체가 무겁다`일 수 있다.
- 이 둘은 다른 문제다.

### 6) 렌더 문제 판단 공식

1. 단일 컴포넌트 병목

```text
HomePlanner (22ms)
```

- 컴포넌트 자체 최적화 이슈 가능성

2. 커밋 병목 (현재 케이스)

```text
커밋: 28ms
컴포넌트 최대: 6ms
```

- 렌더 전파/구조 이슈 가능성

### 7) 오른쪽 Timeline(여러 `Rendered at`)이 많은 이유

예시:

```text
6s for 6ms
6s for 6.1ms
6s for 11.3ms
6.1s for 11ms
...
```

- 비슷한 시점에 유사한 렌더가 연속 발생했다는 뜻
- 즉, 한 번 느린 것보다 `짧은 렌더의 반복` 패턴을 의심

### 8) 렌더가 많은지 확인하는 법

- 총 커밋 수: `66`
- `HomePlanner` updater: `36회`

해석:

- 1회가 6ms여도 반복 횟수가 많으면 체감 지연이 생길 수 있다.

### 9) 이 화면 하나로 확실히 말할 수 있는 것

확실한 사실:

- `HomePlanner`는 단일 렌더 기준 극단적으로 느린 컴포넌트는 아님
- 한 번 렌더는 대체로 정상 범위
- 문제는 커밋 빈도/반복 가능성

이 화면만으로는 모르는 것:

- 정확히 누가 반복을 트리거하는지
- 왜 그 트리거가 연쇄되는지

이건 `Flamegraph`, `schedulingEvents`, updater 분석으로 이어서 본다.

### 10) 최소 핵심 요약

- 렌더가 느린지 볼 때는 `컴포넌트 ms`만 보지 않고 `커밋 ms + 커밋 횟수`를 같이 본다.

---

## 오른쪽 패널 해석 (헷갈림 방지)

### 1) 문장 하나로 정확히 말하면

- `5.9s for 28.4ms`는
- `프로파일 시작 후 5.9초 시점에 발생한 커밋 1회가 총 28.4ms 걸렸다`는 뜻이다.
- 즉 `컴포넌트 1개 시간`이 아니라 `커밋 전체 시간`이다.

### 2) 꼭 구분해야 하는 3개 개념

1. `Render`: 개별 컴포넌트 함수 실행 시간
2. `Commit`: 여러 render 결과를 DOM에 반영하는 1회 사이클
3. Profiler 기본 단위: 컴포넌트가 아니라 `커밋`

### 3) Durations 패널을 읽는 법

예시:

```text
Committed at: 5.9s
Render: 28.4ms
Layout effects: 0.7ms
Passive effects: 14.7ms
```

- 위 값은 모두 `하나의 커밋` 정보다.
- 여기에는 `HomePlanner 단독 시간`이 직접 나오지 않는다.

### 4) `Rendered at` 리스트의 정체

예시:

```text
Rendered at:
5.9s for 28.4ms
6s for 6ms
6s for 6.1ms
...
```

- 이 리스트는 `현재 선택한 컴포넌트`가 포함된 커밋 이력이다.
- 전체 앱 커밋 목록이 아니라 `해당 컴포넌트 참여 커밋`만 표시된다.

### 5) 한 줄 해석 공식

`6s for 11.3ms` 해석:

- `6초 시점에 발생한 커밋 1회`
- `해당 커밋 총시간은 11.3ms`
- `선택한 컴포넌트가 그 커밋에 포함되어 있었다`

주의:

- `11.3ms = HomePlanner 시간`이 아니다.
- `11.3ms = 커밋 전체 시간`이다.

### 6) 왼쪽 Ranked와의 관계

왼쪽 Ranked:

```text
HomePlanner (6ms)
motion.span (2.1ms)
WeekDateSelector (1.8ms)
```

- 의미: `지금 선택한 커밋` 안에서 컴포넌트별 render 기여 시간
- 정리 1: 오른쪽 `Rendered at` = 이 컴포넌트가 포함된 커밋 히스토리
- 정리 2: 왼쪽 `Ranked` = 선택된 커밋 1개를 컴포넌트별로 분해한 화면

### 7) 최소 체크 질문

- `28.4ms`가 컴포넌트 단독 시간이 아니라 커밋 전체 시간인지?
- `Rendered at`이 전체 앱 커밋이 아니라 선택 컴포넌트 커밋 이력인지?
- `Ranked`가 커밋 1개 기준 분해 화면인지?

위 3개가 `예`면 Ranked 해석은 정확하다.

---

## Commit 기준 정의 (문서용)

### 1) 정의

- `Commit`은 React가 render phase 계산 결과를 실제 화면 반영 단계(호스트 업데이트 + effect 반영)로 확정하는 1회 작업 단위다.
- React DevTools Profiler는 commit 기준으로 데이터를 기록한다.

### 2) 발생 조건

아래 흐름에서 commit이 만들어진다.

```text
state/props/context 변경
  -> render phase 실행
    -> 반영할 업데이트 확정
      -> commit phase 실행
```

- 핵심: `setState 호출` 자체가 commit은 아니다.
- render만 일어나고 반영 단계까지 가지 않으면 commit으로 기록되지 않는다.

### 3) Render와 Commit 관계

- `Render`: 컴포넌트 함수 실행, JSX 계산, hooks 계산
- `Commit`: render 결과를 실제 반영하는 단계
- 요약: render는 계산, commit은 반영

### 4) state 변경과 commit 관계

- `setState` 호출 -> 바로 commit 아님
- render 실행 -> commit 아님
- 반영 단계(commit phase) 실행 -> commit 기록

### 5) 예시

예시 A. Controlled input

```tsx
const [value, setValue] = useState("");
<input
  value={value}
  onChange={(e) => setValue(e.target.value)}
/>;
```

- 입력 1회마다 보통 commit 1회가 발생한다.

예시 B. DOM에 직접 쓰이지 않는 state

```tsx
const [count, setCount] = useState(0);
<button onClick={() => setCount((c) => c + 1)}>Click</button>;
```

- state는 바뀌어도 화면 반영 경로가 없으면 commit 영향이 매우 작거나 없을 수 있다.

### 6) 예외/주의사항

- commit은 꼭 “큰 DOM 변경”이 있어야만 의미가 생기는 것은 아니다.
- Host mutation이 작아도 effect/ref 업데이트 반영으로 commit이 기록될 수 있다.
- 개발 모드(Strict Mode)에서는 렌더/효과 호출 패턴이 실제 운영 모드와 다를 수 있다.

### 7) 오해 방지

- `state 변경 횟수` != `commit 수`
- `render 호출 횟수` != `commit 수`
- `commit duration`이 크다고 곧바로 단일 컴포넌트 병목이라고 단정하면 안 된다.

### 8) 요약 문장

- React Profiler는 render가 아니라 commit 단위를 기준으로 본다.
- commit은 “상태 변경 이벤트”가 아니라 “반영 단계가 실행된 순간”으로 해석한다.

---

## 구조개선 전후 측정

- 별도 문서: [HomePlanner 구조개선 전후 측정 기준](homeplanner-structural-improvement-measurement)

---

## 참고 문서

- [react docs : react 프로파일러 소개](https://legacy.reactjs.org/blog/2018/09/10/introducing-the-react-profiler.html?utm_source=chatgpt.com#profiling-an-application)
