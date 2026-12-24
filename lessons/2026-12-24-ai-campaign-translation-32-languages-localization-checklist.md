---
title: Google's AI campaign translation tool now covers 32 languages: how to launch a translated Search campaign without copying the wrong bids
date: 2026-12-24
track: News & Updates
level: Intermediate
summary: Google's beta AI campaign translation tool for Search grew from 10 to 32 target languages on December 23. Learn what it copies, what it leaves untouched (budgets, bids, keyword intent), and how to run a safe first test in a new market.
tags: AI campaign translation, localization, international PPC, Search campaigns, keywords, budgets, landing pages, beta
---

## In 30 seconds

- Google's **AI campaign translation tool** (beta, English (US) Search campaigns only) now supports **32 target languages**, up from 10, according to [Search Engine Roundtable](https://www.seroundtable.com/google-ads-expands-ai-campaign-translation-42840.html) on December 23.
- It builds a **new, paused copy** of your campaign. **Budgets and bids are copied as-is with no currency conversion**, and a translated keyword is not the same as a keyword locals actually search.
- Treat it as a **first draft**: test one campaign, have a native speaker review keywords, fix budgets and bids, and decide the landing page plan before you enable anything.

## What changed

- Google's [help page](https://support.google.com/google-ads/answer/17218209?hl=en) describes a beta tool that uses generative AI to create a separate translated copy of a Search campaign for a new language or location. The original is not modified.
- On December 23, [Search Engine Roundtable](https://www.seroundtable.com/google-ads-expands-ai-campaign-translation-42840.html) reported that the help page now lists 32 target languages, 22 of them new, including Arabic, Hindi, Japanese, Korean, Simplified and Traditional Chinese, Turkish and Thai. The tool was previously called the "localization" tool; the help page now says "translation".
- What gets translated: headlines, descriptions, sitelinks, callouts and keywords. Google says the AI can also strip text from images and add the translated message as supplemental text assets.
- The review table shows original text, translation, a back-translation into English and notes, and you can edit inline. You can add global instructions. The new campaign is created **Paused** by default.
- Budgets and bids are **copied as-is, with no currency conversion**.
- For landing pages you can use a JavaScript snippet that translates your site for ad clickers, or update URLs by hand or with a bulk find-and-replace.
- Limits: Search campaigns only; the source must be English (US) and active or paused; draft, experiment and shadow campaigns aren't supported; election-verified advertisers can't use it. The tool is in beta, so it may not appear in every account. [The PPC Times](https://ppctimes.com/news/google-ads-ai-campaign-translation-tool) said on December 15 that Google planned more languages by the end of 2026, which this expansion matches.

## Why it matters

Opening a new language market used to mean a freelancer, a spreadsheet and a day of copy-pasting. Now it is a few clicks, which lowers the cost of testing a market. It also lowers the cost of launching a bad one. The tool removes the *typing*, not the *thinking*: who searches in that language, what they call your product, what a click costs there and what a conversion is worth.

It matters most for advertisers with a proven English (US) Search campaign and a site or checkout that can actually serve another language or country.

## The lesson: translation is not localization

Three layers decide whether a translated campaign works.

| Layer | What it means | Does the tool handle it? |
|---|---|---|
| Translation | Same words in another language | Yes, with AI |
| Localization | Local search phrasing, offers, units, currency, trust signals | Partly; you must review |
| Market economics | Local CPC, conversion rate, margins, budget | No. Bids and budgets are copied unchanged |

Keywords are the weak point. A literal translation of "running shoes sale" may be grammatical but not what people type. Back-translation into English, which the review table gives you, can only tell you the translation is faithful, not that it is popular. Use Keyword Planner, and later the search terms report in the new market, to check real volume.

Landing pages are the second weak point. A perfectly translated ad that lands on an English page is a bounce. Also remember the [final URL suffix and tracking template](lesson.html?l=2026-12-16-ai-max-final-url-suffix-tracking-audit) rules if you change domains or paths, so tracking survives the bulk URL update.

## Worked example: a US store tests Germany

*Illustrative numbers.* A US retailer's English Search campaign spends $100/day with a $40 target CPA, on a $60 average order value at 50% gross margin.

1. **Translate** to German. The campaign arrives paused, with the $100 budget and $40 target CPA still in US dollars.
2. **Check unit economics in the new market.** If German prices are in euros and the average order is €55, margin per order is about €27.50. A $40 CPA (treating dollars and euros as roughly equal for simplicity) would lose about €12.50 per order. Set the target CPA below €27.50, for example €20, to leave room for returns and overhead.
3. **Cap the risk.** Start at $30/day, not $100. At €20 target CPA, that is about 1.5 conversions a day if it performs, which is thin data, so plan to run 3-4 weeks.
4. **Review keywords** with a native speaker. Replace anything that reads like a translation instead of a search.
5. **Decide the landing page plan** (translated site, snippet, or not yet) before enabling.
6. **Enable, then compare** the search terms report after a week.

## What others are doing

- The [PPC Times](https://ppctimes.com/news/google-ads-ai-campaign-translation-tool) write-up (a trade publication, not a controlled test) recommends testing one English (US) Search campaign first, keeping the copy paused during review, having a native speaker check keywords, and reviewing budgets, bids and locations before enabling.
- Google's own help page recommends reviewing the translations and the landing page approach before publishing. It publishes no performance numbers, so there is no evidence yet on how translated campaigns perform against hand-localized ones.
- Some practitioners on YouTube have walked through the tool and other bulk translation workflows; see the Watch section. These are demonstrations, not tests.

## Where the experts disagree

**Google's position:** the tool saves time and produces a reviewable draft you can edit before launch. It stops short of claiming results.

**Skeptics' position:** machine translation produces fluent but generic copy and keyword lists, and a single run can't capture local search behaviour or culture. Localization vendors such as those behind the LingoYou and TranslateOne videos argue translation alone is not enough, though note they sell localization services.

**Where evidence is thin:** nobody has published a controlled comparison of the AI tool against human-localized campaigns that we could find. It is also reported by some YouTubers that Google is changing how Search language targeting works, but we could not confirm this against Google's own documentation, so we haven't built advice on it. Check your own account's language settings.

**Our take:** use it to build the draft and then localize the keywords and economics yourself. Launch one market at a small budget with a native-speaker check. It would be the wrong move if your site, shipping, support or checkout can't serve that market, or if you'd enable the copy without changing the bids.

## Watch

```youtube
uKKFfL4XgQE | How to Create Multilingual Ads with Google’s New AI Tool | Jerry Griffiths | Ad Wizard
XiXjtj8H1Us | How to Localize Your Ads | TranslateOne
```

- Jerry Griffiths shows the AI translation flow so you can see the review step before you try it. Check the video's age; the tool has since been renamed and expanded.
- TranslateOne explains the localization side of the argument. It is from a translation vendor, so weigh it accordingly.

## Do this today

1. Open Tools and look for Translation, or select a campaign and look for the translation option. If it's missing, the beta isn't in your account yet.
2. Pick one proven English (US) Search campaign, not your biggest.
3. Check the target market first: can you ship, take payment and answer customers there?
4. Run the tool, add global instructions (for example, keep brand names in English), and review every line.
5. Have a native speaker check keywords against how locals search.
6. Replace the copied budget and target with ones based on local margin and CPC.
7. Choose the landing page option, and confirm tracking still works.
8. Enable at a small budget and set a calendar reminder to review search terms in a week.

## Quiz

```quiz
[
  {"q": "The tool copies your US campaign into a German-language campaign. What happens to the $100/day budget and $40 target CPA?", "options": ["They are converted to euros automatically", "They are copied as-is with no currency conversion, so you must review them", "They are reset to Google's recommended values", "The new campaign inherits them but they can't be edited"], "answer": 1, "why": "Google's help page says budgets and bids are copied as-is, so you must set them from local economics."},
  {"q": "The back-translation in the review table reads perfectly. What does that prove?", "options": ["The keywords match what locals search", "The translation is faithful to the English, not that it is a popular search term", "The campaign is ready to enable at full budget", "The landing page is localized"], "answer": 1, "why": "Back-translation checks fidelity only. Search volume and phrasing must be checked with local keyword data or a native speaker."},
  {"q": "Which is the best first test of a newly supported language?", "options": ["Translate every campaign and enable them all", "Translate one proven campaign, review it, set local bids, enable at a small budget", "Enable the paused copy unchanged to save time", "Wait for Performance Max support before testing anything"], "answer": 1, "why": "A small, reviewed test limits risk while the tool is a beta with no published performance evidence."}
]
```

---

**Sources:** [Google Ads Help: AI campaign translation tool](https://support.google.com/google-ads/answer/17218209?hl=en) · [Search Engine Roundtable, Dec 23 2026](https://www.seroundtable.com/google-ads-expands-ai-campaign-translation-42840.html) · [The PPC Times](https://ppctimes.com/news/google-ads-ai-campaign-translation-tool) · [JXT Group weekly roundup](https://www.jxtgroup.com/this-week-google-meta-ads-dec-21-2026/)
