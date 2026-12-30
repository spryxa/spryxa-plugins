# Spryxa Official AI Plugins

Official plugins connecting **Claude (Code, Cowork, Duet)**, **OpenAI (Codex, ChatGPT Dots)**, **Google (Gemini CLI, Antigravity)**, **xAI (Grok Bot, Grok Build)**, **Meta (Muse, Muse Code)**, and **Microsoft (M365 Copilot, Copilot Studio, GitHub Copilot)** to [Spryxa](https://spryxa.ai) via Spryxa's Streamable HTTP MCP server (`https://app.spryxa.ai/mcp`).

## Quick Install

### Claude Code / Cowork / Duet
```bash
claude plugin marketplace add https://github.com/spryxa/spryxa-plugins
claude plugin install spryxa@spryxa-official
```

### OpenAI Codex / ChatGPT Dots
Add `https://github.com/spryxa/spryxa-plugins` as a plugin marketplace (see `.agents/plugins/marketplace.json`) or enable `spryxa@spryxa-official` in `.codex/config.toml`.

### Google Gemini CLI
```bash
gemini extensions install https://github.com/spryxa/spryxa-plugins
```

### Google Antigravity
Install `plugins/gemini-antigravity` into `~/.gemini/config/plugins/spryxa` or via the Antigravity Agent Marketplace.

### xAI Grok Bot / Grok Build
Add `https://github.com/spryxa/spryxa-plugins` (see `.grok-plugin/marketplace.json`) or connect `https://app.spryxa.ai/mcp` at `grok.com/connectors`.

### Meta Muse & Muse Code
Merge `plugins/muse/settings.json` into `~/.config/muse/settings.json` (or add `https://app.spryxa.ai/mcp` as a custom MCP connector in Meta Muse).

### Microsoft Copilot & GitHub Copilot
Use `plugins/microsoft-copilot/copilot-plugin.json` for Microsoft 365 Copilot / Copilot Studio, or `plugins/microsoft-copilot/plugin.json` + `mcp.json` for GitHub Copilot / VS Code.

## Packages
- `plugins/claude/` — Claude Code, Claude Cowork, Claude Duet
- `plugins/codex/` — OpenAI Codex & ChatGPT Dots
- `plugins/gemini-cli/` — Google Gemini CLI Extension
- `plugins/gemini-antigravity/` — Google Antigravity Plugin
- `plugins/grok/` — xAI Grok Bot & Grok Build
- `plugins/muse/` — Meta Muse & Muse Code
- `plugins/microsoft-copilot/` — Microsoft 365 Copilot, Copilot Studio & GitHub Copilot
## Publisher

**AgileCrew, Inc.**  
925 N Point Pkwy, Suite 130  
Alpharetta, GA 30005, USA  
https://spryxa.ai
