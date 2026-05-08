# GENERATOR — 산출물 H2 템플릿 + 사람 역할 매핑

> **컴포넌트:** Compound AI Systems 의 *Generator (G)*
> **핵심 원리:** 산출물 본문은 ***사람 중심***. ECC 스킬은 *G 보조* 역할 (관점 프레이밍, 구조 검토, 표준 적용). 기획 단계에서 *완전 자동 G* 를 시도하면 PRD 가 부정확해짐.

---

## Generator 의 사람-LLM 역할 분담

| 단계 | 사람 (주) | ECC 스킬 (보조) |
|------|----------|--------------|
| **1. 구조 결정** | "이 산출물에 H2 어떤 게 필요?" | (본 문서의 템플릿 제공) |
| **2. 본문 초안** | "내 도메인 지식 + 합의" | `prp-prd` / `product-capability` 등 (구조 적용 보조) |
| **3. 관점 검토** | "이 관점에서 빠진 게 있나?" | `product-lens` / `brand-voice` / `accessibility` (관점 프레이밍) |
| **4. 표준 적용** | "Yamashita 4원칙 만족?" | `prp-prd` (Yamashita 패턴 적용) |
| **5. 사인오프** | CEO/재무/법무 등 외부 인물 | (해당 없음 — Tier 4 검증) |

---

## 사람 역할 매핑 (산출물 → 작성자)

| 산출물 카테고리 | 1차 작성자 | 협업 |
|--------------|----------|------|
| **BRD / 1page** | CEO 또는 PM Lead | 재무 (ROI 가설), CTO (Feasibility) |
| **MRD** | PM Lead 또는 Strategy | 외부 Researcher (옵션) |
| **RACI / 듀얼트랙 규약** | PM Lead | HR (조직도), 부서 리드 |
| **Risk + 법무 1차** | PM Lead + 법무 (협업) | Eng Lead (Tech Risk), CFO (Finance Risk) |
| **예산 + 캐퍼시티** | CFO 또는 재무 리드 | PM Lead, HR |
| **인터뷰 가이드 / 노트** | UX Researcher 또는 PM | Designer (관찰 동행) |
| **페르소나 / As-is 여정** | UX Researcher | Designer |
| **OST** | PM Lead | UX Researcher, Designer |
| **PRD §1/§2/§3** | PM Lead (PM 단독 작성 X, 다관점 협업 O) | Designer (Persona/JTBD), Eng (Functional/Non-functional) |
| **DPIA + 데이터 거버넌스** | 법무 + Eng Lead | Security 담당 |
| **Measurement Plan** | PM + Data 분석 담당 | Eng (Event 정의) |
| **Test Strategy** | QA Lead 또는 Eng Lead | Security (보안 테스트), Designer (UX 테스트) |
| **IA + i18n 스펙** | UX Designer | UX Researcher |
| **컨텐츠 모델 + Voice & Tone + 마이크로카피** | Content Designer 또는 UX Writer | Brand 담당 |
| **SEO 전략** | Marketing 또는 SEO 담당 | UX Designer |
| **Wireframe / Prototype / 스토리보드 / 9 상태** | Designer | UX Researcher |
| **디자인 토큰 (DTCG)** | Design System Lead 또는 Designer | Eng (구현 정합) |
| **컴포넌트 + Storybook** | Designer + Eng (협업) | (1:1 페어) |
| **접근성 감사** | Accessibility 전문가 또는 a11y-architect | Designer + 법무 (사인오프) |
| **OpenAPI + ERD + 권한 매트릭스 + semver 정책** | Eng Lead 또는 Architect | Security + DBA |
| **성능 + Performance Budget** | Eng Lead + SRE | Designer (이미지 최적화) |
| **Runbook + On-call + DR + Postmortem 템플릿** | SRE Lead | Eng Lead, Support |
| **사용성 테스트 리포트** | UX Researcher | Designer + PM |

---

## 산출물 H2 템플릿 (도구+도메인 무관 보편 구조)

각 산출물 ID = `G.<Phase>.<Step>`. ROADMAP 의 step ID 와 1:1.

### G.1.1 BRD (1page)
```
## 0. 메타 (작성자/일자/버전/리뷰어/상태)
## 1. Why now
## 2. OKR 정렬
## 3. ROI 가설 (투자/가정/Year1·3 목표/BEP)
## 4. 비즈니스 비범위 (Out of Scope)
## 5. 핵심 리스크 Top 3 (1.4 에서 상세화)
## 6. 의사결정 요청 (Ask)
## 7. 변경 로그
```

