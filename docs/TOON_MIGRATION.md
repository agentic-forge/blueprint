# TOON Migration & User MCP Servers

## Overview

This document outlines two related changes to the agentic-forge architecture:

1. **TOON Migration** - Move TOON support from forge-armory to forge-orchestrator
2. **User MCP Server Support** - Allow users to add their own MCP servers via forge-ui

These changes are bundled together because both involve orchestrator modifications and enable the same goal: supporting MCP servers that bypass armory.

## Background

### Current State

**TOON** is currently implemented in **forge-armory**:
- Core transformation logic: `forge-armory/src/forge_armory/toon/transformer.py`
- HTTP header handling: `forge-armory/src/forge_armory/server.py`
- Client support in orchestrator via `X-Prefer-Format: toon` header

**MCP Servers** are currently managed only in armory:
- Admin configures servers in armory
- No way for users to add their own servers

### Problem

Users (both local/Docker and cloud) may want to add their own MCP servers that connect directly to the orchestrator, bypassing armory. These direct MCP servers would not benefit from TOON optimization with the current architecture.

```
Current Architecture:
                    Orchestrator
                         │
                         ▼
                      Armory ────▶ MCP servers
                    (has TOON)

With Direct MCP Servers:
                    Orchestrator
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
       Armory      Direct MCP      Direct MCP
     (has TOON)    (no TOON!)      (no TOON!)
```

### Solution

Move TOON transformation to orchestrator - the single point that talks to LLMs:

```
Proposed Architecture:
                    Orchestrator
                    ┌────┴────┐
                    │  TOON   │  ← All responses transformed here
                    └────┬────┘
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
       Armory      Direct MCP      Direct MCP
     (JSON only)   (JSON only)     (JSON only)
```

## Benefits

1. **Single source of truth** - TOON logic in one place
2. **Universal coverage** - All MCP servers get TOON (armory + direct)
3. **Simpler armory** - Removes content negotiation complexity
4. **Cleaner separation** - Armory focuses on aggregation, orchestrator on LLM optimization
5. **User flexibility** - Users can add their own MCP servers without admin intervention
6. **Works everywhere** - Same feature in local/Docker and cloud deployments

## Implementation Plan

### Part A: TOON Migration

#### Phase A1: Add TOON to Orchestrator

##### A1.1 Copy TOON Module

Copy the TOON transformer from armory to orchestrator:

```
forge-orchestrator/
└── src/
    └── forge_orchestrator/
        └── toon/                    # NEW
            ├── __init__.py
            └── transformer.py       # Copy from armory
```

**Files to copy:**
- `forge-armory/src/forge_armory/toon/transformer.py`
- `forge-armory/src/forge_armory/toon/__init__.py`

##### A1.2 Add Configuration

Update orchestrator settings:

```python
# forge-orchestrator/src/forge_orchestrator/config.py

class Settings(BaseSettings):
    # ... existing settings ...

    # TOON configuration
    use_toon: bool = True  # Enable TOON by default
    toon_min_array_size: int = 2  # Minimum array size to trigger TOON
```

##### A1.3 Integrate TOON Transformation

Modify the orchestrator to transform tool responses:

```python
# forge-orchestrator/src/forge_orchestrator/orchestrator.py

from forge_orchestrator.toon import transform_result, is_toon_available

class Orchestrator:
    async def process_tool_result(self, result: Any) -> str:
        """Transform tool result, optionally using TOON format."""
        if self.settings.use_toon and is_toon_available():
            formatted, content_type = transform_result(result, prefer_toon=True)
            if content_type == "text/toon":
                logger.debug("Tool result formatted as TOON")
            return formatted
        return json.dumps(result)
```

##### A1.4 Update Dependencies

Add `toon-python` to orchestrator dependencies:

```toml
# forge-orchestrator/pyproject.toml

[project.optional-dependencies]
toon = ["toon-python>=0.1.0"]

[project]
dependencies = [
    # ... existing deps ...
    "toon-python>=0.1.0",  # Or keep optional
]
```

#### Phase A2: Update API Contract

