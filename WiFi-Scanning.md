# WiFi Scanning

The ESP32 WiFi Utility provides enhanced network scanning capabilities with detailed analysis.

## Features

- **Visual Display**: Clean table layout with box drawing characters.
- **Signal Quality**: Visual indicators (🟢🟡🟠🔴) and percentage.
- **Security Analysis**: Icons for Open, WPA2, WPA3, Enterprise.
- **Network Details**: Detailed view for individual networks.

## Signal Analysis

Signal strength is categorized as:

- **Excellent** (🟢): -30 to -50 dBm
- **Very Good** (🟢): -50 to -60 dBm
- **Good** (🟡): -60 to -67 dBm
- **Fair** (🟡): -67 to -70 dBm
- **Weak** (🟠): -70 to -80 dBm
- **Very Weak** (🔴): -80 to -90 dBm

## Commands

| Command          | Description                          |
|:-----------------|:-------------------------------------|
| `scan now`       | Immediate detailed scan              |
| `scan info <id>` | Detailed info for a specific network |
| `scan on`        | Enable continuous scanning           |
| `scan off`       | Disable scanning                     |

### Detailed Info Example

`scan info 1` displays:

- **SSID & BSSID**
- **Signal Strength & Quality**
- **Channel & Congestion**
- **Security Protocol & Level**
- **Connection Estimate** (Speed & Stability)

## Usage

```bash
ESP32> mode station
ESP32> scan now
```

The output summary provides:

- Count of Open/WPA2/WPA3 networks
- Strong vs Weak signal counts
- Most congested channel
- Recommended channels for AP use
