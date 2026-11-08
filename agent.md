# CLI Agent 入口

先阅读本仓库的 [plan.md](plan.md)，再读取 [Core 共享 Agent 规则](https://github.com/ShitBot-Team/ShitBotUltra/blob/main/agent.md)和[贡献指南](https://github.com/ShitBot-Team/ShitBotUltra/blob/main/CONTRIBUTING.md)。这些规则适用于本仓库，公共内容只在 Core 维护。

同级克隆时可直接读取 `../ShitBotUltra/agent.md`、`../ShitBotUltra/CONTRIBUTING.md` 及其引用文件；无法读取时明确说明缺失，不自行编造规则。

本仓库只负责 Go 启动入口、参数、日志出口和 Core 生命周期。采用标准库 `flag`，不引入 Cobra，不复制 Core 业务或 WebUI 源码；跨仓库只调用 Core 的公开包。当前仅做规划，README 后续再写。
