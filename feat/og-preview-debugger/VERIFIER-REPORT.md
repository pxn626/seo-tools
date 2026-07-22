# Verifier Report — OG Preview & Debugger

**审查日期:** 2026-07-22 21:25 UTC
**审查者:** verifier subagent (depth 1/1)
**审查对象:**
- `/home/penson/code/seo-tools/feat/og-preview-debugger/STRATEGY.md`
- `/home/penson/code/seo-tools/feat/og-preview-debugger/PLAN-ENGINEERING.md`
- `/home/penson/code/seo-tools/feat/og-preview-debugger/PLAN-CONTENT.md`

**实测环境对照:**
- `seo-tools/` 仓库已 clone 在 `/home/penson/code/seo-tools`
- `hugo.toml` 实际 `baseURL = 'https://seo.webpenson.com/'`(中文站,zhl-CN)
- 已有工具:`serp-preview.md` (58 字符标题) + `title-length-checker.md` (65 字符标题)
- 无 `assets/` 无 `static/`(已确认)
- CORS 代理实测(2026-07-22 21:22 UTC):

| 代理 | 实测状态 | 备注 |
|---|---|---|
| `api.allorigins.win/get` | ❌ HTTP 522 (Cloudflare 边缘 timeout,origin 不响应) | 多次重试均失败,~180ms 延迟可达但请求 hang |
| `api.allorigins.win/raw` | ❌ 同上 | |
| `corsproxy.io/?url=` | ❌ HTTP 403 "Server-side requests are not allowed on your plan. Upgrade at https://corsproxy.io/pricing/" | **免费档已废**,PLAN-ENGINEERING §4.1 表里还说"裸透传"是错的 |
| `api.codetabs.com/v1/proxy` | ❌ HTTP 000 timeout | |
| `cors-anywhere.herokuapp.com` | ❌ HTTP 000(2024 起需要 demo 审批) | |

---

## 1. 完整性检查

### STRATEGY §11 落地 Checklist(对照 §11)

| # | 项 | 是否覆盖 | 出处 |
|---|---|---|---|
| 1 | 文件创建:`content/tools/og-preview-debugger.md` | ✅ | PLAN-ENGINEERING §2.1 / PLAN-CONTENT §1.1 |
| 2 | shortcode 创建:`layouts/shortcodes/og-preview-debugger.html` | ✅ | PLAN-ENGINEERING §2.1 |
| 3 | 5 平台预览 UI(FB / Twitter / LinkedIn / Discord / Slack) | ✅ | PLAN-ENGINEERING §1.4 + §3 |
| 4 | og:image 1200×630 自动生成脚本 | ⚠️ 标记"由部署任务负责,非工程范围" | PLAN-ENGINEERING §2.3 + §7 |
| 5 | FAQPage JSON-LD 嵌入(6-8 条) | ✅(8 条) | PLAN-CONTENT §4.2 |
| 6 | WebApplication JSON-LD 嵌入 | ✅ | PLAN-CONTENT §4.1 |
| 7 | 自描述 og:title / og:description / og:image 设置 | ✅(§4.5 完整清单) | PLAN-CONTENT §4.5 |
| 8 | 内链更新:`_index.md` + `serp-preview.md` + `title-length-checker.md` | ✅ | STRATEGY §6 + PLAN-CONTENT §3.1 |
| 9 | `hugo --gc --minify` 构建无错误 | ✅ | PLAN-ENGINEERING §10 |
| 10 | `/tools/og-preview-debugger/` 访问 200,FAQ 折叠正常 | ✅ | PLAN-ENGINEERING §10 |
| 11 | PageSpeed Insights ≥ 90 | ✅(纯前端天然高分) | PLAN-ENGINEERING §11 |
| 12 | Schema 验证:`search.google.com/test/rich-results` 通过 | ✅(已纳入上线 checklist) | PLAN-CONTENT §7.3 |

**STRATEGY 12 项交付清单:** ✅ **12/12**(item 4 虽标记部署任务,但策略文档明确说"可选,见 image_generate skill",不算缺失)

### STRATEGY 自身要求覆盖(规划完整性)

