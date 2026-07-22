# OG Preview & Debugger — 工程规划文档

> **工具名:** Open Graph Preview & Debugger
> **slug:** `og-preview-debugger`
> **策略对接:** `STRATEGY.md`(已写完,本规划实现其中 §11 checklist)
> **规划撰写:** 2026-07-22
> **状态:** 规划完成,待开发启动

---

## 0. 设计前提(读这一节再开工)

### 0.1 与现有工具的一致性

| 维度 | 现有约定 | 本工具继承 |
|---|---|---|
| 内容页位置 | `content/tools/<slug>.md` | ✅ 同 |
| 工具实现位置 | `layouts/shortcodes/<slug>.html` | ✅ 同 |
| shortcode 调用 | `{{< <slug> >}}`(无空格,本仓库就是这套) | ✅ 同 |
| frontmatter | `title` / `description` / `categories`(3 项) / `layout` / `translationKey` | ✅ 同 |
| 资源策略 | **无 `assets/` 也无 `static/`**——所有 HTML / CSS / JS **全部内联**在 shortcode 内 | ✅ 同 |
| CSS 命名空间 | `#serp-tool .sp-*` / `#tl-tool .tl-*`(用工具 ID + 2 字母前缀) | ✅ 继承:`#ogp-tool .ogp-*` |
| 暗色模式 | `@media (prefers-color-scheme: dark)` 写在 shortcode `<style>` 里 | ✅ 同 |
| JS 隔离 | IIFE `(function(){ ... })()` 包整个工具 | ✅ 同 |
| 字符计数单位 | `Array.from(s).length`(Unicode 字符,中文 1 字 = 1 字符) | ✅ 同 |
| FAQ 写法 | 内容页底部 `<script type="application/ld+json">` 嵌入 FAQPage | ✅ 同 |

### 0.2 仓库实情核对(2026-07-22)

```
seo-tools/
├── hugo.toml                  baseURL='https://seo.webpenson.com/'  ← STRATEGY §13 提示的域名
├── content/
│   └── tools/
│       ├── serp-preview.md
│       └── title-length-checker.md
├── layouts/
│   └── shortcodes/
│       ├── serp-preview.html
│       └── title-length-checker.html
└── feat/og-preview-debugger/
    └── STRATEGY.md
```

**确认:**
- 无 `assets/` 无 `static/` —— 必须沿用"全内联"模式
- 无 `i18n/` —— 只做中文版(跟现有 2 工具一致,STRATEGY §13.3 已确认)
- `hugo.toml` 用 `PaperMod` 主题 —— shortcode 直接 inline 即可,主题会自动套站点外壳

---

## 1. 功能规格(Tool Spec)

### 1.1 工具定位

**核心承诺(STRATEGY §9 差异化):** "纯前端 + 多平台 + 调试"——5 平台同步预览 + og 标签合法性诊断。

**功能一句话:** 输入 og:title / og:description / og:image(或粘贴 URL 让工具抓取),实时看到 Facebook / Twitter / LinkedIn / Discord / Slack 五个平台的链接卡片预览,并给出缺失标签、长度警告、图片尺寸校验。

### 1.2 输入模式(三种,二选一默认)

工具首屏给三个 Tab 切换输入模式:

| 模式 | 默认值 | 说明 |
|---|---|---|
| **手动输入**(Manual) | ✅ 默认 Tab | 用户自己填 4 个字段:og:title / og:description / og:image URL / og:url |
| **抓取 URL**(Fetch) | 备选 Tab | 用户粘贴目标页面 URL → 工具用 CORS 代理抓 HTML → 自动解析 og:* 标签回填 |
| **粘贴 HTML**(Paste HTML) | 备选 Tab | 用户粘贴 `<meta property="og:...">` 片段 → 工具解析回填 |

**为什么 3 模式:** 手动模式是核心,100% 可靠。抓取模式是加分项但受 CORS 限制(详见 §4.1)。粘贴 HTML 给开发者用——粘贴 W3C 验证器导出的 meta 标签直接看效果。

### 1.3 输入字段(手动模式)

| 字段 | frontmatter 等价 | 是否必填 | 默认值 |
|---|---|---|---|
| `og:title` | `og:title` | 必填(否则无内容预览) | `Open Graph Preview & Debugger — Free OG Tag Tester` |
| `og:description` | `og:description` | 选填 | `Free online Open Graph preview & debugger. Test OG meta tags live across Facebook, Twitter, LinkedIn, Discord & Slack before sharing.` |
| `og:image URL` | `og:image` | 选填(缺则用占位图) | `https://seo.webpenson.com/og-images/og-preview-debugger.png` |
| `og:url` | `og:url` | 选填 | `https://seo.webpenson.com/tools/og-preview-debugger/` |

**附加可选字段(放在折叠区"高级设置"):**

| 字段 | 默认值 | 说明 |
|---|---|---|
| `twitter:card` | `summary_large_image` | 4 选 1:summary / summary_large_image / app / player |
| `twitter:site` | 空 | `@username`,只显示文案 |
| `og:type` | `website` | website / article / product / video.* |
| `og:site_name` | `SEO 工具箱` | 来源域名/品牌 |
| `og:image:alt` | 空 | 替代文字 |

