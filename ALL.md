# BTB Handbook: everything in one file

The whole public BTB handbook, page after page, for AI agents and anyone who wants it in one read. Source: https://github.com/btb-finance/btb-handbook

---

<!-- README.md -->

# BTB Handbook (public)

Everything about BTB Finance in one place: what it is, how it works, the numbers it shows, how to talk about it, and the playbooks for content, community and support. Written for marketing teams, partners, and the AI agents they use.

**For AI agents:** read ALL.md for the whole handbook in one file. Raw text: https://raw.githubusercontent.com/btb-finance/btb-handbook/main/ALL.md

## What BTB is, in one paragraph

BTB Finance is a liquidity app and a public API. It finds the pools worth providing liquidity to on 15 chains including Solana, reads wallets on 50+ chains, shows what LPs really earned there (measured on chain, not estimated), adds liquidity at the best price, and can manage the range afterwards. Every feature is also a tool that any AI app (Claude, ChatGPT and others) can use through the BTB MCP connector. Nothing is signed by BTB: every action is dry run first and signed by the user in their own wallet. Every Friday, people who used the app share a reward pool in BTB by points. BTB also runs PSX Lens, a Pakistan Stock Exchange site and API.

## Start here

1. What BTB is: the product, every page, the core ideas
2. What changed recently
3. Brand voice: wording, required risk lines, examples
4. Official links and scams
5. Glossary

## Knowledge

- What BTB is
- What changed since 15 November 2026
- API and MCP: the tools every AI app can use, sign links, widgets
- PSX Lens: our Pakistan Stock Exchange site and API
- Pricing: what is free, what costs BTB, the swap fee, paid API use
- BTB token and weekly rewards
- Chains and DEXes: what works where
- Every number BTB shows: how each is made and how it goes wrong
- How BTB runs
- Audience and competitors
- Brand voice
- Official links and scams
- Glossary

## Playbooks

- Content engine: tweets and videos, from idea to post to feedback
- Video runbook: how a BTB video is made and checked
- Growth loop: the weekly cycle that turns feedback into more users
- Community: channels, moderation, the feedback log
- Support: answers to the questions users ask most
- Agent rules: what an AI agent working for BTB may and may not do

## Templates

Post log, feedback log, experiment log, research note.

## Rules that always apply

1. **Never promise returns.** Every number is a past result, measured on chain, or labelled as an estimate.
2. **Use the required risk lines** from brand voice whenever a reader could act on a number with money.
3. **Say BTB or BTB Finance.** No emojis and no dashes as punctuation in BTB copy.
4. **Never ask anyone for a seed phrase, private key or a signature,** and never send a sign link someone did not ask for.
5. **Contact is email only:** hello@btb.finance.

This handbook is kept in step with the team's private handbook. If a page here and the live app disagree, the app wins: tell hello@btb.finance so the page gets fixed.

---

<!-- knowledge/product.md -->

# What BTB is

BTB Finance is a web app and a public API for liquidity providers (LPs): people who deposit two tokens into a DEX pool and earn a share of the trading fees. The app runs today at **https://mcp.btb.finance** and moves to **https://btb.finance** when the domain is switched (btb.finance still shows the old app until then). No login: you connect a wallet (EVM, Solana, or both), and most pages work without one.

BTB does five things:

1. **Finds** the pools worth providing liquidity to, with numbers we measure ourselves.
2. **Shows** what LPs really earned there, and who is winning.
3. **Adds** liquidity at the best price, in the app, on many DEXes and chains, including Solana.
4. **Manages** the position afterwards, moving the range when the price leaves it.
5. **Answers any AI app**: every feature is a tool in the public API and MCP connector (see API and MCP).

Using the app to find, compare and add liquidity is free. Some services cost BTB, and heavy API use is paid per call (see pricing). Every Friday, people who used the app share a reward pool by points (see BTB token and payouts).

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

**Measured, not estimated.** Most sites show APR as trading fees divided by everything deposited in the pool. That is wrong for concentrated liquidity. BTB reads each pool's own fee counters on chain and shows what a ±5% range **really earned**, after the DEX's own cut of the fees. See numbers.

**Smart LPs.** Every day BTB looks at real positions in the busiest pools and ranks the ones that beat just holding the two tokens. Anyone can copy a winning range.

**Auto-rebalance.** A user moves a position into their own auto wallet: a smart wallet only they own, at the same address on every chain. The BTB agent checks it on the interval the user picks and, when the price leaves the range, moves the same range width next to the price. It is designed so BTB can never withdraw or send funds anywhere but back to the owner. Only the owner can withdraw, pause or change settings. The auto wallet has **not been audited yet**, and users are told so. How it works, step by step: BTB's contracts.

**Token Scan.** A paid report on one token: a grade from 0 to 100 (A to F), red flags from contract and holder checks, liquidity and flow, the suggested LP range, and what LPs really earned on its pools. Anyone can read a scan free for 24 hours after someone paid for it.

**Solana.** Solana wallets work across the app: balances, Orca and Raydium LP positions with their fees, Jupiter swaps, and Add LP on Orca and Raydium concentrated pools. Withdrawing and collecting fees on Solana still happens on the DEX's own site (Portfolio links there). Auto-rebalance stays EVM only.

**Sign links.** Every action the app or an AI app builds is dry run first and opened as a sign link with a preview of what changes. BTB never signs or sends for the user. See API and MCP.

## What BTB is not

- Not a custodian of positions: users' tokens and LP positions stay in their own wallet or their own auto wallet. (The BTB balance used to pay for services is held by BTB, and cannot be withdrawn.)
- Not financial advice: we show data and tools, never promises.
- Not a DEX: trades and liquidity go to the DEXes themselves.

---

<!-- knowledge/whats-new.md -->

# What changed since 15 November 2026

A month of work, in one place. Each line points to the page that now explains it. Newest first.

## December 16 to 19

