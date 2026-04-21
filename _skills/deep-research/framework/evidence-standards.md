# Evidence Standards

This document defines what counts as evidence, how to evaluate it, and how to assign confidence. It is the shared reference for all agents in the research workflow.

---

## Purpose

Every claim in research output must be grounded in evidence. This document provides:

1. **Source Tier Classification** - How to categorize sources by reliability
2. **Confidence Taxonomy** - How to assign and communicate certainty levels
3. **Pitfall Catalog** - Common patterns that produce unreliable data
4. **Verification Requirements** - When and how to verify claims
5. **Domain Adaptations** - How standards shift by research domain

Agents reference this document differently:

- **Planner** reads it to set scope-specific quality criteria
- **Searcher** reads it to filter and prioritize during collection
- **Evaluator** reads it to audit compliance and catch issues

---

## 1. Source Tier Classification

Sources are classified into seven tiers based on reliability, methodology transparency, and independence. Higher tiers are more trustworthy but harder to find.

### Tier 1: Primary Research & Official Records

**What it is:** Original data from controlled studies, official regulatory filings, government statistics, peer-reviewed academic research.

**Characteristics:**

- Methodology is documented and reproducible
- Sample sizes are stated
- Data collection methods are transparent
- Subject to peer review or regulatory oversight
- Independence from commercial interests

**Examples:**

- Peer-reviewed journal articles (Nature, JAMA, IEEE)
- SEC filings (10-K, 10-Q, S-1)
- Government statistics (Census, BLS, FDA databases)
- Clinical trial results (ClinicalTrials.gov)
- Academic dissertations with methodology sections

**Trust level:** Highest. Can be cited as fact with HIGH confidence.

**How to identify:**

- Published in recognized academic journals
- Contains methodology section with sample size (n=)
- Filed with regulatory bodies
- DOI or official document numbers
- Institutional affiliation of authors

---

### Tier 2: Official Documentation & First-Party Authoritative Sources

**What it is:** Official documentation from the entity being researched, authoritative industry bodies, standards organizations.

**Characteristics:**

- Direct from the source (company, organization, standards body)
- Documented and versioned
- Subject to legal or professional accountability
- No intermediary interpretation

**Examples:**

- Company annual reports and investor presentations
- Official product documentation and specifications
- Industry standards (ISO, W3C, IETF RFCs)
- Professional body publications (AMA, ABA, IEEE standards)
- Patent filings
- Official press releases (for announcements, not claims)

**Trust level:** High. Reliable for facts about the entity itself. Be cautious of self-serving claims.

**How to identify:**

- Published on official company/organization domains
- Has version numbers or publication dates
- Legal disclaimers present
- Authored by the organization, not about them

**Caveats:**

- Companies may present data favorably
- Press releases are marketing, not journalism
- Self-reported metrics lack independent verification

---

### Tier 3: Research with Transparent Methodology

**What it is:** Industry research, surveys, and reports from credible firms that disclose their methodology.

**Characteristics:**

- Methodology is stated (sample size, collection method, date range)
- Research firm has established reputation
- Distinguishes between data and interpretation
- Acknowledges limitations

**Examples:**

- Gartner, Forrester, IDC reports (with methodology sections)
- McKinsey, BCG, Bain research (with stated methodology)
- Pew Research Center studies
- Industry association surveys (with n= and method)
- Academic working papers (pre-peer review but methodology present)

**Trust level:** High. Reliable when methodology is appropriate for the claim.

**How to identify:**

- Named research firm with reputation
- Sample size stated (n=X)
- Data collection method described
- Time period specified
- Limitations acknowledged

**Caveats:**

- Check who funded the research
- Methodology may be flawed even if stated
- Paywalled reports may only show summaries (methodology hidden)

---

### Tier 4: Expert Analysis & Credentialed Commentary

**What it is:** Analysis from recognized experts, credentialed professionals, and established analysts.

**Characteristics:**

- Author has verifiable expertise in the domain
- Analysis is reasoned and cites sources
- Published in reputable venues
- Distinguishes opinion from fact

**Examples:**

- Named analyst reports (individual analysts at research firms)
- Expert commentary in quality publications
- Whitepapers from credible institutions
- Conference presentations by recognized experts
- Books by domain authorities

**Trust level:** Medium-High. Valuable for interpretation and context. Verify underlying facts independently.

**How to identify:**

- Author credentials are verifiable
- Published in recognized venue
- Cites sources for factual claims
- Expertise matches the topic

**Caveats:**

- Experts can be wrong
- May have undisclosed conflicts of interest
- Opinion presented as fact is common

---

### Tier 5: Quality Journalism & Investigative Reporting

**What it is:** Reporting from established news organizations with editorial standards, fact-checking, and accountability.

**Characteristics:**

- Published by recognized news organizations
- Subject to editorial review
- Sources are cited or described
- Corrections are issued when wrong
- Journalist byline present

**Examples:**

- Wall Street Journal, Financial Times, Reuters, Bloomberg
- New York Times, Washington Post (news sections, not opinion)
- TechCrunch, The Verge, Ars Technica (for tech topics)
- Industry-specific trade publications with editorial standards

**Trust level:** Medium. Good for events, quotes, and reported facts. Verify numbers independently.

**How to identify:**

- Recognized publication name
- Journalist byline
- Sources described (even if anonymous)
- Publication has corrections policy

**Caveats:**

- Breaking news may have errors
- Headlines can be misleading vs. article content
- Opinion sections are Tier 6-7, not Tier 5
- Press release rewrites are not journalism

---

### Tier 6: Aggregator Sites & Secondary Sources

**What it is:** Sites that compile information from other sources, market research aggregators, content farms, SEO-optimized articles.

**Characteristics:**

- Compiles data from other sources (often without clear citation)
- Optimized for search visibility
- May lack editorial oversight
- Often presents numbers without methodology

**Examples:**

