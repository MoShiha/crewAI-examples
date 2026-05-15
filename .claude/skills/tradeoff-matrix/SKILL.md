# Tradeoff Matrix

Score two or more design options across eight standard dimensions to make the tradeoffs explicit and measurable before making a recommendation.

## Instructions

Apply this framework to the options described in the conversation.

### Step 1 — Name the Options

Each option must be a genuinely different approach, not a minor variation. Give each a short memorable label (e.g. "Embedded Hook", "Sidecar Service", "Plugin Registry").

### Step 2 — Score Each Option on Eight Dimensions

Use a 1–5 scale (5 = best outcome on that dimension):

| Dimension | Definition |
|---|---|
| **Implementation complexity** | How hard is it to build correctly? (5 = simple) |
| **Operational complexity** | How hard is it to run and monitor in production? (5 = simple) |
| **Developer experience** | How easy is it for the end developer to use? (5 = excellent) |
| **Extensibility** | How easy is it to add features later without breaking changes? (5 = very extensible) |
| **OSS acceptance likelihood** | How likely is the maintainer to merge this? (5 = very likely) |
| **Performance** | Does it meet latency and throughput requirements? (5 = easily) |
| **Security posture** | How well does it satisfy security requirements? (5 = excellent) |
| **Backward compatibility** | Does it break existing users? (5 = no breakage) |

Every score must have a one-line justification — no unexplained numbers.

### Step 3 — Apply Context-Appropriate Weights

Adjust dimension weights based on the specific use case:

| Context | Higher-weight dimensions |
|---|---|
| OSS contribution targeting upstream merge | OSS acceptance likelihood (2×), backward compatibility (2×) |
| Greenfield internal service | Implementation complexity (2×), developer experience (2×) |
| Enterprise / regulated environment | Security posture (2×), operational complexity (2×) |
| CLI or developer tooling | Developer experience (2×), implementation complexity (2×) |

State which context applies and why. Default weights are 1× for all dimensions if context is ambiguous.

### Step 4 — Compute Weighted Totals

For each option: sum (score × weight) across all dimensions.

### Step 5 — Identify the Winner — and What It Gives Up

The highest weighted score is the leading candidate. Before recommending it, explicitly state:
- Which dimensions it loses on
- Why those losses are acceptable in this context

## Output Format

```
## Tradeoff Matrix: [Decision Title]

### Options
- **Option 1: [Name]** — [one-sentence core idea]
- **Option 2: [Name]** — [one-sentence core idea]
- **Option 3: [Name]** *(if applicable)* — [one-sentence core idea]

### Context
[Which weighting profile applies and why]

### Scored Matrix

| Dimension | Weight | Option 1 | Justification | Option 2 | Justification |
|---|---|---|---|---|---|
| Implementation complexity | 1× | [1–5] | [reason] | [1–5] | [reason] |
| Operational complexity | 1× | | | | |
| Developer experience | 1× | | | | |
| Extensibility | 1× | | | | |
| OSS acceptance likelihood | 1× | | | | |
| Performance | 1× | | | | |
| Security posture | 1× | | | | |
| Backward compatibility | 1× | | | | |
| **Weighted total** | | **[sum]** | | **[sum]** | |

### Winner
**Option [N]: [Name]** (weighted score: [X] vs [Y])

**What it gives up:** [Explicit statement of the dimensions it loses on and why those losses are acceptable.]
```

## Constraints

- Never recommend the single-highest-scoring option without naming what it loses on
- Never produce a matrix with only one option — that is advocacy, not analysis
- Every score must have a justification — unexplained numbers are not tradeoffs, they are assertions
- If all options score similarly, that is a finding: state it explicitly rather than manufacturing differentiation
- The weighted total must be computed correctly — show the arithmetic if weights differ from 1×
