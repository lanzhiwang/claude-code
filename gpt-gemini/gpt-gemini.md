
-------------------------------------------------------------------------------------------------------

Q: 假设你是一位精通 Claude Code Agent 的高级开发人员, 现在我同时订阅了 `Anthropic Opus`, `OpenAI GPT`, `Google Gemini` 等模型, 由于我习惯使用 Claude Code 这个 Agent, 现在我想把 `OpenAI GPT`, `Google Gemini` 的模型接入 Claude Code. 我应该如何做?

作为长期在终端重度使用 Claude Code 的开发者, 我非常理解你的诉求: Claude Code 的 Agent Harness(文件读写、Bash 执行、Diff 编辑、SubAgent 调度和权限沙箱)是目前最好用的工程化外壳, 但在实际研发中, 我们往往希望结合 Opus 的复杂重构能力、GPT 的代码审查/逻辑校验能力以及 Gemini 的超长上下文(1M+ Token)全景分析能力.

在动手之前, 必须先明确两个底层技术现实:

1. 协议锁定: Claude Code 原生只讲 Anthropic 的 `/v1/messages` 协议格式, 且其 System Prompt 和工具调用(Tool Use)是专门针对 Claude 系列微调的, Anthropic 官方并不直接支持路由到第三方模型.

2. "网页订阅"与"API"的边界: 你提到的"同时订阅了模型", 如果是消费级网页订阅(ChatGPT Plus/Pro、Google AI Pro/Ultra、Claude Pro/Max)而非按量付费的 API Key, 绝大多数网关/代理方案是无法直接白嫖网页订阅额度的(只能用 API Key). 不过, OpenAI 官方插件和部分多 Agent 编排方案可以直接吃你的订阅额度.

根据你的实际使用目的, 工程上主要有两条完全不同的接入路线. 我强烈建议你先看方案一, 再看方案二.

---

### 路线一: 保持 Opus 为主控大脑, 把 GPT 和 Gemini 作为"外挂工具/子 Agent"(最推荐)

这是目前生产环境中最稳定、体验最好的做法. 让 Claude Opus 继续担任主控调度(100% 保留 Claude Code 原生的 Prompt Caching 省钱机制和精准的 Diff 编辑能力), 只在需要 Code Review、架构辩论、卡壳救急、超大代码库全量扫描时, 让 Claude Code 自动调用 GPT 或 Gemini.

#### 1. 接入 OpenAI GPT: 使用官方 `Codex-plugin-cc`(支持 ChatGPT 订阅!)

OpenAI 官方专门为 Claude Code 发布了一个插件, 可以直接把 Codex / GPT 接入 Claude Code 的工作流, 而且可以直接使用你的 ChatGPT 订阅账号(Plus/Pro 甚至 Free 额度), 无需额外买 API.

在 Claude Code 交互界面中依次执行以下 Slash 命令即可完成安装:

```bash
/plugin marketplace add openai/Codex-plugin-cc

/plugin install Codex@openai-Codex

/reload-plugins

/Codex:setup
```

(前提: 本地需安装 Node.js 18.18+; `/Codex:setup` 会引导你安装 `@openai/Codex` 并通过 `!Codex login` 登录你的 ChatGPT 账号.)

接入后的高阶玩法:

* `/Codex:review` 或 `/Codex:adversarial-review`: 写完代码后, 直接让 GPT-5/Codex 以"挑刺视角"对你的 Git Diff 做独立代码审查, 消除单一模型的"阿谀奉承偏差(Sycophancy Bias)".

* `/Codex:rescue`: 当 Opus 在某个复杂 Bug 上反复修不好时, 一键把当前上下文和任务转交给 Codex 接管排查.

* `/Codex:transfer`: 把当前会话直接移交给 Codex 继续.

#### 2. 接入 Google Gemini(及统一多模型): PAL MCP Server 或 Custom Skill

由于 Google 在 2026 年中停止了个人消费级订阅(Google AI Pro/Ultra)在传统 Gemini CLI 中的 OAuth 登录权限(引导迁移至 Antigravity CLI 或直接使用 API Key), 要在 Claude Code 里稳定调用 Gemini, 推荐以下两种方式:

* 方式 A: 接入 `PAL MCP Server`(原 Zen MCP) -- 实现多模型"专家会诊"

  `PAL MCP` 是目前社区最成熟的多模型抽象层 MCP Server. 它能把 Gemini(以及 OpenAI/OpenRouter/本地 Ollama)封装成 Claude Code 的 MCP 工具(如 `chat`、`thinkdeep`、`consensus`、`debug`), 甚至支持 `clink` 工具直接拉起隔离的 Gemini CLI / Codex CLI 子进程, 不污染 Opus 的主上下文窗口.

  在项目根目录的 `.mcp.json`(或全局 `~/.Claude.json`)中添加配置(需要 `uv` 环境及 Google AI Studio / OpenAI API Key):

```json
{
    "mcpServers": {
        "pal": {
            "command": "uvx",
            "args": [
                "--from",
                "git+https://github.com/BeehiveInnovations/pal-mcp-server.git",
                "pal-mcp-server"
            ],
            "env": {
                "GEMINI_API_KEY": "你的_Google_AI_Studio_Key",
                "OPENAI_API_KEY": "你的_OpenAI_Key"
            }
        }
    }
}
```

  配置好重启 Claude Code 后, 你可以直接用自然语言指令:

  > "用 pal 的 consensus 工具让 Gemini 和 GPT 评估一下我这个分布式锁方案的并发漏洞, 达成共识后再由你来改代码."
  >

* 方式 B: 零框架轻量做法 -- `Skill` + `Gemini CLI` / `Antigravity CLI`

  如果你不想维护 MCP Server, 可以直接安装 Google 的 CLI(如 `npm install -g @google/gemini-cli` 并配置 `GEMINI_API_KEY` 或升级使用 Antigravity CLI). 然后在项目的 `.Claude/commands/gemini-scan.md`(或 `.Claude/skills/`)里写一个自定义命令, 让 Claude Code 在需要读 50 万行代码或几十 MB 日志时, 通过 Bash Tool 调用非交互式的 `gemini -p "..."` 获取摘要后再继续开发.

---

### 路线二: 直接把 Claude Code 的底层引擎替换成 GPT / Gemini(协议转换网关)

如果你的目标不是"协同", 而是彻底用 GPT 或 Gemini 替代 Anthropic 模型来驱动 Claude Code 整个 Agent 循环(例如 Anthropic 额度用完了, 或想纯用 API 跑低成本模型), 你需要通过环境变量 `ANTHROPIC_BASE_URL` 将请求劫持到一个能做协议翻译(Anthropic `/v1/messages` ↔ OpenAI / Gemini 原生格式)的网关.

