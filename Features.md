# Features Overview

Comprehensive guide to all features and capabilities of the ESP32 WiFi Utility.

## Table of Contents

- [Features Overview](#features-overview)
  - [Table of Contents](#table-of-contents)
  - [WiFi Mode Management](#wifi-mode-management)
    - [📡 Multiple WiFi Modes](#-multiple-wifi-modes)
    - [Mode State Diagram](#mode-state-diagram)
  - [Network Scanning \& Analysis](#network-scanning--analysis)
    - [🔍 Advanced WiFi Scanner \& Spectrum Analysis](#-advanced-wifi-scanner--spectrum-analysis)
    - [Clickable Network Details](#clickable-network-details)
  - [Access Point Features](#access-point-features)
    - [📱 WiFi Hotspot Creation](#-wifi-hotspot-creation)
    - [Client Management](#client-management)
  - [Channel Analysis](#channel-analysis)
    - [📊 Professional Spectrum Analysis](#-professional-spectrum-analysis)
  - [Network Performance Testing](#network-performance-testing)
    - [⚡ Bandwidth \& Latency](#-bandwidth--latency)
  - [Web Interface](#web-interface)
  - [TFT Display Support](#tft-display-support)
  - [Configuration Persistence](#configuration-persistence)

---

## WiFi Mode Management

### 📡 Multiple WiFi Modes

The device supports four distinct operating modes:

- **Idle Mode**: Standby state - ready but not consuming WiFi resources
- **Station Mode**: Scan for nearby WiFi networks with comprehensive analysis
- **Access Point Mode**: Create a WiFi hotspot for other devices to connect
- **Off Mode**: Completely disable WiFi functionality
- **Seamless switching** between all modes via serial commands

### Mode State Diagram

```text
    Startup
       ↓
🟡 IDLE (Ready) ←→ 🔍 STATION (Scanner) ←→ 📡 AP (Hotspot)
       ↓                    ↓                      ↓
      🔴 OFF (Disabled) ←────────────────────────────
```

---

## Network Scanning & Analysis

### 🔍 Advanced WiFi Scanner & Spectrum Analysis

- **Professional Spectrum Analyzer** with enterprise-grade channel analysis
- **Enhanced Network Analysis** with comprehensive information display
- **Visual Signal Quality Indicators** (🟢🟡🟠🔴) with percentage calculation
- **Security Assessment** with encryption type icons and vulnerability detection
- **Professional Table Layout** with Unicode box drawing characters
- **Detailed network information display**:
  - SSID (Network Name) with hidden network detection
  - Signal Strength (RSSI) with quality percentage
  - Channel Number and frequency band identification
  - Encryption Type (🔓 Open, 🔒 WEP/WPA2, 🔐 WPA3, 🏢 Enterprise)
  - BSSID (Access Point MAC Address)
  - Real-time channel congestion scoring (0-100%)
- **Network Statistics**: Summary of security types, signal strengths, and channel usage
- **Interactive Commands**: `scan now` for immediate analysis, `scan info <id>` for detailed examination
- Real-time scanning control (on/off) with configurable intervals

### Clickable Network Details

Interactive WiFi scanning with detailed network information pages:

- 8-level signal quality scale with recommendations
- Channel congestion analysis (Clear to Severe ratings)
- Security evaluation with encryption type details
- Connection recommendations based on signal and channel conditions
- Visual indicators with emoji icons and color-coded ratings
- Smart caching (50 networks, 5 minutes) for minimal RAM impact

👉 **See [WiFi Scanning](WiFi-Scanning) for more details.**

---

## Access Point Features

### 📱 WiFi Hotspot Creation

Create a WiFi access point with full control:

- Creates WiFi hotspot with configurable SSID and password
- **Security Types**: Open, WPA2, WPA3, Mixed mode
- **QR Code Generation**: Automatic QR code display for instant mobile connection
- Real-time connected client monitoring with MAC addresses and signal strength
- Client management: list, disconnect individual clients or all clients
- Deauthentication capability for access control and testing
- Displays comprehensive AP network information
- Easy connection for mobile devices and computers

### Client Management

- List all connected devices with MAC addresses and signal strength
- Disconnect specific clients by ID or MAC address
- Disconnect all clients with a single command
- Real-time client monitoring
- Automatic reconnection detection

---

## Channel Analysis

### 📊 Professional Spectrum Analysis

- **Real-time Channel Monitoring**: 5-second quick scan to detailed 30-second analysis
- **Congestion Scoring**: 0-100% congestion rating per channel
- **Visual Graphs**: ASCII bar charts in terminal, interactive graphs on Web/TFT
- **AI Recommendations**: Smart suggestion for the best channel to use

👉 **See [Channel Analysis](Channel-Analysis) for more details.**

---

## Network Performance Testing

### ⚡ Bandwidth & Latency

- **iPerf Tool**: Standard iPerf3 compatible bandwidth testing (TCP/UDP)
- **Latency Testing**: Precision latency measurement with jitter analysis
- **Packet Loss**: Detect network instability

👉 **See [Network Performance](Network-Performance) for more details.**

## Web Interface

The project includes a full-featured responsive web interface that works on both desktop and mobile.

👉 **See [Web Interface](Web-Interface) for the complete guide.**

## TFT Display Support

For supported boards (Feather S3 TFT, Reverse TFT), the device provides a rich on-screen UI.

👉 **See [TFT Display](TFT-Display) for more details.**

## Configuration Persistence

Save your settings permanently.

👉 **See [Configuration System](Configuration-System) for more details.**
