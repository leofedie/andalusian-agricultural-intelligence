# Andalusian Agricultural Market Intelligence

**Version 0.1.0 · research prototype · development snapshot: 1 December 2026**

An agentic retrieval-augmented generation (RAG) prototype for exploring public agricultural market publications from the **Observatorio de Precios y Mercados (OPM)** of the Junta de Andalucía.

## Motivation

Official market intelligence is distributed across many reports and reporting periods. This project tests whether an AI-assisted access layer can reduce the manual effort needed to discover, search and consolidate that information. The intended audience includes agricultural analysts, producers, cooperatives and financial institutions. Future applications could support agricultural price-risk research and product design.

## What the prototype does

- Discovers publications and their PDF links from the official HTML catalogue.
- Acquires and validates PDFs, extracts page-level text and records SHA-256 fingerprints.
- Creates overlapping chunks with source, publication listing date, page and URL metadata.
- Performs cross-language semantic retrieval with multilingual MPNet and FAISS.
- Applies source and date filters **before** similarity ranking.
- Uses Qwen to decide whether to retrieve, formulate a search query and generate an evidence-grounded answer.
- Enforces supported explicit publication-date constraints in Python.
- Experiments with multi-document market briefings and evidence-linked findings.

## Architecture

```mermaid
flowchart TD
    A[Official OPM publication archive] --> B[Publication catalogue]
    B --> C[PDF acquisition and extraction]
    C --> D[Chunks and metadata]
    D --> E[Multilingual MPNet embeddings]
    E --> F[FAISS index]
    Q[User question] --> G[Qwen decision agent]
    G -->|Retrieve| H[Source and date pre-filter]
    F --> H
    H --> I[FAISS similarity search]
    I --> J[Evidence-augmented generation]
    G -->|Direct| K[Direct response]
    J --> L[Answer and retrieved sources]
    K --> L
    B --> M[Select documents in period]
    C --> M
    M --> N[Experimental market briefing and evidence linking]
```

The briefing branch is a separate function, not an autonomously selected tool in v0.1.0.

## Recorded experiment

| Measure | Observed result |
|---|---:|
| Publications acquired | 20 / 20 |
| Unique PDF fingerprints | 20 |
| Pages | 103 |
| Extracted words | 14,055 |
| Indexed chunks | 333 |
| Embedding dimensions | 768 |
| FAISS index size (Colab-reported) | 0.98 MB |
| Briefing documents processed | 4 / 4 |
| Valid evidence-link structures | 2 / 4 |

Source pre-filtering moved the correct greenhouse-production passage from rank 2 to rank 1 in a controlled query. The date-aware agent passed a source/date assertion for the weekly olive oil report listed on 13 November 2026. A separate translation test demonstrated the direct-response route in an earlier agent version. These are small, illustrative experiments, not statistical accuracy or production-performance claims. Evidence identifier validity is not proof of factual entailment.

## Repository contents

```text
andalusian-agricultural-intelligence/
├── README.md
├── RELEASE_NOTES.md
├── notebooks/
│   └── market_intelligence_v0.1.ipynb
├── reports/
│   └── market_intelligence_v0.1.html
├── data/
│   └── publication_catalogue.json
├── requirements.txt
└── .gitignore
```

The notebook and HTML preserve the original academic submission, including authentic Colab outputs, methodological notes, selected failure cases and evaluation. The standalone JSON catalogue is a machine-readable mirror of the exact 20-record replay manifest embedded in the notebook; the notebook does not require the separate JSON file to run.

## Run the prototype

1. Open [the notebook](notebooks/market_intelligence_v0.1.ipynb) in [Google Colab](https://colab.research.google.com/), using **File → Upload notebook**.
2. Start a Python runtime with internet access and sufficient RAM and disk space. CPU inference worked in the recorded experiment; a GPU is optional.
3. Run cells from top to bottom. The notebook contains dependency installation cells. Public Hugging Face model downloads total approximately 4.2 GB; no API key was required in the recorded run.
4. Keep `USE_LIVE_CATALOGUE = False` to replay the recorded publication IDs. Set it to `True` only for exploration of the current archive page; historical test assertions may then need different dates and sources.
5. Inspect the retrieved text, source/date assertions and review flags. The HTML export in `reports/` can be downloaded and opened in a browser to read the saved run without model downloads.

`requirements.txt` lists the Python dependencies for reference. Exact Colab package versions were not captured; it is not a tested environment lockfile. Local Windows execution may require platform-specific PyTorch or FAISS setup; Colab is the reference environment.

The fixed catalogue replay cell was added during editorial preparation and has not been rerun end-to-end. Report URLs and IDs are fixed, but source files may change or become unavailable. Stored outputs represent the original development session, not a fresh execution of every revised cell. Downloaded PDFs, extracted text, model weights, vector indexes and other generated files are intentionally excluded from Git.

## Limitations and safeguards

- Public archive coverage is limited to the recorded snapshot, not the entire observatory.
- PDF reading order, charts and numerical tables can be difficult to extract reliably.
- Source and date filtering constrain retrieval; a small LLM can still select the wrong source, misinterpret a passage or hallucinate.
- Date metadata represents archive listing dates, not necessarily event dates or reporting periods.
- Briefing experiments exhibit numerical inconsistency, truncation, translation errors and malformed structured output.
- Evidence validation checks identifiers and schema, not factual correctness. Human review is required.
- This is not a pricing, forecasting, investment-advice or settlement system. Do not equate aggregate market prices or export unit values with executable farmer-level transactions.

## Roadmap (proposed)

| Version | Scope |
|---|---|
| v0.1.0 | Bounded academic proof of concept |
| v0.2 | Discover and deduplicate the broader publication catalogue |
| v0.3 | Historical ingestion, improved extraction and persistent index |
| v0.4 | Incremental discovery and document version management |
| v0.5 | Integrate separately validated numerical market data |
| v1.0 | Evaluated market intelligence service with review and monitoring |

## Sources and acknowledgements

- [Junta de Andalucía — Observatorio de Precios y Mercados, publication archive](https://www.juntadeandalucia.es/agriculturaypesca/observatorio/servlet/FrontController?action=List&page=1&table=12030). Original report titles, URLs and listing dates are retained in the catalogue. Individual report reuse terms apply.
- [Multilingual MPNet](https://huggingface.co/sentence-transformers/paraphrase-multilingual-mpnet-base-v2) and [Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct).
- [FAISS](https://github.com/facebookresearch/faiss), [PyMuPDF](https://pymupdf.readthedocs.io/) and Hugging Face Transformers.
- Developed as Assignment 3 for Introduction to Artificial Intelligence and Machine Learning, Master in Financial Technology. The course starter notebook and lectures informed the implementation. AI assistance was used for development, debugging and documentation; the prototype was run and inspected in Colab.

## Publication status

Intended for a private repository during assessment. Public distribution should follow a review of course-material permissions, report-specific reuse conditions and model/dependency licences, and a fresh reproducibility test. No open-source licence is granted or selected at this stage.
