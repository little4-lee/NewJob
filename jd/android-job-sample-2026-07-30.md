# Android 客户端岗位官网样本与统计口径

> 核验日期：2026-07-30<br>
> 样本总数：51<br>
> 数据源：公司招聘官网及其公开职位接口

## 一、纳入与排除规则

### 纳入

- 中国大陆工作地点的社会招聘、全职岗位。
- 官网在核验时仍显示投递入口，或职位接口状态与页面共同表明可投递。
- 标题或正文明确以 Android 开发为主要工作内容。
- 同时覆盖 iOS/Android、跨端或 SDK 的岗位，只要 Android 是明确研发平台。
- 安全 SDK 岗位可以纳入，但职责必须包含 Android SDK 开发、维护或性能优化，而不是只有逆向分析。

### 排除

- Android 逆向工程师、纯移动安全逆向、测试开发、UI 设计、产品和运营岗位。
- 仅 iOS、仅鸿蒙或 Android 只作为设计适配对象的岗位。
- 游戏引擎/Unity/UE 泛客户端岗位中，Android 仅作为众多运行平台之一且不承担 Android 专项开发的岗位。
- 同一职位 ID 的重复发布、职责与要求完全相同的异地副本。

### 抽样控制

- 每家公司最多纳入 10 条，避免岗位数量多的公司支配总体频率。
- 百度搜索共返回 35 条，按结果顺序过滤并去重后保留前 10 条有效 Android/多端客户端 JD。
- 小红书搜索正文或标题命中较多，本报告使用官网搜索第一页 9 条中国大陆 Android/多端客户端岗位。
- 网易、快手、B站、携程在严格口径下各只有 1 条，因此公司内不计算“公司偏好”。

## 二、主题编码规则

- 以 JD 为计数单位，同一 JD 中同一主题无论出现多少次都计 1。
- 一条 JD 可以同时命中多个主题，因此各主题占比之和可以超过 100%。
- 同义表述归一，例如“卡顿/ANR/Crash/启动/内存/耗电/Profiler”归入“性能优化/稳定性/调试定位”。
- “Android SDK/Framework/系统机制”包含 SDK、Framework、系统源码、四大组件、Binder、UI 事件与绘制等表述。
- “跨端/多端”包含 React Native、Flutter、KMP、同时覆盖 iOS/Android，以及明确的多平台 SDK。
- “严格原生多端”单独统计：只有岗位标题或 JD 明确把 Android 与 iOS，或 Android/iOS/鸿蒙，列为需要共同负责的平台时才计入；仅出现 RN、Flutter、KMP 或泛“跨平台”不计入严格口径。
- “AI”只有在 JD 明确出现 AI Coding、Agent、LLM、端侧 AI、AIGC、AI 工程或大模型应用时才计数。
- 主题先按规则词典标记，再复核容易误判的 Native、跨端、AI 和纯逆向场景。

## 三、官网来源

