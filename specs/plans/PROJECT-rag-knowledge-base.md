# Project Plan: RAG Knowledge Base

> **Date:** 2026-04-14
> **Type:** greenfield
> **Estimated features:** 18
> **Estimated phases:** 10

## Project Summary

A production-grade RAG web application where users upload documents (starting with PDF and text, expanding to video, YouTube, blog posts, Git repos, Google Drive, and images), which are processed through an advanced RAG pipeline — parsed, chunked, embedded (dense + sparse), and stored in a vector database. Users interact with their documents through a chat interface powered by an advanced inference pipeline featuring query expansion, self-query metadata extraction, hybrid search, and cross-encoder reranking. The system is architected as a future SaaS product modeled after NotebookLM, with a .NET Core API gateway handling business logic and authentication, a FastAPI ML service orchestrating RAG pipelines via LangGraph, and a React frontend. All services are containerized and Kubernetes-ready from day one.

## System Boundaries

### In Scope
- Document ingestion pipeline (upload, parse, chunk, embed, store) for PDF and text initially
- Advanced RAG inference pipeline (query expansion, self-query, hybrid search, reranking, LLM generation)
- Collection-based document organization with scoped search
- Persistent chat conversations with streaming responses
- Real-time document processing status updates
- JWT authentication and authorization
- Advanced RAG techniques (Corrective RAG, Self-RAG)
- Multi-format ingestion (video, YouTube, blog posts, Git repos, Google Drive, images)
- Translation service for non-English content
- MCP server for external client integration
- Multi-tenancy and SaaS features
- Kubernetes deployment via Docker Desktop

### Out of Scope
- Mobile native applications (reason: web-first, mobile can come via PWA later)
- Fine-tuning embedding models (reason: use pre-trained models first, fine-tune only if retrieval quality demands it)
- Custom LLM training or hosting (reason: use hosted LLM APIs — OpenAI, Anthropic, etc.)
- Payment processing and billing integration (reason: premature until SaaS launch is imminent)
- Real-time collaborative editing of documents (reason: not a document editor, just a knowledge base)

### External Integrations
- **LLM Provider API (OpenAI/Anthropic)** — outbound, for query expansion, self-query extraction, answer generation
- **Embedding Model API or local model** — outbound, for generating dense embeddings during ingestion and inference
- **YouTube (yt-dlp)** — outbound, downloading video/audio for transcription (Phase 7)
- **Google Drive API** — outbound, fetching user-authorized files (Phase 7)
- **Git hosting (GitHub/GitLab)** — outbound, cloning repos for code ingestion (Phase 7)
- **Whisper (local or API)** — for audio/video transcription (Phase 7)

## Architecture Direction

### High-Level Structure

```
┌─────────────────────────────────────────────────────────┐
│                    React Frontend                        │
│         (Collections, Upload, Chat, Status)              │
└──────────────────────┬──────────────────────────────────┘
                       │ HTTPS
                       ▼
┌─────────────────────────────────────────────────────────┐
│              .NET Core Web API (Gateway)                  │
│  Auth (JWT) · Rate Limiting · File Upload · CRUD          │
│  Collections · Documents · Conversations · Messages       │
│  SignalR (real-time processing status)                    │
└──────┬──────────────────────────────────┬───────────────┘
       │ Internal HTTP/gRPC               │
       ▼                                  ▼
┌──────────────────────┐    ┌─────────────────────────────┐
│   FastAPI ML Service  │    │       PostgreSQL             │
│  LangGraph Orchestr.  │    │  Users, Collections, Docs,  │
│  Doc Processing Pipe  │    │  Conversations, Messages,   │
│  Inference Pipeline   │    │  Processing Status          │
│  Query Expansion      │    └─────────────────────────────┘
│  Self-Query Metadata  │
│  Hybrid Search        │
│  Reranking (Cross-Enc)│
│  LLM Generation       │
└──────┬───────┬────────┘
       │       │
       ▼       ▼
┌──────────┐ ┌────────┐
│  Qdrant   │ │ Redis  │
│ Vector DB │ │ Queue  │
│ (Hybrid)  │ │ Cache  │
└──────────┘ └────────┘
```

