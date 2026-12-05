# ICMP Protocol Analysis

## 1. Objective
Capture and inspect ICMP Echo Request and Echo Reply packets.

## 2. Lab Environment
- Windows Host: 192.168.56.1
- Kali Linux VM: 192.168.56.102
- Interface: VirtualBox Host-Only Adapter
- Tool: Wireshark

## 3. Display Filter

```wireshark
icmp
```

## 4. Echo Request

| Field | Value |
|---|---|
| Source IP | 192.168.56.1 |
| Destination IP | 192.168.56.102 |
| ICMP Type | 8 – Echo Request |
| ICMP Code | 0 |
| Reported Length | 32 bytes |

## 5. Echo Reply

| Field | Value |
|---|---|
| Source IP | 192.168.56.102 |
| Destination IP | 192.168.56.1 |
| ICMP Type | 0 – Echo Reply |
| ICMP Code | 0 |
| Reported Length | 32 bytes |

## 6. Analysis
The Echo Request was sent from the Windows host to Kali Linux. The Echo Reply travelled in the reverse direction.

The reported 32-byte value should be described as the ICMP data/payload length only if that is the field from which it was read. It should not automatically be described as the complete frame length.

## 7. Conclusion
ICMP Echo Request and Echo Reply packets were captured and inspected successfully.
