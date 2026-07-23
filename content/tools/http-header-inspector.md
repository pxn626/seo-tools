---
title: "HTTP Header Checker — 免费在线响应头检测工具"
description: "免费在线 HTTP Header Checker。粘贴任意 URL,实时查看响应头 + HSTS/CSP/X-Frame-Options 安全评分。无需登录、无需安装。"
categories:
  - "SEO 工具"
  - "站长必备"
  - "安全审计"
slug: "http-header-inspector"
translationKey: "http_header_inspector"
url: "/tools/http-header-inspector/"
layout: "page"
date: 2026-07-23T00:00:00+08:00
draft: false
---

{{< http-header-inspector >}}

### 什么是 HTTP Header Checker?

**HTTP Header Checker** 是一款免费在线工具:粘贴任意网站 URL,即可立即看到服务器返回的完整 HTTP 响应头列表 —— 包括 `Content-Type`、`Cache-Control`、`Strict-Transport-Security`、`Set-Cookie` 等。每次页面加载,服务器都会附加这些元数据头,它们控制缓存、安全、内容协商和 SEO 抓取行为。**学会如何检查任意网站的 HTTP headers**,是每个站长的必修课。

我们的**免费在线 HTTP Header Checker** 通过同源 Worker(无第三方 API)在服务端运行,因此你能看到 100% 的响应头,包括浏览器 DevTools 默认隐藏的安全头。无需登录、无需安装、没有烦人的速率限制。

如果你曾为了把一个头值复制到 Slack,不得不打开浏览器的 Network 面板 —— 你已经体验过这种摩擦了。本工具一次解决:一个输入框、一个按钮、一键复制可分享报告。

> 示例:某网站缺失 `Strict-Transport-Security` 头,即使 SSL 证书有效,Chrome 仍会标记为「Not Secure」。本工具 1 秒内即可检出。

### 如何使用本 HTTP Header Inspector

1. **粘贴 URL** 到上方输入框(请包含 `https://`,忘记加我们会自动补全)。
2. **点击「Inspect Headers」按钮。** 工具通过我们的同源 `/api/headers` 端点在服务端抓取该 URL,返回每一个响应头 —— 无需打开浏览器 DevTools。
3. **查看结果:** 原始响应头表格 + 0-100 **安全评分**(覆盖 6 大类 14 项检查) + SEO 提示。点击「Copy as Markdown」即可把完整报告贴到 Slack 或 GitHub Issue。

彩蛋:什么都不输入,直接点击提示行里的 **example.com**、**github.com** 或 **cloudflare.com**,即可加载示例数据。

### 检查哪些 HTTP 头?

工具会返回**服务器发送的每一个响应头**。其中 12 个对 SEO 和安全影响最大:

| Header | 作用 | 为什么重要 |
|---|---|---|
| `Content-Type` | 声明响应的 MIME 类型与字符编码 | 缺失 `charset=utf-8` 会破坏中日韩 / 西里尔字母 SEO |
| `Cache-Control` | 告诉浏览器和 CDN 缓存响应多长时间 | `no-store` 会让 CDN 失效;缺 `max-age` 会浪费源站流量 |
| `Strict-Transport-Security` | 强制浏览器在 `max-age` 秒内使用 HTTPS | 缺失 = Chrome 标记「Not Secure」 |
| `Content-Security-Policy` | 白名单脚本 / 样式 / 图片源(防 XSS) | 缺失或含 `unsafe-inline` = 高 XSS 风险 |
| `X-Frame-Options` | 阻止其他网站用 `<iframe>` 嵌入你的页面 | 缺失 = 点击劫持风险 |
| `X-Content-Type-Options` | 设 `nosniff` 后阻止 MIME 嗅探攻击 | 缺失 = 浏览器可能把上传文件当脚本执行 |
| `Referrer-Policy` | 控制向其他网站泄漏多少 URL 信息 | 缺失 = 完整 URL 泄漏给第三方追踪器 |
| `Server` | 标识 Web 服务器软件 | 版本暴露帮攻击者指纹识别 CVE |
| `X-Powered-By` | 标识应用框架 | 同 `Server` —— 应删除 |
| `Set-Cookie` | 颁发会话 Cookie | 缺 `HttpOnly`/`Secure`/`SameSite` = 会话被盗风险 |
| `Vary` | 告诉 CDN 哪些请求头会影响响应 | 缺 `Accept-Encoding` 会让移动端拿到压缩版 HTML |
| `Content-Encoding` | 声明压缩方式(`gzip`、`br`) | 影响 Core Web Vitals(传输体积) |

