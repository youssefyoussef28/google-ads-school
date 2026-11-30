---
title: "Limit audience reach": the new control that replaces the optimized targeting switch, and when tightening it backfires
date: 2026-11-30
track: Audiences & AI
level: Intermediate
summary: Google Ads is reportedly showing a "Limit audience reach" setting with three levels instead of a simple optimized targeting on/off switch. Learn what each level does, why tighter control costs reach, how to test it against a clean control, and what Google has and hasn't confirmed.
tags: optimized targeting, audience segments, Demand Gen, limit audience reach, audiences
---

## In 30 seconds

- Google Ads accounts are **reportedly** showing a **"Limit audience reach"** setting with three levels: **do not limit reach** (recommended), **age and gender only**, and **all segments**. It reportedly replaces the old optimized targeting on/off switch.
- **Tighter is not automatically better.** Google warns that restricting reach can **hurt performance** and can leave a campaign with **too few people to show ads to**. The strictest level is meant mainly for **retargeting** with your own data.
- Before you restrict anything, **run it as a split test** with a clean control and judge it on **cost per conversion and conversion volume**, not on how "on target" the audience feels.

## What changed

- Search Engine Land [reported the new audience reach controls](https://searchengineland.com/google-ads-introduces-clearer-audience-reach-controls-with-warnings-for-restricted-targeting-501428) and [Search Engine Watch covered the "Limit audience reach" setting](https://searchenginewatch.com/google-ads-introduces-new-limit-audience-reach-setting/). I could not open either page in full (both returned errors to our fetch tool), so the option details below come from search summaries of those reports. Treat the exact labels as **reported, not yet confirmed by Google**.
- Per those summaries, the setting has three levels: **Do not limit reach** (Google's recommended default, lets ads show beyond your chosen segments), **Age and gender only**, and **All segments** (the strictest; Google notes it is intended for retargeting where your own data is the only segment).
- Google's published [optimized targeting help page](https://support.google.com/google-ads/answer/12463119) does **not** use the phrase "limit audience reach". It does say that for Demand Gen, optimized targeting can extend beyond age, gender, household income and parental status signals, that you can restrict it to **age and gender only**, and that doing so "may limit your campaign's performance."
- The same help page lists optimized targeting as compatible with **Display, Video (Sales, Leads and Website traffic goals) and Demand Gen**, on by default, and says it won't show ads to users you excluded with customer data segments.
- Rollout is staged. Coverage describes it appearing in some accounts over the last couple of weeks, and sources differ on whether it is a test. **Check your own ad group settings.**

## Why it matters

Until now many advertisers treated audience targeting as a fence: pick segments, ads stay inside. Optimized targeting turned the fence into a **suggestion**. It treats your segments as a starting signal, then looks for people likely to convert beyond them. That is great when your goal is volume and your conversion tracking is healthy. It is frustrating when you have a hard business constraint, such as an existing-customer offer, or a tiny remarketing pool where "beyond my list" means paying to reach strangers.

A three-level control makes that choice explicit. The risk is that "limit" sounds like "safer", when it is really a trade: **more control, less reach, usually higher cost per result**.

## The lesson: signal versus constraint

Every audience setting sits somewhere on a line between two roles.

| Role | What it does | Typical use | Main risk |
|---|---|---|---|
| **Signal** | Tells the system where to start looking; it may go beyond | Prospecting with a volume goal | Spend drifts to people you didn't intend |
| **Constraint** | Hard limit on who can see the ad | Retargeting, existing-customer offers, regulated offers | Small pool, rising CPMs, delivery stalls |

The reported levels map neatly onto this line:

- **Do not limit reach** = segments are a **signal**.
- **Age and gender only** = a middle path: the system may widen, but only within demographics you set (matching what Google's Demand Gen help describes).
- **All segments** = segments are a **constraint**.

Two ideas make the decision easier. First, the **audience size** decides whether a constraint is viable: a list of 800 people cannot absorb a real budget. Second, **conversion tracking quality** decides whether a signal is safe: if your conversion data is thin or wrong, the system will expand toward the wrong people. Our lessons on [conversion values](lesson.html?l=2026-11-26-dynamic-conversion-values-steer-smart-bidding) and [new customer multipliers](lesson.html?l=2026-11-18-new-customer-value-multipliers) both show how much the system leans on the data you give it.

## Worked example: a retargeting Demand Gen campaign

*Illustrative numbers.* A store runs a Demand Gen campaign aimed at **12,000 past site visitors**, with a budget of **$200 a day**.

1. **Constraint version (All segments):** the campaign can only reach those 12,000 people. Suppose it delivers 10,000 impressions a day, 1% click, 1.5% of clicks convert. That's 100 clicks and 1.5 conversions a day. At $200, cost per conversion is **about $133**. Frequency climbs because the same people see the ad again and again.
2. **Signal version (Do not limit reach):** the system expands to similar people. Suppose it delivers 25,000 impressions a day, 0.7% click, 1.2% convert. That's 175 clicks and about 2.1 conversions a day, so cost per conversion is about **$95**. But some of those conversions are new customers who would have bought anyway, and some are low quality.
3. **Decide with a rule, not a feeling.** The signal version is cheaper per conversion here, so you would keep it **if** quality holds. If this campaign exists specifically to move people who already know you (for example a cart-abandon offer), the constraint version may still be right even at a higher cost, because the offer shouldn't reach strangers.

The point: the "better" setting depends on **the job of the campaign**, and you only learn the numbers by testing.

> [!TIP]
> Judge any reach change over **two conversion cycles or two weeks, whichever is longer**, the same rule from [our Smart Bidding learning lesson](lesson.html?l=2026-11-21-smart-bidding-learning-status-seven-days). A three-day dip after tightening reach tells you very little.

## What others are doing

- **Jyll Saskin Gales (former Googler, Google Ads coach)** publishes a [video on optimized targeting in Demand Gen](https://www.youtube.com/watch?v=MQq2AJGJqtU). According to the search summary of that video, her stance is to start Demand Gen campaigns with optimized targeting **on**, while admitting it sometimes underperforms. That is one practitioner's opinion, not a controlled test.
- A [Let's Scale This guide](https://letsscalethis.com/blog/google-ads-limit-audience-reach-optimized-targeting) discusses which option to pick now that optimized targeting has changed. We could not open it, so we can't summarize its advice. Read it yourself and check its claims against your own data.
- Sources also **disagree on basics**: one search summary notes that guides differ on whether optimized targeting is always on or can be disabled per ad group. Google's own help page says it can be turned off in ad group settings for the campaign types it lists.

## Where the experts disagree

**Google's position:** the default, "do not limit reach", is the recommended option, and Google's help pages repeatedly warn that restricting reach may reduce performance.

**The control camp:** advertisers with brand, compliance or offer constraints want hard limits and don't accept "the system knows better". They have a point when the offer is genuinely audience-specific.

**The skeptic camp:** practitioners worry that expansion spends money on people who never would have been in the audience, and that platform-reported conversions flatter expansion. They have a point too, but **I could not find a published controlled test** comparing the three levels. The evidence on both sides is mostly anecdotes and vendor guidance.

**Our take:** For prospecting campaigns with solid conversion tracking, start unrestricted and measure. Restrict only when the campaign's job requires it (retargeting, an existing-customer offer, a regulated audience), and when you do, make sure the audience is big enough to spend your budget. If tightening drops conversions by more than your cost savings justify, switch back.

## Watch

```youtube
MQq2AJGJqtU | Optimized Targeting in Google Ads Demand Gen campaigns | Jyll Saskin Gales | Google Ads Coach
EOHxyr16IJs | Google Ads Tutorials: Create and capture demand with Demand Gen campaigns | Google Ads
IzonD6PH8Tg | Your Quick Guide to Optimized Targeting | Google Ads Tips | Search Engine Land
```

- Jyll's video gives a practitioner's view on whether to keep optimized targeting on in Demand Gen.
- Google's official tutorial shows how Demand Gen campaigns are set up, which is where these audience settings live.
- Search Engine Land's short guide is a quick refresher on what optimized targeting is.

## Do this today

1. Open your Demand Gen, Display and Video ad groups and look for the **audience reach** setting. Note which level each uses. If you can't find it, your account may not have the rollout yet.
2. List each campaign's **job**: prospecting, retargeting, or existing-customer offer.
3. For each, write down the **audience size** and the daily budget. Any pool that can't absorb its budget is a delivery risk.
4. Pick **one** prospecting campaign and set up a **split test** (a campaign experiment) between "do not limit reach" and a stricter level. Change nothing else.
5. Decide your success metric in advance: **cost per conversion** and **conversion volume**, plus a quality check in your CRM or sales data.
6. Set a calendar reminder to review after **two conversion cycles or two weeks**, whichever is longer.

## Quiz

```quiz
[
  {"q": "You run a Demand Gen retargeting campaign aimed at a 600-person customer list with a $300 daily budget. Which reach level is most likely to cause a delivery problem?", "options": ["Do not limit reach", "Age and gender only", "All segments (strictest limit)", "None of them affects delivery"], "answer": 2, "why": "A strict limit to a tiny pool cannot absorb a $300 budget, so frequency soars and delivery stalls. Google itself warns that restricting reach can leave too few people to show ads to."},
  {"q": "Tightening reach cut your cost per conversion from $90 to $70 over four days, but conversions fell from 30 to 12 a week. What is the best next step?", "options": ["Keep it: lower CPA always wins", "Revert immediately: the period is too short to say anything", "Judge over two conversion cycles or two weeks, then compare CPA and volume against the control", "Raise the budget until volume recovers"], "answer": 2, "why": "Four days is too short, and a lower CPA with sharply lower volume may not meet your goal. Compare both metrics against a clean control over a fair window."},
  {"q": "Which claim in this lesson is confirmed by Google's own help page rather than only by news summaries?", "options": ["The setting is called Limit audience reach with exactly three levels", "For Demand Gen, optimized targeting can be restricted to age and gender only, and Google warns this may limit performance", "All segments is intended only for retargeting", "The setting has fully rolled out to every account"], "answer": 1, "why": "The help page covers the Demand Gen age-and-gender restriction and its warning. The three-level labels and the retargeting note come from news reports and are not yet confirmed by Google's documentation."}
]
```

---

**Sources:** [Search Engine Land: audience reach controls](https://searchengineland.com/google-ads-introduces-clearer-audience-reach-controls-with-warnings-for-restricted-targeting-501428) · [Search Engine Watch: Limit audience reach](https://searchenginewatch.com/google-ads-introduces-new-limit-audience-reach-setting/) · [Google Ads Help: About optimized targeting](https://support.google.com/google-ads/answer/12463119) · [Google Ads Help: About demographic targeting](https://support.google.com/google-ads/answer/2580383) · [Let's Scale This](https://letsscalethis.com/blog/google-ads-limit-audience-reach-optimized-targeting) · [Jyll Saskin Gales video](https://www.youtube.com/watch?v=MQq2AJGJqtU)
