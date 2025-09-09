# Home Cybersecurity Lab — Step‑by‑Step Setup Checklist (Zero‑Budget, VirtualBox, Windows + Linux, Security Onion, Wazuh)


> **Goal:** Build a complete, no‑cost home lab that lets you practice **red**, **blue**, and **purple** team skills using **VirtualBox**,
>  **Windows + Linux VMs**, **Security Onion** (network monitoring/IDS), and **Wazuh** (endpoint security & SIEM).

---

## 0) Topology at a Glance

**Virtual networks (VirtualBox):**
- **NAT** — for Internet updates/downloads (Adapter 1 on every VM).
- **Host‑Only** (e.g., `vboxnet0`, `192.168.56.0/24`) — your internal lab LAN (Adapter 2 on every VM).  
  Set adapter **Promiscuous Mode = Allow All** on Security Onion to see all traffic.

**Core VMs (suggested hostnames/IPs on Host‑Only):**
- `KALI` — Attacker workstation (Kali Linux) → `192.168.56.10`
- `WINLAB` — Windows 10/11 victim workstation → `192.168.56.20`
- `WEB01` — Ubuntu/Debian server (runs DVWA/Juice Shop, SSH, etc.) → `192.168.56.30`
- `WAZUH` — Wazuh single‑node (manager + indexer + dashboard) → `192.168.56.40`
- `SO-BOX` — Security Onion (Standalone) → `192.168.56.50`

> **Tip:** Keep Adapter 1 = **NAT** (for Internet) and Adapter 2 = **Host‑Only** (for lab). Assign static IPs only on the Host‑Only adapter.

---

## 1) Host Machine Prep
**Hardware**: 4C/8T CPU (or better), **32 GB RAM (ideal)** / **16 GB (minimum)**, **300+ GB** free SSD/HDD.  
**Enable virtualization** in BIOS/UEFI (Intel VT‑x / AMD‑V).  
**Install Oracle VirtualBox** + **Extension Pack**.  
Create **Host‑Only network** `vboxnet0` (**DHCP ON**: `192.168.56.100–200`).  
(Optional) Create a **NAT Network** if you prefer (“NAT Network” vs per‑VM “NAT”).

**Where to read more:** VirtualBox Chapter 6 — Virtual Networking.  

---

## 2) Download ISOs / Images (All Free)

**Windows 10/11 ISO** (for non‑activated lab use).  
**Kali Linux** ISO or **prebuilt VirtualBox image**.  
**Ubuntu Desktop** (or **Debian netinst**) for `WEB01` / Wazuh base.  
**Security Onion 2.4** ISO.

> **Verify checksums/signatures** for all downloads (Kali, Debian, Ubuntu, Security Onion provide official instructions).

---

## 3) Create the VMs (Suggested Minimum Specs)

> Adjust down if RAM is tight; keep Security Onion & Wazuh as “priority” for RAM/CPU.

**KALI** (Attacker)
- 2 vCPU, **2–4 GB RAM**, 40 GB disk
- NIC1: NAT, NIC2: Host‑Only (`192.168.56.10/24`)

**WINLAB** (Windows 10/11)
- 2 vCPU, **4–6 GB RAM**, 64 GB disk
- NIC1: NAT, NIC2: Host‑Only (`192.168.56.20/24`)

**WEB01** (Ubuntu/Debian Server)
- 2 vCPU, **2–3 GB RAM**, 40 GB disk
- NIC1: NAT, NIC2: Host‑Only (`192.168.56.30/24`)

**WAZUH** (Ubuntu 22.04 LTS recommended)
- 2–4 vCPU, **6–8 GB RAM**, 80–120 GB disk
- NIC1: NAT, NIC2: Host‑Only (`192.168.56.40/24`)

**SO-BOX** (Security Onion 2.4 Standalone/Eval)
- 4 vCPU, **8–12 GB RAM**, 120–250 GB disk
- NIC1: NAT, NIC2: Host‑Only (`192.168.56.50/24`)
- On NIC2, set **Promiscuous Mode = Allow All**

**After each OS install:**  
☐ **Take a snapshot**: “Base‑OS‑Clean”.

---

## 4) Install & Baseline the Operating Systems

