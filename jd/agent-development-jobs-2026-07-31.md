# Agent 开发非模型岗位地图

> 核验日期：2026-07-31  
> 样本：11 家全球 Agent 产品/基础设施公司，另加 5 家中国大陆 Agent 应用/客户端样本  
> 数据源：公司招聘官网、官方 ATS 职位页；Instabase 同时使用 Index Ventures 职位镜像核验发布日期和正文  
> 说明：同一职位的异地、语言和职级版本合并为一个岗位族；“所有”指样本公司中符合筛选规则的岗位族和代表职位，不把职位发布条数当成市场规模

## 一、这次的 Agent 开发口径

这里的 **Agent 开发** 指把基础模型接入可执行、可交付、可运营的 Agent 产品和系统，范围比 Harness 更宽：

`模型输入/输出适配 -> agent loop/规划 -> context/state/memory -> tool use/MCP -> code/browser execution -> sandbox/security -> eval/observability -> product UX -> production deployment`

本报告采用三层口径：

1. **核心 Agent 开发**：直接负责 agent loop、orchestration、tools、context、state、memory、execution runtime、model routing、SDK 或 guardrails。
2. **Agent 开发支撑**：负责 sandbox、compute runtime、eval、observability、reliability、security、data platform、developer platform 和客户端基础设施。
3. **Agent 产品与交付**：负责 Agent Builder、Forward/Deployed Engineer、Agent PM、Agent UX、Agent Strategy、AI Deployment、技术支持和客户工作流。

明确排除：基础模型预训练、后训练/RL、纯模型研究、纯训练集群、GPU kernel，以及只在公司介绍中提到 AI/Agent、但职责没有 Agent 对象的通用岗位。例如 Anthropic 的 `Research Engineer, Agents`、OpenAI 的 `Agent Post-Training, Computer Use Research` 不计入主样本。部分岗位同时影响模型与 Agent 产品，单独标为“边界岗位”。

## 二、最重要的结论

1. **Agent 开发已经覆盖完整工程链条。** 从 Codex、Claude Code、Devin、Cursor 的核心 Agent，到 Sierra/Decagon 的企业 Agent Builder，再到 LangSmith、E2B、Browserbase 的 SDK、评测和执行环境，岗位不再只是一个 `Agent Engineer` 标题。
2. **岗位族至少有 12 类。** 除编排、runtime、工具、状态、eval、可观测性、安全外，还包括 Agent SDK/开源、客户端与 UX、数据平台、客户交付和产品/策略。
3. **最稀缺的是系统工程和产品化能力。** 高频要求是分布式系统、状态机、容器/VM、隔离、队列、API/SDK、性能、可观测性、线上可靠性和客户工作流；Prompt 只是其中一层。
4. **同一个职位名可能对应两种工作。** `Software Engineer, Agent` 可能是在造 runtime，也可能是在客户现场组装和迭代 Agent；必须读职责中的对象（loop、tools、sandbox、eval 或 workflow）。
5. **Evals 是独立工程方向。** Cursor、Anthropic、LangChain、OpenAI 都单独招聘评测基础设施或质量工程，工作包括离线回放、数据集、scorer/judge、线上信号、回归告警、实验平台和失败分析。
6. **安全执行环境是另一条主线。** OpenAI、Anthropic、Cognition、Instabase、E2B、Browserbase 都在招聘 sandbox、隔离、凭证、untrusted code、容器/微虚拟机或浏览器执行相关工程师。
7. **非模型岗位的数量和类型都很广。** 客户端/全栈、产品经理、体验设计、数据科学、FDE、Deployment、Agent Builder、SRE、安全、DevRel 和技术支持都直接参与 Agent 交付。
8. **中国大陆的岗位更常写成 AI App、AutoGLM、端侧 Agent 或客户端。** MiniMax、DeepSeek、智谱、哔哩哔哩和腾讯的公开样本说明，国内入口主要在 Agent 应用层和客户端层，而不是把 `harness` 写进职位名。

## 三、完整岗位族

