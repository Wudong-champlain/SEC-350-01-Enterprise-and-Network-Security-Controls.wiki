# SEC-350 Lab 03 - Segmentation

> **Student:** Wu Dong  
> **Environment:** VyOS + Rocky Linux + Ubuntu  
> **Objective:** Implement segmentation (LAN/DMZ/MGMT), dynamic routing (RIP), and NAT. Validate cross-segment connectivity and export firewall configs.

---

## 📋 Table of Contents

- [Network Overview](#-network-overview)
- [Step 1 – Configure NAT on fw01](#step-1--configure-nat-on-fw01)
- [Step 2 – Configure RIP Between fw01 and fw-mgmt](#step-2--configure-rip-between-fw01-and-fw-mgmt)
- [Step 3 – fw-mgmt Default Route + DNS Forwarding](#step-3--fw-mgmt-default-route--dns-forwarding)
- [Step 4 – Configure Wazuh Network Permanently (Works After Reboot)](#step-4--configure-wazuh-network-permanently-works-after-reboot)
- [Step 5 – Deliverable 5 (mgmt01 SSH to Wazuh + ping + tracepath)](#step-5--deliverable-5-mgmt01-ssh-to-wazuh--ping--tracepath)
- [Step 6 – Deliverable 6 (web01 ping Wazuh)](#step-6--deliverable-6-web01-ping-wazuh)
- [Step 7 – Firewall Configuration Export (Deliverable 7)](#step-7--firewall-configuration-export-deliverable-7)
- [Step 8 – Network Diagram (Deliverable 8)](#step-8--network-diagram-deliverable-8)

---

## 🌐 Network Overview

### Networks

- **WAN:** `10.0.17.0/24`
- **DMZ:** `172.16.50.0/29`
- **LAN:** `172.16.150.0/24`
- **MGMT:** `172.16.200.0/28`

### Key IPs

**fw01**
- WAN (eth0): `10.0.17.117/24`
- DMZ (eth1): `172.16.50.2/29`
- LAN (eth2): `172.16.150.2/24`

**fw-mgmt**
- LAN (eth0): `172.16.150.3/24`
- MGMT (eth1): `172.16.200.2/28`

**web01 (DMZ):** `172.16.50.3/29`

**mgmt01 (LAN):** `172.16.150.10/24`

**mgmt02 (MGMT):** `172.16.200.11/28`

**wazuh (MGMT):** `172.16.200.10/28`

---

## 🔧 Step 1 – Configure NAT on fw01

Configured NAT rules so DMZ, LAN, and MGMT can reach the internet through WAN.
```bash
set nat source rule 10 description 'NAT DMZ to WAN'
set nat source rule 10 outbound-interface name 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'

set nat source rule 20 description 'NAT LAN to WAN'
set nat source rule 20 outbound-interface name 'eth0'
set nat source rule 20 source address '172.16.150.0/24'
set nat source rule 20 translation address 'masquerade'

set nat source rule 30 description 'NAT MGMT to WAN'
set nat source rule 30 outbound-interface name 'eth0'
set nat source rule 30 source address '172.16.200.0/28'
set nat source rule 30 translation address 'masquerade'
```

**Why this matters:** Without NAT, private networks (172.16.x.x) cannot reach the internet.

---

## 🔀 Step 2 – Configure RIP Between fw01 and fw-mgmt

RIP was used so fw01 learns the MGMT subnet via fw-mgmt automatically.

### fw01 (RIP + default route advertisement)
```bash
set protocols rip default-information originate
set protocols rip interface eth0
set protocols rip interface eth2
set protocols rip redistribute connected
```

### fw-mgmt (RIP + advertise MGMT network)
```bash
set protocols rip interface eth0
set protocols rip network 172.16.200.0/28
```

### Verification on fw01
```bash
show ip route | match 172.16.200.0/28
```

**Expected route:**
```
172.16.200.0/28 via 172.16.150.3 (fw-mgmt)
```

---

## 🔧 Step 3 – fw-mgmt Default Route + DNS Forwarding

fw-mgmt sends outbound traffic to fw01 and forwards DNS for MGMT.
```bash
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2

set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
set service dns forwarding system
```

**Why this matters:** MGMT hosts need a default route to reach WAN and DNS forwarding for name resolution.

---

## 🛠️ Step 4 – Configure Wazuh Network Permanently (Works After Reboot)

Netplan was difficult to apply reliably in this VM environment, so Wazuh was configured using **systemd-networkd**, which is persistent and does not require YAML.

### 4.1 Remove leftover netplan backup file
```bash
sudo rm -f /etc/netplan/50-cloud-init.yaml.bak
```

### 4.2 Create a persistent systemd-networkd config for ens18
```bash
sudo nano /etc/systemd/network/10-ens18.network
```

**Contents:**
```ini
[Match]
Name=ens18

[Network]
Address=172.16.200.10/28
Gateway=172.16.200.2
DNS=172.16.200.2
DNS=8.8.8.8
```

### 4.3 Enable network services
```bash
sudo systemctl enable --now systemd-networkd
sudo systemctl enable --now systemd-resolved
```

### 4.4 Ensure DNS resolver is correct
```bash
ls -l /etc/resolv.conf
```

If it is not a systemd-resolved link, fix it:
```bash
sudo rm -f /etc/resolv.conf
sudo ln -s /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
```

### 4.5 Restart services and verify
```bash
sudo systemctl restart systemd-networkd
sudo systemctl restart systemd-resolved

ip -br a
ip r
ping -c 2 172.16.200.2
ping -c 2 8.8.8.8
ping -c 2 google.com
```

### 4.6 Verify DMZ web server is reachable from MGMT (Wazuh)
```bash
curl -s http://172.16.50.3 | head -n 10
```

**Why this matters:** Confirms Wazuh has correct IP, gateway, DNS, and cross-segment routing works. This configuration persists across reboot.

---

## ✅ Step 5 – Deliverable 5 (mgmt01 SSH to Wazuh + ping + tracepath)

**From mgmt01 (LAN):**
```bash
ssh wu@172.16.200.10
```

**On Wazuh (after SSH):**
```bash
ping -c 1 google.com
tracepath -m4 champlain.edu
```

<img width="688" height="274" alt="image" src="https://github.com/user-attachments/assets/381fd2f1-f7f2-4d52-ba8a-e26c77896a15" />

---

## ✅ Step 6 – Deliverable 6 (web01 ping Wazuh)

**On web01 (DMZ):**
```bash
ping -c 1 172.16.200.10
```
<img width="689" height="165" alt="image" src="https://github.com/user-attachments/assets/717c9f28-941a-4b50-827d-e6802f71174b" />

---

## 📄 Step 7 – Firewall Configuration Export (Deliverable 7)

**On fw01:**
```bash
show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
```

**On fw-mgmt:**
```bash
show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
```
<img width="687" height="275" alt="image" src="https://github.com/user-attachments/assets/965f8061-d7a7-4ed4-8f29-94bd9d92d826" />
<img width="686" height="406" alt="image" src="https://github.com/user-attachments/assets/f401d915-3b57-4ccf-b2bc-a073cd515abf" />


<img width="685" height="302" alt="image" src="https://github.com/user-attachments/assets/baf1fa12-6191-4403-97f9-2bb354348a11" />

---

## 🗺️ Step 8 – Network Diagram (Deliverable 8)

Updated the diagram to include:
- WAN/DMZ/LAN/MGMT segments
- fw01 + fw-mgmt placement
- NAT rules on fw01
- RIP route relationship between fw01 and fw-mgmt
- All hosts labeled with IP addresses

<img width="783" height="735" alt="image" src="https://github.com/user-attachments/assets/f6f290dd-0baf-47d2-809b-dfac35db562d" />


---
