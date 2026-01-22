# Blog Posts Plan: Tool RAG Series

This document outlines the planned blog posts about Tool RAG for the Agentic Forge website.

## Pre-Publication Checklist

> **IMPORTANT:** Before writing the blog posts, collect uniform comparison data.
>
> - [ ] Choose a single model for all tests (e.g., `google/gemini-2.0-flash`)
> - [ ] Create 3 conversations with the same query: "What is the weather like in Islamabad, Pakistan today?"
>   - [ ] `conversation-comparison-normal.json` - TOON off, RAG off
>   - [ ] `conversation-comparison-toon.json` - TOON on, RAG off
>   - [ ] `conversation-comparison-rag.json` - TOON on, RAG on
> - [ ] Update `tool-rag-comparison-data.md` with the uniform data
> - [ ] Update token numbers in Blog Post 2 outline below

---

## Blog Post 1: Introducing Tool RAG - Dynamic Tool Discovery for AI Agents

### Purpose
Introduce the concept of Tool RAG and explain why it matters for building efficient AI agents.

### Target Audience
- AI/ML engineers building agent systems
- Developers using MCP or function calling
- Teams looking to optimize LLM costs

### Outline

#### 1. The Problem: Tool Overload
- Traditional approach: Load all tools into context upfront
- Problems:
  - Context window consumed by unused tool definitions
  - Cost increases with tool count
  - Model confusion with too many similar tools
  - Doesn't scale as tool libraries grow

