# Installing FarOut MCP Server (v2.0.0)

FarOut is a keyless, read-only, remote Streamable HTTP MCP server hosted at:

- **Endpoint:** `https://farout.now/api/mcp`
- **Transport:** Streamable HTTP (JSON-RPC 2.0, stateless POST, MCP 2025-03-26)
- **Authentication:** None required (no API key, no account)
- **Official MCP Registry:** `now.farout/experiences` (v2.0.0)

No local build, Node package, Python environment, or credentials are required. Add the remote server URL directly to your MCP client configuration.

## Cline / Claude Desktop / Cursor / Windsurf / VS Code

Add the following entry to your MCP settings JSON (`cline_mcp_settings.json`, `claude_desktop_config.json`, `.cursor/mcp.json`, or `mcp_config.json`):

```json
{
  "mcpServers": {
    "farout": {
      "url": "https://farout.now/api/mcp",
      "type": "streamableHttp"
    }
  }
}
```

If your client only supports the simpler remote URL format:

```json
{
  "mcpServers": {
    "farout": {
      "url": "https://farout.now/api/mcp"
    }
  }
}
```

## Claude Code

```bash
claude mcp add --transport http farout https://farout.now/api/mcp
```

## Gemini CLI

```bash
gemini mcp add --transport http farout https://farout.now/api/mcp
```

## Quick Smoke Test

```bash
curl -s -X POST https://farout.now/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

The server returns 20 read-only tools (`readOnlyHint: true`) covering 672+ verified global expeditions, 2027 Wave Season deals, operator price comparisons, permit windows, budget calculators, and high-altitude evacuation insurance rules.
