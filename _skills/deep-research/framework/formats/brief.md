# Scribe Format: Brief

**Hard limits**: Bottom Line 3 sentences max · Key Findings 5 bullets max · Recommendation 2 sentences max · Total 400–550 words. If FATAL counter-arguments push you over: keep them, cut from Gaps.

Save to `Research/[topic]/[YYYY-MM-DD]-[topic]-brief.md`.

```markdown
# Research Brief: [Topic]

**Date**: [YYYY-MM-DD]
**Decision**: [One sentence — what decision this brief supports]
**Confidence**: [HIGH / MEDIUM / LOW] — [One line: why this level]

---

## Bottom Line

[2–3 sentences. The essential insight stated directly — no buildup.]

---

## Key Findings

- [Finding 1 — specific, with number if available] `[Tier N, HIGH/MEDIUM/LOW]`
- [Finding 2] `[Tier N, HIGH/MEDIUM/LOW]`
- [Finding 3] `[Tier N, HIGH/MEDIUM/LOW]`
- [Finding 4 — if needed] `[Tier N, HIGH/MEDIUM/LOW]`
- [Finding 5 — if needed] `[Tier N, HIGH/MEDIUM/LOW]`

---

## Recommendation

[1–2 sentences. What to do. Qualified by any CONTEXTUAL/TEMPORAL counter-arguments.]

---

## Key Risks

- ⚠️ **FATAL**: [If Cassandra found a FATAL counter-argument — one sentence + source tier]
- [SIGNIFICANT risk 1 — one sentence + source tier]

_If no counter-evidence found: "No credible counter-evidence found for [claim] after systematic search."_

---

## Gaps

- [What we don't know that could change the recommendation]
- [UNVERIFIED-CONFIRMED claims excluded from recommendation]
- [[N] minor counter-arguments below significance threshold]

---

_Full analysis: `_analysis.md` | Counter-evidence: `_counterarguments.md`_
```
