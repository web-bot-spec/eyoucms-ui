# EyouCMS 页面类型 → 模板文件 → 标签选型

> 本文是 eyoucms-ui 的规范层核心。数据标签写法全部以 `references/eyou-tags/` 手册为准（逐项对齐易优官方文档）。
> 手册未覆盖的少数标签收录在文末「补充标签速查」，写法均来自官方文档；不得超出收录范围臆造属性。
> 官方标签总目录：https://www.eyoucms.com/doc/label/ （79 篇，2026-12 核对）
>
> **标签名以官方主名为准**：`artlist`（非 arclist）、`models`（非 channel）、`modelsartlist`（非 channelartlist）、
> `tags`（非 tag）、`beafter`（官方无 prenext）、官方无 `tagarclist`。旧写法虽部分兼容，但交付统一使用官方主名。

## 1. 页面类型总览

主题目录根下的模板文件名（详见 template-structure.md）：

| 页面类型 | 模板文件名 | 必需性 | 核心标签组合 |
|---|---|---|---|
| 公共头部 | header.htm | 全站共用 | `global`（logo/站名）、`channel`（导航+高亮）、`searchform`（搜索框） |
| 公共底部 | footer.htm | 全站共用 | `global`（版权/备案）、可选 `channel`（底部导航） |
| 首页 | index.htm | 必备 | `modelsartlist`+`artlist`（板块）、`type`（更多链接）、`arcview`（精选置顶） |
| 文章列表 | lists_article.htm | 按栏目模型 | `list`+`pagelist`、`channel`（侧栏）、`position`（面包屑） |
| 产品列表 | lists_product.htm | 按栏目模型 | 同列表页；自定义字段用 `addfields` |
| 图集列表 | lists_images.htm | 按栏目模型 | 同列表页；卡片以缩略图为主视觉 |
| 下载列表 | lists_download.htm | 按栏目模型 | 同列表页 |
| 视频列表 | lists_media.htm | 按栏目模型 | 同列表页 |
| 文章详情 | view_article.htm | 按栏目模型 | `{$eyou.field.*}`、`beafter`、`tag`、`relevarticle`（相关阅读） |
| 产品详情 | view_product.htm | 按栏目模型 | 同详情页 + 自定义字段输出（`arcview addfields`） |
| 图集详情 | view_images.htm | 按栏目模型 | 同详情页 |
| 下载详情 | view_download.htm | 按栏目模型 | 同详情页 |
| 视频详情 | view_media.htm | 按栏目模型 | 同详情页 |
| 单页 | lists_single.htm | 关于我们等 | `{$eyou.field.*}`（单页正文 title/content 等） |
| 搜索结果页 | lists_search.htm | 全站搜索 | 关键词 `{$eyou.field.keywords}` + `list`（empty 提示） |
| 留言页 | lists_guestbook.htm | 留言模型栏目 | `guestbookform` |
| Tag 主页 | index_tags.htm | 标签聚合 | `tag getall='1'`（标签云） |
| Tag 文档列表 | lists_tags.htm | 单个标签下的文档 | `relevarticle`（或 `artlist`+`keyword`） |

内容模型 id 对照（`artlist`/`list` 的 `modelid` 参数）：**1 文章、2 产品、3 图集、4 下载、6 单页**（视频 5、专题 7，视版本而定）。

自定义模板变体：在基础名后加后缀，如 `lists_article_case.htm`、`view_article_fuwu.htm`——
后缀只能用字母或数字，不可用汉字/特殊符号。基础名文件（lists_article.htm 等）必须保留，作为该模型的兜底模板；
自定义变体在后台编辑栏目时的模板下拉中选择关联。

## 2. 公共头部 header.htm（标准配方）

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{eyou:global name='web_title' /}</title>
  <meta name="keywords" content="{eyou:global name='web_keywords' /}">
  <meta name="description" content="{eyou:global name='web_description' /}">
  <link rel="stylesheet" href="{eyou:global name='web_templets_pc' /}/skin/css/tokens.css">
  <link rel="stylesheet" href="{eyou:global name='web_templets_pc' /}/skin/css/main.css">
