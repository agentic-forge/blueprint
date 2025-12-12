# Tool RAG - Dynamic Tool Selection

## Overview

Tool RAG (Retrieval-Augmented Generation for Tools) is a technique where instead of loading all available tools into the LLM's context, we use semantic search to dynamically select only the relevant tools for each query.

## The Problem

### Context Bloat

Each tool definition consumes tokens:

```
Tool: get_weather
Description: Get current weather for a location...
Parameters:
  - location (string): The city name...
  - units (enum): celsius/fahrenheit...

≈ 50-100 tokens per tool
```

With 50 tools = 2,500-5,000 tokens just for tool definitions.

### Performance Degradation

Research shows tool accuracy **decreases** as tool count increases:

| Tool Count | Success Rate |
|------------|--------------|
| 5 tools    | 95%          |
| 20 tools   | 85%          |
| 50 tools   | 70%          |
| 100+ tools | <60%         |

The model gets "confused" by too many similar options.

### Real-World Scale

- AWS reports customers with **6,000+ tools**
- Enterprise systems may have hundreds of API endpoints
- MCP servers keep adding more capabilities

## The Solution: Tool RAG

### Core Concept

```
┌─────────────────────────────────────────────────────────────────────┐
│                         TOOL RAG FLOW                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌─────────────┐                                                    │
│  │ User Query  │                                                    │
│  │ "Book a     │                                                    │
│  │  flight to  │                                                    │
│  │  Paris"     │                                                    │
│  └──────┬──────┘                                                    │
│         │                                                            │
│         ▼                                                            │
│  ┌─────────────┐      ┌─────────────────────────────────────────┐  │
│  │   Embed     │      │           TOOL REGISTRY                  │  │
│  │   Query     │      │  ┌─────────────────────────────────────┐│  │
│  └──────┬──────┘      │  │ Tool: book_flight                   ││  │
│         │             │  │ Embedding: [0.2, 0.8, 0.1, ...]     ││  │
│         │             │  │ Description: Book airline tickets   ││  │
│         ▼             │  └─────────────────────────────────────┘│  │
│  ┌─────────────┐      │  ┌─────────────────────────────────────┐│  │
│  │  Semantic   │─────>│  │ Tool: get_weather                   ││  │
│  │   Search    │      │  │ Embedding: [0.5, 0.3, 0.7, ...]     ││  │
│  └──────┬──────┘      │  └─────────────────────────────────────┘│  │
│         │             │  ┌─────────────────────────────────────┐│  │
│         │             │  │ Tool: search_hotels                 ││  │
│         │             │  │ Embedding: [0.3, 0.7, 0.2, ...]     ││  │
│         │             │  └─────────────────────────────────────┘│  │
│         │             │              ... 1000s more ...         │  │
│         │             └─────────────────────────────────────────┘  │
│         │                                                            │
│         ▼                                                            │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │  TOP-K RELEVANT TOOLS (k=5)                                  │    │
│  │  1. book_flight (0.95 similarity)                            │    │
│  │  2. search_flights (0.87 similarity)                         │    │
│  │  3. get_airport_info (0.72 similarity)                       │    │
│  │  4. search_hotels (0.65 similarity)  ← might be relevant     │    │
│  │  5. get_flight_status (0.61 similarity)                      │    │
│  └─────────────────────────────────────────────────────────────┘    │
│         │                                                            │
│         ▼                                                            │
│  ┌─────────────┐                                                    │
│  │    LLM      │  Only sees 5 tools instead of 1000+                │
│  │  (with 5    │  → Better accuracy                                 │
│  │   tools)    │  → Fewer tokens                                    │
│  └─────────────┘  → Faster response                                 │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Benefits (from Research)

Red Hat's research shows:

- **3x improvement** in tool invocation accuracy
- **~50% reduction** in prompt token usage
- **Scales to thousands** of tools without degradation

## Architecture

### Component Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                      TOOL RAG SYSTEM                                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐│
│  │                     TOOL REGISTRY                                ││
│  │  - Tool definitions (name, description, schema)                  ││
│  │  - Pre-computed embeddings                                       ││
│  │  - Metadata (source, category, usage stats)                      ││
│  └─────────────────────────────────────────────────────────────────┘│
│                              │                                       │
│                              ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────┐│
│  │                    VECTOR INDEX                                  ││
│  │  - Stores tool embeddings                                        ││
│  │  - Supports fast similarity search                               ││
│  │  - Options: FAISS, Qdrant, Pinecone, ChromaDB                    ││
│  └─────────────────────────────────────────────────────────────────┘│
│                              │                                       │
│                              ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────┐│
│  │                   RETRIEVER                                      ││
│  │  - Embeds incoming queries                                       ││
│  │  - Searches vector index                                         ││
│  │  - Returns top-k tools                                           ││
│  │  - May apply re-ranking or filtering                             ││
│  └─────────────────────────────────────────────────────────────────┘│
│                              │                                       │
│                              ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────┐│
│  │                   TOOL INJECTOR                                  ││
│  │  - Formats selected tools for LLM                                ││
│  │  - Handles protocol translation (MCP, OpenAI, etc.)              ││
│  │  - Integrates with orchestrator                                  ││
│  └─────────────────────────────────────────────────────────────────┘│
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Implementation Approaches

#### Approach 1: Meta-Tool Pattern

A single "tool finder" tool that the LLM can call:

```python
@agent.tool
async def find_and_execute_tool(
    task_description: str,
    ctx: RunContext
) -> str:
    """
    Find and execute the most appropriate tool for the given task.
    Use this when you need to perform an action but aren't sure which tool to use.
    """
    # 1. Embed the task description
    query_embedding = await embed(task_description)

    # 2. Search tool registry
    relevant_tools = await vector_search(
        query_embedding,
        top_k=5
    )

    # 3. Let LLM choose from reduced set
    # This could be a nested call or return options to outer LLM
    selected_tool = await select_best_tool(relevant_tools, task_description)

    # 4. Execute selected tool
    result = await execute_tool(selected_tool, ctx)

    return result
