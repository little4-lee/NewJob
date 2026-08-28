# Agent Harness 开发：3 个月学习计划

> 目标日期：2026-08-15 起，连续 12 周  
> 建议投入：每周 12-15 小时（课程/阅读 4 小时，编码 7-9 小时，复盘 1-2 小时）  
> 主线技术栈：Python、FastAPI、PostgreSQL/Redis、Docker、MCP、OpenTelemetry；第 9 周后再补 Go，不同时学多套 Agent 框架

## 一、先定目标

3 个月后，不应把目标定成“会用 LangChain”。更合理的验收标准是：

1. 能解释一个 Agent run 从输入、规划、tool call、状态保存到结束/恢复的完整生命周期。
2. 能独立实现一个最小 Harness，而不是只调用框架的 `agent.run()`。
3. 能处理真实工程问题：超时、重试、取消、幂等、并发、权限、成本、日志和回归评测。
4. 能把项目部署到一台云主机或本地 Kubernetes，并用 trace/eval 证明改动没有明显回归。
5. 能阅读并拆解 `Agent Runtime`、`Agent Infrastructure`、`Agent Evaluation`、`Agent Security` 和 `FDE/Deployed Engineer` 类岗位 JD。

## 二、贯穿项目

建议做一个 **Device Workflow Agent Harness**，把你的 Android 背景变成优势，而不是另起炉灶做聊天机器人。

项目场景：用户用自然语言描述 Android 工程任务，例如“运行指定测试、收集 logcat、分析崩溃、生成修复建议并创建报告”。Agent 只能通过显式工具完成动作。

必须包含的能力：

- `Agent loop`：模型输出结构化 action，执行工具，回传 observation，直到完成、失败或需要人工批准。
- `Tool registry`：shell、ADB、HTTP、文件和报告工具；工具有 JSON Schema、超时、权限和版本。
- `State store`：保存 run、step、tool call、错误和 checkpoint，支持暂停后恢复。
- `Durable workflow`：重试、退避、幂等键、取消、最大步数和成本上限。
- `Sandbox`：Docker 中执行不可信命令；默认只读文件、无宿主机 Docker socket、限制网络和资源。
- `MCP`：把至少一个工具包装成 MCP server，并用 Inspector 调试。
- `Observability`：记录 trace/span、模型调用、工具调用、延迟、token/成本和最终结果。
- `Evals`：至少 30 个固定任务，包含工具选择、参数正确性、失败恢复、越权和最终报告质量。
- `Deployment`：FastAPI 服务、PostgreSQL/Redis、Docker Compose；最后给出一个 Kubernetes 部署说明。

最终仓库至少应有：架构图、README、威胁模型、运行截图、eval 报告、故障复盘和一段 5 分钟演示视频或 GIF。

## 三、12 周安排

| 周次 | 学习主题 | 具体内容 | 当周可验收产物 |
|---|---|---|---|
| 1 | Agent 基础与最小 loop | messages、tool schema、Thought/Action/Observation、function calling、停止条件；用 Python 不依赖 Agent 框架实现 loop | CLI 版单 Agent；支持 2 个工具、最大步数、结构化日志 |
| 2 | 工具系统与错误边界 | 参数校验、工具注册、超时、异常分类、重试与幂等；区分模型错误、工具错误、环境错误 | `Tool` 抽象和 5 个单测；失败时能返回可诊断错误 |
| 3 | MCP 与外部集成 | MCP 的 resource/tool/prompt、stdio 与 HTTP、schema、认证、Inspector；设计工具权限边界 | 一个 MCP server（建议 Android 测试/日志工具）和 Inspector 调试记录 |
| 4 | Orchestration 与状态 | 单 Agent、多 Agent、handoff、router、context window、session、checkpoint；比较手写 loop 和 LangGraph | `RunState`/`StepState` 数据模型；支持暂停、恢复和人工批准 |
| 5 | Execution runtime 与 sandbox | Docker、容器生命周期、挂载、网络、CPU/内存/时间限制；为什么不能把不可信代码直接放宿主机 | 沙箱执行器；成功、超时、OOM、越权访问各有测试 |
| 6 | Durable workflow 与可靠性 | 队列、worker、backoff、取消、重复投递、幂等、dead letter；画状态机和故障时序 | PostgreSQL/Redis 持久化；服务重启后可恢复未完成 run |
| 7 | Tracing 与 observability | OpenTelemetry、trace/span、结构化日志、关键指标；记录 model/tool/handoff/guardrail | Trace UI 或导出 JSON；能定位一次错误工具调用的完整链路 |
| 8 | Evals 与质量闭环 | 数据集、离线 replay、规则 grader、LLM judge、工具选择准确率、任务完成率、成本/延迟；建立回归门禁 | 30-50 个 eval case；基线报告；一次改动前后对比 |
| 9 | Security 与 guardrails | prompt injection、secret 泄露、SSRF、工具越权、沙箱逃逸、供应链；输入/输出/工具级 guardrail | 威胁模型、攻击用例和修复；至少 3 个安全测试自动化 |
| 10 | 性能与生产化 | 并发、限流、缓存、批量、模型路由、token/成本预算、SLO；学习 Go 的 HTTP/concurrency 基础 | 压测报告；p50/p95、并发上限、失败率和成本估算 |
| 11 | 部署与工程化 | Docker Compose 到 Kubernetes；配置/密钥、健康检查、滚动更新、监控告警；补齐 CI | 一键本地启动；云主机或本地 K8s 部署；CI 跑单测和 eval smoke |
| 12 | 作品收尾与岗位映射 | README、架构决策、故障复盘、性能/eval/security 结果；逐条对照岗位 JD；准备系统设计和项目问答 | 可投递 GitHub 项目；5 分钟演示；一页项目简历条目；10 个面试问题答案 |

