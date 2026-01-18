# Security Guide

The ESP32 WiFi Utility supports comprehensive security configuration for both AP and Station modes.

## Access Point Security

When acting as a hotspot (AP Mode), you can choose:

1. **Open**: No password. ⚠️ Insecure. Use only for testing/guest networks.
2. **WPA2-PSK** (Default): Industry standard. AES encryption. Recommended.
3. **WPA3-PSK**: Latest standard. Highest security. Requires compatible hardware (S2/S3/C3/C6).
4. **Mixed**: Supports both WPA2 and WPA3 clients.

### Configuration

```bash
# WPA2 (Recommended)
mode ap MyNetwork MyPassword wpa2

# WPA3 (Max Security)
mode ap MyNetwork MyPassword wpa3

# Open (No Password)
mode ap MyNetwork "" open
```

## Station Security Preferences

When connecting to networks (Station Mode), you can enforce security policies:

| Preference   | Description                                     |
|:-------------|:------------------------------------------------|
| `auto`       | Accept any security (Default).                  |
| `wpa3prefer` | Prefer WPA3, fallback to WPA2. Reject Open/WEP. |
| `wpa3only`   | Require WPA3. Reject everything else.           |
| `wpa2min`    | Require at least WPA2. Reject Open/WEP.         |
| `wpa2only`   | Require exactly WPA2.                           |

### Configuration

```bash
# Prefer WPA3
connect HomeNetwork MyPassword wpa3prefer

# Enforce Minimum Security (Reject Open/WEP)
connect CorpNetwork MyPassword wpa2min

# Save Preference
station save SecureNet MyPassword wpa2min yes
```

## Hardware Compatibility

- **ESP32 Classic**: Limited WPA3 support (use WPA2 or Mixed).
- **ESP32-S2/S3/C3/C6**: Full WPA3 support.

## Best Practices

1. **Avoid Open Networks**: Always use at least WPA2.
2. **Use Strong Passwords**: 8-63 characters.
3. **Enforce Station Security**: Use `wpa2min` to prevent connecting to "Evil Twin" open networks.
4. **Clear Configs**: `ap clear` and `station clear` before disposing of the device.
