# Pydantic AI Internals

Understanding how Pydantic AI handles tool calling internally, and how this informs our architecture decisions.

## The Orchestrator Architecture

Pydantic AI uses **pydantic-graph**, a state machine library, to manage the agent execution loop.

### State Machine Nodes

```
┌─────────────────────────────────────────────────────────────────────┐
│                    PYDANTIC AI AGENT GRAPH                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────────────┐                                               │
│  │  UserPromptNode  │  ← Entry point: receives user input           │
│  └────────┬─────────┘                                               │
│           │                                                          │
│           ▼                                                          │
│  ┌──────────────────┐    ┌─────────────────────────────────────┐   │
│  │ ModelRequestNode │───>│  LLM (OpenAI, Anthropic, etc.)      │   │
│  │                  │<───│  Returns: text OR tool_calls        │   │
│  └────────┬─────────┘    └─────────────────────────────────────┘   │
│           │                                                          │
│           ▼                                                          │
│     ┌─────────────┐                                                 │
│     │ Has tool    │                                                 │
│     │ calls?      │                                                 │
│     └──────┬──────┘                                                 │
│            │                                                         │
│     Yes    │    No                                                  │
│     ┌──────┴──────┐                                                 │
│     ▼             ▼                                                 │
│  ┌──────────┐  ┌──────────┐                                        │
│  │CallTools │  │   End    │  ← Final output                        │
│  │  Node    │  │          │                                        │
│  └────┬─────┘  └──────────┘                                        │
│       │                                                              │
│       │ Execute tools, collect results                              │
│       │                                                              │
│       └──────────────────┐                                          │
│                          │                                          │
│                          ▼                                          │
│              ┌──────────────────┐                                   │
│              │ ModelRequestNode │  ← Loop: send results back        │
│              └──────────────────┘                                   │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### The Run Loop

```python
# Simplified view of what happens inside agent.run()
async def run(self, user_prompt: str) -> AgentResult:
    # 1. Initialize with user prompt
    node = UserPromptNode(user_prompt)
    history = []

    while True:
        # 2. Execute current node
        next_node = await self.graph.next(node)
        history.append(node.result)

        # 3. Check for completion
        if isinstance(next_node, EndNode):
            return AgentResult(
                output=next_node.output,
                all_messages=history
            )

        # 4. Check iteration limits
        if self.request_count >= self.max_requests:
            raise MaxRequestsExceeded()

        if self.tool_call_count >= self.tool_calls_limit:
            raise ToolCallsLimitExceeded()

        node = next_node
```

## Model Abstraction Layer

### The Key Insight

Pydantic AI **normalizes all model interactions** through an internal message format. Each model provider (OpenAI, Anthropic, Gemini) has an adapter that:

1. **Converts outgoing requests** from Pydantic AI's format → provider format
2. **Parses incoming responses** from provider format → Pydantic AI's format

```
┌─────────────────────────────────────────────────────────────────────┐
│                      MODEL ABSTRACTION                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│   Pydantic AI Internal Format (Unified)                             │
│   ┌─────────────────────────────────────────────────────────────┐   │
│   │  ModelRequest                                                │   │
│   │  ├── SystemPromptPart                                        │   │
│   │  ├── UserPromptPart                                          │   │
│   │  └── ToolDefinition[]                                        │   │
│   │                                                              │   │
│   │  ModelResponse                                               │   │
│   │  ├── TextPart (final answer)                                 │   │
│   │  └── ToolCallPart[] (tool requests)                          │   │
│   │                                                              │   │
│   │  ToolReturnPart (tool results back to model)                 │   │
│   └─────────────────────────────────────────────────────────────┘   │
│                              │                                       │
│                              ▼                                       │
│   ┌─────────────────────────────────────────────────────────────┐   │
│   │               Model-Specific Adapters                        │   │
│   ├─────────────────────────────────────────────────────────────┤   │
│   │                                                              │   │
│   │  OpenAIChatModel          AnthropicModel       GeminiModel   │   │
│   │  ┌─────────────┐          ┌─────────────┐     ┌───────────┐ │   │
│   │  │ to_openai() │          │to_anthropic()│    │to_gemini()│ │   │
│   │  │from_openai()│          │from_anthropic│    │from_gemini│ │   │
│   │  └─────────────┘          └─────────────┘     └───────────┘ │   │
│   │                                                              │   │
│   └─────────────────────────────────────────────────────────────┘   │
│                              │                                       │
│                              ▼                                       │
│   ┌─────────────────────────────────────────────────────────────┐   │
│   │              Provider-Specific Formats                       │   │
│   │                                                              │   │
│   │  OpenAI:            Anthropic:           Gemini:            │   │
│   │  tool_calls: [{     tool_use: [{         functionCall: {    │   │
│   │    function: {        name: "...",         name: "...",     │   │
│   │      name: "...",     input: {...}         args: {...}      │   │
│   │      arguments: {}  }]                   }                  │   │
│   │    }                                                        │   │
│   │  }]                                                         │   │
│   └─────────────────────────────────────────────────────────────┘   │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Tool Definition Generation

Pydantic AI automatically generates tool definitions from Python functions:

