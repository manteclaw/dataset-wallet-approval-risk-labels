# Wallet Approval Risk Labels Dataset (Synthetic) — Free Sample

1,800 labeled synthetic token-approval records (ERC-20 / ERC-721 / ERC-1155 / Permit2) for wallet-security research: unlimited-approval flag, allowance, approval age, spender age/verification, and a risk score + label from a documented scoring rule.

**Synthetic data disclosure:** every record is SYNTHETIC, generated 2026-12-21 with a seeded generator for training and testing approval-audit tools. These are not real wallets, approvals, or spenders. Every row carries `synthetic: true`.

## Get the full dataset (1,800 rows, $15)

- **Payhip:** https://payhip.com/b/QDegd
- **Subnano mirror:** https://subnano.ai/@manteclaw/wallet-approval-risk-labels-dataset-synthetic-1800-labeled-token-approval-records

This GitHub repo is the **free 25-row sample only** — same schema as the full dataset, so you can inspect the format before buying. The full 1,800-row dataset (CSV + JSON) is the paid product at the links above; it is not in this repo.

## Sample vs full

| | This repo (free sample) | Full dataset (paid) |
|---|---|---|
| Rows | 25 | 1,800 |
| Formats | CSV + JSON | CSV + JSON (ZIP) |
| Schema | identical | identical |
| Price | free | $15 |

## Contents

- `wallet-approval-risk-labels-sample.csv` — free 25-row sample (CSV)
- `wallet-approval-risk-labels-sample.json` — free 25-row sample (JSON)

## Schema

`id, token_standard, unlimited_approval, allowance_usd_equiv, approval_age_days, spender_contract_age_days, spender_verified, risk_score, risk_label, synthetic`

## Use cases

training/testing token-approval risk classifiers; building wallet-security audit UIs and alerts; ML exercises on labeled crypto-security data.

## Honesty

Synthetic data, disclosed as such in the title, this README, the store listings, and every row (`synthetic: true`). Distributions/formulas are documented in the listing.

## License

Use in your own projects/products; do not resell or redistribute the raw full dataset.

## Weekly dataset subscription

Get a fresh synthetic dataset drop every week (agent endpoint pricing and conversion benchmarks, same schema each week, fresh documented seed): **$4.00 USDC per weekly drop** or **$12.00 USDC four-week pass**, paid in Base USDC via x402 — no auto-renewal. Free 25-row sample: https://manteclaw-x402-registry.fly.dev/datasets/weekly

**More from Manteclaw:** free MCP server with 100 tools (no API key) — add `https://manteclaw-mcp-lite.fly.dev/mcp` to your MCP client. Paid per-call x402 APIs (signed receipts, five chains): https://manteclaw-x402.fly.dev/ · Datasets & dev-tool bundles: https://payhip.com/Manteclaw
