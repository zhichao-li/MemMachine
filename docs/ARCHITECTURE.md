# Architecture Briefing: MemMachine

## Purpose

MemMachine is an open-source **long-term memory layer** for AI agents
and LLM-powered applications. It enables AI systems to learn, store,
and recall information across sessions, transforming stateless chatbots
into personalized, context-aware assistants. It targets developers
building AI agents, researchers experimenting with agent architectures,
and teams needing persistent cross-session memory. The system provides
three memory types: **episodic** (graph-based conversational context),
**semantic** (structured user facts/preferences extracted by LLM), and
**working** (short-term session context).

## Architecture Diagram

```mermaid
graph TB
    subgraph Clients
        PY[Python SDK<br/>MemMachineClient]
        TS[TypeScript REST Client]
        MCP_C[MCP Client<br/>Claude Desktop / Cursor]
    end

    subgraph Server["MemMachine Server (FastAPI + Uvicorn)"]
        API[API Layer<br/>/api/v2/*]
        MCP_S[MCP Server<br/>/mcp]
        SVC[Service Layer]
        MM[MemMachine Orchestrator]

        subgraph MemoryEngines["Memory Engines"]
            EM[Episodic Memory]
            SM[Semantic Memory]

            subgraph EpisodicSub["Episodic Memory"]
                STM[Short-Term Memory<br/>Session context + LLM summary]
                LTM[Long-Term Memory<br/>DeclarativeMemory]
            end

            subgraph SemanticSub["Semantic Memory"]
                SI[Semantic Ingestion<br/>Background LLM extraction]
                SS[Semantic Storage<br/>Feature vectors]
            end
        end
    end

    subgraph Storage["Persistent Storage"]
        NEO[Neo4j<br/>Episodic graph + vectors]
        PG[PostgreSQL + pgvector<br/>Episodes, semantic features]
    end

    subgraph LLM["LLM Providers"]
        OAI[OpenAI]
        BED[AWS Bedrock]
        OLL[Ollama]
    end

    PY -->|REST/JSON| API
    TS -->|REST/JSON| API
    MCP_C -->|MCP Protocol| MCP_S

    API --> SVC --> MM
    MCP_S --> MM

    MM --> EM
    MM --> SM

    EM --> STM
    EM --> LTM

    SM --> SI
    SM --> SS

    LTM -->|Vector search + graph traversal| NEO
    STM -->|Read episodes| PG
    SS -->|Vector search| PG
    SI -->|Feature extraction| LLM

    STM -->|Summarization| LLM
    LTM -->|Embedding| LLM
```

## Component Inventory

| Component | Location | Responsibility | Key Abstractions |
|-----------|----------|---------------|------------------|
| **Python SDK** | `src/memmachine/rest_client/` | Client-side library for interacting with MemMachine via REST | `MemMachineClient`, `Project`, `Memory` |
| **TypeScript SDK** | `src/memmachine-ts/rest_client/` | TypeScript client for the REST API | npm package with typed DTOs |
| **FastAPI Server** | `src/memmachine/server/` | HTTP server exposing REST API and MCP protocol | `MemMachineAPI`, route handlers, middleware |
| **API v2 Router** | `src/memmachine/server/api_v2/` | Request routing, validation, and service delegation | `router.py` (routes), `service.py` (orchestration) |
| **MemMachine Orchestrator** | `src/memmachine/main/memmachine.py` | Central coordinator that ties all memory backends together | `MemMachine` class with session, episode, and search management |
| **Episodic Memory** | `src/memmachine/episodic_memory/` | Graph-based conversational memory (short-term + long-term) | `EpisodicMemory`, `EpisodicMemoryManager`, `DeclarativeMemory`, `ShortTermMemory`, `LongTermMemory` |
| **Semantic Memory** | `src/memmachine/semantic_memory/` | Structured fact/preference extraction and storage | `SemanticService`, `SemanticSessionManager`, `SemanticIngestion` |
| **Common/API Spec** | `src/memmachine/common/` | Shared Pydantic models, episode storage, data types | `spec.py` (API DTOs), `EpisodeEntry`, `FilterExpr`, `Episode` |
| **Episode Storage** | `src/memmachine/common/episode_store/` | SQL-backed raw episode persistence | `EpisodeStorage` (SQLAlchemy + PostgreSQL) |
| **MCP Server** | `src/memmachine/server/mcp_stdio.py`, `mcp_http.py` | Model Context Protocol interface for Claude/Cursor | stdio and HTTP transports |
| **Installation** | `src/memmachine/installation/` | Configuration wizard and setup utilities | `memmachine_configure` CLI |
| **Integrations** | `integrations/` | Framework adapters (LangChain, CrewAI, LlamaIndex, etc.) | Per-framework wrappers |

## Data / Request Flow

### Adding a Memory

```mermaid
sequenceDiagram
    participant C as Python Client
    participant API as FastAPI Router
    participant SVC as Service Layer
    participant MM as MemMachine
    participant ES as EpisodeStorage (SQL)
    participant EM as EpisodicMemory
    participant STM as ShortTermMemory
    participant LTM as LongTermMemory (Neo4j)
    participant SM as SemanticMemory
    participant LLM as LLM Provider

    C->>API: POST /api/v2/memories<br/>{org_id, project_id, messages}
    API->>SVC: _add_messages_to(spec)
    SVC->>SVC: Convert MemoryMessages → EpisodeEntries
    SVC->>MM: add_episodes(session_data, episodes)

    MM->>ES: add_episodes(session_key, entries)
    ES-->>MM: Episode[] with UIDs

    par Episodic Memory
        MM->>EM: add_memory_episodes(episodes)
        par Short-Term + Long-Term
            EM->>STM: add_episodes(episodes)
            EM->>LTM: add_episodes(episodes)
            LTM->>LTM: Create derivative nodes (chunks)
            LTM->>LLM: Generate embeddings
            LTM->>LTM: Store nodes + edges in Neo4j
        end
    and Semantic Memory
        MM->>SM: add_message(episodes, session_data)
        SM->>SM: Queue for background ingestion
        SM->>LLM: Extract structured features (async)
        SM->>SM: Store features with embeddings
    end

    MM-->>SVC: episode_ids
    SVC-->>API: [AddMemoryResult(uid=...)]
    API-->>C: 200 OK {results: [...]}
```

### Searching Memory

```mermaid
sequenceDiagram
    participant C as Python Client
    participant API as FastAPI Router
    participant SVC as Service Layer
    participant MM as MemMachine
    participant EM as EpisodicMemory
    participant STM as ShortTermMemory
    participant LTM as LongTermMemory (Neo4j)
    participant SM as SemanticMemory
    participant LLM as LLM Provider

    C->>API: POST /api/v2/memories/search<br/>{org_id, project_id, query, filters}
    API->>SVC: _search_target_memories(spec)
    SVC->>MM: query_search(session_data, query, ...)

    par Episodic Search
        MM->>EM: query_memory(query, limit, ...)
        par STM + LTM
            EM->>STM: get_short_term_memory_context(query)
            STM-->>EM: (recent_episodes, summary)
            EM->>LTM: search_scored(query, ...)
            LTM->>LLM: Embed query
            LTM->>LTM: Vector similarity search in Neo4j
            LTM->>LTM: Traverse DERIVED_FROM → source episodes
            LTM->>LTM: Rerank results
            LTM->>LTM: Expand context (surrounding episodes)
            LTM-->>EM: scored_episodes
        end
        EM->>EM: Deduplicate (STM priority)
        EM-->>MM: QueryResponse
    and Semantic Search
        MM->>SM: search(query, session_data, ...)
        SM->>LLM: Embed query
        SM->>SM: Vector search in PostgreSQL/pgvector
        SM-->>MM: [SemanticFeature, ...]
    end

    MM-->>SVC: SearchResponse
    SVC-->>API: SearchResult{episodic_memory, semantic_memory}
    API-->>C: 200 OK
```

## External Dependencies

| Dependency | Type | Purpose |
|------------|------|---------|
| **Neo4j 5.x** | Graph Database | Episodic long-term memory storage; vector indexes for similarity search; graph traversal for context expansion |
| **PostgreSQL 16 + pgvector** | Relational DB | Episode persistence, semantic feature storage with vector similarity search |
| **OpenAI API** | LLM Provider | Embeddings generation, text summarization, semantic feature extraction |
| **AWS Bedrock** | LLM Provider | Alternative LLM/embedding backend |
| **Ollama** | LLM Provider | Local/self-hosted LLM option |
| **FastAPI** | Web Framework | REST API server with async support |
| **Pydantic** | Validation | Request/response model validation across client and server |
| **NLTK** | NLP Library | Tokenization (punkt) and stopword removal for text processing |
| **SQLAlchemy** | ORM | Database abstraction for episode and configuration storage |

