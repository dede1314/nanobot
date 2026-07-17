# Provider Cookbook

# 提供者食谱

This page is for cases where you already know what you want to connect and need a pasteable setup. Each recipe shows what to set, what to run, and what a failure usually means.

本页面适用于您已经知道想要连接什么，并且需要可粘贴配置的情况。每个食谱展示了要设置的内容、要运行的命令，以及失败通常意味着什么。

If this is your first install and terminal commands are new to you, start with [`start-without-technical-background.md`](./start-without-technical-background.md). If you want the field-by-field explanation, read [`providers.md`](./providers.md) and then [`configuration.md#providers`](./configuration.md#providers).

如果您是第一次安装，且终端命令对您来说很新，请从 [`start-without-technical-background.md`](./start-without-technical-background.md) 开始。如果您想要逐字段解释，请阅读 [`providers.md`](./providers.md)，然后阅读 [`configuration.md#providers`](./configuration.md#providers)。

Most examples below are snippets to merge into `~/.nanobot/config.json`. Keep any existing sections you still need, and replace placeholder keys such as `${OPENROUTER_API_KEY}` with environment-variable references or real values only on your own machine.

下面的示例主要是要合并到 `~/.nanobot/config.json` 中的代码片段。保留任何您仍然需要的现有部分，并在您自己的机器上将占位符密钥（例如 `${OPENROUTER_API_KEY}`）替换为环境变量引用或真实值。

Recipes are examples, not rankings. Pick the recipe that matches the credential, endpoint, and model ID you already intend to use.

食谱只是示例，而非排名。选择与您已经打算使用的凭据、端点和模型 ID 匹配的食谱。

## Choose a Recipe

## 选择一个食谱

Match the recipe to the credential or endpoint you already have:

将食谱与您已经拥有的凭据或端点进行匹配：

| What you have | Recipe | Must match |
|---|---|---|
| A gateway key and model IDs that include a model family path, such as `provider/model-name` | [OpenRouter Gateway](#recipe-openrouter-gateway) | API key, provider config key, preset provider, and gateway model ID |
| An OpenCode Zen or Go key | [OpenCode Zen or Go](#recipe-opencode-zen-or-go) | `OPENCODE_API_KEY`, the Zen/Go provider key, and a model ID from the matching OpenCode endpoint |
| An OpenAI platform API key and OpenAI model ID | [OpenAI Direct](#recipe-openai-direct) | `OPENAI_API_KEY`, `provider: "openai"`, and an OpenAI model available to that account |
| An Anthropic API key and Anthropic model ID | [Anthropic Direct](#recipe-anthropic-direct) | `ANTHROPIC_API_KEY`, `provider: "anthropic"`, and a non-gateway model ID |
| A Kimi Coding Plan key | [Kimi Coding Plan](#recipe-kimi-coding-plan) | `KIMI_CODING_API_KEY`, `provider: "kimi_coding"`, and `model: "kimi-for-coding"` |
| An OpenAI-compatible `/v1` endpoint that is not a named nanobot provider | [Custom OpenAI-Compatible Provider](#recipe-custom-openai-compatible-provider) | `apiBase`, optional API key, and the model ID served by that endpoint |
| Ollama already running locally | [Ollama Local Model](#recipe-ollama-local-model) | Ollama `apiBase`, pulled model name, and local server availability |
| vLLM, LM Studio, or another local OpenAI-compatible server | [vLLM or LM Studio](#recipe-vllm-or-lm-studio) | Local `/v1` base URL, any required key, and served model name |
| A primary model plus one or more backups | [Fallback Presets](#recipe-fallback-presets) | Named presets in `modelPresets`, referenced from `agents.defaults.fallbackModels` |
| A working agent and a Langfuse project | [Langfuse Tracing](#recipe-langfuse-tracing) | Langfuse env vars in the same process environment that starts nanobot |

| 您拥有 | 食谱 | 必须匹配 |
|---|---|---|
| 包含模型家族路径的网关密钥和模型 ID，例如 `provider/model-name` | [OpenRouter Gateway](#recipe-openrouter-gateway) | API 密钥、提供者配置密钥、预设提供者以及网关模型 ID |
| OpenCode Zen 或 Go 密钥 | [OpenCode Zen 或 Go](#recipe-opencode-zen-or-go) | `OPENCODE_API_KEY`、Zen/Go 提供者密钥以及来自匹配的 OpenCode 端点的模型 ID |
| OpenAI 平台 API 密钥和 OpenAI 模型 ID | [OpenAI 直连](#recipe-openai-direct) | `OPENAI_API_KEY`、`provider: "openai"` 以及该账户可用的 OpenAI 模型 |
| Anthropic API 密钥和 Anthropic 模型 ID | [Anthropic 直连](#recipe-anthropic-direct) | `ANTHROPIC_API_KEY`、`provider: "anthropic"` 以及非网关模型 ID |
| Kimi 编码计划密钥 | [Kimi 编码计划](#recipe-kimi-coding-plan) | `KIMI_CODING_API_KEY`、`provider: "kimi_coding"` 以及 `model: "kimi-for-coding"` |
| OpenAI 兼容的 `/v1` 端点，但不是命名提供者 nanobot | [自定义 OpenAI 兼容提供者](#recipe-custom-openai-compatible-provider) | `apiBase`、可选的 API 密钥以及该端点提供的模型 ID |
| Ollama 已在本地运行 | [Ollama 本地模型](#recipe-ollama-local-model) | Ollama `apiBase`、已拉取的模型名称以及本地服务器可用性 |
| vLLM、LM Studio 或另一个本地 OpenAI 兼容服务器 | [vLLM 或 LM Studio](#recipe-vllm-or-lm-studio) | 本地 `/v1` 基础 URL、任何必需的密钥以及提供的模型名称 |
| 主模型加上一个或多个备份 | [故障转移预设](#recipe-fallback-presets) | `modelPresets` 中的命名预设，从 `agents.defaults.fallbackModels` 引用 |
| 一个工作的代理和一个 Langfuse 项目 | [Langfuse 追踪](#recipe-langfuse-tracing) | 与启动 nanobot 的同一进程环境中相同的 Langfuse 环境变量 |

## How to Use a Recipe

## 如何使用食谱

1. Install nanobot and run `nanobot onboard` once so `~/.nanobot/config.json` exists. Use `nanobot onboard --wizard` if you prefer prompts over hand-editing JSON.
2. Put secrets in environment variables when possible.
3. Merge the recipe snippet into `~/.nanobot/config.json`.
4. Run `nanobot status`.
5. Run `nanobot agent -m "Hello!"`.
6. If the CLI works, then connect WebUI, gateway, or chat apps.

1. 安装 nanobot 并运行一次 `nanobot onboard`，以便 `~/.nanobot/config.json` 存在。如果您更喜欢提示而非手动编辑 JSON，请使用 `nanobot onboard --wizard`。
2. 在可能的情况下将密钥放入环境变量中。
3. 将食谱代码片段合并到 `~/.nanobot/config.json` 中。
4. 运行 `nanobot status`。
5. 运行 `nanobot agent -m "Hello!"`。
6. 如果 CLI 工作正常，那么连接 WebUI、网关或聊天应用。

The active model should normally come from `agents.defaults.modelPreset`, and that name should point to an entry in `modelPresets`. Direct `agents.defaults.provider` and `agents.defaults.model` still work for older configs, but presets are easier to switch and easier to reuse as fallbacks.

活动模型通常应来自 `agents.defaults.modelPreset`，该名称应指向 `modelPresets` 中的一个条目。直接使用 `agents.defaults.provider` 和 `agents.defaults.model` 仍适用于旧配置，但预设更容易切换，也更容易作为故障转移重用。

## Secret Setup

## 密钥设置

Environment variables keep API keys out of the config file.

环境变量将 API 密钥保留在配置文件之外。

Use the variable name shown by the recipe you picked. The commands below use `OPENROUTER_API_KEY` only as an example; an OpenAI direct recipe uses `OPENAI_API_KEY`, an Anthropic direct recipe uses `ANTHROPIC_API_KEY`, and a custom endpoint can use any variable name you reference in `config.json`.

使用您选择的食谱显示的变量名。下面的命令仅使用 `OPENROUTER_API_KEY` 作为示例；OpenAI 直连食谱使用 `OPENAI_API_KEY`，Anthropic 直连食谱使用 `ANTHROPIC_API_KEY`，自定义端点可以使用您在 `config.json` 中引用的任何变量名。

**macOS / Linux**

**macOS / Linux**

```bash
export OPENROUTER_API_KEY="sk-or-v1-..."
nanobot agent -m "Hello!"
```

**Windows PowerShell**

**Windows PowerShell**

```powershell
$env:OPENROUTER_API_KEY = "sk-or-v1-..."
nanobot agent -m "Hello!"
```

Environment variables set this way apply only to the current terminal. For long-running services such as systemd, Docker, LaunchAgent, or a remote shell, set the variables in that service environment before starting nanobot.

通过这种方式设置的环境变量仅适用于当前终端。对于 systemd、Docker、LaunchAgent 或远程 shell 等长运行服务，请在启动 nanobot 之前在该服务环境中设置变量。

## Recipe: OpenRouter Gateway

## 食谱：OpenRouter 网关

This recipe applies when one API key routes many hosted model families.

当使用一个 API 密钥路由多个托管模型家族时，适用此食谱。

```json
{
  "providers": {
    "openrouter": {
      "apiKey": "${OPENROUTER_API_KEY}"
    }
  },
  "modelPresets": {
    "primary": {
      "label": "Primary",
      "provider": "openrouter",
      "model": "anthropic/claude-sonnet-4.5",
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

Verify:

验证：

```bash
nanobot status
nanobot agent -m "Hello!"
```

If this fails with `401` or `unauthorized`, check that `OPENROUTER_API_KEY` is visible in the same terminal or service that starts nanobot. If it fails with `model not found`, choose a model ID that OpenRouter lists for your account.

如果以 `401` 或 `unauthorized` 失败，请检查 `OPENROUTER_API_KEY` 是否在启动 nanobot 的同一个终端或服务中可见。如果以 `model not found` 失败，请选择一个 OpenRouter 为您的账户列出的模型 ID。

## Recipe: OpenCode Zen or Go

## 食谱：OpenCode Zen 或 Go

This recipe applies when your credential comes from OpenCode Zen or OpenCode Go.
Both providers use `OPENCODE_API_KEY`; pick the provider block that matches the
subscription or balance you want to use.

当您的凭据来自 OpenCode Zen 或 OpenCode Go 时，适用此食谱。
两个提供者都使用 `OPENCODE_API_KEY`；选择与您想要使用的订阅或余额匹配的提供者块。

OpenCode Zen:

OpenCode Zen:

OpenCode Zen：

```json
{
  "providers": {
    "opencodeZen": {
      "apiKey": "${OPENCODE_API_KEY}"
    }
  },
  "modelPresets": {
    "primary": {
      "label": "OpenCode Zen",
      "provider": "opencode_zen",
      "model": "opencode/deepseek-v4-pro",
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

OpenCode Go:

OpenCode Go：

```json
{
  "providers": {
    "opencodeGo": {
      "apiKey": "${OPENCODE_API_KEY}"
    }
  },
  "modelPresets": {
    "primary": {
      "label": "OpenCode Go",
      "provider": "opencode_go",
      "model": "opencode-go/deepseek-v4-flash",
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

Verify:

验证：

```bash
nanobot status
nanobot agent -m "Hello!"
```

OpenCode's docs list models across multiple endpoint types. The `opencode_zen`
and `opencode_go` providers in nanobot use the OpenAI-compatible
`chat/completions` path. If a model fails with `model not found` or an endpoint
shape error, choose a model that OpenCode lists under `chat/completions` for the
matching Zen or Go endpoint.

OpenCode 的文档列出了多种端点类型的模型。nanobot 中的 `opencode_zen` 和 `opencode_go` 提供商使用 OpenAI 兼容的 `chat/completions` 路径。如果一个模型因 `model not found` 或端点形状错误而失败，请选择一个 OpenCode 列在匹配的 Zen 或 Go 端点的 `chat/completions` 下的模型。

## Recipe: OpenAI Direct

## 配方：OpenAI 直连

This recipe applies when you have an OpenAI API key and want to call OpenAI directly instead of through a gateway.

此配方适用于你拥有 OpenAI API 密钥并希望直接调用 OpenAI 而不是通过网关的情况。

```json
{
  "providers": {
    "openai": {
      "apiKey": "${OPENAI_API_KEY}"
    }
  },
  "modelPresets": {
    "primary": {
      "label": "OpenAI",
      "provider": "openai",
      "model": "gpt-5",
      "maxTokens": 4096,
      "contextWindowTokens": 128000,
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

Verify:

验证：

```bash
OPENAI_API_KEY="sk-..." nanobot agent -m "Hello!"
```

If your shell cannot use inline environment variables, set `OPENAI_API_KEY` first and then run `nanobot agent -m "Hello!"`. If the provider rejects `apiType`, remove `apiType` unless you are using a documented OpenAI-specific mode.

如果 Shell 无法使用内联环境变量，请先设置 `OPENAI_API_KEY`，然后运行 `nanobot agent -m "Hello!"`。如果提供商拒绝 `apiType`，除非你使用的是记录在案的 OpenAI 专用模式，否则请移除 `apiType`。

## Recipe: Anthropic Direct

## 配方：Anthropic 直连

This recipe applies when your key comes from Anthropic and your model name is an Anthropic model ID, not an OpenRouter model path.

此配方适用于你的密钥来自 Anthropic 且模型名称是 Anthropic 模型 ID，而不是 OpenRouter 模型路径的情况。

```json
{
  "providers": {
    "anthropic": {
      "apiKey": "${ANTHROPIC_API_KEY}"
    }
  },
  "modelPresets": {
    "primary": {
      "label": "Anthropic",
      "provider": "anthropic",
      "model": "claude-sonnet-4-5",
      "maxTokens": 4096,
      "contextWindowTokens": 200000,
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

Verify:

验证：

```bash
ANTHROPIC_API_KEY="sk-ant-..." nanobot agent -m "Hello!"
```

If you copied a model name such as `anthropic/claude-sonnet-4.5`, that is a gateway-style model path and belongs under `provider: "openrouter"`, not `provider: "anthropic"`.

如果你复制了模型名称，例如 `anthropic/claude-sonnet-4.5`，那是网关风格的模型路径，应放在 `provider: "openrouter"` 下，而不是 `provider: "anthropic"`。

If you use an Anthropic-compatible proxy, keep the preset provider as `anthropic` and set `providers.anthropic.apiBase`:

如果你使用 Anthropic 兼容代理，请保持预设提供商为 `anthropic` 并设置 `providers.anthropic.apiBase`：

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
      "label": "Anthropic proxy",
      "provider": "anthropic",
      "model": "claude-sonnet-4-5",
      "maxTokens": 4096,
      "contextWindowTokens": 200000,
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

Do not configure Anthropic-compatible endpoints as arbitrary custom provider names; named custom providers use the OpenAI-compatible request format.

不要将 Anthropic 兼容端点配置为任意的自定义提供商名称；命名自定义提供商使用 OpenAI 兼容的请求格式。

## Recipe: Kimi Coding Plan

## 配方：Kimi Coding Plan

This recipe applies when your key comes from Kimi's Coding Plan endpoint. Nanobot uses a dedicated `kimi_coding` provider for this Anthropic Messages API endpoint; do not configure it as a generic `custom` provider.

此配方适用于你的密钥来自 Kimi 的 Coding Plan 端点的情况。Nanobot 为此 Anthropic Messages API 端点使用专用的 `kimi_coding` 提供商；不要将其配置为通用的 `custom` 提供商。

```json
{
  "providers": {
    "kimiCoding": {
      "apiKey": "${KIMI_CODING_API_KEY}"
    }
  },
  "modelPresets": {
    "kimiCoding": {
      "label": "Kimi Coding",
      "provider": "kimi_coding",
      "model": "kimi-for-coding",
      "maxTokens": 4096,
      "temperature": 0.1
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "kimiCoding"
    }
  }
}
```

Verify:

验证：

```bash
nanobot status
nanobot agent -m "Hello!"
```

The default base URL is `https://api.kimi.com/coding/v1`. This endpoint requires a Claude-compatible `User-Agent`; nanobot sends `claude-code/0.1.0` by default. If your account requires a different value, override it with `providers.kimiCoding.extraHeaders.User-Agent`.

默认基础 URL 是 `https://api.kimi.com/coding/v1`。该端点需要 Claude 兼容的 `User-Agent`；nanobot 默认发送 `claude-code/0.1.0`。如果你的账户需要不同的值，请使用 `providers.kimiCoding.extraHeaders.User-Agent` 覆盖它。

## Recipe: Custom OpenAI-Compatible Provider

## 配方：自定义 OpenAI 兼容提供商

This recipe applies to an OpenAI-compatible service that is not a named nanobot provider.

此配方适用于不是命名 nanobot 提供商的 OpenAI 兼容服务。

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

Verify the endpoint before blaming nanobot:

在责怪 nanobot 之前，先验证端点：

```bash
curl -sS https://api.example.com/v1/models
nanobot agent -m "Hello!"
```

`apiBase` is the HTTP base URL, not the model name. Include the version path when the service expects it, such as `/v1`. If the service requires a non-empty key but does not validate it, use a placeholder such as `"apiKey": "EMPTY"`.

`apiBase` 是 HTTP 基础 URL，而不是模型名称。如果服务期望，请包含版本路径，例如 `/v1`。如果服务需要非空密钥但不对其进行验证，请使用占位符，例如 `"apiKey": "EMPTY"`。

For multiple custom endpoints, do not overload the single `custom` block. Name each endpoint under `providers` and reference that same name from the preset:

对于多个自定义端点，不要重载单个 `custom` 块。请在 `providers` 下为每个端点命名，并在预设中引用相同的名称：

```json
{
  "providers": {
    "workProxy": {
      "apiKey": "${WORK_PROXY_API_KEY}",
      "apiBase": "https://proxy.example.com/v1"
    },
    "lab-local": {
      "apiBase": "http://127.0.0.1:8000/v1"
    }
  },
  "modelPresets": {
    "work": {
      "label": "Work proxy",
      "provider": "workProxy",
      "model": "gpt-4o-mini",
      "maxTokens": 4096,
      "contextWindowTokens": 65536,
      "temperature": 0.1
    },
    "lab": {
      "label": "Lab local",
      "provider": "lab-local",
      "model": "served-model-name",
      "maxTokens": 4096,
      "contextWindowTokens": 65536,
      "temperature": 0.1
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "work"
    }
  }
}
```

These custom names behave like direct OpenAI-compatible providers: `apiBase` is required, `apiKey` is optional when the endpoint allows anonymous or placeholder credentials, and `apiType` should be left unset. They do not support Anthropic-compatible endpoints; use the `anthropic` provider with `apiBase` for that case.

这些自定义名称的行为类似于直接 OpenAI 兼容提供商：`apiBase` 是必需的，如果端点允许匿名或占位符凭据，则 `apiKey` 是可选的，并且 `apiType` 应保持未设置。它们不支持 Anthropic 兼容端点；对于这种情况，请使用带有 `apiBase` 的 `anthropic` 提供商。

## Recipe: Ollama Local Model

## 配方：Ollama 本地模型

This recipe applies when Ollama is already installed and the model has been pulled locally.

此配方适用于已安装 Ollama 且模型已本地拉取的情况。

```bash
ollama serve
ollama pull llama3.2
```

```json
{
  "providers": {
    "ollama": {
      "apiBase": "http://localhost:11434/v1"
    }
  },
  "modelPresets": {
    "local": {
      "label": "Local",
      "provider": "ollama",
      "model": "llama3.2",
      "maxTokens": 2048,
      "contextWindowTokens": 32768,
      "temperature": 0.2
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "local"
    }
  }
}
```

Verify:

验证：

```bash
curl -sS http://localhost:11434/v1/models
nanobot agent -m "Hello!"
```

If you see `connection refused`, Ollama is not running or `apiBase` points to the wrong port. If the response is very slow, try a smaller local model or lower `contextWindowTokens`.

如果您看到 `connection refused`，说明 Ollama 未运行或 `apiBase` 指向了错误的端口。如果响应非常缓慢，请尝试较小的本地模型或降低 `contextWindowTokens`。

## Recipe: vLLM or LM Studio

## 食谱：vLLM 或 LM Studio

This recipe applies when a local server exposes an OpenAI-compatible `/v1` API.

当本地服务器公开了一个 OpenAI 兼容的 `/v1` API 时，适用此食谱。

```json
{
  "providers": {
    "vllm": {
      "apiBase": "http://127.0.0.1:8000/v1",
      "apiKey": "EMPTY"
    }
  },
  "modelPresets": {
    "local": {
      "label": "Local",
      "provider": "vllm",
      "model": "served-model-name",
      "maxTokens": 4096,
      "contextWindowTokens": 65536,
      "temperature": 0.2
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "local"
    }
  }
}
```

For LM Studio, use its local base URL and provider name:

对于 LM Studio，请使用其本地基础 URL 和提供者名称：

```json
{
  "providers": {
    "lmStudio": {
      "apiBase": "http://localhost:1234/v1"
    }
  },
  "modelPresets": {
    "local": {
      "label": "LM Studio",
      "provider": "lm_studio",
      "model": "local-model",
      "maxTokens": 2048,
      "contextWindowTokens": 32768
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "local"
    }
  }
}
```

The config key can be `lmStudio` or `lm_studio`, but the preset provider should use the registry name `lm_studio`.

配置键可以是 `lmStudio` 或 `lm_studio`，但预设提供者应使用注册表名称 `lm_studio`。

## Recipe: Fallback Presets

## 食谱：回退预设

This recipe applies when one provider sometimes rate-limits, one model is expensive, or you want a local backup.

当某个提供者有时会进行速率限制、某个模型很昂贵，或者您需要一个本地备份时，适用此食谱。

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
      "model": "claude-sonnet-4-5",
      "maxTokens": 4096,
      "contextWindowTokens": 200000,
      "temperature": 0.1
    },
    "local": {
      "label": "Local",
      "provider": "ollama",
      "model": "llama3.2",
      "maxTokens": 2048,
      "contextWindowTokens": 32768,
      "temperature": 0.2
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "fast",
      "fallbackModels": ["deep", "local"]
    }
  }
}
```

`fallbackModels` belongs under `agents.defaults`. String entries are preset names, not raw model names. nanobot tries the active preset first, then the fallback presets in order.

`fallbackModels` 属于 `agents.defaults`。字符串条目是预设名称，而非原始模型名称。nanobot 会先尝试活动预设，然后按顺序尝试回退预设。

Keep fallback candidates realistic. If the local fallback has a smaller context window, nanobot must build context that fits the smallest window in the active chain.

请保持回退候选方案切合实际。如果本地回退的上下文窗口较小，nanobot 必须构建适应活动链中最小窗口的上下文。

## Recipe: Langfuse Tracing

## 食谱：Langfuse 追踪

This recipe applies after the agent works and you want observability for OpenAI-compatible provider calls.

在代理正常工作后，且您希望为 OpenAI 兼容的提供者调用提供可观测性时，适用此食谱。

Install the optional package in the same Python environment that runs nanobot:

在运行 nanobot 的同一 Python 环境中安装可选包：

```bash
python -m pip install langfuse
```

Set the environment variables before starting nanobot:

在启动 nanobot 之前设置环境变量：

```bash
export LANGFUSE_SECRET_KEY="sk-lf-..."
export LANGFUSE_PUBLIC_KEY="pk-lf-..."
export LANGFUSE_BASE_URL="https://cloud.langfuse.com"
nanobot agent -m "Hello!"
```

PowerShell:

PowerShell：

```powershell
$env:LANGFUSE_SECRET_KEY = "sk-lf-..."
$env:LANGFUSE_PUBLIC_KEY = "pk-lf-..."
$env:LANGFUSE_BASE_URL = "https://cloud.langfuse.com"
nanobot agent -m "Hello!"
```

Langfuse is not a model provider in `config.json`. It is configured through environment variables and traces supported OpenAI-compatible provider calls. Native providers that do not use that client path may not produce Langfuse OpenAI-wrapper traces.

Langfuse 不是 `config.json` 中的模型提供者。它通过环境变量进行配置，并追踪支持 OpenAI 兼容提供者调用的痕迹。不使用该客户端路径的本地提供者可能无法生成 Langfuse OpenAI 包装器痕迹。

## Recipe: Switch Models at Runtime

## 食谱：运行时切换模型

Use this after you have more than one preset and are chatting through a supported channel.

在您拥有多个预设并通过支持的频道进行聊天后使用。

```json
{
  "modelPresets": {
    "fast": {
      "label": "Fast",
      "provider": "openrouter",
      "model": "anthropic/claude-sonnet-4.5",
      "maxTokens": 4096,
      "contextWindowTokens": 65536
    },
    "local": {
      "label": "Local",
      "provider": "ollama",
      "model": "llama3.2",
      "maxTokens": 2048,
      "contextWindowTokens": 32768
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "fast"
    }
  }
}
```

In chat:

在聊天中：

```text
/model
/model local
/model fast
```

`/model` switching is runtime-only. It does not rewrite `config.json`, and an in-progress turn keeps using the model it started with.

`/model` 切换仅在运行时有效。它不会重写 `config.json`，且正在进行中的回合将继续使用它启动时使用的模型。

## Quick Failure Map

## 快速故障映射

| Symptom | Usually means | First check |
|---|---|---|
| `401`, `unauthorized`, or `invalid API key` | The key is missing, wrong, expired, or under the wrong provider | Print or re-set the environment variable in the same terminal or service |
| `model not found` | The model ID does not belong to the selected provider or gateway | Compare `modelPresets.<name>.provider` and `modelPresets.<name>.model` |
| `connection refused` | Local server is not running or `apiBase` has the wrong port/path | Run `curl <apiBase>/models` |
| `provider not found` | Provider name is misspelled or uses the config key instead of registry name | Use names such as `openrouter`, `openai`, `anthropic`, `ollama`, `vllm`, `lm_studio` |
| Langfuse shows no traces | Env vars are missing, `langfuse` is not installed in the active Python environment, or the provider path is native | Run `python -m pip show langfuse` and restart nanobot from the same environment |

| 症状 | 通常意味着 | 首先检查 |
|---|---|---|
| `401`、`unauthorized` 或 `invalid API key` | 密钥缺失、错误、过期或在错误的提供者下 | 在同一终端或服务中打印或重新设置环境变量 |
| `model not found` | 模型 ID 不属于所选提供者或网关 | 比较 `modelPresets.<name>.provider` 和 `modelPresets.<name>.model` |
| `connection refused` | 本地服务器未运行或 `apiBase` 端口/路径错误 | 运行 `curl <apiBase>/models` |
| `provider not found` | 提供者名称拼写错误，或使用了配置键而非注册表名称 | 使用诸如 `openrouter`、`openai`、`anthropic`、`ollama`、`vllm`、`lm_studio` 之类的名称 |
| Langfuse 没有显示痕迹 | 缺少环境变量、在活动 Python 环境中未安装 `langfuse`，或提供者路径是原生的 | 运行 `python -m pip show langfuse` 并从同一环境重启 nanobot |

## Next References

## 下一步参考

| Need | Read |
|---|---|
| Field meanings and provider resolution | [`providers.md`](./providers.md) |
| Full schema and provider table | [`configuration.md#providers`](./configuration.md#providers) |
| Langfuse details | [`configuration.md#langfuse-observability`](./configuration.md#langfuse-observability) |
| First-run diagnosis | [`troubleshooting.md`](./troubleshooting.md) |

| 需要 | 阅读 |
|---|---|
| 字段含义和提供者解析 | [`providers.md`](./providers.md) |
| 完整架构和提供者表 | [`configuration.md#providers`](./configuration.md#providers) |
| Langfuse 详情 | [`configuration.md#langfuse-observability`](./configuration.md#langfuse-observability) |
| 首次运行诊断 | [`troubleshooting.md`](./troubleshooting.md) |
