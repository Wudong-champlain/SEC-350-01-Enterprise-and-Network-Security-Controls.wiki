# SEC-350 Lab 11 - Zeek

> **Lab Focus:** Turn a Linux management VM into a Zeek sensor for DMZ traffic monitoring and offline packet analysis  
> **Key Requirements:** Dual-NIC configuration, Zeek installation, DNS/NTP setup, offline pcap processing, log analysis (dns.log, http.log, ssh.log, rdp.log)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Important note about IPs](#-important-note-about-ips)
- [Systems used](#-systems-used)
- [Network layout used](#-network-layout-used)
- [Part 1 — Prepare the Zeek VM in Proxmox](#-part-1--prepare-the-zeek-vm-in-proxmox)
- [Part 2 — Identify the Linux interfaces](#-part-2--identify-the-linux-interfaces)
- [Part 3 — Configure Zeek networking with nmtui](#-part-3--configure-zeek-networking-with-nmtui)
- [Part 4 — Fix edge01 so Zeek can reach the internet](#-part-4--fix-edge01-so-zeek-can-reach-the-internet)
- [Part 5 — Set the hostname and verify my user](#-part-5--set-the-hostname-and-verify-my-user)
- [Part 6 — Add the DNS A record on mgmt02-wu](#-part-6--add-the-dns-a-record-on-mgmt02-wu)
- [Part 7 — Install and verify NTP](#-part-7--install-and-verify-ntp)
- [Part 8 — Install Zeek](#-part-8--install-zeek)
- [Part 9 — Configure Zeek](#-part-9--configure-zeek)
- [Part 10 — Add Zeek to root's path and deploy it](#-part-10--add-zeek-to-roots-path-and-deploy-it)
- [Part 11 — Deliverable 3 and Deliverable 4](#-part-11--deliverable-3-and-deliverable-4)
- [Part 12 — Deliverable 5, Deliverable 6, and Deliverable 7](#-part-12--deliverable-5-deliverable-6-and-deliverable-7)
- [Part 13 — Deliverable 7 needed a second capture](#-part-13--deliverable-7-needed-a-second-capture)
- [Part 14 — Current edge01 config dump](#-part-14--current-edge01-config-dump)
- [Full command list by system](#-full-command-list-by-system)
- [Reflection](#-reflection)
- [Tasks Completed](#-tasks-completed)

---

## 🎯 Overview

In this lab, I turned my old Linux management VM into a Zeek sensor so I could monitor traffic related to the DMZ and use Zeek for offline packet analysis. The lab required a second NIC, one interface on DMZ and one on MGMT, the Zeek host to use 172.16.50.6 and 172.16.200.13, a hostname like zeek-yourname, internet access, a DNS entry for the management IP, NTP, Zeek installation and configuration, and several deliverables based on dns.log, http.log, ssh.log, and rdp.log. Because this is Proxmox and I do not have bridge-level promiscuous mode access, the lab uses packet captures from edge01 and processes them offline in Zeek.

---

## ⚠️ Important note about IPs

My assigned WAN IP for this lab was:
10.0.17.117

That was the WAN IP I used in my actual commands. If someone else follows this journal, they should replace that WAN IP with their own assigned WAN IP or their testing will fail.

---

## 🌐 Systems used

| System | Purpose |
|--------|---------|
| edge01 | VyOS firewall |
| zeek-wu | Ubuntu Zeek system |
| mgmt02-wu | Windows DNS server for wu.local |
| wks01-wu | Windows LAN workstation |
| Traveler-wu | Windows WAN workstation |
| jump-wu | Ubuntu DMZ jump box |
| nginx-wu | Ubuntu DMZ web server |

---

## 🗺️ Network layout used

| System | Interface/IP | Network |
|--------|--------------|---------|
| edge01 eth0 WAN | 10.0.17.117/24 | WAN |
| edge01 eth1 DMZ | 172.16.50.2/29 | DMZ |
| edge01 eth2 LAN | 172.16.150.2/24 | LAN |
| jump-wu | 172.16.50.4 | DMZ |
| nginx-wu | 172.16.50.3 | DMZ |
| wks01-wu | 172.16.150.100 | LAN |
| mgmt02-wu | 172.16.200.11 | MGMT |
| zeek-wu DMZ | 172.16.50.6 | DMZ |
| zeek-wu MGMT | 172.16.200.13 | MGMT |

The Zeek lab sheet required the Zeek VM to use 172.16.50.6 on DMZ and 172.16.200.13 on MGMT, and my existing SEC-350 environment already used jump-wu at 172.16.50.4, nginx-wu at 172.16.50.3, and mgmt02-wu at 172.16.200.11.

---

## 🔧 Part 1 — Prepare the Zeek VM in Proxmox

### Step 1 — Shut down the old Linux management VM

I shut down the Linux VM I was repurposing into Zeek.

---

### Step 2 — Add and verify two NICs

In Proxmox, I opened the VM hardware settings and made sure it had two NICs:

- one NIC on the DMZ bridge
- one NIC on the MGMT bridge

The lab specifically says to add a second adapter before starting the VM and warns that this VM was previously on LAN, so both adapters needed to be checked carefully.

**Screenshot:**

<img width="1282" height="348" alt="image" src="https://github.com/user-attachments/assets/e84cc178-3e2a-463a-bfa9-9245cc73da9a" />

---

## 🖥️ Part 2 — Identify the Linux interfaces

### Step 3 — Check interface names

**Where I ran this:**  
On the Zeek Ubuntu terminal

```bash
ip a
```

I used this because the lab warns not to assume the interface names from the example. In my final setup, the interfaces were:

- `ens18` = DMZ
- `ens19` = MGMT

The lab says to check `ip a` and adjust both the network configuration and the Zeek configuration to match the real interface names on the system.

---

## 🌐 Part 3 — Configure Zeek networking with nmtui

I chose to use nmtui instead of editing netplan by hand.

---

### Step 4 — Open nmtui

**Where I ran this:**  
On the Zeek Ubuntu terminal

```bash
sudo nmtui
```

---

### Step 5 — Configure the DMZ connection

Inside nmtui, I edited the wired connection that mapped to ens18 and set:

- Profile name = `DMZ`
- IPv4 configuration = `Manual`
- Address = `172.16.50.6/29`
- Gateway = `172.16.50.2`
- DNS = `172.16.50.2`
- Automatically connect = `enabled`

<img width="528" height="465" alt="image" src="https://github.com/user-attachments/assets/7f7f8f9c-b7f1-42a1-9ff2-7dac864e3187" />

---

### Step 6 — Configure the MGMT connection

Inside nmtui, I edited the wired connection that mapped to ens19 and set:

- Profile name = `MGMT`
- IPv4 configuration = `Manual`
- Address = `172.16.200.13/28`
- Gateway = `blank`
- DNS = `blank`
- Automatically connect = `enabled`

<img width="524" height="433" alt="image" src="https://github.com/user-attachments/assets/aa2c4dc4-29c7-49e1-ab81-bf263a501ceb" />

---

### Step 7 — Activate the connections

Still inside nmtui, I went to Activate a connection and made sure both profiles were active.

---

### Step 8 — Verify the result

**Where I ran this:**  
On the Zeek Ubuntu terminal

```bash
ip a
ip r
ping -c 2 172.16.50.2
ping -c 2 172.16.200.2
```

At first, I could reach the DMZ and MGMT gateways, but I could not reach the internet yet. That told me the local Zeek interface config was correct, but the firewall still needed a DMZ-to-WAN allow rule for Zeek. The lab explicitly says Zeek may need temporary internet access and also requires a DMZ-to-WAN UDP 123 rule for NTP.

**Screenshot:**

<img width="748" height="573" alt="image" src="https://github.com/user-attachments/assets/69612a36-613a-4837-a9d0-9038b90d6930" />

---

## 🔥 Part 4 — Fix edge01 so Zeek can reach the internet

### Step 9 — Check NAT and firewall state

**Where I ran this:**  
On edge01

```bash
show nat source rules
show firewall ipv4 name DMZ-to-WAN
show firewall ipv4 name WAN-to-DMZ
show ip route
```

**What I found:**

- NAT for DMZ was already present
- WAN-to-DMZ already had established and related traffic allowed
- DMZ-to-WAN did not yet allow new outbound traffic from 172.16.50.6

That was why `ping 8.8.8.8` and `ping google.com` failed from Zeek.

---

### Step 10 — Add the missing DMZ-to-WAN rules

**Where I ran this:**  
On edge01

```bash
configure

set firewall ipv4 name DMZ-to-WAN rule 10 action accept
set firewall ipv4 name DMZ-to-WAN rule 10 source address 172.16.50.6
set firewall ipv4 name DMZ-to-WAN rule 10 description 'TEMP Zeek internet access'

set firewall ipv4 name DMZ-to-WAN rule 20 action accept
set firewall ipv4 name DMZ-to-WAN rule 20 protocol udp
set firewall ipv4 name DMZ-to-WAN rule 20 source address 172.16.50.0/29
set firewall ipv4 name DMZ-to-WAN rule 20 destination port 123
set firewall ipv4 name DMZ-to-WAN rule 20 description 'Allow NTP from DMZ'

commit
save
exit
```

These rules matched what the lab asked for:

- a temporary internet rule for Zeek
- a DMZ-to-WAN UDP 123 rule for NTP

---

### Step 11 — Verify internet access now works

**Where I ran this:**  
On the Zeek Ubuntu terminal

```bash
ping -c 2 8.8.8.8
ping -c 2 google.com
```

Once those rules were in place, Zeek could reach both 8.8.8.8 and google.com.

**Screenshot:**

<img width="598" height="332" alt="image" src="https://github.com/user-attachments/assets/d7b84f33-72a8-4f18-9d5c-045a40ba3841" />

---

## 🏷️ Part 5 — Set the hostname and verify my user

### Step 12 — Rename the host

**Where I ran this:**  
On the Zeek Ubuntu terminal

```bash
sudo hostnamectl set-hostname zeek-wu
hostname
```

---

### Step 13 — Verify my named sudoer user

**Where I ran this:**  
On the Zeek Ubuntu terminal

```bash
id wu
groups wu
```

Deliverable 1 required a screenshot showing the hostname, a named sudoer user, and a successful ping to google.com.

**Screenshot — Deliverable 1:**

<img width="618" height="263" alt="image" src="https://github.com/user-attachments/assets/57364776-6b38-4bfa-9a28-75561363fbdf" />

---

## 🌐 Part 6 — Add the DNS A record on mgmt02-wu

The lab says the DNS entry must point to the Zeek management IP, not the DMZ IP. My DNS Manager for wu.local was on mgmt02-wu.

---

### Step 14 — Open DNS Manager

**Where I did this:**  
On mgmt02-wu

**GUI path:**

1. Server Manager
2. Tools
3. DNS

---

### Step 15 — Open the wu.local zone

In DNS Manager, I expanded:

1. DNS
2. MGMT02-WU
3. Forward Lookup Zones
4. wu.local

---

### Step 16 — Add the A record

I right-clicked wu.local and chose New Host (A or AAAA).

I entered:

- Name = `zeek-wu`
- IP address = `172.16.200.13`

Then I clicked:

- Add Host
- OK
- Done

---

### Step 17 — Verify the new record

**Where I ran this:**  
On mgmt02-wu PowerShell

```powershell
nslookup zeek-wu.wu.local
ping zeek-wu.wu.local
```

**Screenshot:**

<img width="758" height="361" alt="image" src="https://github.com/user-attachments/assets/b212cb53-829c-45b6-a9a0-0a77f103aff9" />

<img width="456" height="299" alt="image" src="https://github.com/user-attachments/assets/c3301c89-0ff0-4916-8762-0709a2af8a40" />

---

## ⏰ Part 7 — Install and verify NTP

### Step 18 — Install NTP

**Where I ran this:**  
On the Zeek Ubuntu terminal

```bash
sudo apt update
sudo apt install -y ntp
sudo systemctl enable ntp
sudo systemctl start ntp
sudo systemctl status ntp --no-pager
ntpq -p
```

The lab requires installing ntp, enabling it on boot, starting it, and verifying it with `ntpq -p`.

**Screenshot:**

<img width="556" height="226" alt="image" src="https://github.com/user-attachments/assets/8c88d48d-36ea-4a2f-b324-2ec10a86724e" />

---

## 📦 Part 8 — Install Zeek

The lab uses the openSUSE repository for xUbuntu_22.04, and the install commands use curl to import the repo key. I accidentally created a broken repo file the first time, so I had to remove it and reinstall with the corrected one-line repo command. The Zeek lab sheet lists the repo and key import commands, and I had to add curl first because it was not installed on my box.

---

### Step 19 — Remove the bad repo file

**Where I ran this:**  
On the Zeek Ubuntu terminal

```bash
sudo rm /etc/apt/sources.list.d/security:zeek.list
```

---

### Step 20 — Update apt

```bash
sudo apt update
```

---

### Step 21 — Install curl

```bash
sudo apt install -y curl
```

---

### Step 22 — Recreate the Zeek repo file the correct way

```bash
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list
```

---

### Step 23 — Import the repo key

```bash
curl -fsSL https://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/zeek.gpg > /dev/null
```

---

### Step 24 — Install Zeek

```bash
sudo apt update
sudo apt install -y zeek
```

When Postfix asked for a configuration choice, I selected `LocalOnly`.

---

## ⚙️ Part 9 — Configure Zeek

### Step 25 — Replace node.cfg

**Where I ran this:**  
On the Zeek Ubuntu terminal

```bash
sudo mv /opt/zeek/etc/node.cfg /opt/zeek/etc/node.orig
sudo nano /opt/zeek/etc/node.cfg
```

I used this content:

```ini
#SEC350
[logger]
type=logger
host=zeek-wu

[manager]
type=manager
host=zeek-wu

[proxy-1]
type=proxy
host=zeek-wu

[worker-1]
type=worker
host=zeek-wu
interface=ens18

[worker-2]
type=worker
host=zeek-wu
interface=ens19
```

---

### Step 26 — Edit networks.cfg

```bash
sudo nano /opt/zeek/etc/networks.cfg
```

I used:
#SEC350 NETWORKS
172.16.50.0/29 SEC350-DMZ
172.16.200.0/28 SEC350-MGMT

---

### Step 27 — Enable JSON logs

```bash
sudo nano /opt/zeek/share/zeek/site/local.zeek
```

I appended:
@load policy/tuning/json-logs.zeek

---

### Step 28 — Set daily log rotation

```bash
sudo nano /opt/zeek/etc/zeekctl.cfg
```

I set:
LogRotationInterval = 86400

The lab sheet gives the model node.cfg, requires networks.cfg to include the DMZ and MGMT subnets, says to enable JSON logging, and says the rotation interval should be 86400 seconds.

---

## 🚀 Part 10 — Add Zeek to root's path and deploy it

### Step 29 — Update root's path

**Where I ran this:**  
On the Zeek Ubuntu terminal

```bash
sudo su -
echo 'export PATH=$PATH:/opt/zeek/bin' >> /root/.profile
source /root/.profile
echo $PATH
```

---

### Step 30 — Deploy with zeekctl

```bash
zeekctl
```

At the zeekctl prompt I ran:
deploy
status
exit

The lab says to add `/opt/zeek/bin` to root's path and use zeekctl to deploy the configuration for Deliverable 2.

**Screenshot — Deliverable 2:**

<img width="505" height="541" alt="image" src="https://github.com/user-attachments/assets/ee20eb69-8d01-41f4-b9e0-a0ed35ec293f" />

---

## 📊 Part 11 — Deliverable 3 and Deliverable 4

The lab says to capture traffic on edge01, send the pcap to Zeek, and process it offline because live promiscuous capture is not available in this Proxmox environment. Deliverable 3 is based on dns.log, and Deliverable 4 is based on http.log. The lab also notes that http.log is less useful today because many sites use SSL, which is why I used plain HTTP to my internal nginx server.

---

### Step 31 — Start a DNS capture on edge01

**Where I ran this:**  
On edge01

```bash
timeout 60 tcpdump -i eth2 -w /tmp/dns_capture.pcap port 53
```

---

### Step 32 — Generate DNS traffic from wks01

**Where I ran this:**  
On wks01

```powershell
nslookup champlain.edu
nslookup google.com
```

I also browsed to a website while the capture was running.

---

### Step 33 — Copy the pcap to Zeek

**Where I ran this:**  
On edge01

```bash
scp /tmp/dns_capture.pcap wu@172.16.50.6:/home/wu/dns_capture.pcap
```

---

### Step 34 — Process the DNS pcap on Zeek

**Where I ran this:**  
On the Zeek Ubuntu terminal

```bash
cd /home/wu
/opt/zeek/bin/zeek -C -r /home/wu/dns_capture.pcap policy/tuning/json-logs.zeek
ls -lh *.log
```

---

### Step 35 — Review dns.log

```bash
cat dns.log | jq .
jq -r '.query' dns.log | grep -Ei 'google|champlain'
```

**Screenshot — Deliverable 3:**

<img width="609" height="560" alt="image" src="https://github.com/user-attachments/assets/6a76efcf-cfa9-4282-802e-c11bdd4e0bc8" />

---

### Step 36 — Generate plain HTTP for Deliverable 4

My first http.log attempt did not work because the earlier capture mainly contained DNS traffic. The fix was to capture the correct path and generate plain HTTP directly to the internal nginx server at 172.16.50.3.

**Where I ran this:**  
On the Zeek Ubuntu terminal

```bash
cd /home/wu
rm -f *.log
```

**Where I ran this:**  
On edge01

```bash
timeout 60 tcpdump -i eth1 -w /tmp/web_capture_http.pcap
```

**Where I ran this:**  
On wks01

I browsed to:
http://172.16.50.3/

I refreshed it a few times.

**Where I ran this:**  
On edge01

```bash
scp /tmp/web_capture_http.pcap wu@172.16.50.6:/home/wu/web_capture_http.pcap
```

**Where I ran this:**  
On the Zeek Ubuntu terminal

```bash
cd /home/wu
/opt/zeek/bin/zeek -C -r /home/wu/web_capture_http.pcap policy/tuning/json-logs.zeek
ls -lh *.log
cat http.log | jq .
jq '{src: .["id.orig_h"], dst: .["id.resp_h"], port: .["id.resp_p"], method: .method, host: .host, uri: .uri, status: .status_code}' http.log
```

**Screenshot — Deliverable 4:**

<img width="621" height="396" alt="image" src="https://github.com/user-attachments/assets/9735e3ed-ab63-4060-b65a-e87702aa571f" />

---

## 🌍 Part 12 — Deliverable 5, Deliverable 6, and Deliverable 7

The Traveler section of the lab says to start the appropriate capture on edge01, then from Traveler:

- browse to nginx over HTTP
- SSH to jump
- RDP to wks01

Then copy the pcap to Zeek and examine http.log, ssh.log, and RDP.log.

---

### Step 37 — Start the Traveler WAN capture

**Where I ran this:**  
On edge01

```bash
timeout 60 tcpdump -i eth0 -w /tmp/traveler_capture.pcap
```

---

### Step 38 — Generate the Traveler HTTP traffic

**Where I ran this:**  
On Traveler in a browser
http://10.0.17.117/

I refreshed the page a few times.

---

### Step 39 — Generate the Traveler SSH traffic

**Where I ran this:**  
On Traveler PowerShell Window 1

```powershell
ssh wu@10.0.17.117
```

I logged into jump successfully and then exited.

---

### Step 40 — Prepare the RDP path for WKS01

My RDP path did not work at first. The TermService service on WKS01 was stopped, so I had to enable the RDP service and firewall first.

**Where I ran this:**  
On wks01 PowerShell as Administrator

```powershell
Start-Service TermService
Set-Service -Name TermService -StartupType Automatic
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
Get-Service TermService
Test-NetConnection 127.0.0.1 -Port 3389
```

That got WKS01 listening on port 3389.

---

### Step 41 — Fix the Jump to WKS01 RDP path

I also needed the path from Jump in DMZ to WKS01 in LAN to be allowed.

**Where I ran this:**  
On edge01

```bash
configure

set firewall ipv4 name DMZ-to-LAN rule 30 action accept
set firewall ipv4 name DMZ-to-LAN rule 30 protocol tcp
set firewall ipv4 name DMZ-to-LAN rule 30 source address 172.16.50.4
set firewall ipv4 name DMZ-to-LAN rule 30 destination address 172.16.150.100
set firewall ipv4 name DMZ-to-LAN rule 30 destination port 3389
set firewall ipv4 name DMZ-to-LAN rule 30 description 'Allow jump to RDP to WKS01'

commit
save
exit
```

**Where I ran this:**  
On Jump

```bash
timeout 5 nc -vz 172.16.150.100 3389
```

That test was important because my older RDP tunnel notes already showed that checking TCP 3389 reachability before building the tunnel is one of the most helpful checks in this workflow.

---

### Step 42 — Build the SSH tunnel from Traveler

I reused the same tunnel method I had used earlier for mgmt02, but changed the target to WKS01. My earlier notes showed this exact pattern:

1. verify TCP 3389 reachability first
2. confirm SSH reachability to the WAN IP
3. create the local port forward
4. test the local forwarded port
5. launch `mstsc /v:127.0.0.1:3390`

**Where I ran this:**  
On Traveler PowerShell Window 2

```powershell
ssh -N -L 3390:172.16.150.100:3389 wu@10.0.17.117
```

I left that window open.

---

### Step 43 — Verify the local forwarded port

**Where I ran this:**  
On Traveler PowerShell Window 3

```powershell
Test-NetConnection 127.0.0.1 -Port 3390
```

---

### Step 44 — Start RDP through the tunnel

**Where I ran this:**  
On Traveler PowerShell Window 3

```powershell
mstsc /v:127.0.0.1:3390
```

For the credentials, the username that worked for me was:
wks01-wu.dong\wu-adm

Then, inside the RDP session, I verified the target:

```powershell
hostname
whoami
ipconfig
```

That confirmed I had really reached WKS01.

---

### Step 45 — Copy the Traveler WAN capture to Zeek

**Where I ran this:**  
On edge01

```bash
scp /tmp/traveler_capture.pcap wu@172.16.50.6:/home/wu/traveler_capture.pcap
```

---

### Step 46 — Process the Traveler WAN capture on Zeek

**Where I ran this:**  
On the Zeek Ubuntu terminal

```bash
cd /home/wu
rm -f *.log
/opt/zeek/bin/zeek -C -r /home/wu/traveler_capture.pcap policy/tuning/json-logs.zeek
ls -lh *.log
```

---

### Step 47 — Deliverable 5 from http.log

```bash
jq '{src: .["id.orig_h"], dst: .["id.resp_h"], port: .["id.resp_p"], method: .method, host: .host, uri: .uri, status: .status_code}' http.log
```

My working result showed Traveler hitting 10.0.17.117 on port 80 with GET /.

**Screenshot — Deliverable 5:**

<img width="618" height="301" alt="image" src="https://github.com/user-attachments/assets/0fd04016-50b0-4e16-824d-e4d86ba2461a" />

---

### Step 48 — Deliverable 6 from ssh.log

```bash
cat ssh.log | jq .
jq '{src: .["id.orig_h"], src_port: .["id.orig_p"], dst: .["id.resp_h"], dst_port: .["id.resp_p"], version: .version, auth_success: .auth_success, client: .client, server: .server}' ssh.log
```

**Screenshot — Deliverable 6:**

<img width="609" height="135" alt="image" src="https://github.com/user-attachments/assets/8b33c766-8d1a-4b52-9856-63d5e5cbb42d" />

---

## 🔐 Part 13 — Deliverable 7 needed a second capture

My first Traveler WAN capture did not produce rdp.log because the RDP session was wrapped inside the SSH tunnel on the WAN side. Zeek could see the SSH session on edge01 eth0, but not the inner RDP traffic. To fix that, I had to capture the actual Jump to WKS01 port 3389 traffic on the internal side.

---

### Step 49 — Start a second capture for RDP on the LAN side

**Where I ran this:**  
On edge01

```bash
timeout 60 tcpdump -i eth2 -w /tmp/rdp_capture.pcap port 3389
```

---

### Step 50 — Repeat the tunnel and RDP login

**Where I ran this:**  
On Traveler PowerShell Window 1

```powershell
ssh -N -L 3390:172.16.150.100:3389 wu@10.0.17.117
```

**Where I ran this:**  
On Traveler PowerShell Window 2

```powershell
mstsc /v:127.0.0.1:3390
```

Again, I logged in as:
wks01-wu.dong\wu-adm

---

### Step 51 — Copy the RDP pcap to Zeek

**Where I ran this:**  
On edge01

```bash
scp /tmp/rdp_capture.pcap wu@172.16.50.6:/home/wu/rdp_capture.pcap
```

---

### Step 52 — Process the RDP pcap

**Where I ran this:**  
On the Zeek Ubuntu terminal

```bash
cd /home/wu
rm -f *.log
/opt/zeek/bin/zeek -C -r /home/wu/rdp_capture.pcap policy/tuning/json-logs.zeek
ls -lh *.log
```

---

### Step 53 — Review rdp.log

```bash
cat rdp.log | jq .
jq '{src: .["id.orig_h"], dst: .["id.resp_h"], dst_port: .["id.resp_p"], cookie: .cookie, result: .result, security_protocol: .security_protocol}' rdp.log
```

My final rdp.log showed:

- source = `172.16.50.4`
- destination = `172.16.150.100`
- destination port = `3389`
- cookie = `wu.local`
- result = `encrypted`
- security protocol = `HYBRID_EX`

That satisfied Deliverable 7.

**Screenshot — Deliverable 7:**

<img width="611" height="193" alt="image" src="https://github.com/user-attachments/assets/0ac2b4bf-d209-4c78-b6cd-5bd4165d74e6" />

---

## 📄 Part 14 — Current edge01 config dump

The lab says Deliverable 8 should include a current dump of edge01 configuration commands along with the reflection.

**Where I ran this:**  
On edge01

```bash
show configuration commands
```

I saved that output for my config dump submission.

**Screenshot:**

📷 Insert screenshot here showing show configuration commands on edge01.

---

## 📝 Full command list by system

### Zeek Ubuntu

```bash
ip a
sudo nmtui
ip a
ip r
ping -c 2 172.16.50.2
ping -c 2 172.16.200.2
ping -c 2 8.8.8.8
ping -c 2 google.com

sudo hostnamectl set-hostname zeek-wu
hostname
id wu
groups wu

sudo apt update
sudo apt install -y ntp
sudo systemctl enable ntp
sudo systemctl start ntp
sudo systemctl status ntp --no-pager
ntpq -p

sudo rm /etc/apt/sources.list.d/security:zeek.list
sudo apt update
sudo apt install -y curl
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list
curl -fsSL https://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/zeek.gpg > /dev/null
sudo apt update
sudo apt install -y zeek

sudo mv /opt/zeek/etc/node.cfg /opt/zeek/etc/node.orig
sudo nano /opt/zeek/etc/node.cfg
sudo nano /opt/zeek/etc/networks.cfg
sudo nano /opt/zeek/share/zeek/site/local.zeek
sudo nano /opt/zeek/etc/zeekctl.cfg

sudo su -
echo 'export PATH=$PATH:/opt/zeek/bin' >> /root/.profile
source /root/.profile
echo $PATH
zeekctl

cd /home/wu
/opt/zeek/bin/zeek -C -r /home/wu/dns_capture.pcap policy/tuning/json-logs.zeek
/opt/zeek/bin/zeek -C -r /home/wu/web_capture_http.pcap policy/tuning/json-logs.zeek
/opt/zeek/bin/zeek -C -r /home/wu/traveler_capture.pcap policy/tuning/json-logs.zeek
/opt/zeek/bin/zeek -C -r /home/wu/rdp_capture.pcap policy/tuning/json-logs.zeek

cat dns.log | jq .
jq -r '.query' dns.log | grep -Ei 'google|champlain'

cat http.log | jq .
jq '{src: .["id.orig_h"], dst: .["id.resp_h"], port: .["id.resp_p"], method: .method, host: .host, uri: .uri, status: .status_code}' http.log

cat ssh.log | jq .
jq '{src: .["id.orig_h"], src_port: .["id.orig_p"], dst: .["id.resp_h"], dst_port: .["id.resp_p"], version: .version, auth_success: .auth_success, client: .client, server: .server}' ssh.log

cat rdp.log | jq .
jq '{src: .["id.orig_h"], dst: .["id.resp_h"], dst_port: .["id.resp_p"], cookie: .cookie, result: .result, security_protocol: .security_protocol}' rdp.log
```

---

### edge01 VyOS

```bash
show nat source rules
show firewall ipv4 name DMZ-to-WAN
show firewall ipv4 name WAN-to-DMZ
show ip route

configure
set firewall ipv4 name DMZ-to-WAN rule 10 action accept
set firewall ipv4 name DMZ-to-WAN rule 10 source address 172.16.50.6
set firewall ipv4 name DMZ-to-WAN rule 10 description 'TEMP Zeek internet access'
set firewall ipv4 name DMZ-to-WAN rule 20 action accept
set firewall ipv4 name DMZ-to-WAN rule 20 protocol udp
set firewall ipv4 name DMZ-to-WAN rule 20 source address 172.16.50.0/29
set firewall ipv4 name DMZ-to-WAN rule 20 destination port 123
set firewall ipv4 name DMZ-to-WAN rule 20 description 'Allow NTP from DMZ'
commit
save
exit

configure
set firewall ipv4 name DMZ-to-LAN rule 30 action accept
set firewall ipv4 name DMZ-to-LAN rule 30 protocol tcp
set firewall ipv4 name DMZ-to-LAN rule 30 source address 172.16.50.4
set firewall ipv4 name DMZ-to-LAN rule 30 destination address 172.16.150.100
set firewall ipv4 name DMZ-to-LAN rule 30 destination port 3389
set firewall ipv4 name DMZ-to-LAN rule 30 description 'Allow jump to RDP to WKS01'
commit
save
exit

timeout 60 tcpdump -i eth2 -w /tmp/dns_capture.pcap port 53
scp /tmp/dns_capture.pcap wu@172.16.50.6:/home/wu/dns_capture.pcap

timeout 60 tcpdump -i eth1 -w /tmp/web_capture_http.pcap
scp /tmp/web_capture_http.pcap wu@172.16.50.6:/home/wu/web_capture_http.pcap

timeout 60 tcpdump -i eth0 -w /tmp/traveler_capture.pcap
scp /tmp/traveler_capture.pcap wu@172.16.50.6:/home/wu/traveler_capture.pcap

timeout 60 tcpdump -i eth2 -w /tmp/rdp_capture.pcap port 3389
scp /tmp/rdp_capture.pcap wu@172.16.50.6:/home/wu/rdp_capture.pcap

show configuration commands
```

---

### jump-wu

```bash
timeout 5 nc -vz 172.16.150.100 3389
```

---

### mgmt02-wu PowerShell

```powershell
nslookup zeek-wu.wu.local
ping zeek-wu.wu.local
```

---

### wks01-wu PowerShell

```powershell
nslookup champlain.edu
nslookup google.com

Start-Service TermService
Set-Service -Name TermService -StartupType Automatic
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
Get-Service TermService
Test-NetConnection 127.0.0.1 -Port 3389

hostname
whoami
ipconfig
```

---

### Traveler-wu PowerShell

```powershell
ssh wu@10.0.17.117
ssh -N -L 3390:172.16.150.100:3389 wu@10.0.17.117
Test-NetConnection 127.0.0.1 -Port 3390
mstsc /v:127.0.0.1:3390
```

**Traveler browser:**
http://10.0.17.117/

**WKS01 RDP username that worked:**
wks01-wu.dong\wu-adm

---

## 💡 Reflection

This lab ended up being a really good reminder that Zeek is only one part of the problem. Most of the time I spent was not on Zeek syntax itself. It was on making sure the traffic path was real and that I was capturing the right place in the network. The biggest examples were getting Zeek internet access on edge01, fixing the broken repo file and missing curl, and then figuring out why http.log and rdp.log were missing until I captured the correct traffic.

The part that helped me most was checking one hop at a time instead of guessing. When something failed, the best checks were things like `ip a`, `ip r`, `ping`, `Test-NetConnection`, `nc -vz`, and then looking at exactly which interface on edge01 would actually see the traffic I cared about. The Traveler RDP part especially made that clear because the first WAN capture only showed SSH, while the real RDP traffic was hidden inside the tunnel until I captured the internal jump-wu to wks01 leg.

Another thing I learned is that Zeek logs only help when the traffic type matches the log I am expecting. DNS-only captures gave me dns.log, plain HTTP to my nginx server finally gave me http.log, and the second internal capture gave me rdp.log. That made the lab feel a lot more like real troubleshooting and a lot less like just following commands.

---

<img width="996" height="766" alt="image" src="https://github.com/user-attachments/assets/11314a28-d690-47d3-ab84-6b5785952dfe" />
