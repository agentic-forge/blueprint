# Standalone Orchestrator

The Orchestrator is a standalone component that manages the LLM conversation loop, tool execution, and routing decisions. While it can use Pydantic AI internally, it's designed as an independent, embeddable component for larger systems.

## Why a Standalone Orchestrator?

### Pydantic AI's Built-in Orchestrator

Pydantic AI provides orchestration through its `Agent` class:

```python
agent = Agent('openai:gpt-4o', toolsets=[armory])
result = await agent.run("Do something")  # Loop handled internally
```

This works well for simple cases, but has limitations:

1. **Limited routing control**: Can't easily route different queries to different tool sources
2. **Fixed loop behavior**: Hard to inject custom logic mid-loop
3. **Tightly coupled**: Agent owns the conversation, hard to integrate into existing systems
4. **Single model**: One agent = one model (for most operations)

### Standalone Orchestrator Benefits

1. **Rule-based routing**: Route tool calls based on patterns, categories, or custom logic
2. **Multi-model orchestration**: Use different models for different tasks
3. **Embeddable**: Integrate into existing applications, pipelines, or frameworks
4. **Customizable loop**: Inject logic at any point in the execution cycle
5. **Observable**: Full visibility into decisions, timing, costs

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           STANDALONE ORCHESTRATOR                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                         PUBLIC API                                      │ │
│  │  - run(prompt) → Response                                               │ │
│  │  - run_stream(prompt) → AsyncIterator[Event]                            │ │
│  │  - step() → manually advance one loop iteration                         │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                      │                                       │
│                                      ▼                                       │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                      CONVERSATION MANAGER                               │ │
│  │  - Maintains message history                                            │ │
│  │  - Handles context window limits                                        │ │
│  │  - Supports conversation branching/forking                              │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                      │                                       │
│                                      ▼                                       │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                       MODEL ROUTER                                      │ │
│  │  - Selects model based on task/context                                  │ │
│  │  - Supports model fallbacks                                             │ │
│  │  - Handles provider-specific formatting                                 │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                      │                                       │
│                                      ▼                                       │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                      TOOL ROUTER                                        │ │
│  │  - Rule-based routing to MCP servers                                    │ │
│  │  - Pattern matching on tool names                                       │ │
│  │  - Category-based routing                                               │ │
│  │  - Load balancing across backends                                       │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                      │                                       │
│                                      ▼                                       │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                      EXECUTION ENGINE                                   │ │
│  │  - Parallel tool execution                                              │ │
│  │  - Retry logic with backoff                                             │ │
│  │  - Timeout handling                                                     │ │
│  │  - Result transformation (TOON, etc.)                                   │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                      │                                       │
│                                      ▼                                       │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                         HOOKS / MIDDLEWARE                              │ │
│  │  - on_model_request, on_model_response                                  │ │
│  │  - on_tool_call, on_tool_result                                         │ │
│  │  - on_loop_iteration, on_complete                                       │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                    ┌─────────────────┼─────────────────┐
                    │                 │                 │
                    ▼                 ▼                 ▼
             ┌───────────┐     ┌───────────┐     ┌───────────┐
             │   LLM     │     │    Armory    │     │   Other   │
             │ Providers │     │(MCP Server)│    │MCP Servers│
             └───────────┘     └───────────┘     └───────────┘
```

## Core Components

### 1. Conversation Manager

Manages the message history and context:

```python
@dataclass
class Message:
    role: Literal["system", "user", "assistant", "tool"]
    content: str | None
    tool_calls: list[ToolCall] | None = None
    tool_call_id: str | None = None  # For tool results

class ConversationManager:
    """Manages conversation history and context."""

    def __init__(self, max_tokens: int = 128000):
        self.messages: list[Message] = []
        self.max_tokens = max_tokens

    def add_message(self, message: Message):
        self.messages.append(message)
        self._trim_if_needed()

    def fork(self) -> "ConversationManager":
        """Create a branch of the conversation for exploration."""
        new = ConversationManager(self.max_tokens)
        new.messages = self.messages.copy()
        return new

    def get_messages_for_model(self, model: str) -> list[dict]:
        """Format messages for a specific model provider."""
        # Handle provider-specific formatting
        ...

    def _trim_if_needed(self):
        """Remove old messages if context is too long."""
        # Intelligent summarization or truncation
        ...
