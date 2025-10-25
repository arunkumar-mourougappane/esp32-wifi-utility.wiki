# Troubleshooting

Comprehensive problem-solving guide for ESP32 WiFi Utility.

## Quick Diagnostic Steps

Before diving into specific issues:

**1. Check System Status:**

```bash
> status
```

**2. Enable Debug Logging:**

```cpp
setLogLevel(LogLevel::DEBUG);
setLogTimestamps(true);
```

**3. Monitor Memory:**

```bash
> status   # Check "Free Heap" value
```

**4. Verify Configuration:**

```bash
> config ap show
> config station show
```

---

## Build & Upload Issues

### Compilation Errors

**Problem:** Build fails with errors

**Common Causes:**

**Missing Library Dependencies:**

```
Compiling .pio/build/esp32dev/src/main.cpp.o
fatal error: QRCode.h: No such file or directory
```

**Solution:**

```bash
# PlatformIO auto-installs dependencies
pio run

# Manual library install
pio lib install "ricmoo/QRCode@^0.0.1"
```

**Platform IO Core Not Found:**

```bash
# Install Platform IO Core
pip install platformio

# Or use installer
curl -fsSL https://raw.githubusercontent.com/platformio/platformio-core-installer/master/get-platformio.py -o get-platformio.py
python3 get-platformio.py
```

**Incorrect Board Configuration:**

```
Error: Unknown board ID 'esp32dev'
```

**Solution:**
Check `platformio.ini` has correct board:

```ini
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
```

### Upload Failures

**Problem:** Firmware won't upload to device

**Error: "Serial port not found":**

**Solution:**

```bash
# List available ports
pio device list

# Linux: Check permissions
sudo usermod -a -G dialout $USER
# Log out and back in

# Specify port manually
pio run -e esp32dev --target upload --upload-port /dev/ttyUSB0
```

**Error: "Failed to connect":**

**Solution:**

1. Check USB cable (use data cable, not charge-only)
2. Install correct driver (CP2102 or CH340)
3. Close serial monitor/other apps using port
4. Try different USB port
5. Manual boot mode:
   - Hold BOOT button
   - Press RESET button
   - Release RESET
   - Release BOOT after 1 second
   - Retry upload

**Error: "Timed out waiting for packet header":**

**Solution:**

```bash
# Erase flash first
pio run --target erase

# Then upload
pio run --target upload
```

**Bootloader Issues:**

**Solution:**

```bash
# Flash bootloader separately
esptool.py --chip esp32 --port /dev/ttyUSB0 erase_flash
esptool.py --chip esp32 --port /dev/ttyUSB0 --baud 460800 write_flash -z 0x1000 bootloader.bin 0x8000 partitions.bin 0x10000 firmware.bin
```

---

## Connection Issues

### WiFi Connection Fails

**Problem:** Can't connect to WiFi network

**Check Network Visibility:**

```bash
> scan
# Look for your network in results
```

**Network Not Visible:**

**Causes:**

- Network is 5GHz (ESP32 only supports 2.4GHz)
- Network is hidden
- Signal too weak
- ESP32 too far from router

**Solutions:**

1. Verify network is 2.4GHz
2. For hidden networks:
   ```bash
   > connect "HiddenSSID" "password"
   ```
3. Move ESP32 closer to router
4. Check router settings (ensure 2.4GHz enabled)

**Connection Times Out:**

**Causes:**

- Incorrect password
- MAC filtering enabled
- Router DHCP exhausted
- Weak signal (RSSI < -80 dBm)

**Solutions:**

```bash
# Verify signal strength
> scan
# Check RSSI value (should be > -70 dBm)

# Try with correct password
> connect "NetworkName" "CorrectPassword"

# Check saved config
> config station show

# Clear and reconfigure
> config station clear
> config station save "NetworkName" "NewPassword"
```

**"Authentication failed" Error:**

**Causes:**

- Wrong password
- Incompatible encryption
- Router security settings

**Solutions:**

1. Verify password (case-sensitive)
2. Check encryption: WPA2/WPA3 supported, WEP not supported
3. Disable WPS on router
4. Try WPA2-PSK (not WPA3-only)

### Access Point Not Working