All services deployed as Kubernetes pods via Docker Desktop's built-in Kubernetes cluster. No Docker Compose.

### Key Technology Choices

| Choice | Decision | Rationale |
|--------|----------|-----------|
| Frontend | React | Rich ecosystem, user's preferred stack |
| API Gateway | .NET Core Web API | Strong auth/middleware, high-concurrency HTTP, type safety for business logic, built-in rate limiting |
| ML Service | FastAPI + LangGraph | Python ML ecosystem is non-negotiable for RAG; LangGraph for stateful pipeline orchestration with conditional edges |
| Vector DB | Qdrant | Native hybrid search (dense + sparse vectors), payload filtering, collection-level isolation, Kubernetes-friendly |
| Relational DB | PostgreSQL | Battle-tested, excellent EF Core support, handles all business entities and chat history |
| Cache / Queue | Redis | Async job queue for document processing, response caching, session store |
| Real-time | SignalR (.NET) | Push document processing status updates to frontend over WebSocket |
| Containerization | Docker + Kubernetes (Docker Desktop) | Each service gets a Dockerfile; Kubernetes manifests (Kustomize) for orchestration from day one |
| Embedding Model | Sentence-Transformers (dense) + SPLADE/BM25 (sparse) | Dense for semantic similarity, sparse for keyword matching — required for hybrid search in Qdrant |
| Reranker | Cross-Encoder (sentence-transformers) | Neural reranking for post-retrieval optimization, loaded as singleton per the handbook pattern |
| PDF Parsing | PyMuPDF (fitz) | Fast, reliable PDF text extraction with layout awareness |

### Patterns & Conventions

- **RAGStep abstract base class** — all pipeline steps (query expansion, self-query, hybrid search, reranking) implement a common `generate()` interface, making them swappable and testable. Follows the handbook's modular worker pattern.
- **Collection-scoped vector storage** — every chunk stored in Qdrant carries `collection_id` and `document_id` in its payload, enabling scoped filtering during search without needing separate Qdrant collections per user collection.
- **Async document processing** — file uploads are accepted by .NET, stored temporarily, and a job is enqueued to Redis. FastAPI workers consume from the queue, process documents through the pipeline, and update status in PostgreSQL. SignalR pushes status changes to the frontend.
- **Cross-encoder singleton** — the reranking model is loaded once per FastAPI process and shared across requests, avoiding repeated model loading overhead.
- **Streaming LLM responses** — LLM generation streams tokens from FastAPI → .NET (via gRPC/SSE) → React frontend, providing real-time typing effect in the chat UI.
- **Kubernetes-native from day one** — no Docker Compose at any stage. Local development uses Docker Desktop's Kubernetes with Kustomize overlays for dev/prod separation.

## Feature Map

### Feature List

