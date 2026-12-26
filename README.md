# 🛡️ Bot Guard

[English](#english) | [繁體中文](#繁體中文) | [简体中文](#简体中文) | [日本語](#日本語) | [한국어](#한국어)

One README, five languages — click a language above to jump to that section. / 一份 README，五種語言 — 撳上面語言即刻跳去嗰段。

**[⬇️ Download v0.13.83 trial](https://github.com/kelvinct/BotGuard/releases/latest) · [🛒 Buy Pro US$19 / 30 / 59](https://popsoft.gumroad.com/l/pylir) · [🔒 Trust & verification](SECURITY.md)**

---

## English

**One-click protection for your Windows PC — AI bots, password guessing, port scans and ransomware alarms, with a breathing light so you can see you are protected.**

Windows 11 / Windows Server 2012 / 2012 R2 · 30-day free trial · single Setup exe, no runtime to install · English / 繁體中文 / 简体中文 / 日本語 / 한국어

Current version: **v0.13.83** (`BotGuard-Setup.exe`, 3,193,856 bytes)

> ⚠️ Unsigned exe, so Windows SmartScreen will warn on first run
> (More info → Run anyway). Browser/antivirus may also flag a new unsigned file: verify the SHA256 below first, then Keep in browser Downloads; full false-positive guide in SECURITY.md. No one can guarantee a scanner stays silent.

### ⬇️ Download

- **Free trial (30 days, full features):** https://github.com/kelvinct/BotGuard/releases/latest
- **Buy Pro:** https://popsoft.gumroad.com/l/pylir — one-time payment, no subscription
  - **1YR US$19:** 1 PC, 1 year
  - **PRO1 US$30:** 1 PC, lifetime
  - **PRO3 US$59:** 3 PCs, lifetime

Buy on Gumroad → license key arrives by email → paste it into Bot Guard
Settings → Save → **Pro activates instantly** — no waiting for a reply. The app enforces the plan: a key cannot activate
more PCs than its plan allows, reinstalling on the same PC does not use
another slot, and refunds/disputes stop Pro. After activation it works
offline for up to 45 days, with a weekly recheck when online.
1YR expiry date and days left show in Settings, tray and dashboard;
**Remove licence** in Settings returns this PC to trial/free.

### 🚀 Protected in 3 simple steps

1. **Download `BotGuard-Setup.exe`** from GitHub Releases and double-click it.
   Approve the Windows admin prompt.
2. **Press the big green button** in your language. Your own IP is
   whitelisted first, so you cannot lock yourself out.
3. **Green light on** — a breathing light lives in the taskbar tray.
   Green = monitoring. Red = attack just blocked. Amber = problem.
   Purple = an AI bot is trapped in the anti-AI maze.
   Clicking the desktop icon opens the home dashboard; settings are in
   the tray menu.

### 🛡️ What it protects

| Threat | How Bot Guard answers |
|---|---|
| RDP / Administrator password guessing | Watches Windows failed logons (4625) in real time (~1s), SQL Server (18456) and OpenSSH; 5 failures → IP banned 24h, repeat offenders longer |
| AI crawlers & scrapers on your website/API | Built-in Axum web guard scores every request — known AI crawlers (GPTBot, ClaudeBot), secret-file probing, rate limits, a hidden honeypot link, header/UA mismatches, sub-second behaviour, and prompt-injection probes (allow / challenge / block). High-confidence scrapers may be fed bounded fake maze pages slowly (purple light); suspicious browsers get a small SHA-256 proof-of-work check. APIs, localhost, LAN and whitelisted IPs are exempt |
| Port scanning | Fake-door trap ports (23, 5900, 6379…): anyone who knocks is banned instantly; IPv4 /24 and IPv6 /64 subnet bans for distributed scans, using the Windows Firewall dropped-packet log (`pfirewall.log`) |
| Hacker AI scanning for local AI services | **Fake AI trap**: fake Ollama / LM Studio / Gradio / ComfyUI / KoboldCpp ports (11434 / 1234 / 7860 / 8188 / 5001) catch scanner AI — one knock and the IP is banned; a port with a real service is skipped (bind real local AI to 127.0.0.1, never expose it). Use fake AI to catch real hacker AI |
| Ransomware encrypting files | **Ransomware alarm (sentinel files)** in safe places (ProgramData, Public Documents/Desktop, install folder; your Documents/Desktop only if Defender Controlled Folder Access allows BotGuard.exe — Settings shows which are active), checked every 30s. If one is changed or deleted, your phone is alerted at once. Detect + alert only — your files are never touched or locked |
| "Is my PC safe?" | **60-second security score 0–100**: green 90+, amber 70–89, red under 70. Every deduction in plain words with a one-line fix. Quick check, not a full audit |
| "Is my PC already compromised?" | Security-check page: open ports, suspicious processes, admins, startup items, SQL xp_cmdshell, plus a THOR Lite-style system-file integrity scan that finishes in **seconds** (full THOR: 30 min–2 hr) |
| Attacks while you are away | Phone alerts (Discord / Telegram / Slack webhook) plus a **weekly security report** every 7 days: failed logins blocked, IPs banned, port scans, one-line verdict. "Send report now" button in Settings to preview |
| Whole countries knocking | **Countries allowed to connect**: pick e.g. Hong Kong + China (HK,CN) or Japan (JP); Bot Guard downloads the APNIC list (IPv4 **and IPv6** ranges for every listed country), converts ranges to CIDR and adds firewall rules with a quiet progress window. Your own IP and LAN are preserved first. **Warning:** applying sets the Windows Firewall default inbound policy to Block for **all** ports/protocols — custom/RDP/VPN/game ports without an existing allow rule stop working from the internet, while existing allow rules can still let other countries in (including over IPv6). Remove restores your previous default policy |
| Remote tools | AnyDesk / TeamViewer **allowed by default** for IT support — one checkbox blocks them if you prefer |

### 🌱 Beginner-first design

- One-click setup wizard, centred fixed-size window, calm Japanese-style loading
- Breathing-light tray monitor: see protection working, no logs to read
- Desktop icon opens the home dashboard; if the service is stopped it asks
  whether to start it. Closing the tray light keeps the service protecting;
  Stop service and one-click Uninstall are clearly named in the tray menu,
  and Bot Guard also appears in Windows Installed Apps
- Dashboard **truly binds 127.0.0.1 only** by default (this PC only —
  not merely access-controlled). Other-PC viewing binds all interfaces
  only after you enable it **and** set up 2FA **and restart the
  service**; the other PC must pass 2FA login. Never port-forward it
- Settings: beginner section first, advanced below, mouse-over hints on
  every control, all in **5 languages** (English, 繁體中文, 简体中文,
  日本語, 한국어) with equal-content help, diagrams and Q&A
- Opening Settings auto-fills your public + LAN IP into the whitelist
  field (removable, never auto-saved); changing language applies to
  tray, settings and every web page at once, no restart
- Daily log files in local time, kept 30 days
- Optional TOTP 2FA for admin pages
- Works on old **Windows Server 2012** that modern security tools dropped

### 📘 Beginner guide summary (every function, plain words)

- **Golden rule:** whitelist your own IP first, test with a second connection, keep a backup way in. Whitelisted/localhost/private-LAN IPs are never banned.
- **Breathing light:** green = monitoring, red 10s = attack blocked, amber = problem, purple = AI bot trapped in the maze. Closing the tray icon does not stop the service.
- **Login shield:** RDP/Windows 4625, SQL 18456, OpenSSH; 5 failures in 10 min = 24h ban, repeat offenders longer; optional Windows Firewall ban.
- **Fake-door + fake-AI traps:** unused ports (incl. Ollama 11434, LM Studio 1234, Gradio 7860, ComfyUI 8188, KoboldCpp 5001) ban on first knock; real services are skipped — bind real local AI to 127.0.0.1 and never expose it.
- **Web/AI scoring + maze:** crawlers, scripts, secret-file probes, hidden honeypot link, header/behaviour/prompt-probe signals are scored (allow/challenge/block); high-confidence scrapers may get bounded fake pages slowly (purple light), suspicious browsers a small proof-of-work check. APIs/local/LAN/whitelist are exempt.
- **Ransomware sentinels:** decoy files; change = phone alert (webhook set). Detect-and-alert only; do not edit them. If YOU deleted a sentinel yourself, press **"I deleted it myself"** in Settings — Bot Guard forgets the missing file and plants a fresh one. If ransomware may have deleted it, do not press it.
- **Country lock:** APNIC IPv4+IPv6, own IP/LAN preserved, global default-block warning (existing allow rules can bypass), Remove restores prior policy. AnyDesk/TeamViewer allowed by default, one checkbox blocks.
- **Check tools:** 60-second score 0–100 and read-only security check (dual-stack IPv4/IPv6 ports incl. local AI, processes, xp_cmdshell, admins, startup, tasks, signatures, self-health, `pfirewall.log` dropped-packet log status).
- **Phone alerts + weekly report:** Discord/Telegram/Slack webhook, test button, instant ban/sentinel/remote-logon alerts, 7-day report incl. maze stats.
- **Privacy/dashboard/licence:** no telemetry, logs 30 days on your PC. Secrets (`admin_token`, 2FA secret, webhook) are DPAPI-encrypted in `botguard.conf` on Windows (local-machine scope — see SECURITY.md for its limits). Dashboard truly binds 127.0.0.1 only by default; other-PC needs 2FA + service restart, never port-forward. 30-day trial; 1YR/PRO1/PRO3 via Gumroad or BG2 key; ban.txt/unban.txt quick files.

### 🖼️ Screenshots

![Bot Guard cover](images/BotGuard-Gumroad-cover.png)
![Protected in 3 simple steps](images/BotGuard-Gumroad-gallery-3steps.png)

### 💰 Free vs Pro

- **30-day trial:** all features
- **Free after trial:** monitoring, breathing light, alerts, fake-door trap,
  manual ban/unban, security check, quick scan, help
- **Pro:** Windows service protection (starts with the PC) + firewall
  auto-ban of attacker IPs + weekly security report to your phone

### 🔒 Trust & verification

Bot Guard is closed-source and not code-signed yet, and it needs
administrator rights — so verify it instead of trusting the author:
SHA256 of v0.13.83 `BotGuard-Setup.exe` is `de2789d775e3755d0f113c6cbfd3b091baf81bd4cf238a05dbab2cd9544599da`
(check with `certutil -hashfile .\BotGuard-Setup.exe SHA256`).
No telemetry: the only outbound calls are Gumroad licence verification,
public-IP lookup at setup / when Settings opens / country-lock apply, the APNIC list if you apply the country lock,
and your own webhook if you set one. Full network list, what install
changes, what uninstall removes, and VM test steps with Process
Monitor / Wireshark: see [SECURITY.md](SECURITY.md#en).

### ⚠️ Honest limits

- IP banning slows guessing; it does not replace strong passwords, MFA,
  VPN, patching, or a supported Windows version.
- Server 2012 is end-of-life: do not expose it directly to the internet
  if you can avoid it.
- The quick integrity scan and 0–100 score are fast but shallow; after a
  real incident, run a full antivirus / THOR scan.
- The ransomware alarm detects and alerts; it does not stop encryption
  by itself — keep backups.
- Country lock uses APNIC data for Asia-Pacific and sets a global
  default inbound block (existing allow rules can bypass it); test
  while physically at the PC, keep console access, and use Remove
  to restore your previous policy. A dynamic public IP can lock
  remote access out if it changes.

[↑ Back to top](#-bot-guard)


---

## 繁體中文

**一鍵保護你部 Windows 電腦 — AI 機械人、密碼估測、端口掃描同勒索軟件警報，工作列呼吸燈俾你一眼知保護運行中。**

Windows 11 / Windows Server 2012 / 2012 R2 · 30 日免費試用 · 單一 Setup exe，唔使裝 runtime · English / 繁體中文 / 简体中文 / 日本語 / 한국어

目前版本：**v0.13.83**（`BotGuard-Setup.exe`，3,193,856 bytes）

> ⚠️ exe 未簽名，Windows SmartScreen 首次運行會警告
> （其他資訊 → 仍要執行）。瀏覽器／防毒亦可能標記新的未簽名檔案：先核對下面 SHA256，再喺瀏覽器下載頁揀「保留」；完整誤判指南見 SECURITY.md。冇人可以保證掃描器一定唔出聲。

### ⬇️ 下載

- **免費試用（30 日，全功能）：** https://github.com/kelvinct/BotGuard/releases/latest
- **購買 Pro：** https://popsoft.gumroad.com/l/pylir — 一次性付款，唔使月費
  - **1YR US$19：** 1 部電腦，1 年
  - **PRO1 US$30：** 1 部電腦，永久
  - **PRO3 US$59：** 3 部電腦，永久

喺 Gumroad 買 → 電郵收到授權碼 → 貼入 Bot Guard 設定 → 儲存 →
**Pro 即刻啟用**，唔使等回覆。程式會執行限機：
一條碼唔可以啟用多過計劃部數，同機重裝唔會燒多個位，退款／爭議會停 Pro。
啟用後離線最多可用 45 日，有網絡每星期複查一次。1YR 到期日同剩餘日數喺設定、呼吸燈同儀表板都睇到；設定「移除授權」掣可將呢部機返去試用／免費。

### 🚀 三步就受保護

1. **喺 GitHub Releases 下載 `BotGuard-Setup.exe`**，雙擊，批准 Windows 管理員提示。
2. **撳你語言嘅綠色大掣**。你自己 IP 會先入白名單，唔會鎖死自己。
3. **綠燈著** — 呼吸燈喺工作列右下角。綠＝監察中，紅＝啱啱封鎖攻擊，
   琥珀＝有問題，紫＝AI 爬蟲困喺抗 AI 迷宮。撳桌面圖示開主頁儀表板，設定喺呼吸燈選單入。

### 🛡️ 保護啲乜

| 威脅 | Bot Guard 點應對 |
|---|---|
| RDP / Administrator 密碼估測 | 即時監察 Windows 登入失敗（4625，約 1 秒）、SQL Server（18456）同 OpenSSH；失敗 5 次封 IP 24 小時，慣犯封更耐 |
| 網站/API 嘅 AI 爬蟲同抓取 | 內置 Axum 網頁守衛為每個請求評分：已知 AI 爬蟲（GPTBot、ClaudeBot）、探測秘密檔案、速率限制、隱藏誘餌連結、標頭／UA 矛盾、秒內行為、提示注入試探（允許／挑戰／封鎖）。高信心抓取者可能慢慢收到有上限嘅假迷宮頁（紫燈）；可疑瀏覽器做小型 SHA-256 工作量證明。API、本機、LAN、白名單豁免 |
| 端口掃描 | 捉賊假門（23、5900、6379…）：邊個敲門即刻封；分散掃描用 IPv4 /24 同 IPv6 /64 子網封鎖，並讀 Windows 防火牆丟包記錄（`pfirewall.log`） |
| 黑客 AI 掃描本地 AI 服務 | **假 AI 陷阱**：假 Ollama / LM Studio / Gradio / ComfyUI / KoboldCpp 端口（11434 / 1234 / 7860 / 8188 / 5001）捉掃描 AI，敲一次就封 IP；真服務用緊嘅端口會跳過（真本地 AI 綁 127.0.0.1，唔好暴露）。用假 AI 捉真黑客 AI |
| 勒索軟件加密檔案 | **勒索軟件警報（哨兵檔案）**喺安全位置（ProgramData、公用文件／桌面、安裝資料夾；你嘅文件／桌面要 Defender 受控資料夾存取允許 BotGuard.exe 先用，設定會顯示邊啲啟用緊），每 30 秒檢查。俾人改或者刪，手機即刻收到警報。只偵測＋警報，永遠唔會掂或者鎖你檔案 |
| 「我部機安唔安全？」 | **60 秒安全評分 0–100**：90+ 綠、70–89 琥珀、70 以下紅。每項扣分用人話講明加一句修法。快速檢查，唔係全面審計 |
| 「我部機係咪已經中招？」 | 安全檢查頁：開放端口、可疑程序、管理員、啟動項目、SQL xp_cmdshell，加 THOR Lite 式系統檔案完整性掃描，**幾秒完成**（完整 THOR 要 30 分鐘–2 小時） |
| 你唔喺度時受攻擊 | 手機通知（Discord / Telegram / Slack webhook）加**每週安全報告**：封鎖登入失敗、封咗 IP、端口掃描、一句結論。設定有「即刻寄報告」掣預覽 |
| 成個國家嚟敲門 | **只准邊啲國家連入**：揀例如香港＋中國（HK,CN）或者日本（JP），下載 APNIC 名單（每個所選國家嘅 IPv4 **同 IPv6** 範圍）轉 CIDR 入防火牆，安靜進度視窗。你自己 IP 同 LAN 先保留。**警告：**套用會將 Windows 防火牆預設入站政策設為封鎖，涵蓋**所有**端口／協議——冇現有允許規則嘅自訂／RDP／VPN／遊戲端口會由互聯網入唔到，而現有允許規則仍可能俾其他國家入到（包括 IPv6）。移除掣恢復你之前嘅預設政策 |
| 遠端工具 | AnyDesk / TeamViewer **預設允許**俾 IT 支援，一個勾選就可以封鎖 |

### 🌱 新手優先設計

- 一鍵安裝精靈，置中固定大小視窗，安靜日本風載入
- 呼吸燈監察：一眼知保護運行，唔使睇 log
- 桌面圖示開主頁儀表板，服務停咗會問啟唔啟動。關呼吸燈服務繼續保護；
  停止服務同解除安裝喺選單寫得清楚，亦喺 Windows 已安裝的應用程式出現
- 儀表板預設**真係只綁 127.0.0.1**（只限本機，唔係淨係存取控制）。其他電腦查看要開選項＋設定 2FA＋**重新啟動服務**先會綁所有介面，對方要過 2FA 登入。唔好轉發去互聯網
- 設定：新手區喺上面，進階喺下面，每個控制有滑鼠提示，
  **五種語言**（English、繁體中文、简体中文、日本語、한국어）
  說明內容一致，有圖解同問答
- 開設定會自動將你公用 IP＋區網 IP 填入白名單欄（可刪，唔會自動儲存）；轉語言即刻套用到呼吸燈、設定同所有網頁，唔使重啟
- 每日 log 本地時間，保留 30 日
- 管理頁可選 TOTP 2FA
- 支援現代工具已放棄嘅舊 **Windows Server 2012**

### 📘 新手指南摘要（每個功能，人話版）

- **黃金守則：**先將自己 IP 加入白名單，用第二條連線測試，保留後備入法。白名單／localhost／私有 LAN 永遠唔封。
- **呼吸燈：**綠＝監察中，紅 10 秒＝攔截攻擊，黃＝有問題，紫＝AI 爬蟲困喺迷宮。閂工作列圖示唔會停服務。
- **登入防護：**RDP/Windows 4625、SQL 18456、OpenSSH；10 分鐘失敗 5 次封 24 小時，重犯更耐；可選防火牆封鎖。
- **捉賊假門＋假 AI：**冇人用端口（包括 Ollama 11434、LM Studio 1234、Gradio 7860、ComfyUI 8188、KoboldCpp 5001）敲一下即封；真服務會跳過——真本地 AI 綁 127.0.0.1，唔好暴露。
- **網站／AI 評分＋迷宮：**爬蟲、腳本、秘密檔案試探、隱藏連結、標頭／行為／提示試探訊號評分（允許／挑戰／封鎖）；高信心爬蟲可能慢慢收到有上限假頁（紫燈），可疑瀏覽器做小型工作量證明。API／本機／LAN／白名單豁免。
- **勒索哨兵：**假檔案俾人改就通知手機（要設定 webhook）。只偵測警報，唔好編輯哨兵。 如果係你自己刪咗哨兵，喺設定撳**「係我自己刪嘅」**——Bot Guard 會忘記缺失檔案並重新放置；如果可能係勒索軟件刪，唔好撳。
- **國家鎖：**APNIC IPv4+IPv6，保留自己 IP/LAN，全域封鎖警告（現有允許規則可繞過），移除恢復之前政策。AnyDesk/TeamViewer 預設允許，一勾封鎖。
- **檢查工具：**60 秒評分 0–100 同只讀安全檢查（雙棧 IPv4/IPv6 端口包括本地 AI、程序、xp_cmdshell、管理員、啟動、排程、簽名、自我健康、`pfirewall.log` 丟包記錄狀態）。
- **手機通知＋每週報告：**Discord/Telegram/Slack webhook、測試掣、封鎖／哨兵／遠端登入即時通知、7 日報告包括迷宮戰績。
- **私隱／儀表板／授權：**冇追蹤，記錄 30 日留喺部機。秘密（`admin_token`、2FA 秘密、webhook）喺 Windows 用 DPAPI 加密存入 `botguard.conf`（本機範圍，限制見 SECURITY.md）。儀表板預設真係只綁 127.0.0.1；其他電腦要 2FA＋重啟服務，唔好轉發。30 日試用；1YR/PRO1/PRO3 用 Gumroad 或 BG2 碼；ban.txt/unban.txt 快速檔案。

### 🖼️ 截圖

![Bot Guard 封面](images/BotGuard-Gumroad-cover.png)
![三步受保護](images/BotGuard-Gumroad-gallery-3steps.png)

### 💰 免費版 vs Pro

- **30 日試用：** 全功能
- **試用後免費：** 監察、呼吸燈、通知、捉賊假門、手動封鎖／解封、
  安全檢查、快速掃描、說明
- **Pro：** Windows 服務保護（開機自動）＋防火牆自動封攻擊 IP＋
  每週安全報告去手機

### 🔒 信任與驗證

Bot Guard 係閉源、未簽名，又要管理員權限，所以唔好齋信作者，自己驗：
v0.13.83 `BotGuard-Setup.exe` 嘅 SHA256 係 `de2789d775e3755d0f113c6cbfd3b091baf81bd4cf238a05dbab2cd9544599da`
（PowerShell 行 `certutil -hashfile .\BotGuard-Setup.exe SHA256` 對）。
冇遙測：唯一外連係 Gumroad 授權驗證、安裝／開設定／套用國家鎖時公用 IP 查詢、套用國家鎖時嘅
APNIC 清單，同你自己設定嘅 webhook。完整網絡清單、安裝改咗乜、卸載刪乜、
VM 試用步驟（Process Monitor／Wireshark）見 [SECURITY.md](SECURITY.md#zh-tw)。

### ⚠️ 誠實限制

- 封 IP 只係拖慢估測，唔代替強密碼、MFA、VPN、更新同受支援 Windows。
- Server 2012 已停止支援，可以就唔好直接暴露互聯網。
- 快速完整性掃描同 0–100 評分快但淺，真出事後要跑完整防毒／THOR。
- 勒索警報只偵測同通知，唔會自己阻止加密，要備份。
- 國家鎖用 APNIC 亞太數據，會設全域預設入站封鎖（現有允許規則可繞過）；喺部機面前先試，保留主控台入法，用移除掣恢復之前政策。公用 IP 係動態嘅話，IP 變咗可能鎖死遠端存取。

[↑ 返去頂部](#-bot-guard)


---

## 简体中文

**一键保护你的 Windows 电脑 — AI 机器人、密码猜测、端口扫描和勒索软件警报，任务栏呼吸灯让你一眼知道保护运行中。**

Windows 11 / Windows Server 2012 / 2012 R2 · 30 天免费试用 · 单一 Setup exe，无需安装 runtime · English / 繁體中文 / 简体中文 / 日本語 / 한국어

当前版本：**v0.13.83**（`BotGuard-Setup.exe`，3,193,856 bytes）

> ⚠️ exe 未签名，Windows SmartScreen 首次运行会警告
> （其他信息 → 仍要运行）。浏览器／杀毒也可能标记新的未签名文件：先核对下面 SHA256，再在浏览器下载页选「保留」；完整误判指南见 SECURITY.md。没人可以保证扫描器一定不出声。

### ⬇️ 下载

- **免费试用（30 天，全功能）：** https://github.com/kelvinct/BotGuard/releases/latest
- **购买 Pro：** https://popsoft.gumroad.com/l/pylir — 一次性付款，无月费
  - **1YR US$19：** 1 台电脑，1 年
  - **PRO1 US$30：** 1 台电脑，永久
  - **PRO3 US$59：** 3 台电脑，永久

在 Gumroad 购买 → 邮件收到授权码 → 贴进 Bot Guard 设置 → 保存 →
**Pro 立即启用**，无需等待回复。程序执行限机：
一条码不能启用超过计划台数，同机重装不会多占名额，退款／争议会停 Pro。
启用后离线最多可用 45 天，有网络时每周复查一次。1YR 到期日和剩余天数在设置、呼吸灯和仪表板都看得到；设置“移除授权”按钮可将这台电脑返回试用／免费。

### 🚀 三步就受保护

1. **在 GitHub Releases 下载 `BotGuard-Setup.exe`**，双击，批准 Windows 管理员提示。
2. **按你语言的绿色大按钮**。你自己的 IP 会先入白名单，不会锁死自己。
3. **绿灯亮** — 呼吸灯在任务栏右下角。绿＝监测中，红＝刚封锁攻击，
   琥珀＝有问题，紫＝AI 爬虫困在抗 AI 迷宫。点桌面图标打开主页仪表板，设置在呼吸灯菜单里。

### 🛡️ 保护什么

| 威胁 | Bot Guard 如何应对 |
|---|---|
| RDP / Administrator 密码猜测 | 实时监测 Windows 登录失败（4625，约 1 秒）、SQL Server（18456）和 OpenSSH；失败 5 次封 IP 24 小时，惯犯封更久 |
| 网站/API 的 AI 爬虫和抓取 | 内置 Axum 网页守卫为每个请求评分：已知 AI 爬虫（GPTBot、ClaudeBot）、探测秘密文件、速率限制、隐藏诱饵链接、标头／UA 矛盾、秒内行为、提示注入试探（允许／挑战／封锁）。高信心抓取者可能慢慢收到有上限的假迷宫页（紫灯）；可疑浏览器做小型 SHA-256 工作量证明。API、本机、LAN、白名单豁免 |
| 端口扫描 | 捉贼假门（23、5900、6379…）：谁敲门立即封；分散扫描用 IPv4 /24 和 IPv6 /64 子网封锁，并读 Windows 防火墙丢包记录（`pfirewall.log`） |
| 黑客 AI 扫描本地 AI 服务 | **假 AI 陷阱**：假 Ollama / LM Studio / Gradio / ComfyUI / KoboldCpp 端口（11434 / 1234 / 7860 / 8188 / 5001）捉扫描 AI，敲一次就封 IP；真服务在用的端口会跳过（真本地 AI 绑 127.0.0.1，不要暴露）。用假 AI 捉真黑客 AI |
| 勒索软件加密文件 | **勒索软件警报（哨兵文件）**在安全位置（ProgramData、公用文档／桌面、安装文件夹；你的文档／桌面要 Defender 受控文件夹存取允许 BotGuard.exe 才用，设置会显示哪些已启用），每 30 秒检查。被改或删，手机立即收到警报。只检测＋警报，永不碰或锁你的文件 |
| “我电脑安全吗？” | **60 秒安全评分 0–100**：90+ 绿、70–89 琥珀、70 以下红。每项扣分用人话说明加一句修法。快速检查，不是全面审计 |
| “我电脑已经中招了吗？” | 安全检查页：开放端口、可疑进程、管理员、启动项、SQL xp_cmdshell，加 THOR Lite 式系统文件完整性扫描，**几秒完成**（完整 THOR 要 30 分钟–2 小时） |
| 你不在时受攻击 | 手机通知（Discord / Telegram / Slack webhook）加**每周安全报告**：封锁登录失败、封了的 IP、端口扫描、一句结论。设置有“立即寄报告”按钮预览 |
| 整个国家来敲门 | **只准哪些国家连入**：选例如香港＋中国（HK,CN）或日本（JP），下载 APNIC 名单（每个所选国家的 IPv4 **和 IPv6** 范围）转 CIDR 入防火墙，安静进度窗口。你自己 IP 和 LAN 先保留。**警告：**应用会把 Windows 防火墙默认连入政策设为封锁，涵盖**所有**端口／协议——没有现有允许规则的自订／RDP／VPN／游戏端口将无法从互联网连入，而现有允许规则仍可能让其他国家连入（包括 IPv6）。移除按钮恢复你之前的默认政策 |
| 远程工具 | AnyDesk / TeamViewer **默认允许**给 IT 支持，一个勾选就可以封锁 |

### 🌱 新手优先设计

- 一键安装向导，居中固定大小窗口，安静日式加载
- 呼吸灯监测：一眼知道保护运行，无需看 log
- 桌面图标打开主页仪表板，服务停了会问是否启动。关呼吸灯服务继续保护；
  停止服务和卸载在菜单写得清楚，也在 Windows 已安装的应用中出现
- 仪表板默认**真的只绑 127.0.0.1**（只限本机，不是只做存取控制）。其他电脑查看要开选项＋设置 2FA＋**重新启动服务**才会绑所有介面，对方要过 2FA 登录。不要转发到互联网
- 设置：新手区在上面，进阶在下面，每个控件有鼠标提示，
  **五种语言**（English、繁體中文、简体中文、日本語、한국어）
  说明内容一致，有图解和问答
- 打开设置会自动将你的公用 IP＋局域网 IP 填入白名单栏（可删，不会自动保存）；切换语言立即应用到呼吸灯、设置和所有网页，无需重启
- 每日 log 本地时间，保留 30 天
- 管理页可选 TOTP 2FA
- 支持现代工具已放弃的旧 **Windows Server 2012**

### 📘 新手指南摘要（每个功能，人话版）

- **黄金守则：**先把自己 IP 加入白名单，用第二条连接测试，保留后备入法。白名单／localhost／私有 LAN 永远不封。
- **呼吸灯：**绿＝监察中，红 10 秒＝拦截攻击，黄＝有问题，紫＝AI 爬虫困在迷宫。关任务栏图标不会停服务。
- **登录防护：**RDP/Windows 4625、SQL 18456、OpenSSH；10 分钟失败 5 次封 24 小时，重犯更久；可选防火墙封锁。
- **抓贼假门＋假 AI：**没人用端口（包括 Ollama 11434、LM Studio 1234、Gradio 7860、ComfyUI 8188、KoboldCpp 5001）敲一下即封；真服务会跳过——真本地 AI 绑 127.0.0.1，不要暴露。
- **网站／AI 评分＋迷宫：**爬虫、脚本、秘密文件试探、隐藏链接、标头／行为／提示试探信号评分（允许／挑战／封锁）；高信心爬虫可能慢慢收到有上限假页（紫灯），可疑浏览器做小型工作量证明。API／本机／LAN／白名单豁免。
- **勒索哨兵：**假文件被改就通知手机（要设置 webhook）。只侦测警报，不要编辑哨兵。 如果是你自己删了哨兵，在设置按**「是我自己删的」**——Bot Guard 会忘记缺失文件并重新放置；如果可能是勒索软件删的，不要按。
- **国家锁：**APNIC IPv4+IPv6，保留自己 IP/LAN，全域封锁警告（现有允许规则可绕过），移除恢复之前政策。AnyDesk/TeamViewer 默认允许，一勾封锁。
- **检查工具：**60 秒评分 0–100 和只读安全检查（双栈 IPv4/IPv6 端口包括本地 AI、程序、xp_cmdshell、管理员、启动、排程、签名、自我健康、`pfirewall.log` 丢包记录状态）。
- **手机通知＋每周报告：**Discord/Telegram/Slack webhook、测试按钮、封锁／哨兵／远程登录即时通知、7 天报告包括迷宫战绩。
- **隐私／仪表板／授权：**没有追踪，记录 30 天留在电脑。秘密（`admin_token`、2FA 秘密、webhook）在 Windows 用 DPAPI 加密存入 `botguard.conf`（本机范围，限制见 SECURITY.md）。仪表板默认真的只绑 127.0.0.1；其他电脑要 2FA＋重启服务，不要转发。30 天试用；1YR/PRO1/PRO3 用 Gumroad 或 BG2 码；ban.txt/unban.txt 快速文件。

### 🖼️ 截图

![Bot Guard 封面](images/BotGuard-Gumroad-cover.png)
![三步受保护](images/BotGuard-Gumroad-gallery-3steps.png)

### 💰 免费版 vs Pro

- **30 天试用：** 全功能
- **试用后免费：** 监测、呼吸灯、通知、捉贼假门、手动封锁／解封、
  安全检查、快速扫描、说明
- **Pro：** Windows 服务保护（开机自动）＋防火墙自动封攻击 IP＋
  每周安全报告到手机

### 🔒 信任与验证

Bot Guard 是闭源、未签名，又需要管理员权限，所以不要只信作者，自己验：
v0.13.83 `BotGuard-Setup.exe` 的 SHA256 是 `de2789d775e3755d0f113c6cbfd3b091baf81bd4cf238a05dbab2cd9544599da`
（PowerShell 运行 `certutil -hashfile .\BotGuard-Setup.exe SHA256` 对照）。
无遥测：唯一外连是 Gumroad 授权验证、安装／开设置／应用国家锁时公用 IP 查询、应用国家锁时的
APNIC 清单，和你自己设置的 webhook。完整网络清单、安装改了什么、卸载删什么、
VM 试用步骤（Process Monitor／Wireshark）见 [SECURITY.md](SECURITY.md#zh-cn)。

### ⚠️ 诚实限制

- 封 IP 只是拖慢猜测，不代替强密码、MFA、VPN、更新和受支持的 Windows。
- Server 2012 已停止支持，能避免就不要直接暴露互联网。
- 快速完整性扫描和 0–100 评分快但浅，真出事后要跑完整杀毒／THOR。
- 勒索警报只检测和通知，不会自己阻止加密，要备份。
- 国家锁用 APNIC 亚太数据，会设全域默认连入封锁（现有允许规则可绕过）；在电脑面前先试，保留主控台入法，用移除按钮恢复之前政策。公用 IP 是动态的话，IP 变了可能锁死远程存取。

[↑ 回到顶部](#-bot-guard)


---

## 日本語

**ワンクリックで Windows PC を保護 — AI ボット、パスワード総当たり、ポートスキャン、ランサムウェア警報。タスクトレイの呼吸ライトで監視中が見えます。**

Windows 11 / Windows Server 2012 / 2012 R2 · 30日無料トライアル · Setup exe 1つ、ランタイム不要 · English / 繁體中文 / 简体中文 / 日本語 / 한국어

現在のバージョン：**v0.13.83**（`BotGuard-Setup.exe`、3,193,856 bytes）

> ⚠️ 未署名 exe のため、初回は Windows SmartScreen が警告します
> （詳細情報 → 実行）。ブラウザ／ウイルス対策が新しい未署名ファイルを警告する場合もあります。まず下の SHA256 を確認し、ブラウザのダウンロードで「保持」を選んでください。詳しい誤検知ガイドは SECURITY.md へ。スキャナーが必ず黙る保証は誰にもできません。

### ⬇️ ダウンロード

- **無料トライアル（30日、全機能）：** https://github.com/kelvinct/BotGuard/releases/latest
- **Pro 購入：** https://popsoft.gumroad.com/l/pylir — 買い切り、月額なし
  - **1YR US$19：** 1台、1年
  - **PRO1 US$30：** 1台、永久
  - **PRO3 US$59：** 3台、永久

Gumroad で購入 → メールでライセンスキー受信 → Bot Guard 設定に貼って
保存 → **Pro がすぐ有効**。返信待ちもありません。
プラン台数を超えて有効化できず、同じ PC の再インストールで枠は減らず、
返金／紛争で Pro は停止します。有効化後はオフラインで最大45日使え、オンライン時に週1回再確認します。1YR の有効期限と残り日数は設定・トレイ・ダッシュボードに表示され、設定の「ライセンス削除」でこの PC をトライアル／無料に戻せます。

### 🚀 3ステップで保護開始

1. **GitHub Releases から `BotGuard-Setup.exe` をダウンロード**して
   ダブルクリック。Windows 管理者プロンプトを承認。
2. **自分の言語の大きな緑ボタンを押す**。自分の IP が先にホワイトリストに
   入るので、自分を締め出すことはありません。
3. **緑ライト点灯** — 呼吸ライトがタスクトレイに常駐。緑＝監視中、
   赤＝攻撃をブロック、琥珀＝問題あり、紫＝AIボットが対AI迷路に捕捉。デスクトップアイコンで
   ホームダッシュボード、設定はトレイメニューから。

### 🛡️ 何を守るか

| 脅威 | Bot Guard の対応 |
|---|---|
| RDP / Administrator パスワード総当たり | Windows ログイン失敗（4625）をリアルタイム（約1秒）、SQL Server（18456）、OpenSSH も監視。5回失敗で IP を24時間ブロック、常習者はさらに長く |
| Webサイト/API の AI クローラー・スクレイピング | 内蔵 Axum Web ガードが全リクエストを採点：既知AIクローラー（GPTBot、ClaudeBot）、秘密ファイル探索、レート制限、隠しおとりリンク、ヘッダー／UA矛盾、秒未満の行動、プロンプト注入探査（許可／チャレンジ／遮断）。高確度スクレイパーには上限付き偽迷路ページをゆっくり（紫ライト）、疑わしいブラウザには小さな SHA-256 作業証明。API・ローカル・LAN・ホワイトリストは免除 |
| ポートスキャン | 偽ドアの罠ポート（23、5900、6379…）：ノックした者は即ブロック。分散スキャンには IPv4 /24 と IPv6 /64 のサブネットブロック、Windows ファイアウォール破棄ログ（`pfirewall.log`）使用 |
| ローカル AI サービスを狙うハッカー AI | **偽 AI トラップ**：偽 Ollama / LM Studio / Gradio / ComfyUI / KoboldCpp ポート（11434 / 1234 / 7860 / 8188 / 5001）でスキャナー AI を捕捉、1回で IP ブロック。実サービス使用中のポートはスキップ（実ローカルAIは127.0.0.1にバインドし公開しない）。偽 AI で本物のハッカー AI を捕る |
| ランサムウェアの暗号化 | **ランサムウェア警報（番兵ファイル）**を安全な場所（ProgramData、パブリック ドキュメント／デスクトップ、インストールフォルダー。ドキュメント／デスクトップは Defender のコントロールされたフォルダーアクセスが BotGuard.exe を許可した場合のみ、設定に有効な番兵を表示）に配置、30秒ごとに確認。変更・削除でスマホへ即通知。検知＋通知のみ、ファイルには触れません |
| 「この PC は安全？」 | **60秒セキュリティスコア 0–100**：90+ 緑、70–89 琥珀、70未満 赤。減点理由と直し方を平易な言葉で表示。クイックチェックであり完全監査ではありません |
| 「もう侵害されている？」 | セキュリティチェックページ：開いたポート、怪しいプロセス、管理者、スタートアップ、SQL xp_cmdshell、THOR Lite 式システムファイル整合性スキャンが**数秒**で完了（完全 THOR は30分–2時間） |
| 不在時の攻撃 | スマホ通知（Discord / Telegram / Slack webhook）と**週間セキュリティレポート**：ブロックしたログイン失敗、ブロック IP、ポートスキャン、一言の判定。設定の「今すぐレポート送信」でプレビュー |
| 国全体からのノック | **接続を許可する国**：例 香港＋中国（HK,CN）や日本（JP）を選択。APNIC リスト（選択した各国の IPv4 **と IPv6** 範囲）をダウンロードし CIDR に変換してファイアウォール規則を追加、静かな進捗ウィンドウ表示。自分の IP と LAN を先に保持。**警告：**適用すると Windows ファイアウォールの既定受信ポリシーが**全**ポート・全プロトコルでブロックになります。既存許可規則がないカスタム／RDP／VPN／ゲーム用ポートはインターネットから使えなくなり、既存許可規則は他国を通す場合があります（IPv6含む）。削除で以前の既定ポリシーに復元 |
| リモートツール | AnyDesk / TeamViewer は IT サポートのため**既定で許可**、チェック1つでブロック可能 |

### 🌱 初心者優先の設計

- ワンクリックセットアップ、中央固定サイズウィンドウ、静かな日本風ローディング
- 呼吸ライト監視：ログを読まなくても保護が見える
- デスクトップアイコンでホームダッシュボード、サービス停止時は
  起動するか確認。トレイライトを閉じてもサービスは保護継続。
  サービス停止とアンインストールはメニューに明記、
  Windows インストール済みアプリにも表示
- ダッシュボードは既定で**実際に127.0.0.1のみにバインド**（このPCのみ。単なるアクセス制御ではありません）。他PC表示はオプションON＋2FA設定＋**サービス再起動**後にのみ全インターフェースで待ち受け、相手は2FAログイン必須。インターネットへ転送禁止
- 設定：初心者セクションが上、高度設定が下、全コントロールに
  マウスオーバーヒント、**5言語**（English、繁體中文、简体中文、
  日本語、한국어）で同内容ヘルプ、図解、Q&A
- 設定を開くと公開 IP と LAN IP がホワイトリスト欄に自動入力されます（削除可能、自動保存なし）。言語変更はトレイ・設定・全 Web ページに即時反映、再起動不要
- ローカル時刻の日次ログ、30日保持
- 管理ページに任意の TOTP 2FA
- 現代ツールが見捨てた古い **Windows Server 2012** でも動作

### 📘 初心者ガイド要約（全機能、平易な言葉）

- **黄金ルール：**自分のIPを先にホワイトリストへ、2つ目の接続でテスト、予備を確保。ホワイトリスト／localhost／私的LANは禁止されません。
- **呼吸ライト：**緑＝監視中、赤10秒＝攻撃遮断、黄＝問題、紫＝AIボットが迷路に捕捉。トレイアイコンを閉じてもサービスは止まりません。
- **ログイン防御：**RDP/Windows 4625、SQL 18456、OpenSSH。10分に5回失敗で24時間禁止、再犯延長。任意でファイアウォール禁止。
- **偽ドア＋偽AI：**未使用ポート（Ollama 11434、LM Studio 1234、Gradio 7860、ComfyUI 8188、KoboldCpp 5001含む）は初回ノックで禁止。実サービスは飛ばします——実ローカルAIは127.0.0.1にバインドし公開しないでください。
- **Web/AIスコア＋迷路：**クローラー、スクリプト、秘密ファイル探査、隠しリンク、ヘッダー／行動／プロンプト探査をスコア化（許可／チャレンジ／遮断）。高確度クローラーには上限付き偽ページをゆっくり（紫ライト）、疑わしいブラウザには小さな作業証明。API／ローカル／LAN／ホワイトリストは免除。
- **ランサムウェア番兵：**偽ファイル変更でスマホ通知（webhook設定時）。検知と警報のみ、番兵を編集しないでください。 自分で番兵を削除した場合は、設定で**「自分で削除した」**を押してください。不足分を忘れて新しく置きます。ランサムウェアの可能性がある場合は押さないでください。
- **国ロック：**APNIC IPv4+IPv6、自分のIP/LAN保持、全ブロック警告（既存許可規則で回避される場合あり）、削除で以前のポリシー復元。AnyDesk/TeamViewer既定許可、チェック1つでブロック。
- **チェック道具：**60秒スコア0–100と読み取り専用セキュリティチェック（ローカルAI含むIPv4/IPv6デュアルスタックポート、プロセス、xp_cmdshell、管理者、スタートアップ、タスク、署名、自己診断、`pfirewall.log` 破棄ログ状態）。
- **スマホ通知＋週間レポート：**Discord/Telegram/Slack webhook、テストボタン、禁止／番兵／リモートログイン即時通知、迷路統計含む7日レポート。
- **プライバシー／ダッシュボード／ライセンス：**追跡なし、ログ30日はPC内。秘密（`admin_token`、2FA秘密、webhook）は Windows で DPAPI 暗号化して `botguard.conf` に保存（ローカルマシン範囲、制限は SECURITY.md）。ダッシュボード既定は実際に127.0.0.1のみ。他PCは2FA＋サービス再起動、転送禁止。30日試用。1YR/PRO1/PRO3はGumroadかBG2キー。ban.txt/unban.txtクイックファイル。

### 🖼️ スクリーンショット

![Bot Guard カバー](images/BotGuard-Gumroad-cover.png)
![3ステップで保護](images/BotGuard-Gumroad-gallery-3steps.png)

### 💰 無料版 vs Pro

- **30日トライアル：** 全機能
- **トライアル後の無料：** 監視、呼吸ライト、通知、偽ドアの罠、
  手動ブロック／解除、セキュリティチェック、クイックスキャン、ヘルプ
- **Pro：** Windows サービス保護（PC 起動と同時）＋攻撃 IP の
  ファイアウォール自動ブロック＋スマホへの週間レポート

### 🔒 信頼と検証

Bot Guard はクローズドソースで未署名、管理者権限も必要です。作者を信じる
のではなく、自分で検証してください：v0.13.83 `BotGuard-Setup.exe` の
SHA256 は `de2789d775e3755d0f113c6cbfd3b091baf81bd4cf238a05dbab2cd9544599da`
（PowerShell で `certutil -hashfile .\BotGuard-Setup.exe SHA256`）。
テレメトリなし。外部通信は Gumroad ライセンス確認、セットアップ／設定表示／国ロック適用時の公開 IP 照会、国ロック適用時の APNIC リスト、自分で設定した webhook のみ。
ネットワーク一覧、インストールの変更点、アンインストールで消えるもの、
VM 検証手順（Process Monitor／Wireshark）は [SECURITY.md](SECURITY.md#ja) へ。

### ⚠️ 正直な制限

- IP ブロックは総当たりを遅らせるだけ。強力なパスワード、MFA、VPN、
  更新、サポート中 Windows の代わりにはなりません。
- Server 2012 はサポート終了。可能ならインターネットに直接さらさないでください。
- クイック整合性スキャンと 0–100 スコアは速いが浅い。
  実際の事故後は完全なアンチウイルス／THOR スキャンを。
- ランサムウェア警報は検知と通知のみで暗号化自体は止めません。バックアップを。
- 国ロックは APNIC アジア太平洋データ使用で、全域の既定受信ブロックを設定します（既存許可規則で回避される場合あり）。PC の前でテストし、コンソールアクセスを残し、削除で以前のポリシーに復元してください。動的公開IPが変わるとリモートアクセスから締め出される場合があります。

[↑ トップへ戻る](#-bot-guard)


---

## 한국어

**원클릭으로 Windows PC 보호 — AI 봇, 비밀번호 추측, 포트 스캔, 랜섬웨어 경보. 작업 표시줄 호흡등으로 모니터링 상태를 보여줍니다.**

Windows 11 / Windows Server 2012 / 2012 R2 · 30일 무료 체험 · Setup exe 하나, 런타임 불필요 · English / 繁體中文 / 简体中文 / 日本語 / 한국어

현재 버전: **v0.13.83** (`BotGuard-Setup.exe`, 3,193,856 bytes)

> ⚠️ 서명되지 않은 exe라 첫 실행 시 Windows SmartScreen이 경고합니다
> (추가 정보 → 실행). 브라우저/백신이 새 미서명 파일을 경고할 수도 있습니다. 먼저 아래 SHA256을 확인하고 브라우저 다운로드에서 "유지"를 선택하세요. 자세한 오탐 가이드는 SECURITY.md 참고. 스캐너가 반드시 조용할 것이라고 누구도 보장할 수 없습니다.

### ⬇️ 다운로드

- **무료 체험 (30일, 전 기능):** https://github.com/kelvinct/BotGuard/releases/latest
- **Pro 구매:** https://popsoft.gumroad.com/l/pylir — 일회성 결제, 구독 없음
  - **1YR US$19:** 1대, 1년
  - **PRO1 US$30:** 1대, 영구
  - **PRO3 US$59:** 3대, 영구

Gumroad에서 구매 → 이메일로 라이선스 키 수신 → Bot Guard 설정에 붙여넣고
저장 → **Pro 즉시 활성화**. 답장을 기다릴 필요도 없습니다. 요금제 대수를 초과해 활성화할 수 없고, 같은 PC 재설치는
자리를 추가로 쓰지 않으며, 환불/분쟁 시 Pro가 중지됩니다.
활성화 후 오프라인에서 최대 45일 사용 가능하고, 온라인 시 주 1회 재확인합니다. 1YR 만료일과 남은 일수는 설정·트레이·대시보드에 표시되며, 설정의 ‘라이선스 제거’로 이 PC를 체험/무료로 되돌릴 수 있습니다.

### 🚀 3단계로 보호 시작

1. **GitHub Releases에서 `BotGuard-Setup.exe` 다운로드** 후 더블클릭.
   Windows 관리자 프롬프트 승인.
2. **자기 언어의 큰 녹색 버튼 누르기**. 자기 IP가 먼저 화이트리스트에
   들어가 자신을 잠그는 일이 없습니다.
3. **녹색등 켜짐** — 호흡등이 작업 표시줄 트레이에 상주. 녹색=모니터링,
   빨강=공격 차단, 황색=문제, 보라=AI 봇이 안티AI 미로에 갇힘. 데스크톱 아이콘은 홈 대시보드,
   설정은 트레이 메뉴에서.

### 🛡️ 무엇을 지키나

| 위협 | Bot Guard 대응 |
|---|---|
| RDP / Administrator 비밀번호 추측 | Windows 로그인 실패(4625) 실시간(약 1초), SQL Server(18456), OpenSSH 감시. 5회 실패 시 IP 24시간 차단, 상습자는 더 길게 |
| 웹사이트/API AI 크롤러·스크래핑 | 내장 Axum 웹 가드가 모든 요청 채점: 알려진 AI 크롤러(GPTBot, ClaudeBot), 비밀 파일 탐색, 속도 제한, 숨은 미끼 링크, 헤더/UA 모순, 초 미만 행동, 프롬프트 주입 탐색(허용/챌린지/차단). 고확신 스크래퍼에게는 상한 있는 가짜 미로 페이지를 천천히(보라등), 의심 브라우저에게는 작은 SHA-256 작업 증명. API·로컬·LAN·허용 목록 면제 |
| 포트 스캔 | 가짜 문 함정 포트(23, 5900, 6379…): 노크한 자 즉시 차단. 분산 스캔에는 IPv4 /24와 IPv6 /64 서브넷 차단, Windows 방화벽 드롭 로그(`pfirewall.log`) 사용 |
| 로컬 AI 서비스를 노리는 해커 AI | **가짜 AI 함정**: 가짜 Ollama / LM Studio / Gradio / ComfyUI / KoboldCpp 포트(11434 / 1234 / 7860 / 8188 / 5001)로 스캐너 AI 포착, 한 번에 IP 차단. 실제 서비스가 쓰는 포트는 건너뜁니다(실제 로컬 AI는 127.0.0.1 바인딩, 공개 금지). 가짜 AI로 진짜 해커 AI를 잡습니다 |
| 랜섬웨어 암호화 | **랜섬웨어 경보(감시 파일)**를 안전한 위치(ProgramData, 공용 문서/바탕화면, 설치 폴더. 문서/바탕화면은 Defender 제어된 폴더 액세스가 BotGuard.exe를 허용할 때만, 설정에 활성 항목 표시)에 두고 30초마다 확인. 변경·삭제 시 휴대폰 즉시 알림. 탐지+알림만, 파일은 건드리지 않습니다 |
| "이 PC 안전한가?" | **60초 보안 점수 0–100**: 90+ 녹색, 70–89 황색, 70 미만 빨강. 감점 이유와 수정법을 쉬운 말로 표시. 빠른 점검이며 완전 감사가 아닙니다 |
| "이미 침해됐나?" | 보안 점검 페이지: 열린 포트, 수상한 프로세스, 관리자, 시작 항목, SQL xp_cmdshell, THOR Lite식 시스템 파일 무결성 스캔이 **수 초** 완료 (완전 THOR 30분–2시간) |
| 부재 중 공격 | 휴대폰 알림(Discord / Telegram / Slack webhook)과 **주간 보안 보고서**: 차단한 로그인 실패, 차단 IP, 포트 스캔, 한 줄 판정. 설정의 "지금 보고서 보내기"로 미리보기 |
| 나라 전체의 노크 | **접속 허용 국가**: 예 홍콩+중국(HK,CN)이나 일본(JP) 선택. APNIC 목록(선택한 각 국가의 IPv4 **와 IPv6** 범위) 다운로드해 CIDR로 변환, 방화벽 규칙 추가, 조용한 진행 창 표시. 자기 IP와 LAN 먼저 유지. **경고:** 적용하면 Windows 방화벽 기본 인바운드 정책이 **모든** 포트/프로토콜 차단이 됩니다. 기존 허용 규칙이 없는 사용자 지정/RDP/VPN/게임 포트는 인터넷에서 쓸 수 없게 되고, 기존 허용 규칙은 다른 국가를 통과시킬 수 있습니다(IPv6 포함). 제거하면 이전 기본 정책으로 복원 |
| 원격 도구 | AnyDesk / TeamViewer는 IT 지원을 위해 **기본 허용**, 체크 하나로 차단 가능 |

### 🌱 초보자 우선 설계

- 원클릭 설치 마법사, 중앙 고정 크기 창, 조용한 일본식 로딩
- 호흡등 모니터링: 로그를 읽지 않아도 보호가 보임
- 데스크톱 아이콘은 홈 대시보드, 서비스 중지 시 시작할지 확인.
  트레이등을 꺼도 서비스는 보호 지속. 서비스 중지와 제거는 메뉴에
  명확히 표시, Windows 설치된 앱에도 표시
- 대시보드는 기본 **실제로 127.0.0.1만 바인딩**합니다(이 PC만. 단순 접근 제어가 아님). 다른 PC 보기는 옵션 켜기+2FA 설정+**서비스 재시작** 후에만 모든 인터페이스에서 수신하고, 상대는 2FA 로그인 필수. 인터넷으로 포워딩 금지
- 설정: 초보자 구역 위, 고급 아래, 모든 컨트롤에 마우스 오버 힌트,
  **5개 언어**(English, 繁體中文, 简体中文, 日本語, 한국어)
  동일 내용 도움말, 그림, Q&A
- 설정을 열면 공인 IP와 LAN IP가 화이트리스트 칸에 자동 입력됩니다(삭제 가능, 자동 저장 없음). 언어 변경은 트레이·설정·모든 웹페이지에 즉시 적용, 재시작 불필요
- 현지 시간 일별 로그, 30일 보관
- 관리 페이지 선택적 TOTP 2FA
- 현대 도구가 버린 오래된 **Windows Server 2012**에서도 동작

### 📘 초보자 가이드 요약(모든 기능, 쉬운 말)

- **황금 규칙:** 내 IP를 먼저 허용 목록에, 두 번째 연결로 테스트, 예비 확보. 허용 목록/localhost/사설 LAN은 차단되지 않습니다.
- **호흡등:** 초록=감시 중, 빨강 10초=공격 차단, 노랑=문제, 보라=AI 봇이 미로에 갇힘. 트레이 아이콘을 닫아도 서비스는 안 멈춥니다.
- **로그인 방어:** RDP/Windows 4625, SQL 18456, OpenSSH. 10분 5회 실패 시 24시간 차단, 재범 연장. 선택 방화벽 차단.
- **가짜 문+가짜 AI:** 미사용 포트(Ollama 11434, LM Studio 1234, Gradio 7860, ComfyUI 8188, KoboldCpp 5001 포함)는 첫 노크에 차단. 실제 서비스는 건너뜁니다 — 실제 로컬 AI는 127.0.0.1 바인딩, 공개 금지.
- **웹/AI 점수+미로:** 크롤러, 스크립트, 비밀 파일 탐색, 숨은 링크, 헤더/행동/프롬프트 탐색 점수화(허용/챌린지/차단). 고확신 크롤러에게는 상한 있는 가짜 페이지를 천천히(보라등), 의심 브라우저에게는 작은 작업 증명. API/로컬/LAN/허용 목록 면제.
- **랜섬웨어 감시 파일:** 가짜 파일 변경 시 휴대폰 알림(webhook 설정 시). 탐지와 경보만, 감시 파일 편집 금지. 본인이 감시 파일을 지웠다면 설정에서 **"제가 직접 지웠어요"**를 누르세요. 누락을 잊고 새로 배치합니다. 랜섬웨어가 지웠을 수 있으면 누르지 마세요.
- **국가 잠금:** APNIC IPv4+IPv6, 내 IP/LAN 유지, 전체 차단 경고(기존 허용 규칙이 우회할 수 있음), 제거 시 이전 정책 복원. AnyDesk/TeamViewer 기본 허용, 체크 하나로 차단.
- **검사 도구:** 60초 점수 0–100과 읽기 전용 보안 검사(로컬 AI 포함 IPv4/IPv6 듀얼스택 포트, 프로세스, xp_cmdshell, 관리자, 시작, 작업, 서명, 자가 건강, `pfirewall.log` 드롭 로그 상태).
- **휴대폰 알림+주간 보고서:** Discord/Telegram/Slack webhook, 테스트 버튼, 차단/감시 파일/원격 로그인 즉시 알림, 미로 통계 포함 7일 보고서.
- **개인정보/대시보드/라이선스:** 추적 없음, 기록 30일 PC 내. 비밀(`admin_token`, 2FA 비밀, webhook)은 Windows에서 DPAPI 암호화해 `botguard.conf`에 저장(로컬 머신 범위, 제한은 SECURITY.md). 대시보드 기본은 실제로 127.0.0.1만. 다른 PC는 2FA+서비스 재시작, 포워딩 금지. 30일 체험. 1YR/PRO1/PRO3은 Gumroad나 BG2 키. ban.txt/unban.txt 빠른 파일.

### 🖼️ 스크린샷

![Bot Guard 커버](images/BotGuard-Gumroad-cover.png)
![3단계 보호](images/BotGuard-Gumroad-gallery-3steps.png)

### 💰 무료 vs Pro

- **30일 체험:** 전 기능
- **체험 후 무료:** 모니터링, 호흡등, 알림, 가짜 문 함정,
  수동 차단/해제, 보안 점검, 빠른 스캔, 도움말
- **Pro:** Windows 서비스 보호(PC 시작과 함께) + 공격 IP 방화벽
  자동 차단 + 휴대폰 주간 보고서

### 🔒 신뢰와 검증

Bot Guard는 비공개 소스이고 아직 서명되지 않았으며 관리자 권한이 필요합니다.
작성자를 믿지 말고 직접 검증하세요: v0.13.83 `BotGuard-Setup.exe`의
SHA256은 `de2789d775e3755d0f113c6cbfd3b091baf81bd4cf238a05dbab2cd9544599da`
(PowerShell에서 `certutil -hashfile .\BotGuard-Setup.exe SHA256`).
텔레메트리 없음. 외부 연결은 Gumroad 라이선스 확인, 설치/설정 열기/국가 잠금 적용 시 공인 IP 조회, 국가 잠금 적용 시 APNIC 목록, 직접 설정한 webhook뿐입니다. 네트워크 목록,
설치 시 변경 사항, 제거 시 삭제 항목, VM 검증 단계(Process Monitor /
Wireshark)는 [SECURITY.md](SECURITY.md#ko)를 보세요.

### ⚠️ 솔직한 한계

- IP 차단은 추측을 늦출 뿐. 강한 비밀번호, MFA, VPN, 업데이트,
  지원되는 Windows를 대체하지 않습니다.
- Server 2012는 지원 종료. 가능하면 인터넷에 직접 노출하지 마세요.
- 빠른 무결성 스캔과 0–100 점수는 빠르지만 얕습니다.
  실제 사고 후에는 완전한 백신/THOR 스캔을 하세요.
- 랜섬웨어 경보는 탐지와 알림만, 암호화 자체를 막지 않습니다. 백업하세요.
- 국가 잠금은 APNIC 아시아태평양 데이터를 쓰며 전역 기본 인바운드 차단을 설정합니다(기존 허용 규칙이 우회할 수 있음). PC 앞에서 테스트하고 콘솔 접근을 남기며, 제거로 이전 정책에 복원하세요. 동적 공인 IP가 바뀌면 원격 접근에서 잠길 수 있습니다.

[↑ 맨 위로](#-bot-guard)
