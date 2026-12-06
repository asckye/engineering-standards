# 工具规格：`<工具名>`

> 模板：[MCP-VER-01](../references/05-verification.md#ver-contract)。新增工具或修改已发布工具契约前填写。复制后删去尖括号中的提示和本段。

| 项 | 内容 |
|---|---|
| 工具名 | <符合 `MCP-TL-05`、`MCP-TL-06`、`MCP-TL-42`（服务内统一 `snake_case` 或 `PascalCase`）的名称> |
| 架构档位与目录分档 | <Profile A / Profile B；`lite` 默认精简档或 `full` 领域扩展档（`MCP-TL-16`）> |
| 安全级别 | <`ReadOnly`、`Local`、`Write`、`Destructive`、`ExecuteCode`、`SystemConfig` 或 `OnlineDevice`（`MCP-WS-01`）> |
| MCP 注解 | `readOnlyHint` = <?> · `destructiveHint` = <?> · `idempotentHint` = <?> · `openWorldHint` = <?> |
| 支持的目标版本 | <每个目标版本的 API 证据编号（`MCP-ENG-11`、`MCP-ENG-15`）> |
| 状态 | <提议、已实现或已弃用> |

## 解决什么任务

<从工程师与模型的角度一句话写清：什么情况下调用，期望得到什么；现有工具加可选参数为何不够用。>

## 输入（禁止根级 `oneOf`/`allOf`/`anyOf`，见 `MCP-TL-15`）

| 参数 | 类型 | 必填 | 默认值 | 说明（含单位后缀、互斥关系、是否支持 `workbench:<name>` 引用） |
|---|---|---|---|---|
| <名称> | <类型> | <是/否> | <默认值> | <说明> |

- 宿主准入层确定性校验项（`MCP-TL-15`、`MCP-TL-37`）：<互斥参数组、条件必填、路径边界>

## 输出

- `outputSchema` 与统一信封字段：<结构，含回显目标身份 `MCP-TL-18`>
- 大结果控制：<`limit` 默认值与上限、不透明游标或导出句柄（`MCP-TL-25`、`MCP-TL-26`）>

## 错误映射

| 错误码 | 触发条件 | `execution`（写工具） | `retryable` | 给模型的下一步英文指引 |
|---|---|---|---|---|
| <错误码> | <条件> | <`not_started`/`rolled_back`/`partial`/`unknown`> | <`true`/`false`> | <指引> |

## 写入保护设计（`ReadOnly` 与 `Local` 工具删去本节）

- 默认模式：<`[L]` 默认 `dryRun = true` 只读预览（`MCP-WS-05`）>
- `planHash` 绑定内容：<目标身份、受影响对象状态指纹、去敏参数摘要、输入文件 SHA-256（`MCP-WS-13`、`MCP-WS-37`）>
- 独立审批展示：<工具名、目标工程/设备、差异清单；500 ms 防误触与回车不批准（`MCP-WS-09`）>
- 前置备份：<备份目录与校验方式；不支持备份时如何报 `BACKUP_UNAVAILABLE`（`MCP-WS-27`）>
- 凭据隔离：<是否涉及 `workbench:<name>` 派发期替换（`MCP-WS-45`）>
- 原生回滚与未决结算：<是否支持原生事务（`MCP-ENG-14`）；派发中断如何进 `unsettled` 未决账本及是否支持确定性只读回读结算（`MCP-WS-21`、`MCP-WS-23`）>

## 适配层实现要点

- 调用的原生 API：<完整类型与方法签名；API 证据笔记编号>
- 进程隔离与单元线程：<Worker STA / MTA 亲和要求（`MCP-ENG-02`、`MCP-ENG-03`）>
- 超时类别与进度：<所属超时档位（`MCP-ENG-08`）；进度推送方式>

## 验证计划

- 契约与单源示例：<快照更新与 `MCP-TL-17` 单源示例条目>
- 离线故障注入测试：<`INVALID_ARGUMENT`、`PLAN_STALE`、`BACKUP_UNAVAILABLE`、`OUTCOME_UNKNOWN` + `SAME_CALL_UNSETTLED`（`MCP-VER-07`）>
- 实机验证：<scratch 项目上的验证步骤与台账条目（`MCP-VER-09`）>
