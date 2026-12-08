# {eyou:empty} / {eyou:notempty} 空值判断标签

## 用途
`empty`：变量为空时输出内容；`notempty`：变量不为空时输出内容。

## 语法（官方标准写法）
```html
{eyou:empty name='$eyou.field.litpic'}
  <img src="默认图.jpg" alt="{$eyou.field.title}">
{/eyou:empty}

{eyou:notempty name='$eyou.field.litpic'}
  <img src="{$eyou.field.litpic}" alt="{$eyou.field.title}">
{/eyou:notempty}
```

## 属性表（官方原文）
| 属性 | 必填 | 说明 |
|---|---|---|
| name | 是 | 要判断的变量 |

## 常见坑
- **`{eyou:list}` 没有 `empty` 属性**，列表空态请用本标签配合判断。
- 变量名要带 `$` 前缀。
- 两者可配合使用：有图显示图、无图显示占位。
