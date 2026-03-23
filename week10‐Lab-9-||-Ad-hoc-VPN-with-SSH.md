# SEC-350 Lab 9 - Ad Hoc VPN with SSH
---

## 📋 Table of Contents

- [Objective](#-objective)
- [Systems and IP Addresses Used](#-systems-and-ip-addresses-used)
- [Part 1 — Verify edge01 NAT, Route, and Firewall](#-part-1--verify-edge01-nat-route-and-firewall)
- [Part 2 — Verify MGMT02 Name, User, and IP Address](#-part-2--verify-mgmt02-name-user-and-ip-address)
- [Part 3 — Enable Remote Desktop on MGMT02](#-part-3--enable-remote-desktop-on-mgmt02)
- [Part 4 — Add the New RDP Rule on edge01](#-part-4--add-the-new-rdp-rule-on-edge01)
- [Part 5 — Add the New RDP Rule on FW-MGMT](#-part-5--add-the-new-rdp-rule-on-fw-mgmt)
- [Part 6 — Test RDP Reachability from Jump to MGMT02](#-part-6--test-rdp-reachability-from-jump-to-mgmt02)
- [Part 7 — Create the SSH Tunnel from Traveler](#-part-7--create-the-ssh-tunnel-from-traveler)
- [Part 8 — Verify the Local Forwarded Port on Traveler](#-part-8--verify-the-local-forwarded-port-on-traveler)
- [Part 9 — Start RDP Through the SSH Tunnel](#-part-9--start-rdp-through-the-ssh-tunnel)
- [Part 10 — Handle the Password Expired Error](#-part-10--handle-the-password-expired-error)
- [Part 11 — Reconnect by RDP and Accept the Certificate Warning](#-part-11--reconnect-by-rdp-and-accept-the-certificate-warning)
- [Part 12 — Verify the Successful Remote Session](#-part-12--verify-the-successful-remote-session)
- [Full Command List by System](#-full-command-list-by-system)
- [Deliverable 1 Recording Flow](#-deliverable-1-recording-flow)
- [Reflection](#-reflection)

---

## 🎯 Objective

In this lab, I used **SSH local port forwarding** to create an ad hoc VPN-style path from my **Traveler** system on the WAN to **mgmt02** on the MGMT network. The SSH connection first landed on the WAN IP of **edge01**, which was already configured to forward TCP 22 to the **Jump** box in the DMZ. From there, I used the SSH tunnel to carry an **RDP** connection to **mgmt02** on port **3389**.

The final goal was to prove that I could:

- connect from **Traveler** to **Jump** over SSH
- forward a local port on Traveler through that SSH tunnel
- use that local forwarded port for **RDP**
- successfully log into **mgmt02**

---

## 🌐 Systems and IP Addresses Used

These are the systems and addresses I used during the lab.

- **Traveler**: `10.0.17.17/24`
- **Gateway/DNS on WAN**: `10.0.17.2`
- **edge01 WAN IP**: `10.0.17.117/24`
- **edge01 DMZ IP**: `172.16.50.2/29`
- **edge01 LAN IP**: `172.16.150.2/24`
- **Jump**: `172.16.50.4/29`
- **MGMT01**: `172.16.150.10/24`
- **FW-MGMT LAN IP**: `172.16.150.3/24`
- **FW-MGMT MGMT IP**: `172.16.200.2/28`
- **WAZUH**: `172.16.200.10/28`
- **MGMT02**: `172.16.200.11/28`

---

## 🔧 Part 1 — Verify edge01 NAT, Route, and Firewall

### Where I ran this

I ran these commands from the **MGMT01 terminal** after SSHing into **edge01**.

### Step 1.1 — SSH into edge01 from MGMT01
```bash
ssh wu@172.16.150.2
```

This connected me to edge01 from the LAN side so I could inspect the NAT rules, routing table, and firewall rules before making any changes.

---

### Step 1.2 — Check the destination NAT rules on edge01
```bash
show nat destination rules
```

I used this command to verify that the existing WAN port forwarding rules were still in place.

**What I was looking for**

I expected to see:

- DNAT Rule 10 forwarding WAN TCP 80 to 172.16.50.3:80
- DNAT Rule 20 forwarding WAN TCP 22 to 172.16.50.4:22

That was important because my SSH tunnel later depended on WAN TCP 22 reaching the Jump box.

---

### Step 1.3 — Check the route to the MGMT network
```bash
show ip route 172.16.200.0/28
```

I used this to confirm that edge01 already knew how to reach the MGMT subnet.

**What I was looking for**

I expected to see a route for 172.16.200.0/28 pointing toward FW-MGMT at 172.16.150.3.

That told me edge01 could pass traffic toward the MGMT network once the correct firewall rules were added.

---

### Step 1.4 — Check the current firewall rules on edge01
```bash
show firewall
```

This displayed the existing firewall rulesets, including:

- DMZ-to-LAN
- DMZ-to-WAN
- LAN-to-DMZ
- LAN-to-WAN

This gave me a baseline before I added the new RDP rule for Jump to mgmt02.

**Helpful note**

I also tried:
```bash
show firewall zone
```

but on this VyOS version that command returned `Invalid command`. The correct and useful command here was just:
```bash
show firewall
```

**Screenshot**

<img width="895" height="631" alt="image" src="https://github.com/user-attachments/assets/adb19dfb-246c-4f45-a257-3f1bd4887f19" />
<img width="851" height="469" alt="image" src="https://github.com/user-attachments/assets/7983f87a-1452-4fdf-8000-6e6a70e8881d" />

---

## 🖥️ Part 2 — Verify MGMT02 Name, User, and IP Address

### Where I ran this

I ran these commands in PowerShell on the MGMT02 console through Proxmox.

### Step 2.1 — Open the MGMT02 console

I opened the Proxmox console for mgmt02-wu and logged in.

---

### Step 2.2 — Verify hostname, logged-in user, and IP address
```powershell
hostname
whoami
ipconfig
```

**What I confirmed**

- hostname: `mgmt02-wu`
- logged-in user: `mgmt02-wu\wu`
- IP address: `172.16.200.11`
- default gateway: `172.16.200.2`

This was important because I needed the exact IP of mgmt02 before creating firewall rules and the SSH tunnel.

**Screenshot**

<img width="403" height="244" alt="image" src="https://github.com/user-attachments/assets/258a844b-a130-4783-a73a-57c12e0f36e6" />

---

## 🪟 Part 3 — Enable Remote Desktop on MGMT02

### Where I did this

I enabled Remote Desktop from the MGMT02 console using the Windows GUI, then verified it in PowerShell on MGMT02.

### Step 3.1 — Enable Remote Desktop from Server Manager

On mgmt02, I opened:

- **Server Manager**
- **Local Server**

Then I clicked the Remote Desktop setting and changed it from:
```
Don't allow remote connections to this computer
```

to:
```
Allow remote connections to this computer
```

I kept the **Allow connections only from computers running Remote Desktop with Network Level Authentication** option checked.

This matched the lab screenshot better than using only PowerShell, so it was the method I used.

---

### Step 3.2 — Verify the Remote Desktop service
```powershell
Get-Service TermService
```

This checked the status of the Remote Desktop Services service.

**What I expected**

I needed to see that `TermService` was `Running`.

---

### Step 3.3 — Verify that port 3389 was listening locally
```powershell
Test-NetConnection 127.0.0.1 -Port 3389
```

This tested local RDP connectivity on mgmt02.

**What I expected**

I needed to see:
```
TcpTestSucceeded : True
```

That proved that Remote Desktop was enabled and listening on port 3389.

**Screenshot**

<img width="496" height="487" alt="image" src="https://github.com/user-attachments/assets/6487ba7d-1bcd-4468-925e-4851412963c2" />

---

## 🔥 Part 4 — Add the New RDP Rule on edge01

### Where I ran this

I ran these commands on edge01, connected from the MGMT01 terminal over SSH.

### Why this step was needed

The Jump box is in the DMZ, while mgmt02 is in the MGMT network. The traffic first had to pass through edge01, so I needed to allow the Jump box to initiate an RDP connection toward mgmt02.

### Step 4.1 — Enter configuration mode on edge01
```bash
configure
```

---

### Step 4.2 — Add the DMZ-to-LAN RDP rule
```bash
set firewall ipv4 name DMZ-to-LAN rule 40 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 40 protocol 'tcp'
set firewall ipv4 name DMZ-to-LAN rule 40 source address '172.16.50.4'
set firewall ipv4 name DMZ-to-LAN rule 40 destination address '172.16.200.11'
set firewall ipv4 name DMZ-to-LAN rule 40 destination port '3389'
set firewall ipv4 name DMZ-to-LAN rule 40 description 'Allow jump to mgmt02 RDP'
commit
save
exit
```

**What this rule does**

This rule allows:

- source: Jump `172.16.50.4`
- destination: MGMT02 `172.16.200.11`
- protocol: TCP
- port: 3389

---

### Step 4.3 — Verify the new rule
```bash
show firewall ipv4 name DMZ-to-LAN
```

I used this to confirm that rule 40 existed and had the correct source, destination, and destination port.

**Screenshot**

<img width="930" height="228" alt="image" src="https://github.com/user-attachments/assets/cd15f856-065c-42fe-9e61-e74710b009a5" />

---

## 🔥 Part 5 — Add the New RDP Rule on FW-MGMT

### Where I ran this

I ran these commands on FW-MGMT from the FW-MGMT terminal or console.

### Why this step was needed

After the traffic passed edge01, it still had to cross FW-MGMT to get from the LAN side into the MGMT network. That meant I needed an allow rule in LAN-to-MGMT.

### Step 5.1 — View the current firewall rules on FW-MGMT
```bash
show firewall
```

This showed the existing rulesets on FW-MGMT, including:

- LAN-to-MGMT
- MGMT-to-LAN

---

### Step 5.2 — Confirm the return traffic rule already existed
```bash
show firewall ipv4 name MGMT-to-LAN
```

I checked this to make sure there was already an established, related allow rule for return traffic.

**What I found**

MGMT-to-LAN rule 1 already allowed established, related traffic back out, so I did not need to create a new return rule.

---

### Step 5.3 — Enter configuration mode
```bash
configure
```

---

### Step 5.4 — Add the LAN-to-MGMT RDP rule

I noticed that rule 40 was already being used for older Wazuh-related traffic to 172.16.200.10, so I used rule 50 for the new RDP rule.
```bash
set firewall ipv4 name LAN-to-MGMT rule 50 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 50 protocol 'tcp'
set firewall ipv4 name LAN-to-MGMT rule 50 source address '172.16.50.4'
set firewall ipv4 name LAN-to-MGMT rule 50 destination address '172.16.200.11'
set firewall ipv4 name LAN-to-MGMT rule 50 destination port '3389'
set firewall ipv4 name LAN-to-MGMT rule 50 description 'Allow jump to mgmt02 RDP'
commit
save
exit
```

---

### Step 5.5 — Verify the new FW-MGMT rule
```bash
show firewall ipv4 name LAN-to-MGMT
show firewall ipv4 name MGMT-to-LAN
```

**What I confirmed**

- LAN-to-MGMT rule 50 allowed TCP 3389 from Jump to mgmt02
- MGMT-to-LAN rule 1 already handled return traffic

That meant the path was now open end-to-end.

**Screenshot**

<img width="979" height="309" alt="image" src="https://github.com/user-attachments/assets/75a6adc8-0bda-4dca-8f00-ada1d001733b" />

---

## ✅ Part 6 — Test RDP Reachability from Jump to MGMT02

### Where I ran this

I ran this command on the Jump terminal.

### Why this step was needed

Before creating the SSH tunnel, I wanted to prove that Jump could already reach mgmt02 on TCP 3389. If this test failed, the tunnel would not work later.

### Step 6.1 — Test TCP 3389 from Jump
```bash
nc -vz 172.16.200.11 3389
```

**What I expected**

I needed to see a successful connection message.

**What it proved**

A successful result proved that:

- mgmt02 was listening on 3389
- edge01 allowed the DMZ-to-LAN part of the path
- FW-MGMT allowed the LAN-to-MGMT part of the path

This was one of the most helpful checks in the lab.

**Screenshot**

<img width="555" height="35" alt="image" src="https://github.com/user-attachments/assets/d901e4ef-fd4b-44e9-b39d-bdcd7aa5e9b1" />

---

## 🔐 Part 7 — Create the SSH Tunnel from Traveler

### Where I ran this

I ran this command in **Traveler PowerShell Window 1**.

**Important note**

This command must be run on Traveler, not on Jump and not on MGMT01.

The reason is that the tunnel creates a local forwarded port on Traveler, and that is the same machine that will run the Remote Desktop client.

### Step 7.1 — Confirm SSH connectivity to the correct WAN IP
```powershell
Test-NetConnection 10.0.17.117 -Port 22
```

**What I expected**

I needed to see:
```
TcpTestSucceeded : True
```

This confirmed that the correct assigned WAN IP was:
```
10.0.17.117
```

---

### Step 7.2 — Start the SSH local port forward
```powershell
ssh -N -L 3390:172.16.200.11:3389 wu@10.0.17.117
```

**What each part means**

- `ssh` starts the SSH session
- `-N` means do not open a remote shell
- `-L` means local port forwarding
- `3390:172.16.200.11:3389` means local port 3390 on Traveler forwards to 172.16.200.11:3389
- `wu@10.0.17.117` tells SSH to connect to the WAN IP as user wu

**What happened after I typed the password**

After I entered the password, the window looked like it was doing nothing. That was normal.

In this case, the blank-looking window meant the tunnel was active and waiting.

I had to leave that window open.

**Screenshot**

<img width="526" height="249" alt="image" src="https://github.com/user-attachments/assets/ffb4f112-47d1-4b23-808a-0885d0c052ab" />

---

## 🔍 Part 8 — Verify the Local Forwarded Port on Traveler

### Where I ran this

I ran this command in **Traveler PowerShell Window 2**.

**Important note**

This command must be run in a second PowerShell window on Traveler while the SSH tunnel is still open in Window 1.

### Step 8.1 — Test the local forwarded port
```powershell
Test-NetConnection 127.0.0.1 -Port 3390
```

**What this checks**

This checks whether Traveler localhost port 3390 is open.

**What I expected**

I needed to see:
```
TcpTestSucceeded : True
```

That proved the SSH tunnel was active and listening locally on Traveler.

**Screenshot**

<img width="470" height="196" alt="image" src="https://github.com/user-attachments/assets/b47e7a10-0e2c-44aa-a8f3-fc78699eb149" />

---

## 🖥️ Part 9 — Start RDP Through the SSH Tunnel

### Where I ran this

I ran this command in **Traveler PowerShell Window 2**, the same window I used for Test-NetConnection.

### Step 9.1 — Start the Remote Desktop client
```powershell
mstsc /v:127.0.0.1:3390
```

**What this command does**

- `mstsc` starts the Microsoft Remote Desktop client
- `/v:` tells it what host and port to connect to
- `127.0.0.1:3390` tells it to connect to Traveler localhost port 3390

That may look strange at first, but it is correct because localhost port 3390 on Traveler is being forwarded through SSH to mgmt02 port 3389.

**Login format I used**

When the credential prompt appeared, I used:
```
mgmt02-wu\wu
```

That told Windows to log in with the local wu account on mgmt02.

**Screenshot**

<img width="566" height="394" alt="image" src="https://github.com/user-attachments/assets/0719be3a-c26f-4152-a625-426a3dc200de" />

---

## ⚠️ Part 10 — Handle the Password Expired Error

### Where I saw this

I saw this message in the RDP window on Traveler after I entered the credentials.

**What the error said**

The RDP session returned:
```
This user account's password has expired
```

**Why this was still good news**

Even though it was an error, it proved that:

- the SSH tunnel worked
- the RDP connection reached mgmt02
- authentication was reaching the target system

So the network path was working. The only issue left was the local user password.

### Step 10.1 — Reset the local password on MGMT02

**Where I ran this**

I ran this command in PowerShell on the MGMT02 console.
```powershell
net user wu yourpassword
```

**Result**

The command completed successfully.

That reset the password so I could use it for RDP.

**Screenshot**

Insert screenshot here showing:

<img width="585" height="154" alt="image" src="https://github.com/user-attachments/assets/1f580cf6-8eed-40a9-a457-604623a47000" />

---

## 🔄 Part 11 — Reconnect by RDP and Accept the Certificate Warning

### Where I ran this

I ran the reconnect command in **Traveler PowerShell Window 2**.

### Step 11.1 — Start RDP again
```powershell
mstsc /v:127.0.0.1:3390
```

I entered the username again:
```
mgmt02-wu\wu
```

and then used the new password:
```
yourpassword
```

---

### Step 11.2 — Accept the RDP certificate warning

When the certificate warning appeared, it said the certificate was not from a trusted certifying authority.

That warning was expected in this lab environment, so I accepted it and continued.

**Screenshot**

Insert screenshot here showing:

<img width="472" height="507" alt="image" src="https://github.com/user-attachments/assets/0b1a9c19-5b7f-42e1-9b0c-866f7b57edec" />

---

## ✅ Part 12 — Verify the Successful Remote Session

### Where I ran this

I ran these commands inside the RDP session on MGMT02 after the login succeeded.

### Step 12.1 — Verify the system I reached
```powershell
hostname
whoami
ipconfig
```

**What I confirmed**

- hostname: `mgmt02-wu`
- logged-in user: `mgmt02-wu\wu`
- IP address: `172.16.200.11`

This proved that the RDP session really landed on mgmt02 and that the whole SSH tunnel path worked correctly.

**Screenshot**

<img width="1020" height="405" alt="image" src="https://github.com/user-attachments/assets/83bac773-c8c3-4844-be60-89fc340ec6c2" />

---

## 📝 Full Command List by System

### MGMT01 terminal

Used to SSH into edge01.
```bash
ssh wu@172.16.150.2
```

---

### edge01 terminal

Run after SSHing in from MGMT01.
```bash
show nat destination rules
show ip route 172.16.200.0/28
show firewall
show firewall ipv4 name DMZ-to-LAN

configure
set firewall ipv4 name DMZ-to-LAN rule 40 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 40 protocol 'tcp'
set firewall ipv4 name DMZ-to-LAN rule 40 source address '172.16.50.4'
set firewall ipv4 name DMZ-to-LAN rule 40 destination address '172.16.200.11'
set firewall ipv4 name DMZ-to-LAN rule 40 destination port '3389'
set firewall ipv4 name DMZ-to-LAN rule 40 description 'Allow jump to mgmt02 RDP'
commit
save
exit
```

---

### FW-MGMT terminal

Run from the FW-MGMT console or terminal.
```bash
show firewall
show firewall ipv4 name LAN-to-MGMT
show firewall ipv4 name MGMT-to-LAN

configure
set firewall ipv4 name LAN-to-MGMT rule 50 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 50 protocol 'tcp'
set firewall ipv4 name LAN-to-MGMT rule 50 source address '172.16.50.4'
set firewall ipv4 name LAN-to-MGMT rule 50 destination address '172.16.200.11'
set firewall ipv4 name LAN-to-MGMT rule 50 destination port '3389'
set firewall ipv4 name LAN-to-MGMT rule 50 description 'Allow jump to mgmt02 RDP'
commit
save
exit
```

---

### Jump terminal or console
```bash
nc -vz 172.16.200.11 3389
```

---

### MGMT02 console PowerShell
```powershell
hostname
whoami
ipconfig
Get-Service TermService
Test-NetConnection 127.0.0.1 -Port 3389
net user wu yourpassword
```

---

### Traveler PowerShell Window 1
```powershell
ssh -N -L 3390:172.16.200.11:3389 wu@10.0.17.117
```

---

### Traveler PowerShell Window 2
```powershell
Test-NetConnection 10.0.17.117 -Port 22
Test-NetConnection 127.0.0.1 -Port 3390
mstsc /v:127.0.0.1:3390
```

---

### Inside the RDP session on MGMT02
```powershell
hostname
whoami
ipconfig
```

---

## 🎥 Deliverable 1 Recording Flow

For the video deliverable, the cleanest flow was this:

**Traveler PowerShell Window 1**

Show the tunnel command running:
```powershell
ssh -N -L 3390:172.16.200.11:3389 wu@10.0.17.117
```

**Traveler PowerShell Window 2**

Show the local forwarded port test and then start RDP:
```powershell
Test-NetConnection 127.0.0.1 -Port 3390
mstsc /v:127.0.0.1:3390
```

**Inside the RDP session**

Show:
```powershell
hostname
whoami
ipconfig
```

That clearly proved both parts of the deliverable:

- the SSH tunnel command
- the successful RDP connection

---

## 💡 Reflection

This lab helped me understand how SSH local port forwarding can be used to reach an internal Windows system without exposing RDP directly to the WAN. The most important lesson was to verify the path one step at a time instead of guessing. Checking the firewall rules, testing TCP 3389 from Jump, and verifying the correct WAN IP all made the final tunnel step much easier to troubleshoot. I also learned that when `ssh -N -L ...` appears to do nothing after the password is entered, that usually means the tunnel is working and waiting in the background. The expired password error was also useful because it showed that the tunnel and RDP path were already correct, and that the only remaining problem was the local account on mgmt02.

---