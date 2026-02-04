Got it 👍 — SELinux is one of the most common pain points on Rocky Linux (and other RHEL-based distros), especially when working with services like **Nginx, Apache, or databases**. I’ll give you a **deep dive tutorial** on how to manage SELinux: enabling, disabling, putting it in permissive mode (both temporary and permanent), and how to work with policies instead of just turning it off.

---

# 🔹 Managing SELinux on Rocky Linux

## 1. What is SELinux?

**Security-Enhanced Linux (SELinux)** is a kernel-level security module that enforces **Mandatory Access Control (MAC)** policies.

* Unlike traditional Linux permissions (owner/group/others), SELinux defines *policies* about what processes can access what files, sockets, ports, etc.
* Default on Rocky Linux: `Enforcing` mode.

---

## 2. Checking SELinux Status

Run:

```bash
getenforce
```

Possible outputs:

* `Enforcing` → SELinux is on and enforcing rules.
* `Permissive` → SELinux logs violations but doesn’t block them.
* `Disabled` → SELinux is off.

For more detailed status:

```bash
sestatus
```

---

## 3. Temporarily Change SELinux Mode

You can toggle SELinux **without rebooting**. These changes last until the next reboot.

### Set to Enforcing

```bash
sudo setenforce 1
```

### Set to Permissive

```bash
sudo setenforce 0
```

Check again:

```bash
getenforce
```

---

## 4. Permanently Change SELinux Mode

Edit the SELinux config file:

```bash
sudo nano /etc/selinux/config
```

You’ll see something like:

```bash
# This file controls the state of SELinux on the system.
SELINUX=enforcing
SELINUXTYPE=targeted
```

Options for `SELINUX=`:

* `enforcing` → Full SELinux protection.
* `permissive` → Logs policy violations but doesn’t block.
* `disabled` → SELinux completely off.

### Example: Disable permanently

```bash
SELINUX=disabled
```

### Example: Permissive permanently

```bash
SELINUX=permissive
```

Save and reboot:

```bash
sudo reboot
```

After reboot:

```bash
getenforce
```

---

## 5. Common SELinux Management Commands

The **policycoreutils** package provides tools for SELinux. Install if missing:

```bash
sudo dnf install -y policycoreutils policycoreutils-python-utils
```

### Check file contexts

```bash
ls -Z /var/www/mysite
```

Output shows SELinux labels (e.g., `httpd_sys_content_t`).

### Change file context (temporary)

```bash
sudo chcon -t httpd_sys_content_t /var/www/mysite/index.html
```

### Change file context (permanent)

```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/var/www/mysite(/.*)?"
sudo restorecon -Rv /var/www/mysite
```

---

## 6. Working with SELinux Booleans

Booleans toggle SELinux features on/off for services.

### List all booleans

```bash
getsebool -a
```

### Example: Allow HTTPD (Apache/Nginx) to connect to network

```bash
sudo setsebool -P httpd_can_network_connect on
```

### Example: Allow HTTPD to read user content

```bash
sudo setsebool -P httpd_enable_homedirs on
```

---

## 7. Troubleshooting SELinux Issues

### Check audit logs

Violations are logged in `/var/log/audit/audit.log`.
Search for denials:

```bash
sudo ausearch -m avc -ts recent
```

Or with `grep`:

```bash
sudo grep "denied" /var/log/audit/audit.log
```

### Generate human-readable reports

Install `setroubleshoot`:

```bash
sudo dnf install -y setroubleshoot
```

Then run:

```bash
sudo sealert -a /var/log/audit/audit.log
```

This gives plain-English suggestions like:

> "To allow httpd to connect to the network, run: setsebool -P httpd\_can\_network\_connect 1"

---

## 8. Best Practices

* **Don’t disable SELinux unless necessary.** Instead, adjust contexts or booleans.
* Use **permissive mode** temporarily when debugging.
* Always check logs before changing policies.
* For web servers (Nginx/Apache), common fixes involve:

  * Correcting file contexts (`httpd_sys_content_t`)
  * Enabling booleans (`httpd_can_network_connect`)

---

# 🔹 Quick Reference Summary

* **Check status:** `getenforce` / `sestatus`
* **Temporary mode change:** `setenforce 0|1`
* **Permanent change:** Edit `/etc/selinux/config` → reboot
* **Change file context (perm):**

  ```bash
  semanage fcontext -a -t httpd_sys_content_t "/var/www/mysite(/.*)?"
  restorecon -Rv /var/www/mysite
  ```
* **Change SELinux boolean (perm):**

  ```bash
  setsebool -P httpd_can_network_connect on
  ```

---

✅ With this, you can confidently **enable, disable, and manage SELinux** on Rocky Linux, plus troubleshoot issues without just turning it off.

---

Do you want me to also create a **side-by-side cheat sheet** (like the 403 one) for SELinux — with quick commands for **enabling/disabling, file contexts, and booleans** — so you can reference it quickly while working?
