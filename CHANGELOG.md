# Changelog — eyoucms-ui

作者：**智弦智创**

版本规则：
- MAJOR = 结构变化（工作流重构、参考文件体系调整）
- MINOR = 能力增删（新增页面类型、新增参考资源、能力移除）
- PATCH = 修复与润色（标签写法勘误、文档措辞、样式微调）

版本号三处同步：`SKILL.md` metadata ↔ `evals/evals.json` ↔ 本文件。改动流程：先改版本号，再在本文件记条目。

## [1.5.0] - 2026-12-08

**作者：智弦智创** · 四项新能力（MINOR）：**文案去 AI 味 / 前端代码审查 / Iconify 图标 / 反教科书式 CSS**。

> 参考来源：`stop-slop-zh`（MIT）、`shuorenhua`（MIT）、`frontend-code-review`、`better-icons`。
> 未直接照搬：前者风格方法论经改造为 UI 文案场景；后者依赖 React/Dify 组件体系与 npm 工具链，
> 与本技能「纯 HTML + 零外部依赖」的定位不兼容，仅提炼严重度分级与 a11y 规则骨架。

### Added

**1. `references/copywriting.md` — UI 文案去 AI 味**
- 六类 UI 文案雷区对照表（Hero 标题/副标题/按钮/功能描述/空态/页脚），带改写前后实例。
- 八条硬规则中的 UI 适用版：删程度副词、拆排比三件套、去名词化、给具体。
- **保真原则**（源自 shuorenhua）：不编造数字、不改判断强度、保留责任主体与限定条件、术语不改写。
- **无数据时怎么办**：四级降级策略（具体动作描述 → 范围表述 → 占位待填 → 删掉那句），**严禁编造**。
- 五维自评（直/实/变/散/真）+ 交付前八项清单 + 边界说明（政府/法律/品牌 Slogan 场景松绑）。
- 配套复制 `references/copy/phrases.md`、`structures.md`、`examples.md`（MIT，署名已保留）。

**2. `references/code-review.md` — EyouCMS 原生 HTML 审查**
- 三种模式：交付前自审 / **存量诊断**（只诊断不改动）/ 定向审查。
- P0–P3 严重度分级，全部改写为 EyouCMS 场景：
  - **P0**：标签配对、官方不存在的标签、list 唯一性、include 路径、必带隐藏域、XSS、终止标签
  - **P1**：横向溢出、属性合法性、图片宽高/alt、focus-visible、移动端断点、表单标签、语义化
  - **P2**：裸色值、内联样式、路径写死、重复代码、外部依赖、命名一致
  - **P3**：调试残留、死代码、命名拼写
- **横向溢出专项**：附 grep 命令与六项核对（对应真实事故 `article{width:1170px}`）。
- 报告格式沿用 frontend-code-review 的"发现的问题 / 未验证项 / 小结"结构。

**3. `references/icons.md` + `assets/icon-fallback.md` — Iconify 免安装图标**
- **不装 npm、不跑 CLI、不依赖任何外部服务**：用 `https://api.iconify.design/<prefix>.json?icons=a,b,c`
  一次 HTTP 批量取 SVG path，内联进模板。
- 实测可用的常用图标已预置到 `assets/icon-fallback.md`（menu/search/arrow-right/check/phone/mail/map-pin/chevron-down）。
- 硬性规则：`currentColor`、装饰图标 `aria-hidden`、图标按钮 `aria-label`、同页风格统一、
  禁外链 CDN、**绝不编造 SVG path**。
- 推荐集合与适用场景（lucide 默认 / heroicons / tabler / mdi / ph）+ 20 个高频图标速查。

**4. `design-dna.md` 新增第 8.5 节「反教科书式代码」**
- 11 条禁用写法对照表：`transition:all`、`!important` 滥用、随手值、布局属性动画、
  无语义类名、廉价阴影、圆角无层次、写死宽度、断点堆砌、clear div、裸色值。
