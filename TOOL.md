# TOOL — MCP + Figma 스킬 호출 (Notion / Linear / Figma)

> **컴포넌트:** Compound AI Systems 의 *Tool (T)*
> **역할:** 외부 시스템 조작 (페이지 생성, 이슈 생성, 디자인 작성). Generator 가 *무엇을 만들지* 결정 후, Tool 이 *어디에 저장하지* 처리.
> **본 프로젝트 도구 스택:** Notion (PRD/문서/SoT) + Linear (백로그/마일스톤) + Figma (디자인/프로토타입)

---

## MCP 도구 카탈로그

### Notion MCP (`mcp__Notion__*`)

| 도구 | 용도 |
|------|------|
| `mcp__Notion__create-page` | 페이지 생성 (BRD/MRD/PRD 본문) |
| `mcp__Notion__create-database-row` | DB 행 추가 (Risks/Hypotheses/Approvals 등) |
| `mcp__Notion__find` | 페이지/DB 단일 조회 |
| `mcp__Notion__search` | 워크스페이스 검색 |
| `mcp__Notion__database-query` | DB 필터/정렬 쿼리 (검증 자동화 핵심) |
| `mcp__Notion__create-task` | 작업 생성 (Notion Tasks DB 사용 시) |

### Linear MCP (`mcp__plugin_linear_linear__*`)

| 도구 | 용도 |
|------|------|
| `mcp__plugin_linear_linear__authenticate` | OAuth 인증 (세션당 1회) |
| 이후 issue/project/cycle 도구 | issue 생성/업데이트, project/cycle 관리 |

### Figma MCP (`mcp__plugin_figma_figma__*`)

| 도구 | 용도 |
|------|------|
| `mcp__plugin_figma_figma__authenticate` | OAuth 인증 (세션당 1회) |
| 이후 도구 | file/node 조회, 컴포넌트 export |

### Figma 플러그인 스킬 (필수 prerequisite + 핸드오프)

| 스킬 | 용도 | 시점 |
|------|------|------|
| `/figma:figma-use` | **필수 prerequisite** — Figma MCP 사용 전 의무 호출 (워크스페이스 컨텍스트 셋업) | 모든 Figma 호출 직전 |
| `/figma:figma-generate-design` | 와이어프레임 / 화면 자동 생성 | 4.4 와이어프레임, 4.6 프로토타입 |
| `/figma:figma-implement-design` | 디자인 → 코드 변환 패턴 (참고용) | 4.11 핸드오프 |
| `/figma:figma-code-connect` | Figma ↔ 코드 매핑 (Dev Mode) | 4.11 핸드오프 |
| `/figma:figma-generate-library` | 컴포넌트 라이브러리 빌드 | 4.9 컴포넌트 |
| `/figma:figma-create-design-system-rules` | DTCG 1.0 토큰 룰 자동 생성 | 4.8 토큰 |

---

## Step 별 MCP 호출 표

각 step 종료 시 *최소 1개 이상* MCP 호출로 영속화. 누락 시 다음 step 의 Memory 참조 실패 (안티패턴 AP-5).

### Phase 1

| Step | MCP 호출 |
|------|---------|
| **1.1** BRD | Notion: `create-page (1.1 BRD)` + `create-database-row (Approvals)` |
| **1.2** MRD | Notion: `create-page (1.2 MRD)` + `create-database-row (Approvals)` |
| **1.3** RACI | Notion: `create-page (1.3 RACI)` + `create-database-row (Stakeholders) × N` + `create-database-row (Approvals) × N` |
| **1.4** Risk + 법무 | Notion: `create-database-row (Risks/Assumptions/Dependencies) × N` + `create-page (1.4 법무 1차)` + `create-database-row (Approvals)`. Linear: `risk` 라벨 issue × N |
| **1.5** 예산 | Notion: `create-page (1.5 예산)` + `create-database-row (Approvals)` |
| **1.6** 듀얼트랙 | Notion: `create-page (1.6 듀얼트랙)` + `create-database-row (Approvals) × 3` (PM/Designer/Eng Lead) |
| **1.7** 가설 보드 | Notion: `create-database-row (Hypotheses) × 5-10` + `create-page (1.7 보드)`. Linear: `hypothesis` 라벨 issue × N |

### Phase 2

