# {eyou:navigation} 导航菜单标签

## 用途
调用后台配置的导航菜单（比手写 models 导航更简单，样式由后台配置）。

## 语法（官方标准写法）
```html
{eyou:navigation}
  {$field.xxx}
{/eyou:navigation}
```

## 说明
- 官方文档地址：https://www.eyoucms.com/doc/label/all/11849.html
- 导航项在后台【导航设置】维护，前台用本标签调用。
- 与 `{eyou:models type='top'}` 的区别：navigation 读后台手工配置的导航菜单（可含自定义链接），models 读栏目树。

## 常见坑
- 后台未配置导航时无输出。
- 需要精确控制栏目树层级时用 models / modelsartlist 更灵活。
- 具体字段以官方页面为准；拿不准时优先用 `{eyou:models}`（属性已完整核实）。
