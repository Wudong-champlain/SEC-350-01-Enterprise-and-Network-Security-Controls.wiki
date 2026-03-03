# SEC-350 Lab 7 - Assessment Prep

> **Student:** Wu Dong  
> **Systems Used:** fw01 (VyOS), jump (Ubuntu), mgmt01 (Ubuntu), wks01 (Windows)

---

## 📋 Table of Contents

- [Deliverable 1 — Backup fw01 Configuration to GitHub](#deliverable-1--backup-fw01-configuration-to-github)
- [Deliverable 2 — Configure fw01 Networking + Troubleshoot Network Bridge + Verify Web Access](#deliverable-2--configure-fw01-networking--troubleshoot-network-bridge--verify-web-access)
- [Deliverable 3 — Passwordless SSH from Windows to Linux](#deliverable-3--passwordless-ssh-from-windows-to-linux)

---

## 💾 Deliverable 1 — Backup fw01 Configuration to GitHub

### Objective

Export the full fw01 configuration as rebuild commands, transfer the file to mgmt01, and push it to GitHub.

---

### Step 1 — Export Configuration (fw01)

**Commands (fw01 – VyOS)**

**First attempt mistake:**

I initially tried running the command inside configure mode and it failed.

**Fix:** Run from operational mode (not inside configure).
```bash
show configuration commands > fw01.full.lab7.txt
ls -l | grep fw01
head fw01.full.lab7.txt
```

If pager opened, I exited using:
```
:q
```

This created a rebuildable configuration file.

---

### Step 2 — Copy File Off fw01

**Command used (fw01 – VyOS)**
```bash
scp fw01.full.lab7.txt wu@172.16.150.10:/home/wu/
```

This pushes the file from fw01 → mgmt01.

**Verify on mgmt01**
```bash
ls -l /home/wu/ | grep fw01
```

File successfully transferred.

---

### Step 3 — Git Installation (mgmt01)

Initially Git was not installed.

**Commands (mgmt01 – Ubuntu)**
```bash
sudo apt update
sudo apt install -y git
```

---

### Step 4 — Generate SSH Key for GitHub

**Commands (mgmt01 – Ubuntu)**
```bash
ssh-keygen -t ed25519
cat ~/.ssh/id_ed25519.pub
```

This generates a new SSH keypair and prints the public key to the screen.

You will see something that looks like:
```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI...
```

Copy the entire line, starting with `ssh-ed25519`.

---

### Add the SSH Public Key to GitHub

1. Log in to your GitHub account in a web browser.
2. Click your profile picture (top-right corner).
3. Click **Settings**.
4. On the left sidebar, click **SSH and GPG keys**.
5. Click **New SSH key**.
6. In the **Title** field, enter something like:
```
mgmt01 Lab 7 Key
```

7. In the **Key** field, paste the entire public key you copied from:
```bash
cat ~/.ssh/id_ed25519.pub
```

8. Click **Add SSH key**.
9. If prompted, confirm with your GitHub password.

---

### Verify SSH Access to GitHub (Recommended)

After adding the key, test it from mgmt01:

**Commands (mgmt01 – Ubuntu)**
```bash
ssh -T git@github.com
```

If successful, you should see:
```
Hi Wudong-champlain! You've successfully authenticated...
```

Now Git operations using SSH will work without password prompts.

---

### Step 5 — Clone Repository
```bash
git clone git@github.com:Wudong-champlain/SEC-350-01-Enterprise-and-Network-Security-Controls.git
cd SEC-350-01-Enterprise-and-Network-Security-Controls
```

---

### Step 6 — Move File into Lab Folder
```bash
mv /home/wu/fw01.full.lab7.txt SEC350/Lab07/fw01/
ls -l SEC350/Lab07/fw01/
```

---

### Step 7 — Git Commit Issue + Fix

**Problem:**

Git returned:
```
Author identity unknown
```

**Fix:**
```bash
git config --global user.name "Wu Dong"
git config --global user.email "YOUR_EMAIL_HERE"
```

**Then:**
```bash
git add .
git commit -m "Lab 7: fw01 config backup"
git push -u origin main
```

Push succeeded.

---

<img width="684" height="659" alt="image" src="https://github.com/user-attachments/assets/adeb8864-3aaa-418c-b4ad-7d406a4466db" />

---

## 🌐 Deliverable 2 — Configure fw01 Networking + Troubleshoot Network Bridge + Verify Web Access

### Step 1 — Verify network on jump (problem happened here)

**Commands (jump – Ubuntu)**
```bash
ip a
ip r
ping -c 2 172.16.50.2
ping -c 2 8.8.8.8
ip neigh show
cat /etc/resolv.conf
resolvectl status
sudo apt install -y nginx
```

**Result I got at first (failed)**

- `ping -c 2 172.16.50.2` returned `Destination Host Unreachable`
- `ping -c 2 8.8.8.8` failed (no internet)
- `ip neigh show` showed `172.16.50.2` as `FAILED` (ARP could not resolve gateway)
- Because there was no internet, apt could not fetch packages, so nginx could not install yet

---

### Step 2 — Check fw01 using sanity-check commands (confirm fw01 config)

**Commands (fw01 – VyOS)**
```bash
show interfaces
ip r
show configuration commands
show nat source rules
show nat destination rules
show firewall
```

**What I learned**

fw01 looked fine. Since jump could not ARP the gateway and fw01 config looked normal, the problem was not my firewall rules or routing.

**Root cause:** The instructor temporarily disabled/removed my network interface/bridge in Proxmox, so my network segment was down. Once restored, connectivity worked again.

---

### Step 3 — Configure fw01 Interfaces (WAN, DMZ, LAN)

**Commands (fw01 – VyOS)**
```bash
configure

set interfaces ethernet eth0 address 10.0.17.117/24
set interfaces ethernet eth0 description "WAN"

set interfaces ethernet eth1 address 172.16.50.2/29
set interfaces ethernet eth1 description "DMZ"

set interfaces ethernet eth2 address 172.16.150.2/24
set interfaces ethernet eth2 description "LAN"

commit
save
exit
```

**Verification (fw01 – VyOS)**
```bash
show interfaces
```

**Expected:**

- `eth0` → `10.0.17.117/24`
- `eth1` → `172.16.50.2/29`
- `eth2` → `172.16.150.2/24`

---

### Step 4 — Configure Default Route

**Commands (fw01 – VyOS)**
```bash
configure
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
commit
save
exit
```

**Verification**
```bash
ip r
```

**Expected:** `default via 10.0.17.2 dev eth0`

---

### Step 5 — Configure Source NAT (Masquerade)

**Commands (fw01 – VyOS)**
```bash
configure

set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade

set nat source rule 20 outbound-interface name eth0
set nat source rule 20 source address 172.16.150.0/24
set nat source rule 20 translation address masquerade

commit
save
exit
```

**Verification**
```bash
show nat source rules
```

**Expected:**

rule 10 and rule 20 present as masquerade

---

### Step 6 — Verify connectivity works after bridge restored

**Commands (jump – Ubuntu)**
```bash
ping -c 2 172.16.50.2
ping -c 2 8.8.8.8
```

**Expected:** replies from both, 0% loss

---

### Step 7 — Install and start nginx on jump

**Commands (jump – Ubuntu)**

**Check host firewall:**
```bash
sudo ufw status
```

**Expected:** `Status: inactive`

**Update and install nginx:**
```bash
sudo apt update
sudo apt install -y nginx
```

**Enable and start nginx:**
```bash
sudo systemctl enable --now nginx
sudo systemctl status nginx --no-pager
```

**Expected:** `Active: active (running)`

**Create custom page:**
```bash
echo "WU-Jump pager for Lab 7" | sudo tee /var/www/html/index.html
```

**Local test on jump:**
```bash
curl http://127.0.0.1
```

**Expected:** prints `WU-Jump pager for Lab 7`

---

### Step 8 — Verify web access from mgmt01 (proof)

**Verification (mgmt01 – Browser)**

On mgmt01, opened:
```
http://172.16.50.4
```

**Expected:** page loads and shows `WU-Jump pager for Lab 7`

**Deliverable 2 complete.**


<img width="681" height="185" alt="image" src="https://github.com/user-attachments/assets/60028625-307b-438d-b0c2-2a2eef221df8" />

---

## 🔐 Deliverable 3 — Passwordless SSH from Windows to Linux

### Objective

Configure passwordless SSH from wks01 (Windows) → mgmt01 (Ubuntu)

---

### Step 1 — Generate Keypair (Windows)

This creates two files on Windows:

- **Private key** stays on wks01 (never share it)
- **Public key** gets copied to the Linux system (authorized_keys)

**Commands (wks01 – PowerShell)**
```powershell
ssh-keygen -t ed25519
type $env:USERPROFILE\.ssh\id_ed25519.pub
```

**Expected:**

- `ssh-keygen` creates keys in `C:\Users\<you>\.ssh\`
- `type` prints one line that starts with:
```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA...
```

**What I did:**

Copied the entire `ssh-ed25519` public key line to paste into Linux.

---

### Step 2 — Confirm SSH is running on mgmt01 (Linux target)

Before using key login, the Linux system must have SSH running and listening on port 22.

**Commands (mgmt01 – Ubuntu, 172.16.150.10)**
```bash
sudo systemctl status ssh --no-pager
```

**Expected:**
```
Active: active (running)
```

**If SSH is not running (fix):**
```bash
sudo systemctl enable ssh
sudo systemctl start ssh
sudo systemctl status ssh --no-pager
```

**Why this matters:**

If SSH is inactive, Windows cannot connect at all, even if the key is correct.

**Optional proof command:**
```bash
ss -lntp | grep :22
```

**Expected:**

shows SSH listening on port 22.

---

### Step 3 — Add Windows Public Key to mgmt01 authorized_keys

This is the key step: putting the Windows public key into the Linux user's `authorized_keys`.

**Commands (mgmt01 – Ubuntu)**

**Create .ssh folder and secure it:**
```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

**Open the authorized keys file:**
```bash
nano ~/.ssh/authorized_keys
```

**What I did:**

- Pasted the Windows public key line (from wks01) into this file as one single line
- Saved and exited nano

**Set correct file permissions:**
```bash
chmod 600 ~/.ssh/authorized_keys
```

**Restart SSH (safe step):**
```bash
sudo systemctl restart ssh
```

**Verification (mgmt01 – Ubuntu)**
```bash
ls -ld ~/.ssh
ls -l ~/.ssh/authorized_keys
tail -n 1 ~/.ssh/authorized_keys
```

**Expected:**

- `.ssh` is `drwx------` (700)
- `authorized_keys` is `-rw-------` (600)
- last line shows `ssh-ed25519 ...`

**Why permissions matter:**

SSH will ignore your key if `.ssh` or `authorized_keys` has loose permissions.

---

### Step 4 — Demonstrate Passwordless SSH Login from Windows

Now that the public key is installed on mgmt01, Windows should be able to login without a password prompt.

**Commands (wks01 – PowerShell)**
```powershell
ssh wu@172.16.150.10
```

**Expected:**

- first time only: it may ask to trust the host fingerprint (type `yes`)
- it should log in and show the Linux prompt without asking for a password

---

### Troubleshooting (if it still asks for a password)

**Check 1 – Wrong user:**
```powershell
ssh wu@172.16.150.10
```

**Check 2 – Permissions wrong (most common) on mgmt01:**
```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
sudo systemctl restart ssh
```

**Check 3 – Key pasted wrong on mgmt01:**
```bash
cat ~/.ssh/authorized_keys
```

**Expected:**

the key is one line starting with `ssh-ed25519`.

**Deliverable 3 complete once the PowerShell SSH login succeeds without a password.**

<img width="536" height="336" alt="image" src="https://github.com/user-attachments/assets/b85e2d09-bc63-4c01-9b5d-7579e06b0107" />


---
