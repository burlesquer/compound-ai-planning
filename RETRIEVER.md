# RETRIEVER — 외부 정보 가져오기 + 1차 출처 표준

> **컴포넌트:** Compound AI Systems 의 *Retriever (R)*
> **역할:** 외부 정보 가져오기 (1차 출처 / 라이브러리 문서 / 사용자 인터뷰). Phase 1-2 (Discovery) 집중, Phase 3-4 는 내부 누적 산출물 회수가 더 큼.

---

## Retrieval 자원 카탈로그

### ECC 스킬

| 스킬 | 용도 | 출처 타입 |
|------|------|---------|
| `/everything-claude-code:deep-research` | 광역 리서치 (firecrawl + exa 조합) | 웹 + PDF + 보고서 |
| `/everything-claude-code:exa-search` | 정밀 neural 검색 | 학술/뉴스/보고서 정밀 매칭 |
| `/everything-claude-code:market-research` | 경쟁 매트릭스 + 시장 트렌드 | 경쟁사 사이트 / 분석 보고서 |
| `/everything-claude-code:research-ops` | 인터뷰 노트 친화도 분석/태깅 코딩 | 내부 사용자 인터뷰 |
| `/everything-claude-code:documentation-lookup` | 라이브러리 문서 라이브 조회 (Context7) | 공식 docs |

### MCP 도구

| 서버 | 용도 |
|------|------|
| `firecrawl` | 웹 스크래핑 (deep-research 백엔드) |
| `exa-web-search` | Exa neural 검색 |
| `context7` | 라이브러리 문서 라이브 조회 |
| `cloudflare-docs` | Cloudflare 문서 |

### ECC 에이전트

| 에이전트 | 용도 |
|---------|------|
| `/agents conversation-analyzer` | 인터뷰 트랜스크립트 → 인사이트 추출 |

---

## 1차 출처 표준

**1차 출처 (Primary Source) 정의:** 데이터 *원본 발행자* 의 직접 발행물. 2차/3차 인용 (블로그/뉴스 요약) 은 1차 출처가 아님.

### 1차 출처 도메인 화이트리스트 (도메인 무관 보편)

| 카테고리 | 출처 |
|---------|------|
| **국제 통계** | `unstats.un.org`, `oecd.org`, `worldbank.org`, `imf.org`, `weforum.org` |
| **국가 통계** | `kostat.go.kr` (한국), `bls.gov`, `census.gov`, `data.gov.uk`, `ec.europa.eu/eurostat` |
| **시장 조사 (유료/구독)** | `gartner.com`, `forrester.com`, `idc.com`, `statista.com`, `emarketer.com` |
| **학술** | `scholar.google.com`, `arxiv.org`, `papers.ssrn.com`, `pubmed.ncbi.nlm.nih.gov` |
| **기업 IR** | 기업 공식 IR 페이지 (10-K / 사업보고서) — `dart.fss.or.kr` (한국) |
| **표준** | `w3.org`, `iso.org`, `ietf.org`, `nist.gov`, `wcag.com` |
| **법규 / 규제** | `law.go.kr` (한국), `eur-lex.europa.eu`, `congress.gov`, `pipc.go.kr` (개인정보보호위원회) |

### 1차 출처 인용 룰 (Phase 1 BRD/MRD 강제)

1. **MRD §6 인용 출처 ≥3건은 화이트리스트 도메인** (P1-V2 자동 검증)
2. **블로그/뉴스 요약 인용 시** — 원 출처 (1차) 도 함께 인용 (예: "TechCrunch 보도, 출처: Statista 2025 리포트")
3. **AI 생성 통계 금지** — `deep-research` 결과의 *수치* 는 직접 페이지 방문해서 확인 후 인용
4. **인용 형식**: `저자/기관 (연도). "제목". 도메인. URL. 접근 일자: YYYY-MM-DD.`

---

## Step 별 Retrieval 호출

### Phase 1 — *광역 외부 리서치* (Discovery 진입)

