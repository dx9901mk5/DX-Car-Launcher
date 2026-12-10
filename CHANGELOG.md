# 更新進度 / Changelog

主啟動器請由 [Google Play](https://play.google.com/store/apps/details?id=com.dxcar.launcher) 取得；Root 輔助 App APK 請見 [Releases](https://github.com/dx9901mk5/DX-Car-Launcher/releases)。

## [root-helper-v1.5.15](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.5.15) · 2026-12-10

### DX-Car Root 輔助 App v1.5.15 (versionCode 32)

### 更新重點 / What's New
1. **安裝檔大幅縮小**：開啟程式碼最佳化與資源精簡，由約 43 MB 降到約 2.7 MB，功能不變。

- Much smaller download: code optimisation and resource shrinking bring the APK from about 43 MB to about 2.7 MB. No change in features.

## [root-helper-v1.5.14](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.5.14) · 2026-12-08

### DX-Car Root 輔助 App v1.5.14 (versionCode 31)

### 更新重點 / What's New
1. **開機時方案 B 排版更快、不再亂跳**：開機 3 分鐘內不再預先開啟第二介面的 App（盒子開機時記憶體吃緊，預開的 App 會被系統關掉，只造成多一次跳窗）；等待新視窗的時間拉長，Google 地圖不再因為啟動太慢退回有黑邊的視窗模式。盒子實測，開機排好方案 B 由約 20 秒縮短到約 10 秒。

- Faster, steadier Plan B layout after boot: no warm-up of the second page's apps in the first 3 minutes (the box closed them again for lack of memory), and a longer wait for new windows so Google Maps no longer falls back to a window with a gap above it. On the test box the layout after boot went from about 20 to about 10 seconds.

## [root-helper-v1.5.13](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.5.13) · 2026-12-06

### DX-Car Root 輔助 App v1.5.13 (versionCode 30)

### 更新重點 / What's New
1. **修正輔助 App 閃退**：頁面內容剛好不需要捲動時，捲動條計算出錯會讓 App 關閉。
2. **診斷紀錄的「系統紀錄」段不再是空的**：之後寄出的診斷 Log 會包含方案 B 的視窗紀錄，定位資訊仍會濾掉。

- Fixed a crash of the helper app when a page did not need to scroll.
- The system log section of the diagnostic report is no longer empty. Location lines are still left out.

## [root-helper-v1.5.12](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.5.12) · 2026-12-04

### DX-Car Root 輔助 App v1.5.12 (versionCode 29)

### 更新重點 / What's New
1. **配合主程式 v1.9.20 的方案 B 獨立七天試用**：輔助 App 會記住試用開始時間，主程式重新安裝後仍有效。試用結束後，主程式已買斷即可繼續使用方案 B。

- Supports the separate 7-day Plan B trial of launcher v1.9.20: the helper remembers when the trial began, also after the launcher is installed again. After the trial, Plan B continues with the one-time purchase in the launcher.

## [root-helper-v1.5.11](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.5.11) · 2026-12-04

### DX-Car Root 輔助 App v1.5.11 (versionCode 28)

### 更新重點 / What's New
1. **分屏時常駐 Dock 不再蓋住旁邊的 App**（方案 B，使用盒子內建分屏工具的機型，需主程式 v1.9.19）：App 會縮到 Dock 旁邊，拖動分隔線後重新貼齊。
2. **分屏開啟更順**：App 還沒執行時會先開好再分屏，不再先黑畫面、跳回 APP 清單才分屏。
3. 修正在方案 B 頁面上直接開啟分屏時，分屏可能被取消。

- The permanent Dock no longer covers the app next to it in the box's own split screen (Plan B, needs launcher v1.9.19). The app is fitted again after you move the divider.
- Splits open more smoothly: apps that are not running are started first, without the black screen and the jump back to the app list.
- Fixed a split opened from a Plan B page sometimes being cancelled.

## [root-helper-v1.5.10](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.5.10) · 2026-12-04

### DX-Car Root 輔助 App v1.5.10 (versionCode 27)

### 更新重點 / What's New
1. **修正開機後第一次分屏會跳回 APP 清單**（方案 B，使用盒子內建分屏工具的機型，需主程式 v1.9.18）。

- Fixed the first split screen after a start ending up behind the launcher's app list (Plan B, boxes with the built-in split tool, needs launcher v1.9.18).

## [root-helper-v1.5.9](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.5.9) · 2026-12-04

### DX-Car Root 輔助 App v1.5.9 (versionCode 26)

### 更新重點 / What's New
1. **修正從 APP 清單開啟的 App 立刻被關掉**（方案 B，主程式 v1.9.17 以前也適用）。
2. **分屏捷徑改用盒子內建的可拖動分屏**：適用內建「分屏設定」工具的盒子，需主程式 v1.9.18。離開分屏後，方案 B 的視窗會回到原位。
3. **第二介面預先開啟更可靠**：YouTube 只在背景執行、沒有視窗時也會先開好。
4. **供電狀態**：提供主機板電壓與 CPU／GPU 使用率給主程式 v1.9.18，顯示在手機端最下方。盒子沒有電流感測，功率為估算值；供電不穩的提醒門檻尚未在實際供電不足時驗證。
5. **修正「支援 60Hz」誤判**：改為只讀主螢幕實際提供的模式。
6. 分屏圖示改為左右並排。

- Apps opened from the app list in Plan B no longer close at once (also with launcher v1.9.17 and older).
- Split shortcuts use the box's own draggable split screen, on boxes that ship the split tool (needs launcher v1.9.18). Plan B panes return to their place afterwards.
- Second-page apps are opened in advance more reliably.
- Supply voltage and CPU/GPU load for the power card on the phone (needs launcher v1.9.18). Watts are an estimate, boxes have no current sensor; the low-voltage warning has not been verified with a weak supply yet.
- Fixed the wrong "60 Hz supported" result; only the main screen's real modes count.

## [root-helper-v1.5.8](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.5.8) · 2026-12-03

### DX-Car Root 輔助 App v1.5.8 (versionCode 25)

### 更新重點 / What's New
1. **方案 B 換頁與左右交換更順**：搭配主程式 v1.9.17，換頁時整頁跟著手指滑動，交換時以實際畫面滑動換位。為此輔助 App 會以 Root 擷取螢幕畫面，只交給簽章相符的 DX-Car 主程式，只留在記憶體，不存檔也不上傳。
2. **視窗切換更快**：視窗先調整好大小再一起帶到前面；切換介面時不再改變地圖視窗大小，避免地圖重新載入。
3. **預先開啟第二介面的 App**：第一次進入方案 B 時先在後面開好（預設為 YouTube），切換時不必等待啟動。
4. **方案 B 常駐 Dock 改為預設開啟**：更新後會自動開啟一次，切換方案也不會關閉；可在「方案 B」頁關閉。
5. **小工具清單修復改用新方法**：舊方法重複執行時沒有作用。若已開啟「開機後自動修復」，請打開一次輔助 App 以更新設定。開機自動修復尚未經重開機驗證。

- Plan B page changes follow your finger and swaps slide the real picture (needs launcher v1.9.17). The helper takes screen pictures through root for this; only the genuinely signed DX-Car Launcher can read them, and they stay in memory.
- Faster window changes; Maps no longer reloads when switching pages.
- Second-page apps are opened in the background the first time Plan B starts.
- The permanent Dock is now on by default in Plan B and survives plan switches.
- Widget registry repair uses a new method that also works on repeated runs. Open the helper once to refresh the run-on-boot script; that part is not yet verified across a reboot.

## [root-helper-v1.5.6](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.5.6) · 2026-12-02

### DX-Car Root 輔助 App v1.5.6 (versionCode 23)

### 更新重點 / What's New
1. **方案 B 視窗不再有系統標題列**：地圖與媒體欄上方那排返回／最小化／關閉按鈕消失，視窗填滿到螢幕最上緣（Android 13 以上；較舊系統維持原本方式）。
2. **新增「車機撥號轉由手機撥出」（實驗功能，預設關閉）**：沒有 SIM 卡的車機上，Gemini 說要撥電話會被系統擋下。開啟後，號碼會交給已連線 DX-Car 的手機撥出。緊急電話請直接用手機撥打。
3. **修正方案 B 回到啟動器時的視窗問題**：不再重新啟動地圖等 App；在 Dock 點地圖會回到第一介面，不會把地圖移到右側。
4. **移除「有線 USB 電腦投影模式」**：此功能在部分車機會讓原車螢幕停住。若舊版曾開啟，開啟輔助 App 時會自動關閉並還原。
5. 修正重新開啟輔助 App 時，「開機後恢復無障礙服務」等開關顯示成關閉的問題。

- Plan B panes no longer show the system caption bar and now reach the top edge (Android 13+).
- New experimental "relay box calls to the phone" switch (off by default): lets Gemini place calls on a SIM-less box through the linked phone. Use the phone directly for emergency calls.
- Returning to the launcher in Plan B no longer restarts Maps or other apps; tapping Maps in the Dock restores page 1.
- Removed the wired USB PC projection mode; it is switched off automatically if an older version left it on.
- Switch states now load correctly when the helper is reopened.

## [root-helper-v1.5.5](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.5.5) · 2026-12-02

### DX-Car Root 輔助 App v1.5.5 (versionCode 22)

### 更新重點 / What's New
1. **新增「開機後恢復 DX-Car 無障礙服務」**：有些車機的原廠程式每次開機都會清掉其他 App 的無障礙授權，造成返回鍵、Dock 與手勢失效。開啟後，每次開機約一分鐘內會自動把 DX-Car 加回去。預設關閉，請在總覽頁開啟；只恢復 DX-Car，不影響其他服務。已在車機盒上重開機驗證。

- New "restore DX-Car accessibility after boot" switch, for boxes whose stock app clears other apps' accessibility services on every boot. It is off by default, only re-adds DX-Car, and was verified across a reboot on a car box.

## [root-helper-v1.5.4](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.5.4) · 2026-12-02

### DX-Car Root 輔助 App v1.5.4 (versionCode 21)

### 更新重點 / What's New
1. **方案 B 視窗不再超出螢幕底部**：有狀態列的車機上，右側 Dock 與 App 底部選單不會再被切掉。
2. **新增「小工具清單修復」**：有些車機的系統只登錄少數 App 的小工具，按「立即修復」讓系統重新讀取，所有 App 的小工具就能加入第 0 介面。可選擇開機後自動修復（預設關閉，自動修復尚未經實機驗證）。

- Plan B windows no longer run off the bottom of the screen on boxes with a status bar.
- New Widget Registry Repair makes the system re-read every app's widgets. The optional run-on-boot switch is off by default and not yet verified on hardware.

## [root-helper-v1.5.1](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.5.1) · 2026-12-01

### DX-Car Root 輔助 App v1.5.1 (versionCode 18)

### 更新重點 / What's New
1. **右側可觸控拖曳的捲動條**：車機螢幕滑不動時，可直接拖右側捲動條。
2. **移除「Gemini 撥號接手」模組功能**：實車查核後確認它沒有作用（車機本來就宣告具備電話功能），且可能造成開機卡住。裝過 v1.5.0 模組者，首頁會出現「移除舊版撥號模組」按鈕，請移除後重新開機。
3. **有線 USB 電腦投影模式**：開啟前新增警告；關閉時會還原原本的 USB 設定。

> ⚠️ 有線 USB 電腦投影模式目前仍有異常回報（原車螢幕停住不動），建議改用無線偵錯 (:5555)。

- Draggable scrollbar on the right edge.
- Removed the v1.5.0 dial takeover module (ineffective and could stall boot); a removal button appears if it is installed.
- Wired USB PC mode now warns before enabling and restores USB settings when disabled. It still has open issues; prefer wireless debugging.

## [root-helper-v1.5.0](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.5.0) · 2026-11-30

> ⚠️ 本版的「Gemini 撥號接手」請勿啟用，已於 v1.5.1 移除。

### DX-Car Root 輔助 App v1.5.0 (versionCode 17)

### 更新重點 / What's New
- **📞 Gemini 撥號接手（實驗功能，預設關閉）**：安裝 Magisk 模組 `dxcar_dial`，讓沒有撥號系統的車機宣告具備電話功能，讓 Gemini 發出的撥號指令可由 DX-Car Launcher 轉給配對手機撥出。開啟或關閉後需重新開機。

> ⚠️ **尚未經實車驗證**：不保證 Gemini 會因此願意撥號；修改系統功能旗標也可能造成開機異常。啟用前請先備份原廠 boot 映像。若開機卡住，模組設計為下次開機自行停用（此保護同樣未經實機驗證），也可用 Magisk 安全模式停用。

- **Experimental, off by default, not yet verified on hardware**: a Magisk module declaring telephony features so car assistants can hand calls to DX-Car Launcher. Back up your stock boot image first; Magisk safe mode disables the module.

## [v1.9.7](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.9.7) · 2026-11-30

### DX-Car Launcher v1.9.7 (Play Store VersionCode 56)

### 更新重點 / What's New
1. **來電顯示修正**：聯絡人姓名／號碼不再被其他通知清除，或被撥號器的狀態文字蓋掉。
2. **手機端「連上指定藍牙時自動開啟 App」**（預設關閉；需「顯示在其他應用程式上層」權限，否則只跳通知）。
3. **手機端開啟 App 時限時搜尋指定車機藍牙**（最長 2 分鐘，逾時停止以省電）。
4. **車機設定新增「Gemini 撥號接手」說明與開關**（需 Root 與輔助 App v1.5.0，預設關閉）。
5. 設定備份不再包含 API 金鑰。

- Fixed caller name/number being cleared or overwritten.
- Optional auto-open of the phone app when a chosen Bluetooth device connects; time-limited search on open.
- New Gemini dialing switch (requires Root and Root Helper v1.5.0, off by default).
- Settings backups no longer include the API key.

---

### 📲 Google Play 下載與封閉測試連結
1. **加入測試群組**：https://groups.google.com/g/dx-file-manager-testers
2. **成為測試人員**：https://play.google.com/apps/testing/com.dxcar.launcher
3. **Google Play 下載**：https://play.google.com/store/apps/details?id=com.dxcar.launcher

## [v1.9.6](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.9.6) · 2026-11-29

### DX-Car Launcher v1.9.6 (Play Store VersionCode 55)

### 更新重點 / What's New
1. **車機開機／斷線時自動強制回連指定手機藍牙 (Car Boot Bluetooth Auto-Reconnect)**：
   - 依據實車藍牙架構診斷結果（`HYBRID: Native Android BT + Suding / Carsyso`），於 Google Play 合規版主啟動器內建多協定藍牙主動回連引擎（HFP Client `16`、A2DP Sink `11`、PBAP Client `17`、Headset、A2DP ＋ `com.carsyso.bluetooth` 服務喚醒 ＋ 車機端主動 RFCOMM SPP 雙向撥號）。
2. **車機設定頁新增「指定優先回連手機」與「立即強制回連手機」按鈕**：
   - 於設定 → 分類三「手機來電／訊息同步與遠端觸控」可直接點選指定優先回連的已配對手機（或設為自動回連最後連線手機）。

---

### 📲 Google Play 下載與封閉測試連結
1. **加入測試群組**：https://groups.google.com/g/dx-file-manager-testers
2. **成為測試人員**：https://play.google.com/apps/testing/com.dxcar.launcher
3. **Google Play 下載**：https://play.google.com/store/apps/details?id=com.dxcar.launcher

## [root-helper-v1.4.3](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.4.3) · 2026-11-29

### DX-Car Root 輔助 App v1.4.3 (versionCode 16)

### 更新重點 / What's New
1. **🔌 有線 USB 電腦模擬車機投影模式（防 CarPlay 搶 USB 斷線）**：
   - 於首頁「電腦連線無線偵錯」卡片新增 **「🔌 有線 USB 電腦模擬車機投影模式」** 開關。
   - 開啟後會自動暫停原廠 `com.suding.speedplay` / `com.suding.dpapplication` 搶奪 USB OTG Host Role Switch，並將 Qualcomm Type-C 控制埠鎖定為 `sink / device / peripheral` 與 `sys.usb.config=adb`（同時寫入 `/data/adb/service.d/98_dxcar_wired_usb_pc.sh` 開機自動套用）。
   - 將盒子用一條 USB 線直接插上電腦，執行專案內的 **`tools\Wired-CarBox-Simulator.bat`**（或 `tools\Connect-CarBox.bat`），即可免 Wi-Fi 穩定在電腦螢幕有線投影 `1920×720 (238 dpi)` 實車帶魚屏車機桌面並用滑鼠直接觸控操作！
2. **🚗 雙向一鍵還原原車 CarPlay 模式**：
   - 關閉電腦投影視窗時，電腦端腳本會自動詢問「是否要將盒子還原為『🚗 原車 CarPlay 模式』以便拿回車上插車機？」，按 `Y`（或在輔助 App 關閉開關）即可一鍵恢復原車 CarPlay 模式。

## [v1.9.5](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.9.5) · 2026-11-28

### DX-Car Launcher v1.9.5 (54)（Google Play 商店發布）

> 請直接由 [Google Play 商店](https://play.google.com/store/apps/details?id=com.dxcar.launcher)（封閉／內部測試軌道）取得最新主啟動器更新。

### 本次更新重點
- **語音朗讀左上角即時取消按鈕**：語音唸出訊息時，於左上角（主畫面／分屏／全螢幕懸浮覆蓋層皆支援）顯示脈動「🔊 正在朗讀 · 點此取消」按鈕，手指一點立即停止發話。
- **方案 A 全螢幕 Google 地圖右側音樂把手加厚易點**：將收合後的右側喚醒按鈕比照 Dock 加厚（`>= 34dp × 116dp`）並修復觸控中斷問題，縮起來後隨時一按即穩穩喚醒。
- **媒體播放器進度條支援觸控拖曳／點擊調整進度**：手指滑動或輕點進度條即可直接快轉／倒退並即時預覽時間。
- **來電辨識強化 ＋ 聯絡人底下小字顯示電話號碼**：新增 Play 合規 `PhoneCallScreeningService` 與 Android 15/16 公開 API `RemoteViews` 解析＋聯絡人號碼自動回填，解決來電不顯示電話問題。
- **車機端電話撥號能力**：方向盤語音／車機 Gemini 呼叫打電話時自動接手，透過雙端橋接轉發至手機端以原始電話 App 撥出。
- **手機分享地址直啟車機搜尋 ／ 非地址交 Gemini ／ 圖片自動傳車機觸發 Gemini**：支援分享地址直啟車機地圖搜尋、非地址交 Gemini 判斷、分享圖片自動壓縮傳給車機並喚起車機 Gemini 判讀，以上新功能皆已完整收錄至車機設定說明教學。

## [v1.9.4](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.9.4) · 2026-11-28

### DX-Car Launcher v1.9.4 (53)（Google Play 商店發布）

> 請直接由 [Google Play 商店](https://play.google.com/store/apps/details?id=com.dxcar.launcher)（封閉／內部測試軌道）取得最新主啟動器更新。

### 本次更新重點
- **來電辨識強化 ＋ 聯絡人底下小字顯示電話號碼**：
  - 新增 Google Play 合規的 Android 10+ `PhoneCallScreeningService`（免 `READ_CALL_LOG` 即可精準取得來電號碼，手機端提供一鍵啟用入口）。
  - 升級 OEM 通知解析以公開 SDK 展開 `RemoteViews`（相容 Android 15/16 vivo OriginOS 等系統）、全 Extras 掃描、聯絡人號碼自動回填，以及 `0ms / 450ms / 1200ms` 多輪補抓。
  - 車機來電橫幅於聯絡人名稱底下以獨立小字行清晰顯示格式化電話號碼（響鈴與通話中全程顯示）。
- **手機分享地址直啟車機搜尋 ＋ 非地址自動交由 Gemini 判斷**：
  - 分享地圖連結、座標或地址給手機端 DX-Car App 時，直接發送至車機端立即啟動地圖搜尋（保留快速切換他牌地圖橫幅）。
  - 分享非地址內容（社群貼文、新聞連結、長段聊天）時，自動觸發 Gemini API 解析地點或直接交由 Google Gemini App 判斷。
- **車機端電話撥號能力（方向盤／車機 Gemini 呼叫 → 手機原始電話 App 撥打）**：
  - 新增 `CarDialerBridgeActivity`（僅車機模式啟用、手機模式自動停用不干擾日常通話），讓車機端 Gemini 判定本 App 具備撥號能力，自動接手並轉傳至配對手機，由手機端呼叫原始系統電話 App 完成撥打。
- **方案 B 右側媒體分割視窗優化**：
  - 適配 Android 15 頂部標題列留白 (`captionBarPadding`)，並修正分割視窗內觸發 Dock 時以完整螢幕解析度計算比例。

## [v1.9.3](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.9.3) · 2026-11-28

v1.9.3 (52) 更新重點：
• 內建地圖搜尋升級為兩階段「就近優先 → 其他縣市補位」引擎：
  1. 未指定外縣市時，優先鎖定最新 GPS 周邊約 35–45 km 與目前所在縣市／行政區搜尋，依實際距離由近到遠排序並標示距離（m / km）
  2. 僅在附近無合適對應地點（或明確輸入外縣市）時，才自動退回其他縣市／全台搜尋

> 📥 主啟動器請由 Google Play 商店下載更新；本 Release 為純文字更新紀錄（不附主啟動器 APK）。

## [v1.9.2](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.9.2) · 2026-11-28

v1.9.2 (51) 更新重點：
• 優化手機 Google 地圖「分享 → DX-Car」自動解析並直丟車機導航，傳送後自動返回原地圖
• 車機設定新增收到分享地址時的導航 App 觸發方式（跳通知選擇／自動開內建地圖／自動開 Google 地圖／他牌地圖）
• 完整包含 v1.9.1 方案 A 第二 UI 開關、導航右側 1.5s 音樂把手、內建地圖防時間飄移／ETA 切換／高速換道車道指引、訊息左側朗讀、來電修復、語音撥號與方案 B 分割架構

> 📥 主啟動器請由 Google Play 商店下載更新；本 Release 為純文字更新紀錄（不附主啟動器 APK）。

## [v1.9.1](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.9.1) · 2026-11-28

v1.9.1 (50) 重點更新：
• 方案 A 第二 UI 設定開關（關閉隱藏 YouTube）
• 修正 YouTube 按鈕僅於 YouTube App 顯示
• 導航全螢幕右側 1.5 秒自動收合音樂把手
• 內建地圖修復時間飄移、支援最快/最短路線、ETA 切換、高速換道與模擬車道提醒
• 訊息左側朗讀鍵、來電修復與預設開啟擷取
• 手機分享地址傳車機選地圖、車機語音撥號連動手機
• 方案 B 切換重啟＋右 30% 真分割媒體 App

> 📥 主啟動器請由 Google Play 商店下載更新；本 Release 為純文字更新紀錄（不附主啟動器 APK）。

## [root-helper-v1.4.2](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.4.2) · 2026-11-28

### DX-Car Root 輔助 v1.4.2 (15)

### 本次新增功能
- **電腦連線無線偵錯（ADB :5555 ＋ 畫面輸出）**：
  - 於「總覽」頁即時顯示車機盒區網 Wi-Fi IP 與 `:5555` 偵錯狀態，支援一鍵啟用／關閉固定埠 Wi-Fi ADB。
  - 支援 **「開機自動啟用無線偵錯（Magisk `service.d`）」**（自動寫入 `/data/adb/service.d/99_dxcar_wifi_adb.sh`）：將車機盒拿回家插電腦 USB 3.0 或 `5V/2A` 充電頭，免接原車螢幕即可自動連上家用 Wi-Fi 並開啟無線偵錯，由電腦端 `tools\Connect-CarBox.bat` 一鍵輸出 `1920×720` 帶魚屏畫面與滑鼠操作！
- 包含 `v1.4.1` 所有方案 B 實車滿高修復（修正副顯示器 360px 干擾主螢幕高度）與診斷 Log 修正。

## [root-helper-v1.4.1](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.4.1) · 2026-11-28

### DX-Car Root 輔助 v1.4.1 (14)

### 實車修復重點（針對 Android 15 / 1920×720 車機實測回報）
- **徹底修復方案 B 啟動視窗上下半切（僅佔上半部 360px、底下露出其他 App）異常**：
  - 修正雙顯示器車機（`Display 0: 1920×720` + `Display 2: 360×360`）導致 `resolveSafeVerticalBounds()` 誤讀副螢幕 360px 高度的問題。
  - 強制鎖定 `Display 0` 並以 `wm size` 讀取真實實體解析度，確保方案 B 左 70%（Google 地圖）與右 30%（DX-Car 媒體分割 App）滿高覆蓋整個螢幕。
- **系統診斷工具改善**：
  - 修復 `LOGCAT_SYSTEM_FILTERED` 在 Magisk Android 15 環境的 `sh: No such file or directory` 錯誤（改用 `/system/bin/sh` 並加上防空輸出保護）。
  - 解除 `CONTAINERS` 與 `BT_MANAGER_DUMPSYS` 行數截斷，並修正 FPS 浮點數被誤判遮罩為 `[REDACTED_NUM]` 的問題。

## [root-helper-v1.4.0](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.4.0) · 2026-11-28

### DX-Car Root 輔助 App v1.4.0 (versionCode = 13)

- **方案 B 第一 UI 真雙分割架構（徹底消除閃爍）**：左側 70% 真實 Google 地圖 ＋ 右側 30% `SplitSidePanelActivity` 媒體分割 App（整合封面、天氣、6 格捷徑與底部 Dock）。
- **方案 B Dock 點擊右側 30% 啟用**：新增 `launch_plan_b_right_pane` 引擎，點擊 Dock App 直接於右側 30% 分割視窗啟用，左側 Google 地圖不閃不消失。
- **Android 14/15 Root 平板實測修正**：修復 Freeform `SurfaceControl` 定位偏移（`task resize` 後觸發 `reorder-to-front` 同步座標）與動態避讓狀態列／工作列 `mAppBounds` 防止底部 Dock 裁切。
- **取消預設 Dock 永久常駐**：預設 `dockPinnedRightShift = false`，於方案 B 啟動後可按需開啟。
- **相容雙軌 `su` 語法**：同時支援 Magisk / KernelSU (`su -c`) 與 AOSP userdebug (`su 0 sh -c`)。

## [v1.9.0](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.9.0) · 2026-11-27

### DX-Car Launcher v1.9.0 (versionCode 49)

### 繁體中文更新內容
- **第 0 UI 小工具編輯模式拖曳與縮放升級**：進入編輯模式時自動鎖定 AppWidget 內部點擊避免誤觸，每個小工具上方新增專屬「按住拖曳移動」橫桿，右下角新增專屬縮放把手。
- **手機端遠端切換車機「方案 A / 方案 B」**：手機伴侶端底部新增遠端切換控制卡，可透過藍牙直接切換車機模式。
- **永久顯示 Dock 自動讓位雙向同步**：開啟永久顯示 Dock 後，UI 0 / UI 1 / UI 2 與全螢幕開啟的任何 App 皆自動閃開側邊 Dock 寬度；切回方案 A 自動同步取消偏移。
- **內建地圖圖層精簡**：圖層選單聚焦為 Google 標準 HD 與 Google 衛星混合雙主力圖層，舊版設定平滑回落至 Google 標準 HD。

### English Release Notes
- **Page 0 Widget Edit Mode Upgrade**: Locks inner AppWidget taps while editing and adds a dedicated top drag bar and bottom-right resize handle to every widget.
- **Phone Remote Plan A / Plan B Switcher**: Added a remote Plan A / Plan B switch card at the bottom of the Phone Companion screen over Bluetooth.
- **Permanent Dock Auto-Shift Sync**: Synchronizes permanent Dock spacing across UI 0 / 1 / 2 and fullscreen apps between Launcher and Root Helper, automatically resetting when switching back to Plan A.
- **Streamlined Map Layers**: Focused map layer picker on Google Standard HD and Google Satellite Hybrid with seamless fallback.

---

### 實機演示影片 / Demo Video
- YouTube: https://youtu.be/vCQj7nQV7m8

### 下載方式（Google Play 封閉測試三步驟） / Install via Google Play Closed Testing
1. 加入測試群組 / Join Tester Group: https://groups.google.com/g/dx-file-manager-testers
2. 申請成為測試人員 / Opt-in as Tester: https://play.google.com/apps/testing/com.dxcar.launcher
3. 前往 Google Play 商店下載 / Download on Google Play: https://play.google.com/store/apps/details?id=com.dxcar.launcher

## [v1.8.6](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.8.6) · 2026-11-27

### DX-Car Launcher v1.8.6 (versionCode 45)

### 繁體中文更新內容
- **四引擎台灣門牌精準定位升級**：全面導入 Android 系統 GMS `Geocoder` ＋ ArcGIS World Geocoder ＋ 中文行政區路名分詞 Nominatim ＋ Photon 備援，徹底解決輸入完整台灣門牌地址（如「高雄市鳳山區中山路165號」等）找不到地點的問題。
- **輸入地址後自動「地圖判定偵測＋紅針確認地點」**：
  - 於「快速導航快捷鍵設定」輸入或修改回家、公司、自訂地址並儲存／新增時，自動飛至即時地圖並標出紅色目標大頭針與候選地點晶片，支援**拖曳地圖微調精準大門位置**後一鍵確認鎖定座標。
  - 下次點擊「回家／公司／自訂快捷鍵」直接以已確認座標秒開導航路線，零失誤。
  - 內建地圖導航搜尋欄同步支援「地圖判定」與搜尋結果「📍 看地圖」確認後再開始導航。

### English Release Notes
- **4-Engine Precision Address Geocoding**: Upgraded built-in map geocoder with Android GMS `Geocoder`, ArcGIS World Geocoding, smart CJK-tokenized Nominatim, and Photon fallback to reliably resolve full street-number addresses.
- **Interactive Map Detection & Pin Confirmation**: Entering Home, Work, Custom shortcuts, or destination searches now launches a live map confirmation view with candidate chips and a draggable center pin to fine-tune and lock exact coordinates before saving or navigating.

---

### 實機演示影片 / Demo Video
- YouTube: https://youtu.be/vCQj7nQV7m8

### 下載方式（Google Play 封閉測試三步驟） / Install via Google Play Closed Testing
1. 加入測試群組 / Join Tester Group: https://groups.google.com/g/dx-file-manager-testers
2. 申請成為測試人員 / Opt-in as Tester: https://play.google.com/apps/testing/com.dxcar.launcher
3. 前往 Google Play 商店下載 / Download on Google Play: https://play.google.com/store/apps/details?id=com.dxcar.launcher

## [root-helper-v1.3.5](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.3.5) · 2026-11-27

### DX-Car Root Helper v1.3.5 (versionCode 12)

### 繁體中文更新內容
- **永久顯示 Dock 自動讓位跨 App 同步 (`set_dock_pinned_right_shift`)**：支援由主啟動器同步開關「永久顯示 Dock 且所有顯示的 App 自動挪動讓位」，包含 UI 0 / UI 1 / UI 2 與全螢幕開啟的任何 App 皆自動閃開側邊 Dock，切回方案 A 自動取消。
- **更新方案 B 操作說明**：同步補齊第 0 介面編輯拖曳橫桿與永久 Dock 讓位說明。
- 包含 `v1.3.4` SELinux `/product/bin/su` 偵測繞過與 Magisk 20 秒授權逾時強化。

### English Release Notes
- **Cross-App Permanent Dock Shift Sync (`set_dock_pinned_right_shift`)**: Syncs permanent Dock auto-offset across UI 0 / 1 / 2 and fullscreen apps with the main Launcher (auto-resets when switching back to Plan A).
- Includes `v1.3.4` SELinux `/product/bin/su` bypass and 20s Magisk prompt timeout improvements.

- **SHA-256 (`DX-Car-Root-Helper-v1.3.5.apk`)**: `36EE8BAC085B527D955FCE4A11496593B35A967B5146B3892CB296E2864EB0D2`

## [root-helper-v1.3.4](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.3.4) · 2026-11-27

### DX-Car Root 輔助 App `v1.3.4`（修復 Android 15 SELinux `su` 路徑探測與 20 秒 Magisk 授權等待）

### 🇹🇼 繁體中文更新內容
- **修復無法獲得 `su` 的兩大關鍵問題**：
  1. **移除 `File(bin).exists()` 前置攔截**：Android 15 SELinux 會阻擋一般 App 對 `/product/bin/su` 或 `/debug_ramdisk/su` 進行 `stat()` 檢查（即使 `execve()` 可正常執行），現已改為直接執行探測。
  2. **延長 `su` 授權等待時間至 20 秒**：原本 `probeRootStatus()` 僅等待 4 秒，導致使用者在 Magisk 授權彈窗按下「允許」前就被逾時中斷並被 Magisk 記為拒絕。
  3. **新增「開 Magisk 授權」快捷按鈕**：未取得 Root 時可一鍵跳轉 Magisk App 檢查「超級使用者」開關。

## [root-helper-v1.3.3](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.3.3) · 2026-11-27

### DX-Car Root 輔助 App `v1.3.3`（修正方案 B 第一 UI 媒體卡片交換 ＆ 全螢幕視窗層級遮擋 Bug）

### 🇹🇼 繁體中文更新內容
- **方案 B 第一 UI 改回仿方案 A 雙卡片佈局（搭配 DX-Car Launcher v1.8.8）**：
  - **左側 70%**：調用真實原生地圖 App（預設 Google 地圖，可於輔助 App 改選）。
  - **右側 30%**：顯示啟動器媒體控制卡片（自動擷取最新播放封面、左上角天氣、下方 6 格自訂 App 捷徑），**點擊專輯封面（或點兩下中線）即可與左側原生地圖左右交換位置**！
- **徹底修復原生地圖（Freeform）永久浮在最上層遮住其他 App 的嚴重 Bug**：
  - 當從左側 Dock、App 清單或 6 格捷徑點擊任何 App（**包含再次點擊 Google 地圖本身**）時，自動將 Freeform 視窗解除並直接展開為 **100% 全螢幕（`windowingMode = 1`）**，正在導航中的 Google 地圖不會中斷，也不會再殘留半邊地圖遮住其他 App！
  - 進入全螢幕 App 時，左側 Dock 自動收合為最上層邊緣拉條；點擊 Dock「回首頁」即自動切回第一 UI / 第二 UI 的分割畫面。
  - 第二 UI 雙視窗同步套用相同視窗層級管理邏輯。

---

### 🇺🇸 English Release Notes
- **Plan B UI 1 Restored to Plan A Coolwalk Layout (with DX-Car Launcher v1.8.8)**:
  - **Left 70%**: Native Map App (defaults to Google Maps).
  - **Right 30%**: DX-Car Media Control Card (live album cover, corner weather pill, 6 app shortcuts) — **tap the album cover (or double-tap divider) to swap left/right panes**!
- **Fixed Freeform Map Permanently Floating Above Other Apps (UI 1 & UI 2)**:
  - Clicking any app from the Dock, App Drawer, or 6 shortcuts (**including tapping Google Maps again**) now cleanly transitions out of Freeform into **100% Fullscreen** without interrupting ongoing navigation or blocking other apps.
  - Dock automatically collapses into the top-most edge handle in fullscreen apps, and tapping Home on the Dock restores the UI 1 / UI 2 split layout.

## [root-helper-v1.3.2](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.3.2) · 2026-11-27

### DX-Car Root 輔助 App `v1.3.2`（隱私保護升級 ＋ 自願診斷 Log 說明）

### 🇹🇼 繁體中文更新內容
- **診斷 Log 隱私強化與透明說明**：
  - 明確標示診斷 Log 僅供**「遇到問題時，自願寄給開發者判讀」**，若您願意再點擊寄送。
  - **絕不紀錄或傳送定位與隱私**：只鎖定擷取必要的車機盒子硬體型號、顯示更新率、藍牙架構與 OTA 套件資訊；嚴格過濾並遮罩 GPS 經緯度、SSID/BSSID 與裝置完整 MAC 位址。
  - 點擊診斷按鈕前會先顯示清楚的隱私說明對話框，同意後才產生報告。

---

### 🇺🇸 English Release Notes
- **Privacy-First Diagnostic Log & Voluntary Consent**:
  - Clearly explains that diagnostic logs are **strictly voluntary** for troubleshooting when issues occur.
  - **Zero Location or Personal Data**: Collects only essential car-box hardware, display refresh rate, Bluetooth stack architecture, and OEM OTA info — GPS/location, SSID/BSSID, and full device MAC addresses are filtered and redacted.
  - Added a transparent consent dialog before generating or exporting any diagnostic log.

## [root-helper-v1.3.1](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.3.1) · 2026-11-27

### DX-Car Root 輔助 App `v1.3.1`（新增車機藍牙架構深度偵測與 Gmail 一鍵寄送）

### 🇹🇼 繁體中文更新內容
- **新增「車機藍牙架構深度診斷」並整合至 Gmail 一鍵寄送（`dx9901mk5@gmail.com`）**：
  - 自動偵測車機盒屬於 **原生 Android 藍牙堆疊 (`NATIVE_ANDROID_BLUETOOTH`)**、**廠商獨立藍牙服務 (`gocsdk` / `nfore` / `suding`)** 或 **混合架構 (`HYBRID`)**，並於信件內文直接附上判讀摘要 `BT_ARCHITECTURE_VERDICT`。
  - 完整紀錄藍牙相關套件清單、執行中進程與背景 Service、藍牙系統屬性、`dumpsys bluetooth_manager` 與廠商藍牙套件的 Broadcast Receiver / Intent Action，方便精準設計自動重連機制。

---

### 🇺🇸 English Release Notes
- **Added Car Head-Unit Bluetooth Architecture Diagnostics + One-Tap Gmail Export (`dx9901mk5@gmail.com`)**:
  - Automatically detects whether the AI Box uses **Native Android Bluetooth**, a **Vendor Standalone BT Service (`gocsdk` / `nfore` / `suding`)**, or a **Hybrid** stack, including a `BT_ARCHITECTURE_VERDICT` summary right in the email body.
  - Captures BT packages, running processes/services, BT properties, `dumpsys bluetooth_manager`, and vendor BT Intent Receivers/Actions in the attached log file.

## [root-helper-v1.3.0](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.3.0) · 2026-11-27

### DX-Car Root 輔助 App `v1.3.0`（僅提供輔助 APK，主程式請由 Google Play 更新）

### 🇹🇼 繁體中文更新內容
- **方案 B 全新雙工作區（UI 1 & UI 2 皆支援獨立雙原生視窗）**：
  - **UI 0（第 0 介面）**：維持自訂小工具看板。
  - **UI 1（第 1 介面）**：改為雙原生視窗，預設 **左 Google 地圖 70% ＋ 右 YouTube 30%**，可於輔助 App 內自由改選左右 App 與預設分割比例。
  - **UI 2（第 2 介面）**：獨立第二組雙原生視窗（預設 50:50），同樣可自由改選地圖與影音播放 App。
- **懸浮中線手勢教學（搭配 DX-Car Launcher v1.8.7）**：
  - **長壓中線不放開**：出現發光脈動與 `◀ 比例 ▶` 動畫提示，左右拖曳放開即套用新比例（UI 1 與 UI 2 皆支援）。
  - **點兩下中線**：立即左右交換兩個原生視窗。
  - **左右滑動中線**：於 `0 / 1 / 2` 三介面循環切換。
- **內建「方案 B 操作手勢教學」卡片**：在輔助 App 方案 B 分頁即可隨時查閱完整手勢與設定說明。

---

### 🇺🇸 English Release Notes
- **Plan B Dual Native Workspaces (UI 1 & UI 2)**:
  - **UI 0**: Keeps the custom widgets board.
  - **UI 1**: Upgraded to dual native app windows — defaults to **Google Maps 70% (left) + YouTube 30% (right)**, fully customizable in the Helper App.
  - **UI 2**: Independent second dual native app workspace (default 50:50) with customizable left & right apps.
- **Floating Center Divider Gestures (with DX-Car Launcher v1.8.7)**:
  - **Long-press & hold** on the center divider until the glowing `◀ ratio ▶` animation appears, then drag to resize (both UI 1 & UI 2).
  - **Double-tap** the divider to swap left/right windows immediately.
  - **Swipe left/right** on the divider to cycle Pages `0 / 1 / 2`.
- **In-App Gesture Guide**: Added a built-in Plan B Gesture Guide card inside the Helper App.

## [root-helper-v1.2.1](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.2.1) · 2026-11-27

### DX-Car Root Helper v1.2.1 (versionCode 6)

### 繁體中文修正內容
- **修復 `v1.2.0` 開啟閃退問題**：
  1. 改採與主啟動器一致的 `Theme.Material.NoActionBar`＋`hardwareAccelerated="true"`，並以安全防護的 `WindowCompat` / `WindowInsetsControllerCompat` 取代重複呼叫 `enableEdgeToEdge()`，解決特定車機盒與 Android 15 OEM 系統主題衝突。
  2. 將「掃描全部已安裝 App 與轉碼圖示」改為**進入方案 B 分頁或開啟挑選器時才延遲載入**，且強制轉為純軟體 `ARGB_8888` 小圖示，徹底避開啟動記憶體峰值與 `HARDWARE` Bitmap 繪製崩潰。
  3. 新增內建異常捕捉與回報卡片（`last_crash.txt` 自動併入 Gmail 診斷 Log），方便日後第一時間定位任何特殊車機環境問題。
- 保留完整 `v1.2.0` Material 3 現代化控制中心、專屬自適應圖示、方案 B 即時縮圖預覽與真實 App 挑選器。

### English Release Notes
- **Fixed `v1.2.0` Startup Crash**:
  1. Replaced `Theme.DeviceDefault.NoActionBar` + repeated `enableEdgeToEdge()` calls with `Theme.Material.NoActionBar`, `hardwareAccelerated="true"`, and guarded `WindowCompat` / `WindowInsetsControllerCompat`.
  2. Switched installed app icon loading from eager cold-start decoding to lazy loading on the Plan B tab / App Picker using safe software `ARGB_8888` bitmaps (avoiding startup OOM and `HARDWARE` bitmap crashes).
  3. Added automatic uncaught-exception logging integrated into the one-tap diagnostic Gmail report.

- **SHA-256 (`DX-Car-Root-Helper-v1.2.1.apk`)**: `83EB610CEB3A57FC3921D57FF6238775A433F1638C1F255ADB334F8CB40493E3`

## [v1.8.1](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.8.1) · 2026-11-26

DX-Car Launcher v1.8.1 (versionCode 40)

本版本已全面改由 Google Play 商店發布與更新（無 GitHub 附件檔案）：
1. 加入 DX Google 測試群組：https://groups.google.com/g/dx-file-manager-testers
2. 申請成為測試人員：https://play.google.com/apps/testing/com.dxcar.launcher
3. Google Play 商店下載：https://play.google.com/store/apps/details?id=com.dxcar.launcher

🎬 實機功能演示影片 / Demo Video (YouTube)：
https://youtu.be/vCQj7nQV7m8

---

### What's New in v1.8.1
- Fixed the floating top-left YouTube handoff button disappearing inside the YouTube App (during search, IME, or dialog transitions) by filtering transient packages and adding Accessibility Window + UsageStats dual foreground detection

## [v1.8.0](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.8.0) · 2026-11-26

DX-Car Launcher v1.8.0 (versionCode 39)

本版本已全面改由 Google Play 商店發布與更新（無 GitHub 附件檔案）：
1. 加入 DX Google 測試群組：https://groups.google.com/g/dx-file-manager-testers
2. 申請成為測試人員：https://play.google.com/apps/testing/com.dxcar.launcher
3. Google Play 商店下載：https://play.google.com/store/apps/details?id=com.dxcar.launcher

🎬 實機功能演示影片 / Demo Video (YouTube)：
https://youtu.be/vCQj7nQV7m8

---

### What's New in v1.8.0
- Added Page 0 Custom Widgets Board (0-1-2 order; starts on Page 1 by default, swipe right on Page 1 seam to enter Page 0; supports Built-in Car Widgets & Android System AppWidgets)
- Added Quick Nav Shortcuts Bar below built-in map search (Home / Work / + / Gear with Google Maps shortcut pre-read)
- Back/Recents long-press reduced to 2s with expanding radial halo glow
- Added preset Day/Night car screen brightness sliders in Settings

## [root-helper-v1.2.0](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.2.0) · 2026-11-26

### DX-Car Root Helper v1.2.0 (versionCode 5)

### 繁體中文更新內容（全面 Material 3 現代化改版）
- **全新 Android 15/16 Material 3 現代設計規範**：全面導入 `enableEdgeToEdge()` 滿版邊到邊顯示、多層次 Tonal Surface 卡片與跟隨系統深／淺色主題（頂欄支援一鍵切換）。
- **全新專屬向量自適應 App 圖示**：淘汰預設舊系統圖示，改用與 DX-Car Launcher 一致的深海藍盾牌雙視窗自適應向量圖示。
- **車機／平板／手機自適應導覽列**：寬螢幕自動切換左側 `NavigationRail`、窄螢幕改用底部 `NavigationBar`，清楚劃分 **總覽 / 方案 B / 60Hz 顯示 / OTA 防護** 四大分頁，徹底告別擠壓與雜亂長頁。
- **方案 B 互動式車機縮圖預覽 ＋ 真實 App 挑選器**：
  - 即時預覽 **UI 1 (70:30)** 與 **UI 2 (自訂比例)** 及 Dock 常駐右移效果，並提供 `3:7 / 4:6 / 5:5 / 6:4 / 7:3` 快選晶片。
  - 新增現代 `ModalBottomSheet` 已安裝 App 挑選視窗（附真實 App 圖示、搜尋列與導航／影音快選晶片），不再需要手打套件名稱！
- **OTA 套件快選晶片與現代化回饋**：自動偵測到的 OTA 套件改以可點選 `FilterChip` 呈現，並導入 `SnackbarHost` 與頂部進度條提供俐落操作回饋。
- 舊版 `v1.1.0` 開啟後即可自動偵測並透過 Root 靜默更新至 `v1.2.0`。

### English Release Notes
- **Modern Android 15/16 Material 3 Redesign**: Full edge-to-edge UI (`enableEdgeToEdge()`), layered tonal surface hierarchy, Light/Dark theme support with top-bar quick toggle, and a custom adaptive vector app icon.
- **Adaptive Control Center Navigation**: `NavigationRail` on wide car/tablet screens and `NavigationBar` on phones across 4 clean sections (**Overview**, **Plan B**, **Display 60Hz**, **OTA Shield**).
- **Plan B Live Preview & Installed App Picker**: Interactive miniature preview of UI 1 (70:30) and UI 2 split ratios + Dock right-shift, plus a searchable `ModalBottomSheet` app picker displaying real installed app icons.

- **SHA-256 (`DX-Car-Root-Helper-v1.2.0.apk`)**: `25488D99759B732EFB87BBDD43BECFC744D056B1DDBDDC8B7A1E3B64D4E78B71`

## [root-helper-v1.1.0](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.1.0) · 2026-11-26

### 🇹🇼 繁體中文說明 — DX-Car Root 輔助 App (`v1.1.0`)
- **新增方案 B 雙視窗定位引擎 (`PlanBWindowEngine`)**：自動開啟系統多視窗並定位 UI 1（70% 原生導航）與 UI 2（左右雙原生 App 自由比例／互換），支援常駐 Dock 右移不重疊，並內建車機原廠 `persist.splitscreen.percent` 分屏廣播備援。
- **支援自動更新**：已安裝 `v1.0.2` 的車機可直接於輔助 App 內點「檢查 GitHub 更新」自動下載並跳出安裝畫面。

---

### 🇺🇸 English Documentation — DX-Car Root Helper App (`v1.1.0`)
- **Plan B Dual-Window Engine (`PlanBWindowEngine`)**: Enables system multi-window globals and snaps UI 1 (70% native navigation) and UI 2 (customizable dual native apps with swap & ratio resize) with non-overlapping pinned Dock offset and OEM split-screen fallback.
- **Self-Update Ready**: Devices on `v1.0.2` can tap "Check GitHub Update" inside the helper app to download and open the installer automatically.

## [root-helper-v1.0.2](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.0.2) · 2026-11-26

### 🇹🇼 繁體中文說明 — DX-Car Root 輔助 App (1.0.2)
- **修正自動更新安裝**：補齊 REQUEST_INSTALL_PACKAGES 權限與未知來源安裝引導，下載新版 APK 後自動跳出安裝畫面。
- **修正 su 授權探測**：逐一實測 su、/debug_ramdisk/su、/sbin/su、/system/bin/su、/system/xbin/su、/product/bin/su，避免被系統保留路徑阻擋而無法彈出 Magisk 授權視窗。

---

### 🇺🇸 English Documentation — DX-Car Root Helper App (1.0.2)
- **Fix Auto-Update Installer**: Added REQUEST_INSTALL_PACKAGES permission and Unknown Sources prompt so downloaded APKs open the installer automatically.
- **Fix su Binary Probing**: Iterates through su, /debug_ramdisk/su, /sbin/su, /system/bin/su, /system/xbin/su, and /product/bin/su until a working uid=0 binary responds.

## [root-helper-v1.0.1](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.0.1) · 2026-11-26

### 🇹🇼 繁體中文說明 — DX-Car Root 輔助 App (1.0.1)
- **修正**：明確探測 /product/bin/su、/system/bin/su、/system/xbin/su、/debug_ramdisk/su，解決部分 Android 15 車機盒 App 環境找不到 su 或無法授權的問題。
- **GitHub 自動更新**：支援自動檢查與下載新版輔助 APK。
- **一鍵診斷 Log 寄送**：蒐集 display、SurfaceFlinger、containers、sudingConfig.ini、OTA 套件與 logcat 寄送至 dx9901mk5@gmail.com。

---

### 🇺🇸 English Documentation — DX-Car Root Helper App (1.0.1)
- **Fix**: Explicitly resolves /product/bin/su, /system/bin/su, /system/xbin/su, and /debug_ramdisk/su so Android 15 AI Boxes that place su under /product/bin grant root cleanly.
- **Automatic GitHub Self-Update**, **Diagnostic Log to Gmail**, **60Hz Feasibility Check**, **Plan B UI Customization**, and **OEM OTA Interception**.

## [root-helper-v1.0.0](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/root-helper-v1.0.0) · 2026-11-26

### 🇹🇼 繁體中文說明 — DX-Car Root 輔助 App (1.0.0)

> 📌 **發布原則**：GitHub **僅單獨提供 Root 輔助 APK**（已移除所有主程式 APK）。主啟動器 DX-Car Launcher 請一律由 Google Play 商店下載安裝。

- **Play 合規分拆**：主啟動器不含 su 邏輯，偵測到已安裝本輔助 App 後即解鎖「方案 B（Root 特權模式）」。
- **GitHub 自動檢查與下載更新**：啟動輔助 App 自動比對 GitHub Releases 最新版本，有新版即自動下載並透過 Root（或安裝器）更新。
- **一鍵診斷 Log 寄送**：蒐集 display、SurfaceFlinger、containers、sudingConfig.ini、OTA 套件與 logcat，一鍵寄送 Gmail 至 dx9901mk5@gmail.com。
- **60Hz / 60fps 能力判讀與設定**：先檢測車機顯示模式並提示是否可行，確認可行才開放開啟 60Hz 更新率。
- **方案 B 介面客製化**：維持

## [v1.7.9](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.7.9) · 2026-11-25

### DX-Car Launcher v1.7.9 (versionCode 38)

### 繁體中文更新內容
- **全新重構「不擋畫面 3D 雙指快捷懸浮條」**：徹底廢除舊版全螢幕攔截遮罩與單列溢位橫幅，全面改為小巧可拖曳的 `WRAP_CONTENT` 4 鍵浮動條（`3D 仰角 ⬆`、`2D 平視 ⬇`、`放大 ＋`、`縮小 －`）。
- **徹底杜絕摺疊機／平板卡死**：浮動條以外 100% 維持原生觸控穿透，地圖、按鈕與 Dock 永遠可直接操作；頂部固定握把、`?` 教學與醒目紅色 `✕` 關閉鍵，任何螢幕寬度都不會再將關閉鈕擠出畫面。
- **雙模式智慧驅動＋長按連發微調**：
  - 內建 MapLibre 地圖免無障礙權限即可直接 60fps 動畫微調 3D 仰角與縮放（並記憶手動傾角）。
  - 外部導航 App（Google 地圖等）透過無障礙自動避開懸浮條座標、於手指放開後穩定送出 1～3 段真實雙指手勢。
- **完整四語系同步更新**：繁體中文 / 简体中文 / English / 日本語。

### English Release Notes
- **Redesigned Non-Blocking Floating 3D Control Bar**: Replaced the legacy fullscreen touch-intercepting overlay with a compact, draggable `WRAP_CONTENT` 4-button bar (`3D Tilt ⬆`, `2D Flat ⬇`, `Zoom +`, `Zoom −`).
- **Zero Screen Lockout on Foldables & Tablets**: Everything outside the compact bar remains 100% natively touchable (including maps and the Dock), with a fixed header featuring a prominent red `✕` close button that can never overflow off-screen.
- **Smart Dual-Mode Control + Hold-to-Repeat**: Directly animates the built-in MapLibre camera at 60fps (no extra permission needed) and cleanly dispatches 2-finger Accessibility gestures onto external maps (like Google Maps) while avoiding the bar's own bounds.

---

### 實機演示影片 / Demo Video
- YouTube: https://youtu.be/vCQj7nQV7m8

### 下載方式（Google Play 封閉測試三步驟） / Install via Google Play Closed Testing
1. 加入測試群組 / Join Tester Group: https://groups.google.com/g/dx-file-manager-testers
2. 申請成為測試人員 / Opt-in as Tester: https://play.google.com/apps/testing/com.dxcar.launcher
3. 前往 Google Play 商店下載 / Download on Google Play: https://play.google.com/store/apps/details?id=com.dxcar.launcher

## [v1.7.8](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.7.8) · 2026-11-25

### DX-Car Launcher v1.7.8

### ✨ 本版調整
- **暫時移除 Dock「3D 類滑鼠指標」入口與懸浮層**：將首頁 Dock、懸浮 Dock 與設定頁中的 3D 類滑鼠指標按鈕暫時隱藏移除，待後續修復完成後重新上架。

### 📲 Google Play 封閉測試下載（三步驟）
1. 加入測試群組：https://groups.google.com/g/dx-file-manager-testers
2. 申請成為測試人員：https://play.google.com/apps/testing/com.dxcar.launcher
3. Google Play 下載：https://play.google.com/store/apps/details?id=com.dxcar.launcher

## [v1.7.7](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.7.7) · 2026-11-25

DX-Car Launcher v1.7.7 (versionCode 36)

本版本已全面改由 Google Play 商店發布與更新（無 GitHub 附件檔案）：
1. 加入 DX Google 測試群組：https://groups.google.com/g/dx-file-manager-testers
2. 申請成為測試人員：https://play.google.com/apps/testing/com.dxcar.launcher
3. Google Play 商店下載：https://play.google.com/store/apps/details?id=com.dxcar.launcher

🎬 實機功能演示影片 / Demo Video (YouTube)：
https://youtu.be/vCQj7nQV7m8

---

### What's New in v1.7.7
- Bidirectional YouTube handoff via pinned top-left YouTube icon (Page 2 YT ↔ YouTube App with exact URL & timestamp, auto-fullscreen back to Page 2)
- Removed hotspot prompts in favor of Bluetooth pairing & auto-reconnect
- Phone UI: Reconnect Bluetooth button, editable default BT device name, Home Screen Shortcut & Quick Settings Tile
- Customizable Page 1 default Weather App in Settings (defaults to Google App)

## [v1.7.6](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.7.6) · 2026-11-25

DX-Car Launcher v1.7.6 (versionCode 35)

本版本已全面改由 Google Play 商店發布與更新（無 GitHub APK 檔案）：
1. 加入 DX Google 測試群組：https://groups.google.com/g/dx-file-manager-testers
2. 申請成為測試人員：https://play.google.com/apps/testing/com.dxcar.launcher
3. Google Play 商店下載：https://play.google.com/store/apps/details?id=com.dxcar.launcher

---

### What's New in v1.7.6
- Fixed Phone Companion UI to automatically follow system Dark/Light theme
- Added Theme Toggle button (System / Dark / Light) at the top of the Phone Companion UI

## [v1.7.5](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.7.5) · 2026-11-25

DX-Car Launcher v1.7.5 (versionCode 34)

本版本已全面改由 Google Play 商店發布與更新（已移除 GitHub APK 檔案）：
1. 加入 DX Google 測試群組：https://groups.google.com/g/dx-file-manager-testers
2. 申請成為測試人員：https://play.google.com/apps/testing/com.dxcar.launcher
3. Google Play 商店下載：https://play.google.com/store/apps/details?id=com.dxcar.launcher

---

### What's New in v1.7.5
- Settings Backup & Restore (custom default name, Local SAF & Google Drive App upload)
- Page-switch HUD pill 'Don't show' button + Settings toggle
- Removed top-left Mic assistant button from Dock
- Notification Center horizontal swipe-to-remove & long-press quick replies
- Page 2 YouTube pinned top-left icon hands off current URL & timestamp to YouTube App
- Fixed weather button to open Google App Froggy Weather directly

## [v1.7.4](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.7.4) · 2026-11-25

### DX-Car Launcher v1.7.4 更新內容

### 🌐 全介面 100% 四語系完整支援（繁體中文／简体中文／English／日本語）
- **全模組即時無縫切換**：補齊車機首頁、即時地圖搜尋與圖層、離線地圖分區與下載進度、媒體控制卡、自訂捷徑、常駐 Dock、來電與訊息橫幅、App 選單與資料夾、分屏製作器、完整車機設定頁，以及手機遠端觸控與通知同步端所有文字的 **繁體中文／简体中文／English／日本語** 四語系翻譯（0ms 免重啟切換）。
- **Android 系統層語系宣告與 `targetSdk = 36` 升級**：新增 `locales_config.xml` 系統單一應用程式語言支援、停用 Play AAB 語言拆包，並升級 `targetSdk = 36` 正式發佈至 Google Play。

### 📦 驗證資訊
- **檔案**：`DX-Car-Launcher-v1.7.4.apk`（`versionCode = 33`）
- **SHA-256**：`D7D807802B8930725956D9DE6BC1EF9CF113CA1E71AB5589D4EA265FA04C0DA3`

## [v1.7.3](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.7.3) · 2026-11-25

### DX-Car Launcher v1.7.3 更新內容

### 🌤️ 點擊天氣膠囊直達 Google App 原生雙欄青蛙天氣預報頁
- **改走官方匯出 `/gaweather` 深連結 (`LocalWeatherRepository`)**：修正新版 Google App 移除舊 `dynact://velour` 後點擊天氣未跳出原生天氣畫面的問題，改以 `https://www.google.com/gaweather` 指定 `com.google.android.googlequicksearchbox` 並強制主螢幕 `Display.DEFAULT_DISPLAY` 啟動，點擊左上角天氣膠囊即刻展開雙欄 **Google App 青蛙天氣預報專頁**。
- **Google Play 審查規範同步升級**：升級 `com.android.billingclient:billing-ktx:8.0.0`、打包 Release 原生偵錯符號表 (`SYMBOL_TABLE`)，並同步上架 Google Play。

### 📦 驗證資訊
- **檔案**：`DX-Car-Launcher-v1.7.3.apk`（`versionCode = 32`）
- **大小**：`90,935,484 bytes`
- **SHA-256**：`E02EBA12FDEC6A400B3BE53848B2D39B52BEECAB9EB9AADC71B07F9E0A2C7B29`

## [v1.7.1](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.7.1) · 2026-11-25

### DX-Car Launcher v1.7.1 更新內容

### 🎵 第一介面右側媒體播放器預設改為 YouTube Music
- **預設綁定 YouTube Music (`com.google.android.apps.youtube.music`)**：全新安裝與待機時，第一介面 (`1/2`) 右側媒體控制卡預設顯示 **YouTube Music** 大圖示，點擊 `▶` 或左下角 App 圖示即可直接喚醒播放或進入 App（若車機未安裝 YT Music，則自動依序降級選用網易雲音樂／Spotify／KKBOX／Apple Music／VLC）。
- **防止系統背景服務搶占媒體卡**：過濾第二介面內建橋接 (`com.dxcar.launcher`) 與 Google 搜尋 (`com.google.android.googlequicksearchbox`) 等非音樂待機 `MediaSession`，不再誤覆蓋上次使用的音樂 App。
- **同步重製 10 吋車機橫向平板 ＋ 手機遠端操控雙機同框商店素材**。

### 📦 驗證資訊
- **檔案**：`DX-Car-Launcher-v1.7.1.apk`（`versionCode = 30`）
- **大小**：`90,935,384 bytes`
- **SHA-256**：`44EC86881AD9CCA114EB18D33FB2DFDAC1C039915B6CB9A286FE5677D7BC8F0B`

## [v1.7.0](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.7.0) · 2026-11-25

### DX-Car Launcher v1.7.0 更新內容

### 📖 設定頁描述新增「第一介面 (1/2) ＆ 第二介面 (2/2)」完整使用教學
- **設定頁卡片內嵌完整操作說明**：於車機設定最上方「首頁方案、第一／第二介面教學與離線地圖」直接呈現 **「📖 第一介面 (1/2) ＆ 第二介面 (2/2) 操作說明」**（支援繁體中文／简体中文／English／日本語四語系），並附上右上角 **「放大教學」** 按鈕可展開車用大字體教學視窗：
  1. **切換第一／第二介面**：按住畫面中央分隔線握把（`1/2` 或 `2/2`）向左或向右滑動即可無限迴圈切換。
  2. **第一介面 (`1/2`) 導航地圖 ＋ 大封面音樂天氣卡**：
     - **卡片互換**：點擊播放器上方「專輯封面」即可左右交換主／副視窗大小（下方按鈕與 6 格自訂捷徑皆可直接點擊操作）。
     - **天氣與播放 App**：點擊封面左上角「天氣地點膠囊」直開 Google 天氣；點擊點讚（`♡`）旁的「App 圖示」直接進入該音樂播放 App。
     - **地圖圖層與路況**：點擊地圖右下角「圖層圓鈕」可切換標準／衛星／3D 向量底圖與疊加 Google 即時路況。
  3. **第二介面 (`2/2`) 1:1 內建地圖 ＋ YouTube 視窗播放（預設 `720p`）**：
     - **左右視窗對調**：長壓中央 `2/2` 分隔線即可平滑互換地圖與 YouTube 左右位置。
     - **右半邊全螢幕**：於 YouTube「上半部影片區上滑」（或點播放器右下角全螢幕鈕）進入滿版右半全螢幕；「下滑」或再點按鈕即可退出。
     - **全螢幕快轉手勢**：左 `1/3` 點兩下倒退 10 秒、右 `1/3` 點兩下快轉 10 秒；左右 `1/3` 點兩下按住不放可「持續加速倒退／快轉」；左右橫滑可拖曳時間軸（中央 `1/3` 維持 YouTube 原生點控）。
     - **跨系統背景持續播音**：支援方向盤按鍵控播；切去 Google 地圖、瀏覽器或回到原車機盒桌面皆持續背景播放（僅其他音樂 App 播放時自動暫停）。

### 📦 驗證資訊
- **檔案**：`DX-Car-Launcher-v1.7.0.apk`（`versionCode = 29`）
- **大小**：`90,935,388 bytes`
- **SHA-256**：`E3587C70FB61BD882307A13566A74E8BACEA0ABD462E76A9F73DE9C551A90764`

## [v1.6.9](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.6.9) · 2026-11-25

### DX-Car Launcher v1.6.9 (versionCode 28)

### 更新與修正重點
1. **手機來電顯示聯絡人姓名與陌生純號碼**
   - 補齊 Android 9+ 讀取來電號碼所需的 `READ_CALL_LOG`（僅 GitHub Direct 版宣告，Play 版維持合規隔離）與 `READ_CONTACTS` 手機端開啟自動授權提示。
   - 支援 `incallui` 來電通知、`CallStyle` (`tel:` URI)、自訂 `RemoteViews` 文字解析、`+886 / 09` 雙格式通訊錄反查與待機喚醒封包暫存：**已存聯絡人顯示「聯絡人名稱＋號碼」，未存聯絡人直接顯示「純電話號碼」**。
2. **第一介面播放器滿版封面、僅點封面交換卡片、左上疊圖天氣與控制列 App 圖示**
   - 移除阻擋下方按鈕的副卡片交換遮罩與圖 4 頂部多餘工具列／重複 App 名稱。
   - 專輯封面放大填滿上方紅框，**僅點擊封面才交換左右卡片**，下方控制按鈕與 6 格捷徑 100% 隨時可直接操作。
   - 天氣與地理位置濃縮至封面左上角半透明疊圖膠囊（點擊直接開啟 Google 天氣）。
   - 播放中的 App 圖示移至點讚按鈕旁，點擊即可直接進入該播放 App。

### 檔案校驗 (SHA-256)
- `DX-Car-Launcher-v1.6.9.apk`: `6071C4625FE7D6E42F02C9B540EAB3CB81F8FF4AC69011A491FE60B79574EAB4`

## [v1.6.8](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.6.8) · 2026-11-25

### DX-Car Launcher v1.6.8 (versionCode 27)

### 修正重點
1. **修復第二介面 (`2/2`) YouTube 播放衝突 ＆ 取消中央雙擊攔截**
   - 移除與 Chromium WebView 內建 `AudioFocusDelegate` 互搶焦點導致影片自動暫停的自訂 `AudioFocusRequest`，恢復點選即順暢播放，同時維持切往原車機盒桌面、Google 地圖、瀏覽器背景持續播音（其他音樂 App 播放時由 Chromium 原生焦點自動退讓暫停）。
   - 全螢幕狀態下**取消中央 `1/3` 雙擊播放／暫停攔截**，完全維持原本 YouTube 操控方式；左右兩側 `1/3` 雙擊（`-10秒` / `+10秒`）、雙擊按住持續加速倒退／快轉與橫滑時間軸繼續保留。
2. **恢復啟動器地圖即時路況顯示**
   - 修正 `lyrs=traffic` 單獨請求回傳空白圖磚問題，改為下層保留離線快取底圖 (`lyrs=m / y`)、開啟路況時上層疊加真實即時路況圖磚 (`lyrs=m,traffic / y,traffic`)，同時兼顧線上即時路況與無網路離線快取。

### 檔案校驗 (SHA-256)
- `DX-Car-Launcher-v1.6.8.apk`: `4EA753B90D54CB71FC939B504DA92D39528E856040857250918031E154C0A02D`

## [v1.6.7](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.6.7) · 2026-11-25

### DX-Car Launcher v1.6.7 (versionCode 26)

### 新功能與修正重點
1. **通知與來電橫幅五段縮放 (`0.5X / 0.75X / 1X 預設 / 1.5X / 2X`) ＆ 單鍵動畫展開快速回覆**
   - 以實車左上紅框尺寸重新校正為 `1X` 預設（框體、字體、圖示等比縮小），移除左右滑動提示字，保留直覺橫滑關閉。
   - 濃縮為單顆「💬 快速回覆」按鈕，點擊以彈簧動畫展開水平滑動選項列（吸收橫滑防誤觸關閉通知）；設定頁支援自由新增、刪除與恢復預設快速回覆詞組，同步套用首頁與外部 App 懸浮通知。
2. **來電橫幅放大接聽掛斷鈕 ＆ 補齊聯絡人姓名顯示**
   - 來電橫幅連動縮放並維持大尺寸接聽／掛斷圓鈕；補齊手機與車機雙端 `ContactsContract.PhoneLookup` 通訊錄反查、Android 12+/14+ `CallStyle` 人物解析、執行期通訊錄授權與防空白廣播覆蓋合併機制。
3. **Dock 頂部時間滿寬放大、數字通知、系統選單直達與首頁鍵修正**
   - 時間放大填滿 Dock 左右寬度，`AM/PM` 小字掛於右下角；廢除自建下拉面板（點 Wi-Fi 進系統 Wi-Fi 選單、點藍牙進系統藍牙選單、點時間拉出系統原生下拉快捷列）。
   - 通知按鈕移至 Wi-Fi／藍牙下方，有未讀通知時直接醒目顯示未讀數字。
   - 左下角按鈕預設一律回啟動器首頁，**唯有已在啟動器首頁時**才顯示並展開 App 清單。
4. **修復離線地圖卡 `2%` ＆ 設定頁百分比進度 ＆ 右下角圖層選單整合**
   - 內建本地迴路 HTTP 樣式供應器解決 MapLibre `file://` 卡死 `2%` 問題，分離底圖與路況圖層達成 100% 離線快取命中，於地圖與設定頁同步顯示即時百分比進度 (`0% ~ 100%`)。
   - 移除地圖上方路況與左上底圖膠囊，統一收進右下角圖層圓鈕。
5. **第二介面 (`2/2`) YouTube 全套手勢、預設 `720p`、跨全系統背景播放 ＆ 第一介面交換加速**
   - 限定上半部影片區上滑或點播放器右下全螢幕鈕進入滿版右半全螢幕（下滑或再點按鈕退出）。
   - 全螢幕專屬手勢：中間 `1/3` 點兩下播放／暫停、左右 `1/3` 點兩下倒退／快轉 10 秒、左右 `1/3` 點兩下按住持續加速倒退／快轉、左右水平滑動拖曳時間軸。
   - 預設鎖定 `720p` 解析度；改用 `BackgroundPlayableWebView` 搭配 `AudioFocus` 與外部 `MediaSession` 監聽，切往原車機盒桌面、Google 地圖、瀏覽器、系統設定皆持續背景播放，僅別的媒體 App 播放時才自動暫停。
   - 第一介面卡片 3D 交換動畫由 `1500ms` 加速至 `680ms`。

### 檔案校驗 (SHA-256)
- `DX-Car-Launcher-v1.6.7.apk`: `AC9FCBDB35EC99032914850675FA059891CA6589884CB2E80947371E7C2BD042`

## [v1.6.6](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.6.6) · 2026-11-24

### DX-Car Launcher v1.6.6（修復設定頁面與彈窗點擊 Dock 返回鍵無反應）

### ✨ 本版修復重點
- **徹底修復設定頁面點擊 Dock 返回鍵無反應**：
  - 修正 `CoolwalkDock` 返回／多工複合按鈕 `pointerInput(Unit)` 閉包過期與車用螢幕微滑誤取消問題（改用 `rememberUpdatedState` 並放寬容錯）。
  - 設定頁內「權限需求」與「教學彈窗」全面納管至統一返回堆疊並補齊 `BackHandler`，點擊 Dock 返回或系統返回皆能逐層關閉並退回上頁。
  - 進入系統設定等外部頁面時，若尚未開啟無障礙服務，點擊懸浮 Dock 返回鍵會明確跳出提示。
- **Play 版 AAB 同步跟進**：`DX-Car-Launcher-v1.6.6-play.aab` 已同步建置備妥。

### 🔐 產出校驗資訊
- GitHub APK：`DX-Car-Launcher-v1.6.6.apk`（`90,853,432 bytes` · SHA-256：`B400D42866436386354456061AFA370E51088F19C4F896A0B5D689BBBCEC8BC8`）
- Play AAB：`DX-Car-Launcher-v1.6.6-play.aab`（`28,723,165 bytes` · SHA-256：`8C55E4124DD0087D0E240DB76D2586C149FEAFD6D5D997E89A28C161C880078C`）

## [v1.6.5](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.6.5) · 2026-11-24

### DX-Car Launcher v1.6.5（媒體卡滿寬放大專輯封面 ＋ Play 版同步備妥）

### ✨ 本版更新內容
- **媒體控制卡專輯封面大幅放大 (`MediaControlCard`)**：
  - 將專輯封面改為 **滿寬自適應圓角大封面**，填滿播放器中央主視覺區，不再受限於小正方形而留下左右空白。
  - 歌名／歌手、時間進度條、愛心點讚與上下首按鈕、頂部天氣列與下方 6 格捷徑皆採獨立分區保護，實車各種解析度皆不會被擠壓或裁切。
- **Play 版 AAB 同步跟進**：
  - 已同步產出 `DX-Car-Launcher-v1.6.5-play.aab` 備妥於本機 `dist/`，待後續正式送審使用。

### 🔐 產出校驗資訊
- GitHub APK：`DX-Car-Launcher-v1.6.5.apk`（`90,853,436 bytes` · SHA-256：`99930B5C1075BFDFC1AA5E64535D9E85FB84E5FFDEEEB4572223828685334246`）
- Play AAB：`DX-Car-Launcher-v1.6.5-play.aab`（`28,720,649 bytes` · SHA-256：`4828DD63196FE083BFDE2538139E6267BE8F7F93E25D5F9F1AEE3C4D2C5FE5DD`）

## [v1.6.4](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.6.4) · 2026-11-24

### DX-Car Launcher v1.6.4 (versionCode 23)

### 新功能與修正
- **第二介面中線長壓交換視窗**：在第二介面 (`1:1` 內建地圖 + YouTube) 長壓中央分隔線，即可平滑互換左右視窗位置且維持 YouTube 背景常駐不重整。
- **設定預留方案 B 給已 Root 車機**：於設定頁同步顯示「方案 B：Root 特權進階模式（預留給已 Root 車機）」，一般未 Root 車機可正常使用方案 A（無提權漏洞，完全符合 Google Play 規範）。
- **點擊天氣列直開 Google 天氣**：修正媒體卡頂部天氣列點擊不再被副卡片交換手勢攔截，點擊直接開啟 Google 天氣頁面。
- **GitHub / Play 雙通道嚴格同步**：同步所有功能與修復至 GitHub (`direct` APK) 與 Google Play (`play` AAB)；僅 GitHub 版內建 GitHub 自動檢查更新，Play 版完全隔離。

### 檔案校驗 (SHA-256)
- `DX-Car-Launcher-v1.6.4.apk`: `F947939D031C60CAE240A794E8646DF6880B11D32434E501BAF631686AF5EE92`

## [v1.6.3](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.6.3) · 2026-11-24

### DX-Car Launcher v1.6.3（修復按 Dock 首頁鍵導致第二介面 YT 重整）

### ✨ 本版修復重點
- **修復第二介面 YouTube 按 Dock 首頁會重整的問題 (`DxCarMainScreen`)**：
  - 首頁雙頁舞台改為常駐掛載架構，開啟 App 選單、設定頁或返回首頁時不再卸載／重建 `EmbeddedYoutubePlayerCard`（與 `MapView`），確保 YouTube 播放進度與影片頁面不重整、背景聲音不中斷。

### 🔐 APK 校驗資訊
- 檔名：`DX-Car-Launcher-v1.6.3.apk`
- 大小：`90,853,432 bytes`
- SHA-256：`AACF76D9FAB57D35431D42E50E34CC306DCAAEC1AC7F947BC662CA5A31C59061`

## [v1.6.2](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.6.2) · 2026-11-24

### DX-Car Launcher v1.6.2（修復下載全台灣閃退 ＋ 第二介面 YT 右半邊全螢幕手勢／方向盤控／背景播音）

### ✨ 本版修復與新增（先以 GitHub Direct 版為主）
- **修復「下載全台灣」離線地圖閃退**：
  - 修正 MapLibre 多區批次佇列於完成回呼重入與跨執行緒呼叫 `OfflineManager` 導致的閃退問題（加入主執行緒排程、`AtomicBoolean` 單次完成鎖與清除 Observer 防護，全台灣 7 區批次縮放上限最佳化為 `13.0`）。
- **第二介面 YT 上滑進入「右半邊全螢幕」／下滑退出**：
  - 播放影片時在右側 YT 中央區域 **手指往上滑**，即隱藏標題欄並展開為「右半邊全螢幕」（左側 1:1 地圖比例完全不動）。
  - 全螢幕狀態下 **手指往下滑**，即可退出右半邊全螢幕。
- **方向盤媒體鍵可控制第二介面 YT 播放／暫停**：
  - 內建 `MediaSession` 與按鍵雙重橋接，方向盤播放／暫停／上／下一首皆可直接控制第二介面 YouTube。
- **第二介面 YT 支援背景播放聲音**：
  - 滑回第一介面或切換至 Google 地圖等其他 App 時，YouTube 聲音繼續背景播放不中斷。

### 🔐 APK 校驗資訊
- 檔名：`DX-Car-Launcher-v1.6.2.apk`
- 大小：`90,853,432 bytes`
- SHA-256：`25D143F3CE00CC00839AC570369832E8383F46D0F84CB8C3B28386DD73297024`

## [v1.6.1](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.6.1) · 2026-11-24

### DX-Car Launcher v1.6.1 更新重點 (`versionCode = 20`)

### 🔄 雙版本架構：完整保留 GitHub 自動更新（`direct`）＆ Google Play 合規（`play`）
- **GitHub 發行版 (`direct` APK)**：完整恢復 App 內自動檢測與背景下載安裝 GitHub Releases 新版 APK（含 `REQUEST_INSTALL_PACKAGES` 權限、設定頁開關、首頁底部下載進度橫幅與手機端檢查更新按鈕）。
- **Google Play 發行版 (`play` AAB)**：自動剝除 `REQUEST_INSTALL_PACKAGES` 與 APK 自更新元件以符合 Google Play 政策規範，並保留 GitHub 開源主頁連結、七天全功能試用＋NT$500 一次買斷與來電接聽掛斷／無障礙輔助功能。

---
- **GitHub APK (`direct`)**：`DX-Car-Launcher-v1.6.1.apk`（`SHA-256: A851C9F8720C7D1156395BA4C50EBFF4DD3D9A6588A84867951112B8B4B62783`）
- **Google Play AAB (`play`)**：`DX-Car-Launcher-v1.6.1-play.aab`（`SHA-256: 05271FAC425EB6D30D2B95C3660AE0FAC35E31393E66F5B948344D2D68BA7266`）

## [v1.6.0](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.6.0) · 2026-11-24

### DX-Car Launcher v1.6.0 更新重點 (`versionCode = 19`)

### 🛠️ 實車問題修復與操作手感恢復
- **取消藍牙自動關閉 Wi-Fi**：移除連上藍牙後自動關閉／重開系統 Wi-Fi 的機制，維持車機系統原生 Wi-Fi 連線穩定。
- **修復第二介面溢出左側 Dock 並取消無限迴圈**：改為有限雙頁切換（`1/2 ↔ 2/2`）並加入嚴格邊界裁切，徹底解決第二介面內嵌 YouTube WebView 殘留遮擋左側 Dock 的問題。
- **恢復第一介面左右副卡片點擊 1.5 秒向內交換特效**：點擊副卡片任意區域（或 `⇄` 按鈕）即可穩定觸發 `1500ms` 3D 透視卡片向內交錯互換動畫。

### 📱 Google Play 架構精簡與授權機制
- **方案僅保留「方案 A」**：移除方案 B / C / D 選項，專注方案 A 多圖層、即時路況與離線地圖體驗。
- **移除 App 內自動更新（保留 GitHub 主頁連結）**：符合 Google Play 政策規範（移除 `REQUEST_INSTALL_PACKAGES`），保留設定頁 GitHub 開源主頁連結與來電接聽掛斷／無障礙輔助服務。
- **七天全功能試用 ＋ NT$500 一次買斷**：整合 Google Play Billing (`dxcar_pro_lifetime`)，提供完整 7 天免費試用與單次買斷永久解鎖。

---
- **APK 檔案**：`DX-Car-Launcher-v1.6.0.apk`（`SHA-256: 3EA97B2B880CA1EC3C9538B750579721C4B205522212226CD7A354473ADB18F9`）
- **Play AAB 產出**：`DX-Car-Launcher-v1.6.0-play.aab`（`SHA-256: CA6DCE9B4DBA63CD39746C667579928D84026DDD2DE5C3B72B4B8AEC763472ED`）

## [v1.5.5](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.5.5) · 2026-11-24

### DX-Car Launcher v1.5.5 更新重點 (`versionCode = 18`)

### 🌐 新增四語系 UI（繁體中文 / 简体中文 / English / 日本語）即時無縫切換
- **四語系核心引擎 (`DxCarI18n` + `LocalAppLanguage` + `AppLanguage`)**：
  - 支援 **跟隨系統（自動依系統 Locale 匹配）／繁體中文／简体中文／English／日本語**。
  - 點選切換後透過 Compose `LocalAppLanguage` **即時套用至全介面，無需重新啟動 App**！
- **車機設定頁 & 手機同步端雙向支援**：
  - 車機「設定」最上方新增 **「🌐 介面語言 / UI Language」** 卡片；手機同步端頂部同步提供快速語言切換列。
  - 涵蓋首頁方案說明、地圖圖層與搜尋欄、媒體控制器、App 選單分類、權限與 60fps、藍牙連入 Wi-Fi 重啟、更新與通知回覆橫幅。
- **TTS 語音朗讀、語音輸入、日期格式與系統服務標籤聯動**：
  - 切換語系同步更新 TTS 朗讀語音（`zh-TW / zh-CN / en-US / ja-JP`）、語音辨識語言、狀態欄日期格式與 Nominatim 尋址語系，並補齊 `values-zh-rCN`、`values-en`、`values-ja` 系統服務名稱資源。

---
- **APK 檔案**：`DX-Car-Launcher-v1.5.5.apk`（固定金鑰簽章，支援直接覆蓋升級與車機／手機內建自動更新）
- **SHA-256**：`ABEC6068C0BD68FDB9A7A8DC3A516852AFFF1B557AC2157F79043EBAA103D018`

## [v1.5.4](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.5.4) · 2026-11-24

### DX-Car Launcher v1.5.4 更新重點 (`versionCode = 17`)

### 📶 偵測到手機連上藍牙，自動強制關閉再開啟系統 Wi-Fi（秒連個人熱點）
- **四階段全車機相容 Wi-Fi 強制重啟引擎 (`WifiHotspotFastRestarter`)**：
  1. **原生直控**：支援 Android 9 與客製車機盒 ROM 直接執行 `WifiManager.setWifiEnabled(false -> true)` 並立即觸發全頻掃描與自動連入。
  2. **車機系統／Root 指令**：支援 `cmd wifi set-wifi-enabled` / `svc wifi` 重啟系統 Wi-Fi。
  3. **Android 10～15 無障礙全自動面板切換**：針對封鎖一般 App 切換 Wi-Fi 的 Android 10+ 未 Root 車機盒，自動喚出 `Settings.Panel.ACTION_WIFI` 並由無障礙服務點擊 Wi-Fi 主開關 **關閉 → 等待重置 → 重新開啟 → 自動返回關閉面板**，徹底重置 Android 背景 Wi-Fi 掃描退避計時器，加快連入手機個人熱點！
  4. **主動重掃描重連備援**：搭配 `disconnect()` + `startScan()` + `reconnect()` + `reassociate()` 確保第一時間鎖定熱點；若觸發當下 Wi-Fi 原為關閉狀態，亦會直接自動開啟。
- **全通道藍牙連入即時偵測與保護機制**：
  - 同步監聽 `ACTION_ACL_CONNECTED`（自動排除滑鼠／鍵盤等非手機周邊）、車機藍牙免持 `headsetclient` 連線轉態與冷啟動藍牙已連狀態，內建 28 秒防抖避免重複觸發。
  - **嚴格安全邊界**：僅於車機／平板啟動器模式運作（絕不影響手機同步端本身 Wi-Fi），並全程以 `try / finally` 保證 Wi-Fi 必恢復開啟。
- **車機設定開關與一鍵測試**：
  - 於「設定 → 手機連線與訊息同步」新增預設開啟之 **「偵測到手機連上藍牙時，強制關閉再開啟 Wi-Fi（加速連入熱點）」** 開關與 **「📶 測試重啟 Wi-Fi 連熱點」** 手動測試鈕。

---
- **APK 檔案**：`DX-Car-Launcher-v1.5.4.apk`（固定金鑰簽章，支援直接覆蓋升級與車機／手機內建自動更新）
- **SHA-256**：`FD122DE29DA1C18D7CA0F8ECE428DA94E3EA26F7AAE110A4759C7815AE8B5AC5`

## [v1.5.3](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.5.3) · 2026-11-24

### DX-Car Launcher v1.5.3 更新重點

### 1. 方案 A 地圖「✨ Gemini 語音導航」改走啟動器自家內建地圖導航
- 點擊方案 A 地圖上的 **「✨ Gemini 語音導航」**（以及 Dock 語音鈕、地圖頂端搜尋框、回家／公司），現在會 **100% 直接在啟動器自己的方案 A 內建地圖上搜尋目的地、繪製雙層導航藍線、標記目的地紅點、跟車 3D 視角並顯示頂部繁中轉彎語音提示橫幅**，不再跳出至外部 Google 地圖！
- 升級繁中雙尋址引擎（Nominatim `zh-TW` 本地＋全國優先 ＆ Photon 備援，並支援選填 Gemini API Key 雲端經緯度直連）搭配 OSRM 路線引擎與中文 TTS 播報。

### 2. 新增「第二介面（1:1 左方案 A 地圖 ＋ 右內嵌可播影片 YouTube）」＆ 中線無限迴圈滑動切換
- **第一介面 (`1/2`)**：維持原本主／副分割首頁（地圖 ＋ 當地天氣／大封面媒體／6 格捷徑與 1.5 秒卡片向內交換動畫）。
- **第二介面 (`2/2`)**：全新 **`1:1` 等比例雙視窗**，左側 `50%` 為方案 A 內建即時導航地圖，右側 `50%` 為 **內嵌可直接播放影片的 YouTube 視窗**（附上一頁／首頁／重整迷你列，並將影片播放嚴格鎖定在右側 `50%` 卡片內，**不會跳成全螢幕遮蓋左側地圖**）。
- **滑動中間分隔線向右無限迴圈切換**：直接按住兩個視窗**中間的線（握把）往右滑動**（亦支援往左滑），即可流暢在 `第一介面 → 第二介面 → 第一介面 → …` 之間**無限迴圈**切換！

### 3. 恢復 App 清單內 YouTube 原廠預設圖示與開啟方式
- 移除啟動器 App 清單內原本限定的自訂紅色「YouTube 全螢幕」圖示，完全維持車機已安裝 YouTube App 的**原廠預設圖示、名稱與原生預設啟動方式**。

---
- **版本資訊**：`versionName = 1.5.3` / `versionCode = 16`（固定金鑰簽章，車機與手機可直接覆蓋升級）
- **APK SHA-256**：`D44CFAA95182DB43F5D098B15D445DDC9FBA234B35305FE0D6AF54EDA396E362`

## [v1.5.2](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.5.2) · 2026-11-24

### DX-Car Launcher v1.5.2 更新重點

### 1. 手機端可攔截通知清單：自由勾選 ＋ 預設自動幫您打勾
- 預設改為 **可勾選清單模式** 並自動幫您打勾所有常用通訊與簡訊 App（`LINE`、`Messenger`、`WhatsApp`、`Telegram`、`Google 簡訊`、`三星簡訊`、`系統簡訊`、`vivo 簡訊`、`WeChat`、`Instagram`、`Threads`、`Discord`、`Gmail`），同時過濾相機算圖與相簿備份背景通知。
- 新增 **「勾選更多手機 App」** 視窗（支援關鍵字搜尋 ＋ 真實圖示 Checkbox），手機上任何已安裝 App 皆可自由勾選推送！

### 2. 手機全螢幕純黑 OLED 觸控板：支援多指操控傳送到車機
- **單指**：移動車機游標、輕點確定（清脆馬達震動）、長按＝車機長按。
- **雙指**：**捏合／張開**＝車機地圖／畫面縮放、**雙指同向上／下滑**＝車機 Google 地圖進入／退出 3D 建築俯瞰、**雙指左右滑**＝雙指平移、**雙指輕點**＝車機返回。
- **三指**：**三指上滑**＝車機多工視窗、**三指下滑**＝返回車機首頁、**三指左右滑**＝切換首頁地圖↔媒體分欄。

### 3. 離線地圖：依據「所在區域」或「所在國家」一鍵全下載
- 自動依車機 GPS 定位辨識 **目前所在區域**（如北北基桃／竹苗／中彰投／雲嘉南／高屏／宜花東／澎金馬）與 **目前所在國家**（如台灣全境 7 區、港澳、日本、韓國或全球廣域）。
- 提供 **「📍 下載所在區域」** 與 **「🌏 全下載所在國家」** 一鍵批次佇列下載，並完整展開所有分區按鈕（圖磚快取上限提升至 `250,000` 張）。

### 4. 車機通知提示：改放左上角 ＋ 字體放大 2X ＋ 左右觸控滑掉
- 首頁與全螢幕懸浮通知統一顯示於 **左上角**（自動避開左側／上方 Dock），寄件人放大至 **`32sp`**、訊息內容 **`28sp`**，手指直接 **往左或往右滑動** 即可快速滑掉關閉！

### 5. 常駐顯示 60fps / 60Hz 開關與可用性提示 ＋ 1.5 秒隱藏 Dock
- 設定主頁與權限頁同步常駐顯示 **「60fps / 60Hz 高流暢度顯示模式」** 開關；即使車機盒未開放原生 60Hz 介面，仍保留開關並即時顯示目前系統實測 Hz 與支援狀態提示。
- 常駐懸浮 Dock 自動隱藏時間改為預設 **`1.5 秒`**（`1500ms`）。

### 6. 讀取／匯入原車啟動器已建立分屏 ＋ 修復 Android 13 分屏引擎
- 分屏設定新增 **「掃描原車已建立分屏」** 與 **「挑選原車系統分屏捷徑」**（支援讀取 `LauncherProvider`、`LauncherApps` 已釘選 App Pair、`Settings` 分屏鍵值與系統 `ACTION_CREATE_SHORTCUT` 捷徑，若原車桌面封閉私有沙盒亦會明確提示）。
- 補齊無障礙 `flagIncludeNotImportantViews` 與跨視窗節點搜尋，並修正 Android 12L/13+ `StageCoordinator` 分屏相容性。

### 7. 啟動器按鈕支援「✨ Gemini 語音輸入導航」
- 於 **常駐／首頁 Dock 導覽列** 與 **首頁地圖卡** 新增 **「🎙️✨ Gemini 語音導航」** 按鈕，支援語音輸入直通 **Google Gemini 助理 App**，或透過語音辨識＋Gemini 語意理解（免 Key 智慧解析 ＋ 選填 Gemini API Key `gemini-2.5-flash` 雲端解析）自動播報並啟動 Google 地圖導航！

---
- **版本資訊**：`versionName = 1.5.2` / `versionCode = 15`（固定金鑰簽章，車機與手機可直接覆蓋升級）
- **APK SHA-256**：`ECB6517462045BFB0023BC7223A889F2A209DDBAE5136AAC80ED38E0585C7439`

## [v1.5.1](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.5.1) · 2026-11-24

### DX-Car Launcher v1.5.1 更新重點

### 1. 手機端全螢幕 OLED 純黑防鎖屏車機滑鼠觸控板 ＋ 清脆震動回饋
- **執行按鈕進入全螢幕觸控介面**：移除原本偏小的內嵌觸控框，改為顯眼的 **「啟動全螢幕滑鼠觸控板（OLED 純黑 · 防鎖屏）」** 執行按鈕。
- **100% 純黑 `#000000` OLED 省電無眩光介面**：展開後佔滿全螢幕（~88% 超大觸控滑動區 ＋ 右側專屬上下捲動條 ＋ 底部實體化「確定點擊／返回／首頁／車機靈敏度」大按鍵 ＋ 頂部移速倍率微調與關閉鈕），夜間行車不刺眼且大幅降低 OLED 功耗。
- **全程防止螢幕鎖定休眠**：全螢幕觸控板開啟期間自動啟用 `FLAG_KEEP_SCREEN_ON` 與沉浸隱藏系統列，手機不會自動變暗或鎖屏；點擊「關閉」或返回鍵離開後立即恢復正常休眠機制。
- **點擊確定清脆馬達震動回饋**：搭配 `VIBRATE` 權限與 `USAGE_HARDWARE_FEEDBACK` 震動回饋，每次輕點確定、點擊底部確定鍵、長按或捲動步進時，手機皆會發出乾脆清晰的實體震動感。

### 2. 車機首頁啟動器：地圖 ↔ 媒體「卡片向內交換」1.5 秒特效動畫
- **1.5 秒（`1500ms`）向內收攏立體互換動畫**：點擊副畫面、`⇄` 互換鈕或下拉快捷鍵互換時，地圖與媒體兩張卡片會同步向畫面中央軸線內縮收攏、搭配 3D 透視向內微傾角與前後景深縮放交錯互換，歷時 **1.5 秒** 流暢展開就位。
- **雙卡片常駐零黑屏**：互換全程保持 `MapView` 常駐掛載不斷開，地圖圖磚與導航路線零閃爍、不重載。

---
- **版本資訊**：`versionName = 1.5.1` / `versionCode = 14`（固定金鑰簽章，車機與手機可直接透過內建更新或下載 APK 覆蓋升級）
- **APK SHA-256**：`D6389B83C6AE11DF69DB404F66B4A8996B69EBC37372B782A6D75FFF6D621636`

## [v1.5.0](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.5.0) · 2026-11-24

### DX-Car Launcher v1.5.0 更新重點

### 1. 手機 ↔ 車機連線秒斷與推播修復
- **消除主執行緒斷線迴圈**：改用獨立 `Dispatchers.IO` 非阻塞傳送佇列，修復點擊測試通知或系統通知到達時觸發 `NetworkOnMainThreadException` 導致 Wi-Fi 熱點通道反覆斷開的問題。
- **雙向熱點閘道直連 ＋ 藍牙免持偵測**：新增車機主動連手機 DHCP 閘道 (`:47683`) 與手機探索車機 (`:47681`) 雙向備援，只要手機連上車機藍牙通話或開熱點即自動穩定連通，並自動過濾 `Android Auto` 常駐狀態通知。

### 2. 手機專屬新功能：操控車機滑鼠觸控板
- 手機端新增 **「車機遠端滑鼠觸控板」**（支援滑動車機游標、左鍵點擊、長按、上下捲動、返回、首頁）。
- 內建 **「開啟車機系統『滑鼠靈敏度』設定」** 按鈕：在手機點擊後，車機螢幕立即跳出系統指標速度設定畫面。

### 3. AOSP 原生可拖動分屏、App 資料夾與卸載確認
- **AOSP 原生可拖動分屏引擎**：支援 `SPLIT_SCREEN_PRIMARY/SECONDARY` 直啟、前景視窗焦點驗證 `GLOBAL_ACTION_TOGGLE_SPLIT_SCREEN` 與 Android 12L/13+ `WMShell` 多工分屏節點自動點擊。
- **App 卸載修復與二次確認**：補齊 `REQUEST_DELETE_PACKAGES` 權限，往上拖曳至頂部移除放開時必先彈出確認對話框。
- **長按互疊建立資料夾**：將 App 長按拖曳重疊至另一 App 自動判定預設分類名稱並詢問命名，支援資料夾展開、改名與移出。

### 4. 媒體記憶續播、放大封面與當地天氣整合
- 自動記憶上一個使用的音樂 App 與曲目，冷啟動可直接點 `▶` 喚醒繼續播放；正方形專輯封面進一步放大。
- 媒體控制器上方（同一小工具內）整合 **當地天氣列**：優先讀取本機 Google App 天氣通知，並附 GPS 即時氣象自動備援。

### 5. 常駐 Dock 升級、3D 類滑鼠指標與方案 A 離線地圖
- **Dock 擺放與跨桌面常駐**：支援預設跟隨左／右駕側邊、**放置於上方（橫向）** 與懸浮於其他啟動器上（手機端自動停用），附關閉原車 Dock／懸浮球提醒與前往車機盒設定按鈕；點擊左上 Wi-Fi 展開下拉快捷鍵。
- **3D 俯瞰類滑鼠指標**：點擊 Dock `3D` 圖示出現跟隨手指指標，一般滑動為單指觸控（帶光軌特效），**長壓原處滿 2 秒不放**可左滑縮小、右滑放大、上下滑切換 3D 俯瞰，放開即復歸類滑鼠指標。
- **方案 A 離線地圖與設定改版**：移除多指手勢頁與方案 B；方案 A 新增分區離線地圖下載與 `7 / 15 / 30 天` 自動更新提醒；手機／平板／車機設定最上方統一集中為「權限需求」小按鈕（內含 **60fps 原廠設定開關**）、寬螢幕雙欄分類與特大字體「教學」按鈕。

---
**APK SHA-256**: `1E1583FAAD614360BCF29256DE3963BDC3D515CACFA6E807435C231272FAC216`

## [v1.4.4](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.4.4) · 2026-11-23

### DX-Car Launcher v1.4.4（摺疊機內螢幕預設手機介面 ＋ 切換開關）

### ✨ 本版更新內容
- **摺疊機體驗最佳化 (`DeviceFormFactor`)**：
  - 無論是在摺疊機外屏或 **內螢幕展開** 狀態下開啟，只要未設為系統預設桌面，皆預設自動進入 **「DX-Car 手機通知同步端」**。
  - 當內螢幕展開時（`>= 580dp` 或摺疊內屏比例），右上角自動顯示 **「切換車機模式」** 按鈕，隨時可一鍵切換體驗車機啟動器介面（車機介面設定頁亦提供「切換手機同步端模式」切回）。

### 🔐 APK 校驗資訊
- 檔名：`DX-Car-Launcher-v1.4.4.apk`
- 大小：`88,531,919 bytes`
- SHA-256：`EED61355E41C07AA2870E1E9CFA5EE774D71CCDC06F4C25F49B35E76DD97A090`

## [v1.4.3](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.4.3) · 2026-11-23

### DX-Car Launcher v1.4.3（手機更新介面＋進度條、頁面切換動畫、模擬雙指 3D 俯仰）

### ✨ 本版更新內容
- **手機端介面補齊更新按鈕與下載進度條**：
  - 手機端底部新增「App 版本與 GitHub 更新」卡片，支援手動點擊「檢查更新」、「下載更新／立即安裝」。
  - 雙端更新器補齊完整下載進度條與 MB／百分比顯示（若伺服器未回傳總大小也會自動顯示動態進度條）。
- **主介面左右畫面交替動畫特效**：
  - 點擊副畫面卡片、右上角 `⇄` 或三指左右滑互換時，加入滑移＋縮放＋淡入淡出轉場動畫。
- **單指車機模擬雙指 3D 俯仰手勢（Google 地圖顯示 3D 建築）**：
  - 透過 `DxCarAccessibilityService` (`GestureDescription`) 注入真實雙指平行上下滑手勢。
  - 懸浮常駐 Dock 新增 `🧊`（3D 視角）按鈕：**點一下**模擬雙指上滑進入 3D 建築立體視角、**長按**模擬雙指下滑回 2D；設定頁內亦已補齊完整操作教學。

### 🔐 APK 校驗資訊
- 檔名：`DX-Car-Launcher-v1.4.3.apk`
- 大小：`88,531,919 bytes`
- SHA-256：`323DCF6DAB9082C592D9C4F719D6AAB5BC4FC3597681D8C75EA7D8791D2A67EB`

## [v1.4.2](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.4.2) · 2026-11-23

### DX-Car Launcher v1.4.2（手機省電藍牙觸發 ＋ 雙端內建設定教學）

### ✨ 本版更新內容
- **手機端省電藍牙事件觸發機制**：
  - 修正手機端在平時未連接車機時持續嘗試藍牙 SPP 連線與熱點掃描造成的耗電問題。
  - 現在手機未連上車機藍牙（且未開熱點）時會自動進入 **待機省電模式（不搜尋藍牙、不駐留耗電）**；當 **手機連上車機藍牙 (`ACTION_ACL_CONNECTED`)** 時自動觸發喚醒同步，下車斷線即自動休眠！
  - 手機畫面「立即搜尋重連」按鈕仍保留單次 15 秒手動測試觸發。
- **App 內建配對與抓通知教學卡片**：
  - **車機端**：於「啟動器設定 → 來電與訊息顯示」下方加入「手機與車機抓通知快速設定提醒」。
  - **手機端**：一進入手機通知同步端頂部即顯示「配對與抓通知設定步驟（步驟 1～4）」提醒卡片（含 Android 13+ 受限制設定解鎖引導，完成連線後可收合）。

### 🔐 APK 校驗資訊
- 檔名：`DX-Car-Launcher-v1.4.2.apk`
- 大小：`88,499,155 bytes`
- SHA-256：`041CE4B5A487AC92E260C264605356FD718C06FC686B90585FAC91D9C5C2EC71`

## [v1.4.1](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.4.1) · 2026-11-23

### DX-Car Launcher v1.4.1 實車體驗修復與升級版

### 1. 手機版自動判斷 ＋ 修復按鈕被擠出畫面與通知收不到問題
- **手機／平板智慧判斷**：直板手機與折疊機外屏（非預設桌面）初次開啟直接自動進入「手機通知同步端」，並隱藏切換車機鈕，只保留手機用得到的設定；平板／折疊機展開寬螢幕才開放雙模式切換。同時修復設定頁頂部標題欄擠掉按鈕的排版問題。
- **徹底修復通知傳送（藍牙 SPP ＋ Wi-Fi 熱點雙通道）**：
  - `BluetoothCompanionService` 升級為 **藍牙 Secure/Insecure RFCOMM ＋ Wi-Fi 熱點區網自動發現 TCP (Port 47681)** 雙通道並發連線，即使車機藍牙通道被佔用，只要車機連著手機熱點即可 0.3 秒自動打通雙向通知、來電與快速回覆！
  - 手機端新增返回頁面自動重整權限、通知監聽服務綁定狀態燈、Android 13/14+「允許受限制的設定」一鍵跳轉引導、各廠牌原生簡訊包名支援，以及「同步手機所有 App 通知」總開關。

### 2. 啟動器媒體卡片改版：放大專輯封面優先 ＋ 音樂點讚／收藏鈕
- **大專輯封面置頂優先**：放大正方形高清專輯封面佔據視覺中心（最高可達 `180–230dp`），歌名與歌手整齊排於封面正下方。
- **點讚／紅心收藏按鈕 (`♡/♥`)**：整合系統 `CustomAction`、音樂通知列紅心掃描（支援網易雲音樂等）與 `Rating` API，支援 Spotify、YT Music、KKBOX、Apple Music、網易雲音樂與 VLC。

### 3. 拉開方案 A/B 差異、修復方案 C 分割與 App 選單「分屏設定」
- **方案 A vs 方案 B 視覺與操作分離**：方案 A 地圖頂部直接呈現 4 圖層快速切換膠囊；方案 B 改為綠色「首頁內建導航搜尋」條與路線規劃。
- **方案 C 雙畫面升級**：啟動左側 70% 導航 App 時可同步於螢幕右側 30% 顯示懸浮純音樂控盤（支援縮小或一鍵回首頁），保證所有車機都能實現左導航＋右純音樂雙畫面體驗。
- **重構 App 選單第一個「分屏設定」**：響應式排版不截斷、新增分類篩選與「測試分屏」按鈕，預設使用扣除 Dock 邊距之 `FREEFORM_EXACT_RATIO` 雙視窗引擎，並顯示車機 Freeform 狀態與開發者選項快捷引導。

### 4. 驗證與校驗資訊
- 單元測試：13 項測試案例全數通過（`CommsProtocolTest` 2、`CoolwalkLayoutEngineTest` 8、`DayNightEngineTest` 3）
- 檔名：`DX-Car-Launcher-v1.4.1.apk`
- SHA-256：`1AACC320A5A653E18300E257BBADDD1D96272BF11BCF809B6E47B6B6344A8D6C`

## [v1.4.0](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.4.0) · 2026-11-23

### DX-Car Launcher v1.4.0 實驗場測試版發佈

### 1. 首頁 70% / 30% 比例與方案 A / B / C / D（保留）切換開關
- 首頁預設分割比例從 `63%` 提升至 **`70% / 30%`**（設定可微調 `55%–75%`）。
- **設定頁最上方** 新增「首頁方案實驗切換」：
  - **方案 A（多圖層＋即時路況開關）**：內建免 API Key 圖層切換面板（Google 繁中地圖 / Google 衛星混合 / OpenFreeMap 3D 向量 / 深色極簡向量，已移除浮水印 CartoDB）與獨立路況圖層開關。
  - **方案 B（方案 A ＋ 免 Key 內建導航試做）**：整合 Photon 繁中地點搜尋與 OSRM 路線規劃，直接於首頁 70% 地圖繪製藍線導航、顯示剩餘距離／ETA 與中文 TTS 轉彎語音提示。
  - **方案 C（指定導航 App ＋ 純粹音樂封面控制）**：左側指定任意真實導航 App（Google 地圖／導航王／Papago 等，呈現真實 App 圖示與名稱），支援 70% Freeform 貼合／原生分割並排／全螢幕啟動；右側專注放大靜態專輯封面與自動偵測當前播放軟體（YouTube／YT Music／KKBOX／Apple Music／網易雲／Spotify／VLC 等）真實 App 圖示。
  - **方案 D（保留）**：預留 Root (`su`) 特權模式，待車機 Root 權限取得後接續實作。

### 2. 媒體控制器整合下方 6 格快捷 App
- 右側下方 6 格客製捷徑直接整合至媒體控制器底部（寬度自動適配 1×6 或 2×3 排版），設定頁可一鍵選擇「顯示／隱藏 6 格捷徑」，隱藏時右側全部空間留給高清專輯封面與音樂操控。

### 3. Dock 狀態列、返回／2.5 秒多工複合鍵與邊緣拉條升級
- **時鐘預設 12 小時制（單行含 AM/PM，如 `8:20 PM`）**，設定頁可改回 24 小時制；通知圖示移至時間與 Wi-Fi 圖示之間。
- **九宮格上方返回／多工複合按鈕**：點一下觸發系統返回；長按 2.5 秒（含圓形蓄力進度圈動畫與震動回饋）進入系統多工，同步支援於首頁 Dock 與全螢幕懸浮 Dock。
- **加厚可調邊緣拉條**：全螢幕收起 Dock 的邊緣拉條預設加厚為 `26dp`（設定滑桿可調 `16–48dp` 厚度與 `5%–95%` 位置偏移），並支援長按拉條沿邊緣拖曳挪動位置。

### 4. APK 校驗資訊
- 檔名：`DX-Car-Launcher-v1.4.0.apk`
- SHA-256：`FA7FB3D6E0ABD6E8ED9D97FD8D35E7DDEDF601A6CB763A83DC3DB1994F5E3347`

## [v1.3.1](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.3.1) · 2026-11-23

### DX-Car Launcher v1.3.1（全面品牌與內部結構更名版）

### ✨ 本版更新內容
- **全面更名為 `DX-Car Launcher`**：
  - App 顯示名稱、設定頁標題、手機同步端、無障礙服務與通知監聽服務名稱全面更名為 **`DX-Car Launcher`**。
  - 專案本機資料夾更名為 `DX-Car Launcher`，GitHub 儲存庫更名為 **`dx9901mk5/DX-Car-Launcher`**（自動更新檢查與開源連結同步切換）。
  - 內部結構完整重構：Android 包名改為 `com.dxcar.launcher`，核心類別與資源全面重構為 `DxCarApp`、`DxCarAccessibilityService`、`DxCarTheme`、`DxCarMainScreen`、`DxCarAnimations`、`Theme.DxCarLauncher`、`DxCarBluetoothBridge` 與 `dxcar_launcher_prefs`。
- 完整承襲 `v1.3.0` 所有功能：
  - 全螢幕第三方 App（Google 地圖／YouTube／導航王）自動收合為 `15dp` 微透明邊緣拉條（支援輕點／內滑展開、自動收回秒數與暫時釘選 `📌`）＋ 選配實驗性 Freeform 避讓啟動。
  - 100% 真實 Google 地圖 2x HD 繁中路況圖磚 ＋ TextureView GPU 保色深海藍夜間模式。
  - 多比例分屏捷徑製作器、長按向上拖曳移除、6 格客製捷徑槽、左／右駕鏡像切換與手機藍牙 SPP 來電／訊息同步。

### ⚠️ 安裝提醒
- 由於本版將 Android 內部包名由 `com.cooldrive.launcher` 正式更名為 `com.dxcar.launcher`，首次安裝會與舊版並存；安裝並將 **DX-Car Launcher** 設為預設啟動器後，即可直接移除舊版 `CoolDrive 車機啟動器`。日後所有新版皆支援直接覆蓋 OTA 自動更新！

### 🔐 APK 校驗資訊
- 檔名：`DX-Car-Launcher-v1.3.1.apk`
- 大小：`88,171,471 bytes`
- SHA-256：`DE8B9B120820380CC9DF3A77817B0361ABE12F5D3E1D9AC5EAEB64541A962D4F`

## [v1.3.0](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.3.0) · 2026-11-23

### 🚗 CoolDrive 車機啟動器 v1.3.0（自動收合極細拉條、Freeform 避讓選配 ＋ 真實 Google 高畫質保色夜間地圖）

- **✨ 方案 1（預設啟用）：全螢幕 App 常駐 Dock 自動收合為 `15dp` 極細邊緣拉條**：
  - 進入 **Google 地圖、YouTube、導航王** 等全螢幕 App 時，常駐 Dock 自動縮成螢幕最邊緣極細微透明拉條，徹底不遮擋 Google 地圖左下角「開始」按鈕、導航王介面與 YT 影片。
  - **從邊緣往內一滑或輕點** 立刻展開完整 AA Dock；支援自訂展開後自動收回秒數（`3秒 / 4秒 / 7秒 / 手動收回`），並提供一鍵暫時釘選圖釘 (`📌`)。
- **🧪 方案 2（設定頁選配開關）：實驗性 Freeform 避讓 Dock 啟動**：
  - 於設定頁新增獨立開關，開啟後從 CoolDrive 啟動 App 會自動計算避開 Dock 寬度的視窗座標以 Freeform 開啟，可於實車測試各 App 相容性。
- **🗺️ 首頁地圖升級 100% 真實 Google 地圖 HD 繁中路況圖磚 ＋ GPU 保色夜間模式**：
  - 徹底移除原本夜間底圖的中英混雜第三方圖磚，白天與夜晚皆直接呈現 **Google 地圖官方 2x 高畫質繁中圖磚**（完整顯示台灣地標、店家、捷運站與紅黃綠即時路況）。
  - 夜間模式改以 GPU `TextureView` 保色色相矩陣轉換成 **Google Maps 原生深藍夜色風格**（綠地維持深綠、水域深藍、即時路況紅黃綠原色保留）。

**SHA-256**：`C70239B7C1E8E530CEC1658189BF9F5124B405C408604A7E20B19B1089442160`

## [v1.2.1](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.2.1) · 2026-11-23

### 🔧 CoolDrive 車機啟動器 v1.2.1（修正 App 選單／Dock 點擊開啟原版 Google 地圖）

- **修正 AI Box 背景虛擬螢幕卡住 Google 地圖問題**：
  - 原廠 AI Box 啟動器會把 Google 地圖掛在背景 `VirtualDisplay`，先前啟動未指定主螢幕導致地圖留在背景螢幕沒有拉出來。
  - `v1.2.1` 改以確切 `ComponentName` 搭配 `ActivityOptions.setLaunchDisplayId(Display.DEFAULT_DISPLAY)` 與全螢幕視窗模式 (`WINDOWING_MODE_FULLSCREEN`) 強制將原版 Google 地圖拉回主螢幕全螢幕開啟。
- **修正 Dock 點擊 Google 地圖行為**：點 Dock 或 App 選單中的 Google 地圖一律直接開啟原版 Google 地圖 App（如需全螢幕看內建地圖仍可點首頁地圖右下角展開鈕）。
- 包含 `v1.2.0` 完整功能：App 選單「分屏設定」（`3:7~7:3` 多比例捷徑製作）、長按向上拖曳至 `✕ 移除`、大圖示寬鬆排列、設定頁獨立常駐 Dock 與首頁 Dock 雙開關、63% 真實 Google 地圖貼合模式。

**SHA-256**：`2AAC38994343C5C394E119C3D2EB0AF647E90348DD6EA1F84F00EEF9E0F95186`

## [v1.2.0](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.2.0) · 2026-11-23

### 🚗 CoolDrive 車機啟動器 v1.2.0（分屏捷徑製作、長按拖曳移除、大圖示寬鬆排列與 Dock 開關）

- **⊞ App 選單新增「分屏設定」多比例捷徑製作器**：
  - 支援 **`3:7` / `4:6` / `5:5` / `6:4` / `7:3`** 五種分割比例即時動畫預覽，點左右 `＋` 挑選任意兩個 App，儲存後直接生成雙圖示分屏捷徑卡片（例如 `地圖/網易雲音樂`），且同樣可加入首頁右下方 6 格客製化捷徑列！
  - 支援切換「系統原生分割螢幕」與「Freeform 精準比例雙視窗」。
- **🗑️ App 選單支援「長按向上拖曳至 `✕ 移除`」**：
  - 長按分屏捷徑或已安裝 App 並往上拖曳進入頂部紅色 `✕ 移除` 區，放開即可刪除該分屏捷徑或拉起系統解除安裝確認。
- **🔎 App 圖示排列全面放大、間距更寬鬆**：
  - App 選單格寬加大至 `148dp`、圖示放大至 `68dp`、間距放寬至 `20-22dp`（捷徑與分屏挑選視窗同步放大至 `62dp`），行車視線一秒定位絕不擁擠。
- **🎛️ 設定頁獨立「Dock 常駐」與「首頁 Dock」雙開關**：
  - 可獨立開關「全螢幕常駐懸浮 Dock（關閉可避免與 AI Box 原廠左側常駐列重疊）」與「首頁 CoolDrive Dock（關閉時改保留極簡左下／右下九宮格入口）」。
- **🗺️ 真實 Google 地圖本體貼合模式（維持原本 63% 分頁比例）**：
  - 設定頁新增「真實 Google 地圖本體貼合（63%）」模式，自動量測首頁 63% 卡片實際像素座標以 Freeform 啟動真實 Google 地圖 App 本體，同時保留一鍵切回內建即時地圖與原生分割螢幕。

**SHA-256**：`0B92AE84A131CB9AA0A1E9AD0E1078A358C35533A41504FFC419C6DDE155EAF3`

## [v1.1.0](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.1.0) · 2026-11-23

### 🚗 CoolDrive 車機啟動器 v1.1.0（實車體驗全面進化版）

- **✨ 全域點擊彈跳動畫 ＋ App 清單頂底物理回彈**：
  - 全介面按鈕、Dock 圖示、地圖控制、媒體播放鍵、App 圖示皆升級物理彈簧按壓縮放動畫 (`bouncyClickable`)，頁面切換與彈窗全面加入 `AnimatedContent` 轉場動畫。
  - App 選單、捷徑選擇視窗與設定清單滑動到底部或頂部時提供流暢橡皮筋物理回彈效果（跨 Android 9–16 AI Box 一致生效）。
- **🗺️ 真實 Google 地圖原生分割模式 ＋ Freeform 視窗模式**：
  - 地圖卡片右上角新增 **「分割G地圖」** 按鈕（設定頁同步提供），一鍵啟動 Android 原生分割螢幕並排 **真實 Google Maps App ＋ CoolDrive 媒體控制面板**；亦提供 **Freeform 視窗嵌入左側 63%** 選項供支援多視窗的 AI Box 使用。
- **🔵 左上角藍牙連線藍色圖示修正**：
  - 強化 AI Box 藍牙連線偵測（支援 `AudioManager` 藍牙音訊端點、HFP Client / A2DP Sink / AVRCP / PBAP / MAP / GATT 與 `ACL_CONNECTED` 即時追蹤＋定期刷新），連上手機後左上角藍牙圖示自動亮起鮮明藍色與藍光外框。
- **🕘 左側 Dock 改為「最近使用的 App 清單」**：
  - 與原生 Android Auto Coolwalk 一致，自動記錄並即時更新最近開啟／切換的 App，主畫面與全螢幕常駐懸浮 Dock 同步顯示。
- **🧩 右下方新增 6 個客製化 App 捷徑槽（點擊新增、長按移除）**：
  - 點擊任一空槽 **`＋`** 跳出 **App 圖示選擇視窗**（顯示所有已安裝 App 的真實圖示、名稱與分類篩選，附頂底回彈）；點擊已設定圖示立即開啟 App，**長按圖示立即移除**。
- **🚘 新增左駕／右駕切換（預設左駕）**：
  - 設定頁可選擇 **左駕模式（預設）** 或 **右駕模式**，自動同步鏡像常駐 Dock 靠駕駛側、底部九宮格方向與首頁主／副分割左右位置。

**SHA-256**：`5DF7366BF1F146FC33C2146D908FF356380A2A3DB05FB2CB7A7360DD4221B406`

## [v1.0.1](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.0.1) · 2026-11-22

### 🚀 CoolDrive 車機啟動器 v1.0.1 更新重點

- **新增「啟動器切換與預設主畫面設定」（設定頁最上方）**：
  - 自動掃描並列舉車機上所有已安裝的 Home 啟動器（顯示 App 圖示、名稱、包名、系統預設與目前使用狀態），可一鍵 **「立即切換」** 回原廠 AI Box 啟動器或其他第三方啟動器。
  - 新增 **「設 CoolDrive 為系統預設」**（Android 10+ 呼叫系統原生 `RoleManager.ROLE_HOME` 一鍵設為預設主畫面）與 **「變更系統預設啟動器（選擇其他預設）」**，並於每個非預設啟動器旁提供 **「選成預設」** 快速按鈕。
- **新增「恢復啟動器設定為預設值」**：於設定頁底部提供二次點擊確認防誤觸重設功能。
- **OTA 自動更新**：已安裝 v1.0.0 的車機啟動後即可自動偵測並自動下載 v1.0.1 覆蓋安裝。

**SHA-256**：`B3CC5C71528A967486B8C5AFD46A4A5949129D9AC6CBAFFB5083BAEA7E8FC113`

## [v1.0.0](https://github.com/dx9901mk5/DX-Car-Launcher/releases/tag/v1.0.0) · 2026-11-22

### 🚗 CoolDrive 車機啟動器 v1.0.0（專為 Android AI Box 打造）

- **仿 Android Auto (Coolwalk) 首頁分割與點擊互換**：預設 63% / 37% 黃金分割，左側免 Key 即時地圖（Google 繁中即時路況圖磚 / OpenFreeMap 3D 向量雙引擎 + Google Maps Turn-by-Turn 導航橫幅同步），右側全系統媒體控制（YouTube / Spotify / KKBOX），點擊副畫面或三指左右滑即可左右互換。
- **依車機 DPI（Google 模式）自動切換左側／底部常駐 Dock**：支援全螢幕展開 YouTube／Google 地圖時透過懸浮常駐 Dock 保持 AA 體驗，左下角九宮格展開 App 選單並內建設定入口。
- **介面風格與日夜自動切換**：4 套風格預設（Coolwalk 經典 / 純黑 OLED / 流光毛玻璃 / 高對比）+ 5 種強調色，支援自訂時間區間與 GPS 離線日出／日落自動切換。
- **車載多指操作**：雙指左亮度右音量、雙指左右切歌、三指左右互換視窗、三指向下回首頁、三指輕點切日夜、四指捏合隱藏／展開 Dock。
- **AA 狀態列與來電／訊息同步（AI Box ＋ 手機同步端雙模式）**：精準位置顯示時間、Wi-Fi、藍牙（點擊 Wi-Fi／藍牙圖示直達系統設定頁）；同一 APK 裝於手機切換為「手機同步端」即可透過已配對藍牙即時同步 LINE / Messenger / WhatsApp / 簡訊 / 來電，支援繁中 TTS 語音朗讀、一鍵快速回覆與語音回覆。
- **GitHub 自動檢測更新與自動下載**：啟動時自動檢測新版並背景下載 APK 提示一鍵安裝。
