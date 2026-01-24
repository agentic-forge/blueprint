# Forge Cloud - Implementation Plan

## Overview

Forge Cloud is a hosted deployment of the agentic-forge ecosystem, enabling end-users and AI researchers to try the platform without local setup. This document outlines the architecture, implementation plan, and deployment strategy.

### Goals

1. **Accessibility** - Non-technical users can try agentic-forge without Docker/local setup
2. **BYOK (Bring Your Own Keys)** - Users provide their own API keys (no platform cost exposure)
3. **Multi-tenancy** - Multiple users with isolated configurations
4. **Clean Architecture** - Minimal changes to core repos, multi-tenant logic isolated
5. **Learning** - Hands-on experience with Kubernetes (k3s, helm, etc.)

### Non-Goals (for MVP)

- Billing/subscription management
- High availability (single VPS is acceptable)
- User data persistence across devices (single-session is fine)

## Architecture

### Design Principles

1. **Core repos stay clean** - No multi-tenant logic in forge-orchestrator, forge-armory, etc.
2. **Gateway pattern** - All multi-tenant concerns handled by a new gateway service
3. **Browser-side key storage** - API keys never stored on server (reduced liability)
4. **Stateless auth** - JWT tokens, no server-side session storage needed

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           Public Internet                                │
│                                                                         │
│                   agentic-forge.compulife.com.pk                        │
│                                                                         │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │
┌───────────────────────────────┼─────────────────────────────────────────┐
│                         k3s Cluster                                      │
│                               │                                          │
│  ┌────────────────────────────┼────────────────────────────────────┐    │
│  │              Traefik Ingress + Let's Encrypt                    │    │
│  │                            │                                    │    │
│  │    /           → forge-cloud-ui                                 │    │
│  │    /api/*      → forge-gateway                                  │    │
│  │    /auth/*     → forge-gateway                                  │    │
│  │    /admin/*    → forge-armory (IP whitelist)                    │    │
│  └────────────────────────────┼────────────────────────────────────┘    │
│                               │                                          │
│  ┌────────────────────────────┼────────────────────────────────────┐    │
│  │                      forge namespace                            │    │
│  │                            │                                    │    │
│  │    ┌───────────────────────┼───────────────────────────┐       │    │
│  │    │                       │                           │       │    │
│  │    ▼                       ▼                           ▼       │    │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐ │    │
│  │  │ forge-cloud  │  │    forge     │  │   forge-orchestrator │ │    │
│  │  │     -ui      │  │   gateway    │  │                      │ │    │
│  │  │              │  │              │  │   • LLM agent loop   │ │    │
│  │  │  • Login     │  │  • OAuth     │  │   • TOON transform   │ │    │
│  │  │  • Keys UI   │  │  • JWT       │  │   • MCP routing      │ │    │
│  │  │  • Chat      │  │  • Proxy     │  │                      │ │    │
│  │  │  • Settings  │  │  • User DB   │  │                      │ │    │
│  │  └──────────────┘  └──────┬───────┘  └──────────┬───────────┘ │    │
│  │                           │                     │              │    │
│  │                           │          ┌──────────┴──────────┐  │    │
│  │                           │          │                     │  │    │
│  │                           ▼          ▼                     ▼  │    │
│  │                    ┌────────────┐  ┌──────────┐  ┌──────────┐ │    │
│  │                    │ PostgreSQL │  │  Armory  │  │  Direct  │ │    │
│  │                    │            │  │          │  │   MCP    │ │    │
│  │                    │ • Users    │  │ • Shared │  │ Servers  │ │    │
│  │                    │ • Configs  │  │   MCPs   │  │ (user's) │ │    │
│  │                    │ • Prefs    │  │ • ToolRAG│  │          │ │    │
│  │                    └────────────┘  └────┬─────┘  └──────────┘ │    │
│  │                                         │                      │    │
│  │                          ┌──────────────┼──────────────┐      │    │
│  │                          ▼              ▼              ▼      │    │
│  │                    ┌──────────┐  ┌──────────┐  ┌──────────┐  │    │
│  │                    │   mcp    │  │   mcp    │  │  (more)  │  │    │
│  │                    │ weather  │  │web-search│  │          │  │    │
│  │                    └──────────┘  └──────────┘  └──────────┘  │    │
│  │                                                               │    │
│  └───────────────────────────────────────────────────────────────┘    │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | Location | Responsibility | Multi-tenant Aware? |
|-----------|----------|----------------|---------------------|
| **forge-cloud-ui** | forge-cloud repo | Login, key management, chat, settings | Yes |
| **forge-gateway** | forge-cloud repo | OAuth, JWT, user DB, proxy to orchestrator | Yes |
| **forge-orchestrator** | Existing repo | LLM agent loop, TOON, MCP routing | No (minimal config) |
| **forge-armory** | Existing repo | MCP aggregation, Tool RAG | No |
| **MCP servers** | Existing repos | Weather, web search, etc. | No |

## Authentication

### OAuth Flow (GitHub)

```
┌──────────┐     ┌──────────────┐     ┌──────────┐
│  Browser │     │forge-gateway │     │  GitHub  │
└────┬─────┘     └──────┬───────┘     └────┬─────┘
     │                  │                  │
     │ 1. Click Login   │                  │
     │─────────────────▶│                  │
     │                  │                  │
     │ 2. Redirect      │                  │
     │◀─────────────────│                  │
     │                  │                  │
     │ 3. GitHub Auth   │                  │
     │─────────────────────────────────────▶
     │                  │                  │
     │ 4. Callback with code               │
     │◀────────────────────────────────────│
     │                  │                  │
     │ 5. Exchange code │                  │
     │─────────────────▶│                  │
     │                  │ 6. Get token     │
     │                  │─────────────────▶│
     │                  │                  │
     │                  │ 7. User info     │
     │                  │◀─────────────────│
     │                  │                  │
     │ 8. JWT + Set cookie                 │
     │◀─────────────────│                  │
     │                  │                  │
```

### JWT Structure

```json
{
  "sub": "github|12345",
  "username": "johndoe",
  "email": "john@example.com",
  "avatar_url": "https://...",
  "iat": 1704067200,
  "exp": 1704153600
}
```

- **Stateless** - No server-side session storage needed
- **24-hour expiry** - User re-authenticates daily
- **Stored in httpOnly cookie** - Secure, automatic inclusion in requests

## BYOK (Bring Your Own Keys)

### Storage Strategy

Keys are stored **only in the browser** (localStorage), never on the server:

```javascript
// Browser localStorage structure
{
  "forge_auth": {
    "jwt": "eyJhbG...",           // Auth token (also in cookie)
    "user": {
      "username": "johndoe",
      "avatar_url": "https://..."
    }
  },
  "forge_keys": {
    "llm": "sk-or-v1-xxx",        // OpenRouter API key
    "mcp": {
      "mcp-web-search": "BSA-xxx", // Brave Search key
      "my-notion": "secret_xxx"    // User's custom server key
    }
  }
}
```

### Key Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                           Browser                                    │
│                                                                     │
│  localStorage:                                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  llm_key: "sk-or-v1-xxx"                                    │   │
│  │  mcp_keys: {"mcp-web-search": "BSA-xxx", "my-srv": "..."}   │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                │                                    │
└────────────────────────────────┼────────────────────────────────────┘
                                 │
    POST /api/chat               │
    Headers:                     │
      Authorization: Bearer <jwt>│
      X-LLM-Key: sk-or-v1-xxx    │
      X-MCP-Keys: {...}          │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        forge-gateway                                 │
│                                                                     │
│  1. Validate JWT                                                    │
│  2. Pass through keys in headers to orchestrator                    │
│  3. Never store keys                                                │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      forge-orchestrator                              │
│                                                                     │
│  1. Read X-LLM-Key header → use for LLM calls                       │
│  2. Read X-MCP-Keys header → pass to armory/direct MCP              │
│  3. TOON transform all tool responses                               │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Security Considerations

1. **HTTPS only** - Keys encrypted in transit (Traefik + Let's Encrypt)
2. **Never logged** - Gateway/orchestrator must not log key headers
3. **Never stored** - Keys exist only in browser and in-flight requests
4. **Per-request** - Keys sent with each request, not cached server-side

## User MCP Server Management

> **Note:** User MCP server management is implemented in **forge-ui** (not cloud-exclusive).
> This feature works in both local/Docker and cloud deployments.
> See [TOON_MIGRATION.md](./TOON_MIGRATION.md) Part B for implementation details.

### Two Types of MCP Servers

| Type | Managed By | Stored In | Features |
|------|------------|-----------|----------|
| **Shared** | Admin | Armory config | Tool RAG, always available |
| **User's own** | Each user | Browser localStorage | Direct connection, no Tool RAG |

### Storage Differences by Deployment Mode

| Mode | User MCP Servers | User Preferences |
|------|------------------|------------------|
| **Local/Docker** | Browser localStorage only | Browser localStorage only |
| **Cloud** | Browser localStorage + optional PostgreSQL sync | PostgreSQL |

### Cloud-Only: User Profile Storage

For cloud deployment, we store user profiles and preferences (but NOT MCP server URLs or keys):

```sql
-- User profiles (cloud only)
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    github_id BIGINT UNIQUE NOT NULL,
    username VARCHAR(255) NOT NULL,
    email VARCHAR(255),
    avatar_url TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- User preferences (cloud only)
CREATE TABLE user_preferences (
    user_id UUID PRIMARY KEY REFERENCES users(id),
    theme VARCHAR(50) DEFAULT 'dark',
    use_toon BOOLEAN DEFAULT TRUE,
    preferences JSONB DEFAULT '{}'
);
```

### UI (Shared Between forge-ui and forge-cloud-ui)

The MCP server settings UI is part of forge-ui and works identically in both modes:

```
┌────────────────────────────────────────────────────────────────────┐
│  Settings → MCP Servers                                            │
│                                                                    │
│  Shared Servers (via Armory)                             ℹ️        │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │ ☁️  mcp-weather       Open-Meteo API       No key needed     │ │
│  │ 🔍 mcp-web-search    Brave Search    Key: [BSA-xxx____] 🔑   │ │
│  └──────────────────────────────────────────────────────────────┘ │
│  ℹ️ Shared servers support Tool RAG for intelligent tool selection │
│                                                                    │
│  Your Servers (direct connection)                                  │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │ 📝 my-notion         https://notion-mcp.example.com          │ │
│  │                      Key: [secret_xxx________] 🔑       ✏️ 🗑️ │ │
│  │                                                              │ │
│  │ 📊 my-analytics      https://my-server.com/mcp               │ │
│  │                      Key: [api_key_xxx_______] 🔑       ✏️ 🗑️ │ │
│  └──────────────────────────────────────────────────────────────┘ │
│  ℹ️ Direct servers get TOON optimization but not Tool RAG          │
│                                                                    │
│  [+ Add MCP Server]                                                │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

## Changes to Core Repos

### Prerequisite: TOON Migration + User MCP Servers

Before implementing forge-cloud, complete the changes in [TOON_MIGRATION.md](./TOON_MIGRATION.md):
- **Part A:** Move TOON from armory to orchestrator
- **Part B:** Add user MCP server support to orchestrator and forge-ui

These changes benefit both local and cloud deployments.

### forge-orchestrator

**Minimal changes - add header-based key reading:**

```python
# config.py
class Settings(BaseSettings):
    key_source: Literal["env", "header"] = "env"  # Default: backward compatible

# orchestrator.py
def get_llm_key(self, request: Request) -> str:
    if self.settings.key_source == "header":
        key = request.headers.get("X-LLM-Key")
        if not key:
            raise HTTPException(401, "X-LLM-Key header required")
        return key
    return os.environ.get("OPENROUTER_API_KEY")

def get_mcp_keys(self, request: Request) -> dict:
    if self.settings.key_source == "header":
        keys_json = request.headers.get("X-MCP-Keys", "{}")
        return json.loads(keys_json)
    return {}  # Use env vars in MCP servers

# Support for user's direct MCP servers
def get_extra_mcp_servers(self, request: Request) -> list:
    servers_json = request.headers.get("X-Extra-MCP-Servers", "[]")
    return json.loads(servers_json)
```

**New: MCP routing for direct servers:**

```python
# mcp_router.py (new file)
class MCPRouter:
    def __init__(self, armory_url: str):
        self.armory = ArmoryClient(armory_url)
        self.direct_clients: dict[str, MCPClient] = {}

    async def setup_direct_servers(self, servers: list[dict]):
        """Configure user's direct MCP servers for this session."""
        for server in servers:
            self.direct_clients[server["name"]] = MCPClient(server["url"])

    async def call_tool(self, tool_name: str, params: dict, mcp_keys: dict) -> Any:
        # Check direct servers first
        for name, client in self.direct_clients.items():
            if await client.has_tool(tool_name):
                key = mcp_keys.get(name)
                return await client.call(tool_name, params, api_key=key)

        # Default: route through armory
        return await self.armory.call(tool_name, params, mcp_keys=mcp_keys)
```

### forge-armory

**No changes required** for cloud deployment.

Armory continues to:
- Aggregate shared MCP servers
- Provide Tool RAG
- Return JSON responses (TOON now in orchestrator)

### forge-ui

**No changes to existing forge-ui** - it remains for Docker/local deployments.

The cloud UI (forge-cloud-ui) is a separate application in the forge-cloud repo.

## Repository Structure

### New Repository: forge-cloud

```
forge-cloud/
├── gateway/                        # Python/FastAPI
│   ├── src/
│   │   └── forge_gateway/
│   │       ├── __init__.py
│   │       ├── main.py             # FastAPI app
│   │       ├── config.py           # Settings
│   │       ├── auth/
│   │       │   ├── __init__.py
│   │       │   ├── oauth.py        # GitHub OAuth
│   │       │   ├── jwt.py          # JWT handling
│   │       │   └── dependencies.py # Auth dependencies
│   │       ├── routes/
│   │       │   ├── __init__.py
│   │       │   ├── auth.py         # /auth/* endpoints
│   │       │   ├── user.py         # /api/user/* endpoints
│   │       │   ├── mcp.py          # /api/mcp-servers endpoints
│   │       │   └── proxy.py        # /api/chat proxy
│   │       └── db/
│   │           ├── __init__.py
│   │           ├── models.py       # SQLAlchemy models
│   │           └── database.py     # DB connection
│   ├── tests/
│   ├── Dockerfile
│   └── pyproject.toml
│
├── ui/                             # Vue.js (forked from forge-ui)
│   ├── src/
│   │   ├── views/
│   │   │   ├── Chat.vue            # From forge-ui (unchanged)
│   │   │   ├── McpSettings.vue     # From forge-ui (unchanged)
│   │   │   ├── Login.vue           # NEW (cloud-only)
│   │   │   ├── KeySettings.vue     # NEW (LLM key management)
│   │   │   └── Profile.vue         # NEW (cloud-only)
│   │   ├── composables/
│   │   │   ├── useAuth.ts          # NEW (cloud-only)
│   │   │   └── useKeys.ts          # NEW (LLM key localStorage)
│   │   ├── stores/
│   │   │   ├── mcpServers.ts       # From forge-ui (unchanged)
│   │   │   └── auth.ts             # NEW (cloud-only)
│   │   └── router/
│   │       └── index.ts            # Add auth guards
│   ├── Dockerfile
│   └── package.json
│
│   Note: MCP server management comes from forge-ui.
│   Cloud adds: auth, LLM key UI, user profiles.
│
├── k8s/                            # Kubernetes manifests
│   ├── base/
│   │   ├── namespace.yaml
│   │   ├── gateway/
│   │   │   ├── deployment.yaml
│   │   │   ├── service.yaml
│   │   │   └── configmap.yaml
│   │   ├── ui/
│   │   │   ├── deployment.yaml
│   │   │   └── service.yaml
│   │   ├── orchestrator/
│   │   │   ├── deployment.yaml
│   │   │   ├── service.yaml
│   │   │   └── configmap.yaml
│   │   ├── armory/
│   │   │   ├── deployment.yaml
│   │   │   ├── service.yaml
│   │   │   └── configmap.yaml
│   │   ├── mcp-servers/
│   │   │   ├── weather.yaml
│   │   │   └── web-search.yaml
│   │   ├── postgres/
│   │   │   ├── deployment.yaml
│   │   │   ├── service.yaml
│   │   │   └── pvc.yaml
│   │   └── ingress.yaml
│   ├── overlays/
│   │   ├── dev/                    # Local k3s development
│   │   │   └── kustomization.yaml
│   │   └── prod/                   # Production VPS
│   │       ├── kustomization.yaml
│   │       ├── secrets.yaml        # Sealed secrets
│   │       └── ingress-patch.yaml
│   └── kustomization.yaml
│
├── scripts/
│   ├── setup-cluster.sh            # k3s installation
│   ├── deploy.sh                   # Deploy to cluster
│   └── local-dev.sh                # Local development setup
│
├── docker-compose.yaml             # Local development (non-k8s)
├── .env.example
└── README.md
```

## API Specification

### Authentication Endpoints

```yaml
# /auth/github - Start OAuth flow
GET /auth/github
Response: 302 Redirect to GitHub

# /auth/github/callback - OAuth callback
GET /auth/github/callback?code=xxx
Response: 302 Redirect to / with Set-Cookie: jwt=xxx

# /auth/logout - Logout
POST /auth/logout
Response: 200 OK with Set-Cookie: jwt=; expires=...

# /auth/me - Get current user
GET /auth/me
Headers: Authorization: Bearer <jwt>
Response:
{
  "id": "uuid",
  "username": "johndoe",
  "email": "john@example.com",
  "avatar_url": "https://..."
}
```

### User Endpoints

```yaml
# /api/user/preferences - Get/update preferences
GET /api/user/preferences
Response:
{
  "theme": "dark",
  "use_toon": true
}

PUT /api/user/preferences
Body: { "theme": "light" }
Response: { "theme": "light", "use_toon": true }
```

### MCP Server Endpoints

```yaml
# /api/mcp-servers - List all MCP servers
GET /api/mcp-servers
Response:
{
  "shared": [
    {"name": "mcp-weather", "description": "Weather data", "needs_key": false},
    {"name": "mcp-web-search", "description": "Brave Search", "needs_key": true}
  ],
  "user": [
    {"name": "my-notion", "url": "https://notion-mcp.example.com"}
  ]
}

# /api/mcp-servers - Add user MCP server
POST /api/mcp-servers
Body:
{
  "name": "my-notion",
  "url": "https://notion-mcp.example.com",
  "description": "My Notion workspace"
}
Response: 201 Created

# /api/mcp-servers/:name - Update user MCP server
PUT /api/mcp-servers/my-notion
Body: { "url": "https://new-url.com" }
Response: 200 OK

# /api/mcp-servers/:name - Delete user MCP server
DELETE /api/mcp-servers/my-notion
Response: 204 No Content
```

### Chat Proxy Endpoint

```yaml
# /api/chat - Proxy to orchestrator
POST /api/chat
Headers:
  Authorization: Bearer <jwt>
  X-LLM-Key: sk-or-v1-xxx
  X-MCP-Keys: {"mcp-web-search": "BSA-xxx", "my-notion": "secret_xxx"}
Body:
{
  "message": "What's the weather in London?",
  "conversation_id": "optional-uuid"
}
Response: SSE stream (proxied from orchestrator)
```

## Kubernetes Deployment

### Cluster Setup (k3s)

```bash
# Install k3s on VPS
curl -sfL https://get.k3s.io | sh -

# Get kubeconfig
sudo cat /etc/rancher/k3s/k3s.yaml > ~/.kube/config

# Verify
kubectl get nodes
```

### Traefik Ingress Configuration

k3s comes with Traefik pre-installed. Configure for the domain:

```yaml
# k8s/base/ingress.yaml
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: forge-ingress
  namespace: forge
spec:
  entryPoints:
    - websecure
  routes:
    # UI - serve Vue SPA
    - match: Host(`agentic-forge.compulife.com.pk`)
      kind: Rule
      services:
        - name: forge-cloud-ui
          port: 80
      priority: 1

    # API - gateway endpoints
    - match: Host(`agentic-forge.compulife.com.pk`) && PathPrefix(`/api`)
      kind: Rule
      services:
        - name: forge-gateway
          port: 8000
      priority: 10

    # Auth - OAuth endpoints
    - match: Host(`agentic-forge.compulife.com.pk`) && PathPrefix(`/auth`)
      kind: Rule
      services:
        - name: forge-gateway
          port: 8000
      priority: 10

    # Admin - Armory UI (IP restricted)
    - match: Host(`agentic-forge.compulife.com.pk`) && PathPrefix(`/admin`)
      kind: Rule
      services:
        - name: forge-armory
          port: 4043
      middlewares:
        - name: admin-ip-whitelist
        - name: strip-admin-prefix
      priority: 10

  tls:
    certResolver: letsencrypt

---
# IP whitelist for admin access
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: admin-ip-whitelist
  namespace: forge
spec:
  ipWhiteList:
    sourceRange:
      - "YOUR.IP.ADDRESS/32"

---
# Strip /admin prefix
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: strip-admin-prefix
  namespace: forge
spec:
  stripPrefix:
    prefixes:
      - /admin
```

### Let's Encrypt Certificate

```yaml
# k8s/base/cert-manager.yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: your-email@example.com
    privateKeySecretRef:
      name: letsencrypt-key
    solvers:
      - http01:
          ingress:
            class: traefik
```

### Service Deployments

Example deployment for forge-gateway:

```yaml
# k8s/base/gateway/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: forge-gateway
  namespace: forge
spec:
  replicas: 2
  selector:
    matchLabels:
      app: forge-gateway
  template:
    metadata:
      labels:
        app: forge-gateway
    spec:
      containers:
        - name: gateway
          image: ghcr.io/agentic-forge/forge-gateway:latest
          ports:
            - containerPort: 8000
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: forge-secrets
                  key: database-url
            - name: GITHUB_CLIENT_ID
              valueFrom:
                secretKeyRef:
                  name: forge-secrets
                  key: github-client-id
            - name: GITHUB_CLIENT_SECRET
              valueFrom:
                secretKeyRef:
                  name: forge-secrets
                  key: github-client-secret
            - name: JWT_SECRET
              valueFrom:
                secretKeyRef:
                  name: forge-secrets
                  key: jwt-secret
            - name: ORCHESTRATOR_URL
              value: "http://forge-orchestrator:4041"
            - name: ARMORY_URL
              value: "http://forge-armory:4042"
          resources:
            limits:
              memory: "256Mi"
              cpu: "500m"
            requests:
              memory: "128Mi"
              cpu: "100m"
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 10
            periodSeconds: 30
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 5
            periodSeconds: 10
```

## Implementation Phases

### Phase 0: Prerequisites (Before Cloud Work)

**Duration: 2-3 days**

Complete the changes in [TOON_MIGRATION.md](./TOON_MIGRATION.md):

1. **Part A: TOON Migration** (~1 day)
   - Move TOON from armory to orchestrator
   - Remove TOON from armory
   - Test TOON functionality

2. **Part B: User MCP Servers** (~1-2 days)
   - Add MCP router to orchestrator
   - Add MCP server management UI to forge-ui
   - Add header-based key reading to orchestrator
   - Test user MCP server functionality

These changes benefit local/Docker users immediately.

### Phase 1: Infrastructure Setup

**Duration: 1-2 days**

1. Provision VPS at Contabo (8GB RAM, 4 vCPU recommended)
2. Install k3s
3. Configure Traefik ingress
4. Set up cert-manager for Let's Encrypt
5. Configure DNS (agentic-forge.compulife.com.pk → VPS IP)

### Phase 2: Gateway Service

**Duration: 2-3 days**

1. Create forge-cloud repository
2. Implement forge-gateway:
   - FastAPI application structure
   - GitHub OAuth flow
   - JWT issuance and validation
   - PostgreSQL models (users, preferences, mcp_servers)
   - Proxy endpoints to orchestrator
3. Write tests
4. Create Dockerfile

### Phase 3: Cloud UI

**Duration: 2-3 days**

1. Fork forge-ui as base
2. Add authentication:
   - Login/logout views
   - Auth composable
   - Router guards
3. Add settings views:
   - API key management (localStorage)
   - MCP server management
   - User preferences
4. Update chat to include keys in requests
5. Create Dockerfile

### Phase 4: Kubernetes Manifests

**Duration: 1-2 days**

1. Create base manifests for all services
2. Create kustomize overlays for dev/prod
3. Set up sealed secrets for sensitive data
4. Test local deployment with k3s

### Phase 5: Deployment & Testing

**Duration: 1-2 days**

1. Deploy to production VPS
2. End-to-end testing
3. Fix issues
4. Document deployment process

### Phase 6: Polish & Documentation

**Duration: 1 day**

1. Add monitoring (basic health checks)
2. Update landing page with demo link
3. Write user documentation
4. Create getting started guide

## Total Estimated Effort

| Phase | Effort |
|-------|--------|
| Phase 0: Prerequisites (TOON + User MCP) | 2-3 days |
| Phase 1: Infrastructure | 1-2 days |
| Phase 2: Gateway | 2-3 days |
| Phase 3: Cloud UI | 2-3 days |
| Phase 4: K8s Manifests | 1-2 days |
| Phase 5: Deployment | 1-2 days |
| Phase 6: Polish | 1 day |
| **Total** | **10-16 days** |

Note: Phase 0 (Prerequisites) provides value to local/Docker users immediately, even before cloud deployment is complete.

## Success Criteria

1. User can visit agentic-forge.compulife.com.pk and log in with GitHub
2. User can configure their OpenRouter API key
3. User can chat with the agent using their own key
4. User can add their own MCP servers
5. Admin can access armory UI for global configuration
6. All communication over HTTPS
7. Keys never stored on server

## Future Enhancements (Post-MVP)

1. **Google OAuth** - Additional login option
2. **Rate limiting** - Prevent abuse
3. **Usage analytics** - Track feature usage (privacy-respecting)
4. **Multi-node cluster** - For higher availability
5. **Helm chart** - Package for easy deployment by others
6. **Tool RAG for user servers** - Federated tool search

## Related Documents

- [TOON_MIGRATION.md](./TOON_MIGRATION.md) - Prerequisite: Move TOON to orchestrator
- [VISION.md](./VISION.md) - Overall project vision
- [MVP_PLAN.md](../../MVP_PLAN.md) - Current MVP status
