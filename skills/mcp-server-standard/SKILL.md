---
name: mcp-server-standard
description: "Rules (MCP-* permanent ids) for building MCP servers aligned with MCP 2026-07-28 (and backward-compatible 2025-06-18 negotiation), split into Profile A (Stateless Wrapper) and Profile B (Stateful Engineering Host): protocol and session affinity, client-safe JSON Schema without root combinators, catalog tiering, three-stage write safety (dryRun, PlanHash, backup), workbench:<name> secret references, OUTCOME_UNKNOWN unsettled call ledger without whole-session freeze, process-isolated vendor SDK adapters, and verification. Use this skill whenever you design, write or review an MCP server, MCP tool, AI client tool schema, or vendor API automation adapter, or MCP 服务、MCP 工具、工具设计、写入审批、工程宿主. Not for simply calling an existing MCP server."
license: CC-BY-4.0
compatibility: "Use together with general-engineering-standard; for local servers also desktop-app-standard."
metadata:
  source: "https://github.com/asckye/engineering-standards"
---

# MCP 服务规范

规则全文在 `references/`，均采用 `MCP-<域>-nn` 永久编号。两条核心检验标准：**模型第一次看到工具就能用对；模型或通道出错时，真实工程与设备不会被写坏**。

级别的含义、混合定级（`GEN-GOV-14`）与五级冲突裁决栈（`GEN-GOV-13`）见 `general-engineering-standard`。本规范比通用规范更具体，冲突时以本规范为准；除 `references/` 明确写明的例外外，不放宽上游 MUST。

## 第一步：声明架构档位（Architecture Profile）

