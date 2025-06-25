
# 💽 Linux `fdisk` Command Tutorial

The `fdisk` command is a powerful, interactive utility used to create, delete, and manage disk partitions on Linux systems. It's primarily used for MBR (Master Boot Record) partition tables, though it can also handle GPT in some cases.

> ⚠️ Use with caution — improper use can result in data loss.

---

## 🧰 Basic Syntax

```bash
sudo fdisk [options] [device]
```

- **device**: The disk device to operate on (e.g., `/dev/sda`, `/dev/nvme0n1`)
- **options**: Optional flags like `-l` to list partitions

---

## 🔧 Common Options

| Option | Description |
|--------|-------------|
| `-l`   | List partition tables for all or specified devices |
| `-s`   | Show size of a partition in blocks |
| `-u`   | Display sizes in sectors instead of cylinders |
| `-b`   | Specify sector size (512, 1024, 2048, 4096) |
| `-h`   | Show help message |
| `-v`   | Show version info |

---

## 🧪 Examples

### 1. List All Partitions
```bash
sudo fdisk -l
```

### 2. List Partitions on a Specific Disk
```bash
sudo fdisk -l /dev/sda
```

### 3. Start Partitioning a Disk
```bash
sudo fdisk /dev/sdb
```
This opens an interactive prompt. Type `m` for help.

### 4. Create a New Partition
Inside the interactive prompt:
```text
Command (m for help): n
```
Then follow the prompts to choose:
- Partition type (`p` for primary, `e` for extended)
- Partition number
- First and last sectors (or size like `+10G`)

### 5. Delete a Partition
```text
Command (m for help): d
```
Then enter the partition number to delete.

### 6. Write Changes to Disk
```text
Command (m for help): w
```
This saves changes and exits.

### 7. Quit Without Saving
```text
Command (m for help): q
```

---

## 🧠 Tips

- Use `g` to create a new GPT partition table.
- Use `o` to create a new MBR partition table.
- Use `t` to change a partition type (e.g., to Linux swap).
- Use `p` to print the current partition table.
- After creating partitions, format them using `mkfs` or `mkswap`.

---

## 📚 References

- [Linuxize: fdisk Command in Linux](https://linuxize.com/post/fdisk-command-in-linux/)
- [GeeksforGeeks: fdisk Command with Examples](https://www.geeksforgeeks.org/linux-unix/fdisk-command-in-linux-with-examples/)
- [CommandMasters: fdisk Tutorial](https://commandmasters.com/commands/fdisk-linux/)
- [man7.org: fdisk Manual Page](https://www.man7.org/linux/man-pages/man8/fdisk.8.html)

---

## ⚠️ Final Note

Always back up your data before modifying disk partitions. For modern systems using GPT, consider using `gdisk` or `parted` instead of `fdisk`.

---

Happy partitioning! 🧩
```

Let me know if you'd like a version that includes screenshots or a comparison with `parted` and `lsblk`.