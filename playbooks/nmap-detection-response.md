# Playbook: Nmap Scan Detection Response

**Alert:** ET SCAN Nmap Scripting Engine User-Agent Detected (SID 2024364)
**Severity:** Medium
**MITRE ATT&CK:** T1046 — Network Service Discovery
**Tactic:** Discovery

---

## What This Alert Means

An Nmap scan was detected on the network. Nmap is a network scanning tool
used by both legitimate administrators and attackers.

Attackers use Nmap as the first step after gaining network access to:
- Discover what hosts are alive
- Find open ports and running services
- Identify operating systems and software versions
- Plan their next attack based on discovered vulnerabilities

---

## Triage Steps

### Step 1 — Identify the Source
In OPNsense GUI → Alerts tab:
- Note the **Source IP** of the scan
- Note the **Destination IP** being scanned
- Note the **Timestamp**

### Step 2 — Determine if Legitimate
Ask these questions:
- Is the source IP a known admin machine?
- Was a scheduled scan expected at this time?
- Is this from an approved vulnerability scanner?

**Signs of malicious scanning:**
- Unknown source IP
- Scanning at unusual hours
- Scanning multiple hosts rapidly
- Aggressive scan types (-A, -sS, -p-)

**Signs of legitimate scanning:**
- Known IT admin IP
- Scheduled maintenance window
- Single targeted host

### Step 3 — Gather Evidence
```bash
# In OPNsense shell — extract full alert details
cat /var/log/suricata/eve.json | python3 -c "
import sys, json
for line in sys.stdin:
    e = json.loads(line)
    if e.get('event_type') == 'alert' and '2024364' in str(e.get('alert',{}).get('signature_id','')):
        print(json.dumps(e, indent=2))
"
```

### Step 4 — Assess Scope
- Check if the same source IP triggered other alerts
- Check if the scan was followed by exploit attempts
- Check if the scanned host shows unusual outbound connections

---

## Response Actions

### If False Positive (Legitimate Admin Scan):
1. Document: who ran it, when, why
2. Add source IP to whitelist if recurring
3. Create scheduled scan policy
4. Close the alert as false positive

### If True Positive (Malicious Scan):
1. **Document** — screenshot all alerts, note timestamp and IPs
2. **Isolate** — block source IP at firewall if in production
3. **Investigate** — check what happened after the scan
4. **Hunt** — look for lateral movement or exploitation attempts
5. **Report** — create incident report

---

## Hunting Queries

After a scan alert, search for follow-up activity:

```bash
# Check all alerts from same source IP (replace with actual IP)
cat /var/log/suricata/eve.json | python3 -c "
import sys, json
for line in sys.stdin:
    e = json.loads(line)
    if e.get('src_ip') == '192.168.200.10':
        if e.get('event_type') == 'alert':
            print(e['timestamp'], e['alert']['signature'])
"

# Check for exploit attempts after scan
cat /var/log/suricata/eve.json | grep "exploit\|backdoor\|shellcode"

# Check for connections on unusual ports after scan
cat /var/log/suricata/eve.json | grep '"dest_port": 6200\|"dest_port": 4444\|"dest_port": 1337'
```

---

## MITRE ATT&CK Context

| Phase | Technique | What to Look For Next |
|-------|-----------|----------------------|
| Discovery | T1046 Nmap scan | ← You are here |
| Exploitation | T1190 Service exploit | Exploit alerts on found ports |
| Execution | T1059 Command shell | Shell connection alerts |
| Persistence | T1053 Scheduled task | New service/task creation |
| Exfiltration | T1041 C2 channel | Outbound connections |

---

## Lab Exercise

1. Run: `nmap -sV 192.168.200.11` from Kali
2. Find the alert in OPNsense → Alerts tab
3. Answer these questions:
   - What SID fired?
   - What category was it?
   - How many packets were involved?
   - What service versions did nmap discover?
4. Now run: `nmap -A 192.168.200.11` — how many new alerts appeared?
5. Write your own local.rules entry to detect this specific scan type
