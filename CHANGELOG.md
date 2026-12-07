# Changelog

User-visible changes, newest first: new or changed settings and features, and fixes.
List each change under `## Unreleased` as it lands.

## Unreleased

## 0.8.1 — 2026-12-08

- 修正 Cyder 0.15 下按「開始遊戲」時，Cyder 顯示「啟動前準備未完成」（CYD-WIN-001）而無法啟動

## 0.8.0 — 2026-12-06

- 修正 Cyder 更新到 0.15 後無法開始遊戲：會先開啟 Cyder 更新 Windows 引擎，完成後再啟動

## 0.7.0 — 2026-11-23

- 修正關閉登入器後馬上按「開始遊戲」，認證器沒有啟動、等 60 秒後顯示「沒看到全部通道監聽」；以及遊戲關閉後偶爾沒有自動關閉登入器與背景程式

## 0.6.1 — 2026-11-05

- 選單列圖示固定為貓掌，不再隨狀態變成沙漏、遊戲手把等圖示
- 選單的「全部關閉…」改為「全部關閉」，遊戲與登入器都還沒啟動時無法按下
- 修正遊戲更新後第一次按「開始遊戲」，認證器沒有啟動、等 60 秒後顯示「沒看到全部通道監聽」：偵測到時會自動重新啟動

## 0.6.0 — 2026-10-18

- App 改為只在選單列：沒有主視窗與 Dock 圖示，開始遊戲、環境檢查、遊戲設定、更新與回報問題都在貓掌圖示的選單裡；啟動失敗時直接跳出錯誤訊息
- 開啟 App 時不再讓 macOS 進入遊戲模式

## 0.5.0 — 2026-10-16

- `MacMeow.app` 的 bundle ID 改為 `dev.lanstar.macmeow`（迴路位址的 LaunchDaemon 改為 `dev.lanstar.macmeow.loopback`）：舊版無法一鍵更新到此版，請重新下載安裝；視窗位置與檢查更新設定會回到預設
- Wine 修補：MP3 音效解碼器不再每次播放都重建 dither 表，減輕打怪、撿道具時的卡頓

## 0.4.0 — 2026-10-10

- `MacMeow.app` 的「已知問題」改為開啟已知問題與解法文件，並可另外查看已回報的問題
- 從終端機執行 `scripts/play.sh` 等腳本時沿用 `MacMeow.app` 的遊戲資料夾與遊戲設定；覆寫設定的環境變數改名為 `MACMEOW_SYNC`、`MACMEOW_GRAPHICS_BACKEND`、`MACMEOW_HUD`、`MACMEOW_MAX_FPS`、`MACMEOW_AUTO_CLOSE`、`MACMEOW_HIDE_LAUNCHER_DOCK`
- `MacMeow.app` 首頁的「Wine 設定」改名為「遊戲設定」
- 從 0.3.0 升級時，先前選的同步機制（ESync／關閉）不再沿用，會回到預設的 MSync；需要時請在「遊戲設定」重新選擇
- `MacMeow.app` 的「遊戲設定」新增「圖形後端」：預設改用 D3DMetal（需要 macOS 14 以上並安裝 CrossOver 或在 Cyder 設定安裝 GPTK），也可改選 DXMT（需要 macOS 15 以上）；無法使用時依 D3DMetal → DXMT → DXVK → wined3d 的順序自動改用第一個可用的，不再在 macOS 13、14 退回最慢的 wined3d
- `MacMeow.app` 的「遊戲設定」新增「FPS 上限」：60、120、144 或不限制（預設），D3DMetal、DXMT 與 DXVK 都適用
- `MacMeow.app` 的「遊戲設定」新增「顯示效能 HUD」：在遊戲畫面顯示 FPS
- 修正 `MacMeow.app` 選擇遊戲資料夾後立刻按「開始遊戲」，偶爾會改回原本的資料夾
- 用 Homebrew 安裝時，手動刪除 `MacMeow.app` 後 `brew uninstall --cask macmeow` 不再失敗，且仍會還原修補與設定
- 修正 `MacMeow.app` 暫時讀不到環境狀態時，按「開始遊戲」會誤報「需要先安裝 Cyder」
- 修正 `MacMeow.app` 啟動途中仍可從選單執行「全部關閉」、選擇遊戲資料夾或設定本機網路位址
- 修正 `MacMeow.app` 詳細記錄超過 1000 行後不再自動捲到最新一行，以及磁碟已滿時寫入記錄會讓 App 閃退

## 0.3.0 — 2026-10-10

