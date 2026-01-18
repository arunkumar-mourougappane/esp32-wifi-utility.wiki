# Signal Strength Monitor

Real-time WiFi signal strength monitoring and analysis.

## Overview

The Signal Strength Monitor enables continuous tracking of RSSI (Received Signal Strength Indicator) for both connected and nearby networks. It helps in:

- Troubleshooting connection issues
- Site surveys
- Antenna placement
- AP coverage mapping

## Commands

| Command               | Description                     |
|:----------------------|:--------------------------------|
| `signal show`         | View current connection signal  |
| `signal scan`         | Scan and display nearby signals |
| `signal monitor`      | Start continuous monitoring     |
| `signal monitor stop` | Stop monitoring                 |

### Signal Reference

| RSSI Range     | Quality   | Description                 |
|:---------------|:----------|:----------------------------|
| -30 to -50 dBm | Excellent | Optimal performance         |
| -50 to -60 dBm | Good      | Reliable connection         |
| -60 to -70 dBm | Fair      | Adequate, minor slowdowns   |
| -70 to -80 dBm | Weak      | Marginal, connection issues |
| < -90 dBm      | Unusable  | Connection fails            |

## Web Interface

Navigate to: `http://<device-ip>/signal`

- **Current Connection**: Large RSSI display with color coding.
- **Nearby Networks**: List of networks with signal bars.
- **Auto-refresh**: Updates every 3 seconds.

**Color Coding:**

- 🟢 Green: Excellent/Good
- 🟡 Amber: Fair
- 🟠 Orange: Weak
- 🔴 Red: Very Weak