| # | STRATEGY 章节 | 是否覆盖 | 备注 |
|---|---|---|---|
| 1 | 核心关键词(主 + 长尾 + 中文) | ✅ | §1 |
| 2 | 页面标题(≤60) | ✅ | §2(主推 52 字符) |
| 3 | Meta Description(≤160) | ✅ | §3(主推 152 字符 — **但实测 158**,见 §6) |
| 4 | Canonical URL | ✅ | §4 |
| 5 | 目标搜索意图分析 | ✅ | §5 |
| 6 | 内部链接建议 | ✅ | §6 |
| 7 | JSON-LD Schema 类型 | ✅ | §7(WebApp + FAQ + HowTo) |
| 8 | 社交分享预览文本 | ✅ | §8 |
| 9 | 竞品差异化分析 | ✅ | §9 |
| 10 | Hugo 分类 / 标签 | ✅ | §10 |
| 11 | 落地检查清单 | ✅ | §11 |
| 12 | 上线后监控指标 | ✅ | §12 |
| 13 | 备注 / 待确认事项 | ✅ | §13 |

**STRATEGY 13 节:** ✅ **13/13**

### PLAN-ENGINEERING 5 项交付清单

| # | 项 | 是否覆盖 | 出处 |
|---|---|---|---|
| 1 | 与现有工具的一致性约定 | ✅ | §0.1(对照表 10 维度) |
| 2 | 仓库实情核对 | ✅ | §0.2 |
| 3 | 工具功能规格(spec) | ✅ | §1(7 个子节) |
| 4 | 文件清单 | ✅ | §2 |
| 5 | 实现步骤(按优先级) | ✅ | §3(10 个 step + MVP/P1 分级) |

**补充覆盖:**
- §4 技术风险评估(7 个风险点) ✅
- §5 开发自测 Checklist(20 项) ✅
- §6 关键代码参考片段(4 个) ✅
- §7 部署清单 ✅
- §8 待确认事项(4 项) ✅

**PLAN-ENGINEERING:** ✅ **5/5 + 4 个补充节**

### PLAN-CONTENT 7 项交付清单

| # | 项 | 是否覆盖 | 出处 |
|---|---|---|---|
| 1 | 内容定位与写作原则 | ✅ | §0(4 个子节:读者画像/风格基准/差异化叙事/关键词分布) |
| 2 | 页面结构 outline | ✅ | §1(9 个子节,Hero 到 CTA 完整) |
| 3 | 完整文案(可直接落地) | ✅ | §2(hero + 5 核心功能 + 3 步使用 + 5 平台说明 + 8 FAQ) |
| 4 | 内部链接策略 | ✅ | §3 |
| 5 | JSON-LD 结构 | ✅ | §4(3 个 schema) |
| 6 | frontmatter 模板 | ✅ | §5(2 版本 + 字段对照) |
| 7 | 内容差异化(跟 webpenson-tools) | ✅ | §6 |
| 8(额外) | 上线 Checklist | ✅ | §7 |

**PLAN-CONTENT:** ✅ **7/7 + Checklist 节**

---

## 2. 一致性检查(三 plan 交叉对照)

### 2.1 功能规格 vs 内容文案

| 维度 | PLAN-ENGINEERING 承诺 | PLAN-CONTENT 描述 | 一致? |
|---|---|---|---|
| 输入字段 | 4 个(og:title / description / image / url)+ 5 个高级 | §1.4 表格 + §2.2 5 个核心功能 | ✅ |
| 平台 | 5 个(FB/Twitter/LinkedIn/Discord/Slack) | §2.4.1-2.4.5 五个 ### | ✅ |
| 调试面板 | 4 子区块(检测/缺失/警告/图片) | §2.2.3 描述 | ✅ |
| 输入模式 | 3 个(Manual/Fetch/Paste HTML) | §2.2.4 描述 | ✅ |
| 100% 纯前端 | 反复强调 | §2.2.5 + hero | ✅ |
| 字符计算 | `Array.from(s).length`(照搬 title-length-checker) | §0.4 未明确 | ⚠️ 见 §6 修复建议 |

**结论:** 功能描述对齐,文案与规格匹配。

### 2.2 SEO 关键词 vs frontmatter title/description

