

# Tutorial: Using the Linux `ip route` Command

The `ip route` command in Linux is a powerful tool for managing and configuring network routing tables. It is part of the `iproute2` suite, which has largely replaced older tools like `route`. This tutorial explains the `ip route` command, its syntax, common use cases, and provides multiple examples to demonstrate its functionality. Links to additional resources are included for further reading.

## Prerequisites
- A Linux system with `iproute2` installed (most modern distributions include it by default).
- Basic understanding of networking concepts (e.g., IP addresses, gateways, subnets).
- Root or `sudo` privileges for modifying routing tables.

## Overview of `ip route`
The `ip route` command is used to view, add, delete, or modify routes in the Linux kernel's routing table. Routes determine how network traffic is directed between interfaces, networks, or gateways.

### Basic Syntax
```bash
ip [OPTIONS] route {COMMAND} [PARAMETERS]
```
- **OPTIONS**: Global options (e.g., `-4` for IPv4, `-6` for IPv6).
- **COMMAND**: Actions like `show`, `add`, `del`, `change`, or `replace`.
- **PARAMETERS**: Route-specific details (e.g., destination, gateway, device).

### Common Commands
- `show`: Display the routing table.
- `add`: Add a new route.
- `del`: Delete an existing route.
- `change`: Modify an existing route.
- `replace`: Replace an existing route or add it if it doesn't exist.

## Viewing the Routing Table
To display the current routing table, use:
```bash
ip route show
```
**Example Output**:
```
default via 192.168.1.1 dev eth0 proto dhcp
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.100
```
**Explanation**:
- `default via 192.168.1.1`: The default gateway for traffic not matching other routes.
- `dev eth0`: The network interface used for the route.
- `192.168.1.0/24`: A route for the local subnet, directly connected via `eth0`.
- `proto kernel`: Indicates the route was added by the kernel.
- `scope link`: The route is valid only for the local link.

### Example 1: Display Specific Routes
To filter routes for a specific destination:
```bash
ip route show dst 192.168.1.0/24
```
**Output**:
```
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.100
```
This shows only routes matching the `192.168.1.0/24` subnet.

## Adding a Route
To add a new route, use `ip route add`. Specify the destination network, gateway, or interface.

### Example 2: Add a Route to a Specific Network
Route traffic for `10.0.0.0/24` through a gateway at `192.168.1.254`:
```bash
sudo ip route add 10.0.0.0/24 via 192.168.1.254 dev eth0
```
**Explanation**:
- `10.0.0.0/24`: Destination network.
- `via 192.168.1.254`: Gateway IP address.
- `dev eth0`: Interface to use.

Verify the route:
```bash
ip route show dst 10.0.0.0/24
```

### Example 3: Add a Default Gateway
Set a default gateway for all traffic:
```bash
sudo ip route add default via 192.168.1.1 dev eth0
```
This routes all non-local traffic through `192.168.1.1`.

## Deleting a Route
To remove a route, use `ip route del`.

### Example 4: Delete a Specific Route
Remove the route for `10.0.0.0/24` added earlier:
```bash
sudo ip route del 10.0.0.0/24
```
Verify it’s gone:
```bash
ip route show dst 10.0.0.0/24
```

### Example 5: Delete the Default Gateway
Remove the default gateway:
```bash
sudo ip route del default
```

## Modifying a Route
Use `ip route change` to modify an existing route or `ip route replace` to replace/add a route.

### Example 6: Change a Route’s Gateway
Modify the gateway for `10.0.0.0/24` to `192.168.1.253`:
```bash
sudo ip route change 10.0.0.0/24 via 192.168.1.253 dev eth0
```
Verify:
```bash
ip route show dst 10.0.0.0/24
```

### Example 7: Replace a Route
Replace the route for `10.0.0.0/24` (or add it if it doesn’t exist):
```bash
sudo ip route replace 10.0.0.0/24 via 192.168.1.252 dev eth0
```

## Advanced Use Cases
### Example 8: Route Traffic Based on Source Address
Route traffic from a specific source IP (`192.168.1.100`) to `10.0.0.0/24` via a different gateway:
```bash
sudo ip route add 10.0.0.0/24 via 192.168.1.200 dev eth0 src 192.168.1.100
```
This is useful for systems with multiple IP addresses on the same interface.

### Example 9: Blackhole Route
Drop traffic to a specific network (e.g., for security):
```bash
sudo ip route add blackhole 172.16.0.0/16
```
Traffic to `172.16.0.0/16` will be silently discarded.

### Example 10: Policy-Based Routing
Create a separate routing table for specific traffic. First, add a new table:
```bash
echo "200 custom" >> /etc/iproute2/rt_tables
```
Add a route to the custom table:
```bash
sudo ip route add 10.0.0.0/24 via 192.168.1.254 dev eth0 table custom
```
Add a rule to use the custom table for traffic from a specific source:
```bash
sudo ip rule add from 192.168.1.100 table custom
```
Verify the rule:
```bash
ip rule show
```

## Persisting Routes
Routes added with `ip route` are temporary and lost on reboot. To make routes persistent, use your distribution’s network configuration tools:
- **Debian/Ubuntu**: Edit `/etc/network/interfaces` or use `Netplan`.
- **Red Hat/CentOS**: Use `/etc/sysconfig/network-scripts/route-<interface>`.
- **Systemd-networkd**: Configure `.network` files in `/etc/systemd/network/`.

Example for Ubuntu (add to `/etc/network/interfaces`):
```
up ip route add 10.0.0.0/24 via 192.168.1.254 dev eth0
```

## Troubleshooting Tips
- **Check Routing Table**: Use `ip route show` to verify routes.
- **Test Connectivity**: Use `ping` or `traceroute` to test routing.
- **Flush Cache**: Clear the routing cache with `ip route flush cache` if changes don’t take effect.
- **Check Rules**: Use `ip rule show` for policy-based routing issues.

## References
- [iproute2 Documentation](https://man7.org/linux/man-pages/man8/ip.8.html)
- [Linux Advanced Routing & Traffic Control](http://lartc.org/)
- [Debian Networking Guide](https://wiki.debian.org/NetworkConfiguration)
- [Red Hat Networking Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_and_managing_networking/index)

This tutorial covers the basics and some advanced features of the `ip route` command. Experiment with these examples in a test environment to gain confidence in managing Linux routing.

