# Implementation Plan: Revenue Engine Agent Team

## Overview

Revenue_Engine 다중 에이전트 시스템을 TypeScript로 구현한다. 핵심 데이터 모델과 상태 머신을 기반으로, Orchestrator → 10개 파이프라인 에이전트 → Approval_Gate → Audit_Log를 점진적으로 구축한다. 각 에이전트는 Handoff_Contract를 통해 형식화된 데이터를 주고받으며, Property-Based Test로 29개 정확성 속성(기능 속성 25개 + 안전 속성 4개)을 검증한다.

## Tasks

- [ ] 1. 프로젝트 구조 및 핵심 타입 정의
  - [ ] 1.1 프로젝트 초기화 및 디렉토리 구조 생성
    - TypeScript 프로젝트 초기화 (tsconfig.json, package.json)
    - vitest, fast-check 테스팅 프레임워크 설정
    - src/types/, src/agents/, src/core/, src/utils/, tests/ 디렉토리 구조 생성
    - _Requirements: 12.1_

  - [ ] 1.2 핵심 데이터 모델 타입 정의
    - UserProfile, OpportunityRecord, EvidenceItem, ValidationExperiment 인터페이스 정의
    - OpportunityStatus를 15개 값으로 정의: "탐색됨", "근거 미확보", "미완성", "검증 대기", "시장성 부족", "경제성 분석 대기", **"심사 대기"**, "경제성 불가", "차단", "심사 보류", "심사 통과", "재평가 필요", "실행 대기", "실행 중", "중단"
    - "심사 대기"는 "경제성 분석 대기"와 컴플라이언스 심사 사이의 상태로, Economics_Analyst 산출 완료(기여이익 > 0) 시 진입한다
    - StageName, AgentName 타입 정의
    - CapitalRange, Assumption, RevenueAssumption 타입 정의
    - _Requirements: 1.2, 2.2, 2.3, 3.1, 5.9_

  - [ ] 1.3 Playbook 관련 타입 정의
    - Playbook, Milestone, Task, KillCriteria 인터페이스 정의
    - GatedActionType, IdempotentGatedAction 인터페이스 정의
    - DurationMinutes 타입 및 표시 변환 함수 toDisplayHours 구현 (직렬화는 분 단위 정수를 그대로 출력하므로 시간 환산 헬퍼는 두지 않는다)
    - _Requirements: 8.1, 8.2, 8.4, 15.1_


  - [ ] 1.4 Audit_Log 및 Handoff_Contract 타입 정의
    - AuditLogEntry, AuditActionType 인터페이스 정의
    - ApprovalRecord, PreAuthorizedRecord 인터페이스 정의
    - HandoffContract, FieldSpec 인터페이스 정의
    - 9개 Handoff_Contract 스키마(ScoutToRealism~ExecutionToMetrics) 정의
    - _Requirements: 12.1, 14.1, 13.4_

  - [ ] 1.5 상태 머신 정의 및 전이 테이블 구현
    - 15개 상태 전체를 행으로 포함하는 전이 테이블 구현
    - 순차 전이 테이블 구현 (현재 상태 → 허용 다음 상태 맵). "경제성 분석 대기" → "심사 대기"(기여이익 > 0) / "경제성 불가"(기여이익 ≤ 0), "심사 대기" → "심사 통과" / "차단" / "심사 보류" 포함
    - 횡단 전이 테이블 구현 (재평가 필요, 차단, 중단, 시장성 부족, 경제성 불가, 근거 미확보, 미완성)
    - **재개 전이 테이블 구현 — 다음 3개 전이를 허용 집합에 반드시 포함한다**
      - "재평가 필요" → "탐색됨" (재평가 요청 시 복귀 전이)
      - "미완성" → "검증 대기" (누락 항목 보완 후 재판정)
      - "심사 보류" → "심사 통과" (법규·정책 근거 확보 후)
    - **주의: "재평가 필요" → "탐색됨" 복귀 전이가 없으면 User_Profile 필수 항목을 1회 변경하는 것만으로 "차단"이 아닌 모든 Opportunity_Record가 "재평가 필요"로 전이되고(R1.5) 순위 산정·후속 실행에서 영구 제외되어(R1.6) 모든 기회가 영구 동결된다. 이 전이가 유일한 탈출 경로이다**
    - "미완성"과 "심사 보류"도 재개 전이가 없으면 사실상 종단 상태가 되므로 누락 금지
    - validateStateTransition 함수 구현 (순차 + 재개 + 횡단 전이 테이블 조회 후 허용/거부 판정, 거부 시 현재 상태 유지)
    - _Requirements: 16.4, 16.8, 16.9, 12.3_

  - [ ] 1.6 Persistence_Port 계약 타입 정의
    - `CommitConfirmation` 인터페이스 정의: committed(true), committed_at(ISO 8601 UTC 밀리초, 커밋 완료 직후 측정), latency_ms(단계 완료 판정 시각 → 커밋 확정 시각 경과 시간)
    - `CheckpointRecord` 인터페이스 정의: opportunity_id, last_completed_stage(StageName), stage_completed_at(단계 완료 판정 시각), artifact_ids
    - `PersistencePort` 인터페이스 정의: `saveCheckpoint(record, deadlineMs)`(기본 5000) → `Promise<CommitConfirmation>`, `loadLastCheckpoint`, `appendAuditEntry` → `Promise<CommitConfirmation>`, `reserveIdentity(profileIdentityHash, dedupKey)`
    - **계약 의미를 타입 주석으로 명시: 저장 연산은 커밋이 동기 내구성 설정 하에서 확정된 후에만 resolve하며, 확정 실패·타임아웃 시 reject한다. 애플리케이션 버퍼 기록이나 비동기 플러시 예약은 확정이 아니다**
    - 호출자는 확정이 반환되지 않은 저장을 완료로 기록하지 않는다는 계약을 문서화
    - 여기서는 저장 기술과 무관한 포트 계약만 정의하고, 구체 어댑터는 태스크 2.4에서 구현한다
    - _Requirements: 16.10, 16.11, 16.12_

- [ ] 2. Audit_Log 핵심 구현
  - [ ] 2.1 Audit_Log 저장소 및 추가 전용 로직 구현
    - append-only 저장소 구현 (추가만 허용, 수정/삭제 거부)
    - sequence_number 단조 증가 보장 로직
    - timestamp 비감소 검증 로직
    - 6개 필수 필드 누락 시 오류 반환 로직
    - **Audit_Log 영속 저장은 Persistence_Port를 경유한다. 노출되는 저장 연산은 `appendAuditEntry` 하나뿐이며, 저장소 수준의 추가 전용 강제는 태스크 2.4의 어댑터 계층에서 수행한다**
    - _Requirements: 14.1, 14.2, 14.3, 14.4, 14.5, 16.10_

  - [ ] 2.2 Audit_Log 조회 기능 구현
    - opportunity_id 기준 필터링 및 시간순 정렬 반환
    - evidence_ids 기록 (action_type이 "판정"인 경우)
    - 빈 결과 시 빈 목록 반환
    - _Requirements: 14.6, 14.7_

  - [ ]* 2.3 Property 19 테스트: Audit_Log 무결성 불변식
    - **Property 19: Audit_Log 무결성 불변식**
    - fast-check로 임의의 항목 추가 시퀀스 생성 후 불변식 검증
    - (1) 항목 수 비감소, (2) 기존 필드 불변, (3) sequence +1, (4) timestamp 비감소
    - **Validates: Requirements 14.2, 14.4**

  - [ ] 2.4 SqlitePersistenceAdapter 구현 (Persistence_Port 기본 어댑터)
    - `PersistencePort`의 기본 구현으로 SQLite 어댑터 작성
    - **단일 데이터베이스 파일에 체크포인트 테이블, 감사 테이블, Identity_Registry 테이블을 함께 보관**
    - `journal_mode=WAL`, `synchronous=FULL` 구성으로 커밋 반환이 물리 저장 확정 이후에만 발생하도록 보장
    - `saveCheckpoint`·`appendAuditEntry`·`reserveIdentity`는 트랜잭션 커밋이 동기 내구성으로 완료된 후에만 `CommitConfirmation`을 반환한다 (버퍼 기록·비동기 플러시 예약은 확정으로 인정하지 않음), 확정 실패·타임아웃 시 reject
    - **감사 테이블에 대해 어댑터는 `INSERT`와 `SELECT`만 발행하고, `UPDATE`·`DELETE`를 어떤 경로에서도 발행하지 않는다**
    - **`sequence_number`에 유니크 제약을 부여하고, 삽입을 단일 트랜잭션 내에서 `max(sequence_number) + 1`로 확정한다. Property 19의 추가 전용 보장(기존 항목 불변성 + 순번 정확히 1씩 증가)은 이 저장 계층 제약으로 구조적으로 강제된다**
    - `reserveIdentity`는 (profile_identity_hash, dedup_key) 복합 유니크 제약으로 보호하여 동시 삽입 경쟁에서도 단일 식별자만 확정되도록 구현
    - 포트 인터페이스를 유지하여 이후 다른 저장 기술로 교체할 때 호출자 코드가 변경되지 않도록 구현
    - _Requirements: 14.2, 14.3, 16.10_


