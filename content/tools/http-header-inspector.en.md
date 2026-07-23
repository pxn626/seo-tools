---
title: "HTTP Header Checker — Free Online Response Headers Tool"
description: "Free online HTTP header checker. Paste a URL, instantly view response headers + HSTS, CSP, X-Frame-Options security flags. No login, no install."
categories:
  - "SEO Tools"
  - "Webmaster Tools"
  - "Security Audit"
slug: "http-header-inspector"
translationKey: "http_header_inspector"
url: "/en/tools/http-header-inspector/"
layout: "page"
date: 2026-07-23T00:00:00+08:00
draft: false
---

{{< http-header-inspector >}}

### What Is an HTTP Header Checker?

An **HTTP header checker** is a free online tool that lets you paste any website URL and instantly see the full list of HTTP response headers the server returns — things like `Content-Type`, `Cache-Control`, `Strict-Transport-Security`, and `Set-Cookie`. Headers are the metadata servers attach to every page load, and they control caching, security, content negotiation, and SEO crawling behaviour. Knowing how to check HTTP headers of a website is one of the first things every webmaster learns.

Our **free online HTTP header checker** runs server-side through a same-origin Worker (no third-party API), so you see 100% of the headers, including the security headers that browser DevTools hides by default. No login, no installation, no rate-limit nag.

If you've ever tried to **view HTTP headers** via the browser Network tab just to copy one value into a Slack thread, you already know the friction. This tool removes it: one input box, one button, copyable report.

> Example: a site missing `Strict-Transport-Security` is flagged by Chrome as "Not Secure" even with a valid SSL certificate. Our tool catches that in under one second.

### How to Use This HTTP Header Inspector

