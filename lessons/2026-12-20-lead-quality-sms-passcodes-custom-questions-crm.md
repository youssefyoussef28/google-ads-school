---
title: Fewer junk leads: how to use SMS passcodes, qualifying questions and CRM data without starving your lead volume
date: 2026-12-20
track: Bidding & Budgets
level: Intermediate
summary: Google's final Ads Decoded episode of 2026 focused on balancing lead volume and lead quality. Learn what SMS phone verification, qualifying questions and CRM feedback each do, what Google has not quantified, and how to test them safely.
tags: lead generation, lead quality, lead form assets, SMS verification, offline conversions, CRM, Smart Bidding
---

## In 30 seconds

- On **December 16, 2026**, Google published the last **Ads Decoded** episode of the year on **lead quality**, naming **SMS passcodes, custom questions and lower-funnel bidding** fed by **CRM and offline data** as its tools for qualifying leads.
- Google's post gives **no figures, dates or markets**. PPC Land reports the setup details from Google's help pages, including that verification **may change lead volume and cost per lead**.
- Treat quality as a **trade you measure**: add one filter at a time, compare **cost per qualified lead** (not cost per lead), and feed real outcomes back so **Smart Bidding** stops rewarding junk.

## What changed

- Google's [December 16 post](https://blog.google/products/ads-commerce/ads-decoded-podcast-lead-gen/) accompanies the final **Ads Decoded** episode of 2026, with Ads Liaison Ginny Marvin and Google Ads product manager Derrick Isoka. Its theme: "Capturing high-intent prospects shouldn't mean sacrificing control over lead quality." The post names SMS passcodes, custom questions and lower-funnel bidding, and says CRM and offline conversion data can be fed back to Smart Bidding.
- It also says native formats (forms, calls, messages, bookings) can sit alongside website campaigns. It contains **no statistics**.
- [PPC Land's write-up](https://ppc.land/googles-answer-to-junk-leads-sms-passcodes-custom-questions-and-crm-data/) adds details it attributes to Google's help pages (I could not open those pages directly, so treat these as **reported, not independently confirmed**):
  - **Phone verification** in lead form assets: a one-time text code (reportedly expiring after about 15 minutes). Unverified people don't submit a lead, and verified leads carry a "Phone number verified" field in downloads, webhooks and the API. Reported scope: **Search campaigns**.
  - **Qualifying questions:** a multiple-choice question can be marked as qualifying, and it can't be optional. Each form must collect at least an email or a phone number.
  - The help page reportedly warns verification may affect **lead volume and cost per lead**, without saying in which direction.

## Why it matters

Smart Bidding optimizes toward whatever you call a conversion. If a form fill with a fake number counts the same as a signed customer, the algorithm happily buys more fake numbers. This hits **lead-gen advertisers**: home services, B2B, education, finance, and anyone whose sales team complains about lead quality while the ad platform shows a great cost per lead.

It also shifts the conversation from "get more leads" to "get more *qualified* leads", which is a measurement and bidding question, not only a form question. See how a silent data problem corrupts bidding in the [tracking audit lesson](lesson.html?l=2026-12-08-ask-advisor-broken-conversion-tracking-audit).

## The lesson: filter at the door, then teach the algorithm

There are two different levers, and they work at different points.

| Lever | Where it acts | What it does | Main risk |
|---|---|---|---|
| Phone verification | Before the lead exists | Removes fake or mistyped numbers | Fewer submissions; some real people drop off |
| Qualifying questions | Before the lead exists | Tags (or screens by) fit: budget, timeline, service area | Friction; people may answer to "pass" |
| Offline / CRM conversions | After the lead exists | Tells bidding which leads became customers | Delay; sparse data if few leads close |
| Lower-funnel bidding goals | Bidding | Optimizes toward qualified or won leads | Needs enough volume to learn |

The key principle: **a filter changes who submits; feedback changes who Google goes looking for.** Filters work immediately but can cap volume. Feedback takes weeks to matter but improves targeting. Use both, in that order of caution: start with feedback, because it costs you no volume, then add filters where junk is still obvious.

> [!WARNING]
> Judge any quality filter on **cost per qualified lead** over a full sales cycle. Cost per lead will almost always look worse after you add friction, and that is not by itself a failure.

## Worked example: a plumber with a junk-lead problem

*Illustrative numbers.* A local service business spends $6,000 a month and gets 150 form leads at $40 each. Sales finds that 30% have bad numbers or the wrong area, and 25% of the good ones book a job.

- Good leads: 150 × 70% = 105. Booked jobs: 105 × 25% ≈ 26.
- Cost per booked job: $6,000 ÷ 26 ≈ **$231**.

They add phone verification and a required service-area question. Leads fall to 100, but now only 5% are junk.

- Good leads: 100 × 95% = 95. Booked jobs: 95 × 25% ≈ 24.
- Cost per booked job: $6,000 ÷ 24 = **$250**.

Cost per lead jumped from $40 to $60, and jobs fell slightly, so this filter was a **mild loss** in this scenario. Verification only pays if the filter also lifts the good-lead close rate (sales no longer waste time) or Smart Bidding then shifts spend to better traffic. Now add a CRM feedback loop: if bidding learns to find people who book, jobs might rise to 30 at the same spend ($200 each). The lesson is that you can't tell which scenario you're in without tracking booked jobs. For how Google judges whether your data is strong enough to learn from, see the [data strength lesson](lesson.html?l=2026-11-15-data-strength-uplift-metric).

## What others are doing

- **Aaron Young (Define Digital Academy)** teaches importing offline outcomes so Google optimizes for higher-quality leads. It's a practitioner walkthrough, not a controlled test.
- **Ed Leake with Chris Cabaniss** lay out a three-part process for better leads on Google Ads. Again practitioner opinion, not published test data.
- PPC Land's coverage of Google's CRM tools notes a beta in which CRM data appears in reporting during a **14-day trial without affecting bidding**, which is a sensible model for your own testing: see the data before you let it steer.

No public, independent study I could find quantifies the effect of SMS verification on lead quality, so any number you hear is a vendor or anecdote.

## Where the experts disagree

- **Google's framing:** you need not trade volume for quality; use verification, questions and CRM feedback together.
- **Practitioner caution:** every filter reduces volume. Many agency voices prefer keeping forms short and fixing quality through bidding feedback and negative keywords instead.
- **Evidence:** Google's post gives no numbers, and the help-page warning that volume and CPL may change suggests the effect is real but unquantified. Sales teams with a slow cycle will see the benefit late.

**Our take:** Start with CRM or offline feedback, since it costs no volume, and add phone verification only where junk is clearly a problem, testing in a separate campaign or experiment. It's the wrong move if you have too few closed deals (say, under a few dozen a month) for bidding to learn from, or if your leads mostly come by phone calls where a form filter doesn't apply.

## Watch

```youtube
ARR-wcgFC1s | Get Higher Quality Leads with Google Ads [Offline Conversion Tracking] | Aaron Young  | Google Ads | Define Digital Academy
55ZRkFrGbHA | Google Ads Tutorials: Implementation guide for enhanced conversions for leads | Google Ads
N0FlQTObaZ0 | 3-part process to get better leads on Google Ads (w/ Chris Cabaniss) | Ed Leake
```

- Aaron Young: the clearest walk-through of why outcomes, not form fills, should be your conversion signal.
- Google Ads: the official setup guide for enhanced conversions for leads, a way to connect lead data to later outcomes.
- Ed Leake: a practitioner's process view of lead quality beyond settings.

## Do this today

1. Ask sales for the last 50 leads and label each **good, junk or unknown**. Calculate the junk rate.
2. Check what your account counts as a conversion. If a bare form fill is the only goal, plan a second goal for **qualified** or **won** leads.
3. Confirm you can import outcomes (enhanced conversions for leads, or offline import) and that you capture the click ID or user data you need.
4. If junk is mostly fake numbers, set up a test with **phone verification** in a single campaign or experiment, not the whole account.
5. Add one **qualifying question** that matches how sales really screens (area, timeline, budget range).
6. Write down your decision rule first: compare **cost per qualified lead** after a full sales cycle.
7. Annotate the date of each change so you can read trends later.

## Quiz

```quiz
[
  {"q": "After adding phone verification, cost per lead rises from $40 to $60 and leads fall by a third. What should you check before calling it a failure?", "options": ["Whether the lead form looks shorter", "Cost per qualified or booked lead, and whether the close rate improved", "Whether optimization score rose", "Impression share"], "answer": 1, "why": "Friction nearly always raises cost per lead. The real test is cost per qualified or won lead over a full sales cycle."},
  {"q": "Which lever teaches Smart Bidding who to find, rather than just filtering who submits?", "options": ["A required phone-verification step", "A qualifying multiple-choice question", "Importing CRM or offline outcomes as conversions", "Making the form longer"], "answer": 2, "why": "Filters change who submits. Feedback from real outcomes changes which users the bidding model goes looking for."},
  {"q": "You close only about 8 deals a month. What's the sensible way to use offline conversion data?", "options": ["Optimize only to closed deals immediately", "Ignore it completely", "Use a higher-volume qualified-lead stage as the goal, and keep closed deals as a secondary measure", "Double your budget"], "answer": 2, "why": "Very sparse conversions give bidding too little to learn from. A mid-funnel qualified-lead signal usually has more volume while still reflecting quality."}
]
```

---

**Sources:** [Google, Ads Decoded lead gen post (Dec 16, 2026)](https://blog.google/products/ads-commerce/ads-decoded-podcast-lead-gen/) · [PPC Land, Google's answer to junk leads](https://ppc.land/googles-answer-to-junk-leads-sms-passcodes-custom-questions-and-crm-data/) · Videos by Aaron Young, Google Ads and Ed Leake on YouTube
