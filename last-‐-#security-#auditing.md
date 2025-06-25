
# 🧑‍💻 Linux `last` Command Tutorial

The `last` command in Linux displays a list of the most recent user login sessions. It reads from the `/var/log/wtmp` file and is a valuable tool for system administrators to monitor user activity, troubleshoot issues, and audit system access.

---

## 📦 Installation

Most Linux distributions include `last` by default as part of the `util-linux` package. If it's missing:

**Debian/Ubuntu:**
```bash
sudo apt install util-linux
```

**Red Hat/CentOS/Fedora:**
```bash
sudo dnf install util-linux
```

---

## 🧰 Basic Syntax

```bash
last [options] [username...] [tty...]
```

- **username**: Show login history for a specific user.
- **tty**: Filter by terminal (e.g., `tty1`, `pts/0`).
- **options**: Modify output behavior.

---

## 🔧 Common Options

| Option | Description |
|--------|-------------|
| `-n <num>` | Show only the last `<num>` entries |
| `-R`       | Omit the hostname field |
| `-F`       | Show full login and logout timestamps |
| `-a`       | Display hostname in the last column |
| `-s <time>`| Show entries since a specific time |
| `-t <time>`| Show entries until a specific time |
| `-x`       | Show system shutdowns, reboots, and runlevel changes |
| `-f <file>`| Use an alternate log file instead of `/var/log/wtmp` |

---

## 🧪 Examples

### 1. Show all recent logins
```bash
last
```

### 2. Show the last 5 login sessions
```bash
last -n 5
```

### 3. Show login history for a specific user
```bash
last alice
```

### 4. Show full login/logout timestamps
```bash
last -F
```

### 5. Show logins from yesterday to today
```bash
last -s yesterday -t today
```

### 6. Show system reboots and shutdowns
```bash
last -x
```

### 7. Hide hostnames in output
```bash
last -R
```

### 8. Use a custom log file
```bash
last -f /path/to/custom/wtmp
```

---

## 🧠 Understanding the Output

Each line typically includes:
- **Username**
- **Terminal** (e.g., `pts/0`)
- **Remote host/IP**
- **Login time**
- **Logout time or "still logged in"**
- **Session duration**

Example:
```
alice   pts/0        192.168.1.10  Mon Jun 24 10:12 - 11:45  (01:33)
```

---

## 📚 References

- [GeeksforGeeks: last command in Linux](https://www.geeksforgeeks.org/linux-unix/last-command-in-linux-with-examples/)
- [HowtoForge: Linux last Command Tutorial](https://www.howtoforge.com/linux-last-command/)
- [Baeldung: Linux last Command](https://www.baeldung.com/linux/last-command)
- [Linuxize: last Command in Linux](https://linuxize.com/post/last-command-in-linux/)
- [man7.org: last(1) Manual Page](https://man7.org/linux/man-pages/man1/last.1.html)

---

## 🧭 Pro Tips

- Use `last reboot` to see system reboot history.
- Combine with `grep` to filter specific patterns:
  ```bash
  last | grep pts/1
  ```
- Use `lastb` to view failed login attempts (reads `/var/log/btmp`).

---

Happy auditing! 🔍
```

Let me know if you'd like a version that includes `lastlog` or `who` for comparison!
