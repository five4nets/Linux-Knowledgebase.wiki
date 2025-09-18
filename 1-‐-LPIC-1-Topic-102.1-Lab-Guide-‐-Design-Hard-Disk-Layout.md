Excellent — let’s turn **LPIC-1 Topic 102.1: Design Hard Disk Layout** into a **full lab guide** with **hands-on commands** you can follow. This will simulate real exam objectives while also teaching you production-grade disk management.

---

# 🧑‍💻 Lab Guide – LPIC-1 102.1 “Design Hard Disk Layout”

## 🖥️ Prerequisites

* A VM (VirtualBox, VMware, KVM, or cloud VM where you can attach multiple disks).
* At least **2 disks**:

  * Disk A: `20 GB` (for OS)
  * Disk B: `10 GB` (for experiments: `/home`, `/var`, swap, LVM).
* Linux ISO (Ubuntu Server, Debian, or CentOS/Rocky Linux).

---

## Step 1: Manual Partitioning During Installation

1. Boot installer → choose **Manual Partitioning**.
2. Create partitions on Disk A (`/dev/sda`):

   * `/boot` → 1 GB (ext4)
   * `swap` → 2 GB (adjust per your RAM)
   * `/` → 17 GB (ext4)
3. Finish installation → reboot.

✅ You now have a system with separate `/boot`, `/`, and `swap`.

Check:

```bash
lsblk
cat /etc/fstab
```

---

## Step 2: Add & Partition Second Disk

Attach a second disk (`/dev/sdb`). Partition with **fdisk**:

```bash
sudo fdisk /dev/sdb
```

Inside `fdisk`:

* `n` → new partition (e.g. `/dev/sdb1`, 10G).
* `w` → write changes.

Format & mount as `/home`:

```bash
sudo mkfs.ext4 /dev/sdb1
sudo mkdir /home
sudo mount /dev/sdb1 /home
```

Make permanent:

```bash
echo "/dev/sdb1  /home  ext4  defaults  0  2" | sudo tee -a /etc/fstab
```

✅ You’ve isolated `/home` for user data.

---

## Step 3: Add Separate `/var` Partition

Repeat for `/var`:

```bash
sudo mkdir /var
sudo fdisk /dev/sdb   # create /dev/sdb2
sudo mkfs.ext4 /dev/sdb2
sudo mount /dev/sdb2 /var
echo "/dev/sdb2  /var  ext4  defaults  0  2" | sudo tee -a /etc/fstab
```

✅ Now logs and services won’t fill root partition.

---

## Step 4: Experiment with Swap

Create a swapfile:

```bash
sudo fallocate -l 1G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

Check:

```bash
swapon --show
free -h
```

Make permanent:

```bash
echo "/swapfile none swap sw 0 0" | sudo tee -a /etc/fstab
```

✅ You understand both swap partitions and swapfiles.

---

## Step 5: LVM Basics

1. Install LVM tools:

```bash
sudo apt install lvm2   # Debian/Ubuntu
# or
sudo yum install lvm2   # CentOS/Rocky
```

2. Create LVM layout:

```bash
sudo pvcreate /dev/sdb3
sudo vgcreate vgdata /dev/sdb3
sudo lvcreate -L 5G -n lv_home vgdata
sudo mkfs.ext4 /dev/vgdata/lv_home
sudo mount /dev/vgdata/lv_home /mnt
```

3. Resize LVM (simulate growth):

```bash
sudo lvextend -L +2G /dev/vgdata/lv_home
sudo resize2fs /dev/vgdata/lv_home
```

✅ Now you can grow partitions dynamically.

---

## Step 6: UEFI vs BIOS `/boot`

Check boot mode:

```bash
[ -d /sys/firmware/efi ] && echo "UEFI" || echo "BIOS"
```

* If **UEFI** → must have EFI System Partition (`/boot/efi`, FAT32).
* If **BIOS** → `/boot` can be standard ext4.

---

## Step 7: Simulate Failures & Recovery

1. Fill `/var` with dummy files:

```bash
sudo fallocate -l 1G /var/bigfile
```

2. Observe system logs complaining about disk usage:

```bash
df -h
```

3. Delete and recover:

```bash
sudo rm /var/bigfile
```

✅ You’ve practiced handling disk full scenarios.

---

# 📝 Deliverables

By the end, you should have:

1. Screenshots or `lsblk` outputs showing multiple partitions.
2. An `/etc/fstab` file with `/boot`, `/`, `/home`, `/var`, and swap.
3. An LVM setup where you resized a logical volume.
4. Notes on BIOS vs UEFI boot requirements.
5. A short write-up comparing at least 3 layouts:

   * Desktop workstation.
   * Database server.
   * Web server.

---

# 🔥 Optional Challenges

* Use **XFS** or **Btrfs** instead of ext4 for `/var`.
* Create **encrypted LVM** with `cryptsetup`.
* Configure automatic monitoring with `df` + cronjob alerts.

---

👉 Would you like me to also package this into a **ready-to-use Vagrantfile** (so you can spin up a lab VM with extra disks in one command)?

Perfect ✅ — let’s make this lab reproducible with a **Vagrantfile** that spins up a VM with **two disks** so you can practice partitioning, swap, and LVM without manual VM setup.

---

# 📦 Vagrantfile for LPIC-1 Topic 102.1 Lab

Create a file called `Vagrantfile` in your lab directory:

```ruby
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Base box (choose distro — Ubuntu here, but you can use CentOS/Rocky)
  config.vm.box = "ubuntu/focal64"

  # VM settings
  config.vm.hostname = "lpic-disklab"
  config.vm.provider "virtualbox" do |vb|
    vb.name = "LPIC-1021-DiskLab"
    vb.cpus = 2
    vb.memory = 2048
  end

  # Primary disk is provided by the box (20GB by default).
  # Add an extra 10GB disk for experiments.
  config.vm.provider "virtualbox" do |vb|
    unless File.exist?("disk2.vdi")
      vb.customize ['createhd', '--filename', 'disk2.vdi', '--size', 10240] # 10GB
    end
    vb.customize ['storageattach', :id,
                  '--storagectl', 'SATA Controller',
                  '--port', 1,
                  '--device', 0,
                  '--type', 'hdd',
                  '--medium', 'disk2.vdi']
  end

  # Provisioner: install LVM2 for labs
  config.vm.provision "shell", inline: <<-SHELL
    sudo apt-get update -y
    sudo apt-get install -y lvm2 parted
  SHELL
end
```

---

# 🚀 How to Run

1. Save the file as `Vagrantfile`.
2. In the same directory, run:

   ```bash
   vagrant up
   vagrant ssh
   ```
3. Inside the VM, check your disks:

   ```bash
   lsblk
   ```

   You should see:

   * `/dev/sda` → OS disk (\~20GB).
   * `/dev/sdb` → extra 10GB lab disk.

---

# 🧪 What You Can Do in This VM

* Use `fdisk /dev/sdb` or `parted /dev/sdb` to create partitions.
* Practice mounting `/home`, `/var`, and creating swap.
* Set up and resize LVM volumes (`pvcreate`, `vgcreate`, `lvcreate`).
* Experiment with filesystems: `mkfs.ext4`, `mkfs.xfs`, `mkfs.btrfs`.
* Simulate full partitions with `fallocate`.
* Explore `/etc/fstab` persistence.

---

# 🔥 Optional Enhancements

* Add a **third disk** (`disk3.vdi`) to simulate LVM with multiple PVs.
* Use **synced folders** to keep your lab notes inside `~/lpic-1021-lab`.
* Swap the base box to `rockylinux/9` if you want RPM-based practice.

---

👉 Do you want me to also create a **step-by-step lab workbook** (Markdown file) that lives inside the Vagrant project so you can track progress and commands while working in the VM?


