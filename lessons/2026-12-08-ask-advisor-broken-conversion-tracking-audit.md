---
title: Google says Ask Advisor will soon fix broken conversion tracking: run this tracking audit yourself first
date: 2026-12-08
track: Measurement & Tracking
level: Intermediate
summary: Google has announced that Ask Advisor in Google Ads will soon detect and help fix broken conversion tracking. It isn't live yet, so learn what Google's existing Tag Diagnostics and status checks already cover, and how to audit your tracking in under an hour before any AI touches your tags.
tags: Ask Advisor, conversion tracking, Tag Diagnostics, Google tag, Tag Assistant, Smart Bidding, audit
---

## In 30 seconds

- Google's Ads account has announced that **Ask Advisor** will "soon" **detect and troubleshoot broken conversion tracking**, reportedly by scanning your store, running a test checkout and fixing tags **after you approve**. It is **announced, not rolled out**.
- You don't have to wait. Google already ships **Tag Diagnostics** and **conversion status checks** that flag **missing tags, duplicate transaction IDs, consent problems and tags that stopped sending data**.
- **Smart Bidding learns from your conversion data**, so a silent tracking break quietly trains it on the wrong thing. Audit now, and treat any future AI fix as something to **review, not trust blindly**.

## What changed

- On December 7, 2026, PPC News Feed reported that Google announced Ask Advisor in Google Ads will "soon" [detect and troubleshoot broken conversion tracking](https://ppcnewsfeed.com/ppc-news/2026-12/ask-advisor-in-google-ads-to-spot-and-fix-broken-tags/). The report says it would scan your store, capture test checkout details and fix tags once you approve the changes.
- The same report lists other planned Ask Advisor abilities: adjusting budgets, locations and rules, suggesting creative changes, and building Performance Max and Demand Gen campaigns from a prompt.
- **What is not confirmed:** the source cites Google's announcement only as a social post, not a Help Center page. Timing, regional availability, account eligibility, accuracy, and what data a "test checkout" captures are all unstated. Treat this as **reported but not yet documented by Google**.
- What *is* documented today: Google's help pages for [Tag Diagnostics](https://support.google.com/google-ads/answer/14681508) and [troubleshooting your conversion tracking status](https://support.google.com/google-ads/answer/12674892).

## Why it matters

Every advertiser using Smart Bidding depends on conversion data. If tracking breaks, nothing crashes. Reports just get quieter or noisier, and bids drift. Small accounts, which often have no analyst, are the ones that benefit most from an automatic check. They are also the ones least able to spot a wrong fix.

An assistant that edits tags on a live store is powerful and risky. A bad "fix" could double-count purchases or fire on the wrong page. So the skill to build now is **knowing what healthy tracking looks like**, whoever or whatever repairs it.

## The lesson: tracking health in three layers

Think of tracking as three layers. A failure in any one looks like "conversions dropped," but the cause and fix differ.

| Layer | Question | Where to look | Typical failure |
|---|---|---|---|
| **1. Is the tag there and sending?** | Does the Google tag load on every page, and does the conversion event fire? | Tag Diagnostics, Tag Assistant, conversion status column | Tag removed in a site release, conversion linker missing in Tag Manager, a stopped data flow |
| **2. Is the data right?** | Are counts, values and IDs correct? | Tag Diagnostics (transaction IDs), a test order, your own order data | Duplicate or malformed transaction IDs, overcounting, wrong value |
| **3. Is the data usable?** | Does Google receive consent signals and enough matching data? | Consent diagnostics, enhanced conversions status, primary vs secondary settings | Consent mode not working, action set to Secondary so bidding ignores it |

What Google documents for each:

- **Layer 1.** [Tag Diagnostics](https://support.google.com/google-ads/answer/14681508) rates your tag **Excellent, Good, Needs attention, Urgent** or **No recent data**. It lists a tag that stopped sending data (Urgent after 48 hours), missing conversion linker tags, and untagged pages or landing pages.
- **Layer 2.** The same page lists duplicated or malformed **transaction IDs** and conversions that look overcounted because IDs don't match.
- **Layer 3.** It also checks whether EEA data carries consent, whether consent mode v2 is in use, and whether consent rates look abnormally low. Google's [status troubleshooting page](https://support.google.com/google-ads/answer/12674892) adds that an action must be **Primary** to count toward bidding, and that reporting can lag 3 to 24 hours.

The Google status page also says that an action marked **Misconfigured** usually means it was created automatically and can't map to a Tag Manager conversion tag. The fix is to create a manual action and use its Conversion ID and Label.

> [!NOTE]
> Google attributes conversions to the **click date**, and data-driven attribution gives **fractional** conversions. A mismatch with your shop's order count is not automatically a bug. A gap that **changes suddenly** is.

## Worked example: a quiet break after a site release

*Illustrative numbers.* A store averages **40 purchases a week** with a **tCPA of $25** on about **$1,000 weekly spend**. A site update on Monday moves the confirmation page to a new URL. The conversion trigger still points at the old one.

1. **Week 1 reported:** 8 purchases (the tag fires only on a legacy path). Reported CPA: $1,000 / 8 = **$125**. Real orders in the shop: still about 40.
2. **What Smart Bidding sees:** CPA is five times target, so it bids down on the signals associated with the *few* conversions it can see.
3. **Real result:** impressions and spend drop, true orders fall maybe 20 to 30 percent from lost reach, and you blame seasonality.
4. **Detection:** compare Google Ads conversions with shop orders by day. A sudden drop on the release day is a signature. Tag Diagnostics may show the Google tag as healthy because the **tag** is fine, while the **trigger** is wrong. So diagnostics help, but they don't replace a test order.

The lesson: automated checks find *tag* problems well. A *business logic* error like a wrong trigger needs a human comparison against real orders. Compare also with the practice in [Steer Smart Bidding with the values you send](lesson.html?l=2026-11-26-dynamic-conversion-values-steer-smart-bidding): bidding is only as good as the numbers you give it.

## What others are doing

- **Google's own tooling.** Google's [Tag Diagnostics video](https://www.youtube.com/watch?v=n8DwslRFHdo) (Google Analytics channel) demonstrates the same panel described above across Google Ads, GA4 and Tag Manager. This is vendor documentation, so it shows what the tool flags, not how often it is right.
- **Practitioner troubleshooting walk-throughs.** Independent creators publish step-by-step fixes for inactive conversions and Tag Manager setups, for example the [Anand Iyer walkthrough](https://www.youtube.com/watch?v=t49LHPSuDUg). Treat them as procedures, not evidence of results: none of these videos publish sample sizes.
- **Microsoft moved first on a similar idea.** PPC News Feed notes that Microsoft introduced a tag-diagnosis feature in its Copilot assistant earlier in December, which suggests vendors are converging on assistants as the interface for tracking checks. That is the report's claim, and I haven't verified Microsoft's own documentation.

## Where the experts disagree

- **Google's pitch:** an assistant that diagnoses and fixes tags lowers the barrier for small advertisers who otherwise run on bad data.
- **The cautious view:** a tool with permission to change your tags on a live store raises real questions the announcement doesn't answer. How is a test checkout run, does it create real orders, and who is accountable for a wrong fix? These are reasonable questions, but nothing published answers them yet, so this is a concern and not a finding.
- **The practitioner baseline:** experienced trackers already rely on Tag Assistant, a test order and a day-by-day reconciliation against shop data. They see diagnostics as a smoke alarm, not a fire inspection.
- **Evidence gap:** there is **no independent data** yet on how accurate Ask Advisor's diagnoses or fixes are, because the feature hasn't launched.

**Our take:** Use Google's existing diagnostics today and treat Ask Advisor, when it arrives, as a **suggestion engine with approval**: read every change, test one order afterwards, and keep a note of what changed. This advice would be wrong if the feature turns out to be limited to read-only checks, in which case the risk is lower.

## Watch

```youtube
n8DwslRFHdo | How to use Google Tag Diagnostics to find and fix tagging issues | Google Analytics
t49LHPSuDUg | Google Ads Inactive Conversions: Diagnose & Fix Tracking Errors | Anand Iyer
emEnAeBOyQs | Google Ads Conversion Tracking with Tag Manager in 2026 | Max Conversion
```

- **Tag Diagnostics (Google Analytics):** the official tour of the panel this lesson relies on. Watch it to see the status levels in the real interface.
- **Inactive Conversions (Anand Iyer):** a practitioner's approach to isolating a failing action instead of changing things at random.
- **Conversion tracking with Tag Manager (Max Conversion):** a 2026 setup walkthrough, useful for the Tag Manager checks (linker, triggers). Verify settings against Google's help pages, as these are individual creators.

## Do this today

1. Open your Google tag settings and select **View diagnostics** in **Tag quality**. Note the status and fix anything marked **Urgent** first.
2. In Goals > Conversions > Summary, check every action's status. Resolve **Inactive**, **Unverified**, **Needs attention** or **Misconfigured** using Google's [status guide](https://support.google.com/google-ads/answer/12674892).
3. Confirm your key purchase or lead action is set to **Primary**.
4. Place a **test order or lead**, and check it appears (allow up to 24 hours for reporting).
5. Compare Google Ads conversions with real orders for the **last 30 days, by day**. Look for a sudden step change.
6. Check **transaction IDs** are unique and are not email addresses.
7. Write down a **tracking change log** (date, change, who). It will help when an assistant or a developer edits tags.

## Quiz

```quiz
[
  {"q": "Tag Diagnostics shows your Google tag as healthy, but Ads conversions dropped 80% the day after a site release, while shop orders held steady. What is the most likely cause?", "options": ["Smart Bidding is in a learning period", "A conversion trigger still points at an old confirmation page, so the tag is fine but the event doesn't fire", "Google has switched to fractional conversions", "The campaign budget is too high"], "answer": 1, "why": "Diagnostics check the tag itself. A wrong trigger is a business logic error, and you find it by comparing Ads conversions with real orders and running a test order."},
  {"q": "Ask Advisor is reported to fix tags after you approve. What is the sensible way to treat it once it launches?", "options": ["Approve every suggestion because it comes from Google", "Ignore it and never use diagnostics", "Review each change, run a test order afterwards and log what changed", "Turn off conversion tracking until the feature is documented"], "answer": 2, "why": "Approval is a control, not a guarantee. A wrong fix could double-count or miss conversions, and bidding learns from the result."},
  {"q": "Your tCPA campaign reports 8 purchases and a CPA of $125 on $1,000 spend, but your shop shows about 40 orders in the same week. What does the real CPA look like and what should you fix first?", "options": ["About $25; fix the tracking before touching bids", "About $125; lower the budget", "About $5; raise the tCPA", "It can't be known; wait a month"], "answer": 0, "why": "$1,000 / 40 orders is about $25. The $125 figure comes from missing conversions, so repair tracking first and avoid bid changes based on the wrong numbers. (Illustrative numbers.)"}
]
```

---

**Sources:** [PPC News Feed: Ask Advisor to spot and fix broken tags (Dec 7, 2026)](https://ppcnewsfeed.com/ppc-news/2026-12/ask-advisor-in-google-ads-to-spot-and-fix-broken-tags/) · [Google Ads Help: Troubleshoot tag issues with Tag Diagnostics](https://support.google.com/google-ads/answer/14681508) · [Google Ads Help: Troubleshoot your conversion tracking status](https://support.google.com/google-ads/answer/12674892) · [Search Engine Roundtable daily recap, Dec 7, 2026](https://www.seroundtable.com/recap-12-07-2026-42698.html) · Videos linked above.
