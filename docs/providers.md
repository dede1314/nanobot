# Providers and Models

# 提供商与模型

Use this page when the first reply fails because of provider/model mismatch, or when you want to adapt the concrete setup example to a different provider. If you already know which provider you want and only need a pasteable setup, use [`provider-cookbook.md`](./provider-cookbook.md).

当首次回复因提供商/模型不匹配而失败时，或当你希望将具体的配置示例适配到不同的提供商时，使用此页面。如果你已经知道想要哪个提供商，并且只需要一个可直接粘贴的配置，请使用 [`provider-cookbook.md`](./provider-cookbook.md)。

For normal local setup, open **Settings → Models** in the WebUI to add provider credentials, create a model preset, and select the active model. Use the JSON below for manual deployments, local endpoints, provider-specific fields, or diagnosis.

对于常规本地设置，请在 WebUI 中打开 **设置 → 模型** 以添加提供商凭据、创建模型预设，并选择活动模型。对于手动部署、本地端点、特定提供商的字段或诊断，请使用下面的 JSON。

For every setup, answer three questions:

对于每个设置，回答三个问题：

1. Which provider owns the credential or endpoint?
2. What model name does that provider expect?
3. Does the provider need `apiKey`, `apiBase`, OAuth login, cloud credentials, or only a local server URL?

1. 哪个提供商拥有凭据或端点？
2. 该提供商期望的模型名称是什么？
3. 该提供商是否需要 `apiKey`、`apiBase`、OAuth 登录、云凭据，或者仅需要一个本地服务器 URL？

Prefer a named `modelPresets` entry for the model/provider pair, then select it with `agents.defaults.modelPreset`. Direct `agents.defaults.provider` and `agents.defaults.model` still work for existing configs, but presets make runtime `/model` switching and fallback chains clearer. Pin `provider` inside the preset while setting up; you can switch back to `"auto"` later.

优先为模型/提供商组合使用命名的 `modelPresets` 条目，然后使用 `agents.defaults.modelPreset` 选择它。对于现有配置，直接使用 `agents.defaults.provider` 和 `agents.defaults.model` 仍然有效，但预设能使运行时的 `/model` 切换和回退链更加清晰。在设置时将 `provider` 固定在预设内；你可以稍后将其切换回 `"auto"`。

## Choose a Provider Without Guessing

## 无需猜测选择提供商

The docs show concrete provider names so the JSON is copyable, not because nanobot ranks providers. Start from the service or endpoint you actually control:

文档显示具体的提供商名称是为了使 JSON 可复制，而不是因为 nanobot 对提供商进行排名。从你实际控制的某个服务或端点开始：

| If you have... | Configure... |
|---|---|
| An API key from a hosted provider or gateway | That provider's `providers.<name>.apiKey`, then a preset with that provider name and a model ID from that service. |
| An OpenCode Zen or Go key | `providers.opencodeZen.apiKey` or `providers.opencodeGo.apiKey`, then a preset with `provider: "opencode_zen"` or `provider: "opencode_go"`. |
| A company proxy or regional endpoint | The matching provider block plus `apiBase` if the proxy gives you a URL. |
| A local OpenAI-compatible server | A local provider block such as `ollama`, `vllm`, `lmStudio`, or `custom`, usually with `apiBase`. |
| An OAuth-based account | Run the matching `nanobot provider login ...` command, then select that provider explicitly in a preset. |
| No provider yet | Pick one outside nanobot based on account access, pricing, regional availability, privacy requirements, and the model IDs you need. Then come back with its key and model ID. |