### 1.4 预览平台(5 个 + 调试面板)

| 平台 | 用什么 meta | 卡片类型 | 布局 |
|---|---|---|---|
| **Facebook** | `og:title` / `og:description` / `og:image` / `og:url` / `og:site_name` | Large Image Card | 图在上,标题+域名+描述在下 |
| **Twitter / X** | `twitter:card` + `twitter:title` + `twitter:description` + `twitter:image`(fallback 到 og:*) | Summary / Summary Large Image | 同 FB,小角标区分 |
| **LinkedIn** | `og:title` / `og:description` / `og:image` / `og:url` | Single Image Card | 图在上,标题+域名+描述 |
| **Discord** | `og:title` / `og:description` / `og:image` / `og:site_name`(实际用 og) | Embed | 左侧细色条 + 右侧文本 |
| **Slack** | `og:title` / `og:description` / `og:image` / `og:site_name` | Unfurl | 类似 Discord 但边框更圆 |
| **🐛 调试面板** | —— | 列出所有检测到的 og:* / twitter:* / meta,缺失项红色提示 | 列表 |

**布局:** 5 平台用 **Tab 切换** 避免首屏过长。每 Tab 显示一个还原度高的卡片预览,卡片用真实平台的视觉细节(颜色 / 字体 / 圆角 / 图标)。

### 1.5 调试功能(STRATEGY §9 差异化 #2)

调试面板里给出 4 类提示:

1. **缺失标签警告**(红) — `Missing og:image — Facebook won't show preview` 类
2. **长度警告**(橙) — `og:title 95 chars — may be truncated on Facebook mobile (>40)`
3. **尺寸校验**(绿/橙/红) — `og:image 1200×630 ✓` / `og:image 800×418 ⚠ not 1.91:1,推荐 1200×630` / `og:image 600×400 ✗ too small`
4. **图片加载错误**(红) — `og:image failed to load — check URL or CORS`

### 1.6 实时性

- 用户改输入框 → 5 个预览 + 调试面板 **同步更新**(input 事件触发)
- og:image URL 变化 → 用 `new Image()` 异步预加载拿尺寸(失败也不阻塞其他字段)
- 切平台 Tab → 只切换显示的卡片 DOM,无重新计算

### 1.7 技术实现方案

**结论:100% 纯前端,无后端。**

```
┌────────────────────────────────────────────────┐
│ 用户输入(Manual / Fetch / Paste HTML)         │
└───────────────┬────────────────────────────────┘
                ↓
        parseInputs()  ← 内部状态对象
                ↓
   ┌────────────┼────────────────┐
   ↓            ↓                ↓
renderFB()  renderTwitter()  renderLinkedIn()  renderDiscord()  renderSlack()
   ↓            ↓                ↓
updateDebugger()  ←  检查缺失/长度/图片尺寸
```

**关键技术点:**

| 需求 | 方案 | 备注 |
|---|---|---|
| HTML 解析 | `DOMParser` | `new DOMParser().parseFromString(html, 'text/html')` |
| URL 抓取 | `fetch()` + CORS 代理 | 默认用 `https://api.allorigins.win/get?url=` (免费、CORS-friendly),失败提示切手动 |
| 图片尺寸 | `new Image()` + `onload` | 不需要 CORS(只要能显示就能拿 naturalWidth) |
| HTML 转义 | 手写 `escapeHtml()`(照抄 serp-preview.html) | 防 XSS |
| 状态管理 | 简单全局对象 `state = { title, desc, image, url, ... }` | 不引入框架 |

---

## 2. 文件清单

### 2.1 需要新建的文件(2 个)

| 路径 | 用途 | 大小预估 |
|---|---|---|
| `content/tools/og-preview-debugger.md` | 工具内容页(frontmatter + shortcode 调用 + H2 介绍 + FAQ + JSON-LD) | ~6-8 KB |
| `layouts/shortcodes/og-preview-debugger.html` | 工具实现(HTML + 内联 CSS + 内联 JS) | ~10-15 KB |

### 2.2 需要修改的文件(2-3 个,内链联动)

| 路径 | 改动 | 来源 |
|---|---|---|
| `content/tools/serp-preview.md` | FAQ / "姊妹工具"段落加 1 行内链到 OG 工具 | STRATEGY §6.A |
| `content/tools/title-length-checker.md` | FAQ / "下一步"段落加 1 行内链到 OG 工具 | STRATEGY §6.B |
| `content/_index.md`(若存在) | 工具列表加新分类 `### 社交媒体优化` + OG 工具条目 | STRATEGY §6.C |

> `_index.md` 是否存在需要先确认(下面 §2.4 验证步骤里有列)。

### 2.3 不需要新建的文件

