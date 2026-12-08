# {eyou:models} 栏目列表标签（官方主名，兼容 channel）

## 用途
获取栏目（导航）列表，做导航菜单、侧栏栏目列表。官方主标签名为 **`models`**，`channel` 为兼容别名（官方原文：`用channel也可以正常输出`）。

## 语法（官方标准写法）
```html
{eyou:models type='top' loop='8' currentclass='active'}
  <li class="{$field.currentclass}"><a href='{$field.typeurl}' {$field.extends}>{$field.typename}</a></li>
{/eyou:models}
```

## 属性表（官方原文，逐项核对）
| 属性 | 默认 | 说明 |
|---|---|---|
| typeid | | 栏目ID |
| loop | 10 | 返回条数（不要与 limit 同时存在，否则 loop 无效） |
| limit | | `'起始ID,记录数'`；官方示例 `limit='1,2'` 表示从 ID 为 1 的记录开始取 2 条 |
| titlelen | 30 | 栏目名称长度 |
| type | son | `son` 下级栏目 / `self` 同级栏目 / `top` 顶级栏目 / `sonself` 当前下级栏目以及同级栏目 / `first` 当前栏目ID最顶级栏目下的第一级全部栏目 |
| currentclass | | 应用样式 class 类名（当前栏目高亮） |
| offset | 0 | 记录起始ID，从0开始；指定 2 则过滤最前面 2 条 |
| name | | 数组类型的变量名（**三级导航时才用到**） |

## 循环内可用字段
`$field.typeid`、`$field.typename`、`$field.typeurl`、`$field.currentclass`、`$field.extends`（栏目扩展属性输出，官方示例直接输出在 a 标签上）。

## 常见坑
- **`type` 有 5 个可选值**：son / self / top / sonself / first。做主导航必须显式写 `type='top'`。
- 隐藏栏目（后台设为不显示）不会输出。
- 无 `notypeid`、`modelid/channelid`、`empty` 属性——需要过滤时用 `type` + `typeid` 组合控制。
- 三级导航用 `name` 属性取数组变量。