- Market research aggregator sites (360researchreports, marketsandmarkets summaries)
- Wikipedia (use for orientation, verify claims via cited sources)
- SEO content sites
- News aggregators without original reporting
- Listicles and "top 10" articles
- Quora, Reddit (for general orientation only)

**Trust level:** Low. Use for discovery and orientation. Never cite as authoritative source.

**How to identify:**

- No clear original reporting
- Numbers appear without methodology
- Heavy SEO optimization (keyword stuffing)
- "According to reports" without naming reports
- Multiple sites have identical numbers (echo chamber signal)

**Caveats:**

- May be accurate but unverifiable
- Echo chamber effect: sites cite each other
- Numbers often lack primary source trail

---

### Tier 7: Unverified Claims & Potentially Biased Sources

**What it is:** Blog posts, social media, vendor marketing, anonymous sources, opinion pieces, user-generated content.

**Characteristics:**

- No editorial oversight
- May have undisclosed conflicts of interest
- Opinions presented as facts
- No accountability for accuracy

**Examples:**

- Personal blogs and Medium articles
- Social media posts
- Vendor marketing materials and case studies
- Anonymous forum posts
- Opinion columns and editorials
- Influencer content
- Press releases presented as news

**Trust level:** Lowest. May contain useful signals but never cite as evidence.

**How to identify:**

- No institutional affiliation
- Author has commercial interest in the topic
- No sources cited
- Promotional language
- "I think" or opinion framing

**Caveats:**

- Can still contain true information
- Useful for discovering what claims exist
- Vendor claims about their own products are especially suspect

---

## 2. Confidence Taxonomy

Every claim in research output must have a confidence level. Confidence reflects both source quality and corroboration.

### HIGH Confidence

**Definition:** Claim is well-supported by multiple reliable sources or a single authoritative primary source.

**Criteria (must meet ALL):**

- Source is Tier 1-3
- Methodology is appropriate for the claim
- Data is current (within 2 years for fast-moving markets)
- No significant conflicting data from comparable sources
- OR: Corroborated by 2+ independent Tier 3-4 sources

**Language:** State as fact. "The market is $2.1B" not "The market may be $2.1B"

**Example:**

> Market size: $2.16B in 2024 (Gartner, n=500 enterprises, survey methodology documented)

---

### MEDIUM Confidence

**Definition:** Claim is supported but with limitations - single source, older data, or minor conflicts.

**Criteria (any of):**

- Source is Tier 4-5 with clear reasoning
- Source is Tier 1-3 but data is 2-3 years old
- Two sources give similar but not identical numbers
- Methodology is partial or unclear
- Single Tier 3 source without corroboration

**Language:** State with appropriate hedging. "Research suggests" or "According to [source]"

**Example:**

> Industry analysts estimate 15-20% annual growth (Forrester 2024, methodology not fully disclosed)

---

### LOW Confidence

**Definition:** Claim exists but cannot be adequately verified. May be directionally useful.

**Criteria (any of):**

- Source is Tier 6-7
- Data is >3 years old for fast-moving markets
- Significant conflicts between sources
- Methodology is absent or inappropriate
- Single source with no corroboration and limited credentials

**Language:** Explicit uncertainty. "Unverified reports suggest" or "One source claims"

**Example:**

> Some aggregator sites cite $850M market size, but no primary source with methodology could be located (LOW confidence, treat as unverified)

---

### UNVERIFIED

**Definition:** Claim appears in sources but cannot be traced to any credible origin. Should not be used in recommendations.

**Criteria:**

- No Tier 1-5 source found despite searching
- Echo chamber detected (multiple sites, same number, no primary source)
- Source has clear conflict of interest with no independent verification
- Methodology would be required but is completely absent

**Language:** Explicit flag. "UNVERIFIED: [claim]. Multiple aggregator sites cite this but no primary source found."

**Example:**

> UNVERIFIED: "$850M market size" appears on multiple sites but all trace to a single aggregator with no methodology. Do not use for decisions.

---

### Confidence Propagation

When claims build on other claims, confidence can only decrease, never increase.

| Base Claim Confidence | Derived Claim Maximum |
| --------------------- | --------------------- |
| HIGH                  | HIGH                  |
| MEDIUM                | MEDIUM                |
| LOW                   | LOW                   |
| UNVERIFIED            | UNVERIFIED            |

**Example:**

> If market size is MEDIUM confidence and growth rate is HIGH confidence, the projected future market size is MEDIUM confidence (limited by weakest input).

---

## 3. Pitfall Catalog

These patterns produce unreliable data. Agents must detect and flag them.

### 3.1 Source Echo Chamber

**Pattern:** The same number appears across multiple sites, all citing each other or no primary source.

**How to detect:**

- Search for the specific number in quotes
- Check if sites cite each other circularly
- Look for a primary source with methodology
- If 3+ sites have identical numbers with no methodology trail → echo chamber

**Example:**

```
Site A: "The market is $850M"
Site B: "According to research, the market is $850M" (links to Site A)
Site C: "The $850M market..." (no citation)
Site D: "Studies show an $850M market" (links to Site B)
```

**Action:** Flag as UNVERIFIED. Note: "Echo chamber detected. Number appears on X sites but no primary source with methodology found."

---

### 3.2 Vendor Marketing as Research

**Pattern:** A company makes claims about their own market, product efficacy, or customer results.

**How to detect:**

- Source is the company's own website, blog, or press release
- Claims favor the company's product or market position
- Case studies without independent verification
- "Our customers see X% improvement"

**Example:**

```
"Acme Corp's platform increases engagement by 300%"
- Source: Acme Corp blog post
```

**Action:** Tag as [VENDOR CLAIM]. Do not treat as independent verification. Note the conflict of interest. May still be useful for understanding vendor positioning.

---

### 3.3 Precision Without Methodology

**Pattern:** Suspiciously specific numbers with no explanation of how they were derived.

**How to detect:**

- Very precise numbers ($384.7M, 23.7% growth)
- No sample size, survey method, or calculation basis
- No research firm or methodology citation
- Number appears in aggregator or SEO content