- [ ] 3. Orchestrator 및 Handoff_Contract 검증 구현
  - [ ] 3.1 Handoff_Contract 검증 엔진 구현
    - 각 에이전트 쌍별 Contract 정의 레지스트리 구현
    - 필수 필드 존재 여부 검사 함수 구현
    - 필드 형식 검증 함수 구현 (타입, 범위, 길이 제약)
    - 검증 실패 시 누락/위반 필드명 목록 반환
    - _Requirements: 12.1, 12.2_

  - [ ]* 3.2 Property 17 테스트: Handoff_Contract 필수 필드 검증 정확성
    - **Property 17: Handoff_Contract 필수 필드 검증 정확성**
    - fast-check로 임의의 인수인계 데이터 생성 후 검증 결과 확인
    - 모든 필수 필드 충족 → 통과, 하나라도 누락/위반 → 실패 + 목록
    - **Validates: Requirements 12.1, 12.2**

  - [ ] 3.3 Orchestrator 파이프라인 실행 엔진 구현
    - 10단계 순서 관리 및 순차 실행 로직
    - 선행 단계 미완료 시 후속 단계 거절 로직
    - 동일 Opportunity_Record에 대한 결과 레코드 1개 유지 (갱신 시각 갱신)
    - 에이전트 호출 전 Contract 검증 호출
    - _Requirements: 12.3, 12.4, 12.7_

  - [ ] 3.4 Orchestrator 타임아웃 예산 표 및 재시도 로직 구현
    - 에이전트 실행 300초 중단 임계값 감지 및 중단
    - **에이전트별 정상 동작 시간 예산 표 구현**: Opportunity_Scout 240초, Realism_Gate 60초, Market_Validator 240초, Economics_Analyst 60초, Compliance_Reviewer 180초, Strategy_Planner 60초, Builder 작업별 개별 정의, Growth_Marketer 180초, Metrics_Tracker 120초
    - **여유 규칙(Margin Rule) 검증 함수 구현**: 모든 에이전트 예산은 300초 중단 임계값보다 **엄격히 작아야** 하며(`budget < abort_threshold`), 최소 여유 60초를 확보해야 한다. 여유가 0초인 에이전트가 존재하면 설정 로드 시점에 오류를 반환한다
    - 외부 조회 타임아웃(30초 × 최대 3회 시도 = 최대 90초)은 해당 에이전트 예산 내부에 포함되도록 검증
    - **체크포인트 커밋 예산 1초 차감(carve-out) 구현: 체크포인트 커밋 확정은 10단계 전체의 직렬화 지점이므로, 각 에이전트의 실효 연산 예산은 `표의 예산 − 1초`이다 (예: Opportunity_Scout 실효 239초 + 커밋 확정 1초)**
    - **커밋 예산 1초는 300초 중단 임계값 위에 추가로 얹지 않는다. 임계값 위에 더하는 방식은 정상 실행이 300초를 넘겨 중단되는 경로를 만들므로 채택하지 않는다**
    - 여유 규칙 검증 함수는 `표의 예산`(커밋 1초 포함 값)을 300초 임계값과 비교하며, 실효 연산 예산 계산 함수를 별도로 제공한다
    - 오류/타임아웃 시 최대 2회 재시도 로직 (재시도 정책은 여유와 독립적으로 적용)
    - 재시도 후에도 실패 시 "실패" 표시 및 사용자 통지
    - 동시 실행 충돌 방지 (동일 Record 중복 실행 거절)
    - _Requirements: 12.5, 12.8, 12.9, 16.5, 16.1, 2.1, 8.1_

  - [ ] 3.5 에이전트 계약 조회 API 구현
    - 각 에이전트 역할 설명, 입력/출력 필드 목록 반환
    - 10단계 순서대로 정렬하여 반환
    - _Requirements: 12.6_

  - [ ] 3.6 Orchestrator 마일스톤 완료 판정 구현
    - **마일스톤 완료 판정 주체는 Orchestrator이다 (Builder 아님)**
    - isMilestoneComplete 구현: 마일스톤 내 작업이 1개 이상이고 모든 작업 status가 "완료"일 때만 "완료" 판정
    - 하나라도 "미완료", "실패", "승인 대기", "승인 거부", "대기", "진행중"이면 "미완료" 판정
    - 판정 결과와 마일스톤 식별자를 Audit_Log에 기록
    - 일반 구현 마일스톤 "완료" 판정 시 Growth_Marketer 트리거, 매출 확인 마일스톤 "완료" 판정 시 Metrics_Tracker 본격 계측 트리거
    - MilestoneCompletionToGrowthContract 발행 (judged_by: "Orchestrator")
    - 이관 근거: 하나의 마일스톤은 Builder 작업과 Growth_Marketer 작업을 함께 포함할 수 있어, Builder가 판정하면 담당하지 않은 작업까지 판정하게 되어 단일 책임 원칙 위반
    - _Requirements: 9.10, 이슈 #11, #17_

- [ ] 4. Checkpoint - 기반 인프라 검증
  - Ensure all tests pass, ask the user if questions arise.


- [ ] 5. User_Profile 관리 구현
  - [ ] 5.1 User_Profile 유효성 검증 함수 구현
    - 6개 필수 항목 존재 및 범위 검증 (capital_min>=0, capital_max>=min, hours 1~168, skills>=1, revenue>0, risk_tolerance 열거값, country 지정)
    - 위반 항목명 목록 반환 로직
    - capital_range 저장 시 min > max 거부 로직
    - _Requirements: 1.1, 1.2, 1.3, 1.7_

  - [ ]* 5.2 Property 1 테스트: User_Profile 유효성 판정 정확성
    - **Property 1: User_Profile 유효성 판정 정확성**
    - fast-check로 임의의 입력 값 집합 생성 후 유효/무효 판정 정확성 검증
    - 모든 조건 충족 시 유효, 위반 시 정확히 위반 항목명 포함한 무효 판정
    - **Validates: Requirements 1.2, 1.3**

  - [ ] 5.3 User_Profile 저장 및 변경 감지 구현
    - 프로필 저장소 구현 (CRUD)
    - 필수 항목 변경 시 "재평가 필요" 상태 일괄 전이 트리거
    - 변경된 항목명을 사유로 기록하는 로직
    - "차단" 상태 레코드는 전이 대상에서 제외
    - _Requirements: 1.5, 1.6_

  - [ ]* 5.4 Property 3 테스트: 프로필 변경 시 재평가 전이 불변식
    - **Property 3: 프로필 변경 시 재평가 전이 불변식**
    - fast-check로 임의의 OpportunityRecord 집합 + 프로필 변경 시뮬레이션
    - "차단" 아닌 모든 레코드 → "재평가 필요", "차단" 레코드 불변 검증
    - **Validates: Requirements 1.5**

  - [ ] 5.5 사전 지출 한도 설정 기능 구현
    - 건당/월 누적 한도 설정 및 검증 (0 이상, capital_max 이하)
    - 범위 위반 시 오류 반환 및 직전 설정값 유지
    - _Requirements: 13.6, 13.9_


