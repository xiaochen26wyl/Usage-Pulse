# Changelog

Language / 語言：[English](#english) | [繁體中文](#繁體中文)

---

## English

All notable changes to Usage-Pulse are documented in this file.

### [4.0.3] - 2027-01-02

#### Changed
- Cursor, Claude Code and Codex quotas are all read on a fixed 2-minute cadence (previously 10 or 15 minutes for Cursor, 5 for Claude Code, 1 for Codex).
- Automatic Claude requests may now be 2 minutes apart instead of 5. This is below the community-observed safe interval for that endpoint, so 429 responses are more likely.

### [4.0.2] - 2026-11-13

#### Changed
- Claude Code quota is read on a fixed 5-minute cadence. When the 5-hour window is used up and the CLI log confirms it, no request is made until the reset time; a reading that shows an exhausted window already past its reset is never reused from the idle-CLI shortcut.

#### Fixed
- `pnpm tauri:dev` now stops the app together with the dev server (and on SIGINT/SIGTERM). Before, a dead dev server left an orphaned app with a blank window, and single-instance made the next launch exit immediately.

### [4.0.1] - 2026-11-08

#### Changed
- The README now states that Cursor and Codex quota reading has not been tested on the Rust build yet, while Claude Code monitoring has. The app itself is unchanged from 4.0.0.

### [4.0.0] - 2026-11-08

#### Added
- Claude request restraint: automatic requests are at least 5 minutes apart, skipped while the Claude Code CLI has written nothing since the last check, and saving a token triggers a single request instead of several.
- A read-only reader for the Claude Code CLI's local session logs (`~/.claude/projects`). It only looks at file times and the tail of changed files, keeps just the quota fields, and is used to confirm that a quota is really used up and to fill in a missing reset time.
- Reset-time stabilization: a reset time that only moves by seconds of server jitter is kept as it was, so the countdown and the reset alarm no longer jump.
- Build guard tests that run the read-only check and the build smoke test against deliberately broken trees.

#### Changed
- The 90-second confirmation of a low or exhausted quota now consults the CLI log first and only asks the API when the log cannot settle it.
- The build, CI and smoke test cover the Tauri build only. Measured on macOS: about 83 MB idle and about 100-130 MB with the panel open.
- README, guide and contributor rules describe the Rust architecture.

#### Removed
- All Electron code, dependencies and build configuration. The one-time cleanup of the legacy Usage-Pulse Keychain item is no longer run, which keeps the read-only directories free of delete code.

### [3.0.0] - 2026-10-25

#### Added
- Usage-Pulse is now built with Tauri (`src-tauri/`) instead of Electron, reusing the same React interface. Releases ship macOS (Apple Silicon and Intel `.dmg`) and Windows (per-user NSIS installer) builds.
- Windows auto-update through a signed `latest.json` on the latest GitHub Release, with a "Check for Updates" item in the tray menu. A `latest.yml` is published as well so existing Electron installs can step over.
- `scripts/bench/mem-bench.mjs`, a macOS memory sampler. Measured at idle: about 110 MB for Tauri against about 135 MB for Electron.
- CI now builds and tests the Rust code on Windows and macOS, and a Windows job installs, launches and uninstalls the real installer.
- Behavior carried over from Electron: quota, credential and update checks run as soon as the machine wakes from sleep instead of waiting out the rest of their interval; the last quota reading is saved and reused after a restart (so the first check after launch can report what changed); a desktop notification appears once per new version; and the tray tooltip again shows the Claude / Codex reset times and when the data was fetched.
- The credential sweep now refreshes an open panel when a login's state changes.

#### Changed
- Windows notifications are sent under the app's own identity instead of showing up as PowerShell.
- Opening a support link no longer flashes a console window on Windows, and the alarm popup no longer appears in the taskbar.
- The menu-bar image loads its fonts on demand instead of reading four system font files at launch, which saved about 98 MB.
- The read-only check (`pnpm check:readonly`) now also covers the Rust code; `history.rs` is the single allowed writer.

#### Removed
- The Electron installers are no longer part of releases (the Electron source stays in the repository). The LINE token and the Claude manual token cannot be migrated from an Electron install and have to be entered again.

### [2.3.0] - 2026-10-23

#### Added
- The macOS menu bar now shows two figures per service: 5-hour and weekly remaining for Claude Code and Codex, and Auto and advanced models for Cursor. The second figure is always yellow and turns red at 5% or less (a spent window shows its reset countdown in red).
- The menu-bar image has its own dark grey background, the same as the panel, with lightly rounded corners.

#### Changed
- Codex's colour is a deeper blue (`#3F87F7`) across the app, LINE messages and the menu bar.
- The panel window is preloaded at launch, so the first open is instant; after being hidden for 1 minute its window is closed to free memory, and it is recreated on the next open.
- The menu-bar image is now drawn in the main process instead of a hidden window, which uses less memory.

#### Fixed
- Menu-bar numbers no longer stay missing after a restart: the startup sequence (first quota check, alarms, credential checks) no longer depends on the tray's ready event arriving after it was listened for.

#### Removed
- The "menu bar value color" setting: the main figure is always white on the new dark background.

### [2.2.0] - 2026-10-18

#### Added
- Codex subscription-expiry alarm with its own switch. It rings one day before the plan ends, and only when the local login data carries a future expiry date.
- Clearing old Codex conversations while Codex is open: a second warning (cancel is the default) must be confirmed first; otherwise nothing is changed.

#### Changed
- The Claude Code subscription alarm now rings only when the API supplies an expiry date; the billing cycle is no longer guessed, and the monthly / annual setting is removed.
- Codex's leftover crash-reporter helper process is no longer mistaken for Codex running.

#### Removed
- The Claude Code "poll by CLI activity" switch.

### [2.1.1] - 2026-10-15

#### Changed
- The 5-hour cooldown alert is removed. A window spent down to 0% is treated as "low", and recovery sends one "quota recovered" notice (desktop + LINE) with no reset time.
- The Codex 5-hour window's alert label now reads as a session instead of a cooldown.

#### Fixed
- A window that briefly drops out of the usage data right after its reset is now judged recovered from the reset time recorded for its low-quota alert, instead of staying stuck.
- One reset now sends one recovered notice, never two.

### [2.1.0] - 2026-10-03

#### Added
- Popup and LINE are now switched per service (Cursor / Claude Code / Codex); settings from older versions carry over unchanged.
- "Clear older than 2 weeks" button on the Claude Code and Codex cards. It only acts after you confirm: pinned Codex conversations are kept, Claude Code files go to the Trash, and Codex refuses to run while the app is open.

#### Changed
- A 5-hour window reset now sends a single "quota recovered" notice (desktop + LINE) instead of one for the low-quota state and another for the cooldown.
- The 5-hour reset alarms (Claude Code and Codex) no longer send LINE messages; the popup and desktop notification are unchanged. Weekly and period-end / renewal alarms still send LINE.
- The status sent when the app quits is now one swipeable LINE message with a card per window, instead of up to four separate messages.

#### Fixed
- A cooldown no longer counts as recovered while the window sits at or just above 0%, or while its reset time is briefly unknown, which could send repeated "recovered" and "cooldown" notices back to back.

#### Removed
- The hydration reminder and the quit summary window.

### [2.0.4] - 2026-09-28

#### Added
- Windows auto-update: the app checks GitHub for a newer release on startup and every 6 hours (toggle in Settings), and on demand from the tray menu's "Check for Updates". An in-app banner shows the release notes in your language, and nothing is downloaded or installed until you click. macOS builds are unsigned, so they never self-update — download new versions from the Releases page.
- Per-release notes are now written in all four languages (`release-notes/<version>.json`) and reused for both the GitHub Release body and the in-app update banner.
- README now ships feature screenshots, a GitHub Watch callout, and full Traditional Chinese, Japanese, and Korean versions.

### [2.0.3] - 2026-09-10

#### Added
- One-shot desktop + LINE notice when a window recovers from low quota, exhausted, or cooldown (no popup — recovery isn't urgent). Already-healthy windows never get a spurious recovered message.

#### Changed
- Codex accent colour is now blue (`#60A5FA`) across the quota card, menu bar, and LINE cards, replacing the previous gold.

#### Fixed
- Window `resetsAt` is still pinned against poll jitter, but a candidate more than 60 seconds away is trusted immediately, so a genuine early reset can re-arm the one-shot alert gate instead of being treated as noise.

### [2.0.2] - 2026-09-08

#### Fixed
- Codex backend slot names (`primary_window` / `secondary_window`) that cannot occupy the 5-hour or weekly slot are discarded, so they never appear as extra cards in the UI.
- Window `resetsAt` is kept stable across polls (Codex's `reset_after_seconds` used to drift by a second or two), so a low-quota alert no longer re-fires for as long as the window stays low.
- Credential-expired notifications fire once per occurrence; a later recovery clears the latch so a genuine new failure can notify again.

### [2.0.1] - 2026-09-06

#### Changed
- Codex quota card now shows extra windows (for example code-review limits) and remaining credits when the API reports them.

#### Fixed
- Codex 5-hour and weekly windows are classified by duration, not backend slot names like `primary_window`, so a weekly window is no longer mislabeled as the 5-hour session.
- Cached Codex snapshots are normalized on read and write, so an older mislabeled window is repaired the next time the app loads it.

### [2.0.0] - 2026-09-03

#### Added
- Codex quota monitoring: a new service alongside Cursor and Claude Code, with CLI-activity detection and automatic credential refresh.
- In-app timed alarm popup (top-right corner, always-on-top) for Cursor period-end and Claude Code 5-hour / weekly / subscription-renewal resets, replacing OS-level alarms; correctly catches up after sleep/wake.
- LINE Flex-card notifications for low-quota, quota-exhausted, and cooldown states, plus an end-of-session broadcast sent when the app actually quits.
- Water reminder: a periodic popup with selectable cup size (250 ml / 500 ml / 1 L) and a running total that resets each launch.
- Fallback Claude Code login: paste a token directly into the quota card; it is verified against the usage API before being stored, and encrypted at rest.
- Independent enable/disable and low-quota threshold settings per service (Cursor, Claude Code), with credential status shown directly on each quota card.
- Custom tray icon and a refined menu-bar quota display.
- Four-language interface (Traditional Chinese, English, Japanese, Korean) with an in-app language switcher.

#### Changed
- Claude Code authentication simplified to read-only use of the official CLI's `claude auth login` credential (an earlier in-app setup-token login flow was tried and then removed in favor of this safer, simpler approach).
- License terms broadened to allow free internal company use.

#### Fixed
- Cursor usage percentage no longer under-reports in LINE notifications (was missing a ×100 conversion, e.g. showing 0.46 instead of 46%).
- Clipboard-clearing preload bridge and its type definitions.
- Incomplete Electron installs after a fresh dependency install.

#### Security
- Hardened window, IPC, and credential-path boundaries against unexpected inputs.

### [1.0.0] - 2026-08-18
- Initial public release: Cursor and Claude Code quota monitoring from the menu bar, desktop notifications, and optional LINE broadcast.

---

## 繁體中文

本檔案記錄 Usage-Pulse 所有重要版本變更。

### [4.0.3] - 2027-01-02

#### 變更
- Cursor、Claude Code、Codex 額度一律以固定 2 分鐘間隔讀取（原本 Cursor 為 10 或 15 分鐘、Claude Code 5 分鐘、Codex 1 分鐘）。
- Claude 自動請求的最小間隔由 5 分鐘改為 2 分鐘，低於社群回報的端點安全間隔，遇到 429 的機率較高。

### [4.0.2] - 2026-11-13

#### 變更
- Claude Code 額度以固定 5 分鐘間隔讀取。5 小時額度用完且 CLI 紀錄佐證時，到重置時間前不發出請求；若上次讀數顯示額度用盡但重置時間已過，閒置 CLI 的略過捷徑不會再沿用該舊讀數。

#### 修復
- `pnpm tauri:dev` 在開發伺服器結束（或收到 SIGINT／SIGTERM）時一併結束 App。先前開發伺服器消失後會殘留視窗空白的 App，且 single-instance 讓下一次啟動立即退出。

### [4.0.1] - 2026-11-08

#### 變更
- README 補上提醒：Rust 版的 Cursor 與 Codex 額度讀取尚未實際測試，Claude Code 監控已測試。程式本身與 4.0.0 相同。

### [4.0.0] - 2026-11-08

#### 新增
- Claude 請求節制：自動請求至少間隔 5 分鐘；Claude Code CLI 自上次檢查後沒有任何輸出時直接跳過；儲存 token 只觸發一次請求，不再連發。
- 唯讀的 Claude Code CLI 對話紀錄讀取（`~/.claude/projects`）：只看檔案時間與有變動檔案的尾端，只保留額度欄位，用來佐證額度真的用完，並補上缺少的重置時間。
- 重置時間穩定化：只差幾秒伺服器誤差的重置時間維持原值，倒數與重置鬧鐘不再跳動。
- 新增建置守門測試：對刻意違規的目錄樹執行唯讀檢查與建置冒煙測試。

#### 變更
- 低額度或用完的 90 秒確認改為先查 CLI 紀錄，紀錄無法判定時才詢問 API。
- 建置、CI 與冒煙測試只涵蓋 Tauri。macOS 實測閒置約 83 MB，打開面板約 100–130 MB。
- README、使用指南與協作規則改為描述 Rust 架構。

#### 移除
- 全部 Electron 程式、依賴與建置設定。不再執行舊 Usage-Pulse Keychain 項目的一次性清理，讓唯讀目錄不含任何刪除字樣。

### [3.0.0] - 2026-10-25

#### 新增
- Usage-Pulse 改以 Tauri（`src-tauri/`）建置，取代 Electron，沿用同一套 React 介面。Release 提供 macOS（Apple Silicon 與 Intel 的 `.dmg`）與 Windows（每使用者安裝的 NSIS 安裝檔）。
- Windows 自動更新：透過最新 GitHub Release 上帶簽章的 `latest.json`，選單列右鍵選單新增「檢查更新」。同時發佈 `latest.yml`，讓既有的 Electron 安裝版能換過來。
- `scripts/bench/mem-bench.mjs`：macOS 記憶體取樣腳本。閒置實測 Tauri 約 110 MB，Electron 約 135 MB。
- CI 現在會在 Windows 與 macOS 上建置並測試 Rust 程式，另有 Windows 任務實際安裝、啟動並解除安裝真正的安裝檔。
- 補回 Electron 版的行為：睡眠喚醒後額度、憑證與更新檢查會立刻補跑，不必等完剩餘的週期；最新額度讀數會存檔，重啟後沿用（啟動後第一次檢查就能回報變化）；發現新版時每個版本送一次桌面通知；選單列提示文字恢復顯示 Claude／Codex 重置時間與資料更新時間。
- 憑證定期檢查發現登入狀態改變時，會即時刷新已開啟的面板。

#### 變更
- Windows 通知改以應用程式自己的身分送出，不再顯示成 PowerShell。
- 在 Windows 開啟支援連結時不再閃出主控台視窗，鬧鐘彈窗也不再出現在工作列。
- 選單列圖片改為按需載入字型，不再於啟動時把四個系統字型檔讀進記憶體，約省下 98 MB。
- 唯讀檢查（`pnpm check:readonly`）擴及 Rust 程式；`history.rs` 是唯一允許寫入的檔案。

#### 移除
- Release 不再提供 Electron 安裝檔（Electron 原始碼仍保留在 repo）。從 Electron 版升級時，LINE token 與 Claude 手動 token 無法帶過來，需要重新輸入。

### [2.3.0] - 2026-10-23

#### 新增
- macOS 選單列每個服務現在顯示兩個數值：Claude Code 與 Codex 為 5 小時與每週剩餘，Cursor 為 Auto 模式與進階模型。第二個數值固定黃色，剩 5% 以下變紅（視窗用完時以紅色顯示重置倒數）。
- 選單列圖片加上與面板同色的深灰背景與小圓角。

#### 變更
- Codex 的顏色改為較深的藍色（`#3F87F7`），App、LINE 訊息與選單列一致。
- 面板視窗啟動時預載，第一次開啟即時；收起 1 分鐘後關閉視窗以釋放記憶體，下次開啟再重建。
- 選單列圖片改在主行程繪製，不再需要隱藏視窗，佔用記憶體更少。

#### 修復
- 重新啟動後選單列數字不再缺席：啟動流程（首次額度檢查、鬧鐘、憑證檢查）不再依賴 tray 就緒事件與監聽的先後順序。

#### 移除
- 「選單列數值顏色」設定：主數值在新的深色背景上固定為白色。

### [2.2.0] - 2026-10-18

#### 新增
- Codex 訂閱到期提醒，有獨立開關：方案到期前一天提醒，且只在本機登入資料帶有未來的到期日時生效。
- Codex 開著時也能清除舊對話：需先通過第二道警告（預設為取消）才會執行，否則不做任何變更。

#### 變更
- Claude Code 訂閱到期提醒改為只在 API 提供到期日時才響，不再自行推算扣款週期，並移除月繳／年繳設定。
- Codex 殘留的當機回報輔助程序不再被誤判為 Codex 執行中。

#### 移除
- Claude Code 的「依 CLI 活動輪詢」開關。

### [2.1.1] - 2026-10-15

#### 變更
- 移除 5 小時冷卻通知：額度用盡到 0% 時只算低額度，恢復時只收到一則「額度恢復」通知（桌面＋LINE），不附重置時間。
- Codex 5 小時視窗的警示標籤改為「工作階段」，不再顯示「冷卻」。

#### 修復
- 重置後視窗若暫時不在用量資料中，會依低額度提醒記錄的重置時間判定已恢復，不再卡住。
- 同一次重置只會發一則恢復通知，不會重複。

### [2.1.0] - 2026-10-03

#### 新增
- 彈窗與 LINE 改為各服務（Cursor／Claude Code／Codex）各自開關；舊版設定升級後維持原本行為。
- Claude Code 與 Codex 卡片新增「清除 2 週前對話紀錄」按鈕，確認後才會執行：Codex 已釘選的對話會保留，Claude Code 的檔案進垃圾桶，Codex 開著時會拒絕執行。

#### 變更
- 5 小時視窗重置時，只會收到一則「額度恢復」通知（桌面＋LINE），不再低額度與冷卻各發一則。
- Claude Code 與 Codex 的 5 小時到點提醒不再發 LINE，彈窗與桌面通知不變；每週與到期／續訂提醒仍會發 LINE。
- 關閉 App 時送出的現況，改為一則可左右滑動、每個視窗一張卡片的 LINE 訊息，不再最多分成四則。

#### 修復
- 冷卻中視窗停在 0% 或略高於 0%、或重置時間暫時讀不到時，不再被誤判為已恢復，避免連續收到「恢復」與「冷卻」通知。

#### 移除
- 喝水提醒與結束統計視窗。

### [2.0.4] - 2026-09-28

#### 新增
- Windows 自動更新：App 會在啟動時與每 6 小時向 GitHub 檢查是否有新版（可在設定中關閉），也能隨時從選單列右鍵選單的「檢查更新」手動觸發。App 內橫幅會以你的語言顯示版更說明，按下按鈕之前不會下載或安裝任何東西。macOS 版未簽章，不會自動更新——請至 Releases 頁面下載新版。
- 每個版本的版更說明改以四語言撰寫（`release-notes/<version>.json`），同時用於 GitHub Release 說明與 App 內更新橫幅。
- README 新增功能截圖、GitHub Watch 說明，並提供完整的繁體中文、日文、韓文版本。

### [2.0.3] - 2026-09-10

#### 新增
- 視窗從低額度、用盡或冷卻恢復時，會發一則一次性桌面＋LINE 通知（不含彈窗——恢復不算緊急）。本來就健康的視窗不會誤發。

#### 變更
- Codex 識別色改為藍色（`#60A5FA`），配額卡片、選單列與 LINE 卡片一併更新，取代原本的金色。

#### 修復
- 視窗 `resetsAt` 仍會釘住輪詢雜訊，但新值差距超過 60 秒就立即採用，視窗真的提早重置時才能重新打開一次性提醒閘門，不會被當成雜訊卡住。

### [2.0.2] - 2026-09-08

#### 修復
- 無法佔用 5 小時或每週槽位的 Codex 後端視窗名（`primary_window`／`secondary_window`）會被丟棄，不再以獨立卡片出現在 UI。
- 視窗 `resetsAt` 在輪詢之間保持穩定（Codex 的 `reset_after_seconds` 過去每次會差一兩秒），低額度提醒不會在視窗持續偏低時反覆觸發。
- 憑證失效通知依發生次數只發一次；之後若憑證恢復，會清掉閘門，真正的新失效才能再通知。

### [2.0.1] - 2026-09-06

#### 變更
- Codex 配額卡片會顯示額外視窗（例如 code-review 限額）以及 API 回報的剩餘 credits。

#### 修復
- Codex 的 5 小時與每週視窗改依時長分類，不再被 `primary_window` 這類後端槽位名稱誤標，避免把每週視窗顯示成 5 小時 session。
- 讀取與寫入快取時會正規化 Codex snapshot，下次載入即可修正舊的錯誤標籤。

### [2.0.0] - 2026-09-03

#### 新增
- Codex 額度監控：與 Cursor、Claude Code 並列的新服務，具備 CLI 活動偵測與憑證自動刷新。
- App 內到點鬧鐘彈窗（螢幕右上角、置頂），涵蓋 Cursor 本期到期與 Claude Code 5 小時／每週／訂閱到期重置，取代舊有的作業系統鬧鐘；睡眠喚醒後可正確補發。
- LINE Flex 卡片通知：低額度、用盡、冷卻等狀態各自通知，並在 App 真正關閉時廣播結束現況。
- 喝水提醒：依間隔彈出提醒，可選杯量（250ml／500ml／1L），每次啟動重新累計。
- Claude Code 登入備援：可直接在配額卡片貼上 token，儲存前會先以 usage API 驗證，並加密存放。
- Cursor／Claude Code 各自獨立的啟用開關與低額度閾值設定，憑證狀態直接顯示在對應配額卡片上。
- 自訂選單列圖示，優化選單列配額顯示。
- 四語系介面（繁體中文／英文／日文／韓文），可在 App 內切換。

#### 變更
- Claude Code 登入簡化為唯讀使用官方 CLI 的 `claude auth login` 憑證（先前曾嘗試 App 內 setup-token 登入流程，後改採更安全簡單的做法並移除）。
- 放寬授權條款，允許公司內部免費使用。

#### 修復
- 修正 Cursor 使用率百分比未乘以 100 的問題，避免 LINE 通知顯示 0.46 而非 46%。
- 修正清除剪貼簿的 preload 橋接與型別定義。
- 修正依賴安裝後 Electron 安裝不完整的問題。

#### 安全性
- 強化視窗、IPC 與憑證路徑的邊界防護。

### [1.0.0] - 2026-08-18
- 首次公開發布：選單列監控 Cursor 與 Claude Code 額度、桌面通知，並支援可選的 LINE 廣播。
