# HTTP Traffic Investigation

## 1. Objective
Capture and analyze HTTP request and response traffic using Wireshark.

## 2. Traffic Generation

Command:

```cmd
curl.exe http://neverssl.com/
```

Capture interface: Windows host Wi-Fi.

## 3. Observed HTTP Details

| Field | Observation |
|---|---|
| HTTP Request Method | GET |
| HTTP Response Status | 200 OK |
| Destination Port | 80 |

## 4. Display Filters

```wireshark
http
```

```wireshark
tcp.port == 80
```

## 5. Analysis
The capture showed an HTTP GET request and a successful HTTP `200 OK` response.

The HTTP stream was inspected using Wireshark's Follow TCP Stream feature.

## 6. Security Observation
HTTP traffic is not encrypted in transit. Depending on the captured content, request headers and response data may be visible.

## 7. Conclusion
HTTP request and response traffic was successfully captured and inspected.