```

### 2. Model Router

Selects and manages LLM providers:

```python
@dataclass
class ModelConfig:
    provider: str  # "openai", "anthropic", "openrouter", etc.
    model: str
    max_tokens: int = 4096
    temperature: float = 0.7

class ModelRouter:
    """Routes requests to appropriate models."""

    def __init__(self):
        self.models: dict[str, ModelConfig] = {}
        self.rules: list[RoutingRule] = []
        self.default_model: str = "default"

    def add_model(self, name: str, config: ModelConfig):
        self.models[name] = config

    def add_rule(self, rule: RoutingRule):
        """Add a rule for model selection."""
        self.rules.append(rule)

    def select_model(self, context: RoutingContext) -> ModelConfig:
        """Select model based on context and rules."""
        for rule in self.rules:
            if rule.matches(context):
                return self.models[rule.model_name]
        return self.models[self.default_model]

# Example rules
router = ModelRouter()
router.add_model("fast", ModelConfig("openai", "gpt-4o-mini"))
router.add_model("smart", ModelConfig("anthropic", "claude-3-5-sonnet"))
router.add_model("code", ModelConfig("anthropic", "claude-3-5-sonnet"))

router.add_rule(RoutingRule(
    condition=lambda ctx: ctx.estimated_complexity < 3,
    model_name="fast"
))
router.add_rule(RoutingRule(
    condition=lambda ctx: "code" in ctx.detected_intent,
    model_name="code"
))
```

### 3. Tool Router

Routes tool calls to appropriate backends:

```python
@dataclass
class ToolRoute:
    """Defines how to route a tool call."""
    pattern: str  # Glob or regex pattern
    destination: str  # MCP server URL or identifier
    priority: int = 0
    conditions: list[Callable] | None = None

class ToolRouter:
    """Routes tool calls to MCP servers based on rules."""

    def __init__(self):
        self.routes: list[ToolRoute] = []
        self.mcp_clients: dict[str, MCPClient] = {}

    def add_route(self, route: ToolRoute):
        self.routes.append(route)
        self.routes.sort(key=lambda r: -r.priority)

    def add_mcp_server(self, name: str, url: str):
        self.mcp_clients[name] = MCPClient(url)

    def get_destination(self, tool_name: str, context: dict) -> str:
        """Determine where to route a tool call."""
        for route in self.routes:
            if self._matches(route, tool_name, context):
                return route.destination
        raise NoRouteFound(f"No route for tool: {tool_name}")

    async def execute(self, tool_name: str, arguments: dict) -> Any:
        """Route and execute a tool call."""
        destination = self.get_destination(tool_name, arguments)
        client = self.mcp_clients[destination]
        return await client.call_tool(tool_name, arguments)

# Example configuration
tool_router = ToolRouter()

# Route by prefix
tool_router.add_route(ToolRoute(
    pattern="fs_*",
    destination="filesystem_server",
    priority=10
))

# Route by category
tool_router.add_route(ToolRoute(
    pattern="*",
    destination="armory",  # Default to Armory
    priority=0
))

# Conditional routing
tool_router.add_route(ToolRoute(
    pattern="search_*",
    destination="brave_server",
    conditions=[lambda ctx: ctx.get("prefer_web_search", False)],
    priority=5
))
```

### 4. Execution Engine

Handles the actual execution of tool calls:

```python
class ExecutionEngine:
    """Executes tool calls with retry, timeout, and transformation."""

    def __init__(
        self,
        tool_router: ToolRouter,
        max_retries: int = 3,
        timeout: float = 30.0
    ):
        self.tool_router = tool_router
        self.max_retries = max_retries
        self.timeout = timeout
        self.transformers: list[ResultTransformer] = []

    async def execute_tool_calls(
        self,
        tool_calls: list[ToolCall],
        parallel: bool = True
    ) -> list[ToolResult]:
        """Execute multiple tool calls."""
        if parallel:
            results = await asyncio.gather(*[
                self._execute_single(tc) for tc in tool_calls
            ], return_exceptions=True)
        else:
            results = []
            for tc in tool_calls:
                results.append(await self._execute_single(tc))

        return results

    async def _execute_single(self, tool_call: ToolCall) -> ToolResult:
        """Execute a single tool call with retry logic."""
        last_error = None

        for attempt in range(self.max_retries):
            try:
                async with asyncio.timeout(self.timeout):
                    result = await self.tool_router.execute(
                        tool_call.name,
                        tool_call.arguments
                    )

                # Apply transformations (e.g., TOON encoding)
                for transformer in self.transformers:
                    result = await transformer.transform(result)

                return ToolResult(
                    tool_call_id=tool_call.id,
                    content=result,
                    success=True
                )

            except TimeoutError:
                last_error = f"Timeout after {self.timeout}s"
            except Exception as e:
                last_error = str(e)
                await asyncio.sleep(2 ** attempt)  # Exponential backoff

        return ToolResult(
            tool_call_id=tool_call.id,
            content=f"Error: {last_error}",
            success=False
        )