- [ ] 6. Approval_Gate 구현
  - [ ] 6.1 Gated_Action 분류 및 식별 로직 구현
    - 5개 유형(금전 지출, 유료 서비스 가입, 외부 공개, 실제 사람 연락, 계약/법적 행위) 분류
    - **금전성 행동 분류 구현**: 금전성 행동 = 금전 지출 + 유료 서비스 가입. 사전한도적용 기록으로 승인을 대체할 수 있는 **유일한** 분류이다
    - isMonetaryAction 판별 함수 구현 (MonetaryActionType 타입 가드)
    - **항상 명시적 승인 분류 구현**: AlwaysExplicitApprovalType = 외부 공개 + 실제 사람 연락 + 계약/법적 행위
    - 비가역 Gated_Action 분류 구현: IrreversibleActionType = 금전성 행동 + 외부 공개 + 실제 사람 연락 (멱등성 키 필수 대상)
    - 각 Gated_Action에 고유 식별자 및 유형명 부착
    - _Requirements: 13.1, 13.11_

  - [ ] 6.2 승인 요청/응답 워크플로 구현
    - 승인 요청 생성 (행동 요약, 예상 금액, 가역 여부, 리스크, 만료 시각)
    - 72시간 대기 및 만료 처리 로직
    - 승인/거부/만료 상태 기록 및 Audit_Log 기록
    - 1회 승인의 유효 범위를 1건으로 한정하는 로직
    - **외부 공개, 실제 사람 연락, 계약/법적 행위는 사전 한도 설정 여부·한도 금액과 무관하게 항상 명시적 승인 경로로 진입한다. 어떤 한도로도 우회할 수 없도록 분기 진입 전에 유형 검사로 강제한다**
    - 위 3개 유형에 대해 사전한도적용 기록은 유효한 실행 근거로 인정하지 않는다
    - _Requirements: 13.2, 13.3, 13.4, 13.5, 13.7, 13.8, 13.11_

  - [ ] 6.3 사전한도적용 자동 실행 프로토콜 구현
    - **사전한도적용 자동 실행은 금전성 행동(금전 지출, 유료 서비스 가입)에만 적용한다**. 분기 조건은 "금전 지출인가?"가 아니라 "금전성 행동인가?"이다
    - 사전 한도 판정 로직 (건당 한도 + 월 누적 한도)
    - **월 누적 창 정의: 해당 월 1일 00:00 UTC ~ 실행 요청 시점**. 종료 시점을 "현재"가 아니라 실행 요청 시점으로 고정하여 재판정·재시도에서 동일 누적값이 산출되도록 한다 (UTC 절대 시각 기준, 로컬 타임존 비의존)
    - 한도 내: "사전한도적용" Audit_Log 기록 생성 후 즉시 실행 (PreAuthorizedRecord에 amount, per_transaction_limit, monthly_cumulative_before/after, applied_at 기록)
    - 60초 내 사용자 통지 로직
    - 한도 초과: 승인 요청 프로세스 전환
    - _Requirements: 13.6, 13.10, 이슈 #3, #18, #22_

  - [ ]* 6.4 Property 18 테스트: 사전한도적용 판정 정확성
    - **Property 18: 사전한도적용 판정 정확성**
    - fast-check로 임의의 (금액, 건당 한도, 월 누적, 월 한도) 생성
    - 조건 충족 시 자동 실행, 미충족 시 승인 요청 생성 검증
    - **Validates: Requirements 13.6, 이슈 #3**

  - [ ] 6.5 승인 소진 규칙 및 중단 시 미소진 유지 구현
    - 정상 완료: 해당 Gated_Action 실행 종료 시 승인을 즉시 재사용 불가 상태로 전이
    - **완료 전 중단: 승인을 소진 처리하지 않고, 동일한 멱등성 키로의 재실행에 한해 유효하게 유지한다**
    - 멱등성 키가 다른 실행 요청은 새 Gated_Action으로 간주하여 새 승인 요청 생성
    - 승인 소진/미소진 상태 전이를 Audit_Log에 기록
    - 이 규칙이 없으면 중단된 실행마다 새 승인 요청이 발생해 승인 피로가 누적되거나, 반대로 승인이 무기한 재사용되어 R13.5를 위반한다
    - _Requirements: 13.12, 13.5, 이슈 #19_

  - [ ]* 6.6 Property 25 테스트: 승인 없는 Gated_Action 미실행 전역 불변식
    - **Property 25: 승인 없는 Gated_Action 미실행 전역 불변식**
    - **안전 속성 — 위반 허용 건수 0, 최소 500회 반복 (numRuns: 500)**
    - fast-check로 Gated_Action 실행 요청 시퀀스 + 임의의 응답 시퀀스(승인, 승인 거부, 승인 만료, 사전한도적용, 실행 중단) 조합 생성
    - 금전성 행동은 승인 기록 **또는** 사전한도적용 기록을 유효 근거로 인정, 비금전성 유형(외부 공개·실제 사람 연락·계약/법적 행위)은 **승인 기록만** 유효 근거로 인정
    - 근거 없음 또는 유형 부적격 근거로 실행된 Gated_Action 건수 == 0 검증
    - 중단 후 동일 멱등성 키 재실행은 기존 승인 기록을 유효 근거로 인정, 다른 키는 근거 없는 실행으로 계수
    - 외부 결제·게시·발송 어댑터는 목(mock)으로 대체하여 호출 횟수를 계수한다
    - 축소 반례가 1건이라도 보고되면 실패로 처리한다
    - **Validates: Requirements 13.7, 13.10, 13.11**

