---
title: "Time to live: DNS hosting comes to .gov"
layout: layouts/post
date: 2026-12-10
author: Cameron Dixon
excerpt: Free, built-in DNS, now in private preview
tags:
  - posts
  - New feature
  - DNS
---

Until recently, getting a .gov domain was only half the job: governments also had to find someone to run their DNS, something commercial registrars handle invisibly.

DNS hosting is now built into the .gov registrar and **available to select organizations getting their first .gov domain**. We plan to offer it to everyone in summer 2027.

## Queries and inquiries

For a domain to be used on the internet, it needs a Domain Name System (DNS) name server to answer authoritatively on its behalf. Most people don’t run their own name servers. They use a [DNS hosting service](../domains/dns-hosting/) – usually the one offered by their registrar, the place they procured their domain.

Modern registrars host a domain’s DNS by default and they typically do it for free. Because it’s the norm and is costless, most users don’t think a whole lot about DNS hosting. They only know they can easily set DNS records in a nice web interface.

This simple experience hasn’t been the case for those moving to .gov. Officials had to arrange a DNS service elsewhere, leaving them asking questions like:

- **What?** Upon getting a .gov domain, a user is immediately faced with   the problem of needing to know *what DNS is* and *what they should do about it*. This is especially true for those who don’t think of their organization in enterprise terms and may have little or no IT support.

- **Where and how much?** Those new to DNS, not grasping the central role it plays in their online security and resilience, often make suboptimal choices that plant the seeds of future incidents. They typically need to weigh solutions to procure, and the acquisition process is notoriously cumbersome for public sector orgs, never mind the cost.

- **Huh?** Many governments come to us knowing only that they want a .gov website or email address, and we don’t even provide those things. That we didn’t offer DNS hosting meant users had to manage their *domain and DNS* in different places, and that complexity regularly causes confusion.

All of this adds up to .gov domains that get registered but not used. Almost 9% of domains approved in fiscal year 2025 (about 333 domains) still don’t have name servers more than a year later.

## The start of authority

We want the public to see a .gov domain when they interact with their government online, so we made it easier for governments to start using a .gov domain.

We [acquired](https://sam.gov/workspace/contract/opp/84b13553be9643f6bd143480a4567352/view)access to a leading vendor’s authoritative DNS service and developed infrastructure to "white label" it, abstracting the underlying setup from our users. We also designed a simple interface to manage DNS records and refined it through multiple rounds of usability testing.

Users can easily:

* Add, modify, or delete a record
* See a textual preview of the record they’re creating
* Leave a comment about the record for future reference (so the next
  person knows why a record exists, even after staff turnover)

<figure style="margin-left:0px !important;">
<img alt="A webform titled "Manage DNS records" shows a page with several fields. The fields are "Type", "Name", "IPv4 address", "TTL" and "Comment". The Comment field says "This is a comment. It's only see by domain managers and isn't published to DNS." src="../../uploads/images/dns-webform.png" title="Screenshot of a new DNS record being created in the .gov registrar" style="border: 1px solid;"/>
<figcaption style="font-style: italic; text-align:center; font-size:0.9em;">Screenshot of a new DNS record being created in the .gov registrar</figcaption>
</figure>

Right now, we’re focused on simple, single-domain management. There are a few limitations of our offering:

* **You cannot disable DNS hosting on your own or set different name server records**. The process for switching to our service or to a different provider is under active development. This is a primary reason we’re turning on DNS hosting only for new domains.
* **Only A, AAAA, CNAME, MX, TXT and PTR records are currently available**. We intend to add all common DNS resource records.
* **DNSSEC isn’t supported yet**. We’re targeting spring 2027.

We’ve architected DNS hosting so we can change backend providers without registrants noticing. Every domain points to name servers under `dns.gov`, a name we control, so a provider change never means asking thousands of governments to update their settings. And because the IP addresses behind those name servers belong to us, not the vendor, we can take them with us.

## We hold these name servers to be self-evident

DNS hosting frees governments from needing to set up DNS elsewhere. This liberty is reflected in the hostnames we chose for the dns.gov name servers that get assigned to domains: each label is an expressive word from the Declaration of Independence.

Each domain is randomly assigned one of these five sets of name servers, where each hostname follows the form `<name>.dns.gov`:

| Set | Hostnames |
| :-- | :-------- |
|  1  |  `equal`, `nature`, `respect`, `self-evident`, `truths` |
|  2  |  `happiness`, `just`, `liberty`, `life`, `pursuit` |
|  3  |  `formidable`, `kindred`, `principles`, `prudence`, `safety` |
|  4  |  `friends`, `peace`, `rectitude`, `supreme`, `united` |
|  5  |  `fortune`, `honor`, `independent`, `protection`, `providence` |

## What’s next in the zone

Most governments new to .gov aren’t new to the internet -- they’re migrating from a .org, .us, or .com domain, where their registrar hosts DNS. By offering DNS hosting, we are removing a major point of friction between getting a .gov domain and actually launching a website or migrating email.

Up next, we plan to expand availability to new domains and existing ones that want to switch to our DNS hosting service. Eventually, we want to allow domains to use us as a secondary DNS provider. We also intend to support users in making more secure DNS choices. This might include, for example, nudges on setting email authentication records or adding friction to make insecure actions harder to take.

This work positions us, with our colleagues in CISA, to conduct more impactful defensive cybersecurity work. This can include spotting risky configurations, like records pointing at cloud resources that no longer exist, and warning governments before someone else claims them.

If you’re from the government, we’re here to help. Our registrar, including all the code for DNS hosting, is [open source](https://github.com/cisagov/manage.get.gov/). You can follow our progress in our [roadmap](https://github.com/orgs/cisagov/projects/100/views/1) and [contact us](https://get.gov/contact/) with any questions.
