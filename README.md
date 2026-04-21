# Deep Research Agents

A multi-agent deep research framework for **Claude Code** that produces verified, source-backed research with expert-level rigor.

> Accuracy over volume. Every claim needs a source. Judgment over procedures.

---

## What It Does

You give it a research topic. Nine specialized agents collaborate across five phases — planning, collection, QA, adversarial review, and synthesis — to produce a report you can trust.

---

## Agents

| Agent              | Role                                                                                               | Phase             |
| ------------------ | -------------------------------------------------------------------------------------------------- | ----------------- |
| **Oracle**         | Decomposes topic into research angles, assigns domains, writes the plan                            | 1 – Planning      |
| **Hermes**         | Web researcher across 6 domains (general, academic, financial, technical, competitive, regulatory) | 2 – Collection    |
| **Pythia**         | Extracts structured data points, stats, and signals                                                | 2 – Collection    |
| **Chronos**        | Validates recency, flags stale data, builds timelines                                              | 2 – Collection    |
| **Athena**         | Fact-checks claims, verifies sources, scores evidence quality                                      | 3 – QA            |
| **Athena-Analyze** | Deep pattern analysis and cross-angle synthesis                                                    | 3 – QA            |
| **Minerva**        | Hunts for missing sources, fills evidence gaps (conditional)                                       | 3 – QA            |
| **Cassandra**      | Devil's advocate — finds counter-arguments, flags FATAL objections                                 | 3.5 – Adversarial |
| **Scribe**         | Writes the final output in your chosen format                                                      | 4 – Synthesis     |

---

## Output Formats

Scribe supports 5 formats — set `Format preference` in `context.md`:

| Format      | Description                      |
| ----------- | -------------------------------- |
| `narrative` | Full research report (default)   |
| `brief`     | 400–550 word executive summary   |
| `data`      | Tables + JSON, zero prose        |
| `slides`    | 10–15 assertion-title slide deck |
| `memo`      | Formal decision memo             |

---

## Architecture

See [`architecture.excalidraw`](./architecture.excalidraw) for the full system diagram.  
Open in VS Code with the [Excalidraw extension](https://marketplace.visualstudio.com/items?itemName=pomdtr.excalidraw-editor) or drag to [excalidraw.com](https://excalidraw.com).

---

## Installation

1. **Copy the agents** into your Claude Code project root:

   ```
   your-project/
   ├── .claude/
   │   └── agents/       ← copy this folder
   └── _skills/
       └── deep-research/ ← copy this folder
   ```

2. Open Claude Code with that project as your working directory.

3. That's it — the agents are auto-discovered.

---

## How to Run

Open Claude Code in your project directory and either:

- Invoke the skill: type `/deep-research` in the chat
- Or ask Claude directly: _"Use the oracle agent to plan research on [your topic]"_

### Full pipeline flow

```
You → Oracle (writes _plan.md)
    → Hermes + Pythia + Chronos (parallel collection)
    → Athena (QA) + Minerva (conditional gap fill)
    → Cassandra (counter-arguments)
    → Scribe (final output)
```

### Running a single agent (smoke test)

```
Use the hermes agent to research: "SaaS pricing benchmarks 2025"
Domain: general
```

---

## Requirements

- **Claude Code** (CLI or desktop app)
- **Claude Max subscription** or Claude API with subagent access
- A research topic and a `context.md` file in your research folder

---

## context.md Template

Create this file in your research folder before starting:

```markdown
# Research Topic

[Your topic here]

# Research Goal

[What decision or question this research supports]

# Format preference

narrative

# Scope

- Time range: last 3 years
- Geography: [e.g., US, global]
- Depth: [e.g., high-level overview / deep dive]
```

---

## Project Structure

```
.claude/agents/         ← 9 agent definition files
_skills/deep-research/
├── SKILL.md            ← orchestration instructions
└── framework/
    ├── evidence-standards.md
    ├── output-standards.md
    ├── process.md
    └── quality-standards.md
```

---

## License

MIT
