# Research Process

This document defines the systematic process for conducting research. It is grounded in established research methodology from information science, systematic review practices, and professional research standards.

---

## Theoretical Foundation

This framework draws from established research methodologies:

1. **Systematic Review Methodology** (Cochrane Collaboration, PRISMA)
   - Structured search protocols
   - Explicit inclusion/exclusion criteria
   - Reproducible methodology
   - Bias assessment

2. **Information Literacy Standards** (ACRL Framework)
   - Authority is constructed and contextual
   - Information creation as a process
   - Information has value
   - Research as inquiry
   - Scholarship as conversation

3. **CRAAP Test** (California State University, Chico)
   - Currency: Timeliness of information
   - Relevance: Importance to your needs
   - Authority: Source of information
   - Accuracy: Reliability and correctness
   - Purpose: Reason information exists

4. **Triangulation** (Denzin, 1978)
   - Data triangulation: Multiple data sources
   - Investigator triangulation: Multiple researchers
   - Methodological triangulation: Multiple methods
   - Theory triangulation: Multiple theoretical perspectives

5. **Grounded Theory** (Glaser & Strauss)
   - Theory emerges from data
   - Systematic data collection
   - Constant comparative analysis
   - Theoretical sampling

---

## Research Phases

The research process consists of nine phases, each with defined inputs, activities, outputs, and quality gates. Phase 4.5 is conditional; Phase 5.5 is default-on for Standard and Deep depth levels.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  PHASE 1        PHASE 2         PHASE 3         PHASE 4                      │
│  Context    →   Planning    →   Collection  →   Evaluation                   │
│  Gathering      & Scoping       & Search        & Filtering                  │
└──────────────────────────────────────────────────────────────────────────────┘
                                                         │
┌──────────────────────────────────────────────────────────────────────────────┐
│  PHASE 4.5 *    PHASE 5         PHASE 5.5 **    PHASE 6    PHASE 7           │
│  Verification→  Analysis    →   Counter-    →   Synthesis→ Validation        │
│  (Minerva)      & Patterns      Evidence        & Narrative & Review         │
│                               (Cassandra)                                    │
└──────────────────────────────────────────────────────────────────────────────┘

* Phase 4.5 is CONDITIONAL. Triggered when high-impact UNVERIFIED data points
  are detected in Phase 4 that affect must-find items or key recommendations.

** Phase 5.5 is DEFAULT-ON for Standard and Deep depth levels. Skip only for
   Exploratory depth or when explicitly overridden by user.
```

---

## Phase 1: Context Gathering

### Purpose

Establish the research foundation by understanding what we are researching FOR. Research without context produces generic findings that cannot be actioned.

### Theoretical Basis

From grounded theory: research questions emerge from context. From ACRL: "Information has value" - value is determined by the context in which it will be used.

### Activities

1. **Identify the Decision**
   - What decision will this research inform?
   - Who will use this research?
   - What actions might result from the findings?

2. **Establish Current State**
   - What already exists? (product, organization, constraints)
   - What resources are available? (budget, time, expertise)
   - What has been tried before?

3. **Surface Assumptions**
   - What assumptions should we test, not accept?
   - What biases might we bring to the research?
   - What do we think we know that might be wrong?

4. **Define Success Criteria**
   - What would "good enough" research look like?
   - What confidence level is required for decision-making?
   - What gaps are acceptable?

### Inputs

- User's research request
- Access to internal knowledge (documents, history, constraints)

### Outputs

**Context Document** containing:

```markdown
## Research Context

### Decision to Inform

[What decision will this research support?]

### Current State

