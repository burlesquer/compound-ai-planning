# PLANNER — 핵심 원칙 18개 + step 시퀀스 + 공통 진입

> **컴포넌트:** Compound AI Systems 의 *Planner (P)*
> **역할:** 무엇을·왜·어떤 순서로 할지 결정. 각 step 시작 시 *작업 분해* + *호출 시퀀스* 안내.
> **참조:** 본 문서가 정의하는 step 시퀀스는 [TOOL.md](TOOL.md) 의 MCP 호출과 1:1 대응.

---

## 핵심 원칙 18개

웹/앱 기획 표준 (Marty Cagan SVPG, Yuhki Yamashita 4 PRD 원칙, PMI Stage-Gate, Teresa Torres OST, Avinash Kaushik 등) 에서 도출한 *판단 기준*.

### 디스커버리 / 듀얼트랙

| ID | 원칙 | 출처 |
|----|------|------|
| **P01** | Discovery 와 Delivery 는 *동시 트랙* — Discovery 가 1-2 스프린트 선행 | Marty Cagan, SVPG |
| **P02** | Discovery 캐퍼시티 = 전체의 ≥20% (인력 배정) | SVPG |
| **P03** | Discovery 이터레이션 목표 주 12-15회 (가설 → 검증 사이클) | Marty Cagan |
| **P04** | "Validated" 정의 = 정량 데이터 OR 5명+ 정성 신호 + 객관 기준 통과 | SVPG |
| **P05** | OST = 1 Outcome → N Opportunity → N Solution → N Experiment (트리 구조) | Teresa Torres |
| **P06** | 가설은 D/U/F/V 4 카테고리 모두 검증 (Desirability/Usability/Feasibility/Viability) | IDEO + SVPG |

### PRD / 의사결정

| ID | 원칙 | 출처 |
|----|------|------|
| **P07** | PRD 는 simple — 11항목 ≠ 11페이지. 각 항목 1단락 충분 | Yuhki Yamashita (Figma CPO) |
| **P08** | PRD 는 effective — 의사결정 가속이 목적, 문서 자체가 목적 아님 | Yamashita |
| **P09** | PRD 는 no template-trap — 11항목 강제하되 빈 항목은 "N/A + 사유" 명기 | Yamashita |
| **P10** | PRD 는 iterative — v0.1 → 리뷰 → v0.2. 살아있는 문서 (변경 로그 의무) | Yamashita |
| **P11** | 모든 중요 결정 = ADR 1개 (Context/Decision/Consequence) | ThoughtWorks ADR pattern |
| **P12** | CCB (Change Control Board) 는 격주 cycle — 변경 요청은 표준 절차로 | PMI |

### 측정 / 테스트

| ID | 원칙 | 출처 |
|----|------|------|
| **P13** | Measurement: KPI 정의 → Event Taxonomy → Owner 매핑 (Operator question first) | Avinash Kaushik |
| **P14** | Test Pyramid: Unit 70% / Integration 20% / E2E 10% | Mike Cohn |
| **P15** | E2E 는 P0 플로우만 100% 커버 (모든 플로우 커버 시 유지비 폭발) | 업계 표준 |

### 디자인 / 운영

| ID | 원칙 | 출처 |
|----|------|------|
| **P16** | 9가지 상태 모두 디자인: Default/Empty/Loading/Error/Success/Permission/Offline/Responsive(mobile-first)/Animation | NN/g |
| **P17** | 디자인 토큰은 W3C DTCG 1.0 표준 ($value/$type/$description) — 도구 종속 토큰 시스템 회피 | W3C |
| **P18** | Operational Readiness Review = G4 강제 — Runbook + On-call + DR + Postmortem 4종 미작성 시 출시 차단 | Google SRE Workbook |

---

## 매 step 공통 진입 (Compound AI 패턴)

매 step 시작 시 *반드시* 다음 흐름 수행. 누락 시 안티패턴 발생 (AP-3 / AP-6).

### Compound 진입 흐름 (P → R → G → T → E → M)

