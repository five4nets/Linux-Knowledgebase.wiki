Linux handles VLAN tagging in a very clean, predictable way. Once you understand how the kernel treats VLAN interfaces, everything else—bridges, hypervisors, containers, OpenStack, Kubernetes—starts to make sense. Let’s walk through it in a way that matches how you think: practical, technical, and hands‑on.

---

# 🧩 How Linux Handles VLAN Tagging (802.1Q)

Linux doesn’t tag frames on the physical interface directly. Instead, it creates **virtual sub‑interfaces** that represent VLANs. These interfaces handle:

- Adding VLAN tags on egress  
- Removing VLAN tags on ingress  
- Passing the resulting frames to the kernel networking stack  

The kernel does the tagging/untagging automatically once the VLAN interface exists.

---

# 🟦 1. VLAN Interfaces in Linux (`eth0.10`, `ens33.20`, etc.)

A VLAN interface is named:

```
<physical-interface>.<vlan-id>
```

Examples:
- `eth0.10` → VLAN 10  
- `ens33.20` → VLAN 20  
- `bond0.100` → VLAN 100  

This interface is **logically separate** from the parent NIC.

---

# 🟧 2. Creating a VLAN Interface (Modern Method)

Most modern distros use `ip` instead of `vconfig`.

### Create VLAN 10 on interface `eth0`:

```bash
sudo ip link add link eth0 name eth0.10 type vlan id 10
```

### Bring it up:

```bash
sudo ip link set dev eth0.10 up
```

### Assign an IP:

```bash
sudo ip addr add 192.168.10.5/24 dev eth0.10
```

Now Linux will:

- Tag outbound frames with VLAN ID 10  
- Strip tags from inbound frames  
- Treat `eth0.10` like a normal NIC  

---

# 🟩 3. Viewing VLAN Interfaces

```bash
ip -d link show
```

You’ll see something like:

```
eth0.10@eth0: <BROADCAST,MULTICAST,UP> mtu 1500 ...
    vlan protocol 802.1Q id 10 <REORDER_HDR>
```

This confirms the VLAN interface is active.

---

# 🟪 4. Removing a VLAN Interface

```bash
sudo ip link delete eth0.10
```

---

# 🟫 5. Using VLANs in `/etc/netplan` (Ubuntu)

Example for VLAN 20:

```yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: no
  vlans:
    vlan20:
      id: 20
      link: eth0
      addresses: [192.168.20.5/24]
```

Apply:

```bash
sudo netplan apply
```

---

# 🟨 6. Using VLANs in `/etc/sysconfig/network-scripts` (RHEL/Rocky/Alma)

Create:

```
/etc/sysconfig/network-scripts/ifcfg-eth0.30
```

Contents:

```
DEVICE=eth0.30
BOOTPROTO=none
ONBOOT=yes
VLAN=yes
IPADDR=192.168.30.5
PREFIX=24
```

Restart networking:

```bash
sudo systemctl restart network
```

---

# 🟥 7. How Linux Handles VLAN Tagging Internally

When a VLAN interface exists:

### On egress:
- Kernel adds a **4‑byte 802.1Q header**  
- Inserts VLAN ID  
- Sends frame out the parent NIC  

### On ingress:
- Kernel checks for 802.1Q tag  
- Removes tag  
- Passes frame to the correct VLAN interface  

If no VLAN interface exists for that tag, the frame is dropped.

---

# 🟦 8. VLANs + Bridges (Used in KVM, Proxmox, OpenStack)

Linux can bridge VLAN interfaces just like physical NICs.

Example:

```bash
sudo ip link add name br10 type bridge
sudo ip link set dev eth0.10 master br10
sudo ip link set dev br10 up
```

This is how:

- KVM  
- Libvirt  
- OpenStack Neutron  
- Proxmox  

handle VLAN‑aware networking.

---

# 🟧 9. VLAN‑Aware Bridges (Advanced)

Linux bridges can be VLAN‑aware, meaning the bridge itself handles tagging.

Example:

```bash
sudo bridge vlan add dev eth0 vid 10 pvid untagged
sudo bridge vlan add dev eth0 vid 20 tagged
```

This is used heavily in:

- Open vSwitch  
- Kubernetes CNI plugins  
- OpenStack Neutron ML2/OVS  

---

# 🧠 Quick Summary

- Linux creates **virtual VLAN interfaces** like `eth0.10`.  
- The kernel handles tagging/untagging automatically.  
- VLAN interfaces behave like normal NICs.  
- You can assign IPs, bridge them, bond them, or use them in hypervisors.  
- Modern distros use `ip link` instead of `vconfig`.  

---

If you want, I can show you how to:

- Configure VLANs on **Open vSwitch**  
- Use VLANs with **KVM/libvirt**  
- Use VLANs inside **Docker or Kubernetes**  
- Build a full VLAN‑aware home lab design  

Just tell me which direction you want to explore next.