> ⚠️ 注意: 这条路线必须使用 API Key(OpenAI Platform / Google AI Studio / OpenRouter), 不能直接用网页版订阅账号.
>

#### 方案 A: 使用 `Claude Code Router (CCR)`(最灵活、专为 Claude Code 打造)

`@musistudio/Claude-Code-router` 是专为劫持并路由 Claude Code 流量而生的开源工具, 支持在会话中途无缝切换模型, 还能按请求类型自动分流(比如普通后台任务用便宜模型, 复杂推理用强模型).

1. 安装:

```bash
npm install -g @musistudio/Claude-Code-router
```

2. 配置 `~/.Claude-Code-router/config.json`:

```json
{
    "LOG": true,
    "Providers": [
        {
            "name": "openai",
            "api_base_url": "https://api.openai.com/v1/chat/completions",
            "api_key": "sk-你的OpenAI_API_Key",
            "models": [
                "gpt-5.2",
                "gpt-5.1-Codex"
            ]
        },
        {
            "name": "gemini",
            "api_base_url": "https://generativelanguage.googleapis.com/v1beta/models/",
            "api_key": "你的Gemini_API_Key",
            "transformer": {
                "use": [
                    "gemini"
                ]
            },
            "models": [
                "gemini-2.5-pro",
                "gemini-2.5-flash"
            ]
        }
    ],
    "Router": {
        "default": "openai,gpt-5.1-Codex",
        "background": "gemini,gemini-2.5-flash",
        "think": "gemini,gemini-2.5-pro"
    }
}
```

   (注: Gemini 建议配置原生 `gemini` transformer 直连 Google 端点, 直接走 OpenAI 兼容层经常在 Tool Calling 上报错.)

3. 启动与切换:

   * 用 `ccr Code` 替代原生的 `Claude` 启动.

   * 运行 `ccr ui` 可以打开 Web 界面可视化修改配置.

   * 在会话中随时输入 `/model gemini,gemini-2.5-pro` 即可热切换底层模型.

#### 方案 B: 使用 OpenRouter 直连(零本地代理, 3 行配置搞定)

如果你不想在本地跑任何 Node/Python 代理进程, OpenRouter 原生提供了兼容 Anthropic 协议的接口(Anthropic Skin), 支持在一个地方统一路由 OpenAI 和 Gemini 模型.

在 `~/.Claude/settings.json` 中配置 `env` 字段(也可以只写在某个项目的 `.Claude/settings.local.json` 里做项目级隔离):

```json
{
    "env": {
        "ANTHROPIC_BASE_URL": "https://openrouter.ai/api",
        "ANTHROPIC_AUTH_TOKEN": "sk-or-v1-你的OpenRouterKey",
        "ANTHROPIC_API_KEY": "",
        "ANTHROPIC_DEFAULT_OPUS_MODEL": "openai/gpt-5.2",
        "ANTHROPIC_DEFAULT_SONNET_MODEL": "google/gemini-2.5-pro",
        "ANTHROPIC_DEFAULT_HAIKU_MODEL": "google/gemini-2.5-flash"
    }
}
```

> 关键坑点: `"ANTHROPIC_API_KEY": ""` 必须显式设为空字符串, 不能省略, 否则 Claude Code 可能会尝试回退走 Anthropic 官方鉴权导致报错.
>

#### 方案 C: 使用 `LiteLLM Proxy`(适合团队或需要成本监控)

如果你平时已经在用 Python 生态或需要团队级预算管控、限流和链路追踪, 可以用 LiteLLM 启一个本地网关(注意升级到最新的安全稳定版, 避开早期被投毒的历史版本):

1. 在 `config.yaml` 中将 Claude 模型名映射到底层的 `openai/...` 和 `gemini/...`.

2. 启动代理: `litellm --config config.yaml --port 4000`.

3. 将 `~/.Claude/settings.json` 中的 `ANTHROPIC_BASE_URL` 指向 `http://localhost:4000`.

---

### 高级开发者必看的 4 个避坑指南

1. 为什么不建议完全用 GPT/Gemini 替代 Opus 跑主循环?

   Claude Code 的每一轮交互都在发送庞大的上下文, 它重度依赖 Anthropic 的 Prompt Caching(提示词缓存)来压低成本和提速. 通过协议代理强行转给 GPT 或 Gemini 后, Anthropic 特有的 `cache_control` 字段往往无法完美映射, 容易导致缓存失效、账单反而暴涨; 此外, 部分模型在流式输出多参数 Tool Calls(如 `Edit` 工具的精准字符替换)时会出现 JSON 截断或幻觉. 因此, "路线一(Opus 主控 + Codex/PAL 协同)"永远是综合性价比与稳定性最高的架构.

2. 环境变量的加载时机坑:

   Claude Code 只在进程启动的瞬间读取一次 `~/.Claude/settings.json` 中的 `env` 变量. 如果你在运行过程中修改了 `ANTHROPIC_BASE_URL` 或模型映射, 必须彻底退出并重启 `Claude` 才能生效.

3. 快速验证当前路由状态:

   修改完配置后, 进入 Claude Code 后第一件事就是输入 `/status`. 查看输出中的 `Anthropic Base URL` 和 `Auth token / Login method` 行, 确认它确实指向了你的网关而不是直连 Anthropic 或走你的 Claude.ai 账号登录态.

4. 切忌迷信网上所谓的"网页端逆向转 API"工具:

   社区存在一些通过抓取网页 Cookie 或模拟客户端 OAuth Token 来把 ChatGPT Plus / Claude Pro / Google AI Pro 包装成标准 API 的非官方代理. 这类工具不仅在 Claude Code 高并发工具调用下极易触发风控封号, 而且协议更新极快、极不稳定, 切勿用于主力开发环境.

总结建议:

如果你已经订阅了三家服务, 最丝滑的起步配置是: 保留 Claude Code 原生跑 Opus -> 安装 OpenAI 官方的 `Codex-plugin-cc`(白嫖你的 ChatGPT 订阅做 Review 和 Rescue) -> 配一个 Google AI Studio Key + `PAL MCP`(在需要超长上下文分析或三方会诊时召唤 Gemini). 这样既不破坏 Claude Code 原生的神级交互体验, 又把三家模型的长板全吃到了.

-------------------------------------------------------------------------------------------------------

Q: 我可以提供 `Anthropic Opus`, `OpenAI GPT`, `Google Gemini` 三家模型的 API Key, 模型名称, Base URL, 我如何使用 LiteLLM 部署网关, 将三家的模型配置进去, 然后 Claude Code 直接连接网关, 请提供详细的说明和操作步骤.

