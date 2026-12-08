# {eyou:list} 列表页文档列表标签（带分页）

## 用途
获取列表模板中的列表内容（文章、图集、产品等）。
**注意：一个列表模板里不能存在两个 list 标签。**

## 语法（官方标准写法）
```html
{eyou:list loop='10' titlelen='30' infolen='160' orderby='add_time'}
  <a href='{$field.arcurl}'>{$field.title}</a>
{/eyou:list}
{eyou:pagelist listitem='index,pre,pageno,next,end,info' listsize='2' /}
```

## 属性表（官方原文，**仅此 8 个**）
| 属性 | 默认 | 说明 |
|---|---|---|
| titlelen | 30 | 标题字数 |
| infolen | 160 | 内容简介字数 |
| loop | 10 | 分页大小 |
| addfields | | 自定义字段名，逗号分隔，如 `addfields='price,spce'` |
| idlist | | 指定多个文档ID，逗号分隔 |
| idrange | | 筛选 aid 范围，如 `idrange='1-3'`（aid=1,2,3） |
| orderby | now | `now` / `hot` 或 `click` 按点击数 / `add_time` 发布时间 / `update_time` 更新时间 / `aid` ID倒序 |
| pagesize | | 分页大小（与 loop 等价语义，官方示例两种写法都有出现） |

## 循环内可用字段
与 artlist 相同：`$field.aid / title / arcurl / litpic / seo_description / add_time / click / typename` 等。

## 常见坑
- **官方 list 只有 8 个属性**。以下属性**官方 list 不支持**，写了无效或不生效：
  `typeid`、`notypeid`、`modelid`、`channelid`、`flag`、`noflag`、`keyword`、`empty`、`thumb`、`key`、`mod`。
  （需要按属性筛选请用 `artlist`；需要空态判断请用 `{eyou:empty}` / `{eyou:notempty}`）
- 只在栏目列表模板（lists_*.htm）里生效，依赖当前栏目上下文；首页用它取不到数据。
- 分页条必须用 `{eyou:pagelist}`，不要自己拼页码链接。
- 一个列表模板只能有一个 list 标签。
