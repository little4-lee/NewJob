# 2026 年 7 月 1 日后大厂 Agent 开发岗位调研

调研日期：2026-08-08（北京时间）

## 先说结论

1. 在可公开核验、职位标题明确属于 Agent/智能体开发、且官网显示的发布或更新时间晚于 2026-07-01 的样本中，共找到 **153 条岗位记录**：社招 87 条、校招 66 条。这里统计的是职位记录，不是实际 HC。
2. 社招需求已经从“LLM 应用开发”分化为四条路线：Agent 应用/全栈、Runtime/Harness/Infra、评测与数据、模型后训练与 Agentic RL。
3. 客户端工程师最现实的切入点不是纯算法研究，而是 **Agent 应用/全栈、端侧 Agent、GUI Agent、Human-in-the-loop、Harness/评测工具**。这些方向可以复用客户端的交互、状态机、异步任务、网络、性能、稳定性和端侧安全经验。
4. 未来三年最耐久的核心竞争力不是 Prompt Engineering，而是：**把概率性的模型能力做成可度量、可恢复、可观测、可治理的生产系统**。更具体地说，是“评测驱动的 Agent 系统工程能力”。

## 统计口径与限制

- “7 月 1 日之后”按 `2026-07-02 00:00` 至 `2026-08-08` 计算，7 月 1 日当天不计。
- 纳入职位标题中明确包含 `Agent`、`Agentic`、`智能体`，并且属于研发、工程、算法、测试/评测或技术类别的记录。
- 排除产品经理、运营、销售和纯业务岗位，即便 JD 中提到 Agent。
- 腾讯、美团等官网展示的是“更新日期”；阿里、京东、快手、OPPO、百度展示“发布/更新日期”。因此严格说，这是“7 月 1 日后发布或更新、且当前仍公开在招”的岗位，不等同于净新增 HC。
- 同一岗位多城市但只有一个职位记录时计 1 条；官网拆成多个职位记录时分别计数。
- “所有大厂”没有客观封闭集合，且部分官网不展示日期或阻止公开访问。本报告覆盖国内头部互联网、AI 和手机厂商中可公开核验的重点样本，不把无法核验的记录硬凑进总数。

## 岗位数量总览

| 公司 | 招聘类型 | 严格计数 | 官网时间字段 | 主要岗位方向 |
|---|---:|---:|---|---|
| 阿里巴巴 | 2027 届校招 | 64 | 2026-07-30 至 2026-08-06 | Agent Infra、Runtime/OS、训练/数据/评测、Agentic RL、应用研发 |
| 腾讯 | 社招 | 43 | 2026-07-08 至 2026-08-06 | 元宝/微信/企业微信、Agent Runtime、Harness、评测 Infra、全栈 |
| 美团 | 社招 | 23 | 2026-07-02 至 2026-08-07 | CatPaw/CatClaw、Harness、商业智能体、应用/全栈、算法评测 |
| 京东 | 社招 | 10 | 2026-07-03 至 2026-08-03 | 企业 Agent、AI Infra、平台 Runtime、金融/安全/机器人 Agent |
| 快手 | 社招 | 10 | 2026-07-02 至 2026-07-30 | Data Agent、Context Engineering、AgentOps、Coding/创作 Agent |
| OPPO | 2027 届校招 | 2 | 2026-07-15 | Coding/测试 Agent、系统级 AI Agent |
| 百度 | 社招 | 1 | 2026-07-21 | 商业智能体基础架构、多智能体与稳定性 |
| **合计** |  | **153** |  | **社招 87，校招 66** |

### 当前在招但无法按日期纳入严格计数

这些数字只说明官网当前搜索规模，**不能与上面的 153 相加**：

| 公司 | 官网搜索结果 | 日期问题 | 代表岗位 |
|---|---:|---|---|
| 字节跳动 | `Agent` 关键词 1,933 条 | 列表和详情不展示发布时间，且关键词会匹配 JD 正文 | Agent 技术研发、Agent Harness、Agent 架构、AI Testing、评测 |
| 小米 | `Agent` 关键词 70 条 | 详情不展示发布时间 | Agent 平台架构师、全栈、评测、Harness、汽车/OS Agent |
| vivo | `Agent` 关键词 43 条 | 社招页不展示发布时间 | 手机 Agent、搜索问答、Agent 算法、AIOS |
| 华为 | 未给严格数字 | 官方职位入口在本次访问中不可公开读取，第三方日期不纳入官方计数 | AI Infra、AI 应用、Agent 人才专项 |

## 代表性职位与 JD 摘要

### 阿里巴巴

