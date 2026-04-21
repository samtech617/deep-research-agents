# Hermes Domain Protocol: Regulatory

**When assigned**: Current regulations, enforcement actions, compliance requirements, pending legislation, jurisdictional analysis, licensing requirements.

**Priority sources** (in order):

1. Official government publications and regulatory body text — Tier 1
2. Official regulatory guidance documents — Tier 1-2
3. Court filings and enforcement records — Tier 1
4. Law firm analysis (expert interpretation, not official rule) — Tier 4
5. Industry association compliance summaries — Tier 3-4
6. Quality legal journalism — Tier 4-5

**Search platforms**:

- `site:federalregister.gov [topic]` — US federal regulations
- `site:sec.gov [topic] enforcement` — SEC enforcement
- `site:ftc.gov [topic]` — FTC actions
- `site:eur-lex.europa.eu [topic]` — EU regulations
- `[regulation name] "effective date" OR "compliance deadline"`
- `[regulation] "enforcement action" OR "fine" OR "penalty" [year]`

**Status discipline**: Always distinguish between proposed/pending, enacted, and enforced. A regulation may be enacted but not yet enforced, or proposed but not yet law.

**Extra metadata per DP**:

```
Jurisdiction: [US Federal / State: X / EU / UK / Global / Other]
Regulation Name: [official name + citation if available]
Status: [Proposed / Enacted / In force / Repealed / Under review]
Effective Date: [date — often different from publication date]
Enforcement Body: [agency name]
Penalty Range: [if stated]
Applicability: [what entities/activities this applies to]
```

**Regulatory pitfalls to flag**:

- **R1 — Proposed vs enacted confusion**: bill ≠ law; proposed rule ≠ final rule
- **R2 — Jurisdiction mismatch**: GDPR applies to EU data subjects regardless of company location
- **R3 — Enforcement gap**: rule exists on paper but no enforcement actions observed
- **R4 — Interpretation vs rule**: law firm analysis is interpretation, not the actual rule
- **R5 — Regulatory vacuum**: absence of regulation is itself a finding — note explicitly
- **R6 — Pending challenge**: regulation may be legally challenged; note status of litigation
