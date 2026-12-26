# Bot Guard — Security & Trust / 安全與信任 / 安全与信任 / セキュリティと信頼 / 보안과 신뢰

**[English](#en) · [繁體中文](#zh-tw) · [简体中文](#zh-cn) · [日本語](#ja) · [한국어](#ko)**

---

<a id="en"></a>

## English

Bot Guard is **closed-source and not code-signed yet**. It asks for
administrator rights, installs a Windows service, and can change Windows
Firewall rules — so you are right to ask questions before installing it.
This page lists exactly what it does, so you can verify it yourself
instead of taking the author's word for it. If anything below does not
match what you observe, do not install it, and please report it.

**Safest first step:** use the 30-day trial in a virtual machine or on a
non-critical PC first, and watch it with Process Monitor / Wireshark
(steps below) before putting it on a production machine.

### Verify the file you downloaded (SHA256)

Current release: **v0.13.83**, `BotGuard-Setup.exe` (3,193,856 bytes)

```
SHA256  de2789d775e3755d0f113c6cbfd3b091baf81bd4cf238a05dbab2cd9544599da
```

**v0.13.82 hardening (honest limits):** the exe runs asInvoker — UAC appears only for setup, service control, Settings save when the config is not writable, country-lock apply/remove and uninstall. Licence/trial records are HMAC-protected by a random machine secret (DPAPI-encrypted in ProgramData): hand-editing `botguard.conf` to claim Pro, copying records to another PC, or editing trial dates no longer works, and existing legit users migrate automatically. This does **not** stop someone who already runs code/admin on your PC (they can patch the exe or delete ProgramData) — no local licence check can. Dashboard/admin pages refuse public Host names (DNS-rebinding) and cross-site POSTs (CSRF), so use `localhost`/IP address, not a DDNS hostname, for the dashboard. Uninstall restores your previous default inbound firewall policy before removing BotGuard rules; ProgramData activation/trial state is kept so reinstall cannot reset the trial/seat.

On Windows, open PowerShell in the folder where you downloaded it:

```powershell
certutil -hashfile .\BotGuard-Setup.exe SHA256
```

The printed hash must match the one above exactly. If it does not, the
file was changed or corrupted — delete it and download again from the
official GitHub Release or Gumroad page only.

> Note: the hash is published by the same author as the program, so it
> proves the file is the one the author released — not that the program
> is harmless. That is what the VM test below is for.

### VirusTotal

- VirusTotal report for v0.13.83: **(link to be added by the author —
  upload `BotGuard-Setup.exe` at https://www.virustotal.com, then paste
  the analysis URL here and in the GitHub Release notes)**
- You can also upload your downloaded copy yourself; its SHA256 should
  match the hash above, which means you are looking at the same file.
- Expect some heuristic detections: an unsigned program that installs a
  service and edits firewall rules looks suspicious to scanners by
  design. Judge the report by *which* engines flag it and why, not only
  the count.

### If your browser or antivirus flags it (false positives)

Why it happens: Bot Guard is **unsigned**, each release is a **new hash**
with no reputation, it arrives via **browser download**, and it
legitimately installs a **Windows service**, edits **firewall rules**
and runs plain **PowerShell** commands. Heuristic scanners flag that
combination even for honest software. v0.13.83 removed legacy
PowerShell arguments scanners often flag (internal commands now use
only `-NoProfile -NonInteractive -Command`) and reworded help text,
without hiding or obfuscating anything. Honest limit: **nobody can
guarantee** a scanner will not flag an unsigned new file.

Do this, in order:

1. **Verify SHA256** (above) and download only from the official
   GitHub Release or Gumroad page. Hash mismatch = delete, do not run.
2. **Browser blocked it:** Chrome/Edge Downloads → **Keep**, then
   verify the hash before running.
3. **SmartScreen:** More info → Run anyway, only after the hash matches.
4. **VirusTotal:** upload your copy at https://www.virustotal.com,
   confirm the SHA256 shown equals the published hash, and judge
   *which* engines flag it and why — generic/heuristic names on a new
   unsigned file are expected; a specific malware family name is not.
5. **Tell the seller** the antivirus name + detection name + hash.
   The developer then submits the file to Microsoft Defender as a
   false positive (software-developer submission:
   https://www.microsoft.com/en-us/wdsi/filesubmission) and appeals
   to each flagging vendor's false-positive form with the hash,
   product page and VirusTotal link.
6. **Long term:** code signing (planned once sales cover the
   certificate) plus download reputation on a stable signed hash is
   what makes these warnings fade. Until then, steps 1-4 are the
   verification path — never disable your antivirus to install.

### Network behaviour — the complete list

Bot Guard has **no telemetry, no analytics, no update check, and no
author server**. Logs, bans and settings stay on your PC. Outbound
connections happen only in these cases:

| When | Where | What is sent |
|---|---|---|
| You enter a Gumroad licence key, and about once a week afterwards while online (at least one successful check every 45 days) | `https://api.gumroad.com/v2/licenses/verify` | Product ID + your licence key, to verify plan/seats/refund status |
| Setup, opening Settings, or "Use my current IP" | `https://api.ipify.org`, then `https://icanhazip.com`, then `https://ifconfig.me/ip` (first that answers) | Nothing but the request; the reply is your public IP, used to pre-fill your whitelist |
| You press Apply on "Countries allowed to connect" | `https://ftp.apnic.net/stats/apnic/delegated-apnic-latest` | Nothing but the request; downloads the public APNIC IP-range list |
| You configured a phone-alert webhook yourself | The exact `https://` webhook URL you pasted (Discord/Telegram/Slack) | Alert text: ban/scan events, canary alarm, weekly report summary. Empty field = nothing is ever sent |
| You click Buy / Renew | `https://popsoft.gumroad.com/l/pylir` in your browser | Normal web page visit |

Everything else is local:

- The dashboard listens on port 3000 (falls forward to 3020 if taken)
  and **truly binds 127.0.0.1 only by default** — this PC only, not
  merely access-controlled, so other PCs cannot even connect.
  Viewing from another PC is an explicit Settings option: only after
  you enable it **and** set up 2FA **and restart the service** does
  it bind all interfaces, and the other PC must pass 2FA login
  (without 2FA it stays on 127.0.0.1). Never port-forward this port
  to the internet.

- Fake-door trap ports (default 23, 2323, 5900, 6379, 9200, 11211,
  2375, 27017, plus fake AI ports 11434, 1234, 7860, 8188 (ComfyUI), 5001 (KoboldCpp)) listen for
  scanners; a port already used by a real service is skipped.
- Login monitoring reads the local Windows Security event log
  (4625/4624, SQL 18456, OpenSSH) — it does not send it anywhere.

- Anti-AI web guard (same dashboard port, local only): requests are
  scored from crawler/secret-file/rate signals, a per-install hidden
  honeypot link, header/UA mismatches (capped; missing headers alone
  never ban), sub-second behaviour, and strong prompt-injection
  probes (never decisive alone) into allow / challenge / block.
  High-confidence scrapers may receive **bounded** fake maze pages
  slowly (defaults: depth 6, 64 pages; clamped depth 1–8, pages
  8–256, page <8 KB, terminal page ends the maze; tarpit hold
  5–120s, concurrent 1–64, per-IP cap 2, signed tokens). Suspicious
  browsers may get a small SHA-256 proof-of-work check (difficulty
  12–20, default 16; signed 10-minute challenge, 30-minute proof
  cookie, no tracking cookie). Localhost/LAN/whitelist/API traffic
  is exempt. Nothing here connects out.

### What install changes on your PC

- Copies itself to `%ProgramFiles%\BotGuard\BotGuard.exe`; settings
  (`botguard.conf`), ban lists and daily logs (kept 30 days) live in
  the same folder.
- Installs the **BotGuard** Windows service (auto-start, LocalSystem)
  so protection runs before logon.
- Desktop + Start Menu shortcut "Bot Guard"; Startup shortcut
  "Bot Guard Monitor" for the tray breathing light.
- Registry: only
  `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\BotGuard`
  (so it appears in Installed Apps).
- Enables Windows Firewall dropped-connection logging
  (`pfirewall.log`, IPv4 and IPv6) for port-scan / decoy / subnet
  detection; Bot Guard verifies/re-enables it at startup and the
  security check warns if the log is missing/empty.
- Firewall rules it may create, all named with the `BotGuard` prefix so
  you can audit them in Windows Defender Firewall: `BotGuard Ban <IP>`,
  `BotGuard Blacklist …`, `BotGuard Block AnyDesk/TeamViewer …` (only
  if you tick that option; remote tools are allowed by default), and
  `BotGuard GeoAllow …` (only if you apply the country lock).
  **Country-lock warning:** applying sets the default inbound policy
  to Block for **all** ports/protocols (not just the listed ports),
  after saving your previous policy and preserving your own IP/LAN
  (APNIC IPv4 **and IPv6** ranges for every listed country).
  Custom/RDP/VPN/game ports without an existing allow rule will stop
  working from the internet; **existing allow rules stay and can
  still let other countries reach a port, including over IPv6** —
  review them yourself. A changed dynamic public IP can lock remote
  access out. Remove restores your previous default policy (and
  keeps own-IP/LAN lifelines if restoring fails).
- Ransomware canary: creates `BotGuard-哨兵檔案-do-not-edit.txt`
  sentinel files in safe places (install folder,
  `%ProgramData%\BotGuard\canary`, Public Documents/Desktop), and in
  your Documents/Desktop only when Windows Defender Controlled
  Folder Access is off or BotGuard.exe is an allowed app — it asks
  Defender first (`Get-MpPreference`) and never attempts a write
  Defender would block, so it does not appear in Windows Security
  protection history. Settings shows which sentinels are active.
  Checked every 30 seconds. Detect-and-alert only; it never
  modifies your other files.
  If YOU deleted a sentinel yourself, press **"I deleted it myself"** in Settings — Bot Guard forgets the missing file and plants a fresh one. If ransomware may have deleted it, do not press it.
- Secrets in `botguard.conf` (`admin_token`, `two_factor_secret`,
  `alert_webhook`) are stored **DPAPI-encrypted** on Windows
  (`dpapi1:<base64>`; legacy plaintext is migrated on load, and
  every save re-encrypts). DPAPI uses **local-machine scope** —
  necessary because the settings GUI runs as you while the service
  runs as LocalSystem. Honest limit: any process/user **on this
  PC** that can read `botguard.conf` can also decrypt it; what it
  stops is a copied file / backup / stolen disk image being useful
  on **another** PC. Moving the config to a new PC means
  re-entering these three secrets there (an undecryptable value is
  treated as unset, never as a usable secret). If DPAPI itself
  fails, the value is stored unencrypted that save and a warning
  is logged.
- `%ProgramData%\BotGuard\` holds small licence records: trial start,
  a clock-rollback guard timestamp, and per-key activation records
  (key hash + machine fingerprint — never the key itself), so
  uninstall/reinstall on the same PC does not reset the trial or burn
  another licence seat.

### Uninstall — what is removed, what remains

Tray menu → Uninstall, or Windows Settings → Installed Apps → Bot
Guard. It stops and deletes the service, deletes **all** firewall rules
whose name starts with `BotGuard`, removes the registry entry,
shortcuts and the install folder (settings, logs, bans). Firewall cleanup deletes only validated exact rule names with the prefixes `BotGuard Ban `, `BotGuard Blacklist `, `BotGuard GeoAllow ` and `BotGuard Block ` — it does not delete other vendors' rules, and by itself it does **not** restore a country-lock default inbound Block policy (see below).

Honestly, these remain and you may delete them by hand:

- The canary sentinel files listed above (harmless text files).
- `%ProgramData%\BotGuard\` licence/trial records (by design, so the
  trial cannot be reset by reinstalling; delete the folder if you
  want them gone).
- Firewall dropped-connection logging stays enabled (a standard
  Windows setting; turn it off in Windows Defender Firewall if you
  want it back).
- Uninstall removes both Startup shortcut
  names ("Bot Guard Monitor.lnk" and the old "BotGuard.lnk"),
  per-user and all-users.
- If you applied the country lock, press its Remove button **before**
  uninstalling so your previous default inbound policy is restored
  first; uninstall alone deletes the GeoAllow rules but leaves a
  default inbound Block policy in place.

### Try it in a VM and watch it yourself

1. Install Windows 11 (or Server 2012 R2) in a VM, snapshot it.
2. Download `BotGuard-Setup.exe`, verify the SHA256 above, then run it
   and press the one install button.
3. **Process Monitor** (Sysinternals): filter Process Name is
   `BotGuard.exe`. You should see writes only under
   `%ProgramFiles%\BotGuard`, `%ProgramData%\BotGuard`, the sentinel
   files, shortcuts, and the one Uninstall registry key.
4. **Wireshark**: capture during install and idle running. Expected
   external traffic is only the public-IP lookup at setup; after that,
   silence — unless you add a licence key (Gumroad), a webhook, or
   apply the country lock (APNIC), exactly as listed above.
5. Check Windows Defender Firewall: every rule Bot Guard created
   starts with `BotGuard`.
6. Uninstall from Installed Apps and confirm the service, rules,
   shortcuts and folder are gone.

### Honest notes

- **Unsigned:** Windows SmartScreen will warn ("More info → Run
  anyway"). A signing certificate costs real money before first
  revenue; the plan is to sign once sales cover it. Until then the
  hash + VirusTotal + VM test above are the verification path.
- **Closed source:** you cannot audit the code. The behaviour list
  above is written to be checkable from outside; if observed behaviour
  ever contradicts it, treat that as a bug or a breach and say so.
- Bot Guard blocks password guessing; it does not replace strong
  passwords, MFA, VPN, patching, or a supported Windows version.

### Reporting a security issue

Please contact the seller through the Gumroad product page with your
order email. Never post a licence key publicly.

[↑ Back to top](#bot-guard--security--trust--安全與信任--安全与信任--セキュリティと信頼--보안과-신뢰)

---

<a id="zh-tw"></a>

## 繁體中文

Bot Guard **而家係閉源、未有程式碼簽名**。佢會要求管理員權限、安裝
Windows 服務，同埋可以改 Windows 防火牆規則——所以安裝之前有疑問係
完全合理。呢頁逐項列明佢做乜，等你可以自己驗證，唔使淨係信作者講。
如果下面任何一項同你觀察到嘅唔同，唔好安裝，並請報告。

**最穩妥第一步：** 先喺虛擬機或者非關鍵電腦用 30 日試用，用
Process Monitor／Wireshark 觀察（步驟見下），確認行為同描述一致，
先考慮放上正式運作嘅機器。

### 驗證下載檔案（SHA256）

目前版本：**v0.13.83**，`BotGuard-Setup.exe`（3,193,856 bytes）

```
SHA256  de2789d775e3755d0f113c6cbfd3b091baf81bd4cf238a05dbab2cd9544599da
```

**v0.13.82 加固（誠實限制）：** exe 以 asInvoker 運行——只有安裝、服務控制、設定檔不可寫時儲存設定、國家鎖定套用/移除、解除安裝先彈 UAC。授權/試用紀錄由隨機機器密鑰 HMAC 保護（ProgramData 內 DPAPI 加密）：手改 `botguard.conf` 冒充 Pro、複製紀錄去另一部機、改試用日期都唔再得；現有合法用戶自動遷移。呢個**唔能夠**阻止已經喺你部機執行程式/管理員嘅人（佢可以改 exe 或刪 ProgramData）——任何本地授權檢查都做唔到。儀表板/管理頁拒絕公開 Host 名（DNS rebinding）同跨站 POST（CSRF），所以儀表板要用 `localhost`/IP，唔好用 DDNS 主機名。解除安裝會先還原你之前嘅預設入站防火牆政策，先刪 BotGuard 規則；ProgramData 啟用/試用狀態會保留，重裝唔可以重置試用/名額。

喺 Windows，喺下載檔案所在資料夾開 PowerShell：

```powershell
certutil -hashfile .\BotGuard-Setup.exe SHA256
```

顯示嘅哈希必須同上面完全相同。如果唔同，檔案俾人改過或者損壞咗——
刪走佢，只可以由官方 GitHub Release 或者 Gumroad 頁面重新下載。

> 注意：哈希係由程式作者本人公佈，所以佢只證明檔案係作者發佈嗰個，
> 唔證明程式無害。嗰部分要靠下面嘅 VM 試用驗證。

### VirusTotal

- v0.13.83 嘅 VirusTotal 報告：**（連結待作者補上——喺
  https://www.virustotal.com 上載 `BotGuard-Setup.exe`，再將分析
  URL 貼喺呢度同 GitHub Release 說明）**
- 你亦可以自己上載下載返嚟嗰份；SHA256 應該同上面相同，即係你睇緊
  同一個檔案。
- 預期會有部分啟發式偵測：一個未簽名、會安裝服務同改防火牆規則嘅
  程式，本身就會令掃描器覺得可疑。判斷報告時睇*邊啲*引擎標記同
  原因，唔好淨係睇數量。

### 如果瀏覽器或者防毒標記佢（誤判）

點解會咁：Bot Guard **未簽名**、每個版本都係**新 hash** 冇信譽紀錄、
經**瀏覽器下載**，而且真係會安裝 **Windows 服務**、改**防火牆規則**、
行明文 **PowerShell** 指令。呢個組合正正係啟發式掃描器最易標記嘅，
老實軟件都一樣。v0.13.83 已移除掃描器常標記嘅舊 PowerShell 參數
（內部指令而家只用 `-NoProfile -NonInteractive -Command`），說明文字
亦已改寫，冇隱藏或者混淆任何嘢。老實講：**冇人可以保證**掃描器
唔會標記一個未簽名嘅新檔案。

順序咁做：

1. **核對 SHA256**（上面），只喺官方 GitHub Release 或者 Gumroad 下載。
   Hash 唔啱就刪，唔好運行。
2. **瀏覽器阻擋下載：** Chrome/Edge 下載頁揀**保留**，之後先核對 hash。
3. **SmartScreen：** 其他資訊 → 仍要執行，只限 hash 啱咗之後。
4. **VirusTotal：** 喺 https://www.virustotal.com 上載你嗰份，確認顯示
   嘅 SHA256 同已發布嘅一樣；睇*邊啲*引擎標記同原因，唔好淨睇數目——
   新未簽名檔案有 generic/heuristic 名稱係預期之內，具體惡意軟件
   家族名稱就唔係。
5. **話俾賣家知**防毒名稱＋偵測名稱＋hash。開發者會向 Microsoft
   Defender 提交誤判（軟件開發者提交：
   https://www.microsoft.com/en-us/wdsi/filesubmission），並向每個
   標記嘅廠商嘅誤判表格申訴，附 hash、產品頁同 VirusTotal 連結。
6. **長遠：** 程式碼簽名（銷售足以支付證書成本就會做）加穩定簽名 hash
   嘅下載信譽，先會令警告慢慢消失。喺嗰之前，第 1-4 步就係驗證方法
   ——千祈唔好為安裝而關閉防毒。

### 網絡行為——完整清單

Bot Guard **冇遙測、冇分析追蹤、冇更新檢查、冇作者伺服器**。記錄、
封鎖名單同設定都留喺你部電腦。只會喺以下情況向外連線：

| 幾時 | 去邊度 | 送出乜 |
|---|---|---|
| 輸入 Gumroad 授權碼，同之後上網時大約每星期一次（至少每 45 日成功複查一次） | `https://api.gumroad.com/v2/licenses/verify` | 產品 ID＋你嘅授權碼，用嚟驗證計劃／座位／退款狀態 |
| 安裝、打開設定，或者「用我目前 IP」 | `https://api.ipify.org`，其次 `https://icanhazip.com`，其次 `https://ifconfig.me/ip`（邊個先答用邊個） | 只係請求本身；回覆係你嘅公用 IP，用嚟預填白名單 |
| 撳「只准邊啲國家連入」嘅套用 | `https://ftp.apnic.net/stats/apnic/delegated-apnic-latest` | 只係請求本身；下載公開嘅 APNIC IP 範圍清單 |
| 你自己設定咗手機通知 webhook | 你貼上嘅嗰條 `https://` webhook URL（Discord／Telegram／Slack） | 通知文字：封鎖／掃描事件、哨兵警報、每週報告摘要。欄位空白＝永遠唔會送出任何嘢 |
| 撳購買／續期 | 瀏覽器開 `https://popsoft.gumroad.com/l/pylir` | 一般網頁瀏覽 |

其他一切都係本機：

- 儀表板監聽 3000 端口（俾人用咗就順延去 3020），預設**真係只綁
  127.0.0.1**——只限呢部電腦，唔係淨係存取控制，其他電腦連連線都唔得。
  用另一部電腦睇係設定入面要明示開啟嘅選項：開選項＋設定 2FA＋
  **重新啟動服務**之後先會綁所有介面，對方要過 2FA 登入
  （冇 2FA 就保持只綁 127.0.0.1）。永遠唔好將呢個端口轉發去互聯網。

- 捉賊假門端口（預設 23、2323、5900、6379、9200、11211、2375、
  27017，加假 AI 端口 11434, 1234, 7860, 8188 (ComfyUI), 5001 (KoboldCpp)）監聽掃描者；已經有真服務
  用緊嘅端口會自動跳過。
- 登入監察讀取本機 Windows 安全性事件記錄（4625／4624、SQL 18456、
  OpenSSH）——唔會將記錄送去任何地方。

- 抗 AI 網頁守衛（同儀表板端口，只限本機處理）：按爬蟲／秘密檔案／
  速率訊號、每部機獨有嘅隱藏誘餌連結、標頭／UA 矛盾（有上限；
  淨係缺標頭永遠唔封）、秒內行為、強提示注入試探（永遠唔會單獨
  決定）評分，分允許／挑戰／封鎖。高信心抓取者可能慢慢收到
  **有上限**嘅假迷宮頁（預設深度 6、64 頁；鉗制深度 1–8、頁數
  8–256、每頁 <8 KB、終點頁結束迷宮；慢送停留 5–120 秒、同時
  1–64、每 IP 上限 2、簽名權杖）。可疑瀏覽器可能做小型 SHA-256
  工作量證明（難度 12–20，預設 16；簽名挑戰 10 分鐘、證明 cookie
  30 分鐘、冇追蹤 cookie）。本機／LAN／白名單／API 豁免。呢部分
  唔會向外連線。

### 安裝會改你部電腦乜嘢

- 將自己複製去 `%ProgramFiles%\BotGuard\BotGuard.exe`；設定
  （`botguard.conf`）、封鎖名單同每日記錄（保留 30 日）都喺同一
  資料夾。
- 安裝 **BotGuard** Windows 服務（自動啟動、LocalSystem），等保護
  喺登入之前已經運作。
- 桌面＋開始功能表捷徑「Bot Guard」；開機啟動捷徑
  「Bot Guard Monitor」俾工作列呼吸燈用。
- 登錄檔：只有
  `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\BotGuard`
  （等佢出現喺已安裝應用程式）。
- 開啟 Windows 防火牆被丟棄連線記錄
  （`pfirewall.log`，IPv4 同 IPv6），用嚟偵測端口掃描／誘餌／子網；
  Bot Guard 啟動時會驗證／重新開啟，記錄缺失／空白時安全檢查會警告。
- 可能建立嘅防火牆規則全部以 `BotGuard` 開頭，方便你喺 Windows
  Defender 防火牆審核：`BotGuard Ban <IP>`、`BotGuard Blacklist …`、
  `BotGuard Block AnyDesk/TeamViewer …`（只限你勾選嗰個選項；遠端
  工具預設允許），同 `BotGuard GeoAllow …`（只限你套用國家鎖）。
  **國家鎖警告：**套用會先儲存你之前嘅政策、保留你自己 IP／LAN，
  然後將預設入站政策設為封鎖，涵蓋**所有**端口／協議（唔只列出
  嘅端口；每個所選國家用 APNIC IPv4 **同 IPv6** 範圍）。冇現有
  允許規則嘅自訂／RDP／VPN／遊戲端口會由互聯網入唔到；**現有
  允許規則會保留，仍可能俾其他國家入到某個端口，包括 IPv6**——
  請自己檢查。動態公用 IP 變咗可能鎖死遠端存取。移除掣恢復你
  之前嘅預設政策（還原失敗會保留自己 IP／LAN 救命規則）。
- 勒索軟件哨兵：喺安全位置（安裝資料夾、`%ProgramData%\BotGuard\canary`、
  公用文件／桌面）建立 `BotGuard-哨兵檔案-do-not-edit.txt` 哨兵檔案；
  你嘅文件／桌面要 Windows Defender 受控資料夾存取關閉、或者
  BotGuard.exe 係允許應用程式先會用——程式會先問 Defender
  （`Get-MpPreference`），唔會嘗試寫入俾 Defender 封鎖嘅位置，
  所以唔會出現喺 Windows 安全性保護歷程。設定會顯示邊啲哨兵
  啟用緊。每 30 秒檢查一次。只偵測同通知，永遠唔會改你其他檔案。
  如果係你自己刪咗哨兵，喺設定撳**「係我自己刪嘅」**——Bot Guard 會忘記缺失檔案並重新放置；如果可能係勒索軟件刪，唔好撳。
- `botguard.conf` 入面嘅秘密（`admin_token`、`two_factor_secret`、
  `alert_webhook`）喺 Windows 用 **DPAPI 加密**儲存
  （`dpapi1:<base64>`；舊明文載入時會遷移，每次儲存再加密）。
  DPAPI 用**本機範圍**——因為設定介面以你身份運行，服務以
  LocalSystem 運行。誠實限制：**呢部電腦上**任何讀到
  `botguard.conf` 嘅程序／用戶都可以解密；佢阻止嘅係抄走嘅檔案／
  備份／被盜磁碟映像喺**另一部**電腦有用。將設定搬去新電腦要
  喺嗰邊重新輸入呢三個秘密（解唔到嘅值當未設定，永遠唔當可用
  秘密）。如果 DPAPI 本身失敗，嗰次儲存會以未加密存入並記錄警告。
- `%ProgramData%\BotGuard\` 存細小授權記錄：試用開始時間、防止
  時鐘撥慢嘅時間戳，同每條碼嘅啟用記錄（授權碼哈希＋機器指紋——
  永遠唔存授權碼本身），等同機卸載／重裝唔會重置試用或者燒多個
  授權座位。

### 卸載——刪走乜、剩低乜

工作列選單→卸載，或者 Windows 設定→已安裝應用程式→Bot Guard。
佢會停止並刪除服務，刪除**所有**名稱以 `BotGuard` 開頭嘅防火牆
規則，移除登錄檔項目、捷徑同安裝資料夾（設定、記錄、封鎖名單）。 防火牆清理只刪除已驗證嘅確切規則名，前綴限 `BotGuard Ban `、`BotGuard Blacklist `、`BotGuard GeoAllow ` 同 `BotGuard Block `——唔會刪其他廠商規則，本身亦**唔會**還原國家鎖嘅預設入站封鎖政策（見下）。

老實講，以下會剩低，你可以手動刪除：

- 上面列出嘅哨兵檔案（無害文字檔）。
- `%ProgramData%\BotGuard\` 授權／試用記錄（有意保留，等試用唔可以
  靠重裝重置；唔想要可以刪走成個資料夾）。
- 防火牆被丟棄連線記錄會保持開啟（標準 Windows 設定；想還原可以
  喺 Windows Defender 防火牆關閉）。
- 卸載會刪走兩個開機捷徑名
  （「Bot Guard Monitor.lnk」同舊名「BotGuard.lnk」），
  用戶同全部用戶位置都清。
- 如果你套用過國家鎖，卸載**之前**先撳移除掣，等你之前嘅預設入站
  政策先還原；淨係卸載會刪 GeoAllow 規則，但會留低預設入站封鎖政策。

### 喺 VM 試用，自己觀察

1. 喺 VM 安裝 Windows 11（或者 Server 2012 R2），影快照。
2. 下載 `BotGuard-Setup.exe`，驗證上面 SHA256，然後運行並撳嗰個
   安裝掣。
3. **Process Monitor**（Sysinternals）：篩選 Process Name 係
   `BotGuard.exe`。你應該只見到寫入 `%ProgramFiles%\BotGuard`、
   `%ProgramData%\BotGuard`、哨兵檔案、捷徑，同嗰一個卸載登錄檔鍵。
4. **Wireshark**：安裝期間同閒置運作時擷取。預期外部流量只有安裝
   時公用 IP 查詢；之後一片安靜——除非你加授權碼（Gumroad）、
   webhook，或者套用國家鎖（APNIC），完全跟上面清單。
5. 檢查 Windows Defender 防火牆：Bot Guard 建立嘅每條規則都以
   `BotGuard` 開頭。
6. 由已安裝應用程式卸載，確認服務、規則、捷徑同資料夾都消失。

### 誠實說明

- **未簽名：** Windows SmartScreen 會警告（「其他資訊→仍要執行」）。
  簽名證書喺有第一筆收入之前係真金白銀；計劃係銷售夠覆蓋先簽名。
  在此之前，哈希＋VirusTotal＋VM 試用就係驗證路徑。
- **閉源：** 你唔可以審核程式碼。上面行為清單係寫嚟等你可以由外部
  驗證；如果觀察到嘅行為同清單矛盾，請當作 bug 或者違諾並提出。
- Bot Guard 封鎖密碼估測；佢唔代替強密碼、MFA、VPN、更新，同受
  支援嘅 Windows 版本。

### 報告安全問題

請透過 Gumroad 產品頁，用你嘅訂單電郵聯絡賣家。永遠唔好公開貼出
授權碼。

[↑ 返去頂部](#bot-guard--security--trust--安全與信任--安全与信任--セキュリティと信頼--보안과-신뢰)

---

<a id="zh-cn"></a>

## 简体中文

Bot Guard **目前是闭源、未有代码签名**。它会要求管理员权限、安装
Windows 服务，并且可以修改 Windows 防火墙规则——所以安装之前有疑问
完全合理。本页逐项列明它做什么，让你可以自己验证，不用只信作者的
话。如果下面任何一项与你观察到的不同，不要安装，并请报告。

**最稳妥第一步：** 先在虚拟机或非关键电脑上用 30 天试用，用
Process Monitor／Wireshark 观察（步骤见下），确认行为与描述一致，
再考虑放到正式运行的机器上。

### 验证下载文件（SHA256）

当前版本：**v0.13.83**，`BotGuard-Setup.exe`（3,193,856 bytes）

```
SHA256  de2789d775e3755d0f113c6cbfd3b091baf81bd4cf238a05dbab2cd9544599da
```

**v0.13.82 加固（诚实限制）：** exe 以 asInvoker 运行——只有安装、服务控制、设置档不可写时保存设置、国家锁定套用/移除、解除安装才弹 UAC。授权/试用记录由随机机器密钥 HMAC 保护（ProgramData 内 DPAPI 加密）：手改 `botguard.conf` 冒充 Pro、复制记录到另一台机、改试用日期都不再行；现有合法用户自动迁移。这个**不能**阻止已经在你电脑执行程序/管理员的人（他可以改 exe 或删 ProgramData）——任何本地授权检查都做不到。仪表板/管理页拒绝公开 Host 名（DNS rebinding）和跨站 POST（CSRF），所以仪表板要用 `localhost`/IP，不要用 DDNS 主机名。解除安装会先还原你之前的默认入站防火墙政策，再删 BotGuard 规则；ProgramData 启用/试用状态会保留，重装不能重置试用/名额。

在 Windows，在下载文件所在文件夹打开 PowerShell：

```powershell
certutil -hashfile .\BotGuard-Setup.exe SHA256
```

显示的哈希必须与上面完全相同。如果不同，文件被改过或已损坏——删除
它，只能从官方 GitHub Release 或 Gumroad 页面重新下载。

> 注意：哈希是由程序作者本人公布的，所以它只证明文件是作者发布的
> 那个，不证明程序无害。那部分要靠下面的 VM 试用验证。

### VirusTotal

- v0.13.83 的 VirusTotal 报告：**（链接待作者补上——在
  https://www.virustotal.com 上传 `BotGuard-Setup.exe`，再把分析
  URL 贴在这里和 GitHub Release 说明）**
- 你也可以自己上传下载的那份；SHA256 应该与上面相同，即你看的是
  同一个文件。
- 预期会有部分启发式检测：一个未签名、会安装服务和改防火墙规则的
  程序，本身就会让扫描器觉得可疑。判断报告时看*哪些*引擎标记和
  原因，不要只看数量。

### 如果浏览器或者杀毒标记它（误判）

为什么会这样：Bot Guard **未签名**、每个版本都是**新 hash** 没有信誉
记录、经**浏览器下载**，而且真的会安装 **Windows 服务**、改**防火墙
规则**、运行明文 **PowerShell** 命令。这个组合正是启发式扫描器最容易
标记的，老实软件也一样。v0.13.83 已移除扫描器常标记的旧 PowerShell
参数（内部命令现在只用 `-NoProfile -NonInteractive -Command`），说明
文字也已改写，没有隐藏或者混淆任何东西。老实说：**没人可以保证**
扫描器不会标记一个未签名的新文件。

按顺序这样做：

1. **核对 SHA256**（上面），只在官方 GitHub Release 或者 Gumroad 下载。
   Hash 不对就删，不要运行。
2. **浏览器阻挡下载：** Chrome/Edge 下载页选**保留**，之后先核对 hash。
3. **SmartScreen：** 其他信息 → 仍要运行，只限 hash 对了之后。
4. **VirusTotal：** 在 https://www.virustotal.com 上传你那份，确认显示
   的 SHA256 与已发布的相同；看*哪些*引擎标记和原因，不要只看数目——
   新未签名文件有 generic/heuristic 名称是预期之内，具体恶意软件
   家族名称就不是。
5. **告诉卖家**杀毒名称＋检测名称＋hash。开发者会向 Microsoft
   Defender 提交误判（软件开发者提交：
   https://www.microsoft.com/en-us/wdsi/filesubmission），并向每个
   标记厂商的误判表格申诉，附 hash、产品页和 VirusTotal 链接。
6. **长远：** 代码签名（销售覆盖证书成本就会做）加稳定签名 hash 的
   下载信誉，才会让警告慢慢消失。在那之前，第 1-4 步就是验证方法
   ——千万不要为安装而关闭杀毒。

### 网络行为——完整清单

Bot Guard **无遥测、无分析追踪、无更新检查、无作者服务器**。记录、
封锁名单和设置都留在你的电脑。只会在以下情况向外连接：

| 什么时候 | 去哪里 | 发送什么 |
|---|---|---|
| 输入 Gumroad 授权码，以及之后上网时大约每周一次（至少每 45 天成功复查一次） | `https://api.gumroad.com/v2/licenses/verify` | 产品 ID＋你的授权码，用来验证计划／座位／退款状态 |
| 安装、打开设置，或“用我当前 IP” | `https://api.ipify.org`，其次 `https://icanhazip.com`，其次 `https://ifconfig.me/ip`（哪个先回答用哪个） | 只有请求本身；回复是你的公用 IP，用来预填白名单 |
| 按“只准哪些国家连入”的应用 | `https://ftp.apnic.net/stats/apnic/delegated-apnic-latest` | 只有请求本身；下载公开的 APNIC IP 范围清单 |
| 你自己设置了手机通知 webhook | 你粘贴的那条 `https://` webhook URL（Discord／Telegram／Slack） | 通知文字：封锁／扫描事件、哨兵警报、每周报告摘要。栏位空白＝永远不会发送任何东西 |
| 按购买／续期 | 浏览器打开 `https://popsoft.gumroad.com/l/pylir` | 一般网页浏览 |

其他一切都是本机：

- 仪表板监听 3000 端口（被占用就顺延到 3020），默认**真的只绑
  127.0.0.1**——只限这台电脑，不是只做存取控制，其他电脑连连接都不行。
  用另一台电脑看是设置里要明示开启的选项：开选项＋设置 2FA＋
  **重新启动服务**之后才会绑所有介面，对方要过 2FA 登录
  （没有 2FA 就保持只绑 127.0.0.1）。永远不要把这个端口转发到互联网。

- 捉贼假门端口（默认 23、2323、5900、6379、9200、11211、2375、
  27017，加假 AI 端口 11434, 1234, 7860, 8188 (ComfyUI), 5001 (KoboldCpp)）监听扫描者；已经有真服务
  在用的端口会自动跳过。
- 登录监测读取本机 Windows 安全事件记录（4625／4624、SQL 18456、
  OpenSSH）——不会把记录发送到任何地方。

- 抗 AI 网页守卫（同仪表板端口，只限本机处理）：按爬虫／秘密文件／
  速率信号、每台机独有的隐藏诱饵链接、标头／UA 矛盾（有上限；
  只是缺标头永远不封）、秒内行为、强提示注入试探（永远不会单独
  决定）评分，分允许／挑战／封锁。高信心抓取者可能慢慢收到
  **有上限**的假迷宫页（默认深度 6、64 页；钳制深度 1–8、页数
  8–256、每页 <8 KB、终点页结束迷宫；慢送停留 5–120 秒、同时
  1–64、每 IP 上限 2、签名令牌）。可疑浏览器可能做小型 SHA-256
  工作量证明（难度 12–20，默认 16；签名挑战 10 分钟、证明 cookie
  30 分钟、无追踪 cookie）。本机／LAN／白名单／API 豁免。这部分
  不会向外连线。

### 安装会改你的电脑什么

- 把自己复制到 `%ProgramFiles%\BotGuard\BotGuard.exe`；设置
  （`botguard.conf`）、封锁名单和每日记录（保留 30 天）都在同一
  文件夹。
- 安装 **BotGuard** Windows 服务（自动启动、LocalSystem），让保护
  在登录之前已经运行。
- 桌面＋开始菜单快捷方式“Bot Guard”；开机启动快捷方式
  “Bot Guard Monitor”给任务栏呼吸灯用。
- 注册表：只有
  `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\BotGuard`
  （让它出现在已安装应用中）。
- 开启 Windows 防火墙被丢弃连接记录
  （`pfirewall.log`，IPv4 和 IPv6），用来检测端口扫描／诱饵／子网；
  Bot Guard 启动时会验证／重新开启，记录缺失／空白时安全检查会警告。
- 可能建立的防火墙规则全部以 `BotGuard` 开头，方便你在 Windows
  Defender 防火墙审核：`BotGuard Ban <IP>`、`BotGuard Blacklist …`、
  `BotGuard Block AnyDesk/TeamViewer …`（只限你勾选那个选项；远程
  工具默认允许），和 `BotGuard GeoAllow …`（只限你应用国家锁）。
  **国家锁警告：**应用会先储存你之前的政策、保留你自己 IP／LAN，
  然后把默认连入政策设为封锁，涵盖**所有**端口／协议（不只列出
  的端口；每个所选国家用 APNIC IPv4 **和 IPv6** 范围）。没有现有
  允许规则的自订／RDP／VPN／游戏端口将无法从互联网连入；**现有
  允许规则会保留，仍可能让其他国家连到某个端口，包括 IPv6**——
  请自己检查。动态公用 IP 变了可能锁死远程存取。移除按钮恢复你
  之前的默认政策（还原失败会保留自己 IP／LAN 救命规则）。
- 勒索软件哨兵：在安全位置（安装文件夹、`%ProgramData%\BotGuard\canary`、
  公用文档／桌面）创建 `BotGuard-哨兵檔案-do-not-edit.txt` 哨兵文件；
  你的文档／桌面要 Windows Defender 受控文件夹存取关闭、或者
  BotGuard.exe 是允许应用才会用——程序会先问 Defender
  （`Get-MpPreference`），不会尝试写入会被 Defender 封锁的位置，
  所以不会出现在 Windows 安全性保护历程。设置会显示哪些哨兵
  已启用。每 30 秒检查一次。只检测和通知，永远不会改你的其他文件。
  如果是你自己删了哨兵，在设置按**「是我自己删的」**——Bot Guard 会忘记缺失文件并重新放置；如果可能是勒索软件删的，不要按。
- `botguard.conf` 里的秘密（`admin_token`、`two_factor_secret`、
  `alert_webhook`）在 Windows 用 **DPAPI 加密**储存
  （`dpapi1:<base64>`；旧明文载入时会迁移，每次保存再加密）。
  DPAPI 用**本机范围**——因为设置界面以你身份运行，服务以
  LocalSystem 运行。诚实限制：**这台电脑上**任何读到
  `botguard.conf` 的程序／用户都可以解密；它阻止的是抄走的文件／
  备份／被盗磁盘映像在**另一台**电脑有用。把设置搬去新电脑要
  在那边重新输入这三个秘密（解不到的值当未设置，永远不当可用
  秘密）。如果 DPAPI 本身失败，那次保存会以未加密存入并记录警告。
- `%ProgramData%\BotGuard\` 存小授权记录：试用开始时间、防止时钟
  拨慢的时间戳，和每条码的激活记录（授权码哈希＋机器指纹——永远
  不存授权码本身），让同机卸载／重装不会重置试用或烧掉另一个
  授权座位。

### 卸载——删掉什么、剩下什么

任务栏菜单→卸载，或 Windows 设置→已安装应用→Bot Guard。它会停止
并删除服务，删除**所有**名称以 `BotGuard` 开头的防火墙规则，移除
注册表项目、快捷方式和安装文件夹（设置、记录、封锁名单）。 防火墙清理只删除已验证的确切规则名，前缀限 `BotGuard Ban `、`BotGuard Blacklist `、`BotGuard GeoAllow ` 和 `BotGuard Block `——不会删其他厂商规则，本身也**不会**还原国家锁的默认连入封锁政策（见下）。

老实讲，以下会剩下，你可以手动删除：

- 上面列出的哨兵文件（无害文本文件）。
- `%ProgramData%\BotGuard\` 授权／试用记录（有意保留，让试用不能
  靠重装重置；不想要可以删掉整个文件夹）。
- 防火墙被丢弃连接记录会保持开启（标准 Windows 设置；想恢复可以
  在 Windows Defender 防火墙关闭）。
- 卸载会删掉两个开机快捷方式名
  （“Bot Guard Monitor.lnk”和旧名“BotGuard.lnk”），
  用户和全部用户位置都清。
- 如果你应用过国家锁，卸载**之前**先按移除按钮，让你之前的默认连入
  策略先恢复；只卸载会删 GeoAllow 规则，但会留下默认连入封锁策略。

### 在 VM 试用，自己观察

1. 在 VM 安装 Windows 11（或 Server 2012 R2），拍快照。
2. 下载 `BotGuard-Setup.exe`，验证上面 SHA256，然后运行并按那个
   安装按钮。
3. **Process Monitor**（Sysinternals）：筛选 Process Name 是
   `BotGuard.exe`。你应该只看到写入 `%ProgramFiles%\BotGuard`、
   `%ProgramData%\BotGuard`、哨兵文件、快捷方式，和那一个卸载
   注册表键。
4. **Wireshark**：安装期间和闲置运行时捕获。预期外部流量只有安装
   时公用 IP 查询；之后一片安静——除非你加授权码（Gumroad）、
   webhook，或应用国家锁（APNIC），完全按上面清单。
5. 检查 Windows Defender 防火墙：Bot Guard 创建的每条规则都以
   `BotGuard` 开头。
6. 从已安装应用卸载，确认服务、规则、快捷方式和文件夹都消失。

### 诚实说明

- **未签名：** Windows SmartScreen 会警告（“其他信息→仍要运行”）。
  签名证书在有第一笔收入之前是真金白银；计划是销售够覆盖再签名。
  在此之前，哈希＋VirusTotal＋VM 试用就是验证路径。
- **闭源：** 你不能审核代码。上面行为清单是写来让你可以从外部
  验证；如果观察到的行为与清单矛盾，请当作 bug 或违诺并提出。
- Bot Guard 封锁密码猜测；它不代替强密码、MFA、VPN、更新，和受
  支持的 Windows 版本。

### 报告安全问题

请通过 Gumroad 产品页，用你的订单邮箱联系卖家。永远不要公开贴出
授权码。

[↑ 回到顶部](#bot-guard--security--trust--安全與信任--安全与信任--セキュリティと信頼--보안과-신뢰)

---

<a id="ja"></a>

## 日本語

Bot Guard は**現在クローズドソースで、コード署名もまだありません**。
管理者権限を要求し、Windows サービスをインストールし、Windows
ファイアウォールの規則を変更できます。インストール前に疑問を持つのは
当然です。このページでは動作を正確に列挙します。作者の言葉を信じる
のではなく、自分で検証してください。以下の内容と観察結果が違う場合は
インストールせず、報告してください。

**最も安全な第一歩：** まず仮想マシンか重要でない PC で 30 日
トライアルを使い、Process Monitor／Wireshark で観察して（手順は
以下）、動作が説明と一致することを確認してから、本番機に入れて
ください。

### ダウンロードしたファイルの検証（SHA256）

現在のリリース：**v0.13.83**、`BotGuard-Setup.exe`（3,193,856 bytes）

```
SHA256  de2789d775e3755d0f113c6cbfd3b091baf81bd4cf238a05dbab2cd9544599da
```

**v0.13.82 強化（正直な限界）：** exe は asInvoker で動作し、UAC はセットアップ、サービス制御、設定ファイル書込不可時の設定保存、国ロック適用/解除、アンインストール時のみ表示されます。ライセンス/試用記録はランダムなマシン秘密鍵の HMAC で保護されます（ProgramData 内で DPAPI 暗号化）。`botguard.conf` を手編集して Pro を主張したり、記録を別PCへコピーしたり、試用日付を変えたりはできません。既存の正規ユーザーは自動移行します。すでにあなたのPCでコード/管理者を実行できる人は止められません（exe 改変や ProgramData 削除が可能）— ローカルライセンス確認では不可能です。ダッシュボード/管理ページは公開 Host 名（DNSリバインディング）とクロスサイト POST（CSRF）を拒否するため、DDNS ホスト名ではなく `localhost`/IP を使ってください。アンインストールは BotGuard 規則を消す前に以前の既定インバウンド方針を復元します。ProgramData の有効化/試用状態は保持され、再インストールで試用/枠はリセットされません。

Windows で、ダウンロードしたフォルダーで PowerShell を開きます：

```powershell
certutil -hashfile .\BotGuard-Setup.exe SHA256
```

表示されるハッシュは上と完全に一致しなければなりません。一致しない
場合、ファイルは改変されたか破損しています。削除し、公式 GitHub
Release か Gumroad ページからのみ再ダウンロードしてください。

> 注意：ハッシュはプログラムの作者本人が公開しています。証明できる
> のは「作者が公開したファイルである」ことだけで、「無害である」こと
> ではありません。その確認は以下の VM テストで行います。

### VirusTotal

- v0.13.83 の VirusTotal レポート：**（リンクは作者が追加予定——
  https://www.virustotal.com で `BotGuard-Setup.exe` をアップロードし、
  分析 URL をここと GitHub Release ノートに貼る）**
- 自分でダウンロードしたコピーをアップロードすることもできます。
  SHA256 が上と一致すれば、同じファイルを見ていることになります。
- ヒューリスティック検知が一部出ることは想定してください。未署名で
  サービスを入れファイアウォール規則を編集するプログラムは、設計上
  スキャナーには怪しく見えます。件数だけでなく、*どの*エンジンが
  *なぜ*検知したかで判断してください。

### ブラウザやウイルス対策が警告したら（誤検知）

理由：Bot Guard は**未署名**で、各リリースは評判のない**新しいハッシュ**、
**ブラウザダウンロード**経由で届き、正当に **Windows サービス**を
インストールし、**ファイアウォール規則**を変更し、平文の
**PowerShell** コマンドを実行します。この組み合わせは正直な
ソフトウェアでもヒューリスティックスキャナーが警告しやすいものです。
v0.13.83 ではスキャナーがよく警告する旧 PowerShell 引数を削除し
（内部コマンドは `-NoProfile -NonInteractive -Command` のみ）、
ヘルプ文も書き換えました。隠したり難読化したりはしていません。
正直な限界：未署名の新しいファイルをスキャナーが警告しない保証は
**誰にもできません**。

順番にこうしてください：

1. **SHA256 を確認**（上記）し、公式 GitHub Release か Gumroad
   からのみダウンロード。ハッシュ不一致なら削除し、実行しない。
2. **ブラウザがブロック：** Chrome/Edge のダウンロードで**保持**を
   選び、実行前にハッシュを確認。
3. **SmartScreen：** 詳細情報 → 実行。ハッシュ一致後のみ。
4. **VirusTotal：** https://www.virustotal.com に自分のコピーを
   アップロードし、表示 SHA256 が公開ハッシュと一致するか確認。
   数だけでなく、*どの*エンジンがなぜ警告するかを見てください。
   新しい未署名ファイルへの generic/heuristic 名は想定内ですが、
   具体的なマルウェアファミリー名は想定外です。
5. **販売者に**ウイルス対策名＋検知名＋ハッシュを伝えてください。
   開発者は Microsoft Defender に誤検知として提出し（ソフトウェア
   開発者提出：https://www.microsoft.com/en-us/wdsi/filesubmission）、
   警告した各ベンダーの誤検知フォームにもハッシュ・製品ページ・
   VirusTotal リンク付きで申し立てます。
6. **長期的には：** コード署名（売上が証明書費用をまかなえたら実施）
   と安定した署名ハッシュのダウンロード評判が警告を減らします。
   それまでは 1-4 が検証方法です。インストールのためにウイルス
   対策を無効化しないでください。

### ネットワーク動作——完全な一覧

Bot Guard には**テレメトリも、アナリティクスも、更新チェックも、
作者のサーバーもありません**。ログ、ブロックリスト、設定はあなたの
PC に残ります。外部接続は次の場合だけです：

| いつ | どこへ | 何を送るか |
|---|---|---|
| Gumroad ライセンスキーを入力したとき、その後はオンライン時に約週1回（少なくとも45日に1回は成功確認） | `https://api.gumroad.com/v2/licenses/verify` | 製品 ID＋あなたのライセンスキー。プラン／座席数／返金状態の確認用 |
| セットアップ、設定を開いたとき、「現在の IP を使う」 | `https://api.ipify.org`、次に `https://icanhazip.com`、次に `https://ifconfig.me/ip`（最初に応答したもの） | リクエスト自体のみ。返答はあなたの公開 IP で、ホワイトリストの事前入力に使用 |
| 「接続を許可する国」の適用を押したとき | `https://ftp.apnic.net/stats/apnic/delegated-apnic-latest` | リクエスト自体のみ。公開 APNIC IP 範囲リストをダウンロード |
| スマホ通知 webhook を自分で設定した場合 | 貼り付けたその `https://` webhook URL（Discord／Telegram／Slack） | 通知テキスト：ブロック／スキャンイベント、番兵アラーム、週間レポート要約。欄が空なら何も送られません |
| 購入／更新をクリック | ブラウザで `https://popsoft.gumroad.com/l/pylir` | 通常のウェブページ閲覧 |

それ以外はすべてローカルです：

- ダッシュボードはポート 3000 で待ち受けます（使用中なら 3020 まで
  繰り上げ）。既定では**実際に127.0.0.1のみにバインド**します——
  このPCのみで、単なるアクセス制御ではなく、他PCは接続すらできません。
  別の PC から見るのは設定で明示的に有効化するオプションです：
  有効化＋2FA設定＋**サービス再起動**後にのみ全インターフェースで
  待ち受け、相手は2FAログイン必須です（2FAなしでは127.0.0.1のまま）。
  このポートをインターネットへ転送しないでください。

- 偽ドアの罠ポート（既定 23、2323、5900、6379、9200、11211、2375、
  27017、加えて偽 AI ポート 11434, 1234, 7860, 8188 (ComfyUI), 5001 (KoboldCpp)）がスキャナーを
  待ち受けます。本物のサービスが使用中のポートは自動でスキップします。
- ログイン監視はローカルの Windows セキュリティイベントログ
  （4625／4624、SQL 18456、OpenSSH）を読みます。どこへも送りません。

- 対AI Web ガード（ダッシュボードと同じポート、ローカル処理のみ）：
  クローラー／秘密ファイル／レート信号、インストールごとの隠し
  おとりリンク、ヘッダー／UA矛盾（上限あり。ヘッダー欠落だけでは
  禁止しない）、秒未満の行動、強いプロンプト注入探査（単独では
  決定的にならない）で採点し、許可／チャレンジ／遮断に分けます。
  高確度スクレイパーには**上限付き**偽迷路ページをゆっくり送る
  場合があります（既定：深さ6、64ページ。制限：深さ1–8、ページ
  8–256、1ページ<8 KB、終端ページで迷路終了。低速保持5–120秒、
  同時1–64、IPごと上限2、署名トークン）。疑わしいブラウザには
  小さな SHA-256 作業証明（難易度12–20、既定16。署名チャレンジ
  10分、証明cookie30分、追跡cookieなし）。ローカル／LAN／
  ホワイトリスト／APIは免除。ここから外部接続はしません。

### インストールで PC がどう変わるか

- 自分を `%ProgramFiles%\BotGuard\BotGuard.exe` にコピーします。
  設定（`botguard.conf`）、ブロックリスト、日次ログ（30日保持）は
  同じフォルダーにあります。
- **BotGuard** Windows サービス（自動起動、LocalSystem）を
  インストールし、ログオン前から保護が動きます。
- デスクトップ＋スタートメニューのショートカット「Bot Guard」、
  トレイ呼吸ライト用のスタートアップショートカット
  「Bot Guard Monitor」。
- レジストリ：`HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\BotGuard`
  のみ（インストール済みアプリに表示するため）。
- ポートスキャン／おとり／サブネット検知のため、Windows
  ファイアウォールの破棄接続ログ（`pfirewall.log`、IPv4とIPv6）を
  有効化します。Bot Guard は起動時に確認／再有効化し、ログが
  ない／空ならセキュリティチェックで警告します。
- 作成しうるファイアウォール規則はすべて `BotGuard` で始まり、
  Windows Defender ファイアウォールで監査できます：
  `BotGuard Ban <IP>`、`BotGuard Blacklist …`、
  `BotGuard Block AnyDesk/TeamViewer …`（そのオプションにチェック
  した場合のみ。リモートツールは既定で許可）、
  `BotGuard GeoAllow …`（国ロックを適用した場合のみ）。
  **国ロック警告：**適用すると、以前のポリシーを保存し自分の
  IP／LANを保持したうえで、既定の受信ポリシーを**全**ポート・
  全プロトコルでブロックにします（対象ポートだけでは
  ありません。各選択国に APNIC IPv4 **と IPv6** 範囲を使用）。
  既存許可規則がないカスタム／RDP／VPN／ゲーム用ポートは
  インターネットから使えなくなります。**既存許可規則は残り、
  他国がポートに届く場合があります（IPv6含む）**——自分で確認
  してください。動的公開IPが変わるとリモートアクセスから
  締め出される場合があります。削除で以前の既定ポリシーに
  戻ります（復元失敗時は自分のIP／LANの命綱を残します）。
- ランサムウェア番兵：安全な場所（インストールフォルダー、`%ProgramData%\BotGuard\canary`、パブリック ドキュメント／デスクトップ）に `BotGuard-哨兵檔案-do-not-edit.txt` 番兵ファイルを作成します。ドキュメント／デスクトップは、Windows Defender のコントロールされたフォルダーアクセスがオフ、または BotGuard.exe が許可アプリの場合のみ使います。先に Defender へ問い合わせ（`Get-MpPreference`）、ブロックされる書き込みは試みないため、Windows セキュリティの保護履歴には出ません。設定に有効な番兵が表示されます。30 秒ごとに確認。検知と通知のみで、他のファイルは決して変更しません。 自分で番兵を削除した場合は、設定で**「自分で削除した」**を押してください。不足分を忘れて新しく置きます。ランサムウェアの可能性がある場合は押さないでください。
- `botguard.conf` の秘密（`admin_token`、`two_factor_secret`、
  `alert_webhook`）は Windows で **DPAPI 暗号化**して保存します
  （`dpapi1:<base64>`。旧平文は読み込み時に移行し、保存のたびに
  再暗号化）。DPAPI は**ローカルマシン範囲**です——設定GUIは
  あなたとして、サービスは LocalSystem として動くため必要です。
  正直な制限：**このPC上**で `botguard.conf` を読めるプロセス／
  ユーザーは復号もできます。防ぐのは、コピーしたファイル／
  バックアップ／盗まれたディスクイメージが**別の**PCで使える
  ことです。設定を新しいPCへ移す場合はこの3つの秘密を再入力
  してください（復号できない値は未設定として扱い、使用可能な
  秘密には決してしません）。DPAPI自体が失敗した場合、その保存は
  未暗号化で保存され警告がログに残ります。
- `%ProgramData%\BotGuard\` には小さなライセンス記録があります：
  トライアル開始、時計巻き戻し防止タイムスタンプ、キーごとの
  有効化記録（キーのハッシュ＋マシン指紋——キー自体は決して保存
  しません）。同じ PC でのアンインストール／再インストールで
  トライアルがリセットされたり、座席をもう1つ消費したりしません。

### アンインストール——消えるもの、残るもの

トレイメニュー→アンインストール、または Windows 設定→
インストール済みアプリ→Bot Guard。サービスを停止・削除し、
名前が `BotGuard` で始まるファイアウォール規則を**すべて**削除し、
レジストリ項目、ショートカット、インストールフォルダー
（設定、ログ、ブロックリスト）を削除します。 ファイアウォール清掃は、接頭辞 `BotGuard Ban `、`BotGuard Blacklist `、`BotGuard GeoAllow `、`BotGuard Block ` の検証済み正確な規則名だけを削除します。他社の規則は削除せず、それ自体では国ロックの既定受信ブロックポリシーを**戻しません**（下記）。

正直に言うと、以下は残ります。手動で削除できます：

- 上記の番兵ファイル（無害なテキストファイル）。
- `%ProgramData%\BotGuard\` のライセンス／トライアル記録（再
  インストールでトライアルをリセットできないよう意図的に保持。
  不要ならフォルダーを削除してください）。
- ファイアウォール破棄接続ログは有効なままです（標準の Windows
  設定。戻したい場合は Windows Defender ファイアウォールで
  オフにしてください）。
- アンインストールはスタートアップショートカットの両方の名前（「Bot Guard Monitor.lnk」と旧名「BotGuard.lnk」）を、ユーザー用と全ユーザー用の両方から削除します。
- 国ロックを適用した場合は、アンインストール**前に**削除ボタンを
  押し、以前の既定受信ポリシーを先に戻してください。アンインストール
  だけでは GeoAllow 規則は消えますが、既定受信ブロックポリシーが残ります。

### VM で試して自分で観察する

1. VM に Windows 11（または Server 2012 R2）を入れ、スナップ
   ショットを撮ります。
2. `BotGuard-Setup.exe` をダウンロードし、上の SHA256 を検証して
   から実行し、インストールボタンを押します。
3. **Process Monitor**（Sysinternals）：Process Name が
   `BotGuard.exe` で絞り込みます。書き込みは
   `%ProgramFiles%\BotGuard`、`%ProgramData%\BotGuard`、番兵
   ファイル、ショートカット、その1つのアンインストール用
   レジストリキーのみのはずです。
4. **Wireshark**：インストール中とアイドル時にキャプチャします。
   想定される外部通信はセットアップ時の公開 IP 照会のみ。その後は
   静かです——ライセンスキー（Gumroad）、webhook、国ロック
   （APNIC）を追加した場合を除き、上の一覧どおりです。
5. Windows Defender ファイアウォールを確認：Bot Guard が作成した
   規則はすべて `BotGuard` で始まります。
6. インストール済みアプリからアンインストールし、サービス、規則、
   ショートカット、フォルダーが消えたことを確認します。

### 正直な注記

- **未署名：** Windows SmartScreen が警告します（「詳細情報→実行」）。
  署名証明書は最初の収入の前では実費です。売上で賄えるようになったら
  署名する計画です。それまではハッシュ＋VirusTotal＋VM テストが
  検証手段です。
- **クローズドソース：** コードは監査できません。上の動作一覧は
  外部から確認できるよう書かれています。観察結果が一覧と矛盾したら、
  バグか約束違反として指摘してください。
- Bot Guard はパスワード総当たりをブロックします。強力なパスワード、
  MFA、VPN、パッチ適用、サポート中の Windows の代わりには
  なりません。

### セキュリティ問題の報告

Gumroad 製品ページから、注文メールアドレスで販売者に連絡して
ください。ライセンスキーを公開投稿しないでください。

[↑ トップへ戻る](#bot-guard--security--trust--安全與信任--安全与信任--セキュリティと信頼--보안과-신뢰)

---

<a id="ko"></a>

## 한국어

Bot Guard는 **현재 비공개 소스이며 아직 코드 서명이 없습니다**.
관리자 권한을 요구하고, Windows 서비스를 설치하며, Windows 방화벽
규칙을 바꿀 수 있습니다. 설치 전에 의문을 갖는 것은 당연합니다.
이 페이지는 동작을 정확히 나열하므로, 작성자의 말을 믿는 대신 직접
검증할 수 있습니다. 아래 내용과 관찰 결과가 다르면 설치하지 말고
보고해 주세요.

**가장 안전한 첫 단계:** 먼저 가상 머신이나 중요하지 않은 PC에서
30일 체험을 사용하고, Process Monitor / Wireshark로 관찰하여
(단계는 아래) 동작이 설명과 일치하는지 확인한 뒤 운영 중인 기기에
설치하세요.

### 다운로드한 파일 검증 (SHA256)

현재 릴리스: **v0.13.83**, `BotGuard-Setup.exe` (3,193,856 bytes)

```
SHA256  de2789d775e3755d0f113c6cbfd3b091baf81bd4cf238a05dbab2cd9544599da
```

**v0.13.82 강화(솔직한 한계):** exe는 asInvoker로 실행되며 UAC는 설치, 서비스 제어, 설정 파일을 쓸 수 없을 때 설정 저장, 국가 잠금 적용/제거, 제거 시에만 나타납니다. 라이선스/체험 기록은 무작위 머신 비밀키 HMAC로 보호됩니다(ProgramData에서 DPAPI 암호화). `botguard.conf`를 손으로 고쳐 Pro를 주장하거나 기록을 다른 PC로 복사하거나 체험 날짜를 바꾸는 것은 더 이상 안 됩니다. 기존 정상 사용자는 자동 이전됩니다. 이미 내 PC에서 코드/관리자 권한을 실행할 수 있는 사람은 막을 수 없습니다(exe 패치나 ProgramData 삭제 가능) — 어떤 로컬 라이선스 검사도 불가능합니다. 대시보드/관리 페이지는 공개 Host 이름(DNS 리바인딩)과 교차 사이트 POST(CSRF)를 거부하므로 DDNS 호스트명이 아닌 `localhost`/IP를 쓰세요. 제거 시 BotGuard 규칙을 지우기 전에 이전 기본 인바운드 정책을 복원합니다. ProgramData 활성화/체험 상태는 유지되어 재설치로 체험/자리를 초기화할 수 없습니다.

Windows에서 다운로드한 폴더에서 PowerShell을 여세요:

```powershell
certutil -hashfile .\BotGuard-Setup.exe SHA256
```

표시되는 해시는 위와 완전히 일치해야 합니다. 일치하지 않으면 파일이
변조되었거나 손상된 것입니다. 삭제하고 공식 GitHub Release나
Gumroad 페이지에서만 다시 다운로드하세요.

> 참고: 해시는 프로그램 작성자 본인이 공개합니다. 따라서 "작성자가
> 공개한 파일"이라는 것만 증명하고, "무해하다"는 것은 증명하지
> 않습니다. 그 확인은 아래 VM 테스트로 합니다.

### VirusTotal

- v0.13.83 VirusTotal 보고서: **(링크는 작성자가 추가 예정 —
  https://www.virustotal.com 에서 `BotGuard-Setup.exe`를 업로드한 뒤
  분석 URL을 여기와 GitHub Release 노트에 붙여넣기)**
- 직접 다운로드한 사본을 업로드할 수도 있습니다. SHA256이 위와
  일치하면 같은 파일을 보는 것입니다.
- 일부 휴리스틱 탐지는 예상하세요. 서명 없이 서비스를 설치하고
  방화벽 규칙을 편집하는 프로그램은 설계상 스캐너에게 의심스럽게
  보입니다. 개수만이 아니라 *어떤* 엔진이 *왜* 탐지했는지로
  판단하세요.

### 브라우저나 백신이 경고하면 (오탐)

이유: Bot Guard는 **미서명**이고, 각 릴리스는 평판 없는 **새 해시**이며,
**브라우저 다운로드**로 도착하고, 정당하게 **Windows 서비스**를 설치하고
**방화벽 규칙**을 바꾸고 평문 **PowerShell** 명령을 실행합니다. 이 조합은
정직한 소프트웨어라도 휴리스틱 스캐너가 경고하기 쉽습니다. v0.13.83은
스캐너가 자주 경고하는 구 PowerShell 인자를 제거했고(내부 명령은 이제
`-NoProfile -NonInteractive -Command`만 사용), 도움말 문구도 다시
썼습니다. 숨기거나 난독화한 것은 없습니다. 솔직한 한계: 미서명 새
파일을 스캐너가 경고하지 않는다고 **누구도 보장할 수 없습니다**.

순서대로 하세요:

1. **SHA256 확인**(위), 공식 GitHub Release나 Gumroad에서만 다운로드.
   해시가 다르면 삭제하고 실행하지 마세요.
2. **브라우저 차단:** Chrome/Edge 다운로드에서 **유지**를 선택하고
   실행 전에 해시를 확인하세요.
3. **SmartScreen:** 추가 정보 → 실행. 해시 일치 후에만.
4. **VirusTotal:** https://www.virustotal.com 에 자기 복사본을 올리고
   표시된 SHA256이 공개 해시와 같은지 확인하세요. 개수만이 아니라
   *어떤* 엔진이 왜 경고하는지 보세요. 새 미서명 파일의
   generic/heuristic 이름은 예상 범위지만, 구체적인 악성코드 패밀리
   이름은 아닙니다.
5. **판매자에게** 백신 이름+탐지 이름+해시를 알려주세요. 개발자는
   Microsoft Defender에 오탐으로 제출하고(소프트웨어 개발자 제출:
   https://www.microsoft.com/en-us/wdsi/filesubmission), 경고한 각
   벤더의 오탐 양식에도 해시·제품 페이지·VirusTotal 링크와 함께
   이의를 제기합니다.
6. **장기적으로:** 코드 서명(매출이 인증서 비용을 감당하면 실시)과
   안정적인 서명 해시의 다운로드 평판이 경고를 줄입니다. 그때까지는
   1-4단계가 검증 방법입니다. 설치를 위해 백신을 끄지 마세요.

### 네트워크 동작 — 완전한 목록

Bot Guard에는 **텔레메트리도, 분석 추적도, 업데이트 확인도, 작성자
서버도 없습니다**. 로그, 차단 목록, 설정은 당신의 PC에 남습니다.
외부 연결은 다음 경우에만 일어납니다:

| 언제 | 어디로 | 무엇을 보내는가 |
|---|---|---|
| Gumroad 라이선스 키를 입력할 때, 그 후 온라인 상태일 때 약 주 1회 (최소 45일에 한 번은 성공 확인) | `https://api.gumroad.com/v2/licenses/verify` | 제품 ID + 당신의 라이선스 키. 요금제/좌석/환불 상태 확인용 |
| 설치, 설정 열기, 또는 "현재 내 IP 사용" | `https://api.ipify.org`, 다음 `https://icanhazip.com`, 다음 `https://ifconfig.me/ip` (먼저 응답한 것) | 요청 자체만. 응답은 당신의 공인 IP이며 허용 목록 미리 채우기에 사용 |
| "접속 허용 국가" 적용을 누를 때 | `https://ftp.apnic.net/stats/apnic/delegated-apnic-latest` | 요청 자체만. 공개 APNIC IP 범위 목록 다운로드 |
| 휴대폰 알림 webhook을 직접 설정한 경우 | 붙여넣은 그 `https://` webhook URL (Discord/Telegram/Slack) | 알림 텍스트: 차단/스캔 이벤트, 감시 경보, 주간 보고서 요약. 칸이 비어 있으면 아무것도 보내지 않음 |
| 구매/갱신 클릭 | 브라우저에서 `https://popsoft.gumroad.com/l/pylir` | 일반 웹페이지 방문 |

그 외는 모두 로컬입니다:

- 대시보드는 포트 3000에서 수신 대기합니다(사용 중이면 3020까지
  이동). 기본적으로 **실제로 127.0.0.1만 바인딩**합니다 — 이 PC만이며
  단순 접근 제어가 아니라 다른 PC는 연결조차 할 수 없습니다.
  다른 PC에서 보기는 설정에서 명시적으로 켜는 옵션입니다:
  켜기+2FA 설정+**서비스 재시작** 후에만 모든 인터페이스에서 수신하고
  상대는 2FA 로그인 필수입니다(2FA 없으면 127.0.0.1 유지).
  이 포트를 인터넷으로 포워딩하지 마세요.

- 가짜 문 함정 포트(기본 23, 2323, 5900, 6379, 9200, 11211, 2375,
  27017, 여기에 가짜 AI 포트 11434, 1234, 7860, 8188 (ComfyUI), 5001 (KoboldCpp))가 스캐너를
  기다립니다. 실제 서비스가 사용 중인 포트는 자동으로 건너뜁니다.
- 로그인 모니터링은 로컬 Windows 보안 이벤트 로그(4625/4624,
  SQL 18456, OpenSSH)를 읽습니다. 어디로도 보내지 않습니다.

- 안티AI 웹 가드(대시보드와 같은 포트, 로컬 처리만): 크롤러/비밀
  파일/속도 신호, 설치별 숨은 미끼 링크, 헤더/UA 모순(상한 있음.
  헤더 누락만으로는 차단 안 함), 초 미만 행동, 강한 프롬프트 주입
  탐색(단독으로 결정적이지 않음)으로 채점해 허용/챌린지/차단으로
  나눕니다. 고확신 스크래퍼에게는 **상한 있는** 가짜 미로 페이지를
  천천히 보낼 수 있습니다(기본 깊이 6, 64페이지. 제한 깊이 1–8,
  페이지 8–256, 페이지 <8 KB, 종료 페이지에서 미로 끝. 저속 유지
  5–120초, 동시 1–64, IP당 상한 2, 서명 토큰). 의심 브라우저에게는
  작은 SHA-256 작업 증명(난이도 12–20, 기본 16. 서명 챌린지 10분,
  증명 쿠키 30분, 추적 쿠키 없음). 로컬/LAN/허용 목록/API 면제.
  여기서 외부로 연결하지 않습니다.

### 설치 시 PC가 어떻게 바뀌는가

- 자신을 `%ProgramFiles%\BotGuard\BotGuard.exe`에 복사합니다.
  설정(`botguard.conf`), 차단 목록, 일일 로그(30일 보관)는 같은
  폴더에 있습니다.
- **BotGuard** Windows 서비스(자동 시작, LocalSystem)를 설치하여
  로그인 전부터 보호가 동작합니다.
- 바탕 화면 + 시작 메뉴 바로 가기 "Bot Guard", 트레이 호흡등용
  시작 프로그램 바로 가기 "Bot Guard Monitor".
- 레지스트리:
  `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\BotGuard`
  만 (설치된 앱에 표시하기 위해).
- 포트 스캔/미끼/서브넷 탐지를 위해 Windows 방화벽 드롭 연결
  로그(`pfirewall.log`, IPv4와 IPv6)를 활성화합니다. Bot Guard는
  시작 시 확인/재활성화하고, 로그가 없거나 비면 보안 점검에서
  경고합니다.
- 만들 수 있는 방화벽 규칙은 모두 `BotGuard`로 시작해 Windows
  Defender 방화벽에서 감사할 수 있습니다: `BotGuard Ban <IP>`,
  `BotGuard Blacklist …`, `BotGuard Block AnyDesk/TeamViewer …`
  (그 옵션을 체크한 경우만. 원격 도구는 기본 허용),
  `BotGuard GeoAllow …`(국가 잠금을 적용한 경우만).
  **국가 잠금 경고:** 적용하면 이전 정책을 저장하고 내 IP/LAN을
  유지한 뒤, 기본 인바운드 정책을 **모든** 포트/프로토콜 차단으로
  설정합니다(나열된 포트만이 아님. 선택한 각 국가에 APNIC IPv4
  **와 IPv6** 범위 사용). 기존 허용 규칙이 없는 사용자 지정/RDP/
  VPN/게임 포트는 인터넷에서 쓸 수 없게 됩니다. **기존 허용
  규칙은 남아 다른 국가가 포트에 닿을 수 있습니다(IPv6 포함)** —
  직접 확인하세요. 동적 공인 IP가 바뀌면 원격 접근에서 잠길 수
  있습니다. 제거하면 이전 기본 정책으로 복원됩니다(복원 실패 시
  내 IP/LAN 생명줄 유지).
- 랜섬웨어 감시: 안전한 위치(설치 폴더, `%ProgramData%\BotGuard\canary`, 공용 문서/바탕화면)에 `BotGuard-哨兵檔案-do-not-edit.txt` 감시 파일을 만듭니다. 문서/바탕화면은 Windows Defender 제어된 폴더 액세스가 꺼져 있거나 BotGuard.exe가 허용된 앱일 때만 사용합니다. 먼저 Defender에 묻고(`Get-MpPreference`) 차단될 쓰기는 시도하지 않으므로 Windows 보안 보호 기록에 나타나지 않습니다. 설정에 활성 감시 파일이 표시됩니다. 30초마다 확인. 탐지와 알림만 하며 다른 파일은 절대 수정하지 않습니다. 본인이 감시 파일을 지웠다면 설정에서 **"제가 직접 지웠어요"**를 누르세요. 누락을 잊고 새로 배치합니다. 랜섬웨어가 지웠을 수 있으면 누르지 마세요.
- `botguard.conf`의 비밀(`admin_token`, `two_factor_secret`,
  `alert_webhook`)은 Windows에서 **DPAPI 암호화**해 저장합니다
  (`dpapi1:<base64>`. 옛 평문은 로드 시 마이그레이션하고 저장할
  때마다 다시 암호화). DPAPI는 **로컬 머신 범위**입니다 — 설정
  GUI는 사용자로, 서비스는 LocalSystem으로 실행되기 때문입니다.
  솔직한 제한: **이 PC에서** `botguard.conf`를 읽을 수 있는
  프로세스/사용자는 복호화도 할 수 있습니다. 막는 것은 복사한
  파일/백업/도난당한 디스크 이미지가 **다른** PC에서 쓰이는
  것입니다. 설정을 새 PC로 옮기면 이 세 비밀을 다시 입력해야
  합니다(복호화할 수 없는 값은 미설정으로 취급하며 사용 가능한
  비밀로 절대 쓰지 않음). DPAPI 자체가 실패하면 그 저장은
  암호화 없이 저장되고 경고가 로그에 남습니다.
- `%ProgramData%\BotGuard\`에는 작은 라이선스 기록이 있습니다:
  체험 시작, 시계 되돌리기 방지 타임스탬프, 키별 활성화 기록
  (키 해시 + 기기 지문 — 키 자체는 절대 저장하지 않음). 같은 PC에서
  제거/재설치해도 체험이 초기화되거나 좌석을 하나 더 소비하지
  않습니다.

### 제거 — 삭제되는 것, 남는 것

트레이 메뉴 → 제거, 또는 Windows 설정 → 설치된 앱 → Bot Guard.
서비스를 중지하고 삭제하며, 이름이 `BotGuard`로 시작하는 방화벽
규칙을 **모두** 삭제하고, 레지스트리 항목, 바로 가기, 설치 폴더
(설정, 로그, 차단 목록)를 삭제합니다. 방화벽 정리는 접두사 `BotGuard Ban `, `BotGuard Blacklist `, `BotGuard GeoAllow `, `BotGuard Block `의 검증된 정확한 규칙 이름만 삭제합니다. 다른 업체 규칙은 삭제하지 않으며, 그 자체로는 국가 잠금의 기본 인바운드 차단 정책을 **복원하지 않습니다**(아래 참조).

솔직히 말하면 다음은 남습니다. 수동으로 삭제할 수 있습니다:

- 위에 나열한 감시 파일(무해한 텍스트 파일).
- `%ProgramData%\BotGuard\` 라이선스/체험 기록(재설치로 체험을
  초기화할 수 없도록 의도적으로 유지. 원하지 않으면 폴더를
  삭제하세요).
- 방화벽 삭제된 연결 로그는 활성화된 상태로 남습니다(표준 Windows
  설정. 되돌리려면 Windows Defender 방화벽에서 끄세요).
- 제거 시 시작 프로그램 바로 가기의 두 이름("Bot Guard Monitor.lnk"와 옛 이름 "BotGuard.lnk")을 사용자용과 전체 사용자용 모두에서 삭제합니다.
- 국가 잠금을 적용했다면 제거 **전에** 제거 버튼을 눌러 이전 기본
  인바운드 정책을 먼저 복원하세요. 제거만 하면 GeoAllow 규칙은
  사라지지만 기본 인바운드 차단 정책이 남습니다.

### VM에서 체험하고 직접 관찰하기

1. VM에 Windows 11(또는 Server 2012 R2)을 설치하고 스냅샷을
   찍으세요.
2. `BotGuard-Setup.exe`를 다운로드하고 위 SHA256을 검증한 뒤
   실행하여 설치 버튼을 누르세요.
3. **Process Monitor**(Sysinternals): Process Name이
   `BotGuard.exe`인 것으로 필터링하세요. 쓰기는
   `%ProgramFiles%\BotGuard`, `%ProgramData%\BotGuard`, 감시 파일,
   바로 가기, 그 하나의 제거용 레지스트리 키뿐이어야 합니다.
4. **Wireshark**: 설치 중과 유휴 상태일 때 캡처하세요. 예상되는
   외부 트래픽은 설치 시 공인 IP 조회뿐입니다. 그 후에는 조용합니다
   — 라이선스 키(Gumroad), webhook, 국가 잠금(APNIC)을 추가한
   경우를 제외하고 위 목록과 정확히 같습니다.
5. Windows Defender 방화벽 확인: Bot Guard가 만든 규칙은 모두
   `BotGuard`로 시작합니다.
6. 설치된 앱에서 제거하고 서비스, 규칙, 바로 가기, 폴더가 사라졌는지
   확인하세요.

### 솔직한 참고

- **서명 없음:** Windows SmartScreen이 경고합니다("추가 정보 →
  실행"). 서명 인증서는 첫 수익 전에는 실제 비용입니다. 판매로
  감당할 수 있게 되면 서명할 계획입니다. 그때까지 해시 +
  VirusTotal + VM 테스트가 검증 방법입니다.
- **비공개 소스:** 코드를 감사할 수 없습니다. 위 동작 목록은
  외부에서 확인할 수 있도록 작성되었습니다. 관찰 결과가 목록과
  모순되면 버그나 약속 위반으로 지적해 주세요.
- Bot Guard는 비밀번호 추측을 차단합니다. 강한 비밀번호, MFA, VPN,
  패치, 지원되는 Windows 버전을 대체하지 않습니다.

### 보안 문제 보고

Gumroad 제품 페이지에서 주문 이메일로 판매자에게 연락하세요.
라이선스 키를 공개적으로 게시하지 마세요.

[↑ 맨 위로](#bot-guard--security--trust--安全與信任--安全与信任--セキュリティと信頼--보안과-신뢰)
