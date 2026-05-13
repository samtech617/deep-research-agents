---
name: deep-research
description: Multi-agent deep research producing verified, actionable insights with source evaluation and confidence scoring. Use when asked to "research deeply", "investigate", "do comprehensive research", or when a topic needs multi-angle analysis with verified data.
---

# Deep Research Skill

Multi-agent research workflow producing verified, actionable insight.

**Core principle:** Accuracy over volume. Every claim needs a source. Judgment over procedures.

---

## Agents

This workflow uses **9 specialized agents**. They are defined in `.claude/agents/`:

| Agent              | Role                                                                                     | Model  | Tools                                                               | Invocation                                              |
| ------------------ | ---------------------------------------------------------------------------------------- | ------ | ------------------------------------------------------------------- | ------------------------------------------------------- |
| **Oracle**         | Decomposes topic into angles, sets quality criteria, assigns searcher + domain           | Sonnet | Read, Write                                                         | Always                                                  |
| **Hermes**         | All-domain searcher — general, academic, financial, technical, competitive, regulatory   | Sonnet | Read, WebSearch, WebFetch, Write, Firecrawl (search/scrape/extract) | One instance per angle; domain set in task prompt       |
| **Pythia**         | Expert signal extractor — practitioners, conferences, podcasts, forums                   | Sonnet | Read, WebSearch, WebFetch, Write, Firecrawl search                  | When angle needs practitioner knowledge                 |
| **Chronos**        | Temporal analyst — timelines, trend validation, adoption curves, historical trajectories | Sonnet | Read, WebSearch, WebFetch, Write, Firecrawl search                  | When angle needs temporal context                       |
| **Athena**         | Phase 1 — Evaluates (CRAAP, confidence, pitfalls); builds Data Point Registry            | Sonnet | Read, Write                                                         | Always; writes `_analysis_registry.md`                  |
| **Athena-Analyze** | Phase 2 — Analyzes patterns, tensions, themes across evaluated DPs                       | Sonnet | Read, Write                                                         | Always, immediately after Athena; writes `_analysis.md` |
| **Minerva**        | Forensic primary source hunter — traces UNVERIFIED claims to their origin                | Sonnet | Read, WebSearch, WebFetch, Write, Firecrawl scrape                  | Conditional                                             |
| **Cassandra**      | Devil's advocate — hunts evidence that contradicts the emerging thesis                   | Sonnet | Read, WebSearch, WebFetch, Write, Firecrawl search                  | Default-on; trigger immediately after Athena-Analyze    |
| **Scribe**         | Writes final output in any format: narrative, brief, data, slides, or memo               | Opus   | Read, Write                                                         | Always; format from context.md                          |

**Hermes is one agent, six domains.** Oracle assigns a domain (`general`, `academic`, `financial`, `technical`, `competitive`, `regulatory`) per angle. The domain activates the appropriate source hierarchy, query patterns, metadata fields, and pitfall checklist inside Hermes. Spawn one Hermes instance per angle — they run in parallel regardless of domain.

**Pythia and Chronos** are separate agents (not Hermes domains) because they require fundamentally different search surfaces and output structures. Pythia = practitioner signal extraction. Chronos = temporal analysis with dated timelines.

