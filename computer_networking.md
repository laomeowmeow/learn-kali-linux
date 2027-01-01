[Back to README.md](README.md)

# Computer Networking

Computer Networking is simply how devices talk to each other. Whether you’re loading a website, sending a message, or streaming a movie, your phone or laptop isn’t working alone—it’s having a constant back-and-forth conversation with other computers around the world

You can think of it like sending mail. Every device needs a home address so information knows where to go, a translator (like a contacts list) to turn website names into actual addresses, and rules to make sure messages arrive in the right order—without getting lost or read by the wrong person along the way

---

# Topics

* [Mental Models & Framing](#mental-models--framing)
* [IP Addressing & Subnetting](#ip-addressing--subnetting)
* [Default Gateway & Routing Tables](#Default-Gateway--Routing-Tables)
* [Local Delivery](#Local-Delivery)
* [Name Resolution](#Name-Resolution)
* [Transport & Ports](#Transport--Ports)
* [Boundaries & Security](#Boundaries--Security)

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

Think of this concept about subnetting?
* The house = a larger IP block (e.g., 192.168.1.0/24)
* How many rooms = how many subnets you split that block into
* How many beds = how many usable host IP addresses fit in each subnet (devices like laptops, phones, printers)

**Acronyms**
* CIDR (Classless Inter-Domain Routing)

**The 5 IPv4 Classes**

| Class | 1st Octet Range | Default Mask / CIDR | Purpose | Rough Scale |
 --- | --- | --- | --- | --- |
| Class A | 1 – 126 | 255.0.0.0 (/8) | Very large networks | ~16.7M hosts per block |
| Class B | 128 – 191 | 255.255.0.0 (/16) | Medium/large networks | ~65.5K hosts per block |
| Class C | 192 – 223 | 255.|255.255.0 (/24) | Small/LAN networks | 254 usable hosts per block |
| Class D | 224 – 239 | N/A | MulticastNot for host assignment |
| Class E | 240 – 255 | N/A | Experimental / reserved | Not for general routing |
| | | | |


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

### Longest Prefix Match (LPM)
Longest Prefix Match (LPM)—often called the Golden Rule of IP routing—is the decision algorithm a router uses to pick the best route from its routing table when multiple entries match a packet's destination IP address. Always choose the route with the most specific (longest) subnet mask / prefix length, regardless of where it appears in the table

**Concrete Example**

Suppose a packet arrives with destination IP 192.24.14.55, and the router's forwarding table contains:

| Prefix (CIDR) | Address Range | Prefix Length | Next Hop | Matches 192.24.14.55? |
| --- | --- | --- | --- | --- |
| 0.0.0.0/0 | 0.0.0.0 – 255.255.255.255 | /0 | ISP Default Gateway | Yes (fallback) |
| 192.24.0.0/18 | 192.24.0.0 – 192.24.63.255 | /18 | Router D | Yes |
| 192.24.12.0/22 | 192.24.12.0 – 192.24.15.255 | /22 | Router B | Yes |
| 192.24.16.0/24 | 192.24.16.0 – 192.24.16.255 | /24 | Router C | No |
| | | | |

## Local Delivery
Local Delivery (Layer 2) is how devices find and talk to neighbors on the same network—like two laptops in the same room or your device handing a packet to your Wi-Fi router. While IP addresses handle the big-picture destination, Layer 2 handles the hop-by-hop handoff using MAC addresses and frames

On a local network, switches keep traffic organized so frames go to the right port, and ARP acts like a quick roll call that maps a local IPv4 address to a MAC address. Even when you visit a website across the world, your computer still uses Layer 2 first just to get out of its own front door

**Three pieces make that work:**

* MAC Addresses (Hardware IDs): A unique identifier (like 00:1a:2b:3c:4d:5e) burned into or assigned to a network card so devices on the same link can tell each other apart

* Switches (Local Traffic Directors): Learns which MAC address sits on which port and forwards frames only to the right device instead of shouting to everyone

* Address Resolution Protocol (ARP), The Local Directory: In IPv4, asks "Who has 192.168.1.1?" so your device can learn the neighbor's MAC address before sending a frame

* Dynamic Host Configuration Protocol (DHCP) is a network management protocol that automatically assigns an IP address and other essential network settings to a device when it connects to a network

### Quick checks:
You can inspect the table with command: arp -a (or ip neigh on Linux)

---

## Name Resolution

### Domain Name System (DNS) 
DNS is the internet’s phonebook—it translates human-friendly domain names (like example.com) into numerical IP addresses (like 93.184.216.34) that computers use to connect to each other


### Common DNS Record Types

* A / AAAA: Maps a domain name to an IPv4 (A) or IPv6 (AAAA) address
* CNAME: Points one domain name to another domain name (an alias)
* MX: Directs email to the right mail servers for that domain
* TXT: Stores text notes, often used to verify domain ownership or prevent email spam

### DNS troubleshoot command

You can use **dig, nslookup, and resolvectl** to see which DNS server your system is asking, what records it gets back, and where a lookup might be failing

## Transport & Ports
The Transport Layer (Layer 4) and ports work together to deliver data from the network to the exact application running on your computer. While an IP address gets data to the right device (like the street address of an apartment building), a port acts like the apartment number, directing that traffic to the right program (such as your web browser, an SSH session, or a game)

### What Are Ports?
A port is a virtual 16-bit number (ranging from 0 to 65,535) used by your operating system to keep different network conversations separate.

**Ports are divided into three standard ranges:**

* Well-Known Ports (0–1023): Reserved for core system services and standard protocols (e.g., 22 for SSH, 53 for DNS, 80 for HTTP, 443 for HTTPS)

* Registered Ports (1024–49151): Assigned to specific software applications and databases (e.g., 3306 for MySQL, 51820 for WireGuard)

* Dynamic / Ephemeral Ports (49152–65535): Temporary ports your OS automatically assigns as a "return address" when your device initiates an outbound connection

### Two Main Transport Protocols: TCP vs. UDP

The Transport Layer relies on two primary protocols to move data between ports, each built for a different priority:

| Feature | TCP (Transmission Control Protocol) | UDP (User Datagram Protocol) |
| --- | --- | --- |
| Connection | Connection-oriented (uses a 3-way handshake: SYN, SYN-ACK, ACK) | Connectionless (sends data immediately without a handshake) |
| Reliability | Guaranteed delivery—resends lost packets and puts them back in order | Best-effort delivery—does not resend lost packets or fix ordering |
| Speed & Overhead | Slower, heavier header due to tracking and acknowledgments | Faster, lightweight header with minimal delay |
| Best Use Cases | Web browsing (HTTPS), SSH, file transfers, email | Live video/voice calls, online gaming, DNS lookups, VPN tunnels |
| | |

### What is socket?

When your device communicates over a network, it pairs an IP address with a port number to create a socket

* Server side: Listens on a fixed, predictable port (like :22 for SSH) waiting for incoming requests

* Client side: Opens a random ephemeral port (like :54321) to send the request and receive the reply

### Useful Commands to Inspect Ports

* Linux: ss -tulnp (shows TCP/UDP listening ports and the programs using them)

* Windows: netstat -ano (shows active ports and their Process IDs)

---

## Boundaries & Security

Boundaries & Security is how you separate trusted internal systems from untrusted networks and control what is allowed to cross. Rather than leaving every host directly reachable, networks use NAT to translate addresses, firewalls to filter traffic by IP, port, and direction, segmentation to isolate tiers (like web vs. database), and TLS/VPNs to keep traffic private in transit

Think of it as defense in depth: even if one layer is misconfigured—like a reverse proxy or exposed port—the next boundary still limits how far an attacker can move

### Why Boundaries Exist
hink of a network like an office building: walls (subnets/VLANs) divide the space into rooms, and locks (firewalls/ACLs) stop unauthorized people from walking in—so one unlocked door never compromises the whole building

* NAT (Network Address Translation): Hides private subnets (10.0.0.0/8, 192.168.0.0/16) behind shared public IPs and tracks outbound state—acting as a rough boundary, though not a substitute for real policy

* Firewalls & Security Groups: Enforce allow/deny rules by source/destination IP, port, protocol, and direction (host-level like ufw/Windows Firewall, plus network/cloud-edge rules)

* Segmentation & Zones (VLANs / Subnets): Keep databases, caches, and admin planes off the public-facing tier so a frontend bug cannot directly hit storage

* TLS / Tunnels (VPNs & SSH): Protect data in transit (encryption, identity, integrity) when traffic crosses untrusted networks

[Back to README.md](README.md)