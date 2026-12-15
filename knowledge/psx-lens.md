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

Same server and database as BTB (see [how BTB runs](systems.md)). PSX pages and data answers are cached on the server so bot floods do not slow it down.

[Back to the handbook](../README.md)