| Step | MCP 호출 |
|------|---------|
| **2.1** 인터뷰 + 윤리 | Notion: 인터뷰 가이드 page + 인사이트 DB rows × N + 동의서 템플릿 page + 리크루팅 스펙 page |
| **2.2** 정량 + 실험 | Notion: 분석 대시보드 page + 실험 거버넌스 page |
| **2.3** 페르소나 + As-is | Notion: 페르소나 카드 × N + As-is 여정 page. Figma: 여정 다이어그램 (file `As-is User Journeys`) |
| **2.4** OST | Figma/FigJam: OST 트리 (file `OST Tree`). Linear: Outcome project 1개 + Opportunity sub-projects + Solution issues |
| **2.5** Assumption Testing | Linear: 검증 결과 코멘트 (가설 issue 백링크). Notion: Decisions DB row |

### Phase 3

| Step | MCP 호출 |
|------|---------|
| **3.1** PRD §1 | Notion: PRD page §1 (메인 PRD page 의 §1 섹션) |
| **3.2** PRD §2 + 11항목 | Notion: PRD page §2 (11 H3 항목). Figma: Key Flow 임베드 |
| **3.3** SLO/SLA/OLA | Notion: PRD page §3 + SLO 정의서 page. Linear: 마일스톤 (Dogfood/Beta/GA) |
| **3.4** 다관점 리뷰 | Notion: PRD 댓글 + 리뷰 코멘트 page × 3 (`3.4 Review — architect/code-reviewer/planner`) |
| **3.5** ADR + CCB | Notion: Decisions DB rows + ADR pages × N + CCB 운영 규약 page. Linear: CCB 회의 cycle |
| **3.6** 백로그 + RTM | Linear: 프로젝트 + 마일스톤 × 3 + Epic/Story/Task. Notion: RTM page |
| **3.7** DPIA | Notion: DPIA page + 데이터 거버넌스 규약 page |
| **3.8** Measurement | Notion: Measurement Plan page + Event Taxonomy DB rows × N. Linear: `tracking` 라벨 issue × N |
| **3.9** Test Strategy | Notion: Test Strategy page + 테스트 인프라 설계서 + E2E 케이스 목록 page |

### Phase 4

| Step | MCP 호출 |
|------|---------|
| **4.1** IA + i18n | Notion: Sitemap/IA/i18n 스펙 page. Figma: IA 다이어그램 |
| **4.2** 컨텐츠 + Voice & Tone | Notion: 컨텐츠 모델 ERD page + Voice & Tone 가이드 page + Microcopy DB rows × 50+ |
| **4.3** SEO | Notion: SEO 전략서 page + hreflang 매트릭스 page. Figma: SEO-친화 IA 검토 코멘트 |
| **4.4** Wireframe | `/figma:figma-use` → `/figma:figma-generate-design` → Figma: 와이어프레임 셋 (페이지 템플릿별) |
| **4.5** To-be 여정 | Figma: To-be 여정 맵 (As-is 1:1 비교) |
| **4.6** 프로토타입 | `/figma:figma-use` → `/figma:figma-generate-design` → Figma: 인터랙티브 프로토타입 (P0 플로우) |
| **4.7** 스토리보드 + 9 상태 + 에러 | `/figma:figma-use` → Figma: 스토리보드 + 9 상태 셋 + 에러 분류 매트릭스 page (Notion 임베드) |
| **4.8** 디자인 토큰 (DTCG 1.0) | `/figma:figma-use` → `/figma:figma-create-design-system-rules` → Figma: Variables (Color/Spacing/Type/Radius) + RTL 토큰 + JSON export |
| **4.9** 컴포넌트 + Storybook | `/figma:figma-use` → `/figma:figma-generate-library` → Figma: 컴포넌트 라이브러리 (변형/상태 모두) |
| **4.10** 접근성 (WCAG + 법적) | Figma: 접근성 감사 리포트 page. Notion: 법무 사인오프 page |
| **4.11** 핸드오프 + API + ERD + 버저닝 | `/figma:figma-use` → `/figma:figma-code-connect` → `/figma:figma-implement-design` → Figma: Dev Mode "Ready for Dev" + Code Connect 매핑. Notion: OpenAPI 스펙 page + ERD page + 권한 매트릭스 page + semver 정책 page |
| **4.12** 성능 + Performance Budget | Notion: 성능 기준선 page + Performance Budget 표 + CI 게이트 설정 page |
| **4.13** Operational Readiness | Notion: Runbook page × N + Escalation Matrix page + DR 계획서 page + Postmortem 템플릿 page. Linear: On-call rotation 캘린더 |
| **4.14** 사용성 테스트 | Linear: 사용성 테스트 결과 → 백로그 정제 issue × N. Notion: 사용성 테스트 리포트 page |

---

## MCP 통합 워크플로 패턴 5종

### Pattern A: 가설 → 검증 → 솔루션 (Phase 2)

