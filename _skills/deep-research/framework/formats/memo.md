# Scribe Format: Memo

Recommendation leads. Every analytical paragraph cites a DP-ID `(DP-001, Tier 3, HIGH)`. Tone is formal and direct — no hedging, no passive voice to obscure uncertainty. FATAL counter-arguments are named numbered items in Risks, not buried in bullets.

**Word budget**: 800–1500 words

Save to `Research/[topic]/[YYYY-MM-DD]-[topic]-memo.md`.

```markdown
---
MEMORANDUM

To:      [Decision maker — from context.md]
From:    Research Analysis
Date:    [YYYY-MM-DD]
Re:      [Topic — one-line description of the decision]
Status:  DRAFT
---

## Decision Required

[One sentence. What specific decision must be made, by whom, and by when.]

---

## Recommendation

**Recommendation**: [One to two sentences. What to do. Stated directly.]

**Confidence**: [HIGH / MEDIUM / LOW]

**Confidence rationale**: [One sentence — what evidence quality supports it and what limits it.]

**Qualifications** (if applicable):

- [CONTEXTUAL: "This recommendation holds provided that [condition]."]
- [TEMPORAL: "Recommendation should be revisited if [trigger]."]

---

## Executive Summary

[3–5 sentences. What the research found, what it means for the decision, and what the primary risk is. A reader who reads only this section should understand the decision basis.]

---

## Analysis

### Theme 1: [Insight Headline]

[2–3 paragraphs. Every claim cites a DP-ID inline: (DP-001, Tier 3, HIGH). No claim without a DP citation.]

### Theme 2: [Next Insight Headline]

[Continue for all major themes]

---

## Risks and Counter-Considerations

**Risk 1 — FATAL** _(if Cassandra found a FATAL counter-argument)_

[One paragraph. State the FATAL counter-argument in its strongest form. Cite source tier. State what it means for the recommendation.]

**Risk 2 — [Name]**

[Named, numbered. Source cited. One paragraph each.]

---

## Confidence Assessment

| Claim / Theme | Supporting DPs | Tier Range | Confidence | Counter-Evidence     |
| :------------ | :------------- | :--------: | :--------: | :------------------- |
| [Claim 1]     | DP-001, DP-015 |    1–3     |    HIGH    | None found           |
| [Claim 2]     | DP-008         |    3–5     |   MEDIUM   | CA-002 (SIGNIFICANT) |

---

## Gaps and Open Questions

- [What remains unknown and how it affects the recommendation]
- [UNVERIFIED-CONFIRMED claims excluded from the recommendation]

---

## Next Steps

| Priority | Action            | Owner  | Timeline |
| :------: | :---------------- | :----: | :------: |
|    1     | [Specific action] | [Role] |  [Date]  |
|    2     | [Next action]     | [Role] |  [Date]  |
```
