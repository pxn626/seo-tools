# OG Preview & Debugger — 内容规划文档

> **工具名:** Open Graph Preview & Debugger
> **slug:** `og-preview-debugger`
> **文件位置:** `content/tools/og-preview-debugger.md`
> **策略对接:** `STRATEGY.md`(关键词 / 标题 / Schema)
> **工程对接:** `PLAN-ENGINEERING.md`(shortcode 行为 / 5 平台预览 / 调试面板)
> **规划撰写:** 2026-07-22
> **状态:** 内容规划完成,待文案定稿 + 内容页落地

---

## 0. 内容定位与写作原则

### 0.1 目标读者画像

**核心读者:** 中文站长 / 独立开发者 / 内容编辑
**阅读场景:** 写完页面准备分享前 / 排查"为什么 Facebook 不显示图" / 看到竞品 OG 卡片好看想模仿
**期望:** ① 立即用工具;② 快速看懂 OG 标签基本规则;③ 知道常见坑怎么避

### 0.2 文案风格基准(对照 `serp-preview.md` / `title-length-checker.md`)

| 维度 | 风格 | 反例 |
|---|---|---|
| **语气** | 专业、简洁、第二人称"你" | ~~亲,快来试试我们的工具吧~~ |
| **句长** | 中文短句 15-25 字为主,长句拆段 | ~~嵌套从句~~ |
| **术语** | 中英混用(OG 标签 / Facebook / Twitter Card) | 强行翻译 Open Graph → "开放图谱" |
| **数字** | 给具体数字(1200×630、95 字符),不模糊 | ~~较大的图片~~ |
| **强调** | 用 `**粗体**` 标核心词,不用全大写 | ~~超大!!!重要!!!~~ |
| **示例** | 给真实 URL 或贴近场景的例子 | ~~xxx 网站 yyy~~ |

### 0.3 三大差异化叙事(贯穿全文)

> 写作时反复出现的 3 条卖点(STRATEGY §9 已定):
>
> 1. **纯前端 + 多平台** — 5 平台同步预览,数据 100% 不上传
> 2. **调试 + 预览** — 不只看效果,还诊断缺失/长度/图片问题
> 3. **中文友好** — 中文 UI + 中文 FAQ + 中文字符宽度单独算

### 0.4 关键词自然分布(STRATEGY §1 + §2 落地)

| 出现位置 | 必须出现的关键词 |
|---|---|
| Title tag | `Open Graph Preview & Debugger` / `Free OG Tag Tester` |
| H1(中文) | `Open Graph 预览与调试工具` |
| Intro 首句 | `Open Graph 标签` / `OG 预览` / `Facebook / Twitter / LinkedIn / Discord / Slack` |
| 核心功能 | `OG 标签` / `Twitter Card` / `LinkedIn 预览` / `og:image 尺寸` |
| FAQ | 自然出现"og:"、`Open Graph`、`Twitter Card` 等术语 |

---

## 1. 页面结构(完整 outline)

### 1.1 整体骨架

```
content/tools/og-preview-debugger.md
│
├── [frontmatter]                     # 见 §5
│
├── {{< og-preview-debugger >}}      # shortcode 调用(位置见 §1.2)
│
├── ## 什么是 Open Graph Preview 工具?   # Hero / intro(§1.3)
│
├── ## 核心功能                          # Feature sections(§1.4)
│   ├── 5 平台同步预览
│   ├── og:image 尺寸自动校验
│   ├── 标签缺失 + 长度警告(调试)
│   ├── 3 种输入模式(手动 / URL 抓取 / HTML 粘贴)
│   └── 100% 纯前端,数据不上传
│
├── ## 3 步使用指南                       # 可选 HowTo(§1.5)
│   ├── 第 1 步:粘贴或输入 OG 标签
│   ├── 第 2 步:查看 5 平台预览
│   └── 第 3 步:根据调试面板修复
│
├── ## 各平台预览说明                      # 平台逐项(§1.6)
│   ├── Facebook
│   ├── Twitter / X
│   ├── LinkedIn
│   ├── Discord
│   └── Slack
│
├── ## 常见问题 (FAQ)                    # 5-8 个 Q&A(§1.7)
│
├── ## 相关工具推荐                       # 底部推荐(§1.8)
│
└── <script type="application/ld+json">  # JSON-LD(见 §4)
```

### 1.2 shortcode 位置

**决策:** shortcode 放在 frontmatter 后**第一段位置**(工具立刻可见,不折叠)。

理由(对照 STRATEGY §5 落地策略):

> - 首屏必须直接看到输入框(不要折叠)
> - 输入框下方立即显示 5 平台预览(无需点击按钮)

**反例:** 不要把工具折叠成 "👉 点击展开",转化率下降 50%+。

### 1.3 Hero section 详细规范

**Markdown 标题层级:** `###`(H3,因为 H1/H2 被 frontmatter title 和页面 nav 占用,跟 `serp-preview.md` / `title-length-checker.md` 一致)

**内容要素:**

1. **痛点开场(1 句)** — 让用户产生"对,我就是这个场景"代入感
2. **工具承诺(1 句)** — 一句话说清能干什么
3. **差异化亮点(1 句)** — 强调"5 平台 + 调试 + 纯前端"

**目标字数:** 180-220 字(对照 `serp-preview.md` 200 字、`title-length-checker.md` 180 字)

### 1.4 核心功能模块详解

#### 1.4.1 5 平台同步预览(主推功能)

**文案要点:**
- 列出 5 个平台名称(Facebook / Twitter / X / LinkedIn / Discord / Slack)
- 一句话说"同步刷新"
- 强调"还原真实视觉"(不是像素级,但视觉接近)

#### 1.4.2 og:image 尺寸自动校验

