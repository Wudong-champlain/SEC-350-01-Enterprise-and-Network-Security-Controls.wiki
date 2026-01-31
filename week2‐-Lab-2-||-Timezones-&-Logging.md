# SEC-350 Lab 2 - Timezones and Logging
> **Name:** wu  
> **Systems:** mgmt01 (Xubuntu), fw01 (VyOS), web01, log01

---

## 📋 Table of Contents

- [Objective](#-objective)
- [Network Reference](#-network-reference)
- [Step 2.0 — MGMT01 Network + DNS](#step-20--mgmt01-network--dns)
- [Step 2.0 — FW01 DNS Forwarding Fix (DMZ + LAN)](#step-20--fw01-dns-forwarding-fix-dmz--lan)
- [NAT Troubleshooting (FW01) — Rule 20 LAN → WAN](#nat-troubleshooting-fw01--rule-20-lan--wan)
- [Step 3.0 — LOG01 Remote Syslog Drop-In](#step-30--log01-remote-syslog-drop-in)
- [Step 3.0 Verification — Test logging from WEB01 → LOG01](#step-30-verification--test-logging-from-web01--log01)
- [Step 4.0 — WEB01 Forward authpriv logs to LOG01](#step-40--web01-forward-authpriv-logs-to-log01)
- [Step 5.0 — FW01 Logging Authorization Events → LOG01](#step-50--fw01-logging-authorization-events--log01)
- [Problems Encountered and Fixes](#-problems-encountered-and-fixes)
- [Result](#-result)

---

## 🎯 Objective

- Get MGMT01 on LAN working with correct IP, gateway, and working DNS
- Ensure FW01 NAT works for both DMZ → WAN and LAN → WAN
- Configure LOG01 to store remote logs under `/var/log/remote-syslog/<host>/`
- Configure WEB01 to forward logs (especially authpriv) to LOG01
- Configure FW01 to forward authorization events (authpriv) to LOG01
- Verify and capture evidence for deliverables

---

## 🌐 Network Reference

### FW01 Interfaces (VyOS)

From `show interfaces`:

- **eth0 (WAN)** `10.0.17.117/24`
- **eth1 (DMZ)** `172.16.50.2/29`
- **eth2 (LAN)** `172.16.150.2/24`

### Host IPs used

- **MGMT01** `172.16.150.10/24` gateway `172.16.150.2`
- **WEB01** `172.16.50.3/29`
- **LOG01** `172.16.50.5/29`
- **FW01 WAN** `10.0.17.117/24`

---

## 🖥️ Step 2.0 — MGMT01 Network + DNS

### 2.1 Verify interface and IP

**Checked interface:**
```bash
ip a
ip r
```

MGMT01 was on **ens18** with:
- `172.16.150.10/24`
- default route via `172.16.150.2`

**Tested connectivity:**
```bash
ping -c 2 172.16.150.2
ping -c 2 8.8.8.8
```

At one point, MGMT01 could reach the gateway but not the internet.

### 2.2 DNS troubleshooting

Chrome could not resolve `accounts.google.com`, even when some basic pings worked.

**Checked resolver:**
```bash
resolvectl status | sed -n '1,120p'
cat /etc/resolv.conf
```

At first DNS was set to FW01 (`172.16.150.2`) and `resolvectl query` showed failures like `SERVFAIL`.

**Temporary test (worked immediately):**
```bash
sudo resolvectl dns ens18 8.8.8.8 1.1.1.1
sudo resolvectl flush-caches
resolvectl query google.com
```

### 2.3 Make DNS persistent (NetworkManager / nmcli)

**Found connection name:**
```bash
nmcli -t -f NAME,DEVICE con show | grep ens18
```

**Set persistent DNS:**
```bash
sudo nmcli con mod "Wired connection 1" ipv4.dns "8.8.8.8 1.1.1.1"
sudo nmcli con mod "Wired connection 1" ipv4.ignore-auto-dns yes
sudo nmcli con down "Wired connection 1"
sudo nmcli con up "Wired connection 1"
```

**Verified:**
```bash
resolvectl status | sed -n '1,120p'
resolvectl query google.com
```

Chrome was already installed, so I opened it and confirmed websites loaded.

---

## 🔧 Step 2.0 — FW01 DNS Forwarding Fix (DMZ + LAN)

### 2.4 Confirm FW01 DNS forwarding config

**Checked the config lines:**
```bash
show configuration commands | match "dns forwarding"
```

We ensured DNS forwarding allowed both networks:
- **DMZ** `172.16.50.0/29` on `172.16.50.2`
- **LAN** `172.16.150.0/24` on `172.16.150.2`

**Commands added for LAN:**
```bash
configure
set service dns forwarding allow-from 172.16.150.0/24
set service dns forwarding listen-address 172.16.150.2
commit
save
exit
```

---

## 🔀 NAT Troubleshooting (FW01) — Rule 20 LAN → WAN

### Problem

MGMT01 could ping FW01 gateway, but LAN traffic to internet did not translate correctly at one point.

### What we checked

On FW01:
```bash
show nat source rules
show interfaces
```

Then we used tcpdump on FW01 WAN:
```bash
sudo tcpdump -ni eth0 icmp
```

### What we wanted to see (NAT working)

When MGMT01 pings `8.8.8.8`, on FW01 WAN the source should look like:
```
10.0.17.117 > 8.8.8.8
```

### What indicates NAT still broken

If tcpdump still shows:
```
172.16.150.10 > 8.8.8.8
```

That means NAT rule 20 isn't matching correctly.

### Fix used — "Nuke and rebuild rule 20" + clear conntrack

We rebuilt rule 20 completely:
```bash
configure
delete nat source rule 20
set nat source rule 20 description 'NAT LAN to WAN'
set nat source rule 20 outbound-interface name 'eth0'
set nat source rule 20 source address '172.16.150.0/24'
set nat source rule 20 translation address 'masquerade'
commit
save
exit
sudo conntrack -F
```

After that, MGMT01 could ping out successfully and tcpdump showed replies.

---

## 📝 Step 3.0 — LOG01 Remote Syslog Drop-In

### 3.1 SSH to log01
```bash
ssh wu@172.16.50.5
```

### 3.2 Install wget (was missing)

At first:
```bash
sudo wget ...
```

returned `command not found`

**Fixed on log01:**
```bash
sudo dnf -y install wget
```

### 3.3 Download rsyslog drop-in config (404 then fixed)

First attempt returned 404 because the path was wrong.

**Correct working download:**
```bash
cd /etc/rsyslog.d
sudo wget -O 03-sec350.conf https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
sudo cat 03-sec350.conf
```

**Restarted rsyslog:**
```bash
sudo systemctl restart rsyslog
sudo systemctl status rsyslog --no-pager
```

---

## ✅ Step 3.0 Verification — Test logging from WEB01 → LOG01

**On web01:**
```bash
logger -t test "I am testing rsyslog from web01"
```

**On log01:**
```bash
sudo ls -l /var/log/remote-syslog
sudo ls -l /var/log/remote-syslog/web01* 2>/dev/null
sudo grep -R "I am testing rsyslog from web01" /var/log/remote-syslog | tail -n 20
```

**Confirmed:**
- folder created: `web01-wu`
- file created: `2026.01.31.test.log`
- message appeared inside the log file

---

## 📊 Step 4.0 — WEB01 Forward authpriv logs to LOG01

### 4.1 Edit WEB01 rsyslog config

**Listed configs:**
```bash
sudo ls -l /etc/rsyslog.d/
```

**Edited file:**
```bash
sudo nano /etc/rsyslog.d/sec350.conf
```

**Important fix:**

The forwarding line must not have a space between `@` and the IP.

**Correct line:**
```
authpriv.* @172.16.50.5:514
```

**Restarted:**
```bash
sudo systemctl restart rsyslog
sudo systemctl status rsyslog --no-pager
```

### 4.2 Generate failed SSH events and verify on LOG01

Generated failed logins to WEB01 (invalid user / wrong password attempts).

**On log01:**
```bash
sudo grep -R "Failed password" /var/log/remote-syslog/web01* | tail -n 30
sudo grep -R "sshd" /var/log/remote-syslog/web01* | tail -n 80
```

**Confirmed:**

`2026.01.31.sshd.log` contains failed password attempts from web01

---

## 🔐 Step 5.0 — FW01 Logging Authorization Events → LOG01

### 5.1 Configure FW01 syslog remote authpriv

On fw01:
```bash
configure
set system syslog remote 172.16.50.5 facility authpriv level info
commit
save
exit
```

### 5.2 Force failed login on fw01

Exited until login prompt returned, then intentionally entered a wrong credential once to generate auth events.

### 5.3 Verify FW01 logs on LOG01 and capture deliverable evidence

**Tree required sudo (permissions):**
```bash
sudo tree /var/log/remote-syslog
```

**Verified failed login content in fw log:**
```bash
sudo tail -n 50 /var/log/remote-syslog/fw1-wu/2026.01.31.login.log
```

**Confirmed:**
- `fw1-wu` folder exists
- `login.log` includes FAILED LOGIN entries

---

## 🔧 Problems Encountered and Fixes

### DNS failures on MGMT01

**Problem:** Chrome could not resolve domains

**Fix:** Fixed with temporary `resolvectl dns` and made persistent with `nmcli`

---

### FW01 DNS forwarding needed LAN allow-from / listen-address

**Problem:** DNS forwarding was originally only for DMZ

**Fix:** Added:
- `allow-from 172.16.150.0/24`
- `listen-address 172.16.150.2`

---

### NAT rule 20 LAN → WAN issue

**Problem:** Verified with tcpdump:
- Want `10.0.17.117 > 8.8.8.8`
- If still `172.16.150.10 > 8.8.8.8`, NAT not matching

**Fix:** Fixed by deleting and rebuilding rule 20 + clearing conntrack:
```bash
delete nat source rule 20 ...
sudo conntrack -F
```

---

### LOG01 missing wget + wrong URL 404

**Problem:** `wget` not installed, GitHub URL returned 404

**Fix:**
- Installed wget with `dnf`
- Corrected GitHub raw path and successfully downloaded with `wget -O`

---

### WEB01 authpriv forwarding line formatting

**Problem:** Space after `@` in forwarding configuration

**Fix:** `@172.16.50.5:514` must not contain a space after `@`

---

### Chrome Remote Desktop (optional)

**Problem:** Service stayed masked and `start-host` failed with OAuth error

**Fix:** Completed lab using SSH instead

---

## ✅ Result

- MGMT01 networking and DNS worked reliably
- FW01 NAT supported both DMZ and LAN outbound traffic
- LOG01 organized remote logs into `/var/log/remote-syslog/<host>/`
- WEB01 forwarded authpriv logs to LOG01 (verified via sshd failures)
- FW01 forwarded authorization events to LOG01 (FAILED LOGIN verified)

---