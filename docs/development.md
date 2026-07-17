# Development

# 开发

This page collects contributor-facing notes for extending nanobot. User-facing setup and runtime options live in [`configuration.md`](./configuration.md).

此页面汇集了扩展 nanobot 的面向贡献者的注意事项。用户面设置的运行时选项位于 [`configuration.md`](./configuration.md) 中。

## Adding an LLM Provider

## 添加 LLM 提供商

nanobot uses the provider registry in `nanobot/providers/registry.py` as the source of truth for LLM provider metadata. Most OpenAI-compatible providers need only two changes.

nanobot 使用 `nanobot/providers/registry.py` 中的提供商注册表作为 LLM 提供商元数据的真相来源。大多数 OpenAI 兼容的提供商只需进行两项更改。

1. Add a `ProviderSpec` entry to `PROVIDERS`:

1. 向 `PROVIDERS` 添加一个 `ProviderSpec` 条目：

```python
ProviderSpec(
    name="myprovider",
    keywords=("myprovider", "mymodel"),
    env_key="MYPROVIDER_API_KEY",
    display_name="My Provider",
    default_api_base="https://api.myprovider.com/v1",
)
```

2. Add a field to `ProvidersConfig` in `nanobot/config/schema.py`:

2. 向 `nanobot/config/schema.py` 中的 `ProvidersConfig` 添加一个字段：

```python
class ProvidersConfig(BaseModel):
    ...
    myprovider: ProviderConfig = Field(default_factory=ProviderConfig)
```

Environment variables, config matching, provider status, and WebUI credential display derive from those two entries.

环境变量、配置匹配、提供商状态和 WebUI 凭据显示均由此两项条目派生。

Useful `ProviderSpec` options:

有用的 `ProviderSpec` 选项：

| Field | Description |
|---|---|
| `default_api_base` | Default OpenAI-compatible base URL. |
| `env_extras` | Additional environment variables derived from the provider config. |
| `model_overrides` | Per-model request parameter overrides. |
| `is_gateway` | Provider can route many model families, like OpenRouter. |
| `detect_by_key_prefix` | Match configured gateways by API-key prefix. |
| `detect_by_base_keyword` | Match configured gateways by API base URL. |
| `strip_model_prefix` | Strip `provider/` before sending the model to the upstream API. |
| `supports_max_completion_tokens` | Use `max_completion_tokens` instead of `max_tokens`. |
| `is_transcription_only` | Provider has credentials but cannot serve chat completions. |

| 字段 | 描述 |
|---|---|
| `default_api_base` | 默认 OpenAI 兼容的基础 URL。 |
| `env_extras` | 从提供商配置派生的附加环境变量。 |
| `model_overrides` | 每模型请求参数覆盖。 |
| `is_gateway` | 提供商可以路由许多模型家族，例如 OpenRouter。 |
| `detect_by_key_prefix` | 按 API 密钥前缀匹配配置的网关。 |
| `detect_by_base_keyword` | 按 API 基础 URL 匹配配置的网关。 |
| `strip_model_prefix` | 在将模型发送到上游 API 之前剥离 `provider/`。 |
| `supports_max_completion_tokens` | 使用 `max_completion_tokens` 而不是 `max_tokens`。 |
| `is_transcription_only` | 提供商有凭据但无法提供聊天完成。 |

## Adding a Transcription Provider

## 添加转录提供商

Transcription is intentionally split into two layers:

转录有意分为两层：

- `nanobot/audio/transcription_registry.py` owns provider names, aliases, default models, and adapter loading.
- `nanobot/providers/transcription.py` owns provider-specific HTTP behavior.

- `nanobot/audio/transcription_registry.py` 拥有提供商名称、别名、默认模型和适配器加载。
- `nanobot/providers/transcription.py` 拥有提供商特定的 HTTP 行为。

Credentials still live under `providers.<provider>` so chat channels and WebUI resolve API keys and API bases the same way.

凭据仍然位于 `providers.<provider>` 下，因此聊天频道和 WebUI 以相同方式解析 API 密钥和 API 基础。

1. Add provider credentials to `ProvidersConfig`.

1. 向 `ProvidersConfig` 添加提供商凭据。

```python
class ProvidersConfig(BaseModel):
    ...
    my_stt: ProviderConfig = Field(default_factory=ProviderConfig)
```

2. Add a `ProviderSpec` in `nanobot/providers/registry.py`.

2. 在 `nanobot/providers/registry.py` 中添加一个 `ProviderSpec`。

For transcription-only providers, set `is_transcription_only=True` so they show up in credential/settings surfaces but stay out of chat model selection.

对于仅转录的提供商，设置 `is_transcription_only=True`，使它们出现在凭据/设置界面中，但在聊天模型选择中保持不显示。

```python
ProviderSpec(
    name="my_stt",
    keywords=("my_stt",),
    env_key="MY_STT_API_KEY",
    display_name="My STT",
    default_api_base="https://api.example.com/v1",
    is_transcription_only=True,
)
```

3. Add an adapter class in `nanobot/providers/transcription.py`.

3. 在 `nanobot/providers/transcription.py` 中添加一个适配器类。

Adapters receive resolved credentials and settings. They return an empty string for provider errors so channel voice messages fail quietly instead of crashing the agent loop.

适配器接收解析的凭据和设置。它们在提供商错误时返回空字符串，以便频道语音消息静默失败，而不是使代理循环崩溃。

```python
class MySTTTranscriptionProvider:
    def __init__(
        self,
        api_key: str | None = None,
        api_base: str | None = None,
        language: str | None = None,
        model: str | None = None,
    ):
        self.api_key = api_key or os.environ.get("MY_STT_API_KEY")
        self.api_base = api_base or "https://api.example.com/v1"
        self.language = language or None
        self.model = model or "my-default-stt-model"

    async def transcribe(self, file_path: str | Path) -> str:
        ...
```

4. Register the adapter in `nanobot/audio/transcription_registry.py`.

4. 在 `nanobot/audio/transcription_registry.py` 中注册适配器。

```python
TranscriptionProviderSpec(
    name="my_stt",
    default_model="my-default-stt-model",
    adapter="nanobot.providers.transcription:MySTTTranscriptionProvider",
    aliases=("mystt",),
)
```

5. Add tests.

5. 添加测试。

At minimum, cover:

至少，覆盖：

- config resolution in `tests/providers/test_transcription.py`
- adapter request/response behavior and retry/error handling
- WebUI settings payload/update behavior in `tests/webui/test_settings_api.py`
- provider brand mapping if the provider appears in Settings

- `tests/providers/test_transcription.py` 中的配置解析
- 适配器请求/响应行为和重试/错误处理
- `tests/webui/test_settings_api.py` 中的 WebUI 设置负载/更新行为
- 如果提供商出现在设置中，提供商品牌映射

6. Update user-facing docs.

6. 更新面向用户的文档。

Add the provider to [`configuration.md`](./configuration.md) where users choose `transcription.provider`, but keep implementation details in this development guide.

将提供商添加到用户选择 `transcription.provider` 的 [`configuration.md`](./configuration.md) 中，但在此开发指南中保留实现细节。
