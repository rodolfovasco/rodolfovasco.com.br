---
title: SPF, DKIM and DMARC: what Gmail, Yahoo, Outlook require
description: Sending marketing email at volume? Learn what SPF, DKIM and DMARC do, what Yahoo and Outlook require from bulk senders, and a checklist for your domain.
slug: spf-dkim-dmarc-gmail-yahoo-outlook-requirements
date: 2026-11-30
updated: 2026-11-30
category: martech
summary: SPF, DKIM and DMARC are the three DNS records that prove an email really came from your domain. Gmail, Yahoo and Outlook expect this authentication from high-volume senders. Start with SPF and DKIM passing, DMARC at p=none or stricter, and a simple unsubscribe.
---

**SPF, DKIM and DMARC are three DNS records that prove an email really came from your domain and was not altered on the way.** The major mailbox providers now expect them from anyone sending email at volume, and a campaign without them risks landing in spam or being rejected.

If you run email marketing, CRM or automation, this is no longer only an IT task. Authentication decides whether your list receives the message. This guide explains each record, summarizes what Yahoo and Outlook publish, and gives you a checklist for your domain.

## What are SPF, DKIM and DMARC?

According to Yahoo's sender guidance, they work like this:

- **SPF** lets a domain list which IP addresses are authorized to send email for it.
- **DKIM** signs the message so the receiver can verify the content was not changed in transit.
- **DMARC** states that the message is protected by DKIM, SPF or both, and tells the receiving provider what to do if neither passes.

In practice: SPF says who may send, DKIM proves the message is intact, and DMARC sets the policy and gives you visibility. A common mistake is assuming one of them is enough.

## Who counts as a bulk sender?

The threshold differs by provider, and not all of them publish a number.

| Provider | What the sources say |
|---|---|
| Outlook.com (Hotmail, Live, Outlook) | Microsoft refers to domains sending over 5,000 emails per day to Outlook.com consumer accounts. In effect from May 5, 2025. |
| Yahoo | Yahoo's guide gives no volume. Tool vendors say Yahoo does not publish a numeric limit. |
| Gmail | Secondary sources mention about 5,000 messages or more per day to Gmail accounts, counting every stream from the domain. I could not read Google's official page for this research. |

Two cautions. First, volume counts the whole domain: marketing, transactional and internal mail all add up, according to the market sources. Second, even below the threshold, authenticating is good practice, and Yahoo applies part of its rules to all senders.

## What does each provider require?

**Outlook.com (Microsoft).** In its official announcement, Microsoft lists SPF and DKIM as must-pass and DMARC at p=none at least, aligned with SPF or DKIM, preferably both. Non-compliant messages are rejected with error 550 5.7.515, which says the sending domain does not meet the required authentication level. Microsoft's own text still mentions routing to the junk folder in one passage, so confirm the behavior in your own monitoring. A working unsubscribe link appears as a recommendation, not a requirement.

**Yahoo.** Yahoo's guide asks for, among other things:

- SPF and DKIM authentication, and DMARC at p=none at least, passing;
- the From domain aligned with the SPF or DKIM domain;
- valid forward and reverse DNS for the sending IPs;
- a working list-unsubscribe header with one-click support, plus a visible link in the body, with requests honored within 2 days;
- a spam rate below 0.3%.

**Gmail.** Market sources summarize similar requirements: SPF, DKIM, DMARC, one-click unsubscribe on marketing mail and a low spam rate, with 0.3% as the ceiling and a goal below 0.1%. Since I did not read Google's official page, treat these numbers as a reference and confirm them in Google's sender documentation.

## What is alignment, and why does it break campaigns?

Alignment means the domain in the From header matches (or belongs to the same family as) the domain that passed SPF or DKIM. Yahoo asks for alignment with one of the two, and Microsoft prefers both.

The typical failure happens when an email platform sends on behalf of your brand using its own domain. SPF passes, but for the platform's domain, and DMARC fails. The fix is usually to set up a custom sending domain in the platform, with DKIM signing as your domain.

## How do you set it up, step by step?

1. **List everything that sends email as your domain:** the email marketing platform, CRM, sales system, support desk, site notifications.
2. **Configure SPF** with all authorized senders in a single SPF record per domain.
3. **Enable DKIM in each tool** using your domain, and publish the keys in DNS.
4. **Publish DMARC at p=none** with an address to receive reports. That is the minimum Yahoo and Microsoft ask for.
5. **Read the reports for a few weeks** and fix the senders that fail.
6. **Only then tighten the policy** to quarantine and later reject, once every legitimate stream passes. One market source notes that p=none only monitors and does not protect against spoofing of your domain.
7. **Set up one-click unsubscribe** and process requests within 2 days.

## Common mistakes

- **Having DMARC without reading the reports.** p=none with no review is just a DNS record.
- **Forgetting a system that sends email.** The forgotten tool becomes the sender that fails.
- **More than one SPF record on a domain.** There should be one, with every sender in it.
- **Moving to reject too early.** You may block legitimate email.
- **Ignoring the spam rate.** Authentication helps, but user complaints still weigh.

## How do you know it is working?

Send a test message to accounts at the main providers and check in the headers that SPF, DKIM and DMARC show as passed. Then follow the DMARC reports and the providers' reputation dashboards. The business question stays the same: does the campaign reach the inbox and get replies? If you already measure marketing results, see also [AI traffic in GA4: how to measure ChatGPT and Gemini](/en/articles/ai-traffic-in-ga4-how-to-measure/) for a fuller view of what reaches your site.

## Quick questions

:::faq
Q: Do I need DMARC if I send few emails?
A: The volume rules target bulk senders, but Yahoo applies part of its rules to everyone, and authenticating is good practice at any volume.

Q: Is p=none enough?
A: To meet the minimum cited by Yahoo and Microsoft, yes. But p=none only monitors and does not stop others from spoofing your domain. Tighten the policy after reviewing reports.

Q: If SPF and DKIM pass, does DMARC pass?
A: Not necessarily. DMARC requires the From domain to align with the SPF or DKIM domain.

Q: Is one-click unsubscribe mandatory?
A: Yahoo requires the one-click header for marketing mail. Microsoft treats a working unsubscribe as a recommendation. Either way, it is what users expect.

Q: Why was my email rejected at Outlook?
A: Error 550 5.7.515 means the sending domain does not meet the required authentication level. Review SPF, DKIM and DMARC.
:::

## Sources

- [Yahoo: Sender best practices](https://senders.yahooinc.com/best-practices/) (primary source)
- [Microsoft: Outlook's new requirements for high-volume senders](https://techcommunity.microsoft.com/blog/microsoftdefenderforoffice365blog/strengthening-email-ecosystem-outlooks-new-requirements-for-high%E2%80%90volume-senders/4399730) (primary source)
- [dmarc.com: Gmail and Yahoo's sender requirements, explained](https://dmarc.com/en/blog/gmail-yahoo-sender-requirements) (the company sells a DMARC tool)
- [DMARCguard: Google, Yahoo & Microsoft DMARC Requirements](https://dmarcguard.io/blog/google-yahoo-dmarc-requirements/) (the company sells a DMARC tool)
- [MarkRelay: Bulk Sender Requirements](https://markrelay.com/research/bulk-sender-requirements-gmail-yahoo-outlook) (the company sells an email product)

The Gmail information comes from secondary sources. Confirm it in Google's official documentation before deciding.

Want to organize email and martech in your operation? [Get in touch](#contato).
