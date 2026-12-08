# {eyou:searchform} 搜索标签

## 用途
文档标题搜索，默认搜索整站。

## 语法（官方标准写法）
```html
{eyou:searchform type='sonself'}
  <form method="get" action="{$field.action}">
    <input type="text" name="keywords" />
    <input type="submit" value='点击搜索' />
    {$field.hidden}
  </form>
{/eyou:searchform}
```

## 属性表（官方原文）
| 属性 | 默认 | 说明 |
|---|---|---|
| type | default | `default` 默认搜索；指定 typeid 时想连同子分类一起搜索，设 `type='sonself'` |
| typeid | | 默认搜索所有栏目文档标题，可指定栏目id；也可在不同栏目搜当前栏目文档，如 `typeid='$eyou.field.typeid'` |
| modelid | | 默认搜索所有模型文档标题，可指定模型id；也可搜当前模型，如 `modelid='$eyou.field.current_channel'` |

## 搜索模板
搜索列表默认模板 `lists_search.htm`。要按模型区分，加模型标识：`lists_search_模型ID.htm`
（文章 `lists_search_1.htm`、产品 `lists_search_2.htm`、图集 `lists_search_3.htm`）。

## 可用字段
`{$field.action}`（表单提交地址）、`{$field.hidden}`（隐藏域，必带）、`{$field.submit}`（提交校验）。

## 常见坑
- `{$field.hidden}` 必须输出，否则搜索条件丢失。
- 输入框 name 固定为 `keywords`。
