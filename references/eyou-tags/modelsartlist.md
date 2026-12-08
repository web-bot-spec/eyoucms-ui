# {eyou:modelsartlist} 频道循环标签（官方主名，兼容 channelartlist）

## 用途
获取当前栏目分类的下级栏目，并在每个栏目内部输出该栏目的文档列表——首页"栏目板块"最常用的组合标签。
官方主标签名为 **`modelsartlist`**，`channelartlist` 为兼容别名（官方原文：`使用channelartlist也可以正常输出`）。

## 语法（官方标准写法）
```html
{eyou:modelsartlist typeid='栏目ID' type='son' loop='20'}
  <a href='{eyou:field name='typeurl' /}'>{eyou:field name='typename' /}</a>
  {eyou:artlist limit='0,10' titlelen='30'}
    <a href='{$field.arcurl}'>{$field.title}</a>
  {/eyou:artlist}
{/eyou:modelsartlist}
```

## 属性表（官方原文，逐项核对）
| 属性 | 默认 | 说明 |
|---|---|---|
| id | modelsartlist | 循环变量名 |
| typeid | | 栏目ID，多个请用 `,` 分开 |
| loop | 100 | 调用栏目数 |
| titlelen | 30 | 栏目名称长度 |
| type | son | `son` 下级栏目 / `self` 同级栏目 / `top` 顶级栏目 / `sonself` 当前下级栏目以及同级栏目 |
| mod | | 每隔 N 行输出的内容 |

## 内部取当前栏目字段
内部用自闭合标签 `{eyou:field name='字段名' /}` 输出当前栏目字段：
```html
{eyou:field name='typename' /}
{eyou:field name='typeurl' /}
```

## 常见坑
- 内部的 `artlist` **不要再写 typeid**，留空即自动继承当前循环栏目。
- 官方 `loop` 默认 100（栏目数），不是文档数。
- `type` 只有 4 个可选值：son / self / top / sonself（**没有** `first`，与 models 不同）。
- 无 `currentclass`、`empty`、`modelid` 属性。
