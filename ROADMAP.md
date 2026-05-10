# 엔터프라이즈 웹/앱 기획 로드맵
*4 Phase · 35 Step · Discovery → Design 인덱스*
*기준: 2026-05-08 Critical 검증 통과 (architect + planner + code-reviewer 3관점) / 2026-05-10 표준 보강 + 6-component 분리*

> 본 문서는 *Phase + Step 인덱스* 입니다. **무엇을 / 왜 / 어떤 도구로 / 어떻게 검증** 같은 상세는 6-component 동반 문서 참조.

---

## 6-component 동반 문서

각 step 의 실행 매뉴얼은 Compound AI Systems 의 6 컴포넌트로 분리.

| 컴포넌트 | 파일 | 다루는 것 | 에이전트 격리 |
|---------|------|---------|------------|
| **Planner** | [PLANNER.md](PLANNER.md) | 무엇을·왜·어떤 순서 + 핵심 원칙 18개 | ✅ `/agents everything-claude-code:planner` |
| **Retriever** | [RETRIEVER.md](RETRIEVER.md) | 외부 정보 가져오기 + 1차 출처 표준 | ✅ `/agents general-purpose` (웹·시장 리서치) + `everything-claude-code:docs-lookup` (라이브러리 docs) + `everything-claude-code:conversation-analyzer` (인터뷰) |
| **Generator** | [GENERATOR.md](GENERATOR.md) | 산출물 H2 템플릿 + 사람 역할 매핑 | ❌ 사람 (의도적) — ECC 스킬은 메인 세션 보조 |
| **Tool** | [TOOL.md](TOOL.md) | MCP + Figma 스킬 호출 (Notion/Linear/Figma) | ❌ 인프라 (의도적) — MCP 직접 호출 |
| **Evaluator** | [EVALUATOR.md](EVALUATOR.md) | 검증 포인트 75개 + 게이트 G1~G4 + 안티패턴 | ✅ `/agents everything-claude-code:{architect,code-reviewer,security-reviewer,a11y-architect,planner}` (다관점 병렬) |
| **Memory** | [MEMORY.md](MEMORY.md) | Notion DB 스키마 + 사전 셋업 + 세션 관리 | ❌ 인프라 (의도적) — Notion DB query |

**에이전트 격리 정책 (B 부분 적용):**
- ✅ **격리** = sub-agent spawn → 격리 컨텍스트에서 thinking → 결과만 메인으로 반환 (메인 컨텍스트 절약 + 병렬화 가능)
- ❌ **비-격리** = Generator 는 *사람 책임* / Tool·Memory 는 *인프라 레이어*. 이 셋은 격리 의도적 회피.
- 진짜 Compound AI 의 P/R/E 3개만 sub-agent 화. G/T/M 은 의도적 단일 세션 유지.

본 ROADMAP 은 *전략 인덱스* (도구 중립, 도메인 중립). 6 컴포넌트 파일은 *본 프로젝트 도구 종속* (ECC + Notion + Linear + Figma). 다른 도메인/도구 스택 재사용 시 ROADMAP 그대로, 컴포넌트 파일은 갈아끼움.

---

## Phase 1. 전략 정렬 & 디스커버리 (7 step)

> **목적**: BRD/MRD 수준에서 비즈니스/시장/리스크/예산/운영규칙 합의

| Step | 작업 | 산출물 |
|------|------|--------|
| **1.1** | 비즈니스 케이스 (BRD) | BRD 1page (비즈니스 요구) |
| **1.2** | 시장 리서치 (MRD) | MRD + 인용 포함 리포트 |
| **1.3** | 이해관계자 매핑 + RACI | 이해관계자 맵 + RACI 표 |
| **1.4** | Risk + 가정·제약 + 외부 의존성 + 법무 1차 검토 | Risk Register / Assumptions Log / Dependencies Map / 법무 1차 검토 |
| **1.5** | 예산 + 캐퍼시티 플래닝 | 예산표 + 캐퍼시티 플랜 |
| **1.6** | 듀얼트랙 운영 규칙 정의 | 듀얼트랙 운영 규약 1page |
| **1.7** | 디스커버리 킥오프 + 가설 보드 | 가설 보드 (5-10개, D/U/F/V) |

**→ G1** Phase 1 → 2 ([게이트 기준은 EVALUATOR.md §G1](EVALUATOR.md))

---

## Phase 2. 사용자 리서치 & 문제 정의 (5 step)

> **목적**: 증거 기반 페르소나/페인포인트, OST 1차 완성

| Step | 작업 | 산출물 |
|------|------|--------|
| **2.1** | 정성 리서치 (인터뷰) + 윤리/리크루팅 스펙 | 인터뷰 가이드 + 노트 + 인사이트 DB + 동의서 + 리크루팅 스펙 |
| **2.2** | 정량 리서치 + 분석 인프라 + 실험 거버넌스 | 분석 대시보드 + A/B 셋업 + 실험 거버넌스 규약 |
| **2.3** | 페르소나 + As-is 사용자 여정 맵 | 페르소나 카드 + As-is 여정 맵 |
| **2.4** | Opportunity Solution Tree (OST) | OST 다이어그램 + Opportunity 백로그 |
| **2.5** | Assumption Testing | 검증 결과 + 결정 로그 |

**→ G2** Phase 2 → 3 ([게이트 기준은 EVALUATOR.md §G2](EVALUATOR.md))

---

## Phase 3. PRD 작성 & 솔루션 정렬 (9 step)

