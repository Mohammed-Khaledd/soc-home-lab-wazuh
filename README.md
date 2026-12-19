# 🛡️ SOC Home Lab — Wazuh + Sysmon Detection & Investigation

A hands-on SOC home lab built in VirtualBox to simulate real attacks and practice detection, investigation and reporting with **Wazuh SIEM** and **Sysmon**. Every attack was detected, investigated and mapped to **MITRE ATT&CK**.

| | |
|---|---|
| **Author** | Mohamed Khaled — SOC Analyst |
| **Date** | April 2026 |
| **SIEM** | Wazuh 4.9.2 (Manager + Indexer + Dashboard) |
| **Telemetry** | Sysmon v15.20 (sysmon-modular config by Olaf Hartong) |
| **Environment** | VirtualBox, bridged network |

---

## 🏗️ Lab Architecture

```
┌──────────────────────────┐          bridged network          ┌──────────────────────────┐
│  Kali Linux 192.168.1.47 │ ────────── attacks ─────────────► │ Windows 11 Pro           │
│  • Attacker              │                                   │ 192.168.1.65             │
│  • Wazuh all-in-one      │ ◄──── Security / System /  ────── │ • Victim                 │
│    (Manager/Indexer/UI)  │       Application / Sysmon logs   │ • Wazuh Agent + Sysmon   │
└──────────────────────────┘                                   └──────────────────────────┘
```

| Tool | Version | Purpose |
|---|---|---|
| Wazuh SIEM | 4.9.2 | Monitoring & alerting |
| Sysmon | v15.20 | Advanced Windows event logging |
| NetExec | latest | SMB brute force |
| Nmap | 7.95 | Network reconnaissance |
| hping3 | latest | SYN flood simulation |

---

## ⚔️ Scenario 1 — SMB Brute Force (T1110.001)

**Attack** — password guessing against the `Administrator` account over SMB (445):

```bash
netexec smb 192.168.1.65 -u Administrator -p /tmp/passwords.txt
```

**Detection** — Wazuh alerted on Windows **Event ID 4625** (logon failure). The Threat Hunting dashboard showed **1,363 events**, **475 authentication failures** and **284 alerts at level 12+**, and the MITRE ATT&CK view mapped them to Brute Force automatically.

**Investigation** — alert details exposed the full picture: source `192.168.1.47`, target `Administrator`, **NTLM** authentication, **Logon Type 3** (network), status `0xC000006D` (bad username or password).

| IOC | Value |
|---|---|
| Source IP | 192.168.1.47 |
| Target account | Administrator |
| Target port | 445 (SMB) |
| Auth package | NTLM (NtLmSsp) |
| Logon type | 3 (Network) |
| Event ID | 4625 |
| Wazuh rule IDs | 60122, 60204 |
| Total failures | 475 |

---

## 🧰 Scenario 2 — Attacker Tool Drop (T1105)

**Attack** — simulated post-exploitation tool transfer by creating known hacking-tool filenames in a world-writable folder:

```powershell
New-Item -Path "C:\Users\Public\mimikatz.exe" -ItemType File
New-Item -Path "C:\Users\Public\nc.exe"       -ItemType File
New-Item -Path "C:\Users\Public\pwdump.exe"   -ItemType File
```

**Detection** — **Sysmon Event ID 11 (FileCreate)** surfaced in Wazuh as *"Executable file dropped"*.

| Field | Value |
|---|---|
| Sysmon Event ID | 11 (File Created) |
| Source process | `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe` |
| Target file | `C:\Users\Public\mimikatz.exe` |
| Channel | Microsoft-Windows-Sysmon/Operational |

---

## 🔭 Additional Activity

- **Nmap** SYN scan with service/OS detection → open ports **135, 139, 445**, OS Windows 10/11 (**T1046**).
- **hping3** SYN flood on port 445 (**T1498**) — not visible in host-based logs, which shows why network monitoring (IDS/IPS) is needed alongside a host-based SIEM.

---

## 🗺️ MITRE ATT&CK Mapping

| Activity | Tactic | ID | Technique |
|---|---|---|---|
| SMB brute force | Credential Access | T1110.001 | Password Guessing |
| Tool drop | Command & Control | T1105 | Ingress Tool Transfer |
| Nmap scan | Discovery | T1046 | Network Service Discovery |
| SYN flood | Impact | T1498 | Network Denial of Service |

---

## ✅ Recommendations

1. **Account lockout** after 5 failed logons.
2. **Restrict SMB (445)** to authorized systems with firewall rules and segmentation.
3. **File Integrity Monitoring** for known tool names in sensitive folders.
4. **Application allow-listing** to block unauthorized executables.
5. **Custom Wazuh rules** for many failed logons in a short window, with automated active response.

## 📚 Lessons Learned

- Sysmon gives far richer telemetry than native Windows logging.
- Brute force creates a flood of 4625 events — easy to catch with the right rule.
- Sysmon Event ID 11 is key for spotting post-exploitation tool drops.
- ATT&CK mapping makes findings easy to communicate.
- Network-layer attacks need network-based monitoring too.

---

> ⚠️ All activity was performed in an isolated lab against systems owned by the author, for learning and portfolio purposes.
