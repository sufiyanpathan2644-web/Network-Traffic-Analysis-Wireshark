# Investigation 01 – ICMP Packet Analysis

## Objective
Capture and analyze ICMP network traffic using Wireshark.

## Environment
- Host OS: Windows 11
- Virtualization: Oracle VirtualBox
- Analysis Tool: Wireshark 4.6.10
- Traffic Source: Windows Host
- Destination: Kali Linux VM

## Packet Details

| Field | Value |
|---|---|
| Source IP | 192.168.56.1 |
| Destination IP | 192.168.56.102 |
| Protocol | ICMP |
| TTL | 64 |
| ICMP Type | 0 – Echo Reply |
| Frame Length | 74 bytes |

## Wireshark Display Filter
`icmp`

## Observations
- ICMP traffic was captured successfully.
- An ICMP Echo Reply packet was identified.
- Communication was observed between the Windows host and Kali Linux VM.
- The packet's IPv4 TTL was 64.

## Findings
The captured packet represents an ICMP Echo Reply. It demonstrates ICMP response traffic between the two lab devices.

## Security Assessment
No malicious activity was established from this packet alone.

## Evidence
- 01-ICMP-Traffic-Capture.pcapng
- 07-ICMP-Packet-Structure.png

## Conclusion
Successfully captured and analyzed an ICMP packet using Wireshark. Identified the source and destination IP addresses, TTL, ICMP message type, and frame length.