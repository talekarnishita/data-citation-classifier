# Architecture Decision Records (ADRs)

This directory contains Architecture Decision Records for the Data Citation Classifier project.

```mermaid
flowchart TD
    subgraph ADRs["Key Decisions"]
        A1[ADR-001<br/>DistilBERT]
        A2[ADR-002<br/>Regex Extraction]
        A3[ADR-003<br/>Gradio UI]
        A4[ADR-004<br/>Colab]
        A5[ADR-005<br/>Class Weights]
    end

    A1 --> Model[Model Choice]
    A2 --> Extract[Extraction Strategy]
    A3 --> UI[UI Framework]
    A4 --> Env[Environment]
    A5 --> Train[Training Strategy]
```

---

## ADR Index

| ADR | Title | Status |
|-----|-------|--------|
| [ADR-001](./adr-001-distilbert-base-model.md) | Use DistilBERT as Base Model | Accepted |
| [ADR-002](./adr-002-regex-candidate-extraction.md) | Regex-Based Candidate Extraction | Accepted |
| [ADR-003](./adr-003-gradio-ui-framework.md) | Gradio for Web UI | Accepted |
| [ADR-004](./adr-004-colab-primary-environment.md) | Google Colab as Primary Environment | Accepted |
| [ADR-005](./adr-005-class-balanced-training.md) | Class-Weighted Cross-Entropy Loss | Accepted |

---

## ADR Template

When adding a new ADR, use this structure:

```markdown
# ADR-XXX: Title

**Status:** Proposed | Accepted | Deprecated
**Date:** YYYY-MM-DD

## Context
What is the issue we're facing?

## Decision
What did we decide?

## Options Considered
- Option A: ...
- Option B: ...

## Rationale
Why did we choose this option?

## Consequences
- Positive: ...
- Negative: ...
- Mitigations: ...
```
