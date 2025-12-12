# Tool Calling Deep Dive

## Overview

Tool calling (also called "function calling") is the mechanism by which LLMs interact with external systems. This document explains the mechanics, the orchestrator pattern, and considerations for Agentic Forge.

## How Tool Calling Actually Works

### The Fundamental Truth

**LLMs don't execute anything.** They only output text. Tool calling is an illusion created by:

1. **Fine-tuning** the model to recognize tool definitions and output structured requests
2. **Orchestration logic** that parses outputs and executes actual code
3. **Context injection** that feeds results back to the model

```
┌─────────────────────────────────────────────────────────────────────┐
│                        THE TOOL CALLING LOOP                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────────┐    Tool Definitions    ┌──────────────────────┐   │
│  │              │ ───────────────────────>│                      │   │
│  │    User      │    User Message         │        LLM           │   │
│  │   Request    │ ───────────────────────>│   (Fine-tuned for    │   │
│  │              │                         │    tool calling)     │   │
│  └──────────────┘                         └──────────┬───────────┘   │
│                                                      │               │
│                                           Outputs structured         │
│                                           tool request (JSON)        │
│                                                      │               │
│                                                      ▼               │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                      ORCHESTRATOR                              │  │
│  │  1. Parse tool call from response                              │  │
│  │  2. Validate arguments against schema                          │  │
│  │  3. Route to correct tool implementation                       │  │
│  │  4. Execute tool (local function, API, MCP server, etc.)       │  │
│  │  5. Format result into expected message format                 │  │
│  │  6. Append to conversation context                             │  │
│  │  7. Call LLM again with updated context                        │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                            │                                         │
│                            │ Loop until LLM returns                  │
│                            │ final text (no tool calls)              │
│                            ▼                                         │
│                    ┌──────────────┐                                  │
│                    │   Response   │                                  │
│                    │   to User    │                                  │
│                    └──────────────┘                                  │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### How Models "Know" to Output Tool Requests

This is a critical distinction: **Tool calling is not a system prompt trick. It's baked into the model through fine-tuning.**

#### The Training Process

1. **Base model training**: The foundation model learns language patterns
2. **Instruction fine-tuning**: Model learns to follow instructions
3. **Tool calling fine-tuning**: Model is trained on thousands of examples where:
   - Input: User message + tool definitions in a specific format
   - Output: Properly formatted tool call JSON

#### What the Model Actually Learns

```
Training Example:
─────────────────
Input:
  System: You have access to the following tools:
  - get_weather(location: string): Get weather for a location

  User: What's the weather in Paris?

Expected Output:
  {"tool_calls": [{"function": {"name": "get_weather", "arguments": {"location": "Paris"}}}]}
```

The model learns:
- The **syntax** of tool definitions
- When tool calls are **appropriate** vs just answering
- How to **extract parameters** from natural language
- The **exact output format** required

#### Why This Matters

- The model must be **specifically fine-tuned** for tool calling
- Different providers use **different training formats**
- A model without this fine-tuning will just output text, not structured tool calls

### Why OpenRouter Sometimes Doesn't Support Tool Calling

This is a common point of confusion. There are several reasons:

#### 1. API Format Translation Issues

OpenRouter acts as a proxy, translating between formats:

```
Your Request (OpenAI format) → OpenRouter → Provider's Native Format
                                    ↓
                              Translation layer may
                              lose tool calling support
