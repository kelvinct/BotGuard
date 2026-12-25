# Bot Guard — Security & Trust

Bot Guard is **closed-source and not code-signed yet**. It asks for
administrator rights, installs a Windows service, and can change Windows
Firewall rules — so you are right to ask questions before installing it.
This page lists exactly what it does, so you can verify it yourself
instead of taking the author's word for it. If anything below does not
match what you observe, do not install it, and please report it.

**Safest first step:** use the 30-day trial in a virtual machine or on a
non-critical PC first, and watch it with Process Monitor / Wireshark
(steps below) before putting it on a production machine.

## Verify the file you downloaded (SHA256)

Current release: **v0.13.73**, `BotGuard-Setup.exe`
(2,445,824 bytes)

```
SHA256  0cb3425fbc47366f39c4852c18754ebec57280aed485d507a553a2e6b12d291c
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

## VirusTotal

- VirusTotal report for v0.13.73: **(link to be added by the author —
  upload `BotGuard-Setup.exe` at https://www.virustotal.com, then paste
  the analysis URL here and in the GitHub Release notes)**
- You can also upload your downloaded copy yourself; its SHA256 should
  match the hash above, which means you are looking at the same file.
- Expect some heuristic detections: an unsigned program that installs a
  service and edits firewall rules looks suspicious to scanners by
  design. Judge the report by *which* engines flag it and why, not only
  the count.

## Network behaviour — the complete list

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

## What install changes on your PC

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
  sentinel files in the install folder, Documents, Desktop and the
  Public Documents/Desktop folders, and checks them every 30 seconds.
  Detect-and-alert only; it never modifies your other files.
- `%ProgramData%\BotGuard\` holds small licence records: trial start,
  a clock-rollback guard timestamp, and per-key activation records
  (key hash + machine fingerprint — never the key itself), so
  uninstall/reinstall on the same PC does not reset the trial or burn
  another licence seat.

## Uninstall — what is removed, what remains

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
- If you applied the country lock, press its Remove button before
  uninstalling so the default inbound policy is restored first.

## Try it in a VM and watch it yourself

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

## Honest notes

- **Unsigned:** Windows SmartScreen will warn ("More info → Run
  anyway"). A signing certificate costs real money before first
  revenue; the plan is to sign once sales cover it. Until then the
  hash + VirusTotal + VM test above are the verification path.
- **Closed source:** you cannot audit the code. The behaviour list
  above is written to be checkable from outside; if observed behaviour
  ever contradicts it, treat that as a bug or a breach and say so.
- Bot Guard blocks password guessing; it does not replace strong
  passwords, MFA, VPN, patching, or a supported Windows version.

## Reporting a security issue

Please contact the seller through the Gumroad product page with your
order email. Never post a licence key publicly.
