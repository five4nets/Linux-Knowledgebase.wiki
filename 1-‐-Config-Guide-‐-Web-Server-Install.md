Perfect — let’s tailor this for **Rocky Linux** specifically. I’ll walk you through the **Nginx installation**, **configuration**, **troubleshooting**, and then provide a simple **dynamic HTML/JavaScript index.html** that shows the current **Eastern Standard Time** and a **time-based greeting**.

---

# 🔹 How to Install Nginx on Rocky Linux (Step by Step)

## 1. Update System

First, make sure your system packages are up to date:

```bash
sudo dnf update -y
```

---

## 2. Install Nginx

Rocky Linux includes Nginx in the default repositories.

```bash
# Install nginx
sudo dnf install -y nginx

# Enable it to start at boot
sudo systemctl enable nginx

# Start nginx now
sudo systemctl start nginx

# Check status
systemctl status nginx
```

If successful, you should see **“active (running)”**.

---

## 3. Configure Firewall

If you have `firewalld` running, allow HTTP/HTTPS traffic.

```bash
# Allow HTTP
sudo firewall-cmd --zone=public --add-service=http --permanent

# Allow HTTPS
sudo firewall-cmd --zone=public --add-service=https --permanent

# Reload firewall rules
sudo firewall-cmd --reload
```

---

## 4. Verify Installation

Open your browser and go to:

```
http://<your-server-ip>
```

Or test with `curl`:

```bash
curl -I http://localhost
```

You should see a **200 OK** response.

---

## 5. Create a Custom Website

By default, Nginx serves files from `/usr/share/nginx/html`.
Let’s create our own site.

```bash
sudo mkdir -p /var/www/mysite
sudo nano /var/www/mysite/index.html
```

Paste the following HTML/JavaScript code:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Nginx Test Page</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f4f4f9;
            text-align: center;
            margin-top: 15%;
            color: #333;
        }
        h1 {
            font-size: 3em;
        }
        p {
            font-size: 1.5em;
        }
    </style>
</head>
<body>
    <h1 id="greeting"></h1>
    <p id="datetime"></p>

    <script>
        function updatePage() {
            // Get current UTC time and convert to Eastern Time (EST/EDT)
            const now = new Date();
            // Eastern offset: -5 hours (EST), -4 hours (EDT). We'll assume ET auto-adjusts.
            const est = new Date(now.toLocaleString("en-US", { timeZone: "America/New_York" }));

            const hours = est.getHours();
            const minutes = est.getMinutes().toString().padStart(2, '0');
            const seconds = est.getSeconds().toString().padStart(2, '0');

            // Greeting logic
            let greeting = "Good evening";
            if (hours < 12) {
                greeting = "Good morning";
            } else if (hours < 18) {
                greeting = "Good afternoon";
            }

            // Update HTML
            document.getElementById("greeting").textContent = greeting + "!";
            document.getElementById("datetime").textContent =
                `Current Eastern Time: ${est.toDateString()} ${hours}:${minutes}:${seconds}`;
        }

        // Update every second
        setInterval(updatePage, 1000);
        updatePage();
    </script>