**Example:**

```
"The global market opportunity is $384.7 billion by 2030"
- No research firm named
- No methodology
- No sample size
- Found on SEO-optimized aggregator site
```

**Action:** Flag as LOW confidence or UNVERIFIED. The precision is false confidence. Seek primary source or downgrade.

---

### 3.4 Outdated Data Presented as Current

**Pattern:** Old statistics used without date context, especially in fast-moving markets.

**How to detect:**

- Claims about market size, adoption rates, or technology usage
- No publication date on the source
- Date found but data is >2-3 years old
- Market conditions have materially changed since data collection

**Example:**

```
"78% of enterprises have adopted cloud computing"
- Study from 2019
- Presented in 2024 article without date context
```

**Action:** Always include publication date. Flag if >2 years old for fast-moving markets. Note: "Data from [year]. Market conditions may have changed."

---

### 3.5 Survivorship Bias

**Pattern:** Examples only include successes, ignoring failures that would change the conclusion.

**How to detect:**

- "Companies like X, Y, Z did this and succeeded"
- No mention of companies that tried and failed
- Success rate not mentioned
- Cherry-picked case studies

**Example:**

```
"Dropbox, Slack, and Zoom all used product-led growth to reach $1B"
- Ignores hundreds of PLG companies that failed
- Implies PLG → success when correlation is weak
```

**Action:** Note survivorship bias. Seek data on failure rates. Adjust confidence. "Examples show success cases but base rate of success unknown."

---

### 3.6 Conflation of Correlation and Causation

**Pattern:** Two things happening together presented as one causing the other.

**How to detect:**

- "Companies that do X have Y% better outcomes"
- No controlled study
- Plausible alternative explanations not addressed
- Direction of causation unclear

**Example:**

```
"Companies with strong employer brands have 50% lower turnover"
- Are strong brands causing lower turnover?
- Or do successful companies have both?
- No controlled experiment
```

**Action:** Note correlation vs causation issue. Rephrase as correlation. "Companies with X correlate with Y (causation not established)."

---

### 3.7 Sample Bias / Non-Representative Data

**Pattern:** Data collected from a non-representative sample presented as general truth.

**How to detect:**

- Survey of "industry leaders" (selection bias)
- Data from single geography presented as global
- Self-selected respondents (people who chose to respond)
- Platform-specific data (LinkedIn data ≠ all professionals)

**Example:**

```
"90% of marketers plan to increase AI spending"
- Survey of attendees at AI marketing conference
- Sample is pre-selected for AI enthusiasm
```

**Action:** Note sample limitations. Adjust generalizability. "Among [specific sample], X%. May not represent broader population."

---

### 3.8 Misaligned Definitions

**Pattern:** Different sources use different definitions for the same term, making comparison invalid.

**How to detect:**

- Market size estimates vary wildly (2x or more)
- Terms like "AI market" or "SaaS market" without scope definition
- Includes/excludes different segments
- Different methodologies (TAM vs SAM vs SOM)

**Example:**

```
Source A: "AI market is $150B" (includes all software with any ML)
Source B: "AI market is $50B" (only pure-play AI companies)
Source C: "AI market is $500B" (includes hardware, services, everything)
```

**Action:** Note definition differences. Do not average incompatible numbers. Report range with definitions. "Market size ranges from $50B to $500B depending on definition. [Definition used by each source]."

---

## 4. Verification Requirements

When and how to verify claims before including them in research output.

### Claims That Require Verification

| Claim Type                   | Verification Requirement                                              |
| ---------------------------- | --------------------------------------------------------------------- |
| Market size / TAM            | Must have Tier 1-3 source with methodology, or flag as UNVERIFIED     |
| Growth rates                 | Must have source with time period and methodology                     |
| Company revenue / metrics    | Must be from company filings, official releases, or Tier 1-3 research |
| User/customer counts         | Official source or Tier 1-3 research                                  |
| Percentages / adoption rates | Must have sample size and methodology                                 |
| "Studies show" claims        | Must name the study with citation                                     |
| Competitive positioning      | Multiple sources recommended                                          |

### Claims That Can Use Lower-Tier Sources

| Claim Type                 | Acceptable Sources                          |
| -------------------------- | ------------------------------------------- |
| Company exists and does X  | Tier 5-6 acceptable                         |
| Feature comparisons        | Official docs (Tier 2) + reviews (Tier 5-6) |
| General trends             | Tier 4-5 with multiple sources              |
| Historical events          | Tier 5 journalism acceptable                |
| Definitions / explanations | Tier 4-6 acceptable if consistent           |

### Verification Methods

**Method 1: Source Trail**

- Follow citations back to primary source
- If trail ends at aggregator with no methodology → UNVERIFIED

**Method 2: Triangulation**

- Find 2-3 independent sources for the same claim
- If sources agree and are Tier 3-5 → upgrade confidence
- If sources conflict → note tension, report range

**Method 3: Primary Source Search**

- Search for the research firm + topic directly
- Search for SEC filings, official releases
- Search academic databases (Google Scholar)

**Method 4: Recency Check**

- Verify publication date
- Check if newer data exists
- Note if data is >2 years old for fast-moving markets

---

## 5. Domain Adaptations

Evidence standards shift based on research domain. Oracle uses this section to set per-angle quality criteria. Each domain maps to a recommended Hermes variant — Oracle assigns the variant in `_plan.md`; the variant then applies its own domain-specific search arsenal and pitfall catalog (defined in the agent file).

### Market Research → `hermes` (base)

**Priority sources:** Research firms (Gartner, Forrester, IDC), industry associations, company filings
**Minimum tier for sizing claims:** Tier 1-3
**Key pitfalls:** Echo chambers, precision without methodology, definition misalignment
**Recommended searcher:** `hermes` (base) for general market sizing and trends
**Special rules:**

- Market size requires methodology or flag as UNVERIFIED
- Vendor TAM claims are [VENDOR CLAIM], not independent data
- Distinguish TAM / SAM / SOM explicitly

