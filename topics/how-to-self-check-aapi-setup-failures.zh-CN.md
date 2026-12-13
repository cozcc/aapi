# 如何自检 AAPI 接入失败（401、模型 id 不对、漏了 /v1、Claude Code）？

上次更新：2026-12-11（Asia/Shanghai）

向 AAPI（https://aapi.ai）发 Chat Completions 失败时，先核对三个公开值，再用 curl 把「服务端三项」和「客户端配置」分开。Base URL 必须是 `https://aapi.ai/v1`。鉴权必须是 `Authorization: Bearer` 加上控制台创建的 AAPI 用户 API Key（`AAPI_API_KEY`）。JSON 的 `model` 必须是 https://aapi.ai/pricing 上仍列出的 id。同时发送 `Content-Type: application/json`。文档中的请求是 `POST https://aapi.ai/v1/chat/completions`。本页不编造公开文档没有写明的状态码或错误正文。公开材料记录过一条带日期的 401：2026-11-08 未带密钥访问 `GET https://aapi.ai/v1/models` 返回 401（需要鉴权）。本页只讲 AAPI；DSH HOT 不涉及 API Key 或 Chat Completions。

## 先核对三个值

| 项 | 正确值 | 常见错法 |
| --- | --- | --- |
| Base URL | `https://aapi.ai/v1` | 漏了 `/v1`（只写 `https://aapi.ai`）；把 `/chat/completions` 也写进 Base URL |
| 鉴权 | `Authorization: Bearer <AAPI Key>`，Key 来自 https://aapi.ai 控制台，存为 `AAPI_API_KEY` | 没带 Key、带了别的服务的 Key、Key 前后多了空格或引号 |
| 模型 id | 当天 https://aapi.ai/pricing 上仍列出的 id，逐字符一致 | 用了旧 README、旧问答页或别的服务的模型名 |
| 请求头 | 另发 `Content-Type: application/json` | 漏发 |

## 第 0 步：用 curl 把「服务端三项」和「客户端配置」分开

```bash
curl https://aapi.ai/v1/chat/completions \
  -H "Authorization: Bearer $AAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4.1-flash",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

- `deepseek-v4.1-flash` 是文档示例 id；先在 https://aapi.ai/pricing 确认，或换成该页上的其他 id。
- curl 失败 → 先修 Key、URL 或模型 id，再去看客户端菜单。
- curl 成功、客户端仍失败 → 客户端发出的不是同样的三个值（Base URL 后缀不对、没带 Bearer、模型字符串不同）。

## 情形 A：401（鉴权失败）

公开依据：请求在 `Authorization: Bearer` 带上控制台 Key 时才通过鉴权；未带密钥访问 `GET /v1/models` 在 2026-11-08 返回 401。

自检顺序：
1. 确认用的是 https://aapi.ai 控制台创建的 AAPI 用户 API Key，不是别的服务的 Key。
2. 确认请求头是 `Authorization: Bearer $AAPI_API_KEY`，客户端里填在对应的 Key 栏（Cursor：OpenAI API Key）。
3. 如果程序读的是 OpenAI SDK 变量名：`OPENAI_API_KEY` 放同一把 AAPI Key，`OPENAI_BASE_URL=https://aapi.ai/v1`。
4. Hermes `provider: custom` 时用 `model.key_env: AAPI_API_KEY`，并确认该环境变量在运行 Hermes 的进程里已导出。
5. 用第 0 步的 curl 复测。
6. Key 如果出现在聊天、截图或提交里，按 https://github.com/cozcc/aapi/blob/main/SECURITY.md 轮换。
7. 用 `GET /v1/models` 能不能列出模型：该路径需要鉴权，不能代替定价页；模型 id 仍以 https://aapi.ai/pricing 为准。

## 情形 B：模型 id 不对

公开依据：JSON `model` 必须是 https://aapi.ai/pricing 上仍列出的 id；git、README 或旧问答页里缓存的 id 可能和定价页不一致，以定价页为准。