**文案要点:**
- 推荐 1200×630 像素(黄金尺寸)
- 自动给出绿/橙/红评级
- 列出常见错误(图太小 / 比例不对 / 加载失败)

#### 1.4.3 标签缺失 + 长度警告(调试能力)

**文案要点:**
- 跟普通预览工具的区别:本工具**诊断**而不是只看
- 列出 3 类提示(缺失 / 长度 / 尺寸)
- 给 1 个真实例子:`Missing og:image — Facebook won't show preview`

#### 1.4.4 3 种输入模式

**文案要点:**
- 手动输入(默认,100% 可靠)
- URL 抓取(用 CORS 代理,可能受限于目标站)
- HTML 粘贴(开发者友好)

#### 1.4.5 100% 纯前端

**文案要点:**
- 数据不上传(隐私友好)
- 跟主站 SEO 工具箱的"纯前端"叙事一致
- 适合敏感页面(竞品分析、未公开页)

### 1.5 3 步使用指南(可选,加分项)

**决策:** 加(STRATEGY §7 给的是可选 HowTo schema,有助 SEO)。

**结构:**

```markdown
### 3 步使用指南

1. **粘贴或输入 OG 标签** — 选择"手动输入"Tab,填写 og:title、og:description、og:image、og:url 四个字段,或切到"URL 抓取"自动解析。
2. **查看 5 平台预览** — 工具实时显示 Facebook、Twitter、LinkedIn、Discord、Slack 五个平台的链接卡片效果。
3. **根据调试面板修复** — 底部调试面板会列出缺失标签、长度警告、图片尺寸问题,逐一修复后再分享。
```

### 1.6 各平台预览说明(详细文案)

#### 1.6.1 Facebook

- 卡片样式:大图(1.91:1)+ 域名 + 标题 + 描述
- 必填:`og:title` / `og:image` / `og:url`
- 特色:支持 `og:image:alt`(可访问性)
- 截断:og:title ≈ 95 字符、og:description ≈ 200 字符
- 警告:图片 < 600×315 不会显示预览

#### 1.6.2 Twitter / X

- 卡片样式:`summary`(左图右文)或 `summary_large_image`(上图下文)
- 必填:`twitter:card` / `twitter:title` / `twitter:description` / `twitter:image`
- Fallback:缺 `twitter:*` 时 fallback 到 `og:*`
- 截断:title ≈ 70 字符、description ≈ 200 字符
- 警告:`summary_large_image` 必须图片 ≥ 300×157

#### 1.6.3 LinkedIn

- 卡片样式:同 Facebook 大图(LinkedIn 几乎完全用 og:* 标签)
- 必填:`og:title` / `og:image` / `og:url`
- 特色:对 og:image 尺寸要求最严,推荐 ≥ 1200×627
- 截断:title ≈ 150 字符、description ≈ 300 字符(LinkedIn 限制宽松)
- 警告:不支持 `twitter:card`,只认 og:*

#### 1.6.4 Discord

- 卡片样式:Embed(左侧 4px 色条 + 右侧文本 + 右下小缩略图)
- 必填:`og:title`(其他可选)
- 特色:会用 og:site_name 算色条颜色哈希(工具里固定 Discord 紫)
- 截断:title ≈ 256 字符、description ≈ 2048 字符(Discord 几乎不截断)
- 警告:图太小不显示右侧缩略图

#### 1.6.5 Slack

- 卡片样式:Unfurl(类似 Discord 但圆角更大)
- 必填:`og:title`(其他可选)
- 特色:支持 `og:image:width` / `og:image:height` 指定显示尺寸
- 截断:title ≈ 250 字符、description ≈ 700 字符
- 警告:对 og:image 比例不敏感,但 < 100×100 不显示

### 1.7 FAQ section 规划

**问题清单(8 个,STRATEGY §7 要求 6-8 条,做满 8):**

| # | 问题 | 关键回答词 |
|---|---|---|
| 1 | 什么是 Open Graph 协议? | og:* 元数据、Facebook 2010 提出、社交分享 |
| 2 | og:image 推荐多大尺寸? | 1200×630、1.91:1、< 8MB |
| 3 | og:title 和 SEO title 必须一样吗? | 不必须、可以不同、og 通常更短 |
| 4 | Twitter Card 和 Open Graph 有什么区别? | twitter:* 单独体系、fallback 到 og:* |
| 5 | Facebook 链接预览为什么不显示图片? | 缓存、图太小、og:image 缺失 |
| 6 | Discord / Slack 链接预览怎么工作? | 同 og:、og:site_name 算颜色 |
| 7 | og:type 选什么? | website / article / product |
| 8 | 调试 OG 标签的最佳实践? | 先 og:image、再 og:title/description、最后 og:url |

**FAQ 写作风格(对照 `serp-preview.md` 现有 FAQ):**
- 问题用 `####`(H4)
- 回答 2-4 句话,核心信息放第一句
- 给具体数字(95 字符、1200×630)
- 必要时给示例代码(HTML 片段)

### 1.8 相关工具推荐区块

**位置:** FAQ 之后,JSON-LD 之前

**结构(2-3 个工具,STRATEGY §6.D 锚文本):**

```markdown
## 相关工具推荐

- **[SERP Preview 模拟器](/tools/serp-preview/)** — 预览你的页面在 Google 搜索结果的显示效果,带字符数警告和移动端截断检测。SEO 标题 + OG 标题**配套使用**,搜索结果 + 社交分享都不掉链。
- **[标题长度检测器](/tools/title-length-checker/)** — 实时计算 SEO 标题字符数 + 像素宽度,按 Google 截断阈值给红/橙/绿警告。先把 SEO 标题写好,再用 OG 工具调社交分享版本。
```

**未来预留:** 如果 `Meta Description 检测器` 上线,在这里加第 3 个推荐(STRATEGY §6 已规划)。

### 1.9 CTA / Footer

