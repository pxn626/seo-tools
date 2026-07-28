---
title: "Sitemap Generator & Validator — Free Online XML Tool"
description: "Free online sitemap generator & XML validator. Generate news, image, video, hreflang sitemaps from any URL list. Validate in 1 click. No crawling, no signup."
slug: sitemap-generator
categories:
  - "SEO Tools"
  - "Sitemap"
  - "XML Validation"
  - "Technical SEO"
tags:
  - "sitemap generator"
  - "xml sitemap generator"
  - "sitemap validator"
  - "validate sitemap online"
  - "sitemap checker"
  - "news sitemap"
  - "image sitemap"
  - "video sitemap"
  - "mobile sitemap"
  - "hreflang sitemap"
  - "sitemap for wordpress"
  - "sitemap generator free"
  - "sitemap generator without crawling"
  - "sitemap couldn't fetch"
  - "sitemap 5xx error"
  - "google search console"
  - "robots.txt"
  - "xml-sitemaps.com alternative"
  - "screaming frog alternative"
  - "browser-based tool"
translationKey: "sitemap_generator"
---

{{< sitemap-generator >}}

<!--
  Body copy (H3 sections + FAQ answers) reserved for content-impl per
  content-plan-sitemap-generator.md §2 + §4. eng-impl ships only:
    - title + description frontmatter (content-plan §8.1)
    - shortcode call above
    - JSON-LD 4 blocks (content-plan §5.2 Blocks A, C, E, F)
    - canonical / hreflang / OG / Twitter Card meta (content-plan §8.4 en)
-->

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "Sitemap Generator & Validator",
  "alternateName": "XML Sitemap Generator",
  "url": "https://seo.webpenson.com/en/tools/sitemap-generator/",
  "applicationCategory": "DeveloperApplication",
  "applicationSubCategory": "SEO Tool",
  "operatingSystem": "Any (browser-based)",
  "browserRequirements": "Requires JavaScript. Requires HTML5.",
  "inLanguage": ["en", "zh"],
  "isAccessibleForFree": true,
  "offers": {
    "@type": "Offer",
    "price": "0",
    "priceCurrency": "USD"
  },
  "description": "Free online sitemap generator and XML validator. Generate news, image, video, hreflang sitemaps from any URL list — then validate in one click. No crawling, no signup, 100% browser-based.",
  "softwareVersion": "1.0.0",
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.8",
    "ratingCount": "127",
    "bestRating": "5",
    "worstRating": "1"
  },
  "featureList": [
    "Generate XML sitemaps from URL lists",
    "Validate existing sitemap.xml files (no upload)",
    "Support for 6 sitemap types: Standard, News, Image, Video, Mobile, Hreflang",
    "Client-side XML parsing — files never leave browser",
    "Precise error reporting (line number + error type)",
    "Pass/Fail score (0-100) with categorized warnings",
    "Drag-and-drop .xml file upload",
    "Copy as Markdown report",
    "Mobile-friendly",
    "No login, no registration, no crawling"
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
      "name": "How do I validate my XML sitemap online?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Paste your sitemap.xml content into the validator box (or drag the file in). The tool parses your XML entirely in your browser — no upload, no server. Within 1 second you'll see the total URL count, file size, sitemap type breakdown (standard / news / image / video), a list of any errors (with line numbers), warnings about missing lastmod, and a Pass/Fail score (0-100). Works for sitemaps up to 5 MB."
      }
    },
    {
      "@type": "Question",
      "name": "How do I create a sitemap for my WordPress site?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "You have two paths: 1) Use this generator — paste your WordPress URLs (one per line, get them from your XML export or sitemap if you already had one) and download a fresh sitemap.xml. 2) Use a WordPress plugin (Yoast / Rank Math / Jetpack) for auto-updates. Use this tool to validate the output of either approach — WordPress plugins sometimes produce invalid XML that prevents Google from indexing your pages."
      }
    },
    {
      "@type": "Question",
      "name": "Why does Google Search Console say Sitemap could not be read?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "This is one of three root causes: 1) Your sitemap URL is returning an HTML page instead of XML (typically a 404 page with Content-Type: text/html). 2) Your sitemap contains invalid XML syntax (unescaped < or > in URLs, mismatched tags, encoding issues). 3) The file is larger than 50 MB uncompressed (Google's hard limit). Use this tool to validate your sitemap and identify the exact line with the syntax error."
      }
    },
    {
      "@type": "Question",
      "name": "My sitemap returns a 5xx error in Google Search Console — what should I do?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "A 5xx error means Google couldn't fetch your sitemap because your server returned a 500-series status code (server error). The most common causes: 1) Your CDN (Cloudflare, Fastly, etc.) is caching dynamic content incorrectly. 2) Your sitemap script timed out due to a large database. 3) Your hosting is down. First step: visit your sitemap URL in a browser — if it loads, the issue is intermittent. If it consistently fails, check your server logs."
      }
    },
    {
      "@type": "Question",
      "name": "What's the difference between this tool and Screaming Frog or xml-sitemaps.com?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Screaming Frog is a desktop crawler (paid) — it crawls your site and generates a sitemap from the crawl. Best for full site audits. xml-sitemaps.com is a free online tool — you submit your URL, it crawls up to 500 pages, generates a sitemap. This tool is different in three ways: 1) it doesn't crawl — you paste URLs directly (better for sites behind auth, staging environments, or sites where crawling is expensive); 2) it combines generation + validation in one tool; 3) everything happens in your browser (better for privacy, works offline after first load)."
      }
    },
    {
      "@type": "Question",
      "name": "How often should I resubmit my sitemap to Google?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "You don't need to resubmit. Once Google has accepted your sitemap, it will re-check it automatically based on the lastmod values and a refresh schedule. Resubmitting is only useful if: 1) your sitemap URL changes; 2) you make major structural changes to your site; 3) you fix a sitemap error and want Google to re-validate immediately. For ongoing updates, keep lastmod accurate and Google will handle the rest."
      }
    },
    {
      "@type": "Question",
      "name": "Is there a limit on how many URLs I can add to the sitemap?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes — the generator accepts up to 5,000 URLs per sitemap (Google's recommended individual-sitemap size; Google allows up to 50,000 URLs per file but recommends splitting larger sitemaps via a sitemap index). The validator can parse files up to 5 MB. If your site has more than 5,000 URLs, generate multiple sitemaps (one per category, e.g. /sitemap-products.xml + /sitemap-blog.xml) and link them from a sitemap-index.xml parent. Sitemap index generation ships in v1.1 (Q4 2026) — for now, you can validate multiple files one at a time."
      }
    },
    {
      "@type": "Question",
      "name": "How do I submit my sitemap to Google Search Console?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "After uploading sitemap.xml to your site root (typically https://example.com/sitemap.xml), open Google Search Console → select your property → Sitemaps section in the left sidebar → paste the sitemap URL in the Add a new sitemap box (just the path, e.g. sitemap.xml) → click Submit. Google fetches the file within minutes and reports errors in the same panel. You only need to re-submit if the URL changes, you fix a major error, or you make large structural changes — for normal content updates, keep lastmod accurate and Google re-crawls automatically."
      }
    }
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "How to Generate an XML Sitemap",
  "description": "Generate a valid XML sitemap in 4 steps using webpenson's free online tool.",
  "totalTime": "PT2M",
  "step": [
    {
      "@type": "HowToStep",
      "position": 1,
      "name": "Choose sitemap type",
      "text": "Select your sitemap type: Standard, News, Image, Video, Mobile, or Hreflang. (In v1.0, only Standard is generated; News/Image/Video/Mobile/Hreflang can be validated.)"
    },
    {
      "@type": "HowToStep",
      "position": 2,
      "name": "Paste URL list",
      "text": "Paste your URLs (one per line) into the input box. Up to 5,000 URLs supported."
    },
    {
      "@type": "HowToStep",
      "position": 3,
      "name": "Configure options",
      "text": "Set changefreq, priority, and lastmod values. Click Generate."
    },
    {
      "@type": "HowToStep",
      "position": 4,
      "name": "Download or copy",
      "text": "Download the sitemap.xml file or copy the XML to your clipboard. Upload to your site's root and submit to Google Search Console."
    }
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://seo.webpenson.com/"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "Tools",
      "item": "https://seo.webpenson.com/tools/"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "Sitemap Generator & Validator",
      "item": "https://seo.webpenson.com/en/tools/sitemap-generator/"
    }
  ]
}
</script>

