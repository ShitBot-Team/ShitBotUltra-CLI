# ShitBotUltra CLI 计划

状态：仓库已建立，当前只包含计划、协作入口和许可证，尚未实现可执行程序。

## 定位与语言

使用 **Go + 标准库 `flag`**，命令名为 `sbu`，Windows 文件名为 `sbu.exe`。参考 [LuckyLillia.CLI](https://github.com/LLOneBot/LuckyLillia.CLI) 的直接启动、持续日志和少量参数体验；具体依据与语言取舍统一见 [Core 参考文档](https://github.com/ShitBot-Team/ShitBotUltra/blob/main/docs/plan/05-参考项目与依据.md)。

CLI 在自己的进程内托管 Go Core。业务实现与 WebUI 源码都归 Core，CLI 固定依赖 Core 发布版本，并随可执行文件携带该版本的内置 WebUI 资源。

## 计划入口

| 入口 | 预期行为 |
| --- | --- |
| `sbu` | 直接启动 Core，输出日志和本机管理地址 |
| `sbu serve` | 与直接运行等价，供 Desktop、服务包装器或容器显式调用 |
| `--config-dir` | 选择配置目录，同一目录只允许一个 Core 写入者 |
| `--webui` / `--no-webui` | 显式开启或关闭 WebUI，两个开关互斥 |
| `--debug` | 输出更详细但仍脱敏的日志 |
| `--help` / `--version` | 只展示信息，不创建配置、不启动 Core、不连接网络 |
| `sbu config validate` | 只读校验配置草稿或 stdin，不取实例锁、不启动机器人连接 |
| `sbu update check` | 拟定：检查 GitHub Releases，显示当前 / 可用版本、兼容信息和对应平台资产 |
| `sbu update` | 拟定：下载匹配资产、核对 SHA-256，自动完成替换和重启流程 |

这是拟定行为，不能作为当前版本的使用说明。首次直接启动默认启用本机 WebUI；后续启动遵守持久化配置，显式参数优先。完整配置、安全和实例所有权规则以 Core 文档为准。

## 本仓库任务

1. 固化入口参数、退出码、标准输出 / 错误输出与信号处理；用 `flag.FlagSet` 维护有限命令入口。
2. 接入 Core 公开 `runtime` 包，由 Core 管理配置、数据库、连接和业务；取消上下文时完成退出。
3. 提供 Desktop 所需的 `serve --no-webui` 与只读配置校验入口，避免启动重复实例。
4. 形成 Windows / Linux 分发方案，记录 OS、架构、Core / WebUI 版本、资源来源和对应文件 SHA-256。
5. 加入启动后的异步版本检查与终端提示，提供检查 / 升级命令；按组件、OS、架构和安装方式选择 GitHub Release 中唯一匹配资产，不下载全部文件。只核对 SHA-256，不设计发行包 sig、公钥与轮换。
6. 更新复用 Core 的状态、兼容信息和有界任务；Windows 由退出后的 helper 替换可执行文件，重启时保留配置。支持关闭检查、选择通道和用户启用的无人值守升级，失败保持可用旧版本。
7. 后续白名单导入命令复用 Core 单文件 / 多文件合并服务，插件、适配器和 Chromium 模板都由 Core 管理，不复制实现。

逻辑组件标识为 `shitbotteam.ultra.cli`；Go module 规划为 `github.com/ShitBot-Team/ShitBotUltra-CLI`，不以点分包名替换 Go 导入路径。目录树及模块依赖只在 Core 的结构文档维护。

## 公共文档引用

- [总体规划](https://github.com/ShitBot-Team/ShitBotUltra/blob/main/docs/plan/01-总体规划.md)：语言、进程与使用体验。
- [仓库结构与开发规范](https://github.com/ShitBot-Team/ShitBotUltra/blob/main/docs/plan/02-仓库结构与开发规范.md)：CLI 目录、跨仓库公开包、版本固定与命名。
- [协议配置与迁移](https://github.com/ShitBot-Team/ShitBotUltra/blob/main/docs/plan/03-协议配置与迁移.md)：实例锁、配置、只读校验与维护命令。
- [思维导图](https://github.com/ShitBot-Team/ShitBotUltra/blob/main/docs/plan/04-思维导图.md)：五仓库关系。
- [扩展接口与数据导入](https://github.com/ShitBot-Team/ShitBotUltra/blob/main/docs/plan/06-扩展接口与数据导入.md)：插件、适配器、Chromium 与导入服务的归属。
- [公共代理规范](https://github.com/ShitBot-Team/ShitBotUltra/blob/main/AGENTS.md)与[贡献指南](https://github.com/ShitBot-Team/ShitBotUltra/blob/main/CONTRIBUTING.md)：工作范围、提交格式、签名与 PR；本地 AGENTS.md 为直接入口。

公共文档不在本仓库复制。许可证为 [AGPL-3.0-only](LICENSE)，统一说明见 [Core 许可证说明](https://github.com/ShitBot-Team/ShitBotUltra/blob/main/docs/licensing.md)。README 后续再写；后续实现范围由维护者指定，测试由维护者自行安排。
