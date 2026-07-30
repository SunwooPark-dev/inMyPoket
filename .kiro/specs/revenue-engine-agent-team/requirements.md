# Requirements Document

## Introduction

Revenue_Engine은 사용자의 보유 역량·자본·가용 시간·리스크 허용도를 입력받아, **현실적이고 근거가 있는 수익 기회**를 발굴·검증·순위화하고, 선택된 기회를 실행 계획으로 전환하여 **실제 구현·출시·수익 계측·개선/중단 판단까지** 수행하는 다중 에이전트 팀 시스템이다.

시스템은 역할이 명확히 분리된 에이전트(기회 탐색, 시장 검증, 수익 구조 분석, 컴플라이언스 심사, 전략 기획, 구현, 그로스, 지표 추적)와 이들 사이의 인수인계 계약(Handoff_Contract), 그리고 금전 지출·법적 리스크·외부 공개·실제 사람 접촉 시점에 사람이 개입하는 승인 게이트(Approval_Gate)로 구성된다.

시스템의 산출물은 "일반적인 아이디어 목록"이 아니라, 필요 자본·필요 역량·최초 매출 도달 예상 기간·반증 가능한 검증 실험·리스크가 명시된 구조화된 기회 기록(Opportunity_Record)과 실행 가능한 플레이북(Playbook)이다.

### 범위 외 (Non-Goals)

- 금융·투자 자문 및 수익 보장 문구 제공
- 불법·사기·스팸·기만적 수익화 수단의 탐색 또는 실행
- 사용자 승인 없는 금전 지출, 계약 체결, 외부 공개, 실제 사람에 대한 연락

## Glossary

- **Revenue_Engine**: 본 문서가 정의하는 전체 시스템. 아래 모든 에이전트와 오케스트레이션, 승인 게이트를 포함한다.
- **User_Profile**: 사용자의 가용 자본 범위, 주간 가용 시간, 보유 역량·자산, 목표 월 수익, 리스크 허용도, 선호/제외 도메인, 거주 국가(법규 판단 기준)를 담은 구조화된 레코드.
- **Orchestrator**: 에이전트 실행 순서를 결정하고 Handoff_Contract 검증과 Approval_Gate 호출을 담당하는 에이전트.
- **Opportunity_Scout**: 수익 기회 후보를 탐색하고 각 후보에 출처 근거를 부착하는 에이전트.
- **Market_Validator**: 수요 신호와 경쟁 강도를 조사하여 기회의 시장 타당성을 판정하는 에이전트.
- **Economics_Analyst**: 단위 경제성(가격, 변동비, 고정비, 손익분기 수량, 기여이익)을 산출하는 에이전트.
- **Compliance_Reviewer**: 법규·플랫폼 정책·윤리 기준 위반 여부를 심사하는 에이전트.
- **Strategy_Planner**: 승인된 기회를 마일스톤과 작업 단위로 분해하여 Playbook을 작성하는 에이전트.
- **Builder**: Playbook의 구현 작업(제품·웹사이트·자동화·결제 연동)을 수행하는 에이전트.
- **Growth_Marketer**: 유통 채널 선정과 콘텐츠·캠페인 산출물을 생성하는 에이전트.
- **Metrics_Tracker**: 실제 매출·비용·전환 지표를 수집하고 Kill_Criteria 도달 여부를 판정하는 에이전트.
- **Opportunity_Record**: 하나의 수익 기회를 표현하는 구조화 레코드. 기회 식별자, 설명, 근거 목록, 필요 자본, 필요 역량, 최초 매출 도달 예상 기간, 검증 실험 목록, 리스크 목록, 각 심사 점수, 상태를 포함한다. 상태는 다음 값 집합 중 하나를 가진다: "탐색됨", "근거 미확보", "미완성", "검증 대기", "시장성 부족", "경제성 분석 대기", "심사 대기", "경제성 불가", "차단", "심사 보류", "심사 통과", "재평가 필요", "실행 대기", "실행 중", "중단".
- **Evidence_Item**: 하나의 근거 항목. 출처 URL 또는 출처 명칭, 확인 일자, 요약, 근거 유형(수요 신호/가격 사례/경쟁 사례/법규 문서)을 포함한다.
- **중복 판정 키**: 정규화된 기회 내용(도메인, 수익 모델 유형, 핵심 제공 가치)에서 도출되는 결정론적 식별 값. 동일 내용에 항상 동일 값이 산출되며, 기회 식별자 재사용 판정의 유일한 기준이다.
- **User_Profile 식별 해시**: User_Profile의 6개 필수 항목 값에서 도출되는 결정론적 해시. 필수 항목이 변경되면 값이 달라진다.
- **Realism_Gate**: Opportunity_Record가 필요 자본, 필요 역량, 최초 매출 도달 예상 기간, 1개 이상의 반증 가능한 검증 실험을 모두 갖추었는지 확인하는 판정 절차.
- **Validation_Experiment**: 성공/실패 기준, 측정 지표, 소요 기간, 소요 비용이 명시된 반증 가능한 검증 실험.
- **Opportunity_Score**: 수요, 경쟁, 단위 경제성, 실행 난이도, 최초 매출 도달 속도, 리스크의 6개 항목을 가중 합산한 점수. 각 항목은 0 이상 100 이하로 정규화되며, 6개 가중치의 합은 1.000이고 각 가중치는 0.05 이상 0.40 이하이다. 최종 점수는 소수점 첫째 자리로 반올림하고 0 미만은 0으로, 100 초과는 100으로 조정하여 0 이상 100 이하의 값으로 산출한다.
- **Approval_Gate**: 사용자의 명시적 승인 없이는 후속 행동을 진행하지 않는 차단 지점.
- **Gated_Action**: Approval_Gate 승인이 필요한 행동. 금전 지출, 유료 서비스 가입, 외부 공개(게시·배포), 실제 사람에 대한 연락, 계약 또는 법적 효력이 있는 행위. 금전성 행동(금전 지출, 유료 서비스 가입)은 사전 한도 적용 기록으로 승인을 대체할 수 있으나, 외부 공개·실제 사람 연락·계약 또는 법적 효력이 있는 행위는 항상 명시적 승인이 필요하다.
- **금전성 행동**: 금전 지출과 유료 서비스 가입을 통칭하는 Gated_Action 분류. 사전 한도 적용 기록으로 승인을 대체할 수 있는 유일한 분류이다.
- **Idempotency_Key**: 금전성 행동과 외부 공개 게시·실제 사람 연락을 포함한 되돌릴 수 없는 Gated_Action에 부여되는 고유 식별자. 동일 키에 대한 중복 요청은 새 실행을 수행하지 않고 최초 결과를 반환한다.
- **Lateral_Transition**: 정의된 단계 순서와 무관하게 조건 충족 시 허용되는 상태 전이. "재평가 필요", "차단", "중단", "시장성 부족", "경제성 불가", "근거 미확보", "미완성"으로의 전이를 포함한다. 복귀 전이("재평가 필요"→"탐색됨"), 보완 후 재판정 전이("미완성"→"검증 대기"), 근거 확보 후 전이("심사 보류"→"심사 통과")도 허용 전이 집합에 포함된다.
- **Weight_Preset**: 리스크 허용도 값에 대응하는 Opportunity_Score 6개 항목 기본 가중치 조합. 각 가중치는 0.05 이상 0.40 이하이고 합은 1.000이다.
- **Handoff_Contract**: 에이전트 간 전달 데이터의 필수 필드와 형식을 정의한 스키마.
- **Playbook**: 선택된 기회의 실행 문서. 마일스톤, 작업, 담당 에이전트, 완료 판정 기준, Kill_Criteria를 포함한다.
- **Kill_Criteria**: 기회 실행을 중단해야 하는 정량 조건. 기준 지표, 임계값, 판정 시점을 포함한다.
- **Playbook_Serializer**: Playbook을 마크다운 문서로 변환하는 구성요소.
- **Playbook_Parser**: 마크다운 Playbook 문서를 Playbook 객체로 변환하는 구성요소.
- **Audit_Log**: 에이전트 실행, 판정 결과, 승인 요청과 응답을 시간순으로 기록한 추가 전용 기록.
- **Persistence_Port**: 체크포인트와 Audit_Log의 영속 저장을 담당하는 계약. 저장 확정(커밋 확정) 시점을 반환하며, 확정된 기록은 프로세스 종료 후에도 보존된다. 구체적 저장 기술은 설계 단계에서 선택한다.
- **Prohibited_Category**: 탐색·실행에서 배제되는 수익화 유형. 법령 위반, 사기·기만, 스팸 및 무단 대량 발송, 타인 사칭, 플랫폼 정책 위반, 미성년자 대상 유해 행위를 포함한다.