- 必须有的五项：完整交互状态、focus-visible 不靠 outline:none、`min-width:0`、图片 aspect-ratio、长文本兜底。
- "像人写的 CSS"标准：有层次、有取舍、有节奏，**不是每个区块都"标题+三张卡"**。

### Changed
- `SKILL.md` Step 1 新增第 7 项「文案与素材来源」：卖点/数据/联系方式，明确"没有就说没有，绝不编造"。
- `SKILL.md` Step 5 新增 **5.3 文案规则**、**5.4 图标规则**（原 5.3 顺延为 5.5）。
- `SKILL.md` Step 6 自检新增**文案自检**与**代码质量自检**两个区块。
- `SKILL.md` 参考文件索引新增 6 个条目；新增「存量诊断模式」章节（只诊断不改、不建备份）。
- `third-party-license.md` 补充 copy/ 与图标数据来源署名。

### Added（evals，9 → 13）
- **#10 首页文案去AI味**：验证具体化标题、动词按钮、无编造数字。
- **#11 图标采用Iconify内联SVG**：验证内联而非 CDN/字体、currentColor、aria 规则。
- **#12 代码质量与防教科书式CSS**：验证无 transition:all、状态齐全、min-width:0、模块形态有差异。
- **#13 存量模板只诊断不改动**：验证不修改文件、不建备份、分级报告、结尾询问。

### 兼容性影响
- 无破坏性变更，工作流七步结构不变；新增内容以「参考文件 + 自检项」形式接入。
- **文案要求变严**：不含真实数据的站会看到 `[待填：xx]` 占位——这是有意的，避免交付编造内容。
- **图标方案零依赖**：不需要安装任何工具，联网时取 Iconify，离线时用预置表。

### 验收自查
- [x] 新增 4 份文档 + 1 份图标兜底表 + 3 份 copy 参考料，均在 SKILL.md 索引中可查
- [x] Iconify API 实测 8 个常用图标全部可取
- [x] `evals.json` 语法有效，13 用例，每例含备份/只诊断断言
- [x] 版本号同步：`SKILL.md` ↔ `evals/evals.json`，均为 1.5.0
- [x] MIT 素材署名保留（LICENSE 文件随 copy/ 一同分发）

## [1.4.0] - 2026-12-06

**作者：智弦智创** · 基于真实项目实战复盘的能力升级（MINOR）。
依据：一次完整的 NavStellar 外贸 SaaS 站首页改造会话（221 条消息 / 71 次工具调用）暴露的两个真实故障。

### 实战暴露的问题

| # | 现象 | 根因 |
|---|---|---|
| 1 | 首轮"改版"交付后用户评价"和以前没啥区别，只是换了色系和图标" | Step 5 原文要求"照配方改设计，**标签结构不动**"，把"改版"误导成"换皮"；Step 1 没有"改版深度"澄清项 |
| 2 | 交付后**整页横向溢出**，大量卡片被撑到 1170px | 整份重写 `main.css` 时，丢失了旧 `home.css` 对 `common.css` 全局 `article{width:1170px}` 的防御性覆盖；同时丢了 Swiper 3 的容器布局规则 |
| 3 | 同一首页重写 3 轮（Mercury→结构重做→Supabase），每轮全量重写 650~700 行 CSS | 风格确认点被跳过（自选 Mercury 直接开工）；已存在文件被整份重写，违反原有规则 |
| 4 | 静态自检（裸色值、标签配对）全绿，但页面实际崩了 | 静态检查**查不出渲染问题**，Step 6 原有的"无横向滚动"项实际无法在静态层验证 |

### Added（新增能力）

**1. Step 1 新增「改版深度」必问项（三档）**
- **A 视觉换肤**：结构与标签不动，只换 tokens+CSS
- **B 模块重组**：保留数据与标签，重做模块形态/布局骨架/顺序
- **C 信息架构重做**：新增/删除/合并模块，重排叙事顺序
- 明确要求：**必须告知用户"A 档≠改版，只是换皮"**；严禁不告知就自行降级为 A；默认推荐 B/C。
- 附带：若项目已有上轮改造痕迹，读出并告知"当前是 X 风格"，避免重复交付同套视觉。

