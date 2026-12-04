# Docks

Windows 桌面整理软件 · **0.2.0**

[下载正式版](https://github.com/Utopian1025/Docks-releases/releases/latest) · [发布与验证说明](RELEASE-NOTES.md) · [问题反馈](https://github.com/Utopian1025/Docks-releases/issues)

直接在桌面分区里拖动文件、改标题、切换视图与图标大小。支持文件夹门户、标签、桌面页、自动分类、隐私遮罩和布局快照。毛玻璃、透明度、小圆角与标题材质可调整。

收缩和展开使用连续裁剪过渡，保留文件布局并支持反向中断。分区保持桌面层级，通过 Peek 快捷键才临时置顶。

## 安装

1. 下载 `Docks-0.2.0-win-x64-portable.zip`，完整解压到固定目录。
2. 保持 `Docks.exe.config` 与 `Docks.exe` 同目录，运行 `Docks.exe`。
3. 关闭管理窗口后分区继续运行，从系统托盘完整退出。

需要 Windows 10/11 x64 与 .NET Framework 4.8。程序当前未做代码签名。默认配置保存在 `%LOCALAPPDATA%\Docks`，升级前退出并备份配置，再替换程序文件。

普通分区保存引用，不移动原文件。文件夹门户中的复制和 Shift 移动是实际文件操作，冲突由 Windows 对话框处理。

## 快捷操作

| 操作 | 功能 |
| --- | --- |
| Ctrl + Alt + D | Peek 临时置顶 / 返回桌面 |
| Ctrl + Alt + H | 隐藏 / 显示分区 |
| Ctrl + Alt + N | 框选创建分区 |
| Ctrl + Alt + ← / → | 切换桌面页 |
| 双击标题 | 收缩 / 展开 |
| 单击标题 / F2 | 原位改名 |
| 分区右键 | 文件视图、图标大小、分区和标题外观 |

本项目独立实现，以 Fences 的公开功能为参考。本版不宣称与 Fences 7 完全等价。多屏混合 DPI、实体触控、长期运行和材质差异的验证边界见发布说明。

本仓库只含发布包和公开说明，源码保存在独立私有仓库。