**Problem:** Can't start AP mode or clients can't connect

**AP Won't Start:**

**Check Channel:**

```bash
# Use valid channel (1-13)
> config ap save "MyAP" "password" 6

# Some regions restrict channels
# Try channel 1, 6, or 11 (non-overlapping)
```

**Verify Configuration:**

```bash
> config ap show
# Should show valid SSID (1-32 chars), password (8-63 chars or empty)
```

**Check Memory:**

```bash
> status
# Free heap should be > 50 KB
```

**Clients Can't See AP:**

**Solutions:**

1. Ensure AP is running:
   ```bash
   > mode ap
   > status
   # Should show "Mode: AP"
   ```
2. Check SSID not hidden
3. Restart AP:
   ```bash
   > mode idle
   > mode ap
   ```
4. Try different channel (avoid congested channels)

**Clients Can't Connect:**

**Solutions:**

1. Verify password
2. Check maximum clients (ESP32 default: 4)
3. Disable MAC filtering
4. Use open network for testing:
   ```bash
   > config ap save "TestAP" "" 6  # Empty password
   ```

---

## Web Interface Issues

### Can't Access Web Interface

**Problem:** Web page won't load

**Get Device IP:**

```bash
> status
# Look for "IP Address" or "AP IP Address"
```

**Web Server Not Running:**

```bash
# Check status
> status
# Look for "Web Server: Running" or "Stopped"

# Start manually
> web start

# Verify
> status
```

**Network Connectivity:**

**In Station Mode:**

1. Verify connected:
   ```bash
   > status
   # Should show "Status: Connected"
   ```
2. Verify IP assigned:
   ```bash
   > status
   # Should show IP (e.g., 192.168.1.100)
   ```
3. Try ping from computer:
   ```bash
   ping 192.168.1.100
   ```

**In AP Mode:**

1. Connect computer/phone to ESP32's AP
2. Use default IP: `http://192.168.4.1`
3. Verify AP is running:
   ```bash
   > status
   # Should show "Mode: AP"
   ```

**Firewall Blocking:**

- Disable firewall temporarily
- Add exception for port 80
- Try different browser
- Use incognito/private mode

### Web Pages Load Slowly

**Problem:** Pages take long time to load

**Check Memory:**

```bash
> status
# Free heap should be > 80 KB for good performance
```

**Too Many Connections:**

- Limit concurrent users (recommended: 1-2)
- Close unnecessary browser tabs
- Restart web server:
  ```bash
  > web stop
  > web start
  ```

**Network Issues:**

- Weak WiFi signal
- High network latency
- Move closer to ESP32/router

### Web Interface Shows Errors

**Problem:** Error messages or blank pages

**"Failed to fetch" Errors:**

**Causes:**

- Web server stopped
- Network disconnected
- Device rebooted

**Solutions:**

1. Refresh page (Ctrl+F5 or Cmd+Shift+R)
2. Check device status via serial
3. Restart web server:
   ```bash
   > web stop
   > web start
   ```

**Outdated Cached Data:**

**Solution:**

- Hard refresh (Ctrl+Shift+R)
- Clear browser cache
- Use incognito mode
- Try different browser

**Configuration Not Saving:**

**Check Serial Output:**

```bash
# Should see confirmation:
[INFO] [CONFIG] AP configuration saved
```

**If No Confirmation:**

```bash
# Check NVS
> config ap show
> config station show

# Manually save
> config ap save "SSID" "password" 6
```

---

## Performance Issues

### Poor WiFi Performance

**Problem:** Slow speeds, high latency, packet loss

**Test Performance:**

```bash
# Check latency
> latency test 8.8.8.8

# Check signal
> scan
# Find your network, check RSSI (should be > -70 dBm)

# Analyze channels
> channel recommend
```

**High Latency (>100ms):**

**Causes:**

- Weak signal
- Channel congestion
- Interference
- Distance

**Solutions:**

1. Move closer to router/AP
2. Change to less congested channel:
   ```bash
   > channel recommend
   # Use recommended channel
   ```
3. Reduce interference:
   - Move away from microwaves, cordless phones
   - Avoid metal objects between device and router
4. Test different locations

**Packet Loss (>5%):**

**Causes:**

