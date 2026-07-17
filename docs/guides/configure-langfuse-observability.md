# How to Configure Langfuse Observability for nanobot

# 如何为 nanobot 配置 Langfuse 可观测性

nanobot can trace supported OpenAI-compatible provider calls through Langfuse's
OpenAI SDK wrapper.

nanobot 可以通过 Langfuse 的 OpenAI SDK 封装器追踪受支持的 OpenAI 兼容提供商的调用。

## What you will build

## 你将构建的内容

- Langfuse installed in the same Python environment as nanobot
- Langfuse environment variables set before startup
- one traced nanobot model call

- 与 nanobot 相同的 Python 环境中安装了 Langfuse
- 在启动前设置了 Langfuse 环境变量
- 一次 traced nanobot 模型调用

## When to use this

## 何时使用此功能

Use Langfuse when you need observability for model requests, latency, errors,
cost, or prompt behavior during development or production operation.

在使用过程中或生产运行时，当需要模型请求、延迟、错误、成本或提示行为的可观测性时，请使用 Langfuse。

## Install

## 安装

Install nanobot and prove the agent works:

安装 nanobot 并验证代理正常运行：

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
nanobot agent -m "Hello!"
```

Install Langfuse:

安装 Langfuse：

```bash
python -m pip install langfuse
```

## Minimal working example

## 最小可工作示例

Set credentials before starting nanobot:

在启动 nanobot 之前设置凭据：

```bash
export LANGFUSE_SECRET_KEY="sk-lf-..."
export LANGFUSE_PUBLIC_KEY="pk-lf-..."
export LANGFUSE_BASE_URL="https://cloud.langfuse.com"
nanobot agent -m "Hello!"
```

PowerShell:

PowerShell:

PowerShell：

```powershell
$env:LANGFUSE_SECRET_KEY = "sk-lf-..."
$env:LANGFUSE_PUBLIC_KEY = "pk-lf-..."
$env:LANGFUSE_BASE_URL = "https://cloud.langfuse.com"
nanobot agent -m "Hello!"
```

## Production notes

## 生产注意事项

- Langfuse is configured with environment variables, not `config.json`.
- Start services from an environment that exports the same variables.
- Add tracing after the provider works; it should not be the first setup step.
- Native providers that do not use the OpenAI-compatible client path may not
  produce Langfuse OpenAI-wrapper traces.

- Langfuse 是通过环境变量配置的，而不是 `config.json`。
- 从导出相同变量的环境中启动服务。
- 在提供商可用后再添加追踪；它不应该是第一个设置步骤。
- 不使用 OpenAI 兼容客户端路径的本地提供商可能不会
  生成 Langfuse OpenAI 封装器追踪。

## Security notes

## 安全注意事项

- Treat Langfuse projects as observability stores for sensitive prompts and
  outputs.
- Use separate projects for personal, staging, and production traffic.
- Keep Langfuse keys out of committed service files.

- 将 Langfuse 项目视为敏感提示和
  输出的可观测性存储。
- 对个人、预发布和生产流量使用单独的项目。
- 将 Langfuse 密钥放在提交的服务文件之外。

## Troubleshooting

## 故障排除

- If no traces appear, confirm the service process sees the environment
  variables.
- Confirm the provider path is OpenAI-compatible.
- Run one local `nanobot agent -m "Hello!"` call before debugging service logs.

- 如果没有出现追踪，请确认服务进程能看到环境
  变量。
- 确认提供商路径是 OpenAI 兼容的。
- 在调试服务日志之前运行一次本地 `nanobot agent -m "Hello!"` 调用。

## Related nanobot docs

## 相关 nanobot 文档

- [配置：Langfuse 可观测性](../configuration.md#langfuse-observability)
- [提供商食谱：Langfuse 追踪](../provider-cookbook.md#recipe-langfuse-tracing)
- [部署](../deployment.md)

- [Configuration: Langfuse Observability](../configuration.md#langfuse-observability)
- [Provider Cookbook: Langfuse Tracing](../provider-cookbook.md#recipe-langfuse-tracing)
- [Deployment](../deployment.md)