| Step | Retrieval 호출 | 1차 출처 타입 |
|------|--------------|------------|
| **1.1** BRD | `deep-research` (Why now 외부 출처) | 시장 통계, 트렌드 시그널 |
| **1.2** MRD | `deep-research` + `exa-search` + `market-research` (1차 출처 ≥5건) | 시장 조사 보고서, 경쟁사 IR, 학술 |
| **1.3** RACI | (외부 retrieval 없음 — `knowledge-ops` 로 내부 조직도 retrieval) | 내부 |
| **1.4** Risk + 법무 | `security-review` (도메인 규제 사전 조사) | 법규 / 표준 / 인허가 |
| **1.5** 예산 | (외부 retrieval 없음) | 내부 |
| **1.6** 듀얼트랙 | (외부 retrieval 없음) | 내부 |
| **1.7** 가설 보드 | (BRD/MRD 에서 가설 추출) | 내부 (이전 step) |

### Phase 2 — *사용자 직접 retrieval* (인터뷰 + 정량)

| Step | Retrieval 호출 | 출처 타입 |
|------|--------------|---------|
| **2.1** 인터뷰 | `research-ops` + `/agents conversation-analyzer` | 사용자 인터뷰 (정성) |
| **2.2** 정량 + 실험 | (분석 도구 셋업) | 사용자 행동 데이터 (정량) |
| **2.3** 페르소나 + As-is | `knowledge-ops` (인터뷰 인사이트 → 페르소나 구조화) | 내부 인사이트 DB |
| **2.4** OST | (내부) | 내부 |
| **2.5** Assumption Testing | (내부 — A/B 실험 결과 retrieval) | 내부 |

### Phase 3 — *Memory 회수 우세*, 외부 retrieval 최소

| Step | Retrieval 호출 | 출처 타입 |
|------|--------------|---------|
| **3.1** PRD §1 | (BRD/MRD 인용 — 내부 Memory) | 내부 |
| **3.2** PRD §2 | (Personas/Hypotheses 참조 — 내부) | 내부 |
| **3.3** SLO/SLA/OLA | Core Web Vitals 표준 조회 (`documentation-lookup`) | 표준 (web.dev / Google) |
| **3.4** 다관점 리뷰 | (내부) | 내부 |
| **3.5** ADR + CCB | (내부) | 내부 |
| **3.6** 백로그 + RTM | (내부) | 내부 |
| **3.7** DPIA | GDPR / PIPA 표준 조회 | 법규 (gdpr.eu, pipc.go.kr) |
| **3.8** Measurement | (내부 KPI 정의) | 내부 |
| **3.9** Test Strategy | (내부 — 테스트 도구 비교는 `documentation-lookup` 옵션) | 내부 + 표준 |

### Phase 4 — *표준 / 라이브러리 docs* 회수

| Step | Retrieval 호출 | 출처 타입 |
|------|--------------|---------|
| **4.1** IA + i18n | CLDR + W3C i18n 표준 (`documentation-lookup`) | 표준 (cldr.unicode.org, w3.org/i18n) |
| **4.2** 컨텐츠 + Voice & Tone | (브랜드 자료 — 있다면 내부 retrieval) | 내부 |
| **4.3** SEO | Schema.org + Google Search Essentials (`documentation-lookup`) | 표준 (schema.org, developers.google.com/search) |
| **4.4** Wireframe | (내부) | 내부 |
| **4.5** To-be 여정 | (내부) | 내부 |
| **4.6** 프로토타입 | (내부) | 내부 |
| **4.7** 스토리보드 + 9 상태 | NN/g 9 상태 표준 | 표준 (nngroup.com) |
| **4.8** 토큰 (DTCG 1.0) | W3C DTCG 1.0 스펙 (`documentation-lookup`) | 표준 (tr.designtokens.org) |
| **4.9** 컴포넌트 | (내부 — Storybook docs 옵션) | 내부 + 라이브러리 |
| **4.10** 접근성 | WCAG 2.2 + ADA + 장차법 + EN 301 549 | 표준 (w3.org/WAI, ada.gov, easylaw.go.kr, etsi.org) |
| **4.11** 핸드오프 | OpenAPI 3.x + RBAC/ABAC 표준 | 표준 (openapis.org, NIST) |
| **4.12** 성능 | Core Web Vitals 표준 | 표준 (web.dev) |
| **4.13** Operational Readiness | Google SRE Workbook | 표준 (sre.google) |
| **4.14** 사용성 테스트 | (내부) | 내부 |