```

### 5. Main Orchestrator Loop

```python
class Orchestrator:
    """Standalone orchestrator for LLM tool-calling loops."""

    def __init__(
        self,
        model_router: ModelRouter,
        tool_router: ToolRouter,
        conversation: ConversationManager | None = None,
        max_iterations: int = 10
    ):
        self.model_router = model_router
        self.tool_router = tool_router
        self.conversation = conversation or ConversationManager()
        self.execution = ExecutionEngine(tool_router)
        self.max_iterations = max_iterations
        self.hooks: dict[str, list[Callable]] = defaultdict(list)

    def on(self, event: str, handler: Callable):
        """Register an event handler."""
        self.hooks[event].append(handler)

    async def _emit(self, event: str, data: Any):
        """Emit an event to all handlers."""
        for handler in self.hooks[event]:
            await handler(data) if asyncio.iscoroutinefunction(handler) else handler(data)

    async def run(self, prompt: str, system_prompt: str | None = None) -> OrchestratorResult:
        """Run the orchestration loop until completion."""

        # Initialize conversation
        if system_prompt:
            self.conversation.add_message(Message(role="system", content=system_prompt))
        self.conversation.add_message(Message(role="user", content=prompt))

        iteration = 0

        while iteration < self.max_iterations:
            iteration += 1
            await self._emit("loop_iteration", {"iteration": iteration})

            # 1. Select model
            context = RoutingContext(
                messages=self.conversation.messages,
                iteration=iteration
            )
            model_config = self.model_router.select_model(context)

            # 2. Get available tools
            tools = await self._get_available_tools()

            # 3. Call LLM
            await self._emit("model_request", {"model": model_config, "tools": tools})

            response = await self._call_model(model_config, tools)

            await self._emit("model_response", {"response": response})

            # 4. Check for completion
            if not response.tool_calls:
                self.conversation.add_message(Message(
                    role="assistant",
                    content=response.content
                ))
                await self._emit("complete", {"response": response})
                return OrchestratorResult(
                    content=response.content,
                    messages=self.conversation.messages,
                    iterations=iteration
                )

            # 5. Execute tool calls
            self.conversation.add_message(Message(
                role="assistant",
                content=response.content,
                tool_calls=response.tool_calls
            ))

            await self._emit("tool_calls", {"calls": response.tool_calls})

            results = await self.execution.execute_tool_calls(response.tool_calls)

            await self._emit("tool_results", {"results": results})

            # 6. Add results to conversation
            for result in results:
                self.conversation.add_message(Message(
                    role="tool",
                    content=result.content,
                    tool_call_id=result.tool_call_id
                ))

        raise MaxIterationsExceeded(f"Exceeded {self.max_iterations} iterations")

    async def _get_available_tools(self) -> list[ToolDefinition]:
        """Get tools from all registered MCP servers."""
        all_tools = []
        for client in self.tool_router.mcp_clients.values():
            tools = await client.list_tools()
            all_tools.extend(tools)
        return all_tools

    async def _call_model(self, config: ModelConfig, tools: list) -> ModelResponse:
        """Call the LLM with the current conversation and tools."""
        # Use Pydantic AI or direct API calls
        # This is where we can leverage Pydantic AI's model abstraction
        ...
```

## Usage Examples

### Basic Usage

```python
from agentic_forge import Orchestrator, ModelRouter, ToolRouter

# Setup
model_router = ModelRouter()
model_router.add_model("default", ModelConfig("openai", "gpt-4o"))

