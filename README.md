# Agent Office

**English** | [繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

> [!NOTE]
> A personal tool for my own use. Not affiliated with any other project, product or service named "Agent Office". No support or compatibility guarantees.

A Claude Code monitor for Windows: it lists every Claude Code session and subagent running right now in the system tray, with its state (running, waiting for you, waiting on background work, idle, interrupted, stale). It also shows how much of your plan usage is left. Session states come from Claude Code hooks and the session files Claude Code keeps on this computer. It never sends commands to Claude or stops an agent.

This repository contains release builds only.

<p>
  <img src="images/panel-en.png" alt="Tray panel" width="400">
  <img src="images/dashboard-en.png" alt="Dashboard" width="330">
</p>

*The tray panel (left) and the dashboard (right). Sample data.*

## Install

1. Download `agent-office-X.Y.Z-windows-x64.zip` from [Releases](https://github.com/stsilvester/agent-office/releases/latest).
2. Unzip it and double-click `agent-office.exe`. It installs with the default options (start at sign-in) and waits so you can read the result.
   You can also run `agent-office.exe install` from a terminal.
3. You can delete the unzipped folder afterwards. The program is installed to `%USERPROFILE%\.agent-office\`.

Requirements: Windows 11 (the full dashboard uses WebView2, built into Windows 11; without it the dashboard opens in your browser). No administrator rights needed.

## Language

The tray menu, panel, notifications and dashboard are available in English, Traditional Chinese, Simplified Chinese and Japanese. They follow your Windows display language by default; change it from the tray menu under "語言 / Language". Terminal command output is currently in Traditional Chinese only.

## Plan usage

The panel and the dashboard show how much of your plan's limits is left and when they reset. The numbers come from the copy Claude Code keeps in `~/.claude.json`. When you open the panel or look at the dashboard and that copy is older than 5 minutes, Agent Office runs your installed `claude.exe` once in the background to renew it. No prompt is sent and nothing is charged. Agent Office does not read your sign-in token and does not contact Anthropic itself. Turn it off with "Show plan usage" in the tray menu.

## Updates

- About a minute after the tray starts, it checks for a new version once (turn this off with "Check for updates at startup" in the tray menu). When there is one, you get a notification: click it and choose "Yes", or choose "Update to vX.Y.Z…" in the tray menu.
- Turn on "Install updates automatically" in the tray menu (off by default) to install new versions as soon as they are found.
- From a terminal: `%USERPROFILE%\.agent-office\agent-office.cmd update` (`--check` only checks, `--rollback` goes back to the previous version).
- Updates keep your start-at-sign-in setting and hook options. If the new version fails to start, the previous one is put back automatically.

Checking for updates only contacts this repository on `github.com`. No account or token is needed.

## Verification

- Every release includes `SHA256SUMS.txt`.
- The `latest.json` manifest used by updates is signed with ECDSA P-256 (`latest.json.sig`). The program only accepts a manifest that verifies against its built-in public keys and names a newer version, then checks each downloaded file's size and SHA-256.

## Antivirus

The executables are not code-signed. Antivirus software such as Avast (CyberCapture) may hold a new exe the first time it runs and send it for cloud analysis, which usually finishes within a few hours:

- If the `agent-office.exe` you downloaded is held, wait for the result, or choose "Run anyway" and **run it once more** (with "Run anyway" the antivirus restarts the program without its command-line arguments).
- Updates first test-run the new version in a staging folder. If it is held, nothing is replaced and a notification tells you the update is waiting on the antivirus check; retry later from the notification or the tray menu. The version you are using is never broken.
- To avoid the wait on every update, you can add `%USERPROFILE%\.agent-office\` to your antivirus exclusions (optional).

## Uninstall

```text
%USERPROFILE%\.agent-office\agent-office.cmd uninstall          remove the hooks and start-at-sign-in
%USERPROFILE%\.agent-office\agent-office.cmd uninstall --purge  also delete the program and its data
```

## Support

If this tool helps you, you can support me on [Patreon](https://patreon.com/stsilvester).
