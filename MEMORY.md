# MEMORY — Notion DB 스키마 + Phase 사전 셋업 + 세션 관리

> **컴포넌트:** Compound AI Systems 의 *Memory (M)*
> **역할:** 상태 / 결정 로그 / 컨텍스트 보존. 두 계층:
> - **세션 메모리 (휘발성)** — `save-session`/`resume-session`/`checkpoint`/`strategic-compact`/`context-budget` (ECC)
> - **프로젝트 메모리 (영속)** — Notion DB + Linear + `architecture-decision-records`/`knowledge-ops` (ECC)

---

## 2-tier 메모리 모델

### Tier 1: 세션 메모리 (휘발성)

Claude Code 세션 내 컨텍스트. 세션 종료 시 압축·압축 해제로 유지.

| 스킬 | 시점 |
|------|-----|
| `/everything-claude-code:save-session` | 매일 종료 (`_workspace/_sessions/` 에 저장) |
| `/everything-claude-code:resume-session` | 매일 시작 (이전 컨텍스트 로드) |
| `/everything-claude-code:checkpoint` | 중요 결정 직후 (사인오프, 게이트 통과) |
| `/everything-claude-code:strategic-compact` | step 종료 시점 (도구 호출 ~50건마다) |
| `/everything-claude-code:context-budget` | 컨텍스트 무거울 때 (대형 PRD 작성 중) |

### Tier 2: 프로젝트 메모리 (영속)

Notion DB + Linear + Figma. 세션 무관, 모든 사용자가 접근.

| 저장소 | 무엇 | 변경 권한 |
|-------|------|----------|
| **Notion DB** | 결정 로그 / 리스크 / 가설 / 페르소나 / Events / Tokens / Components / Runbooks | PM (write), 사용자 (read+comment) |
| **Notion page** | 산출물 본문 (BRD/MRD/PRD/Runbook 등) | 작성자 (write), 리뷰어 (comment) |
| **Linear** | 백로그 (Outcome / Opportunity / Solution / Story / Task) | PM/Eng Lead (write) |
| **Figma** | 디자인 산출물 (Wireframe / Prototype / Tokens / Components) | Designer (write) |
| **ADR** (Notion page) | 각 중요 결정 = 1 ADR (`architecture-decision-records` 형식) | 결정자 (write) |

---

## 핵심 4종 Notion DB 스키마 (전 Phase 공통)

### 1. Risks DB (12 필드)

| 필드 | 타입 | 비고 |
|------|------|------|
| `ID` | text | `R-001` 형식, auto-increment |
| `제목` | text | 1줄 요약 |
| `설명` | rich_text | 본문 |
| `카테고리` | select | Legal / Tech / Market / Ops / Finance / People |
| `확률` | select | Low (1) / Med (2) / High (3) |
| `임팩트` | select | Low (1) / Med (2) / High (3) |
| `점수` | formula | `prop("확률") * prop("임팩트")` (1-9) |
| `완화 전략` | rich_text | mitigation 본문 |
| `오너` | person | 책임자 1명 |
| `다음 리뷰 일자` | date | YYYY-MM-DD |
| `상태` | select | Open / Mitigating / Closed / Accepted |
| `Linear issue url` | url | `risk` 라벨 issue 링크 |

**검증 룰 (P1-V4):** 점수 ≥9 (High×High) Risk 는 오너 null 금지.

### 2. Hypotheses DB (11 필드)

| 필드 | 타입 | 비고 |
|------|------|------|
| `ID` | text | `H-001` |
| `본문` | rich_text | "If [change], then [outcome], because [reason]" |
| `카테고리` | select | D (Desirability) / U (Usability) / F (Feasibility) / V (Viability) |
| `ICE` | number | Impact × Confidence × Ease (1-1000) |
| `검증 방법` | multi_select | 인터뷰 / 프로토타입 / A·B / 데스크리서치 / Smoke test |
| `검증 시점` | select | Phase 2 / Phase 3 / Phase 4 |
| `출처` | text | `BRD §3` / `MRD §5` / `Assumption A-XXX` |
| `오너` | person | |
| `상태` | select | Open / Testing / Validated / Invalidated / Pivoted |
| `Linear issue url` | url | `hypothesis` 라벨 issue |
| `검증 결과` | rich_text | 결과 + 인용 데이터 |

