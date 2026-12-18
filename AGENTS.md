# AGENTS.md

本文件为此仓库提供 AI 助手行为指引。

## 仓库性质

个人常用配置与工具的备份归档。没有构建系统、依赖清单、测试和 lint，只有 Markdown 文档和脱敏后的
配置文件。文档用中文写，专业术语保持英文。

- `setup/<环境名>/` — 各个环境的记录，涵盖 MacOS（`sophia`、`eilin`）、Windows 及其 WSL2（`lalalalisa`）、云服务器（`website-guangzhou`）、OpenClaw 环境（`openclaw`）。每个目录必有 `ENVIRONMENTS.md`，配置文件按需存放，可以没有。各环境配置有意不同，不要统一。
- `tools/<工具名>/` — 跨环境的工具记录（AI 也属于工具的一种），主要是 Markdown，也有少量配置副本。这里的文件都是归档，不被任何程序加载。

## Git

- 默认不执行 `git add`、`git commit` 等写操作。完成修改后，在回复末尾用代码块给出 commit message，由用户复制后自行提交。`git status`、`git diff`、`git log` 等只读命令不受限制。
- 例外：用户明确下令提交（如「提交一下」「commit」）时，才执行 `git add` 和 `git commit`。授权只对当次指令有效；只暂存本次任务改动的文件，不用 `git add -A` 或 `git add .`。
- **不要自动推送**：`git push` 默认由用户手动执行。用户明确下令推送（如「推送」「push」）时才执行，授权只对当次指令有效；要求提交不等于要求推送。
- commit message 用中文写，专业术语保留英文。首行一句话概括改动；改动较多时空一行，按文件或主题列出要点。
- Author 沿用本机 git config，不加 `--author`，不修改 `user.name`、`user.email`。
- AI 参与时，在 commit message 末尾空一行，用 `Co-Authored-By` 写上实际使用的完整模型型号，如 `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`。
