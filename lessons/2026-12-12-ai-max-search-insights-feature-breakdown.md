---
title: Which AI Max feature is actually earning its keep? How to read the new feature breakdown in Search Insights
date: 2026-12-12
track: Search & Keywords
level: Intermediate
summary: Search Insights now lets you expand the "Google AI" row into feature buckets, so you can see how AI Max's search term matching, text customization and final URL expansion perform alone and in combination. Learn how to read it, why it isn't an incrementality test, and how to decide which switch to keep.
tags: AI Max, Search Insights, text customization, final URL expansion, search term matching, reporting, experiments
---

## In 30 seconds

- Search Insights splits results into **All** and **Google AI**, and the Google AI row **expands into buckets** showing which **AI Max features** touched each impression, alone or combined.
- Any impression where **even one element** (a headline, an expanded URL) was AI-generated counts as **Google AI**, so the buckets show **what happened, not what was caused**.
- Use the breakdown to **form a hypothesis**, then confirm with an **AI Max experiment** before you switch a feature off.

## What changed

Search Engine Land reported on December 11, 2026 that Google Ads now breaks AI Max performance down by feature in Search Insights ([Search Engine Land](https://searchengineland.com/google-ads-adds-ai-feature-performance-breakdowns-to-search-insights-504222); the site returned an error when we tried to fetch the full article, so we rely on the search summary for its details). Google's own help page for the report describes the behavior:

- Open **Insights and reports** in the Campaigns menu and choose **Search insights**. The Performance card shows clicks, impressions, cost and conversions (ROAS under "Columns"), split into **All** and **Google AI** ([Google Ads Help: Search insights](https://support.google.com/google-ads/answer/18986070)).
- Expanding the Google AI row reveals **feature contribution buckets**. Google's page lists seven: search term matching only, text customization only, final URL expansion only, each pair of the three, and all three together. Search Engine Land's summary mentions five, so the exact list may vary by account or rollout.
- The row appears when **AI Max for Search or Performance Max** is active.
- If any element of an impression was generated or modified by Google AI, "such as a customized headline or an expanded Final URL", the whole impression is counted under Google AI.

Related reporting already exists. Asset reports label Google-written text "Google AI" in the **Added by** column, the campaign asset report has an **Expanded final URL assets** tab, and the Landing pages report has a **Selected by** column ([Google Ads Help: AI Max reporting](https://support.google.com/google-ads/answer/16470459)).

## Why it matters

Until now, judging AI Max meant guessing from the [search terms and ad combinations report](lesson.html?l=2026-11-04-ai-max-search-terms-and-ad-combinations) or running a whole-campaign experiment. You could not easily tell whether the lift (or the waste) came from **new queries**, **rewritten ads** or **new landing pages**. Those three features carry different risks, and you can control them separately, with one catch: Google says deactivating text customization automatically disables final URL expansion ([Google Ads Help](https://support.google.com/google-ads/answer/15909989)).

## The lesson: attribution is not causation

A breakdown is a **slice of what served**, not a comparison against what would have happened without the feature. Two traps:

| Trap | Why it misleads |
|---|---|
| **Selection bias** | AI features may fire on easier, higher-intent auctions. A bucket with a low CPA may just be where the easy conversions were. |
| **Overlap and the "any element" rule** | An impression with an AI headline on your own keyword is still "Google AI". Buckets can include traffic you'd have won anyway. |

So treat each bucket as a **question**: "Why is text-customization-only cheap but final-URL-expansion-only expensive?" Then test the answer.

| Bucket pattern | Likely question | Next step |
|---|---|---|
| Matching-only has high cost, low conversions | Are new queries off-target? | Review search terms, add negatives |
| URL expansion buckets convert worse | Are users landing on weak pages? | Add URL exclusions or page feeds |
| Text customization buckets look strong | Is Google's copy beating yours? | Check [copy preview](lesson.html?l=2026-11-06-ai-max-copy-preview), harvest winning lines |

## Worked example: a B2B software trial campaign

*Illustrative numbers, not real account data.*

A campaign spends **$12,000** over four weeks. Search Insights shows Google AI took **$7,200** (60%) of spend:

| Bucket | Cost | Conversions | CPA |
|---|---|---|---|
| Text customization only | $2,400 | 40 | $60 |
| Matching + text customization | $3,000 | 40 | $75 |
| Final URL expansion + text customization | $1,800 | 10 | $180 |
| All (non-AI) | $4,800 | 60 | $80 |

Step by step: non-AI CPA is $4,800 / 60 = **$80**. The URL-expansion bucket is $1,800 / 10 = **$180**, more than double. Tempting move: switch it off. Better move: open the Landing pages report, filter **Selected by** to AI Max, and see which pages absorbed the $1,800. Suppose half went to a careers page. Add that URL as an exclusion instead of removing the feature. If the remaining pages still lag after 2 to 4 more weeks, run an experiment with final URL expansion off in the treatment arm, as Google's experiment settings let you deselect asset features individually ([Google Ads Help: AI Max experiments](https://support.google.com/google-ads/answer/16450159)).

## What others are doing

- **Search Engine Land's review of 23 AI Max tests across 16 advertisers** reportedly found campaigns using all three features had a 40% higher uplift in test success rates than search-term-matching-only, though only about half used text customization and 44% enabled URL optimization ([Search Engine Land](https://searchengineland.com/google-ai-max-performance-tests-471366), as summarized in our search; we could not open the article). Caveat: self-selected tests, not a controlled study.
- **Seer Interactive** warns that with text customization and URL expansion both off, AI Max can serve copy and pages not aligned to the search, and recommends URL exclusions for control ([Seer Interactive](https://www.seerinteractive.com/insights/from-pmax-to-ai-max-what-to-consider-before-testing)). Caveat: an agency's perspective, not published test data in our summary.
- **A single practitioner brand-search test** reportedly underperformed with URL expansion off and improved (+9% revenue, +10% ROAS) when it was on. That is one anecdote, not evidence.

## Where the experts disagree

**Google's position:** the features work best together, and AI Max needs conversion-based Smart Bidding to function well ([Google Ads Help](https://support.google.com/google-ads/answer/15909989)). **Cautious practitioners** want to keep features that touch your words and pages (text customization, URL expansion) tightly controlled, because brand safety and message accuracy matter. **Test-first practitioners** argue that restricting features before measuring tends to produce an unfair test. Evidence is thin on both sides: no rigorous independent incrementality study is public in what we found, and the new breakdown, by its own attribution rule, can't settle it.

**Our take:** use the breakdown to find the *suspect* bucket, then fix inputs first (negatives, URL exclusions, copy guidelines) and only turn a feature off after an AI Max experiment shows it hurts. That reasoning is wrong if brand or legal rules forbid machine-written copy, where turning text customization off is a policy decision, not a performance one.

## Watch

```youtube
Rvx_-dnwIUU | AI Max for Search Campaigns | Google Ads
nHNUzkCREvc | How to Use AI Max for Search Campaigns in Google Ads [Guide] | Google Ads
VI6OBfPdFMw | How To Enable AI Max and New Brand Safety Updates | Michelle Kop - Google Ads
```

- **Rvx_-dnwIUU:** Google's own explanation of the three features, so you know what each bucket means.
- **nHNUzkCREvc:** A setup-focused guide from the same channel; useful for locating the asset optimization settings. Check its age, since menus change.
- **VI6OBfPdFMw:** An independent practitioner on enabling AI Max and its brand controls. We verified the title and channel but have not reviewed its content in depth.

## Do this today

1. Open **Insights and reports > Search insights** and note the All vs Google AI split for each AI Max campaign (last 30 days).
2. Expand the Google AI row. Write down cost, conversions and CPA per bucket.
3. Flag any bucket with CPA **50% or more above** your non-AI baseline, but only if it has at least a few dozen clicks.
4. In the Landing pages report, filter **Selected by** to AI Max and add URL exclusions for irrelevant pages.
5. In the asset report, sort by **Added by: Google AI** and remove copy that breaks your brand rules (bulk removal needs the API or Editor).
6. If a bucket is still weak after 2 to 4 weeks, set up an AI Max experiment that disables that feature in the treatment arm.

## Quiz

```quiz
[
  {"q": "A bucket labeled 'final URL expansion + text customization' has double your non-AI CPA. What's the best first move?", "options": ["Turn AI Max off for the account", "Check which pages and headlines served, add exclusions, and consider an experiment", "Increase the budget to gather more data", "Remove all Google AI assets immediately"], "answer": 1, "why": "The breakdown shows what served, not what caused the result. Diagnose the pages and copy, fix inputs, then test before removing a feature."},
  {"q": "Why can the Google AI row include traffic you would have won anyway?", "options": ["Google double counts clicks", "Any impression with at least one AI-generated or modified element is counted as Google AI", "Only branded traffic is included", "The row ignores your keywords"], "answer": 1, "why": "Google's attribution rule counts the whole impression under Google AI if any element, such as a headline or URL, was AI-touched."},
  {"q": "You turn text customization off to protect brand wording. What else happens according to Google?", "options": ["Search term matching is disabled", "Final URL expansion is automatically disabled", "AI Max is removed from the campaign", "Nothing else changes"], "answer": 1, "why": "Google's help documentation says deactivating text customization automatically disables final URL expansion."}
]
```

---

**Sources:** [Search Engine Land](https://searchengineland.com/google-ads-adds-ai-feature-performance-breakdowns-to-search-insights-504222) · [Google Ads Help: Search insights](https://support.google.com/google-ads/answer/18986070) · [Google Ads Help: AI Max reporting](https://support.google.com/google-ads/answer/16470459) · [Google Ads Help: Set up AI Max](https://support.google.com/google-ads/answer/15909989) · [Google Ads Help: AI Max experiments](https://support.google.com/google-ads/answer/16450159) · [Search Engine Land: AI Max performance tests](https://searchengineland.com/google-ai-max-performance-tests-471366) · [Seer Interactive](https://www.seerinteractive.com/insights/from-pmax-to-ai-max-what-to-consider-before-testing)
