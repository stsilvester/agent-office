# Agent Office

> [!NOTE]
> 這是個人開發、自用的小工具，與其他名稱相同或相近的「Agent Office」專案、產品或服務都沒有關係。不提供支援，也不保證之後的版本相容。
>
> A personal tool for my own use. Not affiliated with any other project, product or service named "Agent Office". No support or compatibility guarantees.

Windows 上的 Claude Code 監看工具：在系統匣列出目前運作中的 Claude Code session 與 subagent，以及它們的狀態（執行中、等你回應、等候背景工作、閒置、失聯）。資料只來自 Claude Code hook，不送指令、不中止 agent。

本 repo 只放發行檔。

## 安裝

1. 到 [Releases](https://github.com/stsilvester/agent-office/releases/latest) 下載 `agent-office-X.Y.Z-windows-x64.zip`。
2. 解壓後雙擊 `agent-office.exe`：以預設選項安裝（登入時自動啟動），結束前會停住讓你看結果。
   也可以在終端機執行 `agent-office.exe install`。
3. 解壓的資料夾之後可以刪掉；程式裝在 `%USERPROFILE%\.agent-office\`。

需求：Windows 11（完整儀表板用 WebView2，Windows 11 內建；沒有時改開瀏覽器）。不需要管理員權限。

## 更新

v0.7.0 起內建自動更新：

- 托盤啟動約 1 分鐘後檢查一次新版（右鍵選單「啟動時檢查更新」可關閉），有新版只通知，你在托盤選單點「更新到 vX.Y.Z…」才安裝。
- 也可以在終端機執行 `%USERPROFILE%\.agent-office\agent-office.cmd update`（`--check` 只查、`--rollback` 回到上一版）。
- 更新會保留原本的自動啟動與 hook 設定；新版起不來時自動換回上一版。

檢查更新只連 `github.com` 上的這個 repo，不需要任何帳號或權杖。

## 驗證

- 每個 release 附 `SHA256SUMS.txt`。
- 自動更新使用的 `latest.json` 以 ECDSA P-256 簽章（`latest.json.sig`），程式只接受內嵌公鑰驗得過、且版本比目前新的清單，再逐一比對下載檔的大小與 SHA-256。

## 防毒軟體

執行檔沒有程式碼簽章。Avast 等防毒軟體的 CyberCapture 可能會攔下新版 exe 的第一次執行並送雲端分析（通常數小時內完成）：

- 手動下載的 `agent-office.exe` 被攔時，可等分析結果，或選擇「仍要開啟」後**再執行一次**（選「仍要開啟」時防毒軟體會不帶參數重新啟動程式）。
- 自動更新會先在暫存區試跑新版，被攔就不換檔，通知「更新等候防毒檢查」，稍後從托盤選單重試即可，不會弄壞正在使用的版本。
- 想避免每次更新都等分析，可把 `%USERPROFILE%\.agent-office\` 加入防毒軟體的例外（選用）。

## 移除

```
%USERPROFILE%\.agent-office\agent-office.cmd uninstall          移除 hook 與自動啟動
%USERPROFILE%\.agent-office\agent-office.cmd uninstall --purge  另外刪除程式與暫存資料
```

## 支持

如果這個工具對你有幫助，歡迎在 [Patreon](https://patreon.com/stsilvester) 支持我。
