# VANNA.md

A specification of the Vanna 2.0 project, intended to be sufficient to recreate the system in any programming language.

## 1. Project Overview

Vanna is an open-source framework that turns natural-language questions into SQL queries, executes them against a database, and returns answers as streaming UI components (tables, charts, summaries). Vanna 2.0 is restructured around a pluggable, user-aware AI agent.

### Core Functionalities
- **Natural-language → SQL**: An LLM-driven agent generates and runs SQL.
- **Streaming chat UI**: A pre-built `<vanna-chat>` web component connects to a Server-Sent-Events (SSE) endpoint and renders structured components in real time.
- **User-aware execution**: A user identity (id, email, group memberships) flows through the system prompt, tools, and SQL filtering for row-level security.
- **Agent memory**: Stores question/tool-call patterns and free-form text memories, with vector similarity search for retrieval-augmented prompting.
- **Tool ecosystem**: Built-in tools for SQL execution, file I/O, Python execution, and chart generation; custom tools can extend the base `Tool` class.
- **Pluggable LLM providers**: OpenAI, Anthropic, Azure OpenAI, Google Gemini, AWS Bedrock, Mistral, Ollama.
- **Pluggable databases**: PostgreSQL, MySQL, Snowflake, BigQuery, Redshift, SQLite, Oracle, MS SQL, DuckDB, ClickHouse, Hive, Presto.
- **Pluggable vector stores**: ChromaDB, FAISS, Pinecone, Qdrant, Weaviate, Milvus, Marqo, OpenSearch, Azure Search.
- **Server integrations**: FastAPI and Flask route registration for chat endpoints.
- **Extensibility points**: lifecycle hooks, LLM middlewares, error-recovery strategies, tool-context enrichers, LLM context enhancers, conversation filters, observability providers, audit loggers.
- **Enterprise features**: rate limiting per user, audit logs, user permission scoping, configurable visibility (e.g., SQL only shown to admins).

## 2. Possible Flows (high-level)

### Setup / Configuration Flow
- Developer instantiates an LLM service, a tool registry, a user resolver, and an agent-memory backend.
- Tools (e.g., SQL runner, visualizer) are registered with their dependencies (DB connection, file system, chart generator).
- The Agent is constructed with optional hooks, middlewares, conversation store, system-prompt builder, observability provider, audit logger.
- Chat routes are registered onto an existing web framework (FastAPI/Flask).

### Training / Knowledge-ingestion Flow
- Developer or user adds DDL, documentation, or example question-SQL pairs.
- Each entry is embedded and stored in the configured vector store.
- During subsequent queries the most similar training items are retrieved and injected into the LLM prompt.

### Chat / Question-Answering Flow
- The frontend sends an HTTP request (with auth credentials) to the SSE chat endpoint.
- The server resolves the user from the request context (cookies/JWT/headers).
- The agent loads or creates a conversation, applies conversation filters, and builds an enriched system prompt.
- The agent calls the LLM, possibly through middlewares (caching, transformation).
- The LLM emits text and/or tool-call requests; the agent executes tools and feeds results back into the loop.
- Output components (status updates, tables, charts, summaries) are streamed to the frontend as SSE events.
- The conversation and audit log entries are persisted.

### Tool Execution Flow
- Tool args are validated against a Pydantic schema.
- Context enrichers add data (user, file system handles, memory).
- Lifecycle hooks (e.g., quota checks) run before execution.
- The tool runs (e.g., SQL is executed, with row-level filters applied based on user groups).
- Results are returned as `ToolResult` containing UI components.
- On error, the error-recovery strategy can retry or abort.

### Observability / Audit Flow
- Each LLM call, tool invocation, and conversation update emits telemetry.
- The audit logger records per-user query history for compliance.

## 3. Agentic Flow & Tools

### Agentic Loop (high level)
1. Receive user message + resolved user identity.
2. Load conversation history; apply filters.
3. Search agent memory for similar past questions and matching tool patterns; retrieve relevant text memories.
4. Build system prompt: persona + tool schemas + retrieved memory + user context.
5. Call LLM with conversation messages.
6. If the LLM returns tool calls: validate args, run lifecycle pre-hooks, execute the tool, capture UI components and results, send results back to LLM, loop.
7. If the LLM returns a final assistant message: stream it as the closing component.
8. Optionally save the (question, tool, args) pattern back into agent memory.

### Built-in Tools
- **RunSqlTool** — executes SQL via a pluggable `SqlRunner`; returns a DataFrame component plus a CSV artifact.
- **VisualizeDataTool** — reads a saved CSV and produces a Plotly chart component.
- **File-system tools** — `ListFilesTool`, `SearchFilesTool`, `ReadFileTool`, `WriteFileTool` over a pluggable `FileSystem`.
- **Python tools** — `RunPythonFileTool`, `PipInstallTool` for code execution and dependency installation.
- **Agent-memory tools** — save question/tool patterns, save text memories, search similar usage, search text memories, list recent memories.