#### 2. What is Tool RAG?
- Retrieval-Augmented Generation applied to tool selection
- Instead of loading all tools, use semantic search to find relevant tools on-demand
- Reference: ToolRAG paper (https://arxiv.org/html/2509.20386)
- Key insight: 3x improvement in tool accuracy, 50% prompt reduction

#### 3. How It Works (Architecture)
- **search_tools meta-tool** - The only tool loaded initially
- **Vector embeddings** - Tool descriptions embedded using sentence-transformers
- **Semantic search** - Model describes what it needs, gets matching tools
- **Dynamic loading** - Discovered tools available in subsequent turns

#### 4. Implementation in Agentic Forge
- Forge Armory's `/mcp?mode=rag` endpoint
- The search_tools tool specification
- Capability manifest with `{{TOOL_LIST}}` placeholder
- Auto-continue for seamless UX

#### 5. When to Use Tool RAG
- Large tool libraries (10+ tools)
- Varied task types requiring different tool subsets
- Cost-sensitive applications
- Context-limited scenarios

### Visual Assets Needed

1. **Architecture Diagram (SVG)**
   - Traditional: LLM ← All Tools
   - Tool RAG: LLM ← search_tools ← Vector DB ← All Tools

2. **Flow Diagram (SVG)**
   - User query → search_tools → discovered tools → tool execution → response

3. **Screenshots**
   - Armory Tool RAG settings page (`/ui/settings/tool-rag`)
   - forge-ui with RAG toggle enabled
   - search_tools result showing discovered tools

### Code Examples to Include

```python
# Example: search_tools call
{
    "name": "search_tools",
    "arguments": {
        "query": "get current weather for a city"
    }
}

# Example: search_tools response
{
    "tools": [
        {
            "name": "weather__get_current_weather",
            "description": "Get current weather conditions...",
            "inputSchema": { ... }
        }
    ],
    "total_matches": 5
}
```

### Call to Action
- Try Tool RAG in Agentic Forge
- Link to GitHub repos
- Link to part 2 (performance comparison)

---

## Blog Post 2: TOON + Tool RAG: Measuring Token Savings in Practice

> **Note:** Update title with actual percentage once uniform data is collected (preliminary showed ~58%)

### Purpose
Show real-world performance data comparing different optimization strategies.

### Target Audience
- Engineers evaluating optimization techniques
- Teams concerned about LLM costs
- Anyone who read Part 1

### Outline

#### 1. Recap: Two Optimization Strategies
- **TOON Format** - Token-efficient serialization for tool results
- **Tool RAG** - Dynamic tool discovery to reduce context
- Question: How much do they actually save?

#### 2. Test Setup
- Query: "What is the weather like in Islamabad, Pakistan?"
- Three configurations tested:
  1. Normal tool calling (baseline)
  2. TOON format only
  3. TOON + Tool RAG
- Same task, different optimization levels

#### 3. Results

> **Note:** Replace with uniform data before publishing. Numbers below are from preliminary tests with different models.

| Configuration | Prompt Tokens | Reduction |
|---------------|---------------|-----------|
| Normal | _TBD_ | baseline |
| TOON Only | _TBD_ | _TBD_ |
| TOON + RAG | _TBD_ | _TBD_ |

#### 4. Breaking Down the Savings

**TOON Format Savings (~19%)**
- Before: `{"temperature": 15.4, "units": {"temperature": "°C"}}`
- After: `temperature: 15.4\nunits:\n  temperature: °C`

**Tool RAG Savings (~47% additional)**
- Before: 9 tool definitions in context (~3000 tokens)
- After: 1 tool (search_tools) + discovered tools on demand (~500 tokens)

#### 5. The Compound Effect
- Individual optimizations are good
- Combined optimizations are multiplicative
- 58% reduction means:
  - Longer conversations before hitting limits
  - Lower API costs
  - Faster response times (less to process)

#### 6. Trade-offs and Considerations
- Extra round-trip for tool discovery (mitigated by auto-continue)
- Setup complexity (vector database, embeddings)
- Best for: Large tool libraries, cost-sensitive apps
- Overkill for: Small fixed tool sets, latency-critical apps

### Visual Assets Needed

1. **Bar Chart (SVG)**
   - Comparing token usage across 3 configurations
   - Clear visual of 58% reduction

2. **Side-by-side Code Comparison**
   - Normal JSON tool result vs TOON format

3. **Screenshots**
   - forge-ui conversation with tool RAG (existing: `forge-ui-tool-rag.png`)
   - forge-ui conversation with TOON only (existing: `forge-ui-toon.png`)
   - Token usage display in UI

4. **Pie Charts (optional)**
   - Where tokens go: system prompt vs tools vs messages vs response

### Data Tables to Include
- Full comparison table from `tool-rag-comparison-data.md` (use the **Uniform Comparison Data** section, not preliminary data)
- Cost projections (e.g., "At $3/1M tokens, this saves $X per 1000 queries")

### Call to Action
- Try both optimizations together
- Link to TOON format spec
- Link to Agentic Forge setup guide

---

## Additional Assets to Create

### SVG Diagrams

1. **tool-rag-architecture.svg**
   - Shows the flow from LLM through search_tools to vector DB to tool registry

2. **tool-rag-flow.svg**
   - Sequence diagram: User → LLM → search_tools → discovered tools → execute → response

3. **token-comparison-chart.svg**
   - Bar chart with 3 bars showing token usage

4. **toon-vs-json.svg**
   - Visual comparison of JSON vs TOON format

### Screenshots to Capture

1. **forge-armory-tool-rag-settings.png**
   - The Tool RAG configuration page in Armory admin

2. **forge-ui-rag-toggle-detail.png**
   - Close-up of the RAG toggle button in ChatInput

3. **forge-ui-search-tools-result.png**
   - Showing the search_tools call and discovered tools

4. **forge-ui-normal-tools-panel.png**
   - Tools panel with all tools loaded (for comparison)

5. **forge-ui-rag-tools-panel.png**
   - Tools panel showing only search_tools

---

## Publication Schedule

1. **Blog Post 1** - Publish first to introduce the concept
2. **Wait 1-2 weeks** - Let readers digest
3. **Blog Post 2** - Follow up with real performance data

## Technical Requirements

- VitePress blog section in agentic-forge.github.io
- Syntax highlighting for code blocks
- Image optimization for screenshots
- SVG hosting for diagrams
- Mobile-responsive tables

---

## Notes

- All data from actual test runs (see `tool-rag-comparison-data.md`)
- Screenshots should use consistent theme (dark mode)
- Diagrams should match Agentic Forge brand colors (violet primary)
- Include links to relevant source code in GitHub