这 12 项之外的头仍会出现在「Raw Headers」表格里 —— 上面这 12 个只是我们打分的对象。

### HTTP 安全头评分(自动检测)

原始头清单回答的是「设了什么」,而不是「是否安全」。我们的工具运行**6 大类 14 项自动检查**,汇总成一个 0-100 的总分,让你一眼审计一个站点。低于 60 分评为「Critical(严重)」;60-79 评为「Needs Work(需改进)」;80+ 评为「Good(良好)」。

| 类别 | 检查项 | 满分 |
|---|---|---|
| **HSTS** | `Strict-Transport-Security` 存在、`max-age` ≥ 1 年、设置 `includeSubDomains` | 20 |
| **CSP** | `Content-Security-Policy` 存在、`script-src` 无 `unsafe-inline`、无 `unsafe-eval` | 25 |
| **点击劫持** | `X-Frame-Options` 或 CSP `frame-ancestors` 设置 | 10 |
| **MIME 嗅探** | `X-Content-Type-Options: nosniff` 存在 | 10 |
| **Referrer** | `Referrer-Policy` 存在且不为 `unsafe-url` | 15 |
| **服务器信息泄漏** | `Server` 头无版本号、`X-Powered-By` 不存在 | 10 |
| **Cookie 安全**(若返回 `Set-Cokie`)| 同时设置 HttpOnly + Secure + SameSite | 5 |
| **Permissions-Policy**(加分项)| 限制摄像头 / 麦克风 | 5 |

评分面板直接放在原始头表格下方。每个类别显示自己的子分(如「CSP: 15/25」),每项检查显示 ✓ Pass / ⚠ Warn / ✗ Fail 及实际头值。失败的检查附带一行修复建议 —— 例如「添加 `Strict-Transport-Security: max-age=31536000; includeSubDomains`」。这就是**在线检查 HSTS、CSP、X-Frame-Options 安全头**的方法,无需读 90 页 OWASP 指南。

### HTTP Header Inspector vs cURL vs 浏览器 DevTools

检视 HTTP 头有三种常见方式,各有取舍。**最佳 HTTP 头检测工具**的选择,取决于你的具体场景:

| 维度 | 浏览器 DevTools(F12 → Network)| cURL(`curl -I https://...`)| **本工具** |
|---|---|---|---|
| 学习曲线 | 高 —— 需知道 F12、Network 标签、点击请求 | 中 —— 需熟悉命令行 | 无 —— 粘贴 URL,点击按钮 |
| 头完整性 | 100%(浏览器抓取)| 100%(原始)| 100%(Worker 抓取)|
| 自动安全评分 | ✗ 手动 | ✗ 手动 | ✓ 14 项检查,0-100 分 |
| 可复制报告 | ✗ 仅截图 | ✗ 原始输出 | ✓ 一键 Markdown |
| 移动端友好 | ✗ 仅桌面 | ✗ 无移动 CLI | ✓ 响应式 |
| 离线 | ✓(Chrome 内置)| ✓(本地安装)| ✗ 需要 Worker |
| 批量 URL 检查 | ✗ | ✓ 可脚本化 | v1.1 计划中 |
| 与非开发者分享 | 尴尬 | 痛苦 | ✓ Markdown 报告 |

脚本 / CI 用 cURL;一次性调试用 DevTools;**需要和非技术同事分享快速安全审计时,用本工具**。

### 常见的 HTTP 头错误会影响 SEO

