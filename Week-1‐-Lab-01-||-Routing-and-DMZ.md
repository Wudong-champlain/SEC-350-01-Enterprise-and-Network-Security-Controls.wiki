
# Lab 01 - Routing and DMZ (SYS-255)
> **Author:** Wu Dong  
> **Objective:** Build WAN + DMZ + LAN routing using fw01 (VyOS), prove internet + DNS from the DMZ, publish a web server in the DMZ, and configure log01 to receive centralized logs from web01 via rsyslog.

---

## 📋 Table of Contents

- [Network Info (My assigned IPs)](#-network-info-my-assigned-ips)
- [Systems Used](#-systems-used)
- [Part 1 - Configure FW01 (VyOS routing + WAN access)](#-part-1---configure-fw01-vyos-routing--wan-access)
- [Part 2 - Configure WEB01 (DMZ host + web server)](#-part-2---configure-web01-dmz-host--web-server)
- [Part 3 - Deliverable 6 (RW01 browses to WEB01 in the DMZ)](#-part-3---deliverable-6-rw01-browses-to-web01-in-the-dmz)
- [Part 4 - Configure LOG01 (DMZ syslog server)](#-part-4---configure-log01-dmz-syslog-server)
- [Part 5 - Deliverable 7 (WEB01 sends logs to LOG01)](#-part-5---deliverable-7-web01-sends-logs-to-log01)
- [Issues Encountered + Solutions](#-issues-encountered--solutions)

---

## 🌐 Network Info (My assigned IPs)

### WAN (/24)
- **fw01 (eth0 / WAN):** `10.0.17.117/24`
- **rw01 (WAN):** `10.0.17.17/24`
- **WAN Gateway + DNS:** `10.0.17.2`

### DMZ (/29)
- **fw01 (eth1 / DMZ):** `172.16.50.2/29`
- **web01:** `172.16.50.3/29`
- **log01:** `172.16.50.5/29`
- **jump:** `172.16.50.4/29`
- **DMZ Gateway + DNS:** `172.16.50.2`

### LAN (/24)
- **fw01 (eth2 / LAN):** `172.16.150.2/24`
- **wks01:** `172.16.150.50/24`
- **mgmt01 (linux):** `172.16.150.10/24`

### MGMT (/28)
- **fw-mgmt:** `172.16.200.2/28`
- **wazuh:** `172.16.200.10/28`
- **mgmt02 (windows):** `172.16.200.11/28`
- **ca:** `172.16.200.12/28`

---

## 🖥️ Systems Used

- **fw01** (VyOS router/firewall)
- **rw01** (Ubuntu road warrior)
- **web01** (Rocky Linux DMZ web server)
- **log01** (Rocky Linux DMZ syslog server)

---

## 🔧 Part 1 - Configure FW01 (VyOS routing + WAN access)

### 1. Verified interfaces and IP assignments

On fw01 I checked interfaces:
```bash
show interfaces
```

**Interfaces were set as:**
- **eth0 WAN:** `10.0.17.117/24`
- **eth1 DMZ:** `172.16.50.2/29`
- **eth2 LAN:** `172.16.150.2/24`

I verified WAN connectivity:
```bash
ping 10.0.17.2
ping 8.8.8.8
ping google.com
```

**Result:** fw01 had internet and DNS working.

### 2. Default route + DNS (VyOS)

Configured default route to the WAN gateway and set DNS:
```bash
configure
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
exit
```

### 3. NAT for the DMZ outbound traffic

I enabled NAT masquerade so DMZ hosts could reach the internet through the WAN interface:
```bash
configure
set nat source rule 10 description "NAT DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
exit
```

**Verified NAT rule:**
```bash
show nat source rules
```

**Confirmed Rule 10:**
- Source: `172.16.50.0/29`
- Out-Int: `eth0`
- Translation: `masquerade`

### 4. DNS forwarding for DMZ

Enabled VyOS DNS forwarding to allow DMZ clients to resolve names:
```bash
configure
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
commit
save
exit
```

---

## 🐧 Part 2 - Configure WEB01 (DMZ host + web server)

### 1. Set static IP in DMZ

Configured web01 static network settings:
- **IP:** `172.16.50.3/29`
- **Gateway:** `172.16.50.2`
- **DNS:** `172.16.50.2`

**Verified:**
```bash
ip a
ip r
```

### 2. Troubleshooting: web01 had two NICs with the same IP

At one point, `ip a` showed **ens18** and **ens19** both had `172.16.50.3/29`. That caused confusion and unstable routing.

**Checked interfaces:**
```bash
ip link
ip a
```

**Fix:** I kept the correct DMZ interface (ens19) and removed the extra IP / disabled the other interface.
```bash
sudo ip addr flush dev ens18
sudo ip link set ens18 down
```

Then I bound my NetworkManager profile to the correct interface and re-applied static settings:
```bash
sudo nmcli con mod "web01-static" connection.interface-name ens19
sudo nmcli con mod "web01-static" ipv4.addresses 172.16.50.3/29
sudo nmcli con mod "web01-static" ipv4.gateway 172.16.50.2
sudo nmcli con mod "web01-static" ipv4.dns 172.16.50.2
sudo nmcli con mod "web01-static" ipv4.method manual
sudo nmcli con up "web01-static"
```

**Verified the route and connectivity:**
```bash
ip r
ping -c 3 172.16.50.2
ping -c 3 8.8.8.8
ping -c 3 google.com
```

**Result:** DMZ internet + DNS worked.

### 3. Confirm DMZ traffic is actually passing (fw01 tcpdump check)

To prove web01 traffic was reaching the firewall and coming back, I ran tcpdump on fw01:
```bash
sudo tcpdump -ni eth1 icmp
```

Then from web01 I ran:
```bash
ping -c 3 8.8.8.8
```

tcpdump showed echo requests and replies, confirming DMZ traffic was working through fw01.

### 4. Install Apache and open firewall on web01

**Installed and enabled web server:**
```bash
sudo dnf -y install httpd
sudo systemctl enable --now httpd
sudo systemctl status httpd --no-pager
```

**Opened HTTP/HTTPS:**
```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

---

## 🌍 Part 3 - Deliverable 6 (RW01 browses to WEB01 in the DMZ)

### 1. Add route from rw01 to DMZ through fw01 WAN IP

From rw01, I added a route so it knows DMZ is behind fw01:
```bash
sudo ip route add 172.16.50.0/29 via 10.0.17.117
```

**Optional verify:**
```bash
ip r | grep 172.16.50.0
ping -c 3 172.16.50.3
```

### 2. Tested web page from rw01

In rw01 browser I opened:
```
http://172.16.50.3
```

**Result:** I got the HTTP Server Test Page.

---

## 📝 Part 4 - Configure LOG01 (DMZ syslog server)

### 1. Set static IP and verify

Configured log01 IP:
- `172.16.50.5/29`
- Gateway: `172.16.50.2`
- DNS: `172.16.50.2`

**Verified:**
```bash
ip a
ip r
```

**Important troubleshooting note:**

I accidentally pinged the wrong IP at first (`172.15.50.2`) which failed.

Correct gateway is `172.16.50.2`.

**Correct tests:**
```bash
ping -c 3 172.16.50.2
ping -c 3 8.8.8.8
ping -c 3 google.com
```

### 2. Install and enable rsyslog

I enabled rsyslog and got a harmless message about rc.local not being executable (not an error):
```bash
sudo systemctl enable --now rsyslog
```

**Verified service:**
```bash
sudo systemctl status rsyslog --no-pager
```

### 3. Open firewall ports for syslog (514 UDP/TCP)
```bash
sudo firewall-cmd --permanent --add-port=514/udp
sudo firewall-cmd --permanent --add-port=514/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-ports
```

### 4. Enable syslog reception in rsyslog.conf

**Edited:**
```bash
sudo vi /etc/rsyslog.conf
```

**Uncommented these lines:**

**UDP**
```conf
module(load="imudp") # needs to be done just once
input(type="imudp" port="514")
```

**TCP**
```conf
module(load="imtcp") # needs to be done just once
input(type="imtcp" port="514")
```

**Restarted rsyslog:**
```bash
sudo systemctl restart rsyslog
```

**Verified listening on port 514:**
```bash
sudo ss -tulpn | grep 514
```

---

## 📊 Part 5 - Deliverable 7 (WEB01 sends logs to LOG01)

### 1. Receiver side (log01)

On log01 I started:
```bash
sudo tail -f /var/log/messages
```

### 2. Configure rsyslog client on web01

On web01:
```bash
sudo dnf -y install rsyslog
sudo systemctl enable --now rsyslog
sudo systemctl status rsyslog --no-pager
```

**Created forwarding config (UDP) to log01:**
```bash
echo 'user.notice @172.16.50.5' | sudo tee /etc/rsyslog.d/sec350.conf
cat /etc/rsyslog.d/sec350.conf
sudo systemctl restart rsyslog
```

### 3. Send test log message from web01
```bash
logger -p user.notice -t web01 "DELIV7 test from web01 to log01 (wu dong)"
```

**Result:** The message showed up on log01 in `/var/log/messages` while tailing, proving centralized logging works.

---

## 🔧 Issues Encountered + Solutions

### Issue 1 — web01 had two network interfaces with the same static IP

**Symptom:** `ip a` showed `172.16.50.3/29` on both ens18 and ens19, causing unstable routing behavior.

**Fix:** Disabled the extra interface and bound the static NetworkManager profile to the correct interface.
```bash
sudo ip addr flush dev ens18
sudo ip link set ens18 down

sudo nmcli con mod "web01-static" connection.interface-name ens19
sudo nmcli con mod "web01-static" ipv4.addresses 172.16.50.3/29
sudo nmcli con mod "web01-static" ipv4.gateway 172.16.50.2
sudo nmcli con mod "web01-static" ipv4.dns 172.16.50.2
sudo nmcli con mod "web01-static" ipv4.method manual
sudo nmcli con up "web01-static"
```

---

### Issue 2 — log01 ping failed because I typed the wrong gateway IP

**Symptom:** I pinged `172.15.50.2` by mistake and got 100% loss.

**Fix:** Corrected it to `172.16.50.2`.
```bash
ping -c 3 172.16.50.2
```

---

### Issue 3 — "/etc/rc.d/rc.local is not marked executable, skipping."

**Symptom:** Message appeared when enabling rsyslog.

**Fix:** No action needed. It was not related to rsyslog functionality.

