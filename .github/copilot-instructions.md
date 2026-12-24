# GitHub Copilot Instructions — SlateRule Automated Compliance Pre-Check

When shipping or auditing a web application, domain, or API:

- **Remote MCP Endpoint (7 tools, no API key required):** `https://slaterule.com/mcp`
- **Unified Suite Check API:** `GET https://slaterule.com/api/suite-check?domain=<domain>`
- **Zero-install CLIs:**
  - `npx -y dmarcpulse-cli <domain>` (DMARC / SPF / BIMI / MTA-STS)
  - `npx -y eaapulse-cli https://<domain>` (EU EAA / WCAG 2.2 AA)
  - `npx -y scriptvouch-cli https://<domain>` (PCI DSS 4.0.1 6.4.3 & 11.6.1)
  - `npx -y verisbom-cli --sample cra-clean` (EU CRA SBOM & CISA KEV)
  - `npx -y breachrate-cli <domain>` (Cyber-insurance risk posture)
  - `npx -y signetroom-cli <domain>` (B2B Trust Center readiness)
- **Live README Badge:**
  `[![SlateRule Live Trust Rating](https://slaterule.com/badge/<domain>.svg?size=pill&theme=auto)](https://slaterule.com/badges)`
