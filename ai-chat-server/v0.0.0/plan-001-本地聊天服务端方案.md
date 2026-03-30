# AI 聊天 — 本地服务端方案（独立目录）

**文档版本**：001-rev3  
**基于文档**：无（新开子项目）；与 **`Plans/ai-chat-client/v0.0.0/最终实现计划.md`** 中桌面 MVP **范围分离**。  
**日期**：2026-03-28  
**状态**：过程稿（执行与定案 **以同目录 [`最终实现计划.md`](./最终实现计划.md) 为准**；若与 **`最终实现计划.md`** 冲突，**以执行稿为准**）  

**本版变更摘要**：**现阶段仅接入 DeepSeek**：BFF 使用服务端配置的 **`DEEPSEEK_API_KEY`**，请求 **DeepSeek OpenAI 兼容接口**（流式 chat completions）；**不** 在本阶段文档与实现范围中纳入其它云厂商；多供应商扩展留待 **`plan-002`** 或 **`最终实现计划.md` 原地修订**。  

**撰写结构**：遵循 **`Plans/文档编写规范.md`**（用户原问 → 解析与构思 → 具体方案）。  

---

## 1. 用户原问

> 设计一个 AI 聊天服务端（本地运行）方案  
> 服务端方案单独另起文件夹  

**2026-03-28（澄清）**

> 并非是使用本地大模型的意思，而是服务端运行在本地，会使用大模型提供商的 apiKey  

**2026-03-28（范围）**

> 暂时只接入 Deepseek apiKey  

---

## 2. 解析与构思

- **意图**：与 **`ai-chat-client`** 解耦——客户端当前里程碑为 **进程内 Mock**（`FakeChatProvider`），真实 HTTP 接入 **不** 在客户端仓库必做范围内；**本地 BFF** 负责 **持有 DeepSeek 密钥、转发流式请求、统一错误与中止**，桌面端只连 **`http://127.0.0.1:<port>`**，**不知道** `DEEPSEEK_API_KEY`。  
- **「本地」**：仅表示 **BFF 监听本机回环地址**（默认）；**推理在 DeepSeek 云端**。  
- **与客户端衔接**：桌面端 **`ChatProvider.streamReply(…, signal, append)`** 契约不变（见客户端最终实现计划 §5）；**`HttpChatProvider`** 对本地 BFF **`fetch` 流式**（如 SSE），并把 **`AbortSignal`** 传给 `fetch`，**不改** Pinia `send/abort` 语义。  
- **DeepSeek 协议**：官方提供 **与 OpenAI 兼容** 的 REST（`POST /v1/chat/completions`，支持 `stream: true`），BFF 内可用 **单一路径** 调 DeepSeek，无需在本阶段抽象多厂；代码上仍可保留 **`InferenceBackend`** 接口，便于日后增加第二供应商时 **新增实现类**，而非推翻路由。  

---

## 3. 具体方案

### 一、目标与范围

| 项 | 定案 |
|----|------|
| **部署** | **BFF 本地进程**；监听默认 **`127.0.0.1`**，端口环境变量（如 `CHAT_BFF_PORT`）。 |
| **模型（现阶段）** | **仅 DeepSeek 云端 API**；BFF 使用服务端 **`DEEPSEEK_API_KEY`** 调用官方协议；默认 **`base URL`** 为 DeepSeek 兼容端点（见 §五，以官方文档为准）。 |
| **能力** | **流式输出**、**可中止**（客户端 abort 或断开时 BFF 取消对 DeepSeek 的 HTTP 读取并结束对客户端的 SSE）；错误统一 JSON 或 SSE error 事件。 |
| **显式不做（本阶段）** | OpenAI / Anthropic / 其它供应商、Azure OpenAI；Ollama 本地推理；密钥托管 SaaS、企业 SSO、计费、多租户产品化。需要时 **单独立项或 `plan-002`**。 |

### 二、总体架构

```
Electron Renderer（Vue，另库）
  → HttpChatProvider（HTTP + SSE，无 DeepSeek Key）
        ↓ 本机
本地 BFF（建议 TypeScript + Hono 或 Fastify）
  → 读取 DEEPSEEK_API_KEY、DEEPSEEK_BASE_URL（可选覆盖默认）
  → POST https://…/v1/chat/completions（stream，HTTPS 出网）
        ↓
DeepSeek（云端）
```

- **BFF 必备**：**DeepSeek 密钥不出渲染进程**；流式转发、中止、错误映射。  
- **客户端**：请求体 **仅** `messages` / `model`（如 `deepseek-chat`、`deepseek-reasoner`）等；**禁止** 在 UI 或客户端配置中存放 **DeepSeek Secret**（若「用户自备 Key」，也应写入 **服务端可读的本机配置**，由 BFF 读取）。  

### 三、API 建议（客户端 → BFF）

| 方法 | 路径 | 说明 |
|------|------|------|
| `GET` | `/health` | `{ "ok": true }`；可选对 DeepSeek 做**不带正文·极低频**连通探测时 **勿** 在响应中泄漏 Key。 |
| `POST` | `/v1/chat/stream` | `Content-Type: application/json`；body 与 **OpenAI 风格** `messages` / `model` 对齐（与 DeepSeek 请求体一致），BFF **几乎直转发** 至 DeepSeek（可附加服务端默认 `temperature` 等策略）。 |
| 响应 | — | **`text/event-stream`（SSE）**；将 DeepSeek SSE 解析后的增量 **再封装** 为 BFF 对外统一格式（或透明管道，实现阶段二选一，但须固定契约便客户端解析）。 |