### G.1.2 MRD
```
## 0. 메타
## 1. Executive Summary (3-5줄)
## 2. TAM / SAM / SOM
## 3. 경쟁 매트릭스 (≥5개 비교)
## 4. 트렌드 시그널 (매크로/마이크로/인접)
## 5. 차별화 가설 (3개)
## 6. 인용 출처 (Citations) — 1차 출처 ≥3건
## 7. 가정 / 한계
## 8. 변경 로그
```

### G.1.3 RACI
```
## 0. 메타
## 1. 이해관계자 맵 (Power × Interest 4분면)
## 2. RACI 표 (전체 Phase 1-4)
## 3. 결재선
## 4. 의사결정 권한 매트릭스
## 5. 커뮤니케이션 케이던스
## 6. 변경 로그
```

### G.1.4 법무 1차 검토
```
## 0. 메타
## 1. 계약 관련 1차 식별
## 2. 규제 관련 1차 식별
## 3. 인허가 1차 식별
## 4. 약관 1차 식별
## 5. Phase 3 DPIA 시점에 상세화할 항목
## 6. 즉시 조치 권고 Top 3
## 7. 법무 사인오프
```

### G.1.5 예산 + 캐퍼시티
```
## 0. 메타
## 1. 12개월 예산 요약 (분기별 burn rate)
## 2. 캐퍼시티 플랜 (인력 × Phase)
## 3. 자원 의존성
## 4. 컨틴전시 리저브 (10-20%)
## 5. 비범위 (예산 측면)
## 6. 시나리오 (Base/Bull/Bear)
## 7. 변경 로그
```

### G.1.6 듀얼트랙 운영 규약
```
## 0. 메타
## 1. 듀얼트랙 정의
## 2. 캐퍼시티 할당
## 3. Discovery → Delivery 선행 (1-2 스프린트)
## 4. "Validated" 정의
## 5. 매주 Sync (어젠다 30분)
## 6. Discovery 이터레이션 목표 (주 12-15회)
## 7. 트랙 간 룰 (Anti-pattern 방지)
## 8. 사인오프 (PM/Designer/Eng Lead 3자)
## 9. 변경 로그
```

### G.1.7 가설 보드
```
## 0. 메타
## 1. 디스커버리 킥오프 결정 사항
## 2. 가설 5-10개 (D/U/F/V 분류, 각 카테고리 ≥1)
## 3. 검증 우선순위 Top 3 (ICE 기준)
## 4. 디스커버리 백로그 (Linear 임베드)
## 5. Phase 2 시작 조건
## 6. 변경 로그
```

---

### G.2.1 인터뷰 가이드
```
## 0. 메타
## 1. 인터뷰 목표
## 2. 타겟 페르소나 / JTBD 가설
## 3. 질문 트리 (Open-ended ≥80%)
## 4. 프로빙 가이드
## 5. 윤리 / 동의서 절차
## 6. 보관·익명화·폐기 일정
```

### G.2.1b 리크루팅 스펙
```
## 1. 타겟 세그먼트
## 2. 제외 기준
## 3. 유인책
## 4. 일정
```

### G.2.2 분석 대시보드 + 실험 거버넌스
```
## 0. 메타
## 1. Operator Question (질문 정의)
## 2. KPI Top 5
## 3. 측정 정의 / 데이터 소스
## 4. A/B 셋업 (MDE / SRM / sample size / 결정 기준)
## 5. 실험 거버넌스 (pre-registration / 결과 공개)
## 6. 카탈로그
```

### G.2.3 페르소나 카드 + As-is 여정
```
## 0. 메타
## 1. 페르소나 ID + 기본 정보
## 2. JTBD
## 3. Pain
## 4. Goal
## 5. Quote (실제 인터뷰 인용 ≥1)
## 6. As-is 여정 (단계 / 행동 / 감정 / 페인 / 기회)
```

### G.2.4 OST
```
## 0. 메타
## 1. Outcome (1개)
## 2. Opportunity (≥3, D/U/F/V 카테고리)
## 3. Solution (Opportunity 마다 ≥2)
## 4. Experiment (Solution 마다 ≥1)
## 5. Linear 백로그 매핑
```

### G.2.5 Assumption Testing 결과 + 결정 로그
```
## 0. 메타
## 1. 검증한 가설 (Top 5)
## 2. 검증 방법 / 결과
## 3. 결정 (Validated / Invalidated / Pivoted)
## 4. Decisions DB row 매핑
```

---

### G.3.1 / G.3.2 / G.3.3 PRD (3섹션 + 11항목)

**§1 Problem Alignment** (3.1)
```
## §1 Problem Alignment
### 1.1 Problem Statement
### 1.2 Personas + JTBD (2.3 백링크)
### 1.3 Why now (BRD §1 백링크)
### 1.4 Success Metric (Top KPI)
### 1.5 Out of Scope (Problem 측면)
```