</head>
<body>
<header class="site-header">
  <div class="container header-inner">
    <a class="brand" href="/">
      <img src="{eyou:global name='web_logo' /}" alt="{eyou:global name='web_name' /}">
    </a>
    <nav class="main-nav">
      <ul>
        <li class="home {eyou:eq name='$eyou.field.typeid' value='0'}current{/eyou:eq}">
          <a href="/">首页</a>
        </li>
        {eyou:models type='top' currentclass='current'}
        <li class="{$field.currentclass}"><a href="{$field.typeurl}">{$field.typename}</a></li>
        {/eyou:models}
      </ul>
    </nav>
    <div class="header-search">
      {eyou:searchform type='default'}
      <form method="get" action="{$field.action}">
        {$field.hidden}
        <input type="text" name="keywords" placeholder="输入关键词搜索">
        <button type="submit">搜索</button>
      </form>
      {/eyou:searchform}
    </div>
  </div>
</header>
```

要点：
- 静态资源一律用 `{eyou:global name='web_templets_pc' /}` 拼接主题内相对路径（skin/css/...），不要写死 `/template/xxx`。
- 导航高亮用 `channel` 的 `currentclass='current'`，当前栏目 li 会带 `current` 类，样式层负责高亮。
- `web_logo`、`web_name`、`web_title`、`web_copyright` 等变量见 eyou-tags/global.md；自定义联系方式是 `web_attr_N`（以后台实际为准）。

## 3. 公共底部 footer.htm（标准配方）

```html
<footer class="site-footer">
  <div class="container footer-inner">
    <p class="copyright">{eyou:global name='web_copyright' /}</p>
    <!-- 百度统计/统计代码：由后台“基本设置”注入，变量名以后台实际为准；
         不确定时在改动汇报的"待替换清单"里提醒用户，不要臆造变量名 -->
  </div>
</footer>
</body>
</html>
```

要点：
- `</body></html>` 收尾放在 footer.htm（header.htm 开头、footer.htm 结尾，中间为各页面主体）。
- 统计代码由后台“基本设置”注入，不要在模板里硬编码统计脚本，更不要臆造 global 变量名。

## 4. 首页 index.htm（标准配方）

```html
{eyou:include file="header.htm" /}

<!-- 英雄区：静态设计 + 精选文档 -->
<section class="hero">
  <div class="container">
    <h1>用一句有张力的标题说明价值</h1>
    <p>副标题补充说明，克制、具体。</p>
    <a class="btn btn-primary" href="/about/">了解更多</a>
  </div>
</section>