| 如果你拥有... | 配置... |
|---|---|
| 来自托管提供商或网关的 API 密钥 | 该提供商的 `providers.<name>.apiKey`，然后是一个包含该提供商名称及其服务中模型 ID 的预设。 |
| OpenCode Zen 或 Go 密钥 | `providers.opencodeZen.apiKey` 或 `providers.opencodeGo.apiKey`，然后是一个包含 `provider: "opencode_zen"` 或 `provider: "opencode_go"` 的预设。 |
| 公司代理或区域端点 | 匹配的提供商块加上 `apiBase`（如果代理给你提供了一个 URL）。 |
| 本地 OpenAI 兼容服务器 | 一个本地提供商块，例如 `ollama`、`vllm`、`lmStudio` 或 `custom`，通常带有 `apiBase`。 |
| 基于 OAuth 的账户 | 运行匹配的 `nanobot provider login ...` 命令，然后在预设中明确选择该提供商。 |
| 尚无提供商 | 根据账户访问权限、定价、区域可用性、隐私要求和所需的模型 ID，在 nanobot 之外选择一个提供商。然后带着它的密钥和模型 ID 返回。 |

## Minimal Shape

## 最小结构

```json
{
  "providers": {
    "openrouter": {
      "apiKey": "sk-or-v1-xxx"
    }
  },
  "modelPresets": {
    "primary": {
      "provider": "openrouter",
      "model": "anthropic/claude-opus-4.5",
      "maxTokens": 8192,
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

The provider config gives nanobot credentials and endpoint details. The model preset names the provider/model pair. The agent defaults choose which named preset to use for normal turns. Replace the example provider and model together; mixing an API key from one provider with a model ID from another is the most common first-run failure.

提供商配置为 nanobot 提供凭据和端点详细信息。模型预设命名了提供商/模型组合。代理默认选择在常规回合中使用哪个命名预设。替换示例提供商和模型；将一个提供商的 API 密钥与另一个模型的模型 ID 混用是第一次运行中最常见的失败原因。

## Provider, Model, API Key, and Base URL

## 提供商、模型、API 密钥和基础 URL

These fields answer different questions:

这些字段回答不同的问题：

| Field | Where it lives | Meaning |
|---|---|---|
| `provider` | `modelPresets.<name>.provider` | Which nanobot provider adapter should send the request. |
| `model` | `modelPresets.<name>.model` | The model ID expected by that provider or gateway. |
| `apiKey` | `providers.<provider>.apiKey` | Credential for that provider. Use `${ENV_VAR}` for secrets. |
| `apiBase` | `providers.<provider>.apiBase` | HTTP base URL of the provider endpoint. |
| `proxy` | `providers.<provider>.proxy` | Optional HTTP proxy for this provider only. Supported for OpenAI-compatible providers and OpenAI Codex. |

| 字段 | 存放位置 | 含义 |
|---|---|---|
| `provider` | `modelPresets.<name>.provider` | nanobot 哪个提供商适配器应发送请求。 |
| `model` | `modelPresets.<name>.model` | 该提供商或网关期望的模型 ID。 |
| `apiKey` | `providers.<provider>.apiKey` | 该提供商的凭据。对于机密，请使用 `${ENV_VAR}`。 |
| `apiBase` | `providers.<provider>.apiBase` | 提供商端点的 HTTP 基础 URL。 |
| `proxy` | `providers.<provider>.proxy` | 仅为此提供商的可选 HTTP 代理。支持 OpenAI 兼容提供商和 OpenAI Codex。 |

You usually omit `apiBase` for hosted built-in providers such as OpenRouter, Anthropic direct, OpenAI direct, Groq, or Bedrock because nanobot knows their default endpoints. Set `apiBase` for `custom`, local OpenAI-compatible servers, provider proxies, regional endpoints, or subscription endpoints. Include the API version path when the endpoint requires it, for example `https://api.example.com/v1` or `http://localhost:11434/v1`.

对于托管的内置提供商（如 OpenRouter、Anthropic 直连、OpenAI 直连、Groq 或 Bedrock），你通常省略 `apiBase`，因为 nanobot 知道它们的默认端点。为 `custom`、本地 OpenAI 兼容服务器、提供商代理、区域端点或订阅端点设置 `apiBase`。当端点需要时包含 API 版本路径，例如 `https://api.example.com/v1` 或 `http://localhost:11434/v1`。