```

**Pros:**
- Works with any LLM without modification
- Single entry point for all tools

**Cons:**
- Adds latency (extra LLM call for selection)
- May miss tools if description doesn't match

#### Approach 2: Dynamic Tool Injection

Inject relevant tools before each LLM call:

```python
class ToolRAGOrchestrator:
    def __init__(self, model, tool_registry: ToolRegistry):
        self.model = model
        self.tool_registry = tool_registry
        self.retriever = ToolRetriever(tool_registry)

    async def run(self, messages: list[Message]) -> str:
        while True:
            # 1. Get the latest user/context for retrieval
            query = self.extract_query(messages)

            # 2. Retrieve relevant tools
            relevant_tools = await self.retriever.search(query, top_k=10)

            # 3. Call LLM with only relevant tools
            response = await self.model.generate(
                messages=messages,
                tools=relevant_tools  # Dynamic, not static!
            )

            if not response.tool_calls:
                return response.content

            # 4. Execute tools, append results
            for tool_call in response.tool_calls:
                result = await self.execute_tool(tool_call)
                messages.append(tool_result_message(tool_call, result))
```

**Pros:**
- More natural - LLM sees tools directly
- No extra selection step

**Cons:**
- Query extraction can be tricky (what to embed?)
- Tool set changes between turns (may confuse model)

#### Approach 3: Hybrid (Recommended)

Combine static "always available" tools with dynamic retrieval:

```python
class HybridToolRAG:
    def __init__(self):
        # Tools always in context
        self.static_tools = [
            "search_tools",      # Meta-tool for explicit search
            "help",              # Get help/documentation
            "clarify",           # Ask user for clarification
        ]

        # Tools retrieved dynamically
        self.dynamic_registry = ToolRegistry(...)

    async def get_tools_for_query(self, query: str) -> list[Tool]:
        # Always include static tools
        tools = [self.get_tool(name) for name in self.static_tools]

        # Add dynamically retrieved tools
        dynamic_tools = await self.retriever.search(query, top_k=7)
        tools.extend(dynamic_tools)

        return tools
