# 桌面界面与人机共驾防呆

> **要点** [第 21 节](../../general-engineering-standard/references/21-ui.md)的原则对所有带界面的项目有效。本节规定桌面工作台与上位机的 Token 参考值、人机共驾（Human-in-the-Loop）防误触硬红线，以及可机器断言的 WCAG 2.2 AA 自动化测试落地方案。

## <a id="ui-token-values"></a>Token 参考值

| 类别 | Token（值） |
|---|---|
| 间距（4 px 网格） | `space-1` 4 · `space-2` 8 · `space-3` 12 · `space-4` 16 · `space-5` 20 · `space-6` 24 · `space-8` 32（页面左右边距） |
| 尺寸 | `control-sm` 28 · `control-md` 32（普通控件）· `control-lg` 44（决策按钮、确认面板按钮）· 行高：密集数据或桌面表格 36，触控或宽松列表 44，每个产品选定一种 · `sheet-width` 420 |
| 圆角 | `radius-xs` 4（复选框）· `radius-sm` 6 · `radius-md` 8（按钮、输入框）· `radius-lg` 12（卡片、面板、提示条）· `radius-full`（开关、徽标） |
| 层级与边框 | 卡片以 0.5–1 px 细描边为主几乎无投影；只有确认面板和提示条用 `shadow-sheet`；高对比下去掉全部阴影，改用 1 px `hc-outline` |
| 时长 | `duration-fast` 150 ms（选中、悬停、开关）· `duration-base` 250 ms 缓出（面板、提示条） |

## <a id="ui-layout"></a>21.3 窗口与布局

- <a id="DSK-UI-03"></a>**SHOULD** `DSK-UI-03` 窗口结构：侧边栏 232 px（导航与底部状态）→ 列表 320 px（列表 + 详情类页面）→ 详情或内容（其余宽度）。窗口窄于 1200 px 时侧边栏收为 64 px 图标栏。
- <a id="DSK-UI-05"></a>**SHOULD** `DSK-UI-05` 安全提示合并为工具栏下方的一条提示条，同时出现时按优先级只显示最高的一条并标出其余数量：待决定的请求 > 安全保护已关闭 > 控制或确认通道不可用 > 待确认的预填 > 短暂通知。
- <a id="DSK-UI-06"></a>**SHOULD** `DSK-UI-06` 每类功能只有一个主入口（待批请求、环境问题、日志与诊断、连接信息各一处）；其他页面只放链接到它的提示。
- <a id="DSK-UI-07"></a>**SHOULD** `DSK-UI-07` 最小窗口 1024 × 640 时全部功能可用（允许滚动）；声明 Per-Monitor V2 DPI 感知，在 100–200% 和跨屏混合缩放下不模糊、不截断。

## <a id="ui-type"></a>21.4 字体

正文：`"Segoe UI Variable Text", "Segoe UI", "Microsoft YaHei UI"`，其他平台为系统字体；等宽：`"Cascadia Mono", Consolas`，只用于工具名、路径、标识、日志、时间和数值。不加载网络字体。

| Token | 字号/行高 | 字重 | 用途 |
|---|---|---|---|
| `large-title` | 28/34 | 700 | 工具栏页面标题，每页一个 |
| `title-1` | 22/28 | 600 | 详情区标题，一句话说清要发生什么 |
| `title-2` | 17/24 | 600 | 确认面板、空状态、分区标题 |
| `headline` | 14/20 | 600 | 列表行主文字、按钮文字 |
| `body` | 14/21 | 400 | 正文 |
| `callout` | 13/18 | 400 | 副文字、分组标题、表头 |
| `footnote` | 12/17 | 400 | 注释、快捷键提示；最小的可读文字 |
| `mono` / `mono-small` | 13/18 · 12/17 | 400 | 技术标识 |

## <a id="ui-color-values"></a>颜色 Token

| Token | 浅色 | 深色 | 高对比 | 用途 |
|---|---|---|---|---|
| `bg-window` | #FFFFFF | #1E1E1E | Window | 主体底色 |
| `bg-sidebar` | #EBEBED | #2A2A2C | Window | 导航 |
| `fill-control` | #E5E5EA | #3A3A3C | ButtonFace | 非默认按钮底色 |
| `label` | #1D1D1F | #F5F5F7 | WindowText | 正文 |
| `label-secondary` | #636366 | #AEAEB2 | WindowText | 说明、表头（≥4.5:1） |
| `label-tertiary` | #8E8E93 | #8E8E93 | GrayText | 只用于禁用态和图标 |
| `accent` | #0071E3 | #0071E3 | Highlight | 默认按钮底、选中、开关、进度 |
| `label-on-accent` | #FFFFFF | #FFFFFF | HighlightText | accent 底上的文字（4.7:1） |
| `accent-text` | #0066CC | #409CFF | HotTrack | 链接、文字按钮 |
| `border-control` | #86868B | #8E8E93 | WindowText | 输入框、复选框边框（≥3:1） |
| `focus-ring` | #0071E3 | #409CFF | WindowText | 焦点环 2 px，外扩 2 px |
| `destructive` / `-text` | #D70015 | #D70015 / #FF6961 | WindowText + 图标 | 破坏性；带 `-text` 的才能放文字 |
| `warning-text` / `success-text` | #B25000 / #1A7431 | #FFB340 / #30D158 | WindowText + 图标 | 状态文字；无后缀的只用于图标和圆点 |