- **Grouped tools.** The MCP connector now lists a few grouped tools (token, pool, yield, lend, wallet, perps, stocks, scan, market, contract, build, tx, btb, manage) plus `find_tool`, about a tenth of the old size, so AI apps load it faster. Old tool names still work. Each group also has its own address (`/mcp/pool` and so on) and REST routes (`/api/v1/<group>/<action>`). See API and MCP.
- **Tokenized stocks tracker.** Pages for venues, networks, issuers and perpetuals, with Coinbase as a new source and "N of M markets reporting" shown honestly.
- **Arbitrage scanners** (read only): funding rate and basis across perp venues, price gaps, depeg watch, new listings. Pages: /funding, /scanners, /intel. Trades would only ever run through the user's own BTB Smart Account.
- **Token scan rebuilt:** grades, supply concentration, holder groups and charts on /scan, from the new `token_scan` tool.
- **Earn pages per asset:** /earn/usdc, /earn/eth, /earn/sol and more.
- **Solana:** transactions that need several signers, and a relay to send them.
- **Agent discovery:** an Agentic Resource Discovery file at `/.well-known/ard.json`.

These pages are live at mcp.btb.finance. btb.finance still shows the old app until the domain switch.

## December 15

- **Solana liquidity in the app.** Add LP now works on Solana for Orca and Raydium concentrated pools, through the same deposit tool and the same Add LP page as EVM chains. Solana LP positions show in Portfolio with their fees. "Zap from any Solana token" swaps any token into a position first. Meteora is next. See chains and DEXes.
- **Uniswap V4 deposits.** Add LP works on Uniswap V4 pools without hooks on Ethereum, Base, BNB Chain, Unichain, Robinhood Chain and Arc, including pools that hold native ETH.
- **Solana swaps on the Swap page** when a Solana wallet is connected (Jupiter, same 1% fee).
- **Max buttons fixed everywhere.** One server rule decides the Max amount: tokens in full, native coins keep a little back for fees (0.015 SOL on Solana). A deposit at Max no longer fails with "Not enough".
- **Pools page:** a search bar, and logos in the chain and DEX pickers.
- **New home page** with live numbers and no heavy images.
- **ChatGPT connector setup fixed** (the server now answers every setup call ChatGPT makes).
- **Claude widgets.** /widgets pages on btb.finance and psxlens.com, and a data-only connector at `mcp.btb.finance/mcp/data` that phone widgets accept. See API and MCP.
- **PSX Lens:** Ask on PSX (with Urdu prompts), a real dividend calculator, ex-date price moves, live intraday data, the `top_dividend_payers` tool. See PSX Lens.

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

- **Leaving Netlify and Convex.** The API and the site moved to our own server on Flux, written in Rust. Pools, prices and range APRs no longer come from Convex. See how BTB runs.
- **Postgres on Flux** (live since December 3) with daily encrypted backups.
- **Paid API:** pay per call with USDC (x402), or sign in with a wallet and get an API key with a balance. See pricing.
- **Wallet reads** across 157 protocols, read once an hour per wallet and answered from that read in between.
- **Live prices** from the pools themselves every 10 seconds.
- **Solana in the API:** wallets, Jupiter swaps, Pump token launches and creator fee claims.
- **PSX Lens joined the BTB server:** one codebase, one account system, contact by email only.
- The human check and Turnstile challenge were removed from check-in (November 26).

---

<!-- knowledge/api-and-mcp.md -->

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
- **PSX Lens:** Pakistan Stock Exchange data, same server (see PSX Lens).

## Nothing is signed by BTB

A build tool never sends anything. It returns:

1. A **preview**: what the wallet pays, what it gets, fees and timing.
2. A **dry run** of every step, in order, on the chain's real state. If any step would fail, no link is made.
3. A **sign link** (`mcp.btb.finance/sign/...`) and a QR code. The person opens it, checks the preview again, and signs in their own wallet.

Sign links expire (20 minutes for most; swap steps are rebuilt fresh when signed). Solana steps are built fresh at signing because Solana transactions expire within about a minute. Safe multisig wallets get "propose to Safe" instead.

## Limits and payment

Free use has per-minute limits; past them, calls are paid per call in USDC. See pricing.

## Widgets

People can put BTB or PSX Lens data on their phone's home screen with Claude widgets. Ready prompts live at btb.finance/widgets and psxlens.com/widgets. Widgets only accept connectors that cannot move money, which is why `/mcp/data` exists.

---

<!-- knowledge/psx-lens.md -->

# PSX Lens

