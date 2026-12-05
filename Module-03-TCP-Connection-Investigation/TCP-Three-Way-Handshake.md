# TCP Three-Way Handshake Investigation

## 1. Objective
Capture and verify the TCP three-way handshake.

## 2. Connection Details

| Field | Value |
|---|---|
| Client IP | 192.168.1.17 |
| Server IP | 104.18.39.21 |
| Client Port | 60762 |
| Server Port | 443 |

## 3. Packet 1 – SYN

- Source IP: 192.168.1.17
- Destination IP: 104.18.39.21
- Source Port: 60762
- Destination Port: 443
- Flags: SYN

The client initiated the connection.

## 4. Packet 2 – SYN-ACK

- Source IP: 104.18.39.21
- Destination IP: 192.168.1.17
- Source Port: 443
- Destination Port: 60762
- Flags: SYN, ACK

The server acknowledged the client's SYN and sent its own SYN.

## 5. Packet 3 – ACK

- Source IP: 192.168.1.17
- Destination IP: 104.18.39.21
- Source Port: 60762
- Destination Port: 443
- Flags: ACK

The client acknowledged the server's response.

## 6. Display Filters

```wireshark
tcp.flags.syn == 1
```

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

```wireshark
tcp.stream eq N
```

Replace N with the actual stream number.

## 7. Conclusion
The three-way handshake was verified:

SYN → SYN-ACK → ACK

This sequence establishes a TCP connection between the client and server.
