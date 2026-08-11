# 🔥 Network Attack Detection Lab

> **OPNsense Firewall + Suricata IDS — Attack Simulation & Detection**
> Kali Linux attacker · OPNsense/Suricata IDS · Metasploitable 2 target · Full attack-to-detection pipeline

![OPNsense](https://img.shields.io/badge/Firewall-OPNsense-orange)
![Suricata](https://img.shields.io/badge/IDS-Suricata-blue)
![Kali](https://img.shields.io/badge/Attacker-Kali_Linux-557C94?logo=kalilinux)
![MITRE](https://img.shields.io/badge/Framework-MITRE_ATT%26CK-orange)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📌 What Is This Project?

A fully functional network attack detection lab built on a personal laptop.
Simulates real attacker behaviour using Kali Linux and Metasploit against
an intentionally vulnerable target, with all traffic monitored and alerted
by OPNsense firewall running Suricata IDS — the same open-source stack
used in enterprise SOC environments.

---

## 🏗️ Network Topology

```
                    [ Internet / WAN ]
                           |
                    [ OPNsense FW ]
                    Suricata IDS
                    192.168.200.1
                    WAN: NAT | LAN: Host-only
                           |
              192.168.200.0/24 (internal)
             /                           \
    [ Kali Linux ]               [ Metasploitable 2 ]
    192.168.200.10                 192.168.200.20
    Attacker machine               Vulnerable target
    nmap · Metasploit              vsftpd 2.3.4 backdoor
```

---

## 🛠️ Tools Used

| Tool | Purpose | Cost |
|------|---------|------|
| OPNsense | Firewall + IDS platform | Free (BSD) |
| Suricata | Intrusion Detection System | Free (GPL) |
| Emerging Threats Rules | 40,000+ IDS signatures | Free community edition |
| Kali Linux | Attacker machine | Free |
| Metasploitable 2 | Vulnerable target | Free |
| VirtualBox | Hypervisor | Free |

**Total cost: $0**

---

## 🎯 Attacks Simulated & Detected

| Attack | Tool Used | Suricata Rule | MITRE Technique |
|--------|-----------|---------------|-----------------|
| Network port scan | nmap -sV | SID 2024364 — ET SCAN Nmap | T1046 |
| Service version scan | nmap -A | ET SCAN signatures | T1046 |
| VSFTPD 2.3.4 backdoor exploit | Metasploit | ET EXPLOIT vsftpd | T1190 |
| Malicious User-Agent | curl -A "BlackSun" | ET WEB_CLIENT | T1071.001 |
| Root shell gained | msfconsole | Post-exploit detection | T1059 |

---

## 📋 Key Detection Evidence

- **Nmap scan** — SID 2024364 triggered in both `eve.json` and OPNsense GUI
- **VSFTPD backdoor** — Metasploit module `vsftpd_234_backdoor` gained root shell
- **eve.json** — raw JSON alert output confirmed end-to-end detection pipeline
- **OPNsense GUI** — visual alert dashboard showing source IP, destination, rule fired

---

## 🔍 Key Suricata Detection Queries (eve.json)

```bash
# View all alerts in real time
tail -f /var/log/suricata/eve.json | python3 -m json.tool

# Filter only alerts (not other event types)
cat /var/log/suricata/eve.json | python3 -c "
import sys,json
for line in sys.stdin:
    e=json.loads(line)
    if e.get('event_type')=='alert':
        print(e['alert']['signature'],'|',e['src_ip'],'->',e['dest_ip'])
"

# Count alerts by signature
cat /var/log/suricata/eve.json | python3 -c "
import sys,json
from collections import Counter
sigs=[]
for line in sys.stdin:
    e=json.loads(line)
    if e.get('event_type')=='alert':
        sigs.append(e['alert']['signature'])
for s,c in Counter(sigs).most_common(10):
    print(c,s)
"
```

---

## 📁 Repository Structure

```
opnsense-lab/
├── README.md
├── docs/
│   ├── 01-network-setup.md
│   ├── 02-opnsense-install.md
│   ├── 03-suricata-config.md
│   ├── 04-kali-metasploitable-setup.md
│   ├── 05-attack-simulation.md
│   └── 06-detection-analysis.md
├── configs/
│   └── suricata-rules/     # Custom local rules
├── playbooks/
│   └── nmap-detection-response.md
└── screenshots/            # Evidence screenshots
```

---

## 🗺️ Roadmap

- [x] OPNsense firewall setup with dual-NIC configuration
- [x] Suricata IDS with Emerging Threats ruleset
- [x] Kali Linux attacker and Metasploitable 2 target
- [x] Nmap scan detection (SID 2024364)
- [x] VSFTPD backdoor exploit and detection
- [x] eve.json raw log analysis
- [ ] Custom Suricata rules for lab-specific detections
- [ ] Forward eve.json to Wazuh SIEM for centralised analysis
- [ ] Add SSH brute force detection scenario

---

## 🔗 Related Project

This lab pairs with my SIEM lab:
[OpenSOC Lab](https://github.com/venomx001/opensoc-lab) — Wazuh SIEM + Windows endpoint detection

Together they demonstrate the complete attack-to-detection pipeline:
- OpenSOC Lab = endpoint telemetry and SIEM analysis
- This lab = network-level attack simulation and IDS detection

---

## 👤 Author

**[Your Name]**
Fresher SOC Analyst | Blue Team Enthusiast
[LinkedIn] · [GitHub]

> ⭐ Star the repo if this helped you!

---

## 📄 License

MIT License