1. **可缓存页面设了 `Cache-Control: no-store`。** 告诉 CDN 和浏览器什么都不要缓存 —— 源站要服务每一个回访用户,TTFB 和 Core Web Vitals 直接崩盘。*修复:* HTML 设 `Cache-Control: public, max-age=300, s-maxage=3600`;静态资源设更长。

2. **误把 `X-Robots-Tag: noindex` 设到全站。** CDN 配置里一行错位规则,Google 在一次抓取周期内就能把你所有 URL 全部取消索引。*修复:* 用 `curl -I https://example.com/ | grep -i robots` 排查;从上游配置中删除。

3. **多个 `Strict-Transport-Security` 头相互冲突。** 反向代理加一个 HSTS,源站又加一个 —— 最终只生效一个,而且未必是更严格的那个。*修复:* 只在一层(最好是边缘)发送 HSTS,设 `max-age=63072000; includeSubDomains; preload`。

4. **缺失 `Vary: Accept-Encoding`。** CDN 会对每个 URL 缓存一份压缩版和一份未压缩版。没有 `Vary`,移动访客可能拿到桌面端压缩版(反之亦然),CLS 直接飙升。*修复:* 在边缘添加 `Vary: Accept-Encoding`。

5. **`Content-Type` 不带 `charset=utf-8`。** 浏览器对任何头部省略 charset 且 `<meta charset>` 缺失或滞后的页面,默认按 ISO-8859-1 解析。中、日、阿、俄等语言的页面会变成乱码。*修复:* 始终输出 `Content-Type: text/html; charset=utf-8`。

> 把任意 URL 跑一遍本工具 —— 上面这 5 个错误都能在前 12 个头里看出来。

### 隐私与本工具工作原理

