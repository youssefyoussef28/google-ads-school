---
title: Test your Performance Max creative without guessing: how "Save and test asset group changes" works, and what it locks
date: 2026-12-03
track: Creative & Ad Copy
level: Intermediate
summary: Google's help page for Performance Max asset A/B testing (Beta) now documents a route that starts a test straight from the asset group editor. Learn how control, treatment and common assets work, what freezes while a test runs, and how to size and read a creative test fairly.
tags: Performance Max, A/B testing, experiments, asset groups, creative testing, beta
---

## In 30 seconds

- Performance Max now has a **"Save and test asset group changes"** panel on the Edit assets page. Instead of overwriting your creative, you can **save your edits as an A/B test** with a **control** (current assets) and a **treatment** (new ones). It is a **Beta**, and rollout is reported as account by account.
- Assets you don't assign to either side are **common assets** that serve to everyone, so the test measures **only what you changed**. While it runs, **that asset group is locked** and view-only, and Google recommends about **4 to 6 weeks**.
- A test only helps if you change **one idea at a time** and wait for enough conversions. **Don't start one on an asset group you need to edit during a sale.**

## Why this matters now

Until recently, "testing" PMax creative usually meant swapping assets and comparing this week to last week, or duplicating an asset group and hoping the traffic split stayed fair. Both are confounded by seasonality, budget shifts and Google's own learning.

