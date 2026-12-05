# TCP Connection Termination Analysis

## 1. Objective

To understand how a TCP connection is terminated using FIN and ACK flags and identify the packets involved in the connection termination process.

## 2. Investigation Environment

| Component | Details |
|---|---|
| Operating System | Windows 11 |
| Packet Analysis Tool | Wireshark 4.6.10 |
| Network Interface | Wi-Fi |
| Protocol | TCP |
| Destination Port | 443 (HTTPS) |

## 3. Packet Analysis

During the investigation, TCP connection termination traffic was observed in Wireshark.

### Observed FIN, ACK Packet

| Field | Observed Value |
|---|---|
| Source IP | `192.168.1.17` |
| Destination IP | `104.20.23.154` |
| Source Port | `63502` |
| Destination Port | `443` |
| TCP Flags | FIN, ACK |

### TCP Flags Interpretation

- **FIN (Finish):** Indicates that the sender has finished sending data and wants to close its sending direction of the TCP connection.
- **ACK (Acknowledgment):** Acknowledges received TCP data or control information.

## 4. TCP Connection Termination Process

TCP normally uses a four-segment termination process:

1. The first endpoint sends a FIN to indicate it has finished sending data.
2. The other endpoint acknowledges the FIN with an ACK.
3. The other endpoint sends its own FIN when it is ready to close its sending direction.
4. The first endpoint acknowledges that FIN with a final ACK.

The observed FIN, ACK packet is evidence of a termination-related TCP segment. The complete four-step exchange was not documented in this investigation.

## 5. Wireshark Display Filters

Filter TCP FIN packets:

```wireshark
tcp.flags.fin == 1
```

Filter TCP ACK packets:

```wireshark
tcp.flags.ack == 1
```

Filter packets containing both FIN and ACK:

```wireshark
tcp.flags.fin == 1 && tcp.flags.ack == 1
```

## 6. Findings

- TCP connection termination-related traffic was identified.
- A FIN, ACK packet was observed from `192.168.1.17` to `104.20.23.154`.
- The source port was `63502` and destination port was `443`.
- The FIN flag indicates that the sender initiated closure of its sending direction.
- The ACK flag indicates acknowledgment information was included in the segment.
- The complete four-way termination sequence was not verified.

## 7. Conclusion

This investigation demonstrated how TCP FIN and ACK flags are used during connection termination. Wireshark helped identify and inspect the termination-related packet.

Further packet analysis would be required to confirm all four segments of the TCP connection termination process.

## 8. Evidence

A separate screenshot of the TCP FIN, ACK packet was not retained. The findings above are documented from the packet values recorded during the investigation.