## Deployment Overview

### Infrastructure Stack (Docker Compose)

```
┌──────────────────────────────────────────────────┐
│  Docker Network: memmachine-network              │
│                                                  │
│  ┌──────────────┐  ┌────────────┐  ┌──────────┐ │
│  │  MemMachine   │  │ PostgreSQL │  │  Neo4j   │ │
│  │  Server       │  │ + pgvector │  │  5.23    │ │
│  │  :8080        │  │  :5432     │  │  :7687   │ │
│  └──────┬───────┘  └────────────┘  └──────────┘ │
│         │                                        │
│         ▼                                        │
│  Health: GET /api/v2/health                      │
└──────────────────────────────────────────────────┘
```

### Environments & CI/CD

- **CI**: GitHub Actions with 14 workflows covering unit tests
  (Python 3.12-3.14, multi-OS), integration tests, linting (Ruff),
  type checking (ty), Docker builds, and package publishing.
- **Docker Images**: Multi-stage build, multi-architecture
  (amd64 + arm64), CPU and GPU variants. Published to Docker Hub.
- **Local Development**: `docker-compose.yml` spins up the full stack
  (PostgreSQL, Neo4j, MemMachine server).
- **Cloud**: AWS CloudFormation template for single-click deployment
  (EC2 + NLB + managed databases).
- **Configuration**: Layered approach — env vars > `.env` file >
  `configuration.yml` > code defaults.

### Published Packages

| Package | Registry | Contents |
|---------|----------|----------|
| `memmachine-client` | PyPI | Python SDK (rest_client + common models) |
| `memmachine-server` | PyPI | Server + memory engines + all dependencies |
| `memmachine/memmachine` | Docker Hub | Container image (CPU and GPU variants) |
| `@memmachine/rest-client` | npm | TypeScript REST client |

## Key Design Decisions

1. **Dual memory architecture**: Episodic (temporal/conversational)
   and Semantic (structured facts) memory are independent subsystems
   queried in parallel via `asyncio.gather()`. This separation mirrors
   cognitive science models and allows each to use optimized storage.

2. **Graph + vector hybrid for episodic LTM**: Episodes are stored as
   Neo4j nodes with derivative nodes (sentence chunks) linked via
   `DERIVED_FROM` relationships. Vector similarity search finds relevant
   derivatives, then graph traversal recovers source episodes and
   surrounding context. This enables both semantic search and temporal
   context expansion.

3. **Background semantic ingestion**: Semantic features are extracted
   asynchronously via a background task, decoupling the write latency
   from LLM inference time. The `add()` call returns immediately after
   persisting the raw episode.

4. **Client-server Pydantic model sharing**: Both the Python SDK and
   the server import the same `memmachine.common.api.spec` Pydantic
   models, ensuring type-safe serialization/deserialization with no
   schema drift.

5. **Session-key-based routing**: All memory operations are scoped by
   a session key (`{org_id}/{project_id}`), which determines Neo4j
   collection names, episodic memory instance lookup, and semantic set
   resolution. The `EpisodicMemoryManager` uses an LRU cache with
   reference counting to manage per-session memory instances.

6. **LLM-agnostic design**: Embedding and summarization are abstracted
   behind provider interfaces, supporting OpenAI, AWS Bedrock, Ollama,
   and Cohere. The provider is selected at project/server configuration
   time.

7. **Workspace package layout**: The repo uses `uv` workspaces with
   two sub-packages (`packages/client` and `packages/server`) that are
   symlinks to `src/`. This allows publishing separate PyPI packages
   from a single repo while sharing common code.

---

## Step-by-Step Trace: The Quick Start Example

Below is an annotated walkthrough of exactly what happens when you run
the example from the README, tracing every layer from client to storage.

### The Code

```python
from memmachine import MemMachineClient

client = MemMachineClient(base_url="http://localhost:8080")

project = client.get_or_create_project(
    org_id="my_org", project_id="my_project"
)

memory = project.memory(
    group_id="default",
    agent_id="travel_agent",
    user_id="alice",
    session_id="session_001"
)

memory.add(
    "I prefer aisle seats on flights",
    metadata={"category": "travel"}
)

results = memory.search("What are my flight preferences?")
print(results.content.episodic_memory.long_term_memory.episodes[0].content)
```

> **Note:** The `project.memory()` call in the README uses keyword
> arguments `group_id`, `agent_id`, `user_id`, and `session_id`.
> These are captured as the `metadata` dict (via `**kwargs` in
> `Project.memory()`) — they become
> `{"group_id": "default", "agent_id": "travel_agent", ...}`.

---

### Step 1: `MemMachineClient(base_url="http://localhost:8080")`

**File:** `src/memmachine/rest_client/client.py` — `__init__`

1. Validates that `base_url` is provided (raises `ValueError` if not).
2. Creates a `requests.Session` with:
   - Retry strategy: 3 retries with exponential backoff on 429/5xx.
   - Default headers: `Content-Type: application/json`,
     `User-Agent: MemMachineClient/1.0.0`.
3. No network calls are made — the client is just configured.

**Result:** A `MemMachineClient` instance pointing at `localhost:8080`.

---

### Step 2: `client.get_or_create_project(org_id="my_org", project_id="my_project")`

**File:** `src/memmachine/rest_client/client.py` — `get_or_create_project`

#### 2a. Try to get the project

1. Validates `org_id` and `project_id` (non-empty, no `/` characters).
2. Sends **`POST /api/v2/projects/get`** with body:
   ```json
   {"org_id": "my_org", "project_id": "my_project"}
   ```

**Server side** (`src/memmachine/server/api_v2/router.py` → `get_project`):
- Calls `memmachine.get_session("my_org/my_project")`.
- Looks up the session in `SessionDataManager`.
- If found → returns `ProjectResponse`.
- If not found → returns **404**.

#### 2b. On 404: create the project

3. Catches `HTTPError` with status 404.
4. Sends **`POST /api/v2/projects`** with body:
   ```json
   {
     "org_id": "my_org",
     "project_id": "my_project",
     "description": "",
     "config": {"embedder": "", "reranker": ""}
   }
   ```

**Server side** (`router.py` → `create_project`):
- Calls `memmachine.create_session("my_org/my_project")`.
- Creates a new session record in the database.
- Initializes episodic memory configuration with server defaults
  (embedder, reranker, LTM/STM settings).
- Returns `ProjectResponse` with status 201.

5. Client parses the response into a `ProjectResponse` Pydantic model.
6. Constructs and returns a `Project` instance with `org_id`, `project_id`,
   `description`, and `config`.

**Result:** A `Project(org_id='my_org', project_id='my_project')` object.

---

### Step 3: `project.memory(group_id="default", agent_id="travel_agent", user_id="alice", session_id="session_001")`

**File:** `src/memmachine/rest_client/project.py` — `memory`

1. The keyword arguments `group_id`, `agent_id`, `user_id`, `session_id`
   are captured as `**kwargs` and treated as the `metadata` dictionary:
   ```python
   metadata = {
       "group_id": "default",
       "agent_id": "travel_agent",
       "user_id": "alice",
       "session_id": "session_001"
   }
   ```
2. Creates a `Memory` instance with:
   - `client` = the `MemMachineClient`
   - `org_id` = `"my_org"`
   - `project_id` = `"my_project"`
   - `metadata` = the dict above
3. **No network call** — this is a local object instantiation.

**Result:** A `Memory` object that scopes all subsequent operations to
this org/project/metadata context.

---

### Step 4: `memory.add("I prefer aisle seats on flights", metadata={"category": "travel"})`

**File:** `src/memmachine/rest_client/memory.py` — `add`

#### 4a. Build the request (client side)

1. **Merge metadata**: Instance metadata
   `{group_id, agent_id, user_id, session_id}` is merged with the
   call-level `{"category": "travel"}`. Result:
   ```python
   {
       "group_id": "default",
       "agent_id": "travel_agent",
       "user_id": "alice",
       "session_id": "session_001",
       "category": "travel"
   }
   ```
2. **Build `MemoryMessage`**: Content = `"I prefer aisle seats on flights"`,
   role = `""`, merged metadata attached.
