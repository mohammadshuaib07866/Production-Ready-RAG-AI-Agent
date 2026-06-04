# Production-Ready-RAG-AI-Agent

A production-ready Retrieval-Augmented Generation (RAG) AI agent built with FastAPI, Inngest event functions, Qdrant vector storage, and OpenAI embeddings and completion models.

## Overview

This project ingests PDF files, splits the text into searchable chunks, stores embeddings in a Qdrant collection, and answers user questions by retrieving the most relevant context and generating responses with OpenAI.

Key features:
- PDF ingestion and chunking using `llama-index` readers
- OpenAI embeddings for document vectors
- Qdrant as the vector database for semantic search
- Event-driven ingestion and query workflows via `inngest`
- API served with `FastAPI`

## Architecture

- `main.py` defines two Inngest functions:
  - `rag_ingest_pdf` to ingest PDF content into Qdrant
  - `rag_query_pdf_ai` to perform semantic search and generate a response
- `data_loader.py` loads PDF text, splits into chunks, and creates embeddings
- `vector_db.py` wraps `QdrantClient` for upsert and search operations
- `custom_types.py` defines Pydantic schemas for structured event data

## Requirements

- Python 3.13+
- Local or remote Qdrant instance running on `http://localhost:6333`
- OpenAI API key

## Installation

1. Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

If `requirements.txt` is not present, install from `pyproject.toml`:

```bash
pip install .
```

## Environment Variables

Create a `.env` file in the project root and add:

```text
OPENAI_API_KEY=your_openai_api_key
```

## Running Qdrant

Start Qdrant locally before using the application.

Example Docker command:

```bash
docker run -d --name qdrant -p 6333:6333 -v "$(pwd)/qdrant_storage:/qdrant/storage" qdrant/qdrant
```

## Running the Application

Start the FastAPI app with Uvicorn:

```bash
uvicorn main:app --reload
```

The API is now available at `http://127.0.0.1:8000`.

## Usage

### Ingest a PDF

Trigger the event-based ingestion function by sending JSON with `pdf_path` and optional `source_id`.

Example payload:

```json
{
  "type": "event",
  "event": "rag/ingest_pdf",
  "data": {
    "pdf_path": "./docs/my-file.pdf",
    "source_id": "my-file"
  }
}
```

This function:
- reads the PDF
- splits the text into chunks
- generates embeddings
- upserts vectors into Qdrant

### Query the RAG Agent

Send a query event with a `question` and optional `top_k`.

Example payload:

```json
{
  "type": "event",
  "event": "rag/query",
  "data": {
    "question": "What is the main topic of the report?",
    "top_k": 5
  }
}
```

The query flow:
- embeds the question
- searches Qdrant for relevant chunks
- builds a context block
- calls OpenAI to generate an answer using only the retrieved context

## Project Files

- `main.py`: FastAPI application and Inngest function definitions
- `data_loader.py`: PDF reading, chunking, and embeddings
- `vector_db.py`: Qdrant storage wrapper for upsert/search
- `custom_types.py`: Pydantic models for function inputs and outputs
- `pyproject.toml`: package metadata and dependencies

## Customization

- Change `EMBED_MODEL` in `data_loader.py` to use another OpenAI embedding model
- Update `main.py` to use a different OpenAI completion model or adjust prompt settings
- Modify `QdrantStorage` in `vector_db.py` to change the collection name, vector dimension, or distance metric

## Notes

- Ensure the Qdrant collection exists or allow `QdrantStorage` to create it automatically
- The application currently expects local Qdrant at `http://localhost:6333`
- `OPENAI_API_KEY` must be set for both embedding and generation requests

## License

This project is released under the terms of the license in `LICENSE`.
