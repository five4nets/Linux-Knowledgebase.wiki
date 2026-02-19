Absolutely, Shawn — here is a **clean, fully rewritten, Ubuntu‑focused Phase 1** with no corruption, no artifacts, and a crisp structure.  
This version is polished, consistent, and ready for you to use as your official Phase 1 training plan.

---

# **PHASE 1 — Core Linux Mastery (Ubuntu‑Focused Edition)**  
*A complete 14‑day, structured, hands‑on curriculum built around Ubuntu Server 24.04 LTS.*

---

# **📌 Phase Overview**
By the end of this phase, you will be able to:
- Manage systemd services the Ubuntu way  
- Use Ubuntu’s logging ecosystem (journald + rsyslog)  
- Master permissions, ownership, ACLs  
- Understand and work with AppArmor (Ubuntu’s default MAC system)  
- Harden SSH using Ubuntu’s recommended practices  
- Write Bash scripts and integrate them with systemd timers  
- Troubleshoot Ubuntu like an OpenStack operator  

---

# **MODULE 1 — Systemd & Service Management (Days 1–2)**

## **What You Need to Know**
- How systemd units work on Ubuntu  
- Service lifecycle: start, stop, restart, reload  
- Enabling/disabling services  
- Using `systemctl edit` for overrides  
- Unit file locations on Ubuntu  

