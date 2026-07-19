---
title: "Internal Link Analyzer"
seo_title: "Internal Link Analyzer — Find Broken Links & Orphan Pages"
description: "Free internal link analyzer. Audit broken internal links, anchor text distribution, orphan pages, and click depth. Runs in your browser, no login, no data stored."
keywords:
  - internal link analyzer
  - internal link checker
  - broken internal links
  - anchor text analyzer
  - orphan pages finder
  - internal linking audit
  - site link structure
  - on-page seo
tags:
  - seo
  - audit
  - on-page seo
  - internal linking
categories:
  - SEO Audit
weight: 24
translationKey: tool-internal-link-analyzer
isotope_class: seo-audit
canonical: "https://www.webpenson.com/tools/internal-link-analyzer/"
showToc: true
summary: "Audit internal links, broken URLs, anchor text, and orphan pages — instantly, in your browser."
---

# Internal Link Analyzer

Audit internal links, broken URLs, anchor text, and orphan pages — instantly, in your browser.

## Audit your internal linking in seconds

The Internal Link Analyzer crawls any public URL and maps your site's internal link structure in real time. It flags broken links (4xx and 5xx responses plus long redirect chains), surfaces orphan pages that no other page links to, measures click depth from the homepage, and breaks down anchor text distribution so you can spot over-optimized or generic anchors before they become a problem.

Run it after a site migration, when pruning old content, or as part of a routine SEO audit. The crawl runs entirely in your browser — your URLs stay private, no login is required, and nothing is sent to a backend.

Before you audit links, make sure the rest of your on-page basics are solid: pair this tool with the [Title Length Checker](/tools/title-length-checker/) and the [Meta Description Optimizer](/tools/meta-description-optimizer/) so every landing page is tight on both structure and copy.

## What it checks

- **Broken internal links** — HTTP 4xx and 5xx responses, plus redirect chains longer than one hop.
- **Orphan pages** — URLs with zero internal inbound links that can only be discovered through your XML sitemap or external backlinks.
- **Click depth** — how many clicks it takes to reach each page from the homepage (flags anything 4+ clicks deep).
- **Anchor text distribution** — exact-match, partial-match, branded, generic ("click here"), and empty anchors.
- **Link graph** — a visual map of how pages connect, exportable as CSV for your team.

## How to use it

1. Paste your homepage URL into the field above.
2. Adjust crawl depth and exclusions (for example, skip `/admin` or `/cart`).
3. Click **Analyze**. The crawl runs for up to 200 pages by default.
4. Review the report — broken links and orphans appear first.
5. Export the full link graph as CSV for your team.

If your [robots.txt](/tools/robots-txt-generator/) is blocking the crawler, fix that first or the audit will return empty. After cleanup, preview the rebuilt snippet in our [SERP Preview](/tools/serp-preview/) tool to confirm titles and meta still render correctly, and validate the schema you added during the fix with the [Schema Markup Generator](/tools/schema-markup-generator/).

## FAQ

### What is an internal link audit?

An internal link audit is a systematic check of every link that points from one page on your site to another page on the same domain. It surfaces broken links, orphan pages, anchor text issues, and structural problems that waste crawl budget and weaken rankings.

### How often should I run an internal link audit?

Run a full audit every quarter, and a quick spot-check after any major content change, site migration, or redirect cleanup. Sites above 5,000 pages usually benefit from monthly audits since new orphans appear quickly and old redirects break without warning.

### What's the difference between an orphan page and a deep page?

An orphan page has zero internal inbound links — search engines can only find it through your XML sitemap or external backlinks. A deep page is reachable but buried, requiring four or more clicks from the homepage. Orphans are the higher-priority fix because they get crawled far less often.

### Does anchor text really matter for SEO?

Yes. Anchor text gives search engines context about the target page. Heavy use of generic anchors like "click here" or "read more" wastes that signal, and over-optimized exact-match anchors can look manipulative. A healthy distribution mixes branded, topical, and descriptive anchors.

### Will this tool crawl my staging site?

Yes — any public URL works. If your staging environment is behind authentication or IP allow-listing, expose a crawl token temporarily, or run a desktop crawler like Screaming Frog on a local HTML export instead. Either approach keeps production untouched.

### Is my data sent to a server?

No. The crawl runs entirely in your browser. URLs, results, and exports never leave your machine — you can confirm this in browser devtools, since there is no `fetch`, `XHR`, or WebSocket call to any external endpoint during or after the audit.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebApplication",
  "name": "Internal Link Analyzer",
  "applicationCategory": "SEOApplication",
  "operatingSystem": "Any",
  "browserRequirements": "Requires modern browser with JavaScript enabled",
  "offers": {
    "@type": "Offer",
    "price": "0",
    "priceCurrency": "USD"
  },
  "description": "Audit internal links, broken URLs, anchor text distribution, and orphan pages — directly in your browser.",
  "url": "https://www.webpenson.com/tools/internal-link-analyzer/",
  "isAccessibleForFree": true,
  "featureList": [
    "Broken internal link detection",
    "Orphan page finder",
    "Click depth analysis",
    "Anchor text distribution",
    "Exportable link graph (CSV)",
    "Runs entirely client-side"
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What is an internal link audit?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "An internal link audit is a systematic check of every link that points from one page on your site to another page on the same domain. It surfaces broken links, orphan pages, anchor text issues, and structural problems that waste crawl budget and weaken rankings."
      }
    },
    {
      "@type": "Question",
      "name": "How often should I run an internal link audit?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Run a full audit every quarter, and a quick spot-check after any major content change, site migration, or redirect cleanup. Sites above 5,000 pages usually benefit from monthly audits since new orphans appear quickly and old redirects break without warning."
      }
    },
    {
      "@type": "Question",
      "name": "What's the difference between an orphan page and a deep page?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "An orphan page has zero internal inbound links — search engines can only find it through your XML sitemap or external backlinks. A deep page is reachable but buried, requiring four or more clicks from the homepage. Orphans are the higher-priority fix because they get crawled far less often."
      }
    },
    {
      "@type": "Question",
      "name": "Does anchor text really matter for SEO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Anchor text gives search engines context about the target page. Heavy use of generic anchors like 'click here' or 'read more' wastes that signal, and over-optimized exact-match anchors can look manipulative. A healthy distribution mixes branded, topical, and descriptive anchors."
      }
    },
    {
      "@type": "Question",
      "name": "Will this tool crawl my staging site?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes — any public URL works. If your staging environment is behind authentication or IP allow-listing, expose a crawl token temporarily, or run a desktop crawler like Screaming Frog on a local HTML export instead. Either approach keeps production untouched."
      }
    },
    {
      "@type": "Question",
      "name": "Is my data sent to a server?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. The crawl runs entirely in your browser. URLs, results, and exports never leave your machine — you can confirm this in browser devtools, since there is no fetch, XHR, or WebSocket call to any external endpoint during or after the audit."
      }
    }
  ]
}
</script>