# ADR-004: Google Colab as Primary Environment

**Status:** Accepted  
**Date:** 2025-02-19

## Context

The project needs a runtime environment for training (GPU) and inference. Options include local machines, cloud VMs, or notebook platforms.

## Decision

Use **Google Colab** as the primary development and execution environment. Notebooks are structured for Colab; model and data paths assume Colab layout.

## Options Considered

| Option | Pros | Cons |
|--------|------|------|
| **Colab** | Free GPU; no setup; Drive integration; shareable | Session limits; ephemeral; path assumptions |
| Local Jupyter | Full control; persistent | GPU setup; dependency management |
| Kaggle Notebooks | Data already there | Similar to Colab; less flexible |
| Cloud VM | Production-ready | Cost; setup complexity |

## Rationale

- **Kaggle Competition:** Data is downloaded via Kaggle API; Colab supports this workflow
- **GPU access:** Free tier provides GPU for training
- **Model persistence:** Google Drive stores the fine-tuned model across sessions
- **Accessibility:** Anyone with a Google account can run the notebooks

## Consequences

- **Positive:** Low barrier to entry; no local setup; reproducible for collaborators
- **Negative:** Paths hardcoded for Colab; Drive mount required; session timeouts
- **Mitigation:** Document path overrides for local execution; consider `requirements.txt` for local users