**Minerva is conditional:** Invoked only when Athena surfaces high-impact UNVERIFIED data points. See [Phase 2.5: Verification](#phase-25-verification-conditional) for the decision gate.

**Cassandra is default-on:** Runs after Athena and before Scribe for Standard and Deep depth levels. May be skipped for pure exploratory research. See [Phase 3.5: Counter-Evidence](#phase-35-counter-evidence) for details.

**Scribe handles all output formats.** Format is selected from `context.md` Format preference field. Options: `narrative` (default full report), `brief` (1-page executive brief), `data` (tables + JSON), `slides` (deck outline), `memo` (formal decision memo). All formats enforce the same evidence integrity rules. See [Phase 4: Synthesis](#phase-4-synthesis) for the selection gate.

---

## Standard Agent Context

**Every agent invocation must include this context block.** This ensures all agents have consistent temporal awareness and research context.

### Context Block Template

```
RESEARCH CONTEXT:
- Current date: [YYYY-MM-DD]
- Topic: [topic-slug]
- Research folder: Research/[topic]/
- Decision: [One-line summary from context.md]

TEMPORAL GUIDANCE:
- "Recent" means: [current-year - 1] to [current-year] (e.g., 2025-2026)
- Prefer data from: [current-year - 1] and [current-year]
- Flag as potentially outdated: Pre-[current-year - 2] data
- Include year in search queries to improve relevance

TOPIC TYPE: [Inferred type - see below]
EXPECTED DATA AVAILABILITY: [Based on topic type]
```

### Topic Type Inference

During context gathering, infer the topic type to set realistic expectations:

| Topic Type                   | Examples                              | Tier 1-3 Likely? | Primary Sources                       | Set Expectation                      |
| ---------------------------- | ------------------------------------- | ---------------- | ------------------------------------- | ------------------------------------ |
| **Public company data**      | Revenue, financials, headcount        | YES              | SEC filings, earnings, annual reports | High confidence achievable           |
| **Major tech markets**       | Cloud, AI, cybersecurity              | YES              | Gartner, Forrester, IDC reports       | High confidence achievable           |
| **Niche software markets**   | Live polling, specific SaaS verticals | RARELY           | Aggregators, trade publications       | Expect Tier 5-6, report ranges       |
| **Competitive intelligence** | Pricing, features, positioning        | YES              | Official websites, product pages      | High confidence from primary sources |
| **User behavior/needs**      | Pain points, preferences, adoption    | SOMETIMES        | Academic research, surveys, reviews   | Mix of tiers, triangulate            |
| **GTM/marketing tactics**    | Channels, CAC, conversion rates       | RARELY           | Practitioner blogs, case studies      | Expect Tier 5-6, look for patterns   |
| **Technical architecture**   | How things work, implementations      | SOMETIMES        | Documentation, papers, posts          | Varies by topic maturity             |

### Setting Expectations

After identifying topic type, inform the user:

**For niche/tactical topics:**

> "For [topic type], Tier 1-3 research firm data is typically not publicly available. This research will synthesize available sources with appropriate confidence caveats. [Specific area] will likely have higher confidence (official sources available). Is this acceptable?"

**For well-covered topics:**

> "For [topic type], analyst reports and primary sources are likely available. We should be able to achieve high confidence on key claims."

This sets realistic expectations WITHOUT asking "what confidence do you need?" - everyone wants comprehensive research, but they should know what's achievable.

---

## Orchestration Flow

```
┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│  PHASE 0    PHASE 1    PHASE 2       PHASE 2.5 *  PHASE 3a     PHASE 3b          PHASE 3.5 **   PHASE 4         │
│  Context → Planning → Research    → Verification→ Evaluation → Analysis       → Counter-     → Synthesis        │
│  (Direct)  (Oracle)   (Hermes ×N)   (Minerva)     (Athena)     (Athena-Analyze)  Evidence       (Scribe)        │
│                                                                                   (Cassandra)                    │
│  * Phase 2.5 CONDITIONAL: only runs when Athena evaluation finds high-impact UNVERIFIED DPs                     │
│  ** Phase 3.5 DEFAULT-ON: trigger immediately after Athena-Analyze; skippable for Exploratory only              │
│                                                                                                                  │
│                                                                                   PHASE 5                        │
│                                                                               →   Review                         │
│                                                                                   (Direct)                       │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Athena** (Phase 3a) handles evaluation only — CRAAP, confidence, pitfalls, Data Point Registry → `_analysis_registry.md`.

**Athena-Analyze** (Phase 3b) reads the compact registry (not raw files) and performs cross-reference, pattern, tension, and theme analysis → `_analysis.md`. Keeping these two calls separate reduces Athena-Analyze's context load by 60-70%.

**Minerva** is inserted between Athena's evaluation and Athena-Analyze when needed — prevents fabricated data from propagating into analysis.

**Cassandra** is triggered immediately when `_analysis.md` is written — no delay between Athena-Analyze completing and Cassandra starting.

---

## Folder Structure

All research outputs are saved to `Research/[topic]/`:

```
Research/[topic]/
├── context.md                          # Phase 0:   User context
├── _plan.md                            # Phase 1:   Oracle output
├── _raw/                               # Phase 2:   Hermes outputs
│   ├── 01-[angle-slug].md
│   ├── 02-[angle-slug].md
│   └── ...
├── _verification.md                    # Phase 2.5: Minerva output (conditional)
├── _analysis_registry.md               # Phase 3a:  Athena output (evaluation + DP Registry)
├── _analysis.md                        # Phase 3b:  Athena-Analyze output (patterns + themes)
├── _counterarguments_[theme-slug].md  # Phase 3.5: Cassandra output (one file per theme, parallel)
├── [YYYY-MM-DD]-[topic]-synthesis.md  # Phase 4:   Scribe output (narrative report)
├── [YYYY-MM-DD]-[topic]-brief.md      # Phase 4:   Scribe Brief output (1-page executive brief)
├── [YYYY-MM-DD]-[topic]-data.md       # Phase 4:   Scribe Data output (tables + JSON)
├── [YYYY-MM-DD]-[topic]-slides.md     # Phase 4:   Scribe Slide output (deck outline)
└── [YYYY-MM-DD]-[topic]-memo.md       # Phase 4:   Scribe Memo output (decision memo)
```

Only the Scribe variant(s) matching the format preference from `context.md` are created. Multiple outputs may exist if multiple formats were requested.

`_verification.md` is only created when Minerva is invoked.

`_counterarguments.md` is created for Standard and Deep depth levels. Its absence for Exploratory research is expected and must be documented in context.md.

---

## Phase 0: Context Gathering

**Actor:** You (orchestrator, direct conversation)

**Purpose:** Understand what we're researching FOR before any external research.

**Why this matters:** If context is wrong or incomplete, every agent downstream operates on flawed premises. Garbage in, garbage out. This phase requires the same rigor as the research itself.

---

### The Five Dimensions of Context

#### Dimension 1: DECISION

**Why it matters:** Research without a clear decision is just information gathering. The decision shapes what's relevant, what depth is needed, and what recommendations are useful.

**Questions to ask:**

| Question                                                    | Why It Matters                              |
| ----------------------------------------------------------- | ------------------------------------------- |
| What specific decision will be made based on this research? | Focuses the research on actionable outcomes |
| Who is the decision maker?                                  | Affects framing, depth, and format          |
| What options are being considered?                          | Helps structure comparative analysis        |
| What's the timeline for the decision?                       | Determines acceptable research depth        |
| What's at stake? (Investment, reversibility, risk)          | Sets the confidence bar                     |

**Red flags to probe:**

- "I just want to learn about X" → Push for the underlying decision
- "We're exploring options" → What would make you choose one over another?
- Vague timeline → When does this need to be decided? What's driving that?

**Example good vs weak:**
| Weak | Strong |
|------|--------|
| "Research the polling market" | "Decide whether to enter the enterprise polling market in Q2" |
| "Learn about competitors" | "Choose which 2 competitors to position against for launch" |

---

#### Dimension 2: CURRENT STATE

**Why it matters:** Recommendations must fit reality. Without knowing what exists, agents will suggest things that are impossible, redundant, or misaligned.

**Questions to ask:**

| Question                                             | Why It Matters                   |
| ---------------------------------------------------- | -------------------------------- |
| What exists today? (Product, service, offering)      | Baseline for what's possible     |
| Who is your current audience? How many?              | Calibrates market size relevance |
| What resources are available? (Budget, team, skills) | Constrains recommendations       |
| What technical/operational capabilities exist?       | Determines feasibility           |
| What's been tried before? What worked/failed?        | Avoids repeating past mistakes   |

**Red flags to probe:**

- "We're pre-launch" → What's built? What's your runway?
- "Small team" → How small? What skills?
- "Limited budget" → What's the actual range?

**Example good vs weak:**
| Weak | Strong |
|------|--------|
| "We're a startup" | "Pre-revenue, 2 founders, $50K runway, MVP with 100 beta users" |
| "We have some traction" | "500 WAU, 10% week-over-week growth, $0 revenue, enterprise waitlist of 12" |

---

#### Dimension 3: KNOWLEDGE GAP

**Why it matters:** Don't research what you already know. Focus agents on actual unknowns. Surface assumptions that might be wrong.

**Questions to ask:**

| Question                                         | Why It Matters                     |
| ------------------------------------------------ | ---------------------------------- |
| What do you already know about this topic?       | Avoids redundant research          |
| What do you _think_ you know but aren't certain? | Identifies assumptions to validate |
| What would change your mind about the decision?  | Focuses on pivotal unknowns        |
| What's the cost of being wrong?                  | Determines required confidence     |
| What have you already researched?                | Avoids duplication                 |

**Red flags to probe:**

- "I don't know anything" → You must have some hypotheses. What are they?
- Stated "facts" without sources → Where did that come from? Should we verify?
- Strong opinions presented as questions → Are you looking to validate or actually learn?

**Example good vs weak:**
| Weak | Strong |
|------|--------|
| "I need to understand the market" | "I think TAM is ~$500M but that's from a blog post. I assume enterprise buyers care about security but don't have data." |
| "Research competitors" | "I know Mentimeter and Slido exist. I assume they're focused on large events. I don't know their enterprise positioning or pricing." |

---

#### Dimension 4: CONSTRAINTS

**Why it matters:** Constraints bound the research. Ignoring them produces recommendations that can't be acted on.

**Questions to ask:**

| Question                                            | Why It Matters              |
| --------------------------------------------------- | --------------------------- |
| When does this research need to be complete?        | Determines depth possible   |
| What's explicitly OUT of scope?                     | Prevents wasted effort      |
| What can't we research? (Proprietary, inaccessible) | Sets realistic expectations |
| What depth is needed? (Overview / Standard / Deep)  | Calibrates effort           |
| Any sensitive topics to avoid?                      | Prevents problematic areas  |

**Red flags to probe:**

- "As soon as possible" → What's the actual deadline?
- "Everything is relevant" → What would you cut if you had to?
- No constraints stated → There are always constraints. What are yours?

**Depth levels:**
| Level | Description | Data Points | Use When |
|-------|-------------|-------------|----------|
| Overview | Quick scan, key facts | 5-10 per angle | Exploratory, low stakes |
| Standard | Thorough coverage | 10-15 per angle | Most decisions |
| Deep | Comprehensive, verify everything | 20+ per angle | High stakes, strategic |

---

#### Dimension 5: SUCCESS CRITERIA

**Why it matters:** Without success criteria, you can't know when research is "done" or "good enough."

**Questions to ask:**

| Question                                    | Why It Matters          |
| ------------------------------------------- | ----------------------- |
| What confidence level is required?          | Sets evidence standards |
| What would make this research "successful"? | Defines done            |
| What format is most useful?                 | Shapes output           |
| Who else will see this?                     | Affects framing         |
| What questions MUST be answered?            | Prioritizes effort      |

**Confidence requirements:**
| Decision Type | Confidence Needed | Evidence Standard |
|---------------|-------------------|-------------------|
| Strategic (major investment, hard to reverse) | HIGH required | Tier 1-3 sources, multiple corroboration |
| Tactical (smaller bets, reversible) | MEDIUM acceptable | Tier 3-5 sources acceptable |
| Exploratory (learning, no immediate decision) | LOW acceptable | Tier 4-6 acceptable |

**Red flags to probe:**

- "Just give me everything" → What's most important? What can you live without?
- No clear success criteria → How will you know if the research helped?

---

### Context Gathering Process

**Step 1: Initial scan**
Listen to the user's initial request. Identify which dimensions are already clear vs. need probing.

**Step 2: Structured inquiry**
Work through each dimension. Don't ask all questions - focus on gaps and red flags.

**Step 3: Reflect back**
Summarize what you've learned. Let the user correct misunderstandings.

**Step 4: Identify assumptions**
Explicitly state assumptions that emerged. These become things to validate or test.

**Step 5: Confirm and document**
Write context.md and get user confirmation before proceeding.

---

### Handling Incomplete Context

| Situation                    | Action                                                                                               |
| ---------------------------- | ---------------------------------------------------------------------------------------------------- |
| User doesn't know the answer | Note as "Unknown - to be determined" in context                                                      |
| User gives vague answer      | Probe with "Can you be more specific about X?"                                                       |
| User resists questions       | Explain why it matters: "This helps agents avoid [specific failure mode]"                            |
| Contradictions emerge        | Surface them: "Earlier you said X, but now Y. Which is accurate?"                                    |
| User wants to skip context   | Explain the risk: "Without this, research may miss the mark. 5 more minutes now saves rework later." |

---

### Context Document Format

Write to `Research/[topic]/context.md`:

```markdown
# Research Context: [Topic]

**Date**: [YYYY-MM-DD]
**Research Goal**: [Specific, actionable goal]

---

## 1. Decision

**Decision to make**: [Specific decision]
**Decision maker**: [Who]
**Options being considered**: [List]
**Timeline**: [When decision needed]
**Stakes**: [What's at risk, reversibility]

---

## 2. Current State

**Product/Offering**: [What exists today]
**Audience**: [Who, how many]
**Resources**: [Budget range, team size, skills]
**Technical capabilities**: [What's possible]
**History**: [What's been tried, results]

---

## 3. Knowledge Gap

**Already known**:

- [Fact 1]
- [Fact 2]

**Assumptions to test**:

- [Assumption 1]: [Why it might be wrong]
- [Assumption 2]: [Why it might be wrong]

**Key unknowns**:

- [What we need to learn]
- [What would change the decision]

**Cost of being wrong**: [Impact]

---

## 4. Constraints

**Timeline**: [Deadline]
**Out of scope**: [What to exclude]
**Inaccessible**: [What we can't research]
**Depth level**: [Overview / Standard / Deep]
**Sensitivities**: [Topics to handle carefully]

---

## 5. Success Criteria

**Confidence required**: [HIGH / MEDIUM / LOW]
**Must-answer questions**:

1. [Critical question]
2. [Critical question]

**Format preference**: [Report / Data / Recommendations]
**Audience**: [Who will see this]

---

## Notes for Agents

[Specific instructions based on context that agents should know]

- [e.g., "Company is pre-revenue - ignore revenue benchmarks"]
- [e.g., "Focus on North American market only"]
- [e.g., "Founder has technical background - can handle technical depth"]
- [e.g., "Verify the $500M TAM assumption - may be wrong"]
```

---

### Gate

**User confirms context is accurate before proceeding.**

Present summary:

```
Here's what I understand:

**Decision**: [Summary]
**Current state**: [Summary]
**Key unknowns**: [Summary]
**Constraints**: [Summary]
**Success criteria**: [Summary]

Is this accurate? Anything to add or correct?
```

Only proceed when user confirms.

---

## Phase 1: Planning

**Actor:** Oracle agent

**Purpose:** Decompose topic into bounded, searchable angles with quality criteria.

### Invocation

```
Use the oracle agent to create a research plan.

Inputs:
- Research goal: [GOAL from user]
- Context document: Research/[topic]/context.md
- Framework location: _skills/deep-research/framework/

Output location: Research/[topic]/_plan.md
```

### What Oracle Does

1. Reads context document
2. Reads framework/evidence-standards.md for quality criteria
3. Decomposes topic into 3-5 distinct angles
4. Sets search strategy and quality criteria per angle
5. Writes research plan to `_plan.md`

### Gate

**Present plan summary AND time estimate to user. Wait for explicit confirmation before invoking any Hermes agents.**

After Oracle writes `_plan.md`, calculate the time estimate using this formula:

| Depth       | Formula                                                                                       | Typical total |
| ----------- | --------------------------------------------------------------------------------------------- | ------------- |
| Exploratory | Hermes (5) + Athena eval (3) + Scribe (3.5)                                                   | **~12 min**   |
| Standard    | Hermes (5) + Athena eval (3) + Athena-Analyze (2.5) + Cassandra parallel (3.5) + Scribe (3.5) | **~18 min**   |
| Deep        | Standard + Minerva gate likely (+4)                                                           | **~22 min**   |

Estimated themes = `min(floor(angles × 0.7), 5)` — used to describe Cassandra parallelism, not affect timing (all parallel).

Minerva likelihood: HIGH if topic involves niche statistics, academic claims, or financial figures; LOW for general market/strategic topics.

```
📋 Research Plan Ready — [Topic]

Angles: [N]  |  Depth: [Exploratory / Standard / Deep]  |  Est. themes: ~[M]
Minerva (source verification): [likely / unlikely] for this topic type

Estimated time: ~[X] minutes
  Hermes ×[N] parallel    ~5 min
  Athena eval             ~3 min
  Athena-Analyze          ~2.5 min   ← omit if Exploratory
  Cassandra ×[M] parallel ~3.5 min   ← omit if Exploratory
  Scribe                  ~3.5 min

Angles:
1. [Angle Name] — [searcher: hermes/pythia/chronos] [domain if hermes]
2. [Angle Name] — [searcher]
3. [Angle Name] — [searcher]

Proceed? (yes to start · Exploratory for ~12 min · Deep for ~22 min · cancel to stop)
```

Do not invoke Hermes until the user replies.

---

## Phase 2: Research

**Actor:** Hermes variant agent (one per angle, parallel) — variant selected by Oracle per angle

**Purpose:** Execute queries and collect raw data for each angle using the domain-specialist searcher best suited to that angle's evidence requirements.

### Variant Selection

Oracle assigns a `Recommended Searcher` to each angle in `_plan.md`. The orchestrator uses that assignment when invoking the agents.

| Searcher                       | Use when the angle requires...                                                         |
| ------------------------------ | -------------------------------------------------------------------------------------- |
| `hermes (domain: general)`     | General market trends, use cases, macro overview, user behavior (general web)          |
| `hermes (domain: academic)`    | Peer-reviewed studies, survey methodology, academic consensus, statistical evidence    |
| `hermes (domain: financial)`   | Company revenue, SEC filings, funding, unit economics, financial benchmarking          |
| `hermes (domain: technical)`   | APIs, benchmarks, GitHub repos, security/CVEs, architecture specs, developer adoption  |
| `hermes (domain: competitive)` | Competitor pricing, G2/Capterra reviews, positioning, job postings, feature comparison |
| `hermes (domain: regulatory)`  | Regulations, enforcement actions, compliance scope, pending legislation, licensing     |
| `pythia`                       | Expert practitioner opinions, conference signals, podcast candor, emerging consensus   |
| `chronos`                      | Temporal trajectory, trend validation, adoption curves, competitive entry/exit history |

### Invocation (Parallel)

Read `_plan.md` for the `Recommended Searcher` per angle. Include the `domain:` in the task prompt — Hermes reads it to activate the right protocol.

```
Use the hermes agent to research angle [N]: [Angle Name].
Domain: [general / academic / financial / technical / competitive / regulatory]

RESEARCH CONTEXT:
- Current date: [YYYY-MM-DD]
- Topic: [topic-slug]
- Research folder: Research/[topic]/
- Decision: [One-line summary]

TEMPORAL GUIDANCE:
- "Recent" means: [year-1] to [year]
- Include year in queries (e.g., "market size 2024 2025")
- Flag pre-[year-2] data as potentially outdated

Inputs:
- Research plan: Research/[topic]/_plan.md
- Assigned angle: [Angle Name]
- Context: Research/[topic]/context.md
- Framework: _skills/deep-research/framework/

Output location: Research/[topic]/_raw/[NN]-[angle-slug].md
```

For Pythia and Chronos, replace `hermes agent` with `pythia agent` or `chronos agent` and omit the `Domain:` line.

**Spawn all collection agents in parallel** — they are independent regardless of domain.

> **Optional — claude-flow swarm coordination:** If the `claude-flow` MCP server is available (`mcp__claude-flow__*`), use `mcp__claude-flow__spawn_swarm` with `topology=hierarchical` to coordinate parallel Hermes instances. This adds automatic retry on agent failure and 2–4× faster parallel coordination via WASM-accelerated spawning. Falls back to direct Agent spawning if `claude-flow` is not configured. Do NOT route raw research data through claude-flow's vector memory — file-based handoffs (`_raw/` → Athena) are correct for this workflow.

**Example — a 6-angle research plan:**

```
Angle 1 (Market Size)        → hermes (domain: general)      (general web research)
Angle 2 (Academic Evidence)  → hermes (domain: academic)     (Scholar/PubMed/arXiv)
Angle 3 (Competitor Intel)   → hermes (domain: competitive)  (G2, pricing, job postings)
Angle 4 (Regulatory Risk)    → hermes (domain: regulatory)   (enforcement, legislation)
Angle 5 (Practitioner Views) → pythia                        (LinkedIn, conferences, podcasts)
Angle 6 (Growth Trajectory)  → chronos                       (dated market data, inflection points)
```

### Shared Search Principles (All Agents)

**Query the TOPIC, not the SOURCE:**

| Wrong (source-biased)           | Right (topic-focused)                            |
| ------------------------------- | ------------------------------------------------ |
| "Gartner live polling market"   | "live polling software market size 2024 2025"    |
| "Forrester audience engagement" | "audience engagement platform TAM analysis"      |
| "IDC interactive presentation"  | "interactive presentation market revenue growth" |

**Vary terminology for breadth** — same concept has multiple names; search all of them.

**Tag sources AFTER finding them** — do not pre-filter by source reputation; let Athena evaluate.

**Broaden when needed** — start narrow, widen terminology if results are sparse; document broadening.

### What Each Domain Adds to Hermes

Each domain inherits all base Hermes rules (verbatim quotes, full metadata, no interpretation, document gaps, log queries) and adds:

| Domain           | Domain-specific additions                                                                                                                                                            |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `academic`       | Searches Scholar/PubMed/arXiv; extracts study type, n=, peer-review status, replication status; flags predatory journals and publication bias                                        |
| `financial`      | Searches SEC EDGAR first; tags GAAP vs non-GAAP; records fiscal period, currency; flags guidance vs actuals                                                                          |
| `technical`      | Checks official docs + GitHub; tags version, benchmark methodology, CVEs; flags vendor benchmarks without methodology                                                                |
| `competitive`    | Captures pricing with date stamp; extracts review volume alongside rating; searches job postings; flags solicited reviews                                                            |
| `regulatory`     | Searches official government databases; records status (proposed/enacted), jurisdiction, effective date; flags proposed-as-enacted confusion                                         |
| `pythia` (sep.)  | Searches LinkedIn, conferences, podcasts, Substacks, HN, GitHub discussions; credentials every expert; builds Emerging Consensus Register; flags vendor/consultant incentives        |
| `chronos` (sep.) | Extracts dated data points across multiple time periods; assembles structured timelines; builds Inflection Points Register; records Data Year ≠ Publication Year; flags CAGR effects |

### Gate

**All Hermes agents complete before proceeding.**

---

## Phase 2.5: Verification (Conditional)

**Actor:** Minerva agent

**Purpose:** Forensically trace high-impact UNVERIFIED data points to their primary source — or confirm they are fabricated/inaccessible with receipts.

**This phase is CONDITIONAL.** The orchestrator evaluates whether to invoke Minerva after Athena's evaluation pass surfaces its DP Registry.

---

### Orchestrator Decision Gate

After Athena completes **Phase 1 (Evaluation only — do NOT proceed to analysis yet)**, review `_analysis.md` for:

**Invoke Minerva if ANY of these are true:**

- One or more must-find DPs (listed in `_plan.md`) are flagged UNVERIFIED
- UNVERIFIED DPs appear in Athena's emerging key themes or would affect recommendations
- Echo chambers are detected on claims central to the research question
- The stakes are HIGH (from `context.md`) and UNVERIFIED claims affect decisions

**Skip Minerva if ALL of these are true:**

- All UNVERIFIED DPs are low-impact supporting evidence
- `context.md` states time constraints that preclude deep verification
- The research domain is documented as having no primary source availability
- All flagged DPs are already marked as supplementary, not core evidence

Present decision to user:

```
Athena's evaluation found [N] UNVERIFIED data points.

[X] are must-find items or affect key themes:
- DP-00X: "[claim]" — [why it matters]
- DP-00Y: "[claim]" — [why it matters]

Should I invoke Minerva to hunt for primary sources before analysis?
This adds depth but takes additional time.

[Yes — run Minerva] / [No — proceed with current confidence levels]
```

---

### Invocation

```
Use the minerva agent to verify flagged data points.

RESEARCH CONTEXT:
- Current date: [YYYY-MM-DD]
- Topic: [topic-slug]
- Research folder: Research/[topic]/
- Decision: [One-line summary]

Inputs:
- Flagged DPs: Research/[topic]/_analysis.md (UNVERIFIED / echo chamber DPs)
- Research plan: Research/[topic]/_plan.md (must-find status of each DP)
- Context: Research/[topic]/context.md (stakes and impact)
- Framework: _skills/deep-research/framework/evidence-standards.md

Flagged DPs to investigate (priority order):
1. DP-[ID]: "[verbatim claim]" — [Athena's flag type] — [Impact: HIGH/MEDIUM]
2. DP-[ID]: "[verbatim claim]" — [Athena's flag type] — [Impact: HIGH/MEDIUM]
[List all high and medium impact flagged DPs]

Output location: Research/[topic]/_verification.md
```

### What Minerva Does

1. Reads flagged DPs from `_analysis.md` and `_plan.md` for impact assessment
2. Prioritizes DPs by decision impact (must-finds first)
3. For each flagged DP:
   - Maps the citation chain and finds the oldest instance
   - Executes targeted primary source searches (minimum 5 queries per DP, 3+ source categories)
   - Renders verdict: VERIFIED / PARTIALLY VERIFIED / UNVERIFIED-CONFIRMED
   - Documents every dead end with origin classification
   - Searches for alternative sources when primary cannot be found
4. Writes full verification report to `_verification.md`
5. Provides confidence upgrade/downgrade recommendations for Athena

### Gate

**Minerva completes. Orchestrator passes `_verification.md` to Athena with instructions to update the DP Registry before proceeding to analysis.**

---

## Phase 3a: Evaluation

**Actor:** Athena agent

**Purpose:** Evaluate data quality for every collected data point. Build the Data Point Registry and Summary Index. Output `_analysis_registry.md` for Athena-Analyze to consume.

Athena reads all raw files and produces the authoritative evaluated registry. It does NOT perform cross-reference or theme analysis — that is Athena-Analyze's job.

---

### Invocation (Standard — no Minerva)

```
Use the athena agent to evaluate the research findings.

RESEARCH CONTEXT:
- Current date: [YYYY-MM-DD]
- Topic: [topic-slug]
- Research folder: Research/[topic]/
- Decision: [One-line summary]

Inputs:
- Raw findings: Research/[topic]/_raw/*.md (all Hermes outputs)
- Research plan: Research/[topic]/_plan.md (quality criteria)
- Context: Research/[topic]/context.md
- Framework: _skills/deep-research/framework/

Output location: Research/[topic]/_analysis_registry.md
```

### Invocation (With Minerva results)

```
Use the athena agent to evaluate the research findings.
Minerva has completed verification — read _verification.md first and update
DP confidence levels before building the registry.

RESEARCH CONTEXT:
- Current date: [YYYY-MM-DD]
- Topic: [topic-slug]
- Research folder: Research/[topic]/
- Decision: [One-line summary]

Inputs:
- Raw findings: Research/[topic]/_raw/*.md (all Hermes outputs)
- Verification results: Research/[topic]/_verification.md (Minerva output — READ THIS FIRST)
- Research plan: Research/[topic]/_plan.md (quality criteria)
- Context: Research/[topic]/context.md
- Framework: _skills/deep-research/framework/

Instructions:
1. Read _verification.md first
2. Update DP confidence levels per Minerva's recommendations
3. Re-evaluate any DPs that depended on now-UNVERIFIED-CONFIRMED claims
4. If Minerva surfaced alternative sources, add them as new DPs

Output location: Research/[topic]/_analysis_registry.md
```

### What Athena Does

1. Reads all raw findings from Hermes
2. Reads `_verification.md` if it exists — applies confidence updates
3. Verifies verbatim claims are preserved
4. Checks scope consistency (geographic, temporal, definitional)
5. Applies CRAAP to each source
6. Assigns confidence levels with rationale
7. Detects pitfalls (echo chambers, vendor marketing, etc.)
8. Makes filtering decisions (include/caveat/exclude)
9. Writes Summary Index (compact table, ≤60 char brief claims)
10. Writes Data Point Registry (full verbatim records — single source of truth)
11. Saves to `_analysis_registry.md`

### Gate

**Athena completes and `_analysis_registry.md` exists before invoking Athena-Analyze.**

---

## Phase 3b: Analysis

**Actor:** Athena-Analyze agent

**Purpose:** Read the evaluated Data Point Registry and perform cross-reference, pattern, tension, and theme analysis. Output `_analysis.md` for Cassandra and Scribe.

Athena-Analyze reads only `_analysis_registry.md` — NOT the raw files. This reduces its context load by 60-70% compared to re-reading all raw data.

---

### Invocation

```
Use the athena-analyze agent to analyze the evaluated research findings.

RESEARCH CONTEXT:
- Current date: [YYYY-MM-DD]
- Topic: [topic-slug]
- Research folder: Research/[topic]/
- Decision: [One-line summary]

Inputs:
- Evaluated registry: Research/[topic]/_analysis_registry.md (Athena Phase 1 output)
- Context: Research/[topic]/context.md
- Research plan: Research/[topic]/_plan.md

Output location: Research/[topic]/_analysis.md
```

### What Athena-Analyze Does

1. Scans Summary Index; loads full DP records as needed
2. Builds cross-reference matrix across angles
3. Identifies convergent findings (corroboration)
4. Identifies divergent findings (tensions)
5. Extracts themes as insights (not categories)
6. Assesses contextual relevance to user's decision
7. Prepares Summary for Scribe
8. Saves to `_analysis.md`

### Gate

**Athena-Analyze completes and `_analysis.md` exists. Trigger Cassandra immediately — no delay.**

---

## Phase 3.5: Counter-Evidence

**Actor:** Cassandra agent

**Purpose:** Challenge the thesis. Hunt for everything that cuts against Athena-Analyze's findings — failure cases, disconfirming studies, base rates, expert critics, regulatory risks, alternative explanations. Ensures Scribe writes an intellectually honest synthesis, not a confirmation of priors.

**Default-on** for Standard and Deep depth levels. Skippable only for pure Exploratory research.

---

### Orchestrator Decision Gate

After Athena completes, check context.md for depth level:

**Run Cassandra when:**

- Depth level is Standard or Deep (most research)
- Stakes are HIGH or MEDIUM
- The research involves behavioral claims, strategic recommendations, or market sizing

**Skip Cassandra when:**

- Depth level is explicitly Overview/Exploratory AND stakes are LOW
- User has documented time constraints that preclude counter-evidence search
- Topic is purely factual/definitional with no contested territory

If skipping, note it in synthesis: "Counter-evidence search was skipped for this research. Findings represent the available supporting evidence only."

---

### Invocation (Parallel — one instance per theme)

Read `_analysis.md` to extract theme names and slugs, then spawn one Cassandra per theme simultaneously:

```
# Cassandra for Theme 1 — spawn in parallel with all others
Use the cassandra agent to find counter-evidence to the research thesis.

RESEARCH CONTEXT:
- Current date: [YYYY-MM-DD]
- Topic: [topic-slug]
- Research folder: Research/[topic]/
- Decision: [One-line summary]

Theme: [Theme 1 name from _analysis.md]
Theme slug: [theme-1-slug]

Inputs:
- Athena's analysis: Research/[topic]/_analysis.md  ← READ THIS FIRST, focus on assigned theme
- Context: Research/[topic]/context.md
- Verification report (if exists): Research/[topic]/_verification.md

Instructions:
- Challenge the assigned theme's findings and any recommendations it supports
- Hunt for: failure cases, contradicting studies, expert critics, regulatory risks, base rates
- Rate each counter-argument: FATAL / SIGNIFICANT / CONTEXTUAL / TEMPORAL / MINOR
- Steel-man every counter-argument (strongest possible form)
- Run Universal Queries and Regulatory Risk Scan scoped to this theme
- Document "no counter-evidence found" where searches came up empty
- The Summary for Scribe section is the most critical output

Output location: Research/[topic]/_counterarguments_[theme-1-slug].md

# Repeat for Theme 2, Theme 3, ... (all in the same parallel batch)
```

### What Each Cassandra Does

1. Reads `_analysis.md` — focuses on its assigned theme's findings and supporting DPs
2. Reads `context.md` — notes user's situation for contextual relevance assessment
3. Maps the theme to its thesis type (A–G) and selects the right search arsenal
4. Executes theme-specific adversarial searches (minimum 5 queries)
5. Runs Universal Queries scoped to this theme
6. Runs Regulatory Risk Scan for this theme's domain
7. Runs base rate searches for behavioral and strategic claims in this theme
8. Rates each counter-argument (FATAL / SIGNIFICANT / CONTEXTUAL / TEMPORAL / MINOR)
9. Steel-mans each counter-argument
10. Documents "no counter-evidence found" — absence strengthens confidence
11. Writes Summary for Scribe
12. Saves `_counterarguments_[theme-slug].md`

### Gate

**All Cassandra instances complete. Orchestrator passes `_analysis.md` and all `_counterarguments_*.md` files to Scribe.**

If any FATAL counter-arguments are found across any theme, surface them to the user before invoking Scribe:

```
Cassandra found [N] FATAL counter-arguments across [M] themes.

⚠️  FATAL finding (Theme: [name]): [One-sentence summary]
Evidence: [Source, confidence]
Implication: [What this means for the primary recommendation]

Options:
1. Proceed — Scribe will foreground this tension in the synthesis
2. Expand research — re-invoke Hermes to investigate the counter-evidence angle further
3. Adjust scope — narrow the recommendation to exclude the challenged claim

How would you like to proceed?
```

---

## Phase 4: Synthesis

**Actor:** Scribe variant (selected based on output format from `context.md`)

**Purpose:** Transform analysis into the output format the decision context requires — weaving supporting evidence AND counter-evidence into an honest, actionable deliverable.

### Format Selection Gate

Read `context.md` Format preference before invoking any Scribe variant. Select the variant that matches the consumer's needs:

| Format preference in context.md | Use variant | Output file                         |
| ------------------------------- | ----------- | ----------------------------------- |
| `narrative` (or not specified)  | `scribe`    | `[YYYY-MM-DD]-[topic]-synthesis.md` |
| `brief`                         | `scribe`    | `[YYYY-MM-DD]-[topic]-brief.md`     |
| `data`                          | `scribe`    | `[YYYY-MM-DD]-[topic]-data.md`      |
| `slides`                        | `scribe`    | `[YYYY-MM-DD]-[topic]-slides.md`    |
| `memo`                          | `scribe`    | `[YYYY-MM-DD]-[topic]-memo.md`      |

**When format is unspecified:** Default to `narrative`.

**Multiple formats:** If context.md requests multiple formats, invoke Scribe once — it produces all requested formats in one pass.

### Invocation

```
Use the scribe agent to write the research output.

RESEARCH CONTEXT:
- Current date: [YYYY-MM-DD]
- Topic: [topic-slug]
- Research folder: Research/[topic]/
- Decision: [One-line summary]

Inputs:
- Analysis: Research/[topic]/_analysis.md
- Counter-evidence: Research/[topic]/_counterarguments.md
- Context: Research/[topic]/context.md (READ Format preference field first)
- Framework: _skills/deep-research/framework/

Output location: Research/[topic]/[YYYY-MM-DD]-[topic]-[format].md
```

### What Scribe Enforces Across All Formats

- Reads `_counterarguments.md` before writing
- FATAL counter-arguments surface visibly — never dropped for format constraints
- Verbatim numbers preserved — no rounding or simplification
- UNVERIFIED-CONFIRMED DPs excluded from recommendations
- Confidence levels are explicit — not replaced by hedging language

### Format Comparison

| Format      | Output                                                             | Best for                              | Length               |
| ----------- | ------------------------------------------------------------------ | ------------------------------------- | -------------------- |
| `narrative` | Full narrative report with sections, paragraphs, citations         | Comprehensive documentation, archival | 2,000–4,000 words    |
| `brief`     | Bottom Line, Key Findings, Recommendation, Key Risks, Gaps         | Executive needing the bottom line     | ~500 words (1 page)  |
| `data`      | Tables + JSON: Findings, DP Registry, Counter-arguments, Rec JSON  | Analyst, dashboard, data pipeline     | Structured, no prose |
| `slides`    | Slide-by-slide outline: assertion titles, 3 bullets, data callouts | Presentation to an audience           | 10–15 slides         |
| `memo`      | Decision Required → Recommendation → Analysis → Risks → Next Steps | Stakeholder sign-off, formal record   | 800–1,500 words      |

### Gate

**Scribe completes. Output ready for review.**

---

## Phase 5: Review

**Actor:** You (orchestrator, direct conversation)

**Purpose:** Present synthesis to user, handle iteration.

### Actions

1. Read the Quality Scorecard from `_analysis_registry.md` (bottom section) — present grade and metric table to user before anything else
2. Present executive summary to user
3. Highlight key findings, recommendations, limitations
4. Ask if user has questions or wants changes

### Handling Feedback

| Feedback Type                  | Action                                   |
| ------------------------------ | ---------------------------------------- |
| Small fixes (wording, details) | Edit synthesis file directly             |
| Structural changes             | Edit synthesis file directly             |
| Missing analysis               | Re-invoke Athena with specific direction |
| Major rework (rare)            | Re-invoke appropriate agent              |

**Do NOT re-invoke Scribe for small edits.** Edit the file directly.

---

## Quick Reference: Agent Invocations

**Always include the context block in every agent invocation.**

```
# Standard context block (include in ALL agent calls)
RESEARCH CONTEXT:
- Current date: [YYYY-MM-DD]
- Topic: [topic-slug]
- Research folder: Research/[topic]/
- Decision: [One-line summary from context.md]

TEMPORAL GUIDANCE:
- "Recent" means: [year-1] to [year]
- Include year in queries
- Flag pre-[year-2] data as potentially outdated

# Phase 1: Planning
Use the oracle agent to create a research plan.
[Include context block above]
Context document: Research/[topic]/context.md

# Phase 2: Research (parallel — one hermes instance per angle, domain from _plan.md)
# Read _plan.md first — use the Recommended Searcher + domain assigned by Oracle.

Use the hermes agent to research angle 1: [Angle Name — e.g., Academic Evidence]
Domain: academic
[Include context block above]
Research plan: Research/[topic]/_plan.md

Use the hermes agent to research angle 2: [Angle Name — e.g., Competitor Analysis]
Domain: competitive
[Include context block above]
Research plan: Research/[topic]/_plan.md

Use the hermes agent to research angle 3: [Angle Name — e.g., Financial Performance]
Domain: financial
[Include context block above]
Research plan: Research/[topic]/_plan.md

# Domain options (set per angle from _plan.md):
# domain: general     — general market trends, macro overview
# domain: academic    — studies, peer-reviewed evidence, survey research
# domain: financial   — SEC filings, revenue, funding, unit economics
# domain: technical   — APIs, benchmarks, GitHub repos, CVEs
# domain: competitive — pricing, G2 reviews, job postings, positioning
# domain: regulatory  — regulations, enforcement, compliance, legislation
# For pythia/chronos angles: use "Use the pythia agent" or "Use the chronos agent" (no domain line)

[Run all agents in parallel — domain does not affect parallelism]

# Phase 2.5: Verification (CONDITIONAL — run only if high-impact UNVERIFIEDs exist)
Use the minerva agent to verify flagged data points.
[Include context block above]
Flagged DPs: Research/[topic]/_analysis.md (UNVERIFIED section)
Research plan: Research/[topic]/_plan.md
Context: Research/[topic]/context.md

Flagged DPs to investigate (priority order):
1. DP-[ID]: "[verbatim claim]" — [flag type] — Impact: HIGH
2. DP-[ID]: "[verbatim claim]" — [flag type] — Impact: MEDIUM

# Phase 3a: Evaluation (standard — no Minerva)
Use the athena agent to evaluate findings and build the Data Point Registry.
[Include context block above]
Raw findings: Research/[topic]/_raw/
Research plan: Research/[topic]/_plan.md
Context: Research/[topic]/context.md
Output: Research/[topic]/_analysis_registry.md

# Phase 3a: Evaluation (with Minerva results)
Use the athena agent to evaluate findings and build the Data Point Registry.
Minerva has completed verification — read _verification.md first and apply
confidence updates before building the registry.
[Include context block above]
Raw findings: Research/[topic]/_raw/
Verification results: Research/[topic]/_verification.md  ← READ FIRST
Research plan: Research/[topic]/_plan.md
Context: Research/[topic]/context.md
Output: Research/[topic]/_analysis_registry.md

# Phase 3b: Analysis (invoke immediately after 3a completes)
Use the athena-analyze agent to cross-reference findings and extract themes.
[Include context block above]
Evaluated registry: Research/[topic]/_analysis_registry.md
Context: Research/[topic]/context.md
Research plan: Research/[topic]/_plan.md
Output: Research/[topic]/_analysis.md

# Phase 3.5: Counter-Evidence (DEFAULT-ON — spawn ALL in parallel immediately after 3b)
# Read _analysis.md themes first, then spawn one cassandra per theme simultaneously.
# Theme 1:
Use the cassandra agent to find counter-evidence to the research thesis.
Theme: [Theme 1 name]
Theme slug: [theme-1-slug]
[Include context block above]
Analysis: Research/[topic]/_analysis.md
Context: Research/[topic]/context.md
Output: Research/[topic]/_counterarguments_[theme-1-slug].md
# Repeat for each theme — all in parallel

# Phase 4: Synthesis
# Read context.md Format preference field first — scribe uses it to pick the format.
# Options: narrative (default) | brief | data | slides | memo
Use the scribe agent to write the research output.
[Include context block above]
Analysis: Research/[topic]/_analysis.md
Counter-evidence: Research/[topic]/_counterarguments_*.md  ← read ALL theme files
Context: Research/[topic]/context.md  ← READ Format preference field
```

---

## Framework Reference

Agents read from `_skills/deep-research/framework/`:

| Document                | Used By                                                     | Purpose                                                    |
| ----------------------- | ----------------------------------------------------------- | ---------------------------------------------------------- |
| `evidence-standards.md` | Oracle, Hermes, Pythia, Chronos, Athena, Minerva, Cassandra | Source tiers, confidence, pitfalls, counter-evidence rules |
| `process.md`            | All agents                                                  | Phase definitions, handoff contracts                       |
| `quality-standards.md`  | Athena, Athena-Analyze                                      | Accuracy, objectivity, verifiability                       |
| `output-standards.md`   | Scribe                                                      | Structure, language, recommendations (all formats)         |

**Hermes reads `evidence-standards.md`** Sections 1 (tiers), 3 (pitfalls), and 5 (domain adaptations). Domain-specific pitfall catalogs are built into hermes.md directly.

**Oracle reads `evidence-standards.md`** Section 5 to set per-angle quality criteria that match each domain's capabilities.

**Minerva reads `evidence-standards.md`** for tier definitions so its upgrade/downgrade recommendations align with Athena's confidence taxonomy.

**Cassandra reads `evidence-standards.md`** for counter-evidence strength classification rules and base rate sourcing standards (Section 9).

**Athena reads both `evidence-standards.md` AND `quality-standards.md`** since it handles both evaluation and analysis.

---

## User Approval Gates

| After Phase              | Approval Needed                                                                              |
| ------------------------ | -------------------------------------------------------------------------------------------- |
| Phase 0 (Context)        | "Is this context accurate?"                                                                  |
| Phase 1 (Planning)       | "Approve these angles to begin research?"                                                    |
| Phase 2.5 (Verification) | "Should I invoke Minerva to hunt for primary sources?" (decision prompt)                     |
| Phase 3.5 (FATAL alert)  | "Cassandra found a FATAL counter-argument. Review before synthesis continues." (see CA gate) |
| Phase 4 (Synthesis)      | "Review complete. Questions or changes?"                                                     |

---

## Error Handling

| Issue                                          | Action                                                                                         |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Agent fails to complete                        | Check agent output, re-invoke with clarification                                               |
| Hermes finds no data for angle                 | Document gap, proceed with other angles                                                        |
| Athena flags all data as UNVERIFIED            | Surface to user, invoke Minerva on high-impact DPs, or note as research gap                    |
| Minerva exhausts all search avenues, no source | Confirm UNVERIFIED-CONFIRMED, surface in synthesis with dead end documentation                 |
| Minerva finds contradicting verified number    | Pass to Athena as alternative DP, surface tension in synthesis                                 |
| Cassandra finds FATAL counter-argument         | Surface to user immediately; do NOT invoke Scribe until user acknowledges and decides          |
| Cassandra finds no counter-evidence            | Note in synthesis as reinforcing evidence; state that counter-evidence search returned nothing |
| Cassandra produces only MINOR counter-args     | Include in Limitations section only; proceed to Scribe normally                                |
| Tensions unresolved                            | Surface in synthesis, let user decide                                                          |
| Echo chamber confirmed as fabricated           | Exclude from synthesis, note origin (content farm), search for verified alt                    |

---

## Invocation Examples

**Explicit:**

```
/deep-research Pollzy GTM strategy
/deep-research "competitive landscape for enterprise polling"
```

**Natural language:**

```
"Research the market for interactive presentations deeply"
"I need comprehensive research on PLG tactics before we decide"
"Investigate authentication patterns from multiple angles"
```

---

## Cost Model

| Phase                        | Agent       | Model  | Estimated Cost                             | When                       |
| ---------------------------- | ----------- | ------ | ------------------------------------------ | -------------------------- |
| 0                            | —           | —      | Free (conversation)                        | Always                     |
| 1                            | Oracle      | Sonnet | Low                                        | Always                     |
| 2                            | Hermes ×3–5 | Sonnet | Low–Medium                                 | Always                     |
| 2.5                          | Minerva     | Sonnet | Low–Medium (per flagged DP investigated)   | Conditional                |
| 3                            | Athena      | Sonnet | Low–Medium (evaluation + analysis)         | Always                     |
| 3.5                          | Cassandra   | Sonnet | Low–Medium (scales with thesis complexity) | Default-on (Standard/Deep) |
| 4 (all formats)              | Scribe      | Opus   | Medium                                     | Always                     |
| **Total (Standard)**         |             |        | **~$3–8 (with Cassandra)**                 |                            |
| **Total (with Minerva)**     |             |        | **~$4–10 (Cassandra + Minerva)**           | When both invoked          |
| **Total (Exploratory only)** |             |        | **~$2–6 (no Cassandra)**                   | Exploratory depth only     |

Search agents use Firecrawl as primary tool where available — 1 call replaces 6–9 WebSearch + WebFetch round-trips, and clean markdown output reduces per-source token cost by ~60–70%. Firecrawl API costs apply if using the Firecrawl MCP server. Minerva's cost scales with the number of high-impact UNVERIFIED DPs investigated. Cassandra's cost scales with thesis complexity — more claims to challenge means more search iterations.