| # | Feature | Type | Description | Dependencies |
|---|---------|------|-------------|--------------|
| F1 | Project Scaffolding & Kubernetes Infrastructure | infrastructure | Monorepo structure, Dockerfiles for all services, Kubernetes manifests (Kustomize), PostgreSQL/Qdrant/Redis deployments, service skeletons with health checks | None |
| F2 | Collection Management | core | CRUD for collections in .NET API + PostgreSQL, scoping all downstream operations to a collection | F1 |
| F3 | Document Upload & Storage | core | File upload endpoint in .NET, temporary file storage, document metadata persistence in PostgreSQL, async job enqueue to Redis | F1, F2 |
| F4 | Document Processing Pipeline | core | FastAPI worker: PDF parsing (PyMuPDF), text extraction, chunking (sliding window with overlap), dense + sparse embedding generation, Qdrant upsert with collection/document metadata | F1, F3 |
| F5 | Processing Status Tracking | core | Job status lifecycle (Uploading → Parsing → Chunking → Embedding → Ready/Failed) persisted in PostgreSQL, real-time push to frontend via SignalR | F3, F4 |
| F6 | RAG Inference Engine | core | LangGraph-orchestrated pipeline: query expansion → self-query metadata extraction → parallel hybrid search (dense + sparse) in Qdrant → deduplicate → cross-encoder reranking → prompt assembly → LLM generation with streaming | F1, F4 |
| F7 | Conversation Management | core | CRUD for conversations within a collection, message persistence (user + assistant) in PostgreSQL, chat history loading, document scope selection for queries | F2, F6 |
| F8 | React Frontend | core | Collection management UI, document upload with real-time status indicators, chat interface with streaming responses, conversation history sidebar, document scope selector | F2, F3, F5, F6, F7 |
| F9 | Authentication & Authorization | infrastructure | User registration/login, JWT access + refresh tokens, .NET auth middleware, authorization policies (users access only their own resources), secure all existing endpoints | F1, F2 |
| F10 | Security Hardening | infrastructure | Rate limiting middleware, CORS configuration, input validation/sanitization, OWASP protections (XSS, injection, CSRF), request size limits | F9 |
| F11 | Corrective RAG | core | LangGraph conditional edge: grade retrieved chunks for relevance, if below threshold trigger re-query with reformulated question or fall back to web search | F6 |
| F12 | Self-RAG | core | LangGraph conditional edge: evaluate generated answer for groundedness against source chunks, if hallucination detected regenerate with stricter prompt constraints | F6, F11 |
| F13 | Video & Audio Ingestion | core | Video/audio file upload, transcription via Whisper, feed transcript into existing chunking/embedding pipeline | F4 |
| F14 | YouTube & Web Ingestion | core | YouTube link processing (yt-dlp + Whisper), blog post URL scraping and content extraction, Git repo cloning and code file parsing | F4 |
| F15 | Google Drive Integration | core | OAuth2 flow for Google Drive access, file listing/selection UI, download and feed into existing ingestion pipeline | F4, F9 |
| F16 | Translation Service | core | Language detection on ingested content, translation to English (pre-chunking) for non-English documents and transcripts, configurable target language | F4 |
| F17 | MCP Server | infrastructure | Expose RAG inference pipeline as an MCP-compliant server, tool definitions for collection listing, document search, and chat, authentication via API keys | F6, F9 |
| F18 | Multi-Tenancy & SaaS | infrastructure | Tenant isolation (row-level security in PostgreSQL, payload filtering in Qdrant), team/workspace management, shared collections, role-based access control, usage metering | F9 |

### Feature Dependencies

```
F1 (Infrastructure & Scaffolding)
├── F2 (Collection Management)
│   ├── F7 (Conversation Management) ← also needs F6
│   └── F8 (Frontend) ← also needs F3, F5, F6, F7
├── F3 (Document Upload) ← also needs F2
│   ├── F4 (Processing Pipeline)
│   │   ├── F6 (Inference Engine)
│   │   │   ├── F7 (Conversation Management)
│   │   │   ├── F11 (Corrective RAG)
│   │   │   │   └── F12 (Self-RAG)
│   │   │   └── F17 (MCP Server) ← also needs F9
│   │   ├── F13 (Video/Audio Ingestion)
│   │   ├── F14 (YouTube & Web Ingestion)
│   │   ├── F15 (Google Drive) ← also needs F9
│   │   └── F16 (Translation Service)
│   └── F5 (Status Tracking)
└── F9 (Authentication)
    ├── F10 (Security Hardening)
    ├── F15 (Google Drive)
    ├── F17 (MCP Server)
    └── F18 (Multi-Tenancy)
```

### Cross-Cutting Concerns

- **Error handling & resilience** — affects all features. Strategy: structured error responses from .NET API, retry logic on transient failures (LLM API, Qdrant), dead-letter queue for failed processing jobs.
- **Logging & observability** — affects all features. Strategy: structured logging (Serilog for .NET, structlog for Python), correlation IDs across services, health check endpoints for Kubernetes liveness/readiness probes.
- **Configuration management** — affects all features. Strategy: Kubernetes ConfigMaps and Secrets for environment-specific config, no hardcoded credentials.
- **Database migrations** — affects F2, F3, F7, F9, F18. Strategy: EF Core migrations for PostgreSQL schema changes, applied as Kubernetes init containers or migration jobs.

