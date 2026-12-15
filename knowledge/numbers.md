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
| DEX cut | Differs from the table in [chains and DEXes](chains-and-dexes.md) without a known change |
| Smart LPs | Any listed LP under 2.5 days, under 70% in range, under $500, or behind holding |
| Prices and TVL | More than 2% away from DefiLlama for majors (ETH, BTC, stables), or TVL more than 50% away |
| Scans | A pool's "±5% earned" or smart LP count differs from Discover or Smart LPs |

When a number looks wrong: report it to the CTO with a link and a screenshot of the app (see escalation). The CTO decides whether to hide it. Never change it by hand.

[Back to the handbook](../README.md)
