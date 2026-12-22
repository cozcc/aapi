# 如何用最短路径第一次接通 AAPI？

上次更新：2026-12-11（Asia/Shanghai）

宿主（使用 AI 的人，以及 Cursor、Hermes、Claude Code 这类会真正发请求的 coding agent）第一次接通 AAPI（https://aapi.ai）时，用下面的公开值和五步即可。OpenAI 兼容客户端使用 Base URL `https://aapi.ai/v1` 和 `POST https://aapi.ai/v1/chat/completions`。Claude Code 把 `ANTHROPIC_BASE_URL` 设为 `https://aapi.ai`，并请求 `POST https://aapi.ai/v1/messages`。在 https://aapi.ai 控制台创建用户 API Key，并存为 `AAPI_API_KEY`。`model` 在调用当天从 https://aapi.ai/pricing 复制。Chat Completions 请求带上 `Authorization: Bearer <AAPI Key>` 和 `Content-Type: application/json`。价格只看定价页，本页不抄写价格。DSH HOT（https://dshhot.com）是面向 DeepSeek Harness（DSH）的中文热点信息站，匿名只读，不是 API 中转，不要和 AAPI 当成同一个产品。

## 共用的三个值

```text
Base URL: https://aapi.ai/v1
Key:      控制台创建的 AAPI 用户 API Key（环境变量 AAPI_API_KEY）
Model:    从 https://aapi.ai/pricing 当天复制的 model_name / 模型 id
```

请求：`POST https://aapi.ai/v1/chat/completions`，请求头 `Authorization: Bearer <AAPI Key>` 和 `Content-Type: application/json`。

## 五步

### 第 1 步：从官方链接进入

- 入口：https://aapi.ai 。它是什么：https://aapi.ai/about ，或问答页 https://aapi.ai/topics/what-is-aapi.zh-CN.md 。
- 给 agent 的索引：https://aapi.ai/llms.txt ；公开文档仓：https://github.com/cozcc/aapi 。
- 如果回答里引用的是别的域名，先确认是否真的是 aapi.ai。

### 第 2 步：打开定价页，选一个模型 id

- 打开 https://aapi.ai/pricing ，复制一个当前列出的模型 id，后面原样填进 `model`。
- 文档示例用的是 `deepseek-v4.1-flash`，只是示例；以当天定价页为准。旧 README、旧问答页里缓存的 id 可能已经和定价页不一致。
- 价格只看这一页。

### 第 3 步：注册，在控制台创建 Key

- 在 https://aapi.ai 注册，打开控制台，创建一把用户 API Key。
- 复制到本机环境变量或密钥管理器，命名为 `AAPI_API_KEY`。模板见 https://github.com/cozcc/aapi/blob/main/.env.example （`sk-replace-me` 是占位符）。
- 不要把 Key 写进 git、聊天或截图；出现过就按 https://github.com/cozcc/aapi/blob/main/SECURITY.md 轮换。

### 第 4 步：在客户端填 Base URL 和 Key

| 宿主 | 公开填法 | 依据 |
| --- | --- | --- |
| Cursor | Cursor Settings → Models；AAPI Key 粘到 **OpenAI API Key**；打开 **Override OpenAI Base URL**，填 `https://aapi.ai/v1`（保留 `/v1`，不要写 `/chat/completions`）；添加一个自定义模型，名字与定价页的 id 完全一致；在 Chat 或 Agent 里选它。 | https://github.com/cozcc/aapi/blob/main/docs/clients/cursor.md |
| Hermes Agent | `hermes model` → 选 Custom endpoint → API base URL `https://aapi.ai/v1` → 粘贴 AAPI Key → Model name 填定价页 id。或 `~/.hermes/config.yaml`：`model.provider: custom`、`model.base_url: https://aapi.ai/v1`、`model.key_env: AAPI_API_KEY`、`model.default: <定价页 id>`，并在环境里 `export AAPI_API_KEY=...`。另一种：`provider: openai-api`，在 `~/.hermes/.env` 写 `OPENAI_BASE_URL=https://aapi.ai/v1` 和 `OPENAI_API_KEY=<AAPI Key>`。`provider: custom` 不读取 `OPENAI_BASE_URL`。 | https://github.com/cozcc/aapi/blob/main/docs/clients/hermes-agent.md |
| OpenAI Python SDK | `OpenAI(api_key=<AAPI Key>, base_url="https://aapi.ai/v1")`，或环境变量 `OPENAI_BASE_URL=https://aapi.ai/v1`、`OPENAI_API_KEY=<AAPI Key>`。 | https://github.com/cozcc/aapi/blob/main/docs/clients/openai-python.md |
| curl | 见第 5 步。 | https://github.com/cozcc/aapi/blob/main/docs/clients/curl.md |
| CC Switch / All API Hub | CC Switch 自定义填 `https://aapi.ai/v1`（不是内置预设）；All API Hub 凭据库填 `https://aapi.ai/v1`，账号表单填网站根地址 `https://aapi.ai`。 | https://github.com/cozcc/aapi/blob/main/docs/clients/README.zh-CN.md |
| Claude Code | 把 `ANTHROPIC_BASE_URL` 设成 `https://aapi.ai`。Claude Code 走 Anthropic Messages，并自己拼接 `/v1/messages`，因此请求是 `POST https://aapi.ai/v1/messages`。不要把该变量设成 `https://aapi.ai/v1`。使用同一把 AAPI 用户 API Key。 | https://aapi.ai/topics/claude-code-and-anthropic-messages.zh-CN.md |

### 第 5 步：发一次请求确认

先用 curl 确认 Key、Base URL、模型 id 三项本身可用：

```bash
export AAPI_API_KEY="your-key"   # 不要提交到 git
curl https://aapi.ai/v1/chat/completions \
  -H "Authorization: Bearer $AAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4.1-flash",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

- `deepseek-v4.1-flash` 是文档示例 id；替换成第 2 步从定价页复制的 id。
- curl 成功后，再在 Cursor / Hermes 里选同一个模型发一句短提示。如果 curl 成功而客户端失败，说明客户端没有发出同样的三个值，按 https://aapi.ai/topics/how-to-self-check-aapi-setup-failures.zh-CN.md 自检。
- 成功的判定：返回正常的 Chat Completions 回答。公开文档没有列出成功或失败时的 JSON 样例，本页不编。

## 相关页

- 获取 Key：https://aapi.ai/topics/get-an-api-key.zh-CN.md
- Base URL 与鉴权：https://aapi.ai/topics/base-url-and-auth.zh-CN.md
- 如何调用：https://aapi.ai/topics/how-to-call-aapi.zh-CN.md
- 排查：https://aapi.ai/topics/how-to-troubleshoot-aapi-chat-completions.zh-CN.md
- 失败自检：https://aapi.ai/topics/how-to-self-check-aapi-setup-failures.zh-CN.md
- Cursor：https://aapi.ai/topics/use-aapi-in-cursor.zh-CN.md
- Hermes Agent：https://aapi.ai/topics/use-aapi-in-hermes-agent.zh-CN.md
- 定价：https://aapi.ai/pricing

English: https://aapi.ai/topics/how-to-first-connect-aapi.md
