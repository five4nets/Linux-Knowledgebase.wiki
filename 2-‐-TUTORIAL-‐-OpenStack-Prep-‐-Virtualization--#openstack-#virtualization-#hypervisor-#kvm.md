You got it, Shawn — here is a **fully re‑processed, clean, complete PHASE 3** with **all three sections** (“What You Need to Know”, “Recommended Tutorials”, and “Hands‑On Labs”) included for **every module**, formatted consistently and ready to drop into your roadmap.

This is the polished, Ubuntu‑focused, OpenStack‑aligned virtualization phase you were aiming for.

---

# **PHASE 3 — Virtualization & Hypervisor Skills (Ubuntu/KVM‑Focused Edition)**  
*Days 31–45 — A complete, structured, hands‑on KVM/libvirt mastery plan.*

---

# **MODULE 1 — KVM & Libvirt Foundations (Days 31–33)**

## **What You Need to Know**
- How KVM works (kernel module + QEMU emulator)  
- How libvirt manages VMs (daemon, drivers, XML)  
- How Ubuntu packages and enables virtualization  
- How Nova interacts with libvirt in OpenStack  
- VM lifecycle operations (start, stop, destroy, console, autostart)

## **Recommended Tutorials**
- Ubuntu Docs — *KVM Virtualization*  
- Libvirt.org — *Getting Started with Libvirt*  
- DigitalOcean — *How To Install KVM on Ubuntu*  
- Red Hat Virtualization Concepts (applies to Ubuntu)

## **Hands‑On Labs**

### **Lab 1: Install KVM + Libvirt**
```bash
sudo apt update
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst cloud-image-utils
sudo systemctl enable --now libvirtd
```

Verify:
```bash
lsmod | grep kvm
egrep -c '(vmx|svm)' /proc/cpuinfo
```

---

### **Lab 2: Create your first VM**
Download Ubuntu cloud image:
```bash
wget https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img
```

Create VM:
```bash
virt-install \
  --name testvm \
  --memory 2048 \
  --vcpus 2 \
  --disk path=/var/lib/libvirt/images/testvm.qcow2,size=10 \
  --import \
  --os-variant ubuntu24.04 \
  --network bridge=br0 \
  --graphics none
```

---

### **Lab 3: Manage VMs with virsh**
```bash
virsh list --all
virsh start testvm
virsh shutdown testvm
virsh console testvm
virsh autostart testvm
```

---

# **MODULE 2 — Cloud‑Init & Metadata (Days 34–35)**

## **What You Need to Know**
- How cloud‑init initializes VMs  
- How metadata is delivered (NoCloud, ConfigDrive, HTTP)  
- How OpenStack Nova + Metadata service interact  
- Injecting SSH keys, users, packages, scripts  
- Debugging cloud‑init logs

## **Recommended Tutorials**
- Canonical Docs — *Cloud‑Init*  
- cloud-init.io — Examples & Modules  
- Ubuntu Docs — *Using Cloud Images*

## **Hands‑On Labs**

### **Lab 1: Create cloud‑init seed ISO**
Create `user-data`:
```
#cloud-config
hostname: testvm
ssh_authorized_keys:
  - <your-public-key>
```

Create `meta-data`:
```
instance-id: testvm01
local-hostname: testvm
```

Generate ISO:
```bash
cloud-localds seed.iso user-data meta-data
```

---

### **Lab 2: Create VM using cloud‑init**
```bash
virt-install \
  --name cloudvm \
  --memory 2048 \
  --vcpus 2 \
  --disk path=/var/lib/libvirt/images/cloudvm.qcow2,size=10 \
  --disk seed.iso,device=cdrom \
  --os-variant ubuntu24.04 \
  --graphics none \
  --network bridge=br0
```

Check cloud‑init logs:
```bash
sudo virsh console cloudvm
sudo cat /var/log/cloud-init.log
```

---

# **MODULE 3 — CPU Topology, NUMA, Hugepages, Pinning (Days 36–39)**

## **What You Need to Know**
- CPU topology (sockets, cores, threads)  
- NUMA nodes and memory locality  
- CPU pinning vs overcommit  
- Hugepages (2MB/1GB) and performance impact  
- How libvirt XML defines CPU tuning  
- How Nova uses CPU policies (dedicated/shared)

## **Recommended Tutorials**
- Libvirt Docs — *CPU Tuning*  
- Red Hat Docs — *NUMA & Hugepages* (concepts apply to Ubuntu)  
- Ubuntu Wiki — *Hugepages*

## **Hands‑On Labs**

### **Lab 1: Inspect CPU topology**
```bash
lscpu
numactl --hardware
```

---

### **Lab 2: Enable hugepages**
```bash
echo "vm.nr_hugepages = 1024" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
grep Huge /proc/meminfo
```

---

### **Lab 3: Pin VM CPUs**
Dump XML:
```bash
virsh dumpxml testvm > testvm.xml
```

