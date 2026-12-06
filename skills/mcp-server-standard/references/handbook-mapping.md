# 与工程开发规范 1.1 及 2.x/3.0 的对照

本表记录工程开发规范 `1.1`（领域 A `MCP-*` 与领域 C `VND-*`）经 `2.x/3.0` 草稿（`PRO-*`、`TL-*`、`WS-*`、`ENG-*`、`VER-*`）演进至 `4.0` 正式版（`MCP-<域>-nn`）的完整映射。机器可读映射见仓库根 `manifest/rule-index.json` 与 `MIGRATION-v4.md`。

## 领域 A：MCP 服务（1.1 → 3.0 → 4.0）

| 1.1 规则 | 3.0 编号 | 4.0 永久编号 | 4.0 主要演进 |
|---|---|---|---|
| `MCP-01` | `PRO-01`、`PRO-02`、`PRO-24` | `MCP-PRO-01`、`MCP-PRO-02`、`MCP-PRO-24` | 对齐 MCP `2026-07-28`，同时明确 `2025-06-18` 向后兼容握手协商要求 |
| `MCP-03` | `PRO-05` | `MCP-PRO-05` | 协议层故障与业务工具错误双通道保持 MUST |
| `MCP-04` | `PRO-08`–`PRO-10` | `MCP-PRO-08`–`MCP-PRO-10`、`MCP-PRO-25`、`MCP-PRO-26` | 拆分为 Profile A（无状态包装）与 Profile B（有状态工程宿主）双轨制；Profile B 允许显式生命周期会话并在 HTTP 下强制会话路由亲和 |
| `MCP-05` | `TL-13` | `MCP-TL-13` | 补充声明架构档位 |
| `MCP-07` | `TL-05`、`TL-06`、`TL-42` | `MCP-TL-05`、`MCP-TL-06`、`MCP-TL-42` | 命名预设放宽为同一服务内统一选 `snake_case` 或 `PascalCase` 二选一，严禁破坏性改名 |
| `MCP-08` | `TL-05`、`TL-07` | `MCP-TL-05`、`MCP-TL-07` | 保持封闭动作词表 |
| `MCP-09` | `TL-10`、`TL-11` | `MCP-TL-10`、`MCP-TL-17` | 单源示例库升格为 `MCP-TL-17` MUST |
| `MCP-10` | `TL-12` | `MCP-TL-12` | 防工具投毒保持 MUST NOT |
| `MCP-11` | `TL-14`、`TL-15`、`TL-37` | `MCP-TL-14`、`MCP-TL-15`、`MCP-TL-37`、`MCP-TL-43` | 根级 Schema 禁 `oneOf`/`allOf`/`anyOf` 独立为 `MCP-TL-15` MUST NOT，宿主准入层先于 SDK 校验返回 `INVALID_ARGUMENT` |
| `MCP-12` | `TL-08`、`TL-09`、`TL-15`、`TL-41` | `MCP-TL-08`、`MCP-TL-09`、`MCP-TL-41`、`MCP-TL-43` | 字段风格允许全服务统一 `camelCase` 或 `snake_case`；单位后缀保持 MUST |
| `MCP-13` | `TL-08`、`TL-16` | `MCP-TL-08`、`MCP-TL-44` | 原 `TL-16` 移至 `MCP-TL-44` |
| `MCP-14` | `TL-17`、`TL-18`、`TL-26`、`TL-40` | `MCP-TL-45`、`MCP-TL-18`、`MCP-TL-26`、`MCP-TL-40` | 写工具每次显式传目标限定为 Profile A（`MCP-TL-45`），Profile B 回显会话绑定目标（`MCP-TL-18`） |
| `MCP-15` | `TL-19` | `MCP-TL-19` | 无 |
| `MCP-16` | `TL-20`、`TL-21` | `MCP-TL-20`、`MCP-TL-21` | 无 |
| `MCP-18` | `WS-17`–`WS-20` | `MCP-WS-17`–`MCP-WS-20` | 保持证据导向的 `execution` 闭集与 `OUTCOME_UNKNOWN` 绑定 |
| `MCP-19` | `TL-29`、`TL-30`、`TL-36`、`TL-39` | `MCP-TL-29`、`MCP-TL-30`、`MCP-TL-36`、`MCP-TL-39` | 错误码集补充 `BACKUP_UNAVAILABLE`、`SAME_CALL_UNSETTLED` |
| `MCP-20` | `TL-31`、`TL-43` | `MCP-TL-31` | 合并无内部敏感信息与下一步英文指引于 `MCP-TL-31` |
| `MCP-21` | `TL-32`、`TL-36` | `MCP-TL-32`、`MCP-TL-36` | 无 |
| `MCP-22` | `WS-01`、`WS-02` | `MCP-WS-01`、`MCP-WS-02` | 无 |
| `MCP-23` | `WS-04`、`WS-05` | `MCP-WS-04`、`MCP-WS-05` | `[L]` 级写工具恢复默认只读预览（`dryRun`） |
| `MCP-24` | `WS-06` | `MCP-WS-06` | 无 |
| `MCP-25` | `WS-07`、`WS-09`、`WS-11`、`WS-12` | `MCP-WS-07`、`MCP-WS-09`、`MCP-WS-11`、`MCP-WS-12` | 强化 500 ms 防误触、回车永不批准、禁“全部批准” |
| `MCP-26` | `WS-13`、`WS-37` | `MCP-WS-13`、`MCP-WS-37` | 三段式写保护绑定目标指纹与输入文件 SHA-256 |
| `MCP-29` | `TL-25` | `MCP-TL-25` | 无 |
| `MCP-30` | `TL-26`、`TL-40` | `MCP-TL-26`、`MCP-TL-40` | 无 |
| `MCP-31` | `TL-28` | `MCP-TL-28` | 无 |
| `MCP-33` | `ENG-11` | `MCP-ENG-11` | 无 |
| `MCP-34` | `TL-03`、`TL-04` | `MCP-TL-03`、`MCP-TL-16` | 升级为 `MCP-TL-16`：80+ 工具目录 `lite` 分档、`FindTools`/`GetToolUsage`/`CallTool` 桥接与 `tools/list` 字节预算 |
| `MCP-35` | `TL-35` | `MCP-TL-35` | 无 |
| `MCP-36` | `PRO-14`、`PRO-15` | `MCP-PRO-14`、`MCP-PRO-15` | 无 |
| `MCP-37` | `VER-02` | `MCP-VER-02` | 增加零根级组合器机器检查 |
| `MCP-38` | `TL-11`、`VER-10` | `MCP-TL-17`、`MCP-VER-10` | 单源示例库升为 MUST |
| `MCP-39` | `VER-08` | `MCP-VER-08` | 无 |
| `MCP-41` | `VER-11`、`VER-12` | `MCP-VER-11`、`MCP-VER-12` | 无 |
| —（2.x 新增） | `WS-21`–`WS-24`、`WS-41` | `MCP-WS-21`–`MCP-WS-24`、`MCP-WS-41` | **重大纠偏**：废除粗暴全会话锁死，改为持久化 `unsettled` 调用级未决账本（`SAME_CALL_UNSETTLED` + `UNSETTLED_CALLS` 保存告警）与可选确定性只读回读结算 |
| —（4.0 新增） | — | `MCP-WS-45` | 新增工作台凭据符号引用（`workbench:<name>`）与最终派发期内存替换标准件 |