</body>
</html>
```

---

## 6. Point Nginx to the New Web Root

Edit the default config:

```bash
sudo nano /etc/nginx/nginx.conf
```

Find the `server { ... }` block and change:

```nginx
root /var/www/mysite;
index index.html;
```

Save, then test configuration:

```bash
sudo nginx -t
```

If no errors:

```bash
sudo systemctl reload nginx
```

Now visit your server in a browser and you’ll see:

* A greeting: “Good morning / Good afternoon / Good evening”
* The **live current date & time in Eastern Time**

---

# 🔹 Troubleshooting Tips

### ✅ Nginx won’t start

Check for syntax errors:

```bash
sudo nginx -t
```

If config errors are reported, fix them and retry:

```bash
sudo systemctl restart nginx
```

---

### ✅ Port already in use

If port `80` is taken:

```bash
sudo ss -tulpn | grep :80
```

If Apache (`httpd`) is running:

```bash
sudo systemctl stop httpd
sudo systemctl disable httpd
```

---

### ✅ Firewall issues

Make sure `firewalld` allows HTTP/HTTPS:

```bash
sudo firewall-cmd --list-all
```

If not, re-run the firewall rules from step 3.

---

### ✅ SELinux blocking web content

Rocky Linux has SELinux enabled by default. If Nginx can’t read files:

```bash
sudo chcon -Rt httpd_sys_content_t /var/www/mysite
```

---

### ✅ Logs

* Error log: `/var/log/nginx/error.log`
* Access log: `/var/log/nginx/access.log`

Check errors after changes.

---

✅ You now have Nginx running on **Rocky Linux** with a **dynamic greeting page**!

---

Would you like me to also show you how to set this up with **HTTPS using Let’s Encrypt (Certbot)** so the site is secure, or keep it just HTTP for now?

Good question 👍 — a **403 Forbidden** error in Nginx after setting up your custom site usually means **permissions or misconfiguration**. Let’s go step by step for Rocky Linux.

---

# 🔹 Troubleshooting 403 Forbidden in Nginx on Rocky Linux

### 1. Check Nginx config points to the right directory

Open your config:

```bash
sudo nano /etc/nginx/nginx.conf
```

(or `/etc/nginx/conf.d/*.conf` if you made a new file)

Make sure inside the `server {}` block you have:

```nginx
root /var/www/mysite;
index index.html;
```

✅ Common mistake:
If you left the default `root /usr/share/nginx/html;` but put files in `/var/www/mysite`, Nginx will throw **403**.

---

### 2. Verify index.html exists

Check:

```bash
ls -l /var/www/mysite
```

Expected:

```
-rw-r--r--  1 root root  1234 Sep 15  index.html
```

If `index.html` is missing or named incorrectly (`Index.html` vs `index.html`), Nginx returns 403.

---

### 3. Fix file & directory permissions

Nginx runs as the **`nginx`** user on Rocky Linux. Make sure it can read the files.

```bash
sudo chown -R nginx:nginx /var/www/mysite
sudo chmod -R 755 /var/www/mysite
```

Explanation:

* `755` on directories means owner can write, everyone else can read/execute (traverse).
* `644` on files (default under `755`) means readable by everyone.

---

### 4. Check SELinux (very common on Rocky Linux)

SELinux may block Nginx from serving files outside `/usr/share/nginx/html`.

Check if it’s in **enforcing** mode:

```bash
getenforce
```

If it says `Enforcing`, apply the right context:

```bash
sudo chcon -Rt httpd_sys_content_t /var/www/mysite
```

For permanent fix:

```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/var/www/mysite(/.*)?"
sudo restorecon -Rv /var/www/mysite
```

---

### 5. Test Nginx config

Always run:

```bash
sudo nginx -t
```

If syntax is OK, reload:

```bash
sudo systemctl reload nginx
```

---

### 6. Check Logs

If the above doesn’t solve it, check logs:

```bash
sudo tail -n 20 /var/log/nginx/error.log
```

Look for lines like:

* `Permission denied` → permissions or SELinux issue
* `No index file` → missing index.html
* `Access forbidden by rule` → misconfigured `location {}` block

---

# 🔹 Quick Fix Checklist

If you’re in a hurry, run this sequence to fix 90% of 403 errors on Rocky Linux:

```bash
# Ensure ownership
sudo chown -R nginx:nginx /var/www/mysite

# Correct permissions
sudo chmod -R 755 /var/www/mysite

# Fix SELinux
sudo chcon -Rt httpd_sys_content_t /var/www/mysite
```

Then reload:

```bash
sudo systemctl reload nginx
```

---

👉 Would you like me to also give you a **troubleshooting decision tree** (yes/no flow) that you can follow step by step when you hit a 403 in Nginx? It can be a quick reference without reading long explanations.
Perfect 👍 Here’s a **step-by-step troubleshooting decision tree** you can follow whenever you hit a **403 Forbidden** in Nginx on Rocky Linux:

---

# 🔹 Nginx 403 Forbidden Troubleshooting Decision Tree (Rocky Linux)

### 1️⃣ Is Nginx pointing to the correct directory?

```bash
grep root /etc/nginx/nginx.conf /etc/nginx/conf.d/*.conf
```

* **No →** Update `root` to the right path (e.g. `/var/www/mysite`) → `nginx -t && systemctl reload nginx`
* **Yes →** Continue

---

### 2️⃣ Does `index.html` exist in that directory?

```bash
ls -l /var/www/mysite/index.html
```

* **No →** Create `index.html` → `echo "<h1>Hello</h1>" > /var/www/mysite/index.html`
* **Yes →** Continue

---

### 3️⃣ Do permissions allow reading?

```bash
ls -ld /var/www/mysite
ls -l /var/www/mysite/index.html
```

* Directories should be `755`
* Files should be `644`
* **Fix →**

  ```bash
  sudo chmod -R 755 /var/www/mysite
  sudo chmod 644 /var/www/mysite/index.html
  ```

---

### 4️⃣ Does Nginx own (or at least read) the files?

```bash
ls -l /var/www/mysite
```

* Owner should be `nginx` (on Rocky Linux)
* **Fix →**

  ```bash
  sudo chown -R nginx:nginx /var/www/mysite
  ```

---

### 5️⃣ Is SELinux blocking access?

Check:

```bash
getenforce
```

* If `Enforcing` → Temporarily test:

  ```bash
  sudo setenforce 0
  ```

  If site works → SELinux context issue.
* **Fix permanently →**

  ```bash
  sudo chcon -Rt httpd_sys_content_t /var/www/mysite
  sudo semanage fcontext -a -t httpd_sys_content_t "/var/www/mysite(/.*)?"
  sudo restorecon -Rv /var/www/mysite
  ```

---

### 6️⃣ Check Nginx config syntax

```bash
sudo nginx -t
```

* Errors? → Fix them.
* No errors → Continue

---

### 7️⃣ Check logs for clues

```bash
sudo tail -n 20 /var/log/nginx/error.log
```

* **Permission denied** → Permissions or SELinux
* **No index file** → Wrong/missing index.html
* **Access forbidden by rule** → Misconfigured `location {}` block

---

✅ If you reach this step and still see 403 → likely a **misconfigured server block** or **conflicting default config**. Try disabling the default config:

```bash
sudo mv /etc/nginx/conf.d/default.conf /etc/nginx/conf.d/default.conf.disabled
sudo systemctl reload nginx
```

---


