# EyouCMS 主题目录结构与项目内改动规范

> 来源：EyouCMS 官方文档《模板制作准备工作》（eyoucms.com/doc/mbzz/690.html、eyoucms.com/help/eyoujq/28484.html，
> 2026-12 核对）+ references/eyou-tags/ 手册。写模板前先读本文，按结构放文件，程序才能正确读取。

## 1. 主题目录结构（官方标准）

```
网站根目录/
└── template/                  # 所有模板的根目录
    ├── pc/                    # 电脑端模板（默认主题；官方免费版仅此目录，响应式）
    │   ├── skin/              # 样式、脚本、图片、字体等静态资源
    │   │   ├── css/
    │   │   ├── js/
    │   │   ├── images/
    │   │   └── fonts/
    │   ├── users/             # 会员中心/购物模板（一般无需动）
    │   ├── header.htm         # 共用头部：LOGO、导航、搜索框；所有页面引用
    │   ├── footer.htm         # 共用底部：版权、备案；所有页面引用，含 </body></html>
    │   ├── index.htm          # 首页
    │   ├── left.htm           # 侧栏模板（可选，需要侧栏的页面引用）
    │   ├── index_tags.htm     # Tag 标签主页（可选）
    │   ├── lists_article.htm  # 文章模型列表页
    │   ├── lists_product.htm  # 产品模型列表页
    │   ├── lists_images.htm   # 图集模型列表页
    │   ├── lists_download.htm # 下载模型列表页
    │   ├── lists_media.htm    # 视频模型列表页（视版本）
    │   ├── lists_single.htm   # 单页模型频道页（关于我们等）
    │   ├── lists_search.htm   # 搜索结果页
    │   ├── lists_guestbook.htm# 留言模型列表页
    │   ├── lists_tags.htm     # Tag 文档列表页（可选）
    │   ├── view_article.htm   # 文章模型详情页
    │   ├── view_product.htm   # 产品模型详情页
    │   ├── view_images.htm    # 图集模型详情页
    │   ├── view_download.htm  # 下载模型详情页
    │   ├── view_media.htm     # 视频模型详情页（视版本）
    │   └── uiset.txt          # 仅"可视化模板制作"需要（不做可视化可不带）
    └── mobile/                # 移动端模板（可选！）
```

**关键规则：**
- 目录名小写：`pc`、`mobile`。没有 `mobile` 目录时，电脑和移动端都引用 `pc` 目录模板。
  → 默认策略：做**响应式设计**，只改 `pc/` 一套（clamp() 流式布局 + 断点样式），
  除非用户明确要求单独的移动端模板。
- 模板文件扩展名固定 `.htm`。
- 程序升级**不会覆盖**用户前台模板（官方提示）。

## 2. 文件命名硬规则

| 规则 | 说明 |
|---|---|
| 列表页 = `lists_模型标识.htm` | article / product / images / download / media / single / search / guestbook / tags / special / recruit |
| 详情页 = `view_模型标识.htm` | article / product / images / download / media / special / recruit |
| 自定义变体 = `基础名_后缀.htm` | 如 `lists_article_case.htm`、`view_article_fuwu.htm`；后缀只能字母或数字，不可汉字/特殊符号 |
| 基础名必须保留 | `lists_article.htm` 等是模型兜底模板；变体在后台编辑栏目时从模板下拉里选择关联 |
| 搜索模型变体 | `lists_search_模型ID.htm`（如 lists_search_1.htm 文章模型搜索结果） |
| 通用头部/底部 | 固定叫 `header.htm` / `footer.htm`，放主题目录根；用 `{eyou:include file="header.htm" /}` 引入 |

## 3. 静态资源组织

- 一律放 `skin/` 下：`skin/css/tokens.css`（设计 token）+ `skin/css/main.css`（组件与布局）+ `skin/js/main.js`（可选交互）。
- 模板里引用用 `{eyou:global name='web_templets_pc' /}` 拼主题目录路径：
  `<link rel="stylesheet" href="{eyou:global name='web_templets_pc' /}/skin/css/tokens.css">`
- **禁止**写死 `/template/pc/...` 绝对路径（主题切换后会失效），**禁止**外链不稳定的 CDN 字体（国内加载慢，中文站优先系统字体栈，见 design-dna.md）。

## 4. 改动模式：直接在用户项目内原位修改（⭐核心）

**不再生成独立交付包。** 本技能直接在用户已有的 EyouCMS 项目目录里读写文件。

### 4.1 改动前必做：项目级备份（硬闸）

在写任何代码之前，按以下顺序执行，**任一步失败即停止，不写任何模板文件**：

