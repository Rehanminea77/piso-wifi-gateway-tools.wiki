# Piso WiFi 10.0.0.1 Not Working: Captive Portal Troubleshooting Runbook

This technical runbook details fault diagnosis, network layer packet traces, and client-side remediation for users and technicians experiencing **10.0.0.1 gateway unreachable** or **captive portal failed to load** on Philippine Piso WiFi systems.

---

## 1. Symptom Categorization

| Error Code / Symptom | Root Cause | Remediation Protocol |
|---|---|---|
| `ERR_CONNECTION_REFUSED` | Web server process (`lighttpd`/`nginx`) halted | Power cycle kiosk board or trigger soft reboot |
| `ERR_NAME_NOT_RESOLVED` | DoH (DNS-over-HTTPS) active on mobile client | Disable Secure DNS in Chrome / Safari / Android |
| Browser redirects to Google Search | Inputting raw IP without protocol specifier | Explicitly type `http://10.0.0.1` in address bar |
| Infinite Loading / Timeout | IP conflict / Exhausted DHCP lease pool | Forget Wi-Fi network and reconnect |

For complete diagnostic checklists and visual walk-throughs, read the comprehensive [Piso WiFi 10.0.0.1 Not Working Guide](https://1001pisowifi.com/piso-wifi-10-0-0-1-not-working/).

---

## 2. Client-Side Step-by-Step Fixes

### Disable Private DNS / Secure DNS
Modern mobile operating systems (Android 11+, iOS 14+) enforce DNS-over-HTTPS by default. Because Piso WiFi relies on local DNS interception to redirect to `10.0.0.1`, DoH breaks the captive portal loop.
- **Android:** Settings -> Network & Internet -> Private DNS -> Set to **Off**.
- **Chrome:** Settings -> Privacy and security -> Use Secure DNS -> Set to **Off**.

### Clear Static IPv4 Configurations
Ensure the client Wi-Fi interface is set to **DHCP (Dynamic)** rather than Static IP to avoid subnet masking conflicts with the `10.0.0.0/24` range.

---

## 3. Operator Backend Diagnostics

Connect via SSH to the single-board computer:
```bash
# 1. Verify lighttpd or nginx status
systemctl status lighttpd

# 2. Check iptables PREROUTING captive redirect rules
iptables -t nat -L PREROUTING -v -n --line-numbers

# 3. Inspect DHCP active leases
cat /var/lib/misc/dnsmasq.leases
```

---

### Related Documentation
- Admin Portal Setup: [LPB Piso WiFi 10.0.0.1 Admin Guide](https://1001pisowifi.com/10-0-0-0-1-lpb-piso-wifi/)
- Timer Suspension Troubleshooting: [Ado Piso WiFi Pause Time](https://1001pisowifi.com/ado-piso-wifi-10-0-0-1-pause-time/)
- Vouchers & Pricing: [Piso WiFi Voucher Codes](https://1001pisowifi.com/piso-wifi-pause-time-app-voucher-code/)
- Central Hub: [1001 Piso WiFi Portal](https://1001pisowifi.com/)
