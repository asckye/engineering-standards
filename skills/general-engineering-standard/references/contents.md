# 通用规范

所有项目都适用的规范：架构分层、代码与并发、错误处理与未决账本、安全与密码学、测试与棘轮门禁、依赖、构建与发布、验收交付、运行运维、退役、开发流程和多 AI 代理协作。每类项目专属的规则在各自的 skill，见 [0.1](00-purpose.md#purpose-parts)。代码质量与真实目标正确性第一，流程按项目等级（S/M/L 及混合定级）裁剪。

版本 4.0 · 2026-12-06 · [最小必做清单](../SKILL.md)约 3 分钟；加上黄金路径、任务手册与快速交付约 15 分钟。机器可读全量规则索引见仓库 `manifest/rule-index.json`。

用语：**MUST / MUST NOT** 必须 · **SHOULD / SHOULD NOT** 默认，偏离写理由 · **MAY** 允许 · `[S+]` 对 S/M/L 全部生效 · `[M+]` 及未标等级对 M/L 生效（S 级仅作参考） · `[L]` 对 L 级（或声明按 L 治理的子域）生效（见 [0.2](00-purpose.md#purpose-tiers)）。

## 目录

第 9 节（Windows 平台）、第 16 节（打包与安装）和第 22 节（诊断与支持）在 [desktop-app-standard](../../desktop-app-standard/references/rules.md)，原来的 MCP 和厂商 API 规则由 [mcp-server-standard](../../mcp-server-standard/references/overview.md) 取代，其余章节顺序保持稳定。

- [0 目的、等级与读法](00-purpose.md)
- [★ 最小必做清单](../SKILL.md)
- [★ 黄金路径与默认技术决策](00b-golden-path.md)
- [★ 任务手册](00c-playbooks.md)
- [★ 快速交付](00d-fast-delivery.md)
- [1 工程原则](01-principles.md)
- [2 架构](02-architecture.md)
- [3 代码规范](03-code.md)
- [4 代码质量](04-quality.md)
- [5 错误处理与健壮性](05-errors.md)
- [6 安全](06-security.md)
- [7 用户数据与隐私](07-privacy.md)
- [8 配置与环境](08-configuration.md)
- [10 国际化与本地化](10-i18n.md)
- [11 性能](11-performance.md)
- [12 测试](12-testing.md)
- [13 缺陷处理](13-defects.md)
- [14 依赖与许可](14-dependencies.md)
- [15 构建、验证与发布](15-build-release.md)
- [17 兼容、升级与迁移](17-compatibility.md)
- [18 开发流程、评审与 Git](18-process-review-git.md)
- [19 多 AI 代理协作与辅助开发](19-ai.md)
- [20 文档](20-documentation.md)
- [21 界面设计](21-ui.md)
- [23 完成定义](23-definition-of-done.md)
- [24 让规则可执行与棘轮门禁](24-enforcement.md)
- [25 在新项目中采用](25-adoption.md)
- [26 通用检查清单](26-checklists.md)
- [27 验收与交付](27-acceptance-delivery.md)
- [28 运行与运维](28-operations.md)
- [29 支持期与退役](29-support-retirement.md)

## <a id="languages"></a>语言附录

- [附录 L1：C#/.NET](languages/l1-csharp.md)
- [附录 L2：TypeScript/JavaScript](languages/l2-typescript.md)
- [附录 L3：Python](languages/l3-python.md)

## 模板、术语与参考

- [附录 T：模板](appendix/t-templates.md)
- [附录：术语表](appendix/glossary.md)
- [参考资料](appendix/references.md)
- [标准对照](appendix/standards-mapping.md)
- [规范变更记录](appendix/changelog.md)

## 按规则编号前缀查找

通用规范统一采用 `GEN-<域>-nn` 前缀；其余各项目类型规范按各自命名空间索引（机器精确查询见 `manifest/rule-index.json`）。

| 前缀 | 文件 |
|---|---|
| `GEN-META`、`GEN-GOV` | [00-purpose.md](00-purpose.md)、[appendix/glossary.md](appendix/glossary.md) |
| `GEN-FAST` | [00d-fast-delivery.md](00d-fast-delivery.md) |
| `GEN-PRIN` | [01-principles.md](01-principles.md) |
| `GEN-ARC` | [02-architecture.md](02-architecture.md) |
| `GEN-CODE` | [03-code.md](03-code.md) |
| `GEN-QUAL`、`GEN-CMT` | [04-quality.md](04-quality.md) |
| `GEN-ERR` | [05-errors.md](05-errors.md) |
| `GEN-SEC` | [06-security.md](06-security.md) |
| `GEN-DAT` | [07-privacy.md](07-privacy.md) |
| `GEN-CFG` | [08-configuration.md](08-configuration.md) |
| `GEN-I18N` | [10-i18n.md](10-i18n.md) |
| `GEN-PERF` | [11-performance.md](11-performance.md) |
| `GEN-TST` | [12-testing.md](12-testing.md) |
| `GEN-BUG` | [13-defects.md](13-defects.md) |
| `GEN-DEP` | [14-dependencies.md](14-dependencies.md) |
| `GEN-BLD` | [15-build-release.md](15-build-release.md) |
| `GEN-MIG` | [17-compatibility.md](17-compatibility.md) |
| `GEN-REQ`、`GEN-REV`、`GEN-GIT`、`GEN-PLN` | [18-process-review-git.md](18-process-review-git.md) |
| `GEN-AI` | [19-ai.md](19-ai.md) |
| `GEN-DOC` | [20-documentation.md](20-documentation.md) |
| `GEN-UI` | [21-ui.md](21-ui.md) |
| `GEN-ENF` | [24-enforcement.md](24-enforcement.md) |
| `GEN-ACC` | [27-acceptance-delivery.md](27-acceptance-delivery.md) |
| `GEN-OPS` | [28-operations.md](28-operations.md) |
| `GEN-EOL`、`GEN-SUP` | [29-support-retirement.md](29-support-retirement.md) |
| `MCP-*` | [mcp-server-standard](../../mcp-server-standard/references/overview.md) |
| `DSK-*` | [desktop-app-standard](../../desktop-app-standard/references/rules.md) |
| `HMI-*` | [hmi-standard](../../hmi-standard/references/rules.md) |
| `VIS-*` | [machine-vision-standard](../../machine-vision-standard/references/rules.md) |
| `DSH-*` | [dashboard-standard](../../dashboard-standard/references/rules.md) |
| `WEB-*` | [web-app-standard](../../web-app-standard/references/rules.md) |
| `MOB-*` | [mobile-app-standard](../../mobile-app-standard/references/rules.md) |

---

工程开发规范 4.0 · 2026-12-06。规则变更按 0.4 写 ADR，并更新版本号与 `manifest/rule-index.json`。
