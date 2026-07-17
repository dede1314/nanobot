# How to Configure an OpenAI-Compatible Provider in nanobot

# 在 nanobot 中配置 OpenAI 兼容提供商

nanobot can call OpenAI-compatible model providers by configuring an `apiBase`,
optional `apiKey`, and a model preset that references that provider name.

nanobot 可以通过配置 `apiBase`、可选的 `apiKey` 和一个引用该提供商名称的模型预设来调用 OpenAI 兼容的模型提供商。

## What you will build

## 你将构建的内容

- a custom provider entry
- a model preset pointing at that provider
- one successful `nanobot agent` run

- 一个自定义提供商条目
- 一个指向该提供商的模型预设
- 一次成功的 `nanobot agent` 运行

## When to use this

## 何时使用

Use this for local or hosted services that expose OpenAI-compatible endpoints,
including internal gateways, local model servers, and provider proxies that are
not already named in nanobot.

此方法适用于暴露 OpenAI 兼容端点的本地或托管服务，包括内部网关、本地模型服务器以及尚未在 nanobot 中命名的提供商代理。

## Install

## 安装

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
```

Verify the endpoint responds before debugging nanobot:

在调试 nanobot 之前，请先验证端点是否响应：

```bash
curl -sS https://api.example.com/v1/models
```

## Minimal working example

## 最小可工作示例

Merge this into `~/.nanobot/config.json`:

将此合并到 `~/.nanobot/config.json` 中：

```json
{
  "providers": {
    "custom": {
      "apiKey": "${CUSTOM_API_KEY}",
      "apiBase": "https://api.example.com/v1"
    }
  },
  "modelPresets": {
    "primary": {
      "label": "Custom",
      "provider": "custom",
      "model": "provider-model-name",
      "maxTokens": 4096,
      "contextWindowTokens": 65536,
      "temperature": 0.1
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "primary"
    }
  }
}
```

Then run:

然后运行：

```bash
nanobot agent -m "Hello!"
```

## Production notes

## 生产环境注意事项

- Include the version path in `apiBase` when the service expects `/v1`.
- Use separate provider names for separate endpoints.
- Use a placeholder key such as `EMPTY` only when the endpoint requires a
  non-empty key but does not validate it.
- Leave `apiType` unset for OpenAI-compatible custom endpoints.

- 在服务期望 `/v1` 时，将版本路径包含在 `apiBase` 中。
- 为不同的端点使用不同的提供商名称。
- 仅当端点需要非空密钥但不验证时，才使用像 `EMPTY` 这样的占位符密钥。
- 对于 OpenAI 兼容的自定义端点，请保持 `apiType` 未设置。

## Security notes

## 安全注意事项

- Keep provider keys in environment variables.
- Treat internal model gateways as sensitive network services.
- Do not point nanobot at untrusted proxy endpoints for private workspaces.

- 将提供商密钥保存在环境变量中。
- 将内部模型网关视为敏感网络服务。
- 不要将 nanobot 指向私有工作空间的不可信代理端点。

## Troubleshooting

## 故障排除

- If `curl /models` fails, fix the provider endpoint before changing nanobot.
- If nanobot says the model is unknown, check the model ID expected by the
  provider.
- If auth fails, confirm whether the provider wants Bearer auth and whether the
  key is present in the environment that starts nanobot.

- 如果 `curl /models` 失败，请在更改 nanobot 之前先修复提供商端点。
- 如果 nanobot 表示模型未知，请检查提供商期望的模型 ID。
- 如果认证失败，请确认提供商是否需要 Bearer 认证，以及密钥是否存在于启动 nanobot 的环境中。

## Related nanobot docs

## 相关 nanobot 文档

- [Provider Cookbook: Custom OpenAI-Compatible Provider](../provider-cookbook.md#recipe-custom-openai-compatible-provider)
- [Providers: Custom OpenAI-Compatible Endpoint](../providers.md#custom-openai-compatible-endpoint)
- [OpenAI-Compatible Agent API](./openai-compatible-agent-api.md)

- [提供商食谱：自定义 OpenAI 兼容提供商](../provider-cookbook.md#recipe-custom-openai-compatible-provider)
- [提供商：自定义 OpenAI 兼容端点](../providers.md#custom-openai-compatible-endpoint)
- [OpenAI 兼容智能体 API](./openai-compatible-agent-api.md)