##### A2.1 Remove Header from Armory Calls

The orchestrator no longer needs to send `X-Prefer-Format: toon` to armory:

```python
# forge-orchestrator/src/forge_orchestrator/orchestrator.py

# BEFORE
headers = {"X-Caller": "forge-orchestrator"}
if use_toon_format:
    headers["X-Prefer-Format"] = "toon"

# AFTER
headers = {"X-Caller": "forge-orchestrator"}
# No TOON header - transformation happens locally
```

##### A2.2 Update ChatRequest Model

The `use_toon_format` field remains but now controls local transformation:

```python
# forge-orchestrator/src/forge_orchestrator/server.py

class ChatRequest(BaseModel):
    message: str
    use_toon_format: bool = True  # Default to True (was False)
    # ... other fields ...
```

#### Phase A3: Remove TOON from Armory

##### A3.1 Remove TOON Module

Delete or deprecate the TOON module in armory:

```bash
# Option A: Delete entirely
rm -rf forge-armory/src/forge_armory/toon/

# Option B: Keep but mark deprecated (if external users depend on it)
# Add deprecation warning to __init__.py
```

##### A3.2 Remove Header Handling

Simplify armory's server.py:

```python
# forge-armory/src/forge_armory/server.py

# REMOVE: OutputFormat enum
# REMOVE: get_preferred_format() function
# REMOVE: X-Prefer-Format header handling
# REMOVE: X-Content-Format response header
# REMOVE: TOON-related imports

# Responses are always JSON
```

##### A3.3 Update Tests

- Remove TOON-related tests from armory
- Add TOON tests to orchestrator

#### Phase A4: TOON Testing

##### A4.1 Orchestrator Tests

Create new test file:

```python
# forge-orchestrator/tests/test_toon.py

import pytest
from forge_orchestrator.toon import transform_result, should_use_toon

def test_should_use_toon_with_uniform_array():
    data = [{"name": "a", "value": 1}, {"name": "b", "value": 2}]
    assert should_use_toon(data) is True

def test_should_use_toon_with_small_array():
    data = [{"name": "a"}]
    assert should_use_toon(data) is False

def test_transform_result_produces_toon():
    data = [{"name": "a", "value": 1}, {"name": "b", "value": 2}]
    result, content_type = transform_result(data, prefer_toon=True)
    assert content_type == "text/toon"
    assert "name" in result  # TOON header row

def test_transform_result_fallback_to_json():
    data = {"single": "object"}
    result, content_type = transform_result(data, prefer_toon=True)
    assert content_type == "application/json"
```

##### A4.2 Integration Tests

```python
# forge-orchestrator/tests/test_integration.py

async def test_chat_with_toon_enabled():
    """Test that tool results are TOON-formatted when enabled."""
    response = await client.post("/chat", json={
        "message": "What's the weather?",
        "use_toon_format": True
    })
    # Verify TOON formatting in LLM context
    # (May need to mock/inspect internal state)

async def test_chat_with_toon_disabled():
    """Test that tool results are JSON when TOON disabled."""
    response = await client.post("/chat", json={
        "message": "What's the weather?",
        "use_toon_format": False
    })
```

## File Changes Summary

### forge-orchestrator (Add)

| File | Action | Description |
|------|--------|-------------|
| `src/forge_orchestrator/toon/__init__.py` | Create | TOON module exports |
| `src/forge_orchestrator/toon/transformer.py` | Create | TOON transformation logic (copy from armory) |
| `src/forge_orchestrator/config.py` | Modify | Add TOON settings |
| `src/forge_orchestrator/orchestrator.py` | Modify | Integrate TOON transformation |
| `src/forge_orchestrator/server.py` | Modify | Update ChatRequest defaults |
| `tests/test_toon.py` | Create | TOON unit tests |
| `pyproject.toml` | Modify | Add toon-python dependency |

### forge-armory (Remove)

