# FAQ

Frequently Asked Questions about ESP32 WiFi Utility.

## General Questions

### What is ESP32 WiFi Utility?

ESP32 WiFi Utility is a comprehensive WiFi analysis and management tool for ESP32 microcontrollers. It provides network scanning, channel analysis, performance testing, and web-based configuration.

**Key Features:**

- WiFi network scanning and analysis
- Channel spectrum analysis with AI recommendations
- Network latency and throughput testing
- Web-based configuration interface
- Persistent configuration storage
- Tri-board support (ESP32dev, Feather ESP32-S3 TFT variants)

### Which boards are supported?

**Officially Supported:**

- **ESP32dev** - Standard ESP32 development board
- **Adafruit Feather ESP32-S3 TFT** - With built-in 1.14" display
- **Adafruit Feather ESP32-S3 Reverse TFT** - With reversed display connector

All boards support the full feature set. TFT display support planned for future release.

### What's new in version 4.2.0?

**Major Changes:**

- Configuration persistence (NVS flash storage)
- Web-based configuration management
- Instant mode switching without reboot
- Responsive mobile interface
- Base64 password encoding
- Architecture simplification (RTOS removed)

See [Migration Guide](Migration-Guide) for full details.

---

## Installation & Setup

### How do I install the firmware?

**Three Methods:**

**1. PlatformIO (Recommended for Development):**

```bash
git clone https://github.com/yourusername/esp32-wifi-utility.git
cd esp32-wifi-utility
pio run -e esp32dev --target upload
```

**2. Arduino IDE:**

- Install ESP32 board support
- Open project in Arduino IDE
- Select board and port
- Click Upload

**3. Pre-built Firmware:**

```bash
esptool.py --port /dev/ttyUSB0 write_flash 0x10000 firmware.bin
```

See [Installation Guide](Installation-Guide) for detailed instructions.

### What drivers do I need?

**Most Common:**

- **CP2102/CP2104**: Silicon Labs USB-to-UART bridge
- **CH340**: WCH USB-to-UART chip

**Download:**

- [Silicon Labs Drivers](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)
- [CH340 Drivers](https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers/all)

**Check Your Board:**
Look for the USB chip on the board (usually near USB connector) to determine which driver you need.

### How do I connect to the serial console?

**Serial Settings:**

- **Baud Rate**: 115200
- **Data Bits**: 8
- **Parity**: None
- **Stop Bits**: 1
- **Flow Control**: None

**Tools:**

- PlatformIO: `pio device monitor`
- Arduino IDE: Tools → Serial Monitor
- Linux: `screen /dev/ttyUSB0 115200`
- Windows: PuTTY (connection type: Serial)

### Can I use ESP8266?

**No.** This project requires ESP32-specific features:

- Dual-mode WiFi (Station + AP simultaneously)
- NVS flash storage
- WebServer library
- Sufficient RAM for web interface
- ESP32-specific WiFi APIs

ESP8266 does not have sufficient resources or compatible APIs.

---

## Configuration

### How do I save WiFi credentials?

**Serial Command:**

```bash
> config station save "NetworkName" "Password"
```

**Web Interface:**

1. Open `http://[device-ip]/config`
2. Enter SSID and password in Station section
3. Enable "Auto-connect on boot" (optional)
4. Click "Save Station Config"

**Settings persist across reboots.**

### How do I change AP settings?

**Serial Command:**

```bash
> config ap save "MyESP32" "MyPassword" 6
```

**Web Interface:**

1. Open `http://[device-ip]/config`
2. Fill in AP section (SSID, password, channel)
3. Enable "Auto-start on boot" (optional)
4. Click "Save AP Config"

### Are my passwords stored securely?

**Yes.** Passwords are base64 encoded before storage in NVS flash.

**Security Measures:**

- Base64 encoding prevents plain text storage
- Web interface never displays saved passwords
- Passwords only decoded when needed for WiFi
- NVS storage is device-specific (not extractable via WiFi)

**Note:** Base64 is encoding, not encryption. Physical access to the device could allow password recovery.

### How do I reset configuration to defaults?

**Serial Commands:**

```bash
# Clear all configuration
> config ap clear
> config station clear

# Or individually
> config ap clear
> config station clear
```

**Web Interface:**

