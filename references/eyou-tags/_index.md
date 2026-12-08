# EyouCMS 模板标签总目录

> 对齐来源：易优官方在线文档《模板标签》 https://www.eyoucms.com/doc/label/（79 篇，2026-12 核对）
> 标签写法：`{eyou:标签名 属性='值'}循环体{/eyou:标签名}`，自闭合标签写 `{eyou:标签名 属性='值' /}`。
> 循环体内用 `{$field.字段名}` 输出（`id` 属性可改变量名）。**禁止臆造属性——以本目录对应手册为准。**
>
> 读单个标签手册：读 `references/eyou-tags/<标签名>.md`。本技能为纯离线技能，不依赖任何外部工具或在线服务。

## 官方标签全表（79 篇）

### 全局标签（39 篇）
| 官方主名 | 别名 | 用途 | 本技能手册 |
|---|---|---|---|
| artlist | arclist | 文章列表（最常用） | ✅ `artlist.md` |
| models | channel | 栏目列表 / 导航 | ✅ `models.md` |
| modelsartlist | channelartlist | 频道循环（栏目+文档嵌套） | ✅ `modelsartlist.md` |
| type | | 指定栏目信息 | ✅ `type.md` |
| include | | 引用模板 | ✅ `include.md` |
| arcview | | 单条文档 | ✅ `arcview.md` |
| position | | 面包屑 | ✅ `position.md` |
| assign | | 定义变量 | ✅ `assign.md` |
| empty | | 为空判断 | ✅ `empty.md` |
| notempty | | 不为空判断 | ✅ `empty.md` |
| foreach | | 循环输出 | ✅ `volist.md` |
| volist | | 数据循环 | ✅ `volist.md` |
| if | | 条件判断（含 else/elseif） | ✅ `if.md` |
| switch | | 条件判断 | ✅ `if.md` |
| compare | | 变量比较 | ✅ `compare.md` |
| range | | 范围判断 | ✅ `compare.md` |
| for | | 数据循环 | ✅ `volist.md` |
| adv | | 广告列表 | ✅ `adv.md` |
| ad | | 单条广告 | ✅ `adv.md` |
| global | | 全局变量 | ✅ `global.md` |
| field | | 栏目字段值（modelsartlist 内） | ✅ `field.md` |
| tags | tag | 标签调用（Tag 云） | ✅ `tags.md` |
| searchform | | 搜索表单 | ✅ `searchform.md` |
| 常用函数 | | 模板函数（MyDate 等） | ✅ `functions.md` |
| links | | 友情链接 | ✅ `links.md` |
| SQL 数据查询 | | 原生 SQL 查询 | ⛔ 不收录（安全风险，见文末） |
| weapp | | 应用插件 | ⛔ 不收录（插件相关，非 UI 范围） |
| attribute | | 栏目属性 | ✅ `attribute.md` |
| user | | 会员信息 | ⛔ 不收录（会员中心模板，非本技能范围） |
| diyurl | | 内链调用 | ⛔ 不收录（SEO 配置范畴） |
| php标签 | | 模板内执行 PHP | ⛔ 不收录（安全风险，见文末） |
| hotkeywords | | 热门搜索 | ✅ `hotkeywords.md` |
| notice | | 站内信 | ⛔ 不收录（会员相关） |
| asklist | | 问答列表 | ⛔ 不收录（需问答插件） |
| citysite | | 城市站点 | ⛔ 不收录（多城市插件） |
| navigation | | 导航菜单 | ✅ `navigation.md` |
| static | | 静态资源引入 | ✅ `static.md` |
| 会员信息(memberlist) | | 会员列表 | ⛔ 不收录（会员中心范畴） |
| 会员注销标签 | | 注销 | ⛔ 不收录（会员中心范畴） |

