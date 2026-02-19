# SEC-350 Lab 5 - Wazuh WAF (ModSecurity + CRS)
> **Lab purpose:** This lab adds a Web Application Firewall to web01 using ModSecurity and the OWASP Core Rule Set. Then we test web requests from rw01 to see what gets blocked and confirm the same activity shows up in Wazuh security events.

---

## 📋 Table of Contents

- [Initial problem and fix (why dnf failed at the start)](#-initial-problem-and-fix-why-dnf-failed-at-the-start)
- [Install ModSecurity + CRS + PHP on web01](#-install-modsecurity--crs--php-on-web01)
- [Deliverable 1 — restart httpd and prove security2_module is loaded](#deliverable-1--restart-httpd-and-prove-security2_module-is-loaded)
- [Deliverable 2 — prove rw01 can reach web01](#deliverable-2--prove-rw01-can-reach-web01)
- [Deliverable 3 — use PHP webshell to execute a command](#deliverable-3--use-php-webshell-to-execute-a-command)
- [Deliverable 4 — attempt to run cat /etc/passwd in the webshell](#deliverable-4--attempt-to-run-cat-etcpasswd-in-the-webshell)
- [Deliverable 5 — find the matching ModSecurity warning/error in Apache error_log](#deliverable-5--find-the-matching-modsecurity-warningerror-in-apache-error_log)
- [Deliverable 6 — find the same alert in Wazuh](#deliverable-6--find-the-same-alert-in-wazuh)
- [Reflection](#-reflection)

---

## 🔧 Initial problem and fix (why dnf failed at the start)

### Problem

When I ran `dnf install` on web01, it failed with "couldn't resolve host mirrors.rockylinux.org". This happened because web01 could not complete outbound connections through fw01. The firewall was not allowing return traffic from WAN back into the DMZ for connections that web01 started.

### Fix

I fixed this by adding a standard firewall rule on fw01 to allow established/related traffic from WAN → DMZ. This is a normal stateful firewall requirement because outbound sessions need the replies to be allowed back in.

**fw01 commands used:**
```bash
configure
set firewall ipv4 name WAN-to-DMZ rule 1 action accept
set firewall ipv4 name WAN-to-DMZ rule 1 state established enable
set firewall ipv4 name WAN-to-DMZ rule 1 state related enable
set firewall ipv4 name WAN-to-DMZ rule 1 description 'allow established/related back to DMZ'
commit
save
exit
```

To speed up installs, I temporarily allowed web01 outbound with a temporary DMZ-to-WAN rule, then removed it after installs were complete.
```bash
configure
set firewall ipv4 name DMZ-to-WAN rule 999 action accept
set firewall ipv4 name DMZ-to-WAN rule 999 source address 172.16.50.3
set firewall ipv4 name DMZ-to-WAN rule 999 description 'TEMP web01 updates'
commit
save
exit
```

**After installation was finished:**
```bash
configure
delete firewall ipv4 name DMZ-to-WAN rule 999
commit
save
exit
```

---

## 📦 Install ModSecurity + CRS + PHP on web01

### Why these packages

- **mod_security:** the WAF engine inside Apache that inspects HTTP requests
- **mod_security_crs:** OWASP Core Rule Set that detects common web attacks
- **php packages:** required for the PHP webshell used in later deliverables

**web01 install command:**
```bash
sudo dnf install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y
```

---

## ✅ Deliverable 1 — restart httpd and prove security2_module is loaded

**Why:** Restarting Apache applies the module configuration. Showing `security2_module` proves ModSecurity is active.

**web01 commands:**
```bash
sudo systemctl restart httpd
sudo httpd -M | grep security2
sudo ls -l /var/log/httpd/
sudo grep -i ModSecurity /var/log/httpd/error_log | tail -n 30
```

**📸 Screenshot:**

<img width="770" height="408" alt="image" src="https://github.com/user-attachments/assets/2993942f-53c3-461e-a443-7ea6c458c841" />

---

## 🌐 Deliverable 2 — prove rw01 can reach web01

**Why:** Confirms rw01 can access the DMZ web server for testing.

**rw01 commands:**
```bash
hostname
curl http://172.16.50.3
```

**📸 Screenshot**

<img width="436" height="135" alt="image" src="https://github.com/user-attachments/assets/8dd45cc3-94a3-48ed-a6c6-9d894b5508d9" />

---

## 🐚 Deliverable 3 — use PHP webshell to execute a command

**Why:** Demonstrates remote command execution through the webshell, using explicit command paths.

### Problem

ModSecurity blocked the webshell requests (403 Forbidden). This happened because CRS rules treat `shell.php?cmd=...` as command injection behavior.

### Fix (fast + lab-friendly)

To complete Deliverable 3, I set ModSecurity to `DetectionOnly` so it would still log events but not block, allowing the commands to run.

**web01 commands:**
```bash
sudo nano /etc/httpd/conf.d/mod_security.conf
# set:
# SecRuleEngine DetectionOnly

sudo systemctl restart httpd
```

**Command execution tests (browser or rw01 curl):**
```bash
curl "http://172.16.50.3/shell.php?cmd=/usr/bin/hostname"
curl "http://172.16.50.3/shell.php?cmd=/usr/bin/whoami"
```

**📸 Screenshot:**

<img width="698" height="411" alt="image" src="https://github.com/user-attachments/assets/76cc54e7-a279-4bc0-b174-38aa88796cb6" />

---

## 🚫 Deliverable 4 — attempt to run cat /etc/passwd in the webshell

**Why:** This is a malicious-style action and should trigger WAF detection and logging.

Before doing this, I set ModSecurity back to enforcement mode:

**web01:**
```bash
sudo nano /etc/httpd/conf.d/mod_security.conf
# set:
# SecRuleEngine On
sudo systemctl restart httpd
```

**rw01:**
```bash
curl -i "http://172.16.50.3/shell.php?cmd=/bin/cat%20/etc/passwd"
```

**📸 Screenshot:**

<img width="786" height="164" alt="image" src="https://github.com/user-attachments/assets/29c92891-f31c-4705-90dd-f92e442ffce7" />

---

## 📋 Deliverable 5 — find the matching ModSecurity warning/error in Apache error_log

**Why:** This is the proof on the server side that ModSecurity detected/blocked the Deliverable 4 request.

**web01 commands:**
```bash
sudo grep -i 'uri "/shell.php"' /var/log/httpd/error_log | tail -n 30
sudo grep -i "passwd" /var/log/httpd/error_log | tail -n 30
sudo grep -i "ModSecurity" /var/log/httpd/error_log | tail -n 30
```

**📸 Screenshot:**

<img width="783" height="96" alt="image" src="https://github.com/user-attachments/assets/6c0273bb-975c-4f73-9485-1e59c87d2454" />

---

## 🔍 Deliverable 6 — find the same alert in Wazuh

**Why:** Proves centralized detection. You should see Apache access log events and ModSecurity-related events.

**Wazuh filtering idea:**

- **Agent:** web01-wu
- **Search:** shell.php, passwd, or the request URL

**📸 Screenshot:**

<img width="777" height="537" alt="image" src="https://github.com/user-attachments/assets/8a8fc8ff-9f51-4537-98aa-58703222aa60" />

---

## 💡 Reflection

This lab showed me that a WAF is not just "install and done". The firewall also has to support stateful return traffic or the server can't even update. Once outbound traffic worked, ModSecurity immediately started doing its job and blocked the webshell request because it looked like command injection. Switching to `DetectionOnly` was a fast way to complete the remote execution deliverable while still generating logs. Turning enforcement back on afterward let me trigger a more obviously malicious request and confirm the alert appeared both in Apache logs and in Wazuh, which is the real value in a monitoring environment.

---