## Delivery Phases

### Phase 1: Infrastructure & Project Scaffolding
**Goal:** All services running as Kubernetes pods on Docker Desktop, communicating with each other, with health checks passing.
**Features:** F1
**Delivers:**
- Monorepo with service directories (frontend, dotnet-api, fastapi-ml, k8s/)
- Dockerfiles for React, .NET Core, FastAPI
- Kubernetes manifests (Kustomize) for all services + PostgreSQL + Qdrant + Redis
- Service skeletons with health check endpoints returning 200
- React → .NET → FastAPI round-trip request working end-to-end in the cluster
- PostgreSQL schema baseline (empty, ready for migrations)
- Qdrant collection created on startup
**Acceptance Criteria:**
- `kubectl get pods` shows all pods running and healthy
- A request from the React frontend reaches FastAPI through .NET and returns a response
- PostgreSQL, Qdrant, and Redis are accessible from application pods
**Test Strategy:**
- Smoke: health check endpoints respond correctly
- Integration: cross-service HTTP round-trip succeeds
**Risk:** Kubernetes networking on Docker Desktop can be finicky with service discovery — validate early.

### Phase 2: Document Ingestion Pipeline
**Goal:** A user can upload a PDF or paste text, and the system processes it through the full RAG pipeline into Qdrant with real-time status updates.
**Features:** F2, F3, F4, F5
**Depends on:** Phase 1 complete
**Delivers:**
- Collection CRUD API endpoints
- Document upload endpoint accepting PDF files and raw text
- Async processing pipeline: parse → chunk (sliding window with overlap) → dense + sparse embedding → Qdrant upsert
- Processing status lifecycle persisted in PostgreSQL
- SignalR hub pushing status updates to connected clients
- Chunks stored in Qdrant with `collection_id`, `document_id`, and content metadata in payload
**Acceptance Criteria:**
- Uploading a PDF results in correctly chunked and embedded vectors appearing in Qdrant
- Processing status progresses through all stages and reaches "Ready"
- A SignalR client receives real-time status updates during processing
- Uploading to a specific collection tags all chunks with that collection's ID
**Test Strategy:**
- Unit: chunking logic produces expected chunk count and overlap for known inputs
- Unit: embedding generation produces vectors of expected dimensionality
- Integration: end-to-end upload → Qdrant storage, verify chunk count and payload metadata
- Integration: SignalR status updates received in correct order
**Risk:** PDF parsing quality varies widely across document types — test with diverse PDFs early (scanned, multi-column, tables).

### Phase 3: RAG Inference Engine
**Goal:** A query against a collection returns a high-quality, grounded answer using the full advanced RAG pipeline.
**Features:** F6
**Depends on:** Phase 2 complete (needs documents in Qdrant)
**Delivers:**
- LangGraph graph orchestrating the full inference flow
- Query expansion generating N query variations via LLM
- Self-query metadata extraction from user queries
- Parallel hybrid search (dense + sparse) in Qdrant, scoped to collection (optionally to specific documents)
- Result aggregation and deduplication across N×K chunks
- Cross-encoder reranking reducing to final top K chunks
- Prompt assembly with retrieved context and user query
- Streaming LLM response generation
- .NET endpoint proxying the streaming response from FastAPI
**Acceptance Criteria:**
- A question about uploaded content returns an answer grounded in the source documents
- Query expansion produces meaningful variations (not duplicates)
- Hybrid search returns results combining semantic and keyword relevance
- Reranking demonstrably improves result ordering compared to raw search scores
- Response streams token-by-token to the calling client
**Test Strategy:**
- Unit: each RAGStep (expansion, self-query, reranker) tested independently with mock inputs
- Integration: full pipeline end-to-end with known documents, verifying answer references correct source material
- Performance: measure inference latency end-to-end, identify bottlenecks (reranker is typically slowest)
**Risk:** Inference latency — reranking with a cross-encoder on many chunks can be slow. May need to tune the number of chunks passed to the reranker.

