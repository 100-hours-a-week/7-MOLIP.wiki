# Retro 좋아요/공개 토글 후 S3 이미지 재조회 트러블슈팅

상위 이슈: [#380](https://github.com/100-hours-a-week/7-team-temporary-fe/issues/380)

## 1. 문제 정의
회고 카드에서 `좋아요` 또는 `공개/비공개 토글`을 누를 때, 화면에서 바로 바뀌는 것처럼 보여도 내부적으로 리스트 쿼리가 즉시 다시 조회되었다.
이때 카드 이미지가 다시 로딩되면서 S3 요청이 반복되어, 스크롤 중 깜빡임/지연이 체감되는 상황이 발생했다.

## 2. 우려 지점 또는 가설
- 우려 1: mutation 성공 직후 `invalidateQueries`가 즉시 refetch를 호출해, 이미지 URL이 매번 다시 소비될 수 있다.
- 우려 2: 좋아요/토글 같은 "작은 상태 변경"에도 리스트 전체를 다시 가져오면 네트워크 비용이 과하다.
- 가설 1: `refetchType: "none"`으로 즉시 재조회만 막아도 불필요한 S3 재요청이 줄어든다.
- 가설 2: 낙관적 업데이트(로컬 상태 즉시 반영)와 조합하면 사용자 체감 속도를 유지할 수 있다.

## 3. 런타임 분석
1. 기존 흐름
- 좋아요/토글 성공
- `invalidateQueries(...)` 실행
- 활성 쿼리 즉시 refetch
- 리스트가 다시 계산되며 이미지 요청이 다시 발생

2. 변경 후 흐름
- 좋아요/토글 성공
- `invalidateQueries({ refetchType: "none" })` 실행
- 캐시는 stale로만 표시하고 즉시 refetch는 하지 않음
- 화면은 이미 로컬 상태(좋아요 수/토글 상태)로 반영되어 체감 지연이 줄어듦

3. 파일별 변경 포인트
- `src/entities/retro/model/useRetroLikeMutation.ts`
  - `myListAll`, `publicListAll` invalidation에 `refetchType: "none"` 추가
- `src/features/retro/ui/RetroListItemCard.tsx`
  - `useQueryClient` 추가
  - `useRetroVisibilityMutation`의 `invalidateKeys`를 빈 배열로 전달해서 `useApiMutation` 내부의 즉시 invalidation 차단
  - `onSuccess`에서 필요한 key만 직접 `invalidateQueries({ refetchType: "none" })`
  - `invalidateKeys` prop이 있으면 그 키 우선, 없으면 `myListAll/publicListAll` 기본값 사용

## 4. 기술적 근거
- React Query의 `invalidateQueries`는 기본적으로 활성 쿼리를 다시 가져오는 방향으로 동작한다.
- 이번 케이스는 "서버 정합성 즉시 강제"보다 "짧은 상호작용 반응성"이 중요하다.
- `refetchType: "none"`은 데이터 최신화 플래그(stale)는 남기면서 즉시 네트워크 요청은 지연할 수 있어, 상호작용 직후의 중복 요청을 줄이는 데 맞다.
- 좋아요는 이미 카드에서 로컬 상태(`isLiked`, `displayLikeCount`)를 선반영하고 실패 시 롤백하는 구조를 사용 중이므로, stale-only invalidation과 충돌하지 않는다.

### 보충 설명: `invalidateQueries`가 정확히 하는 일
- 한 줄 정의: "`이 캐시 데이터는 오래됐을 수 있으니 다시 확인 필요`라고 표시하는 동작"이다.
- 캐시를 즉시 삭제하는 함수는 아니다.
- 기본 동작에서는 먼저 해당 쿼리를 stale로 표시한다.
- 그리고 현재 활성(active)인 쿼리는 바로 재요청(refetch)될 수 있다.
- 그래서 토글/좋아요처럼 잦은 상호작용에서는 불필요한 재요청이 연달아 생길 수 있다.
- 이번 문서의 전략은 `invalidateQueries({ refetchType: \"none\" })`으로 stale 표시는 하되, 즉시 재조회는 막는 방식이다.

## 5. 결론 및 설계 결정
이번 변경은 "S3 캐싱만으로 해결"보다 "refetch 트리거 제어 + 낙관적 UI"를 우선 선택했다.

- 선택 1: 즉시 refetch를 막고(stale-only), 필요 시점에만 조회한다.
- 선택 2: 사용자 입력 직후는 로컬 상태로 먼저 반영한다.
- 선택 3: visibility는 공통 훅 자동 invalidation 대신 호출부에서 범위를 명시적으로 제어한다.

즉, 정리하면 다음과 같다.
- "이미지를 다시 받지 않게" 하려면: 불필요한 재조회 트리거를 먼저 줄여야 한다.
- "클릭 반응을 빠르게" 하려면: 낙관적 업데이트를 유지해야 한다.
- 두 전략은 대체 관계가 아니라 같이 쓰는 관계이다.

## 6. 리스크 및 고려사항
- 리스크 1: 즉시 refetch를 막았기 때문에, 다른 화면/탭에서 본 데이터와 짧은 시간 불일치가 생길 수 있다.
- 리스크 2: 낙관적 업데이트 실패 시 롤백 누락이 있으면 UI와 서버 상태가 어긋날 수 있다.
- 리스크 3: invalidation key가 누락되면 일부 화면은 stale 표시만 되고 갱신 트리거가 약해질 수 있다.

완화 전략
- 좋아요/토글 실패 시 롤백과 에러 토스트를 반드시 유지한다.
- `invalidateKeys` 기본값(`myListAll`, `publicListAll`)을 유지해 갱신 누락을 방지한다.
- 회귀 검증 시나리오(좋아요 연타, 토글 반복, 목록↔상세 이동)를 `#378`, `#380` 기준으로 같이 점검한다.

## 7. 최종 요약
이번 수정은 "캐시를 버리는 방식"이 아니라 "캐시는 stale로 표시하되, 당장 다시 가져오지 않는 방식"으로 바뀐 것이다.
그래서 좋아요/공개 토글 직후에 발생하던 리스트 재조회와 S3 이미지 재요청을 줄이고, 사용자 입장에서는 버튼 반응이 더 즉각적으로 느껴지게 만든 변경이다.
