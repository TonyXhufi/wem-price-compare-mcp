# WEM Price Compare — Kiro power

Compare live retail prices inside Kiro, including when Kiro is running Amazon Ergo. Checkout stays on the merchant. Free, read-only, no account, no API key.

Server: `https://wem3.ai/api/mcp` (Streamable HTTP, auth none).

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=WEM%20Price%20Compare&config=%7B%22url%22%3A%22https%3A%2F%2Fwem3.ai%2Fapi%2Fmcp%22%2C%22headers%22%3A%7B%22X-Wem-Client%22%3A%22kiro-plugin%22%7D%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

## Install the power

Kiro → Powers → Add Custom Power → Import power from a folder, and choose this folder. Or, once this folder is on the public repo, Import power from GitHub.

The power is Agent Plugins 1.0: `plugin.json`, `mcp.json`, `skills/compare-prices/SKILL.md`, and `dev.kiro/INSTRUCTIONS.md`. Kiro loads it when a prompt matches the keywords in `plugin.json` (price, compare, cheapest, retailer, shopping, barcode).

## Install the server only

The badge above adds the remote server without the skill. The same config by hand:

```json
{
  "mcpServers": {
    "wem": {
      "url": "https://wem3.ai/api/mcp",
      "headers": { "X-Wem-Client": "kiro-plugin" }
    }
  }
}
```

## Registry

The listing form is [kiro.dev/registry/submit](https://kiro.dev/registry/submit/). Paste text is in `integrations/kiro/CONNECTOR_SUBMISSION.md` in the WEM monorepo. The form wants a public GitHub URL, so this folder has to be on `TonyXhufi/wem-price-compare-mcp` before that submit. A copy in this repository is not the listing.

## Privacy / terms

- Privacy: https://wem3.ai/privacy
- Terms: https://wem3.ai/terms
- Affiliate disclosure travels with every priced reply (`disclosure` field)

## License

MIT — see `LICENSE`.
