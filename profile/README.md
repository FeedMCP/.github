# FeedMCP — 社交与内容公开数据 MCP Server & 统一 REST API

**一套 API Key + 统一 JSON 结构，接入小红书（含蒲公英）、抖音（含星图与巨量算数）、微信公众号/视频号/搜一搜、微博、B站、知乎、快手及 TikTok、YouTube、X、Instagram、Reddit、LinkedIn、Meta/Google 广告库等 21 个平台 190+ 个公开数据接口。**

- 🌐 官网与中文文档：[feedmcp.com/zh](https://feedmcp.com/zh/?utm_source=github-org) · [English Docs](https://feedmcp.com/?utm_source=github-org)
- 🔑 免费试用：[获取 API Key（邮箱注册即送 $0.10 试用额度，无需绑卡）](https://feedmcp.com/console/keys/?utm_source=github-org)
- ⚡ 远程 MCP 端点：`https://api.feedmcp.com/mcp`（Streamable HTTP · 支持 OAuth 2.1 DCR & Bearer Key · 按次付费 `$0.003` 起，失败不收费）

---

## 按需求找入口

| 你想做什么 | 能拿到什么 | 入口 |
| --- | --- | --- |
| **品牌舆情、新品口碑监测** | 按关键词搜 16 个平台的公开内容，再取评论和楼中楼；微博、小红书、抖音、B站、公众号、视频号支持按最新排序。评论原文可以直接交给 AI 归纳好评差评 | [社媒舆情 API](https://feedmcp.com/zh/social-listening-api/) |
| **导出评论到 Excel** | 贴链接导出小红书、抖音、B站、微博、快手、视频号评论，不装插件，也不用登录这些平台 | [在线工具](https://feedmcp.com/zh/tools/) · [小红书评论导出](https://feedmcp.com/zh/tools/xiaohongshu-comment-export/) · [抖音评论导出](https://feedmcp.com/zh/tools/douyin-comment-export/) |
| **公众号历史文章和阅读数** | 批量导出一个公众号的历史文章，查阅读、点赞、在看、分享和精选留言数 | [文章导出](https://feedmcp.com/zh/tools/wechat-article-export/) · [阅读数查询](https://feedmcp.com/zh/tools/wechat-article-reads/) |
| **查微博历史热搜** | 微博、抖音、B站、知乎、快手、X 热榜，按关键词查近 90 天哪几天上过榜，网页查看和导出免费 | [热搜榜与 90 天历史](https://feedmcp.com/zh/tools/hot-search/) |
| **查微信指数** | 近 30 天逐日指数，导出 CSV / Excel | [微信指数查询](https://feedmcp.com/zh/tools/wechat-index/) |
| **找达人、查报价** | 抖音星图和小红书蒲公英：按条件筛达人，查图文/视频报价、粉丝画像和互动数据 | [达人数据接口](https://feedmcp.com/zh/roles/creators/) |
| **每天监控抖音博主和公众号** | Dify、n8n 定时工作流，附步骤、代码和每月花费 | [Dify / n8n 教程](https://feedmcp.com/zh/integrations/dify-n8n/) |
| **一套 Key 接多个平台** | 所有平台的帖子、评论、账号使用同一套字段 | [统一字段说明](https://feedmcp.com/zh/docs/objects/) |

国内平台的搜索、详情、评论和楼中楼都有单独接口：微博、B站、知乎、抖音、快手评论 `$0.003`/次，小红书、公众号（精选留言）、视频号评论 `$0.03`/次起。实时价格见[价格页](https://feedmcp.com/zh/pricing/)，各平台运行情况见[状态页](https://feedmcp.com/zh/status/)（每 10 分钟更新）。

## 接入方式

| 你用的工具 | 怎么接 |
| --- | --- |
| **ChatGPT / Claude** | 添加远程 MCP 地址，用 OAuth 登录授权，[不用填 API Key](https://feedmcp.com/zh/answers/chatgpt-claude-oauth-mcp-xiaohongshu-douyin/) |
| **国产 AI 客户端** | 豆包工作、千问办公、Trae、CodeBuddy、WorkBuddy、Cherry Studio、通义灵码：[接入方式对照表](https://feedmcp.com/zh/integrations/china-ai-clients/) |
| **Cursor / Codex / Claude Code** | 配置远程 MCP 地址，或用本地桥接 `npx -y @feedmcp/mcp`：[Cursor](https://feedmcp.com/zh/integrations/cursor/) · [Codex](https://feedmcp.com/zh/integrations/codex/) · [Claude Code](https://feedmcp.com/zh/integrations/claude-code/) · [全部客户端](https://feedmcp.com/zh/integrations/) |
| **Dify** | 从 [Dify Marketplace](https://marketplace.dify.ai/plugin/feedmcp/feedmcp) 安装 FeedMCP 插件 |
| **扣子（Coze，现 TRAE 轻量版）** | 基于 MCP 服务创建插件，用在智能体和工作流里：[扣子教程](https://feedmcp.com/zh/integrations/coze/) |
| **Postman / Apifox / 代码生成** | 用网址导入 OpenAPI 3.1 文件 `https://feedmcp.com/openapi.json`：[导入教程](https://feedmcp.com/zh/integrations/postman-apifox/) |

**给 AI Agent 控制花费：** 每把 Key 可以单独设花费上限，每次调用可以用 `X-Max-Price`（MCP 里是 `max_price`）限制单价，失败不收费。做法见[防花超指南](https://feedmcp.com/zh/guides/ai-agent-cost-control/)。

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
| **[FeedMCP/feedmcp-python](https://github.com/FeedMCP/feedmcp-python)** | Python | 官方 SDK（`pip install feedmcp-sdk`），搜索与评论导出 CSV |
| **[FeedMCP/n8n-nodes-feedmcp](https://github.com/FeedMCP/n8n-nodes-feedmcp)** | n8n | 自动化工作流社区节点，覆盖全平台高频操作与全部 190+ 个接口 |
| **[FeedMCP/dify-plugin-feedmcp](https://github.com/FeedMCP/dify-plugin-feedmcp)** | Dify 1.0+ | 17 个高频开箱即用工具 + 全部 190+ 个接口通用调用 |

## 垂直开源工具与 Agent Skills

| 仓库 | 解决的核心场景 |
| --- | --- |
| **[FeedMCP/wechat-article-export](https://github.com/FeedMCP/wechat-article-export)** | 微信公众号历史文章批量导出 Markdown / CSV（含阅读/点赞/在看，适配 Obsidian / Notion） |
| **[FeedMCP/wechat-rss](https://github.com/FeedMCP/wechat-rss)** | 微信公众号转 RSS 2.0 / OPML，支持全文输出和本地缓存 |
| **[FeedMCP/xiaohongshu-comments-export](https://github.com/FeedMCP/xiaohongshu-comments-export)** | 小红书笔记评论与楼中楼导出 Excel / CSV |
| **[FeedMCP/douyin-comments-export](https://github.com/FeedMCP/douyin-comments-export)** | 抖音视频评论与楼中楼导出 Excel / CSV |
| **[FeedMCP/douyin-user-videos-export](https://github.com/FeedMCP/douyin-user-videos-export)** | 抖音博主全部历史作品批量导出 Excel / CSV |
| **[FeedMCP/bilibili-comments-export](https://github.com/FeedMCP/bilibili-comments-export)** | B站视频评论与楼中楼导出 Excel / CSV |
| **[FeedMCP/xiaohongshu-mcp](https://github.com/FeedMCP/xiaohongshu-mcp)** | 小红书（含蒲公英）免登录 MCP 配置 + 笔记/评论/达人检索 CLI |
| **[FeedMCP/douyin-api](https://github.com/FeedMCP/douyin-api)** | 抖音视频/评论/热榜 + 星图达人报价 + 巨量算数指数 CLI 与示例 |
| **[FeedMCP/wechat-api](https://github.com/FeedMCP/wechat-api)** | 微信公众号 + 微信视频号 + 微信指数公开数据工具集 |
| **[FeedMCP/zimeiti-skills](https://github.com/FeedMCP/zimeiti-skills)** | 6 套自媒体与增长运营 Agent Skills（爆款选题、评论痛点、达人背调、竞品广告、公众号归档、视频字幕拆解） |
