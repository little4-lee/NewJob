# 2026 年 6-8 月 AI Agent 岗位与面试问题调研

> 统计口径：2026-08-19。岗位以工作区已有的 2026-07-31 官方招聘页/ATS 样本为主，并补充明确发布日期在 2026-06-01 至 2026-07-31 的岗位；面试部分使用 2026-06-15、2026-07-13、2026-08-15 的公开面经/面试题整理。公开资料没有覆盖 8 月全部岗位，也不能代表所有公司或所有真实面试。

## 一、结论摘要

1. Agent 岗位要求已经从“会调模型 API”扩展为完整系统能力：编排、状态/记忆、工具协议、执行环境、评测、观测、安全、产品和客户交付。
2. 最稳定的能力簇是：分布式系统与异步并发、长任务状态机、上下文预算、工具调用/MCP、sandbox/权限、eval/trace，以及生产可靠性。
3. 岗位标题不能单独判断工作内容。`Agent Engineer` 可能是核心 runtime，也可能是客户交付；必须看 JD 是否出现 `loop/orchestration`、`state/memory`、`sandbox`、`eval`、`observability` 或 `workflow`。
4. 面试追问呈现明显梯度：定义和范式 -> 组件实现 -> 工具/RAG -> 系统设计 -> 可靠性、安全、评估和成本。高阶面试考的是“概率性组件失效时，系统如何仍然可控”。

## 二、岗位要求聚类

工作区样本覆盖 OpenAI、Anthropic、Cursor、Instabase、Cognition、Sierra、Decagon、Replit、LangChain、Browserbase、E2B，以及 MiniMax、DeepSeek、智谱、哔哩哔哩、腾讯等国内 Agent 客户端/应用岗位。岗位族合并了异地、语言和职级重复版本。

| 聚类 | JD 中反复出现的要求 | 代表岗位/公司 | 求职者需要证明什么 |
|---|---|---|---|
| 1. Agent loop / orchestration | planner、state machine、routing、tool 调度、多 Agent、失败恢复、模型选择 | Cursor Agent Harness；Instabase Agent Harness；Decagon Agent Orchestration；OpenAI Codex Core Agents | 能把 Demo loop 设计成可暂停、可恢复、可取消、可审计的运行时 |
| 2. Execution / sandbox | Linux、容器/K8s、Firecracker/gVisor/WASM、浏览器/代码执行、隔离、凭证 | Anthropic Agent Runtime；E2B Platform；Browserbase Core Infrastructure；Cognition Security | 能处理不可信代码、网络和 secret 边界，并解释冷启动、资源配额和逃逸风险 |
| 3. Context / state / memory | checkpoint、durable execution、上下文构建、压缩、长期/短期记忆、缓存 | OpenAI Codex；Anthropic Environments；Sierra Agent Architecture；LangSmith Deployments | 能说明状态持久化、上下文预算、恢复点和记忆污染治理 |
| 4. Tools / integrations / MCP | Function Calling、MCP、SDK/API、OAuth/IAM、webhook、工具版本和重试 | LangChain OSS；OpenAI API Agents；Instabase；Decagon | 能设计 schema、权限、幂等、并行调用和错误契约 |
| 5. Evals / quality | 数据集、offline replay、scorer/judge、回归、线上反馈、失败聚类、实验 | Cursor Evals；Anthropic Evals；OpenAI Evals；LangSmith Observability/Evals | 能把“模型看起来不错”变成可重复的指标、基线和回归门禁 |
| 6. Observability / reliability | trace、日志、SLO、P99、token/成本、容量、on-call、故障回放 | Cursor Core Services；Cognition SRE；LangSmith；OpenAI Codex | 能定位一次失败发生在哪一层，并把延迟、成本、成功率纳入设计 |
| 7. Security / guardrails | prompt injection、越权、secret、权限白名单、审批、sandbox、审计 | OpenAI Agent Security；Anthropic Safeguards Evals；Cursor Security；Decagon Platform Security | 能做威胁建模和分层防护，知道哪些动作必须人工确认 |
| 8. Agent data / personalization | 会话事件、反馈、实时/离线 ETL、Lakehouse、个性化、指标体系 | Sierra Agent Data Platform；OpenAI Data Scientist, Codex | 能把行为日志、反馈和产品指标连成质量闭环 |
| 9. Agent product / client UX | IDE/CLI/Web/桌面/移动端、流式交互、协作、telemetry、AI-first UX | Replit Mobile；Cursor Client Infrastructure；DeepSeek App；智谱 AutoGLM | 能把 Agent 的不确定性转化为可理解、可恢复的用户体验 |
| 10. Delivery / Builder / FDE | 客户流程建模、系统集成、部署、pilot、生产治理、采用率 | Sierra/Decagon/Cognition Deployed Engineer；OpenAI AI Deployment | 能把一次性 POC 沉淀成可复制工作流，并对结果负责 |
| 11. Product / design / strategy | SDK、Agent Studio、生命周期、业务流程、领域模型、体验评测 | Sierra PM/Designer/Strategist；Decagon PM/Strategy | 能定义成功标准、场景边界和跨团队路线，而不只是写 prompt |
| 12. 国内端侧/客户端 Agent | Android/Flutter/KMP、Compose、Framework/Binder、端侧 AI、语音/硬件集成 | MiniMax、DeepSeek、智谱 AutoGLM、讯飞、智元、大疆、普渡、哔哩哔哩 | Android 深度 + 跨端/系统能力 + Agent 交互落地；国内公开岗位较少直接使用 harness 标题 |

