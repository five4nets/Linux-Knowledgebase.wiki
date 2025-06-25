




# 📦 Linux `mount` Command Tutorial

The `mount` command in Linux is used to attach file systems (like partitions, USB drives, ISO images, or network shares) to the system's directory tree, making them accessible to users and applications.

---

## 🧰 Basic Syntax

```bash
sudo mount [OPTIONS] <DEVICE> <MOUNT_POINT>
```

- `<DEVICE>`: The block device or file system (e.g., `/dev/sdb1`, `image.iso`)
- `<MOUNT_POINT>`: The directory where the device will be mounted
- `OPTIONS`: Optional flags to modify behavior

---

## 🔧 Common Options

| Option       | Description |
|--------------|-------------|
| `-t <type>`  | Specify file system type (e.g., `ext4`, `vfat`, `ntfs`) |
| `-o <opts>`  | Mount options (e.g., `ro`, `rw`, `loop`, `noexec`) |
| `-a`         | Mount all file systems in `/etc/fstab` |
| `-l`         | List all mounted file systems |
| `--bind`     | Bind a directory to another location |

---

## 🧪 Examples

### 1. View All Mounted File Systems
```bash
mount
```

### 2. Mount a USB Drive
```bash
sudo mount /dev/sdb1 /mnt/usb
```

### 3. Mount with File System Type
```bash
sudo mount -t vfat /dev/sdb1 /mnt/usb
```

### 4. Mount an ISO File
```bash
sudo mount -o loop image.iso /mnt/iso
```

### 5. Mount Read-Only
```bash
sudo mount -o ro /dev/sdb1 /mnt/usb
```

### 6. Bind Mount a Directory
```bash
sudo mount --bind /var/log /mnt/logs
```

### 7. Mount All from `/etc/fstab`
```bash
sudo mount -a
```

---

## 📁 Unmounting

To unmount a file system:

```bash
sudo umount /mnt/usb
```

If the device is busy, use:

```bash
sudo fuser -vm /mnt/usb
```

To force unmount (use with caution):

```bash
sudo umount -l /mnt/usb
```

---

## 🧠 Tips

- Use `lsblk` or `blkid` to identify devices.
- Mount points must exist before mounting (use `mkdir` to create them).
- Use `/etc/fstab` for persistent mounts across reboots.

---

## 📚 References

- [GeeksforGeeks: mount Command in Linux](https://www.geeksforgeeks.org/mount-command-in-linux-with-examples/)
- [LinuxConfig: mount Command Tutorial](https://linuxconfig.org/mount)
- [PhoenixNAP: Linux mount Command with Examples](https://phoenixnap.com/kb/linux-mount-command)
- [man7.org: mount(8) Manual Page](https://www.man7.org/linux/man-pages/man8/mount.8.html)

---

Happy mounting! 🧷
```

Let me know if you'd like a version that includes `fstab` configuration or network file system (NFS) examples!