### Academic / Scientific Research → `hermes-academic`

**Priority sources:** Peer-reviewed journals (PubMed, Scopus indexed), government research, meta-analyses
**Minimum tier for study-backed claims:** Tier 1-2; preprints acceptable at Tier 3 with caveat
**Key pitfalls:** Predatory journals, small n, self-report bias, publication bias, replication failures
**Recommended searcher:** `hermes-academic` — uses Scholar, PubMed, arXiv, SSRN; extracts study type, n=, peer-review status, replication status
**Special rules:**

- Always extract sample size (n=) and study population
- Note replication status for behavioral and psychological claims
- Flag industry-funded research explicitly
- Paywalled papers: note abstract-only access; do not infer full findings from abstract

### Technical / Product Research → `hermes-technical`

**Priority sources:** Official documentation, GitHub, RFCs, academic CS papers, engineering blogs
**Minimum tier for core claims:** Tier 2-4
**Key pitfalls:** Outdated documentation, vendor benchmark manipulation, GitHub stars ≠ production adoption
**Recommended searcher:** `hermes-technical` — checks official docs first, runs CVE search, flags benchmarks without methodology, notes deprecation status
**Special rules:**

- Always note technology version for all technical claims
- Benchmarks require methodology — flag "benchmark without methodology" as Tier 7
- Run CVE check for security-relevant technologies
- Documentation version must match claim context

### Competitive Analysis → `hermes-competitive`

**Priority sources:** Review platforms (G2, Capterra), company official sites, analyst reports, quality journalism
**Minimum tier for positioning claims:** Tier 2-5
**Key pitfalls:** Solicited reviews, stale pricing pages, low review volume, vendor comparison pages (Tier 7)
**Recommended searcher:** `hermes-competitive` — captures pricing with date stamp, extracts review volume alongside rating, runs job posting search
**Special rules:**

- Pricing data must include capture date — pricing changes without announcement
- Always extract review volume alongside rating (4.8 stars from 8 reviews ≠ from 5,000 reviews)
- Competitor self-reported metrics are [VENDOR CLAIM]
- "Why us vs them" pages are Tier 7 — never cite as competitor capability evidence

### Financial / Investment Research → `hermes-financial`

**Priority sources:** SEC EDGAR filings, earnings transcripts, company IR pages, Tier-1 financial journalism
**Minimum tier for financial claims:** Tier 1-3; SEC filings are Tier 1
**Key pitfalls:** GAAP vs non-GAAP conflation, guidance vs actuals, stale private valuations, fiscal year mismatches
**Recommended searcher:** `hermes-financial` — searches SEC EDGAR first, tags GAAP/non-GAAP, records fiscal period, flags guidance as non-actual
**Special rules:**

- Always tag GAAP vs non-GAAP for every metric
- Guidance is not a financial result — distinguish explicitly
- Private company financials have no public filing — note what proxies exist
- Historical data must include reporting period and fiscal year end month

### User Behavior / UX Research → `hermes-academic` or `hermes` (depending on evidence type)

**Priority sources:** Academic studies, controlled experiments, platform analytics reports with methodology
**Minimum tier for behavioral claims:** Tier 1-4
**Key pitfalls:** Self-reported behavior, small samples, single-platform data, base rate neglect
**Recommended searcher:** `hermes-academic` when peer-reviewed behavioral evidence is needed; `hermes` for general practitioner/industry reports
**Special rules:**

- Self-reported surveys are not behavioral data — flag clearly
- Always search for base rate (what % of people actually do this at population level?)
- Platform-specific data may not generalize — note platform scope
- A/B test results need sample size and statistical significance

### Regulatory / Legal Research → `hermes-regulatory`

**Priority sources:** Official government databases, regulatory body publications, enforcement records
**Minimum tier for regulatory claims:** Tier 1-2 (official sources only for legal status claims)
**Key pitfalls:** Proposed ≠ enacted, jurisdiction confusion, industry self-regulation ≠ law, outdated compliance guides
**Recommended searcher:** `hermes-regulatory` — searches official government databases first, records status and effective date, flags proposed-as-enacted confusion
**Special rules:**

- Always note jurisdiction explicitly for every regulatory claim
- Status (proposed/enacted/repealed) must be recorded for all regulations
- Effective date ≠ publication date — extract both
- Law firm analysis is Tier 4 expert interpretation, not official regulation

### Medical / Health Research → `hermes-academic`

**Priority sources:** Peer-reviewed journals, clinical trials (ClinicalTrials.gov), regulatory filings (FDA), medical associations
**Minimum tier for health claims:** Tier 1-2 only
**Key pitfalls:** Blog health advice, supplement marketing, single studies overgeneralized, industry-funded trials
**Recommended searcher:** `hermes-academic` — PubMed/arXiv first, extracts study type and n=, flags industry-funded research
**Special rules:**

- No Tier 6-7 sources for health claims — ever
- Single studies are not definitive; prefer meta-analyses and systematic reviews
- Always note funding source for clinical research

### Expert / Practitioner Knowledge → `pythia`

**Priority sources:** Conference talks and abstracts, practitioner newsletters (Substack), podcast interviews, Hacker News high-vote threads, GitHub engineering discussions, LinkedIn expert posts, company engineering blogs
**Tier range for expert signals:** Tier 3–6 (depends on credentials — see Pythia credentialing protocol)
**Key pitfalls:** Credential inflation, n=1 generalization, platform curation bias (LinkedIn), expert echo chambers, vendor/consultant incentive misalignment, signal decay in fast-moving domains
**Recommended searcher:** `pythia` — credentials every expert before assigning a tier; builds Emerging Consensus and Contested Areas registers; explicitly hunts contrarian practitioner signals
**When to add as a supplementary angle:**

- Standard web research returns only recycled, superficial sources
- The question is "what actually works in practice" vs "what is claimed to work"
- The domain is niche enough that analyst reports don't cover it
- Published data contradicts practitioner experience and the gap needs explanation
- Emerging consensus is needed before formal publications catch up