**검증 룰 (P1-V9):** D/U/F/V 각 카테고리 ≥1, ICE null = 0.

### 3. Dependencies DB (8 필드)

| 필드 | 타입 | 비고 |
|------|------|------|
| `ID` | text | `D-001` |
| `의존 대상` | text | 외부 API / Vendor / Data 소스 / Legal entity |
| `유형` | select | API / Vendor / Data / Legal |
| `계약 상태` | select | Pending / Signed / Renewed / Expired |
| `SLA 본문` | rich_text | uptime / latency / 응답 SLA |
| `SLA URL` | url | 계약서 / 문서 link |
| `오너` | person | |
| `리스크 매핑` | relation | Risks DB (R-XXX) |

### 4. Approvals DB (6 필드)

| 필드 | 타입 | 비고 |
|------|------|------|
| `Page link` | relation | 사인오프 대상 page |
| `Approver` | person | 1명 |
| `Step ID` | text | `1.1` ~ `4.14` |
| `일자` | date | YYYY-MM-DD |
| `Status` | select | pending / approved / rejected |
| `코멘트` | rich_text | reject 사유 / 조건부 승인 등 |

**검증 룰 (P1-V10):** BRD page → CEO + 재무 + 법무 = approved 3건 필수.

---

## Phase 별 추가 DB

| Phase | 추가 DB | 핵심 필드 |
|-------|---------|---------|
| **Phase 1** | `Stakeholders` / `Assumptions` / `Decisions` | 인물 정보 / 가정 본문 + 검증 시점 / 결정 ID + ADR url |
| **Phase 2** | `Personas` / `Insights` / `Opportunities` | JTBD/Pain/Goal/Quote / 인터뷰 발췌 + 태그 / OST Outcome 분해 |
| **Phase 3** | `Events` (Measurement) / `Test Cases` | Event name + Properties + Owner / 케이스 ID + Spec |
| **Phase 4** | `Microcopy` / `Tokens` / `Components` / `Runbooks` / `Performance Budgets` | 카피 + 컨텍스트 + 변형 / DTCG 1.0 JSON / 컴포넌트 카탈로그 / Runbook 본문 / 페이지 타입별 한도 |

---

## Phase 별 사전 셋업

각 Phase 시작 *전* 인프라 준비. 누락 시 첫 step 시작 불가.

### Phase 1 사전 셋업

**Notion:**
- 폴더 `01. Phase 1`
- 7 step 빈 page (1.1 BRD ~ 1.7 가설 보드)
- DB 7종 — Risks / Assumptions / Dependencies / Stakeholders / Hypotheses / Decisions / Approvals

**Linear:**
- Team `<프로젝트명>` 생성
- Project `Phase 1 — Strategy & Discovery`
- Labels: `hypothesis`, `risk`, `dependency`, `legal`, `discovery`

**Figma:**
- 미사용 (Phase 2.3 이후 도입)

### Phase 2 사전 셋업

**Notion:**
- 폴더 `02. Phase 2`
- 5 step 빈 page (2.1 인터뷰 ~ 2.5 Assumption Testing)
- 추가 DB 3종 — Personas / Insights / Opportunities
- 인터뷰 동의서 템플릿 page (1회 작성, 모든 인터뷰에 재사용)

**Linear:**
- Project `Phase 2 — Discovery`
- Outcome cycle 1개 (OST 의 Outcome 1개 — Step 2.4 에서 결정)

**Figma:**
- 파일 `As-is User Journeys`
- 파일 `OST Tree`

