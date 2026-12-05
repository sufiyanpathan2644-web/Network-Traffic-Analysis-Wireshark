# Network Traffic Analysis and Threat Detection using Wireshark

## Project Overview

This project focuses on practical network traffic analysis and threat investigation using Wireshark and Nmap.

The objective is to understand network communication, analyze different protocols, investigate TCP connections, identify DNS errors, and perform basic network reconnaissance analysis.

The project simulates selected tasks relevant to a Security Operations Center (SOC) Analyst.

## Objectives

- Capture and analyze network traffic using Wireshark.
- Understand TCP, UDP, DNS, HTTP, HTTPS/TLS, and ICMP protocols.
- Analyze TCP three-way handshakes and connection termination.
- Investigate DNS queries and NXDOMAIN responses.
- Practice packet analysis using Wireshark display filters.
- Document findings in an investigation-oriented format.

## Lab Environment

| Component | Details |
|---|---|
| Host OS | Windows 11 |
| Virtualization | Oracle VirtualBox |
| Attacker VM | Kali Linux |
| Target VM | Windows 11 |
| Packet Analysis Tool | Wireshark 4.6.10 |
| Lab Network | VirtualBox Host-Only Network |

### Lab IP Configuration

| Device | IP Address |
|---|---|
| Windows Host | 192.168.56.1 |
| Kali Linux | 192.168.56.102 |
| Windows 11 VM | 192.168.56.103 |

## Project Modules

### Module 01 – Network Traffic Capture

- Wireshark installation and interface identification.
- Network traffic capture.
- ICMP packet capture.
- Packet structure and Ethernet header inspection.

### Module 02 – Protocol Analysis

Protocols investigated:

- TCP – Transmission Control Protocol
- UDP – User Datagram Protocol
- QUIC – Quick UDP Internet Connections
- DNS – Domain Name System
- HTTP – Hypertext Transfer Protocol
- HTTPS/TLS – Encrypted communication
- ICMP – Internet Control Message Protocol

Practical observations included TCP communication, DNS queries and responses, HTTP GET requests, TLS handshakes, encrypted application data, and ICMP Echo Request/Reply packets.

DHCP analysis was not completed.

### Module 03 – TCP Connection Investigation

Investigations performed:

- TCP Three-Way Handshake (SYN, SYN-ACK, ACK).
- TCP Connection Termination (FIN/ACK).

TCP RST and retransmission analysis were not performed.

### Module 04 – DNS Investigation

- DNS query and response analysis.
- DNS NODATA response observation.
- DNS NXDOMAIN response investigation.
- DNS response-code analysis.

Suspicious DNS query pattern analysis was not completed.

## Tools and Technologies

- Wireshark
- Kali Linux
- Windows 11
- Oracle VirtualBox
- Command Prompt
- Linux Terminal

## Learning Outcomes

- Developed practical understanding of network protocols.
- Learned to inspect TCP connection establishment and termination.
- Analyzed DNS responses, including NXDOMAIN.
- Practiced packet filtering and packet-detail inspection.
- Documented network investigation findings.

## Disclaimer

This project was conducted in a controlled virtual lab environment using personally configured virtual machines.

All scanning activities were limited to the authorized lab target.

## Author

Cybersecurity Learner | Aspiring SOC Analyst

This repository documents practical learning and hands-on network traffic investigation.
