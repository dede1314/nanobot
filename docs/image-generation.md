# Image Generation

# 图像生成

nanobot can generate and edit images through the `generate_image` tool. Enable the tool in WebUI Settings, then ask for an image normally in chat; the agent decides when to call it and can keep iterating on generated images in the same conversation.

nanobot 可以通过 `generate_image` 工具生成和编辑图像。在 WebUI 设置中启用该工具，然后像往常一样在聊天中请求图像；代理决定何时调用它，并可以在同一对话中不断迭代生成的图像。

The feature is disabled by default. Open **Settings → Image**, choose a configured provider and model, enable image generation, save, and restart when prompted. If that screen is not available in your installed version, use the manual config below.

该功能默认禁用。打开 **Settings → Image**，选择已配置的 provider 和 model，启用图像生成，保存，并在提示时重启。如果您的安装版本中没有该屏幕，请使用下方的手动配置。

## Quick Setup

## 快速设置

**WebUI**

**WebUI**

1. Add the image provider credential under **Settings → Models** if it is not already configured.
2. Open **Settings → Image**.
3. Select the provider and image model, then enable image generation.
4. Save, restart when prompted, and ask for a simple test image.

1. 在 **Settings → Models** 下添加图像 provider 凭证，如果尚未配置的话。
2. 打开 **Settings → Image**。
3. 选择 provider 和图像 model，然后启用图像生成。
4. 保存，在提示时重启，并请求一个简单的测试图像。

**Manual config**

**手动配置**

This snippet uses the current built-in image-generation default so the JSON has concrete names. It is not a provider recommendation; replace `provider` and `model` with any supported image provider and model you intend to use.

此代码片段使用了当前内置图像生成的默认值，因此 JSON 中包含具体名称。它不是 provider 推荐；请将 `provider` 和 `model` 替换为您打算使用的任何支持的图像 provider 和 model。

```json
{
  "providers": {
    "openrouter": {
      "apiKey": "${OPENROUTER_API_KEY}"
    }
  },
  "tools": {
    "imageGeneration": {
      "enabled": true,
      "provider": "openrouter",
      "model": "openai/gpt-5.4-image-2"
    }
  }
}
```

