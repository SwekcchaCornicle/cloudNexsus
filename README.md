# CloudNexus — Multi-Cloud Documentation Intelligence

CloudNexus is a Python-based, microservice-oriented project for turning official cloud-platform documentation into searchable evidence and a knowledge graph. The repository currently focuses on the **document ingestion → knowledge extraction → graph/vector persistence → hybrid retrieval** workflow for AWS, Microsoft Azure, and Google Cloud documentation.

> **Project status:** Active development. The repository contains working extraction and retrieval components plus ingestion scripts and architecture notes. Some service folders and design documents are scaffolds; see [Current implementation and limitations](#current-implementation-and-limitations) before treating the system as production-ready.

## What it does

CloudNexus is designed to answer cloud-technology questions with relevant source-document context rather than relying only on an LLM's pretrained knowledge.

At a high level:

1. Collect official documentation pages from a curated manifest.
2. Submit source HTML to the ingestion API, which is responsible for producing normalized document chunks.
3. Send the ingestion artifact to the extraction API.
4. Generate embeddings and extract entities/relationships from each chunk using Google Vertex AI.
5. Persist extracted artifacts locally in the current extraction implementation; graph/vector persistence is a separate integration step in the repository's evolving pipeline.
6. Retrieve evidence using semantic vector search and keyword search, combine rankings with Reciprocal Rank Fusion, and enrich results with knowledge-graph relationships.

The retrieval API returns **evidence and context**. It does not currently generate a final natural-language answer.

## Architecture

```mermaid
flowchart TD
    A[Official documentation] --> B[Document manifest]
    B --> C[Downloader script]
    C --> D[dataset/raw]
    D --> E[Ingestion service]
    E --> F[Normalized chunks / ingestion artifact]
    F --> G[Extraction service]
    G --> H[Vertex AI Gemini extraction]
    G --> I[Vertex AI embeddings]
    H --> J[Extracted entities and relationships]
    I --> K[Chunk vectors]
    J --> L[Extraction artifact]
    K --> L
    L --> M[Graph / vector persistence integration]
    M --> N[(Neo4j)]
    Q[User question] --> R[Retrieval API]
    R --> S[Vertex query embedding]
    S --> T[Neo4j vector search]
    Q --> U[Neo4j full-text search]
    T --> V[Reciprocal Rank Fusion]
    U --> V
    V --> W[Graph relationship enrichment]
    N --> T
    N --> U
    N --> W
    W --> X[Ranked evidence response]
```

The diagram represents the intended end-to-end flow. In particular, graph/vector persistence should be configured and run before retrieval; the extraction service's documented default currently writes JSON artifacts to local disk.

## Repository layout

```text
cloudNexsus/
├── dataset/
│   ├── raw/
│   │   ├── AWS/
│   │   ├── AZURE/
│   │   └── GCP/
│   └── reports/
├── docs/
│   ├── architecture/
│   └── requirements/
├── scripts/
│   ├── document_manifest.json
│   ├── download_documents.py
│   ├── run_corpus_pipeline.py
│   └── generate_pipeline_report.py
└── services/
    ├── document-service/
    ├── extraction-service/
    ├── ingestion-service/
    └── retrieval-service/
```

### Main components

| Component | Responsibility | Current notes |
|---|---|---|
| Corpus downloader | Downloads official documentation HTML using the manifest | Includes host validation, retries, basic HTML validation, and a JSON report |
| Ingestion service | Accepts HTML and creates normalized chunks/artifacts | Used by the corpus runner; inspect its service README/config before running |
| Extraction service | Embeds chunks and extracts structured knowledge | FastAPI; supports local test mode, Vertex mode, and optional legacy AWS adapters |
| Persistence/import integration | Loads extracted knowledge and vectors into Neo4j | Required before the retrieval service can return corpus results |
| Retrieval service | Finds relevant chunks and expands graph context | FastAPI; Vertex embeddings + Neo4j vector/full-text/graph queries + RRF |
| Reports | Stores download and corpus processing status | JSON reports under `dataset/reports/` |

## Technology stack

| Area | Technology |
|---|---|
| Language | Python 3.11+ |
| API framework | FastAPI, Uvicorn |
| Data validation | Pydantic |
| Generative extraction | Google Vertex AI / Gemini through `google-genai` |
| Embeddings | Vertex AI embedding model configured by environment |
| Knowledge graph and vector retrieval | Neo4j |
| Retrieval fusion | Reciprocal Rank Fusion (RRF) |
| HTTP/document collection | Requests |
| Testing and quality | Pytest, HTTPX, Ruff |
| Container support | Dockerfiles are present for selected services |

The extraction and retrieval configurations currently default to a 1024-dimensional embedding space. Keep the embedding model and dimensionality identical between document extraction and query-time embedding.

## Prerequisites

- Python 3.11 or newer.
- Git.
- A Google Cloud project with the Vertex AI API enabled for Vertex mode.
- Google Cloud Application Default Credentials (ADC) for Vertex mode.
- A reachable Neo4j database for retrieval (and for whichever persistence/import process populates it).
- Optional: Docker, if you prefer containerized service execution.

Vertex AI usage can incur charges. Review model availability, region support, quotas, and pricing for your Google Cloud project before running large corpus jobs.

## Getting started

The repository contains separately packaged services. Install and run each service from its own directory; a root-level unified dependency/launcher configuration is not currently present.

### 1. Clone the repository

```bash
git clone https://github.com/SwekcchaCornicle/cloudNexsus.git
cd cloudNexsus
```

### 2. Download the documentation corpus

The manifest is `scripts/document_manifest.json`. It lists source IDs, cloud providers, service names, and official documentation URLs.

```bash
python -m venv .venv
```

Activate the environment, then install the downloader dependency:

**Windows CMD**
```cmd
.venv\Scripts\activate
python -m pip install requests
python scripts\download_documents.py
```

**macOS / Linux**
```bash
source .venv/bin/activate
python -m pip install requests
python scripts/download_documents.py
```

Downloaded pages are stored under `dataset/raw/<PROVIDER>/`; the download summary is written to `dataset/reports/download_report.json`.

The downloader only permits HTTPS URLs from the configured official documentation host suffixes for AWS, Azure, and GCP. Existing non-empty files are skipped.

### 3. Configure and run the extraction service

```bash
cd services/extraction-service
python -m venv .venv
```

**Windows CMD**
```cmd
.venv\Scripts\activate
python -m pip install -e ".[dev]"
copy .env.example .env
```

**macOS / Linux**
```bash
source .venv/bin/activate
python -m pip install -e ".[dev]"
cp .env.example .env
```

For local mock mode, keep `EXTRACTION_MODE=local`. This mode is useful for API and flow testing; its vectors are deterministic test values, **not semantic embeddings suitable for a production index**.

For Vertex mode, set the relevant values in `.env`:

```dotenv
EXTRACTION_MODE=vertex
GCP_PROJECT_ID=YOUR_GOOGLE_CLOUD_PROJECT_ID
GCP_REGION=global
VERTEX_CHAT_MODEL=gemini-3.8-flash
VERTEX_EMBEDDING_MODEL=gemini-embedding-001
EMBEDDING_DIMENSIONS=1024
APP_DATA_DIR=data
```

Authenticate with Google Cloud ADC (do not place access tokens or service-account private keys in the README or commit them):

```bash
gcloud auth login
gcloud auth application-default login
gcloud config set project YOUR_GOOGLE_CLOUD_PROJECT_ID
gcloud auth application-default set-quota-project YOUR_GOOGLE_CLOUD_PROJECT_ID
```

Ensure Vertex AI is enabled and the identity has the required permissions. Verify the model IDs and region against the models enabled for your project.

Run tests and start the API:

```bash
pytest -v
uvicorn app.main:app --reload --port 8001
```

Useful endpoints:

- Health: `http://127.0.0.1:8001/health`
- OpenAPI UI: `http://127.0.0.1:8001/docs`
- Extraction endpoint: `POST http://127.0.0.1:8001/api/v1/extractions`

The extraction endpoint expects an ingestion artifact matching the `IngestionArtifact` Pydantic schema. It processes each chunk, creates an embedding, extracts knowledge, validates relationship evidence against source text, and writes an extraction JSON artifact beneath the configured data directory.

### 4. Populate Neo4j before retrieval

The retrieval service expects the database to already contain the graph and chunk data produced by the project's persistence/import workflow. It uses the configured vector index and the Neo4j full-text index named `chunk_content_fulltext`.

Before starting retrieval, make sure that:

- Chunk nodes and their content/metadata are present.
- Chunk embedding vectors use the configured model and exactly 1024 dimensions.
- The vector index configured by `VECTOR_INDEX_NAME` exists and targets the correct embedding property.
- The full-text index `chunk_content_fulltext` exists and indexes chunk content.
- Entity and relationship nodes/edges use the properties expected by the retrieval queries.
- The Neo4j credentials have read access to the target database.

Do not mix local mock embeddings and Vertex embeddings in the same semantic index.

### 5. Configure and run the retrieval service

```bash
cd services/retrieval-service
python -m venv .venv
```

**Windows CMD**
```cmd
.venv\Scripts\activate
python -m pip install -e ".[dev]"
```

**macOS / Linux**
```bash
source .venv/bin/activate
python -m pip install -e ".[dev]"
```

Create a `.env` file in `services/retrieval-service/` with the connection details:

```dotenv
EMBEDDING_MODE=vertex
GCP_PROJECT_ID=YOUR_GOOGLE_CLOUD_PROJECT_ID
GCP_REGION=global
VERTEX_EMBEDDING_MODEL=gemini-embedding-001
EMBEDDING_DIMENSIONS=1024

NEO4J_URI=neo4j+s://YOUR_NEO4J_INSTANCE
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=YOUR_NEO4J_PASSWORD
NEO4J_DATABASE=neo4j

VECTOR_INDEX_NAME=chunk_embedding_index
DEFAULT_TOP_K=5
MAX_TOP_K=20
```

Start the retrieval API:

```bash
uvicorn app.main:app --reload --port 8002
```

Useful endpoints:

- Health: `http://127.0.0.1:8002/health`
- OpenAPI UI: `http://127.0.0.1:8002/docs`
- Query endpoint: `POST http://127.0.0.1:8002/api/v1/retrieval/query`

Example request (confirm exact required/optional schema fields in the service's OpenAPI docs):

```json
{
  "question": "How does AWS Lambda handle asynchronous invocation retries?",
  "top_k": 5
}
```

The response contains ranked chunks, source metadata, retrieval scores/sources, entities, and graph relationships. It is retrieval context, not a synthesized answer.

## Retrieval strategy

The retrieval service combines two independent candidate lists:

1. **Semantic search:** embeds the question with the configured Vertex embedding model and queries the Neo4j vector index.
2. **Keyword search:** searches indexed chunk text using Neo4j full-text search.
3. **Reciprocal Rank Fusion:** combines the result lists using the rank-based score `1 / (k + rank)` (the current implementation uses `k=60`).
4. **Graph enrichment:** retrieves relationships associated with each selected chunk.
5. **Response validation:** maps database records into Pydantic response schemas.

This approach balances semantically related passages with exact technical terms such as service names, API operations, and configuration keys.

A lexical-overlap reranking helper also exists in the retrieval codebase. Its source describes it as a simple baseline, not a trained cross-encoder. Do not describe it as a production neural reranker.

## Corpus pipeline scripts

| Script | Purpose |
|---|---|
| `scripts/download_documents.py` | Downloads all documents in the manifest and writes `download_report.json` |
| `scripts/run_corpus_pipeline.py` | Calls the local ingestion and extraction APIs for manifest documents, tracks completed/failed IDs, and writes state |
| `scripts/generate_pipeline_report.py` | Prints a summary from `dataset/reports/corpus_pipeline_report.json` |
| `scripts/document_manifest.json` | Source-of-truth list for the documentation corpus |

The corpus runner currently expects:

- Ingestion API at `http://127.0.0.1:8000`.
- Extraction API at `http://127.0.0.1:8001`.
- Ingestion route `POST /api/v1/ingestion/jobs`.
- Health routes at `/health` on both services.

Start the ingestion and extraction services before running the corpus runner. The runner maintains `dataset/reports/ingestion_extraction_state.json` so completed documents can be skipped on a subsequent run. Review the script before batch execution: it currently skips the first manifest entry, which is treated in code as already tested.

## Tests

Run tests within each packaged service directory:

```bash
python -m pip install -e ".[dev]"
pytest -v
```

The retrieval service includes tests for retrieval schemas, BM25 behavior, RRF ranking, reranking, and evaluation metrics. The extraction service defines a pytest test configuration and development dependencies.

## Configuration and security

- Keep `.env`, service credentials, private keys, and database passwords out of version control.
- Use `.env.example` as a template; replace all placeholder values locally.
- Prefer Google Cloud ADC or workload identity over hard-coded cloud credentials.
- Use TLS-enabled Neo4j connection URIs for remote deployments.
- Restrict database/network access to the services that need it.
- Do not expose raw exception details or secrets in API responses.
- Validate downloaded content and review source URLs before adding them to the manifest.
- Set appropriate Vertex quotas and monitor usage when processing large corpora.

## Current implementation and limitations

This README intentionally distinguishes repository code from the target architecture:

- The top-level README was previously a placeholder; this document describes the code currently visible in the repository.
- The extraction service's documented artifact store is local filesystem storage. Its endpoint does not itself write to Neo4j.
- The retrieval service requires a populated Neo4j database and pre-created vector/full-text indexes. It does not ingest documents.
- Retrieval returns evidence/context. A dedicated answer-generation layer is not implemented in the retrieval endpoint.
- The root `pyproject.toml` and the `document-service` files are currently empty in the inspected revision. Do not use them as install/run instructions.
- The corpus runner expects an ingestion service on port 8000; make sure its implementation and configuration are present before running the full pipeline.
- The architecture and requirements markdown files are currently skeletal placeholders; service-level code and READMEs provide more actionable details.
- Production concerns such as durable job orchestration, retries with backoff across every stage, idempotent writes, concurrency limits, secrets management, tracing/metrics, and deployment automation need further work.

## Architecture and service documentation

- [Extraction service README](services/extraction-service/README.md)
- [Retrieval function flow](services/retrieval-service/docs/FUNCTION_FLOW.md)
- [Retrieval Neo4j expectations](services/retrieval-service/docs/NEO4J_EXPECTATIONS.md)
- [Architecture docs](docs/architecture/)
- [Requirements docs](docs/requirements/)

## Contributing

1. Create a feature branch.
2. Keep service dependencies isolated in each service's `pyproject.toml`.
3. Add or update tests for changes to API contracts, extraction schemas, ranking, and graph queries.
4. Keep configuration examples free of real credentials.
5. Update the relevant service documentation and this README when behavior or setup changes.

## License

No license file was present in the inspected repository revision. Unless a license is added, assume that reuse and redistribution are not granted by an explicit open-source license.

---

**Repository:** [SwekcchaCornicle/cloudNexsus](https://github.com/SwekcchaCornicle/cloudNexsus)
