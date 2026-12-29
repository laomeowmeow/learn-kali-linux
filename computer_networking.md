[Back to README.md](README.md)

# Computer Networking

Computer Networking is simply how devices talk to each other. Whether you’re loading a website, sending a message, or streaming a movie, your phone or laptop isn’t working alone—it’s having a constant back-and-forth conversation with other computers around the world

You can think of it like sending mail. Every device needs a home address so information knows where to go, a translator (like a contacts list) to turn website names into actual addresses, and rules to make sure messages arrive in the right order—without getting lost or read by the wrong person along the way

---

# Topics

* [Mental Models & Framing](#mental-models--framing)
* [IP Addressing & Subnetting](#ip-addressing--subnetting)
* [Default Gateway & Routing Tables](#Default-Gateway--Routing-Tables)

---

# Mental Models & Framing

Before memorizing commands, it helps to know how to think about the problem. A mental model is just a simple picture in your head of how something works—like imagining a network as a map of roads. Framing is how you look at a problem so you know what to focus on first. Together, they keep you from guessing and help you figure out what to do next

## OSI vs. TCP/IP layers

* **OSI Model** = The Company SOP (Standard Operating Procedure): It is the detailed, step-by-step rulebook that breaks every single task into 7 strict checkpoints. Even if you don't follow the book literally in daily work, you use it to train staff and audit where things went wrong when a mistake happens

* **TCP/IP Model** = The Actual Execution Plan: It is the streamlined, 4-step workflow the team actually uses on the floor to get the job done fast. It combines a few of the SOP's steps together so the real-world internet runs smoothly without unnecessary overhead


![OSI & TCPIP](/media/osi_tcpip.png)

### End-to-End Example: Loading [https://example.com](https://example.com)

| **OSI Layer** | **TCP/IP Layer** | **What Happens in This Request** | **Concrete Example** |
| --- | --- | --- | --- |
| 7. Application | Application | Browser builds the HTTP request (and first resolves the domain via DNS) | GET / HTTP/1.1 with Host: example.com |
| 6. Presentation | Application	| Negotiates TLS, verifies the server certificate, and encrypts the HTTP payload | TLS 1.3 record wrapping the encrypted GET |
| 5. Session | Application | Keeps the connection open for reuse (keep-alive) and tracks stream state | Reused TLS/HTTP session ticket |
| 4. Transport | Transport | Opens a TCP connection using ephemeral client port 51824 to server port 443 | TCP SYN → SYN-ACK → ACK, then segments |
| 3. Network | Internet | Wraps the segment in an IP packet from your IP to example.com's IP (via your router/NAT) | src=192.168.1.10, dst=93.184.216.34, TTL=64 |
| Data Link | Network Access | Frames the packet for the immediate next hop (your Wi-Fi AP/router), not the final server | Ethernet/Wi-Fi frame using your MAC → router's MAC |
| Physical | Network Access | Sends the frame as radio waves (Wi-Fi) or light/electrical pulses (fiber/Ethernet) | RF symbols on 5 GHz channel / bits on NIC |
| | |

---

## IP Addressing & Subnetting

IP addressing gives every host on a network a logical Layer 3 identifier, and subnetting splits a larger IP block into smaller, isolated segments so routing stays fast, broadcast traffic stays contained, and firewall/security boundaries are easier to enforce.

### IP Addressing Basics

* IPv4 (32-bit): Written as four dotted octets (0–255), such as 192.168.1.10

* IPv6 (128-bit): Written in hexadecimal groups, such as 2001:db8::10, designed to eliminate NAT-heavy address exhaustion

* An IP address isn't just a single label—think of it like a landline phone number (Area Code + Local Number) made of two combined parts:
    - the Network bits (the area code showing which network you are on) and;
    - the Host bits (the local number showing which specific device you are)

**Address Categories You Will See Constantly**

| Type | IPv4 Example | IPv6 Example | Where It Lives |
| --- | --- | --- | --- |
| Private (RFC 1918) | 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 | ULA: fc00::/7 (commonly fd00::/8, e.g., fd12:3456:789a::10) | LANs, VMs, containers, VPCs (not routable on public internet) |
| Loopback | 127.0.0.1/8 | ::1/128 | Talks back to the local host itself (localhost) |
| Link-local (APIPA) | 169.254.0.0/16 | fe80::/10 (e.g., fe80::1ff:fe23:4567:890a) | Fallback when DHCP fails |
| Public | Non-RFC1918 addresses | GUA: 2000::/3 (e.g., 2001:db8::10 for docs, 2606:4700:4700::1111 for Cloudflare DNS) | Routed globally across ISPs and cloud edges |
| | | |

**Acronyms**
* APIPA (Automatic Private IP Addressing)

---

## Subnetting & CIDR Notation
Subnetting is the idea of splitting a network into smaller pieces, and CIDR is the modern notation we use to write that split. Before CIDR, networking used rigid "Classful" rules (Class A, B, C) and long subnet masks like `255.255.255.0`; CIDR replaced that old system with a flexible slash shortcut like `/24`

### Cheat Sheet
* **Subnetting (The Concept):** Dividing a network into smaller sections

* **Classic / Classful Notation (The Old Way):** Fixed network sizes (Class A, B, C) written with full dotted-decimal subnet masks (e.g., `192.168.1.0` with mask `255.255.255.0`)

* **CIDR Notation (The Modern Way):** Flexible network sizes of any split written compactly with a slash (e.g., `192.168.1.0/24`)

**Acronyms**
* CIDR (Classless Inter-Domain Routing)

## Default Gateway & Routing Tables
Default gateways and routing tables work together like a post office to direct network traffic—deciding whether data stays on your local network or gets forwarded to outside networks like the internet

* **Default Gateway (The Exit Door)**: Your router's IP address that connects your local network to the outside world. Anytime your computer needs to reach an IP outside its own network (like a website), it sends the traffic here first

* **Routing Table (The Map)**: A list of directions stored on your computer that tells it where to send data. Before sending any traffic, your system checks this list to decide which network connection (Wi-Fi, Ethernet, or VPN) to use

### Routing Tables: How Decisions Are Made
A routing table is a list of rules mapping destination prefixes to a next hop and/or outgoing interface

**Common commands to view the routing table:**
* **Windows:** `route print`
* **Linux:** `ip route`
* **macOS:** `netstat -rn`

**Linux Routing Table Example**
```bash
default via 192.168.1.1 dev eth0 proto dhcp metric 100
```

1. **default** - Target network prefix (default = 0.0.0.0/0)

2. Via/Gateway(192.168.1.1) - Next-hop router IP if the destination isn't directly attached

3. dev eth0 - dev (Device) Interface the kernel sends the frame out of

4. proto - Scope/ Proto, who installed the route (kernel = connected subnet, dhcp, static, BGP/OSPF)

5. metric - Tie-breaker/preference when multiple routes exist (lower usually wins)

[Back to README.md](README.md)