# OG Preview & Debugger — SEO 策略文档

> **工具名:** Open Graph Preview & Debugger
> **slug:** `og-preview-debugger`
> **文件位置:** `content/tools/og-preview-debugger.md`
> **shortcode:** `layouts/shortcodes/og-preview-debugger.html`
> **策略撰写:** 2026-07-22
> **状态:** 规划完成,待开发

> ⚠️ **域名差异提示:** 任务描述里说 CF Pages 站点是 `tools.webpenson.com`,但 `seo-tools/hugo.toml` 实际 `baseURL = 'https://seo.webpenson.com/'`。
> 本策略以**实际部署域名** `seo.webpenson.com` 为准。任务方(阿南)决定前请确认是否需要改 baseURL 或子域名。

---

## 1. 核心关键词(主标 + 长尾)

### 主关键词(3 个,按搜索量从高到低)

| 关键词 | 英文搜索量估算 | 中文搜索量估算 | 难度 | 备注 |
|---|---|---|---|---|
| **open graph debugger** | ~8,000/月 | 低 | 中 | Facebook 官方 debugger 主导,generic 仍有空间 |
| **og preview** | ~2,500/月 | 低 | 低 | 缩写,SEO 圈最常用 |
| **open graph preview** | ~1,500/月 | 极低 | 低 | 完整版,工具型长尾 |

### 长尾关键词(8 个,按工具差异化定位筛选)

| 长尾词 | 搜索量估算 | 商业意图 | 内容落地位置 |
|---|---|---|---|
| `open graph preview tool` | ~1,200/月 | 工具型 | 标题/H1 |
| `og meta tags tester` | ~400/月 | 工具型 | H2/intro |
| `facebook debugger alternative` | ~600/月 | 工具型 | FAQ |
| `twitter card preview` | ~3,000/月 | 工具型 | Twitter 段落 |
| `linkedin post preview` | ~1,800/月 | 工具型 | LinkedIn 段落 |
| `discord link preview` | ~700/月 | 工具型 | Discord 段落 |
| `og:image size validator` | ~500/月 | 信息型 | 章节 |
| `social media meta checker` | ~350/月 | 工具型 | 标题 alt |

> 搜索量为 2026 Q2 估算(基于同类工具竞争密度 + Similarweb/Ahrefs 公开数据推断),不作为承诺指标,仅作优先级参考。

### 中文目标词(辅助,流量小但精准)

- `og 标签调试`
- `社交分享预览`
- `facebook 链接预览测试`

---

## 2. 页面标题(title tag,≤60 字符)

### 推荐版本

```
Open Graph Preview & Debugger — Free OG Tag Tester
```

**字符数:** 52 字符(含空格,不含 ` ` 引号)
**关键词覆盖:** `Open Graph Preview` + `Debugger` + `OG Tag Tester`
**点击诱因:** `Free` + 工具型承诺

### 备选

| 备选标题 | 字符数 | 适用场景 |
|---|---|---|
| `OG Preview & Debugger — Free Meta Tag Tester` | 47 | 主推关键词想换 OG 缩写 |
| `Open Graph Debugger — Free Social Preview Tool` | 52 | 想强调 "social" 维度 |
| `Free OG Tag Tester — Open Graph Preview Live` | 52 | 测试版,A/B 对比 |

### ❌ 不推荐

- ~~`OG Debugger`~~(12 字符,太短,浪费 SERP 空间)
- ~~`Open Graph Preview & Debugger | SEO 工具箱 | 免费在线 OG 标签测试工具`~~(超 60,会截断)

---

## 3. Meta Description(≤160 字符)

### 推荐版本

```
Free online Open Graph preview & debugger. Test OG meta tags live across Facebook, Twitter, LinkedIn, Discord & Slack. See how your links look before sharing.
```

**字符数:** 152 字符
**关键词覆盖:** `Open Graph preview & debugger` + `OG meta tags` + 5 个平台名(覆盖相关搜索)
**CTA:** `before sharing`(行动引导)

### 中文站备用描述(若 i18n 启用)

```
免费在线 Open Graph 预览与调试工具。实时测试 OG meta 标签在 Facebook、Twitter、LinkedIn、Discord、Slack 的显示效果,发布前先看清你的链接长什么样。
```

字符数:~92 字(中文密度更高,Google 中文 SERP 截断阈值较宽,放心用)

---

## 4. Canonical URL 建议

### 推荐路径