| 路径 | 不建的原因 |
|---|---|
| `assets/css/og-preview.css` | 现有约定是全部 inline 进 shortcode,PaperMod 主题可直接覆盖 |
| `assets/js/og-preview.js` | 同上 |
| `static/og-images/og-preview-debugger.png` | og:image 由 image_generate skill 生成,**写到 host1 `.182` 的 CF Pages 资源桶**(详见 STRATEGY §13)——但属于部署任务,不在工程规划范围 |
| `layouts/shortcodes/_partials/og-preview-*.html` | Hugo partial 拆分会破坏短码自包含的好处 |

### 2.4 上线前需确认文件

启动开发前跑一下,确认 `_index.md` 实际位置:

```bash
ls -la /home/penson/code/seo-tools/content/_index.md
ls -la /home/penson/code/seo-tools/content/zh/_index.md  # Hugo 多语言结构可能在这里
```

如果都不存在,跳过 _index 改动,只做内容页 + 短码(STRATEGY §6.C 是弱内链,可降级)。

---

## 3. 实现步骤(按优先级排序)

### Step 1:shortcode HTML 骨架 + CSS(1.5h)

**目标:** 写出空壳结构 + 完整样式,JS 留空。

**关键产出:**
- `<div id="ogp-tool">` 包裹一切
- CSS 变量定义颜色(主题色 + 5 平台品牌色)
- 三个输入模式 Tab 容器(默认 Manual 选中)
- 4 个输入字段 + 1 个"高级设置"折叠区
- 5 平台预览 Tab 容器(只显示 Tab 头部,卡片内容稍后填)
- 1 个调试面板区域

**CSS 命名空间:** 所有 class 前缀 `ogp-`(OG Preview),DOM ID 前缀也用 `ogp-`(避免跟 PaperMod 主题冲突)。

**关键 CSS:**
- 工具容器 `#ogp-tool { max-width: 1080px; margin: 24px auto; ... }`(比 serp-preview 的 920px 宽,因为要承载多 Tab)
- 平台品牌色变量:
  ```css
  --ogp-fb: #1877F2;
  --ogp-tw: #1DA1F2;
  --ogp-li: #0A66C2;
  --ogp-dc: #5865F2;
  --ogp-sl: #4A154B;
  ```
- Tab 切换的 active 态样式(参考 Bootstrap/Tailwind tab pattern)
- 暗色模式覆盖(`@media (prefers-color-scheme: dark)`)

**验收:** 浏览器打开看到空骨架,3 输入 Tab + 5 预览 Tab + 调试面板区,样式正常。

---

### Step 2:JS 状态管理 + 实时绑定(1h)

**目标:** 实现 `state` 对象 + 4 个 input 的 input 事件绑定 + render 调度器。

**关键代码结构:**
```js
(function(){
  var state = {
    title: '',
    description: '',
    image: '',
    url: '',
    twitterCard: 'summary_large_image',
    twitterSite: '',
    ogType: 'website',
    siteName: 'SEO 工具箱',
    imageAlt: ''
  };
  
  function escapeHtml(s) { /* 照抄 serp-preview */ }
  function readInputs() { /* 把 4 个 input 值写回 state */ }
  function render() {
    renderFacebook();
    renderTwitter();
    renderLinkedIn();
    renderDiscord();
    renderSlack();
    renderDebugger();
  }
  // bind
  ['ogp-title','ogp-desc','ogp-image','ogp-url'].forEach(function(id){
    document.getElementById(id).addEventListener('input', function(){ readInputs(); render(); });
  });
  render();
})();
```

**验收:** 改输入框,console.log(state)能看到同步更新。

---

### Step 3:5 平台预览渲染(3h,大头)

**目标:** 实现 `renderFacebook()` ~ `renderSlack()` 五个函数,每个还原平台真实视觉。

#### 3.1 Facebook 卡片(参考 facebook.com 实际样式)

```html
<div class="ogp-card ogp-card-fb">
  <div class="ogp-card-image">
    <img src="..." alt="...">  <!-- 缺失则占位 -->
  </div>
  <div class="ogp-card-body">
    <div class="ogp-card-domain">SEO 工具箱</div>
    <div class="ogp-card-title">Open Graph Preview & Debugger...</div>
    <div class="ogp-card-desc">Free online Open Graph preview...</div>
  </div>
</div>
```

**关键 CSS 细节:**
- 卡片宽度 500px(FB 桌面 feed 卡片宽度)
- 图片 1.91:1 比例(`padding-top: 52.36%` 撑高度)
- 域名 12px 灰色 `#606770`、标题 16px 黑色 #1c1e21、描述 14px 灰色 #606770
- 无圆角(FB 实际就是直角)

#### 3.2 Twitter / X 卡片

两种 card type:`summary`(小图,图在左)/ `summary_large_image`(大图,图在上)。**默认 summary_large_image**(匹配默认 og:image)。

- 布局同 FB,角标写 "X"(原 Twitter logo 不可商用,只用文字)
- 字体 system-ui

#### 3.3 LinkedIn 卡片

- 布局同 FB,**唯一区别:** 域名旁显示 LinkedIn 小图标(用 inline SVG 或省略,避免字体图标库)
- 颜色用 LinkedIn 蓝 `#0A66C2`

