<p align="center"><img src="assets/maasdocks.png" width="92" alt="Maasdocks"></p>

<h1 align="center">Maasdocks</h1>

<p align="center">桌面分区、文件夹映射、速览、截图翻译和自建工具，集成在一套 Windows 应用里。</p>

<p align="center"><a href="https://github.com/Utopian1025/Docks-releases/releases/download/v0.3.0/Maasdocks-0.3.0-win-x64-portable.zip"><strong>下载 0.3.0 正式版 · Windows x64</strong></a>　 · 　<a href="QUICKSTART.md">快速上手</a>　 · 　<a href="RELEASE-NOTES.md">更新与校验</a>　 · 　<a href="https://github.com/Utopian1025/Docks-releases/issues">反馈问题</a></p>

![Maasdocks 桌面工作室的布局选择](assets/desk-030.png)

## 从桌面开始

- **分区**　拖标题移动，单击改名，双击卷起。右键选择文件视图和图标大小，也可单独调整标题、背景与文件名的样式。
- **映射与翻页**　用 Ctrl + Alt + P 把常用文件夹临时放到眼前。把项目拖向桌面边缘，翻页后移进页面再放下。也可在桌面按 Alt + 左右方向键或使用 Alt + 滚轮。
- **搜索与预览**　在映射中用 Ctrl + E 调用 Everything，或从超级收藏展开的文件夹直接搜索。选中文件按空格，用 Glimpse 查看内容，再用方向键切换。
- **分类和恢复**　按文件名、类型、时间等条件自动整理，切换布局前保存快照。隐私模式可遮住标题、图标和文件名。

## 把图片中的文字变成可以使用的内容

按 Ctrl + Alt + A 截图、标注或贴图。按 Ctrl + Alt + O 提取文字，按 Ctrl + Alt + T 识别并中英互译。识别与翻译均在本机完成。

![Lens 识别并翻译示例图片](assets/lens-030.png)

## 让重复工作只设置一次

按 Ctrl + Alt + J 打开 AI 工具工坊。输入「从文本中提取邮箱，忽略大小写去重，然后按行编号」，检查草稿、试跑并保存。可把工具固定到分区，按 Ctrl + J 再用。

工坊有本地规则，也可接入 OpenAI API、豆包、WorkBuddy 与 DeepSeek。在线生成需要自行配置对应服务。只想批量建目录时，直接在「实用工具」选择「Excel 批量建目录」，选表格和目标位置，预览后确认。

![工具工坊中的本地规则和试跑结果](assets/workshop-030.png)

## 安装与升级

1. 使用 Windows 10 或 11 x64，准备 .NET Framework 4.8 和 Microsoft Edge WebView2 运行时。
2. 升级前保存布局快照，从托盘退出旧版。其他桌面整理程序请先停止接管桌面。
3. [下载 ZIP](https://github.com/Utopian1025/Docks-releases/releases/tag/v0.3.0)，完整解压到固定目录。运行 `Maasdocks\Maasdocks.exe`，保留全部子目录。无需另装 Python 或 QuickLook。
4. 快捷键冲突时以托盘和应用设置为准。Everything 搜索需要本机安装对应应用，OCR 需要 Windows 的识别语言组件。

[查看历史版本](CHANGELOG.md)　·　[常用快捷键、恢复方式和文件操作说明](QUICKSTART.md)