### 聚类后的共性要求

- **工程底座**：Python/Go/Rust/TypeScript/Java/Kotlin 中至少一门主力语言；异步、并发、队列、数据库、缓存、网络和 API 设计。
- **运行时思维**：状态机、幂等、重试/退避、超时、取消、背压、checkpoint、恢复和版本化事件。
- **模型应用能力**：上下文工程、Prompt/结构化输出、RAG、Function Calling、MCP、模型路由和成本延迟权衡。
- **质量与安全**：离线/线上 eval、trace、回归、幻觉/格式/安全输出校验、权限、审批和审计。
- **产品化与协作**：把 Agent 接入真实工作流，处理用户体验、客户集成、文档、反馈和跨团队交付。

### 时间范围内能核验的日期信号

- 科大讯飞“运营商-Android开发-合肥（J12954）”：2026-07-09。
- 普渡科技“Android 工程师（J12858）”：2026-07-21。
- Instabase “Software Engineer - Agent Harness”：官方/镜像页显示 2026-07-30。
- 现有样本中不少 Ashby、Greenhouse、飞书和 Moka 职位没有稳定发布日期字段，因此只作为 7 月 31 日横截面，不倒推发布日期；截至核验时没有可核验的 8 月新增岗位清单。

## 三、面试问题：从浅到深

### L1：概念与边界（能说清是什么）

- 什么是 Agent？它和普通 LLM Chat、Workflow、Tools 有什么区别？
- Agent 的基本组件是什么：规划、记忆、行动、工具、环境？
- CoT、ReAct、Plan-and-Execute、Reflection、ToT 有什么区别？
- Function Calling 是什么？MCP 解决什么问题？A2A 与 MCP 如何区分？
- RAG 解决什么问题？为什么不用微调替代？

### L2：单组件实现（能写出来）

- 手写 ReAct 的 Thought-Action-Observation 循环；工具失败、最大步数和死循环如何处理？
- 如何设计 Function Calling 的 JSON Schema、嵌套参数和并行调用？
- 手写一个 RAG pipeline：chunk、embedding、召回、rerank、生成和引用。
- 如何做 SSE/流式输出？异步工具返回时如何保持顺序和取消能力？
- 上下文窗口溢出时，滑动窗口、摘要、外置原始结果和 checkpoint 如何取舍？

### L3：应用方案（能做出可用 Agent）

- 设计一个客服 Agent：如何拆任务、路由专业 Agent、共享上下文、转人工和降级？
- 长短期记忆如何存储、检索、压缩和遗忘？如何避免错误记忆污染？
- 向量检索、关键词 BM25、混合检索和图检索怎么选？RAG 如何量化 Recall@K、MRR、Faithfulness、Relevance？
- 工具调用失败如何重试、降级、补偿和保证幂等？哪些工具需要审批？
- Single-Agent 什么时候比 Multi-Agent 更合适？如何动态切换和隔离上下文？

### L4：系统设计与生产化（能撑住规模）

