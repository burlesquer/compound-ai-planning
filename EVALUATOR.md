# EVALUATOR — 검증 포인트 75개 + 게이트 G1~G4 + 안티패턴

> **컴포넌트:** Compound AI Systems 의 *Evaluator (E)*
> **역할:** 산출물 자체 검증 (자동 grep/DB query) + 다관점 리뷰 (멀티-에이전트) + 외부 사인오프 (멀티-인간) 의 4-tier 검증.
> **참조:** [ROADMAP.md](ROADMAP.md) 의 step 산출물 ↔ 본 문서의 검증 포인트는 1:N 매핑.

---

## 검증 4-tier 모델

| Tier | 메커니즘 | 예시 |
|------|---------|------|
| **T1 자동** | grep / DB query / 카운트 | "BRD §3 에 ROI 가설 표가 있는가?" → grep `## 3. ROI` |
| **T2 LLM 단일** | 단일 ECC 에이전트 | `/agents code-reviewer` PRD §3 SLO 정합성 점검 |
| **T3 LLM 합의** | `multi-plan` / `council` | PRD 다관점 리뷰 3관점 합의 |
| **T4 외부 인간** | CEO/재무/법무/Eng Lead/Designer/SRE 사인오프 | G1 BRD 사인오프 (CEO + 재무 + 법무) |

본 문서의 75 검증 포인트는 *T1~T2* 단계. 게이트 G1~G4 진입 전 모두 통과 필수. T3~T4 는 게이트 시점에 적용.

---

## Phase 1 검증 포인트 (P1-V1 ~ P1-V10) — 10건

| ID | Step | 검증 내용 | 자동 검증 패턴 (T1) |
|----|------|---------|-----------------|
| **P1-V1** | 1.1 BRD | Why now / OKR 정렬 / ROI 가설 (투자/Year1·3 목표/BEP) / 비범위 / 핵심 리스크 Top 3 / 의사결정 요청 6개 H2 모두 존재 | grep `## 1. Why now`, `## 2. OKR`, `## 3. ROI`, `## 4. 비범위`, `## 5. 핵심 리스크`, `## 6. 의사결정 요청` |
| **P1-V2** | 1.2 MRD | TAM/SAM/SOM 수치 + 경쟁사 ≥5개 비교 + 1차 출처 인용 ≥3건 | grep `## 2. TAM`, `## 3. 경쟁`, `## 6. 인용 출처` + 경쟁사 행 카운트 ≥5 + URL 카운트 ≥3 |
| **P1-V3** | 1.3 RACI | RACI 표가 ROADMAP 35 step 모두 커버 + 각 step 마다 R 1명 + A 1명 (다중 R/A 금지) | RACI 표 row 카운트 = 35, 각 row 의 R/A 컬럼 인물 1명 |
| **P1-V4** | 1.4 Risk | Risks DB row ≥10건 + 각 row 의 12 필드 모두 채움 + 점수 ≥9 (확률×임팩트) Risk 는 mitigation owner 지정 | Notion DB query: 미완 필드 0개, 점수 ≥9 + owner=null = 0건 |
| **P1-V5** | 1.4 Assumptions | Assumptions Log row ≥5건 + 각 가정의 검증 시점 (Phase 2/3/4) 명시 | DB query: 검증 시점 null = 0건 |
| **P1-V6** | 1.4 법무 1차 | 법무 1차 검토 5섹션 모두 + 즉시 조치 권고 Top 3 + 법무 사인오프 (이름·일자) | grep `## 1. 계약`, `## 2. 규제`, `## 3. 인허가`, `## 4. 약관`, `## 7. 법무 사인오프` |
| **P1-V7** | 1.5 예산 | 12개월 예산 + 분기별 burn rate + 컨틴전시 10-20% + Base/Bull/Bear 시나리오 | grep `## 1. 12개월`, `## 4. 컨틴전시`, `## 6. 시나리오` + 컨틴전시 % 파싱 in [10, 20] |
| **P1-V8** | 1.6 듀얼트랙 | "Validated" 정의 명문 + 매주 Sync 어젠다 + Discovery 이터레이션 주 12-15회 + PM/Designer/Eng Lead 3자 사인오프 | grep `## 4. "Validated"`, `## 5. 매주 Sync`, `## 8. 사인오프` + 사인오프 인물 ≥3명 |
| **P1-V9** | 1.7 가설 보드 | 가설 5-10개 + D/U/F/V 각 카테고리 ≥1 + ICE 점수 모두 매김 + Top 3 우선순위 명시 | DB query: row 카운트 ∈ [5,10], 각 카테고리 카운트 ≥1, ICE null = 0건 |
| **P1-V10** | 1.1 BRD 외부 사인오프 | BRD page 의 Approvals row 에 CEO + 재무 사인오프 (status=approved, 일자 기록) | DB query: Page=1.1 BRD, status=approved AND approver in {CEO, 재무} 행 ≥2 |