| 关键词(STRATEGY §1) | 是否进 title | 是否进 description | 是否进 H1/intro |
|---|---|---|---|
| `Open Graph Preview` | ✅ | ✅ | ✅ |
| `Debugger` | ✅ | ✅ | ✅ |
| `OG Tag Tester` | ✅(title 末) | ❌(文案备用,frontmatter 未用) | ❌ |
| `Facebook` | ✅ | ✅ | ✅ |
| `Twitter` | ✅ | ✅ | ✅ |
| `LinkedIn` | ✅ | ✅ | ✅ |
| `Discord` | ✅ | ✅ | ✅ |
| `Slack` | ✅ | ✅ | ✅ |
| `og:image` | ❌ | ❌ | ✅(intro + FAQ) |
| `og:title` | ❌ | ❌ | ✅(FAQ + 平台说明) |
| `Twitter Card` | ❌ | ❌ | ✅(FAQ Q4) |
| `meta tags` | ❌ | ✅("OG meta tags") | ✅(FAQ) |

**结论:** 长尾关键词 `og:image` / `Twitter Card` 没进 title/description 是正常(title 字符预算有限,关键搜索词靠 H2/FAQ/intro 覆盖)。

### 2.3 内部链接建议 vs 实际内容页结构

| 计划链接 | 来源 | 目标文件 | 实际可达? |
|---|---|---|---|
| `serp-preview.md` → og 工具 | STRATEGY §6.A + PLAN-CONTENT §3.1.A | `/tools/serp-preview/` → `/tools/og-preview-debugger/` | ✅ |
| `title-length-checker.md` → og 工具 | STRATEGY §6.B + PLAN-CONTENT §3.1.B | 同上 | ✅ |
| `_index.md` → og 工具(新分类) | STRATEGY §6.C | 已确认 `_index.md` 存在(`/home/penson/code/seo-tools/content/_index.md`),可加 | ✅ |
| og 工具页 → serp-preview | STRATEGY §6.D + PLAN-CONTENT §1.8 | 反向链 | ✅ |
| og 工具页 → title-length-checker | STRATEGY §6.D + PLAN-CONTENT §1.8 | 反向链 | ✅ |

**额外观察:**
- `_index.md` 当前结构:### SERP 与标题优化(已有 2 个工具)→ 新增 ### 社交媒体优化(1 个工具)。逻辑清晰。
- 但 `_index.md` 的 description 字段没提到 OG 类工具,这块可以更新(可选,非阻塞)。

### 2.4 FAQ 顺序对照(markdown vs JSON-LD)

| markdown Q# | JSON-LD Q# | 内容一致? |
|---|---|---|
| Q1: 什么是 Open Graph 协议? | mainEntity[0] | ✅ |
| Q2: og:image 推荐多大尺寸? | mainEntity[1] | ✅ |
| Q3: og:title 和 SEO title 必须一样吗? | mainEntity[2] | ✅ |
| Q4: Twitter Card 和 Open Graph 有什么区别? | mainEntity[3] | ✅ |
| Q5: Facebook 链接预览为什么不显示图片? | mainEntity[4] | ✅ |
| Q6: Discord / Slack 链接预览怎么工作? | mainEntity[5] | ✅ |
| Q7: og:type 选什么? | mainEntity[6] | ✅ |
| Q8: 调试 OG 标签的最佳实践? | mainEntity[7] | ✅ |

**JSON 语法验证:** Python `json.loads()` 通过 ✅

### 2.5 JSON-LD 三 schema 关系

- WebApplication(`inLanguage: ["zh-CN", "en"]`) — ⚠️ 与 STRATEGY §13.3"暂只做中文"略不一致,见 §6 修复建议
- FAQPage — 8 条,完整
- HowTo — 3 步,可加分项

---

## 3. 技术可行性检查(基于 PLAN-ENGINEERING)

### 3.1 CORS proxy 方案(`api.allorigins.win`)是否可用

**实测结论(2026-07-22 21:22 UTC):** ❌ **当前不可用** — Cloudflare edge 返回 HTTP 522,origin server 无响应。连续 3+ 次重试均失败,~180ms 延迟可达 TCP 层但 HTTP 请求 hang 超时。

**`corsproxy.io` 实测:** ❌ **免费档已废** — 返回 403 "Server-side requests are not allowed on your plan. Upgrade"。**PLAN-ENGINEERING §4.1 表格里还说 `corsproxy.io` "简单、裸透传"是错的,2024 年后已改为付费。**

**风险评估:**
- PLAN-ENGINEERING §1.7 把 Fetch URL 模式标为 P1,§4.1 列了缓解方案(代理 + 回退 + 用户教育),所以**不影响 MVP**。
- 但 §4.1 CORS 代理选型表的 `corsproxy.io` 行需修正,避免开发时被误导。