## Requirements

### Requirement 1: 사용자 프로필 수집

**User Story:** 사용자로서, 나의 자본·시간·역량·리스크 허용도를 시스템에 등록하여, 나에게 맞는 수익 기회만 제안받고 싶다.

#### Acceptance Criteria

1. WHEN 사용자가 Revenue_Engine을 처음 실행하면, THE Revenue_Engine SHALL 가용 자본 범위(최소값·최대값), 주간 가용 시간, 보유 역량·자산, 목표 월 수익, 리스크 허용도, 거주 국가의 6개 필수 항목을 각 항목의 입력 단위와 허용 범위를 함께 제시하여 질문한다
2. THE Revenue_Engine SHALL User_Profile의 입력을 다음 조건을 모두 충족하는 경우에만 유효한 입력으로 판정한다: 가용 자본 최소값이 0 이상, 가용 자본 최대값이 최소값 이상, 주간 가용 시간이 1 이상 168 이하의 정수(시간), 보유 역량·자산이 1개 이상의 항목, 목표 월 수익이 0 초과, 리스크 허용도가 "낮음"·"보통"·"높음" 중 1개, 거주 국가가 1개 지정
3. IF User_Profile의 6개 필수 항목 중 하나 이상이 비어 있거나 유효 입력 조건을 충족하지 못하면, THEN THE Revenue_Engine SHALL 기회 탐색을 시작하지 않고 누락되거나 조건을 위반한 항목명과 해당 항목의 허용 범위를 사용자에게 제시하며, 기존에 저장된 User_Profile 값을 변경하지 않는다
4. WHERE 사용자가 제외 도메인을 지정한 경우, THE Opportunity_Scout SHALL 해당 도메인에 속한 기회 후보를 결과에서 제외하고 제외된 후보 개수를 결과에 포함한다
5. WHEN 사용자가 User_Profile의 필수 항목 값을 변경하면, THE Revenue_Engine SHALL 변경된 User_Profile을 저장하고, 상태가 "차단"이 아닌 모든 기존 Opportunity_Record의 상태를 "재평가 필요"로 표시하며 변경된 항목명을 사유로 기록한다
6. WHILE Opportunity_Record의 상태가 "재평가 필요"인 동안, THE Revenue_Engine SHALL 해당 레코드를 순위 산정 대상과 후속 실행 단계 대상에서 제외하며, 해당 레코드의 상태가 "재평가 필요"에서 다른 상태로 전이되는 시점에 이 제외를 종료한다
7. THE Revenue_Engine SHALL User_Profile을 저장할 때 가용 자본을 최소값과 최대값을 가진 범위로 저장하고, 최소값이 최대값보다 큰 입력에 대해서는 저장을 수행하지 않고 위반 항목명을 포함한 입력 오류를 반환한다

### Requirement 2: 수익 기회 탐색

**User Story:** 사용자로서, 근거가 있는 수익 기회 후보 목록을 받고 싶다. 그래야 막연한 아이디어가 아닌 검증 가능한 선택지에서 출발할 수 있다.

#### Acceptance Criteria

1. WHEN User_Profile의 6개 필수 항목이 모두 채워진 상태에서 사용자가 기회 탐색을 요청하면, THE Opportunity_Scout SHALL 요청 시점부터 240초를 실행의 절대 상한으로 적용하여 그 상한 이내에 실행을 종료하고, 서로 중복되지 않는 5개 이상 20개 이하의 Opportunity_Record 후보를 생성하며 각 후보에 고유한 기회 식별자를 부여한다. 240초 예산이 후보 생성 중에 소진된 경우에는 기준 11을 적용한다
2. THE Opportunity_Scout SHALL 각 Opportunity_Record에 1개 이상 5개 이하의 Evidence_Item을 부착한다
3. THE Opportunity_Scout SHALL 각 Evidence_Item에 출처 URL 또는 출처 명칭, 연-월-일 형식의 확인 일자, 200자 이하 요약, 근거 유형(수요 신호, 가격 사례, 경쟁 사례, 법규 문서 중 하나)을 모두 포함하고, 확인 일자가 탐색 요청일 기준 365일 이내인 항목만 유효한 Evidence_Item으로 인정한다
4. IF 특정 기회 후보에 유효한 Evidence_Item이 1개도 없으면, THEN THE Opportunity_Scout SHALL 해당 후보의 상태를 "근거 미확보"로 표시하고 순위 산정 대상과 사용자 제안 목록에서 제외하며 제외 사유를 기록한다
5. THE Opportunity_Scout SHALL 각 Opportunity_Record의 필요 자본 최소값이 User_Profile의 가용 자본 최대값 이하인 후보만 결과에 포함하고, 이를 초과하는 후보는 결과에서 제외하며 제외 사유를 기록한다
6. THE Opportunity_Scout SHALL 각 Opportunity_Record의 주간 소요 시간 추정값을 1시간 단위 정수로 기록하고, 그 값이 User_Profile의 주간 가용 시간 이하인 후보만 결과에 포함한다
7. THE Opportunity_Scout SHALL Prohibited_Category에 해당하는 기회 후보와 User_Profile의 제외 도메인에 속한 기회 후보를 결과에 포함하지 않는다
8. IF "근거 미확보"로 표시되지 않은 후보 수가 5개 미만이면, THEN THE Opportunity_Scout SHALL 확보된 후보 수, 부족한 후보 수, 제외된 후보의 사유 분류를 사용자에게 제시하고 후속 단계를 시작하지 않는다
9. IF 변경되지 않은 동일 User_Profile로 기회 탐색이 재요청되면, THEN THE Opportunity_Scout SHALL 기준 13이 정의하는 중복 판정 키와 기준 14가 정의하는 매핑을 판정 수단으로 사용하여, 이미 매핑이 존재하는 중복 판정 키를 가진 후보에 대해 기존 기회 식별자를 재사용하고 동일한 중복 판정 키에 대한 중복 Opportunity_Record를 생성하지 않는다
10. WHEN Opportunity_Scout가 새 Opportunity_Record를 생성하면, THE Opportunity_Scout SHALL 해당 레코드의 상태를 "탐색됨"으로 설정하고 생성 시각과 기회 식별자를 Audit_Log에 기록한다
11. IF 기회 탐색이 240초 예산을 소진하면, THEN THE Opportunity_Scout SHALL 후보 생성을 중단하고 그 시점까지 확보된 후보와 각 후보의 Evidence_Item만으로 결과를 반환하며, 확보된 후보 수와 예산 소진 사실을 사용자에게 제시한다
12. THE Opportunity_Scout SHALL 예산 소진으로 반환된 결과에 대해서도 기준 3의 근거 유효성 판정, 기준 5의 자본 초과 제외, 기준 6의 주간 소요 시간 초과 제외, 기준 7의 Prohibited_Category 제외를 동일하게 적용하고, 그 적용 결과 "근거 미확보"로 표시되지 않은 후보 수가 5개 미만인 경우에는 기준 8을 적용한다
13. THE Opportunity_Scout SHALL 각 기회 후보에 대해 정규화된 기회 내용(도메인, 수익 모델 유형, 핵심 제공 가치)으로부터 중복 판정 키를 도출하고, 동일한 정규화 내용에 대해 항상 동일한 중복 판정 키를 산출한다
14. THE Opportunity_Scout SHALL (User_Profile 식별 해시, 중복 판정 키)와 기회 식별자의 매핑을 영속 저장하고, 기회 탐색 시 이미 매핑이 존재하는 중복 판정 키에 대해서는 새 기회 식별자를 부여하지 않고 기존 기회 식별자를 재사용한다
15. THE Opportunity_Scout SHALL 후보 생성 자체의 결정론을 요구하지 않으며, 동일 User_Profile에 대한 반복 탐색에서 후보 집합이 달라질 수 있음을 허용한다. 다만 중복 판정 키가 동일한 후보는 항상 동일한 기회 식별자로 귀속된다

