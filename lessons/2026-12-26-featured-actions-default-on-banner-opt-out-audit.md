---
title: Google may be adding a Call or WhatsApp banner on top of your landing page: how to audit "featured actions" before it skews your leads
date: 2026-12-26
track: News & Updates
level: Intermediate
summary: Google's new "featured actions" beta shows a Google-hosted Call, WhatsApp or Request demo banner on your landing page when people arrive from a Search ad in the Google Search app. It is on by default for eligible campaigns. Learn what is confirmed, what Google hasn't explained, and how to decide whether to keep it or opt out.
tags: featured actions, lead generation, call conversions, WhatsApp, lead forms, Google Search app, default-on features, conversion tracking
---

## In 30 seconds

- **Featured actions (beta)** puts a **Google-hosted banner** (Call, WhatsApp or Request demo) at the top of your landing page, but only for people who tap a **Search ad inside the Google Search app**. It is **on by default** for eligible campaigns.
- Google says it brings **automatic conversion tracking with no extra tag code**, but its help page doesn't say **which conversion action records banner leads** or whether they can be **separated in reports**.
- Decide **deliberately**: check eligibility in **Admin > Account settings**, preview the banner, tag it in your CRM, and **opt out per action** if you can't measure it.

## What changed

- On December 1, 2026, [Search Engine Roundtable](https://seroundtable.com/google-ads-featured-actions-42655.html) reported a new Google Ads help document on **featured actions**. Its first wording said the feature shows "a communication bar on your website" when visitors arrive from your search ad.
- Later wording is narrower. As [PPC Land](https://ppc.land/googles-search-app-pins-its-own-contact-banner-over-advertisers-pages/) describes it, the banner appears only when someone taps an eligible ad in the **Google Search app** and the page opens in the app's own browser. Organic, direct and other-browser visits are unaffected. Google hasn't explained the wording change, so treat the later version as current.
- The banner shows one action, picked per visitor ("dynamic selection"). Per PPC Land, it carries a Google logo and a "Sponsored" label.
- **Eligibility** (as reported): at least one biddable communication conversion action (call, message or lead form), no website call tracking through the Google tag, and no opt-out.
- **Status:** beta, limited advertisers. If you don't see a "Featured actions" section in account settings, you likely aren't eligible yet.
- **Opt-out:** Admin > Account settings > Featured actions, then set each action type (Calls, WhatsApp messages, Lead forms) to Off. Per PPC Land, there is no campaign-level switch described.
- **Cost:** PPC Land reports no extra fee for banner taps. You pay for the original ad click.

## Why it matters

This is a **default-on change to your landing page experience** that you didn't design. For a lead-gen account it could add contacts. It can also add a **second path to convert** that bypasses your form, your qualifying questions and your tracking.

Who is affected: mostly service and lead-gen advertisers with call, message or lead form conversions, whose traffic includes the Google Search app on mobile. Ecommerce accounts without communication conversions probably won't see the section.

The real risk isn't the banner. It's **measurement drift**: leads arrive that your CRM can't attribute, Smart Bidding learns from conversions you can't audit, and your sales team gets contacts without the qualifying answers your form collects. Our [lead quality lesson](lesson.html?l=2026-12-20-lead-quality-sms-passcodes-custom-questions-crm) covered why that trade-off matters.

> [!WARNING]
> Google's help page, as summarized by PPC Land, doesn't say how banner leads are screened for spam or fake contacts, and doesn't say whether a visitor who taps the banner and also submits your form is counted twice. Until you've seen it in your own data, assume both are possible.

## The lesson: every extra conversion path needs an owner

From first principles: Smart Bidding optimises toward whatever you count as a conversion. Anything that adds a **new way to convert** changes what the system learns, even if your landing page is untouched. Before accepting any new path, ask three questions:

| Question | Why it matters | Featured actions: what we know |
|---|---|---|
| Can I **see** it separately? | Without a segment you can't judge quality | Not stated on Google's page |
| Can I **qualify** it? | Banner contacts skip your form questions | Banner leads skip your form by design |
| Can I **switch it off** per campaign? | Lets you test one campaign at a time | Account-level, per action type only |

If the answer to the first two is "no", the safe default is to hold it off until you can run a clean test. Compare this with the call reporting hole in our [forwarding number lesson](lesson.html?l=2026-12-19-google-forwarding-number-bug-call-reporting-audit): in both cases the risk is conversions you can't audit.

## Worked example: a plumber's lead-gen account

*Illustrative numbers.* A plumber spends $6,000 a month and reports 120 conversions (form leads and calls), so a reported CPA of $50.

1. After featured actions turns on, reported conversions rise to 150. CPA falls to $6,000 / 150 = **$40**.
2. The CRM shows 60 of the original 120 became booked jobs (50%). Of the 30 extra, only 6 booked (20%).
3. Booked jobs rose from 60 to 66. Cost per booked job: before $6,000 / 60 = **$100**; after $6,000 / 66 = **$91**.

Looks fine, until you notice the extra 30 contacts cost the sales team call-back time. And if banner leads were also **duplicates** of form fills (say 10 of the 30), the true extra is 20, the rise in booked jobs is smaller, and Smart Bidding is being rewarded for contacts that would have happened anyway.

The lesson isn't that the feature is good or bad. It's that **the reported CPA moved before anyone knew whether the business moved**. Judge by booked jobs, not conversion count.

## What others are doing

- **Early reporting, not tests.** At the time of writing, the sources we found (Search Engine Roundtable and PPC Land) describe the feature and raise questions. We found no published test with numbers, and Google's page offers no uplift figures or case studies.
- **Practitioner caution.** PPC Land cites commentary about the pattern of on-by-default features that need an opt-out. That's opinion, not data.
- **What a sensible test looks like:** since the control is account-level, a clean split is hard. The practical approach is a before/after comparison on **CRM-qualified leads** with a defined window, noting that seasonality (especially around the holidays) will blur it.

## Where the experts disagree

- **Google's position:** the banner keeps contact options visible, tracks leads without tag code and helps bidding optimisation (per PPC Land's summary of the help page). No evidence offered.
- **The sceptic's position:** it inserts a Google-controlled element on your page by default, adds a lead source you must reconcile, and gives limited control.
- **Where evidence is thin:** everything performance-related. There is no independent test yet, the beta is limited, and the help wording has already changed once.

**Our take:** If you run lead gen and can tag leads by source in your CRM, let it run for two to three weeks on a clear baseline and judge by qualified leads. If you can't separate banner leads or you have a spam problem, switch each action off until Google documents reporting. This would be wrong for a business where any extra call is valuable, such as a low-volume emergency service.

## Watch

```youtube
id2JkxRtR1U | Google Ads Tutorials: Intro to enhanced conversions for leads | Google Ads
ARR-wcgFC1s | Get Higher Quality Leads with Google Ads [Offline Conversion Tracking] | Aaron Young  | Google Ads | Define Digital Academy
r3rv1qugGYw | Google Ads Conversion Tracking Tutorial For 2026 - Surfside PPC Podcast Episode 31 | Surfside PPC
```

- **Google Ads:** the official intro to feeding CRM outcomes back, which is how you'd judge banner leads by quality instead of count.
- **Aaron Young:** a practitioner view on optimising for lead quality with offline conversion tracking.
- **Surfside PPC:** a 2026 refresher on conversion tracking set-up, useful for checking what you count as a conversion.

## Do this today

1. Open **Admin > Account settings** and look for **Featured actions**. Note whether it appears and what is switched on.
2. If it appears, use the **mobile preview** to see what visitors will see.
3. List your **primary conversion actions** (calls, messages, lead forms) and confirm which are set to bid on.
4. Ask your sales team to tag a **source** on new contacts (form, call, WhatsApp, other) from today.
5. Write down your **baseline**: last 4 weeks of qualified leads and cost per qualified lead.
6. Decide: keep on with a review date, or turn each action **Off**. Put the date in your calendar.

## Quiz

```quiz
[
  {"q": "Reported conversions rise 25% after featured actions turns on, and CPA drops. What should you check first?", "options": ["Raise budgets immediately", "Whether qualified leads or booked jobs rose too, and whether any banner leads duplicate form fills", "Whether the banner colour matches your brand", "Nothing, lower CPA is always good"], "answer": 1, "why": "Reported conversions can move without the business moving. Judge by CRM-qualified outcomes and check for double counting."},
  {"q": "Which advertiser is most likely to be eligible for featured actions?", "options": ["An ecommerce store with only purchase conversions", "A service business with a biddable call or lead form conversion and no Google-tag call tracking", "Any account with a Display campaign", "Only accounts using manual CPC"], "answer": 1, "why": "As reported, eligibility needs at least one biddable communication conversion action and no website call tracking via the Google tag."},
  {"q": "Your account-level opt-out exists but no campaign-level switch. How can you still evaluate it?", "options": ["You can't evaluate it", "Compare a defined before and after window on CRM-qualified leads, tagged by source, noting seasonality", "Turn it on in one campaign only", "Rely on Google's reported uplift"], "answer": 1, "why": "With only an account-level control, a before/after comparison on qualified outcomes is the practical option, with seasonality caveats."}
]
```

---

**Sources:** [Search Engine Roundtable, Dec 1 2026](https://seroundtable.com/google-ads-featured-actions-42655.html) · [PPC Land](https://ppc.land/googles-search-app-pins-its-own-contact-banner-over-advertisers-pages/). Google's own help page wasn't fetched directly; claims about it are as reported by these outlets.
