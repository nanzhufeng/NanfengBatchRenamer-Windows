# 南枫批量改名当前交接

## 2027-01-01 Windows v1.2.2 发布

- 文本右键菜单采用灰白工作台的白底、深色文字和淡靛色高亮。Windows Qt 浅色和深色模式下，路径框、规则文字框和数字框均通过菜单显示和键盘操作检查。
- 49 项回归、源码编译、图标校验、源码 BAT 启动及发布合同 14/14 通过。独立测试安装身份完成安装、启动和卸载，安装后的 EXE 和图标与正式构建源文件哈希一致。正式安装身份覆盖升级待实测。
- `v1.2.2` 指向 `26ffcffd7ee79b9f7aeecd7cbc5a1e70306c2c6a`。发布包含 Windows 安装包和 SHA-256 文件。[GitHub Release](https://github.com/nanzhufeng/NanfengBatchRenamer-Windows/releases/tag/v1.2.2)
- 安装包 `NanfengBatchRenamer-Windows-v1.2.2-Setup.exe` 为 49,057,694 字节，Authenticode 为 `NotSigned`。GitHub 重新下载后的 SHA-256 为 `a29bc8682d256003ea56b1d7aedb9e0d6852ba88338dfbc8000d09a47875f2d4`，与本地安装包一致。
- 项目安装包位于 `release/`，本地上传副本位于 `D:/ReleaseUploads/NanfengBatchRenamer-Windows-v1.2.2/`。构建与远端核验记录位于 `artifacts/release-v122/`。

## 2026-12-02 Windows v1.2.1 发布

- 使用 [源码 BAT](../启动_南枫批量改名.bat) 打开当前修改版。B 方案将列标题右边界换成两个小灰点，拖动可调宽或调窄，双击按整列内容适宽。刷新、排序和窗口缩放保留本次窗口内的调整。侧栏「关于软件」改为「关于」。
- 48 项回归、源码编译、Windows 原生鼠标操作及发布合同 14/14 通过。独立测试安装身份通过安装、启动与卸载，安装 EXE 与图标逐项哈希一致。正式身份的覆盖升级未实测。
- [正式 Release](https://github.com/nanzhufeng/NanfengBatchRenamer-Windows/releases/tag/v1.2.1) 仅包含 `NanfengBatchRenamer-Windows-v1.2.1-Setup.exe`。大小 49,059,243 字节，Authenticode `NotSigned`，标签 `329d5c6eba9580adcaf65f4cf2cc1cb3fe9c390e`。
- 本地包 `D:/ReleaseUploads/NanfengBatchRenamer-Windows-v1.2.1/NanfengBatchRenamer-Windows-v1.2.1-Setup.exe`。SHA-256 `67b1961539464abfab425a48f08f91d836b24345ebc69ba48a4dbfca551d5530`，已与远端资产摘要核对。构建、安装与远端核验日志位于 `artifacts/release-v121/`。

## 2026-10-13 Windows v1.2.0 发布构建

- 版本统一更新为1.2.0；47项测试、compileall、图标校验、发布合同14/14、PyInstaller和Inno Setup构建通过。冻结EXE已创建“南枫批量改名”窗口且Responding=True。
- 安装包SHA-256：`0d03a15cb1f89b545702e634549243803c8b37597ff9054a34440d26334cd9a1`；EXE和Setup均为NotSigned，README和Release明确未签名。
- README预览已更新到当前实际Qt工作台；未覆盖本机已安装软件或修改用户文件。
- 正式Release：[v1.2.0](https://github.com/nanzhufeng/NanfengBatchRenamer-Windows/releases/tag/v1.2.0)，非草稿、非预发布；标签指向源码提交 `5f169776b735ad3e6f90290d44ad7d13e9fd97aa`。
- 唯一附件为 `NanfengBatchRenamer-Windows-v1.2.0-Setup.exe`，49,057,108字节；已从GitHub重新下载，SHA-256与上述本地冻结安装包完全一致。未进行本机覆盖安装，真实跨屏DPI仍待验证。

## 2026-10-12 细节收尾与风险复查

- 五组图标主体独立配色，动作条左右两组均浅灰胶囊底；关于三组浅灰圆角卡片，关闭按钮圆角，数字箭头缩小，子文件夹问号图标提供完整悬浮解释。
- 窗口保存大小和最大化状态，手动调整大小重新按基准缩放；过期的异步缩放任务不会覆盖新比例。测试与截图使用临时 QSettings，不覆盖用户偏好。
- 四个回归红灯已修复：修改规则后立即执行旧计划、选择后预览不更新、手动缩小窗口控件不适配、空路径读取项目工作目录。执行前停止待处理预览并重新校验；选择/排序更新编号，待预览时暂禁执行。
- 47项完整 unittest、compileall、diff --check、实际 Qt 渲染和 BAT 启动响应通过。未对用户文件执行测试改名，未打包/发布。

## 2026-10-12 包含子文件夹功能打通

- 来源卡复选框已启用；勾选后点击读取文件，扫描所有层级，保留扩展名筛选。默认仍只读当前层级，不进入符号链接和目录联接，子目录读取失败明确提示。
- 唯一扫描实现为 core/scanner.py；预览、冲突、执行和撤销复用原路径业务逻辑，所有文件留在各自原目录。
- 40项 unittest 与 compileall 通过。新增临时多层目录验证包含同名文件、格式筛选、子目录已有目标冲突、未选中跳过、真实执行和撤销。未操作用户文件。

## 2026-10-12 工作台落地

- 当前短状态以 [PROJECT_STATUS.md](PROJECT_STATUS.md) 为准，视觉约束以 [workbench-design.md](workbench-design.md) 为准。
- 实际入口 `batch_renamer.app.MainWindow` 已指向 `ui/workbench.py::WorkbenchWindow`。旧主窗口类作为业务行为基类保留；不再使用旧布局和旧配色。
- 已落实确认稿的三栏、八按钮、完整五卡、32像素稳定筛选槽、十列权重、表头圆角纯白空白、开关与图标、设置保存/取消和关于元数据。
- 35项自动回归、compileall、真实Qt截图、BAT启动通过。主窗口截图及设置/关于截图在 `artifacts/workbench-acceptance/`；截图数据来自临时目录，未对用户文件执行改名。
- 本轮启动脚本增加依赖检查，未发布/安装/提交/推送。验收时直接双击项目根目录 `启动_南枫批量改名.bat`。

## 2026-09-15 Windows v1.1.6

- 本次交付：新增“关于软件”入口与关于页，展示产品说明、版本 `1.1.6`、开发时间、开发者信息和 GitHub 更新地址。
- 验证：30 项自动测试、compileall、凭据模式扫描、发布合同 `14/14`、PyInstaller 单文件与 Inno Setup 构建通过；最终 EXE 已正常创建“南枫批量改名”窗口且进程响应正常。
- GitHub Release `v1.1.6` 已发布，安装包与 SHA-256 均已上传；远端安装包下载回验 SHA-256 一致。未覆盖本机已安装版本，未操作用户文件。

## 2026-09-15 关于软件信息

- 侧栏“快捷入口”新增“关于软件”，打开独立模态窗口；不修改文件列表、规则、预览或日志。
- 关于页参照用户确认图片：居中“关于”标题、纯白圆角信息卡、产品/版本/开发者三段。实际信息为 `Desktop 版 1.1.5`、开发时间 `2026-09-15 22:59` 与 GitHub `nanzhufeng/NanfengBatchRenamer-Windows`。
- 定向 UI 合同涵盖入口、当前版本、构建时间、仓库文本和卡片边界；本轮未打包、安装或发布。

## 2026-09-10 Windows v1.1.5

- 本次交付：包含扩展名全局范围、ts/flv/wmv/m4v 筛选、单行筛选自动缩小字号与间距。
- 29 项测试、compileall、图标合同、PyInstaller 与 Inno Setup 构建通过；脱敏 README 预览已刷新。
- 构建脚本隔离 PATH，避免混入外部工具 DLL；最终 EXE 已验证正常创建窗口并响应，随后关闭验证窗口。
- 未覆盖本机已安装版本，未操作用户文件；安装包供用户升级。

## 2026-09-09 扩展名改名范围

- 已在规则链标题旁增加“包含扩展名”，默认关闭，勾选后所有文本规则统一处理完整文件名。
- 示例：替换 mkv1 为 mkv；或删除结尾 1 个字符同时修正 .mkv1 与 .mp41。
- 验证：28 项 unittest 全部通过，compileall 通过；包含 UI 实时切换、默认兼容、所有文本规则、冲突、临时文件执行与撤销。
- 本轮仅修改源码和文档，未重新打包、安装、发布，也未操作用户文件。已安装版仍为此前发布版本。

## 历史发布任务

- 目标：修复 Windows 桌面与第三方桌面整理器复用旧方形图标缓存，并发布 Windows `v1.1.4`。
- 发布基准：GitHub Release `v1.1.4`，主资产为 Inno Setup 7 x64 安装程序。
- 已修改范围：图标透明圆角与校验资产，以及 `v1.1.0` 已有的事务执行、性能和分辨率能力。
- 未修改且受保护：用户文件、历史 Git 提交、历史版本标签和无关项目；旧 `v1.1.3` Release 已由 `v1.1.4` 替换。

## 验证等级

- 已实现：事务执行/撤销、大小写中转、失败整批恢复、恢复清单、等比缩放、性能与分辨率资产。
- 定向契约：`python -m unittest discover -s tests -v` 共 24 项通过。
- 图标合同：仓库保留用户确认原图；仅低饱和暖白区域转为中性灰，其他 RGB 不变；Alpha 圆角半径固定约 19%；ICO 包含 10 档尺寸。
- 性能：50,000 条无内存追踪预览约 1.44 秒；正式 `tracemalloc` 报告为 6.83 秒，见 `docs/performance-baseline.json`。
- 分辨率：`1280×720`、`1366×768`、`1600×900`、`1920×1080`、`2200×1152` 离屏截图与文字边界检查 5/5 通过；Windows 原生 Qt 的 `1280×720` 目标窗口为 `1280×670`，中文标签单行且边界检查通过。
- 构建：PyInstaller 6.21.0 与 Inno Setup 7.0.2 x64 通过，主资产 `NanfengBatchRenamer-Windows-v1.1.4-Setup.exe`。
- 快捷方式：安装目录使用 `app_icon-v1.1.4.ico`，桌面与开始菜单快捷方式显式引用该版本化路径，避免复用旧缓存键。
- 图标：窗口、EXE 和 Inno Setup 安装器统一使用明显透明大圆角图标，文件卡片由暖白调整为中性灰白。
- 安装：当前用户正式安装已升级到 `1.1.4`；版本化 ICO 与构建源摘要一致，窗口标题正常，测试进程已关闭。
- 发布合同：Inno Setup 安装包命名与仓库平台合同 11/11 通过。
- 真实 Windows：安装版窗口标题为“南枫批量改名”；实际桌面 48px 图标四角已显示桌面背景，圆角轮廓通过。小智桌面 `XZDesktop64.exe` 首次仍绘制旧方形缓存，重启其主进程后重新取用版本化 ICO；未删除其缓存或布局数据。
- GitHub 预览：`docs/images/app-preview.png` 由当前 `MainWindow`、固定脱敏影视演示数据和真实预览规则生成，尺寸 `1920×1005`；README 首屏与 `v1.1.4` Release 说明直接展示。
- 真实文件：仅在测试创建的 Windows 临时目录执行普通、大小写、互换、失败回滚与撤销；未操作用户目录。
- 待验证：真实双显示器/不同 DPI 跨屏拖动、屏幕阅读器、高对比模式、网络共享文件系统、断电恢复、50,000 行真实表格交互。

## 继续入口

后续任务先读：

1. `AGENTS.md`
2. `docs/context.md`
3. `docs/domain-rules.md`
4. `docs/experience-audit.md`
5. `docs/superpowers/specs/2026-07-19-reliability-responsive-design.md`
6. 本文件

没有自动任务。下一轮应先报告当前状态；只有用户明确要求时才提交、推送、重新打包或创建新 Release。