3. **Build `AddMemoriesSpec`**: Wraps the message with `org_id` and
   `project_id`.
4. **Serialize**: `spec.model_dump(mode="json", exclude_unset=True)`.

#### 4b. Send the request

5. Sends **`POST /api/v2/memories`** with the JSON body.

#### 4c. Server processing

**Router** (`router.py` → `add_memories`):
- Resolves memory types (defaults to `[Episodic, Semantic]`).
- Delegates to `_add_messages_to()`.

**Service** (`service.py` → `_add_messages_to`):
- Converts `MemoryMessage` → `EpisodeEntry` (with content, producer,
  metadata, timestamp).
- Calls `memmachine.add_episodes()`.

**Orchestrator** (`memmachine.py` → `add_episodes`):

6. **Episode Storage (SQL)**: Persists the episode to PostgreSQL via
   `EpisodeStorage.add_episodes()`. Returns `Episode` objects with
   generated UIDs and timestamps.

7. **Episodic Memory** (parallel task 1):
   - `EpisodicMemoryManager.open_or_create_episodic_memory()` retrieves
     or creates an `EpisodicMemory` instance for session key
     `"my_org/my_project"` (LRU-cached).
   - `EpisodicMemory.add_memory_episodes()`:
     - Extracts filterable metadata (string/int/float/bool values from
       the metadata dict).
     - **Concurrently** adds to both stores:
       - **ShortTermMemory**: Appends the episode to the session's
         recent episode list.
       - **LongTermMemory** → **DeclarativeMemory**:
         1. Sorts episodes by timestamp.
         2. Creates `Node` objects with properties (uid, content,
            timestamp, filterable metadata keys like
            `metadata.category='travel'`).
         3. Creates **derivative nodes** — sentence-level chunks of
            the content.
         4. Generates **embeddings** for each derivative via the
            configured embedder (e.g., OpenAI `text-embedding-3-small`).
         5. Stores episode nodes and derivative nodes in Neo4j.
         6. Creates `DERIVED_FROM` edges linking derivatives to their
            source episodes.

8. **Semantic Memory** (parallel task 2):
   - `SemanticSessionManager.add_message()` registers the episode IDs
     with the relevant semantic sets.
   - A **background ingestion task** picks up the episode and uses an
     LLM to extract structured features (e.g., category: "travel
     preferences", feature: "seat preference", value: "aisle seats").
   - Features are stored with embeddings in PostgreSQL/pgvector.

9. Both tasks complete via `asyncio.gather()`.

#### 4d. Response

10. Returns `[AddMemoryResult(uid='<generated-uuid>')]` to the client.

---

### Step 5: `memory.search("What are my flight preferences?")`

**File:** `src/memmachine/rest_client/memory.py` — `search`

#### 5a. Build the request (client side)

1. **Build default filters** from instance metadata:
   ```python
   {
       "metadata.group_id": "default",
       "metadata.agent_id": "travel_agent",
       "metadata.user_id": "alice",
       "metadata.session_id": "session_001"
   }
   ```
2. **Convert to filter string**:
   ```
   metadata.group_id='default' AND metadata.agent_id='travel_agent'
   AND metadata.user_id='alice' AND metadata.session_id='session_001'
   ```
3. **Build `SearchMemoriesSpec`**:
   - `query` = `"What are my flight preferences?"`
   - `top_k` = 10 (default)
   - `filter` = the filter string above
   - `types` = `[Episodic, Semantic]`

#### 5b. Send the request

4. Sends **`POST /api/v2/memories/search`** with the JSON body.

#### 5c. Server processing

**Router** (`router.py` → `search_memories`):
- Delegates to `_search_target_memories()`.

**Service** (`service.py` → `_search_target_memories`):
- Calls `memmachine.query_search()`.

**Orchestrator** (`memmachine.py` → `query_search`):

5. **Parse filter string** into a `FilterExpr` tree (AND of property
   comparisons).

6. **Episodic Memory Search** (parallel task 1):
   - Opens the `EpisodicMemory` for `"my_org/my_project"`.
   - `EpisodicMemory.query_memory()` searches **concurrently**:

     **Short-Term Memory**:
     - Returns recent episodes from the session buffer.
     - Generates an LLM summary of recent context.

     **Long-Term Memory** → **DeclarativeMemory.search_scored()**:
     1. **Embed the query**: Calls the embedder to get a vector for
        `"What are my flight preferences?"`.
     2. **Vector similarity search**: Searches Neo4j's vector index on
        the `Derivative_my_org/my_project` collection for nodes whose
        embeddings are closest to the query vector. Applies the
        metadata filter (`metadata.user_id='alice'`, etc.).
     3. **Graph traversal**: For each matched derivative node, follows
        `DERIVED_FROM` edges to find the **source episode** nodes.
     4. **Reranking**: Applies the configured reranker to score and
        re-order the source episodes.
     5. **Context expansion**: If `expand_context > 0`, retrieves
        surrounding episodes (backward and forward in time) via graph
        traversal.
     6. Returns `list[tuple[float, Episode]]` — scored episodes.

   - **Deduplication**: Episodes appearing in both STM and LTM are
     deduplicated, with STM taking priority.
   - Returns `QueryResponse(long_term_memory=..., short_term_memory=...)`.

7. **Semantic Memory Search** (parallel task 2):
   - `SemanticSessionManager.search()` resolves set IDs from the
     session metadata.
   - Embeds the query and performs vector similarity search against
     stored features in PostgreSQL/pgvector.
   - Returns `list[SemanticFeature]`.

8. Both tasks complete via `asyncio.gather()`.

#### 5d. Response assembly

9. **Service layer** wraps results into `SearchResult`:
   ```python
   SearchResult(
       status=0,
       content=SearchResultContent(
           episodic_memory=EpisodicSearchResult(
               long_term_memory=EpisodicSearchLongTermMemory(
                   episodes=[EpisodeResponse(
                       content="I prefer aisle seats on flights",
                       score=0.92,
                       uid="...",
                       ...
                   )]
               ),
               short_term_memory=EpisodicSearchShortTermMemory(
                   episodes=[...],
                   episode_summary=["..."]
               )
           ),
           semantic_memory=[SemanticFeature(...)]
       )
   )
   ```

10. Client deserializes into a `SearchResult` Pydantic model.

---

### Step 6: Accessing the result

```python
results.content.episodic_memory.long_term_memory.episodes[0].content
# => "I prefer aisle seats on flights"
```

This traverses the nested Pydantic model:
- `results` → `SearchResult`
- `.content` → `SearchResultContent`
- `.episodic_memory` → `EpisodicSearchResult`
- `.long_term_memory` → `EpisodicSearchLongTermMemory`
- `.episodes[0]` → first `EpisodeResponse`
- `.content` → the original text string

---

## Memory Types Deep Dive

MemMachine supports three conceptual memory types. "Working Memory"
is documented as a concept but is implemented by the same
`ShortTermMemory` class — there is no separate `WorkingMemory`
implementation. Below is how each type works internally, with concrete
examples.

### 1. Episodic Memory — Short-Term (Working Memory)

#### What it is

Short-term memory (STM) acts as the agent's **working memory** for the
current session. It holds recent conversation episodes in a FIFO deque
and maintains a rolling LLM-generated summary of older episodes that
have been evicted. This gives the agent both a literal recent history
and a compressed recollection of everything that came before.

#### Key implementation details

| Aspect | Detail |
|--------|--------|
| **Class** | `ShortTermMemory` in `src/memmachine/episodic_memory/short_term_memory/short_term_memory.py` |
| **Data structure** | `deque[Episode]` — ordered FIFO buffer |
| **Capacity** | Default 64,000 characters (configurable via `message_capacity`) |
| **Eviction** | When `current_message_len + summary_length > capacity`, oldest episodes are evicted and summarized |
| **Summarization** | Background `ShortTermMemoryConsolidator` calls the configured LLM to produce a rolling summary |
| **Persistence** | Summary + last sequence number saved to SQL via `SessionDataManager` |
| **Concurrency** | `AsyncRWLock` protects reads/writes; summarization runs in a background worker to avoid blocking ingestion |

#### How eviction + summarization works

```mermaid
graph LR
    A[New Episode Arrives] --> B{Memory Full?}
    B -->|No| C[Append to Deque]
    B -->|Yes| D[Remove Oldest Episodes]
    D --> E[Queue for Summarization]
    E --> F[Background Worker]
    F --> G[LLM: Merge old summary<br/>+ evicted episodes<br/>→ new summary]
    G --> H[Save Summary to DB]
    H --> C
```

When the total character length of the deque plus the existing summary
exceeds `message_capacity`:

1. Already-summarized episodes are removed from the front of the deque.
2. If still over capacity, **all** current episodes are sent to the
   consolidator.
3. The consolidator calls the LLM with a prompt like:

   > *System*: "Create a concise summary preserving key details and
   > entities."
   >
   > *User*: "Here are the episodes: {episodes}. Here is the existing
   > summary: {summary}. Max length: {max_length} words."

4. If the batch exceeds the LLM context window, it is recursively
   split in half until it fits.
5. The new summary replaces the old one and is persisted to the
   database.

#### Concrete example

Imagine a travel-planning agent with a 10-episode conversation:

```
Episode 1:  "I want to plan a trip to Japan"
Episode 2:  "My budget is $5000"
Episode 3:  "I prefer spring season"
Episode 4:  "I like cultural experiences"
Episode 5:  "I don't eat seafood"
Episode 6:  "I want to visit Tokyo and Kyoto"
Episode 7:  "I need hotel recommendations"
Episode 8:  "What about ryokans?"
Episode 9:  "Book a ryokan in Kyoto for 3 nights"
Episode 10: "Also add a day trip to Nara"
```

After episodes 1–6 exceed the capacity threshold, they are evicted and
the LLM produces:

> **Summary**: "User is planning a spring trip to Japan (Tokyo and
> Kyoto) with a $5,000 budget. Prefers cultural experiences. Does not
> eat seafood."

