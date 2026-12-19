---
title: Google fixed its forwarding-number bug, but the missing calls are gone: how to audit call reporting and protect Smart Bidding
date: 2026-12-19
track: Measurement & Tracking
level: Intermediate
summary: Search Engine Roundtable reports that Google fixed a months-long bug that hid some calls from Google Ads call reporting, and the lost data can't be recovered. Learn how Google forwarding numbers work, what to check in your account, and how to keep bidding honest when call data has a hole in it.
tags: call reporting, Google forwarding number, call conversions, Google Business Profile, location assets, Smart Bidding, measurement
---

## In 30 seconds

- A bug stopped **Google forwarding numbers (GFNs)** being used for some calls from **Google Business Profile-based ads**. Those calls were missing from **call reporting**, and their conversions weren't reported. Search Engine Roundtable says it is now **fixed globally**, but the **historical data can't be recovered**.
- A **gap in call data** can quietly mislead you and **Smart Bidding**: call-heavy campaigns look worse than they were, and the algorithm learned from incomplete conversions.
- Spend an hour **checking your call conversion trend from mid-2026**, annotating the gap, and making sure your bidding has **non-call signals** to lean on. Don't trust the dip, and don't trust the recovery blindly either.

## What changed

- On **December 10, 2026**, [Search Engine Roundtable](https://seroundtable.com/google-ads-forwarding-numbers-bug-42728.html) reported that Google fixed a bug in which GFNs weren't used for certain calls from Google Business Profile-based ads. It says the bug lasted "several months" and was first reported publicly on X on July 7, 2026.
- Affected calls didn't show in the **Call Details Report**, weren't tied to the ad or keyword, and weren't counted under the **"Calls from Ads"** conversion action. The article also says **Mobile clicks-to-call** and **Get Location Details** click types showed unusually low call and conversion numbers.
- The reporter, a PPC practitioner, says Google support first told them the behavior was expected, then called it a global issue on Google's side. The article says the **history from the bug period appears unrecoverable**.
- Some problems may remain. The same article lists three open questions: whether calls use the **Call Asset number** instead of the number set in the Business Profile, whether the **Business Profile Call button** from a location extension still skips a GFN in some tests, and whether **Call Details Forwarding** data reaches advertisers' third-party call tracking tools.
- On **December 14**, Search Engine Roundtable also [reported an update to Google's call reporting help page](https://www.seroundtable.com/google-ads-manage-call-reporting-updated-42751.html), covering how long a GFN stays linked to a business and how bidding behaves if call reporting is off.

> [!NOTE]
> This is **Tier 2 reporting from one practitioner's case, plus Google's help pages**. I found no Google blog post or Ads Liaison statement about the bug. Treat the scope ("global", "fixed") as reported, not confirmed by Google.

## Why it matters

If you run calls as a lead source (home services, healthcare, legal, auto, local retail), the missing calls hit your numbers in three places:

1. **Reporting.** Cost per call and call conversion rates looked worse than reality for affected campaigns.
2. **Bidding.** The Search Engine Roundtable report says affected conversions weren't "used in the ad ranking algorithm". If your campaigns optimize toward call conversions, the system had fewer signals than your phone actually produced. That is the same trap covered in [Google says Ask Advisor will soon fix broken conversion tracking](lesson.html?l=2026-12-08-ask-advisor-broken-conversion-tracking-audit): a silent hole in tracking trains the bidder on the wrong picture.
3. **Decisions.** Anyone who cut budgets, paused campaigns or judged an agency from a mid-2026 call dip may have acted on bad data.

## The lesson: how call tracking really works, and where it can break

A **Google forwarding number** is a Google-owned phone number that stands in for your own. When it's used, Google connects the caller to your business, records details of the call (time, duration, campaign, ad group) and can count it as a conversion. It only works when **call reporting is turned on** in the account.

Per [Google's GFN help page](https://support.google.com/google-ads/answer/2382961?hl=en), calls connect for **60 days** after a user's first call, and each new call resets that window. (The Search Engine Roundtable piece describes this window as "several weeks" when quoting the updated page; use Google's own page for the number.)

Here is where measurement can break, and who can see it:

| Link in the chain | What can go wrong | How you'd spot it |
|---|---|---|
| Number shown to the user | GFN not used (this bug) | Call volume drops, "Calls from Ads" low, phone shows your normal number |
| Call reporting setting | Switched off | Call details report stops |
| Conversion action | Duration threshold too high or low | Counts don't match your phone log |
| Third-party tracking | Forwarding data not passed on | CallRail-type tool shows fewer calls than Google |
| Your phone system | Early-media phone trees | Missed calls reported, per Google's page |

The principle: **two independent counts beat one.** Your phone system or call-tracking tool is your second count. When Google's calls and your own log diverge, investigate; don't pick the one you like.

## Worked example: a plumber's call dip

*Illustrative numbers.* A plumbing company runs location-linked Search campaigns on Maximize conversions with "Calls from Ads" as the main conversion. Spend is $6,000 a month.

1. **Before the bug (April-June):** Google reports 150 calls a month. The company's phone log shows about 160 calls attributed to ads (some short or missed). Cost per call: $6,000 / 150 = **$40**.
2. **During the bug (August):** Google reports 90 calls. The phone log still shows 155. Reported cost per call: $6,000 / 90 = **$66.67**.
3. **The wrong reaction:** "Cost per call is up 67%, cut the budget by a third." That throws away roughly 155 real calls a month.
4. **The right reaction:** Compare to your own log first. 90 vs 155 means Google is **missing about 65 calls, or 42%**. Performance didn't collapse; **measurement did**.
5. **Fix forward:** annotate July-December, exclude that period from baselines, and judge the campaigns on the phone log and booked jobs for those months.

The method: **reported change ÷ independent change**. If Google's numbers fall and your own log doesn't, suspect tracking before suspecting the campaign.

## What others are doing

- **The reporter who found it.** The practitioner who raised the issue on X kept filing tickets after being told the behavior was expected, and shared Google's replies. The lesson from [Search Engine Roundtable's write-up](https://seroundtable.com/google-ads-forwarding-numbers-bug-42728.html): a **second data source** (their own phone records) is what proved the gap. It is one case, not a study.
- **Google's own guidance on off-states.** The help page update says that if call reporting is off, bidding on **Maximize conversions** needs "other non-call conversions to optimize against", while **Maximize clicks** or manual CPC can still optimize toward call clicks. That is Google's advice, not tested data.
- No independent study of how many advertisers were affected, or by how much, was found. Treat any "X% of accounts" claim as unproven.

## Where the experts disagree

- **Google's position:** per the reporter's emails, it was a global issue on Google's side, and it is now fixed. Google has not, as far as I found, published a public statement on scope.
- **What advertisers see:** the reporter still lists open tests where GFNs didn't appear for some Business Profile call paths, and third-party forwarding data. Others may see different results by country or business type.
- **Evidence gaps:** no one outside Google can say how many calls were lost, and **the lost data can't be backfilled**. Whether Smart Bidding "re-learns" quickly after a data gap is not documented in a source I could verify. For a related debate, see the [Smart Bidding learning status lesson](lesson.html?l=2026-11-21-smart-bidding-learning-status-seven-days).

**Our take:** Don't rebuild your whole strategy around a bug that's reportedly fixed, but **do** annotate the gap, compare against your own call log for the last six months, and keep a non-call conversion in the mix. This would be wrong if you have no second data source at all, in which case your first job is to set one up.

## Watch

```youtube
coDV28pV80M | Google Ads Phone Call Conversion Tracking Tutorial: Calls from Ads, Phone Clicks, & Call Duration | PPC Marketing Toolbox
J4cs7dKWp0I | How to Setup Call Extensions and Track Calls | Google Ads | Leonidas @ PPCBasic
```

- PPC Marketing Toolbox walks through the call conversion actions ("Calls from Ads", phone clicks, call duration). Use it to check your own duration setting.
- PPCBasic covers call assets and call tracking setup. Neither video covers the December bug, and I didn't verify their claims against Google's current help pages, so use them for the clicks, and the help pages for the rules.

## Do this today

1. In Google Ads, open **Goals > Conversions > Summary** and check your "Calls from Ads" and call-click actions are still **Primary** where you intend.
2. Chart **call conversions by month from May to December**. Look for a drop that starts around July and a recovery that begins in December.
3. Compare each month to your **own call log or call-tracking tool**. Calculate the gap as in the worked example.
4. Add **annotations** for the suspect period and note it in your reporting baseline. Don't compare December to the bug months.
5. Check that **call reporting is on** in account settings, and that your call conversion **duration threshold** matches how you qualify a lead.
6. If you use a third-party call tracker, confirm it still **receives forwarding data** for Business Profile-based ads.
7. Make sure at least one **non-call conversion** (form, booked appointment, [offline import](lesson.html?l=2026-11-05-offline-conversions-seven-day-rule)) is recorded, so bidding never depends on one signal.

## Quiz

```quiz
[
  {"q": "Google reports your campaign's calls fell from 150 to 90 a month, but your own phone log still shows about 155 ad-sourced calls. What is the best first conclusion?", "options": ["The campaign collapsed, so cut the budget", "Google's call reporting is probably missing calls, so investigate tracking before changing the campaign", "Your phone log is wrong because Google is always right", "Switch to Maximize clicks immediately"], "answer": 1, "why": "When an independent count stays flat while Google's falls, measurement is the likelier culprit. Confirm before making budget changes."},
  {"q": "Why did the missing calls matter beyond reporting, according to the reported bug description?", "options": ["They only changed the colour of a report", "Their conversions weren't used by ad ranking, so bidding had fewer signals", "They disabled all of your campaigns", "They increased your CPC by a fixed amount"], "answer": 1, "why": "The report says conversions from affected calls weren't reported or used in the ad ranking algorithm, so Smart Bidding was learning from incomplete data."},
  {"q": "Your campaigns use Maximize conversions with call conversions as the only goal, and you turn call reporting off. What does Google's help page say you need?", "options": ["Nothing, it optimizes anyway", "Other non-call conversions to optimize against", "A higher budget", "A new Google forwarding number each week"], "answer": 1, "why": "Without call reporting the call signals are lost, so Maximize conversions needs non-call conversions to optimize towards."}
]
```

---

**Sources:** [Search Engine Roundtable: Google Ads forwarding numbers bug (Dec 10, 2026)](https://seroundtable.com/google-ads-forwarding-numbers-bug-42728.html) · [Search Engine Roundtable: Call reporting help doc updated (Dec 14, 2026)](https://www.seroundtable.com/google-ads-manage-call-reporting-updated-42751.html) · [Google Ads Help: Google forwarding number](https://support.google.com/google-ads/answer/2382961?hl=en) · [Google Ads Help: About call reporting](https://support.google.com/google-ads/answer/2454052?hl=en) · [PPC Marketing Toolbox on YouTube](https://www.youtube.com/watch?v=coDV28pV80M) · [PPCBasic on YouTube](https://www.youtube.com/watch?v=J4cs7dKWp0I)
