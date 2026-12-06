# <a id="windows"></a>9 Windows 与双目标 .NET 平台

> **要点** 长路径、文件锁、杀毒软件干扰、作业对象，以及工业软件常见的 `.NET Framework 4.8`（NLS）与现代 `.NET`（ICU）双目标差异和 COM STA/MTA 线程亲和，是 Windows 工程软件最高频的实机故障源。

适用于在 Windows 上运行、构建或集成厂商原生 SDK 的项目。

## <a id="windows-paths"></a>9.1 长路径与路径规范化

- <a id="DSK-WIN-01"></a>**SHOULD** `DSK-WIN-01` 假设客户机器 `LongPathsEnabled=0`：安装根、数据根、构建输出和临时目录层级保持扁平，产品内部固定子路径预留充足余量；完整路径超过 260 字符时立即返回明确错误，不产生半截损坏文件。

## <a id="windows-files"></a>9.2 文件锁与原子替换

- <a id="DSK-WIN-06"></a>**SHOULD** `DSK-WIN-06` 遇到共享冲突（文件被目标软件或另一进程锁定）时做有界退避重试，失败时报告占用进程可识别信息；升级时绝不强杀正在执行写入的业务进程。

## <a id="windows-av"></a>9.3 杀毒软件实时扫描干扰

- <a id="DSK-WIN-07"></a>**SHOULD** `DSK-WIN-07` 假设企业端点杀毒软件会短暂独占锁定刚落盘的 `.exe`、`.dll` 和压缩包：原子替换、清理临时目录和加载产物时做短时有界重试；构建与测试不假设“写完下一毫秒必定可删或可执行”。

## <a id="windows-encoding"></a>9.4 编码与控制台代码页

- <a id="DSK-WIN-10"></a>**SHOULD** `DSK-WIN-10` 读写文件和跨进程管道显式指定无 BOM UTF-8（或目标格式要求的显式编码），绝不依赖系统活动代码页（ACP）；解析旧版命令行工具输出时显式按其真实代码页（如 `cp936`、`cp1252`）解码。

## <a id="windows-crlf"></a>9.5 换行策略

规则见 [`GEN-GIT-09`](../../general-engineering-standard/references/18-process-review-git.md#review-git)。

## <a id="windows-process"></a>9.6 进程树与作业对象

- <a id="DSK-WIN-13"></a>**MUST** `DSK-WIN-13` 产品启动的辅助子进程（如 SDK Worker、后台编译进程）必须纳入 Windows 作业对象（Job Object）并启用 `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`；需要独立于宿主存活的用户前台目标软件实例必须显式脱离作业对象。
  - 理由 · 宿主异常退出后残留的孤儿 Worker 进程会死锁独占工程文件与浮动许可证。
- <a id="DSK-WIN-15"></a>**MUST** `DSK-WIN-15` 测试夹具和后台 Worker 进程启动时关闭 Windows 错误报告阻塞弹窗：`SetErrorMode(SEM_FAILCRITICALERRORS | SEM_NOGPFAULTERRORBOX)`，注册全局未处理异常钩子写入 `stderr`/日志后以非零退出码干脆退出。
  - 理由 · 弹出 WER 模态框会让无人值守的门禁和后台管道调用永久挂起。

## <a id="windows-env"></a>9.7 环境变量与 PATH

规则见 [`GEN-CFG-06`](../../general-engineering-standard/references/08-configuration.md#config) 和 [`GEN-AI-12`](../../general-engineering-standard/references/19-ai.md#ai-machine)。

## <a id="windows-dotnet"></a>9.8 `.NET Framework 4.8` 与现代 `.NET` 双目标及 COM 线程亲和

工业工程软件常需在现代 `.NET`（Host / UI 工作台）与 `.NET Framework 4.8`（绑定厂商 Openness / EPLAN / CAD SDK 的 Worker）之间共享契约源码或跨进程协作：

- <a id="DSK-DOTNET-01"></a>**MUST** `DSK-DOTNET-01` **双目标 NLS / ICU 排序与区域确定性**：`.NET Framework 4.8` 使用 Windows NLS 排序表，而现代 `.NET` 默认使用 ICU 排序表，两者对连字符、符号与大小写的默认字符串排序和比较结果可能不同。所有跨层共享的标识符、工程路径、协议键排序、`planHash` 摘要输入及字典/集合比较器，必须显式指定 `StringComparison.Ordinal` 或 `OrdinalIgnoreCase`（及 `StringComparer.Ordinal` / `OrdinalIgnoreCase`）；机器数据的数值与时间解析、格式化必须显式传入 `CultureInfo.InvariantCulture`。
  - 理由 · 若使用默认区域比较或隐式排序，Host（现代 `.NET`）与 Worker（`net48`）会对同一批工程对象算出不同的顺序和 `planHash`，在德语/法语等小数点为逗号的工控机上还会直接写错浮点参数。
- <a id="DSK-DOTNET-02"></a>**MUST** `DSK-DOTNET-02` **STA / MTA COM 单元线程亲和与防死锁**：调用厂商 STA 或 MTA COM 组件时，必须在显式设置对应 `ApartmentState` 的专用线程（加消息泵或单线程调度队列）内完成对象的创建、方法调用与确定性释放（`Dispose` / `Marshal.ReleaseComObject`）；**严禁在 WPF/WinUI 界面线程或同步上下文上调用 `.Result`、`.Wait()`、`.GetAwaiter().GetResult()` 同步阻塞等待异步任务，也严禁用 `Task.Run` 把具线程亲和性的 COM 对象抛到线程池线程**。
  - 理由 · UI 线程同步等待会立即造成同步上下文死锁冻结窗口；把 STA COM 对象抛到 MTA 线程池则会触发跨套间封送死锁、`RPC_E_WRONG_THREAD` 或非托管进程级崩溃。

---

[桌面与本机软件](rules.md) · [通用规范](../../general-engineering-standard/references/contents.md)