- Click "Clear AP Config" or "Clear Station Config" on Configuration page

**Complete Reset:**

```bash
> reboot
```

After clearing config, device starts in IDLE mode (no AP, no Station).

---

## Features & Usage

### How do I scan for WiFi networks?

**Serial Command:**

```bash
> scan
```

**Web Interface:**

- Navigate to Scan page
- Click "Start Scan"
- Results appear in table

**Continuous Scanning:**

```bash
> scan on    # Enable continuous scanning
> scan off   # Disable
```

### What is channel analysis?

Channel analysis identifies the best WiFi channel for your network by:

- Measuring congestion (number of networks per channel)
- Detecting interference from overlapping channels
- Analyzing signal strengths
- Providing AI-powered recommendations

**Quick Scan:**

```bash
> channel scan
```

**Detailed Analysis:**

```bash
> channel recommend
```

**Web Interface:** Navigate to Channel Analysis page for visual spectrum display.

### How do I test network performance?

**Latency Test:**

```bash
> latency test google.com
```

**Throughput Test (iPerf):**

```bash
# On another computer, start iPerf server:
iperf3 -s

# On ESP32:
> iperf start client 192.168.1.100 tcp 5201 30
```

See [Performance Testing](Performance-Testing) for detailed guide.

### Can I switch between AP and Station mode?

**Yes, instantly!**

**Serial Commands:**

```bash
> mode station    # Switch to Station mode
> mode ap         # Switch to AP mode
> mode idle       # Disable WiFi
```

**Web Interface:**

- Go to Configuration page (`/config`)
- Click "Switch to Station" or "Switch to AP"
- Mode changes in 2 seconds (no reboot needed)

### What is the QR code for?

QR codes allow easy WiFi sharing. When in AP mode:

```bash
> qrcode
```

Generates a QR code (displayed in terminal) that mobile devices can scan to automatically connect to the ESP32's access point.

**Format:** `WIFI:T:WPA;S:SSID;P:password;;`

---

## Troubleshooting

### Device won't connect to WiFi

**Check:**

