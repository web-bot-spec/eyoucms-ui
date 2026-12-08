# {eyou:position} 面包屑导航标签（自闭合）

## 用途
指定当前页面所在的网站位置（面包屑导航）。

## 语法（官方标准写法）
```html
你的位置：{eyou:position style="crumb" /}
```

## 属性表（官方原文，**仅此 1 个**）
| 属性 | 默认 | 说明 |
|---|---|---|
| style | | 样式 class 类名 |

## 常见坑
- **官方只有 `style` 一个属性**。`symbol`（分隔符）、`typeid`、`alias` 等均非官方属性，写了无效。
  分隔符样式请用 CSS 在 `style` class 上做（如 `.crumb a::after { content: '>' }`）。
- 自闭合，必须 ` /}` 结尾。
- 输出的是带链接的完整 HTML，不要再在外面套 a 标签。
- 底层无表字段，纯渲染标签。