```
https://seo.webpenson.com/tools/og-preview-debugger/
```

### slug 候选

| slug | 理由 | 推荐度 |
|---|---|---|
| `og-preview-debugger` | ✅ 任务指定 / 短 / 含 3 个主关键词 | **首推** |
| `open-graph-debugger` | 主关键词字面匹配,但太长 | 备选 |
| `og-debugger` | 太短,失去 "preview" 关键词 | ❌ |

### i18n 配套

如果后续加英文版(`/en/tools/og-preview-debugger/`),frontmatter 用:

```yaml
translationKey: "og_preview_debugger"
```

参考 `serp-preview.md` / `title-length-checker.md` 的现有惯例。

---

## 5. 目标搜索意图分析

### 主意图:**Transactional(交易型,~65%)**

- 搜索者**立即**想用工具测试 OG 标签
- 期望:**输入 URL → 立即看到预览**,不要注册、不要上传
- 转化漏斗:搜索 → 进入工具 → 输入 → 看到结果(成功 = 跳出率低 + 停留时间长)

### 次要意图:**Informational(信息型,~25%)**

- 想了解 OG 标签是什么 / 怎么写 / og:image 多大尺寸合适
- 期望:FAQ 章节 + 实操建议
- 落地:`核心功能` + `常见问题` 区块

### 第三意图:**Navigational(导航型,~10%)**

- 直接搜 `webpenson og preview` / `seo.webpenson.com og`
- 通过 brand 名 + 工具名,信任本站

### 反例(不相关意图,不要做)

- ❌ 想做"Facebook 广告 preview"的(那是 Meta Ads Manager)
- ❌ 想做"Twitter pixel 调试"的(那是 Twitter Pixel Helper)

### 落地策略

- 首页首屏必须**直接看到输入框**(不要折叠)
- 输入框下方立即显示 5 平台预览(无需点击按钮)
- FAQ 区解释 "og:image 推荐尺寸 1200×630" / "og:title 和 title tag 区别"

---

## 6. 内部链接建议

### 强内链(必须做)

**A. 从 `serp-preview.md` 内链过来**

> 现有文案末尾或"常见问题"加入:
> "想看社交分享效果?试试 **Open Graph Preview & Debugger**([链接](/tools/og-preview-debugger/)) — Facebook、Twitter、LinkedIn 5 平台同步预览。"

理由:SERP Preview 和 OG Preview 是**姊妹工具**(SEO 分享双胞胎),搜索者经常两个都要。

**B. 从 `title-length-checker.md` 内链过来**

> "标题写好之后?别忘了检查 **Open Graph 标签** ([链接](/tools/og-preview-debugger/)) — og:title 和 SEO title 不一定一样。"

理由:Title Length 用户写完 SEO 标题,下一步自然要写 OG 标题。

**C. 从首页 `_index.md` 工具列表加入**

新分类 `### 社交媒体预览`(目前只有 `### SERP 与标题优化`):

```markdown
### SERP 与标题优化
- [SERP Preview 模拟器](/tools/serp-preview/) — ...
- [标题长度检测器](/tools/title-length-checker/) — ...

### 社交媒体优化
- [Open Graph Preview & Debugger](/tools/og-preview-debugger/) — 实时预览链接在 Facebook、Twitter、LinkedIn、Discord、Slack 的显示效果,纯前端运行。
```

### 弱内链(可做)

**D. 锚文本覆盖**

在 OG 工具页面**反向链回** SERP Preview + Title Length Checker,锚文本:

- `SERP 搜索结果预览` → `/tools/serp-preview/`
- `SEO 标题长度检测` → `/tools/title-length-checker/`

### 计划中工具(预留链接位)

`_index.md` 已预告 **Meta Description 检测 / 关键词密度分析 / 内链检查**。本工具上线后,可从 OG 页链向 **Meta Description 检测**(当它上线时)— og:description 复用 meta description,逻辑相关。

---

## 7. JSON-LD Schema 类型

### 主 schema:**WebApplication**(主推)

```json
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
```

### 辅助 schema:**FAQPage**(强烈建议,FAQ 区块底部)

参考 `serp-preview.md` 的 FAQPage 写法,6-8 条常见问题:

1. 什么是 Open Graph 标签?
2. og:image 推荐尺寸多大?
3. og:title 和 SEO title 必须一样吗?
4. Facebook 链接预览为什么不显示图片?
5. Twitter Card 和 Open Graph 有什么区别?
6. Discord / Slack 链接预览怎么工作?
7. 调试 OG 标签为什么要先看 og:image?
8. 怎么批量检查多个 URL 的 OG 标签?