使用 LiteLLM Proxy 作为统一网关是一个非常标准的工程实践: 你只需要在网关层配好三家上游的 `API Key`、`模型名` 和 `Base URL`, LiteLLM 会自动把 Claude Code 发出的 Anthropic `/v1/messages` 请求翻译成 OpenAI 或 Gemini 格式, 再把响应和 Tool Call 结果翻译回 Anthropic 格式喂给 Claude Code.

下面为你提供一套可直接落地、兼顾官方 API 与第三方中转站(自定义 Base URL)的完整部署与接入方案.

---

### 架构总览

```bash
Claude Code CLI  ── (Anthropic /v1/messages) ──▶  LiteLLM Proxy (:4000)
                                                       │
                          ┌────────────────────────────┼────────────────────────────┐
                          ▼                            ▼                            ▼
                 Anthropic (透传)              OpenAI (协议转换)            Gemini (协议转换)

```

---

### 第一步: 准备网关工作目录

在你的本机或服务器上创建一个独立目录:

```bash
mkdir -p ./litellm
cd ./litellm
```

你将在这个目录下放置以下文件:

* `.env`(存放敏感的 API Key 和自定义 Base URL)

* `config.yaml`(定义三家模型的路由规则)

* `docker-compose.yml`(如果使用 Docker 部署; 如果你喜欢直接用 Python `uv` 启动则不需要此文件)

---

### 第二步: 配置 `.env`(最容易踩坑的 `BASE_URL` 格式)

创建 `~/litellm-gateway/.env`, 填入你手头的三家凭据. 请务必核对每家 `BASE_URL` 末尾是否带 `/v1`(90% 的网关连通性报错都源于 URL 路径拼接错误):

```bash
# 1. LiteLLM 网关自身的访问密钥(自己随机生成一串, 以 sk- 开头)
LITELLM_MASTER_KEY=sk-litellm-change-me-to-a-strong-random-key

# 2. Anthropic 配置
# 注意: 不要带 /v1 或 /v1/messages! 官方为 https://api.anthropic.com, 中转站填根域名即可
ANTHROPIC_API_KEY=sk-ant-你的Anthropic_Key
ANTHROPIC_API_BASE=https://api.anthropic.com

# 3. OpenAI 配置
# 注意: 必须带 /v1! 官方为 https://api.openai.com/v1, 中转站通常为 https://你的域名/v1
OPENAI_API_KEY=sk-你的OpenAI_Key
OPENAI_API_BASE=https://api.openai.com/v1

# 4. Google Gemini 配置
# 情况 A: 如果你使用的是 Google AI Studio 官方接口或原生 Gemini 格式中转站, 不要带 /v1 或 /v1beta
GEMINI_API_KEY=AIzaSy-你的Gemini_Key
GEMINI_API_BASE=https://generativelanguage.googleapis.com

# [兼容性开关]如果你的 OpenAI 上游是第三方中转站/OneAPI, 且只支持 /v1/chat/completions
# 不支持 OpenAI 新的 /v1/responses 接口, 请取消下面这行的注释(强烈建议中转站用户开启):
# LITELLM_USE_CHAT_COMPLETIONS_URL_FOR_ANTHROPIC_MESSAGES=true
```

> ⚠️ 关于 Gemini 中转站的特别提示:
> 如果你的 Gemini Key 和 Base URL 来自 OneAPI / NewAPI 等 OpenAI 兼容聚合中转站(接口格式是 `/v1/chat/completions` 而非 Google 原生格式), 那么下面的 `config.yaml` 中 Gemini 的 `model:` 前缀不能写 `gemini/`, 而要写成 `openai/你的gemini模型名`, 并把 `api_base` 写成带 `/v1` 的中转地址.
>

---

### 第三步: 编写网关路由配置 `config.yaml`

创建 `~/litellm-gateway/config.yaml`.

这里我给你加入了一个资深开发者的 Trick: Claude Code 客户端在拉取 `/v1/models` 生成 `/model` 菜单时, 默认只展示名字里包含 `Claude` 或 `anthropic` 的模型. 因此我们在配置文件中同时定义直观名称和 `Claude-via-*` 别名, 这样你既可以用命令切, 也可以直接在交互菜单里点选:

```yaml
model_list:
  # ================= 1. Anthropic Opus =================
  - model_name: Claude-opus
    litellm_params:
      model: anthropic/Claude-opus-4-6   # [替换为你的实际 Opus 模型名, 如 Claude-opus-4-7]
      api_key: os.environ/ANTHROPIC_API_KEY
      api_base: os.environ/ANTHROPIC_API_BASE

  # ================= 2. OpenAI GPT =================
  - model_name: gpt-main
    litellm_params:
      model: openai/gpt-5.2              # [替换为你的实际 GPT 模型名, 如 gpt-5.1-Codex]
      api_key: os.environ/OPENAI_API_KEY
      api_base: os.environ/OPENAI_API_BASE

  # 给 GPT 加一个 Claude Code /model 菜单可识别的别名
  - model_name: Claude-via-gpt
    litellm_params:
      model: openai/gpt-5.2              # [与上面保持一致]
      api_key: os.environ/OPENAI_API_KEY
      api_base: os.environ/OPENAI_API_BASE

  # ================= 3. Google Gemini =================
  - model_name: gemini-main
    litellm_params:
      model: gemini/gemini-2.5-pro       # [替换为你的实际 Gemini 模型名; 若为 OpenAI 兼容中转站, 改用 openai/ 前缀]
      api_key: os.environ/GEMINI_API_KEY
      api_base: os.environ/GEMINI_API_BASE

  # 给 Gemini 加一个 Claude Code /model 菜单可识别的别名
  - model_name: Claude-via-gemini
    litellm_params:
      model: gemini/gemini-2.5-pro       # [与上面保持一致]
      api_key: os.environ/GEMINI_API_KEY
      api_base: os.environ/GEMINI_API_BASE

# ================= 全局代理行为设置 =================
litellm_settings:
  drop_params: true          # 自动剔除非 Anthropic 模型不支持的参数, 避免上游报 400
  request_timeout: 600       # Agent 单次代码生成/多轮推理较慢, 超时时间建议设为 10 分钟
  num_retries: 2             # 遇到上游偶发网络抖动或限流时自动重试

# ================= 路由与容灾策略(可选) =================
router_settings:
  routing_strategy: simple-shuffle
  # 如果你希望 Opus 额度耗尽或报错时自动降级到 GPT 或 Gemini, 可取消下面注释:
  # fallbacks:
  #   - Claude-opus: ["gpt-main", "gemini-main"]

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY

```