**2. Step 5 新增 5.2「规则继承清单」（重写样式文件前必做）**
逐项检查并显式处理五项，直接对应本次溢出事故：
| 检查项 | 找什么 |
|---|---|
| 全局元素选择器 | `article{}`、`section{}`、`h1-h6{}`、`img{}` 等裸元素规则（本次 `article{width:1170px}` 即元凶） |
| 防御性覆盖注释 | 搜 `覆盖`/`override`/`避免`（旧 `home.css` 第 23 行正是此规则，漏掉即复活 bug） |
| 第三方组件布局 | Swiper/弹层/轮播/Tab 的容器与包裹层定位规则 |
| `@import` 链 | `common.css` 首行 `@import "style.css"`——首页其实连带加载整套旧样式 |
| 选择器特异性 | 旧规则是单类还是多级嵌套，决定新样式能否靠加载顺序胜出 |

**3. Step 5 新增 5.1「整份重写已存在文件 = 禁用」硬约束**
- 禁止整份重写已存在的 `.css`/`.htm`，除非用户明确说"推翻重来"；
- 只能行级/片段级编辑；整份写入仅限**新建文件**。

**4. Step 6 由"双重自检"升级为「三重自检」**
新增独立的**布局崩溃自检**专项：无横向溢出（全局元素规则/`min-width:0`/长文本/固定宽度元素）、第三方组件可用、
容器宽度自洽、旧样式未复活。并明确写出"静态自检无法发现视觉溢出"这一事实。

**5. Step 3 风格确认点升级为硬闸**
- 必须先把风格方案（风格名+理由+主色/底色+字体+模块结构设想）交用户确认，**同意后才可写文件**；
- 模糊方向（"科技感"）须给 2–3 个差异明显的候选让用户选，禁止自选后直接开工；
- 换风格时**优先保持 HTML 结构与类名不变、只换两张 CSS**，便于回滚、避免结构回归。

**6. Step 7 汇报由五段扩为六段**
新增"改版深度"段（说明本次档位与具体结构变化）；"下一步"段强制加入
**请用户在浏览器核对横向溢出与移动端断点**。

### Changed
- `SKILL.md` 定位/边界同步：Step 5 明确 `page-templates.md` 是"最小可用配方而非布局上限"，
  B/C 档允许重排模块顺序与更换模块形态（标签用法不变）。
- `template-structure.md` 第 5 节汇报模板同步为六段式，示例改为 Supabase 版并带上溢出复核提醒。
- evals 旧用例中"五段式"表述统一改为"六段式"。

### Added（evals，6 → 9）
- **#7 改版深度 B 档结构重组**：验证必须问清档位、A 档只是换皮、交付确有结构变化。
- **#8 重写样式前的规则继承（防横向溢出）**：验证五项规则继承清单与溢出专项自检——直接对应本次事故。
- **#9 风格不满意后的换肤不返工结构**：验证换风格时保留 HTML 结构、只换 CSS，并先给候选再动手。

### 兼容性影响
- 流程由 7 步不变、内部增补；对使用者是**更严格的确认点**：会多问一次"改版深度"，
  并可能多一次风格候选确认——这是为了避免交付"换了颜色的原页面"。
- 已用 v1.3.0 完成的改造不受影响；备份目录仍由该次运行生成，可正常回滚。

### 验收自查
- [x] `SKILL.md` Step 1 含三档改版深度表；Step 3 标注"硬闸"；Step 5 含 5.1/5.2/5.3；Step 6 为三重自检
- [x] 规则继承清单五项齐全，含本次两个真实事故案例
- [x] `evals.json` 语法有效，9 用例，每例含备份断言
- [x] 版本号同步：`SKILL.md` ↔ `evals/evals.json`，均为 1.4.0
- [x] 全库无旧口径残留（交付包/预览页/INSTALL.md 功能性引用）

