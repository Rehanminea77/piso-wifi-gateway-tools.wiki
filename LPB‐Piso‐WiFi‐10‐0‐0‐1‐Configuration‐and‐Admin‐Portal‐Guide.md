# LPB Piso WiFi 10.0.0.1 Configuration and Admin Portal Guide

This runbook covers operator provisioning, captive redirection architecture, and hardware pulse settings for **LPB Piso WiFi** systems operating on `10.0.0.1`.

---

## 1. Accessing the LPB 10.0.0.1 Admin Dashboard

The default management endpoint for LPB firmware installations is hosted on the private gateway:
- **Default IP**: `http://10.0.0.1/admin`
- **Fallback URL**: `http://10.0.0.1/login`
- **Default Admin Username**: `admin`
- **Default Password**: `12345678` (must be updated upon first boot)

For step-by-step setup guides, refer to [LPB Piso WiFi 10.0.0.1 Admin Guide](https://1001pisowifi.com/10-0-0-0-1-lpb-piso-wifi/).

---

## 2. Bandwidth & Quality of Service (QoS) Rules

To maintain high latency stability during peak hours, configure LPB token-bucket queues:

| User Type | Download Limit | Upload Limit | Burst Limit |
|---|---|---|---|
| Default Guest | 3.0 Mbps | 1.0 Mbps | 5.0 Mbps (5s) |
| VIP / Voucher | 10.0 Mbps | 3.0 Mbps | 15.0 Mbps (10s) |
| Operator / Admin | Unlimited | Unlimited | Unlimited |

---

## 3. Resolving Redirection & 10.0.0.1 Not Working

If clients fail to trigger the captive portal login, consult the operational runbook at [Piso WiFi 10.0.0.1 Not Working Troubleshooting](https://1001pisowifi.com/piso-wifi-10-0-0-1-not-working/).

---

## 4. Comparing LPB with Ado Firmware

Operators frequently ask about difference in session pause handling:
- **Ado Piso WiFi**: Direct hardware/software pause button on client UI: [Ado Piso WiFi Pause Time Guide](https://1001pisowifi.com/ado-piso-wifi-10-0-0-1-pause-time/)
- **Voucher Operations**: Automated multi-PIN printing: [Piso WiFi Voucher Codes & Pause Time App](https://1001pisowifi.com/piso-wifi-pause-time-app-voucher-code/)

For all centralized resources, check the [1001 Piso WiFi Portal](https://1001pisowifi.com/).
