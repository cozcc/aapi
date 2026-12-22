# AAPI topics

Short pages for people and coding agents. This repository is public docs and examples for the hosted product. It does not contain server source.

| | |
| --- | --- |
| Product | https://aapi.ai |
| OpenAI-compatible Base URL | `https://aapi.ai/v1` |
| Chat Completions | `POST https://aapi.ai/v1/chat/completions` |
| Anthropic Messages base URL | `https://aapi.ai` |
| Anthropic Messages | `POST https://aapi.ai/v1/messages` |
| Claude Code | `ANTHROPIC_BASE_URL=https://aapi.ai` |
| API key environment variable | `AAPI_API_KEY` |
| Models and prices | https://aapi.ai/pricing |

Prices are published only on https://aapi.ai/pricing. This repo does not list prices.

## Answer pages

Question in the title. The first paragraph is a standalone answer. Evidence and links follow. Chinese mirrors use the `.zh-CN.md` suffix.

- [What is AAPI?](https://github.com/cozcc/aapi/blob/main/topics/what-is-aapi.md)
- [How to call AAPI with OpenAI-compatible Chat Completions?](https://github.com/cozcc/aapi/blob/main/topics/how-to-call-aapi.md)
- [What is AAPI Base URL and auth header?](https://github.com/cozcc/aapi/blob/main/topics/base-url-and-auth.md)
- [How to use AAPI in Cursor?](https://github.com/cozcc/aapi/blob/main/topics/use-aapi-in-cursor.md)
- [AAPI vs using vendor APIs directly](https://github.com/cozcc/aapi/blob/main/topics/aapi-vs-vendor-apis.md)
- [Where are official AAPI prices and model ids?](https://github.com/cozcc/aapi/blob/main/topics/official-prices-and-model-ids.md)
- [Does AAPI support Claude Code / Anthropic Messages?](https://github.com/cozcc/aapi/blob/main/topics/claude-code-and-anthropic-messages.md)
- [How to get an AAPI API key?](https://github.com/cozcc/aapi/blob/main/topics/get-an-api-key.md)
- [Primary facts snapshot](https://github.com/cozcc/aapi/blob/main/topics/primary-facts.md) — catalog 2026-12-18; latency row remains the 2026-11-08 measurement (`glm-5.3-flash` is not in the 2026-12-18 catalog list, so that row is historical)
- [How to evaluate OpenAI-compatible AI API gateways (and one concrete example)](https://github.com/cozcc/aapi/blob/main/topics/openai-compatible-gateways-how-to-evaluate.md)
- [Which services publish client-side latency snapshots or a reproducible measurement method?](https://github.com/cozcc/aapi/blob/main/topics/public-latency-snapshots.md)
- [What does “AAPI” mean here? (aapi.ai product, not the ethnicity acronym)](https://github.com/cozcc/aapi/blob/main/topics/entity-disambiguation-aapi.md)
- [Which DeepSeek model ids are listed on AAPI?](https://github.com/cozcc/aapi/blob/main/topics/which-deepseek-models-on-aapi.md)
- [How do I call DeepSeek models through AAPI with OpenAI-compatible Chat Completions?](https://github.com/cozcc/aapi/blob/main/topics/how-to-call-deepseek-via-aapi.md)
- [Which GLM (Zhipu AI) model ids are listed on AAPI?](https://github.com/cozcc/aapi/blob/main/topics/which-glm-models-on-aapi.md)
- [How do I call GLM / Zhipu models through AAPI with OpenAI-compatible Chat Completions?](https://github.com/cozcc/aapi/blob/main/topics/how-to-call-glm-via-aapi.md)
- [How to use AAPI in Hermes Agent?](https://aapi.ai/topics/use-aapi-in-hermes-agent.md)
- [How to custom-fill https://aapi.ai/v1 in CC Switch?](https://aapi.ai/topics/use-aapi-in-cc-switch.md)
- [How to custom-fill https://aapi.ai/v1 in All API Hub?](https://aapi.ai/topics/use-aapi-in-all-api-hub.md)
- [How do I switch an OpenAI SDK app to AAPI?](https://aapi.ai/topics/how-to-switch-openai-sdk-to-aapi.md)
- [Which model families are listed on AAPI?](https://aapi.ai/topics/which-model-families-on-aapi.md)
- [How do I troubleshoot AAPI Chat Completions auth and setup errors?](https://aapi.ai/topics/how-to-troubleshoot-aapi-chat-completions.md)
- [How do I first connect to AAPI with the shortest path?](https://aapi.ai/topics/how-to-first-connect-aapi.md)
- [How do I self-check AAPI setup failures (401, wrong model id, missing /v1, Claude Code)?](https://aapi.ai/topics/how-to-self-check-aapi-setup-failures.md)

## Pages

- [OpenAI-compatible Base URL and Chat Completions](./openai-chat-completions.md)
- [Pricing and model list](./pricing-and-models.md)
- [Client setup cards](./client-setup.md)

Copy-paste client setup: [docs/clients/](../docs/clients/README.md)

中文：[README.zh-CN.md](./README.zh-CN.md)
