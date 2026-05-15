# Developer Journey Map

Map the end-to-end developer experience for a feature or integration across four lifecycle stages and four developer personas. Produces a Mermaid journey diagram and a friction inventory.

## Instructions

Map the journey described in the conversation using the structure below.

### Step 1 — Identify the Journey Scope

Define:
- What task is the developer trying to accomplish?
- Where does the journey start? (first awareness / discovery)
- Where does the journey end? (feature in production)

### Step 2 — Map the Four Stages

For each stage, list every step a developer must take. Count: number of concepts to learn, config values to set, API calls to make, files to create.

| Stage | What happens here |
|---|---|
| **Discovery** | Finding docs, understanding the concept, deciding whether to use it |
| **Setup** | Installing dependencies, configuring credentials, project scaffolding |
| **First Use** | Writing the first working example, hitting the first error, getting a result |
| **Production** | Adding error handling, testing edge cases, deploying, monitoring |

### Step 3 — Score Each Step Per Persona

Score each step 1–5 (1 = painful, 5 = delightful) for each relevant persona:

| Persona | Definition | Primary need |
|---|---|---|
| **Beginner/Prototyper** | New to the framework, wants results fast | Zero-config defaults, clear error messages |
| **Intermediate Builder** | Building production pipelines, needs reliability | Explicit APIs, testable behaviour, good logging |
| **Enterprise/Compliance** | Regulated environment, audit requirements | Versioning, approval workflows, data governance |
| **OSS Contributor** | Wants to improve the framework | Clear contribution path, maintainer responsiveness |

Only include personas that are relevant to the feature under review.

### Step 4 — Identify Friction Points and Delight Moments

- **Friction point**: any step scored ≤ 2 by any persona, or where the happy path breaks
- **Delight moment**: any step scored 5, or where the framework does the right thing without being asked

## Output Format

### Journey Diagram (Mermaid)

```mermaid
journey
    title Developer Journey: [Feature Name]
    section Discovery
      [Step name]: [score]: [Persona]
      [Step name]: [score]: [Persona]
    section Setup
      [Step name]: [score]: [Persona]
    section First Use
      [Step name]: [score]: [Persona]
      [Step name]: [score]: [Persona]
    section Production
      [Step name]: [score]: [Persona]
```

*(Score 1–5: 1=painful, 5=delightful. List only the most relevant persona per step.)*

### Friction Inventory

```
## Friction Inventory: [Feature Name]

| Stage | Step | Score | Persona | Friction type | Implication |
|---|---|---|---|---|---|
| [stage] | [step] | [1–2] | [persona] | Missing docs / Poor error msg / Complex setup / No default | [What this costs the developer] |

## Delight Moments
| Stage | Step | Score | Why it works |
|---|---|---|---|

## Summary
- Total steps in happy path: N
- Steps scored ≤ 2 (friction): N
- Most affected persona: [name]
- Biggest single friction point: [description]
```

## Constraints

- Every score must be justified — do not assign numbers without a rationale
- Always check what error messages actually say (read the code or docs) before scoring debuggability
- Do not score personas that are not relevant to the feature under review
- The journey diagram must cover all four stages even if some have only one step
- Identify at least one delight moment — if none exist, that is a significant finding worth highlighting
