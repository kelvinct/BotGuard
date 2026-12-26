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

Current release: **v0.13.75**, `BotGuard-Setup.exe` (2,547,200 bytes)

```
SHA256  0b89ec93c3560973fb5efefe17619734a37cc16f139125c54069c9ee9c40fd14
```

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

- VirusTotal report for v0.13.75: **(link to be added by the author —
  upload `BotGuard-Setup.exe` at https://www.virustotal.com, then paste
  the analysis URL here and in the GitHub Release notes)**
- You can also upload your downloaded copy yourself; its SHA256 should
  match the hash above, which means you are looking at the same file.
- Expect some heuristic detections: an unsigned program that installs a
  service and edits firewall rules looks suspicious to scanners by
  design. Judge the report by *which* engines flag it and why, not only
  the count.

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

- The dashboard listens on port 3000 (falls forward to 3020 if taken).
  The socket binds all interfaces, but human pages (dashboard, stats,
  check, log, help, upgrade) answer **only this PC (127.0.0.1)** by
  default; anyone else gets a plain `Forbidden` with no data. Viewing
  from another PC is an explicit Settings option that additionally
  requires 2FA login. Never port-forward this port to the internet.
- Fake-door trap ports (default 23, 2323, 5900, 6379, 9200, 11211,
  2375, 27017, plus fake AI ports 11434, 1234, 7860) listen for
  scanners; a port already used by a real service is skipped.
- Login monitoring reads the local Windows Security event log
  (4625/4624, SQL 18456, OpenSSH) — it does not send it anywhere.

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
  (`pfirewall.log`) for port-scan detection.
