# Spryxa for Microsoft Copilot & GitHub Copilot

Connect **Microsoft 365 Copilot**, **Copilot Studio**, and **GitHub Copilot** (VS Code / CLI) to [Spryxa](https://spryxa.ai) over Streamable HTTP MCP (`https://app.spryxa.ai/mcp`) with OAuth 2.1.

## Quick Setup

### Microsoft 365 Copilot / Copilot Studio
Use `copilot-plugin.json` (RemoteMCPServer v2.4 schema) or add a Remote MCP Server connector in Copilot Studio:
- **Endpoint URL:** `https://app.spryxa.ai/mcp` (Streamable HTTP)
- **Authentication:** OAuth 2.1 (`https://app.spryxa.ai/.well-known/oauth-authorization-server`)

### GitHub Copilot / VS Code
Use `plugin.json` (Agent Plugins 1.0) and `mcp.json`:

```json
{
  "mcpServers": {
    "spryxa": {
      "type": "http",
      "url": "https://app.spryxa.ai/mcp"
    }
  }
}
```

## Included Skills
- `calling-spryxa-tools`
- `connecting-spryxa-platforms`
- `driving-spryxa-outcomes`
- `managing-spryxa-social`
- `running-spryxa-search`
- `running-spryxa-unattended`
