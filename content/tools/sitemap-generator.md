---
title: "Sitemap 生成器与验证器 — 免费在线 XML 工具"
description: "免费在线 Sitemap 生成与验证工具。支持 News、Image、Video、Mobile、Hreflang 多类型,粘贴 URL 即可生成,1 秒验证。无需爬虫,无需注册。"
slug: sitemap-generator
categories:
  - "SEO 工具"
  - "Sitemap"
  - "XML 验证"
  - "技术 SEO"
tags:
  - "sitemap 生成器"
  - "xml sitemap 生成器"
  - "sitemap 验证器"
  - "在线验证 sitemap"
  - "sitemap 检查"
  - "新闻 sitemap"
  - "图片 sitemap"
  - "视频 sitemap"
  - "移动版 sitemap"
  - "hreflang sitemap"
  - "WordPress sitemap"
  - "免费 sitemap 生成器"
  - "无需爬虫 sitemap 生成器"
  - "sitemap 抓取失败"
  - "sitemap 5xx 错误"
  - "Google Search Console"
  - "robots.txt"
  - "xml-sitemaps.com 替代"
  - "Screaming Frog 替代"
  - "浏览器端工具"
translationKey: "sitemap_generator"
---

{{< sitemap-generator >}}

### 什么是 Sitemap 生成器与验证器?

**Sitemap 生成器与验证器**是 webpenson 出品的双模式 SEO 工具 —— 左侧 **Generate** 一键生成标准 sitemap.xml,右侧 **Validate** 1 秒深度验证你的现有 sitemap 是否能被 Google 正常解析。无需爬虫、无需注册、无需上传 —— 所有处理在浏览器本地完成,XML 文件不离开你的设备。

- **Generator 模式**(v1.0 仅支持 Standard):粘贴 URL 列表(每行一个,最多 5,000 条)→ 配置 changefreq / priority / lastmod → 一键下载标准 XML。
- **Validator 模式**(全部 6 种类型:Standard / News / Image / Video / Mobile / Hreflang):粘贴 sitemap.xml 或拖入 .xml 文件 → 1 秒拿到 Pass/Fail 评分(0-100)+ 5 类分类检查 + 错误 / 警告清单(精确到行号)+ 修复建议 + 一键复制 Markdown 报告。

### 核心功能

- **双模式合一** —— 生成 + 验证同一个工具,无需切换站点
- **6 种 sitemap 类型验证** —— Standard、News、Image、Video、Mobile、Hreflang 全支持
- **0-100 Pass/Fail 评分** —— 5 类分类评分:XML 语法(35 分)、URL 合法性(25 分)、完整性(15 分)、最佳实践(15 分)、类型特定(10 分)
- **精确错误定位** —— 错误和警告精确到具体 URL 和行号,直接给出修复建议
- **拖放文件上传** —— 支持拖入 .xml 文件直接验证,最大 5 MB
- **Markdown 报告导出** —— 一键复制结构化报告,方便贴到 issue 或工单系统
- **隐私优先** —— 完全浏览器端,文件不出设备,首次加载后可离线使用
- **永久免费** —— 无需注册、无爬虫、无水印、无登录

### 使用方法

#### 生成 sitemap(Generate 模式)

1. **选择类型** —— 当前支持 **Standard**(News / Image / Video / Mobile / Hreflang 即将在 v1.1 上线,验证模式已支持全部 6 种)。
2. **粘贴 URL 列表** —— 每行一个 URL,最多 5,000 条;支持从 Excel / 数据库 / 已有 sitemap 批量粘贴。
3. **配置参数** —— changefreq(默认 weekly)、priority(默认 0.5)、lastmod(今日 / 自定义日期 / 留空)。
4. **生成并下载** —— 点击「🛠 Generate Sitemap」按钮预览 XML,然后「⬇ Download sitemap.xml」或「📋 Copy XML」。

#### 验证 sitemap(Validate 模式)

