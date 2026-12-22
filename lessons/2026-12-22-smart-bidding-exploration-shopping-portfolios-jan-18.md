---
title: Smart Bidding Exploration reaches Shopping portfolios on January 18: how to check your ROAS targets before they quietly drop
date: 2026-12-22
track: Bidding & Budgets
level: Intermediate
summary: Google has reportedly told advertisers that from January 18, 2027, Shopping campaigns inside a portfolio with Smart Bidding Exploration switched on will inherit its lower effective target ROAS. Learn how the tolerance maths works, what the help pages still contradict, and how to decide whether to opt out.
tags: Smart Bidding Exploration, target ROAS, portfolio bid strategies, Shopping campaigns, ROAS tolerance, bidding
---

## In 30 seconds

- Per [PPC Land](https://ppc.land/google-shopping-portfolios-inherit-lower-roas-targets-from-january-18/), an email from Google says that from **January 18, 2027**, **Shopping campaigns** in a portfolio that already has **Smart Bidding Exploration** on will take on the portfolio's **ROAS tolerance**. Until now the setting applied only to Search.
- Exploration **lowers your effective target ROAS** by the tolerance you chose (5% to 30%). A 200% target with 10% tolerance becomes **180%**, so Shopping may spend more for **less return per click**.
- **Google's help pages still say the opposite**, so check your account settings now. You can move Shopping campaigns to their own bid strategy, or turn Exploration off for the whole portfolio.

## What changed

- On **December 17, 2026**, [Search Engine Land](https://searchengineland.com/google-expands-smart-bidding-exploration-to-shopping-campaigns-504597) and PPC News Feed reported an email from Google to advertisers with at least one portfolio using Exploration. We could not open the Search Engine Land article, so the facts here come from [PPC Land's follow-up](https://ppc.land/google-shopping-portfolios-inherit-lower-roas-targets-from-january-18/) and a [search summary of other reports](https://ppcnewsfeed.com/ppc-news/2026-12/smart-bidding-exploration-to-affect-shopping-campaigns-2027/). The full email has not been published.
- Starting **January 18, 2027**, Shopping campaigns in an Exploration-enabled portfolio inherit its settings, including the tolerance. No opt-in step is described.
- Shopping campaigns on **campaign-level** bid strategies are not affected.
- **Conflict:** Google's [Smart Bidding Exploration FAQ](https://support.google.com/google-ads/answer/16294223) still says portfolio support isn't available for Performance Max or Shopping, and that moving a Shopping campaign into a portfolio deactivates the feature. Treat the January 18 date as **reported, not confirmed on Google's public pages**.
- Not confirmed: whether manager-account portfolios or Search Ads 360 are included, and what happens to Performance Max.

## Why it matters

Anyone with a **shared portfolio target ROAS strategy** covering both Search and Shopping is exposed. Exploration was designed for Search, where broader matching finds searches you might miss. Shopping behaves differently: queries come from your product feed, so "exploring" mostly means bidding more aggressively on products and queries you already could have won.

The risk is a silent change: the target in the UI still reads 200%, but the bids chase 180% or lower. Revenue may rise while **margin per click falls**. Google's own documentation [cites Search results](https://ppc.land/google-shopping-portfolios-inherit-lower-roas-targets-from-january-18/) (27% more unique converting users, 19% more conversions) but, per PPC Land, no Shopping figures.

## The lesson: effective target ROAS and tolerance

Target ROAS says how much revenue you want per unit of spend. Exploration deliberately accepts a lower return on **some** traffic in exchange for volume. Per [Google's FAQ](https://support.google.com/google-ads/answer/16294223):

- Tolerance is a slider from **5% to 30%**.
- It lowers the effective target by that percentage, and ad-group-level overrides drop by the same percentage.
- Expect actual ROAS to land within about **15%** of the new effective target, after **1 to 2 conversion cycles**.
- Wait for **at least 50 conversions** before judging; Google says there is no learning period.

| Set target | Tolerance | Effective target |
|---|---|---|
| 200% | 5% | 190% |
| 200% | 10% | 180% |
| 200% | 30% | 140% |

*Illustrative numbers except the 10% and 30% rows, which match [PPC Land's reporting](https://ppc.land/google-shopping-portfolios-inherit-lower-roas-targets-from-january-18/).*

## Worked example: a mixed portfolio

*Illustrative numbers.* A store has one portfolio at **400% target ROAS** with **15% tolerance**, covering a Search campaign and a Shopping campaign. Shopping spends $10,000 a month at 400% = $40,000 revenue.

1. Effective target on Shopping becomes 400% x 0.85 = **340%**.
2. Say Shopping then spends $12,000 at 340% = $40,800 revenue.
3. Incremental spend $2,000 bought $800 more revenue: **40% marginal ROAS**, far below break-even.
4. If your margin needs 250% ROAS to break even, the average is still fine, but the **marginal** return is what you paid for.

This is the trap: average ROAS can look healthy while the extra spend loses money. Judge incremental return, not the headline.

> [!TIP]
> Compare Shopping spend and revenue for the six weeks before and after January 18, and keep annotations in the account. Google's FAQ suggests at least six weeks of Exploration before judging, so a fair read arrives around March 1, as [PPC Land calculated](https://ppc.land/google-shopping-portfolios-inherit-lower-roas-targets-from-january-18/).

## What others are doing

- **Andrew Lolk** (Tier 3, [Andrew Lolk Talks PPC](https://www.youtube.com/@AndrewLolkTalksPPC)) compares Exploration with simply lowering your ROAS target. It is a Search-focused video, so it won't answer the Shopping question, but it explains the mechanism.
- **Benjamin Wenner**, quoted by PPC Land, said he is returning to Standard Shopping setups, partly because problems are easier to locate than in Performance Max. This is one practitioner's comment, not a test.
- No public Shopping-portfolio test with numbers existed at the time of writing. See the [budget caps lesson](lesson.html?l=2026-11-03-channel-prioritization-budget-caps) for why Exploration also needs budget headroom.

## Where the experts disagree

- **Google's position:** Exploration finds new converting users at a deliberate, bounded cost, with documented gains for Search.
- **Skeptics:** Lowering the target on every Shopping product, including proven winners, is a blunt change that arrives by default. Controlling it per campaign is easier than per portfolio.
- **Evidence gap:** No Shopping data from Google, no independent tests yet, and the help pages contradict the email.

**Our take:** If Search and Shopping share a portfolio and margins are thin, split Shopping into its own campaign-level strategy before January 18 and test Exploration there on purpose with a 5-10% tolerance. If margins are generous and you are volume-constrained, letting the inheritance happen and measuring it is reasonable. This would be wrong if Google's pages are later updated to say otherwise, so recheck in January.

## Watch

```youtube
ZPrdl1bGkSc | In-Depth Look at Smart Bidding Exploration vs. Lowering ROAS: The Real Difference | Andrew Lolk Talks PPC
6WlJGksZCCc | Google Ads Smart Bidding Exploration | Paid Media Pros
```

- Andrew Lolk: why Exploration differs from just lowering your target. Search-focused, but it clarifies the mechanism.
- Paid Media Pros: a general walkthrough of the feature and its settings. I did not verify its date or Shopping coverage.

## Do this today

1. Open **Tools > Bid strategies** and list every portfolio with Smart Bidding Exploration on.
2. Check which of those contain **Shopping** campaigns.
3. Write down each portfolio's target ROAS and tolerance, and compute the effective target.
4. Compare it to your break-even ROAS using real margins.
5. Decide per portfolio: keep, move Shopping to its own strategy, or turn Exploration off (this also removes it from Search in that portfolio).
6. Add a calendar note for **January 18** and **March 1** to review results.

## Quiz

```quiz
[
  {"q": "A portfolio has a 300% target ROAS and a 20% tolerance. What is the effective target for Shopping campaigns once they inherit it?", "options": ["300%", "280%", "240%", "200%"], "answer": 2, "why": "Exploration lowers the target by the tolerance percentage: 300% x 0.80 = 240%."},
  {"q": "Your Shopping campaigns are on campaign-level bid strategies, not a portfolio. What does the reported change mean for them?", "options": ["They inherit Exploration automatically", "They are not affected", "They are paused", "Their tolerance is set to 30%"], "answer": 1, "why": "The reports say only Shopping campaigns inside an Exploration-enabled portfolio are affected."},
  {"q": "After the change, average Shopping ROAS looks fine but spend is up. What should you check?", "options": ["Optimization score", "Marginal return on the extra spend against your break-even ROAS", "Click-through rate", "Impression share only"], "answer": 1, "why": "Averages hide the cost of incremental spend. Compare the extra revenue to the extra spend."}
]
```

---

**Sources:** [PPC Land](https://ppc.land/google-shopping-portfolios-inherit-lower-roas-targets-from-january-18/) · [Search Engine Land](https://searchengineland.com/google-expands-smart-bidding-exploration-to-shopping-campaigns-504597) · [PPC News Feed](https://ppcnewsfeed.com/ppc-news/2026-12/smart-bidding-exploration-to-affect-shopping-campaigns-2027/) · [Google Ads Help: Smart Bidding Exploration FAQ](https://support.google.com/google-ads/answer/16294223) · [Google Ads Help: About Smart Bidding Exploration](https://support.google.com/google-ads/answer/16294612)