- Product/Organization: [What exists today]
- Constraints: [Time, budget, resources, technical limitations]
- Prior attempts: [What's been tried, what worked/failed]

### Assumptions to Test

- [Assumption 1]: [Why we might be wrong]
- [Assumption 2]: [Why we might be wrong]

### Success Criteria

- Required confidence level: [HIGH/MEDIUM acceptable]
- Acceptable gaps: [What we can live without]
- Timeline: [When research is needed]

### Stakeholder Context

- Primary user: [Who will act on this]
- Their expertise level: [Novice/Intermediate/Expert]
- Preferred format: [Detailed report / Executive summary / Data tables]
```

### Quality Gate

- [ ] Decision to be informed is clearly articulated
- [ ] Current state is documented (not assumed)
- [ ] Assumptions are surfaced explicitly
- [ ] User confirms context is accurate

**Gate:** Research does not proceed until context is confirmed.

---

## Phase 2: Planning & Scoping

### Purpose

Decompose the research question into searchable, bounded components. Define explicit quality criteria for each component based on context.

### Theoretical Basis

From systematic review methodology: pre-defined search protocol with explicit inclusion/exclusion criteria. From information science: search strategy formulation.

### Activities

1. **Decompose Research Question**
   - Break into 3-5 distinct angles
   - Each angle should be independently searchable
   - Angles should collectively answer the research question
   - Minimize overlap between angles

2. **Formulate Search Strategy**
   - Define key terms, synonyms, and related concepts
   - Identify databases/sources to search
   - Plan query variations

3. **Set Quality Criteria per Angle**
   - Minimum source tier for core claims
   - Acceptable source tier for supporting information
   - Domain-specific requirements (from evidence-standards.md)
   - Pitfalls to specifically watch for

4. **Define Inclusion/Exclusion Criteria**
   - What sources will be included?
   - What sources will be excluded and why?
   - Date boundaries
   - Geographic boundaries (if applicable)
   - Language boundaries (if applicable)

### Inputs

- Context Document (from Phase 1)
- Evidence Standards framework (for quality criteria)

### Outputs

**Research Plan** containing:

```markdown
## Research Plan

### Research Question

[The overarching question to answer]

### Angles

#### Angle 1: [Name]

**Recommended Searcher**: [hermes / hermes-academic / hermes-financial / hermes-technical / hermes-competitive / hermes-regulatory / pythia / chronos]
**Reason**: [One sentence — why this variant fits this angle's evidence requirements]

**Scope**: [Specific boundaries of this angle]
**Key questions**:

1. [Specific question]
2. [Specific question]
3. [Specific question]

**Search strategy**:

- Key terms: [term1, term2, term3]
- Synonyms: [alt1, alt2]
- Source types to prioritize: [Research firms, official docs, etc.]
- Databases/platforms: [Where to search — aligned with the assigned variant's primary platforms]

**Quality criteria**:

- Minimum tier for core claims: [Tier 1-3]
- Acceptable for supporting info: [Tier 4-5]
- Domain-specific rules: [From evidence-standards.md Section 5]
- Pitfalls to watch: [Echo chambers, vendor marketing, etc. — plus domain pitfalls for the assigned variant]

**Inclusion criteria**:

- Date range: [e.g., 2022-present]
- Geography: [e.g., North America, Global]
- Source types: [e.g., Include research reports, exclude social media]

**Exclusion criteria**:

- [e.g., Exclude sources >3 years old]
- [e.g., Exclude vendor marketing without corroboration]

**Must-find data points**:

- [Specific data point needed]
- [Specific data point needed]

**Nice-to-have data points**:

- [Would strengthen but not required]

#### Angle 2: [Name]

[Same structure — including Recommended Searcher field]

### Overall Parameters

- Total angles: [N]
- Target completion: [Timeline]
- Confidence threshold: [Minimum acceptable for recommendations]
```

### Quality Gate

- [ ] Each angle is distinct (minimal overlap)
- [ ] Each angle is bounded (not open-ended)
- [ ] Quality criteria are explicit for each angle
- [ ] Inclusion/exclusion criteria are defined
- [ ] Search strategy is actionable
- [ ] User approves plan before execution

**Gate:** Collection does not begin until plan is approved.

---

## Phase 3: Collection & Search

### Purpose

Execute the search strategy systematically, collecting raw data according to the defined protocol.

### Theoretical Basis

From systematic review: reproducible, documented search execution. From information retrieval: precision vs recall trade-offs, query refinement.

### Key Principles

1. **Search Systematically**
   - Execute planned queries before exploratory queries
   - Document every query and its results
   - Note what was NOT found, not just what was found

2. **Collect Raw Data**
   - Extract exact quotes and numbers
   - Capture source metadata (URL, date, author, publication)
   - Do not interpret during collection
   - Preserve context around data points

3. **Apply Quality Criteria in Real-Time**
   - Use the quality criteria from the Research Plan
   - Filter obvious noise during collection (Tier 7 spam)
   - Prioritize sources that meet minimum tier
   - Note when minimum tier cannot be met

4. **Document Search Process**
   - Reproducibility: another researcher could repeat the search
   - Transparency: decisions are documented

### Activities

1. **Select the Correct Hermes Variant**
   - Read the `recommended_searcher` field for the angle in `_plan.md`
   - Invoke that specific variant — do not default to base hermes when a specialist is assigned
   - Variant selection table:
     - `hermes` — general market trends, macro context, use cases
     - `hermes-academic` — peer-reviewed studies, survey methodology, statistical evidence
     - `hermes-financial` — SEC filings, revenue, funding, unit economics
     - `hermes-technical` — APIs, benchmarks, GitHub, CVEs, architecture
     - `hermes-competitive` — pricing, G2 reviews, positioning, job postings
     - `hermes-regulatory` — regulations, enforcement, compliance, legislation
     - `pythia` — practitioner expertise, conference signals, podcast candor, emerging consensus
     - `chronos` — temporal trajectory, trend validation, adoption curves, competitive history, inflection points

2. **Execute Planned Queries**
   - **Primary search tool**: Use `mcp__firecrawl__search(query, limit=10)` — returns content + URL in one call (no separate fetch needed). Handles JS-rendered pages (LinkedIn, conference sites, SaaS pricing pages, React apps) that `WebFetch` cannot render. Fall back to `WebSearch` + `WebFetch` only if `firecrawl_search` is unavailable or returns no results.
   - Run each query from the search strategy using the variant's domain-specific platforms
   - Capture first 10-20 relevant results per query
   - Note if a query returns poor results (refine or document failure)

3. **Extract Data Points**
   - For each relevant source:
     - URL, title, date, author, publication
     - Exact quote or data point
     - Page/section location
     - Initial tier assessment
     - Domain-specific metadata fields per the variant's protocol
   - Do NOT editorialize or interpret

4. **Identify Gaps**
   - What data points could not be found?
   - What quality level was achievable?
   - What additional queries might help?

5. **Refine Queries (if needed)**
   - Based on initial results, adjust search terms
   - Document rationale for refinement

### Inputs

- Research Plan (from Phase 2) — includes `recommended_searcher` per angle
- Access to search tools (WebSearch)

### Outputs

**Raw Findings** per angle:

```markdown
## Raw Findings: [Angle Name]

### Search Execution Log

| Query     | Date   | Results                 | Notes        |
| --------- | ------ | ----------------------- | ------------ |
| [query 1] | [date] | [N results, M relevant] | [any issues] |
| [query 2] | [date] | [N results, M relevant] | [any issues] |

### Data Points Collected

#### DP-001

- **Claim**: [Exact claim or quote]
- **Value**: [The specific number or fact]
- **Source**: [Publication name]
- **Author**: [If available]
- **Date**: [Publication date]
- **URL**: [Link]
- **Location**: [Page, section, paragraph]
- **Initial tier**: [1-7, preliminary assessment]
- **Context**: [Surrounding context that affects interpretation]

#### DP-002

[Same structure]

### Data Not Found

| Sought              | Why Not Found                         | Impact                         |
| ------------------- | ------------------------------------- | ------------------------------ |
| [Data point sought] | [No sources, poor quality only, etc.] | [Critical / Important / Minor] |

### Search Refinements Made

| Original Query | Refined To | Rationale |
| -------------- | ---------- | --------- |
| [original]     | [refined]  | [why]     |
```

### Quality Gate

- [ ] All planned queries were executed (or documented why not)
- [ ] Data points include source metadata
- [ ] Initial tier assessments are made
- [ ] Gaps are documented explicitly
- [ ] Search log is reproducible

**Gate:** Proceed to Evaluation when collection is complete for all angles.

---

## Phase 4: Evaluation & Filtering

### Purpose

Apply rigorous evaluation to collected data. Assign confidence levels, detect pitfalls, and filter unreliable information.

### Theoretical Basis

From CRAAP test: systematic evaluation criteria. From systematic review: risk of bias assessment. From information literacy: critical evaluation of sources.

### Key Principles

1. **Evaluate Against Criteria**
   - Apply the quality criteria defined in the Research Plan
   - Use evidence-standards.md as the reference
   - Be consistent across all data points

2. **Assign Confidence Levels**
   - HIGH, MEDIUM, LOW, or UNVERIFIED
   - Based on source tier, methodology, corroboration
   - Confidence can only decrease when combined

3. **Detect Pitfalls**
   - Echo chambers
   - Vendor marketing
   - Precision without methodology
   - Outdated data
   - Sample bias
   - Survivorship bias

4. **Document Reasoning**
   - Why was confidence assigned this level?
   - What pitfalls were detected?
   - What could increase confidence?

### Activities

1. **Source Evaluation**
   - For each source, apply CRAAP:
     - Currency: When was it published? Is it current?
     - Relevance: Does it address the research question?
     - Authority: Who created it? What are their credentials?
     - Accuracy: Is it supported by evidence? Can it be verified?
     - Purpose: Why does this information exist? What bias might it have?

2. **Tier Classification**
   - Confirm or adjust initial tier assessment
   - Use evidence-standards.md definitions
   - Document rationale for tier assignment

3. **Pitfall Detection**
   - Check for each pitfall in the catalog
   - Flag detected pitfalls
   - Note impact on confidence

4. **Confidence Assignment**
   - Assign confidence level per data point
   - Document the criteria that determined the level
   - Flag UNVERIFIED claims explicitly

5. **Filtering Decisions**
   - Mark data points as: INCLUDE / INCLUDE WITH CAVEAT / EXCLUDE
   - Document rationale for exclusions

### Inputs

- Raw Findings (from Phase 3)
- Evidence Standards framework
- Research Plan quality criteria

### Outputs

**Evaluated Findings** per angle:

```markdown
## Evaluated Findings: [Angle Name]

### Source Assessment

| Source     | CRAAP Score         | Tier | Include? | Rationale                                 |
| ---------- | ------------------- | ---- | -------- | ----------------------------------------- |
| [Source 1] | C:Y R:Y A:Y A:N P:Y | 4    | Yes      | Authority unclear but methodology present |
| [Source 2] | C:N R:Y A:Y A:Y P:N | 6    | Caveat   | Promotional but contains useful data      |
| [Source 3] | C:Y R:Y A:N A:N P:N | 7    | No       | SEO content, no original research         |

### Evaluated Data Points

#### DP-001

- **Claim**: [Claim]
- **Source**: [Source]
- **Tier**: [Confirmed tier]
- **CRAAP**: Currency: [Y/N], Relevance: [Y/N], Authority: [Y/N], Accuracy: [Y/N], Purpose: [Y/N]
- **Confidence**: [HIGH/MEDIUM/LOW/UNVERIFIED]
- **Confidence rationale**: [Why this level]
- **Pitfalls detected**: [None / List]
- **Status**: [INCLUDE / INCLUDE WITH CAVEAT / EXCLUDE]

### Pitfalls Detected

#### Echo Chamber Instances

- **Claim**: [The repeated claim]
- **Sources involved**: [List of sources]
- **Primary source found**: [Yes/No]
- **Action**: [Flagged as UNVERIFIED]

#### Vendor Marketing Instances

- **Claim**: [The claim]
- **Source**: [The vendor]
- **Conflict of interest**: [Description]
- **Action**: [Tagged as VENDOR CLAIM]

#### Other Pitfalls

[Similar structure for each detected pitfall]

### Filtering Summary

| Category                    | Count |
| --------------------------- | ----- |
| Total data points collected | [N]   |
| INCLUDE (full confidence)   | [N]   |
| INCLUDE WITH CAVEAT         | [N]   |
| EXCLUDE                     | [N]   |

### Confidence Distribution

| Confidence | Count | Percentage |
| ---------- | ----- | ---------- |
| HIGH       | [N]   | [%]        |
| MEDIUM     | [N]   | [%]        |
| LOW        | [N]   | [%]        |
| UNVERIFIED | [N]   | [%]        |

### Quality Criteria Compliance

| Criterion                    | Met?  | Notes            |
| ---------------------------- | ----- | ---------------- |
| Minimum tier for core claims | [Y/N] | [Details]        |
| Required data points found   | [Y/N] | [What's missing] |
| Pitfall detection complete   | [Y/N] | [Details]        |
```

### Quality Gate

- [ ] All data points have confirmed tier assignments
- [ ] All data points have confidence levels
- [ ] CRAAP evaluation completed for key sources
- [ ] Pitfalls detected and documented
- [ ] Filtering decisions are documented with rationale
- [ ] Quality criteria compliance is assessed
- [ ] UNVERIFIED DPs assessed for decision impact (high-impact → trigger Phase 4.5)

**Gate:** If high-impact UNVERIFIED DPs exist → proceed to Phase 4.5. Otherwise → proceed directly to Phase 5.

---

## Phase 4.5: Primary Source Verification (Conditional)

### Purpose

Forensically trace high-impact UNVERIFIED data points to their primary source — or confirm with documented evidence that no primary source exists. Prevents fabricated or echo-chamber data from propagating into analysis and synthesis.

### Theoretical Basis

From systematic review methodology (PRISMA): primary source verification is a required step before evidence synthesis. From information science: distinguishing "cannot find" from "does not exist" requires exhaustive documented search. From audit methodology: dead ends must be documented, not assumed.

### Trigger Conditions

**Invoke Phase 4.5 when ANY of the following are true:**

- One or more must-find DPs (from the Research Plan) are UNVERIFIED
- UNVERIFIED DPs appear in emerging key themes from preliminary analysis
- Echo chambers are detected on claims central to the research question
- Stakes are HIGH and UNVERIFIED claims would directly affect recommendations

**Skip Phase 4.5 when ALL of the following are true:**

- All UNVERIFIED DPs are low-impact supporting evidence
- Time/resource constraints are documented in the context
- Research domain is known to have no primary source availability
- All flagged DPs are supplementary, not core evidence

### Key Principles

1. **One Claim at a Time**
   - Fully exhaust verification for each DP before moving to the next
   - Partial investigation creates false confidence

2. **Follow the Citation Chain Completely**
   - Trace every citation to its source
   - Echo chambers collapse when citations are followed — four sources confirming often resolves to one content farm that invented the number

3. **Distinguish Cannot Find from Does Not Exist**
   - Cannot find: Search standard databases, nothing returned → try alternative databases
   - Likely does not exist: Multiple exhaustive searches, no primary trail → confirm UNVERIFIED-CONFIRMED with documentation
   - Definitively does not exist: Number originates on content farm with no cited source → classify as fabricated

4. **Document Every Dead End**
   - Dead ends are data — they prove UNVERIFIED is a rigorous finding, not a gap in effort
   - Another researcher should be able to read the dead end log and understand exactly what was tried

5. **Search for Alternatives on Failure**
   - When primary source cannot be found for a claim, search for alternative figures with better sourcing
   - A verified lower-precision number is more useful than an unverified high-precision one

### Activities

1. **Triage flagged DPs by impact** (must-finds first, supporting evidence last)
2. **For each flagged DP:**
   a. Profile the claim (type, fingerprint: number + year + geography + definition)
   b. Map the citation chain — find oldest instance, trace what it cites
   c. Execute targeted primary source searches (minimum 5 queries, 3+ source categories)
   d. Render verdict: VERIFIED / PARTIALLY VERIFIED / UNVERIFIED-CONFIRMED
   e. Classify origin if UNVERIFIED-CONFIRMED (fabrication / paywalled / genuine gap / vendor)
   f. Search for alternative verified sources
3. **Compile summary** with upgrade/downgrade recommendations for Phase 5

### Primary Source Search Arsenal

Agents executing this phase search across six categories (full detail in `minerva.md`):

- **Academic databases**: Google Scholar, Semantic Scholar, arXiv, SSRN, PubMed, NBER, IEEE, ACM
- **Government statistics**: Census, BLS, BEA, SEC EDGAR, World Bank, OECD, Eurostat, WHO
- **Research firms (direct)**: Gartner, Forrester, IDC, McKinsey, BCG, Pew — press releases and free summaries
- **Company primary sources**: SEC filings, earnings transcripts, official IR pages, press releases
- **Industry associations**: Domain-specific bodies (CompTIA, SHRM, NRF, IAB, AMA, etc.)
- **Citation chain tracing**: Google date-filtered search, Wayback Machine, DOI resolvers

### Inputs

- Evaluated Findings with UNVERIFIED flags (from Phase 4)
- Research Plan (for must-find status of each DP)
- Context Document (for stakes and impact assessment)
- Evidence Standards framework (for tier definitions)

### Outputs

**Verification Report** (`_verification.md`):

```markdown
## Verification Report: [Research Topic]

### Summary

- DPs investigated: [N]
- VERIFIED (confidence upgraded): [N]
- PARTIALLY VERIFIED (adjusted with caveats): [N]
- UNVERIFIED-CONFIRMED (exhaustive search, no primary found): [N]

### Results by DP

#### DP-[ID]: [Claim Label]

**Original claim**: "[verbatim]"
**Athena's flag**: [type]
**Decision impact**: [HIGH/MEDIUM/LOW]

**Citation chain**: [Traced to: X | Oldest instance: Y | Cites: Z or nothing]

**Search log**:
| Query | Platform | Result |
|-------|----------|--------|
| [query] | [platform] | [found/dead end] |

**Verdict**: [VERIFIED / PARTIALLY VERIFIED / UNVERIFIED-CONFIRMED]

**If VERIFIED**:

- Primary source: [full citation]
- Exact claim match: [Yes/Partial — explain]
- Upgraded tier: [1–7] | New confidence: [HIGH/MEDIUM]

**If UNVERIFIED-CONFIRMED**:

- Dead end summary: [what was searched, why each failed]
- Origin classification: [fabrication / paywalled / genuine gap / vendor]
- Alternative found: [Yes: "[alt claim]" from [source] / No]
- Recommendation: [Exclude / Flag / Replace with alternative]

### Summary for Analysis Phase

[Table of all confidence changes: DP-ID | Before | After | Action]

### Alternative Sources for Collection (if any)

[List new verified sources Hermes should add as supplementary DPs]
```

### Quality Gate

- [ ] All HIGH-impact UNVERIFIED DPs investigated
- [ ] All MEDIUM-impact DPs investigated (or explicitly deferred with documented rationale)
- [ ] Minimum 5 queries per investigated DP
- [ ] Minimum 3 source categories searched per DP
- [ ] All citation chains traced to origin or confirmed dead end
- [ ] Echo chamber origins classified (fabrication / paywalled / genuine gap / vendor)
- [ ] Alternatives searched for all UNVERIFIED-CONFIRMED DPs
- [ ] Confidence upgrade/downgrade recommendations complete

**Gate:** Proceed to Phase 5 (Analysis) with updated DP confidence levels. Analysis must incorporate verification results before pattern identification.

---

## Phase 5: Analysis & Pattern Identification

### Purpose

Cross-reference findings, identify patterns, surface tensions, and synthesize meaning from evaluated data.

### Theoretical Basis

From grounded theory: constant comparative analysis. From triangulation: convergence and divergence of data sources. From meta-analysis: systematic combination of findings.

### Key Principles

1. **Cross-Reference Across Angles**
   - Same finding from multiple angles → increased confidence
   - Conflicting findings → tension to surface
   - Single-source findings → note limitation

2. **Identify Patterns**
   - Themes that emerge across multiple data points
   - Trends supported by evidence
   - Gaps that consistently appear

3. **Surface Tensions**
   - Where data conflicts
   - Where sources disagree
   - Where evidence is ambiguous

4. **Connect to Context**
   - How do findings relate to the decision context?
   - Which findings are most relevant to the user's situation?
   - What context is missing that would change interpretation?

### Activities

1. **Build Cross-Reference Matrix**
   - Map findings across angles
   - Identify convergence (multiple sources agree)
   - Identify divergence (sources conflict)

2. **Theme Identification**
   - What patterns emerge from the data?
   - What do multiple data points together suggest?
   - Name and define each theme with supporting evidence

3. **Tension Mapping**
   - Where do findings conflict?
   - What might explain the conflict?
   - How should the conflict be resolved (or flagged)?

4. **Gap Analysis**
   - What questions remain unanswered?
   - What data would strengthen conclusions?
   - What limitations affect the analysis?

5. **Contextual Mapping**
   - Which findings apply to the user's context?
   - Which require context we don't have?
   - Which findings need caveats based on context?

### Inputs

- Evaluated Findings (from Phase 4)
- Context Document (from Phase 1)

### Outputs

**Analysis Document**:

```markdown
## Analysis: [Research Topic]

### Cross-Reference Matrix

| Finding     | Angle 1 | Angle 2  | Angle 3 | Angle 4 | Confidence               |
| ----------- | ------- | -------- | ------- | ------- | ------------------------ |
| [Finding A] | HIGH    | MEDIUM   | -       | HIGH    | **STRONG** (convergent)  |
| [Finding B] | HIGH    | CONFLICT | -       | -       | **TENSION**              |
| [Finding C] | MEDIUM  | -        | -       | -       | **WEAK** (single source) |

### Themes

#### Theme 1: [Theme Name]

**Definition**: [What this theme captures]

**Supporting Evidence**:

- DP-001: [Claim] (Angle 1, HIGH)
- DP-015: [Claim] (Angle 2, MEDIUM)
- DP-023: [Claim] (Angle 3, HIGH)

**Confidence**: [HIGH/MEDIUM/LOW based on convergence]

**Interpretation**: [What this theme means for the research question]

#### Theme 2: [Theme Name]

[Same structure]

### Tensions

#### Tension 1: [Name]

**Conflict**: [Description of conflicting findings]

**Source A says**: [Position with evidence]
**Source B says**: [Position with evidence]

**Possible explanations**:

1. [Different definitions being used]
2. [Different time periods]
3. [Different methodologies]

**Resolution**: [How to handle in synthesis - pick one with rationale, report both, flag for user]

### Gaps

| Gap            | Impact            | What Would Fill It                |
| -------------- | ----------------- | --------------------------------- |
| [Missing data] | [HIGH/MEDIUM/LOW] | [What research would answer this] |

### Contextual Relevance

| Finding   | Applicable to User Context? | Notes                      |
| --------- | --------------------------- | -------------------------- |
| [Finding] | Yes / Partially / Unknown   | [Why, what context needed] |

### Findings Requiring Additional Context

| Finding   | Context Needed   | Why                             |
| --------- | ---------------- | ------------------------------- |
| [Finding] | [What's missing] | [How it affects interpretation] |
```

### Quality Gate

- [ ] Cross-reference matrix complete
- [ ] Themes identified with supporting evidence
- [ ] Tensions surfaced (not hidden)
- [ ] Gaps documented
- [ ] Contextual relevance assessed
- [ ] Confidence levels reflect convergence/divergence

**Gate:** Proceed to Phase 5.5 (Counter-Evidence) for Standard/Deep depth, or directly to Synthesis for Exploratory depth.

---

## Phase 5.5: Counter-Evidence Analysis (Default-On)

### Purpose

Stress-test the emerging thesis by actively hunting evidence that contradicts it. Research has a natural confirmation bias — findings that support the thesis are easier to find and remember. Phase 5.5 corrects for this by assigning a dedicated agent to hunt the other side. Default-on because unchallenged theses are systematically more likely to be wrong.

### Theoretical Basis

From adversarial collaboration (Kahneman): structured opposition improves judgment. From pre-mortem analysis (Klein): imagining failure before it happens surfaces risks that optimism suppresses. From Bayesian epistemology: beliefs should update on ALL evidence, not just confirming evidence. From steel-manning (debate methodology): the strongest version of the opposing argument is the one worth addressing.

### Trigger Conditions

**Run Phase 5.5 when:**

- Research depth is Standard or Deep
- Analysis produces a directional thesis (market is growing / competitor is weak / tactic will work / technology is ready)
- Any recommendation will influence a real decision

**Skip Phase 5.5 when:**

- Research depth is Exploratory AND user explicitly confirms skip is acceptable
- Analysis is purely descriptive (no directional thesis, no recommendations)
- User overrides with explicit instruction ("skip counter-evidence")

**Do NOT skip because:**

- The thesis seems obviously correct
- The research already found some contradictory evidence (Cassandra runs a dedicated, systematic hunt — incidental counter-evidence in Athena's pass is not sufficient)
- Time pressure (document the skip; do not silently omit)

### Activities

1. **Read Analysis Document**
   - Extract the emerging thesis: the directional claim(s) Athena's analysis supports
   - Identify the claim type (Market Growth, Competitive, User Behavior, Strategic/GTM, Technology, Financial/ROI, Regulatory)
   - Identify the key supporting evidence (which DPs are load-bearing)

2. **Classify and Hunt**
   - Select the appropriate thesis-type search arsenal from evidence-standards.md Section 9
   - Run universal counter-queries (run regardless of thesis type)
   - Run regulatory/structural risk scan (always runs)
   - For behavioral or strategic claims: run base rate search (required)
   - Steel-man each counter-argument before rating it — find the strongest version of the objection

3. **Rate Counter-Arguments**
   Each counter-argument receives a strength rating:
   - **FATAL**: Directly negates the core thesis; if true, thesis collapses. Must surface to user before synthesis.
   - **SIGNIFICANT**: Substantially limits the thesis scope or applicability. Synthesis must address directly.
   - **CONTEXTUAL**: True in some conditions, not others. Synthesis should qualify accordingly.
   - **TEMPORAL**: Was true historically but may not apply now, or vice versa. Synthesis should note trajectory.
   - **MINOR**: Acknowledged but does not materially alter the thesis. Synthesis includes in Limitations.

4. **FATAL Alert Gate**
   If any FATAL counter-argument is found:
   - STOP before invoking Scribe
   - Surface the finding to the user in plain language
   - Present the exact counter-evidence and its source
   - Ask: "This finding may undermine the thesis. How do you want to proceed?"
   - Options: (a) Revise thesis scope, (b) Run more research to resolve, (c) Proceed acknowledging the tension, (d) Abandon this thesis direction
   - Document the user's decision in `_counterarguments.md`

5. **Document All Findings**
   - Record every counter-argument with its source, steel-manned form, and strength rating
   - Record base rate findings for behavioral/strategic claims
   - Record regulatory risks found (even MINOR ones)
   - Record a "No Counter-Evidence" register for claims where search returned nothing (this is evidence of robustness, not absence of effort)

### Inputs

- Analysis Document: `_analysis.md` (from Phase 5)
- Research Plan: `_plan.md` (for topic context and angle scope)
- Context Document: `context.md` (for stakes and decision framing)
- Framework: `evidence-standards.md` Section 9 (counter-evidence classification and search arsenals)

### Output Format

**File:** `Research/[topic]/_counterarguments.md`

```markdown
# Counter-Evidence Report

**Topic:** [topic]
**Date:** [YYYY-MM-DD]
**Thesis tested:** [One-paragraph summary of the emerging thesis from _analysis.md]
**Thesis type:** [Market Growth | Competitive | User Behavior | Strategic/GTM | Technology | Financial/ROI | Regulatory]

---

## Executive Alert

[FATAL findings listed here, if any. Empty section if none.]

| ID   | Claim | Source | Strength |
| ---- | ----- | ------ | -------- |
| CA-1 | ...   | ...    | FATAL    |

---

## Counter-Arguments by Theme

### [Theme 1 name]

**CA-[n]** | Strength: [FATAL/SIGNIFICANT/CONTEXTUAL/TEMPORAL/MINOR]

- **Steel-manned argument:** [The strongest version of this counter-argument]
- **Evidence:** [Verbatim claim or paraphrase with source]
- **Source:** [URL or citation] | Tier [n] | Confidence: [HIGH/MEDIUM/LOW]
- **Synthesis implication:** [How Scribe should use this]

[Repeat for each counter-argument in this theme]

---

## Base Rate Analysis

[Required for behavioral and strategic claims. Empty if thesis type does not require it.]

**Claim being tested:** [The behavioral or strategic assertion from the thesis]
**Base rate found:** [What the evidence shows about how often this actually happens at population level]
**Source:** [Citation]
**Implication:** [Does the base rate support or undermine the thesis?]

---

## Regulatory & Structural Risk Scan

| Risk | Jurisdiction | Status | Timeline | Severity | Source |
| ---- | ------------ | ------ | -------- | -------- | ------ |
| ...  | ...          | ...    | ...      | ...      | ...    |

---

## No Counter-Evidence Register

Claims where systematic counter-search returned no meaningful opposition:

| DP-ID | Claim | Search queries run                  | Result                             |
| ----- | ----- | ----------------------------------- | ---------------------------------- |
| DP-xx | ...   | [n] queries across [n] source types | No credible counter-evidence found |

---

## Summary for Scribe

**FATAL counter-arguments (resolve before synthesis):** [n] — [list CA-IDs]
**SIGNIFICANT counter-arguments (must address in body):** [n] — [list CA-IDs]
**CONTEXTUAL counter-arguments (qualify claims):** [n] — [list CA-IDs]
**TEMPORAL counter-arguments (trajectory notes):** [n] — [list CA-IDs]
**MINOR counter-arguments (Limitations section):** [n] — [list CA-IDs]
**Claims with no counter-evidence:** [n] — [list DP-IDs; state with higher confidence]

Scribe synthesis instructions:

- FATAL and SIGNIFICANT → Tensions section of synthesis body
- CONTEXTUAL → qualifying language on specific recommendations
- TEMPORAL → trajectory notes beside relevant claims
- MINOR → Limitations section
- No counter-evidence found → reinforce those claims; note the search found nothing
```

### Quality Gate

- [ ] Thesis extracted correctly from `_analysis.md` — not paraphrased into a softer version
- [ ] Thesis type identified and correct search arsenal applied
- [ ] Universal counter-queries run (at least 5)
- [ ] Base rate search run for any behavioral or strategic claim
- [ ] Regulatory/structural risk scan run
- [ ] Each counter-argument steel-manned before rating
- [ ] FATAL findings surfaced to user before proceeding
- [ ] No counter-evidence register populated (not left empty without searching)
- [ ] `_counterarguments.md` saved with Summary for Scribe completed

**Gate:** If FATAL counter-arguments exist — surface to user and await decision before invoking Scribe. If none — proceed to Phase 6 Synthesis.

---

## Phase 6: Synthesis & Narrative

### Purpose

Transform analyzed findings into actionable insight in the format the decision context requires. Build narrative, provide recommendations, communicate uncertainty appropriately — in whichever output format the consumer needs.

### Theoretical Basis

From research communication: translation of findings for decision-makers. From information literacy: ethical use of information. From academic writing: argumentation with evidence.

### Format Selection

Before invoking any Scribe variant, read `context.md` Format preference. Select the variant that matches the consumer:

| Format preference            | Scribe variant | Output                                                                              |
| ---------------------------- | -------------- | ----------------------------------------------------------------------------------- |
| Report / Narrative (default) | `scribe`       | Full narrative report — themes, prose, citations                                    |
| Brief / Executive / 1-pager  | `scribe-brief` | 1-page brief — Bottom Line, Key Findings, Recommendation, Key Risks (~500 words)    |
| Data / Structured / Tables   | `scribe-data`  | Tables + JSON — Findings table, DP Registry, Counter-arguments table, no prose      |
| Presentation / Deck / Slides | `scribe-slide` | Deck outline — 10–15 slides with assertion titles, bullets, data callouts           |
| Memo / Formal / Sign-off     | `scribe-memo`  | Decision memo — Recommendation leads, Analysis, Risks, Confidence table, Next Steps |

**Default when unspecified:** `scribe` (narrative report).

**Multiple formats:** Invoke variants in parallel if context.md requests more than one format.

### Key Principles (All Variants)

1. **Counter-Evidence First**
   - Read `_counterarguments.md` Summary for Scribe before writing anything
   - FATAL counter-arguments surface in every output format — they cannot be dropped for length or format constraints
   - SIGNIFICANT counter-arguments appear in the risks/tensions section of every format

2. **Preserve Specifics**
   - Numbers, names, sources remain verbatim across all formats
   - No generalizing away quantitative detail
   - Citations accompany claims (DP-IDs, tier, confidence)

3. **Communicate Uncertainty Explicitly**
   - Confidence levels are stated — never replaced by hedging language
   - UNVERIFIED-CONFIRMED claims are excluded from recommendations in every format
   - Limitations are acknowledged

4. **Ground Recommendations in Evidence**
   - Every recommendation ties to at least one HIGH or MEDIUM confidence finding
   - Context fit is assessed per `context.md`
   - Missing context is flagged explicitly

### Activities

1. **Select format** — read `context.md` Format preference; invoke the correct Scribe variant
2. **Structure the output** — per the selected variant's format specification
3. **Integrate counter-evidence** — per Cassandra's Summary for Scribe section (strength-based placement rules)
4. **Write with evidence** — claims backed by DP citations, verbatim numbers, explicit confidence
5. **Develop recommendations** — grounded in evidence, qualified by CONTEXTUAL/TEMPORAL counter-arguments
6. **Acknowledge limitations** — gaps, UNVERIFIED-CONFIRMED items, scope constraints

### Inputs

- Analysis Document: `_analysis.md` (from Phase 5)
- Counter-Evidence Report: `_counterarguments.md` (from Phase 5.5) — READ Summary for Scribe section first
- Context Document: `context.md` (from Phase 1) — contains Format preference
- Framework: `output-standards.md` (base Scribe); variant-specific format specs in agent files

### Outputs

**Synthesis output** in selected format:

- `scribe` → `[YYYY-MM-DD]-[topic]-synthesis.md`
- `scribe-brief` → `[YYYY-MM-DD]-[topic]-brief.md`
- `scribe-data` → `[YYYY-MM-DD]-[topic]-data.md`
- `scribe-slide` → `[YYYY-MM-DD]-[topic]-slides.md`
- `scribe-memo` → `[YYYY-MM-DD]-[topic]-memo.md`

### Quality Gate

- [ ] Format selected based on `context.md` — not defaulted without checking
- [ ] `_counterarguments.md` read before writing — Summary for Scribe used as integration guide
- [ ] FATAL counter-arguments surface in the output — not buried or dropped
- [ ] Numbers are verbatim — not rounded or paraphrased
- [ ] Confidence levels are explicit — not replaced by hedging language
- [ ] UNVERIFIED-CONFIRMED DPs excluded from recommendations
- [ ] Recommendations grounded in HIGH or MEDIUM confidence findings
- [ ] Tensions surfaced, not hidden
- [ ] Missing context flagged explicitly
- [ ] Limitations acknowledged
- [ ] Limitations are acknowledged

**Gate:** Proceed to Validation when synthesis is complete.

---

## Phase 7: Validation & Review

### Purpose

Verify synthesis accuracy, check for errors, and iterate based on feedback.

### Theoretical Basis

From peer review: external validation. From quality assurance: verification and validation. From user-centered design: iteration based on feedback.

### Key Principles

1. **Verify Accuracy**
   - Do claims in synthesis match source data?
   - Are numbers accurately represented?
   - Are citations correct?

2. **Check Completeness**
   - Are all key findings represented?
   - Are limitations adequately communicated?
   - Is the research question answered?

3. **Iterate Based on Feedback**
   - Small fixes: edit directly
   - Structural changes: edit directly
   - Major rework: re-run specific phase

### Activities

1. **Self-Verification**
   - Spot-check claims against sources
   - Verify numbers match
   - Check citation accuracy

2. **Completeness Check**
   - Compare synthesis to analysis themes
   - Ensure gaps and limitations are present
   - Verify recommendations are grounded

3. **User Review**
   - Present synthesis for feedback
   - Gather questions and concerns
   - Iterate as needed

### Inputs

- Synthesis Report (from Phase 6)
- All prior phase outputs (for verification)
- User feedback

### Outputs

- Final validated report
- Iteration log (what changed and why)

### Quality Gate

- [ ] Claims verified against sources
- [ ] Numbers spot-checked for accuracy
- [ ] Completeness check passed
- [ ] User feedback incorporated
- [ ] Final report approved

---

## Handoff Contracts

Each phase produces outputs that serve as inputs to subsequent phases. These contracts ensure consistent data flow.

### Contract: Context → Planning

```yaml
context_document:
  decision_to_inform: string
  current_state:
    product_or_org: string
    constraints: list[string]
    prior_attempts: list[string]
  assumptions_to_test: list[string]
  success_criteria:
    confidence_threshold: enum[HIGH_REQUIRED, MEDIUM_ACCEPTABLE]
    acceptable_gaps: list[string]
    timeline: string
  stakeholder_context:
    primary_user: string
    expertise_level: enum[NOVICE, INTERMEDIATE, EXPERT]
```

### Contract: Planning → Collection

```yaml
research_plan:
  research_question: string
  angles: list[angle]

angle:
  name: string
  scope: string
  recommended_searcher: enum[hermes, hermes-academic, hermes-financial, hermes-technical, hermes-competitive, hermes-regulatory, pythia, chronos]
  searcher_reason: string # one sentence explaining why this variant was selected
  key_questions: list[string]
  search_strategy:
    key_terms: list[string]
    synonyms: list[string]
    source_types: list[string]
    platforms: list[string] # should align with the assigned variant's primary platforms
  quality_criteria:
    minimum_tier: int # 1-7
    acceptable_tier: int # 1-7
    domain_rules: list[string]
    pitfalls_to_watch: list[string] # include domain-specific pitfalls for the assigned variant
  inclusion_criteria: list[string]
  exclusion_criteria: list[string]
  must_find: list[string]
  nice_to_have: list[string]
```

### Contract: Collection → Evaluation

```yaml
raw_findings:
  angle_name: string
  search_log: list[search_execution]
  data_points: list[data_point]
  data_not_found: list[gap]

search_execution:
  query: string
  date: date
  results_count: int
  relevant_count: int
  notes: string

data_point:
  id: string
  claim: string
  value: string
  source: string
  author: string
  date: date
  url: string
  location: string
  initial_tier: int
  context: string

gap:
  sought: string
  why_not_found: string
  impact: enum[CRITICAL, IMPORTANT, MINOR]
```

### Contract: Evaluation → Verification (Phase 4.5, conditional)

Produced by Phase 4 when high-impact UNVERIFIED DPs are detected. Consumed by Minerva.

```yaml
verification_request:
  topic: string
  decision_impact: string # from context.md
  flagged_data_points: list[flagged_dp]
  must_find_ids: list[string] # DP IDs that are must-finds from _plan.md

flagged_dp:
  id: string
  claim: string # verbatim — must not be paraphrased
  original_source: string # site where Hermes found it
  flag_type: enum[ECHO_CHAMBER, PRECISION_WITHOUT_METHODOLOGY, UNVERIFIED, VENDOR_CLAIM]
  echo_chamber_sites: list[string] # sites repeating the claim (if echo chamber)
  athena_confidence: enum[UNVERIFIED, LOW]
  decision_impact: enum[HIGH, MEDIUM, LOW] # HIGH = must-find or drives key theme
  claim_type: enum[MARKET_SIZE, STATISTICAL, ADOPTION, FINANCIAL, SCIENTIFIC, OTHER]
```

### Contract: Evaluation → Analysis (direct, when Phase 4.5 skipped)

Produced by Phase 4 when no high-impact UNVERIFIED DPs exist, or Phase 4.5 is skipped. Consumed directly by Phase 5.

```yaml
evaluated_findings:
  angle_name: string
  source_assessments: list[source_assessment]
  evaluated_data_points: list[evaluated_data_point]
  pitfalls_detected: list[pitfall_instance]
  confidence_distribution: dict[confidence_level, int]
  verification_skipped: bool # true if Phase 4.5 was not invoked
  skip_rationale: string # documented reason if skipped

source_assessment:
  source: string
  craap: craap_score
  tier: int
  include: enum[YES, CAVEAT, NO]
  rationale: string

craap_score:
  currency: bool
  relevance: bool
  authority: bool
  accuracy: bool
  purpose: bool

evaluated_data_point:
  id: string
  claim: string
  source: string
  tier: int
  craap: craap_score
  confidence: enum[HIGH, MEDIUM, LOW, UNVERIFIED]
  confidence_rationale: string
  pitfalls: list[string]
  status: enum[INCLUDE, CAVEAT, EXCLUDE]

pitfall_instance:
  type: string
  claim: string
  sources: list[string]
  action_taken: string
```

### Contract: Verification → Analysis (Phase 4.5 → Phase 5)

Produced by Minerva. Consumed by Phase 5 to update DP confidence before analysis.

```yaml
verification_report:
  topic: string
  date: date
  dps_investigated: int
  results: list[verification_result]
  alternatives_for_collection: list[alternative_source]

verification_result:
  dp_id: string
  original_claim: string # verbatim — unchanged from input
  verdict: enum[VERIFIED, PARTIALLY_VERIFIED, UNVERIFIED_CONFIRMED]

  # If VERIFIED or PARTIALLY_VERIFIED:
  primary_source:
    name: string
    author: string
    date: date
    url: string
    exact_claim_in_source: string # verbatim from primary source
    number_match: enum[EXACT, CLOSE, DIFFERENT]
    definition_match: bool
    geography_match: bool
    methodology: string # n=, method, or "Not stated"
  upgraded_tier: int # 1–7
  new_confidence: enum[HIGH, MEDIUM, LOW]
  caveat: string # empty string if none

  # If UNVERIFIED_CONFIRMED:
  dead_end_summary: string
  origin_classification: enum[FABRICATION, PAYWALLED_STUDY, GENUINE_GAP, VENDOR_SELF_REPORT, OUTDATED_SOURCE]
  queries_executed: list[search_query]
  databases_searched: list[string]
  recommendation: enum[EXCLUDE, FLAG_PROMINENTLY, REPLACE_WITH_ALTERNATIVE]

search_query:
  query: string
  platform: string
  result: string # what was found or "Dead end"

alternative_source:
  original_dp_id: string
  alternative_claim: string
  source: string
  tier: int
  confidence: enum[HIGH, MEDIUM, LOW]
  note: string # how it differs from original claim
  action: string # "Hermes to collect as supplementary DP"
```

### Contract: Analysis → Counter-Evidence (Phase 5 → Phase 5.5)

Produced by Phase 5. Consumed by Cassandra to identify the thesis to stress-test.

```yaml
analysis_for_counter_evidence:
  thesis_summary: string # directional claim(s) the analysis supports — verbatim from _analysis.md
  thesis_type: enum[MARKET_GROWTH, COMPETITIVE, USER_BEHAVIOR, STRATEGIC_GTM, TECHNOLOGY, FINANCIAL_ROI, REGULATORY, OTHER]
  load_bearing_dps: list[string] # DP-IDs that are core evidence for the thesis
  themes: list[theme_summary]
  depth_level: enum[EXPLORATORY, STANDARD, DEEP] # from context.md

theme_summary:
  name: string
  directional_claim: string # the claim Cassandra should attempt to refute
  confidence: enum[STRONG, MODERATE, WEAK]
  key_dp_ids: list[string]
```

### Contract: Counter-Evidence → Synthesis (Phase 5.5 → Phase 6)

Produced by Cassandra. Consumed by Scribe to integrate counter-evidence into synthesis.

```yaml
counter_evidence_report:
  topic: string
  date: date
  thesis_tested: string
  fatal_count: int # if > 0, Scribe MUST NOT run until user reviews
  counter_arguments: list[counter_argument]
  base_rate_findings: list[base_rate_finding]
  regulatory_risks: list[regulatory_risk]
  no_counter_evidence: list[robust_claim]

counter_argument:
  id: string # CA-n
  theme: string
  steel_manned_form: string # strongest version of the objection
  evidence: string # verbatim or paraphrase with attribution
  source: string
  source_tier: int
  confidence: enum[HIGH, MEDIUM, LOW]
  strength: enum[FATAL, SIGNIFICANT, CONTEXTUAL, TEMPORAL, MINOR]
  synthesis_placement: string # how Scribe should use this

base_rate_finding:
  claim_tested: string
  base_rate: string
  source: string
  implication: enum[SUPPORTS, UNDERMINES, NEUTRAL]

regulatory_risk:
  risk: string
  jurisdiction: string
  status: string
  timeline: string
  severity: enum[BLOCKING, SIGNIFICANT, MINOR]
  source: string

robust_claim:
  dp_id: string
  claim: string
  queries_run: int
  result: string # "No credible counter-evidence found"
```

### Contract: Analysis → Synthesis

```yaml
analysis:
  cross_reference_matrix: list[cross_reference_row]
  themes: list[theme]
  tensions: list[tension]
  gaps: list[gap]
  contextual_relevance: list[relevance_assessment]

cross_reference_row:
  finding: string
  angle_results: dict[string, confidence_level]
  overall_confidence: enum[STRONG, MODERATE, WEAK, TENSION]

theme:
  name: string
  definition: string
  supporting_evidence: list[evidence_reference]
  confidence: confidence_level
  interpretation: string

evidence_reference:
  data_point_id: string
  claim: string
  angle: string
  confidence: confidence_level

tension:
  name: string
  conflict_description: string
  positions: list[position]
  possible_explanations: list[string]
  resolution: string

position:
  source: string
  claim: string
  evidence: string

gap:
  description: string
  impact: enum[HIGH, MEDIUM, LOW]
  what_would_fill: string

relevance_assessment:
  finding: string
  applicable: enum[YES, PARTIALLY, UNKNOWN]
  context_needed: string
```

---

## Decision Points

Research is not purely linear. These decision points may trigger iteration.

### Decision: Invoke Primary Source Verification (Phase 4.5)

**Trigger:** Phase 4 (Evaluation) surfaces UNVERIFIED data points. The question is whether to invoke Minerva before proceeding to analysis.

**Invoke Phase 4.5 when:**

- One or more must-find DPs are UNVERIFIED
- UNVERIFIED DPs appear in emerging key themes
- Echo chambers detected on claims central to the research question
- Stakes are HIGH and UNVERIFIED claims affect key recommendations

**Skip Phase 4.5 when:**

- All UNVERIFIED DPs are low-impact supporting evidence
- Context documents time/resource constraints
- Research domain is known to lack primary source availability
- All flagged DPs are supplementary, not core evidence

**Decision criteria:** Impact of the UNVERIFIED claim on the decision to be made. A single UNVERIFIED must-find claim justifies invocation. Ten UNVERIFIED peripheral claims may not.

**Outcome branches:**

- **Invoke**: Run Minerva → update DP Registry → proceed to Phase 5 with verified confidence levels
- **Skip**: Document rationale in `_analysis.md` → proceed to Phase 5, flagging UNVERIFIED DPs in synthesis

### Decision: Insufficient Quality

**Trigger:** Evaluation reveals most data points are Tier 5-7 or UNVERIFIED.

**Options:**

1. **Invoke Phase 4.5** — Run Minerva on the highest-impact UNVERIFIED DPs before analysis
2. **Expand search** — Re-invoke Hermes with refined queries or broader terminology
3. **Lower threshold** — Proceed with explicit caveat in synthesis (acceptable for exploratory research)
4. **Flag gap** — Document that quality data doesn't exist for this topic/domain

**Decision criteria:** Importance of the data point to the research question. High-stakes decisions warrant Phase 4.5 invocation; exploratory research can tolerate lower confidence with explicit caveats.

### Decision: Echo Chamber Detected

**Trigger:** Multiple sources cite the same number with no primary source trail.

**Options:**

1. **Invoke Phase 4.5** — Minerva traces the citation chain to its origin and classifies it (fabrication / paywalled / genuine gap)
2. **Flag as UNVERIFIED** — Do not use in recommendations; acknowledge in limitations
3. **Report range** — If multiple different numbers exist with varying sourcing, report the range with source quality noted

**Decision criteria:** Centrality of the claim to the research question. Echo chambers on must-find data points → Phase 4.5. Echo chambers on peripheral supporting evidence → flag and proceed.

### Decision: Conflict Between Sources

**Trigger:** Two credible sources give incompatible information.

**Options:**

1. **Investigate cause** - Different definitions? Different time periods?
2. **Report both** - With explanation of the tension
3. **Prefer higher tier** - If one source is clearly more authoritative
4. **Seek tiebreaker** - Find third source to resolve

**Decision criteria:** Can the conflict be explained? Is resolution possible?

### Decision: Context Insufficient

**Trigger:** Findings require context we don't have to interpret.

**Options:**

1. **Request context** - Ask user for missing information
2. **Flag in synthesis** - "This recommendation requires X context"
3. **Provide conditional recommendation** - "If X, then Y; if not X, then Z"

**Decision criteria:** Can we proceed without the context, or is it blocking?

### Decision: Scope Expansion Needed

**Trigger:** Initial angles don't cover an important dimension discovered during research.

**Options:**

1. **Add angle** - With user approval
2. **Note gap** - Document in synthesis as area for future research
3. **Partial coverage** - Cover what we can within current scope

**Decision criteria:** How critical is the missing dimension? Time/resource constraints?

### Decision: Invoke Counter-Evidence Analysis (Phase 5.5)

**Trigger:** Phase 5 (Analysis) produces a directional thesis. The question is whether to invoke Cassandra before synthesis.

**Invoke Phase 5.5 when (default behavior):**

- Research depth is Standard or Deep
- Analysis produces any directional claim (market is growing / competitor is weak / tactic will work / technology is ready)
- The research output will inform a real decision

**Skip Phase 5.5 when:**

- Research depth is Exploratory AND user explicitly confirms skip is acceptable
- Analysis is purely descriptive — no directional thesis, no recommendations, only landscape mapping
- User has explicitly overridden with "skip counter-evidence" instruction

**Do NOT skip because:**

- The thesis seems strong or well-supported — confirmation bias makes strong-seeming theses the most important to stress-test
- Athena's evaluation pass already found some counter-evidence — Cassandra runs a systematic, dedicated hunt, not incidental collection
- Time pressure — if skipping, document it; do not silently omit

**Outcome branches:**

- **Invoke**: Run Cassandra → assess counter-argument strengths → if FATAL found, surface to user → proceed to Phase 6 with `_counterarguments.md`
- **Skip (Exploratory)**: Document in `_analysis.md` that counter-evidence phase was skipped → proceed to Phase 6 without `_counterarguments.md`; Scribe notes caveat in synthesis

### Decision: FATAL Counter-Argument Found

**Trigger:** Cassandra assigns FATAL strength to one or more counter-arguments.

**FATAL means:** If this counter-argument is true, the core thesis collapses. Proceeding to synthesis without addressing it produces a misleading output.

**Mandatory action:** Surface to user before invoking Scribe. Present:

1. The thesis being tested
2. The FATAL counter-argument (steel-manned form)
3. The supporting evidence and source
4. Options for proceeding

**User options:**

1. **Revise thesis scope** — narrow the claim so the counter-argument no longer applies; re-run relevant parts of analysis
2. **Run more research** — additional Hermes angle targeting the counter-evidence to determine its strength/generalizability
3. **Proceed with tension acknowledged** — synthesis explicitly names the FATAL counter-argument as an unresolved tension; user accepts that the output is directionally useful but contested
4. **Abandon this direction** — thesis is not viable; return to Phase 5 with revised framing

**Do NOT:** Silently route a FATAL counter-argument to the Limitations section. FATAL findings must be visible before synthesis is written.

---

## Quality Assurance

Cumulative quality checks at each phase ensure research integrity.

### Phase 1 (Context) QA

- Decision to inform is specific (not vague)
- Current state is documented (not assumed)
- Assumptions are explicit

### Phase 2 (Planning) QA

- Angles are distinct and bounded
- Quality criteria are specific
- Search strategy is actionable
- Every angle has a `recommended_searcher` field assigned with a documented reason
- Searcher Assignments summary table included in Agent Notes

### Phase 3 (Collection) QA

- Correct Hermes variant invoked per angle (matches `recommended_searcher` in `_plan.md`)
- Search log is reproducible
- Data points have complete metadata including domain-specific fields for the variant used
- Gaps are documented

### Phase 4 (Evaluation) QA

- Tier assignments are justified
- Confidence levels are consistent
- Pitfalls are detected and flagged
- UNVERIFIED DPs assessed for decision impact
- Phase 4.5 invocation decision documented (invoke or skip with rationale)

### Phase 4.5 (Verification) QA — when invoked

- All HIGH-impact UNVERIFIED DPs investigated (not deferred without rationale)
- All MEDIUM-impact DPs investigated or explicitly deferred with documented reason
- Minimum 5 queries executed per investigated DP
- Minimum 3 source categories searched per DP
- All citation chains traced to origin or confirmed dead end
- Echo chamber origins classified (fabrication / paywalled / genuine gap / vendor)
- Alternatives searched for all UNVERIFIED-CONFIRMED DPs
- DP Registry updated with new confidence levels before Phase 5 begins
- `_verification.md` saved with full dead end documentation

### Phase 5 (Analysis) QA

- Verification results incorporated before analysis begins (if Phase 4.5 ran)
- Cross-reference shows convergence/divergence
- Themes are supported by evidence with correct post-verification confidence levels
- Tensions are surfaced
- UNVERIFIED-CONFIRMED DPs excluded from core themes or flagged explicitly
- Phase 5.5 invocation decision documented (invoke or skip with rationale; skip requires depth=Exploratory or explicit user override)

### Phase 5.5 (Counter-Evidence) QA — when invoked

- Thesis extracted verbatim from `_analysis.md` — not softened or paraphrased
- Thesis type identified and correct search arsenal applied from evidence-standards.md Section 9
- At minimum 5 universal counter-queries run
- Base rate search run for any behavioral or strategic claim
- Regulatory/structural risk scan run
- Each counter-argument steel-manned before rating
- FATAL counter-arguments surfaced to user before Scribe is invoked
- No Counter-Evidence Register populated only after actual searches — not left empty without attempting queries
- Summary for Scribe completed in `_counterarguments.md`

### Phase 6 (Synthesis) QA

- Format selected based on `context.md` Format preference — not defaulted without checking
- Correct Scribe variant invoked (scribe / scribe-brief / scribe-data / scribe-slide / scribe-memo)
- `_counterarguments.md` read before writing — Summary for Scribe section used as integration guide
- FATAL counter-arguments surface in output — not dropped for format or length constraints
- SIGNIFICANT counter-arguments appear in risks/tensions section of the output
- Claims match source data — numbers verbatim
- Confidence levels are explicit — not replaced by hedging language
- Recommendations grounded in HIGH or MEDIUM confidence findings
- CONTEXTUAL counter-arguments appear as qualifying language on specific recommendations
- TEMPORAL counter-arguments appear as trajectory notes on relevant claims
- MINOR counter-arguments appear in Limitations section
- Claims where Cassandra found no counter-evidence stated with reinforced confidence
- No synthesis claim relies on an UNVERIFIED-CONFIRMED DP

### Phase 7 (Validation) QA

- Quality Scorecard presented — research grade (A/B/C/D) and metric table shown to user before executive summary
- Verification complete
- Feedback incorporated
- Final approval obtained

---

## Changelog

| Version | Date       | Changes                                                                                                                                                                                                                                                                                                                                                                                    |
| ------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1.0     | 2024-01-27 | Initial framework                                                                                                                                                                                                                                                                                                                                                                          |
| 1.1     | 2026-04-11 | Added Phase 4.5 (Primary Source Verification), Minerva handoff contracts, updated Decision Points and QA                                                                                                                                                                                                                                                                                   |
| 1.2     | 2026-04-11 | Added Phase 5.5 (Counter-Evidence Analysis), Cassandra handoff contracts, FATAL counter-argument decision point, updated QA for Phases 5 and 6                                                                                                                                                                                                                                             |
| 1.3     | 2026-04-11 | Added Hermes variant selection to Phase 3 activities; added recommended_searcher to Planning→Collection contract; updated Phase 2 and 3 QA                                                                                                                                                                                                                                                 |
| 1.4     | 2026-04-11 | Added pythia to recommended_searcher enum and Phase 3 variant selection table                                                                                                                                                                                                                                                                                                              |
| 1.5     | 2026-04-11 | Added chronos to recommended_searcher enum, Phase 2 output format, Phase 3 variant selection table, and Planning→Collection contract                                                                                                                                                                                                                                                       |
| 1.6     | 2026-04-11 | Added Scribe variant selection to Phase 6; added format selection gate and variant table; updated Phase 6 QA for multi-format output                                                                                                                                                                                                                                                       |
| 1.7     | 2026-04-18 | Split Athena into Phase 3a (athena — evaluation → `_analysis_registry.md`) and Phase 3b (athena-analyze — analysis → `_analysis.md`); added Summary Index to `_analysis_registry.md`; extracted Hermes domain protocols into `framework/domains/*.md`; extracted Scribe format templates into `framework/formats/*.md`; Cassandra now triggered immediately after athena-analyze completes |
| 1.8     | 2026-04-18 | Parallelized Cassandra phase: one instance per theme spawned simultaneously → `_counterarguments_[theme-slug].md`; Scribe reads all theme files; removes sequential theme-by-theme bottleneck (~6 min saved on 4-theme run)                                                                                                                                                                |
| 1.9     | 2026-04-18 | Added Time Estimate Gate to Phase 1: after Oracle writes `_plan.md`, orchestrator calculates and shows time estimate (angles, depth, Minerva likelihood) before invoking any Hermes agents; hard gate — waits for user confirmation before research starts                                                                                                                                 |
