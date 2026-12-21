# Enterprise IT Support | Agentic RAG Copilot

A knowledge-grounded IT support assistant built with Python, FastAPI, LangGraph and Pinecone. The application prioritizes internal knowledge, evaluates retrieved evidence, and falls back to external search when necessary.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Agentic_RAG-343434)
![Pinecone](https://img.shields.io/badge/Pinecone-Vector_Database-343434)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

> **Project status:** Tutorial-based learning implementation. Local setup and end-to-end behavior are still being validated. See [Acknowledgements](#acknowledgements).

## Overview

Enterprise IT teams maintain large collections of internal policies, troubleshooting guides and service desk runbooks. Employees may struggle to locate relevant information, resulting in repetitive support requests.

This project explores how an agentic Retrieval-Augmented Generation (RAG) workflow can address that problem through evidence-based retrieval, conditional decision-making and controlled fallback to public information.

The demonstration uses NovaRetail, a fictional retail organization, and sample IT support documentation. It is not connected to a real employer's systems or knowledge base.

## Core capabilities

The reference implementation is designed to support:

- **Private knowledge retrieval:** Search company documentation stored in Pinecone before consulting public sources for IT support questions.
- **Evidence evaluation:** Assess the relevance and adequacy of retrieved information before generating an answer.
- **Conditional web fallback:** Use Tavily when internal evidence is insufficient and distinguish external information from internal policy.
- **Query rewriting:** Reformulate weak queries and retry retrieval with a bounded retry mechanism.
- **Direct conversation:** Handle greetings without unnecessary retrieval calls.
- **Document ingestion:** Load PDF, TXT, Markdown and DOCX documents through a protected ingestion endpoint.
- **Workflow transparency:** Return decision traces and citation fields, with basic SQLite audit logging.
- **Web interface:** Provide a lightweight HTML, CSS and JavaScript interface backed by FastAPI.

## System architecture

```mermaid
flowchart TD
    U[Employee] --> UI[Web interface]
    UI --> API[FastAPI REST API]
    API --> G[LangGraph orchestration]
    G --> L[Groq LLM]
    G --> V[Pinecone knowledge base]
    G --> W[Tavily web search]
    API --> A[(SQLite audit log)]
    D[Company documents] --> I[Document ingestion]
    I --> E[Embedding model]
    E --> V
```

The API layer separates client interaction from the RAG workflow. LangGraph manages state and conditional transitions, while the retrieval, generation, ingestion and audit components have distinct responsibilities.

## Agentic RAG workflow

Unlike a conventional retrieve-and-generate pipeline, this workflow evaluates evidence and dynamically selects its next action.

```mermaid
flowchart TD
    Q[User question] --> R{Question routing}
    R -->|Greeting| D[Direct response]
    R -->|IT support| K[Retrieve internal knowledge]
    K --> G{Private evidence sufficient?}
    G -->|Yes| A[Generate internal KB answer]
    G -->|No| W[Search public web]
    W --> H{Web evidence sufficient?}
    H -->|Yes| B[Generate external answer with warning]
    H -->|No| T{Retry limit reached?}
    T -->|No| S[Rewrite query]
    S --> K
    T -->|Yes| F[Return insufficient evidence]
```

| Design decision | Rationale |
| --- | --- |
| Private KB first | Prefer organization-specific guidance over generic public information. |
| Evidence grading | Reduce reliance on irrelevant retrieved passages. |
| Conditional fallback | Avoid unnecessary external requests. |
| Bounded retries | Prevent unbounded query-rewriting loops. |
| Decision tracing | Make routing and retrieval behavior easier to inspect and debug. |

Evidence grading is not a guarantee of factual accuracy. Generated answers still require appropriate verification.

## Technology stack

| Component | Technology |
| --- | --- |
| Backend and REST API | Python, FastAPI |
| Agent orchestration | LangGraph |
| Language model | Groq; OpenAI fallback as described in reference configuration |
| Embeddings | Configurable embedding model (see configuration note below) |
| Vector database | Pinecone |
| External search | Tavily |
| Frontend | HTML, CSS, JavaScript |
| Audit storage | SQLite |
| Packaging | Docker |

## Repository structure

Based on the tutorial's documented layout:

```text
.
├── app/
│   ├── api/
│   │   └── routes.py
│   ├── core/
│   │   ├── config.py
│   │   └── logging.py
│   ├── rag/
│   │   ├── state.py
│   │   ├── vectorstore.py
│   │   └── workflow.py
│   ├── services/
│   │   ├── audit.py
│   │   └── ingestion.py
│   └── main.py
├── data/sample_kb/
├── static/
│   ├── css/style.css
│   └── js/app.js
├── templates/index.html
├── tests/test_ingestion.py
├── uploads/
├── .env.example
├── Dockerfile
├── ingest_sample_kb.py
├── requirements.txt
├── run.py
└── README.md
```

## Getting started

### 1. Create a virtual environment

From the repository root:

```bash
python -m venv .venv
```

macOS/Linux:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 2. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 3. Configure environment variables

Copy `.env.example` to `.env` and populate the required credentials.

```bash
cp .env.example .env
```

Example configuration from the tutorial (placeholders only):

```dotenv
GROQ_API_KEY=your_groq_api_key
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX_NAME=fde-it-support-rag
PINECONE_NAMESPACE=company-it-kb
GROQ_MODEL=openai/gpt-oss-20b
OPENAI_MODEL=gpt-4o-mini
EMBEDDING_MODEL=text-embedding-3-small
ADMIN_API_KEY=replace-with-a-secure-random-secret
APP_ENV=development
```

**Configuration note:** The tutorial describes both HuggingFace `all-MiniLM-L6-v2` (384 dimensions) and OpenAI `text-embedding-3-small` in different sections. Verify the actual embedding implementation in `app/rag/vectorstore.py` and settings in `app/core/config.py` before creating or populating a Pinecone index. The index dimension must match the selected embedding model's output, and ingestion and retrieval must use compatible embeddings.

Never commit real credentials or `.env` to GitHub.

### 4. Ingest the sample knowledge base

```bash
python ingest_sample_kb.py
```

The ingestion pipeline loads source documents, splits text into chunks, generates embeddings and indexes them in Pinecone.

### 5. Start the application

```bash
python run.py
```

- Web application: http://127.0.0.1:8000
- Interactive API documentation: http://127.0.0.1:8000/docs

### Troubleshooting

If startup fails with `ModuleNotFoundError: No module named 'pydantic_settings'`, verify that the correct virtual environment is active and that the project dependencies have been installed.

```bash
python -m pip show pydantic-settings
python -m pip install pydantic-settings
```

If the dependency is missing from `requirements.txt`, update the dependency declaration to make future installations reproducible.

## API reference

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/health` | Application health check |
| POST | `/api/chat` | Submit a question and execute the agentic workflow |
| POST | `/api/ingest` | Upload and index a document; requires `X-Admin-Key` |

Example chat request:

```bash
curl -X POST http://127.0.0.1:8000/api/chat \
  -H 'Content-Type: application/json' \
  -d '{"question":"How do I reset my company password?"}'
```

Illustrative response structure from the tutorial (not a captured test result):

```json
{
  "answer": "...",
  "source_used": "private_kb",
  "trace": [
    "Router → KB",
    "Private KB retrieval → 4 chunks",
    "KB evidence grade → GOOD",
    "Answer generation → PRIVATE KB"
  ],
  "citations": []
}
```

## Example validation scenarios

These are intended test scenarios, not verified execution results.

| Scenario | Example question | Expected behavior |
| --- | --- | --- |
| Internal retrieval | How do I connect to the company VPN from home? | Retrieve and answer from the private KB when evidence is sufficient. |
| Security policy | Can IT support ask me for my MFA code? | Answer using the internal security handbook. |
| External fallback | What is the latest Microsoft Teams outage guidance? | Search the web if the internal KB is insufficient. |
| Query rewriting | My communication app is acting strange. What should I do? | Rewrite and retry if both evidence sources are weak. |
| Direct conversation | Hello! | Respond without unnecessary retrieval. |
| Document ingestion | Upload a sample company policy. | Validate, chunk, embed and index the document using authorized ingestion. |

## Security and operational considerations

The reference design includes environment-based secrets, an admin API key for ingestion and basic audit logging. These are baseline controls, not a complete enterprise security architecture.

Before using the system with real enterprise data, consider user authentication, document-level authorization, sensitive-data redaction before external search, third-party data handling, prompt-injection defenses, rate limiting, upload validation and audit retention policies. Use synthetic or non-confidential documents for public demonstrations.

## Learning objectives

This project is an opportunity to practice:

- Building modular Python services and REST APIs.
- Implementing stateful AI workflows with conditional execution.
- Integrating vector retrieval and external APIs.
- Understanding embedding compatibility and document ingestion.
- Designing for failure handling, observability and security.
- Reproducing and debugging an end-to-end application.

## Future development

The following are proposed enhancements, not claims of completed functionality:

- [ ] Verify local installation and document successful demo results.
- [ ] Add automated API and workflow tests, including failure-path tests.
- [ ] Add a repeatable RAG evaluation dataset and measure retrieval and answer quality.
- [ ] Implement authentication and role-based document access.
- [ ] Add sensitive-data filtering before external search.
- [ ] Introduce structured logging, latency metrics and request correlation IDs.
- [ ] Configure CI checks and validate container deployment.
- [ ] Add screenshots and a demonstration video.
