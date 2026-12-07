---
title: ChatGPT ads: what changes for paid media teams
description: ChatGPT now shows ads, including in Brazil. Learn how they work, who sees them, how buying and bidding work, and what a paid media team should test.
slug: chatgpt-ads-what-changes-for-media
date: 2026-12-07
updated: 2026-12-07
category: performance
summary: ChatGPT ads appear inside the conversation as sponsored listings for logged-in adults on the Free and Go plans. According to OpenAI they rolled out in the US first and reached Brazil, the UK, Mexico, Japan and South Korea in August 2026. Treat it as a test channel with a clear conversion goal and its own measurement.
---

**ChatGPT ads are sponsored placements shown inside the conversation with the assistant, labeled as advertising and visually separated from the answer.** According to OpenAI, they began in the United States in February 2026 and launched on August 11, 2026 in the UK, Mexico, Brazil, Japan and South Korea, for logged-in adults on the Free and Go plans.

For anyone running paid media, the practical question is not whether to look at this channel but how to test it without burning budget. This piece covers what the sources confirm, what is still uncertain, and a test plan.

## How do ChatGPT ads work?

Per OpenAI's page on the test, the ad appears in the conversation itself, next to the answer, as a sponsored listing. Selection matches advertiser-submitted ads against the conversation topic, chat history and past interactions with ads. With several advertisers, the one most relevant to the conversation is shown first.

OpenAI states that ads do not influence the answers and are kept visually apart from organic content. That is the company's own claim and cannot be audited from the outside.

## Who sees ads and who does not?

| | Sees ads? |
|---|---|
| Logged-in adults on Free and Go | Yes |
| Plus, Pro, Business, Enterprise and Education | No |
| Accounts of users under 18 (stated or predicted) | No |
| Conversations about health, mental health and politics | Ads kept away from these topics |

OpenAI also says Free users can opt out of ads in exchange for fewer free messages per day. In practice, the channel's reach depends on how many people use free and low-cost plans, and the official page gives no audience figures for specific countries.

One secondary source (Keywords Everywhere, which sells SEO tools) reports later policy changes on regulated topics such as health and finance. Since this does not appear on the official page consulted, treat it as something to confirm before planning campaigns in those sectors.

## What is known about buying media?

According to Unite.AI, OpenAI's Ads Manager availability page, updated August 6, 2026, listed Brazil as available. OpenAI itself cites August 11 for the launch; the sources do not explain the date gap. The same report describes:

- buying by CPM and CPC, in a relevance-weighted second-price auction;
- campaign optimization for conversions such as sales and sign-ups;
- a carousel format with several products from one advertiser;
- measurement integrations with Hightouch and Triple Whale;
- "Sponsored Agents" mentioned in the ad tools terms but not yet publicly available.

On November 5, 2026, OpenAI told advertisers about bidding changes, according to Search Engine Roundtable. They apply from November 9:

- Target CPA replaces Max Bid in new conversion campaigns;
- Target CPC replaces Max CPC in new click campaigns;
- Max Bid and Max CPC are discontinued on January 1, 2027, and older campaigns migrate;
- "Maximize results" is renamed "intelligent bidding".

OpenAI recommended, per the same source, checking conversion signals (Pixel or Conversions API), watching Event Quality Score alerts and setting targets from recent actual CPA or CPC, since overly tight targets can reduce delivery.

## What should you test first?

1. **Define the test question.** For example: "does this channel produce qualified leads at an acceptable cost?" Without a question, the test is just spend.
2. **Pick topics where the conversation is about a decision.** The ad is born from chat context. Comparable products and services tend to fit better than pure branding.
3. **Install and validate measurement before spending.** Pixel or Conversions API configured, conversion event checked, standard UTMs.
4. **Start with a small budget and a realistic target.** Use recent CPA from other channels as reference, not an optimistic number.
5. **Report it separately.** Do not blend results with Search or Social; give it its own channel in reports.
6. **Review creatives with the brand team.** The copy shows up in a conversational setting; it must be clear, verifiable and make no promise the landing page does not keep.

## How do you measure results?

OpenAI says advertisers receive only aggregate performance data, such as views and clicks, and have no access to conversations or personal data. That limits audience analysis. So:

- compare conversions attributed in Ads Manager with your analytics;
- use campaign parameters to identify the source in GA4 (see [AI traffic in GA4: how to measure ChatGPT and Gemini](/en/articles/ai-traffic-in-ga4-how-to-measure/));
- track post-click quality (lead-to-sale rate), not just sign-up CPA;
- log the date of each bidding change, since the January migration may affect delivery.

## Common mistakes

- Treating it like Google Search: the ad shows in a conversation, not a results list.
- Launching with no conversion set up and optimizing for clicks.
- Setting an aggressive CPA target from day one.
- Comparing it with other channels while ignoring that it is new, with few benchmarks.
- Assuming targeting rules or policies without checking current documentation.

## What does it change in your media strategy?

The channel reinforces a point from [Performance media in the AI era](/en/articles/performance-media-in-the-ai-era/): when the platform decides more, the team's edge becomes data quality, creative and measurement. ChatGPT ads also show that discovery is moving toward assistants, which affects paid and organic work alike.

:::faq
Q: Are ChatGPT ads available in Brazil?
A: According to OpenAI, ads launched in Brazil on August 11, 2026 for logged-in adults on the Free and Go plans. Check availability for your account in Ads Manager.
Q: Who does not see ads in ChatGPT?
A: Per OpenAI: Plus, Pro, Business, Enterprise and Education accounts, accounts of users under 18, and conversations on topics such as health, mental health and politics.
Q: Can advertisers access user conversations?
A: No, according to OpenAI. Advertisers receive only aggregate performance data, such as views and clicks.
Q: How are ChatGPT ads priced?
A: According to Unite.AI, buying is by CPM and CPC. Per Search Engine Roundtable, from November 9, 2026 new campaigns use Target CPA or Target CPC, and Max Bid and Max CPC end on January 1, 2027.
:::

## Sources

- [Testing ads in ChatGPT, OpenAI](https://openai.com/index/testing-ads-in-chatgpt/) (primary source)
- [ChatGPT Ads Arrive in Brazil as OpenAI Adds Conversion Tools and Carousels, Unite.AI](https://www.unite.ai/chatgpt-ads-arrive-in-brazil-as-openai-adds-conversion-tools-and-carousels/) (secondary; reports on the Ads Manager availability page)
- [OpenAI Updates ChatGPT Ads Bidding Options, Search Engine Roundtable](https://www.seroundtable.com/openai-updates-chatgpt-ads-bidding-options-42470.html) (secondary; reports an OpenAI email to advertisers)
- [ChatGPT Ads: Launch Dates, Markets, Ads Manager and Policy, Keywords Everywhere](https://keywordseverywhere.com/news/chatgpt-updates/chatgpt-ads/) (secondary; the site sells SEO tools)

Bidding and Ads Manager details come from secondary sources and should be confirmed in Ads Manager and OpenAI's official documentation before you plan budget.

Want to test this channel with method and measurement from day one? [Get in touch](#contato).
