# How to Configure Model Fallback in nanobot

# 如何在 nanobot 中配置模型后备

Model fallback lets nanobot try a primary model first, then fall back to one or
more named presets when the primary provider fails or rate-limits.

模型后备功能允许 nanobot 首先尝试主模型，然后在主提供者失败或触发速率限制时，后备到一个或多个已命名的预设。

## What you will build

## 你将构建的内容

- two or more `modelPresets`
- a primary `agents.defaults.modelPreset`
- an ordered `agents.defaults.fallbackModels` chain

- 两个或多个 `modelPresets`
- 一个主 `agents.defaults.modelPreset`
- 一个有序的 `agents.defaults.fallbackModels` 链

## When to use this

## 何时使用此功能

Use fallback when you want better reliability across rate limits, provider
outages, local model downtime, or cost-sensitive routing.

当希望跨越速率限制、提供者中断、本地模型停机或成本敏感的路由以获得更好的可靠性时，请使用后备功能。

## Install

## 安装

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
nanobot agent -m "Hello!"
```

Verify each provider works before adding it as a fallback.

在将其添加为后备之前，请验证每个提供者是否正常工作。

## Minimal working example

## 最小可运行示例

Merge this shape into `~/.nanobot/config.json` and replace provider/model names
with ones you control:

将此形状合并到 `~/.nanobot/config.json` 中，并用你控制的提供者/模型名称替换。

```json
{
  "modelPresets": {
    "fast": {
      "label": "Fast",
      "provider": "primary-provider",
      "model": "primary-model-id",
      "maxTokens": 4096,
      "contextWindowTokens": 65536,
      "temperature": 0.1
    },
    "deep": {
      "label": "Deep",
      "provider": "fallback-provider",
      "model": "fallback-model-id",
      "maxTokens": 4096,
      "contextWindowTokens": 200000,
      "temperature": 0.1
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "fast",
      "fallbackModels": ["deep"]
    }
  }
}
```

String entries in `fallbackModels` are preset names, not raw model IDs.
Replace the placeholder model IDs with currently supported model IDs from your
provider. The [Provider Cookbook](../provider-cookbook.md) has concrete recipes
for common providers.

`fallbackModels` 中的字符串条目是预设名称，而非原始模型 ID。
请用你提供者当前支持的模型 ID 替换占位符模型 ID。[提供者食谱](../provider-cookbook.md) 针对常见提供者有具体的食谱。

## Production notes

## 生产环境注意事项

- Keep fallback context windows realistic; smaller fallback windows constrain
  how much context can fit.
- Put cheaper or faster fallbacks before expensive ones when acceptable.
- Use `/model <preset>` for runtime switching without editing config.
- Keep labels human-readable for WebUI model lists.

- 保持后备上下文窗口切合实际；较小的后备窗口会限制可以容纳的上下文量。
- 在可行的情况下，将更便宜或更快的后备置于昂贵的后备之前。
- 使用 `/model <preset>` 进行运行时切换，而无需编辑配置。
- 保持标签在 WebUI 模型列表中可读。

## Security notes

## 安全注意事项

- Different providers may have different data handling policies.
- Do not put provider keys directly in shared config files.
- Confirm fallback models can safely receive the same prompts and files.

- 不同的提供者可能有不同的数据处理策略。
- 不要将提供者密钥直接放在共享配置文件中。
- 确认后备模型可以安全地接收相同的提示和文件。

## Troubleshooting

## 故障排除

- If a fallback never triggers, confirm the primary error is treated as
  retryable/fallbackable.
- If startup fails, check that each fallback string matches a key under
  `modelPresets`.
- If output is truncated after fallback, review `maxTokens` and
  `contextWindowTokens`.

- 如果后备从未触发，请确认主错误被视为可重试/可后备。
- 如果启动失败，请检查每个后备字符串是否与 `modelPresets` 下的键匹配。
- 如果输出在后备后被截断，请查看 `maxTokens` 和 `contextWindowTokens`。

## Related nanobot docs

## 相关 nanobot 文档

- [Providers and Models](../providers.md)
- [Provider Cookbook: Fallback Presets](../provider-cookbook.md#recipe-fallback-presets)
- [Configuration: Model Fallbacks](../configuration.md#model-fallbacks)

- [提供者与模型](../providers.md)
- [提供者食谱：后备预设](../provider-cookbook.md#recipe-fallback-presets)
- [配置：模型后备](../configuration.md#model-fallbacks)
