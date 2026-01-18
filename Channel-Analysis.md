# Channel Analysis

The Channel Analysis tool provides a professional visual representation of the 2.4GHz WiFi spectrum to identify congestion and interference.

## Overview

Operating on the 2.4GHz band, WiFi channels overlap significantly. Channels 1, 6, and 11 are non-overlapping. Using other channels can cause interference for everyone. This tool analyzes the spectrum and recommends the best channel.

## Features

- **Congestion Scoring**: 0-100% rating based on network count, signal strength, and overlap.
- **Visual Graph**: ASCII graph in terminal, interactive HTML5 canvas on Web.
- **Recommendations**: AI-powered suggestion for the best channel (Gold Star ⭐).

## Commands

| Command                 | Description               |
|:------------------------|:--------------------------|
| `channel scan`          | Quick 5s scan             |
| `channel scan detailed` | 30s comprehensive scan    |
| `channel monitor start` | Background monitoring     |
| `channel recommend`     | Text-based recommendation |
| `channel export`        | JSON data export          |

## Web Graph Visualization

Navigate to: `http://<device-ip>/channel/graph`

The graph displays:

- Vertical bars for channels 1-14.
- Height indicates congestion %.
- Color indicates severity (Green/Yellow/Red).
- Star markers indicate recommended channels.

## Best Practices

1. **Prefer Non-Overlapping**: Always try to use channel 1, 6, or 11 first.
2. **Avoid High Congestion**: Don't use channels with >70% congestion (Red).
3. **Check Neighbors**: If 1, 6, and 11 are busy, find the one with the weakest signals.
4. **Use 5GHz**: If 2.4GHz is full, switch devices to 5GHz if possible.

## Congestion Guidelines

- 🟢 **Low (0-40%)**: Excellent choice.
- 🟡 **Medium (40-70%)**: Acceptable.
- 🔴 **High (70-100%)**: Avoid.
