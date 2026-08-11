# 04 — Kali Linux and Metasploitable 2 Setup

## Kali Linux Setup

### Option A — Use Existing Kali VM (Recommended)

If you already have a Kali VM, just add the vboxnet1 adapter:

1. Shut down Kali VM
2. Settings → Network → Adapter 2:
   - ✅ Enable Network Adapter
   - Attached to: Host-only Adapter
   - Name: vboxnet1
3. Start Kali VM

Verify new interface got IP:
```bash
ip addr show
# Look for eth1 with 192.168.200.x
```

### Option B — Create New Kali VM

VM specs:
- Name: kali-attacker
- Type: Linux / Debian (64-bit)
- RAM: 1536 MB
- CPUs: 2
- Disk: 25 GB
- Network: Host-only → vboxnet1

Download: https://www.kali.org/get-kali/#kali-installer-images
Select: Kali Linux 64-bit Installer

### Verify Kali Connectivity

```bash
# Check IP on lab interface
ip addr show eth1
# Should show 192.168.200.10

# Test OPNsense reachability
ping -c 3 192.168.200.1

# Test Metasploitable reachability (after it's set up)
ping -c 3 192.168.200.11
```

### How to Revert Kali Changes

To remove the vboxnet1 adapter and restore original state:
1. Shut down Kali VM
2. Settings → Network → Adapter 2
3. Uncheck "Enable Network Adapter"
4. Click OK

Or restore from snapshot taken before adding adapter.

---

## Metasploitable 2 Setup

### What is Metasploitable 2?

Metasploitable 2 is an intentionally vulnerable Linux VM created by
Rapid7 (makers of Metasploit) for security training. It contains
dozens of real vulnerabilities including:
- VSFTPD 2.3.4 backdoor (CVE-2011-2523)
- Samba usermap script vulnerability
- UnrealIRCd backdoor
- Weak SSH credentials
- Vulnerable web applications (DVWA, Mutillidae)

It is completely safe to run in an isolated lab environment.

### Download

URL: https://sourceforge.net/projects/metasploitable/files/Metasploitable2/
File: metasploitable-linux-2.0.0.zip (approximately 800MB)

### Extract

```bash
cd ~/Downloads
unzip metasploitable-linux-2.0.0.zip
ls metasploitable-linux-2.0.0/
# Should show: Metasploitable.vmdk
```

### Create VM in VirtualBox

- Name: metasploitable2
- Type: Linux / Ubuntu (64-bit)
- RAM: 512 MB
- CPUs: 1
- Disk: Use existing → navigate to Metasploitable.vmdk

Network:
- Adapter 1: Host-only → vboxnet1

### First Boot

No installation needed — just start the VM.

Login credentials:
- Username: msfadmin
- Password: msfadmin

Check IP:
```bash
ifconfig
# eth0 should show 192.168.200.11
```

### Snapshot

Right-click metasploitable2 → Snapshots → Take
Name: metasploitable-clean

### Services Running on Metasploitable 2

| Port | Service | Vulnerability |
|------|---------|--------------|
| 21 | FTP (vsftpd 2.3.4) | Backdoor — instant root |
| 22 | SSH | Weak credentials |
| 23 | Telnet | Cleartext, weak creds |
| 80 | HTTP (Apache) | Multiple web vulns |
| 139/445 | Samba | Usermap script RCE |
| 3306 | MySQL | No root password |
| 5432 | PostgreSQL | Default credentials |
| 6667 | IRC (UnrealIRCd) | Backdoor |
| 8180 | Tomcat | Default credentials |