## 领域 C：工程软件自动化（1.1 → 3.0 → 4.0）

| 1.1 规则 | 3.0 编号 | 4.0 永久编号 | 4.0 主要演进 |
|---|---|---|---|
| `VND-01` | `ENG-01`、`ENG-02` | `MCP-ENG-01`、`MCP-ENG-02` | 明确 Host 与原生 SDK Worker 强制进程隔离，Worker 崩溃不丢未决审计 |
| `VND-02` | `ENG-03` | `MCP-ENG-03` | 强化 STA/MTA 套间线程亲和，严禁 `Task.Run` 跨线程抛送 COM 对象 |
| `VND-03` | `ENG-04` | `MCP-ENG-04` | 无 |
| `VND-06` | `ENG-13` | `MCP-ENG-13` | 明确多目标版本 SDK 独立编译与禁入库厂商 DLL |
| `VND-07`、`VND-08` | `ENG-12` | `MCP-ENG-12` | 无 |
| `VND-09` | `ENG-14` | `MCP-ENG-14` | 无 |
| `VND-10` | `ENG-18` | `MCP-ENG-18` | 无 |
| `VND-11` | `ENG-16` | `MCP-ENG-16` | 推荐 `BannedApiAnalyzers` 静态拦截隐式副作用 API |
| `VND-12` | `ENG-17`、`ENG-26` | `MCP-ENG-17`、`MCP-ENG-26` | 无 |
| `VND-13` | `ENG-15` | `MCP-ENG-15` | 标为 `[L]` MUST |

---

[目录](overview.md)
