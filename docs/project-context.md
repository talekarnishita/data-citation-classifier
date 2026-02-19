# Project Context — Data Citation Classifier

> **Purpose:** This document serves as the "constitution" for AI agents and developers. It defines technology stack, conventions, and critical implementation rules. Load this context when working on this project.

---

## 1. Project Identity

| Attribute | Value |
|-----------|-------|
| **Project Name** | Data Citation Classifier (MDC) |
| **Domain** | Scientific data citation / Make Data Count |
| **Primary Use Case** | Classify data references in research papers as Primary vs Secondary |
| **Execution Environment** | Google Colab (primary), local Python (optional) |

---

## 2. Technology Stack

```mermaid
flowchart TB
    subgraph Runtime
        PY[Python 3.8+]
        PT[PyTorch]
    end

    subgraph ML
        HF[Transformers]
        DB[DistilBERT]
    end

    subgraph UI
        GR[Gradio]
        PL[Plotly]
    end

    subgraph Data
        PDF[pdfplumber]
        BS[BeautifulSoup]
        SK[scikit-learn]
    end

    PY --> PT
    PT --> HF
    HF --> DB
    DB --> GR
    GR --> PL
    PDF --> DB
    BS --> DB
    SK --> DB
```

### Core Dependencies

| Component | Version / Choice | Purpose |
|-----------|------------------|---------|
| **Python** | 3.8+ | Runtime |
| **PyTorch** | Latest (CUDA if available) | Deep learning backend |
| **Transformers** | Hugging Face | Pre-trained & fine-tuned models |
| **Base Model** | `distilbert-base-uncased` | Sequence classification |
| **Gradio** | Latest | Web UI for inference |
| **pdfplumber** | Latest | PDF text extraction |
| **BeautifulSoup** | 4.x + lxml | XML/HTML parsing |
| **scikit-learn** | Latest | Metrics, train/test split |
| **Plotly** | Latest | Interactive visualizations |

### Data Sources

- **Kaggle Competition:** `make-data-count-finding-data-references`
- **Training Data:** XML/PDF articles + `train_labels.csv` (article_id, dataset_id, type)
- **Label Types:** `Primary`, `Secondary`, `Missing` (Missing excluded from training)

---

## 3. Directory Structure

```mermaid
flowchart TD
    subgraph repo["data-citation/"]
        N1[MDC_Citations.ipynb]
        N2[MDC_withUI.ipynb]
        docs[docs/]
        README[README.md]
    end

    subgraph docs_content["docs/"]
        idx[index.md]
        ctx[project-context.md]
        arch[architecture.md]
        prd[prd.md]
        adr[adr/]
        tut[tutorials/]
        ref[reference/]
    end
```

```
data-citation/
├── MDC_Citations.ipynb      # Full pipeline: data prep, training, inference, UI
├── MDC_withUI.ipynb         # Standalone Gradio UI (requires pre-trained model)
├── docs/                    # BMAD documentation
│   ├── index.md
│   ├── project-context.md
│   ├── architecture.md
│   ├── prd.md
│   ├── adr/
│   ├── tutorials/
│   └── reference/
└── README.md
```

### External Data (not in repo)

- **Model Path:** `/content/drive/MyDrive/mdc_citation_model_final` (Google Drive)
- **Data Path (Colab):** `/content/data` (Kaggle download in Colab)
- **Data Path (Local):** `makedatacount/data/` — local copy of Kaggle dataset (train/, train_labels.csv, test/)
- **Cache Paths:** `/content/candidate_cache`, `/content/test_candidate_cache`

---

## 4. Naming Conventions

| Element | Convention | Example |
|---------|-------------|---------|
| **Notebooks** | `MDC_*.ipynb` | MDC_Citations.ipynb |
| **Model Path** | `mdc_citation_model_final` | Consistent across notebooks |
| **Config Class** | `CFG` | Uppercase for config |
| **Classes** | PascalCase | `DocumentProcessor`, `CandidateExtractor` |
| **Functions** | snake_case | `process_input_enhanced`, `create_workflow_diagram` |

---

## 5. Critical Implementation Rules

1. **Model Loading:** Always use `MODEL_PATH = "/content/drive/MyDrive/mdc_citation_model_final"` for Colab. For local use, update to a valid path.
2. **Device Selection:** Use `DEVICE = 'cuda' if torch.cuda.is_available() else 'cpu'`.
3. **Label Mapping:** `Primary` → 0 (LABEL_0), `Secondary` → 1 (LABEL_1).
4. **Candidate Extraction:** Use regex patterns for DOI, GEO, PDB, ARRAYEXPRESS, ENA. See `CandidateExtractor` in notebooks.
5. **Max Sequence Length:** 256 for training, 512 for inference (UI).
6. **Caching:** Cache extracted candidates as JSON per article to avoid re-processing.

---

## 6. Supported Input Formats

- **Text:** Plain text (abstracts, full papers)
- **URL:** Research paper URLs (Nature, PubMed, ArXiv, etc.)
- **PDF:** PDF documents
- **TXT:** Plain text files

---

## 7. Output Artifacts

- **Training:** `submission.csv` (article_id, dataset_id, type)
- **UI:** Document summary, classification results, confidence charts, workflow diagram

---

## 8. Do Not

- Do not train on `Missing` labels — filter to `Primary` and `Secondary` only.
- Do not change `distilbert-base-uncased` without documenting in an ADR.
- Do not hardcode paths for environments other than Colab without configuration.
