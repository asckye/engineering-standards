# <a id="enforce"></a>24 让规则可执行与棘轮门禁

> **要点** 能自动检查的就不写成说明文字；棘轮基线只紧不松，“仅评审”的规则是自动化候选。

- <a id="GEN-ENF-01"></a>**SHOULD** `GEN-ENF-01` 每条已发布部分的 MUST 规则在下表中有执行方式；“仅评审”的规则是自动化候选，按出错频率排期自动化。
- <a id="GEN-ENF-02"></a>**MUST** `GEN-ENF-02` [M+] 新检查引入时为存量问题建基线（棘轮），只拦截新增，基线只减不增。
  - 理由 · 没有基线，新检查要么阻塞所有人，要么被直接关掉。
- <a id="GEN-ENF-03"></a>**SHOULD** `GEN-ENF-03` [M+] 仓库提供 PR 模板（勾选本节评审项）和 `CODEOWNERS`（门禁脚本、棘轮基线与安全关键目录须经维护者评审）。
- <a id="GEN-ENF-04"></a>**MUST** `GEN-ENF-04` [M+] 建立防放宽棘轮门禁（`check-loosening` / `check-ratchet`）：将每个注册测试套件的最低通过数、最大跳过数、静态分析警告基线与吞异常（`swallow`）计数基线纳入机器检查；任何删减断言、调低通过下限、调高跳过/警告上限或改动门禁脚本，须附独立的维护者批准记录（`GEN-GOV-06`），严禁实现代理自行放宽。
  - 理由 · 多代理协作中若无防放宽棘轮，局部改动极易通过跳过用例或放宽阈值掩盖回归。

