# Workflow Map — Data Citation Classifier

Visual overview of BMAD-aligned phases and workflows.

---

## Phase Overview

```mermaid
flowchart LR
    A[ANALYSIS<br/>Research, Scope] --> B[PLANNING<br/>PRD, User Stories]
    B --> C[SOLUTIONING<br/>Arch, ADRs, Standards]
    C --> D[IMPLEMENTATION<br/>Notebooks, Gradio UI, Submission]
```

---

## Implementation Workflows

### Training Pipeline

```mermaid
flowchart LR
    A[Data Download<br/>Kaggle] --> B[Parse<br/>XML/PDF]
    B --> C[Extract<br/>Candidates]
    C --> D[Label<br/>Lookup]
    D --> E[Train/Val<br/>Split]
    E --> F[BalancedTrainer]
    F --> G[Save Model]
    G --> H[Submission]
```

### Inference Pipeline (UI)

```mermaid
flowchart LR
    A[User Input<br/>text/URL/file] --> B[Text<br/>Extraction]
    B --> C[Candidate<br/>Extraction]
    C --> D[DistilBERT<br/>Inference]
    D --> E[Results +<br/>Charts]
    E --> F[Display]
```

---

## Context Flow

| Phase | Primary Artifact | Feeds Into |
|-------|------------------|------------|
| Analysis | Product brief, scope | PRD |
| Planning | PRD, user stories | Architecture |
| Solutioning | architecture.md, ADRs | Implementation |
| Implementation | Notebooks, model, UI | Deployment / Usage |

---

## Document Dependencies

```mermaid
flowchart TD
    PC[project-context.md]
    ARCH[architecture.md]
    PRD[prd.md]
    ADR[adr/*.md]

    subgraph Consumers
        IMPL[Implementation]
        ARCH2[Architecture]
    end

    PC -->|constitution| IMPL
    ARCH -->|technical decisions| IMPL
    PRD -->|requirements| ARCH2
    ADR -->|rationale| ARCH2
```