### 第三 schema:**HowTo**(可选,加分项)

如果工具有"3 步使用"区块,加 HowTo:

```json
{
  "@type": "HowTo",
  "name": "如何使用 OG Preview Debugger 测试链接预览",
  "step": [
    {"@type": "HowToStep", "name": "粘贴 URL", "text": "输入要测试的网页 URL"},
    {"@type": "HowToStep", "name": "查看多平台预览", "text": "工具自动抓取 OG 标签并预览 5 个平台"},
    {"@type": "HowToStep", "name": "修复缺失标签", "text": "根据底部错误列表补充缺失的 og:* 属性"}
  ]
}
```

### ❌ 不推荐

- ~~`SoftwareApplication`~~ — 偏向桌面/手机应用,Web 工具用 `WebApplication` 更准
- ~~`Tool`~~ — Schema.org 无此类型,会被 Google 忽略

---

## 8. 社交分享预览文本建议(OG 自描述)

### 自我推荐(本工具自己的 og:* 标签)

```html
<!-- og:title (40-60 字符) -->
<meta property="og:title" content="Open Graph Preview & Debugger — Free OG Tag Tester">

<!-- og:description (100-200 字符) -->
<meta property="og:description" content="Free online Open Graph preview & debugger. Test OG meta tags live across Facebook, Twitter, LinkedIn, Discord & Slack before sharing.">

<!-- og:image (1200×630, < 8MB) -->
<meta property="og:image" content="https://seo.webpenson.com/og-images/og-preview-debugger.png">

<!-- og:image:alt -->
<meta property="og:image:alt" content="Open Graph Preview & Debugger tool showing Facebook, Twitter, LinkedIn previews side by side">

<!-- og:url -->
<meta property="og:url" content="https://seo.webpenson.com/tools/og-preview-debugger/">

<!-- og:type -->
<meta property="og:type" content="website">

<!-- og:site_name -->
<meta property="og:site_name" content="SEO 工具箱">
```

### 推荐 og:image 规格

| 维度 | 推荐值 | 备注 |
|---|---|---|
| 尺寸 | **1200 × 630 像素** | Facebook / LinkedIn 标准 |
| 格式 | PNG(无透明)或 JPG | Facebook 优先 PNG |
| 大小 | < 300 KB | < 8MB 硬性限制,小更快 |
| 内容 | 工具截图 + 标题 + logo | **不要**纯文字,转化率低 |
| Alt 文本 | 描述截图内容 | 可访问性 + 备用显示 |

### 设计建议(给 designer)

- 左:大标题 "Open Graph Preview & Debugger"
- 中:5 平台 logo 横向排列(Facebook / Twitter / LinkedIn / Discord / Slack)
- 右:输入框 mockup + "Try Free" 按钮
- 背景:`#0F172A`(深色,跟主站 SEO 工具箱视觉一致)

---

## 9. 竞品差异化分析

### 同类竞品(流量较高)

| 竞品 | 强项 | 弱点 | 我方机会 |
|---|---|---|---|
| **Facebook Sharing Debugger**(官方) | 权威、有 OG 缓存清除功能 | 仅 Facebook、抓取慢、有 rate limit | 多平台覆盖 |
| **metatags.io** | 视觉好、支持多平台 | 注册墙、强制注册 | 纯前端、不注册 |
| **OpenGraph.xyz** | 简洁 | 仅 OG,无 Twitter Card | 5 平台覆盖 |
| **Heystaks OG Checker** | 详细元数据 | 需付费 | 免费 + 中文友好 |
| **cards-dev.twitter.com**(官方) | Twitter 权威 | 仅 Twitter | 多平台 |

### 我方核心差异化(3 个卖点)

**1. 纯前端 + 多平台(技术差异化)**

- 5 平台同时预览(Facebook / Twitter / LinkedIn / Discord / Slack)
- **数据 100% 不上传** — 在浏览器本地完成抓取(CORS proxy 也不缓存)
- 跟主站 SEO 工具箱的"纯前端"叙事一脉相承(见 `_index.md`)

**2. 调试 + 预览(功能差异化)**

