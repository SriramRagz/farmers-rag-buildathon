# Tamil Nadu Farmers AI Assistant

A bilingual (English and Tamil) retrieval-augmented generation (RAG) assistant that answers farmers' questions about government agricultural schemes and price support, and shows the source document and page behind each answer.

## At a glance

| | |
|---|---|
| **Problem** | Scheme benefits, eligibility and price-support information sit in government PDFs and portals that are hard to search, especially in Tamil. |
| **Approach** | Government PDFs and a scheme JSON file are chunked and embedded with a multilingual model, stored in FAISS and retrieved per question. A language model answers only from the retrieved text. |
| **Stack** | Python, FastAPI, Streamlit, LangChain, FAISS, Sentence Transformers (`paraphrase-multilingual-MiniLM-L12-v2`), OpenAI `gpt-4o-mini`, PyMuPDF, Pytest |
| **Languages** | English and Tamil |
| **Status** | Working prototype built for a RAG buildathon |

## How it works

```mermaid
flowchart TD
    U[Farmer] --> S[Streamlit app]
    S -->|POST /ask| API[FastAPI backend]
    API --> L{Tamil question?}
    L -->|Yes| T[Translate to English for retrieval]
    L -->|No| R
    T --> R[FAISS similarity search<br/>multilingual embeddings]
    D[(Government PDFs +<br/>scheme JSON)] -->|app.ingest| R
    R --> P[Prompt with strict<br/>context-only rules]
    P --> M[GPT-4o-mini<br/>temperature 0]
    M --> A[Answer in the chosen language<br/>+ source name, page, link]
    R -->|nothing relevant| N[Polite not-found answer]
```

## Guardrails built into the design

- The prompt forbids inventing scheme details, eligibility, amounts, dates, documents, source names, URLs or page numbers, and forbids mixing details from different schemes.
- When the model abstains or retrieval finds nothing, the answer says so and no sources are shown, so the interface does not present unrelated documents as evidence.
- Source name, page and official link are returned in a separate field and displayed beside the answer.
- Questions that name a specific scheme code are matched against document titles first, to reduce answers drawn from the wrong scheme.
- The API key is read from a local `.env` file that is excluded from Git.

## Quick start

```bash
git clone https://github.com/SriramRagz/farmers-rag-buildathon.git
cd farmers-rag-buildathon
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
cp .env.example .env        # add your OpenAI API key
```

Add the government PDF documents you want to index to `data/pdfs/` (the folder is empty in this repository), then build the vector store:

```bash
python -m app.ingest
```

Start the API (terminal 1):

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Start the interface (terminal 2, same virtual environment):

```bash
streamlit run frontend/streamlit_app.py
```

API docs: http://127.0.0.1:8000/docs | App: http://localhost:8501

## API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | API status |
| GET | `/health` | Health check |
| POST | `/ask` | Submit a question and choose English or Tamil |

## Testing and evidence

Automated tests cover the API layer (home, health and `/ask` endpoints) with the language model mocked, so they run without network access or an API key:

```bash
python -m pytest -v
```

Retrieval and answer quality were checked manually on four scenarios: the PM-KISAN annual benefit in English, the same question in Tamil, the green gram minimum support price for 2026-27, and an unsupported tractor-subsidy question. Screenshots are in [`screenshots/Farmers_RAG_Buildathon_Screenshots.pdf`](screenshots/Farmers_RAG_Buildathon_Screenshots.pdf).

## Repository contents

```text
.
├── app/
│   ├── config.py        # paths, model names, chunking settings
│   ├── ingest.py        # PDF and JSON loading, chunking, FAISS index build
│   ├── rag.py           # retrieval, prompt, answer and source assembly
│   ├── main.py          # FastAPI app
│   └── prompts.py
├── frontend/streamlit_app.py
├── data/tn_agriculture_schemes.json
├── tests/test_rag.py
├── screenshots/
└── requirements.txt
```

## Design notes and known limits

- **Answers only from indexed sources.** If a document is not indexed, the assistant cannot answer from it.
- **One query rule is hard-coded.** The green gram price-support question has special handling in `app/rag.py`. A general metadata filter or re-ranking step should replace it as more documents are added.
- **No automated retrieval-quality evaluation yet.** The manual checks above should become a scored question set.
- **The FAISS index is loaded with `allow_dangerous_deserialization=True`.** That is acceptable for an index you built yourself, but never load an index file from an untrusted source.
- Scheme information changes. Check current official notifications before acting on any answer.

## Roadmap

1. Turn the manual checks into a scored English and Tamil question set and report accuracy.
2. Replace the hard-coded price-support rule with metadata filtering or re-ranking.
3. Expand the verified document collection and add scheduled updates.
4. Improve Tamil retrieval and add a mobile-friendly interface.
