
# 🔍 Linux `lsblk` Command Tutorial

The `lsblk` (list block devices) command is a powerful utility in Linux used to display information about block devices such as hard drives, SSDs, USB drives, and their partitions. It’s especially useful for system administrators and anyone managing storage devices.

---

## 🧰 Basic Syntax

```bash
lsblk [OPTIONS] [DEVICE...]
```

- **DEVICE**: Optional. Specify a device like `/dev/sda` to limit output.
- **OPTIONS**: Flags to customize the output.

---

## 📦 Installation

`lsblk` is part of the `util-linux` package, which is pre-installed on most Linux distributions. If needed:

**Debian/Ubuntu:**
```bash
sudo apt install util-linux
```

**Red Hat/CentOS/Fedora:**
```bash
sudo dnf install util-linux
```

---

## 🔧 Common Options

| Option | Description |
|--------|-------------|
| `-a`   | Show all devices, including empty ones |
| `-b`   | Show sizes in bytes |
| `-d`   | Show only top-level devices (no partitions) |
| `-f`   | Show filesystem info (LABEL, UUID, etc.) |
| `-m`   | Show device owner, group, and permissions |
| `-o`   | Customize output columns |
| `-t`   | Display devices in a tree-like format |
| `-n`   | Suppress column headers |
| `-J`   | Output in JSON format |
| `-x`   | Sort output by specified column |

---

## 🧪 Examples

### 1. List All Block Devices
```bash
lsblk
```

### 2. Include Empty Devices
```bash
lsblk -a
```

### 3. Show Filesystem Info
```bash
lsblk -f
```

### 4. Show Only Top-Level Devices
```bash
lsblk -d
```

### 5. Display in Tree Format
```bash
lsblk -t
```

### 6. Show Device Permissions
```bash
lsblk -m
```

### 7. Customize Output Columns
```bash
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT
```

### 8. Show Info for a Specific Device
```bash
lsblk /dev/sda
```

### 9. Output in JSON Format
```bash
lsblk -J
```

---

## 🧠 Tips

- Combine with `grep` to filter output:
  ```bash
  lsblk | grep sda
  ```
- Use `lsblk -f` before mounting a device to check its filesystem and label.
- Use `lsblk -o +UUID` to include UUIDs in the output.

---

## 📚 References

- [Linux Handbook: lsblk Command Examples](https://linuxhandbook.com/lsblk-command/)
- [GeeksforGeeks: lsblk Command in Linux](https://www.geeksforgeeks.org/linux-unix/lsblk-command-in-linux-with-examples/)
- [HowtoForge: lsblk Tutorial](https://www.howtoforge.com/linux-lsblk-command/)
- [man7.org: lsblk Manual Page](https://www.man7.org/linux/man-pages/man8/lsblk.8.html)

---

Happy device exploring! 🧭
```

Let me know if you'd like a version that includes visual diagrams or integrates with `udevadm` for deeper device insights!