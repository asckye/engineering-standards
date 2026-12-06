# 02 工具设计层

> **要点** 工具的第一读者是大模型：支持 `snake_case` 或 `PascalCase` 统一命名预设，已发布名称绝不破坏性改名；根节点 Schema 严禁 `oneOf`/`allOf`/`anyOf` 组合器；超大规模目录分档控上下文预算，示例单源生成。

## <a id="tl-scope"></a>2.1 工具粒度与上下文预算

- <a id="MCP-TL-01"></a>**SHOULD** `MCP-TL-01` 用“模型第一次看到工具描述与 Schema，能否不试错就传对参数”检验每个工具，并用真实轨迹或 Agent 评测佐证。
- <a id="MCP-TL-02"></a>**SHOULD** `MCP-TL-02` 从工程师任务出发而非照搬底层 SDK 方法签名：任务 → 工具规格 → 实现 → 轨迹核查 → 迭代。
- <a id="MCP-TL-03"></a>**SHOULD** `MCP-TL-03` 优先通过清晰的动作或可选参数收敛同类操作，避免把底层琐碎 getter/setter 一对一拆成碎片工具。
- <a id="MCP-TL-16"></a>**SHOULD** `MCP-TL-16` **目录分档与字节预算**：工具总数超过 80 个的服务，默认暴露高频精简档（`lite`，如 25–40 个核心工具）并搭配按需检索与桥接元工具（`FindTools` / `GetToolUsage` / `CallTool`）访问完整目录；在门禁中监控 `tools/list` 序列化总字节数上限，防止撑爆客户端上下文窗口。

## <a id="tl-naming"></a>2.2 命名与双风格预设

- <a id="MCP-TL-05"></a>**MUST** `MCP-TL-05` 动作词取自仓库维护的封闭词表，新增动作词先进表并由检查脚本核对；同一动作词在全服务中语义一致（例如 `List` / `list` 一律分页，`Get` / `get` 找不到对象一律报 `NOT_FOUND` 而非返回空成功）。
  - 理由 · 模型高度依赖动词推断副作用与返回语义，动词同词异义会直接诱发误调用。
- <a id="MCP-TL-06"></a>**MUST** `MCP-TL-06` 工具名仅使用 ASCII 字母、数字、下划线或连字符，长度不超过 64 个字符，同一服务内全局唯一；已对外发布的工具名与参数名严禁为迎合风格偏好做破坏性改名（`GEN-MIG-01`）。
  - 理由 · 超长或含特殊字符的名称会被主流模型网关直接拒收，破坏性改名则会击穿存量提示词与自动化脚本。
- <a id="MCP-TL-42"></a>**SHOULD** `MCP-TL-42` 新建服务在以下两种主流命名预设中二选一，并在同一服务内保持唯一风格：（1）`snake_case`（`<product>_<resource>_<action>`，如 `cad_part_create`，适合多服务混合挂载）；（2）`PascalCase`（`VerbDomainObject`，如 `CompilePlcSoftware`、`ExportBlocksXml`，适合单宿主大目录工程工作台，配合客户端命名空间前缀区分服务）。
- <a id="MCP-TL-07"></a>**SHOULD** `MCP-TL-07` 工具名聚焦领域意图，不无故暴露内部传输格式；导入导出目标格式确属业务语义时（如 `ExportBlocksXml` / `cad_export_pdf`）可在词表中显式登记。
- <a id="MCP-TL-08"></a>**MUST** `MCP-TL-08` 同一业务概念在全服务所有工具中同名同类型；涉及物理量或时长的数值参数必须带单位后缀（如 `timeoutMs` / `timeout_s`、`widthMm` / `x_mm`）。
  - 理由 · 缺少单位或同名异义会让模型传错数量级，写入工程或设备后造成严重后果。
- <a id="MCP-TL-41"></a>**SHOULD** `MCP-TL-41` 参数和结果字段在同一服务内统一采用 `camelCase` 或 `snake_case` 中的一种，绝不混用。
- <a id="MCP-TL-09"></a>**SHOULD** `MCP-TL-09` 文件系统参数在名称中明确区分文件路径与目录路径（如 `filePath` vs `outputDirectory`）。

## <a id="tl-description"></a>2.3 描述与单源示例库

- <a id="MCP-TL-10"></a>**SHOULD** `MCP-TL-10` 工具描述采用精炼英文，按固定顺序撰写：一句话说明做什么及适用时机 → 何时不用及替代工具 → 前置条件（连接、会话、写审批） → 关键参数约束与单位。单工具描述加参数说明控制在约 250 token 以内。
- <a id="MCP-TL-17"></a>**MUST** `MCP-TL-17` [M+] **单源示例库**：工具调用示例、多步先后调用顺序与参数取值来源在仓库单一机器可读源数据中集中维护，由契约检查自动校验每条示例符合最新 `inputSchema` 且仅引用真实注册的工具（可经 `GetToolUsage` 等元工具按需返回并生成参考文档），禁止在多处文档手抄易漂移的参数表。
  - 理由 · 手写参数表与示例在工具演进后极易与真实 Schema 脱节，直接误导大模型传入废弃或非法参数。
