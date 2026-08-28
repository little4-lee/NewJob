# 当前 AI 客户端岗位调研：具体工作内容

调研日期：2026-08-22（北京时间）
目标：回答“AI 相关客户端岗位到底做什么”，并区分客户端、Agent 平台、端侧推理和模型研究。

说明：招聘网站没有统一、稳定的全市场岗位口径，本文是官方页面可核验的代表性样本，不声称覆盖所有公司或所有 HC。

## 一页结论

1. **AI 客户端不只是聊天页面加一个模型 API。** 在本轮样本中，较深的岗位会把模型输出变成端上可执行、可中断、可恢复、可评测、权限可控的任务闭环；但语音、剪辑、搜索等岗位的主责可能仍是传统客户端工程。
2. **本轮样本的增量主要在工程化，而不是训练基础模型。** 反复出现的对象包括 Agent 状态机、工具/系统 API、流式交互、端云路由、性能稳定性、评测和安全；这不是全市场的频率统计。
3. **客户端岗位已经分层。** 相对迁移门槛较低的是 AI 原生 App/桌面体验；中等是 Agent Phone、端云协同和研发效能 Agent；更高门槛是 Agent Runtime、沙箱、端侧推理和分布式平台。
4. **Android 背景最现实的切入口**是 AI App/Agent UX、系统级 Agent/Phone Use、客户端评测与设备基础设施；直接投 Agent Runtime 或模型后训练，通常需要补服务端、容器/沙箱或 PyTorch/RL 证据。
5. **岗位名称不可靠。** 国内常用“AI 客户端、端侧 AI、AutoGLM、AI 应用、手机助手”，海外则常用 `Client Infrastructure`、`Agent Harness`、`Agent Platform`、`Computer Use`。必须读职责正文。

## 1. 口径、证据和限制

### 纳入

- Android、iOS、桌面、IDE、CLI、系统应用或 AI 设备客户端；
- 职责明确包含 Agent 交互、工具调用、任务执行、端侧推理、端云协同、GUI/Computer Use、AI Coding 或客户端质量平台；
- 少量直接支撑客户端 Agent 的 Runtime/沙箱/评测岗位，单独标注为“平台岗”。

### 排除或单独标注

- 基础模型预训练、纯 SFT/DPO/GRPO/RL、论文型模型研究：属于模型岗，不是客户端工程岗；
- 只在公司介绍中提到 AI、但职责仍是普通业务开发的客户端岗位：作为相邻岗，不当作 AI 客户端；
- 职位页面失效、只有第三方转载、或无法确认官方详情的记录。

### 证据状态

- 本报告优先使用公司官方 ATS/招聘详情页；页面在 2026-08-22 可打开且显示申请入口，记为“当前公开”，但不等于确定有多少 HC；
- 中国很多官网不显示发布时间，因此不把页面数量相加为市场总量；
- OpenAI、Anthropic、Cursor、Replit、Cognition 的 ATS 返回的是职位记录，不是招聘名额；职位会随时关闭或改写。DeepSeek 的 Moka 详情是动态页面，命令行只能稳定拿到页面壳，岗位状态以官方列表和详情页为准。

## 2. 按实际工作内容拆分的岗位族

