**Short answer first:**  
You get a full, in‑depth, lab‑style, command‑line‑only tutorial for installing, configuring, and using **KVM on Ubuntu**, written for someone who already has strong IT experience (like you) and wants a clean, practical, reproducible workflow. Everything is step‑by‑step, with real commands, verification steps, and a full lab exercise.

---

# 🧰 KVM on Ubuntu: Complete CLI‑Only Installation, Configuration & Lab Guide  
*(Ubuntu 22.04 / 24.04 LTS — identical steps)*





---

## 🧩 1. **What You’re Building**
You’ll end this tutorial with a fully working KVM/libvirt environment that supports:

- **Hardware virtualization** (Intel VT‑x / AMD‑V)
- **QEMU/KVM hypervisor**
- **libvirt** for VM lifecycle management
- **Linux bridge networking** for real‑network connectivity
- **Cloud‑init automation**
- **CLI‑only VM creation** using `virt-install`
- **VM management** using `virsh`

This is the same workflow used in enterprise Linux virtualization.

---

# 🧪 2. **Lab Prerequisites**
- Ubuntu Server or Desktop (22.04 or 24.04)
- CPU with VT‑x or AMD‑V  
- 8GB+ RAM recommended  
- 40GB+ free disk  
- SSH access (optional but recommended)

---

# 🔍 3. **Verify Hardware Virtualization Support**

### Step 1 — Check CPU virtualization flags
```bash
egrep -c '(vmx|svm)' /proc/cpuinfo
```
- Output **≥1** means virtualization is supported.

### Step 2 — Check KVM kernel modules
```bash
lsmod | grep kvm
```

Expected modules:
- `kvm_intel` or `kvm_amd`
- `kvm`

If missing, load manually:
```bash
sudo modprobe kvm
sudo modprobe kvm_intel   # or kvm_amd
```

---

# 🏗️ 4. **Install KVM, QEMU, libvirt, and Tools**

```bash
sudo apt update
sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst cloud-image-utils
```

### Enable and start libvirtd
```bash
sudo systemctl enable --now libvirtd
sudo systemctl status libvirtd
```

### Add your user to the libvirt group
```bash
sudo usermod -aG libvirt $USER
sudo usermod -aG kvm $USER
```

**Log out and back in** to apply group membership.

**https://cloud-images.ubuntu.com/**
---

# 🧭 5. **Verify KVM Installation**

### Check libvirt connection
```bash
virsh list --all
```

### Check virtualization capabilities
```bash
virsh capabilities
```

### Check KVM acceleration
```bash
kvm-ok
```

---

# 🌐 6. **Configure Networking (Linux Bridge)**  
This gives VMs real LAN access.





### Step 1 — Identify your NIC
```bash
ip a
```

Assume your NIC is `ens3`.

### Step 2 — Create a Linux bridge  
Edit Netplan:

```bash
sudo nano /etc/netplan/01-bridge.yaml
```

Paste:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens3:
      dhcp4: no
  bridges:
    br0:
      interfaces: [ens3]
      dhcp4: yes
```

Apply:
```bash
sudo netplan apply
```

Verify:
```bash
ip a show br0
```

---

# 📦 7. **Create Storage Pools & Volumes**

### List existing pools
```bash
virsh pool-list --all
```

### Create a directory pool
```bash
sudo mkdir -p /var/lib/libvirt/images
sudo virsh pool-define-as default dir - - - - "/var/lib/libvirt/images"
sudo virsh pool-autostart default
sudo virsh pool-start default
```

### Create a disk volume
```bash
virsh vol-create-as default ubuntu-server.qcow2 20G --format qcow2
```

---

# ☁️ 8. **Download a Cloud Image (Ubuntu Server)**

```bash
wget https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img
```

---

# 📝 9. **Create Cloud‑Init User Data**

Create a directory:
```bash
mkdir cloudinit
cd cloudinit
```

Create `user-data`:
```bash
nano user-data
```

Example:
```yaml
#cloud-config
hostname: labvm
manage_etc_hosts: true
users:
  - name: shawn
    groups: sudo
    shell: /bin/bash
    sudo: ['ALL=(ALL) NOPASSWD:ALL']
    ssh_authorized_keys:
      - ssh-rsa AAAA...yourkey...
package_update: true
package_upgrade: true
```

Create `meta-data`:
```bash
nano meta-data
```

```yaml
instance-id: labvm01
local-hostname: labvm
```

Generate ISO:
```bash
cloud-localds seed.iso user-data meta-data
```

---

# 🖥️ 10. **Create a VM Using virt-install**

```bash
sudo virt-install \
  --name labvm \
  --memory 4096 \
  --vcpus 2 \
  --disk path=/var/lib/libvirt/images/ubuntu-server.qcow2,format=qcow2 \
  --disk path=seed.iso,device=cdrom \
  --os-variant ubuntu24.04 \
  --virt-type kvm \
  --graphics none \
  --network bridge=br0 \
  --import
```

VM boots automatically and cloud-init configures it.

---

# 🧑‍💻 11. **Managing VMs with virsh**

### List VMs
```bash
virsh list --all
```

### Start/Stop
```bash
virsh start labvm
virsh shutdown labvm
virsh destroy labvm   # force stop
```

### Autostart
```bash
virsh autostart labvm
```

### Console Access
```bash
virsh console labvm
```
Exit console: `Ctrl+]`

### VM Info
```bash
virsh dominfo labvm
```

### Delete VM
```bash
virsh undefine labvm --remove-all-storage
```

---

# 🧪 12. **Full Hands‑On Lab Exercise**

## Lab Goal  
Build a complete KVM VM using:

- Linux bridge networking  
- Cloud-init automation  
- CLI-only VM lifecycle management  

## Lab Steps  
Each step is a Guided Link so you can jump deeper if needed.

1. **Verify virtualization support**  
2. **Install KVM & libvirt**  
3. **Configure a Linux bridge**  
4. **Create a storage pool**  
5. **Download Ubuntu cloud image**  
6. **Build cloud-init config**  
7. **Create VM with virt-install**  
8. **Manage VM with virsh**  

---

# 🧠 13. **Next-Level Enhancements You Can Add**
Each is a Guided Link so you can expand instantly.

- **VLAN-aware bridges**  
- **SR-IOV networking**  
- **NUMA pinning**  
- **Hugepages for performance**  
- **Live migration setup**  
- **Automate with Ansible**  

---

# 🔥 Want me to turn this into a full printable PDF‑style guide or a multi‑day training lab?
I can expand this into a **complete course module**, matching your ongoing IT/cybersecurity course development.

Would you like a **multi‑day KVM training plan** or a **full course chapter** next?