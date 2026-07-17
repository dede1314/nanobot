# How to Configure Web Search for a nanobot AI Agent

# 如何为 nanobot AI Agent 配置网络搜索

nanobot includes built-in web search and web fetch tools. Search uses
DuckDuckGo by default and can be configured for API-backed or self-hosted
providers.

nanobot 包含内置的网络搜索和网络抓取工具。默认使用 DuckDuckGo 进行搜索，并且可以配置为基于 API 或自托管提供商。

## What you will build

## 你将构建什么

- web tools enabled in nanobot
- one search provider selected in the WebUI or `config.json`
- optional web fetch settings for page reading

- 在 nanobot 中启用网络工具
- 在 WebUI 或 `config.json` 中选择一个搜索提供商
- 为页面阅读设置可选的网络抓取配置

## When to use this

## 何时使用此功能

Configure web search when the agent needs current information, public web
research, source discovery, or page fetching during a task.

当代理需要最新信息、公共网络研究、源发现或在任务期间获取页面时，请配置网络搜索。

## Install

## 安装

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
nanobot agent -m "Hello!"
```

Web tools are enabled by default. Configure them only when you want a specific
provider, API key, proxy, fetch behavior, or SSRF allowlist.

网络工具默认已启用。仅在需要特定提供商、API 密钥、代理、抓取行为或 SSRF 白名单时才进行配置。

## Minimal working example

## 最小可行示例

For local interactive setup:

用于本地交互式设置：

1. Run `nanobot webui`.
2. Open **Settings → Web**.
3. Enable web search, choose a provider, and enter its API key if required.
4. Save and restart when prompted.
5. Ask a question that requires current information and inspect the cited sources.

1. 运行 `nanobot webui`。
2. 打开 **Settings → Web**。
3. 启用网络搜索，选择一个提供商，并在需要时输入其 API 密钥。
4. 按提示保存并重启。
5. 提出一个需要最新信息的问题并检查引用的来源。

For manual or deployment-managed config, use the default search provider:

对于手动或部署管理的配置，使用默认搜索提供商：

```json
{
  "tools": {
    "web": {
      "enable": true,
      "search": {
        "provider": "duckduckgo"
      }
    }
  }
}
```

Or use an API-backed provider:

或者使用基于 API 的提供商：

```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "brave",
        "apiKey": "${BRAVE_API_KEY}"
      }
    }
  }
}
```

Ask a question that requires current information and inspect the tool activity
in the WebUI or logs.

提出一个问题，该问题需要最新信息，并在 WebUI 或日志中检查工具活动。

## Production notes

## 生产环境说明

- Keep API keys in environment variables.
- Set `maxResults` when you need fewer or more search results per query.
- Set `tools.web.proxy` only to a proxy you trust.
- Use `fetch.useJinaReader: false` if you need local page conversion.

- 将 API 密钥保存在环境变量中。
- 当你希望每个查询返回较少或较多的搜索结果时，设置 `maxResults`。
- 仅将 `tools.web.proxy` 设置为值得信赖的代理。
- 如果你需要本地页面转换，请使用 `fetch.useJinaReader: false`。

## Security notes

## 安全说明

- Web fetch and HTTP MCP share an SSRF guard.
- Private, loopback, link-local, and cloud metadata addresses are blocked by
  default.
- Add `tools.ssrfWhitelist` only for narrow trusted CIDRs.
- Do not give public chat users unrestricted web and shell access without
  review.

- 网络抓取和 HTTP MCP 共享一个 SSRF 保护机制。
- 默认情况下，会阻止私有、回环、链路本地和云元数据地址。
- 仅为狭窄的可信 CIDR 添加 `tools.ssrfWhitelist`。
- 不要在未进行审查的情况下给予公开聊天用户无限制的网络和 shell 访问权限。

## Troubleshooting

## 故障排除

- If search returns no results, switch provider or check the provider API key.
- If fetch is blocked, inspect the target URL and SSRF whitelist.
- If a proxy changes network behavior, verify `NO_PROXY` and proxy settings.

- 如果搜索没有返回结果，请切换提供商或检查提供商的 API 密钥。
- 如果抓取被阻止，请检查目标 URL 和 SSRF 白名单。
- 如果代理改变了网络行为，请验证 `NO_PROXY` 和代理设置。

## Related nanobot docs

## 相关 nanobot 文档

- [Configuration: Web Tools](../configuration.md#web-tools)
- [Security](../configuration.md#security)
- [WebUI](../webui.md)

- [配置：Web 工具](../configuration.md#web-tools)
- [安全性](../configuration.md#security)
- [WebUI](../webui.md)
