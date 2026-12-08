# Design DNA — eyoucms-ui 的设计系统方法论

> 本文提炼自 ui-new（ui-design-system）方法论，并针对 EyouCMS 中文建站场景适配。
> 风格基准来自 `references/style-index.md` 索引 + `references/styles/<品牌>/DESIGN.md`；
> 本文负责把风格落成 EyouCMS 可用的 token 与组件。两份文件冲突时，以所选 DESIGN.md 为准。

## 1. 设计价值观

- **克制的奢华**：不是堆砌，而是精准取舍；每个页面只有一个视觉中心。
- **系统性思维**：所有颜色/字号/间距/圆角都来自 token，杜绝"随手值"。
- **细节决定品质**：阴影、圆角、间距、动效都是设计语言。
- **内容优先**：CMS 站点的 UI 服务于"栏目、列表、详情、表单"，排版可读性 > 装饰性。

## 2. 工作顺序（每页都按此执行）

1. 锁定风格 → 读对应 DESIGN.md（只读 1 套，禁止混搭多套 token）
2. 填充 `assets/tokens-template.css` → tokens.css（用户先确认这一步）
3. 用 token 搭布局骨架 → 实现组件 → 注入微交互 → 精调 → 响应式
4. 按 design-style 的自检清单 + 本文第 9 节红线自检

## 3. 色彩体系

token 结构（值取自所选 DESIGN.md，禁止发明）：

```
--primary / --primary-hover    主色：CTA、焦点、关键操作（克制使用）
--secondary                    辅助色：标签、次级强调
--accent                       点缀色：差异化内容
--surface / --surface-variant  卡片/表面
--canvas                       页面底色
--ink / --ink-secondary        主文字/次级文字
--line / --line-variant        边框 hairline
--error / --ok                 状态色
```

| 可直接选用的成熟色板 | Primary | Accent | Surface | 适用 |
|---|---|---|---|---|
| 极简白 | #1A1A2E | #E94560 | #F8F9FA | 通用企业站 |
| 深空科技 | #6C63FF | #FF6584 | #0D0D1A | 科技/软件 |
| 自然有机 | #2D6A4F | #F4A261 | #FEFDF8 | 农业/健康/教育 |
| 奢华金融 | #1C1C28 | #C9A84C | #F5F3EF | 金融/律所/咨询 |
| 苹果式灰 | #007AFF | #FF9500 | #F2F2F7 | 通用产品站 |

- 文字对比度 ≥ WCAG AA（正文 4.5:1）；主色只用在 CTA/焦点，不当装饰滥用。
- 深色画布站点：用 surface 层级（canvas < surface < surface-variant）拉层次，不靠重阴影。

## 4. 排版（中文站适配）

```css
/* 优先系统字体栈：零加载成本、无版权风险；确需品牌字体时告知用户自备并本地部署 */
--font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC",
             "Hiragino Sans GB", "Microsoft YaHei", "Noto Sans SC", sans-serif;
--font-display: var(--font-sans);   /* 中文显示字体一般与正文同栈，靠字重与字号拉层级 */

/* 字号尺度（clamp 流式） */
--fs-display: clamp(34px, 5vw, 56px);   /* 首页主标题 */
--fs-h1: clamp(28px, 4vw, 40px);
--fs-h2: clamp(22px, 3vw, 30px);
--fs-h3: 20px;
--fs-body: 16px;      /* 中文正文 16px 起步，行高 1.75 */
--fs-small: 14px;
--fs-caption: 12px;
```

- 中文正文：`font-weight: 400`、`line-height: 1.75`、`letter-spacing: 0.01em`（黑体类不要负字距）。
- 标题层级：字重对比（600/700 vs 400）+ 字号对比；层级不超过 3 级。
- 数字/日期可用 `font-variant-numeric: tabular-nums`。

## 5. 间距与栅格（8pt 网格）

```css
--space-1: 4px;  --space-2: 8px;   --space-3: 12px; --space-4: 16px;
--space-5: 20px; --space-6: 24px;  --space-8: 32px; --space-10: 40px;
--space-12: 48px; --space-16: 64px; --space-24: 96px;
--container: 1200px;                /* 内容容器 */
--gutter: 24px;                     /* 容器左右留白，移动端 16px */
```