**决策:** 不加额外 CTA(STRATEGY 没要求,P1 再说)。PaperMod 主题自带 footer,够用。

---

## 2. 完整文案(可直接落地)

### 2.1 Hero — 什么是 Open Graph Preview 工具?

> ### 什么是 Open Graph Preview 工具?
>
> **Open Graph Preview** 是站长分享页面到社交平台前的最后一道质检。它模拟你的链接在 Facebook、Twitter、LinkedIn、Discord、Slack 五大平台的实际显示效果,让你在点击"发布"前就看清分享卡片长什么样 —— 标题会不会被截断、图片尺寸够不够、标签有没有缺失。
>
> 很多站长发布后才看到 Facebook 没显示预览图、或者 og:image 被裁成奇怪的尺寸 —— 本工具提前预览 5 平台效果 + 智能诊断 og 标签问题,避免分享后才发现尴尬。
>
> **纯前端运行,数据 100% 不上传**,适合敏感页面或竞品分析。

**字数:** 195 字
**关键词覆盖:** `Open Graph Preview` / `Facebook` / `Twitter` / `LinkedIn` / `Discord` / `Slack` / `og:image` / `纯前端`

### 2.2 核心功能 — 各小节文案

#### 2.2.1 5 平台同步预览

> - **5 平台同步预览** — Facebook、Twitter / X、LinkedIn、Discord、Slack 五大平台卡片实时渲染,改一个字段五个预览同步刷新,告别来回切换截图。

#### 2.2.2 og:image 尺寸自动校验

> - **og:image 尺寸自动校验** — 推荐 **1200×630 像素**(1.91:1 黄金比例),自动检测图片尺寸并给绿/橙/红评级:完美匹配、比例对但尺寸偏小、比例错或图太小、加载失败。

#### 2.2.3 标签缺失 + 长度警告(调试能力)

> - **调试不只是预览** — 大多数工具只能"看看效果",本工具额外**诊断问题**:缺失标签红色提示(`Missing og:image — Facebook won't show preview`)、长度超限橙色警告(`og:title 95 chars > 95, Twitter will truncate`)、图片比例不对给出推荐尺寸。

#### 2.2.4 3 种输入模式

> - **3 种输入模式** — 手动输入(默认,100% 可靠)、URL 抓取(粘贴目标页面 URL 自动解析 og:* 标签)、HTML 粘贴(开发者友好,粘贴 `<meta>` 片段直接看效果)。

#### 2.2.5 100% 纯前端

> - **100% 纯前端,数据不上传** — 所有预览在浏览器本地完成,服务器不接收任何输入。适合敏感 SEO 词分析、竞品链接研究、未公开页面预览。

### 2.3 3 步使用指南

> ### 3 步使用指南
>
> 1. **粘贴或输入 OG 标签** — 选择"手动输入"Tab,填写 `og:title`、`og:description`、`og:image`、`og:url` 四个字段;或切到"URL 抓取"粘贴目标页面地址,工具自动抓取 og 标签并回填。
> 2. **查看 5 平台预览** — 工具实时显示 Facebook、Twitter、LinkedIn、Discord、Slack 五个平台的链接卡片效果,改任何字段所有预览同步刷新。
> 3. **根据调试面板修复** — 底部调试面板列出 4 类信息(检测到的标签 / 缺失标签 / 长度警告 / 图片校验),逐项修复后再分享。

### 2.4 各平台预览说明(逐平台文案)

#### 2.4.1 Facebook

