[← Back](Home)

This menu allows you to track any IP address or domain name to find the path of packets from your system to the target host.

---

## 1️⃣ Standard Traceroute (ICMP/UDP) 🌐

* **Description:** Performs a traditional traceroute using ICMP (Windows) or UDP (Linux/macOS) packets to map the route from your machine to the target host.
* **How It Works:**
    * **Linux/macOS:** Uses `traceroute` command, which sends UDP packets with increasing TTL (Time-To-Live) values.
    * **Windows:** Uses `tracert` command, which sends ICMP Echo Requests.
* **Use Case:**
    * General-purpose path tracing. 📍
    * Diagnosing routing issues or high-latency links. ⏳
* **Requirements:**
    * `traceroute` must be installed (Linux).
    * No elevated privileges needed unless restricted by system policy.

---

## 2️⃣ Firewall-Evasion Traceroute (TCP port 80) (sudo required) (Linux only) 🔥

* **Description:** Performs a traceroute using TCP SYN packets to port 80 (HTTP). This option is for Linux systems only.
* **How It Works:**
    * Sends TCP SYN packets to port 80 (HTTP).
    * Mimics web traffic to bypass firewalls that block standard ping/UDP. 🕵️‍♀️
* **Use Case:**
    * Tracing routes through firewalled networks. 🧱
    * Penetration testing scenarios. 🛡️
* **Requirements:**
    * Requires `sudo` privileges. 🔑
    * Linux systems only. 🐧

---

## Notes 📝

1.  For most networks, **Option 1** is sufficient and faster. 🚀
2.  If **Option 1** fails, try **Option 2** (Linux only).
3.  Always run with necessary privileges for accurate results. ✅

---

## Warnings ⚠️

* **Ethical Use:** Always obtain proper authorization before scanning any network. 🤝
* Unauthorized scanning may violate laws and network policies, leading to serious consequences. 🚨

---
## 📚 Menu
- [Home}(Home)
- [Main Menu Navigation](Main-Menu)
- [Scan full network](Arp-Menu)
- [Ping custom IP](Ping-Menu)
- [Traceroute](Traceroute-Menu)
- [Advanced IP Scan](Advance-IP-Menu)

---
© AiR {Kartik} 2025 | Licensed for Ethical Use Only ⚖️