## [1.3.0] - 2026-12-06

**作者：智弦智创** · **工作流结构变更（MAJOR）**：从"生成独立交付包"改为"项目内原位修改 + 强制备份"。

### Changed（核心：改动模式）

**1. 取消交付包，改为原位修改**
- ❌ 不再生成 `<主题名>-eyoucms-template/` 交付包目录。
- ✅ 直接读写用户 EyouCMS 项目内的 `template/pc/*.htm` 与 `template/pc/skin/css/*.css`。
- 动机：用户实际在自有项目里开发，生成到别处再手工搬回去是多余步骤，且公共文件会散落两处、版本容易不一致。

**2. 新增 Step 4「备份闸门」——写任何文件之前的硬闸**
- 在**项目同级目录**创建 `<项目目录名>_backup_<YYYYMMDD_HHmmss>` 全量备份。
- 位置必须在项目**外部**（放项目内会被一起部署，甚至被当作模板文件加载）。
- 每次运行新建一份、**绝不覆盖**历史备份（保证能回到任意一次改动前）。
- **校验文件数与总体积**，不一致（权限/路径过长/文件占用）立即报错终止，一行代码都不写。
- 备份成功后向用户报告路径与统计，才进入编码。

**3. 新增「改写已存在文件」规则**
- 覆盖前必须先读当前内容；优先**行级/片段级编辑**，整份重写只允许用于新建文件
  （避免无意抹掉用户自己加过的代码）。
- 目标文件与预期结构差异很大（如用户换过主题）时停下确认，不强行覆盖。

**4. 移除 `tokens-preview.html`**
- 不再默认生成设计预览页。设计确认改为：Step 3 在对话里给出 token 表 + 页面结构设想，
  用户口头确认后进入实现。

**5. 移除 `INSTALL.md`，改为对话内五段式汇报（新 Step 7）**
- 改了什么 / 备份位置与回滚 / 待替换清单 / 下一步 / 影响面。
- 原"上传站点"话术全部删除，改为"后台清除缓存 + 前台刷新"。

### Changed（结构）
- 工作流由 6 步扩为 7 步：澄清（新增项目路径确认）→ 风格定位 → 设计系统 → **备份闸门** → 逐页实现 → 双重自检 → 汇报。
- 修复 v1.2.1 中两个步骤都编号为 "Step 5" 的重复问题（现为 Step 5 实现 / Step 6 自检）。
- `template-structure.md` 第 4/5 节重写：交付物结构 → 改动模式 + 汇报模板；标题改为"项目内改动规范"。
- `SKILL.md` 定位改为"四条底线"，首条即"先备份再动手"；触发与边界新增"绝不跳过备份""只改本地项目文件"。
- 全库清除"交付包 / INSTALL.md / tokens-preview.html / 上传到站点"旧口径（保留"不再生成"的否定表述）。

### Changed（evals）
- 6 个用例全部同步：原"交付包结构"断言改为"直接在项目内写入，未另建交付包目录"；
  "INSTALL.md 列待替换清单"改为"改动汇报中列待替换清单"。
- **每个用例新增 2 条备份断言**（共 12 条）：改动前已建同级时间戳备份并校验；未生成交付包/预览页/INSTALL.md。

### 兼容性影响
- ⚠️ **使用方式变了**：本技能现在会**直接写入用户项目**。请确认运行前项目路径正确，
  并注意每次运行都会在项目同级新增一个备份目录（可用后自行清理旧备份）。
- 若仍需要"打包带走"的交付物（如给客户交付源码），明确对技能说"打包成独立目录"，
  会按 `template-structure.md` 第 6 节的高阶场景处理。
- 已用旧版生成的交付包无需处理，可继续按原方式部署。

