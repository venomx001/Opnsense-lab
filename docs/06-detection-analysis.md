# Detection Analysis — What Suricata Caught

## End-to-End Pipeline Confirmed

```
Kali (attacker) → sends attack traffic
       ↓
OPNsense LAN interface → Suricata inspects every packet
       ↓
Rule match found → alert generated
       ↓
eve.json → raw structured JSON log
       ↓
OPNsense Web GUI → visual alert dashboard
```

## Alert 1 — Nmap Scan Detection

Attack command:
nmap -sV 192.168.200.20

Suricata rule triggered: SID 2024364
ET SCAN Nmap Scripting Engine User-Agent Detected
MITRE mapping: T1046 — Network Service Discovery

## Alert 2 — VSFTPD Backdoor Exploit

Metasploit module: exploit/unix/ftp/vsftpd_234_backdoor
Result: Root shell obtained — uid=0(root) gid=0(root)
MITRE mapping: T1190 — Exploit Public-Facing Application

## Alert 3 — Malicious User-Agent

Command: curl -A "BlackSun" http://192.168.200.20
Suricata rule triggered: ET WEB_CLIENT category
MITRE mapping: T1071.001 — Web Protocols

## Key Findings

1. Suricata detected Nmap scanning immediately
2. VSFTPD exploit traffic captured in eve.json with full session details
3. Custom User-Agent strings trigger ET rules reliably
4. OPNsense GUI and eve.json both confirmed identical alerts
5. Detection pipeline confirmed end-to-end