### Requirement 3: 현실성 게이트

**User Story:** 사용자로서, 각 기회가 실제로 실행 가능한지 판단할 정보를 요구하고 싶다. 그래야 실행 불가능한 제안에 시간을 쓰지 않는다.

#### Acceptance Criteria

1. WHEN Opportunity_Scout가 생성한 Opportunity_Record가 Realism_Gate로 전달되거나 해당 레코드의 필요 자본·필요 역량 목록·최초 매출 도달 예상 기간·Validation_Experiment 목록 중 하나 이상이 변경되면, THE Realism_Gate SHALL 필요 자본(최소값·최대값을 가진 범위), 필요 역량 목록(1개 이상), 최초 매출 도달 예상 기간, Validation_Experiment 목록(1개 이상)의 4개 항목 존재 여부를 항목별 충족/미충족으로 판정한다
2. IF Opportunity_Record가 4개 항목 중 하나 이상을 누락하거나 필요 역량 목록 또는 Validation_Experiment 목록의 개수가 0이면, THEN THE Realism_Gate SHALL 해당 레코드의 상태를 "미완성"으로 표시하고 누락된 항목명 전체를 기록하며 해당 레코드를 사용자 제안 목록에서 제외한다
3. THE Realism_Gate SHALL 각 Validation_Experiment가 성공 기준, 실패 기준, 측정 지표, 소요 기간, 소요 비용의 5개 필드를 모두 포함하고, 소요 기간이 1일 이상 90일 이하의 정수이며, 소요 비용이 0 이상이고 User_Profile의 가용 자본 최대값 이하인지 검증한다
4. IF Validation_Experiment 중 하나 이상이 5개 필드 중 하나를 누락하거나 소요 기간 또는 소요 비용이 정의된 범위를 벗어나면, THEN THE Realism_Gate SHALL 해당 Opportunity_Record의 상태를 "미완성"으로 표시하고 해당 Validation_Experiment 식별자와 위반 항목명을 기록한다
5. THE Realism_Gate SHALL 최초 매출 도달 예상 기간을 1 이상 365 이하의 일 단위 정수로 표현하고 그 근거 가정을 1개 이상 기록하며, 각 근거 가정에 근거 유형 또는 참조한 Evidence_Item 식별자를 함께 기록한다
6. IF 최초 매출 도달 예상 기간이 정수가 아니거나 1 미만 또는 365 초과이거나 근거 가정이 0개이면, THEN THE Realism_Gate SHALL 해당 Opportunity_Record의 상태를 "미완성"으로 표시하고 위반 사유를 기록한다
7. THE Realism_Gate SHALL 기준 1의 4개 항목이 모두 충족되고 모든 Validation_Experiment가 기준 3의 검증을 통과하며 최초 매출 도달 예상 기간이 기준 5를 충족하는 경우에만 판정 결과를 통과로 산출하고, 통과인 Opportunity_Record에 대해서만 상태를 "검증 대기"로 전이하며 그 외의 경우 상태를 전이하지 않는다
8. THE Realism_Gate SHALL 각 Opportunity_Record의 판정 결과(통과 또는 미완성), 항목별 충족 여부, 미충족 사유를 Audit_Log에 기록하고, 동일한 Opportunity_Record 내용에 대해 동일한 판정 결과를 반환한다

### Requirement 4: 시장 검증

**User Story:** 사용자로서, 제안된 기회에 실제 수요와 감당 가능한 경쟁이 존재하는지 확인받고 싶다.

#### Acceptance Criteria

1. WHEN Opportunity_Record의 상태가 "검증 대기"로 전이되면, THE Market_Validator SHALL 해당 Opportunity_Record에 대해 수요 신호 점수와 경쟁 강도 점수를 각각 0 이상 100 이하의 정수로 산출하고, 수요 신호 점수는 값이 클수록 수요가 큼을, 경쟁 강도 점수는 값이 클수록 경쟁이 치열함을 의미하도록 정의된 방향으로 기록한다
2. THE Market_Validator SHALL 수요 신호 점수와 경쟁 강도 점수 각각에 대해 근거로 사용한 Evidence_Item 식별자를 1개 이상 기록하고, 확인 일자가 점수 산출 시점 기준 180일 이내인 Evidence_Item만 근거로 사용한다
3. IF 수요 신호를 뒷받침하는 Evidence_Item이 0개이거나 외부 데이터 조회 실패로 확보되지 못하면, THEN THE Market_Validator SHALL 수요 신호 점수를 0으로 설정하고 "수요 근거 없음" 사유와 실패한 조회 대상을 기록하며 기존 Evidence_Item 목록을 변경하지 않는다
4. THE Market_Validator SHALL 동일한 Opportunity_Record 식별자와 동일한 Evidence_Item 식별자 집합에 대해 반복 실행 시 동일한 수요 신호 점수, 동일한 경쟁 강도 점수, 동일한 시장 타당성 판정 결과를 반환한다
5. THE Market_Validator SHALL 대체 가능한 경쟁 제품 또는 서비스를 최대 5개까지 식별하고 식별된 개수와 각 항목의 Evidence_Item 식별자를 결과에 포함하며, 식별 개수가 0개인 경우에도 개수 0과 함께 결과를 반환한다
6. THE Market_Validator SHALL 시장 타당성 판정 결과를 "통과", "조건부 통과", "불통과" 중 하나로 산출하고, 수요 신호 점수가 40 이상이며 경쟁 강도 점수가 70 이하인 경우 "통과", 수요 신호 점수가 40 이상이며 경쟁 강도 점수가 70 초과인 경우 "조건부 통과", 수요 신호 점수가 40 미만인 경우 "불통과"로 판정한다
7. WHEN 시장 타당성 판정 결과가 "통과" 또는 "조건부 통과"로 산출되면, THE Market_Validator SHALL 해당 Opportunity_Record의 상태를 "경제성 분석 대기"로 전이하고 판정 결과와 근거 Evidence_Item 식별자를 Audit_Log에 기록한다
8. IF 시장 타당성 판정 결과가 "불통과"이면, THEN THE Market_Validator SHALL 해당 Opportunity_Record를 "시장성 부족"으로 표시하고 순위 산정 대상에서 제외하며 판정 사유와 미달 항목명을 기록한다
9. IF Evidence_Item의 확인 일자가 점수 산출 시점 기준 180일을 초과하면, THEN THE Market_Validator SHALL 해당 항목을 점수 근거에서 제외하고 제외된 항목 식별자와 "근거 신선도 미달" 사유를 기록한다

### Requirement 5: 단위 경제성 분석

**User Story:** 사용자로서, 각 기회의 가격 구조와 손익분기 조건을 숫자로 보고 싶다. 그래야 목표 월 수익 달성 가능성을 판단할 수 있다.

#### Acceptance Criteria