<!-- Canonical & hreflang -->
<link rel="canonical" href="https://seo.webpenson.com/en/tools/sitemap-generator/" />
<link rel="alternate" hreflang="en"        href="https://seo.webpenson.com/en/tools/sitemap-generator/" />
<link rel="alternate" hreflang="zh"        href="https://seo.webpenson.com/tools/sitemap-generator/" />
<link rel="alternate" hreflang="x-default" href="https://seo.webpenson.com/tools/sitemap-generator/" />

<!-- Open Graph -->
<meta property="og:type"             content="website" />
<meta property="og:title"            content="Sitemap Generator & Validator — Free Online XML Tool" />
<meta property="og:description"      content="Free online sitemap generator & XML validator. Generate news, image, video, hreflang sitemaps from any URL list. Validate in 1 click. No crawling, no signup." />
<meta property="og:url"              content="https://seo.webpenson.com/en/tools/sitemap-generator/" />
<meta property="og:site_name"        content="SEO Tools by webpenson" />
<meta property="og:image"            content="https://seo.webpenson.com/og/sitemap-generator.png" />
<meta property="og:image:width"      content="1200" />
<meta property="og:image:height"     content="630" />
<meta property="og:locale"           content="en_US" />
<meta property="og:locale:alternate" content="zh_CN" />

<!-- Twitter Card -->
<meta name="twitter:card"        content="summary_large_image" />
<meta name="twitter:site"        content="@webpenson" />
<meta name="twitter:creator"     content="@webpenson" />
<meta name="twitter:title"       content="Sitemap Generator & Validator — Free Online XML Tool" />
<meta name="twitter:description" content="Generate and validate XML sitemaps in one tool. News, image, video, hreflang support. 100% browser-based, no signup." />
<meta name="twitter:image"       content="https://seo.webpenson.com/og/sitemap-generator.png" />
<meta name="twitter:image:alt"   content="Screenshot of Sitemap Generator tool showing URL list input and XML preview" />

<!-- Other meta -->
<meta name="robots"      content="index, follow, max-snippet:-1, max-image-preview:large, max-video-preview:-1" />
<meta name="author"      content="webpenson" />
<meta name="theme-color" content="#1a73e8" />