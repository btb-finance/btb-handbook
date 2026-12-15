# How BTB runs

A high-level map of how BTB runs.

## The pieces

| Piece | What it is |
|-------|------------|
| BTB server | One Rust program on Flux (a decentralized cloud). It serves the BTB site, the API and MCP connector, the sign pages, the Ask chat, and psxlens.com with its API. Answers come from memory caches kept warm, so pages are fast |
| Database | Postgres next to the server on Flux, with a daily encrypted backup to a second Flux app |
| Convex (old backend) | Still runs the jobs that move money or hold old user data: weekly reward payouts, auto-rebalance, LP range alerts, check-in history. Everything else has left it. Its last jobs move to the Rust server one by one, payouts and auto-rebalance last |
| Old web app | The Next.js app still answers at btb.finance until the domain moves to the new server. No new work goes into it |
| Smart accounts | Each auto-rebalance user's own auto wallet. It can only use DEX integrations BTB approved, and changes to that list go through a multisig |
| Rebalancing | Runs through restricted permissions that are designed so funds can only go back to the owner |
| BTB Safe | A multisig (2 of 3). Receives app top-ups and holds the admin settings |
| Rewards wallet | A separate wallet that receives BTB's 1% trading fee and pays the weekly rewards |
| Video project | A separate Remotion project (private repo) that builds videos in code |

## Background jobs on the BTB server

| Job | Runs | What breaks if it stops |
|-----|------|-------------------------|
| Pool list | Hourly | Pools and APRs go stale |
| Measured ±5% APR (EVM and Solana) | Continuously, oldest pools first | The pool list falls back to estimates |
| Live pool prices | Every 10 seconds per chain | Token and pool prices drift |
| RPC node ranking | Every 15 minutes; node list refreshed daily | Chain reads slow down or fail |
| Wallet reads | Hourly for wallets looked at in the last day | Portfolio answers get older |
| PSX market data | Through the trading day, with catch-up of missed sessions | PSX Lens prices go stale |
| Database backup | Daily | No recent backup to restore from |
| Smart LPs | Daily (still in Convex) | Smart LPs page goes stale |
| Weekly rewards | Settles each Friday (still in Convex) | Rewards are late |
| Auto-rebalance checks, LP alerts | Continuously (still in Convex) | Positions stay out of range; alerts stop |

## Health

Anyone can check https://mcp.btb.finance/health: whether the server and database are up, how many pools are loaded, how many chain nodes work, memory use, and how the last run ended. Usage numbers are at /api/v1/stats and on /status.

## Data sources

Public data providers for pools, prices, token safety and reward campaigns; Jupiter for Solana swaps and tokens; public RPC nodes picked and ranked automatically; and the chains themselves for every on-chain read.

[Back to the handbook](../README.md)
