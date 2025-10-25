# Configuration Persistence

**NEW in v4.2.0**: Save Access Point and Station configurations that survive reboots and power cycles.

## Overview

The ESP32 WiFi Utility now features a comprehensive NVS (Non-Volatile Storage) based configuration system that allows you to:

- Save Access Point settings with automatic startup
- Save Station (WiFi client) settings with automatic connection
- Use base64 password encoding for enhanced security
- Persist configurations across reboots and power cycles
- Manage settings via serial commands or web interface

## Access Point Configuration

### Saving AP Configuration

Configure your ESP32 to automatically start as an Access Point on boot:

```bash
# Save AP config with auto-start enabled
> ap config "CoffeeShop-WiFi" "SecureGuest2024" 6 auto

# Configuration saved with the following settings:
# SSID: CoffeeShop-WiFi
# Password: SecureGuest2024 (base64 encoded in storage)
# Channel: 6
# Auto-start: enabled
```

### AP Configuration Commands

| Command                                        | Description                    |
| ---------------------------------------------- | ------------------------------ |
| `ap config "SSID" "password" [channel] [auto]` | Save AP configuration          |
| `ap config load`                               | Display saved AP configuration |
| `ap config clear`                              | Clear saved AP configuration   |
| `ap start`                                     | Start AP with saved settings   |

### Configuration Parameters

- **SSID**: Network name (1-32 characters)
- **Password**: WPA2 password (8-63 characters, automatically base64 encoded)
- **Channel**: WiFi channel 1-13 (optional, default: 6)
- **Auto-start**: Add `auto` flag to enable automatic AP mode on boot

### Examples

```bash
# Save with all options
> ap config "MyHotspot" "SecurePass123" 11 auto

# Save with default channel, no auto-start
> ap config "TestAP" "Password123"

# Load current configuration (passwords are always masked)
> ap config load
✓ AP Configuration:
  SSID: MyHotspot
  Password: ••••••••••••
  Channel: 11
  Auto-start: enabled

# Clear saved configuration
> ap config clear
✓ AP configuration cleared
```

## Station Configuration

### Saving Station Configuration

Configure your ESP32 to automatically connect to a WiFi network on boot:

```bash
# Save station config with auto-connect enabled
> station config "HomeWiFi-5G" "MyHomePassword123" auto

# Configuration saved:
# Target Network: HomeWiFi-5G
# Password: MyHomePassword123 (base64 encoded in storage)
# Auto-connect: enabled
```

### Station Configuration Commands

| Command                                   | Description                         |
| ----------------------------------------- | ----------------------------------- |
| `station config "SSID" "password" [auto]` | Save station configuration          |
| `station config load`                     | Display saved station configuration |
| `station config clear`                    | Clear saved station configuration   |
| `station connect`                         | Connect using saved settings        |

### Configuration Parameters

- **SSID**: Target network name
- **Password**: Network password (automatically base64 encoded)
- **Auto-connect**: Add `auto` flag to enable automatic connection on boot

### Examples

```bash
# Save with auto-connect
> station config "OfficeNetwork" "WorkPassword123" auto

# Save without auto-connect
> station config "GuestWiFi" "GuestPass"

# Load configuration (password masked for security)
> station config load
✓ Station Configuration:
  SSID: OfficeNetwork
  Password: ••••••••••••••••
  Auto-connect: enabled

# Connect using saved settings
> station connect
🔄 Connecting to saved network: OfficeNetwork
✓ Connected successfully
```

## Boot Configuration Priority

The system follows this priority order during startup:

### 1. AP Configuration Check (Priority 1)

- If saved AP config exists AND auto-start is enabled
- **Action**: Start in Access Point mode
- **Result**: Creates WiFi hotspot using saved settings

### 2. Station Configuration Check (Priority 2)

- If no AP auto-start configured
- If saved Station config exists AND auto-connect is enabled
- **Action**: Connect to saved WiFi network
- **Result**: Joins existing network as a client

### 3. Default Mode (Priority 3)

- No saved configurations OR auto flags disabled
- **Action**: Start in IDLE mode
- **Result**: Manual configuration required

### Priority Examples

```bash
# Scenario 1: Both configurations saved, both auto-enabled
> ap config "MyAP" "APPass" auto
> station config "MyWiFi" "WiFiPass" auto
# Result: AP mode takes priority, creates MyAP hotspot

# Scenario 2: Only station auto-enabled
> ap config "MyAP" "APPass"        # no auto flag
> station config "MyWiFi" "WiFiPass" auto
# Result: Connects to MyWiFi network

# Scenario 3: No auto flags
> ap config "MyAP" "APPass"
> station config "MyWiFi" "WiFiPass"
# Result: IDLE mode, manual commands needed
```