```

## Embedding Strategies

### What to Embed

The quality of tool retrieval depends heavily on what we embed:

```python
class ToolEmbeddingStrategy:
    """Different strategies for creating tool embeddings."""

    def description_only(self, tool: Tool) -> str:
        """Just the description - simple but may miss nuance."""
        return tool.description

    def description_plus_params(self, tool: Tool) -> str:
        """Include parameter info for more context."""
        params = ", ".join([
            f"{p.name}: {p.type}"
            for p in tool.parameters
        ])
        return f"{tool.description}\nParameters: {params}"

    def synthetic_queries(self, tool: Tool) -> list[str]:
        """
        Generate example queries this tool would answer.
        Best accuracy but requires more compute.
        """
        # Use LLM to generate example queries
        examples = generate_example_queries(tool)
        # Embed each example, average the vectors
        return examples

    def hierarchical(self, tool: Tool) -> dict:
        """
        Multiple embeddings for different matching strategies.
        """
        return {
            "description": embed(tool.description),
            "name": embed(tool.name),
            "category": embed(tool.category),
            "examples": [embed(ex) for ex in tool.examples]
        }
```

### Embedding Model Selection

| Model | Dimensions | Speed | Quality | Cost |
|-------|------------|-------|---------|------|
| OpenAI text-embedding-3-small | 1536 | Fast | Good | $0.02/1M tokens |
| OpenAI text-embedding-3-large | 3072 | Medium | Better | $0.13/1M tokens |
| Cohere embed-v3 | 1024 | Fast | Good | $0.10/1M tokens |
| Local (all-MiniLM-L6-v2) | 384 | Very Fast | OK | Free |
| Local (BGE-large) | 1024 | Medium | Good | Free |

For Agentic Forge, recommend starting with local embeddings for development, with option to upgrade.

## Query Understanding

### The Query Extraction Problem

What should we embed when searching for tools?

```
User: "I need to check if the Paris flight is on time and then
       book a hotel near the Eiffel Tower"

What to search?
- Option A: Entire message → might retrieve too many tools
- Option B: "check flight status" → misses hotel
- Option C: Break into sub-queries → more accurate but complex
```

### Solution: Query Decomposition

```python
async def extract_tool_queries(message: str) -> list[str]:
    """
    Break a complex message into tool-searchable queries.
    Can use LLM or rule-based approach.
    """
    # Simple approach: Use LLM to decompose
    response = await llm.generate(
        f"""Extract the distinct actions/tasks from this message.
        Return each as a short phrase.

        Message: {message}

        Actions (one per line):"""
    )

    return response.strip().split("\n")

# Example output:
# ["check flight status Paris", "book hotel Eiffel Tower"]
```

### Contextual Retrieval

Consider conversation history, not just current message:

```python
async def contextual_tool_search(
    current_message: str,
    conversation_history: list[Message],
    top_k: int = 10
) -> list[Tool]:
    # Weight recent context more heavily
    context_window = conversation_history[-3:]

    # Combine current query with context
    enriched_query = f"""
    Recent context: {summarize(context_window)}
    Current request: {current_message}
    """

    return await self.retriever.search(enriched_query, top_k)
```

## Caching and Performance

### Embedding Cache

```python
class EmbeddingCache:
    """Cache query embeddings to avoid redundant API calls."""

    def __init__(self, ttl_seconds: int = 3600):
        self.cache = {}  # Or Redis for distributed
        self.ttl = ttl_seconds

    async def get_embedding(self, text: str) -> list[float]:
        cache_key = hash(text)

        if cache_key in self.cache:
            entry = self.cache[cache_key]
            if not entry.expired():
                return entry.embedding

        embedding = await self.embed_model.embed(text)
        self.cache[cache_key] = CacheEntry(embedding, self.ttl)

        return embedding
```

### Pre-computed Tool Embeddings

Tool definitions don't change frequently - compute embeddings at registration:

```python
class ToolRegistry:
    async def register_tool(self, tool: Tool):
        # Compute embedding once at registration
        tool.embedding = await self.embed_tool(tool)

        # Store in vector index
        await self.vector_index.upsert(
            id=tool.name,
            vector=tool.embedding,
            metadata=tool.to_dict()
        )
