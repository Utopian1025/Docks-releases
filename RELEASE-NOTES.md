# Maasdocks 0.8.13

**未归组的桌面图标现在可以排到首行和末行。** 同一屏幕、图标尺寸与间距下，各页使用相同的网格。移动或收起分区不会挤走旁边的图标。

[下载完整版 · 207.6 MiB](https://github.com/Utopian1025/Docks-releases/releases/download/v0.8.13/Maasdocks-0.8.13-win-x64-Setup.exe)　·　[下载轻量版 · 47.8 MiB](https://github.com/Utopian1025/Docks-releases/releases/download/v0.8.13/Maasdocks-0.8.13-win-x64-Lite-Setup.exe)　·　[快速上手](https://github.com/Utopian1025/Docks-releases/blob/v0.8.13/QUICKSTART.md)

## DeskLayer 桌面图标

- **把图标放进空位。** 拖到桌面空白处，按虚线框的位置松手。即使方格边缘碰到分区标题，也可以放下。拖到分区上松手仍可加入分区。
- **用足可用空间。** 先计算能放几行、几列，再分配边距。只有相邻图标之间需要间距。自由摆放保留手动位置，网格对齐与自动排列会按可用空间重新计算落点。
- **选择是否避让。** 右击未归组图标，选「桌面图标排列 → 图标避开分区」，也可在 DeskLayer 设置的「桌面页面」中调整。默认关闭。展开的分区可能盖住已有图标，收起或移开分区即可查看。想按新规则重排当前页，点「立即排列本页」。

## Glimpse 速览

打开 PDF 时，短暂的读取失败会自动重试。文件被独占、同步尚未完成、权限不足或缺少阅读组件时，速览会分别说明原因。解除占用或同步完成后按 **F5** 可重试。

## 安装和更新

适用于 Windows 10 / 11 x64，需要 .NET Framework 4.8 和 Microsoft Edge WebView2。完整版包含本机中英翻译模型，轻量版保留增强 OCR。已安装用户可从「总览 → 常规设置 → 检查更新」升级，或在原 Windows 账户运行对应安装程序。升级沿用原有目录和功能选择。

### 已知限制

打开的分区与系统保留区域仍会优先接收鼠标操作。文件尚未同步到本机时，首次速览速度取决于存储服务和网络。

### 文件校验

更新清单带签名，安装程序没有 Windows 发布者证书。可核对 [完整版 SHA-256](https://github.com/Utopian1025/Docks-releases/releases/download/v0.8.13/Maasdocks-0.8.13-win-x64-Setup.exe.sha256) 和 [轻量版 SHA-256](https://github.com/Utopian1025/Docks-releases/releases/download/v0.8.13/Maasdocks-0.8.13-win-x64-Lite-Setup.exe.sha256)。

```text
a776580682ae1afe75dce751190aa6509cca7730957d1fa305335ebf960c631e  Maasdocks-0.8.13-win-x64-Setup.exe
4fc2c769d511fb8c7b439f85552087fcea15c3fb7adc290611d36e68556c9cc4  Maasdocks-0.8.13-win-x64-Lite-Setup.exe
```