```
[메인 세션]
1. /everything-claude-code:resume-session          ← 세션 메모리 복원
2. [MEMORY.md] §step 입력 매트릭스 참조             ← 이전 step 산출물 식별 (AP-3)

[Planner Agent — 격리 sub-agent]                    P 컴포넌트
3. /agents everything-claude-code:planner
   prompt: "Step <X.Y> 작업 분해.
            본 PLANNER.md §<X.Y> step 시퀀스: <스킬 사슬>.
            본 step 산출물: GENERATOR.md §G.<X.Y> H2 템플릿.
            본 step 검증 포인트: EVALUATOR.md §P<X>-V<N>.
            반환: (a) 호출 순서 (b) 각 호출의 입력/출력 (c) 사용자 사인오프 시점."
   → 결과: step 분해 (격리 컨텍스트 → 메인으로 요약만 반환)

[Retriever Agent — 격리 sub-agent, 외부 정보 필요 시만]   R 컴포넌트
4. RETRIEVER.md §step Retrieval 호출 표 참조 → 필요 시 sub-agent spawn

[메인 세션]                                          G + T + M 컴포넌트
5. Generator: 사용자가 H2 템플릿에 본문 작성 (사람 + ECC 보조 스킬)
6. Tool: TOOL.md §step 별 MCP 호출 (Notion/Linear/Figma 영속화) (AP-5)
7. Memory: Notion DB row 생성 + STATE.md 갱신

[Evaluator Agent(s) — 격리 sub-agent, 병렬]          E 컴포넌트
8. EVALUATOR.md §게이트 다관점 리뷰 (해당 시)

[메인 세션]
9. /everything-claude-code:checkpoint                ← step 완료 marker
```

### Planner Agent 위임 표준 프롬프트

**역할:** 메인 세션의 *컨텍스트 부풀음 회피*. Planner thinking (작업 분해 / 의존성 분석 / 시퀀스 결정) 은 sub-agent 안에서 소진, 메인엔 결과 (시퀀스 + 마일스톤) 만.

**프롬프트 템플릿:**
```
Subagent: everything-claude-code:planner
Description: "Step <X.Y> <작업명> 분해"
Prompt:
  본 프로젝트는 엔터프라이즈 웹/앱 기획 (35 step, 4 phase, 4 gate).
  현재 step: <X.Y> <작업명>.

  [컨텍스트]
  - 본 step 의 ROADMAP 산출물: <ROADMAP.md §X.Y 의 산출물 컬럼>
  - 본 step 의 시퀀스 가이드: PLANNER.md §<X.Y> 의 스킬 사슬 = <복사>
  - 본 step 의 입력 메모리: MEMORY.md §step 입력 매트릭스 = <복사>
  - 본 step 의 출력 H2: GENERATOR.md §G.<X.Y> = <복사>
  - 본 step 의 검증 포인트: EVALUATOR.md §P<X>-V<N> = <복사>
  - 본 step 의 MCP 호출: TOOL.md §<X.Y> = <복사>

  [요청]
  1. 작업을 sub-task 5-8개로 분해
  2. 각 sub-task 의 입력/출력/도구 명시
  3. 사용자 사인오프 필요 시점 표시
  4. 예상 소요 시간 + 위험 요소

  [반환 형식 — 200줄 이내]
  ## Sub-tasks
  | # | 제목 | 입력 | 출력 | 도구 | 사인오프? |
  ## 위험 요소
  ## 다음 진입 step
```

### 왜 Planner 만 *agent*, 다른 컴포넌트는 *skill* 인가?

| 컴포넌트 | 격리 필요? | 이유 |
|---------|--------|------|
| **Planner** | ✅ 필수 | 작업 분해 thinking 은 비싸고 메인 컨텍스트 부풀림 — 격리 후 *결과 요약만* 반환이 효율 |
| **Retriever** | ✅ 필수 | 외부 자료 (firecrawl/exa) 결과는 거대 — 격리 안에서 1차 처리 후 *요약+출처만* 반환 |
| **Generator** | ❌ 의도적 비격리 | 사용자 본인이 작성. 메인 세션이어야 사용자가 직접 편집 가능 |
| **Tool** | ❌ 인프라 | MCP 호출 자체. 에이전트가 아닌 *수단* |
| **Evaluator** | ✅ 필수 | 다관점 리뷰는 본질적으로 *다중 에이전트 병렬* — `multi-plan` / `council` 사용 |
| **Memory** | ❌ 인프라 | Notion DB / Linear / Figma. 에이전트가 아닌 *저장소* |