- 大多数竞品只能"预览",不能"调试"
- 我方:**显示缺失标签 / 标签长度警告 / og:image 尺寸校验**
- 例:og:image 找不到 → 红色提示 "Missing og:image — Facebook won't show preview"
- 例:og:title 超过 95 字符 → 橙色提示 "May be truncated on Facebook mobile"

**3. 中文友好(用户差异化)**

- 现有竞品几乎都是英文 UI,中文站长用着别扭
- 我方:**中文 UI + 中文 FAQ + og:title 中文字符宽度单独计算**
- 跟主站"中文站长"定位一致

### ❌ 不要做的事

- ❌ 做"Facebook OG 缓存清除"功能(那是 Facebook 官方的事,做了违反 ToS)
- ❌ 做"Twitter 申请白名单"功能(同上)
- ❌ 后端抓取 + 存储 URL — 纯前端故事破功,且有 GDPR 风险

---

## 10. Hugo 分类 / 标签建议

### Categories(顶层分类,跟现有工具保持一致)

```yaml
categories:
  - "SEO 工具"        # 必备(所有工具都在)
  - "社交媒体优化"    # 新分类(本工具首发,后续工具可复用)
  - "站长必备"        # 必备
```

**新增分类说明:** 现有 2 个工具都用了 `SEO 工具 / 搜索引擎优化 / 站长必备` 三件套。本工具因为主题不同,推荐把第二个分类从 `搜索引擎优化` 改为 `社交媒体优化` — 这样在 `/categories/` 页可以形成清晰的二级分组(SEO 类 vs 社交类)。

### Tags(自由添加,不在导航展示)

```yaml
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
```

### frontmatter 完整示例

```yaml
---
title: "Open Graph Preview & Debugger — Free OG Tag Tester"
description: "Free online Open Graph preview & debugger. Test OG meta tags live across Facebook, Twitter, LinkedIn, Discord & Slack before sharing."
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
```

---

## 11. 落地检查清单(开发自测)

- [ ] 文件创建:`content/tools/og-preview-debugger.md`
- [ ] shortcode 创建:`layouts/shortcodes/og-preview-debugger.html`
- [ ] 5 平台预览 UI(FB / Twitter / LinkedIn / Discord / Slack)
- [ ] og:image 1200×630 自动生成脚本(可选,见 [image_generate] skill)
- [ ] FAQPage JSON-LD 嵌入(6-8 条)
- [ ] WebApplication JSON-LD 嵌入
- [ ] 自描述 og:title / og:description / og:image 设置
- [ ] 内链更新:`_index.md` 工具列表 + `serp-preview.md` + `title-length-checker.md`
- [ ] `hugo --gc --minify` 构建无错误
- [ ] `/tools/og-preview-debugger/` 访问 200,FAQ 区块折叠正常
- [ ] PageSpeed Insights 分数 ≥ 90(纯前端天然高分)
- [ ] Schema 验证:`https://search.google.com/test/rich-results` 通过

---

## 12. 上线后监控指标(30 天)

| 指标 | 目标值 | 监测方式 |
|---|---|---|
| Google 收录 | ≤ 7 天收录 | `site:seo.webpenson.com/tools/og-preview-debugger/` |
| 自然点击 CTR | ≥ 5% | Google Search Console |
| 平均停留时间 | ≥ 90 秒 | GA4 / Umami |
| 跳出率 | ≤ 60% | GA4 / Umami |
| FAQ rich result 展示 | 出现 ≥ 3 条 | GSC "增强功能" |
| 内链 SERP Preview 的 CTR | +10% | UTM 追踪(可选) |

---

## 13. 备注 / 待确认事项

1. **域名确认:** 任务说 CF Pages 是 `tools.webpenson.com`,实际 `baseURL` 是 `seo.webpenson.com`。请阿南确认最终部署域名,再决定 canonical URL。
2. **工具是单页还是独立 shortcode:** 建议沿用现有模式(单页 + shortcode),与 `serp-preview.md` / `title-length-checker.md` 一致。
3. **是否做英文版:** 现有 2 个工具都没看到 `/en/` 目录,本工具可暂只做中文,英文版优先级 P1。
4. **是否需要 sitemap 收录触发:** Hugo 默认 `sitemap.xml` 会自动收录 `content/tools/` 下所有页面,无需额外操作。
5. **是否纳入 daily-scout 调研范围:** 否(这是工具页,不是市场调研)。

---

**STRATEGY.md 结束。开发启动前请 main agent 确认第 13 节待办事项。**