| File | Action | Description |
|------|--------|-------------|
| `src/forge_armory/toon/` | Delete | Remove entire TOON module |
| `src/forge_armory/server.py` | Modify | Remove TOON header handling |
| `tests/test_toon.py` | Delete | Remove TOON tests |
| `tests/test_integration.py` | Modify | Remove TOON-related integration tests |
| `pyproject.toml` | Modify | Remove toon-python dependency (if not used elsewhere) |

---

### Part B: User MCP Server Support

This part adds the ability for users to configure their own MCP servers via forge-ui, connecting directly to orchestrator (bypassing armory).

#### Phase B1: Orchestrator MCP Routing

##### B1.1 Add MCP Router Module

Create a new module for routing MCP calls:

```python
# forge-orchestrator/src/forge_orchestrator/mcp_router.py

from typing import Any, Optional
from mcp import Client as MCPClient

class MCPRouter:
    """Routes MCP tool calls to armory or direct MCP servers."""

    def __init__(self, armory_url: str):
        self.armory_url = armory_url
        self.armory_client = None  # Lazy init
        self.direct_servers: dict[str, MCPClient] = {}

    async def configure_direct_servers(self, servers: list[dict]):
        """
        Configure user's direct MCP servers for this session.

        Args:
            servers: List of {"name": "my-server", "url": "https://..."}
        """
        self.direct_servers.clear()
        for server in servers:
            try:
                client = MCPClient(server["url"])
                await client.connect()
                self.direct_servers[server["name"]] = client
            except Exception as e:
                logger.warning(f"Failed to connect to {server['name']}: {e}")

    async def list_tools(self) -> list[dict]:
        """List all available tools from armory + direct servers."""
        tools = []

        # Get armory tools
        armory_tools = await self.get_armory_tools()
        tools.extend(armory_tools)

        # Get direct server tools
        for name, client in self.direct_servers.items():
            server_tools = await client.list_tools()
            for tool in server_tools:
                tool["server"] = name  # Tag with server name
                tools.append(tool)

        return tools

    async def call_tool(
        self,
        tool_name: str,
        params: dict,
        mcp_keys: dict
    ) -> Any:
        """
        Call a tool, routing to appropriate server.

        Args:
            tool_name: Name of the tool to call
            params: Tool parameters
            mcp_keys: Dict of server_name -> api_key
        """
        # Check direct servers first
        for server_name, client in self.direct_servers.items():
            if await client.has_tool(tool_name):
                key = mcp_keys.get(server_name)
                headers = {"X-API-Key": key} if key else {}
                return await client.call_tool(tool_name, params, headers=headers)

        # Default: route through armory
        return await self.call_armory_tool(tool_name, params, mcp_keys)
```

##### B1.2 Update Orchestrator to Use Router

```python
# forge-orchestrator/src/forge_orchestrator/orchestrator.py

from forge_orchestrator.mcp_router import MCPRouter

class Orchestrator:
    def __init__(self, settings: Settings):
        self.settings = settings
        self.mcp_router = MCPRouter(settings.armory_url)

    async def run_stream(
        self,
        message: str,
        extra_mcp_servers: list[dict] = None,
        mcp_keys: dict = None,
        **kwargs
    ):
        # Configure direct MCP servers if provided
        if extra_mcp_servers:
            await self.mcp_router.configure_direct_servers(extra_mcp_servers)

        # ... rest of agent loop ...
        # When calling tools, use:
        result = await self.mcp_router.call_tool(tool_name, params, mcp_keys or {})

        # Apply TOON transformation
        formatted_result = self.toon_transform(result)
```

##### B1.3 Update API to Accept Extra Servers

```python
# forge-orchestrator/src/forge_orchestrator/server.py

class ChatRequest(BaseModel):
    message: str
    conversation_id: Optional[str] = None
    use_toon_format: bool = True

    # New fields for user MCP servers
    extra_mcp_servers: Optional[list[dict]] = None  # [{"name": "x", "url": "..."}]
    mcp_keys: Optional[dict] = None  # {"server-name": "api-key"}

@router.post("/chat")
async def chat(request: ChatRequest):
    return StreamingResponse(
        orchestrator.run_stream(
            message=request.message,
            extra_mcp_servers=request.extra_mcp_servers,
            mcp_keys=request.mcp_keys,
            use_toon_format=request.use_toon_format,
        ),
        media_type="text/event-stream"
    )
```