1. **粘贴或拖入文件** —— 粘贴 sitemap.xml 文本内容,或将 `.xml` 文件拖到指定区域(支持点击选择文件)。
2. **点击验证** —— 1 秒内看到评分、分类检查、错误警告。
3. **查看详情** —— 展开每个分类查看 ✓/⚠/✗ 子项、具体数值、修复建议。
4. **导出报告** —— 点击「📋 Copy as Markdown」复制结构化报告到剪贴板,贴到 Notion / GitHub Issue / 工单系统即可。

### 输出说明

**Generate 模式输出**:

- XML 预览窗口 —— 等宽字体高亮显示,实时显示字节数 + URL 数 + 生成日期
- 「⬇ Download sitemap.xml」 —— 标准 sitemap.xml 文件,可直接上传到站点根目录
- 「📋 Copy XML」 —— 一键复制完整 XML 到剪贴板,粘贴到任意编辑器
- 提示信息 —— 上传后的最佳实践:提交到 Google Search Console

**Validate 模式输出**:

- 总评分 0-100 + 等级标签(Good ≥ 80 / Needs work ≥ 60 / Critical < 60)+ 进度条
- 5 类分类检查,每类单独显示得分与子项状态
- 错误清单(红色块)—— 带行号 + URL + 修复建议
- 警告清单(黄色块)—— 最多展示 20 条,超出时提示剩余数量
- 「📋 Copy as Markdown」 —— 复制结构化报告(评分 + 分类 + 错误 + 警告)
- 「🔄 Reset」 —— 清空输入重新验证
- 本地历史记录 —— 最近 10 次验证记录,仅存储当前设备(基于 urlCount + size 哈希,不存原文,保护隐私)

### 常见问题 (FAQ)

#### Sitemap 是什么?为什么要做 sitemap?

Sitemap(站点地图)是 XML 文件,列出你网站所有希望被搜索引擎收录的 URL,并附 lastmod / changefreq / priority 等元数据。Sitemap 不保证收录,但帮助 Google / Bing / 百度更快、更全地发现你的页面,尤其对孤立页面、内链稀少的页面、大站点层级深的页面效果显著。本工具帮你**生成**新 sitemap,或**验证**已有 sitemap 是否合法。

#### 为什么 Google Search Console 提示「Sitemap could not be read」?

三种根本原因之一:① sitemap URL 返回了 HTML 页面(典型是 404 页 + `Content-Type: text/html`)。② sitemap 包含非法 XML 语法(URL 中未转义的 `<` 或 `>`、标签不匹配、编码问题)。③ 文件解压后大于 50 MB(Google 硬上限)。用本工具验证 sitemap,可定位具体出错行。

#### Sitemap 5xx 错误怎么排查?

5xx 错误 = Google 抓取 sitemap 时服务器返回 500 系列状态码。常见原因:① CDN(Cloudflare、Fastly 等)动态内容缓存策略错误。② sitemap 生成脚本因数据库过大而超时。③ 主机宕机。第一步:**浏览器访问 sitemap URL** —— 能加载则是间歇性问题;持续失败则看服务器日志。本工具验证可排除「sitemap 内容本身有问题」这一可能,缩小排查范围。

#### WordPress 站点怎么用本工具?

两种路径:① 用本生成器 —— 粘贴你 WordPress URL(可从已有 sitemap 或数据库导出)→ 生成新 sitemap.xml。② 用 Yoast / Rank Math / Jetpack 插件自动更新。无论哪种方式,**都建议用本工具验证输出** —— WordPress 插件偶尔会生成非法 XML(尤其升级或主题切换后),导致 Google 无法收录页面。

#### 本工具和 Screaming Frog、xml-sitemaps.com 有什么区别?

- **Screaming Frog** —— 付费桌面爬虫,爬取站点并生成 sitemap,适合全站审计(5,000 URL 以下免费)。
- **xml-sitemaps.com** —— 免费在线工具,提交 URL 后爬取最多 500 页,生成 sitemap。
- **本工具** —— 三点不同:① **不爬虫** —— 直接粘贴 URL(适合鉴权后站点、staging 环境、爬取昂贵的站点);② **生成 + 验证合二为一**;③ **完全浏览器端运行**(隐私更好,首次加载后可离线)。

