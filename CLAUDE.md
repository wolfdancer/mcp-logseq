# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

MCP server for LogSeq that enables Claude to interact with LogSeq knowledge bases through the LogSeq HTTP API. The server implements 6 core tools (list_pages, get_page_content, create_page, update_page, delete_page, search) that bridge Claude's capabilities with LogSeq's plugin API.

## Development Commands

### Setup and Installation
```bash
# Install dependencies
uv sync

# Install with development dependencies
uv sync --dev
```

### Testing
```bash
# Run all tests (unit + integration)
uv run pytest

# Run with verbose output
uv run pytest -v

# Run specific test categories
uv run pytest tests/unit/          # Unit tests only
uv run pytest tests/integration/   # Integration tests only

# Run with coverage
uv run pytest --cov=mcp_logseq --cov-report=html
```

### Type Checking
```bash
# Run type checker
uv run pyright
```

### Local Development Testing
```bash
# Test LogSeq API connection directly
uv run python -c "
from mcp_logseq.logseq import LogSeq
api = LogSeq(api_key='your_token')
print(f'Connected! Found {len(api.list_pages())} pages')
"

# Debug with MCP Inspector
npx @modelcontextprotocol/inspector \
  uv run --directory /path/to/mcp-logseq mcp-logseq
```

### Building and Distribution
```bash
# Build the package
uv build

# Publish to PyPI (requires credentials)
uv publish
```

## Architecture

### Three-Layer Design

1. **Server Layer** ([server.py](src/mcp_logseq/server.py))
   - MCP server initialization and stdio communication
   - Tool registration and request routing
   - Comprehensive logging (stderr + `~/.cache/mcp-logseq/mcp_logseq.log`)
   - Environment validation (requires `LOGSEQ_API_TOKEN`)

2. **Tool Handler Layer** ([tools.py](src/mcp_logseq/tools.py))
   - Each tool implemented as a `ToolHandler` subclass
   - Two required methods: `get_tool_description()` returns MCP Tool schema, `run_tool(args)` executes logic
   - Response formatting: Converts LogSeq API responses into Claude-friendly TextContent
   - Error handling with user-friendly messages

3. **API Client Layer** ([logseq.py](src/mcp_logseq/logseq.py))
   - JSON-RPC client for LogSeq HTTP API
   - All requests go to `POST /api` with Bearer token authentication
   - Multi-step operations: Page creation, content retrieval, updates combine multiple API calls
   - Timeout handling: (3s connect, 6s read)

### LogSeq API Integration

The LogSeq HTTP API uses JSON-RPC pattern:
```python
requests.post(
    url,
    headers={'Authorization': f'Bearer {api_key}'},
    json={
        "method": "logseq.Editor.methodName",
        "args": [arg1, arg2, ...]
    }
)
```

Key API methods used:
- `logseq.Editor.getAllPages()` - List all pages
- `logseq.Editor.getPage(pageName)` - Get page metadata
- `logseq.Editor.getPageBlocksTree(pageName)` - Get page content blocks
- `logseq.Editor.createPage(title, properties, options)` - Create new page
- `logseq.Editor.appendBlockInPage(pageName, content)` - Add content
- `logseq.Editor.updatePage(pageName, properties)` - Update properties
- `logseq.Editor.deletePage(pageName)` - Delete page
- `logseq.search(query, options)` - Search across graph

See [LOGSEQ_API_ARCHITECTURE.md](LOGSEQ_API_ARCHITECTURE.md) for detailed API documentation.

### Content Retrieval Pattern

Getting complete page content requires combining multiple API calls:
```python
# 1. Get page metadata (includes UUID)
page_info = api.get_page(page_name)

# 2. Get hierarchical block structure
blocks = api.get_page_blocks_tree(page_name)

# 3. Get page properties
properties = api.get_page_properties(page_name)
```

This pattern is implemented in `LogSeq.get_page_content()`.

### Page Creation Pattern

Creating a page with content:
```python
# 1. Create page with empty first block
api.create_page(title, {}, {"createFirstBlock": True})

# 2. Append content if provided
if content:
    api.append_block_in_page(title, content)
```

## Adding New Tools

To add a new MCP tool:

1. **Create ToolHandler in [tools.py](src/mcp_logseq/tools.py)**
   ```python
   class NewToolHandler(ToolHandler):
       def __init__(self):
           super().__init__("tool_name")

       def get_tool_description(self) -> Tool:
           return Tool(
               name=self.name,
               description="Tool description",
               inputSchema={
                   "type": "object",
                   "properties": {...},
                   "required": [...]
               }
           )

       def run_tool(self, args: dict) -> list[TextContent]:
           # Implementation
           pass
   ```

2. **Add API method if needed in [logseq.py](src/mcp_logseq/logseq.py)**
   ```python
   def new_operation(self, arg: str) -> Any:
       url = self.get_base_url()
       response = requests.post(
           url,
           headers=self._get_headers(),
           json={
               "method": "logseq.Editor.methodName",
               "args": [arg]
           },
           verify=self.verify_ssl,
           timeout=self.timeout
       )
       response.raise_for_status()
       return response.json()
   ```

3. **Register in [server.py](src/mcp_logseq/server.py)**
   ```python
   add_tool_handler(tools.NewToolHandler())
   ```

4. **Write tests**
   - Unit tests in `tests/unit/test_tool_handlers.py` (using `responses` library for mocking)
   - Integration tests in `tests/integration/test_mcp_server.py`

## Testing Strategy

- **Unit tests**: Test individual components with mocked HTTP responses (uses `responses` library)
- **Integration tests**: Test MCP server functionality end-to-end
- **50+ comprehensive tests** covering all tools and edge cases
- Mock responses simulate LogSeq API behavior
- Test both success and error paths

## Environment Configuration

Required environment variables:
- `LOGSEQ_API_TOKEN` (required): Bearer token from LogSeq
- `LOGSEQ_API_URL` (optional): API endpoint, defaults to `http://localhost:12315`

Load via `.env` file or system environment. The server validates token presence on startup.

## Logging

- **stderr**: Real-time logs for debugging
- **File**: Persistent logs at `~/.cache/mcp-logseq/mcp_logseq.log`
- **Log levels**: DEBUG for verbose info, INFO for operations, ERROR for failures
- All tool calls and API interactions are logged

## Important Implementation Notes

- **Validation**: `delete_page()` and `update_page()` pre-validate page existence by listing all pages
- **Error handling**: User-friendly error messages with emoji indicators (✅ ❌ 📋 etc.)
- **Type hints**: All functions use type hints for parameters and return values
- **Block structure**: Blocks can be dicts with nested structure or simple strings
- **Journal pages**: Filterable via `include_journals` parameter in list_pages
- **Search limitations**: Native search via `logseq.search` API method (see LOGSEQ_API_ARCHITECTURE.md)
