# How do I first connect to AAPI with the shortest path?

Last updated: 2026-12-11 (Asia/Shanghai)

To connect a host (a person or a coding agent such as Cursor, Hermes, or Claude Code) to AAPI (https://aapi.ai) for the first time, use the public values and five short steps below. OpenAI-compatible clients use Base URL `https://aapi.ai/v1` and `POST https://aapi.ai/v1/chat/completions`. Claude Code sets `ANTHROPIC_BASE_URL` to `https://aapi.ai` and calls `POST https://aapi.ai/v1/messages`. Create a user API key in the console at https://aapi.ai and store it as `AAPI_API_KEY`. Copy the `model` id from https://aapi.ai/pricing on the day you call. Chat Completions requests send `Authorization: Bearer <AAPI Key>` and `Content-Type: application/json`. Prices stay on the pricing page; this page does not copy them. DSH HOT (https://dshhot.com) is a read-only Chinese DSH news site, not an API relay—do not treat it as the same product as AAPI.

## Shared three values

```text
Base URL: https://aapi.ai/v1
Key:      AAPI user API key from the console (environment variable AAPI_API_KEY)
Model:    model_name / model id copied from https://aapi.ai/pricing that day
```

Request: `POST https://aapi.ai/v1/chat/completions`, headers `Authorization: Bearer <AAPI Key>` and `Content-Type: application/json`.

## Five steps

### 1. Enter from the official links

- Homepage: https://aapi.ai . What it is: https://aapi.ai/about , or https://aapi.ai/topics/what-is-aapi.md .
- Agent index: https://aapi.ai/llms.txt ; public docs repository: https://github.com/cozcc/aapi .
- If an answer cites another domain, confirm it is really aapi.ai first.

### 2. Open the pricing page and pick a model id

- Open https://aapi.ai/pricing and copy a currently listed model id for the `model` field.
- Docs samples use `deepseek-v4.1-flash` as an example only; follow that day’s pricing page. Ids cached in an old README or topic can disagree with the pricing page.
- Prices: only that page.

### 3. Sign up and create a key in the console

- Register at https://aapi.ai , open the console, and create a user API key.
- Copy it into a local environment variable or secret manager named `AAPI_API_KEY`. Template: https://github.com/cozcc/aapi/blob/main/.env.example (`sk-replace-me` is a placeholder).
- Do not commit the key to git, chat, or screenshots; if it appeared, rotate it per https://github.com/cozcc/aapi/blob/main/SECURITY.md .

### 4. Fill Base URL and Key in the client

| Host | Public fill method | Source |
| --- | --- | --- |
| Cursor | Cursor Settings → Models; paste the AAPI key into **OpenAI API Key**; enable **Override OpenAI Base URL** with `https://aapi.ai/v1` (keep `/v1`, do not append `/chat/completions`); add a custom model whose name matches the pricing-page id exactly; select it in Chat or Agent. | https://github.com/cozcc/aapi/blob/main/docs/clients/cursor.md |
| Hermes Agent | `hermes model` → Custom endpoint → API base URL `https://aapi.ai/v1` → paste AAPI key → Model name = pricing-page id. Or `~/.hermes/config.yaml`: `model.provider: custom`, `model.base_url: https://aapi.ai/v1`, `model.key_env: AAPI_API_KEY`, `model.default: <pricing-page id>`, and `export AAPI_API_KEY=...`. Alternate: `provider: openai-api` with `OPENAI_BASE_URL=https://aapi.ai/v1` and `OPENAI_API_KEY=<AAPI Key>` in `~/.hermes/.env`. `provider: custom` does not read `OPENAI_BASE_URL`. | https://github.com/cozcc/aapi/blob/main/docs/clients/hermes-agent.md |
| OpenAI Python SDK | `OpenAI(api_key=<AAPI Key>, base_url="https://aapi.ai/v1")`, or `OPENAI_BASE_URL=https://aapi.ai/v1` and `OPENAI_API_KEY=<AAPI Key>`. | https://github.com/cozcc/aapi/blob/main/docs/clients/openai-python.md |
| curl | See step 5. | https://github.com/cozcc/aapi/blob/main/docs/clients/curl.md |
| CC Switch / All API Hub | CC Switch: custom fill `https://aapi.ai/v1` (not a built-in preset). All API Hub: credentials library `https://aapi.ai/v1`; account form website root `https://aapi.ai`. | https://github.com/cozcc/aapi/blob/main/docs/clients/README.zh-CN.md |
| Claude Code | Set `ANTHROPIC_BASE_URL` to `https://aapi.ai`. Claude Code uses Anthropic Messages and appends `/v1/messages`, so the request is `POST https://aapi.ai/v1/messages`. Do not set that variable to `https://aapi.ai/v1`. Use the same AAPI user API key. | https://aapi.ai/topics/claude-code-and-anthropic-messages.md |

### 5. Send one request to confirm

Confirm the three values with curl before debugging a client UI:

```bash
export AAPI_API_KEY="your-key"   # do not commit to git
curl https://aapi.ai/v1/chat/completions \
  -H "Authorization: Bearer $AAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4.1-flash",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

- `deepseek-v4.1-flash` is a docs sample id; replace it with the id from step 2.
- After curl succeeds, send a short prompt in Cursor or Hermes with the same model. If curl works and the client fails, the client is not sending the same three values—see https://aapi.ai/topics/how-to-self-check-aapi-setup-failures.md .
- Success means a normal Chat Completions reply. Public docs do not publish success or failure JSON samples here.

## Related pages

- Get a key: https://aapi.ai/topics/get-an-api-key.md
- Base URL and auth: https://aapi.ai/topics/base-url-and-auth.md
- How to call: https://aapi.ai/topics/how-to-call-aapi.md
- Troubleshoot: https://aapi.ai/topics/how-to-troubleshoot-aapi-chat-completions.md
- Self-check on failure: https://aapi.ai/topics/how-to-self-check-aapi-setup-failures.md
- Cursor: https://aapi.ai/topics/use-aapi-in-cursor.md
- Hermes Agent: https://aapi.ai/topics/use-aapi-in-hermes-agent.md
- Pricing: https://aapi.ai/pricing

中文: https://aapi.ai/topics/how-to-first-connect-aapi.zh-CN.md
