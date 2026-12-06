# <a id="diag"></a>22 诊断与支持

> **要点** 离线现场没有遥测：靠用户导出的去敏诊断包和诊断编号做支持。

产品常在离线的现场运行，所以默认没有自动数据收集，支持靠用户导出的诊断信息。

- <a id="DSK-DIAG-01"></a>**MUST** `DSK-DIAG-01` 不做自动遥测。确需遥测时只能选择加入（opt-in），附公开的数据清单和关闭开关。
  - 理由 · 未经同意收集数据违反用户信任和法规。
- <a id="DSK-DIAG-02"></a>**SHOULD** `DSK-DIAG-02` [M+] 提供用户导出的诊断包：日志、版本、生效配置及其来源、环境检查结果、最近错误；导出前去敏（GEN-ARC-17），用户可以先预览内容；只保存在本机。
- <a id="DSK-DIAG-03"></a>**SHOULD** `DSK-DIAG-03` [M+] 界面提供“复制诊断信息”：产品版本、操作系统、目标版本、最近一次错误的诊断编号。
- <a id="DSK-DIAG-04"></a>**MUST** `DSK-DIAG-04` 未处理异常写日志并给出诊断编号；崩溃转储只在用户启用后保存在本机，按敏感数据处理，从不自动上传。
  - 理由 · 崩溃转储可能含有内存中的凭据和项目数据。
- <a id="DSK-DIAG-05"></a>**SHOULD** `DSK-DIAG-05` 提供只读自检命令（如 `doctor`），可输出 JSON。
- <a id="DSK-DIAG-06"></a>**SHOULD** `DSK-DIAG-06` [M+] 问题模板要求附诊断编号和诊断包；收到后按 [13.1](../../general-engineering-standard/references/13-defects.md#bugs-triage) 分级。

---

[桌面与本机软件](rules.md) · [通用规范](../../general-engineering-standard/references/contents.md)