**Agent Infra 工程师**：建设 Agent 全生命周期基础设施，包括沙箱执行、容器编排、任务调度、状态管理、委托身份认证、检查点恢复、知识检索、SDK/API、CLI/Skills、LLMOps/AgentOps 和可观测性。

技能要求非常完整：OS/网络/数据库，Go/Python/Java/Rust/TypeScript 至少一门，微服务/MQ/缓存，K8s/Serverless，Docker/gVisor，LangGraph/ADK/LangChain/AutoGen/MetaGPT，RAG/Tool/Skills，以及 CI、链路追踪和多租户隔离。

**AI Agent 优化工程师（训练/数据/评测）**：业务建模、上下文工程、训练数据、自动化评测、后训练、合成数据和数据飞轮、Reward/RL 环境、多模态应用。

技能要求包括 Transformer/LLM、Agentic RL、MCP/Skills/Memory/RAG、Python/PyTorch、Megatron-LM/vLLM/DeepSpeed、Synthetic Data、Trajectory、LLM-as-a-Judge，以及根据评测结果定位问题的能力。

### 腾讯

43 条社招里，岗位已经形成明显的技术层次：

- 元宝 Agent 架构：Runtime、Tool/Memory/Context、多 Agent、Human-in-the-loop。
- 混元 Harness：Tracing/Observability、自动化 Eval、A/B Test、Regression Detection、Debugging、数据管道。
- 微信/企业微信：端侧或服务端 Agent 引擎、任务调度、工具调用、上下文、多轮状态机、亿级高并发。
- 应用工程：Planning、长期记忆、多 Agent、RAG、Durable Execution、沙箱、Skills/MCP、推理和微调。
- 评测/训练：Benchmark 平台、沙盒环境、后训练数据、SFT/RM/RLHF/RLAIF、RL 框架。

### 美团

23 条社招集中在以下方向：

- CatPaw SDK/CLI、Skill/Plugin 和开发者体验。
- 基于 OpenClaw 的 CatClaw 多智能体集群：运行时、路由调度、会话和记忆。
- Agent Harness：System Prompt、Tools、Skills、Context、Agent Loop、任务状态、异常恢复。
- 生活服务和商业智能：微信生态、经营分析、营销投放、商品供给、客服、履约。
- 评测：LongCat 基座 Agent 评测、自动回归和 Bad Case 归因。

### 京东

京东的 10 条严格社招样本提供了最明确的社招门槛：

- 常见要求是 3 年以上后端或 NLP/LLM 应用经验，并至少有一个从 0 到 1 的生产项目。
- 后端栈以 Python/Java/Go 为主；平台岗位强调分布式、微服务、RPC/MQ/网关、流式传输、缓存、熔断和可观测性。
- Agent 栈强调 Agent Loop、Tool Calling/MCP、四层记忆、多 Agent、Graph RAG、LangChain/LangGraph/LlamaIndex/AutoGen/CrewAI。
- 评测要求包括 Golden Dataset、自动化评测、人评、A/B Test、轨迹分析和发布回归。
- 高阶岗位要求能判断 Prompt、RAG、Fine-tune 的适用边界，而不是只会调用框架。

### 快手、OPPO、百度

- 快手：Data Agent、上下文工程、AgentOps、Coding/Agent 算法、智能创作和 Agent 评测。
- OPPO：Coding/测试 Agent、MCP/CLI 工具链、Skills、上下文注入、平台前后端、人机协同界面、Trace 与自动化评测；另一岗位强调系统级 Agent 和高并发/高可用服务端。
- 百度：可公开索引到的社招职位是商业智能体基础架构，涉及多智能体协同和系统稳定性；百度 2027 届校招也首次明确上新 AI Agent 开发方向，但官网列表无法稳定读取，未计入数量。

### 日期不可见但值得参考的 JD

- **字节跳动 Agent 技术研发工程师**：要求 Python/Golang/Rust/Java 至少一门；理解 Tool Calling、上下文管理、长程执行和 Agent 自进化；熟悉云原生、分布式系统、任务调度、可观测性、资源隔离和网络访问控制。Agent Harness 岗还直接要求 RAG、自动化 Eval、版本回归、A/B、Trace、链路回放和故障恢复。
- **小米 AI Agent 工程师**：要求 3 年以上后端、1 年以上 Agent 开发，Python/Go/TypeScript 至少一门；必须有从 0 到 1 的生产落地，熟悉多 Agent、Function Calling、RAG、工具调用，并能判断 Prompt/RAG/Fine-tune 的边界。小米当前还单列了平台架构、全栈、评测、Harness 和汽车/OS Agent。
- **vivo AI Agent 大模型算法专家**：围绕 Agent Phone，要求 Planner-Executor、多步推理、MCP 与移动端系统 API/第三方应用/个性化记忆的集成，以及 DPO/GRPO、Reward、GUI Agent、端云协同和 Agent Harness。它说明手机厂的 Agent 岗正在同时需要 OS/客户端理解与模型能力。

