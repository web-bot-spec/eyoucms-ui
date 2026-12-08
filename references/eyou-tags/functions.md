# 常用函数（标签变量处理）

## 用途
作用于标签变量，对输出值做格式化/截取。标签本身无属性。

## 语法（官方标准写法）
```html
{$field.typename|html_msubstr=###,0,10,true}
```
函数与字段名之间用竖线 `|` 隔开，`###` 表示当前变量本身。

## 官方函数列表
| 函数 | 说明 | 示例 |
|---|---|---|
| MyDate | 日期格式化，参数（日期格式，时间字段） | `{$field.add_time\|MyDate='Y-m-d',###}` |
| text_msubstr | 纯文本长度截取（字符串, 开始位置, 截取长度, 是否显示省略号） | `{$field.title\|text_msubstr=###,0,20,true}` |
| html_msubstr | 富文本长度截取（同上参数） | `{$field.content\|html_msubstr=###,0,140,true}` |
| gettoptype | 获取栏目顶级名称（当前栏目ID，字段名） | `{$field.typeid\|gettoptype=###,'typename'}` |
| GetTotalArc | 统计栏目文章数 | `{$eyou.field.typeid\|GetTotalArc=###}` |

## 常见坑
- **时间是时间戳，必须用 `MyDate` 格式化**，否则输出一串数字。
- `###` 代表当前变量，位置不能省。
- 富文本截取用 `html_msubstr`，纯文本用 `text_msubstr`，混用会破 HTML 结构。
- 中文站标题截取建议用 msubstr 系函数（按字符数），不要用 substr（按字节，会截断汉字）。
