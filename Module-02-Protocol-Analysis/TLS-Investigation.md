# HTTPS/TLS Traffic Investigation

## 1. Objective
Inspect TLS handshake messages and encrypted application data.

## 2. Traffic Generation

Command:

```cmd
curl.exe --http1.1 -I https://example.com
```

Capture interface: Windows host Wi-Fi.

## 3. Observed TLS Components

| Component | Result |
|---|---|
| Client Hello | Verified |
| Server Hello | Verified |
| Encrypted Application Data | Verified |

Both TLS 1.2 and TLS 1.3 traffic appeared in the captures.

## 4. Observed SNI Values

The Client Hello screenshot showed two hostnames in separate connections:

- `threat.api.mcafee.com`
- `example.com`

These values belong to separate observed connections.

## 5. Display Filters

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

## 6. Analysis
- Client Hello: Begins TLS negotiation.
- Server Hello: Server responds with selected negotiation parameters.
- Application Data: Encrypted application data carried within TLS records.

The application data contents were encrypted in the capture.

## 7. Conclusion
TLS Client Hello, Server Hello, and encrypted application-data records were identified using Wireshark.