#### Phase B2: forge-ui MCP Server Management

##### B2.1 Add MCP Servers Store

```typescript
// forge-ui/src/stores/mcpServers.ts

import { defineStore } from 'pinia'

interface MCPServer {
  name: string
  url: string
  description?: string
  needsKey?: boolean
}

interface MCPServerWithKey extends MCPServer {
  apiKey?: string
}

export const useMcpServersStore = defineStore('mcpServers', {
  state: () => ({
    // User's custom servers (persisted to localStorage)
    userServers: [] as MCPServerWithKey[],
    // Shared servers from armory (fetched from API)
    sharedServers: [] as MCPServer[],
  }),

  actions: {
    // Load from localStorage on init
    loadFromStorage() {
      const stored = localStorage.getItem('forge_mcp_servers')
      if (stored) {
        this.userServers = JSON.parse(stored)
      }
    },

    // Save to localStorage
    saveToStorage() {
      localStorage.setItem('forge_mcp_servers', JSON.stringify(this.userServers))
    },

    // Add a user server
    addServer(server: MCPServerWithKey) {
      this.userServers.push(server)
      this.saveToStorage()
    },

    // Remove a user server
    removeServer(name: string) {
      this.userServers = this.userServers.filter(s => s.name !== name)
      this.saveToStorage()
    },

    // Update a user server
    updateServer(name: string, updates: Partial<MCPServerWithKey>) {
      const server = this.userServers.find(s => s.name === name)
      if (server) {
        Object.assign(server, updates)
        this.saveToStorage()
      }
    },

    // Get servers list for API request (without keys)
    getServersForRequest(): Array<{name: string, url: string}> {
      return this.userServers.map(s => ({ name: s.name, url: s.url }))
    },

    // Get keys map for API request
    getKeysForRequest(): Record<string, string> {
      const keys: Record<string, string> = {}
      for (const server of this.userServers) {
        if (server.apiKey) {
          keys[server.name] = server.apiKey
        }
      }
      return keys
    },

    // Fetch shared servers from armory (via orchestrator)
    async fetchSharedServers() {
      try {
        const response = await fetch('/api/mcp-servers')
        const data = await response.json()
        this.sharedServers = data.servers
      } catch (e) {
        console.error('Failed to fetch shared servers:', e)
      }
    }
  }
})
```

##### B2.2 Add Settings View

