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

[Back to the handbook](../README.md)
