# PRODUCTIZATION_NEXT_STEPS

> 작성일: 2026-04-08
> 기준 코드베이스: `pipeline-lite-poc`
> 목적: PoC를 제품 개발 트랙으로 전환하기 위한 다음 단계, 기술 부채, 우선순위 TODO 정리

---

## 1. 현재 판단

이 코드베이스는 "제품"이라기보다 "제품 경계 검증용 PoC"로는 충분히 성공적이다.
특히 아래 경계는 재사용 가치가 높다.

- `cmd/* -> RunGate -> dag-go -> SpawnerNode -> BoundedDriver -> K8s`
- `RunStore` 기반 ingress 상태 추적
- `ExecutionClass -> Kueue queue-name` 매핑
- `observe` 패키지를 통한 stopped-state 분류

반대로 아직 제품화에 부족한 축도 명확하다.

- Pipeline spec를 받아 실행 계획으로 컴파일하는 계층이 없다.
- 재시도, 복구, 중복 제출 제어 등 운영 의미론이 얇다.
- 통합 검증이 build tag/manual cluster 의존이라 CI 신뢰도가 낮다.

이 문서는 이 격차를 메우기 위한 실제 순서를 제안한다.

---

## 2. 제품으로 키우기 위한 다음 3단계

### Stage 1. 실행 경계 고정과 운영 의미론 정리

목표:
- 현재 PoC의 핵심 경계(`RunGate`, `RunStore`, `SpawnerNode`, `BoundedDriver`)를 제품용 main path로 고정한다.
- "실행된다"에서 끝나지 않고 "중복/실패/중단/재개를 어떻게 다룰지"를 명시한다.

이번 단계에서 끝내야 할 것:
- `RunStore` 상태 머신을 제품 의미론으로 확정한다.
- run idempotency 정책을 정한다.
- job naming / handle / cancel / rerun 정책을 정한다.
- `RunGate`에서 admission, duplicate rejection, retry eligibility 판단 책임을 분리한다.
- `JsonRunStore`를 production store interface의 로컬 개발용 구현으로 격하한다.

완료 기준:
- 동일 run 재제출, 중복 submit, cancel, timeout, rerun의 기대 동작이 문서와 테스트로 고정된다.
- `cmd/*` 샘플 실행기들이 공통 실행 라이브러리 위로 정리된다.
- 운영자가 run 상태를 한 곳에서 추적할 수 있다.

왜 먼저 해야 하나:
- 지금은 실행 경로는 있으나 운영 의미론이 흩어져 있다.
- 이 상태에서 spec parser나 API를 올리면 나중에 의미론을 다시 갈아엎게 된다.

### Stage 2. Pipeline spec -> execution plan 계층 추가

목표:
- 현재 하드코딩된 `cmd/poc-pipeline`, `cmd/fanout`, `cmd/execclass` 스타일을 제품 입력으로 바꾼다.
- Pipeline-Lite 명세를 받아 검증하고, dag-go graph + RunSpec 집합으로 컴파일한다.

이번 단계에서 끝내야 할 것:
- `Pipeline` / `Node` / `dependsOn` / `executionClass` / `resourceProfile`용 Go struct 정의
- YAML/JSON parser와 validation 추가
- spec -> DAG compiler 추가
- `ExecutionClass`와 리소스 정책을 spec 중심으로 통합
- 현재 샘플 cmd는 fixture/spec example 실행기로 재배치

완료 기준:
- 하드코딩 없이 spec 파일 하나로 pipeline 실행 가능
- invalid DAG, cycle, unknown dependency, invalid executionClass를 사전에 차단
- 샘플 spec가 회귀 테스트 fixture로 사용됨

왜 두 번째인가:
- Stage 1 전에 spec를 올리면 입력만 많아지고 운영 의미론은 여전히 불안정하다.
- 먼저 실행 경계를 고정한 뒤 spec compiler를 붙여야 책임 분리가 깔끔하다.

