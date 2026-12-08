# 离线兜底图标表（lucide）

无网络时从这里取。所有图标 `viewBox="0 0 24 24"`、描边风格，
外层统一用：

```html
<svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor"
     stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
  <!-- 下面表格里的 body -->
</svg>
```

> 数据抓取自 `api.iconify.design/lucide`（2026-12）。需要新图标时联网按 `references/icons.md` 取。

| icon id | body |
|---|---|
| `lucide:menu` | 见下方代码块 |
| `lucide:search` | 见下方代码块 |
| `lucide:arrow-right` | 见下方代码块 |
| `lucide:check` | 见下方代码块 |
| `lucide:phone` | 见下方代码块 |
| `lucide:mail` | 见下方代码块 |
| `lucide:map-pin` | 见下方代码块 |
| `lucide:chevron-down` | 见下方代码块 |

## menu

```html
<path d="M4 12h16"/><path d="M4 6h16"/><path d="M4 18h16"/>
```

## search

```html
<circle cx="11" cy="11" r="8"/><path d="m21 21-4.3-4.3"/>
```

## arrow-right

```html
<path d="M5 12h14"/><path d="m12 5 7 7-7 7"/>
```

## check

```html
<path d="M20 6 9 17l-5-5"/>
```

## phone

```html
<path d="M13.832 16.568a1 1 0 0 0 1.213-.303l.355-.465A2 2 0 0 1 17 15h3a2 2 0 0 1 2 2v3a2 2 0 0 1-2 2A18 18 0 0 1 2 4a2 2 0 0 1 2-2h3a2 2 0 0 1 2 2v3a2 2 0 0 1-.8 1.6l-.468.351a1 1 0 0 0-.292 1.233 14 14 0 0 0 6.392 6.384"/>
```

## mail

```html
<rect width="20" height="16" x="2" y="4" rx="2"/><path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/>
```

## map-pin

```html
<path d="M20 10c0 4.993-5.539 10.193-7.399 11.799a1 1 0 0 1-1.202 0C9.539 20.193 4 14.993 4 10a8 8 0 0 1 16 0"/><circle cx="12" cy="10" r="3"/>
```

## chevron-down

```html
<path d="m6 9 6 6 6-6"/>
```

## 缺失图标怎么办

预置表没有的图标，按优先级处理：

1. 联网取（首选，见 `references/icons.md`）
2. 用 CSS 画简单图形（箭头、圆点、勾）——纯 CSS 加 `border` / `::after` 实现
3. 用文字或字符代替（如 `×` 关闭、`→` 箭头）
4. **绝不凭空编造 SVG path 数据**——写错的路径会渲染成乱码图形
