# Pricing

Prices are charged from a user's **BTB balance in the app**, then from their unclaimed weekly payout. For app charges BTB is priced at **$0.00003** (so $1 = 33,333 BTB). Source of truth: the app's code; if this page and the app disagree, the app wins and this page gets fixed.

## What is free

- Pools, Overview, Simulate, Smart LPs, Portfolio, Docs, Ask (free AI models).
- Swap and Bridge have no BTB charge beyond the swap fee below.
- Reading any token scan someone paid for in the last 24 hours.
- The first **10** auto-rebalance actions per user, across all chains, and every check while any of those 10 are left.
- 5 agent messages a day.

## What costs BTB

| Service | Price | Notes |
|---------|-------|-------|
| Token scan, new | 100 BTB | Then free for everyone to read for 24 hours |
| Token scan, refresh | 50 BTB | Free if someone else just refreshed it |
| Auto-rebalance check | 1 BTB per check | On the interval the user picks: 5 min to 1 day |
| Auto-rebalance or compound | about $0.10 on Base (3,333 BTB), $0.50 on Robinhood Chain (16,667 BTB) | Only when it happens; the same for any position size |
| LP range alerts | 1 BTB per check | Hourly, or every 5 minutes with fast alerts; needs 10,000 BTB held |
| Agent messages after the free 5 | 1 BTB per message | |

A failed check, rebalance or scan costs nothing. When the balance runs out, auto-rebalance and alerts pause and tell the user.

## The swap fee

Swaps built by BTB (the app, Ask, or any AI app using the API) carry a **1% fee**, on EVM chains and on Solana (Jupiter). It stays at 1%: do not offer or suggest lower tiers. When someone asks about it, explain that BTB's trading fees go back to users every Friday.

Token launches through BTB (Pump on Solana, and EVM launchpads) give BTB a share of the creator fees on those coins. Claiming creator fees through BTB is free.

## The API

Outside apps and AI agents use the same tools as the site (see [API and MCP](api-and-mcp.md)). Live prices: mcp.btb.finance/api/v1/pricing.

| Who | What they get |
|-----|---------------|
| Anyone, no key | Free up to a per-minute limit (REST and MCP, per IP) |
| An account with an API key and no balance | A higher free per-minute limit |
| An account with a USDC balance | Every call is charged from the balance |
| Past the free limit, or any agent that pays | **x402**: pays per call in USDC on Base, Polygon, Arbitrum or Solana, no gas needed. Most tools $0.01, deeper ones $0.02 to $0.05. Building transactions is free |

Accounts: sign in with a wallet signature at /account, create a key (shown once, stored only as a hash), top up by sending USDC. The same account and key work for PSX Lens. As of 2026-12-15 no paid call has happened yet.

## Topping up the BTB balance

In the app's top-up panel, on the chain the wallet already uses, at least $1:

- Base: ETH or USDC
- Robinhood Chain: ETH or USDG
- Ethereum: ETH, USDC, USDT or BTB

Payment goes to BTB's treasury and is credited within seconds to the wallet that paid: BTB one for one, anything else at $0.00003 per BTB. If a payment was not credited, the user pastes its transaction hash in the same panel.

**The balance is for app services only. It cannot be withdrawn as tokens.** Support must say this plainly before anyone tops up a large amount.

[Back to the handbook](../README.md)
