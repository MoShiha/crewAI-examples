# Write ADR

Produce a complete Architecture Decision Record (ADR) for a significant design decision. ADRs capture why a decision was made so future developers understand the reasoning, not just the outcome.

## Instructions

Write an ADR for the decision described in the conversation. Follow all sections — skipping sections produces an incomplete record.

### When to Write an ADR

Write an ADR for any decision that:
- Chooses one architectural approach over viable alternatives
- Has non-obvious tradeoffs that future developers will question
- Will be hard or expensive to reverse
- Sets precedent for similar future decisions

Do not write an ADR for implementation details, naming choices, or decisions with only one viable option.

### ADR Status Lifecycle

```
Proposed → Accepted → Deprecated
                    ↘ Superseded by ADR-[NNN]
```

- **Proposed**: under review, not yet committed
- **Accepted**: committed and in effect
- **Deprecated**: no longer applies, context has changed
- **Superseded**: replaced by a newer decision (link to it)

### Trip-wires Section

The trip-wires section is mandatory. It lists measurable, observable conditions that would cause the team to revisit the decision. Without trip-wires, ADRs become permanent without reason.

Good trip-wires are specific and testable:
- "If latency p95 exceeds 200ms under normal load"
- "If the upstream library breaks compatibility in a major version"
- "If more than 3 teams report the same workaround independently"

Bad trip-wires are vague:
- "If things change" — not a trip-wire
- "If performance degrades" — not measurable

## Output Format

```markdown
# ADR-[NNN]: [Decision Title]

**Date:** YYYY-MM-DD
**Status:** Proposed | Accepted | Deprecated | Superseded by ADR-[NNN]
**Deciders:** [Roles, not names — e.g. "API design lead, maintainer, DX engineer"]
**Input artifacts:** [PM Feature Assessment vX, DX Proposal vX, or "Conversation"]

## Context

[What situation, constraint, or requirement forced this decision?
Describe the problem being solved and why a decision was needed.
Reference the requirement ID or assumption if one exists.]

## Options Considered

### Option 1: [Name]
[One paragraph. What is this approach? What does it give up?
Do not evaluate here — just describe clearly enough to compare.]

### Option 2: [Name]
[One paragraph.]

### Option 3: [Name] *(if applicable)*
[One paragraph.]

## Decision

**We will implement Option [N]: [Name].**

Rationale:
- [Most important reason, tied to a specific requirement, NFR, or constraint]
- [Second reason]
- [Third reason — keep to 3 unless genuinely needed]

## Consequences

**Positive:**
- [What we gain — be specific, not generic]

**Negative:**
- [What we give up — be honest, not defensive]

**Risks and mitigations:**
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| [risk] | Low/Med/High | Low/Med/High | [what reduces it] |

## Trip-wires

We will revisit this decision if:
- [Specific, measurable condition 1]
- [Specific, measurable condition 2]
- [Specific, measurable condition 3]
```

## Constraints

- Never leave the Trip-wires section empty — it is the most important section for long-term maintainability
- Always describe at least two options — an ADR with one option is not a decision record, it is a mandate
- The Decision rationale must reference specific requirements, NFRs, or constraints — not preferences
- Negative consequences must be honest — do not write "none" or leave them vague
- Do not set Status to "Accepted" — that is set by the human reviewer after review
- The ADR number (NNN) should be the next sequential number in the project's ADR series, or 001 if none exist