### Phase 4: Frontend & End-to-End Integration
**Goal:** A fully functional web application where a user can create collections, upload documents, watch processing status, and chat with their documents.
**Features:** F7, F8
**Depends on:** Phases 2 and 3 complete
**Delivers:**
- Collection management UI (create, rename, delete, list)
- Document upload interface with drag-and-drop, showing real-time processing status per document
- Chat interface with streaming response rendering (markdown support)
- Conversation sidebar (create new, switch between, view history within a collection)
- Document scope selector (chat against entire collection or selected documents)
- Message persistence — conversations survive page reload
**Acceptance Criteria:**
- A user can complete the full flow: create collection → upload PDF → wait for "Ready" → ask a question → receive a streamed answer
- Previous conversations appear when returning to a collection
- Selecting specific documents narrows search results to only those documents
- Processing status updates appear in real-time without polling
**Test Strategy:**
- Component: key UI components render correctly with various states (loading, error, empty, populated)
- E2E: full user journey from collection creation through receiving a chat answer
- UX: streaming response feels responsive, status transitions are visible and timely
**Risk:** SignalR WebSocket connection stability in the Kubernetes environment — may need fallback to Server-Sent Events.

### Phase 5: Authentication & Security
**Goal:** All endpoints are secured with JWT authentication, users can only access their own resources, and common attack vectors are mitigated.
**Features:** F9, F10
**Depends on:** Phase 4 complete (securing an existing working app)
**Delivers:**
- User registration and login endpoints
- JWT access token + refresh token flow
- .NET authorization middleware enforcing ownership (user can only access their own collections, documents, conversations)
- Rate limiting per user/IP
- CORS whitelist configuration
- Input validation and sanitization on all endpoints
- Request size limits on file uploads
- Frontend login/register pages and authenticated routing
**Acceptance Criteria:**
- Unauthenticated requests to protected endpoints return 401
- A user cannot access another user's collections or documents (returns 403)
- Rate limiting kicks in after configured threshold
- Malicious input (XSS payloads, SQL injection attempts) is rejected or sanitized
**Test Strategy:**
- Unit: token generation/validation, authorization policy evaluation
- Integration: authentication flow end-to-end (register → login → access resource → refresh token)
- Security: OWASP-style tests for injection, XSS, CSRF
**Risk:** Retrofitting auth onto existing endpoints — ensure no endpoint is accidentally left unprotected.

### Phase 6: Advanced RAG (Corrective RAG + Self-RAG)
**Goal:** The inference pipeline self-corrects by detecting irrelevant retrievals and hallucinated answers, improving response quality without user intervention.
**Features:** F11, F12
**Depends on:** Phase 3 complete (extends the existing LangGraph pipeline)
**Delivers:**
- Relevance grading node in LangGraph: LLM evaluates whether each retrieved chunk is relevant to the query
- Corrective RAG conditional edge: if retrieved chunks score below relevance threshold, reformulate query and re-retrieve (or fall back to web search)
- Hallucination detection node: LLM evaluates whether the generated answer is grounded in the source chunks
- Self-RAG conditional edge: if answer is not grounded, regenerate with stricter constraints or flag to user
- Configurable thresholds for relevance and groundedness
**Acceptance Criteria:**
- When retrieved chunks are irrelevant (tested with adversarial queries), the system re-retrieves rather than generating a bad answer
- When the LLM hallucinates beyond source material, the system regenerates or indicates uncertainty
- The pipeline gracefully handles cases where no relevant documents exist (returns "I don't have enough information" rather than fabricating)
**Test Strategy:**
- Unit: relevance grading and hallucination detection with known good/bad inputs
- Integration: adversarial queries that should trigger correction paths
- Comparison: measure answer quality with and without corrective/self-RAG on a test set
**Risk:** Added latency from extra LLM calls for grading — may need to make grading optional or use a smaller/faster model for evaluation.