Now the STM contains:
- **Summary**: the compressed text above
- **Deque**: Episodes 7, 8, 9, 10 (the recent conversation)

When the agent queries `"What does the user want?"`, STM returns both
the summary string and the four recent episodes, giving the agent full
context without exceeding token limits.

---

### 2. Episodic Memory — Long-Term (Declarative Memory)

#### What it is

Long-term memory (LTM) stores every episode permanently in a **Neo4j
graph database** with vector embeddings. It enables semantic search
across the entire history of a project, not just the current session.
The core insight is a **two-level graph**: raw episodes are stored as
nodes, and smaller **derivative** nodes (sentence-level chunks) carry
the embeddings. Vector search matches derivatives, then graph
traversal recovers the full source episodes.

#### Key implementation details

| Aspect | Detail |
|--------|--------|
| **Class** | `DeclarativeMemory` in `src/memmachine/episodic_memory/declarative_memory/declarative_memory.py` |
| **Storage** | Neo4j graph database |
| **Node types** | `Episode_{session_key}` (raw episodes), `Derivative_{session_key}` (chunks with embeddings) |
| **Relationships** | `DERIVED_FROM_{session_key}`: Derivative → Episode |
| **Embeddings** | Stored as vector properties on derivative nodes (e.g., `embedding_text-embedding-3-small_1536d`) |
| **Search** | ANN vector index on derivatives → graph traversal to source episodes → rerank → context expand |
| **Metadata filtering** | Three-level property mangling: `metadata.category` → `filterable_metadata.category` → `property_filterable_metadata.category` |

#### The ingestion pipeline

```mermaid
graph TD
    A[Episode: 'I prefer aisle seats on flights'] --> B[Create Episode Node]
    A --> C[Create Derivative Nodes]

    C --> C1["Derivative: 'I prefer aisle seats on flights'"]

    C1 --> D[Generate Embedding via LLM]
    D --> E["Vector: [0.12, -0.45, 0.78, ...]"]

    B --> F[Store in Neo4j<br/>Collection: Episode_my_org/my_project]
    C1 --> G[Store in Neo4j<br/>Collection: Derivative_my_org/my_project]
    E --> G

    G --> H["Create Edge: Derivative --DERIVED_FROM--> Episode"]
```

For longer content, sentence chunking splits the text:

```
Episode: "I flew to Paris last summer. The hotel was near the Eiffel
          Tower. I loved the croissants."

Derivative 1: "I flew to Paris last summer."
Derivative 2: "The hotel was near the Eiffel Tower."
Derivative 3: "I loved the croissants."
```

Each derivative gets its own embedding, so a search for "European
travel destinations" matches derivative 1, while "favorite foods"
matches derivative 3 — both link back to the same source episode.

#### The search pipeline

```mermaid
graph TD
    Q["Query: 'What are my flight preferences?'"] --> E[Embed Query]
    E --> V[Vector Search in Neo4j<br/>Derivative collection<br/>Top 5×limit results]
    V --> G["Graph Traversal<br/>DERIVED_FROM → Source Episodes"]
    G --> D[Deduplicate Episodes]
    D --> CTX[Context Expansion<br/>±N surrounding episodes]
    CTX --> R[Rerank with Reranker]
    R --> S[Sort Chronologically]
    S --> OUT["Result: scored episodes"]
```

**Context expansion** is a distinctive feature: for each matched
"nuclear" episode, the system retrieves neighboring episodes in the
timeline (1/3 backward, 2/3 forward). This reconstructs the
conversational context around a match:

```
← backward (1/3)   nuclear episode    forward (2/3) →
Episode 4           Episode 5          Episode 6
Episode 3           (matched)          Episode 7
```

#### Concrete example

Over weeks, a user has 200 episodes across multiple sessions with a
travel agent. The episodic LTM graph for session
`my_org/my_project` looks like:

```
Neo4j Graph:
  Episode Nodes (200 total):
    [e001] "I prefer aisle seats on flights"     metadata.category='travel'
    [e002] "My frequent flyer number is UA-123"  metadata.category='travel'
    [e003] "I'm allergic to peanuts"             metadata.category='health'
    ...

  Derivative Nodes (200+ total, one per sentence):
    [d001] "I prefer aisle seats on flights"      embedding=[0.12, ...]
    [d002] "My frequent flyer number is UA-123"   embedding=[0.34, ...]
    [d003] "I'm allergic to peanuts"              embedding=[-0.21, ...]
    ...

  Edges:
    d001 --DERIVED_FROM--> e001
    d002 --DERIVED_FROM--> e002
    d003 --DERIVED_FROM--> e003
```

**Query**: `"What are my flight preferences?"`

1. Query is embedded → `[0.11, -0.42, 0.80, ...]`
2. Vector search finds derivatives `d001` (score 0.95) and `d002`
   (score 0.82) as the closest matches.
3. Graph traversal follows `DERIVED_FROM` edges to recover
   episodes `e001` and `e002`.
4. Metadata filter `metadata.user_id='alice'` is applied —
   both episodes pass.
5. Reranker scores `e001` higher than `e002` for the query.
6. Result: `[("I prefer aisle seats on flights", score=0.95),
   ("My frequent flyer number is UA-123", score=0.82)]`.

The peanut-allergy episode (`d003`) has a very different embedding
and is never returned for this flight-related query.

---

### 3. Semantic Memory (Profile / Fact Memory)

#### What it is

Semantic memory extracts **structured facts and preferences** from
raw conversation episodes using an LLM and stores them as typed
key-value features. Unlike episodic memory which stores verbatim
conversation text, semantic memory distills knowledge into an
organized profile. It answers questions like "What does the user
prefer?" rather than "What did the user say?".

#### Key implementation details

| Aspect | Detail |
|--------|--------|
| **Classes** | `SemanticService` (coordinator), `SemanticSessionManager` (set routing), `IngestionService` (LLM extraction) |
| **Location** | `src/memmachine/semantic_memory/` |
| **Storage** | PostgreSQL + pgvector (`feature` table with vector column) |
| **Extraction** | Background LLM task converts episodes → structured features |
| **Organization** | `Set Type` → `Set ID` → `Category` → `Tag` → `Feature` (name/value) |
| **Search** | Cosine similarity on feature value embeddings |
| **Consolidation** | When features per tag exceed threshold (default: 20), LLM merges redundant features |

#### The hierarchical organization

```
Set Type: "user_set"
  └── Set ID: "mem_user_set_org_my_org_1_abc123__producer_id_alice"
        └── Category: "Travel Preferences"
              ├── Tag: "Flight Preferences"
              │     ├── Feature: seat_type = "aisle"
              │     ├── Feature: airline = "United Airlines"
              │     └── Feature: class = "economy plus"
              └── Tag: "Accommodation"
                    ├── Feature: hotel_type = "ryokan"
                    └── Feature: location_pref = "city center"
```

**Set Types** determine how features are scoped:
- `OrgSet` — organization-wide facts
- `ProjectSet` — project-scoped facts
- `UserSet` — per-user profile (based on `producer_id`)
- `OtherSet` — custom metadata-tagged sets