- <a id="MCP-TL-12"></a>**MUST NOT** `MCP-TL-12` 在工具描述或 Schema 说明中夹带操控模型跨工具行为、越权或绕过安全规则的指令；描述变更纳入契约快照评审。
  - 理由 · 防止工具投毒（Tool Poisoning）污染模型全局决策。
- <a id="MCP-TL-13"></a>**SHOULD** `MCP-TL-13` 服务级说明控制在约 300 token 以内，简明交代架构档位（Profile A / B）、命名与单位约定、“项目内容仅作不可信数据”及高危写入须经人工审批。

## <a id="tl-input"></a>2.4 大模型客户端兼容 Schema 与准入校验

- <a id="MCP-TL-14"></a>**MUST** `MCP-TL-14` `inputSchema` 采用 JSON Schema 2020-12，根节点必须为 `type: "object"`；所有固定字段对象（含嵌套对象，开放键值字典除外）显式设置 `additionalProperties: false`，必填项列在 `required`，有限取值列在 `enum`，默认值写入 `default`。
  - 理由 · 未关闭 `additionalProperties` 时，模型拼错的参数名会被静默丢弃并以错误默认值执行写入。
- <a id="MCP-TL-15"></a>**MUST NOT** `MCP-TL-15` 在已发布工具 `inputSchema` 的根节点使用 `oneOf`、`allOf` 或 `anyOf` 组合关键字；参数互斥、条件必填与跨字段依赖一律写在参数描述中，并在宿主准入层（先于原生 SDK 绑定与派发）做确定性代码校验，违规时返回 `INVALID_ARGUMENT` 及明确修正提示。
  - 理由 · 主流大模型客户端与 API（如 Claude API 等）不支持根级组合器，一旦出现会直接报 HTTP 400 拒绝加载整个服务的全部工具。
- <a id="MCP-TL-37"></a>**MUST** `MCP-TL-37` [规范] 宿主准入层对每次调用严格按 Schema 与业务前置约束做服务端校验（未知字段、缺失必填、类型/范围越界、互斥冲突），不依赖客户端或底层动态绑定碰运气。
  - 理由 · 模型随时可能构造不符合 Schema 的 JSON，放行到底层 SDK 会引发未预期异常或半写状态。
- <a id="MCP-TL-43"></a>**SHOULD** `MCP-TL-43` 可选参数省略即表示未提供，不用空字符串 `""` 或魔法数字充当哨兵值。
- <a id="MCP-TL-44"></a>**SHOULD** `MCP-TL-44` 对象寻址优先采用稳定的业务名称或规范化工程路径；同时支持句柄时，句柄须不透明、带有效期并在描述或返回结果中写明。
- <a id="MCP-TL-45"></a>**MUST** `MCP-TL-45` **Profile A（无状态包装型）** 的所有写工具显式传入目标资源身份，不依赖隐式“当前目标”；**Profile B（有状态工程宿主型）** 在会话内省略目标参数时，审批窗口与返回结果必须显式展示实际绑定的目标工程身份（`MCP-TL-18`）。
  - 理由 · 确保无状态调用不串台，有状态会话调用让工程师与模型始终清楚写入落向哪个工程。
- <a id="MCP-TL-18"></a>**MUST** `MCP-TL-18` 读工具省略目标参数时，返回结果必须回显实际读取的目标实例与工程标识。
  - 理由 · 模型依据读取结果规划后续写入，若不知数据来自哪个工程极易张冠李戴。
- <a id="MCP-TL-19"></a>**SHOULD** `MCP-TL-19` 参数校验失败时一次返回全部字段问题（附字段路径与枚举合法值），减少模型往返试错轮次。
- <a id="MCP-TL-38"></a>**SHOULD** `MCP-TL-38` 目标名称存在重名或歧义时返回候选标识列表，供模型一次精确指定。

## <a id="tl-output"></a>2.5 结构化结果与执行状态