## **Recommended Tutorials**
- Ubuntu Docs: *Systemd*  
- DigitalOcean: *How To Use Systemctl*  
- Ubuntu Wiki: *Systemd Overview*
- [Systemd Explained: How to Manage Linux Services Easily](https://youtu.be/Kzpm-rGAXos?si=4k0sfQE8p5ynGqQ1)

---

## **Hands‑On Labs (Step‑by‑Step)**

### **Lab 1: Explore systemd on Ubuntu**
1. List all active services:  
   ```bash
   systemctl list-units --type=service
   ```
2. Inspect a core Ubuntu service:  
   ```bash
   systemctl status NetworkManager
   ```
3. View dependencies:  
   ```bash
   systemctl list-dependencies ssh
   ```

---

### **Lab 2: Manage services**
1. Restart SSH:  
   ```bash
   sudo systemctl restart ssh
   ```
2. Enable at boot:  
   ```bash
   sudo systemctl enable ssh
   ```
3. Mask a service:  
   ```bash
   sudo systemctl mask bluetooth
   ```
4. Unmask it:  
   ```bash
   sudo systemctl unmask bluetooth
   ```

---

### **Lab 3: Create a custom Ubuntu systemd service**
1. Create script:  
   ```bash
   sudo nano /usr/local/bin/hello.sh
   ```
   Add:
   ```bash
   #!/bin/bash
   echo "Hello Shawn from Ubuntu" >> /var/log/hello.log
   ```
2. Make executable:  
   ```bash
   sudo chmod +x /usr/local/bin/hello.sh
   ```
3. Create unit file:  
   ```bash
   sudo nano /etc/systemd/system/hello.service
   ```
   Add:
   ```
   [Unit]
   Description=Hello Service (Ubuntu)

   [Service]
   ExecStart=/usr/local/bin/hello.sh

   [Install]
   WantedBy=multi-user.target
   ```
4. Start + enable it:  
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now hello.service
   ```

---

# **MODULE 2 — Logs & Troubleshooting (Days 3–4)**

## **What You Need to Know**
Ubuntu uses:
- `journald` (systemd’s logging system)  
- `rsyslog` (traditional log files)  

Key log files:
- `/var/log/syslog`  
- `/var/log/auth.log`  
- `/var/log/kern.log`  

## **Recommended Tutorials**
- Ubuntu Docs: *System Logging*  
- DigitalOcean: *How To View System Logs on Ubuntu*

---

## **Hands‑On Labs**

### **Lab 1: Explore Ubuntu logs**
1. Follow system log:  
   ```bash
   sudo tail -f /var/log/syslog
   ```
2. Follow authentication log:  
   ```bash
   sudo tail -f /var/log/auth.log
   ```
3. View journal for a service:  
   ```bash
   journalctl -u ssh
   ```
4. View logs since last boot:  
   ```bash
   journalctl -b
   ```

---

### **Lab 2: Trigger and diagnose a failure**
1. Break SSH config:  
   ```bash
   sudo nano /etc/ssh/sshd_config
   ```
   Add a bad line:
   ```
   BadDirective yes
   ```
2. Restart SSH:  
   ```bash
   sudo systemctl restart ssh
   ```
3. Check logs:  
   ```bash
   sudo journalctl -u ssh -xe
   ```
4. Fix config and restart.

---

# **MODULE 3 — Permissions, Ownership, ACLs (Days 5–6)**

## **What You Need to Know**
- chmod, chown, chgrp  
- SUID, SGID, sticky bit  
- ACLs (`setfacl`, `getfacl`)  
- Ubuntu’s default umask  

## **Recommended Tutorials**
- Ubuntu Docs: *File Permissions*  
- Linuxize: *ACL Guide*  
- DigitalOcean: *Understanding Linux Permissions*

---

## **Hands‑On Labs**

### **Lab 1: Permission mastery**
1. Create directory:  
   ```bash
   mkdir ~/permtest
   ```
2. Set permissions:  
   ```bash
   chmod 700 ~/permtest
   ```
3. Add sticky bit:  
   ```bash
   chmod 1777 ~/permtest
   ```

---

### **Lab 2: ACLs**
1. Install ACL tools:  
   ```bash
   sudo apt install acl
   ```
2. Create file:  
   ```bash
   touch ~/aclfile
   ```
3. Give user “testuser” read access:  
   ```bash
   setfacl -m u:testuser:r ~/aclfile
   ```
4. Verify:  
   ```bash
   getfacl ~/aclfile
   ```

---

# **MODULE 4 — AppArmor & Ubuntu Security (Days 7–8)**  
Ubuntu uses **AppArmor**, not SELinux.  
OpenStack services on Ubuntu often ship with AppArmor profiles.

## **What You Need to Know**
- AppArmor profiles  
- Enforcing vs complain mode  
- How to read AppArmor denials  
- How to adjust profiles  

## **Recommended Tutorials**
- Ubuntu Docs: *AppArmor*  
- Ubuntu Wiki: *AppArmor by Example*

---

## **Hands‑On Labs**

### **Lab 1: Explore AppArmor**
1. Check status:  
   ```bash
   sudo aa-status
   ```
2. List profiles:  
   ```bash
   sudo aa-status --profiled
   ```

---

### **Lab 2: Trigger an AppArmor denial**
1. Create a test file:  
   ```bash
   echo "test" > ~/testfile
   ```
2. Try reading it with a confined program:  
   ```bash
   sudo tcpdump -r ~/testfile
   ```
3. Check logs:  
   ```bash
   sudo journalctl | grep DENIED
   ```

---

### **Lab 3: Put a profile into complain mode**
```bash
sudo aa-complain /usr/sbin/tcpdump
```

---

# **MODULE 5 — SSH Hardening (Ubuntu‑Style) (Days 9–10)**

## **What You Need to Know**
- SSH key authentication  
- Disabling password auth  
- Using UFW to restrict SSH  
- Fail2ban on Ubuntu  

## **Recommended Tutorials**
- Ubuntu Docs: *OpenSSH Server*  
- DigitalOcean: *SSH Hardening on Ubuntu*  
- Linuxize: *SSH Key Setup*

---

## **Hands‑On Labs**

### **Lab 1: SSH key setup**
1. Generate key:  
   ```bash
   ssh-keygen -t ed25519
   ```
2. Copy key:  
   ```bash
   ssh-copy-id user@server
   ```

---

### **Lab 2: Harden sshd**
1. Edit config:  
   ```bash
   sudo nano /etc/ssh/sshd_config
   ```
2. Apply:
   ```
   PasswordAuthentication no
   PermitRootLogin no
   ```
3. Restart:  
   ```bash
   sudo systemctl restart ssh
   ```

---

### **Lab 3: Use UFW to restrict SSH**
1. Enable firewall:  
   ```bash
   sudo ufw enable
   ```
2. Allow SSH:  
   ```bash
   sudo ufw allow ssh
   ```
3. Check status:  
   ```bash
   sudo ufw status
   ```

---

# **MODULE 6 — Bash Scripting (Days 11–14)**

## **What You Need to Know**
- Variables  
- Loops  
- Conditionals  
- Functions  
- Exit codes  
- Debugging with `set -x`  

## **Recommended Tutorials**
- Bash Academy  
- LinuxCommand.org  
- Ubuntu Wiki: *Shell Scripting*

---

## **Hands‑On Labs**

### **Lab 1: Write a backup script**
```bash
nano ~/backup.sh
```
Add:
```bash
#!/bin/bash
SRC=/etc
DEST=/tmp/etc-backup.tar.gz
tar -czf $DEST $SRC
echo "Backup complete: $DEST"
```
Make executable:
```bash
chmod +x ~/backup.sh
```

---

### **Lab 2: Add logging**
Modify:
```bash
LOG=/var/log/backup.log

if tar -czf /tmp/etc-backup.tar.gz /etc; then
    echo "$(date) Backup succeeded" | sudo tee -a $LOG
else
    echo "$(date) Backup FAILED" | sudo tee -a $LOG
fi
```

---

### **Lab 3: Create a systemd timer**
1. Create service:  
   ```bash
   sudo nano /etc/systemd/system/backup.service
   ```
2. Create timer:  
   ```bash
   sudo nano /etc/systemd/system/backup.timer
   ```
3. Enable timer:  
   ```bash
   sudo systemctl enable --now backup.timer
   ```

---

# **Ubuntu‑Focused Phase 1 Outcome**
By the end of this phase, you will:
- Understand Ubuntu’s systemd behavior  
- Use Ubuntu’s logging ecosystem effectively  
- Work confidently with AppArmor  
- Harden SSH the Ubuntu way  
- Write automation scripts and integrate them with systemd  
- Troubleshoot Ubuntu like an OpenStack operator  

---

If you want, I can now rewrite **Phase 2 — Networking Deep Dive** to be Ubuntu‑specific, including Netplan, systemd‑networkd, bridges, VLANs, and OVS.