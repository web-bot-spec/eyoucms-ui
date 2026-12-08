# {eyou:eq} / {eyou:compare} / {eyou:range} 比较判断标签

## 用途
`eq` 相等判断（最常用，配合 `mod` 做隔行样式）；`compare` 任意变量比较；`range` 范围判断。

## 语法

### eq（相等判断）
```html
{eyou:artlist typeid='栏目ID' limit='0,10' mod='3'}
<li {eyou:eq name='mod' value='0'}class="样式名"{/eyou:eq}>
  <a href='{$field.arcurl}'>{$field.title}</a>
</li>
{/eyou:artlist}
```

### compare（变量比较）
```html
{eyou:compare name='$eyou.field.click' value='100' type='gt'}
  热门文档
{/eyou:compare}
```

### range（范围判断）
```html
{eyou:range name='$eyou.field.typeid' value='1,5' type='in'}
  属于 1-5 栏目
{/eyou:range}
```

## 属性表（官方原文）
| 属性 | 说明 |
|---|---|
| name | 变量名（eq 可传循环内置变量如 `mod`） |
| value | 比较值 |
| type | 比较/范围方式（compare: gt/lt/egt/elt/eq/neq；range: in/notin/between 等，以后台版本为准） |

## 常见坑
- `eq` 的判断对象可以是循环标签的取模变量 `mod`（官方 artlist 示例即此法做隔行变色）。
- 这三个标签都可作为"内联判断"直接写在 HTML 属性位置（如 `class="..."`）。
- 复杂多分支仍用 `{eyou:if}` / `{eyou:switch}`。
