# SEC-350 Lab 06 - Port Forwarding and Jump Boxes

> **Name:** Wu Dong  
> **Lab Goal:** Replace the DMZ static route from rw01 with port forwarding on fw01, deploy a Jump Box in the DMZ, and install/register a Wazuh agent on the jump box so the DMZ host is monitored without exposing the full DMZ network to the WAN.

---

## 📋 Table of Contents

- [Network and Host Info Used](#-network-and-host-info-used)
- [Step 1 — Remove the DMZ static route from rw01](#step-1--remove-the-dmz-static-route-from-rw01)
- [Step 2 — Port Forward HTTP to web01](#step-2--port-forward-http-to-web01)
- [Step 3 — Build the Jump Box in the DMZ](#step-3--build-the-jump-box-in-the-dmz)
- [Step 4 — Create unprivileged jump user and SSH key access](#step-4--create-unprivileged-jump-user-and-ssh-key-access)
- [Step 5 — Port Forward SSH to jump](#step-5--port-forward-ssh-to-jump)
- [Step 6 — Allow jump to reach Wazuh manager](#step-6--allow-jump-to-reach-wazuh-manager)
- [Step 7 — Install Wazuh agent on jump](#step-7--install-wazuh-agent-on-jump)
- [Deliverable 5 — Agent registered in Wazuh UI](#deliverable-5--agent-registered-in-wazuh-ui)
- [Problems I Hit and Fixes](#-problems-i-hit-and-fixes)
- [Reflection](#-reflection)

---

## 🌐 Network and Host Info Used

### fw01 (VyOS)

- **WAN (eth0):** `10.0.17.117/24`
- **DMZ (eth1):** `172.16.50.2/29`
- **LAN (eth2):** `172.16.150.2/24`

### Other Hosts

- **rw01 (WAN):** `10.0.17.17/24`
- **web01 (DMZ):** `172.16.50.3/29`
- **jump-wu (DMZ):** `172.16.50.4/29`
- **Wazuh manager (MGMT):** `172.16.200.10`

### fw-mgmt (VyOS) zones

- **LAN member:** eth0
- **MGMT member:** eth1
- **From MGMT → LAN:** MGMT-to-LAN
- **From LAN → MGMT:** LAN-to-MGMT

---

## 🔧 Step 1 — Remove the DMZ static route from rw01

### What I did

The lab required removing the static route that let rw01 directly know the DMZ network. This forces WAN access to go only through specific port forwards, not full network routing.

### Commands (rw01)
```bash
ip route
ip route | grep 172.16.50.0
sudo ip route del 172.16.50.0/29 via 10.0.17.117
ip route
```

**Why:** Removing the route prevents WAN host rw01 from reaching DMZ by normal routing. This is more secure because the only exposure becomes the specific ports we intentionally forward.

---

## 🔀 Step 2 — Port Forward HTTP to web01 (WAN:80 → DMZ web01:80)

### What I did

Created a destination NAT rule so traffic to fw01 WAN IP on port 80 gets forwarded to web01 port 80.

### Commands (fw01 VyOS)
```bash
configure

set nat destination rule 10 description 'HTTP to web01'
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 destination port 80
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80

commit
save
exit
```

### Verify NAT rule (fw01)
```bash
show nat destination rules
show nat destination rules | match 10
```

**Why:** Port forwarding allows WAN users to reach the web service without learning the DMZ route.

---

## 🖥️ Step 3 — Build the Jump Box in the DMZ (jump-wu)

### 3.1 Set static IP (Netplan) on jump

**What I did:**

Configured the jump box network statically to `172.16.50.4/29` with gateway `172.16.50.2`. I originally hit YAML indentation issues, so I rewrote the file cleanly and applied it.

### Commands (jump)
```bash
sudo tee /etc/netplan/50-cloud-init.yaml > /dev/null <<'EOF'
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: no
      addresses:
        - 172.16.50.4/29
      routes:
        - to: default
          via: 172.16.50.2
      nameservers:
        addresses:
          - 172.16.50.2
          - 8.8.8.8
EOF
```

**Apply + verify:**
```bash
sudo netplan try
sudo netplan apply

ip a show ens18
ip r
ping -c 2 172.16.50.2
```

**Why:** Jump must be stable and reachable in the DMZ. Static IP ensures firewall/NAT rules and access controls always point to the correct host.

---

## 👤 Step 4 — Create unprivileged jump user and SSH key access

### 4.1 Create the passwordless "jump" user

**What I did:**

Created an unprivileged account `wu-jump` that will be used for WAN SSH access through the port forward.

**Command (jump):**
```bash
sudo adduser --disabled-password --gecos wu-jump wu-jump
```

**Verify:**
```bash
id wu-jump
groups wu-jump
```

**Why:** This user should not have admin rights. It is intentionally limited so that WAN SSH access lands on a low-privilege account.

---

### 4.2 Generate the dedicated SSH key on rw01

**What I did:**

Created a dedicated SSH key for jump box access.

**Commands (rw01):**
```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh

ssh-keygen -t ed25519 -f ~/.ssh/jump_wu -C "sec350 jump access"
ls -l ~/.ssh/jump_wu*
cat ~/.ssh/jump_wu.pub
```

**Why:** Key-based authentication is more secure than passwords and is required for automated, repeatable admin access.

---

### 4.3 Setup authorized_keys on jump (fix included)

**What I did:**

Created the `.ssh` folder and `authorized_keys` file for `wu-jump` and set correct permissions. I initially had the wrong filename (`authorized_key`), which caused SSH to prompt for a password. Fixing the filename to `authorized_keys` made key auth work.

**Commands (jump):**
```bash
sudo mkdir -p /home/wu-jump/.ssh
sudo chmod 700 /home/wu-jump/.ssh

# If the wrong file exists, rename it
sudo mv /home/wu-jump/.ssh/authorized_key /home/wu-jump/.ssh/authorized_keys

sudo touch /home/wu-jump/.ssh/authorized_keys
sudo chmod 600 /home/wu-jump/.ssh/authorized_keys
sudo chown -R wu-jump:wu-jump /home/wu-jump/.ssh
```

**Add the public key (paste content from rw01):**
```bash
sudo nano /home/wu-jump/.ssh/authorized_keys
```

**Verify:**
```bash
ls -la /home/wu-jump/.ssh
```

**Why:** SSH will only trust the key if the file is named `authorized_keys` and permissions are locked down. Wrong name or loose permissions causes SSH to ignore the key and fall back to password.

---

## 🔐 Step 5 — Port Forward SSH to jump (WAN:22 → jump:22)

### 5.1 Configure NAT destination rule for SSH

**Commands (fw01 VyOS):**
```bash
configure

set nat destination rule 20 description 'SSH -> JUMP'
set nat destination rule 20 inbound-interface name eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 destination port 22
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22

commit
save
exit
```

**Verify:**
```bash
show nat destination rules
show nat destination rules | match 20
```

**Why:** This makes `ssh wu-jump@10.0.17.117` land on the jump box instead of the firewall itself.

---

### 5.2 Fix SSH "host key changed" warning (when it happens)

**Commands (rw01):**
```bash
ssh-keygen -R 10.0.17.117
# (Alternate nuclear option)
rm -f ~/.ssh/known_hosts
```

**Why:** If `10.0.17.117` used to be fw01 SSH and now forwards to jump, SSH will detect a different host key and warn you. Removing the old entry lets you accept the new key.

---

### 5.3 Test SSH port forward (rw01 → jump via fw01 WAN)
```bash
ssh -i ~/.ssh/jump_wu wu-jump@10.0.17.117
```

**Why:** This confirms the port forward and key authentication work.

---

## 🔒 Step 6 — Allow jump to reach Wazuh manager (1514/1515)

**What I did:**

Before installing the agent, I verified connectivity from jump to the Wazuh manager. `ping` was blocked/failed, but TCP port checks are what matter. I used `nc` and then fixed firewalls so ports 1514/1515 succeeded.

### 6.1 Allow on fw01 (DMZ → LAN ruleset)

**Commands (fw01 VyOS):**
```bash
configure

set firewall ipv4 name DMZ-to-LAN rule 30 action accept
set firewall ipv4 name DMZ-to-LAN rule 30 protocol tcp
set firewall ipv4 name DMZ-to-LAN rule 30 source address 172.16.50.4
set firewall ipv4 name DMZ-to-LAN rule 30 destination address 172.16.200.10
set firewall ipv4 name DMZ-to-LAN rule 30 destination port '1514,1515'
set firewall ipv4 name DMZ-to-LAN rule 30 description 'Allow jump to Wazuh manager'

commit
save
exit
```

**Verify rule:**
```bash
show firewall ipv4 name DMZ-to-LAN rule 30
```

**Why:** Wazuh agent on jump must communicate to the manager on 1514/1515. Without this rule, traffic would be dropped.

---

### 6.2 Confirm Wazuh manager is listening (on Wazuh server)

**Commands (wazuh01 / manager):**
```bash
sudo ss -lntp | egrep ':1514|:1515'
```

**Why:** If the manager isn't listening, even correct firewall rules won't help. This confirms Wazuh services are up.

---

### 6.3 Allow on fw-mgmt (LAN → MGMT ruleset)

I checked zones on fw-mgmt and confirmed `LAN-to-MGMT` is the ruleset used from LAN → MGMT.

**Command used to confirm (fw-mgmt):**
```bash
show firewall zone
```

**Then I added the allow rule:**
```bash
configure

set firewall ipv4 name LAN-to-MGMT rule 30 action accept
set firewall ipv4 name LAN-to-MGMT rule 30 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 30 source address 172.16.50.4
set firewall ipv4 name LAN-to-MGMT rule 30 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 30 destination port '1514,1515'
set firewall ipv4 name LAN-to-MGMT rule 30 description 'Allow jump to Wazuh manager'

commit
save
exit
```

**Verify:**
```bash
show firewall ipv4 name LAN-to-MGMT rule 30
```

**Why:** Even if fw01 allows DMZ → LAN, a second firewall between LAN and MGMT can still block traffic. This rule completes the path to the Wazuh manager.

---

### 6.4 Test TCP connectivity from jump (proof)
```bash
nc -vz 172.16.200.10 1514
nc -vz 172.16.200.10 1515
```

**Expected:**
```
succeeded! for both
```

**Why:** This proves jump can reach the Wazuh manager on the ports required for enrollment and log shipping.

---

## 📦 Step 7 — Install Wazuh agent on jump (download on mgmt01 + transfer)

**What I did:**

Direct download from jump was slow/unreliable, so I used the lab's recommended method:
- download `.deb` on mgmt01
- `scp` it to jump
- install on jump with `dpkg` + manager variables

### 7.1 Download the agent on mgmt01
```bash
cd /tmp
wget -O wazuh-agent-4.3.11.deb "https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.11-1_amd64.deb"
ls -lh wazuh-agent-4.3.11.deb
```

**Why:** mgmt01 has more reliable access for downloads. Keeping DMZ tight means we avoid opening DMZ → WAN just to fetch packages.

---

### 7.2 Transfer the package to jump
```bash
scp /tmp/wazuh-agent-4.3.11.deb wu-adm@172.16.50.4:/tmp/
```

**Verify on jump:**
```bash
ls -lh /tmp/wazuh-agent-4.3.11.deb
```

**Why:** Copies the installer into the DMZ host securely without changing firewall exposure.

---

### 7.3 Install the agent on jump and point it to the manager
```bash
sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='default' dpkg -i /tmp/wazuh-agent-4.3.11.deb
```

**If dependency errors:**
```bash
sudo apt -y install -f
sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='default' dpkg -i /tmp/wazuh-agent-4.3.11.deb
```

**Why:** The environment variables set the manager IP and group at install time so the agent enrolls correctly.

---

### 7.4 Start and enable agent service
```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
sudo systemctl status wazuh-agent --no-pager
```

**Check agent log:**
```bash
sudo tail -n 50 /var/ossec/logs/ossec.log
```

**Why:** Enables the agent to start on boot and confirms it is running and communicating.

---

## ✅ Deliverable 5 — Agent registered in Wazuh UI

I confirmed the new agent registered successfully in the Wazuh web interface:

- **Agents Active** increased to 2
- **"Last registered agent"** showed `jump-wu`
- **Status** showed Active for the new agent

📸 **Screenshot:** Wazuh Agents page showing jump-wu Active

---

## 🔧 Problems I Hit and Fixes

### 1) VyOS NAT description mistake

I tried setting `description port 80`, but VyOS `description` is only text.

**Fix:** use `destination port` and `translation port` fields for ports.

---

### 2) Netplan YAML errors

Got YAML errors from bad indentation / typo.

**Fix:** rewrote the full netplan file cleanly and applied with `netplan try` and `netplan apply`.

---

### 3) SSH key login failed

SSH kept asking for password.

**Root cause:** wrong file name `authorized_key` instead of `authorized_keys`.

**Fix:** rename to `authorized_keys` and correct permissions/ownership.

---

### 4) Wazuh manager ping didn't work

ICMP (ping) did not respond, but that did not mean Wazuh wouldn't work.

**Fix:** tested the real required TCP ports (1514/1515) with `nc` and updated firewall rules so those ports succeeded.

---

### 5) Wazuh agent install dpkg error

`dpkg` said file not found because the filename/path was wrong or download was interrupted.

**Fix:** downloaded on mgmt01 and transferred via `scp`, then installed from `/tmp` using the exact filename.

---

## 💡 Reflection

This lab showed me why removing static routes and using port forwarding is safer. When rw01 had a route to the DMZ, it could try to reach anything in that network. After removing the route, only the services I intentionally exposed were reachable, like HTTP to web01 and SSH to the jump box. The jump box also makes remote access more controlled, because users land on a limited account first instead of going straight to internal systems. Installing the Wazuh agent on the jump box was a good final step because it proved the DMZ host can still be monitored securely without opening the DMZ to the internet.

---
<img width="987" height="966" alt="image" src="https://github.com/user-attachments/assets/8474a090-aafb-435c-a07a-d0c7830f110d" />
