# <a id="adopt"></a>25 在新项目中采用

> **要点** 照黄金路径和模板建项目，半天内可以开工；支持按风险子域混合定级。

S 级小工具只做第 1 步，其余按[任务手册](00c-playbooks.md#play-new)里的简化做法，免 ADR 目录、免 `CHANGELOG.md`、免棘轮硬门禁。

1. 确定等级（S、M、L；需要时按 [`GEN-GOV-14`](00-purpose.md#purpose-tiers) 声明组件混合定级）和项目类型（见 [0.1](00-purpose.md#purpose-parts)），写进 `README.md` 的“工程规范”一行，并启用对应的 skill。
2. 建目录骨架（2.6），加入 `.editorconfig`、`.gitattributes`（`* text=auto eol=lf`）、`core.autocrlf=false`、分析器与格式化配置、中央版本管理和锁文件。
3. [M+] 在 `docs/standards/README.md`（或[项目采用记录](../assets/project-adoption.md)）声明五级标准冲突裁决栈（[`GEN-GOV-13`](00-purpose.md#purpose-read)）与项目偏差编号前缀（如 `DEV-GEN-nn`）。
4. 在 `build-tools/` 建唯一入口，至少提供 `build`、`test`、`check`（合并门，含 `GEN-ENF-04` 棘轮防放宽检查）、`package`。
5. 加入执行机制（[第 24 节](24-enforcement.md)表格中本等级需要的行）：架构测试、仓库检查与棘轮基线、密钥扫描、套件注册表、PR 模板。
6. [M+] 写 `CHANGELOG.md`、`SECURITY.md`、`THIRD-PARTY-NOTICES`，并在 `docs/adr/` 或 `docs/standards/decisions/` 写 ADR 0001“采用工程开发规范 4.0 与项目类型 X”。
7. 写简短的代理说明文件（模板 [T.8](appendix/t-templates.md#tpl-agents)），声明规范版本、等级、三权分立角色约束（[19.1](19-ai.md#ai-roles)）和项目特有红线；复制术语表并补充领域术语。

---

[← 上一节：24 让规则可执行与棘轮门禁](24-enforcement.md) · [目录](contents.md) · [下一节：26 通用检查清单 →](26-checklists.md)
