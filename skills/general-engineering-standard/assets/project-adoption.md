# 本项目采用的工程规范

> 模板：可保存为 `docs/standards/README.md` 或独立采用记录，满足 [`GEN-GOV-13`](../references/00-purpose.md#purpose-read) 的冲突裁决栈声明要求。选项来自 [0.1](../references/00-purpose.md#purpose-parts) 和 [0.2](../references/00-purpose.md#purpose-tiers)。复制到项目后删去尖括号中的提示和本段。

状态：<现行、部分过时或历史记录> · 最后核对：<日期>

本项目遵守《工程开发规范》<版本>。本页声明采用范围、组件混合定级、标准冲突裁决顺序及项目长期保留的偏差。

## 采用范围

| 项目 | 选择 | 说明 |
|---|---|---|
| 规范版本 | <通用规范和所用 skill 的版本> | 见 GEN-GOV-07、GEN-META-01 |
| 等级与混合定级 | <S、M、L，或“整体 M，写入审批/在线设备写入按 L”> | 按风险定级（GEN-GOV-01），允许按子域混合定级（GEN-GOV-14） |
| 项目类型 | <适用的项目类型> | `mcp`、`hmi`、`vision`、`dashboard`、`desktop`、`web`、`mobile` |
| 本机软件规则 | <`desktop-app-standard` 中适用的文件> | 在用户或现场机器上运行时采用本机软件、打包和诊断；有桌面界面时采用桌面界面；在 Windows 上运行或构建时采用 Windows 平台 |
| 语言附录 | <L1–L3 中使用的> | L1：C#/.NET；L2：TypeScript/JavaScript；L3：Python |

## 标准冲突裁决顺序（GEN-GOV-13）

发生条文或风格冲突时，严格按以下五级优先级从高到低裁决：

1. **外部契约与安全红线**：已发布的对外协议/工具契约、人员与设备安全不变量；
2. **维护者采纳的 ADR**：`docs/adr/` 或 `docs/standards/decisions/` 中状态为“已采纳”的架构决定；
3. **项目规范**：`docs/standards/` 下针对本项目领域与架构的具体规定；
4. **上游工程开发规范**：所采用版本的 MUST 与 SHOULD（项目类型规范优先于通用规范，但不暗自放宽上游 MUST）；
5. **存量旧文件既有风格**：仅在局部修改存量文件时沿用，新建模块一律服从第 1–4 级。

## 长期偏差登记

对适用等级内 MUST 的例外须写 ADR（GEN-GOV-04）；偏离 SHOULD 写一行理由（0.3）。偏差编号建议使用 `DEV-GEN-nn`、`DEV-MCP-nn`、`DEV-DSK-nn` 等前缀，不与上游永久规则 ID 混用。

| 偏差编号 | 关联上游规则 | 本项目的做法 | 依据（ADR / 说明链接） |
|---|---|---|---|
| `DEV-GEN-01` | `<GEN-...>` | `<本项目的做法>` | `<ADR 或说明链接>` |
