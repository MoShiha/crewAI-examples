# Mermaid Diagram

Generate a validated Mermaid diagram for a system, flow, or data model. Selects the appropriate diagram type, applies the correct template, and validates syntax before output.

## Instructions

Generate the diagram described in the conversation. Follow the selection guide to choose the right type, then apply the corresponding template.

### Step 1 — Select the Diagram Type

| Use case | Diagram type |
|---|---|
| System in its environment (actors, external systems) | C4 Context |
| Deployable units and their relationships | C4 Container |
| How components interact over time (API calls, async flows) | Sequence |
| How data moves between components | Data Flow (flowchart LR) |
| Persistent data model and relationships | Entity-Relationship (erDiagram) |
| Lifecycle of a stateful process | State Machine (stateDiagram-v2) |
| Credential resolution and authorization paths | Auth/Authz Flow (sequence) |
| Where things run (machines, tiers, services) | Deployment (flowchart TD) |
| Developer experience across lifecycle stages | Developer Journey (journey) |
| Competitor or feature positioning | Positioning Quadrant (quadrantChart) |

### Step 2 — Apply the Template

Use the template for the selected type below. Replace all placeholder text with real content.

### Step 3 — Validate

After generating the diagram, validate it using `mcp__8069a337-d47e-46b6-aa35-9888bd860125__validate_and_render_mermaid_diagram`. Fix any syntax errors before returning the output.

---

## Templates

### C4 Context Diagram
```mermaid
C4Context
    title System Context: [Feature Name]
    Person(user, "[User role]", "[What they do]")
    System(target, "[Target System]", "[What it does]")
    System_Ext(extA, "[External System A]", "[Role]")
    System_Ext(extB, "[External System B]", "[Role]")

    Rel(user, target, "[Action]")
    Rel(target, extA, "[Interaction]")
    Rel(target, extB, "[Interaction]")
```

### C4 Container Diagram
```mermaid
C4Container
    title Container Diagram: [Feature Name]
    Person(user, "[User role]")
    Container(cA, "[Container A]", "[Technology]", "[Responsibility]")
    Container(cB, "[Container B]", "[Technology]", "[Responsibility]")
    ContainerDb(db, "[Data Store]", "[Technology]", "[What it holds]")
    System_Ext(ext, "[External System]", "[Role]")

    Rel(user, cA, "[Action]")
    Rel(cA, cB, "[Interaction]")
    Rel(cB, db, "[Reads/Writes]")
    Rel(cB, ext, "[Calls]")
```

### Sequence Diagram
```mermaid
sequenceDiagram
    autonumber
    actor UserRole as [User Role]
    participant A as [Component A]
    participant B as [Component B]
    participant C as [Component C]

    UserRole->>A: [action]
    A->>B: [call]
    activate B
    B->>C: [call]
    C-->>B: [response]
    B-->>A: [response]
    deactivate B
    A-->>UserRole: [result]
```

### Data Flow Diagram
```mermaid
flowchart LR
    subgraph Input["Input Sources"]
        A[[Source A]]
        B[[Source B]]
    end

    subgraph Processing["Processing"]
        C[Step 1]
        D[Step 2]
        E[Step 3]
    end

    subgraph Output["Output"]
        F[(Store)]
        G[Report]
    end

    A --> C
    B --> D
    C --> D
    D --> E
    E --> F
    E --> G
```

### Entity-Relationship Diagram
```mermaid
erDiagram
    ENTITY_A {
        string id PK
        string field_one
        datetime created_at
    }

    ENTITY_B {
        string id PK
        string entity_a_id FK
        string field_two
        bool is_active
    }

    ENTITY_A ||--o{ ENTITY_B : "has many"
```

### State Machine
```mermaid
stateDiagram-v2
    [*] --> Idle

    Idle --> Processing : trigger event
    Processing --> Complete : success
    Processing --> Error : failure

    Complete --> Idle : reset
    Error --> Idle : acknowledged

    state Processing {
        [*] --> Step1
        Step1 --> Step2
        Step2 --> [*]
    }
```

### Auth/Authz Flow
```mermaid
sequenceDiagram
    autonumber
    actor User as [User/Client]
    participant Service as [Service]
    participant Auth as [Auth Provider]
    participant Resource as [Resource]

    User->>Service: request with credentials
    Service->>Auth: validate credentials

    alt Valid credentials
        Auth-->>Service: identity confirmed
        Service->>Resource: authorized request
        Resource-->>Service: data
        Service-->>User: 200 OK + data
    else Invalid credentials
        Auth-->>Service: 401 Unauthorized
        Service-->>User: 401 with instructions
    else Insufficient permissions
        Auth-->>Service: 403 Forbidden
        Service-->>User: 403 Forbidden
    end
```

### Deployment Diagram
```mermaid
flowchart TD
    subgraph TierA["[Tier A — e.g. Developer Machine]"]
        A[[Component A]]
        B[[Component B]]
    end

    subgraph TierB["[Tier B — e.g. Remote Services]"]
        C[[External Service]]
    end

    subgraph TierC["[Tier C — Optional]"]
        D[[Optional Component]]
    end

    A --> B
    B -->|HTTPS| C
    B -.->|optional| D
```

### Developer Journey
```mermaid
journey
    title Developer Journey: [Feature Name]
    section Discovery
      [Step]: [score]: [Persona]
    section Setup
      [Step]: [score]: [Persona]
    section First Use
      [Step]: [score]: [Persona]
    section Production
      [Step]: [score]: [Persona]
```

### Positioning Quadrant
```mermaid
quadrantChart
    title [Title]
    x-axis Low [X label] --> High [X label]
    y-axis Low [Y label] --> High [Y label]
    quadrant-1 [Label]
    quadrant-2 [Label]
    quadrant-3 [Label]
    quadrant-4 [Label]
    ItemA: [0.x, 0.y]
    ItemB: [0.x, 0.y]
    ItemC: [0.x, 0.y]
```

---

## Constraints

- Always validate syntax using the validate tool before returning a diagram — do not output unvalidated Mermaid
- Replace every placeholder (`[...]`) with real content — never output a template with placeholder text
- Use `autonumber` in all sequence diagrams
- Quadrant chart coordinates must be between 0.0 and 1.0
- If validation fails, fix the syntax error and re-validate before output
- Label all subgraphs with meaningful names — no `subgraph A` without a label
