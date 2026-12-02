---
title: Google's "Featured actions" banner adds Call and WhatsApp buttons to your landing page: who gets it, and how to opt out
date: 2026-12-02
track: Measurement & Tracking
level: Intermediate
summary: Google published help documentation for Featured actions, a communication bar shown on your landing page when people arrive from a Search ad in the Google Search app. Learn the three eligibility rules, why website call tracking switches it off, and how to decide whether to keep it on.
tags: featured actions, lead generation, call conversions, WhatsApp, landing pages, conversion tracking
---

## In 30 seconds

- Google now describes **Featured actions**: a banner at the top of your site with an action like **Call, WhatsApp or Request demo**, shown to visitors who arrive from a Search ad in the Google Search app.
- It is **on by default** for campaigns that have a biddable communication conversion action and **do not use website call tracking through the Google tag**. You pay only for the original ad click.
- Decide on purpose: check eligibility, **look at the account setting**, and judge it against your lead quality, because Google picks the action for each visitor.

## What changed

- On December 1, 2026, [Search Engine Roundtable reported](https://www.seroundtable.com/google-ads-featured-actions-42655.html) a new Google Ads help document on Featured actions.
- Per [Google's help page](https://support.google.com/google-ads/answer/18952588?hl=en), when someone clicks your ad headline, the landing page shows a communication bar. Google selects the action it thinks is most likely to convert for that visitor ("Call", "WhatsApp" or "Request demo" are the examples given).
- Visitors who tap the banner do not create extra fees; you pay for the original ad click.
- Google says leads are tracked from Google Ads without extra tag code, and that its algorithms can optimize toward your most valuable interactions.
- A campaign qualifies automatically if it has at least one biddable communication conversion action (phone call leads, message leads or submitted lead forms), does not use website call tracking through the Google tag, and you have not opted out.
- To opt out: Admin menu, Account settings, expand "Featured actions", and set each action to Off.

What I could not confirm from the pages I read: which campaign types are supported, regional availability, and where the results show in reporting. Treat those as open questions until you see it in your own account.

## Why it matters

If you run lead generation, especially for services where people call or message, this changes what your landing page looks like without you editing the page. That helps if your mobile page buries the phone number. It can hurt if you have a carefully designed form-first funnel, because a banner may pull visitors toward a call or chat you are not staffed for.

It also touches measurement. Google says the banner tracks leads without added tag code, so your conversion counts can shift when it starts. Compare lead volume and quality before and after, the same way you would for any change that feeds [Smart Bidding](lesson.html?l=2026-11-26-dynamic-conversion-values-steer-smart-bidding).

## The lesson: when a platform adds a conversion path you did not build

Every conversion path has three properties: **who shows it, who measures it, and who decides what it means**. Featured actions gives Google the first two.

| Question | Your own call button | Featured actions |
|---|---|---|
| Who places it? | You, in your page code | Google, on arrival from the ad |
| Which action shows? | The one you chose | Google's pick per visitor |
| How is it tracked? | Your tag or call tracking | Google, no extra tag code (per Google) |
| Can you A/B test it? | Yes, on your page | Only by toggling the setting |

The rule: **never let a new conversion path run unmeasured.** The value of a conversion is set by what happens after it. A call that reaches voicemail and a call that books a job both count as a "phone call lead" unless you [score them differently](lesson.html?l=2026-11-26-dynamic-conversion-values-steer-smart-bidding). If Featured actions adds volume, the real question is whether the added leads close.

The eligibility rule matters too. Accounts using website call tracking through the Google tag are excluded, so two similar accounts may behave differently for reasons that have nothing to do with their ads.

## Worked example: a plumber with two campaigns

*Illustrative numbers.* A plumber spends $3,000 a month on one lead-gen campaign. Before the change: 60 leads (form fills and calls), 20 become booked jobs.

1. Cost per lead: $3,000 / 60 = **$50**. Cost per booked job: $3,000 / 20 = **$150**.
2. After Featured actions, leads rise to 75 and booked jobs to 21.
3. Cost per lead: $3,000 / 75 = **$40**, which looks like a 20% win.
4. Cost per booked job: $3,000 / 21 = about **$143**, a gain of under 5%.

The dashboard says "20% better", the business says "one extra job". That gap is why you look past lead count. If booked jobs had stayed at 20, the cost per job would be unchanged at $150 and the feature would only have added noise for the staff answering calls.

> [!TRY IT]
> Note today's date. For two weeks, track not just leads but qualified leads or booked jobs per week, then compare with the two weeks before.

## What others are doing

At the time of writing, this is a one-day-old documentation change, so I could not find a published test with numbers. The only public coverage is the [Search Engine Roundtable report](https://www.seroundtable.com/google-ads-featured-actions-42655.html), which links to a discussion on X but quotes no practitioner results. Anyone claiming a lift figure right now has not had time to run a clean test.

For tracking fundamentals, the school's [conversion goals lesson](lesson.html?l=2026-11-23-search-journey-awareness-secondary-conversions) covers how to keep primary and secondary actions separate so a new low-quality action does not steer bidding.

## Where the experts disagree

- **Google's view:** the banner keeps contact options visible, tracks leads with no extra tag code, and helps bidding find valuable interactions.
- **The cautious view:** an automatic, on-by-default element on your page, with the action chosen by Google, is a loss of control. Advertisers have good reasons to want the same banner, the same number and the same form on every visit.
- **Where evidence is thin:** there are no independent tests yet, and the documentation I read does not state supported campaign types or how reporting breaks it out. Whether it adds new leads or just moves existing form fills into calls is unknown.

**Our take:** if you have staff to answer and you track outcomes beyond lead count, leave it on for two weeks and compare booked jobs; if you rely on form fills for qualification or cannot answer calls promptly, switch the actions off. It would be wrong to judge it on lead volume alone.

## Watch

```youtube
Yxo3y9Dq9aY | Google Ads Website Phone Call Conversion Tracking Tutorial | Surfside PPC
r3rv1qugGYw | Google Ads Conversion Tracking Tutorial For 2026 - Surfside PPC Podcast Episode 31 | Surfside PPC
```

- The first explains how website phone call conversions work, which helps you understand the call tracking exclusion.
- The second is a 2026 overview of conversion tracking setup, useful for auditing what already counts in your account. Neither video covers Featured actions, which is too new.

## Do this today

1. In Google Ads, open Admin > Account settings and look for **Featured actions**. Note which actions are On.
2. List your conversion actions. Do you have a biddable phone call, message or lead form action? If not, you are probably not eligible.
3. Check whether you use website call tracking through the Google tag. If so, you are outside the rule.
4. Decide per action: keep On only if your team can answer calls or messages in business hours.
5. Make sure you can see qualified leads or booked jobs, not only raw leads.
6. Write down today's date and your last four weeks of lead and job counts as a baseline.

## Quiz

```quiz
[
  {"q": "A campaign uses website call tracking through the Google tag and has a lead form conversion action. Is it eligible for Featured actions under Google's documented rules?", "options": ["Yes, the lead form action is enough", "No, using website call tracking through the Google tag makes it ineligible", "Yes, but only on desktop", "No, only app campaigns qualify"], "answer": 1, "why": "Google's help page lists three conditions, one of which is that the campaign does not use website call tracking through the Google tag."},
  {"q": "After enabling Featured actions, leads rise from 60 to 75 on a $3,000 budget but booked jobs go from 20 to 21. What is the best reading?", "options": ["Cost per lead fell 20%, so it is clearly working", "Cost per booked job improved by under 5%, so the lead gain is mostly low-value", "Nothing changed because spend is the same", "The feature should be removed immediately"], "answer": 1, "why": "$3,000/20 = $150 per job versus $3,000/21 = about $143. The lead count rose a lot but business results barely moved, so judge by outcomes."},
  {"q": "Which situation is the strongest reason to switch Featured actions off?", "options": ["You want more phone calls", "Your sales team cannot answer calls or chats promptly and relies on forms to qualify leads", "Your campaign has a call conversion action", "You pay only for the ad click"], "answer": 1, "why": "Google chooses the action shown. If you cannot handle calls or chats, the banner can create leads you cannot serve."}
]
```

---

**Sources:** [Search Engine Roundtable, Dec 1 2026](https://www.seroundtable.com/google-ads-featured-actions-42655.html) · [Google Ads Help: Featured actions](https://support.google.com/google-ads/answer/18952588?hl=en)