---

## Retrieval 패턴

### Pattern R1: 광역 → 정밀 (MRD 1차 출처 수집)

```
1. /everything-claude-code:deep-research  ← 광역 (firecrawl 다수 페이지)
2. 결과에서 핵심 키워드 / 출처 추출
3. /everything-claude-code:exa-search     ← 정밀 (neural 매칭)
4. 1차 출처 도메인 화이트리스트 필터링
5. 직접 페이지 방문해서 *수치 검증*
6. 인용 형식 표준으로 MRD §6 작성
```

### Pattern R2: 라이브러리 docs 라이브 조회

```
1. mcp__plugin_everything-claude-code_context7__resolve-library-id  ← 라이브러리 ID 결정
2. mcp__plugin_everything-claude-code_context7__query-docs           ← 라이브 docs 조회
3. 결과 = *최신 문서* (training data 의 outdated 정보 회피)
4. PRD §3 SLO / 4.11 OpenAPI 등 *기술 표준 정합* 에 활용
```

### Pattern R3: 인터뷰 → 인사이트 (Phase 2.1)

```
1. 인터뷰 진행 (zoom 녹음 + 동의서)
2. 트랜스크립트 → /agents conversation-analyzer
3. 친화도 분석 (affinity diagram) → 클러스터 추출
4. /everything-claude-code:research-ops  ← 태깅 코딩 + 인사이트 DB 입력
5. 페르소나 / Pain / JTBD 매핑 (2.3 step 입력)
```

---

## Retrieval 함정 (안티패턴)

| 함정 | 결과 | 회피 |
|------|------|------|
| **Retriever 단독 의존** | `deep-research` 결과를 그대로 산출물 본문에 (Generator 우회) | 외부 retrieval → *사람 합의* 단계 의무 |
| **2차/3차 인용** | 블로그/뉴스 요약을 1차 출처로 표기 → 신뢰도 붕괴 | 화이트리스트 도메인 강제 + 원 출처 함께 인용 |
| **AI 생성 통계 인용** | LLM 이 "지어낸" 수치를 그대로 인용 | 직접 페이지 방문 / `documentation-lookup` 으로 검증 |
| **Phase 3-4 에서 외부 retrieval 과다** | 내부 누적 메모리 무시 → 기존 결정 흔들림 | Phase 3-4 는 *Memory 회수* 우세 (외부는 표준/docs 만) |
| **인터뷰 동의서 누락** | GDPR/PIPA 위반 → 법무 리스크 | 매 인터뷰 = 동의서 의무 (Phase 2.1 사전 셋업) |

---

## Retriever 에이전트 위임 패턴 (B 부분 적용)

Retriever 는 *외부 정보* 를 가져오므로 결과 사이즈가 거대 (firecrawl/exa 결과 = MB 단위). 메인 세션에서 직접 호출 시 컨텍스트 폭발. **격리 sub-agent 안에서 retrieval → 1차 처리 → 요약+출처만 메인으로 반환** 이 표준.

### 카테고리별 에이전트 매핑

| Retrieval 카테고리 | 에이전트 | 사용 step |
|----------------|---------|---------|
| **외부 웹 / 시장 / 통계** | `/agents general-purpose` (deep-research/exa-search 스킬 위임) | 1.1, 1.2 |
| **법규 / 규제 조사** | `/agents general-purpose` + `everything-claude-code:security-reviewer` (E 컴포넌트와 겹침) | 1.4, 3.7 |
| **라이브러리 / API 문서** | `/agents everything-claude-code:docs-lookup` (Context7 MCP 활용) | 3.3, 3.9, 4.1, 4.3, 4.7, 4.8, 4.10, 4.11, 4.12, 4.13 |
| **인터뷰 트랜스크립트** | `/agents everything-claude-code:conversation-analyzer` | 2.1 |

### Retriever Agent 위임 표준 프롬프트

#### Pattern A1: 시장 / 통계 1차 출처 수집 (Phase 1)