---

## Phase 2 검증 포인트 (P2-V1 ~ P2-V14) — 14건

| ID | Step | 검증 내용 | 자동 검증 패턴 |
|----|------|---------|-------------|
| **P2-V1** | 2.1 인터뷰 가이드 | leading question 0건 + open-ended 비율 ≥80% | `/agents conversation-analyzer` 평가 (가이드 텍스트 입력) |
| **P2-V2** | 2.1 인터뷰 노트 | 인터뷰 ≥10건 + 각 인터뷰의 동의서 첨부 확인 | DB query: 인사이트 DB rows ≥10, 동의서 url null = 0건 |
| **P2-V3** | 2.1 인사이트 코딩 | 친화도 분석 → 클러스터 ≥5개 + 각 클러스터의 인용 ≥3건 | DB query: 태그 distinct ≥5, 각 태그별 row ≥3 |
| **P2-V4** | 2.1 리크루팅 스펙 | 타겟 세그먼트 정의 + 제외 기준 + 유인책 + 일정 명시 | grep `## 1. 타겟`, `## 2. 제외`, `## 3. 유인책`, `## 4. 일정` |
| **P2-V5** | 2.1 동의서 템플릿 | GDPR/PIPA 정합 (보관 기간/철회권/연락처) | grep `보관 기간`, `철회`, `연락처` |
| **P2-V6** | 2.1 윤리 거버넌스 | 인터뷰 데이터 익명화 절차 + 보관·폐기 일정 명시 | grep `익명화`, `폐기 일정` |
| **P2-V7** | 2.2 분석 대시보드 | Operator question first (질문 정의) + Top 5 KPI 시각화 | grep `## 1. Operator Question`, KPI 표 row ≥5 |
| **P2-V8** | 2.2 A/B 셋업 | MDE / SRM 체크 / sample size / 결정 기준 명시 | grep `MDE`, `SRM`, `sample size`, `결정 기준` |
| **P2-V9** | 2.2 실험 거버넌스 | 실험 카탈로그 / pre-registration / 결과 공개 절차 | grep `pre-registration`, `결과 공개` |
| **P2-V10** | 2.3 페르소나 | 페르소나 ≥3개 + 각 페르소나의 JTBD + Pain + Goal + Quote ≥1건 | DB query: row ≥3, JTBD null = 0, Quote null = 0 |
| **P2-V11** | 2.4 OST Outcome | Outcome 1개 + Opportunity ≥3개 + 각 Opportunity 마다 D/U/F/V 카테고리 부여 | Figma OST + Linear: Outcome project 1개, sub-project ≥3 |
| **P2-V12** | 2.4 OST Solution | 각 Opportunity 마다 Solution ≥2개 + 각 Solution 의 Experiment ≥1개 | Linear: per Opportunity, Solution issue ≥2, sub-issue ≥1 |
| **P2-V13** | 2.5 Assumption Test | Top 5 가설 모두 검증 결과 (Validated/Invalidated/Pivoted) | DB query: ICE Top 5 가설의 status ∈ {V/I/P} = 5건 |
| **P2-V14** | 2.5 Decision Log | 검증 결과 → Decision DB row 각 1건 (cherry-picking 방지: Invalidated 도 기록) | DB query: status=Invalidated/Pivoted 가설 → Decision row 매핑 |

