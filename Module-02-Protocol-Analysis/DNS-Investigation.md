# DNS Query and Response Analysis

## 1. Objective
Capture and inspect DNS queries using Wireshark.

## 2. Query Generation

Command:

```cmd
nslookup -type=A example.com
```

## 3. Observed DNS Query

| Field | Value |
|---|---|
| Queried Domain | example.com |
| Query Type | A |
| Source IP | 192.168.1.17 |
| Destination IP | 218.248.114.231 |
| Source Port | 60712 |
| Destination Port | 53 |

## 4. Display Filter

```wireshark
dns
```

For DNS responses:

```wireshark
dns.flags.response == 1
```

## 5. Analysis
A DNS A query for `example.com` was captured from the Windows host to the DNS server.

The exact resolved IP address and response code for this initial query were not recorded in the available findings. Do not add unverified response details.

## 6. Conclusion
DNS query traffic was captured and inspected, including the queried domain, query type, IP addresses, and ports.
