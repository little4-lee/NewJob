# 2026 年 7 月 1 日后客户端 Agent / 客户端 AI 岗位调研

调研日期：2026-08-08（北京时间）

## 结论摘要

1. 按“官网可核验、发布时间或更新时间晚于 2026-07-01、工作内容直接涉及客户端/桌面端/操作系统/端侧推理，或与客户端研发效能强相关”的口径，共找到 **17 条严格样本**：腾讯 10 条、阿里巴巴 4 条、OPPO 3 条。统计的是职位记录，不是实际 HC。
2. 客户端 Agent 已经不是“聊天 UI + 模型 API”。最新 JD 的核心工作是：**Agent Runtime、端侧工具与系统 API、端云状态同步、流式与可打断交互、端侧推理、权限与沙箱、Trace/Eval、失败恢复**。
3. 对已有 Android/iOS/桌面经验的工程师，最现实的目标依次是：
   - 客户端 Agent / AI 原生应用工程师；
   - Agent Runtime、端云协同、桌面/OS Agent；
   - 客户端研发效能 Agent、GUI/测试 Agent；
   - 端侧模型与 Agentic RL 算法岗。
4. 当前与客户端工程师背景最贴近的在招画像，来自字节的“抖音客户端 AI Agent”“豆包手机助手 Android”、腾讯的“WorkBuddy 桌面应用”“企业微信端侧 Agent”、小米的“移动端 AI 性能/端云调度”和 vivo 的“系统 AI 软件架构”。
5. 三年内最有复利的能力是：**把不确定的模型输出变成端上可执行、可中断、可恢复、可评测、权限可控的任务闭环**。Prompt 只是其中很小的一层。

## 统计口径

- “7 月 1 日之后”按 `2026-07-02 00:00` 至 `2026-08-08` 计算，7 月 1 日当天不计。
- 腾讯官网显示“更新于”，阿里显示“更新于”，OPPO 显示“发布”。因此严格样本实际含义是：在时间窗内发布或更新、且调研时仍公开在招。
- 同一职位由官网拆成不同城市记录时分别计数，例如 WorkBuddy 深圳、武汉各计 1 条。
- 纳入至少满足一项的岗位：Android/iOS/桌面客户端、OS/Agent Phone、端侧推理与端云协同、GUI/Computer Use、AI 原生多端交互、客户端研发效能 Agent。
- 排除纯后端、纯模型研究和普通客户端岗位，即使 JD 泛泛提到 AI；但单独标记与客户端转型高度相关的算法、Harness 和研发效能岗位。
- OPPO“应用工程师”是一个包含多个方向的综合职位，其中方向九至十一明确是大模型客户端、小布建议端侧架构和小布记忆。它按官网职位记录计 1 条，不代表 3 个 HC。
- 字节跳动、小米、vivo 的社招详情不展示发布日期，不能计入严格时间窗；放在“当前在招但日期不可核验”章节。
- “所有大厂”没有封闭定义，且官网搜索能力、日期展示规则不同。本报告覆盖本轮能从官方招聘站稳定核验的重点互联网与手机厂商，不使用第三方转载日期补数。

## 严格时间窗岗位数量

| 公司 | 严格样本 | 招聘类型 | 主要客户端形态 | 时间范围 |
|---|---:|---|---|---|
| 腾讯 | 10 | 社招 | Android/iOS、Windows/macOS/Linux、Electron、跨端、UE 客户端 | 2026-07-08 至 2026-08-06 |
| 阿里巴巴 | 4 | 2027 届校招/阿里星 | AI PC、云电脑、云手机、实时语音/多模态终端、C 端 Agent | 2026-07-30 |
| OPPO | 3 | 2027 届校招 | ColorOS、系统级 Agent、大模型客户端、研发效能 Agent | 2026-07-15 |
| **合计** | **17** |  |  |  |

按技术形态拆分：AI 原生应用/桌面/跨端 9 条，OS/端侧推理/端云协同 4 条，客户端研发效能/Harness 3 条，C 端 Agent 算法 1 条。

## 17 条岗位清单

### 腾讯：10 条

