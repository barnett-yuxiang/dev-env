# Agent Skills

## 存放路径

| 路径 | 使用范围 | 说明 |
| --- | --- | --- |
| `~/.agents/skills/` | 全局共享 | 用 [`npx skills`](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) 管理，多个工具共用 |
| `~/.claude/skills/` | Claude Code | `sophia` 的全部共享技能、`eilin` 的飞书技能通过软链接引入 |
| `~/.pi/agent/skills/` | Pi | Pi 专用技能目录，原生兼容 `~/.agents/skills/`，共享技能无需软链 |
| `~/.dsh/skills/` | DeepSeek Harness | `sophia` 单独安装和维护 |
| [`talk-with-ai/.agents/skills/`](https://github.com/barnett-yuxiang/talk-with-ai/tree/main/.agents/skills) | 项目级 | 仅在该仓库生效，与 `skills-lock.json` 一起提交 |

## 已安装的技能

| 技能 | 范围 | 用途 |
| --- | --- | --- |
| [`find-skills`](https://github.com/vercel-labs/skills) | 全局共享 | 查找和安装技能 |
| [`humanizer`](https://github.com/blader/humanizer) | 全局共享 | 减少文字中的 AI 写作痕迹 |
| [`lark-*`](https://open.feishu.cn/) | 全局共享 | 飞书消息、文档、日历等，依赖 `lark-cli` |
| [`dsh-prose-standard`](https://github.com/deepseek-ai/deepseek-harness/tree/master/.agents/skills/dsh-prose-standard) | DeepSeek Harness | 审查技术文档和代码注释 |
| [`mattpocock/skills`](https://github.com/mattpocock/skills) | `talk-with-ai` | 包括 `grill-me`、`to-spec`、`tdd`、`code-review` 等 |

## 安装与更新

| 范围 | 操作 |
| --- | --- |
| 全局共享 | `npx skills list -g` 查看，`npx skills add <来源> -g --skill <名称>` 安装，`npx skills update -g <名称>` 更新 |
| DeepSeek Harness | 对比上游版本，保留本地改动，手动同步整个技能目录（含 `references/`） |
| `talk-with-ai` | 在仓库根目录执行 `make skills-check` 检查，`make skills-update` 更新 |