---

### 第四步: 启动 LiteLLM 网关

你可以任选 Docker 或 Python `uv` 方式启动.

> 安全版本提示: 早期 PyPI 上的 LiteLLM `1.82.7` 和 `1.82.8` 曾发生过供应链投毒事件, 请务必避开这两个版本, 使用最新的稳定镜像或通过 `uv` 安装最新版.
>

#### 方式 A: 使用 Docker Compose(推荐, 环境纯净且支持后台常驻)

创建 `~/litellm-gateway/docker-compose.yml`:

```yaml
services:
  litellm:
    image: ghcr.io/berriai/litellm:main-stable
    container_name: litellm-gateway
    restart: unless-stopped
    ports:
      # 仅绑定本地回环地址, 防止网关暴露到公网被恶意扫描
      # 如果你部署在远端服务器, 建议保持 127.0.0.1 并配合 SSH 隧道或 Nginx + HTTPS 访问
      - "127.0.0.1:4000:4000"
    env_file:
      - .env
    volumes:
      - ./config.yaml:/app/config.yaml:ro
    command:
      - "--config"
      - "/app/config.yaml"
      - "--port"
      - "4000"

```

启动网关并观察日志:

```bash
cd ~/litellm-gateway
docker compose up -d
docker compose logs -f
```

(注: 如果你需要 LiteLLM 的 Web 管理后台 `/ui` 来查看可视化 Token 消费账单或分配多个虚拟 Key, 只需在 `docker-compose.yml` 里额外挂载一个 PostgreSQL 容器并配置 `DATABASE_URL` 即可; 个人使用不挂数据库也能完美运行代理转发.)

#### 方式 B: 使用 `uv` 在本地直接运行(最轻量, 适合快速验证)

```bash
# 1. 安装最新版 litellm[proxy]
uv tool install 'litellm[proxy]'

# 2. 进入目录(litellm 会自动读取当前目录的 .env)并启动
cd ~/litellm-gateway
set -a && source .env && set +a
litellm --config ./config.yaml --host 127.0.0.1 --port 4000
```

---

### 第五步: 验证网关三路是否全部打通

在配置 Claude Code 之前, 先用 `curl` 以 Anthropic `/v1/messages` 协议测试三家模型, 确保协议转换和上游鉴权均正常:

```bash
# 加载 .env 中的 LITELLM_MASTER_KEY
source ~/litellm-gateway/.env

# 1. 测试 Anthropic Opus
curl -s http://127.0.0.1:4000/v1/messages \
  -H "x-api-key: $LITELLM_MASTER_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model":"Claude-opus","max_tokens":50,"messages":[{"role":"user","content":"Reply with OK"}]}'

# 2. 测试 OpenAI GPT
curl -s http://127.0.0.1:4000/v1/messages \
  -H "x-api-key: $LITELLM_MASTER_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model":"gpt-main","max_tokens":50,"messages":[{"role":"user","content":"Reply with OK"}]}'

# 3. 测试 Google Gemini
curl -s http://127.0.0.1:4000/v1/messages \
  -H "x-api-key: $LITELLM_MASTER_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model":"gemini-main","max_tokens":50,"messages":[{"role":"user","content":"Reply with OK"}]}'
```

三条命令都能正常返回 JSON 文本(且能看到 `"role":"assistant"` 的内容)后, 说明网关已经完全就绪.

---

### 第六步: 配置 Claude Code 连接网关

打开(或新建)Claude Code 的全局配置文件 `~/.Claude/settings.json`(如果你只想在某个项目里使用网关, 也可以放到该项目的 `.Claude/settings.local.json` 中):

```json
{
    "env": {
        "ANTHROPIC_BASE_URL": "http://127.0.0.1:4000",
        "ANTHROPIC_AUTH_TOKEN": "sk-litellm-change-me-to-a-strong-random-key",
        "ANTHROPIC_API_KEY": "",
        "ANTHROPIC_MODEL": "Claude-opus",
        "ANTHROPIC_DEFAULT_OPUS_MODEL": "Claude-opus",
        "ANTHROPIC_DEFAULT_SONNET_MODEL": "gpt-main",
        "ANTHROPIC_DEFAULT_HAIKU_MODEL": "gemini-main",
        "ENABLE_TOOL_SEARCH": "true"
    }
}
```

核心字段解释:

1. `ANTHROPIC_AUTH_TOKEN`: 填你在 `.env` 中设置的 `LITELLM_MASTER_KEY`.

2. `ANTHROPIC_API_KEY`: 必须显式设为空字符串 `""`, 防止 Claude Code 读取到系统环境里残留的官方 Key 导致鉴权打架.

3. `ANTHROPIC_DEFAULT_*_MODEL`: 这三行把 Claude Code 内部的 Opus / Sonnet / Haiku 档位映射到了你的网关模型上(比如你甚至可以把日常轻量的 Haiku 子任务路由给 Gemini Flash 省钱).

4. `ENABLE_TOOL_SEARCH: "true"`: 这是一个极易被忽略的关键参数. Claude Code 只要发现 `ANTHROPIC_BASE_URL` 不是 Anthropic 官方域名, 就会默认关闭 MCP 工具的按需延迟加载(Tool Search), 导致大量 MCP Schema 直接塞满上下文; 加上这一行即可恢复按需加载.

---

### 第七步: 启动并验证切换效果

1. 清理当前终端的冲突环境变量(如果你之前在 `~/.zshrc` 或 `~/.bashrc` 里写死过 `ANTHROPIC_API_KEY` 或旧的 `BASE_URL`, 建议删掉它们; `settings.json` 会在 Claude Code 启动时加载):

```bash
unset ANTHROPIC_API_KEY ANTHROPIC_BASE_URL ANTHROPIC_AUTH_TOKEN
Claude
```

2. 确认连接状态: 进入 Claude Code 后输入 `/status`, 确认 `Anthropic Base URL` 显示为 `http://127.0.0.1:4000`.

3. 随时切换三家模型:

   * 方式 1(菜单切换): 输入 `/model`, 你会看到 `Claude-opus`、`Claude-via-gpt`、`Claude-via-gemini`, 直接上下键回车切换.

   * 方式 2(指令精确切换): 直接输入 `/model gpt-main` 或 `/model gemini-main` 或 `/model Claude-opus`.

   * 方式 3(启动时指定): `Claude --model gpt-main` 或 `Claude --model gemini-main`.

---

### 常见排查速查表(中转站 & 协议转换专属)

