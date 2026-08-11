# Incident Report Template

Use this template for every attack simulation you document.
This mirrors real SOC analyst documentation standards.

---

## Incident Details

| Field | Value |
|-------|-------|
| Incident ID | IR-[YYYYMMDD]-[NUMBER] e.g. IR-20240115-001 |
| Date/Time Detected | |
| Lab Environment | OPNsense Network Attack Detection Lab |
| Analyst | |
| Severity | Critical / High / Medium / Low |
| Status | Open / Closed |

---

## 1. Executive Summary

(2-3 sentences: what attack was simulated, what was detected, outcome)

---

## 2. Attack Details

**Attack type:**
**Tool used:**
**Source IP:**
**Target IP:**
**Target port/service:**

**MITRE ATT&CK mapping:**
| Tactic | Technique | ID |
|--------|-----------|-----|
| | | |

---

## 3. Detection Evidence

**Suricata SID triggered:**
**Rule description:**
**Alert count:**
**First seen:**
**Last seen:**

**eve.json sample alert:**
```json
(paste relevant eve.json entry here)
```

**OPNsense GUI screenshot:** (attach)

---

## 4. Timeline

| Time | Event |
|------|-------|
| | Attack initiated from Kali |
| | First Suricata alert generated |
| | Attack completed |
| | Investigation started |

---

## 5. Findings

**Was the attack detected?** Yes / No / Partial

**Detection method:**
- [ ] Suricata ET rules
- [ ] Custom local.rules
- [ ] eve.json analysis
- [ ] OPNsense GUI alerts

**Evidence quality:**
- [ ] Alert in OPNsense GUI
- [ ] Alert in eve.json
- [ ] Full packet capture
- [ ] Timeline reconstructed

---

## 6. Gaps Identified

**What was NOT detected?**
**Why was it missed?**
**How to improve detection?**

---

## 7. Recommendations

1.
2.
3.

---

## 8. Lessons Learned

**What worked well:**
**What needs improvement:**
**New detection rule written:** Yes / No

---

*Report by: [Name] | Date: [Date]*
