# ADR-001: Use DistilBERT as Base Model

**Status:** Accepted  
**Date:** 2025-02-19

## Context

We need a transformer-based model for sequence classification of data citation context. The task requires understanding semantic nuance (e.g., "generated in this study" vs "obtained from") within sentences containing dataset identifiers.

## Decision

Use **DistilBERT** (`distilbert-base-uncased`) as the base model, fine-tuned for binary classification (Primary vs Secondary).

## Options Considered

| Option | Pros | Cons |
|--------|------|------|
| **DistilBERT** | 40% smaller/faster than BERT; good balance of speed and quality | Slightly lower ceiling than full BERT |
| BERT-base | Strong performance | Heavier; slower inference; more memory |
| RoBERTa | Often better on benchmarks | Larger; more compute for Colab |
| Rule-based / TF-IDF | Fast; no GPU | Poor at semantic nuance; hard to maintain |

## Rationale

- **Colab constraints:** DistilBERT fits well within free-tier GPU memory and training time
- **Task fit:** Citation classification is a well-scoped NLP task; DistilBERT has sufficient capacity
- **Ecosystem:** Hugging Face Transformers provides easy fine-tuning and deployment
- **Reported performance:** ~89% F1 on validation set meets NFR-1

## Consequences

- **Positive:** Fast training and inference; deployable on CPU if needed
- **Negative:** May not capture very subtle distinctions; limited to English
- **Mitigation:** Can revisit RoBERTa or domain-specific models if more data becomes available