---

## Phase 1 — step 시퀀스 (호출 의도 포함)

### 1.1 BRD
```
plan → product-lens → deep-research → investor-materials
```
- `product-lens` — Why/ROI 가설을 *제품 관점* 에서 검증
- `deep-research` — Why now 외부 출처 (1차 통계/리포트 우선)
- `investor-materials` — 1page 압축 구조 (CEO/투자자 readable 형식)

### 1.2 MRD
```
plan → deep-research → market-research → research-ops → exa-search
```
- `deep-research` + `exa-search` — 1차 출처 *최소 5건* 수집 (광역 + 정밀)
- `market-research` — 경쟁 매트릭스 + 차별화
- `research-ops` — 리서치 노트 → MRD 8섹션 구조화

### 1.3 RACI
```
plan → knowledge-ops → council
```
- `knowledge-ops` — 조직도 → 이해관계자 맵 → RACI 매트릭스
- `council` — 4-voice (PM/Designer/Eng Lead/CEO 가상) RACI 누락 검토

### 1.4 Risk + 법무
```
plan → architecture-decision-records → security-review
```
- `architecture-decision-records` — 각 Risk = mini-ADR 형식 (Context/Decision/Consequence + Mitigation/Owner/Review-by)
- `security-review` — 보안/규제 리스크 사전 식별 (개인정보, K-PIPA, 도메인 특수 규제)
- `/agents security-reviewer` — 보안 다관점 (사용자 직접 호출)

### 1.5 예산
```
plan → architecture-decision-records (컨틴전시 ADR)
```
- `plan` — 12개월 예산 + 분기별 burn rate 분해
- `architecture-decision-records` — 컨틴전시 비율(15% 등) 결정 근거 ADR

### 1.6 듀얼트랙
```
plan → council → multi-plan
```
- `council` — 4-voice 관점에서 듀얼트랙 운영 규약 검토
- `multi-plan` — Marty Cagan 5원칙 다중 모델 합의 plan

### 1.7 가설 보드
```
plan → blueprint → product-lens
```
- `blueprint` — BRD/MRD/Assumptions → 가설 5-10개 추출 + D/U/F/V 분류
- `product-lens` — 각 가설의 D/V (Desirability/Viability) 검증 우선순위

---

## Phase 2 — step 시퀀스

### 2.1 인터뷰 + 윤리
```
plan → research-ops → brand-voice → /agents conversation-analyzer
```
- `research-ops` — 인터뷰 가이드 + 노트 친화도 분석/태깅 코딩
- `brand-voice` — 인터뷰 가이드의 *질문 톤* 일관성 (leading question 회피)
- `/agents conversation-analyzer` — 트랜스크립트 → 인사이트 추출

### 2.2 정량 + 실험
```
plan → dashboard-builder → ai-regression-testing → benchmark
```
- `dashboard-builder` — 분석 도구 대시보드 *질문 정의* (operator question first)
- `ai-regression-testing` — A/B 실험 거버넌스 (MDE / SRM / 결정 기준)
- `benchmark` — 성능 베이스라인 (이탈 funnel 의 latency 영향)

### 2.3 페르소나 + As-is
```
plan → knowledge-ops → product-capability
```
- `knowledge-ops` — 페르소나 마스터 DB 구조화
- `product-capability` — JTBD → As-is 여정 매핑

### 2.4 OST
```
plan → blueprint → product-lens → council
```
- `blueprint` — Outcome → Opportunity → Solution 분해 plan
- `product-lens` — 각 Opportunity 의 D 검증 우선순위
- `council` — 4-voice OST 누락 검토

### 2.5 Assumption Testing
```
plan → ai-regression-testing → eval-harness → product-lens
```
- `ai-regression-testing` — D/U/F/V 가설 검증 실험 설계
- `eval-harness` — 검증 결과 *기준 적합성* 평가 (cherry-picking 방지)
- `product-lens` — 결과 → 결정 변환

