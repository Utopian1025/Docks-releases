# Maasdocks 0.8.0

[下载 Windows x64 安装程序](https://github.com/Utopian1025/Docks-releases/releases/download/v0.8.0/Maasdocks-0.8.0-win-x64-Setup.exe)　·　[校验文件](https://github.com/Utopian1025/Docks-releases/releases/download/v0.8.0/Maasdocks-0.8.0-win-x64-Setup.exe.sha256)　·　[快速上手](https://github.com/Utopian1025/Docks-releases/blob/main/QUICKSTART.md)

## 让 AI 在选定窗口里帮忙

按 **Ctrl + Alt + U**，可以先问「这个开关在哪里」，看到位置后再说「帮我打开」。如果需要在两个窗口之间登记资料，点「＋ 窗口」，告诉助手从哪里读、填到哪里、怎样核对结果。它会逐步观察界面，遇到变化重新判断。快捷键可改，原有的 **Ctrl + Alt + D** 仍留给 Orbit。

- **模型可换**　支持 WorkBuddy 桌面组件、DeepSeek、豆包、WorkBuddy 云任务和自定义接口。自定义地址支持 Chat Completions、Claude Messages 和 Ollama Chat 格式。可使用已有的本机模型服务，无需 ChatGPT 账户。模型和服务授权另备。WorkBuddy 的桌面登录有时还需腾讯组件单独授权。
- **看得见进度**　可以查看本次任务记录、补充要求，或用 Windows 本机语音识别听写。可选本机 OCR，支持视觉的通道可以附上所选窗口的图像。语音和图像不会默认开启。
- **随时接手**　移动鼠标或按键可暂停，按 Esc 停止。鼠标点位、替换原文等步骤需要手动复核。已执行的动作不会撤销。请留在现场核对实际结果，登录、支付、删除和发送等由你处理。

开始后，指令、可见的短文字、控件名称和必要的任务记录会交给所选模型。仅在你打开图像选项后发送选定窗口的画面。请勿用于敏感窗口。外部服务可能计费，识别质量、操作范围和响应时间取决于所选服务、目标应用和电脑环境。

## 改善更新下载

升级时先核对本机已有组件。新的下载器会把较长的数据段分开传输，遇到暂时中断可在本次下载内从断点重试。安装前仍要验证签名清单和完整安装包。此改动在升级到 0.8.0 后生效。

## 升级与校验

已安装的用户可在「总览 → 检查更新」升级。如果旧版无法连接，完成手头操作，在原 Windows 账户运行上方安装程序并选择「升级并启动」。已有布局和收藏会保留。切换桌面管理软件前先备份布局，退出其他同类程序。

Windows 10 / 11 x64，需要 .NET Framework 4.8 与 Microsoft Edge WebView2。部分文档转换需要 Office 或 WPS。更新清单带签名，安装程序尚无 Windows 发布者证书。安装包 SHA-256 如下。

```text
7522e82a7bde7ee110fe148c6d6f92c640f66acc9e7f09ecf2ffd73cf0ad9bf0  Maasdocks-0.8.0-win-x64-Setup.exe
```
