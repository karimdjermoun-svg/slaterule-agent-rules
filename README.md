# SlateRule AI Coding Agent Rules (Cursor, Claude Code, Copilot, Windsurf)

[![SlateRule Live Trust Rating](https://slaterule.com/badge/slaterule.com.svg?size=pill&theme=auto)](https://slaterule.com/badges)

Drop-in compliance rule files and MCP configuration so your AI coding assistant automatically verifies **DMARC/SPF**, **EU EAA / WCAG 2.2 AA**, **PCI DSS 4.0.1 payment scripts**, **EU CRA SBOMs**, **Cyber-Insurance posture**, and **B2B Trust Center readiness** before you deploy.

## What's Included
- `.cursor/rules/slaterule-compliance.mdc` — Cursor Rules (MDC format)
- `AGENTS.md` — Universal AI coding agent instructions (Codex, OpenCode, Windsurf, Replit, Lovable)
- `CLAUDE.md` — Claude Code project instructions
- `.github/copilot-instructions.md` — GitHub Copilot Workspace instructions
- `mcp.json` — 1-click Remote MCP config for `https://slaterule.com/mcp` (7 live tools, $0, no API key)

## 1-Line Install Into Any Repo

```bash
# Cursor Rule
mkdir -p .cursor/rules && curl -sSL https://raw.githubusercontent.com/karimdjermoun-svg/slaterule-agent-rules/main/.cursor/rules/slaterule-compliance.mdc -o .cursor/rules/slaterule-compliance.mdc

# Universal AGENTS.md
curl -sSL https://raw.githubusercontent.com/karimdjermoun-svg/slaterule-agent-rules/main/AGENTS.md -o AGENTS.md
```

## Remote MCP Server (`mcp.json`)

```json
{
  "mcpServers": {
    "slaterule": {
      "url": "https://slaterule.com/mcp"
    }
  }
}
```

## Related Tools
- [SlateRule PR Compliance & Badge Gate](https://github.com/karimdjermoun-svg/slaterule-pr-compliance-gate)
- [SlateRule Agency Audit Pack](https://github.com/karimdjermoun-svg/slaterule-agency-audit-pack)
- [SlateRule Live Trust Badges Studio](https://slaterule.com/badges)

## License
MIT
