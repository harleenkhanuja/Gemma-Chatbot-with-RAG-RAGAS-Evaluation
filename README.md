# 🤖 BarPal.ai — Legal Document Q&A Powered by Local RAG + Gemma 4

A privacy-first legal document analysis system — upload a contract, ask questions in plain English, get answers grounded in your actual document with source citations. Everything runs locally except the final LLM call.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-6C3483?style=flat-square&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Gemma](https://img.shields.io/badge/Gemma_4_31B-4285F4?style=flat-square&logo=google&logoColor=white)

---

## What this project does

Legal documents — NDAs, contracts, employment agreements, term sheets — are dense, long, and written to be hard to read. Most people sign things they don't fully understand because actually reading them is painful.

This project lets you drag in any legal PDF or DOCX, ask it questions in plain English, and get accurate answers that cite exactly which page and section they came from. It also automatically flags high-risk clauses: non-competes, IP assignment terms, unlimited liability — the things most people miss.

The part I'm most proud of: it doesn't just *answer* questions, it *knows how well it answered them*. The built-in RAGAS evaluation framework uses Gemma 4 itself as a judge to score every response on three dimensions — so the pipeline is self-aware about its own quality.

---

## Architecture

```
Browser (HTML / CSS / JS)
        │
        ▼
FastAPI Backend (Python)                    ← main.py
        │
  ┌─────┴──────────────────┐
  │     RAG Pipeline        │               ← rag_pipeline.py
  │                         │
  │  pdfplumber             │  ← parse PDF pages with page numbers
  │  python-docx            │  ← parse DOCX paragraph by paragraph
  │  Custom Chunker         │  ← recursive split (800 chars, 100 overlap)
  │  all-MiniLM-L6-v2      │  ← embed locally (384-dim, ~90MB, offline)
  │  ChromaDB (HNSW/cosine) │  ← store & retrieve vectors on local disk
  └─────┬──────────────────┘
        │  top-K chunks (default K=5, min similarity score: 0.25)
        ▼
  NVIDIA Inference API                      ← gemma_client.py
  Model: google/gemma-4-31b-it
  Mode:  SSE streaming + thinking enabled
        │
        ▼ (evaluation path only)
  RAGAS-style LLM-as-judge                  ← evaluator.py
  3 metrics run concurrently via asyncio.gather
  Overall = harmonic mean of all three
```

---

## Why I built it this way

### The privacy problem with most AI tools

If you upload a sensitive NDA to ChatGPT or Claude directly, the full document leaves your machine. For legal documents — especially commercial contracts — that's a non-starter.

The RAG approach solves this: `all-MiniLM-L6-v2` embeds your documents entirely locally. ChromaDB stores the vectors on your own disk. Only the **top 5 retrieved text snippets** (not the whole document) are sent to the model API. The document itself never leaves your machine.

### Why RAG instead of just sending the whole document

Two reasons. First, most legal documents exceed the context window of even large models. Second, sending the whole document every query is expensive and slow. RAG retrieves only the sections that are actually relevant to the question — the model gets focused context, not 80 pages of boilerplate.

### The chunking decision

I wrote a custom recursive chunker: 800 characters per chunk, 100 character overlap between consecutive chunks. The overlap is important — it prevents answers that span a chunk boundary from being missed. Too small and you lose context; too large and retrieval becomes noisy. 800/100 came from testing on actual contract text.

### The RAGAS evaluation layer

Most RAG projects have no way to measure if they're actually working well. I built a RAGAS-inspired evaluation layer where Gemma 4 acts as its own judge — it scores every answer on three metrics run concurrently with `asyncio.gather`:

| Metric | What it's actually checking |
|---|---|
| **Faithfulness** | Is every claim in the answer supported by the retrieved passages? (hallucination detection) |
| **Answer Relevance** | Does the answer actually address what was asked? |
| **Context Precision** | Were the 5 retrieved chunks actually relevant to the question? |

The overall score is the **harmonic mean** — not arithmetic mean. This is deliberate. Harmonic mean punishes any single weak dimension hard. A system that retrieves perfectly but hallucinates will still score low overall. A system that's faithful but retrieves garbage context will also score low. All three dimensions have to be good for the score to be good.

---

## Features

- **Drag-and-drop upload** — PDF and DOCX (NDAs, contracts, bylaws, term sheets)
- **Local RAG pipeline** — embeddings and vector store run fully offline after first model download
- **Gemma 4 31B answers** — grounded in your documents, with filename + page number citations
- **Risk flagging** — automatically highlights high-risk clauses (non-competes, IP assignment, unlimited liability)
- **Document library** — manage, filter, and delete documents from the sidebar
- **Per-document Q&A** — scope questions to one specific contract via dropdown
- **RAGAS evaluation tab** — built-in quality scoring for every query

---

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Backend | FastAPI (Python) | Async, fast, auto-generates `/docs` API explorer |
| Document parsing | pdfplumber + python-docx | Page-accurate extraction for both formats |
| Embeddings | `all-MiniLM-L6-v2` (sentence-transformers) | 384-dim, ~90MB, runs fully offline |
| Vector store | ChromaDB (HNSW index, cosine similarity) | Persistent local storage, no cloud needed |
| LLM | Google Gemma 4 31B via NVIDIA Inference API | SSE streaming + extended thinking enabled |
| Evaluation | Custom RAGAS-style evaluator | LLM-as-judge, async, harmonic mean scoring |
| Frontend | HTML / CSS / JavaScript | No framework — just clean vanilla JS |

---

## API Endpoints

| Method | Path | What it does |
|---|---|---|
| `GET` | `/health` | Server health check |
| `POST` | `/upload` | Ingest a PDF or DOCX — parse, chunk, embed, store |
| `POST` | `/query` | Ask a question — retrieve → generate → stream answer |
| `POST` | `/evaluate` | Run RAGAS evaluation on a question + answer |
| `GET` | `/documents` | List all indexed documents |
| `DELETE` | `/documents/{doc_id}` | Remove a document and all its stored chunks |

---

## Project Structure

```
Gemma-Chatbot-with-RAG-RAGAS-Evaluation/
│
├── backend/
│   ├── main.py           ← FastAPI app — all REST endpoints + static file serving
│   ├── rag_pipeline.py   ← PDF/DOCX parsing, chunking, ChromaDB ingestion + retrieval
│   ├── gemma_client.py   ← NVIDIA API wrapper, SSE stream parser, thinking mode
│   ├── evaluator.py      ← RAGAS-style LLM-as-judge, asyncio.gather, harmonic mean
│   ├── requirements.txt
│   ├── .env.example      ← template for NVIDIA_API_KEY and config
│   └── chroma_db/        ← local vector store (auto-created on first upload)
│
└── frontend/
    ├── index.html        ← single-page app
    ├── style.css
    └── app.js            ← drag-and-drop, SSE streaming, evaluation tab
```

---

## How to Run

### 1. Get a free NVIDIA API key

Sign up at [build.nvidia.com](https://build.nvidia.com) → generate a key (`nvapi-...`). Free tier is enough to run this.

### 2. Set up environment

```bash
git clone https://github.com/harleenkhanuja/Gemma-Chatbot-with-RAG-RAGAS-Evaluation.git
cd "Gemma-Chatbot-with-RAG-RAGAS-Evaluation/legal llm/backend"

cp .env.example .env
# Open .env and add your key:
# NVIDIA_API_KEY=nvapi-your-key-here
```

### 3. Install and run

```bash
python3 -m venv venv
source venv/bin/activate        # macOS / Linux
# venv\Scripts\activate         # Windows

pip install -r requirements.txt
python main.py
```

Open `http://localhost:8000` — the FastAPI server serves the frontend automatically.  
API docs at `http://localhost:8000/docs`.

> **First run:** downloads `all-MiniLM-L6-v2` (~90MB). One-time only — fully offline after that.

---

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `NVIDIA_API_KEY` | — | **Required.** Your NVIDIA key (`nvapi-...`) |
| `GEMMA_MODEL` | `google/gemma-4-31b-it` | Swap to `gemma-4-27b-it` if you hit rate limits |
| `CHROMA_DB_PATH` | `./chroma_db` | Where ChromaDB persists vectors locally |
| `CHUNK_SIZE` | `800` | Characters per chunk |
| `CHUNK_OVERLAP` | `100` | Overlap between chunks |
| `TOP_K_RESULTS` | `5` | Passages retrieved per query |

---

## Example questions you can ask

```
"What is the non-compete duration and geographic scope?"
"Who owns the IP created during the employment period?"
"What are the termination conditions and notice periods?"
"Are there any unlimited liability clauses in this agreement?"
"What happens to unvested equity if I'm terminated without cause?"
```

---

## Privacy

- Documents never leave your machine — only the top-K retrieved snippets go to the API
- `all-MiniLM-L6-v2` runs entirely on your own hardware
- ChromaDB stores everything locally in `./chroma_db/`
- `.env` is gitignored — your API key is never committed

> BarPal.ai provides information only, not legal advice. Always consult a qualified attorney for actual legal decisions.

---

## What I'd build next

- [ ] Support for multi-document queries — ask questions across an entire folder of contracts at once
- [ ] Clause comparison mode — "how does the IP clause in Contract A differ from Contract B?"
- [ ] Local LLM mode using Ollama — fully offline, zero API calls
- [ ] Export annotated PDF with flagged clauses highlighted
- [ ] Fine-tune the embedding model on legal text for better domain-specific retrieval

---

## What I learned building this

RAG sounds simple — chunk, embed, retrieve, generate. The actual difficulty is in the details: chunk size tuning, overlap sizing, similarity score thresholds (the 0.25 minimum score filters out irrelevant retrievals before they reach the model), SSE streaming so answers appear word-by-word instead of after a 10-second wait, and running three evaluation metrics concurrently without them blocking each other.

The RAGAS evaluation layer was the most technically interesting part. It's one thing to build a chatbot that *sounds* good. It's another to build one that can prove it's being faithful to the source material. Using the model to evaluate itself — with a structured scoring rubric — is the closest thing to a test suite I've seen for LLM outputs.

---

**Made by [Harleen Khanuja](https://www.linkedin.com/in/harleenkhanuja/)**  
