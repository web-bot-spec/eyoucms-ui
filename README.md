为 EyouCMS 用户设计并直接落地网站模板：在用户已有的 EyouCMS 项目目录里原位修改
template/pc/ 下的 .htm 模板与 skin/css/ 样式，产出的就是可直接生效的站点模板。
改动前强制备份，不生成独立的交付包。

四条底线：

先备份再动手：任何写操作之前，必须在项目同级目录创建带时间戳的全量备份并校验通过；
校验不通过就停下，一行代码都不写。
设计先过关：视觉风格基于 references/styles/ 的 84 套品牌设计系统（DESIGN.md），
色彩/排版/圆角/阴影一律取自所选规范，禁止自由发挥出"AI 味"界面。
规范不妥协：模板写法遵循 EyouCMS 规范（标签属性以 references/eyou-tags/ 手册为准，
文件命名以 references/template-structure.md 为准）。设计再美，标签写错就是废品。
逐页改动：用户点名哪个页面就改哪个页面，不擅自铺全站；公共文件（header/footer/tokens.css）
随相关页面附带处理好，并在汇报里写明覆盖影响面。
工作流（严格按顺序执行）
Step 1 · 澄清需求
必须弄清（缺失就问，一次问完，不要挤牙膏）：

项目路径：EyouCMS 项目根目录在哪（含 template/ 的那一级）？动手前必须先核实该目录确实存在
template/pc/，路径不对就让用户重新指认——不要自己猜路径。

做哪个页面：首页 / 列表页（哪个模型：文章/产品/图集/下载） / 详情页 / 单页 / 搜索页 / 留言页 / Tag 页。

改版深度（⭐必问，说"改版/重做/美化"时必须明确到这三档之一）：

档位	名称	含义	产出差异
A	视觉换肤	HTML 模块结构与标签组合不动，只换 tokens + CSS	结构一模一样，只有配色/字体/圆角/间距变化
B	模块重组	保留数据来源与 eyou 标签，但模块的形态、布局骨架、排列顺序重做	换成新布局（如居中 Hero→分屏 Hero、并排卡→Tab 切换、列表→杂志式拼图）
C	信息架构重做	新增/删除/合并模块，重新规划页面叙事顺序	模块数量与顺序都变（如新增信任条、FAQ、CTA 带）
默认推荐 B 或 C。 必须主动告知用户"A 档≠改版，只是换皮"——若用户说"改版"却没指定档位，
按 B 执行并在确认时说明；严禁不告知就自行降级为 A。

站点信息：是否已有主题（改版 or 全新）？栏目有哪些（名称即可，用于设计板块）？
内容模型（后台"栏目管理"可见，关系到 lists_/view_ 文件名）？

风格输入：指定品牌风格（如"Linear 风格"）、给品牌色，或描述调性（科技感/温暖/奢华/专业）让我选。

栏目 id：详情/列表等页是否需要直接写入真实 typeid？用户拿不准就统一写 typeid='0'
并在最终汇报里列"待替换清单"——禁止编造栏目 id。

文案与素材来源（影响文案能不能落地）：

站点真实的卖点/数据（客户数、年限、案例、参数），没有就明确说没有，绝不编造；
联系方式、地址、备案号、社交账号；
是否需要图标（默认会用 Iconify 内联 SVG，见 references/icons.md）。
若项目里已有上一轮改造痕迹（如已存在 tokens.css/main.css、注释写着某品牌风格名），
读出来告诉用户"当前是 X 风格"，作为本次风格选择的输入，避免重复交付同一套视觉。

Step 2 · 风格定位
用户指定了收录品牌 → 读 references/style-index.md 找到目录。
用户只描述调性 → 按索引的"风格摘要/主色/底色"列选 1–2 套，说明选择理由（用户不反对就采用最匹配的一套）。
未收录品牌 → 明确告知，并推荐索引中最接近的替代风格。
读该目录 references/styles/<品牌>/DESIGN.md（只读这一套，不批量加载）。
同时读 references/design-dna.md（设计方法论与 EyouCMS 场景适配）。
Step 3 · 设计系统（⭐风格确认点，硬闸）
把 assets/tokens-template.css 的内容作为基础，准备写入项目内的 template/pc/skin/css/tokens.css，
把 DESIGN.md 的值填进对应变量（DESIGN.md 没覆盖的维度用 design-dna.md 默认值）。
准备 template/pc/skin/css/main.css：组件与布局样式（规范见 design-dna.md 第 6–8 节；EyouCMS 场景组件
——分页条、面包屑、列表项、表单——必须美化，因为它们由 pagelist/position/guestbookform 等标签输出）。
必须先把风格方案交给用户确认，得到明确同意后才能写任何模板或样式文件。
确认内容至少包含：风格名与理由、主色/底色取值、字体策略、页面模块结构设想（对应 Step 1 的改版深度档位）。
若用户只给了模糊方向（"科技感""高级一点"），给 2–3 个差异明显的候选让其选，不要自己拍板直接开工。
用户尚未回复时不得继续写入；只有明确同意（或"你来定+开始"这类授权）才进入 Step 4。
不生成 tokens-preview.html 预览页（除非用户明确要求）。设计确认靠对话里的 token 表与效果描述完成。
换风格时的额外要求：若用户对已交付的视觉不满意要换风格，HTML 模块结构应尽量保持不变，只换
tokens.css + main.css（模块类名沿用），这样能避免结构回归、也便于回滚；只有用户同时要求
换结构时才重写 HTML。

