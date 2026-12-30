# BuddyDesk

Windows x64 本地网关桌面客户端，提供账号管理、模型目录、接入指引和用量统计。基于 [workbuddy2api-hub](https://github.com/niyouqianma/workbuddy2api-hub) 的独立定制版，与上游分开发行。本仓库只发布安装包、校验文件及说明。

**[下载最新稳定版](https://github.com/Calen-L/buddydesk-releases/releases/latest)**

1. 请在发布页的 Assets 中下载以 `BuddyDesk-Setup-` 开头的 x64 EXE。系统需要 .NET Framework 4.8 和 Microsoft Edge WebView2 Runtime。
2. 首次使用请安装到当前用户可写的独立目录。旧版 WorkBuddy Desktop 用户请保存工作、等待请求结束后选择原目录，保留账号和设置。
3. 启动后在「账号」添加账号，再打开「接入」查看使用方法。客户端默认使用本机 8788 端口。个人电脑上的同一 Windows 用户可直接打开桌面控制台。
4. 从 1.1.0 起，在窗口右下角点击「检查更新」，发现新版后点击「一键更新」。客户端验证签名清单和安装包，备份并原位安装，完成后自动重启。「原版下载」只提供上游 ZIP。

## 安装前校验

本项目使用自签名证书，Windows 可能提示未知发布者。无需导入证书。请核对发布账号为 **Calen-L**，在下载目录打开 PowerShell，运行以下命令，将结果与该版本发布说明或同名 `.sha256` 文件逐字对比。校验不一致时请勿运行。

```powershell
Get-FileHash .\BuddyDesk-Setup-*-x64.exe -Algorithm SHA256
```

升级备份位于 `%LOCALAPPDATA%\WorkBuddyDesktop\Backups`，可能包含账号信息，请勿上传或分享。关闭窗口后网关继续运行，需完全退出时先选择「关闭网关」。上游许可见每个版本附带的 LICENSE。