**Special rules:**

- Expert signals are never Tier 1 or Tier 2 — they are interpretation, not primary data
- Credential every expert before assigning a tier — anonymous signals default to Tier 6
- Three or more independent credentialed experts converging on the same view elevates to near-Tier 3
- Run incentive check on all experts — vendor/consultant interest must be flagged
- Expert signals older than 18 months in fast-moving domains must be flagged for potential staleness

### Temporal / Historical Analysis → `chronos`

**Priority sources:** Research firm reports (multiple years), SEC filings (historical periods), Google Trends (relative interest proxy), Wayback Machine (archived claims), academic retrospectives, industry association annual reports, Stack Overflow Developer Surveys (for tech adoption), GitHub stats over time
**Tier range for temporal data:** Tier 1–5 (depends on source and time period — older data from reputable sources remains valid for its measured period)
**Key pitfalls:** Undated claims, publication date used as data date (T2), CAGR telescoping from anomalous base year (T3), definition drift across time periods (T4), survivorship bias in historical narrative (T5), recency illusion (T6), forecasts cited as actuals (T7), single-source timeline (T8)
**Recommended searcher:** `chronos` — extracts dated data points across time periods; builds structured timelines with one row per dated point; records both Publication Date and Data Year separately; flags definition drift; tags forecasts explicitly; documents gaps in coverage
**When to add as a supplementary angle:**

- Other Hermes variants find current state but the angle involves "growing rapidly" or "recent decline" — validate with actual dated evidence
- Research question involves timing ("when did X become mainstream?", "when did adoption accelerate?")
- Competitive analysis needs entry/exit history, not just current players
- A claimed CAGR or growth rate needs verification against actual dated data points
- The topic has a non-obvious history that changes interpretation of the current state

**Special rules:**

- Every data point requires both Publication Date AND Data Year — never substitute one for the other
- CAGR claims must include the base year and endpoint year — flag when base year is anomalous (e.g., 2020 pandemic trough inflates apparent CAGR)
- Forecasts must be explicitly tagged as "FORECAST — not measured actuals" — never place on timeline without this distinction
- Definition drift across time periods must be flagged — trend comparisons are invalid when the measured concept changed
- Minimum 3 dated data points required to establish trend direction; 2 points establish a rate, not a trajectory
- Survivorship bias check is mandatory — explicitly search for failures, exits, and abandoned approaches in each period
- Timeline gaps are meaningful — missing years must be documented, not omitted

---

## 6. Quick Reference Tables

### Tier Summary

| Tier | Name                      | Trust       | Use For                       |
| ---- | ------------------------- | ----------- | ----------------------------- |
| 1    | Primary Research          | Highest     | Facts, citing as definitive   |
| 2    | Official Documentation    | High        | Facts about the entity        |
| 3    | Research with Methodology | High        | Data with appropriate caveats |
| 4    | Expert Analysis           | Medium-High | Interpretation, context       |
| 5    | Quality Journalism        | Medium      | Events, quotes, leads         |
| 6    | Aggregators               | Low         | Discovery only                |
| 7    | Unverified / Biased       | Lowest      | Signals only, never cite      |

### Confidence Quick Check

| Situation                                                 | Confidence |
| --------------------------------------------------------- | ---------- |
| Tier 1-3, methodology present, current data, no conflicts | HIGH       |
| Tier 3-4, single source or minor limitations              | MEDIUM     |
| Tier 5-6, or conflicts, or old data                       | LOW        |
| Echo chamber, no primary source, or Tier 7 only           | UNVERIFIED |

### Pitfall Quick Check

| Signal                                      | Pitfall                 | Action                                          |
| ------------------------------------------- | ----------------------- | ----------------------------------------------- |
| Same number, multiple sites, no methodology | Echo chamber            | UNVERIFIED → invoke Minerva if high-impact      |
| Company claims about own product/market     | Vendor marketing        | [VENDOR CLAIM]                                  |
| Precise number, no methodology              | False precision         | LOW / UNVERIFIED → invoke Minerva if must-find  |
| No date or >2 years old                     | Outdated                | Note date, flag if stale                        |
| Only success stories                        | Survivorship bias       | Note bias, seek base rates                      |
| "X causes Y" without experiment             | Correlation ≠ causation | Rephrase as correlation                         |
| Number on aggregator, no primary citation   | Fabrication risk        | UNVERIFIED-CONFIRMED after Minerva traces chain |

---

## 8. Verification Outcomes & Confidence Adjustment Rules

This section defines how Minerva's verdicts (from Phase 4.5) translate into confidence changes in the Data Point Registry. All agents must apply these rules consistently so that confidence levels remain a shared, unambiguous language across the pipeline.

---

### 8.1 VERIFIED — Confidence Upgrade Rules

A DP is VERIFIED when Minerva locates a primary source where:

- The exact number (or a number within rounding precision) appears
- The market/topic definition matches the claim's scope
- The geographic scope matches
- The time period matches

**Upgrade table:**

| Primary Source Found        | Number Match | Definition Match | Upgraded Tier | New Confidence               |
| --------------------------- | ------------ | ---------------- | ------------- | ---------------------------- |
| Tier 1 (academic, govt)     | Exact        | Full             | 1             | HIGH                         |
| Tier 1                      | Close (±5%)  | Full             | 1             | HIGH (with precision caveat) |
| Tier 2 (official docs)      | Exact        | Full             | 2             | HIGH                         |
| Tier 2                      | Close (±5%)  | Full             | 2             | MEDIUM–HIGH                  |
| Tier 3 (methodology stated) | Exact        | Full             | 3             | HIGH                         |
| Tier 3                      | Exact        | Partial          | 3             | MEDIUM                       |
| Tier 3                      | Close (±10%) | Full             | 3             | MEDIUM                       |
| Tier 4 (expert, named)      | Exact        | Full             | 4             | MEDIUM                       |
| Tier 5 (quality journalism) | Exact        | Full             | 5             | MEDIUM–LOW                   |

