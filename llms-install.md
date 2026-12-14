# Install betterfind AI (for Cline)

betterfind AI is a remote MCP server. There is nothing to download or build.

Add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "betterfind": {
      "type": "streamableHttp",
      "url": "https://app.betterfind.ai/mcp",
      "disabled": false
    }
  }
}
```

Sign-in uses OAuth. The first time a tool needs an account, Cline opens a browser window to betterfind AI. Approve it there; no API key is needed.

The `betterfind_check_brand` tool works without signing in. To test the install, ask: "Check what ChatGPT says about example.com."
