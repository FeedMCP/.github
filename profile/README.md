# FeedMCP — 社交与内容公开数据 MCP Server & 统一 REST API

**一套 API Key + 统一 JSON 结构，接入小红书（含蒲公英）、抖音（含星图与巨量算数）、微信公众号/视频号/搜一搜、微博、B站、知乎、快手及 TikTok、YouTube、X、Instagram、Reddit、LinkedIn、Meta/Google 广告库等 21 个平台 190+ 个公开数据接口。**

- 🌐 官网与中文文档：[feedmcp.com/zh](https://feedmcp.com/zh/?utm_source=github-org) · [English Docs](https://feedmcp.com/?utm_source=github-org)
- 🔑 免费试用：[获取 API Key（邮箱注册即送 $0.10 试用额度，无需绑卡）](https://feedmcp.com/console/keys/?utm_source=github-org)
- ⚡ 远程 MCP 端点：`https://api.feedmcp.com/mcp`（Streamable HTTP · 支持 OAuth 2.1 DCR & Bearer Key · 按次付费 `$0.003` 起，失败不收费）

---

## 核心主仓与文档镜像

| 仓库 | 说明 |
| --- | --- |
| **[FeedMCP/feedmcp](https://github.com/FeedMCP/feedmcp)** | 核心主仓：全量 714+ 篇中英文文档镜像（每日自动同步）、OpenAPI / 实时价格表、Agent Skill 与 DeepSeek Harness 插件（`@feedmcp/dsh`） |

## 生态插件与框架集成

| 仓库 | 适配生态 | 说明 |
| --- | --- | --- |
| **[FeedMCP/feedmcp-mcp](https://github.com/FeedMCP/feedmcp-mcp)** | Claude Desktop / Cursor / Cherry Studio / Cline / Gemini CLI | 零依赖本地 stdio MCP 桥接（`npx -y @feedmcp/mcp`） |
| **[FeedMCP/codex-feedmcp](https://github.com/FeedMCP/codex-feedmcp)** | OpenAI Codex | 官方规范 Codex 插件（`.codex-plugin` + `.mcp.json` + 数据技能） |
| **[FeedMCP/langchain-feedmcp](https://github.com/FeedMCP/langchain-feedmcp)** | LangChain / LangGraph | Python Agent 工具包（`FeedMCPToolkit`，内置 `X-Max-Price` 预算保护） |
| **[FeedMCP/n8n-nodes-feedmcp](https://github.com/FeedMCP/n8n-nodes-feedmcp)** | n8n | 自动化工作流社区节点，覆盖全平台高频操作与全部 190+ 个接口 |
| **[FeedMCP/dify-plugin-feedmcp](https://github.com/FeedMCP/dify-plugin-feedmcp)** | Dify 1.0+ | 17 个高频开箱即用工具 + 全部 190+ 个接口通用调用 |

## 垂直开源工具与 Agent Skills

| 仓库 | 解决的核心场景 |
| --- | --- |
| **[FeedMCP/wechat-article-export](https://github.com/FeedMCP/wechat-article-export)** | 微信公众号历史文章批量导出 Markdown / CSV（含阅读/点赞/在看，适配 Obsidian / Notion） |
| **[FeedMCP/xiaohongshu-mcp](https://github.com/FeedMCP/xiaohongshu-mcp)** | 小红书（含蒲公英）免登录 MCP 配置 + 笔记/评论/达人检索 CLI |
| **[FeedMCP/douyin-api](https://github.com/FeedMCP/douyin-api)** | 抖音视频/评论/热榜 + 星图达人报价 + 巨量算数指数 CLI 与示例 |
| **[FeedMCP/wechat-api](https://github.com/FeedMCP/wechat-api)** | 微信公众号 + 微信视频号 + 微信指数公开数据工具集 |
| **[FeedMCP/zimeiti-skills](https://github.com/FeedMCP/zimeiti-skills)** | 6 套自媒体与增长运营 Agent Skills（爆款选题、评论痛点、达人背调、竞品广告、公众号归档、视频字幕拆解） |
