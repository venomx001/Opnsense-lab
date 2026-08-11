# 02 — OPNsense Installation

## VM Specifications

| Setting | Value |
|---------|-------|
| Name | opnsense-fw |
| Type | BSD |
| Version | FreeBSD (64-bit) |
| RAM | 1024 MB |
| CPUs | 1 |
| Disk | 16 GB |
| Adapter 1 | NAT (WAN) |
| Adapter 2 | Host-only vboxnet1 (LAN) |

## Important VirtualBox Storage Fix

OPNsense ISO must be attached to IDE controller, not SATA.
SATA is for hard disks. EFI firmware boots optical media from IDE only.

```
Storage layout required:
Controller: IDE
  ├── opnsense-fw.vdi  (hard disk)
  └── OPNsense-26.7-dvd-amd64.iso  (installer)
```

Steps:
1. Settings → Storage → Add Controller → PIIX4 (Default IDE)
2. Click IDE Controller → Add Optical Drive
3. Choose OPNsense ISO file
4. Click OK

## VirtualBox Network Adapter Settings

Both adapters need Promiscuous Mode set to "Allow All":
- Settings → Network → Adapter 1 → Advanced → Promiscuous Mode: Allow All
- Settings → Network → Adapter 2 → Advanced → Promiscuous Mode: Allow All

## Installation Steps

1. Boot VM → press Enter at boot menu
2. Login: `installer` / Password: `opnsense`
3. Select: Install (UFS) — lighter than ZFS for 1GB RAM VM
4. Select disk: ada0 (16GB virtual disk) — NOT cd0
5. Partition: GPT
6. Confirm → installation runs 2-3 minutes
7. Set root password: `Admin@Lab2024`
8. Complete Install → reboot
9. Remove ISO: Devices → Optical Drives → Remove disk

## Post-Install Interface Assignment

After reboot, login as root and use the console menu:

Option 1 — Assign interfaces:
- LAGGs: n
- VLANs: n
- WAN: em0 (NAT adapter = Adapter 1)
- LAN: em1 (Host-only adapter = Adapter 2)
- Proceed: y

Option 2 — Set LAN IP:
- Interface: 1 (LAN)
- DHCP: n
- IP: 192.168.200.1
- Subnet: 24
- Gateway: Enter (blank)
- IPv6: n
- DHCP server on LAN: n
- HTTP: n

Option 2 — Set WAN IP:
- Interface: 2 (WAN)
- DHCP: y (gets IP from VirtualBox NAT automatically)

## Expected Result

```
LAN (em1) → 192.168.200.1/24
WAN (em0) → 10.0.2.15/24 (NAT)
Web GUI: https://192.168.200.1
```

## Common Errors and Fixes

**Error: No bootable device found**
```
Fix: ISO was on SATA controller
Move ISO to IDE controller in VirtualBox storage settings
```

**Error: WAN has no IP**
```
Fix: Interfaces were swapped
em0 = Adapter 1 = NAT = WAN
em1 = Adapter 2 = Host-only = LAN
Reassign via Option 1 in console menu
```

**Snapshot to take:** opnsense-lan-wan-configured