### Phase 3 사전 셋업

**Notion:**
- 폴더 `03. Phase 3`
- 9 step 빈 page (3.1 PRD §1 ~ 3.9 Test Strategy)
- 추가 DB 2종 — Events (Measurement Plan) / Test Cases
- PRD 메인 page (§1/§2/§3 구조 — 3.1~3.3 의 컨테이너)

**Linear:**
- Project `Phase 3 — PRD & Solution`
- 마일스톤 3개 (Dogfood / Beta / GA)
- Epic / Story 백로그 시작
- CCB 회의 cycle (격주)

**Figma:**
- Key Flow 파일 (PRD §2 임베드 대상)

### Phase 4 사전 셋업

**Notion:**
- 폴더 `04. Phase 4`
- 14 step 빈 page (4.1 IA ~ 4.14 사용성 테스트)
- 추가 DB 5종 — Microcopy / Tokens / Components / Runbooks / Performance Budgets
- SEO 전략서 / OpenAPI 스펙 / ERD / Postmortem 템플릿 빈 page

**Linear:**
- Project `Phase 4 — UX & Design System`
- On-call rotation 캘린더 cycle (Step 4.13 진입 직전)

**Figma:**
- 파일 `Design Tokens (DTCG 1.0)`
- 파일 `Component Library`
- 파일 `Wireframes`
- 파일 `Storyboards (9 states)`
- 파일 `Prototypes`
- Code Connect 셋업

---

## Step → Step 메모리 입력 누적 매트릭스

각 step 의 *입력 메모리* (이전 step 산출물 참조). 매 step 시작 시 PLANNER 가 본 표 참조해서 "어떤 이전 산출물 읽어야 하는지" 안내.

### Phase 1

| Step | 입력 메모리 |
|------|---------|
| **1.1** BRD | (첫 step — 입력 없음) |
| **1.2** MRD | BRD §1 인용 출처 |
| **1.3** RACI | BRD §6 의사결정 요청 |
| **1.4** Risk + 법무 | BRD §5 Top 3 + MRD §7 가정 |
| **1.5** 예산 | BRD §3 ROI + RACI 인물 + Risk 컨틴전시 |
| **1.6** 듀얼트랙 | RACI + 캐퍼시티 |
| **1.7** 가설 | BRD §3 + MRD §5 + Assumptions Log |

### Phase 2

| Step | 입력 메모리 |
|------|---------|
| **2.1** 인터뷰 | Hypotheses + Personas DB (셋업) |
| **2.2** 정량 + 실험 | Hypotheses (검증 대상) |
| **2.3** 페르소나 + As-is | Insights DB (인터뷰 코딩 결과) |
| **2.4** OST | Personas + Insights + Hypotheses |
| **2.5** Assumption Testing | Hypotheses 상태 갱신 |

### Phase 3

| Step | 입력 메모리 |
|------|---------|
| **3.1** PRD §1 | BRD + MRD + Opportunities |
| **3.2** PRD §2 + 11항목 | OST + Hypotheses 검증 결과 |
| **3.3** SLO/SLA/OLA | PRD §1, §2 |
| **3.4** 다관점 리뷰 | PRD v0.1 (3.1~3.3 산출물) |
| **3.5** ADR + CCB | 모든 PRD 결정 누적 |
| **3.6** 백로그 + RTM | PRD §2 → RTM 매핑 |
| **3.7** DPIA | PRD §2 데이터 흐름 |
| **3.8** Measurement | KPI ↔ Event ↔ Owner |
| **3.9** Test Strategy | PRD 비기능 → 테스트 매핑 |

### Phase 4

