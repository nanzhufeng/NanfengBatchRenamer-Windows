# Project Status

## Verified
- Last verified: 2027-01-01 +08:00
- Branch: main
- Code baseline: `v1.2.2` / `26ffcffd7ee79b9f7aeecd7cbc5a1e70306c2c6a`。
- Status: Active，Windows v1.2.2 已正式发布。
- Scope: Windows 源码工作台、右键编辑菜单、隔离临时文件改名和撤销、BAT 启动及隔离安装。详细记录见 [当前交接](CURRENT_HANDOFF.md)。

## Current
- 灰白三栏工作台、固定类型筛选槽、完整五组规则、十列宽度比例、设置和关于已落实。
- 表头右边界使用用户选定的 B 方案，居中显示上下两个小灰点。拖动可调宽或调窄，双击按整列内容适宽。当前窗口内保留列宽，溢出时可横向滚动。侧栏按钮显示为「关于」。
- 路径、规则文字和数字输入框的右键菜单使用工作台白底、深色文字和淡靛色高亮。
- BAT实际启动窗口标题“南枫批量改名”，响应正常，启动错误日志为空。
- 包含子文件夹已打通：勾选后递归读取，按原目录预览/检查冲突/事务改名/撤销；格式筛选仍有效。
- 关闭时保存窗口正常大小和最大化状态，下次启动恢复；超出当前屏幕的大小自动收窄，不保存文件选择或改名规则。
- 风险复查已修复旧预览执行、选择/排序后编号滞后、手动缩放控件未适配，以及空路径误读工作目录；执行前重新生成计划和检查冲突。

## Tests
| 层级 | 结果 | 范围/证据 |
|---|---|---|
| Core/UI | PASS | 49 项回归，包含编辑菜单白底、键盘高亮和 Esc 关闭 |
| Compile | PASS | `python -m compileall src tests scripts` |
| Native UI | PASS | Windows Qt 浅色和深色模式下实际开启路径、规则文字和数字输入菜单，核对菜单背景、快捷键、高亮与 Esc |
| BAT launch | PASS | 使用临时偏好运行源码 BAT，确认显示南枫批量改名窗口 |
| Package | PASS | PyInstaller 与 Inno Setup 构建通过，发布合同 14/14。独立测试安装通过，EXE 和图标哈希一致，窗口可响应，卸载完成。正式安装包 Authenticode 为 NotSigned |
| Release | PASS | Windows v1.2.2 安装包 49,057,694 字节。标签提交、远端大小和重新下载后的 SHA-256 已核对。[GitHub Release](https://github.com/nanzhufeng/NanfengBatchRenamer-Windows/releases/tag/v1.2.2) |

## In Progress / Blocked
无。

## Gaps
- 真实多显示器跨DPI、屏幕阅读器、高对比模式及大规模真实文件列表未本轮验证。
- 正式安装身份的覆盖升级待实测。

## Next
- 可从 GitHub Release 下载 v1.2.2 或使用源码 BAT。
