# 🧠 ARP Menu – Omni Scanner

[← Back](Home)

This menu provides three methods to identify and analyze devices on your network.

---

## 1. ⚡ Fast Scan: All IPs on Network (Less Detailed)

**Purpose**  
Rapidly discover all active devices on the local network.

**Technical Details**  
- **Method:** ARP (Address Resolution Protocol) scanning  
- **How It Works:**
  - Broadcasts ARP requests across the network.
  - Lists devices that respond with their IP and MAC addresses.
- **Speed:** Completes in seconds (covers 254 IPs in under 3 seconds approx)

**Requirements**  
- Full Functionality Mode (raw packet crafting)  
- Local network access (does not work across subnets)

**When to Use**
- Quickly audit connected devices (e.g., home/office networks)  
- Identify unauthorized devices (e.g., intruders on a Wi-Fi network)

**Availability**  
- Linux only with Full Functionality mode

**Limitations**
- No port or service details  
- Limited to the local subnet

---

## 2. 🎯 Fast Scan: Specific IP(s) (Less Detailed)

**Purpose**  
Quickly check the status of specific IP addresses.

**Technical Details**  
- **Method:** ICMP ping sweep  
- **How It Works:**
  - Sends ICMP echo requests to specified IPs
  - Identifies responsive hosts

**Speed**  
Faster than Nmap-based scans

**When to Use**
- Verify if specific hosts are online  
- Quick connectivity checks

**Limitations**
- Less detailed than Nmap scans  
- May be blocked by firewalls

---

## 3. 🔍 Deep Scan: Specific IP(s) (More Detailed, Slower)

**Purpose**  
Perform an in-depth analysis of specific IPs or ranges.

**Technical Details**  
- **Method:** Nmap-based scanning  
- **How It Works:**
  - Uses `nmap <IP range>` to probe ports, services, and host behavior
  - Can detect:
    - Open/closed ports
    - Running services (e.g., HTTP, SSH)
    - Operating system fingerprints

**Speed**  
Slower due to comprehensive checks (seconds to minutes)

**When to Use**
- Security audits of critical devices (e.g., servers, routers)  
- Troubleshooting connectivity or service issues

**Example Commands**
```bash
nmap 192.168.1.1-50   # Scans IPs 1 to 50
nmap 192.168.1.10     # Scans a single IP

___

## 📚 Menu
- [Home}(Home)
- [Main Menu Navigation](Main-Menu)
- [Scan full network](Arp-Menu)
- [Ping custom IP](Ping-Menu)
- [Traceroute](Traceroute-Menu)
- [Advanced IP Scan](Advance-IP-Menu)
___
© AiR (Kartik) 2025 | Licensed for Ethical Use Only