### Stage 3. 복구/관측/CI 자동화

목표:
- "로컬에서 된다"를 "지속적으로 검증된다"로 바꾼다.
- Redis ingress, Kueue pending, scheduler unschedulable, retry/reclaim 경로를 자동 검증한다.

이번 단계에서 끝내야 할 것:
- integration test를 CI job으로 올린다.
- Redis build-tag 경로를 별도 검증 job으로 분리한다.
- run/event/log correlation 기준을 만든다.
- reclaim, pending backlog, inflight saturation을 메트릭으로 노출한다.
- 장애 복구 runbook과 cleanup 전략을 정리한다.

완료 기준:
- 기본 unit test + integration test + redis ingress test가 분리된 CI 단계로 돈다.
- 운영자가 queue congestion / Kueue pending / scheduler block / running / terminal 을 구분할 수 있다.
- 크래시 후 복구 시나리오가 재현 가능하고 문서화돼 있다.

왜 세 번째인가:
- CI와 관측은 중요하지만, Stage 1/2 없이 올리면 불안정한 설계를 자동화하는 꼴이 된다.

---

## 3. 파일 기준 기술 부채와 위험도 리뷰

### 높음

#### `pkg/store/json_run_store.go`

위험:
- 단일 JSON 파일 + 프로세스 내부 mutex 모델이라 멀티프로세스/멀티인스턴스 환경에서 안전하지 않다.
- 파일 단위 전체 rewrite라 run 수 증가 시 쓰기 비용과 잠금 시간이 커진다.
- durable-lite라는 의도는 맞지만 제품 저장소처럼 보이기 시작하면 위험하다.

영향:
- API 서버/dispatcher가 둘 이상 뜨는 순간 상태 일관성이 깨질 수 있다.
- 중복 admit, lost update, 파일 경합 문제로 이어질 수 있다.

판단:
- 유지하되 "local dev only"로 강등해야 한다.
- production store는 Postgres 또는 Redis+DB 조합으로 분리해야 한다.

#### `pkg/ingress/run_gate.go`

위험:
- ingress boundary는 잘 잡혔지만 정책 계층이 아직 없다.
- enqueue 이후 admitted/running 전환이 단순 직렬 호출이라 hold/resume/retry/admission rejection 같은 정책이 없다.
- `ErrAlreadyExists`를 실질적인 duplicate semantics로 승격하지 못하고 있다.

영향:
- 실제 API 계층을 붙이면 중복 제출, resume, replay의 의미가 모호해진다.
- 운영자가 "왜 안 돌고 있는지"는 보더라도 "다음에 무엇을 할지"가 정해지지 않는다.

판단:
- 제품화 시 가장 먼저 확장되어야 하는 파일이다.
- 단순 wrapper에서 admission orchestrator로 역할이 커질 가능성이 높다.

#### `pkg/queue/redis_streams.go`

위험:
- Redis ingress는 방향은 좋지만 run state와 queue state가 분리돼 있다.
- XACK/PEL/reclaim 의미론은 있으나, run store와 exactly-once/idempotency 계약이 명시되지 않았다.
- payload가 `RunID`, `CreatedAt` 수준이라 spec version, submitter identity, retry metadata가 없다.

영향:
- dispatcher 재시작, reclaim, duplicate consume 시 상태 중복 반영 가능성이 남는다.
- queue는 durable한데 state 의미론은 별도로 놀 수 있다.

판단:
- 제품 ingress 후보로 볼 수는 있지만, store와의 계약을 먼저 정해야 한다.

### 중간

#### `cmd/poc-pipeline/main.go`

위험:
- 핵심 검증 경로지만 spec 기반이 아니라 하드코딩된 runner다.
- `runID`, mount path, PVC layout, queue label, resource profile이 코드에 박혀 있다.
- `bootstrapRecovery`는 관측용 로그에 가깝고 실제 recovery orchestration은 없다.

