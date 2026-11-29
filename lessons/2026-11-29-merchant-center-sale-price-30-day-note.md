---
title: Does your Black Friday sale outlive its badge? Google's new 30-day note on Merchant Center sale prices
date: 2026-11-29
track: Search & Keywords
level: Intermediate
summary: Google added a note to its sale price annotation requirements saying a sale should not run longer than 30 days. Learn what the note does and doesn't say, how the base-price rules work, and how to structure holiday promotions so the strikethrough price keeps showing.
tags: Shopping ads, Merchant Center, sale price, annotations, Black Friday, product feed
---

## In 30 seconds

- Google's Merchant Center help page now says a sale **should not run longer than 30 days** to count as a temporary price reduction. It says "should," not "must," and doesn't say what happens to longer sales.
- Sale annotations (the **strikethrough price and sale badge**) also depend on unchanged rules: a **5%–90% discount**, a valid **base price history**, and matching prices on the landing page.
- A promotion running from early November to Christmas is **well over 30 days**, so check your feed now and plan shorter, separate sale windows.

## What changed

- On the Merchant Center page [About sale price annotations](https://support.google.com/merchants/answer/9017019), a note in the requirements says the base price should ideally be the only active price most of the time, and a sale should not run longer than 30 days.
- [PPC Land](https://ppc.land/merchant-center-sales-running-past-30-days-may-miss-googles-sale-badge/) reported on November 22, 2026 that it found the note on the default English page; it said PPC News Feed spotted it first around November 17. The help page shows no edit date, so **when Google added it can't be confirmed**. Some language versions reportedly didn't carry it.
- Google's wording is softer than some coverage. One report said sales "must" be limited to 30 days; Google's page says "should".
- Unchanged, per the same help page: the discount must be above 5% and below 90%; both prices must show on the landing page; and the base price must have been charged for a minimum period (for example, in the US for Shopping ads, 5 days in the past 30 or 15 days in the past 200; many other countries use 30 of the last 200 days; local inventory ads with store-specific pricing use 60 of 200). Check your own country on the page, because the numbers differ and versions of the page have shown different values.
- Google also says annotations aren't guaranteed even when every requirement is met.

## Why it matters

The sale annotation puts a struck-through original price and a sale label next to your listing. In a grid of near-identical products it is one of the few visual differences you control through the feed rather than the bid.

Who's exposed:

- **Merchants running "Black Friday through Christmas" sales** in one continuous sale price. That's roughly 4–5 weeks.
- **Always-on discounters** whose "sale price" is effectively their normal price. If the base price is rarely the active price, it's also weak on the base price history rule.
- **Feed tools and rules** that set `sale_price` once and never end it.

## The lesson: Google is checking that a "sale" is actually temporary

The annotation is a claim to shoppers: "this price is lower than usual." Google's requirements are designed to make that claim credible, and they check it in three ways:

| Check | What it tests | Source |
|---|---|---|
| Discount band (above 5%, below 90%) | The discount is meaningful but plausible | [Sale price annotations](https://support.google.com/merchants/answer/9017019) |
| Base price history | The higher price was really charged for a period, so it's a genuine "usual" price | Same page, varies by country |
| Sale duration (new note: about 30 days max) | The sale is an event, not the new normal | Same page |

Two feed attributes control the timing. [`sale_price`](https://support.google.com/merchants/answer/6324471) holds the reduced price, and [`sale_price_effective_date`](https://support.google.com/merchants/answer/6324460) sets when the sale starts and ends. Google says that without an effective date the sale price applies immediately, with no end, which is exactly how a sale becomes permanent by accident.

> [!NOTE]
> Don't treat the 30 days as a hard cut-off yet. Google hasn't said when the clock starts, whether it uses your feed dates or your website, or what happens on day 31. The safe reading is to plan around it, not to test it with your best sellers on a peak weekend.

## Worked example: a homeware store's holiday plan

*Illustrative numbers.* A store sells a $120 cookware set. Its plan is a 20% holiday sale from November 24 to December 31.

1. Sale length: November 24 to December 31 = 38 days. That's over 30.
2. Sale price: $120 × 0.80 = $96. The 20% discount is inside the 5%–90% band, so the discount is fine.
3. Risk: the listing may lose its sale annotation partway through, right when December shopping peaks. We can't say exactly when, as Google hasn't published the behaviour.
4. Fix: split into two windows with real gaps and different effective dates, for example Window A November 24 to December 13 (20 days) and Window B December 18 to December 31 (14 days). Between them, the price returns to $120 for five days.
5. Check the base price rule: in the US, 5 days in the past 30 at full price qualifies the base price history, so the five-day gap helps rather than hurts.
6. Cost of the gap: if the five days at full price lose, say, 10% of that period's sales, that's a small trade against losing the badge for the final two weeks. Only your own data can say which is better.

The cleaner alternative is a **different offer type** for the second half, such as a promotion with its own end date, a free-shipping offer, or a bundle, rather than a longer price cut.

## What others are doing

- **Feed management vendors** advise shorter windows. [Channable](https://www.channable.com/blog/Google-Shopping-sale-price-annotations) says sales should be 30 days or less and suggests restoring the original price between sales so the label stays active. PPC Land cites its August 2026 post. It is a vendor view, not a test.
- **PPC Land** suggests filtering Merchant Center to products with a sale badge (Products > All products > Filter > "Has sale badge") to see what's currently labeled. It notes that the filter doesn't reliably reflect store-specific local inventory ads.
- No practitioner has published a controlled test of what happens after day 30 in the sources I found, so treat reports of "the badge disappears at day 31" as unverified.

## Where the experts disagree

- **Google:** Says a sale "should" not run beyond 30 days to count as temporary, and that annotations are never guaranteed.
- **Vendors and trade press:** Read this as a practical limit and advise planning around it. PPC News Feed's wording was stricter than Google's own.
- **Evidence:** Thin. No public test shows the exact day the annotation drops, how long it takes to return, or whether this is applied the same way in every country. Some coverage even says the 30-day window used to apply only in certain markets, which the help page doesn't fully confirm.

**Our take:** Treat 30 days as a design limit for any sale you rely on, and break long holiday promotions into shorter windows with real price gaps. It would be the wrong call if your margin can't absorb the gaps, or if you sell in a market where you've already confirmed on your own accounts that long sales keep their badge.

## Watch

```youtube
-_NnMTdB-J4 | Setting Up Promotions in Merchant Center | Aaron Young  | Google Ads | Define Digital Academy
5z9SCNnKf_g | How to Set Up Promotions & Sale Prices in Merchant Center (2026) | Andrey Kisselev
```

- Aaron Young walks through promotions in Merchant Center, which is the natural second tool when a long offer won't fit in a 30-day sale price. Check its date, as the interface changes often.
- Andrey Kisselev's 2026 video covers both promotions and sale prices in one setup; use it to see where the effective dates go.

## Do this today

1. In Merchant Center, open Products > All products and filter to "Has sale badge" = Yes to list what is labeled now.
2. Export your feed and sort by `sale_price_effective_date`. Flag every product whose sale runs longer than 30 days or has no end date.
3. For each flagged product, decide: shorten, split into two windows, or end the sale.
4. Confirm the base price rule for each country you sell in on the [help page](https://support.google.com/merchants/answer/9017019).
5. Check that sale and original prices both show on the landing page and match the feed.
6. Look at the [purchase signal badge lesson](lesson.html?l=2026-11-28-purchase-signal-annotations-cart-data) for the other Shopping annotation you can earn, and write down the dates you changed so you can compare click-through rate before and after.

## Quiz

```quiz
[
  {"q": "A store sets sale_price on all products on November 24 with no sale_price_effective_date. What is the main risk after Google's new note?", "options": ["The discount will be rejected for being too large", "The sale has no end, so it can run past 30 days and look like the new normal price", "Google will automatically add a promotion", "The sale price will be hidden from the landing page"], "answer": 1, "why": "Without an effective date the sale price applies immediately and indefinitely, so it can easily exceed the 30-day guidance and weaken the idea of a temporary reduction."},
  {"q": "Which statement about the 30-day note is best supported by the sources?", "options": ["Sales over 30 days are always disapproved", "Google says a sale should not exceed 30 days, but hasn't said what happens after that", "The note only applies to the US", "The note replaces the base price history rules"], "answer": 1, "why": "Google's wording is 'should', the page doesn't explain the consequence, and the base price history rules remain in place."},
  {"q": "A $200 item runs a 25% sale for 45 days. Which plan is most sensible?", "options": ["Leave it, since 25% is within the discount band", "Raise the discount to 50% so the badge lasts longer", "Split it into two shorter windows with a gap at the full $200 price, and check base price rules for your country", "Delete the sale price and the base price"], "answer": 2, "why": "The discount band isn't the issue; the duration is. Shorter windows with a real gap at the base price fit both the 30-day note and base price history rules."}
]
```

---

**Sources:** [Google Merchant Center Help: About sale price annotations](https://support.google.com/merchants/answer/9017019) · [Sale price attribute](https://support.google.com/merchants/answer/6324471) · [Sale price effective date](https://support.google.com/merchants/answer/6324460) · [PPC Land: Merchant Center sales running past 30 days](https://ppc.land/merchant-center-sales-running-past-30-days-may-miss-googles-sale-badge/) · [Channable: Google Shopping sale price annotations](https://www.channable.com/blog/Google-Shopping-sale-price-annotations) · [Aaron Young video](https://www.youtube.com/watch?v=-_NnMTdB-J4) · [Andrey Kisselev video](https://www.youtube.com/watch?v=5z9SCNnKf_g)