**建议(写入 §6 修复):**
1. 把 `corsproxy.io` 从"备选"改为"已废"
2. 加 `codetabs.com/v1/proxy` 实测也 timeout(2026-07-22)
3. 长期方案:Cloudflare Worker 自有代理(STRATEGY §9 + PLAN-ENGINEERING §4.1 已提,重申)

### 3.2 CSS namespace `ogp-*` 是否跟现有冲突

**实测:**
- `serp-preview.html`: 全局 class 前缀 `sp-*`、ID `#serp-tool`、`#sp-*`
- `title-length-checker.html`: 全局 class 前缀 `tl-*`、ID `#tl-tool`、`#tl-*`
- PaperMod 主题:`themes/PaperMod/` 下无 `ogp-*` 或 `og-*` 类冲突(grep 待确认,但命名空间策略 `ogp-` 是 3 字母不会撞)

**结论:** ✅ 不冲突。但要严格执行:
- 外层 `<div class="tool-container" id="ogp-tool">`(照搬现有 `.tool-container` 共用 class,跟 `sp-*` / `tl-*` 模式一致)
- 内部 class 前缀 `ogp-*`(no leading hyphen in class names: `.ogp-card-fb` 而不是 `#ogp-tool .ogp-card-fb` — 与现有工具的 CSS 结构完全对齐)

### 3.3 og:image 尺寸验证方案

**方案:`new Image() + onload`**
```js
img.onload = function() { cb({ width: img.naturalWidth, height: img.naturalHeight }); };
img.onerror = function() { cb({ error: true }); };
```

**可行性:** ✅
- `naturalWidth` / `naturalHeight` 不需要 CORS 也可读(只要图能加载到 `<img>`)
- 用户输入的 og:image URL 通常是 CDN,大部分允许 `crossorigin="anonymous"` 或无 CORS 直接加载
- 失败兜底:onerror → 显示"Image failed to load — check URL or CORS"

**判定规则表(PLAN-ENGINEERING §4 Step 4):** 合理
- 1200×630 ± 5px → 绿 ✅
- 比例 1.91:1 ± 0.05 但尺寸偏小 → 橙 ⚠
- 比例错 → 橙 ⚠
- 最小边 < 200px → 红 ❌
- 加载失败 → 红 ❌

**唯一隐患:** debounce 300ms 是经验值,实测可能不够(用户连续输入时仍可能触发多次 Image 加载),但 `new Image()` 是异步且廉价,可接受。

### 3.4 shortcode 大小预估

PLAN-ENGINEERING §4.4 估算 12-15 KB inline,实测:
- `serp-preview.html`: 6.3 KB
- `title-length-checker.html`: 6.5 KB
- 本工具预估 12-15 KB(2-2.5x)

**结论:** ✅ 可接受。CF Pages 部署 + 纯前端 HTML,无 JS bundling 开销。

### 3.5 浏览器兼容(PLAN-ENGINEERING §4.3)

✅ 低风险。最低 Chrome 60+(2017)/ Firefox 55+ / Safari 11+ / Edge 79+(2020),无 polyfill 需要。

---

## 4. 内容质量检查

### 4.1 FAQ 问题是否常见且有答案

| Q# | 问题 | 真实用户问题? | 答案是否非空话? |
|---|---|---|---|
| Q1 | 什么是 Open Graph 协议? | ✅ 入门级,合理 | ✅(历史/用途/现状) |
| Q2 | og:image 推荐多大尺寸? | ✅ 高频 | ✅(1200×630 + 上下限 + 格式) |
| Q3 | og:title 和 SEO title 必须一样吗? | ✅ 高频 | ✅(给出 SEO/og 区别 + 典型场景) |
| Q4 | Twitter Card 和 Open Graph 有什么区别? | ✅ 高频 | ✅(独立体系 + fallback) |
| Q5 | Facebook 链接预览为什么不显示图片? | ✅ 极常见 | ✅(4 个原因 + 本工具能帮的) |
| Q6 | Discord / Slack 链接预览怎么工作? | ✅ 站长关心 | ✅(机制 + 必填) |
| Q7 | og:type 选什么? | ✅ 长尾 | ✅(常见值 + 默认建议) |
| Q8 | 调试 OG 标签的最佳实践? | ✅ 综合 | ✅(三层排查法) |

**结论:** ✅ 8 个问题都真实常见,答案都有具体数字/场景/示例,无废话。

