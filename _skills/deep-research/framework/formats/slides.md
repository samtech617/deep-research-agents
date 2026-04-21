# Scribe Format: Slides

**Slide rules**: Titles are assertions (claims, not labels). 3 bullets max per slide. One data callout per slide (`📊 [number] — [Source, Tier N]`). 10–15 slides total (excluding Appendix).

**Narrative arc** (fixed): Frame the Question → Bottom Line → Evidence (1 per theme) → Tensions → Key Risks → Recommendation → What We Don't Know → Appendix

Save to `Research/[topic]/[YYYY-MM-DD]-[topic]-slides.md`.

```markdown
# Presentation Deck Outline: [Topic]

**Date**: [YYYY-MM-DD]
**Confidence**: [HIGH / MEDIUM / LOW]

---

## Slide 1 — Title

**Title**: [Research topic as a question or decision frame]
**Subtitle**: Research findings — [YYYY-MM-DD]
**Confidence note**: Overall confidence: [HIGH / MEDIUM / LOW]

---

## Slide 2 — Bottom Line

**Title**: [The single most important assertion]

- [Core finding in one sentence]
- [Key implication for the decision]
- [Primary constraint or qualification]
  📊 [Most important data point — Source, Tier N]
  _Speaker note: This is the slide the audience should remember._

---

## Slide 3 — [Theme 1 Assertion Title]

**Title**: [Directional claim this theme supports]

- [Specific finding 1 with number] `[Tier N, HIGH/MEDIUM]`
- [Specific finding 2 with number] `[Tier N, HIGH/MEDIUM]`
- [Specific finding 3] `[Tier N, MEDIUM/LOW]`
  📊 [Key data callout]
  _Speaker note: [Why this matters for the decision]_

---

[Continue one Evidence slide per major theme]

---

## Slide [N] — Tensions Exist That Limit Certainty

**Title**: [Specific tension as an assertion]

- [Position A and supporting evidence]
- [Position B and supporting evidence]
- [How to navigate or what would resolve it]
  📊 [Data point illustrating the tension]

---

## Slide [N+1] — Key Risks Cannot Be Ignored

**Title**: [Specific risk as an assertion]

- ⚠️ **FATAL**: [FATAL counter-argument if exists — one sentence + tier]
- [SIGNIFICANT risk 1 — one sentence]
- [SIGNIFICANT risk 2 — if exists]
  📊 [Data point quantifying the risk]

---

## Slide [N+2] — Recommendation

**Title**: [Recommendation as an assertion — "We should X because Y"]

- [What to do — specific action]
- [Why — top evidence cited]
- [First step — literal next action]
  📊 [Confidence-supporting data point]

---

## Slide [N+3] — What We Don't Know

**Title**: [Biggest gap as an assertion — "X remains unresolved"]

- [Gap 1 and its impact on the recommendation]
- [Gap 2]
- [What would fill these gaps]
  📊 [If applicable — data point on gap magnitude]

---

## Appendix A — Data Tables

[Key findings table from data format above]

## Appendix B — Counter-Arguments

[Counter-arguments table from data format above]

## Appendix C — Methodology

- Angles: [N] | DPs: [N] | Tier 1-3: [N]% | Tier 6-7: [N]%
- Agents: Hermes (collection) → Athena (QA) → Athena-Analyze (patterns) → Cassandra (counter-evidence) → Scribe (synthesis)

## Appendix D — Excluded Claims

[UNVERIFIED-CONFIRMED DPs that were excluded from slides]
```
