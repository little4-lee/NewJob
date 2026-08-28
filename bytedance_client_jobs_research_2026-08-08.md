# 字节跳动当前在招客户端开发岗位调研

调研日期：2026-08-08（北京时间）

数据源：[字节跳动社会招聘官网](https://jobs.bytedance.com/experienced/position)

官方筛选类目：`研发 - 客户端`

## 结论摘要

1. 字节跳动社招官网在 `研发 - 客户端` 类目下当前有 **397 条有效职位记录**，对应 **312 个不同职位名称**。同名职位如果城市或职位记录不同，官网会给出不同详情页，本报告分别计数。
2. 岗位主要集中在北京、上海和深圳。按职位地点中出现的城市计数，北京 177 条、上海 89 条、深圳 84 条、杭州 41 条、广州 14 条、成都 9 条。多城市职位会在每个城市各计一次，因此城市数之和不能与 397 相加比较。
3. 这批岗位远不只是 Android/iOS 业务开发。高频方向包括客户端基础架构、性能与稳定性、研发效能、多媒体、移动 OS、端侧推理、桌面端、跨平台以及 AI/Agent。
4. 标题直接含 `AI`、`AIGC`、`LLM`、`Agent`、`智能体`、`端智能` 或 `大模型` 的职位有 **67 条**；将职位描述也纳入检索后，与 AI/Agent 明确相关的职位有 **176 条**。这说明 AI 已经进入大量普通客户端岗位的职责，而不只存在于名称带 AI 的专项岗位。
5. 对客户端工程师，字节当前最现实的转型路径不是先转纯模型训练，而是把原有的系统、架构、性能、稳定性和工程体系能力，叠加 **Agent Runtime、工具调用、上下文工程、评测、端侧推理和安全控制**。
6. 官网职位详情不展示发布日期或更新时间。因此本报告能证明的是“截至 2026-08-08 当前仍在招”，不能证明这些职位在 2026-07-01 之后首次发布。

## 统计口径

- 只统计字节跳动社会招聘官网的正式职位，并使用官网类目 `研发 - 客户端`，类目 ID 为 `6704215957146962184`。
- 统计入口：[客户端类目筛选页](https://jobs.bytedance.com/experienced/position?keywords=&category=6704215957146962184&location=&project=&type=&job_hot_flag=&current=1&limit=10&functionCategory=&tag=)。
- 一条“职位记录”以独立详情页和职位 ID 为准。不同城市的同名职位、同名但职位 ID 不同的职位均分别计数，因为它们可能对应不同招聘团队或 HC。
- 397 条记录的详情链接和职位 ID 均唯一；去重职位名称后为 312 个。
- `客户端` 关键词会命中 637 条，其中混入后端、产品、测试等岗位，因此不能用作客户端开发岗位总数。
- 平台、技术方向和产品线统计都允许一条职位命中多个标签，只用于观察需求强度，不能相加得到总数。
- 官网没有公开 HC 数量。397 是在招职位记录数，不代表 397 个实际招聘名额。

## 岗位数量与地域分布

| 指标 | 数量 | 说明 |
|---|---:|---|
| 当前有效职位记录 | **397** | 详情页/职位 ID 唯一 |
| 不同职位名称 | **312** | 对标题文本去重 |
| 标题明确为 AI/Agent/LLM/端智能/大模型 | **67** | 标题关键词口径 |
| JD 明确涉及 AI/Agent | **176** | 标题和职位描述联合检索，存在交叉 |

### 城市覆盖

| 城市 | 职位记录数 | 占 397 条的比例 |
|---|---:|---:|
| 北京 | 177 | 44.6% |
| 上海 | 89 | 22.4% |
| 深圳 | 84 | 21.2% |
| 杭州 | 41 | 10.3% |
| 广州 | 14 | 3.5% |
| 成都 | 9 | 2.3% |

注：一个多城市职位会同时计入多个城市，比例不可相加。

## 技术方向分布

### 按职位标题识别的平台方向

| 方向 | 职位记录数 | 观察 |
|---|---:|---|
| Android | 121 | 最大的明确平台方向，覆盖抖音、TikTok、剪映、飞书、豆包和移动 OS |
| iOS | 91 | 业务客户端、基础技术、AI 国际化、音视频和输入法需求都较多 |
| 移动 OS / 系统 / 端智能 | 59 | Framework、驱动、内核、系统服务、智能硬件、端侧推理 |
| 桌面 / PC | 14 | 飞书 Agent、TikTok、剪映/CapCut、豆包输入法等 |
| HarmonyOS / 鸿蒙 | 3 | 标题直接标明的专项职位，JD 中提到鸿蒙的职位更多 |
| Unity | 2 | 直播和互动类客户端 |
| AI / Agent / 大模型 / 端智能 | 67 | 标题明确标注的直接相关岗位 |

### 按完整 JD 识别的能力主题

| 能力主题 | 命中职位数 | 典型工作 |
|---|---:|---|
| 基础架构 / 性能 / 研发效能 | 285 | 架构演进、启动/内存/功耗、稳定性、CI/CD、工具链、质量防劣化 |
| AI / Agent | 176 | Agent Runtime、AI 应用、端侧模型、工具调用、研发 Agent、评测 |
| 移动 OS / 端侧系统 | 144 | Android Framework、Linux/RTOS、驱动、系统服务、端云协同 |
| Android | 170 | Java/Kotlin、SDK/Framework、应用架构、性能与稳定性 |
| iOS | 122 | Swift/Objective-C、Runtime、UIKit/AppKit、架构与适配 |
| 多媒体 | 94 | 音视频、剪辑、播放器、实时通信、图形与渲染 |
| 安全 / 风控 | 46 | 权限、沙箱、隐私、防护、反作弊、Agent 安全 |
| 桌面 / PC | 43 | Windows/macOS、C/C++、Electron、系统集成、桌面 Agent |
| HarmonyOS | 18 | 鸿蒙应用、跨端适配或系统能力 |

这些主题互相重叠。例如“豆包手机助手 Android”可以同时命中 Android、AI、移动 OS、性能和基础架构。

## 产品与团队分布

| 产品或团队关键词 | 命中职位数 | 主要方向 |
|---|---:|---|
| 抖音 | 77 | 业务客户端、搜索、直播、开放平台、基础架构、AI Agent |
| TikTok | 45 | 国际化业务、增长、电商、基础技术、AI Coding |
| 飞书 | 41 | Android/iOS/桌面、妙记、Agent Doctor/Sandbox/Computer Use |
| 豆包手机助手 | 39 | Android、移动 OS、系统能力、智能体、端侧 AI |
| 剪映 / CapCut | 26 | Android/iOS/桌面、多媒体、AI 剪辑、Agent |
| 电商 / TikTok Shop | 22 | Android/iOS、跨端、交易与增长 |
| 直播 | 22 | 移动端、Unity、音视频、互动体验 |
| 今日头条 | 18 | Android/iOS、基础架构、体验与增长 |
| 番茄 | 15 | 小说、短剧、音乐等移动客户端 |
| PICO | 5 | XR、系统与客户端基础能力 |
| 火山引擎 | 3 | RTC、云手机等客户端技术 |

## 代表岗位与完整要求信号

以下岗位覆盖普通业务客户端、基础技术、跨平台、桌面 Agent、移动 OS 和端侧推理。职责与要求均来自本次调研时仍可打开的字节官网详情页。

| 代表岗位 | 方向 | 职责和技能信号 |
|---|---|---|
| [Android开发工程师-抖音开放平台](https://jobs.bytedance.com/experienced/position/7612953267271813381/detail)（A56424） | Android + Agent | Kotlin、Android 主流框架与 Framework；负责小程序、开放平台 SDK 和抖音 AI 智能体；要求理解 Agent、MCP、Skills、Prompt Engineering、微调对齐；实际 Agent 使用、微调或推理优化加分 |
| [iOS开发工程师-抖音搜索](https://jobs.bytedance.com/experienced/position/7540973405890496775/detail)（A07516） | iOS + 端智能 | Objective-C Runtime、内存管理、iOS 版本适配、商用产品和架构设计；负责 LLM 端侧部署与应用；端智能、跨端和动态化经验优先 |
| [Android研发工程师（基础技术方向）-剪映](https://jobs.bytedance.com/experienced/position/7451942410281568520/detail)（A117873） | Android 基础技术 | Java/Kotlin、Android 框架、数据结构与算法；质量和容灾、架构防劣化、性能体验、构建工具与 CI/CD；要求定位稳定性和底层疑难问题，多媒体经验加分 |
| [高级iOS研发工程师（AI国际化）-Flow](https://jobs.bytedance.com/experienced/position/7293404574362585371/detail)（A108000） | iOS AI 应用 | 3 年以上，Objective-C/Swift、iOS 底层与架构；多模态问答等 AI 产品；SwiftUI、Compose、跨端 AI 开发经验优先 |
| [客户端开发工程师（AI应用框架方向）-Cross Platform](https://jobs.bytedance.com/experienced/position/7639625187022899461/detail)（A182671A） | 跨平台 AI 框架 | 3 年以上 Android/iOS；系统机制、MVVM/MVP、性能与复杂模块设计；Flutter/React Native/小程序框架优先，大模型应用、语音交互或推荐实践加分 |
| [资深AI Agent研发工程师-抖音研发](https://jobs.bytedance.com/experienced/position/7667780409602050309/detail)（A109534） | 客户端 Agent Infra | 3 年以上；Android/iOS/Web 至少一种；上下文、任务拆解、工具调用、执行控制、结果验证；建设 Agent Runtime、Workflow、Evaluation、Skills/CLI、自动验证；D2C/UX、Diagnosis、Bugfix、CI/CD 加分 |
| [AI Agent研发工程师-移动OS](https://jobs.bytedance.com/experienced/position/7668227613516630325/detail)（A219847） | Agent Infra / Eval | Python，并掌握 Go/Node.js/TypeScript 至少一种；Agent Loop、ReAct、Plan-and-Execute；评测、Agentic Search、知识库、自进化闭环；Multi-Agent、RAG、MCP、Function Calling、AI Coding 加分 |
| [智能体开发工程师（性能优化方向）-移动OS](https://jobs.bytedance.com/experienced/position/7662959992987846917/detail)（A43426） | 性能 Agent | SQL、Python 或 Go，数据分析、机器学习、LLM 与 Agent；负责性能优化 Agent，并与客户端、QA 联调和排障，偏服务端与数据驱动落地 |
| [桌面端Agent Doctor研发工程师/专家-飞书](https://jobs.bytedance.com/experienced/position/7498633801573402887/detail)（A06575） | 桌面 OS Agent | 3 年以上桌面开发；C/C++、Windows/macOS 系统原理；Visual Studio、WinDbg/Sysinternals、Objective-C/Swift、AppKit、Instruments/LLDB；通过内核驱动做行为管控与权限收敛，防范幻觉、恶意 Agent 和 Prompt 注入 |
| [RTOS系统工程师（推理方向）-移动OS](https://jobs.bytedance.com/experienced/position/7612556737870514485/detail)（A219312） | 端侧推理 / 嵌入式 | 4 年以上 RTOS/内核或嵌入式；C/C++、TFLM/推理引擎、量化/裁剪/算子融合/SIMD、NPU/DSP；交叉编译、CMake、JTAG/GDB；优化时延、内存和功耗并建设 Profiling/Trace/回归基线 |
| [豆包语音大模型Mac研发工程师-豆包输入法](https://jobs.bytedance.com/experienced/position/7561790078470260997/detail)（A71396A） | macOS + 大模型 | Swift/Objective-C、Mac/iOS 系统特性、多进程/多线程、网络、文件与 UI；负责 Mac 客户端和大模型功能，独立 App 或开源项目经验优先 |

## AI / Agent 客户端岗位子集

67 条标题直接相关职位形成了几类清晰方向：

| 方向 | 代表职位 | 核心能力 |
|---|---|---|
| 客户端业务中的 AI 功能 | 抖音开放平台 AI 智能体、剪映 AI 剪辑、Flow AI 国际化、豆包语音大模型客户端 | 原生客户端、架构、体验和稳定性，加模型 API、流式交互和端侧部署 |
| Agent Runtime / Infra | 抖音资深 AI Agent、移动 OS AI Agent、TikTok Android AI Agent | Context、Memory、Skills/MCP、Tool Calling、执行控制、Checkpoint、Evaluation |
| AI Coding / 研发效能 | TikTok AI Coding 架构师、Android DevOps 智能化、抖音 Bugfix/Diagnosis Agent | 客户端工程链路、代码理解、CLI/Skills、CI/CD、自动验证、质量平台 |
| 桌面与 Computer Use | 飞书 Agent Doctor、Agent Sandbox、Computer Use Agent、Agent 安全 PC 客户端 | C/C++、Windows/macOS、权限和沙箱、系统 API、UI 自动化、安全审计 |
| 移动 OS / Agent Phone | 豆包手机助手、AI 应用架构师、智能体性能优化 | Android Framework/Linux、系统服务、工具与应用控制、端云协同、性能 |
| 端侧模型与推理 | RTOS 推理、端智能、语音大模型端侧研发 | C/C++、推理 Runtime、量化、算子、NPU/GPU/DSP、内存/功耗/时延 |

值得注意的是，字节的“Agent 岗”不全是客户端开发：例如性能优化 Agent 更偏 Python/Go、数据与服务端；端侧推理则要求 RTOS/C++ 和硬件知识。投递时应按技术栈拆分，而不是只看标题里有没有 Agent。

## 共性技能要求

### Android

- Java/Kotlin、Android SDK、组件与生命周期、主流架构和设计模式。
- Android Framework、Binder/IPC、进程线程、内存和系统服务；OS/豆包手机助手岗位的权重明显更高。
- 启动、内存、功耗、网络、存储、渲染、Crash/ANR 的分析与治理。
- 构建系统、CI/CD、研发工具、架构防劣化和复杂问题定位。

### iOS / macOS

- Swift、Objective-C、Runtime、内存管理、系统版本适配和架构设计。
- UIKit/SwiftUI；桌面岗位进一步要求 AppKit、多进程、文件、网络和系统集成。
- Instruments、LLDB、otool 等性能与故障诊断能力。

### Windows / 桌面

- C/C++、跨平台桌面架构、进程/线程、虚拟内存、文件系统和网络。
- Visual Studio、WinDbg、Sysinternals；macOS 侧需要 Objective-C/Swift 和 AppKit。
- Agent 场景额外强调沙箱、权限收敛、恶意工具行为与 Prompt Injection 防护。

### 移动 OS / 端侧推理

- C/C++，Linux/RTOS/Android Framework，调度、内存、同步、中断和驱动。
- 推理 Runtime、TFLM/ONNX Runtime/自研引擎、量化、裁剪、算子融合和 SIMD。
- SoC/NPU/DSP/GPU、缓存、总线、DMA，交叉编译和硬件调试。
- 用 Profiling、Trace 和 Baseline 管理时延、内存、功耗及回归。

### AI / Agent

- 结构化输出、Function Calling、MCP、Skills、CLI 和工具契约。
- Context Engineering、Memory、RAG、任务拆解、Planner/Executor、ReAct、Plan-and-Execute。
- Agent Runtime、状态机、执行控制、重试/超时/幂等、结果验证和失败恢复。
- 轨迹采集、Golden Tasks、模型裁判与确定性校验、回归测试和线上指标。
- Python 是最通用的补充语言；Agent 平台岗常再要求 Go、Node.js 或 TypeScript。

### 所有客户端方向共有

- 数据结构、算法、操作系统、网络和并发基础。
- 架构抽象、复杂问题定位、性能稳定性、代码质量和技术文档。
- 产品意识、跨团队协作和将技术方案完整交付到业务的能力。

## 客户端工程师的匹配与转型建议

| 目标方向 | 现有客户端能力可复用 | 需要补齐 | 难度 |
|---|---|---|---:|
| 普通业务客户端 / 基础技术 | 原生栈、架构、性能、稳定性、工程体系 | 对应产品领域经验，多媒体/跨端等专项能力 | 低 |
| AI 原生客户端 | UI、异步、网络、生命周期、质量和体验 | 流式模型交互、Structured Output、Tool Calling、基础 Eval | 低至中 |
| 客户端 Agent / 研发 Agent | 工程链路、状态机、CI/CD、调试和自动化 | Agent Runtime、MCP/Skills、Context、Workflow、轨迹与评测 | 中 |
| OS / Agent Phone / Computer Use | Framework、IPC、权限、后台任务、系统 API | Planner/Executor、工具控制、安全沙箱、端云状态和长任务恢复 | 中 |
| 端侧推理性能 | 性能、内存、功耗、JNI/NDK、设备适配 | C++、推理引擎、量化/算子、NPU/GPU/DSP、模型指标 | 中高 |
| Agent 模型与后训练 | 产品和端上场景理解 | PyTorch、数据构造、SFT/DPO/GRPO、Reward、训练和论文能力 | 高 |

对 Android 客户端工程师，建议的投递顺序是：

1. Android/iOS AI 应用、客户端 AI 框架、抖音/剪映/豆包的 AI 原生客户端。
2. 抖音客户端 Agent Infra、AI Coding、Bugfix/Diagnosis Agent 和研发效能方向。
3. 豆包手机助手、移动 OS、Computer Use 和端云协同方向。
4. 补足 C++ 与推理栈后，再投端侧推理、RTOS、算子和模型性能岗位。
5. 纯模型训练/后训练岗应视为另一条职业路径，不是客户端转 Agent 的必经步骤。

## 三年内最核心的竞争力

> **把不确定的模型能力，工程化为端上可执行、可打断、可恢复、可评测且权限可控的任务闭环。**

从字节这 397 条岗位，尤其 67 条直接 AI/Agent 职位看，最有持续价值的不是某个短期框架，而是四类系统能力：

1. **客户端与 OS 深度。** 能处理生命周期、并发、性能、功耗、弱网、后台、权限和跨设备状态，而不是只做模型聊天界面。
2. **Agent Runtime。** 能把目标转成显式状态、工具契约和可验证结果，并处理 Context、Memory、Checkpoint、超时、重试、回滚和 Human-in-the-loop。
3. **Eval 与可观测性。** 能保存完整 Trace，建设回归任务集，量化任务完成率、工具成功率、人工接管率、P95 延迟和成本，并从轨迹定位失败环节。
4. **安全与控制。** 能实施最小权限、高风险操作确认、沙箱、凭证隔离、Prompt Injection 防护和审计，让 Agent 可以接触真实文件、账号和系统 API。

这四项会跨模型、跨框架和跨平台保值。Prompt、某一个 Agent 框架或某一个模型 API 会快速变化，但端上执行闭环、性能、权限、安全、评测和故障恢复不会消失。

## 推荐作品项目

做一个“Android 系统任务 Agent”，比再做一个聊天机器人更贴近字节当前 JD：

- Kotlin/Compose 客户端，支持流式展示、任务进度、确认/接管/取消、失败解释和断点恢复。
- 使用显式状态图实现 Planner/Executor，通过 MCP 或清晰 Tool Schema 接入日历、文件、通知、相册和搜索等 8 至 12 个工具。
- 高风险工具二次确认；工具权限按任务收敛；记录完整审计日志。
- 本地小模型做意图分类或敏感信息过滤，复杂推理路由云端；支持弱网降级和端云状态同步。
- 实现 Checkpoint、幂等、超时、重试、Loop Detection 和结果验证。
- 建设至少 100 条 Golden Tasks，输出任务完成率、工具成功率、人工接管率、P95 延迟、内存与功耗，并展示版本间提升。

这个项目能同时证明 Android 工程、Agent Runtime、端云协同、Eval、安全和性能能力，覆盖字节客户端 AI 岗位的最大交集。

## 全部 397 条当前在招职位索引

以下为官网 `研发 - 客户端` 类目在调研时返回的全部有效职位记录。排序沿用官网采集顺序；标题链接指向官方详情页。

| # | 职位 | 地点 | 职位 ID |
|---:|---|---|---|
| 1 | [iOS开发工程师-抖音搜索](https://jobs.bytedance.com/experienced/position/7540973405890496775/detail) | 深圳 | A07516 |
| 2 | [iOS开发工程师-飞书](https://jobs.bytedance.com/experienced/position/7260387256849303869/detail) | 深圳 | A219307 |
| 3 | [iOS研发工程师（商业化方向） - 剪映](https://jobs.bytedance.com/experienced/position/7076456699083540750/detail) | 深圳 | J7WLL |
| 4 | [Unity客户端开发工程师-抖音直播（北京/上海/深圳）](https://jobs.bytedance.com/experienced/position/7412954309808097562/detail) | 深圳 | A47336 |
| 5 | [Android研发工程师（基础技术方向）-剪映（北京）](https://jobs.bytedance.com/experienced/position/7451942410281568520/detail) | 北京 | A117873 |
| 6 | [Android开发工程师-抖音开放平台](https://jobs.bytedance.com/experienced/position/7612953267271813381/detail) | 深圳 | A56424 |
| 7 | [Android研发工程师（AI剪辑）-剪映CapCut（深圳/广州）](https://jobs.bytedance.com/experienced/position/7537316360188856584/detail) | 深圳 | A43857 |
| 8 | [客户端开发工程师（SaaS方向）-抖音电商](https://jobs.bytedance.com/experienced/position/7657410041613437189/detail) | 上海 | A117978 |
| 9 | [Android开发工程师-豆包手机助手（深圳）](https://jobs.bytedance.com/experienced/position/7426683031391947035/detail) | 深圳 | A232123 |
| 10 | [端智能算法工程师-今日头条](https://jobs.bytedance.com/experienced/position/6995052974062045470/detail) | 深圳 | DLQ2 |
| 11 | [高级显示驱动工程师-移动OS（北京/深圳）](https://jobs.bytedance.com/experienced/position/7506356839475808519/detail) | 北京 | A103085 |
| 12 | [多端互联软件专家-豆包手机助手](https://jobs.bytedance.com/experienced/position/7552738940403730695/detail) | 深圳 | A178131 |
| 13 | [Android研发工程师-抖音搜索](https://jobs.bytedance.com/experienced/position/7540973405765732626/detail) | 深圳 | A65217 |
| 14 | [Android/iOS研发工程师（基础业务）-今日头条](https://jobs.bytedance.com/experienced/position/7085750097892903175/detail) | 深圳 | WFJL |
| 15 | [Android研发工程师（商业化方向）-剪映](https://jobs.bytedance.com/experienced/position/7076456054511470862/detail) | 深圳 | TCLL |
| 16 | [Android/iOS开发工程师（悟空浏览器）-今日头条](https://jobs.bytedance.com/experienced/position/7076455628076681479/detail) | 深圳 | 7LL |
| 17 | [高级Android开发工程师 — 剪映/相机](https://jobs.bytedance.com/experienced/position/6937965541622368549/detail) | 深圳 | F8L1 |
| 18 | [iOS资深研发工程师-TikTok搜索](https://jobs.bytedance.com/experienced/position/7218048603998177591/detail) | 上海 | A188402 |
| 19 | [Android研发工程师-抖音基础产品-深圳](https://jobs.bytedance.com/experienced/position/7034812003154610468/detail) | 深圳 | JXN4P |
| 20 | [资深AI Coding架构师（客户端方向）-TikTok](https://jobs.bytedance.com/experienced/position/7633819915536009525/detail) | 上海 | A55443 |
| 21 | [iOS研发工程师（基础技术方向）-剪映（深圳）](https://jobs.bytedance.com/experienced/position/7076456699082623246/detail) | 深圳 | JACLL |
| 22 | [iOS研发工程师 - 抖音即时通讯-成都](https://jobs.bytedance.com/experienced/position/6826204175186823438/detail) | 成都 | R3T51 |
| 23 | [客户端开发工程师-飞书视频会议](https://jobs.bytedance.com/experienced/position/7527942732939217160/detail) | 上海 | A228822 |
| 24 | [Android/iOS开发工程师-小荷健康](https://jobs.bytedance.com/experienced/position/7340495604534397211/detail) | 深圳 | A02883A |
| 25 | [RTOS系统工程师（推理方向） - 移动OS](https://jobs.bytedance.com/experienced/position/7612556737870514485/detail) | 北京、上海 | A219312 |
| 26 | [Android研发工程师（基础技术方向）-剪映（广州）](https://jobs.bytedance.com/experienced/position/7076456140040833294/detail) | 广州 | K9LL |
| 27 | [游戏客户端开发（生活模拟游戏）-江南工作室 - 江南工作室](https://jobs.bytedance.com/experienced/position/7664894332651587845/detail) | 杭州 | A108659A |
| 28 | [高级iOS研发工程师（AI国际化）-Flow](https://jobs.bytedance.com/experienced/position/7293404574362585371/detail) | 北京 | A108000 |
| 29 | [Agent技术专家-剪映CapCut（深圳/广州）](https://jobs.bytedance.com/experienced/position/7601085104937011461/detail) | 深圳 | A120971 |
| 30 | [Android高级开发工程师-TikTok搜索](https://jobs.bytedance.com/experienced/position/7215531027723323705/detail) | 上海 | L9626 |
| 31 | [资深AI Agent研发工程师 - 抖音研发](https://jobs.bytedance.com/experienced/position/7667780409602050309/detail) | 北京、深圳、上海 | A109534 |
| 32 | [游戏资深客户端开发工程师（科幻射击项目）-江南工作室](https://jobs.bytedance.com/experienced/position/7602210238834854197/detail) | 杭州 | A83772 |
| 33 | [桌面端Agent Doctor研发工程师/专家 - 飞书](https://jobs.bytedance.com/experienced/position/7498633801573402887/detail) | 北京 | A06575 |
| 34 | [iOS开发工程师-今日头条](https://jobs.bytedance.com/experienced/position/6833754853023992072/detail) | 深圳 | HT61 |
| 35 | [GPU性能优化工程师-移动OS（北京/上海）](https://jobs.bytedance.com/experienced/position/7613984199447939381/detail) | 上海 | A144277 |
| 36 | [Web Spatial SDK工程师-移动OS](https://jobs.bytedance.com/experienced/position/7616710323220072757/detail) | 上海 | A135734 |
| 37 | [前端/跨端/客户端开发工程师-番茄小说/红果短剧（上海）](https://jobs.bytedance.com/experienced/position/7591778590273292549/detail) | 上海 | A11807A |
| 38 | [C++开发工程师-飞书](https://jobs.bytedance.com/experienced/position/7381750021450041638/detail) | 北京 | A170157 |
| 39 | [浏览器高级开发工程师-PICO浏览器](https://jobs.bytedance.com/experienced/position/7553150194834606354/detail) | 北京 | A10530 |
| 40 | [渲染引擎（高级）开发工程师-Cross Platform](https://jobs.bytedance.com/experienced/position/7299392609318013194/detail) | 上海 | A49690 |
| 41 | [通信AI/ML Infra工程师-豆包手机助手（北京/深圳）](https://jobs.bytedance.com/experienced/position/7552737765198514439/detail) | 北京 | A79621 |
| 42 | [跨平台框架开发工程师-Cross Platform](https://jobs.bytedance.com/experienced/position/7408551579417594163/detail) | 上海 | A197015 |
| 43 | [Android开发工程师-豆包手机助手](https://jobs.bytedance.com/experienced/position/7538318821451368722/detail) | 北京 | A22975 |
| 44 | [iOS开发（高级）工程师 - 音乐（北京）](https://jobs.bytedance.com/experienced/position/6999863757632358669/detail) | 北京 | NH32 |
| 45 | [RTOS系统内核工程师 - 移动OS](https://jobs.bytedance.com/experienced/position/7612557640941619461/detail) | 北京 | A258471 |
| 46 | [高级iOS开发工程师-飞书](https://jobs.bytedance.com/experienced/position/7301896021151435046/detail) | 北京 | A92695 |
| 47 | [高级触控驱动工程师-豆包手机助手（北京/深圳）](https://jobs.bytedance.com/experienced/position/7240021697020791100/detail) | 北京 | A156779 |
| 48 | [Android系统可观测工程师-豆包手机助手](https://jobs.bytedance.com/experienced/position/7655607643760216373/detail) | 北京 | A90573A |
| 49 | [Android XR开发工程师-移动OS](https://jobs.bytedance.com/experienced/position/7526846874306922759/detail) | 北京 | A111080A |
| 50 | [Andriod研发工程师（营收增长方向）-TikTok直播](https://jobs.bytedance.com/experienced/position/7517459608232298760/detail) | 北京 | A13199 |
| 51 | [端智能高级工程师/技术专家-产品研发和工程架构](https://jobs.bytedance.com/experienced/position/7281479395705407803/detail) | 北京 | A245769 |
| 52 | [AI Agent开发工程师（Android方向）-TikTok用户增长](https://jobs.bytedance.com/experienced/position/7644478185666038069/detail) | 上海 | A127133A |
| 53 | [GPU渲染优化专家-移动OS](https://jobs.bytedance.com/experienced/position/7600390087989397765/detail) | 北京 | A93048 |
| 54 | [Android开发工程师 — 抖音直播](https://jobs.bytedance.com/experienced/position/6937960953954912525/detail) | 广州 | J7WP |
| 55 | [Android开发工程师 — 抖音直播](https://jobs.bytedance.com/experienced/position/7320229776819505458/detail) | 深圳 | A57343 |
| 56 | [iOS资深研发工程师-TikTok研发](https://jobs.bytedance.com/experienced/position/7644763620393371909/detail) | 北京 | A122519A |
| 57 | [系统性能交付工程师-豆包手机助手（北京/深圳）](https://jobs.bytedance.com/experienced/position/7606546504367573253/detail) | 北京 | A73776 |
| 58 | [系统性能功耗架构师-移动OS](https://jobs.bytedance.com/experienced/position/7592500692354173189/detail) | 北京 | A208052 |
| 59 | [iOS高级开发工程师-TikTok直播](https://jobs.bytedance.com/experienced/position/7179543424487704889/detail) | 北京 | A1762 |
| 60 | [多媒体SDK研发工程师（Android、iOS）-视频与边缘](https://jobs.bytedance.com/experienced/position/7517129761077807367/detail) | 北京 | A113475A |
| 61 | [客户端开发工程师（SaaS方向）-抖音电商](https://jobs.bytedance.com/experienced/position/7657410042866796805/detail) | 北京 | A46900B |
| 62 | [C++开发工程师-飞书](https://jobs.bytedance.com/experienced/position/7661903689476524341/detail) | 深圳 | A258997A |
| 63 | [鸿蒙/安卓客户端开发工程师-智能创作（北京）](https://jobs.bytedance.com/experienced/position/7539902051792472338/detail) | 北京 | A140982A |
| 64 | [音视频体验优化工程师-抖音直播](https://jobs.bytedance.com/experienced/position/7487807153844357394/detail) | 上海 | A240246 |
| 65 | [客户端研发工程师（内容生态）-剪映CapCut（广州/深圳）](https://jobs.bytedance.com/experienced/position/7076454676577208612/detail) | 深圳 | MBLL |
| 66 | [桌面端Agent Sandbox研发工程师/专家-飞书](https://jobs.bytedance.com/experienced/position/7652282721662765317/detail) | 杭州 | A115041B |
| 67 | [高级BSP系统工程师-豆包手机助手（北京/深圳）](https://jobs.bytedance.com/experienced/position/7307540546040645925/detail) | 北京 | A21394 |
| 68 | [Android系统功耗优化工程师-移动OS（北京/上海）](https://jobs.bytedance.com/experienced/position/7628881134017366325/detail) | 北京 | A184209 |
| 69 | [内核Leader-移动OS（北京/上海）](https://jobs.bytedance.com/experienced/position/7614021795683060021/detail) | 北京 | A160347A |
| 70 | [Android Framework开发工程师-移动OS（北京/深圳）](https://jobs.bytedance.com/experienced/position/7480100476046887176/detail) | 北京 | A133541 |
| 71 | [Android研发工程师（内容生态）-剪映（广州/深圳）](https://jobs.bytedance.com/experienced/position/7076450689543194888/detail) | 深圳 | EBLL |
| 72 | [端侧豆包大模型工程专家（嵌入式AI/端到端语音方向）-Data语音](https://jobs.bytedance.com/experienced/position/7654477566610360581/detail) | 深圳 | A95111A |
| 73 | [豆包语音大模型iOS研发工程师-豆包输入法](https://jobs.bytedance.com/experienced/position/7647445328401107253/detail) | 北京 | A171666 |
| 74 | [游戏性能优化与特性SE - 移动OS](https://jobs.bytedance.com/experienced/position/7667547393193920821/detail) | 北京、深圳 | A150480 |
| 75 | [iOS开发工程师-抖音直播](https://jobs.bytedance.com/experienced/position/7164661807914879268/detail) | 北京 | K1896 |
| 76 | [音视频体验优化工程师-抖音直播](https://jobs.bytedance.com/experienced/position/7472218940479998215/detail) | 杭州 | A181356A |
| 77 | [端安全研发专家-国际电商](https://jobs.bytedance.com/experienced/position/7408064698410109194/detail) | 杭州 | A128654A |
| 78 | [高级底层系统工程师/专家-移动OS（北京/深圳）](https://jobs.bytedance.com/experienced/position/7605870884654532869/detail) | 北京 | A131304A |
| 79 | [桌面端Agent Sandbox研发工程师/专家-飞书](https://jobs.bytedance.com/experienced/position/7652292029668378885/detail) | 北京 | A45726 |
| 80 | [客户端安全风控工程师-Data](https://jobs.bytedance.com/experienced/position/7417662994887330074/detail) | 深圳 | A141128 |
| 81 | [高级Video软件开发工程师-移动OS（北京/上海）](https://jobs.bytedance.com/experienced/position/7628535364558801157/detail) | 北京 | A03456A |
| 82 | [TikTok客户端研发工程师（开放平台方向）-Android](https://jobs.bytedance.com/experienced/position/7646640291895085365/detail) | 北京 | A56920B |
| 83 | [Android研发工程师-抖音即时通讯-成都](https://jobs.bytedance.com/experienced/position/7161855718948669732/detail) | 成都 | V8298 |
| 84 | [AI Coding架构师（Android方向）-TikTok（北京/上海）](https://jobs.bytedance.com/experienced/position/7645161221637523765/detail) | 北京 | A157382A |
| 85 | [高级Android开发工程师-AI Music](https://jobs.bytedance.com/experienced/position/7622953967484356917/detail) | 上海 | A51618 |
| 86 | [Camera HAL开发工程师-移动OS（北京/上海）](https://jobs.bytedance.com/experienced/position/7288232570540902714/detail) | 北京 | A216822A |
| 87 | [Android开发工程师-今日头条](https://jobs.bytedance.com/experienced/position/6972074699275372837/detail) | 深圳 | J129P |
| 88 | [客户端研发工程师-流量与内容（端技术）](https://jobs.bytedance.com/experienced/position/6852148282179193095/detail) | 上海 | 3TC1 |
| 89 | [客户端研发工程师-TikTok Shop](https://jobs.bytedance.com/experienced/position/7539921545898215688/detail) | 上海 | A15701 |
| 90 | [Android Framework开发工程师-移动OS](https://jobs.bytedance.com/experienced/position/7584758047997692165/detail) | 北京 | A97320 |
| 91 | [数据智能（大模型）工程师-豆包手机助手](https://jobs.bytedance.com/experienced/position/7551745002034006279/detail) | 北京 | A143404 |
| 92 | [桌面端Computer Use Agent研发工程师/专家-飞书](https://jobs.bytedance.com/experienced/position/7652284504881023237/detail) | 杭州 | A81389B |
| 93 | [RTC视频工程开发工程师-视频与边缘](https://jobs.bytedance.com/experienced/position/7544983430413863175/detail) | 上海 | A156902 |
| 94 | [端侧豆包大模型工程专家（嵌入式AI/端到端语音方向）-Data语音](https://jobs.bytedance.com/experienced/position/7654476503867083061/detail) | 北京 | A129223 |
| 95 | [系统优化工程师-豆包手机助手（北京/深圳）](https://jobs.bytedance.com/experienced/position/7508697611684169991/detail) | 北京 | A134681A |
| 96 | [高级Android/iOS/跨端开发工程师-番茄小说/红果短剧/番茄畅听（北京）](https://jobs.bytedance.com/experienced/position/7486392430570244360/detail) | 北京 | A217356 |
| 97 | [Android开发工程师-飞书](https://jobs.bytedance.com/experienced/position/7290760152125311291/detail) | 深圳 | A165285A |
| 98 | [客户端安全工程师](https://jobs.bytedance.com/experienced/position/7085989462035876127/detail) | 深圳 | UKJL |
| 99 | [Android研发工程师（编译与研发体验）-产品研发和工程架构](https://jobs.bytedance.com/experienced/position/7633849420694014213/detail) | 上海 | A203500 |
| 100 | [iOS开发工程师-抖音生活服务](https://jobs.bytedance.com/experienced/position/7604851481606424885/detail) | 北京 | A172184A |
| 101 | [iOS客户端研发工程师-豆包](https://jobs.bytedance.com/experienced/position/7312383578535610661/detail) | 上海 | A143684 |
| 102 | [Android开发工程师-飞书](https://jobs.bytedance.com/experienced/position/7298974377419213094/detail) | 北京 | A217325 |
| 103 | [iOS研发工程师-TikTok社交](https://jobs.bytedance.com/experienced/position/7637064916469418245/detail) | 北京 | A247992 |
| 104 | [Android开发工程师-抖音生活服务](https://jobs.bytedance.com/experienced/position/7604850249845655861/detail) | 北京 | A82119 |
| 105 | [AI全栈开发工程师-今日头条](https://jobs.bytedance.com/experienced/position/7293107106244446515/detail) | 深圳 | A187879 |
| 106 | [音频SDK开发工程师-音视频技术](https://jobs.bytedance.com/experienced/position/7628571885452183813/detail) | 深圳 | A209911C |
| 107 | [高级Wi-Fi软件开发工程师/专家-豆包手机助手（北京/深圳）](https://jobs.bytedance.com/experienced/position/7307202840459544859/detail) | 北京 | A22866 |
| 108 | [iOS研发工程师-抖省省APP](https://jobs.bytedance.com/experienced/position/7054839822021036324/detail) | 上海 | JH36V |
| 109 | [iOS开发工程师-抖音账号](https://jobs.bytedance.com/experienced/position/7309363046853265701/detail) | 深圳 | A02200 |
| 110 | [Android开发工程师-飞书](https://jobs.bytedance.com/experienced/position/7593314020180658437/detail) | 杭州 | A168429 |
| 111 | [iOS研发工程师-抖省省APP](https://jobs.bytedance.com/experienced/position/7064541915194263816/detail) | 成都 | 659V |
| 112 | [Android系统专家-移动OS](https://jobs.bytedance.com/experienced/position/7591469042994694453/detail) | 北京 | A188935 |
| 113 | [Android应用框架开发工程师-移动OS（北京/深圳）](https://jobs.bytedance.com/experienced/position/7571744918437284101/detail) | 北京 | A41445 |
| 114 | [Android开发工程师-飞书](https://jobs.bytedance.com/experienced/position/7266999012707043639/detail) | 杭州 | A35037 |
| 115 | [Android研发工程师-抖省省APP](https://jobs.bytedance.com/experienced/position/7064541920496929037/detail) | 上海 | J5N9V |
| 116 | [AI安全开发工程师-豆包手机助手（北京/深圳）](https://jobs.bytedance.com/experienced/position/7553615762339678482/detail) | 深圳 | A18673 |
| 117 | [客户端开发工程师（地理位置中台专项）-业务中台](https://jobs.bytedance.com/experienced/position/7152773730367899918/detail) | 深圳 | K5169 |
| 118 | [客户端Leader-TikTok](https://jobs.bytedance.com/experienced/position/7625887018905618693/detail) | 上海 | A173008A |
| 119 | [客户端研发工程师-抖音商城APP](https://jobs.bytedance.com/experienced/position/7514202740205144338/detail) | 北京 | A00067 |
| 120 | [Android客户端研发工程师-豆包](https://jobs.bytedance.com/experienced/position/7628067289137318197/detail) | 北京 | A175171A |
| 121 | [资深Android客户端工程师/架构师-飞书](https://jobs.bytedance.com/experienced/position/7596730424834738437/detail) | 北京 | A165201 |
| 122 | [客户端开发工程师（AI应用框架方向）-Cross Platform](https://jobs.bytedance.com/experienced/position/7639625187022899461/detail) | 北京 | A182671A |
| 123 | [系统架构设计师-移动OS](https://jobs.bytedance.com/experienced/position/7587250194090150197/detail) | 北京 | A87060 |
| 124 | [桌面端Computer Use Agent研发工程师/专家-飞书](https://jobs.bytedance.com/experienced/position/7652290911607474485/detail) | 北京 | A32884 |
| 125 | [AI全栈开发工程师-抖音](https://jobs.bytedance.com/experienced/position/7612557694127425797/detail) | 深圳 | A27920A |
| 126 | [iOS研发工程师-TikTok社交](https://jobs.bytedance.com/experienced/position/7628811321440209157/detail) | 北京 | A168036 |
| 127 | [iOS开发工程师（PGC）-TikTok](https://jobs.bytedance.com/experienced/position/7611360700836972853/detail) | 北京 | A56754C |
| 128 | [iOS开发工程师-飞书](https://jobs.bytedance.com/experienced/position/7289427278944078139/detail) | 杭州 | A154452 |
| 129 | [Android/iOS开发工程师-电商商业平台](https://jobs.bytedance.com/experienced/position/7265967272610498871/detail) | 北京 | A139511 |
| 130 | [客户端/资深客户端研发工程师-国际电商](https://jobs.bytedance.com/experienced/position/7490837597095692551/detail) | 深圳 | A221029 |
| 131 | [iOS开发工程师 — 抖音直播](https://jobs.bytedance.com/experienced/position/6937960384699828494/detail) | 广州 | B4WP |
| 132 | [客户端安全工程师](https://jobs.bytedance.com/experienced/position/7418127536007530779/detail) | 广州 | A92725 |
| 133 | [客户端研发工程师-抖音商城APP](https://jobs.bytedance.com/experienced/position/7600308485550115077/detail) | 杭州 | A45947 |
| 134 | [iOS高级开发工程师-TikTok（上海/杭州）](https://jobs.bytedance.com/experienced/position/7408017401781193011/detail) | 上海 | A50574 |
| 135 | [客户端研发工程师-抖音商城APP](https://jobs.bytedance.com/experienced/position/7600308398455720197/detail) | 上海 | A203375A |
| 136 | [高级iOS开发工程师-广告](https://jobs.bytedance.com/experienced/position/7328040317708962099/detail) | 北京 | A257591 |
| 137 | [Android/iOS开发工程师-番茄小说/番茄畅听/红果短剧](https://jobs.bytedance.com/experienced/position/7497816654937786631/detail) | 北京 | A09187 |
| 138 | [Android高级/资深研发工程师（架构方向）-TikTok（上海/杭州）](https://jobs.bytedance.com/experienced/position/7366562728272529690/detail) | 上海 | A232987A |
| 139 | [Android研发工程师-抖省省APP](https://jobs.bytedance.com/experienced/position/7054841465683724575/detail) | 成都 | JYT6V |
| 140 | [客户端研发工程师-抖音生活服务](https://jobs.bytedance.com/experienced/position/7628463830209136949/detail) | 成都 | A33100 |
| 141 | [iOS研发工程师-抖音增长-北京](https://jobs.bytedance.com/experienced/position/7306446160222439718/detail) | 北京 | A92733 |
| 142 | [C++开发工程师-飞书](https://jobs.bytedance.com/experienced/position/7278137065156823333/detail) | 广州 | A127688 |
| 143 | [Android开发工程师 - 国际社区](https://jobs.bytedance.com/experienced/position/7255245345037584695/detail) | 上海 | A45607 |
| 144 | [大前端开发工程师-番茄小说/红果短剧](https://jobs.bytedance.com/experienced/position/7644026027497031989/detail) | 深圳 | A232255A |
| 145 | [客户端开发工程师（搜索方向）-抖音电商](https://jobs.bytedance.com/experienced/position/7657410041981831477/detail) | 北京 | A56677A |
| 146 | [AI应用Android开发工程师 - 移动OS](https://jobs.bytedance.com/experienced/position/7543098455054010642/detail) | 上海 | A02397 |
| 147 | [客户端开发工程师-穿山甲](https://jobs.bytedance.com/experienced/position/7425520955953793306/detail) | 北京 | A258247 |
| 148 | [Android 研发工程师-国际化短视频商业化](https://jobs.bytedance.com/experienced/position/7212935810411645244/detail) | 北京 | M4878B |
| 149 | [iOS 研发工程师-国际化短视频商业化](https://jobs.bytedance.com/experienced/position/7251876580400662821/detail) | 北京 | A147925 |
| 150 | [大前端开发工程师-番茄小说/红果短剧](https://jobs.bytedance.com/experienced/position/7644028935898663173/detail) | 广州 | A143751 |
| 151 | [Android/iOS开发工程师-番茄小说/红果短剧](https://jobs.bytedance.com/experienced/position/7592466401806518581/detail) | 广州 | A14384 |
| 152 | [AI全栈开发工程师-今日头条](https://jobs.bytedance.com/experienced/position/7644032428525275445/detail) | 广州 | A10086 |
| 153 | [iOS开发工程师-广告（北京）](https://jobs.bytedance.com/experienced/position/7086649684450117918/detail) | 北京 | JYV6L |
| 154 | [高级系统安全工程师-移动OS（北京/深圳）](https://jobs.bytedance.com/experienced/position/7307073439575148827/detail) | 北京 | A176179A |
| 155 | [CPU调度优化工程师-移动OS（北京/上海）](https://jobs.bytedance.com/experienced/position/7628883435550460213/detail) | 北京 | A128944 |
| 156 | [客户端资深研发工程师（大模型AI方向）-TikTok搜索(北京/上海)](https://jobs.bytedance.com/experienced/position/7629295788983994677/detail) | 北京 | A52289 |
| 157 | [Android研发工程师（AI娱乐方向）-Flow](https://jobs.bytedance.com/experienced/position/7369434471131547955/detail) | 杭州 | A181675 |
| 158 | [Android/iOS研发工程师-基础体验（成都）](https://jobs.bytedance.com/experienced/position/7618100951123904821/detail) | 成都 | A188546A |
| 159 | [高级Video软件开发工程师-豆包手机助手](https://jobs.bytedance.com/experienced/position/7307533420471732489/detail) | 北京 | A141870B |
| 160 | [高级iOS开发工程师-TikTok社交](https://jobs.bytedance.com/experienced/position/7494539532538497287/detail) | 北京 | A129166 |
| 161 | [AI智能硬件客户端Leader - 移动OS](https://jobs.bytedance.com/experienced/position/7652557342109960501/detail) | 北京、上海 | A165466A |
| 162 | [TikTok客户端研发工程师-开放平台](https://jobs.bytedance.com/experienced/position/7647527261022046517/detail) | 上海 | A133559A |
| 163 | [Android研发工程师-抖音基础产品](https://jobs.bytedance.com/experienced/position/7319899734591228170/detail) | 成都 | A171606 |
| 164 | [C++客户端工程师-豆包](https://jobs.bytedance.com/experienced/position/7437072515455338760/detail) | 成都 | A232951 |
| 165 | [大前端基础技术专家-番茄小说/红果短剧](https://jobs.bytedance.com/experienced/position/7573963990185347333/detail) | 广州 | A106015 |
| 166 | [Android研发工程师（业务增长）-番茄小说/红果短剧](https://jobs.bytedance.com/experienced/position/7437076469639317767/detail) | 深圳 | A134415 |
| 167 | [高级Audio软件开发工程师-豆包手机助手（北京/深圳）](https://jobs.bytedance.com/experienced/position/7260377834082027835/detail) | 北京 | A66541 |
| 168 | [跨平台研发工程师（开发工具方向）-Cross Platform](https://jobs.bytedance.com/experienced/position/7322742189850954035/detail) | 杭州 | A209666 |
| 169 | [大前端开发工程师-番茄小说/红果短剧](https://jobs.bytedance.com/experienced/position/7644031289028970805/detail) | 北京 | A11865 |
| 170 | [移动端研发工程师（即梦AI）-剪映CapCut（北京/深圳）](https://jobs.bytedance.com/experienced/position/7538673241641994514/detail) | 北京 | A161762A |
| 171 | [客户端研发工程师（大模型方向）-火山引擎](https://jobs.bytedance.com/experienced/position/7496034891218864392/detail) | 北京 | A233873B |
| 172 | [Android/iOS开发工程师-番茄小说/红果短剧](https://jobs.bytedance.com/experienced/position/6704578203035371790/detail) | 深圳 | JLRL1 |
| 173 | [高级PC客户端开发工程师（基础剪辑方向） - 剪映CapCut](https://jobs.bytedance.com/experienced/position/7262325028573202725/detail) | 上海、深圳、广州 | A05625 |
| 174 | [iOS客户端研发工程师（AI娱乐方向）-Flow](https://jobs.bytedance.com/experienced/position/7351049105093609765/detail) | 上海 | A246577 |
| 175 | [资深iOS客户端工程师/iOS架构师-飞书](https://jobs.bytedance.com/experienced/position/7596731795386763525/detail) | 北京 | A63922 |
| 176 | [iOS开发工程师-抖音搜索](https://jobs.bytedance.com/experienced/position/7540970371530262802/detail) | 北京 | A132084 |
| 177 | [Android研发工程师（AI娱乐方向）-Flow](https://jobs.bytedance.com/experienced/position/7351048238541752586/detail) | 上海 | A03717A |
| 178 | [资深移动端研发效率工程师/架构师-飞书](https://jobs.bytedance.com/experienced/position/7597069216117705013/detail) | 北京 | A183383 |
| 179 | [豆包语音大模型Android研发工程师-豆包输入法](https://jobs.bytedance.com/experienced/position/7526735723162470664/detail) | 北京 | A253953 |
| 180 | [Android研发工程师-TikTok社交](https://jobs.bytedance.com/experienced/position/7622870631886080261/detail) | 北京 | A223214 |
| 181 | [Unity客户端开发工程师-抖音直播（北京/上海/深圳）](https://jobs.bytedance.com/experienced/position/7625916321725270325/detail) | 深圳 | A40600A |
| 182 | [客户端研发工程师-抖音生活服务](https://jobs.bytedance.com/experienced/position/7493367497509521672/detail) | 上海 | A116462 |
| 183 | [高级Android/iOS/跨端开发工程师-番茄小说/番茄畅听/红果短剧（上海）](https://jobs.bytedance.com/experienced/position/7585150345647851781/detail) | 上海 | A94385 |
| 184 | [Android开发工程师-广告（北京）](https://jobs.bytedance.com/experienced/position/7328052997165189413/detail) | 北京 | A27300 |
| 185 | [Android开发工程师-基础技术-今日头条](https://jobs.bytedance.com/experienced/position/7125618482822482189/detail) | 北京 | D5196 |
| 186 | [iOS客户端研发工程师-豆包](https://jobs.bytedance.com/experienced/position/7628067504472803589/detail) | 北京 | A169253 |
| 187 | [Android/iOS开发工程师-今日头条](https://jobs.bytedance.com/experienced/position/7592094363164641541/detail) | 北京 | A72896 |
| 188 | [Android开发工程师-豆包手机助手](https://jobs.bytedance.com/experienced/position/7307218449369188617/detail) | 北京 | A02610 |
| 189 | [资深前端研发工程师-豆包手机助手](https://jobs.bytedance.com/experienced/position/7569901350815025413/detail) | 上海 | A137994B |
| 190 | [前端开发工程师-抖音直播](https://jobs.bytedance.com/experienced/position/7366842076892612914/detail) | 北京 | A168048 |
| 191 | [客户端研发Leader](https://jobs.bytedance.com/experienced/position/7621591837291612469/detail) | 上海 | A224947 |
| 192 | [客户端开发工程师（底图渲染方向）-地理位置中台](https://jobs.bytedance.com/experienced/position/7085293458675616007/detail) | 深圳 | QDQL |
| 193 | [鸿蒙/安卓客户端开发工程师-智能创作（杭州）](https://jobs.bytedance.com/experienced/position/7600309061409999109/detail) | 杭州 | A116554 |
| 194 | [客户端研发工程师-抖音生活服务](https://jobs.bytedance.com/experienced/position/7493368290590050567/detail) | 北京 | A195261 |
| 195 | [客户端开发工程师（AI应用框架方向）-Cross Platform](https://jobs.bytedance.com/experienced/position/7488684731971422482/detail) | 杭州 | A197300 |
| 196 | [Android开发工程师（用户增长方向）-剪映CapCut（深圳/广州/北京）](https://jobs.bytedance.com/experienced/position/7005025077709228295/detail) | 深圳 | 81561 |
| 197 | [移动端基础架构工程师（Android/iOS）-飞书](https://jobs.bytedance.com/experienced/position/7596731496989100293/detail) | 北京 | A221099 |
| 198 | [iOS开发工程师-今日头条](https://jobs.bytedance.com/experienced/position/7295656882395760906/detail) | 北京 | N2031 |
| 199 | [Android/iOS开发工程师-Melolo/Fizzo](https://jobs.bytedance.com/experienced/position/7520221498343966983/detail) | 上海 | A207481 |
| 200 | [桌面端Agent Doctor研发工程师/专家-飞书](https://jobs.bytedance.com/experienced/position/7498634509778323730/detail) | 杭州 | A201031B |
| 201 | [客户端研发工程师-抖音研发](https://jobs.bytedance.com/experienced/position/7300815588849944859/detail) | 杭州 | A26300 |
| 202 | [AI应用移动端研发工程师（主框架）-剪映CapCut（深圳）](https://jobs.bytedance.com/experienced/position/7076450689585350920/detail) | 深圳 | LNLL |
| 203 | [Android/iOS开发工程师-小荷健康](https://jobs.bytedance.com/experienced/position/7090457256903723294/detail) | 北京 | JSRAL |
| 204 | [iOS开发工程师-基础技术-今日头条](https://jobs.bytedance.com/experienced/position/6713826941180315915/detail) | 深圳 | 7BH1 |
| 205 | [高级Android Framework开发工程师-豆包手机助手](https://jobs.bytedance.com/experienced/position/7307100601442240778/detail) | 北京 | A12827 |
| 206 | [Android资深研发工程师-抖音电商C端](https://jobs.bytedance.com/experienced/position/7031079939685320996/detail) | 杭州 | 4742 |
| 207 | [桌面端研发工程师-醒图（深圳/广州）](https://jobs.bytedance.com/experienced/position/7138398356012108068/detail) | 深圳 | V4101 |
| 208 | [高级Android开发工程师-飞书](https://jobs.bytedance.com/experienced/position/7564659918592493877/detail) | 杭州 | A178092 |
| 209 | [Android研发工程师-抖音搜索](https://jobs.bytedance.com/experienced/position/7540971591535134994/detail) | 北京 | A74324B |
| 210 | [Android研发工程师-TikTok社交](https://jobs.bytedance.com/experienced/position/7516399649277085959/detail) | 上海 | A225344 |
| 211 | [Android系统开发工程师-豆包手机助手](https://jobs.bytedance.com/experienced/position/7307098715947845925/detail) | 北京 | A207905 |
| 212 | [Rust/C++跨平台开发工程师-飞书](https://jobs.bytedance.com/experienced/position/7448895830365784338/detail) | 北京 | A69846 |
| 213 | [移动端研发工程师（智能创作模版方向） - TikTok研发](https://jobs.bytedance.com/experienced/position/7671221860320954629/detail) | 深圳、北京 | A121760A |
| 214 | [UE5游戏客户端（效能工具/资源管理） - 深圳射击项目](https://jobs.bytedance.com/experienced/position/7671153100699355397/detail) | 深圳 | A145765 |
| 215 | [AI Agent前端开发工程师 - 飞书](https://jobs.bytedance.com/experienced/position/7670388199460210949/detail) | 杭州、北京、深圳 | A44899A |
| 216 | [桌面端Agent Doctor研发工程师/专家 - 飞书](https://jobs.bytedance.com/experienced/position/7663177501307177221/detail) | 深圳 | A51932A |
| 217 | [蜂窝网络场景优化资深工程师/专家-豆包手机助手（北京/深圳）](https://jobs.bytedance.com/experienced/position/7553611569542170887/detail) | 北京 | A92712A |
| 218 | [Android研发工程师—搜索](https://jobs.bytedance.com/experienced/position/7067495964424177928/detail) | 深圳 | QGYV |
| 219 | [Android/iOS研发工程师（业务增长）-番茄小说/红果短剧](https://jobs.bytedance.com/experienced/position/7506800499749882119/detail) | 深圳 | A227595 |
| 220 | [Android高级/资深研发工程师（性能优化方向）-TikTok](https://jobs.bytedance.com/experienced/position/7164713026280442143/detail) | 上海 | E3154A |
| 221 | [客户端开发工程师-抖音支付](https://jobs.bytedance.com/experienced/position/7311305574917949734/detail) | 北京 | A83574 |
| 222 | [桌面端研发工程师（数据分析方向） - 飞书](https://jobs.bytedance.com/experienced/position/7670028630416673077/detail) | 杭州、北京、深圳 | A156184 |
| 223 | [桌面端Computer Use Agent研发工程师/专家 - 飞书](https://jobs.bytedance.com/experienced/position/7669804548663675141/detail) | 深圳 | A135645 |
| 224 | [桌面端Agent Sandbox研发工程师/专家 - 飞书](https://jobs.bytedance.com/experienced/position/7669804216405707061/detail) | 深圳 | A21389 |
| 225 | [AI Agent研发工程师 - 移动OS](https://jobs.bytedance.com/experienced/position/7668227613516630325/detail) | 北京、深圳 | A219847 |
| 226 | [Rust开发工程师 - 飞书](https://jobs.bytedance.com/experienced/position/7667464244774258997/detail) | 北京、深圳 | A217969A |
| 227 | [C++开发工程师 - 飞书](https://jobs.bytedance.com/experienced/position/7667463346081483061/detail) | 北京、深圳 | A205033 |
| 228 | [内存性能优化工程师 - 移动OS](https://jobs.bytedance.com/experienced/position/7662962847303616821/detail) | 北京 | A61086 |
| 229 | [智能体开发工程师（性能优化方向） - 移动OS](https://jobs.bytedance.com/experienced/position/7662959992987846917/detail) | 北京 | A43426 |
| 230 | [C++端到端语音大模型SDK架构师/专家-Data语音](https://jobs.bytedance.com/experienced/position/7654480833063782661/detail) | 北京 | A97762A |
| 231 | [C++端到端语音大模型SDK架构师/专家-Data语音](https://jobs.bytedance.com/experienced/position/7654480329168750901/detail) | 北京 | A216550 |
| 232 | [端侧豆包大模型工程专家（嵌入式AI/端到端语音方向）-Data语音](https://jobs.bytedance.com/experienced/position/7654477267607161093/detail) | 杭州 | A110413 |
| 233 | [客户端技术负责人-抖音](https://jobs.bytedance.com/experienced/position/7650442164874922245/detail) | 上海 | I1129 |
| 234 | [豆包语音大模型Android研发工程师 - Data语音](https://jobs.bytedance.com/experienced/position/7647448175657699589/detail) | 北京 | A05122 |
| 235 | [AI全栈工程师-抖音文娱](https://jobs.bytedance.com/experienced/position/7647439018758900021/detail) | 杭州 | A120426 |
| 236 | [TikTok客户端研发工程师（开放平台方向）-iOS](https://jobs.bytedance.com/experienced/position/7646640165402052917/detail) | 北京 | A142269 |
| 237 | [客户端研发工程师（视频内容方向）-抖音生活服务](https://jobs.bytedance.com/experienced/position/7644450196705020165/detail) | 北京 | A180819 |
| 238 | [资深客户端开发（AI游戏）-江南工作室](https://jobs.bytedance.com/experienced/position/7644043962023577861/detail) | 杭州 | A166722A |
| 239 | [客户端安全风控工程师-Data](https://jobs.bytedance.com/experienced/position/7642564619153000757/detail) | 杭州 | A54007A |
| 240 | [游戏资深客户端开发-心光工作室](https://jobs.bytedance.com/experienced/position/7641854781719742725/detail) | 杭州 | A182036 |
| 241 | [豆包语音大模型Android研发工程师-豆包输入法](https://jobs.bytedance.com/experienced/position/7639201125133207861/detail) | 上海 | A82283 |
| 242 | [移动端研发工程师（Android/iOS）-飞书妙记AI录音](https://jobs.bytedance.com/experienced/position/7637458213048781061/detail) | 上海 | A12782 |
| 243 | [PC客户端开发工程师（Agent安全方向）-飞书](https://jobs.bytedance.com/experienced/position/7636979760197716229/detail) | 杭州 | A132880A |
| 244 | [PC客户端开发工程师（Agent安全方向）-飞书](https://jobs.bytedance.com/experienced/position/7636718856203815173/detail) | 上海 | A150907 |
| 245 | [iOS高级研发工程师（性能优化）-Dev Infra](https://jobs.bytedance.com/experienced/position/7633846833312287029/detail) | 杭州 | A228021A |
| 246 | [虚拟机研发工程师-产品研发和工程架构](https://jobs.bytedance.com/experienced/position/7633842630049515781/detail) | 上海 | A170551A |
| 247 | [虚拟机研发工程师-产品研发和工程架构](https://jobs.bytedance.com/experienced/position/7633841397830027525/detail) | 北京 | A83039A |
| 248 | [端智能高级工程师/技术专家-产品研发和工程架构](https://jobs.bytedance.com/experienced/position/7633841013002340661/detail) | 上海 | A246359A |
| 249 | [C++客户端工程师-豆包](https://jobs.bytedance.com/experienced/position/7631423028618119477/detail) | 上海 | A39588 |
| 250 | [客户端自动化工具研发专家-Dev Infra](https://jobs.bytedance.com/experienced/position/7629562224098642181/detail) | 北京 | A203208A |
| 251 | [高级AI客户端研发工程师（隐私合规）-剪映CapCut（广州、深圳）](https://jobs.bytedance.com/experienced/position/7629348312303241525/detail) | 广州 | A118886 |
| 252 | [客户端开发工程师（货架AI应用方向）-产品研发和工程架构](https://jobs.bytedance.com/experienced/position/7628991241432893701/detail) | 杭州 | A164674 |
| 253 | [GPU驱动工程师-移动OS（北京/上海）](https://jobs.bytedance.com/experienced/position/7628882548761610501/detail) | 北京 | A170555 |
| 254 | [Android开发工程师（跨端方向）-TikTok泛架构（上海/深圳）](https://jobs.bytedance.com/experienced/position/7628828975835875589/detail) | 上海 | A125691 |
| 255 | [版本系统工程师-移动OS](https://jobs.bytedance.com/experienced/position/7628527533827262773/detail) | 北京 | A135498A |
| 256 | [系统平台化架构师-移动OS](https://jobs.bytedance.com/experienced/position/7628526013249833269/detail) | 北京 | A127849A |
| 257 | [系统DFX架构师-移动OS](https://jobs.bytedance.com/experienced/position/7628524378107463989/detail) | 北京 | A175303 |
| 258 | [iOS客户端研发工程师-豆包](https://jobs.bytedance.com/experienced/position/7628067904345049349/detail) | 上海 | A155328C |
| 259 | [Android客户端研发工程师-豆包](https://jobs.bytedance.com/experienced/position/7628066853769447685/detail) | 上海 | A12573 |
| 260 | [音频SDK开发工程师-音视频技术](https://jobs.bytedance.com/experienced/position/7626956724968704261/detail) | 上海 | A89908 |
| 261 | [高级iOS开发工程师-AI Music](https://jobs.bytedance.com/experienced/position/7626306331309639941/detail) | 上海 | A50302 |
| 262 | [AI应用客户端研发负责人（醒图）-剪映CapCut](https://jobs.bytedance.com/experienced/position/7623680386148714805/detail) | 深圳 | A40819 |
| 263 | [iOS开发工程师-飞书视频会议](https://jobs.bytedance.com/experienced/position/7621549436326922501/detail) | 上海 | A31588A |
| 264 | [跨平台框架开发工程师-Cross Platform](https://jobs.bytedance.com/experienced/position/7615957100012013877/detail) | 北京 | A241283A |
| 265 | [高级WiFi驱动工程师-移动OS](https://jobs.bytedance.com/experienced/position/7615185325552503045/detail) | 北京 | A110700A |
| 266 | [CPU调度优化工程师-移动OS（上海/深圳）](https://jobs.bytedance.com/experienced/position/7614023784504232245/detail) | 深圳 | A14394 |
| 267 | [内存优化工程师-移动OS（北京/上海）](https://jobs.bytedance.com/experienced/position/7614022756816947509/detail) | 上海 | A95382 |
| 268 | [Modem子系统/协议工程师-豆包手机助手（北京/深圳）](https://jobs.bytedance.com/experienced/position/7605898891439048965/detail) | 北京 | A177059A |
| 269 | [Telephony RIL Modem平台化架构师-豆包手机助手（北京/深圳）](https://jobs.bytedance.com/experienced/position/7605896624800794933/detail) | 北京 | A243548A |
| 270 | [外设驱动Leader-豆包手机助手（北京/深圳）](https://jobs.bytedance.com/experienced/position/7605887540331268405/detail) | 北京 | A198826 |
| 271 | [音频系统Leader-豆包手机助手（北京/深圳）](https://jobs.bytedance.com/experienced/position/7605883565874465029/detail) | 北京 | A256690 |
| 272 | [内核架构师-豆包手机助手](https://jobs.bytedance.com/experienced/position/7605871964582791477/detail) | 上海 | A216769A |
| 273 | [客户端技术负责人（Android/iOS）-TikTok生活服务](https://jobs.bytedance.com/experienced/position/7605871776243927301/detail) | 上海 | A09600A |
| 274 | [GPU驱动与调度优化工程师-移动OS](https://jobs.bytedance.com/experienced/position/7600388879951120645/detail) | 北京 | A111440 |
| 275 | [游戏超分与插帧工程师-移动OS](https://jobs.bytedance.com/experienced/position/7600385952197249333/detail) | 北京 | A71012 |
| 276 | [AI架构设计师-移动OS](https://jobs.bytedance.com/experienced/position/7595549176564140293/detail) | 北京 | A87314 |
| 277 | [嵌入式安全工程师-移动OS](https://jobs.bytedance.com/experienced/position/7592515391250876677/detail) | 北京 | A183603 |
| 278 | [多媒体服务软件工程师 - 移动OS](https://jobs.bytedance.com/experienced/position/7592514859057908021/detail) | 北京、上海 | A209865 |
| 279 | [系统内核工程师-移动OS](https://jobs.bytedance.com/experienced/position/7592513305811814709/detail) | 北京 | A110426A |
| 280 | [视频服务软件工程师-移动OS](https://jobs.bytedance.com/experienced/position/7592512039120062725/detail) | 北京 | A32028 |
| 281 | [AI应用架构师-移动OS](https://jobs.bytedance.com/experienced/position/7592503207398525237/detail) | 北京 | A04773A |
| 282 | [Android高级开发工程师-TikTok搜索](https://jobs.bytedance.com/experienced/position/7591718534222448949/detail) | 北京 | A108998 |
| 283 | [iOS资深研发工程师-TikTok搜索](https://jobs.bytedance.com/experienced/position/7591718000431778053/detail) | 北京 | A40628B |
| 284 | [多媒体Video软件开发工程师-移动OS](https://jobs.bytedance.com/experienced/position/7591467406382336261/detail) | 北京 | A237421 |
| 285 | [iOS高级开发工程师（社交互动）-TikTok直播](https://jobs.bytedance.com/experienced/position/7589561671463717173/detail) | 广州 | A90303A |
| 286 | [Android研发工程师（短剧方向）-TikTok](https://jobs.bytedance.com/experienced/position/7588385667111061813/detail) | 上海 | A171431 |
| 287 | [C++客户端开发工程师-Cross Platform](https://jobs.bytedance.com/experienced/position/7587654446486767925/detail) | 杭州 | A150774A |
| 288 | [SDK客户端开发工程师（社交互动）-TikTok直播](https://jobs.bytedance.com/experienced/position/7586943577169201413/detail) | 深圳 | A189963B |
| 289 | [iOS资深研发工程师-TikTok搜索](https://jobs.bytedance.com/experienced/position/7582110968772888837/detail) | 上海 | A231242 |
| 290 | [iOS资深研发工程师-TikTok搜索](https://jobs.bytedance.com/experienced/position/7582110968354572549/detail) | 北京 | A50964 |
| 291 | [客户端引擎技术专家-抖音研发](https://jobs.bytedance.com/experienced/position/7576498751055251717/detail) | 深圳 | A195142C |
| 292 | [Rust开发工程师-飞书视频会议](https://jobs.bytedance.com/experienced/position/7572505826717878581/detail) | 上海 | A47532 |
| 293 | [移动端开发工程师-飞书视频会议](https://jobs.bytedance.com/experienced/position/7572502411101931829/detail) | 上海 | A233591 |
| 294 | [iOS开发工程师-TikTok用户增长](https://jobs.bytedance.com/experienced/position/7571824723954780469/detail) | 上海 | A223357 |
| 295 | [Android高级开发工程师-TikTok内容发现](https://jobs.bytedance.com/experienced/position/7569560049655056645/detail) | 杭州 | A04003 |
| 296 | [高级Android开发工程师-飞书安全中台](https://jobs.bytedance.com/experienced/position/7565741641392244997/detail) | 杭州 | A161284 |
| 297 | [XR系统应用开发专家-移动OS](https://jobs.bytedance.com/experienced/position/7564349012171901237/detail) | 北京 | A75701C |
| 298 | [豆包语音大模型Mac研发工程师-豆包输入法](https://jobs.bytedance.com/experienced/position/7561790078470260997/detail) | 北京 | A71396A |
| 299 | [Android热管理优化工程师-豆包手机助手（北京/深圳）](https://jobs.bytedance.com/experienced/position/7560716845071026485/detail) | 北京 | A258529 |
| 300 | [Rust/C++跨平台开发工程师-飞书](https://jobs.bytedance.com/experienced/position/7551400701394798856/detail) | 北京 | A06300 |
| 301 | [Android/iOS开发工程师-飞书视频会议](https://jobs.bytedance.com/experienced/position/7539830233382717704/detail) | 上海 | A43292 |
| 302 | [iOS研发工程师（AI剪辑）-剪映CapCut（深圳/广州）](https://jobs.bytedance.com/experienced/position/7537317485310200072/detail) | 深圳 | A24728 |
| 303 | [Android开发工程师-豆包手机助手（上海）](https://jobs.bytedance.com/experienced/position/7535464363348723986/detail) | 上海 | A237200 |
| 304 | [客户端研发工程师-TikTok Shop](https://jobs.bytedance.com/experienced/position/7534994835029412103/detail) | 北京 | A104957 |
| 305 | [UE引擎开发工程师-抖音研发](https://jobs.bytedance.com/experienced/position/7534571456127174919/detail) | 深圳 | A216796A |
| 306 | [系统架构设计师-移动OS](https://jobs.bytedance.com/experienced/position/7520079752683768082/detail) | 北京 | A84715 |
| 307 | [Android研发工程师-TikTok社交](https://jobs.bytedance.com/experienced/position/7516395765850360071/detail) | 北京 | A250441 |
| 308 | [实时音视频客户端架构师-视频与边缘](https://jobs.bytedance.com/experienced/position/7514535821186287880/detail) | 上海 | A43199 |
| 309 | [Android研发工程师-抖音搜索](https://jobs.bytedance.com/experienced/position/7512719938147223826/detail) | 上海 | A88779 |
| 310 | [iOS开发工程师-抖音搜索](https://jobs.bytedance.com/experienced/position/7512719583414831368/detail) | 上海 | A199643 |
| 311 | [音视频研发工程师-移动OS](https://jobs.bytedance.com/experienced/position/7509381818677119239/detail) | 北京 | A81288 |
| 312 | [PICO互联工程师（PC方向）-移动OS](https://jobs.bytedance.com/experienced/position/7504224784105982226/detail) | 北京 | A91193 |
| 313 | [高级iOS开发工程师-TikTok社交](https://jobs.bytedance.com/experienced/position/7495631393986021640/detail) | 上海 | A58712 |
| 314 | [C++语音交互开发工程师-Data语音](https://jobs.bytedance.com/experienced/position/7491162370238433554/detail) | 杭州 | A238469 |
| 315 | [客户端开发工程师（AI应用框架方向）-Cross Platform](https://jobs.bytedance.com/experienced/position/7488684732332574984/detail) | 深圳 | A186563 |
| 316 | [客户端开发工程师（AI应用框架方向）-Cross Platform](https://jobs.bytedance.com/experienced/position/7488682194489067784/detail) | 上海 | A93685 |
| 317 | [客户端引擎技术专家-抖音](https://jobs.bytedance.com/experienced/position/7478955370721364231/detail) | 上海 | A121300 |
| 318 | [流媒体SDK开发工程师](https://jobs.bytedance.com/experienced/position/7457502934960457992/detail) | 北京 | A125064 |
| 319 | [C++客户端工程师-豆包](https://jobs.bytedance.com/experienced/position/7452714446605437202/detail) | 上海 | A195221 |
| 320 | [Android/鸿蒙研发工程师-开发者服务](https://jobs.bytedance.com/experienced/position/7451848180621609223/detail) | 广州 | A172183 |
| 321 | [iOS开发工程师-抖音直播基础体验方向](https://jobs.bytedance.com/experienced/position/7451821085022537991/detail) | 杭州 | A235394 |
| 322 | [XR架构设计师-移动OS](https://jobs.bytedance.com/experienced/position/7446787127754836232/detail) | 北京 | A188197 |
| 323 | [iOS/Android研发工程师（增长）-番茄小说/红果短剧](https://jobs.bytedance.com/experienced/position/7426580685706987803/detail) | 北京 | A207274 |
| 324 | [客户端安全工程师](https://jobs.bytedance.com/experienced/position/7418127826412390707/detail) | 上海 | A71980A |
| 325 | [客户端安全工程师](https://jobs.bytedance.com/experienced/position/7418127607788570917/detail) | 北京 | A35957 |
| 326 | [跨平台框架开发工程师-Cross Platform](https://jobs.bytedance.com/experienced/position/7408553455760165158/detail) | 深圳 | A14523A |
| 327 | [跨平台框架开发工程师-Cross Platform](https://jobs.bytedance.com/experienced/position/7408553180051753254/detail) | 杭州 | A229073 |
| 328 | [端安全研发专家-电商业务](https://jobs.bytedance.com/experienced/position/7408027913335032074/detail) | 上海 | A33889 |
| 329 | [AI应用开发工程师（Android DevOps智能化） - 移动OS](https://jobs.bytedance.com/experienced/position/7405800402523146547/detail) | 北京、深圳 | A125031 |
| 330 | [C++语音交互开发工程师-Data语音](https://jobs.bytedance.com/experienced/position/7405535467159079205/detail) | 北京 | A21081 |
| 331 | [RTOS开发工程师-Data语音](https://jobs.bytedance.com/experienced/position/7404737174099102003/detail) | 北京 | A162798 |
| 332 | [高级/资深客户端安全工程师](https://jobs.bytedance.com/experienced/position/7403288107376380186/detail) | 北京 | A40794 |
| 333 | [C++客户端开发工程师-Cross Platform](https://jobs.bytedance.com/experienced/position/7397317539422669083/detail) | 深圳 | A190723 |
| 334 | [客户端网络研发工程师/资深专家-基础架构](https://jobs.bytedance.com/experienced/position/7384317672437270793/detail) | 深圳 | A119406 |
| 335 | [高级NFC软件开发工程师-豆包手机助手](https://jobs.bytedance.com/experienced/position/7376513558744582410/detail) | 北京 | A127556 |
| 336 | [iOS客户端研发工程师（AI娱乐方向）-Flow](https://jobs.bytedance.com/experienced/position/7351049213440575781/detail) | 杭州 | A189111 |
| 337 | [高级Android开发工程师-抖音](https://jobs.bytedance.com/experienced/position/7338409938609572105/detail) | 北京 | A170911 |
| 338 | [高级网络协议栈开发工程师-豆包手机助手](https://jobs.bytedance.com/experienced/position/7327585034595125542/detail) | 深圳 | A30984 |
| 339 | [跨平台研发工程师（开发工具方向）-Cross Platform](https://jobs.bytedance.com/experienced/position/7322741628895627557/detail) | 上海 | A203288 |
| 340 | [虚拟机编译器开发工程师-Cross Platform](https://jobs.bytedance.com/experienced/position/7322036104558037298/detail) | 杭州 | A148599 |
| 341 | [客户端研发Leader-抖音电商C端](https://jobs.bytedance.com/experienced/position/7321328495635433766/detail) | 北京 | A222630A |
| 342 | [客户端安全工程师-抖音](https://jobs.bytedance.com/experienced/position/7320551316924500261/detail) | 成都 | A128217 |
| 343 | [高级虚拟机专家-Cross Platform](https://jobs.bytedance.com/experienced/position/7317212829131983155/detail) | 上海 | A160943 |
| 344 | [Android客户端研发工程师-豆包](https://jobs.bytedance.com/experienced/position/7312384966867749147/detail) | 上海 | A241435A |
| 345 | [底层软件架构师-移动OS（北京/深圳）](https://jobs.bytedance.com/experienced/position/7308632707200895282/detail) | 北京 | A55999 |
| 346 | [内存优化工程师-移动OS（北京/上海）](https://jobs.bytedance.com/experienced/position/7307139471328495909/detail) | 北京 | A25814 |
| 347 | [跨平台研发专家/工程师（Flutter/Android/iOS/Web/PC）-Cross Platform](https://jobs.bytedance.com/experienced/position/7299394366014081289/detail) | 杭州 | A33455 |
| 348 | [跨平台研发专家/工程师（Flutter/Android/iOS/Web/PC）-Cross Platform](https://jobs.bytedance.com/experienced/position/7299394011449215270/detail) | 深圳 | A34164 |
| 349 | [跨平台研发专家/工程师（Flutter/Android/iOS/Web/PC）-Cross Platform](https://jobs.bytedance.com/experienced/position/7299394010811697458/detail) | 北京 | A19022 |
| 350 | [跨平台研发专家/工程师（Flutter/Android/iOS/Web/PC）-Cross Platform](https://jobs.bytedance.com/experienced/position/7299393353162262834/detail) | 上海 | A141399 |
| 351 | [渲染引擎（高级）开发工程师-Cross Platform](https://jobs.bytedance.com/experienced/position/7299392793389173019/detail) | 深圳 | A147559 |
| 352 | [C++开发（高级/资深）工程师-Cross Platform](https://jobs.bytedance.com/experienced/position/7299389279334680882/detail) | 杭州 | T7826 |
| 353 | [Android开发工程师-抖音](https://jobs.bytedance.com/experienced/position/7299054892671731977/detail) | 深圳 | A12451 |
| 354 | [客户端网络研发工程师/资深专家-基础架构](https://jobs.bytedance.com/experienced/position/7281539804239104311/detail) | 北京 | A194923 |
| 355 | [高级C++开发工程师 - 飞书视频会议](https://jobs.bytedance.com/experienced/position/7267064026554206501/detail) | 杭州 | A41147 |
| 356 | [iOS开发工程师-国际社区（上海）](https://jobs.bytedance.com/experienced/position/7262288446075734328/detail) | 上海 | A164258 |
| 357 | [iOS研发工程师（基础技术方向）-剪映CapCut（北京）](https://jobs.bytedance.com/experienced/position/7216672293283662141/detail) | 北京 | A101999 |
| 358 | [iOS研发工程师-搜索（深圳/北京）](https://jobs.bytedance.com/experienced/position/7174400550884051231/detail) | 深圳 | F8709 |
| 359 | [iOS研发工程师—搜索](https://jobs.bytedance.com/experienced/position/7168365165208652068/detail) | 深圳 | V1521A |
| 360 | [CPU调度优化工程师-移动OS（上海/深圳）](https://jobs.bytedance.com/experienced/position/7165766636820367623/detail) | 上海 | S4286 |
| 361 | [iOS开发工程师-广告（上海）](https://jobs.bytedance.com/experienced/position/7163220043639458078/detail) | 上海 | B5842 |
| 362 | [Android资深研发工程师-TikTok社交](https://jobs.bytedance.com/experienced/position/7156534872059480334/detail) | 上海 | E9667 |
| 363 | [iOS研发工程师-搜索（北京/深圳）](https://jobs.bytedance.com/experienced/position/7138337975838132517/detail) | 北京 | Q8741 |
| 364 | [客户端研发工程师（主架构方向）-剪映CapCut](https://jobs.bytedance.com/experienced/position/7138070729950841095/detail) | 深圳 | H2138 |
| 365 | [Android研发工程师（基础技术方向）-剪映（深圳）](https://jobs.bytedance.com/experienced/position/7127255924070861070/detail) | 深圳 | N1661A |
| 366 | [Android开发工程师-TikTok生活服务](https://jobs.bytedance.com/experienced/position/7126850907816102151/detail) | 上海 | X8217 |
| 367 | [iOS-抖音](https://jobs.bytedance.com/experienced/position/7117615244722047269/detail) | 北京 | LFVP |
| 368 | [Android研发工程师-抖音即时通讯](https://jobs.bytedance.com/experienced/position/7116520567733799176/detail) | 北京 | Y8343 |
| 369 | [Android研发工程师-搜索（深圳/北京）](https://jobs.bytedance.com/experienced/position/7109091675284703495/detail) | 深圳 | H0086 |
| 370 | [Android/iOS开发工程师（创作&社交）-今日头条](https://jobs.bytedance.com/experienced/position/7109031959150151950/detail) | 北京 | A4964 |
| 371 | [iOS高级研发工程师（性能优化）-产品研发和工程架构](https://jobs.bytedance.com/experienced/position/7107185670473828645/detail) | 北京 | G5368 |
| 372 | [Android研发工程师-搜索（北京/深圳）](https://jobs.bytedance.com/experienced/position/7096402050955249928/detail) | 北京 | A4105 |
| 373 | [客户端Leader-抖音搜索](https://jobs.bytedance.com/experienced/position/7095571339813783816/detail) | 上海 | T69L |
| 374 | [系统稳定性优化工程师-豆包手机助手](https://jobs.bytedance.com/experienced/position/7094140676618733860/detail) | 北京 | G79L |
| 375 | [高级Android开发工程师-广告](https://jobs.bytedance.com/experienced/position/7086649425707649288/detail) | 北京 | G45L |
| 376 | [Android研发架构师/负责人（基础技术方向）-剪映CapCut](https://jobs.bytedance.com/experienced/position/7083872109769312525/detail) | 北京 | UDXL |
| 377 | [iOS研发工程师（图像编辑方向）-剪映CapCut（深圳/广州）](https://jobs.bytedance.com/experienced/position/7077886441237629215/detail) | 深圳 | JQTQL |
| 378 | [iOS开发工程师（用户增长方向）-剪映CapCut（深圳/广州/北京）](https://jobs.bytedance.com/experienced/position/7076459270833522952/detail) | 广州 | XALL |
| 379 | [Android研发工程师 - 剪映图片编辑架构](https://jobs.bytedance.com/experienced/position/7076456400650979591/detail) | 深圳 | JD9LL |
| 380 | [Android技术负责人/技术专家-TikTok](https://jobs.bytedance.com/experienced/position/7064459971270002981/detail) | 上海 | JE89V |
| 381 | [Android研发工程师-抖音-图文-北京](https://jobs.bytedance.com/experienced/position/7039635081577171231/detail) | 北京 | J6JLV |
| 382 | [iOS研发工程师-抖音电商C端](https://jobs.bytedance.com/experienced/position/7031094710689990925/detail) | 杭州 | J73U2 |
| 383 | [高级iOS开发工程师-国际支付](https://jobs.bytedance.com/experienced/position/7018869216410470664/detail) | 北京 | VA52 |
| 384 | [Android安卓开发工程师-国际支付](https://jobs.bytedance.com/experienced/position/7018868524655429924/detail) | 上海 | JMC52 |
| 385 | [Android开发（高级）工程师 - 音乐（北京）](https://jobs.bytedance.com/experienced/position/6999863581802055967/detail) | 北京 | J3532 |
| 386 | [iOS资深研发工程师-TikTok社交](https://jobs.bytedance.com/experienced/position/6990648912945187086/detail) | 上海 | 6322 |
| 387 | [Android安卓开发工程师-国际支付](https://jobs.bytedance.com/experienced/position/6989173225427372325/detail) | 北京 | JEHP2 |
| 388 | [高级iOS开发工程师-国际支付](https://jobs.bytedance.com/experienced/position/6989171823214086430/detail) | 上海 | UHP2 |
| 389 | [渲染引擎（高级）开发工程师-Cross Platform](https://jobs.bytedance.com/experienced/position/6964314275818490125/detail) | 杭州 | J4GCP |
| 390 | [高级Android开发工程师-广告](https://jobs.bytedance.com/experienced/position/6919028126253320462/detail) | 上海 | 5GQP |
| 391 | [端智能高级工程师/技术专家-产品研发和工程架构](https://jobs.bytedance.com/experienced/position/6910091469517424909/detail) | 深圳 | 2HVP |
| 392 | [iOS研发架构师/负责人-剪映CapCut](https://jobs.bytedance.com/experienced/position/6766156422506875144/detail) | 深圳 | 8UW1 |
| 393 | [Android开发工程师-今日头条](https://jobs.bytedance.com/experienced/position/6717480394834315533/detail) | 北京 | QVM1 |
| 394 | [C++开发（高级/资深）工程师-Cross Platform](https://jobs.bytedance.com/experienced/position/6704579283936872711/detail) | 上海 | J73H1 |
| 395 | [Android研发工程师-抖音电商C端](https://jobs.bytedance.com/experienced/position/6704475901054159116/detail) | 北京 | 85PS1 |
| 396 | [Android研发工程师-抖音Growth（北京/深圳）](https://jobs.bytedance.com/experienced/position/6704454572397562126/detail) | 北京 | RJG21 |
| 397 | [C++开发（高级/资深）工程师-Cross Platform](https://jobs.bytedance.com/experienced/position/6704449104337963267/detail) | 深圳 | DCV1 |