### Phase 7: Multi-Format Ingestion
**Goal:** Users can ingest content from video files, YouTube links, blog post URLs, and Git repositories, all processed through the existing RAG pipeline.
**Features:** F13, F14
**Depends on:** Phase 2 complete (extends the existing ingestion pipeline)
**Delivers:**
- Video/audio file upload with Whisper transcription, feeding transcript into chunking/embedding pipeline
- YouTube URL input: download audio via yt-dlp, transcribe via Whisper, process transcript
- Blog post URL input: scrape and extract main content (readability-style extraction), process as text
- Git repo URL input: clone repo, parse code files (with language-aware chunking), process into pipeline
- Each format produces the same chunk structure in Qdrant, interoperable with existing search
**Acceptance Criteria:**
- A YouTube video's spoken content is searchable via the chat interface
- A blog post's text content is correctly extracted (not navigation/ads) and searchable
- Code from a Git repo is chunked in a way that preserves function/class boundaries where possible
- All new formats show correct processing status progression
**Test Strategy:**
- Unit: each extractor/parser tested with representative inputs
- Integration: end-to-end from URL/file input to searchable chunks in Qdrant
- Edge cases: private YouTube videos (should fail gracefully), repos with binary files (should skip), blog posts behind paywalls (should report failure)
**Risk:** Whisper transcription is compute-heavy — may need GPU support in the Kubernetes cluster or an external Whisper API.

### Phase 8: Translation Service
**Goal:** Non-English documents and transcripts are automatically detected and translated to English before embedding, enabling multilingual knowledge bases with English-language search.
**Features:** F16
**Depends on:** Phase 2 complete (pre-processing step in the ingestion pipeline)
**Delivers:**
- Language detection on ingested content (per document)
- Translation to English as a pre-chunking step for non-English content
- Original language preserved in metadata for reference
- Configurable target language (defaults to English)
- Translation applied to all input formats (text, PDF, transcripts)
**Acceptance Criteria:**
- A French PDF, when uploaded, is searchable in English
- The original language is recorded in document metadata
- Translation quality is sufficient for the RAG pipeline to produce relevant answers
- English documents pass through without unnecessary translation
**Test Strategy:**
- Unit: language detection accuracy across common languages
- Integration: non-English document upload → English chunks in Qdrant → answerable in English
- Quality: spot-check translation output for meaning preservation
**Risk:** Translation quality for technical/domain-specific content — may need to evaluate multiple translation APIs/models.

### Phase 9: MCP Server
**Goal:** The RAG system is accessible as an MCP server, allowing users to query their collections from any MCP-compatible client (Claude Desktop, IDE extensions, etc.).
**Features:** F17
**Depends on:** Phase 3 (inference engine) and Phase 5 (auth) complete
**Delivers:**
- MCP server implementation exposing tools: list collections, search within a collection, chat with a collection
- API key authentication for MCP clients (separate from JWT web auth)
- Tool definitions with proper schemas and descriptions
- Deployed as a Kubernetes service alongside existing services
**Acceptance Criteria:**
- An MCP client (e.g., Claude Desktop) can connect, authenticate, and query a user's collection
- Search results and chat answers match the quality of the web interface
- Multiple concurrent MCP client connections are handled correctly
**Test Strategy:**
- Integration: connect with a reference MCP client, execute all tool operations
- Parity: same query returns equivalent results via MCP and web UI
**Risk:** MCP protocol is evolving — pin to a specific protocol version and plan for updates.

