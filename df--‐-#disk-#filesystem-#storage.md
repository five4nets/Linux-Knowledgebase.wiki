<html><head></head><body><p>Below is a <strong>comprehensive, in-depth tutorial on the Linux <code inline="">df</code> command</strong>, including concepts, flags, examples, best practices, and troubleshooting tips. This guide is designed for beginners and intermediate Linux users, but it also includes advanced usage patterns helpful in professional environments.</p>
<hr>
<h1>🧰 <strong>Linux <code inline="">df</code> Command — Complete Tutorial</strong></h1>
<p>The <code inline="">df</code> command (short for <strong>disk free</strong>) is a built-in Linux utility used to report the amount of disk space <strong>used</strong> and <strong>available</strong> on mounted filesystems. It is one of the first commands system administrators use when diagnosing storage issues or checking disk capacity.</p>
<hr>
<h1>📌 <strong>1. What <code inline="">df</code> Actually Reports</strong></h1>
<p><code inline="">df</code> does <strong>not</strong> show free disk space per directory or file. It reports information <strong>per filesystem</strong>, such as:</p>
<ul>
<li>
<p>Total size</p>
</li>
<li>
<p>Space used</p>
</li>
<li>
<p>Space available to non-root users</p>
</li>
<li>
<p>Percentage used</p>
</li>
<li>
<p>Mount point</p>
</li>
</ul>
<p>It reads metrics directly from the filesystem metadata, not by scanning individual files.</p>
<hr>
<h1>📌 <strong>2. Basic Syntax</strong></h1>
<pre><code class="language-bash">df [options] [file]
</code></pre>
<p>If run with no arguments, it displays all mounted filesystems.</p>
<hr>
<h1>📌 <strong>3. Basic Usage</strong></h1>
<h3>✔ Example: Show all mounted filesystems</h3>
<pre><code class="language-bash">df
</code></pre>
<p>You’ll see output similar to:</p>
<pre><code>Filesystem     1K-blocks     Used Available Use% Mounted on
/dev/sda2       20511356 10523612   8929456  55% /
tmpfs             812384        0    812384   0% /dev/shm
/dev/sda1         523248    11344    500904   3% /boot/efi
</code></pre>
<h3>Columns Explained</h3>

Column | Meaning
-- | --
Filesystem | Device or virtual FS
1K-blocks | Total filesystem size in 1K blocks
Used | Disk space currently used
Available | Disk space available to unprivileged users
Use% | Percent used (Used ÷ Total)
Mounted on | Mount point of filesystem


<hr>
<h1>🎉 <strong>Final Notes</strong></h1>
<p>The <code inline="">df</code> command is essential for:</p>
<ul>
<li>
<p>Monitoring system health</p>
</li>
<li>
<p>Debugging performance issues</p>
</li>
<li>
<p>Preventing system crashes</p>
</li>
<li>
<p>Writing monitoring scripts</p>
</li>
<li>
<p>Managing large-scale Linux environments</p>
</li>
</ul>
<p>Once you combine <code inline="">df</code> with other commands like <code inline="">du</code>, <code inline="">sort</code>, and <code inline="">awk</code>, it becomes a powerful diagnostic tool.</p>
<hr>

Below are **several practical, ready-to-run scripts** that alert you when disk usage exceeds a threshold. They cover email alerts, syslog alerts, desktop notifications, and Slack/webhook-based alerts.

All examples use `df -h` or `df -P` for consistent parsing and are compatible with **bash**, **cron**, and typical Linux distributions.

---

# ✅ **Script 1 — Simple Email Alert (mail command)**

### 📄 `disk_alert.sh`

```bash
#!/bin/bash

# Threshold percentage (no % sign)
THRESHOLD=80
EMAIL="admin@example.com"

# Loop through each filesystem (excluding tmpfs & devtmpfs)
df -P -x tmpfs -x devtmpfs | tail -n +2 | while read -r FS SIZE USED AVAIL PERCENT MOUNT
do
    USEP=${PERCENT%\%}

    if [ "$USEP" -ge "$THRESHOLD" ]; then
        echo -e "Warning: $FS mounted on $MOUNT is at ${PERCENT} usage." \
        | mail -s "Disk Space Alert: $MOUNT at $PERCENT" "$EMAIL"
    fi
done
```