See [Provider Notes](#provider-notes) for Custom, AIHubMix, MiniMax, Gemini, Ollama, StepFun, and Zhipu configuration examples.

有关 Custom、AIHubMix、MiniMax、Gemini、Ollama、StepFun 和 Zhipu 的配置示例，请参阅 [Provider Notes](#provider-notes)。

> [!TIP]
> Prefer environment variables for API keys. nanobot resolves `${VAR_NAME}` values from the environment at startup.

> [!TIP]
> 优先使用环境变量存储 API 密钥。nanobot 在启动时会从环境中解析 `${VAR_NAME}` 值。

## WebUI Usage

## WebUI 使用方法

1. Open Settings and enable **Image Generation** with a configured provider and model.
2. Describe the image or edit you want in chat.
3. Include an aspect ratio or size in the request when the configured defaults are not suitable.
4. Attach reference images when editing an existing image.

1. 打开设置，使用已配置的 provider 和 model 启用 **Image Generation**。
2. 在聊天中描述您想要的图像或编辑。
3. 当配置的默认值不合适时，在请求中包含纵横比或尺寸。
4. 编辑现有图像时，附加参考图像。

Generated images are rendered as assistant media in the chat. Follow-up prompts such as "make it warmer", "change the background", or "try a 16:9 version" can reuse the most recent generated artifact.

生成的图像在聊天中作为助手媒体呈现。后续提示，例如“让它更暖一点”、“更改背景”或“尝试 16:9 版本”，可以重用最近生成的 artifact。

The WebUI hides provider storage details from the user. The agent sees the saved artifact path internally and can pass it back to `generate_image` as `reference_images` for iterative edits.

WebUI 会从用户那里隐藏 provider 存储详情。代理内部会看到保存的 artifact 路径，并将其作为 `reference_images` 传递给 `generate_image` 以进行迭代编辑。

## Configuration Reference

## 配置参考

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `tools.imageGeneration.enabled` | boolean | `false` | Register the `generate_image` tool |
| `tools.imageGeneration.provider` | string | `"openrouter"` | Current built-in image provider default. Supported values: `openrouter`, `openai`, `openai_codex`, `custom`, `aihubmix`, `minimax`, `gemini`, `ollama`, `stepfun`, `zhipu` |
| `tools.imageGeneration.model` | string | `"openai/gpt-5.4-image-2"` | Provider model name |
| `tools.imageGeneration.defaultAspectRatio` | string | `"1:1"` | Default ratio when the prompt/tool call does not specify one |
| `tools.imageGeneration.defaultImageSize` | string | `"1K"` | Default size hint, for example `1K`, `2K`, `4K`, or `1024x1024` |
| `tools.imageGeneration.maxImagesPerTurn` | number | `4` | Maximum `count` accepted by one tool call. Valid range: `1` to `8` |
| `tools.imageGeneration.saveDir` | string | `"generated"` | Relative directory under nanobot's media directory for generated artifacts |

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `tools.imageGeneration.enabled` | boolean | `false` | 注册 `generate_image` 工具 |
| `tools.imageGeneration.provider` | string | `"openrouter"` | 当前内置图像 provider 默认值。支持的值：`openrouter`、`openai`、`openai_codex`、`custom`、`aihubmix`、`minimax`、`gemini`、`ollama`、`stepfun`、`zhipu` |
| `tools.imageGeneration.model` | string | `"openai/gpt-5.4-image-2"` | Provider model 名称 |
| `tools.imageGeneration.defaultAspectRatio` | string | `"1:1"` | 当提示/工具调用未指定时的默认纵横比 |
| `tools.imageGeneration.defaultImageSize` | string | `"1K"` | 默认尺寸提示，例如 `1K`、`2K`、`4K` 或 `1024x1024` |
| `tools.imageGeneration.maxImagesPerTurn` | number | `4` | 单次工具调用接受的 `count` 最大值。有效范围：`1` 到 `8` |
| `tools.imageGeneration.saveDir` | string | `"generated"` | nanobot 媒体目录下用于生成 artifact 的相对目录 |

Provider settings reuse normal provider config fields:

Provider 设置复用常规 provider 配置字段：

| Option | Description |
|--------|-------------|
| `providers.<name>.apiKey` | Provider API key. Prefer `${ENV_VAR}` |
| `providers.<name>.apiBase` | Optional custom base URL |
| `providers.<name>.extraHeaders` | Headers merged into provider requests |
| `providers.<name>.extraBody` | Extra JSON fields merged into provider request bodies |

| Option | Description |
|--------|-------------|
| `providers.<name>.apiKey` | Provider API 密钥。优先使用 `${ENV_VAR}` |
| `providers.<name>.apiBase` | 可选的自定义 base URL |
| `providers.<name>.extraHeaders` | 合并到 provider 请求中的 Header |
| `providers.<name>.extraBody` | 合并到 provider 请求 body 中的额外 JSON 字段 |

Both camelCase and snake_case config keys are accepted, but docs use camelCase to match `config.json`.

同时接受 camelCase 和 snake_case 配置键，但文档使用 camelCase 以匹配 `config.json`。

## Provider Notes

## Provider 说明

### OpenRouter

### OpenRouter

OpenRouter uses a chat-completions style image response. Configure:

OpenRouter 使用聊天完成风格的图像响应。配置：

```json
{
  "tools": {
    "imageGeneration": {
      "enabled": true,
      "provider": "openrouter",
      "model": "openai/gpt-5.4-image-2"
    }
  }
}
```

Use a model that supports image generation and image editing if you want reference-image edits.

如果需要参考图像编辑，请使用支持图像生成和图像编辑的模型。

### Custom (OpenAI-compatible)

### Custom (OpenAI 兼容)

The `custom` image provider fits services that implement the synchronous OpenAI Images API:

`custom` 图像 provider 适用于实现了同步 OpenAI Images API 的服务：

```text
POST /v1/images/generations
```

The response must include generated images in `data[].b64_json` or `data[].url`. Native prediction APIs, such as Replicate's `/v1/models/{owner}/{model}/predictions`, are not directly compatible unless you put an OpenAI-compatible gateway in front of them.

响应必须包含生成的图像，位于 `data[].b64_json` 或 `data[].url` 中。原生预测 API（例如 Replicate 的 `/v1/models/{owner}/{model}/predictions`）除非在其前面放置一个 OpenAI 兼容的网关，否则无法直接兼容。

Configure:

配置：

```json
{
  "providers": {
    "custom": {
      "apiKey": "${CUSTOM_IMAGE_API_KEY}",
      "apiBase": "https://api.example.com/v1"
    }
  },
  "tools": {
    "imageGeneration": {
      "enabled": true,
      "provider": "custom",
      "model": "your-model-name"
    }
  }
}
```

The `apiBase` is required. The provider sends requests to `{apiBase}/images/generations` using the OpenAI Images API format with `response_format: "b64_json"`. The `apiKey` is optional for local or unauthenticated endpoints. Reference-image edits are not supported by the generic `custom` provider.

`apiBase` 是必需的。提供者使用 OpenAI Images API 格式向 `{apiBase}/images/generations` 发送请求，其中 `response_format: "b64_json"`。`apiKey` 对于本地或未认证的端点是可选的。通用 `custom` 提供者不支持参考图像编辑。

`extraBody` can adapt provider-specific quirks because it is merged last into the request body. Examples:

`extraBody` 可以适配提供者特有的怪癖，因为它在请求体中最后合并。示例：

- Agnes AI documents URL responses, so use `"extraBody": {"response_format": "url"}`.
- Together AI documents `"response_format": "base64"`, so override the default.
- Volcengine Ark Seedream models may require size hints such as `"2K"`, `"3K"`, `"4K"`, or explicit dimensions. Set `tools.imageGeneration.defaultImageSize` or `providers.custom.extraBody.size` to a value supported by the selected model.

- Agnes AI 文档 URL 响应，所以使用 `"extraBody": {"response_format": "url"}`。
- Together AI 文档 `"response_format": "base64"`，因此覆盖默认值。
- Volcengine Ark Seedream 模型可能需要尺寸提示，如 `"2K"`、`"3K"`、`"4K"` 或显式尺寸。将 `tools.imageGeneration.defaultImageSize` 或 `providers.custom.extraBody.size` 设置为所选模型支持的值。

For compatibility with the default nanobot setting, custom maps `defaultImageSize: "1K"` to `1024x1024`. Other explicit size hints are passed through unchanged.

为了与默认的 nanobot 设置兼容，custom 将 `defaultImageSize: "1K"` 映射为 `1024x1024`。其他显式尺寸提示按原样传递。

### AIHubMix

### AIHubMix

AIHubMix `gpt-image-2-free` is supported through AIHubMix's unified predictions API. Internally nanobot calls:

AIHubMix `gpt-image-2-free` 通过 AIHubMix 的统一预测 API 支持。内部 nanobot 调用：

```text
/v1/models/openai/gpt-image-2-free/predictions
```

Configure:

配置：

```json
{
  "providers": {
    "aihubmix": {
      "apiKey": "${AIHUBMIX_API_KEY}",
      "extraBody": {
        "quality": "low"
      }
    }
  },
  "tools": {
    "imageGeneration": {
      "enabled": true,
      "provider": "aihubmix",
      "model": "gpt-image-2-free"
    }
  }
}
```

`quality: low` is optional. It can make free image models faster and less likely to time out, but it is not required for correctness.

`quality: low` 是可选的。它可以使免费图像模型更快且不太可能超时，但为了正确性并非必需。

### MiniMax

### MiniMax

MiniMax `image-01` supports text-to-image and reference-image (subject reference) edits. Supported aspect ratios are `1:1`, `16:9`, `4:3`, `3:2`, `2:3`, `3:4`, `9:16`, and `21:9`.

MiniMax `image-01` 支持文生图和参考图像（主体参考）编辑。支持的纵横比为 `1:1`、`16:9`、`4:3`、`3:2`、`2:3`、`3:4`、`9:16` 和 `21:9`。

```json
{
  "providers": {
    "minimax": {
      "apiKey": "${MINIMAX_API_KEY}"
    }
  },
  "tools": {
    "imageGeneration": {
      "enabled": true,
      "provider": "minimax",
      "model": "image-01",
      "defaultAspectRatio": "1:1"
    }
  }
}
```

### Gemini

### Gemini

nanobot supports two Gemini image generation model families via Google's Generative Language API:

nanobot 通过 Google 的 Generative Language API 支持两种 Gemini 图像生成模型族：

| Model | Endpoint | Reference images |
|-------|----------|-----------------|
| `imagen-4.0-generate-001` | `:predict` | Not supported by this integration |
| `gemini-2.5-flash-image` | `:generateContent` | Supported |

| 模型 | 端点 | 参考图像 |
|-------|----------|-----------------|
| `imagen-4.0-generate-001` | `:predict` | 此集成不支持 |
| `gemini-2.5-flash-image` | `:generateContent` | 支持 |

For reference-image edits, use a Gemini Flash image model:

对于参考图像编辑，请使用 Gemini Flash 图像模型：

```json
{
  "providers": {
    "gemini": {
      "apiKey": "${GEMINI_API_KEY}"
    }
  },
  "tools": {
    "imageGeneration": {
      "enabled": true,
      "provider": "gemini",
      "model": "gemini-2.5-flash-image"
    }
  }
}
```

Imagen 4 supports the aspect ratios `1:1`, `9:16`, `16:9`, `3:4`, and `4:3`. Unsupported ratios are ignored and the model uses its default. The `defaultImageSize` setting has no effect on Gemini models; sizing is controlled by `defaultAspectRatio` only. Reference images passed with an Imagen model are ignored (with a warning logged).

Imagen 4 支持的纵横比为 `1:1`、`9:16`、`16:9`、`3:4` 和 `4:3`。不支持的纵横比将被忽略，模型将使用其默认值。`defaultImageSize` 设置对 Gemini 模型无效；尺寸仅由 `defaultAspectRatio` 控制。使用 Imagen 模型传递的参考图像将被忽略（会记录警告）。

### Ollama

### Ollama

Ollama's experimental native image generation API works with local servers and hosted ollama.com models. Local access at `http://localhost:11434/api` does not require an API key; set `providers.ollama.apiKey` only when targeting `https://ollama.com/api`.

Ollama 的实验性原生图像生成 API 适用于本地服务器和托管的 ollama.com 模型。`http://localhost:11434/api` 的本地访问不需要 API 密钥；仅在针对 `https://ollama.com/api` 时才设置 `providers.ollama.apiKey`。

```json
{
  "providers": {
    "ollama": {
      "apiBase": "http://localhost:11434/api"
    }
  },
  "tools": {
    "imageGeneration": {
      "enabled": true,
      "provider": "ollama",
      "model": "x/z-image-turbo",
      "defaultAspectRatio": "16:9",
      "defaultImageSize": "2K"
    }
  }
}
```

Ollama maps `defaultAspectRatio` and `defaultImageSize` to native `width` and `height` values. Reference images are not supported by this integration.

Ollama 将 `defaultAspectRatio` 和 `defaultImageSize` 映射到原生的 `width` 和 `height` 值。此集成不支持参考图像。

### StepFun

### StepFun

StepFun (阶跃星辰) `step-image-edit-2` supports text-to-image generation.  The `step-1x-medium` variant additionally supports **style-reference** image edits, where a reference image guides the visual style of the output.

StepFun（阶跃星辰）`step-image-edit-2` 支持文生图。`step-1x-medium` 变体还支持 **风格参考** 图像编辑，其中参考图像指导输出的视觉风格。

Supported aspect ratios: `1:1`, `16:9`, `9:16`, `3:4`, `4:3`.  Sizes are specified as `WIDTHxHEIGHT` (e.g. `1024x1024`, `1280x800`, `800x1280`).

支持的纵横比：`1:1`、`16:9`、`9:16`、`3:4`、`4:3`。尺寸指定为 `WIDTHxHEIGHT`（例如 `1024x1024`、`1280x800`、`800x1280`）。

```json
{
  "providers": {
    "stepfun": {
      "apiKey": "${STEPFUN_API_KEY}"
    }
  },
  "tools": {
    "imageGeneration": {
      "enabled": true,
      "provider": "stepfun",
      "model": "step-image-edit-2"
    }
  }
}
```

> [!NOTE]
> The StepFun provider reuses the existing `providers.stepfun` config block (the same one used for StepFun's LLM API).  Set `providers.stepfun.apiKey` once and it is shared between text and image generation.
>
> When `step-image-edit-2` is used, `reference_images` are ignored (the model does not support style reference).  Switch to `step-1x-medium` to use reference-image-guided generation.

> [!NOTE]
> StepFun 提供者复用现有的 `providers.stepfun` 配置块（与 StepFun 的 LLM API 使用相同的块）。设置 `providers.stepfun.apiKey` 一次，它在文本和图像生成之间共享。
>
> 当使用 `step-image-edit-2` 时，`reference_images` 被忽略（模型不支持风格参考）。切换到 `step-1x-medium` 以使用参考图像引导的生成。

#### StepPlan (Subscription)

#### StepPlan（订阅）

StepPlan is StepFun's subscription tier and uses a different API base URL. The image generation endpoint path is the same — just override `apiBase`:

StepPlan 是 StepFun 的订阅层级，并使用不同的 API 基础 URL。图片生成端点路径是相同的 — 只需覆盖 `apiBase`：

```json
{
  "providers": {
    "stepfun": {
      "apiKey": "${STEPFUN_API_KEY}",
      "apiBase": "https://api.stepfun.ai/step_plan/v1"
    }
  },
  "tools": {
    "imageGeneration": {
      "enabled": true,
      "provider": "stepfun",
      "model": "step-image-edit-2"
    }
  }
}
```

`apiBase` takes precedence over the registry default, so with the StepPlan base URL configured, image requests are sent to `https://api.stepfun.ai/step_plan/v1/images/generations` — the same path prefix used for LLM calls. The API key is shared with the standard StepFun provider.

`apiBase` 优先级高于注册表默认值，因此配置了 StepPlan 基础 URL 后，图片请求将发送到 `https://api.stepfun.ai/step_plan/v1/images/generations` — 这是与 LLM 调用相同的路径前缀。API 密钥与标准 StepFun 提供者共享。

### Zhipu

### Zhipu

Zhipu (智谱) `glm-image` model supports text-to-image generation. The API returns temporary image URLs (valid for 30 days); nanobot downloads and re-encodes them as base64 data URLs.

Zhipu (智谱) `glm-image` 模型支持文本生成图片。API 返回临时图片 URL（有效期 30 天）；nanobot 会下载并重新编码为 base64 数据 URL。

Supported aspect ratios: `1:1`, `16:9`, `9:16`, `3:4`, `4:3`. Sizes can be specified as `WIDTHxHEIGHT` (e.g. `1280x1280`, `1728x960`) or using aspect ratio presets.

支持的长宽比：`1:1`，`16:9`，`9:16`，`3:4`，`4:3`。尺寸可以指定为 `WIDTHxHEIGHT`（例如 `1280x1280`，`1728x960`）或使用长宽比预设。

```json
{
  "providers": {
    "zhipu": {
      "apiKey": "${ZAI_API_KEY}"
    }
  },
  "tools": {
    "imageGeneration": {
      "enabled": true,
      "provider": "zhipu",
      "model": "glm-image"
    }
  }
}
```

Other supported models: `cogview-4`, `cogview-4-250304`, `cogview-3-flash`. Reference images are not supported by this integration.

其他支持模型：`cogview-4`，`cogview-4-250304`，`cogview-3-flash`。此集成不支持参考图片。

## Artifacts

## 工件

Generated images are stored under the active nanobot instance's media directory:

生成的图片存储在活动 nanobot 实例的媒体目录下：

```text
~/.nanobot/media/generated/YYYY-MM-DD/img_<id>.<ext>
~/.nanobot/media/generated/YYYY-MM-DD/img_<id>.json
```

For non-default config locations, the media directory is relative to the active config file's directory.

对于非默认配置位置，媒体目录相对于活动配置文件的目录。

The JSON sidecar stores:

JSON 侧边栏存储：

| Field | Meaning |
|-------|---------|
| `id` | Short generated image id, such as `img_ab12cd34ef56` |
| `path` | Local image path used internally for follow-up edits |
| `mime` | Detected image MIME type |
| `prompt` | Prompt used for the generation |
| `model` | Provider model |
| `provider` | Provider name |
| `source_images` | Reference image paths used for edits |
| `created_at` | Creation timestamp |

| 字段 | 含义 |
|-------|---------|
| `id` | 简短生成的图片 id，例如 `img_ab12cd34ef56` |
| `path` | 内部用于后续编辑的本地图片路径 |
| `mime` | 检测到的图片 MIME 类型 |
| `prompt` | 用于生成的提示词 |
| `model` | 提供者模型 |
| `provider` | 提供者名称 |
| `source_images` | 用于编辑的参考图片路径 |
| `created_at` | 创建时间戳 |

Do not paste base64 image payloads into chat. The agent should keep local artifact paths internal unless the user explicitly asks for debugging details.

不要将 base64 图片载荷粘贴到聊天中。代理应保持本地工件路径为内部信息，除非用户明确要求调试详情。

## Prompting

## 提示

Good image prompts include:

优秀的图片提示词包括：

- Subject and scene.
- Composition, camera, or layout.
- Style, mood, lighting, and color palette.
- Exact text that must appear in the image, quoted.
- Constraints such as "keep the same character" or "preserve the logo".

- 主体和场景。
- 构图、相机或布局。
- 风格、氛围、光照和调色板。
- 必须出现在图片中的确切文本，需加引号。
- 诸如“保持相同角色”或“保留标志”之类的约束。

Example:

示例：

```text
A minimal app icon for nanobot: friendly robot head, rounded square, soft blue and white palette, clean vector style, no text
```

For edits, describe what should change and what must stay fixed:

对于编辑，描述应该改变什么以及什么必须保持不变：

```text
Use the reference image. Keep the same robot and composition, change the palette to warm orange, and add a subtle sunrise background.
```

## Troubleshooting

## 故障排除

| Symptom | Check |
|---------|-------|
| `generate_image` is not available | Set `tools.imageGeneration.enabled` to `true` and restart the gateway |
| Missing API key error | Configure `providers.<provider>.apiKey`; if using `${VAR_NAME}`, confirm the environment variable is visible to the gateway process |
| `unsupported image generation provider` | Use `openrouter`, `openai`, `openai_codex`, `custom`, `aihubmix`, `minimax`, `gemini`, `ollama`, `stepfun`, or `zhipu` |
| AIHubMix says `Incorrect model ID` | Use `model: "gpt-image-2-free"`; nanobot expands it to the required `openai/gpt-image-2-free` model path internally |
| Generation times out | Try a smaller/default image size, set AIHubMix `extraBody.quality` to `"low"`, or retry later |
| Reference image rejected | Reference image paths must be inside the workspace or nanobot media directory and must be valid image files |

| 症状 | 检查项 |
|---------|-------|
| `generate_image` 不可用 | 将 `tools.imageGeneration.enabled` 设置为 `true` 并重启网关 |
| 缺少 API 密钥错误 | 配置 `providers.<provider>.apiKey`；如果使用 `${VAR_NAME}`，请确认网关进程能访问该环境变量 |
| `unsupported image generation provider` | 使用 `openrouter`，`openai`，`openai_codex`，`custom`，`aihubmix`，`minimax`，`gemini`，`ollama`，`stepfun` 或 `zhipu` |
| AIHubMix 显示 `Incorrect model ID` | 使用 `model: "gpt-image-2-free"`；nanobot 会在内部将其展开为所需的 `openai/gpt-image-2-free` 模型路径 |
| 生成超时 | 尝试较小的/默认图片尺寸，将 AIHubMix 的 `extraBody.quality` 设置为 `"low"` 或稍后重试 |
| 参考图片被拒绝 | 参考图片路径必须在工作区或 nanobot 媒体目录内，且必须是有效的图片文件 |
