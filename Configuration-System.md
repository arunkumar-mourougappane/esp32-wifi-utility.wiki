# Configuration Persistence System

The persistent configuration system ensures your settings survive power cycles and resets.

## System Architecture

Two independent configuration systems exist:

1. **AP Configuration** (`ap_config`): Highest priority.
2. **Station Configuration** (`sta_config`): Secondary priority.

### Boot Priority

1. **Check AP Config**: If auto-start is YES -> **Start AP**.
2. **Check Station Config**: If auto-connect is YES -> **Connect to WiFi**.
3. **Default**: If neither, start in **IDLE** mode.

## Commands

### AP Configuration

| Command                                        | Description              |
|:-----------------------------------------------|:-------------------------|
| `ap save`                                      | Save current AP settings |
| `ap save <ssid> <pass> [ch] [security] [auto]` | Save custom AP settings  |
| `ap load`                                      | Load saved AP settings   |
| `ap show`                                      | Display saved settings   |
| `ap clear`                                     | Clear saved settings     |

### Station Configuration

| Command                                        | Description                              |
|:-----------------------------------------------|:-----------------------------------------|
| `station save`                                 | Save current connection                  |
| `station save <ssid> <pass> [security] [auto]` | Save custom connection                   |
| `station load`                                 | Load saved connection                    |
| `station show`                                 | Display saved settings (password masked) |
| `station clear`                                | Clear saved settings                     |

## Examples

**Auto-connect to Home WiFi:**

```bash
ap clear
station save HomeWiFi MyPassword yes
reset
```

**Always start as Guest AP:**

```bash
station clear
ap save GuestAP GuestPass 6 wpa2 yes
reset
```

## Security

- **AP Passwords**: Visible via `ap show` (as you are the host).
- **Station Passwords**: Masked via `station show` (to protect upstream credentials).
- **Storage**: ESP32 NVS (Preferences).
