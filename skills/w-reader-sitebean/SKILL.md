---
name: w-reader-sitebean
description: 分析小说网站并生成 W-Reader 插件的 SiteBean JSON 书源规则。Use when the user provides a novel site URL or asks to「生成书源」「分析书源」「写 SiteBean 规则」「做一个 W-Reader 书源」「根据网站出书源 JSON」. Do NOT use for general web scraping or other readers' rules (e.g. Legado) unrelated to W-Reader/SiteBean.
---

# W-Reader SiteBean 书源生成

## 目标

给定一个小说网站 URL，用 curl 实测站点结构（搜索 → 详情/目录 → 章节正文），组装出可被 W-Reader 解析的完整 SiteBean JSON 数组，并按指定格式直接输出。

## Important

- curl 已预先授权，直接执行；务必加 `-s -L`，避免进度输出。
- 优先用 **js 规则**（`@js:` 或 `<js></js>`）写代码，少用 java。
- CSS 选择器必须是有效 **Jsoup** 语法。
- `hasHtml`：HTML 页面填 `true`，JSON API 填 `false`。
- `id` 填域名，`name` 填网站名，`baseUrl` 必须含 `http://` 或 `https://`。
- 空字段一律填 `""`，不要 `null`（数组字段如 `contentRegexList` 可为 `[]` 或示例中的 `null`，但优先 `[]`）。
- `bookListUrlElement` / `bookListTitleElement` / `urlElement` / `titleElement` 均相对于**列表单项**，且 URL 定位到的最终元素必须是 `<a>`（取 `href`）。
- JSON 字符串内嵌套规则（如 POST 请求 JSON、正则）必须正确转义，否则解析失败。
- 页面若由 JS 动态加载，用 curl 看原始 HTML；若无数据，抓 XHR/API 端点，设 `hasHtml: false` 并填 JSONPath。
- 输出时**不要写入本地文件**，直接在回复中给出完整 JSON。

## 工作流程（按序执行）

### Step 1：抓首页

```bash
curl -s -L "https://example.com"
```

记录：站点名、搜索入口（表单 action / 链接）、是否静态 HTML。

### Step 2：定位搜索结果页

- GET 搜索：找到形如 `/search?q=xxx` 的 URL，用关键词（如「完美」）实测：

```bash
curl -s -L "https://example.com/search?key=完美"
```

- POST 搜索：从 HTML 表单或 JS 确认 method、字段名，组装 POST JSON 规则。
- 若搜索返回 JSON：记下列表 JSONPath（如 `$.data[*]`），`dataBookListRule` 填该路径。
- 若返回 HTML：分析列表容器选择器，以及单项内链接/标题选择器。

### Step 3：书籍详情页

从搜索结果取一本真实书的详情链接，`curl -s -L` 详情页，确认：

- 目录页 URL 形态（常与详情页相同或 `/book/{id}/`、`/mulu/` 等）
- 章节目录 DOM（如 `#list dl dd a`）或目录 API

`listMainRules.url` 置空的**唯一条件**：搜索已是 HTML 且 `bookListUrlElement` 不为空（详情链接即目录页）。否则填写目录 URL/代码，参数用 `${bookId}`。

### Step 4：章节正文

取目录中一章，分析正文容器（如 `#content`、`.content`）或内容 API。

- HTML：`contentElementName` 填 Jsoup 选择器；`chapterRules.url` 可在目录为 HTML 且 `listMainElementName` 非空时置空。
- JSON：`urlDataRule` 填 JSONPath（如 `$.modelData.content`）。
- 广告/空行：`contentRegexList` 使用 `正则@replace:替换内容`，例如 `<br\s*/+>@replace:`。
- 需要解码/二次处理：`contentHandleRule` 用 `@js:` 脚本，入参 `content`，返回处理后正文。

### Step 5：组装并自检

按 `references/sitebean-spec.md` 中的 JSON 模板填满全部字段，然后检查：

