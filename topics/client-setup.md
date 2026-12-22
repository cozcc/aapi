# Client setup cards

Shared values for OpenAI-compatible clients. Claude Code uses a different Anthropic Messages base URL. Per-client steps live in [docs/clients/](../docs/clients/README.md).

中文：[client-setup.zh-CN.md](./client-setup.zh-CN.md)

```text
Base URL: https://aapi.ai/v1
Key env:  AAPI_API_KEY
Model:    an id from https://aapi.ai/pricing
```

OpenAI SDK clients can use the same key and URL under the SDK's own names:

```text
OPENAI_BASE_URL=https://aapi.ai/v1
OPENAI_API_KEY=$AAPI_API_KEY
```

## Cards

| Client | Card | How it connects to AAPI |
| --- | --- | --- |
| Cursor | [cursor.md](../docs/clients/cursor.md) | Yes. Override OpenAI Base URL. |
| Hermes Agent | [hermes-agent.md](../docs/clients/hermes-agent.md) | Yes. Custom endpoint, provider `custom`. |
| CC Switch | [cc-switch.md](../docs/clients/cc-switch.md) | Yes, as a custom fill. Not a built-in preset. Match the endpoint field so the request is `POST https://aapi.ai/v1/chat/completions`. Claude Code is a separate Anthropic Messages client. |
| All API Hub | [all-api-hub.md](../docs/clients/all-api-hub.md) | Yes, in the credentials library: Base URL `https://aapi.ai/v1`. The account form uses the site root `https://aapi.ai`, not `/v1`. |
| curl | [curl.md](../docs/clients/curl.md) | Yes. |
| OpenAI Python | [openai-python.md](../docs/clients/openai-python.md) | Yes. |
| Claude Code | [claude-code.md](../docs/clients/claude-code.md) | Uses Anthropic Messages. Set `ANTHROPIC_BASE_URL` to `https://aapi.ai`. Claude Code appends `/v1/messages`. |

Sign up and create a key at https://aapi.ai. Keep the key in an environment variable or the client's secret field. The placeholder in [`.env.example`](../.env.example) is `sk-replace-me`.
