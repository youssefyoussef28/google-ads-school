---
title: Meridian v2.3.0 lets your marketing mix model admit that things changed: when to use changepoints and multi-model budgets
date: 2026-12-21
track: Measurement & Tracking
level: Advanced
summary: Google's open-source Meridian MMM (v2.3.0, December 15) adds changepoints, which let a channel's return differ before and after a known event, and a budget optimizer that spans several fitted models. Learn what MMM is for, when a changepoint is justified, and the limits Google documents.
tags: Meridian, marketing mix modeling, MMM, changepoints, budget optimization, incrementality, measurement
---

## In 30 seconds

- **Meridian v2.3.0** (released December 15, 2026) adds **changepoints**, so a channel can have a different estimated return before and after a known event, and a **multi-model budget optimizer** that plans one budget across models (for example one per country).
- Google's own advice is to use changepoints **sparingly, only for known, substantial events**. A changepoint you add because the chart looks better is a way to fit noise.
- Today's two headline features **can't be combined**: the multi-model optimizer does not support models that use changepoints.

## What changed

Meridian is Google's open-source, Bayesian marketing mix model (MMM). Google [introduced it as open to everyone in January 2025](https://blog.google/products/ads-commerce/meridian-marketing-mix-model-open-to-everyone/) and says it can take incrementality experiment results as priors. Version 2.3.0 is dated December 15, 2026 in the [changelog](https://github.com/google/meridian/blob/main/CHANGELOG.md#230---2026-12-15), and Google's developer blog [described it on December 18](https://developers.google.com/ads/blog/posts/2026/12/meridian-v23-time-varying-media-effects-and-combining-models).

- **Time-varying media effects (changepoints).** You mark dates when a specific channel's effect likely changed, such as a creative relaunch. Meridian then estimates a separate effect for each interval. Channels without a changepoint keep one stable estimate. A new ROI-over-time plot shows each interval, and optimization uses each channel's latest effect by default.
- **Multi-model budget optimization.** `MultiModelBudgetOptimizer` combines separately fitted models and optimizes one budget across them for a date window, then splits each channel's spend back to each model. Meridian checks that the models share the same weeks, outcome and currency, and warns about possible double-counted spend.
- **Limits.** Per PPC Land's reading of the [changelog](https://ppc.land/googles-ad-budget-model-can-now-tell-last-years-tv-from-this-years/), changepoints apply to paid media and reach-and-frequency channels, not organic media or non-media factors such as price. Changes are steps, not gradual slopes. The older `roi_calibration` setting isn't supported on changepoint channels.
- **Fixes that can change old recommendations.** The same report says the optimizer's rounding was corrected, and Scenario Planner data exported with versions 2.2.1 and 2.2.2 "must be regenerated". Check the changelog if you ran either version.

## Why it matters

MMM is the top-down method: it uses aggregate spend and sales over time, not clicks, so it isn't hurt by cookie or consent gaps. Google's framing is that attribution is for day-to-day tactics, experiments test specific hypotheses, and MMM is for strategic budget planning.

The weakness of a basic MMM is that it assumes a channel's return stays the same for the whole period. If you rebuilt your Search strategy halfway through, one average number blurs two different realities. Changepoints let you say "this channel changed here". That matters most to teams who already run Meridian or an agency's model. If you don't, it's still a good look at how your agency or measurement partner should be reasoning.

## The lesson: a model can only learn what you let it vary

Think of an MMM as a regression with a few big rules: more spend gives diminishing returns (saturation), effects linger after the spend (adstock), and each channel has one return. A changepoint relaxes the last rule for one channel on one date.

| Choice | What it assumes | Risk |
|---|---|---|
| No changepoint | The channel's return was constant across the whole window | Averages over a real change and gives a misleading blended ROI |
| One changepoint at a known event | Return stepped up or down on that date | Needs enough spend and variation on both sides to estimate two effects |
| Many changepoints | Return changes whenever you say so | The model has the freedom to explain noise, so you can "find" any story |

Two ideas protect you. First, **pre-register the date**: choose changepoints from a business log (a bidding change, a creative overhaul, a new landing page) before you look at the result. Second, **compare with an experiment**. MMM gives a correlation-based estimate; a geo test or [Conversion Lift study](lesson.html?l=2026-12-15-reading-lift-results-api-v26-3-lift-outcome) gives a causal one. If both point the same way, you can trust it more. If the changepoint story contradicts a clean lift test, believe the test and question the model. See also [what Conversion Lift needs to run](lesson.html?l=2026-11-25-conversion-lift-requirements-gclid-only-not-enough).

## Worked example: a retailer with one country model each

*Illustrative numbers.* A retailer has Meridian models for the UK and Germany. In week 40 the UK team moved all Search campaigns to a new bidding setup. Total UK Search spend was £200k before and £200k after, but the old model gave one blended ROI of 2.0.

1. **Without a changepoint:** the model reports 2.0 for the whole period. Planning on that, you'd budget £100k more at 2.0, expecting £200k extra revenue.
2. **With a changepoint at week 40:** suppose it estimates 1.6 before and 2.4 after. The optimizer uses the *latest* effect (2.4) by default, so the same £100k is expected to return about £240k.
3. **Check it:** the ROI-over-time plot should show the two intervals clearly apart. If the intervals overlap heavily, the change isn't supported by the data and you should drop the changepoint.
4. **Sanity test:** a geo holdout in the UK on Search should give a figure near 2.4. If it says 1.7, the model is too optimistic and the extra £100k is at risk.
5. **Planning across countries:** the multi-model optimizer can then split one group budget between the UK and Germany. But because it doesn't support changepoint models, you'd have to choose: model the UK change, or use the combined optimizer. Run the multi-model optimizer on models without changepoints, and treat the changepoint model as a separate check.

> [!WARNING]
> The £ figures above are made up to show the logic. Don't use them as benchmarks.

## What others are doing

- **Google's docs** advise caution. The v2.3.0 post tells users to use changepoints "sparingly, only for known, substantial events" and warns against routine changes, arbitrary dates and low-spend channels. That's a vendor documenting its own tool, so the guidance is conservative on purpose.
- **Calibration with experiments.** Google's [Meridian documentation](https://developers.google.com/meridian/docs/post-modeling/scenario-planning-and-future-budget-optimization) describes using experiment results as priors and overriding the planning assumptions (for example the `budget` and `pct_of_spend` arguments) when history isn't a good guide to the future. I did not find a public, numbers-backed practitioner case study of changepoints yet, since the feature is days old.
- **Tutorials, not case studies.** Independent creators have published Python walkthroughs for earlier Meridian versions (see below). Check the code against v2.3.0 before following it.

## Where the experts disagree

- **Google's position:** MMM is the right tool for strategic budget planning, and time-varying effects make it more realistic. Google's own documentation says to use the new feature sparingly.
- **Practitioner skepticism (general, not specific to v2.3.0):** MMM results depend heavily on modelling choices and priors, and two analysts can get different answers from the same data. More flexibility, such as changepoints, increases that analyst freedom.
- **Where evidence is thin:** I couldn't find independent tests showing changepoints improve out-of-sample accuracy. The Google post doesn't publish accuracy numbers.

**Our take:** If you already run Meridian, add a changepoint only for one or two large, documented changes with real spend on both sides, and check it against an experiment. If you don't run an MMM, don't start because of this release: it's a modelling tool for teams with long, clean spend history, and a Conversion Lift or geo test will teach you more first.

## Watch

```youtube
L2QmrfCVnBQ | Google Meridian | Intro to Meridian | Google Analytics
QJJtrMobx4I | Meridian Tutorial: Building a National MMM for eCommerce | Cassandra
```

- *Intro to Meridian* is Google's own overview, the quickest way to see what the model is for before touching code.
- *Building a National MMM for eCommerce* is an independent walkthrough of a full build. It's from an earlier version of Meridian, so use it for the workflow, not the exact code.

## Do this today

1. Write a **change log** for the last 12 months: bidding strategy switches, big creative relaunches, tracking changes, site migrations, with dates.
2. Ask whoever builds your MMM (agency, vendor or in-house) which version of Meridian you're on. If it's 2.2.1 or 2.2.2, ask whether Scenario Planner exports need regenerating.
3. Mark which events on the change log were **large and well documented**. Those are the only changepoint candidates.
4. For each candidate, check there is enough spend on both sides of the date. If a channel was small, skip it.
5. Pick one channel where MMM and your platform data disagree, and plan a geo test or Conversion Lift to settle it.
6. If you manage several markets, check whether their models share the same weeks, outcome and currency before anyone tries a combined budget.

## Quiz

```quiz
[
  {"q": "Your team's Search ROI changed after a bidding strategy switch in week 40, and the MMM shows one blended ROI. What is the best use of a changepoint?", "options": ["Add changepoints every month to follow the trend", "Add one at week 40, because it is a known, substantial event, and check the two intervals are clearly different", "Add one at a week where the chart dips", "Never use one; the blended ROI is always correct"], "answer": 1, "why": "Google advises using changepoints sparingly, for known, substantial events. A pre-chosen date with real spend on both sides can be checked on the ROI-over-time plot."},
  {"q": "You have models for three countries, and one of them uses a changepoint. You want one combined budget plan. What do you need to know?", "options": ["Nothing, it works with any model", "MultiModelBudgetOptimizer does not support models that use changepoints, so you must choose or work around it", "The optimizer will ignore the changepoint automatically", "Changepoints are only allowed in the multi-model optimizer"], "answer": 1, "why": "Google's release notes state the multi-model optimizer does not support models with changepoints, so the two headline features can't be combined."},
  {"q": "The MMM with a changepoint says Search ROI after the change is 2.4, but a clean geo holdout measures about 1.7. What should you do?", "options": ["Trust the MMM because it uses more data", "Average the two and ignore the rest", "Treat the experiment as the stronger evidence and question the model's changepoint and priors", "Add more changepoints until the model agrees"], "answer": 2, "why": "A well-run experiment measures causation directly. A mismatch is a reason to review the model, not to give it more freedom to fit."}
]
```

---

**Sources:** [Meridian v2.3.0 developer blog (Google, Dec 18, 2026)](https://developers.google.com/ads/blog/posts/2026/12/meridian-v23-time-varying-media-effects-and-combining-models) · [Meridian CHANGELOG v2.3.0](https://github.com/google/meridian/blob/main/CHANGELOG.md#230---2026-12-15) · [PPC Land on Meridian v2.3.0](https://ppc.land/googles-ad-budget-model-can-now-tell-last-years-tv-from-this-years/) · [Meridian is now available to everyone (Google, Jan 2025)](https://blog.google/products/ads-commerce/meridian-marketing-mix-model-open-to-everyone/) · [Meridian: scenario planning and future budget optimization](https://developers.google.com/meridian/docs/post-modeling/scenario-planning-and-future-budget-optimization)
