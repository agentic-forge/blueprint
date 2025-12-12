# Armory Architecture: Protocol Gateway

The Armory is Agentic Forge's protocol gateway - a unified interface that aggregates multiple tool sources and exposes them through a consistent API.

## Core Design Decision: Armory as MCP Server

**Yes, the Armory should expose an MCP interface to orchestrators.**

### Why MCP as the External Interface?

1. **Growing Ecosystem**: MCP is becoming the de facto standard for tool integration
   - Claude Desktop, Cursor, Zed, and other tools natively support MCP
   - Pydantic AI has first-class MCP support via `MCPServerSSE` / `MCPServerStdio`

2. **Rich Protocol**: MCP supports more than just tool calls
   - Tools (function execution)
   - Resources (file/data access)
   - Prompts (reusable prompt templates)
   - Sampling (request LLM completions from server side)

3. **Standardized Transport**: Well-defined transports (see Transport Selection below)

4. **Future-Proof**: As MCP adoption grows, the Armory becomes more valuable

## Transport Selection: Streamable HTTP

The Armory should use **Streamable HTTP** (not the deprecated SSE transport).

### MCP Transport Options

| Transport | Use Case | Status |
|-----------|----------|--------|
| **stdio** | Local subprocess communication | Recommended for local |
| **HTTP+SSE** | Remote, two separate endpoints | **Deprecated** (2024-11-05) |
| **Streamable HTTP** | Remote, single endpoint | **Current** (2025-03-26+) |

### Why Streamable HTTP over SSE?

The old HTTP+SSE approach required two connections:
```
Client ──POST──> /messages     (requests)
Client <──SSE─── /sse          (responses/notifications)
```

Problems:
- Connection drops during long operations = lost responses
- Coordination overhead between two connections
- Poor proxy/load balancer compatibility

Streamable HTTP uses a **single endpoint**:
```
Client ──POST──> /mcp          (requests)
       <─────── JSON or SSE    (server chooses response format)

Client ──GET───> /mcp          (optional: listen for notifications)
       <──SSE─── notifications
```

### Benefits for the Armory

1. **Resumable streams**: `Last-Event-ID` header enables recovery after disconnection
2. **Session management**: `Mcp-Session-Id` header for stateful connections
3. **Infrastructure friendly**: Works with standard HTTP proxies, load balancers
4. **Flexible**: Server chooses JSON or streaming per-response
5. **Backward compatible**: Can detect and support old SSE clients

### Implementation

```python
from mcp.server import Server
from mcp.server.streamable_http import StreamableHTTPServerTransport

# Armory exposes Streamable HTTP
server = Server("armory")
transport = StreamableHTTPServerTransport("/mcp")

# Clients connect to single endpoint
# http://localhost:8000/mcp
```

Pydantic AI's `MCPServerSSE` class supports both old SSE and new Streamable HTTP through auto-detection

## How Interoperability Works

The system achieves format interoperability through two translation layers:

### Layer 1: Tool Request Translation (Pydantic AI + Armory)

