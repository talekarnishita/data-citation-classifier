# Reference — Supported Dataset Identifiers

The CandidateExtractor recognizes the following identifier patterns.

```mermaid
flowchart LR
    subgraph Supported["Supported Identifiers"]
        DOI[DOI]
        GEO[GEO]
        PDB[PDB]
        AE[ArrayExpress]
        ENA[ENA]
    end

    subgraph Examples
        E1[10.5061/dryad.6m3n9]
        E2[GSE12345]
        E3[5yfp]
        E4[E-MTAB-1234]
        E5[PRJEB12345]
    end

    DOI --> E1
    GEO --> E2
    PDB --> E3
    AE --> E4
    ENA --> E5
```

---

## DOI (Digital Object Identifier)

| Pattern | Example |
|---------|---------|
| `10.\d{4,}/[^\s\'\"\)\]\}]+` | `10.5061/dryad.6m3n9` |
| Full URL | `https://doi.org/10.5061/dryad.6m3n9` |

**Normalization:** Non-URL DOIs are prefixed with `https://doi.org/`

---

## GEO (Gene Expression Omnibus)

| Pattern | Example |
|---------|---------|
| GSE + digits | `GSE12345` |
| GSM + digits | `GSM67890` |
| GPL + digits | `GPL123` |
| GDS + digits | `GDS456` |

---

## PDB (Protein Data Bank)

| Pattern | Example |
|---------|---------|
| 4-character ID (digit + 3 alphanumeric) | `5yfp`, `2005` |

**Note:** May have false positives (e.g., years). Context helps disambiguate.

---

## ArrayExpress

| Pattern | Example |
|---------|---------|
| E-XXXX-N | `E-MTAB-1234` |

---

## ENA (European Nucleotide Archive)

| Pattern | Example |
|---------|---------|
| PRJ + E/D/N + optional letter + digits | `PRJEB12345`, `PRJNA67890` |
| SRR/ERR/DRR + 6+ digits | `SRR1234567` |

---

## Regex Reference (Python)

```python
patterns = {
    'DOI': re.compile(r'(10\.\d{4,}/[^\s\'\"\)\]\}]+)', re.I),
    'GEO': re.compile(r'\b(GSE\d+|GSM\d+|GPL\d+|GDS\d+)\b', re.I),
    'PDB': re.compile(r'\b(?:PDB ID[:\s]*)?([1-9][A-Za-z0-9]{3})\b', re.I),
    'ARRAYEXPRESS': re.compile(r'\b(E-[A-Z]{4}-\d+)\b', re.I),
    'ENA': re.compile(r'\b(PRJ[EDN][A-Z]?\d+|[SED]RR\d{6,})\b', re.I),
}
```
