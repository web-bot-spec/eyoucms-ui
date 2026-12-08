# {eyou:attribute} 栏目属性 / 商品参数

## 用途
`attribute`（全局标签）输出栏目属性；`attribute`（内容标签）输出商品参数。两处同名但上下文不同。

## 语法
```html
<!-- 商品参数（内容页） -->
{eyou:attribute}
  <li>{$field.attr_name}：{$field.attr_value}</li>
{/eyou:attribute}
```

## 说明
- 官方文档：栏目属性 https://www.eyoucms.com/doc/label/all/6394.html ／ 商品参数 https://www.eyoucms.com/doc/label/arc/10108.html
- 用于产品模型的参数表展示（如"尺寸/重量/材质"）。

## 常见坑
- 需后台产品模型已配置参数，未配置时无输出。
- 参数名不要臆造，以后台字段配置为准；拿不准时用 `addfields` 读取后再输出。