## 技能要求的共性

对腾讯 43 条、美团 23 条、京东 10 条，共 76 条严格社招样本的标题和可见 JD 做关键词统计。腾讯、美团列表主要展示职责而非完整任职要求，因此这些比例是保守值，不是精确市场占比。

| 能力主题 | 提及岗位数 | 占 76 条样本 |
|---|---:|---:|
| 业务场景与生产落地 | 62 | 82% |
| Tools / MCP / Skills | 45 | 59% |
| 多智能体与协作 | 30 | 39% |
| 分布式、高可用、稳定性 | 28 | 37% |
| 评测 / Eval / A/B / 回归 | 27 | 36% |
| 上下文工程 | 25 | 33% |
| Memory | 23 | 30% |
| Tracing / 日志 / 可观测性 | 20 | 26% |
| Runtime / Harness / 执行引擎 | 18 | 24% |
| RAG / 检索 / 向量库 | 16 | 21% |
| 安全 / 沙箱 / 隔离 / 权限 | 16 | 21% |
| 后训练 / RL / SFT / Reward | 15 | 20% |

结论很清楚：企业需要的不是“会写 Prompt 的人”，而是能把工具、上下文、状态、评测和稳定性串成闭环的工程师。

## 客户端工程师如何转 Agent 岗

### 你已经有的优势

- 交互和任务体验：流式输出、中断、确认、接管、撤销、失败恢复、多模态呈现。
- 状态与并发：状态机、异步任务、生命周期、网络重试、缓存、一致性。
- 稳定性：Crash/ANR、性能、日志、埋点、灰度、回滚和版本兼容。
- 端侧能力：OS API、权限、隐私、沙箱、文件/相机/定位等工具接入。
- 产品感：能判断模型输出何时需要让用户确认，以及怎样把“不确定”做成可理解的交互。

这些能力与当前 JD 里的 Human-in-the-loop、Durable Execution、GUI Agent、端侧 Agent、Trace、沙箱、工具调用高度重合。

### 必须补齐的能力

1. **Python/Go 后端**：建议 Python + FastAPI 起步，再补 Go/Java 中的一门；掌握异步、队列、缓存、数据库、RPC、容器和基本分布式设计。
2. **LLM 基础**：Token/Context、推理参数、Embedding、RAG、Structured Output、Function Calling、模型路由、缓存、成本和延迟。
3. **Agent Runtime**：状态图/状态机、Planner/Executor、Tool Contract、MCP/Skills、Memory、Checkpoint、Retry、Idempotency、Interrupt/Resume。
4. **评测工程**：任务完成率、工具调用成功率、轨迹质量、延迟/成本、Golden Dataset、LLM-as-a-Judge、人评、回归和在线 A/B。
5. **可观测与安全**：Trace/Metric/Log、Bad Case 分类、Prompt Injection、权限边界、沙箱、PII 和审计。
6. **算法基础（按目标选修）**：如果投 Agent 应用/平台，理解 Transformer、SFT、RLHF/DPO/GRPO 的作用即可；如果投后训练算法岗，则需要 PyTorch、分布式训练、数据合成、Reward 和论文复现能力。

### 最适合你的目标岗位顺序

1. Agent 应用/全栈工程师、端侧/GUI Agent 工程师。
2. Agent Harness、评测平台、AgentOps、研发效能/Coding Agent。
3. Agent Runtime/Infra 工程师。
4. Agent 算法与后训练工程师。

前两类能最大化复用客户端经验；纯 Agentic RL/后训练岗的转换成本最高，不建议作为第一站。

## 建议做的作品项目

做一个“生产级端云协同 Agent”，题材可以是手机任务助手、研发效能 Agent 或 GUI Testing Agent，至少包含：

- iOS/Android/桌面客户端，支持流式响应、任务进度、确认/接管/取消和失败恢复。
- 后端 Agent Runtime，使用显式状态图而非一条无限 ReAct Loop。
- 8-12 个真实工具，通过 MCP 或清晰的 Tool Schema 接入；高风险工具必须二次确认。
- Checkpoint、幂等、超时、重试、降级、任务恢复和并发控制。
- 短期/长期 Memory 与 RAG，但有明确的写入、检索和淘汰策略。
- 至少 100 条 Golden Tasks，自动统计任务完成率、工具成功率、轨迹长度、P95 延迟和单任务成本。
- Trace 回放、Bad Case 分类、Prompt Injection/越权测试和版本回归。
- README 直接展示指标变化，例如“任务成功率 61% -> 83%，P95 12.4s -> 7.8s，成本下降 28%”。

