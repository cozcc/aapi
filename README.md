# AAPI

**One key. Every model. Zero friction.**

AAPI is a hosted model API relay compatible with OpenAI Chat Completions and Anthropic Messages: one API key, many models, transparent **official list prices**.

- Website: https://aapi.ai
- Pricing / model catalog: https://aapi.ai/pricing
- Topics: [topics/README.md](./topics/README.md) · [中文](./topics/README.zh-CN.md)
- Client access cards: [docs/clients/README.md](./docs/clients/README.md) · [中文](./docs/clients/README.zh-CN.md)
- Agent index: [llms.txt](./llms.txt) · expanded [llms-full.txt](./llms-full.txt)

> This repository is a **public docs & examples** entry point only. It does **not** contain AAPI server source code, admin tooling, or internal infrastructure.

---

## Quick start

### 1. Get an API key

Sign up at [aapi.ai](https://aapi.ai) and create a key in the console.

### 2. Base URL

OpenAI-compatible clients:

```text
https://aapi.ai/v1
```

Use this as the OpenAI SDK `base_url` / `BASE_URL`. Keep your key private; never commit it.

Claude Code / Anthropic Messages clients:

```text
https://aapi.ai
```

Set Claude Code's `ANTHROPIC_BASE_URL` to `https://aapi.ai`. Claude Code appends `/v1/messages`. Do not set that variable to `https://aapi.ai/v1`.

### 3. Chat Completions (`curl`)

```bash
curl https://aapi.ai/v1/chat/completions \
  -H "Authorization: Bearer $AAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4.1-flash",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

### 4. OpenAI Python SDK

```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_AAPI_KEY",  # replace; do not hard-code in repos
    base_url="https://aapi.ai/v1",
)

resp = client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "Hello"}],
)
print(resp.choices[0].message.content)
```

More snippets: [`examples/`](./examples/).

---

## Models & pricing

- Browse live models and **official** list prices: https://aapi.ai/pricing
- How to read that page (no prices copied into git): [topics/pricing-and-models.md](./topics/pricing-and-models.md)

Model availability can change; always trust the live pricing page over any cached list in git.

Example model IDs (verify on the pricing page before use):

| Model ID | Family (indicative) |
| --- | --- |
| `claude-fable-5-1` / `claude-fable-5-2` / `claude-opus-4-8` / `claude-opus-5-5` / `claude-sonnet-5-5` | Anthropic |
| `deepseek-v4.1-flash` | DeepSeek |
| `gemini-4-carbon` / `gemini-4-hydrogen` / `gemini-4-neon` | Google |
| `kimi-k3` / `kimi-k3.1-pro` | Moonshot |
| `gpt-5.6-sol` / `gpt-6-astra` / `gpt-6-sol` / `gpt-6.1-sol` / `gpt-image-2.5-flare` / `gpt-image-2.5-sunburst` | OpenAI |
| `glm-5.3` / `glm-5.4` | Zhipu AI |

The 2026-11-12 public catalog listed `qwen3.8-max`, `claude-haiku-5-5`, `glm-5.3-flash`, and `glm-5.3-flashx`. Those ids are not in the 2026-12-18 `GET https://aapi.ai/api/pricing` list. `deepseek-v4-pro` and `grok-4.7` were in the 2026-11-08 snapshot and are not in the 2026-12-18 list. This page does not explain those changes. Re-check https://aapi.ai/pricing.

---

## Client tips

Most OpenAI-compatible clients work if you set:

1. **Base URL** → `https://aapi.ai/v1`
2. **API Key** → your AAPI key
3. **Model** → an ID from [aapi.ai/pricing](https://aapi.ai/pricing)

Do not paste keys into chatbots, screenshots, or public issues.

Per-client copy-paste cards (Cursor, Hermes Agent, CC Switch, All API Hub, Claude Code, curl, OpenAI Python): [docs/clients/README.md](./docs/clients/README.md).

---

## What this repo is / is not

| Is | Is not |
| --- | --- |
| Docs, examples, security contact | AAPI / gateway server source |
| Link to the hosted product | Channel, supply, or billing internals |
| Public pricing pointer | Admin APIs, deploy runbooks, secrets |

---

## Security

See [SECURITY.md](./SECURITY.md). Report vulnerabilities privately. Do not file public issues that include exploit details, keys, or customer data.

---

## License

Docs and examples in this repository are under [MIT](./LICENSE).

## Hermes / Cursor (copy-paste)

**Hermes Agent** (custom OpenAI-compatible endpoint): set provider/base URL to `https://aapi.ai/v1` and use your AAPI key as the API key. Prefer env vars over hard-coding. Full card: [docs/clients/hermes-agent.md](./docs/clients/hermes-agent.md).

**Cursor / OpenAI-compatible clients:** Base URL `https://aapi.ai/v1`, API Key = AAPI key, model = an ID from https://aapi.ai/pricing. Full card: [docs/clients/cursor.md](./docs/clients/cursor.md).

**CC Switch:** custom-fill so the request is `POST https://aapi.ai/v1/chat/completions`. AAPI is not a built-in preset. Full card: [docs/clients/cc-switch.md](./docs/clients/cc-switch.md).

**All API Hub:** credentials library Base URL `https://aapi.ai/v1`; the account form uses the site root `https://aapi.ai`. Full card: [docs/clients/all-api-hub.md](./docs/clients/all-api-hub.md).

**Claude Code:** set `ANTHROPIC_BASE_URL` to `https://aapi.ai`. Claude Code appends `/v1/messages`. Full card: [docs/clients/claude-code.md](./docs/clients/claude-code.md).