```
Subagent: general-purpose
Description: "<주제> 1차 출처 수집"
Prompt:
  본 프로젝트의 RETRIEVER.md §1차 출처 도메인 화이트리스트 적용:
  - 국제 통계: unstats.un.org, oecd.org, worldbank.org, imf.org, weforum.org
  - 국가 통계: kostat.go.kr, bls.gov, census.gov, ec.europa.eu/eurostat
  - 시장 조사: gartner.com, forrester.com, idc.com, statista.com
  - 학술: scholar.google.com, arxiv.org
  - 기업 IR: dart.fss.or.kr (한국)
  - 표준: w3.org, iso.org, ietf.org

  [요청]
  1. <주제> 관련 1차 출처 ≥5건 수집
  2. 각 출처: 저자/기관, 연도, 제목, URL, 핵심 인용 (1-3 문장)
  3. 인용 형식: 본 프로젝트 §1차 출처 인용 룰 준수
  4. 직접 페이지 방문해서 *수치 검증* (AI 생성 통계 금지)

  [반환 형식 — 300줄 이내]
  ## Citations
  | # | 출처 | 연도 | 제목 | URL | 접근 일자 | 핵심 인용 |
  ## 검증 메모 (수치 출처 정합성)
  ## 추가 조사 필요 영역
```

#### Pattern A2: 라이브러리 / 표준 docs 회수

```
Subagent: everything-claude-code:docs-lookup
Description: "<라이브러리/표준> docs 조회"
Prompt:
  Context7 MCP 사용. 본 프로젝트는 ECC 2.0.0-rc.1.

  [요청]
  - <라이브러리명/표준명> 의 최신 docs 에서 다음 항목 조회:
    1. <항목 1>
    2. <항목 2>
    3. <항목 3>

  [반환 형식 — 200줄 이내]
  ## 라이브러리 / 표준 ID
  ## 항목별 답변 + 코드 예시
  ## 버전 (조회 시점)
```

#### Pattern A3: 인터뷰 트랜스크립트 분석 (Phase 2.1)

```
Subagent: everything-claude-code:conversation-analyzer
Description: "인터뷰 N건 인사이트 추출"
Prompt:
  본 프로젝트는 페르소나 인터뷰 단계 (Phase 2.1).
  RETRIEVER.md §Pattern R3 적용.

  [입력]
  - 인터뷰 트랜스크립트 N건 (Notion url 또는 본문 첨부)
  - 동의서 확인됨

  [요청]
  1. 친화도 분석 (affinity diagram) → 클러스터 ≥5
  2. 각 클러스터의 대표 인용 ≥3건
  3. 페르소나 / Pain / JTBD 추출
  4. P2-V3 검증 (클러스터 ≥5, 각 클러스터 인용 ≥3) 자동 통과 확인

  [반환 형식]
  ## 클러스터 (각 5+ 인용)
  ## 페르소나 후보
  ## JTBD 후보
  ## P2-V3 자동 검증 결과
```

### 격리의 핵심 효과

| 메인 세션 부담 | 격리 미적용 (스킬 직접) | 격리 적용 (sub-agent) |
|------------|--------------------|------------------|
| 컨텍스트 사용 | firecrawl 결과 ~50KB × N 페이지 = 거대 | 요약 + 5개 출처 인용 = ~3KB |
| 노이즈 | 검색 시도 thinking + 부적절 결과 | 1차 처리 후 *적합 결과만* |
| 병렬 가능? | ❌ Sequential | ✅ Pattern A1 + A2 + A3 동시 spawn |
| 재실행 비용 | 비쌈 (메인 컨텍스트 재구성) | 저렴 (sub-agent 만 재실행) |

---

## Retriever ↔ 다른 컴포넌트 흐름

```
Retriever  →  Generator  →  Tool        →  Memory
   ↓             ↓              ↓             ↓
1차 출처      사람 합의       Notion DB      DB query
              초안 작성      page 생성      (다음 step
                                            의 Memory)
```

**핵심:** Retriever 출력 → *반드시* Generator 의 사람 합의 거침. Tool 직접 X. Memory 직접 X.

---

## ID 체계

- **Retrieval 패턴 ID**: `R1` ~ `R3` — 본 문서 §Retrieval 패턴 섹션
- **1차 출처 도메인 ID**: 화이트리스트 카테고리 (국제 통계 / 국가 통계 / 시장 조사 / 학술 / 기업 IR / 표준 / 법규)

---

*Last updated: 2026-05-10*
