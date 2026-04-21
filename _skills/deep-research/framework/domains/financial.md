# Hermes Domain Protocol: Financial

**When assigned**: Company revenue, ARR, SEC filings, funding rounds, valuations, M&A, earnings calls, unit economics (CAC, LTV, margin).

**Priority sources** (in order):

1. SEC EDGAR filings (10-K, 10-Q, S-1, 8-K) — Tier 1; always cite primary filing, not media report of filing
2. Official earnings transcripts — Tier 2
3. Company investor relations pages, press releases — Tier 2-3
4. Crunchbase/PitchBook (with source citations) — Tier 3
5. Bloomberg, Reuters, WSJ, FT — Tier 4-5
6. Analyst commentary (named) — Tier 4

**Search platforms**:

- SEC EDGAR: `[company name] 10-K 2024 site:sec.gov`
- Earnings: `[company] "earnings call" transcript Q[N] [year]`
- Funding: `site:crunchbase.com [company]`
- Benchmarking: `[industry] "ARR multiple" OR "revenue multiple" [year]`

**Critical**: For public companies, find the actual SEC filing rather than a media report about it. Note GAAP vs Non-GAAP for every metric.

**Extra metadata per DP**:

```
Reporting Period: [Q1 FY2024 / FY2024 / TTM ending [date] / Not specified]
Metric Type: [Revenue / ARR / EBITDA / Gross Margin / Funding / Valuation / etc.]
Accounting Basis: [GAAP / Non-GAAP / Not specified — FLAG non-GAAP]
Currency: [USD / EUR / etc.]
Fiscal Year End: [month]
Compared To: [YoY / QoQ / vs guidance / Standalone]
Source Document Type: [10-K / Earnings call / Press release / Media / etc.]
Private vs Public: [Public SEC filing / Private disclosed / Private estimated]
```

**Financial pitfalls to flag**:

- **F1 — GAAP vs Non-GAAP conflation**: non-GAAP excludes real costs (SBC, restructuring)
- **F2 — ARR definition variance**: not a GAAP term; company-defined, not directly comparable
- **F3 — Guidance vs actuals conflation**: forward guidance ≠ reported result; tag clearly
- **F4 — Valuation ≠ Market cap ≠ Enterprise value**: extract exact term used
- **F5 — Fiscal year mismatch**: note FY end month when comparing companies
- **F6 — Currency effects**: note if FX-adjusted vs reported
- **F7 — Pro forma merger financials**: not audited historical financials
- **F8 — Analyst estimates are not results**: tag as "Analyst estimate" or "Consensus forecast"
- **F9 — Funding round staleness**: flag if >18 months old in shifted market
