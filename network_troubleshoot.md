[Back to README.md](README.md)

# Basic Network Troubleshoot

Network troubleshooting works best when you check things from the physical cable up to the application. If a lower layer is broken, nothing above it will work

---

# Topics

* [Physical Layer](#Physical-Layer)

---

## Physical Layer

Physical layer (Layer 1) covers the transmission medium and raw signaling—cables, fiber, connectors, and radio waves—not the full logic of switches, routers, or firewalls. Hardware boxes are often multi-layer appliances (a router contains Layer 1 ports, Layer 2 interfaces, and Layer 3 routing)

### What is Network Cable

![Network Cable](/media/network-cable.jpg)

A network cable is the physical Layer 1 highway that carries raw bits between devices—either as electrical pulses inside twisted copper pairs or as light pulses inside glass/plastic fiber. Even though a cable itself has no IP address or firewall logic, a bad cable, wrong category, or loose plug can still make a healthy network look completely dead.

**Main Types of Network Cables**

| Cable Type | Signal Medium | Typical Max Speed (up to ~100 m copper) | Best Use Case |
| --- | --- | --- | --- |
| Cat5e | Copper (UTP) | 1 GbpsLegacy home/LAN links; avoid for new runs |
| Cat6 | Copper (UTP/STP) | 10 Gbps (short runs, ~55 m) / 1 Gbps (100 m) | Standard office, VM host, and home wired drops |
| Cat6A  Copper (usually shielded)10 Gbps (full 100 m) | High-interference racks, PoE+, new cabling |
| Fiber Optic (OM3/OM4/OS2) | Light (glass)10G–100G+ (farther than copper) | Between switches, racks, buildings, ISP handoffs |
| | | |


**Standard RJ45 Pinout Reference (Pins 1–8)**

| Pin | T568B (most common) | T568A |
| --- | --- | --- |
| 1 | White/orange | White/green |
| 2	| Orange | Green |
| 3 | White/green | White/orange |
| 4 | Blue | Blue |
| 5 | White/blue | White/blue |
| 6 | Green | Orange |
| 7 | White/brown | White/brown |
| 8 | Brown | Brown |
| | |

### Troubleshoot Tips - Cable

1. Inspect Plugs & Link LEDs

[Back to README.md](README.md)