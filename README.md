<p align="center"><img src="assets/maasdocks.png" width="92" alt="Maasdocks"></p>

<h1 align="center">Maasdocks</h1>

<p align="center">在桌面上整理项目，用圆盘打开和归档文件。九项功能都能单独开关。</p>

<p align="center"><a href="https://github.com/Utopian1025/Docks-releases/releases/download/v0.5.0/Maasdocks-0.5.0-win-x64-portable.zip"><strong>下载 0.5.0 正式版 · Windows x64</strong></a>　 · 　<a href="QUICKSTART.md">快速上手</a>　 · 　<a href="RELEASE-NOTES.md">更新与校验</a>　 · 　<a href="https://github.com/Utopian1025/Docks-releases/issues">反馈问题</a></p>

![Maasdocks 功能中心，紧凑模式可同时查看九个功能开关](assets/features-050.png)

## 先选自己需要的功能

想保留 Windows 原来的桌面，只用收藏和速览？在「功能中心」选择「仅用圆盘」，再打开「速览」。下次启动仍会沿用这套组合。也可以只开批量压缩、Excel 批量建目录、资料清单或转为 PDF。

## 在鼠标旁打开收藏

<p align="center"><img src="assets/wheel-040.png" width="430" alt="文件与文件夹排列在两圈收藏中"></p>

- 右击文件或文件夹，选择「收藏到 Maasdocks」。Windows 11 可能需要展开「显示更多选项」。便携版可从「收藏 → 圆盘设置」启用资源管理器入口。
- **打开**　没有选中文件时，在桌面、分区或资源管理器文件区按住右键拖动，或按 Ctrl + Alt + Q。单击打开，滚轮翻页，左拖重排。
- **归档**　选中文件后右拖只显示文件夹。停在目录上会展开下一层，**在目标上松开右键会移动原文件**。移至空白处松开或按 Esc 取消。
- **调整**　圆盘直径、图标、每页数量、起始方位、转向、透明度、名称、动效与手势时间都能调整。支持即时预览和恢复默认。

## 在桌面整理项目

右击 Windows 桌面空白处，点「新建分区」，直接输入名称。拖动标题定位，拖边缘改变大小。也可选「桌面页 → 映射文件夹」连接一个真实目录。Windows 11 可能需要展开「显示更多选项」。

- **切换整页**　在桌面按 Alt + ← / → 或按住 Alt 滚动滚轮，让分区和未归组的图标一起翻页。用「桌面页」直接跳转，也可给每页配不同的壁纸。切回原页时，项目仍在原来的位置。短时间内返回卷起的分区，标题栏与玻璃背景能一起恢复。
- **叠放标题**　向另一条标题栏拖动，稍停，等并排标签出现再松开。按住 Ctrl 可只移动，按 Esc 取消。

![两个标题栏悬停合并时的预览](assets/merge-050.png)

## 将文件夹与普通分区合到一起

![合并后的四个标签和文件夹映射](assets/tabs-040.png)

- **切换标签**　拖动标签重排，拖出恢复独立分区，Ctrl + Tab 切换。普通分区与文件夹映射可以放在一起。
- **收纳文件**　拖到收缩条，等分区展开后再放入。普通分区保存引用，映射默认复制，按住 Shift 放入映射会移动原件。F2 直接更名，右击使用系统命令。
- **临时访问**　按 Ctrl + Alt + P 临时调出文件夹映射，Ctrl + E 用 Everything 搜索当前目录。选中文件按空格速览。
- **迁移**　在原电脑上备份 Fences 布局，进入「功能中心 → 从 Fences 迁移」。可预览、补齐映射、合并标签、保存快照和撤回。原版备份不含文件本身。请核对 Fences 6 的标签和页码，未识别的关系可在预览中手动组合。[查看迁移步骤和兼容范围](QUICKSTART.md#从-fences-迁移)

## 让速览跟着文件大小变化

选中文件按空格。速览根据首屏内容确定尺寸后再显示，读取时可按 Esc 取消。横版和竖版 PDF 可以自动调整窗口比例，在「速览设置」中拖动滑杆可设占屏上限。点击「适宽」放大文字，Ctrl + 0 恢复整页。看 EML 和 MSG 邮件时点正文图或附件图放大，左右键切换，Esc 回到原文。联网图片默认关闭。

<p align="center"><img src="assets/preview-040.png" width="29%" alt="竖版 PDF 第 13 页"> <img src="assets/mail-040.png" width="59%" alt="邮件里的正文图与图片附件"></p>

## 把图片中的文字变成可以使用的内容

按 Ctrl + Alt + A 截图、标注或贴图。按 Ctrl + Alt + O 提取文字，按 Ctrl + Alt + T 识别并中英互译。识别与翻译均在本机完成。

![Lens 识别并翻译示例图片](assets/lens-030.png)

## 让重复工作只设置一次

按 Ctrl + Alt + J 打开 AI 工具工坊。输入「从文本中提取邮箱，忽略大小写去重，然后按行编号」，检查草稿、试跑并保存。可把工具固定到分区，按 Ctrl + J 再用。

工坊有本地规则，也可接入 OpenAI API、豆包、WorkBuddy 与 DeepSeek。在线生成需要自行配置对应服务。只想批量建目录时，直接在「文件工具」选择「Excel 批量建目录」，选表格和目标位置，预览后确认。

![工具工坊中的本地规则和试跑结果](assets/workshop-030.png)

## 在笔记本上使用

「功能中心」右上方可切换紧凑、标准、宽松三档。默认使用紧凑模式。主窗口按显示缩放和任务栏位置适配可用空间，窄屏自动收起导航文字。窗口宽度低于 716 个逻辑单位时，紧凑模式自动改成两列。小屏使用收藏或 AI 工具工坊时，保存和运行按钮仍可触达。

![深色紧凑模式，716 × 416 的主窗口示例](assets/compact-050.png)

## 安装与升级

1. 使用 Windows 10 或 11 x64，准备 .NET Framework 4.8 和 Microsoft Edge WebView2 运行时。
2. 升级前保存布局快照，从托盘退出旧版。需要迁移的用户请在原程序中先保存布局，再暂停该程序的桌面管理。
3. [下载 ZIP](https://github.com/Utopian1025/Docks-releases/releases/tag/v0.5.0)，完整解压到固定目录。运行 `Maasdocks\Maasdocks.exe`，保留全部子目录。无需另装 Python 或 QuickLook。
4. 快捷键冲突时以托盘和应用设置为准。Everything 搜索需要本机安装对应应用，OCR 需要 Windows 的识别语言组件。

[查看历史版本](CHANGELOG.md)　·　[常用快捷键、恢复方式和文件操作说明](QUICKSTART.md)
