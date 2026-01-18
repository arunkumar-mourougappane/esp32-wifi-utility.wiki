# Web Interface Guide

**ESP32 WiFi Utility** - Comprehensive Web Server Documentation

## Overview

The ESP32 WiFi Utility includes a professional web-based interface available on **both ESP32 Development Board and Adafruit Feather ESP32-S3 TFT**. This browser-based dashboard provides full access to all device features through an intuitive, mobile-responsive interface with interactive network details.

## Quick Start

### Starting the Web Server

```text
ESP32> webserver start
```

The web server will automatically:

- Detect the current network configuration
- Display the access URL
- Provide connection instructions

### Accessing the Interface

**In Access Point Mode:**

```text
http://192.168.4.1
```

**In Station Mode:**

```text
http://<device-ip>
```

(Device IP is displayed when server starts)

## 📱 Interface Features

### Navigation System

The web interface features a **hierarchical dropdown menu** for organized access to all features:

```text
🏠 Home | 📊 Status | 🔍 Scan Networks | 🔬 Analysis ▼
                                            └─ 📊 Dashboard
                                            └─ ⚡ iPerf
                                            └─ 📉 Latency
                                            └─ 📡 Channel
```

### 🔍 Scan Networks Page

**Purpose**: Discover and analyze nearby WiFi networks with interactive details.

**Network Details View**:
When you click on any network, you'll see:

1. **Basic Information**: SSID, BSSID.
2. **Signal Strength Analysis**: 8-level quality scale.
3. **Channel Information**: Congestion analysis with 5-level scale.
4. **Security Assessment**: Encryption type and security level rating.
5. **Connection Recommendations**: Smart analysis combining signal, channel, and security.

### 🔬 Analysis Dashboard

**Purpose**: Unified hub for all network testing and analysis tools.

- **Statistics Overview**: Latest iPerf bandwidth measurements, latency test results.
- **Quick Action Cards**: Launch channel analysis, iPerf, etc.

### ⚡ iPerf Testing Page

**Purpose**: Network bandwidth and throughput measurement.

- **Test Configuration**: Server IP, Protocol (TCP/UDP), Duration.
- **Real-Time Results**: Bandwidth (Mbps), Transfer (MB).

### 📉 Latency Testing Page

**Purpose**: Network quality, jitter, and packet loss analysis.

- **Test Configuration**: Target host, Test type (UDP Echo/TCP Connect/HTTP Request).
- **Statistics Display**: Avg/Min/Max latency, Jitter, Packet loss.

### 📡 Channel Analysis Page

**Purpose**: 2.4GHz spectrum analysis and optimization.

- **Channel Visualization**: Bar charts for each channel.
- **AI Recommendations**: Optimal channel suggestions.

## 🐛 Troubleshooting

### Cannot Access Web Interface

1. Check if web server is started (`webserver status`).
2. Ensure device is on correct network (AP mode or same WiFi).
3. Check displayed IP address.

### Scan Operations Not Working

1. Refresh page.
2. Check if WiFi mode is correct.
3. Restart web server (`webserver stop` then `webserver start`).

## 💡 Best Practices

1. **Use Button-Triggered Scans**: Don't spam scan button.
2. **Mobile Users**: Portrait orientation works best.
3. **Advanced**: Use Serial commands for automation or non-web tasks.