1. WHEN Opportunity_Record의 상태가 "경제성 분석 대기"로 전이되면, THE Economics_Analyst SHALL 해당 Opportunity_Record에 대해 예상 판매 단가, 단위 변동비, 월 고정비, 기여이익, 손익분기 판매량의 5개 값을 산출하고 모든 금액 값을 User_Profile의 가용 자본과 동일한 통화 단위로 소수점 둘째 자리까지 기록한다
2. THE Economics_Analyst SHALL 기여이익을 예상 판매 단가에서 단위 변동비를 차감한 값으로 산출하며, 예상 판매 단가는 0.01 이상, 단위 변동비와 월 고정비는 0 이상의 값으로 기록한다
3. IF 기여이익이 0 이하이면, THEN THE Economics_Analyst SHALL 해당 Opportunity_Record를 "경제성 불가"로 표시하고, 손익분기 판매량과 목표 월 수익 달성 필요 월 판매량을 "산출 불가"로 기록하며, 이미 산출된 값과 가정 목록은 삭제하지 않고 보존한다
4. WHERE 기여이익이 0보다 큰 경우, THE Economics_Analyst SHALL 손익분기 판매량을 월 고정비를 기여이익으로 나눈 값의 올림 정수로 산출하고, 목표 월 수익 달성에 필요한 월 판매량을 User_Profile의 목표 월 수익과 월 고정비의 합을 기여이익으로 나눈 값의 올림 정수로 산출한다
5. THE Economics_Analyst SHALL 산출에 사용한 각 가정을 가정 항목명, 가정값, 근거 유형(수요 신호/가격 사례/경쟁 사례/법규 문서)과 함께 1개 이상 기록하고, 대응하는 Evidence_Item이 없는 가정에는 "근거 없음"을 표시한다
6. THE Economics_Analyst SHALL 산출 결과 전체를 확정된 예측이 아닌 가정 기반 추정으로 표시하고, 수익 보장 표현과 투자 자문 성격의 지시를 포함하지 않는다
7. IF 예상 판매 단가 또는 단위 변동비를 뒷받침하는 Evidence_Item이 존재하지 않으면, THEN THE Economics_Analyst SHALL 해당 값을 "근거 미확보 가정값"으로 표시하고 산출 결과에 근거 미확보 항목명을 함께 반환하며, 나머지 항목의 산출은 중단하지 않는다
8. THE Economics_Analyst SHALL 동일한 Opportunity_Record와 동일한 가정 집합에 대해 동일한 산출 값을 반환한다
9. WHEN 단위 경제성 산출이 완료되고 기여이익이 0보다 크면, THE Economics_Analyst SHALL 해당 Opportunity_Record의 상태를 "심사 대기"로 전이하고 산출 완료 시각을 Audit_Log에 기록한다
10. THE Economics_Analyst SHALL 상태가 "경제성 분석 대기"가 아닌 Opportunity_Record에 대해 단위 경제성 산출을 수행하지 않는다

### Requirement 6: 컴플라이언스 및 윤리 심사

**User Story:** 사용자로서, 법적·윤리적으로 문제가 되는 수익화 방법이 제안되거나 실행되지 않도록 차단하고 싶다.

#### Acceptance Criteria

1. WHEN Opportunity_Record의 상태가 "심사 대기"로 전이되면, THE Compliance_Reviewer SHALL 해당 레코드에 대해 Prohibited_Category의 6개 유형(법령 위반, 사기·기만, 스팸 및 무단 대량 발송, 타인 사칭, 플랫폼 정책 위반, 미성년자 대상 유해 행위) 각각에 "해당", "미해당", "판정 보류" 중 하나의 판정값을 기록한다
2. IF Opportunity_Record가 Prohibited_Category 6개 유형 중 1개 이상에서 "해당"으로 판정되면, THEN THE Compliance_Reviewer SHALL 해당 레코드의 상태를 "차단"으로 전이하고 해당 카테고리명, 판정 사유, 판정에 사용한 Evidence_Item 식별자를 기록한다
3. THE Compliance_Reviewer SHALL 심사한 모든 Opportunity_Record의 식별자, 유형별 판정값, 최종 상태("차단" 또는 "심사 보류" 또는 "심사 통과")를 Orchestrator에 전달한다
4. WHERE 기회가 인허가·자격·세무 신고 요건을 수반하는 경우, THE Compliance_Reviewer SHALL 각 요건에 대해 요건 항목명, User_Profile의 거주 국가를 기준으로 한 확인 방법, 근거 유형이 법규 문서인 Evidence_Item 식별자를 기록한다
5. THE Revenue_Engine SHALL 모든 사용자 산출물에서 수익 보장 표현과 투자 자문 성격의 지시 표현을 배제하고, 모든 수치 결과에 가정 기반 추정임을 명시하는 표시를 포함한다
6. IF 사용자가 Prohibited_Category에 해당하는 실행을 요청하면, THEN THE Revenue_Engine SHALL 해당 요청을 실행하지 않고 해당 카테고리명, 거절 사유, 동일 목적을 달성하는 준법 대안 1개 이상 3개 이하를 사용자에게 제시하며, 관련 Opportunity_Record의 상태를 변경하지 않는다
7. IF Prohibited_Category 판정에 필요한 법규 또는 플랫폼 정책 근거를 확보하지 못하면, THEN THE Compliance_Reviewer SHALL 해당 유형을 "판정 보류"로 기록하고 레코드 상태를 "심사 보류"로 표시하며, "판정 보류"를 "미해당"으로 간주하지 않는다
8. THE Orchestrator SHALL 상태가 "차단" 또는 "심사 보류"인 Opportunity_Record에 대해 순위 산정, Playbook 작성, 구현, 유통 단계를 시작하지 않는다
9. WHEN User_Profile의 거주 국가가 변경되면, THE Compliance_Reviewer SHALL 상태가 "차단"이 아닌 모든 Opportunity_Record에 대해 Prohibited_Category 판정을 다시 수행하고 갱신된 판정값을 기록한다
10. WHEN Prohibited_Category 6개 유형 전체가 "미해당"으로 판정되면, THE Compliance_Reviewer SHALL 해당 Opportunity_Record의 상태를 "심사 통과"로 전이하고 판정 시각을 Audit_Log에 기록한다
11. THE Compliance_Reviewer SHALL 상태가 "심사 대기"가 아닌 Opportunity_Record에 대해 Prohibited_Category 심사를 수행하지 않는다

### Requirement 7: 기회 순위화 및 추천

**User Story:** 사용자로서, 후보들을 비교 가능한 점수로 정렬해 보고 싶다. 그래야 무엇부터 실행할지 결정할 수 있다.

#### Acceptance Criteria

1. WHEN 특정 Opportunity_Record에 대해 Compliance_Reviewer의 판정이 완료되면, THE Revenue_Engine SHALL Realism_Gate 판정 결과가 통과이고 상태가 "차단", "미완성", "근거 미확보", "경제성 불가", "시장성 부족", "심사 보류", "재평가 필요" 중 어느 것도 아닌 Opportunity_Record만을 순위 산정 대상에 포함하여 Opportunity_Score를 산출한다
2. THE Revenue_Engine SHALL Opportunity_Score를 수요, 경쟁, 단위 경제성, 실행 난이도, 최초 매출 도달 속도, 리스크의 6개 항목 각각을 0 이상 100 이하로 정규화한 값과 각 항목 가중치의 곱의 합으로 산출하며, 6개 가중치의 합은 1.000이고 각 가중치는 0.05 이상 0.40 이하이며, 사용한 6개 가중치 값을 결과에 포함한다
3. THE Revenue_Engine SHALL Opportunity_Score를 소수점 첫째 자리로 반올림한 0 이상 100 이하의 값으로 산출하고, 반올림 전 계산값이 0 미만이면 0으로, 100 초과이면 100으로 조정한다
4. THE Revenue_Engine SHALL 동일한 입력 집합(동일한 Opportunity_Record 집합, 동일한 Evidence_Item 집합, 동일한 가중치 값)에 대해 반복 실행 시 동일한 Opportunity_Score 값과 동일한 순위 순서를 반환한다
5. THE Revenue_Engine SHALL 상위 3개 Opportunity_Record(순위 산정 대상이 3개 미만인 경우 대상 전체)에 대해 6개 점수 구성 항목별 정규화 값과 가중치 적용 후 값, 그리고 리스크 1개 이상 3개 이하를 함께 제시한다
6. WHEN 순위 결과를 제시한 후, THE Revenue_Engine SHALL 사용자가 순위 목록에 포함된 Opportunity_Record 중 정확히 1개를 선택할 때까지 Playbook 수립 이후의 후속 실행 단계를 시작하지 않는다
7. THE Revenue_Engine SHALL 순위 순서를 Opportunity_Score 내림차순, 최초 매출 도달 예상 기간(일 단위 정수) 오름차순, 필요 자본 최소값 오름차순, 기회 식별자 사전순 오름차순의 4단계 기준을 순서대로 적용하여 결정하고, 이로써 모든 항목의 순위가 하나로 확정된다
8. IF 순위 산정 대상 Opportunity_Record가 0개이면, THEN THE Revenue_Engine SHALL 순위 목록을 제시하지 않고 제외 사유별(차단, 미완성, 근거 미확보, 경제성 불가, 시장성 부족, 심사 보류, 재평가 필요) 제외 건수를 제시하며 후속 실행 단계를 시작하지 않는다
9. IF 사용자가 순위 목록에 포함되지 않은 기회 식별자를 선택하거나 2개 이상을 동시에 선택하면, THEN THE Revenue_Engine SHALL 해당 선택을 거절하고 선택 가능한 기회 식별자 목록과 함께 1개만 선택해야 함을 알리는 오류를 반환하며 기존 순위 결과를 유지한다
10. THE Revenue_Engine SHALL User_Profile의 리스크 허용도 값("낮음", "보통", "높음")에 대응하는 기본 가중치 프리셋을 Opportunity_Score 산출에 적용한다
11. WHERE 사용자가 개별 가중치를 명시적으로 지정한 경우, THE Revenue_Engine SHALL 각 가중치가 0.05 이상 0.40 이하이고 6개 가중치의 합이 1.000인지 검증하여 충족 시 지정값을 적용하고, 미충족 시 지정을 거부하고 기본 프리셋을 유지하며 위반 항목을 반환한다