#### 3.4 Discord Embed

- **特色布局:** 左侧 4px 竖向色条 + 右侧卡片
- 色条颜色:`#5865F2`(Discord 紫),但 Discord embed 实际是用 og:site_name 算的颜色哈希——为了简化,固定用 Discord 品牌色
- 卡片右边:`og:site_name`(小字)+ `og:title`(粗体)+ `og:description`(灰色)+ og:image(右下角小缩略图,可选)

```html
<div class="ogp-card ogp-card-dc">
  <div class="ogp-card-dc-bar"></div>  <!-- 4px 紫色竖条 -->
  <div class="ogp-card-dc-body">
    <div class="ogp-card-dc-site">SEO 工具箱</div>
    <div class="ogp-card-dc-title">...</div>
    <div class="ogp-card-dc-desc">...</div>
    <div class="ogp-card-dc-thumb"><img src="..."></div>
  </div>
</div>
```

#### 3.5 Slack Unfurl

- 类似 Discord 但圆角更大 + 边框更明显
- 颜色 `#4A154B`(Slack 紫红)
- 布局:左大色条 + 右标题/描述/图片

#### 3.6 5 平台视觉对照表

| 维度 | FB | Twitter | LinkedIn | Discord | Slack |
|---|---|---|---|---|---|
| 卡片宽 | 500px | 500px | 500px | 432px | 440px |
| 图片位 | 上大图 | 上大图(summary_large) | 上大图 | 右下小图 | 左大图 |
| 圆角 | 0 | 16px | 0 | 4px | 8px |
| 主色 | #1877F2 | #1DA1F2 | #0A66C2 | #5865F2 | #4A154B |
| 字体 | SF Pro / Helvetica | system-ui | system-ui | Whitney(≈system-ui) | Lato(≈system-ui) |

> 注:各平台真实显示**完全依赖其爬虫**,本工具的预览是"合理近似"而非像素级还原——STRATEGY §9 已承诺"差异化是覆盖广",不是"像素级"。

**验收:** 改输入框,5 Tab 都能看到卡片实时更新,视觉接近各平台真实样式。

---

### Step 4:og:image 尺寸验证(1h)

**目标:** 用户输入 image URL → 异步加载 → 显示尺寸 → 给红/橙/绿评级。

**核心代码:**
```js
function validateImage(url, cb) {
  var img = new Image();
  img.onload = function() {
    cb({ width: img.naturalWidth, height: img.naturalHeight, ok: true });
  };
  img.onerror = function() {
    cb({ width: 0, height: 0, ok: false, error: 'Failed to load image' });
  };
  img.src = url;
}
```

**判定规则:**
| 尺寸 | 评级 | 提示 |
|---|---|---|
| 1200×630 ± 5px | ✅ 绿 | `og:image 1200×630 ✓ 完美推荐尺寸` |
| 比例 ≈ 1.91:1(误差 ±0.05) | ⚠ 橙 | `og:image 800×418 ⚠ 比例正确但尺寸偏小,推荐 1200×630` |
| 比例 ≠ 1.91:1 | ⚠ 橙 | `og:image 600×600 ⚠ 推荐 1.91:1 比例(1200×630),方形图会被裁剪` |
| 最小边 < 200px | ❌ 红 | `og:image 太小(200×100),FB 不会显示预览` |
| 加载失败 | ❌ 红 | `og:image 加载失败 — 检查 URL / CORS` |

**注意:** `new Image()` 不需要 CORS 即可读尺寸(只要图能渲染)。但如果图本身 CORS 限制,**仍然能显示在 `<img>` 上**——FB 实际抓取是 server 端,没 CORS 问题。

**debounce:** input 事件触发时,debounce 300ms 再调 validateImage,避免用户连续输入时多次发起 Image 加载。

**验收:** 改 image URL → 调试面板的图片校验栏实时更新。

---

### Step 5:Fetch URL 模式(2h,可选 / P1)

**目标:** 用户粘贴目标页面 URL → 工具抓 HTML → 自动解析 og:* / twitter:* 标签 → 回填输入框。

**核心代码:**
```js
function fetchUrl(url, cb) {
  var proxy = 'https://api.allorigins.win/get?url=' + encodeURIComponent(url);
  fetch(proxy)
    .then(function(r){ return r.json(); })
    .then(function(data){
      // allorigins 返回 { contents: "...html..." }
      var html = data.contents;
      var doc = new DOMParser().parseFromString(html, 'text/html');
      var tags = {};
      doc.querySelectorAll('meta').forEach(function(m){
        var k = m.getAttribute('property') || m.getAttribute('name');
        if (k && k.indexOf('og:') === 0 || k && k.indexOf('twitter:') === 0) {
          tags[k] = m.getAttribute('content');
        }
      });
      cb(null, tags);
    })
    .catch(function(err){ cb(err); });
}
```

**CORS 代理选型:**