| 职位 | 日期 / 地点 / 门槛 | 客户端形态 | JD 重点与技能信号 |
|---|---|---|---|
| 智能体-桌面应用开发工程师-CodeBuddy/WorkBuddy | 08-06，北京，5 年以上 | Electron、Windows/macOS/Linux/信创 | 桌面基础架构、进程/内存/冷启动、主渲染进程通信、崩溃与卡顿监控、文件系统、权限沙箱；为 Agent 调度、本地文件操作和沙箱执行提供运行环境 |
| 企业微信-AI Agent 引擎核心开发工程师 | 07-30，成都，5 年以上 | 企业微信客户端、端侧 Runtime | Agent 调度、工具调用、上下文、多轮状态机、端侧推理加速、端云协同、Computer/Browser Use、端后台交互协议 |
| 在研 UE5 射击游戏-客户端开发 | 07-29，深圳，5 年以上 | UE5 客户端、研发 Harness | 客户端系统/性能/稳定性，同时建设 Skills、Memory、CLI/MCP 等 AI Harness |
| 腾讯视频-AI 原生全栈工程师 | 07-21，北京，2 年以上 | Web、桌面、移动全端 | Agent Loop、规划、工具决策、错误恢复、子 Agent、生成式 UI、端侧 AI、Skills 与 Harness Engineering |
| 微信读书/输入法/秒剪-AI 应用客户端开发工程师 | 07-17，广州，1 年以上 | iOS/Android | 端侧 AI 推理、端云协同、核心模块开发、性能/稳定性、质量工具 |
| 元宝-桌面端开发工程师 | 07-13，深圳，3 年以上 | Windows/macOS | 元宝桌面客户端、跨平台逻辑、基础设施和流程工具；JD 更偏客户端底座，Agent 专项能力需在面试中确认 |
| 微信-客户端开发工程师-AI 方向 | 07-13，广州，经验不限 | 微信跨平台客户端 | 微信 AI 小微业务、跨平台基础设施、质量监控和性能优化 |
| 腾讯游戏-UE 引擎高级 Agent 开发工程师 | 07-09，杭州，5 年以上 | UE/C++、研发 Agent | 需求拆解、工具调用、验证/失败修复/回滚，LLM 与 UE 代码/蓝图/资产/日志桥接，质量门禁，多 Agent 编排和审计 |
| 智能体-全栈开发工程师-WorkBuddy | 07-08，深圳，5 年以上 | 桌面与多端 | LLM 流式渲染、Agent 编排、Human-in-the-loop 确认/接管、多模态渲染、跨端共享逻辑、微服务与可观测性 |
| 智能体-全栈开发工程师-WorkBuddy | 07-08，武汉，5 年以上 | 桌面与多端 | 与深圳记录职责相同，官网按城市拆成独立记录 |

腾讯样本给出的信号最适合客户端工程师：它不要求所有人先转模型算法，而是直接需要 Electron/移动端/UE、性能稳定性、跨端基础设施和 OS 集成，再在上面叠加 Runtime、Tools、Memory、Human-in-the-loop 与 Eval。

### 阿里巴巴：4 条

| 职位 | 日期 / 地点 | 客户端形态 | 主要要求 | 转型难度 |
|---|---|---|---|---:|
| 阿里云终端智能计算 Agentic 算法-阿里星/A Star | 07-30，上海 | AI PC、云电脑、云手机、Computer/Browser/Mobile Use | Transformer、微调、量化/蒸馏、RL/模仿学习、轨迹优化、PyTorch/TensorFlow、端侧推理和端云调度；博士优先，强论文/科研门槛 | 很高 |
| 端云多模态智能体推理&调度-阿里星/A Star | 07-30，北京/杭州 | 办公 PC、政企端云推理 | Python/C++/PyTorch；vLLM、llama.cpp、TensorRT、ONNX Runtime、OpenVINO；量化、多模态、OCR/Layout、CPU/NPU 加速和敏感数据本地推理 | 高 |
| 面向大模型的实时交互式 AI Agent 系统架构研究-阿里星/A Star | 07-30，北京/杭州 | 语音助手、车载、IoT、多模态终端 | Python/C++/Go/Java；OS、网络、并发、分布式、事件驱动；流式 ASR/LLM/TTS、打断、Turn-taking、状态管理、RTC/WebRTC、低延迟 | 中高 |
| 淘宝闪购 C 端 Agent 研究与实践-阿里星 | 07-30，上海 | C 端即时零售 Agent | Python/C++、PyTorch/TensorFlow、LLM/VLM、Agent 规划/工具/多 Agent、RL/MARL、TensorRT/vLLM、A/B；硕博及论文/科研倾向 | 很高 |