```

Some providers' tool calling formats don't map cleanly to OpenAI's format.

#### 2. Endpoint Differences

Many providers expose **multiple endpoints**:

| Endpoint Type | Tool Calling | Example |
|--------------|--------------|---------|
| Chat Completion | Yes | `/v1/chat/completions` |
| Text Completion | No | `/v1/completions` |
| Base Model | No | Raw model without instruction tuning |

OpenRouter might route to a different endpoint than the provider's direct API.

#### 3. Model Version Differences

The same "model name" might refer to different checkpoints:

```
"llama-3.1-70b" on OpenRouter → Might be base model
"llama-3.1-70b" on Together.ai → Might be instruction-tuned + tool-trained
```

#### 4. Provider-Specific Tool Formats

Each provider has their own format:

**OpenAI:**
```json
{
  "tools": [{
    "type": "function",
    "function": {
      "name": "get_weather",
      "description": "Get weather",
      "parameters": { "type": "object", "properties": {...} }
    }
  }]
}
```

**Anthropic:**
```json
{
  "tools": [{
    "name": "get_weather",
    "description": "Get weather",
    "input_schema": { "type": "object", "properties": {...} }
  }]
}
```

**Google Gemini:**
```json
{
  "tools": [{
    "function_declarations": [{
      "name": "get_weather",
      "description": "Get weather",
      "parameters": { "type": "object", "properties": {...} }
    }]
  }]
}
```

OpenRouter must translate all of these, which isn't always possible.

## The Orchestrator Component

### Core Responsibilities

```python
class Orchestrator:
    """
    The orchestrator manages the tool calling loop.
    Pydantic AI provides this, but understanding it is crucial.
    """

    def __init__(self, model, tools: list[Tool]):
        self.model = model
        self.tool_registry = {t.name: t for t in tools}

    async def run(self, messages: list[Message]) -> str:
        while True:
            # 1. Call LLM with current context
            response = await self.model.generate(
                messages=messages,
                tools=self.get_tool_definitions()
            )

            # 2. Check if response contains tool calls
            if not response.tool_calls:
                return response.content  # Final answer

            # 3. Execute each tool call
            for tool_call in response.tool_calls:
                result = await self.execute_tool(tool_call)

                # 4. Append tool result to context
                messages.append({
                    "role": "tool",
                    "tool_call_id": tool_call.id,
                    "content": result
                })

            # 5. Loop continues - LLM will see tool results

    async def execute_tool(self, tool_call: ToolCall) -> str:
        tool = self.tool_registry.get(tool_call.name)
        if not tool:
            return f"Error: Unknown tool {tool_call.name}"

        try:
            # Validate arguments
            validated_args = tool.schema.validate(tool_call.arguments)
            # Execute
            result = await tool.execute(**validated_args)
            return self.format_result(result)
        except ValidationError as e:
            return f"Error: Invalid arguments - {e}"
```

### Key Design Decisions

#### 1. Error Handling Strategy

How should tool errors be communicated back to the LLM?

```python
# Option A: Return error as tool result (recommended)
# LLM can learn from error and retry
return {"status": "error", "message": "City not found"}

# Option B: Raise exception
# Breaks the loop, user sees error
raise ToolExecutionError("City not found")

# Option C: Return empty/null
# LLM might get confused
return None
```

#### 2. Parallel vs Sequential Execution

```python
# Some models request multiple tools at once
response.tool_calls = [
    {"name": "get_weather", "args": {"city": "Paris"}},
    {"name": "get_weather", "args": {"city": "London"}},
]

# Execute in parallel when tools are independent
results = await asyncio.gather(*[
    self.execute_tool(tc) for tc in response.tool_calls
])
```

#### 3. Max Iterations / Loop Protection

```python
MAX_TOOL_ITERATIONS = 10

for i in range(MAX_TOOL_ITERATIONS):
    response = await self.model.generate(...)
    if not response.tool_calls:
        return response.content
    # ... execute tools

raise MaxIterationsExceeded("Agent stuck in tool loop")
```

### How Pydantic AI Handles This

Pydantic AI abstracts the orchestrator:

```python
from pydantic_ai import Agent

agent = Agent('openai:gpt-4o')

@agent.tool
def get_weather(city: str) -> str:
    """Get current weather for a city."""
    return f"Weather in {city}: 22°C, sunny"

# The entire loop is handled internally
result = await agent.run("What's the weather in Paris?")
```

Under the hood, Pydantic AI:
1. Converts `@agent.tool` decorators to tool definitions
2. Handles response parsing for each model provider
3. Manages the execution loop
4. Formats results back into context

## Tool Definition Formats

### JSON Schema (Standard)

Most providers use JSON Schema for parameter definitions:

```json
{
  "name": "search_database",
  "description": "Search the customer database",
  "parameters": {
    "type": "object",
    "properties": {
      "query": {
        "type": "string",
        "description": "Search query"
      },
      "limit": {
        "type": "integer",
        "description": "Max results",
        "default": 10
      }
    },
    "required": ["query"]
  }
}
```

### Pydantic to JSON Schema

This is where Pydantic shines:

```python
from pydantic import BaseModel, Field

class SearchParams(BaseModel):
    query: str = Field(description="Search query")
    limit: int = Field(default=10, description="Max results")