**Precision caveat rule:** If the primary source states "$1.5B" and the original claim cited "$1.57B," the upgraded DP must note: "Source states '$1.5B'. The $1.57B figure cannot be confirmed — precision may be derived or fabricated downstream." Confidence: HIGH for the rounded figure, UNVERIFIED for the extra precision.

**Definition mismatch rule:** If the primary source covers a different geographic scope or market definition than the original claim, do NOT upgrade the original claim. Instead, add the primary source as a new supplementary DP with the correct scope/definition explicitly noted.

---

### 8.2 PARTIALLY VERIFIED — Caveat Adjustment Rules

A DP is PARTIALLY VERIFIED when Minerva finds supporting evidence that does not fully confirm the original claim. Common scenarios:

| Scenario                                                             | Adjustment                                                    | Caveat to Apply                                                                             |
| -------------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Primary source found but geography differs (e.g., global vs US)      | Keep UNVERIFIED for original claim scope; add verified alt DP | "Primary source covers [X scope]. Original claim scope ([Y]) not independently confirmed."  |
| Primary source found but time period differs by >2 years             | Downgrade to LOW                                              | "Source data from [year]. Original claim applied to [different year] without update basis." |
| Research firm press release cites the number but no methodology      | Tier 3, MEDIUM                                                | "Cited in [firm] press release without methodology disclosure. Treat as directional."       |
| Academic paper directionally supports but uses different methodology | Tier 3–4, MEDIUM                                              | "Academic support is directional. Methodology differs from original claim context."         |
| Single Tier 4 expert states the claim without citing a primary       | Tier 4, MEDIUM                                                | "Expert assertion without primary data. Useful for triangulation only."                     |
| Paywalled study confirmed to exist but full methodology inaccessible | Tier 3, MEDIUM–LOW                                            | "Study exists ([firm, year]) but methodology unconfirmed due to paywall."                   |

---

### 8.3 UNVERIFIED-CONFIRMED — Exclusion and Flagging Rules

A DP is UNVERIFIED-CONFIRMED when Minerva exhausts all relevant source categories and finds no primary source. The DP's handling in analysis and synthesis depends on its origin classification:

| Origin Classification  | Definition                                                               | Handling in Analysis              | Handling in Synthesis                                                                                                                          |
| ---------------------- | ------------------------------------------------------------------------ | --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **FABRICATION**        | Number originates on SEO content farm or aggregator with no cited source | Exclude from DP Registry entirely | Do not cite. Note in Limitations: "Claimed figure [X] could not be traced to any primary source and is likely fabricated by aggregator sites." |
| **PAYWALLED_STUDY**    | Primary study exists but methodology and full data are behind paywall    | Include at Tier 3, LOW confidence | Cite with caveat: "Study exists ([firm, year]) but methodology unconfirmed."                                                                   |
| **GENUINE_GAP**        | Topic is too niche or new for primary research to exist                  | Include at Tier 6–7, LOW or flag  | Acknowledge in Limitations: "No primary data exists for [X]. Finding is directional only."                                                     |
| **VENDOR_SELF_REPORT** | Only source is the vendor making claims about their own product/market   | Tag [VENDOR CLAIM], LOW           | Flag conflict of interest; do not use for market sizing                                                                                        |
| **OUTDATED_SOURCE**    | Primary source existed but data is too old to be relevant                | Include at LOW; flag date         | Note staleness explicitly: "Data from [year]. May not reflect current state."                                                                  |

**Hard rule for FABRICATION:** A claim classified as FABRICATION by Minerva must never appear in the synthesis as evidence. It may be mentioned only in the Limitations section as an example of an unverifiable claim.

**Hard rule for PAYWALLED_STUDY:** The claim may be cited at LOW confidence with the explicit note that methodology is unconfirmed. It cannot be cited to support recommendations.

---

### 8.4 Confidence Propagation After Verification

Verification results affect not only individual DPs but any derived claims or themes that depended on them. Apply these propagation rules:

**Rule 1: Downgrade propagates to dependent claims**
If a DP that was MEDIUM is confirmed UNVERIFIED-CONFIRMED, any theme or insight that cited only that DP as evidence must be:

- Downgraded to LOW confidence, or
- Removed if FABRICATION-classified, or
- Flagged as single-source if other DPs still support the theme

**Rule 2: Upgrade propagates to corroborated themes**
If a DP is upgraded from UNVERIFIED to HIGH via Minerva, and other DPs already supported the same theme, the theme's overall confidence may be upgraded (but capped at the weakest remaining DP in the evidence set).

**Rule 3: Alternative sources are new DPs, not replacements**
When Minerva surfaces an alternative verified source for an UNVERIFIED-CONFIRMED claim, that alternative becomes a new supplementary DP (added to `_raw/` via Hermes follow-up, or directly to the DP Registry with Minerva as source). It does not replace the original UNVERIFIED DP in the registry — both are retained, with the original marked EXCLUDED.

**Rule 4: Confidence cannot be invented**
Verification can confirm, upgrade, downgrade, or exclude. It cannot create HIGH confidence where the underlying data is genuinely absent. If the best available source is Tier 4 with partial definition match, the maximum confidence after verification is MEDIUM — not HIGH.

---

### 8.5 Post-Verification Registry Notation

After Minerva completes, the Data Point Registry must be updated with a `verification` field for each investigated DP:

```
| DP     | Claim | Source | Tier | Confidence | Verification | Status  |
|--------|-------|--------|------|------------|--------------|---------|
| DP-001 | "..." | [Site] | 6    | UNVERIFIED | VERIFIED → Tier 1, HIGH (Gartner 2024) | Include |
| DP-002 | "..." | [Site] | 7    | UNVERIFIED | UNVERIFIED-CONFIRMED (FABRICATION) | Exclude |
| DP-003 | "..." | [Site] | 6    | UNVERIFIED | PARTIALLY VERIFIED → Tier 3, MEDIUM (paywalled) | Caveat |
| DP-004 | "..." | [Site] | 6    | LOW        | Not investigated (low impact) | Include with flag |
```