```
1. Notion: 인터뷰 노트 (참가자 동의서 첨부 의무)
2. Notion: 인사이트 → DB row (페르소나/페인포인트 태그)
3. Linear: 페인포인트마다 hypothesis issue (label: hypothesis)
4. Claude Code: /everything-claude-code:research-ops 패턴 추출
5. Linear: 검증 결과 코멘트 (issue 백링크)
6. Notion: PRD page 에서 검증된 hypothesis Linear 링크 임베드
```

### Pattern B: PRD → 백로그 + RTM + Measurement (Phase 3)

```
1. Notion: PRD page (3섹션 + 11항목)
2. Figma: Key Flow → Notion 임베드
3. Claude Code: /everything-claude-code:product-capability (PRD → 빌드 단위)
4. Linear: 프로젝트 = 1 PRD
5. Linear: 마일스톤 (Dogfood/Beta/GA 3개)
6. Linear: Epic/Story/Task, 각 issue 에 RTM ID 라벨
7. Notion: RTM page (요구사항 ID → 설계 → 테스트 → 게이트)
8. Notion: Measurement Plan (KPI ↔ Event ↔ Owner 표)
9. Linear: 각 Event = "tracking" 라벨 issue
```

### Pattern C: 디자인 시스템 + 컨텐츠 + SEO 셋업 (Phase 4)

```
1. Notion: 컨텐츠 모델 ERD + Voice & Tone + 마이크로카피
2. Notion: SEO 전략서 + Schema.org + hreflang
3. Figma: W3C DTCG 1.0 토큰 룰 (figma-create-design-system-rules)
4. Figma: Variables (Color/Spacing/Type, RTL)
5. Figma: 컴포넌트 라이브러리 (9가지 상태 + 마이크로카피 1:1)
6. Claude Code: /everything-claude-code:design-system (감사)
7. Claude Code: /everything-claude-code:accessibility (WCAG + 법적)
8. Claude Code: /everything-claude-code:seo (SEO 검증)
9. Figma: Code Connect (Figma ↔ 코드)
10. Notion: 거버넌스 규약 (PR 흐름, semver 정책)
```

### Pattern D: OST → Linear 백로그 (Phase 2)

```
1. Figma/FigJam: OST 트리 다이어그램
2. Claude Code: /everything-claude-code:blueprint (Outcome 분해)
3. Linear: Outcome = 프로젝트 (1개만)
4. Linear: 각 Opportunity = 서브 프로젝트 또는 cycle
5. Linear: 각 Solution = issue
6. Linear: 각 Experiment = sub-issue
7. 매주: Discovery↔Delivery sync 에서 검증된 Solution → Delivery 백로그
```

### Pattern E: Operational Readiness 셋업 (Phase 4 마무리)

```
1. Notion: Runbook page (service별, 의사결정 트리)
2. Linear: On-call rotation 캘린더
3. Notion: Escalation Matrix (P0~P3 + 채널)
4. Notion: DR 계획서 (RTO/RPO + 백업 + 분기 시뮬레이션)
5. Notion: Postmortem 템플릿 (blameless / 5 Whys / action item)
6. Claude Code: /everything-claude-code:canary-watch (배포 후 모니터링)
7. Linear: SLO 위반 → "incident" 라벨 issue + Postmortem 첨부
```

---

## Tool 호출 함정 (안티패턴)

| 함정 | 결과 | 회피 |
|------|------|------|
| **Generator 후 Tool 호출 누락** | Notion/Linear 미반영 → 다음 step Memory 참조 실패 | 매 step 종료 시 본 문서 §step 별 MCP 호출 표 의무 |
| **Figma MCP 직접 호출** | 워크스페이스 컨텍스트 누락 → 권한/파일 식별 실패 | `/figma:figma-use` 항상 prerequisite 호출 |
| **Notion DB 스키마 무시** | 자유 형식 row → 검증 자동화 실패 | [MEMORY.md](MEMORY.md) §스키마 강제 |
| **Linear 라벨 미사용** | hypothesis/risk/dependency 검색 실패 | Phase 1 사전 셋업의 5 라벨 필수 사용 |
| **사인오프 page 본문에만 기록** | Approvals DB query 실패 → 게이트 자동 검증 실패 | 모든 사인오프 = `create-database-row (Approvals)` 의무 |

---

## ID 체계

- **MCP 통합 패턴 ID**: `Pattern A` ~ `Pattern E` — 본 문서 §통합 패턴 섹션
- **MCP 도구 식별자**: `mcp__<server>__<tool>` — Notion/Linear/Figma

---

*Last updated: 2026-05-10*