# Automatically generates JSON Schema
schema = SearchParams.model_json_schema()
# {
#   "type": "object",
#   "properties": {
#     "query": {"type": "string", "description": "Search query"},
#     "limit": {"type": "integer", "default": 10, "description": "Max results"}
#   },
#   "required": ["query"]
# }
```

## Agentic Forge Integration Points

### Where Custom Logic is Needed

```
┌─────────────────────────────────────────────────────────────────────┐
│                    AGENTIC FORGE CUSTOMIZATIONS                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  1. BEFORE LLM Call (Tool Injection)                                │
│     ├── Tool RAG: Select relevant tools based on query              │
│     └── Dynamic tool loading from registry                          │
│                                                                      │
│  2. TOOL DEFINITION FORMAT                                          │
│     ├── Protocol Gateway: Translate between formats                 │
│     └── TOON for tool schemas? (See considerations below)           │
│                                                                      │
│  3. TOOL RESULT FORMAT                                              │
│     ├── TOON serialization for compact results                      │
│     └── Result summarization for large outputs                      │
│                                                                      │
│  4. TOOL EXECUTION                                                  │
│     ├── MCP server routing                                          │
│     └── Unified execution layer                                     │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Model Training: One Format Per Model

**Models are trained on ONE specific tool calling format**, not all formats:

| Provider | Format | Unique Characteristics |
|----------|--------|------------------------|
| OpenAI | `tool_calls[].function.{name, arguments}` | Arguments as JSON string |
| Anthropic | `tool_use.{name, input}` | Input as object directly |
| Google Gemini | `functionCall.{name, args}` | Different field names |
| Hermes (Open Source) | ChatML with `<tool_call>` tags | XML-like wrapping |
| Mistral Instruct | Mistral-specific format | Different again |

#### Why This Matters

The model **outputs** in the format it was trained on. You cannot ask GPT-4 to output Anthropic's format - it wasn't trained on that.

This is why:
1. **Pydantic AI's model abstraction** normalizes responses internally
2. **Our Protocol Gateway** translates between formats
3. **OpenRouter** must do format translation (and sometimes fails)

#### Open Source: Depends on Fine-Tuning

For Llama, Mistral, etc., the format depends on WHO fine-tuned it:

```
Base Llama 3 → No tool calling
                  │
    ┌─────────────┼─────────────┐
    ▼             ▼             ▼
Meta's         Hermes 2       Fireworks
Instruct       Pro            Fine-tune
(Meta format)  (ChatML)       (OpenAI-compat)
```

Same base model, different tool calling formats.

### TOON for Tool Requests?

**Short answer: Probably not for tool definitions, yes for tool results.**

#### Why NOT for Tool Definitions/Requests

1. **Model Training**: Models are fine-tuned on JSON tool definitions. Using TOON would require custom fine-tuning

2. **Schema Complexity**: Tool definitions have nested structures (JSON Schema), which TOON doesn't handle well

3. **Standard Compliance**: Providers expect specific formats; deviating breaks compatibility

#### Why YES for Tool Results (Even Without Training)

**Key insight**: There's a difference between:
- Model **outputting** a format (needs training)
- Model **reading/understanding** a format (just text comprehension)

TOON in tool results works because:

1. **It's just text**: LLMs read and understand all kinds of text formats
2. **Similar to Markdown tables**: Models are trained on tons of Markdown
3. **Less noise than JSON**: Fewer brackets, quotes, and punctuation to parse
4. **Explicit structure helps**: `[N]` and `{fields}` declarations aid comprehension

**Research supports this** - TOON benchmarks show:
- 73.9% accuracy vs JSON's 69.7% (TOON is *easier* to understand)
- 39.6% fewer tokens

```python
# Tool returns TOON - model reads it easily
@agent.tool
def search_customers(query: str) -> str:
    results = db.search(query)

    # JSON (verbose, noisy)
    # [{"name": "John", "email": "john@x.com", "status": "active"}, ...]

    # TOON (clean, model-friendly)
    return toon.encode(results)
    # @customer [2] {name|email|status}
    # John | john@x.com | active
    # Jane | jane@x.com | pending
```

The flow:
```
Model OUTPUTS tool call → JSON (trained format)
Tool executes, RETURNS → TOON (we encode)
Model READS result → Works fine (it's readable text)
Model OUTPUTS response → Natural language
```

