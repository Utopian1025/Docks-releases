# Maasdocks 0.8.11

**桌面图标按虚线框落位，所有分区可以统一视图和间距。** 本版修复了空位无法放置、松手时图标跳走和重新加载后移位的问题。

[下载完整版 · 207.6 MiB](https://github.com/Utopian1025/Docks-releases/releases/download/v0.8.11/Maasdocks-0.8.11-win-x64-Setup.exe)　·　[下载轻量版 · 47.8 MiB](https://github.com/Utopian1025/Docks-releases/releases/download/v0.8.11/Maasdocks-0.8.11-win-x64-Lite-Setup.exe)　·　[快速上手](https://github.com/Utopian1025/Docks-releases/blob/v0.8.11/QUICKSTART.md)

## DeskLayer 桌面整理

- **图标在当前页自动恢复。** 返回桌面、从睡眠恢复或切页中断后，DeskLayer 会核对图标是否仍能在原位点击。遇到画面丢失会在原页重绘，保留图标位置和主动隐藏设置。目录第一次读空时会再确认一次。
- 右击未归组图标，选「桌面图标排列 → 自由摆放」。从图标或文件名起拖，松手时保留抓取位置。已经收入分区的图标不会继续挡住旧位置。拖到另一个图标上可以交换位置，按 Esc 可取消拖动，刚放下后可按 Ctrl + Z 撤销本页上一次移动。
- **网格对齐** 支持在图标之间留空。本版改进了分区边缘、狭窄空位和多选拖放的定位。开启自动排列后手动拖动，会切换到网格对齐。
- 右击分区空白处，在「视图与排序」下选择「文件视图」或「紧凑度」，再选 **「应用到全部分区…」**。所选设置会应用到所有页面、标签和新建分区，原有排序和图标大小保持不变。
- 首次创建**文件夹映射**时会显示进度和结果。再次选择同一目录会定位到已有分区。启用 Shelf 后，可在资源管理器选中文件夹，点侧栏顶部的「将所选文件夹映射到桌面」。侧栏较窄时从「…」进入。
- 连续切换桌面时可以更快地反向翻页。修复了动画窗口失效时桌面内容可能暂时消失的问题。

## Atlas 搜索与 Aster 收藏

- 减少连续输入、切换聚焦与详表时的等待。索引在后台更新时尽量保持当前选择和滚动位置。
- 改进网页快捷方式的识别和网址图标的获取。部分需登录或限制访问的网站可能仍使用默认图标。

## 工具工坊

- 保存工具时，如果文件正被短暂读取，程序会自动重试。持续占用时保留原文件并提示保存失败。

## 安装和更新

适用于 Windows 10 / 11 x64，需 .NET Framework 4.8 和 Microsoft Edge WebView2。完整版包含本机中英翻译模型，轻量版保留增强 OCR。已安装用户可从「总览 → 常规设置 → 检查更新」升级，或在原 Windows 账户运行对应安装程序。无需先卸载，升级沿用原有目录和功能选择。

### 已知限制

软件首次启动、首次唤出搜索和快速连续操作时可能短暂停顿。部分资源管理器扩展会延缓完整右键菜单的出现。启用 Shelf 后也可从侧栏创建映射。

### 文件校验

更新清单带签名，安装程序没有 Windows 发布者证书。可核对 [完整版 SHA-256](https://github.com/Utopian1025/Docks-releases/releases/download/v0.8.11/Maasdocks-0.8.11-win-x64-Setup.exe.sha256) 和 [轻量版 SHA-256](https://github.com/Utopian1025/Docks-releases/releases/download/v0.8.11/Maasdocks-0.8.11-win-x64-Lite-Setup.exe.sha256)。

```text
a8c028e7c4e0300c076f6b14b953abd16beccfdb9c70efbd29ee8be473ff0c17  Maasdocks-0.8.11-win-x64-Setup.exe
3924b1a86411297c26f7bf5907421206f9c10c1178e999121a0a55a17e6e1d5d  Maasdocks-0.8.11-win-x64-Lite-Setup.exe
```