| 公司 | 官网/列表 | 结构化来源或核验方式 |
|---|---|---|
| 字节跳动 | [社会招聘](https://jobs.bytedance.com/experienced/position) | 逐条职位详情页，页面显示“投递” |
| 腾讯 | [腾讯招聘](https://careers.tencent.com/) | `Query` 与 `ByPostId` 公开接口，详情页可投递 |
| 百度 | [社会招聘](https://talent.baidu.com/jobs/social-list?search=Android) | `getPostListNew` 公开接口，详情页显示“申请职位” |
| 小米 | [小米招聘](https://xiaomi.jobs.f.mioffice.cn/) | 逐条职位详情页，页面显示“投递” |
| 滴滴 | [社会招聘](https://talent.didiglobal.com/social/list/1) | `job/front/view/{id}` 接口，`jdStatus=2` 且页面显示“立即申请” |
| 网易 | [网易招聘](https://hr.163.com/) | `POST /api/hr163/position/queryPage`，使用职位 ID `75996` |
| 快手 | [社会招聘](https://zhaopin.kuaishou.cn/recruit/e/#/official/social/) | 官网搜索与职位详情页，勾选隐私政策后可投递 |
| 小红书 | [社会招聘](https://job.xiaohongshu.com/social/position) | 逐条职位详情页，页面显示“投递简历” |
| 哔哩哔哩 | [社会招聘](https://jobs.bilibili.com/social/positions?name=Android) | `srs/position/positionList` 接口和详情页，页面显示“投递简历” |
| 携程 | [社会招聘](https://job.ctrip.com/#/experienced/jobList) | 官网搜索和详情页，页面显示“立即申请” |

## 四、51 条有效样本

| # | 分组 | 公司 | 岗位 | 地点 | 官网 ID |
|---:|---|---|---|---|---|
| 1 | 大厂 | 字节跳动 | [Android开发工程师-飞书](https://jobs.bytedance.com/experienced/position/7593314020180658437/detail) | 杭州 | `7593314020180658437` |
| 2 | 大厂 | 字节跳动 | [Android研发工程师（AI娱乐方向）-Flow](https://jobs.bytedance.com/experienced/position/7351048238541752586/detail) | 上海 | `7351048238541752586` |
| 3 | 大厂 | 字节跳动 | [Android研发架构师/负责人（基础技术方向）-剪映CapCut](https://jobs.bytedance.com/experienced/position/7083872109769312525/detail) | 北京 | `7083872109769312525` |
| 4 | 大厂 | 字节跳动 | [Android客户端研发工程师-豆包爱学](https://jobs.bytedance.com/experienced/position/7402457660232223003/detail) | 北京 | `7402457660232223003` |
| 5 | 大厂 | 字节跳动 | [Android开发工程师 - 抖音直播](https://jobs.bytedance.com/experienced/position/7320229776819505458/detail) | 深圳 | `7320229776819505458` |
| 6 | 大厂 | 字节跳动 | [AI应用Android开发工程师 - 移动OS](https://jobs.bytedance.com/experienced/position/7543098455054010642/detail) | 上海 | `7543098455054010642` |
| 7 | 大厂 | 腾讯 | [掌上无畏契约-Android客户端开发工程师](https://careers.tencent.com/jobdesc.html?postId=1998671162179215360) | 深圳 | `1998671162179215360` |
| 8 | 大厂 | 腾讯 | [微信读书/输入法/秒剪-AI 应用客户端开发工程师](https://careers.tencent.com/jobdesc.html?postId=1927639956445069312) | 广州 | `1927639956445069312` |
| 9 | 大厂 | 腾讯 | [微信视频号-短视频客户端开发工程师](https://careers.tencent.com/jobdesc.html?postId=1940343174115491840) | 广州 | `1940343174115491840` |
| 10 | 大厂 | 腾讯 | [微信公众号-客户端开发工程师](https://careers.tencent.com/jobdesc.html?postId=1980268719548551168) | 广州 | `1980268719548551168` |
| 11 | 大厂 | 腾讯 | [混元-大模型应用开发工程师（北京/深圳）](https://careers.tencent.com/jobdesc.html?postId=2053738190963126272) | 深圳 | `2053738190963126272` |
| 12 | 大厂 | 腾讯 | [微信-客户端开发工程师-AI方向](https://careers.tencent.com/jobdesc.html?postId=2069315805996302336) | 广州 | `2069315805996302336` |
| 13 | 大厂 | 腾讯 | [微信视频号-发布器SDK高级研发工程师](https://careers.tencent.com/jobdesc.html?postId=1920396918077378560) | 广州 | `1920396918077378560` |
| 14 | 大厂 | 腾讯 | [微信小游戏-客户端开发工程师-全球化](https://careers.tencent.com/jobdesc.html?postId=2034823219160182784) | 深圳 | `2034823219160182784` |
| 15 | 大厂 | 腾讯 | [AI协作工具产品客户端研发高级工程师岗位](https://careers.tencent.com/jobdesc.html?postId=2061001584745299968) | 深圳 | `2061001584745299968` |
| 16 | 大厂 | 百度 | [Android开发（J72908）](https://talent.baidu.com/jobs/detail/SOCIAL/c40ed185-16a5-4858-99cc-8aea19b6ae9f) | 上海、广州 | `c40ed185-16a5-4858-99cc-8aea19b6ae9f` |
| 17 | 大厂 | 百度 | [Android Software Engineer（J93907）](https://talent.baidu.com/jobs/detail/SOCIAL/eb1943c3-2708-42c3-bbdb-259999747a09) | 深圳、新加坡 | `eb1943c3-2708-42c3-bbdb-259999747a09` |
| 18 | 大厂 | 百度 | [Android开发工程师（J18238）](https://talent.baidu.com/jobs/detail/SOCIAL/d168a007-89d3-423e-919a-15bbdd147928) | 北京 | `d168a007-89d3-423e-919a-15bbdd147928` |
| 19 | 大厂 | 百度 | [Android研发工程师（J72104）](https://talent.baidu.com/jobs/detail/SOCIAL/664457be-9d7b-483b-89cc-794b4797d9a7) | 上海 | `664457be-9d7b-483b-89cc-794b4797d9a7` |
| 20 | 大厂 | 百度 | [Android研发工程师（J85553）](https://talent.baidu.com/jobs/detail/SOCIAL/a55a63e9-efaf-4a60-b850-996530a2722e) | 北京 | `a55a63e9-efaf-4a60-b850-996530a2722e` |
| 21 | 大厂 | 百度 | [Android高级研发工程师（J79609）](https://talent.baidu.com/jobs/detail/SOCIAL/2d48a8e3-c252-4a40-bbb4-f791c338a976) | 北京 | `2d48a8e3-c252-4a40-bbb4-f791c338a976` |
| 22 | 大厂 | 百度 | [Android/iOS开发工程师（J80634）](https://talent.baidu.com/jobs/detail/SOCIAL/bafc6ef4-a7b5-4179-b701-047a3e956604) | 北京 | `bafc6ef4-a7b5-4179-b701-047a3e956604` |
| 23 | 大厂 | 百度 | [Android研发工程师（智慧工作空间）（J80485）](https://talent.baidu.com/jobs/detail/SOCIAL/1f3ecacd-da81-422d-a09c-5b1813543901) | 北京 | `1f3ecacd-da81-422d-a09c-5b1813543901` |
| 24 | 大厂 | 百度 | [百度网盘B端Android研发工程师（J96262）](https://talent.baidu.com/jobs/detail/SOCIAL/d4033787-a9cd-4863-bfc2-33996fca01c5) | 北京 | `d4033787-a9cd-4863-bfc2-33996fca01c5` |
| 25 | 大厂 | 百度 | [Android高级开发工程师（J80789）](https://talent.baidu.com/jobs/detail/SOCIAL/db7302a7-7663-4ada-90e3-08580e06296b) | 北京 | `db7302a7-7663-4ada-90e3-08580e06296b` |
| 26 | 大厂 | 小米 | [Android技术专家](https://xiaomi.jobs.f.mioffice.cn/index/position/7472273416906932332/detail) | 北京 | `7472273416906932332` |
| 27 | 大厂 | 小米 | [Android研发工程师](https://xiaomi.jobs.f.mioffice.cn/index/position/7597335529865038131/detail) | 北京 | `7597335529865038131` |
| 28 | 大厂 | 小米 | [Android高级开发工程师](https://xiaomi.jobs.f.mioffice.cn/index/position/7615104256286771506/detail) | 南京 | `7615104256286771506` |
| 29 | 大厂 | 小米 | [Android高级开发工程师](https://xiaomi.jobs.f.mioffice.cn/index/position/7612550167656433971/detail) | 南京 | `7612550167656433971` |
| 30 | 大厂 | 小米 | [Android功耗优化工程师](https://xiaomi.jobs.f.mioffice.cn/index/position/7662558675920046363/detail) | 南京 | `7662558675920046363` |
| 31 | 大厂 | 小米 | [Android内存优化工程师](https://xiaomi.jobs.f.mioffice.cn/index/position/7665159806885841203/detail) | 南京 | `7665159806885841203` |
| 32 | 大厂 | 滴滴 | [Android开发工程师](https://talent.didiglobal.com/social/p/64327) | 杭州 | `64327` |
| 33 | 大厂 | 滴滴 | [Android高级/资深开发工程师（北京/杭州）](https://talent.didiglobal.com/social/p/63737) | 北京 | `63737` |
| 34 | 大厂 | 滴滴 | [高级Android工程师](https://talent.didiglobal.com/social/p/61503) | 北京 | `61503` |
| 35 | 大厂 | 滴滴 | [Android OS专家工程师](https://talent.didiglobal.com/social/p/60002) | 北京 | `60002` |
| 36 | 大厂 | 滴滴 | [Android高级工程师/架构师 风控方向（北京/杭州）](https://talent.didiglobal.com/social/p/64810) | 北京 | `64810` |
| 37 | 大厂 | 滴滴 | [安全SDK研发工程师-Android方向](https://talent.didiglobal.com/social/p/62268) | 北京 | `62268` |
| 38 | 大厂 | 滴滴 | [Android高级研发工程师](https://talent.didiglobal.com/social/p/64870) | 杭州 | `64870` |
| 39 | 大厂 | 网易 | [安卓开发工程师](https://hr.163.com/) | 广州 | `75996` |
| 40 | 大厂 | 快手 | [Android 开发工程师（可灵AI专项）](https://zhaopin.kuaishou.cn/recruit/e/#/official/social/job-info/22378) | 北京 | `22378` |
| 41 | 中厂 | 小红书 | [Android开发专家](https://job.xiaohongshu.com/social/position/11752) | 北京、上海 | `11752` |
| 42 | 中厂 | 小红书 | [Android开发工程师-国际化](https://job.xiaohongshu.com/social/position/16373) | 深圳、北京 | `16373` |
| 43 | 中厂 | 小红书 | [Android研发工程师-直播方向](https://job.xiaohongshu.com/social/position/2827) | 北京、深圳 | `2827` |
| 44 | 中厂 | 小红书 | [直播 iOS/Android 业务架构师](https://job.xiaohongshu.com/social/position/21322) | 北京、深圳 | `21322` |
| 45 | 中厂 | 小红书 | [直播 Android 业务架构师（POC）](https://job.xiaohongshu.com/social/position/21316) | 北京、深圳 | `21316` |
| 46 | 中厂 | 小红书 | [Android音视频开发工程师/架构师](https://job.xiaohongshu.com/social/position/7567) | 北京、上海 | `7567` |
| 47 | 中厂 | 小红书 | [Android开发工程师-小程序方向](https://job.xiaohongshu.com/social/position/10352) | 北京、上海 | `10352` |
| 48 | 中厂 | 小红书 | [Android 开发工程师-主播创作](https://job.xiaohongshu.com/social/position/19865) | 北京、上海 | `19865` |
| 49 | 中厂 | 小红书 | [性能稳定性工程师-Android/iOS/鸿蒙方向](https://job.xiaohongshu.com/social/position/13604) | 北京、上海 | `13604` |
| 50 | 中厂 | 哔哩哔哩 | [资深Android开发工程师（AI）](https://jobs.bilibili.com/social/positions/28592) | 上海 | `28592` |
| 51 | 中厂 | 携程 | [高级/资深Android开发工程师](https://job.ctrip.com/#/experienced/job-detail/MJ032645) | 上海 | `MJ032645` |

## 五、已排除的典型结果

- 百度 Android 逆向工程师、移动端测试开发、视觉设计、iOS-only、鸿蒙-only 等结果。
- 网易“安卓逆向开发工程师”及 Android 仅作为游戏引擎多平台运行目标的职位。
- 携程搜索结果中的 UI 设计师。
- B站当前 Android 搜索只有 1 条准确研发岗，其余没有可纳入结果。
- 快手当前 Android 搜索只有 1 条全职岗位。

## 六、可复现说明

公开接口会随官网改版而变化。核验时使用的关键入口包括：

```text
https://careers.tencent.com/tencentcareer/api/post/Query
https://careers.tencent.com/tencentcareer/api/post/ByPostId
https://talent.baidu.com/httservice/getPostListNew
https://talent.didiglobal.com/recruit-portal-service/api/job/front/view/{id}
https://hr.163.com/api/hr163/position/queryPage
https://jobs.bilibili.com/api/srs/position/positionList
```

复核时应同时查看职位详情页是否仍有投递入口；仅接口返回正文不代表职位永远有效。

## 关联文档

- [市场总览与大中厂对比](./android-job-market-2026-07-30.md)
- [逐公司高频要求与职责](./android-job-requirements-by-company-2026-07-30.md)
- [2026 年 7 月发布/更新岗位单独清单](./android-job-postings-after-july-2026-07-30.md)
