# {eyou:guestbookform} 栏目留言表单标签

## 用途
输出留言表单。需先在后台用留言模型建立栏目并创建所需属性字段。

## 语法（官方标准写法）
```html
{eyou:guestbookform type='default'}
<form method="POST" action="{$field.action}" {$field.formhidden} onsubmit="{$field.submit}">
  <input id="attr_1" type="text" value="" name="{$field.attr_1}" placeholder="{$field.itemname_1}">
  <input id="attr_2" type="text" value="" name="{$field.attr_2}" placeholder="{$field.itemname_2}">
  <textarea id="attr_3" cols="40" rows="3" name="{$field.attr_3}" placeholder="{$field.itemname_3}"></textarea>
  <input type="submit" value="提交">
  {$field.hidden}
</form>
{/eyou:guestbookform}
```

## 属性表（官方原文）
| 属性 | 默认 | 说明 |
|---|---|---|
| type | default | 表单类型 |

## 可用字段（编号 N 对应后台第 N 个字段）
| 字段 | 说明 |
|---|---|
| `{$field.action}` | 表单提交地址 |
| `{$field.formhidden}` | 表单隐藏域（必带） |
| `{$field.submit}` | 提交校验脚本 |
| `{$field.hidden}` | 隐藏域（必带，放在 form 末尾） |
| `{$field.attr_N}` | 第 N 个字段的 name 值 |
| `{$field.itemname_N}` | 第 N 个字段的显示名称（做 placeholder） |
| `{$field.options_N}` | 第 N 个字段的选项值（下拉/单选时配合 volist 遍历） |

## 常见坑
- `{$field.hidden}`、`{$field.formhidden}`、`{$field.submit}` 三者都必须输出，缺了提交会失败。
- 字段编号 N 必须与后台留言模型实际字段顺序一致，**不要臆造字段数量**——交付前让用户确认后台有几个字段。
- 留言列表页用 `lists_guestbook.htm`；后台需开启留言模型。
