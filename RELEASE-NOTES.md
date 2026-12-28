# Maasdocks 0.8.7

**快捷键被占用时，现在能查到接收程序。** 本版还改进了桌面图标的手动摆放、文件夹映射、贴边收藏和资源管理器侧栏。

[下载完整版 · 207.6 MiB](https://github.com/Utopian1025/Docks-releases/releases/download/v0.8.7/Maasdocks-0.8.7-win-x64-Setup.exe)　·　[下载轻量版 · 47.8 MiB](https://github.com/Utopian1025/Docks-releases/releases/download/v0.8.7/Maasdocks-0.8.7-win-x64-Lite-Setup.exe)　·　[快速上手](https://github.com/Utopian1025/Docks-releases/blob/v0.8.7/QUICKSTART.md)

## 查出哪个程序在用快捷键

1. 在「工具箱 → 快捷键冲突检查 → 立即检查」中选好组合键，点「检测」。也可以从「快捷键」页的冲突行点「查占用」。这一步不会执行原来的快捷键。
2. 如果列表有「设置线索」，可以先去 Everything 或 PowerToys 的对应设置核对。要确认接收方，点「定位占用程序」，出现提示后 12 秒内按一次组合键。**原程序的动作也会执行**，不确定后果时请取消。
3. 确认后可查看程序文件名、进程号和文件位置。切换到该程序改键或关闭相应绑定，保存后回到 Maasdocks 点「重新检测」。Maasdocks 自己的绑定可以直接修改。

定位使用按需启动的 32 位和 64 位诊断组件，只核对此次选择的全局热键通知。隐私模式跳过其他程序的设置核对。权限不同、程序自行拦截、系统保留或组件加载失败时，可能无法确认接收方。

## DeskLayer 桌面

- 在未归组图标的右键菜单选「桌面图标排列 → 手动自由摆放」。拖动时保留抓取位置，单个图标可与另一个交换位置，多选可一起移动。图标选中边框统一为正方形，指向可查看长名称。
- 普通 Delete 将文件移到回收站。Shift + Delete 会先询问是否永久删除，默认取消。
- 从文件夹右键创建映射时显示结果。已有映射可定位到所在页。启用 Shelf 和 DeskLayer 后，也能从侧栏「… → 将当前目录映射到桌面」操作。
- 修复壁纸遮住图标层、窗口最小化和退出 Peek 后图标未恢复的情况。在「DeskLayer → 设置 → 桌面页面 → 桌面显示」可关闭双击空白隐藏，或点「恢复桌面显示」。

## Aster 收藏

- 贴边半圆与完整圆盘沿用相同直径，展开后隐藏圆形把手。右击边缘细条，在「贴边形态」切换到「竖向收藏栏」。
- Shelf 贴合资源管理器窗口。拖边缘可调宽，双击边缘恢复默认。展开菜单或拖放时保持可见。
- 网址收藏在缺少图标或缓存损坏时可以重新获取站点图标。隐私模式下不自动联网，部分需要登录的网站无法获取图标。

## 安装和更新

适用于 Windows 10 / 11 x64，需 .NET Framework 4.8 和 Microsoft Edge WebView2。完整版含本机中英翻译模型，轻量版保留增强 OCR。已安装用户可从「总览 → 常规设置 → 检查更新」升级，或在原 Windows 账户运行安装程序。升级沿用原有目录和功能选择，无需先卸载。

更新清单带签名，安装程序没有 Windows 发布者证书。可核对 [完整版 SHA-256](https://github.com/Utopian1025/Docks-releases/releases/download/v0.8.7/Maasdocks-0.8.7-win-x64-Setup.exe.sha256) 和 [轻量版 SHA-256](https://github.com/Utopian1025/Docks-releases/releases/download/v0.8.7/Maasdocks-0.8.7-win-x64-Lite-Setup.exe.sha256)。

```text
06d7c751aaca5d979a71485f7c44a43b7d240114b866620423b95a82a2762fcb  Maasdocks-0.8.7-win-x64-Setup.exe
767e75879fc31708e765c8f15add243082b2d7ed5bcde3128ef5a9aa0dc65715  Maasdocks-0.8.7-win-x64-Lite-Setup.exe
```