阿里这 4 条中，第三条“实时交互式 Agent 系统架构”最适合有音视频、网络、并发、状态机经验的客户端工程师；其余三条更接近端侧算法研究岗，不应与普通客户端 AI 应用开发混为一类。

### OPPO：3 条

| 职位 | 日期 / 地点 | 客户端关联 | JD 重点 |
|---|---|---|---|
| AI Agent 研发工程师（研发效能方向） | 07-15，深圳 | 客户端研发效能/人机协同工具 | Coding/测试 Agent、任务规划、多 Agent、MCP/CLI、Skills、上下文注入、平台前后端、人机协同界面、Trace 和自动回归评测 |
| AI 工程师（AI Agent 方向） | 07-15，成都/深圳 | 系统级 Agent | 系统级 AI Agent 产品研发落地，同时建设高并发、高性能、高可用服务端；适合端云一体方向 |
| 应用工程师 | 07-15，成都/深圳 | ColorOS/独立 App/IoT | 方向九：大模型应用客户端架构；方向十：小布建议与端侧架构；方向十一：小布记忆应用。该职位是综合岗位池，投递时要明确匹配方向 |

## 当前在招但日期不可核验

以下职位官网当前可见，但详情页不展示发布日期，**不能与 17 条严格样本相加**。它们对判断未来岗位形态反而很有价值。

### 字节跳动

以“豆包 手机 助手 Agent”检索，官网命中 23 条，但会混入产品、算法、测试和后端。与客户端工程师最相关的代表岗位如下：

| 职位 | 客户端形态 | 明确要求 |
|---|---|---|
| 资深 AI Agent 研发工程师-抖音研发 | Android/iOS/Web 客户端 Agent Infra | 3 年以上；至少熟悉一种客户端栈；上下文、任务拆解、工具调用、执行控制、结果验证；Runtime/Workflow/Evaluation；D2C/UX Agent、Issue Diagnosis、Bugfix、CI/CD 为加分项 |
| Android 开发工程师-豆包手机助手 | Android、Agent Phone | Java/Kotlin、Android SDK/Framework、应用架构、模型输入输出与端上集成、启动/内存/电量/网络/存储优化、端到端评测环境 |
| 桌面端 Agent Doctor 研发工程师/专家-飞书 | Windows/macOS、OS Agent 安全 | 3 年以上桌面端、C/C++、Windows/macOS 系统原理和诊断工具、Objective-C/Swift；通过内核驱动约束 Agent 行为和权限，防止幻觉、恶意 Agent、Prompt 注入造成数据损失 |
| Agent 开发工程师-豆包手机助手 | 手机助手 Agent Runtime | Python、Pandas/NumPy；上下文、工具、记忆/知识检索、结果解析、链路调试、训练与评测工具；更偏 Agent 工程而非 Android 实现 |

其中“抖音客户端 AI Agent”几乎是客户端工程师转型的标准答案：JD 明确接受 Android/iOS/Web 背景，工作重心是 Agent Infra、研发工作流和效果评测，不要求候选人先成为训练算法专家。

### 小米

小米官网当前 `Agent` 关键词有 70 条，`OS Agent` 有 12 条，均不展示日期。最贴近移动端的岗位如下：

