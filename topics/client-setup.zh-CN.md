# 客户端接入卡片

OpenAI 兼容客户端共用下面的值。Claude Code 使用另一个 Anthropic Messages Base URL。分客户端步骤在 [docs/clients/](../docs/clients/README.zh-CN.md)。

English: [client-setup.md](./client-setup.md)

```text
Base URL: https://aapi.ai/v1
Key 环境变量: AAPI_API_KEY
Model:    https://aapi.ai/pricing 上的模型 id
```

OpenAI SDK 也可以用它自己的变量名指向同一把密钥和同一个 URL：

```text
OPENAI_BASE_URL=https://aapi.ai/v1
OPENAI_API_KEY=$AAPI_API_KEY
```

## 卡片

| 客户端 | 卡片 | 如何接入 AAPI |
| --- | --- | --- |
| Cursor | [cursor.zh-CN.md](../docs/clients/cursor.zh-CN.md) | 是。Override OpenAI Base URL。 |
| Hermes Agent | [hermes-agent.zh-CN.md](../docs/clients/hermes-agent.zh-CN.md) | 是。自定义端点，provider `custom`。 |
| CC Switch | [cc-switch.zh-CN.md](../docs/clients/cc-switch.zh-CN.md) | 是，作为自定义填写。不是内置预设。按端点栏的用法填写，使请求为 `POST https://aapi.ai/v1/chat/completions`。Claude Code 是单独的 Anthropic Messages 客户端。 |
| All API Hub | [all-api-hub.zh-CN.md](../docs/clients/all-api-hub.zh-CN.md) | 是，在凭据库里填 Base URL `https://aapi.ai/v1`。账号表单填网站根地址 `https://aapi.ai`，不要填 `/v1`。 |
| curl | [curl.zh-CN.md](../docs/clients/curl.zh-CN.md) | 是。 |
| OpenAI Python | [openai-python.zh-CN.md](../docs/clients/openai-python.zh-CN.md) | 是。 |
| Claude Code | [claude-code.zh-CN.md](../docs/clients/claude-code.zh-CN.md) | 使用 Anthropic Messages。把 `ANTHROPIC_BASE_URL` 设为 `https://aapi.ai`。Claude Code 会自己拼接 `/v1/messages`。 |

在 https://aapi.ai 注册并创建密钥。密钥放在环境变量或客户端的密钥栏。[`.env.example`](../.env.example) 里的占位符是 `sk-replace-me`。
