# Meridian AI

## Project summary

Meridian AI is a web app for Aldermoor Industries. Aldermoor is headquartered in Germany and builds machines that fill and pack bottles and boxes. It buys machine parts from suppliers around the world, so each purchase needs checks on supplier risk, tax, currency and accounting. The app does two jobs with AI:

1. **Ask questions about your documents.** Upload policy PDFs, contracts or reports, then ask in plain English. Answers come only from the uploaded text.
2. **Audit a purchase before payment.** Paste a purchase request. Three specialist agents check risk and compliance, tax and treasury, and finance and control. A CFO step writes one memo with a decision: approved to pay, conditional hold, or rejected.

### What problem it solves

- Reviews are slow, because each department waits for someone to check the request.
- Each department's rules are hidden in long PDFs, so two buyers can get different answers to the same question.
- There is no trail of why a purchase was approved, which matters when an auditor asks.
- A missed check can cause legal problems, treat an asset as a running cost, or accept an off-market exchange rate.

### Who uses it

- **Buyer:** submits purchase requests and reads the audit memo.
- **Policy owner:** uploads the policy documents.
- **Anyone:** asks what the policies say, in plain English.
- **Developers and IT:** watch the system status and logs.

### Decision rules

| Check | Rule |
|---|---|
| Sanctions | A match on a sanctions list is a RED ALERT, and the verdict is rejected. |
| Credit score | 75 or more is low risk. 50–74 needs a deposit or a letter of credit. Below 50 escalates to the CFO. |
| Tax and duty | German import VAT of 19%, plus customs duty by tariff code. |
| Exchange rate | The quoted rate must be within 5% of the market rate. A larger gap is an FX ALERT, and the verdict is a conditional hold. |
| Asset or running cost | Each purchase is classed as CapEx or OpEx. |
| Approval | Above €250,000 needs the department head. Above €1,000,000 needs the CFO and the management board. |

Example outcomes:
- **Approved to pay:** 20 spare servo motors, €38,000, well-known supplier, exchange rate within 5%.
- **Conditional hold:** 200 PLC controllers, €480,000, fictional supplier, quoted rate 163.5 JPY per EUR. This triggers an FX alert, a high credit risk and the €250,000 approval threshold.
- **Rejected:** the same order from a sanctioned supplier. This is a RED ALERT on the sanctions list.

### Architecture

```mermaid
flowchart LR
    U["Browser"] -->|HTTPS| FE["React frontend<br/>4 tabs"]
    FE -->|"/api"| API["FastAPI server"]
    API --> RAG["Document helper<br/>RAG Q&A"]
    API --> AG["Audit helper<br/>3 specialists + CFO"]
    RAG --> EMB["Embeddings<br/>Gemini API or Vertex AI"]
    RAG --> VS[("Vector store<br/>Chroma or Vertex AI Vector Search")]
    RAG --> DS[("Document store<br/>disk or Cloud Storage")]
    RAG --> LLM["Gemini model"]
    AG --> LLM
    AG --> FX["Frankfurter FX API<br/>live rate"]
```

The diagram shows local and cloud mode together. Phase 8 lists which service each mode uses.

### The six parts

| Part | What it covers | Where in the code |
|---|---|---|
| 1. Find the right rule | Document Q&A (RAG) | `backend/rag/` |
| 2. Decide by written rules | Agents, prompts and tools | `backend/agent/` |
| 3. Make it trustworthy | Logging and tests | `backend/logger/`, `backend/tests/` |
| 4. Check from several angles | Three specialists and the CFO memo | `backend/agent/` |
| 5. Let people use it | API and web app | `backend/api/`, `frontend/` |
| 6. Reach other people | Docker and deployment | `Dockerfile`, `.github/workflows/deploy.yml` |

### Limits

- There is no sign-in. Anyone with the web address can use the app, so use only fictional documents.
- AI wording changes between runs. Rely on the decision lines, not the exact wording.
- Document Q&A and the audit are separate. The audit does not read uploaded documents.
- Sanctions, credit and tax checks use the model's built-in knowledge. Only the exchange rate is live data.
- Upload history is kept in server memory and resets when the server restarts.
- Only text PDFs work. Scanned, image-only PDFs do not.

## Project phases

Phases 1 and 2 run in the local Meridian AI backend. Phase 1 provides local PDF question answering, and Phase 2 adds the procurement audit agents. Phase 2 still requires configured model access and uses the Frankfurter API for exchange-rate validation when available. Phase 3 focuses on unit tests for the agent, RAG, and API endpoint code. Phase 4 adds centralized structured logging and monitoring support. Phase 5 adds custom exceptions for expected configuration and document-ingestion failures.

This README documents eleven phases of Meridian AI:

