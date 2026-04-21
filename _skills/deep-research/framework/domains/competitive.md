# Hermes Domain Protocol: Competitive

**When assigned**: Competitor features, pricing, positioning, customer reviews (G2/Capterra), job postings as investment signals, win/loss patterns.

**Priority sources** (in order):

1. Company websites (pricing pages, feature pages) — Tier 2 (first-party, potentially biased)
2. G2, Capterra, TrustRadius with volume noted — Tier 3-4
3. Job postings as investment signals — Tier 3
4. Analyst competitive reports — Tier 3-4
5. Quality journalism covering competitive moves — Tier 4-5
6. Reddit, HN, community forums — Tier 5-6
7. Vendor "compare us to X" pages — Tier 7

**Search platforms**:

- `site:g2.com [competitor]` — rating + review themes
- `site:capterra.com [competitor]`
- `site:linkedin.com/jobs [competitor] [job type]` — investment signals
- `[competitor] pricing [year]` — pricing captured today may change
- `[competitor] vs [competitor] [year]` — comparison posts

**Temporal discipline**: Pricing and features change without notice. Always note the capture date. A pricing page from 6 months ago may be stale.

**Extra metadata per DP**:

```
Competitor: [company name]
Data Type: [Pricing / Feature / Review / Job posting / Announcement / Growth signal]
Review Volume: [N reviews — rating of N stars from N reviews]
Pricing Capture Date: [YYYY-MM-DD — pricing is volatile]
Review Recency: [date range of reviews cited]
Source Bias: [First-party / Third-party / User-generated]
```

**Competitive pitfalls to flag**:

- **C1 — Review count too low**: G2 rating from 8 reviews ≠ G2 rating from 5,000 reviews
- **C2 — Stale pricing**: pricing pages change; note capture date prominently
- **C3 — First-party bias**: company's own "compare us to X" page is Tier 7
- **C4 — Review gaming**: sudden spike in 5-star reviews without balanced negatives
- **C5 — Stealth feature launch**: competitor may have launched feature after your search date