### Phase 10: Multi-Tenancy & SaaS
**Goal:** The system supports multiple isolated tenants with team workspaces, shared collections, and role-based access control — ready for SaaS operation.
**Features:** F15, F18
**Depends on:** Phase 5 complete (auth infrastructure required)
**Delivers:**
- Tenant model: each tenant is an organization with one or more users
- Row-level security in PostgreSQL scoped to tenant
- Qdrant payload filtering by tenant ID (all queries automatically scoped)
- Team/workspace management (invite users, assign roles)
- Shared collections within a team (read/write permissions)
- Role-based access control (owner, admin, member, viewer)
- Usage metering (documents processed, queries made, storage used)
- Google Drive integration (OAuth2 flow, file picker, document import) scoped to tenant
**Acceptance Criteria:**
- Users in different tenants cannot see or access each other's data under any circumstance
- A team member can access shared collections but not other members' private collections
- Usage metrics are accurately tracked per tenant
- Google Drive files are imported into the correct tenant's collection
**Test Strategy:**
- Security: cross-tenant access attempts are blocked at every layer (API, database, vector DB)
- Integration: multi-user scenarios with shared and private collections
- Load: concurrent operations across multiple tenants
**Risk:** Retrofitting tenant isolation onto existing single-tenant data — requires careful migration to add tenant_id to all existing records.

## Decisions Log

| # | Decision | Alternatives Considered | Chosen Because |
|---|----------|------------------------|----------------|
| 1 | Two-service backend (.NET + FastAPI) split by concern | Single FastAPI backend, single .NET backend | Python ML ecosystem is non-negotiable for RAG; .NET excels at auth/business logic/high-concurrency HTTP. Splitting avoids forcing either language into its weak area. |
| 2 | Qdrant for vector database | Pinecone, Weaviate, Milvus, pgvector | Native hybrid search (dense + sparse), payload filtering, self-hosted (Kubernetes-friendly), no vendor lock-in, strong Python SDK |
| 3 | LangGraph for RAG orchestration | Plain LangChain, custom orchestration, Haystack | Stateful graph with conditional edges maps perfectly to Corrective RAG and Self-RAG branching logic; cleaner than chain-based orchestration for complex pipelines |
| 4 | Kubernetes (Docker Desktop) from day one, no Docker Compose | Docker Compose for local dev, Kubernetes for prod only | User requirement; ensures dev/prod parity; avoids migration pain later; Docker Desktop Kubernetes is sufficient for local development |
| 5 | Single Qdrant collection with payload-based scoping | Separate Qdrant collection per user collection | Simpler to manage; payload filtering is efficient in Qdrant; avoids collection proliferation; scales better for multi-tenancy |
| 6 | Redis for async job queue | RabbitMQ, Celery, Kafka | Lightweight, already needed for caching, sufficient for document processing queue volume, simpler Kubernetes deployment |
| 7 | SignalR for real-time status updates | WebSocket (raw), Server-Sent Events, polling | Built into .NET, handles connection management/reconnection, fallback transports, minimal code |
| 8 | Hybrid search (dense + sparse) over filtered-only vector search | Filtered vector search, keyword search only | Combines semantic understanding with keyword precision; Qdrant supports it natively with sparse vectors; better retrieval quality for technical content |
| 9 | Cross-encoder reranking as a post-retrieval step | No reranking (rely on search scores), LLM-based reranking | Cross-encoders provide significantly better relevance scoring than bi-encoder similarity; faster and cheaper than using an LLM for reranking; handbook validates this pattern |
| 10 | Auth in Phase 5 (after working app) | Auth first (Phase 2) | Faster path to a working app for validation; auth is cleanly retrofittable on .NET; avoids premature complexity during core pipeline development |

## Open Questions

- **LLM provider selection** — OpenAI (GPT-4o), Anthropic (Claude), or support multiple?
  - **Impact if unresolved:** Affects prompt templates, API integration code, cost modeling
  - **Suggested default:** Start with OpenAI (GPT-4o-mini for expansion/grading, GPT-4o for generation), abstract behind an interface for easy swapping

- **Embedding model selection** — Which specific dense and sparse models to use?
  - **Impact if unresolved:** Affects vector dimensionality, Qdrant collection config, embedding quality
  - **Suggested default:** Dense: `all-MiniLM-L6-v2` or `text-embedding-3-small` (OpenAI); Sparse: Qdrant's built-in BM25 or SPLADE

