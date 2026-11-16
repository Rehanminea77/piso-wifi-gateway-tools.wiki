# Ado Piso WiFi 10.0.0.1 Pause Time Configuration & Architecture

This engineering runbook documents the timer suspension ("Pause Time") subsystem implemented in **Ado Piso WiFi** firmware deployed across coin-operated internet vending hardware in the Philippines.

---

## 1. The Pause Time Mechanism

Unlike traditional hotspot software that drains customer session counters linearly, Ado firmware maintains stateful accounting linked to client physical hardware addresses (MAC):

- **Timer State:** `ACTIVE` -> `PAUSED` -> `RESUMED`
- **State Transition:** Triggered via HTTP POST to `/pause` on `10.0.0.1`.
- **IPTables Action:** On pause, the client's packet mark is transitioned from `0x1` (authenticated forwarding) to `0x2` (captive hold), blocking all WAN transit while preserving remaining seconds in the local SQLite/Redis database.

For complete pause time manuals and operator tutorials, refer to [Ado Piso WiFi 10.0.0.1 Pause Time Guide](https://1001pisowifi.com/ado-piso-wifi-10-0-0-1-pause-time/).

---

## 2. Step-by-Step User Workflow

1. Customer associates with the kiosk SSID.
2. Directs browser to `http://10.0.0.1`.
3. Taps the **Pause Time** button on the live session dashboard.
4. The system issues a session token confirmation.
5. Upon returning, the client re-authenticates on `10.0.0.1` and selects **Resume Time**.

---

## 3. Comparative Analysis: Ado vs. LPB Firmware

| Architecture Feature | Ado Piso WiFi | LPB Piso WiFi |
|---|---|---|
| Pause Time Interface | Native One-Click Button | Configurable Admin Parameter |
| Admin Dashboard URL | `http://10.0.0.1/admin` | `http://10.0.0.1/admin` |
| Primary Focus | Residential & Multi-Tenant Rental | Commercial & High-Turnover Nodes |
| Full Documentation | [Ado Portal Guide](https://1001pisowifi.com/ado-piso-wifi-10-0-0-1-pause-time/) | [LPB Setup Guide](https://1001pisowifi.com/10-0-0-0-1-lpb-piso-wifi/) |

---

## 4. Resolving Portal Redirection & Timer Lockups

If a user cannot reach the pause screen due to captive portal loading errors, consult the recovery steps at [Piso WiFi 10.0.0.1 Not Working Troubleshooting](https://1001pisowifi.com/piso-wifi-10-0-0-1-not-working/).

---

### External References
- Central Hub: [1001 Piso WiFi Portal](https://1001pisowifi.com/)
- Voucher Generator & Code Standards: [Piso WiFi Voucher Codes](https://1001pisowifi.com/piso-wifi-pause-time-app-voucher-code/)