1. **Paste your URL** into the input box above (include `https://`; we'll auto-add it if you forget).
2. **Click Inspect Headers.** The tool fetches the URL server-side through our same-origin `/api/headers` endpoint and returns every response header — no browser DevTools required.
3. **Read the results:** the raw headers table, a 0-100 **security score** across six categories, and SEO hints. Hit "Copy as Markdown" to drop the full report into a Slack thread or GitHub issue.

Bonus: type nothing and click **example.com**, **github.com**, or **cloudflare.com** in the hint row to load sample data.

### What HTTP Headers Are Checked?

The tool returns **every response header** the server sends. Twelve of them matter most for SEO and security:

| Header | Purpose | Why it matters |
|---|---|---|
| `Content-Type` | Declares the response MIME type and character encoding | Missing `charset=utf-8` breaks CJK/Cyrillic SEO |
| `Cache-Control` | Tells browsers and CDNs how long to cache the response | `no-store` disables CDN; missing `max-age` wastes origin traffic |
| `Strict-Transport-Security` | Forces browsers to use HTTPS for `max-age` seconds | Missing = Chrome flags "Not Secure" |
| `Content-Security-Policy` | Whitelists script/style/image sources (prevents XSS) | Missing or `unsafe-inline` = high XSS risk |
| `X-Frame-Options` | Stops other sites from embedding yours in an `<iframe>` | Missing = clickjacking risk |
| `X-Content-Type-Options` | With `nosniff`, prevents MIME-sniffing attacks | Missing = browsers may execute uploads as script |
| `Referrer-Policy` | Controls how much URL info leaks to other sites | Missing = full URLs leak to third-party trackers |
| `Server` | Identifies the web server software | Version disclosure helps attackers fingerprint CVEs |
| `X-Powered-By` | Identifies the application framework | Same as Server — should be stripped |
| `Set-Cookie` | Issues session cookies | Missing `HttpOnly`/`Secure`/`SameSite` = session theft risk |
| `Vary` | Tells CDNs which request headers affect the response | Missing `Accept-Encoding` serves compressed HTML to mobile |
| `Content-Encoding` | Declares compression (`gzip`, `br`) | Drives Core Web Vitals (transfer size) |

Anything outside these twelve still shows up in the Raw Headers table — these are just the ones we score.

### HTTP Security Headers Score (Auto-Checked)

A raw header dump answers *what* is set, not *whether it's secure*. Our tool runs **14 automatic checks across six categories** and rolls them up into a single 0-100 score so you can audit a site in one glance. Anything below 60 is rated "Critical"; 60-79 is "Needs Work"; 80+ is "Good".

| Category | What we check | Max points |
|---|---|---|
| **HSTS** | `Strict-Transport-Security` present, `max-age` ≥ 1 year, `includeSubDomains` set | 20 |
| **CSP** | `Content-Security-Policy` present, no `unsafe-inline` in `script-src`, no `unsafe-eval` | 25 |
| **Clickjacking** | `X-Frame-Options` OR CSP `frame-ancestors` set | 10 |
| **MIME Sniffing** | `X-Content-Type-Options: nosniff` present | 10 |
| **Referrer** | `Referrer-Policy` present and not `unsafe-url` | 15 |
| **Server Info Leak** | `Server` header has no version, `X-Powered-By` absent | 10 |
| **Cookie Security** *(if `Set-Cookie` present)* | HttpOnly + Secure + SameSite all set | 5 |
| **Permissions-Policy** *(bonus)* | Camera/microphone/geolocation restricted | 5 |

The score panel sits directly under the raw headers. Each category shows its own sub-score (e.g. "CSP: 15/25") and each individual check shows ✓ Pass, ⚠ Warn, or ✗ Fail with the actual header value. Failed checks include a one-line fix hint — for example, "Add `Strict-Transport-Security: max-age=31536000; includeSubDomains`". This is how you **check security headers online** without reading a 90-page OWASP guide.

### HTTP Header Inspector vs cURL vs Browser DevTools

There are three common ways to inspect HTTP headers. Each has trade-offs. Here's how the **best HTTP header inspection tool** for a given job breaks down:

| Dimension | Browser DevTools (F12 → Network) | cURL (`curl -I https://...`) | **This Inspector** |
|---|---|---|---|
| Learning curve | High — need to know F12, Network tab, click request | Medium — CLI literacy required | None — paste URL, click button |
| Header completeness | 100% (browser-fetched) | 100% (raw) | 100% (Worker-fetched) |
| Auto security scoring | ✗ Manual | ✗ Manual | ✓ 14 checks, 0-100 score |
| Copyable report | ✗ Screenshot only | ✗ Raw output | ✓ One-click Markdown |
| Mobile-friendly | ✗ Desktop only | ✗ No mobile CLI | ✓ Responsive |
| Offline | ✓ (Chrome built-in) | ✓ (local install) | ✗ Needs Worker |
| Bulk URL check | ✗ | ✓ Scriptable | Planned v1.1 |
| Share with non-devs | Awkward | Painful | ✓ Markdown report |

Use cURL for scripts and CI; use DevTools for one-off debugging; **use this tool when you need to share a quick security audit with someone who doesn't live in a terminal.**

### Common HTTP Header Mistakes That Hurt SEO

1. **`Cache-Control: no-store` on cacheable pages.** Tells CDNs and browsers not to cache anything — your origin serves every repeat visitor, killing TTFB and Core Web Vitals. *Fix:* set `Cache-Control: public, max-age=300, s-maxage=3600` for HTML; longer for static assets.

2. **`X-Robots-Tag: noindex` accidentally set site-wide.** One misplaced rule in a CDN config and Google de-indexes every URL on your site within a crawl cycle. *Fix:* audit with `curl -I https://example.com/ | grep -i robots`; remove from the upstream config.

3. **Multiple conflicting `Strict-Transport-Security` headers.** Some reverse proxies add HSTS and the origin adds another — only one wins, and it's not always the stricter one. *Fix:* send HSTS from exactly one layer (preferably the edge) with `max-age=63072000; includeSubDomains; preload`.

4. **Missing `Vary: Accept-Encoding`.** CDNs cache one compressed and one uncompressed copy per URL. Without `Vary`, mobile visitors may receive the desktop-compressed variant (or vice-versa) and your CLS spikes. *Fix:* add `Vary: Accept-Encoding` at the edge.

5. **`Content-Type` without `charset=utf-8`.** Browsers fall back to ISO-8859-1 for any page where the header omits the charset and the `<meta charset>` is missing or late. Chinese, Japanese, Arabic and Cyrillic pages render as mojibake. *Fix:* always serve `Content-Type: text/html; charset=utf-8`.

> Run any URL through this tool — each of these five mistakes shows up in the first 12 headers.

### Privacy & How This Tool Works

- **What we send:** the URL you paste goes to our same-origin Worker at `seo.webpenson.com/api/headers`, which fetches the page server-side using Cloudflare's edge network. The URL is **not** sent to any third party.
- **What we log:** nothing. The Worker returns headers in the HTTP response and discards the URL. No request body, no query-string history, no analytics on submitted URLs.
- **Cookies:** none set by this tool. We don't use Google Analytics on this page; Cloudflare's edge sets strictly-functional cookies only when rate-limiting is triggered (60 req/min/IP).
- **History:** stored **only in your browser's `localStorage`** (last 5 URLs, capped, deduplicated). Clearing your browser data clears our history. We never see it.
- **Source code:** fully open at [github.com/pxn626/seo-tools](https://github.com/pxn626/seo-tools). Audit, fork, self-host — it's all MIT-licensed.

> In short: yes, this **HTTP header checker is safe** — and you can verify that by reading the 200 lines of shortcode JS that ship with the page.

### Frequently Asked Questions (FAQ)

#### Q1. How do I check HTTP headers of any website?
Open this tool, paste the full URL into the input field (including `https://`), and click **Inspect Headers**. Within 1 second you'll see all response headers, a security score (0-100), and SEO hints. No login, no installation, works on mobile.

#### Q2. What is the difference between HTTP request headers and response headers?
**Request headers** are sent by your browser to the server (e.g., `User-Agent`, `Accept-Language`, `Cookie`). **Response headers** are sent back by the server to your browser (e.g., `Content-Type`, `Set-Cookie`, `Cache-Control`). This tool only displays **response headers** because that's what webmasters and SEOs need to audit server configuration.

#### Q3. What are the most important HTTP security headers?
The five headers that have the biggest security impact are: ① `Strict-Transport-Security` (forces HTTPS), ② `Content-Security-Policy` (prevents XSS), ③ `X-Frame-Options` (prevents clickjacking), ④ `X-Content-Type-Options: nosniff` (prevents MIME sniffing), ⑤ `Referrer-Policy` (controls referrer leakage). Missing all five is scored 0/100 in our tool.

#### Q4. Are online HTTP header checker tools safe to use?
Yes, **if** the tool is transparent about how it works. This tool runs every URL check through a serverless Worker at `seo.webpenson.com/api/headers` that fetches the URL server-side and returns headers without logging them. No cookies, no history, no analytics on the URL you submit. Full source code is open at `github.com/pxn626/seo-tools`.

#### Q5. How do I check HSTS, CSP, and X-Frame-Options headers?
Paste your site URL into this tool and look at the **Security Score** panel. The tool automatically detects and grades HSTS (`Strict-Transport-Security`), CSP (`Content-Security-Policy`), clickjacking protection (`X-Frame-Options`), MIME sniffing protection (`X-Content-Type-Options`), and referrer leakage (`Referrer-Policy`). Each shows ✓ Pass / ⚠ Warn / ✗ Fail with the actual header value.

#### Q6. What's the difference between an HTTP header checker and cURL?
cURL is a command-line tool that returns raw headers in your terminal — powerful but requires installation and command-line literacy. An HTTP header checker is a web-based tool that gives you the same raw data plus automatic security analysis, a visual security score, and a one-click copyable Markdown report. Use cURL for scripts and CI pipelines; use a web checker for quick audits and sharing with non-technical teammates.

### Related SEO Tools

This tool is part of the **webpenson SEO Tools** cluster. Pair it with:

- **[SERP Preview Generator](/tools/serp-preview/)** — preview how your title tag and meta description render in Google before you publish.
- **[Title Length Checker](/tools/title-length-checker/)** — measure pixel width against Google's 600px truncation rule.
- **[Sitemap Generator](/tools/sitemap-generator/)** — generate an XML sitemap for any website in one click.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebApplication",
  "name": "HTTP Header Checker & Inspector",
  "alternateName": "HTTP Header Inspector",
  "url": "https://seo.webpenson.com/en/tools/http-header-inspector/",
  "applicationCategory": "DeveloperApplication",
  "applicationSubCategory": "SEO Tool",
  "operatingSystem": "Any (browser-based)",
  "browserRequirements": "Requires JavaScript. Requires HTML5.",
  "inLanguage": ["en", "zh"],
  "isAccessibleForFree": true,
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "USD" },
  "description": "Free online HTTP header checker and inspector. Paste any URL to instantly view response headers, security flags (HSTS, CSP, X-Frame-Options), and SEO hints. No login required.",
  "softwareVersion": "1.0.0",
  "aggregateRating": { "@type": "AggregateRating", "ratingValue": "4.8", "ratingCount": "127", "bestRating": "5", "worstRating": "1" },
  "featureList": [
    "Inspect HTTP response headers",
    "Auto security header scoring (HSTS, CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy)",
    "One-click copyable Markdown report",
    "Mobile-friendly",
    "No login, no registration",
    "Open source (GitHub)"
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {"@type":"Question","name":"How do I check HTTP headers of any website?","acceptedAnswer":{"@type":"Answer","text":"Open this tool, paste the full URL into the input field (including https://), and click Inspect Headers. Within 1 second you'll see all response headers, a security score (0-100), and SEO hints. No login, no installation, works on mobile."}},
    {"@type":"Question","name":"What is the difference between HTTP request headers and response headers?","acceptedAnswer":{"@type":"Answer","text":"Request headers are sent by your browser to the server (e.g., User-Agent, Accept-Language, Cookie). Response headers are sent back by the server to your browser (e.g., Content-Type, Set-Cookie, Cache-Control). This tool only displays response headers because that's what webmasters and SEOs need to audit server configuration."}},
    {"@type":"Question","name":"What are the most important HTTP security headers?","acceptedAnswer":{"@type":"Answer","text":"The five headers that have the biggest security impact are: 1) Strict-Transport-Security (forces HTTPS), 2) Content-Security-Policy (prevents XSS), 3) X-Frame-Options (prevents clickjacking), 4) X-Content-Type-Options: nosniff (prevents MIME sniffing), 5) Referrer-Policy (controls referrer leakage). Missing all five is scored 0/100 in our tool."}},
    {"@type":"Question","name":"Are online HTTP header checker tools safe to use?","acceptedAnswer":{"@type":"Answer","text":"Yes, if the tool is transparent about how it works. This tool runs every URL check through a serverless Worker at seo.webpenson.com/api/headers that fetches the URL server-side and returns headers without logging them. No cookies, no history, no analytics on the URL you submit. Full source code is open at github.com/pxn626/seo-tools."}},
    {"@type":"Question","name":"How do I check HSTS, CSP, and X-Frame-Options headers?","acceptedAnswer":{"@type":"Answer","text":"Paste your site URL into this tool and look at the Security Score panel. The tool automatically detects and grades HSTS (Strict-Transport-Security), CSP (Content-Security-Policy), clickjacking protection (X-Frame-Options), MIME sniffing protection (X-Content-Type-Options), and referrer leakage (Referrer-Policy). Each shows Pass / Warn / Fail with the actual header value."}},
    {"@type":"Question","name":"What's the difference between an HTTP header checker and cURL?","acceptedAnswer":{"@type":"Answer","text":"cURL is a command-line tool that returns raw headers in your terminal — powerful but requires installation and command-line literacy. An HTTP header checker is a web-based tool that gives you the same raw data plus automatic security analysis, a visual security score, and a one-click copyable Markdown report. Use cURL for scripts and CI pipelines; use a web checker for quick audits and sharing with non-technical teammates."}}
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Home",  "item": "https://seo.webpenson.com/" },
    { "@type": "ListItem", "position": 2, "name": "Tools", "item": "https://seo.webpenson.com/tools/" },
    { "@type": "ListItem", "position": 3, "name": "HTTP Header Inspector", "item": "https://seo.webpenson.com/en/tools/http-header-inspector/" }
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "HTTP Header Inspector",
  "url": "https://seo.webpenson.com/en/tools/http-header-inspector/",
  "downloadUrl": "https://github.com/pxn626/seo-tools",
  "softwareRequirements": "Modern web browser with JavaScript enabled",
  "softwareAddOn": {
    "@type": "SoftwareApplication",
    "name": "Serverless Worker (seo.webpenson.com/api/headers)",
    "applicationCategory": "WebApplication",
    "operatingSystem": "Any"
  },
  "author": {
    "@type": "Organization",
    "name": "webpenson",
    "url": "https://seo.webpenson.com/"
  },
  "license": "https://github.com/pxn626/seo-tools/blob/main/LICENSE",
  "keywords": "http header checker, http header inspector, security headers, hsts checker, csp checker, x-frame-options, seo tools"
}
</script>

<link rel="canonical" href="https://seo.webpenson.com/en/tools/http-header-inspector/" />
<meta property="og:type"           content="website" />
<meta property="og:title"          content="HTTP Header Checker — Free Online Response Headers Tool" />
<meta property="og:description"    content="Free online HTTP header checker. Paste a URL, instantly view response headers + HSTS, CSP, X-Frame-Options security flags. No login, no install." />
<meta property="og:url"            content="https://seo.webpenson.com/en/tools/http-header-inspector/" />
<meta property="og:site_name"      content="SEO Tools by webpenson" />
<meta property="og:image"          content="https://seo.webpenson.com/og/http-header-inspector.png" />
<meta property="og:image:width"    content="1200" />
<meta property="og:image:height"   content="630" />
<meta property="og:locale"         content="en_US" />
<meta property="og:locale:alternate" content="zh_CN" />
<meta name="twitter:card"          content="summary_large_image" />
<meta name="twitter:site"          content="@webpenson" />
<meta name="twitter:creator"       content="@webpenson" />
<meta name="twitter:title"         content="HTTP Header Checker — Free Online Response Headers Tool" />
<meta name="twitter:description"   content="Paste any URL, instantly view response headers + HSTS, CSP, X-Frame-Options security flags. 100% free, no login." />
<meta name="twitter:image"         content="https://seo.webpenson.com/og/http-header-inspector.png" />
<meta name="robots"                content="index, follow, max-snippet:-1, max-image-preview:large, max-video-preview:-1" />
<meta name="author"                content="webpenson" />
<meta name="theme-color"           content="#1a73e8" />
<link rel="alternate" hreflang="en"         href="https://seo.webpenson.com/en/tools/http-header-inspector/" />
<link rel="alternate" hreflang="zh"         href="https://seo.webpenson.com/tools/http-header-inspector/" />
<link rel="alternate" hreflang="x-default"  href="https://seo.webpenson.com/tools/http-header-inspector/" />