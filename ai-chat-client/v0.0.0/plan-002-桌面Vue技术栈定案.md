# AI 聊天客户端 — 计划 002（桌面 Vue 技术栈定案）

**文档版本**：002  
**基于文档**：`plan-001-初始需求.md`  
**日期**：2026-03-28  
**状态**：草案  

**本版变更摘要**：目标平台定为 **Windows / macOS**；前端技术栈定为 **Electron + Vue 3 + Vite + TypeScript** 及配套生态，并据此收敛第二章与架构中与桌面相关的表述。  

**撰写结构**：遵循 `../../文档编写规范.md`（用户原问 → 解析与构思 → 具体方案）。

---

## 用户原问

> 目标平台windows或macos，技术栈要求：Electron、vue、vite、typescript以及相应生态等

---

## 解析与构思

- **定案范围**：平台从「选项」收敛为 **Windows + macOS**；技术栈从多框架候选收敛为 **Electron + Vue + Vite + TypeScript**。  
- **设计思路**：Electron 负责壳与系统集成；Vue 3 + Vite 负责渲染层开发与构建；TS 贯穿主进程 / preload / 渲染以统一契约。**不再** 将移动端 / 纯 Web 作为本期首发。  
- **生态**：在方案中列出路由、状态、组件库、打包等 **推荐** 项，保留团队可替换空间。  
- **与 001 的关系**：002 继承 001 的分层与 Provider 思路；本期删除对「未定平台」的平铺罗列，改为桌面落地表述。

---

## 具体方案

### 一、需求摘要

在计划 001 的总体目标（AI 聊天客户端、可选后端与多模型对接）不变的前提下，本期新增 **定案**：

- **目标平台**：Windows、macOS（桌面应用；不纳入本期范围的 Web 首发与移动端可后续单列计划）。
- **技术栈定案**：**Electron** 作为桌面壳与系统集成层；**Vue 3** 作为 UI 框架；**Vite** 作为开发与构建工具；**TypeScript** 全栈（主进程脚本、预加载、渲染进程）统一类型与契约。

其余（是否自建 BFF、具体模型供应商、工具调用与附件等）仍可在后续计划中补充定案。

---

### 二、技术栈（定案与推荐生态）

#### 2.1 核心（已定）

| 层级 | 定案 | 说明 |
|------|------|------|
| 桌面壳 | **Electron**（建议 Current / 与团队 LTS 策略一致） | 双进程模型；需规范主进程权限与预加载脚本 |
| UI | **Vue 3**（**Composition API** + `<script setup>`） | 与流式状态、长列表性能优化易结合 |
| 构建 | **Vite** | 渲染进程 HMR；Electron 侧常用 **electron-vite** 或 **vite-plugin-electron** 统一管理主进程/预加载/渲染构建 |
| 语言 | **TypeScript** | `strict` 建议开启；共享类型可放 `packages/shared` 或单仓 `src/shared` |

#### 2.2 Vue / 工程化（推荐，可按团队习惯微调）

| 用途 | 推荐选项 | 说明 |
|------|----------|------|
| 路由 | **Vue Router** | 多窗口或子路由（设置页、关于页） |
| 状态 | **Pinia** | 会话列表、当前对话、流式缓冲与 AbortController 引用 |
| HTTP / 流式 | **`fetch` + `ReadableStream`**（或 **axios** 仅非流式） | SSE/流式以 fetch 分段解析为主；注意 Node 与 Chromium 环境差异（Electron 渲染进程同 Chromium） |
| 组件库（任选其一） | **Naive UI**、**Element Plus**、**PrimeVue** | 与 Vue 3 + TS 配套成熟 |
| 样式 | **Tailwind CSS** 或 **UnoCSS** + 按需组件样式 | 与 Vite 集成简单 |
| Markdown / 代码块 | **markdown-it** + **highlight.js** / **shiki** | 助手消息渲染；注意 XSS，对用户与模型输出做安全策略 |
| 表单与校验 | **VeeValidate** + **Zod**（或纯 Zod） | 设置页 API Key、Base URL 等校验 |
| 测试 | **Vitest**（单测）+ **Playwright**（E2E，可选） | 与 Vite 同色；E2E 覆盖安装包级流程成本较高，可后期加 |

#### 2.3 Electron 相关（建议纳入技术选型）

| 用途 | 推荐 | 说明 |
|------|------|------|
| 项目脚手架 | **electron-vite**（官方模板含 Vue + TS） | 减少主/预加载/渲染三套入口的手动配置 |
| 打包发布 | **electron-builder** | Windows `.exe` / 安装程序、macOS `.dmg` / zip；签名与公证后续计划再定 |
| 自动更新 | **electron-updater**（若需） | 与私有更新服务器或 GitHub Releases 配合 |

