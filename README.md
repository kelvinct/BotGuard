# 🛡️ Bot Guard

[English](#english) | [繁體中文](#繁體中文) | [简体中文](#简体中文) | [日本語](#日本語) | [한국어](#한국어)

One README, five languages — click a language above to jump to that section. / 一份 README，五種語言 — 撳上面語言即刻跳去嗰段。

**[⬇️ Download v0.13.75 trial](https://github.com/kelvinct/BotGuard/releases/latest) · [🛒 Buy Pro US$19 / 30 / 59](https://popsoft.gumroad.com/l/pylir) · [🔒 Trust & verification](SECURITY.md)**

---

## English

**One-click protection for your Windows PC — AI bots, password guessing, port scans and ransomware alarms, with a breathing light so you can see you are protected.**

Windows 11 / Windows Server 2012 / 2012 R2 · 30-day free trial · single Setup exe, no runtime to install · English / 繁體中文 / 简体中文 / 日本語 / 한국어

Current version: **v0.13.75**

> ⚠️ Unsigned exe, so Windows SmartScreen will warn on first run
> (More info → Run anyway).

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
   Clicking the desktop icon opens the home dashboard; settings are in
   the tray menu.

### 🛡️ What it protects

| Threat | How Bot Guard answers |
|---|---|
| RDP / Administrator password guessing | Watches Windows failed logons (4625) in real time (~1s), SQL Server (18456) and OpenSSH; 5 failures → IP banned 24h, repeat offenders longer |
| AI crawlers & scrapers on your website/API | Built-in Axum web guard scores every request (GPTBot, ClaudeBot, secret-file probing, rate limits) |
| Port scanning | Fake-door trap ports (23, 5900, 6379…): anyone who knocks is banned instantly; /24 subnet ban for distributed scans |
| Hacker AI scanning for local AI services | **Fake AI trap**: fake Ollama / LM Studio / Gradio ports (11434 / 1234 / 7860) catch scanner AI — one knock and the IP is banned. Use fake AI to catch real hacker AI |
| Ransomware encrypting files | **Ransomware alarm (sentinel files)** in safe places (ProgramData, Public Documents/Desktop, install folder; your Documents/Desktop only if Defender Controlled Folder Access allows BotGuard.exe — Settings shows which are active), checked every 30s. If one is changed or deleted, your phone is alerted at once. Detect + alert only — your files are never touched or locked |
| "Is my PC safe?" | **60-second security score 0–100**: green 90+, amber 70–89, red under 70. Every deduction in plain words with a one-line fix. Quick check, not a full audit |
| "Is my PC already compromised?" | Security-check page: open ports, suspicious processes, admins, startup items, SQL xp_cmdshell, plus a THOR Lite-style system-file integrity scan that finishes in **seconds** (full THOR: 30 min–2 hr) |
| Attacks while you are away | Phone alerts (Discord / Telegram / Slack webhook) plus a **weekly security report** every 7 days: failed logins blocked, IPs banned, port scans, one-line verdict. "Send report now" button in Settings to preview |
| Whole countries knocking | **Countries allowed to connect**: pick e.g. Hong Kong + China (HK,CN) or Japan (JP); Bot Guard downloads the APNIC country list, converts ranges to CIDR and adds firewall rules with a quiet progress window. Your own IP is whitelisted first; Remove restores normal access |
| Remote tools | AnyDesk / TeamViewer **allowed by default** for IT support — one checkbox blocks them if you prefer |

### 🌱 Beginner-first design

- One-click setup wizard, centred fixed-size window, calm Japanese-style loading
- Breathing-light tray monitor: see protection working, no logs to read
- Desktop icon opens the home dashboard; if the service is stopped it asks
  whether to start it. Closing the tray light keeps the service protecting;
  Stop service and one-click Uninstall are clearly named in the tray menu,
  and Bot Guard also appears in Windows Installed Apps
- Dashboard can be viewed **from this PC only** by default; other
  computers are blocked. An option lets other computers on your network
  view it, and that requires 2FA
- Settings: beginner section first, advanced below, mouse-over hints on
  every control, all in **5 languages** (English, 繁體中文, 简体中文,
  日本語, 한국어) with equal-content help, diagrams and Q&A
- Opening Settings auto-fills your public + LAN IP into the whitelist
  field (removable, never auto-saved); changing language applies to
  tray, settings and every web page at once, no restart
- Daily log files in local time, kept 30 days
- Optional TOTP 2FA for admin pages
- Works on old **Windows Server 2012** that modern security tools dropped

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
SHA256 of v0.13.75 `BotGuard-Setup.exe` is `0b89ec93c3560973fb5efefe17619734a37cc16f139125c54069c9ee9c40fd14`
(check with `certutil -hashfile .\BotGuard-Setup.exe SHA256`).
No telemetry: the only outbound calls are Gumroad licence verification,
public-IP lookup at setup, the APNIC list if you apply the country lock,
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
- Country lock uses APNIC data for Asia-Pacific; test while physically
  at the PC, and keep the Remove button in mind for recovery.

[↑ Back to top](#-bot-guard)


---

## 繁體中文

**一鍵保護你部 Windows 電腦 — AI 機械人、密碼估測、端口掃描同勒索軟件警報，工作列呼吸燈俾你一眼知保護運行中。**

Windows 11 / Windows Server 2012 / 2012 R2 · 30 日免費試用 · 單一 Setup exe，唔使裝 runtime · English / 繁體中文 / 简体中文 / 日本語 / 한국어

目前版本：**v0.13.75**

> ⚠️ exe 未簽名，Windows SmartScreen 首次運行會警告
> （其他資訊 → 仍要執行）。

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
   琥珀＝有問題。撳桌面圖示開主頁儀表板，設定喺呼吸燈選單入。

### 🛡️ 保護啲乜

| 威脅 | Bot Guard 點應對 |
|---|---|
| RDP / Administrator 密碼估測 | 即時監察 Windows 登入失敗（4625，約 1 秒）、SQL Server（18456）同 OpenSSH；失敗 5 次封 IP 24 小時，慣犯封更耐 |
| 網站/API 嘅 AI 爬蟲同抓取 | 內置 Axum 網頁守衛為每個請求評分（GPTBot、ClaudeBot、探測秘密檔案、速率限制） |
| 端口掃描 | 捉賊假門（23、5900、6379…）：邊個敲門即刻封；分散掃描用 /24 子網封鎖 |
| 黑客 AI 掃描本地 AI 服務 | **假 AI 陷阱**：假 Ollama / LM Studio / Gradio 端口（11434 / 1234 / 7860）捉掃描 AI，敲一次就封 IP。用假 AI 捉真黑客 AI |
| 勒索軟件加密檔案 | **勒索軟件警報（哨兵檔案）**喺安全位置（ProgramData、公用文件／桌面、安裝資料夾；你嘅文件／桌面要 Defender 受控資料夾存取允許 BotGuard.exe 先用，設定會顯示邊啲啟用緊），每 30 秒檢查。俾人改或者刪，手機即刻收到警報。只偵測＋警報，永遠唔會掂或者鎖你檔案 |
| 「我部機安唔安全？」 | **60 秒安全評分 0–100**：90+ 綠、70–89 琥珀、70 以下紅。每項扣分用人話講明加一句修法。快速檢查，唔係全面審計 |
| 「我部機係咪已經中招？」 | 安全檢查頁：開放端口、可疑程序、管理員、啟動項目、SQL xp_cmdshell，加 THOR Lite 式系統檔案完整性掃描，**幾秒完成**（完整 THOR 要 30 分鐘–2 小時） |
| 你唔喺度時受攻擊 | 手機通知（Discord / Telegram / Slack webhook）加**每週安全報告**：封鎖登入失敗、封咗 IP、端口掃描、一句結論。設定有「即刻寄報告」掣預覽 |
| 成個國家嚟敲門 | **只准邊啲國家連入**：揀例如香港＋中國（HK,CN）或者日本（JP），下載 APNIC 國家名單轉 CIDR 入防火牆，安靜進度視窗。你自己 IP 先白名單，移除掣恢復正常 |
| 遠端工具 | AnyDesk / TeamViewer **預設允許**俾 IT 支援，一個勾選就可以封鎖 |

### 🌱 新手優先設計

- 一鍵安裝精靈，置中固定大小視窗，安靜日本風載入
- 呼吸燈監察：一眼知保護運行，唔使睇 log
- 桌面圖示開主頁儀表板，服務停咗會問啟唔啟動。關呼吸燈服務繼續保護；
  停止服務同解除安裝喺選單寫得清楚，亦喺 Windows 已安裝的應用程式出現
- 儀表板預設**只限本機查看**，其他電腦一律擋。選項可俾同網絡其他電腦查看，必須用 2FA
- 設定：新手區喺上面，進階喺下面，每個控制有滑鼠提示，
  **五種語言**（English、繁體中文、简体中文、日本語、한국어）
  說明內容一致，有圖解同問答
- 開設定會自動將你公用 IP＋區網 IP 填入白名單欄（可刪，唔會自動儲存）；轉語言即刻套用到呼吸燈、設定同所有網頁，唔使重啟
- 每日 log 本地時間，保留 30 日
- 管理頁可選 TOTP 2FA
- 支援現代工具已放棄嘅舊 **Windows Server 2012**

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
v0.13.75 `BotGuard-Setup.exe` 嘅 SHA256 係 `0b89ec93c3560973fb5efefe17619734a37cc16f139125c54069c9ee9c40fd14`
（PowerShell 行 `certutil -hashfile .\BotGuard-Setup.exe SHA256` 對）。
冇遙測：唯一外連係 Gumroad 授權驗證、安裝時公用 IP 查詢、套用國家鎖時嘅
APNIC 清單，同你自己設定嘅 webhook。完整網絡清單、安裝改咗乜、卸載刪乜、
VM 試用步驟（Process Monitor／Wireshark）見 [SECURITY.md](SECURITY.md#zh-tw)。

### ⚠️ 誠實限制

- 封 IP 只係拖慢估測，唔代替強密碼、MFA、VPN、更新同受支援 Windows。
- Server 2012 已停止支援，可以就唔好直接暴露互聯網。
- 快速完整性掃描同 0–100 評分快但淺，真出事後要跑完整防毒／THOR。
- 勒索警報只偵測同通知，唔會自己阻止加密，要備份。
- 國家鎖用 APNIC 亞太數據，喺部機面前先試，記住移除掣還原。

[↑ 返去頂部](#-bot-guard)


---

## 简体中文

**一键保护你的 Windows 电脑 — AI 机器人、密码猜测、端口扫描和勒索软件警报，任务栏呼吸灯让你一眼知道保护运行中。**

Windows 11 / Windows Server 2012 / 2012 R2 · 30 天免费试用 · 单一 Setup exe，无需安装 runtime · English / 繁體中文 / 简体中文 / 日本語 / 한국어

当前版本：**v0.13.75**

> ⚠️ exe 未签名，Windows SmartScreen 首次运行会警告
> （其他信息 → 仍要运行）。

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
   琥珀＝有问题。点桌面图标打开主页仪表板，设置在呼吸灯菜单里。

### 🛡️ 保护什么

| 威胁 | Bot Guard 如何应对 |
|---|---|
| RDP / Administrator 密码猜测 | 实时监测 Windows 登录失败（4625，约 1 秒）、SQL Server（18456）和 OpenSSH；失败 5 次封 IP 24 小时，惯犯封更久 |
| 网站/API 的 AI 爬虫和抓取 | 内置 Axum 网页守卫为每个请求评分（GPTBot、ClaudeBot、探测秘密文件、速率限制） |
| 端口扫描 | 捉贼假门（23、5900、6379…）：谁敲门立即封；分散扫描用 /24 子网封锁 |
| 黑客 AI 扫描本地 AI 服务 | **假 AI 陷阱**：假 Ollama / LM Studio / Gradio 端口（11434 / 1234 / 7860）捉扫描 AI，敲一次就封 IP。用假 AI 捉真黑客 AI |
| 勒索软件加密文件 | **勒索软件警报（哨兵文件）**在安全位置（ProgramData、公用文档／桌面、安装文件夹；你的文档／桌面要 Defender 受控文件夹存取允许 BotGuard.exe 才用，设置会显示哪些已启用），每 30 秒检查。被改或删，手机立即收到警报。只检测＋警报，永不碰或锁你的文件 |
| “我电脑安全吗？” | **60 秒安全评分 0–100**：90+ 绿、70–89 琥珀、70 以下红。每项扣分用人话说明加一句修法。快速检查，不是全面审计 |
| “我电脑已经中招了吗？” | 安全检查页：开放端口、可疑进程、管理员、启动项、SQL xp_cmdshell，加 THOR Lite 式系统文件完整性扫描，**几秒完成**（完整 THOR 要 30 分钟–2 小时） |
| 你不在时受攻击 | 手机通知（Discord / Telegram / Slack webhook）加**每周安全报告**：封锁登录失败、封了的 IP、端口扫描、一句结论。设置有“立即寄报告”按钮预览 |
| 整个国家来敲门 | **只准哪些国家连入**：选例如香港＋中国（HK,CN）或日本（JP），下载 APNIC 国家名单转 CIDR 入防火墙，安静进度窗口。你自己 IP 先白名单，移除按钮恢复正常 |
| 远程工具 | AnyDesk / TeamViewer **默认允许**给 IT 支持，一个勾选就可以封锁 |

### 🌱 新手优先设计

- 一键安装向导，居中固定大小窗口，安静日式加载
- 呼吸灯监测：一眼知道保护运行，无需看 log
- 桌面图标打开主页仪表板，服务停了会问是否启动。关呼吸灯服务继续保护；
  停止服务和卸载在菜单写得清楚，也在 Windows 已安装的应用中出现
- 仪表板默认**只限本机查看**，其他电脑一律挡。选项可让同网络其他电脑查看，必须用 2FA
- 设置：新手区在上面，进阶在下面，每个控件有鼠标提示，
  **五种语言**（English、繁體中文、简体中文、日本語、한국어）
  说明内容一致，有图解和问答
- 打开设置会自动将你的公用 IP＋局域网 IP 填入白名单栏（可删，不会自动保存）；切换语言立即应用到呼吸灯、设置和所有网页，无需重启
- 每日 log 本地时间，保留 30 天
- 管理页可选 TOTP 2FA
- 支持现代工具已放弃的旧 **Windows Server 2012**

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
v0.13.75 `BotGuard-Setup.exe` 的 SHA256 是 `0b89ec93c3560973fb5efefe17619734a37cc16f139125c54069c9ee9c40fd14`
（PowerShell 运行 `certutil -hashfile .\BotGuard-Setup.exe SHA256` 对照）。
无遥测：唯一外连是 Gumroad 授权验证、安装时公用 IP 查询、应用国家锁时的
APNIC 清单，和你自己设置的 webhook。完整网络清单、安装改了什么、卸载删什么、
VM 试用步骤（Process Monitor／Wireshark）见 [SECURITY.md](SECURITY.md#zh-cn)。

### ⚠️ 诚实限制

- 封 IP 只是拖慢猜测，不代替强密码、MFA、VPN、更新和受支持的 Windows。
- Server 2012 已停止支持，能避免就不要直接暴露互联网。
- 快速完整性扫描和 0–100 评分快但浅，真出事后要跑完整杀毒／THOR。
- 勒索警报只检测和通知，不会自己阻止加密，要备份。
- 国家锁用 APNIC 亚太数据，在电脑面前先试，记住移除按钮恢复。

[↑ 回到顶部](#-bot-guard)


---

## 日本語

**ワンクリックで Windows PC を保護 — AI ボット、パスワード総当たり、ポートスキャン、ランサムウェア警報。タスクトレイの呼吸ライトで監視中が見えます。**

Windows 11 / Windows Server 2012 / 2012 R2 · 30日無料トライアル · Setup exe 1つ、ランタイム不要 · English / 繁體中文 / 简体中文 / 日本語 / 한국어

現在のバージョン：**v0.13.75**

> ⚠️ 未署名 exe のため、初回は Windows SmartScreen が警告します
> （詳細情報 → 実行）。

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
   赤＝攻撃をブロック、琥珀＝問題あり。デスクトップアイコンで
   ホームダッシュボード、設定はトレイメニューから。

### 🛡️ 何を守るか

| 脅威 | Bot Guard の対応 |
|---|---|
| RDP / Administrator パスワード総当たり | Windows ログイン失敗（4625）をリアルタイム（約1秒）、SQL Server（18456）、OpenSSH も監視。5回失敗で IP を24時間ブロック、常習者はさらに長く |
| Webサイト/API の AI クローラー・スクレイピング | 内蔵 Axum Web ガードが全リクエストを採点（GPTBot、ClaudeBot、秘密ファイル探索、レート制限） |
| ポートスキャン | 偽ドアの罠ポート（23、5900、6379…）：ノックした者は即ブロック。分散スキャンには /24 サブネットブロック |
| ローカル AI サービスを狙うハッカー AI | **偽 AI トラップ**：偽 Ollama / LM Studio / Gradio ポート（11434 / 1234 / 7860）でスキャナー AI を捕捉、1回で IP ブロック。偽 AI で本物のハッカー AI を捕る |
| ランサムウェアの暗号化 | **ランサムウェア警報（番兵ファイル）**を安全な場所（ProgramData、パブリック ドキュメント／デスクトップ、インストールフォルダー。ドキュメント／デスクトップは Defender のコントロールされたフォルダーアクセスが BotGuard.exe を許可した場合のみ、設定に有効な番兵を表示）に配置、30秒ごとに確認。変更・削除でスマホへ即通知。検知＋通知のみ、ファイルには触れません |
| 「この PC は安全？」 | **60秒セキュリティスコア 0–100**：90+ 緑、70–89 琥珀、70未満 赤。減点理由と直し方を平易な言葉で表示。クイックチェックであり完全監査ではありません |
| 「もう侵害されている？」 | セキュリティチェックページ：開いたポート、怪しいプロセス、管理者、スタートアップ、SQL xp_cmdshell、THOR Lite 式システムファイル整合性スキャンが**数秒**で完了（完全 THOR は30分–2時間） |
| 不在時の攻撃 | スマホ通知（Discord / Telegram / Slack webhook）と**週間セキュリティレポート**：ブロックしたログイン失敗、ブロック IP、ポートスキャン、一言の判定。設定の「今すぐレポート送信」でプレビュー |
| 国全体からのノック | **接続を許可する国**：例 香港＋中国（HK,CN）や日本（JP）を選択。APNIC 国リストをダウンロードし CIDR に変換してファイアウォール規則を追加、静かな進捗ウィンドウ表示。自分の IP を先に許可、削除ボタンで復旧 |
| リモートツール | AnyDesk / TeamViewer は IT サポートのため**既定で許可**、チェック1つでブロック可能 |

### 🌱 初心者優先の設計

- ワンクリックセットアップ、中央固定サイズウィンドウ、静かな日本風ローディング
- 呼吸ライト監視：ログを読まなくても保護が見える
- デスクトップアイコンでホームダッシュボード、サービス停止時は
  起動するか確認。トレイライトを閉じてもサービスは保護継続。
  サービス停止とアンインストールはメニューに明記、
  Windows インストール済みアプリにも表示
- ダッシュボードは既定で**この PC からのみ表示可能**で、他 PC はブロックされます。同ネットワークの他 PC 表示オプションは 2FA 必須
- 設定：初心者セクションが上、高度設定が下、全コントロールに
  マウスオーバーヒント、**5言語**（English、繁體中文、简体中文、
  日本語、한국어）で同内容ヘルプ、図解、Q&A
- 設定を開くと公開 IP と LAN IP がホワイトリスト欄に自動入力されます（削除可能、自動保存なし）。言語変更はトレイ・設定・全 Web ページに即時反映、再起動不要
- ローカル時刻の日次ログ、30日保持
- 管理ページに任意の TOTP 2FA
- 現代ツールが見捨てた古い **Windows Server 2012** でも動作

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
のではなく、自分で検証してください：v0.13.75 `BotGuard-Setup.exe` の
SHA256 は `0b89ec93c3560973fb5efefe17619734a37cc16f139125c54069c9ee9c40fd14`
（PowerShell で `certutil -hashfile .\BotGuard-Setup.exe SHA256`）。
テレメトリなし。外部通信は Gumroad ライセンス確認、セットアップ時の
公開 IP 照会、国ロック適用時の APNIC リスト、自分で設定した webhook のみ。
ネットワーク一覧、インストールの変更点、アンインストールで消えるもの、
VM 検証手順（Process Monitor／Wireshark）は [SECURITY.md](SECURITY.md#ja) へ。

### ⚠️ 正直な制限

- IP ブロックは総当たりを遅らせるだけ。強力なパスワード、MFA、VPN、
  更新、サポート中 Windows の代わりにはなりません。
- Server 2012 はサポート終了。可能ならインターネットに直接さらさないでください。
- クイック整合性スキャンと 0–100 スコアは速いが浅い。
  実際の事故後は完全なアンチウイルス／THOR スキャンを。
- ランサムウェア警報は検知と通知のみで暗号化自体は止めません。バックアップを。
- 国ロックは APNIC アジア太平洋データ使用。PC の前でテストし、
  復旧用の削除ボタンを覚えておいてください。

[↑ トップへ戻る](#-bot-guard)


---

## 한국어

**원클릭으로 Windows PC 보호 — AI 봇, 비밀번호 추측, 포트 스캔, 랜섬웨어 경보. 작업 표시줄 호흡등으로 모니터링 상태를 보여줍니다.**

Windows 11 / Windows Server 2012 / 2012 R2 · 30일 무료 체험 · Setup exe 하나, 런타임 불필요 · English / 繁體中文 / 简体中文 / 日本語 / 한국어

현재 버전: **v0.13.75**

> ⚠️ 서명되지 않은 exe라 첫 실행 시 Windows SmartScreen이 경고합니다
> (추가 정보 → 실행).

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
   빨강=공격 차단, 황색=문제. 데스크톱 아이콘은 홈 대시보드,
   설정은 트레이 메뉴에서.

### 🛡️ 무엇을 지키나

| 위협 | Bot Guard 대응 |
|---|---|
| RDP / Administrator 비밀번호 추측 | Windows 로그인 실패(4625) 실시간(약 1초), SQL Server(18456), OpenSSH 감시. 5회 실패 시 IP 24시간 차단, 상습자는 더 길게 |
| 웹사이트/API AI 크롤러·스크래핑 | 내장 Axum 웹 가드가 모든 요청 채점 (GPTBot, ClaudeBot, 비밀 파일 탐색, 속도 제한) |
| 포트 스캔 | 가짜 문 함정 포트(23, 5900, 6379…): 노크한 자 즉시 차단. 분산 스캔에는 /24 서브넷 차단 |
| 로컬 AI 서비스를 노리는 해커 AI | **가짜 AI 함정**: 가짜 Ollama / LM Studio / Gradio 포트(11434 / 1234 / 7860)로 스캐너 AI 포착, 한 번에 IP 차단. 가짜 AI로 진짜 해커 AI를 잡습니다 |
| 랜섬웨어 암호화 | **랜섬웨어 경보(감시 파일)**를 안전한 위치(ProgramData, 공용 문서/바탕화면, 설치 폴더. 문서/바탕화면은 Defender 제어된 폴더 액세스가 BotGuard.exe를 허용할 때만, 설정에 활성 항목 표시)에 두고 30초마다 확인. 변경·삭제 시 휴대폰 즉시 알림. 탐지+알림만, 파일은 건드리지 않습니다 |
| "이 PC 안전한가?" | **60초 보안 점수 0–100**: 90+ 녹색, 70–89 황색, 70 미만 빨강. 감점 이유와 수정법을 쉬운 말로 표시. 빠른 점검이며 완전 감사가 아닙니다 |
| "이미 침해됐나?" | 보안 점검 페이지: 열린 포트, 수상한 프로세스, 관리자, 시작 항목, SQL xp_cmdshell, THOR Lite식 시스템 파일 무결성 스캔이 **수 초** 완료 (완전 THOR 30분–2시간) |
| 부재 중 공격 | 휴대폰 알림(Discord / Telegram / Slack webhook)과 **주간 보안 보고서**: 차단한 로그인 실패, 차단 IP, 포트 스캔, 한 줄 판정. 설정의 "지금 보고서 보내기"로 미리보기 |
| 나라 전체의 노크 | **접속 허용 국가**: 예 홍콩+중국(HK,CN)이나 일본(JP) 선택. APNIC 국가 목록 다운로드해 CIDR로 변환, 방화벽 규칙 추가, 조용한 진행 창 표시. 자기 IP 먼저 허용, 제거 버튼으로 복구 |
| 원격 도구 | AnyDesk / TeamViewer는 IT 지원을 위해 **기본 허용**, 체크 하나로 차단 가능 |

### 🌱 초보자 우선 설계

- 원클릭 설치 마법사, 중앙 고정 크기 창, 조용한 일본식 로딩
- 호흡등 모니터링: 로그를 읽지 않아도 보호가 보임
- 데스크톱 아이콘은 홈 대시보드, 서비스 중지 시 시작할지 확인.
  트레이등을 꺼도 서비스는 보호 지속. 서비스 중지와 제거는 메뉴에
  명확히 표시, Windows 설치된 앱에도 표시
- 대시보드는 기본 **이 PC에서만 볼 수 있고** 다른 PC는 차단됩니다. 같은 네트워크 다른 PC 보기 옵션은 2FA 필수
- 설정: 초보자 구역 위, 고급 아래, 모든 컨트롤에 마우스 오버 힌트,
  **5개 언어**(English, 繁體中文, 简体中文, 日本語, 한국어)
  동일 내용 도움말, 그림, Q&A
- 설정을 열면 공인 IP와 LAN IP가 화이트리스트 칸에 자동 입력됩니다(삭제 가능, 자동 저장 없음). 언어 변경은 트레이·설정·모든 웹페이지에 즉시 적용, 재시작 불필요
- 현지 시간 일별 로그, 30일 보관
- 관리 페이지 선택적 TOTP 2FA
- 현대 도구가 버린 오래된 **Windows Server 2012**에서도 동작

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
작성자를 믿지 말고 직접 검증하세요: v0.13.75 `BotGuard-Setup.exe`의
SHA256은 `0b89ec93c3560973fb5efefe17619734a37cc16f139125c54069c9ee9c40fd14`
(PowerShell에서 `certutil -hashfile .\BotGuard-Setup.exe SHA256`).
텔레메트리 없음. 외부 연결은 Gumroad 라이선스 확인, 설치 시 공인 IP 조회,
국가 잠금 적용 시 APNIC 목록, 직접 설정한 webhook뿐입니다. 네트워크 목록,
설치 시 변경 사항, 제거 시 삭제 항목, VM 검증 단계(Process Monitor /
Wireshark)는 [SECURITY.md](SECURITY.md#ko)를 보세요.

### ⚠️ 솔직한 한계

- IP 차단은 추측을 늦출 뿐. 강한 비밀번호, MFA, VPN, 업데이트,
  지원되는 Windows를 대체하지 않습니다.
- Server 2012는 지원 종료. 가능하면 인터넷에 직접 노출하지 마세요.
- 빠른 무결성 스캔과 0–100 점수는 빠르지만 얕습니다.
  실제 사고 후에는 완전한 백신/THOR 스캔을 하세요.
- 랜섬웨어 경보는 탐지와 알림만, 암호화 자체를 막지 않습니다. 백업하세요.
- 국가 잠금은 APNIC 아시아태평양 데이터 사용. PC 앞에서 테스트하고
  복구용 제거 버튼을 기억하세요.

[↑ 맨 위로](#-bot-guard)