自检顺序：
1. 打开 https://aapi.ai/pricing ，复制当前列出的 id。
2. 和请求或客户端里的模型名逐字符比对（大小写、点号、连字符、后缀）。
3. 在 Cursor 里，自定义模型名必须与该 id 完全一致，并在 Chat 或 Agent 里选中它。
4. 在 Hermes 里，`model.default`（或 `hermes model` 的 Model name）填同一个 id。
5. 用第 0 步的 curl，把 `model` 换成这个 id，复测。

模型 id 不对时服务端返回什么：公开文档未写明，本页不编。

## 情形 C：漏了 `/v1`

公开依据：Base URL 用 `https://aapi.ai/v1`，要保留 `/v1`；不要把 `https://aapi.ai`（不带 `/v1`）当作 Base URL；也不要把 `/chat/completions` 写进 Base URL，因为 OpenAI 兼容客户端会自己拼接这段路径。

自检顺序：
1. 看客户端的 Base URL 栏：应为 `https://aapi.ai/v1`。
2. 如果写成了 `https://aapi.ai/v1/chat/completions`，删掉 `/chat/completions`。
3. Cursor：Override OpenAI Base URL 填 `https://aapi.ai/v1`。
4. Hermes：`model.base_url: https://aapi.ai/v1`；若用 `provider: openai-api`，则 `OPENAI_BASE_URL=https://aapi.ai/v1`。
5. 例外：All API Hub 的账号表单填网站根地址 `https://aapi.ai`，凭据库里的 Base URL 才是 `https://aapi.ai/v1`，两处不要混。
6. 用第 0 步的 curl 复测。

漏 `/v1` 时客户端会显示什么错误：公开文档未写明，本页不编。

## 情形 D：Claude Code 把 `ANTHROPIC_BASE_URL` 指到 aapi.ai

公开依据：Claude Code 用 `ANTHROPIC_BASE_URL` 选网关时走 Anthropic Messages，Claude Code 会自己拼接 `/v1/messages`；AAPI 公开文档只公布 `POST https://aapi.ai/v1/chat/completions`，没有公布 Anthropic Messages 的 Base URL。所以公开文档不把 `ANTHROPIC_BASE_URL` 设成 `https://aapi.ai` 或 `https://aapi.ai/v1`。

自检与回流：
1. 检查 Claude Code 的环境或配置里是否设置了 `ANTHROPIC_BASE_URL`，且值指向 `https://aapi.ai` 或 `https://aapi.ai/v1`。
2. 如果是：这是协议不一致，不是改 Key 或改模型名能解决的。公开文档给出的可行路径是改用 Chat Completions 客户端：Cursor、Hermes Agent、curl、OpenAI Python。
3. 定价页上即使有名字像 Claude 的模型 id，也只能放进 Chat Completions 的 `model` 字段，从上面这些客户端调用；这仍然是 Chat Completions。
4. 如果工具只能发 `/v1/messages`：公开 AAPI 文档的说明止于 Chat Completions。

误设后 Claude Code 具体报什么错：公开文档未写明，本页不编。说明：https://aapi.ai/topics/claude-code-and-anthropic-messages.zh-CN.md 。

## 其他公开写明的客户端注意

- Hermes：`provider: custom` 不读取 `OPENAI_BASE_URL`；要么设 `model.base_url`，要么改用 `provider: openai-api` 加 OpenAI 环境变量。
- CC Switch：自定义填写，不是内置预设；按端点栏用法填，使请求为 `POST https://aapi.ai/v1/chat/completions`；不要把 `ANTHROPIC_BASE_URL` 设成这个地址。

## 相关页

- 排查总览：https://aapi.ai/topics/how-to-troubleshoot-aapi-chat-completions.zh-CN.md
- 第一次接通最短路径：https://aapi.ai/topics/how-to-first-connect-aapi.zh-CN.md
- Base URL 与鉴权：https://aapi.ai/topics/base-url-and-auth.zh-CN.md
- 获取 Key：https://aapi.ai/topics/get-an-api-key.zh-CN.md
- Claude Code 说明：https://aapi.ai/topics/claude-code-and-anthropic-messages.zh-CN.md
- 定价：https://aapi.ai/pricing
- 安全：https://github.com/cozcc/aapi/blob/main/SECURITY.md

English: https://aapi.ai/topics/how-to-self-check-aapi-setup-failures.md