**KALI**
- Install / import prebuilt image → update: `sudo apt update && sudo apt full-upgrade -y`
- Tools are pre‑installed (nmap, metasploit, hydra, gobuster, sqlmap, wireshark, etc.)

**WINLAB (Windows 10/11)**
- Install from ISO → choose **local account** if desired.
- Update Windows; install **7‑Zip**, **Chrome/Firefox**, **.NET Runtime** (if asked).
- Disable sleep/hibernation for stability in labs.

**WEB01 (Ubuntu/Debian)**
- Install minimal server or desktop.
- `sudo apt update && sudo apt -y upgrade`
- Install services you’ll target: `sudo apt -y install openssh-server apache2 mysql-server`
- Optionally deploy a vulnerable app:
  - **DVWA** (PHP/MySQL) or **OWASP Juice Shop** (Node.js).

**Take a snapshot** after baselining: “Post‑Updates”.

---

## 5) Network & IP Configuration

On Host‑Only adapter of each VM:
- `KALI` → `192.168.56.10/24` (GW blank, DNS optional)
- `WINLAB` → `192.168.56.20/24`
- `WEB01` → `192.168.56.30/24`
- `WAZUH` → `192.168.56.40/24`
- `SO-BOX` → `192.168.56.50/24`

Verify **inter‑VM ping** on Host‑Only: `ping 192.168.56.20` (from Kali, etc.)  
Verify **Internet** from each VM via NAT: `curl ifconfig.me` (Linux) / open browser (Windows).

---

## 6) Deploy Security Onion (Blue Team — Network)

1. **Attach ISO**, boot `SO-BOX`.  
2. Choose **Standalone / Evaluation** (single host) during setup.  
3. **Management interface** = Host‑Only adapter.  
4. **Monitor interface** = same Host‑Only adapter (lab‑friendly), and set **Promiscuous = Allow All** in VirtualBox.  
5. Complete installer; set admin credentials; reboot.  
6. Access the web UI: `https://192.168.56.50/` (accept self‑signed cert).

**What you get:** Zeek, Suricata, full‑packet capture (if enabled), and dashboards (SOC).  
**Snapshot:** “SO‑Ready”.

---

## 7) Deploy Wazuh (Blue Team — Endpoint)

**On `WAZUH` (Ubuntu 22.04):**
1. Update OS and install prerequisites.
2. Install **Wazuh single‑node** (manager + indexer + dashboard) using the official guide.  
3. Confirm services are up and web UI works: `https://192.168.56.40/`.

**Install Agents**
- **Windows agent** on `WINLAB`: run the Wazuh Agent installer, set **Manager IP = 192.168.56.40**.
- **Linux agent** on `WEB01`: install via apt/yum per docs, set the same Manager IP.

**Enrich Windows telemetry**
- Install **Sysmon** with the **SwiftOnSecurity** config to capture rich events (process, network, DNS).  
- Wazuh has rules to parse many Sysmon events; you’ll see detections quickly.

**Snapshot:** “Wazuh‑Ready”.

---

## 8) Quality‑of‑Life (Optional but Recommended)

Install **Git** on Linux VMs, and **VS Code** for editing configs.  
Add **osquery** on Windows & Linux; forward to Wazuh (optional).  
Time sync: install `chrony` or `systemd-timesyncd` to keep timestamps aligned.  
Create **shared folder** in VirtualBox to move notes/tools between host & VMs.

---

## 9) Red/Blue Mini‑Exercises (Validate Your Lab)

> Run these in order and verify both **Security Onion** (network alerts) and **Wazuh** (endpoint alerts) light up.

### A) Discovery & Scanning
- From `KALI`:
  - `nmap -sn 192.168.56.0/24` (ping sweep)
  - `nmap -sS -p- -T4 192.168.56.20` (stealth full‑port scan of `WINLAB`)
- **Expected:** Suricata “ET SCAN” alerts in Security Onion; Zeek conn logs; Wazuh may note firewall/process events.

### B) SSH Brute‑Force (Simulated)
- Ensure `WEB01` has SSH enabled; create a low‑priv user.
- From `KALI`: `hydra -l test -P /usr/share/wordlists/rockyou.txt ssh://192.168.56.30`
- **Expected:** SO shows brute‑force alerts; Wazuh shows auth failures from `/var/log/auth.log`.