Use `proxy` when one provider must send HTTP traffic through a proxy without changing process-wide `HTTP_PROXY` / `HTTPS_PROXY`. This is supported for providers that use nanobot's OpenAI-compatible client, including `openai`, `custom`, named custom providers, OpenRouter-style gateways, local OpenAI-compatible servers, and similar registry entries. It is also supported for `openai_codex`, including Codex OAuth token exchange/refresh and Codex Responses API requests. Native provider backends such as `anthropic`, `bedrock`, `azure_openai`, and `github_copilot` reject `proxy`; use their endpoint-specific configuration instead.

当某个提供商必须通过代理发送 HTTP 流量且不更改进程范围的 `HTTP_PROXY` / `HTTPS_PROXY` 时，使用 `proxy`。这支持使用 nanobot 的 OpenAI 兼容客户端的提供商，包括 `openai`、`custom`、命名自定义提供商、OpenRouter 风格网关、本地 OpenAI 兼容服务器和类似的注册表条目。这也支持 `openai_codex`，包括 Codex OAuth 令牌交换/刷新和 Codex Responses API 请求。原生提供商后端（如 `anthropic`、`bedrock`、`azure_openai` 和 `github_copilot`）会拒绝 `proxy`；请改用其特定于端点的配置。

## Common Provider Patterns

## 常见提供商模式

### OpenRouter Gateway

### OpenRouter 网关

Gateway-style setup for model IDs served through OpenRouter.

用于通过 OpenRouter 提供的模型 ID 的网关式设置。

```json
{
  "providers": {
    "openrouter": {
      "apiKey": "${OPENROUTER_API_KEY}"
    }
  },
  "modelPresets": {
    "primary": {
      "provider": "openrouter",
      "model": "anthropic/claude-opus-4.5",
      "maxTokens": 8192,
      "contextWindowTokens": 65536
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "primary"
    }
  }
}
```

Use the model ID exactly as OpenRouter lists it.

请完全按照 OpenRouter 列出的模型 ID 使用。

### OpenCode Zen and Go

### OpenCode Zen 和 Go

OpenCode Zen and OpenCode Go are OpenCode-managed gateways for coding-agent models.
They share `OPENCODE_API_KEY`, but use separate provider config keys and default base
URLs in nanobot.

OpenCode Zen 和 OpenCode Go 是针对编码代理模型的 OpenCode 管理网关。
它们共享 `OPENCODE_API_KEY`，但在 nanobot 中使用单独的提供商配置键和默认基础
URL。

```json
{
  "providers": {
    "opencodeZen": {
      "apiKey": "${OPENCODE_API_KEY}"
    }
  },
  "modelPresets": {
    "primary": {
      "provider": "opencode_zen",
      "model": "opencode/deepseek-v4-pro",
      "maxTokens": 8192,
      "contextWindowTokens": 65536
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "primary"
    }
  }
}
```

For OpenCode Go, switch the provider block and preset:

对于 OpenCode Go，切换提供商块和预设：

```json
{
  "providers": {
    "opencodeGo": {
      "apiKey": "${OPENCODE_API_KEY}"
    }
  },
  "modelPresets": {
    "primary": {
      "provider": "opencode_go",
      "model": "opencode-go/deepseek-v4-flash",
      "maxTokens": 8192,
      "contextWindowTokens": 65536
    }
  }
}
```

OpenCode documents model IDs with `opencode/<model-id>` for Zen and
`opencode-go/<model-id>` for Go. nanobot accepts those prefixes and strips them
before sending the request to OpenCode. Use model IDs that OpenCode lists under
the `chat/completions` endpoint; models listed only under `responses`,
`messages`, or provider-specific endpoints are not handled by this
OpenAI-compatible provider path.

OpenCode 使用 `opencode/<model-id>` 为 Zen 文档模型 ID，使用 `opencode-go/<model-id>` 为 Go。
nanobot 接受这些前缀并在将请求发送到 OpenCode 之前将其
去除。使用 OpenCode 在 `
`chat/completions` 端点下列出的模型 ID；仅列在 `
`responses`、
`messages` 或提供商特定端点下的模型不被此
OpenAI 兼容提供商路径处理。