- [Phase 1 — Local PDF question answering](#phase-1--local-pdf-question-answering)
- [Phase 2 — Local agentic procurement audit](#phase-2--agentic-procurement-audit)
- [Phase 3 — Unit testing](#phase-3--unit-testing)
- [Phase 4 — Logging and monitoring](#phase-4--logging-and-monitoring)
- [Phase 5 — Custom exceptions](#phase-5--custom-exceptions)
- [Phase 6 — API docs, status, ingestion and lifespan](#phase-6--api-docs-status-ingestion-and-lifespan)
- [Phase 7 — React frontend](#phase-7--react-frontend)
- [Phase 8 — Cloud mode](#phase-8--cloud-mode)
- [Phase 9 — Test suites (fake and live)](#phase-9--test-suites-fake-and-live)
- [Phase 10 — Docker](#phase-10--docker)
- [Phase 11 — Deploy to Google Cloud](#phase-11--deploy-to-google-cloud)

# Phase 1 — Local PDF question answering

Phase 1 provides a local, non-cloud backend for checking service health and asking questions about uploaded PDF documents. It includes a health-check endpoint, a PDF upload endpoint, an upload-history endpoint, and a document-question endpoint.

PDFs are saved locally, their text is split into chunks, and the chunks are embedded with Google's Gemini embedding model and indexed in a local Chroma database. Answers are generated from retrieved document text using a Gemini chat model. No Google Cloud project or cloud credentials are needed. No separate logger or custom exception configuration is needed to run this phase.

## Requirements

- Python 3.12
- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- Git
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey)

## Set up and run locally

Clone the repository and move into the project directory:

```bash
git clone <this-repo>
cd meridian-ai-learner
```

Initialize the project with uv and install its dependencies:

```bash
uv init --bare
uv python pin 3.12
uv add -r requirements.txt
uv sync
```

Create your local environment file:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Edit `.env` and set your Gemini API key:

```dotenv
APP_MODE=local
GOOGLE_API_KEY=your-gemini-api-key
```

Start the backend from the project root:

```bash
uv run uvicorn api.main:app --app-dir backend --reload --port 8080
```

Interactive API documentation is available at [http://localhost:8080/docs](http://localhost:8080/docs). The server reads `.env` from the project root even though the application code is in `backend/`.

## Phase 1 endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/health` | Check that the backend is responding. |
| `POST` | `/api/rag/upload` | Upload one or more PDF files, save the originals, and ingest their text into the vector store. |
| `GET` | `/api/rag/uploads` | Return upload history for the current backend process. |
| `POST` | `/api/rag/ask` | Ask a question about indexed documents. |

### Health check

```bash
curl http://localhost:8080/api/health
```

The response includes `status: "ok"` and the active mode (`local`).

### Upload PDFs

In `/docs`, select **POST /api/rag/upload**, click **Try it out**, add one or more PDF files under `files`, and execute the request. The endpoint accepts `files: list[UploadFile]`. Non-PDF files are skipped. The response reports each file's status, page count, and indexed chunk count where applicable.

You can also upload a sample PDF with curl:

```bash
curl -X POST http://localhost:8080/api/rag/upload \
  -F "files=@sample_docs/aldermoor_annual_report_fy2024.pdf"
```

Each uploaded original is saved to local document storage, then ingested by extracting and splitting its text and saving chunks to Chroma. The supplied notes use two names for the local PDF folder: `meridian_docs/uploads/` in the learning notes and `.meridian/uploads/` in the existing setup. The existing setup places the local data under `.meridian/` by default, with `.meridian/chroma/` for the Chroma index. Both storage folders are created as needed and ignored by Git. Set `LOCAL_DATA_DIR` in `.env` to choose a different local data root. Uploaded PDFs and the vector index remain after restarting the backend. Scanned image-only PDFs may not contain extractable text to index.

### View upload history

Use the upload-history **GET** route shown in `/docs` to retrieve upload history. Its exact path was not included in the supplied README notes. Each upload is recorded in an in-memory `upload_history` dictionary. The history resets when the backend process restarts; it is not the persistent store for the original PDFs or Chroma index.

### Ask questions about uploaded documents

Use **POST /api/rag/ask** in `/docs` with a JSON body:

```json
{
  "query": "What was Aldermoor Industries' total revenue in FY2024?"
}
```

The response contains an `answer` field. The question endpoint accepts the custom Pydantic `QueryRequest` schema and returns `QueryResponse`.

```bash
curl -X POST http://localhost:8080/api/rag/ask \
  -H "Content-Type: application/json" \
  -d '{"query":"What was Aldermoor Industries total revenue in FY2024?"}'
```

The default retrieval method is `similarity`. An optional `retriever_type` can select `similarity`, `multiquery`, `contextual`, `mmr`, or `hyde`.

## Architecture and file-by-file learning notes

### `data_ingestion`

The ingestion flow prepares uploaded PDFs for semantic search:

1. `PyPDFLoader` loads a PDF into a list of LangChain `Document` objects (`langchain_core.documents.Document`), with page content and metadata.
2. `RecursiveCharacterTextSplitter` (`langchain_text_splitters.RecursiveCharacterTextSplitter`) divides the loaded documents into smaller text chunks.
3. A unique ID is generated for each chunk so individual chunks can be stored and identified in the vector store.
4. The chunk documents and IDs are saved to Chroma.

The Chroma integration is `langchain_chroma.Chroma`, a subclass of LangChain's `langchain_core.vectorstores.VectorStore`. The local vector store uses the `meridian_docs` collection name and the `.meridian/chroma/` directory. Creating it requires an embedding function, collection name, and persistence location.

### `vector_store.py`

This module creates and configures the local Chroma vector store used by ingestion and retrieval. It wires together the `Chroma` implementation, the embedding function returned by `embeddings.py`, the `meridian_docs` collection, and the `.meridian/chroma/` persistence directory. Ingestion adds the chunk documents and their unique IDs to this store; retrieval queries the same store to find relevant document chunks.

### `document_store`

This stores the original uploaded PDF files. The supplied notes identify `meridian_docs/uploads/` as the local upload folder, while the original setup describes `.meridian/uploads/`; verify the configured data path in the implementation if you need the precise on-disk location. These original files are distinct from the chunk documents and embeddings in Chroma. Uploading first saves each file to document storage and then runs ingestion to split and index its text.

### `embeddings.py`

This module creates and returns a `GoogleGenerativeAIEmbeddings` instance from `langchain_google_genai`. Its configuration includes:

- Model: `gemini-embedding-001`
- Google API key, supplied through `GOOGLE_API_KEY`
- Output dimensionality: `768`

The embedding function converts document chunks and search queries into vectors for Chroma storage and retrieval. The API key is required for document embeddings and question answering.

### `llm.py`

This module supplies the chat model used when answering questions from ingested documents. It creates a `ChatGoogleGenerativeAI` instance from `langchain_google_genai`, configured with the model name `gemini-3.8-flash`, the Google API key, and a temperature setting. The model receives a prompt containing retrieved document context and the user's question.

The module also provides `extract_text(content) -> str`. It accepts content that may be plain text or a list of content blocks. For a list, it joins the text from blocks whose type is `text` into one string.

### `retrieval.py`

This is the most involved part of the question-answering flow. It builds the RAG chain in `build_rag_chain` and invokes the chain with the user's question to get an answer.

`build_rag_chain` receives a retriever type. The supported implementations are `similarity`, `multiquery`, `contextual`, `mmr`, and `hyde`. The selected retriever is wrapped with `RunnableLambda` (`langchain_core.runnables.RunnableLambda`), which calls the corresponding retriever implementation with the original question. The retriever returns a list of `Document` objects.

The chain formats the retrieved documents as context: `format_docs` joins each document's metadata source and `page_content`. The original question is passed through as `input`, so the prompt receives two keys:

- `context`: formatted retrieved-document information
- `input`: the original question

A `ChatPromptTemplate` from `langchain_core.prompts` is configured with a system message and a human message. The system prompt tells the model to answer using the provided context; the human message contains `{input}`. The chain then calls the `ChatGoogleGenerativeAI` model from `get_llm()` and uses `StrOutputParser` (`langchain_core.output_parsers.StrOutputParser`) to return the model response as a string.

Conceptually, the LCEL flow is:

```text
{
  "context": build_retriever(retriever_type) | format_docs,
  "input": RunnablePassthrough()
}
| ANSWER_PROMPT
| get_llm()
| StrOutputParser()
```

The endpoint invokes this question-answering flow through `retrieval.py`. Answers are based on retrieved document text, so the uploaded PDF needs extractable text and relevant indexed chunks for a useful response.

### API schemas and endpoints

The upload endpoint receives `files: list[UploadFile]` from FastAPI. It saves each original file to document storage, runs ingestion to split and index its contents, and records each upload in the in-memory `upload_history` dictionary. A separate history endpoint returns those records. The ask endpoint accepts `QueryRequest`, invokes the retrieval chain with the question, and returns a `QueryResponse` containing the answer.

## Local data and configuration

- `GOOGLE_API_KEY` is needed for embeddings and question answering.
- `APP_MODE=local` uses Chroma on disk; Google Cloud services are not used.
- Local uploaded PDFs and the Chroma index persist under the configured local data directory, `.meridian/` by default.
- `LOCAL_DATA_DIR` changes the local data root.
- Upload history is held in memory and resets when the backend process restarts.
- `.venv/` is local and should not be committed.

## Troubleshooting

- **Missing API key:** Add `GOOGLE_API_KEY` to `.env`, then restart the backend.
- **Import error for `api`:** Run the command from the project root and include `--app-dir backend`.
- **No text indexed:** Try a text-based PDF rather than a scanned image PDF.
- **Port 8080 is already in use:** Stop the other process or use a different port, such as `--port 8081`.
- **No useful answer:** Confirm the upload response reports indexed chunks, then ask a question the document text can answer.

# Phase 2 — Agentic procurement audit

Phase 2 runs locally as part of the Meridian AI backend and adds a procurement audit workflow at `POST /api/agent/audit`. It accepts procurement information and runs specialist agents to assess risk, tax and treasury, and financial controls, then synthesizes their findings into a CFO audit memo. The local service uses the configured Gemini model and calls the Frankfurter API for FX-rate validation when available. The endpoint uses the custom Pydantic schemas `AuditRequest` and `AuditResponse`: the request contains `request_text`; the response contains `risk_result`, `tax_result`, `control_result`, and `cfo_memo`.

The Phase 2 notes describe the following outcomes: the Risk Agent returns sanctions and credit findings, payment-term recommendations, supply-chain flags, and a vendor verdict; the Tax Agent reports tax and landed-cost findings, FX validation, and a treasury verdict; the Control Agent returns expense classification, accounting/control findings, flags, and a control verdict. The synthesis step combines all three specialist reports into an executive memo with a final decision and next steps.

## Phase 2 architecture and file-by-file notes

### `POST /api/agent/audit` endpoint and schemas

The endpoint initializes a `ProcurementSupervisor`, passing procurement text to its `run_audit` method. `AuditRequest.request_text` is the input. The response is represented by `AuditResponse` with four fields: `risk_result`, `tax_result`, `control_result`, and `cfo_memo`.

Example request using the local server:

```bash
curl -X POST http://127.0.0.1:8080/api/agent/audit \
  -H "Content-Type: application/json" \
  -d '{"request_text":"Purchase Request — Aldermoor Industries Global Procurement:\n- Vendor: Takumi Controls Europe B.V. (Netherlands)\n- Item: Industrial PLC Controllers + HMI Panels (Qty: 200 units) for the Aldermoor filling line production\n- Total Cost: 80,000 EUR\n- Origin: JP (Japan — manufactured)\n- Destination: DE (Aldermoor Industries, Hamburg, Germany)\n- FX Rate quoted: 1 EUR = 163.5 JPY\n- Cost Centre: Production Hamburg (Plant 1)\n- Requested by: Global Procurement — Electronics & Automation Category"}'
```

### `agents.py`

`ProcurementSupervisor` manages the Phase 2 agent workflow. It uses the shared Google chat model (obtained through an LRU-cached model instance) and three specialist agents:

- **Risk Agent:** created with LangChain's `create_agent`, `RISK_AGENT_PROMPT`, and the `check_sanctions_list` and `get_vendor_credit_score` tools.
- **Tax Agent:** created with `create_agent`, `TAX_AGENT_PROMPT`, and the `calculate_cross_border_tax` and `validate_fx_hedge` tools.
- **Control Agent:** created with `create_agent`, `CONTROL_AGENT_PROMPT`, and the `categorize_expense` tool.

`run_audit` runs the three agents one after another using the procurement text. It then runs a synthesis action: the shared model receives the three agent results through `SYNTHESIS_PROMPT_TEMPLATE` and generates `cfo_memo`. The synthesis agent does not call tools directly.

### `middleware.py`

The specialist agents use LangChain agent middleware for input handling, call limits, retries, and tool-call timing:

- `PIIMiddleware("email", strategy="redact", apply_to_input=True)` redacts email addresses in agent input.
- `PIIMiddleware("credit_card", strategy="mask", apply_to_input=True)` masks credit card numbers in agent input.
- `ModelCallLimitMiddleware` uses `settings.agent_max_model_calls` and ends the phase when its limit is reached.
- `ToolCallLimitMiddleware` uses `settings.agent_max_tool_calls` and continues when its limit is reached.
- `ModelRetryMiddleware` and `ToolRetryMiddleware` retry transient failures, using `settings.agent_max_retries` and exponential backoff. The model retry starts at 1.0 seconds; tool retry starts at 0.5 seconds.
- The custom `log_tool_calls` middleware, implemented with `@wrap_tool_call`, records the time taken to run tools.

The model-call and tool-call limits can be overridden through the settings configured from `.env`.

### `tools.py`

The agents call focused tools. Each tool has its own prompt or calculation logic; these tool prompts are separate from the specialist agent prompts in `backend/agent/prompt.py`.

**Risk Agent tools**

- `check_sanctions_list(vendor_name: str) -> str` uses a model call with instructions to assess whether the vendor appears on a sanctions list. It returns `RED ALERT` or `CLEARED`; model-call errors are caught and returned as `LLM_ERROR`.
- `get_vendor_credit_score(vendor_name: str) -> str` uses a model call to assess vendor creditworthiness. Its instructions request a score, risk level, and reasoning.

**Tax Agent tools**

- `calculate_cross_border_tax(amount: float, origin: str, destination: str) -> Dict` estimates tax information using the model's available knowledge. Its result includes tax, VAT/GST, import-duty rates and amounts, total cost, trade-agreement notes, and the origin/destination route.
- `validate_fx_hedge(currency_pair: str, rate_used: float) -> str` obtains a market rate from `api.frankfurter.dev`, with a fallback to model knowledge if the API call fails. It computes `abs(rate_used - market_rate) / market_rate`. A variance above 5% triggers an audit-required FX alert. The supplied notes show the same alert text in both the above-5% and at-or-below-5% return branches, so confirm the implementation if the below-threshold message matters.

**Control Agent tool**

- `categorize_expense(amount: float, item_description: str) -> str` classifies a purchase as CapEx when it provides future economic benefit and has a useful life over one year; otherwise it classifies it as OpEx. It is instructed to flag CapEx above `$500,000` for CFO sign-off, OpEx above `$100,000` for possible misclassification, and suggest a depreciation period for CapEx. Its result includes classification, reasoning, depreciation, and flags.
- If the model call fails, the described fallback labels the expense CapEx (three-year depreciation) when the amount is over `$50,000` or the description contains `server`, `machine`, `vehicle`, `building`, `equipment`, or `hardware`. Otherwise it returns OpEx with an immediate-deduction fallback label. Both fallback messages identify that the LLM was unavailable and a heuristic was used.

### `backend/agent/prompt.py`

This module defines prompts for the three specialist agents and the synthesis step:

- `RISK_AGENT_PROMPT` directs the Risk Agent to use sanctions screening and credit assessment, recommend payment terms, identify supply-chain risks, and decide whether to approve, conditionally approve, or reject the vendor. The expected report includes sanctions status, credit score, payment terms, risk flags, and verdict.
- `TAX_AGENT_PROMPT` directs the Tax Agent to calculate taxes, VAT, and customs duties for international purchases and check exchange rates against company policy. The expected report includes tax liability, effective tax rate, landed cost, FX status, and a treasury decision: approved, hold for treasury audit, or escalate to Group Treasury.
- `CONTROL_AGENT_PROMPT` directs the Control Agent to classify expenses as CapEx or OpEx under IFRS, suggest a GL account range and depreciation schedule, and flag approval thresholds or potentially misclassified maintenance. The expected report includes classification, IFRS reference, GL range, depreciation, approval threshold, anomaly flags, and control verdict.
- `SYNTHESIS_PROMPT_TEMPLATE` combines the three reports into a CFO audit memo. Expected content includes an executive summary, key findings, a final decision (`Approved to Pay`, `Conditional Hold`, or `Rejected`), reasons, and actionable next steps with responsible teams and deadlines.

## Phase 2 response and decision flow

```text
AuditRequest.request_text
        |
        v
ProcurementSupervisor.run_audit
        |
        +--> Risk Agent   --> risk_result
        +--> Tax Agent    --> tax_result
        +--> Control Agent --> control_result
                              |
                              v
                    synthesis prompt + shared LLM
                              |
                              v
                           cfo_memo
```

The three specialist agents run sequentially, as described in the supplied Phase 2 notes. Their results feed the synthesis step; the synthesis step does not use tools directly.

# Phase 3 — Unit testing

Phase 3 adds unit-test coverage for the main backend components:

- `backend/agent/` — agent setup, orchestration, middleware, prompts, and tools.
- `backend/rag/` — PDF ingestion, document and vector storage, embeddings, language-model helpers, and retrieval.
- `backend/api/endpoints.py` — HTTP endpoint behavior, including the Phase 1 document routes and Phase 2 procurement audit route.

These tests are intended to check each component's behavior independently.

# Phase 4 — Logging and monitoring

Phase 4 introduces centralized logging for the Meridian AI backend using Python's `logging` module and `structlog`. It makes application behavior, processing events, and errors easier to trace during development and troubleshooting.

## Features

- **Shared logger:** `GLOBAL_LOGGER` provides a reusable logger that backend modules can import. It is initialized when the `logger` package is first imported in a Python process; later imports reuse the cached module.
- **Structured JSON:** `structlog` adds a UTC timestamp, log level, uppercase `severity`, event name, contextual fields, and formatted exception details before rendering each record as JSON.
- **Console and file output:** Python logging handlers write JSON log entries to the console and to a timestamped `.log` file under a `logs/` directory.
- **Exception details:** Exception tracebacks are included when exception information is supplied, such as through `log.exception(...)`.
- **Severity filtering:** The configuration accepts `INFO`, `WARNING`, `ERROR`, and `CRITICAL` records. `DEBUG` records are filtered out.

## Logging architecture

1. `CustomLogger` initializes the logging environment, creates the log file path, and configures handlers.
2. `GLOBAL_LOGGER`, exposed from `backend/logger/__init__.py` as the `logger` package, provides the shared logger to backend modules.
3. `structlog` processors add a UTC timestamp, level, uppercase severity, and formatted exception details to each event, then render it as JSON.
4. Python logging handlers send the rendered message to both console and the timestamped log file.

## Usage

Backend modules can import and use the shared logger:

```python
from logger import GLOBAL_LOGGER as log

log.info("document_upload_started", filename="policy.pdf")
log.warning("no_relevant_chunks_found", query="tax policy")
log.error("document_processing_failed", filename="policy.pdf")
```

For exception handling, the logger can capture exception details and traceback:

```python
try:
    # Document processing logic
    pass
except Exception:
    log.exception("document_processing_failed")
    raise
```

Structured fields such as `filename` and `query` provide context for searching and investigating log entries.

## Log output

Each entry is rendered as a JSON object. This example is illustrative:

```json
{
  "timestamp": "2026-10-25T02:00:00Z",
  "level": "info",
  "severity": "INFO",
  "event": "document_upload_started",
  "filename": "policy.pdf"
}
```

## Important notes

- Log files are created in `logs/` relative to the application's current working directory.
- Do not write API keys, credentials, or sensitive document contents to logs.

## Phase 4 outcome

Phase 4 provides a reusable structured logging layer for consistent backend event and error output, helping developers trace and investigate application behavior.

# Phase 5 — Custom exceptions

Phase 5 adds custom exceptions so expected failures return clear HTTP responses instead of generic 500 errors. All exception classes live in `backend/exceptions/__init__.py`.

## Exception classes

- **`MeridianError`** — Base class for errors the application raises intentionally.
- **`ConfigurationError`** — Indicates a required setting is missing, such as `GOOGLE_API_KEY`. The API returns **503 Service Unavailable** with a message identifying what needs to be set.
- **`IngestionError`** — Indicates a document could not be read, chunked, or indexed. The API returns **422 Unprocessable Entity** with the reason.

## Where exceptions are raised and handled

- `backend/rag/llm.py` and `backend/rag/embeddings.py` raise `ConfigurationError` when the API key is empty.
- `backend/rag/data_ingestion.py` raises `IngestionError` when a PDF cannot be read.
- `backend/api/main.py` registers a handler for each exception class. Each handler logs the failure and returns the corresponding status code and message.
- `backend/api/endpoints.py` re-raises `MeridianError` so the registered handlers can process it. Other exceptions continue to produce a 500 response.

## Phase 5 outcome

A missing API key or unreadable PDF produces a specific, readable response, and the failure is recorded in the log.

# Phase 6 — API docs, status, ingestion and lifespan

## API docs

With the server running, FastAPI serves these pages automatically:

- **Swagger UI:** http://localhost:8080/docs, an interactive page where you can try each endpoint.
- **ReDoc:** http://localhost:8080/redoc, a read-only view of the same API.
- **OpenAPI schema:** http://localhost:8080/openapi.json, the raw schema the other two pages are built from.

## Status endpoint

`GET /api/status` returns the running configuration: the mode, backend status and uptime, the Python version and platform, and the storage, vector search and model settings. It makes no calls to Google.

## Ingest stored documents

`POST /api/rag/ingest` indexes every PDF already in the document store. It does not take a file; it reads what was saved earlier by the upload route.

- **Local mode:** the PDFs are read from `.meridian/uploads/`.
- **Cloud mode:** the PDFs are read from the Cloud Storage bucket. This is not implemented yet.

Each PDF is chunked and embedded, and the chunks are written to the vector store. Chunk IDs are stable, so running the endpoint again overwrites the same chunks instead of duplicating them.

Example request and response:

```bash
curl -X POST http://localhost:8080/api/rag/ingest
```

```json
{
  "status": "Ingestion complete (local mode)",
  "files": 1,
  "pages": 1,
  "chunks": 1
}
```

If the store has no PDFs, the response is zeros for `files`, `pages` and `chunks`. If indexing fails, the endpoint returns HTTP 500 with the error message in `detail`.

The "Index Stored Documents" button on the Index Documents tab calls this endpoint. `POST /api/rag/ingest-gcs` is an older alias that does the same thing.

## Lifespan

On startup, the app logs the mode and the LLM model name. The shutdown step is a placeholder for flushing logs to Cloud Storage in cloud mode, which is not implemented yet.

# Phase 7 — React frontend

Phase 7 adds a single-page web interface in `frontend/` for the backend. It has four tabs: Index Documents, RAG Q&A, Procurement Audit and System Status.

## Tech stack

- **React 18 and TypeScript**, built and served by **Vite**. The dev server runs on port 3000.
- **Tailwind CSS** for styling, with **shadcn/ui** components built on Radix UI primitives in `src/components/ui/`.
- **lucide-react** for icons, **React Router** for routing, **TanStack Query** for data fetching, **Recharts** for charts, and **Sonner** for toast notifications.
- **Vitest** (with jsdom) for unit tests and **Playwright** for browser tests. Both are configured, but only a placeholder test exists so far.

## Key files

| File | Purpose |
|---|---|
| `frontend/package.json` | Dependencies and scripts: `dev`, `build`, `test`, `lint`. |
| `frontend/vite.config.ts` | Dev server settings and the `@/` alias for `src/`. |
| `frontend/src/main.tsx` | Mounts the app and loads the global CSS. |
| `frontend/src/App.tsx` | Providers and routes: `/` and a catch-all Not Found page. |
| `frontend/src/pages/Index.tsx` | Main page with the sidebar of four tabs. |
| `frontend/src/components/DocumentUploadTab.tsx` | Index Documents tab (default): uploads PDFs and indexes stored documents. |
| `frontend/src/components/RagQATab.tsx` | RAG Q&A tab: asks questions about indexed documents. |
| `frontend/src/components/AuditTab.tsx` | Procurement Audit tab: submits a purchase request to the agent audit. |
| `frontend/src/components/SystemStatusTab.tsx` | System Status tab: shows the `/api/status` output. |
| `frontend/src/lib/api.ts` | All backend calls. The base URL is `http://localhost:8080` in dev, or `VITE_API_URL` if it is set. |
| `frontend/src/index.css` | Colour and font tokens for the theme. |

## Running the frontend

With the backend running on port 8080, run the following from the `frontend/` folder:

```bash
npm install
```

```bash
npm run dev
```

Then open http://localhost:3000.

## Notes

- The "Index Stored Documents" button calls `POST /api/rag/ingest` through `triggerStoreIngestion` in `src/lib/api.ts`. The backend must be restarted after the ingestion fixes before this button works.

# Phase 8 — Cloud mode

Phase 8 adds a `cloud` value for `APP_MODE`. In cloud mode the same backend stores PDFs in Cloud Storage, indexes them in Vertex AI Vector Search and embeds them with Vertex AI. Local mode is unchanged. The chat model is Gemini through the Gemini API in both modes.

Each module that touches storage checks `settings.is_cloud`, so switching modes is a one-line change in `.env`.

## What changes in cloud mode

| Concern | Local mode (`APP_MODE=local`) | Cloud mode (`APP_MODE=cloud`) |
|---|---|---|
| Original PDFs | `.meridian/uploads/` (`rag/document_store.py`) | Cloud Storage bucket `GCS_BUCKET_NAME`, under `GCS_PREFIX` |
| Vectors | Chroma on disk (`rag/vector_store.py`) | Vertex AI Vector Search, using the index and endpoint IDs |
| Embeddings | `gemini-embedding-001` through the Gemini API (`rag/embeddings.py`) | `text-embedding-005` through Vertex AI, 768 dimensions |
| Chat model | Gemini API | Gemini API (same as local) |
| Log file | `logs/` on disk | Also uploaded to `gs://<bucket>/logs/<timestamp>.log` on shutdown (`logger/custom_logger.py`) |
| `/api/status` | Shows Chroma and the local folder | Shows the GCP project, region, bucket, prefix and Vector Search IDs |

## Cloud settings

These are read by `config/settings.py` from `.env` (the names match `.env.example`):

| Variable | Used for |
|---|---|
| `APP_MODE` | `local` (default) or `cloud` |
| `GCP_PROJECT_ID` | Project for Vertex AI and Cloud Storage |
| `GCP_REGION` | Region for Vertex AI (default `us-central1`) |
| `GCS_BUCKET_NAME` | Bucket that holds the original PDFs and the logs |
| `GCS_PREFIX` | Folder inside the bucket for PDFs (default empty) |
| `VECTOR_SEARCH_INDEX_ID` | Vertex AI Vector Search index |
| `VECTOR_SEARCH_INDEX_ENDPOINT_ID` | Vertex AI Vector Search endpoint |
| `VERTEX_EMBEDDING_MODEL_NAME` | Cloud embedding model (default `text-embedding-005`) |
| `GCP_SERVICE_ACCOUNT_PATH` | Service-account key for running cloud mode from a laptop |

If a required value is empty, the store raises a `ConfigurationError`, and the API answers with HTTP 503 and the names of the missing settings (see Phase 5).

## Credentials

- **On a laptop:** set `GCP_SERVICE_ACCOUNT_PATH`. When cloud mode starts, `config/settings.py` sets `GOOGLE_APPLICATION_CREDENTIALS` to that key, if the file exists.
- **On Cloud Run:** nothing is set in code. The service's own identity is used.

## Ingesting stored documents in cloud mode

`POST /api/rag/ingest` (Phase 6) calls `document_store.pdfs()`. In cloud mode this lists every PDF under `GCS_PREFIX`, downloads each one to a temporary folder, indexes it, and deletes the folder when the run finishes.

## Serving the frontend

If `frontend/dist` exists, `api/main.py` serves the built React app from the same server, with `/assets` as static files and a catch-all route for the single-page app. The Docker and Cloud Run setup uses this. Without the folder, the API runs alone and logs a warning.

# Phase 9 — Test suites (fake and live)

The tests live in `backend/tests/` and come in two suites, run separately:

| Suite | Folder | Needs | What it checks |
|---|---|---|---|
| Fake | `backend/tests/fake/` | Nothing (no key, no internet) | Settings, the API routes, chunking, middleware and the agent wiring, using fake models |
| Live | `backend/tests/live/` | A real `GOOGLE_API_KEY` in `.env`, and internet for the FX rate API | The same areas, calling the real Gemini model, Gemini embeddings and the Frankfurter API |

Both suites share `backend/tests/conftest.py`, which only puts `backend/` on the import path. Each suite sets its own environment before the app's settings load.

## How the fake suite works

`backend/tests/fake/conftest.py` sets the environment before any app code is imported:

- `APP_MODE=local`, and a fake `GOOGLE_API_KEY=test-key`.
- `LOCAL_DATA_DIR` points to a new temporary folder, so the real `.meridian/` store is never touched.
- The GCS bucket and Vector Search IDs are empty, so nothing can reach Google Cloud.

Tests replace the model calls with stubs using `monkeypatch`. For example, `/api/rag/ask` and the audit route are replaced with fake functions, and the local vector store uses a fake embedding model. Cloud mode is covered by one test that is currently skipped.

The fake suite has 16 tests: 15 pass and 1 is skipped. Its temporary data folder is not deleted automatically.

## How the live suite works

`backend/tests/live/conftest.py` does the following:

- Sets `LOCAL_DATA_DIR` to a temporary folder before the app's imports, so tests write to a throwaway store.
- Indexes the four PDFs in `sample_docs/` once per run (a session fixture), so the vector store is never empty on a fresh machine.
- Deletes the temporary folder when the run finishes (an autouse session fixture).

The live suite has 19 tests. They call the real Gemini model, so they cost API quota and can take a minute.

## How to run the tests

Run these from the project root, `meridian-ai/`, with the project's `.venv` set up. `requirements-dev.txt` lists pytest.

Fake suite (offline):

```bash
.venv/bin/python -m pytest backend/tests/fake -q
```

Live suite (needs `GOOGLE_API_KEY` in `.env`):

```bash
.venv/bin/python -m pytest backend/tests/live -q
```

Both suites:

```bash
.venv/bin/python -m pytest backend/tests -q
```

One file, for example the tools tests:

```bash
.venv/bin/python -m pytest backend/tests/live/agent/test_tools.py -q
```

Run the offline suite first. It needs no key, so it shows whether the code loads before you spend live quota.

# Phase 10 — Docker

Phase 10 packages the backend and the built React frontend into one Docker image. A single container serves the API and the web app on port 8080. This is the same image that Cloud Run runs.

## Docker files

| File | Purpose |
|---|---|
| `Dockerfile` | Two stages. Stage 1 (`node:20-alpine`) installs the frontend packages and runs `npm run build`. Stage 2 (`python:3.12-slim`) installs `requirements.txt`, copies `backend/` and the built `frontend/dist/`, and starts uvicorn on `${PORT:-8080}`. |
| `.dockerignore` | Keeps files out of the build. It excludes git data, `logs/`, `.meridian/`, `frontend/node_modules/`, `frontend/dist/`, `credentials/`, `.env.*`, `__pycache__/` and `README.md`. |

## Build and run

You need Docker running, and a `.env` file with `GOOGLE_API_KEY` (copy `.env.example` and add the key, with no quote marks). Run these from the project root.

Create the env file:

```bash
cp .env.example .env
```

Build the image:

```bash
docker build -t meridian-ai .
```

Check that the image exists:

```bash
docker images meridian-ai
```

Start the container. You do not need `--env-file`, because `.env` is copied into the image (see Things to know):

```bash
docker run -d --name meridian -p 8080:8080 meridian-ai
```

Check that it is running and healthy:

```bash
docker ps
```

```bash
docker logs meridian
```

```bash
curl http://localhost:8080/api/health
```

Then open http://localhost:8080/ for the web app. The built frontend calls the API on the same origin, so no separate frontend server is needed.

## Inspect the container

List the app folder inside the container:

```bash
docker exec meridian ls -A /app
```

List the environment variable names (values are not printed):

```bash
docker exec meridian sh -c 'env | cut -d= -f1 | sort'
```

Show the start command. Uvicorn should be PID 1:

```bash
docker exec meridian sh -c 'cat /proc/1/cmdline | tr "\0" " "'
```

## Stop and remove

```bash
docker stop meridian
```

```bash
docker rm meridian
```

## Things to know

- **`.env` is included in the image.** The Dockerfile runs `COPY .env ./`, and the `# .env` line in `.dockerignore` is commented out, so `.env` is not excluded. The app reads `/app/.env`, so a container started without `--env-file` still gets `GOOGLE_API_KEY`. Anyone who has the image can read the key.
- **To use different settings,** pass `--env-file` (or `-e`). Values from the environment override the `.env` copied into the image.
- **Local data is lost with the container.** Uploads and the Chroma index are written under `/app/.meridian/` inside the container. Removing the container removes them.
- **Cloud mode in a container** needs the same `APP_MODE=cloud` and GCP variables as in Phase 8. Pass them with `--env-file` (they override the `.env` copied into the image). The service-account key is not copied into the image: the `COPY credentials/` line is commented out in the Dockerfile.

# Phase 11 — Deploy to Google Cloud

Phase 11 runs the Phase 10 image on Google Cloud. A GitHub Actions workflow creates the cloud resources, builds the image and deploys the app to Cloud Run. The step-by-step guide for a new project is in [DEPLOY.md](DEPLOY.md). This section describes the architecture and what the workflow does.

## Architecture

| Component | Google service | Role |
|---|---|---|
| Web server | Cloud Run (`meridian-ai-cloud-run`) | Runs the FastAPI backend and the built React frontend. Public over HTTPS. Capped at 3 instances. |
| Gemini API key | Secret Manager (`GOOGLE_API_KEY`) | Holds the Gemini key. Cloud Run reads it as the `GOOGLE_API_KEY` environment variable. |
| Original files and logs | Cloud Storage (`<project-id>-vector-staging`) | Stores uploaded PDFs under `uploads/`, index input data, and log files under `logs/`. |
| Vector database | Vertex AI Vector Search | Index `meridian-ai-docs-production` (768 dimensions, dot-product distance, stream updates), deployed to endpoint `meridian-ai-docs-endpoint`. |
| Embeddings | Vertex AI (`text-embedding-005`) | Turns text into 768-dimensional vectors. |
| Chat model | Gemini API (`gemini-3.8-flash`) | Writes the answers. The same model as local mode. |
| Logs | Cloud Logging | Collects the JSON log lines that the app writes to stdout. |
| Permissions | IAM | Gives the deployer and the Cloud Run service account only the roles they need. |
| Image | Cloud Build and Artifact Registry | Cloud Build builds the Docker image and stores it in the registry. |
| Deploy pipeline | GitHub Actions (`.github/workflows/deploy.yml`) | Runs on a push to `main`, or by hand from the Actions tab. |

The browser sends HTTPS requests to Cloud Run. Cloud Run calls Vertex AI Vector Search for similarity search and Vertex AI for embeddings, reads the PDFs and writes logs in Cloud Storage, and calls the Gemini API for answers.

Vector Search and Cloud Storage are billed separately. Vector Search charges by the hour while the index is deployed, which is the main cost.

## What the workflow does

The workflow in `.github/workflows/deploy.yml` runs these steps in order:

| Step | What it does |
|---|---|
| Sign in | Logs in to Google Cloud with the `GCP_CREDENTIALS_JSON` secret. |
| Enable APIs | Enables the Google services the app needs, then waits 90 seconds. |
| Storage bucket | Creates `<project-id>-vector-staging` in `us-central1` if it does not exist. Public access is blocked. |
| Embeddings placeholder | Runs `generate_json.py` to make a placeholder vector and uploads it to the bucket. |
| Vector Search | Creates the index and endpoint if they do not exist, deploys the index to the endpoint, and removes the placeholder vector. Deploying the index takes 30–45 minutes. |
| Secret | Creates or updates the `GOOGLE_API_KEY` secret and lets the Cloud Run service account read it. |
| Build | Grants Cloud Build the roles it needs, then runs `gcloud builds submit` to build and push the image. |
| Runtime roles | Gives the Cloud Run service account `roles/aiplatform.user` and `roles/storage.objectAdmin`. |
| Deploy | Deploys the image to Cloud Run with the environment variables below and the secret. |
| Public access | Adds the `allUsers` invoker role, so anyone with the URL can call the service. |

Most steps skip what already exists, so running the workflow again is safe. The secret step adds a new secret version on every run.

## Cloud Run environment

The workflow sets these variables on the service:

| Variable | Value |
|---|---|
| `APP_MODE` | `cloud` |
| `GCP_PROJECT_ID`, `GCP_REGION` | Your project and `us-central1` |
| `GCS_BUCKET_NAME`, `GCS_PREFIX` | `<project-id>-vector-staging` and `uploads/` |
| `VERTEX_LLM_MODEL_NAME` | `gemini-3.8-flash` |
| `VERTEX_EMBEDDING_MODEL_NAME` | `text-embedding-005` |
| `VECTOR_SEARCH_INDEX_ID`, `VECTOR_SEARCH_INDEX_ENDPOINT_ID` | Set from the index and endpoint that the workflow created |

`GOOGLE_API_KEY` comes from Secret Manager, not from a plain environment variable.

## Storage buckets

The deployment uses two Cloud Storage buckets. Both are in the project, and you can see them under Cloud Storage → Buckets in the Console.

### `<project-id>-vector-staging`

Created by the workflow's "Storage bucket" step. It holds four folders:

| Folder | What it contains | Created by |
|---|---|---|
| `uploads/` | A copy of each PDF uploaded through the app. | `POST /api/rag/upload` (`rag/document_store.py`), using the `GCS_PREFIX` value `uploads/`. |
| `index-data/` | `init_embeddings.json`, one placeholder vector (`init_0001`). The index reads this folder once, when it is created. Later uploads do not write here. | The "Ensure Initial Embeddings File Exists" step, which runs `generate_json.py`. |
| `documents/` | The text of indexed chunks, one JSON file per document ID. Vector Search stores only vectors and IDs, so the text goes here. | The Vertex AI vector store library, when chunks are added (`rag/vector_store.py`). |
| `logs/` | Log files, one per server start, named by start time. | `flush_to_gcs` in `logger/custom_logger.py`, at shutdown. |

`documents/` may not match the number of uploaded chunks. The current `rag/data_ingestion.py` reads a private attribute of the local store before it adds chunks, and the Vertex store does not have that attribute. Check the Cloud Run logs before you rely on this folder.

### `<project-id>_cloudbuild`

Created by Google the first time `gcloud builds submit` runs in the project. The workflow's "Build and Push Docker Image" step runs that command, so the deployer service account created it. The repository does not create it.

It holds `source/`, which contains one `.tgz` archive for each build. The archive contains the project files that the build uses, such as `Dockerfile`, `.dockerignore` and `.env.example`. It does not contain `.env`, because `.gitignore` excludes it. The archives remain in the bucket after the build, so you can delete old ones if you no longer need them.

## Check the deployment

- The workflow log prints the service URL under "Deploy to Cloud Run".
- Open `<service-url>/api/health` to check that the server is up, and `<service-url>/api/status` to see the cloud settings (Phase 6).
- Open the Cloud Run **Logs** page to see the application logs.

## Security notes

- The service is public and has no login. Anyone who finds the URL can use your Gemini quota and upload files. Upload only sample or non-private documents.
- The image contains `.env`, because the Dockerfile copies it (Phase 10). Remove that line before you rely on Secret Manager alone.
- The deployer service account has broad roles (`roles/editor` and `roles/resourcemanager.projectIamAdmin`). DEPLOY.md explains why, and that a real company would grant less.

## Stop and clean up

To stop the charges, delete the Vector Search endpoint and index, delete the Cloud Run service, or delete the whole project. DEPLOY.md lists the commands. Deleting the project removes all of its resources.

If you keep the project, delete these items as well. Deleting the Vector Search index, endpoint and Cloud Run service does not remove them:

- The Cloud Storage buckets `<project-id>-vector-staging` and `<project-id>_cloudbuild`. Delete them under Cloud Storage → Buckets, or with `gcloud storage rm -r gs://<bucket-name>`.
- The container images in Artifact Registry (the `gcr.io` repository).
- The `GOOGLE_API_KEY` secret in Secret Manager.
- The `github-deployer` service account and its key (see DEPLOY.md step 6).
- The IAM role bindings given to the default compute service account.

To check for anything still open, run the read-only commands at the end of `command.txt`. Those commands list the Cloud Run services, Vector Search indexes and endpoints, buckets, image repositories, secrets and service accounts.

## Project layout

```text
.
├── backend/
│   ├── agent/
│   │   ├── agents.py          ProcurementSupervisor and agent orchestration
│   │   ├── middleware.py      Agent middleware
│   │   ├── prompt.py          Agent and synthesis prompts
│   │   └── tools.py           Risk, tax/FX, and control tools
│   ├── api/
│   │   ├── endpoints.py       HTTP endpoints
│   │   ├── main.py            FastAPI application
│   │   └── schemas.py         API request/response schemas
│   ├── config/
│   │   └── settings.py        Environment-based settings
│   ├── exceptions/            Exception definitions
│   ├── logger/                Logging setup
│   ├── rag/
│   │   ├── data_ingestion.py  PDF loading, splitting, and indexing
│   │   ├── document_store.py  Original PDF storage
│   │   ├── embeddings.py      Gemini embedding configuration
│   │   ├── llm.py             Gemini chat model and text utility
│   │   ├── retrieval.py       RAG retrieval and answer chain
│   │   └── vector_store.py    Local Chroma configuration
│   └── tests/
│       ├── conftest.py        Shared test setup (adds backend/ to the import path)
│       ├── fake/              Offline suite (Phase 9)
│       └── live/              Live suite against the real Gemini API (Phase 9)
│           ├── agent/
│           ├── api/
│           └── rag/
├── frontend/                  React web interface (Phase 7)
│   ├── src/
│   │   ├── components/        The four tabs and shadcn/ui components (ui/)
│   │   ├── lib/api.ts         Backend API client
│   │   ├── pages/             Main page and Not Found page
│   │   └── index.css          Theme colours and fonts
│   ├── package.json           Dependencies and scripts
│   └── vite.config.ts         Vite dev server settings
├── Dockerfile                 Two-stage image: builds the frontend, then runs the backend (Phase 10)
├── .dockerignore              Files left out of the Docker build (Phase 10)
├── .github/workflows/deploy.yml  GitHub Actions workflow that deploys to Google Cloud (Phase 11)
├── DEPLOY.md                  Step-by-step guide for deploying to Google Cloud (Phase 11)
├── generate_json.py           Makes the placeholder embedding file used by the deploy workflow (Phase 11)
├── sample_docs/               Example PDFs for local use
├── .meridian/
│   ├── chroma/                 Local Chroma database (generated)
│   └── uploads/                Uploaded original PDFs (generated)
├── logs/                       Timestamped application logs (generated)
├── lib_check.py                Local library check utility
├── main.py                     Root-level entry point
├── pyproject.toml              Project metadata and dependencies
├── requirements.txt            Runtime dependencies
├── requirements-dev.txt        Development dependencies
├── uv.lock                     Locked dependency versions
├── .env.example                Local environment-variable template
└── README.md
```

`.meridian/` contains local generated data and should remain out of version control. The `.env` file contains local configuration and secrets; do not commit it. The company and example data in the sample documents are fictional.