## Base64 Password Security

### Security Implementation

All passwords are automatically encoded using base64 before NVS storage:

**Security Features:**

- Passwords converted to base64 before storage
- Never stored as plain text in NVS
- Only decoded when needed for WiFi operations
- Always displayed as masked (••••••••) in output
- Web interface never transmits passwords in plain text

**Security Benefits:**

- Not readable strings in flash memory dumps
- Enhanced privacy in configuration interfaces
- Secure transmission in web forms
- Memory protection for stored credentials

### Technical Details

```cpp
// Automatic encoding before storage
String encodedPassword = base64Encode(userPassword);
preferences.putString("ap_pass", encodedPassword);

// Automatic decoding only when needed
String savedEncoded = preferences.getString("ap_pass");
String actualPassword = base64Decode(savedEncoded);
WiFi.softAP(ssid, actualPassword);  // Use decoded password
```

## Web Configuration Interface

### Configuration Management Page

Access the comprehensive configuration interface at: **http://[device-ip]/config**

**Access Point Section:**

- SSID input field (1-32 characters)
- Password input field (8-63 characters, masked)
- Channel selector (1-13)
- Auto-start toggle switch
- Save/Clear configuration buttons

**Station Section:**

- SSID input field for target network
- Password input field (masked for security)
- Auto-connect toggle switch
- Save/Clear configuration buttons

**Instant Mode Switching:**

- Toggle between AP and Station modes without reboot
- Uses saved configurations automatically
- 2-second operation vs 10+ second reboot time

### Web Interface Features

- **Responsive Design**: Works on desktop and mobile devices
- **Real-time Status**: Shows current configuration state
- **Error Handling**: Validates inputs and provides feedback
- **Security**: Password fields are masked, never transmitted in plain text

## Migration from Previous Versions

### Upgrading to v4.2.0

**From v4.1.0 and earlier:**

- All existing commands continue to work unchanged
- New configuration persistence is optional - use if desired
- No breaking changes to existing functionality
- Enhanced stability with simplified architecture

**Benefits of Upgrading:**

- ✅ Configuration persistence eliminates manual setup after power cycles
- ✅ Instant mode switching without reboots
- ✅ Enhanced security with base64 password encoding
- ✅ Improved web interface with mobile responsiveness
- ✅ Better stability with simplified loop-based architecture

### Backward Compatibility

- All v4.1.0 serial commands work identically
- Web interface URLs remain the same (plus new /config page)
- No configuration file format changes required
- Existing workflows continue unchanged

## Troubleshooting

### Common Issues

**Configuration not persisting:**

- Verify `auto` flag is included when saving
- Check available NVS storage with `status` command
- Clear old configurations if storage is full

**Device not auto-connecting:**

- Confirm auto-connect is enabled: `station config load`
- Verify WiFi network is available and in range
- Check password accuracy (clear and re-save if needed)

**Base64 encoding issues:**

- Passwords are automatically encoded - no manual encoding needed
- Use only printable ASCII characters in passwords
- Avoid very long passwords (keep under 60 characters)

### Storage Management

**Check NVS Usage:**

```bash
> status
NVS Usage: 2.1KB used, 97.9KB free (2.1%)
Configurations: AP=saved, Station=saved
```

**Clear All Configurations:**

```bash
> ap config clear
> station config clear
✓ All configurations cleared
```

## API Reference

### NVS Storage Functions

```cpp
// AP Configuration
bool saveAPConfig(const APConfig& config);
bool loadAPConfig(APConfig& config);
bool clearAPConfig();
bool hasAPConfig();

// Station Configuration
bool saveStationConfig(const StationConfig& config);
bool loadStationConfig(StationConfig& config);
bool clearStationConfig();
bool hasStationConfig();

// Boot Configuration Management
void handleBootConfiguration();  // Called during startup
WiFiMode determineBootMode();    // Returns preferred mode
```

### Configuration Structures

```cpp
struct APConfig {
    char ssid[33];        // Network name (1-32 chars)
    char password[64];    // Password (base64 encoded)
    uint8_t channel;      // Channel 1-13
    bool autoStart;       // Auto-start on boot
};

struct StationConfig {
    char ssid[33];        // Target network name
    char password[64];    // Network password (base64 encoded)
    bool autoConnect;     // Auto-connect on boot
};
```

---

[← Back to Home](Home) | [Next: Web Configuration Interface →](Web-Configuration-Interface)
