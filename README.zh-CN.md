# Agent Office

[English](README.md) | [繁體中文](README.zh-TW.md) | **简体中文** | [日本語](README.ja.md)

> [!NOTE]
> 这是个人开发、自用的小工具，与其他名称相同或相近的“Agent Office”项目、产品或服务都没有关系。不提供支持，也不保证之后的版本兼容。

Windows 上的 Claude Code 监控工具：在系统托盘列出当前运行中的 Claude Code 会话与子代理，以及它们的状态（运行中、等待你回复、等待后台任务、空闲、已中断、失联）。也显示套餐的剩余用量。会话状态来自 Claude Code hook 与它保存在本机的会话登记文件，不发送指令、不中止 agent。

本仓库只存放发行文件。

<p>
  <img src="images/panel-zh-CN.png" alt="托盘小面板" width="400">
  <img src="images/dashboard-zh-CN.png" alt="完整仪表板" width="330">
</p>

*左为托盘小面板，右为完整仪表板。示意数据。*

## 安装

1. 到 [Releases](https://github.com/stsilvester/agent-office/releases/latest) 下载 `agent-office-X.Y.Z-windows-x64.zip`。
2. 解压后双击 `agent-office.exe`：以默认选项安装（登录时自动启动），结束前会停住让你查看结果。
   也可以在终端执行 `agent-office.exe install`。
3. 解压的文件夹之后可以删除；程序安装在 `%USERPROFILE%\.agent-office\`。

要求：Windows 11（完整仪表板使用 WebView2，Windows 11 内置；没有时改用浏览器打开）。不需要管理员权限。

## 界面语言

托盘菜单、小面板、通知与仪表板支持简体中文、English、繁體中文、日本語，默认跟随 Windows 的显示语言；可在托盘右键菜单“語言 / Language”中切换。终端命令的输出目前只有繁体中文。

## 剩余用量

小面板与仪表板会显示套餐各项限制的剩余百分比与重置时间。数字取自 Claude Code 保存在 `~/.claude.json` 的缓存；打开小面板或查看仪表板时，若缓存超过 5 分钟，会在后台运行一次你已安装的 `claude.exe` 来更新，不发送提问、不产生费用。Agent Office 不读取登录令牌，也不自行连接 Anthropic。可从托盘右键菜单“显示用量”关闭。

## 更新

- 托盘启动约 1 分钟后检查一次新版本（可在右键菜单取消“启动时检查更新”）。有新版本时会通知，点击通知并选择“是”，或在托盘菜单点击“更新到 vX.Y.Z…”即可安装。
- 勾选右键菜单“自动安装更新”（默认关闭）后，发现新版本就直接更新。
- 也可以在终端执行 `%USERPROFILE%\.agent-office\agent-office.cmd update`（`--check` 只检查、`--rollback` 回到上一版本）。
- 更新会保留原来的自动启动与 hook 设置；新版本无法启动时自动换回上一版本。

检查更新只连接 `github.com` 上的这个仓库，不需要任何账号或令牌。

## 校验

- 每个 release 附带 `SHA256SUMS.txt`。
- 自动更新使用的 `latest.json` 以 ECDSA P-256 签名（`latest.json.sig`），程序只接受能用内置公钥验证、且版本比当前新的清单，再逐一核对下载文件的大小与 SHA-256。

## 杀毒软件

可执行文件没有代码签名。Avast 等杀毒软件的 CyberCapture 可能会拦截新版 exe 的首次运行并上传云端分析（通常几小时内完成）：

- 手动下载的 `agent-office.exe` 被拦截时，可以等待分析结果，或选择“仍要打开”后**再运行一次**（选择“仍要打开”时杀毒软件会不带参数重新启动程序）。
- 自动更新会先在暂存区试运行新版本，被拦截就不替换文件，并通知“更新正在等待杀毒软件检查”，稍后点击通知或从托盘菜单重试即可，不会破坏正在使用的版本。
- 如果不想每次更新都等待分析，可以把 `%USERPROFILE%\.agent-office\` 加入杀毒软件的排除项（可选）。

## 卸载

```text
%USERPROFILE%\.agent-office\agent-office.cmd uninstall          移除 hook 与自动启动
%USERPROFILE%\.agent-office\agent-office.cmd uninstall --purge  另外删除程序与暂存数据
```

## 支持

如果这个工具对你有帮助，欢迎在 [Patreon](https://patreon.com/stsilvester) 支持我。
