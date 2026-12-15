---
title: How to read a Conversion Lift result: certainty ranges, "directional" results and the new lift outcome metrics in API v26.3
date: 2026-12-15
track: Measurement & Tracking
level: Advanced
summary: Google Ads API v26.3 (December 9) adds lift outcome metrics that label a study's statistical result. Learn how Google's help page defines certainty, why 50-90% results are only "directional", and how to turn a lift report into a budget decision.
tags: Conversion Lift, incrementality, Google Ads API, iROAS, iCPA, lift measurement, reporting
---

## In 30 seconds

- Google Ads API **v26.3** (released December 9, 2026) adds three **lift outcome** metrics, so a study's statistical result (for example "no significant lift" or "not enough data") can be pulled by query. Lift reporting resources are **limited availability**, restricted to allowlisted accounts.
- Google's help page says results at **90% certainty or higher** are the most reliable, and results at **50-90%** are only **directional**.
- A lift result is a **range, not a verdict**. Decide your action rule *before* the study ends, and re-test regularly.

## What changed

- **API v26.3, released December 9, 2026**, is a minor release with no breaking changes, per the [Google Ads API release notes](https://developers.google.com/google-ads/api/docs/release-notes).
- It adds a `LiftOutcome` enum and three metrics: `brand_lift_outcome`, `conversion_lift_outcome` and `search_lift_outcome`. Values include `POSITIVE_LIFT_DETECTED`, `AB_WINNER_WITH_LIFT`, `NO_SIGNIFICANT_LIFT`, `NOT_ENOUGH_DATA` and several `STUDY_IN_PROGRESS_*` states.
- The release notes say lift reporting resources are in **limited availability** and tied to allowlisted accounts. They give no separate rollout date for these metrics.
- The same release adds a read-only `PartnerMatchUserListView` with `partner_match_impressions` and `partner_match_cost_micros`, with statistics starting October 27, 2026. Google warns that summing across user lists can count the same impression or cost more than once.
- Google's [Conversion Lift help page](https://support.google.com/google-ads/answer/12005564) also explains how results are shown in the UI. That is the part this lesson focuses on.

## Why it matters

Last month we covered [what you need before a lift study can run](lesson.html?l=2026-11-25-conversion-lift-requirements-gclid-only-not-enough). The other half is reading the result without fooling yourself. A study can cost weeks of holdout and a real budget. If you misread "directional" as "proven", you can scale spend, or cut a channel, on noise.

The API change matters most for agencies and in-house teams that build reporting. A single label such as `NOT_ENOUGH_DATA` in a dashboard stops someone from quoting a half-finished study.

## The lesson: certainty, lift and the action rule

Per Google's help page, here is how to read a result:

| Element | What Google says | How to use it |
|---|---|---|
| Study focus | Each study is about either conversions (incremental conversions, incremental CPA) or conversion value (incremental value, incremental ROAS) | Judge it on the metric it was built for |
| Certainty | Shown as a range from 50% to 95% in 5% steps | A 70-80% range means that if lift is detected, its certainty falls in that band |
| 90%+ | Described as most reliable | Safe enough to act on |
| 50-90% | Called "directional" | Treat as a hint, then re-test |
| Cool-down | Projected cool-down conversions are included by default; a tooltip or the dashboard shows results without the modeling | Look at both before quoting a number |
| Short studies | With long conversion lag and runs under 14 days, Absolute Lift can drop by up to 17% | Don't run short tests on long sales cycles |

Two ideas sit underneath this.

1. **Lift is an estimate with uncertainty.** Page wording says lift results fall within a confidence interval, which is why Google recommends regular testing.
2. **Decide the rule first.** Before the study ends, write down: "If iROAS is above X at 90%+ certainty, I raise budget. If below Y, I cut. Anything else, I keep testing." That removes the temptation to bend the number to your hopes.

> [!NOTE]
> The help page does not mention p-values or a significance threshold. It talks about certainty of lift instead, so don't translate it into a p-value in a client report.

## Worked example: turning a result into a decision

*Illustrative numbers.* A store spends $40,000 on a campaign during a 21-day study. Attributed ROAS is 5.0. The lift report shows incremental ROAS (iROAS) of 2.4 at 85% certainty.

1. **Classify:** 85% is in the 50-90% band, so it is directional.
2. **Compare to break-even:** the store's gross margin is 40%, so break-even ROAS is 1 / 0.40 = 2.5. An iROAS of 2.4 is just under break-even.
3. **Don't over-read it:** because the result is directional and close to the line, neither "this campaign loses money" nor "this campaign is fine" is safe.
4. **Action under your pre-set rule:** keep spend flat, extend or repeat the study, and look for what is inflating attribution (brand terms, retargeting).
5. **Sanity check on the gap:** attributed 5.0 vs iROAS 2.4 means roughly half the credited revenue would have come anyway (2.4 / 5.0 = 48% incremental). That gap, not the exact decimal, is the finding.

## What others are doing

- **Google's own tutorial videos** explain how setup and results work. See the videos below. They are Google-produced and teach method rather than independent results.
- Search results for the topic show that independent educators often recommend **geo-based tests** for Search and Performance Max. One such video is linked below. I could not find a published, detailed practitioner write-up of reading the new v26.3 outcome labels, which is expected for a release that is five days old and allowlist-only.

## Where the experts disagree

- **Google's view:** lift is the most direct causal measurement on its platform, and 90%+ results are the ones to trust.
- **The skeptic's view:** the seller of the ads designs, runs and reports the test. Many practitioners therefore cross-check with their own geo holdouts or business-level data (total revenue vs spend). This is a common industry stance rather than a claim I can pin to one source.
- **Where evidence is thin:** how the new `LiftOutcome` labels map to the UI certainty bands is not stated in the release notes. Don't assume `POSITIVE_LIFT_DETECTED` means 90%+.

**Our take:** use lift to *calibrate* your attribution, not to replace it. If a study lands at 90%+, act on it. If it lands in the directional band, repeat it before moving more than a small slice of budget. This is wrong for tiny accounts that can't meet the study thresholds: use a simple on/off geo test there.

## Watch

```youtube
-ZoAazB-_cE | Google Ads Tutorials: Conversion Lift | Google Ads
Jkkp2l00TEs | Experiments to test uplift of Performance Max campaigns: Google Ads Tutorials | Google Ads
5xDeHELcP8w | How to Use Incrementality Testing to Establish Causal Impact of Google/Meta Ads | Marketing Analytics With Kisholoy
```

- **Conversion Lift:** Google's official walkthrough of how a user-based study works. Pair it with the written certainty rules above, since videos can lag the help page.
- **PMax uplift experiments:** shows how to test whether Performance Max adds conversions beyond your other campaigns.
- **Incrementality testing (independent):** an outside view of causal testing across Google and Meta. I have not verified its claims against Google's current rules, so use it for ideas, not requirements.

## Do this today

1. Check whether your account has a "Lift studies" table (Google says Conversion Lift isn't available to all accounts). If it does, open the latest study.
2. Add the Conversion Lift columns from the Columns menu.
3. Note each study's certainty range and mark it 90%+ or directional.
4. Compare iROAS or iCPA to your break-even number, not to attributed ROAS.
5. Write a one-line action rule for your next study before launching it.
6. If you build reports through the API, check whether your account is allowlisted before planning around the v26.3 lift metrics.

## Quiz

```quiz
[
  {"q": "A lift study shows iROAS of 3.1 at a 70-80% certainty range. What is the most defensible reading?", "options": ["Proven; scale budget by 50%", "Directional; repeat or extend the test before large changes", "Invalid; discard the study", "Equivalent to a p-value of 0.25"], "answer": 1, "why": "Google's page calls 50-90% results directional and says 90%+ is most reliable. The page does not describe certainty as a p-value."},
  {"q": "Attributed ROAS is 4.0 and iROAS is 1.6. Margin is 50%, so break-even ROAS is 2.0. What does this suggest?", "options": ["The campaign is incrementally profitable", "Only about 40% of credited revenue looks incremental, and iROAS is below break-even", "Attribution is exactly right", "Margin should be ignored"], "answer": 1, "why": "1.6 / 4.0 = 40% incremental, and 1.6 is under the 2.0 break-even. Check certainty before acting, but the gap is the warning."},
  {"q": "Why might a 10-day lift study on a product with a 30-day buying cycle mislead you?", "options": ["Lift studies cannot run under 14 days", "Long conversion lag in short studies can cut Absolute Lift, per Google's page", "Certainty is always 95% for short runs", "Cool-down modeling is switched off"], "answer": 1, "why": "Google says studies with long conversion lag and runs under 14 days can see Absolute Lift drop by up to 17%, so you may understate the effect."}
]
```

---

**Sources:** [Google Ads API release notes (v26.3, Dec 9, 2026)](https://developers.google.com/google-ads/api/docs/release-notes) · [Google Ads Help: Set up Conversion Lift based on users](https://support.google.com/google-ads/answer/12005564) · [Google Ads Tutorials: Conversion Lift](https://www.youtube.com/watch?v=-ZoAazB-_cE) · [PMax uplift experiments](https://www.youtube.com/watch?v=Jkkp2l00TEs) · [Incrementality testing video](https://www.youtube.com/watch?v=5xDeHELcP8w)