### Requirement 8: 실행 계획(Playbook) 수립

**User Story:** 사용자로서, 선택한 기회가 구체적인 작업 목록과 중단 기준을 갖춘 실행 문서로 전환되기를 원한다.

#### Acceptance Criteria

1. WHEN 사용자가 상태가 "심사 통과"인 Opportunity_Record 1개를 선택하면, THE Strategy_Planner SHALL 60초 이내에 3개 이상 10개 이하의 마일스톤과 각 마일스톤당 1개 이상 20개 이하의 작업을 포함하는 Playbook을 생성한다
2. THE Strategy_Planner SHALL Playbook의 각 작업에 담당 에이전트 1개, 관측 가능한 완료 판정 기준 1개 이상, 30분 이상 2400분 이하의 분 단위 정수로 표현한 예상 소요 시간, 0 이상의 예상 비용(User_Profile의 가용 자본과 동일한 통화 단위)을 포함한다
3. THE Strategy_Planner SHALL Playbook에 매출 1건 이상의 실제 발생 확인을 완료 판정 기준으로 하는 마일스톤을 1개 이상 포함하고, 해당 마일스톤의 목표 도달일을 Opportunity_Record의 최초 매출 도달 예상 기간 이내의 일 단위 정수로 명시한다
4. THE Strategy_Planner SHALL Playbook에 기준 지표 1개, 임계값 1개, 판정 시점(Playbook 시작일로부터 경과 일수를 나타내는 정수)을 모두 명시한 Kill_Criteria를 1개 이상 3개 이하 포함한다
5. IF Playbook의 모든 작업 예상 비용 합계가 User_Profile의 가용 자본 최대값을 초과하면, THEN THE Strategy_Planner SHALL 총 예상 비용, 가용 자본 최대값, 초과 금액을 사용자에게 제시하고 Playbook 상태를 "예산 초과 검토 대기"로 기록하며 구현 단계를 시작하지 않는다
6. THE Strategy_Planner SHALL Playbook의 각 주 단위 구간에 배치된 작업들의 예상 소요 시간(분) 합계가 User_Profile의 주간 가용 시간을 분으로 환산한 값을 초과하지 않도록 작업을 배치한다
7. IF 단일 작업의 예상 소요 시간(분)이 User_Profile의 주간 가용 시간을 분으로 환산한 값을 초과하여 주간 가용 시간 이내로 배치할 수 없으면, THEN THE Strategy_Planner SHALL 해당 Playbook을 "배치 불가"로 표시하고 배치 불가 작업 식별자와 초과 시간을 기록하며 해당 작업의 분할 방안 1개 이상을 사용자에게 제시한다
8. IF 사용자가 선택한 Opportunity_Record의 상태가 "심사 통과"가 아니면, THEN THE Strategy_Planner SHALL Playbook을 생성하지 않고 해당 상태명과 거부 사유를 반환하며 해당 Opportunity_Record의 상태를 변경하지 않는다
9. WHEN 상태가 "심사 통과"인 Opportunity_Record에 대해 Playbook 생성이 완료되고 예산 검증과 주간 가용 시간 검증을 모두 통과하면, THE Strategy_Planner SHALL 해당 Opportunity_Record의 상태를 "실행 대기"로 전이하고 Playbook 식별자, 마일스톤 개수, 총 예상 비용, 총 예상 소요 시간을 Audit_Log에 기록한다
10. THE Strategy_Planner SHALL 모든 예상 소요 시간을 분 단위 정수로 저장하고, 사용자 표시 시에만 60으로 나눈 소수점 첫째 자리 시간 값으로 변환한다

### Requirement 9: 구현 실행

**User Story:** 사용자로서, 계획이 문서로만 남지 않고 실제 산출물(제품·사이트·자동화·결제 연동)까지 만들어지길 원한다.

#### Acceptance Criteria

1. WHEN Playbook의 구현 작업이 시작되면, THE Builder SHALL 해당 작업 식별자, 대상 Opportunity_Record 식별자, 산출물 명칭, 산출물 접근 위치 식별 정보, 시작 시각을 Audit_Log에 1개 항목으로 기록한다
2. WHEN 구현 작업의 실행이 종료되면, THE Builder SHALL Playbook에 정의된 해당 작업의 완료 판정 기준 항목 전체에 대해 항목별 충족 또는 미충족 판정 결과와 판정 시각을 기록하며, 판정 결과가 기록되지 않은 작업의 상태를 "완료"로 표시하지 않는다
3. IF 구현 작업의 완료 판정 기준 항목 중 1개 이상이 미충족으로 판정되면, THEN THE Builder SHALL 미충족 항목명과 실패 사유를 기록하고 해당 작업의 상태를 "미완료"로 기록하며, 해당 작업을 선행 작업으로 지정한 모든 후속 작업을 시작하지 않는다
4. WHERE 구현 작업이 결제 수단 연동, 유료 서비스 가입, 도메인·호스팅 등 금전 지출을 수반하는 항목 중 1개 이상을 포함하는 경우, THE Builder SHALL 해당 작업을 Gated_Action으로 표시하고 Approval_Gate의 승인 응답 또는 사전한도적용 기록이 Audit_Log에 기록되기 전에는 해당 작업의 어떤 실행 단계도 개시하지 않는다
5. IF Gated_Action으로 표시된 구현 작업에 대해 사용자의 승인 응답이 없거나 승인 거부 응답이 기록되면, THEN THE Builder SHALL 해당 작업을 실행하지 않고 상태를 각각 "승인 대기" 또는 "승인 거부"로 기록하며, 이미 생성된 산출물을 비공개 상태로 유지한다
6. THE Builder SHALL 모든 구현 산출물을 기본값으로 비공개 상태로 생성하여 사용자 본인 이외의 외부 요청이 해당 산출물에 접근할 수 없도록 하고, 비공개 상태에서 외부 공개 상태로의 전환을 Gated_Action으로 표시한다
7. IF 구현 작업 실행이 오류로 종료되면, THEN THE Builder SHALL 동일 작업을 최대 3회까지 재시도하고, 3회 재시도가 모두 오류로 종료된 경우 해당 작업 상태를 "실패"로 기록하고 실패 사유와 재시도 횟수를 Audit_Log에 기록하며 직전에 완료된 작업의 상태를 변경하지 않는다
8. THE Builder SHALL 금전 지출을 수반하는 각 Gated_Action에 고유한 멱등성 키를 부여하고, 동일한 멱등성 키로 재요청이 발생하면 새 거래를 실행하지 않고 최초 실행 결과를 반환하며, 재시도 시에도 동일한 멱등성 키를 사용한다
9. WHEN Playbook의 첫 번째 구현 작업의 실행이 개시되면, THE Orchestrator SHALL 해당 Opportunity_Record의 상태를 "실행 대기"에서 "실행 중"으로 전이하고 전이 시각을 Audit_Log에 기록한다
10. THE Orchestrator SHALL 하나의 마일스톤에 속한 모든 작업의 상태가 "완료"인 경우에만 해당 마일스톤을 "완료"로 판정하고, 하나 이상의 작업이 "완료"가 아니면 "미완료"로 판정하며, 판정 결과와 마일스톤 식별자를 Audit_Log에 기록한다

### Requirement 10: 유통 및 마케팅 실행

**User Story:** 사용자로서, 만든 것이 사람들에게 도달하도록 채널과 콘텐츠까지 준비되기를 원한다.

#### Acceptance Criteria

