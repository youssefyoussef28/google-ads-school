---
title: Demand Gen's Display opt-out now lives only at the ad group: how to audit your channel controls this week
date: 2026-12-06
track: Audiences & AI
level: Intermediate
summary: From the week of December 1, 2026, the Google Ads API no longer lets you switch Display off for a Demand Gen campaign at campaign level. Learn what changed, how channel controls and strategies work, and how to audit every ad group so your budget goes where you intend.
tags: Demand Gen, Display Network, channel controls, Google Ads API, ad groups, placements
---

## In 30 seconds

- From the **week of December 1, 2026**, Demand Gen's Display setting is controlled **only at the ad group level** through channel controls. The campaign-level opt-out in the Google Ads API **is removed** and returns an error if you send it.
- Google says **serving does not change**: existing campaigns that were opted out are backfilled so they keep behaving the same. But some ad groups are **rewritten or paused** in the process, so it is worth a look.
- Spend ten minutes **auditing the Channels panel of every Demand Gen ad group**. The setting that decides whether you pay for Display inventory is now the one on each ad group.

## What changed

- On the Google Ads Developer Blog, Google announced [Display targeting changes in Demand Gen campaigns starting the week of December 1, 2026](https://developers.google.com/ads/blog/posts/2026/11/display-targeting-changes-in-demand-gen). The campaign-level field `network_settings.target_content_network` now defaults to `true` for new campaigns.
- Trying to set it to `false` on create or update returns an `OPERATION_NOT_PERMITTED_FOR_CONTEXT` error. In Google's words, you can no longer disable Display targeting for Demand Gen at the campaign level.
- Display is now managed per ad group, through `channel_controls.selected_channels.display` or a `channel_strategy`. To opt out in one step, Google suggests `ALL_OWNED_AND_OPERATED_CHANNELS`.
- Existing campaigns that had Display switched **off** at campaign level are **backfilled**. Per Google's post: the campaign flag becomes `true`; ad groups already opted out need no change; ad groups on `ALL_CHANNELS` move to `ALL_OWNED_AND_OPERATED_CHANNELS`; ad groups that mix Display with other channels get Display set to `false`; and **Display-only ad groups are paused**, because an ad group must target at least one channel.
- Google says default serving behavior is the same and that none of the backfilled campaigns will change how they serve. [PPC Land's report](https://ppc.land/google-moves-demand-gen-display-opt-out-to-ad-groups-from-december-1/) adds that people who only use the Google Ads interface should see no change.

> [!NOTE]
> Display image ads in Demand Gen are not new. Google's [help page on Display Network integration with Demand Gen](https://support.google.com/google-ads/answer/15890515) says the ad group "Channels" panel (with a "Google Display Network" checkbox) has been available since March 2025. What is new is that the campaign-level override is gone.

## Why it matters

- **API users, scripts and agencies' tools** that still send the campaign-level `false` value will get errors. Tools that read the campaign field to judge Display exposure will now show every Demand Gen campaign as Display-enabled, which is misleading.
- **Everyone else** is mainly affected by the backfill. A paused Display-only ad group or a rewritten channel strategy is easy to miss in a busy December. PPC Land notes it is unclear whether advertisers get notified when an ad group is paused.
- Display inventory usually behaves differently from YouTube, Discover and Gmail. Google's own help page calls out reporting that segments video ads on "Google Display Network", so you can see it, but only if you look.

## The lesson: channel controls decide where your money goes

Demand Gen can serve across **YouTube, Discover, Gmail, Google Display Network and Google Maps**. You steer that with two things at ad group level:

| Setting | What it does | When to use it |
|---|---|---|
| **All channels** (`ALL_CHANNELS`) | Includes Display along with the owned and operated channels | You want maximum reach and are happy to let Google allocate |
| **All owned and operated channels** | YouTube, Discover, Gmail, Maps, no Display | Simple opt-out of Display |
| **Selected channels** | You tick the exact channels | You want a specific mix, for example YouTube only |

Because the control now sits on the ad group, you can run **different channel mixes in the same campaign**. Google's help page describes splitting image and video ads into separate ad groups: tick Display on the video ad group and leave it off the image ad group (or the reverse), so you can read each separately. Thinking this way is the same discipline as [testing one audience change at a time](lesson.html?l=2026-11-30-limit-audience-reach-optimized-targeting): isolate the variable so you can learn from it.

The practical risk is a mismatch between what you **think** a campaign does and what its ad groups do. With the campaign switch gone, the ad group is the only truth.

## Worked example: a retailer's three-ad-group audit

*Illustrative numbers.* A retailer runs one Demand Gen campaign with a US$150 daily budget and three ad groups: Video, Images and Carousel. Last quarter the team opted the campaign out of Display at campaign level because Display placements looked weak.

1. **Open each ad group's Channels panel.** Suppose Video is on "All owned and operated", Images is on "All channels" and Carousel is on "All channels". Under the old setup the campaign opt-out hid this, because it overrode the ad groups.
2. **Check Google's backfill.** Per Google's rules, `ALL_CHANNELS` ad groups in an opted-out campaign are moved to owned and operated channels. So in a backfilled campaign, Images and Carousel should now show owned and operated. Confirm that they do.
3. **Look for pauses.** If a Display-only ad group existed, it will be paused. Say none do.
4. **Decide on purpose.** The team wants a clean test, so it sets Images to **Display on** and Carousel to **Display off**, keeping everything else equal.
5. **Do the budget maths.** If Google spreads $150 evenly, each ad group gets about $50 a day. Over a 28-day test that is roughly $1,400 per ad group, so with a $30 cost per conversion each would produce about 47 conversions: enough to see a big gap, not a small one. Don't call it early.

The point is not the exact numbers. It is that the audit takes minutes and turns an inherited setting into a decision.

## What others are doing

- **Google's own guidance.** Google recommends auditing existing ad groups with a query from its [developer post](https://developers.google.com/ads/blog/posts/2026/11/display-targeting-changes-in-demand-gen). PPC Land points out that the published sample lists six channels while the guide lists seven (it leaves out Google Maps), and that the audit query as printed is missing a comma after `ad_group.status`, so it will not run unchanged. Treat the sample as a starting point.
- **Practitioner videos.** Aaron Young's walkthrough covers when Demand Gen fits an account and how to set it up (see the Watch section). Check upload dates and your own interface, since the controls have moved several times since 2025.
- **Caveat on evidence.** Google's help page cites a +16% conversion lift from adding Display, based on its own internal US data for 2023 to 2024. That is a vendor number and not independently verified.

## Where the experts disagree

- **Google's position:** more inventory gives the system more ways to find converters, and the help page cites that internal +16% figure. Keeping Display on by default is consistent with this.
- **Cautious practitioners** often treat Display as lower-intent inventory and prefer to switch it off, at least until YouTube, Discover and Gmail performance is understood. This is a common view, not a measured one, and I have no independent test with numbers to cite.
- **Where evidence is thin:** nobody outside Google has published a rigorous, large-sample comparison of Demand Gen with and without Display. Your own split test is better evidence than anyone's opinion, including ours.

**Our take:** Don't leave Display on or off by inertia. For a new campaign with a modest budget, start with owned and operated channels, then add Display in a separate ad group once you have a baseline. It would be wrong if you need cheap volume and your conversion tracking is solid enough to catch poor-quality traffic.

## Watch

```youtube
CkF-Hh_6yPE | When & How to Use Demand Gen in 2026 (Step by Step Tutorial) | Aaron Young - Define Digital Academy
_JpwsNddikY | Google rolls out "Channels" feature in Demand Gen campaigns #digitaldoorway #demandgen | Digital Doorway
```

- **Aaron Young:** a practitioner's setup walkthrough that helps you see where channel choices fit in the whole campaign.
- **Digital Doorway:** a short clip on the Channels feature that arrived in 2025. It shows the control that now decides everything. Check the interface against your account, as labels may differ.

## Do this today

1. Open every Demand Gen campaign and, for **each ad group**, open the **Channels** panel. Write down what is selected.
2. Look for **paused ad groups** you did not pause, especially ones that targeted Display only.
3. Decide per ad group whether Display should be on. If unsure, turn it off for the main ad group and test it separately.
4. Segment results by network where reporting allows, so you can see Display separately.
5. If you or your agency use scripts or API tools, search the code for `target_content_network` and move the logic to ad group channel controls.
6. If a tool reports Display exposure from the campaign field, stop trusting that report.

## Quiz

```quiz
[
  {"q": "After the December 2026 change, where do you control whether a Demand Gen campaign serves on the Display Network?", "options": ["Only at campaign level", "Only at ad group level, through channel controls", "In the account's billing settings", "It cannot be controlled any more"], "answer": 1, "why": "Google removed the campaign-level API opt-out; Display targeting is managed by each ad group's channel controls or channel strategy."},
  {"q": "A campaign was previously opted out of Display, and one ad group targeted Display only. What does Google say happens in the backfill?", "options": ["The ad group is deleted", "The ad group is paused", "The ad group switches to YouTube", "Nothing, and it starts serving on Display"], "answer": 1, "why": "An ad group must target at least one channel, so Display-only ad groups in opted-out campaigns are set to PAUSED, with channel controls left intact."},
  {"q": "You want to know whether Display helps your Demand Gen results. What is the soundest approach?", "options": ["Trust Google's +16% lift figure", "Turn Display off everywhere because it is low intent", "Run image ad groups with Display on and off, otherwise equal, and wait for enough conversions", "Compare this month to last month"], "answer": 2, "why": "A like-for-like ad group split isolates the variable. The Google lift number is vendor data from a different context, and month-to-month comparisons are confounded by seasonality."}
]
```

---

**Sources:** [Google Ads Developer Blog: Display targeting changes in Demand Gen](https://developers.google.com/ads/blog/posts/2026/11/display-targeting-changes-in-demand-gen) · [Google Ads Help: Google Display Network integration with Demand Gen](https://support.google.com/google-ads/answer/15890515) · [PPC Land: Google moves Demand Gen Display opt-out to ad groups from December 1](https://ppc.land/google-moves-demand-gen-display-opt-out-to-ad-groups-from-december-1/) · Related lessons: [Demand Gen holiday drop](lesson.html?l=2026-11-24-demand-gen-november-drop-read-the-stats), [Limit audience reach](lesson.html?l=2026-11-30-limit-audience-reach-optimized-targeting)