---

## Phase 3 — step 시퀀스

### 3.1 PRD §1 Problem
```
plan → prp-prd → product-lens
```

### 3.2 PRD §2 Solution + 11항목
```
plan → product-capability → prp-plan
```

### 3.3 SLO/SLA/OLA
```
plan → benchmark → dashboard-builder
```

### 3.4 다관점 리뷰
```
plan → council → multi-plan
```
**사용자가 직접 호출** (PLANNER 시뮬레이션 X):
```
/agents architect          ← 시스템 설계·기술 실현
/agents code-reviewer      ← 비기능·SLO·DPIA 정합
/agents planner            ← Product 관점·우선순위
/everything-claude-code:multi-plan  ← 3관점 합의 plan 도출
/everything-claude-code:council     ← 모호한 결정 4-voice
```
각 결과는 Notion 의 별도 page (예: `3.4 Review — architect`) 로 보관 → PRD 페이지에서 백링크.

### 3.5 ADR + CCB
```
plan → architecture-decision-records → knowledge-ops
```

### 3.6 백로그 + RTM
```
plan → product-capability → project-flow-ops
```

### 3.7 DPIA
```
plan → security-review
```
+ `/agents security-reviewer` 다관점 리뷰

### 3.8 Measurement Plan
```
plan → dashboard-builder → prp-prd → benchmark
```
- `dashboard-builder` — 분석 도구 대시보드 설계 (KPI → Event 시각화)
- `prp-prd` — KPI ↔ Event ↔ Owner 매핑 표 구조화
- `benchmark` — 성능 KPI (P95 latency 등) 측정 정의

### 3.9 Test Strategy
```
plan → tdd-workflow → e2e-testing → security-review → benchmark → ai-regression-testing
```
- `tdd-workflow` — Unit 70% 비율 강제 패턴
- `e2e-testing` — Playwright E2E 전략, P0 100% 커버
- `security-review` — 보안 테스트 도구 선택 (OWASP ZAP / Snyk / Semgrep)
- `benchmark` — 성능 테스트 (k6 / Lighthouse CI)
- `ai-regression-testing` — AI 기능 회귀 (해당 시)

---

## Phase 4 — step 시퀀스

### 4.1 IA + i18n
```
plan → knowledge-ops → seo
```
`seo` 가 IA 의 SEO 영향 *사전 검토* 에 적합 (SEO 전략 본문은 4.3)

### 4.2 컨텐츠 모델 + Voice & Tone
```
plan → brand-voice → article-writing
```
- `brand-voice` — Voice & Tone 4축 + 컨텍스트별 톤 매트릭스
- `article-writing` — 마이크로카피 라이브러리 *짧은 카피* 작성에 활용
- (참고: `content-engine` 은 *플랫폼 컨텐츠 시스템* — X/LinkedIn/TikTok 용 — 본 step 부적절)

### 4.3 SEO 전략
```
plan → seo
```

### 4.4 Wireframe
```
plan → /figma:figma-use → /figma:figma-generate-design
```

### 4.5 To-be 여정
```
plan → product-capability
```

### 4.6 프로토타입
```
plan → /figma:figma-use → /figma:figma-generate-design
```

### 4.7 스토리보드 + 9 상태 + 에러
```
plan → design-system → /figma:figma-use
```
`design-system` 으로 9 상태 컴포넌트 표준 정의 + Figma 시각화

### 4.8 디자인 토큰 (DTCG 1.0)
```
plan → design-system → /figma:figma-use → /figma:figma-create-design-system-rules
```
+ (`liquid-glass-design` 모바일 한정)
- `figma-create-design-system-rules` 가 DTCG 1.0 토큰 룰 자동 생성에 핵심
- `liquid-glass-design` 은 *모바일 앱일 때만* (웹은 미사용)

### 4.9 컴포넌트 + Storybook
```
plan → design-system → /figma:figma-use → /figma:figma-generate-library
```

### 4.10 접근성 (WCAG + 법적)
```
plan → accessibility
```
+ `/agents a11y-architect` 다관점 리뷰

