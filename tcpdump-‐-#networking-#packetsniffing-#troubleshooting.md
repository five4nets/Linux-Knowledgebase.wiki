Sure! Here's a complete Markdown tutorial for using the `tcpdump` command on Linux:


# 🧪 Linux `tcpdump` Command Tutorial

`tcpdump` is a powerful command-line packet analyzer used for network troubleshooting and security auditing. It captures and displays packets transmitted or received over a network interface.

---

## 📦 Installation

Most Linux distributions include `tcpdump` by default. If not, install it using your package manager:

**Debian/Ubuntu:**
```bash
sudo apt install tcpdump
```

**Red Hat/CentOS/Fedora:**
```bash
sudo dnf install tcpdump
```

**Arch Linux:**
```bash
sudo pacman -S tcpdump
```

---

## 🧰 Basic Syntax

```bash
tcpdump [options] [expression]
```

- **options**: Modify behavior (e.g., interface, verbosity)
- **expression**: Filter packets (e.g., by host, port, protocol)

---

## 🔍 Common Options

| Option | Description |
|--------|-------------|
| `-i <interface>` | Specify network interface |
| `-c <count>` | Capture a specific number of packets |
| `-n` | Don't resolve hostnames |
| `-v`, `-vv`, `-vvv` | Increase verbosity |
| `-A` | Print packets in ASCII |
| `-X` | Print packets in hex and ASCII |
| `-w <file>` | Write output to a `.pcap` file |
| `-r <file>` | Read packets from a `.pcap` file |
| `-D` | List available interfaces |

---

## 🧪 Examples

### 1. Capture packets on default interface
```bash
sudo tcpdump
```

### 2. Capture packets on a specific interface
```bash
sudo tcpdump -i eth0
```

### 3. Capture only 10 packets
```bash
sudo tcpdump -c 10
```

### 4. Capture packets from a specific host
```bash
sudo tcpdump host 192.168.1.1
```

### 5. Capture TCP traffic on port 80
```bash
sudo tcpdump tcp port 80
```

### 6. Save captured packets to a file
```bash
sudo tcpdump -w capture.pcap
```

### 7. Read packets from a file
```bash
sudo tcpdump -r capture.pcap
```

### 8. Display packets in ASCII
```bash
sudo tcpdump -A
```

### 9. Display packets in HEX and ASCII
```bash
sudo tcpdump -XX
```

### 10. Filter by source or destination
```bash
sudo tcpdump src 192.168.1.5
sudo tcpdump dst 10.0.0.1
```

---

## 📚 References

- [LinuxConfig: How to use tcpdump](https://linuxconfig.org/how-to-use-tcpdump-command-on-linux)
- [GeeksforGeeks: tcpdump Command in Linux](https://www.geeksforgeeks.org/linux-unix/tcpdump-command-in-linux-with-examples/)
- [Baeldung: Guide to tcpdump](https://www.baeldung.com/linux/tcpdump-command-tutorial)
- [tcpdump Man Page](https://www.tcpdump.org/manpages/tcpdump.1.html)

---

## 🧠 Pro Tips

- Use `tcpdump -D` to list all interfaces.
- Combine filters: `tcpdump -i eth0 'tcp and port 443 and src 192.168.1.10'`
- Use `Wireshark` to analyze `.pcap` files visually.

---

Happy packet sniffing! 🕵️‍♂️
```

Let me know if you'd like this exported as a file or tailored for a specific use case like security auditing or VoIP analysis.