Custom tools can be added by subclassing the `Tool` base class and registering with the `ToolRegistry`.

## 4. System Architecture

### High-level Layers
- **Frontend layer**: `<vanna-chat>` web component (framework-agnostic) connects to an SSE endpoint and renders streamed UI components.
- **Server layer**: FastAPI or Flask app exposing chat routes; converts HTTP requests into `RequestContext` objects.
- **Agent layer**: Orchestrates LLM calls, tool execution, memory retrieval, lifecycle hooks, observability, and audit logging.
- **Capability layer**: Abstract interfaces — `SqlRunner`, `FileSystem`, `AgentMemory` — implemented by integrations.
- **Integration layer**: Concrete adapters for LLM providers, databases, vector stores, chart libraries.
- **Storage layer**: Conversation store (messages + tool calls), audit log store, vector store for memory/training data.

### Databases Used
- **Operational SQL database** (the user's data warehouse): any of PostgreSQL, MySQL, Snowflake, BigQuery, Redshift, SQLite, Oracle, MS SQL, DuckDB, ClickHouse, Hive, Presto. Accessed via the `SqlRunner` capability.
- **Vector database** (for embeddings of training data and agent memory): any of ChromaDB, FAISS, Pinecone, Qdrant, Weaviate, Milvus, Marqo, OpenSearch, Azure Cognitive Search.
- **Conversation store**: pluggable; default is in-process; can be backed by any persistent store implementing the conversation-store interface.

### Communication
- Frontend ↔ Server: HTTP POST to start a chat, response streamed as SSE events containing UI component payloads.
- Server ↔ LLM: provider HTTPS API calls, optionally wrapped by middlewares.
- Server ↔ SQL DB: native driver connection via `SqlRunner`.
- Server ↔ Vector DB: provider client library.

## 5. Database Structure

### Vector Store Collections
- **Training data** (used to ground the LLM):
  - DDL statements (table/column definitions).
  - Documentation strings (business glossary, data-model notes).
  - Question/SQL example pairs.
  Each item: `{id, type, content, embedding, metadata}`.
- **Agent memory — tool memories**: `{id, question, tool_name, args (json), user_id, success, timestamp, embedding, metadata}`.
- **Agent memory — text memories**: `{id, content, user_id, timestamp, embedding, metadata}`.

### Conversation Store
- **Conversation**: `{id, user (id/email/group_memberships), messages[], created_at, updated_at, metadata}`.
- **Message**: `{role (user|assistant|system|tool), content, timestamp, metadata, tool_calls[], tool_call_id}`.
- **ToolCall**: `{id, name, args, result, error}`.

### Audit Log
- `{timestamp, user_id, conversation_id, action, tool_name, sql, status, latency_ms, metadata}`.

### User Model
- `User`: `{id, email, group_memberships[]}` — group memberships drive permissions and row-level security predicates.

### Operational DB
- Whatever schema the consumer brings; Vanna does not own this. Vanna only reads from it (via SQL) and applies user-scoped filters at query time.

## 6. Questions It Can Answer

Vanna is optimized for analytical questions answerable from one or more SQL queries plus optional charting. Examples:

- **Aggregation / reporting**: "Show Q4 sales by region", "What is total revenue this month vs. last month?"
- **Filtering / lookup**: "List the top 10 customers by lifetime value", "Which orders shipped late last week?"
- **Trend / time-series**: "Plot weekly active users over the last 6 months."
- **Comparisons**: "Compare conversion rates between mobile and web."
- **Distribution**: "What is the distribution of order sizes by category?"
- **Drill-down follow-ups** in the same conversation: "Now break that down by country."
- **Visualizations**: "Make a bar chart of revenue by product line."
- **Metadata questions**: "What tables are available?", "What columns does the orders table have?" (answered from training data / DDL).
- **Permission-scoped questions**: each user only sees rows their group memberships permit.

It is **not** designed to answer questions requiring data outside the connected database, free-form web research, or fine-grained unstructured-document QA (unless extended via custom tools).

---

## Reflection / Accuracy Check

- Project description matches README.md and source layout (Agent, tools, integrations, servers).
- Listed integrations match the directories under `src/vanna/integrations/` (LLM providers, SQL DBs, vector stores, plotly).
- Built-in tools match `src/vanna/tools/` (`run_sql`, `visualize_data`, `file_system`, `python`, `agent_memory`).
- Agentic loop matches the Agent class docstring and its 7 extensibility points (lifecycle, middlewares, recovery, enrichers, enhancer, filters, observability).
- Storage models (Conversation, Message, ToolCall, User) match the source `core/storage/models.py` and `core/user`.
- Database structure aligns with the dual-DB design (operational SQL + vector store) implied by training/memory features.
- Word count is under the 1500-word limit.