| 岗位族 | 实际工作 | 常见职位名 | 关键能力 |
|---|---|---|---|
| Agent loop / orchestration | 规划、循环、多 Agent、模型路由、tool 调度、失败恢复 | Agent Harness Engineer、Agent Architecture、Agent Orchestration | Python/Go/Rust/TS、状态机、并发、分布式系统 |
| Execution / sandbox | 执行代码和命令，创建安全、快速、可复现环境 | Agent Runtime、Agent Infrastructure、Platform Engineer | Linux、容器、K8s、gVisor/Firecracker/WASM、网络、隔离 |
| State / context / memory | 长任务状态、暂停恢复、上下文构建、记忆和缓存 | Core Agent、Agent Platform、Workflow Runtime | DB/缓存/队列、durable execution、context engineering |
| Tools / integrations / MCP | 工具协议、SDK、API、身份、凭证、第三方系统 | Core Services、OSS Engineer、Agent SDK | API/SDK、MCP、OAuth/IAM、webhook、插件架构 |
| Evals / quality | 离线回放、数据集、评分器、线上质量、回归防护 | Agent Evaluation、Evals Infrastructure、Model Performance | Python/SQL、数据管道、实验设计、统计、dashboard |
| Observability / reliability | tracing、日志、Agent 行为诊断、SLO、token/延迟/成本 | AI Reliability、LangSmith Engineer、SRE | 可观测性、事故响应、性能、容量、成本治理 |
| Security / guardrails | 沙箱逃逸、prompt injection、secret、权限、数据边界 | Agent Security、Platform Security、Offensive Security | AppSec/InfraSec、威胁建模、IAM、隔离、红队 |
| Agent data platform | 会话事件、反馈、个性化、实时/离线数据基础设施 | Agent Data Platform、Data Scientist, Codex | 流处理、ETL、Lakehouse、SQL、指标体系 |
| Agent product / client UX | IDE、CLI、桌面、Web、移动端、流式交互、人机协作 | Product Engineer、Client Infrastructure、Mobile Engineer | 客户端/全栈、性能稳定性、交互、telemetry |
| Agent delivery | 深入客户现场，构建工作流、集成、部署和生产治理 | FDE、Deployed Engineer、Agent Builder、AI Deployment | 系统集成、调试、客户沟通、架构、交付 |
| Agent product / design / strategy | 定义 SDK、Builder、Agent 生命周期和具体业务 Agent | Agent PM、Agent Experience Designer、Agent Strategist、Agent Studio PM | 产品、领域建模、评测、体验设计、跨团队推进 |

## 四、逐公司当前岗位

以下只列在官方招聘页/官方 ATS 当前可见的代表岗位。同职责的异地/语言版本不重复列出；岗位详情正文中没有 Agent 对象的通用岗位不纳入。

### 1. OpenAI / Codex

**核心 Agent 开发**

