# TCP Protocol Analysis

## 1. Objective
Analyze TCP traffic and understand TCP connection establishment.

## 2. Traffic Generation

Command:

```cmd
curl.exe --http1.1 -I --no-keepalive https://example.com
```

Capture interface: Windows host Wi-Fi.

## 3. TCP Three-Way Handshake

| Step | Source IP | Destination IP | Source Port | Destination Port | Flags |
|---|---|---|---|---|---|
| 1 | 192.168.1.17 | 104.20.23.154 | 56398 | 443 | SYN |
| 2 | 104.20.23.154 | 192.168.1.17 | 443 | 56398 | SYN, ACK |
| 3 | 192.168.1.17 | 104.20.23.154 | 56398 | 443 | ACK |

## 4. Analysis
- SYN: Client initiates the connection.
- SYN-ACK: Server acknowledges the request and responds.
- ACK: Client acknowledges the server response.

## 5. Display Filters

```wireshark
tcp
```

```wireshark
tcp.port == 443
```

```wireshark
tcp.flags.syn == 1
```

## 6. Conclusion
The capture showed the TCP three-way handshake used to establish a connection between the client and remote server.
