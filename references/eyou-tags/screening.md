# {eyou:screening} 文档筛选标签

## 用途
列表页的文档筛选（按属性、自定义字段等条件筛选），常配合 `{eyou:list}` 使用。

## 语法（官方标准写法）
```html
{eyou:screening}
  <div class="filter-item">{$field.xxx}</div>
{/eyou:screening}
```

## 说明
- 官方文档地址：https://www.eyoucms.com/doc/label/list/7881.html
- 用于列表页顶部的筛选项输出，筛选结果通过 URL 参数回传给 list 标签。
- 具体属性以官方页面为准；本技能未逐一核对全部字段，**编写前请用 `{eyou:screening}` 基础结构，并向用户确认后台已配置对应筛选字段**。

## 常见坑
- 依赖后台栏目配置了筛选属性/自定义字段，未配置时无输出。
- 不要与 `{eyou:list}` 的 `flag` 属性混用（list 官方无 flag 属性）。