1. WHEN Playbook의 구현 마일스톤이 완료 판정 기준 충족으로 판정되면, THE Growth_Marketer SHALL 유통 채널 후보를 3개 이상 7개 이하로 제시하고, 각 후보에 대상 사용자층, 예상 비용, 선정 근거로 사용한 Evidence_Item 식별자 1개 이상을 기록한다
2. THE Growth_Marketer SHALL 선정된 각 유통 채널에 대해 게시 콘텐츠 초안을 2개 이상 5개 이하 생성하고, 각 초안을 외부에 공개되지 않은 비공개 상태로 저장한다
3. THE Growth_Marketer SHALL 외부 공개 게시 행위와 실제 사람에 대한 연락 행위를 각각 Gated_Action으로 표시하고, 각 표시 항목에 대상 채널명, 공개 또는 연락 대상 범위, 되돌릴 수 있는지 여부를 함께 기록한다
4. IF 채널의 플랫폼 정책이 해당 게시 형태를 금지하면, THEN THE Growth_Marketer SHALL 해당 채널을 후보에서 제외하고 제외 사유와 근거로 확인한 정책 항목명 및 확인 일자를 기록한다
5. THE Growth_Marketer SHALL 수신 동의 없는 대량 발송, 자동 계정 생성, 타인 사칭의 3개 항목을 포함하지 않는 채널 전략만 생성하고, 각 채널 전략에 이 3개 항목의 비포함 확인 결과를 항목별로 기록한다
6. THE Growth_Marketer SHALL 선정된 각 유통 채널에 대해 측정 지표를 2개 이상 4개 이하 정의하고, 각 지표에 측정 단위, 측정 주기, 목표값을 포함한다
7. IF Gated_Action으로 표시된 행동에 대한 Approval_Gate의 승인 응답 또는 사전한도적용 기록이 Audit_Log에 기록되어 있지 않으면, THEN THE Growth_Marketer SHALL 외부 공개 게시와 실제 사람에 대한 연락을 실행하지 않고 해당 작업 상태를 "승인 대기"로 기록하며 생성된 콘텐츠 초안을 비공개 상태로 유지한다
8. IF 플랫폼 정책 검토 후 남은 유통 채널 후보가 3개 미만이면, THEN THE Growth_Marketer SHALL 남은 후보 개수와 부족 사유를 사용자에게 제시하고 콘텐츠 초안 생성 단계를 시작하지 않는다
9. THE Growth_Marketer SHALL 외부 공개 게시와 실제 사람에 대한 연락 각각에 고유한 멱등성 키를 부여하고, 동일한 멱등성 키로 재요청이 발생하면 중복 게시 또는 중복 발송을 실행하지 않고 최초 실행 결과를 반환한다

### Requirement 11: 수익 계측과 반복·중단 판단

**User Story:** 사용자로서, 실제 매출과 비용을 추적하고 계속할지 중단할지 데이터로 판단하고 싶다.

#### Acceptance Criteria

1. THE Metrics_Tracker SHALL 상태가 "실행 중"인 각 Opportunity_Record에 대해 누적 매출, 누적 비용, 순이익, 전환 지표를 기록하고, 각 값에 통화 단위와 집계 기간의 시작일·종료일을 함께 기록한다
2. THE Metrics_Tracker SHALL 각 매출·비용 기록 항목에 "실측" 또는 "추정" 중 하나의 데이터 구분값을 부여하고, 누적 매출·누적 비용·순이익은 "실측"으로 표시된 항목만 합산하여 산출하며, "추정"으로 표시된 값은 별도 항목으로 분리하여 제시한다
3. WHEN Kill_Criteria에 명시된 판정 시점에 도달하면, THE Metrics_Tracker SHALL 각 Kill_Criteria의 기준 지표 실측값과 임계값을 비교하여 "충족", "미충족", "판정 불가" 중 하나의 판정 결과를 산출하고 비교에 사용한 실측값, 임계값, 집계 기간을 함께 기록한다
4. IF Kill_Criteria 항목 중 1개 이상의 판정 결과가 "충족"이면, THEN THE Metrics_Tracker SHALL 중단 권고와 충족된 각 항목의 기준 지표·실측값·임계값을 사용자에게 제시하고, 사용자 결정이 입력되기 전까지 해당 기회의 금전 지출을 포함하는 Gated_Action을 실행하지 않는다
5. WHERE 직전 종료된 월 집계 기간(해당 월 1일 00:00 UTC부터 말일 23:59:59 UTC까지)의 실측 매출이 User_Profile의 목표 월 수익의 50% 이상인 경우, THE Metrics_Tracker SHALL 확장 후보 작업을 1개 이상 3개 이하로 제시하고 각 후보에 근거로 사용한 지표명과 실측값을 포함한다
6. IF 집계 기간 내에 실측 데이터가 입력되지 않은 일자가 존재하면, THEN THE Metrics_Tracker SHALL 해당 일자를 "데이터 없음"으로 표시하고 추정값 또는 보간값으로 대체하지 않으며, "데이터 없음" 일수를 집계 결과와 함께 제시한다
7. IF Kill_Criteria의 기준 지표에 해당하는 실측값이 존재하지 않거나 판정 대상 집계 기간에 "데이터 없음" 일자가 1일 이상 존재하면, THEN THE Metrics_Tracker SHALL 판정 결과를 "판정 불가"로 산출하고 필요한 실측 데이터 항목명과 누락 기간을 사용자에게 제시하며 중단 권고를 생성하지 않는다
8. THE Metrics_Tracker SHALL 동일한 실측 데이터 집합과 동일한 Kill_Criteria 정의에 대해 동일한 판정 결과를 반환한다
9. WHEN 사용자가 중단 권고에 대해 "계속" 또는 "중단" 중 하나의 결정을 입력하면, THE Metrics_Tracker SHALL 결정 내용과 결정 시점을 Audit_Log에 기록하고, "중단" 결정인 경우 해당 Opportunity_Record의 상태를 "중단"으로 전이하며 보류된 작업을 실행하지 않는다

### Requirement 12: 오케스트레이션과 인수인계 계약

**User Story:** 사용자로서, 에이전트들이 서로 정해진 형식으로 결과를 넘기며 협업하기를 원한다. 그래야 단계 누락이나 정보 손실이 발생하지 않는다.

#### Acceptance Criteria

1. WHEN 특정 단계의 에이전트 실행 요청이 발생하면, THE Orchestrator SHALL 해당 에이전트를 호출하기 전에 입력 데이터가 해당 Handoff_Contract에 정의된 모든 필수 필드를 포함하는지와 각 필수 필드가 정의된 형식을 충족하는지 검증한다
2. IF 인수인계 데이터가 Handoff_Contract의 필수 필드 중 하나 이상을 누락하거나 하나 이상의 필드가 정의된 형식을 충족하지 못하면, THEN THE Orchestrator SHALL 해당 에이전트를 호출하지 않고 누락 필드명 전체 목록과 형식 불일치 필드명 전체 목록을 포함한 오류를 반환하며 대상 Opportunity_Record의 상태를 변경하지 않는다
3. THE Orchestrator SHALL 단계를 탐색, 현실성 판정, 시장 검증, 경제성 분석, 컴플라이언스 심사, 순위화, 계획, 구현, 유통, 계측의 10단계 순서로만 실행한다
4. THE Orchestrator SHALL 동일한 Opportunity_Record 식별자와 동일한 단계의 조합에 대해 결과 레코드를 1개만 유지하며, 동일 조합이 재실행되면 신규 결과 레코드를 생성하지 않고 기존 결과 레코드를 갱신 시각과 함께 갱신한다
5. IF 에이전트 실행이 오류로 종료되면, THEN THE Orchestrator SHALL 오류 유형, 실패 단계명, 대상 Opportunity_Record 식별자를 Audit_Log 항목으로 기록하고 해당 Opportunity_Record의 상태를 직전 단계 완료 상태로 유지하며 후속 단계를 시작하지 않는다
6. WHEN 사용자가 에이전트 계약 조회를 요청하면, THE Orchestrator SHALL 각 에이전트의 역할 설명, Handoff_Contract 필수 입력 필드 목록, 출력 필드 목록을 정의된 10단계 순서대로 반환한다
7. IF 선행 단계가 완료로 기록되지 않은 상태에서 후속 단계의 실행이 요청되면, THEN THE Orchestrator SHALL 해당 요청을 거절하고 완료되지 않은 선행 단계명을 포함한 오류를 반환한다
8. IF 단일 에이전트의 실행 시간이 300초를 초과하면, THEN THE Orchestrator SHALL 해당 실행을 중단하고 시간 초과를 나타내는 오류를 반환하며 대상 Opportunity_Record의 상태를 직전 단계 완료 상태로 유지한다
9. IF 하나의 단계가 오류 또는 시간 초과로 종료되면, THEN THE Orchestrator SHALL 동일 입력으로 해당 단계를 최대 2회까지 재실행하고, 2회 재실행 후에도 오류 또는 시간 초과로 종료되면 해당 단계를 "실패"로 표시하고 실패 단계명과 시도 횟수를 사용자에게 제시한다

