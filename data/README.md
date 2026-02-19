# Data Directory

This folder holds the Make Data Count / Kaggle dataset for the Data Citation Classifier.

## Contents

- **train_labels.csv** — Article IDs, dataset IDs, and citation types (Primary/Secondary/Missing)
- **train/** — Training articles (XML, PDF) — *not in repo; download from Kaggle*
- **test/** — Test articles — *not in repo; download from Kaggle*

## Getting the Full Dataset

The full dataset (~2GB) is too large for GitHub. To obtain it:

1. **Kaggle:** Join the [Make Data Count - Finding Data References](https://www.kaggle.com/competitions/make-data-count-finding-data-references) competition
2. **Download:** Use the Kaggle API in Colab (see `MDC_Citations.ipynb` Cell 0):
   ```bash
   kaggle competitions download -c make-data-count-finding-data-references -p /content/data
   ```

For local development, place the extracted `train/` and `test/` folders here after downloading.
