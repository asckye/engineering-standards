# <a id="pd"></a>桌面与本机软件

> **要点** MVVM 分层、UI 线程与 COM 单元线程严禁阻塞错位、人机共驾 500 ms 防误触、无障碍静态与 UIA 树机器断言、按用户安装与安全回滚。

适用于 Windows WPF、WinUI，以及适用时的 Electron、.NET MAUI。[通用规范第 21 节](../../general-engineering-standard/references/21-ui.md)全部适用。

状态：4.0。

[桌面界面与人机共驾](ui.md)规定桌面 Token、500 ms 防误触红线与可机器断言的 WCAG 2.2 AA 测试方法，同时适用于工程工作台与上位机。以下专题同样适用于本机 MCP 服务、上位机和视觉软件：

- [本机运行的软件](local-software.md)：受保护命名管道与局域网 HTTP 边界、数据不外传、用户文件前置备份、最小权限与数据目录
- [Windows 与双目标 .NET 平台](windows.md)：长路径、文件锁、杀毒实时扫描干扰、作业对象、`.NET Framework 4.8`（NLS）与现代 `.NET`（ICU）双目标确定性、STA/MTA COM 线程亲和
- [打包与安装](packaging.md)
- [诊断与支持](diagnostics.md)

## <a id="desktop-rules"></a>桌面应用的规则

- <a id="DSK-APP-01"></a>**SHOULD** `DSK-APP-01` 采用 MVVM 分层：视图（View）只负责数据绑定与视觉呈现；视图模型（ViewModel）不直接引用具体 UI 控件类型；核心业务逻辑独立于视图模型之外，可在无界面环境下纯内存单测。
- <a id="DSK-APP-02"></a>**MUST** `DSK-APP-02` 界面线程仅更新 UI 对象，后台跨线程更新统一经调度器（Dispatcher）封送；界面线程严禁执行磁盘/网络/管道 IO 或同步阻塞等待；耗时操作展示明确进度并提供取消手段。
  - 理由 · 界面线程一旦同步阻塞或跑慢 IO 会导致窗口白屏无响应，触发操作员连点误操作。
- <a id="DSK-APP-05"></a>**SHOULD** `DSK-APP-05` 需要单实例运行时采用当前用户会话范围（`Local\`）的命名互斥量；后续启动实例将命令行参数安全转交已运行实例激活窗口后立即退出。
- <a id="DSK-UPD-02"></a>**SHOULD** `DSK-UPD-02` [M+] 安装程序与更新流程遵循 [打包与安装](packaging.md)（`DSK-PKG-01`、`DSK-UPD-01`）：按用户目录安装、保留上一版本供回滚，升级时检测并等待正在执行的写入结束而非强杀进程。
- <a id="DSK-PKG-03"></a>**SHOULD** `DSK-PKG-03` [M+] 可执行文件与安装包使用带时间戳的代码签名证书签名；暂无商业代码签名证书的开源或内部团队产品，允许发布完整 SHA-256 校验清单并在安装与发布说明中明确告知 Windows SmartScreen 校验方法（内置自动更新器仍须满足 `DSK-UPD-01` 的独立公钥验签）。
- <a id="DSK-APP-09"></a>**MUST** `DSK-APP-09` 基于 Electron / WebView 宿主构建时：渲染进程强制开启 `contextIsolation` 与 `sandbox`、关闭 `nodeIntegration`，仅经 `preload` 暴露最小类型化桥接方法，配置严格 CSP，绝不加载远程不可信页面执行本地特权代码。
  - 理由 · 未隔离的渲染进程一旦遭遇内容注入就会直接退化为本机任意代码执行漏洞。

## <a id="pd-checklist"></a>D.1 桌面发布清单

- [ ] 1024 × 640、200% 缩放、中英文、浅色/深色/高对比渲染检查通过。
- [ ] 标准用户在干净机器上安装、首次运行、升级、回滚、卸载各一遍。
- [ ] 单实例、崩溃处理、诊断包导出可用。
- [ ] 签名与哈希齐全；SmartScreen 提示已在发布说明中说明（未签名时）。

---

[通用规范](../../general-engineering-standard/references/contents.md) · [仓库首页](../../../README.md)
