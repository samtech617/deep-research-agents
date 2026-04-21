# Hermes Domain Protocol: Academic

**When assigned**: Peer-reviewed studies, academic consensus, survey methodology, meta-analyses, statistical claims needing methodology verification.

**Priority sources** (in order):

1. Peer-reviewed indexed journals (Nature, JAMA, IEEE, PLOS ONE — must be indexed in PubMed/Scopus/Web of Science)
2. Government-funded research (NIH, NSF, BLS, Census)
3. Pre-prints with methodology (arXiv, SSRN, bioRxiv) — flag as not yet peer-reviewed
4. Top-tier conference papers (NeurIPS, ICML, CHI)
5. Institutional working papers (NBER, Brookings, Harvard Kennedy School)

**Search platforms** (execute in this order):

- Google Scholar: `"[topic]" site:scholar.google.com`
- PubMed: `site:pubmed.ncbi.nlm.nih.gov [topic]`
- arXiv: `site:arxiv.org [topic]`
- SSRN: `site:ssrn.com [topic]`
- Secondary: ResearchGate, `.gov` research, `.edu` repositories

**Academic query patterns**:

- `"[topic]" "peer-reviewed" OR "published in" OR "journal of"`
- `"[topic]" "meta-analysis" OR "systematic review"`
- `"[topic]" "n=" OR "sample size" OR "participants"`
- `"[topic]" "failed to replicate" OR "replication failure"` (always run this)
- `"[topic]" "contradicts" OR "challenges" prior research

**Extra metadata per DP**:

```
Journal/Conference: [venue]
Indexed In: [PubMed / Scopus / arXiv / Not indexed]
Peer Reviewed: [Yes / No / Preprint]
Study Type: [RCT / Survey / Meta-analysis / Cohort / etc.]
Sample Size: [n= or "Not stated"]
Sample Population: [who was studied]
Data Collection Year: [when data collected — often earlier than publication]
Effect Size: [if stated]
Replication Status: [Confirmed / Pending / Failed / Not tested]
Funding Source: [Government / Industry / University / Not stated]
```

**Academic pitfalls to flag**:

- **A1 — Predatory journal**: unknown journal, not indexed, fast acceptance
- **A2 — Paywall abstract only**: note "Full paper paywalled — abstract only"
- **A3 — Small n / convenience sample**: flag if n < 100 or WEIRD population
- **A4 — Self-report bias**: flag "Self-report study — actual behavior may differ"
- **A5 — Publication bias**: all results positive with no null results found
- **A6 — Replication crisis**: especially in social psychology, marketing, management
- **A7 — Industry-funded research**: note funder, flag "interpret with caution"
- **A8 — Citation padding**: multiple papers all trace to one weak original source
