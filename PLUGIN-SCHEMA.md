# 书源插件格式

「悬浮阅读器」不内置任何书源，也不下载任何规则。书源以**插件**形式提供：
你自己写（或从别处取得）一份 JSON 规则文件，放进插件目录，它就会被「搜全部书源」用到。

应用只负责两件事：**联网抓取** 和 **按选择器解析**。规则怎么写、抓哪个站，全在插件里。

> 合规提醒：插件只用于你有权访问的内容。请遵守目标站点的服务条款与著作权规定。
> 应用不提供、不托管、不分发任何规则，也不提供「一键导入规则合集」这类功能。

## 放在哪里

打开应用 →「书源」→「高级」→「插件」→ 点「打开插件目录」。
默认位置（Windows）：

```
%APPDATA%\<应用名>\plugins\
```

目录里每个 `.json` 文件就是一个插件。放进去之后点「重新加载」，或直接搜一次，应用会重新扫描。

## 文件格式

一个文件可以是**一条规则**（对象），也可以是**一组规则**（数组）：

```json
{ "name": "...", "chapterList": {...}, "content": {...} }
```

```json
[
  { "name": "站点一", "chapterList": {...}, "content": {...} },
  { "name": "站点二", "chapterList": {...}, "content": {...} }
]
```

文件名随意，但建议一个站一个文件，方便单独增删。

## 字段说明

### 必填

| 字段 | 类型 | 说明 |
|---|---|---|
| `name` | string | 规则名，必须唯一。同名时以应用内保存的规则优先 |
| `chapterList.item` | string | 目录页里「每一章」的选择器，如 `.list a` 或 `dd a` |
| `content.content` | string | 正文容器选择器，如 `#content` 或 `.read-content` |

### 可选

| 字段 | 默认 | 说明 |
|---|---|---|
| `encoding` | `utf-8` | 页面编码。中文站常见 `gb18030`；留空则自动判 BOM / UTF-16 / 简繁 |
| `chapterList.linkAttr` | `href` | 章节链接属性（地址写在 `data-url` 上的站要改这里） |
| `chapterList.titleAttr` | 取元素文字 | 章节标题属性 |
| `content.remove` | 无 | 正文里要剔除的节点，如 `script,style,.ad` |
| `concurrent` | `3` | 并发抓取章节数（1~8） |
| `requestInterval` | `250` | 章节之间的间隔毫秒数（0~2000）。别设 0，容易被站点封 |
| `chaptersReversed` | `false` | 站点把章节倒着排时打开，载入后自动按正序读 |
| `contentAutoPaginate` | `false` | 几千章的大书打开，分批续抓而不是一次拉完 |

### 搜索（`search`）

想让这个插件参与「搜全部书源」，必须给 `search.urlTemplate`：

| 字段 | 默认 | 说明 |
|---|---|---|
| `search.urlTemplate` | — | 搜索地址模板，`{kw}` 会被替换成关键词，`{page}` 可选（页码，从 1 开始） |
| `search.resultItem` | `a` | 每条搜索结果的选择器 |
| `search.title` | `__self__` | 标题选择器；`__self__` 表示取结果元素自身文字 |
| `search.author` | 无 | 作者选择器，可留空 |
| `search.bookUrl` | `__self__` | 详情页链接所在元素的选择器 |
| `search.bookUrlAttr` | `href` | 链接属性（地址在 `data-href` 之类的站要改） |
| `search.cover` | 无 | 封面图选择器（可选） |
| `search.coverAttr` | `src` | 封面图属性（可选） |

## 完整示例

下面这份示例指向 `example.com`，**只是占位**，实际抓不到任何内容 —— 它演示的是字段怎么填。

```json
{
  "name": "示例站点（example.com）",
  "encoding": "utf-8",
  "chapterList": {
    "item": ".chapter-list a",
    "linkAttr": "href",
    "titleAttr": null
  },
  "content": {
    "content": "#content",
    "remove": "script,style,.ad"
  },
  "search": {
    "urlTemplate": "https://example.com/search?q={kw}&page={page}",
    "resultItem": ".result-item",
    "title": "h3 a",
    "author": ".author",
    "bookUrl": "h3 a",
    "bookUrlAttr": "href"
  },
  "concurrent": 3,
  "requestInterval": 250,
  "chaptersReversed": false,
  "contentAutoPaginate": false
}
```

## 怎么调选择器

不用猜。面板里「高级 → 规则」有「🧪 试抓（验证选择器）」：
填好地址点一下，它会把抓到的页面结构摊开给你看，选择器对不对立刻知道。

搜索选择器对不上时，日志会给具体原因（超时 / 403 / 编码不对 / 没匹配到结果），
照着提示改，不用逐个试。

## 两个搜索的区别

| 按钮 | 行为 |
|---|---|
| **搜索** | 只搜「当前规则」这一条，支持翻页、跨页去重 |
| **搜全部书源** | 并发搜**所有**带 `search.urlTemplate` 的规则（含全部插件），结果合并去重，每条标注来源 |

「搜全部书源」不翻页，它解决的是「这本书哪个站有」；选定站之后再用「搜索」翻页。

结果行右边的「＋书架」可以**只存不打开** —— 存进书架，不打断你正在读的那本。