- 组件内间距 --space-4/5，组件间 --space-6/8，区块间 --space-12/16，页面级留白 --space-16/24。
- 布局骨架：Grid/Flex + `clamp()`，mobile-first；卡片网格用 `grid-template-columns: repeat(auto-fill, minmax(280px, 1fr))`。
- CMS 特有：正文容器（详情页 `.article-content`）限宽 ~720px，行长 35–45 字最舒适。

## 6. 形状与质感

```css
--radius-s: 6px;  --radius-m: 12px;  --radius-l: 16px;  --radius-pill: 999px;
--shadow-1: 0 1px 2px rgba(0,0,0,.06), 0 4px 16px rgba(0,0,0,.08);   /* 卡片静置 */
--shadow-2: 0 4px 8px rgba(0,0,0,.08), 0 12px 32px rgba(0,0,0,.12);  /* 卡片悬浮 */
--border: 1px solid var(--line);
```

- 圆角全站统一档位（按 DESIGN.md；无明确要求时正文站偏小圆角 6–12px）。
- 阴影克制：一两层；扁平风格用 hairline 边框替代阴影。
- 图片：缩略图统一比例（文章 16:9、产品 1:1 或 4:3），`object-fit: cover`，加载淡入。

## 7. 组件规范（EyouCMS 场景）

**按钮**（层级：Filled > Outlined > Text）：
```css
.btn { height: 44px; padding: 0 24px; border-radius: var(--radius-m);
       font-size: 15px; font-weight: 600; transition: all 150ms ease; }
.btn-primary { background: var(--primary); color: #fff; }
.btn-primary:hover { filter: brightness(1.08); transform: translateY(-1px); }
.btn-primary:active { transform: translateY(0) scale(0.98); }
```
**卡片**：`card-elevated`（静置 --shadow-1，hover 上浮 + --shadow-2）/ `card-outlined`（边框）/ `card-filled`（surface-variant），全站只选 1–2 种变体。
**列表项**（lists_* 页）：缩略图 + 标题 + 摘要 + 元信息（时间/浏览），hover 时标题变主色、整卡轻移。
**分页条**（pagelist 输出）：给 `.pagination` 容器写通用样式——页码按钮化（min 36px 触控尺寸）、当前页主色实底、info 文案弱化灰色。
**面包屑**（position 输出）：弱化为 `--ink-secondary` 小字号，分隔符随标签参数。
**表单**（guestbookform 输出）：输入框高 44px+、聚焦主色描边、按钮全宽（移动端）；错误态 --error。
**导航**：`current` 类高亮（下划线/主色底，二选一）；移动端汉堡折叠。
**Tag chips**：小圆角胶囊、surface-variant 底、hover 主色描边。

## 8. 动效

```css
--ease-standard: cubic-bezier(0.2, 0, 0, 1);
--ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
--dur-fast: 150ms; --dur-base: 200ms; --dur-slow: 350ms;
@media (prefers-reduced-motion: reduce) { * { animation: none !important; transition: none !important; } }
```

- 必做微交互：hover（色变/位移 ≤4px）、active（scale 0.97–0.98）、focus（清晰焦点环）、列表页进场交错淡入（stagger 40–60ms，纯 CSS）。
- 动画只动 `transform/opacity`；每个动画都要传达信息，纯炫技的去掉。

## 8.5 反教科书式代码（AI 写 CSS 的通病）

AI 生成的前端代码有一个稳定指纹：**结构对、语法对、但一眼就是模板**。
下面这些是高频"教科书味"，写的时候就要避开。

### 8.5.1 禁用的写法

