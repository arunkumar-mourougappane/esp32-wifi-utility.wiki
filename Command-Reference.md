# Command Reference

Complete reference guide for all ESP32 WiFi Utility serial commands.

## Table of Contents

- [Mode Commands](#mode-commands)
- [Access Point Configuration](#access-point-configuration)
- [Station Configuration](#station-configuration)
- [Scanning Commands](#scanning-commands)
- [Channel Analysis Commands](#channel-analysis-commands)
- [Network Performance](#network-performance--latency)
- [Network Connection](#network-connection-commands)
- [Information & Web Server](#information-commands)
- [Client Management](#client-management-commands)

---

## Mode Commands

| Command | Description |
| :--- | :--- |
| `mode idle` | Set device to idle/standby mode |
| `mode station` | Switch to station mode for scanning |
| `mode ap` | Start Access Point mode (default settings) |
| `mode ap <ssid> <password> [security]` | Start AP with custom settings |
| `mode off` | Disable WiFi completely |

---

## Access Point Configuration

Persistent settings for AP mode.

| Command | Description |
| :--- | :--- |
| `ap save` | Save current AP settings |
| `ap save <ssid> <password> [channel] [security] [autostart]` | Save custom configuration |
| `ap load` | Load saved AP configuration |
| `ap show` | Display current AP configuration |
| `ap clear` | Clear saved AP configuration |

**Security Types**: `open`, `wpa2` (default), `wpa3`, `mixed`.

---

## Station Configuration

Persistent settings for Station mode.

| Command | Description |
| :--- | :--- |
| `station save` | Save current connection |
| `station save <ssid> <password> [security] [autoconnect]` | Save custom configuration |
| `station load` | Load saved configuration |
| `station show` | Display saved config (password masked) |
| `station clear` | Clear saved configuration |

---

## Scanning Commands

Station mode commands.

| Command | Description |
| :--- | :--- |
| `scan on` | Start automatic scanning |
| `scan off` | Stop scanning |
| `scan now` | Immediate detailed scan |
| `scan info <id>` | Show detailed info for network ID |

---

## Channel Analysis Commands

| Command | Description |
| :--- | :--- |
| `channel scan` | Quick 5s spectrum analysis |
| `channel scan detailed` | Comprehensive 30s analysis |
| `channel monitor start` | Continuous background monitoring |
| `channel monitor stop` | Stop monitoring |
| `channel recommend` | Get AI-powered channel recommendation |
| `channel export` | Export scan data as JSON |

---

## Network Performance & Latency

| Command | Description |
| :--- | :--- |
| `latency test <host>` | Test latency to host |
| `latency monitor <host>` | Continuous latency monitoring |
| `iperf` | Show iPerf help |
| `iperf status` | Show current iPerf status |

---

## Network Connection Commands

| Command | Description |
| :--- | :--- |
| `connect <ssid> <password> [security]` | Connect to WiFi network |
| `disconnect` | Disconnect from network |

---

## Information Commands

| Command | Description |
| :--- | :--- |
| `status` | Show device status |
| `ap info` | Show AP details |
| `ap clients` | List connected clients |
| `qr` | Show QR code for AP connection |
| `help` | Show all commands |
| `clear` | Clear screen |

## Web Server Commands

| Command | Description |
| :--- | :--- |
| `webserver start` | Start web interface |
| `webserver stop` | Stop web interface |
| `webserver status` | Check status & URL |

## Client Management Commands

Only in AP mode.

| Command | Description |
| :--- | :--- |
| `deauth <ID>` | Disconnect client by ID |
| `deauth <MAC>` | Disconnect client by MAC |
| `deauth all` | Disconnect all clients |
