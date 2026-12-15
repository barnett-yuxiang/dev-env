# sophia 环境描述

`sophia` 是一台 Apple Silicon（arm64）macOS 个人开发机。

这个目录主要记录这台设备的 shell、终端、SSH 和多语言开发工具链配置。

## 基本信息

| 字段 | 值 |
|------|-----|
| 机型 | MacBook Air (M3) |
| 芯片 | Apple M3 |
| 内存 | 24 GB |
| 系统 | macOS 27.2.1 |
| 架构 | Apple Silicon (arm64) |
| 用途 | 个人开发机 |
| 主要用户 | sophia |
| 包管理器 | Homebrew（`/opt/homebrew`） |
| 配置版本 | Native zsh config v0.2.1 |

## 包含配置文件

| 文件 | 说明 |
|------|------|
| `zshrc` | zsh 主配置，包含 oh-my-zsh、主题、插件、别名、函数和各语言开发环境初始化 |
| `zshrc.private` | 私有配置，例如 git 身份、Metabase 账号、Swagger Basic Auth、Brave Search API key 等敏感环境变量 |
| `zshenv` | 所有 zsh 会话都会加载的环境变量配置（加载 Cargo 环境） |
| `zprofile` | login shell 初始化配置（Homebrew `shellenv`） |
| `config.ghostty` | Ghostty 终端模拟器配置（字体、主题、窗口、滚动等） |

## Shell 环境

基于 [oh-my-zsh](https://github.com/ohmyzsh/ohmyzsh)，主题为 [Powerlevel10k](https://github.com/romkatv/powerlevel10k)（含 instant prompt）。

### 启用插件

| 插件 | 作用 |
|------|------|
| `git` | Git 常用别名与补全 |
| `poetry` | Poetry 命令补全 |
| `web-search` | 从终端发起浏览器搜索 |
| `zsh-autosuggestions` | 基于历史的命令自动建议 |
| `zsh-completions` | 补充第三方命令补全 |
| `zsh-syntax-highlighting` | 命令行语法高亮 |
| `zsh-history-substring-search` | 历史命令子串搜索 |

### 键位

`WORDCHARS` 去掉 `/`，Option+←/→、Ctrl-W 按路径段移动或删除，Option+→ 逐段接受 autosuggestion（→ 接受整条）。

## 已安装工具链

### 语言环境

| 语言 / 工具 | 说明 |
|------|------|
| Python（`pyenv` / `pyenv-virtualenv`） | 版本与虚拟环境管理 |
| `poetry` / `uv` | Python 依赖与项目管理 |
| Node（`nvm`） | Node.js 版本管理 |
| `bun` | JS 运行时与包管理器（含补全） |
| Go | `GOPATH=$HOME/go`、`GO111MODULE=on` |
| Rust（`cargo`） | 通过 `~/.cargo/env` 加载 |
| Ruby（`rbenv`） | Ruby 版本管理 |
| Java / Android SDK | `ANDROID_HOME` 及 platform-tools、cmdline-tools |

### AI CLI

| 工具 | 说明 |
|------|------|
| `claude` | Claude Code，New API 的 token、Base URL、默认模型写在 `~/.claude/settings.json` 的 `env`，见 [tools/claude/claude-code.md](../../tools/claude/claude-code.md) |
| `copilot` | GitHub Copilot CLI |
| `pi` | pi coding agent，anthropic provider 走 New API，配置见 [tools/cli/pi.md](../../tools/cli/pi.md) |

### Agent Skills

用 `npx skills` 管理，全局安装在 `~/.agents/skills`，软链到 `~/.claude/skills`：

| Skill | 来源 | 说明 |
|------|------|------|
| `humanizer` | [blader/humanizer](https://github.com/blader/humanizer) | 改写 AI 写作痕迹 |
| `find-skills` | [vercel-labs/skills](https://github.com/vercel-labs/skills) | 搜索、安装 skill |

项目级（`--project`）：`talk-with-ai` 使用 [mattpocock/skills](https://github.com/mattpocock/skills)，锁文件 `skills-lock.json` 随项目仓库提交。

### Claude Code Plugins

来自 `claude-plugins-official`，不走 `npx skills`：

| Plugin | 版本 | 说明 |
|------|------|------|
| `postman` | 2.0.1 | API 工程全流程 |
| `data-engineering` | 0.1.0 | Airflow / Astro / dbt 数据工程 |

### 其他

| 工具 | 作用 |
|------|------|
| `dev-garage` | 常用脚本与命令行工具集，已加入 `PATH`（[barnett-yuxiang/dev-garage](https://github.com/barnett-yuxiang/dev-garage)） |
| `brave-search-headers` | 放在 `~/.local/bin/`，从 `~/.zshrc.private` 读 `BRAVE_SEARCH_API_KEY`，给 Claude Desktop 3P 的 Web search 当 header helper，见 [tools/claude/claude-code.md](../../tools/claude/claude-code.md#connectors) |
| Docker Desktop | 提供 Docker CLI 补全 |
| Homebrew keg-only 依赖 | `curl`、`sqlite`、`zlib`，在 `zshrc` 中为编译导出 `PATH` / `LDFLAGS` / `CPPFLAGS` / `PKG_CONFIG_PATH` |

## 终端模拟器（Ghostty）

| 配置项 | 值 |
|------|-----|
| 字体 | MesloLGS Nerd Font Mono，13pt，`font-thicken` |
| 主题 | Catppuccin Mocha（固定暗色） |
| 标题栏 | `macos-titlebar-style = tabs` |
| 初始窗口 | 168 列 × 48 行 |
| 光标 | 不闪烁 |
| Scrollback | 约 50 MB |
| Option 键 | 左 Option 作为 Alt，右 Option 保留 macOS 行为 |
| 桌面通知 | 开启 |

## SSH 主机

| 别名 | 用途 |
|------|------|
| `github.com` | GitHub（`id_ed25519_github`） |
| `codeup.aliyun.com` | 阿里云 Codeup（`id_ed25519_codeup`） |
| `website-guangzhou` | 阿里云 ECS（广州），`root` 登录 |
| `openclaw-malaysia` | 阿里云 ECS（马来西亚），`ecs-user` 登录 |

所有主机均启用 `IdentitiesOnly`；远程主机设置 `ServerAliveInterval 60` 保活。完整的 `~/.ssh/config` 见 [tools/cli/git.md](../../tools/cli/git.md)。