Different models output different formats, but we don't care:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         TOOL REQUEST FLOW                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Model outputs (trained format)     Pydantic AI          Armory translates     │
│  ───────────────────────────────    normalizes           to backend format  │
│                                                                              │
│  ┌─────────────────────┐           ┌──────────────┐     ┌──────────────┐   │
│  │ GPT-4:              │           │              │     │              │   │
│  │ tool_calls[].func.. │──┐        │   Internal   │     │  → MCP       │   │
│  └─────────────────────┘  │        │   Schema     │     │  → REST      │   │
│                           ├───────>│   (unified)  │────>│  → OpenAI FC │   │
│  ┌─────────────────────┐  │        │              │     │  → Local     │   │
│  │ Claude:             │──┤        │              │     │              │   │
│  │ tool_use.{name,in.. │  │        └──────────────┘     └──────────────┘   │
│  └─────────────────────┘  │                                                 │
│                           │        Already done by       We add this        │
│  ┌─────────────────────┐  │        Pydantic AI          (Protocol Gateway)  │
│  │ Hermes:             │──┘                                                 │
│  │ <tool_call>...</>   │                                                    │
│  └─────────────────────┘                                                    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Result**: Write once, works with any model → any backend.

### Layer 2: Result Translation (JSON → TOON)

Tool backends return JSON, we translate to TOON for token efficiency:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         TOOL RESULT FLOW                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Backend returns JSON          Armory translates           Goes to LLM context │
│  ─────────────────────         ───────────────          ─────────────────── │
│                                                                              │
│  ┌─────────────────────┐      ┌──────────────┐         ┌──────────────────┐│
│  │ MCP Server:         │      │              │         │                  ││
│  │ [{"name": "John",   │──┐   │   JSON →     │         │ @users [2]       ││
│  │   "email": "j@.."}] │  │   │   TOON       │         │ {name|email}     ││
│  └─────────────────────┘  │   │              │         │ John | j@x.com   ││
│                           ├──>│  (if tabular │────────>│ Jane | j@y.com   ││
│  ┌─────────────────────┐  │   │   data)      │         │                  ││
│  │ REST API:           │──┤   │              │         │ ~40% fewer       ││
│  │ {"temp": 22, ...}   │  │   └──────────────┘         │ tokens!          ││
│  └─────────────────────┘  │                            └──────────────────┘│
│                           │   Simple, low-overhead                          │
│  ┌─────────────────────┐  │   translation                                   │
│  │ Local function:     │──┘                                                 │
│  │ {"result": [...]}   │                                                    │
│  └─────────────────────┘                                                    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Key insight**: We don't need MCP servers to support TOON natively. We intercept their JSON output and translate at the gateway.

### Implementation

```python
class ResultTransformer:
    """Transforms tool results before returning to LLM context."""

    def __init__(self, enable_toon: bool = True):
        self.enable_toon = enable_toon

    def transform(self, result: Any) -> str:
        """Convert result to optimal format for LLM consumption."""
        if not self.enable_toon:
            return json.dumps(result)

        # Check if result is suitable for TOON (tabular/flat data)
        if self._is_tabular(result):
            return toon.encode(result)  # 30-40% token savings

        # Fall back to JSON for nested/complex structures
        return json.dumps(result)

    def _is_tabular(self, data: Any) -> bool:
        """Check if data is a list of uniform objects (TOON's sweet spot)."""
        if not isinstance(data, list) or len(data) == 0:
            return False

        if not all(isinstance(item, dict) for item in data):
            return False

        # Check if all items have the same keys
        keys = set(data[0].keys())
        return all(set(item.keys()) == keys for item in data)
```

### Why This Architecture Works

| Problem | Solution | Who Does It |
|---------|----------|-------------|
| Models output different formats | Normalize to internal schema | Pydantic AI |
| Backends expect different formats | Translate from internal schema | Armory (Protocol Gateway) |
| JSON results waste tokens | Convert to TOON | Armory (Result Transformer) |
| MCP servers don't support TOON | Translate at gateway level | Armory (transparent to backends) |

**No changes needed to**:
- LLM providers (they keep their formats)
- MCP servers (they keep outputting JSON)
- Existing tools (they work as-is)

**We only add**:
- Translation layers at the gateway
- Everything is transparent to both ends

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              ORCHESTRATOR                                    │
│                     (Pydantic AI, Claude Desktop, etc.)                      │
│                                                                              │
│  Sees the Armory as a single MCP server with many tools                        │
└─────────────────────────────────────┬───────────────────────────────────────┘
                                      │
                                      │ MCP Protocol (SSE/Streamable HTTP)
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│                              THE ARMORY                                         │
│                         (MCP Server Interface)                               │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                         MCP Protocol Layer                              │ │
│  │  - tools/list: Aggregates tools from all sources                        │ │
│  │  - tools/call: Routes to appropriate backend                            │ │
│  │  - resources/list, prompts/list: Aggregate other MCP features           │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                      │                                       │
│                                      ▼                                       │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                        TOOL RAG LAYER                                   │ │
│  │  - Optional: Filter tools based on query relevance                      │ │
│  │  - Inject only relevant tools into tools/list responses                 │ │
│  │  - Can be bypassed for full tool listing                                │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                      │                                       │
│                                      ▼                                       │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                       TOOL REGISTRY                                     │ │
│  │  - Stores all tool definitions from all sources                         │ │
│  │  - Maintains embeddings for Tool RAG                                    │ │
│  │  - Tracks tool metadata (source, version, usage stats)                  │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                      │                                       │
│                                      ▼                                       │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                     PROTOCOL ADAPTERS                                   │ │
│  │                                                                         │ │
│  │   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌───────────┐  │ │
│  │   │MCP Adapter  │   │OpenAI FC    │   │Local Python │   │REST API   │  │ │
│  │   │(passthrough)│   │Adapter      │   │Adapter      │   │Adapter    │  │ │
│  │   └──────┬──────┘   └──────┬──────┘   └──────┬──────┘   └─────┬─────┘  │ │
│  │          │                 │                 │                │        │ │
│  └──────────┼─────────────────┼─────────────────┼────────────────┼────────┘ │
│             │                 │                 │                │          │
└─────────────┼─────────────────┼─────────────────┼────────────────┼──────────┘
              │                 │                 │                │
              ▼                 ▼                 ▼                ▼
       ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
       │ MCP Servers  │  │ OpenAI-style │  │ Local Python │  │  REST APIs   │
       │ (filesystem, │  │   Agents     │  │  Functions   │  │  (weather,   │
       │  brave, etc) │  │              │  │              │  │   etc)       │
       └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘
```

## Component Details

### 1. MCP Protocol Layer

The Armory exposes standard MCP endpoints:

```python
class ArmoryMCPServer:
    """The Armory's external MCP interface."""

    async def handle_tools_list(self, request: ToolsListRequest) -> ToolsListResponse:
        """
        Aggregate tools from all registered sources.

        If Tool RAG is enabled and a query context is provided,
        return only relevant tools.
        """
        if self.tool_rag_enabled and request.context:
            tools = await self.tool_rag.search(request.context, top_k=10)
        else:
            tools = await self.registry.list_all_tools()

        return ToolsListResponse(tools=tools)

    async def handle_tools_call(self, request: ToolCallRequest) -> ToolCallResponse:
        """
        Route tool call to appropriate backend.
        """
        # 1. Look up tool in registry
        tool = await self.registry.get_tool(request.name)

        # 2. Get the appropriate adapter
        adapter = self.get_adapter(tool.source_type)

        # 3. Execute via adapter
        result = await adapter.execute(
            tool=tool,
            arguments=request.arguments
        )

        # 4. Optionally transform result (e.g., TOON encoding)
        if self.toon_enabled and self.is_tabular(result):
            result = toon.encode(result)

        return ToolCallResponse(content=result)
```

### 2. Tool Registry

Central store for all tool definitions:

```python
@dataclass
class RegisteredTool:
    """A tool registered with the Armory."""
    name: str
    description: str
    input_schema: dict  # JSON Schema
    source_type: Literal["mcp", "openai_fc", "local", "rest"]
    source_id: str  # Which backend serves this tool
    embedding: list[float] | None  # For Tool RAG
    metadata: dict  # Version, author, usage stats, etc.

class ToolRegistry:
    """Central registry for all tools."""

    async def register_mcp_server(self, server_url: str, prefix: str = ""):
        """
        Connect to MCP server and register its tools.

        Args:
            server_url: MCP server endpoint
            prefix: Optional prefix to avoid name collisions
        """
        async with mcp_client.connect(server_url) as client:
            tools = await client.list_tools()

            for tool in tools:
                registered = RegisteredTool(
                    name=f"{prefix}{tool.name}" if prefix else tool.name,
                    description=tool.description,
                    input_schema=tool.inputSchema,
                    source_type="mcp",
                    source_id=server_url,
                    embedding=await self.embed(tool.description),
                    metadata={"mcp_server": server_url}
                )
                await self.store(registered)

    async def register_local_function(self, func: Callable):
        """Register a local Python function as a tool."""
        schema = generate_schema_from_function(func)
        registered = RegisteredTool(
            name=func.__name__,
            description=func.__doc__ or "",
            input_schema=schema,
            source_type="local",
            source_id=f"local:{func.__module__}.{func.__name__}",
            embedding=await self.embed(func.__doc__ or func.__name__),
            metadata={}
        )
        await self.store(registered)
```

### 3. Protocol Adapters

Each adapter translates between the Armory's internal format and the backend's format:

```python
class ProtocolAdapter(ABC):
    """Base class for protocol adapters."""

    @abstractmethod
    async def list_tools(self) -> list[ToolDefinition]:
        """Get available tools from this source."""
        ...

    @abstractmethod
    async def execute(self, tool: RegisteredTool, arguments: dict) -> Any:
        """Execute a tool call."""
        ...


class MCPAdapter(ProtocolAdapter):
    """Adapter for MCP servers (mostly passthrough)."""

    def __init__(self, server_url: str):
        self.server_url = server_url
        self._client = None

    async def execute(self, tool: RegisteredTool, arguments: dict) -> Any:
        async with self._get_client() as client:
            result = await client.call_tool(tool.name, arguments)
            return result.content


class OpenAIFCAdapter(ProtocolAdapter):
    """
    Adapter for services that expect OpenAI function calling format.
    Useful for integrating with existing OpenAI-based tool servers.
    """

    async def execute(self, tool: RegisteredTool, arguments: dict) -> Any:
        # Translate to OpenAI function call format
        request = {
            "function": {
                "name": tool.name,
                "arguments": json.dumps(arguments)
            }
        }
        response = await self.client.post(self.endpoint, json=request)
        return response.json()["result"]


class LocalAdapter(ProtocolAdapter):
    """Adapter for local Python functions."""

    def __init__(self):
        self.functions: dict[str, Callable] = {}

    def register(self, func: Callable):
        self.functions[func.__name__] = func

    async def execute(self, tool: RegisteredTool, arguments: dict) -> Any:
        func = self.functions[tool.name]

        if asyncio.iscoroutinefunction(func):
            return await func(**arguments)
        else:
            return func(**arguments)
```

### 4. Tool RAG Integration

Optional semantic filtering of tools:

```python
class ArmoryToolRAG:
    """Tool RAG integration for the Armory."""

    def __init__(self, registry: ToolRegistry, embedding_model: str):
        self.registry = registry
        self.embedder = EmbeddingModel(embedding_model)
        self.index = VectorIndex()

    async def search(self, query: str, top_k: int = 10) -> list[ToolDefinition]:
        """Find relevant tools for a query."""
        # 1. Embed the query
        query_embedding = await self.embedder.embed(query)

        # 2. Search the index
        results = await self.index.search(query_embedding, top_k=top_k)

        # 3. Return tool definitions
        return [
            await self.registry.get_tool(r.tool_name)
            for r in results
        ]
```

## Integration with Pydantic AI

The Armory appears to Pydantic AI as a standard MCP server:

```python
from pydantic_ai import Agent
from pydantic_ai.mcp import MCPServerSSE

# Connect to the Armory as an MCP server
armory = MCPServerSSE(
    url="http://localhost:8000/mcp/sse",
    # Tool prefix to identify Armory tools
    tool_prefix="armory_"
)

agent = Agent(
    'openai:gpt-4o',
    toolsets=[armory]
)

async with agent.run_mcp_servers():
    # All tools registered with the Armory are now available
    result = await agent.run("Search for documents and send email summary")
```

### Dynamic Tool Filtering (Tool RAG via MCP)

For Tool RAG, we can extend the MCP protocol or use a meta-tool approach:

```python
# Option A: Meta-tool for explicit tool search
@armory.tool
async def search_tools(query: str, limit: int = 5) -> str:
    """
    Search for relevant tools based on a query.
    Returns tool names and descriptions that match the query.
    """
    tools = await armory.tool_rag.search(query, top_k=limit)
    return format_tool_list(tools)

# Option B: Contextual filtering via MCP extension
# The Armory could support a custom MCP method:
# - armory/tools/search: Returns filtered tools based on context
```

## Configuration

### Armory Configuration File

```yaml
# armory.yaml
server:
  host: "0.0.0.0"
  port: 8000
  transport: "sse"  # or "streamable_http"

tool_rag:
  enabled: true
  embedding_model: "text-embedding-3-small"
  default_top_k: 10

toon:
  enabled: true
  encode_tabular_results: true

sources:
  # MCP servers
  - type: mcp
    url: "http://localhost:3001/sse"
    prefix: "fs_"
    name: "Filesystem"

  - type: mcp
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-brave-search"]
    env:
      BRAVE_API_KEY: "${BRAVE_API_KEY}"
    prefix: "brave_"
    name: "Brave Search"

  # REST APIs
  - type: rest
    base_url: "https://api.weather.com/v1"
    auth:
      type: api_key
      header: "X-API-Key"
      value: "${WEATHER_API_KEY}"
    tools:
      - name: "get_weather"
        endpoint: "/current"
        method: "GET"
        description: "Get current weather for a location"

  # Local functions
  - type: local
    module: "myapp.tools"
    functions:
      - "calculate_metrics"
      - "generate_report"
```

### Loading Configuration

```python
from armory import Armory

armory = Armory.from_config("armory.yaml")
await armory.start()
```

## Request Flow Example

```
1. Orchestrator sends: tools/list
   ┌─────────────────────────────────────────────────────────────┐
   │ Armory receives request                                         │
   │ → Aggregates tools from: 3 MCP servers + 2 REST + 5 local   │
   │ → If Tool RAG enabled: filters to top 10 relevant           │
   │ → Returns unified tool list in MCP format                   │
   └─────────────────────────────────────────────────────────────┘

2. Model decides to call: brave_web_search(query="AI news")
   ┌─────────────────────────────────────────────────────────────┐
   │ Armory receives: tools/call {name: "brave_web_search", ...}    │
   │ → Looks up tool in registry → source_type: "mcp"            │
   │ → Routes to Brave MCP server                                 │
   │ → Receives result                                            │
   │ → Optionally encodes in TOON if tabular                     │
   │ → Returns to orchestrator                                    │
   └─────────────────────────────────────────────────────────────┘

3. Model decides to call: get_weather(city="Paris")
   ┌─────────────────────────────────────────────────────────────┐
   │ Armory receives: tools/call {name: "get_weather", ...}         │
   │ → Looks up tool in registry → source_type: "rest"           │
   │ → REST adapter makes HTTP request to weather API            │
   │ → Transforms response to MCP format                          │
   │ → Returns to orchestrator                                    │
   └─────────────────────────────────────────────────────────────┘
```

## Benefits of This Architecture

### 1. Single Integration Point

Orchestrators only need to support MCP to access all tools:
- No need to implement OpenAI FC, REST, etc.
- Armory handles all protocol translation

### 2. Tool RAG at the Gateway

Filter tools before they reach the orchestrator:
- Reduces context usage in the LLM
- Improves tool selection accuracy
- Transparent to the orchestrator

### 3. Result Transformation

Apply TOON encoding, summarization, etc. at the gateway:
- Consistent token optimization across all tools
- No changes needed in individual tools

### 4. Centralized Management

- Single place to configure all tool sources
- Unified logging, metrics, auth
- Easy to add/remove tools

### 5. Ecosystem Compatibility

- Works with any MCP-compatible client
- Claude Desktop, Cursor, Zed can use the Armory directly
- Pydantic AI integration is trivial

## Open Questions

1. **Tool RAG via MCP**: Should we extend MCP with a custom method for contextual tool filtering, or rely on a meta-tool approach?

2. **Stateful Tools**: How to handle tools that require session state across calls?

3. **Streaming Results**: How to handle tools that stream output (e.g., long-running processes)?

4. **Authentication Passthrough**: How to handle per-user auth for multi-tenant deployments?

5. **Tool Versioning**: How to handle multiple versions of the same tool?

## References

- [MCP Specification](https://modelcontextprotocol.io/specification/2025-06-18)
- [Pydantic AI MCP Client](https://ai.pydantic.dev/mcp/client/)
- [MetaMCP (similar concept)](https://github.com/metatool-ai/metamcp)
- [Microsoft MCP Gateway](https://github.com/microsoft/mcp-gateway)