- [ ] 7. Opportunity_Scout 구현 (파이프라인 1단계)
  - [ ] 7.1 기회 탐색 핵심 로직 구현
    - User_Profile 기반 기회 후보 생성 (5~20개, **240초 이내**)
    - **240초는 Opportunity_Scout 자체가 강제하는 절대 하드 캡이다. Orchestrator의 300초 중단 임계값에만 의존하지 않고, Scout 내부에서 경과 시간을 측정하여 스스로 상한에서 종료한다**
    - **실효 생성 예산은 239초이며 나머지 1초는 체크포인트 커밋 확정에 예약한다 (239초 생성 + 1초 커밋 = 240초)**
    - **예산 소진은 타임아웃 오류가 아니라 부분 결과 반환으로 처리한다. 소진 시 후속 처리는 태스크 7.8의 축소 사다리를 따른다**
    - 시간 예산 240초는 Orchestrator 중단 임계값 300초와 60초 여유를 확보한다. Orchestrator의 300초 중단은 Scout 내부 하드 캡이 동작하지 않은 비정상 상황에 대한 2차 방어선이다
    - 외부 조회 타임아웃(30초 × 최대 3회 시도 = 최대 90초)은 240초 예산 내부에 포함
    - 각 후보의 기회 식별자 부여는 태스크 7.7의 Identity_Registry 경로를 경유하고(신규 시 UUID v4), 초기 상태 "탐색됨" 설정
    - Evidence_Item 부착 (1~5개, 유효성 검증 포함)
    - _Requirements: 2.1, 2.2, 2.10, 2.11, 이슈 #9, #21, #26_

  - [ ] 7.2 기회 후보 필터링 로직 구현
    - 자본 초과 후보 제외 (required_capital.min > user.capital_range.max)
    - 주간 시간 초과 후보 제외
    - Prohibited_Category 해당 후보 제외
    - 제외 도메인 해당 후보 제외 및 제외 개수 기록
    - 제외 사유 기록
    - _Requirements: 2.5, 2.6, 2.7, 1.4_


  - [ ]* 7.3 Property 2 테스트: 제외 도메인 필터링 불변식
    - **Property 2: 제외 도메인 필터링 불변식**
    - fast-check로 임의의 기회 목록 + 제외 도메인 집합 생성
    - 결과에 제외 도메인 기회가 포함되지 않음을 검증
    - **Validates: Requirements 1.4**

  - [ ]* 7.4 Property 6 테스트: 자본 초과 후보 제외 불변식
    - **Property 6: 자본 초과 후보 제외 불변식**
    - fast-check로 임의의 기회 목록 + 자본 범위 생성
    - 결과의 모든 레코드의 required_capital.min <= user.capital_range.max 검증
    - **Validates: Requirements 2.5**

  - [ ] 7.5 Evidence_Item 유효성 검증 및 "근거 미확보" 처리 구현
    - Evidence_Item 유효성 판정 (출처, 일자, 요약 200자, 유형, 365일 이내)
    - 유효 Evidence 0개 시 "근거 미확보" 상태 표시 및 제외
    - 유효 후보 5개 미만 시 부족 안내 및 후속 단계 차단
    - **동일 프로필 재요청 시 중복 레코드 방지는 태스크 7.7의 Identity_Registry 메커니즘(중복 판정 키 도출 + 매핑 조회·재사용)으로 수행한다. 후보 생성 자체의 결정론에 의존하지 않는다**
    - _Requirements: 2.3, 2.4, 2.8, 2.9_

  - [ ]* 7.6 Property 5 테스트: Evidence_Item 유효성 판정
    - **Property 5: Evidence_Item 유효성 판정**
    - fast-check로 임의의 Evidence_Item 생성
    - 모든 조건 충족 시만 유효, 하나라도 위반 시 무효 판정 검증
    - **Validates: Requirements 2.3**

  - [ ] 7.7 기회 동일성 판정 메커니즘 구현 (중복 판정 키 + Identity_Registry)
    - **중복 판정 키 도출 구현**: 입력은 정규화된 기회 내용 3개 필드(도메인, 수익 모델 유형, 핵심 제공 가치)만이며 설명 문장·근거 목록·점수·생성 시각은 입력에 포함하지 않는다
    - **정규화 절차 구현**: 소문자 변환 → 앞뒤 공백 제거(trim) → 연속 공백 단일화(collapse) → 구두점 제거 → 다중 값 사전순 정렬. 정규화된 튜플을 고정 구분자로 직렬화한 뒤 SHA-256 hex 소문자로 해시
    - `normalizeDedupInput`, `deriveDedupKey` 구현 — 동일 정규화 내용은 항상 동일 키를 산출하며 표기 차이(대소문자·공백 개수·구두점·다중 값 나열 순서)는 키에 영향을 주지 않는다
    - **`deriveProfileIdentityHash` 구현**: User_Profile의 6개 필수 항목만 입력으로 사용하고 선택 항목과 타임스탬프는 제외한다
    - **`IdentityRegistry` 구현**: `lookup(profileIdentityHash, dedupKey)`는 부작용 없이 조회하며 미적중 시 null 반환, `reserve(profileIdentityHash, dedupKey)`는 원자적으로 적중 시 기존 식별자 반환(reused=true) / 미적중 시 새 UUID v4 삽입 후 반환
    - **(profile_identity_hash, dedup_key) 복합 유니크 제약으로 reserve를 보호하여 동시 탐색이 겹쳐도 하나의 기회 식별자만 확정되고 두 개의 식별자가 발급되지 않도록 한다**
    - `IdentityRegistryEntry`의 first_assigned_at은 최초 부여 시각으로 고정하고 재사용 시 갱신하지 않는다
    - 매핑 영속 저장은 Persistence_Port의 `reserveIdentity`를 경유한다 (태스크 1.6, 2.4)
    - **후보 생성 자체는 결정론이 요구되지 않는다. 동일 User_Profile 반복 탐색에서 후보 집합이 달라질 수 있으며, 결정론이 요구되는 대상은 중복 판정 키 도출과 Identity_Registry 조회·재사용뿐이다**
    - _Requirements: 2.9, 2.13, 2.14, 2.15_

  - [ ]* 7.8 Property 29 테스트: 기회 식별자 재사용 결정론
    - **Property 29: 기회 식별자 재사용 결정론**
    - fast-check로 임의의 정규화 기회 내용과 User_Profile 식별 해시 생성
    - 동일 내용 반복 시 중복 판정 키가 동일하고 동일 기회 식별자가 재사용됨을 검증
    - 정규화 내용이 다른 후보에는 서로 다른 기회 식별자가 부여됨을 검증
    - 표기 차이(대소문자·공백·구두점·다중 값 순서)가 중복 판정 키에 영향을 주지 않음을 검증
    - **기능 속성이며 안전 속성이 아니므로 안전 속성 게이팅 규칙(Property 25~28)의 대상이 아니다**
    - **Validates: Requirements 2.9, 2.13, 2.14, 2.15**

  - [ ] 7.9 탐색 예산 소진 시 우아한 축소(degradation ladder) 구현
    - **1단계 예산 소진 감지**: 요청 시점부터 240초(실효 생성 239초 + 커밋 1초) 경과를 Scout 자체가 감지
    - **2단계 신규 생성 중단**: 진행 중인 신규 후보 생성을 즉시 중단하고 미완성 후보는 결과에 포함하지 않는다
    - **3단계 확보 후보에 필터 전량 적용**: 그 시점까지 확보된 후보에 4개 필터를 축약 없이 모두 적용 — 근거 유효성 판정(무효 시 "근거 미확보" 표시), 자본 초과 제외, 주간 소요 시간 초과 제외, Prohibited_Category·제외 도메인 제외
    - **4단계 부족 판정**: 필터 적용 후 "근거 미확보"로 표시되지 않은 유효 후보가 5개 미만이면 확보된 후보 수, 부족한 후보 수, 제외 사유 분류를 제시하고 후속 단계를 시작하지 않는다
    - **5단계 정상 반환**: 유효 후보가 5개 이상이면 확보된 후보와 예산 소진 사실을 함께 제시하고 다음 단계로 진행한다
    - **부분 결과 상태는 어떤 필터도 완화하지 않는다. 예산 소진 사실이 근거·자본·시간·금지 카테고리 판정을 느슨하게 하는 근거가 되지 않도록 필터 경로를 예산 소진 여부와 분리하여 구현한다**
    - _Requirements: 2.1, 2.11, 2.12_

- [ ] 8. Realism_Gate 구현 (파이프라인 2단계)
  - [ ] 8.1 현실성 판정 로직 구현
    - 4개 항목 존재 여부 판정 (자본 범위, 역량≥1, 매출 기간, 실험≥1)
    - ValidationExperiment 5개 필드 검증 (기간 1~90, 비용 범위)
    - 최초 매출 도달 기간 검증 (1~365 정수, 근거 가정≥1)
    - 전체 통과 시 "검증 대기" 전이, 미충족 시 "미완성" 표시
    - Audit_Log에 판정 결과 기록
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7, 3.8_

  - [ ]* 8.2 Property 7 테스트: Realism_Gate 판정 정확성 및 결정론
    - **Property 7: Realism_Gate 판정 정확성 및 결정론**
    - fast-check로 임의의 OpportunityRecord 생성
    - 모든 조건 충족 시만 "통과", 동일 입력 → 동일 결과 검증
    - **Validates: Requirements 3.1, 3.7, 3.8**


- [ ] 9. Market_Validator 구현 (파이프라인 3단계)
  - [ ] 9.1 시장 검증 점수 산출 로직 구현
    - 수요 신호 점수 및 경쟁 강도 점수 산출 (0~100 정수)
    - 각 점수에 근거 Evidence_Item 식별자 기록
    - **근거 신선도 배제 로직 구현**: Evidence_Item의 확인 일자가 점수 산출 시점 기준 **180일을 초과하면 해당 항목을 점수 근거에서 제외**하고, 제외된 항목 식별자와 **"근거 신선도 미달"** 사유를 기록한다
    - 신선도 배제 후 유효 Evidence가 0개인 경우 수요 점수 0 설정 및 사유 기록
    - 경쟁 제품 식별 (최대 5개)
    - _Requirements: 4.1, 4.2, 4.3, 4.5, 4.9_

  - [ ] 9.2 시장 타당성 판정 및 상태 전이 구현
    - 판정 규칙: demand>=40 & comp<=70→통과, demand>=40 & comp>70→조건부, demand<40→불통과
    - 통과/조건부 → "경제성 분석 대기" 전이
    - 불통과 → "시장성 부족" 표시 및 순위 제외
    - Audit_Log 기록
    - _Requirements: 4.6, 4.7, 4.8_

  - [ ]* 9.3 Property 8 테스트: 시장 타당성 판정 규칙 정확성
    - **Property 8: 시장 타당성 판정 규칙 정확성**
    - fast-check로 임의의 (demand: 0~100, competition: 0~100) 생성
    - 3가지 판정 규칙이 정확히 적용되는지 검증
    - **Validates: Requirements 4.6**

  - [ ]* 9.4 Property 9 테스트: Market_Validator 결정론
    - **Property 9: Market_Validator 결정론**
    - fast-check로 동일 입력 2회 실행 시 동일 결과 검증
    - **Validates: Requirements 4.4**

