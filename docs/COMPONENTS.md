# Agentic Forge Components

Overview of the major components and how they interact.

## Component Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                                                                                  │
│                              AGENTIC FORGE                                       │
│                                                                                  │
│  ┌────────────────────────────────────────────────────────────────────────────┐ │
│  │                           ORCHESTRATOR                                      │ │
│  │  Standalone component managing the LLM conversation loop                    │ │
│  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐      │ │
│  │  │ Conversation │ │    Model     │ │     Tool     │ │   Execution  │      │ │
│  │  │   Manager    │ │    Router    │ │    Router    │ │    Engine    │      │ │
│  │  └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘      │ │
│  └─────────────────────────────────────────┬──────────────────────────────────┘ │
│                                            │                                     │
│                          MCP Protocol      │                                     │
│                                            ▼                                     │
│  ┌────────────────────────────────────────────────────────────────────────────┐ │
│  │                              GYM                                            │ │
│  │  Protocol Gateway exposing unified MCP interface                            │ │
│  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐      │ │
│  │  │     MCP      │ │     Tool     │ │   Protocol   │ │    Result    │      │ │
│  │  │   Server     │ │   Registry   │ │   Adapters   │ │ Transformer  │      │ │
│  │  │  Interface   │ │              │ │              │ │  (JSON→TOON) │      │ │
│  │  └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘      │ │
│  │                          │                                                  │ │
│  │                          ▼                                                  │ │
│  │                   ┌──────────────┐                                          │ │
│  │                   │   TOOL RAG   │                                          │ │
│  │                   │  (optional)  │                                          │ │
│  │                   └──────────────┘                                          │ │
│  └─────────────────────────────────────────┬──────────────────────────────────┘ │
│                                            │                                     │
│                    Protocol Translation    │                                     │
│                                            ▼                                     │
│  ┌────────────────────────────────────────────────────────────────────────────┐ │
│  │                           BACKENDS                                          │ │
│  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐      │ │
│  │  │ MCP Servers  │ │  REST APIs   │ │    Local     │ │  OpenAI FC   │      │ │
│  │  │ (filesystem, │ │  (weather,   │ │  Functions   │ │   Services   │      │ │
│  │  │  brave, etc) │ │   etc)       │ │              │ │              │      │ │
│  │  └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘      │ │
│  └────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## Components Summary

| Component | Purpose | Key Features |
|-----------|---------|--------------|
| **Orchestrator** | Manages LLM loop | Model routing, tool routing, hooks, embeddable |
| **Armory** | Protocol gateway | MCP interface, aggregates tools, format translation |
| **Tool RAG** | Dynamic tool selection | Semantic search, reduces context, improves accuracy |
| **Result Transformer** | Token optimization | JSON→TOON translation for tool results |
| **Protocol Adapters** | Backend translation | MCP, REST, OpenAI FC, Local functions |
| **Tool Registry** | Central tool store | Definitions, embeddings, metadata |

---

## 1. Orchestrator

**Purpose**: Standalone component managing the LLM conversation loop with advanced routing and observability.

**Location**: `blueprint/docs/ORCHESTRATOR.md`

### Sub-components

| Sub-component | Responsibility |
|---------------|----------------|
| **Conversation Manager** | Message history, context limits, forking |
| **Model Router** | Rule-based model selection (fast vs smart, etc.) |
| **Tool Router** | Rule-based routing to MCP servers/backends |
| **Execution Engine** | Parallel execution, retries, timeouts |
| **Hooks** | Middleware for observability and customization |

### Key Interfaces

```python
# Main entry point
result = await orchestrator.run(
    prompt="Search and summarize",
    system_prompt="You are a research assistant"
)

# Hooks for observability
@orchestrator.on("tool_calls")
async def log_tools(data):
    await metrics.track(data)

# Model routing rules
orchestrator.model_router.add_rule(
    condition=lambda ctx: ctx.complexity > 5,
    model_name="smart"
)

# Tool routing rules
orchestrator.tool_router.add_route(
    pattern="db_*",
    destination="database_server"
)
```

