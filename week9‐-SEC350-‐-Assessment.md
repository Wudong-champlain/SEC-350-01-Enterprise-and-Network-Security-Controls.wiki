# SEC-350 Practical Assessment
---

## 📋 Table of Contents

- [Overview](#-overview)
- [Systems Used](#-systems-used)
- [Network Layout Used](#-network-layout-used)
- [Part 1 — Build edge01 Base Routing, NAT, DNS, and RIP](#-part-1--build-edge01-base-routing-nat-dns-and-rip)
- [Part 2 — Build the New Ubuntu nginx DMZ Host](#-part-2--build-the-new-ubuntu-nginx-dmz-host)
- [Part 3 — Configure Traveler-wu on the WAN](#-part-3--configure-traveler-wu-on-the-wan)
- [Part 4 — Add Port Forwarding on edge01](#-part-4--add-port-forwarding-on-edge01)
- [Part 5 — Create a Named User and SSH Access on edge01](#-part-5--create-a-named-user-and-ssh-access-on-edge01)
- [Part 6 — Remove the Old web01 Wazuh Agent and Deploy the New nginx Agent](#-part-6--remove-the-old-web01-wazuh-agent-and-deploy-the-new-nginx-agent)
- [Part 7 — Build the edge01 Zone Firewalls](#-part-7--build-the-edge01-zone-firewalls)
- [Part 8 — Deliverable 4 and Deliverable 5 Checks](#-part-8--deliverable-4-and-deliverable-5-checks)
- [Part 9 — Build the New dhcp-wu LAN Host](#-part-9--build-the-new-dhcp-wu-lan-host)
- [Part 10 — Install the Wazuh Agent on dhcp-wu](#-part-10--install-the-wazuh-agent-on-dhcp-wu)
- [Part 11 — Deliverable 6 and Deliverable 9 Validation](#-part-11--deliverable-6-and-deliverable-9-validation)
- [Part 12 — Deliverable 7 Validation](#-part-12--deliverable-7-validation)
- [Part 13 — Deliverable 8 Traveler to Jump Passwordless SSH](#-part-13--deliverable-8-traveler-to-jump-passwordless-ssh)
- [Reflection](#-reflection)

---

## 🎯 Overview

This practical assessment had me rebuild and validate a multi-segment environment using a new `edge01` firewall, a new Ubuntu `nginx` server in the DMZ, a new Windows `Traveler` workstation on the WAN, and a new Ubuntu `dhcp` server on the LAN. The assessment required WAN, DMZ, and LAN routing, NAT, DNS forwarding, RIP, Wazuh agent deployment, DHCP for `wks01`, and a final working environment that matched the deliverables.

This journal is written as both a record of what I did and a detailed rebuild guide. I included the important fixes and checks that mattered during the lab so that someone reading this later can understand both **what** I did and **why** I did it.

> **Important note about WAN IPs:**  
> My assigned WAN IP for `edge01` was **`10.0.17.177`**. This address was assigned to me by my instructor. Your WAN IP will probably be different, but in this tech journal I use **my assigned IP** so the commands and verification steps match what I actually did. If you are rebuilding your own system, replace my WAN IP with the one assigned to you, or your system will not work correctly.

---

## 🌐 Systems Used

- `edge01-wu` — VyOS firewall
- `fw-mgmt` — existing VyOS firewall between LAN and MGMT
- `nginx-wu` — Ubuntu DMZ web server
- `dhcp-wu` — Ubuntu LAN DHCP server
- `Traveler-wu` — Windows WAN workstation
- `jump-wu` — Ubuntu DMZ jump box
- `mgmt01` — Ubuntu management workstation
- `wks01` — Windows LAN workstation
- `wazuh` — Wazuh manager at `172.16.200.10`

---

## 🗺️ Network Layout Used

### `edge01`

- `eth0` WAN: `10.0.17.177/24`
- `eth1` DMZ: `172.16.50.2/29`
- `eth2` LAN: `172.16.150.2/24`

### DMZ

- `nginx-wu`: `172.16.50.3/29`
- `jump-wu`: `172.16.50.4/29`

### LAN

- `mgmt01`: `172.16.150.10/24`
- `dhcp-wu`: `172.16.150.200/24`
- `wks01`: DHCP client

### MGMT

- `fw-mgmt` LAN side: `172.16.150.3`
- `fw-mgmt` MGMT side: `172.16.200.2`
- `wazuh`: `172.16.200.10`

### WAN

- `Traveler-wu`: `10.0.17.17/24`
- WAN gateway and DNS: `10.0.17.2`

---

## 🔧 Part 1 — Build `edge01` Base Routing, NAT, DNS, and RIP

The first goal was to make `edge01` behave like the old `fw01`, but with the new assessment requirements. The firewall needed three interfaces, a default route, DNS, source NAT for DMZ, LAN, and MGMT, DNS forwarding for DMZ and LAN while also accepting MGMT traffic, and RIP to advertise the DMZ network.

### Before configuring `edge01` in VyOS, verify the Proxmox network first

Before touching the CLI, I made sure the **Proxmox network devices for every new VM were attached to the correct network segments**. This part is very important because even a correct CLI configuration will fail if the VM NIC is attached to the wrong bridge.

I checked that:

- `edge01` had:
  - WAN NIC on the WAN bridge
  - DMZ NIC on the DMZ bridge
  - LAN NIC on the LAN bridge
- `nginx-wu` was attached to the **DMZ** bridge
- `Traveler-wu` was attached to the **WAN** bridge
- `dhcp-wu` was attached to the **LAN** bridge

### Why this mattered

Without this base setup:
- DMZ and LAN hosts would not get outbound internet access
- internal systems would not be able to resolve names through `edge01`
- `fw-mgmt` would not learn the DMZ route correctly
- `edge01` would not learn the MGMT route back through RIP

### Commands used on `edge01`
```bash
configure

set system host-name 'edge01-wu'

set interfaces ethernet eth0 description 'WAN'
set interfaces ethernet eth0 address '10.0.17.177/24'

set interfaces ethernet eth1 description 'DMZ'
set interfaces ethernet eth1 address '172.16.50.2/29'

set interfaces ethernet eth2 description 'LAN'
set interfaces ethernet eth2 address '172.16.150.2/24'

set protocols static route 0.0.0.0/0 next-hop '10.0.17.2'
set system name-server '10.0.17.2'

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

set service dns forwarding listen-address '172.16.50.2'
set service dns forwarding listen-address '172.16.150.2'
set service dns forwarding allow-from '172.16.50.0/29'
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding allow-from '172.16.200.0/28'
set service dns forwarding system

set protocols rip interface 'eth2'
set protocols rip network '172.16.50.0/29'

commit
save
exit
```

### Verification commands
```bash
show interfaces
show nat source rules
show configuration commands | match "dns forwarding"
show ip route
ping 10.0.17.2
ping 8.8.8.8
ping google.com
```

### Result

This verified that:

- the interfaces were correct
- the default route was working
- source NAT was in place
- DNS forwarding worked
- edge01 had WAN connectivity and name resolution

### RIP fix on fw-mgmt

At first, edge01 did not learn the MGMT route. The fix was on fw-mgmt.

**Commands used on fw-mgmt:**
```bash
configure
set protocols rip interface 'eth0'
set protocols rip network '172.16.200.0/28'
commit
save
exit
```

### Verification

On edge01, I rechecked the route table:
```bash
show ip route
```

I wanted to see the MGMT route learned through RIP, which then appeared through 172.16.150.3 on eth2.

### Why this mattered

This was critical because edge01 needed a path to the Wazuh manager at 172.16.200.10 for later agent traffic and firewall tests.

---

## 🖥️ Part 2 — Build the New Ubuntu nginx DMZ Host

The assessment replaced the old web01 with a new Ubuntu nginx host in the DMZ using the same IP. It also required a named sudo user, nginx installed and enabled, and an index page showing the hostname. Deliverable 1 required showing id and a successful ping to champlain.edu before the zone firewalls were active.

### Commands used on nginx-wu
```bash
ip -br a
```

I confirmed the active NIC was ens18, then configured the host:
```bash
sudo hostnamectl set-hostname nginx-wu

sudo adduser wu
sudo usermod -aG sudo wu
```

### Netplan configuration
```bash
sudo tee /etc/netplan/50-cloud-init.yaml > /dev/null <<'EOF'
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: no
      addresses:
        - 172.16.50.3/29
      routes:
        - to: default
          via: 172.16.50.2
      nameservers:
        addresses:
          - 172.16.50.2
EOF

sudo netplan try
sudo netplan apply
```

### Verification
```bash
ip a
ip r
ping -c 2 172.16.50.2
ping -c 2 8.8.8.8
ping -c 2 champlain.edu
```

This confirmed:

- DMZ IP was correct
- default route was correct
- NAT through edge01 worked
- DNS forwarding through edge01 worked

### Install and configure nginx
```bash
sudo apt update
sudo apt install -y nginx

sudo rm -f /var/www/html/index.nginx-debian.html
echo "SEC-350 Assessment Work $(hostname) here!" | sudo tee /var/www/html/index.html

sudo systemctl enable --now nginx
sudo systemctl status nginx --no-pager
```

### UFW note

I checked the host firewall:
```bash
sudo ufw status
```

ufw was inactive. That was not a problem because the real filtering in this lab was being done by edge01, not Ubuntu's host firewall.

### Correct Deliverable 1 commands
```bash
hostname
id
ping -c 2 champlain.edu
```

The id output needed to show that wu was in the sudo group.

**Screenshot — Deliverable 1:** hostname, id, ping -c 2 champlain.edu

<img width="646" height="284" alt="image" src="https://github.com/user-attachments/assets/eb71d73a-1e6b-4f60-8d32-aba5087596ec" />

---

## 🪟 Part 3 — Configure Traveler-wu on the WAN

The Traveler workstation had to be renamed, assigned its WAN IP, and configured to use 10.0.17.2 for both default gateway and DNS. It also needed a named admin user.

### Commands used in PowerShell

**Rename the host:**
```powershell
Rename-Computer -NewName "Traveler-wu" -Restart
```

**After reboot, create the named admin account:**
```powershell
net user wu "YourChosenPassword123!" /add
net localgroup Administrators wu /add
```

**Check the adapter name:**
```powershell
Get-NetAdapter
```

**Set the IP, gateway, and DNS:**
```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.0.17.17 -PrefixLength 24 -DefaultGateway 10.0.17.2
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.0.17.2
```

### Verification
```powershell
hostname
whoami
ipconfig
ping 10.0.17.2
```

This confirmed:

- hostname was Traveler-wu
- named user was in use
- IP was correct
- gateway was correct
- WAN connectivity to the upstream router worked

**Screenshot — Traveler network verification**

<img width="519" height="504" alt="image" src="https://github.com/user-attachments/assets/5b33842c-fe52-4717-9967-0c2765d8c78c" />

---

## 🔀 Part 4 — Add Port Forwarding on edge01

The assessment required WAN TCP/80 to forward to nginx. It also later required WAN TCP/22 to forward to jump for passwordless SSH testing from Traveler.

### Why this mattered

- Port 80 exposed the public web service
- Port 22 exposed jump to the WAN for the Traveler-to-jump SSH deliverable

### Commands used on edge01
```bash
configure

set nat destination rule 10 description 'HTTP to nginx'
set nat destination rule 10 inbound-interface name 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 destination port '80'
set nat destination rule 10 translation address '172.16.50.3'
set nat destination rule 10 translation port '80'

set nat destination rule 20 description 'SSH to jump'
set nat destination rule 20 inbound-interface name 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 destination port '22'
set nat destination rule 20 translation address '172.16.50.4'
set nat destination rule 20 translation port '22'

commit
save
exit
```

### Verification on edge01
```bash
show nat destination rules
```

### Verification from Traveler-wu
```powershell
hostname
whoami
curl http://10.0.17.177
```

This returned HTTP 200 and showed the custom nginx page content.

**Screenshot — Deliverable 2:** Traveler to nginx port forwarding

<img width="781" height="404" alt="image" src="https://github.com/user-attachments/assets/d11db5ff-73ac-4c2d-a668-7a3f121b7989" />

### Important management note

When I later tried SSH to 10.0.17.177, it landed on jump, not edge01. That was correct and expected because WAN port 22 was being forwarded to jump.

That meant:

- `ssh wu@10.0.17.177` from the WAN = jump
- to manage edge01 directly, I used either:
  - the Proxmox console, or
  - SSH from mgmt01 to the LAN IP 172.16.150.2

---

## 👤 Part 5 — Create a Named User and SSH Access on edge01

To make firewall management easier, I created a named user on edge01 so I could SSH in and copy/paste commands instead of typing everything through the console.

### Working commands
```bash
configure
set system login user wu full-name 'wu'
set system login user wu authentication plaintext-password 'YourStrongPasswordHere'
set service ssh
commit
save
exit
```

After that, I could SSH into edge01.

### Important access note

Because WAN port 22 was forwarded to jump, the correct way to SSH into the firewall itself was from mgmt01:
```bash
ssh wu@172.16.150.2
```

That worked and was the cleanest way to manage edge01 directly from inside the LAN.

For example, one easy way to manage edge01 is to put all of your firewall commands into a Google Doc or text file, open that document on mgmt01, SSH from mgmt01 into the firewall, and then copy and paste the commands directly into the VyOS session. On Linux, you can usually copy with Ctrl + Shift + C and paste with Ctrl + Shift + V in the terminal. This is much faster and less error-prone than typing every firewall command by hand in the console.

<img width="1225" height="616" alt="image" src="https://github.com/user-attachments/assets/12953ba9-8eca-4e7a-9333-64599655b0c7" />

When you pasted the command in:
<img width="1285" height="415" alt="image" src="https://github.com/user-attachments/assets/71ce2f30-fa1d-459a-9c68-55e1f5dd570e" />

---

## 🔐 Part 6 — Remove the Old web01 Wazuh Agent and Deploy the New nginx Agent

The assessment required removing the dead web01 agent and replacing it with an agent on nginx, then generating an invalid SSH user event for Deliverable 3.

### Removing the old web01 agent

The Wazuh web UI did not show a delete option for the disconnected web01-wu agent, so I used the Wazuh manager CLI instead.

**Commands used on the Wazuh server:**
```bash
sudo /var/ossec/bin/manage_agents
```

Inside the menu:

- list agents
- confirm web01-wu was ID 001
- remove agent 001
- confirm deletion

### Why this mattered

The old disconnected agent had to be removed so that the new nginx host could replace it cleanly.

### Deploying the nginx agent

Instead of manually copying a .deb, I used the Wazuh Deploy new agent wizard, which was easier and closer to how I actually completed the lab.

**Settings used in the wizard:**

- Operating system: Debian / Ubuntu
- Architecture: x86_64
- Wazuh server address: 172.16.200.10
- Group: default
- Agent name: nginx-wu

### Full Wazuh install command used for nginx

After filling in the wizard correctly, I copied the generated command and pasted it into the nginx terminal.
```bash
curl -so wazuh-agent-4.3.11.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.11-1_amd64.deb && sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='default' dpkg -i ./wazuh-agent-4.3.11.deb
```

### Start and verify the agent on nginx
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now wazuh-agent
sudo systemctl status wazuh-agent --no-pager
```

### SSH host key fix from mgmt01

When I SSHed from mgmt01 to 172.16.50.3, I got a REMOTE HOST IDENTIFICATION HAS CHANGED warning because 172.16.50.3 used to belong to web01 and now belonged to nginx.

**Correct fix on mgmt01:**
```bash
ssh-keygen -R 172.16.50.3
ssh wu@172.16.50.3
```

After accepting the new host key, SSH worked normally.

### Generate the invalid user event for Deliverable 3

From mgmt01:
```bash
ssh eviluser@172.16.50.3
```

Let that fail once or twice, then do a valid login:
```bash
ssh wu@172.16.50.3
sudo -i
```

Then in Wazuh, open nginx-wu and search Security events for the failed SSH user event.

**Screenshot — Deliverable 3:** invalid SSH user on nginx in Wazuh

<img width="784" height="273" alt="image" src="https://github.com/user-attachments/assets/96823670-3f0f-4cf1-8238-fb0b1468b259" />

---

## 🔥 Part 7 — Build the edge01 Zone Firewalls

This was the biggest and most important part of the lab. The firewall had to implement WAN, DMZ, and LAN zones with default drop and default logging, while still allowing the exact traffic required by the assessment.

### Full working edge01 firewall configuration
```bash
configure

set firewall zone WAN interface 'eth0'
set firewall zone DMZ interface 'eth1'
set firewall zone LAN interface 'eth2'

set firewall ipv4 name WAN-to-DMZ default-action 'drop'
set firewall ipv4 name WAN-to-DMZ enable-default-log

set firewall ipv4 name DMZ-to-WAN default-action 'drop'
set firewall ipv4 name DMZ-to-WAN enable-default-log

set firewall ipv4 name WAN-to-LAN default-action 'drop'
set firewall ipv4 name WAN-to-LAN enable-default-log

set firewall ipv4 name LAN-to-WAN default-action 'drop'
set firewall ipv4 name LAN-to-WAN enable-default-log

set firewall ipv4 name DMZ-to-LAN default-action 'drop'
set firewall ipv4 name DMZ-to-LAN enable-default-log

set firewall ipv4 name LAN-to-DMZ default-action 'drop'
set firewall ipv4 name LAN-to-DMZ enable-default-log

set firewall zone WAN from DMZ firewall name 'DMZ-to-WAN'
set firewall zone WAN from LAN firewall name 'LAN-to-WAN'

set firewall zone DMZ from WAN firewall name 'WAN-to-DMZ'
set firewall zone DMZ from LAN firewall name 'LAN-to-DMZ'

set firewall zone LAN from WAN firewall name 'WAN-to-LAN'
set firewall zone LAN from DMZ firewall name 'DMZ-to-LAN'

set firewall ipv4 name WAN-to-DMZ rule 1 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 1 state established enable
set firewall ipv4 name WAN-to-DMZ rule 1 state related enable
set firewall ipv4 name WAN-to-DMZ rule 1 description 'Allow established related back to DMZ'

set firewall ipv4 name WAN-to-DMZ rule 10 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 10 protocol 'tcp'
set firewall ipv4 name WAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall ipv4 name WAN-to-DMZ rule 10 destination port '80'
set firewall ipv4 name WAN-to-DMZ rule 10 description 'Allow WAN HTTP to nginx'

set firewall ipv4 name WAN-to-DMZ rule 20 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 20 protocol 'tcp'
set firewall ipv4 name WAN-to-DMZ rule 20 destination address '172.16.50.4'
set firewall ipv4 name WAN-to-DMZ rule 20 destination port '22'
set firewall ipv4 name WAN-to-DMZ rule 20 description 'Allow WAN SSH to jump'

set firewall ipv4 name DMZ-to-WAN rule 1 action 'accept'
set firewall ipv4 name DMZ-to-WAN rule 1 state established enable
set firewall ipv4 name DMZ-to-WAN rule 1 state related enable
set firewall ipv4 name DMZ-to-WAN rule 1 description 'Allow established related back to WAN'

set firewall ipv4 name WAN-to-LAN rule 1 action 'accept'
set firewall ipv4 name WAN-to-LAN rule 1 state established enable
set firewall ipv4 name WAN-to-LAN rule 1 state related enable
set firewall ipv4 name WAN-to-LAN rule 1 description 'Allow established related back to LAN'

set firewall ipv4 name LAN-to-WAN rule 10 action 'accept'
set firewall ipv4 name LAN-to-WAN rule 10 description 'Allow LAN outbound to WAN'

set firewall ipv4 name DMZ-to-LAN rule 1 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 1 state established enable
set firewall ipv4 name DMZ-to-LAN rule 1 state related enable
set firewall ipv4 name DMZ-to-LAN rule 1 description 'Allow established related back to LAN'

set firewall ipv4 name DMZ-to-LAN rule 20 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 20 protocol 'tcp'
set firewall ipv4 name DMZ-to-LAN rule 20 source address '172.16.50.3'
set firewall ipv4 name DMZ-to-LAN rule 20 destination address '172.16.200.10'
set firewall ipv4 name DMZ-to-LAN rule 20 destination port '1514,1515'
set firewall ipv4 name DMZ-to-LAN rule 20 description 'Allow nginx to Wazuh'

set firewall ipv4 name DMZ-to-LAN rule 30 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 30 protocol 'tcp'
set firewall ipv4 name DMZ-to-LAN rule 30 source address '172.16.50.4'
set firewall ipv4 name DMZ-to-LAN rule 30 destination address '172.16.200.10'
set firewall ipv4 name DMZ-to-LAN rule 30 destination port '1514,1515'
set firewall ipv4 name DMZ-to-LAN rule 30 description 'Allow jump to Wazuh'

set firewall ipv4 name LAN-to-DMZ rule 1 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 1 state established enable
set firewall ipv4 name LAN-to-DMZ rule 1 state related enable
set firewall ipv4 name LAN-to-DMZ rule 1 description 'Allow established related back to DMZ'

set firewall ipv4 name LAN-to-DMZ rule 10 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 10 protocol 'tcp'
set firewall ipv4 name LAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall ipv4 name LAN-to-DMZ rule 10 destination port '80'
set firewall ipv4 name LAN-to-DMZ rule 10 description 'Allow LAN HTTP to nginx'

set firewall ipv4 name LAN-to-DMZ rule 20 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 20 protocol 'tcp'
set firewall ipv4 name LAN-to-DMZ rule 20 source address '172.16.150.10'
set firewall ipv4 name LAN-to-DMZ rule 20 destination address '172.16.50.0/29'
set firewall ipv4 name LAN-to-DMZ rule 20 destination port '22'
set firewall ipv4 name LAN-to-DMZ rule 20 description 'Allow mgmt01 SSH to all DMZ hosts'

commit
save
exit
```

### Verification commands
```bash
show configuration commands | match "firewall zone"
show firewall ipv4 name WAN-to-DMZ
show firewall ipv4 name DMZ-to-WAN
show firewall ipv4 name WAN-to-LAN
show firewall ipv4 name LAN-to-WAN
show firewall ipv4 name DMZ-to-LAN
show firewall ipv4 name LAN-to-DMZ
```

### Logging note

On this platform, logs were often found in rotated files, so the safest method was:
```bash
ls -l /var/log/messages*
cat /var/log/messages* | grep "DMZ-to-WAN" | head -n 5
```

That was better than assuming everything would be in /var/log/messages only.

---

## ✅ Part 8 — Deliverable 4 and Deliverable 5 Checks

### Deliverable 4 — SSH from mgmt01 to nginx
```bash
ssh wu@172.16.50.3
```

This validated the LAN-to-DMZ SSH rule for mgmt01.

**Screenshot — Deliverable 4:** mgmt01 SSH to nginx

<img width="782" height="327" alt="image" src="https://github.com/user-attachments/assets/27369f8c-790c-4a01-ab5e-0ea3b50a0c32" />

### Deliverable 5 — DMZ to WAN HTTPS must fail and log

From nginx:
```bash
curl -vk https://champlain.edu
```

### Why this mattered

The firewall was supposed to allow established return traffic from the WAN, but not allow nginx to initiate new HTTPS sessions to the WAN after the firewall was active. The assessment specifically required a logged drop with TCP and DPT=443.

### Log capture on edge01
```bash
cat /var/log/messages* | grep "DMZ-to-WAN" | grep "DPT=443" | head -n 5
```

**Screenshot — Deliverable 5:** DMZ-to-WAN drop with DPT=443

<img width="782" height="397" alt="image" src="https://github.com/user-attachments/assets/41d79528-d46c-46d3-b861-528e6fbd95d0" />

---

## 📡 Part 9 — Build the New dhcp-wu LAN Host

The assessment required installing a DHCP server on the LAN with a pool of 172.16.150.100-172.16.150.150, router 172.16.150.2, and DNS 172.16.150.2.

### Base host setup
```bash
sudo hostnamectl set-hostname dhcp-wu

sudo adduser wu
sudo usermod -aG sudo wu
```

### Check interface name
```bash
ip -br a
```

### Netplan for the DHCP server
```bash
sudo tee /etc/netplan/50-cloud-init.yaml > /dev/null <<'EOF'
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: no
      addresses:
        - 172.16.150.200/24
      routes:
        - to: default
          via: 172.16.150.2
      nameservers:
        addresses:
          - 172.16.150.2
EOF

sudo netplan try
sudo netplan apply
```

### Install DHCP and SSH
```bash
sudo apt update
sudo apt install -y isc-dhcp-server openssh-server
```

### Bind DHCP to the correct interface
```bash
sudo nano /etc/default/isc-dhcp-server
```

Set:
```
INTERFACESv4="ens18"
```

### DHCP scope configuration
```bash
sudo cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak
sudo nano /etc/dhcp/dhcpd.conf
```

Use:
```
authoritative;

default-lease-time 600;
max-lease-time 7200;

subnet 172.16.150.0 netmask 255.255.255.0 {
    range 172.16.150.100 172.16.150.150;
    option routers 172.16.150.2;
    option domain-name-servers 172.16.150.2;
    option subnet-mask 255.255.255.0;
}
```

### Start the DHCP service
```bash
sudo systemctl enable --now isc-dhcp-server
sudo systemctl status isc-dhcp-server --no-pager
sudo systemctl enable --now ssh
```

---

## 🔐 Part 10 — Install the Wazuh Agent on dhcp-wu

I used the same Wazuh web wizard method that worked for nginx, instead of doing a manual package copy.

### Wizard settings used

- Operating system: Debian / Ubuntu
- Architecture: x86_64
- Wazuh server address: 172.16.200.10
- Group: default
- Agent name: dhcp-wu

### Full Wazuh install command used for dhcp

After filling in the wizard correctly, I copied the generated command and pasted it into the dhcp terminal.
```bash
curl -so wazuh-agent-4.3.11.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.11-1_amd64.deb && sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='default' dpkg -i ./wazuh-agent-4.3.11.deb
```

### Start the agent
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now wazuh-agent
sudo systemctl status wazuh-agent --no-pager
```

### Fix fw-mgmt so dhcp-wu can reach Wazuh

The dhcp agent did not appear in Wazuh at first because the LAN-to-MGMT Wazuh rules were using DMZ source IPs. I had to add a rule for the actual DHCP server IP 172.16.150.200.

**Commands used on fw-mgmt:**
```bash
configure
set firewall ipv4 name LAN-to-MGMT rule 40 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 40 description 'Allow dhcp to Wazuh'
set firewall ipv4 name LAN-to-MGMT rule 40 destination address '172.16.200.10'
set firewall ipv4 name LAN-to-MGMT rule 40 destination port '1514,1515'
set firewall ipv4 name LAN-to-MGMT rule 40 protocol 'tcp'
set firewall ipv4 name LAN-to-MGMT rule 40 source address '172.16.150.200'
commit
save
```

### Clear the stale Wazuh lock on dhcp-wu

The service later failed because another instance was locking the process. I fixed it with:
```bash
sudo systemctl stop wazuh-agent
sudo pkill -f /var/ossec/bin
sleep 2
sudo rm -f /var/ossec/var/start-script-lock
sudo systemctl start wazuh-agent
sudo systemctl status wazuh-agent --no-pager -l
```

After that, the Wazuh dashboard finally showed all 3 active agents:

- jump-wu
- nginx-wu
- dhcp-wu

---

## 📊 Part 11 — Deliverable 6 and Deliverable 9 Validation

The assessment required wks01 to obtain a lease from the new DHCP server and to browse to nginx.

### Commands used on wks01
```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

This validated:

- DHCP was working
- the lease came from the new DHCP server
- the router was 172.16.150.2
- the DNS server was 172.16.150.2

**Screenshot — Deliverable 6:** DHCP lease information

<img width="696" height="814" alt="image" src="https://github.com/user-attachments/assets/6a4ff6d9-94c5-4cdb-b465-c438d00bedd7" />

### Browser validation

From wks01, browse to:
```
http://172.16.50.3
```

This confirmed that:

- LAN-to-DMZ TCP/80 was working
- nginx was reachable from the LAN

**Screenshot — Deliverable 9:** wks01 browsing to nginx

<img width="618" height="319" alt="image" src="https://github.com/user-attachments/assets/bd2c9e3e-7524-4ae2-954f-46fc00adcd42" />

---

## 🔍 Part 12 — Deliverable 7 Validation

The assessment required an agent-based invalid SSH user event for the DHCP server.

From mgmt01:
```bash
ssh eviluser@172.16.150.200
```

Let that fail, then check dhcp-wu in Wazuh under Security events for the invalid user SSH event.

**Screenshot — Deliverable 7:** invalid SSH user on dhcp in Wazuh

<img width="779" height="321" alt="image" src="https://github.com/user-attachments/assets/758287ce-bfad-43c1-9d90-cfe3b8887a0a" />

---

## 🔑 Part 13 — Deliverable 8 Traveler to Jump Passwordless SSH

The assessment required a functional RSA keypair login from Traveler to jump.

### Why the destination mattered

Because WAN port 22 on 10.0.17.177 was forwarded to jump, SSH to the WAN IP correctly landed on jump, not on edge01.

### On Traveler, generate an RSA keypair
```powershell
mkdir $env:USERPROFILE\.ssh -Force
ssh-keygen -t rsa -b 4096 -f $env:USERPROFILE\.ssh\traveler_jump_rsa
type $env:USERPROFILE\.ssh\traveler_jump_rsa.pub
```

### On jump, create the .ssh directory and authorized_keys
```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

Paste the public key into authorized_keys.

### Test from Traveler
```powershell
ssh -i $env:USERPROFILE\.ssh\traveler_jump_rsa wu@10.0.17.177
```

That should land on jump through the WAN SSH port forward.

**Screenshot — Deliverable 8:** Traveler passwordless SSH to jump

<img width="782" height="832" alt="image" src="https://github.com/user-attachments/assets/2c448b16-a238-4e15-ad28-41e319e18585" />

---

## 💡 Reflection

This practical assessment was a good test of whether I really understood how the SEC-350 environment fit together instead of just following isolated lab directions. The most important lesson from this assessment was that getting a system to work is usually about understanding the traffic path first, then checking whether the network, firewall, routing, and service configuration all agree with each other.

The beginning of the lab showed that even before touching CLI commands, it was important to verify that the Proxmox networks were correct. If edge01, nginx, Traveler, or dhcp had been attached to the wrong bridge, the rest of the configuration would have looked correct on paper but still failed in practice. That reminded me that virtualization settings are just as important as the operating system settings inside the VM.

The firewall work was the biggest technical part of the lab. I had to build routing, NAT, DNS forwarding, and RIP first, then later add the zone-based firewall rules. That process helped me understand how the firewall has to do more than just block or allow traffic. It also has to route correctly, know where all the internal networks are, and provide services like DNS forwarding so the rest of the environment can actually function. I also learned that platform version differences matter a lot. Some of the first VyOS syntax I expected to work did not match the version I was using, so I had to adapt the commands to the syntax that my system actually supported.

The Wazuh parts were also a good reminder that a service being installed is not the same thing as the service being fully operational. The nginx agent worked fairly smoothly once the old web01 agent was removed and the new host key issue was fixed, but the dhcp agent was more complicated. First, it did not show up in Wazuh because the firewall rule on fw-mgmt was allowing the wrong source IPs. Then later the agent service failed because of a stale lock and leftover processes. That problem especially showed me why it is important to check logs, service status, and the manager-side agent list instead of guessing.

Another useful lesson was learning the difference between the firewall's WAN IP and its LAN management IP. Because port 22 on the WAN side was forwarded to jump, SSHing to the WAN IP did not take me to edge01. Once I realized that, the correct management path was to SSH from mgmt01 directly to 172.16.150.2. That made the work much easier and made it possible to copy and paste large firewall command blocks instead of typing them one line at a time through the console.

Overall, this assessment helped tie together routing, NAT, zone firewalls, DHCP, Linux host configuration, Windows host configuration, SSH troubleshooting, and Wazuh monitoring in one complete environment. It felt much more like building and troubleshooting a real network than doing a single isolated lab task, and it gave me more confidence in working through layered network problems step by step.

---