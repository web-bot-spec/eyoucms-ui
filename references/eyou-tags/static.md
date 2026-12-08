# {eyou:static} 静态资源文件引入标签

## 用途
引入主题内的静态资源（css/js/图片），自动处理版本号与路径，比手拼 `web_templets_pc` 更规范。

## 语法（官方标准写法）
```html
{eyou:static file='skin/css/main.css' /}
```
等效传统写法：
```html
<link rel="stylesheet" href="{eyou:global name='web_templets_pc' /}/skin/css/tokens.css">
```

## 说明
- 官方文档地址：https://www.eyoucms.com/doc/label/all/11919.html
- 使用 `static` 可避免主题切换后路径失效，并自动带缓存版本号。

## 常见坑
- **禁止**写死 `/template/pc/...` 绝对路径（主题切换后失效）。
- **禁止**外链不稳定的 CDN 字体（国内加载慢，中文站优先系统字体栈）。
- 两种写法都合规，但同一个模板内保持统一，不要混用。
