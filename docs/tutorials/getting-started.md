# Getting Started — Data Citation Classifier

This guide walks you through setting up and running the Data Citation Classifier.

---

## Setup Options Overview

```mermaid
flowchart TD
    Start[Choose Setup] --> A[Option A: Full Pipeline]
    Start --> B[Option B: UI Only]
    Start --> C[Option C: Local]

    A --> A1[MDC_Citations.ipynb]
    A1 --> A2[Training + UI]
    A2 --> A3[Kaggle + Drive required]

    B --> B1[MDC_withUI.ipynb]
    B1 --> B2[Pre-trained model]
    B2 --> B3[Drive required]

    C --> C1[Local Python]
    C1 --> C2[makedatacount/data/]
    C2 --> C3[No Colab needed]
```

---

## Prerequisites

- **Google account** (for Colab and Drive)
- **Kaggle account** (for dataset download)
- Optional: **Local Python 3.8+** if running outside Colab

---

## Option A: Run Full Pipeline (Training + UI)

**Notebook:** `MDC_Citations.ipynb`

### Step 1: Open in Colab

1. Upload `MDC_Citations.ipynb` to Google Colab, or open from Drive
2. Ensure **Runtime → Change runtime type → GPU** is selected (for training)

### Step 2: Configure Kaggle

1. Go to [Kaggle Account](https://www.kaggle.com/settings) → API → Create New Token
2. Download `kaggle.json`
3. When the notebook prompts, upload `kaggle.json` (Cell 0 will handle setup)

### Step 3: Mount Drive

- Cell 1 mounts Google Drive
- The model will be saved to `/content/drive/MyDrive/mdc_citation_model_final`

### Step 4: Run Cells in Order

```mermaid
flowchart LR
    C0[Cell 0<br/>Setup] --> C2[Cell 2<br/>Data]
    C2 --> C3[Cell 3<br/>Train]
    C3 --> C4[Cell 4<br/>Submit]
    C4 --> C5[Cell 5<br/>Test]
    C5 --> C6[Cell 6<br/>Launch UI]
```

1. **Cell 0:** Setup, imports, data download
2. **Cell 2:** Data processing (with caching)
3. **Cell 3:** Model training
4. **Cell 4:** Submission generation (test set)
5. **Cell 5:** Test saved model (optional)
6. **Cell 6:** Launch Gradio UI

### Step 5: Use the UI

- After Cell 6 runs, a public Gradio URL will appear
- Use the tabs to input text, URL, or file
- Click the corresponding "Analyze" button

---

## Option B: Run UI Only (Pre-trained Model)

**Notebook:** `MDC_withUI.ipynb`

Use this when you already have a fine-tuned model in Drive.

### Step 1: Ensure Model Exists

- Model path: `/content/drive/MyDrive/mdc_citation_model_final`
- Must contain: `config.json`, `pytorch_model.bin`, tokenizer files

### Step 2: Open in Colab

1. Upload `MDC_withUI.ipynb` to Colab
2. Mount Drive (Cell 1)
3. Run Cell 2 (installs packages, loads model, builds UI, launches)

### Step 3: Use the Interface

- Same interface as Option A: text, URL, file input
- No training or data download required

---

## Option C: Local Execution (Advanced)

For local runs with the **makedatacount/data/** folder:

1. Install dependencies: `pip install transformers torch gradio pdfplumber beautifulsoup4 scikit-learn plotly`
2. Update `MODEL_PATH` to a local path
3. Update `CFG.DATA_PATH` to point to `makedatacount/data/` (contains train/, train_labels.csv, test/)
4. Run notebook cells or extract logic into a Python script

**Local data structure:**
```
makedatacount/data/
├── train_labels.csv
├── train/
│   ├── XML/     # Article XML files
│   └── PDF/     # Article PDFs (fallback)
└── test/
    ├── XML/
    └── PDF/
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Model not found | Ensure Drive is mounted and model path is correct |
| Kaggle download fails | Check `kaggle.json` is in `~/.kaggle/` with correct permissions |
| Out of memory | Reduce `BATCH_SIZE` in CFG; use CPU (slower) |
| Gradio URL expired | Re-run the launch cell; URLs expire after ~1 week |
| No candidates found | Check that input text contains dataset identifiers (DOI, GEO, etc.) |
