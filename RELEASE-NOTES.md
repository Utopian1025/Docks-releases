# Maasdocks 0.3.0

2026-12-13 · 正式版 · Windows 10 / 11 x64

从 Docks 升级到 Maasdocks。下载完整 ZIP，解压后进入 Maasdocks 文件夹，运行 `Maasdocks.exe`。已使用旧版的用户请先保存布局并从托盘退出。需要 .NET Framework 4.8 和 Microsoft Edge WebView2 运行时。

## 这次更新

- **桌面分区**。单击标题改名、双击卷起、悬停展开。可设置小圆角、透明度、标题材质与字体，文件名和背景可分开调色。支持标签、自动分类、隐私遮罩和快照恢复。
- **快速访问**。Win + 空格切换临时置顶，Win + Ctrl + 空格按住查看，Ctrl + Alt + P 只呼出文件夹映射。还有从托盘指定其他页的入口。实际组合以应用显示为准。
- **桌面翻页**。Alt + 方向键、Alt + 滚轮及边缘手势。拖过最后一页可以新建页面，退回或取消不会遗留空白新页。桌面图标重新排序时保留原来的图标控件。
- **文件夹与收藏**。独立或跟随上级视图，切换图标大小，固定搜索，列表 F2 改名。映射和收藏中的文件夹都提供 Everything 搜索。映射连接真实目录，改名、移动等操作会作用于原文件。
- **Glimpse 速览**。选中文件按空格查看常用图片、PDF、文本、Office 文档、压缩包、文件夹与媒体。方向键换项，Esc 关闭。
- **Lens 截图与翻译**。区域和窗口截图、标注、复制、贴图、Windows OCR 与本机中英互译。可将文字送到自建工具。
- **实用工具**。整合超级收藏、文件处理和 Excel 多层级目录创建。可以先预览，再确认执行。
- **AI 工具工坊**。通过本地规则或 OpenAI API、豆包、WorkBuddy、DeepSeek 生成可编辑步骤。支持试跑、保存、追加步骤、导入导出，以及固定到分区。

## 发布前验证

完整包解压后核对全部 1,132 个文件，验证主程序、工具箱、离线翻译和版本信息。Windows 实机通过 1,366 项桌面交互、558 项设置、194 项速览及 146 项生命周期检查。普通模式速览在窗口受遮挡时采用内部渲染检查，浮空模式另做屏幕图案校验。

## 使用边界

- Windows OCR 依赖相应语言组件。翻译模型随完整包提供。Everything 需单独安装和索引。Office 为内容预览，媒体播放受系统解码器影响。
- 工坊的本地规则与执行无需云服务。使用外部生成需要自行配置账号和权限，可能产生费用。可先查看请求内容。本次验证了受控协议、本地试跑、错误处理和重开，未使用个人账号进行四家在线生成。
- 已在单屏 Windows 环境验证桌面操作。不同缩放多屏、实体双指、额外主题、多种任务栏位置及与其他产品的逐帧手感差异仍将继续验证。

## 下载与 SHA-256

[下载完整 ZIP](https://github.com/Utopian1025/Docks-releases/releases/download/v0.3.0/Maasdocks-0.3.0-win-x64-portable.zip)　·　[校验文件](https://github.com/Utopian1025/Docks-releases/releases/download/v0.3.0/Maasdocks-0.3.0-win-x64-portable.zip.sha256)　·　[快速上手](https://github.com/Utopian1025/Docks-releases/blob/main/QUICKSTART.md)

ZIP 为 201,335,124 字节，SHA-256 为 `0c499fc65cda6173879851cd6ae23f60a95b19358edd51dd48344bf7cae60a80`。

本版两个主程序均未签名。在下载目录打开 PowerShell 运行以下命令，比对输出的散列值。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Maasdocks-0.3.0-win-x64-portable.zip
```
