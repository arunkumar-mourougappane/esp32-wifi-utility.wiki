# Quick Start Guide

Get up and running with ESP32 WiFi Utility in minutes.

## 1. Installation

Flash the firmware to your ESP32 board. See [Installation Guide](Installation-Guide).

## 2. Basic Usage (Serial Console)

Open a serial monitor (115200 baud).

### Scan for Networks

```bash
> mode station
> scan now
```

### Connect to WiFi

```bash
> connect MyNetwork MyPassword
```

### Save Connection (Auto-Connect)

```bash
> station save
```

Your device will now auto-connect on every boot!

### Create a Hotspot (Access Point)

```bash
> mode ap MyHotspot MyPassword wpa2
```

### Save Hotspot Config

```bash
> ap save MyHotspot MyPassword 1 wpa2 yes
```

## 3. Web Interface

Once connected (AP or Station):

1. Check the IP address: `status` command.
2. Open browser on your phone/PC.
3. Navigate to `http://<IP-Address>`.
4. Use the menu to Scan, Analyze, and Configure.

## 4. Next Steps

- **[Features Overview](Features)**: Learn what else you can do.
- **[Web Interface](Web-Interface)**: Master the dashboard.
- **[Security Guide](Security-Guide)**: Secure your network.