### Anthropic Direct

### Anthropic 直连

```json
{
  "providers": {
    "anthropic": {
      "apiKey": "${ANTHROPIC_API_KEY}"
    }
  },
  "modelPresets": {
    "primary": {
      "provider": "anthropic",
      "model": "claude-opus-4-5",
      "maxTokens": 8192,
      "contextWindowTokens": 200000
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "primary"
    }
  }
}
```

Anthropic direct uses the native Anthropic provider. Do not use an OpenRouter model ID unless the provider is OpenRouter.

Anthropic 直接使用原生 Anthropic 提供商。除非提供商是 OpenRouter，否则不要使用 OpenRouter 模型 ID。

If you use an Anthropic-compatible proxy, keep the provider as `anthropic` and override `apiBase`:

如果您使用 Anthropic 兼容代理，请将提供商保留为 `anthropic` 并覆盖 `apiBase`：

```json
{
  "providers": {
    "anthropic": {
      "apiKey": "${ANTHROPIC_API_KEY}",
      "apiBase": "https://anthropic-proxy.example.com"
    }
  },
  "modelPresets": {
    "primary": {
      "provider": "anthropic",
      "model": "claude-sonnet-4-5"
    }
  }
}
```

Arbitrary custom provider names are OpenAI-compatible only; they do not use the Anthropic Messages API request format.

任意自定义提供商名称仅支持 OpenAI 兼容；它们不使用 Anthropic Messages API 请求格式。

### OpenAI Direct

### OpenAI Direct

```json
{
  "providers": {
    "openai": {
      "apiKey": "${OPENAI_API_KEY}"
    }
  },
  "modelPresets": {
    "primary": {
      "provider": "openai",
      "model": "gpt-5",
      "maxTokens": 8192,
      "contextWindowTokens": 128000
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "primary"
    }
  }
}
```

`providers.openai.apiType` may be set when you need to force a specific OpenAI API surface. Other providers reject `apiType`; leave it unset outside `providers.openai`. Replace the model with a model ID available to your OpenAI account.

当您需要强制使用特定的 OpenAI API 表面时，可设置 `providers.openai.apiType`。其他提供商会拒绝 `apiType`；请在 `providers.openai` 之外将其保留为未设置。将模型替换为您 OpenAI 账户可用的模型 ID。

### Custom OpenAI-Compatible Endpoint

### 自定义 OpenAI 兼容端点

The `custom` provider fits one OpenAI-compatible endpoint that is not represented by a named provider.

`custom` 提供商适用于一个 OpenAI 兼容端点，该端点不由命名提供商表示。

```json
{
  "providers": {
    "custom": {
      "apiKey": "${CUSTOM_API_KEY}",
      "apiBase": "https://example.com/v1"
    }
  },
  "modelPresets": {
    "primary": {
      "provider": "custom",
      "model": "provider-model-name",
      "maxTokens": 8192,
      "contextWindowTokens": 65536
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "primary"
    }
  }
}
```

`custom` does not infer a default base URL. Set `apiBase`.

`custom` 不会推断默认基础 URL。请设置 `apiBase`。

If you have more than one custom OpenAI-compatible endpoint, give each endpoint its own provider key under `providers` and use that same key in the model preset. The key can be a name that makes sense in your environment, such as `companyProxy`, `tenant-a`, or `dev-local`.

如果您有多个自定义 OpenAI 兼容端点，请在 `providers` 下为每个端点分配一个提供商键，并在模型预设中使用相同的键。该键可以是您的环境中具有意义的名称，例如 `companyProxy`、`tenant-a` 或 `dev-local`。

