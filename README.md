# rookie_rag

Ask questions about a PDF. Upload a file, type a question, and get an answer drawn from the document, with page numbers.

It is a small Retrieval-Augmented Generation (RAG) app with two services:

- **`ragmodel/`**: a Python (FastAPI) service that indexes PDFs and answers questions
- **`express server/`**: a Node (Express) server that hosts the web page and forwards requests to the Python service

## How it works

```
Browser ──> Express (:3000) ──> FastAPI (:8000) ──> Qdrant (vectors)
                                       └──────────> Hugging Face (LLM)
```

1. The PDF is converted to Markdown with `pymupdf4llm`.
2. The text is split by headings, and long sections are split again (1200 characters, 100 overlap).
3. Chunks are embedded on the CPU with `BAAI/bge-base-en-v1.5` and stored in Qdrant.
4. The 4 chunks closest to the question are sent to the LLM (`deepseek-ai/DeepSeek-R1` by default).
5. The model is instructed to answer only from those excerpts and to cite pages.

Each PDF gets its own Qdrant collection, named from a hash of the file, so the same file is indexed only once.

## Requirements

- Python 3.13 or newer
- Node.js 18 or newer
- A [Hugging Face access token](https://huggingface.co/settings/tokens) that can call Inference Providers
- A [Qdrant](https://qdrant.tech/) instance (Qdrant Cloud or self-hosted)

## Setup

### 1. Clone

```bash
git clone https://github.com/shreyash07-25/rookie_rag.git
cd rookie_rag
```

### 2. Configure

Create `ragmodel/.env`:

```env
HF_TOKEN=your_hugging_face_token
QDRANT_URL=https://your-cluster-url:6333
QDRANT_API_KEY=your_qdrant_api_key

# Optional: use a different model
# HF_LLM_MODEL=deepseek-ai/DeepSeek-R1
```

For a local Qdrant without authentication, start it with `docker run -p 6333:6333 qdrant/qdrant`, set `QDRANT_URL=http://localhost:6333`, and leave out `QDRANT_API_KEY`.

### 3. Start the Python service

With [uv](https://docs.astral.sh/uv/):

```bash
cd ragmodel
uv sync
uv run uvicorn rag:app --port 8000
```

Or with pip:

```bash
cd ragmodel
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn rag:app --port 8000
```

The first start downloads the embedding model, so it takes longer.

### 4. Start the web server

In a second terminal, from the repository root:

```bash
cd "express server"
npm install
node server.js
```

Open <http://localhost:3000>, choose a PDF, and ask a question.

## API

You can also call the Python service directly:

```bash
curl -X POST http://127.0.0.1:8000/process-pdf \
  -F "file=@document.pdf" \
  -F "question=What is this document about?"
```

```json
{ "answer": "..." }
```

| Endpoint | Service | Form fields |
|---|---|---|
| `POST /process-pdf` | FastAPI, port 8000 | `file`, `question` |
| `POST /upload-pdf` | Express, port 3000 | `pdf`, `question` |

The Python service returns `400` for an empty file and `422` when no text can be extracted. Interactive API docs are at <http://127.0.0.1:8000/docs>.

## Project structure

```
rookie_rag/
├── express server/
│   ├── public/          # index.html, script.js, style.css
│   ├── server.js
│   └── package.json
└── ragmodel/
    ├── rag.py           # indexing, retrieval and the API
    ├── pyproject.toml
    ├── requirements.txt
    └── uv.lock
```

## Limitations

- There is no authentication, rate limiting or upload size limit, so do not expose it publicly as it is.
- The Express server reports every backend error as "PDF processing failed". Check the terminal logs for the cause.
- If indexing fails partway, delete that PDF's `pdf_...` collection in Qdrant before retrying.
- Collections are never deleted automatically.
- The Python service address (`http://127.0.0.1:8000`) is hardcoded in `server.js`.
