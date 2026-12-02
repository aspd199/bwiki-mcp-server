# Changelog

本项目变更记录遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

## [1.1.2] - 2026-12-02

### 新增

- `config.json` 新增可选字段 `contentMaxBytes`，用于设置工具返回内容正文的字节上限，默认 `75000`。这是 `MCP_CONTENT_MAX_BYTES` 已有能力的文件入口：环境变量仍然优先，值非法时忽略并记一条警告，继续使用配置文件的值。修改后需重启服务器生效。

### 修复

- `MCP_CONTENT_MAX_BYTES` 自 1.0.0 起用 `parseInt` 解析，会把 `1e5` 读成 `1`、`75000abc` 读成 `75000`，导致上限被静默设成非预期值。现改为严格整数校验，非法值忽略并记一条警告。

## [1.1.1] - 2026-11-30

### 修复

- 编辑摘要后缀中的服务名由 `MediaWiki MCP Server` 更正为 `BWiki MCP Server`，与服务器标题及启动横幅一致。

## [1.1.0] - 2026-10-29

### 新增

- `list-pages` 读取工具：按命名空间枚举该空间全部页面（`list=allpages`），按标题排序，返回每页的 `title` / `pageId` / `namespace`。支持 `namespace`（数字 ID，默认主命名空间）、`from` / `to` 区间、`direction`（升/降序）、`filter`（all / redirects / nonredirects）、`limit`（≤500）、`continueFrom` 翻页。
  - `from` 与 `to` 均为闭区间，两端标题都出现在结果里。
  - 两者接受带或不带命名空间前缀的标题；传入前缀指向别的命名空间时直接报错，不再静默给出错位结果。

### 内部

- `smoke` 中 `list-wikis 默认分页` 原硬写 `Total: 993`，随农场名册增长会假失败；改为验证「总数非零且本页少于总数」（确实分页）。
- 移除仓库内测试与示例中的具体站点内容（如 `云顶之弈`、`舰娘`），换成通用的 `首页`/`分类:首页`。

## [1.0.1] - 2026-10-24

### 修复

- `update-page` 对不存在的页面只返回 MediaWiki 英文原始报错（`missingtitle`），且没有下一步指引，易让调用方反复试标题；现在 `replace` / `append` / `prepend` 三种操作对缺失页面都报中文的「页面不存在，若要新建请用 create-page」。
- `create-page` 描述补明：单次写入无需分块，上限只是 wiki 自身的 `maxarticlesize`（BWiki 为 2 MB）；分块 `append` 仅用于超过该上限的内容。

## [1.0.0] - 2026-10-23

### 首版发布

- 基于 `MediaWiki MCP Server`（MIT）整合的 BWiki MCP 服务器，提供 30 个工具，让 LLM 客户端以登录的 bilibili 账号读写 [BWiki](https://wiki.biligame.com) wiki 农场。
- 平台特性：
  - 通过官方 bilibili 登录页认证；无会话或会话失效时拒绝服务，绝不降级为匿名访问。
  - 写操作前校验身份，避免过期 cookie 导致页面署名变成出口 IP。
  - 感知 wiki 农场：`list-wikis` 从农场名册枚举站点，而不只读本地配置。
  - 请求串行化、间隔超过一秒，遭遇 EdgeOne 拦截（HTTP 567/514）自动冷却。
  - 仅限 HTTPS，会话 cookie 以 host-only 方式注入。
- 核心读写工具：`get-page` / `get-pages` / `create-page` / `update-page` / `delete-page` / `move-page` / `protect-page` / `undelete-page`，文件工具 `upload-file` / `update-file`（含 URL 变体），搜索 `search-page` / `search-page-by-prefix`，分类、链接、修订历史、站点信息等读取工具，以及会话工具 `bwiki-login` / `bwiki-logout`。

[1.1.2]: https://github.com/aspd199/bwiki-mcp-server/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/aspd199/bwiki-mcp-server/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/aspd199/bwiki-mcp-server/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/aspd199/bwiki-mcp-server/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/aspd199/bwiki-mcp-server/releases/tag/v1.0.0