| 职位 | 工作内容 | 明确要求 |
|---|---|---|
| MiClaw-AI Agent 编排专家 | 移动端 Planning/Reasoning、ReAct/Plan-and-Execute/Multi-Agent、Loop Detection、MCP/A2A/appfunctions、日历/相册等系统工具、端云路由 | 5 年以上 AI 或软件架构；LangGraph/AutoGPT/CrewAI 或自研框架；Prompt；端侧小模型 SFT 与工具对齐；幻觉控制/逻辑回滚加分 |
| MiClaw-移动端 AI 性能专家 | Android/iOS 接入 ExecuTorch/ncnn、NPU/GPU/Metal；Speculative Decoding、Prompt Cache、TTFT/ITL、功耗和并发资源调度 | C++/Rust 优先，同时接受 Obj-C/Swift/Kotlin；量化；Transformer 算子、KV Cache；Profiler 定位和极端环境稳定性 |
| 小米澎湃 OS-AI 工程架构师 | Agent/大模型在手机端工程化，内存/性能/功耗、模型安全/管理、知识库/向量库 | 5 年以上，至少 1 年移动端 AI 落地；C++、Java/Kotlin；移动平台架构与性能优化 |
| MiClaw-端云协同调度专家 | 按语义复杂度/隐私路由，端云记忆与任务进度同步，本地 PII 脱敏，弱网降级 | Semantic Router、分类器/模型路由、分布式一致性、云端 LLM 与端侧 SLM 边界；Split Computing 加分 |

小米样本说明，手机 Agent 的工程分工已经细化为“编排、推理性能、端云调度、OS 工程”四个独立方向，不再是一个笼统的“大模型应用岗”。

### vivo

vivo 官网当前 `Agent` 关键词有 43 条，`AIOS` 有 7 条，均不展示日期。代表岗位：

| 职位 | 工作内容 | 明确要求 |
|---|---|---|
| 系统 AI 软件架构师 | 基于 Android 的 AIOS/手机 Agent 方案，AI 库与 API 集成、交互、系统演进、安全和隐私 | 5 年以上 Android、AI 研发经验优先；Java/Kotlin、Android SDK/系统原理；TensorFlow/PyTorch/ML Kit；端云模型优化和端上部署 |
| 软件架设工程师（官网职位名） | Android/Linux 端侧 Agent，RL + LLM，功耗/延迟/内存 Reward，量化/蒸馏，多模态与自动任务执行 | 4-8 年深度学习/RL；Android/Linux 进程、内存、IPC、Binder；端侧部署；OpenClaw/LangChain/ADK 至少一种 |
| AI Agent 大模型算法专家 | Agent Phone、Planner-Executor、MCP 与移动系统 API/三方 App/个人记忆，GUI Agent、端云协同、自进化 | 5 年以上 AI/NLP；从数据构造、SFT 到 DPO/GRPO/Reward 的完整训练链路；不是只做 Prompt |

vivo 的分界同样清楚：系统 AI 软件架构师适合 Android 资深工程师；Agent 大模型算法专家则是完整后训练算法岗，转换成本高得多。

### 其他官网结果

- 美团当前有“Keeta 客户端研发工程师”，职责明确包含 AI-Native 客户端架构、LLM/Agent/RAG、智能搜索/助手和 AI Coding，但官网更新时间为 **2026-04-27**，早于本报告时间窗，因此未计数。
- 快手官网使用“客户端 AI”“Android 大模型”“端侧”“Agent Android”等组合检索时未返回精确结果。这只能说明本轮关键词未命中，不能推导为公司没有相关需求。
- 华为官网本轮仍无法稳定公开读取职位列表，未用第三方转载补齐日期和数量。

## 客户端工程师的岗位匹配度

| 方向 | 可复用的客户端能力 | 需要补齐 | 转型难度 |
|---|---|---|---:|
| AI 原生客户端/桌面 Agent | UI、生命周期、异步、网络、跨端、性能、稳定性 | 流式输出、Structured Output、Tool Calling、Agent 状态图、Human-in-the-loop、Eval | 低至中 |
| 客户端研发效能 Agent | 工程体系、IDE/构建/测试、日志、CI/CD、问题定位 | Skills/MCP/CLI、代码 RAG、Agent Workflow、自动验证、轨迹回放 | 低至中 |
| OS/GUI/Agent Phone | Android Framework、Binder/IPC、权限、后台任务、无障碍、系统服务 | Planner/Executor、GUI 理解、工具协议、权限收敛、长任务恢复、个性化 Memory | 中 |
| 端云协同/Agent Runtime | 状态机、缓存、弱网、重试、并发、埋点 | Checkpoint、幂等、动态模型路由、端云状态一致性、PII 脱敏、服务端基础 | 中 |
| 端侧推理性能 | 性能分析、内存、功耗、JNI/NDK、设备适配 | C++/Rust、ONNX/ExecuTorch/ncnn/llama.cpp、量化、KV Cache、NPU/GPU/Metal | 中高 |
| Agent 模型/后训练 | 少量端侧工程和产品场景经验 | PyTorch、数据构造、SFT/DPO/GRPO、Reward、Agentic RL、论文与训练集群 | 很高 |