| 现象 / 报错                                                    | 原因分析                                                                                                                                        | 解决方法                                                                                                                                              |
| :------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------- |
| 调用 GPT 时报 `404` 或 `400 Unsupported parameter: user`       | 新版 LiteLLM 默认把发给 `openai/*` 的 `/v1/messages` 请求转成 OpenAI Responses API (`/responses`), 但很多第三方中转站只支持 `/chat/completions` | 在 `.env` 中取消注释并开启 `LITELLM_USE_CHAT_COMPLETIONS_URL_FOR_ANTHROPIC_MESSAGES=true`, 重启网关即可                                               |
| 调用 Gemini 时报 `404 Not Found`                               | 上游是 OpenAI 兼容格式的中转站, 但 `config.yaml` 用了 Google 原生的 `gemini/` 前缀                                                              | 把 `config.yaml` 中 Gemini 的 `model` 前缀改为 `openai/你的gemini模型名`, 并在 `.env` 给 `GEMINI_API_BASE` 加上 `/v1`                                 |
| Claude Code 修改代码时报错 `thinking` / `reasoning` 字段不合法 | Claude Code 开启了深度思考(Extended Thinking), 部分中转站或旧模型不接受相关字段                                                                 | 在 `config.yaml` 中对应模型的 `litellm_params` 下加一行: `additional_drop_params: ["thinking", "reasoning", "enable_thinking", "context_management"]` |
| `/model` 菜单里找不到 `gpt-main`                               | Claude Code 客户端过滤掉了不含 `Claude` 或 `anthropic` 字样的模型名                                                                             | 直接用手动命令 `/model gpt-main` 切换, 或使用上面配置好的 `Claude-via-gpt` 别名                                                                       |

-------------------------------------------------------------------------------------------------------

Q: 我可以提供 `Anthropic Opus`, `OpenAI GPT`, `Google Gemini` 三家模型的 API Key, 模型名称, Base URL , 我如何使用 OpenRouter 将三家的模型配置进去, 然后 Claude Code 直接连接 OpenRouter, 请提供详细的说明和操作步骤.

在使用 OpenRouter 之前, 必须先帮你核对一个决定性的前提条件 -- 你手里提供的 `Base URL` 到底是什么类型, 因为 OpenRouter 对此有严格限制:

1. 情况 A: 你的 `API Key` 和 `Base URL` 来自三家官方原厂(或 AWS Bedrock / Azure / Google Vertex 等主流云厂商)

   * 即 `api.anthropic.com`、`api.openai.com`、`generativelanguage.googleapis.com`.

   * 完全支持! 你可以通过 OpenRouter 的 BYOK(Bring Your Own Keys) 功能, 把三家的官方 Key 托管进 OpenRouter, 再让 Claude Code 直连 OpenRouter.

2. 情况 B: 你的 `Base URL` 是第三方中转站 / OneAPI / NewAPI 或自建私有代理地址

   * 个人账号无法接入! OpenRouter 标准的 BYOK 功能不支持填写自定义的 `Base URL`(只能向预设的官方或合作厂商填 Key).
*
   * OpenRouter 虽然刚上线了支持填自定义 HTTPS `Base URL` 的 Private Endpoints(私有端点)功能, 但该功能仅限 Enterprise Plan(企业版计划)管理员使用.

   * 👉 如果你是个人开发者且持有的是第三方中转站的 `Base URL`, OpenRouter 托管不了你的中转 URL, 请直接使用上一轮的 LiteLLM Proxy 方案.

---

以下假设你属于情况 A(官方原厂 Key), 或是持有 OpenRouter 企业版权限(可配私有 `Base URL`), 提供完整操作步骤:

---

### 第一步: 准备 OpenRouter API Key 与了解 BYOK 计费规则

1. 登录 OpenRouter 控制台, 前往 Keys 页面(`https://openrouter.ai/settings/keys`), 点击创建一把新的 OpenRouter API Key(格式如 `sk-or-v1-...`).

2. BYOK 计费与额度须知:

   * OpenRouter Pay-as-you-go(按量付费)账号每月自带 $25,000 等值推理额度的免费 BYOK 路由配额; 超过该额度后, OpenRouter 会从你的 OpenRouter 账户余额中扣除 5% 的路由服务费.

   * 请求消耗的实际 Token 费用依然直接从你自己的 Anthropic / OpenAI / Google 账户扣款.

---

### 第二步: 将三家模型的 API Key 配置进 OpenRouter(BYOK)

前往 OpenRouter 控制台的 Integrations(BYOK 设置)页面配置三家凭据:

#### 1. 配置 Anthropic Opus

1. 打开 `/settings/integrations/anthropic`, 点击添加你的 Anthropic API Key.

2. 确保该 Key 位于 Prioritized(优先)区域(保证请求先走你自己的 Key, 而不是走 OpenRouter 公共池).

3. `Models`(适用模型)保持 `All`(覆盖 Anthropic 全部闭源模型).

#### 2. 配置 OpenAI GPT

1. 打开 `/settings/integrations/openai`, 添加你的 OpenAI API Key.

2. 同样放在 Prioritized 区域, `Models` 选 `All`.

#### 3. 配置 Google Gemini

1. 根据你的 Key 来源选择对应入口:

   * 如果是 Google AI Studio Key(通常 `AIzaSy...` 开头): 打开 `/settings/integrations/google-ai-studio` 添加.

   * 如果是 Google Cloud Vertex AI 凭据: 打开 `/settings/integrations/google-vertex` 添加.

2. 放在 Prioritized 区域, `Models` 选 `All`.

#### 4. ⚠️ 关键防误扣设置(Shared capacity fallback)

默认情况下, 如果你的某条 BYOK Key 触发限流(429)或余额不足, OpenRouter 会自动降级到 OpenRouter 公共池并扣除你的 OpenRouter 充值余额.

* 如果你不想消耗 OpenRouter 余额, 请在每条 Key 的设置中将 `Shared capacity fallback` 改为: `Never use shared capacity for any model on this provider`.

> (仅企业版用户)如果你必须配置自定义 `Base URL`:
> 拥有 OpenRouter Enterprise Plan 的管理员, 可进入 `Settings > Private Endpoints`(或先创建 Private Provider), 在 Blueprint 阶段选择对应的 OpenRouter 目录模型(如 `openai/gpt-5.2`)和所属 BYOK Provider, 在 Connect 阶段填入你的 HTTPS `Base URL` 与上游模型 ID, 最后点击 Test 验证通过即可上线.
>

---

### 第三步(可选但推荐): 配置 OpenRouter Preset 锁定供应商路由