| ❌ 教科书式 | 问题 | ✅ 改成 |
|---|---|---|
| `transition: all 150ms ease;` | 性能差，会触发意外过渡 | `transition: color 150ms var(--ease-standard), transform 150ms var(--ease-standard)` |
| `!important` 满篇 | 覆盖链失控，后续无法维护 | 提升选择器特异性或用 CSS 变量控制 |
| `padding:20px; border-radius:4px; background:#fff;` | 随手值、无 token | 全部走 `var(--space-*)` / `var(--radius-*)` / `var(--surface)` |
| 动画 `width`/`height`/`top`/`left` | 触发重排，卡顿 | 用 `transform: scaleX()` / `translate` / `opacity` |
| `.box1 .box2 .box3` 命名 | 无语义，改不动 | `.news-card`、`.product-item` 语义命名 |
| 每个卡片都 `box-shadow: 0 2px 8px rgba(0,0,0,.1)` | 廉价阴影，全站一个样 | 按 DESIGN.md 阴影规则；扁平风格用 hairline 边框 |
| 所有元素都 `border-radius: 8px` | 圆角无层次 | 按档位区分（大容器 16、卡片 12、小控件 6） |
| `margin: 0 auto; width: 1200px` 写死 | 移动端溢出 | `max-width: 1200px; padding-inline: var(--gutter); margin-inline: auto` |
| 媒体查询堆 5 个断点 | 脆弱、难维护 | 优先 `clamp()` + `auto-fit/minmax`，断点只留关键 2–3 个 |
| 空 HTML 撑布局 `<div class="clear"></div>` | 过时且语义脏 | `display: flow-root` 或 grid/flex |
| `color: #333333` 到处写 | 无 token | `color: var(--ink)` |

### 8.5.2 必须有的东西

- **每个交互组件都要有完整状态**：`hover` / `active` / `focus-visible` / `disabled`。只写 hover 不写 focus 是 AI 常态。
- **`:focus-visible` 不能靠 `outline:none` 一笔勾销**，要给出替代焦点环（用 `box-shadow` 或自定义 outline）。
- **文字容器要防溢出**：flex/grid 子项里的文字区加 `min-width: 0`，否则长标题撑破布局。
- **图片给 `aspect-ratio` 或宽高**，避免 CLS 抖动。
- **长文本要有兜底**：`overflow-wrap: break-word` 或 `line-clamp`。

### 8.5.3 "像人写的" CSS 长什么样

- 有**层次**：不只是 token 堆砌，能看到设计决策（主色克制、留白有节奏、层级靠字号字重拉）
- 有**取舍**：不是每个区块都用同一套卡片；有的区块用分栏、有的用列表、有的用纯排版
- 有**节奏**：区块间距不是全都 `--space-8`，重要区块更松
- **不是每段都是三段卡片**：这是最典型的 AI 页面结构——每个 section 都是"标题 + 三张卡"。
  宁可换形态：分屏、时间轴、大图带文字、数据条、对比表

> 判定自检：把页面的内容遮住只看骨架，如果每个区块长得都一样，那就是教科书式。

## 9. 质量红线（交付前逐条自查）

- [ ] 所有颜色能在 DESIGN.md/色板中找到出处；页面颜色 ≤ 1 主色 + 1 辅 + 1 点缀 + 灰阶
- [ ] 无彩虹渐变按钮、无廉价大阴影、无"全大写+粗体+红字"式提示
- [ ] 字号/字重/行高来自尺度表；正文 16px/1.75
- [ ] 间距全部来自 --space-*；无随手值（6px、25px 这类）
- [ ] 触控目标 ≥ 44px（移动端按钮/导航/分页）
- [ ] 对比度达标；焦点环完整（键盘可用）
- [ ] 响应式用 clamp/auto-fill，不堆断点；容器收放无横向滚动
- [ ] 图片统一比例 + object-fit；图标与文字对齐
- [ ] prefers-reduced-motion 降级；禁用 JS 时内容完整可见
- [ ] tokens.css 中每个变量都被页面实际使用；无死变量

## 10. tokens.css 填充规则

- 模板文件：`assets/tokens-template.css`（含注释引导）。把 DESIGN.md 的值填进对应变量；
  DESIGN.md 没给的维度（如间距/动效）用本文默认值。
- 一个主题一套 tokens.css；后续所有 .htm/.css 不得出现 token 之外的裸色值
  （灰阶 rgba 阴影除外）。
