---
name: desktop-app-standard
description: "Rules (DSK-* permanent ids) for desktop apps, engineering workbenches, and local software: MVVM and UI thread safety, Human-in-the-Loop guardrails (500ms input shield, Enter never approves, protocol-isolated AI channel), cross-target .NET Framework 4.8 (NLS) and modern .NET (ICU) ordinal determinism and STA/MTA COM thread affinity, testable WCAG 2.2 AA (static token contrast matrix and UIA AutomationProperties.Name assertions), protected local Named Pipes and HTTP, backups, per-user install, signed auto-updates, and offline diagnostics. Use together with general-engineering-standard."
license: CC-BY-4.0
compatibility: "Use together with general-engineering-standard."
metadata:
  source: "https://github.com/asckye/engineering-standards"
---

# 桌面与本机软件规范

规则全文在 `references/`，均采用 `DSK-<域>-nn` 永久编号。本机运行的 MCP 服务、工程工作台、上位机和视觉软件同样采用本规范的本机通信、Windows 平台、双目标运行时、打包与诊断规则。

级别的含义、混合定级（`GEN-GOV-14`）与五级冲突裁决栈（`GEN-GOV-13`）见 `general-engineering-standard`。

## 最小清单

开工时先核对这 12 条红线（清单仅作导航入口，其余适用规则照常生效）：

1. **界面与 COM 单元线程不卡死、不错位**：UI 线程不做 IO、严禁 `.Result`/`.Wait()` 同步阻塞；厂商 STA/MTA COM 对象严格在专用单元线程调用与释放，严禁用 `Task.Run` 抛入线程池（DSK-APP-02、DSK-DOTNET-02）。
2. **双目标 `.NET` 字符串与文化确定性**：跨 `.NET Framework 4.8`（NLS）与现代 `.NET`（ICU）时，标识符、路径与哈希键强制显式 `StringComparison.Ordinal*`，机器格式化强制 `CultureInfo.InvariantCulture`（DSK-DOTNET-01）。
3. **人机共驾防误触**：AI 切页或弹窗后 500 ms 内屏蔽批准/执行按钮，近 1.5 s 有人工键鼠输入时拒绝 AI 抢占；`Enter` 永不触发批准，无“全部批准”，AI 控制通道与审批物理隔离（DSK-HITL-01、DSK-HITL-02、DSK-HITL-03、DSK-UI-25）。
4. **无障碍可机器断言**：自动化测试静态核对色板对比度（正文 ≥ 4.5:1，图形/边框 ≥ 3:1）与零硬编码颜色，递归断言 UIA `AutomationProperties.Name` 非空且非 CLR 类型名（GEN-UI-10、GEN-UI-13、GEN-UI-24、DSK-UI-04、DSK-UI-08）。
5. **覆盖用户文件前先备份**：覆盖或删除用户数据前先复制到带时间戳目录并校验副本；改写客户端配置前先展示差异并备份（DSK-DAT-02、DSK-DAT-03）。
6. **数据默认不出本机**：未经用户明确同意，日志、崩溃转储与统计一律不自动上传（DSK-DAT-06、DSK-DIAG-01）。
7. **本机管道防冒充**：命名管道启用当前用户受保护 DACL + 双向 SID 核验，控制与审批管道额外核验对端可执行映像路径（DSK-IPC-01）。
8. **本机 HTTP 防暴露与防重绑定**：HTTP 默认关闭，开启时禁 `0.0.0.0`/公网地址，强制校验 `Host` 与 `Origin` 头（DSK-IPC-02、DSK-IPC-04）。
9. **凭据进系统受保护存储**：采用 DPAPI CurrentUser、凭据管理器或 Keychain，绝不写明文配置文件（GEN-SEC-19）。
10. **自动更新验签与可回滚**：内置自动更新器强制校验离线私钥签名与哈希，失败自动回滚且不动用户数据；卸载保留用户数据（DSK-UPD-01、DSK-PKG-04）。
11. **子进程归入作业对象**：自启子进程绑定 Windows Job Object 防孤儿残留，只结束校验过路径的自启进程，辅助进程关闭 WER 弹窗（DSK-WIN-13、GEN-ERR-23、DSK-WIN-15）。
12. **崩溃留诊断线索与 Electron 隔离**：未处理异常写日志并生成诊断编号；Electron 开启 `contextIsolation` 与 `sandbox` 并禁远程代码执行（DSK-DIAG-04、DSK-APP-09）。

## 按任务读规则

| 正在做 | 读 |
|---|---|
| MVVM 架构、UI 线程、单实例、代码签名说明、Electron 安全 | [桌面应用的规则](references/rules.md#desktop-rules) |
| 设计 Token、人机共驾 500 ms 防误触红线、可自动化测试的 WCAG 2.2 AA | [桌面界面与人机共驾](references/ui.md)，以及通用规范第 21 节 |
| 本机命名管道 DACL/SID 核验、局域网 HTTP 边界、本地文件备份 | [本机运行的软件](references/local-software.md) |
| Windows 长路径、杀毒锁、作业对象、`net48` + 现代 `.NET` 双目标与 COM 亲和 | [Windows 与 .NET 平台](references/windows.md) |
| 按用户安装、自动更新验签回滚、安全卸载 | [打包与安装](references/packaging.md) |
| 离线崩溃记录、去敏诊断包导出、`doctor` 自检 | [诊断与支持](references/diagnostics.md) |
| 发布前核对 | [桌面发布清单](references/rules.md#pd-checklist) |

---

《工程开发规范》，asckye，CC BY 4.0，https://github.com/asckye/engineering-standards