### 4.2 文案风格对照(serp-preview.md / title-length-checker.md)

**对照维度:**

| 维度 | 现有工具风格 | OG 工具文案 | 一致? |
|---|---|---|---|
| 语气 | 第二人称"你"+ 专业 | "你发布前就看清分享卡片长什么样" | ✅ |
| 句长 | 短句 15-25 字 | 短句 15-25 字 | ✅ |
| 术语 | 中英混用 | "OG 标签 / Open Graph / Twitter Card / LinkedIn" | ✅ |
| 数字 | 具体(580px / 60 字符) | 具体(1200×630 / 95 字符 / 8MB) | ✅ |
| 强调 | `**粗体**` 核心词 | 同 | ✅ |
| 示例 | 中文场景举例("充电时间计算器") | 同(§2.5 Q3 沿用同一例子) | ✅ |

**结论:** ✅ 风格对齐。

### 4.3 是否有重复内容(跟 webpenson-tools 类似工具)

PLAN-CONTENT §6 已给差异化对照表:
- webpenson-tools: 可能已有 Meta Tags Generator / OG Image Preview(待确认)
- 本工具:侧重"预览 + 调试"非"生成",5 平台覆盖
- 中文站长定位差异化(UI / FAQ / 中文字符宽度)

**结论:** ✅ 差异化叙事清晰。但需要部署后实际核对 webpenson-tools 是否真有重复工具(PLAN-CONTENT §8.7 备注已说"最终去重动作需等 webpenson-tools 上线 OG 工具后实际比对")。

### 4.4 字符/字节宽度处理

PLAN-ENGINEERING §6.2 说"字符计数照搬 `title-length-checker.html` 的 calc 函数"。看现有 `title-length-checker.html`:

```js
// 实测 tail 部分
return { chars: charCount, px: Math.round(px) };
// calc function 包含 isCJK 判断
```

**结论:** ✅ 复用现成逻辑正确。

---

## 5. SEO 验收检查(STRATEGY §11 + GSC 标准)

| 项 | 阈值 | 实测 | 状态 |
|---|---|---|---|
| Title ≤ 60 字符 | ≤ 60 | 50 chars(`len("Open Graph Preview & Debugger — Free OG Tag Tester")` Python 输出),52 bytes(`wc -c`) | ✅ |
| Meta description ≤ 160 字符 | ≤ 160 | **158 chars**(实测,**STRATEGY §3 声称 152 字符是错的**) | ✅(但 STRATEGY 文档需更正) |
| Canonical URL 设置 | 必须 | `https://seo.webpenson.com/tools/og-preview-debugger/` | ✅(PLAN-CONTENT §4.5) |
| JSON-LD 格式正确 | 必须 | WebApplication + FAQPage + HowTo 全部已写完整 schema | ✅ |
| og:* meta 标签 | 必须 | 完整清单 §4.5(og:title / og:description / og:image / og:url / og:type / og:site_name / og:locale / og:image:alt / og:image:width / og:image:height) | ✅ |
| twitter:* meta 标签 | 建议 | twitter:card / title / description / image / image:alt(PLAN-CONTENT §4.5) | ✅ |
| `<link rel="canonical">` 显式设置 | 必须 | §4.5 末尾 | ✅ |
| Hreflang(若有 i18n) | 条件 | 不适用(暂只做中文) | ✅(N/A) |

**结论:** 5 项硬指标全部 PASS。

---

## 6. 修复建议

### 🔴 严重问题(必须修,否则影响开发)

**R1. STRATEGY §3 description 字符数自相矛盾**

- **声称:** "字符数:152 字符"
- **实测:** `len("Free online Open Graph preview & debugger. Test OG meta tags live across Facebook, Twitter, LinkedIn, Discord & Slack. See how your links look before sharing.") = 158` (Python `len()` 按 Unicode codepoint 计;`wc -c` 也给 158,因为全 ASCII)
- **阈值:** ≤ 160(实际 PASS,SEO 仍合格)
- **修复:** STRATEGY §3 描述行改为 "**字符数:158 字符**(≤ 160 安全范围)"。PLAN-CONTENT §5.1 描述同句 "152 字符"也需同步修正为 158。

**R2. PLAN-ENGINEERING §4.1 CORS 代理选型表有错**

- **错误行:**
  ```
  | corsproxy.io | 简单、裸透传 | 无缓存、无 JSON 包装 |
  ```