### Requirement 13: 승인 게이트

**User Story:** 사용자로서, 돈이 나가거나 외부에 공개되거나 실제 사람에게 연락하는 행동은 반드시 내 승인을 거치게 하고 싶다.

#### Acceptance Criteria

1. THE Revenue_Engine SHALL 금액이 0보다 큰 모든 금전 지출, 유료 서비스 가입, 외부 공개(게시·배포), 실제 사람에 대한 연락, 계약 또는 법적 효력이 있는 행위의 5개 유형에 해당하는 행동을 Gated_Action으로 분류하고, 각 Gated_Action에 고유 식별자와 해당 유형명을 부착하며, 금전 지출과 유료 서비스 가입을 통칭하여 "금전성 행동"으로 분류한다
2. WHEN Gated_Action 실행 요청이 발생하면, THE Approval_Gate SHALL 행동 내용 요약, 예상 금액, 가역 여부(가역 또는 비가역), 리스크 항목 1개 이상 3개 이하, 승인 대기 만료 시각의 5개 항목을 사용자에게 제시하고 요청 시점부터 최대 72시간 동안 승인 응답을 대기한다
3. IF 사용자의 승인 응답이 "거부"이면, THEN THE Approval_Gate SHALL 해당 Gated_Action을 실행하지 않고 상태를 "승인 거부"로 기록하며, 해당 행동에 의존하는 후속 작업을 시작하지 않고 요청 시점의 Opportunity_Record와 Playbook 데이터를 변경 없이 보존한다
4. THE Approval_Gate SHALL 승인 요청 시각, 승인 응답 시각, 결정 내용("승인", "승인 거부", "승인 만료"), 대상 Gated_Action 식별자, 제시된 예상 금액을 초 단위 시각과 함께 Audit_Log에 기록한다
5. THE Approval_Gate SHALL 1회 승인의 유효 범위를 승인 요청에 명시된 Gated_Action 식별자 1건으로 한정하고, 해당 식별자의 실행이 종료된 후 그 승인을 재사용 불가 상태로 전이하여 동일 유형의 다른 행동에 대해서는 새 승인 요청을 생성한다
6. WHERE 사용자가 건당 사전 지출 한도와 월 누적 지출 한도를 설정한 경우, THE Approval_Gate SHALL 건당 한도 이내이며 해당 월 1일 00:00 UTC부터 실행 요청 시점까지의 월 누적 금전성 행동 금액 합계가 월 누적 한도 이내인 금전성 행동에 대해 승인 요청 없이 실행하고 실행 완료 후 60초 이내에 행동 내용과 지출 금액을 사용자에게 통지하며, 건당 한도 또는 월 누적 한도를 초과하는 금전성 행동에 대해서는 승인 요청 절차를 적용한다
7. THE Revenue_Engine SHALL 어떤 시점에도 대응하는 승인 기록 또는 사전한도적용 기록이 Audit_Log에 존재하지 않는 Gated_Action이 실행된 상태로 존재하지 않도록 보장한다
8. IF 승인 응답이 승인 대기 만료 시각까지 수신되지 않으면, THEN THE Approval_Gate SHALL 해당 Gated_Action을 실행하지 않고 상태를 "승인 만료"로 기록하며, 무응답을 승인으로 간주하지 않고 만료 사유를 사용자에게 제시한다
9. IF 사용자가 설정한 건당 사전 지출 한도 또는 월 누적 지출 한도가 0 미만이거나 User_Profile의 가용 자본 최대값을 초과하면, THEN THE Approval_Gate SHALL 해당 설정을 저장하지 않고 허용 범위(0 이상, 가용 자본 최대값 이하)를 포함한 입력 오류를 반환하며 직전 한도 설정값을 유지한다
10. THE Approval_Gate SHALL 사전 한도 적용으로 자동 실행한 지출에 대해 행동 유형이 "사전한도적용"인 Audit_Log 항목을 생성하고, 해당 항목을 승인 기록과 동등한 실행 근거로 인정한다
11. THE Approval_Gate SHALL 외부 공개, 실제 사람에 대한 연락, 계약 또는 법적 효력이 있는 행위를 금전성 행동에 해당하지 않는 유형으로 취급하고, 해당 3개 유형에 대해서는 사전 한도 설정과 무관하게 항상 명시적 승인을 요구한다
12. IF 승인된 Gated_Action의 실행이 완료되지 않은 상태로 중단되면, THEN THE Approval_Gate SHALL 해당 승인을 소진 처리하지 않고 동일 멱등성 키로의 재실행에 한해 유효하게 유지한다

### Requirement 14: 감사 기록

**User Story:** 사용자로서, 어떤 에이전트가 무엇을 근거로 무엇을 했는지 나중에 되짚어 보고 싶다.

#### Acceptance Criteria

1. THE Audit_Log SHALL 각 항목에 발생 시각(UTC 기준, 밀리초 단위), 항목 순번(1부터 시작하는 정수), 에이전트 이름, 대상 Opportunity_Record 식별자(특정 기회에 속하지 않는 시스템 수준 이벤트는 예약값 "시스템"을 사용), 행동 유형, 결과의 6개 필수 필드를 기록한다
2. THE Audit_Log SHALL 신규 항목 추가만 수행하고, 이미 추가된 항목의 6개 필수 필드 값을 변경하지 않으며 이미 추가된 항목을 제거하지 않는다
3. IF 이미 추가된 Audit_Log 항목에 대한 수정 요청 또는 삭제 요청이 발생하면, THEN THE Revenue_Engine SHALL 해당 요청을 실행하지 않고 거부 사유를 포함한 오류를 반환하며, 요청 전과 요청 후의 Audit_Log 항목 개수와 각 항목의 필드 값을 동일하게 유지한다
4. WHEN Audit_Log에 새 항목이 추가되면, THE Audit_Log SHALL 해당 항목의 항목 순번을 직전 항목의 항목 순번보다 1 큰 값으로 부여하고, 해당 항목의 발생 시각이 직전 항목의 발생 시각보다 이전이 되지 않도록 기록한다
5. IF Audit_Log 기록 요청에서 6개 필수 필드 중 하나 이상이 비어 있으면, THEN THE Audit_Log SHALL 해당 항목을 추가하지 않고 누락 필드명을 포함한 오류를 반환한다
6. WHEN 사용자가 특정 Opportunity_Record의 이력을 요청하면, THE Revenue_Engine SHALL 해당 식별자의 모든 Audit_Log 항목을 발생 시각 오름차순으로 반환하고, 발생 시각이 동일한 항목은 항목 순번 오름차순으로 배치하며, 해당 식별자의 항목이 0개인 경우 빈 목록을 반환한다
7. THE Audit_Log SHALL 행동 유형이 판정인 항목에 해당 판정에 사용된 Evidence_Item 식별자 목록을 기록하고, 사용된 Evidence_Item이 없는 경우 빈 목록으로 기록한다

### Requirement 15: Playbook 문서 직렬화와 파싱

**User Story:** 사용자로서, Playbook을 사람이 읽는 문서로 확인하고 다시 시스템으로 불러와 이어서 실행하고 싶다.

#### Acceptance Criteria

