# AllowOnly — Automated Client Setup (`llms-install.md`)

Use these exact instructions to connect an AI assistant or MCP client to **AllowOnly** (`https://www.allowonly.com/mcp`), a hosted Streamable HTTP MCP privacy gateway using OAuth 2.0 (Authorization Code + PKCE `S256` + RFC 7591 Dynamic Client Registration).

## Server Details

- **Name:** `allowonly`
- **Display Name:** AllowOnly
- **Transport:** Streamable HTTP (`http` / `streamable-http`) — do **not** use legacy SSE
- **Endpoint URL:** `https://www.allowonly.com/mcp`
- **Authentication:** OAuth 2.0 (automatic discovery via `https://www.allowonly.com/.well-known/oauth-protected-resource/mcp`; no API key or static secret required)
- **Scopes:** `mcp:read`, `offline_access`
- **Official MCP Registry ID:** `io.github.subhahu2/allowonly` (`v1.0.1`)
- **Logo (400×400 PNG):** `https://raw.githubusercontent.com/subhahu2/allowonly-plugin/main/assets/logo-400.png`

## Prerequisites for the User

1. Sign in at `https://www.allowonly.com`.
2. Connect the apps to expose (Gmail, Google Calendar, Google Drive, GitHub, Slack, Notion, etc.).
3. Configure an access profile (allowed read actions, permitted fields, expiry, and outbound privacy rules).

## Client Configuration Snippets

### Cline (`cline_mcp_settings.json` / Remote Servers UI)

```json
{
  "mcpServers": {
    "allowonly": {
      "url": "https://www.allowonly.com/mcp",
      "type": "streamableHttp"
    }
  }
}
```

### Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "allowonly": {
      "url": "https://www.allowonly.com/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "allowonly": {
      "type": "http",
      "url": "https://www.allowonly.com/mcp"
    }
  }
}
```

### Claude Code

```text
/plugin marketplace add subhahu2/allowonly-plugin
/plugin install allowonly@allowonly
```

Or `.mcp.json`:

```json
{
  "mcpServers": {
    "allowonly": {
      "type": "http",
      "url": "https://www.allowonly.com/mcp"
    }
  }
}
```

### Google Antigravity

```bash
agy plugin install https://github.com/subhahu2/allowonly-plugin
```

### Gemini CLI

```bash
gemini extensions install https://github.com/subhahu2/allowonly-plugin
```

Then run `/mcp auth allowonly`.

### Zed (`settings.json`)

```json
{
  "context_servers": {
    "allowonly": {
      "url": "https://www.allowonly.com/mcp"
    }
  }
}
```

### Block Goose

Run `goose configure`, select **Add Extension → Remote Extension (Streamable HTTP)**, name it `allowonly`, and set the URI to `https://www.allowonly.com/mcp`.

### Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "allowonly": {
      "serverUrl": "https://www.allowonly.com/mcp"
    }
  }
}
```

## Verification

1. Complete the browser OAuth prompt when the client connects.
2. Ask the assistant to list available AllowOnly tools.
3. Calls to actions disabled in the active AllowOnly profile return `"This action is not authorized for your profile."` or `"Blocked by privacy policy."` — confirming policy enforcement is active.
