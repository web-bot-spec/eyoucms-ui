# EyouCMS 前端代码审查

> 审查对象是本技能产出（或项目既有）的 **原生 HTML + `{eyou:}` 标签 + 静态 CSS**。
> 不是 React/Vue 项目，重点在"模板能否正确渲染"与"页面是否真的不崩"。

## 一、审查模式

| 模式 | 何时用 | 做什么 |
|---|---|---|
| **交付前自审** | 每次写完模板，交付前必做 | 对照本文第三节逐项过 |
| **存量诊断** | 用户要求"看看我的旧模板有没有问题" | 抽样扫描 `template/pc/*.htm`，只出报告不改文件 |
| **定向审查** | 用户指明某个文件/某次改动 | 只看指定文件及其依赖 |

存量诊断时：先列文件清单与规模，再按 P0→P1 优先级抽样，**不要逐行通读整站**（成本过高）；
发现同类问题归纳为一条，标注出现文件数与代表行号。

## 二、严重度定义

- **P0**：页面白屏/无法渲染、数据不显示、安全问题、主流程不可用
- **P1**：用户可见的布局错乱、移动端崩坏、交互失效、明显可访问性缺陷
- **P2**：可维护性/性能隐患、缺少同类页面的一致性、复用性问题
- **P3**：命名、注释、冗余代码等清理项（用户要求彻底审查时才列）

## 三、检查规则（按严重度）

### P0 · 致命问题

| 检查项 | 具体规则 |
|---|---|
| **标签配对** | 每个 `{eyou:X}` 有对应 `{/eyou:X}`；自闭合标签（`global`/`type`/`field`/`pagelist`/`position`/`arcclick`/`assign`/`static`/`include`）以 ` /}` 结尾 |
| **标签名正确** | 用官方主名 `artlist`/`models`/`modelsartlist`/`tags`/`beafter`；**不得出现 `prenext`、`tagarclist`**（官方不存在） |
| **list 唯一** | 一个列表模板内只能有一个 `{eyou:list}` |
| **include 路径** | `{eyou:include file="header.htm" /}`，带前缀带后缀，文件真实存在 |
| **必带隐藏域** | `searchform` 必须输出 `{$field.hidden}`；`guestbookform` 必须输出 `{$field.hidden}`、`{$field.formhidden}`、`{$field.submit}` |
| **XSS 风险** | 输出用户可控内容（留言、搜索关键词）时不得放进 `<script>`、`<style>`、内联事件属性；搜索词回显需转义 |
| **终止标签** | `footer.htm` 含 `</body></html>`；`header.htm` 含 `<head>` 但不在其中闭合 body |

### P1 · 用户可见问题

| 检查项 | 具体规则 |
|---|---|
| **横向溢出** | 见第五节专项——这是最高频的 P1 |
| **标签属性合法** | 与 `references/eyou-tags/` 手册逐项核对；**不得使用官方不存在的属性**（list 的 `empty`/`flag`/`thumb`/`mod`、position 的 `symbol`、type 的 `addtable`、tags 的 `row`） |
| **图片尺寸** | 所有 `<img>` 有 `width`/`height` 或 CSS 定尺寸，避免布局抖动；懒加载 `loading="lazy"` 非首屏图 |
| **图片 alt** | 内容图有描述性 `alt`；纯装饰图 `alt=""` 或 `aria-hidden="true"` |
| **焦点可见** | 交互元素有 `:focus-visible` 样式；禁止只用 `outline:none` 而无替代 |
| **移动端断点** | 至少覆盖 768px 与 480px；无重叠、无超宽元素 |
| **表单标签** | 每个 input 有关联 `<label>` 或 `aria-label`；禁止只用 placeholder 当标签 |
| **语义化** | 不用 `<div onclick>` 做按钮；导航用 `<nav>`；正文区用 `<main>`/`<article>` |

### P2 · 可维护性

| 检查项 | 具体规则 |
|---|---|
| **裸色值** | CSS 中颜色应走 token 变量；仅阴影灰阶、透明遮罩可例外 |
| **内联样式** | 模板中避免大段 `style="..."`，样式归入 `main.css` |
| **路径写死** | 静态资源用 `{eyou:global name='web_templets_pc' /}` 或 `{eyou:static file='...' /}`，禁写 `/template/pc/` |
| **重复代码** | 同一段 HTML 结构出现 3 次以上，考虑抽成 `left.htm` 或 include 片段 |
| **外部依赖** | 禁止外链不稳定 CDN（字体/JS/图标）；如需库文件应本地放 `skin/js/` |
| **命名一致** | 类名统一前缀（如 `ns-`），避免与主题既有类名冲突 |

### P3 · 清理项

- 遗留的 `console.log`、调试注释、注释掉的大段代码
- 未使用的 CSS 类与变量
- 类名拼写不一致（`ns-btn` 与 `nsbutton` 混用）
- 空规则块、重复声明

## 四、可访问性最小集合

不是做到 WCAG 全量，但以下必须过：

- [ ] 正文与背景对比度 ≥ 4.5:1；大标题 ≥ 3:1
- [ ] 所有可点击元素键盘可达（`<a>`/`<button>`，非 `div`）
- [ ] 图标按钮有 `aria-label`；装饰图标有 `aria-hidden="true"`
- [ ] 表单控件有可见标签或 `aria-label`
- [ ] 有 `:focus-visible` 样式
- [ ] 动效尊重 `prefers-reduced-motion`
- [ ] 标题层级不跳级（h1→h2→h3）

## 五、横向溢出专项（最高频故障）

真实事故：旧 `common.css` 有全局 `article { width: 1170px }`，新首页的卡片全是 `<article>`，
整页被撑爆。**每次交付前必须专项核对**：

```bash
# 1. 查旧样式里的全局元素规则
grep -rn "^\s*\(article\|section\|aside\|main\|figure\|header\|footer\)\s*{" template/pc/skin/css/
# 2. 查固定宽度
grep -rn "width:\s*[0-9]\{3,\}px" template/pc/skin/css/
# 3. 查 @import 链
grep -rn "@import" template/pc/skin/css/
```

逐项确认：
- [ ] 网格/弹性子项文字区有 `min-width: 0`
- [ ] 长文本有 `overflow-wrap:break-word` 或截断
- [ ] 固定宽元素（表格、iframe、轮播）有 `max-width:100%`
- [ ] 主容器 `max-width + padding×2` ≤ 视口
- [ ] 旧 CSS 的全局元素规则已被接管或豁免
- [ ] 浏览器实测：**拖动横向滚动条，确认不出现**

> 静态检查查不出渲染问题。无法无头渲染时必须请用户在浏览器确认，并写入汇报"下一步"。

## 六、报告格式

```markdown
## 发现的问题

- [P1] 首页卡片被全局 article 宽度撑爆
  文件：`template/pc/skin/css/main.css:42`
  原因：`common.css` 全局 `article{width:1170px}` 未被覆盖，`.ns-tpl-card` 全部受波及
  修复：在 main.css 补充 `article{width:auto;margin:0}` 或改用 div 承载卡片

## 未验证项
- 未做浏览器渲染验证，横向溢出需人工确认

## 小结
共 3 个 P1、2 个 P2；P0 无。
```

规则：
- 按严重度排序，只报**可复现、可定位**的问题
- 每条必须带文件与行号
- 不给表扬段落；没有问题时写 `未发现问题`，并说明未覆盖的范围
- 用户没要求时不直接改代码，先出报告
