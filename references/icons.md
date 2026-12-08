# 图标使用规范（Iconify 免安装方案）

> EyouCMS 模板是纯 HTML，**不能装 npm 包、不能跑 CLI、不依赖任何外部服务**。
> 本技能用 **Iconify HTTP API 直接取 SVG**，内联进模板，零运行时依赖。

## 一、为什么不用图标字体 / CDN

| 方案 | 问题 |
|---|---|
| Font Awesome CDN | 外链不稳定（国内常挂）、拖慢首屏、多加载一个字体文件 |
| 图标字体本地化 | 几百 KB 只为十几个图标；渲染有锯齿；无法多色 |
| **内联 SVG（本方案）** | ✅ 零请求、可继承 `currentColor`、可多色、体积小、离线可用 |

## 二、取图方式

### 方式 1：在线取（推荐，图标全、最新）

用 `web_fetch` 拉取对应集合的 JSON，从 `icons.<名称>.body` 取路径数据：

```
https://api.iconify.design/<prefix>.json?icons=<name1>,<name2>
```

示例：`https://api.iconify.design/lucide.json?icons=menu,search,arrow-right`

返回结构：
```json
{
  "prefix": "lucide", "width": 24, "height": 24,
  "icons": {
    "menu": { "body": "<path fill=\"none\" stroke=\"currentColor\" ... d=\"...\"/>" },
    "arrow-right": { "body": "<path .../>" }
  }
}
```

一次请求可批量取多个图标（逗号分隔），**避免逐个请求**。

### 方式 2：离线兜底

无网络时读 `assets/icon-fallback.md` 里的预置常用图标（覆盖导航/操作/联系等高频道场景）。
预置表没有的图标，改用 CSS 绘制或文字代替，**不要凭空编造 SVG 路径**。

## 三、内联写法

```html
<!-- 基础用法：描边图标（lucide 系） -->
<svg viewBox="0 0 24 24" width="20" height="20" fill="none"
     stroke="currentColor" stroke-width="2" stroke-linecap="round"
     stroke-linejoin="round" aria-hidden="true">
  <path d="M5 12h14m-7-7l7 7l-7 7"/>
</svg>

<!-- 独立可点击的图标按钮：必须有 aria-label -->
<a href="/search/" class="icon-btn" aria-label="搜索">
  <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor"
       stroke-width="2" aria-hidden="true"><circle cx="11" cy="11" r="7"/><path d="m21 21-4.3-4.3"/></svg>
</a>
```

## 四、硬性规则

1. **颜色一律 `currentColor`** —— 由 CSS 控制（`color: var(--ink)`），禁止在 SVG 里写死颜色值。
2. **装饰性图标必须 `aria-hidden="true"`**；承载语义的独立图标必须加 `aria-label`。
3. **尺寸用 CSS 或 width/height 属性**（默认 20–24px），描边图标统一 `stroke-width="2"`。
4. **同一页面图标风格必须统一**：全部描边或全部实心，不得混用（lucide + mdi 混搭会显得廉价）。
5. **不引外部资源**：禁止 `<img src="https://...svg">`、禁止外链图标库 CSS。
6. 图标必须**服务于理解**，不是装饰：每个图标都要能回答"它替代了哪个词"。

## 五、推荐集合

| prefix | 风格 | 适用 |
|---|---|---|
| `lucide` | 描边、统一 2px | **默认首选**，现代 SaaS/企业站最稳 |
| `heroicons` | 描边/实心双版本 | 偏 Apple 式简洁 |
| `tabler` | 描边、线条细 | 偏技术/开发者产品 |
| `mdi` | 实心、选择最多 | 需要特殊行业图标时 |
| `ph`（Phosphor） | 多字重 | 需要粗细层次时 |

企业站默认用 **lucide**；金融/专业服务可考虑 `heroicons`；工具类产品用 `tabler`。

## 六、常用图标速查

| 用途 | icon id |
|---|---|
| 菜单 | `lucide:menu` |
| 搜索 | `lucide:search` |
| 关闭 | `lucide:x` |
| 右箭头 / 跳转 | `lucide:arrow-right` |
| 向下 / 展开 | `lucide:chevron-down` |
| 选中 / 优势 | `lucide:check` |
| 电话 | `lucide:phone` |
| 邮箱 | `lucide:mail` |
| 地址 | `lucide:map-pin` |
| 时间 / 服务 | `lucide:clock` |
| 用户 / 客户 | `lucide:user` |
| 购物车 | `lucide:shopping-cart` |
| 盾牌 / 安全 | `lucide:shield-check` |
| 火箭 / 快速 | `lucide:rocket` |
| 地球 / 全球化 | `lucide:globe` |
| 文档 | `lucide:file-text` |
| 设置 | `lucide:settings` |
| 分享 | `lucide:share-2` |
| 微信 / 二维码 | `lucide:qr-code` |
| 上箭头 / 返回顶部 | `lucide:arrow-up` |

## 七、自检

- [ ] 页面内图标风格统一（同一集合、同线宽）
- [ ] 无写死颜色的 SVG
- [ ] 装饰图标 `aria-hidden="true"`；图标按钮有 `aria-label`
- [ ] 无外链图标资源
- [ ] 图标尺寸在视觉上与周围文字协调（通常 18–24px）