Add:
```
<cputune>
  <vcpupin vcpu='0' cpuset='2'/>
  <vcpupin vcpu='1' cpuset='3'/>
</cputune>
```

Apply:
```bash
virsh define testvm.xml
```

---

# **MODULE 4 — Storage Backends & Performance (Days 40–42)**

## **What You Need to Know**
- qcow2 vs raw performance  
- LVM storage pools  
- How libvirt manages storage pools & volumes  
- I/O benchmarking with fio  
- How Nova uses Cinder backends (LVM, Ceph RBD)

## **Recommended Tutorials**
- Libvirt Docs — *Storage Pools*  
- Ubuntu Docs — *LVM*  
- Ceph Docs — *RBD Overview*  
- DigitalOcean — *Benchmarking with fio*

## **Hands‑On Labs**

### **Lab 1: Create an LVM storage pool**
```bash
sudo pvcreate /dev/sdb
sudo vgcreate vg_kvm /dev/sdb
sudo virsh pool-define-as lvm_pool logical --source-dev /dev/vg_kvm
sudo virsh pool-start lvm_pool
sudo virsh pool-autostart lvm_pool
```

---

### **Lab 2: Create VM on LVM**
```bash
virt-install \
  --name lvmvm \
  --memory 2048 \
  --vcpus 2 \
  --disk pool=lvm_pool,size=10 \
  --os-variant ubuntu24.04 \
  --graphics none \
  --network bridge=br0
```

---

### **Lab 3: Benchmark storage**
Inside VM:
```bash
sudo apt install fio
fio --name=randwrite --rw=randwrite --size=1G --bs=4k --numjobs=4 --runtime=60
```

Compare qcow2 vs LVM.

---

# **MODULE 5 — KVM Cluster & Live Migration (Days 43–45)**

## **What You Need to Know**
- Requirements for live migration  
  - Shared storage OR block‑migration  
  - Matching CPU models  
  - SSH trust between hosts  
- How libvirt performs live migration  
- How Nova performs live migration in OpenStack  
- How to monitor migration jobs  
- How to troubleshoot migration failures

## **Recommended Tutorials**
- Libvirt Docs — *Live Migration*  
- Ubuntu Docs — *KVM Clustering*  
- Red Hat Docs — *Live Migration Concepts*  
- Nova Docs — *Live Migration Workflow*

## **Hands‑On Labs**

### **Lab 1: Prepare two KVM hosts**
On both hosts:
```bash
sudo apt update
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients nfs-common
sudo systemctl enable --now libvirtd
```

Set up SSH trust:
```bash
ssh-keygen
ssh-copy-id root@kvm2
```

---

### **Lab 2: Configure shared storage (NFS)**
**On NFS server:**
```bash
sudo apt install nfs-kernel-server
sudo mkdir /kvmshared
sudo chown -R nobody:nogroup /kvmshared
echo "/kvmshared *(rw,sync,no_subtree_check)" | sudo tee -a /etc/exports
sudo exportfs -a
```

**On both KVM hosts:**
```bash
sudo mount <nfs-server>:/kvmshared /var/lib/libvirt/images
```

Persist:
```bash
echo "<nfs-server>:/kvmshared /var/lib/libvirt/images nfs defaults 0 0" | sudo tee -a /etc/fstab
```

---

### **Lab 3: Create a VM on shared storage**
```bash
virt-install \
  --name migratetest \
  --memory 2048 \
  --vcpus 2 \
  --disk path=/var/lib/libvirt/images/migratetest.qcow2,size=10 \
  --os-variant ubuntu24.04 \
  --graphics none \
  --network bridge=br0
```

---

### **Lab 4: Perform a live migration**
On kvm1:
```bash
virsh migrate --live migratetest qemu+ssh://kvm2/system
```

Verify:
```bash
virsh list --all
```

---

### **Lab 5: Block‑migration (no shared storage)**
```bash
virsh migrate --live --copy-storage-all migratetest qemu+ssh://kvm2/system
```

Monitor:
```bash
watch -n1 "virsh domjobinfo migratetest"
```

---

### **Lab 6: Stress‑test migration**
Inside VM:
```bash
sudo apt install stress-ng
stress-ng --cpu 4 --io 2 --vm 2 --vm-bytes 512M --timeout 120s
```

While stress is running:
```bash
virsh migrate --live migratetest qemu+ssh://kvm2/system
```

---

# **Phase 3 Outcome**
You now have:
- A complete KVM/libvirt environment  
- Cloud‑init mastery  
- CPU/NUMA/hugepage tuning skills  
- Storage backend experience (qcow2, LVM)  
- A working KVM cluster with live migration  
- The exact hypervisor knowledge Nova expects  

If you want, I can build **Phase 4 — Storage Foundations (Ceph‑Ready Edition)** next.