영향:
- 샘플이 늘수록 cmd 별 복제가 커진다.
- 제품 spec 컴파일러가 생기면 가장 먼저 대체될 가능성이 높다.

판단:
- 유지 가치는 높지만 제품 메인 경로로 남기면 안 된다.
- 나중에는 fixture/spec example runner로 내려야 한다.

#### `cmd/ingress/main.go`

위험:
- dispatcher 역할과 pipeline 실행 조립이 한 파일에 많이 섞여 있다.
- `--pipeline` 분기와 run execution function 선택이 코드 레벨 switch에 묶여 있다.
- consumer concurrency, ack semantics, pipeline routing이 별도 package로 추출되지 않았다.

영향:
- 실제 API/worker 분리 시 구조를 다시 쪼개야 한다.
- ingress worker가 늘어나면 설정/책임이 엉키기 쉽다.

판단:
- 제품화 전에 `queue consumer`, `run executor`, `pipeline registry`로 분해 필요하다.

#### `pkg/integration/kueue_observe_test.go`

위험:
- 통합 테스트가 가치 있는데 일부는 manual workaround 설명에 기대고 있다.
- `Unschedulable` 검증이 완전히 자동화되지 않았다.
- build tag + live cluster 의존이라 지속 검증이 약하다.

영향:
- 문서로는 이해되지만 회귀를 자동으로 못 잡는다.

판단:
- 제품화 전에 CI 가능한 클러스터 테스트로 끌어올려야 한다.

#### `pkg/adapter/execution_class.go`

위험:
- unknown value에서 panic 한다.
- queue 이름이 코드 상수로 박혀 있어 환경별 설정 분리가 어렵다.

영향:
- spec parser나 API 입력이 붙는 순간 잘못된 값 하나로 프로세스 전체가 죽을 수 있다.

판단:
- panic 대신 validation error를 반환해야 한다.
- 설정 주입형 매핑으로 바꾸는 것이 맞다.

### 낮음

#### `pkg/session/dag_session.go`

위험:
- 파일 자체가 위험하다기보다, 현재 main path 밖에 있는 실험 코드라는 점이 혼동을 만든다.
- dag-go와 readiness 책임이 겹치므로 제품 경로에 섞이면 곧바로 이중 orchestration 문제가 생긴다.

영향:
- 새 기여자가 이 경로를 production candidate로 오해할 수 있다.

판단:
- 남겨도 되지만 실험용이라는 신호를 더 강하게 줘야 한다.
- 아니면 `experimental/` 성격 디렉터리로 이동하는 것이 낫다.

#### `cmd/stress/*`

위험:
- 제품 코드라기보다 실험 harness인데 repo 안에서 비중이 커 보인다.

영향:
- 구조 이해가 늦어질 수 있지만 직접적인 제품 리스크는 낮다.

판단:
- 성능/용량 검증 자산으로 유지하되 제품 패키지와 경계를 더 분명히 하면 된다.

---

## 4. 실제로 손대야 할 우선순위 TODO

### P0. 제품 경계 확정

1. `RunStore`의 제품 계약 문서 작성
- 상태 전이, duplicate submit, rerun, cancel, retry eligibility 정의
- 대상 파일: `pkg/store/run_store.go`, `pkg/ingress/run_gate.go`

2. `RunGate`를 정책 가능한 admission 계층으로 확장
- duplicate rejection
- held/resume
- retryable vs terminal failure 구분
- 대상 파일: `pkg/ingress/run_gate.go`

3. `JsonRunStore`를 local-only 구현으로 명시
- README 및 문서에 production 아님을 더 강하게 표기
- 대상 파일: `pkg/store/json_run_store.go`, `README.md`

### P1. spec 기반 실행으로 전환

4. Pipeline-Lite Go struct와 parser 추가
- YAML/JSON 입력 파싱
- schema validation
- 대상 위치: 신규 `pkg/pipeline` 또는 `pkg/spec`