| 机制 | 覆盖的 MUST | 何时拦截 |
|---|---|---|
| 编译器、分析器、`.editorconfig`、`BannedApiAnalyzers` | GEN-CODE-04–07、GEN-CODE-10、GEN-QUAL-15、GEN-ERR-04、GEN-SEC-12、GEN-SEC-36、GEN-SEC-39 的随机数部分（需启用 GEN-SEC-29）、MCP-WS-33、MCP-ENG-16；语言附录 | 构建 |
| 架构测试（工程或包依赖） | GEN-ARC-01、GEN-ARC-03、GEN-DEP-07、MCP-ENG-01、MCP-ENG-02、MCP-ENG-13 | 合并门 |
| 仓库检查与防放宽棘轮（`build-tools`） | GEN-META-01、GEN-GOV-06、GEN-GOV-13、GEN-ENF-02、GEN-ENF-04、GEN-TST-09、GEN-QUAL-19、GEN-AI-04、GEN-GIT-07、GEN-DEP-02、GEN-DEP-03、GEN-DEP-06、GEN-DEP-14、GEN-BLD-14、MCP-TL-05、MCP-TL-06、MCP-TL-08、MCP-TL-15、MCP-TL-17、MCP-WS-01、MCP-WS-03、MCP-VER-05 | 合并门 |
| 密钥扫描 | GEN-SEC-22、GEN-DAT-07、GEN-AI-15 | 提交前与推送 |
| 契约快照 | GEN-PRIN-25、GEN-MIG-01、GEN-MIG-02、MCP-PRO-02、MCP-PRO-03、MCP-PRO-05、MCP-PRO-06、MCP-TL-12、MCP-TL-14、MCP-TL-21、MCP-TL-26、MCP-TL-30、MCP-WS-05、MCP-WS-17、MCP-WS-18、MCP-WS-19、MCP-VER-02、MCP-VER-03 | 合并门 |
| 失败路径与故障注入测试 | GEN-PRIN-05、GEN-PRIN-21、GEN-ARC-05、GEN-ARC-14、GEN-ARC-15、GEN-ERR-01、GEN-ERR-06–08、GEN-ERR-10、GEN-ERR-13、GEN-ERR-14、GEN-ERR-16、GEN-ERR-18、GEN-ERR-21、GEN-ERR-22、GEN-SEC-03–10、GEN-SEC-13、SEC-14、SEC-15、SEC-16、SEC-17、GEN-SEC-20、GEN-SEC-23、GEN-SEC-24、GEN-SEC-38、DAT-02、DAT-03、GEN-DAT-10、GEN-AI-22、GEN-AI-23、GEN-MIG-04、MCP-PRO-08、MCP-PRO-09、MCP-PRO-11–13、MCP-PRO-16、MCP-PRO-18、MCP-PRO-20、MCP-PRO-21、MCP-PRO-23、MCP-PRO-26、MCP-TL-18、MCP-TL-23、MCP-TL-34、MCP-TL-37、MCP-TL-45、MCP-WS-04、MCP-WS-06–08、MCP-WS-10、MCP-WS-11、MCP-WS-13–15、MCP-WS-20、MCP-WS-22–32、MCP-WS-34、MCP-WS-37、MCP-WS-39、MCP-WS-41、MCP-WS-43–45、MCP-ENG-05–11、MCP-ENG-26、MCP-VER-06、MCP-VER-07、WEB-14、WEB-17–20 | 合并门 |
| 测试基础设施（禁网、注入时钟、快照不自动接受） | GEN-TST-05、GEN-TST-06、GEN-TST-08 | 合并门 |
| 界面测试 | GEN-UI-10、GEN-UI-13、GEN-UI-16、GEN-UI-17、GEN-UI-19、GEN-UI-24、UI-25、GEN-UI-32、GEN-UI-39、MCP-WS-09、WEB-03、MOB-12 | 合并门 |
| 发布门 | GEN-PRIN-03（生成“未验证”清单）、GEN-BLD-07、GEN-BLD-12、GEN-DEP-10、MIG-05、GEN-TST-13、MCP-VER-09、WEB-23 | 发布 |
| 硬件在环与实机清单 | IND-01–03、IND-05、IND-09、IND-14–17、IND-20、IND-30、IND-34、IND-40、IND-42、MCP-ENG-03、MCP-ENG-04、MCP-ENG-14、WEB-25 | 发布前 |
| 验收记录与上线清单（26.3） | GEN-ACC-01、GEN-ACC-02、GEN-ACC-06、GEN-ACC-08、GEN-OPS-03、GEN-OPS-05、GEN-OPS-12、GEN-OPS-16、IND-44–46、GEN-DAT-08、GEN-DAT-10、GEN-SEC-41 | 上线前 |
| 代理配置核对 | GEN-AI-18 | 项目建立和换服务时 |
| 定期演练记录 | GEN-OPS-13、GEN-OPS-14 | 按周期 |
| 事故和变更记录 | GEN-OPS-07、GEN-OPS-18、GEN-OPS-24、GEN-OPS-25 | 事故后复盘、变更时 |
| 退役清单（26.4） | GEN-EOL-08、GEN-EOL-09 | 退役时 |
| 仅评审（自动化候选） | GEN-GOV-04、GEN-GOV-05、GEN-BLD-01、DAT-06、PKG-04、GEN-PRIN-01、GEN-PRIN-04、GEN-PRIN-06、GEN-PRIN-09、GEN-PRIN-14、GEN-PRIN-22、GEN-QUAL-17、GEN-BUG-02、GEN-BUG-04、GEN-BUG-05、GEN-REV-01、GEN-REV-05、GEN-REV-07、GEN-TST-01、GEN-GIT-03、GEN-AI-10–13、GEN-AI-17、GEN-AI-21、GEN-CFG-03、GEN-CFG-06、WIN-13、GEN-ERR-23、WIN-15、GEN-I18N-03、DIAG-01、DIAG-04、GEN-ARC-04、GEN-ARC-07、GEN-ARC-12、GEN-ARC-17、GEN-SEC-19、GEN-SEC-35、GEN-SEC-37、GEN-SEC-39 的比较部分、GEN-CODE-15–17、IND-26–28、IND-32、IND-36、MCP-ENG-15、DSK-02、DSK-09、WEB-08、WEB-13、WEB-26、MOB-07、MOB-08、MOB-10、MOB-11、MOB-15 | 评审；按出错频率排期自动化 |

[视觉](../../machine-vision-standard/references/rules.md)和[大屏](../../dashboard-standard/references/rules.md)（草稿）的 MUST：运行行为按各自的发布清单核对，设计和流程类的在评审中核对。

---

[← 上一节：23 完成定义](23-definition-of-done.md) · [目录](contents.md) · [下一节：25 在新项目中采用 →](25-adoption.md)
