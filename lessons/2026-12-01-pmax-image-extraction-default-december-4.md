---
title: PMax image extraction turns on by default for new campaigns on December 4: what it does and how to keep control
date: 2026-12-01
track: Performance Max
level: Intermediate
summary: Google says new Performance Max campaigns will have image extraction on by default from December 4, 2026, even if your account-level Dynamic images setting is off. Learn what it does, where the opt-out lives (mostly the API), and a pre-launch checklist.
tags: Performance Max, image extraction, asset automation, Dynamic images, brand control, Google Ads API
---

## In 30 seconds

- From **December 4, 2026**, new Performance Max campaigns get **image extraction switched on by default**, even if your account-level Dynamic images setting is off.
- Google's AI scans your **landing pages for high-resolution images** and uses them as ad creative across Search, YouTube, Display, Discover, Gmail and Maps. **Existing campaigns keep their current settings.**
- The documented opt-out is an **API setting**; Google's post describes no matching switch in the UI or Editor. So **check every new PMax campaign's landing pages and image rights** before launch.

## What changed

- On October 21, 2026, Google's Ads developer blog published [Upcoming changes to image extraction in Performance Max campaigns starting December 4, 2026](https://developers.google.com/ads/blog/posts/2026/10/upcoming-changes-to-image-extraction-in) (Tier 1).
- From December 4, new PMax campaigns default `GENERATE_IMAGE_EXTRACTION` to opted in. Google says the new default applies even if Dynamic Image Extensions are disabled at the account level.
- Surfaces listed: Search, YouTube, Display, Discover, Gmail and Maps. Coverage says it applies across the API, UI and Editor.
- Existing PMax campaigns "will retain their current configurations."
- To stay out through the API, set `GENERATE_IMAGE_EXTRACTION` to `OPTED_OUT` in the campaign's `asset_automation_settings`. Updates replace the whole list, so resend your other entries (for example text asset automation) or they will be cleared.
- Google also asks you to confirm you have the rights to your landing page images and permission for Google to use them in advertising.
- [PPC Land's analysis](https://ppc.land/google-turns-on-pmax-image-extraction-by-default-from-december-4/) (Tier 2) notes that the post doesn't define "high-resolution", doesn't say whether extracted images are reviewed, and doesn't describe a way to see or remove individual extracted images. It also flags ambiguity over whether a campaign created on December 4 itself is covered. Treat those as open questions.

## Why it matters

- **Brand control.** Your landing page may hold images you'd never choose as ads: customer photos, stock imagery, third-party logos, old banners.
- **Rights.** A stock licence for a website isn't always a licence for advertising. Google's own post puts that responsibility on you.
- **Agencies and tools.** If campaigns are created by a platform or script, the default can change what they produce without anyone clicking anything.
- **Upside.** Image-light accounts that never upload many assets may gain more creative variety and reach. That's the case Google is making; independent evidence isn't available yet.

## The lesson: defaults are decisions someone else made for you

Every automation in PMax has three states: off, on by default, on by your choice. Google is moving image extraction from the middle state to a new default, which is legitimate, but it means the *burden of proof flips*. Before, you had to opt in. Now you have to notice, then opt out.

| Control | Where it lives | Applies to |
|---|---|---|
| Account-level Dynamic images | Campaigns > Assets > More > Account-level automated assets > Advanced settings | Existing campaigns that inherit it |
| Campaign-level `GENERATE_IMAGE_EXTRACTION` | `asset_automation_settings` in the API | New campaigns from Dec 4 (default opted in) |

The practical rule: **the quality of what automation picks is capped by the quality of the source it draws from.** Image extraction is only as good as your landing pages. A clean, on-brand page makes it a free creative boost. A cluttered page makes it a risk. This is the same logic as AI Max's text and URL automation, covered in [AI Max is now the default in Google Ads Editor](lesson.html?l=2026-11-22-editor-2-14-ai-max-default-new-search-campaigns): automation widens your reach into whatever you've made available.

## Worked example: a furniture retailer launching a January sale PMax

*Illustrative numbers.* A retailer plans a new PMax campaign pointing at a "Winter Sale" page with 40 images: 12 product shots, 18 lifestyle photos licensed for web only, 6 customer photos and 4 partner logos.

1. Today, assume Dynamic images is off at account level. Before December 4 the campaign would use only uploaded assets.
2. After December 4, a new campaign defaults to extraction on. Google may pull from all 40 images.
3. The retailer audits: 12 + 18 = 30 images are theirs or licensed. Of those, the 18 lifestyle photos are web-only: that's **45% of the images on the page** (18 of 40) with an unclear advertising right.
4. Options: (a) ask the photo licensor for an ad licence, (b) move the campaign to a cleaner landing page with only the 12 product shots, or (c) have the developer set `OPTED_OUT` through the API.
5. After launch, review the campaign's image assets in the asset report weekly for the first month. The results are checkable against your own conversions, not Google's claims.

> [!WARNING]
> Google's post doesn't say how to see exactly which images were extracted. Don't assume you can easily audit them after the fact. Audit the page *before* launch.

## What others are doing

- Google's own developer guidance is the main source today; as of this writing I found no independent test with numbers on image extraction's effect on PMax performance. Treat any performance claim you see as unproven.
- [PPC Land](https://ppc.land/google-turns-on-pmax-image-extraction-by-default-from-december-4/) frames the change as shifting responsibility for setup and image rights onto advertisers and agency platforms, and contrasts it with the opt-in default for landing page text generation. That's the publication's analysis, not a Google statement.
- Earlier, [Search Engine Land reported](https://searchengineland.com/google-image-optimization-features-performance-max-455805) on PMax image optimisation features. Useful for background on how Google has pushed this direction, though dated.

## Where the experts disagree

- **Google's position:** more relevant images from your own pages help PMax run on more surfaces with richer creative.
- **The cautious view:** an automatic default that applies even over an account-level "off" setting removes a control advertisers deliberately set, and the opt-out sits in the API. That's a fair reading of Google's post, as reported by PPC Land.
- **Evidence:** thin. No public tests yet. Anyone quoting an uplift is guessing or reporting a vendor claim.

**Our take:** If your landing pages are clean and your image rights are clear, leave extraction on for a new campaign and compare it against a campaign without it for four weeks. If pages hold licensed, customer or partner images, fix the page or opt out via the API first. We'd be wrong to be cautious if your pages are already purely product shots you own.

## Watch

```youtube
_njplRIi79c | How to: Turn off automations in Performance Max | Producthero
S3sDc_Pg144 | 🤖 PMAX Campaign Asset Optimization - Why You Don't Want To "Let Google AI Optimize Assets" ! 🚫📉 | Guaranteed PPC
```

Neither video covers image extraction itself (I found none that does), and I haven't confirmed their publish dates, so menus may differ. Producthero shows the general mindset of switching PMax automations off. Guaranteed PPC argues the cautious case on automated assets, which is one practitioner's opinion.

## Do this today

1. List every PMax campaign you plan to create in the next month, and who creates them (you, an agency, a script).
2. Open the landing pages for each and note images you don't own or wouldn't want in an ad.
3. Check Campaigns > Assets > Account-level automated assets > Advanced settings and note the Dynamic images state.
4. Ask developers or your agency whether their tooling sets `GENERATE_IMAGE_EXTRACTION`, and whether it preserves other entries in `asset_automation_settings`.
5. For campaigns created after December 4, check the image assets in the first week and document what appears.
6. If you also pursue lead goals, see [PMax pay-per-lead goals](lesson.html?l=2026-11-16-pmax-pay-per-lead-goals) for the other recent PMax change.

## Quiz

```quiz
[
  {"q": "Your account-level Dynamic images setting is Off. You create a new PMax campaign on December 10 with no explicit setting. What does Google's post say happens?", "options": ["Image extraction stays off because the account setting is off", "Image extraction is on by default for the new campaign", "Google asks you to choose during creation", "Only existing campaigns are affected"], "answer": 1, "why": "Google says the new campaign-level default applies even if Dynamic Image Extensions are disabled at the account level."},
  {"q": "A developer updates asset_automation_settings to add GENERATE_IMAGE_EXTRACTION = OPTED_OUT but sends only that one entry. What is the risk?", "options": ["None, the list is merged", "Other entries such as text asset automation may be cleared", "The campaign is paused", "The opt-out is ignored"], "answer": 1, "why": "The update replaces the entire array, so omitted entries are removed."},
  {"q": "A page has 40 images; 18 are web-only licensed photos. What is the best first move before launching a new PMax campaign?", "options": ["Launch and review later", "Trust Google to filter rights issues", "Audit the page and fix or opt out before launch", "Remove all image assets from the account"], "answer": 2, "why": "Google puts the rights responsibility on the advertiser and gives no easy way to audit extracted images afterward."}
]
```

---

**Sources:** [Google Ads developer blog, Oct 21 2026](https://developers.google.com/ads/blog/posts/2026/10/upcoming-changes-to-image-extraction-in) · [PPC Land](https://ppc.land/google-turns-on-pmax-image-extraction-by-default-from-december-4/) · [Search Engine Land](https://searchengineland.com/google-image-optimization-features-performance-max-455805) · [Producthero video](https://www.youtube.com/watch?v=_njplRIi79c) · [Guaranteed PPC video](https://www.youtube.com/watch?v=S3sDc_Pg144)