- Very weak signal (RSSI < -80 dBm)
- Heavy interference
- Overloaded network
- Hardware issues

**Solutions:**

1. Check signal strength:
   ```bash
   > scan
   # RSSI should be > -70 dBm
   ```
2. Change channel to avoid interference
3. Reduce distance to router
4. Test with different router/AP

**Low Throughput (<5 Mbps):**

**Expected Throughput:**

- TCP: 10-20 Mbps typical
- UDP: 15-25 Mbps typical

**Solutions:**

1. Optimize channel selection
2. Reduce number of connected clients
3. Disable unnecessary services
4. Test during off-peak hours
5. Check for CPU-intensive operations

### Memory Issues

**Problem:** Out of memory errors, crashes, reboots

**Check Memory:**

```bash
> status
# Free Heap should be > 50 KB
```

**Low Memory (<50 KB):**

**Immediate Actions:**

```bash
# Stop web server temporarily
> web stop

# Disable continuous scanning
> scan off

# Reboot to free memory
> reboot
```

**Long-term Solutions:**

1. Disable unused features
2. Reduce web server concurrent connections
3. Clear large data structures periodically
4. Monitor memory in custom code:
   ```cpp
   Serial.printf("Free heap: %d\n", ESP.getFreeHeap());
   ```

**Memory Leaks:**

**Symptoms:**

- Free heap decreases over time
- Eventually crashes/reboots
- Unstable after hours/days

**Debug:**

```cpp
void loop() {
    static unsigned long lastCheck = 0;
    static size_t minHeap = 300000;

    if (millis() - lastCheck > 60000) {
        size_t heap = ESP.getFreeHeap();
        if (heap < minHeap) {
            minHeap = heap;
            Serial.printf("New min heap: %d bytes\n", heap);
        }
        lastCheck = millis();
    }
}
```

**Solutions:**

- Update to latest firmware
- Report issue with memory logs
- Reboot periodically as workaround

### Unexpected Reboots

**Problem:** Device restarts randomly

**Check Serial Output:**

Look for reboot reason:

```
rst:0x1 (POWERON_RESET),boot:0x13 (SPI_FAST_FLASH_BOOT)
```

**Common Causes:**

**Brownout (Insufficient Power):**

```
Brownout detector was triggered
```

**Solution:**

- Use quality 5V 1A+ power supply
- Use shorter/thicker USB cable
- Don't use USB hubs
- Try different power source

**Watchdog Timeout:**

```
Task watchdog got triggered
```

**Solution:**

- Update firmware (should not happen in v4.2.0+)
- Report issue with logs

**Memory Corruption:**

```
Guru Meditation Error: Core 0 panic'ed (LoadProhibited)
```

**Solution:**

- Update to latest firmware
- Report issue with full serial log
- Try factory reset (erase flash)

---

## Configuration Issues

### Configuration Not Persisting

**Problem:** Settings reset after reboot

**Verify Save:**

```bash
# Save configuration
> config ap save "TestAP" "password" 6

# Verify immediately
> config ap show
# Should show saved settings

# Reboot
> reboot

# Check after reboot
> config ap show
# Should still show settings
```

**If Not Persisting:**

**1. NVS Partition Issue:**

```bash
# Erase flash completely
pio run --target erase

# Re-upload firmware
pio run --target upload

# Reconfigure
> config ap save "MyAP" "password" 6
```

**2. Check Serial Output:**
Look for errors:

```
[ERROR] [CONFIG] NVS save failed: ESP_ERR_NVS_NO_FREE_PAGES
```

**Solution:**

```bash
# Erase and reflash
pio run --target erase
pio run --target upload
```

### Base64 Password Encoding Issues

**Problem:** Passwords not working after save

**This shouldn't happen** - passwords auto-encoded/decoded.

**Debug:**

```bash
# Save password
> config station save "Network" "Test123!"

# Check it was saved
> config station show
# Should show: Password: ******** (hidden)

# Try connecting
> mode station
# Should connect with decoded password
```

**If Issues:**

1. Ensure no special characters that might be corrupted
2. Try simple alphanumeric password
3. Clear and re-save:
   ```bash
   > config station clear
   > config station save "Network" "SimplePass123"
   ```

---

