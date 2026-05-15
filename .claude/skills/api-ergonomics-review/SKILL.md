# API Ergonomics Review

Evaluate an API or SDK surface against five ergonomics principles. Produces a scored assessment, a before/after code comparison, and a DX scoring summary.

## Instructions

Review the API described in the conversation or provided as code. Apply all five principles.

### The Five Principles

#### 1. Pit of Success
Does the default behaviour do the right thing? Can a developer use the API incorrectly without realising it?
- **Good**: defaults produce correct, safe, expected output
- **Bad**: defaults silently produce wrong output, or require opt-in for the safe path

#### 2. Progressive Disclosure
Can beginners ignore complexity that experts need?
- **Good**: simple use case needs 3 lines; advanced use case has escape hatches
- **Bad**: beginners must configure expert-level options to get any result

#### 3. Fail Fast
Does the API surface errors immediately, clearly, and close to the mistake?
- **Good**: misconfiguration raises a clear error at call time with actionable message
- **Bad**: misconfiguration causes a silent failure, runtime panic, or unhelpful traceback 10 calls later

#### 4. Consistency
Does the API follow the same patterns as the rest of the framework (naming, parameter order, return types)?
- **Good**: if you know one part of the API, you can predict the rest
- **Bad**: inconsistent naming, mixed paradigms, surprising return types

#### 5. Composability
Can the API be combined with other parts of the framework cleanly, without glue code?
- **Good**: outputs are inputs elsewhere; no format translation required
- **Bad**: output must be transformed before passing to the next logical step

### Scoring Each Principle

Score each principle 1–5 for each approach under review:
- **5**: principle fully satisfied
- **4**: minor gaps
- **3**: partially satisfied with noticeable friction
- **2**: significant gaps
- **1**: principle violated

## Output Format

### Per-Principle Assessment

```
## API Ergonomics Review: [API/Feature Name]

### Pit of Success
**Score: [1–5]**
[Observation: does the default do the right thing?]
[Evidence: code example or doc reference]

### Progressive Disclosure
**Score: [1–5]**
[Observation]
[Evidence]

### Fail Fast
**Score: [1–5]**
[Observation: what happens on misconfiguration?]
[Evidence: actual error message or lack thereof]

### Consistency
**Score: [1–5]**
[Observation: how does this compare to the rest of the framework?]
[Evidence]

### Composability
**Score: [1–5]**
[Observation]
[Evidence]
```

### DX Scoring Summary

```
| Principle | Score (1–5) |
|---|---|
| Pit of success | |
| Progressive disclosure | |
| Fail fast | |
| Consistency | |
| Composability | |
| **Overall DX** | **[avg]/5** |
```

### Before/After Code Comparison

```
### Before — Current API
[Minimal working code example showing the friction]

### After — Proposed API
[Minimal working code example showing the improvement]

### What changed
- Setup steps: [N] → [N]
- Concepts to learn: [N] → [N]
- Lines of code: [N] → [N]
- Error clarity: [description of improvement]
```

## Constraints

- Every score must cite a specific code example or doc reference — no abstract assessments
- The before/after comparison must use real code, not pseudocode
- If reviewing two approaches, score both on all five principles using the same evidence standards
- Do not call an API "simple" without checking whether simplicity comes at the cost of reliability or debuggability — those are separate axes
- The overall DX score is the average of all five — do not weight without justification
