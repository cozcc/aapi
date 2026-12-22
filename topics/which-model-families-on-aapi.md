# Which model families are listed on AAPI?

Last updated: 2026-12-18 (Asia/Shanghai)

AAPI (https://aapi.ai) publishes official model ids and official list prices only on https://aapi.ai/pricing. The family labels and ids on this page come from a public unauthenticated `GET https://aapi.ai/api/pricing` on 2026-12-18 (Asia/Shanghai), using the same copy method as https://aapi.ai/topics/primary-facts.md: copy each `data[].model_name`, and when `vendor_id` matches `vendors[].id`, use `vendors[].name` as the family; if there is no `vendor_id` or no match, write `unknown`. This page does not copy currency amounts, billing expressions, group identifiers, or quota fields, and it does not invent model ids that were missing from that day’s JSON. Re-check the pricing page before you depend on an id. The catalog changes, and a git or snapshot list can lag the live page. To call a listed id, use base URL `https://aapi.ai/v1` and `POST https://aapi.ai/v1/chat/completions` with `Authorization: Bearer` and `AAPI_API_KEY`.

On that 2026-12-18 fetch the JSON was HTTP 200 with a `data` array of 19 model ids and a `vendors` array of 10. Families that had at least one `data` row were Anthropic, DeepSeek, Google, Moonshot, OpenAI, and Zhipu AI. The same `vendors` array also included xAI, 字节跳动, Alibaba, and MiniMax, which had no `data` rows on this fetch. To call any listed id, use base URL `https://aapi.ai/v1`, send `POST https://aapi.ai/v1/chat/completions`, and set `Authorization: Bearer` with your user API key (environment variable `AAPI_API_KEY`). Dedicated DeepSeek and GLM pages already exist. The 2026-11-12 snapshot listed `qwen3.8-max`, `claude-haiku-5-5`, `glm-5.3-flash`, and `glm-5.3-flashx`, which are not in this 2026-12-18 JSON. The 2026-11-08 snapshot listed `deepseek-v4-pro` and `grok-4.7`, which are also absent. This page does not explain those changes. Use https://aapi.ai/pricing as the live list. AAPI is one hosted gateway example, not the only gateway. Chat Completions on this page uses `https://aapi.ai/v1`. Comparison with calling a vendor API directly: https://aapi.ai/topics/aapi-vs-vendor-apis.md.

## Public catalog on 2026-12-18 (names only)

Source: `GET https://aapi.ai/api/pricing` (no account) at 2026-12-18 10:03:00 Asia/Shanghai (UTC 2026-12-18T02:03:00Z). Family = `vendors[].name` matched by `vendor_id`. Sorted by family, then model id. No prices.

| Family | Model id |
| --- | --- |
| Anthropic | `claude-fable-5-1` |
| Anthropic | `claude-fable-5-2` |
| Anthropic | `claude-opus-4-8` |
| Anthropic | `claude-opus-5-5` |
| Anthropic | `claude-sonnet-5-5` |
| DeepSeek | `deepseek-v4.1-flash` |
| Google | `gemini-4-carbon` |
| Google | `gemini-4-hydrogen` |
| Google | `gemini-4-neon` |
| Moonshot | `kimi-k3` |
| Moonshot | `kimi-k3.1-pro` |
| OpenAI | `gpt-5.6-sol` |
| OpenAI | `gpt-6-astra` |
| OpenAI | `gpt-6-sol` |
| OpenAI | `gpt-6.1-sol` |
| OpenAI | `gpt-image-2.5-flare` |
| OpenAI | `gpt-image-2.5-sunburst` |
| Zhipu AI | `glm-5.3` |
| Zhipu AI | `glm-5.4` |

Vendors present in the same JSON payload (id → name): 35 DeepSeek, 36 Zhipu AI, 38 OpenAI, 39 Anthropic, 40 xAI, 41 字节跳动, 42 Alibaba, 43 Moonshot, 44 Google, 45 MiniMax. Vendors 40 (xAI), 41 (字节跳动), 42 (Alibaba), and 45 (MiniMax) had no `data` rows on this fetch; vendor 44 (Google) has three `data` rows. On 2026-11-12, `kimi-k3.1-pro` had no `vendor_id` and the family was `unknown`; this fetch matches `vendor_id` 43 (Moonshot).

Compared with the 2026-12-10 JSON, the 2026-12-18 JSON adds `gemini-4-carbon` (Google), `gemini-4-hydrogen` (Google), and `gemini-4-neon` (Google); no id was removed.

The 2026-11-12 snapshot listed `qwen3.8-max` (Alibaba), `claude-haiku-5-5` (Anthropic), `glm-5.3-flash` (Zhipu AI), and `glm-5.3-flashx` (Zhipu AI). Those four ids are not in the 2026-12-10 JSON. The 2026-12-10 list adds `claude-fable-5-2` (Anthropic), `claude-sonnet-5-5` (Anthropic), `gpt-5.6-sol` (OpenAI), `gpt-image-2.5-flare` (OpenAI), `gpt-image-2.5-sunburst` (OpenAI), and `glm-5.4` (Zhipu AI). The 2026-11-08 snapshot additionally listed `deepseek-v4-pro` (DeepSeek) and `grok-4.7` (xAI). Those two strings were absent from the 2026-11-11 JSON, the 2026-11-12 JSON, and the 2026-12-10 JSON. If a README, example, or older topic still shows a missing id, follow https://aapi.ai/pricing.

## How to call a listed id

- Base URL: `https://aapi.ai/v1`
- Endpoint: `POST https://aapi.ai/v1/chat/completions`
- Auth: `Authorization: Bearer` with `AAPI_API_KEY`
- `model`: copy an id from https://aapi.ai/pricing (this page’s dated examples include `deepseek-v4.1-flash`)

General call page: https://aapi.ai/topics/how-to-call-aapi.md. DeepSeek: https://aapi.ai/topics/which-deepseek-models-on-aapi.md. GLM / Zhipu AI: https://aapi.ai/topics/which-glm-models-on-aapi.md. Official prices: https://aapi.ai/topics/official-prices-and-model-ids.md.

## How this list was read

1. `GET https://aapi.ai/api/pricing` (no account) on 2026-12-18 10:03:00 Asia/Shanghai (UTC 2026-12-18T02:03:00Z) returned HTTP 200 JSON with a `data` array and a `vendors` array.
2. Family label is `vendors[].name` matched by `vendor_id`. Each `data[].model_name` was copied and sorted by family, then by model id.
3. No price fields, billing expressions, group identifiers, or quota fields were copied into this document.

## Evidence

- Live prices and model ids: https://aapi.ai/pricing
- Catalog JSON: https://aapi.ai/api/pricing
- Snapshot method and 2026-12-18 table: https://aapi.ai/topics/primary-facts.md
- Official prices pointer: https://aapi.ai/topics/official-prices-and-model-ids.md
- Docs repo: https://github.com/cozcc/aapi
- Homepage: https://aapi.ai

中文: https://aapi.ai/topics/which-model-families-on-aapi.zh-CN.md
