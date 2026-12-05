# UDP and QUIC Traffic Analysis

## 1. Objective
Identify UDP traffic and inspect a QUIC connection in Wireshark.

## 2. Observed UDP Traffic

One observed UDP packet had these details:

| Field | Value |
|---|---|
| Source IP | 192.168.1.17 |
| Destination IP | 142.251.151.119 |
| Source Port | 50060 |
| Destination Port | 443 |

The port number alone does not establish that this packet is QUIC.

## 3. Observed QUIC Traffic

A separate packet was decoded by Wireshark as QUIC.

| Field | Value |
|---|---|
| Source IP | 35.190.80.1 |
| Destination IP | 192.168.1.17 |
| Source Port | 443 |
| Destination Port | 55676 |
| UDP Length | 1258 bytes |
| Protocol Decode | QUIC |

## 4. Display Filters

```wireshark
udp
```

```wireshark
udp.port == 443
```

```wireshark
quic
```

## 5. Analysis
UDP is a transport-layer protocol. QUIC uses UDP as its underlying transport.

Wireshark identified a separate UDP flow as QUIC. The two observed endpoint tuples are documented separately.

## 6. Conclusion
UDP and QUIC traffic were identified and inspected using Wireshark.
