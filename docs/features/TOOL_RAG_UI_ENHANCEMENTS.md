# Feature Request: Tool RAG UI Enhancements

**Related to:** [Tool RAG Implementation](../TOOL_RAG.md)
**Components:** forge-ui, forge-orchestrator
**Priority:** Post-MVP Enhancement

## Overview

After implementing core Tool RAG functionality, forge-ui needs enhancements to provide better visibility and control over tool handling. This document describes two related features.

## Feature 1: Tool Calling Toggle ✅ IMPLEMENTED

### Problem

Currently, tools are always loaded when available. This inflates context size even for conversations that don't need tools (simple Q&A, explanations, etc.).

### Solution

Add a master toggle to enable/disable tool calling entirely.

### Implementation Status

**Completed** - The tool calling toggle has been implemented with the following design:

#### UI Location: Input Header (Advanced Mode Only)

The toggle is placed in the input header area above the message textarea, visible only in advanced mode. This location:
- Provides easy per-message control
- Is visible when composing a message
- Can accommodate future options (like RAG mode)

```
┌─────────────────────────────────────────────────────────┐
│ [● Tools]                          <- Input Header      │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Type a message...                                      │
│                                                    [➤]  │
└─────────────────────────────────────────────────────────┘
```

#### Visual Design

- Pill-shaped button with status dot indicator
- Green dot with glow when enabled
- Muted gray dot when disabled
- Primary color (violet) border/background tint when enabled
- Uses PrimeVue CSS variables for light/dark mode support

#### Behavior

| Mode | Tool Calling | What LLM Sees |
|------|--------------|---------------|
| Basic | Always ON | All tools from Armory |
| Advanced (toggle ON) | Enabled | All tools from Armory |
| Advanced (toggle OFF) | Disabled | No tools |

#### Files Modified

- `forge-ui/src/components/ChatInput.vue` - Input header with toggle
- `forge-ui/src/composables/useConversation.ts` - Setting logic, API request
- `forge-ui/src/types/conversation.ts` - `enableToolCalling` in AdvancedViewSettings
- `forge-orchestrator/src/forge_orchestrator/server.py` - `enable_tools` in ChatRequest
- `forge-orchestrator/src/forge_orchestrator/orchestrator.py` - Conditional toolset loading

#### API

Request body includes:
```json
{
  "user_message": "...",
  "enable_tools": true  // or false
}
```

### Future: RAG Mode Integration

When Tool RAG is implemented, the input header will be extended:

```
┌─────────────────────────────────────────────────────────┐
│ [● Tools]  [RAG Mode]              <- Input Header      │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Type a message...                                      │
│                                                    [➤]  │
└─────────────────────────────────────────────────────────┘
```

- **RAG Mode toggle**: Only visible when Tools is enabled
- Similar pill-button styling for consistency

| Tools | RAG Mode | What LLM Sees |
|-------|----------|---------------|
| OFF | - | No tools |
| ON | OFF | All tools from Armory |
| ON | ON | `search_tools` meta-tool only |

---

## Feature 2: Dynamic Tools View for RAG Mode

### Problem

In RAG mode, the LLM starts with only `search_tools`. As the conversation progresses, it may call `search_tools` multiple times and accumulate discovered tools. The current "Available Tools" view in advanced mode doesn't reflect this dynamic state.

### Current Behavior (Normal Mode)

The tools panel shows all tools from Armory - static throughout the conversation.

### Needed Behavior (RAG Mode)

Show the tools the LLM currently "knows about":

1. **Initial state**: Only `search_tools`
2. **After first search**: `search_tools` + tools returned from that search
3. **After more searches**: `search_tools` + union of all discovered tools

### UI Design

```
┌─────────────────────────────────────┐
│ Available Tools (RAG Mode)          │
├─────────────────────────────────────┤
│ ⚡ search_tools          [built-in] │
│    "Search for tools by query"      │
├─────────────────────────────────────┤
│ Discovered this conversation:       │
│ ├─ mcp-hotels__search_hotels        │
│ ├─ mcp-hotels__book_hotel           │
│ └─ mcp-weather__get_forecast        │
│                                     │
│ 3 tools discovered via 2 searches   │
└─────────────────────────────────────┘
```

### State Management

forge-ui manages conversation context. For RAG mode, track:

```typescript
interface ConversationState {
  // ... existing fields
  toolMode: 'normal' | 'rag';
  discoveredTools: Tool[];  // Tools returned from search_tools calls
  searchCount: number;      // How many times search_tools was called
}
```

When a `search_tools` call completes, extract the returned tools and add to `discoveredTools` (deduplicated).

### Benefits

- **Transparency**: Users see what tools the LLM has discovered
- **Debugging**: Understand why the LLM did/didn't use certain tools
- **Educational**: Shows how RAG mode progressively discovers capabilities
- **Verification**: Confirm `search_tools` is working correctly

### Implementation Notes

- Parse tool call results to extract tool definitions
- Deduplicate by tool name
- Clear `discoveredTools` when starting new conversation
- Consider showing which search query discovered each tool (advanced)

---

## Implementation Order

1. ~~**Tool Calling Toggle**~~ ✅ Completed
2. **RAG Mode Toggle** - Add to input header when Tool RAG backend is ready
3. **Dynamic Tools View** - More complex, requires state tracking

## Related Work

- Tool RAG core implementation in Armory
- Orchestrator mode handling
- Existing Advanced View in forge-ui

## Open Questions

1. Should discovered tools persist across page refreshes? (Probably yes, with conversation)
2. Should there be a "clear discovered tools" button?
3. Should we show similarity scores in the UI? (We decided not to expose them, but UI-only display could be useful for debugging)
