# {eyou:arcview} 单条文档标签

## 用途
获取单条文档数据（按 aid），常用于单页模型输出栏目正文、或指定某篇文档的内容。

## 语法（官方标准写法）
```html
{eyou:arcview aid='文档ID'}
  <a href="{$field.arcurl}">{$field.title}</a>
{/eyou:arcview}
```

## 属性表（官方原文）
| 属性 | 默认 | 说明 |
|---|---|---|
| aid | 当前文档ID | 指定文档ID；不指定则获取当前文档内容页的文档ID |
| id | field | 循环变量名，如 `id='field1'` 则输出 `{$field1.title}` |
| addfields | | 自定义字段名，逗号分隔，如 `addfields='price,spce'` |
| joinaid | | 关联文档ID（文档间关联需后台扩展文件二开，系统更新不覆盖） |

## 官方示例：输出单页模型栏目的详细内容
```html
{eyou:arcview aid='37'}
  <a href="{$field.arcurl}">{$field.title}</a>
  {$field.content|html_msubstr=###,0,250,true}
{/eyou:arcview}
```

## 可用字段
`$field.aid / title / arcurl / litpic / seo_description / add_time / click / typeid / typename / author`；
正文字段 `$field.content`（模型主表外字段需配 `addfields`）。

## 常见坑
- 单页模型（lists_single.htm）取正文优先用 `{$eyou.field.content}`（当前页上下文），
  确需指定文档时才用 arcview + aid。
- `joinaid` 需后台二开支持，普通站点不要用。
