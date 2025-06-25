

# Linux `ip address` Command Tutorial

The `ip address` command in Linux is used to display, configure, and manage network interfaces and their associated IP addresses. It is part of the `iproute2` suite, a powerful set of tools for network configuration. This tutorial explains the `ip address` command, its common uses, and provides practical examples.

## Overview of `ip address`

The `ip address` command (often abbreviated as `ip addr` or `ip a`) is used to:
- Display IP addresses and interface details.
- Add or remove IP addresses from interfaces.
- Manage interface states (up/down).
- Configure additional network parameters like broadcast addresses.

### Syntax
```bash
ip [ OPTIONS ] address { COMMAND | help }
```
Common commands include:
- `show`: Display interface information.
- `add`: Assign an IP address to an interface.
- `del`: Remove an IP address from an interface.
- `flush`: Clear IP addresses.

## Prerequisites
- A Linux system with `iproute2` installed (pre-installed on most modern distributions).
- Basic understanding of network interfaces (e.g., `eth0`, `wlan0`, `lo`).
- Root or sudo privileges for configuration commands.

## Common Examples

### 1. Display All Network Interfaces
To view all network interfaces and their IP addresses:
```bash
ip address show
```
**Output (example):**
```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    inet 192.168.1.100/24 brd 192.168.1.255 scope global dynamic eth0
       valid_lft 86399sec preferred_lft 86399sec
```
**Explanation:**
- `lo`: Loopback interface (127.0.0.1).
- `eth0`: Ethernet interface with IP `192.168.1.100/24`.
- `/24`: Subnet mask (255.255.255.0).
- `valid_lft`: Valid lifetime of the IP address.

### 2. Display Specific Interface Details
To show details for a specific interface (e.g., `eth0`):
```bash
ip address show eth0
```
**Output (example):**
```
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    inet 192.168.1.100/24 brd 192.168.1.255 scope global dynamic eth0
       valid_lft 86399sec preferred_lft 86399sec
```

### 3. Add an IP Address to an Interface
To assign an IP address (e.g., `192.168.1.101/24`) to an interface (`eth0`):
```bash
sudo ip address add 192.168.1.101/24 dev eth0
```
**Explanation:**
- `add`: Assigns the IP address.
- `dev eth0`: Specifies the target interface.
- Requires root privileges (`sudo`).

**Verify:**
```bash
ip address show eth0
```

### 4. Remove an IP Address from an Interface
To remove an IP address from an interface:
```bash
sudo ip address del 192.168.1.101/24 dev eth0
```
**Explanation:**
- `del`: Removes the specified IP address.
- Ensure the IP and interface match exactly.

### 5. Bring an Interface Up or Down
To enable an interface:
```bash
sudo ip link set eth0 up
```
To disable an interface:
```bash
sudo ip link set eth0 down
```
**Explanation:**
- `ip link set`: Manages interface state.
- `up`/`down`: Activates or deactivates the interface.

### 6. Flush All IP Addresses from an Interface
To remove all IP addresses from an interface:
```bash
sudo ip address flush dev eth0
```
**Caution:** This removes all IP addresses, which may disrupt connectivity.

### 7. Display Only IPv4 Addresses
To filter for IPv4 addresses:
```bash
ip -4 address show
```
**Output (example):**
```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    inet 192.168.1.100/24 brd 192.168.1.255 scope global dynamic eth0
       valid_lft 86399sec preferred_lft 86399sec
```

### 8. Display Only IPv6 Addresses
To filter for IPv6 addresses:
```bash
ip -6 address show
```
**Output (example):**
```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    inet6 fe80::1c6f:65ff:fe12:3456/64 scope link
       valid_lft forever preferred_lft forever
```

## Tips and Best Practices
- **Use `sudo` for Configuration:** Commands that modify interfaces or IP addresses require root privileges.
- **Check Interface Names:** Interface names vary (e.g., `eth0`, `enp0s3`, `wlan0`). Use `ip link` to list interfaces.
- **Persistent Changes:** The `ip address` command makes temporary changes. For persistent configurations, edit network configuration files (e.g., `/etc/network/interfaces` or NetworkManager settings).
- **Backup Before Flushing:** Use `ip address flush` cautiously to avoid losing connectivity.

## References
- [iproute2 Documentation](https://man7.org/linux/man-pages/man8/ip.8.html)
- [Arch Linux Wiki: ip command](https://wiki.archlinux.org/title/iproute2)
- [Red Hat Networking Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_and_managing_networking/using-the-iproute2-tools-to-manage-network-connections_configuring-and-managing-networking)

