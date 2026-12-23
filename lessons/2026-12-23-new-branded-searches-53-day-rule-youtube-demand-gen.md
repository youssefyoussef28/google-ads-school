---
title: "New branded searches" and the 53-day rule: how to read YouTube and Demand Gen brand impact without over-crediting your ads
date: 2026-12-23
track: Measurement & Tracking
level: Intermediate
summary: Google's help page now describes a "New branded searches" column that counts a brand search as new if the person hasn't searched for you in 53 days. Learn what it counts, why "new" doesn't mean a new customer, and how to use it next to Search Lift, not instead of it.
tags: branded searches, new branded searches, attributed branded searches, YouTube ads, Demand Gen, view-through, incrementality, Search Lift
---

## In 30 seconds

- Google's help page says **New branded searches** counts a search as new only if the user **hasn't searched for your business in the last 53 days**. It is **allowlisted**, **reporting-only** and limited to **YouTube and Demand Gen** campaigns.
- "New" means **no recent search, not a new customer**. A loyal customer who returns after a long gap would count as new, and credit goes by **last-click, view-through** logic with no ad click needed.
- Use it as a **leading indicator**, then confirm with an **incrementality test** such as Search Lift before you move budget on the strength of it.

## What changed

- Google's help page, [Measuring branded searches (beta)](https://support.google.com/google-ads/answer/16212033), now lists two measures. **All branded searches** counts every brand search your ads are credited with. **New branded searches** counts only those where the user hasn't searched for your business in the last 53 days.
- New branded searches is **"available only to allowlisted users"** per the same page, and the page doesn't say how to get on the list. You need **brand mapping** configured with your Google sales representative, and data can take up to **7 days** to appear.
- You add it in the campaign table via **Columns > Modify columns > Conversions > New branded searches**.
- The help page is undated. [Relevant Audience](https://www.relevantaudience.com/google-ads-en/google-ads-new-branded-searches-column-53-days/) reports the section was missing on November 22 and present on December 15, and that [PPC Land](https://ppc.land) covered it on December 22. I could not find a Google announcement or a second independent report, so treat the rollout details as **reported, not confirmed by Google**.
- Background that still applies: the metric launched as Attributed Branded Searches. The default lookback is now **7 days** (editable from 1 to 30), and Google's documentation lists **YouTube and Demand Gen**, no longer Performance Max, per [Search Engine Land](https://searchengineland.com/google-updates-branded-searches-conversion-measurement-485353) (I couldn't open the article itself, only a search summary of it).

## Why it matters

Brand-building video is hard to defend in a CPA-driven account. Branded searches give a **fast, always-on proxy**: did people who saw the ad go and look for us? The new column tries to separate **fresh interest** from people who were already searching for you every week.

That matters because the two groups mean different things. A returning searcher may be a habitual customer who would have searched anyway. A search after 53 quiet days is a better sign that the ad **reawakened** someone. But it is still a signal about searches, not people or sales.

## The lesson: a branded search is a proxy, not proof

Any metric based on "did X happen after the ad" needs three checks: **who is counted, what window, and what would have happened anyway.**

| Question | What Google's page says | What it does *not* tell you |
|---|---|---|
| Who counts as "new"? | No search for your business in 53 days | Whether they are a new customer, or why 53 |
| How is credit given? | Last ad viewed, view-through, one campaign per search | Contribution of other campaigns |
| Window? | 7 days default, 1 to 30 editable | Whether your sales cycle matches |
| Causal? | Always-on reporting only | Incrementality; there is no control group |

