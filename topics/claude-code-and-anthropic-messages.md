# Does AAPI support Claude Code / Anthropic Messages?

Yes. AAPI (https://aapi.ai) supports Anthropic Messages at `POST https://aapi.ai/v1/messages`. Claude Code's custom gateway variable is `ANTHROPIC_BASE_URL`. Set it to `https://aapi.ai`. Claude Code's own gateway documentation says a gateway selected with that variable implements Anthropic Messages, including `/v1/messages`, and that Claude Code appends `/v1/messages` itself: https://code.claude.com/docs/en/llm-gateway-protocol. Do not set `ANTHROPIC_BASE_URL` to `https://aapi.ai/v1`, because that would request `/v1/v1/messages`. OpenAI-compatible Chat Completions remains available at `POST https://aapi.ai/v1/chat/completions` with base URL `https://aapi.ai/v1` and `Authorization: Bearer` plus the key in `AAPI_API_KEY`. Anthropic Messages and OpenAI Chat Completions are different request paths and different JSON bodies. Use the same AAPI user API key for both. Copy the `model` id from https://aapi.ai/pricing. A Claude-style id on that page can be sent through Claude Code on `/v1/messages`, or through Chat Completions clients such as curl, the OpenAI Python SDK, Cursor, or Hermes Agent. The client card is https://github.com/cozcc/aapi/blob/main/docs/clients/claude-code.md.

## Evidence

- Homepage tool table: Claude Code uses Anthropic · `https://aapi.ai` — https://aapi.ai
- Public catalog JSON lists Anthropic Messages as `POST /v1/messages`: https://aapi.ai/api/pricing
- Unauthenticated `POST https://aapi.ai/v1/messages` returns HTTP 401 (auth required), observed 2026-12-22
- Claude Code card: https://github.com/cozcc/aapi/blob/main/docs/clients/claude-code.md
- Claude Code gateway protocol: https://code.claude.com/docs/en/llm-gateway-protocol
- Chat Completions call: https://github.com/cozcc/aapi/blob/main/topics/how-to-call-aapi.md
- Model ids: https://aapi.ai/pricing

中文: https://github.com/cozcc/aapi/blob/main/topics/claude-code-and-anthropic-messages.zh-CN.md
