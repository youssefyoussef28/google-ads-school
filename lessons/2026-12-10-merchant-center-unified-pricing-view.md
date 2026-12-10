---
title: Merchant Center's new Unified Pricing View: how to read "clicks affected by price" without mistaking it for sales
date: 2026-12-10
track: Measurement & Tracking
level: Intermediate
summary: On December 7, Google added a "How prices affect clicks to your online store" scorecard to Merchant Center's Pricing page, and moved sale price clicks out of the Promotions report. Learn what the five metrics count, what they don't, and how to use them in a holiday pricing review.
tags: Merchant Center, pricing, sale price, promotions, automated discounts, Shopping ads, analytics
---

## In 30 seconds

- Google's Merchant Center announcement of **December 7, 2026** introduces a **Unified Pricing View**: one scorecard at the top of **Analytics > Pricing** showing **clicks** linked to **sale prices, promotions, price changes and automated discounts**.
- Clicks from **sale price and price drop badges moved out of the Promotions report**, so your Promotions totals may **fall without anything having gone wrong**. The scorecard counts **clicks to product pages, not sales, revenue or margin**.
- Use it to **spot where pricing is earning traffic**, then confirm with conversion and margin data before changing prices.

## What changed

- Google published "Introducing the Unified Pricing View in Merchant Center" in its Merchant Center announcements on December 7 ([PPC Land summary](https://ppc.land/merchant-centers-promotions-report-loses-sale-price-clicks-to-new-scorecard/); [Search Engine Roundtable](https://seroundtable.com/google-merchant-center-unified-pricing-view-42706.html); [Google's help page](https://support.google.com/merchants/answer/19029296?hl=en)).
- A scorecard titled **"How prices affect clicks to your online store"** sits at the top of the Pricing page. Its rows are Clicks, Sale prices, Promotions, Price changes and Automated discounts.
- Clicks, Sale prices, Promotions and Price changes count clicks from **both free listings and ads**. Automated discounts counts **ad clicks only** ([PPC Land](https://ppc.land/merchant-centers-promotions-report-loses-sale-price-clicks-to-new-scorecard/)).
- The **Promotions report** (Analytics > Products > Promotions) now covers promotions only. Google says total clicks there may change, with no size estimate.
- The older **Price competitiveness** and **Sale price suggestions** cards stay on the Pricing page ([Google](https://support.google.com/merchants/answer/13798101?hl=en)).
- Not documented in what I found: the rollout schedule, whether old Promotions data was restated, and whether Merchant API or BigQuery exports follow the same split. Treat those as open.

## Why it matters

Before this, sale price reporting and sale price suggestions lived in different places. If you compared last month's Promotions clicks with this month's, you could see a drop that is purely a reporting move. Anyone who reports "promotion clicks" to a client or boss needs to know before the December review.

It also puts the pricing levers side by side. That helps a retailer ask a better question: *which pricing tactic is bringing traffic, and is it the one that pays?*

## The lesson: traffic metrics are not profit metrics

The scorecard answers "how many clicks involved a price signal?" It doesn't answer "did they buy?" or "did we make money?" A deep discount can raise clicks and lower profit at the same time.

| Question | Where to look |
|---|---|
| Which price signals drive clicks? | Unified Pricing View |
| Is my price above or below the market? | Price competitiveness card (needs valid GTINs) |
| Which products might gain from a sale? | Sale price suggestions (needs purchase conversions) |
| Did the sale make money? | Google Ads conversion value, cost of goods, margin |

Watch the double-counting trap: one click might carry both a sale price and a promotion. Whether such a click appears in both rows isn't stated in the sources I found, so don't assume the rows add up to the Clicks total. Compare each row against the same period, not against each other.

For how long a sale may run and still show the strikethrough price, see [the 30-day sale price note](lesson.html?l=2026-11-29-merchant-center-sale-price-30-day-note). For a short, controlled discount on the bidding side, see [Promotion Mode for Shopping](lesson.html?l=2026-12-05-promotion-mode-shopping-campaigns).

## Worked example: a 200-product kitchenware store

*Illustrative numbers.* Last month Promotions showed 6,000 clicks. After the change the Promotions report shows 2,800, and the new scorecard shows Sale prices 3,000 and Promotions 2,800.

1. The 3,200 "lost" clicks didn't vanish: 6,000 - 2,800 = 3,200, and the Sale prices row shows 3,000 of them. The remainder (200) could be timing, restatement or overlap; Google hasn't explained, so note it and move on.
2. Total Clicks on the scorecard is 14,000, so price signals touch (3,000 + 2,800) / 14,000 = 41% at most. That's an upper bound if there is overlap.
3. Now check profit. Sale-price clicks cost €0.40 and convert at 2.5%, so cost per order = 0.40 / 0.025 = €16. Average order €60 at 30% margin = €18 gross profit per order, after a 15% discount that margin is lower. If the discount cuts the order value to €51 and the margin to €9.30, the €16 ad cost loses money.
4. Decision: keep the sale on products where the margin after discount still beats cost per order; end it on the rest.

The point: the scorecard told you where to look, and conversion data plus margin decided.

## What others are doing

- **Search Engine Roundtable and PPC Land** reported the change from Google's announcement; neither offers performance data yet, and PPC Land lists the open questions above.
- **Practitioner videos** on the price competitiveness report (below) show how agencies use benchmark gaps to pick products to reprice. They predate the new scorecard, so the buttons may look different. I haven't checked their dates, and one is from a feed agency, so read it as one operator's view.
- I found **no published test** linking the new scorecard to sales results. It's too new.

## Where the experts disagree

- **Google's framing:** a single view means you can "evaluate your overall pricing impact at a glance", as quoted in Search Engine Roundtable's report.
- **The sceptical view:** click counts without conversions or margin can push merchants toward discounting that wins traffic but loses money. Google's own docs note the benchmark is the price that "typically leads to more successful" auctions, not the most profitable one.
- **Evidence is thin:** no independent data yet on whether acting on these cards raises profit. Google's sale price suggestions come with predicted uplift figures, but those are Google's model, not an audited result.

**Our take:** Use the scorecard as a map, not a verdict. Rank your sale-priced products by conversion and margin in Google Ads before extending any discount, and re-baseline your Promotions reporting from December 7. This is wrong if you run on thin data (few conversions per product), where clicks are the only signal you have.

## Watch

```youtube
2OfGV2lPJ7w | How to use the Price Competitiveness Report in Google Merchant Center | KeyCommerce
nXiVrAadjCk | Google Merchant Center's Price Competitiveness Report | Granular
6WFe_6tAE5A | Boost Google Shopping Sales With Sale Price Suggestions, Increase Performance Part 3 | FeedArmy
```

- KeyCommerce: a plain walkthrough of the benchmark card that still sits beside the new scorecard.
- Granular: a PPC agency's view on using price gaps to choose which products to adjust.
- FeedArmy: how sale price suggestions work and how to earn the Sale badge. Older than the new view, so check the interface.

## Do this today

1. Open Merchant Center > Analytics > Pricing and find the new scorecard. Note each row's number for the last 30 days.
2. Add a note to your reports: "Sale price clicks moved out of Promotions on December 7".
3. Check that your products have valid GTINs, or the benchmark cards stay empty.
4. Export conversions and margin for your sale-priced products from Google Ads and your store.
5. Mark products where cost per order exceeds gross profit after discount, and plan to end or shrink those discounts.
6. Review your [purchase signal and cart data setup](lesson.html?l=2026-11-28-purchase-signal-annotations-cart-data), since cart data improves sale price suggestions.

## Quiz

```quiz
[
  {"q": "Your Promotions report shows 40% fewer clicks the week after December 7, with no campaign changes. What is the most likely explanation?", "options": ["Your promotions stopped working", "Sale price and price drop clicks moved to the Pricing scorecard", "Google removed Promotions from Merchant Center", "Your feed was disapproved"], "answer": 1, "why": "Google says clicks from sale prices and price drops moved to the Pricing dashboard, so Promotions totals can fall as a reporting change."},
  {"q": "The scorecard shows 3,000 sale-price clicks. What can you conclude?", "options": ["The sale made 3,000 sales", "The sale drove profit", "3,000 clicks involved a sale price signal; you still need conversions and margin to judge it", "Automated discounts caused all of them"], "answer": 2, "why": "The metric counts clicks to product pages. It does not measure sales, revenue or margin."},
  {"q": "A product on sale costs €16 in ad spend per order and earns €9.30 gross profit per order after discount. What should you do?", "options": ["Extend the sale because clicks are up", "End or shrink the discount, or lower the bid, since each order loses money", "Raise the bid to win more clicks", "Ignore it, because the benchmark says the price is right"], "answer": 1, "why": "€9.30 profit minus €16 ad cost is a loss per order; the benchmark measures auction success, not profit."}
]
```

---

**Sources:** [Google Merchant Center help: Unified Pricing View](https://support.google.com/merchants/answer/19029296?hl=en) (link as cited by Search Engine Roundtable; I could not open it directly) · [Google: About Pricing in Merchant Center Analytics](https://support.google.com/merchants/answer/13798101?hl=en) · [PPC Land: Promotions report loses sale price clicks](https://ppc.land/merchant-centers-promotions-report-loses-sale-price-clicks-to-new-scorecard/) · [Search Engine Roundtable: Unified Pricing View](https://seroundtable.com/google-merchant-center-unified-pricing-view-42706.html)