Google positions the metric as complementary to experiments: Search Lift (the help page's own comparison) is the tool built to estimate **extra** searches. See [how to read a lift result](lesson.html?l=2026-12-15-reading-lift-results-api-v26-3-lift-outcome) for turning ranges into decisions.

> [!WARNING]
> Branded searches are a **primary conversion action**, but Google says the Consideration goal **can't be added to a campaign for optimization**. Don't expect bidding to learn from it, and don't mix it into your CPA targets.

## Worked example: a Demand Gen test for a skincare brand

*Illustrative numbers.* A brand spends $10,000 on Demand Gen over 4 weeks and the account shows:

- **All branded searches:** 1,200
- **New branded searches:** 300

Step by step:

1. **Share new:** 300 / 1,200 = **25%**. Three quarters of the credited searches came from people who searched for you in the prior 53 days. That is normal for a brand with existing demand.
2. **Cost per new branded search:** $10,000 / 300 = **$33**. Cost per all branded searches: $10,000 / 1,200 = **$8.33**.
3. **Don't convert it to revenue.** Google's June 2026 figure of an average $31 sales increase per additional branded search (reported by [PPC Land](https://ppc.land/google-links-branded-searches-to-31-sales-gain-per-query/); it states no sample size or method) is directional only. Applying it to your 300 would be a guess.
4. **Pressure-test:** suppose half of the 300 are past customers returning after a 60-day gap. Real fresh interest is closer to **150**, making the true cost **$67**.
5. **Decide the next step:** if $67 per genuinely fresh searcher still looks reasonable against your customer value, **run a Search Lift study** to confirm, rather than scaling on this column.

## What others are doing

- **Reporting leads.** [IgniteVisibility's Demand Gen update video](https://www.youtube.com/watch?v=hec5GNbBHW8) covers attributed brand searches alongside other Demand Gen changes, useful for seeing how agencies frame the metric to clients.
- **Proving Demand Gen impact.** [David Tamachi](https://www.youtube.com/watch?v=gldeaOC4iwU) walks through using the metric to show Demand Gen's value in Google Ads. This is a practitioner's walkthrough, not a controlled study, so watch for any claim of causality.
- **Skeptics.** [Guaranteed PPC](https://www.youtube.com/watch?v=VrL8RlroJw0) argues from the title that YouTube Brand Lift studies are less useful than the money they cost. I haven't verified each claim in it, so treat it as one dissenting opinion.

I found no public case study with numbers for the *new* branded searches column specifically, which is expected since it is allowlisted.

## Where the experts disagree

- **Google's view:** branded searches show consideration and are "always on" so you don't have to run an experiment. The June blog post links them to sales (an average $31 per additional search).
- **Skeptics:** view-through credit with no click and no control group can **over-credit** ads, especially when the brand already has demand. The 53-day cut is a heuristic; Google's page doesn't explain it.
- **Evidence is thin:** no sample size or method has been published for the $31 figure, and the new column has no public benchmarks (those must be requested from your Google rep, per PPC Land).

**Our take:** Use All branded searches to see whether video moves interest, and New branded searches to check whether that interest is fresh. Don't set budgets from either until a Search Lift or geo test agrees. It would be wrong to rely on it if your brand has very high organic search volume, where baseline noise swamps the lift.

## Watch

```youtube
hec5GNbBHW8 | Google Demand Gen Update: Attributed Brand Searches, Shoppable CTV & Travel Feeds | IgniteVisibility
gldeaOC4iwU | Attributed Branded Searches: Proving Demand Gen Impact in Google Ads | David Tamachi
VrL8RlroJw0 | 💸📉 YouTube Brand Lift Study - Why It's Crap & What Actually Makes More Money? | Guaranteed PPC
```

- IgniteVisibility: places the metric within wider Demand Gen changes.
- David Tamachi: shows how a practitioner presents the metric for Demand Gen.
- Guaranteed PPC: a deliberately contrarian view of brand measurement, good for balance.

## Do this today

1. Open **Goals > Summary** and find **Branded searches** under Consideration. Note the figure and date range.
2. In your YouTube or Demand Gen campaign table, add **All conv.**, segment by **conversion action**, and read the **Results** column (not Conversions).
3. Check your **lookback window** and make sure it fits your sales cycle.
4. Ask your Google rep whether you are **allowlisted** for New branded searches, and whether brand mapping is set.
5. Compare the metric with your own **branded search volume** in Search or Search Console for the same weeks.
6. Write down what result would make you scale or cut, then plan a **Search Lift or geo test**.
7. Review your [Demand Gen channel report](lesson.html?l=2026-12-11-demand-gen-channel-performance-report) so you know which placements drive the searches.

## Quiz

```quiz
[
  {"q": "Under Google's help page, when does a branded search count as \"new\"?", "options": ["When the person has never bought from you", "When the user hasn't searched for your business in the last 53 days", "When the search happens within 7 days of an ad click", "When it comes from a new device"], "answer": 1, "why": "New means no brand search in the last 53 days. It says nothing about purchase history, so past customers can count as new."},
  {"q": "A report shows 400 new branded searches out of 1,600 total on $8,000 spend. What is the cost per new branded search, and what should you conclude?", "options": ["$5, so scale spend immediately", "$20, but it is a proxy that should be confirmed with an incrementality test", "$20, and it proves the ads caused sales", "$2, because totals are what matter"], "answer": 1, "why": "$8,000 / 400 = $20. The column is reporting-only with no control group, so it cannot prove causation."},
  {"q": "Why shouldn't you add the new branded searches goal to a campaign's bidding?", "options": ["It cannot be added: Google says the Consideration goal can't be used for campaign optimization", "It always lowers CPA", "It only works on Search campaigns", "It needs a 30-day window"], "answer": 0, "why": "The help page says it is reporting-only and cannot be used for bidding optimization."}
]
```

---

**Sources:** [Google Ads Help: Measuring branded searches (beta)](https://support.google.com/google-ads/answer/16212033) · [Relevant Audience: new branded searches column](https://www.relevantaudience.com/google-ads-en/google-ads-new-branded-searches-column-53-days/) · [PPC Land: $31 sales gain per branded search](https://ppc.land/google-links-branded-searches-to-31-sales-gain-per-query/) · [Search Engine Land: branded searches measurement update](https://searchengineland.com/google-updates-branded-searches-conversion-measurement-485353) · Videos: [IgniteVisibility](https://www.youtube.com/watch?v=hec5GNbBHW8), [David Tamachi](https://www.youtube.com/watch?v=gldeaOC4iwU), [Guaranteed PPC](https://www.youtube.com/watch?v=VrL8RlroJw0)
