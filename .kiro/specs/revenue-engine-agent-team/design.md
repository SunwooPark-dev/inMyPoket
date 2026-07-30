# Design Document: Revenue Engine Agent Team

## Overview

Revenue_Engine은 10개의 전문 에이전트와 1개의 Orchestrator로 구성된 다중 에이전트 시스템이다. 사용자의 역량·자본·시간·리스크 허용도를 기반으로 수익 기회를 발굴하고, 검증·순위화·실행·계측까지 End-to-End로 수행한다.

### 핵심 설계 원칙

1. **단일 책임 원칙**: 각 에이전트는 하나의 명확한 역할만 수행
2. **계약 기반 통신**: Handoff_Contract를 통한 형식화된 데이터 전달
3. **인간 개입 보장**: Approval_Gate를 통한 금전·공개·접촉 행위 차단
4. **결정론적 판정**: 동일 입력에 동일 결과 보장
5. **추가 전용 감사**: Audit_Log의 불변성 보장
6. **멱등성 보장**: 되돌릴 수 없는 모든 Gated_Action(금전성 행동, 외부 공개 게시, 실제 사람 연락)에 idempotency key 적용
7. **기본 비공개**: 모든 산출물은 비공개로 생성되며, 외부 공개 전환은 명시적 승인 없이 발생하지 않는다

### 설계 이슈 해결 요약

