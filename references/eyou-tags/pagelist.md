# {eyou:pagelist} 列表分页标签（自闭合）

## 用途
调用列表分页页码。**必须在 `{eyou:list}` 标签下使用。**

## 语法（官方标准写法）
```html
{eyou:list pagesize='10' titlelen='30' infolen='160'}
  <a href='{$field.arcurl}'>{$field.title}</a>
{/eyou:list}
{eyou:pagelist listitem='index,pre,pageno,next,end,info' listsize='2' /}
```

## 属性表（官方原文）
| 属性 | 默认 | 说明 |
|---|---|---|
| listsize | 2 | 表示 [1][2][3][4][5] 这些项的长度 - 1，再除以2得出的结果；`listsize="3"` 则数值乘以2加1即为前端显示页码数 |
| listitem | index,pre,pageno,next,end | 页码样式，可叠加组合 |

### listitem 可选值（官方完整枚举）
| 值 | 含义 |
|---|---|
| index | 首页 |
| pre | 上一页 |
| pageno | 页码 |
| next | 下一页 |
| end | 末页 |
| info | 共N页 N条 |
| dots | 第一页和最后一页的前面省略号（**必须与 pageno 配合使用**） |

## 常见坑
- 自闭合标签，必须 ` /}` 结尾。
- 脱离 list 标签单独使用无效。
- `dots` 不能单独用，需与 `pageno` 同时出现。
- 分页条要美化（列表页必备组件），样式写在 main.css。