1. **确认项目根路径**：向用户确认 EyouCMS 项目根目录（含 `template/` 的那一级）。
   先列目录核实 `template/pc/` 存在；路径不对就让用户重新指认，**不要自己猜**。
2. **在项目同级目录创建备份**（不在项目内部，避免被一起部署/误清理）：

   ```
   D:\项目\mysite\              ← 原项目
   D:\项目\mysite_backup_20261206_141530\   ← 备份（同级、带时间戳）
   ```

   命名规则：`<项目目录名>_backup_<YYYYMMDD_HHmmss>`。
   每次运行都新建一份**不覆盖**，保证能回到任意一次改动前的状态。
3. **校验备份**：比对源与备份的文件数量与总大小，写出实际备份路径与统计数字。
   校验不一致 → 报错停止并说明原因（常见：权限不足、路径过长、文件被占用）。
4. **向用户报告**：`已备份到 <路径>（N 个文件，合计 X MB），现在开始改动`，然后才进入编码。

> 用户明确说"不用备份"时，口头确认一次风险后再继续；但**默认永远备份**。

### 4.2 改动目标路径

| 要做的文件 | 在项目中的位置 |
|---|---|
| 首页 / 列表 / 详情 / 单页等模板 | `template/pc/<文件名>.htm` |
| 公共头尾 | `template/pc/header.htm`、`template/pc/footer.htm` |
| 样式 | `template/pc/skin/css/tokens.css`、`main.css` |
| 脚本 | `template/pc/skin/js/main.js`（可选） |
| 移动端独立模板 | `template/mobile/`（仅用户明确要求时） |

### 4.3 改写已存在文件的规则

- **覆盖已有文件前必须先读**，确认当前内容与用户意图一致。
- 优先用**行级/片段级编辑**（只替换被改的区块），不要整份重写——整份重写会无意抹掉用户自己加过的代码。
- 只有**新建文件**才整份写入。
- 若目标文件已被他人改动、或结构与预期差异很大（如用户换过主题），停下来向用户确认，不要强行覆盖。

### 4.4 不产出的东西

- ❌ 不再生成 `<主题名>-eyoucms-template/` 交付包目录。
- ❌ 不再默认生成 `tokens-preview.html` 设计预览页（如用户单独要求，再按需生成到项目外）。
- ❌ 不生成 `INSTALL.md` 安装说明文件；改为**在对话里汇报**改动清单与回滚方法（见第 5 节）。

## 5. 改动完成后必须汇报的内容（替代原 INSTALL.md）

每次改完在对话里给出以下六段，缺一不可：

```markdown
## 1. 改了什么
- template/pc/index.htm（修改）：首页，Supabase 风格
- template/pc/header.htm（未动）
- template/pc/skin/css/tokens.css（重写）：设计 token
- template/pc/skin/css/main.css（重写）：全模块换肤

## 2. 改版深度
- 档位：B（模块重组）
- 结构变化：居中 Hero → 分屏 Hero（左文案右伪浏览器 mockup）；并排双卡 → Tab 切换；
  传统列表 → 杂志式拼图；新增信任数据条与 FAQ 手风琴
- 数据来源与 eyou 标签组合未改（artlist / modelsartlist / type / field）

## 3. 备份位置与回滚
- 备份：D:\项目\mysite_backup_20261206_141530（7092 个文件，合计 123.97 MB）
- 回滚：把备份目录内容复制回项目根目录即可覆盖回改动前状态

## 4. 待替换清单
- template/pc/index.htm 第 12 行：{eyou:artlist typeid='0'} → 改成真实栏目 id
（拿不到真实 id 时才用 '0' 占位，禁止编造）

## 5. 下一步
1. 后台"清除缓存"
2. 前台刷新查看效果
3. ⚠️ 请在浏览器核对：**横向溢出**（拖动横向滚动条看是否出现）、移动端断点、
   Tab/手风琴交互
   （静态自检查不出渲染问题，务必人工过一眼）

## 6. 影响面
- tokens.css / main.css 仅被 index.htm 引用 → 其他页面零影响
- header.htm / footer.htm 未改结构
- 未改动页面沿用原文件
```

## 6. 兼容与降级注意

- 老站点可能没有 `lists_media.htm` / `view_media.htm`（视频模型视版本而定）——只改用户站点确认存在的模型对应文件，改动前让用户核对栏目模型（后台"栏目管理"可见）。
- 若用户只要求"改版某几页"，只改对应页 + 受影响的公共文件，并在汇报里写明覆盖影响面。
- 多语言站点（后台开启多语言时）模板目录结构会按语言区分，改动前向用户确认是否单语言。
- 全新主题场景：在 `template/` 下新建 `<主题名>/` 目录放模板，再让用户在后台切换模板主题（入口在"基本信息/站点设置"，不同版本位置略有差异）。
