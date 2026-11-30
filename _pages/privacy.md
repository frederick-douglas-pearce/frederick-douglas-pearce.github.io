---
layout: page
title: privacy
permalink: /privacy/
description: What this site measures, why it needs no cookie banner, and how to opt out.
nav: false
---

This is a personal site. It runs no advertising, sells nothing, and has no account
system, so there is nothing here that needs to know who you are. The only data
collected is traffic measurement, described in full below.

## Analytics

Traffic is measured with [Umami](https://umami.is/), a privacy-focused analytics
service, hosted on Umami Cloud. It is **cookieless**: it stores nothing on your
device, and for that reason this site shows no cookie-consent banner.

For each pageview, Umami records:

- the address of the page you viewed and the page's title
- any campaign tags on the link that brought you here, and any click codes that
  advertising and social media services add to links, both of which Umami also
  records on their own
- the address of the page you came from (the referrer). For a link from another
  site, including the election
  [dashboard](https://explore.us-presidential-election-center.org), browsers
  usually send only that site's address.
  For a page on this site, it is the full address, which carries nothing beyond the
  campaign tags and click codes on the link that brought you here.
- the name of the site the page is on, which tells this site's pages from the
  dashboard's
- your browser, operating system and device type
- your screen size and your browser's language setting
- your approximate location, worked out from your IP address: your country, region
  (such as a state or province) and city

Umami tells one browser's pageviews apart from another's by a hash: a one-way code
made from your IP address, your browser's user agent (the description of your
browser and device that it sends with each request), the site's ID in Umami, and a
value that Umami, by default, changes each month. Until that value changes, what
you do on this site, on this visit or a later one, shares one code. After it
changes, your browser gets a new code, which Umami does not link to the old one.
This site and the dashboard at explore.us-presidential-election-center.org share
one site ID in Umami, so your visits to both can share one code.

Your IP address is used to make that code and to work out your approximate
location, and Umami does not store it with what it records. Umami's documentation
says the address may also be recorded in operational or security logs kept by Umami
or the companies that host its service, separate from what it records for this
site.

Nothing collected is sold, shared, or joined with anything else. Umami Cloud's free
plan keeps six months of history, after which the data ages out.

If you would rather not be counted, an ad blocker or privacy extension that blocks
`cloud.umami.is` will do it, and nothing on this site breaks when the script fails
to load.

## Search engines

Search performance — which queries surface this site and how often — comes from
Google Search Console and Bing Webmaster Tools. Those services report on pages
already in their own public index; they receive nothing from this site beyond a
verification tag proving I own the domain.

## Hosting

The site is served by [GitHub Pages](https://pages.github.com/). Like any web host,
GitHub processes request data, including IP addresses, in the course of serving
pages. That is outside my control and is covered by
[GitHub's privacy statement](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement).

## Contact

Questions about any of this, or a request to have something removed, can be sent to
me by [email](mailto:{{ site.data.socials.email | encode_email }}).
