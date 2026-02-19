# ADR-003: Gradio for Web UI

**Status:** Accepted  
**Date:** 2025-02-19

## Context

We need a web interface for users to input documents and view classification results. The interface should be easy to build, deploy in Colab, and support multiple input types (text, URL, file).

## Decision

Use **Gradio** as the UI framework with `gr.Blocks` for layout and custom CSS for styling.

## Options Considered

| Option | Pros | Cons |
|--------|------|------|
| **Gradio** | Quick to build; Colab-native; share links; built-in file upload | Less customizable than full web app |
| Streamlit | Popular; Python-native | Different paradigm; less flexible layout |
| FastAPI + React | Full control; production-ready | Significant development overhead |
| Flask + Jinja | Simple; familiar | More manual work for interactivity |

## Rationale

- **Colab integration:** Gradio is designed for Colab; `launch(share=True)` provides public URLs
- **Rapid prototyping:** Blocks, tabs, and plots are composable without frontend code
- **Input flexibility:** Multiple input types (textbox, URL, file) map naturally to tabs
- **Visualization:** Plotly charts integrate via `gr.Plot`

## Consequences

- **Positive:** Fast development; shareable demos; no separate frontend deployment
- **Negative:** Limited customization; not ideal for high-traffic production
- **Mitigation:** Can migrate to FastAPI + React if production deployment is required
