# AllowOnly

Connect **Google Antigravity** and **Gemini CLI** to [AllowOnly](https://www.allowonly.com), a privacy gateway and access-control layer for remote Model Context Protocol (MCP) connections.

Instead of connecting third-party apps directly to your AI client with broad permissions, AllowOnly exposes a single OAuth-backed Streamable HTTP endpoint (`https://www.allowonly.com/mcp`) where you control which apps, read actions, fields, and redaction rules are permitted.

## Prerequisites

1. Create an account and sign in at [allowonly.com](https://www.allowonly.com).
2. Connect the apps you want to expose (such as GitHub, Gmail, Google Calendar, Notion, Slack, and others).
3. Configure your access profile, allowed fields, and privacy rules in AllowOnly.

## Install

### Google Antigravity

Install from this GitHub repository using the Antigravity CLI:

```bash
agy plugin install https://github.com/subhahu2/allowonly-plugin
```

Or validate locally before installing:

```bash
agy plugin validate ./allowonly-plugin
agy plugin install ./allowonly-plugin
```

Once installed, open **Plugins > Installed** (or **Additional Options (...) > MCP Servers**) and complete the OAuth sign-in flow when prompted. In Antigravity, the bundled MCP server is registered as `allowonly_mcp`.

> **Note:** Because this repository ships both `plugin.json` (Antigravity) and `gemini-extension.json` (Gemini CLI), `agy plugin validate` may warn that `gemini-extension.json` is ignored by Antigravity. Neither `agy plugin install` nor the Marketplace packaging pipeline blocks on that multi-tool warning.

### Gemini CLI

Install as a Gemini CLI extension from GitHub:

```bash
gemini extensions install https://github.com/subhahu2/allowonly-plugin
```

Or link a local clone for testing:

```bash
gemini extensions link ./allowonly-plugin
```

Inside Gemini CLI, authenticate with AllowOnly over OAuth:

```text
/mcp auth allowonly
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
| `assets/logo.png` | Official AllowOnly logo mark (transparent PNG with ~10% padding) |
| `LICENSE` | MIT License |

## Support

- Website: [https://www.allowonly.com](https://www.allowonly.com)
- Email: [support@allowonly.com](mailto:support@allowonly.com)

## License

[MIT](LICENSE) © 2026 AllowOnly
