# Docks

轻盈的 Windows 桌面整理工具。

[下载发行版](https://github.com/Utopian1025/Docks-releases/releases) · [问题反馈](https://github.com/Utopian1025/Docks-releases/issues)

![Docks 桌面工作室](assets/workspace.png)

分区整理常用文件，文件夹映射浏览真实目录，用标签与桌面页切换工作空间。支持卷起、临时置顶、隐私遮罩、自动整理规则和布局快照。文件保持原位，移除分区不会删除文件。

管理中心采用 Windows 11 Acrylic 与统一圆角；布局画布可直接选择、拖动分区，右侧集中显示分区操作。

## 安装与运行

1. 在 [Releases](https://github.com/Utopian1025/Docks-releases/releases) 下载 `win-x64-portable.zip`。
2. 完整解压到固定目录，运行 `Docks.exe`。
3. 关闭工作室后继续驻留托盘；从托盘或左下角电源按钮退出。

需要 Windows 10/11 x64 和 .NET Framework 4.8。Acrylic 取决于系统版本及透明效果设置，不可用时自动回退。当前版本没有代码签名。

| 快捷键 | 操作 |
| --- | --- |
| Ctrl + Alt + D | 临时置顶 / 返回桌面 |
| Ctrl + Alt + H | 显示 / 隐藏分区 |
| Ctrl + Alt + N | 框选创建分区 |
| Ctrl + Alt + ← / → | 切换桌面页 |

![外观与交互](assets/appearance.png)

上图为程序自身 WPF 内容渲染预览；实际系统玻璃效果随桌面背景与系统设置变化。

## 当前版本

**0.1.0 Preview** 是首个便携预览版。源码由独立私有仓库维护，本仓库仅分发程序、文档与更新说明。

- Docks 是独立实现，不隶属于 Stardock，不是 Fences 的完整等价替代。
- 分区保存真实路径引用，尚未接管 Explorer 原有桌面图标。
- 文件夹搜索限当前目录，不使用 Windows Search 索引。
- 多屏混合 DPI、其他桌面增强软件共存和长时间运行仍需更多设备验证。
- 隐私模式仅遮罩 Docks 分区，不能替代文件加密。

默认配置目录为 `%LOCALAPPDATA%\Docks`。详细功能范围与验证记录包含在便携包中。