1. 是合法 JSON **数组**，用 ```` ```json ```` 包裹。
2. `id` = 域名；`name` = 站名；`baseUrl` 带协议。
3. HTML 路径：`bookListElementName` + 相对单项的 url/title；`listMainElementName` + `urlElement`/`titleElement`；`contentElementName`。
4. JSON 路径：`dataBookListRule` / `urlDataRule` / `urlDataHandleRule` 与 `bookInfoRules` 字段名和真实返回一致。
5. 未用的规则字段填 `""` 或 `false`；`enabled: true`。
6. 脚本已压缩为单行（模板要求）；无语法错误；无 XML 尖括号写进 frontmatter 场景（本技能 frontmatter 无此问题）。

## 字段速查（详见 references）

| 区块 | 关键字段 |
|------|----------|
| 根 | `enabled` `id` `name` `baseUrl` `header` `hasHtml` |
| searchRules | `url` `dataBookListRule` `bookListElementName` `bookListUrlElement` `bookListTitleElement` |
| listMainRules | `url` `urlDataRule` `itemIdField` `itemTitleField` `itemUrlField` `urlDataHandleRule` `listMainElementName` `urlElement` `titleElement` `nextListMainUrl` … |
| chapterRules | `url` `urlDataRule` `contentHandleRule` `contentElementName` `nextContentUrl` `contentRegexList` … |
| bookInfoRules | `bookIdField` `bookNameField` `bookUrlField` `bookAuthorField` `bookDescField` `bookImgUrlField` |

### 占位符

- 搜索：`${key}`、`${page}`（page 固定为 1）
- 目录：`${bookId}`
- 章节：`${bookId}`、`${itemId}`

### hasHtml 判定

- 搜索结果是 HTML → `true`；是 JSON → `false`。
- 目录：仅当 `listMainRules.url` 非空且 `hasHtml=false` 时按 JSON 解析，否则按 HTML。
- 与搜索共用同一 `hasHtml` 字段，按站点主数据形态填写；若搜索 HTML、目录/章节也是 HTML，填 `true`。

### bookInfoRules

- 搜索为 HTML：字段名任填、互不重复即可（常填 `bookUrl`、`bookName` 等占位名）。
- 搜索为 JSON：字段名必须与 JSON 返回键一致；缺失字段也填一个**不重复**的非空占位名。

### 代码规则写法

- JS：`@js:` 开头或 `<js>…</js>`；全局参见 spec（`key`/`page`/`bookInfo`/`content` 等）；末尾用 `(expr)` 或 `(execute())` 返回。
- 下一页：返回 `""` 表示结束，否则会一直请求。
- POST 搜索 URL 字段可为 JSON 字符串：`{'url':'…','method':'POST','queryParams':{…},'bodyParams':{…},'header':{…}}`。

## Examples

1. **用户**：`帮我分析 https://book.feius.live 生成书源`  
   → 逐步 curl 首页/搜索/详情/章节 → 输出单元素 JSON 数组，`id` 为 `book.feius.live`。

2. **用户**：`这个站是 API 返回 JSON，写个 SiteBean`  
   → 确认接口与 JSONPath → `hasHtml: false`，填 `dataBookListRule`/`urlDataRule`/`bookInfoRules`。

3. **用户**：`给 xxbiqu 站点做 W-Reader 规则，搜索是 POST`  
   → POST JSON 规则 + HTML 选择器 → 完整数组输出。

## Troubleshooting

| 现象 | 原因与处理 |
|------|------------|
| curl 无正文 / 只有脚本壳 | JS 渲染：找 API 或搜索页内嵌数据；仍不行则尝试带常见 UA 的 curl |
| 搜索无结果但浏览器有 | 参数名不对：对照表单或抓包；改 GET/POST 与字段名 |
| 章节乱码或含广告 | `contentHandleRule` 解码；`contentRegexList` 去广告与空标签 |
| JSON 解析失败 | 转义嵌套引号/反斜杠；用 JSON 校验后再输出 |
| 目录/章节 URL 拼接错误 | 用 `urlDataHandleRule`（JSON）或 `@front:`/`@back:`（HTML）补全 |
| 分页目录/分页正文 | `nextListMainUrl` / `nextContentUrl` 写 js，最后一页返回 `""` |
| 规范细节不明 | 读 `references/sitebean-spec.md`（含模板、配置项全文与示例规则） |

## 输出格式（必须遵守）

```json
[
  {
    "enabled": true,
    "id": "example.com",
    "name": "示例小说",
    "baseUrl": "https://example.com",
    "header": "",
    "hasHtml": true,
    "searchRules": { "...": "..." },
    "listMainRules": { "...": "..." },
    "chapterRules": { "...": "..." },
    "bookInfoRules": { "...": "..." }
  }
]
```

1. 必须是有效 JSON。
2. 必须用 ```` ```json ```` 与 ```` ``` ```` 包裹。
3. 必须是完整 JSON 数组。
4. 不写入本地文件，直接输出。
