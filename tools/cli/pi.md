# Pi

https://github.com/earendil-works/pi

pi coding agent，npm 包 `@earendil-works/pi-coding-agent`。用户级配置在 `~/.pi/agent/`，字段说明见安装目录自带的 `docs/`（`configuration.md`、`settings.md`、`models.md`）。

## 安装

pi 自管理安装（managed install）：`~/bin/pi` 软链到 `~/.pi/agent/bin/pi`，各版本放在 `~/.pi/agent/install/releases/<version>/`。

## 认证

`/login` 选 provider，凭据存在 `~/.pi/agent/auth.json`，里面是 API key 和 OAuth token，不归档。目前登录了：

- `anthropic`：API key，用 new-api 的 key（和 Claude Code 同一个 gateway）
- `github-copilot`、`openrouter`：OAuth
- `deepseek`、`moonshotai-cn`：API key

## Models

`~/.pi/agent/models.json` — 只覆盖内置 `anthropic` provider 的 `baseUrl`，让它走 new-api；模型列表和认证仍用内置的，key 从 `auth.json` 读。

```json
{
  "$schema": "https://pi.dev/schemas/models.schema.json",
  "providers": {
    "anthropic": {
      "baseUrl": "https://new-api.iohubonline.club"
    }
  }
}
```

## Settings

`~/.pi/agent/settings.json`

```json
{
  "$schema": "https://pi.dev/schemas/settings.schema.json",
  "lastChangelogVersion": "<PI_VERSION>",
  "theme": "dark",

  "defaultProvider": "anthropic",
  "defaultModel": "claude-opus-5-5",
  "defaultThinkingLevel": "high",
  "enabledModels": [
    "anthropic/claude-opus-5-5",
    "anthropic/claude-sonnet-5-5",
    "github-copilot/claude-opus-5.5",
    "github-copilot/claude-sonnet-5.5"
  ],

  "notices": {
    "cacheMisses": true,
    "compactionCosts": true
  },

  "compaction": {
    "keepRecentTokens": 40000
  },

  "collapseChangelog": true,
  "terminal": {
    "showTerminalProgress": true
  }
}
```

- 默认模型 `anthropic/claude-opus-5-5`，thinking level 为 `high`（默认 `medium`）
- `enabledModels` 限定启动时可选和 `Ctrl+P` 轮换的模型。Copilot 的 model ID 用点号（`claude-opus-5.5`），anthropic 用连字符（`claude-opus-5-5`），不能混用
- `notices.cacheMisses`：prompt cache（提示缓存）大面积重新计费时提示，例如切模型、长时间空闲之后；`notices.compactionCosts`：显示 compaction 和 branch summary 的花费。两个默认都关
- `compaction.keepRecentTokens`：compaction 时最近 40000 token 原样保留、不做摘要，默认 20000
- `collapseChangelog`：升级后只显示精简 changelog
- `terminal.showTerminalProgress`：在终端 tab 上显示 OSC 9;4 进度
- `lastChangelogVersion`：pi 自己写入，记录上次显示过 changelog 的版本，新会话启动时只显示比它新的条目，不用手动改
