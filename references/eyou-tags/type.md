# {eyou:type} 指定栏目标签

## 用途
获取指定栏目的信息（栏目名、链接、描述等），用于"更多"链接、板块标题等。

## 语法（官方标准写法）
```html
{eyou:type typeid='栏目ID' empty='暂时没有数据'}
  <a href="{$field.typeurl}">{$field.typename}</a>
{/eyou:type}
```

## 属性表（官方原文，**仅此 5 个**）
| 属性 | 默认 | 说明 |
|---|---|---|
| typeid | 当前列表页栏目ID | 指定栏目ID，不指定则获取当前列表页栏目ID |
| type | self | `self` 当前栏目 / `top` 当前栏目最顶级的一级栏目 |
| addfields | content | 自定义字段名，多个字段以逗号隔开 |
| empty | | 没有数据时显示的文案 |
| id | field | 循环变量名，如 `id='field1'` 则输出 `{$field1.typename}` |

## 可用字段
`$field.typeid`、`$field.typename`、`$field.typeurl`、`$field.seo_title / seo_keywords / seo_description` 等（涉及表 `ey_arctype`）。

## 常见坑
- 这是"单条"标签，不是列表；取多个栏目用 `{eyou:models}`。
- **`type` 只有 `self` 和 `top` 两个值**；没有 `parent`、没有 `dirname`、没有 `addtable`。
- `type='top'` 取的是当前栏目所属的**最顶级一级栏目**，用于"你当前在XX频道"类展示。
- `addfields` 默认值即 `content`，需要栏目正文时可不写。