PSX Lens (https://psxlens.com) is our Pakistan Stock Exchange site and API. Since December 2026 it runs on the same Rust server as BTB, with the same account system: one login, one API key and one balance work on BTB data and PSX data.

## What it does

| Page | What it shows |
|------|---------------|
| Today (home) | Market board, top movers, the market wrap |
| Stocks | One page per company: price, history, dividends, financials, announcements |
| Screener | Filter every listed company |
| Dividends | Upcoming ex-dates, this week's payers, a dividend income calculator, price moves around ex-dates |
| Sectors, indices | Sector pages with written analysis; index history |
| Portfolio | A user's own holdings and trades |
| Ask | An AI chat over PSX data (English and Urdu) |
| Learn | Guides for new investors |
| Developers | The PSX API (`api.psxlens.com/v1/...`), keys, sign in with PSX Lens for other apps |
| Widgets | Prompts for Claude phone widgets |

## Rules for PSX Lens

- **Quotes are delayed** and labelled so. Prices are as traded, not adjusted for corporate actions (an adjusted close exists for ex-events since 2026-11-09).
- **Dividend history has a start date.** Few years of payouts can mean our data starts late, not that the company stopped paying. Say so.
- **Not investment advice.** Same as BTB: data and tools, never promises.
- **Contact is email only:** hello@btb.finance. No phone numbers, no WhatsApp, no donations, anywhere.
- AI agent keys (`pl_live_...`) can create, edit and delete a user's portfolios and trades. Support must tell users to share them only with agents they trust and to revoke them when in doubt. Keys can never place orders or move money.

## Where it runs

Same server and database as BTB (see how BTB runs). PSX pages and data answers are cached on the server so bot floods do not slow it down.

---

<!-- knowledge/pricing.md -->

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

Outside apps and AI agents use the same tools as the site (see API and MCP). Live prices: mcp.btb.finance/api/v1/pricing.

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

---

<!-- knowledge/btb-token-and-payouts.md -->

# BTB token and weekly rewards

## The token

| | |
|---|---|
| Name | BTB |
| Chain | Ethereum mainnet |
| Contract | `0x88888888c90CD71B35830daBFD24743DbC135B51` |
| Where it trades | Uniswap V4 (BTB/USDC and BTB/ETH) |
| Buy in the app | The Swap page, from ETH to BTB on Ethereum |

**"BTB" means both the app and the token.** In public, say "BTB Finance" for the company or app when it could be unclear. Always check the contract address: copycat tokens use the same name.

What BTB is used for:
- Paying for app services (see pricing).
- Holding 10,000 BTB unlocks LP range alerts (a feature, not a reward: alerts still cost 1 BTB per check).
- **Holding BTB boosts daily check-ins** (the holder bonus, below). This rewards people who keep their BTB instead of selling it.

## The holder bonus

Every daily check-in pays extra XP for the BTB in the wallet:

- **1 XP per 100 BTB held**, on every check-in.
- Counted on the **lower** of the BTB held at the last check-in and now, so buying just before a check-in does not help, and selling cuts the bonus straight away.
- **At most 10,000 XP per check-in** (reached at 1,000,000 BTB), so one large holder cannot take the whole weekly pool.
- **Only with a check-in.** Holding without checking in earns nothing.
- The XP joins that week's points, so a bigger bonus means a bigger share of Friday's pool. If this page and the app disagree, the app wins.

**How to say it:** "Holding BTB boosts your daily check-in points." Never give it as an APR, interest or yield.

## Where the money comes from

BTB earns a **1% fee on trades that outside arbitrage bots make through BTB's token pools** on Uniswap V2 on Ethereum. When the price of a paired token moves on the market, bots trade through these pools to close the gap, all day. BTB itself does not trade, users' deposits and LP positions are never used, and **no new BTB is created**. A busy market means a bigger week; a quiet market means a smaller one.

The app's own fees (the 1% swap fee, scans, checks, rebalances) are separate.

**How to say it:** "BTB earns a 1% fee on trades through its token pools, and 100% of that fee goes back to users every Friday." BTB itself has no tax: never say the fee is on BTB trades.

| Do not say | Why |
|------------|-----|
| "We mint BTB for rewards" | Nothing is minted |
| "Earn X% a week" | The pool is whatever trading brought in that week |
| "Hold BTB to earn" or "X% APR for holding" | Holding only boosts check-in points |
| "Revenue from your deposits" | Users' deposits are never touched |
| "100% of revenue goes to users" | It is 100% of the trading fee; app fees are not shared |

## The weekly rewards

- **What:** a weekly reward pool for people who **use** the app, paid in BTB, funded by the trading fee above.
- **When:** the week closes every Friday, 00:00 UTC; payments go out over the following hours.
- **Who gets what:** split by points earned **that week** (check-ins with the holder bonus, quests, using the app). Never a fixed rate: the pool is whatever came in that week.
- **How:** BTB is sent to the user's wallet, or moved into their app balance to pay for services.
- **Coming soon:** payouts sent automatically with no claiming, small shares rolled into the next week, and XP for people who use BTB through AI apps and the API too.

**Public wording:** "Weekly rewards: users earn points by using the app, and the pool is divided by points." Never call it interest, yield, a dividend or a return on holding BTB. Any post about rewards ends with: "Weekly rewards go to people who use the app, by points. Amounts change every week."

---

<!-- knowledge/chains-and-dexes.md -->

# Chains and DEXes

What works where, as of 15 December 2026. The app is the source of truth; update this page when it changes.

| Feature | Chains | DEXes |
|---------|--------|-------|
| Pools (see pools) | 15 chains: Ethereum, Base, BNB Chain, Robinhood Chain, Arc, Arbitrum, Optimism, Unichain, Avalanche, Ink, Polygon, Monad, HyperEVM, Solana and Sui (Sui read only). Wallet reads cover 50+ EVM chains plus Solana | Most concentrated liquidity DEXes on those chains; on Solana: Orca, Raydium, Meteora |
| Add LP in the app | Ethereum, Base, BNB Chain, Robinhood Chain, Arc, Arbitrum, Optimism, Polygon, Avalanche, Unichain, **Solana** | EVM: Uniswap V3 and its forks (Pancake, SushiSwap, Giga), **Uniswap V4 pools without hooks**, Aerodrome Slipstream (old) and Aero, Ramses, UP, Alandale, Metric (where each one is deployed). Solana: **Orca Whirlpools and Raydium concentrated pools**. Meteora is next |
| Zap (any token into a position) | Same as Add LP; on Solana through Jupiter swaps first | Same as Add LP |
| LP positions in Portfolio | Every EVM chain we read, and Solana | EVM position NFTs; Solana: Orca and Raydium (Meteora not yet) |
| Swap | Every EVM chain with an aggregator route, and Solana (Jupiter) | Best route across DEXes. BTB's 1% fee applies |
| Auto-rebalance | Base, Robinhood Chain | Base: Aerodrome Slipstream, Uniswap V3. Robinhood Chain: UP, Giga, Alandale, Uniswap V3. Not on Solana |
| Measured ±5% APR | Every chain with on-chain pools, and Solana (Orca, Raydium) | Uniswap V3 and its forks, Aerodrome Slipstream, Uniswap V4, Orca, Raydium. Not Algebra based DEXes |
| Smart LPs | Ethereum, Base, BNB Chain, Arc, Robinhood Chain (needs 2.5 days of data after a position is found) | Uniswap V3 style pools with NFT positions. Not yet Uniswap V4, Pancake Infinity, Algebra or Solana |
| Token Scan | Ethereum, Base, Robinhood Chain, Arbitrum, Optimism, BNB Chain, Polygon, Unichain | Any token with a pool |

**Names we show.** PancakeSwap is called **Pancake** (since 2026-11-18; its V4 pools stay "Pancake Infinity"). Aerodrome and Velodrome merged into **Aero**: only Aero's own contracts are labelled Aero. Pools on the old Aerodrome Slipstream contracts still work and show as **"Aerodrome Slipstream (old)"**.

**Uniswap V4 note.** Only pools without hooks are built in the app (a hook can change how a pool behaves). Deposits go through Permit2: the first deposit of a token asks for two approvals (the token to Permit2, then Permit2 to the position manager for 30 days). Pools that hold native ETH take ETH directly.

**Solana note.** A Solana deposit is one transaction. Opening a position locks a little SOL as rent for the position accounts (most comes back when the position is closed), so the Max button keeps 0.015 SOL back.

## Each DEX's cut of the fees

Some DEXes keep part of every swap fee before LPs get it. BTB reads the cut from each pool on chain. Typical values in November 2026:

| DEX | LPs keep |
|-----|----------|
| Uniswap V3 (fee switch on) | 75% on 0.05% pools, about 83% on 0.3% pools |
| Pancake V3 on BNB Chain | 66 to 68% |
| Pancake V3 on Ethereum and Base | 88% |
| Ramses V3 | 50% |
| Giga | 0 to 100% depending on the pool (some pay LPs only in GIGA rewards) |
| Aerodrome Slipstream, unstaked | 90 to 100% |
| Uniswap V4 | 100% of the LP fee (the protocol fee is charged on top) |

On Aerodrome and UP, a position staked in a gauge earns AERO or UP rewards instead of trading fees.

---

<!-- knowledge/numbers.md -->

# Every number BTB shows

For each number: where it appears, how it is made, whether it is **measured** (read from the chain) or an **estimate**, and how it goes wrong. Owner of this page: Data and research.

## Discover

| Number | How it is made | Kind |
|--------|----------------|------|
| **APR** with the tag "±5% · 7d" | What a ±5% range, reset once a day, really earned over the last 7 days, read from the pool's own fee counters (`feeGrowthInside`). Already after the DEX's cut. A daily job measures it | Measured |
| APR with the tag "±5% · 7d · scaled" | Same, but the pool has no liquidity edges near ±5%, so it was measured on the nearest edges and scaled to ±5%. Assumes the price stayed within ±5% | Measured, then scaled |
| APR with no tag | Whole-pool fees: 24h volume × fee tier ÷ TVL × 365, after the DEX's cut where we could read it | Estimate |
| Hover text "vs holding" | Fees plus the price move against just holding the two tokens, over the measured days | Measured |
| "In range X%" | Share of time the price was inside the band | Measured |
| "DEX keeps X%" | The DEX's own cut of swap fees, read from the pool | Measured |
| TVL, 24h volume, 24h fees | From data providers (DefiLlama, GeckoTerminal, DexPaprika, DexScreener) | Reported by others |
| Merkl reward | Extra APR from a Merkl campaign on the pool | Reported by Merkl |

## Smart LPs

| Number | How it is made |
|--------|----------------|
| Range (for example −4.5% to +6.4%) | The position's edges as moves of the first token's price, from when we started measuring it |
| Days | How long we have measured it (at least 2.5) |
| In range | Seconds in range ÷ seconds measured, from the pool's own counters |
| Fee APR | Fees earned ÷ value at the start, per year |
| vs hold | Position value now plus fees, against holding the starting tokens. Positive means it beat holding |
| Value | In dollars at today's price |

A "smart LP" is ahead of holding, in range at least 70% of the time and worth at least $500. Positions whose liquidity changed start a new measurement window.

## Scan

| Number | How it is made | Kind |
|--------|----------------|------|
| Grade 0 to 100, letter A to F | Weighted from safety, liquidity, holder spread and flow; capped when a hard red flag fires | Model |
| Red flags | Contract and holder checks from GoPlus and on-chain reads | Reported, then judged |
| Suggested range | Sized from 30 days of price, shifted toward where trading is heading | Estimate |
| Pool "Yearly fees" | 24h volume × fee ÷ liquidity × 365: what an average LP earns | Estimate |
| "±5% earned X% in Nd", "N smart LPs", "DEX keeps X%" | From the Discover and Smart LP measurements above | Measured |

## Simulate and Add LP

Expected fees, IL (impermanent loss) and backtests are **estimates**. When the pool has a measured ±5% rate, the simulator uses it for the fee rate and says so.

## How numbers go wrong (learned the hard way)

- **A fast empty answer is a warning.** A data source can answer "nothing" when it really failed. Treat a sudden zero as a failure until proven otherwise.
- **Partial answers** can look complete: compare counts with yesterday.
- **Block times change.** Base got faster; converting "7 days back" with an old block rate landed 10 days back.
- **Tokens priced from their own pool** fake a TVL. Discover drops pools whose TVL no real money backs.
- **Dynamic fee pools** report a flag instead of a rate; they are left unpriced rather than guessed.

## What counts as wrong

| Check | Flag it when |
|-------|--------------|
| Freshness | Discover not refreshed in 12 hours; measured APR or Smart LPs not updated in 36 hours; prices older than 1 hour |
| A chain goes quiet | A chain shows less than half the measured pools or tracked positions it had yesterday |
| Measured APR | Below 0, above 5,000%, or more than 3x yesterday's value for a pool with TVL over $1M |
| DEX cut | Differs from the table in chains and DEXes without a known change |
| Smart LPs | Any listed LP under 2.5 days, under 70% in range, under $500, or behind holding |
| Prices and TVL | More than 2% away from DefiLlama for majors (ETH, BTC, stables), or TVL more than 50% away |
| Scans | A pool's "±5% earned" or smart LP count differs from Discover or Smart LPs |

When a number looks wrong: report it to the CTO with a link and a screenshot of the app (see escalation). The CTO decides whether to hide it. Never change it by hand.

---

<!-- knowledge/systems.md -->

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

---

<!-- knowledge/audience-and-competitors.md -->

# Audience and competitors

## Who BTB is for

| Who | What they want | What we show them |
|-----|----------------|-------------------|
| **Active LP** (main target) | Better ranges, less babysitting, real numbers | Measured APR, smart LPs to copy, auto-rebalance |
| **New LP** | A safe first position without learning everything | Simulate, stable pairs, one-sided adds, plain docs |
| **Token trader** | Is this token safe, and is its pool worth LPing | Token Scan |

"The right users" means people who will LP with real money and come back. A big new audience that never adds liquidity is not the goal.

## Competitors

| Name | What they do | Where BTB is different |
|------|--------------|------------------------|
| Revert Finance | LP analytics and paid automation | BTB charges a small flat fee per action |
| Metrix Finance | LP simulator and tracker with paid plans | BTB's simulator and discovery are free, and you add liquidity in the same app |
| vfat | Multi-chain yield app with a smart wallet that automates LPs | Measured APR and smart LPs to copy |
| Krystal | LP management, automation and vaults | Same idea; BTB shows measured results and lets you copy winners |
| Drippy Finance | Membership: LP terminal plus course and coaching | BTB is free to use, no membership |
| Snuggle, MaxFi | Automated LP vaults | BTB keeps the position in the user's own wallet, not a shared vault |
| HawkFi | LP automation for Solana, now on Robinhood Chain | BTB covers many EVM chains and DEXes |

Comparison pages live at btb.finance/vs. Never quote a competitor's price or claim in a post without checking their own site that day and naming the date.

## Our one line

> **See what LPs really earn, copy the ones who win, and let BTB manage your range.**

---

<!-- knowledge/brand-voice.md -->

# Brand voice and wording

## Voice

- **Plain.** Short sentences, everyday words. Write like you would explain it to a friend who has used a DEX once.
- **Proof first.** Lead with the number, then why it matters, then the link.
- **Calm.** No hype words: "moon", "insane", "guaranteed", "risk free", "passive income".
- **Honest.** Say what went wrong as clearly as what went right.
- **No emojis** in the app, docs or BTB posts. No dashes as punctuation: use a full stop, a comma or a colon.

## Names

- Say **BTB** (the app and the token) or **BTB Finance** (the company). Do not name the other tokens and contracts behind BTB in posts; BTBB only when explaining Bear staking.
- Spell chains and DEXes the way they spell themselves today: Base, BNB Chain, Robinhood Chain, Solana, Uniswap, Pancake (not PancakeSwap since November 2026), Aero. Pools on the old Aerodrome Slipstream contracts are "Aerodrome Slipstream (old)".
- In narration, write tickers the way the voice should say them: "Ethereum", "U S D C".

## Required lines

Use these exact lines (only BTB can change them):

| When | Line |
|------|------|
| A past result (APR, smart LP, vs hold) | "Past results, measured on chain. Not a promise of future returns." |
| A "copy this range" call | "LPing can lose money against holding. Check the range before you add." |
| A token grade | "A scan is data, not advice." |
| A rewards amount | "Weekly rewards go to people who use the app, by points. Amounts change every week." |

A post needs the line when a reader could act on it with money: a number for a pool, a range, a token, or a rewards amount. Any post that explains how rewards work also ends with the rewards line.

**When someone asks "is it interest, yield or staking?"** Do not repeat the banned words, even to deny them. Say what it is: "No. Rewards come from using the app, like daily check-ins, and holding BTB boosts those check-in points. Nothing is locked. Each week's pool is split by points, so the amount changes every week." That answer explains rewards, so it still ends with the rewards line above.

**Short form for X** when the full lines do not fit in one post: "Past results, not a promise. LPing can lose money vs holding." Never drop it; put it in the first reply only if even the short form does not fit.

## Visuals

- The BTB logo, used as is. In videos the logo is the mascot (eyes above the BB mark).
- Video style: storybook, cream paper texture, drawn scenes, handwritten titles.
- Screenshots of BTB's own app are fine in posts. Never screenshots of other apps. Videos are built in code, never recorded.

## Good and bad

| Instead of | Write |
|-----------|-------|
| "Earn 117% APR on WETH/USDC!!!" | "A ±5% range on WETH/USDC (Aerodrome, Base) earned 117% APR over the last 10 days, measured on chain. Past results, measured on chain. Not a promise of future returns." |
| "Best LPs make insane returns, copy now" | "This LP has stayed in range 90% of the time and is 1.2% ahead of holding after 2 weeks. See the range: link" |
| "This token is safe" | "We graded TOKEN a B: deep liquidity, no tax, but the top 10 wallets hold 41%." |

---

<!-- knowledge/links-and-scams.md -->

# Official links and scams

## The only official links

| What | Link |
|------|------|
| App | https://btb.finance (the new app runs at https://mcp.btb.finance until the domain moves) |
| Docs | https://btb.finance/docs |
| API and MCP connector | https://mcp.btb.finance/mcp |
| Sign links | Only ever start with https://mcp.btb.finance/sign/ (old ones: https://btb.finance/sign) |
| PSX Lens | https://psxlens.com and its API https://api.psxlens.com |
| Email | hello@btb.finance (the only contact; no phone, no WhatsApp) |
| X | https://x.com/BTB_Finance |
| Discord | https://discord.gg/bqFEPA56Tc |
| GitHub | https://github.com/btb-finance |
| BTB token (Ethereum) | `0x88888888c90CD71B35830daBFD24743DbC135B51` |

Anything else claiming to be BTB is fake until this page lists it.

## What BTB never does

Post this, pin it, and repeat it often:

> BTB will never DM you first, never ask for your seed phrase or private key, never ask you to "validate" or "sync" a wallet, and never run an airdrop that needs you to send tokens. The only signatures BTB asks for happen inside btb.finance, and the wallet shows exactly what you sign.

**About signatures:** the app does ask users to sign in and to confirm transactions in their own wallet. Sign links made by the API (when a user asks an AI app to build something) open on mcp.btb.finance/sign and show a preview and a dry run first; that is the product working. The rule for staff and agents is: never ask a user to sign anything outside btb.finance or mcp.btb.finance, and never send anyone a sign link they did not ask for.

## Common scams to watch for

- Fake support accounts replying to users who ask for help.
- Copycat sites with a similar domain, and fake "claim your BTB payout" pages.
- Fake airdrops of a token named BTB on other chains.
- Fake "BTB" or "PSX Lens" support on WhatsApp or by phone: we have neither, only hello@btb.finance.
- Look-alike sign pages: a real one is on mcp.btb.finance and always shows a preview and a dry run.
- Copycat tokens with the same symbol: always check the contract address.
- Impersonators of team members in DMs.

## What to do when you see one

1. Screenshot it and save the link.
2. Report it on the platform (X, Discord, the domain host).
3. Ban the account from our Discord if it is there.
4. Warn users in the official channels within the hour, using the text above.
5. If any user lost funds, follow escalation: it goes to a human at once.

---

<!-- knowledge/glossary.md -->

# Glossary

| Term | Meaning at BTB |
|------|----------------|
| LP | Liquidity provider: someone who deposits two tokens into a DEX pool and earns a share of trading fees. Also the position itself |
| Pool | A market on a DEX where two tokens trade, for example WETH/USDC |
| Range | The price band a concentrated position earns fees in. Written as moves from today's price, for example −5% to +5% |
| In range | The price is inside the band, so the position earns fees |
| APR | Yearly rate without compounding. At BTB the headline APR is measured (see numbers) |
| ±5% APR | What a ±5% range really earned on a pool, reset daily, over the last 7 days |
| Fee tier | The share of each swap paid as fees, for example 0.05% |
| DEX cut | The part of swap fees a DEX keeps before LPs are paid |
| IL (impermanent loss) | How much worse an LP did than just holding the two tokens because the price moved |
| vs hold | Fees plus IL: positive means the LP beat holding |
| Smart LP | A real position that is ahead of holding, in range at least 70% of the time and worth at least $500 |
| Copy range | Opening Add LP with a smart LP's range, moved to today's price |
| Rebalance | Moving a position's range back around the price |
| Auto wallet | A user's own smart wallet that BTB can rebalance; it is designed so BTB cannot withdraw from it |
| Compound | Adding earned fees or rewards back into the position |
| Gauge, staking | On Aerodrome, Aero and UP, depositing a position to earn reward tokens instead of fees |
| Scan | A paid token report: grade, red flags, liquidity, flow and LP plan |
| Grade | The scan's score from 0 to 100, shown as A to F |
| Red flag | A check that failed in a scan, for example a honeypot or a tax |
| BTB balance, credits | BTB inside the app, used to pay for services. Not withdrawable |
| Weekly payout | The weekly reward pool for people who used the app, divided by that week's points every Friday. Holding BTB adds a bonus to each check-in; holding alone earns nothing |
| Holder bonus | Extra XP on each daily check-in: 1 XP per 100 BTB held (the lower of last check-in and now), at most 10,000 XP. Made to reward keeping BTB instead of selling |
| Points | Earned that week by check ins, quests and using the app; decide each user's share of the payout. The points per action are shown in the app on the token page (btb.finance/token); the handbook does not copy them, so they cannot drift |
| Top-up | Paying ETH or stablecoins to add BTB balance |
| Multisig | A wallet that needs several people to sign. The BTB Safe (2 of 3) holds app top-ups and the admin settings. The weekly rewards wallet is separate: see Rewards wallet |
| Rewards wallet | The wallet that receives BTB's 1% trading fee and pays the weekly rewards. It is separate from the BTB Safe |
| Arbitrage | Buying where a price is low and selling where it is high. Outside bots do this through BTB's token pools; BTB does not trade, it takes a 1% fee on those trades |
| MCP | Model Context Protocol: the standard way AI apps (Claude, ChatGPT and others) call outside tools. BTB's connector is at mcp.btb.finance/mcp |
| Tool | One action in the BTB API, for example top_pools or build_swap. The site, Ask and outside AI apps all use the same tools |
| Connector | An AI app's link to an MCP server. The full BTB connector can build transactions; the data connector (/mcp/data) only reads |
| Sign link | A link to mcp.btb.finance/sign that holds a built transaction. Opens a preview and a fresh dry run; the user signs in their own wallet |
| Dry run | Running every step of a transaction on the chain's real state without sending it. No sign link is made if a step would fail |
| Preview | The summary on every build: what the wallet pays and gets, fees, timing, the dry run result |
| Zap | Turning one token into an LP position: swap into the pool's two tokens, then deposit |
| Max | The amount a Max button fills: a token's full balance, or a native coin's balance less a little kept for fees |
| x402 | A way for apps and AI agents to pay per API call in USDC, with a signature and no gas |
| API key | A key (btb_...) tied to a BTB account, for higher limits and paid use. One key works on BTB and PSX Lens |
| Ask | BTB's own AI chat, using free AI models and every BTB tool |
| Hooks (Uniswap V4) | Extra code a V4 pool can run on every trade. BTB builds deposits only for V4 pools without hooks |
| Permit2 | Uniswap's shared approval contract. V4 deposits approve tokens to it, then let the position manager use them |
| Orca, Raydium, Meteora | Solana DEXes. Orca and Raydium concentrated pools have Add LP in the app; Meteora is shown, Add LP next |
| Jupiter | The Solana swap router BTB uses for Solana swaps and zaps |
| Flux | The decentralized cloud the BTB server runs on |
| PSX Lens | Our Pakistan Stock Exchange site and API, on the same server and accounts as BTB |
| Agent (AI) | An AI worker with a human owner (see agent rules). Not the same as the BTB agent that rebalances |
| Funds-moving | Anything that can transfer tokens, change balances or credits, change contracts or admin settings, or pay out |

---

<!-- playbooks/content-engine.md -->

# Content engine

How BTB makes tweets and videos every week: create, check, improve, post, learn. Owner: CMO. Makers: content agents.

The edge we show is real data nobody else has: what a range **really** earned on a pool, the LPs who beat holding, a token's grade. Every piece of content points at one of those, with a link.

## Weekly rhythm

| What | How often | Source in the app |
|------|-----------|-------------------|
| Pool of the day: what a ±5% range really earned, after the DEX's cut | Daily | Discover |
| Smart LP of the day: a range that beat holding, and "copy it in one tap" | Daily | Smart LPs |
| Token scan highlight: grade and the red flags | 3 a week | Scan |
| Thread: one lesson about LPing, with our data | Weekly | Any |
| Video, 45 to 90 seconds | Weekly | BTB video project |
| What shipped this week | Weekly | Changelog |

## 1. Create

**Tweets and threads**
- Lead with the number, then why it matters, then the link. Three lines beat ten.
- One idea per post. A thread only when there is a story in steps.
- Write like a person: plain words, no buzzwords.

**Videos**
- Built in code in the BTB video project (Remotion), never screen recordings.
- Storybook style: paper texture, the real BTB logo as the mascot, drawn scenes, handwritten titles, 60 fps.
- Narration from a saved script, so each video can be improved next week instead of starting over.
- Keep scripts, scenes and tools in the video repo. Rendered files never go into git.
- Pronunciation: write tickers the way the voice should say them (for example Ethereum, U S D C).

## Where the numbers come from

| Post | Page to read it from |
|------|----------------------|
| Pool of the day | btb.finance/discover: the APR with the "±5% · Nd" tag; hover for days, in range and vs hold |
| Smart LP of the day | btb.finance/smart-lps: the top rows |
| Scan highlight | btb.finance/scan: recent scans are free to read for 24 hours |
| What shipped | The changelog in the app repo |

Pick "of the day" by: measured (has a tag), real size (TVL over $1M for pools, over $1,000 for an LP), and not featured in the last 14 days (check the post log). If nothing qualifies, skip that slot and post a lesson or a docs tip instead; never lower the bar.

## 2. Check (before the CMO sees it)

Every draft passes all of these:

-   Every number matches the app today, and the post links to the page that shows it.
-   Estimates say "estimate"; measured numbers say over how many days.
-   No promise of returns. Results come with a risk line where a reader could act on them.
-   Says BTB in public copy.
-   No wallet address of a private person shown without a reason; shorten it when shown.
-   Spelling, ticker names and chain names are right.
-   Videos: no blank or flickering frames, the voice says every word right, the length fits the platform, captions on.

## 3. Approve and post

- The CMO approves. Nothing goes out in BTB's name without it.
- Post at the times our audience is awake (start with mornings and evenings UTC, then follow the data).
- Every link carries a tag that says which post it came from (format in metrics), so visits and new wallets can be counted.
- Wording, required risk lines and good and bad examples: brand voice.
- Log it: date, channel, link, the idea, the draft version.

## 4. Feedback and improve

After 48 hours, for every post and video, fill in the log:

- Views, likes, replies, reposts.
- Clicks to the app and new wallets from the link tag.
- What people asked or complained about in the replies.

Every Monday the CMO and the content agents look at the week:

1. **Keep** the top three formats and make more of them.
2. **Fix** anything with views but no clicks: the hook works, the call to action does not.
3. **Kill** formats that failed twice.
4. **Hand on** every question from the replies: to the docs if it is a how-to, to the CTO if it is a bug or a feature request.
5. **Update** this playbook when a lesson repeats.

## Ideas that fit BTB

- "What a ±5% range really earned on WETH/USDC this week" versus the APR other sites show.
- "This LP beat holding by X% in 2 weeks. Here is the range. Copy it." (owner address shortened)
- "We graded this token: here are the three red flags."
- "Why the DEX takes part of your fees, and how much on each one."
- "Rebalancing explained in 60 seconds" (video).
- Weekly rewards recap: how much went to people who used the app (wording in brand voice; Legal checks the first one).

---

<!-- playbooks/video-runbook.md -->

# Video runbook

How BTB videos get made. The code lives in the private BTB video repo; ask the CMO for access.

## The setup

- **Two kinds of video since 19 December 2026:**
  - **Product videos** are narrated screen recordings of our own live site (the first: funding rate arbitrage on /funding; then pools, intel, scanners, RWA). A script drives a real browser frame by frame at 1080p, with a drawn cursor, highlight rings, captions and an end card, timed to an ElevenLabs voice (Aishwarya). Code and settings: `screen/` in the video repo.
  - **Story and meme videos** stay in Remotion (videos written in React code), as below.
- Never record or screenshot other companies' apps.
- **Style:** storybook. Cream paper texture, drawn scenes (hills, sun, clouds, night sky), handwritten titles, confetti, 60 fps. The BTB logo is the mascot, with eyes above the BB mark.
- **Voice:** Kokoro text to speech, voice `af_heart`. Music and sound are made in code, so nothing needs a license. Voice sits about 13 dB above the music; loudness normalised to −16 LUFS.
- **Rendered files** go to the team drive, never into git.

## Steps

1. **Script.** Write the narration in the repo's script file, one line per scene. Spell tickers as spoken ("Ethereum", "U S D C").
2. **Scenes.** Build or reuse scenes. Keep each line's timing inside its scene.
3. **Numbers.** Every number on screen comes from the app today; note the source page in the script.
4. **Render** at 60 fps.
5. **Check** (all must pass):
   - No blank or flickering frames (run the repo's frame check script).
   - Every word sounds right; add a pronunciation override for any word that does not.
   - Length: 45 to 90 seconds for X.
   - Captions on.
   - The required risk line where a number appears (see brand voice).
6. **Approve.** The CMO watches it end to end.
7. **Post** and log it in the post log.

## Lessons already learned

- SVG filters and fading whole groups made Chrome drop frames during renders: fade shape by shape, use a pre-made paper texture image.
- Save every script, so next week's video improves on this one instead of starting over.

---

<!-- playbooks/growth-loop.md -->

# Growth loop

How BTB gets more users who stay. One cycle per week. Owner: CMO, with the Community lead and the Data agents.

## The funnel we measure

| Step | Question | Measured by |
|------|----------|-------------|
| See | Did people see us? | Views on posts and videos |
| Visit | Did they open the app? | Visits with a link tag |
| Connect | Did they connect a wallet? | New wallets |
| Act | Did they do something real? | First scan, first LP added, first auto-rebalance |
| Return | Did they come back? | Wallets active again within 7 days |

**North star: wallets that come back within 7 days.** Everything else is there to move it.

## The weekly cycle

1. **Monday: look.** Fill in last week's funnel. Find the step with the biggest drop.
2. **Pick one experiment** aimed at that step. Write it in the log: what we change, what we expect, how we measure it.
3. **Run it for a week.** Change one thing at a time so we know what worked.
4. **Next Monday: decide.** Keep it, change it, or drop it. Write the result down, good or bad.

## Where feedback comes from

- Replies on X and Discord, logged by the Community lead every day.
- Support questions the agents could not answer.
- Where users stop in the app (the funnel above).
- A short question after a first LP: "What almost stopped you?"

Every Monday the top five items go to the CEO, CMO and CTO. Each one gets an owner or a clear "not now".

## Experiments worth trying first

- A free first scan for new wallets, so people feel the product before they pay.
- "Copy this range" links in posts that open the Add LP sheet ready to go.
- A weekly public leaderboard of smart LPs (owner addresses shortened).
- Partner posts with each DEX we support, using their pool's real numbers.
- Short videos pinned on the BTB profile explaining one flow each.

## Rules

- Never buy fake followers or fake volume. It poisons every number we measure.
- No referral or reward scheme without a legal check first.
- Growth never outranks safety: a feature that could lose user funds waits.

---

<!-- playbooks/community.md -->

# Community

Owner: Community lead, with the support agents.

## Channels

The official ones are listed in links and scams. Pin the "what BTB never does" message in every channel.

## Discord rules (post these)

1. Be kind. No insults, no spam.
2. No price talk or shilling of other tokens.
3. Never share a seed phrase or private key, and never trust a DM that offers help.
4. Report scams to the mods.
5. Support happens in the public support channel, never in DMs.

**Moderation:** first spam or rude post, delete and warn. Second, a 24 hour timeout. Scams, impersonation or a seed phrase request, ban at once.

## Replies

- Answer angry users first: anyone who says they lost money, is stuck, or is about to leave.
- How-to questions: answer with the docs page link.
- Never talk about price, returns, or what BTB will do with its token.
- Never promise dates, refunds or compensation. Escalate them.

## The feedback log

Every request, complaint and idea goes in the feedback log within a day. The live log is private (it has user handles); the template lives here.

**Weekly top five,** every Monday: rank by how many users asked plus how badly it hurts (blocks LPing beats nice to have). Send to the CEO, CMO and CTO with one line each and a link to the threads.

## Weekly number

**Median time to first human reply** in the support channel and on X mentions, during the hours someone is on duty, plus the count of feedback items logged. Target to start: under 2 hours.

---

<!-- playbooks/support.md -->

# Support

Owner: Community lead. First reply: support agents. Read first: product, pricing, glossary, escalation.

## Answers to the questions users ask most

**What does BTB cost?**
Finding, simulating and adding liquidity are free. Token scans cost 100 BTB; auto-rebalance costs 1 BTB per check plus about $0.10 (Base) or $0.50 (Robinhood Chain) per rebalance or compound, and each user's first 10 rebalances or compounds are free; LP range alerts cost 1 BTB per check. Full list: btb.finance/docs and pricing.

**Which chains and DEXes?**
See chains and DEXes. Add LP works on Ethereum, Base, BNB Chain, Robinhood Chain and Arc. Auto-rebalance on Base and Robinhood Chain.

**How do I add liquidity?**
Discover, pick a pool, Add LP. Pick a range, enter an amount, confirm in your wallet. You can add with one token: the range then sits on one side of the price. Docs: btb.finance/docs.

**What is BTB and where do I buy it?**
The BTB token on Ethereum, `0x88888888c90CD71B35830daBFD24743DbC135B51`. Buy it in the app at btb.finance/swap. See BTB token.

**What does my scan mean?**
The grade (0 to 100, A to F) weighs safety, liquidity, holder spread and flow. Red flags list what failed. The LP plan suggests a range. A scan is data, not advice.

**Is auto-rebalance safe? What does it cost?**
Your position sits in your own auto wallet. The BTB agent can only rebalance it inside the rules: it can never withdraw or send funds anywhere but back to you. Only you can withdraw, pause or change settings. The auto wallet has not been audited yet, so start small. Costs above.

**My transaction failed or is stuck.**
Check you are on the right network in your wallet. Check you have gas (ETH on Ethereum, Base and Robinhood Chain; BNB on BNB Chain; on Arc, the gas token the wallet shows). Look the transaction up on the chain's explorer: etherscan.io, basescan.org, bscscan.com, robinhoodchain.blockscout.com, or the explorer link the app shows. If a swap failed on price movement, try again or raise slippage a little. If it is pending for long, speed it up or cancel it in your wallet. Still stuck: escalate with the transaction link.

**Where are my funds or positions?**
Portfolio shows tokens and positions on every chain for the connected wallet. Auto-rebalanced positions sit in your auto wallet and show on Portfolio too. BTB does not take custody of your tokens or positions.

**Can I get a refund or credits?**
Collect the wallet, the transaction and what happened, then escalate. Only a human can decide. Agents never promise.

**Is this a scam? How do I reach the team?**
Only the links in links and scams are official. The team never DMs first. Real support happens in the public support channel on the official Discord. To report a fake account: report it on X or Discord, and tell the mods in the support channel with a link.

**Which pool, LP or token should I pick?**
Never pick for a user. Explain what the page shows and how it filters (for Smart LPs: ahead of holding, at least 70% in range, at least $500), link the page, and add: "LPing can lose money against holding. Check the range before you add."

## Checking a user's positions (read only)

A user can share their **public** wallet address. Open btb.finance/portfolio and paste it in the address field to view it read only. Never ask for a key, a seed phrase, a signature or a screen share of their wallet.

## When the docs could not answer

Answer as best you can, escalate if needed, then log the gap as a feedback item tagged "docs". The docs owner writes the missing page within a week.

---

<!-- agents/README.md -->

# Agent rules

BTB uses AI agents for volume work: drafting posts and videos, first replies in support, checking data, writing code on branches. Every agent has a human owner and works under these rules.

## Who they are

Every agent has a name, a seat and a human owner. In public an agent always says it is an AI assistant.

## What agents do

| Area | Agent does | Human owner approves |
|------|-----------|----------------------|
| Content | Drafts tweets, threads, video scripts and scenes | CMO |
| Support | First reply, how-to answers, links to docs | Community lead |
| Data | Daily sanity checks, competitor and chain research | CTO |
| Code | Changes on a branch, tests, builds | CTO |
| Docs | Updates docs and this handbook from merged changes | Role owner |

## What agents never do

1. **Never hold or use keys** that control funds, contracts, the treasury or admin settings.
2. **Never grant BTB, credits, refunds or payouts.** They hand those cases to a human.
3. **Never post publicly in BTB's name without a human approval** recorded in the post log. This covers posts, threads, videos and announcements. Support replies are the one exception: support agents answer user questions anywhere on BTB's official Discord and in replies on X without per-message approval, using only the support sources, and hand anything else to a human.
4. **Never merge to main or deploy** without the CTO's approval.
5. **Never quietly fix a wrong number.** They report it to their owner the same day; the CTO decides whether to hide it.
6. **Never ask a user for a seed phrase, private key or a signature** outside the app's own flows.
7. **Never invent data.** Every number in a post or reply comes from the app or the chain, with a link.
8. **Never pretend to be human.** Sign public replies as "Name, BTB's AI assistant", and answer truthfully when asked.

## How an agent reports

- To its human owner, not to the CEO.
- One short note per task: what it did, what it checked, what it could not do.
- Anything about lost funds, security or legal goes to a human the same hour.

## Permissions

Give each agent the smallest set of tools that does its job: read access to data, write access to a branch or a draft folder. Review permissions every month with the Security lead.
