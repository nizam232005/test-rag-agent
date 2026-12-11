# RAG Agent API — Asynchronous PDF Q&A Service

A production-oriented Retrieval-Augmented Generation (RAG) backend built with **FastAPI**, **Inngest**, **Qdrant Cloud**, and **Gemini**. Upload multi-page PDFs and query them over REST endpoints without blocking HTTP workers during chunking and embedding generation.

> **Live API Docs (Swagger UI):** `https://<your-railway-url>.up.railway.app/docs`  
> *(Note: Hosted on a free-tier Railway container; first request after inactivity takes ~20–30s to cold-start.)*

---

## Why This Architecture?

Synchronous RAG demos fail in production when large PDFs time out standard HTTP requests during text extraction and embedding calls. This service separates **ingestion** from **querying**:

1. **Event-Driven Ingestion (`Inngest`):** Uploading a PDF triggers a background Inngest workflow that extracts text, splits chunks with overlap, generates embeddings via **Gemini Embeddings**, and upserts vectors into **Qdrant Cloud** with automatic retries.
2. **Low-Latency Retrieval (`FastAPI` + `Qdrant`):** Query requests embed only the user prompt, run top-$k$ cosine similarity search in Qdrant, and pass grounded context chunks to **Gemini** to generate cited responses.
3. **Containerized Deployment (`Docker` + `Railway`):** Packaged as a single reproducible Docker image with environment-driven configuration.

```mermaid
flowchart LR
    A[POST /upload PDF] --> B[Inngest Event Queue]
    B --> C[Chunk & Gemini Embeddings]
    C --> D[(Qdrant Cloud)]
    E[POST /query] --> F[Query Embedding]
    F --> D
    D --> G[Top-K Context + Gemini LLM]
    G --> H[Grounded JSON Response]
```

---

## Tech Stack

* **API Framework:** Python 3.11, FastAPI (async), Pydantic
* **Background Workflows:** Inngest (event-driven ingestion & retries)
* **Vector Database:** Qdrant Cloud
* **Models:** Google Gemini API (Embeddings + Generative Q&A)
* **Deployment & Tooling:** Docker, Railway, Pytest

---

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Service and vector store readiness check |
| `POST` | `/ingest` | Accepts a PDF file and dispatches an async Inngest indexing job |
| `POST` | `/query` | Retrieves top-$k$ relevant chunks from Qdrant and returns a grounded answer |

### Example Query Request

```bash
curl -X POST "http://localhost:8000/query" \
  -H "Content-Type: application/json" \
  -d '{
    "question": "What are the key deliverables mentioned in Section 2?",
    "top_k": 4
  }'
```

---

## Local Setup

### 1. Clone and install dependencies

```bash
git clone [https://github.com/nizam232005/nizam-rag-agent.git](https://github.com/nizam232005/nizam-rag-agent.git)
cd nizam-rag-agent
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Configure environment variables

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key
QDRANT_URL=your_qdrant_cluster_url
QDRANT_API_KEY=your_qdrant_api_key
INNGEST_EVENT_KEY=your_inngest_event_key
INNGEST_SIGNING_KEY=your_inngest_signing_key
```

### 3. Run the API and Inngest dev server

```bash
uvicorn app.main:app --reload --port 8000
npx inngest-cli@latest dev -u [http://127.0.0.1:8000/api/inngest](http://127.0.0.1:8000/api/inngest)
```

---

## Running Tests

```bash
pytest -v
```

Tests cover endpoint schema validation, chunking boundary behavior, and mocked Qdrant retrieval responses without requiring live API credits.

---

## Trade-Offs & What I'd Improve Next

* **Current Limitation:** Chunking uses fixed character/token windows, which can split multi-column tables across boundaries.
* **Next Iteration:** Add layout-aware PDF parsing for tables, hybrid sparse+dense retrieval in Qdrant, and streaming SSE responses on `/query`.
