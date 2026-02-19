# Reference — Core API

Internal APIs used by the Data Citation Classifier (from notebooks).

---

## DocumentProcessor

### `process_xml(xml_path: str) -> str`

Extracts text from XML article using BeautifulSoup. Returns concatenated paragraph text.

### `process_pdf(pdf_path: str) -> str`

Extracts text from PDF using pdfplumber. Returns concatenated page text.

### `extract_abstract_from_text(text: str) -> str`

Extracts abstract section from raw text using regex. Falls back to first few sentences if no abstract found.

### `get_title_from_text(text: str) -> str`

Extracts title from raw text (first substantial line).

### `extract_title_and_abstract_from_url(soup: BeautifulSoup, url: str) -> Tuple[str, str]`

Extracts title and abstract from parsed HTML (research paper URLs).

---

## CandidateExtractor

### `__init__()`

Initializes regex patterns for DOI, GEO, PDB, ARRAYEXPRESS, ENA.

### `extract(article_id: str, text: str) -> List[Dict]`

**Training pipeline:** Returns list of `{article_id, dataset_id, context}`.

### `extract(text: str) -> List[Dict]`

**UI pipeline:** Returns list of `{dataset_id, context, database}` (no article_id).

---

## CitationDataset

PyTorch `Dataset` for tokenized contexts and labels.

### `__init__(texts: List[str], labels: List[int], tokenizer)`

### `__getitem__(idx: int) -> Dict`

Returns `{input_ids, attention_mask, labels}`.

### `__len__() -> int`

---

## Key Functions (UI)

### `analyze_document_enhanced(text, is_url, soup, url) -> Tuple`

Returns `(summary_content, stats_summary, confidence_chart, workflow_chart)`.

### `process_input_enhanced(text, url, file_obj) -> Tuple`

Unified input handler. Dispatches to `analyze_document_enhanced` after extracting text from URL or file.

### `create_workflow_diagram() -> go.Figure`

Returns Plotly figure for 5-step workflow.

### `create_confidence_chart(predictions: List[Dict]) -> go.Figure`

Returns Plotly bar chart of Primary vs Secondary counts.
