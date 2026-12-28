# Maasdocks 0.8.6

**从一张卡片开始。** 这次可以只装搜索、只装收藏，或自己组合 14 项功能。初次使用或升级后第一次打开设置时，会显示上手指南。

[下载完整版 · 207.5 MiB](https://github.com/Utopian1025/Docks-releases/releases/download/v0.8.6/Maasdocks-0.8.6-win-x64-Setup.exe)　·　[下载轻量版 · 47.7 MiB](https://github.com/Utopian1025/Docks-releases/releases/download/v0.8.6/Maasdocks-0.8.6-win-x64-Lite-Setup.exe)　·　[快速上手](https://github.com/Utopian1025/Docks-releases/blob/v0.8.6/QUICKSTART.md)

![总览，只有 Aster 与 Atlas 处于开启状态](https://raw.githubusercontent.com/Utopian1025/Docks-releases/v0.8.6/assets/overview-086.png)

## 按需安装

- **灰色卡片** 还没安装。点「安装」后图标变成彩色，保持关闭。也可点「选择功能」一次安装并开启多项。
- **彩色卡片** 点卡片进入设置，右上角开关负责启停。已开启的功能可从 ↗、快捷键或对应的桌面入口调用，实际操作在独立窗口或桌面进行。
- **组合使用** 开启 Atlas 和 Aster 后，在搜索结果里直接收藏，在 Orbit 圆盘里搜索收藏文件夹。关掉一项，另一项继续工作，相关联动随之收起。
- **卸载一项** 点「… → 卸载」。默认保留此功能的设置与数据。需要清除时，看清范围再二次确认。原文件、已输出的文档、共用账号与历史备份保留。共用运行文件在最后一项卸载时移除，基础程序与恢复入口仍保留。

## 桌面、搜索和收藏

- Harbor 提供贴顶菜单、程序坞、启动台、后台应用与音量面板，可选择接替 Windows 任务栏。灵动岛可固定 Maasdocks 活动，其他应用的消息仍在 Windows 通知中心查看。
- Prism 可以接管 Alt + Tab，按应用分组，滚轮翻看组内窗口。优化了反复切换应用的响应速度。台前调度可单独开启，把暂时不用的窗口收在屏幕侧边。
- Aster 统一管理圆盘、边缘抽屉、资源管理器边栏和另存为快跳。把网页地址、文件或文件夹拖到圆心即可收藏。**选中文件后右拖到目标文件夹会移动原件。**
- Atlas 减少大目录中少量文件更新时的重复读写，修复部分快捷方式图标缺失。已选的 Everything 服务无响应时，Atlas 会暂用本机索引，避免逐字等待。项目全文检索仍需指定目录，结果取决于索引进度、权限、格式和云盘文件的可用性。
- 调整 DeskLayer 文件操作、常用文档速览、截图和批处理工具。文件或文件夹的 Maasdocks 命令集中在同一个右键子菜单。
- 批量建目录和资料清单在执行前复核预览依据。修复小窗口下 ZIP 与转 PDF 的文件列表被裁切的问题。

## 使用时请留意

- 启用多项桌面功能并整理数百万个文件名时，后台索引和全屏启动台仍会占用较多内存。一次开启 13 项功能的测试中，主程序私有内存约 650 MiB。只需搜索或收藏时，可以从总览单独开启这两项。
- 首次打开搜索或切换大量应用时仍可能有短暂停顿。Everything 服务超时后 Atlas 会显示自己索引中的结果，范围和语法可能有差异。
- 外部 AI 服务需要单独配置和授权。受保护的文档、未下载的云文件和部分第三方窗口可能无法完整预览或操作。

## 安装与校验

适用于 Windows 10 / 11 x64，需要 .NET Framework 4.8 和 Microsoft Edge WebView2。完整版带本机中英翻译模型，轻量版保留增强 OCR。安装包大小包含备选组件。全新安装只部署设置中心和基础文件。需要离线增装时请保留同版安装包。

升级前保存当前工作。使用「检查更新」或在原 Windows 账户运行安装包，无需先卸载。升级会备份旧版并沿用现有设置。首次从旧版升级后，已关闭的功能仍处于关闭状态，可再单独卸载。系统快捷键若已被占用，可在「快捷键」中改用其他组合。

更新清单有专用签名，安装包尚无 Windows 发布者证书。下载后可核对 [完整版校验文件](https://github.com/Utopian1025/Docks-releases/releases/download/v0.8.6/Maasdocks-0.8.6-win-x64-Setup.exe.sha256) 和 [轻量版校验文件](https://github.com/Utopian1025/Docks-releases/releases/download/v0.8.6/Maasdocks-0.8.6-win-x64-Lite-Setup.exe.sha256)。

```text
89dbcdc06636f1a14eaa6338b67c4150a717bdf578e9152d205ac430050c6ceb  Maasdocks-0.8.6-win-x64-Setup.exe
38cd5805da3c015eb52ac0e6478bc3e916aafcd03875d269ef98c8bd1a0676d4  Maasdocks-0.8.6-win-x64-Lite-Setup.exe
```
