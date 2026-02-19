# ADR-005: Class-Weighted Cross-Entropy Loss

**Status:** Accepted  
**Date:** 2025-02-19

## Context

The training dataset has a class imbalance (e.g., more Secondary than Primary). Standard cross-entropy can bias the model toward the majority class.

## Decision

Use **class-weighted CrossEntropyLoss** with `compute_class_weight('balanced', ...)` from scikit-learn. Implement via a custom `BalancedTrainer` that overrides `compute_loss`.

## Options Considered

| Option | Pros | Cons |
|--------|------|------|
| **Class weights** | Simple; no data change; built-in HF support | Requires tuning if weights are extreme |
| Oversampling | Balances dataset size | Can overfit to minority samples |
| Undersampling | Reduces dataset | Loses information |
| Focal loss | Handles hard examples | Extra hyperparameters; less common |

## Rationale

- **Minimal change:** Only loss function modified; no data pipeline changes
- **Standard approach:** `balanced` weights are well-understood
- **Integration:** Hugging Face Trainer allows custom loss via subclassing
- **Observed:** Training logs show `[0.76, 1.48]`-style weights; model improves on minority class

## Consequences

- **Positive:** Better F1 on minority class; no data duplication
- **Negative:** May over-correct if imbalance is extreme; weights depend on train split
- **Mitigation:** Monitor per-class metrics; consider stratified splits (already in use)
