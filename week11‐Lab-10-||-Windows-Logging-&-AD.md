# SEC-350 Lab 10 - Windows Logging and AD

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Lab Goal](#-lab-goal)
- [Systems and IP Addresses Used](#-systems-and-ip-addresses-used)
- [Part 1 — Verify the environment and prepare the firewall path](#-part-1--verify-the-environment-and-prepare-the-firewall-path)
- [Part 2 — Install Active Directory Domain Services on mgmt02](#-part-2--install-active-directory-domain-services-on-mgmt02)
- [Part 3 — Join wks01 to the new domain](#-part-3--join-wks01-to-the-new-domain)
- [Part 4 — Install Wazuh agents on wks01 and mgmt02](#-part-4--install-wazuh-agents-on-wks01-and-mgmt02)
- [Part 5 — Generate and identify the Wazuh security events](#-part-5--generate-and-identify-the-wazuh-security-events)
- [Deliverable 7 — What changed and what problems I fixed](#-deliverable-7--what-changed-and-what-problems-i-fixed)
- [Full command list by system](#-full-command-list-by-system)
- [Reflection](#-reflection)

---

## 🎯 Overview

In this lab, I turned mgmt02-wu into a new Windows domain controller, joined wks01-wu to the new domain, installed Wazuh agents on both Windows systems, and then generated several Windows security events so I could find them in Wazuh. The lab also required firewall changes between LAN and MGMT because wks01 lives on the LAN network while mgmt02 and Wazuh live on the MGMT network. The deliverables included a successful domain join, two active Wazuh agents, a successful workstation login event, a failed junk-user login event, a successful RDP login event, and a failed RDP login event.

This journal is written as both:

- a record of what I actually did
- a step by step guide another student could follow

---

## 🎯 Lab Goal

The goal of this lab was to:

- install Active Directory Domain Services on mgmt02
- create a new domain
- join wks01 to that domain
- install Wazuh agents on wks01 and mgmt02
- generate and identify Windows login events in Wazuh
- document the firewall and troubleshooting work required to make it all function

The lab sheet also warned that domain join would require opening many TCP and UDP ports between LAN and MGMT, and that MGMT does not enjoy the same internet connectivity as LAN, which mattered during the Wazuh agent installation.

---

## 🌐 Systems and IP Addresses Used

These are the systems and addresses I used during this lab.

- **wks01-wu** = `172.16.150.100/24`
- **wks01 default gateway** = `172.16.150.2`
- **fw-mgmt LAN IP** = `172.16.150.3`
- **fw-mgmt MGMT IP** = `172.16.200.2`
- **Wazuh** = `172.16.200.10`
- **mgmt02-wu** = `172.16.200.11/28`

These addresses matched the environment I had already built in earlier SEC-350 work, especially the practical and the RDP lab where fw-mgmt, Wazuh, and mgmt02 were already in place on the MGMT network.

### What I turned off first

The lab said to turn off these systems because they were not needed for this module:

- traveler
- nginx
- jump

I powered those off in Proxmox before starting the lab.

---

## 🔧 Part 1 — Verify the environment and prepare the firewall path

### Why this part mattered

Before installing AD, I needed to confirm the IP addresses of both Windows machines and make sure the firewall path between LAN and MGMT would support a domain join. The lab specifically said that domain join would require a large variety of TCP and UDP ports between those networks.

---

### Step 1.1 — Verify wks01 network settings

**Where I ran this:**  
On wks01 PowerShell
```powershell
hostname
ipconfig /all
```

**What I confirmed:**

- hostname was `wks01-wu`
- IP address was `172.16.150.100`
- subnet mask was `255.255.255.0`
- default gateway was `172.16.150.2`

At the start of the lab, wks01 was still using the old DNS server on the LAN side. That would need to change later before the domain join.

---

### Step 1.2 — Verify mgmt02 network settings

**Where I ran this:**  
On mgmt02 PowerShell
```powershell
hostname
whoami
ipconfig /all
```

**What I confirmed:**

- hostname was `mgmt02-wu`
- logged-in user was my local account
- IP address was `172.16.200.11`
- subnet mask was `255.255.255.240`
- default gateway was `172.16.200.2`

This was important because all later firewall rules and DNS changes depended on using the correct MGMT address for mgmt02.

---

### Step 1.3 — Build AD port-groups on fw-mgmt

**Where I ran this:**  
On fw-mgmt VyOS CLI

The lab suggested using a VyOS port-group because of how many ports are needed for domain join. That is the method I used.
```bash
configure

set firewall group port-group AD-TCP port '53'
set firewall group port-group AD-TCP port '88'
set firewall group port-group AD-TCP port '135'
set firewall group port-group AD-TCP port '139'
set firewall group port-group AD-TCP port '389'
set firewall group port-group AD-TCP port '445'
set firewall group port-group AD-TCP port '464'
set firewall group port-group AD-TCP port '3268'
set firewall group port-group AD-TCP port '3269'
set firewall group port-group AD-TCP port '9389'
set firewall group port-group AD-TCP port '49152-65535'

set firewall group port-group AD-UDP port '53'
set firewall group port-group AD-UDP port '88'
set firewall group port-group AD-UDP port '137'
set firewall group port-group AD-UDP port '138'
set firewall group port-group AD-UDP port '389'
set firewall group port-group AD-UDP port '464'
```

**Why these ports mattered:**

A domain join needs more than just DNS. It also uses Kerberos, LDAP, SMB, RPC Endpoint Mapper, dynamic RPC ports, and related services. Rather than trying random ports until the join worked, I built grouped rules for the common AD traffic path the lab warned about.

---

### Step 1.4 — Add the LAN to MGMT AD rules

**Where I ran this:**  
On fw-mgmt VyOS CLI
```bash
set firewall ipv4 name LAN-to-MGMT rule 60 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 60 protocol 'tcp_udp'
set firewall ipv4 name LAN-to-MGMT rule 60 source address '172.16.150.0/24'
set firewall ipv4 name LAN-to-MGMT rule 60 destination address '172.16.200.11'
set firewall ipv4 name LAN-to-MGMT rule 60 destination group port-group 'AD-TCP'
set firewall ipv4 name LAN-to-MGMT rule 60 description 'Allow AD TCP to mgmt02'

set firewall ipv4 name LAN-to-MGMT rule 61 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 61 protocol 'udp'
set firewall ipv4 name LAN-to-MGMT rule 61 source address '172.16.150.0/24'
set firewall ipv4 name LAN-to-MGMT rule 61 destination address '172.16.200.11'
set firewall ipv4 name LAN-to-MGMT rule 61 destination group port-group 'AD-UDP'
set firewall ipv4 name LAN-to-MGMT rule 61 description 'Allow AD UDP to mgmt02'

commit
save
exit
```

**Why I built the rules this way:**

- source was the full LAN subnet
- destination was specifically mgmt02
- I used grouped AD ports instead of many single rules

That kept the firewall cleaner and still allowed domain join traffic only to the system that needed it.

---

### Step 1.5 — Verify the firewall rules

**Where I ran this:**  
On fw-mgmt
```bash
show firewall ipv4 name LAN-to-MGMT
show firewall ipv4 name MGMT-to-LAN
```

**What I checked:**

- rule 60 and 61 existed
- MGMT-to-LAN already had the important established, related return rule
- the ruleset still ended with default drop

At first the counters for the AD rules were zero, which was normal because I had not generated the join traffic yet.

---

## 🖥️ Part 2 — Install Active Directory Domain Services on mgmt02

### Why this part mattered

The lab's first deliverable was to install AD DS on mgmt02 and join wks1 to the new domain.

---

### Step 2.1 — Install the AD DS role

**Where I did this:**  
On mgmt02 in Server Manager

**GUI path:**

- Server Manager
- Manage
- Add Roles and Features
- Role-based or feature-based installation
- select mgmt02-wu
- check Active Directory Domain Services
- click Add Features
- continue through the wizard
- click Install

At this point AD DS was installed, but the server was not a domain controller yet.

---

### Step 2.2 — Promote mgmt02 to a domain controller

**Where I did this:**  
On mgmt02 in Server Manager

**GUI path:**

- click the notification flag
- click Promote this server to a domain controller
- choose Add a new forest
- set the new root domain name to: `wu.local`

**Options I kept:**

- DNS Server checked
- Global Catalog checked
- I created and saved the DSRM password
- I accepted the DNS delegation warning and continued

I left the default database, logs, and SYSVOL paths unchanged.

Then I clicked Install and let the server reboot.

---

### Step 2.3 — Verify the new domain controller

**Where I ran this:**  
On mgmt02 PowerShell after reboot
```powershell
hostname
whoami
ipconfig /all
Get-Service DNS
Get-Service NTDS
```

**What I confirmed:**

- hostname was still `mgmt02-wu`
- the domain was now `wu.local`
- DNS service was running
- NTDS service was running
- DNS server on the domain controller showed `127.0.0.1`, which is normal for a DC

This confirmed that the promotion worked.

---

### Step 2.4 — Create the required domain users

**Where I did this:**  
On mgmt02 in Active Directory Users and Computers

I created:

- my regular domain user account
- my admin-style domain account: `wu-adm`

I then added `wu-adm` to Domain Admins so I could use it for:

- domain join
- Deliverable 1 login proof on wks01
- later RDP testing to mgmt02

---

## 🔗 Part 3 — Join wks01 to the new domain

### Why this part mattered

To join wks01 to the new domain, the workstation had to use mgmt02 as its DNS server, not the old LAN-side DNS setting. The lab's Deliverable 1 required proof that wks1 was logged in as a domain user-adm account and using the new domain.

---

### Step 3.1 — Change wks01 DNS to mgmt02

**Where I ran this:**  
On wks01 PowerShell as Administrator
```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 172.16.200.11
ipconfig /flushdns
ipconfig /all
```

**What I wanted to see:**

DNS server changed to `172.16.200.11`

This was the key client-side change that allowed the domain join to work. I did not change DHCP during this lab. Instead, I changed the DNS server manually on wks01.

---

### Step 3.2 — Test DNS resolution before joining

**Where I ran this:**  
On wks01 PowerShell as Administrator
```powershell
ping 172.16.200.11
nslookup wu.local
nslookup mgmt02-wu
```

**What happened:**

- `ping 172.16.200.11` failed
- `nslookup wu.local` worked
- `nslookup mgmt02-wu` worked

**Why that was still okay:**

The ping failure did not stop the domain join because the important part was that DNS resolution worked across the firewall. The failed ping just meant ICMP was not allowed or not being answered. Since nslookup worked against 172.16.200.11, I moved on.

---

### Step 3.3 — Join the workstation to the domain

**Where I did this:**  
On wks01

**Method used:**

I opened the computer name / domain join window with:
```powershell
sysdm.cpl
```

Then I:

- opened the Computer Name tab
- clicked Change
- selected Domain
- entered: `wu.local`

When prompted for credentials, I used:
wu.local\wu-adm

Then I rebooted wks01.

---

### Step 3.4 — Log in with the domain admin account

After reboot, I logged into wks01 using:
wu\wu-adm

Then I opened PowerShell and ran:
```powershell
whoami
ipconfig /all
```

**What I confirmed:**

- `whoami` showed `wu\wu-adm`
- primary DNS suffix was `wu.local`
- DNS server was `172.16.200.11`
- IP stayed on the LAN network as `172.16.150.100`

That satisfied Deliverable 1.

**Screenshot:**

<img width="572" height="471" alt="image" src="https://github.com/user-attachments/assets/a24a4100-1d38-46ea-b78e-631b76a93dc3" />

---

## 🔐 Part 4 — Install Wazuh agents on wks01 and mgmt02

### Why this part mattered

The lab required Wazuh agents on both Windows systems and warned that MGMT does not have the same internet connectivity as LAN. It also said to create a new agent and show both Windows agents registered in Wazuh.

---

### Step 4.1 — Create the new Wazuh agent for wks01

**Where I did this:**  
In the Wazuh web dashboard

**Wizard settings used:**

- Operating system: Windows
- Architecture: x86_64
- Wazuh server address: 172.16.200.10
- Group: default
- Agent name: wks01-wu

Then I copied the generated install command.

---

### Step 4.2 — Install the Wazuh agent on wks01

**Where I ran this:**  
On wks01 PowerShell

**First attempt:**

I tried the generated command, but I forgot to run PowerShell as Administrator.

That caused the install to fail silently at first. When I checked the service, I got:
```powershell
Get-Service WazuhSvc
```

and PowerShell reported that the service did not exist.

I then checked the MSI install log and found the real error:
Error 1925
not enough privileges to complete the install for all users

**Fix:**

I closed the normal PowerShell window and reopened PowerShell as Administrator.

Then I reran the install command.

A working MSI command format looked like this:
```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.11-1.msi -OutFile $env:tmp\wazuh-agent-4.3.11.msi
msiexec.exe /i $env:tmp\wazuh-agent-4.3.11.msi /q WAZUH_MANAGER='172.16.200.10' WAZUH_REGISTRATION_SERVER='172.16.200.10' WAZUH_AGENT_GROUP='default'
```

Then I verified the service:
```powershell
Start-Service WazuhSvc
Get-Service WazuhSvc
```

**Result:**

After rerunning the installer from an elevated shell, the Wazuh service appeared and the agent registered successfully.

---

### Step 4.3 — Create the new Wazuh agent for mgmt02

**Where I did this:**  
In the Wazuh web dashboard

**Wizard settings used:**

- Operating system: Windows
- Architecture: x86_64
- Wazuh server address: 172.16.200.10
- Group: default
- Agent name: mgmt02-wu

Then I copied the generated install command.

---

### Step 4.4 — Install the Wazuh agent on mgmt02

**Where I ran this:**  
On mgmt02 PowerShell as Administrator

I used the same Wazuh web wizard method and installer format as I used on wks01, but this time I ran it as Administrator from the start.
```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.11-1.msi -OutFile $env:tmp\wazuh-agent-4.3.11.msi
msiexec.exe /i $env:tmp\wazuh-agent-4.3.11.msi /q WAZUH_MANAGER='172.16.200.10' WAZUH_REGISTRATION_SERVER='172.16.200.10' WAZUH_AGENT_GROUP='default'
Start-Service WazuhSvc
Get-Service WazuhSvc
```

**Result:**

The agent installed successfully and appeared in Wazuh as active.

---

### Step 4.5 — Confirm both agents in Wazuh

**Where I checked this:**  
In the Wazuh dashboard

I refreshed the Agents page and confirmed that:

- wks01-wu
- mgmt02-wu

were both active.

That satisfied Deliverable 2.

**Screenshot:**

<img width="620" height="157" alt="image" src="https://github.com/user-attachments/assets/8ef31a50-8b11-43ec-9da6-161ed2500317" />

---

## 📊 Part 5 — Generate and identify the Wazuh security events

The lab required four event tests:

- successful login on wks01
- failed junk-user login on wks01
- successful RDP login from wks01 to mgmt02
- failed RDP login from wks01 to mgmt02

---

## ✅ Part 5A — Deliverable 3 — Successful regular domain user login on wks01

### Step 5A.1 — Log in with the regular domain user

**Where I did this:**  
On wks01

I signed out of the admin account and logged into the normal domain user account I created in Active Directory.

I let the desktop fully load so the event would be written and forwarded to Wazuh.

---

### Step 5A.2 — Find the successful login event in Wazuh

**Where I checked this:**  
In Wazuh under wks01-wu > Security events

I looked for a successful Windows login event around the time I logged in.

**What I searched for:**

- successful logon
- 4624
- the regular domain username

That satisfied Deliverable 3.

**Screenshot:**

<img width="623" height="242" alt="image" src="https://github.com/user-attachments/assets/4bdcd474-5005-4ff8-8afc-2b59cc69e0e9" />

---

## ❌ Part 5B — Deliverable 4 — Failed junk-user login on wks01

### Step 5B.1 — Attempt a fake login

**Where I did this:**  
On wks01 login screen

I signed out and attempted to log into a fake account:
[eviluser@wu.local](mailto:eviluser@wu.local)

using a bad password.

The login failed as expected.

---

### Step 5B.2 — Find the failed login event in Wazuh

**Where I checked this:**  
In Wazuh under wks01-wu > Security events

I looked for the failed login event and made sure it showed:
data.win.eventdata.targetUserName = eviluser

That is exactly what the lab asked me to find for Deliverable 4.

**Screenshot:**

<img width="726" height="669" alt="image" src="https://github.com/user-attachments/assets/6f35a375-3648-4e3b-b5c5-30f4d96689db" />

---

## 🖥️ Part 5C — Deliverable 5 — Successful RDP login from wks01 to mgmt02

### Step 5C.1 — Verify RDP on mgmt02

**Where I ran this:**  
On mgmt02 PowerShell
```powershell
Get-Service TermService
Test-NetConnection 127.0.0.1 -Port 3389
```

**What I confirmed:**

- TermService was running
- local test to port 3389 succeeded

I also verified in Server Manager > Local Server that Remote Desktop was enabled.

---

### Step 5C.2 — Initial RDP attempt failed from wks01

When I first tried to RDP from wks01 to mgmt02, I got the Windows message saying Remote Desktop could not connect.

To troubleshoot, I ran this on wks01:
```powershell
Test-NetConnection 172.16.200.11 -Port 3389
```

At first this returned:
TcpTestSucceeded : False

That told me the problem was not credentials. The network path itself was blocked.

---

### Step 5C.3 — Fix the RDP rule on fw-mgmt

The problem ended up being the fw-mgmt firewall rule for RDP.

**Where I ran this:**  
On fw-mgmt VyOS CLI
```bash
configure
delete firewall ipv4 name LAN-to-MGMT rule 50
set firewall ipv4 name LAN-to-MGMT rule 50 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 50 protocol 'tcp'
set firewall ipv4 name LAN-to-MGMT rule 50 source address '172.16.150.0/24'
set firewall ipv4 name LAN-to-MGMT rule 50 destination address '172.16.200.11'
set firewall ipv4 name LAN-to-MGMT rule 50 destination port '3389'
set firewall ipv4 name LAN-to-MGMT rule 50 description 'Allow LAN RDP to mgmt02'
commit
save
exit
```

Then I tested again from wks01:
```powershell
Test-NetConnection 172.16.200.11 -Port 3389
```

This time it returned:
TcpTestSucceeded : True

That proved the firewall fix worked.

---

### Step 5C.4 — Successful RDP login

After the firewall fix, I opened Remote Desktop Connection on wks01 and connected to:
172.16.200.11

using:
wu\wu-adm

with the correct password.

The RDP session opened successfully.

---

### Step 5C.5 — Find the successful RDP event in Wazuh

**Where I checked this:**  
In Wazuh under mgmt02-wu > Security events

At first I opened some wrong events that showed:

- source address 127.0.0.1
- logon type 3

Those were local or service-style events, not the real RDP event.

**What the correct event needed to show:**

- agent name = mgmt02-wu
- successful login
- Logon Type 10
- source from wks01 or 172.16.150.100
- target user = wu-adm

Once I found the real Logon Type 10 event, that satisfied Deliverable 5.

**Screenshot:**

<img width="938" height="115" alt="image" src="https://github.com/user-attachments/assets/90e47a1c-51cf-4548-8d75-97494fd8116d" />

<img width="937" height="520" alt="image" src="https://github.com/user-attachments/assets/9a02cbc5-579e-456c-9ccf-9c16281be549" />

---

## ❌ Part 5D — Deliverable 6 — Failed RDP login from wks01 to mgmt02

### Step 5D.1 — Attempt RDP with bad credentials

**Where I did this:**  
From wks01

I opened RDP to:
172.16.200.11

and used:
wu\wu-adm

but deliberately typed the wrong password.

The RDP login failed.

---

### Step 5D.2 — Find the failed RDP event in Wazuh

**Where I checked this:**  
In Wazuh under mgmt02-wu > Security events

For the correct failed event, I made sure it showed:

- logon failure
- source IP 172.16.150.100
- agent mgmt02-wu

This was important because the lab specifically said to prove that the failed login was remote and to include the source address or hostname.

**Screenshot:**

<img width="941" height="520" alt="image" src="https://github.com/user-attachments/assets/53caece9-8d11-431e-a705-95cd52d2b3b3" />

---

## 🔧 Deliverable 7 — What changed and what problems I fixed

### Firewall changes required for the domain join

The biggest change in this lab was on fw-mgmt. Since wks01 was on the LAN and mgmt02 was on the MGMT network, domain join traffic could not work until I allowed the required AD-related ports across LAN-to-MGMT.

---

### AD domain join firewall changes

I built two VyOS port-groups:

- AD-TCP
- AD-UDP

Then I allowed those grouped ports from:

- source `172.16.150.0/24`
- destination `172.16.200.11`

using rules 60 and 61.

That allowed DNS, Kerberos, LDAP, SMB, RPC, and related AD traffic to cross from the workstation network to the new domain controller.

---

### Client DNS change required for the domain join

I did not modify DHCP during this lab. Instead, I manually changed the DNS server on wks01 from the old LAN-side DNS value to:
172.16.200.11

using:
```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 172.16.200.11
```

That change allowed wks01 to resolve `wu.local` and find the new domain controller.

---

### Wazuh installer problem and fix

When I first tried to install the Wazuh agent on wks01, it failed because I forgot to open PowerShell as Administrator.

**Symptom:**

- `Get-Service WazuhSvc` showed the service did not exist
- the Wazuh install folder was missing
- the installer log showed Error 1925, which meant insufficient privileges

**Fix:**

I reopened PowerShell as Administrator and reran the MSI install command. After that, the Wazuh agent installed correctly and registered with the Wazuh manager.

---

### RDP path problem and fix

When I first tried to RDP from wks01 to mgmt02, it failed even though:

- Remote Desktop was enabled on mgmt02
- TermService was running
- local test to 127.0.0.1:3389 succeeded

**Symptom:**

On wks01:
```powershell
Test-NetConnection 172.16.200.11 -Port 3389
```

returned:
TcpTestSucceeded : False

**Root cause:**

The fw-mgmt LAN-to-MGMT RDP rule was missing or wrong.

**Fix:**

I rebuilt rule 50 on fw-mgmt to allow:

- source `172.16.150.0/24`
- destination `172.16.200.11`
- TCP port 3389

After that:
```powershell
Test-NetConnection 172.16.200.11 -Port 3389
```

returned:
TcpTestSucceeded : True

and RDP worked.

---

## 📝 Full command list by system

### On wks01 PowerShell
```powershell
hostname
ipconfig /all
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 172.16.200.11
ipconfig /flushdns
ipconfig /all
ping 172.16.200.11
nslookup wu.local
nslookup mgmt02-wu
sysdm.cpl
whoami
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.11-1.msi -OutFile $env:tmp\wazuh-agent-4.3.11.msi
msiexec.exe /i $env:tmp\wazuh-agent-4.3.11.msi /q WAZUH_MANAGER='172.16.200.10' WAZUH_REGISTRATION_SERVER='172.16.200.10' WAZUH_AGENT_GROUP='default'
Start-Service WazuhSvc
Get-Service WazuhSvc
Test-NetConnection 172.16.200.11 -Port 3389
```

---

### On mgmt02 PowerShell
```powershell
hostname
whoami
ipconfig /all
Get-Service DNS
Get-Service NTDS
Get-Service WazuhSvc
Start-Service WazuhSvc
Get-Service TermService
Test-NetConnection 127.0.0.1 -Port 3389
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.11-1.msi -OutFile $env:tmp\wazuh-agent-4.3.11.msi
msiexec.exe /i $env:tmp\wazuh-agent-4.3.11.msi /q WAZUH_MANAGER='172.16.200.10' WAZUH_REGISTRATION_SERVER='172.16.200.10' WAZUH_AGENT_GROUP='default'
Start-Service WazuhSvc
Get-Service WazuhSvc
```

---

### On fw-mgmt VyOS
```bash
show firewall ipv4 name LAN-to-MGMT
show firewall ipv4 name MGMT-to-LAN

configure

set firewall group port-group AD-TCP port '53'
set firewall group port-group AD-TCP port '88'
set firewall group port-group AD-TCP port '135'
set firewall group port-group AD-TCP port '139'
set firewall group port-group AD-TCP port '389'
set firewall group port-group AD-TCP port '445'
set firewall group port-group AD-TCP port '464'
set firewall group port-group AD-TCP port '3268'
set firewall group port-group AD-TCP port '3269'
set firewall group port-group AD-TCP port '9389'
set firewall group port-group AD-TCP port '49152-65535'

set firewall group port-group AD-UDP port '53'
set firewall group port-group AD-UDP port '88'
set firewall group port-group AD-UDP port '137'
set firewall group port-group AD-UDP port '138'
set firewall group port-group AD-UDP port '389'
set firewall group port-group AD-UDP port '464'

set firewall ipv4 name LAN-to-MGMT rule 60 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 60 protocol 'tcp_udp'
set firewall ipv4 name LAN-to-MGMT rule 60 source address '172.16.150.0/24'
set firewall ipv4 name LAN-to-MGMT rule 60 destination address '172.16.200.11'
set firewall ipv4 name LAN-to-MGMT rule 60 destination group port-group 'AD-TCP'
set firewall ipv4 name LAN-to-MGMT rule 60 description 'Allow AD TCP to mgmt02'

set firewall ipv4 name LAN-to-MGMT rule 61 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 61 protocol 'udp'
set firewall ipv4 name LAN-to-MGMT rule 61 source address '172.16.150.0/24'
set firewall ipv4 name LAN-to-MGMT rule 61 destination address '172.16.200.11'
set firewall ipv4 name LAN-to-MGMT rule 61 destination group port-group 'AD-UDP'
set firewall ipv4 name LAN-to-MGMT rule 61 description 'Allow AD UDP to mgmt02'

delete firewall ipv4 name LAN-to-MGMT rule 50
set firewall ipv4 name LAN-to-MGMT rule 50 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 50 protocol 'tcp'
set firewall ipv4 name LAN-to-MGMT rule 50 source address '172.16.150.0/24'
set firewall ipv4 name LAN-to-MGMT rule 50 destination address '172.16.200.11'
set firewall ipv4 name LAN-to-MGMT rule 50 destination port '3389'
set firewall ipv4 name LAN-to-MGMT rule 50 description 'Allow LAN RDP to mgmt02'

commit
save
exit
```

---

## 💡 Reflection

This lab was a good example of why Windows identity services, DNS, host configuration, and firewalls all have to agree with each other for the environment to work. The domain join did not just depend on installing AD DS. It also depended on the workstation using the correct DNS server and having the right traffic path through fw-mgmt. The Wazuh part was similar. The installation itself was simple once I noticed my first attempt failed only because I forgot to open PowerShell as Administrator. The RDP test reinforced the same idea. Even when the service was running on mgmt02, the connection still failed until I fixed the firewall path on fw-mgmt. The biggest lesson from this lab was that when something does not work, the fastest way to solve it is to verify the path step by step instead of guessing.

---