Token savings compound over multiple tool calls in a conversation.

## Message Flow Example

Complete example showing the entire flow:

```
User: "What's the weather in Paris and should I bring an umbrella?"

─────────────────────────────────────────────────────────────────────
Message 1 → LLM:
{
  "messages": [
    {"role": "user", "content": "What's the weather in Paris..."}
  ],
  "tools": [
    {"name": "get_weather", "parameters": {...}}
  ]
}

─────────────────────────────────────────────────────────────────────
LLM Response 1:
{
  "content": null,
  "tool_calls": [{
    "id": "call_123",
    "name": "get_weather",
    "arguments": {"city": "Paris"}
  }]
}

─────────────────────────────────────────────────────────────────────
Orchestrator executes: get_weather("Paris") → "22°C, 30% rain chance"

─────────────────────────────────────────────────────────────────────
Message 2 → LLM:
{
  "messages": [
    {"role": "user", "content": "What's the weather in Paris..."},
    {"role": "assistant", "tool_calls": [...]},
    {"role": "tool", "tool_call_id": "call_123", "content": "22°C, 30% rain chance"}
  ],
  "tools": [...]
}

─────────────────────────────────────────────────────────────────────
LLM Response 2:
{
  "content": "The weather in Paris is 22°C with a 30% chance of rain.
              I'd suggest bringing a light umbrella just in case!",
  "tool_calls": []  // No more tool calls - final answer
}
```

## OpenRouter for Agentic Workflows

OpenRouter is a unified API gateway that provides access to 400+ models from various providers through a single OpenAI-compatible interface. Understanding its tool calling support is crucial for building portable agentic systems.

### How OpenRouter Tool Calling Works

OpenRouter normalizes tool calling across models and providers:

```
Your App (OpenAI format) → OpenRouter → Provider's Native Format
                              ↓
                         Handles translation:
                         - OpenAI → native
                         - Response → OpenAI format
```

**Key Features:**
- `tool_choice`: Control tool selection (`auto`, `none`, `required`, or specific function)
- `parallel_tool_calls`: Enable/disable parallel execution
- **Interleaved thinking**: Models can reason between tool calls (increases tokens/latency)

### Checking if a Model Supports Tool Calling

#### Method 1: Filter on Models Page

Visit: **https://openrouter.ai/models?supported_parameters=tools**

This filters to only models with tool calling support.

#### Method 2: API Query

```python
import httpx

async def get_models_with_tools():
    """Fetch all models that support tool calling."""
    response = await httpx.get(
        "https://openrouter.ai/api/v1/models",
        headers={"Authorization": f"Bearer {OPENROUTER_API_KEY}"}
    )
    models = response.json()["data"]

    # Filter for tool support
    tool_models = [
        m for m in models
        if "tools" in m.get("supported_parameters", [])
    ]
    return tool_models
```

#### Method 3: Check Model Page

Each model's page on OpenRouter shows supported parameters. Look for `tools` in the supported parameters list.

### Free vs Paid Models

**Tool calling is NOT limited to paid models.** Some free models support it:

| Model | Tool Support | Price |
|-------|--------------|-------|
| Google Gemini 2.0 Flash | Yes | Free tier available |
| Meta Llama 3.1 (some variants) | Yes | Free on some providers |
| Mistral models (some) | Yes | Varies |

However, **reliability varies**. Paid models (GPT-4, Claude, Gemini Pro) generally have:
- More consistent tool call formatting
- Better parameter extraction
- Lower hallucination rates for tool names

### Why Tool Calling Might Fail on OpenRouter

Even for "supported" models, tool calling can fail:

#### 1. Provider-Specific Quirks

```python
# Same model, different behavior
"meta-llama/llama-3.1-70b-instruct"  # Provider A: works
"meta-llama/llama-3.1-70b-instruct"  # Provider B: fails

# Solution: Use provider routing
response = await client.chat.completions.create(
    model="meta-llama/llama-3.1-70b-instruct",
    extra_body={
        "provider": {
            "order": ["Together", "Fireworks"],  # Prefer these providers
            "require_parameters": True  # Only route to providers supporting your params
        }
    },
    tools=[...],
    messages=[...]
)
```

#### 2. Parameter Translation Gaps

Some provider-specific features don't translate:

