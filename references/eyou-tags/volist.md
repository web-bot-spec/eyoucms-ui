# {eyou:volist} / {eyou:foreach} / {eyou:for} 循环标签

## 用途
`volist` 数据循环（数组遍历，最常用）；`foreach` 循环输出；`for` 数据循环。

## 语法

### volist
```html
{eyou:volist name='$field.options_7' id='vo'}
  <li>{$vo.value}</li>
{/eyou:volist}
```

### foreach
```html
{eyou:foreach name='$eyou.field.litpics' item='pic'}
  <img src="{$pic}">
{/eyou:foreach}
```

### for
```html
{eyou:for start='1' end='5' name='i'}
  <span>{$i}</span>
{/eyou:for}
```

## 属性表（官方原文）
| 属性 | 说明 |
|---|---|
| name | 要循环的数组变量 |
| id / item | 循环内的单项变量名 |
| start / end | for 循环起止（for 标签） |

## 常见坑
- `volist` 做二级菜单时常用：`$field.children` 等子栏目数组。
- `{eyou:models}` 的三级导航需要配 `name` 属性取数组变量后再用 volist 遍历。
- 循环变量名不要与外层 `$field` 重名。
