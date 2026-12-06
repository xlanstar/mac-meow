# 修補與根因

每個修補（含試過但未採用的做法）的症狀、根因、證據與處理方式；執行鏈與連線路徑見 [architecture.md](architecture.md#執行鏈與連線路徑)。

新增問題時沿用相同格式，依序列出用得到的欄位：症狀、根因、證據（使用的工具與數據）、修補（或結論、結果、狀態、已試無效、驗證等），沒有的欄位省略。

## 1. HostShield 無法監聽

- 症狀：HostShield 啟動失敗。
- 根因：macOS `lo0` 只有 127.0.0.1；Windows 整段 127/8 都是本機。
- 修補：`setup-loopback.sh` 加 lo0 alias 與 LaunchDaemon。

## 2. 4 個 HostShield 互搶 port 後全部退出

- 根因：Cyder/CrossOver 的 wineserver 把 `bind(127.x.x.x)` 改寫成 127.0.0.1（`connect` 不改寫）。
- 修補：`patch-cyder-loopback.sh` 關閉 wineserver 的這個改寫（做法見腳本開頭）。

## 3. 「無法登入伺服器」（`CONNECT_TO_LOGIN_FAILED`）

- 根因：登入器以 `netsh int ip add addr 1 202.80.104.28` 把官方 IP 掛到 Loopback，但 Wine 的 netsh 是 stub。
- 修補：`setup-loopback.sh` 一併把 202.80.104.28 掛到 lo0。

## 4. 認證器打不開

- 根因：VB6 程式需要 `MSVBVM60.DLL`。
- 修補：Cyder winetricks `vb6run`。

## 5. 亂碼、設定未套用

- 根因：Cyder 只在直接開 `MapleStory.exe` 時套用楓之谷設定；本流程是從 `認證器.exe` 開始。
- 修補：`cyder-settings.sh`（由 `play.sh` 呼叫）改寫 Cyder 全域設定 `wineLocale=zh_TW` 與 `graphicsBackend`（#13），子程序會繼承。

## 6. 遊戲啟動約 2 秒後凍結（recv 無限遞迴）

- 症狀：無視窗、CPU 0%、LLDB 無法暫停。
- 證據：machstack（`tools/diag/stack.sh mach`）取得 Rosetta 致命訊息 `unexpectedly need to EmulateForward on a synchronous exception`，出錯點是 `ntdll!pf_fill_left_a` 的 `push`；該執行緒 1 MB 堆疊用盡，堆疊上有 2 萬多個相同返回位址 `MachineIdLib.dll+0x89db`。
- 根因：登入器放入的 `MachineIdLib.dll` 以 Detours 分別 hook `wsock32!recv` 與 `WS2_32!recv`，兩者共用同一個「原始函式」指標。Windows 的 `wsock32!recv` 是獨立函式，Wine 的卻是 `ws2_32.recv` forwarder，因此同一函式被 hook 兩次，`recv` 自我遞迴到堆疊溢位。Rosetta 無法處理這個同步例外，例外伺服器在 abort 途中卡住，Wine 收不到 `c00000fd`，整個程序凍結。
- 修補：`patches/wsock32-distinct-recv.patch` 讓 `wsock32!recv` 成為獨立函式並呼叫 `WSARecv`，任何 hook 順序都不會繞回。

## 7. 進入遊戲世界 <1 FPS（rsaenh.dll 反覆載入）

- 證據：`+virtual` trace 中登入畫面 80 秒內 `rsaenh.dll` 被映射 23,309 次；`+crypt` 中 `CryptAcquireContextW` 單秒可達 2,113 次。
- 根因：Wine 的 `CRYPT_LoadProvider` 每次都 `LoadLibrary` CSP，`CryptReleaseContext` 時 `FreeLibrary`。Windows 上很便宜，Rosetta 上每次重新映射都要重新翻譯 x86 程式碼。
- 修補：`patches/advapi32-pin-csp.patch` 在 CSP 載入後以 `GetModuleHandleEx(PIN)` 常駐。映射次數 23,309 → 11。

## 8. 一般卡頓

- 根因：Cyder 預設不開 MSync，每次同步都要經過 wineserver。
- 修補：同 #5，`cyder-settings.sh` 寫入全域 `msync=true`（預設值見 `common.sh` 的 `MACMEOW_SETTINGS`，說明見 [settings.md](settings.md#變數)）。

## 9. 人多的地方很卡（Themida VM × Rosetta SMC，未解）

- 證據：
  - LLDB 取樣：遊戲世界中主執行緒 78% 時間在 `.themida`（Themida 虛擬機）。
  - 以下位址是 v283.2 之前的 `MapleStory.exe`（2026-10 量測），每次遊戲更新都可能改變。
  - VM 每次進出寫入鎖變數 `0x14aa316a4`（watchpoint 確認寫入指令 `0x14ae588a6` 等），它與 VM handler 跳躍表程式碼（`0x14aa31cae`…）同在 4 KB 頁 `0x14aa31000`。
  - 熱鬧城鎮（頻道 1）對比人少地方：VM 鎖切換 23,000 對 7,500 次/秒；page fault 75,000 對 13,700 次/秒；主執行緒 CPU 約 100% 對 32%；Rosetta exceptionserver CPU 21.5% 對 4.3%。
  - `experiments/smc-same-page`：程式碼與頻繁寫入的變數同頁時慢約 11,500 倍。
  - 打怪、撿道具時的掉幀（`just stack hitch 60`，D3DMetal、120 Hz）：60 秒 3,631 幀、超過 33 ms 的卡頓合計約 20 秒。依幀長分組，34–250 ms 的幀與 12 ms 以下的幀相比，page fault 59,000 對 36,000 次/秒、Rosetta exceptionserver CPU 14% 對 8.9%；卡頓期間主執行緒處於 Rosetta 執行環境的比例 18%（最多 47%）對平常 10%，其餘多在 `.themida` 區段的程式碼。卡頓期間 D3DMetal 送出命令的執行緒在等主執行緒，GPU 時間最多 34 ms。同次擷取中的其他來源：最長的一次（2.3 秒）是載入圖片的執行緒經 `D3DMTexture::ReplaceRegion` 讓 AGX 驅動在 CPU 上壓縮貼圖、主執行緒等它的鎖（佔卡頓時間 13%）；Wine 的 `l3codeca.acm` 每開一個 MP3 串流就重建 mpg123 的 dither 表（每秒 7 次、每次約 5 ms，佔主執行緒 4–5%）。
- 根因：x86 CPU 以快取行偵測自我修改程式碼，不同行就沒有成本；Rosetta 以整頁保護已翻譯的程式碼，每次寫入都要「例外、讓翻譯失效、重新翻譯、重新保護」。VM 呼叫次數與畫面上的玩家、特效數量成正比。
- 已試無效：
  - Rosetta 隱藏環境變數（`ROSETTA_*`、`CAMBRIA_*`）。
  - `experiments/smc-same-page` 的其他映射方式：MAP_JIT、一般 RWX、檔案私有映射 RWX 都沒有改善；共享記憶體 RWX（`smctest2 1`）與把程式碼放在不可執行頁（`smctest3`）會卡住。
- 結論：根治需改動遊戲記憶體，會碰到 Themida/NGS 防外掛，不採用。
- 狀態：Cyder 0.15.0（engine `CX26.3.0-W11-Cyder014`）起，人多的地方已不再明顯卡頓（使用者回報，未重新量測）；一瞬間擊敗數十隻怪時仍會短暫卡頓。

## 10. Dock 上有兩個楓之谷圖示（隱藏登入器會讓遊戲斷線，實驗性）

- 症狀：開始遊戲後，Dock 上同時有登入器與遊戲兩個 `wine` 圖示。登入器會一直把自己縮到最小，手動打開又會立刻縮小。
- 根因：每個 Wine 程式都是獨立的 macOS 程序。`winemac.drv` 在程式第一次顯示視窗時（`-[WineApplicationController transformProcessToForeground:]`）把它設成一般 App（`NSApplicationActivationPolicyRegular`），之後不會改回。登入器在遊戲執行期間要轉發遊戲連線（見 [architecture.md](architecture.md#執行鏈與連線路徑)），不能關閉。
- 不可行的做法：
  - Wine 的 `Mac Driver` 登錄選項沒有 Dock 相關設定。
  - CrossOver 的「不顯示 Dock 圖示」清單（`CW HACK 24141`）比對的是 macOS 執行檔名稱，在 Cyder 中所有程式都叫 `wine`；而且那個清單會讓程式維持 Prohibited，視窗無法輸入。
  - 從其他程序修改：`lsappinfo setinfo <ASN> -uielement` 回傳成功，但 LaunchServices 不會套用。
  - 以 CrossOver 原始碼重建 `winemac.so`：Cyder 的 `winemac.so` 另含 Cyder 自己的楓之谷修補（`engine-manifest.json` 列出的 `maplestory-cx26-*`、`a6-final-same-view-backing-sync` 等，字串如 `MapleStoryPort: not bringing BlackXchg.aes to the foreground`），部分修補的原始碼沒有公開，重建會把這些修補拿掉。
- 驗證：以 Swift 測試程式確認輔助程式（`NSApplicationActivationPolicyAccessory`）沒有 Dock 圖示，縮到最小的視窗也不會留在 Dock，而且仍可用 `deminiaturize` 還原。
- 修補：`patch-cyder-winemac.sh` 只改 Cyder engine `winemac.so` 內上述方法的兩段指令（偏移與指令見腳本開頭）：
  - `setActivationPolicy:` 的參數從固定的 `0`（Regular）改成依程式讀取的 `CaptureDisplaysForFullscreen` 登錄值，值為 `y` 的程式成為 Accessory。改過的 `winemac.so` 只能重新 ad-hoc 簽章；Cyder 的 `wine` 有 `disable-library-validation` entitlement，所以仍會載入。
  - 「已轉成前景程式就返回」的檢查從 `policy == Regular` 改成 `policy != Prohibited`，避免 Accessory 程式每次顯示視窗都重建選單並搶走焦點。
  - `launcher-dock.sh` 只對登入器寫入該值；其他程式（包含 `MapleStory.exe`）維持預設的 `n`，行為不變。這個值原本只影響全螢幕時是否鎖定螢幕，登入器不會全螢幕。
  - 登入器沒有 Dock 圖示時，Wine 會在程式被啟用時還原縮到最小的視窗（`applicationDidBecomeActive:` → `unminimizeWindowIfNoneVisible`），所以 App 的「顯示登入器」只要啟用該程序。
- 結果：`lsappinfo` 顯示登入器為 `UIElement`，Dock 的項目清單中沒有登入器；登入器視窗照常顯示並完成載入。但按「開始遊戲」後，遊戲顯示「與登入伺服器連線中斷」：
  - 遊戲的連線經過登入器在 `202.80.104.28:37629` 的轉發；此時直接連 HostShield（`127.145.37.1:37629`）可立即收到伺服器的 handshake，經登入器轉發則沒有回應。
  - 同一台機器把登入器改回一般 App（刪除登錄值）後，遊戲可以正常登入。輔助程式在視窗縮到最小後轉發停擺的確切原因（例如 macOS 對沒有可見視窗的輔助程式節流）尚未查明。
  - 結論：因為會讓遊戲斷線，改為實驗性、預設關閉（開關見 [settings.md](settings.md#變數) 的 `MACMEOW_HIDE_LAUNCHER_DOCK`）。

## 11. 關閉遊戲後登入器與 Wine 程式殘留

- 症狀：關閉遊戲後登入器還開著；兩個都關閉後，背景仍有十多個 `wine` 程序，只有「全部關閉」能清乾淨。
- 根因：
  - 登入器在 Windows 上本來就不會隨遊戲關閉。
  - `認證器.exe` 啟動的 4 個 `HostShield.exe`（各有一個 `conhost.exe`）不會自行結束。Wine 的 wineserver 要等所有非系統程式結束後，才會通知 `services.exe`、`explorer.exe` 等系統程式關閉（`server/process.c` 的 `user_processes`），所以整個 Wine 一直留著。
  - Cyder 0.13.2 可能留下一組 `CyderSwift --sentinel-connect` 與其 `bash`：supervisor 關閉 fifo 寫入端後，較晚啟動的 helper 卡在阻塞的 `open(fifo)`。Cyder `cyder/lifecycle-ux`（0.14.0-rc.1，commit `ed9e89e`）已修正。
- 修補：`session.sh` 在背景監看本專案的程式（觸發與收尾條件見 `session.sh` 開頭與 `close_session`；判斷方式見 `common.sh` 的 `session_procs`）：
  - 只結束本專案的程式，讓 Wine 自行關閉，其他 Cyder 遊戲不受影響。
  - `play.sh` 啟動時若只剩 `認證器.exe`／`HostShield.exe` 殘留，也以同樣方式收尾（見 `play.sh` 步驟 2 的註解）。
  - Wine 結束後再結束 Cyder 遺留的 sentinel（條件見 `session.sh` 的 `cleanup_sentinels`）。
- 結果：關閉登入器後，4 秒內 HostShield、`conhost` 與所有 Wine 系統程式都結束；當時殘留的 11 組 sentinel 也一併清除。

## 12. 更換遊戲字型（Wine 端無效，未採用）

- 症狀：遊戲文字的字體殘缺。
- 目標：不修改遊戲檔，從 Wine 端把遊戲文字換成其他字型（例如微軟正黑體）。
- 狀態：遊戲更新到 v283.2（`MapleStory.exe` 檔案版本 `6.283.2.0`）後，字體殘缺已修正；這是遊戲端的變更，本專案沒有因此做任何修改，也不再需要更換字型。以下是之前的嘗試紀錄。
- 已試，遊戲文字都沒有變：
  - Wine 的 `HKCU\Software\Wine\Fonts\Replacements` 把細明體、新細明體、MingLiU、PMingLiU 與韓服 UI 沿用的 Dotum／돋움／Gulim／굴림 對應到新字型。Wine 只在要求的字型不存在時才套用替換（`win32u/font.c` 的 `add_family_replacement`），使用者裝了 `mingliu.ttc` 時無效。
  - `HKLM\…\FontSubstitutes` 寫入相同名稱。Wine 11 的 `find_matching_face_by_name` 也是先找原名稱，找不到才用替代名稱，結果同上。
  - 暫時移走 `mingliu.ttc`：遊戲程序改為映射 `simsun.ttc`，字形仍是明體。
  - `FontLink\SystemLink` 把 `MSJH.TTC,Microsoft JhengHei UI` 移到 Tahoma、Microsoft Sans Serif、Lucida Sans Unicode、MS UI Gothic 的第一順位：遊戲程序改為映射 `msjh.ttc`／`msjhbd.ttc`、不再映射 `mingliu.ttc`，但遊戲畫面上的文字仍然沒變。
- 證據：以 `lsof -p <MapleStory.exe>` 看 Wine 映射的字型檔。原本 CJK 來自 Tahoma 的 SystemLink（第一順位 MINGLIU.TTC，其次 SIMSUN.TTC），所以 Wine 端設定確實生效，只是不影響主要的遊戲文字。
- 遊戲端：`Gr2D_DX11.dll` 內含 FreeType；WZ 有內嵌字型（`FONT_DATA`，Etc 下的 `NANUMGOTHIC*.img`、`SEOULNAMSAN*.img`、`YUNGOTHIC250.img` 等韓文字型），UI 節點以 `font` 指定字型名稱（Nanum Gothic、Dotum、Arial 等）。
- 可能原因（未證實）：遊戲要求一個 bottle 內沒有的字型名稱，Wine 再以 `find_any_face` 依序挑第一個支援該字集的家族（每次都映射的 `AppleLiSung-Light.ttf` 是明體，與畫面一致）；或主要文字使用遊戲自己的字型資料。
- 下一步（若要繼續）：以 `EXTRA_DEBUG=MapleStory.exe:+font just run-game` 記錄遊戲要求的字型名稱與實際選到的字型。若是不存在的名稱，可用 Replacements 指定；若是遊戲自帶的字型資料，不改遊戲檔就無法更換。
- 附帶發現：Wine 依 locale 決定字碼頁，與 bottle 的 `Fonts\Codepages` 不同時，任何 Wine 程式啟動都會改寫語系相依的字型設定（`Codepages`、FontSubstitutes 的 `MS Shell Dlg`／`Tms Rmn`、FontLink）。從 `LANG=C` 的 shell 執行 `reg` 曾把 shared bottle 從 950 改成 1252，所以 `export_wine_env` 固定使用 `zh_TW.UTF-8`（與 Cyder 的 `wineLocale=zh_TW` 相同）。

## 13. 圖形後端（D3D11）

- 結論：遊戲以 D3D11 繪圖。`cyder-settings.sh` 把 `MACMEOW_GRAPHICS_BACKEND`（見 [settings.md](settings.md#變數)）寫入 Cyder 的 `graphicsBackend`；所選的後端無法使用時改用其他可用的後端（順序與可用條件見 [scripts.md](scripts.md#libcommonsh)，原因見下）。
- DXMT 下的證據（改預設為 D3DMetal 之前，以 `graphicsBackend=dxmt` 取得）：遊戲執行中以 `lsof -p <MapleStory.exe>` 檢查。遊戲是 64 位元，繪圖模組為 `Gr2D_DX11.dll`；`d3d11.dll`、`dxgi.dll`、`winemetal.dll` 來自 Cyder 的 `~/.cyder/runtime/graphics/dxmt/<版本>/`，而非 Wine 內建；DXMT 的 shader 快取（`$TMPDIR/../C/dxmt/MapleStory.exe/`）在遊戲啟動後隨即被寫入。
- 同一次檢查中，同程序也映射 Wine 內建的 `d3d9.dll`、`wined3d.dll`、`opengl32` 與 MoltenVK，推測是 `NxOverlay_x64.dll` 偵測或 hook 時載入，不是主要繪圖路徑（未以 `+loaddll` 確認載入者）。
- 其他後端：Cyder 也支援 `d3dmetal`（Apple GPTK 的 D3DMetal，支援 D3D11／12；GPTK 或 CrossOver 需使用者自行安裝，不能隨本專案散布）、`dxvk`（D3D11 → Vulkan → MoltenVK → Metal）與 `wined3d`（OpenGL）。Cyder 對楓之谷的自動選擇是 macOS 15 以上用 DXMT，否則 DXVK，不會自動選 D3DMetal。
- 退回的原因：Cyder 遇到無法使用的 `graphicsBackend`（`cyder_apply_graphics_preference`）不會退回其他後端，而是改用 default 且停用楓之谷的自動選擇，結果是最慢的 Wine 內建 wined3d。README 的最低需求是 macOS 13，所以 macOS 13 或沒有 GPTK 的 macOS 14 寫入 `dxmt` 一樣會變成 wined3d。`cyder-settings.sh` 因此以與 Cyder 相同的條件判斷，只寫入可用的後端（見 [scripts.md](scripts.md#libcommonsh)）。
- FPS 上限與 HUD：Cyder 以 `dxvkFrameRate` 設定 DXMT 的 `d3d11.preferredMaxFrameRate` 與 DXVK 的 `DXVK_FRAME_RATE`，預設上限為 60；Cyder 不替 D3DMetal 設定 FPS 上限，匯出的變數裡也沒有 `D3DM_MAX_FPS`（`cyder_apply_graphics_runtime_preferences`）。效能 HUD 用 `graphicsHud=metal`（Cyder 匯出 `MTL_HUD_ENABLED=1`），DXMT 與 D3DMetal 都經 Metal 繪圖，兩者都適用。
- D3DMetal 的 FPS 上限：`D3DMetal.framework` 讀取環境變數 `D3DM_MAX_FPS`（未公開文件）。以 `MACMEOW_GRAPHICS_BACKEND=d3dmetal MACMEOW_HUD=1 just run-game` 在登入畫面實測（M4 Max、120Hz 螢幕）：`EXTRA_ENV="D3DM_MAX_FPS=30"` 時 HUD 為 30.00 FPS／33.33 ms；不設時約 117 FPS／8.5 ms，即預設只受螢幕更新率限制。HUD 同時確認 D3DMetal（Game Porting Toolkit 4.0b2）已接手 D3D11。
- D3DMetal FPS 上限的做法：本專案的啟動流程（`open -n -a Cyder` 開 `認證器.exe`）無法直接帶環境變數。Cyder 會把 `settings.json` 的 `perProfile.<id>.environment`（`<id>` 的算法見 `common.sh` 的 `cyder_profile_id`）匯出給該 exe，而 Wine 以父程序的環境建立子程序，所以寫在 `認證器.exe` 的 profile 就會傳到登入器與 `MapleStory.exe`。實測：以 `play.sh` 正常啟動、`MACMEOW_MAX_FPS=60`，D3DMetal 的 HUD 為 59.75 FPS／16.74 ms；手動寫入 `D3DM_MAX_FPS=30` 時為 29.97 FPS。
- 未比較 DXMT 與 D3DMetal 的效能。遊戲是 2D，已知的效能問題都在 CPU 端（#7–#9），預期更換圖形後端的效果有限。要實測時以 `MACMEOW_GRAPHICS_BACKEND=dxmt|d3dmetal MACMEOW_HUD=1 just run-game` 在同一張地圖比較 FPS 與 CPU。

## 14. 按住 Command 再按 A／Z／X／C／V 變成 Ctrl（CrossOver 的 Edit 選單）

使用者看到的症狀與暫時解法見 [known-issues.md](known-issues.md#2-按住-command-再按-azxcv會變成-ctrl)。

- 症狀：先按住 Command（遊戲中等同 Alt）再按 A、Z、X、C 或 V，遊戲收到的是 Ctrl＋該字母，Alt 則像是放開後又按了一下；先按字母再按 Command 則正常。
- 根因：CrossOver 在 Wine 的 Mac 驅動程式（`winemac.drv`）加了一段修改（原始碼標記為 `CrossOver Hack 10912: Mac Edit menu`），上游 Wine 沒有這段程式碼，遊戲也沒有問題。以下以 CrossOver 26.3.0 原始碼為準：
  1. `macdrv_main.c` 的預設值是 `mac_edit_menu = MAC_EDIT_MENU_BY_KEY`。`cocoa_app.m` 依此在選單列加入「Edit」選單：Undo ⌘Z、Cut ⌘X、Copy ⌘C、Paste ⌘V、Select All ⌘A（Delete 沒有快捷鍵）。
  2. 按下帶有 Command 的按鍵時，macOS 的 `NSApplication` 會先拿去比對選單快捷鍵。比對成功就會呼叫 `-[WineWindow selectAll:]` 這類方法，再進入 `sendEditMenuCommand:`，這個按鍵事件不會再送到 `keyDown:`。
  3. `keyboard.c` 的 `macdrv_edit_menu_command` 會模擬一串按鍵送給 Windows 程式：放開 Alt → 按下並放開 Alt（避免焦點跑到選單列）→ 按下 Ctrl → 按下並放開字母 → 放開 Ctrl。
  4. `sendEditMenuCommand:` 也會刻意把 Command 標記成沒有按下。原始碼註解寫明這是為了讓放開 Command 時不會選取選單列。
  5. 只有在字母的按下事件帶有 Command 時才會被當成快捷鍵，所以「先按 Command 再按字母」才會觸發。
- 驗證：Cyder engine `CX26.3.0-W11-Cyder012` 的 `winemac.so` 裡有 `selectAll:`、`sendEditMenuCommand:` 等符號；Cyder bottle 裡沒有設定 `EditMenu`，所以使用預設的 `key` 模式。以上是讀原始碼得到的結論，還沒有用 `WINEDEBUG=+key` 實際錄下按鍵順序來確認。
- 可能的修正：`EditMenu` 設成 `key` 或 `message` 以外的值，這個功能就會關閉。關閉後，⌘A 會照常以 Alt＋A 送給遊戲。可以只對楓之谷設定：`HKCU\Software\Wine\AppDefaults\MapleStory.exe\Mac Driver` 的 `EditMenu="n"`。這個值在程序啟動時讀取，設定後要重開遊戲才會生效。這是 repo 以外的狀態，實作時要依 `AGENTS.md` Hard rule 3 處理，並列入 [external-state.md](external-state.md#清單)。
- 狀態：未修正。

## 15. 網路瞬斷後遊戲斷線、通道變 3/4（未解）

- 症狀：遊戲中 Wi-Fi 被基地台斷開約 5 秒後自動重連（IP 不變），遊戲斷線，App 的連線通道顯示 3/4。
- 證據：
  - 系統記錄：基地台以 Deauth（subreason 34）斷開，`configd` 移除本機 IP；0.3 秒後、Wi-Fi 重新連上之前，一個 HostShield 正常結束（CoreAnalytics exit handler，不是當機），其餘 3 個存活。結束的是第一個 HostShield，推定是遊戲連線經過的 `127.145.37.1`（Wine 的 socket 屬於 wineserver，`lsof` 無法對應到程序）。
  - HostShield 是以 pkg 打包的 Node.js 程式（socket.io v3 client），透過 Winsock 的 overlapped I/O 收送。
  - `experiments/net-blip`（關閉 Wi-Fi 6 秒，系統同樣移除 IP 後以相同 IP 重連）：原生與 Wine 內的連線在中斷期間 `send` 都沒有錯誤、`SO_ERROR` 為 0，重連後繼續收到回應。同次實驗中 macOS 自動改連另一個網路（IP 改變）：舊連線同樣沒有任何錯誤，只是不再收到資料。
- 結論：
  - 系統與 Wine 的 socket 層在網路瞬斷時不會回報錯誤，連線本身可以撐過去；HostShield 結束是應用程式層的決定（遊戲或 HostShield 自己的逾時，未查明是哪一個）。
  - 因此「Wine 端遇到暫時性網路錯誤就重送」的修補沒有作用，不採用。Wine 的送出路徑在 Cyder 修改過的 `ntdll.so`，本專案也無法重建。
  - 換網路（IP 改變）時 TCP 連線必然中斷，伺服器端的遊戲階段跟著結束，只在 macOS 端無法解決。
- 下一步（若要繼續）：遊戲執行中以 `run.sh` 不同的關閉秒數重現，分辨是遊戲先斷開本機連線、還是 HostShield 自行逾時；或在 HostShield 結束後自動以相同參數重新啟動，讓使用者不必整組重開。

## 16. 打怪、撿道具時的音效卡頓（MP3 解碼器每次重建 dither 表）

- 證據：`just stack hitch 60`（打怪、撿道具）中主執行緒 4–5% 的取樣在 `l3codeca.acm!mpg123_new` → `INT123_frame_init_par` → `INT123_frame_cpu_opt` → `INT123_frame_dither_init`，經 `winmm`／`msacm32` 從遊戲的 `Sound.dll` 呼叫；約每秒 7 群、每群 5–40 ms，超過 100 ms 的幀有三分之二含有它。城鎮站著不動時為 0。
- 根因：Wine 以 `OPT_GENERIC_DITHER` 建置 libmpg123，`l3codeca.acm` 每開一個 ACM 串流就 `mpg123_new`，每個 handle 都重新配置 256 KB 並以 8 階 IIR 濾波產生 65,536 筆雜訊表。遊戲每個音效都開一個串流。
- 修補：`patches/mpg123-shared-dither.patch`：雜訊表只由固定種子決定，所有 handle 共用一份（第一次產生，以 atomic compare-and-swap 發布，handle 結束時不釋放）。以同一份 libmpg123 原始碼建置的 x86_64 程式在 Rosetta 下量測：`mpg123_new` + `mpg123_delete` 0.596 → 0.002 ms；以 feed 方式（同 `l3codeca.acm`）解碼同一個 MP3 兩次，輸出 PCM 逐位元組相同。

## 17. 貓貓谷遊戲準備助手在 Cyder 打不開、不接受 Z 磁碟的路徑（未解）

使用者看到的症狀與暫時解法見 [known-issues.md](known-issues.md#7-貓貓谷遊戲準備助手在-cyder-打不開在-crossover-選資料夾時出現不可使用連結或接合點)。

私服提供的懶人更新工具 `貓貓谷遊戲準備助手.exe`（組件名稱 `MeowPlayerGuide`）是 .NET Framework 4.0 的 WinForms 程式（PE32+ x86-64）。以下以反編譯（ilspycmd）讀程式邏輯，未修改該檔案。

- 症狀：
  - Cyder：沒有任何畫面，約 2 秒後結束；Cyder 只記錄「Wine 啟動後在顯示遊戲視窗前結束」。
  - CrossOver：可以開啟，但選擇 `Z:\…\MapleStory` 時出現「請使用實際資料夾，不可使用連結或接合點：Z:\」。
- 根因一（Cyder 打不開）：shared bottle 沒有 Wine Mono。Cyder 的 engine 沒有內建 Mono（`share/wine/` 下沒有 `mono/`），bottle 內也沒有 `windows/mono`；Cyder 附有 `ogom-scripts/install-wine-mono.sh`（固定 10.4.1），但建立 bottle 時以 `WINEDLLOVERRIDES=mscoree,mshtml=` 跳過，之後也不會自動安裝。Cyder 以 `WINEDEBUG=-all` 啟動，所以錯誤不會顯示。CrossOver 內建 `share/wine/mono/wine-mono-10.4.1`，所以可以開。
- 根因二（`Z:\` 被拒）：
  1. `GuideCore.RejectLinks` 從選擇的資料夾逐層往上到磁碟根目錄（含根目錄本身），任一層 `File.GetAttributes` 帶 `FileAttributes.ReparsePoint` 就丟出這個錯誤；目的是不讓更新寫到符號連結（`mklink /D`）或接合點（`mklink /J`）導向的其他位置。`NormalizeRoot` 另外拒絕 UNC 路徑與磁碟根目錄本身。
  2. Wine 把 Unix 的掛載點回報成 reparse point，類型是 `IO_REPARSE_TAG_MOUNT_POINT`（`0xA0000003`），與 Windows 接合點相同；符號連結則是 `0xA000001D`。`Z:` 對應 macOS 的 `/`（唯讀的系統卷宗，是掛載點），所以 `Z:\` 帶有 reparse 屬性，`Z:` 下的任何資料夾都會被拒。Windows 上的 `C:\` 沒有這個屬性。
  3. `dosdevices` 的磁碟代號本身是符號連結，但 Wine 不會因此標記根目錄：`C:\`（`../drive_c`）沒有被標記，只有目標是掛載點時才會。
- 證據：以 `GetFileAttributesW` 的小程式在 Cyder（`CX26.3.0-W11-Cyder012`）與 CrossOver 26.3.0 的 bottle 實測，兩者結果相同：
  - `Z:\`：`0x410`（DIRECTORY | REPARSE_POINT）。
  - `Z:\Users\…\Games\MapleStory`、`C:\`：`0x10`。
  - `Z:\tmp`（`/tmp` 是符號連結）：reparse，類型 `0xA000001D`；`Z:\Volumes\<外接磁碟>` 與該磁碟的代號根目錄：reparse，類型 `0xA0000003`。
  - CrossOver 的 `Y:`（bottle 預設對應家目錄）：`Y:\`、`Y:\Games\MapleStory` 都是 `0x10`。
  - Cyder 以 `WINEDEBUG=err+all,warn+mscoree` 執行：`err:mscoree:CLRRuntimeInfo_GetRuntimeHost Wine Mono is not installed`。
- 相關：`LauncherProcessGuard` 關閉登入器前也以同樣方式檢查登入器程序的執行檔路徑；登入器從 `Z:` 路徑執行時，推定會顯示「無法確認連結路徑中的程序，請手動關閉登入器」（讀程式碼的結論，未實測）。
- 可能的修正（都是 repo 以外的狀態，實作時依 `AGENTS.md` Hard rule 3 處理並列入 [external-state.md](external-state.md#清單)）：
  - 以 Cyder 的 `install-wine-mono.sh` 把 Wine Mono 10.4.1 裝進 shared bottle（還原：Wine 的 `uninstaller` 移除）。
  - 在 shared bottle 的 `dosdevices` 加一個指向家目錄（或遊戲資料夾上層）的磁碟代號，例如 `y:`。不能直接指向遊戲資料夾，因為工具不接受磁碟根目錄。Cyder 是否會重建 `dosdevices` 尚未確認。
- 狀態：未修正；CrossOver 改選 `Y:` 只驗證過資料夾的屬性檢查會通過，尚未實際完成一次更新。

## 18. 遊戲更新後第一次「開始遊戲」，認證器沒有啟動

- 症狀：更新遊戲（`MapleStory.exe`、登入器換新；發現時是更新到 v283.2，`MapleStory.exe` 檔案版本 `6.283.2.0`）後按「開始遊戲」，等 60 秒後顯示「60 秒內沒看到全部通道監聽」；沒有任何 Wine 程式，再按一次可能又失敗，過一陣子才正常。
- 根因：
  1. Cyder 0.13.2 的遊戲庫（`game-library.json`）有 `MapleStory.exe` 與登入器。庫中的 exe 改變後（或圖示快取 `game-icons/<profile>.png` 不存在時），Cyder 下一次開啟任何 exe 時會以 `ogom-scripts/cyder-extract-exe-icon.sh` 重新擷取圖示，與啟動 `認證器.exe` 同時進行。
  2. 這個腳本在 shared bottle 執行 `winepath`、`cscript`、`winemenubuilder`，只設定 `WINEPREFIX`、`WINESERVER`、`WINEDEBUG`，沒有 Cyder 的同步機制（`WINEMSYNC`）。它通常比 `cyder_launcher.sh` 先啟動 wineserver，於是 wineserver 不使用 MSync。
  3. `cyder_launcher.sh` 以 `WINEMSYNC=1` 啟動 `認證器.exe`，連上同步機制不同的 wineserver 後 Wine client 立刻以狀態 1 結束（`WINEDEBUG=-all` 下沒有任何訊息）。Cyder 視為「在顯示視窗前結束」，擷取完成後 wineserver 也結束。
  4. Cyder 結束時若圖示還沒擷取完（同時擷取兩個時），下一次啟動會再擷取一次，所以可能連續失敗。
- 證據：
  - 失敗的那幾次啟動，Cyder 的 session 記錄都有 `game-icon extract-start`、`launch-requests/*.lifecycle` 為 `exit_status=1`、`last-wine-launch.log` 有 `Deferred graphics DLL migration: prefix is in use`（啟動前 bottle 已有 wineserver）；成功的啟動都沒有擷取圖示。圖示檔的修改時間就是失敗那次啟動的時間。
  - 重現：刪除登入器的圖示快取後以 `open -n -a Cyder 認證器.exe` 啟動，結果相同（`exit_status=1`、`prefix is in use`、`outcome=terminated`），Cyder 重新產生的圖示與原本的逐位元組相同。
  - 先以不帶 `WINEMSYNC` 的 `wineserver -p` 啟動，再以 `WINEMSYNC=1` 執行 `winepath`：沒有輸出，結束狀態 1。
  - 不經 Cyder 直接以 Wine 執行 `認證器.exe`，或圖示已是最新時經 Cyder 啟動，都正常建立 4 條通道並開啟登入器。
- 修補：`play.sh` 啟動後若 shared bottle 的 Wine 出現過又結束、通道沒有建立，就判定這次沒有啟動，重新開啟 `認證器.exe`（次數與判定見 `play.sh` 的 `LAUNCH_ATTEMPTS`、`wait_tunnels`）。重試時圖示已擷取完成，Cyder 不會再搶先啟動 wineserver。不修改 Cyder 的圖示快取與腳本。
- 驗證：刪除圖示快取後執行 `play.sh`：第一次失敗、約 13 秒後偵測到並重試，第二次建立 4 條通道並開啟登入器，全程約 20 秒。

## 19. 收尾後馬上「開始遊戲」，Cyder 沒有啟動認證器

- 症狀：上一次的登入器關閉、只剩 HostShield 殘留時按「開始遊戲」，`play.sh` 先收尾再啟動，等 60 秒後顯示「60 秒內沒看到全部通道監聽」；從頭到尾沒有任何 Wine 程式。再按一次就正常。
- 根因：
  1. Cyder 0.13.2 同時只有一個主程式（primary）。後來開啟的 Cyder（包括 `open -n`）發現已有 primary 時，把要開啟的 exe 寫成 `native-instance-requests/request-*.plist` 交給 primary，自己立刻結束。
  2. primary 在它啟動的 Wine 全部結束後約 1 秒才退出。`play.sh` 步驟 2 收尾後約 1 秒就開啟認證器，剛好落在這段時間：新的 Cyder 把認證器交給正在退出的 primary，兩個都結束、認證器沒有啟動。
  3. 會走到「只剩 HostShield 殘留」，是因為 `session.sh` 的監看提早停止：它單次檢查看到的 wineserver 不是原本的就記「Wine 已結束」並停止，但 wineserver 其實還在，之後關閉登入器就沒有收尾。誤判的原因（檢查用的 `lsof` 沒有列出它？）未查明。
- 證據：
  - 失敗那次：新 Cyder 的 session 記錄只有 `open-urls received=1` 與 `outcome=terminated`（沒有 `stage=` 與 `wine-launch`），留下一個未處理的 `request-*.plist`；系統記錄中舊 primary 在請求寫入後約 20 毫秒結束（`Termination complete`）。
  - 監看記「Wine 已結束，停止監看」之後，同一個 wineserver 的網路活動又持續約一小時半，直到 `play.sh` 收尾那一刻。
  - 重現：結束本專案的程式、等 wineserver 一消失就 `open -n -a Cyder 認證器.exe`：`outcome=terminated`，沒有啟動。等舊 primary 退出後再開啟則正常。
- 修補：
  - `play.sh` 開啟認證器前，Wine 沒在執行而 Cyder 還在時，先等 Cyder 退出（見 `cmd_start` 步驟 7）。
  - 備援：Wine 還沒出現、Cyder 就沒在執行了，也判定為沒有啟動並重試（`wait_tunnels`）。
  - `session.sh` 的監看要連續幾次檢查都不是原本的 wineserver 才停止（見 `cmd_watch`）。
- 驗證：照重現步驟執行 `play.sh`：等約 1 秒舊 Cyder 退出後啟動，建立 4 條通道並開啟登入器。拿掉「先等 Cyder 退出」時重現失敗，備援在 4 秒內偵測到並重試成功。

## 20. Cyder 更新到 0.15 後，認證器沒有啟動

- 症狀：Cyder 從 0.13.2 自動更新到 0.15.0 後按「開始遊戲」，重試 3 次後顯示認證器沒有啟動；過程中沒有任何 Wine 程式。
- 根因：
  1. Cyder 0.15.0 直接開啟 exe 時先檢查環境：已安裝的 engine 不是 App 內附的版本（`needsEngine=true`），或 engine 的圖形元件連結 `lib/dxvk`、`lib/dxmt` 不存在（`graphics=false`，連帶 `needsBootstrap=true`）時，不安裝也不啟動，直接結束（`cyder_launcher.sh --launch-exe` 的訊息是「open Cyder.app to finish setup」）。
  2. 只有開啟 Cyder 主程式（不帶 exe）時才會依序自動安裝 engine（`CX26.3.0-W11-Cyder012` → `Cyder014`）、安裝圖形元件（把 `lib/dxvk`、`lib/dxmt` 連到 `~/.cyder/runtime/graphics/current-*`），並更新 Windows 環境。
  3. 安裝圖形元件前，Cyder 以 `CyderSwift --graphics-runtime-state` 確認沒有 Windows 程式正在使用 engine：它會列出同一使用者的所有程序，只要有一個程序的執行檔已被刪除，而 Cyder 又無法證明它與 engine 無關（例如執行中被 Homebrew 升級掉的 daemon），結果就是「無法判斷」。這時圖形元件安裝延後（`CYD-GFX-001`），exe 仍然無法啟動。使用者看到的狀況見 [known-issues.md #8](known-issues.md#8-cyder-更新後顯示圖形元件準備已暫停遊戲無法啟動)。
- 證據：
  - 更新前每次啟動的 Cyder session 記錄都是 `needsEngine=true`，約 0.2 秒後 `outcome=terminated`。開啟 Cyder 主程式後，engine 自動升級；但圖形元件安裝失敗（`{"status":"deferred","reason":"process_inventory_unknown"}`），之後的啟動變成 `needsEngine=false needsBootstrap=true graphics=false`，同樣直接結束。
  - `CyderSwift --graphics-runtime-state` 連 bottle、wineserver 都給不存在的路徑時也回傳 75（無法判斷）。同一使用者下 `proc_pidpath` 失敗（`ENOENT`）的程序只有一個：執行中被 Homebrew 升級、舊執行檔已刪除的服務 daemon。重新啟動該服務後回傳 `cyder-graphics-v1 idle`；再開啟 Cyder，圖形元件安裝成功並更新 Windows 環境，認證器正常啟動。
  - Cyder 0.15 設定視窗的「完整性診斷」會把 engine 的 `bin/wineserver` 與三個修補 DLL 列為「內容不符」，那就是本專案的修補（[#2](#2-4-個-hostshield-互搶-port-後全部退出)、[#6](#6-遊戲啟動約-2-秒後凍結recv-無限遞迴)、[#7](#7-進入遊戲世界-1-fpsrsaenhdll-反覆載入)、[#16](#16-打怪撿道具時的音效卡頓mp3-解碼器每次重建-dither-表)）。這個診斷只記錄差異，不修復也不阻擋啟動（`cyder-component-check.sh`）。圖形元件與 Windows 環境更新完成前，dxvk、dxmt、prefix 也會被列為不符或無法確認，更新後就符合清單。
- 修補：`play.sh` 步驟 2b 發現 engine 不是 Cyder 內附的版本，或圖形元件還沒連進 engine（`common.sh` 的 `cyder_engine_current`）時，先開啟 Cyder 主程式，等它完成 engine、圖形元件與 Windows 環境的更新，再套用修補。新 engine 會取代整個資料夾，修補要在更新後重新套用。圖形元件被其他程序卡住的問題只能在 Cyder 端解決，等候逾時後會請使用者查看 Cyder 的錯誤訊息。
- 驗證：手動開啟 Cyder 主程式完成更新（與步驟 2b 做的事相同）後，`play.sh` 在新 engine 重新套用修補，建立 4 條通道並開啟登入器。步驟 2b 本身（從偵測到舊 engine 到等待完成）還沒有完整跑過一次。

## 21. Cyder 0.15 下「開始遊戲」，Cyder 顯示「啟動前準備未完成」

- 症狀：Cyder 0.15.0 下按「開始遊戲」，Cyder 跳出錯誤視窗 `CYD-WIN-001`「啟動前準備未完成；尚未啟動 Windows 程式」，重試 3 次都一樣。
- 根因：
  1. Cyder 0.15 新增捲動設定（`settings.json` 的 `scrolling`；全域的 `unmanaged` 也視為預設的 `traditional`）。每次啟動 exe 前，它會以 `CyderSwift --scrolling` 把該 exe 的 `AppDefaults\<exe>\Mac Driver` 的 `UsePreciseScrolling` 設成對應值。
  2. 這個 helper 會直接讀寫 `user.reg`，但碰到非 ASCII 的檔名（例如 `認證器.exe`）時找不到既有的 key：`user.reg` 裡存的是跳脫後的 `\x8a8d\x8b49\x5668.exe`。於是它每次都改經 `reg.exe` 寫入，因而啟動一個 wineserver（約 2 秒，之後再停留約 3 秒才結束）。
  3. 啟動前準備開始時 bottle 是空的（沒有 Wine 在執行），準備期間卻出現了 wineserver。Cyder 因此以 `CyderSwift --environment-state` 每 0.2 秒觀察，等它結束（`cyder-common.sh` 的 `cyder_launch_preparation_drain`）。wineserver 結束的那一刻，觀察結果會短暫地既不是 `alive` 也不是 `empty`，Cyder 就把它當成失敗，以 75 中止。
- 證據：
  - 失敗的啟動，準備階段都是約 7.3 秒後 `status=75`，每次 `cyder-wineserver-diag.log` 都多一組 wineserver 的 start／atexit；之前成功的啟動，準備階段約 1.7 秒。
  - 直接執行 `CyderSwift --scrolling traditional <bottle> <wine> 認證器.exe` 需 2.2 秒，並啟動一個 wineserver。換成 `PathOfExile.exe` 只要 13 毫秒，不啟動 wineserver。
  - 在 helper 啟動的 wineserver 結束前後每 0.2 秒觀察：`alive` 約 4.5 秒，結束那一刻出現一次沒有輸出的結果，之後才是 `empty`。
  - 同時期另有 5 個 CrossOver 殘留的孤兒 `winedevice.exe`（沒有 wineserver），會讓 `--environment-state`、`--graphics-runtime-state` 回報使用中；結束它們後兩者回到 `empty`／`idle`，但啟動照樣失敗，所以不是這次的原因。
- 修補：`cyder-settings.sh` 把 `認證器.exe` 的 `perProfile.<id>.scrolling` 設為 `unmanaged`。Cyder 不會改這個 exe 的捲動設定（bottle 內有其他 exe 的捲動備份時，改走只讀寫 `user.reg` 的還原路徑，約 10 毫秒），就不會啟動 wineserver。這只影響隱藏的 `認證器.exe` 自己的捲動設定，登入器與遊戲不受影響。
- 驗證：套用後 `play.sh` 建立 4 條通道並開啟登入器；`CyderSwift --scrolling restore … 認證器.exe` 不啟動 wineserver。這次驗證時 bottle 內已有其他 Wine 程式在執行（準備階段走「已在執行」的路徑）；在完全沒有 Wine 執行的狀態下完整啟動一次，還沒驗證。

## 其他觀察

- 官方 `Patcher.exe` 曾被觸發一次，把 `MapleStory.exe` 換成官方 6.282.5.0，伺服器回報「不正確的版本」。觸發者未查明，之後未再發生。
- 登入器程序約有 1,600 條執行緒，不影響運作，未深入。
