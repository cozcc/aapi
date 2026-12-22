# Claude Code

Claude Code's custom gateway uses Anthropic Messages. Point `ANTHROPIC_BASE_URL` at AAPI's Anthropic base URL `https://aapi.ai`. Claude Code appends `/v1/messages` itself, so the request is `POST https://aapi.ai/v1/messages`.

中文：[claude-code.zh-CN.md](./claude-code.zh-CN.md)

## Card

```text
AAPI Anthropic base URL:  https://aapi.ai
Claude Code variable:     ANTHROPIC_BASE_URL=https://aapi.ai
AAPI key:                 the same user API key (AAPI_API_KEY)
AAPI model:               model_name from https://aapi.ai/pricing
AAPI request:             POST https://aapi.ai/v1/messages
```

Do not set `ANTHROPIC_BASE_URL` to `https://aapi.ai/v1`. Claude Code appends `/v1/messages`, so that value would request `/v1/v1/messages`.

OpenAI-compatible Chat Completions stays on a different base URL: `https://aapi.ai/v1`, request `POST https://aapi.ai/v1/chat/completions`.

Official Claude Code gateway docs: a gateway selected with `ANTHROPIC_BASE_URL` implements Anthropic Messages (`/v1/messages`; `/v1/messages/count_tokens` is optional in that protocol). Claude Code appends `/v1/messages` itself. https://code.claude.com/docs/en/llm-gateway-protocol · https://code.claude.com/docs/en/llm-gateway-connect

Claude Code sends the gateway credential as `ANTHROPIC_AUTH_TOKEN` (`Authorization: Bearer`) or `ANTHROPIC_API_KEY` (`x-api-key`). Put the AAPI user API key in the credential variable you use. This repository's Chat Completions examples send `Authorization: Bearer`.

## Minimal Claude Code setup

```bash
export ANTHROPIC_BASE_URL="https://aapi.ai"
export ANTHROPIC_AUTH_TOKEN="$AAPI_API_KEY"
# If Claude Code reports 401, try ANTHROPIC_API_KEY with the same AAPI key.
```

Use a Claude model id that https://aapi.ai/pricing currently lists. Confirm the id on that page before you depend on it.

## Chat Completions clients

The same AAPI key can also call Chat Completions:

- [Cursor](./cursor.md)
- [Hermes Agent](./hermes-agent.md)
- [curl](./curl.md)
- [OpenAI Python](./openai-python.md)

Topic page: [Does AAPI support Claude Code / Anthropic Messages?](../../topics/claude-code-and-anthropic-messages.md)
