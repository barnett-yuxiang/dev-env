# lalalalisa 环境描述

`lalalalisa` 是一台 HP Windows 11 个人电脑，日常开发主要在其 WSL2 子系统中进行。

## 基本信息

| 字段 | 值 |
|------|-----|
| 机型 | HP |
| 系统 | Windows 11 |
| 用途 | 个人开发机 |
| 开发环境 | WSL2（Ubuntu 24），见下文 |

## WSL2

WSL2 子系统为 Ubuntu 24，是主要的日常开发环境，shell 配置见 `wsl2.bashrc`（对应 WSL2 里的 `~/.bashrc`）。

### 安装现代 CLI 工具链

```bash
sudo apt install ripgrep jq fzf eza bat fd-find
```

这六个是现代 CLI 工具链的标配：`rg`、`fd`、`eza`、`bat` 分别替代 `grep`、`find`、`ls`、`cat`，`jq` 和 `fzf` 则填补原生 shell 的空白。

| 工具 | 作用 |
|------|------|
| `rg` (ripgrep) | 比 grep 快几个数量级的搜索工具，默认递归、自动忽略 `.gitignore` |
| `fd` | find 的现代替代，命令更简洁、默认忽略 `.gitignore` |
| `eza` | ls 的现代替代，支持 git 状态、图标、树形显示 |
| `bat` | cat 的现代替代，带语法高亮、行号、git diff 标注 |
| `jq` | 命令行 JSON 处理器，相当于 JSON 的 sed/awk |
| `fzf` | 模糊搜索过滤器，可接任何 stdin，常用来增强 Ctrl+R 历史搜索 |