### 你已经具备的高价值能力

- **状态机与生命周期**：对应 Agent 的任务状态、暂停/继续、Checkpoint、超时、重试和异常恢复。
- **异步与弱网处理**：对应流式模型响应、长任务、端云路由和离线/降级策略。
- **性能与稳定性**：对应 TTFT、ITL、内存、功耗、Crash/ANR、发热降频和后台资源竞争。
- **权限与隐私**：对应工具调用授权、文件/相机/定位/账号能力、PII、本地敏感数据和审计。
- **交互与产品感**：对应确认、接管、撤销、打断、进度反馈、错误解释和多模态展示。
- **发布与质量体系**：对应 Trace、Golden Tasks、回归、灰度、版本对比和 Bad Case 定位。

这些不是“旧客户端经验”，而是 Agent 从 Demo 变成产品时最缺的工程能力。

## 必须补齐的技能

### 1. Agent Runtime，而不是只会调用框架

至少能独立设计：任务状态图、Planner/Executor、Tool Schema、MCP/Skills、上下文裁剪、短期/长期 Memory、Checkpoint、超时/重试/幂等、Interrupt/Resume、结果验证和 Loop Detection。

### 2. 模型交互与端云架构

理解 Token/Context、Structured Output、Function Calling、Streaming、模型路由、缓存、延迟和成本。客户端岗位还要理解端侧 SLM 与云端 LLM 的边界、弱网降级、状态同步、敏感数据本地化与 PII 过滤。

### 3. 端侧推理的最低工程门槛

若目标是小米/vivo/阿里端侧岗位，需要补 C++/NDK，并至少跑通一种端侧推理栈：ONNX Runtime、ExecuTorch、ncnn、llama.cpp 或厂商 NPU SDK。能够用 Profiler 解释 TTFT、Tokens/s、ITL、KV Cache、内存峰值、功耗和热降频。

### 4. Eval 和可观测性

建立 Golden Tasks，统计任务完成率、工具调用成功率、错误恢复率、人工接管率、P95 延迟和单任务成本；保存完整 Trace，能从轨迹定位是模型、上下文、工具、权限、网络还是 UI 状态导致失败。

### 5. Agent 安全

掌握最小权限、按工具授权、高风险操作二次确认、沙箱、凭证隔离、输出校验、Prompt Injection、间接注入、数据外泄和审计。飞书 Agent Doctor 的 JD 已经明确要求在系统层约束 Agent 行为，而不只是做内容过滤。

### 6. 一门服务端语言

建议 Android 工程师保留 Kotlin/Java，同时补 Python；至少能完成模型网关、Agent Runtime、队列/缓存/数据库、Trace 和 Eval 服务。目标是 Runtime/Infra 时再补 Go、容器与分布式系统。

## 推荐投递顺序

1. **第一优先：客户端 Agent / AI 原生应用。** 对标字节抖音客户端 Agent、豆包 Android、腾讯桌面 WorkBuddy、微信 AI 客户端、腾讯视频 AI 原生全栈。
2. **第二优先：客户端研发效能/Harness。** 对标抖音 D2C/UX/Bugfix Agent、OPPO Coding/测试 Agent、腾讯 UE Agent。客户端工程体系和质量经验可直接复用。
3. **第三优先：OS/端云协同/移动性能。** 对标小米 MiClaw、澎湃 OS、vivo 系统 AI 架构、企业微信端侧 Agent。需要补端侧推理、系统 API 和模型路由。
4. **最后考虑：Agentic RL/端侧模型算法。** 阿里 A Star 和 vivo 算法专家要求后训练、Reward、强化学习甚至论文成果，不适合作为客户端工程师第一跳。

## 建议的作品项目

做一个“Android 系统任务 Agent”，比聊天机器人更能命中上述 JD：