| 代理 | 优点 | 风险 |
|---|---|---|
| **api.allorigins.win** ✅ 首推 | 免注册、JSON 包装、限速 60 req/min | 公共服务可能挂、有 25MB 单文件上限 |
| corsproxy.io ❌ 已废 | 付费/需注册,免费档 403 | 已无法使用 |
| Cloudflare Workers 自建 | 完全可控 | 需要部署(超出本任务范围) |

**回退策略:**
- 抓取失败 → 显示"抓取失败 — 可能是目标站禁 CORS 或代理不可达,请改用手动模式"
- 解析后自动切到 Manual Tab,把 og:* 字段回填

**用户教育:**
- Fetch 模式 Tab 顶部加灰色提示:"通过公共 CORS 代理抓取,可能慢或失败。敏感页面请用手动模式。"

**验收:** 输入 `https://github.com` → 抓到 og:image 等字段,5 平台预览自动更新。

---

### Step 6:Paste HTML 模式(1h,可选 / P1)

**目标:** 用户粘贴 `<head>` 片段 → 解析 meta 标签 → 回填。

**实现:**
```js
function parseHtml(html) {
  var doc = new DOMParser().parseFromString(html, 'text/html');
  var tags = {};
  doc.querySelectorAll('meta').forEach(function(m){
    var k = m.getAttribute('property') || m.getAttribute('name');
    if (k) tags[k] = m.getAttribute('content');
  });
  return tags;
}
```

**UI:** 一个 `<textarea>` 占满 Paste HTML Tab,用户粘贴后点"解析"按钮(或失焦自动解析),回填到 Manual Tab 字段。

**验收:** 粘贴任意带 og:* 标签的 HTML,字段被填充。

---

### Step 7:调试面板(1.5h)

**目标:** 一个折叠面板(默认展开),列出所有检测到的 meta 标签 + 校验结果。

**4 个子区块:**

1. **Detected Tags**(检测到的标签)
   ```html
   <table>
     <tr><td>og:title</td><td>Open Graph Preview...</td><td>40 字符</td><td>✅</td></tr>
     <tr><td>og:description</td><td>Free online...</td><td>152 字符</td><td>✅</td></tr>
     <tr><td>og:image</td><td>https://...</td><td>1200×630</td><td>✅</td></tr>
     <tr><td>twitter:card</td><td>summary_large_image</td><td>—</td><td>✅</td></tr>
   </table>
   ```

2. **Missing Tags**(缺失标签)
   - 红色列出:`Missing og:image:alt — improves accessibility`
   - 跟平台要求对照:FB / Twitter / LinkedIn / Slack / Discord 各自必填项

3. **Warnings**(长度/格式警告)
   - `og:title 95 chars > 95 (Twitter truncate at ~70)`
   - `og:description 280 chars > 200 (will be truncated)`

4. **Image Check**(图片校验结果)
   - 复用 Step 4 的 validateImage 结果

**验收:** 改任意字段 → 4 子区块同步刷新,缺失项变红,警告项变橙,正常项绿对勾。

---

### Step 8:响应式适配(0.5h)

**目标:** 移动端(≤768px)能正常使用。

**关键改动:**
- Tab 头部横向滚动(避免 8 个 Tab 挤爆)
- 卡片宽度自适应 `max-width: 100%`
- 输入框 stack 竖排(默认就是,但要测一下间距)
- 调试面板表格横向滚动

**验收:** Chrome DevTools 切到 iPhone SE,所有功能可用。

---

### Step 9:内容页 markdown + JSON-LD(1h)

**目标:** 写 `content/tools/og-preview-debugger.md`。

**结构(照抄 serp-preview.md):**

```markdown
---
title: "Open Graph Preview & Debugger — Free OG Tag Tester"
description: "..."
categories:
  - "SEO 工具"
  - "社交媒体优化"
  - "站长必备"
layout: "page"
translationKey: "og_preview_debugger"
---

{{< og-preview-debugger >}}

### 什么是 Open Graph 标签?

... (约 200 字介绍)

### 核心功能

- 5 平台同步预览(FB / Twitter / LinkedIn / Discord / Slack)
- og:image 1200×630 自动校验
- 缺失标签 + 长度警告
- 3 种输入模式(手动 / URL 抓取 / HTML 粘贴)
- 100% 纯前端,数据不上传

### 常见问题 (FAQ)

#### 什么是 Open Graph 协议?
... (回答)

#### og:image 推荐多大尺寸?
... (回答,引 1200×630 + 8MB 上限)

#### og:title 和 SEO title 必须一样吗?
... (回答,通常可以缩短或扩展)

#### Twitter Card 跟 Open Graph 有什么区别?
... (回答,twitter:card 是单独体系,但 fallback 到 og:*)

#### Discord / Slack 链接预览怎么工作?
... (回答,同 og 标签)

#### Facebook 链接不显示预览图怎么办?
... (回答,常见 4 个原因)

#### og:type 选什么?
... (回答,website 是默认,article / product 等等)

#### 调试 OG 标签的最佳实践?
... (回答,先看 og:image,再 og:title/description,最后 og:url)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    ... 8 条 FAQ
  ]
}
</script>
```

**FAQPage JSON-LD:** 8 条(STRATEGY §7 建议 6-8 条,做满 8)。