```

## Integration with Pydantic AI

### Using prepare Callback

Pydantic AI's `prepare` callback enables dynamic tool injection:

```python
from pydantic_ai import Agent, RunContext

agent = Agent('openai:gpt-4o')
tool_rag = ToolRAGSystem()

async def dynamic_tool_selector(
    ctx: RunContext,
    tool_def: ToolDefinition
) -> ToolDefinition | None:
    """
    Called for each tool before each model call.
    Return None to exclude tool, or modified definition to include.
    """
    # Get the current query from context
    query = ctx.messages[-1].content if ctx.messages else ""

    # Check if this tool is relevant
    relevance = await tool_rag.score_relevance(tool_def.name, query)

    if relevance > 0.5:
        return tool_def  # Include this tool
    return None  # Exclude this tool

# Apply to all tools
@agent.tool(prepare=dynamic_tool_selector)
def some_tool(...):
    ...
```

### Custom Tool Provider

For more control, implement a custom tool provider:

```python
class RAGToolProvider:
    """Provides tools dynamically based on query."""

    def __init__(self, registry: ToolRegistry):
        self.registry = registry

    async def get_tools(self, query: str) -> list[Tool]:
        # Retrieve relevant tools
        relevant = await self.registry.search(query, top_k=10)

        # Convert to Pydantic AI tool format
        return [self.to_pydantic_tool(t) for t in relevant]

    def to_pydantic_tool(self, tool: RegistryTool) -> Tool:
        # Create Pydantic AI compatible tool
        ...
```

## Evaluation and Tuning

### Key Metrics

```python
class ToolRAGMetrics:
    def recall_at_k(self, query: str, expected_tools: list[str], k: int) -> float:
        """What % of needed tools were retrieved?"""
        retrieved = self.retriever.search(query, top_k=k)
        retrieved_names = {t.name for t in retrieved}
        expected_set = set(expected_tools)

        return len(retrieved_names & expected_set) / len(expected_set)

    def precision_at_k(self, query: str, expected_tools: list[str], k: int) -> float:
        """What % of retrieved tools were actually needed?"""
        retrieved = self.retriever.search(query, top_k=k)
        retrieved_names = {t.name for t in retrieved}
        expected_set = set(expected_tools)

        return len(retrieved_names & expected_set) / len(retrieved_names)

    def mrr(self, query: str, expected_tool: str) -> float:
        """Mean Reciprocal Rank - how early does the right tool appear?"""
        retrieved = self.retriever.search(query, top_k=20)

        for i, tool in enumerate(retrieved):
            if tool.name == expected_tool:
                return 1.0 / (i + 1)

        return 0.0
```

### Tuning Parameters

| Parameter | Effect | Typical Range |
|-----------|--------|---------------|
| `top_k` | More tools = better recall, worse precision | 5-15 |
| `similarity_threshold` | Filter out low-relevance matches | 0.5-0.8 |
| `embedding_model` | Better model = better matching | See table above |
| `query_expansion` | Add synonyms/related terms | On/Off |

## Open Questions for Agentic Forge

1. **How to handle multi-turn context?**
   - Should tool selection consider conversation history?
   - How to weight recent vs. older context?

2. **Category-based pre-filtering?**
   - Group tools by category, first select category, then search within?
   - Trade-off: faster search vs. cross-category discoveries

3. **Tool versioning?**
   - When tool descriptions change, embeddings need recomputation
   - How to handle backwards compatibility?

4. **Fallback strategy?**
   - What if no tools match above threshold?
   - Show all tools? Ask user? Return error?

## References

- [Tool RAG: The Next Breakthrough in Scalable AI Agents](https://next.redhat.com/2025/11/26/tool-rag-the-next-breakthrough-in-scalable-ai-agents/) - Red Hat Research
- [Dynamic ReAct Paper](https://arxiv.org/html/2509.20386) - Academic foundation
- [AWS Strands SDK - Dynamic Tool Loading](https://builder.aws.com/content/2zeKrP0DJJLqC0Q9jp842IPxLMm/) - Production implementation
- [Pydantic AI Tools Documentation](https://ai.pydantic.dev/tools/) - Framework integration
