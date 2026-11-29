
# Network Reconnaissance – Practical Lab

## 1. Introduction

Network reconnaissance is the process of collecting information about a network, its devices, IP addresses, services, and communication protocols.

It is an important initial step in understanding network security.

## 2. Objectives

- Understand IP and MAC addresses.
- Learn DNS and its working.
- Understand common network ports and protocols.
- Differentiate passive and active reconnaissance.
- Practice basic network information gathering.

## 3. Important Networking Concepts

### IP Address
An IP address is a logical address assigned to a device on a network.

Example: 192.168.1.10

### MAC Address
A MAC address is a hardware identifier assigned to a network interface.

Example: 00:1A:2B:3C:4D:5E

### DNS
Domain Name System (DNS) converts domain names into IP addresses.

Example: google.com is resolved to an IP address.

### Common Network Ports

| Port | Protocol | Purpose |
|---|---|---|
| 20/21 | FTP | File Transfer |
| 22 | SSH | Secure Remote Login |
| 25 | SMTP | Email Transfer |
| 53 | DNS | Domain Resolution |
| 80 | HTTP | Web Communication |
| 443 | HTTPS | Secure Web Communication |
| 3306 | MySQL | Database Service |

## 4. TCP vs UDP

### TCP
- Connection-oriented protocol.
- Provides reliable data delivery.
- Uses acknowledgements.
- Example: HTTPS communication.

### UDP
- Connectionless protocol.
- Faster with lower overhead.
- Does not guarantee delivery.
- Example: DNS queries.

## 5. Passive vs Active Reconnaissance

### Passive Reconnaissance
Collecting information without directly interacting with the target system.

Examples:
- Public DNS information.
- Public websites.
- Publicly available documentation.

### Active Reconnaissance
Collecting information by directly interacting with an authorized target.

Examples:
- Ping tests.
- Port scanning in an authorized lab.
- Network service discovery.

## 6. Practical Exercises

### Exercise 1: Check IP Configuration

Linux:
```bash
ip addr
```

macOS:
```bash
ifconfig
```

### Exercise 2: Check Network Connectivity

```bash
ping -c 4 127.0.0.1
```

### Exercise 3: Perform DNS Lookup

```bash
nslookup example.com
```

### Exercise 4: Check DNS Information

```bash
dig example.com
```

### Exercise 5: View Network Connections

Linux:
```bash
ss -tuln
```

macOS:
```bash
netstat -an
```

### Exercise 6: Trace Network Route

macOS/Linux:
```bash
traceroute example.com
```

## 7. Security Observations

- IP addresses help identify devices on a network.
- MAC addresses identify network interfaces.
- DNS plays an important role in internet communication.
- Open ports may expose services to potential security risks.
- Reconnaissance should only be performed on authorized systems.

## 8. Learning Outcomes

- Understood basic networking concepts.
- Learned the difference between IP and MAC addresses.
- Explored DNS resolution.
- Understood TCP and UDP protocols.
- Practiced basic network information gathering.

## 9. Conclusion

This practical exercise provided an introduction to network reconnaissance and helped develop an understanding of network identification, communication protocols, and basic security assessment.
