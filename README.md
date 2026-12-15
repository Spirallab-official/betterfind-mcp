<p align="center"><img src=".claude-plugin/icon.png" width="96" alt="betterfind AI logo"></p>

# betterfind AI for your AI assistant

See whether ChatGPT, Gemini and Perplexity recommend your business, and what to change.

People now ask ChatGPT, Gemini, Perplexity and Claude which business to pick. betterfind AI tells you whether those answers mention you. It asks the AI assistants the questions your buyers ask, every week, and shows how often you come up, which competitors get named instead, and which websites the assistants quote. Every number links to the real answers behind it. Then it tells you what to change: pages to fix, sites to get listed on, and content to write. Connect it to your AI assistant to ask in plain words, "how often does ChatGPT recommend us?", "who beats us for 'best dentist in Austin'?", "what should we fix first?". A free check of what ChatGPT says about any website works without an account.

This repo holds install snippets and manifests for the hosted server. The server itself is run by Spiral Lab; there is no source code here to build.

| | |
|---|---|
| Server URL | `https://app.betterfind.ai/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth 2.1 (authorization code + PKCE), Dynamic Client Registration and Client ID Metadata Documents |
| Registry name | `ai.betterfind/betterfind` |
| Needs an account | Only for the account tools. `betterfind_check_brand` works without signing in. |

Plans start at $99/mo ([pricing](https://betterfind.ai/pricing/)). Setup page: <https://betterfind.ai/connect/>.

## Tools

37 tools. A few start scans or audits and need `confirm: true`, because they spend credits.

- **Free, no sign-in:** `betterfind_check_brand` (what ChatGPT says about a website)
- **Visibility:** `betterfind_get_visibility`, `betterfind_get_visibility_trend`, `betterfind_show_visibility_card`
- **Competitors and sources:** `betterfind_get_rivals`, `betterfind_get_citations`, `betterfind_get_presence`
- **Answers:** `betterfind_search_answers`, `betterfind_get_answer`
- **What to change:** `betterfind_list_actions`, `betterfind_get_action`, `betterfind_set_action_status`, `betterfind_set_action_pinned`, `betterfind_dismiss_action`
- **Site and search:** `betterfind_get_site_audit`, `betterfind_get_search_standing`, `betterfind_get_integrations`
- **Runs:** `betterfind_list_runs`, `betterfind_get_run_status`, `betterfind_start_scan`*, `betterfind_start_site_audit`*, `betterfind_create_brief`*, `betterfind_draft_page`*
- **Questions we ask (prompts):** `betterfind_list_prompts`, `betterfind_add_prompts`, `betterfind_edit_prompt`, `betterfind_set_prompt_active`, `betterfind_move_prompt`, `betterfind_rename_topic`, `betterfind_delete_prompt`, `betterfind_delete_topic`
- **Account and brand:** `betterfind_get_workspace`, `betterfind_get_profile`, `betterfind_update_brand`, `betterfind_rename_workspace`, `betterfind_select_data_sources`, `betterfind_claim_presence`
- **Export:** `betterfind_export`

\* spends credits, needs `confirm: true`.

Try asking:

1. "How often do AI assistants recommend my business this month?"
2. "Which competitors get mentioned instead of us, and for which questions?"
3. "What should I fix first to get mentioned more by ChatGPT?"
4. "Which websites does Perplexity quote when it answers questions about our category?"
5. "Check what ChatGPT says about example.com."

## Install

The URL is always `https://app.betterfind.ai/mcp`. Your client opens a browser to sign in the first time.

**Claude (claude.ai and desktop):** Settings, Connectors, Add custom connector, paste the URL.

**ChatGPT:** Settings, Apps, Advanced settings, turn on developer mode, then Create app and paste the URL. Pick OAuth when asked.

**Claude Code:**

```bash
claude mcp add --transport http betterfind https://app.betterfind.ai/mcp
```

Or as a plugin: `/plugin marketplace add Spirallab-official/betterfind-mcp`, then `/plugin install betterfind@betterfind`.

**Cursor:** [one-click install](cursor://anysphere.cursor-deeplink/mcp/install?name=betterfind&config=eyJ1cmwiOiJodHRwczovL2FwcC5iZXR0ZXJmaW5kLmFpL21jcCJ9), or add to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "betterfind": { "url": "https://app.betterfind.ai/mcp" } } }
```

**VS Code:** [one-click install](vscode:mcp/install?%7B%22name%22%3A%22betterfind%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A//app.betterfind.ai/mcp%22%7D), or add to `.vscode/mcp.json`:

```json
{ "servers": { "betterfind": { "type": "http", "url": "https://app.betterfind.ai/mcp" } } }
```

**Codex CLI:**

```bash
codex mcp add betterfind --url https://app.betterfind.ai/mcp
codex mcp login betterfind
```

**Gemini CLI:**

```bash
gemini extensions install https://github.com/Spirallab-official/betterfind-mcp
# or just the server:
gemini mcp add --transport http betterfind https://app.betterfind.ai/mcp
```

**Windsurf:** add to `~/.codeium/windsurf/mcp_config.json`:

```json
{ "mcpServers": { "betterfind": { "serverUrl": "https://app.betterfind.ai/mcp" } } }
```

**Cline:** add to `cline_mcp_settings.json` (see [llms-install.md](llms-install.md)):

```json
{ "mcpServers": { "betterfind": { "type": "streamableHttp", "url": "https://app.betterfind.ai/mcp" } } }
```

**Zed:** add to `settings.json`:

```json
{ "context_servers": { "betterfind": { "url": "https://app.betterfind.ai/mcp" } } }
```

**Goose:** [one-click install](goose://extension?type=streamable_http&url=https%3A%2F%2Fapp.betterfind.ai%2Fmcp&id=betterfind&name=betterfind%20AI&description=See%20whether%20AI%20assistants%20recommend%20your%20business), or Extensions, Add custom extension, type Streamable HTTP.

**LM Studio:** [one-click install](lmstudio://add_mcp?name=betterfind&config=eyJ1cmwiOiJodHRwczovL2FwcC5iZXR0ZXJmaW5kLmFpL21jcCJ9).

**Raycast:** run the "Install Server" command of the MCP extension and paste:

```json
{ "mcpServers": { "betterfind": { "url": "https://app.betterfind.ai/mcp" } } }
```

**Kiro:** the [kiro-power](kiro-power/) folder is a Kiro power.

**Anything else that speaks remote MCP:**

```json
{ "mcpServers": { "betterfind": { "type": "http", "url": "https://app.betterfind.ai/mcp" } } }
```

## Links

[Setup](https://betterfind.ai/connect/) · [Privacy](https://betterfind.ai/privacy/) · [Terms](https://betterfind.ai/terms/) · [Security](https://betterfind.ai/security/) · [Support](https://betterfind.ai/support/) · info@betterfind.ai

MIT licence, Spiral Lab. This licence covers the files in this repo, not the hosted service.