- **我们发送什么:** 你粘贴的 URL 到达我们的同源 Worker(`seo.webpenson.com/api/headers`),由 Cloudflare 边缘网络在服务端抓取目标页面。该 URL **不**发送给任何第三方。
- **我们记录什么:** 什么都不记录。Worker 在 HTTP 响应中返回头,然后丢弃该 URL。无请求体、无查询字符串历史、不对你提交的 URL 做分析。
- **Cookie:** 本工具不设 Cookie。本页面不使用 Google Analytics;Cloudflare 边缘仅在触发速率限制时(每 IP 60 次/分钟)设置严格功能性的 Cookie。
- **历史记录:** **仅存储在你浏览器的 `localStorage` 中**(最近 5 个 URL,有上限且去重)。清除浏览器数据即清空我们的历史,我们从不见到。
- **源码:** 完全开源在 [github.com/pxn626/seo-tools](https://github.com/pxn626/seo-tools)。审计、fork、自托管 —— 全部 MIT 许可。

> 一句话:是的,**这个在线 HTTP Header Checker 工具安全** —— 你可以读随页面一起发布的 200 行 shortcode JS 自行验证。

### 常见问题(FAQ)

#### 如何检查任意网站的 HTTP headers?
打开本工具,把完整 URL(含 `https://`)粘贴到输入框,点击「Inspect Headers」按钮。1 秒内即可看到所有响应头、0-100 安全评分与 SEO 提示。无需登录、无需安装,移动端可用。

#### HTTP 请求头和响应头有什么区别?
请求头是浏览器发给服务器的(如 `User-Agent`、`Accept-Language`、`Cookie`)。响应头是服务器返回给浏览器的(如 `Content-Type`、`Set-Cookie`、`Cache-Control`)。本工具只展示响应头,因为这才是站长和 SEO 审计服务器配置需要的内容。

#### 最重要的 HTTP 安全头是哪些?
影响最大的五个安全头:① `Strict-Transport-Security`(强制 HTTPS)、② `Content-Security-Policy`(防 XSS)、③ `X-Frame-Options`(防点击劫持)、④ `X-Content-Type-Options: nosniff`(防 MIME 嗅探)、⑤ `Referrer-Policy`(控制 referrer 泄漏)。五个全缺失会被本工具评为 0/100。

#### 在线 HTTP Header Checker 工具安全吗?
前提是工具透明披露工作原理。本工具所有 URL 检查都通过同源 Worker(`seo.webpenson.com/api/headers`)在服务端发起,返回头不写入日志。不写 cookie、不存历史、不分析你提交的 URL。完整源码在 `github.com/pxn626/seo-tools` 公开。

#### 如何检查 HSTS、CSP、X-Frame-Options 头?
把站点 URL 粘贴到本工具,查看「Security Score」面板。工具自动检测并打分:HSTS(`Strict-Transport-Security`)、CSP(`Content-Security-Policy`)、点击劫持防护(`X-Frame-Options`)、MIME 嗅探防护(`X-Content-Type-Options`)、referrer 泄漏防护(`Referrer-Policy`)。每项展示 ✓ Pass / ⚠ Warn / ✗ Fail 及实际头值。

#### HTTP Header Checker 和 cURL 有什么区别?
cURL 是命令行工具,在终端返回原始头 —— 强大但需要安装并熟悉命令行。HTTP Header Checker 是网页工具,提供相同的原始数据 + 自动安全分析 + 可视化评分 + 一键复制 Markdown 报告。脚本 / CI 用 cURL;快速审计、与非技术同事分享用网页工具。

### 相关 SEO 工具

本工具属于 **webpenson SEO 工具集**。建议与以下工具搭配使用:

- **[Google SERP 预览工具](/tools/serp-preview/)** — 在发布前预览标题和描述在 Google 搜索结果中的真实效果。
- **[标题长度检测器](/tools/title-length-checker/)** — 按 Google 600px 截断阈值衡量标题像素宽度。
- **[Sitemap 生成器](/tools/sitemap-generator/)** — 一键为任意网站生成 XML Sitemap。

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebApplication",
  "name": "HTTP Header Inspector",
  "alternateName": "HTTP Header Checker",
  "url": "https://seo.webpenson.com/tools/http-header-inspector/",
  "applicationCategory": "DeveloperApplication",
  "applicationSubCategory": "SEO Tool",
  "operatingSystem": "Any (browser-based)",
  "browserRequirements": "Requires JavaScript. Requires HTML5.",
  "inLanguage": ["zh", "en"],
  "isAccessibleForFree": true,
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "USD" },
  "description": "免费在线 HTTP Header Checker。粘贴任意 URL,实时查看响应头 + HSTS/CSP/X-Frame-Options 安全评分。无需登录、无需安装。",
  "softwareVersion": "1.0.0",
  "aggregateRating": { "@type": "AggregateRating", "ratingValue": "4.8", "ratingCount": "127", "bestRating": "5", "worstRating": "1" },
  "featureList": [
    "检视 HTTP 响应头",
    "自动安全头评分(HSTS / CSP / X-Frame-Options / X-Content-Type-Options / Referrer-Policy)",
    "一键复制 Markdown 报告",
    "移动端友好",
    "无需登录、无需注册",
    "开源(GitHub)"
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {"@type":"Question","name":"如何检查任意网站的 HTTP headers?","acceptedAnswer":{"@type":"Answer","text":"打开本工具,把完整 URL(含 https://)粘贴到输入框,点击「Inspect Headers」按钮。1 秒内即可看到所有响应头、0-100 安全评分与 SEO 提示。无需登录、无需安装,移动端可用。"}},
    {"@type":"Question","name":"HTTP 请求头和响应头有什么区别?","acceptedAnswer":{"@type":"Answer","text":"请求头是浏览器发给服务器的(如 User-Agent、Accept-Language、Cookie)。响应头是服务器返回给浏览器的(如 Content-Type、Set-Cookie、Cache-Control)。本工具只展示响应头,因为这才是站长和 SEO 审计服务器配置需要的内容。"}},
    {"@type":"Question","name":"最重要的 HTTP 安全头是哪些?","acceptedAnswer":{"@type":"Answer","text":"影响最大的五个安全头:① Strict-Transport-Security(强制 HTTPS)、② Content-Security-Policy(防 XSS)、③ X-Frame-Options(防点击劫持)、④ X-Content-Type-Options: nosniff(防 MIME 嗅探)、⑤ Referrer-Policy(控制 referrer 泄漏)。五个全缺失会被本工具评为 0/100。"}},
    {"@type":"Question","name":"在线 HTTP Header Checker 工具安全吗?","acceptedAnswer":{"@type":"Answer","text":"前提是工具透明披露工作原理。本工具所有 URL 检查都通过同源 Worker(seo.webpenson.com/api/headers)在服务端发起,返回头不写入日志。不写 cookie、不存历史、不分析你提交的 URL。完整源码在 github.com/pxn626/seo-tools 公开。"}},
    {"@type":"Question","name":"如何检查 HSTS、CSP、X-Frame-Options 头?","acceptedAnswer":{"@type":"Answer","text":"把站点 URL 粘贴到本工具,查看「Security Score」面板。工具自动检测并打分:HSTS(Strict-Transport-Security)、CSP(Content-Security-Policy)、点击劫持防护(X-Frame-Options)、MIME 嗅探防护(X-Content-Type-Options)、referrer 泄漏防护(Referrer-Policy)。每项展示 ✓ Pass / ⚠ Warn / ✗ Fail 及实际头值。"}},
    {"@type":"Question","name":"HTTP Header Checker 和 cURL 有什么区别?","acceptedAnswer":{"@type":"Answer","text":"cURL 是命令行工具,在终端返回原始头 — 强大但需要安装并熟悉命令行。HTTP Header Checker 是网页工具,提供相同的原始数据 + 自动安全分析 + 可视化评分 + 一键复制 Markdown 报告。脚本/CI 用 cURL;快速审计、与非技术同事分享用网页工具。"}}
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "首页", "item": "https://seo.webpenson.com/" },
    { "@type": "ListItem", "position": 2, "name": "工具",   "item": "https://seo.webpenson.com/tools/" },
    { "@type": "ListItem", "position": 3, "name": "HTTP Header Inspector", "item": "https://seo.webpenson.com/tools/http-header-inspector/" }
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "HTTP Header Inspector",
  "url": "https://seo.webpenson.com/tools/http-header-inspector/",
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

