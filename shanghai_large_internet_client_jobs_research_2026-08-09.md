# 上海千人以上互联网公司当前在招客户端开发岗位调研

调研日期：2026-08-09（北京时间）

## 结论摘要

1. 本报告选取 **14 家可由公司披露或上市公司报告确认明显超过 1000 人**的互联网、内容平台、游戏和本地生活公司作为核心样本，另对 4 家上海本地边界公司做入口观察。
2. 14 家核心样本中，10 家官方社会招聘网站可以稳定判断上海客户端岗位是否存在；7 家当前有有效职位，严格口径合计 **209 条职位记录**，另有美团、京东、滴滴 3 家当前为 0。
3. 岗位高度集中：字节跳动 89 条、小红书 60 条、米哈游 42 条，前三家合计 191 条，占可量化样本的 **91.4%**。
4. 供给不是单一市场。字节和小红书以 Android、iOS、跨端、桌面、移动 OS、多媒体和 AI/Agent 为主；米哈游、腾讯、哔哩哔哩和快手的 58 条主要是游戏客户端或游戏引擎，占总样本 **27.8%**。
5. 对普通 Android/iOS 工程师，优先级最高的是字节和小红书；携程只有 2 条但技术栈匹配直接。米哈游、腾讯、B 站和快手需要 Unity/UE/C++、Gameplay、渲染或工具链能力，不能当成普通 App 岗位替代品。
6. **209 是官网职位记录数，不是 HC。** 一个职位可能招聘多人，同名职位也可能因项目、团队或职位 ID 不同被拆成多条。

## 样本与统计口径

### “1000 人以上互联网公司”的定义

公司需同时满足：

- 上市公司年报、公司官网或持续一致的公开披露足以判断员工规模超过 1000 人；规模只用于样本准入，不把未公开的私企人数写成精确值。
- 总部在上海，或在上海设有长期、成规模的产品和研发团队。
- 主营业务属于消费互联网、内容社区、电商、本地生活、在线旅游、游戏、云或互联网基础服务。

本报告不纳入手机硬件厂商、车企、金融机构、传统软件外包和不足以确认千人规模的创业公司。14 家核心样本包括：字节跳动、腾讯、小红书、米哈游、哔哩哔哩、携程、拼多多、阿里巴巴、网易、百度、美团、京东、滴滴、快手。

米哈游官网直接披露“公司员工 5000 人”；上市公司以年报或投资者关系披露判断。字节和小红书没有在招聘页披露精确员工总数，本报告只做“明显超过 1000 人”的准入判断，不伪造精确人数。

莉莉丝、得物、哈啰、Soul 作为上海本地边界观察项：公开信息显示其具有较大业务和团队规模，但本轮未同时取得可复核的一手人数披露与统一社会招聘清单，因此不把它们写成已严格证明的千人样本，也不进入 209 条合计。

### 客户端岗位的纳入范围

- Android、iOS、鸿蒙、Windows、macOS、Linux 桌面端开发。
- React Native、Flutter、KMP/CMP、Hybrid、动态化等跨端开发。
- Unity、UE、Cocos、Gameplay、游戏客户端性能和客户端工具/引擎开发。
- Android Framework、移动 OS、系统应用、图形、多媒体、端侧推理和端侧 AI。
- AI 原生客户端、Agent Runtime、Computer Use、客户端研发 Agent 和 Agent 安全。

### 排除范围

- 客户端测试开发、QA、测试负责人。
- 纯逆向、漏洞挖掘和红蓝对抗；直接开发安全客户端、沙箱、权限框架的岗位可以纳入。
- 只在 JD 中顺带提到 Android/iOS/客户端的纯后端、纯前端、算法、产品、设计和运营岗位。
- “欢迎客户端同学转型”但实际主职责仍是服务端、产品或数据的岗位。

### 搜索与去重

- 有官方客户端类目的公司直接使用类目和上海筛选；字节使用 `研发 - 客户端`。
- 其他公司使用 `客户端`、`Android`、`iOS`、`鸿蒙/Harmony`、`桌面/Windows`，游戏公司补充 `Unity`、`UE/Unreal`。
- 按职位详情链接或职位 ID 去重；同一岗位支持多个城市且包含上海时计 1 条。
- 页面仍在社会招聘列表、可打开详情或保留投递入口，即视为“当前在招”。本报告不要求发布日期在 7 月 1 日以后。

## 岗位数量

