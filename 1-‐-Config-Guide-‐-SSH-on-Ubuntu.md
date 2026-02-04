Below is a clean, practical, and complete **Ubuntu SSH Server Configuration Guide**—the kind you’d want on hand when setting up a new machine or hardening an existing one. It walks through installation, configuration, security, testing, and optional enhancements.

---

# 🔧 Ubuntu SSH Server Configuration Guide

## 1. Install the OpenSSH Server
Ubuntu doesn’t enable SSH by default, so start by installing the server package.

```bash
sudo apt update
sudo apt install openssh-server -y
```

Check that the service is running:

```bash
sudo systemctl status ssh
```

You should see **active (running)**.

---

## 2. Enable SSH to Start Automatically
```bash
sudo systemctl enable ssh
```

This ensures SSH starts on boot.

---

## 3. Adjust the Firewall (UFW)
If UFW is enabled, allow SSH traffic:

```bash
sudo ufw allow ssh
sudo ufw enable
sudo ufw status
```

If you want to use a non‑standard port later, you’ll need to allow that too.

---

## 4. Configure SSH Settings
The main configuration file is:

```
/etc/ssh/sshd_config
```

Open it:

```bash
sudo nano /etc/ssh/sshd_config
```

### Recommended settings:

### **A. Change the default SSH port (optional but recommended)**
```
Port 2222
```

### **B. Disable root login**
```
PermitRootLogin no
```

### **C. Allow only specific users (optional)**
```
AllowUsers yourusername
```

### **D. Disable password authentication (after setting up keys)**
```
PasswordAuthentication no
```

### **E. Enforce modern cryptography**
```
Protocol 2
```

After editing, restart SSH:

```bash
sudo systemctl restart ssh
```

---

## 5. Set Up SSH Key Authentication (Highly Recommended)

### **A. Generate SSH keys on your client machine**
```bash
ssh-keygen -t ed25519
```

### **B. Copy your public key to the server**
```bash
ssh-copy-id -p 22 yourusername@server_ip
```

Or manually:

```bash
mkdir -p ~/.ssh
nano ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
chmod 700 ~/.ssh
```

### **C. Test login**
```bash
ssh yourusername@server_ip
```

Once confirmed, disable password authentication (step 4D).

---

## 6. Test SSH Connectivity
From another machine:

```bash
ssh -p 2222 yourusername@server_ip
```

If you changed the port, include `-p`.

---

## 7. Hardening & Best Practices

### **A. Use Fail2ban**
Protects against brute‑force attacks.

```bash
sudo apt install fail2ban -y
```

Enable and start:

```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

### **B. Disable unused authentication methods**
In `sshd_config`:

```
ChallengeResponseAuthentication no
UsePAM yes
```

### **C. Limit login attempts**
```
MaxAuthTries 3
```

### **D. Set idle timeout**
```
ClientAliveInterval 300
ClientAliveCountMax 2
```

This logs out idle sessions after ~10 minutes.

---

## 8. Optional Enhancements

### **A. Use SSH Agent Forwarding**
Useful for remote development:

```bash
ssh -A user@server
```

### **B. Use SSH Config File (Client Side)**
Create or edit:

```
~/.ssh/config
```

Example:

```
Host myserver
    HostName 192.168.1.10
    User yourusername
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
```

Now connect simply with:

```bash
ssh myserver
```

---

## 9. Troubleshooting Tips

### **Check SSH logs**
```bash
sudo journalctl -u ssh -f
```

### **Verify port is listening**
```bash
sudo ss -tulpn | grep ssh
```

### **Check firewall rules**
```bash
sudo ufw status verbose
```

---

If you want, I can also prepare a **hardened sshd_config template** you can drop in and use immediately.