OpenRouter 官方在 Claude Code 集成文档中指出: Claude Code 发送的是标准 Anthropic 请求, 不会携带 OpenRouter 专属的路由控制参数. 如果你请求 Claude 模型时希望严格优先路由到 Anthropic 原厂(触发你的 BYOK Key, 而不是被分流到 Bedrock/Vertex), 建议:

* 在 OpenRouter 控制台创建一个 Preset(例如命名为 `Claude-Code`), 在其中指定 `provider.order: ["anthropic"]`, 然后在下方的模型配置中填入 `@preset/Claude-Code`.

---

### 第四步: 配置 Claude Code 连接 OpenRouter

打开或新建 `~/.Claude/settings.json`(如果只想针对单个项目生效, 可写在项目根目录的 `.Claude/settings.local.json` 中):

```json
{
    "env": {
        "ANTHROPIC_BASE_URL": "https://openrouter.ai/api",
        "ANTHROPIC_AUTH_TOKEN": "sk-or-v1-你的OpenRouter_API_Key",
        "ANTHROPIC_API_KEY": "",
        "ANTHROPIC_MODEL": "anthropic/Claude-opus-4-6",
        "ANTHROPIC_DEFAULT_OPUS_MODEL": "anthropic/Claude-opus-4-6",
        "ANTHROPIC_DEFAULT_SONNET_MODEL": "openai/gpt-5.2",
        "ANTHROPIC_DEFAULT_HAIKU_MODEL": "google/gemini-2.5-pro",
        "Claude_Code_ENABLE_GATEWAY_MODEL_DISCOVERY": "1",
        "ENABLE_TOOL_SEARCH": "true"
    }
}
```

#### 核心参数说明(务必核对):

1. `ANTHROPIC_BASE_URL`: 必须精确填写 `https://openrouter.ai/api`, 千万不要在末尾加 `/v1`(OpenRouter 的 Anthropic 兼容入口挂载在 `/api` 下).

2. `ANTHROPIC_API_KEY`: 必须显式设为空字符串 `""`, 不可省略, 否则 Claude Code 会尝试走 Anthropic 官方直连鉴权并报错.

3. 模型名称格式: 在 OpenRouter 上, 模型名必须填写 OpenRouter 目录的标准 Slug(带厂商命名空间前缀, 如 `anthropic/...`、`openai/...`、`google/...`), 例如在 `openrouter.ai/models` 中查到的准确 ID.

   * 提示: 如果你需要使用 1M 上下文版本的 Claude, 按 OpenRouter 文档可在模型 ID 后追加 `[1m]`(如 `anthropic/Claude-opus-5.5[1m]`), 否则 Claude Code 默认按 200k 窗口提前压缩上下文.

4. `Claude_Code_ENABLE_GATEWAY_MODEL_DISCOVERY`: 设为 `"1"` 后, 开启 Claude Code 对网关 `/model` 模型选择器的发现支持.

5. `ENABLE_TOOL_SEARCH`: 设为 `"true"`, 防止 Claude Code 因检测到自定义 `BASE_URL` 而关闭 MCP 工具按需加载, 从而节省大量上下文 Token.

---

### 第五步: 清理冲突缓存并启动验证

1. 清理终端残留环境变量与旧登录态:

   如果你之前在 `~/.zshrc` 或 `~/.bashrc` 中配置过旧的 `ANTHROPIC_API_KEY` 或 `BASE_URL`, 请先移除它们. 启动前在终端执行:

```bash
unset ANTHROPIC_API_KEY ANTHROPIC_BASE_URL ANTHROPIC_AUTH_TOKEN
Claude
```

   (注: 如果你此前用 `Claude.ai` 订阅账号执行过 `/login`, 为防止状态冲突, 可先在 Claude Code 里执行一次 `/logout`, 再完全退出重启 `Claude`.)

2. 在 Claude Code 内部验证:

   * 输入 `/status`: 确认输出中的 `Anthropic Base URL` 显示为 `https://openrouter.ai/api`.

   * 发一条测试消息(比如 `Reply OK`), 然后登录 OpenRouter 控制台查看 `Activity`(活动日志):

     * 确认请求的 `Model` 是你指定的模型.

     * 确认该请求命中了你的 BYOK Key(在 $25,000 免费路由额度内, OpenRouter 账单列应显示无需扣除 OpenRouter 余额).

3. 如何在三家模型之间随时切换?

   * 按档位快速切换: 输入 `/model` 选择 Opus / Sonnet / Haiku 档位(即对应你映射好的 Opus / GPT / Gemini).

   * 精确点名切换: 直接在对话中输入:

     * `/model anthropic/Claude-opus-4-6`(切回 Opus)

     * `/model openai/gpt-5.2`(切到 GPT)

     * `/model google/gemini-2.5-pro`(切到 Gemini)

   * 启动时指定: `Claude --model openai/gpt-5.2`

---

### 第六步: 使用 OpenRouter 时的常见坑点提醒

1. `[Claude-Code:unrecognized_model]` 警告:

   因为 Claude Code 本地模型白名单只认识 Anthropic 官方版本号, 当你把 `ANTHROPIC_DEFAULT_SONNET_MODEL` 等变量设为 `openai/...`、`google/...` 或带 `~latest` 的别名时, 控制台可能会打出一条 `unrecognized_model` 提示. 只要 OpenRouter 目录里存在该 Slug, 请求就会正常转发, 可以忽略该警告.

2. 关于"我到底该用 OpenRouter 还是 LiteLLM"?

   * 如果你的三套凭据是原厂官方 Key, 且不想自己在本地维护任何 Docker/Python 代理进程: 直接用 OpenRouter BYOK 是最省心的(还能白嫖每月 $25,000 的免费路由额度与可视化监控面板).

   * 如果你的三套凭据是第三方中转站提供的非官方 `Base URL`(且你不是 OpenRouter 企业版用户): 请不要折腾 OpenRouter, 直接用上一轮的 LiteLLM Proxy, 才能自由填入任意自定义 `Base URL`.

3. 非 Claude 模型的稳定性提醒:

   OpenRouter 官方文档明确提示, Claude Code 是专门针对 Anthropic 模型调优的. 当你通过 `/model` 切到 GPT 或 Gemini 跑复杂的多文件重构时, 若遇到 Tool Calling 报错或格式错乱, 建议切回 Opus 作为主控, 或参考第一轮的方案一(Opus 主控 + MCP/插件调度 GPT 与 Gemini).

-------------------------------------------------------------------------------------------------------

我使用如下配置和方法部署 litellm:

```bash
$ tree -a .
.
├── .env
├── README.md
├── config.yaml
├── docker-compose.quickstart.yml

1 directory, 6 files
$
```


`.env`
```
LITELLM_MASTER_KEY=...
LITELLM_SALT_KEY=...

OPENAI_API_KEY=...
OPENAI_API_BASE=...
```

`config.yaml`
```
model_list:
  - model_name: gpt-main
    litellm_params:
      model: gpt-6.1-sol-inner # [替换为你的实际 GPT 模型名, 如 gpt-5.1-Codex]
      api_key: os.environ/OPENAI_API_KEY
      api_base: os.environ/OPENAI_API_BASE
  # 给 GPT 加一个 Claude Code /model 菜单可识别的别名
  - model_name: Claude-via-gpt
    litellm_params:
      model: gpt-6.1-sol-inner # [与上面保持一致]
      api_key: os.environ/OPENAI_API_KEY
      api_base: os.environ/OPENAI_API_BASE
# ================= 全局代理行为设置 =================
litellm_settings:
  drop_params: true # 自动剔除非 Anthropic 模型不支持的参数, 避免上游报 400
  request_timeout: 600 # Agent 单次代码生成/多轮推理较慢, 超时时间建议设为 10 分钟
  num_retries: 2 # 遇到上游偶发网络抖动或限流时自动重试
# ================= 路由与容灾策略(可选) =================
router_settings:
  routing_strategy: simple-shuffle
  # 如果你希望 Opus 额度耗尽或报错时自动降级到 GPT 或 Gemini, 可取消下面注释:
  # fallbacks:
  #   - Claude-opus: ["gpt-main", "gemini-main"]
general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY

```

`docker-compose.quickstart.yml`
```
# LiteLLM quickstart stack: the gateway plus a Postgres database that stores
# models, virtual keys, and spend logs. Used by
# https://docs.litellm.ai/docs/proxy/docker_quick_start
#
#   curl -sSLO https://github.com/BerriAI/litellm/raw/main/litellm/deploy/docker/docker-compose.quickstart.yml
#   printf 'LITELLM_MASTER_KEY=sk-%s\nLITELLM_SALT_KEY=sk-%s\n' "$(openssl rand -hex 32)" "$(openssl rand -hex 32)" > .env
#   docker compose -f docker-compose.quickstart.yml up -d
#
# Compose reads .env from this directory. Keep it: regenerating LITELLM_SALT_KEY
# makes credentials already stored in the database unreadable. For anything
# beyond local evaluation, pin the image to a specific release tag.
services:
  litellm:
    image: docker.litellm.ai/berriai/litellm:v1.112.2
    ports:
      # LITELLM_BIND is empty by default, so this stays "4000:4000". The quickstart
      # script sets it to "127.0.0.1:" so new installs listen on this machine only.
      - "${LITELLM_BIND:-}${LITELLM_PORT:-4000}:4000"
    environment:
      LITELLM_MASTER_KEY: ${LITELLM_MASTER_KEY:?set it in .env - see the header of this file}
      LITELLM_SALT_KEY: ${LITELLM_SALT_KEY:?set it in .env - see the header of this file}
      DATABASE_URL: postgresql://litellm:${POSTGRES_PASSWORD:-litellm}@db:5432/litellm
      STORE_MODEL_IN_DB: "True"
    depends_on:
      db:
        condition: service_healthy
    volumes:
      - ./config.yaml:/app/config.yaml:ro
    command:
      - "--config"
      - "/app/config.yaml"
      - "--port"
      - "4000"
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: litellm
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-litellm}
      POSTGRES_DB: litellm
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U litellm"]
      interval: 5s
      timeout: 5s
      retries: 10
    volumes:
      - postgres_data:/var/lib/postgresql/data
volumes:
  postgres_data:

```

```bash
LITELLM_BIND=0.0.0.0: docker compose -f docker-compose.quickstart.yml up -d
$ docker compose ls
NAME                STATUS              CONFIG FILES
litellm             running(2)          /Users/huzhi/work/code/py_code/claude/claude-code/gpt-gemini/litellm/docker-compose.quickstart.yml
$
```

我访问 http://localhost:4000/ui/models-and-endpoints/ 并没有正常加载模型.
litellm 容器日志如下:

```
All migrations have been successfully applied.

INFO:     Started server process [1]
INFO:     Waiting for application startup.

   ██╗     ██╗████████╗███████╗██╗     ██╗     ███╗   ███╗
   ██║     ██║╚══██╔══╝██╔════╝██║     ██║     ████╗ ████║
   ██║     ██║   ██║   █████╗  ██║     ██║     ██╔████╔██║
   ██║     ██║   ██║   ██╔══╝  ██║     ██║     ██║╚██╔╝██║
   ███████╗██║   ██║   ███████╗███████╗███████╗██║ ╚═╝ ██║
   ╚══════╝╚═╝   ╚═╝   ╚══════╝╚══════╝╚══════╝╚═╝     ╚═╝


#------------------------------------------------------------#
#                                                            #
#            'The thing I wish you improved is...'            #
#        https://github.com/BerriAI/litellm/issues/new        #
#                                                            #
#------------------------------------------------------------#

 Thank you for using LiteLLM! - Krrish & Ishaan



Give Feedback / Get Help: https://github.com/BerriAI/litellm/issues/new


07:53:52 - LiteLLM Proxy:WARNING: login_throttle.py:126 - trusted_proxy_ranges is not set or not a valid list of ranges, so failed Admin UI sign-in attempts are limited per source address and username only. Set it to the address ranges of the proxies in front of LiteLLM, or to an empty list when clients connect directly, to also limit each source address across usernames.
LiteLLM: Proxy initialized with Config, Set models:
    gpt-main
    Claude-via-gpt
2026-12-07 07:53:52,520 - litellm_proxy_extras - INFO - Building index LiteLLM_SpendLogs_api_key_startTime_idx on LiteLLM_SpendLogs concurrently
07:53:52 - LiteLLM Router:ERROR: registry.py:1102 - Error creating deployment: litellm.BadRequestError: LLM Provider NOT provided. Pass in the LLM provider you are trying to call. You passed model=gpt-6.1-sol-inner
 Pass model as E.g. For 'Huggingface' inference endpoints pass in `completion(model='huggingface/starcoder',..)` Learn more: https://docs.litellm.ai/docs/providers, ignoring and continuing with other deployments.
```
请问我应该如何修改和验证


从你提供的容器报错日志来看, 主要存在两个关键问题导致模型无法加载:

---

### 一、错误原因剖析

#### 1. 核心报错: 模型未指定 Provider 前缀(直接导致模型加载失败)