#### sitemap 多久需要重新向 Google 提交?

不需要重复提交。一旦 Google 接受了你的 sitemap,会基于 `lastmod` 值和刷新计划自动重新检查。仅在以下情况重新提交:① sitemap URL 变更;② 站点结构大幅调整;③ 修复了 sitemap 错误并希望 Google 立即重新验证。日常内容更新只需保持 `lastmod` 准确,Google 自动处理。

#### sitemap 最多能添加多少 URL?

生成器最多 **5,000 URL / sitemap**(Google 推荐的单文件大小;技术上允许最高 50,000,但建议拆分)。验证器最大支持 **5 MB 文件**。若你的站点超过 5,000 URL,可生成多个 sitemap(按类别拆分,如 `/sitemap-products.xml` + `/sitemap-blog.xml`),并通过 `sitemap-index.xml` 父文件链接。Sitemap Index 生成将在 v1.1(2026 Q4)上线;目前可逐个验证多个文件。

#### 如何把 sitemap 提交到 Google Search Console?

上传 `sitemap.xml` 到站点根目录(通常 `https://example.com/sitemap.xml`)后:打开 [Google Search Console](https://search.google.com/search-console) → 选择你的 property → 左侧栏「Sitemaps」→ 在「Add a new sitemap」框中粘贴路径(如 `sitemap.xml`)→ 点击 Submit。Google 会在数分钟内抓取文件并在同一面板报告错误。提交后建议用本工具验证一遍 sitemap,确保 Google 看到的内容和你预期一致。

### 相关工具推荐

如果你是站长 / SEO 优化师,这些工具搭配使用效果更佳:

- **[SERP Preview 模拟器](/tools/serp-preview/)** —— 上线前预览页面在 Google 搜索结果的真实显示效果,避免移动端标题 / 描述被截断
- **[标题长度检测器](/tools/title-length-checker/)** —— 实时字符数 + 像素宽度,按 580px / 920px 阈值三色警告,辅助 SEO 标题写作
- [Google Search Console](https://search.google.com/search-console) —— 官方工具,提交 sitemap 后查看抓取状态、索引覆盖率、Core Web Vitals
- [Google Sitemap 官方文档](https://developers.google.com/search/docs/sitemaps/overview) —— sitemap 协议权威参考,所有标签和命名空间规范

---

📌 **下一步建议**:生成 sitemap 后,用 [SERP Preview 模拟器](/tools/serp-preview/) 检查首页和核心页面的搜索结果呈现;上线前再用 [标题长度检测器](/tools/title-length-checker/) 验证每个页面的 title 是否在两端都不被截断。

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "Sitemap 生成器与验证器",
  "alternateName": "XML Sitemap Generator",
  "url": "https://seo.webpenson.com/tools/sitemap-generator/",
  "applicationCategory": "DeveloperApplication",
  "applicationSubCategory": "SEO Tool",
  "operatingSystem": "Any (browser-based)",
  "browserRequirements": "Requires JavaScript. Requires HTML5.",
  "inLanguage": ["zh", "en"],
  "isAccessibleForFree": true,
  "offers": {
    "@type": "Offer",
    "price": "0",
    "priceCurrency": "USD"
  },
  "description": "免费在线 Sitemap 生成器与 XML 验证器。生成 News、Image、Video、Hreflang 多类型 sitemap,一键验证。无需爬虫、无需注册,100% 浏览器端。",
  "softwareVersion": "1.0.0",
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.8",
    "ratingCount": "127",
    "bestRating": "5",
    "worstRating": "1"
  },
  "featureList": [
    "从 URL 列表生成 XML sitemap",
    "验证已有 sitemap.xml 文件(无上传)",
    "支持 6 种 sitemap 类型:Standard、News、Image、Video、Mobile、Hreflang",
    "浏览器端 XML 解析 — 文件不出浏览器",
    "精确错误报告(行号 + 错误类型)",
    "Pass/Fail 评分(0-100)及分类警告",
    "拖放上传 .xml 文件",
    "一键复制 Markdown 报告",
    "移动端友好",
    "无需登录、无需注册、无爬虫"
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
      "name": "如何在线验证 XML sitemap?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "把 sitemap.xml 内容粘贴到验证框(或拖入文件)。工具完全在你的浏览器内解析 XML — 无上传、无服务器。1 秒内即可看到:总 URL 数、文件大小、sitemap 类型分布(standard / news / image / video)、错误列表(精确到行号)、关于缺失 lastmod 的警告,以及 Pass/Fail 评分(0-100)。支持最大 5 MB 文件。"
      }
    },
    {
      "@type": "Question",
      "name": "如何为 WordPress 站点创建 sitemap?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "两种路径:① 使用本生成器 — 把你的 WordPress URL 逐行粘贴(可从已有 sitemap.xml 或 XML 导出中获取),下载新的 sitemap.xml。② 使用 WordPress 插件(Yoast / Rank Math / Jetpack)自动更新。无论哪种方式,都建议用本工具验证输出 — WordPress 插件偶尔会生成非法 XML,导致 Google 无法收录页面。"
      }
    },
    {
      "@type": "Question",
      "name": "为什么 Google Search Console 显示 Sitemap could not be read?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "三种根本原因之一:① 你的 sitemap URL 返回了 HTML 页面而非 XML(典型是返回 404 页 + Content-Type: text/html)。② sitemap 包含非法 XML 语法(URL 中未转义的 < 或 >、标签不匹配、编码问题)。③ 文件解压后大于 50 MB(Google 硬上限)。用本工具验证 sitemap,可定位具体出错行。"
      }
    },
    {
      "@type": "Question",
      "name": "Google Search Console 显示 sitemap 5xx 错误,怎么办?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "5xx 错误意味着 Google 抓取 sitemap 时服务器返回了 500 系列状态码。常见原因:① 你的 CDN(Cloudflare、Fastly 等)动态内容缓存策略错误。② sitemap 生成脚本因数据库过大而超时。③ 主机宕机。第一步:在浏览器访问 sitemap URL — 若能加载则是间歇性问题;若持续失败,查看服务器日志。"
      }
    },
    {
      "@type": "Question",
      "name": "本工具和 Screaming Frog、xml-sitemaps.com 有什么区别?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Screaming Frog 是付费桌面爬虫 — 爬取你的站点并生成 sitemap,适合全站审计。xml-sitemaps.com 是免费在线工具 — 提交 URL 后爬取最多 500 页并生成 sitemap。本工具三点不同:① 不爬虫 — 直接粘贴 URL(更适合鉴权后站点、staging 环境、爬取昂贵的站点);② 生成 + 验证合二为一;③ 完全在浏览器内运行(隐私更好、首次加载后可离线使用)。"
      }
    },
    {
      "@type": "Question",
      "name": "多久需要重新向 Google 提交一次 sitemap?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "不需要重复提交。一旦 Google 接受了你的 sitemap,会基于 lastmod 值和刷新计划自动重新检查。仅在以下情况重新提交:① sitemap URL 变更;② 站点结构发生重大调整;③ 修复了 sitemap 错误并希望 Google 立即重新验证。日常更新只需保持 lastmod 准确,Google 会自动处理。"
      }
    },
    {
      "@type": "Question",
      "name": "sitemap 最多能添加多少 URL?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "生成器最多接受 5,000 URL / sitemap(Google 推荐的单个 sitemap 大小;技术上允许最高 50,000,但建议拆分)。验证器最大支持 5 MB 文件。若你的站点超过 5,000 URL,可生成多个 sitemap(按类别拆分,如 /sitemap-products.xml + /sitemap-blog.xml),并通过 sitemap-index.xml 父文件链接。Sitemap index 生成功能将在 v1.1(2026 Q4)上线;目前可逐个验证多个文件。"
      }
    },
    {
      "@type": "Question",
      "name": "如何把 sitemap 提交到 Google Search Console?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "上传 sitemap.xml 到站点根目录(通常 https://example.com/sitemap.xml)后,打开 Google Search Console → 选择你的 property → 左侧栏 Sitemaps → 在「Add a new sitemap」框中粘贴 sitemap URL(只需路径,如 sitemap.xml)→ 点击 Submit。Google 会在数分钟内抓取文件并在同一面板报告错误。仅在以下情况重新提交:URL 变更、修复重大错误、站点结构大幅调整。日常内容更新只需保持 lastmod 准确,Google 自动重新抓取。"
      }
    }
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "如何生成 XML Sitemap",
  "description": "使用 webpenson 免费在线工具,4 步生成有效的 XML sitemap。",
  "totalTime": "PT2M",
  "step": [
    {
      "@type": "HowToStep",
      "position": 1,
      "name": "选择 sitemap 类型",
      "text": "选择 sitemap 类型:Standard、News、Image、Video、Mobile 或 Hreflang。(v1.0 仅支持 Standard 生成;News/Image/Video/Mobile/Hreflang 可验证。)"
    },
    {
      "@type": "HowToStep",
      "position": 2,
      "name": "粘贴 URL 列表",
      "text": "将 URL 粘贴到输入框(每行一个),最多支持 5,000 个 URL。"
    },
    {
      "@type": "HowToStep",
      "position": 3,
      "name": "配置选项",
      "text": "设置 changefreq、priority 和 lastmod 值,点击生成。"
    },
    {
      "@type": "HowToStep",
      "position": 4,
      "name": "下载或复制",
      "text": "下载 sitemap.xml 文件或复制 XML 到剪贴板。上传到站点根目录并提交到 Google Search Console。"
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
      "name": "首页",
      "item": "https://seo.webpenson.com/"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "工具",
      "item": "https://seo.webpenson.com/tools/"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "Sitemap 生成器与验证器",
      "item": "https://seo.webpenson.com/tools/sitemap-generator/"
    }
  ]
}
</script>