```json
{
  "providers": {
    "companyProxy": {
      "apiKey": "${COMPANY_PROXY_API_KEY}",
      "apiBase": "https://llm-proxy.example.com/v1"
    },
    "tenant-a": {
      "apiBase": "https://tenant-a.example.com/v1"
    }
  },
  "modelPresets": {
    "company": {
      "provider": "companyProxy",
      "model": "gpt-4o-mini",
      "maxTokens": 8192,
      "contextWindowTokens": 65536
    },
    "tenantA": {
      "provider": "tenant-a",
      "model": "served-model-name",
      "maxTokens": 8192,
      "contextWindowTokens": 65536
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "company"
    }
  }
}
```

Custom provider keys are treated as direct OpenAI-compatible providers. `apiBase` is required because nanobot cannot know the endpoint URL. `apiKey` is optional for local servers or private proxies that do not require one. Choose a name that does not conflict with a built-in provider name or alias, such as `openai`, `openai-codex`, `github-copilot`, or `lm-studio`. Do not set `apiType` on custom provider keys; `apiType` is only for `providers.openai`.

自定义提供商键被视为直接 OpenAI 兼容提供商。必须设置 `apiBase`，因为 nanobot 无法知道端点 URL。对于不需要密钥的本地服务器或私有代理，`apiKey` 是可选的。请选择一个不会与内置提供商名称或别名冲突的名称，例如 `openai`、`openai-codex`、`github-copilot` 或 `lm-studio`。不要在自定义提供商键上设置 `apiType`；`apiType` 仅用于 `providers.openai`。

If your custom endpoint documents a nonstandard thinking toggle, set `providers.<name>.thinkingStyle` to `thinking_type`, `enable_thinking`, or `reasoning_split`; nanobot then maps `reasoningEffort` onto that provider-specific request body. Leave it unset for ordinary OpenAI-compatible endpoints.

如果您的自定义端点文档说明了一个非标准的思考开关，请将 `providers.<name>.thinkingStyle` 设置为 `thinking_type`、`enable_thinking` 或 `reasoning_split`；nanobot 然后会将 `reasoningEffort` 映射到该提供商特定的请求正文中。对于普通的 OpenAI 兼容端点，请将其保留为未设置。

This named custom provider path is not for Anthropic-compatible endpoints. For Anthropic-compatible proxies, use `providers.anthropic.apiBase` and set the preset provider to `anthropic`.

此命名自定义提供商路径不适用于 Anthropic 兼容端点。对于 Anthropic 兼容代理，请使用 `providers.anthropic.apiBase` 并将预设提供商设置为 `anthropic`。

### Ollama

### Ollama

Start Ollama separately, then point nanobot at the OpenAI-compatible endpoint.

请单独启动 Ollama，然后将 nanobot 指向 OpenAI 兼容端点。

```json
{
  "providers": {
    "ollama": {
      "apiBase": "http://localhost:11434/v1"
    }
  },
  "modelPresets": {
    "primary": {
      "provider": "ollama",
      "model": "llama3.2",
      "maxTokens": 4096,
      "contextWindowTokens": 32768
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "primary"
    }
  }
}
```

Most Ollama setups do not require an API key.

大多数 Ollama 设置不需要 API 密钥。

### vLLM or Other Local OpenAI-Compatible Server

### vLLM 或其他本地 OpenAI 兼容服务器

```json
{
  "providers": {
    "vllm": {
      "apiBase": "http://127.0.0.1:8000/v1",
      "apiKey": "EMPTY"
    }
  },
  "modelPresets": {
    "primary": {
      "provider": "vllm",
      "model": "served-model-name",
      "maxTokens": 8192,
      "contextWindowTokens": 65536
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "primary"
    }
  }
}
```

Some OpenAI-compatible local servers require any non-empty API key even when they do not validate it.

某些 OpenAI 兼容本地服务器要求提供任何非空 API 密钥，即使它们不会对其进行验证。

### LM Studio

### LM Studio

```json
{
  "providers": {
    "lmStudio": {
      "apiBase": "http://localhost:1234/v1"
    }
  },
  "modelPresets": {
    "primary": {
      "provider": "lm_studio",
      "model": "local-model",
      "maxTokens": 4096,
      "contextWindowTokens": 32768
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "primary"
    }
  }
}
```

