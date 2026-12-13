# Maasdocks 0.4.1

2026-12-13 · 正式版 · Windows 10 / 11 x64

## 修复打开速览时的闪烁

- **首次显示**　按空格后，速览先根据页面、图片和工具栏确定位置与尺寸，再显示预览。打开竖版 PDF 时不再先弹出横向空窗口。
- **换文件和翻页**　从横版切到竖版时，窗口的位置和大小一起更新。快速连续切换时，标题和内容保持对应。手动拖动窗口边缘后，同一份 PDF 翻页保留手动尺寸。
- **慢文件**　读取较慢时才显示提示。可以按 Esc 取消。在原列表再次按空格也可关闭，读取完成后不会重新弹出窗口。收藏列表会忽略长按空格产生的重复按键。
- **窗口偏好**　进入「速览设置 → 预览窗口」，打开「适应文件比例」，拖动「占屏上限」至 45% 到 100% 之间。默认 94%。看竖版文档想放大文字时可选择「PDF 默认适宽显示」，按 Ctrl + 0 返回整页。

## 升级

已经安装的用户请先保存布局快照，从托盘退出旧版。将 ZIP 完整解压到固定目录，运行 `Maasdocks\Maasdocks.exe`，保留全部子目录。需要 .NET Framework 4.8 与 Microsoft Edge WebView2 运行时。详细用法见 [快速上手](https://github.com/Utopian1025/Docks-releases/blob/main/QUICKSTART.md)。

[下载 Windows x64 便携版](https://github.com/Utopian1025/Docks-releases/releases/download/v0.4.1/Maasdocks-0.4.1-win-x64-portable.zip)　·　[校验文件](https://github.com/Utopian1025/Docks-releases/releases/download/v0.4.1/Maasdocks-0.4.1-win-x64-portable.zip.sha256)　·　[0.4.0 的功能与迁移说明](https://github.com/Utopian1025/Docks-releases/blob/main/history/v0.4.0.md)

ZIP 共 201,451,990 字节，SHA-256 为 `01d8836452c94a890a8f9d52b0bdcf7c96ba01ac2470e39e8157a38ce87a1bdc`。两个主程序未签名。可在 PowerShell 中核对下载文件。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Maasdocks-0.4.1-win-x64-portable.zip
```