tool_router = ToolRouter()
tool_router.add_mcp_server("armory", "http://localhost:8000/mcp")

orchestrator = Orchestrator(model_router, tool_router)

# Run
result = await orchestrator.run(
    prompt="Search for recent AI news and summarize",
    system_prompt="You are a helpful research assistant."
)

print(result.content)
```

### With Routing Rules

```python
# Model routing based on complexity
model_router.add_model("fast", ModelConfig("openai", "gpt-4o-mini"))
model_router.add_model("smart", ModelConfig("anthropic", "claude-3-5-sonnet"))

model_router.add_rule(RoutingRule(
    condition=lambda ctx: len(ctx.messages) < 5,
    model_name="fast"  # Use fast model for simple conversations
))

# Tool routing based on patterns
tool_router.add_route(ToolRoute(
    pattern="code_*",
    destination="code_execution_server"
))

tool_router.add_route(ToolRoute(
    pattern="db_*",
    destination="database_server"
))
```

### With Hooks for Observability

```python
orchestrator = Orchestrator(model_router, tool_router)

# Log all model calls
@orchestrator.on("model_request")
def log_model_request(data):
    print(f"Calling model: {data['model'].model}")

# Track tool usage
@orchestrator.on("tool_calls")
async def track_tools(data):
    for call in data["calls"]:
        await metrics.increment(f"tool.{call.name}.calls")

# Monitor costs
@orchestrator.on("model_response")
def track_cost(data):
    tokens = data["response"].usage
    cost = calculate_cost(tokens)
    budget_tracker.add(cost)
```

### Embedding in Larger Systems

```python
from fastapi import FastAPI
from agentic_forge import Orchestrator

app = FastAPI()
orchestrator = Orchestrator(...)

@app.post("/chat")
async def chat(request: ChatRequest):
    # Orchestrator is just a component
    result = await orchestrator.run(
        prompt=request.message,
        system_prompt=request.system_prompt
    )

    return {
        "response": result.content,
        "iterations": result.iterations
    }

@app.post("/analyze")
async def analyze(request: AnalyzeRequest):
    # Can configure differently per endpoint
    orchestrator.model_router.default_model = "analysis"

    result = await orchestrator.run(request.data)
    return result
```

## Comparison: Standalone vs Pydantic AI Agent

| Feature | Pydantic AI Agent | Standalone Orchestrator |
|---------|-------------------|-------------------------|
| Setup complexity | Simple | More setup required |
| Routing rules | Limited | Full control |
| Multi-model | One model per agent | Dynamic model selection |
| Hooks/middleware | Limited | Extensive |
| Embeddability | Agent owns loop | Component in your system |
| Observability | Basic | Full visibility |
| Tool sources | Toolsets only | Any MCP + custom routers |

## When to Use Each

### Use Pydantic AI Agent When:
- Building simple agents quickly
- Single model is sufficient
- Tool routing is straightforward
- You don't need deep customization

### Use Standalone Orchestrator When:
- Integrating into existing systems
- Complex routing requirements
- Multi-model orchestration needed
- Fine-grained control over loop behavior
- Building production systems with observability needs

## Integration with Pydantic AI

The Orchestrator can use Pydantic AI internally for model abstraction:

```python
from pydantic_ai.models import OpenAIModel, AnthropicModel

class Orchestrator:
    async def _call_model(self, config: ModelConfig, tools: list) -> ModelResponse:
        # Use Pydantic AI's model classes for provider abstraction
        if config.provider == "openai":
            model = OpenAIModel(config.model)
        elif config.provider == "anthropic":
            model = AnthropicModel(config.model)

        # Format messages and tools using Pydantic AI's helpers
        messages = self.conversation.get_messages_for_model(config.provider)

        # Make the call
        response = await model.request(messages, tools=tools)

        return self._parse_response(response)
```

This gives us the best of both worlds:
- Pydantic AI's model abstraction and format handling
- Our custom orchestration logic and routing

## References

- [Pydantic AI Agents](https://ai.pydantic.dev/agents/)
- [MCP Specification](https://modelcontextprotocol.io/specification/2025-06-18)
- [Tool Calling Documentation](./TOOL_CALLING.md)
- [Armory Architecture](./GYM_ARCHITECTURE.md)