**额外(可选):** 加 WebApplication JSON-LD(STRATEGY §7 主 schema)。

**验收:** Hugo 构建后,Rich Results Test 通过 FAQ rich result。

---

### Step 10:内链联动 + 构建验证(0.5h)

**目标:** 把 STRATEGY §6 的内链计划落地。

**改动:**
1. `content/tools/serp-preview.md` — 在 FAQ 区"姊妹工具"段落加 1 句
2. `content/tools/title-length-checker.md` — 在 FAQ 区"下一步"段落加 1 句
3. `content/_index.md`(若存在) — 工具列表加新分类

**构建验证:**
```bash
cd /home/penson/code/seo-tools
hugo --gc --minify
```

预期:`Built site for ...` 无错误。

**本地预览:**
```bash
hugo server -D
```

访问 `http://localhost:1313/tools/og-preview-debugger/`,检查:
- 短码渲染正常
- 5 平台 Tab 切换正常
- 调试面板折叠正常
- 暗色模式正常
- 移动端宽度正常

---

### 步骤时间汇总

| Step | 内容 | 预估 |
|---|---|---|
| 1 | HTML 骨架 + CSS | 1.5h |
| 2 | JS 状态管理 + 绑定 | 1h |
| 3 | 5 平台预览渲染 | 3h |
| 4 | og:image 尺寸验证 | 1h |
| 5 | Fetch URL 模式 | 2h |
| 6 | Paste HTML 模式 | 1h |
| 7 | 调试面板 | 1.5h |
| 8 | 响应式适配 | 0.5h |
| 9 | 内容页 markdown + JSON-LD | 1h |
| 10 | 内链联动 + 构建验证 | 0.5h |
| **合计** | | **13h**(约 2 个工作日) |

**MVP(必做):** Step 1 + 2 + 3 + 4 + 7 + 8 + 9 + 10 ≈ 9.5h(纯手动输入 + 5 平台预览 + 调试面板 + 内容页)
**P1(加分):** Step 5 + 6 ≈ 3h(Fetch URL + Paste HTML)

---

## 4. 技术风险评估

### 4.1 CORS 限制(🔴 高风险)

**问题:** 浏览器 fetch 一个跨域 URL 会触发 CORS 拦截,目标站没设 `Access-Control-Allow-Origin: *` 时请求直接失败。

**影响范围:** Step 5 (Fetch URL 模式)

**缓解方案:**

1. **公共 CORS 代理**(已选):`api.allorigins.win`
   - 优点:免注册、有 JSON 包装、有缓存
   - 缺点:公共服务可能挂、有限速、有 25MB 上限
   - 备选:`corsproxy.io`(裸透传)

2. **明确告知用户**(已规划):Fetch Tab 顶部加灰色提示"通过公共 CORS 代理抓取"

3. **失败回退**(已规划):抓取失败 → 提示用户切手动模式

4. **长期方案(超出本任务):** 在 CF Pages 旁边加一个 Cloudflare Worker 做自有 CORS 代理,完全可控

**结论:** CORS 风险已通过"代理 + 回退 + 用户教育"三重缓解,MVP 不受阻塞。

### 4.2 og:image 跨域加载(🟡 中风险)

**问题:** og:image URL 可能是第三方域(如 CDN),浏览器加载 `<img>` 时**不需要** CORS,但部分 CDN 设了 referrer 限制或 hotlink 保护,导致图片 403。

**影响范围:** Step 4 尺寸校验 + 5 平台卡片预览

**缓解方案:**

1. **`<img>` 不需要 CORS**:naturalWidth 仍能拿到
2. **失败处理**:onerror 时显示占位图(灰色背景 + "Image failed to load" 文字),不让整个工具崩
3. **用户教育**:调试面板显示"Image failed to load — check URL or CORS"

**结论:** 中等风险,有兜底。

### 4.3 浏览器兼容(🟢 低风险)

**用的 API 都是 ES2017+ 标准,主流浏览器全支持:**

| API | Chrome | Firefox | Safari | Edge |
|---|---|---|---|---|
| DOMParser | ✅ 1+ | ✅ 1+ | ✅ 1+ | ✅ 12+ |
| fetch | ✅ 42+ | ✅ 39+ | ✅ 10.1+ | ✅ 14+ |
| Array.from | ✅ 45+ | ✅ 32+ | ✅ 9+ | ✅ 12+ |
| template literals | ✅ 41+ | ✅ 34+ | ✅ 9+ | ✅ 12+ |
| async/await(可选) | ✅ 55+ | ✅ 52+ | ✅ 10.1+ | ✅ 14+ |

**最低支持:** Chrome 60+(2017)/ Firefox 55+(2017)/ Safari 11+(2017)/ Edge 79+(2020)。

**结论:** 低风险,无需 polyfill。

### 4.4 JS 体积膨胀(🟡 中风险)

**预估 shortcode HTML 总大小:** ~12-15 KB(inline HTML + CSS + JS)。

