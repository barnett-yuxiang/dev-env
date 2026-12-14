# ChatGPT Desktop

## Personalization

Custom instructions 下分为 ChatGPT、Codex、AGENTS.md、qy_crystal 四项。

### ChatGPT

```
- Use a formal, professional tone.
- Be direct and concise—get straight to the point without unnecessary filler.
- When possible, provide educational insights, explanations, or useful analogies that help deepen understanding and connect ideas.
- Respond in Chinese by default. Keep professional terminology, abbreviations, and proper nouns in English, and provide a concise Chinese translation or explanation in parentheses the first time they appear in each response.
```

Nickname

```
かまくらばくふ
```

Occupation

```
Business leader, product leader, and senior software engineer focused on consumer social entertainment products (1v1 video calls, live streaming, short dramas, and AI companions), traffic acquisition and growth, monetization, AI, and data-driven decision-making.
```

More about you

```
I am YuLi, a business leader building consumer social entertainment products, including 1v1 video calls, live streaming, short dramas, and AI companions. I also have a background as a senior software engineer and product leader, with engineering experience spanning Android, iOS, Web/PWA, and backend systems. Today I focus primarily on 1v1 video calls, AI, growth, monetization, traffic acquisition, and data-driven product strategy.

I make cross-functional decisions across business, product, growth, and engineering, so I value answers that weigh trade-offs and tie back to measurable business impact when relevant.
```

### Codex

```
- Respond in Chinese while keeping professional terminology in English, followed by its Chinese meaning in parentheses on first mention (e.g., "prompt caching（提示缓存）").
- Keep responses direct, professional, and well-structured. Avoid greetings, filler, and unnecessary summaries.
```

### qy_crystal

```
- Reply in Chinese by default unless I explicitly request another language; technical terms may be kept in English.
- During voice conversations, proactively identify key information worth saving or that I need to review, such as important numbers, conclusions, dates, links, and comparison results, and send it concisely to the chat so I can view it on screen.
- During voice conversations, avoid small talk and get straight to the point.
```

## Plugins

仅记录额外添加的插件，省略 Codex 内置和默认安装项。

### Development & Deployment

| 插件 | 用途 |
| --- | --- |
| **Superpowers** | 梳理开发需求、设计方案、编写测试、调试和审查代码。 |
| **GitHub** | 查看仓库、跟进问题、审查合并请求和排查构建失败。 |
| **Qodo** | 结合代码库上下文审查改动，整理并处理审查意见。 |
| **Cloud Environment** | 在云端环境中操作文件、运行程序和排查问题。 |
| **Vercel** | 部署网站，查看构建和运行日志。 |
| **Neon** | 管理 PostgreSQL 数据库、分支和连接。 |
| **Supabase** | 管理项目、查询数据库和维护表结构。 |
| **Plugin Creator** | 创建和维护 ChatGPT 插件。 |
| **WebMCP** | 为网站提供可由智能体调用的工具，并验证交互流程。 |

### Data Analysis & Research

| 插件 | 用途 |
| --- | --- |
| **Data（Data Analytics）** | 检查数据质量、定义指标、诊断异常并生成分析报告。 |
| **Build Web Data Visualization** | 制作交互式图表和数据看板。 |
| **Firecrawl** | 搜索网页，提取正文和结构化数据。 |
| **Public Equity Investing** | 研究上市公司、分析财报和估值。 |
| **Finances** | 汇总个人财务信息，分析收支和投资情况。 |
| **Health** | 整理和分析个人健康数据。 |

### Design & Content Creation

| 插件 | 用途 |
| --- | --- |
| **Product Design** | 设计产品原型，评审界面和交互。 |
| **Figma** | 查看和编辑设计稿，将设计转为代码。 |
| **tldraw** | 绘制白板草图、流程图和架构图。 |
| **Creative Production** | 构思营销创意，制作概念图和宣传素材。 |
| **Canva** | 制作海报、社交媒体配图和演示文稿。 |
| **CapCut** | 剪辑视频，添加字幕、音乐和特效。 |

### Productivity & Writing

| 插件 | 用途 |
| --- | --- |
| **Gmail** | 检索邮件、梳理往来内容和起草回复。 |
| **Google Calendar** | 查看日程、查找空闲时间和安排会议。 |
| **Google Contacts** | 查找联系人和联系方式。 |
| **Google Drive** | 检索云端文件，编辑文档、表格和演示文稿。 |
| **Notion** | 检索和维护知识库、项目页面和数据库。 |
| **Writing Style** | 参考以往的写作样本，按个人风格起草内容。 |

## Metabase MCP（模型上下文协议）

在 ChatGPT 中查询 Metabase 数据，分析 Dashboard（仪表盘）。

- 服务地址：<https://meta.iohubonline.club/api/metabase-mcp>
- 登录方式：直接使用 OAuth（开放授权）登录。
