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

- [ ] Every number matches the app today, and the post links to the page that shows it.
- [ ] Estimates say "estimate"; measured numbers say over how many days.
- [ ] No promise of returns. Results come with a risk line where a reader could act on them.
- [ ] Says BTB in public copy.
- [ ] No wallet address of a private person shown without a reason; shorten it when shown.
- [ ] Spelling, ticker names and chain names are right.
- [ ] Videos: no blank or flickering frames, the voice says every word right, the length fits the platform, captions on.

## 3. Approve and post

- The CMO approves. Nothing goes out in BTB's name without it.
- Post at the times our audience is awake (start with mornings and evenings UTC, then follow the data).
- Every link carries a tag that says which post it came from (format in metrics), so visits and new wallets can be counted.
- Wording, required risk lines and good and bad examples: [brand voice](../knowledge/brand-voice.md).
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
- Weekly rewards recap: how much went to people who used the app (wording in [brand voice](../knowledge/brand-voice.md); Legal checks the first one).

[Back to the handbook](../README.md)
