# POC Closure

> 작성일: 2026-04-27
> 기준 코드베이스: `pipeline-lite-poc`
> 목적: PoC 스프린트 종료 범위와 후속 이관 범위를 명확히 고정

---

## 1. 종료 판정

이 PoC는 **Sprint 10-1 기준으로 종료**한다.

- 완료로 인정하는 범위: `SPRINT_FINAL_REPORT` ~ `SPRINT10_1_FINAL_REPORT`
- 최종 기준선: Kueue admission pressure 관찰까지 확인
- 판정: **PoC closed**

이번 종료 판단은 "더 만들지 말고, 검증 자산을 닫는다"는 결정이다.
남아 있던 후보 중 일부는 마무리 실험이 아니라 제품화 단계 설계/구현으로 성격이 바뀌었다.

---

## 2. 이번에 닫는 범위

현재 코드베이스에서 검증 완료로 고정하는 main path:

`RunGate -> dag-go -> SpawnerNode -> BoundedDriver -> K8s Job`

이 경로에 대해 아래 항목은 충분히 검증되었다.

- end-to-end DAG 실행
- fan-out / collect
- fast-fail 전파
- executionClass -> Kueue queue 라우팅
- shared PVC handoff
- Kueue pending / admission pressure 관찰
- operational 시나리오(timeout, pending, rerun)

---

## 3. 종료 시 제외하는 항목

아래 항목은 이번 PoC 종료 범위에서 제외한다.

### 3.1 Sprint 10-2 후보 중 제외

- `XCLAIM 자동 복구`
- `N=10 burst`
- Redis Streams 전제의 reclaim / recovery 의미론

### 3.2 조건부 제외

- `--concurrent-runs + --fail`

이 항목은 Redis Streams ingress의 PEL 의미론 검증 성격이 강하다.
현재 종료 기준 main path는 Redis Streams 비의존 경로를 중심으로 닫는다.

---

## 4. 제외 이유

### 4.1 `XCLAIM 자동 복구`

이 항목은 Redis Streams consumer group 기능(`XPENDING`, `XCLAIM`, `XACK`)에 속한다.
즉, queue primitive 자체보다도 다음 계층이 함께 정리되어야 한다.

- dispatcher reclaim 시점 정책
- reclaim 후 재실행 정책
- RunStore / RunGate와의 idempotency 계약

따라서 이 작업은 "마지막 PoC 실험"이 아니라 제품화 단계의 recovery semantics 설계에 가깝다.

### 4.2 `N=10 burst`

이 항목은 현재 baseline을 뒤집는 질문보다 확장 실험 성격이 강하다.
PoC 종료를 위해 필수적인 추가 증거로 보지 않는다.

### 4.3 `--concurrent-runs + --fail`

의미는 있으나, 종료를 위해 반드시 닫아야 하는 핵심 공백은 아니다.
필요 시 후속 Redis ingress 검증 묶음으로 이관한다.

---

## 5. 후속 이관 범위

남은 큰 작업은 개별 스프린트 연장이 아니라 제품화 단계로 넘긴다.

### Stage 1. 실행 경계와 운영 의미론 확정

- `RunStore` 상태 머신 확정
- duplicate submit / rerun / cancel / retry eligibility 정의
- `RunGate` 정책 계층 강화
- `JsonRunStore` local-only 명시

### Stage 2. Pipeline spec -> execution plan 계층 추가

- spec struct / parser / validation
- spec -> DAG compiler
- 하드코딩된 sample runner를 fixture/example로 재배치

### Stage 3. 복구 / 관측 / CI 자동화

- integration / redis ingress test 분리
- reclaim / pending / saturation 메트릭 노출
- crash recovery / cleanup / runbook 정리

상세 근거는 `PRODUCTIZATION_NEXT_STEPS.md`를 따른다.

---

## 6. 최종 결론

이 저장소의 PoC는 **Sprint 10-1에서 닫는 것이 가장 합리적**이다.

- 더 진행하면 "PoC 마무리"가 아니라 "제품화 backlog 착수"가 된다.
- 이미 확보한 검증 자산만으로도 구조적 go/no-go 판단은 충분하다.
- 남은 항목은 제품화 우선순위 문서로 넘기는 편이 설계상 깔끔하다.

따라서 이 저장소는 이제:

1. PoC 스프린트는 종료
2. 후속 구현은 제품화 단계로 이관
3. 추가 실험은 필요 시 별도 명시된 목적 아래 재개