**对比:**
- `serp-preview.html`: 6.3 KB
- `title-length-checker.html`: 6.5 KB
- **本工具**:12-15 KB(2-2.5x)

**优化方案:**
1. **可接受范围内**:PageSpeed Insights 对 15 KB inline 完全无感知
2. **如需瘦身**:
   - 简化 5 平台卡片的 CSS(共用 base class,只覆盖差异部分)
   - 调试面板的 Warnings 列表拆成函数,按需生成
3. **不引入框架**(Vue/React)——5 KB Vue 比整个工具还大,不值

**结论:** 中等风险,15 KB 在"纯前端工具站"语境下完全可接受。

### 4.5 Hugo 主题冲突(🟢 低风险)

**问题:** shortcode 内的 class 名如果跟 PaperMod 主题冲突,可能导致样式被覆盖。

**缓解方案:**
- 所有 ID 加 `ogp-` 前缀(短码 ID `#ogp-tool` 唯一)
- 所有 class 加 `ogp-` 前缀(全站 class 名都是 `ogp-*`,不可能撞 PaperMod)
- IIFE 包 JS,变量不污染全局

**结论:** 低风险,已通过命名空间规避。

### 4.6 各平台 meta 抓取规则差异(🟡 中风险)

**真实情况:** 各社交平台爬虫读取 og:* 的优先级不一样,但**所有平台都先看 og:* tag**(没有 og: 就 fallback 到 twitter:*,再 fallback 到页面 title)。

**对照表(给开发参考,文档化在代码注释里):**

| 平台 | 优先读 | Fallback | 必填项 |
|---|---|---|---|
| Facebook | og:* | twitter:*, title | og:title, og:image, og:url |
| Twitter | twitter:* | og:* | twitter:card, twitter:title |
| LinkedIn | og:* | (无 twitter fallback) | og:title, og:image, og:url |
| Discord | og:* | twitter:* | og:title(其他可选) |
| Slack | og:* | twitter:*, html | og:title(其他可选) |

**实现策略:** 5 个 render 函数都用 `state.title` / `state.description` / `state.image`,优先级由 state 的 setter 决定(用户填 og:title 就用 og:title,没填才看 twitter:title)。

**结论:** 中等风险,实现时记得 fallback 逻辑要写在 render 里,不能漏。

### 4.7 FAQPage JSON-LD 格式错误(🟢 低风险)

**问题:** Hugo 模板渲染 JSON-LD 时,如果 markdown 里有特殊字符(双引号、换行)可能破坏 JSON 结构。

