# lex-chile
RAG system for question-answering over Chilean legislation with article-level citations

**Retrieval-Augmented Generation system for Chilean law.**

Ask natural-language questions about Chilean legislation and get grounded answers with article-level citations.

## What it does

- Ingests the full corpus of Chilean laws from markdown sources
- Retrieves the most relevant legal articles via semantic search (FAISS + multilingual embeddings)
- Generates accurate, cited answers using an LLM with retrieved context
- Exposes a FastAPI REST endpoint and an optional Gradio demo UI

## Architecture

```
User query
  │
  ▼
FastAPI ─► Embedding model ─► FAISS index ─► Top-k articles
  │                                              │
  ▼                                              ▼
LLM (Claude / GPT / local) ◄── prompt + context ──┘
  │
  ▼
Cited answer
```

## Tech stack

| Layer | Tool |
|-------|------|
| Embeddings | `intfloat/multilingual-e5-large` via `sentence-transformers` |
| Vector store | FAISS (flat index, upgradeable to HNSW) |
| Backend | FastAPI, Python 3.11+ |
| LLM | Anthropic Claude API (swappable) |
| Containerization | Docker |
| Deployment | AWS Fargate |
| Data source | [Leyes de Chile (markdown)](https://github.com/legalize-dev/legalize-cl) |

## Quickstart

```bash
# Clone
git clone https://github.com/on1link/lex-chile.git
cd lex-chile

# Install
pip install -r requirements.txt

# Index the corpus (first run only)
python scripts/build_index.py --source data/laws/

# Run the API
uvicorn app.main:app --reload

# Query
curl -X POST http://localhost:8000/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "¿Qué dice la ley sobre el arriendo de viviendas?"}'
```

## Project structure

```
lex-chile/
├── app/
│   ├── main.py              # FastAPI app
│   ├── retriever.py         # FAISS search logic
│   ├── generator.py         # LLM prompt + response
│   └── config.py            # Settings
├── scripts/
│   ├── build_index.py       # Parse markdown → embeddings → FAISS
│   └── evaluate.py          # Retrieval quality metrics
├── data/
│   └── laws/                # Markdown source (gitignored or submodule)
├── tests/
├── Dockerfile
├── requirements.txt
└── README.md
```

## Evaluation (TODO)

Retrieval quality is measured with the companion benchmark [`lex-bench`](https://github.com/on1linklex-bench). Key metrics: Recall@5, Recall@10, MRR, answer faithfulness.

## Related projects (TODO)

| Repo | Description |
|------|-------------|
| [`lex-chile-embeddings`](https://github.com/on1link/lex-chile-embeddings) | Pre-computed article-level embeddings dataset (HuggingFace) |
| [`lex-bench`](https://github.com/on1link/lex-bench) | QA evaluation benchmark for Chilean legal retrieval |

## Roadmap

- [ ] Core RAG pipeline
- [ ] FastAPI deployment
- [ ] Docker + AWS Fargate
- [ ] Gradio demo on HuggingFace Spaces
- [ ] Hybrid search (BM25 + dense)
- [ ] Multi-turn conversation with memory
- [ ] Agentic compliance checklist mode

## License

MIT — see [LICENSE](LICENSE).

The underlying legal texts are public domain under Chilean law (Art. 7, Ley 17.336). The markdown source is subject to the license of its originating repository.
