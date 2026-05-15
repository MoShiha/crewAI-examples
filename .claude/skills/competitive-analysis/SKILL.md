# Competitive Analysis

Map the competitive landscape for a feature or capability: who solves it, how well, and what gaps remain. Produces a feature parity matrix and a positioning quadrant diagram.

## Instructions

Analyse competitors and alternatives for the feature or domain named in the conversation.

### Step 1 — Identify the Competitor Set

Classify competitors into three tiers:
- **Direct**: frameworks or tools solving the same problem for the same developer persona
- **Indirect**: tools that solve it differently or for an adjacent persona
- **Emerging**: newer tools gaining traction that could become direct competitors

For each, check: does it solve this problem natively, via a plugin, or not at all?

### Step 2 — Build the Feature Parity Matrix

For each competitor, assess:
- Native support (out-of-the-box, no extra config)
- Integration path if not native (what does a developer have to do?)
- DX quality of that integration (scored 1–5: 1=painful, 5=delightful)
- Stability classification: Official / Community-maintained / Fragile-workaround

### Step 3 — Identify Strategic Implications

For each gap in the target framework:
- Does a competitor's solution reduce urgency to build natively? (If a well-maintained external library solves it, native support is lower urgency.)
- Does a competitor's approach set developer expectations that the target framework should match?
- Is there a positioning opportunity (differentiation) the target framework could exploit?

### Step 4 — Draw the Positioning Quadrant

Map competitors on two axes most relevant to the feature being analysed. Common axis pairs:
- Capability vs. Developer Accessibility
- Integration Depth vs. Setup Complexity
- Feature Completeness vs. Maintenance Burden

## Output Format

```
## Competitive Analysis: [Feature Name]

### Competitor Set
| Competitor | Tier | Relevance |
|---|---|---|
| [name] | Direct/Indirect/Emerging | [one line] |

### Feature Parity Matrix
| Framework | Native Support | Integration Path | DX Quality (1–5) | Stability |
|---|---|---|---|---|
| [name] | Yes/No/Partial | [description] | [score] | Official/Community/Fragile |

### Strategic Implications
- [Implication 1: what this means for build vs. integrate vs. contribute]
- [Implication 2: positioning opportunity or threat]

### Positioning Diagram
```mermaid
quadrantChart
    title [Title reflecting the axes chosen]
    x-axis Low [X-axis label] --> High [X-axis label]
    y-axis Low [Y-axis label] --> High [Y-axis label]
    quadrant-1 [Label]
    quadrant-2 [Label]
    quadrant-3 [Label]
    quadrant-4 [Label]
    FrameworkA: [0.x, 0.y]
    FrameworkB: [0.x, 0.y]
```

### Gap Summary
| Gap | Owner (which framework should fix it) | Urgency |
|---|---|---|
```

## Constraints

- Never assess a competitor's DX without checking what it actually does today (read docs or code, not marketing)
- Always classify integrations by stability — Official / Community-maintained / Fragile-workaround
- If a mature external library already solves the problem reliably, note that it reduces urgency for native support
- Quadrant axes must be labelled — do not use generic "good/bad" axes
- Include at least 3 competitors; if fewer exist, explain why the space is sparse