开工或评审前先确认服务所属架构档位，不同档位适用不同的跨调用状态规则（[概述](references/overview.md#mcp-profiles)）：

| 档位 | 典型场景 | 核心状态与隔离要求 |
|---|---|---|
| **Profile A：无状态包装型**（Stateless Wrapper） | SaaS REST API、数据库查询、文档检索、轻量文件服务 | 请求自包含；跨调用对象用不透明显式句柄引用，写工具每次显式传入目标资源身份（MCP-PRO-09、MCP-TL-45） |
| **Profile B：有状态工程宿主型**（Stateful Engineering Host） | TIA Portal、EPLAN、CAD/CAE、IDE 宿主（重型单实例工程、COM/STA 亲和、数百个工具） | 允许显式生命周期工具（`Connect → Attach/Open → 操作 → Save → Disconnect`）维护单一权威会话；HTTP 下强制会话路由亲和（MCP-PRO-26）；宿主与原生 SDK 强制进程隔离（MCP-ENG-02） |

能修改真实工程或设备的服务至少按 `M` 级执行；涉及工业现场设备在线写入或高价值工程资产覆盖的子域按 `L` 级执行（可采用 `GEN-GOV-14` 混合定级）。

## 最小清单

开工时先核对这 15 条红线（清单仅作导航入口，其余适用规则照常生效）：

1. **协议与会话边界清晰**：支持 MCP `2026-07-28`（可协商兼容 `2025-06-18`）；Profile A 每次显式传目标标识，Profile B 在 HTTP 下强制绑定会话亲和并拒绝无上下文越权调用（MCP-PRO-02、MCP-PRO-09、MCP-PRO-26）。
2. **根级 Schema 禁组合器**：`inputSchema` 根节点为 `type: "object"`，严禁根级 `oneOf`/`anyOf`/`allOf`；互斥与条件必填在宿主准入层确定性校验并返回 `INVALID_ARGUMENT`（MCP-TL-14、MCP-TL-15、MCP-TL-37）。
3. **封闭词表与单源示例**：动作词取自封闭词表，数值参数带单位后缀，工具调用示例集中单源维护并经契约检查校验（MCP-TL-05、MCP-TL-06、MCP-TL-08、MCP-TL-17）。
4. **错误与结果可判定**：写工具统一携带 `execution` 状态，错误对象含 `code`、`message`、`retryable`，只读失败绝不伪装为空列表（MCP-PRO-05、MCP-TL-21、MCP-TL-23、MCP-TL-30、MCP-WS-17）。
5. **三段式写保护**：高危写工具支持只读预览（`[L]` 默认 `dryRun`）→ 签发绑定目标状态指纹与输入文件哈希的 `planHash` → 执行前原子复核防陈旧覆盖 `PLAN_STALE`（MCP-WS-04、MCP-WS-05、MCP-WS-06、MCP-WS-13、MCP-WS-37）。
6. **独立人工防误触审批**：写入由人在独立审批界面确认（客户端参数或表单不可替代），500 ms 防误触且回车不批准，拒绝/超时/无窗口均不执行（MCP-WS-07、MCP-WS-09、MCP-WS-11）。
7. **未知结果进未决账本，不锁死全会话**：派发后中断无证据时必须返回 `OUTCOME_UNKNOWN` 且严禁自动重放；记入持久化 `unsettled` 未决账本拦截同目标重复写入并在 `Save` 时告警，不阻塞只读诊断（MCP-WS-18、MCP-WS-20、MCP-WS-22、MCP-WS-23、MCP-WS-24、MCP-WS-41）。
8. **先审计、先备份再破坏性覆盖**：写入前落盘“开始”审计记录；覆盖或删除高价值对象前先导出可校验备份，无法备份时以 `BACKUP_UNAVAILABLE` 拒绝（MCP-WS-26、MCP-WS-27）。
9. **凭据符号引用与全程脱敏**：敏感设备口令采用 `workbench:<name>` 符号引用并在最终派发副本中替换，明文永不进入模型上下文、日志、`planHash` 与回显（MCP-WS-32、MCP-WS-45）。
10. **外部命令白名单与安全开关隔离**：只执行随产品发布的白名单命令，安全配置仅人可改，没有任何工具能关闭自身保护（MCP-WS-01、MCP-WS-03、MCP-WS-14）。
11. **项目文本防注入与路径防越界**：工程内自由文本只作数据字段返回并剥除双向/控制字符；路径防穿越且不静默覆盖已有文件（MCP-WS-10、MCP-WS-28、MCP-WS-29、MCP-WS-30）。
12. **本机 IPC 与网络边界收紧**：本机管道用受保护 DACL + 双向 SID/映像路径核验；HTTP 默认关闭，开启时禁 `0.0.0.0` 并强制校验 `Host`/`Origin`，stdout 只输出协议帧（MCP-WS-34、MCP-PRO-18、MCP-PRO-20、MCP-PRO-23）。
13. **宿主与原生 SDK 进程隔离**：目标 API 仅在适配层出现，Worker/插件与 Host 进程隔离，严格遵守 STA/MTA 线程亲和，调用串行且带分类超时（MCP-ENG-01、MCP-ENG-02、MCP-ENG-03、MCP-ENG-05、MCP-ENG-08）。
14. **按 API 证据注册版本能力**：工具仅在有出处证据的目标版本注册，断开时不隐式保存或复位目标（MCP-ENG-09、MCP-ENG-11、MCP-ENG-13、MCP-ENG-15）。
15. **契约快照与失败路径全验证**：工具契约入快照防漂移，同一主版本只做增量，写入失败路径有自动化测试，实机结果记入台账（MCP-VER-02、MCP-VER-03、MCP-VER-05、MCP-VER-07、MCP-VER-09）。

## 按任务读规则

| 正在做 | 读 |
|---|---|
| 确定架构档位（Profile A / B）、适用范围、与通用规范的例外映射 | [概述](references/overview.md) |
| 协议修订协商、会话亲和、断流重发、本机/局域网传输边界 | [01 协议层](references/01-protocol.md) |
| 工具命名风格、根级 Schema 禁组合器、80+ 工具分档预算、单源示例、结果与错误 | [02 工具设计层](references/02-tool-design.md) |
| 风险分级、三段式写保护、500 ms 防误触审批、`unsettled` 未决账本、`workbench:<name>` 凭据引用、审计备份 | [03 写入安全层](references/03-write-safety.md) |
| Host/Worker 进程隔离、COM STA/MTA 线程亲和、多版本编译与 API 证据、事务与弹窗拦截 | [04 工程软件适配层](references/04-engineering-adapters.md) |
| 工具规格、契约快照、单源示例校验、失败路径测试、Agent 评测与实机台账 | [05 验证层](references/05-verification.md) |
| 编写新工具或契约变更规格 | [工具规格模板](assets/tool-spec.md) |
| 查阅与历史版本（`1.1` 领域 A/C、`2.x/3.0`）的规则对照 | [历史对照表](references/handbook-mapping.md) |

---

《工程开发规范》，asckye，CC BY 4.0，https://github.com/asckye/engineering-standards