- 设计一个多租户、可运行数小时/上百步、进程崩溃可恢复的 Agent Runtime。
- API Gateway、Run Manager、State Machine、Planner、Context Builder、Scheduler、Tool Gateway、Sandbox、Memory、Approval、Trace/Eval 如何拆分？
- 多用户并发、队列、租约、背压、限流、取消、重试和滚动升级如何处理？
- “模型说 done”为什么不等于任务完成？如何用测试、diff、业务状态和证据定义完成条件？
- 如何控制 token、延迟、模型路由和单位任务成本？

### L5：可靠性、安全与评估（能解释失败）

- Agent 调用失败怎么兜底？要区分调用层、推理层、模型层、消费层哪些失败？
- 幻觉、格式异常、越权/不安全输出分别在哪里拦截？规则、审核模型和人工审批如何组合？
- Prompt Injection、工具投毒、secret 泄露和 sandbox 逃逸如何威胁建模？
- 如何设计 Agent 的 trace、离线回放、线上指标、LLM-as-Judge 和回归门禁？
- 如何测试概率性系统：混沌测试、对抗样本、不可预测输出、长任务漂移和失败归因怎么做？

### L6：架构取舍与研究深度（高级岗位）

- 为什么某些场景要“手搓” Agent，而不是直接上 LangGraph/CrewAI/AutoGen？
- 什么时候选择模型路由、多个小模型、单个大模型或规则引擎？
- 记忆、缓存、压缩、检索和上下文隔离的边界如何定义？
- 如何把一次线上失败转化为数据集、评测用例、工具/提示词改进和可观测性告警？
- 在效果、可靠性、安全、延迟、成本和可解释性冲突时，如何做可量化决策？

## 四、公开面经样本与可信度

| 日期 | 来源 | 类型 | 可提取信号 |
|---|---|---|---|
| 2026-06-15 | [小林 coding：AI 大模型八股面试题](https://www.cnblogs.com/xiaolincoding/p/20534325) | 题目汇编，作者声称来自字节/阿里/腾讯等真实面经 | 明确把 Agent、RAG、工具调用列为应用岗三大专题；列出 16 道 Agent、20 道 RAG、16 道工具调用题 |
| 2026-07-13 | [ZiCode：Agent 面试详解（上）](https://zicode.com/blog/agent-interview-guide-part-1/) | 面试问题分析/架构化复盘 | 问题从 prompt/框架用法深入到 runtime、状态恢复、上下文预算、并发、权限、审批和可观测性 |
| 2026-08-15 | [霍格沃兹：Agent 调用失败，你怎么兜底](https://www.cnblogs.com/hogwarts/p/22497135) | 标明“2026 校招真实面试题”的单题复盘 | 真实题目聚焦 Agent 失败分层；高级回答要求调用、推理、模型、消费四层兜底，并用混沌测试验证 |

说明：6 月和 7 月材料包含整理者的归纳，不能等同于逐场录音；8 月材料是单篇公开复盘，样本量很小。它们适合识别考察方向，不适合计算严格题频。工作区目前没有用户个人的 6-8 月面试记录文件。

## 五、对 Android/客户端候选人的优先级

1. 先补 L1-L3：Agent loop、RAG、Function Calling/MCP、记忆、失败处理，并做一个可演示 MVP。
2. 用 Android 强项映射 L4：把 Binder/插件/进程/性能/稳定性经验翻译成状态机、执行隔离、trace、超时和恢复能力。
3. 再补 L5：Prompt Injection、权限/审批、离线 eval、线上回放、成本和延迟。
4. 目标岗位选择上，客户端背景优先看 Agent UX、Product Engineer、Client Infrastructure、Evaluation/Quality、FDE/Deployment；直接投 Runtime/Sandbox 前需用 Linux + Python/Go/Rust + 容器/分布式项目补证据。

## 六、来源与关联资料

- 工作区岗位样本：[agent-development-jobs-2026-07-31.md](../jd/agent-development-jobs-2026-07-31.md)、[agent-harness-non-model-jobs-2026-07-31.md](../jd/agent-harness-non-model-jobs-2026-07-31.md)。
- 日期明确的客户端岗位：[ai-robotics-android-postings-after-july-2026-07-31.md](../jd/ai-robotics-android-postings-after-july-2026-07-31.md)。
- 公开题目材料链接见上表；岗位代表链接保留在两份工作区岗位地图中，便于逐条复核 JD 正文。