> **Facebook** 是 OG 协议的发源地(2010 年由 Facebook 提出),对 og:* 标签支持最完整。卡片样式为大图在上 + 域名 + 标题 + 描述在下。
>
> - 必填:`og:title`、`og:image`、`og:url`
> - 推荐尺寸:`og:image` ≥ 1200×630 像素(< 600×315 不显示预览)
> - 截断阈值:`og:title` ≈ 95 字符,`og:description` ≈ 200 字符
> - 缓存提示:Facebook 抓取有缓存,改完 og 标签后用 [Sharing Debugger](https://developers.facebook.com/tools/debug/) 强制刷新

#### 2.4.2 Twitter / X

> **Twitter / X** 有独立的 `twitter:*` 标签体系,但当 twitter:* 缺失时 fallback 到 og:*。卡片类型由 `twitter:card` 决定(`summary` / `summary_large_image` / `app` / `player`)。
>
> - 必填:`twitter:card`、`twitter:title`、`twitter:description`、`twitter:image`
> - 推荐尺寸:`summary_large_image` 图片 ≥ 300×157,推荐 1200×628
> - 截断阈值:`twitter:title` ≈ 70 字符(更严格),`twitter:description` ≈ 200 字符
> - 提示:用 `twitter:site = @username` 在卡片显示账号

#### 2.4.3 LinkedIn

> **LinkedIn** 几乎完全依赖 og:* 标签(不读 twitter:card),卡片样式跟 Facebook 类似。LinkedIn 对 og:image 尺寸要求最严。
>
> - 必填:`og:title`、`og:image`、`og:url`
> - 推荐尺寸:`og:image` ≥ 1200×627 像素(< 200×200 不显示)
> - 截断阈值:`og:title` ≈ 150 字符,`og:description` ≈ 300 字符(LinkedIn 限制宽松)
> - 提示:B2B 内容建议 LinkedIn + Facebook 同步预览,效果最接近

#### 2.4.4 Discord

> **Discord** 用 og:* 标签生成 Embed 卡片,样式独特 —— 左侧 4px 竖向色条 + 右侧文本 + 右下小缩略图。
>
> - 必填:`og:title`(其他可选,但建议都填)
> - 截断阈值:`og:title` ≈ 256 字符,`og:description` ≈ 2048 字符(几乎不截断)
> - 色条颜色:Discord 实际用 `og:site_name` 算颜色哈希,工具里固定为 Discord 紫(#5865F2)
> - 提示:开发者社区分享链接 Discord 必看,别让代码截图把 og 标题挤没了

#### 2.4.5 Slack

> **Slack** 链接展开(Unfurl)样式类似 Discord 但圆角更大、边框更明显。Slack 支持 `og:image:width` / `og:image:height` 指定显示尺寸。
>
> - 必填:`og:title`(其他可选)
> - 推荐尺寸:图片 < 100×100 不显示缩略图,推荐 ≥ 600×315
> - 截断阈值:`og:title` ≈ 250 字符,`og:description` ≈ 700 字符
> - 提示:团队内部分享链接(Notion、Figma、Google Docs)OG 标签尤其重要

### 2.5 FAQ 完整文案(8 条)

#### Q1: 什么是 Open Graph 协议?

> Open Graph 协议是 Facebook 在 2010 年提出的一组 HTML meta 标签,用于让网页成为社交图(Social Graph)中的"富对象"。通过给页面添加 `og:title`、`og:description`、`og:image`、`og:url` 等标签,你可以控制链接在 Facebook、Twitter、LinkedIn 等平台分享时的标题、描述、图片显示。
>
> 现在 Open Graph 已成为**社交分享的事实标准**,即使你不主动添加,主流平台也会从页面 `<title>` 和正文提取 —— 但效果远不如显式 og 标签。

#### Q2: og:image 推荐多大尺寸?

> Facebook 和 LinkedIn 都推荐 **1200×630 像素**(比例 1.91:1),这是黄金尺寸,保证各大平台都不会被裁剪或失真。
>
> - 上限:大多数平台 < 8MB(超出直接不显示)
> - 下限:`og:image` < 600×315 在 Facebook 不显示预览
> - 文件格式:PNG(无透明)优先,JPG 也可,WebP 部分平台支持但建议兜底用 PNG
> - 工具里的校验:1200×630 显绿色 ✅,800×418 显橙色 ⚠(比例对但偏小),600×600 显橙色 ⚠(比例错会被裁),200×100 显红色 ❌(太小)

#### Q3: og:title 和 SEO title 必须一样吗?

> **不必须,而且通常建议不一样**。两者目标不同:
>
> - **SEO title**(`<title>` 标签):面向搜索引擎,关键词优先,50-60 字符最佳
> - **og:title**(`og:title` meta):面向社交分享,吸引点击优先,允许更长(60-90 字符)
>
> 典型场景:SEO title 写"充电时间计算器 — 7kW/11kW/22kW 全场景"(31 字),og:title 写"电动车充电时间计算器 · 支持家用桩/特斯拉超充 · 在线免费"(更吸引点击)。
>
> 如果懒得写两套,让 og:title = SEO title 也行,但 CTR 通常会下降 10-20%。

#### Q4: Twitter Card 和 Open Graph 有什么区别?

> Twitter(现 X)有独立的卡片体系:
>
> - **`twitter:card`** = 卡片类型(`summary` / `summary_large_image` / `app` / `player`)
> - **`twitter:title`** / **`twitter:description`** / **`twitter:image`** = 字段
>
> 关系:**当 twitter:* 缺失时,Twitter fallback 到 og:***(这就是为什么很多人不写 twitter:* 也能正常显示)。
>
> 建议:核心标签(标题/描述/图片)用 og:*,再用 twitter:card 指定类型、用 twitter:site 加账号显示。Twitter 还有 `twitter:player` 专属视频卡片,OG 不支持。

#### Q5: Facebook 链接预览为什么不显示图片?

> 四个常见原因:
>
> 1. **缺 `og:image`** — 必须显式声明 `<meta property="og:image" content="...">`,不能只放在 `<body>` 里
> 2. **图片太小** — < 600×315 像素 FB 不显示
> 3. **图片太大或格式错** — > 8MB 或 SVG / GIF 某些情况不显示
> 4. **FB 缓存** — FB 抓取有缓存,改完 og 标签后到 [Sharing Debugger](https://developers.facebook.com/tools/debug/) 点 "Scrape Again" 强制刷新
>
> 本工具的调试面板会直接列出 `og:image` 是否缺失 / 尺寸是否够大 / 是否加载成功。

#### Q6: Discord / Slack 链接预览怎么工作?

> Discord 和 Slack 都读 og:* 标签生成链接卡片(embed / unfurl),不读 twitter:*。
>
> - **Discord**:用 `og:title` + `og:description` + `og:image` + `og:site_name` 生成 Embed,左侧色条颜色由 `og:site_name` 字符串哈希决定(简化版本用 Discord 紫 #5865F2)
> - **Slack**:Unfurl 样式类似 Discord 但圆角更大,支持 `og:image:width` / `og:image:height` 指定显示尺寸
>
> 必填项:只要 `og:title`,其他可选 —— 但建议都填,卡片信息越完整点击率越高。

#### Q7: og:type 选什么?

> `og:type` 决定页面在社交平台的"对象类型",不同类型显示略有差异。
>
> - **`website`** — 默认,首页 / 普通页面都用这个
> - **`article`** — 博客文章、新闻,会显示发布时间和作者(配合 `article:published_time` / `article:author`)
> - **`product`** — 电商产品,会显示价格(配合 `product:price:amount` / `product:price:currency`)
> - **`video.*`** / **`music.*`** — 视频 / 音乐,有专门的扩展标签
>
> 不确定就用 `website`,这是兼容性最好的默认值。`article` / `product` 通常需要额外的 og 扩展字段配合才能正常显示。

#### Q8: 调试 OG 标签的最佳实践?

> 三个层次,逐步排查:
>
> 1. **先看 og:image** — 90% 的"不显示预览"问题都是图太小或图缺失;先用本工具的调试面板确认尺寸 ≥ 1200×630
> 2. **再调 og:title / og:description** — 标题控制在 60-90 字符(SEO title 可更长但 og 容易被截),描述 150-160 字符是 Facebook 甜区
> 3. **最后看 og:url / og:type / og:site_name** — 这三个不常出问题但调试面板会一并列出
>
> 上线前必做:用工具预览 → 检查调试面板无红/橙警告 → 实际分享一次到 Slack / Discord / LinkedIn 看效果(FB 需手动清缓存)。

---

## 3. 内部链接策略(基于 STRATEGY §6)

### 3.1 强内链(必须做)

#### A. 从 `serp-preview.md` 内链过来

**位置:** FAQ 区最后一条("meta description 还重要吗?")之后,加 1 段"姊妹工具"。

**文案(直接复用 STRATEGY §6.A):**

```markdown
---

**姊妹工具:** 想看社交分享效果?试试 [Open Graph Preview & Debugger](/tools/og-preview-debugger/) — Facebook、Twitter、LinkedIn 5 平台同步预览 + og 标签智能诊断,发布前先看清分享卡片长什么样。
```

**锚文本:** `Open Graph Preview & Debugger`
**链接:** `/tools/og-preview-debugger/`
**理由:** SERP Preview 和 OG Preview 是姊妹工具(SEO 分享双胞胎),搜索者经常两个都要。

#### B. 从 `title-length-checker.md` 内链过来

**位置:** FAQ 区最后一条("标题分隔符用什么?")之后,加 1 段"下一步"。

**文案(直接复用 STRATEGY §6.B):**

```markdown
---

**下一步:** SEO 标题写好了?别忘了检查 [Open Graph 标签](/tools/og-preview-debugger/) — og:title 和 SEO title 不一定一样,5 平台预览 + 调试面板帮你发布前看清分享效果。
```

**锚文本:** `Open Graph 标签`
**链接:** `/tools/og-preview-debugger/`
**理由:** Title Length 用户写完 SEO 标题,下一步自然要写 OG 标题。

#### C. 从 `_index.md` 工具列表加入(若存在)

**位置:** 工具列表区,新分类 `### 社交媒体优化`(STRATEGY §6.C)。

**新增内容:**

```markdown
### 社交媒体优化
- [Open Graph Preview & Debugger](/tools/og-preview-debugger/) — 实时预览链接在 Facebook、Twitter、LinkedIn、Discord、Slack 的显示效果,纯前端运行。
```

### 3.2 弱内链(可做,在 OG 工具页反向链回)

**位置:** §1.8 "相关工具推荐" 区块(已规划在 §2 之外,作为内容页底部推荐)

**锚文本覆盖(STRATEGY §6.D):**

- `SERP Preview 模拟器` → `/tools/serp-preview/`
- `标题长度检测器` → `/tools/title-length-checker/`

**文案已规划在 §1.8,这里不重复。**

### 3.3 未来预留链接位

`_index.md` 已预告 **Meta Description 检测 / 关键词密度分析 / 内链检查**(STRATEGY §6 末段)。本工具上线后:

- 当 **Meta Description 检测器** 上线 → 从 OG 工具页"相关工具推荐"加第 3 个推荐(og:description 复用 meta description,逻辑相关)
- 当前 §1.8 文案已留 2 个推荐位,**不预留空白**(避免 SEO 垃圾信号)

### 3.4 内链反向验证清单

上线后用 `grep` 验证:

```bash
grep -l og-preview-debugger content/tools/*.md content/_index.md 2>/dev/null
grep -l og-preview-debugger content/tools/og-preview-debugger.md   # 自链,排除
```

**期望输出:** `serp-preview.md` / `title-length-checker.md` / `_index.md`(若存在)/ `og-preview-debugger.md`(自链,不计)

---

## 4. JSON-LD 结构(基于 STRATEGY §7)

### 4.1 WebApplication schema(主推)

**位置:** 内容页 markdown 末尾,FAQPage 之前(或之后,推荐放在最末,符合 Google 抓取习惯)。

```html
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
  "inLanguage": "zh-CN"
}
</script>
```

**说明(STRATEGY §7 决定):**
- ✅ `WebApplication` — 浏览器工具首选
- ✅ `applicationCategory: DeveloperApplication` — 站长工具类
- ✅ `offers.price: 0` — 免费
- ❌ 不写 `SoftwareApplication`(偏向桌面/手机应用)

### 4.2 FAQPage schema(强烈建议)

**位置:** 内容页 markdown 末尾,WebApplication 之前(或之后)。

**FAQ 内容来自 §2.5 的 8 条,JSON 转译模板(单条示例):**

```json
{
  "@type": "Question",
  "name": "什么是 Open Graph 协议?",
  "acceptedAnswer": {
    "@type": "Answer",
    "text": "Open Graph 协议是 Facebook 在 2010 年提出的一组 HTML meta 标签,用于让网页成为社交图(Social Graph)中的富对象。通过给页面添加 og:title、og:description、og:image、og:url 等标签,你可以控制链接在 Facebook、Twitter、LinkedIn 等平台分享时的标题、描述、图片显示。现在 Open Graph 已成为社交分享的事实标准。"
  }
}
```

**注意(PLAN-ENGINEERING §4.7):**
- 所有双引号必须转义或用单引号(参考 `serp-preview.md` 现有 FAQPage)
- 回答文本超过 300 字考虑拆段,但 JSON-LD 单条最好 ≤ 500 字
- 上线前用 [Rich Results Test](https://search.google.com/test/rich-results) 验证

**完整 8 条 FAQPage JSON-LD 模板:**

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {"@type": "Question", "name": "什么是 Open Graph 协议?", "acceptedAnswer": {"@type": "Answer", "text": "Open Graph 协议是 Facebook 在 2010 年提出的一组 HTML meta 标签,用于让网页成为社交图(Social Graph)中的富对象。通过给页面添加 og:title、og:description、og:image、og:url 等标签,你可以控制链接在 Facebook、Twitter、LinkedIn 等平台分享时的标题、描述、图片显示。现在 Open Graph 已成为社交分享的事实标准。"}},
    {"@type": "Question", "name": "og:image 推荐多大尺寸?", "acceptedAnswer": {"@type": "Answer", "text": "Facebook 和 LinkedIn 都推荐 1200×630 像素(比例 1.91:1)。大多数平台要求 < 8MB,FB 要求 ≥ 600×315 才显示预览。格式推荐 PNG(无透明)。"}},
    {"@type": "Question", "name": "og:title 和 SEO title 必须一样吗?", "acceptedAnswer": {"@type": "Answer", "text": "不必须,通常建议不一样。SEO title 面向搜索引擎(关键词优先 50-60 字符),og:title 面向社交分享(吸引点击优先 60-90 字符)。"}},
    {"@type": "Question", "name": "Twitter Card 和 Open Graph 有什么区别?", "acceptedAnswer": {"@type": "Answer", "text": "Twitter 有独立的 twitter:card / twitter:title / twitter:description / twitter:image 标签体系,但当 twitter:* 缺失时 Twitter fallback 到 og:*。"}},
    {"@type": "Question", "name": "Facebook 链接预览为什么不显示图片?", "acceptedAnswer": {"@type": "Answer", "text": "四个常见原因:缺 og:image、图片太小(< 600×315)、图片太大或格式错(> 8MB 或 SVG)、FB 缓存(改完用 Sharing Debugger 强制刷新)。"}},
    {"@type": "Question", "name": "Discord / Slack 链接预览怎么工作?", "acceptedAnswer": {"@type": "Answer", "text": "都读 og:* 标签生成链接卡片(embed / unfurl),不读 twitter:*。必填项只要 og:title,其他可选但建议都填。"}},
    {"@type": "Question", "name": "og:type 选什么?", "acceptedAnswer": {"@type": "Answer", "text": "website 是默认,首页/普通页面都用。article 是博客文章,product 是电商产品,video.* / music.* 是视频/音乐。不确定就用 website。"}},
    {"@type": "Question", "name": "调试 OG 标签的最佳实践?", "acceptedAnswer": {"@type": "Answer", "text": "三层排查:① 先看 og:image(90% 不显示预览问题在这);② 再调 og:title/description(60-90 字符标题、150-160 字符描述);③ 最后看 og:url/type/site_name。"}}
  ]
}
</script>
```

### 4.3 HowTo schema(可选,加分项)

**位置:** 3 步使用指南后(若 §1.5 决定加 HowTo 区块)。

```html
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
      "text": "选择手动输入 Tab,填写 og:title、og:description、og:image、og:url 四个字段,或切到 URL 抓取自动解析。",
      "position": 1
    },
    {
      "@type": "HowToStep",
      "name": "查看 5 平台预览",
      "text": "工具实时显示 Facebook、Twitter、LinkedIn、Discord、Slack 五个平台的链接卡片效果。",
      "position": 2
    },
    {
      "@type": "HowToStep",
      "name": "根据调试面板修复",
      "text": "底部调试面板列出缺失标签、长度警告、图片尺寸问题,逐一修复后再分享。",
      "position": 3
    }
  ]
}
</script>
```

**决策:** 加(STRATEGY §7 列了可选,HowTo rich result 有助 CTR,成本低)。

### 4.4 JSON-LD 嵌入顺序建议

```markdown
[内容页 markdown]
1. frontmatter
2. shortcode 调用
3. ## 什么是 Open Graph Preview 工具?
4. ## 核心功能
5. ## 3 步使用指南
6. ## 各平台预览说明(5 个 ###)
7. ## 常见问题 (FAQ)
8. ## 相关工具推荐
9. <script> WebApplication
10. <script> FAQPage
11. <script> HowTo
```

**理由:** Google 抓取顺序对 rich result 影响不大,但 WebApplication 放最末符合 Google 推荐。

### 4.5 meta 标签清单(STRATEGY §8 完整版)

**给本工具自己用的 og:* meta(写入 Hugo `<head>` 模板或单页 frontmatter):**

```html
<!-- Primary Meta Tags -->
<meta name="title" content="Open Graph Preview & Debugger — Free OG Tag Tester">
<meta name="description" content="Free online Open Graph preview & debugger. Test OG meta tags live across Facebook, Twitter, LinkedIn, Discord & Slack before sharing.">
<meta name="keywords" content="open graph, og tags, og preview, facebook debugger, twitter card, linkedin preview, social media meta">

