# DNS NXDOMAIN Investigation

## 1. Objective
Identify and analyze a DNS response indicating that the requested domain name does not exist.

## 2. Query Generation

Command:

```cmd
nslookup random-host-987654.invalid
```

## 3. Verified DNS Response

| Field | Value |
|---|---|
| Frame Number | 40 |
| Transaction ID | 0x0002 |
| Response Text | No such name |
| Response Code | 3 – NXDOMAIN |
| Source IP | 218.248.114.231 |
| Destination IP | 192.168.1.17 |
| Source Port | 53 |
| Destination Port | 49838 |
| Answer RRs | 0 |
| Authority RRs | 1 |

## 4. Display Filters

```wireshark
dns.flags.rcode == 3
```

```wireshark
dns.flags.response == 1
```

## 5. Analysis
NXDOMAIN means the DNS server reports that the queried name does not exist.

DNS response code 3 identifies NXDOMAIN.

A single NXDOMAIN response is not sufficient evidence of malicious activity. It may result from typing errors, application configuration issues, or other benign causes.

Repeated unusual DNS failures may warrant further investigation when correlated with other evidence.

## 6. Conclusion
Wireshark successfully captured a DNS NXDOMAIN response with response code 3, zero answer records, and one authority record.