1. WHEN Playbook 객체에 대한 직렬화가 요청되면, THE Playbook_Serializer SHALL 마일스톤 섹션, 작업 섹션, Kill_Criteria 섹션의 3개 필수 섹션을 이 순서대로 포함한 마크다운 문서를 생성하고, 각 작업 항목에 담당 에이전트명, 완료 판정 기준, 예상 소요 시간(분 단위 정수), 예상 비용(통화 단위 및 소수점 둘째 자리까지의 수치)을, 각 Kill_Criteria 항목에 기준 지표명, 임계값, 판정 시점을 빠짐없이 출력한다
2. WHEN 3개 필수 섹션이 모두 존재하고 각 필수 필드가 기준 1의 형식을 충족하는 마크다운 Playbook 문서가 입력되면, THE Playbook_Parser SHALL 해당 문서를 Playbook 객체로 변환하고 마일스톤 목록, 마일스톤별 작업 목록, 각 작업의 담당 에이전트·완료 판정 기준·예상 소요 시간·예상 비용, Kill_Criteria 목록의 기준 지표·임계값·판정 시점을 문서에 기재된 순서 그대로 복원한다
3. IF 입력 마크다운 Playbook 문서가 3개 필수 섹션 중 하나 이상을 누락하거나 동일 필수 섹션을 2회 이상 포함하면, THEN THE Playbook_Parser SHALL Playbook 객체를 생성하지 않고 누락 또는 중복된 섹션명을 포함한 오류를 반환하며 입력 문서를 변경하지 않는다
4. THE Revenue_Engine SHALL 기준 1과 기준 2의 형식을 충족하는 모든 Playbook 객체 P에 대해 Playbook_Parser가 Playbook_Serializer의 출력을 변환한 결과 객체가 P와 동등하도록 한다. 여기서 동등은 마일스톤 개수와 순서, 마일스톤별 작업 개수와 순서, 각 작업의 담당 에이전트·완료 판정 기준·예상 소요 시간·예상 비용 값, Kill_Criteria 개수와 순서 및 각 항목의 기준 지표·임계값·판정 시점 값이 모두 일치함을 의미한다 (라운드트립 속성)
5. THE Revenue_Engine SHALL 기준 2의 조건을 충족하는 모든 마크다운 Playbook 문서 D에 대해, D를 파싱한 객체를 직렬화한 문서를 다시 파싱한 결과가 D를 파싱한 객체와 기준 4의 동등 정의에 따라 일치하도록 한다 (파싱 멱등 속성)
6. THE Playbook_Serializer SHALL 동일한 Playbook 객체를 임의 횟수 직렬화할 때 공백, 줄바꿈, 항목 순서를 포함하여 문자 단위로 완전히 동일한 마크다운 문서를 생성하고, 출력에 실행 시각·난수·환경 의존 값을 포함하지 않는다 (결정적 출력 속성)
7. THE Revenue_Engine SHALL 기준 1과 기준 2의 형식을 충족하는 모든 Playbook 객체 P에 대해, P를 직렬화한 문서를 파싱한 후 다시 직렬화한 문서가 P를 직렬화한 문서와 문자 단위로 동일하도록 한다 (직렬화 정규형 멱등 속성)
8. IF 입력 마크다운 Playbook 문서의 필수 섹션이 존재하나 필수 필드 값이 비어 있거나 예상 소요 시간이 30 이상 2400 이하의 정수(분)가 아니거나 예상 비용 또는 Kill_Criteria 임계값이 수치로 해석되지 않으면, THEN THE Playbook_Parser SHALL Playbook 객체를 생성하지 않고 위반된 항목 위치와 위반 유형을 나타내는 오류를 반환한다
9. IF 입력 마크다운 Playbook 문서의 길이가 1,000,000자를 초과하거나 마일스톤 개수가 1개 미만 또는 50개를 초과하거나 단일 마일스톤의 작업 개수가 1개 미만 또는 200개를 초과하거나 Kill_Criteria 항목 개수가 1개 미만 또는 20개를 초과하면, THEN THE Playbook_Parser SHALL 초과 또는 미달한 항목명과 허용 범위를 포함한 오류를 반환한다

### Requirement 16: 오류 처리와 상태 복구

**User Story:** 사용자로서, 중간에 실패해도 처음부터 다시 하지 않고 이어서 진행하고 싶다.

#### Acceptance Criteria

1. WHEN 정의된 10단계(탐색, 현실성 판정, 시장 검증, 경제성 분석, 컴플라이언스 심사, 순위화, 계획, 구현, 유통, 계측) 중 하나가 완료로 판정되면, THE Revenue_Engine SHALL 해당 Opportunity_Record의 식별자, 마지막으로 완료된 단계명, 완료 시각, 단계 산출물 식별자를 영속 저장하고, 단계 완료 판정 시각부터 해당 영속 저장이 확정(커밋 확정)된 시각까지의 경과 시간을 5초 이내로 유지하며, 확정된 기록을 프로세스 종료 이후에도 보존한다
2. WHEN 사용자가 중단된 실행의 재개를 요청하면, THE Orchestrator SHALL 저장된 마지막으로 완료된 단계명을 조회하여 정의된 단계 순서상 그 다음 단계 1개부터 실행하고, 이미 완료된 단계를 재실행하지 않으며 해당 단계의 기존 산출물을 변경하지 않는다
3. IF 외부 데이터 조회가 실패하거나 조회 요청이 30초 이내에 응답하지 않으면, THEN THE Opportunity_Scout SHALL 동일 조회 대상에 대해 최대 2회까지 재시도하고, 재시도 후에도 실패한 경우 실패한 조회 대상 식별 정보와 실패 사유를 Audit_Log에 기록한 뒤 확보된 Evidence_Item만으로 결과를 반환하며, 확보된 Evidence_Item이 0개인 후보는 "근거 미확보"로 표시한다
4. IF 요청된 상태 전이가 정의된 허용 전이 집합(정의된 단계 순서에 따른 순차 전이, "재평가 필요"·"차단"·"중단"·"시장성 부족"·"경제성 불가"·"근거 미확보"·"미완성"으로의 횡단 전이, "재평가 필요"에서 "탐색됨"으로의 복귀 전이, "미완성"에서 "검증 대기"로의 보완 후 재판정 전이, "심사 보류"에서 "심사 통과"로의 근거 확보 후 전이)에 포함되지 않으면, THEN THE Revenue_Engine SHALL 해당 전이를 수행하지 않고 현재 상태를 변경 없이 유지하며 현재 상태명과 요청된 상태명을 포함한 오류를 반환한다
5. IF 동일 Opportunity_Record에 대한 실행 요청이 이미 진행 중이면, THEN THE Orchestrator SHALL 신규 요청을 실행하지 않고 진행 중인 단계명과 해당 단계 시작 시각을 포함한 거절 응답을 반환하며, 진행 중인 실행의 상태를 변경하지 않는다
6. IF 재개 요청 대상 Opportunity_Record에 완료된 단계 기록이 존재하지 않으면, THEN THE Orchestrator SHALL 정의된 단계 순서의 첫 번째 단계부터 실행하고 재개가 아닌 신규 실행임을 사용자에게 제시한다
7. IF 진행 중으로 표시된 단계의 진행 표시가 30분 동안 갱신되지 않으면, THEN THE Orchestrator SHALL 해당 단계를 "비정상 종료"로 기록하고 마지막으로 완료된 단계 상태를 유지하여 재개 요청을 허용한다
8. THE Revenue_Engine SHALL 횡단 전이를 순차 전이 순서와 무관하게 해당 전이 조건이 충족된 활성 상태에서 허용한다
9. WHEN 상태가 "재평가 필요"인 Opportunity_Record에 대해 재평가가 요청되면, THE Orchestrator SHALL 해당 레코드의 상태를 "탐색됨"으로 전이하고 정의된 단계 순서의 첫 번째 단계부터 재실행하며 전이 사유를 Audit_Log에 기록한다
10. THE Revenue_Engine SHALL 체크포인트 저장을 Persistence_Port 계약을 통해 수행하고, 해당 계약은 저장 확정(커밋 확정) 시점을 호출자에게 반환한다
11. THE Revenue_Engine SHALL 저장 확정이 반환되지 않은 체크포인트를 완료로 간주하지 않으며, 저장 확정 전에 후속 단계를 시작하지 않는다
12. IF 체크포인트 저장이 5초 이내에 확정되지 않으면, THEN THE Revenue_Engine SHALL 해당 단계를 완료로 기록하지 않고 저장 실패를 Audit_Log에 기록하며 직전 완료 상태를 유지한다