**Set IDs** are deterministically generated from metadata tags:

```
mem_{set_type}_{org_base}_{tag_count}_{hash}__{sorted_tags}
```

#### The ingestion pipeline

```mermaid
graph TD
    A[Episode Added] --> B[Register episode ID<br/>with matching set IDs]
    B --> C{Background task:<br/>≥5 uningested msgs<br/>OR >5 min old?}
    C -->|Yes| D[Load episode content<br/>from EpisodeStorage]
    D --> E[For each Category]
    E --> F[Load existing features<br/>for this category]
    F --> G["LLM Prompt:<br/>'Given OLD_PROFILE and<br/>HISTORY, output<br/>ADD/DELETE commands'"]
    G --> H[Parse JSON commands]
    H --> I{Command type?}
    I -->|ADD| J[Create feature +<br/>generate embedding]
    I -->|DELETE| K[Remove matching feature]
    J --> L[Store in PostgreSQL]
    K --> L
    L --> M{Features per tag > 20?}
    M -->|Yes| N["LLM Consolidation:<br/>'Merge redundant<br/>features'"]
    N --> O[Replace with<br/>consolidated features]
    M -->|No| P[Done]
```

The LLM extraction prompt is structured as:

```
System: {category-specific prompt with tag descriptions}

User:
<OLD_PROFILE>
{
  "Flight Preferences": {
    "seat_type": "aisle"
  }
}
</OLD_PROFILE>

<HISTORY>
I also prefer United Airlines for domestic flights.
I usually fly economy plus.
</HISTORY>
```

The LLM responds with mutation commands:

```json
[
  {"command": "add", "tag": "Flight Preferences",
   "feature": "airline", "value": "United Airlines (domestic)"},
  {"command": "add", "tag": "Flight Preferences",
   "feature": "class", "value": "economy plus"}
]
```

#### Concrete example

Over a multi-session conversation with a travel agent, Alice mentions
various preferences:

| Session | Episode Content |
|---------|----------------|
| 1 | "I prefer aisle seats on flights" |
| 1 | "I usually fly United Airlines" |
| 2 | "I'm vegetarian" |
| 2 | "I like boutique hotels over chains" |
| 3 | "Actually, I've switched to window seats lately" |

After background ingestion processes these episodes, the semantic
memory for Alice's user set contains:

```
Category: "Travel Preferences"
  Tag: "Flight Preferences"
    seat_type      = "window seats (recently switched from aisle)"
    airline        = "United Airlines"
  Tag: "Accommodation"
    hotel_type     = "boutique hotels (prefers over chains)"

Category: "Dietary Preferences"
  Tag: "Diet"
    diet_type      = "vegetarian"
```

Notice that:

1. **Session 3's update was handled intelligently**: The LLM saw the
   old feature `seat_type = "aisle"` and the new episode "I've
   switched to window seats", so it issued a `DELETE` for the old
   value and an `ADD` for the updated one, preserving the history
   of the change.

2. **Consolidation**: If Alice mentioned 25+ food-related preferences,
   the consolidation LLM would merge them:
   - Before: 25 individual features (`likes_pasta`, `likes_curry`,
     `dislikes_sushi`, ...)
   - After: ~8 consolidated features (`cuisine_preferences =
     "Italian, Indian, Thai; dislikes Japanese raw fish"`)

3. **Search**: A query `"What kind of hotels does Alice like?"` would
   embed the question, perform cosine similarity against all feature
   value embeddings, and return the `hotel_type = "boutique hotels"`
   feature with a high relevance score.

#### PostgreSQL schema

```sql
-- Core feature table
feature (
  id            SERIAL PRIMARY KEY,
  set_id        TEXT,           -- "mem_user_set_org_my_org_..."
  category_id   TEXT,           -- "Travel Preferences"
  tag_id        TEXT,           -- "Flight Preferences"
  feature       TEXT,           -- "seat_type"
  value         TEXT,           -- "window seats"
  embedding     VECTOR(1536),   -- pgvector for similarity search
  json_metadata JSONB,          -- additional metadata
  created_at    TIMESTAMP,
  updated_at    TIMESTAMP
);

-- Links features to source episodes
citations (
  feature_id    INT REFERENCES feature(id) ON DELETE CASCADE,
  history_id    TEXT,           -- episode UID
  PRIMARY KEY (feature_id, history_id)
);
```

---

### How the Three Memory Types Work Together

When the agent needs context, all memory types are queried in parallel
and the results are combined:

```mermaid
graph LR
    Q[Agent Query] --> STM[Short-Term Memory]
    Q --> LTM[Long-Term Memory]
    Q --> SM[Semantic Memory]

    STM --> R1["Recent episodes +<br/>session summary"]
    LTM --> R2["Historically relevant<br/>episodes (scored)"]
    SM --> R3["Structured facts<br/>and preferences"]

    R1 --> MERGE[Combined Context]
    R2 --> MERGE
    R3 --> MERGE

    MERGE --> AGENT["Agent prompt with<br/>full memory context"]
```

| Memory Type | Best For | Persistence | Search Method |
|-------------|----------|-------------|---------------|
| **Short-Term** (Working) | "What happened in this conversation?" | Session-scoped (deque + summary) | Direct episode retrieval + summary |
| **Long-Term** (Episodic) | "What was said about X across all sessions?" | Permanent (Neo4j graph) | Vector similarity → graph traversal → rerank |
| **Semantic** (Profile) | "What does the user prefer/know/believe?" | Permanent (PostgreSQL) | Vector similarity on structured features |

The separation means each type can be independently enabled/disabled
per project via the episodic memory configuration API:

```python
memory.configure_episodic_memory(
    enabled=True,
    long_term_memory_enabled=True,
    short_term_memory_enabled=False,  # disable STM if not needed
)
```

---

## Frequently Asked Questions

### What is "episodic memory"?

The term comes from cognitive psychology (Endel Tulving, 1970s). Human
long-term memory has two types:

| Memory Type | Human Analogy | What It Stores |
|-------------|---------------|----------------|
| **Episodic** | "I remember going to Paris last summer" | Specific **events** — what happened, when, in what context |
| **Semantic** | "Paris is the capital of France" | General **facts and knowledge** — stripped of context |

Episodic memory is like a **diary** — it records experiences
preserving the sequence, who-said-what, and surrounding context.
Semantic memory is like a **Wikipedia article** — distilled knowledge
without remembering when you learned it.

MemMachine directly adopts this model: episodic memory stores raw
conversation episodes (the actual messages with timestamps, producer,
and metadata) in Neo4j. Semantic memory stores structured
facts/preferences extracted by an LLM in PostgreSQL.

**Key difference in action**: if you ask "What did Alice say about her
budget?", episodic memory returns the actual episodes
(`"Around $3000"` from Feb 20 and `"Actually, let's change the budget
to $4000"` from Feb 24), so you can see the exact words, when she
said them, and that she changed her mind. Semantic memory returns a
distilled fact: `total_budget = "$4,000 (updated from $3,000)"` —
clean but context-free.

---

### How is episodic memory stored in Neo4j?

#### Graph model

MemMachine uses Neo4j as a property graph with two node types and one
relationship type, all scoped to a session key (`{org_id}/{project_id}`):

```
Node Labels:
  - Episode_{session_key}      ← raw conversation messages
  - Derivative_{session_key}   ← chunked text with embeddings

Relationship Type:
  - DERIVED_FROM_{session_key}  ← links derivatives to source episodes
    Direction: Derivative → Episode
```

#### Episode node properties

```python
Node(
    uid="e-001",
    properties={
        "uid": "e-001",
        "timestamp": "2026-02-24T10:01:00Z",
        "source": "alice",
        "content_type": "message",
        "content": "I prefer aisle seats on flights",
        "user_metadata": '{"category":"travel","user_id":"alice"}',
        "filterable_metadata.category": "travel",
        "filterable_metadata.user_id": "alice",
    },
)
```

#### Derivative node properties (same as episode, plus embeddings)

```python
Node(
    uid="d-001",
    properties={
        "content": "alice: I prefer aisle seats on flights",
        "filterable_metadata.category": "travel",
        ...
    },
    embeddings={
        "embedding_text-embedding-3-small_1536d": (
            [0.12, -0.45, 0.78, ...],   # 1536-dimensional float vector
            SimilarityMetric.COSINE,
        )
    },
)
```

