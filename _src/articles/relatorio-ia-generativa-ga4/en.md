---
title: GA4 Generative AI report: what it shows and how to use it
description: GA4 now has a report with impressions and clicks from AI Overviews and AI Mode by page. Learn how to turn it on, what it shows and what it leaves out.
slug: ga4-generative-ai-report-how-to-use
date: 2026-12-28
updated: 2026-12-28
category: analytics
summary: The Generative AI report in Google Analytics shows impressions, clicks and CTR for your pages in AI Overviews and AI Mode, by page, country and device, using data from a linked Search Console property. It has no position or query data and is not joined to sessions or conversions, so use it to prioritize pages, not to measure business results.
---

**The Generative AI report in Google Analytics shows how often your pages appeared in Google Search's AI features, such as AI Overviews and AI Mode, and how many clicks came from them.** It draws on the Search Console property linked to yours and sits under Reports, in the Search Console section.

Until now, this kind of exposure was a blind spot: the visits blended into regular Google traffic. The report changes part of that, with clear limits. This guide covers how to set it up, how to read it and what not to conclude from it.

## What is the GA4 Generative AI report?

According to Google's Analytics Help page, it shows how pages on your site perform in generative AI features on Google Search, including AI Overviews and AI Mode, based on the linked Search Console property. The Google Analytics release notes list the launch on December 10, 2026. Search Engine Land, reporting the same day, suspected a gradual rollout, so you may not see it right away.

It has three metrics:

- **Impressions:** how many times links to your site were shown in an AI feature.
- **Clicks:** clicks to your site from those features.
- **CTR:** clicks divided by impressions.

And three dimensions: **page**, **country** and **device** (desktop, mobile or tablet). The help page says the definitions match Search Console's Generative AI performance report.

## How do you turn it on?

1. **Link Search Console to your GA4 property**, on a web data stream. Per Search Engine Journal, you need the Editor role on the GA4 property and a verified Search Console property.
2. **Publish the Search Console collection** from the Library if it is still unpublished. The same source says it starts unpublished. Check your own interface, since it changes.
3. **Open Reports, expand Search Console and select Generative AI.**
4. **Pick the date range.** Data starts on May 18, 2026; earlier ranges only show what exists from that date.

Search Engine Journal also reports that data reaches GA4 about 48 hours after Search Console collects it. Do not draw conclusions from yesterday.

## What does the report leave out?

This part prevents misreading:

| Limit | What it means in practice |
|---|---|
| No average position | You cannot tell where your link sat inside the AI answer |
| No query breakdown | You see the page, not the question that triggered the impression |
| Not joined to sessions, users or key events | It tells you how many clicks came, not what people did next |
| Organic only | Ads are not included |
| May not appear on sites with few AI impressions | Per Search Engine Journal, the Search Console report may be missing without enough volume |

Google's help page calls Search Console the "source of truth" for organic SEO diagnostics and suggests using Analytics to review these pages alongside cross-channel measurement. In practice: confirm numbers in Search Console, and use GA4 to see the bigger picture.

## How does this relate to the AI traffic we already measure?

They are different things and should not be added together. [Traffic from assistants such as ChatGPT and Gemini](/en/articles/ai-traffic-in-ga4-how-to-measure/) is measured as sessions, from the source. The Generative AI report measures exposure and clicks inside Google Search, from Search Console. One is a GA4 session; the other is imported search data.

One more detail from Search Engine Journal: the overall CTR in Search Console already includes clicks from AI Overviews and AI Mode. When comparing AI CTR with overall CTR, use the same date range and keep that overlap in mind.

## How do you use the data to decide?

1. **List the pages with the most AI impressions.** Google already finds them useful for building answers.
2. **Compare impressions with clicks.** Lots of exposure and few clicks suggests the AI answer settles the question without a visit. That is a hypothesis, not a diagnosis.
3. **Check by device and country.** If mobile holds most of the exposure, review the mobile experience of those pages.
4. **Reinforce what already shows up.** Update data, put the direct answer first and check structure, as in the guide to [SEO, AEO and GEO](/en/articles/seo-aeo-geo-difference-where-to-start/).
5. **Keep a baseline.** Record today's numbers so you can compare after any change.

To measure business results, cross-check with other sources: what the report does not join, you have to join yourself, by looking at how those same pages behave in your other reports.

## Common mistakes

- **Treating an AI impression as a visit.** An impression is a display, not a session.
- **Concluding a traffic drop from this report alone.** It covers May 2026 onward and does not explain causes.
- **Expecting query data.** It is not there.
- **Comparing with Search Console without matching periods.** Mismatched ranges create false gaps.

## How do you know it is working?

If the report opens and shows rows with pages, countries and devices, the link is correct. If it does not appear, check the link, the Editor role, the collection's publication and whether the site has enough volume. If it is still missing, consider that the rollout may be gradual.

:::faq
Q: Does the GA4 Generative AI report show sessions and conversions?
A: No. According to the documentation, AI metrics appear separately from other Analytics metrics, with no join to sessions, users or key events.

Q: Since when is there data?
A: Since May 18, 2026. Earlier ranges only show what exists from that date.

Q: Do I need Search Console to see the report?
A: Yes. The report uses the Search Console property linked to the GA4 web data stream.

Q: Can I see the queries behind the impressions?
A: No. According to the sources read, AI rows have no average position or query breakdown.

Q: Can I pull this data through an API?
A: According to Search Engine Journal, the Search Console API gained a scope parameter called generativeAi on December 9, 2026. Check the official documentation before using it.
:::

## Sources

- [Analytics Help: Generative AI report](https://support.google.com/analytics/answer/19061024?hl=en) (official)
- [Analytics Help: What's new in Google Analytics](https://support.google.com/analytics/answer/9164320?hl=en) (official)
- [Search Engine Journal: AI Overview & AI Mode Clicks Now Show Up In GA4 & Search Console API](https://www.searchenginejournal.com/google-ai-overview-ai-mode-clicks-ga4-search-console-api/601140/)
- [Search Engine Land: Google Analytics adds Search Generative AI report](https://searchengineland.com/google-analytics-adds-search-generative-ai-report-504164)

Permission details, collection publishing, the 48-hour delay and the API parameter come from Search Engine Journal, not the official page; confirm with Google before applying.

Want to structure your marketing measurement? [Get in touch](#contato).