1. Correct SSID and password
2. Network is 2.4GHz (ESP32 doesn't support 5GHz)
3. Network encryption is supported (WPA/WPA2)
4. Signal strength is adequate (RSSI > -80 dBm)

**Serial Debugging:**

```bash
> scan                      # Verify network is visible
> status                    # Check current state
> connect "SSID" "password" # Try manual connection
```

### Web interface not loading

**Check:**

1. Device is connected to network
2. Correct IP address (check serial output or router DHCP table)
3. Web server is running: `> web start`
4. Firewall not blocking port 80

**Get IP Address:**

```bash
> status
```

Look for "IP Address" in output.

### Serial commands not working

**Check:**

1. Correct baud rate: 115200
2. Both NL & CR enabled (or just CR)
3. Commands are lowercase
4. Proper syntax (see `> help`)

**Test:**

```bash
> help           # Should display command list
> status         # Should show system status
```

### Configuration not persisting

**Verify Save:**

```bash
> config ap save "TestAP" "password" 6
> config ap show
```

Should display saved configuration.

**If Not Persisting:**

1. Check NVS partition in platformio.ini
2. Try erasing flash: `pio run --target erase`
3. Re-upload firmware
4. Save configuration again

### Poor WiFi performance

**Optimize:**

1. Check signal strength: `> status` (RSSI should be > -70 dBm)
2. Analyze channels: `> channel recommend`
3. Move closer to router/AP
4. Reduce interference sources
5. Use recommended channel

**Test Performance:**

```bash
> latency test 8.8.8.8
> channel scan
```

---

## Development

### How do I add custom features?

See [Development Guide](Development-Guide) for complete instructions.

**Quick Overview:**

1. Create header in `include/`
2. Implement in `src/`
3. Add commands in `command_interface.cpp`
4. Optional: Add web interface in `web_server.cpp`

### Can I use this commercially?

**Yes.** MIT License allows:

- Commercial use
- Modification
- Distribution
- Private use

**Requirements:**

- Include original license
- Include copyright notice

See [LICENSE](../LICENSE) file.

### How do I contribute?

**Process:**

1. Fork repository
2. Create feature branch
3. Make changes (follow code style)
4. Test thoroughly
5. Submit pull request

See [Development Guide](Development-Guide) for details.

---

## Technical Details

### What are the memory requirements?

**Typical Usage:**

- **Heap Usage**: 100-150 KB
- **Free Heap**: 180-230 KB (of ~330 KB total)
- **Flash**: ~1 MB (of 4 MB typical)

**Check Current:**

```bash
> status
```

Shows free heap in status display.

### What WiFi standards are supported?

**Supported:**

- 802.11 b/g/n
- 2.4 GHz only
- WPA/WPA2/WPA3 security

**Not Supported:**

- 5 GHz (802.11ac/ax)
- WEP (deprecated, insecure)

### How does configuration persistence work?

**NVS (Non-Volatile Storage):**

- Flash-based key-value storage
- Separate namespaces for AP and Station config
- Wear-leveling built into ESP32
- Survives firmware updates (if partition preserved)

**Stored Data:**

- AP: SSID, password (base64), channel, auto-start flag
- Station: SSID, password (base64), auto-connect flag

### What is the web server port?

**Port 80** (HTTP)

Access via: `http://[device-ip]` or `http://[device-ip]:80`

**Cannot be changed** without modifying source code (`WEB_SERVER_PORT` in `web_server.h`).

### How many simultaneous web connections?

**Typical: 4-6 connections**

Depends on:

- Available memory
- Request complexity
- Other running services

For heavy usage, consider:

- Limiting concurrent users
- Using lightweight pages
- Closing connections promptly

---

## Common Issues

### "WiFi connection failed" error

**Causes:**

- Wrong password
- Network not 2.4GHz
- Weak signal
- Router DHCP exhausted
- MAC filtering enabled

**Solutions:**

1. Verify credentials
2. Check network frequency
3. Move closer to router
4. Restart router
5. Add ESP32 MAC to whitelist

### Web interface shows old data

**Browser caching issue.**

**Fix:**

- Hard refresh: Ctrl+Shift+R (Windows/Linux) or Cmd+Shift+R (Mac)
- Clear browser cache
- Use incognito/private mode

### ESP32 reboots randomly

**Possible Causes:**

- Power supply insufficient (needs 500mA+)
- Brownout detector triggered
- Memory corruption
- Watchdog timeout

**Debug:**

```bash
> status           # Check free memory
```

**Solutions:**

- Use quality USB cable and power supply
- Check for memory leaks in custom code
- Monitor heap usage over time

### Can't upload firmware

**Common Issues:**

1. **Wrong port selected** - Check Device Manager/System Settings
2. **Driver not installed** - Install CP2102 or CH340 driver
3. **Board in use** - Close serial monitor first
4. **Boot mode** - Hold BOOT button during upload on some boards

**Force Download Mode:**

1. Hold BOOT button
2. Press RESET button
3. Release RESET
4. Release BOOT after 1 second
5. Try upload again

---

## Getting Help

### Where can I find documentation?

**Project Documentation:**

- [Quick Start Guide](Quick-Start-Guide)
- [Installation Guide](Installation-Guide)
- [Command Reference](Command-Reference)
- [API Reference](API-Reference)
- [Development Guide](Development-Guide)

**External Resources:**

- [ESP32 Documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/)
- [PlatformIO Docs](https://docs.platformio.org/)
- [Arduino ESP32 Core](https://github.com/espressif/arduino-esp32)

### How do I report bugs?

**GitHub Issues:**

1. Check existing issues first
2. Create new issue with:
   - Description of problem
   - Steps to reproduce
   - Expected vs actual behavior
   - Board type and version
   - Serial output (if applicable)

### How do I request features?

**GitHub Issues:**

- Label as "enhancement"
- Describe use case
- Explain expected behavior
- Consider contributing implementation

---

## Quick Command Reference

**Most Used Commands:**

```bash
help                              # Show all commands
status                            # System status
scan                              # Scan WiFi networks
connect "SSID" "password"         # Connect to network
mode station|ap|idle              # Switch WiFi mode
config ap save "SSID" "pass" 6    # Save AP config
config station save "SSID" "pass" # Save Station config
web start                         # Start web server
reboot                            # Restart device
```

See [Command Reference](Command-Reference) for complete list.

---

[← Back to Home](Home) | [Next: Troubleshooting →](Troubleshooting)
