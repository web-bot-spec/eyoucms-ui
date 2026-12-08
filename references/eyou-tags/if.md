# {eyou:if} 条件判断标签（含 else/elseif）

## 用途
模板内条件分支判断。

## 语法（官方标准写法）
```html
{eyou:if condition='$eyou.field.typeid == 2'}
  产品栏目内容
{eyou:elseif condition='$eyou.field.typeid == 3' /}
  图集栏目内容
{eyou:else /}
  其他栏目
{/eyou:if}
```

## 属性表（官方原文）
| 属性 | 说明 |
|---|---|
| condition | 判断条件表达式 |

## 配套标签
| 标签 | 说明 |
|---|---|
| `{eyou:elseif condition='...' /}` | 否则如果（自闭合） |
| `{eyou:else /}` | 否则（自闭合） |

## 常见坑
- `{eyou:else /}` 与 `{eyou:elseif ... /}` 都必须自闭合。
- 条件表达式中的变量用 `$eyou.field.*` 或 `$field.*`，注意当前上下文层级。
- 简单相等判断优先用 `{eyou:eq}`；多值范围用 `{eyou:range}`；任意比较用 `{eyou:compare}`。