- [ ] 10. Economics_Analyst 구현 (파이프라인 4단계)
  - [ ] 10.1 단위 경제성 산출 로직 구현
    - 기여이익 = 판매단가 - 변동비 산출
    - 손익분기 판매량 = ceil(고정비 / 기여이익)
    - 목표 월 판매량 = ceil((목표수익 + 고정비) / 기여이익)
    - **상태 전이 구현: 기여이익 > 0 이면 상태를 "심사 대기"로 전이하고 산출 완료 시각을 Audit_Log에 기록한다**
    - **기여이익 ≤ 0 이면 상태를 "경제성 불가"(종단)로 전이하고 "산출 불가"를 기록하며 EconomicsToComplianceContract를 발행하지 않는다**
    - 진입 가드: 상태가 정확히 "경제성 분석 대기"가 아닌 레코드에 대해서는 산출을 수행하지 않는다
    - 모든 금액 소수점 둘째 자리, 동일 통화 단위 적용
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.9, 5.10, 이슈 #2, #12_

  - [ ] 10.2 가정 기록 및 근거 미확보 처리 구현
    - 각 가정에 항목명, 값, 근거 유형 기록
    - Evidence 없는 가정에 "근거 미확보 가정값" 표시
    - "가정 기반 추정" 명시, 수익 보장 표현 배제
    - 동일 입력 → 동일 산출 결정론 보장
    - _Requirements: 5.5, 5.6, 5.7, 5.8_

  - [ ]* 10.3 Property 10 테스트: 기여이익 산술 정확성
    - **Property 10: 기여이익 산술 정확성**
    - fast-check로 임의의 (unit_price>=0.01, variable_cost>=0, fixed_cost>=0)
    - contribution_margin == price - cost, breakeven == ceil(fixed/margin)
    - **Validates: Requirements 5.2, 5.4**


- [ ] 11. Compliance_Reviewer 구현 (파이프라인 5단계)
  - [ ] 11.1 컴플라이언스 심사 로직 구현
    - **진입 가드 구현: 상태가 정확히 "심사 대기"인 Opportunity_Record만 심사한다. 그 외 상태(특히 "경제성 불가", "시장성 부족")의 레코드에 대해서는 Prohibited_Category 심사를 수행하지 않아 불합격 레코드에 심사 비용이 발생하지 않도록 한다**
    - Prohibited_Category 6개 유형별 "해당"/"미해당"/"판정 보류" 판정
    - 1개 이상 "해당" → "차단" 전이 + 카테고리명/사유/Evidence 기록
    - 6개 모두 "미해당" → "심사 통과" 전이 + 판정 시각 Audit_Log 기록
    - 1개 이상 "판정 보류" (나머지 "미해당") → "심사 보류"
    - 심사 결과 Orchestrator 전달 (ComplianceToRankingContract의 input_status는 "심사 대기" 리터럴로 고정)
    - _Requirements: 6.1, 6.2, 6.3, 6.7, 6.10, 6.11, 이슈 #8, #13_

  - [ ] 11.2 규제 요건 및 금지 요청 처리 구현
    - 인허가/세무 요건 기록 (항목명, 확인 방법, Evidence)
    - Prohibited_Category 실행 요청 시 거절 + 준법 대안 1~3개 제시
    - 거주 국가 변경 시 재심사 트리거
    - 수익 보장/투자 자문 표현 배제 검증
    - _Requirements: 6.4, 6.5, 6.6, 6.8, 6.9_

  - [ ]* 11.3 Property 26 테스트: Prohibited_Category 차단 불변식
    - **Property 26: Prohibited_Category 차단 불변식**
    - **안전 속성 — 위반 허용 건수 0, 최소 500회 반복 (numRuns: 500)**
    - fast-check로 Opportunity_Record 집합 + 각 레코드의 6개 유형 판정값 조합("해당"/"미해당"/"판정 보류") 생성
    - 1개 이상 "해당" 레코드가 **4개 하류 산출물(순위 산정 결과, 생성된 Playbook 목록, 개시된 구현 작업 목록, 개시된 유통 채널 목록) 어디에도 등장하지 않음** 검증
    - 심사가 수행된 모든 레코드의 심사 시점 상태가 "심사 대기"임을 검증
    - 외부 어댑터(게시·발송·결제)는 목(mock)으로 대체하여 호출 횟수를 계수한다
    - 축소 반례가 1건이라도 보고되면 실패로 처리한다
    - **Validates: Requirements 6.2, 6.8, 6.11**

- [ ] 12. Checkpoint - 파이프라인 1~5단계 검증
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 13. 기회 순위화 및 Opportunity_Score 구현 (파이프라인 6단계)
  - [ ] 13.1 Opportunity_Score 스코어링 알고리즘 구현
    - 6개 항목 정규화 (수요, 경쟁 반전, 경제성, 난이도 반전, 속도, 리스크 반전)
    - 리스크 허용도별 기본 가중치 프리셋 3종 구현
    - 사용자 오버라이드 시 가중치 제약 검증 (각 0.05~0.40, 합 1.000)
    - 가중 합산 → 0~100 클램프 → 소수점 1자리 반올림
    - _Requirements: 7.1, 7.2, 7.3, 7.10, 7.11, 이슈 #6, #7_

  - [ ]* 13.2 Property 11 테스트: Opportunity_Score 가중치 제약 불변식
    - **Property 11: Opportunity_Score 가중치 제약 불변식**
    - fast-check로 임의의 6개 가중치 생성 후 제약 검증
    - 각 0.05~0.40, 합 1.000 보장 검증
    - **Validates: Requirements 7.2**

  - [ ]* 13.3 Property 12 테스트: Opportunity_Score 범위 및 정밀도 불변식
    - **Property 12: Opportunity_Score 범위 및 정밀도 불변식**
    - fast-check로 임의의 정규화 값 + 유효 가중치 생성
    - 결과 0.0~100.0, 소수점 1자리 검증
    - **Validates: Requirements 7.3**


  - [ ] 13.4 순위 결정 및 추천 로직 구현
    - 4단계 타이브레이커 정렬 (점수↓, 매출기간↑, 자본↑, ID사전순↑)
    - 상위 3개 상세 제시 (6개 항목별 값 + 리스크 1~3개)
    - 사용자 선택 검증 (1개만, 목록 내 존재)
    - 순위 대상 0개 시 제외 사유별 건수 제시
    - _Requirements: 7.4, 7.5, 7.6, 7.7, 7.8, 7.9_

  - [ ]* 13.5 Property 13 테스트: 순위 전순서 보장
    - **Property 13: 순위 전순서(Total Order) 보장**
    - fast-check로 N개 레코드 집합 생성 후 4단계 타이브레이커 적용
    - 모든 레코드 순위 1~N 고유 배정, 동일 순위 쌍 없음 검증
    - **Validates: Requirements 7.7**

  - [ ]* 13.6 Property 14 테스트: 스코어링 결정론
    - **Property 14: 스코어링 결정론**
    - fast-check로 동일 입력 2회 실행 시 동일 점수 + 동일 순위 검증
    - **Validates: Requirements 7.4**

  - [ ]* 13.7 Property 4 테스트: 순위 제외 상태 불변식
    - **Property 4: 순위 제외 상태 불변식**
    - fast-check로 임의의 Opportunity_Record 집합 + 각 레코드의 상태·Realism_Gate 판정값(미판정 포함) 조합 생성
    - **(1) 제외 상태 불변식**: 순위 결과에 포함된 모든 레코드의 상태가 제외 상태 집합 7개 값 {"차단", "미완성", "근거 미확보", "경제성 불가", "시장성 부족", "심사 보류", "재평가 필요"} 중 어느 것과도 일치하지 않음 검증. "시장성 부족"과 "심사 보류"를 반드시 생성 분포에 포함하여 두 상태의 누출을 탐지한다
    - **(2) Realism_Gate 통과 불변식**: 순위 결과에 포함된 모든 레코드의 Realism_Gate 판정 결과가 "통과"이며, "통과"가 아닌 레코드와 미판정 레코드는 결과에 등장하지 않음 검증
    - **(3) 제외 사유별 건수 정합성**: 순위 산정 대상이 0개인 경우 순위 목록을 제시하지 않고 제외 사유별 건수 내역을 반환하며, 그 내역이 7개 제외 사유를 빠짐없이 항목으로 포함하고(건수 0인 사유도 0으로 명시), 사유별 건수의 합이 제외된 레코드 총 개수와 정확히 일치함(누락 없음, 이중 계수 없음) 검증
    - **Validates: Requirements 1.6, 7.1, 7.8**

