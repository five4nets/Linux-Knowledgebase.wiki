# Simple Linux Bridge Practical Exercise

## What this exercise is about

You’re going to use **one Ubuntu server as a virtual switch** using a Linux bridge, and connect **two other Ubuntu servers through it**—all running as VMs in VMware Workstation Pro.

- The **Linux bridge** (`br0`) will act like a **Layer 2 switch** inside one VM.
- Two other Ubuntu VMs will be on **different VMware virtual networks** that cannot talk to each other at first.
- After you configure the bridge, those two VMs will be able to **ping each other as if they were on the same physical switch**.

This is exactly the kind of pattern you’ll reuse in a homelab when you want custom topologies without touching your physical network.

---

## 1. Lab topology and prerequisites

**Goal topology:**

- **VM1: `bridge-vm`**
  - Ubuntu Server (22.04+)
  - 2 NICs: `ens33` on `VMnet10`, `ens34` on `VMnet11`
  - Runs Linux bridge `br0` that connects `ens33` and `ens34`
- **VM2: `server-a`**
  - 1 NIC on `VMnet10`
- **VM3: `server-b`**
  - 1 NIC on `VMnet11`

All three will share the same IP subnet: `192.168.50.0/24`.

- **server-a:** `192.168.50.10/24`
- **server-b:** `192.168.50.20/24`
- **bridge-vm (br0):** `192.168.50.1/24`

> **Conceptually:** `VMnet10` and `VMnet11` start as two isolated “switches.” The Linux bridge in `bridge-vm` will join them into one logical switch.

---

## 2. Create the VMs and VMware networks

### 2.1 Create custom VMware networks

In VMware Workstation Pro on your host:

1. **Open**:  
   **Edit → Virtual Network Editor**
2. **Create two host-only networks**:
   - **VMnet10**:  
     - **Type:** Host-only  
     - Disable DHCP (we’ll use static IPs)
   - **VMnet11**:  
     - **Type:** Host-only  
     - Disable DHCP

**What you’re doing:**  
You’re creating two isolated Layer 2 domains inside VMware. They have no routing between them—perfect to demonstrate what the Linux bridge will fix.

---

### 2.2 Create the three Ubuntu VMs

Create three Ubuntu Server VMs (minimal install is fine).

#### VM1: `bridge-vm`

- **NIC 1:** Connect to `VMnet10`
- **NIC 2:** Add a second network adapter, connect to `VMnet11`

#### VM2: `server-a`

- **NIC 1:** Connect to `VMnet10`

#### VM3: `server-b`

- **NIC 1:** Connect to `VMnet11`

**What you’re doing:**  
You’re wiring the VMs so that `bridge-vm` is the only machine that “touches” both networks. Initially, `server-a` and `server-b` cannot reach each other.

---

## 3. Baseline: verify they cannot talk yet

Boot all three VMs and log in via console.

On each VM, find the interface names:

```bash
ip link
```

You’ll likely see:

- `bridge-vm`: `ens33`, `ens34`
- `server-a`: `ens33`
- `server-b`: `ens33`

(If names differ, adjust commands accordingly.)

### 3.1 Assign temporary IPs (before the bridge)

For now, assign IPs directly to the interfaces to prove isolation.

On **server-a**:

```bash
sudo ip addr add 192.168.50.10/24 dev ens33
sudo ip link set ens33 up
```

On **server-b**:

```bash
sudo ip addr add 192.168.50.20/24 dev ens33
sudo ip link set ens33 up
```

On **bridge-vm**, give each NIC an IP in **different** subnets to avoid confusion:

```bash
sudo ip addr add 192.168.10.1/24 dev ens33
sudo ip link set ens33 up

sudo ip addr add 192.168.20.1/24 dev ens34
sudo ip link set ens34 up
```

### 3.2 Test connectivity

From **server-a**:

```bash
ping -c 3 192.168.50.20
```

This should **fail** (no replies).

**What you’re seeing:**  
Even though both VMs use `192.168.50.0/24`, they’re on different VMware switches (`VMnet10` vs `VMnet11`), so Ethernet frames never reach each other. No router, no bridge—no connectivity.

Now we’ll fix that with a Linux bridge.

---

## 4. Configure a Linux bridge on `bridge-vm`

We’ll now:

1. Remove the temporary IPs from `ens33` and `ens34`.
2. Create a bridge `br0`.
3. Add `ens33` and `ens34` as bridge ports.
4. Put the IP on `br0` instead of the physical NICs.

### 4.1 Clean up temporary IPs on `bridge-vm`

On **bridge-vm**:

```bash
sudo ip addr flush dev ens33
sudo ip addr flush dev ens34
```

**What this does:**  
Removes the IP configuration from both interfaces so they can be cleanly enslaved to the bridge.

---

### 4.2 Install bridge tools (optional but handy)

On **bridge-vm**:

```bash
sudo apt update
sudo apt install bridge-utils -y
```

**What this does:**  
Installs `brctl`, which is a classic tool for inspecting and managing bridges. We’ll mostly use `ip` and netplan, but `brctl show` is nice for verification.

---

### 4.3 Create the bridge `br0` (runtime)

On **bridge-vm**:

```bash
sudo ip link add name br0 type bridge
sudo ip link set br0 up
```

**What this does:**  