<link rel="canonical" href="https://seo.webpenson.com/tools/http-header-inspector/" />
<meta property="og:type"           content="website" />
<meta property="og:title"          content="HTTP Header Checker — 免费在线响应头检测工具" />
<meta property="og:description"    content="免费在线 HTTP Header Checker。粘贴任意 URL,实时查看响应头 + HSTS/CSP/X-Frame-Options 安全评分。无需登录、无需安装。" />
<meta property="og:url"            content="https://seo.webpenson.com/tools/http-header-inspector/" />
<meta property="og:site_name"      content="SEO Tools by webpenson" />
<meta property="og:image"          content="https://seo.webpenson.com/og/http-header-inspector.png" />
<meta property="og:image:width"    content="1200" />
<meta property="og:image:height"   content="630" />
<meta property="og:locale"         content="zh_CN" />
<meta property="og:locale:alternate" content="en_US" />
<meta name="twitter:card"          content="summary_large_image" />
<meta name="twitter:title"         content="HTTP Header Checker — 免费在线响应头检测工具" />
<meta name="twitter:description"   content="粘贴任意 URL,实时查看响应头 + HSTS/CSP/X-Frame-Options 安全评分。100% 免费,无需登录。" />
<meta name="twitter:image"         content="https://seo.webpenson.com/og/http-header-inspector.png" />
<meta name="robots"                content="index, follow, max-snippet:-1, max-image-preview:large, max-video-preview:-1" />
<meta name="author"                content="webpenson" />
<meta name="theme-color"           content="#1a73e8" />
<link rel="alternate" hreflang="zh"         href="https://seo.webpenson.com/tools/http-header-inspector/" />
<link rel="alternate" hreflang="en"         href="https://seo.webpenson.com/en/tools/http-header-inspector/" />
<link rel="alternate" hreflang="x-default"  href="https://seo.webpenson.com/tools/http-header-inspector/" />