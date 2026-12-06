# 工程与通用软件 MCP 服务规范

状态：4.0。

本规范面向开发与评审 MCP 服务的人和 AI 编码代理，吸收重型工业工程工作台（如 TIA Portal Openness、EPLAN 等）与通用 API 服务的实战验证经验定稿。核心检验标准有两条：**模型第一次看到工具就能用对；模型或通信出错时，真实工程与设备不会被写坏**。

## <a id="mcp-profiles"></a>两类架构档位（Architecture Profiles）

MCP 服务的失败模式高度取决于底层目标是“无状态远程/数据接口”还是“单实例有状态桌面工程宿主”。每个 MCP 服务必须在 `README.md` 或采用记录中声明所属档位：

1. **Profile A：无状态 API / 资源包装型（Stateless Wrapper）**
   - **典型场景**：SaaS REST API、数据库只读或事务接口、文档检索、无会话本地工具。
   - **核心特征**：每次工具调用自包含，不依赖连接或进程内存中的隐式“当前工程”；所有写工具显式传入目标资源标识（`MCP-PRO-08`、`MCP-PRO-09`、`MCP-TL-45`）。
2. **Profile B：有状态重型工程宿主型（Stateful Engineering Host）**
   - **典型场景**：TIA Portal、EPLAN、CAD/CAE、EDA、IDE 自动化宿主（打开单个重型工程耗时数秒至数分钟、受厂商许可证与 COM STA/MTA 线程亲和约束、暴露数十至数百个细粒度工具）。
   - **核心特征**：
     - 允许通过显式生命周期工具（`Connect` → `Attach` / `Open` → 会话内操作 → `Save` → `Disconnect`）维护**单一权威会话状态**（`MCP-PRO-25`）；
     - HTTP 传输下强制校验会话路由绑定（Session Affinity），拒绝无会话上下文的越权调用（`MCP-PRO-26`）；
     - 宿主（Host）与厂商原生 SDK（COM / Native DLL）**强制进程隔离**（`MCP-ENG-02`），Worker 崩溃不拖死宿主协议层与未决审计账本。

## 适用范围与等级

- **等级要求**：纯只读本地辅助脚本可按 `S` 级；对外发布或能修改用户文件/业务数据的服务至少按 `M` 级；连接真实工业现场设备（PLC、驱动）或修改高价值工程资产（TIA / EPLAN / CAD 正式工程）的写链路按 `L` 级执行（支持按 [`GEN-GOV-14`](../../general-engineering-standard/references/00-purpose.md#GEN-GOV-14) 采用“整体 `M` + 写入安全子域 `L`”混合定级）。
- **远程多租户服务**：协议层与工具设计层照常适用；多租户鉴权采用标准 OAuth 2.1 / OIDC（不按本机 `MCP-PRO-19`、`MCP-PRO-23`），不可信内容与路径安全（`MCP-WS-28`、`MCP-WS-29`、`MCP-WS-32`）始终适用。

## 五层结构

| 层 | 文件 | 前缀 | 内容 |
|---|---|---|---|
| 协议层 | [01-protocol.md](01-protocol.md) | `MCP-PRO` | MCP `2026-07-28` 与 `2025-06-18` 兼容协商、Profile A/B 会话边界、断流重发、本机/HTTP 传输安全 |
| 工具设计层 | [02-tool-design.md](02-tool-design.md) | `MCP-TL` | 双命名风格预设、根级 Schema 禁组合器、80+ 工具分档与上下文预算、单源示例库、结果与错误 |
| 写入安全层 | [03-write-safety.md](03-write-safety.md) | `MCP-WS` | 分级、三段式写保护（`dryRun` + `planHash` + 备份）、500 ms 防误触审批、`unsettled` 未决账本、`workbench:<name>` 凭据引用 |
| 工程软件适配层 | [04-engineering-adapters.md](04-engineering-adapters.md) | `MCP-ENG` | Host/Worker 进程隔离、STA/MTA 单元线程亲和、多版本编译与 API 证据、事务与弹窗拦截 |
| 验证层 | [05-verification.md](05-verification.md) | `MCP-VER` | 工具规格、契约快照、单源示例校验、失败路径测试、Agent 评测、实机台账 |

另有[工具规格模板](../assets/tool-spec.md)和[历史版本对照表](handbook-mapping.md)。

## 级别与通用规范衔接

级别判定遵循[通用规范 0.7](../../general-engineering-standard/references/00-purpose.md#purpose-levels) 与 `GEN-META-01`。标 `[规范]` 的规则源自 MCP 官方规范要求。

[通用规范](../../general-engineering-standard/references/contents.md)照常适用；在本机或工控机运行的服务同时采用[桌面与本机软件规范](../../desktop-app-standard/references/rules.md)中的本机软件、Windows、打包和诊断规则；非 MCP 形态但经厂商 API 驱动工程软件的工具同样遵守[工程软件适配层](04-engineering-adapters.md)。

本规范与通用规范或桌面规范存在差异处，以本规范以下明确细化为准：`MCP-WS-23`（调用级未决账本）细化 `GEN-ERR-08`；`MCP-WS-29` 细化 `GEN-SEC-07`；`MCP-WS-33` 细化 `GEN-SEC-12`；`MCP-WS-15`、`MCP-WS-16` 细化 `GEN-PRIN-04`、`GEN-SEC-03`；`MCP-ENG-15` 细化 `GEN-PRIN-01`；`MCP-WS-34` 细化本机管道规则；`MCP-PRO-18`、`MCP-PRO-19`、`MCP-PRO-23` 细化本机 HTTP 规则；`MCP-WS-25`、`MCP-PRO-13` 细化 `GEN-ERR-16`。服务将项目内容作为工具结果返回给用户自行配置的客户端时，不受 `GEN-AI-18`、`GEN-AI-21` 约束（[19.5](../../general-engineering-standard/references/19-ai.md#ai-data)），用户文档写明工具结果会经客户端发往所选模型即可。

已发布的工具名、参数名和结果字段属于对外契约，在五级冲突裁决栈（`GEN-GOV-13`）中高于风格建议，**严禁仅因迎合命名风格而做破坏性改名**。

## 术语

| 词 | 含义 |
|---|---|
| 宿主（Host） | MCP 服务主进程，负责协议协商、准入校验、人工审批、未决账本与防篡改审计 |
| 工作进程（Worker）/ 适配层 | 隔离承载目标原生 SDK / COM 调用的子进程或受控插件 |
| 目标（Target） | 服务操作的工程软件实例、工程文件或物理设备 |
| 预览（Preview / `dryRun`） | 只读计算变更清单并签发 `planHash`，不写入目标、文件或设备 |
| 计划哈希（`planHash`） | 绑定目标身份、受影响对象状态指纹、去敏参数摘要与输入文件哈希的摘要值 |
| 未决账本（`unsettled` ledger） | 记录派发后结果未知（`OUTCOME_UNKNOWN`）调用的持久化清单，用于拦截同目标重复写入并在保存时告警 |
| 工作台凭据引用（`workbench:<name>`） | 工具参数中代替明文口令传递的符号引用，由本机受保护 UI 采集并在最终派发前替换 |
| 一次性项目（Scratch Project） | 由宿主在受控路径下创建和认定的试验副本，可随时丢弃 |

---

[通用规范](../../general-engineering-standard/references/contents.md) · [下一层：01 协议层 →](01-protocol.md)