---

## Phase 3 검증 포인트 (P3-V1 ~ P3-V17) — 17건

| ID | Step | 검증 내용 | 자동 검증 패턴 |
|----|------|---------|-------------|
| **P3-V1** | 3.1/3.2 PRD 3섹션 | §1 Problem / §2 Solution / §3 Launch Readiness 3 H2 모두 존재 | grep `## §1`, `## §2`, `## §3` |
| **P3-V2** | 3.2 PRD 11항목 | §2 의 11 항목 (Goal/Non-goal/Persona/JTBD/Key Flow/Functional/Non-functional/Risk/Dependency/Open Question/Out of Scope) 모두 채움 | grep H3 카운트 = 11, 각 H3 본문 ≥1줄 |
| **P3-V3** | 3.3 SLO/SLA/OLA | SLO 정의 (latency P95/P99, error rate, availability) + 측정 방법 + 위반 액션 | grep `P95`, `P99`, `error rate`, `availability`, `위반 액션` |
| **P3-V4** | 3.2 Yamashita 4원칙 | PRD 가 simple/effective/no template-trap/iterative 기준 통과 | `/agents planner` 4원칙 평가 (수동 T2) |
| **P3-V5** | 3.4 다관점 리뷰 | architect / code-reviewer / planner 3관점 코멘트 page 존재 + PRD 의 갭 보강 commit | Notion: page `3.4 Review — *` ≥3개 + PRD 변경 로그 entry 추가 |
| **P3-V6** | 3.7 DPIA | GDPR/PIPA DPIA 표준 양식 (정보 흐름/위험/완화/오너) + 법무 사인오프 | grep `정보 흐름`, `위험`, `완화`, `오너` + Approvals row (법무) |
| **P3-V7** | 3.5 ADR | 각 중요 결정 = ADR 1개 (Context/Decision/Consequence) + Decisions DB row 매핑 | Notion: ADR pages ≥5, 각 page의 Decisions DB row 1:1 |
| **P3-V8** | 3.5 CCB | CCB 운영 규약 (격주 cycle / 변경 요청 절차 / 승인 권한) + Linear cycle 셋업 | grep `격주`, `변경 요청 절차`, `승인 권한` + Linear cycle 1개 |
| **P3-V9** | 3.6 RTM | RTM 표 = PRD §2 항목 모두 커버 + 각 row 의 (요구사항 ID → 설계 → 테스트 → 게이트) 4 컬럼 채움 | RTM row 카운트 = PRD §2 기능 카운트, null 셀 = 0 |
| **P3-V10** | 3.1 Problem 정합 | PRD §1 의 Problem statement 가 BRD §3 ROI 가설 + Personas Pain 과 정렬 | `/agents code-reviewer` 정합 평가 (수동 T2) |
| **P3-V11** | 3.5 살아있는 PRD | PRD 의 변경 로그 H2 존재 + 각 변경의 ADR 백링크 | grep `## 변경 로그` + 각 entry 의 ADR url ≥1 |
| **P3-V12** | 3.4 Review process | PRD v0.1 → 리뷰 → v0.2 (보강) 의 Notion 버전 기록 | Notion page version history ≥2 |
| **P3-V13** | 3.8 Event Taxonomy | Event ≥20개 + 각 Event 의 Properties 정의 + Owner | DB query: Events DB rows ≥20, Properties null = 0, Owner null = 0 |
| **P3-V14** | 3.8 KPI ↔ Event 매핑 | Top 5 KPI 모두 측정 가능한 Event 매핑 + Funnel/Cohort/Retention 정의 | KPI ↔ Event 표 row ≥5, 정의 H3 ≥3 |
| **P3-V15** | 3.9 Test Pyramid | Unit 70% / Integration 20% / E2E 10% 비율 명시 + 각 도구 선택 | grep `Unit 70`, `Integration 20`, `E2E 10` + 도구 표 |
| **P3-V16** | 3.9 E2E 케이스 목록 | P0 플로우 (≥5개) 모두 E2E 케이스 정의 + Playwright 스펙 초안 | E2E 케이스 표 row ≥5, Spec 파일 ≥5 |
| **P3-V17** | 3.9 비기능 테스트 | 보안 (OWASP ZAP/Snyk/Semgrep) + 성능 (k6/Lighthouse) + 접근성 (axe) 도구 모두 결정 | grep `OWASP`, `k6 OR Lighthouse`, `axe` |

