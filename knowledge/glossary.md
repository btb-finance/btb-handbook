# Glossary

| Term | Meaning at BTB |
|------|----------------|
| LP | Liquidity provider: someone who deposits two tokens into a DEX pool and earns a share of trading fees. Also the position itself |
| Pool | A market on a DEX where two tokens trade, for example WETH/USDC |
| Range | The price band a concentrated position earns fees in. Written as moves from today's price, for example −5% to +5% |
| In range | The price is inside the band, so the position earns fees |
| APR | Yearly rate without compounding. At BTB the headline APR is measured (see [numbers](numbers.md)) |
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
| Agent (AI) | An AI worker with a human owner (see [agent rules](../agents/README.md)). Not the same as the BTB agent that rebalances |
| Funds-moving | Anything that can transfer tokens, change balances or credits, change contracts or admin settings, or pay out |

[Back to the handbook](../README.md)
