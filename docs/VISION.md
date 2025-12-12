# Agentic Forge - Vision & Planning

## Project Overview

**Agentic Forge** is an experimentation platform for building more efficient AI agents. It focuses on reducing context usage, smart tool management, and protocol interoperability.

## Core Problems Being Addressed

1. **Context bloat** - Tool definitions and responses consume significant tokens
2. **Protocol fragmentation** - Multiple formats (MCP, OpenAI, Anthropic, Gemini)
3. **Tool overload** - Too many tools degrade model performance
4. **No unified gateway** - Each MCP server needs separate integration

## Key Innovations to Explore

### 1. TOON Format Integration

**What**: Token-Oriented Object Notation - a leaner alternative to JSON for LLM communication.

**Benefits**:

- 30-60% token reduction for structured data
- 74% accuracy vs JSON's 70% with ~40% fewer tokens
- Human-readable, schema-aware

**Best for**:

- Tool responses (flat/tabular data)
- Agent state/memory
- Logs and events

**Considerations**:

- Less ideal for deeply nested structures
- TypeScript SDK available at github.com/toon-format/toon
- MCP doesn't support natively - need translation layer

**Resources**:

- <https://github.com/toon-format/toon>
- <https://scalevise.com/resources/toon-lightweight-json-for-ai-llm-systems/>

### 2. Fewer, Smarter Tools

**What**: Instead of many specialized tools, create fewer flexible tools that handle multiple scenarios.

**Hypothesis**: Models perform better with fewer, well-designed tools than many narrow ones.

**Approach**:

- Consolidate related tools into parameterized super-tools
- Use tool descriptions that guide flexible usage
- Measure accuracy vs tool count trade-offs

### 3. Tool RAG (Dynamic Tool Selection)

**What**: A meta-tool that searches a tool registry instead of loading all tools into context.

**Benefits**:

- ~50% reduction in prompt length
- 3x improvement in tool invocation accuracy (per Red Hat research)
- Scales to thousands of tools (AWS has agents with 6000+ tools)

**Implementation**:

- Vector embeddings of tool descriptions
- Semantic search to find relevant tools per query
- Dynamic loading of selected tools

**Resources**:

- <https://next.redhat.com/2025/11/26/tool-rag-the-next-breakthrough-in-scalable-ai-agents/>
- <https://arxiv.org/html/2509.20386> (Dynamic ReAct paper)
- <https://builder.aws.com/content/2zeKrP0DJJLqC0Q9jp842IPxLMm/dynamic-tool-loading-in-strands-sdk-enabling-meta-tooling-for-adaptive-ai-agents>

### 4. Protocol Gateway (The "Armory")

**What**: A hybrid MCP gateway that aggregates multiple MCP servers with flexible endpoint patterns.

**Analogy**: Armory is to MCP servers what OpenRouter is to LLMs - one unified interface to many backends.

| | OpenRouter | Armory |
|--|------------|--------|
| **Aggregates** | LLM providers | MCP servers |
| **Protocol** | OpenAI-compatible API | MCP (Streamable HTTP) |
| **Client sees** | One API, many models | One endpoint, many tools |

**Architecture: Hybrid Gateway Pattern**

```
Endpoints:
├── /mcp              → Aggregated (all tools with prefixes like weather__get_forecast)
├── /mcp/weather      → Direct access to weather server
├── /mcp/search       → Direct access to search server
├── /mcp/notes        → Direct access to notes server
└── /.well-known/mcp.json → Discovery metadata (MCP Server Cards)
```

**MCP Transport: Streamable HTTP** (spec 2025-03-26)

- Replaces older HTTP+SSE transport
- Enables remote hosting (not just local stdio)
- Supports stateless servers with optional SSE streaming
- Compatible with HTTP middleware, proxies, load balancers

**MCP Server Strategy**:

| Category | Servers | Notes |
|----------|---------|-------|
| **Use Existing** | Brave Search, GitHub (remote), fetch, filesystem, time | Don't reinvent |
| **Build Custom** | weather (Open-Meteo), uptime checker, notes | Learn FastMCP |
| **Not for MVP** | MCP Registry | Global catalog like PyPI, not needed for self-hosted |

**Future Expansion**:

- Protocol adapters: OpenAI Function Calling, Anthropic Tool Use, Gemini
- Format translation layer (MCP ↔ other formats)

**Existing Solutions to Study**:

- MetaMCP (github.com/metatool-ai/metamcp)
- Microsoft MCP Gateway (github.com/microsoft/mcp-gateway)
- MCPJungle (self-hosted gateway/registry)
- MCP-Bridge (OpenAI <-> MCP)

