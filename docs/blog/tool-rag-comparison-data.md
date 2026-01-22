# Tool RAG Token Usage Comparison Data

This document contains the raw comparison data for blog posts about Tool RAG efficiency.

## Important: Data Collection Notes

> **ACTION REQUIRED:** The preliminary data below uses different models, which makes comparison less valid since tokenization varies between models. Before publishing blog posts, collect new data using the **same model** for all three configurations.
>
> **Recommended test setup:**
> - Model: `google/gemini-2.0-flash` or `deepseek/deepseek-chat` (pick one, use for all)
> - Query: "What is the weather like in Islamabad, Pakistan today?"
> - Three conversations:
>   1. Normal tool calling (TOON off, RAG off)
>   2. TOON only (TOON on, RAG off)
>   3. TOON + RAG (TOON on, RAG on)
> - Save as: `conversation-comparison-normal.json`, `conversation-comparison-toon.json`, `conversation-comparison-rag.json`

---

## Test Query

**Query:** "What is the weather like in Islamabad, Pakistan today?"

This query was tested across three configurations to measure token usage differences.

---

## Preliminary Data (Different Models - For Reference Only)

The data below is from early testing with different models. Use for directional guidance only.

### Configuration 1: Normal Tool Calling (Baseline)

**Source:** `data/conversation-mcp-weather.json`

| Metric | Value |
|--------|-------|
| Model | deepseek/deepseek-v3.2 |
| Total Tokens | 7,476 |
| Prompt Tokens | 7,180 |
| Completion Tokens | 296 |
| TOON Format | No |
| Tool RAG | No |
| Tools Loaded | All available tools |

**Tool Result Format:** Raw JSON with `CallToolResult` wrapper
```
CallToolResult(content=[TextContent(type='text', text='{"location":"Islamabad, Pakistan","coordinates":[33.72148,73.04329],"timezone":"Asia/Karachi","time":"2026-01-10T04:30","temperature":5.6,"feels_like":3.3,"humidity":88,"weather_code":0,"weather_description":"Clear sky",...}', annotations=None, meta=None)], structured_content={...}, meta=None, data=Root(...), is_error=False)
```

### Configuration 2: TOON Format Only

**Source:** `data/conversation-toon.json`

| Metric | Value |
|--------|-------|
| Model | moonshotai/kimi-k2-0905 |
| Total Tokens | 5,925 |
| Prompt Tokens | 5,786 |
| Completion Tokens | 139 |
| TOON Format | Yes |
| Tool RAG | No |
| Tools Loaded | 9 tools (4 weather + 5 web_search) |

**Tool Result Format:** TOON notation
```
location: "Islamabad, Pakistan"
coordinates[2]: 33.72148,73.04329
timezone: Asia/Karachi
time: "2026-01-19T08:00"
temperature: 10.7
feels_like: 8.7
humidity: 69
weather_code: 3
weather_description: Overcast
wind_speed: 5.5
wind_direction: 79
wind_direction_compass: E
pressure: 1017.3
units:
  temperature: °C
  wind_speed: km/h
  pressure: hPa
  precipitation: mm
```

### Configuration 3: TOON + Tool RAG

**Source:** `data/conversation-tool-rag.json`

| Metric | Value |
|--------|-------|
| Model | google/gemini-3-flash-preview |
| Total Tokens | 3,120 |
| Prompt Tokens | 3,045 |
| Completion Tokens | 75 |
| TOON Format | Yes |
| Tool RAG | Yes |
| Tools Loaded | 1 tool (search_tools) |

**Flow:**
1. Model calls `search_tools` with query "get current weather for a specific city"
2. Gets 5 matching tools returned
3. Auto-continue triggers second iteration with discovered tools
4. Model calls `weather__get_current_weather` with city="Islamabad", country="Pakistan"
5. Returns weather result in TOON format

### Preliminary Comparison Summary

| Configuration | Prompt Tokens | vs Normal | vs TOON Only |
|---------------|---------------|-----------|--------------|
| Normal Tool Calling | 7,180 | baseline | - |
| TOON Only | 5,786 | -19.4% | baseline |
| TOON + Tool RAG | 3,045 | -57.6% | -47.4% |

## Key Insights

### Why Normal Tool Calling Uses So Many Tokens

1. **All tool definitions loaded upfront** - Every tool schema is included in the system prompt
2. **Verbose tool results** - Raw JSON with metadata wrappers
3. **Redundant information** - Tools the model will never use still consume context

### Why TOON Reduces Tokens

1. **Compact notation** - Key-value pairs instead of nested JSON
2. **Implicit typing** - No `"type": "string"` declarations
3. **Array shorthand** - `coordinates[2]: 33.72,73.04` vs `"coordinates": [33.72, 73.04]`

### Why Tool RAG Provides Additional Savings

1. **Minimal initial context** - Only `search_tools` meta-tool loaded (~200 tokens vs ~3000+)
2. **On-demand discovery** - Tools fetched only when needed
3. **Semantic search** - Model describes what it needs, gets relevant tools
4. **Scales with tool count** - Savings increase as more tools are available

---

## Uniform Comparison Data (Same Model - FOR BLOG POSTS)

> **TODO:** Collect this data before writing blog posts.

### Test Configuration

- **Model:** _TBD (use same for all three)_
- **Query:** "What is the weather like in Islamabad, Pakistan today?"
- **Date collected:** _TBD_

### Results

| Configuration | Source File | Prompt Tokens | Completion Tokens | Total Tokens | vs Normal |
|---------------|-------------|---------------|-------------------|--------------|-----------|
| Normal (baseline) | `conversation-comparison-normal.json` | _TBD_ | _TBD_ | _TBD_ | - |
| TOON only | `conversation-comparison-toon.json` | _TBD_ | _TBD_ | _TBD_ | _TBD_ |
| TOON + RAG | `conversation-comparison-rag.json` | _TBD_ | _TBD_ | _TBD_ | _TBD_ |

---

## Caveats

- The preliminary data uses different models - **do not use for blog posts**
- The number of tools loaded affects the baseline significantly
- RAG adds one extra tool call (search_tools) but net savings are substantial
- Auto-continue eliminates the need for user intervention between discovery and execution

## Screenshots Available

- `screens/forge-ui-tool-rag.png` - forge-ui with RAG toggle enabled
- `screens/forge-ui-toon.png` - forge-ui with TOON format
- `screens/forge-armory-tools.png` - Armory admin tools panel

## Additional Screenshots Needed

For comprehensive blog posts, we should capture:

1. **Armory Tool RAG Settings** - `/ui/settings/tool-rag` page showing configuration
2. **Side-by-side comparison** - Normal vs TOON vs RAG tool results
3. **Token usage visualization** - Bar chart comparing the three configurations
4. **Tool discovery flow** - Showing search_tools call and response
5. **RAG toggle states** - ChatInput with RAG enabled/disabled