The `verification` column is the audit trail that connects Minerva's findings back to Athena's analysis and forward to Scribe's synthesis. Every claim that appears in the final synthesis must be traceable through this registry.

---

## 9. Counter-Evidence Classification & Search Arsenals

This section defines how Cassandra (Phase 5.5) classifies counter-arguments and which search arsenals to deploy per thesis type.

---

### 9.1 Counter-Argument Strength Ratings

Five strength ratings determine how counter-arguments appear in the final synthesis.

| Rating      | Definition                                                                | Synthesis placement                                     |
| ----------- | ------------------------------------------------------------------------- | ------------------------------------------------------- |
| FATAL       | If true, the core thesis collapses. Must surface to user before synthesis | STOP — user review required before Scribe runs          |
| SIGNIFICANT | Substantially limits scope or applicability of the thesis                 | Tensions section — addressed directly in synthesis body |
| CONTEXTUAL  | True under some conditions, not others                                    | Qualifying language on specific recommendations         |
| TEMPORAL    | Was true historically but may not apply now, or vice versa                | Trajectory notes alongside relevant claims              |
| MINOR       | Acknowledged but does not materially alter the thesis                     | Limitations section only                                |

**Steel-manning requirement:** Before rating any counter-argument, Cassandra must present it in its strongest possible form. A FATAL rating on a weak version of the argument is invalid. The question is: _if this objection is true and in its strongest form, does the thesis collapse?_

**Confidence in the counter-argument itself matters:**

- HIGH-confidence counter-evidence from Tier 1–2 sources → raise strength rating by one level if borderline
- LOW-confidence counter-evidence from Tier 5–7 sources → lower strength rating by one level if borderline
- If no primary source can be found for the counter-argument itself, apply the same Minerva logic: UNVERIFIED counter-arguments are flagged but weighted lower

---

### 9.2 Thesis-Type Search Arsenals

Select the arsenal matching the thesis type extracted from `_analysis.md`. Run the selected arsenal PLUS the Universal Queries and the Regulatory/Structural Risk Scan.

#### Market Growth Thesis

_"This market is growing / will grow significantly"_

Counter-search queries:

- `[market] market saturation [year]`
- `[market] growth slowdown stagnation [year]`
- `[market] failed to meet projections [year]`
- `[market] analyst downgrade forecast revision`
- `[market] substitution threat disruption [adjacent technology]`
- `[competitor category] market share decline`
- `[market] TAM overestimated rebuttal`
- `site:sec.gov [company in space] going concern impairment`

Base rate check: What % of analyst market growth forecasts for this sector/domain have proven accurate within 3 years?

#### Competitive Thesis

_"This competitor is weak / we have an advantage / the market is fragmented"_

Counter-search queries:

- `[competitor] product roadmap [year]`
- `[competitor] funding round investment [year]`
- `[competitor] partnership acquisition [year]`
- `[competitor] customer wins enterprise [year]`
- `[competitor] turnaround growth signal [year]`
- `[market] consolidation [year]`
- `[competitor] market share gain [year]`
- `[our advantage claimed] competitor alternative equivalent`

Base rate check: What % of "weak competitor" assessments in this category proved wrong within 18 months?

#### User Behavior Thesis

_"Users do / prefer / are willing to X"_

Counter-search queries:

- `[behavior claimed] churn abandonment rate`
- `[behavior claimed] adoption failure case study`
- `[product type] user resistance friction`
- `[behavior claimed] survey methodology criticism`
- `[behavior claimed] self-report vs actual behavior gap`
- `[product type] behavior change failure`
- `[market segment] price sensitivity [behavior opposite]`
- `[behavior claimed] replication failure contradicting study`

Base rate check (REQUIRED): What is the actual population-level rate of the behavior claimed? Find the denominator.

#### Strategic / GTM Thesis

_"This strategy / go-to-market approach will work"_

Counter-search queries:

- `[strategy type] failure case study [year]`
- `[GTM motion] customer acquisition cost increase [year]`
- `[distribution channel] saturation declining effectiveness [year]`
- `[strategy] worked [company] failed [similar company]`
- `[market segment] sales cycle lengthening [year]`
- `[strategy type] base rate success failure`
- `[GTM motion] competitive response retaliation`
- `[strategy] execution risk complexity underestimated`

Base rate check (REQUIRED): What % of companies that attempted this strategy in this segment achieved the claimed outcome? Find the base rate.

#### Technology Thesis

_"This technology is ready / will be adopted / is superior"_

Counter-search queries:

- `[technology] production failure limitation [year]`
- `[technology] scalability bottleneck cost at scale`
- `[technology] enterprise adoption barrier friction`
- `[technology] competing standard winning market`
- `[technology] Gartner trough disillusionment`
- `[technology] technical debt migration complexity`
- `[technology] security vulnerability compliance concern`
- `[technology] cost TCO underestimated hidden`

Base rate check: What is the typical adoption timeline for comparable technology categories?

#### Financial / ROI Thesis

_"The economics work / this investment will return X"_

Counter-search queries:

- `[model type] unit economics failure [year]`
- `[business model] contribution margin pressure [year]`
- `[investment thesis] assumptions questioned [year]`
- `[market] customer lifetime value declining`
- `[company type] payback period lengthening [year]`
- `[ROI claim] methodology criticism`
- `[financial model] sensitivity analysis downside`
- `site:sec.gov [comparable company] impairment write-down`

Base rate check: What is the median actual ROI for comparable investments in this category vs. projected?

#### Regulatory Thesis

_"The regulatory environment is favorable / we are compliant / regulation won't affect us"_

Counter-search queries:

