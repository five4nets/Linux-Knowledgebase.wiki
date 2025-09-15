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
