Below is a clear, practical, lab‑friendly tutorial for setting up a **network bridge in Linux**. I’ll walk you through what a bridge is, how it works, and how to configure one using both **iproute2** and **Netplan**—the two most common approaches on modern Ubuntu and other Linux distributions. This fits beautifully into home‑lab setups with KVM, LXC, Docker, OpenStack, or VLAN‑aware designs.

---

# **Network Bridge Setup Tutorial (Linux)**

## **1. What a Network Bridge Is**
A Linux bridge behaves like a virtual switch. It forwards Ethernet frames between interfaces, allowing:

- VMs or containers to appear directly on the LAN  
- Multiple physical NICs to act as one Layer‑2 domain  
- VLAN‑aware trunking  
- Advanced setups like OpenStack, KVM, Proxmox, or pfSense VMs  

A bridge interface (e.g., `br0`) becomes your new “primary” interface, and your physical NIC (e.g., `eth0`) becomes a port on that bridge.
https://cycle.io/learn/understanding-linux-bridges
---

# **2. Check if bridging tools are installed**

Most distros already include the required tools. Verify:

```bash
ip link show type bridge
```

If nothing appears, install bridge utilities:

```bash
sudo apt install bridge-utils
```

---

# **3. Creating a Bridge Using iproute2 (Manual Method)**

This method is universal across all modern Linux systems.

### **3.1. Create the bridge**
```bash
sudo ip link add name br0 type bridge
```

### **3.2. Add your physical NIC to the bridge**
Replace `eth0` with your actual interface:

```bash
sudo ip link set eth0 master br0
```

### **3.3. Assign an IP address to the bridge**
```bash
sudo ip addr flush dev eth0
sudo ip addr add 192.168.1.50/24 dev br0
sudo ip route add default via 192.168.1.1
```

### **3.4. Bring interfaces up**
```bash
sudo ip link set br0 up
sudo ip link set eth0 up
```

### **3.5. Verify**
```bash
bridge link
ip addr show br0
```

This gives you a working bridge until reboot. For persistent configuration, use Netplan or NetworkManager.

---

# **4. Creating a Bridge Using Netplan (Ubuntu 18.04+ and Debian derivatives)**

Netplan is the default network configuration system on Ubuntu Server.

## **4.1. Identify your physical interface**
```bash
ip link
```

Example: `enp3s0`

---

## **4.2. Edit your Netplan config**
Open the YAML file (usually in `/etc/netplan/`):

```bash
sudo nano /etc/netplan/01-netcfg.yaml
```

Example configuration:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp3s0:
      dhcp4: no

  bridges:
    br0:
      interfaces: [enp3s0]
      dhcp4: yes
```

If you want a static IP:

```yaml
bridges:
  br0:
    interfaces: [enp3s0]
    addresses: [192.168.1.50/24]
    gateway4: 192.168.1.1
    nameservers:
      addresses: [1.1.1.1, 8.8.8.8]
```

---

## **4.3. Apply the configuration**
```bash
sudo netplan apply
```

Verify:

```bash
ip addr show br0
bridge link
```

---

# **5. VLAN‑Aware Bridge (Optional but powerful)**

If you’re building a home lab with KVM, OpenStack, or pfSense VMs, you may want a VLAN‑aware bridge.

### **Enable VLAN filtering**
```bash
sudo ip link add name br0 type bridge vlan_filtering 1
sudo ip link set br0 up
```

### **Add VLANs**
```bash
sudo bridge vlan add dev br0 vid 10 self
sudo bridge vlan add dev br0 vid 20 self
```

### **Netplan VLAN‑aware example**
```yaml
bridges:
  br0:
    interfaces: [enp3s0]
    parameters:
      stp: false
      forward-delay: 0
    vlan-filtering: true
```

This is the foundation for trunking multiple VLANs into hypervisors or containers.

---

# **6. Using NetworkManager (Desktop Distros)**

If you're on Ubuntu Desktop, Fedora, or any distro using NetworkManager:

### **Create a bridge**
```bash
nmcli connection add type bridge ifname br0
```

### **Add your NIC**
```bash
nmcli connection add type bridge-slave ifname enp3s0 master br0
```

### **Assign IP**
```bash
nmcli connection modify br0 ipv4.method auto
nmcli connection up br0
```

---

# **7. Testing Your Bridge**

### **Check connectivity**
```bash
ping -c 4 8.8.8.8
```

### **Check MAC learning**
```bash
bridge fdb show br0
```

### **Check STP status**
```bash
bridge link show
```

---

# **8. Common Pitfalls and Fixes**

### **No internet after bridging**
You probably left the IP on the physical NIC. Flush it:

```bash
sudo ip addr flush dev eth0
```

### **SSH disconnects after applying Netplan**
Use:

```bash
sudo netplan try
```

This gives you a rollback timer.

### **Bridge not passing traffic**
Check:

- STP blocking  
- VLAN filtering misconfiguration  
- NIC offload features (rare but possible)  

### **VMs can’t get DHCP**
Ensure the bridge is attached to the correct NIC and VLAN.

---

# **9. When to Use a Bridge**

A Linux bridge is ideal when you want:

- VMs/containers to appear on the LAN  
- A pfSense/OPNsense VM to act as your router  
- OpenStack Neutron networking  
- KVM or LXC with VLAN trunking  
- A virtual switch for lab segmentation  

Given your home‑lab style, this is the backbone of a scalable virtual network.

---

If you want, I can also build you:

- A **full KVM host network design** using bridges and VLANs  
- A **pfSense‑in‑a‑VM architecture** using bridged WAN/LAN  
- A **Netplan config** tailored to your exact NIC names and VLAN layout  

Just tell me what direction you want to take next.