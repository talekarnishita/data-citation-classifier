# Reference — Data Schema

Schema for the Make Data Count / Kaggle dataset used by the Data Citation Classifier.

---

## Workspace Layout

When using the **makedatacount** workspace:

```mermaid
flowchart TD
    subgraph makedatacount["makedatacount/"]
        Code[Code/<br/>Notebooks]
        Conference[Conference/]
        data[data/]
    end

    subgraph data_content["data/ contents"]
        labels[train_labels.csv]
        train[train/]
        test[test/]
    end

    subgraph train_content["train/"]
        xml[XML/]
        pdf[PDF/]
    end

    data --> labels
    data --> train
    data --> test
    train --> xml
    train --> pdf
```

```
makedatacount/
├── Code/                    # Notebooks (MDC_Citations.ipynb, MDC_withUI.ipynb)
├── Conference/
└── data/                    # Kaggle dataset (newly added)
    ├── train_labels.csv
    ├── train/
    │   ├── XML/             # ~523 article XML files
    │   └── PDF/             # Article PDFs (fallback)
    └── test/
        ├── XML/
        └── PDF/
```

---

## train_labels.csv

```mermaid
flowchart LR
    subgraph train_labels["train_labels.csv"]
        A[article_id]
        D[dataset_id]
        T[type]
    end

    subgraph Types
        P[Primary]
        S[Secondary]
        M[Missing - excluded]
    end

    T --> P
    T --> S
    T --> M
```

| Column | Type | Description |
|--------|------|-------------|
| article_id | str | DOI-style ID (e.g., `10.1002_ece3.4466`) |
| dataset_id | str | Dataset reference (DOI URL, GEO ID, etc.) |
| type | str | `Primary`, `Secondary`, or `Missing` |

**Note:** Rows with `type = 'Missing'` are excluded from training.

---

## Article Files

- **Naming:** `{article_id}.xml` or `{article_id}.pdf`
- **XML:** Full-text articles; parsed with BeautifulSoup for `<p>` elements
- **PDF:** Fallback when XML not available; extracted via pdfplumber

---

## Path Configuration

| Environment | DATA_PATH |
|-------------|-----------|
| Colab | `/content/data` |
| Local (makedatacount) | `makedatacount/data/` or absolute path |
