# Basic Kali Linux - NMAP

NMAP is a network mapper(A network discovery tools) to get three core questions:
1. Which hosts are up?

2. Which ports are listening?

3. What services and versions are behind them?

**Real-World Summary by Role**

| Role | How They Use Nmap |
| --- | --- |
| System / Network Admins | Mapping network inventory, verifying uptime, and troubleshooting firewall blocks |
| Security Auditors / Defenders | Auditing exposed ports, finding outdated software, and confirming compliance |
| Penetration Testers | Performing initial reconnaissance to plan where to focus deeper testing |

## Core Commands

| Command | What you learn |
| --- | --- |
| nmap -sn | Host discovery |
| nmap -p- | Full TCP port scanning |
| nmap -p <port number> | Scan specific port or port in range |
| nmap -sV | Service detection |
| nmap -O | OS detection |
| nmap -A | Advanced service and OS detection |
| nmap -sS | TCP SYN Stealth Scan |
| | |

## Practice the comand the explanation

1. Use your server or device IP Address. If get lookup IP address with this command:
```bash
# Lookup IP Address and router gateway
ip -br addr && ip route
```

2. Use nmap -sn to discover which devices (IP addresses) are currently online in the network without checking their open ports
```bash
nmap -sn <ip address or ip range with subnet>

# Output:
# Version of NMAP:              Starting Nmap 7.993 ( https://nmap.org ) at 2027-01-02 19:40 +0800
# Nmap scan report for:         Nmap scan report for 192.168.x.x
# Host is up with latency:      Host is up (0.00024s latency).
# MAC Address and manufacturer: MAC Address: 00:00:00:00:00:00 (Intel Corporate)
# No of host was found online:  Nmap done: 1 IP address (1 host up) scanned in 4.60 seconds
```