<!-- 栏目板块：先循环栏目，内部自动继承 typeid -->
{eyou:modelsartlist type='top' row='4'}
<section class="section">
  <div class="container">
    <div class="section-head">
      <h2>{eyou:field name='typename' /}</h2>
      {eyou:type typeid='$eyou.field.typeid'}
      <a class="more" href="{$field.typeurl}">更多 →</a>
      {/eyou:type}
    </div>
    <div class="card-grid">
      {eyou:artlist row='6' titlelen='40' infolen='80'}
      <article class="card">
        <a href="{$field.arcurl}" class="card-thumb">
          <img src="{$field.litpic}" alt="{$field.title}">
        </a>
        <div class="card-body">
          <h3><a href="{$field.arcurl}">{$field.title}</a></h3>
          <p>{$field.seo_description}</p>
          <time>{$field.add_time|MyDate='Y-m-d',###}</time>
        </div>
      </article>
      {/eyou:artlist}
    </div>
  </div>
</section>
{/eyou:modelsartlist}

{eyou:include file="footer.htm" /}
```

要点：
- 首页取列表**只能用 `artlist`**（`list` 仅限 lists_*.htm）；`modelsartlist` 内的 `artlist`/`type` 自动继承当前栏目 typeid。
- `modelsartlist` 内输出栏目字段用自闭合的 `{eyou:field name='typename' /}`（手册 field.md）。
- "更多"链接用 `type` 标签；指定精选位用 `arcview aid='真实文档id'`。
- 首页不需要 `position` 面包屑、不需要 `list`/`pagelist`。

## 5. 列表页 lists_模型.htm（标准配方，以文章为例）

```html
{eyou:include file="header.htm" /}
<div class="page-banner">
  <div class="container">
    {eyou:position style='crumb' /}
  </div>
</div>
<div class="container layout-with-side">
  <main class="main">
    <h1 class="page-title">{$eyou.field.typename}</h1>
    {eyou:list pagesize='10' titlelen='60' infolen='120'}
    <article class="list-item">
      <a href="{$field.arcurl}" class="item-thumb"><img src="{$field.litpic}" alt="{$field.title}"></a>
      <div class="item-body">
        <h2><a href="{$field.arcurl}">{$field.title}</a></h2>
        <p>{$field.seo_description}</p>
        <div class="item-meta"><time>{$field.add_time|MyDate='Y-m-d',###}</time><span>{$field.click} 浏览</span></div>
      </div>
    </article>
    {/eyou:list}
    <div class="pagination">{eyou:pagelist listitem='info,index,end,pre,next,pageno' listsize='2' /}</div>
  </main>
  <aside class="sidebar">
    {eyou:models type='son' currentclass='current'}
    <a class="side-link {$field.currentclass}" href="{$field.typeurl}">{$field.typename}</a>
    {/eyou:models}
  </aside>
</div>
{eyou:include file="footer.htm" /}
```

要点（来自手册 list.md / pagelist.md / models.md / position.md 的"常见坑"）：
- 列表页取列表**必须 `list` + `pagelist` 配套**；一个列表模板里只能有一个 `list` 标签。
- **`list` 官方只有 8 个属性**：titlelen / infolen / loop / addfields / idlist / idrange / orderby / pagesize。
  **不填 typeid**（自动取当前栏目），也**没有 `flag`/`empty`/`thumb`/`mod`/`key`** —— 写了不生效。
- `{$eyou.field.typename}` 输出当前栏目名。
- `pagelist` 是自闭合标签，必须 ` /}` 结尾；脱离 `list` 使用输出为空。
- 隔行样式改用 CSS `:nth-child()`，或用 `artlist` 的 `mod`（`list` 无 mod）。
- **列表空态不能用 `empty` 属性**（list 无此属性），用 `{eyou:empty}` / `{eyou:notempty}` 或 `{eyou:if}` 判断。
- `position` 只接受 `style` 属性，分隔符交给 CSS。

## 6. 详情页 view_模型.htm（标准配方，以文章为例）

```html
{eyou:include file="header.htm" /}
<div class="container article-layout">
  <article class="article">
    <h1 class="article-title">{$eyou.field.title}</h1>
    <div class="article-meta">
      <time>{$eyou.field.add_time|MyDate='Y-m-d',###}</time>
      <span>{$eyou.field.author}</span>
      <span>{eyou:arcclick /} 浏览</span>
    </div>
    <div class="article-content">{$eyou.field.content}</div>
    <div class="article-tags">
      {eyou:notempty name='$eyou.field.aid'}
      {eyou:tags aid='$eyou.field.aid' getall='0'}
      <a class="tag-chip" href="{$field.link}">{$field.tag}</a>
      {/eyou:tags}
      {/eyou:notempty}
    </div>
    <nav class="article-neighbor">
      <div class="prev">
        {eyou:beafter get='pre'}
        <a href="{$field.arcurl}">上一篇：{$field.title}</a>
        {eyou:else /}
        <span>上一篇：没有了</span>
        {/eyou:beafter}
      </div>
      <div class="next">
        {eyou:beafter get='next'}
        <a href="{$field.arcurl}">下一篇：{$field.title}</a>
        {eyou:else /}
        <span>下一篇：没有了</span>
        {/eyou:beafter}
      </div>
    </nav>
    <section class="related">
      <h3>相关阅读</h3>
      {eyou:relevarticle row='6' titlelen='40'}
      <a href="{$field.arcurl}">{$field.title}</a>
      {/eyou:relevarticle}
    </section>
  </article>
  <div class="breadcrumb">{eyou:position style='crumb' /}</div>
</div>
{eyou:include file="footer.htm" /}
```

要点（来自手册 beafter.md / tags.md / relevarticle.md 与官方示例）：
- 当前文档字段一律 `{$eyou.field.*}`：title、content、litpic、author、origin、click、aid、typename、typeurl、seo_description、users_price 等（详见官方《易优最全全局变量字段集合-内容页》）。
- 时间戳必须格式化：`{$eyou.field.add_time|MyDate='Y-m-d',###}`。
- 点击数 `{eyou:arcclick /}` 只能在 view_*.htm 使用，且**不要放进任何循环内**（会给文档点击数 +1）。
- **`beafter` 没有 `empty` 属性**，空态只能写 `{eyou:else /}` 分支——`empty='没有了'` 不生效。
- `position` **只有 `style` 一个属性**，分隔符用 CSS 在该 class 上实现（如 `.crumb a::after{content:' > '}`）。
- `relevarticle` 做"相关阅读"自动基于当前文档取相关；需按固定关键词取文档时用 `artlist` + `keyword` 属性（官方无 tagarclist 标签）。

## 7. 单页 lists_single.htm（关于我们/联系方式）

```html
{eyou:include file="header.htm" /}
<div class="container single-page">
  <h1>{$eyou.field.typename}</h1>
  <div class="single-content">{$eyou.field.content}</div>
</div>
{eyou:include file="footer.htm" /}
```

要点：
- 单页模型的正文用 `{$eyou.field.content}`（当前页上下文，最稳妥）。
- 在**其它页面**引用某单页正文：用 `{eyou:arcview aid='单页文档真实id'}{$field.content|html_msubstr=###,0,155}{/eyou:arcview}`。
  **官方 `{eyou:type}` 只有 typeid / type / addfields / empty / id 五个属性，没有 `addtable`**——旧写法已废止。
- 联系方式优先用 `global` 的 `web_attr_N` 而不是把电话写死在模板里。

## 8. 搜索结果页 lists_search.htm

```html
{eyou:include file="header.htm" /}
<div class="container search-page">
  <h1 class="page-title">“{$eyou.field.keywords}” 的搜索结果</h1>
  {eyou:list pagesize='10' titlelen='60' infolen='120'}
  {eyou:if condition='$eyou.field.typeid'}
  <article class="list-item">
    <h2><a href="{$field.arcurl}">{$field.title}</a></h2>
    <p>{$field.seo_description}</p>
  </article>
  {/eyou:if}
  {/eyou:list}
  <div class="pagination">{eyou:pagelist listitem='pre,pageno,next' listsize='3' /}</div>
</div>
{eyou:include file="footer.htm" /}
```

要点（官方 searchform.md / 社区核实）：
- 关键词输出 `{$eyou.field.keywords}`；结果循环就是 `list` 标签（搜索页属于 lists_*.htm 家族）。
- 按模型区分结果模板可建 `lists_search_模型ID.htm`（如 lists_search_1.htm 文章模型）。
- header 里的搜索框配方见第 2 节 `searchform`；热搜词用 `{eyou:hotkeywords num='6' subday='365' maxlength='20'}`（字段 `$field.word`、`$field.url`）——**官方是 hotkeywords，不是 hotwords**。

## 9. 留言页 lists_guestbook.htm

```html
{eyou:include file="header.htm" /}
<div class="container guestbook-page">
  <h1 class="page-title">在线留言</h1>
  {eyou:guestbookform type='default'}
  <form class="gb-form" method="POST" action="{$field.action}" {$field.formhidden} onsubmit="{$field.submit}">
    <input type="text" name="{$field.attr_1}" placeholder="{$field.itemname_1}">
    <input type="text" name="{$field.attr_2}" placeholder="{$field.itemname_2}">
    <textarea name="{$field.attr_3}" rows="4" placeholder="{$field.itemname_3}"></textarea>
    <button type="submit" class="btn btn-primary">提交留言</button>
    {$field.hidden}
  </form>
  {/eyou:guestbookform}
</div>
{eyou:include file="footer.htm" /}
```

要点（官方 guestbookform 文档）：
- `attr_N` / `itemname_N` 的 N 对应后台留言栏目里创建的**属性字段序号**，不是固定 1/2/3——提醒用户按后台实际字段序号调整。
- 下拉选项：`{eyou:volist name='$field.options_N' id='vo'}<option>{$vo.value}</option>{/eyou:volist}`。
- `{$field.formhidden}` 支持图片上传、`{$field.submit}` 启用内置 JS 校验，两者都要保留。
- 在首页等非留言页嵌表单：加 `typeid='留言栏目真实id'`。
- 自定义留言模板命名 `lists_guestbook_xxx.htm`。

## 10. Tag 聚合（index_tags.htm / lists_tags.htm）

```html
<!-- index_tags.htm：全站标签云（条数属性是 loop，不是 row） -->
{eyou:tags getall='1' loop='50' sort='now'}
<a class="tag-chip" href="{$field.link}">{$field.tag}<span class="count">{$field.total}</span></a>
{/eyou:tags}

<!-- lists_tags.htm：按关键词取文档列表（官方无 tagarclist，用 artlist + keyword） -->
{eyou:artlist keyword='标签词' loop='10' titlelen='50'}
<a href="{$field.arcurl}">{$field.title}</a>
{/eyou:artlist}
```

要点：
- `{eyou:tags}` 的条数属性是 **`loop`**（官方无 `row`）；可用字段 `$field.tag`、`$field.link`、`$field.total`。
- 官方**没有 `tagarclist`** 标签。按 Tag 取文章请用 `{eyou:artlist keyword='...'}`，
  keyword 可传固定词或当前文档变量（如 `keyword='$eyou.field.title'`）。
- 内容页的"同标签/相关文章"用 `{eyou:relevarticle}` 更省事（第 6 节）。
- `keyword` 属于站点专属值，未确认时写占位并列入改动汇报的待替换清单。

## 11. 补充标签速查（速查表，详细属性见各自手册）

> 这些标签均已在 `references/eyou-tags/` 建立独立手册，此处仅列快速写法；
> 需要完整属性表时读对应手册文件。**官方不存在的标签（prenext / tagarclist）一律不得使用。**

| 标签/变量 | 用途 | 写法示例 | 手册 |
|---|---|---|---|
| `{$eyou.field.*}` | 当前页上下文字段 | `{$eyou.field.title}`、`{$eyou.field.content}`、`{$eyou.field.typename}` | — |
| `{eyou:arcclick /}` | 文档点击数（仅 view_*.htm，勿入循环） | `{eyou:arcclick /}` | arcclick.md |
| `{eyou:searchform}` | 搜索表单 | 见第 2 节；`{$field.action}`、`{$field.hidden}`、`name="keywords"` | searchform.md |
| `{eyou:guestbookform}` | 留言表单 | 见第 9 节；`attr_N`/`itemname_N`/`options_N` | guestbookform.md |
| `{eyou:hotkeywords}` | 热搜词（**是 hotkeywords，不是 hotwords**） | `{eyou:hotkeywords num='6' subday='365' maxlength='20' id='field'}` | hotkeywords.md |
| `{eyou:empty}` / `{eyou:notempty}` | 空/非空判断（list 空态用这个） | `{eyou:notempty name='$eyou.field.aid'}…{/eyou:notempty}` | empty.md |
| `{eyou:if}` / `{eyou:elseif}` / `{eyou:else}` | 条件判断 | `{eyou:if condition='$eyou.field.typeid == 2'}…{eyou:else /}{/eyou:if}` | if.md |
| `{eyou:eq}` / `{eyou:compare}` / `{eyou:range}` | 比较/范围判断 | `{eyou:eq name='mod' value='0'}…{/eyou:eq}` | compare.md |
| `{eyou:assign}` | 定义变量 | `{eyou:assign name='keywords' value='$eyou.field.keywords' /}` | assign.md |
| `{eyou:volist}` / `{eyou:foreach}` / `{eyou:for}` | 数组/循环 | `{eyou:volist name='$field.options_7' id='vo'}{$vo.value}{/eyou:volist}` | volist.md |
| `{eyou:relevarticle}` | 相关文档（替代不存在的 tagarclist） | `{eyou:relevarticle row='6' titlelen='40'}…{/eyou:relevarticle}` | relevarticle.md |
| `{eyou:screening}` | 列表页文档筛选 | `{eyou:screening}…{/eyou:screening}` | screening.md |
| `{eyou:static}` | 静态资源引入 | `{eyou:static file='skin/css/main.css' /}` | static.md |
| `{eyou:navigation}` | 导航菜单 | `{eyou:navigation}…{/eyou:navigation}` | navigation.md |
| `{eyou:links}` | 友情链接 | `{eyou:links type='text'}…{/eyou:links}` | links.md |
| `{eyou:adv}` / `{eyou:ad}` | 广告列表/单条（字段 `$field.links`、`$field.litpic`） | `{eyou:adv pid='1' row='3'}…{/eyou:adv}` | adv.md |

时间格式化：`{$field.add_time|MyDate='Y-m-d',###}` / `{$eyou.field.add_time|MyDate='Y-m-d H:i:s',###}`。
其他函数（`html_msubstr`、`GetTotalArc` 等）见 `functions.md`。

## 12. 标签使用硬规则（逐条对齐官方文档与手册）

1. **typeid**：必须是站点真实栏目 id。需要用户替换的 typeid 统一写成 `typeid='0'` 并在改动汇报里列待替换清单，
   或先向用户索取栏目 id——**禁止编造栏目 id**。
2. **首页/自定义页用 `artlist`**（无分页）；**列表页用 `list` + `pagelist`** 配套（一个列表模板仅一个 `list`）。
3. **`orderby` 用数据库字段名**：`aid`（不是 id）、`add_time`（不是 addtime）。
   **排序方向属性是 `ordermode`**（不是 orderway）；**简介长度是 `infolen`**（不是 bodylen）。
4. **自闭合标签**（global / type / field / pagelist / position / arcclick / assign / empty? 等）
   必须以 ` /}` 结尾，`else`、`elseif` 也需自闭合。
5. **`include` 官方写法带前缀与后缀**：`{eyou:include file="header.htm" /}`。
   （旧版"不带 eyou: 前缀、不带 .htm"的说法与官方文档不符，已废止。）
6. **循环变量**默认 `{$field.*}`，改名用 `id='xxx'`。**标签内套标签必须改 id 防冲突**
   （如外层 `id='field'`、内层 tags 用 `id='field1'`）。
7. **标签属性一律以 `references/eyou-tags/` 手册为准**；手册未收录的官方标签只用第 11 节核实过的写法；
   手册完全没有的标签，明确告知用户"超出收录范围"，不要凭记忆编写。
8. **空态处理**：`artlist` / `type` / `tags` 等有 `empty` 属性的标签可用 `empty='提示'`；
   **`list` 官方无 `empty` 属性**，列表空态请用 `{eyou:empty}` / `{eyou:notempty}` 判断。
9. **HTML 注释里不要出现花括号标签语法**（如裸的 eyou:field）——模板引擎会连注释一起解析，
   属性不全的裸标签可能导致编译报错；注释里提标签名时去掉花括号。
10. **官方不存在的标签**：`prenext`（→ 用 `beafter`）、`tagarclist`（→ 用 `relevarticle` 或 `artlist`+`keyword`）。
    这两个是历史误记，一律不得出现。
11. **`arcclick` 只放内容页且不要在循环内**（它会给文档点击数 +1，放循环里会批量刷点击）。
12. `empty` 属性值里嵌 HTML 时只能用双引号包裹。