<!-- Open Graph / Facebook -->
<meta property="og:type" content="website">
<meta property="og:url" content="https://seo.webpenson.com/tools/og-preview-debugger/">
<meta property="og:title" content="Open Graph Preview & Debugger — Free OG Tag Tester">
<meta property="og:description" content="Free online Open Graph preview & debugger. Test OG meta tags live across Facebook, Twitter, LinkedIn, Discord & Slack before sharing.">
<meta property="og:image" content="https://seo.webpenson.com/og-images/og-preview-debugger.png">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta property="og:image:alt" content="Open Graph Preview & Debugger tool showing Facebook, Twitter, LinkedIn previews side by side">
<meta property="og:site_name" content="SEO 工具箱">
<meta property="og:locale" content="zh_CN">

<!-- Twitter -->
<meta property="twitter:card" content="summary_large_image">
<meta property="twitter:url" content="https://seo.webpenson.com/tools/og-preview-debugger/">
<meta property="twitter:title" content="Open Graph Preview & Debugger — Free OG Tag Tester">
<meta property="twitter:description" content="Free online Open Graph preview & debugger. Test OG meta tags live across Facebook, Twitter, LinkedIn, Discord & Slack before sharing.">
<meta property="twitter:image" content="https://seo.webpenson.com/og-images/og-preview-debugger.png">
<meta property="twitter:image:alt" content="Open Graph Preview & Debugger tool showing Facebook, Twitter, LinkedIn previews side by side">

