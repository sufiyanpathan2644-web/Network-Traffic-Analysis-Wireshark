# Tools and Resources

## 1. Tools Used

| Tool | Purpose |
|---|---|
| Wireshark 4.6.10 | Network packet capture and protocol analysis |
| Kali Linux | Linux-based environment for network investigation |
| Windows 11 | Host operating system and virtual machine target |
| Oracle VirtualBox | Virtual machine creation and network configuration |
| Command Prompt | Generate HTTP, HTTPS, DNS, and ICMP traffic |
| Linux Terminal | Execute network commands and connectivity tests |

## 2. Lab Environment

The project was performed using a controlled virtual lab environment.

| Component | Configuration |
|---|---|
| Host OS | Windows 11 |
| Attacker VM | Kali Linux |
| Target VM | Windows 11 |
| Virtualization | Oracle VirtualBox |
| Packet Analyzer | Wireshark 4.6.10 |
| Network Type | VirtualBox Host-Only Network |

### Lab IP Configuration

| Device | IP Address |
|---|---|
| Windows Host | `192.168.56.1` |
| Kali Linux VM | `192.168.56.102` |
| Windows 11 VM | `192.168.56.103` |

**Network Interface:** VirtualBox Host-Only Ethernet Adapter (`Ethernet 2`).

## 3. Commands Used

### ICMP Traffic

```cmd
ping 192.168.56.102
```

### HTTP Traffic

```cmd
curl.exe http://neverssl.com/
```

### HTTPS Traffic

```cmd
curl.exe --http1.1 -I --no-keepalive https://example.com
```

### DNS Query

```cmd
nslookup -type=A example.com
```

### DNS NXDOMAIN Investigation

```cmd
nslookup random-host-987654.invalid
```

## 4. Wireshark Display Filters

The following filters were used during network traffic analysis.

| Protocol | Display Filter |
|---|---|
| TCP | `tcp` |
| UDP | `udp` |
| QUIC | `quic` |
| DNS | `dns` |
| HTTP | `http` |
| TLS | `tls` |
| ICMP | `icmp` |
| TCP SYN | `tcp.flags.syn == 1` |
| TCP FIN | `tcp.flags.fin == 1` |
| DNS NXDOMAIN | `dns.flags.rcode == 3` |
| TLS Client Hello | `tls.handshake.type == 1` |
| TLS Server Hello | `tls.handshake.type == 2` |
| TLS Application Data | `tls.app_data` |

For additional filters, refer to [display-filters.md](display-filters.md).

## 5. Learning Resources

The following official documentation was used as a reference for understanding the tools and protocols.

- [Wireshark Documentation](https://www.wireshark.org/docs/)
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/)
- [Kali Linux Documentation](https://www.kali.org/docs/)
- [Oracle VirtualBox Documentation](https://www.virtualbox.org/manual/)
- [Microsoft Learn – Windows Networking](https://learn.microsoft.com/en-us/windows-server/networking/)

## 6. Skills Practiced

- Network traffic capture and packet inspection.
- TCP connection establishment and termination analysis.
- UDP and QUIC traffic identification.
- DNS query and response analysis.
- DNS NXDOMAIN investigation.
- HTTP request and response analysis.
- HTTPS/TLS handshake inspection.
- ICMP Echo Request and Echo Reply analysis.
- Wireshark display-filter usage.

## 7. Security and Safety

- All lab investigations were conducted using a controlled virtual environment.
- Only authorized systems and networks should be monitored.
- Packet captures should be reviewed before being published.
- Sensitive information such as credentials, cookies, session tokens, and personal browsing data should not be exposed in public repositories.

