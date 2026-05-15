# MoSCoW Prioritization

Decompose a feature or proposal into independently-shippable units and classify each using MoSCoW to surface what must ship, what can wait, and what to drop.

## Instructions

Apply the following steps to the proposal described in the conversation or referenced file.

### Step 1 — Decompose First

Break the proposal into 2–6 component parts before classifying anything. Each component must:
- Solve one specific, nameable problem
- Be implementable without the others being merged first (where possible)
- Have a clear acceptance criterion

### Step 2 — Classify Each Component

| Tier | Criterion | Examples |
|---|---|---|
| **Must have** | Blocks the core use case without it. Ships in v1 or the feature is useless. | Core API, breaking change fix, required data model |
| **Should have** | Significantly improves the core use case. High value, but workaround exists. | Error messages, logging, CLI shorthand |
| **Could have** | Nice-to-have. Low effort, low risk to defer. | Extra config options, convenience aliases |
| **Won't have** | Out of scope for this proposal. Log separately or drop. | Adjacent features, future roadmap items |

**Decision rules:**
- If removing this component makes the feature non-functional → Must
- If removing it degrades quality significantly but the feature still works → Should
- If it improves polish but most users won't notice → Could
- If it requires a separate design decision → Won't (file separately)

### Step 3 — Validate the Decomposition

Check: can a developer ship the Must-haves alone and get value? If not, re-examine the Must list.

## Output Format

```
## MoSCoW Breakdown: [Feature Name]

### Must Have
| Component | Acceptance criterion | Est. effort |
|---|---|---|
| [name] | [testable criterion] | [S/M/L] |

### Should Have
| Component | Acceptance criterion | Est. effort |
|---|---|---|

### Could Have
| Component | Acceptance criterion | Est. effort |
|---|---|---|

### Won't Have (this proposal)
| Component | Reason | Where to track |
|---|---|---|

### Minimum Viable Scope
[One sentence: what ships in v1 and why that delivers value standalone.]
```

## Constraints

- Never mark something as Must Have just because it is desirable — apply the blocking criterion strictly
- Never produce a Must Have list with more than 4 items without justification
- Every Won't Have entry must have a reason and a suggested tracking location (new issue, separate proposal, or drop entirely)
- The Must-Have items alone must be shippable and useful
