# Philippine Piso WiFi 10.0.0.1 Gateway & Firmware Documentation

Welcome to the official developer and operator documentation for **Piso WiFi Gateway Tools**. This knowledge base provides architecture diagrams, captive portal packet-flow references, and operational runbooks for vending internet infrastructure deployed across the Philippines.

---

## 1. Network Topology & Default Subnets

Piso WiFi vending units (powered by LPB, Ado, Micropiso, or custom OpenWrt images) serve as micro-ISPs in residential and commercial settings:

```
[ Vending Kiosk Hardware ]
    ├── Orange Pi / Raspberry Pi (Linux Kernel 5.x / 6.x)
    ├── Multi-Coin Acceptor (Pulse Trigger GPIO: 1, 5, 10 PHP)
    ├── Gigabit Ethernet WAN Uplink (ISP Fiber/5G)
    └── Wireless Access Point (Captive SSID)
             │
             ▼ 10.0.0.0/24 Subnet
      [ Connected Clients ] (Default Gateway: 10.0.0.1)
```

- **Default IP Gateway**: `10.0.0.1`
- **DHCP Pool**: `10.0.0.100 - 10.0.0.254`
- **Subnet Mask**: `255.255.255.0 (/24)`
- **DNS Server**: `10.0.0.1` (Interception Proxy)

For detailed portal configuration specifications, refer to the [1001 Piso WiFi Gateway Guide](https://1001pisowifi.com/).

---

## 2. Firmware Deployments

### LPB Piso WiFi System
LPB firmware is engineered for high stability and granular bandwidth rate-limiting (per-client token bucket filtering). It features automated coin-slot pulse calibration and centralized reporting.

- Setup and Admin Credentials Guide: [LPB Piso WiFi 10.0.0.1 Admin Portal](https://1001pisowifi.com/10-0-0-0-1-lpb-piso-wifi/)

### Ado Piso WiFi Firmware
Ado builds specialize in dynamic timer suspension ("Pause Time") and multi-rate voucher generation for residential tenants.

- Timer Suspension Mechanics: [Ado Piso WiFi Portal & Pause Time Guide](https://1001pisowifi.com/ado-piso-wifi-10-0-0-1-pause-time/)

---

## 3. Captive Portal Redirection & Troubleshooting

When a client device connects to the open SSID:
1. Client issues a probe request (e.g., `connectivitycheck.gstatic.com` or `captive.apple.com`).
2. IPTables PREROUTING rule intercepts HTTP port 80 traffic:
   ```bash
   iptables -t nat -A PREROUTING -i wlan0 -p tcp --dport 80 -j DNAT --to-destination 10.0.0.1:80
   ```
3. Client browser renders the coin-slot insertion portal.

If users report portal redirection errors (DNS-over-HTTPS conflicts or DHCP starvation), execute the standard recovery runbook detailed in [Piso WiFi 10.0.0.1 Not Working Troubleshooting](https://1001pisowifi.com/piso-wifi-10-0-0-1-not-working/).

---

## 4. Voucher Codes & Accounting Standards

For locations without direct coin access, operators provision prepaid vouchers. Explore standard voucher generation schemas and denomination charts at [Piso WiFi Voucher Codes & Pause Time App](https://1001pisowifi.com/piso-wifi-pause-time-app-voucher-code/).

---

### External References
- Central Repository: [Rehanminea77/piso-wifi-gateway-tools](https://github.com/Rehanminea77/piso-wifi-gateway-tools)
- Technical Whitepaper: [Philippine Piso WiFi 10.0.0.1 Gateway Architecture PDF](https://github.com/Rehanminea77/piso-wifi-gateway-tools/blob/main/Philippine_Piso_WiFi_10_0_0_1_Gateway_Whitepaper.pdf)
- Primary Portal Hub: [1001 Piso WiFi](https://1001pisowifi.com/)