| 岗位族 | 实际要做的事 | 常见交付物/指标 | 常见技术信号 |
|---|---|---|---|
| AI 原生 App / 桌面体验 | 流式输出、多模态展示、任务进度、暂停/继续/取消、人工确认与接管、错误解释；处理生命周期、弱网、崩溃和版本发布 | 可用的 Android/iOS/桌面功能；TTFT、交互延迟、Crash/ANR、留存和任务完成率 | Kotlin/Swift/TS、Compose/SwiftUI/React、网络与并发、埋点 |
| Agent Runtime / Harness | Agent loop、Planner/Executor、工具契约、上下文裁剪、Memory、Checkpoint、超时/重试/幂等、恢复和结果验证 | 可恢复任务状态机；工具成功率、长任务完成率、成本/延迟、失败分类 | Python/Go/Rust/TS、状态机、队列、事件流、MCP/SDK |
| OS / GUI / Computer Use | 把文件、进程、窗口、通知、相机、音频、无障碍、系统服务等能力封装成工具；设计权限、沙箱、二次确认和审计 | 系统 API/插件、权限策略、隔离执行环境、回滚和审计记录 | Android Framework/Binder/Accessibility、AOSP、macOS/Windows API、Electron、容器/VM |
| 端侧推理与性能 | 模型加载、量化、NPU/GPU/Metal 调度、KV Cache、内存/功耗/热降频、设备适配；在端云之间选择模型 | 端侧 SLM 推理链路；TTFT、ITL、tokens/s、峰值内存、功耗、离线成功率 | C++/NDK、ONNX Runtime、ExecuTorch、ncnn、llama.cpp、厂商 NPU SDK、Profiler |
| 端云协同 | 按任务复杂度和隐私路由本地/云端；同步任务进度、记忆和凭证；断网降级、重连、状态一致性和 PII 脱敏 | 路由器、同步协议、弱网策略、隐私边界；P95 延迟、同步冲突率、云端成本 | 分布式一致性、缓存、事件驱动、模型路由、加密/IAM |
| AI Coding / 客户端研发效能 | IDE/CLI、代码上下文、Skills/MCP、代码生成、构建/测试/CI、自动验证、Bug 修复、回滚和协作工作区 | 可复现的开发工作流；编译/测试通过率、返工率、回滚率、开发者采用率 | TypeScript/React、Language Server、Git、容器、CLI、MCP |
| Agent 质量、评测与安全 | Golden Tasks、离线回放、scorer/judge、回归告警、Trace、失败聚类；防 Prompt Injection、越权、凭证泄露和数据外带 | 评测管线、质量仪表盘、审计和安全策略；任务成功率、人工接管率、P95、单位任务成本 | OpenTelemetry、日志/指标/Tracing、数据管线、沙箱、策略引擎 |
| Agent 交付 / 产品工程（相邻族） | 与客户一起建模流程、接入工具和数据、试点部署、收集失败案例，把一次性交付沉淀成可复用产品 | 工作流、集成适配器、上线方案、采用率和 ROI 复盘 | 全栈、API/数据库、云部署、客户沟通；不一定是客户端代码 |

### AI 含量与主责边界

同一个“AI 客户端”标题，AI 工作深度可能差异很大。以下标签依据职责正文，不依据公司名称或职位标题：

| 标签 | 主责 | 典型信号 | 本报告样本例子 |
|---|---|---|---|
| A：核心 Agent/AI 工程 | 直接改 Agent loop、工具、上下文/状态、Memory、评测或模型路由；有些是平台岗而非客户端 | tool use、planner/executor、MCP、checkpoint、eval、sandbox | 智谱 AutoGLM、字节豆包手机助手/Agent Infra、腾讯 WorkBuddy；OpenAI/Cursor Harness 属支撑平台 |
| B：AI 集成与产品化 | 承载 LLM/ASR/VLM/端侧模型，负责流式、多模态、端云和交互，但不一定拥有 loop | streaming、端侧推理、转写/纪要、AI 剪辑、RAG UX | MiniMax Agent Android、DeepSeek、腾讯 AI 应用、飞书妙记、剪映 AI |
| C：AI 产品底座 | 构建分发、性能、遥测、增长或跨端基础设施，AI 多为产品背景 | crash/ANR、构建、订阅、实验、灰度、telemetry | Cursor Client Infrastructure、Perplexity Computer Growth、部分通用 AI App 客户端 |
| D：业务背景相邻 | 服务于车载、机器人或智能硬件，职责正文未出现明确 AI 工程动作 | 设备通信、音视频、车机应用、硬件联调 | 讯飞车载 Android、智元具身生态；需面试确认 AI 占比 |

### “具体一天”通常是什么样

下面是一次跨客户端、Runtime、评测和安全团队的迭代示意，不表示单个客户端工程师必然独立负责全部环节：

1. 从线上 Trace 找到“模型已经给出工具调用，但 App 在后台恢复后丢失任务状态”的失败案例；
2. 修改任务状态机、持久化和重连协议，补超时、幂等和恢复测试；
3. 在 Android/桌面端加入进度、确认、取消和错误解释，保证流式输出不会阻塞 UI；
4. 用 Profiler 分析启动、内存、功耗、TTFT 或网络重试；
5. 跑 Golden Tasks 和灰度实验，比较任务完成率、工具成功率、人工接管率、延迟和成本；
6. 对高风险工具增加权限范围、二次确认、沙箱和审计，并准备回滚。

