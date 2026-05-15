# OSS Contribution Strategy

Assess whether a proposed change is likely to be accepted by an OSS maintainer and recommend the best contribution path. Produces a recommendation and a decision flowchart.

## Instructions

Evaluate the proposal described in the conversation against OSS acceptance criteria.

### Step 1 — Commercial Conflict Check

Determine if the proposal overlaps with the maintainer's paid or commercial tier:
- If yes and it is not core to OSS: deprioritise or narrow scope
- If yes but it is foundational to OSS users: narrow the proposal to avoid the commercial boundary
- If no: proceed to scope check

### Step 2 — Scope and Reviewability Check

An OSS PR that cannot be reviewed in one sitting will be deprioritised. Assess:
- Can this ship as a single, focused PR?
- Does it require changes to more than 3 core files?
- Does it introduce a new mandatory dependency?
- Does it change a public API surface?

If the answer to multiple questions is yes, decompose before contributing.

### Step 3 — Maintainer Alignment Check

Search for prior art that signals maintainer intent:
- Has the maintainer merged something similar before? (precedent = strong signal)
- Are there open issues where the maintainer expressed interest?
- Does the roadmap or stated project direction support this?
- Is there a comment from a maintainer acknowledging the pain?

### Step 4 — Contribution Path Selection

| Path | When to use |
|---|---|
| **Upstream PR** | Small, focused, precedented, no commercial conflict |
| **Plugin / optional extra** | Adds a new optional dependency or integration |
| **Fork / extension package** | Complex, opinionated, or commercially sensitive |
| **Wrapper library** | Core is not going to merge it; external lib is the right home |
| **Decompose first** | Proposal is too large to review as a single PR |

### Step 5 — Framing Recommendation

When contributing upstream, frame the proposal to maximise acceptance:
- Quantify the DX improvement (steps saved, failure modes removed)
- Reference the prior art (mention merged PRs that set precedent)
- Address the maintenance cost proactively
- Identify the narrowest version of the change that still delivers value

## Output Format

```
## OSS Contribution Strategy: [Feature Name]

### Assessment Summary
| Check | Result | Notes |
|---|---|---|
| Commercial conflict | Yes/No/Partial | [detail] |
| Fits single PR | Yes/No | [detail] |
| Maintainer precedent | Yes/No/Unknown | [links to prior art] |
| Roadmap alignment | Yes/No/Unknown | [evidence] |

### Recommended Path
**[Path name]** — [one-sentence rationale]

### Contribution Decision Flow
```mermaid
flowchart TD
    A[Proposal: Feature Name] --> B{Commercial conflict?}
    B -->|Yes| C{Core to OSS users?}
    B -->|No| D{Fits single PR?}
    C -->|Yes| E[Narrow scope to avoid boundary]
    C -->|No| F[Deprioritise for OSS]
    D -->|No| G[Decompose into focused issues]
    D -->|Yes| H{Maintainer precedent?}
    H -->|Yes| I[File upstream PR]
    H -->|No| J{New mandatory dep?}
    J -->|Yes| K[Propose as optional extra / plugin]
    J -->|No| L[File upstream PR with framing guidance]
```

### Framing Notes for Maintainers
- [How to frame the proposal]
- [Precedent to reference]
- [Maintenance cost acknowledgement]

### Risks
| Risk | Likelihood | Mitigation |
|---|---|---|
```

## Constraints

- Never recommend an upstream PR without checking for commercial conflict first
- Always link to at least one prior merged PR as precedent if recommending upstream contribution
- If the proposal spans multiple PRs, always recommend decomposing first
- The decision flowchart must reflect the actual assessment, not the generic template — update node labels to match the specific proposal