## Technical Foundation

### Pydantic AI

Selected as the base framework because:

- Model-agnostic (OpenAI, Anthropic, Gemini, etc.)
- Built-in MCP and A2A support
- Type-safe tool definitions with validation
- Active development (v1.24.0, Nov 2025)
- LiteLLM integration for 100+ providers

**Resources**:

- <https://ai.pydantic.dev/>
- <https://github.com/pydantic/pydantic-ai>

## Architecture (Proposed)

```text
+-------------------------------------------------------------+
|                      Agentic Forge                          |
+-------------------------------------------------------------+
|  Format Layer                                               |
|  +- TOON <-> JSON translation                               |
|  +- OpenAI/Anthropic/Gemini format adapters                 |
|  +- MCP protocol support                                    |
+-------------------------------------------------------------+
|  Smart Tool Layer                                           |
|  +- Tool RAG (vector search for tool selection)             |
|  +- Consolidated "smart tools"                              |
|  +- Tool registry with semantic descriptions                |
+-------------------------------------------------------------+
|  Gateway Layer                                              |
|  +- MCP server aggregation                                  |
|  +- Auth/session management                                 |
|  +- Routing & load balancing                                |
+-------------------------------------------------------------+
|  Foundation: Pydantic AI                                    |
|  +- Multi-model abstraction                                 |
|  +- Type-safe tool definitions                              |
|  +- Validation & retry handling                             |
+-------------------------------------------------------------+
```

## Experiments to Run

### Experiment 1: TOON vs JSON Token Usage

- Measure token counts for identical data in both formats
- Test across different data shapes (flat, nested, mixed)
- Measure model accuracy with each format

### Experiment 2: Tool Count vs Accuracy

- Same capabilities with 5, 10, 20, 50 tools
- Measure task completion accuracy
- Measure token usage per task

### Experiment 3: Tool RAG Effectiveness

- Compare static tool loading vs dynamic retrieval
- Measure retrieval accuracy (does it pick the right tools?)
- Measure overall task success rate

### Experiment 4: Format Translation Overhead

- Latency impact of format translation
- Accuracy preservation across formats
- Edge cases and failure modes

## Success Metrics

1. **Token Efficiency**: % reduction in tokens per task
2. **Accuracy**: Task completion rate
3. **Latency**: End-to-end response time
4. **Scalability**: Performance with increasing tool count
5. **Interoperability**: Success rate across different model providers

## Timeline & Milestones

- [ ] Project setup and initial structure
- [ ] TOON integration prototype
- [ ] Tool RAG implementation
- [ ] Protocol gateway MVP
- [ ] Benchmark suite
- [ ] Documentation and examples
- [ ] Open source release

## Open Questions

1. How to handle TOON for deeply nested structures?
2. What's the optimal tool granularity?
3. How to version tool descriptions for Tool RAG consistency?
4. Should format translation be eager or lazy?

## References

### Standards & Protocols

- MCP Spec: <https://modelcontextprotocol.io/specification/2025-06-18>
- MCP Transports (Streamable HTTP): <https://modelcontextprotocol.io/specification/2025-03-26/basic/transports>
- MCP Server Cards (.well-known): <https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1649>
- TOON Spec: <https://github.com/toon-format/toon>

### Research

- Tool RAG: <https://next.redhat.com/2025/11/26/tool-rag-the-next-breakthrough-in-scalable-ai-agents/>
- Dynamic ReAct: <https://arxiv.org/html/2509.20386>
- MCP Gateway patterns: <https://www.truefoundry.com/blog/truefoundry-and-the-mcp-gateway-revolution-insights-from-gartners-2025-report>

### Implementations

- Pydantic AI: <https://ai.pydantic.dev/>
- FastMCP: <https://github.com/jlowin/fastmcp>
- MetaMCP: <https://github.com/metatool-ai/metamcp>
- Microsoft MCP Gateway: <https://github.com/microsoft/mcp-gateway>
- AWS Strands SDK: <https://builder.aws.com/content/2zeKrP0DJJLqC0Q9jp842IPxLMm/>

### Existing MCP Servers (Use, Don't Build)

- MCP Reference Servers: <https://github.com/modelcontextprotocol/servers>
- Brave Search MCP: <https://github.com/brave/brave-search-mcp-server>
- GitHub Remote MCP: <https://github.com/github/github-mcp-server>

### Free APIs for Custom Servers

- Open-Meteo Weather (no API key): <https://open-meteo.com>
- Brave Search API (2,000/month free): <https://brave.com/search/api>
