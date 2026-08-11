# 03 — Suricata IDS Configuration

## What is Suricata?

Suricata is a free, open-source Network Intrusion Detection System (IDS).
It monitors network traffic in real time and matches it against thousands
of signatures (rules). When traffic matches a rule, it generates an alert.

In this lab, Suricata runs on OPNsense and monitors all traffic on the
LAN interface (em1) between Kali and Metasploitable.

## Installation

Suricata comes pre-installed in OPNsense 26.7.
Verify via: System → Firmware → Packages → search "suricata"
Version: suricata 8.0.6

## Configuration — OPNsense GUI

Access from Kali browser: https://192.168.200.1
Services → Intrusion Detection → Administration

### Settings Tab

| Setting | Value | Why |
|---------|-------|-----|
| Enabled | ✅ checked | Turns on Suricata |
| Capture mode | PCAP live mode (IDS) | Detection only, no blocking |
| Promiscuous mode | ✅ checked | See ALL traffic on interface |
| Interfaces | LAN | Monitor internal lab network |
| Enable syslog alerts | ✅ checked | Log to system log |
| Enable eve syslog output | ✅ checked | Enable JSON log file |

Click Apply after changes.

### Download Tab — Rules

Select these rulesets (balanced for 1GB RAM):
- ✅ ET open/emerging-attack_response
- ✅ ET open/emerging-exploit
- ✅ ET open/emerging-malware
- ✅ ET open/emerging-scan
- ✅ ET open/emerging-web_server
- ✅ ET open/drop
- ✅ ET open/botcc

Click "Download & Update Rules" → wait 2-3 minutes.

Do NOT select all rulesets — too heavy for 1GB RAM VM.

## Verify Suricata is Running

From OPNsense console → option 8 (Shell):

```bash
# Check process
ps aux | grep suricata

# Check log directory
ls /var/log/suricata/
# Should show: eve.json, stats.log, latest.log

# Check PID file
cat /var/run/suricata.pid
```

## Key Log Files

| File | Purpose |
|------|---------|
| /var/log/suricata/eve.json | All events in JSON format — main alert file |
| /var/log/suricata/stats.log | Suricata performance statistics |
| /var/log/suricata/latest.log | Latest Suricata engine messages |

## Suricata Interface Configuration

OPNsense 26.7 Suricata config file location:
```
/usr/local/etc/suricata/suricata.yaml
```

LAN interface name: em1 (confirmed via ifconfig)

To start Suricata manually on correct interface:
```bash
suricata -c /usr/local/etc/suricata/suricata.yaml -i em1 -l /var/log/suricata/ -D
```

## Monitor Live Alerts

```bash
# Watch eve.json in real time
tail -f /var/log/suricata/eve.json

# Filter only alert events
cat /var/log/suricata/eve.json | grep '"event_type":"alert"'

# Count alerts by signature
cat /var/log/suricata/eve.json | grep "signature" | sort | uniq -c | sort -rn
```

## Important Note on Flat Network Detection

In a host-only VirtualBox network, all VMs communicate directly without
routing through OPNsense. This means Suricata must use promiscuous mode
to capture traffic it is not the destination for.

Both the OPNsense VM adapter AND the vboxnet1 host interface must have
promiscuous mode enabled for full traffic visibility.