## Serial Communication Issues

### No Serial Output

**Problem:** Nothing appears in serial monitor

**Check Settings:**

- **Baud Rate:** 115200
- **Line Ending:** Both NL & CR (or just CR)
- **Port:** Correct USB port selected

**Try Different Tools:**

```bash
# PlatformIO
pio device monitor

# screen (Linux/Mac)
screen /dev/ttyUSB0 115200

# minicom (Linux)
minicom -D /dev/ttyUSB0 -b 115200
```

**Verify USB Connection:**

```bash
# Linux
ls /dev/ttyUSB*
ls /dev/ttyACM*

# Windows
# Check Device Manager → Ports (COM & LPT)

# Mac
ls /dev/cu.*
```

**Driver Issues:**

- Reinstall USB-to-UART driver
- Try different USB port
- Check cable (must be data cable)

### Garbled Output

**Problem:** Random characters or corrupted text

**Wrong Baud Rate:**

- Change to 115200 (defined in code as `SERIAL_BAUD_RATE`)

**Poor USB Connection:**

- Try different cable
- Try different USB port
- Check for loose connections

**Ground Loop Issues:**

- Use USB isolation
- Try different power source

### Commands Not Recognized

**Problem:** Commands don't work

**Check Command Format:**

```bash
# Correct:
> help
> status
> scan

# Incorrect:
HELP        # Wrong case
> help      # Extra space before command
help        # Missing prompt (just type normally)
```

**Line Endings:**

- Enable "Both NL & CR" in Arduino Serial Monitor
- Or just "CR" (Carriage Return)
- PlatformIO and screen work by default

**Test Basic Commands:**

```bash
> help           # Should show command list
> status         # Should show system info
```

---

## Hardware-Specific Issues

### ESP32dev Board

**LED Not Working:**

- Check GPIO2 connected
- Some boards use different pins
- Modify `LED_PIN` in config.h if needed

**Button Issues:**

- Boot button: GPIO0 (built-in)
- Reset button: EN pin (built-in)

### Adafruit Feather ESP32-S3 TFT

**NeoPixel Not Working:**

```cpp
// Check pin definition in config.h
#define NEOPIXEL_PIN GPIO_NUM_33
```

**TFT Display:**

- Display support planned for future release
- Currently, display not initialized
- All features work without display

**USB Issues:**

- Use USB-C cable
- May need to hold BOOT while plugging in

### Adafruit Feather ESP32-S3 Reverse TFT

**Same as TFT Variant:**

- NeoPixel on GPIO33
- Display not currently used
- All WiFi features functional

---

## Getting Additional Help

### Information to Provide

When reporting issues, include:

**1. System Information:**

```bash
> status
```

**2. Board Type:**

- ESP32dev / Feather ESP32-S3 TFT / Feather ESP32-S3 Reverse TFT

**3. Version:**

- Check README or Serial output on boot

**4. Steps to Reproduce:**

- Exact commands used
- Expected vs actual behavior

**5. Serial Logs:**

- Enable debug logging
- Copy full serial output

### Where to Get Help

**Documentation:**

- [FAQ](FAQ) - Common questions
- [Command Reference](Command-Reference) - All commands
- [Installation Guide](Installation-Guide) - Setup help

**Support:**

- GitHub Issues for bugs
- GitHub Discussions for questions
- Include diagnostic information above

---

## Common Error Messages

| Error Message             | Cause                           | Solution                         |
| ------------------------- | ------------------------------- | -------------------------------- |
| `WiFi connection failed`  | Wrong password or network issue | Verify credentials, check signal |
| `NVS save failed`         | Flash storage issue             | Erase flash and re-upload        |
| `Out of memory`           | Insufficient heap               | Restart, disable features        |
| `Web server start failed` | Port in use or no WiFi          | Check WiFi connection            |
| `Invalid SSID`            | SSID too long or empty          | Use 1-32 characters              |
| `Invalid password`        | Password length wrong           | Use 8-63 chars or empty          |
| `Channel out of range`    | Invalid channel number          | Use 1-13                         |
| `Command not found`       | Typo or unsupported             | Type `help` for list             |

---

[← Back to Home](Home) | [Next: Project Statistics →](Project-Statistics)
