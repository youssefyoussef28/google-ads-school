---
title: Snooze Google Ads recommendations for 7 days to 6 months: a recommendations triage routine that ignores the score
date: 2026-12-09
track: Fundamentals
level: Beginner
summary: Advertisers are reporting a new menu that lets you dismiss one recommendation, or all current and future ones, for a period you choose. Google hasn't announced it. Learn what optimization score really measures, and a 20-minute monthly triage routine that keeps useful suggestions and ignores the noise.
tags: recommendations, optimization score, dismiss recommendations, account management, auto-apply, Smart Bidding
---

## In 30 seconds

- Practitioners **reported on December 7** a new dismiss menu: choose **"This recommendation"** or **"All current and future recommendations for this account,"** and a duration of **7 days, 30 days, 60 days, 6 months or a custom date**. **Google has not announced it**, and its help page still says 30 or 60 days.
- **Optimization score is not Quality Score** and is not a performance result. It estimates how many available recommendations you have applied, so a low score is not a sign of a bad account.
- Don't chase 100%. Run a **short monthly triage**: apply what matches your goals, **test** bid and budget suggestions, and snooze the rest on purpose.

## What changed

- On **December 7, 2026** Jordan Fry posted screenshots of a new dismiss menu on X. Search Engine Roundtable [reported it on December 8](https://www.seroundtable.com/google-ads-dismiss-recommendations-time-period-42708.html), using screenshots from Fry and Jason Duke. PPC Land [wrote up the details](https://ppc.land/google-ads-lets-advertisers-snooze-recommendations-until-a-date-they-pick/).
- The reported scope choices are a single recommendation, or "all current and future recommendations for this account." Per PPC Land, the account-wide option doesn't dismiss every recommendation type in one move.
- The reported durations are 7 days, 30 days, 60 days, 6 months, or a date you pick.
- **Status: reported, not confirmed.** Google's [Apply or dismiss recommendations](https://support.google.com/google-ads/answer/10169817?hl=en) page still says dismissals last 30 or 60 days depending on the reason. PPC Land also notes that the Google Ads API dismiss operation (v26.2) has no duration or scope field. It's unclear which accounts, recommendation types and languages see the menu.

## Why it matters

Recommendations are Google's suggestions, and they're written by a system that also benefits when you spend more. That doesn't make them wrong, but it means you should decide, not obey. Until now, a dismissed card could come back after 30 or 60 days and nag you again. A longer, chosen snooze is a way to say "I've considered this, ask me again in six months."

It also matters for agencies and in-house teams with a score target. If a client or boss asks "why is the score 62%?", you need a real answer. Google's own [optimization score page](https://support.google.com/google-ads/answer/9061546?hl=en) says the score is calculated in real time from your account's statistics, settings and status, the estimated impact of available recommendations and your recent recommendation history. It also says plainly that optimization score "is not used by your Quality Score."

## The lesson: a recommendation is a hypothesis, not a task

Every recommendation says: "if you change X, you'll probably get Y." Your job is to decide whether Y is something you want. Triage them into four buckets.

| Bucket | Examples | What to do |
|---|---|---|
| **Matches your goal, low risk** | Fix a disapproved or missing asset, add a missing sitelink, repair a conversion setup issue | Apply, then check Change history |
| **Changes spend or bidding** | Raise budget, switch bid strategy, change target | **Don't apply blindly.** Google lets you "Save as experiment" for bid and budget suggestions, so test it |
| **Changes who sees your ads** | Add broad match, expand audiences, new keywords | Read the details. Apply only if your search terms and negatives are under control |
| **Doesn't fit your business** | Generic keyword ideas, tools you don't use | Dismiss, and snooze for as long as the new menu allows |

Two mechanics from Google's help page are worth knowing. Dismissing at **campaign level** hides all recommendations of that type for that campaign only, while dismissing at **account level** hides that recommendation across all campaigns until the waiting period ends. And applied changes appear in **Change history**, where you can undo within 30 days, but a **partial application can't be undone**.

> [!WARNING]
> Auto-apply is a separate setting. If it's on, Google can make changes without you approving each one. Check which types are enabled before you rely on any triage routine. The help page here doesn't explain auto-apply, so read Google's "Manage auto-apply recommendations" page.

## Worked example: a monthly 20-minute triage

*Illustrative numbers.* A store spends $6,000 a month on Search and Performance Max, with a score of 71% and 14 open recommendations.

1. **Sort by campaign type, not by score impact (3 min).** 5 are about bidding or budget, 4 are keywords or match types, 3 are assets, 2 are new features.
2. **Apply the assets that are accurate (5 min).** Two sitelinks and a missing image are fine. Score goes up a few points. Nothing about spend changed.
3. **Experiment on the bid suggestion (5 min).** The "raise your budget" card claims more conversions. Instead of applying it to a $200/day campaign, use "Save as experiment" with a 15% budget increase. Judge it after enough conversions, on cost per conversion, not on Google's forecast.
4. **Snooze the rest on purpose (5 min).** Five keyword cards suggest broad match, but you have only a 3-week-old negative list. Snooze 30 days, calendar a review. Two feature cards don't apply to your business: pick the longest snooze.
5. **Write one line in your notes (2 min):** what you applied, tested and ignored, and why.

Final score: perhaps 78%. That's fine. Nothing in the score tells you profit went up, and the experiment is the only step that produces evidence.

## What others are doing

- **Search Engine Land** has a video titled [Google Ads Recommendations: The Truth, The Myths, The Warnings](https://www.youtube.com/watch?v=TQoMja36CdM). By its title it takes a "myths and warnings" view of the tab.
- **Grow My Ads** publishes [Why I Dismiss 90% of Google Ads Recommendations](https://www.youtube.com/watch?v=MXcG4gIcvRo), a view from an educator who treats most suggestions as noise.
- **Web Eminence** takes the balanced angle in [APPLY or DISMISS?](https://www.youtube.com/watch?v=YrtdpjU0XHU): judge each card on its merits.

Caveat: these are opinions, and I haven't verified their specific claims against account data. Some videos on this topic are several years old, and the recommendations system changes often. Treat them as arguments to weigh, not as tests.

## Where the experts disagree

- **Google's position:** the score "estimates how well your account is set up" and regularly applying recommendations "can help improve campaign performance." Dismissing irrelevant ones is expected.
- **Skeptical practitioners:** many say the tab leans toward spending more, so they dismiss most cards and keep the useful minority. That is what the Grow My Ads title implies, though "90%" is that creator's own figure, not a measured benchmark.
- **Middle ground:** judge each card against your goal, and test the ones that change money.
- **Evidence gap:** I found no independent, published test with sample sizes showing that applying everything raises or lowers profit. Google's own claims aren't a neutral measurement either. Also, the new snooze menu isn't confirmed, so don't build a process around it yet.

**Our take:** ignore the number, keep a short routine, and always test bid and budget suggestions with an experiment. If you run a new account with little data or a tracking problem, take the "fix setup" recommendations more seriously, because they matter most when the basics are broken. Pair this with a tracking audit like [the one we ran yesterday](lesson.html?l=2026-12-08-ask-advisor-broken-conversion-tracking-audit).

## Watch

```youtube
MXcG4gIcvRo | Why I Dismiss 90% of Google Ads Recommendations | Grow My Ads
TQoMja36CdM | Google Ads Recommendations: The Truth, The Myths, The Warnings | Search Engine Land
YrtdpjU0XHU | APPLY or DISMISS? - Google Ads Recommendations. Love 'em or Hate 'em? | Ryan @ Web Eminence
```

- **Grow My Ads:** the "dismiss most" argument, a useful contrast to the middle path in this lesson.
- **Search Engine Land:** an industry-press take, good for the risks and myths.
- **Web Eminence:** a balanced take on judging each card. Check the publish date, as the interface changes.

## Do this today

1. Open **Recommendations** and note your score and the number of open cards.
2. Check **auto-apply** and turn off any type you didn't choose on purpose.
3. Sort the cards into the four buckets above.
4. Apply two or three accurate, low-risk asset or setup fixes, then look at Change history.
5. Pick one bid or budget card and use **Save as experiment** instead of applying it.
6. Dismiss the cards that don't fit your business. If your account shows the new duration menu, choose a longer snooze and note the date.
7. Put a monthly 20-minute review on your calendar.

## Quiz

```quiz
[
  {"q": "A client's optimization score is 58%, but cost per conversion has fallen 20% over three months. What is the best conclusion?", "options": ["The account is failing, so apply everything", "The score isn't a performance result, so judge the account on conversions and profit", "The score proves Quality Score is poor", "Dismiss all recommendations forever"], "answer": 1, "why": "Google says the score estimates how well the account is set up and is not used by Quality Score. Results come from conversions and profit."},
  {"q": "A card suggests raising a campaign's daily budget by 40%. What is the most careful way to act?", "options": ["Apply it to every campaign with Apply all", "Dismiss it permanently", "Use 'Save as experiment' to test the budget change against the original", "Wait for the score to hit 100%"], "answer": 2, "why": "Google's help page offers Save as experiment for bid and budget suggestions, so you can see the effect before committing spend."},
  {"q": "You read that a menu to dismiss recommendations for 6 months is appearing. Which statement is accurate today?", "options": ["Google confirmed it in its help page", "It is reported by practitioners; Google's page still says 30 or 60 days", "It is available through the API as a duration field", "It dismisses every recommendation type account-wide at once"], "answer": 1, "why": "The reports come from Search Engine Roundtable and PPC Land; Google has made no announcement, and the API dismiss operation has no duration field as of v26.2."}
]
```

---

**Sources:** [Search Engine Roundtable: Google Ads Lets You Dismiss All Recommendations For Time Period](https://www.seroundtable.com/google-ads-dismiss-recommendations-time-period-42708.html) · [PPC Land: Google Ads lets advertisers snooze recommendations until a date they pick](https://ppc.land/google-ads-lets-advertisers-snooze-recommendations-until-a-date-they-pick/) · [Google Ads Help: Apply or dismiss recommendations](https://support.google.com/google-ads/answer/10169817?hl=en) · [Google Ads Help: About optimization score](https://support.google.com/google-ads/answer/9061546?hl=en) · [Grow My Ads video](https://www.youtube.com/watch?v=MXcG4gIcvRo) · [Search Engine Land video](https://www.youtube.com/watch?v=TQoMja36CdM) · [Web Eminence video](https://www.youtube.com/watch?v=YrtdpjU0XHU)