```vue
<!-- forge-ui/src/views/McpSettings.vue -->

<template>
  <div class="mcp-settings">
    <h2>MCP Servers</h2>

    <!-- Shared Servers (Read-only) -->
    <section class="server-section">
      <h3>Shared Servers (via Armory)</h3>
      <p class="info">These servers are managed by the platform and support Tool RAG.</p>

      <div v-for="server in sharedServers" :key="server.name" class="server-card readonly">
        <div class="server-info">
          <span class="server-name">{{ server.name }}</span>
          <span class="server-desc">{{ server.description }}</span>
        </div>
        <div v-if="server.needsKey" class="server-key">
          <InputText
            v-model="sharedServerKeys[server.name]"
            type="password"
            placeholder="API Key"
            @change="saveSharedKey(server.name)"
          />
        </div>
        <span v-else class="no-key">No key needed</span>
      </div>
    </section>

    <!-- User's Custom Servers -->
    <section class="server-section">
      <h3>Your Servers (Direct Connection)</h3>
      <p class="info">
        These servers connect directly via the orchestrator.
        They get TOON optimization but not Tool RAG.
      </p>

      <div v-for="server in userServers" :key="server.name" class="server-card">
        <div class="server-info">
          <span class="server-name">{{ server.name }}</span>
          <span class="server-url">{{ server.url }}</span>
        </div>
        <div class="server-key">
          <InputText
            v-model="server.apiKey"
            type="password"
            placeholder="API Key (if required)"
            @change="updateServer(server.name, { apiKey: server.apiKey })"
          />
        </div>
        <div class="server-actions">
          <Button icon="pi pi-pencil" @click="editServer(server)" text />
          <Button icon="pi pi-trash" @click="removeServer(server.name)" text severity="danger" />
        </div>
      </div>

      <!-- Add Server Form -->
      <div class="add-server">
        <Button label="Add MCP Server" icon="pi pi-plus" @click="showAddDialog = true" />
      </div>
    </section>

    <!-- Add Server Dialog -->
    <Dialog v-model:visible="showAddDialog" header="Add MCP Server" modal>
      <div class="form-field">
        <label>Name</label>
        <InputText v-model="newServer.name" placeholder="my-notion-server" />
      </div>
      <div class="form-field">
        <label>URL</label>
        <InputText v-model="newServer.url" placeholder="https://my-server.com/mcp" />
      </div>
      <div class="form-field">
        <label>Description (optional)</label>
        <InputText v-model="newServer.description" placeholder="My Notion workspace" />
      </div>
      <div class="form-field">
        <label>API Key (optional)</label>
        <InputText v-model="newServer.apiKey" type="password" placeholder="If server requires authentication" />
      </div>
      <template #footer>
        <Button label="Cancel" @click="showAddDialog = false" text />
        <Button label="Add" @click="addServer" :disabled="!newServer.name || !newServer.url" />
      </template>
    </Dialog>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useMcpServersStore } from '@/stores/mcpServers'

const store = useMcpServersStore()
const { userServers, sharedServers } = storeToRefs(store)

const showAddDialog = ref(false)
const newServer = ref({ name: '', url: '', description: '', apiKey: '' })
const sharedServerKeys = ref<Record<string, string>>({})

onMounted(() => {
  store.loadFromStorage()
  store.fetchSharedServers()
  // Load shared server keys from localStorage
  const keys = localStorage.getItem('forge_shared_mcp_keys')
  if (keys) sharedServerKeys.value = JSON.parse(keys)
})

function addServer() {
  store.addServer({ ...newServer.value })
  newServer.value = { name: '', url: '', description: '', apiKey: '' }
  showAddDialog.value = false
}

function removeServer(name: string) {
  store.removeServer(name)
}

function updateServer(name: string, updates: any) {
  store.updateServer(name, updates)
}

function saveSharedKey(serverName: string) {
  localStorage.setItem('forge_shared_mcp_keys', JSON.stringify(sharedServerKeys.value))
}
</script>
```

##### B2.3 Update Chat to Include MCP Servers

```typescript
// forge-ui/src/composables/useChat.ts

import { useMcpServersStore } from '@/stores/mcpServers'

export function useChat() {
  const mcpStore = useMcpServersStore()

  async function sendMessage(message: string) {
    const response = await fetch('/api/chat', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        message,
        extra_mcp_servers: mcpStore.getServersForRequest(),
        mcp_keys: {
          ...getSharedServerKeys(),  // From localStorage
          ...mcpStore.getKeysForRequest()  // User server keys
        },
        use_toon_format: true
      })
    })
    // Handle SSE stream...
  }

  function getSharedServerKeys(): Record<string, string> {
    const keys = localStorage.getItem('forge_shared_mcp_keys')
    return keys ? JSON.parse(keys) : {}
  }

  return { sendMessage }
}
```

##### B2.4 Add Route

```typescript
// forge-ui/src/router/index.ts

const routes = [
  // ... existing routes ...
  {
    path: '/settings/mcp',
    name: 'mcp-settings',
    component: () => import('@/views/McpSettings.vue')
  }
]
```

#### Phase B3: Orchestrator API for Shared Servers

##### B3.1 Add Endpoint to List Shared Servers

```python
# forge-orchestrator/src/forge_orchestrator/server.py

@router.get("/mcp-servers")
async def list_mcp_servers():
    """List shared MCP servers available via armory."""
    # Fetch from armory
    async with httpx.AsyncClient() as client:
        response = await client.get(f"{settings.armory_url}/servers")
        servers = response.json()

    return {
        "servers": [
            {
                "name": s["name"],
                "description": s.get("description", ""),
                "needsKey": s.get("needs_key", False)
            }
            for s in servers
        ]
    }
```