---

## Phase 4 검증 포인트 (P4-V1 ~ P4-V34) — 34건

### 4.1~4.2 IA / Content

| ID | Step | 검증 내용 |
|----|------|---------|
| **P4-V1** | 4.1 Sitemap | 모든 페이지 타입의 URL 패턴 + depth ≤4 + breadcrumb 정합 |
| **P4-V2** | 4.1 i18n 스펙 | locale 매트릭스 + CLDR plural rules + fallback chain + TMS workflow |
| **P4-V3** | 4.2 컨텐츠 모델 ERD | 엔티티 ≥5 + 관계 (1:N / N:M) + 필드 정의 + 권한 매트릭스 |
| **P4-V4** | 4.2 Voice & Tone | 4축 (Formal-Casual / Serious-Funny / Reverent-Irreverent / Matter-of-fact-Enthusiastic) + 컨텍스트별 톤 매트릭스 |
| **P4-V5** | 4.2 마이크로카피 라이브러리 | 50+ 마이크로카피 + 각 카피의 컨텍스트 + 변형 (성공/에러/로딩) |
| **P4-V6** | 4.2 컨텐츠 거버넌스 | 컨텐츠 작성 워크플로 + 리뷰 절차 + 다국어 동기화 규약 |

### 4.3 SEO

| ID | Step | 검증 내용 |
|----|------|---------|
| **P4-V7** | 4.3 SEO 전략 | 키워드 매핑 + 메타 (title/description) 길이 정책 + Schema.org JSON-LD 패턴 + sitemap.xml + robots.txt |
| **P4-V8** | 4.3 hreflang | 모든 다국어 페이지의 hreflang 태그 매트릭스 + x-default 정의 |

### 4.4~4.6 Wireframe / Journey / Prototype

| ID | Step | 검증 내용 |
|----|------|---------|
| **P4-V9** | 4.4 와이어프레임 | 페이지 타입별 와이어프레임 ≥10 + 9가지 상태 중 Default+Loading+Error 최소 3 상태 표현 |
| **P4-V10** | 4.5 To-be 여정 | As-is 와 1:1 비교 가능 (동일 단계 수) + 개선 포인트 강조 표시 |
| **P4-V11** | 4.6 프로토타입 | P0 플로우 ≥3개 모두 인터랙티브 + Figma 공유 link 활성 |

### 4.7 9가지 상태 + 에러

| ID | Step | 검증 내용 |
|----|------|---------|
| **P4-V12** | 4.7 9 상태 | Default/Empty/Loading/Error/Success/Permission/Offline/Responsive/Animation 모두 컴포넌트별 정의 |
| **P4-V13** | 4.7 에러 분류 | Recoverable/Unrecoverable × User/System 4분면 매트릭스 + 각 칸 ≥1 예시 |
| **P4-V14** | 4.7 복구 경로 | 모든 Error 상태에 *복구 액션* 1개 이상 명시 (재시도/취소/지원 연락) |

### 4.8 디자인 토큰 (DTCG 1.0)

