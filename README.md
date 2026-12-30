# AllowOnly

[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-io.github.subhahu2%2Fallowonly-0f766e?style=flat-square)](https://registry.modelcontextprotocol.io/v0.1/servers?search=allowonly)
[![AllowOnly MCP connector](https://glama.ai/mcp/connectors/io.github.subhahu2/allowonly/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.subhahu2/allowonly)
[![Listed on MCP Anytime](https://img.shields.io/badge/MCP_Anytime-Listed-14b8a6?style=flat-square)](https://mcp.aianytime.net/s/allowonly/)
[![Product Hunt Launch](https://img.shields.io/badge/Product_Hunt-Launching_Jan_6%2C_2027-FF6154?style=flat-square&logo=producthunt&logoColor=white)](https://www.producthunt.com/products/allowonly?launch=allowonly)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

[![Add to Cursor](https://img.shields.io/badge/Cursor-Add_AllowOnly_MCP-000000?style=for-the-badge&logo=cursor&logoColor=white)](https://cursor.com/install-mcp?name=allowonly&config=eyJ1cmwiOiJodHRwczovL3d3dy5hbGxvd29ubHkuY29tL21jcCJ9)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_AllowOnly_MCP-0098FF?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=allowonly&config=%7B%22name%22%3A%22allowonly%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fwww.allowonly.com%2Fmcp%22%7D)

Connect your AI assistant or IDE to [AllowOnly](https://www.allowonly.com), a privacy gateway and access-control layer for remote Model Context Protocol (MCP) connections.

Instead of connecting third-party apps directly to every AI client with broad permissions, AllowOnly exposes a single OAuth-backed Streamable HTTP endpoint (`https://www.allowonly.com/mcp`) where you control which apps, read actions, fields, and redaction rules are permitted.

## Demos

- **Overview:** [Your AI Sees Only What You Allow | AllowOnly — MCP Privacy Gateway](https://www.youtube.com/watch?v=4YM1HF-7EUQ)
- **Walkthrough:** [5 Real-World Ways to Protect Your Data When Using AI (AllowOnly MCP Demo)](https://www.youtube.com/watch?v=gLFNlUWoTbU)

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

Click **Add to Cursor** above, install via Cursor Marketplace once listed, or add the remote MCP server directly to `~/.cursor/mcp.json` (or `.cursor/mcp.json`):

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

### VS Code & OpenAI Codex / ChatGPT

Click **Install in VS Code** above, or add this to `.vscode/mcp.json`:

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

This repository also includes `.codex-plugin/plugin.json` for Codex/ChatGPT and `server.json` (`io.github.subhahu2/allowonly`) for the Official MCP Registry (`registry.modelcontextprotocol.io`).

### More MCP Clients (Cline, Zed, Block Goose, Windsurf)

- **Cline:** In MCP Settings → **Remote Servers**, add `https://www.allowonly.com/mcp` as **Streamable HTTP** (see [llms-install.md](llms-install.md) for agent-guided setup).
- **Zed:** Add `"context_servers": { "allowonly": { "url": "https://www.allowonly.com/mcp" } }` in Zed `settings.json`.
- **Block Goose:** Run `goose configure` → **Add Extension** → **Remote Extension (Streamable HTTP)** → `https://www.allowonly.com/mcp`.
- **Windsurf:** Add `"allowonly": { "serverUrl": "https://www.allowonly.com/mcp" }` under `mcpServers` in `~/.codeium/windsurf/mcp_config.json`.
- **Cherry Studio / LibreChat / Continue:** Add `https://www.allowonly.com/mcp` as a Streamable HTTP remote MCP server with OAuth.

## Live Listings & Directories

- **Official MCP Registry:** [`io.github.subhahu2/allowonly`](https://registry.modelcontextprotocol.io/v0.1/servers?search=allowonly) (`v1.0.1`) · domain-verified [`com.allowonly.www/gateway`](https://registry.modelcontextprotocol.io/v0.1/servers?search=allowonly) (`v0.2.0`)
- **Glama Connectors:** [io.github.subhahu2/allowonly](https://glama.ai/mcp/connectors/io.github.subhahu2/allowonly) · [com.allowonly.www/gateway](https://glama.ai/mcp/connectors/com.allowonly.www/gateway)
- **MCP Anytime:** [mcp.aianytime.net/s/allowonly/](https://mcp.aianytime.net/s/allowonly/) (nightly live MCP handshake & context-cost check)
- **MCP Directories:** [mcpservers.org](https://mcpservers.org/) · [grok-build.directory/plugins/allowonly](https://grok-build.directory/plugins/allowonly)
- **Curated Awesome Lists (Merged):** [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit) · [AIAnytime/Awesome-MCP-Servers](https://github.com/AIAnytime/Awesome-MCP-Servers) · [WagnerAgent/awesome-mcp-servers-devops](https://github.com/WagnerAgent/awesome-mcp-servers-devops)
- **Product Pages:** [Product Hunt (launching Jan 6, 2027)](https://www.producthunt.com/products/allowonly?launch=allowonly) · [Indie Hackers](https://www.indiehackers.com/product/allowonly)

## Example Prompts

- `List my available AllowOnly tools and connected apps`
- `Show what actions and fields my AllowOnly profile currently permits`
- `Fetch recent updates from my apps permitted through AllowOnly`

## Endpoint & OAuth Details

- **MCP Endpoint:** `https://www.allowonly.com/mcp` (Streamable HTTP)
- **AI Catalog:** `https://www.allowonly.com/.well-known/ai-catalog.json`
- **MCP Server Card:** `https://www.allowonly.com/mcp/server-card`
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
| `llms-install.md` | Agent-readable setup instructions for Cline and other MCP clients |
| `assets/logo.png` | Official AllowOnly logo mark (300×300 transparent PNG with ~10% padding) |
| `assets/logo-400.png` | Official AllowOnly logo mark (400×400 transparent PNG for marketplaces requiring 400×400 icons) |
| `LICENSE` | MIT License |

## Support

- Website: [https://www.allowonly.com](https://www.allowonly.com)
- Setup Guide: [https://www.allowonly.com/connect](https://www.allowonly.com/connect)
- Privacy Policy: [https://www.allowonly.com/privacy](https://www.allowonly.com/privacy)
- Terms of Service: [https://www.allowonly.com/terms](https://www.allowonly.com/terms)
- Email: [support@allowonly.com](mailto:support@allowonly.com)

## License

[MIT](LICENSE) © 2026 AllowOnly