- <a id="DSK-UI-12"></a>**SHOULD** `DSK-UI-12` 主题“自动 / 浅色 / 深色”即时切换；Windows 高对比开启时自动使用高对比字典，每个值映射到 `SystemColors`，所有卡片、按钮、输入框加 1 px `WindowText` 描边，阴影为无，状态只靠图标形状和文字。

## <a id="ui-hitl"></a>人机共驾防误触红线（Human-in-the-Loop Guardrails）

适用于包含 AI 控制通道、自动化预填或写入审批面板的桌面工程工作台与上位机：

- <a id="DSK-HITL-01"></a>**MUST** `DSK-HITL-01` AI 或自动化请求触发切页、列表定位或弹出审批面板后 **500 ms 内屏蔽执行类与批准类按钮**的鼠标点击、空格键与访问键响应；当最近 **1.5 秒内检测到人工键鼠输入活动**时，立即拒绝 AI 发起的界面跳转、弹窗抢占与自动预填。
  - 理由 · 防止工程师正在点击或敲击键盘时界面突然切换，将原本指向普通控件的操作误落到“批准/下载”按钮上。
- <a id="DSK-HITL-02"></a>**MUST** `DSK-HITL-02` 普通写入审批按钮不设默认按钮（`IsDefault = false`），**`Enter` 键永不触发批准**；破坏性操作（向真实物理设备下载、删除工程对象、不可逆覆盖）默认焦点锁定在“拒绝/取消”按钮，点击执行后还须经二次确认面板（二次面板默认按钮同样为“取消”）。
  - 理由 · 彻底阻断习惯性按回车键直接放行工业写入或破坏性操作。
- <a id="DSK-HITL-03"></a>**MUST** `DSK-HITL-03` 审批界面**严禁提供“全部批准”批量放行按钮**；AI 控制通道在跨进程协议层与审批/安全设置逻辑物理隔离，协议定义中不包含任何点击批准、代填审批结果或修改安全开关的原语。
  - 理由 · 一键全批会让多步风险被盲目放过；协议层物理无原语才能从根上杜绝提示注入借 UI 控制通道自批。

## <a id="ui-desktop-nav"></a>设置、导航与键盘

- <a id="DSK-UI-23"></a>**SHOULD** `DSK-UI-23` 一级页面不超过 8 个，<kbd>Ctrl</kbd>+<kbd>1</kbd>…<kbd>Ctrl</kbd>+<kbd>8</kbd> 与侧边栏视觉顺序一致；设置固定在侧边栏底部，<kbd>Ctrl</kbd>+<kbd>,</kbd> 打开；<kbd>F6</kbd> 在区域间切换；快捷键在代码、提示和文档中一致。
- <a id="DSK-UI-25"></a>**MUST** `DSK-UI-25` 普通对话框按钮和主要表单字段提供访问键（`_Save`、`保存(_S)`）；审批面板的“批准”与“拒绝”按钮严禁设置访问键。
  - 理由 · 防止组合键或单键误触直接批准写入。

## <a id="ui-desktop-test"></a>可机器断言的无障碍与界面测试（Testable A11Y）

不依赖主观肉眼抽查，将 WCAG 2.2 AA 核心要求直接转化为构建与合并门可跑的确定性断言：

- <a id="DSK-UI-04"></a>**MUST** `DSK-UI-04` [M+] **色板对比度静态计算与零硬编码颜色扫描**：在单元测试中解析浅色、深色主题资源字典，对所有前景/背景语义配对按 WCAG 相对亮度公式做静态断言（正文文字 ≥ 4.5:1，控件边框、图标、焦点环与非文本状态指示 ≥ 3:1），同时扫描 XAML/样式源码拦截字面十六进制颜色与未走 Token 的硬编码画刷。
  - 理由 · 静态数学断言可在毫秒级拦截任何破坏可读性的改色，无需启动真机桌面会话。
- <a id="DSK-UI-08"></a>**MUST** `DSK-UI-08` [M+] **UIA 自动化树递归名称断言与高对比核对**：在界面测试中实例化各页面与弹窗并递归遍历可视树/UIA 自动化树，断言每个可交互控件的 `AutomationProperties.Name`（或等效无障碍名称）非空、非纯空白，且**不等于绑定的 CLR 类型全名**（如 `MyApp.ViewModels.ItemViewModel`）；高对比主题切换测试验证全部动态画刷映射到系统高对比资源。
  - 理由 · 列表项或图标按钮漏写无障碍名称时读屏器会直接朗读内部 C# 类名，导致键盘与辅助技术用户完全无法使用。
- <a id="DSK-UI-36"></a>**SHOULD** `DSK-UI-36` [M+] 离屏渲染与布局测试覆盖 1024 × 640 与 1366 × 860 分辨率、中英文双语、浅色/深色/高对比主题及焦点 Tab 顺序。

---

[桌面与本机软件](rules.md) · [通用规范](../../general-engineering-standard/references/contents.md)