> **목적**: 3섹션 PRD + 11개 구성요소 + SLO + 데이터 거버넌스 + Measurement Plan + Test Strategy 완성

| Step | 작업 | 산출물 |
|------|------|--------|
| **3.1** | PRD §1 Problem Alignment | PRD §1 |
| **3.2** | PRD §2 Solution Alignment + 11개 구성요소 | PRD §2 (11항목 모두 채움) |
| **3.3** | PRD §3 Launch Readiness + SLA/SLO/OLA | PRD §3 + SLO 정의서 |
| **3.4** | 다관점 리뷰 (Architect/Code-reviewer/Designer) | 리뷰 코멘트 + 갭 보강 |
| **3.5** | 살아있는 PRD + ADR + CCB | 결정 로그 DB + ADR 모음 + CCB 운영 규약 |
| **3.6** | PRD → 백로그 + 요구사항 추적 매트릭스 (RTM) | 초기 백로그 + RTM 매트릭스 |
| **3.7** | 데이터 거버넌스 + DPIA | DPIA 문서 + 데이터 거버넌스 규약 |
| **3.8** | Measurement Plan + Event Taxonomy | Measurement Plan + Event Taxonomy DB + KPI ↔ Event 매핑 |
| **3.9** | Test Strategy | Test Strategy + 테스트 인프라 설계서 + E2E 케이스 목록 |

**→ G3** Phase 3 → 4 ([게이트 기준은 EVALUATOR.md §G3](EVALUATOR.md))

---

## Phase 4. UX/IA & 디자인 시스템 (14 step)

> **목적**: IA + 컨텐츠 모델 + SEO + i18n + 9가지 상태 + 토큰(W3C DTCG 1.0) + 법적 접근성 + Operational Readiness 완성

| Step | 작업 | 산출물 |
|------|------|--------|
| **4.1** | 정보구조(IA) + Sitemap + i18n 구조 | Sitemap + IA 문서 + i18n 스펙 |
| **4.2** | 컨텐츠 모델 + Voice & Tone + 마이크로카피 | 컨텐츠 모델 ERD + Voice & Tone 가이드 + 마이크로카피 라이브러리 |
| **4.3** | SEO 전략 + 구조화 데이터 + hreflang | SEO 전략서 + JSON-LD 스펙 + hreflang 매트릭스 |
| **4.4** | User Flow + 와이어프레임 | 와이어프레임 셋 |
| **4.5** | To-be 사용자 여정 맵 | To-be 여정 맵 |
| **4.6** | 인터랙티브 프로토타입 | 인터랙티브 프로토타입 |
| **4.7** | 스토리보드 + 9가지 상태 + 에러 분류 매트릭스 | 스토리보드 + 9 상태 + 에러 분류 + 복구 경로 |
| **4.8** | 디자인 토큰 (W3C DTCG 1.0) + RTL | 디자인 토큰 v1 (DTCG 1.0 JSON) |
| **4.9** | 컴포넌트 라이브러리 + Storybook | 컴포넌트 라이브러리 v1 |
| **4.10** | 접근성 (WCAG 2.2 AA+) + 법적 컴플라이언스 | WCAG 감사 리포트 + 법무 사인오프 |
| **4.11** | 디자인-개발 핸드오프 + 백엔드 정렬 + 버저닝 | 핸드오프 + OpenAPI v1 + ERD + 권한 매트릭스 + semver 정책 |
| **4.12** | 성능 기준선 + Performance Budget | 성능 기준선 + Performance Budget per page type + CI 게이트 |
| **4.13** | Operational Readiness Review | Runbook + On-call rotation + Escalation Matrix + DR 계획서 + Postmortem 템플릿 |
| **4.14** | 사용성 테스트 (5-8명) | 사용성 테스트 리포트 |

**→ G4** Phase 4 → 구현 ([게이트 기준은 EVALUATOR.md §G4](EVALUATOR.md))

---

## ID 체계 (다른 문서가 참조하는 키)

- **Step ID**: `<Phase>.<Step>` (예: `1.1`, `4.13`) — 35개
- **게이트 ID**: `G1` ~ `G4`
- **검증 포인트 ID**: `P<Phase>-V<번호>` (예: `P1-V1` ~ `P4-V34`) — 75개. 정의는 [EVALUATOR.md](EVALUATOR.md)
- **산출물 템플릿 ID**: `G.<Phase>.<Step>` (예: `G.1.1`) — 35개. 정의는 [GENERATOR.md](GENERATOR.md)
- **DB 스키마**: Risks / Assumptions / Dependencies / Stakeholders / Hypotheses / Decisions / Approvals + Phase 별 추가. 정의는 [MEMORY.md](MEMORY.md)
- **MCP 통합 패턴**: Pattern A ~ E. 정의는 [TOOL.md](TOOL.md)
- **핵심 원칙**: 18개. 정의는 [PLANNER.md](PLANNER.md)
- **안티패턴**: 9개. 정의는 [EVALUATOR.md](EVALUATOR.md)

---

## 본 문서 사용법

1. **새 도메인 프로젝트 시작**: 본 ROADMAP 그대로 복사 + 6 컴포넌트 파일은 *해당 프로젝트의 도구 스택* 에 맞게 새로 작성
2. **현 프로젝트 진행**: ROADMAP 으로 *어디까지 왔는지* 확인 → 6 컴포넌트 파일에서 *현재 step 의 상세* 참조
3. **게이트 통과 검증**: ROADMAP 으로 step 완료 확인 → [EVALUATOR.md](EVALUATOR.md) 의 검증 포인트 + 게이트 기준 적용
