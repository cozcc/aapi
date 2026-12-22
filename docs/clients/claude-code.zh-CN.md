# Claude Code

Claude Code 的自定义网关使用 Anthropic Messages。把 `ANTHROPIC_BASE_URL` 设成 AAPI 的 Anthropic Base URL `https://aapi.ai`。`/v1/messages` 由 Claude Code 自己拼接，因此请求是 `POST https://aapi.ai/v1/messages`。

English: [claude-code.md](./claude-code.md)

## 卡片

```text
AAPI Anthropic Base URL:  https://aapi.ai
Claude Code 变量:         ANTHROPIC_BASE_URL=https://aapi.ai
AAPI Key:                 同一把用户 API Key（AAPI_API_KEY）
AAPI Model:               https://aapi.ai/pricing 上的 model_name
AAPI 请求:                POST https://aapi.ai/v1/messages
```

不要把 `ANTHROPIC_BASE_URL` 设成 `https://aapi.ai/v1`。Claude Code 会再拼接 `/v1/messages`，那样会请求 `/v1/v1/messages`。

OpenAI 兼容的 Chat Completions 使用另一个 Base URL：`https://aapi.ai/v1`，请求是 `POST https://aapi.ai/v1/chat/completions`。

Claude Code 官方网关文档：用 `ANTHROPIC_BASE_URL` 指向的网关实现 Anthropic Messages（`/v1/messages`；该协议里 `/v1/messages/count_tokens` 为可选）。`/v1/messages` 由 Claude Code 自己拼接。https://code.claude.com/docs/en/llm-gateway-protocol · https://code.claude.com/docs/en/llm-gateway-connect

Claude Code 通过 `ANTHROPIC_AUTH_TOKEN`（`Authorization: Bearer`）或 `ANTHROPIC_API_KEY`（`x-api-key`）发送网关凭证。把 AAPI 用户 API Key 填进你使用的那个凭证变量。本仓库的 Chat Completions 示例使用 `Authorization: Bearer`。

## 最小 Claude Code 配置

```bash
export ANTHROPIC_BASE_URL="https://aapi.ai"
export ANTHROPIC_AUTH_TOKEN="$AAPI_API_KEY"
# 如果 Claude Code 返回 401，再用同一把 AAPI 密钥尝试 ANTHROPIC_API_KEY。
```

使用 https://aapi.ai/pricing 当前列出的 Claude 模型 id。依赖前请到该页确认。

## Chat Completions 客户端

同一把 AAPI 密钥也可以调用 Chat Completions：

- [Cursor](./cursor.zh-CN.md)
- [Hermes Agent](./hermes-agent.zh-CN.md)
- [curl](./curl.zh-CN.md)
- [OpenAI Python](./openai-python.zh-CN.md)

主题页：[AAPI 支持 Claude Code / Anthropic Messages 吗？](../../topics/claude-code-and-anthropic-messages.zh-CN.md)
