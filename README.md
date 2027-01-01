# WorkBuddyDesk

WorkBuddyDesk 把模型账号接入统一的 API 网关，方便你在兼容 OpenAI 的客户端中调用模型、查看用量和管理密钥。

**只在自己的 Windows 电脑上使用，选桌面版。多台电脑共用一个网关，或需要在 Linux 上部署，选服务器版。** 服务器版只需安装在提供服务的机器上，其他电脑使用现有的 AI 客户端即可。

## 下载安装包

| 版本 | 安装平台 | 直接下载 | 文件校验 |
| --- | --- | --- | --- |
| [桌面版 1.1.8](https://github.com/Calen-L/workbuddydesk/releases/tag/v1.1.8) | Windows x64 | [下载桌面版 EXE](https://github.com/Calen-L/workbuddydesk/releases/download/v1.1.8/WorkBuddyDesk-Setup-1.1.8-x64.exe) | [SHA-256](https://github.com/Calen-L/workbuddydesk/releases/download/v1.1.8/WorkBuddyDesk-Setup-1.1.8-x64.exe.sha256) |
| [服务器版 1.0.3](https://github.com/Calen-L/workbuddydesk/releases/tag/server-v1.0.3) | Linux x64 / ARM64 | [下载 Linux 压缩包](https://github.com/Calen-L/workbuddydesk/releases/download/server-v1.0.3/WorkBuddyDesk-Server-1.0.3-linux.tar.gz) | [SHA-256](https://github.com/Calen-L/workbuddydesk/releases/download/server-v1.0.3/WorkBuddyDesk-Server-1.0.3-linux.tar.gz.sha256) |
| [服务器版 1.0.3](https://github.com/Calen-L/workbuddydesk/releases/tag/server-v1.0.3) | Windows x64 | [下载服务器版 EXE](https://github.com/Calen-L/workbuddydesk/releases/download/server-v1.0.3/WorkBuddyDesk-Server-Setup-1.0.3-x64.exe) | [SHA-256](https://github.com/Calen-L/workbuddydesk/releases/download/server-v1.0.3/WorkBuddyDesk-Server-Setup-1.0.3-x64.exe.sha256) |

[桌面版安装](#桌面版安装) · [服务器版部署](#服务器版部署) · [下载完整部署教程](https://github.com/Calen-L/workbuddydesk/releases/download/server-v1.0.3/WorkBuddyDesk-Server-1.0.3-Deploy.md) · [全部版本](https://github.com/Calen-L/workbuddydesk/releases)

> Windows 安装包使用自签名证书，系统可能提示未知发布者。请确认发布账号为 **Calen-L**，并在安装前[核对文件摘要](#安装包校验)。Linux x64 已在 WSL 中试装，ARM64 尚未实机验证。

## 功能区别

两个版本共用十个页面，包括总览、账号、接入、模型目录、用量、自动化任务、媒体、路由调度、设置和日志。都支持快捷搜索、切换主题和折叠设置。

| 使用场景 | 桌面版 | 服务器版 |
| --- | --- | --- |
| 管理方式 | Windows 独立窗口，客户端自启的网关可免密进入 | 浏览器登录管理后台，需要管理密码 |
| 模型调用地址 | 本机 `http://127.0.0.1:8788/v1` | 部署者配置的地址，如 `https://api.example.com/v1` |
| 访问控制 | 按本机网关的 API Key 设置校验 | 对外调用必须使用已启用的模型 API Key |
| 关闭网关 | 停止本机网关，可在客户端重新启动 | 暂停对外调用，管理网页保持在线，可随时恢复 |
| 版本更新 | 在客户端检查、下载并一键安装 | 在网页检查和下载对应平台的安装包，手动升级 |

### 本次更新

- BuddyDesk 现名 **WorkBuddyDesk**。仓库已迁至 [Calen-L/workbuddydesk](https://github.com/Calen-L/workbuddydesk)。已有用户请保留原安装目录，无需重新安装。旧客户端仍能检查更新，发布页中同版本的旧名安装包用于兼容，两份安装包内容一致。
- 「设置 → 系统与维护」集中管理版本与更新、历史版本、数据备份与恢复、存储与日志和关于信息。网关 v2.9.6 是内置组件版本。
- 从正式版原目录升级后，桌面端可凭完整缓存恢复 1.1.7，服务器可凭升级快照恢复 1.0.2。仅在前版文件校验通过时提供恢复。确认后程序会重启，保留当前账号、配置与用量。全新安装没有历史版本。
- 模型参数在「模型目录 → 批量操作与参数」调整。请求保护位于「设置 → 模型与路由」，默认关闭，适用于 Python 网关。服务器固定使用 Python。

## 桌面版安装

1. 在 Windows x64 上安装 **Microsoft Edge WebView2 Runtime** 和 **.NET Framework 4.8**。已安装可跳过。
2. 双击桌面版 EXE，选择当前用户可写的独立目录。旧版 WorkBuddy Desktop 用户请先保存工作，等待请求结束，选择原安装目录以保留账号和设置。
3. 打开 **WorkBuddyDesk**，在「账号」添加上游账号，在「模型目录」复制模型 ID。
4. 在「接入」复制 Base URL 和所需的 API Key，填入 AI 客户端，选择刚才的模型并发送一条测试消息。

关闭窗口后网关仍会运行。要完全退出，请先点「关闭网关」，再关闭窗口。

## 服务器版部署

准备一台 Linux 或 Windows 主机。跨公网调用需要部署者自行准备域名、证书和 HTTPS 反向代理。下文的 `api.example.com` 请替换为自己的 API 域名。

### 1. 安装并启动

**Linux** 需要 Python 3.9 或更高版本，含 `ssl` 和 `sqlite3`。无需桌面环境。在存放压缩包的目录中执行以下命令。

```sh
tar -xzf WorkBuddyDesk-Server-1.0.3-linux.tar.gz
cd WorkBuddyDesk-Server
sh install.sh
"$HOME/.local/opt/buddydesk-server/start.sh"
```

**Windows** 双击服务器版 EXE，选择独立目录，从开始菜单启动 **WorkBuddyDesk Server**。安装包内置 Python。请与桌面版分开安装。

首次启动时输入 API 域名，如 `https://api.example.com`，然后设置至少 10 个字符的管理密码。程序会自动补全 `/v1`。前台运行时请保持服务终端打开。

<details>
<summary>Linux 后台运行（可选，需支持 systemd 用户服务）</summary>

完成首次配置后按 Ctrl+C 退出前台服务，在解压后的 `WorkBuddyDesk-Server` 目录中执行以下命令。

```sh
sh install.sh --service
systemctl --user status buddydesk-server
```

</details>

### 2. 打开管理网页

在服务器本机访问 `http://127.0.0.1:8790`，输入管理密码。远程管理 Linux 服务器时，可在自己的电脑上建立 SSH 隧道。

```sh
ssh -N -L 8790:127.0.0.1:8790 用户名@服务器地址
```

保持 SSH 连接，在自己电脑的浏览器打开 `http://127.0.0.1:8790`。如需长期使用独立管理域名，请参考[受限 HTTPS 管理站点配置](https://github.com/Calen-L/workbuddydesk/releases/tag/server-v1.0.3)。

### 3. 配置公网 API

**管理端口 `8790` 仅供管理员使用。** 同机部署时，公共 HTTPS 站点只需把 `/v1/` 转发到 `127.0.0.1:8789`，无需向公网开放 `8789` 和 `8790`。

<details>
<summary>展开 Nginx 配置示例</summary>

在已配置域名和证书的 API 站点 `server` 块中加入以下内容。保留原请求路径和认证头，关闭代理缓冲以支持流式响应。

```nginx
location /v1/ {
    proxy_pass http://127.0.0.1:8789;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header Authorization $http_authorization;
    proxy_buffering off;
    proxy_read_timeout 600s;
}
```

反向代理在容器或另一台主机上时，`127.0.0.1` 指向代理自身。请按[完整部署教程](https://github.com/Calen-L/workbuddydesk/releases/tag/server-v1.0.3)配置网关私有地址和访问限制。

</details>

### 4. 连接其他电脑

1. 管理员在「账号」添加上游账号，在「接入」为每位使用者创建独立的模型 API Key。
2. 使用者在 AI 客户端填写「接入」显示的 **Base URL** 和分配的 **API Key**，再选择「模型目录」中的模型 ID。请勿分享管理密码。
3. 发送一条测试消息。也可以在已设置 `OPENAI_API_KEY` 的终端里验证模型列表。

```sh
curl -i https://api.example.com/v1/models -H "Authorization: Bearer $OPENAI_API_KEY"
```

正常时返回模型列表。返回 `401` 时检查密钥是否有效，`503` 时先确认网关是否暂停，`502` 时检查服务进程和代理上游地址。

## 安装包校验

在下载目录执行对应命令，将结果与下载表中同一行的 SHA-256 文件对照。摘要不一致时请勿运行。Windows 用户无需导入自签名证书。

**Windows PowerShell**

```powershell
Get-FileHash .\WorkBuddyDesk-*.exe -Algorithm SHA256
```

**Linux** 同时下载压缩包和对应的 `.sha256` 文件，放在同一目录。

```sh
sha256sum -c WorkBuddyDesk-Server-1.0.3-linux.tar.gz.sha256
```

## 更新与备份

- **桌面版**从 1.1.0 起支持右下角「检查更新 → 一键更新」。客户端会校验签名清单和安装包，备份后原位安装并重启。早于 1.1.0 的版本请手动覆盖安装。备份位于 `%LOCALAPPDATA%\WorkBuddyDesktop\Backups`。
- **服务器版**在网页点击「检查更新」，安装包会下载到浏览器所在电脑。将安装包传到服务器，停止服务进程，备份安装目录下的 `data`，再安装到原目录并重新启动。仅点击「关闭网关」时，管理进程仍在运行。
- 备份和 `data` 可能含账号及密钥信息，请勿公开或分享。

---

WorkBuddyDesk 基于 [workbuddy2api-hub](https://github.com/niyouqianma/workbuddy2api-hub) 独立定制。本仓库提供安装包、校验文件和使用说明。上游 MIT 许可见各版本附带的 `LICENSE`。