| ID | Step | 검증 내용 |
|----|------|---------|
| **P4-V15** | 4.8 DTCG 1.0 JSON | W3C Design Tokens Format Module 1.0 스펙 정합 ($value/$type/$description) |
| **P4-V16** | 4.8 토큰 카테고리 | Color/Typography/Spacing/Radius/Shadow/Motion 6 카테고리 모두 |
| **P4-V17** | 4.8 RTL | RTL 토큰 (logical properties: inline-start/end) 정의 + LTR/RTL 토글 시연 |

### 4.9 컴포넌트 라이브러리

| ID | Step | 검증 내용 |
|----|------|---------|
| **P4-V18** | 4.9 컴포넌트 카탈로그 | 디자인 시스템 컴포넌트 ≥30 + 각 컴포넌트의 변형 (size/state) + Figma Variants |
| **P4-V19** | 4.9 Storybook | 모든 컴포넌트 = Storybook story 1:1 + Controls/Docs 자동 생성 |

### 4.10 접근성

| ID | Step | 검증 내용 |
|----|------|---------|
| **P4-V20** | 4.10 WCAG 2.2 AA+ | axe-core 자동 감사 0 critical + 수동 키보드 내비/스크린리더 통과 |
| **P4-V21** | 4.10 법적 컴플라이언스 | ADA (US) + 장차법 (KR) + EN 301 549 (EU) 사인오프 by 법무 |

### 4.11 핸드오프

| ID | Step | 검증 내용 |
|----|------|---------|
| **P4-V22** | 4.11 OpenAPI v1 | OpenAPI 3.x 스펙 (모든 엔드포인트 + 스키마 + 응답 코드) + Swagger UI 렌더 |
| **P4-V23** | 4.11 ERD | 모든 엔티티 + 관계 + PK/FK + 인덱스 후보 |
| **P4-V24** | 4.11 권한 매트릭스 | 역할 × 리소스 × 작업 (R/W/D) 매트릭스 + RBAC/ABAC 결정 |
| **P4-V25** | 4.11 semver 정책 | API 버저닝 (URI / header / body) + breaking change 정의 + deprecation 절차 |

### 4.12 성능

| ID | Step | 검증 내용 |
|----|------|---------|
| **P4-V26** | 4.12 성능 기준선 | Core Web Vitals 측정 (LCP/INP/CLS) baseline 기록 |
| **P4-V27** | 4.12 Performance Budget | page type별 JS / CSS / image / total weight 한도 + per-route 정의 |
| **P4-V28** | 4.12 CI 게이트 | Lighthouse CI / Bundle size 자동 측정 + budget 초과 시 PR 차단 |

### 4.13 Operational Readiness

| ID | Step | 검증 내용 |
|----|------|---------|
| **P4-V29** | 4.13 Runbook | 서비스별 Runbook + 의사결정 트리 (P0~P3 분류 → 액션) |
| **P4-V30** | 4.13 On-call rotation | 24/7 커버리지 + 1차/2차 escalation + 캘린더 활성 |
| **P4-V31** | 4.13 Escalation Matrix | P0~P3 우선순위별 채널 (PagerDuty/Slack/Phone) + 응답 SLA |
| **P4-V32** | 4.13 DR 계획서 | RTO / RPO 정의 + 백업 정책 + 분기별 DR 시뮬레이션 일정 |
| **P4-V33** | 4.13 Postmortem 템플릿 | Blameless / 5 Whys / Action Item (오너+기한) + 공유 채널 |

### 4.14 사용성 테스트

| ID | Step | 검증 내용 |
|----|------|---------|
| **P4-V34** | 4.14 사용성 테스트 | 5-8명 참가자 + 태스크 ≥3개 + 성공률 / 시간 / SUS 점수 측정 + 백로그 정제 결과 |

---

## 게이트 G1~G4 — *Evaluator-only* compound

각 게이트는 **사용자가 직접 ECC 슬래시 호출**. harness-pilot 은 시뮬레이션 없이 결과 page 존재 + 사인오프만 확인.