### Dependencies

- Can use **Pydantic AI** internally for model abstraction
- Connects to **Armory** via MCP protocol

---

## 2. Armory (Protocol Gateway)

**Purpose**: Unified MCP interface that aggregates multiple tool sources and handles protocol translation.

**Location**: `blueprint/docs/ARMORY.md`

### Sub-components

| Sub-component | Responsibility |
|---------------|----------------|
| **MCP Server Interface** | Exposes tools/list, tools/call via Streamable HTTP |
| **Tool Registry** | Stores all tool definitions with embeddings |
| **Protocol Adapters** | Translates to MCP, REST, OpenAI FC, local |
| **Result Transformer** | JSON→TOON conversion for token optimization |

### Key Interfaces

```python
# Start the Armory
armory = Armory.from_config("armory.yaml")
await armory.start()  # Exposes MCP endpoint at /mcp

# Register tool sources
await armory.register_mcp_server("http://localhost:3001/mcp", prefix="fs_")
await armory.register_rest_api("https://api.weather.com", tools=[...])
await armory.register_local_function(my_function)

# Orchestrator connects as MCP client
orchestrator.tool_router.add_mcp_server("armory", "http://localhost:8000/mcp")
```

### Dependencies

- Uses **Tool RAG** for semantic tool filtering (optional)
- Uses **Result Transformer** for TOON conversion
- Connects to **backends** via Protocol Adapters

---

## 3. Tool RAG

**Purpose**: Dynamic tool selection using semantic search to reduce context and improve accuracy.

**Location**: `blueprint/docs/TOOL_RAG.md`

### Sub-components

| Sub-component | Responsibility |
|---------------|----------------|
| **Embedding Model** | Converts queries and tool descriptions to vectors |
| **Vector Index** | Stores and searches tool embeddings (FAISS, etc.) |
| **Retriever** | Searches index, returns top-k relevant tools |
| **Query Processor** | Extracts/decomposes queries for search |

### Key Interfaces

```python
# Initialize Tool RAG
tool_rag = ToolRAG(
    embedding_model="text-embedding-3-small",
    index=FAISSIndex()
)

# Register tools
await tool_rag.index_tool(tool_definition)

# Search for relevant tools
relevant_tools = await tool_rag.search(
    query="book a flight to Paris",
    top_k=10
)
```

### Integration Points

- **Armory** calls Tool RAG before returning tools/list
- Can also be used as a **meta-tool** the model calls explicitly

---

## 4. Result Transformer (JSON → TOON)

**Purpose**: Converts JSON tool results to TOON format for token efficiency.

**Location**: Part of Armory, detailed in `blueprint/docs/ARMORY.md`

### Key Logic

```python
class ResultTransformer:
    def transform(self, result: Any) -> str:
        # TOON for tabular data (30-40% savings)
        if self._is_tabular(result):
            return toon.encode(result)

        # JSON for complex nested structures
        return json.dumps(result)

    def _is_tabular(self, data: Any) -> bool:
        """List of uniform objects = TOON candidate."""
        if not isinstance(data, list):
            return False
        if not all(isinstance(item, dict) for item in data):
            return False
        keys = set(data[0].keys())
        return all(set(item.keys()) == keys for item in data)
```

### When TOON is Used

| Data Shape | Format Used | Why |
|------------|-------------|-----|
| List of uniform objects | TOON | 30-40% token savings |
| Deeply nested structures | JSON | TOON not efficient for nesting |
| Single object | JSON | No benefit from TOON |
| Mixed/irregular lists | JSON | TOON needs uniformity |

---

## 5. Protocol Adapters

**Purpose**: Translate between Armory's internal format and various backend protocols.

### Adapter Types

