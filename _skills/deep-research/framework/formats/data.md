# Scribe Format: Data

Zero prose paragraphs. All tables and JSON. If a field has no data, write `null` or `—`. Never infer a field value.

Save to `Research/[topic]/[YYYY-MM-DD]-[topic]-data.md`.

````markdown
# Research Data Output: [Topic]

## Metadata

```json
{
  "topic": "[topic-slug]",
  "date": "[YYYY-MM-DD]",
  "decision": "[One sentence]",
  "total_data_points": [N],
  "confidence_distribution": { "HIGH": [N], "MEDIUM": [N], "LOW": [N], "UNVERIFIED": [N], "UNVERIFIED_CONFIRMED": [N] },
  "angles_researched": [N],
  "fatal_counter_arguments": [N],
  "significant_counter_arguments": [N],
  "recommendation_confidence": "[HIGH | MEDIUM | LOW — capped at MEDIUM if fatal_counter_arguments > 0]",
  "cassandra_run": [true | false]
}
```

---

## Recommendation

```json
{
  "recommendation": "[One sentence — what to do]",
  "confidence": "[HIGH | MEDIUM | LOW]",
  "confidence_rationale": "[One sentence]",
  "primary_evidence_dp_ids": ["DP-XXX"],
  "qualifications": ["[CONTEXTUAL/TEMPORAL qualifications if any]"]
}
```

---

## Key Findings

| DP-ID  | Claim (verbatim) | Source   | Tier  | Confidence | Theme   | Status               |
| :----- | :--------------- | :------- | :---: | :--------: | :------ | :------------------- |
| DP-001 | "[exact quote]"  | [Source] | [1-7] |    HIGH    | [Theme] | VERIFIED             |
| DP-002 | "[exact quote]"  | [Source] | [1-7] |   MEDIUM   | [Theme] | UNVERIFIED_CONFIRMED |

---

## Counter-Arguments

| CA-ID  | Challenge (steel-manned) | Source   | Tier  |  Strength   | Affects Theme |
| :----- | :----------------------- | :------- | :---: | :---------: | :------------ |
| CA-001 | "[challenge]"            | [Source] | [1-7] |    FATAL    | [Theme]       |
| CA-002 | "[challenge]"            | [Source] | [1-7] | SIGNIFICANT | [Theme]       |

---

## Robust Claims (No Counter-Evidence Found)

| Claim   | Queries Run | Counter-Evidence Found | Confidence Implication         |
| :------ | :---------: | :--------------------: | :----------------------------- |
| [Claim] |     [N]     |         false          | Absence strengthens confidence |

---

## Gaps

| Gap   | Impact            | What Would Fill It   |
| :---- | :---------------- | :------------------- |
| [Gap] | [HIGH/MEDIUM/LOW] | [Source type needed] |

---

## Search Log Summary

| Angle   | Searcher   | Queries Run | DPs Collected | Tier 1-3 | Tier 6-7 |
| :------ | :--------- | :---------: | :-----------: | :------: | :------: |
| [Angle] | [hermes-X] |     [N]     |      [N]      |   [N]    |   [N]    |
````