- `MacMeow.app` 新增「解除安裝⋯」（App 選單）：還原所有修補與設定、移除本機網路位址與 App 的設定記錄，並把 App 移到垃圾桶，不必再執行 `uninstall.sh`
- 用 Homebrew 安裝的，`brew uninstall --cask macmeow` 會一併還原所有修補與設定（`brew upgrade` 不受影響）
- 用 Homebrew 安裝的 `MacMeow.app` 有新版本時，改為提示在終端機執行 `brew upgrade --cask macmeow`（可一鍵複製）
- 修正 `MacMeow.app` 視窗內容（例如展開詳細記錄）比螢幕高時超出螢幕；現在視窗最高到螢幕可用高度，其餘內容可捲動
- 可以用 Homebrew 安裝：`brew install --cask xlanstar/tap/macmeow`
- 修正其他 Cyder bottle 或其他私服的 `MapleStory.exe` 執行中時，開始遊戲會誤判貓貓谷「已在執行中」而不啟動；現在只認遊戲資料夾內的程式
- 修正從 `MacMeow.app` 產生的診斷檔中，程序清單缺少登入器與認證器
- 修正開始遊戲時若只剩前一次的認證器或 HostShield 殘留，會連同 Cyder 內其他正在執行的遊戲一起關閉；現在只結束貓貓谷自己的程式
- 修正 App 查詢狀態與開始遊戲或「全部關閉」同時進行時，可能誤報「請先關閉所有 Cyder 遊戲」或「Wine 仍在執行」；Cyder 有其他 bottle 開著時，「全部關閉」不再等到逾時後誤報失敗
- `MacMeow.app` 新增一鍵更新：自動檢查新版本，按「更新」即下載、安裝並重新開啟 App，網路中斷時會等待並從中斷處繼續下載；也可從選單「檢查更新⋯」手動檢查
- `uninstall.sh` 會把 Cyder 設定（語系、繪圖後端、同步機制）還原為原值，並加回遊戲資料夾的下載隔離標記（舊版已修改的項目沒有記錄原值，無法還原）

## 0.2.0 — 2026-10-09

- `MacMeow.app` 按左上角關閉鈕改為隱藏視窗並從 Dock 移除圖示，不再結束 App；新增選單列貓掌圖示，可叫回主視窗、開始遊戲或全部關閉
- 改以 `.dmg` 發佈：開啟後的視窗有圖解說明，把 `MacMeow.app` 拖到「應用程式」即可安裝，不必再解壓縮 zip
- `MacMeow.app` 新增「回報問題」：在 App 內填寫後開啟已填好內容的 GitHub issue，並自動產生隱藏個人資訊的診斷檔；啟動失敗時可直接「回報此問題」
- 新增 `scripts/report.sh`：輸出可貼到 issue 的環境資訊，或打包診斷檔
- 已知問題：按住 Command 再按 A／Z／X／C／V 會變成 Ctrl（見 docs/known-issues.md）
- 修正 `MacMeow.app` 展開「詳細記錄」時，記錄面板在淡入過程中與上方卡片重疊
- `MacMeow.app` 視窗背景與主要按鈕改為單色，展開或收合「詳細記錄」時背景不再閃爍
- `MacMeow.app` 移除設定視窗：同步機制改在首頁獨立的「Wine 設定」區塊切換
- `MacMeow.app` 精簡首頁：移除標題下的版本說明與狀態卡片的說明文字，連線通道進度條改為填滿整個寬度
- 關閉遊戲後自動關閉登入器、HostShield 等背景程式，Wine 也會完整結束，不必再按「全部關閉」；不影響其他 Cyder 遊戲（`AUTO_CLOSE=0` 可停用）
- 自動收尾與「全部關閉」會一併結束 Cyder 每次啟動後遺留的背景程序
- `MacMeow.app` 的「Wine 設定」新增「遊戲關閉時自動收尾」開關；選單新增「遊戲 → 顯示登入器」（⌘L）

## 0.1.0 — 2026-10-09

首次釋出：可在 Apple Silicon Mac 以 Cyder 執行貓貓谷原版登入流程並進入遊戲，不修改任何遊戲或登入器檔案。

- `MacMeow.app`：原生 SwiftUI 視窗，含環境檢查清單、啟動進度、連線通道狀態、詳細記錄，以及「開始遊戲」「全部關閉」「重新啟動」；需要 macOS 13 以上
- `MacMeow.app` 設定：遊戲資料夾、同步機制
- 第一次啟動自動完成：選擇遊戲資料夾、管理員授權設定本機網路、套用 Cyder 修補、安裝 VB6 執行環境、調整 Cyder 設定
- 網路：lo0 加入 HostShield 通道位址與 202.80.104.28，並以 LaunchDaemon 開機自動套用
- Cyder wineserver：關閉 bind 127.x → 127.0.0.1 改寫
- Wine 修補：`wsock32!recv` 獨立化（修正遊戲凍結）、advapi32 CSP 常駐（修正 rsaenh 反覆載入）；套用前比對 `SHA256SUMS`
- Cyder 設定：zh_TW、DXMT、MSync
- 啟動時等到 4 個 HostShield 通道都開始監聽才回報成功
- 套用修補時若有其他 Cyder 遊戲在執行，提示先關閉，不會自動關閉 Wine
- 指令介面：`play.sh` 啟動、`play.sh status` 列出各位址的監聽 port 數與程序、`play.sh stop` 關閉 Cyder 內所有 Windows 程式
- `uninstall.sh` 還原 Cyder engine 修補、移除本機網路位址與 LaunchDaemon、App 設定與記錄；若 Cyder 已更新 engine，不會把舊檔蓋回新版
- Releases 的 `MacMeow.app` 以 Developer ID 簽章並經 Apple 公證，下載後可直接開啟
- 已知問題：人多的地方卡頓（Themida × Rosetta SMC，見 docs/technical-notes.md）
