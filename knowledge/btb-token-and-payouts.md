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
- Paying for app services (see [pricing](pricing.md)).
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

[Back to the handbook](../README.md)