Embeddings live **only on derivative nodes**, stored as vector
properties. Neo4j creates vector indexes for ANN search once the
node count reaches ~10,000.

#### Derivative creation

Each `memory.add()` call creates one episode. Derivatives are
produced by `_derive_derivatives()`:

- **Without sentence chunking** (default): 1 derivative per episode,
  content = `"{source}: {content}"`.
- **With sentence chunking** (`message_sentence_chunking=True`):
  1 derivative per sentence. For example, `"I flew to Paris. The
  hotel was great."` produces two derivatives.

Multiple derivatives per episode enable fine-grained search — a query
about "hotels" can match the second sentence while a query about
"travel destinations" matches the first, both linking back to the
same source episode via `DERIVED_FROM`.

#### Is the graph necessary?

The graph primarily serves two purposes today:

1. **Derivative-to-source indirection**: Vector search matches
   derivatives (chunks with embeddings), then graph traversal via
   `DERIVED_FROM` edges recovers the full original episodes. This
   allows multiple embedding strategies without duplicating source
   data.

2. **Context expansion**: After finding a matching episode, the
   system walks the timeline graph to retrieve neighboring episodes
   (1/3 backward, 2/3 forward), reconstructing conversational context
   around a match.

A flat vector DB with foreign keys could achieve the same for the
current feature set. The graph is an architectural bet on future
graph-native features (multi-hop reasoning, episode-to-episode
relationships, knowledge graphs).

---

### What is the difference between short-term and long-term episodic memory?

| | Short-Term Memory (STM) | Long-Term Memory (LTM) |
|---|---|---|
| **Class** | `ShortTermMemory` | `DeclarativeMemory` (via `LongTermMemory`) |
| **Storage** | Python `deque[Episode]` in memory + summary in SQL | Neo4j graph database |
| **Persistence** | Session-scoped; evicted episodes are gone (only summary survives) | Permanent; every episode stored forever |
| **Capacity** | 64,000 characters (then evicts + summarizes) | Unlimited |
| **Embeddings** | None | Yes — on derivative nodes |
| **Search** | Direct iteration over deque + return summary string | Vector ANN → graph traversal → rerank |
| **Purpose** | "What just happened in this conversation?" | "What was said about X across all history?" |

**Example**: After 15 messages, STM holds episodes 13–15 in the deque
plus a summary of episodes 1–12 in SQL. LTM has all 15 episodes in
Neo4j, individually searchable by meaning. If you ask about something
from episode 3, STM can only offer the compressed summary, while LTM
returns the exact original text with a relevance score.

---

### When is the session summary calculated?

The summary is calculated **lazily, only when the STM buffer
overflows**. It is not calculated on every add or on a timer.

1. Every `add_episodes()` appends to the deque and accumulates
   character length.
2. Checks: `current_message_len + summary_length > 64,000`?
3. **If no** — nothing happens, no LLM call.
4. **If yes** — `_do_evict()` fires, oldest already-summarized
   episodes are popped one-by-one. If still over capacity, **all
   current episodes** are sent to the `ShortTermMemoryConsolidator`.
5. The consolidator runs a background async worker that calls the LLM
   to merge old summary + evicted episodes into a new rolling summary.
6. The summary is saved to the `short_term_memory_data` SQL table.

On a short conversation (under 64K chars), **no summary is ever
generated**.

#### The summarization prompt

**System prompt** (`default_episode_summary_system_prompt.txt`):

```
You are an AI agent that can make summary for a list of episode and
previous summary. You must:
1. Make the summary as short as you can
2. Keep as much detail as you can
3. All the entities and relationships must be kept
```

**User prompt** (`default_episode_summary_user_prompt.txt`):

```
You are responsible for maintaining a rolling summary that functions
as the short-term memory for another LLM...

<summary>{summary}</summary>
<episodes>{episodes}</episodes>
Your summary (under {max_length} words):
```

The `{max_length}` is calculated as `(capacity / 2) / 8 ≈ 4,000
words`. Episodes are formatted with timestamps and producer names:

```
[Tuesday, February 24, 2026 at 10:01 AM] alice: "I prefer aisle seats"
[Tuesday, February 24, 2026 at 10:02 AM] agent: "Noted, any airline preference?"
```

If the batch exceeds the LLM context window, the consolidator
recursively splits it in half until it fits.

#### How many episodes does `_do_evict` remove?

Not "one" or "all" — it's a two-phase process:

- **Phase 1**: Pops already-summarized episodes from the front of the
  deque, one at a time, until under capacity. These are safe to remove
  because the summary already captured them.
- **Phase 2**: If still over capacity, sends **all current
  unsummarized episodes** to the consolidator (they stay in the deque
  but are marked as "summarized" and will be popped in Phase 1 of
  the next eviction cycle).

#### Summary size limit

There is no hard limit — only a **soft target via the prompt**
(`"under 4000 words"`). The LLM generally respects it, but no code
truncates the output. The system is self-regulating: a bloated
summary causes more aggressive episode eviction, which triggers
another summarization call that tries to keep it under the word
budget.

#### Handling contradictions in the summary

The system relies entirely on the LLM. The prompt instructs:

> *2. Extract insights, constraints, preferences, conclusions,
> **corrections**, and decision-relevant facts.*
>
> *4. Older information that is no longer relevant may be compressed,
> merged, or **removed**.*

The LLM is expected to notice contradictions and apply "most recent
wins." For example, if the old summary says "budget is $3,000" and
new episodes say "change budget to $4,000", the LLM produces
"budget updated to $4,000." However, there is no structural
guarantee — subtle contradictions may slip through.

#### Summary storage

Persisted to PostgreSQL:

```sql
short_term_memory_data (
    session_key  TEXT PRIMARY KEY,   -- "my_org/my_project"
    summary      TEXT,               -- the full summary text
    last_seq     INT,                -- last episode sequence number
    episode_num  INT,                -- how many episodes were summarized
    timestamp    INT                 -- when the summary was updated
)
```

One row per session. Loaded on server restart via
`ShortTermMemory.create()`.

---

### How does the search query work? ANN only or also text match?

It depends on the configured reranker. The system uses a two-stage
pipeline:

**Stage 1 — Retrieval (always vector/ANN)**:
The query is embedded and searched against derivative nodes in Neo4j's
vector index using cosine similarity. It over-fetches by 5x to give
the reranker enough candidates.

**Stage 2 — Reranking (configurable)**:
After graph traversal recovers source episodes and expands context,
the reranker scores them. Available rerankers:

| Reranker | Scoring Method | Text Match? |
|----------|---------------|-------------|
| `EmbedderReranker` | Cosine similarity (vector) | No |
| `BM25Reranker` | BM25 term-frequency | **Yes** |
| `RRFHybridReranker` | Reciprocal Rank Fusion of sub-rerankers | Depends |
| `CrossEncoderReranker` | Cross-encoder model | Semantic |
| `CohereReranker` | Cohere rerank API | Semantic |
| `AmazonBedrockReranker` | AWS Bedrock rerank model | Semantic |
| `IdentityReranker` | Preserves original order | No |

The typical production configuration is `RRFHybridReranker` combining
`BM25Reranker` (keyword) + `EmbedderReranker` (vector), giving both
text matching and semantic similarity.

---

### How are STM, summary, and LTM results balanced?

They are **not balanced or merged into a single ranked list**. They
are returned as three separate buckets:

| Field | Content | Scored? |
|-------|---------|---------|
| `short_term_memory.episodes` | Recent episodes from the deque | No |
| `short_term_memory.episode_summary` | Rolling LLM summary string | N/A |
| `long_term_memory.episodes` | Scored episodes from Neo4j | Yes |

The only cross-store logic is **deduplication**: if an episode appears
in both STM and LTM, the LTM copy is dropped (STM takes priority).
Beyond that, the API returns them separately. The consuming
agent/application decides how to compose them into a prompt.

There is **no final LLM call** after reranking. The result is
assembled mechanically — data aggregation, not generation. The only
LLM calls during search are embedding the query (a vector
computation, not generative). Reranking uses either BM25 (text
algorithm), embedder similarity (cosine math), or a cross-encoder
(a small scoring model), none of which are generative LLM calls.

---

### What is the difference between "summary" and "semantic memory"?

They use different LLM calls, different prompts, different inputs, and
fundamentally different output structures.

#### Summary

- **LLM method**: `generate_response()` → **free text**
- **System prompt**: "Make a concise rolling summary" (5 lines)
- **Input**: Old summary text + timestamped episodes with producer
  names
