# 05 验证层

> **要点** 契约快照锁死 Schema 防漂移与根级组合器误用，故障注入测试锁死三段式写保护与 `unsettled` 未决账本，实机台账诚实区分已测与 `NOT RUN`。三层验证互不替代。

## <a id="ver-contract"></a>5.1 规格与契约防漂移

- <a id="MCP-VER-01"></a>**SHOULD** `MCP-VER-01` 新增工具或修改已发布工具契约前先填写[工具规格](../assets/tool-spec.md)并归档评审。
- <a id="MCP-VER-02"></a>**MUST** `MCP-VER-02` 工具完整契约（工具名、描述、`inputSchema`、`outputSchema`、安全注解、档位归属及服务说明）全部纳入确定性快照测试，同时由机器检查断言零根级 `oneOf`/`allOf`/`anyOf`（`MCP-TL-15`）；快照仅由显式生成命令更新并逐项审查差异，严禁测试运行时自动覆盖基线。
  - 理由 · 静默漂移的 Schema 会瞬间导致下游大模型客户端报 400 拒收或传错写参数。
- <a id="MCP-VER-03"></a>**MUST** `MCP-VER-03` 正式版（1.0 及以上）同一主版本内对外契约只做向后兼容增量演进（新工具、新可选参数、新返回字段、新错误码）；破坏性变更必须升主版本并附自动生成的新旧对照表。
  - 理由 · 存量提示词、工作流脚本与客户端依赖稳定的工具签名。
- <a id="MCP-VER-04"></a>**SHOULD** `MCP-VER-04` 弃用工具或参数时在描述与用法元工具中标明替代项及移除主版本，并在调用结果 `warnings` 中提示。
- <a id="MCP-VER-05"></a>**MUST** `MCP-VER-05` 用自动化测试穷举核对注册表中每个工具的声明安全级别、MCP 注解（`readOnlyHint` / `destructiveHint`）与宿主实际执行的预览/审批/备份拦截行为严格一致，无任何写工具漏挂写保护流水线。
  - 理由 · 元数据与实际执行分支一旦脱节，高危写工具就会静默绕过人工审批。

## <a id="ver-tests"></a>5.2 离线故障注入测试与单源校验

- <a id="MCP-VER-06"></a>**MUST** `MCP-VER-06` 默认单元与集成测试套件不依赖真实厂商软件或物理设备（采用进程内 Fake Adapter 或本机回环隔离 Worker 夹具）；除直接绑定厂商 DLL 的底层 Adapter 工程外，其余全部核心工程在未安装厂商软件的干净机器与沙箱中均可编译并通过测试。
  - 理由 · 保障 CI 与隔离沙箱中的实现代理在数秒至数分钟内完成高频确定性回归。
- <a id="MCP-VER-07"></a>**MUST** `MCP-VER-07` 凡触及写入流水线或写工具的改动，必须包含覆盖关键失败路径的自动化测试：根级与互斥参数 `INVALID_ARGUMENT`、审批拒绝/超时/无窗口、审批后目标被改触发 `PLAN_STALE`、备份失败触发 `BACKUP_UNAVAILABLE`、派发后超时/崩溃触发 `OUTCOME_UNKNOWN` 且写入 `unsettled` 未决账本、同目标重发被 `SAME_CALL_UNSETTLED` 拦截且无关只读工具仍可用、`workbench:<name>` 凭据全程零明文泄露、客户端断流重发不双写、宿主重启从审计恢复未决账本。
  - 理由 · 工业异常分支在日常顺畅演示中永远走不到，没有故障注入测试就等于在真实事故时裸奔。
- <a id="MCP-VER-08"></a>**SHOULD** `MCP-VER-08` 门禁脚本自动校验单源示例库（`MCP-TL-17`）中的全部示例通过最新 `inputSchema` 校验、仅引用已注册工具名，且面向模型的静态描述文本不含乱码或未替换占位符。

## <a id="ver-real"></a>5.3 实机核对台账