这解释了为什么较深的 Agent 型 JD 会同时要求客户端、异步、系统机制、可观测性和 AI 工具调用能力；语音、剪辑等 B 类岗位未必覆盖全部环节。

## 3. 中国大陆代表岗位

下表只列职责正文明确涉及 AI/Agent/端侧能力的代表岗位；“当前公开”是本次核验时官方页仍有申请入口的状态。

| 公司/岗位 | 当前核验 | 实际工作内容 | 判断 |
|---|---|---|---|
| [MiniMax：Agent Android 研发工程师](https://vrfi1sk8a0.jobs.feishu.cn/index/position/7229256814943209765/detail) | 当前公开 | 定义并开发 AI Agent/AI App，做复杂系统设计，推动产品和交互体验；RN、服务端、跨平台和 LLM/开源项目是加分项 | 最直接的 AI 客户端/Agent 产品岗 |
| [智谱 AI：安卓开发工程师（AutoGLM）](https://zhipu-ai.jobs.feishu.cn/index/position/7603572231981549875/detail) | 当前公开 | AutoGLM Android 核心功能、性能和版本；云手机 Agent 任务系统交互；Compose UI/状态管理；系统权限、自动化和 API 抽象；与服务端、算法协作 | 国内最接近“Android + Agent Runtime/Phone Use”的岗位之一 |
| [DeepSeek：前端/客户端开发工程师](https://app.mokahr.com/social-recruitment/high-flyer/140576#/job/0a317cbb-df30-4770-b0d6-c51bf4e2133b) | 当前公开 | iOS/Android App 迭代，探索 Agent 交互范式，结合硬件和系统特性定义 AGI 人机交互，做大规模体验和性能优化 | AI 产品客户端/Agent UX，模型训练不是主责 |
| [字节：资深 AI Agent 研发工程师-抖音研发](https://jobs.bytedance.com/experienced/position/7667780409602050309/detail) | 当前公开 | 上下文、任务拆解、工具调用、执行控制、结果验证；建设 Runtime/Workflow/Evaluation，覆盖 D2C、UX、Issue Diagnosis、Bugfix、CI/CD | 接受客户端背景，偏 Agent Infra 和研发工作流 |
| [字节：AI Agent 开发工程师（Android，TikTok 用户增长）](https://jobs.bytedance.com/experienced/position/7644478185666038069/detail) | 当前公开 | 负责 Lite Android 功能与体验，并把 AI Coding/Agent 用于需求、编码、测试、排障；沉淀 Skill、Workflow、知识库并复核 AI 生成结果 | 客户端研发效能与 AI Agent 的混合岗 |
| [字节：AI 应用开发工程师（Android DevOps 智能化）](https://jobs.bytedance.com/experienced/position/7405800402523146547/detail) | 当前公开 | 覆盖代码生成、调试、单测、Code Review、CI、缺陷修复和 Oncall；建设知识底座、Skill、MCP、Workflow、Multi-Agent、Runtime、Sandbox 与评测闭环 | 平台/研发效能岗，不是普通 UI 客户端 |
| [字节：Android 开发工程师-豆包手机助手](https://jobs.bytedance.com/experienced/position/7538318821451368722/detail) | 当前公开 | Android SDK/Framework 和应用架构；模型输入输出端上集成；启动、内存、电量、网络、存储优化；端到端评测环境 | Agent Phone 客户端，系统能力很重要 |
| [字节：AI 应用 Android-移动 OS](https://jobs.bytedance.com/experienced/position/7543098455054010642/detail) | 当前公开 | AI 助手/XR 输入法应用设计开发，Android 架构、启动/内存/功耗/稳定性优化，探索 AI 与移动端结合 | AI App + 移动 OS，Agent 细节需面试确认 |
| [字节：飞书妙记 AI 录音移动端研发](https://jobs.bytedance.com/experienced/position/7637458213048781061/detail) | 当前公开 | 录音、实时转写、智能纪要和内容分发全链路；处理音视频、弱网、长录音、大文件、多端一致性和性能稳定性 | 非 Agent 的语音/内容 AI 客户端 |
| [字节：AI 剪辑 Android（CapCut）](https://jobs.bytedance.com/experienced/position/7537316360188856584/detail) | 当前公开 | AutoCut、智能成片和 GenAI 剪辑；负责架构、性能、质量和技术攻坚 | 非 Agent 的生成式内容客户端 |
| [字节：AI Agent 研发工程师（模型评测方向）](https://jobs.bytedance.com/experienced/position/7668227613516630325/detail) | 当前公开 | 建设 Agent Infra、评测框架、Agentic Search 和知识库；结合规则、模型裁判和人工抽检，形成执行到优化的闭环 | 评测/平台岗，不是 UI 客户端 |
| [腾讯：AI 应用客户端开发](https://careers.tencent.com/jobdesc.html?postId=1927639956445069312) | 2026-08-17 更新 | 微信读书/输入法/秒剪等 iOS/Android 客户端，端侧 AI 推理、端云协同、核心模块、性能和稳定性体系 | 端侧 AI 产品岗，不等同于 Runtime |
| [腾讯：AI 协作工具产品客户端高级工程师](https://careers.tencent.com/jobdesc.html?postId=2061001584745299968) | 2026-08-14 更新 | Web/Windows/macOS/iOS/Android 全链路；Agent+LLM/RAG 文件检索和自动化工作流；MCP、端侧模型调度、Agent 编排、跨端缓存同步 | 多端 AI Agent 产品与基础设施的混合岗 |
| [腾讯：微信客户端开发工程师（AI 方向）](https://careers.tencent.com/jobdesc.html?postId=2069315805996302336) | 2026-07-13 更新 | 微信 AI 小微客户端业务、跨平台基础设施、质量监控和性能优化 | AI 相邻客户端，Agent 深度需面试确认 |
| [哔哩哔哩：资深 Android 开发工程师（AI）](https://jobs.bilibili.com/social/positions/28592) | 2026-06-05 发布 | 在游戏 SDK 场景开发 AI Agent，探索 Agent workflow，沉淀工具调用、任务规划、Memory、RAG 和评测，同时承担 SDK 架构、性能和安全 | AI 含量高的客户端/SDK 混合岗 |
| [MiniMax：Android AI 训练与评测](https://vrfi1sk8a0.jobs.feishu.cn/index/position/7644875960659904810/detail) | 当前公开 | 构造 Android SFT/RL/Agent 任务数据；自动编译、安装、UI 比对、性能稳定性评测；ADB/AVD/Emulator/KVM 设备集群和沙盒 | 端侧 Agent 评测/执行基础设施，不是普通 App |
| [小米：MiClaw 端云协同调度](https://xiaomi.jobs.f.mioffice.cn/toptalent/position/7646709957690345769/detail) | 当前公开 | 语义路由本地/云端，端云任务和记忆同步，PII 本地脱敏、弱网降级；100+ 步执行、失败恢复、重放、可观测、工具沙箱 | 更像端云 Agent/OS 平台，非 UI 客户端 |
| [科大讯飞：车载 Android J12622](https://iflytek.zhiye.com/social/jobs) | 2026-06-08 发布，列表仍可见 | 车载 Android 应用、框架、测试和版本；网络/内存/性能；语音、媒体和车机能力集成 | AI 主要体现在语音/车载场景，客户端底座仍是主工作 |
| [智元机器人：具身智能生态大前端](https://agirobot.jobs.feishu.cn/socialrecruitment/position/7629672699031292210/detail) | 当前公开 | Flutter Android/iOS/鸿蒙 App；BLE/Wi-Fi/Socket/MQTT 设备通信；高频传感器、视频和音视频实时渲染；原生插件和硬件联调 | 智能设备客户端，AI 是业务背景而非模型开发 |

### 中国岗位的共同规律

- 国内职位很少把 `harness` 写进标题，职责会拆散到“手机助手、端侧 AI、AutoGLM、AI 应用、研发效能”；
- 真正的 AI 客户端仍要求扎实的 Android/iOS 基础：生命周期、线程/协程、网络、Framework、性能、稳定性和版本发布；
- 端侧/系统岗位会把权限、Binder、无障碍、功耗、内存、设备适配放在 AI 之前；
- 纯模型后训练岗位会明确出现 PyTorch、数据构造、SFT/DPO/GRPO/RL、Reward 或论文要求，不能和客户端岗位混投。

## 4. 海外代表岗位

### 4.1 真正的客户端、桌面和 AI 交互岗位

| 公司/岗位 | 实际工作内容 |
|---|---|
| [OpenAI：Android Engineer, Applied Foundations](https://jobs.ashbyhq.com/openai/6202038a-323b-43ce-ae10-534acba4145c) | 为 ChatGPT/OpenAI App 做 Android 核心体验、账号/家庭/支付/安全流程、网络和本地状态，建设跨 App Android 基础能力，关注性能、可靠性和 UX |
| [OpenAI：Android Systems Engineer, Consumer Devices](https://jobs.ashbyhq.com/openai/b08126cc-8134-45f0-aeb3-4b00e96547de) | 深度接入 AOSP/Framework/System API、系统服务、生命周期、IPC、权限、Intent、摄像头/音频/传感器/连接；支持跨 App 多步 agentic mobile experience，并处理功耗、隐私和安全 |
| [OpenAI：Computer Use & Frontier Interfaces](https://jobs.ashbyhq.com/openai/39a709f3-6e9e-45e9-94eb-43a1c2aaaeaf) | 设计和原型化 AI-native interface、生成式 UI 和 computer-use 交互，在产品、设计和工程之间快速验证新范式 |
| [Anthropic：Software Engineer, Desktop](https://job-boards.greenhouse.io/anthropic/jobs/5367585008) | Claude macOS/Windows 桌面端，Electron/TypeScript/React 与 Rust/Swift/C++ 原生桥接；性能、内存、启动、更新分发、监控和桌面产品形态 |
| [Replit：Software Engineer, Mobile](https://jobs.ashbyhq.com/replit/8fbbe594-596a-4a4f-844b-dc00111e717f) | 让用户在手机上创建和发布应用，推动移动端 AI-first creation，设计新交互，提升 UI/UX、质量和可观测性；React Native/Expo/Swift/Kotlin |
| [Cognition：Product Engineer](https://jobs.ashbyhq.com/cognition/439404bb-3185-4d22-b6df-4a5e39a510d6) | Devin/Windsurf 的 IDE、Web、CLI 体验；定义 Agent UX，直接参与 agent loop、tool use 和 harness；从用户反馈到产品上线端到端负责 |
| [Cursor：Client Infrastructure](https://jobs.ashbyhq.com/cursor/e08262e8-c089-488d-9b59-9e21f7702b64) | macOS/Windows/Linux 客户端架构、构建和分发、性能 instrumentation、telemetry、结构化日志、崩溃/内存/帧率治理，评估 Electron 与 native 路径 |
| [Perplexity：Android Engineer, Computer Growth](https://jobs.ashbyhq.com/perplexity/375f9fc9-392e-4d0b-9a10-4b2013e05ad4) | 为 Perplexity/Comet/Computer 做 Android 全漏斗：安装、激活、推送、生命周期、订阅/内购、实验、埋点、灰度和回滚；把 Computer 的 Agent 能力转成可用产品界面 |

### 4.2 支撑客户端 Agent 的平台岗位

| 公司/岗位 | 实际工作内容 | 与客户端的关系 |
|---|---|---|
| [OpenAI：AI Systems Engineer, Codex Agents](https://jobs.ashbyhq.com/openai/de06790a-7243-4e33-a6f1-e7bd34009588) | 构建 harness 和 execution loop；工具调用、代码执行、sandbox、编排、状态、评测、观测；区分模型、推理、Harness 和产品失败 | 不是 UI，但决定 Codex 客户端能否可靠执行 |
| [OpenAI：Codex Core Agents](https://jobs.ashbyhq.com/openai/7ade7a12-845c-4e3a-af23-c028420bd181) | 沙箱隔离、长任务编排、stateful workflow、SDK/app-server 边界、模型发布和生产性能 | 客户端/IDE/CLI 共用的执行底座 |
| [OpenAI：Cloud Agents](https://jobs.ashbyhq.com/openai/f6278b60-dd42-4aa8-a3cd-c105f75ae8ae) | 长时 Agent 的 orchestration、sandbox、身份/密钥、存储、观测、可靠性和成本控制 | 云端执行，和客户端状态/控制面相连 |
| [Anthropic：Claude App Infrastructure](https://job-boards.greenhouse.io/anthropic/jobs/5065894008) | 将 Claude.ai 从聊天面变成执行面；sandbox、工具/外部服务访问、长任务 checkpoint/recovery/resume、委托授权和 Agent observability | 直接支撑 Claude 客户端 Agent 能力 |
| [Anthropic：Claude Managed Agents](https://job-boards.greenhouse.io/anthropic/jobs/5395767008) | 托管 Agent 的长时 session、事件存储、sandbox 调度、流式、多租户隔离；演进 harness、memory、multi-agent、trace 和稳定 API | 平台岗，客户端通过 API/控制面使用 |
| [Cursor：Agent Harness](https://jobs.ashbyhq.com/cursor/6e6f5bc2-eb32-40e2-bba9-cfa56479600d) | Agent loop、tools、prompts、execution environment、guardrails、多 Agent、模型选择和上线评测 | AI IDE 的核心行为层 |
| [Cursor：Agent Evaluation and Quality](https://jobs.ashbyhq.com/cursor/2bbe9f02-83a5-4173-98be-9085d1cb5693) | 数据集、离线回放、scorer/judge、回归告警、线上反馈、失败聚类和质量仪表盘 | 让客户端 Agent 的“好不好”可测量 |
| [Replit：Staff Software Engineer, Agent Platform](https://jobs.ashbyhq.com/replit/43bd4e63-22c3-4b80-abd2-67eaf2c89790) | 流式对话、高吞吐后端、人与 Agent 共享 shell/文件系统/状态的 Multiplayer Computer，以及 MCP 接口 | 把 Agent UX 和 Linux/系统底座连起来 |

### 海外样本的共同规律

- `Client Infrastructure` 仍然是典型客户端工程：构建、分发、性能、稳定性、遥测；
- `Agent Harness/Runtime` 重点不是 UI，而是工具、状态、执行环境、恢复、权限和评测；
- `Product Engineer` 往往同时写 UI、后端和 Agent loop，要求产品判断和快速迭代；
- 在本样本中，桌面 Agent 更容易直接接入文件、终端、代码库和沙箱，职责通常更接近执行环境；这不是岗位数量的统计结论；
- OpenAI/Anthropic 的平台岗位通常要求分布式系统、云、容器/VM 和安全经验，不能只凭 Android 经验直接平移。
- 还有一类是“AI 产品增长/平台客户端”：负责 onboarding、订阅、push、实验、feature flag 和崩溃回滚，AI 是产品能力和用户漏斗的一部分，不等于做模型或 Runtime。

## 5. Android 背景的匹配度

| 目标方向 | 可复用的能力 | 必须补齐 | 现实匹配 |
|---|---|---|---:|
| AI App / Agent UX | UI、生命周期、协程/异步、网络、性能、稳定性、产品交互 | Streaming、Tool Calling、结构化输出、任务状态图、Eval | 高 |
| Agent Phone / OS Agent | Framework、Binder/IPC、权限、系统服务、后台和设备能力 | Planner/Executor、GUI/Phone Use、工具协议、风险确认和恢复 | 中高 |
| 客户端评测/设备基础设施 | ADB、构建、测试、日志、性能定位、设备适配 | Python、Docker/Linux、Appium/UIAutomator、Golden Tasks、Trace | 中高 |
| 端云协同 | 状态机、缓存、弱网、重试、并发、数据同步 | 模型路由、分布式一致性、PII 脱敏、服务端 API | 中 |
| 端侧推理性能 | 内存/功耗/启动、JNI/NDK、设备调优 | C++、量化、KV Cache、ONNX/ExecuTorch/ncnn、NPU/GPU | 中 |
| Agent Runtime / Sandbox | 状态机、可靠性、系统边界、调试 | Python/Go/Rust、容器/VM、分布式系统、隔离和凭证管理 | 中低（需项目证明） |
| 模型后训练/Agentic RL | 端上场景理解 | PyTorch、数据构造、SFT/DPO/GRPO/RL、Reward、训练系统 | 低，不建议作为第一跳 |

这里的“现实匹配”只表示技术迁移，不包含地点、语言、签证、职级和办公方式。端侧推理若没有 NDK/C++、量化或 NPU/GPU 经验，实际匹配应下调；Runtime/Sandbox 则需要 Linux 服务端、容器和分布式系统项目，不能仅凭普通 Android 年限平移。

### 最值得做的作品

做一个“Android 系统任务 Agent”，比聊天 Demo 更能对应当前 JD：

- Compose 客户端：流式消息、任务进度、确认/接管/取消、断点恢复和失败解释；
- 显式 Planner/Executor 状态图，而不是一条无限 ReAct 循环；
- 通过 MCP 或明确 Tool Schema 接入文件、日历、通知、相册、搜索等工具；高风险工具二次确认；
- 本地小模型做意图分类和 PII 过滤，复杂任务路由云端；支持弱网降级和端云状态同步；
- Checkpoint、幂等、超时、重试、Loop Detection、权限审计和 Trace 回放；
- **MVP**：先完成客户端状态图、流式交互、工具调用、确认/取消、持久化和恢复；
- **进阶**：再加入 MCP/端云路由、权限审计、Trace 回放和 30--50 条 Golden Tasks，报告任务完成率、工具成功率、人工接管率、P95 延迟、功耗和单任务成本。样本规模应按项目范围调整，不是通用招聘门槛。

这个项目能同时展示 Android、Agent Runtime、端云协同、评测和安全，而不是只证明“会调用模型 API”。

## 6. 投递优先级

1. **第一优先：AI 原生客户端 / Agent UX。** MiniMax Agent Android、智谱 AutoGLM、DeepSeek 客户端、字节豆包手机助手、腾讯 AI 应用客户端、Replit Mobile。
2. **第二优先：客户端研发效能 / AI Coding。** 字节抖音 Agent Infra、腾讯 WorkBuddy/协作工具、Cursor Client Infrastructure/Cognition Product Engineer。
3. **第三优先：OS Agent / 端云协同 / 端侧性能。** OpenAI Android Systems、字节移动 OS、小米 MiClaw、讯飞车载 Android、vivo/手机厂商系统 AI 方向。
4. **第四优先：Agent Runtime / Sandbox / Evals。** OpenAI Codex、Anthropic Managed Agents、Cursor Harness/Evals、Replit Agent Platform；技术复利高，但需补云端和分布式系统。
5. **最后再考虑纯模型后训练。** 除非已有 PyTorch、RL、训练集群和论文/数据成果，否则这不是 Android 工程师的低成本转型路径。

## 7. 看 JD 时的筛选规则

归类时需要同时满足两个条件：A）职责明确拥有客户端、设备或桌面/IDE 表面；B）职责正文明确写出 AI 对象和动作。只有一项时，标为“平台岗”或“相邻岗”，不能仅凭关键词计入：

```text
agent loop / planner / executor / tool use
context / state / memory / checkpoint / resume
sandbox / execution environment / permissions
streaming / interrupt / human-in-the-loop
端侧推理 / model routing / weak network / PII
MCP / Skills / CLI / IDE / Computer Use / Phone Use
evals / trace / replay / observability / regression
```

只有“熟悉大模型、会使用 AI 编程工具、对 AI 感兴趣”的普通客户端 JD，不足以证明岗位会做 Agent。

## 8. 官方来源与本地基线

- [腾讯/阿里/OPPO 2026-07-01 后客户端 Agent 样本（本地基线）](../client_agent_ai_jobs_research_2026-08-08.md)：17 条严格时间窗样本，含国内岗位职责和日期口径；
- [MiniMax/DeepSeek/智谱/讯飞/机器人 Android 样本](../jd/ai-robotics-android-job-sample-2026-07-31.md)：端侧、设备和 Agent 客户端样本；
- [OpenAI 官方招聘 ATS](https://api.ashbyhq.com/posting-api/job-board/openai)；
- [Anthropic 官方 Greenhouse ATS](https://boards-api.greenhouse.io/v1/boards/anthropic/jobs?content=true)；
- [Cursor 官方招聘页](https://cursor.com/careers)；
- [Replit 官方 Ashby ATS](https://jobs.ashbyhq.com/replit)；
- [Cognition 官方 Ashby ATS](https://jobs.ashbyhq.com/cognition)；
- [小米官方招聘目录](https://hr.xiaomi.com/website/opportunities.html)；
- [字节跳动社会招聘](https://jobs.bytedance.com/experienced/position)；
- [腾讯招聘](https://careers.tencent.com/)；
- [哔哩哔哩招聘](https://jobs.bilibili.com/)；
- [科大讯飞招聘](https://iflytek.zhiye.com/social/jobs)。

## 最终判断

对客户端工程师而言，最有价值的转型不是把简历改成“会 Prompt”，而是证明：

> 能在手机、桌面或 IDE 的资源、权限、网络和用户控制约束下，把不确定的模型输出变成可执行、可恢复、可观测、可验收的产品。

这也是当前 AI 客户端岗位与普通客户端岗位真正的分界线。