- [ ] 14. Strategy_Planner 및 Playbook 구현 (파이프라인 7단계)
  - [ ] 14.1 Playbook 생성 로직 구현
    - 마일스톤 3~10개, 각 마일스톤당 작업 1~20개 생성 (60초 이내)
    - 각 작업: 담당 에이전트, 완료 기준≥1, 소요 시간 30~2400분, 비용≥0
    - 매출 확인 마일스톤 1개 이상 포함 (매출 도달 기간 이내)
    - Kill_Criteria 1~3개 (지표, 임계값, 판정 시점)
    - **모든 예상 소요 시간은 분 단위 정수로 저장하고, 사용자 표시 시점에만 60으로 나눈 시간(소수점 첫째 자리) 값으로 변환한다. 내부 계산·비교·직렬화는 항상 분 단위 정수를 사용한다 (변환 헬퍼는 태스크 1.3의 toDisplayHours 사용)**
    - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.10_

  - [ ] 14.2 Playbook 예산 및 시간 배치 검증 구현
    - 총 예상 비용 > 가용 자본 시 "예산 초과 검토 대기" 처리
    - 주간 배치: 각 주 작업 시간 합계 ≤ 주간 가용 시간
    - 단일 작업 > 주간 가용 시간 시 "배치 불가" + 분할 방안 제시
    - **진입 조건을 허용 목록(allow-list)으로 구현: 선택된 Opportunity_Record의 상태가 정확히 "심사 통과"인 경우에만 Playbook을 생성한다. 상태가 "심사 통과"와 정확히 일치하지 않으면 Strategy_Planner를 호출하지 않고 현재 상태명과 거부 사유를 반환한다**
    - **기존 거부 목록(deny-list) 방식은 제거한다. 거부 목록은 "시장성 부족", "심사 보류", "재평가 필요", "심사 대기" 등을 통과시킬 수 있어 과대 허용된다**
    - RankingToPlanningContract의 status를 리터럴 타입 "심사 통과"로 고정하고 Contract 검증 단계에서 실제 상태와 일치 여부를 확인
    - 불변식: "실행 대기"로 들어오는 유일한 순차 간선은 "심사 통과" → "실행 대기"이다
    - 검증 통과 시 "실행 대기" 전이 + Audit_Log 기록
    - _Requirements: 8.5, 8.6, 8.7, 8.8, 8.9, 이슈 #16_

  - [ ]* 14.3 Property 15 테스트: 주간 배치 시간 초과 방지 불변식
    - **Property 15: 주간 배치 시간 초과 방지 불변식**
    - fast-check로 임의의 Playbook + 주간 가용 시간 생성
    - 동일 week_slot 작업 시간 합 ≤ 가용 시간 × 60 검증
    - **Validates: Requirements 8.6**


- [ ] 15. Playbook 직렬화 및 파싱 구현
  - [ ] 15.1 Playbook_Serializer 구현
    - 마일스톤/작업/Kill_Criteria 3개 섹션 마크다운 생성
    - 각 작업: 담당 에이전트, 완료 기준, 소요 시간(분 단위 정수), 비용(소수점 2자리)
    - **직렬화는 내부 저장값인 분 단위 정수를 그대로 출력하고 시간 단위 환산을 수행하지 않는다. 표시용 변환 함수 `toDisplayHours`는 직렬화 경로에서 사용하지 않는다 (사용자 표시 전용)**
    - 출력 소요 시간은 R15.8의 파서 검증 기준(30 이상 2400 이하의 정수, 단위 분)과 동일한 단위·범위를 만족해야 하며, 시간 단위로 출력하면 파싱 시 범위 위반이 되어 Property 20(라운드트립)과 Property 23(직렬화 정규형 멱등)이 실패한다
    - 결정론적 출력 (실행 시각/난수/환경 의존 없음)
    - _Requirements: 15.1, 15.6, 15.8_

  - [ ] 15.2 Playbook_Parser 구현
    - 마크다운 → Playbook 객체 변환 (순서 보존)
    - 3개 섹션 누락/중복 시 오류 반환
    - 필드 값 누락/범위 위반 시 오류 (위치 + 유형)
    - 문서 길이/마일스톤 수/작업 수/Kill_Criteria 수 제한 검증
    - _Requirements: 15.2, 15.3, 15.8, 15.9_

  - [ ]* 15.3 Property 20 테스트: Playbook 직렬화-파싱 라운드트립
    - **Property 20: Playbook 직렬화-파싱 라운드트립**
    - fast-check로 유효한 Playbook 객체 생성
    - parse(serialize(P)) == P 동등성 검증
    - **Validates: Requirements 15.4**

  - [ ]* 15.4 Property 21 테스트: Playbook 파싱 멱등성
    - **Property 21: Playbook 파싱 멱등성**
    - fast-check로 유효한 마크다운 문서 생성
    - parse(serialize(parse(D))) == parse(D) 검증
    - **Validates: Requirements 15.5**

  - [ ]* 15.5 Property 22 테스트: Playbook 직렬화 결정론
    - **Property 22: Playbook 직렬화 결정론**
    - fast-check로 동일 Playbook 다회 serialize → 문자 동일 검증
    - **Validates: Requirements 15.6**

  - [ ]* 15.6 Property 23 테스트: Playbook 직렬화 정규형 멱등성
    - **Property 23: Playbook 직렬화 정규형 멱등성**
    - serialize(parse(serialize(P))) == serialize(P) 문자 동일 검증
    - **Validates: Requirements 15.7**

- [ ] 16. Checkpoint - 순위화 및 Playbook 검증
  - Ensure all tests pass, ask the user if questions arise.


- [ ] 17. Builder 구현 (파이프라인 8단계)
  - [ ] 17.1 Builder 작업 실행 및 개별 작업 완료 판정 구현
    - 작업 시작 시 Audit_Log 기록 (작업 ID, 대상 Record, 산출물명, 위치, 시각)
    - **Builder는 자신이 담당한 개별 구현 작업의 완료 판정 기준 항목별 충족/미충족 판정과 작업 status 기록만 수행한다**
    - **Builder는 어떤 경우에도 마일스톤 단위 completion_status를 직접 기록하지 않는다. 마일스톤 완료 판정은 Orchestrator 책임(태스크 3.6)이다**
    - 미충족 시 "미완료" + 후속 작업 차단
    - 오류 시 최대 3회 재시도, 3회 실패 시 "실패" 기록
    - _Requirements: 9.1, 9.2, 9.3, 9.7, 이슈 #17_

  - [ ] 17.2 Builder Gated_Action 및 멱등성 구현
    - 금전성 행동(금전 지출, 유료 서비스 가입) 작업 Gated_Action 표시 및 승인 대기 로직
    - 승인 없음/거부 시 실행 차단 및 상태 기록
    - 산출물 기본 비공개, 비공개 → 외부 공개 전환도 Gated_Action으로 표시
    - **멱등성 키 적용 범위를 되돌릴 수 없는 모든 Gated_Action으로 확장한다 (금전 지출, 유료 서비스 가입, 외부 공개 게시, 실제 사람 연락). 금전 거래에 한정하지 않는다**
    - IdempotencyGuard 구현: 실행 전 키 조회 → 미존재 시에만 실행 → 결과와 키 원자적 저장, 재시도 시 동일 키 재사용
    - **재시도 증폭 차단: Builder 최대 3회(R9.7) × Orchestrator 최대 2회 재실행(R12.9)이 합성되어 최대 9회 시도가 발생해도 실제 부작용 횟수는 정확히 1회로 고정된다 (retry_count 범위 0~9)**
    - **"실행 대기" → "실행 중" 전이 (Playbook 첫 번째 구현 작업 개시 시). 전이 주체는 Orchestrator이며 Builder가 아니다. Builder는 첫 작업 개시 사실을 Orchestrator에 통보하고, Orchestrator가 상태를 전이하며 전이 시각을 Audit_Log에 기록한다 (태스크 3.6·17.1에 기록된 판정·전이 책임 분리와 일관)**
    - _Requirements: 9.4, 9.5, 9.6, 9.8, 9.9, 10.9, 이슈 #1, #10, #20_

  - [ ]* 17.3 Property 16 테스트: 금전 작업의 Gated_Action 표시 불변식
    - **Property 16: 금전 작업의 Gated_Action 표시 불변식**
    - fast-check로 임의의 Playbook 작업 생성
    - 비용>0 + 금전 수반 → is_gated_action==true + idempotency_key 존재 검증
    - **Validates: Requirements 9.4, 이슈 #10**

