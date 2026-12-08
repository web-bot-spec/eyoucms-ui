# {eyou:beafter} 上下篇标签（官方主名，勿用 prenext）

## 用途
内容页模板中输出当前文档的上一篇 / 下一篇。

> ⚠️ **官方文档中不存在 `prenext` 标签**。主标签名为 `beafter`，本手册与 `page-templates.md` 一律用 `beafter`。

## 语法（官方标准写法）
```html
{eyou:beafter get='pre'}
  <a href="{$field.arcurl}" title="{$field.title}">上一篇：{$field.title}</a>
{eyou:else /}
  上一篇：暂无
{/eyou:beafter}

{eyou:beafter get='next'}
  <a href="{$field.arcurl}" title="{$field.title}">下一篇：{$field.title}</a>
{eyou:else /}
  下一篇：暂无
{/eyou:beafter}
```

## 属性表（官方原文）
| 属性 | 必填 | 默认 | 说明 |
|---|---|---|---|
| get | 否 | | `pre` 上一篇 / `next` 下一篇 |
| titlelen | 否 | 100 | 标题长度 |
| id | 否 | field | 可任意指定循环变量名替代 field（如 id='field1'，输出变 `{$field1.title}`） |

## 可用字段
`$field.title`、`$field.arcurl`（涉及表 `ey_archives`）。

## 常见坑
- **没有 `empty` 属性**。空态必须用 `{eyou:else /}` 分支，写 `empty='没有了'` 不生效。
- 只在内容页模板（view_*.htm）有效。
- 上/下一篇要写两个独立标签，get 分开写，不能一次输出两条。
- 标签内再套标签时记得 `id` 改名防变量冲突。