#### 2.4 后端（仍为可选，与计划 001 一致）

- **直连 API**：密钥存 **主进程** 或系统密钥链，通过 **contextBridge** 暴露有限 IPC，避免把 Key 写进渲染层全局变量。
- **轻量 BFF**：Node（Hono/Fastify）等，用于鉴权、配额、多租户；与 Electron 可并行迭代。
- **AI 协议**：仍以 **HTTP + SSE** 或 **WebSocket**、OpenAI 兼容接口为主；本地 **Ollama** 等同理。

#### 2.5 本期不再作为首发平台

- **移动端**、**纯浏览器 Web** 不作为本期定案；若未来需要，另开计划延展（如 Capacitor、或独立 Web 仓库）。

---

### 三、架构建议

#### 3.1 逻辑分层（与计划 001 一致，落地到 Electron）

```
┌─────────────────────────────────────────┐
│  Renderer：Vue UI（会话、消息、输入、设置） │
├─────────────────────────────────────────┤
│  Pinia / Composables（流式状态、当前会话）   │
├─────────────────────────────────────────┤
│  Domain：发送、中止、重试、Provider 调度     │
├─────────────────────────────────────────┤
│  ChatProvider 适配层（OpenAI 兼容 / 本地…）  │
├─────────────────────────────────────────┤
│  网络：fetch(SSE) / WS；可选 BFF            │
├─────────────────────────────────────────┤
│  Main + Preload：密钥存储、shell、受限 IPC   │
└─────────────────────────────────────────┘
```

#### 3.2 Electron 安全与职责（定案原则）

1. **`contextIsolation: true`**、**禁用 `nodeIntegration`** 在默认渲染窗口；敏感能力经 **preload** 显式 `contextBridge.exposeInMainWorld` 暴露。
2. **API Key / 令牌**：优先 **主进程读写**（或 **safeStorage** / **keytar** 等），渲染进程仅通过 IPC 请求「代发请求」或「获取短期会话令牌」，避免明文出现在 DevTools。
3. **跨域**：若模型 API CORS 收紧，可由 **主进程 `net.fetch`** 或 **BFF** 代转发（下一版需求可细化）。
4. **本地持久化**：会话与消息可用 **SQLite**（`better-sqlite3` 在主进程）或 **electron-store** + 文件；大量消息时优先考虑 SQLite + 分页。

#### 3.3 关键设计点（继承计划 001）

- **Provider 抽象**、**消息/工具调用统一模型**、**可观测性与 abort** 仍适用。  
- **部署形态**：桌面侧主要为 **electron-builder 产物分发**；若有配套 Web 设置后台，再单独描述。

---

### 四、开发流程（建议，与计划 001 对齐并补充）

| 阶段 | 内容 |
|------|------|
| 0. 立项 | MVP：多会话、流式回复、Markdown、中止生成；Win/macOS 构建与签名策略（可后置） |
| 1. 契约 | TS 类型共享（主进程与渲染可通过共享包引用）；Provider 接口与错误码 |
| 2. 迭代 | 短周期；每迭代保证「渲染进程发消息 → 流式更新 → 中止」在 Win/macOS 均可跑通 |
| 3. 分支 | `main` 保护 + `feat/*` |
| 4. 质量 | Vitest 测流式解析与领域逻辑；关键路径可 Playwright |
| 5. 发布 | SemVer + `electron-builder` 渠道；macOS 公证/notarize、Windows 证书签名按合规逐步补齐 |

---

### 五、本文件夹约定

（同计划 001 **五、本文件夹约定**：默认递增新稿；极小变更可并修订见 **`Plans/文档编写规范.md` §2.2**。）

---

### 六、待补充信息（供下一版 plan-003 等）

以下仍为开放项，不影响本期 Electron + Vue + Vite + TS 定案：

1. 是否需要账号与云同步？  
2. 单一对接还是多供应商可切换？  
3. 工具调用（Function calling）、附件（图片/PDF）、RAG 是否纳入 MVP？  
4. 本地模型（Ollama）是否为一期范围？  
5. **API 密钥策略**：仅本机加密存储，还是必选 BFF？  
6. **自动更新** 与 **代码签名** 的目标等级（内测可延后）。

---

*本文档基于 `plan-001-初始需求.md` 更新；后续新需求将以本文件为基础新增 `plan-003-…md`。*