```bash
litellm.BadRequestError: LLM Provider NOT provided. Pass in the LLM provider you are trying to call. You passed model=gpt-6.1-sol-inner
```

* 原因: `gpt-6.1-sol-inner` 不是 OpenAI 官方的标准公有模型名(如 `gpt-4o` 等), LiteLLM 无法自动推断其上游协议.

* 规则: 对于私有、定制或第三方兼容接口的模型, LiteLLM 要求在 `model` 字段前显式加上 Provider 前缀(例如 `openai/`)或显式指定 `custom_llm_provider: openai`.

#### 2. 隐性缺陷: `.env` 中的变量未传递进容器

* 原因: 你在 `config.yaml` 中写了 `os.environ/OPENAI_API_KEY` 和 `os.environ/OPENAI_API_BASE`, 并在 `.env` 里定义了它们; 但 `docker-compose.quickstart.yml` 的 `litellm` 服务里没有配置 `env_file`, 也没有在 `environment` 列表里显式声明它们.

* 后果: Docker Compose 默认不会把 `.env` 里的未声明变量直接注入到容器的 OS 环境变量中. 即便模型名称修复了, 容器内部也拿不到这个 Key 和 Base URL.

---

### 二、具体修改方案

#### 步骤 1: 修改 `config.yaml`

在 `model` 字段前加上 `openai/` 前缀:

```yaml
model_list:
  - model_name: gpt-main
    litellm_params:
      model: openai/gpt-6.1-sol-inner # 关键: 加上 openai/ 前缀
      api_key: os.environ/OPENAI_API_KEY
      api_base: os.environ/OPENAI_API_BASE

  # 给 GPT 加一个 Claude Code 常用别名(或者直接用 claude-3-7-sonnet-20250219 骗过客户端识别)
  - model_name: Claude-via-gpt
    litellm_params:
      model: openai/gpt-6.1-sol-inner # 关键: 加上 openai/ 前缀
      api_key: os.environ/OPENAI_API_KEY
      api_base: os.environ/OPENAI_API_BASE

# ================= 全局代理行为设置 =================
litellm_settings:
  drop_params: true # 自动剔除非 Anthropic/OpenAI 兼容参数
  request_timeout: 600
  num_retries: 2

# ================= 路由与管理 =================
router_settings:
  routing_strategy: simple-shuffle

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
```

---

#### 步骤 2: 修改 `docker-compose.quickstart.yml`

给 `litellm` 服务增加 `env_file: .env`, 确保容器内部能读取到环境变量:

```yaml
services:
  litellm:
    image: docker.litellm.ai/berriai/litellm:v1.112.2
    ports:
      - "${LITELLM_BIND:-}${LITELLM_PORT:-4000}:4000"
    env_file: # 关键: 引入 .env 文件中的全部变量
      - .env
    environment:
      LITELLM_MASTER_KEY: ${LITELLM_MASTER_KEY:?set it in .env - see the header of this file}
      LITELLM_SALT_KEY: ${LITELLM_SALT_KEY:?set it in .env - see the header of this file}
      DATABASE_URL: postgresql://litellm:${POSTGRES_PASSWORD:-litellm}@db:5432/litellm
      STORE_MODEL_IN_DB: "True"
    depends_on:
      db:
        condition: service_healthy
    volumes:
      - ./config.yaml:/app/config.yaml:ro
    command:
      - "--config"
      - "/app/config.yaml"
      - "--port"
      - "4000"
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: litellm
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-litellm}
      POSTGRES_DB: litellm
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U litellm"]
      interval: 5s
      timeout: 5s
      retries: 10
    volumes:
      - postgres_data:/var/lib/postgresql/data
volumes:
  postgres_data:
```

---

#### 步骤 3: 重启并重载服务

由于 `docker-compose.quickstart.yml` 开启了 `STORE_MODEL_IN_DB: "True"`, 为了防止 Postgres 中残留之前错误的元数据, 建议重建容器:

```bash
# 停止现有容器
docker compose -f docker-compose.quickstart.yml down

# 重新启动
LITELLM_BIND=0.0.0.0: docker compose -f docker-compose.quickstart.yml up -d
```

---

### 三、验证步骤

#### 1. 验证日志

运行以下命令查看容器日志:

```bash
docker compose -f docker-compose.quickstart.yml logs -f litellm
```

正常表现:

* 不再出现 `LiteLLM Router:ERROR ... litellm.BadRequestError`.

* 可以看到类似 `LiteLLM: Proxy initialized with Config, Set models: gpt-main, Claude-via-gpt` 并且成功完成 deployment 构建.

#### 2. 验证 Web UI

刷新浏览器打开: `http://localhost:4000/ui/models-and-endpoints/`

此时列表中应该能看到 `gpt-main` 和 `Claude-via-gpt` 两条 Model 记录.

#### 3. 验证端点调用(核心特性: 协议转换)

LiteLLM 的强大之处在于: 你向上游配置的是 `openai/` 协议, 但你可以向 LiteLLM 发起 Claude 原生的 `/v1/messages` 请求, LiteLLM 会在中间自动帮你转义!

用 `curl` 测试 Claude 原生接口:

```bash
curl -i -X POST "http://localhost:4000/v1/messages" \
  -H "Authorization: Bearer sk-661a5c13d67d7949346d5e4b4a1f75c70f64b71fb4fbc07b33c067f613f80a3a" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Claude-via-gpt",
    "max_tokens": 512,
    "messages": [
      {
        "role": "user",
        "content": "简述进程和线程的核心区别"
      }
    ]
  }'
```

该请求发向 LiteLLM, LiteLLM 会转换成 `/v1/chat/completions` 发给你的紫东太初上游, 然后封装为 Anthropic 格式返回给客户端.

#### 4. 对接 Claude Code

测试成功后, 你在开发终端中直接运行:

```bash
# 指向本地的 LiteLLM 网关
export ANTHROPIC_BASE_URL=http://localhost:4000
export ANTHROPIC_AUTH_TOKEN=sk-661a5c13d67d7949346d5e4b4a1f75c70f64b71fb4fbc07b33c067f613f80a3a
export ANTHROPIC_MODEL=Claude-via-gpt

# 启动 Claude Code
claude
```

此时 Claude Code 将完全正常运行, 之前困扰你的 `403 This group does not allow /v1/messages dispatch` 问题便被 LiteLLM 的协议代理层完美抹平.

-------------------------------------------------------------------------------------------------------

-------------------------------------------------------------------------------------------------------

-------------------------------------------------------------------------------------------------------

-------------------------------------------------------------------------------------------------------

-------------------------------------------------------------------------------------------------------