| Step | 입력 메모리 |
|------|---------|
| **4.1** IA + i18n | PRD §2 Key Flow + RTM |
| **4.2** 컨텐츠 + Voice & Tone | Personas + 브랜드 자료 |
| **4.3** SEO | IA + 컨텐츠 모델 |
| **4.4** Wireframe | IA + To-be 여정 (4.5 와 순환 — 둘 다 미완 상태에서 동시 시작 가능) |
| **4.5** To-be 여정 | As-is 여정 (2.3) |
| **4.6** 프로토타입 | Wireframe + Key Flow |
| **4.7** 스토리보드 + 9 상태 | Microcopy (4.2) → 1:1 매핑 |
| **4.8** 토큰 | 브랜드 (4.2 Voice & Tone) |
| **4.9** 컴포넌트 | 토큰 (4.8) |
| **4.10** 접근성 | 9 상태 + 토큰 + 컴포넌트 |
| **4.11** 핸드오프 | 컴포넌트 + RTM + Test Strategy |
| **4.12** 성능 | SLO (3.3) + Component (4.9) |
| **4.13** Operational Readiness | SLO + DPIA + 모든 Risks |
| **4.14** 사용성 테스트 | 프로토타입 + Personas |

---

## 결정 로그 (ADR + Decisions DB) 관리

### `/everything-claude-code:architecture-decision-records` 적용 패턴

각 *중요 결정* 은 별도 Notion page 로 기록 (ADR 형식):

```markdown
# ADR-NNN: [결정 제목]

## Context
무엇이 결정을 요구했는가 (배경 + 제약)

## Decision
무엇을 결정했는가

## Consequence
- Positive: ...
- Negative: ...
- Neutral: ...

## Alternatives Considered
- A: ...
- B: ...

## Owner / Date / Reviewers
```

### Decisions DB row (ADR 의 메타)

| 필드 | 타입 |
|------|------|
| `ADR ID` | text (`ADR-001`) |
| `제목` | text |
| `Step` | text (`1.4` / `3.5` 등) |
| `상태` | select (Proposed / Accepted / Superseded / Deprecated) |
| `결정자` | person |
| `일자` | date |
| `ADR page url` | url |
| `대체된 ADR` | relation (Superseded by ADR-XXX) |

---

## `/everything-claude-code:knowledge-ops` 활용

조직도 / 인물 정보 / 부서 권한 / 운영 규약 등 *반복 참조 정보* 의 구조화 저장. RACI (Step 1.3) 작성 시 핵심.

용도:
- 조직도 → Stakeholders DB rows
- 부서별 권한 → 권한 매트릭스 (Step 4.11)
- 인물 ↔ 역할 매핑 → RACI

---

## 메모리 관련 함정 (안티패턴)

| 함정 | 결과 | 회피 |
|------|------|------|
| **Memory 미사용** | 매 step 처음부터 시작 → 일관성 붕괴 | 각 step 시작 시 본 문서 §누적 매트릭스 참조 의무 |
| **세션 메모리만 의존** | 세션 종료 시 결정 소실 → 다음 사용자/세션이 모름 | Tier 2 (Notion DB) 에 영속화 의무 — 매 step 종료 시 DB row 생성 |
| **DB 스키마 무시** | 자유 형식 page 만 작성 → grep/query 실패 | 본 문서의 12/11/8/6 필드 스키마 강제 |
| **ADR 누락** | 중요 결정이 page 본문에만 → 추후 "왜 그렇게 결정했지?" 추적 불가 | 결정 = 별도 ADR page + Decisions DB row 의무 |
| **Approvals DB 누락** | 외부 사인오프를 page 본문 텍스트로만 → 게이트 자동 검증 실패 | 모든 사인오프 = Approvals DB row 의무 |

---

## ID 체계

- **Risk ID**: `R-001` ~ — Risks DB
- **Hypothesis ID**: `H-001` ~ — Hypotheses DB
- **Dependency ID**: `D-001` ~ — Dependencies DB
- **Assumption ID**: `A-001` ~ — Assumptions Log
- **ADR ID**: `ADR-001` ~ — Decisions DB + 별도 page

---

*Last updated: 2026-05-10*
