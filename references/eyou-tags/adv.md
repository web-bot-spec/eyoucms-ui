# {eyou:adv} 广告列表 / {eyou:ad} 单条广告

## 用途
`adv` 循环输出一组广告；`ad` 输出单条广告。

## 语法（官方标准写法）
```html
<!-- 广告列表 -->
{eyou:adv pid='1' row='3'}
  <a href='{$field.links}'><img src='{$field.litpic}' alt='{$field.title}'></a>
{/eyou:adv}

<!-- 单条广告 -->
{eyou:ad aid='1'}
  <a href='{$field.links}'><img src='{$field.litpic}'></a>
{/eyou:ad}
```

## 说明
- 官方文档地址：`adv` https://www.eyoucms.com/doc/label/all/511.html ／ `ad` https://www.eyoucms.com/doc/label/all/836.html
- 广告位在后台【广告管理】创建，`pid` 为广告位 ID，`aid` 为单条广告 ID。

## 常见坑
- 字段是 `$field.links`（链接）、`$field.litpic`（图片）、`$field.title`，**不是** url。
- 后台未创建广告位时无输出。
- 首页 Banner 常用 adv 循环 + CSS 轮播，不要写死图片地址。