```python
# OpenAI-specific: works on OpenAI, may not work via OpenRouter
tools=[{
    "type": "function",
    "function": {
        "name": "get_data",
        "strict": True,  # OpenAI-specific strict mode
        ...
    }
}]
```

#### 3. Model Version Mismatches

```
openrouter/auto  →  May route to model without tool support
```

Always specify exact model IDs for agentic workflows.

### Best Practices for Agentic Workflows

#### 1. Validate Tool Support at Runtime

```python
class OpenRouterToolValidator:
    def __init__(self, api_key: str):
        self.api_key = api_key
        self._supported_models = None

    async def supports_tools(self, model_id: str) -> bool:
        """Check if a model supports tool calling."""
        if self._supported_models is None:
            self._supported_models = await self._fetch_tool_models()
        return model_id in self._supported_models

    async def _fetch_tool_models(self) -> set[str]:
        # Cache this - doesn't change frequently
        response = await httpx.get(
            "https://openrouter.ai/api/v1/models",
            headers={"Authorization": f"Bearer {self.api_key}"}
        )
        models = response.json()["data"]
        return {
            m["id"] for m in models
            if "tools" in m.get("supported_parameters", [])
        }
```

#### 2. Use Provider Preferences

```python
# Ensure routing to providers that support your parameters
extra_body = {
    "provider": {
        "require_parameters": True,  # Critical for tool calling
        "order": ["OpenAI", "Anthropic", "Google"],  # Prefer reliable providers
        "allow_fallbacks": False  # Don't fall back to non-tool providers
    }
}
```

#### 3. Handle Tool Call Failures Gracefully

```python
async def call_with_tools(messages, tools):
    try:
        response = await client.chat.completions.create(
            model="openai/gpt-4o",
            messages=messages,
            tools=tools
        )
        return response
    except Exception as e:
        if "tools" in str(e).lower() or "function" in str(e).lower():
            # Tool calling not supported - fall back to prompt-based
            return await call_without_tools(messages, tools)
        raise
```

#### 4. Model Selection for Agents

For production agentic workflows, prefer:

| Use Case | Recommended Models |
|----------|-------------------|
| Complex multi-tool | `openai/gpt-4o`, `anthropic/claude-3.5-sonnet` |
| Fast/cheap | `openai/gpt-4o-mini`, `google/gemini-2.0-flash` |
| Open source | `meta-llama/llama-3.1-70b-instruct` (via Together/Fireworks) |

### OpenRouter + Pydantic AI Integration

Pydantic AI supports OpenRouter via the OpenAI provider:

```python
from pydantic_ai import Agent

# Use OpenRouter as OpenAI-compatible endpoint
agent = Agent(
    'openai:meta-llama/llama-3.1-70b-instruct',
    # Configure via environment:
    # OPENAI_API_KEY=your-openrouter-key
    # OPENAI_BASE_URL=https://openrouter.ai/api/v1
)

@agent.tool
def search(query: str) -> str:
    """Search the database."""
    return "results..."

# Works if model supports tools
result = await agent.run("Search for recent orders")
```

Or explicitly:

```python
from pydantic_ai.models.openai import OpenAIModel

model = OpenAIModel(
    "meta-llama/llama-3.1-70b-instruct",
    base_url="https://openrouter.ai/api/v1",
    api_key=os.environ["OPENROUTER_API_KEY"]
)

agent = Agent(model)
```

### Limitations to Be Aware Of

1. **No MCP passthrough**: OpenRouter doesn't natively support MCP; you handle MCP server communication separately
2. **Streaming tool calls**: Support varies by underlying provider
3. **Token counting**: Native token counts may differ from OpenRouter's reported counts
4. **Rate limits**: Apply per-provider, not globally

## References

- [OpenAI Function Calling Guide](https://platform.openai.com/docs/guides/function-calling)
- [Anthropic Tool Use Documentation](https://docs.anthropic.com/claude/docs/tool-use)
- [Pydantic AI Tools Documentation](https://ai.pydantic.dev/tools/)
- [MCP Specification](https://modelcontextprotocol.io/specification/2025-06-18)
- [OpenRouter Tool Calling Guide](https://openrouter.ai/docs/guides/features/tool-calling)
- [OpenRouter Models with Tool Support](https://openrouter.ai/models?supported_parameters=tools)
- [OpenRouter API Parameters](https://openrouter.ai/docs/api/reference/parameters)
