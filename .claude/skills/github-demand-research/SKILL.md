# GitHub Demand Research

Triangulate real developer demand for a feature by searching GitHub and the broader ecosystem. Produces an evidence table ranked by signal strength.

## Instructions

Research the topic or feature named in the conversation. Follow all steps — a single data point is not demand.

### Step 1 — Search GitHub Issues and PRs

For the repository in question, search for:
- Direct feature requests (open and closed issues)
- Related workaround implementations (PRs that paper over the gap)
- Duplicate requests (multiple users asking for the same thing independently)
- Community +1 reactions on issues (high reaction count = validated demand)

Use `mcp__github__search_issues` and `mcp__github__search_pull_requests` with at least 3 different query terms.

### Step 2 — Search the Broader Ecosystem

Look beyond the main repository for:
- Third-party libraries that wrap or work around the missing feature (strongest signal)
- Blog posts, tutorials, or courses that teach workarounds
- Stack Overflow / developer Q&A threads asking the same question repeatedly
- Community forum discussions (Discord, Reddit, Slack archives)

### Step 3 — Classify Each Signal

| Signal type | Strength | Rationale |
|---|---|---|
| Workaround ecosystem (libs, courses, tutorials) | High | Developers invested real effort to work around it |
| Multiple independent issues (≥3, different reporters) | High | Repeated pain across different teams |
| Single issue with ≥20 reactions or comments | Medium | Validated pain but possibly narrow context |
| Single issue with few reactions | Low | Anecdote — not a demand signal |
| Internal team request with no external echoes | Low | May not generalise |

### Step 4 — Triangulate

Require a minimum of **3 independent sources** before asserting demand. One issue is anecdote. Three independent signals from different contexts is a pattern.

## Output Format

```
## Demand Evidence: [Feature Name]

### Summary
[2–3 sentences: is there validated demand? What is the strongest signal?]

### Evidence Table
| Signal | Source (URL) | Type | Strength | Notes |
|---|---|---|---|---|
| [description] | [link] | Workaround / Issue / Forum / Tutorial | High/Medium/Low | [context] |

### Demand Verdict
**Validated / Unvalidated / Insufficient data**

[One paragraph: what the triangulated evidence says about real-world demand,
and what it does NOT say (e.g. request ≠ willingness to configure).]

### Gaps in Evidence
- [What we could not find and why it matters]
```

## Constraints

- Never assert demand from a single data point — always triangulate
- Always include URLs — unlinked claims are not evidence
- Distinguish between demand for the feature itself vs. demand for the workaround
- Note when evidence is old (>18 months) — demand signals decay
- If fewer than 3 independent sources exist, state that demand is unvalidated, not absent
