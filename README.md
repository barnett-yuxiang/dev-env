# dev-env

个人开发环境配置仓库，包含多台设备的 shell、终端、SSH 配置，以及常用工具链和 AI 助手个性化设置。

## 目录结构

| 目录 | 说明 |
|------|------|
| `setup/` | 各设备的环境配置与说明文档 |
| `tools/` | 通用工具配置、AI 助手个性化规则 |

## 设备配置（setup/）

| 设备 | 平台 | 说明 |
|------|------|------|
| [`eilin/`](setup/eilin/) | macOS (Apple Silicon) | 原生 zsh 配置（无 oh-my-zsh），见 `zshrc`、`zshrc.private`、`zprofile`、`config.ghostty` |
| [`sophia/`](setup/sophia/) | macOS (Apple Silicon) | oh-my-zsh + Powerlevel10k，见 `zshrc`、`zshenv`、`zprofile`、`config.ghostty` |
| [`lalalalisa/`](setup/lalalalisa/) | Windows 11 (HP) + WSL2 (Ubuntu 24) | 日常开发在 WSL2 中进行，WSL2 的 bash 配置（`wsl2.bashrc`），含 pyenv、nvm、fzf，及现代 CLI 工具链 |
| [`openclaw/`](setup/openclaw/) | macOS / Ubuntu | OpenClaw 环境（搭建中），按平台分节，含 Ubuntu 现代 CLI 工具链安装说明 |
| [`website-guangzhou/`](setup/website-guangzhou/) | Linux (阿里云 ECS) | 个人网站服务器，Ubuntu 22.04 + nginx |

## 工具配置（tools/）

| 目录 | 说明 |
|------|------|
| [`chatgpt/`](tools/chatgpt/) | [ChatGPT 桌面版](tools/chatgpt/chatgpt-desktop.md)个性化设置（含 ChatGPT、Codex、qy_crystal 自定义指令）、额外添加的插件和 Metabase MCP（模型上下文协议） |
| [`claude/`](tools/claude/) | Claude Code 与 Claude Desktop 3P 个性化配置（CLAUDE.md、settings.json、hooks、MCP、Brave web search 的 header helper 脚本） |
| [`cli/`](tools/cli/) | 命令行工具配置与技巧（`git.md` 含 SSH 配置、`summarize.md`） |
| [`cursor/`](tools/cursor/) | Cursor 模型偏好与 User Rules，含 MCP 配置 |
| [`macos/`](tools/macos/) | macOS 自定义短语（文本替换），见 `text-replacements.md` |
| [`skills/`](tools/skills/) | Agent Skills 清单、安装范围与更新方式 |

## 敏感信息检测

push / PR 时由 [`.github/workflows/gitleaks.yml`](.github/workflows/gitleaks.yml) 运行 gitleaks，规则见 [`.gitleaks.toml`](.gitleaks.toml)：默认规则（token、API key、私钥等）+ 账户 / 密码 / 邮箱明文检测，占位符（`<...>`、`$VAR`、`xxx`）和机器名不算。新增 `setup/<环境名>/` 时把环境名加进 `.gitleaks.toml` 的机器名白名单。

本地检查：`gitleaks git . -v`

## 常用维护命令

```bash
# oh-my-zsh
omz update

# Rust
rustup update

# Flutter
flutter upgrade

# Poetry
curl -sSL https://install.python-poetry.org | python3 -

# GitHub CLI
gh auth login
gh extension install github/gh-copilot
gh extension upgrade gh-copilot

# uv
curl -LsSf https://astral.sh/uv/install.sh | sh
uv self update
```
