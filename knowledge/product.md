# What BTB is

BTB Finance is a web app and a public API for liquidity providers (LPs): people who deposit two tokens into a DEX pool and earn a share of the trading fees. The app runs today at **https://mcp.btb.finance** and moves to **https://btb.finance** when the domain is switched (btb.finance still shows the old app until then). No login: you connect a wallet (EVM, Solana, or both), and most pages work without one.

BTB does five things:

1. **Finds** the pools worth providing liquidity to, with numbers we measure ourselves.
2. **Shows** what LPs really earned there, and who is winning.
3. **Adds** liquidity at the best price, in the app, on many DEXes and chains, including Solana.
4. **Manages** the position afterwards, moving the range when the price leaves it.
5. **Answers any AI app**: every feature is a tool in the public API and MCP connector (see [API and MCP](api-and-mcp.md)).

Using the app to find, compare and add liquidity is free. Some services cost BTB, and heavy API use is paid per call (see [pricing](pricing.md)). Every Friday, people who used the app share a reward pool by points (see [BTB token and payouts](btb-token-and-payouts.md)).

## The pages

Paths are the same on mcp.btb.finance today and on btb.finance after the switch.

| Page | Path | What it does | Wallet needed |
|------|------|--------------|---------------|
| Home | / | Live numbers, ask box, what BTB does | No |
| Overview | /overview | The best yields today: pools, Aave, Morpho, Pendle, Solana lending, liquid staking, DEX APRs | No |
| Pools | /pools | Every pool we track, with search, chain and DEX filters (with logos), risk grade, APR, TVL, fees | No |
| Pool page | /pools/{chain}/{pool} | One pool: range simulations, measured APR, Add LP | No |
| Add LP | /pools/{chain}/{pool}/add | Pick a range, see what it would earn, deposit. Zap from any token if you lack one side | To deposit |
| Earn | /earn | Lending, vaults, staking, Pendle, Kamino | To deposit |
| Swap and Bridge | /swap, /swap/bridge | Best price across DEXes on EVM chains, Jupiter on Solana; bridges between chains | Yes |
| Portfolio | /portfolio | Tokens, LP positions and protocol positions on every EVM chain and Solana, with suggestions | Yes |
| Smart LPs | /smart-lps | LPs who beat holding; copy a range | To copy |
| Scan | /scan | Token check: a free quick check, or a full paid scan | To pay |
| Mine | /mine | Daily check-in, XP, the weekly reward pool | Yes |
| Allocate | /allocate | Which Aero pools pay sAERO holders most | Yes |
| Ask | /ask | AI chat that uses every BTB tool, plans first and shows an approval card before anything is signed | Optional |
| DEXes, RWA | /dexes, /rwa | Fee APR by DEX; real world asset tokens and who may buy them | No |
| Widgets | /widgets | Prompts for Claude phone widgets | No |
| Developers, Data, Try, Pricing, Status | /developers, /data, /try, /pricing, /status | The API for builders and companies | No |
| Sign | /sign/... | Opens a sign link: preview, dry run, sign in your own wallet | Yes |
| Docs | /docs | The user manual | No |

Old paths (/discover, /dashboard, /agent, /bridge and others) redirect to the new pages.

## The core ideas

**Concentrated liquidity.** On the DEXes BTB supports, an LP picks a price range. Fees are earned only while the price is inside it. A tighter range earns more per dollar but leaves the range sooner.

**Measured, not estimated.** Most sites show APR as trading fees divided by everything deposited in the pool. That is wrong for concentrated liquidity. BTB reads each pool's own fee counters on chain and shows what a ±5% range **really earned**, after the DEX's own cut of the fees. See [numbers](numbers.md).

**Smart LPs.** Every day BTB looks at real positions in the busiest pools and ranks the ones that beat just holding the two tokens. Anyone can copy a winning range.

**Auto-rebalance.** A user moves a position into their own auto wallet: a smart wallet only they own, at the same address on every chain. The BTB agent checks it on the interval the user picks and, when the price leaves the range, moves the same range width next to the price. It is designed so BTB can never withdraw or send funds anywhere but back to the owner. Only the owner can withdraw, pause or change settings. The auto wallet has **not been audited yet**, and users are told so. How it works, step by step: BTB's contracts.

**Token Scan.** A paid report on one token: a grade from 0 to 100 (A to F), red flags from contract and holder checks, liquidity and flow, the suggested LP range, and what LPs really earned on its pools. Anyone can read a scan free for 24 hours after someone paid for it.

**Solana.** Solana wallets work across the app: balances, Orca and Raydium LP positions with their fees, Jupiter swaps, and Add LP on Orca and Raydium concentrated pools. Withdrawing and collecting fees on Solana still happens on the DEX's own site (Portfolio links there). Auto-rebalance stays EVM only.

**Sign links.** Every action the app or an AI app builds is dry run first and opened as a sign link with a preview of what changes. BTB never signs or sends for the user. See [API and MCP](api-and-mcp.md#nothing-is-signed-by-btb).

## What BTB is not

- Not a custodian of positions: users' tokens and LP positions stay in their own wallet or their own auto wallet. (The BTB balance used to pay for services is held by BTB, and cannot be withdrawn.)
- Not financial advice: we show data and tools, never promises.
- Not a DEX: trades and liquidity go to the DEXes themselves.

[Back to the handbook](../README.md)