- Firewall rules it may create, all named with the `BotGuard` prefix so
  you can audit them in Windows Defender Firewall: `BotGuard Ban <IP>`,
  `BotGuard Blacklist …`, `BotGuard Block AnyDesk/TeamViewer …` (only
  if you tick that option; remote tools are allowed by default), and
  `BotGuard GeoAllow …` (only if you apply the country lock, which
  also sets default inbound policy to block — the Remove button
  restores it).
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
- `%ProgramData%\BotGuard\` holds small licence records: trial start,
  a clock-rollback guard timestamp, and per-key activation records
  (key hash + machine fingerprint — never the key itself), so
  uninstall/reinstall on the same PC does not reset the trial or burn
  another licence seat.

### Uninstall — what is removed, what remains

Tray menu → Uninstall, or Windows Settings → Installed Apps → Bot
Guard. It stops and deletes the service, deletes **all** firewall rules
whose name starts with `BotGuard`, removes the registry entry,
shortcuts and the install folder (settings, logs, bans).

Honestly, these remain and you may delete them by hand:

- The canary sentinel files listed above (harmless text files).
- `%ProgramData%\BotGuard\` licence/trial records (by design, so the
  trial cannot be reset by reinstalling; delete the folder if you
  want them gone).
- Firewall dropped-connection logging stays enabled (a standard
  Windows setting; turn it off in Windows Defender Firewall if you
  want it back).
- Fixed in v0.13.75: uninstall now removes both Startup shortcut
  names ("Bot Guard Monitor.lnk" and the old "BotGuard.lnk"),
  per-user and all-users.
- If you applied the country lock, press its Remove button before
  uninstalling so the default inbound policy is restored first.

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

目前版本：**v0.13.75**，`BotGuard-Setup.exe`（2,547,200 bytes）

```
SHA256  0b89ec93c3560973fb5efefe17619734a37cc16f139125c54069c9ee9c40fd14
```

喺 Windows，喺下載檔案所在資料夾開 PowerShell：

```powershell
certutil -hashfile .\BotGuard-Setup.exe SHA256
```

顯示嘅哈希必須同上面完全相同。如果唔同，檔案俾人改過或者損壞咗——
刪走佢，只可以由官方 GitHub Release 或者 Gumroad 頁面重新下載。

> 注意：哈希係由程式作者本人公佈，所以佢只證明檔案係作者發佈嗰個，
> 唔證明程式無害。嗰部分要靠下面嘅 VM 試用驗證。

### VirusTotal

- v0.13.75 嘅 VirusTotal 報告：**（連結待作者補上——喺
  https://www.virustotal.com 上載 `BotGuard-Setup.exe`，再將分析
  URL 貼喺呢度同 GitHub Release 說明）**
- 你亦可以自己上載下載返嚟嗰份；SHA256 應該同上面相同，即係你睇緊
  同一個檔案。
- 預期會有部分啟發式偵測：一個未簽名、會安裝服務同改防火牆規則嘅
  程式，本身就會令掃描器覺得可疑。判斷報告時睇*邊啲*引擎標記同
  原因，唔好淨係睇數量。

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

- 儀表板監聽 3000 端口（俾人用咗就順延去 3020）。Socket 綁定所有
  網絡介面，但俾人睇嘅頁面（儀表板、統計、檢查、記錄、說明、升級）
  預設**只回應呢部電腦（127.0.0.1）**；其他人只會得到冇數據嘅
  `Forbidden`。用另一部電腦睇係設定入面要明示開啟嘅選項，而且
  額外要求 2FA 登入。永遠唔好將呢個端口轉發去互聯網。
- 捉賊假門端口（預設 23、2323、5900、6379、9200、11211、2375、
  27017，加假 AI 端口 11434、1234、7860）監聽掃描者；已經有真服務
  用緊嘅端口會自動跳過。
- 登入監察讀取本機 Windows 安全性事件記錄（4625／4624、SQL 18456、
  OpenSSH）——唔會將記錄送去任何地方。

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
- 開啟 Windows 防火牆被丟棄連線記錄（`pfirewall.log`），用嚟偵測
  端口掃描。
- 可能建立嘅防火牆規則全部以 `BotGuard` 開頭，方便你喺 Windows
  Defender 防火牆審核：`BotGuard Ban <IP>`、`BotGuard Blacklist …`、
  `BotGuard Block AnyDesk/TeamViewer …`（只限你勾選嗰個選項；遠端
  工具預設允許），同 `BotGuard GeoAllow …`（只限你套用國家鎖，
  同時會將預設入站政策設為封鎖——移除掣會還原）。
- 勒索軟件哨兵：喺安全位置（安裝資料夾、`%ProgramData%\BotGuard\canary`、
  公用文件／桌面）建立 `BotGuard-哨兵檔案-do-not-edit.txt` 哨兵檔案；
  你嘅文件／桌面要 Windows Defender 受控資料夾存取關閉、或者
  BotGuard.exe 係允許應用程式先會用——程式會先問 Defender
  （`Get-MpPreference`），唔會嘗試寫入俾 Defender 封鎖嘅位置，
  所以唔會出現喺 Windows 安全性保護歷程。設定會顯示邊啲哨兵
  啟用緊。每 30 秒檢查一次。只偵測同通知，永遠唔會改你其他檔案。
- `%ProgramData%\BotGuard\` 存細小授權記錄：試用開始時間、防止
  時鐘撥慢嘅時間戳，同每條碼嘅啟用記錄（授權碼哈希＋機器指紋——
  永遠唔存授權碼本身），等同機卸載／重裝唔會重置試用或者燒多個
  授權座位。

### 卸載——刪走乜、剩低乜

工作列選單→卸載，或者 Windows 設定→已安裝應用程式→Bot Guard。
佢會停止並刪除服務，刪除**所有**名稱以 `BotGuard` 開頭嘅防火牆
規則，移除登錄檔項目、捷徑同安裝資料夾（設定、記錄、封鎖名單）。

老實講，以下會剩低，你可以手動刪除：

- 上面列出嘅哨兵檔案（無害文字檔）。
- `%ProgramData%\BotGuard\` 授權／試用記錄（有意保留，等試用唔可以
  靠重裝重置；唔想要可以刪走成個資料夾）。
- 防火牆被丟棄連線記錄會保持開啟（標準 Windows 設定；想還原可以
  喺 Windows Defender 防火牆關閉）。
- v0.13.75 已修：卸載而家會刪走兩個開機捷徑名
  （「Bot Guard Monitor.lnk」同舊名「BotGuard.lnk」），
  用戶同全部用戶位置都清。
- 如果你套用過國家鎖，卸載之前先撳移除掣，等預設入站政策先還原。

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

当前版本：**v0.13.75**，`BotGuard-Setup.exe`（2,547,200 bytes）

```
SHA256  0b89ec93c3560973fb5efefe17619734a37cc16f139125c54069c9ee9c40fd14
```

在 Windows，在下载文件所在文件夹打开 PowerShell：

```powershell
certutil -hashfile .\BotGuard-Setup.exe SHA256
```

显示的哈希必须与上面完全相同。如果不同，文件被改过或已损坏——删除
它，只能从官方 GitHub Release 或 Gumroad 页面重新下载。

> 注意：哈希是由程序作者本人公布的，所以它只证明文件是作者发布的
> 那个，不证明程序无害。那部分要靠下面的 VM 试用验证。

### VirusTotal

- v0.13.75 的 VirusTotal 报告：**（链接待作者补上——在
  https://www.virustotal.com 上传 `BotGuard-Setup.exe`，再把分析
  URL 贴在这里和 GitHub Release 说明）**
- 你也可以自己上传下载的那份；SHA256 应该与上面相同，即你看的是
  同一个文件。
- 预期会有部分启发式检测：一个未签名、会安装服务和改防火墙规则的
  程序，本身就会让扫描器觉得可疑。判断报告时看*哪些*引擎标记和
  原因，不要只看数量。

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

- 仪表板监听 3000 端口（被占用就顺延到 3020）。Socket 绑定所有
  网络接口，但给人看的页面（仪表板、统计、检查、记录、说明、升级）
  默认**只回应这台电脑（127.0.0.1）**；其他人只会得到无数据的
  `Forbidden`。用另一台电脑查看是设置里要明确开启的选项，而且
  额外要求 2FA 登录。永远不要把这个端口转发到互联网。
- 捉贼假门端口（默认 23、2323、5900、6379、9200、11211、2375、
  27017，加假 AI 端口 11434、1234、7860）监听扫描者；已经有真服务
  在用的端口会自动跳过。
- 登录监测读取本机 Windows 安全事件记录（4625／4624、SQL 18456、
  OpenSSH）——不会把记录发送到任何地方。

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
- 开启 Windows 防火墙被丢弃连接记录（`pfirewall.log`），用来检测
  端口扫描。
- 可能创建的防火墙规则全部以 `BotGuard` 开头，方便你在 Windows
  Defender 防火墙审核：`BotGuard Ban <IP>`、`BotGuard Blacklist …`、
  `BotGuard Block AnyDesk/TeamViewer …`（只限你勾选那个选项；远程
  工具默认允许），和 `BotGuard GeoAllow …`（只限你应用国家锁，
  同时会把默认入站策略设为封锁——移除按钮会恢复）。
- 勒索软件哨兵：在安全位置（安装文件夹、`%ProgramData%\BotGuard\canary`、
  公用文档／桌面）创建 `BotGuard-哨兵檔案-do-not-edit.txt` 哨兵文件；
  你的文档／桌面要 Windows Defender 受控文件夹存取关闭、或者
  BotGuard.exe 是允许应用才会用——程序会先问 Defender
  （`Get-MpPreference`），不会尝试写入会被 Defender 封锁的位置，
  所以不会出现在 Windows 安全性保护历程。设置会显示哪些哨兵
  已启用。每 30 秒检查一次。只检测和通知，永远不会改你的其他文件。
- `%ProgramData%\BotGuard\` 存小授权记录：试用开始时间、防止时钟
  拨慢的时间戳，和每条码的激活记录（授权码哈希＋机器指纹——永远
  不存授权码本身），让同机卸载／重装不会重置试用或烧掉另一个
  授权座位。

### 卸载——删掉什么、剩下什么

任务栏菜单→卸载，或 Windows 设置→已安装应用→Bot Guard。它会停止
并删除服务，删除**所有**名称以 `BotGuard` 开头的防火墙规则，移除
注册表项目、快捷方式和安装文件夹（设置、记录、封锁名单）。

老实讲，以下会剩下，你可以手动删除：

- 上面列出的哨兵文件（无害文本文件）。
- `%ProgramData%\BotGuard\` 授权／试用记录（有意保留，让试用不能
  靠重装重置；不想要可以删掉整个文件夹）。
- 防火墙被丢弃连接记录会保持开启（标准 Windows 设置；想恢复可以
  在 Windows Defender 防火墙关闭）。
- v0.13.75 已修：卸载现在会删掉两个开机快捷方式名
  （“Bot Guard Monitor.lnk”和旧名“BotGuard.lnk”），
  用户和全部用户位置都清。
- 如果你应用过国家锁，卸载之前先按移除按钮，让默认入站策略先恢复。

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

現在のリリース：**v0.13.75**、`BotGuard-Setup.exe`（2,547,200 bytes）

```
SHA256  0b89ec93c3560973fb5efefe17619734a37cc16f139125c54069c9ee9c40fd14
```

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

- v0.13.75 の VirusTotal レポート：**（リンクは作者が追加予定——
  https://www.virustotal.com で `BotGuard-Setup.exe` をアップロードし、
  分析 URL をここと GitHub Release ノートに貼る）**
- 自分でダウンロードしたコピーをアップロードすることもできます。
  SHA256 が上と一致すれば、同じファイルを見ていることになります。
- ヒューリスティック検知が一部出ることは想定してください。未署名で
  サービスを入れファイアウォール規則を編集するプログラムは、設計上
  スキャナーには怪しく見えます。件数だけでなく、*どの*エンジンが
  *なぜ*検知したかで判断してください。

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
  繰り上げ）。ソケットは全インターフェースにバインドしますが、人間向け
  ページ（ダッシュボード、統計、チェック、ログ、ヘルプ、アップグレード）
  は既定で**この PC（127.0.0.1）のみに**応答し、それ以外にはデータ
  なしの `Forbidden` を返します。別の PC から見るのは設定で明示的に
  有効化するオプションで、さらに 2FA ログインが必要です。このポートを
  インターネットへ転送しないでください。
- 偽ドアの罠ポート（既定 23、2323、5900、6379、9200、11211、2375、
  27017、加えて偽 AI ポート 11434、1234、7860）がスキャナーを
  待ち受けます。本物のサービスが使用中のポートは自動でスキップします。
- ログイン監視はローカルの Windows セキュリティイベントログ
  （4625／4624、SQL 18456、OpenSSH）を読みます。どこへも送りません。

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
- ポートスキャン検知のため、Windows ファイアウォールの破棄接続
  ログ（`pfirewall.log`）を有効化します。
- 作成しうるファイアウォール規則はすべて `BotGuard` で始まり、
  Windows Defender ファイアウォールで監査できます：
  `BotGuard Ban <IP>`、`BotGuard Blacklist …`、
  `BotGuard Block AnyDesk/TeamViewer …`（そのオプションにチェック
  した場合のみ。リモートツールは既定で許可）、
  `BotGuard GeoAllow …`（国ロックを適用した場合のみ。既定の受信
  ポリシーもブロックに設定され、削除ボタンで戻ります）。
- ランサムウェア番兵：安全な場所（インストールフォルダー、`%ProgramData%\BotGuard\canary`、パブリック ドキュメント／デスクトップ）に `BotGuard-哨兵檔案-do-not-edit.txt` 番兵ファイルを作成します。ドキュメント／デスクトップは、Windows Defender のコントロールされたフォルダーアクセスがオフ、または BotGuard.exe が許可アプリの場合のみ使います。先に Defender へ問い合わせ（`Get-MpPreference`）、ブロックされる書き込みは試みないため、Windows セキュリティの保護履歴には出ません。設定に有効な番兵が表示されます。30 秒ごとに確認。検知と通知のみで、他のファイルは決して変更しません。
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
（設定、ログ、ブロックリスト）を削除します。

正直に言うと、以下は残ります。手動で削除できます：

- 上記の番兵ファイル（無害なテキストファイル）。
- `%ProgramData%\BotGuard\` のライセンス／トライアル記録（再
  インストールでトライアルをリセットできないよう意図的に保持。
  不要ならフォルダーを削除してください）。
- ファイアウォール破棄接続ログは有効なままです（標準の Windows
  設定。戻したい場合は Windows Defender ファイアウォールで
  オフにしてください）。
- v0.13.75 で修正：アンインストールはスタートアップショートカットの両方の名前（「Bot Guard Monitor.lnk」と旧名「BotGuard.lnk」）を、ユーザー用と全ユーザー用の両方から削除します。
- 国ロックを適用した場合は、アンインストール前に削除ボタンを押し、
  既定の受信ポリシーを先に戻してください。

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

현재 릴리스: **v0.13.75**, `BotGuard-Setup.exe` (2,547,200 bytes)

```
SHA256  0b89ec93c3560973fb5efefe17619734a37cc16f139125c54069c9ee9c40fd14
```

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

- v0.13.75 VirusTotal 보고서: **(링크는 작성자가 추가 예정 —
  https://www.virustotal.com 에서 `BotGuard-Setup.exe`를 업로드한 뒤
  분석 URL을 여기와 GitHub Release 노트에 붙여넣기)**
- 직접 다운로드한 사본을 업로드할 수도 있습니다. SHA256이 위와
  일치하면 같은 파일을 보는 것입니다.
- 일부 휴리스틱 탐지는 예상하세요. 서명 없이 서비스를 설치하고
  방화벽 규칙을 편집하는 프로그램은 설계상 스캐너에게 의심스럽게
  보입니다. 개수만이 아니라 *어떤* 엔진이 *왜* 탐지했는지로
  판단하세요.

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
  이동). 소켓은 모든 인터페이스에 바인딩하지만, 사람용 페이지
  (대시보드, 통계, 점검, 로그, 도움말, 업그레이드)는 기본적으로
  **이 PC(127.0.0.1)에만** 응답하고, 그 외에는 데이터 없는
  `Forbidden`을 반환합니다. 다른 PC에서 보려면 설정에서 명시적으로
  켜는 옵션이 필요하고, 추가로 2FA 로그인이 필요합니다. 이 포트를
  인터넷으로 포트 포워딩하지 마세요.
- 가짜 문 함정 포트(기본 23, 2323, 5900, 6379, 9200, 11211, 2375,
  27017, 여기에 가짜 AI 포트 11434, 1234, 7860)가 스캐너를
  기다립니다. 실제 서비스가 사용 중인 포트는 자동으로 건너뜁니다.
- 로그인 모니터링은 로컬 Windows 보안 이벤트 로그(4625/4624,
  SQL 18456, OpenSSH)를 읽습니다. 어디로도 보내지 않습니다.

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
- 포트 스캔 탐지를 위해 Windows 방화벽 삭제된 연결 로그
  (`pfirewall.log`)를 활성화합니다.
- 만들 수 있는 방화벽 규칙은 모두 `BotGuard`로 시작하여 Windows
  Defender 방화벽에서 감사할 수 있습니다: `BotGuard Ban <IP>`,
  `BotGuard Blacklist …`, `BotGuard Block AnyDesk/TeamViewer …`
  (해당 옵션을 체크한 경우에만. 원격 도구는 기본 허용),
  `BotGuard GeoAllow …`(국가 잠금을 적용한 경우에만. 기본 인바운드
  정책도 차단으로 설정되며 제거 버튼으로 복원됩니다).
- 랜섬웨어 감시: 안전한 위치(설치 폴더, `%ProgramData%\BotGuard\canary`, 공용 문서/바탕화면)에 `BotGuard-哨兵檔案-do-not-edit.txt` 감시 파일을 만듭니다. 문서/바탕화면은 Windows Defender 제어된 폴더 액세스가 꺼져 있거나 BotGuard.exe가 허용된 앱일 때만 사용합니다. 먼저 Defender에 묻고(`Get-MpPreference`) 차단될 쓰기는 시도하지 않으므로 Windows 보안 보호 기록에 나타나지 않습니다. 설정에 활성 감시 파일이 표시됩니다. 30초마다 확인. 탐지와 알림만 하며 다른 파일은 절대 수정하지 않습니다.
- `%ProgramData%\BotGuard\`에는 작은 라이선스 기록이 있습니다:
  체험 시작, 시계 되돌리기 방지 타임스탬프, 키별 활성화 기록
  (키 해시 + 기기 지문 — 키 자체는 절대 저장하지 않음). 같은 PC에서
  제거/재설치해도 체험이 초기화되거나 좌석을 하나 더 소비하지
  않습니다.

### 제거 — 삭제되는 것, 남는 것

트레이 메뉴 → 제거, 또는 Windows 설정 → 설치된 앱 → Bot Guard.
서비스를 중지하고 삭제하며, 이름이 `BotGuard`로 시작하는 방화벽
규칙을 **모두** 삭제하고, 레지스트리 항목, 바로 가기, 설치 폴더
(설정, 로그, 차단 목록)를 삭제합니다.

솔직히 말하면 다음은 남습니다. 수동으로 삭제할 수 있습니다:

- 위에 나열한 감시 파일(무해한 텍스트 파일).
- `%ProgramData%\BotGuard\` 라이선스/체험 기록(재설치로 체험을
  초기화할 수 없도록 의도적으로 유지. 원하지 않으면 폴더를
  삭제하세요).
- 방화벽 삭제된 연결 로그는 활성화된 상태로 남습니다(표준 Windows
  설정. 되돌리려면 Windows Defender 방화벽에서 끄세요).
- v0.13.75에서 수정: 제거 시 시작 프로그램 바로 가기의 두 이름("Bot Guard Monitor.lnk"와 옛 이름 "BotGuard.lnk")을 사용자용과 전체 사용자용 모두에서 삭제합니다.
- 국가 잠금을 적용했다면 제거 전에 제거 버튼을 눌러 기본 인바운드
  정책을 먼저 복원하세요.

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
