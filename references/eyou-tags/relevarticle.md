# {eyou:relevarticle} 相关文档标签

## 用途
内容页底部"相关阅读 / 相关推荐"，按关联规则输出同栏目或同标签文档。

## 语法（官方标准写法）
```html
{eyou:relevarticle row='6' titlelen='40'}
  <li><a href="{$field.arcurl}">{$field.title}</a></li>
{/eyou:relevarticle}
```

## 说明
- 官方文档地址：https://www.eyoucms.com/doc/label/arc/8785.html
- 仅内容页（view_*.htm）可用，自动基于当前文档取相关。

## 常见坑
- 与 `{eyou:artlist typeid='0'}` 手写"同栏目推荐"相比，本标签更省事且更相关。
- 官方无独立"按 Tag 取文档列表"的 `tagarclist` 标签——**需要"同标签文章"时，用 `relevarticle` 或 `artlist` + `keyword` 组合实现**。
- 条数属性以 `row` / `loop` 为准，以后台版本为准。