### C) Web Attacks against DVWA/Juice Shop
- From `KALI`, run `gobuster dir -u http://192.168.56.30 -w /usr/share/wordlists/dirb/common.txt`
- Try `sqlmap -u "http://192.168.56.30/vulnerable.php?id=1" --batch` (adjust to DVWA route).  
- **Expected:** HTTP IDS alerts in SO; app/system logs to Wazuh.

### D) File Integrity & Malware Test (Safe)
- On `WINLAB`, create the **EICAR** test file in Downloads.  
- **Expected:** If AV is present it should trigger; Wazuh FIM (if enabled) and Sysmon will record file/process events.

### E) Lateral Movement (Basics)
- Share a folder on `WINLAB`; from `KALI`, attempt access with wrong creds.  
- **Expected:** Failed auths in logs; SMB/NTLM traffic seen by SO; Sysmon events on Windows.

---

## 10) Dashboards & What to Look For

- **Security Onion (SOC):** Check **Dashboards → Suricata → Top Signatures**, **Zeek → Connections/DNS/HTTP**.  
- **Wazuh Dashboard:** Explore **Security Events**, **Integrity Monitoring**, **Vulnerabilities**, **Sysmon**.  
- Build simple **detections**: multiple failed logons, odd parent/child process (e.g., `WINWORD.exe → powershell.exe`), suspicious PowerShell flags, new local admin creation, etc.

---

## 11) Snapshots & Reset Strategy

- After each major milestone: **snapshot** (`Base‑OS‑Clean`, `Post‑Updates`, `SO‑Ready`, `Wazuh‑Ready`, `Lab‑Ready`).  
- Break the lab? **Revert** the affected VM only. Take a new snapshot before risky tests.

---

## 12) Troubleshooting Quick Wins

- **No traffic in SO?** Ensure **Promiscuous Mode = Allow All** on SO’s Host‑Only NIC; put test VMs on the same Host‑Only network.  
- **Agents not connecting?** Verify Wazuh Manager IP, firewall rules, and time sync.  
- **Windows install wants Microsoft Account?** Use offline/local account methods or installer options.  
- **Slow VMs?** Reduce display RAM/CPU cores on non‑critical VMs, disable animations, and close browsers.

---

## 13) Stretch Goals (Optional)

- Add **pfSense/OPNsense** VM to segment NAT ↔ lab.  
- Try **Caldera / Atomic Red Team** for repeatable attack chains.  
- Add **Fleet + osquery**; ship logs to Wazuh.  
- Use **Kali Purple** for defensive content.  
- Export PCAPs from SO and practice in Wireshark.

---

## 14) References & Official Guides

- **Security Onion 2.4 install & ISO download (official docs)**.  
- **Wazuh installation (server & agents, official docs)**.  
- **VirtualBox networking (official manual, Chapter 6)**.  
- **Windows 10/11 official ISO downloads**.  
- **Kali Linux downloads & verification (official)**.  
- **Ubuntu & Debian official downloads**.  
- **Sysmon config by SwiftOnSecurity (GitHub)**.

---

## 15) One‑Page Checklist (Print This)

- [ ] Host ready (VT‑x/AMD‑V, RAM/disk OK).  
- [ ] VirtualBox + Extension Pack installed.  
- [ ] Host‑Only network `vboxnet0` created.  
- [ ] ISOs downloaded & verified (Win/Kali/Ubuntu-or-Debian/SO).  
- [ ] VMs created: KALI, WINLAB, WEB01, WAZUH, SO‑BOX.  
- [ ] Static IPs on Host‑Only set.  
- [ ] Security Onion installed (Standalone), UI reachable.  
- [ ] Wazuh single‑node installed, UI reachable.  
- [ ] Wazuh agents on Windows & Linux registered.  
- [ ] Sysmon + SwiftOnSecurity config on Windows.  
- [ ] Mini‑exercises run; alerts visible in SO & Wazuh.  
- [ ] Snapshots taken after milestones.

---

### Notes
- Keep everything on **Host‑Only** for safety. Use **NAT** only for updates & package installs.  
- This lab is **for learning**. Never target networks/systems you don’t own or have permission to test.

