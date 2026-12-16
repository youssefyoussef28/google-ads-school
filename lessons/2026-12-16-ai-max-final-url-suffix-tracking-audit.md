---
title: AI Max gets campaign filters and a Final URL suffix warning: fix your tracking template before expanded URLs break it
date: 2026-12-16
track: Search & Keywords
level: Intermediate
summary: Google rolled out four small AI Max updates this week, including a banner that nudges you from tracking templates to the Final URL suffix. Learn why that matters when Final URL expansion sends traffic to pages you never listed, and how to audit it in under an hour.
tags: AI Max, Final URL expansion, Final URL suffix, tracking template, text guidelines, campaign filters, search terms report
---

## In 30 seconds

- Google Ads Liaison Ginny Marvin announced **four AI Max updates** rolling out this week: **campaign filters**, a **Final URL suffix banner**, **direct links to landing pages** in reports, and **faster text guidelines**.
- With **Final URL expansion**, AI Max picks landing pages you did not choose, so a **tracking template** that is not built for that can cause **404 errors or lost parameters**.
- Today: filter to your AI Max campaigns, **test a dynamic URL against your tracking template**, and move parameters to the **Final URL suffix** where you can.

## What changed

On December 15, 2026, Search Engine Roundtable [reported four AI Max updates](https://www.seroundtable.com/google-ads-rolls-out-four-ai-max-updates-42773.html) announced by Ginny Marvin, Google's Ads Liaison, as rolling out "this week" (rollouts are gradual, so you may not see them yet):

- **Campaign filters.** New filters find campaigns that use AI Max or text customization, so you no longer need naming conventions or labels as a workaround.
- **Final URL suffix banner.** When Final URL expansion or Page feeds are on, a banner recommends the Final URL suffix instead of a tracking template, to prevent tracking conflicts.
- **Direct landing-page links.** Links in the Search terms and Asset reports open the live landing page, which makes expanded URLs easier to audit.
- **Faster text guidelines.** Backend changes make text guidelines take effect faster, with smoother asset previews.

Marvin also said a Final URL expansion filter is "coming soon". The SERoundtable write-up is a secondary report of her posts; the announcement itself was on X and LinkedIn, and I did not find a matching Google Help Center page, so treat the details above as reported rather than documented.

What is documented: Google's [AI Max help page](https://support.google.com/google-ads/answer/15910187) says dynamic landing pages from Final URL expansion can return 404 errors if your tracking template is not compatible, and tells you to confirm this before turning AI Max on. It recommends `{lpurl}` patterns such as `{lpurl}?` or `{lpurl}&`, and warns against static tracking URLs with no `{lpurl}` tag.

## Why it matters

If you run AI Max with Final URL expansion, Google chooses the page. Your old setup assumed *you* chose it. Anything that hard-coded a URL structure, such as a third-party tracker, a redirect, or a template that appends parameters in an odd place, was built for a fixed list of pages.

The failure mode is quiet. Clicks are paid for, but some land on a broken or parameter-stripped page. GA4 then shows odd source data and your reports show a mismatch between clicks and sessions. If you use [AI Max's Search Insights](lesson.html?l=2026-12-12-ai-max-search-insights-feature-breakdown) to judge which feature earns its keep, bad tracking contaminates that judgment.

## The lesson: tracking template vs Final URL suffix

Think of them as two different jobs.

| | Tracking template | Final URL suffix |
|---|---|---|
| What it does | Wraps or redirects the click URL before the visitor arrives | Appends parameters to whatever final URL is used |
| Needs `{lpurl}` | Yes, and in the right place | No |
| Risk with expanded URLs | High if built for a fixed page list | Low, it just adds `?key=value` |
| Best for | Third-party click trackers that must see the click first | UTM-style parameters (source, campaign, ValueTrack values) |

Rule of thumb: if all you want is parameters on the landing page, use the **Final URL suffix**. Keep a tracking template only when a vendor genuinely needs to intercept the click, and then test it against URLs you did not choose.

Two other points from the updates. Text customization generates headlines that match the page chosen, so pinned RSA assets are not respected when AI Max picks a different URL, per [Google's help page](https://support.google.com/google-ads/answer/15910187). And [text guidelines](lesson.html?l=2026-12-13-ai-brief-guardrails-for-ai-max-and-pmax) apply faster now, so your term exclusions should bite sooner after a change.

## Worked example: a skincare retailer with a click tracker

*Illustrative numbers.* A retailer runs one AI Max campaign, 5,000 clicks in a month. The tracking template is `https://track.example.com/click?u={lpurl}&cid=123`, which works on product pages. Final URL expansion sends part of the traffic to blog and category pages whose URLs already contain a `?` and a filter parameter.

1. Audit: the Landing pages report shows 1,200 clicks (24%) on URLs "selected by" AI Max.
2. Test: open ten of those URLs through the template. Two return 404 because the filter string is cut off.
3. Maths: a 20% failure on 1,200 clicks is 240 broken clicks. At a $1.10 CPC that is 240 × $1.10 = **$264 wasted in a month**, before counting lost conversions.
4. Fix: move `utm_source=google&utm_medium=cpc` into the Final URL suffix, and drop the redirect if the vendor allows server-side tagging.
5. Recheck the ten URLs and compare clicks to GA4 sessions a week later.

## What others are doing

- Google's own advice, above, is to test dynamic URLs against your template before enabling AI Max. That is vendor guidance, not an independent test.
- Ajay Dhunna's video ["We Tested Google's Final URL Expansion"](https://www.youtube.com/watch?v=wG1CWHKNWiY) is a practitioner test of what expansion does to landing pages; check its date and sample size before generalising.
- Practitioners commonly recommend running AI Max in a separate campaign and excluding brand terms. This came from creator commentary in search results, not a controlled study, so treat it as opinion.

## Where the experts disagree

- **Google's position:** AI Max picks URLs "most likely to perform well" if relevant to the query and ad group theme, and tracking fixes are a setup step.
- **Sceptics:** several creators report irrelevant matches and say AI Max wastes budget in some accounts. Evidence is anecdotal, with no shared test design.
- **Thin evidence:** nobody has published a broad, independent measure of how often expanded URLs break tracking. The numbers in our example are illustrative.

**Our take:** Treat tracking hygiene as a precondition for Final URL expansion, not a nice-to-have. If you can restrict URLs with exclusions, do so on pages that must not receive traffic, such as login, cart or careers. If your tracking vendor insists on a redirect, keep expansion off until you have tested it.

## Watch

```youtube
wG1CWHKNWiY | We Tested Google's Final URL Expansion | Ajay Dhunna
vxzNZN28eb0 | Google Ads AI Max Gets New Reporting: See Search Terms Matched to Landing Pages | IgniteVisibility
Rvx_-dnwIUU | AI Max for Search Campaigns | Google Ads
```

- **Ajay Dhunna:** a hands-on test of expansion, useful to see what pages actually get picked.
- **IgniteVisibility:** walks through the search-term-to-landing-page reporting that you will use to audit.
- **Google Ads:** the official feature overview, a baseline for what Google claims.

## Do this today

1. In Campaigns, use the new filter (if it has reached you) to list every campaign with AI Max or text customization. If not, filter by your own labels.
2. Open each campaign's tracking template and Final URL suffix. Note which has parameters.
3. Check the template uses a recommended `{lpurl}` pattern with no static URL.
4. In the Landing pages report, find the "Selected by" column and open ten AI Max-selected URLs through the live click path.
5. Move UTM parameters to the Final URL suffix; keep a template only if a vendor needs it.
6. Add URL exclusions for pages that should never get paid traffic.
7. Next week, compare Google Ads clicks with GA4 sessions for the campaign.

## Quiz

```quiz
[
  {"q": "A retailer's AI Max campaign has a tracking template with a hard-coded redirect URL and no {lpurl} tag. Final URL expansion is about to be turned on. What is the best move?", "options": ["Turn it on and watch conversions", "Rewrite the template with a correct {lpurl} pattern or use the Final URL suffix, then test expanded URLs first", "Delete the template and ignore tracking", "Pin more headlines"], "answer": 1, "why": "Static tracking URLs can fail on dynamic landing pages. Google advises testing compatibility first."},
  {"q": "Using illustrative numbers: 1,500 clicks are on AI Max-selected URLs, 10% fail to load, CPC is $0.80. How much is wasted?", "options": ["$120", "$150", "$1,200", "$12"], "answer": 0, "why": "1,500 × 10% = 150 broken clicks × $0.80 = $120."},
  {"q": "A marketer wants only UTM parameters added to every landing page. Which setting fits best?", "options": ["A tracking template with a redirect", "Final URL suffix", "A pinned headline", "A negative keyword list"], "answer": 1, "why": "The Final URL suffix appends parameters to whatever final URL is served, so it is robust to expansion."}
]
```

---

**Sources:** [Search Engine Roundtable: Google Ads Rolls Out Four AI Max Updates](https://www.seroundtable.com/google-ads-rolls-out-four-ai-max-updates-42773.html) · [Google Ads Help: Optimize Google Ads with AI Max for Search campaigns](https://support.google.com/google-ads/answer/15910187) · [Ginny Marvin on X](https://x.com/adsliaison/status/2132884043796553863)