### Part B File Changes Summary

#### forge-orchestrator (Add)

| File | Action | Description |
|------|--------|-------------|
| `src/forge_orchestrator/mcp_router.py` | Create | MCP routing logic |
| `src/forge_orchestrator/orchestrator.py` | Modify | Use MCP router, accept extra servers |
| `src/forge_orchestrator/server.py` | Modify | Add extra_mcp_servers to ChatRequest, add /mcp-servers endpoint |
| `tests/test_mcp_router.py` | Create | MCP router tests |

#### forge-ui (Add)

| File | Action | Description |
|------|--------|-------------|
| `src/stores/mcpServers.ts` | Create | Pinia store for MCP server management |
| `src/views/McpSettings.vue` | Create | Settings UI for MCP servers |
| `src/composables/useChat.ts` | Modify | Include MCP servers in requests |
| `src/router/index.ts` | Modify | Add MCP settings route |

---

## Rollout Strategy

### Step 1: TOON Migration (Part A)
1. Add TOON to orchestrator (keep armory unchanged)
2. Test orchestrator TOON independently
3. Verify feature parity
4. Update orchestrator to use local TOON (remove header to armory)
5. Deploy orchestrator
6. Verify end-to-end functionality

### Step 2: User MCP Servers (Part B)
1. Implement MCP router in orchestrator
2. Add MCP server management UI to forge-ui
3. Test direct MCP server connections
4. Verify TOON works for direct servers

### Step 3: Cleanup
1. Remove TOON from armory
2. Deploy armory
3. Update documentation

## Backward Compatibility

### API Compatibility
- `use_toon_format` field in ChatRequest remains (no breaking change)
- Default changes from `False` to `True` (minor behavior change)
- New `extra_mcp_servers` and `mcp_keys` fields are optional

### Direct Armory Users
- If anyone calls armory directly with `Accept: text/toon`, it will be ignored
- Responses will always be JSON
- Document this change in release notes

### Local/Docker Users
- User MCP server feature works in local deployments
- Servers stored in browser localStorage
- No cloud infrastructure required

## Timeline Estimate

| Phase | Tasks | Effort |
|-------|-------|--------|
| **Part A: TOON Migration** | | |
| Phase A1 | Add TOON to orchestrator | 2-3 hours |
| Phase A2 | Update API contract | 1 hour |
| Phase A3 | Remove from armory | 1-2 hours |
| Phase A4 | TOON Testing | 2-3 hours |
| **Part B: User MCP Servers** | | |
| Phase B1 | Orchestrator MCP routing | 3-4 hours |
| Phase B2 | forge-ui MCP management | 4-5 hours |
| Phase B3 | Shared servers API | 1-2 hours |
| | Integration testing | 2-3 hours |

**Total: ~2-3 days of focused work**

## Success Criteria

### Part A (TOON Migration)
1. All existing TOON tests pass in orchestrator
2. Tool results are TOON-formatted for both armory and direct MCP servers
3. Armory no longer has TOON-related code
4. No regression in chat functionality
5. Token usage reduced for tool-heavy conversations

### Part B (User MCP Servers)
1. Users can add/remove MCP servers via forge-ui settings
2. User MCP servers work in chat (tools are discovered and callable)
3. API keys are stored in browser only (never on server)
4. TOON formatting applies to user MCP server responses
5. Feature works in both local and cloud deployments

## Feature Comparison

After implementation, the feature matrix:

| Feature | Armory Servers | User Direct Servers |
|---------|----------------|---------------------|
| Tool RAG | Yes | No |
| TOON formatting | Yes | Yes |
| API key injection | Yes | Yes |
| Works locally | Yes | Yes |
| Works in cloud | Yes | Yes |

## Related Documents

- [FORGE_CLOUD.md](./FORGE_CLOUD.md) - Cloud deployment plan (uses these features)
- [VISION.md](./VISION.md) - Project vision and TOON overview
