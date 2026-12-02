# Project Status

## Verified
- Last verified: 2026-12-02 +08:00
- Branch: main
- Code baseline: `v1.2.1` / `329d5c6eba9580adcaf65f4cf2cc1cb3fe9c390e`。
- Status: Active，Windows v1.2.1 已正式发布。
- Scope: Windows 源码工作台、真实控件、隔离临时文件改名/撤销、BAT启动。详细恢复见 CURRENT_HANDOFF.md。

## Current
- 灰白三栏工作台、固定类型筛选槽、完整五组规则、十列宽度比例、设置和关于已落实。
- 表头右边界使用用户选定的 B 方案，居中显示上下两个小灰点。拖动可调宽或调窄，双击按整列内容适宽。当前窗口内保留列宽，溢出时可横向滚动。侧栏按钮显示为「关于」。
- BAT实际启动窗口标题“南枫批量改名”，响应正常，启动错误日志为空。
- 包含子文件夹已打通：勾选后递归读取，按原目录预览/检查冲突/事务改名/撤销；格式筛选仍有效。
- 关闭时保存窗口正常大小和最大化状态，下次启动恢复；超出当前屏幕的大小自动收窄，不保存文件选择或改名规则。
- 风险复查已修复旧预览执行、选择/排序后编号滞后、手动缩放控件未适配，以及空路径误读工作目录；执行前重新生成计划和检查冲突。

## Tests
| 层级 | 结果 | 范围/证据 |
|---|---|---|
| Core/UI | PASS | `python -m unittest discover -s tests -v`，48 项。覆盖拖动、双击、溢出滚动和刷新后保持列宽 |
| Compile | PASS | `python -m compileall -q src` |
| Native UI | PASS | Windows Qt 原生平台核对九处列间双圆点与「关于」按钮，表头拖动和双击用例通过 |
| BAT launch | PASS | 2026-10-13 源码启动历史验收。本轮核对同一 BAT 的 Python、PySide6 和入口路径 |
| Package | PASS | v1.2.1 PyInstaller EXE 与 Inno Setup 构建，发布合同 14/14。独立测试安装身份通过安装、启动、EXE 和图标哈希核对及卸载。安装包 NotSigned |
| Release | PASS | [Windows v1.2.1](https://github.com/nanzhufeng/NanfengBatchRenamer-Windows/releases/tag/v1.2.1)，单安装包 49,059,243 字节。标签提交、远端大小和 SHA-256 已核对 |

## In Progress / Blocked
无。

## Gaps
- 真实多显示器跨DPI、屏幕阅读器、高对比模式及大规模真实文件列表未本轮验证。
- 本轮通过独立测试安装身份完成安装、启动和卸载。正式安装身份的覆盖升级未实测。

## Next
- 用户使用启动_南枫批量改名.bat验收。
- 可从 GitHub Release 下载 v1.2.1 或使用源码 BAT。