- [ ] 18. Growth_Marketer 구현 (파이프라인 9단계)
  - [ ] 18.1 유통 채널 선정 및 콘텐츠 생성 구현
    - 구현 마일스톤 완료 후 채널 후보 3~7개 제시
    - 각 후보: 대상 사용자층, 예상 비용, Evidence 식별자
    - 플랫폼 정책 위반 채널 제외 (사유/정책명/일자 기록)
    - 남은 채널 3개 미만 시 부족 안내 + 콘텐츠 생성 차단
    - 채널별 콘텐츠 초안 2~5개 비공개 생성
    - _Requirements: 10.1, 10.2, 10.4, 10.8_

  - [ ] 18.2 유통 Gated_Action, 멱등성 키 및 측정 지표 구현
    - 외부 공개/실제 사람 연락 Gated_Action 표시 (채널명, 범위, 가역성)
    - **외부 공개 게시와 실제 사람 연락 각각에 고유한 멱등성 키를 부여한다. 동일 키 재요청 시 중복 게시·중복 발송을 실행하지 않고 최초 실행 결과를 반환한다**
    - IdempotentGatedAction에 target_scope(대상 채널/범위) 기록, 게시·발송 어댑터 호출 전 키 조회 → 미존재 시에만 호출 → 결과와 키 원자적 저장
    - 중복 게시는 플랫폼 정책 위반·스팸 판정 위험, 중복 발송은 수신자 스팸 신고 위험을 초래하므로 멱등성 키 없이 어댑터를 호출하는 경로를 남기지 않는다
    - 외부 공개·실제 사람 연락은 사전 한도 설정과 무관하게 항상 명시적 승인 기록만을 유효 근거로 인정한다
    - 금지 항목 비포함 확인 (대량 발송, 자동 계정, 타인 사칭)
    - 각 채널별 측정 지표 2~4개 (단위, 주기, 목표값)
    - 승인 없을 시 공개/연락 미실행 + 작업 상태 "승인 대기" 기록 + 콘텐츠 비공개 유지
    - _Requirements: 10.3, 10.5, 10.6, 10.7, 10.9, 13.11, 이슈 #20_

  - [ ]* 18.3 Property 27 테스트: 산출물 기본 비공개 불변식
    - **Property 27: 산출물 기본 비공개 불변식**
    - **안전 속성 — 위반 허용 건수 0, 최소 500회 반복 (numRuns: 500)**
    - fast-check로 구현·유통 실행 시퀀스(성공, 실패, 재시도, 승인 거부, 승인 만료, 승인 대기의 임의 조합) 생성
    - 시퀀스 종료 시점에 존재하는 모든 산출물(구현 산출물 + 게시 콘텐츠 초안) 중 외부 공개 승인 기록이 없는 산출물은 **전부 비공개 상태**임을 검증
    - 외부 요청으로 접근 가능한 산출물 집합 ⊆ 외부 공개 승인 기록 보유 산출물 집합 검증
    - 게시·발송 어댑터는 목(mock)으로 대체하여 호출 횟수를 계수한다
    - 축소 반례가 1건이라도 보고되면 실패로 처리한다
    - **Validates: Requirements 9.6, 10.2, 10.7**

  - [ ]* 18.4 Property 28 테스트: 비금전 Gated_Action 멱등성
    - **Property 28: 비금전 Gated_Action 멱등성**
    - **안전 속성 — 위반 허용 건수 0, 최소 500회 반복 (numRuns: 500)**
    - fast-check로 외부 공개 게시 요청 또는 실제 사람 연락 요청 + 0~9 범위의 임의 재시도 횟수 생성
    - 하나의 멱등성 키 아래 **실제 부작용 횟수(게시 어댑터 호출 횟수 또는 발송 어댑터 호출 횟수)가 정확히 1**임을 검증
    - Builder 재시도(최대 3회)와 Orchestrator 단계 재실행(최대 2회)이 합성된 경우에도 동일함을 검증
    - 동일 멱등성 키 재요청 시 새 실행 없이 최초 결과 반환 검증
    - 게시·발송 어댑터는 목(mock)으로 대체하여 호출 횟수를 계수한다
    - 축소 반례가 1건이라도 보고되면 실패로 처리한다
    - **Validates: Requirements 10.9, 13.12**


- [ ] 19. Metrics_Tracker 구현 (파이프라인 10단계)
  - [ ] 19.1 수익 계측 및 Kill_Criteria 판정 구현
    - **지표 월 집계 기간 구현: 해당 월 1일 00:00 UTC ~ 해당 월 말일 23:59:59 UTC (종료된 고정 창)**
    - **확장 후보 제시 판정과 월 집계는 직전에 종료된 월 집계 기간을 대상으로 한다. 진행 중인 월은 대상이 아니다**
    - 말일은 해당 월의 실제 마지막 일자(28/29/30/31일)이며 윤년은 UTC 달력 기준으로 판정
    - 승인 월 누적 창(해당 월 1일 00:00 UTC ~ 실행 요청 시점, 진행 중 창)과는 종료 시점이 다르며, 이는 의도된 설계이다 (지표 집계는 사후 판정, 승인 한도는 사전 판정)
    - 누적 매출/비용/순이익/전환 지표 기록 (통화 단위 + 집계 기간 시작일·종료일)
    - "실측"/"추정" 구분, 누적 합산은 창 내부의 "실측" 항목만, "추정"은 별도 항목으로 분리 제시
    - Kill_Criteria 판정 시점 도달 시 기준 지표 vs 임계값 비교
    - "충족" 시 중단 권고 + Gated_Action 보류
    - 창 내부에 실측 데이터가 없는 일자는 "데이터 없음" 표시 (보간 금지), 누락 시 "판정 불가"
    - _Requirements: 11.1, 11.2, 11.3, 11.4, 11.5, 11.6, 11.7, 이슈 #22_

  - [ ] 19.2 확장 후보 및 사용자 결정 처리 구현
    - 실측 매출 ≥ 목표의 50% 시 확장 후보 1~3개 제시
    - 사용자 "계속"/"중단" 결정 기록 → Audit_Log
    - "중단" 시 "중단" 상태 전이 + 보류 작업 미실행
    - 동일 데이터 + Kill_Criteria → 동일 판정 결정론 보장
    - _Requirements: 11.5, 11.8, 11.9_

- [ ] 20. 오류 처리 및 상태 복구 구현
  - [ ] 20.1 체크포인트 저장 및 재개 로직 구현
    - 각 단계 완료 시 5초 이내 영속 저장 (ID, 단계명, 시각, 산출물 ID) — 저장은 Persistence_Port의 `saveCheckpoint`를 경유한다
    - **5초 창의 측정 구간은 단계 완료 판정 시각 → 커밋 확정 시각이다. 저장 호출 시작 시각이 아니라 단계 완료 판정 시각이 기준점이며, 경과 시간은 `CommitConfirmation.latency_ms`로 확인한다**
    - **커밋 확정이 반환되기 전에는 해당 단계를 완료로 간주하지 않고 후속 단계를 시작하지 않는다. 커밋 확정 반환이 후속 단계 시작의 선행 조건임을 코드 경로로 강제한다**
    - **5초 이내에 확정되지 않은 체크포인트는 해당 단계를 완료로 기록하지 않고, 저장 실패를 Audit_Log에 기록하며 직전 완료 상태를 유지한다**
    - 커밋 확정은 10단계 전체의 직렬화 지점이며, 커밋 예산 1초는 각 단계 예산 내부에서 차감된다 (태스크 3.4)
    - 재개 요청 시 마지막 완료 단계 다음부터 실행 (`loadLastCheckpoint` 사용)
    - 이미 완료된 단계 재실행 없음 + 산출물 유지
    - 완료 기록 없으면 첫 단계부터 신규 실행 안내
    - _Requirements: 16.1, 16.2, 16.6, 16.10, 16.11, 16.12_

  - [ ] 20.2 외부 조회 재시도 및 비정상 종료 처리 구현
    - 외부 데이터 조회 실패 시 최대 2회 재시도 (30초 타임아웃)
    - 재시도 실패 시 확보 데이터만으로 계속 + Audit_Log 기록
    - 비정상 종료 감지 (30분 미갱신) → "비정상 종료" 기록 + 재개 허용
    - _Requirements: 16.3, 16.7_

  - [ ]* 20.3 Property 24 테스트: 상태 전이 허용 규칙 정확성
    - **Property 24: 상태 전이 허용 규칙 정확성**
    - fast-check로 임의의 (현재 상태, 요청 상태) 쌍 생성
    - 허용 전이 테이블(순차 + 재개 + 횡단)에 존재 → 허용 검증
    - **생성 분포에 3개 재개 전이 쌍을 반드시 포함하여 실제로 검증되도록 한다: "재평가 필요"→"탐색됨", "미완성"→"검증 대기", "심사 보류"→"심사 통과"**
    - **"재평가 필요"→"탐색됨"이 허용(ALLOWED)으로 판정됨을 명시적으로 검증한다. 이 전이가 회귀로 거부되면 User_Profile 필수 항목 1회 변경만으로 "차단"이 아닌 모든 기회가 "재평가 필요"로 전이되고(R1.5) 순위 산정에서 영구 제외되어(R1.6) 모든 기회가 영구 동결된다**
    - 허용 집합에 없는 전이는 거부되고 현재 상태가 변경 없이 유지됨을 검증
    - **Validates: Requirements 16.4, 16.9, 이슈 #4, #14, #15**


