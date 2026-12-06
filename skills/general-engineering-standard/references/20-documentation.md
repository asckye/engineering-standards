# <a id="docs"></a>20 文档

> **要点** 文档只写当前行为，决定写 ADR，数字由生成器产出。

## <a id="docs-structure"></a>20.1 结构与语言

- <a id="GEN-DOC-01"></a>**SHOULD** `GEN-DOC-01` 仓库根有 `README.md`（做什么、怎么安装、怎么用、支持矩阵）；需要时另有 `README.zh-CN.md`。
- <a id="GEN-DOC-03"></a>**SHOULD** `GEN-DOC-03` 每个仓库写明语言政策，并且一个文件只用一种语言。默认：开发文档与用户文档用中文；发布记录、代码注释、面向机器或模型的文本用英文。

## <a id="docs-adr"></a>20.2 ADR

- <a id="GEN-DOC-04"></a>**SHOULD** `GEN-DOC-04` ADR 统一放在 `docs/adr/NNNN-<short-title>.md` 或 `docs/standards/decisions/NNNN-<short-title>.md`（仓库内固定唯一目录并提供索引）；四位递增编号不复用；一页一个决定；字段：状态、日期、决策者、背景、选项、决定、后果、置信度、相关链接。
- <a id="GEN-DOC-05"></a>**SHOULD** `GEN-DOC-05` ADR 只追加：已采纳的不改写正文；决定改变时写新 ADR 取代旧的，两边互链。状态：提议、已采纳、已拒绝、已被 NNNN 取代、已废弃。目录索引列出全部 ADR。

## <a id="docs-generated"></a>20.3 生成文档与示意图

生成文档规则见 [`GEN-PRIN-26`](01-principles.md#principles-truth)。

- <a id="GEN-DOC-12"></a>**SHOULD** `GEN-DOC-12` 架构图与流程示意图做到图文一致、提供无障碍替代文本（alt text），并保留可维护的文本或矢量源码（SVG、Mermaid 或代码生成工具均可），不强制锁死单一绘图器。

## <a id="docs-style"></a>20.4 写作

- <a id="GEN-DOC-08"></a>**SHOULD** `GEN-DOC-08` 按 Microsoft Writing Style Guide：先结论和下一步，短句，常用词；中文用“选择”而不是“点击”，用“你”而不是“您”；中英文与数字之间空一格。
- <a id="GEN-DOC-09"></a>**SHOULD** `GEN-DOC-09` 文档只描述当前行为；历史在 Git 和发布记录中。开发文档开头写状态行（现行、部分过时、历史记录）和最后核对日期。

## <a id="docs-status"></a>20.5 交接、计划与变更记录

- <a id="GEN-DOC-06"></a>**SHOULD** `GEN-DOC-06` [M+] 用户可见的变化当次写入 `CHANGELOG.md` 的 `Unreleased`（Keep a Changelog 格式，英文）。
- <a id="GEN-DOC-11"></a>**SHOULD** `GEN-DOC-11` [M+] `docs/plan/progress.md` 记当前事实（主干提交、进行中的任务、阻塞项）；`docs/plan/plan.md` 记范围、任务状态和放行条件；临时收件箱里的决定当天转写到计划或 ADR。机器地址和进程号从当前环境确认，不从旧文档推断。

---

[← 上一节：19 AI 辅助开发](19-ai.md) · [目录](contents.md) · [下一节：21 界面设计 →](21-ui.md)
