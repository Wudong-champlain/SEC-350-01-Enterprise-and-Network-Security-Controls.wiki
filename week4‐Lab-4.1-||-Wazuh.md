# SEC-350 Lab 4.1 - Wazuh
> **Lab Goal:** Install the Wazuh server, log into the dashboard, deploy the Wazuh agent to web01-wu, and generate a security event (failed SSH login) that appears in Wazuh Security events.

---

## 📋 Table of Contents

- [Environment / Lab Info](#-environment--lab-info)
- [Part 1 — Install Wazuh Server (Manager + Dashboard)](#part-1--install-wazuh-server-manager--dashboard)
- [Part 2 — Log Into Dashboard + Create Linux Group](#part-2--log-into-dashboard--create-linux-group)
- [Part 3 — Install and Enroll Agent on web01-wu](#part-3--install-and-enroll-agent-on-web01-wu)
- [Problems Faced and Troubleshooting (Detailed)](#-problems-faced-and-troubleshooting-detailed)
- [Part 4 — Verify Agent Running (web01-wu)](#part-4--verify-agent-running-web01-wu)
- [Part 5 — Generate a Security Event and Confirm in Wazuh](#part-5--generate-a-security-event-and-confirm-in-wazuh)

---

## 🌐 Environment / Lab Info

- **Wazuh Server (Manager + Dashboard):** `172.16.200.10`
- **Agent Host:** `web01-wu`
- **Agent Group:** `linux`
- **Dashboard URL:** `https://172.16.200.10`

---

## 🔧 Part 1 — Install Wazuh Server (Manager + Dashboard)

### 1.1 Download and run the Wazuh installer

Ran on the Wazuh server VM:
```bash
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh
sudo bash ./wazuh-install.sh -a -i
```

**Why these commands:**
- `curl -sO ...` downloads the official Wazuh installer script.
- `-a` installs the full stack (Wazuh manager + indexer + dashboard).
- `-i` ignores minimum hardware requirements (helpful in lab VMs).

### 1.2 Save Wazuh Dashboard credentials (for login + journal)

Installer printed credentials at the end:
```
User: admin
Password: ScEFnf?pjZHYyjbRXoAQzfCLn43Hv2gb
```

✅ **Evidence to capture:** 

<img width="389" height="66" alt="{F936B1CB-F227-4BDC-AED8-D4DE9AB63119}" src="https://github.com/user-attachments/assets/f7c2e62a-9417-4f70-87d5-f1ec744328be" />

---

## 🖥️ Part 2 — Log Into Dashboard + Create Linux Group

### 2.1 Log into Wazuh

On mgmt01, open a browser and go to:
```
https://172.16.200.10
```

**Login:**
- **Username:** `admin`
- **Password:** (saved above)

✅ **Evidence:** 

<img width="626" height="451" alt="{BD28D062-848E-4C1C-952C-8E64DB386B4F}" src="https://github.com/user-attachments/assets/62bf58a6-c86a-4661-aa7a-09bb10912d1f" />

### 2.2 Create agent group

In the Wazuh dashboard:
- Go to **Groups**
- Create group: `linux`

**Why:** Keeps Linux hosts organized and makes it easier to apply policies by group.

---

## 📦 Part 3 — Install and Enroll Agent on web01-wu

### 3.1 Agent deploy command used (from dashboard)

From Wazuh Dashboard → Deploy new agent (RHEL/CentOS style), the lab provided this command:
```bash
sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' yum install https://packages.wazuh.com/4.x/yum/wazuh-agent-4.3.11-1.x86_64.rpm
```

✅ **Evidence:** 

<img width="618" height="340" alt="{786ACDCF-F569-4C2A-9A10-F4CE182762AA}" src="https://github.com/user-attachments/assets/86cca70c-12de-4f9f-988c-d1bcc1a4a6c9" />

---

## 🔧 Problems Faced and Troubleshooting (Detailed)

This section includes the full troubleshooting path and all commands that were useful.

### Problem 1 — wazuh-agent.service does not exist

**What I saw:**

After trying to manage the service, I got errors like:
```
Unit wazuh-agent.service not found
Failed to enable unit: Unit file wazuh-agent.service does not exist
```

**Commands I ran:**
```bash
systemctl daemon-reload
systemctl enable --now wazuh-agent
systemctl enable wazuh-agent
systemctl start wazuh-agent
```

**Why it happened:**

The agent was not installed yet (because the install failed), so systemd had no unit file.

**Helpful checks I used:**
```bash
systemctl list-unit-files | grep -i wazuh
rpm -qa | grep -i wazuh
ls -la /var/ossec
```

---

### Problem 2 — Agent install failed with 403 Forbidden (main install blocker)

**What I saw:**

When running the deploy command from the dashboard:
```bash
sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' yum install https://packages.wazuh.com/4.x/yum/wazuh-agent-4.3.11-1.x86_64.rpm
```

I received:
```
Status code: 403 for https://packages.wazuh.com/...rpm
```

**Why it happened:**

The RPM download was blocked/denied at the time (HTTP 403), so the package never downloaded and the agent never installed.

**What I did (the working fix we went over):**

Instead of letting yum pull directly from the URL, I downloaded the RPM first, then installed it locally:
```bash
cd /tmp
curl -L -o wazuh-agent.rpm https://packages.wazuh.com/4.x/yum/wazuh-agent-4.3.11-1.x86_64.rpm
ls -lh wazuh-agent.rpm
sudo yum localinstall -y /tmp/wazuh-agent.rpm
```

**Confirm install succeeded:**

After the local install worked, I verified the service existed:
```bash
systemctl list-unit-files | grep -i wazuh
```

**Expected:**
```
wazuh-agent.service
```

---

### Problem 3 — Service exists but fails to start (MANAGER_IP placeholder)

**What I saw:**

After the install succeeded, I enabled/started the agent:
```bash
systemctl enable --now wazuh-agent
```

It failed. So I checked status:
```bash
systemctl status wazuh-agent --no-pager
```

**Errors shown:**
```
Invalid server address found: 'MANAGER_IP'
No client configured. Exiting.
Configuration error. Exiting.
```

**Why it happened:**

`/var/ossec/etc/ossec.conf` still had the placeholder `MANAGER_IP` instead of the real manager IP (`172.16.200.10`).

**Fix (exact command used):**

Replace the placeholder in the config:
```bash
sudo sed -i 's/MANAGER_IP/172.16.200.10/g' /var/ossec/etc/ossec.conf
```

**Confirm the change:**
```bash
grep -n "MANAGER_IP\|172.16.200.10" /var/ossec/etc/ossec.conf
```

**Restart the agent:**
```bash
sudo systemctl restart wazuh-agent
```

**Verify it is running:**
```bash
systemctl status wazuh-agent --no-pager
```

✅ **Result:** `Active: active (running)` and `status=0/SUCCESS`

---

### Problem 4 — "rc.local is not marked executable, skipping"

**What I saw:**

During `systemctl daemon-reload` I saw:
```
/etc/rc.d/rc.local is not marked executable, skipping
```

**What I did:**

I did not need to fix it for this lab, so I ignored it and continued. Wazuh worked normally.

---

### Problem 5 — No security events showed at first

**What I saw:**

In Wazuh Security events, it showed:
```
"No results match your search criteria"
"Expand your time range"
```

**Why it happened:**

The dashboard time range didn't include the timestamps when events were generated.

**Fix:**

In the dashboard:
- Expanded time range (ex: Last 15 minutes / Last 1 hour)
- Clicked **Refresh**
- Events appeared.

---

## ✅ Part 4 — Verify Agent Running (web01-wu)

### 4.1 Confirm Wazuh agent is running
```bash
systemctl status wazuh-agent --no-pager
```

---

## 🔐 Part 5 — Generate a Security Event and Confirm in Wazuh

### 5.1 Generate a failed SSH login attempt

From mgmt01 (terminal) I attempted to login with a fake user:
```bash
ssh fakeuser@172.16.50.3
```

**Result:**
- login fails (permission denied)

### 5.2 Confirm Wazuh detected it

In Wazuh dashboard:
- **Modules → web01-wu → Security events**

I observed alerts such as:
- `sshd: Attempt to login using a non-existent user` (rule.id 5710, level 5)
- `PAM: User login failed` (rule.id 5503, level 5)
- `syslog: User missed the password more than one time` (rule.id 2502, level 10)

✅ **Evidence:**

<img width="580" height="312" alt="{13935A02-1415-4349-9A8F-C19548386D72}" src="https://github.com/user-attachments/assets/5d4e30f2-388e-4b8f-887b-e23194f40bdd" />

---