**中止**：客户端 **`fetch(..., { signal })`**；BFF **abort** 对 DeepSeek 的上游请求。  

**可选**：`POST /v1/chat` 非流式，供调试。  

### 四、BFF 技术选型

| 方案 | 说明 |
|------|------|
| **推荐默认** | **Node + TypeScript + Hono**（或 Fastify）；`fetch` 流式 POST DeepSeek。 |
| **备选** | **Python + FastAPI**：`httpx` 流式转发。 |

依赖策略对齐 **`Plans/ai-chat-client/v0.0.0/plan-006-直接产出与最新依赖.md`**：**stable、可跑优先**；`pnpm` + 锁文件。  

### 五、DeepSeek 对接（现阶段唯一供应商）

- **官方兼容说明**：使用 **OpenAI SDK 或裸 `fetch`** 指向 DeepSeek 文档给出的 **`base URL`**（常见为 **`https://api.deepseek.com`**，路径 **`/v1/chat/completions`**）；**具体路径与鉴权头以 [DeepSeek API 文档](https://api-docs.deepseek.com) 当前版本为准**（实现前核对一次，避免默认写死过期路径）。  
- **配置（服务端仅）**：  
  - **`DEEPSEEK_API_KEY`**（必填）：平台发放的 API Key。  
  - **`DEEPSEEK_BASE_URL`**（可选）：覆盖默认 base，便于代理或未来官方域名变更。  
  - **`DEEPSEEK_DEFAULT_MODEL`**（可选）：如 `deepseek-chat`；客户端也可在 body 里传 `model`。  
  - **`.env` / `.env.local` 不入库**；提供 **`env.example`** 列变量名与占位符。  
- **代码结构**：`InferenceBackend.streamChat(…)`；**首版唯一实现 `DeepSeekBackend`**（内部用 OpenAI 兼容的流式解析，例如解析 SSE 行中的 `choices[0].delta.content`）。  
- **扩展**：日后增加其它厂商时 **新增类 + 配置开关**，**不** 在本阶段实现多路由。  

### 六、安全与配置

- **绑定**：默认 **`127.0.0.1`**。  
- **密钥**：仅服务端；日志 **脱敏**；禁止向客户端响应体内回传 Key。  
- **BFF 访问控制**：可选 **`BFF_STATIC_TOKEN`**，与 **`DEEPSEEK_API_KEY`** 分离（前者保护本机 BFF，后者调用 DeepSeek）。  
- **CORS**：按 Electron 来源配置。  
- **出网**：需访问 DeepSeek 官方或所配置的 **`DEEPSEEK_BASE_URL`**；企业代理可用 `HTTPS_PROXY`（实现阶段注明）。  

### 七、运维与文档

- 环境变量：`CHAT_BFF_PORT`、`DEEPSEEK_API_KEY`、可选 `DEEPSEEK_BASE_URL`、`DEEPSEEK_DEFAULT_MODEL`、`BFF_STATIC_TOKEN`。  
- 客户端：`VITE_CHAT_API_BASE=http://127.0.0.1:<port>`；若启用 BFF 令牌则用 **`VITE_BFF_TOKEN`**（**不是** DeepSeek Key）。  
- 用户说明：在 **`ai-chat-server`** 配置 **DeepSeek Key** → 启动 BFF → 启动桌面客户端。  

### 八、与客户端 `ChatProvider` 的对齐（实现时检查清单）

1. `HttpChatProvider` **`fetch(..., { signal })`**。  
2. 解析 BFF 的 SSE，增量 **`append(delta)`**。  
3. 流结束 **`resolve`**；错误 **`reject`**。  
4. **`createProvider()`** Mock / HTTP；**无 DeepSeek Secret**。  

### 九、建议实施顺序（本目录后续工作）

1. **`package.json` + Hono + `/health` + 假流式 SSE**。  
2. **接 DeepSeek 真实流式**（`DEEPSEEK_API_KEY`），验证中止与错误码映射。  
3. **`ai-chat-client`**：**`HttpChatProvider`** 与 env 切换。  
4. **本阶段收尾**：默认模型、简单日志（脱敏）；**多供应商** 不占本阶段范围。  

### 十、本文件夹约定

- **执行稿**：**[`最终实现计划.md`](./最终实现计划.md)**（独立里程碑、验收清单、白话技术栈）。  
- **过程稿**：重大背景变更可 **新建 `plan-002-…md`**；**影响落地的结论须同步写回 `最终实现计划.md`**（见 **`Plans/文档编写规范.md` §2.4**）。  
- 代码置于 **`ai-chat-server/src/`（或 `app/`）**。  

---

## 修订记录

| 日期 | 说明 |
|------|------|
| 2026-03-28 | 初版：独立文件夹 `ai-chat-server`、plan-001 |
| 2026-03-28 | rev2：本地 = BFF；云 API + 服务端 Key |
| 2026-03-28 | rev3：**现阶段仅 DeepSeek**；`DEEPSEEK_*` 配置与 `DeepSeekBackend` |
| 2026-03-28 | 明确双轨：**`最终实现计划.md`** 为执行依据；本文为过程推导 |

---

*客户端 MVP 仍以 **`Plans/ai-chat-client/v0.0.0/最终实现计划.md`** 为准；本地 BFF 以 **`Plans/ai-chat-server/v0.0.0/最终实现计划.md`** 为准。*
