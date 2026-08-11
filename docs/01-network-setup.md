# 01 — Network Setup

## Overview

This lab uses two VirtualBox networks:
- **WAN (NAT):** OPNsense connects to internet to download Suricata rules
- **LAN (Host-only vboxnet1):** Internal isolated lab network where all VMs communicate

## Network Map

```
Internet
    |
VirtualBox NAT
    |
OPNsense WAN (em0) → 10.0.2.15
OPNsense LAN (em1) → 192.168.200.1
    |
vboxnet1 (192.168.200.0/24)
    |
Kali Linux   → 192.168.200.10
Metasploitable → 192.168.200.11
```

## Step 1 — Create Host-Only Network (vboxnet1)

VirtualBox GUI method (if not blocked by permissions):
- File → Tools → Network Manager → Host-only Networks → Create
- Name: vboxnet1
- IPv4: 192.168.200.1
- Mask: 255.255.255.0
- DHCP: enabled

CLI method (recommended for Arch/CachyOS):
```bash
sudo VBoxManage hostonlyif create
sudo ip addr add 192.168.200.1/24 dev vboxnet1
sudo ip link set vboxnet1 up
sudo VBoxManage dhcpserver add \
  --network "HostInterfaceNetworking-vboxnet1" \
  --ip 192.168.200.1 \
  --netmask 255.255.255.0 \
  --lowerip 192.168.200.10 \
  --upperip 192.168.200.50 \
  --enable
```

## Step 2 — Enable Promiscuous Mode on vboxnet1

```bash
sudo ip link set vboxnet1 promisc on
```

Verify:
```bash
ip link show vboxnet1 | grep promisc
```

## IP Assignments

| VM | Interface | IP | Method |
|----|-----------|-----|--------|
| OPNsense WAN | em0 | 10.0.2.15 | DHCP from NAT |
| OPNsense LAN | em1 | 192.168.200.1 | Static |
| Kali Linux | eth1 | 192.168.200.10 | DHCP from vboxnet1 |
| Metasploitable 2 | eth0 | 192.168.200.11 | DHCP from vboxnet1 |

## Common Errors and Fixes

**Error: E_ACCESSDENIED when setting host-only IP**
```
Fix: Use sudo ip addr add instead of VBoxManage hostonlyif ipconfig
sudo ip addr add 192.168.200.1/24 dev vboxnet1
```

**Error: DHCP server already exists**
```
Fix: Use modify instead of add
sudo VBoxManage dhcpserver modify --network "HostInterfaceNetworking-vboxnet1" --enable
```

**Error: vboxnet1 could not be found**
```
Fix: Create it first
sudo VBoxManage hostonlyif create
```
