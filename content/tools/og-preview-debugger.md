---
title: "Open Graph Preview & Debugger — Free OG Tag Tester"
description: "免费在线 Open Graph 预览与调试工具。实时测试 OG meta 标签在 Facebook、Twitter、LinkedIn、Discord、Slack 五大平台的显示效果,带 og:image 尺寸校验与标签缺失诊断,发布前先看清你的链接长什么样。"
categories:
  - "SEO 工具"
  - "社交媒体优化"
  - "站长必备"
tags:
  - "open-graph"
  - "og-tags"
  - "social-media"
  - "meta-tags"
  - "debugger"
  - "facebook-preview"
  - "twitter-card"
  - "linkedin-preview"
  - "discord-preview"
  - "站长工具"
layout: "page"
translationKey: "og_preview_debugger"
---

{{< og-preview-debugger >}}

### 什么是 Open Graph Preview 工具?

**Open Graph Preview** 是站长分享页面到社交平台前的最后一道质检。它模拟你的链接在 Facebook、Twitter、LinkedIn、Discord、Slack 五大平台的实际显示效果,让你在点击"发布"前就看清分享卡片长什么样 —— 标题会不会被截断、图片尺寸够不够、标签有没有缺失。

很多站长发布后才看到 Facebook 没显示预览图、或者 og:image 被裁成奇怪的尺寸 —— 本工具提前预览 5 平台效果 + 智能诊断 og 标签问题,避免分享后才发现尴尬。

**纯前端运行,数据 100% 不上传**,适合敏感页面或竞品分析。

### 核心功能

- **5 平台同步预览** — Facebook、Twitter / X、LinkedIn、Discord、Slack 五大平台卡片实时渲染,改一个字段五个预览同步刷新,告别来回切换截图。
- **og:image 尺寸自动校验** — 推荐 **1200×630 像素**(1.91:1 黄金比例),自动检测图片尺寸并给绿/橙/红评级:完美匹配、比例对但尺寸偏小、比例错或图太小、加载失败。
- **调试不只是预览** — 大多数工具只能"看看效果",本工具额外**诊断问题**:缺失标签红色提示(`Missing og:image — Facebook won't show preview`)、长度超限橙色警告(`og:title 95 chars > 95, Twitter will truncate`)、图片比例不对给出推荐尺寸。
- **3 种输入模式** — 手动输入(默认,100% 可靠)、粘贴 HTML(开发者友好,粘贴 `<meta>` 片段直接看效果)、抓取 URL(浏览器内通过 CORS 代理自动解析 og:* 标签)。**注意:抓取 URL Tab 当前因公共 CORS 代理不可用暂时禁用**(详见 FAQ),恢复前请用前两种模式。
- **100% 纯前端,数据不上传** — 所有预览在浏览器本地完成,服务器不接收任何输入。适合敏感 SEO 词分析、竞品链接研究、未公开页面预览。

### 3 步使用指南

1. **粘贴或输入 OG 标签** — 选择"手动输入"Tab,填写 `og:title`、`og:description`、`og:image`、`og:url` 四个字段;或切到"粘贴 HTML"粘贴 `<meta>` 片段,工具自动解析 og 标签并回填。"抓取 URL"Tab 当前因公共 CORS 代理不可用暂时灰掉,推荐用"粘贴 HTML"替代(浏览器打开目标页面 → `Ctrl+U` 查看源码 → 搜索 `og:` → 复制整段 `<meta>`)。
2. **查看 5 平台预览** — 工具实时显示 Facebook、Twitter、LinkedIn、Discord、Slack 五个平台的链接卡片效果,改任何字段所有预览同步刷新。
3. **根据调试面板修复** — 底部调试面板列出 4 类信息(检测到的标签 / 缺失标签 / 长度警告 / 图片校验),逐项修复后再分享。

### 各平台预览说明

#### Facebook