Google's help page, ["About Performance Max optimization experiments: A/B testing assets (Beta)"](https://support.google.com/google-ads/answer/16807329), now describes a second way in: edit the assets, then turn on a toggle to save the changes as an experiment. [PPC News Feed reported it on November 3, 2026](https://ppcnewsfeed.com/ppc-news/2026-11/pmax-lets-you-save-asset-group-edits-as/), crediting a practitioner who spotted the panel. [Relevant Audience's write-up](https://www.relevantaudience.com/google-ads-en/google-ads-pmax-save-and-test-asset-group-changes/) says Search Engine Roundtable first noticed the toggle on October 21, 2026 and that the rollout may still be ongoing. The testing feature itself is older; it is the shortcut that is newer.

## What changed

- **A new entry point.** Besides Experiments > Assets, you can open a PMax campaign, go to Asset groups, edit the assets, and turn on the option to save changes as an A/B test. You then review the control arm, treatment arm, name, traffic split, duration and success metrics.
- **Three kinds of asset.** Per the help page: **control** assets are your baseline, **treatment** assets are what you want to compare (existing or newly uploaded), and **common** assets keep serving to 100% of traffic.
- **One campaign, one asset group per experiment.**
- **The tested group is locked.** Google says you can't edit, add or remove its assets while the experiment runs.
- **Auto-apply is on by default.** If the treatment wins, its changes can update the original asset group. Ending a test without applying discards new treatment assets.
- **Blockers.** The campaign can't have a shared budget, a portfolio bid strategy or Smart Bidding Exploration, and another experiment can't overlap. The asset group can hold no more than 15 assets in total.

> [!NOTE]
> Reported by practitioners and documented in Google's Beta help page, but Google hasn't published rollout timing, country availability, or how a "win" is judged. Check whether the panel appears in your account.

## Why it matters

If you run PMax with a few asset groups, creative is one of the few levers you still fully control. A fair test tells you whether your new video or headlines actually earned their place, instead of whether the week happened to be good.

The lock matters just as much. If you start a test on your main asset group in early December, you've frozen your promotion copy for weeks. That is a real cost during a sales period.

## The lesson: a fair creative test

A good test has four parts. This is general experimentation practice, not a Google rule.

| Part | What to do | What goes wrong |
|---|---|---|
| One idea | Change one theme: for example, lifestyle images vs product-only images | Changing headlines, images and video together tells you nothing about *why* |
| Enough volume | Aim for a few hundred conversions per arm | Calling a winner on 30 conversions |
| Enough time | At least one full conversion cycle; Google suggests 4-6 weeks | Stopping at the first good day |
| A decision rule | Write down the metric (cost per conversion or conversion value per cost) and the minimum difference you'd act on **before** starting | Choosing the metric after you see the result |

Remember what is and isn't tested. Common assets serve both arms, so you are measuring the **difference between two sets**, not the value of creative versus none. Smart Bidding also keeps learning during the test, so avoid changing targets or budgets; see [the Smart Bidding learning lesson](lesson.html?l=2026-11-21-smart-bidding-learning-status-seven-days) for how long to wait.

## Worked example: a lead-gen asset group, 50/50 split

*Illustrative numbers.* A PMax asset group gets 40,000 clicks over the test, split evenly.

- **Control:** 20,000 clicks, 400 conversions = **2.0%** conversion rate.
- **Treatment:** 20,000 clicks, 460 conversions = **2.3%**.

The gap is 0.3 percentage points, a 15% relative lift. Is it real? A quick two-proportion check: the standard error is roughly sqrt(0.02 x 0.98 / 20,000 + 0.023 x 0.977 / 20,000) = **0.00145**. The difference divided by that is about **2.07**, around the usual 95% threshold (1.96). So this is a **borderline pass**, and you'd want to confirm it on cost per conversion too.

Now change one number: treatment gets 440 conversions (2.2%). The gap is 0.2 points and the ratio drops to about **1.39**, which is **not significant**. A 10% relative lift looks good in a report and is still within noise at this volume.

Takeaway: with about 400 conversions per arm, you can only reliably see lifts of roughly 15% or more. Smaller improvements need much more traffic or time. Google's own page doesn't state its significance method, so treat your own check as a sanity test and use the in-account result as the official one.

## What others are doing

- **Marketing O'Clock** covered the launch on a podcast episode with SEO and algorithm analyst Glenn Gabe (see the video below). It is commentary, not test data.
- **Smarter Ecommerce (smec)** has an explainer on A/B testing with PMax campaigns, useful for structure rather than results.
- **Relevant Audience** points out the timing risk for regions with big sale dates: a test started in early November could freeze promotion copy through 11.11 and 12.12. That is one agency's observation, not a Google statement.

No public benchmark showing typical lift from asset tests existed in the sources I could verify, so treat any "creative tests lift conversions by X%" claim with caution.

## Where the experts disagree

- **Google's view:** run the experiment, let the system set the end date, apply the winner. Its page recommends 4 to 6 weeks.
- **Practitioner caution:** a long lock is expensive for seasonal accounts, and a single-asset-group test says little about the rest of the campaign.
- **What nobody has published:** how Google decides a winner, what the default split is, and whether PMax will show the treatment evenly across channels. The evidence is thin, and it's a Beta.

**Our take:** Use it on a **stable, mid-sized asset group** with a clear hypothesis, and not on your sale-critical group in December. It would be wrong to rely on it if the asset group gets under about 100 conversions a month, since you'd wait far longer than six weeks for an answer.

## Watch

```youtube
emmqxY2YuZg | Google Introduces New A/B Asset Experiments for PMax & Interview w/ Glenn Gabe | EP. 415 | Marketing O'Clock
yT-eW4kcpe0 | smec explains | A/B Testing with PMax campaigns | Smarter Ecommerce (smec)
1mTKp8qdEpA | A/B testing in Google Ads: How to prove what works | Google Ads
```

- **Marketing O'Clock:** industry discussion of what the asset experiments are for and how they might be read.
- **smec:** a short walkthrough of structuring a PMax test.
- **Google Ads:** the general logic of proving what works, which applies before you touch any panel.

## Do this today

1. Check one PMax campaign: **Asset groups > Edit assets**. Do you see "Save and test asset group changes"?
2. Check blockers: shared budget, portfolio strategy, Smart Bidding Exploration, overlapping experiments.
3. Pick **one** asset group that is stable and not tied to a sale.
4. Write down one hypothesis and one decision metric before you start.
5. Copy any new treatment assets somewhere safe, because ending a test discards them.
6. Decide the auto-apply box on purpose, not by default.
7. Put the end date in your calendar and don't edit the group until then. If you need image changes too, read [the image extraction lesson](lesson.html?l=2026-12-01-pmax-image-extraction-default-december-4) first so extracted images don't muddy your result.

## Quiz

```quiz
[
  {"q": "Which assets does an A/B test in a PMax asset group actually compare?", "options": ["All assets in the account", "Control assets against treatment assets, while common assets serve everyone", "Your PMax campaign against a Search campaign", "Images only"], "answer": 1, "why": "Per Google's help page, common assets keep serving to all traffic, so the test measures only the difference between the control and treatment sets."},
  {"q": "A treatment shows a 10% relative lift after one week with 60 conversions per arm. What should you do?", "options": ["Apply it immediately", "Keep running: the volume and time are too low to rule out noise", "End the test and delete the asset", "Change the budget to help it along"], "answer": 1, "why": "Small volume and a short window can't separate a real lift from normal variation. Wait for enough conversions and a full conversion cycle, and don't change budgets mid-test."},
  {"q": "It's early December and your best-selling asset group holds your sale copy. What is the safest approach?", "options": ["Start a 6-week test on it now", "Test on a stable, less sale-critical asset group instead", "Turn on auto-apply and edit freely", "Remove the shared budget"], "answer": 1, "why": "The tested group is locked and view-only for the whole experiment, so a test there freezes your promotion copy during the period you most need to change it."}
]
```

---

**Sources:** [Google Ads Help: About Performance Max optimization experiments: A/B testing assets (Beta)](https://support.google.com/google-ads/answer/16807329) · [PPC News Feed, Nov 3, 2026](https://ppcnewsfeed.com/ppc-news/2026-11/pmax-lets-you-save-asset-group-edits-as/) · [Relevant Audience, Oct 25, 2026](https://www.relevantaudience.com/google-ads-en/google-ads-pmax-save-and-test-asset-group-changes/) · [Search Engine Roundtable](https://www.seroundtable.com/google-ads-performance-max-a-b-experiments-40895.html) (cited via Relevant Audience; Roundtable reports the toggle October 21, 2026)