| Adapter | Backend Type | Translation |
|---------|--------------|-------------|
| **MCPAdapter** | MCP Servers | Mostly passthrough |
| **RESTAdapter** | REST APIs | HTTP methods, auth headers |
| **OpenAIFCAdapter** | OpenAI FC services | OpenAI function format |
| **LocalAdapter** | Python functions | Direct invocation |

### Key Interface

```python
class ProtocolAdapter(ABC):
    @abstractmethod
    async def list_tools(self) -> list[ToolDefinition]:
        """Get available tools."""
        ...

    @abstractmethod
    async def execute(self, tool_name: str, arguments: dict) -> Any:
        """Execute a tool call."""
        ...
```

---

## Data Flow

### Complete Request/Response Cycle

```
1. USER PROMPT
   "Find customers named John and email them"
        │
        ▼
2. ORCHESTRATOR
   ├── Model Router: selects GPT-4 (complex task)
   ├── Sends to LLM with tool definitions
   └── LLM returns: tool_call("search_customers", {name: "John"})
        │
        ▼
3. GYM (receives tool call via MCP)
   ├── Tool RAG: confirms search_customers is relevant
   ├── Protocol Adapter: routes to database MCP server
   └── Backend executes, returns JSON
        │
        ▼
4. RESULT TRANSFORMER
   ├── Detects: list of uniform objects (tabular)
   └── Converts: JSON → TOON (saves 40% tokens)
        │
        ▼
5. BACK TO ORCHESTRATOR
   ├── Adds TOON result to conversation
   ├── LLM sees result, requests next tool
   └── Loop continues...
        │
        ▼
6. FINAL RESPONSE
   "I found 3 customers named John and sent them emails."
```

---

## Configuration

### Armory Configuration (armory.yaml)

```yaml
server:
  host: "0.0.0.0"
  port: 8000
  transport: "streamable_http"

tool_rag:
  enabled: true
  embedding_model: "text-embedding-3-small"
  default_top_k: 10

result_transformer:
  toon_enabled: true
  toon_for_tabular: true

sources:
  - type: mcp
    url: "http://localhost:3001/mcp"
    prefix: "fs_"

  - type: rest
    base_url: "https://api.weather.com"
    tools:
      - name: "get_weather"
        endpoint: "/current"
```

### Orchestrator Configuration

```python
orchestrator = Orchestrator(
    model_router=ModelRouter(
        models={
            "fast": ModelConfig("openai", "gpt-4o-mini"),
            "smart": ModelConfig("anthropic", "claude-3-5-sonnet"),
        },
        default="fast"
    ),
    tool_router=ToolRouter(
        mcp_servers={"armory": "http://localhost:8000/mcp"},
        routes=[
            ToolRoute(pattern="*", destination="armory")
        ]
    ),
    max_iterations=10
)
```

---

## Implementation Priority

Suggested order for building components:

| Priority | Component | Rationale |
|----------|-----------|-----------|
| 1 | **Armory (basic)** | Core gateway, enables testing |
| 2 | **Result Transformer** | Quick win for token savings |
| 3 | **Orchestrator (basic)** | Enables end-to-end testing |
| 4 | **Tool RAG** | Adds intelligence to tool selection |
| 5 | **Advanced routing** | Model/tool routing rules |
| 6 | **Hooks/observability** | Production readiness |

---

## Related Documentation

- [VISION.md](./VISION.md) - Project overview and goals
- [TOOL_CALLING.md](./TOOL_CALLING.md) - How tool calling works
- [TOOL_RAG.md](./TOOL_RAG.md) - Dynamic tool selection details
- [ORCHESTRATOR.md](./ORCHESTRATOR.md) - Standalone orchestrator design
- [ARMORY.md](./ARMORY.md) - Protocol gateway details
- [PYDANTIC_AI_INTERNALS.md](./PYDANTIC_AI_INTERNALS.md) - How Pydantic AI works
- [OTHER_IDEAS.md](./OTHER_IDEAS.md) - Future explorations
