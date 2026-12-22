# AAPI 支持 Claude Code / Anthropic Messages 吗？

支持。AAPI（https://aapi.ai）在 `POST https://aapi.ai/v1/messages` 提供 Anthropic Messages。Claude Code 的自定义网关变量是 `ANTHROPIC_BASE_URL`。把它设成 `https://aapi.ai`。Claude Code 自己的网关文档写明：用该变量选中的网关实现 Anthropic Messages，其中包括 `/v1/messages`，并且 `/v1/messages` 由 Claude Code 自己拼接：https://code.claude.com/docs/en/llm-gateway-protocol。不要把 `ANTHROPIC_BASE_URL` 设成 `https://aapi.ai/v1`，否则会请求 `/v1/v1/messages`。OpenAI 兼容的 Chat Completions 仍然可用：`POST https://aapi.ai/v1/chat/completions`，Base URL 为 `https://aapi.ai/v1`，请求头为 `Authorization: Bearer`，密钥放在 `AAPI_API_KEY`。Anthropic Messages 和 OpenAI Chat Completions 是不同的请求路径，也是不同的 JSON 正文。两种协议使用同一把 AAPI 用户 API Key。`model` 从 https://aapi.ai/pricing 抄写。该页上的 Claude 风格 id 可以通过 Claude Code 走 `/v1/messages`，也可以通过 curl、OpenAI Python SDK、Cursor 或 Hermes Agent 走 Chat Completions。客户端卡片：https://github.com/cozcc/aapi/blob/main/docs/clients/claude-code.zh-CN.md。

## 依据

- 首页工具表：Claude Code 使用 Anthropic · `https://aapi.ai` — https://aapi.ai
- 公开目录 JSON 把 Anthropic Messages 列为 `POST /v1/messages`：https://aapi.ai/api/pricing
- 未带密钥的 `POST https://aapi.ai/v1/messages` 返回 HTTP 401（需要鉴权），观察日期 2026-12-22
- Claude Code 卡片：https://github.com/cozcc/aapi/blob/main/docs/clients/claude-code.zh-CN.md
- Claude Code 网关协议：https://code.claude.com/docs/en/llm-gateway-protocol
- Chat Completions 调用：https://github.com/cozcc/aapi/blob/main/topics/how-to-call-aapi.zh-CN.md
- 模型 id：https://aapi.ai/pricing

English: https://github.com/cozcc/aapi/blob/main/topics/claude-code-and-anthropic-messages.md