### Run:

```bash
chmod +x disk_alert.sh
./disk_alert.sh
```

### Cron entry (runs every hour):

```bash
0 * * * * /path/to/disk_alert.sh
```

---

# ✅ **Script 2 — Syslog Alerts Only (no email needed)**

Logs a warning to `/var/log/syslog` or `/var/log/messages`:

```bash
#!/bin/bash
THRESHOLD=90

df -P | tail -n +2 | while read FS SIZE USED AVAIL PERCENT MOUNT
do
    USEP=${PERCENT%\%}

    if (( USEP >= THRESHOLD )); then
        logger -p user.warn "Disk Alert: $MOUNT is at $USEP% usage."
    fi
done
```

Check logs:

```bash
grep "Disk Alert" /var/log/syslog
```

---

# ✅ **Script 3 — Slack/Webhook Alert**

Works with Slack Incoming Webhooks or any generic webhook.

### 📄 `disk_alert_slack.sh`

```bash
#!/bin/bash

THRESHOLD=85
WEBHOOK_URL="https://hooks.slack.com/services/XXXX/YYYY/ZZZZ"

df -P -x tmpfs -x devtmpfs | tail -n +2 | while read FS SIZE USED AVAIL PERCENT MOUNT
do
    USEP=${PERCENT%\%}

    if [ "$USEP" -ge "$THRESHOLD" ]; then
        MESSAGE="⚠ *Disk Alert* — Filesystem $MOUNT is at *$USEP%* usage"
        
        curl -X POST -H 'Content-type: application/json' \
            --data "{\"text\": \"$MESSAGE\"}" \
            "$WEBHOOK_URL"
    fi
done
```

---

# ✅ **Script 4 — Desktop Notification (Ubuntu, GNOME, KDE)**

If you're on a workstation, this uses `notify-send`.

```bash
#!/bin/bash

THRESHOLD=75

df -h --output=pcent,target | tail -n +2 | while read PERCENT MOUNT
do
    USEP=${PERCENT%\%}

    if [ "$USEP" -ge "$THRESHOLD" ]; then
        notify-send "Disk Alert" "Filesystem $MOUNT is at $PERCENT"
    fi
done
```

Requires libnotify:

```bash
sudo apt install libnotify-bin
```

---

# ✅ **Script 5 — Log + Email + Detailed Report**

This is a **professional-grade alert script** used on servers.

### 📄 `disk_monitor.sh`

```bash
#!/bin/bash

THRESHOLD=80
EMAIL="admin@example.com"
HOST=$(hostname)
DATE=$(date)

TMPFILE=$(mktemp)

{
    echo "Disk Usage Alert on $HOST"
    echo "Date: $DATE"
    echo
    echo "Threshold: $THRESHOLD%"
    echo
    echo "Filesystem report:"
    echo "-----------------------------------------"
} > "$TMPFILE"

ALERT=0

df -hP -x tmpfs -x devtmpfs | tail -n +2 | while read FS SIZE USED AVAIL PERCENT MOUNT
do
    USEP=${PERCENT%\%}

    if [ "$USEP" -ge "$THRESHOLD" ]; then
        ALERT=1
        echo "$FS ($MOUNT) is at $PERCENT usage." >> "$TMPFILE"
    fi
done

if [ "$ALERT" -eq 1 ]; then
    mail -s "Disk Alert on $HOST" "$EMAIL" < "$TMPFILE"
fi

rm -f "$TMPFILE"
```

---

# ✅ **Script 6 — Logging JSON Output (for monitoring tools)**

Useful if you want to integrate with Splunk, Elastic, or Prometheus exporters.

```bash
#!/bin/bash
THRESHOLD=85

df -P -x tmpfs -x devtmpfs | tail -n +2 | while read FS SIZE USED AVAIL PERCENT MOUNT
do
    USEP=${PERCENT%\%}

    JSON="{\"filesystem\":\"$FS\",\"mount\":\"$MOUNT\",\"percent\":$USEP}"

    if [ "$USEP" -ge "$THRESHOLD" ]; then
        echo "$JSON" >> /var/log/disk_alerts.json
    fi
done
```

---




