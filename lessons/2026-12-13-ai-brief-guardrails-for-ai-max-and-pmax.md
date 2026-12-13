---
title: Steer AI Max and Performance Max in plain English: how to write an AI Brief that sets guardrails without choking reach
date: 2026-12-13
track: Audiences & AI
level: Intermediate
summary: Google's help pages now explain AI Brief, a campaign-level panel where you describe your business and rules in plain language and Google turns them into matching and messaging guidelines. Learn what it controls, what it cannot do, and how to write a brief you can test.
tags: AI Brief, AI Max, Performance Max, guidelines, brand safety, text customization, search term matching
---

## In 30 seconds

- **AI Brief** is a **campaign-level, beta** panel where a plain-language prompt becomes editable **matching guidelines** (which searches to pursue or avoid), **messaging guidelines** and **term exclusions** ("words to avoid").
- It only governs what Google's AI generates or matches: **text customization** assets and **search term matching** queries. It is **not** for bidding, budgets or performance promises.
- Write it like a **hypothesis**: short, specific rules, check the **preview**, then watch reporting and the [Search Insights feature breakdown](lesson.html?l=2026-12-12-ai-max-search-insights-feature-breakdown) before tightening further.

## What changed

Google announced AI Brief on April 30, 2026 as a Gemini-powered way to steer AI Max with your own words ([Google Ads & Commerce Blog](https://blog.google/products/ads-commerce/ai-max-new-features/)). This month Search Engine Land reported new help documents explaining how to write one (reported by [Search Engine Land](https://searchengineland.com/google-releases-new-help-documents-for-ai-brief-503979); the site blocked our fetch, so we rely on Google's own page below). Per Google's help page, [Create or manage an AI brief](https://support.google.com/google-ads/answer/18961866):

- The feature is described as **beta** and is created **at the campaign level**, in campaign **settings** (not during campaign creation).
- It applies to AI Max for Search and Performance Max, and to AI Max for Shopping and PMax with a Merchant Center feed. Non-retail PMax without a feed applies guidelines only to Search text ads.
- Workflow: enter a free-form prompt, review the structured guidelines Google extracts, edit, add term exclusions, check the preview (sample assets, queries, and a URL you can change), then save.
- In PMax, the brief switches on when you save guidelines and off when you remove them. During the pilot, PMax is prompt-only (no manual guidelines).
- **Google Ads Editor and the API don't support it yet**; support is planned for H1 2027 and changes through them return an error. Existing text guidelines are migrated into the panel.
- PMax campaigns with multiple business names or logos across asset groups won't show the panel until upgraded to campaign-level brand guidelines.

Google's April post also described audience guidelines and text disclaimers (so required text appears even with final URL expansion) arriving later; we did not confirm either in the current help page, so treat them as not yet verified.

## Why it matters

AI Max and PMax make choices you used to make by hand: which queries to match and what the ad says. The old levers were blunt (negatives, pinned text, switching a feature off). AI Brief is a middle path: keep the feature, add rules. It matters most for regulated, premium or compliance-heavy brands, and for anyone burned by an off-brand headline. It also affects anyone managing in bulk, because **Editor and API can't edit it yet**, so briefs become a manual, UI-only task.

## The lesson: constraints versus preferences

Every instruction you give an AI system is either a **hard constraint** or a **soft preference**, and the model treats them differently only if you write them differently. Google's own guidance is to use absolute wording for must-haves and softer wording for preferences ([help page](https://support.google.com/google-ads/answer/18961866)).

| Type | Example | Risk if overused |
|---|---|---|
| Hard messaging rule | "Never mention prices or discounts." | Few; this is what the feature is for |
| Soft messaging preference | "Prefer a calm, expert tone." | Low |
| Hard matching rule | "Do not match searches about free or DIY." | Cuts reach; may remove real buyers |
| Soft matching preference | "Prioritize searches from people buying for a home office." | Hard to verify |
| Term exclusion | "Words to avoid: cheap, clearance" | Blocks the words in copy only, not the queries |

Remember the scope. Term exclusions govern ad copy; to block queries, matching guidelines or negative keywords do the work. And a brief cannot fix a bad feed, weak landing page or wrong conversion goal.

> [!WARNING]
> Don't treat the brief as a replacement for negatives and brand exclusions. Keep firm, must-never-happen rules in the settings built for them, and use the brief for judgment calls.

## Worked example: a mattress retailer on AI Max

*Illustrative numbers, not real account data.*

Baseline over 4 weeks: spend $9,000, 150 conversions, CPA **$60**. The search terms report shows 18% of spend ($1,620) on queries like "free mattress disposal" and "mattress topper DIY". Legal also dislikes headlines that mention "50% off" outside sale periods.

Brief v1:
1. Messaging: "Never state a percentage discount unless the landing page shows it."
2. Matching: "Focus on people ready to buy a mattress or topper for a bedroom. Avoid searches about disposal, repairs or making one yourself."
3. Term exclusions: "free", "liquidation".

Check the preview with your product URL. If sample queries still show "disposal", rewrite the matching rule more plainly. Suppose four weeks later: off-target spend falls from $1,620 to $540 (saving $1,080), but conversions drop from 150 to 142. New spend is $9,000 (assuming the saved $1,080 was reallocated), CPA = 9,000 / 142 ≈ **$63**. CPA is slightly worse. Verdict: the brief protected the brand and cleaned queries but cost 8 conversions. Judge it against why you wrote it. If the goal was risk reduction, keep it; if it was efficiency, loosen the matching rule one sentence at a time.

## What others are doing

- **Search Engine Journal** summarized the launch (April 30, 2026) and noted the rollout would begin with English-language Search campaigns before Shopping and PMax ([SEJ](https://www.searchenginejournal.com/new-ai-brief-and-text-disclaimers-come-to-google-ai-max/573401/)). That is reporting on Google's plan, not test data.
- **WordStream** advises that broad directions work better than keyword-style exclusion lists, and that firm rules belong in campaign settings ([WordStream](https://www.wordstream.com/blog/ai-brief)). That's an agency's view; we didn't see test numbers in the search summary.
- We found **no public, controlled test** of AI Brief's effect on CPA or conversion volume. Anyone quoting results yet is giving you an anecdote.

## Where the experts disagree

**Google's position:** natural-language steering plus previews gives advertisers control without giving up AI Max's reach. **Cautious practitioners** say a prompt is a request, not a guarantee, and that compliance-critical rules should live in tools that enforce them (negatives, brand controls, policy review). **Optimizers** argue that over-specifying matching rules recreates the narrow targeting AI Max was meant to move beyond and shrinks learning. Evidence is thin: the feature is beta, the help page gives no stated limits or compliance guarantee we could verify, and independent results aren't public.

**Our take:** use the brief for tone, claims and "who is this for" guidance, keep must-never rules in negatives and exclusions as well, and change one matching sentence at a time. This is wrong if you run a tightly regulated category, where a human-approved ad and a fixed headline set beats any AI customization.

## Watch

```youtube
nHNUzkCREvc | How to Use AI Max for Search Campaigns in Google Ads [Guide] | Google Ads
VI6OBfPdFMw | How To Enable AI Max and New Brand Safety Updates | Michelle Kop - Google Ads
mTKiulFzrGQ | How to Set Up AI Max in Google Ads (3-Min Guide + My Honest Thoughts) | Josiah Roche — Google Ads + SEO Training
```

- Google's official AI Max guide: the baseline for the features a brief steers.
- Michelle Kop: AI Max brand-safety controls, the older levers a brief complements.
- Josiah Roche: a short setup with an honest critique, useful for judging how much control to give up.

## Do this today

1. Open one AI Max or PMax campaign and look for **AI Brief** in settings; note whether it exists for your campaign type.
2. If you had text guidelines, review what migrated and fix any flagged errors.
3. Pull the last 30 days of search terms and list your top 3 off-target patterns ([how to read them](lesson.html?l=2026-11-04-ai-max-search-terms-and-ad-combinations)).
4. Write a three-line brief: one messaging rule, one matching rule, a short exclusion list. Use plain sentences.
5. Check the preview with your main URL; rewrite until sample queries and assets look right.
6. Record the date and baseline CPA, conversions and off-target spend, so you can judge it in 4 weeks.
7. Log that Editor and API can't edit briefs yet, so your team knows changes are UI-only.

## Quiz

```quiz
[
  {"q": "You want to guarantee a competitor's name never appears in headlines AND stop ads showing on competitor searches. What's the safest setup?", "options": ["Put both in an AI Brief and trust it", "Use the brief for messaging, but also keep negative keywords for the query side", "Switch off text customization only", "Do nothing; Google handles it"], "answer": 1, "why": "The brief steers AI-generated text and matching, but must-never query rules belong in negatives and exclusions as well."},
  {"q": "After adding a matching guideline, off-target spend drops but conversions fall 5% and CPA rises slightly. Your goal was brand safety. What do you do?", "options": ["Delete the brief immediately", "Keep it and monitor, since it met its purpose", "Add ten more exclusions", "Raise the budget 50%"], "answer": 1, "why": "Judge a change against its goal. A small efficiency cost can be an acceptable price for risk reduction, but keep watching."},
  {"q": "Your agency bulk-edits campaigns with Google Ads Editor. What should you expect for AI Brief right now?", "options": ["Full Editor support", "Edits through Editor or the API return an error, so changes happen in the UI", "It syncs automatically", "It works only via the API"], "answer": 1, "why": "Google's help page says Editor and API support is planned for H1 2027 and attempts now return an error."}
]
```

---

**Sources:** [Google Ads Help: Create or manage an AI brief](https://support.google.com/google-ads/answer/18961866) · [Google Ads & Commerce Blog: Steer performance with new AI Max features](https://blog.google/products/ads-commerce/ai-max-new-features/) · [Search Engine Journal](https://www.searchenginejournal.com/new-ai-brief-and-text-disclaimers-come-to-google-ai-max/573401/) · [Search Engine Land](https://searchengineland.com/google-releases-new-help-documents-for-ai-brief-503979) · [WordStream](https://www.wordstream.com/blog/ai-brief)
