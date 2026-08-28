# 再帮我调研一下，所有涉及harness的岗位，就是做agent的公司里，那些非模型类的工作

> 原对话日期：2026-07-31  
> Codex 会话 ID：`019fb739-b2c3-7ab2-a808-96200188364c`  
> Source hash：`1181526259f49ef770d3a6fadc40a82b518169d963a1470ced6b7453184f4c19`

## 问题

再帮我调研一下，所有涉及harness的岗位，就是做agent的公司里，那些非模型类的工作

## 核心结论

调研完成，完整报告在 [ai-client-roles-current-2026-08-22.md]([本机路径已省略])。

核心结论：当前 AI 客户端岗位的重点已经不是“聊天 UI + 模型 API”，而是六类工作：

- **AI 原生交互**：流式输出、任务进度、确认、取消、接管、恢复和错误解释。
- **Agent Runtime**：任务状态机、工具调用、Memory、Checkpoint、重试、幂等和结果验证。
- **系统能力**：Android Framework、Binder、无障碍、权限、文件/进程/设备 API、Computer/Phone Use。
- **端侧与端云**：模型路由、弱网降级、状态同步、量化、NPU/GPU、内存和功耗优化。
- **质量与安全**：Golden Tasks、Trace、离线回放、回归评测、沙箱、凭证隔离和审计。
- **AI Coding/产品工程**：IDE、CLI、MCP、构建测试、自动修复，以及订阅、实验、灰度和用户增长。

对 Android 背景，现实投递顺序是：**AI App/Agent UX → Agent Phone/客户端评测 → 端云协同/端侧性能 → Agent Runtime**。直接转纯模型后训练或高级 Runtime 岗，通常缺服务端、容器/分布式系统或 PyTorch/RL 证据。

本轮核验了 MiniMax、智谱、DeepSeek、字节、腾讯、小米，以及 OpenAI、Anthropic、Cursor、Replit、Cognition、Perplexity 的官方岗位。关键链接基本返回有效页面；DeepSeek 使用动态 Moka 页面，命令行只能读取页面壳，但官方列表和详情仍可核验。公开职位记录不等于实际 HC。


## 限制

以上内容是对原对话最终答复的脱敏摘要，结论仅代表原对话日期的上下文；未提供最终答复时，不视为已完成。
