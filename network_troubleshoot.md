[Back to README.md](README.md)

# Basic Network Troubleshoot

Network troubleshooting works best when you check things from the physical cable up to the application. If a lower layer is broken, nothing above it will work

---

# Topics

* [Physical Layer](#Physical-Layer)
* [Local Network Layer](#Local-Network-Layer)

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

2. Check Interface State & Speed in CLI
```bash
# For Windows user - use PowerShell
Get-NetAdapter | Select-Object Name,Status,LinkSpeed

# Output: If the network lost connection the status will show down
Name                               Status       LinkSpeed
----                               ------       ---------
Bluetooth Network Connection       Disconnected 3 Mbps
Wi-Fi                              Up           325 Mbps
Ethernet                           Up           1 Gbps

# For Linux
# Interface Lookup
ip -br link

# Output: The interface name is eth0
default via 192.168.98.254 dev eth0 proto static metric 100

# Link check
ip -br link && ethtool eth0 2>/dev/null | grep -E "Speed|Duplex|Link detected"

# Outpu:
lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>
eth0             UP             00:00:00:00:00:00 <BROADCAST,MULTICAST,UP,LOWER_UP>
        Speed: 325Mb/s
        Duplex: Full
        Link detected: yes
```
3. Swap in a new cable to test the connection, or use a network cable tester to check the existing cable

4. If the cable is in good condition, it could be an issue with the network card or network switch. Replace the faulty hardware and test again

### Troubleshoot Tips - WIFI
1. Toogle Wifi on/off option

2. Unforget the Wifi SSID and re-connect with the wifi password

3. Check wireless signal coverage

4. Restart the Router or Wireless Access Point

---

## Local Network Layer (IP & Gateway)

Check your device have a valid IP address that can reach to the router or wireless access point

### Troubleshoot Tips - use static or DHCP?

If using DHCP, release and renew your IP address with these commands:
```bash
# For Window use PowerShell or CMD CLI
# CMD Single line command
ipconfig /release && ipconfig /renew

# PowerShell Single line command:
ipconfig /release; ipconfig /renew

# For Linux
# Lookup inerface to get network name
nmcli con show

# Release and renew the IP if use DHCP
nmcli con down "<Connection Name>" && nmcli con up "<Connection Name>"
```

### If use static IP address

**For Ubuntu user**
```bash
# 1. Lookup interface for the device name
nmcli con show

# 2. Use nano text editor to open 00-installer-config.yaml config file
sudo nano /etc/netplan/00-installer-config.yaml
```

```bash
# Update the configuration
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:                     # Replace with your actual interface name
      dhcp4: no
      addresses:
        - 192.168.1.50/24     # Your desired static IP and subnet mask
      routes:
        - to: default
          via: 192.168.1.1    # Your router/gateway IP
      nameservers:
        addresses:
          - 1.1.1.1
          - 8.8.8.8
```

```bash
# Test and Apply the Changes
sudo netplan try

sudo netplan apply

# Restart Network service
sudo systemctl restart NetworkManager

# If you have issue with the permission to execute netplan
# Ensure only root have the permission and execute netplan again
sudo chown root:root /etc/netplan/00-installer-config.yaml
sudo chmod 600 /etc/netplan/00-installer-config.yaml
```

**For Kali Linux**

Option 1: Using NetworkManager

```bash
# Find connection profiile name
nmcli con show

# Set the static IP, Gateway and DNS
sudo nmcli con mod "Wired connection 1" ipv4.addresses 192.168.1.50/24
sudo nmcli con mod "Wired connection 1" ipv4.gateway 192.168.1.1
sudo nmcli con mod "Wired connection 1" ipv4.dns "1.1.1.1 8.8.8.8"
sudo nmcli con mod "Wired connection 1" ipv4.method manual

# Apply after modified the configuration
sudo nmcli con down "Wired connection 1" && sudo nmcli con up "Wired connection 1"
```

Option 2: Using /etc/network/interfaces

```bash
# Open the interface file
sudo nano /etc/network/interfaces

# Update the configuration
auto eth0
iface eth0 inet static
    address 192.168.1.50
    netmask 255.255.255.0
    gateway 192.168.1.1
    dns-nameservers 1.1.1.1 8.8.8.8

# Press Ctrl + X the y to save the configuration
# Restart the network service
sudo systemctl restart networking
```

### Confirm IP Address, Subnet, and Default Gateway

```bash
# Linux:
ip -br addr && ip route show default

# Windows PowerShell:
Get-NetIPConfiguration
```

### To ensure the host can connect to router or wireless access point

```bash
# Remember how to get the gateway? 
ip -br addr && ip route show default

# Output:
default via 172.22.144.1 dev eth0 proto kernel onlink 

# Linux - Ping command 
ping -c 4 <Gateway IP>

# Window PowerShell
# Use ping 
ping <Gateway IP>

# or 
Test-Connection <GATEWAY_IP> -Count 4
```

---

### Test Public connection (Internet)

```bash
# Linux - Ping command 
ping -c 4 1.1.1.1 or google.com

# Window PowerShell
# Use ping 
ping 1.1.1.1 or google.com

# or 
Test-Connection 1.1.1.1 or google.com -Count 4
```

### Check DNS Resolution

```bash
# Linux - Ping command 
dig +short example.com

# Window PowerShell 
Resolve-DnsName example.com
```

### Test TCP Port and Firewall

```bash
# Linux: Example nc -zv 192.168.1.1 22
 nc -zv IP_address_or_Domain port_number

 # Window PowerShell: Test-NetConnection -ComputerName 192.168.1.1 -Port 22
 Test-NetConnection -ComputerName <TARGET_IP> -Port <PORT>
```

[Back to README.md](README.md)