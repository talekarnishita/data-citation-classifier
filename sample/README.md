# Sample Dataset

A small subset of the Make Data Count dataset for **instant runs** without downloading the full Kaggle dataset (~2GB).

## Contents

- **train_labels.csv** — 7 labeled citations (Primary/Secondary) from 5 articles
- **train/XML/** — 5 article XML files

## Usage

### In Google Colab

1. Upload the entire `sample/` folder to your Colab session (or clone the repo)
2. In `MDC_Citations.ipynb`, set:
   ```python
   CFG.DATA_PATH = Path('sample')  # or Path('/content/sample') if uploaded
   ```
3. Skip the Kaggle download step — run cells 2–6 directly
4. Training completes in ~2–5 minutes on GPU

### Local

1. Point `CFG.DATA_PATH` to this `sample/` directory
2. Run the notebook or extracted Python script

## Expected Runtime

- **Data processing:** ~30 seconds
- **Training (10 epochs):** ~2–5 minutes (GPU) / ~10–15 minutes (CPU)
- **UI launch:** ~10 seconds