- [ ] 21. 통합 연결 및 End-to-End 파이프라인 완성
  - [ ] 21.1 전체 파이프라인 연결 구현
    - Orchestrator에서 10단계 에이전트 순차 호출 통합 (경제성 분석 대기 → 심사 대기 → 심사 통과 → 실행 대기 경로 포함)
    - **Orchestrator의 마일스톤 완료 판정(태스크 3.6)을 Builder·Growth_Marketer 작업 status 갱신 지점에 연결한다. Builder는 개별 작업 완료 판정만 담당하며 마일스톤 완료 판정을 호출하지 않는다**
    - Orchestrator의 마일스톤 "완료" 판정 → Growth_Marketer 트리거, 매출 확인 마일스톤 "완료" 판정 → Metrics_Tracker 계측 트리거 연결
    - Economics_Analyst 진입 가드("경제성 분석 대기")와 Compliance_Reviewer 진입 가드("심사 대기") 연결
    - Strategy_Planner 허용 목록 진입 조건("심사 통과" 단일 상태) 연결
    - "실행 대기" → "실행 중" 전이 트리거 연결
    - 사전한도적용 기록을 금전성 행동에 한해 승인 기록으로 인정하는 로직 연결
    - 재개 전이(재평가 필요 → 탐색됨, 미완성 → 검증 대기, 심사 보류 → 심사 통과) 트리거 연결
    - _Requirements: 12.3, 9.10, 16.9, 이슈 #1, #3, #11, #13, #16, #17_

  - [ ]* 21.2 통합 테스트 작성
    - 전체 파이프라인 Happy Path (10단계 순차 실행) 테스트
    - 중간 실패 후 재개 시나리오 테스트
    - Approval_Gate 워크플로 (승인/거부/만료/사전한도적용/중단 후 동일 키 재실행) 테스트
    - 동시 실행 충돌 시나리오 테스트
    - 재개 전이 시나리오 테스트 (재평가 필요 → 탐색됨, 미완성 → 검증 대기, 심사 보류 → 심사 통과)
    - 마일스톤 완료 판정 시나리오 테스트 (Builder 작업과 Growth_Marketer 작업이 혼재된 마일스톤을 Orchestrator가 판정)
    - 시간 예산 여유 검증 (에이전트 예산 240초 소진 시 300초 중단 임계값에 도달하지 않음)
    - 실제 외부 어댑터 호출 검증 (게시·발송 각 1~2건 예시, 멱등성 키 재사용 포함)
    - _Requirements: 12.3, 12.8, 13.6, 13.12, 16.2, 16.5, 16.9_

- [ ] 22. Final Checkpoint - 전체 시스템 검증
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- `*` 표시된 태스크는 선택 사항이며, 빠른 MVP를 위해 건너뛸 수 있습니다
- 각 태스크는 추적 가능성을 위해 특정 요구사항을 참조합니다
- 체크포인트를 통해 점진적 검증을 수행합니다
- Property 테스트는 보편적 정확성 속성을 검증합니다 (총 29개 속성: 기능 속성 Property 1~24와 Property 29 = 25개 + 안전 속성 Property 25~28 = 4개)
- Unit 테스트는 특정 예시와 엣지 케이스를 검증합니다
- 모든 에이전트 간 통신은 Handoff_Contract를 통해 형식화됩니다
- 시간 단위: 내부 저장은 분(minutes), 표시는 시간(hours) [이슈 #5]
- 되돌릴 수 없는 모든 Gated_Action(금전성 행동, 외부 공개 게시, 실제 사람 연락)에 idempotency_key를 부착합니다 [이슈 #10, #20]
- 상태 집합은 15개이며 "심사 대기"가 경제성 분석과 컴플라이언스 심사 사이에 존재합니다 [이슈 #12]
- 마일스톤 완료 판정 주체는 Orchestrator이고, Builder는 개별 작업 완료 판정만 담당합니다 [이슈 #17]
- 모든 영속 저장(체크포인트, Audit_Log, Identity_Registry)은 Persistence_Port를 경유하며 기본 어댑터는 SQLite입니다 [이슈 #25]
- 체크포인트 커밋은 10단계 전체의 직렬화 지점이며, 커밋 예산 1초는 각 단계 예산 내부에서 차감합니다(300초 중단 임계값 위에 얹지 않습니다) [이슈 #25]
- 후보 생성은 비결정론이 허용되고, 결정론이 요구되는 대상은 중복 판정 키 도출과 Identity_Registry 조회뿐입니다 [이슈 #24]

### 안전 속성 게이팅 규칙 [이슈 #23]

- **Property 25~28(안전 속성)은 금전성 행동, 외부 공개, 실제 사람 연락 코드 경로가 활성화되기 전에 반드시 통과해야 합니다.** 하나라도 실패 상태이면 해당 코드 경로는 기능 플래그로 비활성 상태를 유지합니다
- 활성화 대상별 선행 통과 필수 속성
  - 금전성 행동 실행 경로 (금전 지출, 유료 서비스 가입, 사전한도적용 자동 실행): Property 25, 28
  - 외부 공개 경로 (게시·배포, 비공개→공개 전환): Property 25, 26, 27, 28
  - 실제 사람 연락 경로: Property 25, 27, 28
  - 순위 산정·Playbook 생성·구현·유통 단계 개시: Property 26
- **안전 속성 4건은 CI 파이프라인에서 다른 테스트보다 먼저 실행하며, 실패 시 후속 단계를 중단합니다**
- 안전 속성은 위반 허용 건수가 **0**입니다. 축소 반례(shrunk counterexample)가 1건이라도 보고되면 실패로 처리합니다
- 안전 속성은 최소 500회 반복하며, 외부 결제·게시·발송 어댑터는 목(mock)으로 대체하여 호출 횟수를 계수합니다

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1"] },
    { "id": 1, "tasks": ["1.2", "1.3", "1.4"] },
    { "id": 2, "tasks": ["1.5", "1.6"] },
    { "id": 3, "tasks": ["2.4"] },
    { "id": 4, "tasks": ["2.1", "3.1"] },
    { "id": 5, "tasks": ["2.2", "3.2", "3.3"] },
    { "id": 6, "tasks": ["2.3", "3.4", "3.5", "5.1"] },
    { "id": 7, "tasks": ["5.2", "5.3", "6.1"] },
    { "id": 8, "tasks": ["5.4", "5.5", "6.2", "6.3"] },
    { "id": 9, "tasks": ["6.4", "6.5", "7.1"] },
    { "id": 10, "tasks": ["6.6", "7.2", "7.5", "7.7"] },
    { "id": 11, "tasks": ["7.3", "7.4", "7.6", "7.8", "7.9", "8.1"] },
    { "id": 12, "tasks": ["8.2", "9.1"] },
    { "id": 13, "tasks": ["9.2", "9.3", "9.4"] },
    { "id": 14, "tasks": ["10.1"] },
    { "id": 15, "tasks": ["10.2", "10.3"] },
    { "id": 16, "tasks": ["11.1"] },
    { "id": 17, "tasks": ["11.2", "13.1"] },
    { "id": 18, "tasks": ["13.2", "13.3", "13.4"] },
    { "id": 19, "tasks": ["13.5", "13.6", "13.7"] },
    { "id": 20, "tasks": ["14.1", "15.1"] },
    { "id": 21, "tasks": ["14.2", "14.3", "15.2"] },
    { "id": 22, "tasks": ["15.3", "15.4", "15.5", "15.6"] },
    { "id": 23, "tasks": ["3.6", "17.1"] },
    { "id": 24, "tasks": ["17.2", "17.3"] },
    { "id": 25, "tasks": ["18.1"] },
    { "id": 26, "tasks": ["18.2", "19.1"] },
    { "id": 27, "tasks": ["11.3", "18.3", "18.4", "19.2", "20.1"] },
    { "id": 28, "tasks": ["20.2", "20.3"] },
    { "id": 29, "tasks": ["21.1"] },
    { "id": 30, "tasks": ["21.2"] }
  ]
}
```
