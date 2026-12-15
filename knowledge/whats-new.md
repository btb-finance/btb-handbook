# What changed since 15 November 2026

A month of work, in one place. Each line points to the page that now explains it. Newest first.

## December 15

- **Solana liquidity in the app.** Add LP now works on Solana for Orca and Raydium concentrated pools, through the same deposit tool and the same Add LP page as EVM chains. Solana LP positions show in Portfolio with their fees. "Zap from any Solana token" swaps any token into a position first. Meteora is next. See [chains and DEXes](chains-and-dexes.md).
- **Uniswap V4 deposits.** Add LP works on Uniswap V4 pools without hooks on Ethereum, Base, BNB Chain, Unichain, Robinhood Chain and Arc, including pools that hold native ETH.
- **Solana swaps on the Swap page** when a Solana wallet is connected (Jupiter, same 1% fee).
- **Max buttons fixed everywhere.** One server rule decides the Max amount: tokens in full, native coins keep a little back for fees (0.015 SOL on Solana). A deposit at Max no longer fails with "Not enough".
- **Pools page:** a search bar, and logos in the chain and DEX pickers.
- **New home page** with live numbers and no heavy images.
- **ChatGPT connector setup fixed** (the server now answers every setup call ChatGPT makes).
- **Claude widgets.** /widgets pages on btb.finance and psxlens.com, and a data-only connector at `mcp.btb.finance/mcp/data` that phone widgets accept. See [API and MCP](api-and-mcp.md).
- **PSX Lens:** Ask on PSX (with Urdu prompts), a real dividend calculator, ex-date price moves, live intraday data, the `top_dividend_payers` tool. See [PSX Lens](psx-lens.md).

## December 12 to 14

- **PSX Lens redesign** and five new Learn guides; written sector pages and market wraps.
- **Agent discovery built in our own code:** markdown pages for AI agents, an API catalog, WebMCP, llms.txt. AI training on our pages is allowed on purpose.
- **Weekly rewards rebuilt** on the new server: no claiming, payouts sent in batches, XP for API users too. Built, switching on soon; until then rewards are paid as before.
- **New tools:** Hyperliquid perp history, Polymarket, address screening, token holders, ENS names, wallet approvals, Safe audits, gas, market sentiment, DefiLlama data.
- **Listed in the Official MCP Registry and on Glama;** MIT license on the API code.
- **Paid API usage** shown on /status; usage counters kept across restarts.
- **Stability:** fixed the restarts (memory), a watchdog restarts a hung server, /health shows how the last run ended.
- Brand names: Pancake (not PancakeSwap), and Aerodrome Slipstream pools shown as "(old)"; only Aero's own pools say Aero.

## December 6 to 11

- **The new site replaced the old app.** Every page is now served by the Rust server: Overview, Pools, Earn, Swap and Bridge, Portfolio (EVM and Solana wallets together), Smart LPs, Scan, Mine, Allocate, Ask, Docs. Old paths redirect. The site runs at mcp.btb.finance and moves to btb.finance when the domain is switched.
- **Ask chat in Rust:** free AI models with every BTB tool, saved chats, charts drawn from real tool results, a plan card and an approval card before anything is signed.
- **Sign page:** every build shows a preview (what you pay, what you get, fees, the dry run result) and a QR code for phones. Safe multisig wallets can propose and batch.
- Bridge and zap, LP range alerts, CoinGecko-style data pages, comparison pages.

## November 26 to December 5

- **Leaving Netlify and Convex.** The API and the site moved to our own server on Flux, written in Rust. Pools, prices and range APRs no longer come from Convex. See [how BTB runs](systems.md).
- **Postgres on Flux** (live since December 3) with daily encrypted backups.
- **Paid API:** pay per call with USDC (x402), or sign in with a wallet and get an API key with a balance. See [pricing](pricing.md).
- **Wallet reads** across 157 protocols, read once an hour per wallet and answered from that read in between.
- **Live prices** from the pools themselves every 10 seconds.
- **Solana in the API:** wallets, Jupiter swaps, Pump token launches and creator fee claims.
- **PSX Lens joined the BTB server:** one codebase, one account system, contact by email only.
- The human check and Turnstile challenge were removed from check-in (November 26).

[Back to the handbook](../README.md)
