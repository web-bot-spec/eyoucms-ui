# {eyou:hotkeywords} 热门搜索标签

## 用途
获取网站搜索的热门关键字。

## 语法（官方标准写法）
```html
{eyou:hotkeywords num='6' subday='365' maxlength='20' id='field'}
  <a href='{$field.url}' target="_blank">{$field.word}</a><br/>
{/eyou:hotkeywords}
```

## 属性表（官方原文）
| 属性 | 说明 |
|---|---|
| num | 关键词数目 |
| subday | 天数，显示多少天以内的关键词 |
| maxlength | 关键词最大长度 |
| orderby | `hot` 最热 / `new` 最新 / `sort_order` 排序号从小到大 / `rand` 随机（不建议，大数据量降性能） |
| screen | 筛选 |

## 可用字段
`$field.url`（搜索链接）、`$field.word`（关键词）。

## 常见坑
- 字段是 `$field.word` 和 `$field.url`，**不是** title/link。
- 站点搜索量少时可能无输出。