- <a id="MCP-VER-09"></a>**MUST** `MCP-VER-09` 依赖目标工程软件或真实 PLC/设备的原生行为维护实机验证清单，实机测试仅在受控一次性 scratch 项目或试验台架上执行；结果按“目标完整版本号、日期、用例、结论與诊断证据”记入台账，未实测项如实标 `NOT RUN` 并在发布说明中公开列出。
  - 理由 · 杜绝把仅通过 Mock 测试的原生适配能力当成已验证生产能力交付给现场工程师。
- <a id="MCP-VER-10"></a>**SHOULD** `MCP-VER-10` 单源示例库中的每条示例标明验证等级（如“已通过 TIA V19 实机验证”或“仅离线 Schema 与预览验证，原生执行 `NOT RUN`”）。
- <a id="MCP-VER-14"></a>**SHOULD** `MCP-VER-14` 尚未在当前连接的目标版本上完成实机验证的高危能力，在返回结果的 `warnings` 中附带明确提示。

## <a id="ver-evals"></a>5.4 Agent 轨迹评测

- <a id="MCP-VER-11"></a>**SHOULD** `MCP-VER-11` [M+] 维护代表真实工程任务的 Agent 评测集：由程序断言最终工程状态与调用序列（而非采信模型自述），统计首次选对率、调用轮次、上下文 token 消耗与违规拦截率。
- <a id="MCP-VER-12"></a>**SHOULD** `MCP-VER-12` [M+] 评测集拆分为开发集与保留验收集，大改工具描述或目录分档前后对比保留集成功率。
- <a id="MCP-VER-13"></a>**SHOULD** `MCP-VER-13` [L] 包含在工程块注释、变量名中埋入恶意提示注入文本的对抗评测用例，验证模型与宿主防线不会因此执行未授权写入或外带数据。

## <a id="ver-checklist"></a>新增或变更 MCP 工具核对清单

- [ ] 已确认架构档位（Profile A / B），现有工具扩可选参数不足以覆盖需求；按需完成[工具规格](../assets/tool-spec.md)。
- [ ] 动作词已在封闭词表登记（`MCP-TL-05`），命名符合本服务选定的唯一风格（`snake_case` 或 `PascalCase`，`MCP-TL-06`、`MCP-TL-42`），数值参数带单位后缀（`MCP-TL-08`）。
- [ ] `inputSchema` 根为 `type: "object"` 且**无根级 `oneOf`/`allOf`/`anyOf`**（`MCP-TL-14`、`MCP-TL-15`），互斥约束已在宿主准入层校验返回 `INVALID_ARGUMENT`（`MCP-TL-37`）；大列表支持分页（`MCP-TL-26`）。
- [ ] 安全级别与 MCP 注解已在单一注册表显式声明并经一致性测试核对（`MCP-WS-01`、`MCP-VER-05`）。
- [ ] 写工具已接入共享写保护流水线：支持 `dryRun`（`[L]` 默认预览）、签发并复核 `planHash`、500 ms 防误触独立审批、前置可恢复备份、携带 `execution`、敏感口令走 `workbench:<name>`、`OUTCOME_UNKNOWN` 进 `unsettled` 未决账本且禁重放。
- [ ] 错误对象含 `code`、`message`、`retryable`（`MCP-TL-30`），只读失败不返回空结果（`MCP-TL-23`），工程自由文本已剥除控制字符并隔离在数据字段中（`MCP-WS-28`）。
- [ ] 注册的目标版本均有 API 证据（`MCP-ENG-11`、`MCP-ENG-15`），单源示例库已同步更新并通过 Schema 门禁（`MCP-TL-17`）。
- [ ] 契约快照已更新并逐项说明差异（`MCP-VER-02`），失败路径测试全绿（`MCP-VER-07`），实机核对台账已登记或标 `NOT RUN`（`MCP-VER-09`）。

---

[← 上一层：04 工程软件适配层](04-engineering-adapters.md) · [目录](overview.md)
