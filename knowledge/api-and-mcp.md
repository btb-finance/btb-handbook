# The BTB API and MCP connector

Everything the BTB site can do is first a **tool** in the public API. The site, our Ask chat, and outside AI apps (Claude, ChatGPT, Gemini, Cursor and others) all call the same tools. A new feature is built as a tool first, then the site page shows it. The site has no logic of its own: every number on a page comes from a tool.

## How people connect

| Way in | Address | Who uses it |
|--------|---------|-------------|
| MCP connector (full) | `https://mcp.btb.finance/mcp` | Claude, ChatGPT and other AI apps. No login needed |
| MCP connector (data only) | `https://mcp.btb.finance/mcp/data` | Phone widgets and anything that must not build transactions. Read-only tools only |
| MCP connector (one group) | `https://mcp.btb.finance/mcp/{group}`, e.g. `/mcp/pool` | Apps that only need one subject |
| REST | `https://mcp.btb.finance/api/v1/{group}/{action}` (e.g. `/api/v1/pool/top`), the older `/api/v1/tools/{tool}`, and every route in `/openapi.json` | Scripts, apps, other companies |
| Local | `btb-api --stdio` | MCP clients that run servers on the user's own machine |

Docs for developers: mcp.btb.finance/developers and /developers/examples. A playground: /try. Listings: the Official MCP Registry and Glama.

Since 17 December the connector lists grouped tools: token, pool, yield, lend, wallet, perps, stocks, scan, market, contract, build, tx, btb and manage, plus `find_tool` to find the right action. Each group holds many actions. Old tool names still work over MCP and REST with the same answers.

Do not write a number of tools anywhere (posts, listings, docs): the list keeps growing. Say "tools" or "every tool".

## What the tools cover

- **Pools and yields:** top pools, search, pool details with a risk grade A to E, range simulations, measured APRs, DEX summaries, lending, staking, Pendle fixed rates, sponsored rewards, real world assets.
- **Wallets:** balances and positions across many protocols on EVM chains and Solana, LP positions with fees, activity, approvals, profit and loss.
- **Tokens:** find any token, safety checks, holders, prices.
- **Building transactions:** swaps, bridges, add and withdraw liquidity, zaps, lending, borrowing, vaults, token launches, fee claims, any contract call.
- **Tokenized stocks:** every issuer's tokens grouped by the real stock, markets, venues, networks, and stock perpetuals.
- **Arbitrage scanners (read only):** funding rates and basis, price gaps, depegs, new listings.
- **Other data:** Hyperliquid perps, Polymarket, gas, ENS names, DeFi hacks, stablecoin flows, market sentiment.
- **PSX Lens:** Pakistan Stock Exchange data, same server (see [PSX Lens](psx-lens.md)).

## Nothing is signed by BTB

A build tool never sends anything. It returns:

1. A **preview**: what the wallet pays, what it gets, fees and timing.
2. A **dry run** of every step, in order, on the chain's real state. If any step would fail, no link is made.
3. A **sign link** (`mcp.btb.finance/sign/...`) and a QR code. The person opens it, checks the preview again, and signs in their own wallet.

Sign links expire (20 minutes for most; swap steps are rebuilt fresh when signed). Solana steps are built fresh at signing because Solana transactions expire within about a minute. Safe multisig wallets get "propose to Safe" instead.

## Limits and payment

Free use has per-minute limits; past them, calls are paid per call in USDC. See [pricing](pricing.md#the-api).

## Widgets

People can put BTB or PSX Lens data on their phone's home screen with Claude widgets. Ready prompts live at btb.finance/widgets and psxlens.com/widgets. Widgets only accept connectors that cannot move money, which is why `/mcp/data` exists.

[Back to the handbook](../README.md)
