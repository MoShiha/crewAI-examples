# RICE Scoring

Score a feature or proposal using the RICE framework to produce a numeric priority signal grounded in evidence.

## Instructions

Apply the following steps to the feature described in the conversation or referenced file.

### Step 1 — Populate Each Dimension

| Dimension | Definition | Scale |
|---|---|---|
| **Reach** | How many developers are affected per quarter? | Absolute count |
| **Impact** | How much does it improve their workflow? | 1=minimal, 3=significant, 10=order-of-magnitude |
| **Confidence** | How certain are you in the Reach and Impact estimates? | 0–100% |
| **Effort** | Person-weeks to implement AND maintain for 12 months | Person-weeks |

**Formula: RICE Score = (Reach × Impact × Confidence) / Effort**

### Step 2 — Justify Each Score

For every dimension, provide one sentence of evidence. Never assert a number without a source (GitHub issues, user quotes, release notes, usage stats, search results).

### Step 3 — Compare Against Thresholds

| Score | Priority signal |
|---|---|
| > 100 | High — strong demand, low cost |
| 30–100 | Medium — validate before committing |
| < 30 | Low — deprioritise unless strategic |

## Output Format

```
## RICE Score: [Feature Name]

| Dimension | Value | Evidence |
|---|---|---|
| Reach | [N developers/quarter] | [source] |
| Impact | [1 / 3 / 10] | [rationale] |
| Confidence | [%] | [rationale] |
| Effort | [N person-weeks] | [rationale] |

**RICE Score = ([Reach] × [Impact] × [Confidence]) / [Effort] = [SCORE]**

**Priority signal:** High / Medium / Low

**Interpretation:** [One sentence on what this score means for prioritisation decisions.]
```

## Constraints

- Never assign Impact = 10 without evidence of order-of-magnitude workflow improvement
- Confidence must reflect actual evidence quality: use 30–50% when estimating from proxies
- Effort must cover 12 months of maintenance, not just initial implementation
- Always substitute real numbers into the formula — show the arithmetic
- Do not produce a score without evidence for at least Reach and Impact