- [Software Engineer, Codex Enterprise](https://jobs.ashbyhq.com/openai/89f58eb2-519f-4a36-8be0-2e594724e1bc)：构建 Codex 的插件、skills、hooks、发现面、RBAC、审计、限流和企业工作流；负责 Web、IDE、CLI、CI/CD 的安全、可观察、全栈系统。
- [Software Engineer, Codex - Enterprise Controls](https://jobs.ashbyhq.com/openai/fff02c39-1185-427c-bf89-70d7eaa5e3db)：企业治理、策略和控制面，把 Codex Agent 变成可部署、可管理、可审计的组织级产品。
- [Software Engineer, Codex Core Agents](https://jobs.ashbyhq.com/openai/7ade7a12-845c-4e3a-af23-c028420bd181)：执行环境、长任务编排、state/memory、SDK/app-server 边界和 Agent 发布，属于核心 runtime。
- [Software Engineer, Cloud Agents](https://jobs.ashbyhq.com/openai/f6278b60-dd42-4aa8-a3cd-c105f75ae8ae)：构建云端 Agent 的任务执行、工作流和生产可靠性，属于 Agent 平台工程。
- [Software Engineer, Computer Use & Frontier Interfaces](https://jobs.ashbyhq.com/openai/39a709f3-6e9e-45e9-94eb-43a1c2aaaeaf)：把 computer-use 能力接入可交互产品和执行界面；偏 Agent 产品/工具层，非基础模型训练。
- [Software Engineer, Agent Infrastructure](https://jobs.ashbyhq.com/openai/c1316397-25bb-4add-9e9d-0e3ea8ba929a)：为 Codex、Operator、ChatGPT tool use 建训练环境和生产 Agent 执行平台；同时服务训练，属于边界岗位。

**支撑层**

- [Security Engineer, Agent Security](https://jobs.ashbyhq.com/openai/e9bea775-7eb6-438a-ab96-27d5f941e69d)：Agent 威胁模型、安全框架、隔离策略和监控。
- [Offensive Security Engineer, Agent Products](https://jobs.ashbyhq.com/openai/bb97fffc-cdda-43a3-a6bc-234f9c031720)：针对 Codex/Operator 的应用、基础设施、工具和模型交互面做渗透测试。
- [Backend Software Engineer (Evals)](https://jobs.ashbyhq.com/openai/3d064454-c0c3-4225-bc2c-6d8c0f8735b2)：可复现评测管线、golden datasets、回归/漂移监控和反馈闭环。
- [Data Scientist, Codex](https://jobs.ashbyhq.com/openai/994bf78e-55ec-4c02-9326-6f90c08bcebe)：定义开发者生产力、任务完成、编译/测试通过率、延迟等指标，做实验和失败诊断。
- [Applied AI Engineer, Codex Core Agent](https://jobs.ashbyhq.com/openai/577e6673-0a4a-491b-9a0d-facbdd3bdf3c)：通过 prompt、tool strategy、context construction、eval 和生产失败分析提升 Agent；靠近模型行为，但不是基础模型训练，列为边界岗位。

**产品与交付层**

- [Developer Experience Engineer](https://jobs.ashbyhq.com/openai/bc40de6b-6dbc-49ce-9fc4-d9728baa1ec6)：面向开发者的工具链、工作流和使用反馈，连接 Codex Agent 与工程团队。
- [Full Stack Software Engineer, Codex Cloud Apps](https://jobs.ashbyhq.com/openai/130a5389-83e1-493f-9205-542d3ff53afb)：Code Review、应用生成、工作流自动化和 Web/API 的 Agent 体验。
- [Full Stack Software Engineer, Agent Enablement](https://jobs.ashbyhq.com/openai/2d7f1028-ce9b-49c7-acc8-782714ca1cf4)：为 Agent 能力提供产品化、集成和开发者工作流支撑，偏应用平台。
- [Product Manager, API Agents](https://jobs.ashbyhq.com/openai/fc38c6bf-5330-435c-99b6-1bcf1f5829a8)：面向 Agent 开发者定义 API Agent 基础设施和产品路线，属于非模型产品岗位。
- [AI Deployment Engineer - Codex](https://jobs.ashbyhq.com/openai/ca7e4019-bf93-42fd-8f15-fac59c6e237c)：嵌入客户工程团队，设计、验证和规模化 Codex 工作流；东京、首尔、悉尼和印度另有同类职位。
- [Forward Deployed Engineer - Tokyo](https://jobs.ashbyhq.com/openai/51b17595-3a70-43be-a333-3a3952303284)：把 Agent 能力接入客户的代码库、流程和治理体系，属于交付/应用工程，不是模型研发。

### 2. Anthropic / Claude、Claude Code

- [Engineering Manager, Agent Runtime Platform](https://job-boards.greenhouse.io/anthropic/jobs/5316593008)：内部 Agent 的计算与 runtime，安全执行、凭证管理、sandbox/隔离、可复用 primitives、跨云容量和可靠性；JD 明确把 `harness engineering` 列为优先经验。
- [Staff+ Software Engineer, Claude App Infrastructure](https://job-boards.greenhouse.io/anthropic/jobs/5065894008)：claude.ai 的 task execution、personalization、browser use 和 server-side tools，把聊天界面变成执行界面。
- [Evals Infrastructure Tech Lead / Manager](https://job-boards.greenhouse.io/anthropic/jobs/5367417008)：分布式 eval 调度、执行、成本、缓存和研究人员使用的 eval harness。
- [Model Performance Software Engineer, Claude Code](https://job-boards.greenhouse.io/anthropic/jobs/5098025008)：评测框架、研究基础设施和实验工具；不直接做预训练，但靠近模型研究，属于边界岗位。
- [Staff Software Engineer, Developer Productivity (Dev Environments) - Claude Code](https://job-boards.greenhouse.io/anthropic/jobs/5271426008)：容器生命周期、开发环境、隔离边界和 pre-push validation，同时让 Claude 作为工程协作者安全运行。
- [Staff Software Engineer, Environments Infrastructure](https://job-boards.greenhouse.io/anthropic/jobs/5367436008)：为 Claude Code 等 Agent 提供可复现的执行/开发环境、生命周期管理和隔离能力。
- [Staff+ Software Engineer, Safeguards Evals](https://job-boards.greenhouse.io/anthropic/jobs/5251671008)：针对 prompt injection、工具、长上下文和 Agent 行为建设安全评测方法与管线。

### 3. Cursor

- [Software Engineer, Agent Harness](https://jobs.ashbyhq.com/cursor/6e6f5bc2-eb32-40e2-bba9-cfa56479600d)：最直接的岗位名；agent loop、tools、prompts、execution environment、capabilities、多 Agent、guardrails 和模型选择。
- [Software Engineer, Agent Evaluation and Quality](https://jobs.ashbyhq.com/cursor/2bbe9f02-83a5-4173-98be-9085d1cb5693)：数据集、offline replay、scorer/judge、回归告警、dashboard、线上反馈和失败聚类。
- [Engineering Manager, Evals](https://jobs.ashbyhq.com/cursor/74a6ac48-d85f-45a0-9775-3cdb8b713e1a)：线上/离线评测、CursorBench 和评测开发工具。
- [Software Engineer, Core Services](https://jobs.ashbyhq.com/cursor/77bf35db-119c-4533-8187-1e8d5ae08c45)：Agent 工作流后端、auth、webhook、SCM 集成和端到端可靠性。
- [Software Engineer, Infrastructure](https://jobs.ashbyhq.com/cursor/6d576a09-f30d-4e5e-bb58-5d7ef56cb511)：容器编排、边缘/安全、网络和生产 compute runtimes。
- [Software Engineer, Bugbot](https://jobs.ashbyhq.com/cursor/88d47f97-0bea-448c-9abb-4720e4acf17a)：context selection、model routing、agent orchestration、成本/延迟和完整产品体验。
- [Software Engineer, Client Infrastructure](https://jobs.ashbyhq.com/cursor/e08262e8-c089-488d-9b59-9e21f7702b64)：macOS/Windows/Linux 客户端架构、构建分发、性能、稳定性和 telemetry，是客户端转 Agent 产品最直接的岗位族。
- [Forward Deployed Engineer](https://jobs.ashbyhq.com/cursor/34cecd0c-c392-4454-8ef5-261310541011)：为客户构建迁移、重构、PR review、incident-to-fix 等生产工作流，负责 tracing、eval、指标、模型失败、成本和延迟。
- [AI Deployment Manager](https://jobs.ashbyhq.com/cursor/193c326d-2ffc-4c11-8bba-73d243fd178b)：负责企业落地、使用率、组织变革和可复用工作流，不是工程 IC。
- [Engineering Manager, Agent & Product Security](https://jobs.ashbyhq.com/cursor/635bd64f-b554-4d37-9128-cefad35913af)：Agent 和产品安全管理岗位。

### 4. Instabase / SuperApp

- [Software Engineer - Agent Harness](https://boards.greenhouse.io/instabase/jobs/8635719002)：SuperApp Agent Harness 的 state machine、planning、memory、tool/MCP、sandbox、guardrails、context pruning/cache。要求 Go/Python、分布式系统、Docker/Kubernetes 和 untrusted code isolation。Index Ventures 页面显示 2026-07-30 发布，是本次样本中最新、定义最完整的 Harness JD 之一。

### 5. Cognition / Devin、Windsurf

- [Software Engineer](https://jobs.ashbyhq.com/cognition/e8086415-62bc-4cc0-96a4-84bb56182d35)：虽然标题很泛，正文直接写 core agent infrastructure：tool use、context management、planning、subagents 和 sandboxed code execution。
- [Security Engineer](https://jobs.ashbyhq.com/cognition/71165bb4-9bc8-49df-9eca-49c4232f72ff)：Devin 任意代码执行和 Windsurf 开发环境的 sandbox、isolation、runtime、secret 和产品安全。
- [Site Reliability Engineer](https://jobs.ashbyhq.com/cognition/d50d94b0-60c8-4dae-9c36-234f072ee4e3)：Devin/Windsurf 的 SLO、事故响应、observability、CI/CD 和平台工程。
- [Product Engineer](https://jobs.ashbyhq.com/cognition/439404bb-3185-4d22-b6df-4a5e39a510d6)：IDE、Web、CLI 的端到端产品体验。
- [Deployed Engineer](https://jobs.ashbyhq.com/cognition/d72d584c-bb11-4b6a-b043-d81425ea884a)：客户工作流、集成、部署、pilot 和采用；APAC 有东京、新加坡、韩国、澳大利亚版本。
- [Applied AI Engineer](https://jobs.ashbyhq.com/cognition/811c3f5a-b26d-4162-b49b-93890a91794d)：在企业内部构建和规模化 Agent 工作流，并把单次交付沉淀成 playbook。
- [AI Support Engineer](https://jobs.ashbyhq.com/cognition/02772183-104d-4cc6-92a4-8e928f51b862)：跨代码库、容器、CI/CD、API 和云平台复现、定位复杂 Agent 问题。

### 6. Sierra

- [Software Engineer, Agent Architecture](https://jobs.ashbyhq.com/sierra/b3829801-8e0b-4047-8cd8-8a51c87028fd)：Agent SDK、orchestration engine、runtime、agentic loop、retrieval/grounding 和 eval，是 Sierra 最核心的 Agent runtime 岗位。
- [Software Engineer, Agent Builder](https://jobs.ashbyhq.com/sierra/9b70b937-9634-4bcd-a10e-2671145f3a07)：仿真/benchmark、无代码内容工具、Agent 开发生命周期和生成式 Agent 开发。
- [Software Engineer, Agent Data Platform](https://jobs.ashbyhq.com/sierra/78c5dce4-3670-4c9b-a666-98f435c56324)：实时事件、流/批 ETL、Lakehouse、分析和个性化 primitives。
- [Software Engineer, Agent](https://jobs.ashbyhq.com/sierra/e9f5fdb6-91ee-4c55-9230-41ec8865650e)：面向具体客户构建、上线和迭代生产 Agent，更接近 Agent Delivery；新加坡、东京、欧洲和行业版本很多。
- [Product Manager, Agent SDK](https://jobs.ashbyhq.com/sierra/10d2e2f1-6657-40c9-b6fb-6999c76df6cf)：定义开发者构建和扩展 Agent 的 SDK/平台。
- [Product Manager, Agent Studio](https://jobs.ashbyhq.com/sierra/5aaa2eeb-92bc-4b0a-901e-8e091eff819e)：定义可视化/低代码 Agent 构建体验、生命周期和开发者工作流。
- [Product Manager, Agent Development](https://jobs.ashbyhq.com/sierra/effd7cd2-8a28-4bae-a3b8-40720ba09717)：与客户和工程师共同构建具体 Agent。
- [Strategist, Agent Development](https://jobs.ashbyhq.com/sierra/c25ca18c-dbe6-439d-9a40-ce23b40c323c)：业务流程建模、Agent 方案和客户落地。
- [Forward Deployed Infrastructure Engineer](https://jobs.ashbyhq.com/sierra/d9c0aa93-e35d-4752-9cef-4c39dcad5365)：企业环境部署、升级、安全、合规、工具和可重复交付。
- [Agent Experience Designer, Voice](https://jobs.ashbyhq.com/sierra/1a0e307f-7f02-4971-820c-a244ad909617)：多语言语音 Agent 的质量、体验和评测。

### 7. Decagon

- [Engineering Manager, Agent Orchestration](https://jobs.ashbyhq.com/decagon/b295b323-3d01-4126-94c1-9fc7489ebdf0)：正文直接定义 `agent harness` 为 routing、execution logic、tool orchestration 和 control plane，并覆盖 router/planner/supervisor、多模型、安全和实时语音延迟。
- [Staff Software Engineer, Agent Platform](https://jobs.ashbyhq.com/decagon/7df0a996-5a9f-496f-9f8b-c302983765b2)：同一核心 runtime/orchestration 层的 IC 岗位。
- [Senior Software Engineer, Agents](https://jobs.ashbyhq.com/decagon/90c40e13-345e-4855-944e-c8f6b462a78e)：为客户构建和持续迭代 Agent，偏应用交付而非底层 runtime。
- [Customer Engineer, Agent Builder](https://jobs.ashbyhq.com/decagon/8c40fb7a-5f25-4112-a1df-f1c22b81042c)：写/configure 关键组件、验证集成并保证大规模可靠性。
- [Senior Software Engineer, AI Developer Experience](https://jobs.ashbyhq.com/decagon/491d67c4-b877-4ddc-895a-496eed6777ed)：改进 Agent 开发、调试、评测和发布工具，属于开发者平台层。
- [Senior Agent Product Manager](https://jobs.ashbyhq.com/decagon/dcf9b561-f2fb-422b-88a9-33ce76e96608)：企业 Agent 的路线、决策框架和业务转型。
- [Agent Development Manager](https://jobs.ashbyhq.com/decagon/e973eabb-2544-4323-ba60-e443dae140e5)：管理 Agent 构建和上线交付。
- [Agent Strategy Manager](https://jobs.ashbyhq.com/decagon/7ae498c6-750d-43ab-8ad2-ab05b75684eb)：业务策略、流程设计和 Agent 成效。
- [Software Engineer, Platform Security](https://jobs.ashbyhq.com/decagon/3a68de82-c874-4cd2-b639-17948748e212)：Agent 平台的数据、基础设施、Agent/人工协作安全。

### 8. Replit

- [Staff Software Engineer, Agent Platform](https://jobs.ashbyhq.com/replit/43bd4e63-22c3-4b80-abd2-67eaf2c89790)：Agent 与 UX 之间的平台层，覆盖流式对话、高吞吐后端、浏览器界面和 Linux 系统工程。
- [Software Engineer, Compute Platform](https://jobs.ashbyhq.com/replit/659a8e1e-69ba-44c0-a632-96665051a3e8)：给 Replit Agent 提供构建/部署应用的云资源、监控、扩缩容和成本治理。
- [Software Engineer, Developer Experience](https://jobs.ashbyhq.com/replit/d0e0dd7d-59d1-4de8-afbb-54aea680b51d)：代码库、build/test、内部 Agent tooling，并改善 Agent 默认技术栈和输出质量。
- [Product Engineer, Product Platform](https://jobs.ashbyhq.com/replit/fc946efb-f0f1-4f83-9ae1-055a11e7146b)：连接器、共享产品 primitives、后端/前端平台，以及让代码库更适合 coding agents。
- [Software Engineer, Mobile](https://jobs.ashbyhq.com/replit/8fbbe594-596a-4a4f-844b-dc00111e717f)：React Native/Swift/Kotlin，负责移动端 AI-first 创建和 Agent 产品体验；这是 Android 背景最直接的公开 Agent 岗位。
- [Head of Forward Deployed Engineering](https://jobs.ashbyhq.com/replit/67ff0a76-7fb9-44f9-8cd2-d7a435ad29bd)：负责企业 Agent 的客户集成、生产落地和交付团队。

### 9. LangChain / LangGraph、LangSmith

- [Python OSS Engineer](https://jobs.ashbyhq.com/langchain/74e5f9f4-e44a-4594-ba26-abdf71bf287d)：Agent 抽象、工具集成和 Python 开源生态。
- [JavaScript Engineer, Open Source](https://jobs.ashbyhq.com/langchain/05efa205-8560-43fd-bfcc-3f7697561cfb)：LangChain/LangGraph JS 侧的 Agent 框架与开发者体验。
- [Senior Backend Engineer, LangSmith Deployments](https://jobs.ashbyhq.com/langchain/cb61f821-d8c4-4ec5-940d-3fd83be63a5f)：长任务 durable execution runtime、可恢复 streaming 和 inter-agent protocol。
- [Senior Backend Software Engineer, AI Observability & Evals](https://jobs.ashbyhq.com/langchain/f07c1416-f126-4925-8606-5dd7c5a90f6f)：tracing、annotation、run rules、eval 和生产可靠性。
- [Product Manager, LangSmith](https://jobs.ashbyhq.com/langchain/27af5f96-b287-4bcc-8679-f96686dc7c8d)：Agent 评测、可观测性、部署和平台产品。
- [Deployed Engineer](https://jobs.ashbyhq.com/langchain/e773649c-4ea7-47c2-9987-74d525474e82)：与客户共同设计 Agent 架构并把原型变成可靠生产系统。

### 10. Browserbase

- [Software Engineer, Agent Platform](https://jobs.ashbyhq.com/browserbase/7724fbe3-6a27-4418-9705-2dcc40751a16)：浏览器 Agent 框架、开发者 API、benchmark、Playwright/Puppeteer/CDP 和开源开发者工具。
- [Software Engineer, Core Infrastructure](https://jobs.ashbyhq.com/browserbase/bcbf0fb9-2405-497b-bbc9-e09d8f7a4963)：大规模浏览器实例、分布式后端、K8s/Docker、多区域和 Firecracker。

### 11. E2B

- [Platform Engineer](https://jobs.ashbyhq.com/e2b/c8c15520-cfd9-4b04-a902-e60a098aa96c)：海量 Agent sandbox 调度、live migration、200ms 冷启动、Firecracker/eBPF/UFFD、内核级 observability。
- [SRE / Infrastructure Engineer](https://jobs.ashbyhq.com/e2b/f7d21cb4-8521-4b29-a21b-48bd8d308505)：Terraform/Kubernetes、多云、BYOC、自托管和 sandbox 生产运维。
- [Forward Deployed Engineer](https://jobs.ashbyhq.com/e2b/a9ddb7bc-9cc7-43d2-8e46-9c8de4666a04)：把安全、可扩展 sandbox 接入客户 Agent 架构。
- [Product Engineer - AI](https://jobs.ashbyhq.com/e2b/977d9b9b-f781-468a-8cf0-58bcd5e39975)：基于 E2B 构建 Agent 示例、模板和完整应用。
- [DevRel Engineer](https://jobs.ashbyhq.com/e2b/7dcdd500-b22f-4b81-9014-a8b2a7e0f56d)：Agent 框架集成、Cookbook、demo 和开发者生态。

### 12. 中国大陆的 Agent 应用/客户端岗位

国内岗位通常把 Agent 开发写成“AI 客户端、Agent App、AutoGLM、端侧智能体或大模型应用”，不一定直接写 `harness`。下面列出本轮可核验的代表岗位：

- [MiniMax：Agent Android 研发工程师（AI Agent / AI App）](https://vrfi1sk8a0.jobs.feishu.cn/index/position/7229256814943209765/detail)：AI Agent/AI App 研发和复杂系统设计；看重 Kotlin/Java、跨端、LLM/Agent 和工程判断，属于客户端 Agent 产品层。
- [DeepSeek：前端 / 客户端开发工程师](https://app.mokahr.com/social-recruitment/high-flyer/140576#/job/0a317cbb-df30-4770-b0d6-c51bf4e2133b)：负责 DeepSeek App 迭代、Agent 交互预研、体验和性能优化，属于移动 Agent UX/产品工程。
- [智谱 AI：安卓开发工程师（AutoGLM）](https://zhipu-ai.jobs.feishu.cn/index/position/7603572231981549875/detail)：AutoGLM、云手机 Agent 交互、系统能力抽象、Compose 状态架构和 AI Agent 端侧落地，是国内最接近 Agent 客户端基础能力的样本。

- [哔哩哔哩：资深 Android 开发工程师（AI）](https://jobs.bilibili.com/social/positions/28592)：要求 Agent 系统、大模型集成、工具调用、任务规划、Memory、RAG；职责包含 AI Agent 与通用 Agent 能力沉淀。这是国内样本中最接近 Agent 应用层基础能力的 Android 岗位。
- [腾讯：微信读书/输入法/秒剪-AI 应用客户端开发工程师](https://careers.tencent.com/jobdesc.html?postId=1927639956445069312)：更偏 Agent 产品客户端和端上 AI 体验，不等同于 runtime。
- [腾讯：微信-客户端开发工程师-AI 方向](https://careers.tencent.com/jobdesc.html?postId=2069315805996302336)：属于 AI 产品/客户端层，是否包含 Agent runtime 要以团队实际分工核实。

因此，在中国大陆检索时应扩大关键词到“Agent 系统、工具调用、任务规划、Memory、RAG、工作流编排、端侧 AI、AI 应用工程、AI Coding、智能体平台”，不能只搜 `harness`。国内公开职位目前更多集中在 Agent 应用和客户端层，底层 runtime/sandbox 的公开标题仍少。

## 五、对 Android / 客户端背景的现实匹配度

结合现有经历，不能把“11 年 Android”直接包装成“11 年 Agent”。但下面几条迁移路径有真实的能力复用。

| 路径 | 当前匹配 | 可复用经历 | 主要缺口 |
|---|---|---|---|
| Agent 客户端 / Product Engineer | **高** | 大型客户端、性能稳定性、复杂交互、产品与数据闭环 | React/TS、桌面/Web/CLI、Agent UX |
| Agent Evaluation / Quality | **中高** | SQL、指标、实验、监控、性能分析、问题归因 | Python、eval pipeline、scorer/judge、统计实验 |
| Agent Builder / FDE / Deployment | **中高** | 技术负责人、跨团队推进、复杂集成、客户/矩阵落地 | 英文客户沟通、后端/云、Agent workflow 实战 |
| Agent Runtime / Sandbox | **中** | Android Framework/Binder/JNI、插件、系统机制、性能 | Linux server、Go/Rust/Python、容器/VM、分布式系统 |
| Agent Reliability / Observability | **中** | 启动/卡顿/线程/稳定性、监控和疑难问题定位 | 服务端 SRE、trace/metrics/logs、容量和 on-call |
| Agent Security | **中低** | JNI、动态插件、能力校验和安全边界意识 | AppSec/InfraSec、威胁建模、IAM、sandbox 攻防 |
| 基础模型训练/研究 | **低且不在目标内** | 很少直接复用 | 数学、ML/RL、训练系统和研究履历 |

### 最值得优先看的岗位

1. **Replit Software Engineer, Mobile**：明确接受 Kotlin/Swift/React Native，直接做 Agent 移动体验，迁移成本最低。
2. **Cursor Client Infrastructure / Cognition Product Engineer**：客户端架构、性能稳定性、telemetry 和 AI-native IDE/产品，能力结构最接近。
3. **Cursor Agent Evaluation and Quality / OpenAI Data Scientist, Codex**：数据分析、指标建设和问题定位优势最容易形成区分度，但要补 Python 与 eval 工程。
4. **Cognition/Sierra/Decagon 的 Deployed Engineer、Agent Builder**：项目 owner、系统调试、跨团队落地能力高度相关；地域和英语要求是主要门槛。
5. **OpenAI Codex Enterprise / Instabase Agent Harness / E2B Platform**：长期最有技术复利，但不能只靠 Android 简历直接投，需要用 Linux + Python/Go/Rust + sandbox/durable workflow 项目证明转型。

## 六、招聘关键词与检索策略

不要只搜 `Agent Engineer`。更高召回率的关键词是：

```text
Agent Harness
Agent Runtime / Agent Platform / Agent Infrastructure
Core Agents / Agent Architecture / Agent Orchestration
Agent Evaluation / Evals Infrastructure / Agent Quality
Agent Security / Agent & Product Security
Sandbox / Execution Environment / Code Execution
Durable Execution / Stateful Workflow / Long-running Agent
Tools / MCP / Agent SDK / Integrations
AI Reliability / Agent Observability / LangSmith
Agent Builder / Deployed Engineer / Forward Deployed Engineer
AI Deployment Engineer / Applied AI Engineer
Agent Product Manager / Agent Experience Designer
Client Infrastructure / Agent UX / AI-native IDE / Mobile Agent
```

筛选 JD 时至少确认一项具体对象：`agent loop`、`tools`、`context/state/memory`、`sandbox/execution`、`eval`、`observability` 或 `agent workflow`。只有“熟悉大模型/使用 AI 编程工具”的普通客户端岗位，不应算作 Agent 开发岗位。

## 七、数据核验方法

- Ashby 公司招聘板：通过官方 `posting-api/job-board/{slug}` 读取标题、地点、职位 URL 和正文，再按职责对象人工筛选；本轮核验了 OpenAI、Cursor、Cognition、Sierra、Decagon、Replit、LangChain、Browserbase、E2B。
- Anthropic：通过官方 Greenhouse `boards-api.greenhouse.io/v1/boards/anthropic/jobs?content=true` 核验职位正文和投递 URL。
- Instabase：官方 Greenhouse 职位页仍有投递入口，并用 Index Ventures 镜像交叉核对发布日期/正文。
- 中国大陆：使用 MiniMax、DeepSeek、智谱 AI、哔哩哔哩和腾讯的官方招聘页/官方 ATS 页面；国内页面缺少统一发布日期字段时不臆测发布时间。
- 链接健康检查：报告内岗位链接在 2026-07-31 核验时均返回可访问的页面状态；职位随时可能关闭或更换 ID。

## 八、市场限制

- 这是 2026-07-31 的招聘横截面；岗位会关闭或更换 ID。
- 样本刻意选择 Agent 产品/基础设施公司，不能代表全部 AI 公司，也不代表中国大陆招聘市场。
- 大量职位集中在旧金山并要求线下办公；“技术匹配”不等于“当前可投”。
- `Agent Engineer`、`Applied AI Engineer`、`AI Systems Engineer` 没有统一行业定义，正文职责比标题重要。
- Evals、Agent Infrastructure、Applied AI 等岗位可能同时服务模型训练和 Agent 产品。本报告只纳入正文中有明确 Agent 运行、评测、工具、执行、客户端或交付职责的岗位。