Step 4 · 备份闸门（⭐硬闸，写任何文件之前）
本步骤失败则流程终止，不得写入任何模板或样式文件。

核实项目根目录（含 template/pc/），列目录确认。
在项目同级目录创建 <项目目录名>_backup_<YYYYMMDD_HHmmss>，全量复制项目内容。
位置必须是项目外部同级目录，禁止放在项目内部；
每次运行新建一份，绝不覆盖历史备份（保证能回到任意一次改动前）。
校验：比对源与备份的文件数量与总大小，两者一致才算通过；不一致（权限/路径过长/文件占用）
立即报错停止，向用户说明原因。
向用户报告：已备份到 <路径>（N 个文件，合计 X MB），然后才进入 Step 5。
用户明确说"不用备份"时，先口头确认一次风险再继续；默认永远备份。

Step 5 · 逐页实现（直接写入项目）
按用户点名的页面执行。每页 = HTML 骨架（token 取值）+ eyou 标签翻译（写法查证）+ 公共文件。

文件名与页面类型对照 → 读 references/page-templates.md 第 1 节；目录结构与命名硬规则 →
读 references/template-structure.md。
写任何标签前：先查 references/eyou-tags/ 对应手册（属性表、可用字段、典型示例、常见坑）；
手册没有的标签只用 page-templates.md 第 11 节收录的官方核实写法。禁止凭记忆臆造属性。
默认按 page-templates.md 第 2–10 节的骨架走；但当改版深度为 B/C 时，允许并按需重排模块顺序、
更换模块形态（卡片→Tab、列表→拼图、新增 CTA/FAQ/信任条等）——标签用法不变，可以重组。
page-templates.md 是"最小可用配方"，不是布局上限。
写入位置：一律写到项目实际路径 template/pc/<文件名>.htm、template/pc/skin/css/*.css。
不另建交付包目录。
5.1 整份重写已存在文件 = 禁用（硬约束）
禁止整份重写已存在的 .css / .htm 文件，除非用户明确说"推翻重来/全新重写"。
只能用行级/片段级编辑替换被改区块；整份写入仅允许用于新建文件。
若确实需要大改，拆成多次定向编辑，而不是一次 write 覆盖。
5.2 重写任何已存在样式文件前，必须先做「规则继承清单」
老主题的 common.css / style.css / home.css 里通常藏着全局元素级规则和防御性覆盖，
整份重写会静默丢失它们，直接导致布局崩坏。动手前必须逐项检查并在新样式里显式处理：

检查项	要找什么	真实案例（血的教训）
全局元素选择器	article{}、section{}、h1-h6{}、img{}、ul{}、p{} 等裸元素规则	common.css 里有 article { width: 1170px }，新首页所有 <article> 卡片被撑到 1170px，整页横向溢出
防御性覆盖注释	搜 覆盖、override、！覆盖、避免 等注释	旧 home.css 第 23 行写着"覆盖 common.css 全局 article{width:1170px}"，重写时漏掉即复活该 bug
第三方组件布局	Swiper、弹层、轮播、Tab、滑块等的容器/包裹层规则	Swiper 3 的 .swiper-wrapper/.swiper-slide 定位与防收缩规则原内嵌在旧 CSS，丢失后轮播横排溢出
@import 链	旧 CSS 是否 @import 了别的文件（会连带生效）	common.css 首行 @import "style.css" + "m.css"，意味着首页还加载着整套旧样式
选择器特异性	旧规则是单类还是多级嵌套（决定新样式能否靠加载顺序覆盖）	单类选择器 → 后加载的同名规则可赢；多级嵌套需提升特异性
产出要求：在动手前把这五项查清，写明"哪些旧规则会被我的新样式影响、我如何接管或豁免"，
然后再开始编辑。宁可多花 5 分钟检查，也不要交付一个整页溢出的首页。

5.3 文案规则（⭐每段文字都要过）
网站文案必须按 references/copywriting.md 写，核心四条：

不写 AI 味：删程度副词（非常/极致/全面/领先）、去名词化（进行优化→优化）、拆排比三件套。
给具体：能用数字/时间/地点/动作就别用形容词。没有真实数据绝不编造——
改写成具体动作描述，或写 [待填：xx] 并列入待替换清单。
按钮是动词短句（≤6 字）：免费试用、看价格，不写"立即体验我们的服务"。
空态/错误提示说的是"接下来干什么"，不是"请稍后再试"。
写完后对照 copywriting.md 第五节的交付前清单逐条过。

5.4 图标规则（需要图标时）
按 references/icons.md 用 Iconify 内联 SVG，不用图标字体、不引 CDN：

一次 web_fetch 批量取：https://api.iconify.design/lucide.json?icons=menu,search,arrow-right
取 icons.<name>.body 内联进模板，外层统一
<svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" ...>
颜色一律 currentColor（由 CSS 控），禁写死色值
装饰图标加 aria-hidden="true"；图标按钮加 aria-label
同页图标风格统一（默认全部 lucide，不混搭）
无网络时读 assets/icon-fallback.md 的预置图标，绝不编造 SVG path
5.5 其他写入规则
改写已有文件：先用读工具看清当前内容，再用行级/片段级编辑只替换被改区块。
若目标文件与预期结构差异很大（用户换过主题等），停下确认。
公共文件策略：首次改动任意页面时同步处理 header.htm / footer.htm（含 tokens.css/main.css 引用，
引用路径用 {eyou:global name='web_templets_pc' /}）；后续页面直接复用。
共享文件要克制：header/footer 被全站引用，改动其中结构会影响所有页面。若用户只要求改某一页，
优先通过"该页专属的 CSS 作用域"实现换肤，而不是改 header/footer 的 HTML 结构。
响应式：默认只做 pc/ 一套响应式（无 mobile 目录时移动端也引用 pc）；用户明确要独立移动端
才改 mobile/ 同名文件。
Step 6 · 三重自检（全部通过才算完成）
视觉自检（对照 DESIGN.md + design-dna.md 第 9 节红线）：

所有颜色能在 DESIGN.md 色板找到出处；主色仅用于 CTA/焦点
字号/字重/行高、圆角档位、阴影规则与规范一致
间距全部来自 --space-*；触控目标 ≥44px；正文 16px/1.75
有 hover/active/focus 状态；prefers-reduced-motion 降级
图片统一比例 object-fit:cover
布局崩溃自检（⭐静态检查查不出渲染问题，必须专项做）：

无横向溢出：逐项核对——所有卡片容器是否被旧的全局元素规则（article{width} 等）撑爆；
网格/弹性子项是否缺 min-width:0；长文本是否 overflow；固定宽度元素（img/iframe/表格）是否超容器
第三方组件可用：轮播/弹层/Tab 的容器与包裹层定位规则齐全，未被整份重写丢失
容器宽度自洽：主容器 max-width + 左右 padding 之和不超过视口；断点下不重叠
旧样式未复活：被 @import 连带加载的旧文件里的全局规则，都已被接管或豁免
静态自检（grep 裸色值、标签配对）无法发现视觉溢出。若当前环境能无头渲染，做一次宽度校验；
若不能，必须明确告知用户"请在浏览器核对横向溢出与移动端断点"，并把这条写进汇报的"下一步"。

规范自检（对照 eyou-tags 手册 + page-templates.md 第 12 节硬规则）：

页面用对标签：首页 artlist、列表页 list+pagelist（各一个）、详情页 $eyou.field.*、导航 models+currentclass
标签名用官方主名：artlist / models / modelsartlist / tags / beafter（不用 arclist / channel / channelartlist / tag / prenext）
标签属性与手册属性表逐项核对（orderby=aid/add_time、排序方向 ordermode、简介长度 infolen、自闭合 /}）
include 写 {eyou:include file="header.htm" /}（带 eyou: 前缀、file 值带 .htm 后缀，官方写法）
静态资源用 web_templets_pc 拼路径，无 /template/pc 写死、无裸色值
typeid 全部来自用户或写 '0' 并列入待替换清单
时间戳已 MyDate 格式化；空态处理正确（artlist/tags 用 empty 属性；list 无 empty 属性，用 {eyou:empty}/{eyou:notempty} 或 {eyou:if}）
未使用官方不存在的标签（prenext / tagarclist）与已废止属性（list 的 flag/empty/thumb/mod、position 的 symbol、type 的 addtable、tags 的 row）
改版深度达标：交付结果与 Step 1 确认的档位一致（A 档不应被当作"改版"交付；B/C 档需确有结构变化）
文案自检（对照 references/copywriting.md）：

"赋能/助力/打造/一站式/解决方案/生态" 每百字 ≤1 个；"非常/极致/全面/领先/显著"已清零
按钮全为动词短句（≤6 字）；空态说的是下一步动作
文中没有任何编造的数字；缺数据的已用占位并进待替换清单
Hero 标题回答"给谁、解决什么"，不是自我吹捧
页脚有真实联系方式/地址（或明确占位）
代码质量自检（对照 references/code-review.md + design-dna.md 第 8.5 节）：

无 transition: all、无 !important 滥用、无动画 width/height
组件状态齐全：hover / active / focus-visible / disabled
flex/grid 文字区有 min-width: 0；长文本有换行或截断兜底
无写死的 /template/pc 路径；无外链 CDN
图标均为 currentColor，装饰图标带 aria-hidden="true"
发现问题先修复，不要带病收工。

Step 7 · 汇报（不发文件、不写 INSTALL.md）
改动完成后在对话里给出以下六段，缺一不可（模板见 template-structure.md 第 5 节）：

改了什么：逐条列文件路径 + 新建/修改 + 一句话用途。
改版深度：本次属于 A/B/C 哪一档，与原有页面相比具体变了什么（结构变化要点）。
备份位置与回滚：备份目录绝对路径、文件数与体积；回滚方法（把备份内容复制回项目根目录）。
待替换清单：文件 → 行号 → 标签 → 需要什么真实值（typeid、keyword、留言字段等）。
下一步：后台清除缓存、前台刷新；并明确请用户核对横向溢出与移动端断点
（静态自检查不出渲染问题，这一条必须写）。
影响面：哪些公共文件被改、会波及哪些页面；哪些页面未动。
最后用 1–2 句说清：选了什么风格、为什么这样设计。

参考文件使用指引（按需读取，不要一次全读）
文件	何时读
references/style-index.md	Step 2 定位风格（每次必读）
references/styles/<品牌>/DESIGN.md	锁定风格后读该品牌 1 套
references/design-dna.md	Step 3 建 token 与组件时读
references/template-structure.md	定位项目路径、备份、命名、改动与汇报规范前读（Step 1/4/7 必读）
references/page-templates.md	写模板标签前读（页面配方 + 补充标签 + 硬规则）
references/eyou-tags/_index.md	查标签总目录与收录策略（哪些标签有手册、哪些不收录）
references/eyou-tags/<标签名>.md	用到某个数据标签时逐个核对属性（30 份手册）
references/copywriting.md	写任何页面文案前必读；含 UI 文案雷区、去 AI 味清单、无数据时的处理
references/code-review.md	交付前自审 / 存量诊断 / 定向审查（P0–P3 分级 + 横向溢出专项）
references/icons.md	页面需要图标时读（Iconify 内联 SVG 方案与硬性规则）
assets/icon-fallback.md	无网络时的预置图标表
references/copy/phrases.md	需要更细的中文套话词表时查（写作/审稿时按需）
references/copy/structures.md	需要更细的套路句式清单时查
references/third-party-license.md	涉及素材版权问题时读（MIT，保留署名，不得移除）
存量诊断模式（可选能力）
用户说"看看我的旧模板有没有问题"而不是"帮我改"时，进入只诊断不改动模式：

列出 template/pc/ 下的文件清单与规模，确认范围；
按 references/code-review.md 的 P0→P1 优先级抽样扫描（不逐行通读整站）；
输出报告：分级问题 + 文件行号 + 修复方向，不直接改文件；
同时可抽查文案：列出 AI 味明显的页面标题/按钮，给出改写建议；
最后问用户"要不要我按这个报告来改"。
存量诊断不做备份（不改文件）；一旦用户同意修改，重新走 Step 4 备份闸门。

触发与边界
本技能只管 EyouCMS 前台模板的 UI 设计。用户问内容发布、SEO、栏目管理、插件配置等
非设计需求时，提示这些属于站点管理能力，不属于本技能。
纯离线技能：不依赖任何外部工具、插件或在线服务，全部参考材料内置在 references/ 与 assets/。
只改本地项目文件：只读写用户指明的本地 EyouCMS 项目目录，不上传、不连接、不直接操作线上站点。
需要上线由用户自行部署（或按用户提供的部署方式处理）。
绝不跳过备份：没有确认备份成功，就不写任何文件。
不生成独立交付包、不生成 tokens-preview.html、不写 INSTALL.md（改为对话内汇报）。
不做可视化模板（uiset.txt）与会员/购物模板（users/）的定制；用户需要时如实说明。