**缓解方案:**
- JSON-LD 写在 markdown 末尾,所有双引号已经过转义(照搬 serp-preview.md 的写法)
- 上线前用 [Google Rich Results Test](https://search.google.com/test/rich-results) 验证

**结论:** 低风险,有成熟模板照搬。

---

## 5. 开发自测 Checklist

> 对照 STRATEGY §11 的 12 项 + 工程规划新增 8 项 = **共 20 项**,逐项过。

### 5.1 STRATEGY §11 原 12 项(逐项验证)

| # | 验收项 | 验证方法 | 对应 Step |
|---|---|---|---|
| 1 | 文件创建:`content/tools/og-preview-debugger.md` | `ls -la content/tools/` | Step 9 |
| 2 | shortcode 创建:`layouts/shortcodes/og-preview-debugger.html` | `ls -la layouts/shortcodes/` | Step 1-7 |
| 3 | 5 平台预览 UI(FB / Twitter / LinkedIn / Discord / Slack) | 浏览器切换 5 Tab,都能看到卡片 | Step 3 |
| 4 | og:image 1200×630 自动生成脚本 | 由 image_generate skill 单独执行(部署任务,非工程) | (部署) |
| 5 | FAQPage JSON-LD 嵌入(6-8 条) | Rich Results Test 验证 | Step 9 |
| 6 | WebApplication JSON-LD 嵌入 | Rich Results Test 验证 | Step 9 |
| 7 | 自描述 og:title / og:description / og:image 设置 | `curl https://seo.webpenson.com/tools/og-preview-debugger/ \| grep og:` | (部署) |
| 8 | 内链更新:`_index.md` 工具列表 + `serp-preview.md` + `title-length-checker.md` | `grep og-preview-debugger content/tools/*.md content/_index.md` | Step 10 |
| 9 | `hugo --gc --minify` 构建无错误 | 终端命令 + 退出码 0 | Step 10 |
| 10 | `/tools/og-preview-debugger/` 访问 200,FAQ 区块折叠正常 | `curl -I` + 浏览器打开 | Step 10 |
| 11 | PageSpeed Insights 分数 ≥ 90 | 部署后跑 Lighthouse | (部署后) |
| 12 | Schema 验证:Rich Results Test 通过 | 上传 URL 测试 | Step 9 后 |

### 5.2 工程规划新增 8 项(开发自测)

| # | 验收项 | 验证方法 |
|---|---|---|
| 13 | 手动输入模式:改 4 字段 → 5 平台卡片同步刷新 | 浏览器手动测试 |
| 14 | Fetch URL 模式:粘贴 `https://github.com` → 抓取成功 → 字段回填 | 浏览器手动测试 |
| 15 | Paste HTML 模式:粘贴一段 HTML → 解析成功 → 字段回填 | 浏览器手动测试 |
| 16 | og:image 尺寸校验:1200×630 → 绿 / 600×600 → 橙(比例错) / 200×100 → 红(太小) | 准备 3 张测试图,改 URL 验证 |
| 17 | 调试面板 4 子区块全部展开,内容实时更新 | DevTools 看 DOM 变化 |
| 18 | 暗色模式:切系统深色 → 工具配色跟着变 | Mac 系统设置 / Chrome DevTools Rendering |
| 19 | 移动端:iPhone SE 宽度 → Tab 头部横向滚动 + 卡片自适应 | Chrome DevTools Responsive |
| 20 | XSS 防护:输入 `<script>alert(1)</script>` 作为 og:title → 不弹窗 + 显示原文 | 浏览器手动测试 |

### 5.3 上线前最终验证(部署后由 main agent 跑)

```bash
# 1. 构建
cd /home/penson/code/seo-tools && hugo --gc --minify

# 2. 部署(具体步骤由 deploy skill 负责)
# 3. 访问验证
curl -I https://seo.webpenson.com/tools/og-preview-debugger/
# 期望:HTTP/2 200

# 4. Schema 验证
# https://search.google.com/test/rich-results?url=https://seo.webpenson.com/tools/og-preview-debugger/

# 5. PageSpeed
# https://pagespeed.web.dev/?url=https://seo.webpenson.com/tools/og-preview-debugger/

# 6. 内链反向验证
curl -s https://seo.webpenson.com/tools/serp-preview/ | grep og-preview-debugger
curl -s https://seo.webpenson.com/tools/title-length-checker/ | grep og-preview-debugger
```

---

## 6. 关键代码参考片段

### 6.1 shortcode 开头结构(照搬现有约定)

```html
<div class="tool-container" id="ogp-tool">
  <style>/* 内联 CSS */</style>
  <div class="ogp-tabs"><!-- 输入模式 Tab --></div>
  <div class="ogp-input"><!-- 输入字段 --></div>
  <div class="ogp-section-title">5 平台预览</div>
  <div class="ogp-platform-tabs"><!-- 平台 Tab --></div>
  <div class="ogp-previews"><!-- 5 个卡片 --></div>
  <div class="ogp-section-title">🐛 调试面板</div>
  <div id="ogp-debugger"><!-- 4 子区块 --></div>
  <script>(function(){ /* JS IIFE */ })();</script>
</div>
```

### 6.2 字符计数(直接抄 title-length-checker.html 的 calc 函数)

```js
function isCJK(c) {
  var code = c.codePointAt(0);
  return (code >= 0x4E00 && code <= 0x9FFF) || (code >= 0x3040 && code <= 0x30FF) || (code >= 0xAC00 && code <= 0xD7AF);
}
function getChars(s) { return Array.from(s).length; }
function getPixel(s) { /* 抄 title-length-checker.html 的 calc */ }
```

### 6.3 escapeHtml(直接抄 serp-preview.html)

```js
function escapeHtml(s) { return s.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;'); }
```

### 6.4 IIFE 包裹(直接抄现有)

```js
(function(){
  // 所有 state + 函数 + 绑定都包这里
})();
```

---

## 7. 部署清单(开发完成后,移交 main agent)

> 这一节不是开发任务,是给 main agent 的移交清单。

1. **构建**:`cd /home/penson/code/seo-tools && hugo --gc --minify`(预期零错误)
2. **CF Pages 部署**:通过现有 deploy 流程(具体由 deploy skill 处理)
3. **og:image 生成**:用 image_generate skill 出 `og-images/og-preview-debugger.png`(1200×630),传到 CF Pages 资源桶
4. **本工具自己的 og:* 标签**:在 `<head>` 模板里给 `/tools/og-preview-debugger/` 路径加 og:* meta(STRATEGY §8 已给文案)
5. **GSC 提交收录**:Search Console 提交 URL + sitemap
6. **监控**:STRATEGY §12 的 6 项指标,30 天观察

---

## 8. 待确认事项(开工前)

| # | 待确认 | 决策者 | 默认值(若不确认) |
|---|---|---|---|
| 1 | 域名确认(`tools.webpenson.com` vs `seo.webpenson.com`) | 阿南 | 用 `seo.webpenson.com`(hugo.toml 实际值) |
| 2 | 是否做英文版 `/en/` | 阿南 | 否(只做中文,STRATEGY §13.3) |
| 3 | og:image 是否立即生成 | 阿南 | 是(列入部署任务) |
| 4 | CF Pages 部署频率(每次 push 自动?) | 阿南 | 默认 push 自动 |

**以上任一未确认前,开发可按默认值启动,中途再调整。**

---

**PLAN-ENGINEERING.md 结束。开发可启动。**

**预计开发工时:** 9.5h(MVP)/ 13h(含 Fetch + Paste HTML 模式)
**开发启动:** main agent 派工后即可