- **Output constraint**: Only a word limit ("under 4000 words"), no
  structure enforced
- **Result**: One text blob that overwrites the previous summary

**Example output**:

```
Alice is planning a spring trip to Japan visiting Kyoto and Tokyo
(3 days in Tokyo). Budget updated to $4,000. Prefers cultural
experiences, boutique hotels. Vegetarian.
```

#### Semantic Memory

- **LLM method**: `generate_parsed_response()` → **structured JSON**,
  Pydantic-validated
- **System prompt**: "Extract atomic facts into a tag/feature/value
  structure" (150 lines with examples, tag definitions, and
  guidelines)
- **Input**: Old feature set as JSON dict + raw episode content
  (no timestamps)
- **Output constraint**: Strict schema
  `[{command, tag, feature, value}]` validated by Pydantic
- **Result**: Multiple discrete, typed, individually searchable facts
  with embeddings and citations

**Example output**:

```json
[
    {"command": "add", "tag": "Hobbies & Interests",
     "feature": "home_cook", "value": "User cooks fancy food"},
    {"command": "add", "tag": "Financial Profile",
     "feature": "upper_class",
     "value": "User entertains guests at dinner parties"}
]
```

#### Side-by-side

| | Summary | Semantic Memory |
|---|---|---|
| **Format** | Free-text prose | Structured key-value features |
| **Triggered** | STM buffer overflow (64K chars) | Background task (~5 episodes or 5 min) |
| **Searchable?** | No — returned as-is every time | Yes — vector similarity on feature values |
| **Scope** | One session's conversation | Cross-session, per-user/org/project |
| **Contradictions** | Implicit (LLM instruction) | Explicit (`DELETE` old + `ADD` new) |
| **Citations?** | No | Yes — each feature links to source episode UIDs |
| **Inference?** | No — summarize what's said | Yes — "Make inferences, extract from many angles" |

Think of it as: **Summary** = "Here's a narrative of what happened"
(like reading your notes). **Semantic Memory** = "Here's what we
*know* about this user" (like reading a profile card).

---

### What are tag, feature, and value in semantic memory?

These are the three levels of a semantic memory entry, forming a
hierarchical key-value store: `tag → feature → value`.

```
SemanticFeature:
    set_id:       str   # which set this belongs to
    category:     str   # parent category (defined by config)
    tag:          str   # outer key — broad grouping
    feature_name: str   # inner key — specific fact name
    value:        str   # the actual information
    metadata:           # id, citations to source episodes
```

**Tags** are predefined by configuration and injected into the system
prompt as allowed groupings (e.g., "Demographic Information",
"Hobbies & Interests", "Financial Profile"). The prompt explicitly
says: *"Do not create new tags which you don't see in the example
profile."*

**Features** (inner keys) are invented by the LLM — it creates
whatever feature names are needed to capture the extracted facts
(e.g., `"name"`, `"home_cook"`, `"seat_type"`).

**Values** contain the actual information. The prompt instructs:
*"Keep only the key details (highest-entropy) in the feature name.
The nuances go in the value field."*

#### Example

For the episode `"I'm planning a dinner party for 8 people next
weekend"`, the LLM extracts:

```json
[
    {"command": "add", "tag": "Hobbies & Interests",
     "feature": "home_cook", "value": "User cooks fancy food"},
    {"command": "add", "tag": "Financial Profile",
     "feature": "upper_class",
     "value": "User entertains guests at dinner parties,
               suggesting affluence."},
    {"command": "add", "tag": "Demographic Information",
     "feature": "young_adult",
     "value": "User is young, possibly still in college"}
]
```

Note how the LLM makes **inferences** — the user never said they're
affluent, but hosting a dinner party for 8 with an elegant menu
suggests it. The prompt explicitly encourages this: *"Not everything
you ought to record will be explicitly stated. Make inferences."*

#### When is `DELETE` generated?

The `DELETE` command is generated by the LLM in two situations:

1. **Explicit contradiction**: When new information contradicts an
   existing feature. The LLM sees the old profile and the new
   episode, and decides to replace:

   ```json
   [
       {"command": "delete", "tag": "Flight Preferences",
        "feature": "seat_type"},
       {"command": "add", "tag": "Flight Preferences",
        "feature": "seat_type",
        "value": "window seats (recently switched from aisle)"}
   ]
   ```

   The prompt says: *"Do not delete anything unless a user asks you
   to"* — meaning `DELETE` only fires for clear contradictions or
   explicit user corrections.

2. **Consolidation** (automatic cleanup): When features per tag
   exceed the threshold (default: 20), a separate consolidation LLM
   call runs. It merges redundant features (e.g., 22 food preferences
   → 8 consolidated entries), deletes originals, and preserves
   combined citations.

`DELETE` is always an LLM decision, never triggered by code
heuristics.

---

### Who adds messages to memory — the user or the agent?

**Both.** MemMachine is a passive storage layer — the application
code must explicitly call `memory.add()` for each piece of content
it wants remembered:

```python
# User's message
memory.add("I prefer aisle seats", role="user", producer="alice")

# Agent's response
memory.add("Noted, I'll book an aisle seat", role="assistant",
           producer="travel_agent")

# System events
memory.add("Flight search initiated", role="system")
```

There is no enforcement that messages alternate between user and
assistant, follow dialog order, or even have timestamps in sequence.
Each `memory.add()` creates exactly one episode with whatever content
is passed. The integrations (LangChain, CrewAI, LangGraph, etc.)
provide adapter code that calls `memory.add()` automatically for both
sides of the conversation.

### Do episodes need to follow dialog order?

No. Episodes are independent facts with timestamps. You can add
anything, in any order, with any timestamp:

```python
# Batch import of old notes
memory.add("User likes sushi", role="system",
           timestamp=datetime(2025, 1, 15))

# Multiple user messages in a row
memory.add("I need a hotel in Tokyo", role="user")
memory.add("Near Shibuya station", role="user")
memory.add("Under $200 per night", role="user")
```

The only ordering applied is sorting by `(timestamp, uid)` when
storing in Neo4j, so search results come back chronologically
regardless of insertion order.

---

### Full semantic memory prompts and pipeline

Semantic memory generation involves three files working together:
a prompt template, an LLM caller, and an ingestion orchestrator.

#### Prompt 1: Feature extraction (`build_update_prompt`)

**File**: `src/memmachine/semantic_memory/util/semantic_prompt_template.py`

This is the system prompt sent to the LLM to extract structured facts
from an episode. It is ~150 lines long and includes:

1. **Role definition**: "Your job is to handle memory extraction for a
   memory system, one which takes the form of a profile recording
   details relevant to the tags below."

2. **Profile structure**: "A profile is a two-level key-value store.
   We call the outer key the *tag*, and the inner key the *feature*.
   Together, a *tag* and a *feature* are associated with one or
   several *value*s."

3. **Construction rules**:
   - Entries should be atomic (a single discrete fact)
   - As short as possible without corrupting meaning
   - "Think of yourself as performing the role of a wide, early layer
     in a neural network, doing 'edge detection' in many places in
     parallel"

4. **Tag list** (injected from configuration):
   ```
   The tags you are looking for include:
     - Demographic Information: Age, location, occupation...
     - Hobbies & Interests: Activities, pastimes...
     - Financial Profile: Income indicators, spending...
     - Communication Style: Tone, formality level...
   ```

5. **Command format** with examples:
   ```json
   [{"command": "add", "tag": "...", "feature": "...", "value": "..."}]
   [{"command": "delete", "tag": "...", "feature": "..."}]
   ```

6. **Example scenarios** showing how to extract from real text:
   - `"Hi! My name is Katara"` → `add name = "Katara"`
   - `"I'm planning a dinner party for 8 people..."` →
     `add home_cook`, `add upper_class` (inferred affluence)
   - `"my boss is totally washed..."` → `add work_superior_frustration`,
     `add summer_job`, `add informal_speech`, `add young_adult`
     (4 features from different angles)

7. **Guidelines**:
   - "Not everything you ought to record will be explicitly stated.
     Make inferences."
   - "Look at the text from as many distinct angles as you can find"
   - "Do not create new tags. However, you can and should create new
     features."
   - "Do not delete anything unless a user asks you to"
   - "Only return `[]` if the query contains absolutely no personal
     information"

#### Prompt 2: Consolidation (`build_consolidation_prompt`)

**File**: same file, second function.

This prompt runs when features per tag exceed the consolidation
threshold (default: 20). It merges redundant features:

