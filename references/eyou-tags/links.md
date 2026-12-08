# {eyou:links} 友情链接标签

## 用途
调用后台配置的友情链接。

## 语法（官方标准写法）
```html
{eyou:links type='text'}
  <a href='{$field.url}' target="_blank">{$field.title}</a>
{/eyou:links}
```

## 说明
- 官方文档地址：https://www.eyoucms.com/doc/label/all/578.html
- 常见属性：`type`（text 文字链接 / image 图片链接）、`loop`（条数）等，以后台版本为准。

## 常见坑
- 字段通常是 `$field.title`（或 name）与 `$field.url`；图片链接另有 `$field.logo`。
- 后台未添加友情链接时无输出，footer 中建议配合空态说明。
