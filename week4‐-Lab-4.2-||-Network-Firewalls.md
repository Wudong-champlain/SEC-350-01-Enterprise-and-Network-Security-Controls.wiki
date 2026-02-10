# SEC-350 Lab 4.2 - Network Firewalls (VyOS Zones, Logging, Wazuh Traffic)

> **Student:** Wu Dong  
> **Date:** 2026-02-09 to 2026-02-10 (work session)  
> **Lab Goal:** Build and validate zone-based firewalls using VyOS, with default drop + logging, then prove traffic decisions using packet counters and log evidence. Connect Wazuh across segments and prove events/logs appear in Wazuh after generating traffic.

---

## 📋 Table of Contents

- [Network & Hosts Used](#-network--hosts-used)
- [Tools & Commands Used](#-tools--commands-used)
- [Lab Build Steps](#-lab-build-steps)
- [Deliverables Checklist](#-deliverables-checklist)
- [Problems Encountered and Solutions](#-problems-encountered-and-solutions)
- [Final Reflection](#-final-reflection)

---

## 🌐 Network & Hosts Used

### fw01 (VyOS) interfaces

From `show interfaces`:
- **eth0** = WAN `10.0.17.117/24`
- **eth1** = DMZ `172.16.50.2/29`
- **eth2** = LAN `172.16.150.2/24`

### fw-mgmt (VyOS) key IPs

Confirmed by ping results:
- **LAN-side reachable from fw01:** `172.16.150.3`
- **MGMT network includes Wazuh server:** `172.16.200.10`

### web01 (Rocky Linux)

- **DMZ host IP:** `172.16.50.3`
- Runs Apache (HTTP test page) and sshd

### mgmt01 (LAN host)

Confirmed IP + gateway via screenshot:
- **IP:** `172.16.150.50`
- **Gateway:** `172.16.150.2`
- Used for connectivity tests to DMZ + Internet
- Also used for SSH tests (Deliverable 12)

### Wazuh server

- **Wazuh dashboard/server IP:** `172.16.200.10`
- **Important note:** must access dashboard via HTTPS
  - ✅ `https://172.16.200.10` (HTTP refused)

---

## 🛠️ Tools & Commands Used

### VyOS
```bash
configure, commit, save, exit
show firewall zone
show firewall ipv4 name <RULESET>
show interfaces
show ip route <IP or prefix>
show configuration commands | match "<pattern>"
```

**Log review:**
```bash
ls -l /var/log/messages*
cat /var/log/messages* | grep "<term>" | head -n 1
```

### Linux (web01)
```bash
ip route
systemctl status sshd
ss -lntp | grep :22
```

**Wazuh agent:**
```bash
systemctl restart wazuh-agent
```

**Connectivity/port checks without nc:**
```bash
timeout 3 bash -c 'cat < /dev/null > /dev/tcp/<ip>/<port>' && echo open || echo blocked
```

### Windows / PowerShell (mgmt01)
```powershell
ipconfig
route print
wget http://172.16.50.3  # PowerShell alias
ping <ip>
```

**Note:** Windows CMD cannot use `/dev/tcp` bash trick

---

## 🔧 Lab Build Steps

### Step A — Confirm baseline connectivity + correct URLs

#### A1) Web access test

From LAN (mgmt01), web01 HTTP should respond:
```powershell
wget http://172.16.50.3
```

**Expected:** HTTP 200 OK and content like "web01 - firewall lab working".

#### A2) Wazuh dashboard must be HTTPS

**Problem observed:** browsing to `http://172.16.200.10` failed/refused.

**Fix:** use HTTPS:

✅ `https://172.16.200.10`

---

### Step B — Configure fw01 Zone Firewall Bindings (and fix binding mistakes)

We used zone-based bindings on fw01 so traffic entering a zone from another zone hits the correct ruleset.

#### B1) Apply zone bindings (fw01)

**Commands used:**
```bash
configure
set firewall zone WAN from DMZ firewall name DMZ-to-WAN
set firewall zone DMZ from WAN firewall name WAN-to-DMZ
commit
save
exit
```

**Problem: spelling error breaks commit**

We accidentally used the wrong ruleset name and commit failed with:
```
Firewall name "WAN-toDMZ" does not exist
```

**Fix:** re-run with correct name:
```bash
configure
set firewall zone DMZ from WAN firewall name WAN-to-DMZ
commit
save
exit
```

✅ **Lesson learned:** If commit fails saying "does not exist," it's almost always a typo in the ruleset name.

---

### Step C — Log verification (messages vs messages.1)

**Problem:** `tail -f /var/log/messages | grep ...` showed nothing

On VyOS, the active file sometimes isn't `/var/log/messages`; logs can be in rotated files like `messages.1`.

**What worked reliably (teacher-style):**
```bash
cat /var/log/messages* | grep "DMZ-to-LAN" | head -n 1
```

**When /var/log/messages was missing:**
```bash
ls -l /var/log/messages*
```

✅ **Lesson learned:** use `messages*` when in doubt.

---

### Step D — DMZ-to-LAN drop/log evidence (why counters were 0 at first)

#### D1) Check counters
```bash
show firewall ipv4 name DMZ-to-LAN
```

At first, Packets stayed 0.

**Root cause:** We were not generating traffic in a way that actually hit the ruleset (and earlier we also had binding-direction confusion in similar steps). We needed traffic that truly tries to go DMZ → LAN.

#### D2) Generate traffic from DMZ host to LAN host

From web01 (DMZ `172.16.50.3`), attempt connections to LAN host `172.16.150.10` (example):
```bash
ping -c 1 172.16.150.10
ssh -o ConnectTimeout=3 wu@172.16.150.10
```

After generating real traffic, counters increased:
```bash
show firewall ipv4 name DMZ-to-LAN
```

We eventually saw non-zero packets (example shown: 12 packets, later 171 packets).

#### D3) Grab one log line for evidence

**Working command:**
```bash
cat /var/log/messages* | grep "DMZ-to-LAN" | head -n 1
```

---

### Step E — Step 7 / Deliverable 4: Allowing established traffic back (LAN-to-DMZ)

This lab step's intent: allow ESTABLISHED/RELATED return traffic back to DMZ once a connection is initiated.

#### E1) Add established/related rule (LAN-to-DMZ rule 1)

**Commands used:**
```bash
configure
set firewall ipv4 name LAN-to-DMZ rule 1 state established
set firewall ipv4 name LAN-to-DMZ rule 1 state related
set firewall ipv4 name LAN-to-DMZ rule 1 description "Allow established/related back to DMZ"
commit
save
exit
```

**Confusion we hit (SPT values):**

We initially mixed up SPT values from other steps.

The correct approach was not "guessing ports," but generating real traffic and then searching logs for patterns that match what we sent.

#### E2) Generate traffic so rule 1 actually gets packets

From LAN host (mgmt01) to DMZ web01:

**HTTP test (this makes return traffic that becomes established):**
```powershell
wget http://172.16.50.3
```

Then check counters again:
```bash
show firewall ipv4 name LAN-to-DMZ
```

Eventually, rule 1 showed packets (example: rule 1 = 15 packets).

#### E3) Log evidence (example using grep SPT=80)

Because HTTP traffic was easiest to generate, logs showed:
```bash
cat /var/log/messages* | grep "SPT=80" | head -n 5
```

This showed lines like:
```
ipv4-NAM-DMZ-to-LAN-default-D ... SPT=80 ...
```

✅ **Key lesson:** return traffic only shows under "established/related" after you generate a session that becomes established (HTTP is an easy one to trigger).

---

### Step F — Deliverable 12: SSH test from mgmt01 to web01 and show resulting log in Wazuh

#### F1) Problem: SSH "hangs" / times out

From xubuntu/mgmt side, SSH to web01 was timing out:
```bash
ssh ... 172.16.50.3 → Connection timed out
```

**Diagnose:**

On web01 we confirmed SSH was fine:
```bash
systemctl status sshd
ss -lntp | grep :22
```

Log showed attempts like:
```
Invalid user ... from 172.16.150.10 ...
Failed password ...
```

So sshd was running.

**Fix: allow LAN → DMZ SSH through firewall**

On fw01, add an allow rule (LAN-to-DMZ) for TCP/22 to web01:
```bash
configure
set firewall ipv4 name LAN-to-DMZ rule 20 action accept
set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp
set firewall ipv4 name LAN-to-DMZ rule 20 destination address 172.16.50.3
set firewall ipv4 name LAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name LAN-to-DMZ rule 20 description "Allow LAN to web01 SSH"
commit
save
exit
```

After this, SSH no longer timed out; it reached the host and failed auth (which is acceptable for evidence):
```
Permission denied (publickey,gssapi-keyex,gssapi-with-mic,password)
```

#### F2) "Tagging" the SSH test

We used an obvious username to show up in logs:
```bash
ssh fw-mgmt-test@172.16.50.3
```

**Expected result:** permission denied, and log entries on web01 such as invalid user/failed password.

---

### Step G — Wazuh Agent Disconnected (root cause + full fix)

**Symptom:** In Wazuh UI, web01 agent showed disconnected and no events appeared.

#### G1) Root cause

web01 could not reach Wazuh manager ports. Tests from web01 showed:
- `1514` blocked
- `1515` blocked

Also at one point, routing was broken because RIP introduced conflicting routes.

#### G2) Fix routing issue (RIP removal)

We saw fw01 route weirdness for `172.16.200.10`.

Once we removed RIP, routing became clean and fw01 could ping MGMT.

**On fw01:**
```bash
configure
delete protocols rip
commit
save
exit
```

**Verify routes:**
```bash
show ip route 172.16.200.10
show ip route 172.16.200.0/28
```

**Expected:** static route via `172.16.150.3` (fw-mgmt).

#### G3) Fix firewall: allow web01 → Wazuh TCP/1514,1515

We validated the path using `/dev/tcp` tests.

**On web01 (before fix):**
```bash
timeout 3 bash -c 'cat < /dev/null > /dev/tcp/172.16.200.10/1514' && echo open || echo blocked
timeout 3 bash -c 'cat < /dev/null > /dev/tcp/172.16.200.10/1515' && echo open || echo blocked
```

**Result:** blocked

We then added allow rules on both fw01 and fw-mgmt (because traffic traverses both):

**fw01: allow DMZ → toward MGMT ports (in DMZ-to-LAN ruleset)**
```bash
configure
set firewall ipv4 name DMZ-to-LAN rule 20 action accept
set firewall ipv4 name DMZ-to-LAN rule 20 protocol tcp
set firewall ipv4 name DMZ-to-LAN rule 20 source address 172.16.50.3
set firewall ipv4 name DMZ-to-LAN rule 20 destination address 172.16.200.10
set firewall ipv4 name DMZ-to-LAN rule 20 destination port 1514,1515
set firewall ipv4 name DMZ-to-LAN rule 20 description "Allow web01 -> Wazuh 1514/1515"
commit
save
exit
```

**fw-mgmt: allow LAN → MGMT Wazuh ports (LAN-to-MGMT ruleset)**
```bash
configure
set firewall ipv4 name LAN-to-MGMT rule 20 action accept
set firewall ipv4 name LAN-to-MGMT rule 20 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 20 source address 172.16.50.3
set firewall ipv4 name LAN-to-MGMT rule 20 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 20 destination port 1514,1515
set firewall ipv4 name LAN-to-MGMT rule 20 description "Allow web01 -> Wazuh 1514/1515"
commit
save
exit
```

After this, web01 tests returned open:
```bash
timeout 3 bash -c 'cat < /dev/null > /dev/tcp/172.16.200.10/1514' && echo open || echo blocked
timeout 3 bash -c 'cat < /dev/null > /dev/tcp/172.16.200.10/1515' && echo open || echo blocked
```

Then restart agent:
```bash
systemctl restart wazuh-agent
```

#### G4) UI still showed disconnected (temporary)

It stayed disconnected until we refreshed the Wazuh page; then it changed to active.

✅ **Lesson learned:** Wazuh UI may lag; always hit Refresh and adjust time range.

---

## 📝 Deliverables Checklist

### Show firewall rulesets (fw-mgmt)

Your VyOS version requires the `ipv4 name` syntax:
```bash
show firewall ipv4 name LAN-to-MGMT
show firewall ipv4 name MGMT-to-LAN
```

### Rule counters show traffic
```bash
show firewall ipv4 name DMZ-to-LAN
show firewall ipv4 name LAN-to-DMZ
```

Capture a screenshot showing non-zero packets once traffic is generated.

### Log proof of drop/traffic

**Teacher-style working log command:**
```bash
cat /var/log/messages* | grep "DMZ-to-LAN" | head -n 1
```

**Other useful searches we used:**
```bash
cat /var/log/messages* | grep "SPT=80" | head -n 5
cat /var/log/messages* | grep "1514" | head -n 1
cat /var/log/messages* | grep "1515" | head -n 1
```

### Deliverable 12: SSH test evidence in Wazuh

**Generate SSH attempt from mgmt01:**
```bash
ssh fwmgmt_test@172.16.50.3
```

**In Wazuh Security events, search for:**
- `sshd`
- `fwmgmt_test`
- or source IP `172.16.150.10`

Screenshot the Wazuh event.

---

## 🔧 Problems Encountered and Solutions

### Problem 1: Wazuh web UI wouldn't load

**Cause:** used HTTP

**Fix:** use HTTPS
```
https://172.16.200.10
```

---

### Problem 2: Commit failed due to typo

**Error:** ruleset "does not exist"

**Fix:** re-run command with exact ruleset name.

---

### Problem 3: No logs showing with tail/grep

**Cause:** log file was rotated (`messages.1`)

**Fix:** use:
```bash
cat /var/log/messages* | grep ...
```

---

### Problem 4: Firewall counters stayed 0

**Cause:** no real traffic generated to hit the ruleset

**Fix:** generate traffic (ping/ssh/http), then re-check counters.

---

### Problem 5: Windows CMD "bash /dev/tcp" command failed

**Cause:** Windows CMD cannot run bash redirections

**Fix:** generate traffic from Linux host (web01/mgmt01) instead.

---

### Problem 6: SSH timed out (not permission denied)

**Cause:** port 22 blocked by firewall

**Fix:** allow LAN → DMZ TCP/22 to web01 in LAN-to-DMZ.

---

### Problem 7: Wazuh agent "disconnected"

**Cause:** 1514/1515 blocked + routing confusion

**Fix:**
1. Remove RIP on fw01 (`delete protocols rip`)
2. Add allow rules for TCP 1514/1515 on fw01 + fw-mgmt
3. Restart `wazuh-agent` and refresh UI

---

## 💡 Final Reflection

This lab was a good reminder that "nothing happens" usually means either the wrong rule direction or no traffic is actually being generated. The biggest win was learning to trust packet counters and logs to confirm what's happening instead of guessing. Another key lesson was that Wazuh troubleshooting is mostly network fundamentals. If the agent is disconnected, confirm routes, then confirm ports 1514 and 1515, then restart the agent and refresh the UI. Removing RIP also showed how older lab configs can silently break new labs by injecting unexpected routes.

---