### 列表标签（6 篇）
| 官方主名 | 用途 | 本技能手册 |
|---|---|---|
| list | 文档列表（列表页专用，仅 8 属性） | ✅ `list.md` |
| pagelist | 列表分页 | ✅ `pagelist.md` |
| artpagelist | 瀑布流分页（配合 artlist 的 tagid） | ✅ `pagelist.md` |
| screening | 文档筛选 | ✅ `screening.md` |
| diyurl | 列表排序 | ⛔ 不收录（SEO 配置范畴） |
| formreply | 自由表单回复列表 | ⛔ 不收录（表单插件范畴） |

### 内容标签（20 篇）
| 官方主名 | 用途 | 本技能手册 |
|---|---|---|
| arcclick | 点击数 | ✅ `arcclick.md` |
| guestbookform | 栏目留言表单 | ✅ `guestbookform.md` |
| beafter | 上下篇（**无 prenext**） | ✅ `beafter.md` |
| relevarticle | 相关文档 | ✅ `relevarticle.md` |
| downcount | 下载次数 | ⛔ 不收录（下载模型专用，按需再加） |
| 扩展标签 | 扩展 | ⛔ 不收录（官方未细化） |
| videoplay | 视频播放 | ⛔ 不收录（视频模型专用） |
| videolist | 视频列表 | ⛔ 不收录（视频模型专用） |
| memberinfos | 文档关联会员信息 | ⛔ 不收录（会员相关） |
| attribute | 商品参数 | ✅ `attribute.md` |
| specialnode | 专题文档 | ⛔ 不收录（专题功能专用） |
| collect | 文档收藏 | ⛔ 不收录（会员相关） |
| collectnum | 收藏数 | ⛔ 不收录（会员相关） |
| comment | 商品评价 | ⛔ 不收录（商城专用） |
| articlepay | 文章付费 | ⛔ 不收录（商城专用） |
| downloadpay | 下载付费 | ⛔ 不收录（商城专用） |
| form | 自由表单 | ⛔ 不收录（表单插件范畴） |
| sppurchase | 商品购买 | ⛔ 不收录（商城专用） |
| 商品其它标签栏 | 商城杂项 | ⛔ 不收录（商城专用） |
| couponslist | 优惠券 | ⛔ 不收录（商城专用） |

### 可视化标签（11 篇）
| 官方主名 | 用途 | 说明 |
|---|---|---|
| ui / uitext / uihtml / uiupload / uitype / uiarclist / uichannel / uicode / uibackground / uimap | 可视化模板专用 | ⛔ 本技能明确不做可视化模板（uiset.txt） |
| 功能开启方法 | — | — |

### 多语言标签（3 篇）
| 官方主名 | 用途 | 说明 |
|---|---|---|
| language / lang / lang_title | 多语言站点 | ⛔ 暂不收录（模板结构按语言区分，交付前需确认单语言） |

---

## 收录策略说明

本技能聚焦 **EyouCMS 前台 UI 模板设计**，收录了建站 UI 必需的 **28 个标签手册**，
覆盖官方 79 篇中的核心 UI 相关标签。未收录的三类：

1. **安全风险类**（`SQL 数据查询`、`php标签`）——模板内执行代码/SQL 有注入风险，本技能一律不生成。
2. **会员/商城/插件类**——不属于"网站 UI 模板设计"范围，且依赖对应模块开启。
3. **可视化模板类**（11 个 ui 标签）——本技能明确不做 uiset.txt 可视化模板。

若用户确实需要未收录标签，明确告知"超出本技能收录范围"，引导其查阅官方文档，**不要凭记忆编写**。

## 通用约定

- **typeid 口径**：优先向用户索取站点真实栏目 id（后台"栏目管理"可见）；用户拿不到或暂未提供时
  一律写 `typeid='0'`，并在改动完成后的汇报里列"待替换清单"。**禁止编造栏目 id。**
- 循环变量默认叫 field（`id='xxx'` 可改名），标签内套标签**必须改 id 防冲突**。
- 本技能**直接在用户本地 EyouCMS 项目目录内原位修改** `template/pc/` 下的模板与样式（改动前强制备份）；不上传、不连接线上站点。
