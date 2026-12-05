# Wireshark Display Filters

This document contains useful Wireshark display filters used in the project.

## 1. General IP Filters

```wireshark
ip
```

```wireshark
ip.addr == 192.168.56.102
```

```wireshark
ip.addr == 192.168.56.102 && ip.addr == 192.168.56.103
```

## 2. ICMP Filters

```wireshark
icmp
```

## 3. TCP Filters

```wireshark
tcp
```

```wireshark
tcp.port == 443
```

```wireshark
tcp.flags.syn == 1
```

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

```wireshark
tcp.flags.fin == 1
```

```wireshark
tcp.flags.reset == 1
```

```wireshark
tcp.stream eq N
```

Replace N with the actual TCP stream number.

## 4. UDP and QUIC Filters

```wireshark
udp
```

```wireshark
udp.port == 443
```

```wireshark
quic
```

## 5. DNS Filters

```wireshark
dns
```

```wireshark
dns.flags.response == 1
```

```wireshark
dns.flags.rcode == 3
```

## 6. HTTP Filters

```wireshark
http
```

```wireshark
tcp.port == 80
```

## 7. TLS Filters

```wireshark
tls
```

```wireshark
tls.handshake.type == 1
```

```wireshark
tls.handshake.type == 2
```

```wireshark
tls.app_data
```

## 8. Notes

- `tcp.flags.syn == 1` displays SYN packets, including SYN-ACK packets.
- Add `tcp.flags.ack == 0` to isolate initial SYN packets.
- `dns.flags.rcode == 3` identifies NXDOMAIN responses.
- `tls.handshake.type == 1` identifies Client Hello messages.
- `tls.handshake.type == 2` identifies Server Hello messages.