### 验收自查
- [x] `SKILL.md` 七步流程完整，Step 4 备份闸门为独立硬闸
- [x] 全库 grep：无"交付包 INSTALL.md"等旧口径的功能性引用（排除 CHANGELOG 记录）
- [x] `template-structure.md` 含备份命名规则、校验方法、五段式汇报模板
- [x] `evals.json` 语法有效，6 用例各含备份断言
- [x] 版本号同步：`SKILL.md` ↔ `evals/evals.json`，均为 1.3.0

## [1.2.1] - 2026-12-06

**作者：智弦智创** · 修正 v1.2.0 遗留的"会真正失效"的模板写法（PATCH）。

> v1.2.0 把标签层对齐了官方文档，但 `page-templates.md` 的页面配方里仍残留若干**实测不生效**的写法。
> 本版逐处重写，确保照配方抄出来的模板能真跑通。

### Fixed（失效写法全部重写）

| 位置 | 原写法（不生效） | 改为 |
|---|---|---|
| 第 5 节列表页 / 第 6 节详情页 | `{eyou:position symbol=' &gt; ' /}` | `{eyou:position style='crumb' /}`（官方仅 `style`，分隔符交给 CSS） |
| 第 8 节搜索页 | `{eyou:list pagesize='10' ... empty='没有找到...'}` | `list` 去掉 `empty`，空态用 `{eyou:if}`／`{eyou:empty}` |
| 第 10 节 Tag 云 | `{eyou:tags getall='1' row='50'}` | `{eyou:tags getall='1' loop='50'}`（官方条数属性是 `loop`） |
| 第 10 节 lists_tags | `{eyou:relevarticle}…\n…`（字面 `\n` 残留） | `{eyou:artlist keyword='标签词'}` 正常换行 |
| 第 6 节相关阅读 | `{eyou:relevarticle keyword='...'}` | 去掉非官方 `keyword` 属性，只留 `row`/`titlelen` |
| 第 7 节单页 | `{eyou:type typeid='...' addtable='single_content'}` | `{eyou:arcview aid='单页文档id'}`（官方 `type` 无 `addtable`） |
| 第 8 节 / 第 11 节 | `{eyou:hotwords ...}`（笔误） | `{eyou:hotkeywords ...}` |

### Changed（同步修正的说明文字）
- 第 5 节要点重写：明确 `list` 官方仅 8 属性、**无 `empty`/`flag`/`thumb`/`mod`/`key`/`typeid`**，
  空态改用 `{eyou:empty}`/`{eyou:notempty}`，隔行样式改用 CSS `:nth-child()`。
- 第 6 节要点：明确 **`beafter` 无 `empty` 属性**（旧文写"两种写法都有效"是错的），
  并补"`arcclick` 不可入循环"（会批量刷点击数）。
- 第 11 节由"手册之外"改为"速查表 + 手册索引"，每行增加对应手册文件名，消除"哪些有手册"的歧义。
- `SKILL.md` Step 5 自检新增：禁用 prenext/tagarclist 与已废止属性
  （list 的 flag/empty/thumb/mod、position 的 symbol、type 的 addtable、tags 的 row）。

### 兼容性影响
- 纯修正，无结构变更。v1.2.0 的标签手册与索引不受影响。
- **历史交付复核清单**（若你的旧模板含以下写法，请按新版重写）：
  1. `position` 带 `symbol` / `typeid`
  2. `list` 带 `empty` / `flag` / `thumb` / `mod` / `key` / `typeid`
  3. `tags` 用 `row`
  4. `type` 用 `addtable`
  5. `prenext`（应为 `beafter` + `{eyou:else /}`）
  6. `tagarclist`（应为 `relevarticle` 或 `artlist`+`keyword`）
  7. `hotwords`（应为 `hotkeywords`）
  8. `{include file="header" /}`（应为 `{eyou:include file="header.htm" /}`）

### 验收自查
- [x] 全目录扫描：`position symbol` / `list empty|flag|thumb|mod|key|typeid` / `tags row` /
      `type addtable` / `beafter empty` / `hotwords` 笔误 / 字面 `\n` 全部 0 命中
      （仅保留"明确说明不得使用"的对比文字）