- `ip link add name br0 type bridge` creates a new Layer 2 bridge device.
- `ip link set br0 up` activates it, like plugging in a switch.

---

### 4.4 Add interfaces to the bridge

On **bridge-vm**:

```bash
sudo ip link set ens33 master br0
sudo ip link set ens34 master br0
sudo ip link set ens33 up
sudo ip link set ens34 up
```

**What this does:**  

- `master br0` enslaves each NIC to the bridge.
- Traffic received on `ens33` or `ens34` is now forwarded by `br0` based on MAC learning—exactly like a switch.

You can verify:

```bash
brctl show
```

You should see `br0` with `ens33` and `ens34` listed as interfaces.

---

### 4.5 Assign IP to the bridge

On **bridge-vm**:

```bash
sudo ip addr add 192.168.50.1/24 dev br0
```

**What this does:**  
Gives the **bridge itself** an IP in the same subnet as `server-a` and `server-b`. The physical NICs remain IP-less; they just forward frames.

---

## 5. Reconfigure `server-a` and `server-b` cleanly

Let’s now set **static IPs** in a persistent way using netplan.

> If you prefer to keep this purely runtime, you can skip netplan and just use `ip addr add` as before. I’ll show netplan because it’s what you’ll actually use in a real setup.

### 5.1 Configure `server-a` netplan

On **server-a**:

1. List netplan files:

   ```bash
   ls /etc/netplan
   ```

2. Edit (or create) a file, e.g.:

   ```bash
   sudo nano /etc/netplan/01-netcfg.yaml
   ```

3. Put this content (adjust interface name if needed):

   ```yaml
   network:
     version: 2
     renderer: networkd
     ethernets:
       ens33:
         dhcp4: false
         addresses:
           - 192.168.50.10/24
   ```

4. Apply:

   ```bash
   sudo netplan apply
   ```

**What this does:**  
Gives `server-a` a static IP on `VMnet10` in the shared subnet.

---

### 5.2 Configure `server-b` netplan

On **server-b**:

```bash
ls /etc/netplan
sudo nano /etc/netplan/01-netcfg.yaml
```

Content:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.50.20/24
```

Apply:

```bash
sudo netplan apply
```

**What this does:**  
Gives `server-b` a static IP on `VMnet11` in the same subnet.

---

### 5.3 Make `bridge-vm` bridge persistent with netplan

Right now, `br0` is configured only at runtime. Let’s make it persistent.

On **bridge-vm**:

```bash
ls /etc/netplan
sudo nano /etc/netplan/01-bridge.yaml
```

Use:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: false
    ens34:
      dhcp4: false
  bridges:
    br0:
      interfaces: [ens33, ens34]
      addresses:
        - 192.168.50.1/24
      parameters:
        stp: true
        forward-delay: 4
```

Apply:

```bash
sudo netplan apply
```

**What this does:**

- Declares `ens33` and `ens34` as plain Ethernet ports with no IPs.
- Creates `br0` as a bridge over those two interfaces.
- Assigns `192.168.50.1/24` to `br0`.
- Enables STP (Spanning Tree Protocol) to protect against loops—good practice when bridging.

You can verify:

```bash
ip addr show br0
brctl show
```

---

## 6. Test the bridge

### 6.1 Ping between servers

From **server-a**:

```bash
ping -c 3 192.168.50.20
```

You should now get **replies**.

From **server-b**:

```bash
ping -c 3 192.168.50.10
```

Also should succeed.

**What’s happening:**  
The ICMP packets from `server-a` enter `VMnet10`, hit `ens33` on `bridge-vm`, are forwarded by `br0` out `ens34` to `VMnet11`, and reach `server-b`. The bridge learned MAC addresses and forwards frames only where needed—just like a physical switch.

---

### 6.2 Ping the bridge itself

From **server-a**:

```bash
ping -c 3 192.168.50.1
```

From **server-b**:

```bash
ping -c 3 192.168.50.1
```

**What this shows:**  
The bridge is not just a switch; it can also participate as an IP endpoint on the same subnet.

---

### 6.3 Watch the traffic (optional but insightful)

On **bridge-vm**, run:

```bash
sudo tcpdump -i br0 icmp
```

Then from **server-a**, ping `server-b` again:

```bash
ping 192.168.50.20
```

You’ll see ICMP echo requests and replies flowing through `br0`.

**What this teaches:**  
You’re literally watching the bridge forward packets between two VMware networks that otherwise have no connectivity.

---

## 7. What you’ve learned and how to extend it

You’ve just:

- **Built a Linux bridge** (`br0`) on an Ubuntu server.
- **Connected two isolated VMware host-only networks** (`VMnet10` and `VMnet11`) at Layer 2.
- Verified that **three Ubuntu servers share one logical subnet** even though they’re on different VMware networks.
- Used **netplan** to make the bridge configuration persistent and production-like.

To extend this exercise:

- **Add a third NIC** on `bridge-vm` to a third VMnet and include it in `br0`.
- **Introduce VLANs** on the bridge and tag traffic between VMs.
- Use this pattern as a **virtual switch** in front of a router VM (e.g., pfSense, RouterOS) for more complex homelab topologies.

If you want, next step we can layer VLANs on top of this exact setup and turn `bridge-vm` into a trunking switch.