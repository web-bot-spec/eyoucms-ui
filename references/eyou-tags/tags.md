# {eyou:tags} 标签调用（官方主名，Tag 云/文档 Tag）

## 用途
TAG 调用。`getall='1'` 输出全站标签云；`getall='0'` 输出当前内容页文档的 TAG。
官方主标签名为 **`tags`**（旧写法 `tag` 亦可，但以官方 `tags` 为准）。

## 语法（官方标准写法）
```html
{eyou:tags sort='now' getall='0' loop='100'}
  <a href='{$field.link}'>{$field.tag}</a>（文档数：{$field.total}）
{/eyou:tags}

<!-- 全站标签云 -->
{eyou:tags sort='now' getall='1' loop='100'}
  <a href='{$field.link}'>{$field.tag}</a>
{/eyou:tags}
```

## 属性表（官方原文，逐项核对）
| 属性 | 默认 | 说明 |
|---|---|---|
| aid | | 文档ID，在内容页可以不设置 |
| typeid | | 栏目ID，调取某个栏目下的全部 TAG |
| loop | 100 | 返回条数 |
| getall | | 获取类型：`0` 当前内容页 TAG 标记 / `1` 获取全部 TAG 标记 |
| type | | 选择栏目方式：`son` 下级栏目 / `self` 同级栏目 / `top` 顶级栏目 / `sonself` 当前下级及同级 / `first` 最顶级栏目下第一级全部 |
| sort | | 标签排序方式 |

## 循环内可用字段
`$field.tag`（标签名）、`$field.link`（标签聚合页链接）、`$field.total`（该标签下文档数）。

## 常见坑
- 字段是 `$field.tag` / `$field.link` / `$field.total`，**不是** title/url。
- 条数属性是 **`loop`**，**官方无 `row` 属性**。
- 无 `empty`、`modelid`、`id`、`key`、`mod` 属性。
- `type` 有 5 个值（含 `first`），比 modelsartlist 多一个。
- 标签内套在 artlist 里时必须给外层改 `id`，否则 `$field` 冲突（官方 artlist 示例已演示）。
