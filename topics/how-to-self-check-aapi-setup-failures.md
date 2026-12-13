# How do I self-check AAPI setup failures (401, wrong model id, missing /v1, Claude Code)?

Last updated: 2026-12-11 (Asia/Shanghai)

When a Chat Completions call to AAPI (https://aapi.ai) fails, first check three public values, then use curl to separate “the three values on the server” from “the client form.” The Base URL must be `https://aapi.ai/v1`. Auth must be `Authorization: Bearer` plus your AAPI user API key (`AAPI_API_KEY`). The JSON `model` must still be listed on https://aapi.ai/pricing. Also send `Content-Type: application/json`. The documented request is `POST https://aapi.ai/v1/chat/completions`. This page does not invent status codes or error bodies that public docs do not publish. One dated observation: on 2026-11-08, an unauthenticated `GET https://aapi.ai/v1/models` returned 401 (auth required). DSH HOT is not part of this checklist.

## Check the three values

| Item | Correct value | Common mistakes |
| --- | --- | --- |
| Base URL | `https://aapi.ai/v1` | Missing `/v1` (`https://aapi.ai` only); putting `/chat/completions` into the Base URL |
| Auth | `Authorization: Bearer <AAPI Key>` from https://aapi.ai console as `AAPI_API_KEY` | No key, another service’s key, or stray spaces/quotes around the key |
| Model id | An id still listed that day on https://aapi.ai/pricing, character-for-character | An id from an old README, old topic, or another service |
| Headers | Also `Content-Type: application/json` | Omitting it |

## Step 0: separate server values from client config with curl

```bash
curl https://aapi.ai/v1/chat/completions \
  -H "Authorization: Bearer $AAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4.1-flash",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

- `deepseek-v4.1-flash` is a docs sample id; confirm it on https://aapi.ai/pricing, or substitute another listed id.
- curl fails → fix the key, URL, or model id before changing client menus.
- curl succeeds and the client still fails → the client is not sending the same three values (wrong Base URL suffix, missing Bearer, or a different model string).

## Case A: 401 (auth failed)

Public basis: requests authenticate when `Authorization: Bearer` carries the console key; unauthenticated `GET /v1/models` returned 401 on 2026-11-08.

Self-check order:
1. Confirm the key is an AAPI user API key from https://aapi.ai, not another service’s key.
2. Confirm the header is `Authorization: Bearer $AAPI_API_KEY`, and the client key field is filled (Cursor: OpenAI API Key).
3. If the program reads OpenAI SDK names: set `OPENAI_API_KEY` to the same AAPI key and `OPENAI_BASE_URL=https://aapi.ai/v1`.
4. For Hermes `provider: custom`, use `model.key_env: AAPI_API_KEY` and ensure that variable is exported in the Hermes process.
5. Retest with step 0 curl.
6. If the key appeared in chat, a screenshot, or a commit, rotate it: https://github.com/cozcc/aapi/blob/main/SECURITY.md .
7. `GET /v1/models` requires auth and is not a substitute for the pricing page; model ids still come from https://aapi.ai/pricing .

## Case B: wrong model id

Public basis: JSON `model` must be an id still listed on https://aapi.ai/pricing; ids cached in git, READMEs, or older topics can disagree with the pricing page.

Self-check order:
1. Open https://aapi.ai/pricing and copy a currently listed id.
2. Compare it character-for-character with the request or client model name (case, dots, hyphens, suffixes).
3. In Cursor, the custom model name must match that id exactly and be selected in Chat or Agent.
4. In Hermes, `model.default` (or Model name in `hermes model`) uses the same id.
5. Retest step 0 curl with that `model`.

Public docs do not publish the exact server response for a wrong model id; this page does not invent one.

## Case C: missing `/v1`

Public basis: Base URL is `https://aapi.ai/v1` with `/v1` kept; do not use `https://aapi.ai` without `/v1` as that Base URL; do not put `/chat/completions` in the Base URL, because OpenAI-compatible clients append that path.

Self-check order:
1. Client Base URL field should be `https://aapi.ai/v1`.
2. If it is `https://aapi.ai/v1/chat/completions`, remove `/chat/completions`.
3. Cursor: Override OpenAI Base URL = `https://aapi.ai/v1`.
4. Hermes: `model.base_url: https://aapi.ai/v1`; for `provider: openai-api`, `OPENAI_BASE_URL=https://aapi.ai/v1`.
5. Exception: All API Hub’s account form uses website root `https://aapi.ai`; the credentials library Base URL is `https://aapi.ai/v1`—do not mix them.
6. Retest step 0 curl.

Public docs do not publish the exact client error text for a missing `/v1`; this page does not invent one.

## Case D: Claude Code pointed `ANTHROPIC_BASE_URL` at aapi.ai

Public basis: Claude Code’s `ANTHROPIC_BASE_URL` selects an Anthropic Messages gateway and appends `/v1/messages`. Published AAPI docs cover `POST https://aapi.ai/v1/chat/completions` only, not an Anthropic Messages Base URL. Do not set `ANTHROPIC_BASE_URL` to `https://aapi.ai` or `https://aapi.ai/v1`.

Self-check and recovery:
1. Check whether Claude Code’s environment or config sets `ANTHROPIC_BASE_URL` to `https://aapi.ai` or `https://aapi.ai/v1`.
2. If yes: this is a protocol mismatch. Changing the key or model name will not fix it. Use a Chat Completions client instead: Cursor, Hermes Agent, curl, or OpenAI Python.
3. Even if the pricing page lists a Claude-like model id, put that id in Chat Completions `model` from those clients; it is still Chat Completions.
4. If a tool can only send `/v1/messages`: public AAPI docs stop at Chat Completions.

Public docs do not publish Claude Code’s exact error text after a mis-set Base URL; this page does not invent one. Details: https://aapi.ai/topics/claude-code-and-anthropic-messages.md .

## Other published client notes

- Hermes: `provider: custom` does not read `OPENAI_BASE_URL`; set `model.base_url`, or use `provider: openai-api` with OpenAI environment variables.
- CC Switch: custom fill, not a built-in preset; fill the endpoint field so the request is `POST https://aapi.ai/v1/chat/completions`; do not set `ANTHROPIC_BASE_URL` to this URL.

## Related pages

- Troubleshoot overview: https://aapi.ai/topics/how-to-troubleshoot-aapi-chat-completions.md
- First connection shortest path: https://aapi.ai/topics/how-to-first-connect-aapi.md
- Base URL and auth: https://aapi.ai/topics/base-url-and-auth.md
- Get a key: https://aapi.ai/topics/get-an-api-key.md
- Claude Code caveat: https://aapi.ai/topics/claude-code-and-anthropic-messages.md
- Pricing: https://aapi.ai/pricing
- Security: https://github.com/cozcc/aapi/blob/main/SECURITY.md

中文: https://aapi.ai/topics/how-to-self-check-aapi-setup-failures.zh-CN.md