| # | 이슈 | 해결 방안 |
|---|------|-----------|
| 1 | 파이프라인 "실행 대기"→"실행 중" 전이 누락 | Orchestrator가 첫 Playbook 작업 시작 시 전이 트리거 |
| 2 | 불합격 레코드에 경제성 분석 낭비 | Economics_Analyst는 "경제성 분석 대기" 상태만 처리 |
| 3 | 승인 게이트 충돌 (R9.4 vs R13.6) | 사전한도적용을 승인 동등 기록으로 처리 |
| 4 | 상태 전이 규칙 과도한 엄격성 | 순차 전이 + 횡단 전이(lateral) 테이블 정의 |
| 5 | 직렬화 시간 단위 불일치 | 내부: 분(정수), 표시: 시간(소수점 1자리) |
| 6 | 리스크 허용도 미사용 | 스코어링 가중치 프리셋에 반영 |
| 7 | 가중치 결정 방식 미정 | 리스크 허용도별 기본 프리셋 + 사용자 오버라이드 |
| 8 | "심사 통과" 전이 시점 미정 | Compliance_Reviewer가 6개 유형 모두 "미해당" 시 설정 |
| 9 | "탐색됨" 할당 시점 미정 | Opportunity_Scout가 레코드 생성 시 초기 상태로 설정 |
| 10 | 결제 멱등성 누락 | Builder가 모든 금전 Gated_Action에 idempotency_key 부착 (범위는 이슈 #20에서 확장) |
| 11 | 마일스톤 완료 정의 누락 | 마일스톤 내 모든 작업이 "완료" 시 마일스톤 완료 (판정 주체는 이슈 #17에서 확정) |
| 12 | 경제성 분석 완료와 컴플라이언스 심사 사이의 상태 부재 | 상태 집합에 "심사 대기" 추가 (총 15개 상태), 기여이익 > 0 시 Economics_Analyst가 전이 |
| 13 | Compliance_Reviewer 트리거 상태 미정의로 불합격 레코드까지 심사 | Compliance_Reviewer는 상태가 정확히 "심사 대기"인 레코드만 처리 |
| 14 | "재평가 필요" 데드엔드 — 프로필 1회 변경으로 모든 기회가 영구 동결 | "재평가 필요" → "탐색됨" 복귀 전이를 허용 전이로 명시 |
| 15 | 보완·근거 확보 후 재판정 경로 누락 | "미완성" → "검증 대기", "심사 보류" → "심사 통과" 전이를 허용 전이로 명시 |
| 16 | 계획 단계 진입 조건이 거부 목록(deny-list) 방식으로 과대 허용 | Strategy_Planner 진입 조건을 "심사 통과" 단일 허용 상태로 전환 |
| 17 | 마일스톤 완료 판정 주체가 Builder여서 단일 책임 원칙 위반 | 마일스톤 완료 판정 책임을 Orchestrator로 이관 |
| 18 | Gated_Action 분류에서 "금전 지출"의 범위가 모호해 사전 한도 오적용 위험 | "금전성 행동"(금전 지출 + 유료 서비스 가입)을 유일한 사전 한도 대체 대상으로 정의 |
| 19 | 중단된 승인의 소진 처리 규칙 부재 | 완료 전 중단된 Gated_Action의 승인은 소진되지 않고 동일 멱등성 키 재실행에 한해 유효 |
| 20 | 멱등성 범위가 금전 거래로 한정되어 재시도 증폭 위험 | 외부 공개 게시·실제 사람 연락을 포함한 모든 비가역 Gated_Action에 멱등성 키 적용 |
| 21 | 에이전트 시간 예산과 Orchestrator 중단 임계값이 동일(여유 0초) | Opportunity_Scout 예산 240초로 축소, 중단 임계값 300초와 60초 여유 확보 |
| 22 | 월 집계 기간·월 누적 창의 정의 부재로 판정이 구현 의존 | 지표 월 집계 기간과 승인 월 누적 창을 UTC 절대 시각으로 정의 |
| 23 | 시스템의 안전 임계 불변식이 속성으로 미검증 | Property 25~28(안전 속성) 추가 |
| 24 | 기회 식별자 재사용의 판정 수단 미정 — 후보 생성 자체의 결정론 요구는 비현실적 | 중복 판정 키(정규화 내용 해시) + Identity_Registry 조회로 동일성만 결정론화, 생성 비결정론은 명시적으로 허용 |
| 25 | 체크포인트 영속 저장 기술과 "저장 확정" 시점의 정의 부재 | Persistence_Port 계약 + SQLite 기본 어댑터, 커밋 확정 시각 반환, 커밋 지연을 단계 예산 내부에 흡수 |
| 26 | 240초 탐색 예산 소진 시 동작 미정의 | 240초를 Opportunity_Scout 자체 하드 캡으로 강제하고 부분 결과 + 우아한 축소 사다리 적용 |


## Architecture

### 시스템 구성도

```mermaid
graph TD
    User[사용자] --> Orchestrator[Orchestrator]
    
    subgraph "에이전트 팀"
        Orchestrator --> Scout[Opportunity_Scout]
        Orchestrator --> RG[Realism_Gate]
        Orchestrator --> MV[Market_Validator]
        Orchestrator --> EA[Economics_Analyst]
        Orchestrator --> CR[Compliance_Reviewer]
        Orchestrator --> SP[Strategy_Planner]
        Orchestrator --> Builder[Builder]
        Orchestrator --> GM[Growth_Marketer]
        Orchestrator --> MT[Metrics_Tracker]
    end

    subgraph "공유 인프라"
        AuditLog[(Audit_Log)]
        Store[(Opportunity_Store)]
        ProfileStore[(User_Profile_Store)]
        ApprovalGate{Approval_Gate}
    end

    Orchestrator --> AuditLog
    Orchestrator --> Store
    Orchestrator --> ProfileStore
    Orchestrator --> ApprovalGate
    ApprovalGate --> User
```

### 파이프라인 단계 (10단계)

| 순서 | 단계명 | 담당 에이전트 | 입력 상태 | 출력 상태 (성공) |
|------|--------|--------------|-----------|-----------------|
| 1 | 탐색 | Opportunity_Scout | (없음) | 탐색됨 |
| 2 | 현실성 판정 | Realism_Gate | 탐색됨 | 검증 대기 |
| 3 | 시장 검증 | Market_Validator | 검증 대기 | 경제성 분석 대기 |
| 4 | 경제성 분석 | Economics_Analyst | 경제성 분석 대기 | 심사 대기 |
| 5 | 컴플라이언스 심사 | Compliance_Reviewer | 심사 대기 | 심사 통과 |
| 6 | 순위화 | Orchestrator | 심사 통과 | (순위 결과 제시) |
| 7 | 계획 | Strategy_Planner | 심사 통과 (사용자 선택 후) | 실행 대기 |
| 8 | 구현 | Builder | 실행 중 | (작업별 완료) |
| 9 | 유통 | Growth_Marketer | (Orchestrator의 구현 마일스톤 "완료" 판정) [이슈 #17] | (채널 배포) |
| 10 | 계측 | Metrics_Tracker | 실행 중 | 중단 (Kill 시) |

> **[이슈 #1 해결]** Orchestrator는 단계 8(구현) 진입 시, 첫 번째 Playbook 작업의 실행을 개시하는 시점에 Opportunity_Record 상태를 "실행 대기" → "실행 중"으로 전이한다.

> **[이슈 #2 해결]** Economics_Analyst는 Opportunity_Record의 상태가 정확히 "경제성 분석 대기"인 경우에만 트리거된다. Market_Validator가 "불통과" 판정을 내린 레코드("시장성 부족" 상태)는 Economics_Analyst에 전달되지 않는다.

> **[이슈 #12, #13 해결]** 단계 4와 단계 5 사이에 "심사 대기" 상태가 존재한다. Economics_Analyst는 기여이익 > 0인 경우 상태를 "심사 대기"로 전이하고, 기여이익 ≤ 0인 경우 "경제성 불가"로 전이한다. Compliance_Reviewer는 상태가 정확히 "심사 대기"인 레코드만 처리하므로, "경제성 불가" 레코드에 심사 비용이 발생하지 않는다.

> **[이슈 #16 해결]** Strategy_Planner는 선택된 Opportunity_Record의 상태가 **정확히 "심사 통과"**인 경우에만 Playbook을 생성한다. 이전의 거부 목록(deny-list) 방식은 "시장성 부족", "심사 보류", "재평가 필요" 등을 통과시킬 수 있었으므로, 단일 허용 상태(allow-list) 방식으로 전환한다.
>
> **불변식**: 실행 대기 상태는 심사 통과 상태에서만 도달 가능하다.


## Components and Interfaces

### 에이전트별 Handoff_Contract 정의

#### 1. Opportunity_Scout → Realism_Gate

```typescript
interface ScoutToRealismContract {
  opportunity_id: string;           // 고유 기회 식별자 (UUID v4)
  description: string;              // 기회 설명
  evidence_items: EvidenceItem[];   // 1~5개
  required_capital: CapitalRange;   // 필요 자본 범위
  required_skills: string[];        // 필요 역량 (1개 이상)
  estimated_time_to_revenue_days: number; // 최초 매출 도달 예상 기간 (일)
  weekly_hours_estimate: number;    // 주간 소요 시간 (정수, 시간)
  validation_experiments: ValidationExperiment[]; // 1개 이상
  status: "탐색됨";                  // [이슈 #9] 초기 상태
}
```

#### 2. Realism_Gate → Market_Validator

```typescript
interface RealismToMarketContract {
  opportunity_id: string;
  status: "검증 대기";
  realism_result: "통과";
  field_verdicts: Record<string, "충족" | "미충족">;
  validated_experiments: ValidationExperiment[];
}
```

#### 3. Market_Validator → Economics_Analyst

```typescript
interface MarketToEconomicsContract {
  opportunity_id: string;
  status: "경제성 분석 대기";        // [이슈 #2] 이 상태만 허용
  demand_score: number;             // 0~100 정수
  competition_score: number;        // 0~100 정수
  market_verdict: "통과" | "조건부 통과";
  competitors: Competitor[];        // 0~5개
  evidence_ids: string[];
}
```

#### 4. Economics_Analyst → Compliance_Reviewer

```typescript
interface EconomicsToComplianceContract {
  opportunity_id: string;
  status: "심사 대기";               // [이슈 #12] 기여이익 > 0 시에만 이 상태로 전달
  unit_price: number;               // 예상 판매 단가
  variable_cost: number;            // 단위 변동비
  fixed_cost_monthly: number;       // 월 고정비
  contribution_margin: number;      // 기여이익
  breakeven_quantity: number | "산출 불가";
  target_monthly_quantity: number | "산출 불가";
  assumptions: Assumption[];        // 1개 이상
  economics_viable: boolean;
}
```

> **[이슈 #12]** 기여이익 ≤ 0인 경우 Economics_Analyst는 상태를 "경제성 불가"(종단)로 전이하며 이 Contract를 발행하지 않는다. 따라서 Compliance_Reviewer가 수신하는 모든 레코드의 상태는 "심사 대기"이다.

#### 5. Compliance_Reviewer → Orchestrator (순위화)

```typescript
interface ComplianceToRankingContract {
  opportunity_id: string;
  input_status: "심사 대기";                 // [이슈 #13] 이 상태만 심사 대상
  status: "심사 통과" | "차단" | "심사 보류"; // [이슈 #8]
  category_verdicts: Record<ProhibitedCategory, "해당" | "미해당" | "판정 보류">;
  regulatory_requirements: RegulatoryRequirement[];
  evidence_ids: string[];
}
```

#### 6. Orchestrator → Strategy_Planner

```typescript
interface RankingToPlanningContract {
  opportunity_id: string;
  status: "심사 통과";              // [이슈 #16] 유일하게 허용되는 입력 상태
  user_selection_confirmed: true;
  opportunity_score: number;
  user_profile: UserProfile;
  economics_summary: EconomicsToComplianceContract;
}
```

> **[이슈 #16]** `status`는 리터럴 타입 `"심사 통과"`로 고정된다. Orchestrator는 Contract 검증 단계에서 선택된 레코드의 실제 상태가 "심사 통과"와 정확히 일치하는지 확인하고, 불일치 시 Strategy_Planner를 호출하지 않고 현재 상태명과 거부 사유를 반환한다.
>
> **불변식**: 실행 대기 상태는 심사 통과 상태에서만 도달 가능하다. 즉 상태 전이 그래프에서 "실행 대기"로 들어오는 유일한 순차 간선은 "심사 통과" → "실행 대기"이다.

#### 7. Strategy_Planner → Builder / Growth_Marketer

```typescript
interface PlanningToExecutionContract {
  opportunity_id: string;
  playbook_id: string;
  status: "실행 대기";
  milestones: Milestone[];
  kill_criteria: KillCriteria[];
  total_estimated_cost: number;
  total_estimated_hours_minutes: number; // [이슈 #5] 분 단위 정수
}
```

#### 8. Orchestrator → Growth_Marketer (마일스톤 완료 판정 시)

```typescript
interface MilestoneCompletionToGrowthContract {
  opportunity_id: string;
  playbook_id: string;
  completed_milestone_id: string;
  deliverables: Deliverable[];
  milestone_completion_time: string; // ISO 8601
  judged_by: "Orchestrator";         // [이슈 #17] 완료 판정 주체
}
```

> **[이슈 #17]** 마일스톤 완료 판정 주체는 Orchestrator이다. 마일스톤은 Builder 작업과 Growth_Marketer 작업을 함께 포함할 수 있으므로, Builder가 마일스톤 완료를 판정하면 자신이 담당하지 않은 작업까지 판정하게 되어 단일 책임 원칙을 위반한다. Builder는 개별 작업의 완료 판정 기준 충족 여부만 기록하고, 마일스톤 단위 집계 판정은 Orchestrator가 수행한다.

#### 9. Growth_Marketer / Builder → Metrics_Tracker

```typescript
interface ExecutionToMetricsContract {
  opportunity_id: string;
  playbook_id: string;
  status: "실행 중";
  active_channels: Channel[];
  kill_criteria: KillCriteria[];
}
```


### 상태 머신 (Opportunity_Record State Machine)

> **[이슈 #4 해결]** 순차 전이(sequential)와 횡단 전이(lateral)를 명시적으로 분리한다.

> **[이슈 #12, #14, #15 해결]** 상태 집합은 총 15개이며, 다이어그램은 15개 상태 전체와 재개 전이(재평가 필요→탐색됨, 미완성→검증 대기, 심사 보류→심사 통과)를 모두 포함한다.

```mermaid
stateDiagram-v2
    state "탐색됨" as 탐색됨
    state "근거 미확보" as 근거미확보
    state "미완성" as 미완성
    state "검증 대기" as 검증대기
    state "시장성 부족" as 시장성부족
    state "경제성 분석 대기" as 경제성분석대기
    state "심사 대기" as 심사대기
    state "경제성 불가" as 경제성불가
    state "차단" as 차단
    state "심사 보류" as 심사보류
    state "심사 통과" as 심사통과
    state "재평가 필요" as 재평가필요
    state "실행 대기" as 실행대기
    state "실행 중" as 실행중
    state "중단" as 중단

    [*] --> 탐색됨: Scout 생성
    탐색됨 --> 근거미확보: Evidence 부족
    탐색됨 --> 미완성: Realism 미충족
    탐색됨 --> 검증대기: Realism 통과

    검증대기 --> 시장성부족: 수요 < 40
    검증대기 --> 경제성분석대기: 시장 통과/조건부

    경제성분석대기 --> 심사대기: 기여이익 > 0
    경제성분석대기 --> 경제성불가: 기여이익 ≤ 0

    심사대기 --> 심사통과: 6개 유형 모두 미해당
    심사대기 --> 차단: 1개 이상 해당
    심사대기 --> 심사보류: 1개 이상 판정 보류

    심사통과 --> 실행대기: Playbook 생성 완료
    실행대기 --> 실행중: 첫 작업 시작

    실행중 --> 중단: Kill 또는 사용자 결정

    %% 재개 전이 (reopen)
    재평가필요 --> 탐색됨: 재평가 요청 시 (복귀 전이)
    미완성 --> 검증대기: 항목 보완 후 재판정
    심사보류 --> 심사통과: 근거 확보 후

    %% 횡단 전이 (lateral)
    검증대기 --> 재평가필요: 프로필 변경
    경제성분석대기 --> 재평가필요: 프로필 변경
    심사대기 --> 재평가필요: 프로필 변경
    심사통과 --> 재평가필요: 프로필 변경
    실행대기 --> 재평가필요: 프로필 변경
    실행중 --> 재평가필요: 프로필 변경

    검증대기 --> 차단: 금지 카테고리 발견
    경제성분석대기 --> 차단: 금지 카테고리 발견
    심사보류 --> 차단: 재심사 시 차단
    심사통과 --> 차단: 재심사 시 차단
    실행대기 --> 차단: 재심사 시 차단
```

#### 상태 전이 테이블 (Complete)

아래 표는 15개 상태 전체를 행으로 포함한다.

| # | 현재 상태 | 허용 다음 상태 (순차) | 허용 재개 전이 | 허용 횡단 전이 | 전이 트리거 |
|---|-----------|---------------------|---------------|---------------|------------|
| 1 | 탐색됨 | 검증 대기, 미완성, 근거 미확보 | - | 재평가 필요 | Realism_Gate 판정 |
| 2 | 근거 미확보 | (종단) | - | - | - |
| 3 | 미완성 | - | **검증 대기 (보완 후 재판정)** [이슈 #15] | 재평가 필요 | 누락 항목 보완 후 Realism_Gate 재판정 |
| 4 | 검증 대기 | 경제성 분석 대기, 시장성 부족 | - | 재평가 필요, 차단 | Market_Validator 판정 |
| 5 | 시장성 부족 | (종단) | - | - | - |
| 6 | 경제성 분석 대기 | **심사 대기 (기여이익 > 0)**, **경제성 불가 (기여이익 ≤ 0)** | - | 재평가 필요, 차단 | Economics_Analyst 산출 완료 [이슈 #12] |
| 7 | 심사 대기 | **심사 통과, 차단, 심사 보류** | - | 재평가 필요 | Compliance_Reviewer 판정 [이슈 #13] |
| 8 | 경제성 불가 | (종단) | - | - | - |
| 9 | 차단 | (종단) | - | - | - |
| 10 | 심사 보류 | - | **심사 통과 (근거 확보 후)** [이슈 #15] | 차단 | 법규·정책 근거 추가 확보 |
| 11 | 심사 통과 | 실행 대기 | - | 재평가 필요, 차단 | Strategy_Planner 완료 |
| 12 | 재평가 필요 | - | **탐색됨 (복귀 전이, 재평가 요청 시)** [이슈 #14] | - | 사용자 재평가 요청 (R16.9) |
| 13 | 실행 대기 | 실행 중 | - | 재평가 필요, 차단 | 첫 작업 개시 [이슈 #1] |
| 14 | 실행 중 | 중단 | - | 재평가 필요 | Kill_Criteria 충족 / 사용자 결정 |
| 15 | 중단 | (종단) | - | - | - |

> **[이슈 #4]** `재평가 필요`, `차단`, `중단`, `시장성 부족`, `경제성 불가`, `근거 미확보`, `미완성`으로의 전이는 순차 순서와 무관하게 조건 충족 시 활성 상태에서 허용되는 횡단 전이이다. R16.4의 "다음 상태" 검증은 순차 전이에만 적용된다.

> **[이슈 #14 해결]** `재평가 필요` → `탐색됨` 복귀 전이가 없으면 User_Profile 필수 항목 1회 변경으로 "차단"이 아닌 모든 Opportunity_Record가 "재평가 필요"로 전이되고(R1.5), 해당 상태는 순위 산정·후속 실행에서 제외되므로(R1.6) 모든 기회가 영구 동결된다. 이 복귀 전이가 데드엔드를 해소하는 유일한 탈출 경로이므로 허용 전이 집합에 명시한다.

> **[이슈 #15 해결]** `미완성` → `검증 대기`와 `심사 보류` → `심사 통과`는 각각 보완 후 재판정과 근거 확보 후 재판정의 유일한 경로이다. 이 두 전이가 없으면 두 상태가 사실상 종단 상태가 된다.


## Data Models

### 시간 단위 표준화 [이슈 #5 해결]

**내부 저장 단위**: 분(minutes) - 정수(integer)  
**표시 단위**: 시간 - 소수점 1자리 (예: 2.5시간 = 150분)  
**변환 공식**: `display_hours = internal_minutes / 60`, 소수점 1자리 반올림

R8.2는 예상 소요 시간을 "30분 이상 2400분 이하의 분 단위 정수"로 직접 규정한다. 요구사항 값과 내부 저장 단위가 이미 동일하므로 입력 측 단위 환산은 존재하지 않으며, 이 설계에서 정의하는 변환은 표시 변환(분 → 시간, 소수점 첫째 자리) 하나뿐이다.  
R15.1도 직렬화 출력의 예상 소요 시간을 "분 단위 정수"로 규정하고 R15.8의 파서 검증 역시 30 이상 2400 이하의 정수(분)를 기준으로 하므로, 직렬화·파싱 경로에서는 시간 단위 환산을 수행하지 않는다. 따라서 시간 단위 정수를 산출하는 `toSerializationHours`는 호출처가 없어 정의하지 않으며, 변환 헬퍼는 표시용 `toDisplayHours` 하나만 유지한다.

```typescript
// 시간 값 타입
type DurationMinutes = number; // 정수, 단위: 분
function toDisplayHours(minutes: DurationMinutes): number {
  return Math.round(minutes / 6) / 10; // 소수점 1자리 (사용자 표시 전용)
}
// 직렬화(R15.1)는 분 단위 정수를 그대로 출력하므로 시간 환산 헬퍼를 두지 않는다
```

### User_Profile

```typescript
interface UserProfile {
  user_id: string;
  capital_range: {
    min: number;  // >= 0
    max: number;  // >= min
    currency: string; // ISO 4217
  };
  weekly_available_hours: number;  // 1~168 정수 (시간)
  // 내부 저장: weekly_available_minutes = weekly_available_hours * 60
  skills_and_assets: string[];  // 1개 이상
  target_monthly_revenue: number;  // > 0
  risk_tolerance: "낮음" | "보통" | "높음";  // [이슈 #6]
  country: string;  // ISO 3166-1 alpha-2
  excluded_domains?: string[];
  preferred_domains?: string[];
  
  // 사전 지출 한도 (선택)
  pre_authorized_spend?: {
    per_transaction_limit: number;  // 0 이상, capital_range.max 이하
    monthly_cumulative_limit: number;  // 0 이상, capital_range.max 이하
  };
  
  created_at: string;  // ISO 8601
  updated_at: string;
}
```

### Opportunity_Record

```typescript
interface OpportunityRecord {
  opportunity_id: string;  // UUID v4
  description: string;
  evidence_items: EvidenceItem[];  // 1~5개
  
  required_capital: {
    min: number;  // >= 0
    max: number;  // >= min
    currency: string;
  };
  required_skills: string[];  // 1개 이상
  estimated_time_to_revenue_days: number;  // 1~365 정수
  revenue_time_assumptions: RevenueAssumption[];  // 1개 이상
  weekly_hours_estimate: number;  // 정수 (시간)
  
  validation_experiments: ValidationExperiment[];  // 1개 이상
  
  // 점수 (시장 검증 후 채워짐)
  demand_score?: number;  // 0~100 정수
  competition_score?: number;  // 0~100 정수
  market_verdict?: "통과" | "조건부 통과" | "불통과";
  
  // 경제성 (분석 후 채워짐)
  economics?: EconomicsResult;
  
  // 컴플라이언스 (심사 후 채워짐)
  compliance?: ComplianceResult;
  
  // 순위 (산정 후 채워짐)
  opportunity_score?: number;  // 0.0~100.0
  rank?: number;
  
  // 상태
  status: OpportunityStatus;
  status_reason?: string;
  
  // 메타
  created_at: string;
  updated_at: string;
  last_completed_stage?: StageName;
  last_completed_at?: string;
}

// [이슈 #12] 총 15개 상태. "심사 대기"는 "경제성 분석 대기"와 "경제성 불가" 사이에 삽입된다.
type OpportunityStatus = 
  | "탐색됨" | "근거 미확보" | "미완성" | "검증 대기"
  | "시장성 부족" | "경제성 분석 대기" | "심사 대기" | "경제성 불가"
  | "차단" | "심사 보류" | "심사 통과" | "재평가 필요"
  | "실행 대기" | "실행 중" | "중단";

type StageName = 
  | "탐색" | "현실성 판정" | "시장 검증" | "경제성 분석"
  | "컴플라이언스 심사" | "순위화" | "계획" | "구현" | "유통" | "계측";
```

### Evidence_Item

```typescript
interface EvidenceItem {
  evidence_id: string;  // UUID v4
  source_url?: string;
  source_name: string;
  verified_date: string;  // YYYY-MM-DD
  summary: string;  // 200자 이하
  evidence_type: "수요 신호" | "가격 사례" | "경쟁 사례" | "법규 문서";
}
```

### Validation_Experiment

```typescript
interface ValidationExperiment {
  experiment_id: string;
  success_criteria: string;
  failure_criteria: string;
  measurement_metric: string;
  duration_days: number;  // 1~90 정수
  cost: number;  // >= 0, <= user_profile.capital_range.max
}
```


### 기회 동일성 판정 메커니즘 [이슈 #24 해결]

R2.15는 후보 **생성**의 결정론을 요구하지 않는다. 동일 User_Profile로 반복 탐색해도 후보 집합은 달라질 수 있으며, 이는 설계상 허용된 비결정론이다. 결정론이 요구되는 대상은 **동일성 판정**뿐이다: 중복 판정 키 도출(R2.13)과 Identity_Registry 조회(R2.14)만 결정론적이어야 한다.

#### 중복 판정 키 도출 (R2.13)

중복 판정 키는 기회 후보의 세 필드 — **도메인**, **수익 모델 유형**, **핵심 제공 가치** — 만을 입력으로 한다. 설명 문장, 근거 목록, 점수, 생성 시각은 입력에 포함하지 않는다.

정규화 파이프라인 (세 필드에 동일하게 적용, 순서 고정):

1. 소문자화 (lowercase)
2. 앞뒤 공백 제거 (trim)
3. 연속 공백을 단일 공백으로 축약 (collapse whitespace)
4. 구두점 제거 (strip punctuation)
5. 다중 값 필드는 정규화 후 사전순 정렬 (sort)

정규화된 세 값을 고정 구분자로 직렬화한 튜플 문자열을 해시(SHA-256, hex 소문자)하여 중복 판정 키를 산출한다. 따라서 표기 차이(대소문자, 공백 개수, 구두점, 다중 값의 나열 순서)는 키에 영향을 주지 않고, **동일한 정규화 내용은 항상 동일한 키**를 산출한다.

#### User_Profile 식별 해시

식별 해시의 입력은 User_Profile의 **6개 필수 항목 값만**이다: 가용 자본 범위, 주간 가용 시간, 보유 역량·자산, 목표 월 수익, 리스크 허용도, 국가. 선택 항목(`excluded_domains`, `preferred_domains`, `pre_authorized_spend`)과 `created_at`·`updated_at`은 입력에 포함하지 않는다.

필수 항목이 하나라도 변경되면 해시 값이 달라지므로, 동일성의 유효 범위가 **프로필 버전 단위**로 정확히 한정된다. 이는 필수 항목 변경 시 모든 활성 레코드가 "재평가 필요"로 전이되는 규칙(R1.5)과 정합한다: 새 프로필 버전에서의 탐색은 이전 버전의 식별자를 재사용하지 않는다.

#### Identity_Registry (R2.14)

Identity_Registry는 `(User_Profile 식별 해시, 중복 판정 키) → opportunity_id` 매핑을 영속 저장하는 구성요소이다.

- 매 탐색에서 후보에 새 식별자를 부여하기 **전에** 반드시 조회한다.
- **적중(hit)**: 매핑된 기존 `opportunity_id`를 재사용하고 새 Opportunity_Record를 생성하지 않는다(R2.9).
- **미적중(miss)**: 새 UUID v4를 부여하고 매핑을 삽입한다.
- 복합 키에 유니크 제약을 부여하여, 동시 탐색이 겹쳐도 하나의 식별자만 확정된다.
- 저장은 Persistence_Port를 경유한다(이슈 #25 참조).

#### 비결정론 허용 범위의 명시

| 대상 | 결정론 요구 | 근거 |
|------|------------|------|
| 후보 **생성**(어떤 후보가 나오는지, 몇 개가 나오는지) | **요구하지 않음 — 허용된 비결정론** | R2.15 |
| 중복 판정 키 도출 | **결정론적** | R2.13 |
| Identity_Registry 조회·식별자 재사용 | **결정론적** | R2.14, R2.9 |

Property 9(Market_Validator 결정론)는 이 메커니즘의 영향을 받지 않는다. Property 9의 키는 `(opportunity_id, Evidence_Item 집합)`이며, `opportunity_id`는 Identity_Registry에 의해 안정적으로 확정되고 Evidence_Item 집합은 해당 레코드에 부착되어 고정된다. 즉 두 입력이 모두 안정적이므로 생성 단계의 비결정론이 검증 단계의 결정론으로 전파되지 않는다.

```typescript
// 중복 판정 키 도출 입력 (R2.13)
interface DedupKeyInput {
  domain: string;                 // 도메인
  revenue_model_type: string;     // 수익 모델 유형
  core_value_proposition: string[]; // 핵심 제공 가치 (다중 값 → 정규화 후 정렬)
}

// 정규화된 튜플 (해시 입력, 감사·디버깅 목적으로 함께 보존)
interface NormalizedDedupTuple {
  domain: string;
  revenue_model_type: string;
  core_value_proposition: string[]; // 사전순 정렬됨
}

function normalizeDedupInput(input: DedupKeyInput): NormalizedDedupTuple;

// 동일 NormalizedDedupTuple → 항상 동일 문자열 (SHA-256 hex, 소문자)
function deriveDedupKey(input: DedupKeyInput): string;

// User_Profile 6개 필수 항목만 입력 (선택 항목·타임스탬프 제외)
function deriveProfileIdentityHash(profile: UserProfile): string;

interface IdentityRegistryEntry {
  profile_identity_hash: string;  // deriveProfileIdentityHash 결과
  dedup_key: string;              // deriveDedupKey 결과
  opportunity_id: string;         // UUID v4
  first_assigned_at: string;      // ISO 8601, 최초 부여 시각 (재사용 시 갱신하지 않음)
}

interface IdentityRegistry {
  // 조회: 미적중이면 null. 부작용 없음.
  lookup(
    profileIdentityHash: string,
    dedupKey: string
  ): Promise<IdentityRegistryEntry | null>;

  // 원자적 확보: 미적중이면 새 식별자를 삽입하고 반환,
  // 적중이면 기존 식별자를 그대로 반환 (reused=true).
  // 복합 키 유니크 제약으로 동시 삽입 경쟁에서도 단일 식별자만 확정된다.
  reserve(
    profileIdentityHash: string,
    dedupKey: string
  ): Promise<{ opportunity_id: string; reused: boolean }>;
}
```

### Playbook

```typescript
interface Playbook {
  playbook_id: string;
  opportunity_id: string;
  milestones: Milestone[];  // 3~10개 (파싱 시 1~50)
  kill_criteria: KillCriteria[];  // 1~3개 (파싱 시 1~20)
  total_estimated_cost: number;
  total_estimated_minutes: number;  // [이슈 #5] 내부: 분
  status: "작성중" | "예산 초과 검토 대기" | "배치 불가" | "확정";
  created_at: string;
}

interface Milestone {
  milestone_id: string;
  title: string;
  target_date_days: number;  // Playbook 시작일로부터 경과 일수
  tasks: Task[];  // 1~20개 (파싱 시 1~200)
  is_revenue_milestone: boolean;  // 매출 확인 마일스톤 여부
  // [이슈 #11] 마일스톤 완료 조건
  completion_status: "미완료" | "완료";
  // 완료 = milestone.tasks.every(t => t.status === "완료")
  // [이슈 #17] 완료 판정 주체는 Orchestrator (Builder 아님)
  completion_judged_by: "Orchestrator";
}

interface Task {
  task_id: string;
  assigned_agent: AgentName;
  completion_criteria: string[];  // 1개 이상
  estimated_duration_minutes: number;  // 30~2400 [이슈 #5]
  estimated_cost: number;  // >= 0
  is_gated_action: boolean;
  gated_action_type?: GatedActionType;
  idempotency_key?: string;  // [이슈 #20] 모든 비가역 Gated_Action에 필수
                             // (금전성 행동, 외부 공개 게시, 실제 사람 연락)
  dependencies: string[];  // 선행 작업 ID 목록
  status: "대기" | "진행중" | "완료" | "미완료" | "실패" 
        | "승인 대기" | "승인 거부";
  week_slot: number;  // 배치된 주 번호
}

interface KillCriteria {
  metric_name: string;
  threshold: number;
  evaluation_day: number;  // Playbook 시작일로부터 경과 일수 (정수)
}

type AgentName = "Opportunity_Scout" | "Market_Validator" | "Economics_Analyst"
  | "Compliance_Reviewer" | "Strategy_Planner" | "Builder" 
  | "Growth_Marketer" | "Metrics_Tracker";

type GatedActionType = "금전 지출" | "유료 서비스 가입" | "외부 공개" 
  | "실제 사람 연락" | "계약/법적 행위";

// [이슈 #18] 금전성 행동 = 금전 지출 + 유료 서비스 가입.
// 사전한도적용 기록으로 승인을 대체할 수 있는 유일한 분류이다.
type MonetaryActionType = "금전 지출" | "유료 서비스 가입";

// [이슈 #18] 항상 명시적 승인이 필요한 분류 (사전 한도 설정과 무관)
type AlwaysExplicitApprovalType = "외부 공개" | "실제 사람 연락" | "계약/법적 행위";

function isMonetaryAction(t: GatedActionType): t is MonetaryActionType {
  return t === "금전 지출" || t === "유료 서비스 가입";
}

// [이슈 #20] 비가역 Gated_Action = 멱등성 키 필수 대상
type IrreversibleActionType = MonetaryActionType | "외부 공개" | "실제 사람 연락";
```

### Audit_Log Entry

```typescript
interface AuditLogEntry {
  sequence_number: number;  // 1부터 시작, 단조 증가
  timestamp: string;  // ISO 8601 UTC, 밀리초 단위
  agent_name: string;
  opportunity_id: string;
  action_type: AuditActionType;
  result: string;
  
  // 선택 필드
  evidence_ids?: string[];  // action_type이 "판정"인 경우
  approval_record?: ApprovalRecord;  // 승인 관련
  pre_authorized_record?: PreAuthorizedRecord;  // [이슈 #3]
}

type AuditActionType = "탐색" | "판정" | "분석" | "심사" | "계획" 
  | "구현" | "유통" | "계측" | "승인 요청" | "승인 응답" 
  | "사전한도적용" | "상태 전이" | "오류";

// [이슈 #3] 사전한도적용 기록
interface PreAuthorizedRecord {
  gated_action_id: string;
  amount: number;
  per_transaction_limit: number;
  monthly_cumulative_before: number;
  monthly_cumulative_after: number;
  applied_at: string;
}
```

### Handoff_Contract Schema

```typescript
interface HandoffContract {
  contract_id: string;
  source_agent: AgentName | "Orchestrator";
  target_agent: AgentName | "Orchestrator";
  required_fields: FieldSpec[];
  optional_fields: FieldSpec[];
  version: string;
}

interface FieldSpec {
  field_name: string;
  field_type: "string" | "number" | "boolean" | "array" | "object";
  constraints?: string;  // 예: "0~100 정수", "1개 이상"
}
```


## Scoring Algorithm (Opportunity_Score)

### 6개 항목 정규화

| 항목 | 원시 데이터 소스 | 정규화 방법 | 방향 |
|------|-----------------|------------|------|
| 수요 (demand) | Market_Validator.demand_score | 직접 사용 (0~100) | 높을수록 좋음 |
| 경쟁 (competition) | Market_Validator.competition_score | `100 - score` 반전 | 낮을수록 좋음→높을수록 좋음 |
| 단위 경제성 (economics) | contribution_margin / unit_price × 100 | 0~100 클램프 | 높을수록 좋음 |
| 실행 난이도 (difficulty) | required_skills 수 + capital 규모 기반 | 100 - 난이도 정규화 | 쉬울수록 좋음 |
| 최초 매출 도달 속도 (speed) | `(365 - days) / 365 × 100` | 0~100 클램프 | 빠를수록 좋음 |
| 리스크 (risk) | 실험 실패 확률 + 규제 리스크 | 100 - 리스크 정규화 | 낮을수록 좋음→높을수록 좋음 |

### 가중치 시스템 [이슈 #6, #7 해결]

#### 리스크 허용도별 기본 가중치 프리셋

| 항목 | 낮음 (보수적) | 보통 (균형) | 높음 (공격적) |
|------|-------------|------------|-------------|
| 수요 | 0.20 | 0.25 | 0.30 |
| 경쟁 | 0.15 | 0.15 | 0.10 |
| 단위 경제성 | 0.25 | 0.20 | 0.15 |
| 실행 난이도 | 0.20 | 0.15 | 0.10 |
| 최초 매출 도달 속도 | 0.10 | 0.15 | 0.25 |
| 리스크 | 0.10 | 0.10 | 0.10 |
| **합계** | **1.00** | **1.00** | **1.00** |

> **[이슈 #6]** 리스크 허용도는 가중치 프리셋 선택에 직접 영향을 미친다:
> - "낮음": 경제성과 난이도에 높은 가중치 → 안전하고 실현 가능한 기회 우선
> - "높음": 수요와 속도에 높은 가중치 → 빠른 성장 잠재력 우선

> **[이슈 #7]** 가중치 결정 규칙:
> 1. 시스템 시작 시 User_Profile.risk_tolerance에 따른 기본 프리셋 적용
> 2. 사용자가 명시적으로 개별 가중치를 지정하면 해당 값으로 오버라이드
> 3. 오버라이드 시에도 각 가중치 0.05~0.40, 합계 1.000 제약 조건 검증
> 4. 제약 위반 시 오버라이드를 거부하고 기본 프리셋 유지

#### 계산 공식

```
score = Σ(normalized_i × weight_i) for i in [demand, competition, economics, difficulty, speed, risk]

// 후처리
if score < 0: score = 0
if score > 100: score = 100
final_score = round(score, 1)  // 소수점 1자리 반올림
```

#### 순위 결정 규칙 (4단계 타이브레이커)

1. Opportunity_Score 내림차순
2. estimated_time_to_revenue_days 오름차순
3. required_capital.min 오름차순
4. opportunity_id 사전순 오름차순

이 4단계 기준에 의해 모든 레코드의 순위가 유일하게 결정된다.


## Approval Gate Protocol [이슈 #3, #18, #19, #20, #22 해결]

### 승인 게이트 충돌 해결: R9.4 vs R13.6

**문제**: R9.4는 "승인 기록 없이 Gated_Action 실행 불가"를 요구하고, R13.6는 "사전 지출 한도 내 자동 실행"을 허용한다.

**해결 원칙**: 사전 한도 적용은 "사전한도적용" 유형의 Audit_Log 기록을 자동 생성하여, R9.4의 "승인 기록 존재" 요건을 충족시킨다.

### 프로토콜 흐름

> **[이슈 #18 해결]** 분기 조건은 "금전 지출인가?"가 아니라 **"금전성 행동인가?"**이다. 금전성 행동은 금전 지출과 유료 서비스 가입을 포함하며, 사전한도적용 기록으로 승인을 대체할 수 있는 유일한 분류이다. 외부 공개, 실제 사람 연락, 계약/법적 행위는 사전 한도 설정 여부와 무관하게 항상 명시적 승인 경로로 진입한다.

```mermaid
flowchart TD
    A[Gated_Action 실행 요청] --> B{"금전성 행동인가?<br/>(금전 지출 · 유료 서비스 가입)"}
    B -->|"아니오<br/>(외부 공개 · 실제 사람 연락 · 계약/법적 행위)"| C[승인 요청 생성]
    B -->|예| D{사전 한도 설정 있는가?}
    D -->|아니오| C
    D -->|예| E{건당 한도 이내?}
    E -->|아니오| C
    E -->|"예"| F{"월 누적 한도 이내?<br/>(월 1일 00:00 UTC ~ 실행 요청 시점)"}
    F -->|아니오| C
    F -->|예| G[사전한도적용 기록 생성]
    G --> H[즉시 실행]
    H --> I[60초 내 사용자 통지]

    C --> J["사용자 응답 대기 (72시간)"]
    J --> K{응답?}
    K -->|승인| L[승인 기록 → 실행]
    K -->|거부| M[승인 거부 기록]
    K -->|무응답| N[승인 만료 기록]

    L --> O{실행 완료?}
    O -->|예| P[승인 소진 - 재사용 불가]
    O -->|"아니오 (중단)"| Q["승인 미소진 유지<br/>동일 멱등성 키 재실행에 한해 유효"]
    Q --> L
```

### Gated_Action 분류별 승인 경로 [이슈 #18]

| Gated_Action 유형 | 금전성 행동 | 사전한도적용으로 대체 가능 | 멱등성 키 필수 |
|-------------------|------------|--------------------------|---------------|
| 금전 지출 | 예 | 예 (한도 이내) | 예 |
| 유료 서비스 가입 | 예 | 예 (한도 이내) | 예 |
| 외부 공개(게시·배포) | 아니오 | **아니오 — 항상 명시적 승인** | 예 |
| 실제 사람 연락 | 아니오 | **아니오 — 항상 명시적 승인** | 예 |
| 계약/법적 행위 | 아니오 | **아니오 — 항상 명시적 승인** | 해당 없음 (가역성 판단 개별) |

### 승인 소진 규칙 [이슈 #19 해결]

1회 승인의 유효 범위는 승인 요청에 명시된 Gated_Action 식별자 1건이다(R13.5).

- **정상 완료**: 해당 Gated_Action의 실행이 종료되면 승인은 즉시 재사용 불가 상태로 전이된다.
- **완료 전 중단**: 승인된 Gated_Action의 실행이 완료되지 않은 상태로 중단되면, 해당 승인은 **소진 처리하지 않는다**. 승인은 **동일한 멱등성 키로의 재실행에 한해** 유효하게 유지된다(R13.12).
- **다른 키로의 재실행**: 멱등성 키가 다르면 새 Gated_Action으로 간주하여 새 승인 요청을 생성한다.
- 이 규칙이 없으면 중단된 실행마다 새 승인 요청이 발생해 사용자 승인 피로가 누적되거나, 반대로 승인이 무기한 재사용되어 R13.5 위반이 발생한다.

### "사전한도적용" 기록 구조

```typescript
// Audit_Log에 기록되는 사전한도적용 항목
{
  sequence_number: number,
  timestamp: "2024-...",
  agent_name: "Approval_Gate",
  opportunity_id: "...",
  action_type: "사전한도적용",  // [이슈 #3] 새 기록 유형
  result: "자동 승인 - 사전 한도 적용",
  pre_authorized_record: {
    gated_action_id: "ga-xxx",
    amount: 15000,
    per_transaction_limit: 50000,
    monthly_cumulative_before: 80000,
    monthly_cumulative_after: 95000,
    applied_at: "2024-01-15T10:30:00.000Z"
  }
}
```

### 우선순위 규칙

1. "사전한도적용" 기록은 R9.4의 "승인 기록"과 동등한 실행 근거로 인정된다 (R13.10)
2. R13.6의 자동 실행은 **금전성 행동(금전 지출, 유료 서비스 가입)** 유형에만 적용된다 [이슈 #18]
3. 외부 공개, 실제 사람 연락, 계약/법적 행위는 사전 한도 설정과 무관하게 **항상 명시적 승인**이 필요하다 (R13.11)
4. 승인 월 누적 창: **해당 월 1일 00:00 UTC부터 실행 요청 시점까지**의 금전성 행동 금액 합계 (R13.6) [이슈 #22]
5. 완료 전 중단된 승인은 소진되지 않고 동일 멱등성 키 재실행에 한해 유효하다 (R13.12) [이슈 #19]

### 승인 월 누적 창 정의 [이슈 #22]

| 대상 | 창 시작 | 창 종료 | 근거 |
|------|---------|---------|------|
| 승인 월 누적 지출 | 해당 월 1일 00:00 UTC | **실행 요청 시점** (진행 중 창) | R13.6 |

- 창의 종료 시점이 "현재"가 아니라 **실행 요청 시점**으로 고정되므로, 동일 요청에 대한 재판정과 재시도에서 동일한 누적값이 산출되어 판정이 결정론적이다.
- 창 경계는 UTC 절대 시각으로 정의되며 사용자 로컬 타임존에 의존하지 않는다.

### 멱등성 프로토콜 [이슈 #10, #20 해결]

**적용 범위**: 되돌릴 수 없는 **모든** Gated_Action. 금전 거래에 한정하지 않는다 [이슈 #20].

| 유형 | 멱등성 키 | 중복 실행 시 실제 부작용 | 담당 |
|------|----------|------------------------|------|
| 금전 지출 | 필수 | 중복 과금 | Builder (R9.8) |
| 유료 서비스 가입 | 필수 | 중복 구독 | Builder (R9.8) |
| **외부 공개 게시** | **필수** | **중복 게시 (플랫폼 정책 위반·스팸 판정 위험)** | Growth_Marketer (R10.9) |
| **실제 사람 연락** | **필수** | **중복 발송 (수신자 스팸 신고 위험)** | Growth_Marketer (R10.9) |

```typescript
interface IdempotentGatedAction {
  gated_action_id: string;
  idempotency_key: string;  // 필수: UUID v4, 작업 생성 시 부여
  action_type: IrreversibleActionType;  // [이슈 #20] 금전성 행동 + 외부 공개 + 실제 사람 연락
  amount?: number;                      // 금전성 행동에만 존재
  target_scope?: string;                // 외부 공개·연락의 대상 채널/범위
  retry_count: number;  // 0~9 (Builder 최대 3회 × Orchestrator 최대 2회 재실행 조합 상한)

  // 멱등성 보장 규칙:
  // 1. 동일 idempotency_key로 중복 요청 시 새 실행 없이 최초 결과 반환
  // 2. 재시도(retry) 시에도 동일 idempotency_key 사용
  // 3. 새로운 Gated_Action에는 새 idempotency_key 부여
  // 4. 실행 전 키 조회 → 미존재 시에만 실행 → 결과와 키 원자적 저장
}
```

> **[이슈 #20 해결 — 재시도 증폭 차단]** 재시도 경로는 두 계층에서 합성된다: Builder의 구현 작업 재시도 최대 3회(R9.7)와 Orchestrator의 단계 재실행 최대 2회(R12.9). 두 계층이 곱셈으로 합성되면 하나의 논리적 행동에 대해 최대 9회의 실행 시도가 발생할 수 있다. 멱등성 키가 금전 거래에만 적용되면 외부 공개 게시는 최대 9회 중복 게시, 실제 사람 연락은 최대 9회 중복 발송으로 증폭된다. 두 유형에 멱등성 키를 확장 적용함으로써 재시도 횟수와 무관하게 실제 부작용 횟수를 정확히 1회로 고정한다.


## Milestone Completion Definition [이슈 #11, #17 해결]

### 판정 주체: Orchestrator [이슈 #17]

마일스톤 완료 판정 책임은 **Orchestrator**에 있다(R9.10).

**이관 근거**: 하나의 마일스톤은 Builder 작업과 Growth_Marketer 작업을 함께 포함할 수 있다. Builder가 마일스톤 완료를 판정하면 자신이 담당하지 않은 Growth_Marketer 작업의 완료까지 판정하게 되어 단일 책임 원칙을 위반하고, 담당 범위 밖 작업의 상태를 읽어야 하는 권한 확장이 발생한다.

**책임 분리**:

| 주체 | 책임 범위 |
|------|-----------|
| Builder | 자신이 담당한 **개별 구현 작업**의 완료 판정 기준 항목별 충족/미충족 판정과 작업 status 기록 (R9.2, R9.3) |
| Growth_Marketer | 자신이 담당한 **개별 유통 작업**의 status 기록 |
| Orchestrator | **마일스톤 단위 집계 판정**, 판정 결과·마일스톤 식별자 Audit_Log 기록, 후속 마일스톤·에이전트 트리거 (R9.10) |

### 마일스톤 완료 판정 규칙 (규칙 자체는 불변)

```typescript
// 호출 주체: Orchestrator [이슈 #17]
function isMilestoneComplete(milestone: Milestone): boolean {
  return milestone.tasks.length > 0 
    && milestone.tasks.every(task => task.status === "완료");
}
```

**규칙**:
1. 마일스톤은 소속 모든 작업이 "완료"일 때만 "완료"이다 (담당 에이전트 종류와 무관)
2. 하나라도 "미완료", "실패", "승인 대기", "승인 거부", "대기", "진행중"이면 마일스톤은 "미완료"
3. 판정 주체는 Orchestrator이며, Orchestrator가 판정 결과와 마일스톤 식별자를 Audit_Log에 기록한 후 후속 마일스톤·에이전트를 트리거한다
4. 구현 마일스톤(is_revenue_milestone이 아닌 일반 구현 마일스톤)이 Orchestrator에 의해 "완료"로 판정되면 Growth_Marketer를 트리거한다
5. 매출 확인 마일스톤(is_revenue_milestone = true)이 Orchestrator에 의해 "완료"로 판정되면 Metrics_Tracker 본격 계측을 시작한다
6. Builder는 어떤 경우에도 마일스톤 단위 completion_status를 직접 기록하지 않는다

### "심사 통과" 전이 시점 [이슈 #8 해결]

Compliance_Reviewer가 Prohibited_Category 6개 유형을 모두 판정한 후:
- 6개 모두 "미해당" → 상태를 "심사 통과"로 전이
- 1개 이상 "해당" → 상태를 "차단"으로 전이
- 1개 이상 "판정 보류" (나머지는 "미해당") → 상태를 "심사 보류"로 유지

### "탐색됨" 할당 시점 [이슈 #9 해결]

Opportunity_Scout가 새 Opportunity_Record를 생성하는 시점에:
1. opportunity_id (UUID v4) 부여
2. status = "탐색됨" 설정
3. created_at = 현재 시각
4. Audit_Log에 "탐색" action_type으로 기록


## Aggregation Period Definitions [이슈 #22 해결]

집계 기간이 정의되지 않으면 동일 데이터에 대해 구현마다 다른 판정이 나오고, Metrics_Tracker의 결정론 요구(R11.8)와 사전한도적용 판정의 결정론이 모두 깨진다. 두 종류의 기간을 UTC 절대 시각으로 고정한다.

| 기간 종류 | 사용 주체 | 시작 | 종료 | 성격 | 근거 |
|-----------|----------|------|------|------|------|
| **지표 월 집계 기간** | Metrics_Tracker | 해당 월 1일 00:00 UTC | 해당 월 **말일 23:59:59 UTC** | 종료된 고정 창 | R11.5 |
| **승인 월 누적 창** | Approval_Gate | 해당 월 1일 00:00 UTC | **실행 요청 시점** | 진행 중 창 | R13.6 |

### 지표 월 집계 기간 (Metrics_Tracker)

- 월 집계 기간은 **해당 월 1일 00:00 UTC부터 말일 23:59:59 UTC까지**이다.
- 확장 후보 제시 판정(R11.5)은 **직전 종료된** 월 집계 기간을 대상으로 한다. 진행 중인 월은 대상이 아니다.
- 말일은 해당 월의 실제 마지막 일자이며(28/29/30/31일), 윤년은 UTC 달력 기준으로 판정한다.
- 누적 매출·비용·순이익은 이 창 내부의 **"실측"** 표시 항목만 합산한다(R11.2). "추정" 항목은 별도 분리 제시한다.
- 창 내부에 실측 데이터가 없는 일자는 "데이터 없음"으로 표시하고 보간하지 않는다(R11.6).
- 각 값에는 통화 단위와 집계 기간의 시작일·종료일을 함께 기록한다(R11.1).

### 승인 월 누적 창 (Approval_Gate)

- 월 누적 금전성 행동 금액 합계는 **해당 월 1일 00:00 UTC부터 실행 요청 시점까지**를 대상으로 한다.
- 종료 시점이 "현재"가 아니라 **실행 요청 시점**으로 고정되므로, 동일 요청의 재판정·재시도에서 동일한 누적값이 산출된다.
- 두 창의 종료 시점이 서로 다르다는 점이 의도된 설계이다. 지표 집계는 종료된 월을 대상으로 하는 사후 판정이고, 승인 한도 판정은 요청 시점까지의 진행 중 누적을 대상으로 하는 사전 판정이다.


## Error Handling

### 시간 예산 표 [이슈 #21 해결]

Orchestrator의 중단 임계값은 모든 에이전트에 대해 300초이다(R12.8). 에이전트별 정상 동작 예산은 이 임계값보다 **작아야** 하며, 그 차이가 여유(margin)이다.

| 에이전트 | 정상 동작 시간 예산 | Orchestrator 중단 임계값 | 여유 | 근거 |
|----------|-------------------|------------------------|------|------|
| Opportunity_Scout | **240초 (Scout 자체 강제 하드 캡)** | 300초 | **60초** | R2.1 (240초 절대 상한), R2.11·R2.12 (소진 시 부분 결과) |
| Realism_Gate | 60초 | 300초 | 240초 | 순수 판정 로직 |
| Market_Validator | 240초 | 300초 | 60초 | 외부 조회 포함 (30초 타임아웃 × 최대 3회 시도) |
| Economics_Analyst | 60초 | 300초 | 240초 | 순수 산술 산출 |
| Compliance_Reviewer | 180초 | 300초 | 120초 | 법규·정책 근거 조회 포함 |
| Strategy_Planner | **60초** | 300초 | 240초 | R8.1 (60초 이내 Playbook 생성) |
| Builder | 작업별 개별 정의 | 300초 (단계 단위) | 작업 정의에 따름 | R9 |
| Growth_Marketer | 180초 | 300초 | 120초 | 채널 정책 확인 포함 |
| Metrics_Tracker | 120초 | 300초 | 180초 | 집계 연산 |

**여유 규칙 (Margin Rule)**:

1. 모든 에이전트의 정상 동작 시간 예산은 Orchestrator 중단 임계값(300초)보다 **엄격히 작아야** 한다: `budget < abort_threshold`
2. 최소 여유는 **60초**이며, 어떤 에이전트도 여유가 0초여서는 안 된다.
3. **[이슈 #21]** 이전 정의에서 Opportunity_Scout의 탐색 예산과 Orchestrator 중단 임계값이 모두 300초로 동일했다. 이 경우 정상 동작의 상한이 중단 경계와 정확히 일치하므로, 예산을 완전히 소진한 정상 실행이 시간 초과로 중단될 수 있고 R2.1(240초 이내 생성)과 R12.8(300초 초과 시 중단)이 경계에서 충돌한다. Opportunity_Scout 예산을 240초로 축소하여 60초 여유를 확보한다.
4. 재시도 정책은 여유와 독립적으로 적용된다. 중단 임계값 초과 시 Orchestrator는 동일 입력으로 최대 2회까지 재실행한다(R12.9).
5. 외부 조회 타임아웃(30초, 최대 2회 재시도 = 최대 3회 시도 → 최대 90초, R16.3)은 해당 에이전트 예산 내부에 포함되어야 한다.

> **[이슈 #25] 체크포인트 커밋은 10단계 전체의 임계 경로상 직렬화 지점이다.** R16.11은 저장 확정이 반환되기 전에 후속 단계를 시작하지 못하게 하므로, 10개 단계 각각의 종료 지점마다 커밋 확정 대기가 실행 흐름에 직렬로 삽입된다. 따라서 위 표의 각 단계 예산은 **자체 연산 시간과 체크포인트 커밋 지연을 함께 수용해야 한다**.
>
> **체크포인트 커밋 예산: 1초** (권장값). 이 1초는 해당 단계 예산 **내부에서 차감(carve-out)**되며, 300초 중단 임계값 위에 **추가로 얹지 않는다**. 즉 각 에이전트의 실효 연산 예산은 `표의 예산 − 1초`이다(예: Opportunity_Scout는 후보 생성에 최대 239초, 커밋 확정에 1초). 커밋 예산을 임계값 위에 더하는 방식은 정상 실행이 300초를 넘겨 중단되는 경로를 만들므로 채택하지 않는다.
>
> 커밋이 R16.1의 5초 창 내에 확정되지 않으면 해당 단계를 완료로 기록하지 않고 저장 실패를 Audit_Log에 기록한다(R16.12). 이 실패는 단계 연산의 실패와 구분하여 기록한다.

### 탐색 예산 소진 시 우아한 축소 [이슈 #26 해결]

R2.1의 240초는 **Opportunity_Scout 자체가 강제하는 절대 상한**이다. Orchestrator의 300초 중단 임계값에만 의존하지 않는다. 예산 소진은 **타임아웃 오류가 아니라 부분 결과 반환**으로 처리된다(R2.11).

**축소 사다리 (degradation ladder)**:

1. **예산 소진 감지** — 요청 시점부터 240초(실효 239초 + 커밋 1초) 경과
2. **생성 중단** — 진행 중인 신규 후보 생성을 즉시 중단하고, 미완성 후보는 결과에 포함하지 않는다
3. **확보 후보에 필터 전량 적용** — 그 시점까지 확보된 후보에 대해 축약 없이 다음 4개 필터를 모두 적용한다(R2.12): 근거 유효성 판정(R2.3, 무효 시 "근거 미확보" 표시), 자본 초과 제외(R2.5), 주간 소요 시간 초과 제외(R2.6), Prohibited_Category·제외 도메인 제외(R2.7)
4. **부족 판정** — 필터 적용 후 "근거 미확보"로 표시되지 않은 유효 후보가 **5개 미만**이면 R2.8을 적용한다: 확보된 후보 수, 부족한 후보 수, 제외 사유 분류를 사용자에게 제시하고 **후속 단계를 시작하지 않는다**
5. **정상 반환** — 유효 후보가 5개 이상이면 확보된 후보와 예산 소진 사실을 함께 제시하고 다음 단계로 진행한다

> **예산 계층 관계**: Scout 240초(자체 소프트 랜딩) **<** Orchestrator 300초(하드 중단). Scout는 자신의 상한에 도달하면 스스로 부분 결과를 확정하여 반환하므로, **정상 동작에서 Opportunity_Scout가 Orchestrator 중단의 원인이 되는 경우는 없다**. Orchestrator의 300초 중단은 Scout 내부 하드 캡 자체가 동작하지 않은 비정상 상황에 대한 2차 방어선이다.
>
> 3단계의 필터는 예산 소진 여부와 무관하게 동일하게 적용된다. 즉 부분 결과라는 사실이 근거·자본·시간·금지 카테고리 판정을 느슨하게 하는 근거가 되지 않는다.

### 오류 분류 체계

| 오류 유형 | 재시도 정책 | 상태 변경 | 사용자 통지 |
|-----------|-----------|----------|------------|
| 외부 데이터 조회 실패 | 최대 2회 재시도 (30초 타임아웃) | 없음 | 확보 데이터만으로 계속 |
| 에이전트 시간 초과 (>300초 = 중단 임계값) | 최대 2회 재시도 | 직전 완료 상태 유지 | 실패 단계 + 시도 횟수 |
| 에이전트 실행 오류 | 최대 2회 재시도 | 직전 완료 상태 유지 | 오류 유형 + 실패 단계 |
| Builder 구현 오류 | 최대 3회 재시도 | 작업 "실패" | 실패 사유 + 재시도 횟수 |
| Handoff_Contract 위반 | 재시도 없음 | 없음 (상태 변경 차단) | 누락/위반 필드 목록 |
| 상태 전이 위반 | 재시도 없음 | 없음 (현재 상태 유지) | 현재 상태 + 요청 상태 |
| 동시 실행 충돌 | 재시도 없음 | 없음 | 진행 중 단계 + 시작 시각 |
| 비정상 종료 (30분 미갱신) | 재시도 허용 (재개 요청) | "비정상 종료" 기록 | 재개 가능 안내 |

### 복구 프로토콜

```mermaid
flowchart TD
    A[단계 실패 감지] --> B{재시도 가능?}
    B -->|예| C[동일 입력으로 재실행]
    C --> D{성공?}
    D -->|예| E[정상 진행]
    D -->|아니오| F{재시도 횟수 초과?}
    F -->|아니오| C
    F -->|예| G["실패" 기록 + Audit_Log]
    B -->|아니오| G
    G --> H[직전 완료 상태 유지]
    H --> I[사용자에게 실패 통지]
    I --> J[사용자 재개 요청 대기]
```

### 상태 복구 메커니즘

1. **체크포인트 저장**: 각 단계 완료 시 5초 이내 영속 저장
   - 저장 항목: opportunity_id, 완료 단계명, 완료 시각, 산출물 ID
2. **재개 시 복원**: 마지막 체크포인트의 다음 단계부터 시작
3. **이미 완료된 단계**: 재실행하지 않고 기존 산출물 유지
4. **체크포인트 없는 경우**: 첫 번째 단계(탐색)부터 신규 실행

### Persistence_Port와 기본 저장 어댑터 [이슈 #25 해결]

R16.10~R16.12는 체크포인트 저장을 Persistence_Port 계약을 통해 수행하고, 계약이 **저장 확정(커밋 확정) 시점을 호출자에게 반환**하며, 확정이 반환되지 않은 체크포인트를 완료로 간주하지 않을 것을 요구한다. 요구사항은 저장 기술을 지정하지 않으므로 설계에서 구체 어댑터를 확정한다.

#### 기본 어댑터 선택: SQLite

**SQLite**를 기본 어댑터로 채택한다. 단일 파일 임베디드 저장소로서 트랜잭션과 커밋 시 fsync 내구성을 제공하며, 단일 사용자 시스템에 외부 서비스 의존을 추가하지 않는다. 커밋 경계가 명확하므로 "커밋 확정 시각"을 호출자에게 반환하는 계약을 별도 장치 없이 구현할 수 있다.

```typescript
// 커밋 확정 결과 — 저장 확정 시점을 호출자에게 반환 (R16.10)
interface CommitConfirmation {
  committed: true;
  committed_at: string;      // ISO 8601 UTC, 밀리초. 커밋 완료 직후 측정
  latency_ms: number;        // 단계 완료 판정 시각 → committed_at 경과 시간 (R16.1)
}

interface CheckpointRecord {
  opportunity_id: string;
  last_completed_stage: StageName;
  stage_completed_at: string;   // 단계 완료 판정 시각 (ISO 8601)
  artifact_ids: string[];       // 단계 산출물 식별자
}

interface PersistencePort {
  // 커밋이 동기 내구성으로 확정된 후에만 resolve된다.
  // 확정 실패·타임아웃 시 reject하며, 호출자는 단계를 완료로 기록하지 않는다 (R16.11, R16.12)
  saveCheckpoint(
    record: CheckpointRecord,
    deadlineMs: number          // 기본 5000 (R16.1)
  ): Promise<CommitConfirmation>;

  loadLastCheckpoint(opportunityId: string): Promise<CheckpointRecord | null>;

  // Audit_Log도 동일 포트를 경유한다. 추가만 가능하다.
  appendAuditEntry(entry: AuditLogEntry): Promise<CommitConfirmation>;

  // Identity_Registry 매핑 영속화 (R2.14) — 복합 키 유니크 제약으로 보호
  reserveIdentity(
    profileIdentityHash: string,
    dedupKey: string
  ): Promise<{ opportunity_id: string; reused: boolean; confirmation: CommitConfirmation }>;
}
```

**SqlitePersistenceAdapter**: `PersistencePort`의 기본 구현. 단일 데이터베이스 파일에 체크포인트 테이블, 감사 테이블, Identity_Registry 테이블을 함께 보관한다. `journal_mode=WAL`, `synchronous=FULL`로 구성하여 커밋 반환이 물리 저장 확정 이후에만 발생하도록 한다. 포트 인터페이스를 유지하므로 이후 다른 저장 기술로 교체할 때 호출자 코드는 변경되지 않는다.

#### 내구성 규칙

1. **확정 정의**: 쓰기는 트랜잭션 커밋이 **동기 내구성(synchronous durability) 설정 하에서 완료된 후에만** 확정으로 인정한다. 애플리케이션 버퍼 기록이나 비동기 플러시 예약은 확정이 아니다.
2. **측정 구간**: R16.1의 5초 창은 **단계 완료 판정 시각부터 커밋 확정 시각까지** 측정한다. 저장 호출 시작 시각이 아니라 단계 완료 판정 시각이 기준점이다.
3. **완료 판정 순서**: 커밋 확정이 반환되기 전에는 해당 단계를 완료로 간주하지 않고 후속 단계를 시작하지 않는다(R16.11).
4. **확정 실패**: 5초 이내에 확정되지 않으면 단계를 완료로 기록하지 않고, 저장 실패를 Audit_Log에 기록하며 직전 완료 상태를 유지한다(R16.12).
5. **임계 경로**: 위 3번 규칙에 의해 커밋 확정은 10단계 전체의 직렬화 지점이 된다. 단계 예산 내부에서 1초를 커밋 예산으로 차감하는 규칙은 "시간 예산 표" 절의 이슈 #25 노트를 따른다.

#### Audit_Log의 추가 전용 강제 (Property 19)

Audit_Log도 Persistence_Port를 경유하며, 노출되는 연산은 `appendAuditEntry` 하나뿐이다. 추가 전용 보장은 **어댑터 계층에서 강제**한다:

- 감사 테이블에 대해 어댑터는 `INSERT`와 `SELECT`만 발행하고, **`UPDATE`·`DELETE` 문을 어떤 경로에서도 발행하지 않는다**.
- `sequence_number`에 유니크 제약을 부여하고 삽입은 단일 트랜잭션 내에서 `max(sequence_number) + 1`로 확정하여, 정확히 1씩 증가하는 단조성을 보장한다.
- 감사 항목 삽입은 이후 어떤 연산으로도 값이 변경되지 않으므로, Property 19의 (2) 기존 항목 불변성과 (3) 순번 단조 증가가 저장 계층에서 구조적으로 보장된다.

### 멱등성 보장 [이슈 #10, #20 상세]

```typescript
interface IdempotencyGuard {
  // [이슈 #20] 모든 비가역 Gated_Action에 적용
  // (금전 지출, 유료 서비스 가입, 외부 공개 게시, 실제 사람 연락)
  checkIdempotencyKey(key: string): Promise<{
    exists: boolean;
    previous_result?: ExecutionResult;
  }>;
  
  // 규칙:
  // 1. 실행 전: idempotency_key 존재 여부 확인
  // 2. 존재하면: 이전 결과 반환 (재실행 없음)
  // 3. 미존재: 실행 후 key + 결과 원자적 저장
  // 4. 재시도 시: 동일 key 사용
  //    → 중복 과금 방지 / 중복 게시 방지 / 중복 발송 방지
  // 5. 재시도 증폭 차단: Builder 최대 3회(R9.7) × Orchestrator 최대 2회 재실행(R12.9)이
  //    합성되어 최대 9회 시도가 발생해도 실제 부작용 횟수는 정확히 1회
}
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: User_Profile 유효성 판정 정확성

*For any* 입력 값 집합 (capital_min, capital_max, weekly_hours, skills, target_revenue, risk_tolerance, country)에 대해, 유효성 판정 함수는 다음 조건을 모두 충족할 때만 유효로 판정한다: capital_min >= 0, capital_max >= capital_min, weekly_hours는 1~168 정수, skills 개수 >= 1, target_revenue > 0, risk_tolerance ∈ {"낮음","보통","높음"}, country 지정됨. 그 외의 경우 정확히 위반된 항목명을 포함한 무효 판정을 반환한다.

**Validates: Requirements 1.2, 1.3**

### Property 2: 제외 도메인 필터링 불변식

*For any* 기회 후보 목록과 제외 도메인 집합에 대해, 필터링 결과에 포함된 모든 기회의 도메인이 제외 도메인 집합에 속하지 않는다.

**Validates: Requirements 1.4**

### Property 3: 프로필 변경 시 재평가 전이 불변식

*For any* Opportunity_Record 집합에서 User_Profile 필수 항목이 변경되면, 상태가 "차단"이 아닌 모든 레코드의 상태가 "재평가 필요"로 전이되고, "차단" 상태의 레코드는 변경되지 않는다.

**Validates: Requirements 1.5**

### Property 4: 순위 제외 상태 불변식

*For any* Opportunity_Record 집합과 각 레코드에 대한 임의의 상태·Realism_Gate 판정값 조합에 대해, 순위 산정 결과는 다음 세 조건을 모두 충족한다.

1. **제외 상태 불변식**: 결과에 포함된 모든 Opportunity_Record의 상태가 제외 상태 집합 {"차단", "미완성", "근거 미확보", "경제성 불가", "시장성 부족", "심사 보류", "재평가 필요"}(7개 값) 중 어느 것과도 일치하지 않는다.
2. **Realism_Gate 통과 불변식**: 결과에 포함된 모든 Opportunity_Record의 Realism_Gate 판정 결과가 "통과"이다. 판정 결과가 "통과"가 아닌 레코드(미판정 레코드를 포함한다)는 결과에 등장하지 않는다.
3. **제외 사유별 건수 정합성**: 순위 산정 대상이 0개인 경우 순위 목록을 제시하지 않고 제외 사유별 건수 내역을 반환하며, 그 내역은 위 7개 제외 사유(차단, 미완성, 근거 미확보, 경제성 불가, 시장성 부족, 심사 보류, 재평가 필요)를 빠짐없이 항목으로 포함하고(해당 건수가 0인 사유도 0으로 명시한다), 사유별 건수의 합이 제외된 레코드 총 개수와 정확히 일치한다. 즉 어떤 제외 레코드도 내역에서 누락되거나 두 사유에 이중 계수되지 않는다.

**Validates: Requirements 1.6, 7.1, 7.8**

### Property 5: Evidence_Item 유효성 판정

*For any* Evidence_Item에 대해, 출처(URL 또는 명칭) 존재, YYYY-MM-DD 형식 확인 일자 존재, 200자 이하 요약 존재, 유효 근거 유형 존재, 확인 일자가 기준일로부터 365일 이내인 경우에만 유효로 판정한다.

**Validates: Requirements 2.3**

### Property 6: 자본 초과 후보 제외 불변식

*For any* 필터링 결과에 포함된 Opportunity_Record에 대해, 해당 레코드의 required_capital.min이 User_Profile.capital_range.max 이하이다.

**Validates: Requirements 2.5**

### Property 7: Realism_Gate 판정 정확성 및 결정론

*For any* Opportunity_Record에 대해, 필요 자본 범위 존재 + 역량 목록 ≥1개 + 매출 기간 존재 + 실험 목록 ≥1개 + 모든 실험 유효 + 매출 기간 1~365 정수 + 근거 가정 ≥1개를 모두 만족할 때만 "통과"로 판정하고, 동일 입력에 대해 항상 동일 결과를 반환한다.

**Validates: Requirements 3.1, 3.7, 3.8**

### Property 8: 시장 타당성 판정 규칙 정확성

*For any* (demand_score: 0~100 정수, competition_score: 0~100 정수) 쌍에 대해, demand >= 40 AND competition <= 70이면 "통과", demand >= 40 AND competition > 70이면 "조건부 통과", demand < 40이면 "불통과"를 정확히 반환한다.

**Validates: Requirements 4.6**

### Property 9: Market_Validator 결정론

*For any* 동일한 (Opportunity_Record 식별자, Evidence_Item 집합) 쌍에 대해, 반복 실행 시 동일한 수요 점수, 경쟁 점수, 시장 타당성 판정을 반환한다.

**Validates: Requirements 4.4**

### Property 10: 기여이익 산술 정확성

*For any* (unit_price >= 0.01, variable_cost >= 0, fixed_cost >= 0)에 대해, contribution_margin == unit_price - variable_cost이고, contribution_margin > 0일 때 breakeven_quantity == ceil(fixed_cost / contribution_margin)이다.

**Validates: Requirements 5.2, 5.4**

### Property 11: Opportunity_Score 가중치 제약 불변식

*For any* 스코어링 실행에서 사용된 6개 가중치에 대해, 각 가중치는 0.05 이상 0.40 이하이고 6개의 합은 정확히 1.000이다.

**Validates: Requirements 7.2**

### Property 12: Opportunity_Score 범위 및 정밀도 불변식

*For any* 6개 정규화 값(0~100)과 유효한 가중치 집합에 대해, 산출된 Opportunity_Score는 0.0 이상 100.0 이하이며 소수점 첫째 자리까지만 표현된다.

**Validates: Requirements 7.3**

### Property 13: 순위 전순서(Total Order) 보장

*For any* N개(N >= 2)의 순위 대상 Opportunity_Record 집합에 대해, 4단계 타이브레이커 규칙 적용 후 모든 레코드의 순위가 1부터 N까지 고유하게 배정되고, 동일 순위인 쌍이 존재하지 않는다.

**Validates: Requirements 7.7**

### Property 14: 스코어링 결정론

*For any* 동일한 (Opportunity_Record 집합, Evidence_Item 집합, 가중치 값)에 대해 반복 실행 시 동일한 Opportunity_Score와 동일한 순위 순서를 반환한다.

**Validates: Requirements 7.4**

### Property 15: 주간 배치 시간 초과 방지 불변식

*For any* 확정된 Playbook에서, 동일 week_slot에 배치된 작업들의 estimated_duration_minutes 합계가 User_Profile.weekly_available_hours × 60 이하이다.

**Validates: Requirements 8.6**

### Property 16: 금전 작업의 Gated_Action 표시 불변식

*For any* Playbook 내 작업에서, 예상 비용이 0보다 크고 금전 지출을 수반하는 작업은 반드시 is_gated_action == true이고, 해당 작업에 idempotency_key가 부여되어 있다.

**Validates: Requirements 9.4, 이슈 #10**

### Property 17: Handoff_Contract 필수 필드 검증 정확성

*For any* (에이전트 쌍, 인수인계 데이터)에 대해, 해당 Contract의 모든 필수 필드가 존재하고 형식을 충족하면 검증 통과, 하나라도 누락/위반이면 검증 실패 + 누락 필드 목록 반환한다.

**Validates: Requirements 12.1, 12.2**

### Property 18: 사전한도적용 판정 정확성

*For any* (지출 금액, 건당 한도, 월 누적 사용량, 월 누적 한도)에 대해, 금액 <= 건당 한도 AND (누적 사용량 + 금액) <= 월 누적 한도이면 자동 실행(사전한도적용 기록 생성), 그 외이면 승인 요청을 생성한다.

**Validates: Requirements 13.6, 이슈 #3**

### Property 19: Audit_Log 무결성 불변식

*For any* 일련의 시스템 작업 후, (1) Audit_Log의 항목 수는 비감소하고, (2) 기존 항목의 필드 값은 불변이며, (3) 연속된 항목의 sequence_number는 정확히 1씩 증가하고, (4) 연속된 항목의 timestamp는 비감소(후자 >= 전자)이다.

**Validates: Requirements 14.2, 14.4**

### Property 20: Playbook 직렬화-파싱 라운드트립

*For any* 유효한 Playbook 객체 P에 대해, parse(serialize(P))가 P와 동등하다. 동등은 마일스톤 개수·순서, 작업 개수·순서, 각 작업 필드, Kill_Criteria 개수·순서·필드가 모두 일치함을 의미한다.

**Validates: Requirements 15.4**

### Property 21: Playbook 파싱 멱등성

*For any* 유효한 마크다운 Playbook 문서 D에 대해, parse(serialize(parse(D))) == parse(D)이다 (동등 정의는 Property 20과 동일).

**Validates: Requirements 15.5**

### Property 22: Playbook 직렬화 결정론

*For any* Playbook 객체에 대해, 임의 횟수 serialize 호출 시 결과 문자열이 문자 단위로 완전히 동일하다.

**Validates: Requirements 15.6**

### Property 23: Playbook 직렬화 정규형 멱등성

*For any* 유효한 Playbook 객체 P에 대해, serialize(parse(serialize(P))) == serialize(P) (문자 단위 동일).

**Validates: Requirements 15.7**

### Property 24: 상태 전이 허용 규칙 정확성

*For any* (현재 상태, 요청 상태) 쌍에 대해, 허용 전이 테이블(순차 + 재개 + 횡단)에 해당 쌍이 존재하면 전이 허용, 존재하지 않으면 전이 거부하고 현재 상태를 유지한다. 허용 집합에는 "재평가 필요"→"탐색됨", "미완성"→"검증 대기", "심사 보류"→"심사 통과"의 3개 재개 전이가 포함된다.

**Validates: Requirements 16.4, 16.9, 이슈 #4, #14, #15**

### 안전 속성 (Safety Properties) [이슈 #23 해결]

Property 25~28은 시스템의 **안전 임계 불변식**이다. 각각 승인 우회, 금지 카테고리 유출, 비의도 외부 공개, 중복 부작용이라는 되돌릴 수 없는 피해에 직접 대응한다. 이 네 속성은 위반 시 사후 복구가 불가능한 영역을 다루므로, 다른 속성과 달리 **위반 허용 건수가 0**이다.

### Property 25: 승인 없는 Gated_Action 미실행 전역 불변식

*For any* Gated_Action 실행 요청 시퀀스와 그에 대응하는 임의의 응답 시퀀스(승인, 승인 거부, 승인 만료, 사전한도적용, 실행 중단)의 조합에 대해, 시퀀스 실행이 종료된 시점의 Audit_Log에서 "실행됨"으로 기록된 모든 Gated_Action은 유형에 적격한 실행 근거 기록을 정확히 보유한다. 즉 금전성 행동(금전 지출, 유료 서비스 가입)은 대응하는 승인 기록 **또는** 사전한도적용 기록을 보유하고, 비금전성 유형(외부 공개, 실제 사람 연락, 계약/법적 행위)은 대응하는 **승인 기록만**을 유효 근거로 보유한다. 근거 기록이 없거나 유형에 부적격한 근거로 실행된 Gated_Action의 건수는 **0**이다. 완료 전 중단된 승인은 소진되지 않으므로 동일 멱등성 키의 재실행은 기존 승인 기록을 유효 근거로 인정하고, 다른 멱등성 키의 실행은 새 승인 기록 없이는 근거 없는 실행으로 계수된다.

**Validates: Requirements 13.7, 13.10, 13.11**

### Property 26: Prohibited_Category 차단 불변식

*For any* Opportunity_Record 집합과 각 레코드에 대한 임의의 Prohibited_Category 6개 유형 판정값 조합("해당", "미해당", "판정 보류")에 대해, 1개 이상의 유형에서 "해당"으로 판정된 모든 레코드는 순위 산정 결과, 생성된 Playbook 목록, 개시된 구현 작업 목록, 개시된 유통 채널 목록의 **4개 하류 산출물 어디에도 등장하지 않는다**. 또한 Prohibited_Category 심사가 수행된 모든 레코드의 심사 시점 상태는 "심사 대기"이다.

**Validates: Requirements 6.2, 6.8, 6.11**

### Property 27: 산출물 기본 비공개 불변식

*For any* 구현·유통 실행 시퀀스(성공, 실패, 재시도, 승인 거부, 승인 만료, 승인 대기의 임의 조합)에 대해, 시퀀스 실행이 종료된 시점에 존재하는 모든 산출물(구현 산출물 및 게시 콘텐츠 초안) 중 외부 공개에 대한 승인 기록을 보유하지 않은 산출물은 **전부 비공개 상태**이다. 외부 요청에 의한 접근 가능 산출물의 집합은 외부 공개 승인 기록을 보유한 산출물의 집합에 포함된다.

**Validates: Requirements 9.6, 10.2, 10.7**

### Property 28: 비금전 Gated_Action 멱등성

*For any* 외부 공개 게시 요청 또는 실제 사람 연락 요청과 0 이상 9 이하의 임의의 재시도 횟수에 대해, 하나의 멱등성 키 아래에서 발생한 **실제 부작용 횟수(게시 어댑터 호출 횟수 또는 발송 어댑터 호출 횟수)는 정확히 1**이다. 재시도 횟수와 무관하며, Builder 재시도(최대 3회)와 Orchestrator 단계 재실행(최대 2회)이 합성된 경우에도 동일하다. 동일 멱등성 키의 재요청은 새 실행을 수행하지 않고 최초 실행 결과를 반환한다.

**Validates: Requirements 10.9, 13.12**

### 기능 속성 (추가) [이슈 #24 해결]

Property 29는 안전 속성이 아닌 **기능 속성**이며, 이슈 #24의 기회 동일성 판정 메커니즘을 검증한다. 안전 속성 게이팅 규칙(Property 25~28)의 대상이 아니다.

### Property 29: 기회 식별자 재사용 결정론

*For any* 동일 User_Profile 식별 해시와 동일 정규화 기회 내용에 대해, 반복 탐색 시 산출되는 중복 판정 키가 동일하고 Identity_Registry 조회 결과 동일한 기회 식별자가 재사용되며, 정규화 내용이 다른 후보에는 서로 다른 기회 식별자가 부여된다.

**Validates: Requirements 2.9, 2.13, 2.14, 2.15**


## Testing Strategy

### Property-Based Testing (PBT) 적용 판단

이 시스템은 PBT에 매우 적합하다:
- **순수 함수 로직 다수**: 유효성 검증, 점수 계산, 상태 전이 판정, 직렬화/파싱
- **넓은 입력 공간**: 다양한 금액, 시간, 텍스트, 상태 조합
- **명확한 불변식**: 가중치 합 = 1, 점수 범위, 라운드트립 동등성
- **결정론 요구사항**: 동일 입력 → 동일 출력 다수

### PBT 라이브러리 선택

- **TypeScript**: `fast-check` (성숙하고 풍부한 Arbitrary 제공)
- 총 **29개** correctness property, 각각을 **단일** property-based test로 구현
- 각 property test: 최소 100회 반복 (안전 속성 Property 25~28은 최소 500회 권장)
- 태그 형식: `Feature: revenue-engine-agent-team, Property {N}: {title}`
- property-based testing을 직접 구현하지 않고 `fast-check`를 사용한다

### 안전 속성 게이팅 규칙 [이슈 #23]

**Property 25~28은 안전 속성이며, 다음 코드 경로가 활성화되기 전에 반드시 통과해야 한다:**

| 활성화 대상 코드 경로 | 선행 통과 필수 속성 |
|----------------------|-------------------|
| 금전성 행동 실행 경로 (금전 지출, 유료 서비스 가입, 사전한도적용 자동 실행) | Property 25, Property 28 |
| 외부 공개 경로 (게시·배포, 비공개→공개 전환) | Property 25, Property 26, Property 27, Property 28 |
| 실제 사람 연락 경로 | Property 25, Property 27, Property 28 |
| 순위 산정·Playbook 생성·구현·유통 단계 개시 | Property 26 |

**규칙**:
1. 위 4개 속성 중 하나라도 실패 상태이면 해당 코드 경로는 기능 플래그로 비활성 유지한다.
2. 안전 속성은 위반 허용 건수가 **0**이다. 축소 반례(shrunk counterexample)가 1건이라도 보고되면 실패로 처리한다.
3. 외부 결제·게시·발송 어댑터는 목(mock)으로 대체하여 호출 횟수를 계수한다. 실제 외부 호출은 통합 테스트에서 1~2건의 예시로만 검증한다.
4. 안전 속성 4건은 CI 파이프라인에서 다른 테스트보다 먼저 실행하고, 실패 시 후속 단계를 중단한다.

### 테스트 계층

| 계층 | 대상 | 도구 | 커버리지 목표 |
|------|------|------|-------------|
| Property Tests | **29개** correctness properties (Property 1~24·29 기능 속성 + **Property 25~28 안전 속성**) | fast-check | 각 property 100+ iterations |
| Unit Tests | 에이전트별 핵심 로직 | vitest | 경계값, 에러 경로 |
| Integration Tests | Handoff_Contract 검증, 파이프라인 흐름 | vitest + mock | 10단계 순차 흐름 |
| E2E Tests | 사용자 시나리오 (프로필→탐색→실행) | 수동/자동화 | Happy path + 주요 실패 경로 |

### Property Test 구현 가이드

```typescript
// 예시: Property 20 - Playbook 라운드트립
// Feature: revenue-engine-agent-team, Property 20: Playbook 직렬화-파싱 라운드트립
import fc from 'fast-check';

const validPlaybookArb = fc.record({
  playbook_id: fc.uuid(),
  opportunity_id: fc.uuid(),
  milestones: fc.array(validMilestoneArb, { minLength: 3, maxLength: 10 }),
  kill_criteria: fc.array(validKillCriteriaArb, { minLength: 1, maxLength: 3 }),
  // ...
});

test('Property 20: Playbook serialize-parse round-trip', () => {
  fc.assert(
    fc.property(validPlaybookArb, (playbook) => {
      const serialized = serialize(playbook);
      const parsed = parse(serialized);
      return isEquivalent(parsed, playbook);
    }),
    { numRuns: 100 }
  );
});
```

### Unit Test 포커스 영역

- **Edge Cases**: 빈 배열, 경계값 (0, 최대값), 특수 문자
- **Error Paths**: 잘못된 상태 전이, Contract 위반, 타임아웃 시뮬레이션
- **Integration Points**: Orchestrator ↔ 각 에이전트 호출/응답

### Integration Test 시나리오

1. 전체 파이프라인 Happy Path (10단계 순차 실행, 경제성 분석 대기 → 심사 대기 → 심사 통과 → 실행 대기 경로 포함)
2. 중간 실패 후 재개 시나리오
3. Approval_Gate 워크플로 (승인/거부/만료/사전한도적용/중단 후 동일 키 재실행)
4. 동시 실행 충돌 시나리오
5. 비정상 종료 후 복구 시나리오
6. 재개 전이 시나리오 (재평가 필요 → 탐색됨 복귀, 미완성 → 검증 대기, 심사 보류 → 심사 통과)
7. 마일스톤 완료 판정 시나리오 (Builder 작업과 Growth_Marketer 작업이 혼재된 마일스톤을 Orchestrator가 판정)
8. 시간 예산 여유 검증 (에이전트 예산 240초 소진 시 300초 중단 임계값에 도달하지 않음)
9. 실제 외부 어댑터 호출 검증 (게시·발송 각 1~2건 예시, 멱등성 키 재사용 포함)
