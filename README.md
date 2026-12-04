# LP Agent

A liquidity-provider app that finds tokens worth an LP, opens, copies and manages concentrated-liquidity positions, built on **BNB Smart Chain (BSC)** and compatible with other EVM networks (Robinhood Chain, Elysium) and Solana.

- App: [app.lpagent.io](https://app.lpagent.io)
- Docs: [docs.lpagent.io](https://docs.lpagent.io) (this repo)
- Open API: `https://api.lpagent.io/open-api/v1`

## Technology Stack

- **Blockchain**: BNB Smart Chain + EVM-compatible chains (Robinhood Chain, Elysium), and Solana
- **Smart Contracts**: PancakeSwap V3 and PancakeSwap Infinity CL on BNB Smart Chain; Uniswap V3 and V4 on Robinhood Chain and Elysium; Meteora DLMM and DAMM v2 on Solana
- **Wallets**: agent wallets, one 0x address shared by every EVM network and one Solana address, each with its own balance per network
- **Security**: PancakeSwap MEV Guard for BSC transactions, GoPlus token audits, tax and honeypot checks before every buy
- **API**: REST Open API described in OpenAPI 3 (`api-reference/openapi.json`), plus an MCP server for AI agents
- **Docs**: [Mintlify](https://mintlify.com) (MDX), in English and Simplified Chinese

## Supported Networks

| Network | Chain ID | Protocols | Gas coin | Explorer |
| --- | --- | --- | --- | --- |
| **BNB Smart Chain Mainnet** | `56` | PancakeSwap V3, PancakeSwap Infinity CL | BNB | [BscScan](https://bscscan.com) |
| **Robinhood Chain** | `4663` | Uniswap V3, Uniswap V4 | ETH | (see [Robinhood Chain](integration/robinhood.mdx)) |
| **Elysium** | `99901` | Uniswap V3, Uniswap V4 | HYPE | [Elysium Explorer](https://elysium.kinetiq.xyz/explorer) |
| **Solana Mainnet** | (non-EVM) | Meteora DLMM, Meteora DAMM v2 | SOL | [Solscan](https://solscan.io) |

Per-network details: [BNB Chain](integration/bnb.mdx), [Robinhood Chain](integration/robinhood.mdx), [Elysium](integration/elysium.mdx), [Meteora on Solana](integration/meteora.mdx).

## Features

- **Discover**: ranks tokens by volume trend, pool earnings, safety and smart-LP activity, on every network.
- **Create and manage positions**: zap in from one token (BNB, USDT or USDC on BSC), pick a range, add, claim fees, withdraw and close.
- **Copy LP**: follow the positions of top liquidity providers, scaled to your size, with Max Pool Fee and Smart Token Retention.
- **Take profit and stop loss**: positions close on your targets while you are away.
- **Agent wallets**: several wallets per account, each with its own funds and copies; move funds between them and across networks.
- **Open API and MCP**: read positions, pools and PnL on every network with `chain=BNB`, `ROBINHOOD`, `ELYSIUM` or `SOL`.

```bash
curl -H "x-api-key: $LPAGENT_API_KEY" \
  "https://api.lpagent.io/open-api/v1/lp-positions/open?owner=0xYourWallet&chain=BNB"
```

## Development

This repo is the documentation site. You need Node.js 19 or newer and the Mintlify CLI:

```bash
npm i -g mintlify
```

Run every Mintlify command from the repo root (the folder that holds `docs.json`):

```bash
mintlify dev                # preview at http://localhost:3000
mintlify dev --port 3333    # use another port
mintlify broken-links       # check links before you ship
```

There is no `package.json` and no `npm run ...` scripts. If `mintlify dev` won't start, run `mintlify install`; if it still fails, delete `~/.mintlify` and try again. If every page loads as a 404, you are not in the repo root.

### Where to edit

| What you change | Where |
| --- | --- |
| Navigation, tabs, languages, theme, navbar, footer | `docs.json` (source of truth for the site structure) |
| API endpoints, schemas, auth | `api-reference/openapi.json` (the API Reference pages are generated from it) |
| Content pages | Root `.mdx` files and section folders (`features/`, `integration/`, `tutorials/`, ...) |
| Chinese pages | `zh/`, same relative paths as the English pages |
| Screenshots | `images/app/` |

### Contribution rules

- **Two languages.** When you add, rename or change an English page, make the same change to its `zh/` copy and to both language blocks in `docs.json`. In `zh/` pages, internal links point to `/zh/...`, and UI labels and code blocks stay as on the English page.
- **Screenshots.** Blur every wallet address (yours, leaders', pool owners') before you add one. Captions of screenshots with sample numbers say "Example data".
- **No em dashes** (U+2014) in any language. This check must print nothing:

  ```bash
  git grep -nIF -e "$(printf '\342\200\224')"
  ```

[`AGENTS.md`](AGENTS.md) holds the same rules for coding agents; keep the two files in sync.

## Deployment

The Mintlify GitHub App deploys the site: pushing to `main` publishes to production. There is no CI in this repo, so run `mintlify broken-links` and the em dash check yourself before you push.

## Links

- Website and app: [app.lpagent.io](https://app.lpagent.io)
- X: [@lpagent_io](https://x.com/lpagent_io)
- Discord: [discord.gg/lpagent](https://discord.gg/lpagent)
- GitHub: [github.com/lpagent](https://github.com/lpagent)