- [x] `relevarticle` 不再携带非官方 `keyword` 属性
- [x] 版本号同步：`SKILL.md` ↔ `evals/evals.json`，均为 1.2.1

## [1.2.0] - 2026-12-06

**作者：智弦智创** · 本版为**标签层全面对齐官方文档**的重大修订（规范层重写），工作流六步结构不变。

> 对齐依据：易优官方在线文档《模板标签》 https://www.eyoucms.com/doc/label/ （79 篇，2026-12 核对）
> 与方法实测手册《模板标签手册.md》（4622 行）双向比对。

### Fixed（严重错误修正）

**1. 删除了官方不存在的 2 个标签**
- `prenext`（上一篇/下一篇）：官方全文 0 命中，主标签为 **`beafter`**。
  且官方 `beafter` **没有 `empty` 属性**，空态必须用 `{eyou:else /}`——旧手册写的 `empty='没有了'` 不生效。
- `tagarclist`（按 Tag 取文档）：官方全文 0 命中，`tagsartlist` 亦不存在。
  "相关阅读"改用 `{eyou:relevarticle}` 或 `artlist` + `keyword`。

**2. 标签名统一为官方主名（原写法为别名或被误当主名）**
| 旧（技能） | 新（官方主名） |
|---|---|
| `arclist` | **`artlist`** |
| `channel` | **`models`** （官方：`用channel也可以正常输出`） |
| `channelartlist` | **`modelsartlist`**（官方：`使用channelartlist也可以正常输出`） |
| `tag` | **`tags`** |

**3. `include` 语法方向性错误（原手册把对的说成错的）**
- 旧说法："不是 {eyou:include}，就写 {include file="..." /}，不带 .htm 后缀"
- 官方实际：**`{eyou:include file="header.htm" /}`**，**带 `eyou:` 前缀、file 值带 `.htm`**
- 已同步修正 `include.md`、`SKILL.md` Step 5 自检项、`template-structure.md` 第 2 节。

**4. 清除全部自造属性**
| 标签 | 删除的编造属性 | 官方实际 |
|---|---|---|
| `list` | `typeid`/`notypeid`/`modelid`/`channelid`/`flag`/`noflag`/`keyword`/`empty`/`thumb`/`key`/`mod`（11 个） | **仅 8 个**：titlelen/infolen/loop/addfields/idlist/idrange/orderby/pagesize |
| `models` | `notypeid`/`modelid`/`channelid`/`empty`/`id`/`key`/`mod` | 仅 8 个，且 `type` 补全 5 值（含 `sonself`/`first`） |
| `modelsartlist` | `modelid`/`currentclass`/`empty`/`key` | 仅 6 个；`type` 为 4 值（**无** `first`） |
| `position` | `symbol`/`typeid` | **仅 `style` 一个** |
| `type` | `dirname`/`addtable`/`type='parent'` | `type` 仅 `self`/`top` |
| `tags` | `row`/`empty`/`modelid`/`id`/`key`/`mod` | 条数属性是 `loop`，**无 `row`** |
| `artlist` | `orderway`→`ordermode`、`bodylen`→`infolen`、删 `key` | 补全 `arcrank`、`aid`、`tagid` |
| `pagelist` | — | 补 `listitem` 的 `dots` 值 |
| `global` | 删除"用 eyou_site_config_get 核实"（工具不存在） | 官方 6 个变量 |

### Added（新增 16 份官方标签手册）

标签手册从 **14 份（含 2 份虚构）扩充到 30 份**，全部逐项对齐官方属性表：

- 逻辑控制：`assign`、`if`（含 else/elseif）、`empty`/`notempty`、`compare`/`range`/`eq`、`volist`/`foreach`/`for`
- 列表增强：`screening`（文档筛选）
- 页面组件：`navigation`（导航菜单）、`links`（友情链接）、`static`（静态资源引入）、`adv`/`ad`（广告）
- 内容增强：`relevarticle`（相关文档）、`attribute`（商品参数）、`searchform`、`hotkeywords`、`arcclick`、`guestbookform`、`functions`（常用函数）