**§2 Solution Alignment + 11항목** (3.2)
```
## §2 Solution Alignment
### 2.1 Goal
### 2.2 Non-goal
### 2.3 Persona
### 2.4 JTBD
### 2.5 Key Flow (Figma 임베드)
### 2.6 Functional Requirements
### 2.7 Non-functional Requirements
### 2.8 Risk
### 2.9 Dependency
### 2.10 Open Question
### 2.11 Out of Scope (Solution 측면)
```

**§3 Launch Readiness** (3.3)
```
## §3 Launch Readiness
### 3.1 SLO (latency P95/P99, error rate, availability)
### 3.2 SLA (외부 약속)
### 3.3 OLA (내부 약속)
### 3.4 측정 방법
### 3.5 위반 액션
### 3.6 마일스톤 (Dogfood/Beta/GA)
```

### G.3.4 다관점 리뷰 코멘트 (3개 page)
```
## 0. 메타 (리뷰어 / 일자 / 관점)
## 1. 발견된 갭 (Top 5)
## 2. 권고 사항
## 3. 보강 commit (PRD 변경 로그 추가)
```

### G.3.5 ADR (개별 결정마다 1 page)
```
## Context
## Decision
## Consequence (Positive / Negative / Neutral)
## Alternatives Considered
## Owner / Date / Reviewers
```

### G.3.5b CCB 운영 규약
```
## 0. 메타
## 1. CCB 구성원
## 2. 격주 cycle 일정
## 3. 변경 요청 절차
## 4. 승인 권한 매트릭스
## 5. ADR 연계 룰
```

### G.3.6 RTM (요구사항 추적 매트릭스)
```
## 0. 메타
## 1. RTM 표
| RTM ID | 요구사항 (PRD §2.X) | 설계 (Figma url) | 테스트 케이스 ID | 게이트 (G3/G4) |
|--------|------------------|----------------|--------------|--------------|
```

### G.3.7 DPIA + 데이터 거버넌스
```
## 0. 메타
## 1. 정보 흐름 (수집 → 처리 → 저장 → 폐기)
## 2. 위험 평가 (개인정보 카테고리별)
## 3. 완화 조치
## 4. 데이터 오너 매트릭스
## 5. 거버넌스 규약 (액세스 권한 / 감사 로그 / 사고 대응)
## 6. 법무 사인오프
```

### G.3.8 Measurement Plan + Event Taxonomy
```
## 0. 메타
## 1. KPI Top 5
## 2. KPI ↔ Event 매핑 표
## 3. Event Taxonomy (≥20 event)
## 4. Funnel / Cohort / Retention 정의
## 5. 데이터 오너 매트릭스
```

### G.3.9 Test Strategy
```
## 0. 메타
## 1. Test Pyramid (Unit 70% / Integration 20% / E2E 10%)
## 2. 도구 선택 (per layer)
## 3. P0 플로우 E2E 케이스 목록
## 4. 비기능 테스트 (보안 OWASP / 성능 k6·Lighthouse / 접근성 axe)
## 5. 테스트 인프라 설계 (CI 통합)
## 6. 커버리지 목표
```

---

### G.4.1 IA + Sitemap + i18n 스펙
```
## 1. Sitemap (모든 페이지 타입 / depth ≤4)
## 2. IA 다이어그램 (Figma 임베드)
## 3. Breadcrumb 정합 룰
## 4. i18n 매트릭스 (locale × 페이지)
## 5. CLDR plural rules / Fallback chain / TMS workflow
```

### G.4.2 컨텐츠 모델 + Voice & Tone + 마이크로카피
```
## 1. ERD (엔티티 ≥5)
## 2. Voice & Tone 4축 (Formal-Casual / Serious-Funny / Reverent-Irreverent / Matter-of-fact-Enthusiastic)
## 3. 컨텍스트별 톤 매트릭스
## 4. 마이크로카피 라이브러리 (50+, 컨텍스트 + 변형 성공/에러/로딩)
## 5. 컨텐츠 거버넌스 (워크플로 / 리뷰 / 다국어 동기화)
```

### G.4.3 SEO 전략 + hreflang
```
## 1. 키워드 매핑 (페이지 ↔ 키워드)
## 2. 메타 (title/description) 길이 정책
## 3. Schema.org JSON-LD 패턴
## 4. sitemap.xml / robots.txt
## 5. hreflang 매트릭스 + x-default
```

### G.4.4 / G.4.6 Wireframe / Prototype
```
Figma 파일. H2 구조보다 *페이지 타입별 셋* 으로 관리.
- 각 와이어프레임 = 9 상태 중 Default/Loading/Error 최소 3 상태
- Prototype = P0 플로우 ≥3 인터랙티브
```

