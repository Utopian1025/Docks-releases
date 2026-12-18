<p align="center"><img src="assets/maasdocks.png" width="90" alt="Maasdocks"></p>

<h1 align="center">Maasdocks</h1>

<p align="center">用 DeskLayer 整理桌面，用 Orbit 查找、打开和归档文件。</p>

<p align="center"><a href="https://github.com/Utopian1025/Docks-releases/releases/download/v0.6.1/Maasdocks-0.6.1-win-x64-Setup.exe"><strong>下载 0.6.1 安装程序 · Windows x64</strong></a>　 · 　<a href="QUICKSTART.md">快速上手</a>　 · 　<a href="RELEASE-NOTES.md">版本与校验</a>　 · 　<a href="https://github.com/Utopian1025/Docks-releases/issues">反馈问题</a></p>

![Maasdocks 总览，左侧选择功能，右侧进行设置与搜索](assets/overview-061.png)

## 挑选日常要用的功能

打开「总览」即可分别启用 DeskLayer 和 Orbit。想暂时保留 Windows 原来的桌面，只用圆盘，可点「仅用圆盘」。尚未单独改动开关时，点「恢复上次组合」即可返回。也可以在工具箱按需打开速览等工具，保存新的组合。

在窗口内按 **Ctrl + K** 搜文件、应用、命令或收藏。结果在右侧展开，按 Esc 回到刚才的详情。较窄的窗口会把搜索收成放大镜。左下角齿轮直达常规设置，可切换外观、界面密度和启动选项。

## 在桌面上切换项目

- **整理文件**　右击桌面空白处，新建一个分区。把文件拖进普通分区，原件留在原路径。将文件夹映射为分区后，双击其中空白处可进入当前目录。Windows 11 的命令可能在「显示更多选项」中。
- **保留多套桌面**　先在「桌面页」中新建一页。在桌面按 Alt + 鼠标右键切到下一页，加按 Shift 返回。也可以用 Alt + 左右方向键或 Alt + 滚轮。启用「管理未归组桌面图标」后，分区外的图标也按页显示。翻页不会搬动文件。
- **合并标签**　把一个分区拖到另一个上面，松手后点「创建标签组」。按住 Ctrl 拖动标签重排，Ctrl + Tab 切换，拖出时可以拆分。支持从 Fences 布局备份预览迁移，请先核对原始路径和标签。
- **临时访问**　按 Ctrl + Alt + P 只呼出映射分区。Win + 空格呼出全部分区，再按收回。可自行改键。

**留意文件去向。** 从 DeskLayer 管理的桌面拖入映射文件夹会移动原件，按 Ctrl 可复制。从资源管理器拖入默认复制，按 Shift 可移动。

## 在指针旁打开 Orbit

<p align="center"><img src="assets/orbit-060.png" width="515" alt="按文件夹、文件、网址与任务组筛选圆盘，侧边可直接压缩、解压和速览"></p>

- 按住右键拖动，或按 Ctrl + Alt + Q。可调整分类和侧边工具、图标尺寸、圆盘大小、材质、颜色与动画。常驻按钮可贴边隐藏。
- 右击文件或文件夹选「收藏到 Maasdocks」，也可把文件拖到圆盘的收藏区。平时点开收藏，在「另存为」里则可跳到选中的目录。
- 有选中文件时，右拖呼出文件夹。停留片刻进入下一级。**在目标上松手，或进入目录后按提示在空白区松手，会移动原件。** 按 Esc 取消。
- Ctrl + Alt + F 打开搜索。可添加本地目录、同步盘和网络共享，按拼音、扩展名、大小、时间等查找。支持把工作材料存为任务组，也可以对照两个目录的名称、大小和修改时间。

## 少开几个窗口

![Orbit 工具箱，八个工具都可单独开关](assets/tools-060.png)

- **速览**　选中文件按空格。PDF 左侧是缩略图，正文连续滚动。可查看常见 Office 版式、带图邮件和图片。云端占位文件可按需取回。
- **AI 阅读和翻译**　在速览里核对当前页或整份材料。扫描 PDF 可先离线识字，按 Ctrl + T 选择本机或在线翻译。请对照原件核实金额、日期和否定条件。问文档可追问、核对出处，或选择收入合同五步审阅。涉及敏感资料时请先检查发送范围，确认有权限后再发送。
- **截图与翻译**　Ctrl + Alt + A 截图，Ctrl + Alt + O 识字，Ctrl + Alt + T 翻译。可将译文覆盖到图片上，或在独立对照窗中核对原文和译文。
- **文件工具**　批量压缩、解压、按 Excel 层级建目录、生成资料清单、转换 PDF。文件变更前请先核对路径与同名处理。
- **屏幕助手与工具工坊**　可按文字指令规划普通窗口操作，或保存可重复运行的工具。支持本机处理，也可另选外部服务。执行前请核对计划，按 Esc 停止后续操作。

## 安装与升级

适用于 Windows 10 / 11 x64，需要 .NET Framework 4.8 与 Edge WebView2。无需另装 Python。OCR 依赖相应的 Windows 语言组件。部分转换依赖本机 Office 或 WPS。在线服务需要用户自行提供相应的账号、授权或凭证。

**0.6.0 用户**　如检查更新时提示无法连接 GitHub，请在原账户运行 [0.6.1 安装程序](https://github.com/Utopian1025/Docks-releases/releases/download/v0.6.1/Maasdocks-0.6.1-win-x64-Setup.exe)，选择「升级并启动」。保留分区和收藏，无需卸载。

首次使用或从 0.5.0 解压版过渡，请保存布局、完成文件操作，在原账户运行一次 [安装程序](https://github.com/Utopian1025/Docks-releases/releases/tag/v0.6.1)。此后从「总览 → 检查更新」或托盘获取新版。安装程序还没有 Windows 发布者证书。可核对发行页的 SHA‑256。

[历史版本](CHANGELOG.md)　·　[快捷键、迁移、隐私与恢复](QUICKSTART.md)
