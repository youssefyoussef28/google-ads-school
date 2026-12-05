---
title: Promotion Mode now covers Shopping campaigns: how to run a 3-14 day sale with a temporary Target ROAS drop
date: 2026-12-05
track: Bidding & Budgets
level: Intermediate
summary: Google's help page now lists standard Shopping campaigns as eligible for Promotion Mode (open beta), which temporarily lowers Target ROAS and can add budget for a short sale. Learn how it works, the rules that block it, and how to judge a promotion without fooling yourself.
tags: Promotion Mode, Shopping ads, Target ROAS, Smart Bidding Exploration, sales, budget
---

## In 30 seconds

- **Promotion Mode** lets you schedule a **3 to 14 day sale** in which Google **temporarily lowers your Target ROAS**, optionally adds **extra daily budget**, then **reverts automatically**.
- It now lists **standard Shopping** alongside Search and Performance Max, but it needs **campaign-level Target ROAS**, no shared budgets, no past experiments, and a stable baseline first.
- A lower target means a **lower reported ROAS by design**. Judge the promotion on **profit and incremental revenue**, not on whether ROAS matched your normal number.

## What changed

- Google's help page, [About Promotion Mode](https://support.google.com/google-ads/answer/18111661?hl=en), describes an open-beta setting for short promotional events of 3 to 14 days. It now lists "standard Search, Shopping, and Performance Max campaigns" as supported.
- [Search Engine Journal reported the Shopping addition on November 27, 2026](https://www.searchenginejournal.com/google-adds-shopping-campaigns-to-promotion-mode-eligibility/599279/). It noted that the English help page does not say when Shopping support was added.
- The feature's earlier [Google announcement](https://business.google.com/us/accelerate/announcements/bidding-and-budgeting-updates-to-scale-your-growth/) described the beta as available for Search and Performance Max only. Other-language help pages were reported to still list only those two. Rollout is incremental, so **check your own account**; this is reported by SEJ and the help page, not yet confirmed as live everywhere.

The key rules from the help page:

- Target ROAS must be set at the **campaign level**. Portfolio strategies and shared budgets are not supported.
- Campaigns that have **previously run experiments** are not eligible.
- Existing campaigns should have run on a daily budget for **at least one full conversion cycle**. New campaigns should be set up **48 hours** before the sale.
- The tolerance (how far the target drops) can be **5% to 90%**. Google's example: a 500% target with 20% tolerance becomes 400%.
- Extra daily budget works with average daily budgets. Campaign total budgets need a manual increase.
- Promotion Mode **always turns on Smart Bidding Exploration** during the sale. If Exploration is already on, the tolerances add (20% + 20% = 40%).

## Why it matters

Short sales are where Smart Bidding is most awkward. Your conversion rate jumps, your margin may shrink, and a ROAS target tuned for a normal week can leave you capped on exactly the days with the most demand. Before this, you'd edit the target and budget by hand and then remember to put them back. Forgetting to revert is a classic expensive mistake.

Promotion Mode packages that routine with a built-in end date. For retailers on standard Shopping, that matters this month. Related reading: [seasonality adjustments before Black Friday](lesson.html?l=2026-11-20-seasonality-adjustments-black-friday) cover a different lever, and [the 7-day Learning status](lesson.html?l=2026-11-21-smart-bidding-learning-status-seven-days) explains why you shouldn't judge bidding on day one.

## The lesson: lowering the target is buying volume at a worse price

Target ROAS is a price you set for conversions. Lower it and the system bids on auctions it previously skipped, which have lower expected return. You trade efficiency for volume. The only question is whether the extra volume is worth the extra cost.

| Lever | What it does | Risk |
|---|---|---|
| Lower Target ROAS (tolerance) | Bids on more auctions with lower expected return | Blended ROAS falls below break-even if set too low |
| Extra daily budget | Lets spend rise to meet the new volume | Wasted if the target isn't loosened, since budget wasn't the limit |
| Exploration (automatic) | Reaches a wider range of queries | Less predictable queries and results |
| Seasonality adjustment | Predicts a higher conversion rate | A forecast the system trusts fully |

The two ROAS levers pull in different directions. A seasonality adjustment says "conversion rate will rise, bid up for it". Promotion Mode says "accept a lower return to get more volume". They answer different questions, so don't stack them on the same sale without a reason. Google also states that Promotion Mode isn't a good fit if you need strict ROAS targets.

> [!WARNING]
> Google says not to change baseline targets or budgets outside Promotion Mode during an active promotion, not to use CPC bid limits (they restrict opportunistic bidding), and that switching bid strategy type turns Promotion Mode off.

## Worked example: a 7-day December sale on standard Shopping

*Illustrative numbers.* A store has a standard Shopping campaign on Target ROAS 500%, spending $400 a day for about $2,000 revenue a day. Gross margin is 40% before ad cost, so **break-even ROAS is 250%** (1 / 0.40 = 2.5).

1. **Pick the tolerance from margin, not hope.** A 20% tolerance gives a 400% target. A 40% tolerance gives 300%. Both sit above 250%, but 300% leaves little room for returns and shipping, so choose 20%.
2. **Size the extra budget.** Say the budget report shows the campaign was limited on peak days. Add $150 a day, so $550 total.
3. **Project the best case.** If the extra $150 returns 400%, that adds $600 revenue, for $2,600 a day at $550 spend. Blended ROAS is 473%.
4. **Project the bad case.** If the extra $150 returns only 250% (break-even), it adds $375 revenue and zero profit. Blended ROAS is 432%.
5. **Judge on profit.** Profit before ad cost on $2,600 is $1,040, minus $550 spend, so $490. Normal day: $800 minus $400 is $400. The bad case adds $150 of margin for $150 spend, so profit stays at $400. The sale is worth running only if the extra returns beat 250%.

The lesson: reported ROAS will drop from 500% toward 430-470%, and that is fine. What matters is whether the **incremental** spend beat break-even. Be aware the bid strategy report shows the lowered target, so compare against it, not your normal 500%.

## What others are doing

- **Andrew Lolk (SavvyRevenue)** published a video, "In-Depth Look at Promotion Mode in Google Ads", that evaluates whether to use the feature for a sale. It is a practitioner's opinion, not a controlled test; use it as a checklist of what to watch.
- **Optmyzr's seasonality adjustment analysis** ([Search Engine Land](https://searchengineland.com/we-analyzed-5000-google-ads-accounts-seasonality-adjustments-backfire-on-black-friday-495270)) compared accounts that used adjustments around Black Friday with those that did not. I could not open the full article, so the conclusion here comes from a search summary: accounts without adjustments performed better on efficiency, and the authors caveat that this compares groups of advertisers, not a controlled experiment. That's a vendor study about a different feature, so treat it as context for "predicting a sale can backfire", not as evidence about Promotion Mode.
- I found **no published, numbered Promotion Mode test** on Shopping campaigns as of today. Anyone claiming a proven uplift is showing a single account.

## Where the experts disagree

- **Google's position:** Promotion Mode helps capture extra traffic and conversions in short promotions, and the help page says to use the missed-opportunity report from past promotions to size extra budget.
- **The skeptical view:** Lowering a target hands more control to an automated system during your most expensive weeks, and Exploration is switched on whether you want it or not. Practitioners accustomed to manual target edits may feel they get the same result with more control.
- **The pragmatic view:** the real benefit is **discipline**. A fixed end date and auto-revert remove the most common sale mistake, leaving the sale settings on in January.
- **Evidence gap:** it is a beta with no independent Shopping test data yet. Whether it beats a hand-edited target is unproven.

**Our take:** Use it for a scheduled 3-14 day sale on a stable Shopping campaign where you know your break-even ROAS, and keep the tolerance well above it. Skip it if the campaign has run experiments, uses a portfolio strategy, or you can't tolerate any ROAS dip. And wait for a conversion cycle or two afterwards before you judge.

## Watch

```youtube
9YJYCmTfels | In-Depth Look at Promotion Mode in Google Ads | Andrew Lolk Talks PPC
```

- Andrew Lolk's walkthrough gives a practitioner's view on whether Promotion Mode is worth using for a sale. Watch it to compare his judgment against Google's help page. (I verified the video exists; I did not verify his specific claims.)

## Do this today

1. Open the campaign settings of a Shopping campaign on Target ROAS and see whether **Promotion Mode** appears. If not, it hasn't reached your account.
2. Check eligibility: campaign-level Target ROAS, no portfolio strategy, no shared budget, no past experiments.
3. Calculate **break-even ROAS** (1 / margin) for the products on sale.
4. Pick a tolerance that keeps the new target safely above break-even.
5. Open the budget report's missed-opportunity view to size any extra daily budget.
6. Remove CPC bid limits if any, and agree that nobody edits the baseline during the promotion.
7. Write down the metric you'll judge by (profit, new-customer revenue) before launch.

## Quiz

```quiz
[
  {"q": "Your Target ROAS is 600% and you set a 25% tolerance in Promotion Mode with Smart Bidding Exploration already on at 10%. What's the likely combined relaxation, per Google's help page?", "options": ["25%", "10%", "35%", "250%"], "answer": 2, "why": "Google says Promotion Mode's tolerance and an existing Exploration tolerance add together (its example is 20% + 20% = 40%), so 25% + 10% = 35%."},
  {"q": "A shop has 30% margin, so break-even ROAS is about 333%. Its normal target is 450%. Which tolerance is the safest to start with?", "options": ["50%, to maximise volume", "10%, giving about 405%", "80%, giving 90%", "No tolerance, only extra budget"], "answer": 1, "why": "A 10% tolerance gives 405%, comfortably above break-even. 50% gives 225% and 80% gives 90%, both below break-even. Extra budget alone doesn't help if the target is what limits spend."},
  {"q": "During the sale, blended ROAS falls from 450% to 400%. What's the best way to judge whether the promotion worked?", "options": ["It failed, because ROAS fell", "Check whether the incremental spend returned more than break-even, and compare to the lowered target", "Wait until the following year", "Change the baseline target mid-sale"], "answer": 1, "why": "A lower ROAS is expected when the target is lowered. Judge the incremental return against break-even and against the new target shown in the bid strategy report. Editing the baseline during a promotion is something Google says to avoid."}
]
```

---

**Sources:** [About Promotion Mode (Google Ads Help)](https://support.google.com/google-ads/answer/18111661?hl=en) · [Search Engine Journal: Promotion Mode adds Shopping campaigns](https://www.searchenginejournal.com/google-adds-shopping-campaigns-to-promotion-mode-eligibility/599279/) · [Google announcement: bidding and budgeting updates](https://business.google.com/us/accelerate/announcements/bidding-and-budgeting-updates-to-scale-your-growth/) · [Search Engine Land: seasonality adjustments and Black Friday (Optmyzr)](https://searchengineland.com/we-analyzed-5000-google-ads-accounts-seasonality-adjustments-backfire-on-black-friday-495270) · [Andrew Lolk Talks PPC on YouTube](https://www.youtube.com/watch?v=9YJYCmTfels)