### G.4.5 To-be 여정
```
## 1. As-is 여정과 1:1 비교 표 (단계 수 동일)
## 2. 개선 포인트 강조
## 3. JTBD 충족 매핑
```

### G.4.7 스토리보드 + 9 상태 + 에러 분류
```
## 1. 스토리보드 (Key Flow 별)
## 2. 9 상태 정의 (Default/Empty/Loading/Error/Success/Permission/Offline/Responsive/Animation)
## 3. 에러 분류 매트릭스 (Recoverable/Unrecoverable × User/System)
## 4. 복구 경로 (모든 Error 마다 액션 1+)
```

### G.4.8 디자인 토큰 (DTCG 1.0)
```
JSON 파일 (W3C DTCG 1.0 스펙). $value/$type/$description.
카테고리: Color / Typography / Spacing / Radius / Shadow / Motion (6종).
RTL 토큰 (logical properties: inline-start/end).
```

### G.4.9 컴포넌트 라이브러리
```
Figma + Storybook.
- 컴포넌트 ≥30
- 각 컴포넌트의 변형 (size / state)
- Storybook story 1:1
```

### G.4.10 접근성 감사 리포트 + 법무 사인오프
```
## 1. axe-core 자동 감사 결과 (0 critical 목표)
## 2. 키보드 내비 / 스크린리더 수동 검증
## 3. WCAG 2.2 AA+ 항목별 체크리스트
## 4. 법적 컴플라이언스 (ADA / 장차법 / EN 301 549)
## 5. 법무 사인오프
```

### G.4.11 핸드오프 (OpenAPI + ERD + 권한 매트릭스 + semver)
```
## 1. OpenAPI 3.x 스펙 (모든 엔드포인트 + 스키마 + 응답)
## 2. ERD (모든 엔티티 + 관계 + PK/FK + 인덱스)
## 3. 권한 매트릭스 (역할 × 리소스 × 작업 R/W/D)
## 4. RBAC / ABAC 결정
## 5. semver 정책 (URI / header / body / breaking change / deprecation)
```

### G.4.12 성능 + Performance Budget
```
## 1. Core Web Vitals baseline (LCP/INP/CLS)
## 2. Performance Budget (page type별 JS/CSS/image/total weight)
## 3. CI 게이트 (Lighthouse CI / Bundle size — budget 초과 시 PR 차단)
```

### G.4.13 Operational Readiness
```
## 1. Runbook (서비스별 + 의사결정 트리 P0~P3)
## 2. On-call rotation (24/7 + 1차/2차 escalation)
## 3. Escalation Matrix (P0~P3 × 채널)
## 4. DR 계획서 (RTO/RPO + 백업 + 분기 시뮬레이션)
## 5. Postmortem 템플릿 (Blameless / 5 Whys / Action Item)
```

### G.4.14 사용성 테스트 리포트
```
## 0. 메타
## 1. 참가자 (5-8명, 페르소나별)
## 2. 태스크 (≥3개)
## 3. 측정 결과 (성공률 / 시간 / SUS 점수)
## 4. 발견 사항 + 우선순위
## 5. 백로그 정제 결과 (Linear issue 매핑)
```

---

## Generator 함정 (안티패턴)

| 함정 | 결과 | 회피 |
|------|------|------|
| **완전 자동 G** | LLM 이 PRD 본문 전부 생성 → 도메인 부정확, 합의 결여 | 본문 = 사람 / LLM = 구조·관점 보조만 |
| **템플릿-trap** | 11항목 강제 → 빈 항목도 채우려 함 → 부정확한 내용 | 빈 항목 = "N/A + 사유" 명기 (Yamashita P09) |
| **PM 단독 작성** | PRD 가 Eng / Designer 관점 결여 | 산출물별 사람 역할 매핑 (본 문서 §사람 역할) 강제 |
| **다관점 리뷰 시뮬레이션** | LLM 이 architect / code-reviewer 역할 흉내 → 진짜 다관점 X | `/agents X` 사용자 직접 호출만 인정 |
| **Voice & Tone 무시 마이크로카피** | 톤 일관성 붕괴 | Voice & Tone (4.2) → 마이크로카피 (4.7) 1:1 매핑 강제 |

---

## ID 체계

- **산출물 템플릿 ID**: `G.<Phase>.<Step>` (`G.1.1` ~ `G.4.14`) — 35개. ROADMAP step ID 와 1:1
- **PRD 섹션 ID**: `§1` / `§2` / `§3` (3.1/3.2/3.3 산출물의 H2)
- **PRD 항목 ID**: `2.1` ~ `2.11` (§2 Solution 의 11 H3)

---

*Last updated: 2026-05-10*