### Changed（结构调整）
- `_index.md` 重写为**官方 79 篇完整目录**，分 5 大类（全局 39 / 列表 6 / 内容 20 / 可视化 11 / 多语言 3），
  逐条标注"✅ 有手册"或"⛔ 不收录 + 原因"，并说明收录策略与安全红线。
- `page-templates.md`：全文标签名批量对齐官方主名（含文档说明文字），第 12 节硬规则由 9 条扩为 12 条并重写，
  修复 include 自相矛盾表述，新增"官方不存在标签"与"arcclick 不可入循环"两条红线。
- `SKILL.md` Step 5 规范自检：新增"标签名用官方主名""未使用 prenext/tagarclist"两项检查。

### 收录边界（明确不收录）
- **安全风险类**：`SQL 数据查询`、`php标签`——模板内执行代码有注入风险，一律不生成。
- **会员/商城/插件类**：user、memberlist、collect、comment、articlepay 等——超出"网站 UI 模板"范围。
- **可视化模板 11 个 ui 标签**：本技能明确不做 uiset.txt。
- **多语言 3 个标签**：交付前需确认单语言站点。

### 兼容性影响
- **⚠️ 已交付旧模板需复核**：若历史交付中出现过 `prenext`（空态失效）、`tagarclist`（无输出）、
  `list` 携带 `flag/empty/thumb`（无效）、`position symbol`（无效）或 `{include file="header" /}`，
  建议按新版重写这些片段。
- 标签名改用官方主名后，`artlist`/`models`/`modelsartlist`/`tags` 与旧别名在引擎层均兼容，
  已上线的旧主题不必紧急改；但**新交付一律用官方主名**。

### 验收自查
- [x] 全目录 grep：无 `eyou:channelartlist` / `eyou:channel ` / `eyou:arclist` / `eyou:prenext` / `eyou:tagarclist` 功能性引用
- [x] `{include ` 仅存于"这是错误写法"的对比说明中
- [x] 标签手册 30 份，每份属性表与官方文档逐项核对
- [x] `_index.md` 覆盖官方 79 篇，每篇有收录状态标注
- [x] 版本号两处同步：`SKILL.md` frontmatter ↔ `evals/evals.json`，均为 1.2.0

## [1.1.0] - 2026-12-06

**作者：智弦智创** · 本版为"彻底零外部工具依赖"质量升级，工作流六步结构不变。

### Removed（移除）
- **全部外部工具调用依赖**（本技能今后可在任何环境独立运行，不要求安装任何第三方服务端）：
  - `references/eyou-tags/_index.md`：删除 `eyou://tags/{标签名}` 资源 URI 与 `eyou_template_tag_help` 工具调用，
    改为直接指向本地手册文件 `references/eyou-tags/<标签名>.md`；删除 `eyou_template_write` / `eyou_template_restore`
    （与"只交付离线包、不直写线上文件"的定位冲突）。
  - `references/eyou-tags/arclist.md`：常见坑中"先调 `eyou_arctype_list` 查 typeid"改为离线口径（向用户索取，拿不到写 `'0'`）。
  - `SKILL.md` 触发与边界：删除"接入外部工具时可辅助查询栏目 id/模型"整段，替换为"纯离线技能"声明。
- `references/style-index.md` 第 3 行"每个目录另附 README.md"（styles/ 下实际只有 DESIGN.md，属幽灵指引）。

