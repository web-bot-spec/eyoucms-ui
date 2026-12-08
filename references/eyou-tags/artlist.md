# {eyou:artlist} 文章列表标签（官方主名，兼容 arclist）

## 用途
获取栏目下的文档列表。官方主标签名为 **`artlist`**，`arclist` 为兼容别名。首页、栏目页、内容页、侧栏均可使用。
配合 `{eyou:artpagelist}` 可实现 ajax 瀑布流分页。

> 官方文档标题即为「artlist 文章列表」；本手册统一用官方主名，写作 `arclist` 也同样生效。

## 语法（官方标准写法）
```html
{eyou:artlist typeid='栏目ID' limit='0,10' flag='c' titlelen='30' infolen='160' orderby='add_time'}
  <a href='{$field.arcurl}'>{$field.title}</a>
{/eyou:artlist}
```

## 属性表（官方原文，逐项核对）
| 属性 | 默认 | 说明 |
|---|---|---|
| typeid | 当前栏目 | 栏目ID。列表页/内容页一般不需指定；**首页可多个栏目用`,`分隔，但必须是同一模型下的多个栏目**。注意：指定栏目**不包含子栏目**文章 |
| notypeid | | 排除指定栏目，**与 typeid 不能同时存在** |
| tagid | | 全站所有 artlist 中唯一不可重复，配合 `arcpagelist` 做 ajax 瀑布流 |
| loop | 10 | 返回条数（**不要与 limit 同时存在，否则 loop 无效**） |
| limit | | `'起始ID,记录数'`，起始ID从 0 开始；如 `limit='1,3'` 表示取第 2～4 条 |
| aid | | 指定单个文档ID |
| idlist | | 指定多个文档ID，逗号分隔 |
| idrange | | 筛选 aid 范围，如 `idrange='1-3'`（即 aid=1,2,3） |
| titlelen | 30 | 标题长度 |
| infolen | 160 | 内容简介长度 |
| addfields | | 自定义字段名，逗号分隔，如 `addfields='price,spce'` |
| orderby | new | `new`最新 / `hot` 或 `click` 按点击数 / `add_time` 发布时间 / `update_time` 更新时间 / `aid` ID倒序 / `sort_order` 排序号 / `rand` 随机（性能差，运营模式不生效）/ 可自定义多字段组合如 `'is_recom desc, sort_order asc'` |
| ordermode | desc | 排序方向：`desc` 从大到小 / `asc` 从小到大 |
| modelid | | 频道ID，优先级高于栏目ID，仅次于文档ID |
| keyword | | 含指定关键词的文档，多关键词用 `,` 分隔 |
| flag | | 自定义属性值：推荐 `c`、跳转 `j`（官方原文示例 `flag='t,c'`，以后台属性为准） |
| noflag | | 排除指定属性 |
| empty | | 无数据时显示的文案 |
| mod | | 每隔 N 行输出的内容（配合 `{eyou:eq name='mod' value='0'}` 做隔行样式） |
| thumb | on | `on` 使用缩略图 / `off` 关闭 |
| arcrank | on | 是否展示阅读权限，`on` 展示 / `off` 不展示 |
| id | field | 循环变量名，如 `id='field1'` 则输出 `{$field1.title}`。**标签内套标签必须改名防冲突** |

## 循环内可用字段
`$field.aid`、`$field.title`、`$field.arcurl`、`$field.litpic`、`$field.seo_description`、`$field.add_time` / `update_time`（时间戳，用 `|MyDate='Y-m-d',###` 格式化）、`$field.click`、`$field.typeid`、`$field.typename`、`$field.typeurl`、`$field.author`。

## 官方示例
```html
<!-- 调用指定栏目文章 -->
{eyou:artlist typeid='2' loop='5' titlelen='30'}
  <li><a href="{$field.arcurl}" title="{$field.title}">{$field.title}</a></li>
{/eyou:artlist}

<!-- 每隔3条加样式 -->
{eyou:artlist typeid='栏目ID' limit='0,10' mod='3'}
<li {eyou:eq name='mod' value='0'}class="样式名"{/eyou:eq}>
  <a href='{$field.arcurl}'>{$field.title}</a>
</li>
{/eyou:artlist}

<!-- 套标签时改 id 防冲突 -->
{eyou:artlist typeid='栏目ID' id='field'}
  <div class="title"><a href="{$field.arcurl}">{$field.title}</a></div>
  {eyou:tags sort='now' getall='0' loop='100' id='field1'}
    <a href='{$field1.link}'>{$field1.tag}</a>
  {/eyou:tags}
{/eyou:artlist}
```

## 常见坑
- `typeid` 不传时在首页/自定义页取不到数据（只有栏目相关页面才有"当前栏目"）；必须显式写 typeid——向用户索取真实栏目 id（后台"栏目管理"可见），拿不到就写 `typeid='0'` 并列入改动完成后的"待替换清单"，禁止编造。
- artlist 自身**不带分页**；列表页分页请用 `{eyou:list}` + `{eyou:pagelist}`。
- 排序方向是 `ordermode`，不是 `orderway`；简介长度是 `infolen`，不是 `bodylen`。
- `loop` 与 `limit` 同时写时 loop 失效。
- `typeid` 与 `notypeid` 不能同时存在。