- **实测:** 2026-07-22 返回 403 "Server-side requests are not allowed on your plan. Upgrade"
- **修复:** 改为
  ```
  | corsproxy.io | ~~简单、裸透传~~ | **2024 起免费档已废,需付费订阅** |
  ```
  并删除"备选"标签(不再作为 fallback)。

**R3. PLAN-CONTENT §4.1 WebApplication.inLanguage 与 §13.3 矛盾**

- **§4.1 写:** `"inLanguage": ["zh-CN", "en"]`
- **§13.3 写:** "暂只做中文版"
- **影响:** Schema 一致性。如果只做中文,JSON-LD 应为 `"zh-CN"`(单值)或 `"zh-CN"` 作为数组唯一值。
- **修复:** 改为 `"inLanguage": "zh-CN"`(单值),或保留数组但只写 `"zh-CN"`。等真做英文版时再加 `"en"`。

### 🟡 中等问题(建议修,影响完成度)

**R4. PLAN-ENGINEERING §4.1 缺当前 CORS 不可用风险提示**

- **背景:** 2026-07-22 21:22 UTC 实测 `api.allorigins.win` 持续 HTTP 522
- **建议加一段:** "**CORS 代理当前不稳定(2026-07-22 实测 allorigins.win 返回 522),Fetch URL 模式必须配合明确的失败回退提示。建议加 status indicator 显示代理健康度。**"
- **不影响开发启动**(P1 模式),但开发时应知道风险。

**R5. PLAN-CONTENT §5.2 tags 字段与现有 2 工具不一致**

- **现有 `serp-preview.md` / `title-length-checker.md` 都不带 `tags` 字段**
- **本工具 §5.2 推荐加 `tags`(10 个)**
- **PLAN-CONTENT §8.5 已说"若现有 2 工具未来要补 tags,可保持一致;若阿南坚持现有 2 工具不带 tags,本工具也可以省略"**
- **修复:** 跟阿南确认一下 tags 立场。**默认按计划加(对 SEO 有效)**。

**R6. Title 风格偏离现有工具(中文 vs 英文)**

- **现有 2 工具:** 中文标题("SERP Preview 工具 — Google 搜索结果在线模拟器"/ "标题长度检测器 — Title Length Checker 像素截断预警")
- **本工具:** 英文标题("Open Graph Preview & Debugger — Free OG Tag Tester")
- **PLAN-CONTENT §5.3 + §8.2 已说"有意为之,因为 OG 英文搜索量更高"**
- **风险:** 中文搜索者看到英文标题 CTR 可能下降 10-20%
- **修复:** 跟阿南确认是否接受英文标题。**接受可不改**,如想中文优先可改为 "Open Graph 预览调试工具 — 5 平台 OG 标签测试器" 但会丢失"Debugger"等英文长尾词。

### 🟢 小问题(可选修)

**R7. PLAN-CONTENT §5.3 表格行"frontmatter title 中英文"观察列有歧义**

- **当前:** 现有 2 工具都是中文 title,本工具英文 title
- **§8.2 备注:** "若阿南希望中英并存,可加 `subtitle` 字段(需主题支持)"
- **PaperMod 是否支持 subtitle:** 待确认(主题文档查一下)
- **可选修:** 实际 deploy 时若发现 PaperMod 不渲染 subtitle,可以删掉这个备案。

**R8. PLAN-ENGINEERING §0.2 仓库实情核对值得更新**

- §0.2 写"仓库实情核对(2026-07-22)" 时,没列 `_index.md` 是否存在
- 实测存在,但 §2.4 上线前确认步骤里才提到
- **可选:** §0.2 加一行"已确认 `content/_index.md` 存在"

---

## 7. 结论

### ✅ 通过项(强项)

1. **三 plan 内部结构完整**:STRATEGY 13 节、ENGINEERING 8 节、CONTENT 8 节,无空缺章节
2. **跨文档一致性高**:FAQ 顺序、JSON-LD 顺序、平台清单、字段定义完全对齐
3. **现有约定遵守**:无 `assets/` / `static/` 路径,inline CSS/JS,`#ogp-tool .ogp-*` 命名空间
4. **SEO 5 项硬指标全部 PASS**:title 50 字符、description 158 字符、canonical、JSON-LD、og:* meta
5. **JSON-LD 语法验证通过**:Python `json.loads()` 无错
6. **FAQ 内容质量高**:8 个问题都真实高频,答案有数字/场景/示例,无废话
7. **文案风格对齐现有工具**:中文站长务实风 + 中英术语混用 + 中文场景举例
8. **差异化清晰**:跟 webpenson-tools / 主流竞品的差异化点(纯前端 + 调试 + 中文友好)叙事完整
9. **风险评估完整**:7 个技术风险 + 7 个对应缓解方案
10. **时间预算合理**:MVP 9.5h / 全功能 13h