- `[domain] regulatory risk [jurisdiction] [year]`
- `[activity] enforcement action fine [year]`
- `[domain] proposed regulation pending [year]`
- `[jurisdiction] [domain] compliance cost burden`
- `[domain] regulatory capture lobbying failure [year]`
- `[activity] banned restricted [jurisdiction] [year]`
- `[domain] international regulatory divergence`
- `[regulator] guidance warning [domain] [year]`

---

### 9.3 Universal Counter-Queries

Run regardless of thesis type:

1. `[thesis claim] criticism rebuttal counter-argument`
2. `[thesis claim] wrong incorrect misleading`
3. `[thesis claim] failed disappointed underperformed`
4. `[market/domain] bear case pessimistic outlook [year]`
5. `[market/domain] risks challenges headwinds [year]`
6. `[key claim] academic criticism study`
7. `site:reddit.com OR site:ycombinator.com [thesis topic] problems concerns`

---

### 9.4 Regulatory & Structural Risk Scan

Always runs, regardless of thesis type. Documents risks even if rated MINOR.

Search for each:

- Pending legislation affecting the domain
- Active regulatory investigations or enforcement actions
- International regulatory divergence (what's legal in one jurisdiction may not be in another)
- Structural risks: platform dependency, single-customer concentration, supply chain fragility
- Macro risks with documented mechanism (not vague "economic uncertainty")

Output: All risks listed in the Regulatory & Structural Risk Scan table in `_counterarguments.md`, even MINOR ones.

---

### 9.5 Base Rate Sourcing Standards

Base rate searches are REQUIRED for behavioral and strategic claims. Sources must meet these standards:

| Source type                                     | Acceptable for base rate? |
| ----------------------------------------------- | ------------------------- |
| Academic study with methodology and sample size | Yes (Tier 1–2)            |
| Government statistics or census data            | Yes (Tier 1)              |
| Industry association survey with methodology    | Yes with caveat (Tier 3)  |
| Analyst firm with stated methodology            | Yes with caveat (Tier 3)  |
| Media article citing unnamed "research"         | No                        |
| Company-published statistics                    | No (Tier 7)               |
| Single anecdote or case study                   | No                        |

If no acceptable base rate source exists: document in the No Counter-Evidence Register with search queries run. Do not invent a base rate.

---

### 9.6 No Counter-Evidence Register Standards

The No Counter-Evidence Register is not a placeholder — it is an audit trail showing the counter-evidence search was genuinely executed and returned nothing credible.

**A valid register entry requires:**

- Minimum 5 distinct search queries targeting the specific claim
- At minimum 2 different source types searched (e.g., academic + regulatory + practitioner forums)
- Date of search documented
- Result: "No credible counter-evidence found across [n] queries and [n] source types"

**Invalid register entry:**

- "No counter-evidence found" with no queries listed
- Search queries that are vague or not targeted at the specific claim
- Only one source type searched

A claim that survives a documented, systematic counter-evidence search can be stated with reinforced confidence in synthesis.

---

## 10. Quick Reference Tables

### Tier Summary

| Tier | Name                      | Trust       | Use For                       |
| ---- | ------------------------- | ----------- | ----------------------------- |
| 1    | Primary Research          | Highest     | Facts, citing as definitive   |
| 2    | Official Documentation    | High        | Facts about the entity        |
| 3    | Research with Methodology | High        | Data with appropriate caveats |
| 4    | Expert Analysis           | Medium-High | Interpretation, context       |
| 5    | Quality Journalism        | Medium      | Events, quotes, leads         |
| 6    | Aggregators               | Low         | Discovery only                |
| 7    | Unverified / Biased       | Lowest      | Signals only, never cite      |

### Confidence Quick Check (Post-Verification)

| Situation                                                        | Confidence |
| ---------------------------------------------------------------- | ---------- |
| Tier 1–3, methodology present, current data, no conflicts        | HIGH       |
| Tier 3–4, single source or minor limitations                     | MEDIUM     |
| Tier 5–6, or conflicts, or old data                              | LOW        |
| Echo chamber, no primary source, or Tier 7 only                  | UNVERIFIED |
| Minerva: VERIFIED → Tier 1–3 primary source found                | HIGH       |
| Minerva: PARTIALLY VERIFIED → paywalled / scope mismatch         | MEDIUM     |
| Minerva: UNVERIFIED-CONFIRMED (PAYWALLED / GENUINE GAP)          | LOW        |
| Minerva: UNVERIFIED-CONFIRMED (FABRICATION / VENDOR SELF-REPORT) | EXCLUDE    |

### Cassandra Counter-Argument Strength Quick Check

| Strength    | Synthesis action                                      | Blocker?                     |
| ----------- | ----------------------------------------------------- | ---------------------------- |
| FATAL       | Surface to user — do NOT invoke Scribe until resolved | Yes — user decision required |
| SIGNIFICANT | Tensions section — addressed directly in body         | No                           |
| CONTEXTUAL  | Qualifying language on specific recommendations       | No                           |
| TEMPORAL    | Trajectory notes beside relevant claims               | No                           |
| MINOR       | Limitations section only                              | No                           |
| None found  | Reinforce claim with higher confidence; note search   | No                           |

---

## 11. Changelog

| Version | Date       | Changes                                                                                                                       |
| ------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------- |
| 1.0     | 2024-01-27 | Initial framework                                                                                                             |
| 1.1     | 2026-04-11 | Added Section 8 (Verification Outcomes), updated Pitfall Quick Check, renumbered Quick Reference and Changelog                |
| 1.2     | 2026-04-11 | Added Section 9 (Counter-Evidence Classification & Search Arsenals), Cassandra strength quick check; renumbered to Section 11 |
| 1.3     | 2026-04-11 | Expanded Section 5 (Domain Adaptations) — mapped each domain to recommended Hermes variant with special rules per domain      |
| 1.4     | 2026-04-11 | Added Expert/Practitioner Knowledge domain to Section 5 — maps to pythia with credentialing and tier rules                    |
| 1.5     | 2026-04-11 | Added Temporal/Historical Analysis domain to Section 5 — maps to chronos with temporal metadata rules and pitfall catalog     |