**Facebook** 是 OG 协议的发源地(2010 年由 Facebook 提出),对 og:* 标签支持最完整。卡片样式为大图在上 + 域名 + 标题 + 描述在下。

- 必填:`og:title`、`og:image`、`og:url`
- 推荐尺寸:`og:image` ≥ 1200×630 像素(< 600×315 不显示预览)
- 截断阈值:`og:title` ≈ 95 字符,`og:description` ≈ 200 字符
- 缓存提示:Facebook 抓取有缓存,改完 og 标签后用 [Sharing Debugger](https://developers.facebook.com/tools/debug/) 强制刷新

#### Twitter / X

**Twitter / X** 有独立的 `twitter:*` 标签体系,但当 twitter:* 缺失时 fallback 到 og:*。卡片类型由 `twitter:card` 决定(`summary` / `summary_large_image` / `app` / `player`)。

- 必填:`twitter:card`、`twitter:title`、`twitter:description`、`twitter:image`
- 推荐尺寸:`summary_large_image` 图片 ≥ 300×157,推荐 1200×628
- 截断阈值:`twitter:title` ≈ 70 字符(更严格),`twitter:description` ≈ 200 字符
- 提示:用 `twitter:site = @username` 在卡片显示账号

#### LinkedIn

**LinkedIn** 几乎完全依赖 og:* 标签(不读 twitter:card),卡片样式跟 Facebook 类似。LinkedIn 对 og:image 尺寸要求最严。

- 必填:`og:title`、`og:image`、`og:url`
- 推荐尺寸:`og:image` ≥ 1200×627 像素(< 200×200 不显示)
- 截断阈值:`og:title` ≈ 150 字符,`og:description` ≈ 300 字符(LinkedIn 限制宽松)
- 提示:B2B 内容建议 LinkedIn + Facebook 同步预览,效果最接近

#### Discord

**Discord** 用 og:* 标签生成 Embed 卡片,样式独特 —— 左侧 4px 竖向色条 + 右侧文本 + 右下小缩略图。

- 必填:`og:title`(其他可选,但建议都填)
- 截断阈值:`og:title` ≈ 256 字符,`og:description` ≈ 2048 字符(几乎不截断)
- 色条颜色:Discord 实际用 `og:site_name` 算颜色哈希,工具里固定为 Discord 紫(#5865F2)
- 提示:开发者社区分享链接 Discord 必看,别让代码截图把 og 标题挤没了

#### Slack

**Slack** 链接展开(Unfurl)样式类似 Discord 但圆角更大、边框更明显。Slack 支持 `og:image:width` / `og:image:height` 指定显示尺寸。

- 必填:`og:title`(其他可选)
- 推荐尺寸:图片 < 100×100 不显示缩略图,推荐 ≥ 600×315
- 截断阈值:`og:title` ≈ 250 字符,`og:description` ≈ 700 字符
- 提示:团队内部分享链接(Notion、Figma、Google Docs)OG 标签尤其重要

### 常见问题 (FAQ)

#### 什么是 Open Graph 协议?

Open Graph 协议是 Facebook 在 2010 年提出的一组 HTML meta 标签,用于让网页成为社交图(Social Graph)中的"富对象"。通过给页面添加 `og:title`、`og:description`、`og:image`、`og:url` 等标签,你可以控制链接在 Facebook、Twitter、LinkedIn 等平台分享时的标题、描述、图片显示。

现在 Open Graph 已成为**社交分享的事实标准**,即使你不主动添加,主流平台也会从页面 `<title>` 和正文提取 —— 但效果远不如显式 og 标签。

#### og:image 推荐多大尺寸?

Facebook 和 LinkedIn 都推荐 **1200×630 像素**(比例 1.91:1),这是黄金尺寸,保证各大平台都不会被裁剪或失真。

- 上限:大多数平台 < 8MB(超出直接不显示)
- 下限:`og:image` < 600×315 在 Facebook 不显示预览
- 文件格式:PNG(无透明)优先,JPG 也可,WebP 部分平台支持但建议兜底用 PNG
- 工具里的校验:1200×630 显绿色 ✅,800×418 显橙色 ⚠(比例对但偏小),600×600 显橙色 ⚠(比例错会被裁),200×100 显红色 ❌(太小)

#### og:title 和 SEO title 必须一样吗?

**不必须,而且通常建议不一样**。两者目标不同:

- **SEO title**(`<title>` 标签):面向搜索引擎,关键词优先,50-60 字符最佳
- **og:title**(`og:title` meta):面向社交分享,吸引点击优先,允许更长(60-90 字符)

典型场景:SEO title 写"充电时间计算器 — 7kW/11kW/22kW 全场景"(31 字),og:title 写"电动车充电时间计算器 · 支持家用桩/特斯拉超充 · 在线免费"(更吸引点击)。

如果懒得写两套,让 og:title = SEO title 也行,但 CTR 通常会下降 10-20%。

#### Twitter Card 和 Open Graph 有什么区别?

Twitter(现 X)有独立的卡片体系:

- **`twitter:card`** = 卡片类型(`summary` / `summary_large_image` / `app` / `player`)
- **`twitter:title`** / **`twitter:description`** / **`twitter:image`** = 字段

关系:**当 twitter:* 缺失时,Twitter fallback 到 og:***(这就是为什么很多人不写 twitter:* 也能正常显示)。

建议:核心标签(标题/描述/图片)用 og:*,再用 twitter:card 指定类型、用 twitter:site 加账号显示。Twitter 还有 `twitter:player` 专属视频卡片,OG 不支持。

#### Facebook 链接预览为什么不显示图片?

四个常见原因:

1. **缺 `og:image`** — 必须显式声明 `<meta property="og:image" content="...">`,不能只放在 `<body>` 里
2. **图片太小** — < 600×315 像素 FB 不显示
3. **图片太大或格式错** — > 8MB 或 SVG / GIF 某些情况不显示
4. **FB 缓存** — FB 抓取有缓存,改完 og 标签后到 [Sharing Debugger](https://developers.facebook.com/tools/debug/) 点 "Scrape Again" 强制刷新

本工具的调试面板会直接列出 `og:image` 是否缺失 / 尺寸是否够大 / 是否加载成功。

#### Discord / Slack 链接预览怎么工作?

Discord 和 Slack 都读 og:* 标签生成链接卡片(embed / unfurl),不读 twitter:*。

- **Discord**:用 `og:title` + `og:description` + `og:image` + `og:site_name` 生成 Embed,左侧色条颜色由 `og:site_name` 字符串哈希决定(简化版本用 Discord 紫 #5865F2)
- **Slack**:Unfurl 样式类似 Discord 但圆角更大,支持 `og:image:width` / `og:image:height` 指定显示尺寸

必填项:只要 `og:title`,其他可选 —— 但建议都填,卡片信息越完整点击率越高。

#### og:type 选什么?

`og:type` 决定页面在社交平台的"对象类型",不同类型显示略有差异。

- **`website`** — 默认,首页 / 普通页面都用这个
- **`article`** — 博客文章、新闻,会显示发布时间和作者(配合 `article:published_time` / `article:author`)
- **`product`** — 电商产品,会显示价格(配合 `product:price:amount` / `product:price:currency`)
- **`video.*`** / **`music.*`** — 视频 / 音乐,有专门的扩展标签

不确定就用 `website`,这是兼容性最好的默认值。`article` / `product` 通常需要额外的 og 扩展字段配合才能正常显示。

#### 调试 OG 标签的最佳实践?

三个层次,逐步排查:

1. **先看 og:image** — 90% 的"不显示预览"问题都是图太小或图缺失;先用本工具的调试面板确认尺寸 ≥ 1200×630
2. **再调 og:title / og:description** — 标题控制在 60-90 字符(SEO title 可更长但 og 容易被截),描述 150-160 字符是 Facebook 甜区
3. **最后看 og:url / og:type / og:site_name** — 这三个不常出问题但调试面板会一并列出

上线前必做:用工具预览 → 检查调试面板无红/橙警告 → 实际分享一次到 Slack / Discord / LinkedIn 看效果(FB 需手动清缓存)。

#### 为什么"抓取 URL" Tab 是灰色的?

"抓取 URL"功能依赖**浏览器端 CORS 代理**绕过跨域限制 —— 浏览器禁止 JS 直接 `fetch` 任意域名。本工具原本接了两个免费公共代理(`api.allorigins.win` / `corsproxy.io`),但近期两者都不稳定 / 已弃用,直接抓取经常失败或超时。

**当前推荐替代方案(同样 100% 纯前端,数据不上传):**

1. **粘贴 HTML 模式** — 在浏览器打开目标页面,`Ctrl+U`(或右键 → 查看源代码)打开源码,搜索 `og:` 把整段 `<meta property="og:*">` 复制粘贴进来,工具自动解析回填到表单。
2. **手动输入模式** — 把 `og:title` / `og:description` / `og:image` / `og:url` 四个字段逐个填入,适合只有 1-2 个标签需要测的场景。

**为什么不做"服务器端抓取"?** 自建代理意味着代理服务器能看到用户提交的 URL,涉及隐私(尤其是未发布页面 / 竞品链接 / 敏感 SEO 词分析)。本工具坚持**纯前端 + 服务器零接收**的承诺,恢复抓取 Tab 时也会选择可靠的第三方代理(不存任何用户数据),或暂时保持禁用。

### 相关工具推荐

- **[SERP Preview 模拟器](/tools/serp-preview/)** — 预览你的页面在 Google 搜索结果的显示效果,带字符数警告和移动端截断检测。SEO 标题 + OG 标题**配套使用**,搜索结果 + 社交分享都不掉链。
- **[标题长度检测器](/tools/title-length-checker/)** — 实时计算 SEO 标题字符数 + 像素宽度,按 Google 截断阈值给红/橙/绿警告。先把 SEO 标题写好,再用 OG 工具调社交分享版本。

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebApplication",
  "name": "Open Graph Preview & Debugger",
  "alternateName": "OG Tag Tester",
  "url": "https://seo.webpenson.com/tools/og-preview-debugger/",
  "applicationCategory": "DeveloperApplication",
  "operatingSystem": "Any (Browser-based)",
  "browserRequirements": "Requires JavaScript",
  "offers": {
    "@type": "Offer",
    "price": "0",
    "priceCurrency": "USD"
  },
  "description": "Free online Open Graph preview & debugger tool. Test OG meta tags live across Facebook, Twitter, LinkedIn, Discord and Slack before sharing.",
  "inLanguage": ["zh-CN", "en"]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {"@type": "Question", "name": "什么是 Open Graph 协议?", "acceptedAnswer": {"@type": "Answer", "text": "Open Graph 协议是 Facebook 在 2010 年提出的一组 HTML meta 标签,用于让网页成为社交图(Social Graph)中的富对象。通过给页面添加 og:title、og:description、og:image、og:url 等标签,你可以控制链接在 Facebook、Twitter、LinkedIn 等平台分享时的标题、描述、图片显示。现在 Open Graph 已成为社交分享的事实标准。"}},
    {"@type": "Question", "name": "og:image 推荐多大尺寸?", "acceptedAnswer": {"@type": "Answer", "text": "Facebook 和 LinkedIn 都推荐 1200×630 像素(比例 1.91:1)。大多数平台要求 < 8MB,FB 要求 ≥ 600×315 才显示预览。格式推荐 PNG(无透明)。本工具对 1200×630 显绿色、800×418 显橙色(比例对但偏小)、600×600 显橙色(比例错会被裁)、200×100 显红色(太小)。"}},
    {"@type": "Question", "name": "og:title 和 SEO title 必须一样吗?", "acceptedAnswer": {"@type": "Answer", "text": "不必须,通常建议不一样。SEO title 面向搜索引擎(关键词优先 50-60 字符),og:title 面向社交分享(吸引点击优先 60-90 字符)。让两者一致可行但 CTR 通常下降 10-20%。"}},
    {"@type": "Question", "name": "Twitter Card 和 Open Graph 有什么区别?", "acceptedAnswer": {"@type": "Answer", "text": "Twitter 有独立的 twitter:card / twitter:title / twitter:description / twitter:image 标签体系,但当 twitter:* 缺失时 Twitter fallback 到 og:*。建议核心标签用 og:*,再用 twitter:card 指定类型。"}},
    {"@type": "Question", "name": "Facebook 链接预览为什么不显示图片?", "acceptedAnswer": {"@type": "Answer", "text": "四个常见原因:① 缺 og:image;② 图片太小(< 600×315);③ 图片太大或格式错(> 8MB 或 SVG/GIF);④ FB 缓存(改完用 Sharing Debugger 强制刷新)。"}},
    {"@type": "Question", "name": "Discord / Slack 链接预览怎么工作?", "acceptedAnswer": {"@type": "Answer", "text": "都读 og:* 标签生成链接卡片(embed / unfurl),不读 twitter:*。必填项只要 og:title,其他可选但建议都填。"}},
    {"@type": "Question", "name": "og:type 选什么?", "acceptedAnswer": {"@type": "Answer", "text": "website 是默认,首页/普通页面都用。article 是博客文章(需 article:published_time 等扩展字段),product 是电商产品(需 product:price:amount 等),video.* / music.* 是视频/音乐。不确定就用 website。"}},
    {"@type": "Question", "name": "调试 OG 标签的最佳实践?", "acceptedAnswer": {"@type": "Answer", "text": "三层排查:① 先看 og:image(90% 不显示预览问题在这);② 再调 og:title/description(60-90 字符标题、150-160 字符描述);③ 最后看 og:url/type/site_name。"}},
    {"@type": "Question", "name": "为什么抓取 URL Tab 是灰色的?", "acceptedAnswer": {"@type": "Answer", "text": "抓取 URL 功能依赖浏览器端 CORS 代理绕过跨域限制。本工具原本用 api.allorigins.win / corsproxy.io 两个免费公共代理,但近期两者都不稳定 / 已弃用。当前推荐替代方案:① 粘贴 HTML 模式(浏览器打开目标页面 Ctrl+U 查看源码,搜索 og: 把整段 meta 复制粘贴进来);② 手动输入模式(逐个填入 og 标签)。为什么不做服务器端抓取?自建代理意味着代理服务器能看到用户提交的 URL,涉及隐私。本工具坚持纯前端 + 服务器零接收承诺,恢复抓取 Tab 时会选择不存任何用户数据的可靠第三方代理。"}}
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "如何使用 OG Preview Debugger 测试链接预览",
  "totalTime": "PT2M",
  "step": [
    {
      "@type": "HowToStep",
      "name": "粘贴或输入 OG 标签",
      "text": "选择手动输入 Tab,填写 og:title、og:description、og:image、og:url 四个字段,或切到粘贴 HTML Tab 自动解析。",
      "position": 1
    },
    {
      "@type": "HowToStep",
      "name": "查看 5 平台预览",
      "text": "工具实时显示 Facebook、Twitter、LinkedIn、Discord、Slack 五个平台的链接卡片效果,改任何字段所有预览同步刷新。",
      "position": 2
    },
    {
      "@type": "HowToStep",
      "name": "根据调试面板修复",
      "text": "底部调试面板列出 4 类信息(检测到的标签、缺失标签、长度警告、图片校验),逐项修复后再分享。",
      "position": 3
    }
  ]
}
</script>