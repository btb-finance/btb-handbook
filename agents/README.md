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
3. **Never post publicly in BTB's name without a human approval** recorded in the post log. This covers posts, threads, videos and announcements. Support replies are the one exception: support agents answer user questions anywhere on BTB's official Discord and in replies on X without per-message approval, using only the [support](../playbooks/support.md) sources, and hand anything else to a human.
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