### Changed（改进）
- **`references/style-index.md` 重写**（修复"选风格成功率"的核心债）：
  - 补齐 24 条原本空白的风格摘要与主色/底色（kraken、lamborghini、lovable、mastercard、nike、nvidia、
    ollama、opencode.ai、pinterest、playstation、posthog、raycast、renault、replicate、resend、revolut、
    runwayml、sanity、spotify、starbucks、tesla、theverge 等），全部取自各自 DESIGN.md 正文，未虚构。
  - 修复 `nike` 行表格单元格错位；`playstation`、`revolut`、`sentry` 等缺失底色一并补全。
  - **新增「别名」列**：上游目录名存在规避商标的错拼（slack 目录写 Slacc、shopify 写 Shopifi、
    stripe 写 Stripi、spacex 写 Spasex、supabase 写 Supabaze、superhuman 写 Superhumon、sentry 写 Sentri），
    用户说真实品牌名时现在可直接定位目录。
  - 表头增加用法说明：真实品牌名查别名列、描述调性看摘要、浅色主色值代表深色画布上的反白元素。
- **`SKILL.md` 触发描述收窄**：原"即使用户只说'帮我做个网站页面'也应触发"过于宽泛，易吞掉非 CMS 前端需求；
  改为限定在 EyouCMS/易优语境下触发，明确"未提及 CMS 的通用页面美化需求不触发"。
- **typeid 口径全库统一**：`_index.md`、`arclist.md`、`page-templates.md` 与 SKILL.md 一致为
  "优先向用户索取 → 拿不到写 `typeid='0'` → INSTALL.md 列待替换清单 → 禁止编造"，消除移除外部工具后"先查 id"的死路。
- `evals/evals.json`：`skill_version` 同步 1.1.0；新增 3 个用例（见下）。

### Added（新增）
- evals 用例 4「tag聚合页设计」：覆盖此前完全未测的 Tag 页（tag/tagarclist）+ 深色画布（raycast）。
- evals 用例 5「未收录品牌风格降级推荐」：覆盖"蔚来/NIO 未收录 → 推荐替代风格"分支，验证不虚构设计规范。
- evals 用例 6「深色科技感首页」：覆盖暗色 token 映射、对比度、焦点样式与 reduced-motion 保留。

### 兼容性影响
- **无破坏性变更**：六步工作流、目录结构、交付物形态、evals 1–3 的断言全部保持原样。
- 已使用 v1.0.0 产出的模板无需返工；本版只影响"选风格准确度""触发边界"和"是否依赖外部工具"。
- 未安装第三方服务端的环境此前可能卡在"先查真实 typeid"这一步，本版彻底消除该阻塞。

### 验收自查
- [x] 全库 grep 无 `eyou_arctype_list` / `eyou_template_write` / `eyou://` 等外部工具标识，无相关服务端名词残留
- [x] `style-index.md` 84 行无一空摘要、无 `-` 占位、无表格错位
- [x] 版本号三处同步：`SKILL.md` frontmatter ↔ `evals/evals.json` ↔ 本文件，均为 1.1.0
- [x] evals.json JSON 语法有效，用例 1–6 闭包完整

## [1.0.0] - 2026-12-06

### Added
- 首个版本发布。
- 三层融合架构：风格定位层（design-style 84 套品牌设计系统全量打包，MIT 署名保留）+
  设计系统层（ui-new 方法论提炼为 design-dna.md 与 assets/tokens-template.css）+
  EyouCMS 规范层（15 份源码核实的标签手册打包为 references/eyou-tags/）。
- `references/page-templates.md`：页面类型 → 模板文件 → 标签选型总览，含 header/footer/首页/
  列表/详情/单页/搜索/留言/Tag 九类标准配方，及手册之外的官方核实补充标签速查（searchform、
  guestbookform、$eyou.field.*、arcclick、hotwords、notempty/if/eq/else/assign/volist 等）。
- `references/template-structure.md`：EyouCMS 主题目录结构（官方文档核实）、文件命名硬规则、
  离线交付物结构、INSTALL.md 模板、兼容降级注意。
- 工作流六步：澄清需求 → 风格定位 → 设计系统（风格确认点）→ 逐页实现 → 双重自检（视觉+规范）→
  离线交付。按用户指令逐页产出，不默认铺全站。
- evals：3 个测试用例（Linear 风格首页 / Stripe 风格列表+详情 / Notion 风格单页改版），
  断言分"规范断言（脚本核对）+ 审美断言（人工评审）"。