5. spec -> dag-go compiler 추가
- node 정의, dependsOn, executionClass, resources를 graph와 RunSpec로 변환
- 대상 위치: 신규 `pkg/pipeline/compile.go`

6. 하드코딩된 `cmd/*` pipeline을 fixture/example로 재정리
- `cmd/poc-pipeline`, `cmd/fanout`, `cmd/execclass` 의 직접 DAG 작성 축소
- 대상 파일: `cmd/poc-pipeline/main.go`, `cmd/fanout/main.go`, `cmd/execclass/main.go`

### P2. ingress/worker 구조 분리

7. Redis consumer와 pipeline executor 분리
- queue consume/ack
- run dispatch
- pipeline selection/registry
- 대상 파일: `cmd/ingress/main.go`, `pkg/queue/redis_streams.go`

8. queue payload 확장
- spec reference, submitter, retry count, created by, version 포함
- 대상 파일: `pkg/queue/redis_streams.go`

9. reclaim semantics와 run state 동기화 테스트 추가
- XCLAIM 후 중복 반영 방지
- crash recovery 시나리오 검증
- 대상 위치: `pkg/queue/*_test.go` 신규

### P3. 설정/안전성 정리

10. `ExecutionClass` panic 제거
- validation error 반환으로 전환
- queue mapping 설정화
- 대상 파일: `pkg/adapter/execution_class.go`

11. job naming/idempotency 정책 정리
- 동일 run 재실행 시 job name 충돌 방지
- logical run id와 physical attempt id 분리
- 영향 파일: spawner 쪽 job builder + poc 호출부

12. recovery bootstrap을 실제 동작으로 확장
- 현재는 recovered count log 수준
- startup 시 queued/held/running reconciliation 전략 필요
- 대상 파일: `cmd/poc-pipeline/main.go`, `cmd/stress/main.go`, 향후 공통 bootstrap 패키지

### P4. 테스트/CI/관측

13. integration test 자동화
- kind + Kueue 환경에서 `-tags integration` 실행
- 대상 파일: `pkg/integration/kueue_observe_test.go`, CI workflow 신규

14. Redis 경로 테스트 job 추가
- `-tags redis` 전용 테스트/시나리오 추가
- 대상 위치: `pkg/queue/*`, `cmd/ingress` 시나리오 테스트 신규

15. operator-facing observability 정리
- run 상태 조회 커맨드 또는 API
- queue pending / inflight / stop cause metrics 노출
- 대상 파일: `pkg/observe/pipeline_status.go`, 신규 CLI/API 패키지

---

## 5. 추천 실행 순서

주 단위로 자르면 아래 순서가 현실적이다.

### Iteration 1

- P0-1, P0-2, P3-10
- 결과물: 제품 의미론 초안 + admission 계약 + panic 제거

### Iteration 2

- P1-4, P1-5
- 결과물: spec parser + compiler 최소 버전

### Iteration 3

- P1-6, P2-7, P2-8
- 결과물: hardcoded cmd 축소 + ingress worker 구조 분리

### Iteration 4

- P2-9, P3-11, P3-12
- 결과물: reclaim/recovery/idempotency 강화

### Iteration 5

- P4-13, P4-14, P4-15
- 결과물: CI 자동화 + 운영 관측 가능성 정착

---

## 6. 최종 의견

이 코드베이스는 버릴 단계가 아니라 "정리해서 제품 트랙으로 올릴 단계"다.
다만 지금 당장 필요한 것은 기능 추가가 아니다.

우선순위는 아래 셋이다.

1. 실행 의미론을 고정한다.
2. 하드코딩된 pipeline을 spec 기반으로 바꾼다.
3. 복구/관측/통합검증을 자동화한다.

이 순서를 지키면 PoC 자산을 거의 그대로 살리면서 제품 코드로 전환할 수 있다.
이 순서를 건너뛰면 샘플 실행기만 늘고, 운영 의미론은 뒤늦게 다시 뜯어고치게 된다.
