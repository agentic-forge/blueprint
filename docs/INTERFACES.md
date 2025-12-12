# Interfaces & APIs

How users and systems interact with Agentic Forge components.

## Interface Overview

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              USER INTERFACES                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │
│  │     CLI      │  │   Web Chat   │  │  Admin UI    │  │   Python     │        │
│  │  (terminal)  │  │     UI       │  │  (Armory mgmt)  │  │    SDK       │        │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘        │
│         │                 │                 │                 │                 │
└─────────┼─────────────────┼─────────────────┼─────────────────┼─────────────────┘
          │                 │                 │                 │
          │ (subprocess)    │ (WebSocket)     │ (REST)          │ (direct import)
          │                 │                 │                 │
┌─────────┼─────────────────┼─────────────────┼─────────────────┼─────────────────┐
│         ▼                 ▼                 ▼                 ▼                 │
│  ┌────────────────────────────────────────────────────────────────────────────┐│
│  │                         ORCHESTRATOR API                                    ││
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                      ││
│  │  │  WebSocket   │  │     SSE      │  │   Python     │                      ││
│  │  │  (bi-direct) │  │  (streaming) │  │   Import     │                      ││
│  │  └──────────────┘  └──────────────┘  └──────────────┘                      ││
│  └────────────────────────────────────────────────────────────────────────────┘│
│                                      │                                          │
│                                      │ MCP                                      │
│                                      ▼                                          │
│  ┌────────────────────────────────────────────────────────────────────────────┐│
│  │                            GYM API                                          ││
│  │  ┌──────────────┐  ┌──────────────┐                                        ││
│  │  │     MCP      │  │  REST Admin  │                                        ││
│  │  │  (tools)     │  │  (management)│                                        ││
│  │  └──────────────┘  └──────────────┘                                        ││
│  └────────────────────────────────────────────────────────────────────────────┘│
│                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## Orchestrator Interfaces

### Why Not Pure REST?

REST's request-response model doesn't fit well with LLM agents:

| Challenge | REST Problem | Solution |
|-----------|--------------|----------|
| **Streaming tokens** | Must wait for complete response | SSE/WebSocket stream |
| **Long-running tasks** | Timeouts, no progress updates | WebSocket with events |
| **Stateful conversations** | Must pass full context each time | WebSocket session |
| **Bi-directional (cancel, feedback)** | Client can't push mid-request | WebSocket |

### Recommended: WebSocket + REST Hybrid

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         ORCHESTRATOR API DESIGN                                  │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  WebSocket /ws/chat                    REST /api/v1/*                           │
│  ─────────────────                     ─────────────────                        │
│  • Conversations (streaming)           • Health check                           │
│  • Token streaming                     • List conversations                     │
│  • Tool call progress                  • Get conversation history               │
│  • Cancel requests                     • Configuration                          │
│  • User feedback mid-stream            • Model/tool management                  │
│                                                                                  │
│  Best for: Real-time chat              Best for: Management, CRUD               │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### WebSocket Protocol

```typescript
// Client → Server messages
interface ClientMessage {
  type: "chat" | "cancel" | "feedback";
  payload: ChatRequest | CancelRequest | FeedbackRequest;
}

interface ChatRequest {
  conversation_id?: string;  // Optional: continue existing
  message: string;
  system_prompt?: string;
  model?: string;            // Override default model
}

interface CancelRequest {
  conversation_id: string;
}

// Server → Client messages
interface ServerMessage {
  type: "token" | "tool_call" | "tool_result" | "complete" | "error";
  conversation_id: string;
  payload: TokenEvent | ToolCallEvent | ToolResultEvent | CompleteEvent | ErrorEvent;
}

interface TokenEvent {
  token: string;
  cumulative: string;  // Full response so far
}

interface ToolCallEvent {
  tool_name: string;
  arguments: Record<string, any>;
  status: "pending" | "executing" | "complete";
}

interface CompleteEvent {
  response: string;
  usage: {
    prompt_tokens: number;
    completion_tokens: number;
    total_cost: number;
  };
}
```

### WebSocket Example Flow

```
Client                                    Server
  │                                         │
  │  CONNECT /ws/chat                       │
  │ ───────────────────────────────────────>│
  │                                         │
  │  {"type": "chat",                       │
  │   "payload": {"message": "Search..."}}  │
  │ ───────────────────────────────────────>│
  │                                         │
  │         {"type": "token", ...}          │
  │ <───────────────────────────────────────│  (streaming)
  │         {"type": "token", ...}          │
  │ <───────────────────────────────────────│
  │                                         │
  │         {"type": "tool_call",           │
  │          "payload": {"tool": "search"}} │
  │ <───────────────────────────────────────│  (tool execution)
  │                                         │
  │         {"type": "tool_result", ...}    │
  │ <───────────────────────────────────────│
  │                                         │
  │         {"type": "token", ...}          │
  │ <───────────────────────────────────────│  (continue streaming)
  │                                         │
  │         {"type": "complete", ...}       │
  │ <───────────────────────────────────────│
  │                                         │
```

### Alternative: SSE for Simpler Streaming

If bi-directional isn't needed, SSE is simpler:

```python
# Server (FastAPI)
@app.post("/api/v1/chat")
async def chat(request: ChatRequest):
    async def generate():
        async for event in orchestrator.run_stream(request.message):
            yield f"data: {event.json()}\n\n"

    return StreamingResponse(
        generate(),
        media_type="text/event-stream"
    )

# Client (JavaScript)
const response = await fetch('/api/v1/chat', {
    method: 'POST',
    body: JSON.stringify({ message: "Search for..." }),
    headers: { 'Content-Type': 'application/json' }
});

const reader = response.body.getReader();
while (true) {
    const { done, value } = await reader.read();
    if (done) break;
    // Process streaming tokens
}
```

### Python SDK (Direct Import)

For Python projects, direct import is cleanest:

```python
from agentic_forge import Orchestrator, ModelRouter, ToolRouter

# Setup
orchestrator = Orchestrator(
    model_router=ModelRouter(...),
    tool_router=ToolRouter(...)
)

# Synchronous (simple scripts)
result = orchestrator.run_sync("Search for AI news")
print(result.content)

# Async (applications)
async def main():
    result = await orchestrator.run("Search for AI news")
    print(result.content)

# Streaming
async def stream_example():
    async for event in orchestrator.run_stream("Search..."):
        if event.type == "token":
            print(event.token, end="", flush=True)
        elif event.type == "tool_call":
            print(f"\n[Calling {event.tool_name}...]")

# With hooks
@orchestrator.on("tool_calls")
def log_tools(data):
    print(f"Tools called: {[c.name for c in data['calls']]}")

result = await orchestrator.run("Complex task")
```

---

## CLI Interface

Interactive terminal interface for the orchestrator.

### Basic Usage

```bash
# Start interactive chat
agentic-forge chat

# Single query
agentic-forge run "Search for AI news and summarize"

# With options
agentic-forge run "Complex task" \
  --model smart \
  --max-iterations 20 \
  --output json

# Connect to remote orchestrator
agentic-forge chat --server ws://localhost:8000/ws/chat
```

### Interactive Mode

```
$ agentic-forge chat

Agentic Forge v0.1.0
Connected to Armory at localhost:8000
Using model: gpt-4o

You: Search for recent AI news

[Calling brave_search("AI news 2025")...]
Found 10 results