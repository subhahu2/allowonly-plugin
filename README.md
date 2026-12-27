# AllowOnly

Connect your AI assistant or IDE to [AllowOnly](https://www.allowonly.com), a privacy gateway and access-control layer for remote Model Context Protocol (MCP) connections.

Instead of connecting third-party apps directly to every AI client with broad permissions, AllowOnly exposes a single OAuth-backed Streamable HTTP endpoint (`https://www.allowonly.com/mcp`) where you control which apps, read actions, fields, and redaction rules are permitted.

## Prerequisites

1. Create an account and sign in at [allowonly.com](https://www.allowonly.com).
2. Connect the apps you want to expose (such as GitHub, Gmail, Google Calendar, Notion, Slack, and others).
3. Configure your access profile, allowed fields, and privacy rules in AllowOnly.

## Install

### Google Antigravity

```bash
agy plugin install https://github.com/subhahu2/allowonly-plugin
```

Once installed, open **Plugins > Installed** (or **Additional Options (...) > MCP Servers**) and complete the OAuth sign-in flow when prompted. In Antigravity, the bundled MCP server is registered as `allowonly_mcp`.

> **Note:** Because this repository also ships manifests for Gemini CLI, Cursor, Claude Code, Codex, and the Official MCP Registry, `agy plugin validate` may warn that other-tool files are ignored by Antigravity. Neither `agy plugin install` nor the Marketplace packaging pipeline blocks on those multi-tool warnings.

### Gemini CLI

```bash
gemini extensions install https://github.com/subhahu2/allowonly-plugin
```

Inside Gemini CLI, authenticate over OAuth:

```text
/mcp auth allowonly
```

### Cursor

Install via Cursor Marketplace once listed, or add the remote MCP server directly to `~/.cursor/mcp.json` (or `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "allowonly": {
      "url": "https://www.allowonly.com/mcp"
    }
  }
}
```

### Claude Code

Register this repository as a marketplace and install the plugin:

```text
/plugin marketplace add subhahu2/allowonly-plugin
/plugin install allowonly@allowonly
```

### OpenAI Codex / ChatGPT & VS Code (Official MCP Registry)

This repository includes `.codex-plugin/plugin.json` for Codex/ChatGPT and `server.json` (`io.github.subhahu2/allowonly`) for the Official MCP Registry (`registry.modelcontextprotocol.io`), which also feeds VS Code's Customization Marketplace and downstream directories.

For manual VS Code configuration (`.vscode/mcp.json`):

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

## Example Prompts

- `List my available AllowOnly tools and connected apps`
- `Show what actions and fields my AllowOnly profile currently permits`
- `Fetch recent updates from my apps permitted through AllowOnly`

## Endpoint & OAuth Details

- **MCP Endpoint:** `https://www.allowonly.com/mcp` (Streamable HTTP)
- **OAuth Discovery:** `https://www.allowonly.com/.well-known/oauth-protected-resource/mcp`
- **Authorization Server:** `https://www.allowonly.com/.well-known/oauth-authorization-server`
- **Authentication:** OAuth 2.0 Authorization Code flow with PKCE (`S256`) and Dynamic Client Registration (`/oauth/register`)
- **Supported Scopes:** `mcp:read`, `offline_access`
- **Antigravity OAuth Callback URIs:** Ensure dynamic client registration accepts `https://antigravity.google/oauth-callback` (local App/CLI/IDE) and `https://antigravity.google.com/oauth/callback` (Remote Agents) if redirect URIs are allowlisted.

## Repository Contents

| File | Purpose |
| --- | --- |
| `plugin.json` | Google Antigravity plugin manifest |
| `mcp_config.json` | Google Antigravity MCP server config (`url` transport) |
| `gemini-extension.json` | Gemini CLI extension manifest (`httpUrl` + OAuth discovery) |
| `.mcp.json` | Shared Streamable HTTP MCP config (`type: "http"`) for Cursor, Claude Code, and Codex |
| `.cursor-plugin/plugin.json` | Cursor Marketplace plugin manifest |
| `.claude-plugin/plugin.json` | Claude Code plugin manifest |
| `.claude-plugin/marketplace.json` | Claude Code marketplace catalog manifest |
| `.codex-plugin/plugin.json` | OpenAI Codex / ChatGPT plugin manifest |
| `server.json` | Official MCP Registry manifest (`io.github.subhahu2/allowonly`) |
| `.github/workflows/publish-mcp.yml` | GitHub Actions workflow publishing `server.json` via OIDC on `v*` tags |
| `assets/logo.png` | Official AllowOnly logo mark (300×300 transparent PNG with ~10% padding) |
| `LICENSE` | MIT License |

## Support

- Website: [https://www.allowonly.com](https://www.allowonly.com)
- Email: [support@allowonly.com](mailto:support@allowonly.com)

## License

[MIT](LICENSE) © 2026 AllowOnly