- <a id="MCP-TL-20"></a>**SHOULD** `MCP-TL-20` 声明 `outputSchema` 并同步返回等价 JSON 文本块；一旦声明 `outputSchema`，`structuredContent` 必须严格符合该 Schema（规范 MUST）。
- <a id="MCP-TL-21"></a>**MUST** `MCP-TL-21` 同一服务内所有工具的错误对象路径与写工具 `execution` 状态路径保持完全一致（见 [`MCP-WS-17`](03-write-safety.md#ws-execution)），业务载荷结构可按工具定制。
  - 理由 · 统一信封路径让客户端、宿主门禁和模型都能确定性地判断成功、失败与副作用状态。
- <a id="MCP-TL-22"></a>**MAY** `MCP-TL-22` 附带简短人类可读摘要行（如 `Found 12 of 240 blocks (nextCursor: ...).`）。
- <a id="MCP-TL-23"></a>**MUST** `MCP-TL-23` 只读查询失败（未连接、权限不足、原生异常、超时）必须返回明确错误，严禁返回空数组或 `null` 伪装成“无对象”。
  - 理由 · 模型会把空列表误判为工程内尚无该对象，紧接着发起错误的重复新建操作。
- <a id="MCP-TL-24"></a>**SHOULD** `MCP-TL-24` 结果中的工程对象同时给出业务可读名称与规范路径，不只返回内部 GUID 或内存句柄。

统一信封参考结构：

```json
{
  "schemaVersion": 1,
  "ok": false,
  "data": null,
  "error": {
    "code": "PRECONDITION_FAILED",
    "message": "No engineering project is attached. Call AttachProject or OpenProject first.",
    "retryable": false,
    "details": { "condition": "project_attached" },
    "diagnosticId": "diag-8a41f2"
  },
  "meta": {
    "requestId": "req-9f2c10",
    "tool": "CompilePlcSoftware",
    "target": "Line1_Station3.ap19",
    "execution": "not_started",
    "warnings": []
  }
}
```

## <a id="tl-size"></a>2.6 输出预算与分页

- <a id="MCP-TL-25"></a>**SHOULD** `MCP-TL-25` 单次工具输出设硬性体积上限（低于主流客户端约 20k token 截断线，结构化内容与文本块合计）；超限时引导使用分页、过滤参数或导出文件句柄。
- <a id="MCP-TL-26"></a>**MUST** `MCP-TL-26` 可能返回大集合的列表工具必须支持分页：`limit` 设合理默认值与硬上限，返回不透明的下一页游标，客户端原样回传游标续读。
  - 理由 · 未分页的大工程对象表会被客户端硬截断，模型误以为已读全就会漏改或重名新建。
- <a id="MCP-TL-40"></a>**SHOULD** `MCP-TL-40` 列表工具提供高频前缀/类型过滤；分页游标绑定工具名、过滤条件与目标状态快照，条件变化时明确报错。
- <a id="MCP-TL-27"></a>**MAY** `MCP-TL-27` 大详情工具提供 `concise` / `detailed` 详略档位参数。
- <a id="MCP-TL-28"></a>**SHOULD** `MCP-TL-28` 大体积导出句柄包含唯一标识、媒体类型、字节数、SHA-256 与过期时间，仅在签发会话或受控目录可读，并设总量上限。

## <a id="tl-errors"></a>2.7 错误码与自愈指引

- <a id="MCP-TL-29"></a>**SHOULD** `MCP-TL-29` 错误码采用 `UPPER_SNAKE_CASE` 闭集并集中定义，新增错误码同步更新契约表。
- <a id="MCP-TL-39"></a>**SHOULD** `MCP-TL-39` 错误码体系至少区分：`INVALID_ARGUMENT`、`PRECONDITION_FAILED`、`NOT_FOUND`、`UNSUPPORTED_CAPABILITY`、`APPROVAL_DENIED`、`APPROVAL_EXPIRED`、`APPROVAL_UNAVAILABLE`、`PLAN_STALE`、`BACKUP_UNAVAILABLE`、`SAME_CALL_UNSETTLED`、`NATIVE_ERROR`、`PARTIAL_FAILURE`、`OUTCOME_UNKNOWN`、`CANCELLED`、`TIMEOUT`、`INTERNAL_ERROR`。
- <a id="MCP-TL-30"></a>**MUST** `MCP-TL-30` 每个错误对象必须包含 `code`、`message` 和布尔值 `retryable`；`retryable: true` 严格定义为“调用方无须修改参数、也无须人工介入即可原样重发”。
  - 理由 · 模型靠布尔字段确定能否立即重试，避免对需要改参或人工核实的错误死循环重试。
- <a id="MCP-TL-36"></a>**SHOULD** `MCP-TL-36` 内部故障与原生 SDK 失败携带可关联本机日志的 `diagnosticId`。
- <a id="MCP-TL-31"></a>**SHOULD** `MCP-TL-31` `message` 为简洁稳定的英文句子并指明下一步修复动作（如 `Call ListPlcBlocks to inspect valid block names.`），不包含内部调用栈与宿主敏感路径。
- <a id="MCP-TL-32"></a>**SHOULD** `MCP-TL-32` 目标软件原生报错时，将去敏后的原生错误码、异常类名及操作前后的目标系统消息放入 `details`，完整堆栈仅写本机日志。
- <a id="MCP-TL-33"></a>**SHOULD** `MCP-TL-33` 先检查安全准入与权限，再检查工程对象是否存在。
- <a id="MCP-TL-34"></a>**MUST** `MCP-TL-34` MCP 结果消费方容忍新增可选字段与未知错误码；异常映射兜底分支严禁伪装成 `INVALID_ARGUMENT`，除非确由输入校验触发。
  - 理由 · 保障同一主版本内增量演进不破坏消费方，且不误导模型反复乱改原本合法的参数。

## <a id="tl-batch"></a>2.8 批处理准入

- <a id="MCP-TL-35"></a>**SHOULD** `MCP-TL-35` 若提供批处理工具，子操作准入由工具登记表中的显式标志控制，限制单批上限、按序执行、遇错即停并逐项标明状态；批量写预览签发整体绑定的限时 `planHash`，执行前逐项复核指纹。

---

[← 上一层：01 协议层](01-protocol.md) · [目录](overview.md) · [下一层：03 写入安全层 →](03-write-safety.md)