- **File storage for raw uploads** — Local persistent volume or object storage (MinIO)?
  - **Impact if unresolved:** Affects Kubernetes volume configuration and scalability
  - **Suggested default:** Kubernetes PersistentVolume for now, migrate to MinIO or S3 when preparing for cloud deployment

- **Cross-encoder model selection** — Which reranking model?
  - **Impact if unresolved:** Affects reranking quality and latency
  - **Suggested default:** `cross-encoder/ms-marco-MiniLM-L-6-v2` (good balance of quality and speed)

- **Translation approach** — Local model (e.g., MarianMT) or API (Google Translate, DeepL)?
  - **Impact if unresolved:** Affects cost, quality, and whether GPU is needed
  - **Suggested default:** Start with an API (DeepL or Google Translate) for quality, evaluate local models later for cost reduction

## Next Steps

The following features each need their own plan-feature session:

1. **F1: Project Scaffolding & Kubernetes Infrastructure** — Focus on monorepo layout, Dockerfile best practices (multi-stage builds), Kustomize structure with dev overlay, and getting all pods healthy. This is the foundation everything else builds on.
2. **F2: Collection Management** — Straightforward CRUD, but establish the EF Core patterns (DbContext, migrations, repository pattern) that all subsequent .NET features will follow.
3. **F3: Document Upload & Storage** — Focus on the handoff between .NET (receives file) and FastAPI (processes it) via Redis queue. Establish the async processing pattern.
4. **F4: Document Processing Pipeline** — The core RAG ingestion pipeline. Follow the handbook's modular RAGStep pattern. Key decisions: chunk size, overlap, embedding model. This is the most technically complex Phase 2 feature.
5. **F5: Processing Status Tracking** — SignalR hub design and the status state machine. Keep it simple — the hard part is reliable status updates when processing fails midway.
6. **F6: RAG Inference Engine** — The heart of the system. LangGraph graph design is critical. Follow the handbook's inference flow. Focus on getting hybrid search and reranking right.
7. **F7: Conversation Management** — Chat history persistence and the document scope selector. Conversation context windowing (how much history to include in prompts) is a key design decision.
8. **F8: React Frontend** — Large feature, may need sub-decomposition. Focus on the chat UX (streaming rendering) and the upload status UX (real-time updates).
9. **F9: Authentication & Authorization** — Standard JWT flow in .NET, but pay attention to the authorization policies — every resource must be ownership-checked.
10. **F10: Security Hardening** — Rate limiting, input validation, OWASP protections. Can reference .NET built-in middleware for most of this.
11. **F11: Corrective RAG** — LangGraph conditional edges for relevance grading. Key decision: grading model (small LLM vs. classifier).
12. **F12: Self-RAG** — Extends F11's pattern for hallucination detection. Focus on the groundedness check prompt design.
13. **F13: Video & Audio Ingestion** — Whisper integration is the core challenge. GPU requirements and transcription latency are the key constraints.
14. **F14: YouTube & Web Ingestion** — Multiple sub-parsers (yt-dlp, web scraper, git clone). Each has its own error modes and edge cases.
15. **F15: Google Drive Integration** — OAuth2 flow complexity. Plan this alongside F18 (multi-tenancy) since Google Drive access is inherently user-scoped.
16. **F16: Translation Service** — Language detection + translation as a pipeline pre-processor. Evaluate quality vs. latency tradeoffs.
17. **F17: MCP Server** — MCP protocol compliance is the focus. Pin to a specific protocol version.
18. **F18: Multi-Tenancy & SaaS** — The biggest architectural change. Row-level security design and tenant-scoped Qdrant filtering need careful planning.

Start with: `/plan-feature for: Project Scaffolding & Kubernetes Infrastructure (from PROJECT-rag-knowledge-base.md, feature F1)`

---
_This project plan is the input for individual plan-feature sessions._
_Each feature listed above should be planned separately before task generation._
