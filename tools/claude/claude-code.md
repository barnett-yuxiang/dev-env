# Claude Code

https://claude.com/download

## Claude Desktop 3P

在 Desktop 设置界面里配，落盘在 `~/Library/Application Support/Claude-3p/configLibrary/<id>.json`。这里只记配了哪些，不存完整 JSON：

- Inference：provider 为 `gateway`，Base URL 为 `https://new-api.iohubonline.club`，凭据用 static API key
- Chat 标签页关闭
- 模型：开启 model discovery，默认优先 1M context，默认 effort 为 `xhigh`
- 手动列出的模型：`claude-sonnet-5-5`、`claude-fable-5-2`、`claude-opus-5-5`、`claude-opus-4-6`，都开 1M 且默认用 1M；前三个是各自 family 的默认，effort 上限 `max`；`claude-opus-4-6` effort 上限 `xhigh`
- Opus 4.6 不是原生 1M，要靠 `supports1m` 显式打开，且取决于上游账号是否支持；Opus 4.7+、Sonnet 5+、Fable 默认就是 1M
- Connectors：两个，见下面
- Workspace：跳过 WebFetch preflight，egress 允许所有 host（`*`）；user content renderer URL 不配（设置界面里叫 Artifact preview iframe origin，不是填 API key 的地方）

### Connectors

- Brave web search：内置 Web search，provider 为 Brave，`web_search` 设为 allow。API key 不写进配置，由 header helper 脚本 [`brave-search-headers`](brave-search-headers) 从 `~/.zshrc.private` 读 `BRAVE_SEARCH_API_KEY`，输出 `{"X-Subscription-Token":"..."}`。脚本放到 `~/.local/bin/`，条目里设 `"headersHelper": "/Users/<USER>/.local/bin/brave-search-headers"`
- metabase-iohub：查询 Metabase 数据。HTTP transport，地址 `https://meta.iohubonline.club/api/metabase-mcp`，OAuth 用 DCR（动态客户端注册），默认开启

## Claude Code CLI

- Base URL、token、默认模型都写在 `~/.claude/settings.json` 的 `env`（见下面 Settings）
- Desktop 里的 Claude Code 也读 `~/.claude/settings.json`，但 provider / auth 由 Desktop 托管（`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`），`settings.json` 里的 `ANTHROPIC_BASE_URL`、`ANTHROPIC_AUTH_TOKEN` 不生效，走上面 Desktop 3P 配的 gateway

## Personalization

Custom instructions (`~/.claude/CLAUDE.md`)

```
Respond in Chinese. Keep professional and technical terms in their original English form.
For terms that may be difficult to understand, add a concise Chinese explanation in parentheses immediately after the term.
```

## Settings

`~/.claude/settings.json` — model / permissions / env / statusline

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "env": {
    "ANTHROPIC_BASE_URL": "https://new-api.iohubonline.club",
    "ANTHROPIC_AUTH_TOKEN": "<YOUR_ANTHROPIC_AUTH_TOKEN>",
    "CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS": "1",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "claude-opus-5-5[1m]",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "claude-sonnet-5-5[1m]",
    "ANTHROPIC_DEFAULT_FABLE_MODEL": "claude-fable-5-2[1m]"
  },
  "model": "opus[1m]",
  "enabledPlugins": {
    "postman@claude-plugins-official": true,
    "data-engineering@claude-plugins-official": true
  },
  "modelSettings": {
    "claude-opus-5-5": {
      "effortLevel": "high"
    },
    "claude-sonnet-5-5": {
      "effortLevel": "high"
    },
    "claude-fable-5-2": {
      "effortLevel": "high"
    }
  },
  "theme": "auto"
}
```

不设 `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1`：new-api 上有哪些模型是已知的，直接用 `ANTHROPIC_DEFAULT_*_MODEL` 指定，不需要自动发现。

## Custom slash commands

`~/.claude/commands/`

## Subagents

`~/.claude/agents/`

## Hooks

PreToolUse / PostToolUse etc.

## MCP servers

`claude mcp add` / `.mcp.json`