## 四、每周固定节奏

- 周一：读课程/官方文档 60-90 分钟，写 5 条自己的结论。
- 周二至周四：每天 90-120 分钟实现功能，先写测试再写代码。
- 周五：跑故障和边界用例，记录一次真实失败。
- 周末：2-3 小时整理 README、指标和下一周计划；不要只看视频不提交代码。

每周至少保留一次 commit，commit message 说明“新增了什么行为”和“如何验证”。

## 五、课程与官方材料

### 主线推荐

| 材料 | 用法 | 适合周次 | 评价 |
|---|---|---|---|
| [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/unit0/introduction) | Unit 1 学 Agent 基础，Unit 2 对比 smolagents/LlamaIndex/LangGraph，Unit 3 做 Agentic RAG，Unit 4 完成项目；Bonus Unit 2 看 observability/evaluation | 1-4、7-8 | 免费，官方页面给出的节奏约每周 3-4 小时；适合作为概念和框架总览，但不能替代 runtime/安全工程 |
| [AI Agents in LangGraph](https://www.deeplearning.ai/short-courses/ai-agents-in-langgraph/) | 学 agent loop、工具、持久化、人工介入和 LangGraph 实现；只做其中与状态和编排有关的部分 | 4、6 | 短课，适合作为 LangGraph 快速上手；不应作为唯一主线。当前页面在自动抓取时遇到 Cloudflare challenge，实际访问需以登录后的页面为准 |
| [LangChain Academy - Introduction to LangGraph](https://academy.langchain.com/courses/intro-to-langgraph) | 用一个小项目理解 graph、state、节点、边和持久化 | 4、6 | 官方课程入口；当前自动抓取受 Cloudflare 限制，使用前先确认课程仍开放 |
| [MCP 官方：Build an MCP server](https://modelcontextprotocol.io/docs/2026-07-28/develop/build-server.md) | Python/TypeScript 构建 server，理解 resource/tool/prompt、stdio 日志和客户端连接 | 3 | 免费官方教程，和 Harness 的工具层直接相关 |
| [MCP Inspector CLI](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector/cli.md) | 用命令行列出/调用工具，做本地调试和 CI 检查 | 3、11 | 免费官方工具文档，适合把 MCP 从 demo 变成可测试组件 |
| [MCP Security Best Practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices.md) | confused deputy、OAuth、权限和代理服务器风险 | 9 | 免费官方安全材料；不是完整安全课，但应作为项目威胁模型依据 |

### 官方文档型材料，替代“只看课程”

- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)：按 Quickstart -> Agent definitions -> Running agents -> Orchestration -> Guardrails -> Results/state -> Observability 的顺序读。官方文档明确区分：Responses API 由应用自己管理 loop，Agents SDK 负责 agent loop、handoff、session、tracing 和可恢复审批；这正好对应第 1、4、6、7 周。
- [OpenAI Sandbox agents](https://developers.openai.com/api/docs/guides/agents/sandboxes)：第 5 周参考执行环境、文件、命令、包和快照等概念；不要把示例直接当生产隔离方案。
- [OpenAI Evaluate agent workflows](https://developers.openai.com/api/docs/guides/agent-evals)：第 7-8 周按 traces -> graders -> datasets -> eval runs 学习；官方建议先用 trace 定位问题，再用 dataset/eval run 做可重复回归。
- [Docker Get Started](https://docs.docker.com/get-started/)：第 5 周完成镜像、容器、网络、卷和 Compose 基础。
- [Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/)：第 11 周只学 Deployment、Service、ConfigMap/Secret、探针和滚动更新；不要在 3 个月内追求 Kubernetes 管理员水平。

### 可选补充

- [Full Stack LLM Bootcamp](https://fullstackdeeplearning.com/llm-bootcamp/)：免费、偏早期 LLM 应用工程；只看 testing、deployment、monitoring、UX，作为工程化补课，不作为 Agent 主线。
- [DeepLearning.AI - Evaluating AI Agents](https://www.deeplearning.ai/short-courses/evaluating-ai-agents/)：第 8 周可选；重点看 trace、grader、离线/在线评测。页面当前有 Cloudflare challenge，付费前先确认课程内容和访问权限。

## 六、课程取舍

### 应该学

- Hugging Face Agents Course：建立共同词汇和框架地图。
- LangGraph 或 OpenAI Agents SDK：选一个深入状态、编排和 tracing；另一个只做对照实现。
- MCP 官方教程和 Inspector：工具层是 Agent Harness 的高频工作对象。
- Docker、Kubernetes Basics、OpenTelemetry：补齐运行环境和生产工程。
- OpenAI Agent Evals 或 DeepLearning.AI Evals：建立可重复质量验证。

### 不应作为主线

- 只教 prompt template、RAG demo、聊天机器人 UI 的短课。
- 同时深入 LangChain、LangGraph、CrewAI、AutoGen、LlamaIndex 五套框架。
- 先学模型预训练、LoRA、RLHF；这与目标岗位的主要职责不一致。
- 购买昂贵 bootcamp 但不交付一个可运行项目。课程证书本身不能证明 runtime、sandbox 或 eval 能力。

## 七、3 个月后的能力分层

| 目标岗位 | 3 个月后合理程度 | 还缺什么 |
|---|---|---|
| Agent 应用/产品工程、Agent Builder、FDE | 可以投初级/中级转型岗位 | 客户需求拆解、领域工作流、上线案例 |
| Agent Evals、Observability、Developer Platform | 可以投相邻岗位 | 数据管道、指标设计、线上系统经验 |
| Agent Runtime、Sandbox、Platform Engineer | 可以做作品证明，但未必达到资深岗位 | Linux/容器深入、分布式系统、并发和大规模生产经验 |
| Agent Security | 只能作为入门准备 | AppSec/InfraSec、威胁建模、漏洞复现和安全工程经历 |
| 基础模型预训练、后训练、纯模型研究 | 不在本计划目标内 | 需要另一套数学、训练系统和研究计划 |

## 八、最终验收清单

- [ ] 能不依赖框架写出可测试的 tool-calling loop。
- [ ] 能画出 run/step/checkpoint 的状态机，并解释崩溃后如何恢复。
- [ ] 能让不可信命令在受限 Docker 环境运行，并证明限制生效。
- [ ] 能用 MCP Inspector 调试一个工具，并说明认证和权限边界。
- [ ] 能从 trace 找到一次失败的根因，而不是只看最终文本。
- [ ] 有 30-50 个 eval case、基线分数和回归结果。
- [ ] 有一次压测和一次安全测试报告。
- [ ] 能用 5 分钟讲清楚项目取舍、失败案例和下一步改进。

## 九、现实判断

以 Android 背景转 Agent Harness，3 个月可以建立可信的工程样本，但不能把自己包装成“资深 Agent Runtime 工程师”。更现实的投递顺序是：

1. Agent 客户端/产品工程、AI 应用客户端、Agent Builder/FDE。
2. Agent Evals、Developer Platform、Observability、部署工程。
3. Agent Runtime、Sandbox、底层 Platform Engineer。

如果每周只能投入 6-8 小时，应把第 9-11 周的安全、性能、部署压缩成阅读和小实验，不能声称已经具备生产级平台能力。