### 4.11 핸드오프 + API + ERD + 버저닝
```
plan → api-design → database-migrations → hexagonal-architecture
     → /figma:figma-use → /figma:figma-code-connect → /figma:figma-implement-design
```
- `api-design` — OpenAPI 3.x 스펙 작성 패턴
- `database-migrations` — ERD + 마이그레이션 전략
- `hexagonal-architecture` — Ports & Adapters 정렬 (백엔드 정렬)
- `figma-code-connect` — Figma ↔ 코드 매핑
- `figma-implement-design` — 디자인 → 코드 변환 패턴 (참고용)

### 4.12 성능 + Performance Budget
```
plan → benchmark → seo
```

### 4.13 Operational Readiness
```
plan → canary-watch → verification-loop → continuous-agent-loop
```
- `canary-watch` — 배포 후 회귀 모니터링 패턴 (Runbook 의사결정 트리에 통합)
- `verification-loop` — Postmortem 검증 사이클 패턴
- `continuous-agent-loop` — On-call 자동화 패턴 (옵션)

### 4.14 사용성 테스트
```
plan → browser-qa → ui-demo → click-path-audit
```
- `browser-qa` — 자동화 시각/UI 검증
- `ui-demo` — 데모 영상 녹화 (Playwright)
- `click-path-audit` — 모든 버튼/터치포인트 상태 변화 추적

---

## 항상 쓰는 공통 ECC 스킬

매 step 시작·종료 시 반복. step 시퀀스에서 *step 특화 스킬* 만 명시했으므로 본 절의 공통 스킬은 *암묵적 전제*.

| 스킬 | 시점 |
|------|-----|
| `/everything-claude-code:plan` | 매 step 시작 — 시퀀스의 첫 호출 (작업 분해, AP-6 회피) |
| `/everything-claude-code:save-session` / `resume-session` | 매일 시작/종료 |
| `/everything-claude-code:checkpoint` | 중요 결정 직후 (사인오프, 게이트 통과) |
| `/everything-claude-code:context-budget` | 컨텍스트 무거울 때 |
| `/everything-claude-code:strategic-compact` | step 종료 시점 |
| `/everything-claude-code:multi-plan` | 중요 결정 (다중 모델 협업) |
| `/everything-claude-code:council` | 모호한 결정 (4-voice) |

---

## 매핑 5원칙 (ECC 스킬 선택 시)

본 PLANNER 의 step 시퀀스는 ECC 2.0.0-rc.1 의 182 스킬 description 과 대조해 검토됨. 향후 step 시퀀스 수정 시 다음 5원칙 준수:

1. **기획 단계에 구현 단계 도구 매핑 X** — `clickhouse-io`, `postgres-patterns`, `deployment-patterns`, language-specific testing 은 모두 Phase 4.11 또는 구현 단계로
2. **유사 이름 misuse 회피** — `agentic-engineering` 은 "agentic" 이라서 사람 운영 합의에 매핑되면 안 됨. `lead-intelligence` 가 "리드" 라서 인터뷰 리크루팅에 매핑되면 안 됨. `content-engine` 이 "컨텐츠" 라서 마이크로카피에 매핑되면 안 됨
3. **Claude Code 도메인 ↔ 사람 도메인 분리** — `eval-harness` 는 *Claude Code 세션 평가* 인데 사람 의사결정 평가에 매핑되면 안 됨 (단, Phase 2.5 Assumption Testing 의 cherry-picking 방지에는 적합)
4. **다관점 리뷰는 항상 사용자 직접 호출** — `/agents X` 형식, PLANNER 시뮬레이션 X. 결과는 Notion 별도 page 로 보관
5. **공통 스킬은 step 시퀀스에서 제외** — `plan`, `save-session`, `checkpoint` 등은 §공통 ECC 에 별도. step 시퀀스는 *step 특화 스킬* 만

---

## ID 체계

- **핵심 원칙 ID**: `P01` ~ `P18` — 본 문서 §핵심 원칙 섹션
- **Step 시퀀스**: ROADMAP 의 step ID (`1.1` ~ `4.14`) 와 1:1 매핑

---

*Last updated: 2026-05-10*