- Kotlin/Compose 客户端，具备流式展示、任务进度、确认/接管/取消、断点恢复和失败解释。
- 使用显式状态图实现 Planner/Executor，不使用一条无限 ReAct Loop。
- 通过 MCP 或清晰 Tool Schema 接入日历、文件、通知、相册、搜索等 8-12 个工具；高风险工具二次确认。
- 本地小模型完成意图分类/PII 过滤，复杂推理路由云端；支持弱网降级和端云任务状态同步。
- Checkpoint、幂等、超时、重试、Loop Detection、沙箱、权限审计。
- 至少 100 条 Golden Tasks，输出任务完成率、工具成功率、人工接管率、P95 延迟、功耗和单任务成本。
- Trace 回放和 Bad Case 分类，并展示两个版本之间的指标提升。

这个项目可以同时证明 Android 工程、Agent Runtime、端云协同、Eval 和安全能力，覆盖字节、腾讯、小米、vivo JD 的最大交集。

## 三年内的核心竞争力

对客户端 Agent 岗，一句话答案是：

> **系统级 Agent 工程能力：在资源、权限、网络和用户控制约束下，把模型变成可长期可靠执行的端上产品。**

它包含四个稳定、不依赖具体框架的能力：

1. 把自然语言目标转成显式任务状态、工具契约和可验证结果。
2. 让任务可打断、可确认、可接管、可恢复，并在弱网、后台和多端切换中保持状态一致。
3. 用 Trace、Eval、回归集和线上反馈定位失败并持续改进，而不是凭感觉调 Prompt。
4. 在权限、隐私、功耗、延迟、成本、稳定性和体验之间做系统取舍。

LangChain、某个模型或某个协议可能三年后被替换；端上执行闭环、评测、权限、安全、性能和失败恢复不会过时。

## 官方来源

### 严格时间窗

- [腾讯社会招聘](https://careers.tencent.com/search.html?index=1&keyword=Agent)（分别检索“桌面 Agent”“端侧”“AI 应用客户端”“腾讯视频-AI Agent工程师”等）
- [阿里云终端智能计算 Agentic 算法](https://campus-talent.alibaba.com/campus/position/199907780103?deptCodes=&lang=zh)
- [阿里端云多模态智能体推理与调度](https://campus-talent.alibaba.com/campus/position/199907640109?deptCodes=&lang=zh)
- [阿里实时交互式 AI Agent 系统架构](https://campus-talent.alibaba.com/campus/position/199907740113?deptCodes=&lang=zh)
- [淘宝闪购 C 端 Agent 研究与实践](https://campus-talent.alibaba.com/campus/position/199907720004?deptCodes=&lang=zh)
- [OPPO 2027 届校园招聘](https://careers.oppo.com/university/oppo/campus/post?shareId=18004)（检索 Agent、应用工程师）

### 当前在招但日期不可核验

- [字节-抖音客户端资深 AI Agent 研发](https://jobs.bytedance.com/experienced/position/7667780409602050309/detail)
- [字节-豆包手机助手 Android 开发](https://jobs.bytedance.com/experienced/position/7538318821451368722/detail)
- [字节-豆包手机助手 Agent 开发](https://jobs.bytedance.com/experienced/position/7563984122952829237/detail)
- [字节-飞书桌面端 Agent Doctor](https://jobs.bytedance.com/experienced/position/7498633801573402887/detail)
- [小米-MiClaw Agent 编排专家](https://xiaomi.jobs.f.mioffice.cn/index/position/7654889802214951204/detail)
- [小米-移动端 AI 性能专家](https://xiaomi.jobs.f.mioffice.cn/index/position/7498320213524742252/detail)
- [小米-澎湃 OS AI 工程架构师](https://xiaomi.jobs.f.mioffice.cn/index/position/7424066666844373100/detail)
- [小米-端云协同调度专家](https://xiaomi.jobs.f.mioffice.cn/index/position/7490843291744567405/detail)
- [vivo 社会招聘](https://hr.vivo.com/jobs?_kw=Agent)（检索 Agent、AIOS）
- [美团社会招聘](https://zhaopin.meituan.com/web/social?keyword=%E5%AE%A2%E6%88%B7%E7%AB%AFAgent&pageNo=1)（Keeta 客户端 AI-Native 岗位更新时间早于本报告时间窗）
- [快手社会招聘](https://zhaopin.kuaishou.cn/recruit/e/#/official/social/?workLocationCode=domestic&pageNum=1)