| 排名 | 公司 | 官网原始结果与处理 | 严格纳入 | 占 209 条 | 主要方向 |
|---:|---|---|---:|---:|---|
| 1 | 字节跳动 | `研发 - 客户端` + 上海，官网直接显示 89 | **89** | 42.6% | Android/iOS、TikTok、抖音、飞书、豆包、移动 OS、AI/Agent、桌面、多媒体 |
| 2 | 小红书 | 五组关键词上海并集 92，逐条排除纯前后端、安全逆向、产品等 32 条 | **60** | 28.7% | Android/iOS、KMP/RN、Windows、客户端基础技术、端智能、Agent Runtime、多媒体 |
| 3 | 米哈游 | `客户端` 命中 54；进一步筛 `程序&技术类` 后 42，五页地点均为上海 | **42** | 20.1% | Unity/Unreal、Gameplay、性能、音频、AI、PC/移动安全客户端 |
| 4 | 腾讯 | `客户端` + 上海 9；Android/iOS 等平台词未增加新职位 | **9** | 4.3% | 全部来自 IEG，UE/Unity、Gameplay、性能优化、客户端工具链 |
| 5 | 哔哩哔哩 | `客户端` 命中 5，地点均为上海 | **5** | 2.4% | UE、Unity、玩法、性能优化、Windows PC 游戏客户端 |
| 6 | 携程 | Android/iOS 等词会匹配设计、行政和正文噪声，按标题和主职责收窄为 2 | **2** | 1.0% | 携程/Trip.com Android、iOS 原生客户端 |
| 7 | 快手 | `客户端` + 上海 1；`UE` 补充工具引擎岗 1，排除技术美术 | **2** | 1.0% | 游戏玩法架构、UE 工具与引擎 |
| 8 | 美团 | `客户端` + 上海原始 6，均为采购、销售、售后、策略等正文误命中 | **0** | 0.0% | 当前未见有效上海客户端开发职位 |
| 9 | 京东 | 客户端、Android、iOS、鸿蒙、Unity 交叉检索，当前有效岗位均在北京 | **0** | 0.0% | 当前未见有效上海客户端开发职位 |
| 10 | 滴滴 | 上海下检索客户端、Android、iOS、Unity 均无结果 | **0** | 0.0% | 当前未见有效上海客户端开发职位 |
|  | **可量化合计** |  | **209** | **100%** |  |

表内公司占比四舍五入到一位小数。“当前为 0”只代表 2026-08-09 的官网横截面，不代表公司长期没有上海客户端团队。不同官网的职位拆分粒度不同，数量适合判断机会密度，不适合直接推导真实 HC 或团队人数。

## 无法稳定量化的公司

| 公司 | 本轮官方入口状态 | 处理 |
|---|---|---|
| 阿里巴巴（含饿了么等） | 集团招聘已拆分到淘天、淘宝闪购、阿里云、千问、高德等多个业务招聘站，没有统一的上海社会招聘清单 | 明确存在上海客户端团队，但不拼接异构站点形成伪精确总数 |
| 拼多多 | 官方招聘入口本轮主要呈现校园招聘，未提供稳定的社会招聘职位列表 | 不计数，不等于 0 |
| 网易 | 官网显示大量职位，但社会招聘筛选和列表在本轮无法稳定形成“上海 + 客户端”可复核结果 | 不采用首页动态数字 |
| 百度 | 官方社会招聘列表本轮无法正常加载 | 不沿用前一日或第三方转载结果 |
| 莉莉丝（边界观察） | 官方招聘域名本轮无法解析，且未取得可复核的一手人数披露 | 不使用招聘平台转载补数 |
| 得物（边界观察） | 未同时取得稳定的第一方社会招聘职位列表和一手人数披露 | 不计数，不等于 0 |
| 哈啰（边界观察） | 未同时取得统一官方上海社招列表和一手人数披露 | 不计数，不等于 0 |
| Soul（边界观察） | 未同时取得统一官方上海社招列表和一手人数披露 | 不计数，不等于 0 |

这些公司不进入 209 条合计。把第三方招聘平台的历史缓存、猎头转发和业务团队零散公众号职位直接相加，会制造无法复核的总数，因此本报告没有用第三方数据“补齐”。

## 各公司岗位结构与代表职位

### 字节跳动：89 条

字节是上海客户端岗位最完整、覆盖面最广的公司。机会从普通业务 App 延伸到 TikTok 国际化、豆包、飞书会议、移动 OS、端侧推理、桌面 Agent、音视频 SDK 和 AI Coding。

