# 《工程开发规范》v4.0 迁移与旧编号全量对照表

> 本文件由 `python build-tools/check_standards.py --write-migration` 从 `manifest/rule-index.json` 与 Git 历史标签（`v1.1`、`v2.0`、`v2.1`、`v3.0`）确定性生成（`GEN-PRIN-26`）。请勿手工编辑映射表。

## 1. 下游项目一键切入指南（`v1.1` / `v2.x` / `v3.0` → `v4.0`）

1. **更新规范声明与混合定级**：在项目 `README.md` 与 `CLAUDE.md` / `AGENTS.md` 将版本升至 `4.0`。工业工程工作台（如 `AutomationEngineeringWorkbench`、`EplanWorkbench`）可按 [`GEN-GOV-14`](skills/general-engineering-standard/references/00-purpose.md#GEN-GOV-14) 声明“整体按 `M` 级，写入审批、设备在线写入与防工程损坏链路按 `L` 级”，并在 MCP 服务中声明所属架构档位（**Profile A 无状态包装** vs **Profile B 有状态工程宿主**）。
2. **声明五级冲突裁决栈与偏差前缀**：在 `docs/standards/README.md` 写入五级裁决顺序（[`GEN-GOV-13`](skills/general-engineering-standard/references/00-purpose.md#GEN-GOV-13)），将项目自身的长期偏差编号改为 `DEV-GEN-nn`、`DEV-MCP-nn`、`DEV-DSK-nn`、`DEV-HMI-nn` 等前缀，消除与上游永久编号撞车。
3. **清理冗余豁免 ADR**：对照下方 **2.1 降级减负表** 与 **2.2 收归 `[L]` 表**，归档或移除此前因工具命名大小写（现支持 `PascalCase` 或 `snake_case` 二选一）、ADR 目录位置（现支持 `docs/adr/` 或 `docs/standards/decisions/`）、无商业代码签名证书、本机隔离网络免静态密钥及纯管理台账而被迫编写的豁免 ADR。
4. **脚本化替换旧规则引用**：直接读取机器索引 `manifest/rule-index.json` 的 `replaces` 字段（或对照下方第 3、4 节总表），将代码注释、门禁脚本、ADR 与文档中的旧编号批量替换为 `v4.0` 永久 `ruleId` 与 `<file>#<ruleId>` 稳定锚点。
5. **核对 `v4.0` 新增实战红线**：重点核对根级 Schema 禁组合器（[`MCP-TL-15`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-15)）、`OUTCOME_UNKNOWN` 调用级 `unsettled` 未决账本（[`MCP-WS-23`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-23)）、工作台凭据符号引用 `workbench:<name>`（[`MCP-WS-45`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-45)）、人机共驾 500 ms 防误触（[`DSK-HITL-01`](skills/desktop-app-standard/references/ui.md#DSK-HITL-01)）、`net48`（NLS）与现代 `.NET`（ICU）双目标确定性及 COM 套间亲和（[`DSK-DOTNET-01`](skills/desktop-app-standard/references/windows.md#DSK-DOTNET-01)、[`DSK-DOTNET-02`](skills/desktop-app-standard/references/windows.md#DSK-DOTNET-02)）、可机器断言无障碍（[`DSK-UI-04`](skills/desktop-app-standard/references/ui.md#DSK-UI-04)、[`DSK-UI-08`](skills/desktop-app-standard/references/ui.md#DSK-UI-08)）、防放宽棘轮门禁（[`GEN-ENF-04`](skills/general-engineering-standard/references/24-enforcement.md#GEN-ENF-04)）与目录搬迁两步提交等价铁律（[`GEN-QUAL-19`](skills/general-engineering-standard/references/04-quality.md#GEN-QUAL-19)）。

---

## 2. `v3.0 → v4.0` 级别与分级调整汇总

### 2.1 从 `MUST` 降级为 `SHOULD`（消除中小项目合规税）

| `v3.0` 编号 | `v3.0` 级别 | `v4.0` 永久编号 | `v4.0` 级别 | 最低适用等级 |
|---|---|---|---|---|
| `SEC-16` | `MUST` | [`DSK-IPC-03`](skills/desktop-app-standard/references/local-software.md#DSK-IPC-03) | `SHOULD` | `M` |
| `ACC-04` | `MUST` | [`GEN-ACC-04`](skills/general-engineering-standard/references/27-acceptance-delivery.md#GEN-ACC-04) | `SHOULD` | `M` |
| `ACC-07` | `MUST` | [`GEN-ACC-07`](skills/general-engineering-standard/references/27-acceptance-delivery.md#GEN-ACC-07) | `SHOULD` | `M` |
| `AI-24` | `MUST` | [`GEN-AI-24`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-24) | `SHOULD` | `M` |
| `AI-26` | `MUST` | [`GEN-AI-26`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-26) | `SHOULD` | `M` |
| `CMT-04` | `MUST` | [`GEN-CMT-04`](skills/general-engineering-standard/references/04-quality.md#GEN-CMT-04) | `SHOULD` | `M` |
| `CODE-18` | `MUST` | [`GEN-CODE-18`](skills/general-engineering-standard/references/03-code.md#GEN-CODE-18) | `SHOULD` | `M` |
| `DOC-06` | `MUST` | [`GEN-DOC-06`](skills/general-engineering-standard/references/20-documentation.md#GEN-DOC-06) | `SHOULD` | `M` |
| `EOL-01` | `MUST` | [`GEN-EOL-01`](skills/general-engineering-standard/references/29-support-retirement.md#GEN-EOL-01) | `SHOULD` | `M` |
| `EOL-04` | `MUST` | [`GEN-EOL-04`](skills/general-engineering-standard/references/29-support-retirement.md#GEN-EOL-04) | `SHOULD` | `M` |
| `EOL-05` | `MUST` | [`GEN-EOL-05`](skills/general-engineering-standard/references/29-support-retirement.md#GEN-EOL-05) | `SHOULD` | `M` |
| `EOL-07` | `MUST` | [`GEN-EOL-07`](skills/general-engineering-standard/references/29-support-retirement.md#GEN-EOL-07) | `SHOULD` | `M` |
| `FAST-04` | `MUST` | [`GEN-FAST-04`](skills/general-engineering-standard/references/00d-fast-delivery.md#GEN-FAST-04) | `SHOULD` | `M` |
| `GIT-04` | `MUST` | [`GEN-GIT-04`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-GIT-04) | `SHOULD` | `M` |
| `OPS-01` | `MUST` | [`GEN-OPS-01`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-01) | `SHOULD` | `M` |
| `OPS-02` | `MUST` | [`GEN-OPS-02`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-02) | `SHOULD` | `M` |
| `OPS-09` | `MUST` | [`GEN-OPS-09`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-09) | `SHOULD` | `M` |
| `OPS-17` | `MUST` | [`GEN-OPS-17`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-17) | `SHOULD` | `M` |
| `OPS-21` | `MUST` | [`GEN-OPS-21`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-21) | `SHOULD` | `M` |
| `OPS-23` | `MUST` | [`GEN-OPS-23`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-23) | `SHOULD` | `M` |
| `P-12` | `MUST NOT` | [`GEN-PRIN-12`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-12) | `SHOULD NOT` | `M` |
| `P-13` | `MUST NOT` | [`GEN-PRIN-13`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-13) | `SHOULD NOT` | `M` |
| `Q-03` | `MUST` | [`GEN-QUAL-03`](skills/general-engineering-standard/references/04-quality.md#GEN-QUAL-03) | `SHOULD` | `M` |
| `SEC-43` | `MUST` | [`GEN-SEC-43`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-43) | `SHOULD` | `M` |
| `SEC-44` | `MUST` | [`GEN-SEC-44`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-44) | `SHOULD` | `M` |
| `PRO-19` | `MUST` | [`MCP-PRO-19`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-19) | `SHOULD` | `M` |
| `WS-21` | `MUST` | [`MCP-WS-21`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-21) | `SHOULD` | `M` |

### 2.2 收归 `[L]` 级的高可靠与工业重资产规则

| `v3.0` 编号 | `v3.0` 级别与范围 | `v4.0` 永久编号 | `v4.0` 级别 | 最低适用等级 |
|---|---|---|---|---|
| `ACC-01` | `MUST`（`M+`） | [`GEN-ACC-01`](skills/general-engineering-standard/references/27-acceptance-delivery.md#GEN-ACC-01) | `MUST` | `L` |
| `ACC-02` | `MUST`（`M+`） | [`GEN-ACC-02`](skills/general-engineering-standard/references/27-acceptance-delivery.md#GEN-ACC-02) | `MUST` | `L` |
| `ACC-08` | `MUST`（`M+`） | [`GEN-ACC-08`](skills/general-engineering-standard/references/27-acceptance-delivery.md#GEN-ACC-08) | `MUST` | `L` |
| `ARC-14` | `MUST`（`M+`） | [`GEN-ARC-14`](skills/general-engineering-standard/references/02-architecture.md#GEN-ARC-14) | `MUST` | `L` |
| `ARC-15` | `SHOULD`（`M+`） | [`GEN-ARC-15`](skills/general-engineering-standard/references/02-architecture.md#GEN-ARC-15) | `MUST` | `L` |
| `ERR-08` | `MUST`（`M+`） | [`GEN-ERR-08`](skills/general-engineering-standard/references/05-errors.md#GEN-ERR-08) | `MUST` | `L` |
| `OPS-12` | `MUST`（`M+`） | [`GEN-OPS-12`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-12) | `MUST` | `L` |
| `OPS-13` | `MUST`（`M+`） | [`GEN-OPS-13`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-13) | `MUST` | `L` |
| `OPS-16` | `MUST`（`M+`） | [`GEN-OPS-16`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-16) | `MUST` | `L` |
| `OPS-25` | `MUST`（`M+`） | [`GEN-OPS-25`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-25) | `MUST` | `L` |
| `P-01` | `MUST`（`M+`） | [`GEN-PRIN-01`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-01) | `MUST` | `L` |
| `P-04` | `MUST`（`M+`） | [`GEN-PRIN-04`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-04) | `MUST` | `L` |
| `SEC-03` | `MUST`（`M+`） | [`GEN-SEC-03`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-03) | `MUST` | `L` |
| `SEC-04` | `MUST`（`M+`） | [`GEN-SEC-04`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-04) | `MUST` | `L` |
| `SEC-05` | `MUST`（`M+`） | [`GEN-SEC-05`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-05) | `MUST` | `L` |
| `SEC-06` | `MUST`（`M+`） | [`GEN-SEC-06`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-06) | `MUST` | `L` |
| `SEC-41` | `MUST`（`M+`） | [`GEN-SEC-41`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-41) | `MUST` | `L` |
| `ENG-15` | `MUST`（`M+`） | [`MCP-ENG-15`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-15) | `MUST` | `L` |
| `VER-13` | `SHOULD`（`M+`） | [`MCP-VER-13`](skills/mcp-server-standard/references/05-verification.md#MCP-VER-13) | `SHOULD` | `L` |
| `WS-05` | `MUST`（`M+`） | [`MCP-WS-05`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-05) | `MUST` | `L` |
| `WS-26` | `MUST`（`M+`） | [`MCP-WS-26`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-26) | `MUST` | `L` |

### 2.3 `v4.0` 新增永久规则与升格规则

| 原编号 | 原级别 | `v4.0` 永久编号 | `v4.0` 级别 | 最低适用等级 |
|---|---|---|---|---|
| —（`v4.0` 新增） | — | [`DSK-DOTNET-01`](skills/desktop-app-standard/references/windows.md#DSK-DOTNET-01) | `MUST` | `M` |
| —（`v4.0` 新增） | — | [`DSK-DOTNET-02`](skills/desktop-app-standard/references/windows.md#DSK-DOTNET-02) | `MUST` | `M` |
| —（`v4.0` 新增） | — | [`DSK-HITL-01`](skills/desktop-app-standard/references/ui.md#DSK-HITL-01) | `MUST` | `M` |
| —（`v4.0` 新增） | — | [`DSK-HITL-02`](skills/desktop-app-standard/references/ui.md#DSK-HITL-02) | `MUST` | `M` |
| —（`v4.0` 新增） | — | [`DSK-HITL-03`](skills/desktop-app-standard/references/ui.md#DSK-HITL-03) | `MUST` | `M` |
| —（`v4.0` 新增） | — | [`DSK-UI-04`](skills/desktop-app-standard/references/ui.md#DSK-UI-04) | `MUST` | `M` |
| —（`v4.0` 新增） | — | [`DSK-UI-08`](skills/desktop-app-standard/references/ui.md#DSK-UI-08) | `MUST` | `M` |
| —（`v4.0` 新增） | — | [`GEN-AI-04`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-04) | `MUST` | `M` |
| —（`v4.0` 新增） | — | [`GEN-AI-05`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-05) | `SHOULD` | `L` |
| `ARC-15` | `SHOULD` | [`GEN-ARC-15`](skills/general-engineering-standard/references/02-architecture.md#GEN-ARC-15) | `MUST` | `L` |
| —（`v4.0` 新增） | — | [`GEN-DOC-12`](skills/general-engineering-standard/references/20-documentation.md#GEN-DOC-12) | `SHOULD` | `M` |
| —（`v4.0` 新增） | — | [`GEN-ENF-04`](skills/general-engineering-standard/references/24-enforcement.md#GEN-ENF-04) | `MUST` | `M` |
| —（`v4.0` 新增） | — | [`GEN-GOV-13`](skills/general-engineering-standard/references/00-purpose.md#GEN-GOV-13) | `MUST` | `M` |
| —（`v4.0` 新增） | — | [`GEN-GOV-14`](skills/general-engineering-standard/references/00-purpose.md#GEN-GOV-14) | `MAY` | `M` |
| —（`v4.0` 新增） | — | [`GEN-META-01`](skills/general-engineering-standard/references/00-purpose.md#GEN-META-01) | `MUST` | `M` |
| —（`v4.0` 新增） | — | [`GEN-QUAL-19`](skills/general-engineering-standard/references/04-quality.md#GEN-QUAL-19) | `MUST` | `M` |
| —（`v4.0` 新增） | — | [`HMI-WRT-05`](skills/hmi-standard/references/rules.md#HMI-WRT-05) | `MUST` | `M` |
| —（`v4.0` 新增） | — | [`MCP-PRO-25`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-25) | `MAY` | `M` |
| —（`v4.0` 新增） | — | [`MCP-PRO-26`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-26) | `MUST` | `M` |
| —（`v4.0` 新增） | — | [`MCP-TL-15`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-15) | `MUST NOT` | `M` |
| `TL-11` | `SHOULD` | [`MCP-TL-17`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-17) | `MUST` | `M` |
| —（`v4.0` 新增） | — | [`MCP-WS-45`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-45) | `MUST` | `L` |

---

## 3. `v1.1` 领域 A（`MCP-*`）与领域 C（`VND-*`）→ `v4.0` 跨代映射表

供直接从 `v1.1`（`ec8e722`）升级至 `v4.0` 的工程项目对照使用：

| `v1.1` 编号 | `v1.1` 级别 | `v4.0` 永久编号（含稳定锚点） |
|---|---|---|
| `MCP-01` | `SHOULD` | [`MCP-PRO-01`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-01)（`SHOULD`）、[`MCP-PRO-02`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-02)（`MUST`）、[`MCP-PRO-24`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-24)（`SHOULD`） |
| `MCP-03` | `MUST` | [`MCP-PRO-05`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-05)（`MUST`） |
| `MCP-04` | `SHOULD` | [`MCP-PRO-08`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-08)（`MUST NOT`）、[`MCP-PRO-09`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-09)（`MUST`）、[`MCP-PRO-10`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-10)（`MAY`） |
| `MCP-05` | `SHOULD` | [`MCP-TL-13`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-13)（`SHOULD`） |
| `MCP-07` | `SHOULD` | [`MCP-TL-05`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-05)（`MUST`）、[`MCP-TL-06`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-06)（`MUST`）、[`MCP-TL-42`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-42)（`SHOULD`） |
| `MCP-08` | `SHOULD` | [`MCP-TL-05`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-05)（`MUST`）、[`MCP-TL-07`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-07)（`SHOULD`） |
| `MCP-09` | `SHOULD` | [`MCP-TL-10`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-10)（`SHOULD`）、[`MCP-TL-17`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-17)（`MUST`） |
| `MCP-10` | `MUST NOT` | [`MCP-TL-12`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-12)（`MUST NOT`） |
| `MCP-11` | `MUST` | [`MCP-TL-14`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-14)（`MUST`）、[`MCP-TL-37`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-37)（`MUST`）、[`MCP-TL-43`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-43)（`SHOULD`） |
| `MCP-12` | `SHOULD` | [`MCP-TL-08`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-08)（`MUST`）、[`MCP-TL-09`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-09)（`SHOULD`）、[`MCP-TL-41`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-41)（`SHOULD`）、[`MCP-TL-43`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-43)（`SHOULD`） |
| `MCP-13` | `SHOULD` | [`MCP-TL-08`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-08)（`MUST`）、[`MCP-TL-44`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-44)（`SHOULD`） |
| `MCP-14` | `SHOULD` | [`MCP-TL-26`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-26)（`MUST`）、[`MCP-TL-40`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-40)（`SHOULD`）、[`MCP-TL-45`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-45)（`MUST`） |
| `MCP-15` | `SHOULD` | [`MCP-TL-19`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-19)（`SHOULD`） |
| `MCP-16` | `SHOULD` | [`MCP-TL-20`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-20)（`SHOULD`）、[`MCP-TL-21`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-21)（`MUST`） |
| `MCP-18` | `MUST` | [`MCP-WS-17`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-17)（`MUST`）、[`MCP-WS-20`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-20)（`MUST`） |
| `MCP-19` | `SHOULD` | [`MCP-TL-29`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-29)（`SHOULD`）、[`MCP-TL-30`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-30)（`MUST`）、[`MCP-TL-36`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-36)（`SHOULD`）、[`MCP-TL-39`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-39)（`SHOULD`） |
| `MCP-20` | `SHOULD` | [`MCP-TL-31`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-31)（`SHOULD`） |
| `MCP-21` | `SHOULD` | [`MCP-TL-32`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-32)（`SHOULD`）、[`MCP-TL-36`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-36)（`SHOULD`） |
| `MCP-22` | `MUST` | [`MCP-WS-01`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-01)（`MUST`）、[`MCP-WS-02`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-02)（`SHOULD`） |
| `MCP-23` | `MUST` | [`MCP-WS-04`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-04)（`MUST`）、[`MCP-WS-05`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-05)（`MUST`） |
| `MCP-24` | `SHOULD` | [`MCP-WS-06`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-06)（`MUST`） |
| `MCP-25` | `MUST` | [`MCP-WS-07`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-07)（`MUST`）、[`MCP-WS-11`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-11)（`MUST`）、[`MCP-WS-12`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-12)（`SHOULD`） |
| `MCP-26` | `MUST` | [`MCP-WS-13`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-13)（`MUST`） |
| `MCP-29` | `SHOULD` | [`MCP-TL-25`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-25)（`SHOULD`） |
| `MCP-30` | `SHOULD` | [`MCP-TL-26`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-26)（`MUST`）、[`MCP-TL-40`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-40)（`SHOULD`） |
| `MCP-31` | `SHOULD` | [`MCP-TL-28`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-28)（`SHOULD`） |
| `MCP-33` | `MUST` | [`MCP-ENG-11`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-11)（`MUST`） |
| `MCP-34` | `SHOULD` | [`MCP-TL-03`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-03)（`SHOULD`）、[`MCP-TL-16`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-16)（`SHOULD`） |
| `MCP-35` | `SHOULD` | [`MCP-TL-35`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-35)（`SHOULD`） |
| `MCP-36` | `SHOULD` | [`MCP-PRO-14`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-14)（`SHOULD`）、[`MCP-PRO-15`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-15)（`MAY`） |
| `MCP-37` | `SHOULD` | [`MCP-VER-02`](skills/mcp-server-standard/references/05-verification.md#MCP-VER-02)（`MUST`） |
| `MCP-38` | `SHOULD` | [`MCP-TL-17`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-17)（`MUST`）、[`MCP-VER-10`](skills/mcp-server-standard/references/05-verification.md#MCP-VER-10)（`SHOULD`） |
| `MCP-39` | `SHOULD` | [`MCP-VER-08`](skills/mcp-server-standard/references/05-verification.md#MCP-VER-08)（`SHOULD`） |
| `MCP-41` | `SHOULD` | [`MCP-VER-11`](skills/mcp-server-standard/references/05-verification.md#MCP-VER-11)（`SHOULD`）、[`MCP-VER-12`](skills/mcp-server-standard/references/05-verification.md#MCP-VER-12)（`SHOULD`） |
| `VND-01` | `MUST` | [`MCP-ENG-01`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-01)（`MUST`）、[`MCP-ENG-02`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-02)（`MUST`） |
| `VND-02` | `MUST` | [`MCP-ENG-03`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-03)（`MUST`） |
| `VND-03` | `MUST` | [`MCP-ENG-04`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-04)（`MUST`） |
| `VND-06` | `MUST` | [`MCP-ENG-13`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-13)（`MUST`） |
| `VND-07` | `SHOULD` | [`MCP-ENG-12`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-12)（`SHOULD`） |
| `VND-08` | `SHOULD` | [`MCP-ENG-12`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-12)（`SHOULD`） |
| `VND-09` | `MUST` | [`MCP-ENG-14`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-14)（`MUST`） |
| `VND-10` | `SHOULD` | [`MCP-ENG-18`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-18)（`SHOULD`） |
| `VND-11` | `MUST` | [`MCP-ENG-16`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-16)（`MUST`） |
| `VND-12` | `SHOULD` | [`MCP-ENG-17`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-17)（`SHOULD`）、[`MCP-ENG-26`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-26)（`MUST`） |
| `VND-13` | `SHOULD` | [`MCP-ENG-15`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-15)（`MUST`） |

---

## 4. `v1.1–v3.0` 全量旧编号 → `v4.0` 永久 `ruleId` 总对照表

### 4.1 通用工程规范（`GEN-*`）

| 旧编号（`v1.1–v3.0`） | `v4.0` 永久编号 | 级别 | `minTier` | 首次引入 |
|---|---|---|---|---|
| `ACC-01` | [`GEN-ACC-01`](skills/general-engineering-standard/references/27-acceptance-delivery.md#GEN-ACC-01) | `MUST` | `L` | `2.1` |
| `ACC-02` | [`GEN-ACC-02`](skills/general-engineering-standard/references/27-acceptance-delivery.md#GEN-ACC-02) | `MUST` | `L` | `2.1` |
| `ACC-03` | [`GEN-ACC-03`](skills/general-engineering-standard/references/27-acceptance-delivery.md#GEN-ACC-03) | `SHOULD` | `M` | `2.1` |
| `ACC-04` | [`GEN-ACC-04`](skills/general-engineering-standard/references/27-acceptance-delivery.md#GEN-ACC-04) | `SHOULD` | `M` | `2.1` |
| `ACC-05` | [`GEN-ACC-05`](skills/general-engineering-standard/references/27-acceptance-delivery.md#GEN-ACC-05) | `SHOULD` | `M` | `2.1` |
| `ACC-06` | [`GEN-ACC-06`](skills/general-engineering-standard/references/27-acceptance-delivery.md#GEN-ACC-06) | `MUST` | `M` | `2.1` |
| `ACC-07` | [`GEN-ACC-07`](skills/general-engineering-standard/references/27-acceptance-delivery.md#GEN-ACC-07) | `SHOULD` | `M` | `2.1` |
| `ACC-08` | [`GEN-ACC-08`](skills/general-engineering-standard/references/27-acceptance-delivery.md#GEN-ACC-08) | `MUST` | `L` | `2.1` |
| `ACC-09` | [`GEN-ACC-09`](skills/general-engineering-standard/references/27-acceptance-delivery.md#GEN-ACC-09) | `SHOULD` | `M` | `2.1` |
| `ACC-10` | [`GEN-ACC-10`](skills/general-engineering-standard/references/27-acceptance-delivery.md#GEN-ACC-10) | `SHOULD` | `M` | `2.1` |
| `ACC-11` | [`GEN-ACC-11`](skills/general-engineering-standard/references/27-acceptance-delivery.md#GEN-ACC-11) | `SHOULD` | `M` | `2.1` |
| `AI-01` | [`GEN-AI-01`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-01) | `SHOULD` | `M` | `1.1` |
| `AI-03` | [`GEN-AI-03`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-03) | `SHOULD` | `M` | `1.1` |
| `AI-10` | [`GEN-AI-10`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-10) | `MUST` | `S` | `1.1` |
| `AI-11` | [`GEN-AI-11`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-11) | `MUST` | `S` | `1.1` |
| `AI-12` | [`GEN-AI-12`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-12) | `MUST NOT` | `S` | `1.1` |
| `AI-13` | [`GEN-AI-13`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-13) | `MUST NOT` | `S` | `1.1` |
| `AI-15` | [`GEN-AI-15`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-15) | `MUST NOT` | `S` | `1.1` |
| `AI-17` | [`GEN-AI-17`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-17) | `MUST` | `S` | `1.1` |
| `AI-18` | [`GEN-AI-18`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-18) | `MUST` | `S` | `2.1` |
| `AI-19` | [`GEN-AI-19`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-19) | `SHOULD` | `M` | `2.1` |
| `AI-20` | [`GEN-AI-20`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-20) | `SHOULD` | `M` | `2.1` |
| `AI-21` | [`GEN-AI-21`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-21) | `MUST` | `M` | `2.1` |
| `AI-22` | [`GEN-AI-22`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-22) | `MUST` | `M` | `2.1` |
| `AI-23` | [`GEN-AI-23`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-23) | `MUST` | `M` | `2.1` |
| `AI-24` | [`GEN-AI-24`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-24) | `SHOULD` | `M` | `2.1` |
| `AI-25` | [`GEN-AI-25`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-25) | `SHOULD` | `M` | `2.1` |
| `AI-26` | [`GEN-AI-26`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-26) | `SHOULD` | `M` | `2.1` |
| `AI-27` | [`GEN-AI-27`](skills/general-engineering-standard/references/19-ai.md#GEN-AI-27) | `SHOULD` | `M` | `2.1` |
| `ARC-01` | [`GEN-ARC-01`](skills/general-engineering-standard/references/02-architecture.md#GEN-ARC-01) | `MUST` | `M` | `1.1` |
| `ARC-02` | [`GEN-ARC-02`](skills/general-engineering-standard/references/02-architecture.md#GEN-ARC-02) | `SHOULD` | `M` | `1.1` |
| `ARC-03` | [`GEN-ARC-03`](skills/general-engineering-standard/references/02-architecture.md#GEN-ARC-03) | `MUST` | `M` | `1.1` |
| `ARC-04` | [`GEN-ARC-04`](skills/general-engineering-standard/references/02-architecture.md#GEN-ARC-04) | `MUST` | `M` | `1.1` |
| `ARC-05` | [`GEN-ARC-05`](skills/general-engineering-standard/references/02-architecture.md#GEN-ARC-05) | `MUST` | `M` | `1.1` |
| `ARC-06` | [`GEN-ARC-06`](skills/general-engineering-standard/references/02-architecture.md#GEN-ARC-06) | `SHOULD` | `M` | `1.1` |
| `ARC-07` | [`GEN-ARC-07`](skills/general-engineering-standard/references/02-architecture.md#GEN-ARC-07) | `MUST` | `M` | `1.1` |
| `ARC-08` | [`GEN-ARC-08`](skills/general-engineering-standard/references/02-architecture.md#GEN-ARC-08) | `SHOULD` | `M` | `1.1` |
| `ARC-09` | [`GEN-ARC-09`](skills/general-engineering-standard/references/02-architecture.md#GEN-ARC-09) | `SHOULD` | `M` | `1.1` |
| `ARC-11` | [`GEN-ARC-11`](skills/general-engineering-standard/references/02-architecture.md#GEN-ARC-11) | `SHOULD` | `M` | `1.1` |
| `ARC-12` | [`GEN-ARC-12`](skills/general-engineering-standard/references/02-architecture.md#GEN-ARC-12) | `MUST` | `M` | `1.1` |
| `ARC-14` | [`GEN-ARC-14`](skills/general-engineering-standard/references/02-architecture.md#GEN-ARC-14) | `MUST` | `L` | `1.1` |
| `ARC-15` | [`GEN-ARC-15`](skills/general-engineering-standard/references/02-architecture.md#GEN-ARC-15) | `MUST` | `L` | `1.1` |
| `ARC-17` | [`GEN-ARC-17`](skills/general-engineering-standard/references/02-architecture.md#GEN-ARC-17) | `MUST` | `S` | `1.1` |
| `ARC-18` | [`GEN-ARC-18`](skills/general-engineering-standard/references/02-architecture.md#GEN-ARC-18) | `SHOULD` | `M` | `1.1` |
| `BLD-01` | [`GEN-BLD-01`](skills/general-engineering-standard/references/15-build-release.md#GEN-BLD-01) | `MUST` | `M` | `1.1` |
| `BLD-02` | [`GEN-BLD-02`](skills/general-engineering-standard/references/15-build-release.md#GEN-BLD-02) | `SHOULD` | `M` | `1.1` |
| `BLD-03` | [`GEN-BLD-03`](skills/general-engineering-standard/references/15-build-release.md#GEN-BLD-03) | `SHOULD` | `M` | `1.1` |
| `BLD-04` | [`GEN-BLD-04`](skills/general-engineering-standard/references/15-build-release.md#GEN-BLD-04) | `SHOULD` | `M` | `1.1` |
| `BLD-06` | [`GEN-BLD-06`](skills/general-engineering-standard/references/15-build-release.md#GEN-BLD-06) | `SHOULD` | `M` | `1.1` |
| `BLD-07` | [`GEN-BLD-07`](skills/general-engineering-standard/references/15-build-release.md#GEN-BLD-07) | `MUST` | `M` | `1.1` |
| `BLD-09` | [`GEN-BLD-09`](skills/general-engineering-standard/references/15-build-release.md#GEN-BLD-09) | `SHOULD` | `M` | `1.1` |
| `BLD-10` | [`GEN-BLD-10`](skills/general-engineering-standard/references/15-build-release.md#GEN-BLD-10) | `SHOULD` | `M` | `1.1` |
| `BLD-11` | [`GEN-BLD-11`](skills/general-engineering-standard/references/15-build-release.md#GEN-BLD-11) | `SHOULD` | `M` | `2.1` |
| `BLD-12` | [`GEN-BLD-12`](skills/general-engineering-standard/references/15-build-release.md#GEN-BLD-12) | `MUST` | `M` | `2.1` |
| `BLD-13` | [`GEN-BLD-13`](skills/general-engineering-standard/references/15-build-release.md#GEN-BLD-13) | `SHOULD` | `M` | `2.1` |
| `BUG-01` | [`GEN-BUG-01`](skills/general-engineering-standard/references/13-defects.md#GEN-BUG-01) | `SHOULD` | `M` | `1.1` |
| `BUG-02` | [`GEN-BUG-02`](skills/general-engineering-standard/references/13-defects.md#GEN-BUG-02) | `MUST` | `S` | `1.1` |
| `BUG-03` | [`GEN-BUG-03`](skills/general-engineering-standard/references/13-defects.md#GEN-BUG-03) | `SHOULD` | `M` | `1.1` |
| `BUG-04` | [`GEN-BUG-04`](skills/general-engineering-standard/references/13-defects.md#GEN-BUG-04) | `MUST` | `M` | `1.1` |
| `BUG-05` | [`GEN-BUG-05`](skills/general-engineering-standard/references/13-defects.md#GEN-BUG-05) | `MUST` | `M` | `1.1` |
| `BUG-06` | [`GEN-BUG-06`](skills/general-engineering-standard/references/13-defects.md#GEN-BUG-06) | `SHOULD` | `M` | `1.1` |
| `CFG-01` | [`GEN-CFG-01`](skills/general-engineering-standard/references/08-configuration.md#GEN-CFG-01) | `SHOULD` | `M` | `1.1` |
| `CFG-03` | [`GEN-CFG-03`](skills/general-engineering-standard/references/08-configuration.md#GEN-CFG-03) | `MUST` | `S` | `1.1` |
| `CFG-06` | [`GEN-CFG-06`](skills/general-engineering-standard/references/08-configuration.md#GEN-CFG-06) | `MUST NOT` | `S` | `1.1` |
| `CMT-01` | [`GEN-CMT-01`](skills/general-engineering-standard/references/04-quality.md#GEN-CMT-01) | `SHOULD` | `M` | `1.1` |
| `CMT-02` | [`GEN-CMT-02`](skills/general-engineering-standard/references/04-quality.md#GEN-CMT-02) | `SHOULD` | `M` | `1.1` |
| `CMT-03` | [`GEN-CMT-03`](skills/general-engineering-standard/references/04-quality.md#GEN-CMT-03) | `SHOULD NOT` | `M` | `1.1` |
| `CMT-04` | [`GEN-CMT-04`](skills/general-engineering-standard/references/04-quality.md#GEN-CMT-04) | `SHOULD` | `M` | `1.1` |
| `CMT-05` | [`GEN-CMT-05`](skills/general-engineering-standard/references/04-quality.md#GEN-CMT-05) | `SHOULD` | `M` | `1.1` |
| `CMT-06` | [`GEN-CMT-06`](skills/general-engineering-standard/references/04-quality.md#GEN-CMT-06) | `SHOULD` | `M` | `1.1` |
| `CMT-07` | [`GEN-CMT-07`](skills/general-engineering-standard/references/04-quality.md#GEN-CMT-07) | `SHOULD` | `M` | `1.1` |
| `CODE-01` | [`GEN-CODE-01`](skills/general-engineering-standard/references/03-code.md#GEN-CODE-01) | `SHOULD` | `M` | `1.1` |
| `CODE-02` | [`GEN-CODE-02`](skills/general-engineering-standard/references/03-code.md#GEN-CODE-02) | `SHOULD` | `M` | `1.1` |
| `CODE-04` | [`GEN-CODE-04`](skills/general-engineering-standard/references/03-code.md#GEN-CODE-04) | `MUST` | `M` | `1.1` |
| `CODE-05` | [`GEN-CODE-05`](skills/general-engineering-standard/references/03-code.md#GEN-CODE-05) | `MUST` | `M` | `1.1` |
| `CODE-06` | [`GEN-CODE-06`](skills/general-engineering-standard/references/03-code.md#GEN-CODE-06) | `MUST` | `M` | `1.1` |
| `CODE-07` | [`GEN-CODE-07`](skills/general-engineering-standard/references/03-code.md#GEN-CODE-07) | `MUST` | `S` | `1.1` |
| `CODE-08` | [`GEN-CODE-08`](skills/general-engineering-standard/references/03-code.md#GEN-CODE-08) | `SHOULD` | `M` | `1.1` |
| `CODE-10` | [`GEN-CODE-10`](skills/general-engineering-standard/references/03-code.md#GEN-CODE-10) | `MUST NOT` | `M` | `1.1` |
| `CODE-14` | [`GEN-CODE-14`](skills/general-engineering-standard/references/03-code.md#GEN-CODE-14) | `SHOULD` | `M` | `1.1` |
| `CODE-15` | [`GEN-CODE-15`](skills/general-engineering-standard/references/03-code.md#GEN-CODE-15) | `MUST` | `M` | `2.1` |
| `CODE-16` | [`GEN-CODE-16`](skills/general-engineering-standard/references/03-code.md#GEN-CODE-16) | `MUST` | `M` | `2.1` |
| `CODE-17` | [`GEN-CODE-17`](skills/general-engineering-standard/references/03-code.md#GEN-CODE-17) | `MUST` | `M` | `2.1` |
| `CODE-18` | [`GEN-CODE-18`](skills/general-engineering-standard/references/03-code.md#GEN-CODE-18) | `SHOULD` | `M` | `2.1` |
| `CODE-19` | [`GEN-CODE-19`](skills/general-engineering-standard/references/03-code.md#GEN-CODE-19) | `SHOULD` | `M` | `2.1` |
| `CODE-20` | [`GEN-CODE-20`](skills/general-engineering-standard/references/03-code.md#GEN-CODE-20) | `SHOULD` | `M` | `2.1` |
| `DAT-07` | [`GEN-DAT-07`](skills/general-engineering-standard/references/07-privacy.md#GEN-DAT-07) | `MUST NOT` | `S` | `1.1` |
| `DAT-08` | [`GEN-DAT-08`](skills/general-engineering-standard/references/07-privacy.md#GEN-DAT-08) | `MUST` | `M` | `2.1` |
| `DAT-09` | [`GEN-DAT-09`](skills/general-engineering-standard/references/07-privacy.md#GEN-DAT-09) | `SHOULD` | `M` | `2.1` |
| `DAT-10` | [`GEN-DAT-10`](skills/general-engineering-standard/references/07-privacy.md#GEN-DAT-10) | `MUST` | `M` | `2.1` |
| `DAT-11` | [`GEN-DAT-11`](skills/general-engineering-standard/references/07-privacy.md#GEN-DAT-11) | `SHOULD` | `M` | `2.1` |
| `DEP-01` | [`GEN-DEP-01`](skills/general-engineering-standard/references/14-dependencies.md#GEN-DEP-01) | `SHOULD` | `M` | `1.1` |
| `DEP-02` | [`GEN-DEP-02`](skills/general-engineering-standard/references/14-dependencies.md#GEN-DEP-02) | `MUST` | `M` | `1.1` |
| `DEP-03` | [`GEN-DEP-03`](skills/general-engineering-standard/references/14-dependencies.md#GEN-DEP-03) | `MUST` | `M` | `1.1` |
| `DEP-04` | [`GEN-DEP-04`](skills/general-engineering-standard/references/14-dependencies.md#GEN-DEP-04) | `SHOULD` | `M` | `1.1` |
| `DEP-05` | [`GEN-DEP-05`](skills/general-engineering-standard/references/14-dependencies.md#GEN-DEP-05) | `SHOULD` | `M` | `1.1` |
| `DEP-06` | [`GEN-DEP-06`](skills/general-engineering-standard/references/14-dependencies.md#GEN-DEP-06) | `MUST` | `M` | `1.1` |
| `DEP-07` | [`GEN-DEP-07`](skills/general-engineering-standard/references/14-dependencies.md#GEN-DEP-07) | `MUST` | `M` | `1.1` |
| `DEP-08` | [`GEN-DEP-08`](skills/general-engineering-standard/references/14-dependencies.md#GEN-DEP-08) | `SHOULD` | `M` | `1.1` |
| `DEP-10` | [`GEN-DEP-10`](skills/general-engineering-standard/references/14-dependencies.md#GEN-DEP-10) | `MUST` | `M` | `1.1` |
| `DEP-11` | [`GEN-DEP-11`](skills/general-engineering-standard/references/14-dependencies.md#GEN-DEP-11) | `SHOULD` | `M` | `1.1` |
| `DEP-12` | [`GEN-DEP-12`](skills/general-engineering-standard/references/14-dependencies.md#GEN-DEP-12) | `SHOULD` | `M` | `2.1` |
| `DEP-13` | [`GEN-DEP-13`](skills/general-engineering-standard/references/14-dependencies.md#GEN-DEP-13) | `SHOULD` | `M` | `2.1` |
| `DEP-14` | [`GEN-DEP-14`](skills/general-engineering-standard/references/14-dependencies.md#GEN-DEP-14) | `MUST` | `M` | `2.1` |
| `DOC-01` | [`GEN-DOC-01`](skills/general-engineering-standard/references/20-documentation.md#GEN-DOC-01) | `SHOULD` | `M` | `1.1` |
| `DOC-03` | [`GEN-DOC-03`](skills/general-engineering-standard/references/20-documentation.md#GEN-DOC-03) | `SHOULD` | `M` | `1.1` |
| `DOC-04` | [`GEN-DOC-04`](skills/general-engineering-standard/references/20-documentation.md#GEN-DOC-04) | `SHOULD` | `M` | `1.1` |
| `DOC-05` | [`GEN-DOC-05`](skills/general-engineering-standard/references/20-documentation.md#GEN-DOC-05) | `SHOULD` | `M` | `1.1` |
| `DOC-06` | [`GEN-DOC-06`](skills/general-engineering-standard/references/20-documentation.md#GEN-DOC-06) | `SHOULD` | `M` | `1.1` |
| `DOC-08` | [`GEN-DOC-08`](skills/general-engineering-standard/references/20-documentation.md#GEN-DOC-08) | `SHOULD` | `M` | `1.1` |
| `DOC-09` | [`GEN-DOC-09`](skills/general-engineering-standard/references/20-documentation.md#GEN-DOC-09) | `SHOULD` | `M` | `1.1` |
| `DOC-11` | [`GEN-DOC-11`](skills/general-engineering-standard/references/20-documentation.md#GEN-DOC-11) | `SHOULD` | `M` | `1.1` |
| `ENF-01` | [`GEN-ENF-01`](skills/general-engineering-standard/references/24-enforcement.md#GEN-ENF-01) | `SHOULD` | `M` | `1.1` |
| `ENF-02` | [`GEN-ENF-02`](skills/general-engineering-standard/references/24-enforcement.md#GEN-ENF-02) | `MUST` | `M` | `1.1` |
| `ENF-03` | [`GEN-ENF-03`](skills/general-engineering-standard/references/24-enforcement.md#GEN-ENF-03) | `SHOULD` | `M` | `1.1` |
| `EOL-01` | [`GEN-EOL-01`](skills/general-engineering-standard/references/29-support-retirement.md#GEN-EOL-01) | `SHOULD` | `M` | `2.1` |
| `EOL-02` | [`GEN-EOL-02`](skills/general-engineering-standard/references/29-support-retirement.md#GEN-EOL-02) | `SHOULD` | `M` | `2.1` |
| `EOL-03` | [`GEN-EOL-03`](skills/general-engineering-standard/references/29-support-retirement.md#GEN-EOL-03) | `SHOULD` | `M` | `2.1` |
| `EOL-04` | [`GEN-EOL-04`](skills/general-engineering-standard/references/29-support-retirement.md#GEN-EOL-04) | `SHOULD` | `M` | `2.1` |
| `EOL-05` | [`GEN-EOL-05`](skills/general-engineering-standard/references/29-support-retirement.md#GEN-EOL-05) | `SHOULD` | `M` | `2.1` |
| `EOL-06` | [`GEN-EOL-06`](skills/general-engineering-standard/references/29-support-retirement.md#GEN-EOL-06) | `SHOULD` | `M` | `2.1` |
| `EOL-07` | [`GEN-EOL-07`](skills/general-engineering-standard/references/29-support-retirement.md#GEN-EOL-07) | `SHOULD` | `M` | `2.1` |
| `EOL-08` | [`GEN-EOL-08`](skills/general-engineering-standard/references/29-support-retirement.md#GEN-EOL-08) | `MUST` | `M` | `2.1` |
| `EOL-09` | [`GEN-EOL-09`](skills/general-engineering-standard/references/29-support-retirement.md#GEN-EOL-09) | `MUST` | `M` | `2.1` |
| `EOL-10` | [`GEN-EOL-10`](skills/general-engineering-standard/references/29-support-retirement.md#GEN-EOL-10) | `SHOULD` | `M` | `2.1` |
| `ERR-01` | [`GEN-ERR-01`](skills/general-engineering-standard/references/05-errors.md#GEN-ERR-01) | `MUST` | `M` | `1.1` |
| `ERR-02` | [`GEN-ERR-02`](skills/general-engineering-standard/references/05-errors.md#GEN-ERR-02) | `SHOULD` | `M` | `1.1` |
| `ERR-03` | [`GEN-ERR-03`](skills/general-engineering-standard/references/05-errors.md#GEN-ERR-03) | `SHOULD` | `M` | `1.1` |
| `ERR-04` | [`GEN-ERR-04`](skills/general-engineering-standard/references/05-errors.md#GEN-ERR-04) | `MUST` | `S` | `1.1` |
| `ERR-05` | [`GEN-ERR-05`](skills/general-engineering-standard/references/05-errors.md#GEN-ERR-05) | `SHOULD` | `M` | `1.1` |
| `ERR-06` | [`GEN-ERR-06`](skills/general-engineering-standard/references/05-errors.md#GEN-ERR-06) | `MUST` | `M` | `1.1` |
| `ERR-07` | [`GEN-ERR-07`](skills/general-engineering-standard/references/05-errors.md#GEN-ERR-07) | `MUST` | `M` | `1.1` |
| `ERR-08` | [`GEN-ERR-08`](skills/general-engineering-standard/references/05-errors.md#GEN-ERR-08) | `MUST` | `L` | `1.1` |
| `ERR-10` | [`GEN-ERR-10`](skills/general-engineering-standard/references/05-errors.md#GEN-ERR-10) | `MUST NOT` | `S` | `1.1` |
| `ERR-12` | [`GEN-ERR-12`](skills/general-engineering-standard/references/05-errors.md#GEN-ERR-12) | `SHOULD` | `M` | `1.1` |
| `ERR-13` | [`GEN-ERR-13`](skills/general-engineering-standard/references/05-errors.md#GEN-ERR-13) | `MUST` | `S` | `1.1` |
| `ERR-14` | [`GEN-ERR-14`](skills/general-engineering-standard/references/05-errors.md#GEN-ERR-14) | `MUST` | `M` | `1.1` |
| `ERR-16` | [`GEN-ERR-16`](skills/general-engineering-standard/references/05-errors.md#GEN-ERR-16) | `MUST` | `M` | `1.1` |
| `ERR-18` | [`GEN-ERR-18`](skills/general-engineering-standard/references/05-errors.md#GEN-ERR-18) | `MUST` | `M` | `1.1` |
| `ERR-20` | [`GEN-ERR-20`](skills/general-engineering-standard/references/05-errors.md#GEN-ERR-20) | `SHOULD` | `M` | `1.1` |
| `ERR-21` | [`GEN-ERR-21`](skills/general-engineering-standard/references/05-errors.md#GEN-ERR-21) | `MUST` | `M` | `1.1` |
| `ERR-22` | [`GEN-ERR-22`](skills/general-engineering-standard/references/05-errors.md#GEN-ERR-22) | `MUST` | `S` | `2.1` |
| `FAST-01` | [`GEN-FAST-01`](skills/general-engineering-standard/references/00d-fast-delivery.md#GEN-FAST-01) | `SHOULD` | `M` | `1.1` |
| `FAST-02` | [`GEN-FAST-02`](skills/general-engineering-standard/references/00d-fast-delivery.md#GEN-FAST-02) | `SHOULD` | `M` | `1.1` |
| `FAST-03` | [`GEN-FAST-03`](skills/general-engineering-standard/references/00d-fast-delivery.md#GEN-FAST-03) | `SHOULD` | `M` | `1.1` |
| `FAST-04` | [`GEN-FAST-04`](skills/general-engineering-standard/references/00d-fast-delivery.md#GEN-FAST-04) | `SHOULD` | `M` | `1.1` |
| `FAST-06` | [`GEN-FAST-06`](skills/general-engineering-standard/references/00d-fast-delivery.md#GEN-FAST-06) | `SHOULD` | `M` | `1.1` |
| `FAST-07` | [`GEN-FAST-07`](skills/general-engineering-standard/references/00d-fast-delivery.md#GEN-FAST-07) | `SHOULD` | `M` | `1.1` |
| `G-01` | [`GEN-GOV-01`](skills/general-engineering-standard/references/00-purpose.md#GEN-GOV-01) | `SHOULD` | `M` | `1.1` |
| `G-02` | [`GEN-GOV-02`](skills/general-engineering-standard/references/00-purpose.md#GEN-GOV-02) | `SHOULD` | `M` | `1.1` |
| `G-03` | [`GEN-GOV-03`](skills/general-engineering-standard/references/00-purpose.md#GEN-GOV-03) | `SHOULD NOT` | `M` | `1.1` |
| `G-04` | [`GEN-GOV-04`](skills/general-engineering-standard/references/00-purpose.md#GEN-GOV-04) | `MUST` | `M` | `1.1` |
| `G-05` | [`GEN-GOV-05`](skills/general-engineering-standard/references/00-purpose.md#GEN-GOV-05) | `MUST` | `M` | `1.1` |
| `G-06` | [`GEN-GOV-06`](skills/general-engineering-standard/references/00-purpose.md#GEN-GOV-06) | `MUST NOT` | `S` | `1.1` |
| `G-07` | [`GEN-GOV-07`](skills/general-engineering-standard/references/00-purpose.md#GEN-GOV-07) | `SHOULD` | `M` | `1.1` |
| `G-09` | [`GEN-GOV-09`](skills/general-engineering-standard/references/00-purpose.md#GEN-GOV-09) | `SHOULD` | `M` | `1.1` |
| `G-11` | [`GEN-GOV-11`](skills/general-engineering-standard/references/appendix/glossary.md#GEN-GOV-11) | `SHOULD` | `M` | `1.1` |
| `G-12` | [`GEN-GOV-12`](skills/general-engineering-standard/references/00-purpose.md#GEN-GOV-12) | `SHOULD` | `M` | `2.1` |
| `GIT-01` | [`GEN-GIT-01`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-GIT-01) | `SHOULD` | `M` | `1.1` |
| `GIT-02` | [`GEN-GIT-02`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-GIT-02) | `SHOULD` | `M` | `1.1` |
| `GIT-03` | [`GEN-GIT-03`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-GIT-03) | `MUST` | `S` | `1.1` |
| `GIT-04` | [`GEN-GIT-04`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-GIT-04) | `SHOULD` | `M` | `1.1` |
| `GIT-05` | [`GEN-GIT-05`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-GIT-05) | `SHOULD` | `M` | `1.1` |
| `GIT-06` | [`GEN-GIT-06`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-GIT-06) | `SHOULD` | `M` | `1.1` |
| `GIT-07` | [`GEN-GIT-07`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-GIT-07) | `MUST NOT` | `S` | `1.1` |
| `GIT-08` | [`GEN-GIT-08`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-GIT-08) | `SHOULD` | `M` | `2.1` |
| `I18N-01` | [`GEN-I18N-01`](skills/general-engineering-standard/references/10-i18n.md#GEN-I18N-01) | `SHOULD` | `M` | `1.1` |
| `I18N-02` | [`GEN-I18N-02`](skills/general-engineering-standard/references/10-i18n.md#GEN-I18N-02) | `SHOULD` | `M` | `1.1` |
| `I18N-03` | [`GEN-I18N-03`](skills/general-engineering-standard/references/10-i18n.md#GEN-I18N-03) | `MUST` | `M` | `1.1` |
| `I18N-05` | [`GEN-I18N-05`](skills/general-engineering-standard/references/10-i18n.md#GEN-I18N-05) | `SHOULD` | `M` | `1.1` |
| `I18N-06` | [`GEN-I18N-06`](skills/general-engineering-standard/references/10-i18n.md#GEN-I18N-06) | `SHOULD` | `M` | `1.1` |
| `I18N-07` | [`GEN-I18N-07`](skills/general-engineering-standard/references/10-i18n.md#GEN-I18N-07) | `SHOULD` | `M` | `1.1` |
| `MIG-01` | [`GEN-MIG-01`](skills/general-engineering-standard/references/17-compatibility.md#GEN-MIG-01) | `MUST` | `M` | `1.1` |
| `MIG-02` | [`GEN-MIG-02`](skills/general-engineering-standard/references/17-compatibility.md#GEN-MIG-02) | `MUST` | `M` | `1.1` |
| `MIG-03` | [`GEN-MIG-03`](skills/general-engineering-standard/references/17-compatibility.md#GEN-MIG-03) | `SHOULD` | `M` | `1.1` |
| `MIG-04` | [`GEN-MIG-04`](skills/general-engineering-standard/references/17-compatibility.md#GEN-MIG-04) | `MUST` | `M` | `1.1` |
| `MIG-06` | [`GEN-MIG-06`](skills/general-engineering-standard/references/17-compatibility.md#GEN-MIG-06) | `SHOULD` | `M` | `1.1` |
| `MIG-07` | [`GEN-MIG-07`](skills/general-engineering-standard/references/17-compatibility.md#GEN-MIG-07) | `SHOULD` | `M` | `1.1` |
| `OPS-01` | [`GEN-OPS-01`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-01) | `SHOULD` | `M` | `2.1` |
| `OPS-02` | [`GEN-OPS-02`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-02) | `SHOULD` | `M` | `2.1` |
| `OPS-03` | [`GEN-OPS-03`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-03) | `MUST` | `M` | `2.1` |
| `OPS-04` | [`GEN-OPS-04`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-04) | `SHOULD` | `M` | `2.1` |
| `OPS-05` | [`GEN-OPS-05`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-05) | `MUST` | `M` | `2.1` |
| `OPS-06` | [`GEN-OPS-06`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-06) | `SHOULD` | `L` | `2.1` |
| `OPS-07` | [`GEN-OPS-07`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-07) | `MUST` | `M` | `2.1` |
| `OPS-08` | [`GEN-OPS-08`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-08) | `SHOULD` | `M` | `2.1` |
| `OPS-09` | [`GEN-OPS-09`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-09) | `SHOULD` | `M` | `2.1` |
| `OPS-10` | [`GEN-OPS-10`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-10) | `SHOULD` | `M` | `2.1` |
| `OPS-11` | [`GEN-OPS-11`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-11) | `SHOULD` | `L` | `2.1` |
| `OPS-12` | [`GEN-OPS-12`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-12) | `MUST` | `L` | `2.1` |
| `OPS-13` | [`GEN-OPS-13`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-13) | `MUST` | `L` | `2.1` |
| `OPS-14` | [`GEN-OPS-14`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-14) | `MUST` | `L` | `2.1` |
| `OPS-15` | [`GEN-OPS-15`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-15) | `SHOULD` | `M` | `2.1` |
| `OPS-16` | [`GEN-OPS-16`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-16) | `MUST` | `L` | `2.1` |
| `OPS-17` | [`GEN-OPS-17`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-17) | `SHOULD` | `M` | `2.1` |
| `OPS-18` | [`GEN-OPS-18`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-18) | `MUST` | `M` | `2.1` |
| `OPS-19` | [`GEN-OPS-19`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-19) | `SHOULD` | `M` | `2.1` |
| `OPS-20` | [`GEN-OPS-20`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-20) | `SHOULD` | `M` | `2.1` |
| `OPS-21` | [`GEN-OPS-21`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-21) | `SHOULD` | `M` | `2.1` |
| `OPS-22` | [`GEN-OPS-22`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-22) | `SHOULD` | `M` | `2.1` |
| `OPS-23` | [`GEN-OPS-23`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-23) | `SHOULD` | `M` | `2.1` |
| `OPS-24` | [`GEN-OPS-24`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-24) | `MUST` | `M` | `2.1` |
| `OPS-25` | [`GEN-OPS-25`](skills/general-engineering-standard/references/28-operations.md#GEN-OPS-25) | `MUST` | `L` | `2.1` |
| `P-01` | [`GEN-PRIN-01`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-01) | `MUST` | `L` | `1.1` |
| `P-03` | [`GEN-PRIN-03`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-03) | `MUST` | `M` | `1.1` |
| `P-04` | [`GEN-PRIN-04`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-04) | `MUST` | `L` | `1.1` |
| `P-05` | [`GEN-PRIN-05`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-05) | `MUST` | `M` | `1.1` |
| `P-06` | [`GEN-PRIN-06`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-06) | `MUST NOT` | `M` | `1.1` |
| `P-08` | [`GEN-PRIN-08`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-08) | `SHOULD` | `M` | `1.1` |
| `P-09` | [`GEN-PRIN-09`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-09) | `MUST` | `M` | `1.1` |
| `P-10` | [`GEN-PRIN-10`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-10) | `SHOULD` | `M` | `1.1` |
| `P-11` | [`GEN-PRIN-11`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-11) | `SHOULD NOT` | `M` | `1.1` |
| `P-12` | [`GEN-PRIN-12`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-12) | `SHOULD NOT` | `M` | `1.1` |
| `P-13` | [`GEN-PRIN-13`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-13) | `SHOULD NOT` | `M` | `1.1` |
| `P-14` | [`GEN-PRIN-14`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-14) | `MUST` | `M` | `1.1` |
| `P-15` | [`GEN-PRIN-15`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-15) | `SHOULD NOT` | `M` | `1.1` |
| `P-16` | [`GEN-PRIN-16`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-16) | `SHOULD NOT` | `M` | `1.1` |
| `P-18` | [`GEN-PRIN-18`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-18) | `SHOULD NOT` | `M` | `1.1` |
| `P-21` | [`GEN-PRIN-21`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-21) | `MUST` | `M` | `1.1` |
| `P-22` | [`GEN-PRIN-22`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-22) | `MUST NOT` | `M` | `1.1` |
| `P-23` | [`GEN-PRIN-23`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-23) | `SHOULD` | `M` | `1.1` |
| `P-25` | [`GEN-PRIN-25`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-25) | `MUST` | `M` | `1.1` |
| `P-26` | [`GEN-PRIN-26`](skills/general-engineering-standard/references/01-principles.md#GEN-PRIN-26) | `SHOULD` | `M` | `1.1` |
| `PERF-01` | [`GEN-PERF-01`](skills/general-engineering-standard/references/11-performance.md#GEN-PERF-01) | `SHOULD` | `M` | `1.1` |
| `PERF-02` | [`GEN-PERF-02`](skills/general-engineering-standard/references/11-performance.md#GEN-PERF-02) | `SHOULD` | `M` | `1.1` |
| `PERF-03` | [`GEN-PERF-03`](skills/general-engineering-standard/references/11-performance.md#GEN-PERF-03) | `SHOULD` | `M` | `1.1` |
| `PERF-04` | [`GEN-PERF-04`](skills/general-engineering-standard/references/11-performance.md#GEN-PERF-04) | `SHOULD` | `M` | `1.1` |
| `PKG-07` | [`GEN-BLD-14`](skills/general-engineering-standard/references/15-build-release.md#GEN-BLD-14) | `MUST` | `M` | `1.1` |
| `PKG-08` | [`GEN-BLD-15`](skills/general-engineering-standard/references/15-build-release.md#GEN-BLD-15) | `SHOULD` | `M` | `1.1` |
| `PLN-01` | [`GEN-PLN-01`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-PLN-01) | `SHOULD` | `M` | `2.1` |
| `Q-01` | [`GEN-QUAL-01`](skills/general-engineering-standard/references/04-quality.md#GEN-QUAL-01) | `SHOULD` | `M` | `1.1` |
| `Q-03` | [`GEN-QUAL-03`](skills/general-engineering-standard/references/04-quality.md#GEN-QUAL-03) | `SHOULD` | `M` | `1.1` |
| `Q-04` | [`GEN-QUAL-04`](skills/general-engineering-standard/references/04-quality.md#GEN-QUAL-04) | `SHOULD NOT` | `M` | `1.1` |
| `Q-05` | [`GEN-QUAL-05`](skills/general-engineering-standard/references/04-quality.md#GEN-QUAL-05) | `SHOULD NOT` | `M` | `1.1` |
| `Q-08` | [`GEN-QUAL-08`](skills/general-engineering-standard/references/04-quality.md#GEN-QUAL-08) | `SHOULD` | `M` | `1.1` |
| `Q-09` | [`GEN-QUAL-09`](skills/general-engineering-standard/references/04-quality.md#GEN-QUAL-09) | `SHOULD` | `M` | `1.1` |
| `Q-10` | [`GEN-QUAL-10`](skills/general-engineering-standard/references/04-quality.md#GEN-QUAL-10) | `SHOULD` | `M` | `1.1` |
| `Q-13` | [`GEN-QUAL-13`](skills/general-engineering-standard/references/04-quality.md#GEN-QUAL-13) | `SHOULD` | `M` | `1.1` |
| `Q-15` | [`GEN-QUAL-15`](skills/general-engineering-standard/references/04-quality.md#GEN-QUAL-15) | `MUST` | `M` | `1.1` |
| `Q-16` | [`GEN-QUAL-16`](skills/general-engineering-standard/references/04-quality.md#GEN-QUAL-16) | `SHOULD` | `M` | `1.1` |
| `Q-17` | [`GEN-QUAL-17`](skills/general-engineering-standard/references/04-quality.md#GEN-QUAL-17) | `MUST` | `M` | `1.1` |
| `Q-18` | [`GEN-QUAL-18`](skills/general-engineering-standard/references/04-quality.md#GEN-QUAL-18) | `SHOULD NOT` | `M` | `1.1` |
| `REQ-01` | [`GEN-REQ-01`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-REQ-01) | `SHOULD` | `M` | `1.1` |
| `REQ-02` | [`GEN-REQ-02`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-REQ-02) | `SHOULD` | `M` | `1.1` |
| `REQ-03` | [`GEN-REQ-03`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-REQ-03) | `SHOULD` | `M` | `2.1` |
| `REV-01` | [`GEN-REV-01`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-REV-01) | `MUST` | `M` | `1.1` |
| `REV-02` | [`GEN-REV-02`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-REV-02) | `SHOULD` | `M` | `1.1` |
| `REV-03` | [`GEN-REV-03`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-REV-03) | `SHOULD` | `M` | `1.1` |
| `REV-04` | [`GEN-REV-04`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-REV-04) | `SHOULD` | `M` | `1.1` |
| `REV-05` | [`GEN-REV-05`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-REV-05) | `MUST` | `M` | `1.1` |
| `REV-06` | [`GEN-REV-06`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-REV-06) | `SHOULD` | `M` | `1.1` |
| `REV-07` | [`GEN-REV-07`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-REV-07) | `MUST` | `M` | `1.1` |
| `SEC-01` | [`GEN-SEC-01`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-01) | `SHOULD` | `M` | `1.1` |
| `SEC-03` | [`GEN-SEC-03`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-03) | `MUST` | `L` | `1.1` |
| `SEC-04` | [`GEN-SEC-04`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-04) | `MUST` | `L` | `1.1` |
| `SEC-05` | [`GEN-SEC-05`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-05) | `MUST` | `L` | `1.1` |
| `SEC-06` | [`GEN-SEC-06`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-06) | `MUST` | `L` | `1.1` |
| `SEC-07` | [`GEN-SEC-07`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-07) | `MUST` | `S` | `1.1` |
| `SEC-08` | [`GEN-SEC-08`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-08) | `MUST` | `S` | `1.1` |
| `SEC-09` | [`GEN-SEC-09`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-09) | `MUST` | `S` | `1.1` |
| `SEC-10` | [`GEN-SEC-10`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-10) | `MUST` | `M` | `1.1` |
| `SEC-12` | [`GEN-SEC-12`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-12) | `MUST` | `S` | `1.1` |
| `SEC-13` | [`GEN-SEC-13`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-13) | `MUST` | `M` | `1.1` |
| `SEC-19` | [`GEN-SEC-19`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-19) | `MUST` | `S` | `1.1` |
| `SEC-20` | [`GEN-SEC-20`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-20) | `MUST` | `S` | `1.1` |
| `SEC-21` | [`GEN-SEC-21`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-21) | `SHOULD` | `M` | `1.1` |
| `SEC-22` | [`GEN-SEC-22`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-22) | `MUST NOT` | `S` | `1.1` |
| `SEC-23` | [`GEN-SEC-23`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-23) | `MUST` | `M` | `1.1` |
| `SEC-24` | [`GEN-SEC-24`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-24) | `MUST` | `M` | `1.1` |
| `SEC-27` | [`GEN-SEC-27`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-27) | `SHOULD` | `M` | `1.1` |
| `SEC-28` | [`GEN-SEC-28`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-28) | `SHOULD` | `M` | `1.1` |
| `SEC-29` | [`GEN-SEC-29`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-29) | `SHOULD` | `M` | `1.1` |
| `SEC-30` | [`GEN-SEC-30`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-30) | `SHOULD` | `M` | `1.1` |
| `SEC-31` | [`GEN-SEC-31`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-31) | `SHOULD` | `M` | `1.1` |
| `SEC-32` | [`GEN-SEC-32`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-32) | `SHOULD` | `M` | `1.1` |
| `SEC-33` | [`GEN-SEC-33`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-33) | `SHOULD` | `L` | `1.1` |
| `SEC-34` | [`GEN-SEC-34`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-34) | `SHOULD` | `M` | `1.1` |
| `SEC-35` | [`GEN-SEC-35`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-35) | `MUST` | `M` | `2.1` |
| `SEC-36` | [`GEN-SEC-36`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-36) | `MUST` | `M` | `2.1` |
| `SEC-37` | [`GEN-SEC-37`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-37) | `MUST` | `M` | `2.1` |
| `SEC-38` | [`GEN-SEC-38`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-38) | `MUST` | `M` | `2.1` |
| `SEC-39` | [`GEN-SEC-39`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-39) | `MUST` | `M` | `2.1` |
| `SEC-40` | [`GEN-SEC-40`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-40) | `SHOULD` | `M` | `2.1` |
| `SEC-41` | [`GEN-SEC-41`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-41) | `MUST` | `L` | `2.1` |
| `SEC-42` | [`GEN-SEC-42`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-42) | `SHOULD` | `M` | `2.1` |
| `SEC-43` | [`GEN-SEC-43`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-43) | `SHOULD` | `M` | `2.1` |
| `SEC-44` | [`GEN-SEC-44`](skills/general-engineering-standard/references/06-security.md#GEN-SEC-44) | `SHOULD` | `M` | `2.1` |
| `SUP-01` | [`GEN-SUP-01`](skills/general-engineering-standard/references/29-support-retirement.md#GEN-SUP-01) | `SHOULD` | `M` | `2.1` |
| `TST-01` | [`GEN-TST-01`](skills/general-engineering-standard/references/12-testing.md#GEN-TST-01) | `MUST` | `S` | `1.1` |
| `TST-05` | [`GEN-TST-05`](skills/general-engineering-standard/references/12-testing.md#GEN-TST-05) | `MUST` | `S` | `1.1` |
| `TST-06` | [`GEN-TST-06`](skills/general-engineering-standard/references/12-testing.md#GEN-TST-06) | `MUST` | `S` | `1.1` |
| `TST-07` | [`GEN-TST-07`](skills/general-engineering-standard/references/12-testing.md#GEN-TST-07) | `SHOULD` | `M` | `1.1` |
| `TST-08` | [`GEN-TST-08`](skills/general-engineering-standard/references/12-testing.md#GEN-TST-08) | `MUST` | `M` | `1.1` |
| `TST-09` | [`GEN-TST-09`](skills/general-engineering-standard/references/12-testing.md#GEN-TST-09) | `MUST` | `M` | `1.1` |
| `TST-10` | [`GEN-TST-10`](skills/general-engineering-standard/references/12-testing.md#GEN-TST-10) | `SHOULD` | `M` | `1.1` |
| `TST-11` | [`GEN-TST-11`](skills/general-engineering-standard/references/12-testing.md#GEN-TST-11) | `SHOULD` | `M` | `1.1` |
| `TST-12` | [`GEN-TST-12`](skills/general-engineering-standard/references/12-testing.md#GEN-TST-12) | `SHOULD` | `M` | `2.1` |
| `TST-13` | [`GEN-TST-13`](skills/general-engineering-standard/references/12-testing.md#GEN-TST-13) | `MUST` | `M` | `2.1` |
| `TST-14` | [`GEN-TST-14`](skills/general-engineering-standard/references/12-testing.md#GEN-TST-14) | `SHOULD` | `M` | `2.1` |
| `TST-15` | [`GEN-TST-15`](skills/general-engineering-standard/references/12-testing.md#GEN-TST-15) | `SHOULD` | `M` | `2.1` |
| `TST-16` | [`GEN-TST-16`](skills/general-engineering-standard/references/12-testing.md#GEN-TST-16) | `SHOULD` | `M` | `2.1` |
| `UI-01` | [`GEN-UI-01`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-01) | `SHOULD` | `M` | `1.1` |
| `UI-10` | [`GEN-UI-10`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-10) | `MUST` | `M` | `1.1` |
| `UI-11` | [`GEN-UI-11`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-11) | `SHOULD` | `M` | `1.1` |
| `UI-13` | [`GEN-UI-13`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-13) | `MUST` | `M` | `1.1` |
| `UI-15` | [`GEN-UI-15`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-15) | `SHOULD` | `M` | `1.1` |
| `UI-16` | [`GEN-UI-16`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-16) | `MUST` | `M` | `1.1` |
| `UI-17` | [`GEN-UI-17`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-17) | `MUST` | `M` | `1.1` |
| `UI-18` | [`GEN-UI-18`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-18) | `SHOULD` | `M` | `1.1` |
| `UI-19` | [`GEN-UI-19`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-19) | `MUST` | `M` | `1.1` |
| `UI-20` | [`GEN-UI-20`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-20) | `SHOULD` | `M` | `1.1` |
| `UI-21` | [`GEN-UI-21`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-21) | `SHOULD` | `M` | `1.1` |
| `UI-24` | [`GEN-UI-24`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-24) | `MUST` | `M` | `1.1` |
| `UI-26` | [`GEN-UI-26`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-26) | `SHOULD` | `M` | `1.1` |
| `UI-27` | [`GEN-UI-27`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-27) | `SHOULD` | `M` | `1.1` |
| `UI-29` | [`GEN-UI-29`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-29) | `SHOULD` | `M` | `1.1` |
| `UI-31` | [`GEN-UI-31`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-31) | `SHOULD` | `M` | `1.1` |
| `UI-32` | [`GEN-UI-32`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-32) | `MUST` | `M` | `1.1` |
| `UI-34` | [`GEN-UI-34`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-34) | `SHOULD` | `M` | `1.1` |
| `UI-37` | [`GEN-UI-37`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-37) | `SHOULD` | `M` | `1.1` |
| `UI-38` | [`GEN-UI-38`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-38) | `SHOULD` | `M` | `2.1` |
| `UI-39` | [`GEN-UI-39`](skills/general-engineering-standard/references/21-ui.md#GEN-UI-39) | `MUST` | `S` | `2.1` |
| `WIN-12` | [`GEN-GIT-09`](skills/general-engineering-standard/references/18-process-review-git.md#GEN-GIT-09) | `SHOULD` | `M` | `1.1` |
| `WIN-14` | [`GEN-ERR-23`](skills/general-engineering-standard/references/05-errors.md#GEN-ERR-23) | `MUST NOT` | `S` | `1.1` |

### 4.2 MCP 服务规范（`MCP-*`）

| 旧编号（`v1.1–v3.0`） | `v4.0` 永久编号 | 级别 | `minTier` | 首次引入 |
|---|---|---|---|---|
| `ENG-01`（1.1: `VND-01`） | [`MCP-ENG-01`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-01) | `MUST` | `M` | `2.0` |
| `ENG-02`（1.1: `VND-01`） | [`MCP-ENG-02`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-02) | `MUST` | `M` | `2.0` |
| `ENG-03`（1.1: `VND-02`） | [`MCP-ENG-03`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-03) | `MUST` | `M` | `2.0` |
| `ENG-04`（1.1: `VND-03`） | [`MCP-ENG-04`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-04) | `MUST` | `M` | `2.0` |
| `ENG-05` | [`MCP-ENG-05`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-05) | `MUST` | `M` | `2.0` |
| `ENG-06` | [`MCP-ENG-06`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-06) | `MUST` | `M` | `2.0` |
| `ENG-07` | [`MCP-ENG-07`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-07) | `MUST` | `M` | `2.0` |
| `ENG-08` | [`MCP-ENG-08`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-08) | `MUST` | `M` | `2.0` |
| `ENG-09` | [`MCP-ENG-09`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-09) | `MUST` | `M` | `2.0` |
| `ENG-10` | [`MCP-ENG-10`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-10) | `MUST` | `M` | `2.0` |
| `ENG-11`（1.1: `MCP-33`） | [`MCP-ENG-11`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-11) | `MUST` | `M` | `2.0` |
| `ENG-12`（1.1: `VND-07`, `VND-08`） | [`MCP-ENG-12`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-12) | `SHOULD` | `M` | `2.0` |
| `ENG-13`（1.1: `VND-06`） | [`MCP-ENG-13`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-13) | `MUST` | `M` | `2.0` |
| `ENG-14`（1.1: `VND-09`） | [`MCP-ENG-14`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-14) | `MUST` | `M` | `2.0` |
| `ENG-15`（1.1: `VND-13`） | [`MCP-ENG-15`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-15) | `MUST` | `L` | `2.0` |
| `ENG-16`（1.1: `VND-11`） | [`MCP-ENG-16`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-16) | `MUST` | `M` | `2.0` |
| `ENG-17`（1.1: `VND-12`） | [`MCP-ENG-17`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-17) | `SHOULD` | `M` | `2.0` |
| `ENG-18`（1.1: `VND-10`） | [`MCP-ENG-18`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-18) | `SHOULD` | `M` | `2.0` |
| `ENG-19` | [`MCP-ENG-19`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-19) | `SHOULD` | `M` | `2.0` |
| `ENG-20` | [`MCP-ENG-20`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-20) | `SHOULD` | `M` | `2.0` |
| `ENG-21` | [`MCP-ENG-21`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-21) | `SHOULD` | `M` | `2.0` |
| `ENG-22` | [`MCP-ENG-22`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-22) | `SHOULD` | `M` | `2.0` |
| `ENG-23` | [`MCP-ENG-23`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-23) | `SHOULD` | `M` | `2.0` |
| `ENG-24` | [`MCP-ENG-24`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-24) | `SHOULD` | `M` | `2.0` |
| `ENG-25` | [`MCP-ENG-25`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-25) | `SHOULD` | `M` | `2.0` |
| `ENG-26`（1.1: `VND-12`） | [`MCP-ENG-26`](skills/mcp-server-standard/references/04-engineering-adapters.md#MCP-ENG-26) | `MUST` | `M` | `2.1` |
| `PRO-01`（1.1: `MCP-01`） | [`MCP-PRO-01`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-01) | `SHOULD` | `M` | `2.0` |
| `PRO-02`（1.1: `MCP-01`） | [`MCP-PRO-02`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-02) | `MUST` | `M` | `2.0` |
| `PRO-03` | [`MCP-PRO-03`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-03) | `MUST` | `M` | `2.0` |
| `PRO-04` | [`MCP-PRO-04`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-04) | `SHOULD NOT` | `M` | `2.0` |
| `PRO-05`（1.1: `MCP-03`） | [`MCP-PRO-05`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-05) | `MUST` | `M` | `2.0` |
| `PRO-06` | [`MCP-PRO-06`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-06) | `MUST` | `M` | `2.0` |
| `PRO-07` | [`MCP-PRO-07`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-07) | `SHOULD` | `M` | `2.0` |
| `PRO-08`（1.1: `MCP-04`） | [`MCP-PRO-08`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-08) | `MUST NOT` | `M` | `2.0` |
| `PRO-09`（1.1: `MCP-04`） | [`MCP-PRO-09`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-09) | `MUST` | `M` | `2.0` |
| `PRO-10`（1.1: `MCP-04`） | [`MCP-PRO-10`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-10) | `MAY` | `M` | `2.0` |
| `PRO-11` | [`MCP-PRO-11`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-11) | `MUST NOT` | `M` | `2.0` |
| `PRO-12` | [`MCP-PRO-12`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-12) | `MUST` | `M` | `2.0` |
| `PRO-13` | [`MCP-PRO-13`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-13) | `MUST` | `M` | `2.0` |
| `PRO-14`（1.1: `MCP-36`） | [`MCP-PRO-14`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-14) | `SHOULD` | `M` | `2.0` |
| `PRO-15`（1.1: `MCP-36`） | [`MCP-PRO-15`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-15) | `MAY` | `M` | `2.0` |
| `PRO-16` | [`MCP-PRO-16`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-16) | `MUST` | `M` | `2.0` |
| `PRO-17` | [`MCP-PRO-17`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-17) | `SHOULD` | `M` | `2.0` |
| `PRO-18` | [`MCP-PRO-18`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-18) | `MUST` | `M` | `2.0` |
| `PRO-19` | [`MCP-PRO-19`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-19) | `SHOULD` | `M` | `2.0` |
| `PRO-20` | [`MCP-PRO-20`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-20) | `MUST` | `M` | `2.0` |
| `PRO-21` | [`MCP-PRO-21`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-21) | `MUST` | `M` | `2.0` |
| `PRO-22` | [`MCP-PRO-22`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-22) | `SHOULD` | `M` | `2.0` |
| `PRO-23` | [`MCP-PRO-23`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-23) | `MUST` | `M` | `2.0` |
| `PRO-24`（1.1: `MCP-01`） | [`MCP-PRO-24`](skills/mcp-server-standard/references/01-protocol.md#MCP-PRO-24) | `SHOULD` | `M` | `2.1` |
| `TL-01` | [`MCP-TL-01`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-01) | `SHOULD` | `M` | `2.0` |
| `TL-02` | [`MCP-TL-02`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-02) | `SHOULD` | `M` | `2.0` |
| `TL-03`（1.1: `MCP-34`） | [`MCP-TL-03`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-03) | `SHOULD` | `M` | `2.0` |
| `TL-04`（1.1: `MCP-34`） | [`MCP-TL-16`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-16) | `SHOULD` | `M` | `2.0` |
| `TL-05`（1.1: `MCP-07`, `MCP-08`） | [`MCP-TL-05`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-05) | `MUST` | `M` | `2.0` |
| `TL-06`（1.1: `MCP-07`） | [`MCP-TL-06`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-06) | `MUST` | `M` | `2.0` |
| `TL-07`（1.1: `MCP-08`） | [`MCP-TL-07`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-07) | `SHOULD` | `M` | `2.0` |
| `TL-08`（1.1: `MCP-12`, `MCP-13`） | [`MCP-TL-08`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-08) | `MUST` | `M` | `2.0` |
| `TL-09`（1.1: `MCP-12`） | [`MCP-TL-09`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-09) | `SHOULD` | `M` | `2.0` |
| `TL-10`（1.1: `MCP-09`） | [`MCP-TL-10`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-10) | `SHOULD` | `M` | `2.0` |
| `TL-11`（1.1: `MCP-09`, `MCP-38`） | [`MCP-TL-17`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-17) | `MUST` | `M` | `2.0` |
| `TL-12`（1.1: `MCP-10`） | [`MCP-TL-12`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-12) | `MUST NOT` | `M` | `2.0` |
| `TL-13`（1.1: `MCP-05`） | [`MCP-TL-13`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-13) | `SHOULD` | `M` | `2.0` |
| `TL-14`（1.1: `MCP-11`） | [`MCP-TL-14`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-14) | `MUST` | `M` | `2.0` |
| `TL-15`（1.1: `MCP-11`, `MCP-12`） | [`MCP-TL-43`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-43) | `SHOULD` | `M` | `2.0` |
| `TL-16`（1.1: `MCP-13`） | [`MCP-TL-44`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-44) | `SHOULD` | `M` | `2.0` |
| `TL-17`（1.1: `MCP-14`） | [`MCP-TL-45`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-45) | `MUST` | `M` | `2.0` |
| `TL-18` | [`MCP-TL-18`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-18) | `MUST` | `M` | `2.0` |
| `TL-19`（1.1: `MCP-15`） | [`MCP-TL-19`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-19) | `SHOULD` | `M` | `2.0` |
| `TL-20`（1.1: `MCP-16`） | [`MCP-TL-20`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-20) | `SHOULD` | `M` | `2.0` |
| `TL-21`（1.1: `MCP-16`） | [`MCP-TL-21`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-21) | `MUST` | `M` | `2.0` |
| `TL-22` | [`MCP-TL-22`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-22) | `MAY` | `M` | `2.0` |
| `TL-23` | [`MCP-TL-23`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-23) | `MUST` | `M` | `2.0` |
| `TL-24` | [`MCP-TL-24`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-24) | `SHOULD` | `M` | `2.0` |
| `TL-25`（1.1: `MCP-29`） | [`MCP-TL-25`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-25) | `SHOULD` | `M` | `2.0` |
| `TL-26`（1.1: `MCP-14`, `MCP-30`） | [`MCP-TL-26`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-26) | `MUST` | `M` | `2.0` |
| `TL-27` | [`MCP-TL-27`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-27) | `MAY` | `M` | `2.0` |
| `TL-28`（1.1: `MCP-31`） | [`MCP-TL-28`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-28) | `SHOULD` | `M` | `2.0` |
| `TL-29`（1.1: `MCP-19`） | [`MCP-TL-29`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-29) | `SHOULD` | `M` | `2.0` |
| `TL-30`（1.1: `MCP-19`） | [`MCP-TL-30`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-30) | `MUST` | `M` | `2.0` |
| `TL-31`（1.1: `MCP-20`） | [`MCP-TL-31`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-31) | `SHOULD` | `M` | `2.0` |
| `TL-32`（1.1: `MCP-21`） | [`MCP-TL-32`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-32) | `SHOULD` | `M` | `2.0` |
| `TL-33` | [`MCP-TL-33`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-33) | `SHOULD` | `M` | `2.0` |
| `TL-34` | [`MCP-TL-34`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-34) | `MUST` | `M` | `2.0` |
| `TL-35`（1.1: `MCP-35`） | [`MCP-TL-35`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-35) | `SHOULD` | `M` | `2.0` |
| `TL-36`（1.1: `MCP-19`, `MCP-21`） | [`MCP-TL-36`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-36) | `SHOULD` | `M` | `2.0` |
| `TL-37`（1.1: `MCP-11`） | [`MCP-TL-37`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-37) | `MUST` | `M` | `2.0` |
| `TL-38` | [`MCP-TL-38`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-38) | `SHOULD` | `M` | `2.0` |
| `TL-39`（1.1: `MCP-19`） | [`MCP-TL-39`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-39) | `SHOULD` | `M` | `2.0` |
| `TL-40`（1.1: `MCP-14`, `MCP-30`） | [`MCP-TL-40`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-40) | `SHOULD` | `M` | `2.1` |
| `TL-41`（1.1: `MCP-12`） | [`MCP-TL-41`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-41) | `SHOULD` | `M` | `2.1` |
| `TL-42`（1.1: `MCP-07`） | [`MCP-TL-42`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-42) | `SHOULD` | `M` | `2.1` |
| `TL-43`（1.1: `MCP-20`） | [`MCP-TL-31`](skills/mcp-server-standard/references/02-tool-design.md#MCP-TL-31) | `SHOULD` | `M` | `2.0` |
| `VER-01` | [`MCP-VER-01`](skills/mcp-server-standard/references/05-verification.md#MCP-VER-01) | `SHOULD` | `M` | `2.0` |
| `VER-02`（1.1: `MCP-37`） | [`MCP-VER-02`](skills/mcp-server-standard/references/05-verification.md#MCP-VER-02) | `MUST` | `M` | `2.0` |
| `VER-03` | [`MCP-VER-03`](skills/mcp-server-standard/references/05-verification.md#MCP-VER-03) | `MUST` | `M` | `2.0` |
| `VER-04` | [`MCP-VER-04`](skills/mcp-server-standard/references/05-verification.md#MCP-VER-04) | `SHOULD` | `M` | `2.0` |
| `VER-05` | [`MCP-VER-05`](skills/mcp-server-standard/references/05-verification.md#MCP-VER-05) | `MUST` | `M` | `2.0` |
| `VER-06` | [`MCP-VER-06`](skills/mcp-server-standard/references/05-verification.md#MCP-VER-06) | `MUST` | `M` | `2.0` |
| `VER-07` | [`MCP-VER-07`](skills/mcp-server-standard/references/05-verification.md#MCP-VER-07) | `MUST` | `M` | `2.0` |
| `VER-08`（1.1: `MCP-39`） | [`MCP-VER-08`](skills/mcp-server-standard/references/05-verification.md#MCP-VER-08) | `SHOULD` | `M` | `2.0` |
| `VER-09` | [`MCP-VER-09`](skills/mcp-server-standard/references/05-verification.md#MCP-VER-09) | `MUST` | `M` | `2.0` |
| `VER-10`（1.1: `MCP-38`） | [`MCP-VER-10`](skills/mcp-server-standard/references/05-verification.md#MCP-VER-10) | `SHOULD` | `M` | `2.0` |
| `VER-11`（1.1: `MCP-41`） | [`MCP-VER-11`](skills/mcp-server-standard/references/05-verification.md#MCP-VER-11) | `SHOULD` | `M` | `2.0` |
| `VER-12`（1.1: `MCP-41`） | [`MCP-VER-12`](skills/mcp-server-standard/references/05-verification.md#MCP-VER-12) | `SHOULD` | `M` | `2.0` |
| `VER-13` | [`MCP-VER-13`](skills/mcp-server-standard/references/05-verification.md#MCP-VER-13) | `SHOULD` | `L` | `2.0` |
| `VER-14` | [`MCP-VER-14`](skills/mcp-server-standard/references/05-verification.md#MCP-VER-14) | `SHOULD` | `M` | `2.0` |
| `WS-01`（1.1: `MCP-22`） | [`MCP-WS-01`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-01) | `MUST` | `M` | `2.0` |
| `WS-02`（1.1: `MCP-22`） | [`MCP-WS-02`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-02) | `SHOULD` | `M` | `2.0` |
| `WS-03` | [`MCP-WS-03`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-03) | `MUST` | `M` | `2.0` |
| `WS-04`（1.1: `MCP-23`） | [`MCP-WS-04`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-04) | `MUST` | `M` | `2.0` |
| `WS-05`（1.1: `MCP-23`） | [`MCP-WS-05`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-05) | `MUST` | `L` | `2.0` |
| `WS-06`（1.1: `MCP-24`） | [`MCP-WS-06`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-06) | `MUST` | `M` | `2.0` |
| `WS-07`（1.1: `MCP-25`） | [`MCP-WS-07`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-07) | `MUST` | `M` | `2.0` |
| `WS-08` | [`MCP-WS-08`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-08) | `MUST` | `M` | `2.0` |
| `WS-09` | [`MCP-WS-09`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-09) | `MUST` | `M` | `2.0` |
| `WS-10` | [`MCP-WS-10`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-10) | `MUST` | `M` | `2.0` |
| `WS-11`（1.1: `MCP-25`） | [`MCP-WS-11`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-11) | `MUST` | `M` | `2.0` |
| `WS-12`（1.1: `MCP-25`） | [`MCP-WS-12`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-12) | `SHOULD` | `M` | `2.0` |
| `WS-13`（1.1: `MCP-26`） | [`MCP-WS-13`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-13) | `MUST` | `M` | `2.0` |
| `WS-14` | [`MCP-WS-14`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-14) | `MUST` | `M` | `2.0` |
| `WS-15` | [`MCP-WS-15`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-15) | `MUST` | `M` | `2.0` |
| `WS-16` | [`MCP-WS-16`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-16) | `MAY` | `M` | `2.0` |
| `WS-17`（1.1: `MCP-18`） | [`MCP-WS-17`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-17) | `MUST` | `M` | `2.0` |
| `WS-18` | [`MCP-WS-18`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-18) | `MUST` | `M` | `2.0` |
| `WS-19` | [`MCP-WS-19`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-19) | `MUST` | `M` | `2.0` |
| `WS-20`（1.1: `MCP-18`） | [`MCP-WS-20`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-20) | `MUST` | `M` | `2.0` |
| `WS-21` | [`MCP-WS-21`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-21) | `SHOULD` | `M` | `2.0` |
| `WS-22` | [`MCP-WS-22`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-22) | `MUST NOT` | `M` | `2.0` |
| `WS-23` | [`MCP-WS-23`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-23) | `MUST` | `M` | `2.0` |
| `WS-24` | [`MCP-WS-24`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-24) | `MUST` | `M` | `2.0` |
| `WS-25` | [`MCP-WS-25`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-25) | `MUST` | `M` | `2.0` |
| `WS-26` | [`MCP-WS-26`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-26) | `MUST` | `L` | `2.0` |
| `WS-27` | [`MCP-WS-27`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-27) | `MUST` | `M` | `2.0` |
| `WS-28` | [`MCP-WS-28`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-28) | `MUST` | `M` | `2.0` |
| `WS-29` | [`MCP-WS-29`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-29) | `MUST` | `M` | `2.0` |
| `WS-30` | [`MCP-WS-30`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-30) | `MUST` | `M` | `2.0` |
| `WS-31` | [`MCP-WS-31`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-31) | `MUST` | `M` | `2.0` |
| `WS-32` | [`MCP-WS-32`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-32) | `MUST` | `M` | `2.0` |
| `WS-33` | [`MCP-WS-33`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-33) | `MUST` | `M` | `2.0` |
| `WS-34` | [`MCP-WS-34`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-34) | `MUST` | `M` | `2.0` |
| `WS-35` | [`MCP-WS-35`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-35) | `SHOULD` | `M` | `2.0` |
| `WS-36` | [`MCP-WS-36`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-36) | `SHOULD` | `M` | `2.0` |
| `WS-37` | [`MCP-WS-37`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-37) | `MUST` | `M` | `2.0` |
| `WS-38` | [`MCP-WS-38`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-38) | `SHOULD` | `M` | `2.0` |
| `WS-39` | [`MCP-WS-39`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-39) | `MUST` | `M` | `2.0` |
| `WS-40` | [`MCP-WS-40`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-40) | `MAY` | `M` | `2.0` |
| `WS-41` | [`MCP-WS-41`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-41) | `MUST` | `M` | `2.0` |
| `WS-42` | [`MCP-WS-42`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-42) | `SHOULD` | `M` | `2.0` |
| `WS-43` | [`MCP-WS-43`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-43) | `MUST` | `M` | `2.0` |
| `WS-44` | [`MCP-WS-44`](skills/mcp-server-standard/references/03-write-safety.md#MCP-WS-44) | `MUST` | `M` | `2.1` |

### 4.3 桌面与本机软件规范（`DSK-*`）

| 旧编号（`v1.1–v3.0`） | `v4.0` 永久编号 | 级别 | `minTier` | 首次引入 |
|---|---|---|---|---|
| `CFG-04` | [`DSK-CFG-04`](skills/desktop-app-standard/references/local-software.md#DSK-CFG-04) | `SHOULD` | `M` | `1.1` |
| `DAT-02` | [`DSK-DAT-02`](skills/desktop-app-standard/references/local-software.md#DSK-DAT-02) | `MUST` | `S` | `1.1` |
| `DAT-03` | [`DSK-DAT-03`](skills/desktop-app-standard/references/local-software.md#DSK-DAT-03) | `MUST` | `S` | `1.1` |
| `DAT-05` | [`DSK-DAT-05`](skills/desktop-app-standard/references/local-software.md#DSK-DAT-05) | `SHOULD` | `M` | `1.1` |
| `DAT-06` | [`DSK-DAT-06`](skills/desktop-app-standard/references/local-software.md#DSK-DAT-06) | `MUST` | `S` | `1.1` |
| `DIAG-01` | [`DSK-DIAG-01`](skills/desktop-app-standard/references/diagnostics.md#DSK-DIAG-01) | `MUST` | `M` | `1.1` |
| `DIAG-02` | [`DSK-DIAG-02`](skills/desktop-app-standard/references/diagnostics.md#DSK-DIAG-02) | `SHOULD` | `M` | `1.1` |
| `DIAG-03` | [`DSK-DIAG-03`](skills/desktop-app-standard/references/diagnostics.md#DSK-DIAG-03) | `SHOULD` | `M` | `1.1` |
| `DIAG-04` | [`DSK-DIAG-04`](skills/desktop-app-standard/references/diagnostics.md#DSK-DIAG-04) | `MUST` | `M` | `1.1` |
| `DIAG-05` | [`DSK-DIAG-05`](skills/desktop-app-standard/references/diagnostics.md#DSK-DIAG-05) | `SHOULD` | `M` | `1.1` |
| `DIAG-06` | [`DSK-DIAG-06`](skills/desktop-app-standard/references/diagnostics.md#DSK-DIAG-06) | `SHOULD` | `M` | `1.1` |
| `DSK-01` | [`DSK-APP-01`](skills/desktop-app-standard/references/rules.md#DSK-APP-01) | `SHOULD` | `M` | `1.1` |
| `DSK-02` | [`DSK-APP-02`](skills/desktop-app-standard/references/rules.md#DSK-APP-02) | `MUST` | `M` | `1.1` |
| `DSK-05` | [`DSK-APP-05`](skills/desktop-app-standard/references/rules.md#DSK-APP-05) | `SHOULD` | `M` | `1.1` |
| `DSK-07` | [`DSK-UPD-02`](skills/desktop-app-standard/references/rules.md#DSK-UPD-02) | `SHOULD` | `M` | `1.1` |
| `DSK-08` | [`DSK-PKG-03`](skills/desktop-app-standard/references/rules.md#DSK-PKG-03) | `SHOULD` | `M` | `1.1` |
| `DSK-09` | [`DSK-APP-09`](skills/desktop-app-standard/references/rules.md#DSK-APP-09) | `MUST` | `M` | `1.1` |
| `MIG-05` | [`DSK-UPD-01`](skills/desktop-app-standard/references/packaging.md#DSK-UPD-01) | `MUST` | `M` | `1.1` |
| `PKG-01` | [`DSK-PKG-01`](skills/desktop-app-standard/references/packaging.md#DSK-PKG-01) | `SHOULD` | `M` | `1.1` |
| `PKG-04` | [`DSK-PKG-04`](skills/desktop-app-standard/references/packaging.md#DSK-PKG-04) | `MUST` | `M` | `1.1` |
| `SEC-14` | [`DSK-IPC-01`](skills/desktop-app-standard/references/local-software.md#DSK-IPC-01) | `MUST` | `M` | `1.1` |
| `SEC-15` | [`DSK-IPC-02`](skills/desktop-app-standard/references/local-software.md#DSK-IPC-02) | `MUST` | `M` | `1.1` |
| `SEC-16` | [`DSK-IPC-03`](skills/desktop-app-standard/references/local-software.md#DSK-IPC-03) | `SHOULD` | `M` | `1.1` |
| `SEC-17` | [`DSK-IPC-04`](skills/desktop-app-standard/references/local-software.md#DSK-IPC-04) | `MUST` | `M` | `1.1` |
| `SEC-26` | [`DSK-SEC-26`](skills/desktop-app-standard/references/local-software.md#DSK-SEC-26) | `SHOULD` | `M` | `1.1` |
| `UI-03` | [`DSK-UI-03`](skills/desktop-app-standard/references/ui.md#DSK-UI-03) | `SHOULD` | `M` | `1.1` |
| `UI-05` | [`DSK-UI-05`](skills/desktop-app-standard/references/ui.md#DSK-UI-05) | `SHOULD` | `M` | `1.1` |
| `UI-06` | [`DSK-UI-06`](skills/desktop-app-standard/references/ui.md#DSK-UI-06) | `SHOULD` | `M` | `1.1` |
| `UI-07` | [`DSK-UI-07`](skills/desktop-app-standard/references/ui.md#DSK-UI-07) | `SHOULD` | `M` | `1.1` |
| `UI-12` | [`DSK-UI-12`](skills/desktop-app-standard/references/ui.md#DSK-UI-12) | `SHOULD` | `M` | `1.1` |
| `UI-23` | [`DSK-UI-23`](skills/desktop-app-standard/references/ui.md#DSK-UI-23) | `SHOULD` | `M` | `1.1` |
| `UI-25` | [`DSK-UI-25`](skills/desktop-app-standard/references/ui.md#DSK-UI-25) | `MUST` | `M` | `1.1` |
| `UI-36` | [`DSK-UI-36`](skills/desktop-app-standard/references/ui.md#DSK-UI-36) | `SHOULD` | `M` | `1.1` |
| `WIN-01` | [`DSK-WIN-01`](skills/desktop-app-standard/references/windows.md#DSK-WIN-01) | `SHOULD` | `M` | `1.1` |
| `WIN-06` | [`DSK-WIN-06`](skills/desktop-app-standard/references/windows.md#DSK-WIN-06) | `SHOULD` | `M` | `1.1` |
| `WIN-07` | [`DSK-WIN-07`](skills/desktop-app-standard/references/windows.md#DSK-WIN-07) | `SHOULD` | `M` | `1.1` |
| `WIN-10` | [`DSK-WIN-10`](skills/desktop-app-standard/references/windows.md#DSK-WIN-10) | `SHOULD` | `M` | `1.1` |
| `WIN-13` | [`DSK-WIN-13`](skills/desktop-app-standard/references/windows.md#DSK-WIN-13) | `MUST` | `M` | `1.1` |
| `WIN-15` | [`DSK-WIN-15`](skills/desktop-app-standard/references/windows.md#DSK-WIN-15) | `MUST` | `M` | `1.1` |

### 4.4 上位机规范（`HMI-*`）

| 旧编号（`v1.1–v3.0`） | `v4.0` 永久编号 | 级别 | `minTier` | 首次引入 |
|---|---|---|---|---|
| `IND-01` | [`HMI-SAFE-01`](skills/hmi-standard/references/rules.md#HMI-SAFE-01) | `MUST` | `M` | `1.1` |
| `IND-02` | [`HMI-SAFE-02`](skills/hmi-standard/references/rules.md#HMI-SAFE-02) | `MUST NOT` | `M` | `1.1` |
| `IND-03` | [`HMI-SAFE-03`](skills/hmi-standard/references/rules.md#HMI-SAFE-03) | `MUST` | `M` | `1.1` |
| `IND-04` | [`HMI-COM-01`](skills/hmi-standard/references/rules.md#HMI-COM-01) | `SHOULD` | `M` | `1.1` |
| `IND-05` | [`HMI-COM-02`](skills/hmi-standard/references/rules.md#HMI-COM-02) | `MUST` | `M` | `1.1` |
| `IND-06` | [`HMI-COM-03`](skills/hmi-standard/references/rules.md#HMI-COM-03) | `SHOULD` | `M` | `1.1` |
| `IND-08` | [`HMI-COM-04`](skills/hmi-standard/references/rules.md#HMI-COM-04) | `SHOULD` | `L` | `1.1` |
| `IND-09` | [`HMI-DAT-01`](skills/hmi-standard/references/rules.md#HMI-DAT-01) | `MUST` | `M` | `1.1` |
| `IND-10` | [`HMI-DAT-02`](skills/hmi-standard/references/rules.md#HMI-DAT-02) | `SHOULD` | `M` | `1.1` |
| `IND-12` | [`HMI-DAT-03`](skills/hmi-standard/references/rules.md#HMI-DAT-03) | `SHOULD` | `M` | `1.1` |
| `IND-14` | [`HMI-WRT-01`](skills/hmi-standard/references/rules.md#HMI-WRT-01) | `MUST` | `M` | `1.1` |
| `IND-15` | [`HMI-WRT-02`](skills/hmi-standard/references/rules.md#HMI-WRT-02) | `MUST` | `M` | `1.1` |
| `IND-16` | [`HMI-WRT-03`](skills/hmi-standard/references/rules.md#HMI-WRT-03) | `MUST` | `M` | `1.1` |
| `IND-17` | [`HMI-WRT-04`](skills/hmi-standard/references/rules.md#HMI-WRT-04) | `MUST NOT` | `M` | `1.1` |
| `IND-18` | [`HMI-ALM-01`](skills/hmi-standard/references/rules.md#HMI-ALM-01) | `SHOULD` | `M` | `1.1` |
| `IND-19` | [`HMI-ALM-02`](skills/hmi-standard/references/rules.md#HMI-ALM-02) | `SHOULD` | `M` | `1.1` |
| `IND-20` | [`HMI-ALM-03`](skills/hmi-standard/references/rules.md#HMI-ALM-03) | `MUST` | `M` | `1.1` |
| `IND-21` | [`HMI-ALM-04`](skills/hmi-standard/references/rules.md#HMI-ALM-04) | `SHOULD` | `M` | `1.1` |
| `IND-22` | [`HMI-SCR-01`](skills/hmi-standard/references/rules.md#HMI-SCR-01) | `SHOULD` | `M` | `1.1` |
| `IND-23` | [`HMI-SCR-02`](skills/hmi-standard/references/rules.md#HMI-SCR-02) | `SHOULD` | `M` | `1.1` |
| `IND-24` | [`HMI-SCR-03`](skills/hmi-standard/references/rules.md#HMI-SCR-03) | `SHOULD` | `M` | `1.1` |
| `IND-25` | [`HMI-SCR-04`](skills/hmi-standard/references/rules.md#HMI-SCR-04) | `SHOULD` | `M` | `1.1` |
| `IND-26` | [`HMI-AUD-01`](skills/hmi-standard/references/rules.md#HMI-AUD-01) | `MUST` | `M` | `1.1` |
| `IND-27` | [`HMI-AUD-02`](skills/hmi-standard/references/rules.md#HMI-AUD-02) | `MUST` | `M` | `1.1` |
| `IND-28` | [`HMI-AUD-03`](skills/hmi-standard/references/rules.md#HMI-AUD-03) | `MUST` | `L` | `1.1` |
| `IND-29` | [`HMI-HIS-01`](skills/hmi-standard/references/rules.md#HMI-HIS-01) | `SHOULD` | `M` | `1.1` |
| `IND-30` | [`HMI-HIS-02`](skills/hmi-standard/references/rules.md#HMI-HIS-02) | `MUST` | `M` | `1.1` |
| `IND-31` | [`HMI-HIS-03`](skills/hmi-standard/references/rules.md#HMI-HIS-03) | `SHOULD` | `M` | `1.1` |
| `IND-32` | [`HMI-OPS-01`](skills/hmi-standard/references/rules.md#HMI-OPS-01) | `MUST` | `M` | `1.1` |
| `IND-33` | [`HMI-OPS-02`](skills/hmi-standard/references/rules.md#HMI-OPS-02) | `SHOULD` | `M` | `1.1` |
| `IND-34` | [`HMI-OPS-03`](skills/hmi-standard/references/rules.md#HMI-OPS-03) | `MUST` | `M` | `1.1` |
| `IND-35` | [`HMI-SEC-01`](skills/hmi-standard/references/rules.md#HMI-SEC-01) | `SHOULD` | `L` | `1.1` |
| `IND-36` | [`HMI-SEC-02`](skills/hmi-standard/references/rules.md#HMI-SEC-02) | `MUST` | `L` | `1.1` |
| `IND-37` | [`HMI-SEC-03`](skills/hmi-standard/references/rules.md#HMI-SEC-03) | `SHOULD` | `L` | `1.1` |
| `IND-38` | [`HMI-SEC-04`](skills/hmi-standard/references/rules.md#HMI-SEC-04) | `SHOULD` | `L` | `1.1` |
| `IND-39` | [`HMI-DEP-01`](skills/hmi-standard/references/rules.md#HMI-DEP-01) | `SHOULD` | `M` | `1.1` |
| `IND-40` | [`HMI-DEP-02`](skills/hmi-standard/references/rules.md#HMI-DEP-02) | `MUST` | `M` | `1.1` |
| `IND-41` | [`HMI-DEP-03`](skills/hmi-standard/references/rules.md#HMI-DEP-03) | `SHOULD` | `M` | `1.1` |
| `IND-42` | [`HMI-DEP-04`](skills/hmi-standard/references/rules.md#HMI-DEP-04) | `MUST` | `M` | `1.1` |
| `IND-43` | [`HMI-ACC-01`](skills/hmi-standard/references/rules.md#HMI-ACC-01) | `SHOULD` | `M` | `2.1` |
| `IND-44` | [`HMI-ACC-02`](skills/hmi-standard/references/rules.md#HMI-ACC-02) | `MUST` | `M` | `2.1` |
| `IND-45` | [`HMI-ACC-03`](skills/hmi-standard/references/rules.md#HMI-ACC-03) | `MUST` | `M` | `2.1` |
| `IND-46` | [`HMI-ACC-04`](skills/hmi-standard/references/rules.md#HMI-ACC-04) | `MUST` | `M` | `2.1` |
| `IND-47` | [`HMI-ACC-05`](skills/hmi-standard/references/rules.md#HMI-ACC-05) | `SHOULD` | `M` | `2.1` |

### 4.5 视觉软件规范（`VIS-*`，草稿 0.3）

| 旧编号（`v1.1–v3.0`） | `v4.0` 永久编号 | 级别 | `minTier` | 首次引入 |
|---|---|---|---|---|
| `VIS-01` | [`VIS-MET-01`](skills/machine-vision-standard/references/rules.md#VIS-MET-01) | `MUST` | `M` | `2.0` |
| `VIS-02` | [`VIS-MET-02`](skills/machine-vision-standard/references/rules.md#VIS-MET-02) | `MUST` | `M` | `2.0` |
| `VIS-03` | [`VIS-MET-03`](skills/machine-vision-standard/references/rules.md#VIS-MET-03) | `MUST` | `M` | `2.0` |
| `VIS-04` | [`VIS-TRC-01`](skills/machine-vision-standard/references/rules.md#VIS-TRC-01) | `MUST` | `M` | `2.0` |
| `VIS-05` | [`VIS-TRC-02`](skills/machine-vision-standard/references/rules.md#VIS-TRC-02) | `MUST` | `M` | `2.0` |
| `VIS-06` | [`VIS-REG-01`](skills/machine-vision-standard/references/rules.md#VIS-REG-01) | `MUST` | `M` | `2.0` |
| `VIS-07` | [`VIS-REG-02`](skills/machine-vision-standard/references/rules.md#VIS-REG-02) | `MUST` | `M` | `2.0` |
| `VIS-08` | [`VIS-REG-03`](skills/machine-vision-standard/references/rules.md#VIS-REG-03) | `MUST` | `M` | `2.0` |
| `VIS-09` | [`VIS-CAM-01`](skills/machine-vision-standard/references/rules.md#VIS-CAM-01) | `MUST` | `M` | `2.0` |
| `VIS-10` | [`VIS-CAM-03`](skills/machine-vision-standard/references/rules.md#VIS-CAM-03) | `SHOULD` | `M` | `2.0` |
| `VIS-11` | [`VIS-CAM-04`](skills/machine-vision-standard/references/rules.md#VIS-CAM-04) | `MUST` | `M` | `2.0` |
| `VIS-12` | [`VIS-CAM-06`](skills/machine-vision-standard/references/rules.md#VIS-CAM-06) | `MUST` | `M` | `2.0` |
| `VIS-13` | [`VIS-LAT-01`](skills/machine-vision-standard/references/rules.md#VIS-LAT-01) | `MUST` | `M` | `2.0` |
| `VIS-14` | [`VIS-LAT-03`](skills/machine-vision-standard/references/rules.md#VIS-LAT-03) | `MUST` | `M` | `2.0` |
| `VIS-15` | [`VIS-LAT-02`](skills/machine-vision-standard/references/rules.md#VIS-LAT-02) | `MUST` | `M` | `2.0` |
| `VIS-16` | [`VIS-LAT-04`](skills/machine-vision-standard/references/rules.md#VIS-LAT-04) | `SHOULD` | `M` | `2.0` |
| `VIS-17` | [`VIS-CAL-01`](skills/machine-vision-standard/references/rules.md#VIS-CAL-01) | `MUST` | `M` | `2.0` |
| `VIS-18` | [`VIS-CAL-02`](skills/machine-vision-standard/references/rules.md#VIS-CAL-02) | `MUST` | `M` | `2.0` |
| `VIS-19` | [`VIS-CAL-04`](skills/machine-vision-standard/references/rules.md#VIS-CAL-04) | `MUST` | `M` | `2.0` |
| `VIS-20` | [`VIS-FLT-01`](skills/machine-vision-standard/references/rules.md#VIS-FLT-01) | `MUST` | `M` | `2.0` |
| `VIS-21` | [`VIS-FLT-02`](skills/machine-vision-standard/references/rules.md#VIS-FLT-02) | `MUST` | `M` | `2.0` |
| `VIS-22` | [`VIS-FLT-03`](skills/machine-vision-standard/references/rules.md#VIS-FLT-03) | `MUST` | `M` | `2.0` |
| `VIS-23` | [`VIS-FLT-04`](skills/machine-vision-standard/references/rules.md#VIS-FLT-04) | `MUST` | `M` | `2.0` |
| `VIS-24` | [`VIS-MDL-01`](skills/machine-vision-standard/references/rules.md#VIS-MDL-01) | `SHOULD` | `M` | `2.0` |
| `VIS-25` | [`VIS-MDL-02`](skills/machine-vision-standard/references/rules.md#VIS-MDL-02) | `MUST` | `M` | `2.0` |
| `VIS-26` | [`VIS-MDL-05`](skills/machine-vision-standard/references/rules.md#VIS-MDL-05) | `MUST` | `M` | `2.0` |
| `VIS-27` | [`VIS-LAT-05`](skills/machine-vision-standard/references/rules.md#VIS-LAT-05) | `MUST` | `M` | `2.0` |
| `VIS-28` | [`VIS-MET-04`](skills/machine-vision-standard/references/rules.md#VIS-MET-04) | `MUST` | `M` | `2.0` |
| `VIS-29` | [`VIS-CAL-05`](skills/machine-vision-standard/references/rules.md#VIS-CAL-05) | `MUST` | `M` | `2.0` |
| `VIS-30` | [`VIS-MDL-03`](skills/machine-vision-standard/references/rules.md#VIS-MDL-03) | `MUST` | `M` | `2.0` |
| `VIS-32` | [`VIS-LAT-06`](skills/machine-vision-standard/references/rules.md#VIS-LAT-06) | `SHOULD` | `M` | `2.1` |
| `VIS-33` | [`VIS-TRC-03`](skills/machine-vision-standard/references/rules.md#VIS-TRC-03) | `MUST` | `M` | `2.1` |
| `VIS-34` | [`VIS-FLT-06`](skills/machine-vision-standard/references/rules.md#VIS-FLT-06) | `MUST` | `M` | `2.1` |
| `VIS-35` | [`VIS-CAL-03`](skills/machine-vision-standard/references/rules.md#VIS-CAL-03) | `MUST` | `M` | `2.1` |
| `VIS-36` | [`VIS-FLT-05`](skills/machine-vision-standard/references/rules.md#VIS-FLT-05) | `MUST` | `M` | `2.1` |
| `VIS-37` | [`VIS-CAM-02`](skills/machine-vision-standard/references/rules.md#VIS-CAM-02) | `SHOULD` | `M` | `2.1` |
| `VIS-38` | [`VIS-CAM-05`](skills/machine-vision-standard/references/rules.md#VIS-CAM-05) | `SHOULD` | `M` | `2.1` |
| `VIS-39` | [`VIS-LAT-07`](skills/machine-vision-standard/references/rules.md#VIS-LAT-07) | `SHOULD` | `M` | `2.1` |
| `VIS-40` | [`VIS-LAT-08`](skills/machine-vision-standard/references/rules.md#VIS-LAT-08) | `SHOULD` | `M` | `2.1` |
| `VIS-41` | [`VIS-MDL-04`](skills/machine-vision-standard/references/rules.md#VIS-MDL-04) | `SHOULD` | `M` | `2.1` |
| `VIS-42` | [`VIS-CAL-06`](skills/machine-vision-standard/references/rules.md#VIS-CAL-06) | `SHOULD` | `M` | `2.1` |
| `VIS-43` | [`VIS-CAL-07`](skills/machine-vision-standard/references/rules.md#VIS-CAL-07) | `MUST` | `M` | `2.1` |

### 4.6 大屏规范（`DSH-*`，草稿 0.3）

| 旧编号（`v1.1–v3.0`） | `v4.0` 永久编号 | 级别 | `minTier` | 首次引入 |
|---|---|---|---|---|
| `DSH-01` | [`DSH-SCP-01`](skills/dashboard-standard/references/rules.md#DSH-SCP-01) | `MUST` | `M` | `2.0` |
| `DSH-02` | [`DSH-SCP-02`](skills/dashboard-standard/references/rules.md#DSH-SCP-02) | `SHOULD` | `M` | `2.0` |
| `DSH-03` | [`DSH-LAY-01`](skills/dashboard-standard/references/rules.md#DSH-LAY-01) | `MUST` | `M` | `2.0` |
| `DSH-04` | [`DSH-LAY-02`](skills/dashboard-standard/references/rules.md#DSH-LAY-02) | `MUST` | `M` | `2.0` |
| `DSH-05` | [`DSH-LAY-03`](skills/dashboard-standard/references/rules.md#DSH-LAY-03) | `MUST` | `M` | `2.0` |
| `DSH-06` | [`DSH-LAY-04`](skills/dashboard-standard/references/rules.md#DSH-LAY-04) | `SHOULD` | `M` | `2.0` |
| `DSH-07` | [`DSH-LAY-06`](skills/dashboard-standard/references/rules.md#DSH-LAY-06) | `SHOULD` | `M` | `2.0` |
| `DSH-08` | [`DSH-DATA-01`](skills/dashboard-standard/references/rules.md#DSH-DATA-01) | `MUST` | `M` | `2.0` |
| `DSH-09` | [`DSH-DATA-02`](skills/dashboard-standard/references/rules.md#DSH-DATA-02) | `MUST` | `M` | `2.0` |
| `DSH-10` | [`DSH-DATA-03`](skills/dashboard-standard/references/rules.md#DSH-DATA-03) | `MUST` | `M` | `2.0` |
| `DSH-11` | [`DSH-DATA-05`](skills/dashboard-standard/references/rules.md#DSH-DATA-05) | `MUST` | `M` | `2.0` |
| `DSH-12` | [`DSH-DATA-07`](skills/dashboard-standard/references/rules.md#DSH-DATA-07) | `MUST` | `M` | `2.0` |
| `DSH-13` | [`DSH-OPS-01`](skills/dashboard-standard/references/rules.md#DSH-OPS-01) | `MUST` | `M` | `2.0` |
| `DSH-14` | [`DSH-OPS-02`](skills/dashboard-standard/references/rules.md#DSH-OPS-02) | `MUST` | `M` | `2.0` |
| `DSH-15` | [`DSH-OPS-03`](skills/dashboard-standard/references/rules.md#DSH-OPS-03) | `MUST` | `M` | `2.0` |
| `DSH-16` | [`DSH-OPS-06`](skills/dashboard-standard/references/rules.md#DSH-OPS-06) | `SHOULD` | `M` | `2.0` |
| `DSH-17` | [`DSH-PERF-01`](skills/dashboard-standard/references/rules.md#DSH-PERF-01) | `SHOULD` | `M` | `2.0` |
| `DSH-18` | [`DSH-SEC-01`](skills/dashboard-standard/references/rules.md#DSH-SEC-01) | `MUST` | `M` | `2.0` |
| `DSH-19` | [`DSH-SEC-02`](skills/dashboard-standard/references/rules.md#DSH-SEC-02) | `MUST` | `M` | `2.0` |
| `DSH-20` | [`DSH-TST-01`](skills/dashboard-standard/references/rules.md#DSH-TST-01) | `SHOULD` | `M` | `2.0` |
| `DSH-21` | [`DSH-TST-02`](skills/dashboard-standard/references/rules.md#DSH-TST-02) | `SHOULD` | `M` | `2.0` |
| `DSH-22` | [`DSH-OPS-04`](skills/dashboard-standard/references/rules.md#DSH-OPS-04) | `MUST` | `M` | `2.0` |
| `DSH-23` | [`DSH-DATA-06`](skills/dashboard-standard/references/rules.md#DSH-DATA-06) | `MUST` | `M` | `2.0` |
| `DSH-24` | [`DSH-SCP-03`](skills/dashboard-standard/references/rules.md#DSH-SCP-03) | `MUST` | `M` | `2.1` |
| `DSH-25` | [`DSH-LAY-05`](skills/dashboard-standard/references/rules.md#DSH-LAY-05) | `MUST` | `M` | `2.1` |
| `DSH-26` | [`DSH-DATA-04`](skills/dashboard-standard/references/rules.md#DSH-DATA-04) | `SHOULD` | `M` | `2.1` |
| `DSH-27` | [`DSH-OPS-05`](skills/dashboard-standard/references/rules.md#DSH-OPS-05) | `MUST` | `M` | `2.1` |
| `DSH-28` | [`DSH-DATA-08`](skills/dashboard-standard/references/rules.md#DSH-DATA-08) | `MUST` | `M` | `2.1` |

### 4.7 Web 规范（`WEB-*`）

| 旧编号（`v1.1–v3.0`） | `v4.0` 永久编号 | 级别 | `minTier` | 首次引入 |
|---|---|---|---|---|
| `WEB-01` | [`WEB-UI-01`](skills/web-app-standard/references/rules.md#WEB-UI-01) | `SHOULD` | `M` | `1.1` |
| `WEB-02` | [`WEB-UI-02`](skills/web-app-standard/references/rules.md#WEB-UI-02) | `SHOULD` | `M` | `1.1` |
| `WEB-03` | [`WEB-UI-03`](skills/web-app-standard/references/rules.md#WEB-UI-03) | `MUST` | `M` | `1.1` |
| `WEB-04` | [`WEB-UI-04`](skills/web-app-standard/references/rules.md#WEB-UI-04) | `SHOULD` | `M` | `1.1` |
| `WEB-05` | [`WEB-UI-05`](skills/web-app-standard/references/rules.md#WEB-UI-05) | `SHOULD` | `M` | `1.1` |
| `WEB-06` | [`WEB-UI-06`](skills/web-app-standard/references/rules.md#WEB-UI-06) | `SHOULD` | `M` | `1.1` |
| `WEB-07` | [`WEB-UI-07`](skills/web-app-standard/references/rules.md#WEB-UI-07) | `SHOULD` | `M` | `1.1` |
| `WEB-08` | [`WEB-UI-08`](skills/web-app-standard/references/rules.md#WEB-UI-08) | `MUST NOT` | `M` | `1.1` |
| `WEB-09` | [`WEB-API-01`](skills/web-app-standard/references/rules.md#WEB-API-01) | `SHOULD` | `M` | `1.1` |
| `WEB-10` | [`WEB-API-02`](skills/web-app-standard/references/rules.md#WEB-API-02) | `SHOULD` | `M` | `1.1` |
| `WEB-11` | [`WEB-API-03`](skills/web-app-standard/references/rules.md#WEB-API-03) | `SHOULD` | `M` | `1.1` |
| `WEB-12` | [`WEB-API-04`](skills/web-app-standard/references/rules.md#WEB-API-04) | `SHOULD` | `M` | `1.1` |
| `WEB-13` | [`WEB-AUTH-01`](skills/web-app-standard/references/rules.md#WEB-AUTH-01) | `MUST` | `M` | `1.1` |
| `WEB-14` | [`WEB-AUTH-02`](skills/web-app-standard/references/rules.md#WEB-AUTH-02) | `MUST` | `M` | `1.1` |
| `WEB-16` | [`WEB-SEC-01`](skills/web-app-standard/references/rules.md#WEB-SEC-01) | `SHOULD` | `M` | `1.1` |
| `WEB-17` | [`WEB-SEC-02`](skills/web-app-standard/references/rules.md#WEB-SEC-02) | `MUST` | `M` | `1.1` |
| `WEB-18` | [`WEB-SEC-03`](skills/web-app-standard/references/rules.md#WEB-SEC-03) | `MUST` | `M` | `1.1` |
| `WEB-19` | [`WEB-SEC-04`](skills/web-app-standard/references/rules.md#WEB-SEC-04) | `MUST` | `M` | `1.1` |
| `WEB-20` | [`WEB-SEC-05`](skills/web-app-standard/references/rules.md#WEB-SEC-05) | `MUST` | `M` | `1.1` |
| `WEB-21` | [`WEB-SEC-06`](skills/web-app-standard/references/rules.md#WEB-SEC-06) | `SHOULD` | `M` | `1.1` |
| `WEB-23` | [`WEB-DATA-01`](skills/web-app-standard/references/rules.md#WEB-DATA-01) | `MUST` | `M` | `1.1` |
| `WEB-24` | [`WEB-DATA-02`](skills/web-app-standard/references/rules.md#WEB-DATA-02) | `SHOULD` | `M` | `1.1` |
| `WEB-25` | [`WEB-DATA-03`](skills/web-app-standard/references/rules.md#WEB-DATA-03) | `MUST` | `M` | `1.1` |
| `WEB-26` | [`WEB-DATA-04`](skills/web-app-standard/references/rules.md#WEB-DATA-04) | `MUST` | `M` | `1.1` |
| `WEB-27` | [`WEB-OPS-01`](skills/web-app-standard/references/rules.md#WEB-OPS-01) | `SHOULD` | `M` | `1.1` |
| `WEB-28` | [`WEB-OPS-02`](skills/web-app-standard/references/rules.md#WEB-OPS-02) | `SHOULD` | `M` | `1.1` |
| `WEB-30` | [`WEB-OPS-03`](skills/web-app-standard/references/rules.md#WEB-OPS-03) | `SHOULD` | `M` | `1.1` |
| `WEB-31` | [`WEB-OPS-04`](skills/web-app-standard/references/rules.md#WEB-OPS-04) | `SHOULD` | `L` | `1.1` |
| `WEB-32` | [`WEB-OPS-05`](skills/web-app-standard/references/rules.md#WEB-OPS-05) | `SHOULD` | `M` | `1.1` |

### 4.8 移动 App 规范（`MOB-*`）

| 旧编号（`v1.1–v3.0`） | `v4.0` 永久编号 | 级别 | `minTier` | 首次引入 |
|---|---|---|---|---|
| `MOB-01` | [`MOB-APP-01`](skills/mobile-app-standard/references/rules.md#MOB-APP-01) | `SHOULD` | `M` | `1.1` |
| `MOB-02` | [`MOB-APP-02`](skills/mobile-app-standard/references/rules.md#MOB-APP-02) | `SHOULD` | `M` | `1.1` |
| `MOB-03` | [`MOB-APP-03`](skills/mobile-app-standard/references/rules.md#MOB-APP-03) | `SHOULD` | `M` | `1.1` |
| `MOB-04` | [`MOB-APP-04`](skills/mobile-app-standard/references/rules.md#MOB-APP-04) | `SHOULD` | `M` | `1.1` |
| `MOB-05` | [`MOB-APP-05`](skills/mobile-app-standard/references/rules.md#MOB-APP-05) | `SHOULD` | `M` | `1.1` |
| `MOB-06` | [`MOB-PRV-01`](skills/mobile-app-standard/references/rules.md#MOB-PRV-01) | `SHOULD` | `M` | `1.1` |
| `MOB-07` | [`MOB-PRV-02`](skills/mobile-app-standard/references/rules.md#MOB-PRV-02) | `MUST` | `M` | `1.1` |
| `MOB-08` | [`MOB-SEC-01`](skills/mobile-app-standard/references/rules.md#MOB-SEC-01) | `MUST` | `M` | `1.1` |
| `MOB-09` | [`MOB-SEC-02`](skills/mobile-app-standard/references/rules.md#MOB-SEC-02) | `SHOULD` | `M` | `1.1` |
| `MOB-10` | [`MOB-SEC-03`](skills/mobile-app-standard/references/rules.md#MOB-SEC-03) | `MUST` | `M` | `1.1` |
| `MOB-11` | [`MOB-SEC-04`](skills/mobile-app-standard/references/rules.md#MOB-SEC-04) | `MUST` | `M` | `1.1` |
| `MOB-12` | [`MOB-UI-01`](skills/mobile-app-standard/references/rules.md#MOB-UI-01) | `MUST` | `M` | `1.1` |
| `MOB-14` | [`MOB-REL-01`](skills/mobile-app-standard/references/rules.md#MOB-REL-01) | `SHOULD` | `M` | `1.1` |
| `MOB-15` | [`MOB-PRV-03`](skills/mobile-app-standard/references/rules.md#MOB-PRV-03) | `MUST` | `M` | `1.1` |
| `MOB-16` | [`MOB-REL-02`](skills/mobile-app-standard/references/rules.md#MOB-REL-02) | `SHOULD` | `M` | `1.1` |
| `MOB-17` | [`MOB-SEC-05`](skills/mobile-app-standard/references/rules.md#MOB-SEC-05) | `SHOULD` | `M` | `2.1` |
| `MOB-18` | [`MOB-UI-02`](skills/mobile-app-standard/references/rules.md#MOB-UI-02) | `SHOULD` | `M` | `2.1` |