这个项目比“做一个聊天机器人 Demo”更接近阿里 Agent Infra、腾讯 Harness、OPPO Coding Agent 和京东企业 Agent 的真实 JD。

## 6-12 个月转型路线

### 0-2 个月：补底座

- Python/FastAPI、异步、SQL/Redis、Docker、队列和基本分布式系统。
- 手写 Function Calling、RAG 和一个小型状态图 Agent，不依赖框架魔法。
- 学会读模型 API 的 Token、Latency、Rate Limit 和错误分布。

### 2-4 个月：做生产化 Agent

- 完成上述端云项目第一版。
- 加入 MCP/Skills、Memory、Checkpoint、Human-in-the-loop、Trace 和 Eval。
- 用 LangGraph/自研状态机各做一版，理解框架抽象的边界。

### 4-6 个月：建立证据

- 将 Eval 集扩展到 100-300 条任务，做公开的失败分类和版本对比。
- 给 LangGraph、OpenAI Agents SDK、MCP SDK、OpenTelemetry 或评测框架贡献一个真实 PR。
- 写 2-3 篇技术文章：Runtime 设计、Eval 方法、端侧 Agent 安全/交互。

### 6-12 个月：按岗位定向

- 应用/全栈岗：加强业务建模、前后端交付和效果指标。
- Harness/Infra 岗：加强 K8s、队列、沙箱、可观测性、多租户和长任务恢复。
- 算法岗：补 PyTorch、SFT/DPO/GRPO、Trajectory/Synthetic Data 和 Benchmark 复现。

## 三年内最核心的竞争力

一句话答案：**评测驱动的 Agent 系统工程能力**。

它包含四个不可分割的部分：

1. 把业务目标变成可重复的任务集、指标和验收标准。
2. 设计 Runtime、Context、Tools、Memory、Planner、Checkpoint 和 Human-in-the-loop。
3. 用 Trace、Eval、Bad Case 和线上反馈形成数据飞轮，而不是凭感觉调 Prompt。
4. 在延迟、成本、安全、权限、稳定性和业务收益之间做工程取舍。

模型、框架和协议会变；三年后 LangChain、OpenClaw 或某个模型未必仍是主流。但“如何定义成功、如何定位失败、如何让任务可恢复、如何把反馈转成下一轮改进”不会过时。这也是阿里、腾讯、美团、京东、小米最新 JD 重复出现 Eval、Harness、Context、Trace、Runtime 和 Data Flywheel 的原因。

## 官方来源

- [阿里巴巴 2027 届校招 Agent 搜索](https://campus-talent.alibaba.com/campus/position?batchId=100000760001&lang=zh&search=Agent)
- [阿里 Agent Infra 工程师](https://campus-talent.alibaba.com/campus/position/199907640058?deptCodes=&lang=zh)
- [阿里 AI Agent 优化工程师](https://campus-talent.alibaba.com/campus/position/199907720043?deptCodes=&lang=zh)
- [腾讯社会招聘 Agent 搜索](https://careers.tencent.com/search.html?index=1&keyword=Agent)
- [美团社会招聘 Agent 搜索](https://zhaopin.meituan.com/web/social?keyword=Agent&pageNo=1)
- [京东社会招聘](https://zhaopin.jd.com/web/job_info_list/3?isHunterFlag=false)（站内搜索 Agent）
- [快手社会招聘 Agent 搜索](https://zhaopin.kuaishou.cn/recruit/e/#/official/social/?workLocationCode=domestic&name=Agent&pageNum=1)
- [OPPO 2027 届校招](https://careers.oppo.com/university/oppo/campus/post?shareId=18004)（站内搜索 Agent）
- [百度智能体研发工程师 J84599](https://talent.baidu.com/jobs/detail/SOCIAL/f5c06e32-856c-4cae-81e2-8d09669ae78d)
- [字节跳动社会招聘 Agent 搜索](https://jobs.bytedance.com/experienced/position?keywords=Agent)
- [小米社会招聘 Agent 搜索](https://xiaomi.jobs.f.mioffice.cn/index/position?keywords=Agent)
- [vivo 社会招聘 Agent 搜索](https://hr.vivo.com/jobs?_kw=Agent)
