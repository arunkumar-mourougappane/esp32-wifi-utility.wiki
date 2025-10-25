# Installation Guide

Complete step-by-step instructions for installing and configuring ESP32 WiFi Utility v4.2.0.

## Prerequisites

Before beginning installation, ensure you have:

### Hardware Requirements

- **Supported Board**: ESP32dev, Feather ESP32-S3 TFT, or Feather ESP32-S3 Reverse TFT
- **USB Cable**: Data-capable USB cable (Micro-USB or USB-C depending on board)
- **Computer**: Windows, macOS, or Linux

### Software Requirements

- **PlatformIO** (recommended) OR **Arduino IDE**
- **Git** (for cloning repository)
- **Drivers**: USB-to-Serial drivers (if required for your OS)

## Installation Methods

Choose your preferred method:

### Method 1: PlatformIO (Recommended)

**Why PlatformIO?**

- ✅ Automatic dependency management
- ✅ Multi-board support built-in
- ✅ Professional development tools
- ✅ Integrated testing framework
- ✅ Faster builds

**Step 1: Install PlatformIO**

**Option A: VS Code Extension (Easiest)**

1. Install [Visual Studio Code](https://code.visualstudio.com/)
2. Open VS Code
3. Go to Extensions (Ctrl+Shift+X / Cmd+Shift+X)
4. Search for "PlatformIO IDE"
5. Click Install
6. Restart VS Code

**Option B: Standalone Installation**

```bash
# Python 3 required
python3 -m pip install --upgrade platformio

# Verify installation
pio --version
```

**Step 2: Clone Repository**

```bash
# Clone from GitHub
git clone https://github.com/arunkumar-mourougappane/esp32-wifi-utility.git
cd esp32-wifi-utility
```

**Step 3: Open Project**

**VS Code:**

1. File → Open Folder
2. Select `esp32-wifi-utility` directory
3. PlatformIO should auto-detect project

**Command Line:**

```bash
cd esp32-wifi-utility
pio project init
```

**Step 4: Select Your Board**

Project includes these environments:

- `esp32dev` - ESP32 Development Board
- `adafruit_feather_esp32s3_tft` - Feather ESP32-S3 TFT
- `adafruit_feather_esp32s3_reversetft` - Feather ESP32-S3 Reverse TFT

**Step 5: Build Firmware**

```bash
# For ESP32 Development Board
pio run -e esp32dev

# For Feather ESP32-S3 TFT
pio run -e adafruit_feather_esp32s3_tft

# For Feather ESP32-S3 Reverse TFT
pio run -e adafruit_feather_esp32s3_reversetft

# Build all environments
pio run
```

**Step 6: Upload Firmware**

```bash
# Connect board via USB, then upload
pio run -e esp32dev -t upload

# Or for Feather ESP32-S3 TFT
pio run -e adafruit_feather_esp32s3_tft -t upload
```

**Step 7: Monitor Serial Output**

```bash
# Open serial monitor at 115200 baud
pio device monitor

# Or specify port manually
pio device monitor --port /dev/ttyUSB0 --baud 115200
```

### Method 2: Arduino IDE

**Step 1: Install Arduino IDE**

1. Download from [arduino.cc](https://www.arduino.cc/en/software)
2. Install for your operating system
3. Launch Arduino IDE

**Step 2: Install ESP32 Board Support**

1. File → Preferences
2. In "Additional Board Manager URLs" add:
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
3. Tools → Board → Boards Manager
4. Search for "esp32"
5. Install "esp32 by Espressif Systems"

**Step 3: Install Required Libraries**

Tools → Manage Libraries, search and install:

- **QRCode** by Richard Moore (version 0.0.1)
- **Adafruit NeoPixel** by Adafruit (if using Feather boards)

**Step 4: Download Project**

1. Download [latest release](https://github.com/arunkumar-mourougappane/esp32-wifi-utility/releases/latest)
2. Extract ZIP file
3. Navigate to project folder

**Step 5: Open Project**

1. File → Open
2. Select `src/main.cpp` from project directory

**Step 6: Configure Board**

**For ESP32 Development Board:**

- Tools → Board → ESP32 Arduino → ESP32 Dev Module
- Tools → Upload Speed → 115200
- Tools → CPU Frequency → 240MHz (WiFi/BT)
- Tools → Flash Size → 4MB

**For Adafruit Feather ESP32-S3 TFT:**

- Tools → Board → ESP32 Arduino → Adafruit Feather ESP32-S3 TFT
- Tools → Upload Speed → 115200
- Tools → CPU Frequency → 240MHz (WiFi/BT)
- Tools → Flash Size → 8MB

**Step 7: Select Port**

- Tools → Port → Select your device
- **ESP32dev**: Usually COM3 (Windows), /dev/ttyUSB0 (Linux), /dev/cu.SLAB_USBtoUART (macOS)
- **Feather**: Usually COM4 (Windows), /dev/ttyACM0 (Linux), /dev/cu.usbmodem\* (macOS)

**Step 8: Upload**

1. Click Upload button (→)
2. Wait for compilation and upload
3. Monitor progress in output window

**Step 9: Open Serial Monitor**

1. Tools → Serial Monitor
2. Set baud rate to **115200**
3. Set line ending to **Newline**

### Method 3: Pre-Built Firmware

**Easiest method - no compilation required!**

**Step 1: Download Firmware**

Visit [latest release](https://github.com/arunkumar-mourougappane/esp32-wifi-utility/releases/latest) and download:

- `esp32-wifi-utility-esp32dev-v4.2.0.bin` - For ESP32 Development Board
- `esp32-wifi-utility-feather-s3-tft-v4.2.0.bin` - For Feather ESP32-S3 TFT
- `esp32-wifi-utility-feather-s3-reversetft-v4.2.0.bin` - For Feather Reverse TFT

**Step 2: Install esptool**

```bash
# Using pip
pip install esptool

# Verify installation
esptool.py version
```

**Step 3: Flash Firmware**

**For ESP32 Development Board:**

```bash
esptool.py --port /dev/ttyUSB0 write_flash 0x10000 esp32-wifi-utility-esp32dev-v4.2.0.bin
```

**For Feather ESP32-S3:**

```bash
esptool.py --port /dev/ttyACM0 write_flash 0x10000 esp32-wifi-utility-feather-s3-tft-v4.2.0.bin
```

**Windows Example:**

```cmd
esptool.py --port COM3 write_flash 0x10000 esp32-wifi-utility-esp32dev-v4.2.0.bin
```

## Post-Installation Setup

### First Boot Verification

After successful upload:

1. **LED Status**:

   - ESP32dev: Slow pulse (blue LED)
   - Feather: Breathing color effect (NeoPixel)

2. **Serial Output**:

   ```text
   ESP32 WiFi Utility v4.2.0
   ==========================================
        ESP32 WiFi Scanner & AP
   ==========================================
   🔍 Initializing system...
   ✓ Configuration system ready
   ✓ WiFi hardware initialized
   ℹ️ No saved configuration found - starting in IDLE mode

   🟡 Device in IDLE mode - Ready for commands
   Type 'help' for available commands

   🟡 ESP32>
   ```

3. **Test Basic Command**:
   ```bash
   > help
   ```
   Should display command list.

### Initial Configuration

**Quick Test Workflow:**

```bash
# 1. Check system status
> status

# 2. Enter station mode
> mode station

# 3. Scan for WiFi networks
> scan now

# 4. Connect to your WiFi (replace with your credentials)
> connect "YourWiFiName" "YourPassword"

# 5. Save configuration for auto-connect on boot
> station config "YourWiFiName" "YourPassword" auto

# 6. Start web interface
> webserver start

# 7. Access web UI at displayed URL
```

### Setting Up Access Point

```bash
# Create custom AP
> ap config "MyESP32Hotspot" "SecurePass123" 6 auto

# Device will now start AP automatically on boot
# SSID: MyESP32Hotspot
# Password: SecurePass123
# Channel: 6
```

## Build Configuration

### Compile Flags

All environments use these optimizations:

```ini
build_flags =
    -DUSE_WEBSERVER=1          # Enable web interface
    -DVERSION="4.2.0"          # Firmware version
    -Os                        # Optimize for size
    -ffunction-sections        # Separate functions
    -fdata-sections           # Separate data
    -Wl,--gc-sections         # Remove unused sections
    -DCORE_DEBUG_LEVEL=0      # Disable debug output
```

**Additional for Feather Boards:**

```ini
    -DUSE_NEOPIXEL=1          # Enable RGB LED support
    -DARDUINO_USB_MODE=1      # Native USB support
```

### Dependencies

Automatically installed by PlatformIO:

- **QRCode** (v0.0.1) - QR code generation for AP sharing
- **Adafruit NeoPixel** (v1.12.0+) - RGB LED control (Feather only)
- **AsyncUDP** - Built into ESP32 framework

### Memory Usage

**ESP32 Development Board:**

- Flash: ~86.7% (optimized build)
- RAM: ~16.5% at startup
- Free Heap: ~275KB typical

**Feather ESP32-S3:**

- Flash: ~75.1% (with NeoPixel support)
- RAM: ~16.1% at startup
- Free Heap: ~265KB typical
- PSRAM: 8MB available

## Troubleshooting Installation

### Build Errors

**Error: "Platform 'espressif32' not found"**

```bash
# Update PlatformIO platforms
pio pkg update

# Install ESP32 platform
pio platform install espressif32
```

**Error: Library dependencies not found**

```bash
# Clean build directory
pio run -t clean

# Reinstall libraries
pio lib install
```

**Error: "Multiple definition" errors**

- Ensure all `.cpp` files are in `src/` directory
- Check for duplicate function definitions
- Clean and rebuild: `pio run -t clean && pio run`

### Upload Errors

**Error: "Failed to connect"**

**ESP32dev Solutions:**

1. Hold BOOT button during upload
2. Release after "Connecting..." appears
3. Try different USB port
4. Check USB cable supports data transfer

**Feather ESP32-S3 Solutions:**

1. Double-tap reset button for bootloader mode
2. LED should show bootloader pattern
3. Try USB 2.0 port instead of 3.0
4. Ensure USB-C cable is data-capable

**Error: "Permission denied" (Linux)**

```bash
# Add user to dialout group
sudo usermod -a -G dialout $USER

# Logout and login for changes to take effect
# Or grant temporary permissions
sudo chmod 666 /dev/ttyUSB0  # or /dev/ttyACM0 for Feather
```

**Error: Port not found**

```bash
# List available ports
pio device list

# Specify port manually
pio run -e esp32dev --upload-port /dev/ttyUSB0 -t upload
```

### Serial Monitor Issues

**Garbled Output:**

- Verify baud rate is 115200
- Check line ending is set to "Newline" (NL)
- Press reset button on board
- Try closing other serial programs

**No Output:**

- Ensure correct port selected
- Check USB connection stable
- Verify drivers installed
- Try different terminal program (PuTTY, screen, minicom)

**Monitor Commands:**

```bash
# Linux/macOS screen
screen /dev/ttyUSB0 115200

# Linux/macOS minicom
minicom -D /dev/ttyUSB0 -b 115200

# Windows PuTTY
# Set Serial, COM3, 115200 baud
```

### Driver Issues

**Windows CP2102 Driver:**

1. Download from [Silicon Labs](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)
2. Run installer as administrator
3. Restart computer
4. Check Device Manager for "Silicon Labs CP210x USB to UART Bridge"

**macOS CP2102 Driver:**

1. Download from Silicon Labs
2. Install .dmg package
3. **Important**: System Preferences → Security & Privacy → Allow
4. Reboot may be required
5. Check: `ls /dev/cu.*` should show device

**Linux (Usually No Driver Needed):**

```bash
# Check if device detected
dmesg | grep tty

# Should show:
# usb 1-1: cp210x converter now attached to ttyUSB0
```

## Updating Firmware

### Over USB

```bash
# Same as initial installation
pio run -e esp32dev -t upload
```

### Future: OTA Updates

OTA (Over-The-Air) updates planned for future releases.

## Verification

### Build Verification

All tests should pass:

```bash
# Run automated tests
pio test -e test                    # ESP32dev tests
pio test -e test_feather           # Feather tests

# Build all environments
./run_tests_build_only.sh
```

### Feature Verification

Test all major features:

- ✅ Serial commands respond
- ✅ WiFi scanning works
- ✅ AP mode creates network
- ✅ Station mode connects
- ✅ Web server launches
- ✅ Configuration persistence
- ✅ LED status indication

## Next Steps

After successful installation:

1. **[Quick Start Guide](Quick-Start-Guide)** - Learn basic operations
2. **[Configuration Persistence](Configuration-Persistence)** - Save settings
3. **[Web Configuration Interface](Web-Configuration-Interface)** - Browser management
4. **[Command Reference](Command-Reference)** - Complete command list

---

[← Back to Home](Home) | [Next: Command Reference →](Command-Reference)