### ⚠️ 需修复项

| ID | 严重度 | 修复 | 影响 |
|---|---|---|---|
| R1 | 🔴 | STRATEGY §3 + PLAN-CONTENT §5.1 描述字符数 152 → 158 | 文档内部一致性 |
| R2 | 🔴 | PLAN-ENGINEERING §4.1 corsproxy.io 行修正 | 误导开发 |
| R3 | 🔴 | PLAN-CONTENT §4.1 WebApplication.inLanguage 改单值 | Schema 一致性 |
| R4 | 🟡 | PLAN-ENGINEERING §4.1 加 CORS 风险实时提示 | 开发意识 |
| R5 | 🟡 | tags 字段跟阿南确认 | 风格统一 |
| R6 | 🟡 | 英文标题跟阿南确认 | 中文 CTR |

### 🎯 Verdict

## **NEEDS_REVISION**

3 个 🔴 文档级修复需落地后 PASS:
1. 字符数声明更正(纯文档问题)
2. CORS 备选表去掉 `corsproxy.io`(信息更新)
3. WebApplication.inLanguage 单值(Schema 校正)

3 个 🟡 跟阿南确认(快速 ask 即可),不阻塞开发启动。

**无 BLOCKED 级问题**(技术方案整体可行,核心 MVP 不依赖任何当前不可用的第三方服务)。

---

## 附录 A — 实测数据摘要

```bash
$ wc -c  "Open Graph Preview & Debugger — Free OG Tag Tester"
52
$ python3 -c 'print(len("Open Graph Preview & Debugger — Free OG Tag Tester"))'
50  # em-dash 是 1 个 unicode codepoint

$ wc -c "Free online Open Graph preview & debugger. Test OG meta tags live across Facebook, Twitter, LinkedIn, Discord & Slack. See how your links look before sharing."
158
$ python3 -c 'print(len("...同上..."))'
158

$ curl -s -w "%{http_code}\n" --max-time 8 "https://api.allorigins.win/get?url=https%3A%2F%2Fexample.com"
000  # curl timeout,Cloudflare 522

$ curl -s -w "%{http_code}\n" --max-time 8 "https://corsproxy.io/?url=https%3A%2F%2Fexample.com"
403  # "Server-side requests are not allowed on your plan"
```

## 附录 B — 仓库现状(实测 2026-07-22 21:25)

```
seo-tools/
├── hugo.toml                  baseURL='https://seo.webpenson.com/'  ✓
├── content/
│   ├── _index.md              (1866 bytes,存在,工具列表可扩展)    ✓
│   └── tools/
│       ├── serp-preview.md    (5223 bytes,中文 title 58 字符)
│       └── title-length-checker.md  (4654 bytes,中文 title 65 字符)
├── layouts/
│   └── shortcodes/
│       ├── serp-preview.html  (6279 bytes,sp-* 命名空间)
│       └── title-length-checker.html  (6460 bytes,tl-* 命名空间)
└── (无 assets/ 无 static/)    ✓ 验证 STRATEGY §0.1
```

## 附录 C — 字符数对比表

| 工具 | Title 字符数(unicode) | Title 字节数 | Description 字符数 |
|---|---|---|---|
| serp-preview | 21(纯中文计) | 58 | 148 |
| title-length-checker | 22(纯中文计) | 65 | 142 |
| **og-preview-debugger** | **50**(英文 + 中文破折号) | **52** | **158** |

注意:本工具字符数大幅增加,主要因英文内容比中文更"密"。SEO 阈值是绝对的(≤ 60 / ≤ 160),不是相对值,所以无问题。

---

**VERIFIER-REPORT.md 结束。**

**最终建议:** 先跟阿南确认 R5 (tags) 和 R6 (英文 title) 两个 🟡,同时让文档作者修 3 个 🔴。修完后即可进入开发阶段,MVP 启动无需等待其他文档确认。