### G1 (Phase 1 → 2)

| 항목 | 기준 |
|------|------|
| **자동 검증 (T1)** | P1-V1 ~ P1-V10 모두 통과 (10건) |
| **다관점 리뷰 (T3)** | `/agents architect`, `/agents code-reviewer`, `/agents security-reviewer`, `/agents planner` 4관점 + Notion page 보관 |
| **외부 사인오프 (T4)** | CEO + 재무 + 법무 (Approvals DB status=approved 3건) |
| **롤백 조건** | 사인오프 1명이라도 reject → Phase 1 재진입, 해당 step 보강 후 재게이트 |
| **통과 시 산출물** | `_workspace/STATE.md` 의 G1 상태 = passed, 일자 + 사인오프 인물 기록 |

### G2 (Phase 2 → 3)

| 항목 | 기준 |
|------|------|
| **자동 검증** | P2-V1 ~ P2-V14 모두 통과 (14건) |
| **다관점 리뷰** | `/agents planner`, `/agents code-reviewer`, `/everything-claude-code:council` 3관점 (4-voice) |
| **외부 사인오프** | Product Lead + Research Lead + Design Lead (3명) |
| **롤백 조건** | OST Outcome 미정의 / 페르소나 <3개 / 가설 검증 결과 0건 → Phase 2 재진입 |

### G3 (Phase 3 → 4)

| 항목 | 기준 |
|------|------|
| **자동 검증** | P3-V1 ~ P3-V17 모두 통과 (17건) |
| **다관점 리뷰** | `/agents architect`, `/agents code-reviewer`, `/agents planner`, `/agents security-reviewer` + `/everything-claude-code:multi-plan` (4관점 + 합의 plan) |
| **외부 사인오프** | CEO + Eng Lead + Design Lead + 법무 (4명, DPIA 포함) |
| **롤백 조건** | PRD 11항목 미완 / DPIA 미사인 / RTM 갭 → Phase 3 재진입 |

### G4 (Phase 4 → 구현 진입)

| 항목 | 기준 |
|------|------|
| **자동 검증** | P4-V1 ~ P4-V34 모두 통과 (34건) |
| **다관점 리뷰** | `/agents architect`, `/agents a11y-architect`, `/agents code-reviewer`, `/agents security-reviewer` + `/everything-claude-code:multi-plan` (4관점 + 합의) |
| **외부 사인오프** | Designer Lead + Eng Lead + SRE Lead + 법무 (접근성 법적 컴플라이언스) |
| **롤백 조건** | WCAG critical 잔존 / Performance Budget 미정의 / Runbook 미작성 → Phase 4 재진입 |

---

## 안티패턴 9개 (게이트마다 점검)

| # | 패턴 | 증상 | 회피 |
|---|------|------|------|
| **AP-1** | **Discovery 생략 PRD** | Personas/JTBD 없이 PRD §2 작성 | Phase 2 의 페르소나·OST 강제 (G2 없이 G3 진입 차단) |
| **AP-2** | **Single-Evaluator** | 한 에이전트만 호출하고 게이트 통과 시도 | 게이트마다 ≥3 관점 강제 (G1=4, G2=3, G3=4, G4=4) |
| **AP-3** | **Memory 미사용** | 매 step 처음부터 시작, 이전 결정 무시 | 각 step 시작 시 이전 step 의 Notion DB 참조 강제 (PLANNER §step 시퀀스) |
| **AP-4** | **Retriever 단독 의존** | `deep-research` 결과를 그대로 산출물 본문에 (Generator 우회) | RETRIEVER 의 출처 → GENERATOR 의 사람 합의 단계 의무 |
| **AP-5** | **Tool 직접 호출 없이 Generator 만** | Notion/Linear 미반영 → 다음 step 의 Memory 참조 실패 | step 종료 시 TOOL 호출 (page 생성 / DB row 생성) 의무 |
| **AP-6** | **Planner 생략** | `plan` 호출 없이 바로 시작 → 작업 분해 결여 | 각 step 시작 시 `plan` 호출 의무 (PLANNER §공통 진입) |
| **AP-7** | **Single-LLM 검증** | 5종 에이전트 중 하나만 호출 | 게이트 다관점 리뷰 강제 — `multi-plan`/`council` 합의 메커니즘 사용 |
| **AP-8** | **DPIA 누락** | PRD 작성 후 DPIA 사후 진행 → 데이터 흐름 변경 시 PRD 재작업 | 3.7 DPIA 를 3.5 ADR 직후로 배치 (개인정보 → 데이터 흐름 → 거버넌스 순) |
| **AP-9** | **9 상태 누락** | Default + Success 만 디자인 → Empty/Loading/Error 의 사용자 경험 결여 | 4.7 의 9 상태 매트릭스 강제, 4.9 컴포넌트마다 ≥3 상태 검증 |

