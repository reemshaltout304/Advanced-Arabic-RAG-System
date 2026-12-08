# Advanced Arabic RAG System

An end-to-end Arabic document question-answering application using PDF ingestion, multilingual embeddings, FAISS, BM25 hybrid retrieval, reranking, and a local LLM through Ollama.

## Features

- Extract text from PDF files while preserving filename and page number.
- Character-based chunking with configurable overlap.
- Multilingual embeddings using `intfloat/multilingual-e5-base`.
- Dense retrieval with FAISS inner-product similarity.
- Sparse retrieval with BM25.
- Reciprocal Rank Fusion (RRF) to combine retrieval rankings.
- Optional multilingual reranking using `BAAI/bge-reranker-v2-m3`.
- Arabic answer generation through a locally hosted Ollama model.
- FastAPI endpoints and a Streamlit interface.
- Basic retrieval evaluation using Recall@K and Mean Reciprocal Rank (MRR).
- Unit tests for text chunking.

## Architecture

```text
PDF files
   |
   v
PDF text extraction (PyMuPDF)
   |
   v
Chunking + source/page metadata
   |
   +-------------------------+
   |                         |
   v                         v
Multilingual embeddings     BM25 index
   |                         |
   v                         |
FAISS dense search           |
   |                         |
   +-----------+-------------+
               |
               v
     Reciprocal Rank Fusion
               |
               v
       Optional Reranker
               |
               v
      Retrieved text chunks
               |
               v
       Ollama Arabic LLM
               |
               v
      Answer + source chunks
```

## Requirements

- Python 3.10 or 3.11 recommended.
- A machine with enough RAM to load the embedding and reranking models.
- Ollama installed locally for answer generation.
- PDF documents containing selectable text. Scanned PDFs need OCR before ingestion.

The first run downloads the embedding and reranker models from Hugging Face. Model loading can require substantial RAM/VRAM. For limited hardware, set `USE_RERANKER=false` in `.env`.

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/advanced-arabic-rag.git
cd advanced-arabic-rag

python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

Create your local configuration:

```bash
cp .env.example .env
```

On Windows Command Prompt, use:

```bat
copy .env.example .env
```

## Configure the LLM

Install Ollama from https://ollama.com and pull a model:

```bash
ollama pull qwen2.5:7b
```

Make sure the Ollama service is running. You can select another Ollama model by changing `OLLAMA_MODEL` in `.env`.

The retrieval and indexing components do not require Ollama; Ollama is used only to generate natural-language answers.

## Add documents and build the index

1. Place one or more text-based PDF files in `data/pdfs/`.
2. Build the index:

```bash
python -c "from app.pipeline import build_knowledge_base; print(build_knowledge_base())"
```

The generated FAISS index and metadata are stored locally in `data/index/`. These files are ignored by Git by default.

## Run the Streamlit interface

```bash
streamlit run app/ui.py
```

Use the sidebar button to build or refresh the index, then ask questions in Arabic.

## Run the FastAPI service

```bash
uvicorn app.api:app --reload
```

Open the interactive API documentation at `http://127.0.0.1:8000/docs`.

### API examples

Build or refresh the index:

```bash
curl -X POST http://127.0.0.1:8000/ingest
```

Ask a question:

```bash
curl -X POST http://127.0.0.1:8000/ask \
  -H "Content-Type: application/json" \
  -d "{\"question\":\"ما الموضوع الرئيسي في المستند؟\"}"
```

The response contains an answer and retrieved source chunks with filenames and page numbers.

## Evaluation

Create a JSON file such as `evaluation_questions.example.json`:

```json
[
  {
    "question": "ما الهدف الرئيسي من المستند؟",
    "relevant_sources": ["example.pdf"]
  }
]
```

Run:

```bash
python -m app.evaluate evaluation_questions.example.json
```

The script reports:
- **Recall@K**: whether at least one relevant source document was retrieved in the top K results.
- **MRR**: the reciprocal rank of the first relevant source.

This is a small retrieval evaluation utility, not a complete answer-quality evaluation. Prepare a representative, manually verified question set before reporting metrics.

## Project structure

```text
advanced-arabic-rag/
├── app/
│   ├── __init__.py
│   ├── api.py
│   ├── config.py
│   ├── evaluate.py
│   ├── generation.py
│   ├── ingestion.py
│   ├── pipeline.py
│   ├── retrieval.py
│   └── ui.py
├── data/
│   ├── index/
│   └── pdfs/
├── tests/
│   └── test_chunking.py
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Tests

```bash
pytest -q
```

## Important limitations

- PDF extraction works best with selectable text. OCR is not included.
- Chunking is character-based rather than semantic.
- BM25 uses simple whitespace tokenization; production Arabic search may benefit from Arabic normalization, stemming, and a dedicated tokenizer.
- E5 query and passage prefixes are used as recommended by the model family.
- Reranking can be computationally expensive; it can be disabled in `.env`.
- The LLM is instructed to answer only from retrieved context, but generation models can still hallucinate. Verify important answers against the cited pages.
- The evaluation script measures source retrieval, not factual correctness or answer faithfulness.
- No benchmark scores are claimed. Evaluate on a manually reviewed dataset before presenting performance numbers.
- The app is a research/portfolio prototype, not a production-secured multi-user service.

## Future improvements

- Add OCR support for scanned Arabic PDFs.
- Add Arabic text normalization and morphological tokenization.
- Add semantic chunking and metadata filters.
- Add citation-grounded answer verification.
- Add a larger evaluation set with retrieval and answer-quality metrics.
- Add Docker, authentication, logging, and deployment configuration.

## License

Choose a license before publishing. If you do not intend to grant reuse rights yet, do not add a permissive license automatically.