| 代表岗位 | 工作内容与技能信号 |
|---|---|
| [Android高级开发工程师-TikTok搜索](https://jobs.bytedance.com/experienced/position/7215531027723323705/detail) | Android 业务研发、架构、健壮性和可维护性；要求 Java/Kotlin、Android 框架、性能和复杂问题定位 |
| [移动端研发工程师（Android/iOS）-飞书妙记AI录音](https://jobs.bytedance.com/experienced/position/7637458213048781061/detail) | 录音采集、AI 实时转写、纪要生成和内容分发完整链路；强调移动端工程与 AI 产品闭环 |
| [资深AI Agent研发工程师-抖音研发](https://jobs.bytedance.com/experienced/position/7667780409602050309/detail) | Context、Skills/CLI、Agent Runtime、工具调用、自动验证、Eval 和客户端研发工作流 |
| [PC客户端开发工程师（Agent安全方向）-飞书](https://jobs.bytedance.com/experienced/position/7636718856203815173/detail) | Windows/macOS/Linux、Agent 流量管控、沙箱、权限和安全解决方案 |
| [客户端开发工程师（AI应用框架方向）-Cross Platform](https://jobs.bytedance.com/experienced/position/7488682194489067784/detail) | Android/iOS 基础架构、Flutter/RN/小程序框架、性能和大模型应用 |
| [RTOS系统工程师（推理方向）-移动OS](https://jobs.bytedance.com/experienced/position/7612556737870514485/detail) | C/C++、RTOS、推理 Runtime、量化/算子、NPU/DSP、内存/功耗/时延优化 |

89 条的完整职位 ID、职责和链接可在同目录的[字节客户端专项报告](./bytedance_client_jobs_research_2026-08-08.md)中按“上海”继续筛选。

### 小红书：60 条

小红书五组关键词在上海形成 92 条去重记录。严格纳入结构为：官方 `客户端开发` 类别 48 条；客户端导向的多媒体岗位 8 条；音频引擎、端侧音频、RN 移动端和明确覆盖 iOS/Android 的端到端全栈各 1 条。其余 32 条是纯前后端、安全逆向、产品、研究、战略、数据或算法误命中。

| 代表岗位 | 工作内容与技能信号 |
|---|---|
| [Android开发工程师-AI创新应用](https://job.xiaohongshu.com/social/position/11348) | Android 原生、AI 创新应用、架构与产品落地 |
| [AI Agent工程师（C端运行时）](https://job.xiaohongshu.com/social/position/20118) | 端侧推理、端云调度、Agentic Runtime、低延迟和隐私 |
| [KMP/CMP跨端开发工程师-社区工程](https://job.xiaohongshu.com/social/position/16753) | Kotlin Multiplatform/Compose Multiplatform、跨端架构和基础设施 |
| [客户端资深架构师（Android/iOS/鸿蒙/全栈）](https://job.xiaohongshu.com/social/position/10345) | 组件化、工程化、CI/CD、启动链路、路由和运行时治理 |
| [Windows开发工程师-主播创作](https://job.xiaohongshu.com/social/position/19866) | Windows 桌面创作工具、客户端架构和多媒体能力 |
| [FFmpeg媒体引擎研发工程师](https://job.xiaohongshu.com/social/position/10077) | FFmpeg、端云一体媒体引擎、推流/播放 SDK、性能和低延迟 |
| [鸿蒙开发工程师-主播创作](https://job.xiaohongshu.com/social/position/21323) | HarmonyOS 与主播创作多媒体客户端 |
| [客户端渲染专家（AI创作工具/图形引擎方向）](https://job.xiaohongshu.com/social/position/14458) | 图形渲染、AI 创作工具、引擎和性能优化 |

小红书是本样本中 AI/Agent 密度最高的公司之一。普通业务客户端正在向 Product Engineer、AI Native、端智能、Agent Runtime、AI Coding 和端到端交付扩展。

### 米哈游：42 条

米哈游[官方社招职位页](https://jobs.mihoyo.com/#/position)中，`客户端` 原始命中 54 条；筛选 `程序&技术类` 后为 42 条，逐页复核的工作地点均为上海。官网同时披露公司员工 5000 人。

代表岗位包括：

- 客户端安全开发（PC 安全端 / 移动安全端）。
- Unreal 游戏客户端开发（底层、玩法、音频、战斗 AI）。
- Unity 游戏客户端开发（系统、Gameplay、性能优化）。
- UE5 写实射击、Varsapura、绝区零、原神、崩坏系列相关客户端岗位。

核心要求集中在 C++/C#、Unity/Unreal、数据结构与算法、Gameplay、动画/物理/网络同步、CPU/GPU/内存优化、资源管线、编辑器和工具链。AI 方向仍以可落地的战斗 AI、群体 AI、内容生产和研发提效为主。

### 腾讯：9 条

腾讯[社会招聘客户端搜索](https://careers.tencent.com/search.html?index=1&keyword=%E5%AE%A2%E6%88%B7%E7%AB%AF)筛选上海后为 9 条，全部来自 IEG：

1. 资深 Unity 客户端工程师。
2. 《灰境行者》游戏客户端开发。
3. SLG（海外）Unity 客户端开发工程师。
4. OG 项目组高级游戏客户端开发。
5. 在研 MMORPG 小游戏 UE4 客户端开发工程师。
6. 自研 IP 二次元项目资深游戏客户端开发。
7. 《三角洲行动》客户端开发工程师-新星引力计划。
8. 《王者荣耀世界》资深 UE 客户端开发（性能优化）。
9. 自研 IP 二次元项目游戏客户端工程师-新星引力计划。

共同技能是 C++/C#、Unity/UE4/UE5、Gameplay、3C/战斗/AI、网络同步、渲染、资源和性能优化。腾讯当前上海官网样本不是微信或普通移动 App 岗，而是明显的游戏客户端市场。

### 哔哩哔哩：5 条

哔哩哔哩[社会招聘客户端搜索](https://jobs.bilibili.com/social/positions?name=%E5%AE%A2%E6%88%B7%E7%AB%AF)当前显示 5 条，地点均为上海：

1. 游戏 UE 客户端工程师（性能优化方向），2026-06-23 发布。
2. 游戏 Unity 客户端开发，2026-06-17 发布。
3. 高级/资深客户端开发工程师（玩法向），2026-05-27 发布。
4. 高级/资深游戏客户端开发（UE），2026-04-10 发布。
5. Windows PC 客户端开发工程师，2026-03-23 发布。

技能重点与腾讯、米哈游相近：C++/C#、Unity/UE、玩法系统、性能、Windows PC、多平台适配和客户端工具链。

### 携程：2 条

- [高级/资深Android开发工程师（MJ032645）](https://job.ctrip.com/#/experienced/job-detail/MJ032645)：负责酒店业务客户端、技术选型和架构、质量与性能；要求 2 年以上 Android UI、Java/Kotlin，React Native 加分。
- [高级/资深iOS开发工程师（MJ035494）](https://job.ctrip.com/#/experienced/job-detail/MJ035494)：负责携程和 Trip.com iOS；要求 Objective-C/Swift、Instruments、Crash/内存/多线程诊断、React Native/H5，以及 AI Coding 实践。

携程岗位少，但对传统 Android/iOS 工程师最直接，不要求游戏引擎或移动 OS 背景。

### 快手：2 条

快手[社会招聘](https://zhaopin.kuaishou.cn/recruit/e/#/official/social/)上海严格纳入：

- 游戏客户端玩法架构师（上海/杭州），5-10 年经验。
- 高级 UE 工具引擎开发（杭州/上海），3-5 年经验。

`UE` 搜索同时命中的 UE5 技术美术岗位不属于客户端开发，已排除。两条有效岗位都更适合 UE/C++、Gameplay、引擎定制和工具链背景。

## 技能需求汇总

| 方向 | 高频技能 | 上海样本中的高级岗位区分度 |
|---|---|---|
| Android | Java/Kotlin、Android SDK、Jetpack、线程/网络/存储、常用架构 | Framework/Binder、启动/内存/功耗/ANR、模块化、跨端和大型 App 治理 |
| iOS/macOS | Swift、Objective-C、UIKit/SwiftUI、Runtime、内存管理 | Instruments/LLDB、AppKit、多进程、性能稳定性、跨端与大型工程架构 |
| 跨端 | RN、Flutter、KMP/CMP、Hybrid、Native Bridge | 跨端 Runtime、动态化、渲染/路由、原生边界、性能与统一工程体系 |
| 桌面端 | C/C++、Windows/macOS/Linux、Electron 或原生 UI | 进程通信、文件/权限/沙箱、崩溃诊断、跨平台架构和 Agent 安全 |
| 游戏客户端 | C++/C#、Unity/UE、Gameplay、动画、物理、网络同步 | 引擎定制、CPU/GPU/内存、渲染、资源管线、编辑器和制作工具链 |
| 多媒体/图形 | C/C++、FFmpeg、WebRTC、编解码、音视频管线 | 低延迟、弱网、跨平台 SDK、GPU/图形、功耗与端云一体优化 |
| 移动 OS/端侧 | C/C++/Rust、Linux/Android Framework、系统服务 | Kernel/HAL、调度/内存、NPU/GPU/DSP、端侧推理和性能功耗 |
| AI/Agent 客户端 | 流式模型交互、Structured Output、Tool Calling、MCP/Skills | Agent Runtime、Context/Memory、Checkpoint、Eval/Trace、权限沙箱和 Prompt Injection 防护 |

### 跨公司共同要求

1. **性能与稳定性仍是硬门槛。** 启动、内存、卡顿、Crash/ANR、功耗、弱网、兼容性和线上诊断出现在大量高级 JD 中。
2. **架构决定高级岗位上限。** 组件化、基础库/SDK、跨端 Runtime、工程治理和复杂系统演进比只做业务页面更有区分度。
3. **AI 已进入客户端主职责。** 字节和小红书要求的不只是调用模型 API，还包括 Agent Runtime、端云协同、端侧推理、自动验证、Eval 和安全控制。
4. **上海游戏客户端市场足够大，但技能栈独立。** 58 条游戏/引擎岗位对 Unity/UE/C++ 的要求很强，Android Java/Kotlin 经历不能直接等价替换。
5. **AI Coding 正在从加分项变成工作方式。** 字节、小红书、携程、腾讯和米哈游的 JD 已明确出现 AI Coding、Agent Workflow、自动化验证或 AI 驱动研发效率。

## 对客户端工程师的投递建议

### 普通 Android/iOS 背景

优先看字节、小红书和携程。简历应突出大型 App 架构、性能稳定性、疑难问题定位、组件化/基础设施，以及一项明确增量能力：跨端、音视频、端侧 AI 或 Agent。

### 想转 AI/Agent 客户端

优先看字节的抖音 Agent、豆包、移动 OS、飞书桌面 Agent，以及小红书的 C 端 Agent Runtime、端智能、AI Native、AI Infra。需要补齐：

- Function Calling、MCP/Skills、工具 Schema 和结构化输出。
- Context、Memory、Planner/Executor、状态机、超时重试和断点恢复。
- Trace、Golden Tasks、任务完成率、工具成功率、人工接管率和回归评测。
- 端侧权限、敏感操作确认、沙箱、Prompt Injection 防护和审计。

### 想转游戏客户端

需要单独补 Unity/C# 或 UE/C++，并用可运行项目证明 Gameplay、动画/物理、网络同步、资源管线和 CPU/GPU/内存优化。只把 Android 页面开发经验改写成“客户端经验”通常不足以匹配米哈游、腾讯、B 站和快手的岗位。

## 官方来源

- [字节跳动社会招聘：研发-客户端](https://jobs.bytedance.com/experienced/position?keywords=&category=6704215957146962184&location=&project=&type=&job_hot_flag=&current=1&limit=10&functionCategory=&tag=)
- [小红书社会招聘](https://job.xiaohongshu.com/social/position)
- [米哈游社会招聘](https://jobs.mihoyo.com/#/position)
- [腾讯社会招聘](https://careers.tencent.com/search.html)
- [哔哩哔哩社会招聘](https://jobs.bilibili.com/social/positions)
- [携程社会招聘](https://job.ctrip.com/#/experienced/jobList)
- [快手社会招聘](https://zhaopin.kuaishou.cn/recruit/e/#/official/social/)
- [美团社会招聘](https://zhaopin.meituan.com/web/social)
- [京东社会招聘](https://zhaopin.jd.com/web/job/job_info_list/3)
- [滴滴社会招聘](https://talent.didiglobal.com/social/list/1)
- [网易招聘](https://hr.163.com/)
- [拼多多招聘](https://careers.pddglobalhr.com/campus/)
- [阿里巴巴集团招聘](https://talent.alibaba.com/)
- [百度社会招聘](https://talent.baidu.com/jobs/social-list)

## 限制

- 招聘官网会实时增删职位，本报告只代表 2026-08-09 的页面状态。
- 很多官网搜索会匹配 JD 正文，而不是只匹配标题，因此必须人工去噪。
- 私营公司的员工规模并不都公开；本报告只判断是否明显超过 1000 人，不声称拥有精确员工数。
- 同一岗位覆盖上海及其他城市时仍计 1 条上海可投递记录；不能据此判断 HC 最终落在哪座城市。
- 本报告不使用第三方平台补充职位数量，因此“不可稳定量化”的公司可能存在实际在招岗位。
