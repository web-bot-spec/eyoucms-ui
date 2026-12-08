# {eyou:field} 栏目字段输出标签（自闭合）

## 用途
**只能用在 `{eyou:modelsartlist}`（channelartlist）标签内部**，输出当前循环栏目（以及 models 嵌套场景）的字段值。

## 语法（官方标准写法）
```html
{eyou:modelsartlist typeid='栏目ID' type='son' loop='20'}
  <a href='{eyou:field name='typeurl' /}'>{eyou:field name='typename' /}</a>
{/eyou:modelsartlist}
```

## 属性表（官方原文）
| 属性 | 必填 | 说明 |
|---|---|---|
| name | 是 | 字段名 |

## 可用字段名（涉及表 ey_arctype）
typename、typeurl、typeid、seo_title、seo_keywords、seo_description、typedir、litpic 等栏目表字段。

## 常见坑
- 自闭合标签，必须 ` /}` 结尾。
- **只能在 modelsartlist（channelartlist）内部使用**；在外面用会输出变量不存在。
- 循环内的文档字段仍用 `{$field.xxx}` 语法，栏目字段才用本标签，两者别混。
- 官方未提供带函数管道的官方示例；需要截取请在外层用 `|html_msubstr=###,0,10,true` 处理输出变量。
