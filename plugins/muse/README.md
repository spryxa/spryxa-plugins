# Spryxa for Meta Muse & Muse Code

Connect **Meta Muse** and **Muse Code** to [Spryxa](https://spryxa.ai) over Streamable HTTP MCP (`https://app.spryxa.ai/mcp`) with OAuth 2.1.

## Quick Setup

### Muse Code (`~/.config/muse/settings.json`)
Merge `settings.json` into `~/.config/muse/settings.json` (or `$XDG_CONFIG_HOME/muse/settings.json`):

```json
{
  "schema_version": 1,
  "mcpServers": {
    "spryxa": {
      "transport": "streamable_http",
      "url": "https://app.spryxa.ai/mcp",
      "mode": "optional"
    }
  }
}
```

Verify the connection:

```bash
muse mcp list
```

### Meta Muse (Custom Connector)
Add a remote MCP connector pointing to `https://app.spryxa.ai/mcp` with OAuth 2.1 sign-in.

## Included Skills
- `calling-spryxa-tools`
- `connecting-spryxa-platforms`
- `driving-spryxa-outcomes`
- `managing-spryxa-social`
- `running-spryxa-search`
- `running-spryxa-unattended`
