
# Wireshark – Network Traffic Analysis Lab

## 1. Introduction

Wireshark is an open-source network protocol analyzer used to capture and inspect network traffic. It helps understand how devices communicate over a network.

## 2. Objectives

- Understand packet capture and analysis.
- Learn basic network protocols.
- Identify source and destination IP addresses.
- Analyze TCP, UDP, DNS and HTTP traffic.
- Understand Wireshark display filters.

## 3. Tool Used

- Wireshark
- macOS / Linux
- Network interface
- Terminal

## 4. Important Networking Protocols

| Protocol | Purpose |
|---|---|
| TCP | Reliable data transmission |
| UDP | Connectionless communication |
| DNS | Domain name resolution |
| HTTP | Web communication |
| HTTPS | Secure web communication |
| ICMP | Network diagnostic messages |

## 5. Practical Exercises

### Exercise 1: Open Wireshark

1. Launch Wireshark.
2. Select an available network interface.
3. Start packet capture.
4. Observe the captured packets.

### Exercise 2: Filter TCP Traffic

```text
tcp
```

This filter displays TCP packets.

### Exercise 3: Filter UDP Traffic

```text
udp
```

This filter displays UDP packets.

### Exercise 4: Filter DNS Traffic

```text
dns
```

This filter displays DNS queries and responses.

### Exercise 5: Filter HTTP Traffic

```text
http
```

This filter displays HTTP packets when available.

### Exercise 6: Filter by IP Address

```text
ip.addr == 192.168.1.1
```

This filter displays packets involving the specified IP address. Replace it with an IP address from your own lab.

## 6. Understanding Packet Details

Important packet fields include:

- Source Address: Sender's IP address.
- Destination Address: Receiver's IP address.
- Protocol: Communication protocol.
- Length: Size of the packet.
- Info: Additional packet information.

## 7. Practical Lab Procedure

1. Open Wireshark.
2. Select an active network interface.
3. Start capturing traffic.
4. Generate normal network activity, such as visiting a website.
5. Apply TCP, UDP and DNS filters.
6. Inspect packet details.
7. Stop the capture.
8. Save the capture as a PCAP file.

## 8. Security Observations

- Packet analysis helps identify unusual network activity.
- DNS traffic provides information about domain resolution.
- HTTPS encrypts application data in transit.
- Network monitoring helps troubleshoot communication issues.

## 9. Safety Guidelines

- Capture traffic only on networks you own or have permission to monitor.
- Avoid collecting other people's private information.
- Use test traffic for learning and demonstrations.

## 10. Learning Outcomes

- Understood packet capture.
- Learned basic Wireshark filters.
- Identified common network protocols.
- Explored packet details.
- Understood the importance of network traffic analysis.

## 11. Conclusion

This practical exercise introduced Wireshark and demonstrated how network packets can be captured, filtered and analyzed to understand network communication and security.