---

## Evaluator ECC 자원

### 다관점 에이전트 (`/agents <name>`)

| 에이전트 | 사용 게이트 | 관점 |
|---------|-----------|------|
| `architect` | G1, G3, G4 | 시스템 설계·기술 실현 |
| `planner` | G1, G2, G3 | Product 관점·우선순위 |
| `code-reviewer` | G1, G2, G3, G4 | 비기능·SLO·DPIA 정합 |
| `security-reviewer` | G1, G3, G4 | 보안·DPIA·법무 |
| `a11y-architect` | G4 | 접근성 (WCAG 2.2) |
| `code-architect` / `code-explorer` | Phase 4 | 아키텍처 분석 |
| `conversation-analyzer` | Phase 2.1 | 인터뷰 트랜스크립트 분석 |

### 합의 메커니즘 스킬

| 스킬 | 용도 |
|------|------|
| `/everything-claude-code:multi-plan` | 3+ 관점의 합의 plan 도출 (G3, G4) |
| `/everything-claude-code:council` | 4-voice (PM/Designer/Eng Lead/CEO 가상) (G2, ad-hoc) |
| `/everything-claude-code:eval-harness` | Cherry-picking 방지 — 검증 결과 *기준 적합성* 평가 (Phase 2.5) |
| `/everything-claude-code:verification-loop` | Postmortem 검증 사이클 (Phase 4.13) |
| `/everything-claude-code:santa-method` | Adversarial dual-review (옵션, 중대 결정) |

---

## 게이트 실행 워크플로

```
1. harness-pilot: STATE.md 의 step 모두 status=done 확인 → 게이트 진입 알림
2. 사용자: 게이트별 ECC 다관점 호출 (예: G3)
   /agents architect       ← Notion 의 PRD page 입력
   /agents code-reviewer
   /agents planner
   /agents security-reviewer
   /everything-claude-code:multi-plan
3. 사용자: 각 결과를 Notion 별도 page 로 저장 (e.g., "G3 Review — architect")
4. 사용자: 외부 사인오프 (CEO/Eng/Design/법무) 받아 Approvals DB 에 기록
5. 사용자: harness-pilot 에 보고 ("G3 통과", 사인오프 인물 명시)
6. harness-pilot:
   - Approvals DB query 로 사인오프 확인
   - Notion page `G3 Review — *` 존재 확인 (시뮬레이션 X, 존재만 확인)
   - 자동 검증 P3-V1~V17 grep/DB query 실행
   - 모두 통과 시 STATE.md 의 G3 = passed (일자 + 사인오프 기록)
   - 1건이라도 fail → 어느 항목, 무엇 보강 필요 명시
```

---

## ID 체계

- **검증 포인트 ID**: `P<Phase>-V<번호>` — 본 문서 정의
- **게이트 ID**: `G1` ~ `G4` — 본 문서 §게이트 섹션
- **안티패턴 ID**: `AP-1` ~ `AP-9` — 본 문서 §안티패턴 섹션

---

*Last updated: 2026-05-10*
