# [Domain] 도메인 허브 문서 템플릿

> 이 문서는 **[Domain] 도메인 단일 진입점(Hub)** 템플릿이다.  
> 기능 문서, 구조 기준, 구조 변경 결과, 페이지별 문서를 한 곳에서 탐색할 수 있도록 구성한다.

---

## 1. 도메인 개요 (WHAT)

- [Domain] 도메인이 담당하는 핵심 역할
- 포함 페이지:
  - [PageA]
  - [PageB]
  - [PageC]
- 공통으로 사용되는 상태/흐름 관리 원칙

관련 문서

- 도메인 개요 상세: `[domain]-overview.md`

---

## 2. 구조 기준 및 설계 원칙 (WHY / RULE)

> 도메인의 구조 기준/설계 원칙 문서만 연결한다.  
> 기능 설명/변경 이력은 포함하지 않는다.

- 도메인 구조 기준: `[domain]-architecture.md`
- 의존성/레이어 구조 맵: `[domain]-architecture-map.md`
- 도메인 타입/계약 정의: `[domain]-domain-type-definitions.md`
- FSD 경계 적용 사례(있을 경우): `[domain]-fsd-boundary-application.md`

---

## 3. 현재 구조 상태 (Architecture Snapshot)

> 현재 구조를 빠르게 파악하는 스냅샷 문서만 연결한다.

- 전체 구조 맵: `[domain]-architecture-map.md`
- 도메인 타입/계약 정의: `[domain]-domain-type-definitions.md`
- 페이지별 구조 스냅샷:
  - `[domain]-structure-[pageA].md`
  - `[domain]-structure-[pageB].md`
  - `[domain]-structure-[pageC].md`

---

## 4. 페이지별 기능 문서 (HOW)

### 4.1 [PageA]

- 페이지 개요: `[domain]-pages-[pageA]-overview.md`
- 기능/상태 규격: `[domain]-pages-[pageA]-spec.md`
- 변경 이력:
  - `[domain]-[pageA]-refactor.md`
  - `[domain]-[pageA]-optimization.md`

### 4.2 [PageB]

- 페이지 개요: `[domain]-pages-[pageB]-overview.md`
- 기능/상태 규격: `[domain]-pages-[pageB]-spec.md`

### 4.3 [PageC]

- 페이지 개요: `[domain]-pages-[pageC]-overview.md`
- 기능/상태 규격: `[domain]-pages-[pageC]-spec.md`

---

## 5. 트러블슈팅 모음

> 해당 도메인 기능을 구현/운영하면서 발생한 트러블슈팅 문서를 모아둔다.

- 주요 장애/이슈 기록: `[domain]-troubleshooting-*.md`
- 원인 분석/재현 기록: `[domain]-root-cause-*.md`
- 운영 대응 가이드: `[domain]-rollout-troubleshooting.md`

운영 원칙:

- 허브에는 링크와 한 줄 요약만 두고, 상세 분석/로그는 개별 트러블슈팅 문서에 작성한다.
- 증상/원인/재현/조치가 구분된 문서만 트러블슈팅 섹션에 연결한다.

---

## 6. 문서 운영 규칙

- 이 문서는 허브 역할만 수행한다(상세 내용 직접 작성 금지).
- 구조 기준 변경 시 `*-architecture.md` 우선 수정.
- 구조 리팩토링 산출물은 `*-structure-*.md` 또는 변경 이력 문서로 분리.
- 성능 수치/실험 결과는 `03. 성능 & 품질` 문서에서 관리하고 여기에는 링크만 둔다.

---

## 7. 문서 성격 요약

- 문서 유형: 도메인 허브
- 주요 목적: 도메인 문서 탐색 경로 제공
- 포함하지 않는 내용:
  - 성능 수치
  - 구현 상세 코드
  - PR diff 설명