Config keys may be camelCase or snake_case. Provider names in model presets should use the registry name, such as `lm_studio`.

配置键可以是 camelCase 或 snake_case。模型预设中的提供商名称应使用注册名称，例如 `lm_studio`。

### AWS Bedrock

### AWS Bedrock

Bedrock can use the AWS credential chain, profile, region, or Bedrock bearer token depending on your AWS setup.

Bedrock 可以使用 AWS 凭证链、配置文件、区域或 Bedrock 持有者令牌，具体取决于您的 AWS 设置。

```json
{
  "providers": {
    "bedrock": {
      "region": "us-east-1",
      "profile": "default"
    }
  },
  "modelPresets": {
    "primary": {
      "provider": "bedrock",
      "model": "bedrock/anthropic.claude-sonnet-4-5-20250929-v1:0",
      "maxTokens": 8192,
      "contextWindowTokens": 200000
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "primary"
    }
  }
}
```

See [`configuration.md#providers`](./configuration.md#providers) for Bedrock-specific notes.

有关 Bedrock 的具体说明，请参阅 [`configuration.md#providers`](./configuration.md#providers)。

### OAuth Providers

### OAuth 提供商

Some providers do not use API keys in `config.json`.

某些提供商不使用 `config.json` 中的 API 密钥。

For OpenAI Codex:

对于 OpenAI Codex：

```bash
nanobot provider login openai-codex --set-main
```

For GitHub Copilot:

对于 GitHub Copilot：

```bash
nanobot provider login github-copilot --set-main
```

Each command authenticates the selected provider and makes its current default model active. OAuth providers are not valid automatic fallbacks. See [`troubleshooting.md`](./troubleshooting.md#provider-and-model-problems) for proxy, headless-login, model-name, and config-key errors.

每个命令都会验证所选的提供者，并将其当前默认模型激活。OAuth 提供者不是有效的自动回退选项。有关代理、无头登录、模型名称和配置键错误的详细信息，请参阅 [`troubleshooting.md`](./troubleshooting.md#provider-and-model-problems)。

## Provider Resolution

## 提供者解析

The recommended path is a named preset selected by `agents.defaults.modelPreset`. The effective model parameters come from:

推荐路径是 `agents.defaults.modelPreset` 选择的命名预设。有效的模型参数来自：

1. the named `modelPresets` entry referenced by `agents.defaults.modelPreset`;
2. otherwise the implicit `default` preset built from `agents.defaults.model`, `provider`, `maxTokens`, `contextWindowTokens`, `temperature`, and related fields.

1. `agents.defaults.modelPreset` 引用的命名 `modelPresets` 条目；
2. 否则，使用 `agents.defaults.model`、`provider`、`maxTokens`、`contextWindowTokens`、`temperature` 和相关字段隐式构建的 `default` 预设。

Provider selection follows this practical rule:

提供者选择遵循以下实用规则：

- Explicit `provider` in the active preset or implicit default config wins.
- `provider: "auto"` tries model-name keywords, configured keys, local base URLs, and gateway providers.
- Gateway providers such as OpenRouter and AiHubMix can route many model families, so the model name must be valid for that gateway.
- Local providers should normally be explicit because generic local model names such as `llama3.2` do not always contain provider keywords.

- 活动预设中显式的 `provider` 或隐式默认配置中的 `provider` 胜出。
- `provider: "auto"` 尝试使用模型名称关键字、配置的密钥、本地基础 URL 和网关提供者。
- 诸如 OpenRouter 和 AiHubMix 等网关提供者可以路由许多模型系列，因此模型名称必须对该网关有效。
- 本地提供者通常应显式指定，因为通用的本地模型名称（如 `llama3.2`）并不总是包含提供者关键字。

### Model Name Prefixes

### 模型名称前缀

`family/model-name` does not always select provider `family`. Prefix-based provider inference only runs when the active provider is `"auto"`.

`family/model-name` 并不总是选择提供者 `family`。基于前缀的提供者推断仅在活动提供者为 `"auto"` 时运行。

- Explicit provider wins: `provider: "openrouter"` with `model: "anthropic/claude-sonnet-4.5"` calls OpenRouter, not Anthropic.
- With `provider: "auto"`, a prefix matching a configured built-in or named custom provider can select that provider. Named custom prefixes are stripped before request, so `companyProxy/gpt-4o-mini` is sent upstream as `gpt-4o-mini`.
- With an explicit named custom provider, the model is sent as written; `provider: "companyProxy"` with `model: "openai/gpt-4o-mini"` sends `openai/gpt-4o-mini` to `companyProxy`.

- 显式提供者胜出：使用 `provider: "openrouter"` 和 `model: "anthropic/claude-sonnet-4.5"` 会调用 OpenRouter，而不是 Anthropic。
- 使用 `provider: "auto"` 时，匹配已配置的内置或命名自定义提供者的前缀可以选择该提供者。命名自定义前缀会在请求前被剥离，因此 `companyProxy/gpt-4o-mini` 会以 `gpt-4o-mini` 的形式向上发送。
- 使用显式命名自定义提供者时，模型将按原样发送；使用 `provider: "companyProxy"` 和 `model: "openai/gpt-4o-mini"` 会将 `openai/gpt-4o-mini` 发送到 `companyProxy`。

Pin `provider` in presets when using gateway catalog IDs such as `anthropic/claude-sonnet-4.5`.

在使用网关目录 ID（如 `anthropic/claude-sonnet-4.5`）时，请在预设中固定 `provider`。

## Model Presets

## 模型预设

Model presets are the recommended model configuration surface. Use them when you want named model choices, runtime `/model` switching, or reusable fallback targets.

模型预设是推荐的模型配置接口。当您想要命名模型选择、运行时 `/model` 切换或可重用的回退目标时，请使用它们。

```json
{
  "modelPresets": {
    "fast": {
      "label": "Fast",
      "provider": "openrouter",
      "model": "anthropic/claude-sonnet-4.5",
      "maxTokens": 4096,
      "contextWindowTokens": 65536,
      "temperature": 0.1
    },
    "deep": {
      "label": "Deep",
      "provider": "anthropic",
      "model": "claude-opus-4-5",
      "maxTokens": 8192,
      "contextWindowTokens": 200000,
      "temperature": 0.1
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "fast"
    }
  }
}
```

The preset name `default` is reserved for the implicit `agents.defaults` settings. Do not define `modelPresets.default`; use `/model default` to return to the direct `agents.defaults.*` fields in older configs.

预设名称 `default` 保留用于隐式的 `agents.defaults` 设置。不要定义 `modelPresets.default`；使用 `/model default` 可在旧配置中返回到直接的 `agents.defaults.*` 字段。

## Fallback Models

## 回退模型

Fallbacks are useful for transient provider failures, rate limits, or model availability issues. Keep fallbacks compatible with the task size and tool use. Prefer fallback presets so each candidate has a name and a complete provider, model, generation, and context-window configuration.

回退对于临时提供者故障、速率限制或模型可用性问题很有用。保持回退与任务大小和工具使用兼容。首选回退预设，以便每个候选者都有名称和完整的提供者、模型、生成及上下文窗口配置。

```json
{
  "modelPresets": {
    "fast": {
      "label": "Fast",
      "provider": "openrouter",
      "model": "anthropic/claude-sonnet-4.5",
      "maxTokens": 4096,
      "contextWindowTokens": 65536,
      "temperature": 0.1
    },
    "deep": {
      "label": "Deep",
      "provider": "anthropic",
      "model": "claude-opus-4-5",
      "maxTokens": 8192,
      "contextWindowTokens": 200000,
      "temperature": 0.1
    },
    "localSmall": {
      "label": "Local Small",
      "provider": "ollama",
      "model": "llama3.2",
      "maxTokens": 4096,
      "contextWindowTokens": 32768,
      "temperature": 0.2
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "fast",
      "fallbackModels": ["deep", "localSmall"]
    }
  }
}
```

String entries in `fallbackModels` are preset names, not raw model names. nanobot tries them in order after the active preset. Each fallback preset uses its own `provider`, `model`, `maxTokens`, `contextWindowTokens`, `temperature`, and optional `reasoningEffort`.

`fallbackModels` 中的字符串条目是预设名称，而不是原始模型名称。nanobot 会在活动预设之后按顺序尝试这些回退。每个回退预设使用其自己的 `provider`、`model`、`maxTokens`、`contextWindowTokens`、`temperature` 和可选的 `reasoningEffort`。

Use inline fallback objects only when a model is not worth naming as a preset:

仅当模型不值得作为预设命名时，才使用内联回退对象：

```json
{
  "modelPresets": {
    "fast": {
      "provider": "openrouter",
      "model": "anthropic/claude-sonnet-4.5",
      "maxTokens": 4096,
      "contextWindowTokens": 65536
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "fast",
      "fallbackModels": [
        {
          "provider": "deepseek",
          "model": "deepseek-v4-pro",
          "maxTokens": 4096,
          "contextWindowTokens": 262144
        }
      ]
    }
  }
}
```

`fallbackModels` belongs under `agents.defaults`, not inside each preset. If fallback candidates use smaller context windows, nanobot builds context using the smallest window in the active chain so every candidate can receive the same prompt. See [`configuration.md#model-fallbacks`](./configuration.md#model-fallbacks) for failure conditions.

`fallbackModels` 属于 `agents.defaults` 之下，而不是在每个预设内部。如果回退候选者使用较小的上下文窗口，nanobot 会使用活动链中最小的窗口来构建上下文，以便每个候选者都能接收相同的提示。有关故障条件的详细信息，请参阅 [`configuration.md#model-fallbacks`](./configuration.md#model-fallbacks)。

## Quick Checks

## 快速检查

Run these before debugging a chat app:

在调试聊天应用之前，运行这些检查：

```bash
nanobot status
nanobot agent -m "Hello!"
```

If `nanobot agent -m "Hello!"` fails:

如果 `nanobot agent -m "Hello!"` 失败：

| Symptom | Likely cause |
|---|---|
| 401, unauthorized, invalid API key | Key is missing, expired, copied with whitespace, or stored under the wrong provider |
| model not found | Model ID does not exist for the selected provider or gateway |
| connection refused | Local provider server is not running or `apiBase` points to the wrong port |
| provider not found | The active preset uses a misspelled provider; use registry names such as `openrouter`, `anthropic`, `ollama`, `vllm`, `lm_studio` |
| works in CLI but not chat app | Provider is fine; debug gateway/channel setup in [`chat-apps.md`](./chat-apps.md) or [`troubleshooting.md`](./troubleshooting.md) |

| 症状 | 可能原因 |
|---|---|
| 401、未授权、无效 API 密钥 | 密钥缺失、过期、复制时带有空白字符，或存储在错误的提供者下 |
| 模型未找到 | 所选提供者或网关上不存在模型 ID |
| 连接被拒绝 | 本地提供者服务器未运行或 `apiBase` 指向错误的端口 |
| 提供者未找到 | 活动预设使用了拼写错误的提供者；请使用注册表名称，如 `openrouter`、`anthropic`、`ollama`、`vllm`、`lm_studio` |
| 在 CLI 中有效但在聊天应用中无效 | 提供者正常；请在 [`chat-apps.md`](./chat-apps.md) 或 [`troubleshooting.md`](./troubleshooting.md) 中调试网关/频道设置 |

For the complete provider table and advanced provider-specific notes, see [`configuration.md#providers`](./configuration.md#providers).

有关完整的提供者表格和高级提供者特定说明，请参阅 [`configuration.md#providers`](./configuration.md#providers)。