```python
@agent.tool
def search_database(
    query: str,
    limit: int = 10,
    include_archived: bool = False
) -> list[dict]:
    """
    Search the customer database.

    Args:
        query: The search query string
        limit: Maximum number of results to return
        include_archived: Whether to include archived records
    """
    ...

# Pydantic AI extracts:
# 1. Function name → tool name
# 2. Type hints → JSON Schema types
# 3. Docstring → description + parameter descriptions
# 4. Defaults → schema defaults

# Generates ToolDefinition:
{
    "name": "search_database",
    "description": "Search the customer database.",
    "parameters_json_schema": {
        "type": "object",
        "properties": {
            "query": {"type": "string", "description": "The search query string"},
            "limit": {"type": "integer", "default": 10, "description": "Maximum number of results"},
            "include_archived": {"type": "boolean", "default": false, "description": "Whether to include archived"}
        },
        "required": ["query"]
    }
}
```

### Model Profiles

Different models have different JSON Schema restrictions. Pydantic AI uses **profiles** to handle this:

```python
# Example: Some models don't support 'default' in schemas
# Profile transforms schema before sending to model

class StrictSchemaProfile:
    """For models that need simplified schemas."""

    def transform_schema(self, schema: dict) -> dict:
        # Remove unsupported fields
        schema.pop('default', None)
        schema.pop('examples', None)
        return schema
```

## MCP Integration

### How Pydantic AI Acts as MCP Client

```
┌─────────────────────────────────────────────────────────────────────┐
│                    MCP INTEGRATION                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │                     Pydantic AI Agent                        │    │
│  │  ┌─────────────────────────────────────────────────────────┐│    │
│  │  │                    Toolsets                              ││    │
│  │  │                                                          ││    │
│  │  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ││    │
│  │  │  │ Local Tools  │  │MCPServerStdio│  │ MCPServerSSE │  ││    │
│  │  │  │ (@agent.tool)│  │ (subprocess) │  │   (HTTP)     │  ││    │
│  │  │  └──────────────┘  └──────┬───────┘  └──────┬───────┘  ││    │
│  │  │                           │                  │          ││    │
│  │  └───────────────────────────┼──────────────────┼──────────┘│    │
│  └──────────────────────────────┼──────────────────┼───────────┘    │
│                                 │                  │                 │
│                                 ▼                  ▼                 │
│                    ┌──────────────────┐  ┌──────────────────┐       │
│                    │  MCP Server      │  │  MCP Server      │       │
│                    │  (local process) │  │  (remote HTTP)   │       │
│                    │  e.g., filesystem│  │  e.g., Brave     │       │
│                    └──────────────────┘  └──────────────────┘       │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Toolset Interface

MCP servers implement the `AbstractToolset` interface:

```python
class AbstractToolset(ABC):
    """Interface that all tool sources must implement."""

    @abstractmethod
    async def list_tools(self) -> list[ToolDefinition]:
        """Return all available tools."""
        ...

    @abstractmethod
    async def call_tool(
        self,
        name: str,
        arguments: dict,
        context: RunContext
    ) -> Any:
        """Execute a tool and return result."""
        ...
```

Both local `@agent.tool` functions and MCP servers are unified through this interface.

### MCP Tool Discovery and Execution

```python
# When agent starts, it discovers tools from all toolsets
async with agent.run_mcp_servers():
    # 1. Connect to all MCP servers
    # 2. Call tools/list on each server
    # 3. Convert MCP tool definitions to Pydantic AI ToolDefinition
    # 4. Merge with local @agent.tool definitions

    result = await agent.run("Search for documents about AI")
    # If model calls an MCP tool:
    # 1. Pydantic AI routes to correct MCP server
    # 2. Calls tools/call via MCP protocol
    # 3. Returns result to model
```

## Control Mechanisms

### Iteration Limits

```python
agent = Agent(
    'openai:gpt-4o',
    # Prevent infinite loops
    max_result_retries=3,      # Retries for validation failures
)

# At runtime:
result = await agent.run(
    "Complex task",
    model_settings={
        'max_tokens': 4096,
    },
    # These control the loop:
    # - request_limit: max LLM calls
    # - tool_calls_limit: max successful tool executions
)
```

### Error Handling

```python
@agent.tool
def risky_operation(param: str) -> str:
    try:
        result = do_something(param)
        return result
    except ValueError as e:
        # Option 1: Return error as result (model can retry with different params)
        return f"Error: {e}"

    except FatalError as e:
        # Option 2: Raise ModelRetry to trigger retry with guidance
        raise ModelRetry(f"Operation failed: {e}. Try different parameters.")

    except Exception as e:
        # Option 3: Let it propagate (stops the agent loop)
        raise
```

## Key Takeaways for Agentic Forge

1. **Unified Internal Format**: Pydantic AI proves the value of a normalized message format. Our Protocol Gateway should do the same.

2. **Toolset Abstraction**: The `AbstractToolset` interface elegantly unifies local tools and MCP servers. Our Armory can implement this same interface.

3. **Adapter Pattern**: Model-specific adapters handle format translation. We can apply this to protocol translation (MCP ↔ OpenAI FC ↔ etc.)

4. **State Machine Orchestration**: The graph-based approach provides clear control points for customization (Tool RAG injection, result transformation, etc.)

## References

- [Pydantic AI Tools Documentation](https://ai.pydantic.dev/tools/)
- [Pydantic AI Models Documentation](https://ai.pydantic.dev/models/)
- [Pydantic AI MCP Client](https://ai.pydantic.dev/mcp/client/)
- [Pydantic AI Agents Documentation](https://ai.pydantic.dev/agents/)
