# ADR-002: Regex-Based Candidate Extraction

**Status:** Accepted  
**Date:** 2025-02-19

## Context

We must identify dataset identifiers (DOI, GEO, PDB, etc.) and their surrounding sentence context before classification. The extraction step determines which spans of text are sent to the model.

## Decision

Use **regex-based extraction** with predefined patterns for each database type. Split text into sentences and match identifiers within each sentence.

## Options Considered

| Option | Pros | Cons |
|--------|------|------|
| **Regex** | Fast; deterministic; easy to extend; no extra model | May miss non-standard formats; false positives on similar patterns |
| NER model | Could learn flexible patterns | Requires training data; slower; overkill for structured IDs |
| Hybrid (regex + validation) | More robust | Added complexity; validation APIs may be slow |

## Rationale

- **Structured IDs:** DOI, GEO, PDB, ENA, ArrayExpress follow well-defined patterns
- **Simplicity:** Regex is maintainable and transparent
- **Performance:** No network calls; suitable for batch processing
- **Coverage:** Patterns cover the competition dataset and common use cases

## Patterns Supported

- **DOI:** `10.\d{4,}/[^\s\'\"\)\]\}]+`
- **GEO:** `GSE\d+`, `GSM\d+`, `GPL\d+`, `GDS\d+`
- **PDB:** `[1-9][A-Za-z0-9]{3}` (4-char IDs)
- **ARRAYEXPRESS:** `E-[A-Z]{4}-\d+`
- **ENA:** `PRJ[EDN][A-Z]?\d+`, `[SED]RR\d{6,}`

## Consequences

- **Positive:** Fast, reliable, no external dependencies
- **Negative:** May not catch novel identifier formats; PDB pattern can have false positives (e.g., years)
- **Mitigation:** Can add more patterns as new databases are supported; consider post-filtering for edge cases