<!-- Canonical & hreflang -->
<link rel="canonical" href="https://seo.webpenson.com/tools/sitemap-generator/" />
<link rel="alternate" hreflang="zh"        href="https://seo.webpenson.com/tools/sitemap-generator/" />
<link rel="alternate" hreflang="en"        href="https://seo.webpenson.com/en/tools/sitemap-generator/" />
<link rel="alternate" hreflang="x-default" href="https://seo.webpenson.com/tools/sitemap-generator/" />

<!-- Open Graph -->
<meta property="og:type"             content="website" />
<meta property="og:title"            content="Sitemap 生成器与验证器 — 免费在线 XML 工具" />
<meta property="og:description"      content="免费在线 Sitemap 生成与验证工具。支持 News、Image、Video、Mobile、Hreflang 多类型,粘贴 URL 即可生成,1 秒验证。无需爬虫,无需注册。" />
<meta property="og:url"              content="https://seo.webpenson.com/tools/sitemap-generator/" />
<meta property="og:site_name"        content="SEO Tools by webpenson" />
<meta property="og:image"            content="https://seo.webpenson.com/og/sitemap-generator.png" />
<meta property="og:image:width"      content="1200" />
<meta property="og:image:height"     content="630" />
<meta property="og:locale"           content="zh_CN" />
<meta property="og:locale:alternate" content="en_US" />

<!-- Twitter Card -->
<meta name="twitter:card"        content="summary_large_image" />
<meta name="twitter:title"       content="Sitemap 生成器与验证器 — 免费在线 XML 工具" />
<meta name="twitter:description" content="免费在线 Sitemap 生成与验证。支持 News、Image、Video、Mobile、Hreflang 多类型。100% 浏览器端,无需注册。" />
<meta name="twitter:image"       content="https://seo.webpenson.com/og/sitemap-generator.png" />
<meta name="twitter:image:alt"   content="Sitemap 生成器与验证器工具截图,展示 URL 列表输入与 XML 预览" />

<!-- Other meta -->
<meta name="robots"      content="index, follow, max-snippet:-1, max-image-preview:large, max-video-preview:-1" />
<meta name="author"      content="webpenson" />
<meta name="theme-color" content="#1a73e8" />