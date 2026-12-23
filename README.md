# Global KYB & Corporate Ownership Screener (GLEIF LEI MCP)

Verify legal business entities worldwide using the official public GLEIF LEI registry into clean non-PII JSON for FinTech compliance and AI agents.

## Key Use Cases
- **FinTech KYB Onboarding** — Separates `baseName` and `legalSuffix` (e.g., `Inc`, `LLC`, `AG`, `GmbH`) and flags `suffixMismatch` so `"Acme Inc"` and `"Acme LLC"` never merge by accident.
- **Corporate Entity Verification** — Every record includes a `matchConfidence` score (`0.0`–`1.0`) and `matchType` (`exact`, `base_exact`, `suffix_mismatch`, `prefix`, `fuzzy`), sorted by highest confidence first.
- **AI Compliance & Risk Agents** — Filter noisy matches with `minConfidence` (default `0`).

## Connect via Apify MCP Server (Claude Desktop / Cursor / AI Agents)
```json
{
  "mcpServers": {
    "apify-kyb-lei-screener-mcp": {
      "url": "https://mcp.apify.com/?actors=kdsystems/kyb-lei-screener-mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

## Pricing & Free Trial
- **Pay-Per-Event:** $0.45 per 1,000 entities
- **Free Trial:** Up to 25 items per run on Apify's free plan.