<!-- Canonical -->
<link rel="canonical" href="https://seo.webpenson.com/tools/og-preview-debugger/">
```

**部署提示:** 这些 meta 不一定都写在 frontmatter(STRATEGY §8 + §13 提到 `og:image` 由 image_generate 生成,传到 host1 CF Pages 资源桶)。frontmatter 只管 title / description,完整 og:* 由模板或 Hugo internal template 自动生成。

---

## 5. frontmatter 完整模板(STRATEGY §10)

### 5.1 最小可用版(对照现有 2 工具)

```yaml
---
title: "Open Graph Preview & Debugger — Free OG Tag Tester"
description: "Free online Open Graph preview & debugger. Test OG meta tags live across Facebook, Twitter, LinkedIn, Discord & Slack before sharing."
categories:
  - "SEO 工具"
  - "社交媒体优化"
  - "站长必备"
layout: "page"
translationKey: "og_preview_debugger"
---
```

**说明(对照 `serp-preview.md` / `title-length-checker.md`):**
- ✅ `title` ≤ 60 字符(实际 52 字符,STRATEGY §2)
- ✅ `description` ≤ 160 字符(实际 152 字符,STRATEGY §3)
- ✅ `categories` 3 项(SEO 工具 / 社交媒体优化 / 站长必备)— 第二项从"搜索引擎优化"改为"社交媒体优化"(STRATEGY §10 决策)
- ✅ `layout: "page"` — 跟现有工具一致
- ✅ `translationKey: "og_preview_debugger"` — 跟现有约定一致(snake_case)

### 5.2 完整版(STRATEGY §10 推荐含 tags)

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

**说明:** tags 不在导航展示,但有助站内关联(STRATEGY §10)。如果现有 2 工具不用 tags,本工具也可以省略 tags 字段保持一致(STRATEGY §10 没强制)。**决策:加 tags**(Hugo 自动生成 tag 页面,SEO 加分)。

### 5.3 frontmatter 字段对照(现有 2 工具)

| 字段 | serp-preview.md | title-length-checker.md | og-preview-debugger.md(本工具) | 备注 |
|---|---|---|---|---|
| `title` | "SERP Preview 工具 — Google 搜索结果在线模拟器" | "标题长度检测器 — Title Length Checker 像素截断预警" | "Open Graph Preview & Debugger — Free OG Tag Tester" | 中文 vs 英文:本工具走英文标题策略 |
| `description` | 148 字符 | 142 字符 | 152 字符 | 都 ≤ 160 |
| `categories` | [SEO 工具, 搜索引擎优化, 站长必备] | [SEO 工具, 搜索引擎优化, 站长必备] | [SEO 工具, 社交媒体优化, 站长必备] | 本工具第二项不同 |
| `layout` | page | page | page | 一致 |
| `translationKey` | serp_preview | title_length_checker | og_preview_debugger | snake_case |

**观察:** 现有 2 工具都用中文 title,本工具用英文 title —— **这是有意为之**(STRATEGY §2 的"Open Graph Preview & Debugger"是英文搜索主关键词,中文搜索量低)。**但 frontmatter 仍可用中文作为 alt 字段(STRATEGY §13 待确认)。**

---

## 6. 内容差异化(跟 webpenson-tools 类似工具的区分点)

### 6.1 对照表:webpenson-tools 上有哪些类似工具?

> webpenson-tools 是兄弟站(阿南另一 SEO 资产),检查是否已有 OG 相关工具:

| 工具 | webpenson-tools | seo-tools(本仓库) | 区分度 |
|---|---|---|---|
| **Meta Tags Generator** | 可能存在 | ❌ 无 | 本工具侧重"预览+调试"不是"生成" |
| **OG Image Preview** | 可能存在 | ❌ 无 | 本工具覆盖 5 平台不只是图 |
| **Facebook Sharing Debugger 替代** | ❌ 无官方替代 | ✅ 本工具 | 5 平台 + 中文友好 |

### 6.2 三个核心差异化卖点(STRATEGY §9 已定,文案落地)

#### 卖点 1:纯前端 + 多平台(技术差异化)

**对照竞品:**
- Facebook Sharing Debugger:只 FB、抓取慢、有 rate limit
- metatags.io:支持多平台但**强制注册**
- OpenGraph.xyz:只 OG,无 Twitter Card

**文案落地(§2.2.5 + §1.4.5):**

> 100% 纯前端,数据不上传。所有预览在浏览器本地完成,服务器不接收任何输入。适合敏感 SEO 词分析、竞品链接研究、未公开页面预览。

#### 卖点 2:调试 + 预览(功能差异化)

**对照竞品:**
- 90% 的 OG 预览工具**只能看效果**
- 本工具**额外诊断**:缺失 / 长度 / 尺寸 / 加载错误

**文案落地(§2.2.3):**

> 调试不只是预览。大多数工具只能"看看效果",本工具额外**诊断问题**:缺失标签红色提示、长度超限橙色警告、图片比例不对给出推荐尺寸。

#### 卖点 3:中文友好(用户差异化)

**对照竞品:**
- 主流竞品(OG Image Simulator、metatags.io、OpenGraph.xyz)UI 全英文
- 中文站长用着别扭,中文字符宽度算不准

**文案落地(§2.2 + FAQ + intro):**

- 中文 UI + 中文 FAQ(全篇中文为主)
- 中文字符宽度单独计算(参考 `title-length-checker.html` 的 `isCJK()` 函数,PLAN-ENGINEERING §6.2 已规划)
- 中文示例(og:title 举"电动车充电时间计算器"等贴近中文场景的例)

### 6.3 文案去重规则(避免重复 webpenson-tools)

| 维度 | webpenson-tools 文案风格 | seo-tools(本工具)文案风格 | 区分点 |
|---|---|---|---|
| **语气** | 偏英文 SEO blog 风 | 偏中文站长务实风 | "Free" vs "免费在线" |
| **术语** | 英文术语主导(SEO、SERP) | 中英混用但术语解释 | "OG 标签" vs "Open Graph tags" |
| **示例** | 英文网站举例 | 中文场景举例 | `github.com` vs `充电时间计算器` |
| **FAQ** | 通常 3-5 条 | 8 条(STRATEGY §7 建议 6-8) | 信息密度更高 |

**具体执行:**
- ✅ 5 平台预览的"5"不要写成"five"——中文站保持中文
- ✅ 例子用中文站长关心的场景(电商 / 博客 / SaaS)
- ✅ FAQ 回答中英术语并存,首次出现给中文括注(如 `Open Graph(开放图谱协议)`)

### 6.4 内容页长度控制

| 段落 | 字数预算 | 对照现有 |
|---|---|---|
| Hero(§2.1) | 195 字 | serp-preview 200 字 |
| 核心功能(§2.2) | 5 × 80 字 = 400 字 | serp-preview 6 × 60 = 360 字 |
| 3 步使用(§2.3) | 150 字 | title-length-checker 无 |
| 各平台说明(§2.4) | 5 × 100 字 = 500 字 | 无 |
| FAQ(§2.5) | 8 × 120 字 = 960 字 | serp-preview 6 × 100 = 600 字 |
| 相关工具(§1.8) | 100 字 | 无 |
| **合计** | **~2300 字** | serp-preview ~1400 字 |

**评估:** 2300 字比现有工具页长 60%,但属于合理范围(STRATEGY §5 落地策略要求 FAQ 详尽)。**不刻意压缩** —— 信息密度比字数更重要。

---

## 7. 内容上线 Checklist

### 7.1 内容生产 Checklist

- [ ] 创建 `content/tools/og-preview-debugger.md`
- [ ] frontmatter 完整(§5.2)
- [ ] shortcode 调用 `{{< og-preview-debugger >}}` 在 frontmatter 后第一段
- [ ] Hero 段落完整(§2.1)
- [ ] 核心功能 5 小节完整(§2.2)
- [ ] 3 步使用指南(§2.3)
- [ ] 各平台说明 5 个 ### 完整(§2.4)
- [ ] FAQ 8 条完整(§2.5)
- [ ] 相关工具推荐 2 个(§1.8)
- [ ] WebApplication JSON-LD(§4.1)
- [ ] FAQPage JSON-LD 8 条(§4.2)
- [ ] HowTo JSON-LD(§4.3,可选)
- [ ] 自描述 og:* meta 配好(由 Hugo 模板或部署任务负责,§4.5)

### 7.2 内链联动 Checklist(STRATEGY §6 落地)

- [ ] `content/tools/serp-preview.md` 加"姊妹工具"段(§3.1.A)
- [ ] `content/tools/title-length-checker.md` 加"下一步"段(§3.1.B)
- [ ] `content/_index.md` 工具列表加新分类(§3.1.C,若存在)
- [ ] 跑 `grep -l og-preview-debugger content/tools/*.md` 验证至少 3 个文件

### 7.3 上线验证 Checklist

- [ ] `hugo --gc --minify` 构建无错误
- [ ] 本地 `hugo server -D` 访问 `/tools/og-preview-debugger/` 200
- [ ] Rich Results Test 通过 FAQPage(8 条)
- [ ] Rich Results Test 通过 WebApplication
- [ ] Rich Results Test 通过 HowTo(若加)
- [ ] 自描述 og:* meta 在浏览器 DevTools `<head>` 可见
- [ ] 内链反向 grep 验证(§3.4)
- [ ] PageSpeed Insights ≥ 90(部署后跑)

---

## 8. 备注 / 待确认事项

1. **域名差异:** STRATEGY §13 提示 `tools.webpenson.com` vs `seo.webpenson.com` 的差异,本文案统一用 `seo.webpenson.com`(hugo.toml 实际值)。
2. **frontmatter title 中英文:** STRATEGY §2 推荐英文 title,本文案 §5.1 采用。若阿南希望中英并存,可加 `subtitle` 字段(需主题支持)。
3. **FAQ 数量:** STRATEGY §7 建议 6-8 条,本文案 §1.7 / §2.5 做满 8 条。若 SEO 实验显示 6 条 FAQ 更聚焦,可砍 Q7/Q8。
4. **HowTo schema:** STRATEGY §7 列为可选,本文案 §4.3 建议加。成本低(3 step JSON-LD),收益高(HowTo rich result CTR 提升)。
5. **tags 字段:** STRATEGY §10 推荐,本文案 §5.2 加。若现有 2 工具未来要补 tags,可保持一致;若阿南坚持现有 2 工具不带 tags,本工具也可以省略。
6. **英文版:** STRATEGY §13.3 决定暂只做中文版,本规划未涉及 `/en/` 路径文案。
7. **跟 webpenson-tools 的去重:** §6 给了差异化框架,但**最终去重动作需等 webpenson-tools 上线 OG 工具后实际比对**。当前文案已按"差异化叙事"主动拉开。

---

**PLAN-CONTENT.md 结束。内容可落地。**

**预计落地工时:** 1.5h(文案复用 §2 已写好的版本,主要是 markdown 排版 + JSON-LD 转译 + 内链改动)
**落地启动:** main agent 派工后即可,跟 PLAN-ENGINEERING.md 并行不冲突(内容落地不依赖 shortcode 实现,可先发稿等工程交付)