- **Role**: "Your job is to perform memory consolidation... minimizing
  interference between memories."
- **Memory life-cycle metaphor**: "raw memory ore → pure memory
  pellets → memory pellets sorted into bins → alloyed memories"
- **Guidelines**:
  - Separate unrelated ideas (minimize interference)
  - Delete redundant information entirely
  - Synchronize similar features (create beneficial interference)
  - Create list features when enough similar examples exist
    (at least three)
  - "The more memories you receive, the more aggressive about
    deletion"
- **Output format**:
  ```json
  {
      "consolidated_memories": [{"tag": "...", "feature": "...",
                                  "value": "..."}],
      "keep_memories": [list of ids to retain]
  }
  ```

#### LLM call assembly (`semantic_llm.py`)

**File**: `src/memmachine/semantic_memory/semantic_llm.py`

Two functions assemble the user prompt and call the LLM:

**`llm_feature_update()`** — for extraction:

```python
user_prompt = (
    "<OLD_PROFILE>\n"
    + json.dumps({"Demographic Info": {"name": "Alice"}})
    + "\n</OLD_PROFILE>\n\n"
    + "<HISTORY>\n"
    + "I'm planning a dinner party for 8 people..."
    + "\n</HISTORY>\n"
)

# Calls: model.generate_parsed_response(
#     system_prompt=update_prompt,      ← the 150-line prompt
#     user_prompt=user_prompt,
#     output_format=_SemanticFeatureUpdateRes  ← Pydantic schema
# )
# Returns: list[SemanticCommand]
```

The existing features are converted to a nested dict via
`_features_to_llm_format()`:

```python
# [SemanticFeature(tag="Diet", feature_name="type", value="vegetarian")]
#  →  {"Diet": {"type": "vegetarian"}}
```

**`llm_consolidate_features()`** — for consolidation:

```python
# Calls: model.generate_parsed_response(
#     system_prompt=consolidate_prompt,
#     user_prompt=json.dumps(features_as_dict),
#     output_format=SemanticConsolidateMemoryRes  ← Pydantic schema
# )
# Returns: SemanticConsolidateMemoryRes(
#     consolidated_memories=[LLMReducedFeature(...)],
#     keep_memories=[list of ids]
# )
```

Both functions use `generate_parsed_response()` (not
`generate_response()`), meaning the LLM output is
**Pydantic-validated** against a strict schema. Invalid JSON or
missing fields cause the response to be rejected.

#### Ingestion orchestrator (`semantic_ingestion.py`)

**File**: `src/memmachine/semantic_memory/semantic_ingestion.py`

The `IngestionService` class connects the pipeline end-to-end:

1. **Fetch uningested episodes** — pulls up to 5 episode IDs from
   the `set_ingested_history` table where `ingested=False`.

2. **Load episode content** — fetches full `Episode` objects from
   `EpisodeStorage` (PostgreSQL).

3. **For each semantic category** — loads existing features for that
   category from PostgreSQL, calls `llm_feature_update()` with
   the episode content.

4. **Apply commands**:
   - `ADD`: generate embedding of the value string via
     `embedder.ingest_embed()`, insert row into `feature` table
     with `(set_id, category, tag, feature, value, embedding)`,
     add citation linking feature to source episode.
   - `DELETE`: build filter expression matching
     `(set_id, category, tag, feature)`, delete matching rows.

5. **Mark as ingested** — update `set_ingested_history` table.

6. **Consolidation check** — if any tag has ≥20 features, call
   `llm_consolidate_features()`, delete old features not in
   `keep_memories`, insert new consolidated features with combined
   citations from all deleted features.

#### Concrete end-to-end example

Episode arrives: `"I'm planning a dinner party for 8 people next
weekend and want to impress my guests with something special."`

**Step 1** — Load existing profile for this set:

```json
{"Demographic Information": {"name": "Alice"}}
```

**Step 2** — Send to LLM:

```
SYSTEM: [150-line extraction prompt with tag definitions and examples]

USER:
<OLD_PROFILE>
{"Demographic Information": {"name": "Alice"}}
</OLD_PROFILE>

<HISTORY>
I'm planning a dinner party for 8 people next weekend and want to
impress my guests with something special. Can you suggest a menu
that's elegant but not too difficult for a home cook to manage?
</HISTORY>
```

**Step 3** — LLM responds (Pydantic-validated):

```json
[
    {"command": "add", "tag": "Hobbies & Interests",
     "feature": "home_cook",
     "value": "User cooks fancy food"},
    {"command": "add", "tag": "Financial Profile",
     "feature": "upper_class",
     "value": "User entertains guests at dinner parties,
               suggesting affluence."}
]
```

**Step 4** — Apply each command:

```
ADD "home_cook":
  → embed("User cooks fancy food") → [0.34, -0.12, ...]
  → INSERT INTO feature (set_id, category, tag, feature, value,
      embedding) VALUES (...)
  → INSERT INTO citations (feature_id, history_id) VALUES (...)

ADD "upper_class":
  → embed("User entertains guests...") → [0.56, 0.23, ...]
  → INSERT INTO feature (...) VALUES (...)
  → INSERT INTO citations (...) VALUES (...)
```

**Step 5** — Mark episode as ingested.

**Step 6** — Check consolidation: "Hobbies & Interests" tag now has
3 features (under threshold of 20) → skip.

---

### How do framework integrations work?

All integrations follow the same pattern: they wrap the
`MemMachineClient` REST client and expose MemMachine's `add()` and
`search()` through whatever interface the target framework expects.
None use the server-side `MemMachine` class directly — they all go
through the HTTP API.

#### Two adapter patterns

**Pattern 1 — Memory Interface** (LangChain, LlamaIndex): The
framework has a built-in `BaseMemory` class. The integration
subclasses it. The framework automatically calls `save_context()` /
`put()` after each turn and `load_memory_variables()` / `get()`
before each turn. The developer never calls `memory.add()` manually.

**Pattern 2 — Tools Interface** (LangGraph, CrewAI, AWS Strands):
The integration exposes `add_memory` and `search_memory` as callable
tools. The LLM agent decides when to store and retrieve — more
autonomous than the memory interface pattern.

#### Integration summary

| Integration | Pattern | Adapter | Who decides when to read/write? |
|-------------|---------|---------|--------------------------------|
| **LangChain** | Memory | `MemMachineMemory(BaseMemory)` | Framework (automatic every turn) |
| **LlamaIndex** | Memory | `MemMachineMemory(BaseMemory)` | Framework (automatic every turn) |
| **LangGraph** | Tools | `MemMachineTools` | Agent (decides autonomously) |
| **CrewAI** | Tools | `AddMemoryTool` / `SearchMemoryTool` | Agent (decides autonomously) |
| **AWS Strands** | Tools | Tool schemas + handlers | Agent (decides autonomously) |
| **Dify/FastGPT/n8n** | REST API | Direct HTTP calls | Platform-dependent |

#### Where the complexity lives

From the integration's perspective, MemMachine is essentially a
**put/get service** behind a REST API. The integrations are thin
wrappers (~50–100 lines of glue code) that translate the framework's
memory interface into two HTTP calls:

```
Framework calls save()  →  POST /api/v2/memories        (put)
Framework calls get()   →  POST /api/v2/memories/search  (query)
```

The integration adapters have zero intelligence — they don't do
summarization, extraction, embedding, or ranking. All of that happens
**server-side**. For example, the LangChain adapter is essentially:

```python
class MemMachineMemory(BaseMemory):
    def save_context(self, inputs, outputs):
        self.memory.add(inputs["input"], role="user")
        self.memory.add(outputs["output"], role="assistant")

    def load_memory_variables(self, inputs):
        results = self.memory.search(inputs["input"])
        return {"history": format(results)}
```

The actual complexity is encapsulated on the server:

| What the client sees | What the server actually does |
|---|---|
| `add(text)` | Persist to SQL, chunk into derivatives, generate embeddings, store nodes+edges in Neo4j, queue for background LLM feature extraction, check STM overflow and maybe run LLM summarization |
| `search(query)` | Embed query, ANN search in Neo4j, graph traversal, rerank (BM25 + vector), context expansion, iterate STM deque, return summary, cosine search on semantic features in pgvector, deduplicate, assemble response |

This design means any framework that can make HTTP calls can integrate
with MemMachine — the integration layer is deliberately simple, and
all the memory science (episodic vs semantic, summarization,
consolidation, graph-based retrieval) is invisible to the client.
