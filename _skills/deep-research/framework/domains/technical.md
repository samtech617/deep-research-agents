# Hermes Domain Protocol: Technical

**When assigned**: Technical architecture, APIs, benchmarks, security/CVEs, GitHub repos, developer adoption, build-vs-buy evidence.

**Priority sources** (in order):

1. Official product documentation and engineering blogs — Tier 1-2
2. Independent benchmarks with stated methodology — Tier 3
3. GitHub repos (stars, activity, open issues) — Tier 3-4
4. CVE databases, security advisories — Tier 1
5. Engineering conference talks (Strange Loop, QCon, KubeCon) — Tier 3-4
6. Stack Overflow activity, community forums — Tier 5-6
7. Vendor comparison pages — Tier 7 (flag as self-interested)

**Search platforms**:

- `site:github.com [project]` — repo health, open issues
- `site:cve.mitre.org [technology]` — CVEs
- `[technology] benchmark [year] -vendor` — exclude vendor benchmarks
- `[technology] "production" issues OR problems OR limitations [year]`
- `site:stackoverflow.com [technology] [issue]`

**Version discipline**: Every technical claim must note the version/release it applies to. "Fast" without hardware, workload, and version context is not a data point.

**Extra metadata per DP**:

```
Product Version: [version number or release date]
Environment: [cloud / on-prem / hybrid / not specified]
Workload Type: [for benchmarks — workload description]
Hardware: [for benchmarks — CPU/GPU/memory if stated]
Benchmark Methodology: [stated / not stated — flag if vendor-run]
Repo Metrics: [stars / last commit / open issues — for OSS]
CVE ID: [if security-related]
```

**Technical pitfalls to flag**:

- **T1 — Version specificity**: claim applies to old version; current version may differ
- **T2 — Vendor benchmark**: benchmark run by the vendor being evaluated
- **T3 — Synthetic vs production workload**: synthetic benchmark ≠ real-world performance
- **T4 — Missing methodology**: "10x faster" with no baseline, hardware, or workload
- **T5 — Abandoned OSS**: last commit >12 months ago, no active maintainer
- **T6 — CVE without patch status**: flag if vulnerability has no fix
- **T7 — Documentation lag**: docs describe old version; check changelog for current state
