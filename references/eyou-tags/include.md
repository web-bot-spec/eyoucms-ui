# {eyou:include} 引用模板标签（官方带 eyou: 前缀）

## 用途
导入指定模板文件（公共头部、尾部、侧栏）。

> ⚠️ **更正**：官方写法是 `{eyou:include file="header.htm" /}`，**带 `eyou:` 前缀**，且 **file 值带 `.htm` 后缀**。
> 旧版手册曾误写为"无前缀、无后缀"的形式，与官方文档不符，**已废止，不得再使用**。以本页为准。

## 语法（官方标准写法）
```html
{eyou:include file="header.htm" /}
...页面主体...
{eyou:include file="footer.htm" /}
```

## 属性表（官方原文）
| 属性 | 必填 | 说明 |
|---|---|---|
| file | 是 | 指定模板文件路径（官方示例带 `.htm` 后缀） |

## 官方示例原文
> 在首页模板 index.htm 引入公共头部模板文件，可以使用 include 标签调用
> `{eyou:include file="header.htm" /}`

## 常见坑
- 是 `{eyou:include ... /}`，**不是** `{include ... /}`。
- 官方示例 file 值带 `.htm` 后缀；主题目录内的相对路径。
- 自闭合，必须 ` /}` 结尾。
- 被包含文件里可以正常使用所有 eyou 标签。
