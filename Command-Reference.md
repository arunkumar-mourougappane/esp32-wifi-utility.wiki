# Command Reference

Complete reference for all serial commands in ESP32 WiFi Utility v4.2.0.

## Command Syntax

Commands are entered via serial terminal at 115200 baud. The prompt shows current device mode:

- `🟡 ESP32>` - IDLE mode
- `🔍 ESP32>` - Station mode
- `📡 ESP32>` - Access Point mode
- `🔴 ESP32>` - WiFi OFF mode

##Mode Management Commands

### `mode idle`

Set device to idle/standby mode.

**Syntax:**

```
mode idle
```

**Description:**

- Disables active WiFi functions
- Maintains WiFi hardware in ready state
- Low power consumption
- Default startup mode if no saved configuration

**Example:**

```bash
> mode idle
🟡 Device set to IDLE mode - Ready for commands
```

### `mode station`

Switch to station mode for WiFi scanning and connections.

**Syntax:**

```
mode station
```

**Description:**

- Enables WiFi client mode
- Allows network scanning
- Required for connecting to existing WiFi networks
- Device acts as WiFi client

**Example:**

```bash
> mode station
✓ Station mode activated - Ready to scan for networks
```

### `mode ap [ssid] [password]`

Start Access Point mode.

**Syntax:**

```
mode ap
mode ap "<ssid>" "<password>"
```

**Parameters:**

- `ssid`: Network name (1-32 characters, optional)
- `password`: WPA2 password (8-63 characters, optional)

**Description:**

- Creates WiFi hotspot
- Other devices can connect
- Displays QR code for easy mobile connection
- Uses saved configuration or defaults if parameters omitted

**Examples:**

```bash
# Use default or saved configuration
> mode ap
✓ Access Point mode activated
  SSID: ESP32-WiFiScanner
  Password: 123456789
  IP Address: 192.168.4.1

# Custom configuration
> mode ap "MyHotspot" "SecurePass123"
✓ Custom Access Point mode activated
  SSID: MyHotspot
  Password: SecurePass123
  IP Address: 192.168.4.1
```

### `mode off`

Disable WiFi completely.

**Syntax:**

```
mode off
```

**Description:**

- Turns off WiFi hardware
- Lowest power consumption
- LED turns off
- All connections terminated

**Example:**

```bash
> mode off
✓ WiFi disabled
```

## WiFi Scanning Commands

### `scan on`

Start automatic WiFi network scanning.

**Syntax:**

```
scan on
```

**Description:**

- Enables continuous scanning
- Updates every 5 seconds
- Available only in station mode
- Displays discovered networks automatically

**Example:**

```bash
> scan on
✓ WiFi scanning ENABLED
🔍 Scanning for networks...
```

### `scan off`

Stop automatic WiFi scanning.

**Syntax:**

```
scan off
```

**Description:**

- Disables continuous scanning
- Reduces power consumption
- Cached results still available

**Example:**

```bash
> scan off
✓ WiFi scanning DISABLED
```

### `scan now`

Perform immediate detailed network scan.

**Syntax:**

```
scan now
```

**Description:**

- One-time comprehensive scan
- Enhanced network analysis
- Signal quality assessment
- Channel congestion information
- Security evaluation

**Example:**

```bash
> scan now
🔍 === WiFi Network Scanner === 🔍
Scanning for available networks...
✅ Discovered 5 networks:

╔════╤═══════════════════════════╤══════╤════╤═══════════════════╤═════════╗
║ ID │         SSID              │ RSSI │ CH │    Encryption     │ Quality ║
╠════╪═══════════════════════════╪══════╪════╪═══════════════════╪═════════╣
║  1 │ HomeWiFi                  │  -42 │  6 │ 🔒 WPA2           │ 🟢  95% ║
║  2 │ OfficeNet                 │  -67 │ 11 │ 🔒 WPA2           │ 🟡  65% ║
╚════╧═══════════════════════════╧══════╧════╧═══════════════════╧═════════╝
```

### `scan info <id>`

Show detailed information for specific network.

**Syntax:**

```
scan info <id>
```

**Parameters:**

- `id`: Network ID from scan results (1, 2, 3, etc.)

**Description:**

- Comprehensive network analysis
- Signal strength evaluation
- Channel congestion details
- Security assessment
- Connection recommendations

**Example:**

```bash
> scan info 1
📡 === Detailed Network Information === 📡
┌─────────────────────────────────────────────────────────┐
│ 🏷️  Network Name: HomeWiFi                             │
│ 📶 Signal (RSSI): -42 dBm                              │
│ 📊 Signal Quality: 95% (Excellent) 🟢🟢🟢🟢              │
│ 📻 Channel:      6 (2.4GHz)                            │
│ 🔐 Security:     🔒 WPA2 Personal                      │
└─────────────────────────────────────────────────────────┘
```

## Network Connection Commands

### `connect "<ssid>" "<password>"`

Connect to WiFi network.

**Syntax:**

```
connect "<ssid>" "<password>"
```

**Parameters:**

- `ssid`: Network name (quotes required if contains spaces)
- `password`: Network password (quotes required if contains spaces)

**Description:**

- Connects to specified WiFi network
- Requires station mode
- Obtains IP address via DHCP
- Connection persists until disconnect or mode change

**Examples:**

```bash
# Simple network
> connect HomeWiFi MyPassword123
🔗 Connecting to 'HomeWiFi'...
✓ Connected to 'HomeWiFi'
  IP Address: 192.168.1.105

# Network with spaces in name
> connect "My Home Network" "My Complex Password!"
```

### `disconnect`

Disconnect from current WiFi network.

**Syntax:**

```
disconnect
```

**Description:**

- Terminates active connection
- Remains in station mode
- Can connect to different network without mode change

**Example:**

```bash
> disconnect
✓ Disconnected from 'HomeWiFi'
```

## Configuration Persistence Commands (NEW v4.2.0)

### `ap config "<ssid>" "<password>" [channel] [auto]`

Save Access Point configuration.

**Syntax:**

```
ap config "<ssid>" "<password>" [channel] [auto]
```

**Parameters:**

- `ssid`: Network name (1-32 characters)
- `password`: WPA2 password (8-63 characters, base64 encoded in storage)
- `channel`: WiFi channel 1-13 (optional, default: 1)
- `auto`: Enable auto-start on boot (optional keyword)

**Description:**

- Saves AP configuration to non-volatile storage
- Settings survive reboots and power cycles
- Password securely encoded in base64
- Auto-start enables automatic AP mode on boot

**Examples:**

```bash
# Save with auto-start
> ap config "MyHotspot" "SecurePass123" 6 auto
✓ AP configuration saved with auto-start enabled

# Save without auto-start
> ap config "TestAP" "Password123" 11
✓ AP configuration saved (auto-start disabled)

# Save with default channel
> ap config "SimpleAP" "Pass12345"
✓ AP configuration saved (channel: 1, auto-start disabled)
```

### `ap config load`

Display saved AP configuration.

**Syntax:**

```
ap config load
```

**Description:**

- Shows current saved AP settings
- Password displayed as asterisks for security
- Indicates if auto-start enabled

**Example:**

```bash
> ap config load
✓ AP Configuration:
  SSID: MyHotspot
  Password: ••••••••••••
  Channel: 6
  Auto-start: enabled
```

### `ap config clear`

Clear saved AP configuration.

**Syntax:**

```
ap config clear
```

**Description:**

- Removes stored AP configuration from NVS
- Does not affect currently running AP
- Device uses defaults on next boot

**Example:**

```bash
> ap config clear
✓ AP configuration cleared
```

### `station config "<ssid>" "<password>" [auto]`

Save Station configuration.

**Syntax:**

```
station config "<ssid>" "<password>" [auto]
```

**Parameters:**

- `ssid`: Target network name
- `password`: Network password (base64 encoded in storage)
- `auto`: Enable auto-connect on boot (optional keyword)

**Description:**

- Saves WiFi credentials to non-volatile storage
- Settings persist across reboots
- Password securely encoded in base64
- Auto-connect enables automatic connection on boot

**Examples:**

```bash
# Save with auto-connect
> station config "HomeWiFi" "MyPassword123" auto
✓ Station configuration saved with auto-connect enabled

# Save without auto-connect
> station config "OfficeNet" "WorkPass"
✓ Station configuration saved (auto-connect disabled)
```

### `station config load`

Display saved Station configuration.

**Syntax:**

```
station config load
```

**Description:**

- Shows saved WiFi credentials
- Password masked with asterisks
- Indicates if auto-connect enabled

**Example:**

```bash
> station config load
✓ Station Configuration:
  SSID: HomeWiFi
  Password: ••••••••••••••••
  Auto-connect: enabled
```

### `station config clear`

Clear saved Station configuration.

**Syntax:**

```
station config clear
```

**Description:**

- Removes stored credentials from NVS
- Does not disconnect if currently connected
- Device won't auto-connect on next boot

**Example:**

```bash
> station config clear
✓ Station configuration cleared
```

## Access Point Management Commands

### `ap info`

Show detailed Access Point information.

**Syntax:**

```
ap info
```

**Description:**

- Displays AP configuration details
- Shows connected client count
- Available only in AP mode

**Example:**

```bash
> ap info
📡 ACCESS POINT INFORMATION:
─────────────────────────────
SSID: ESP32-WiFiScanner
Password: 123456789
IP Address: 192.168.4.1
MAC Address: 24:6F:28:XX:XX:XX
Connected Clients: 2
Channel: 1
```

### `ap clients`

List all connected clients.

**Syntax:**

```
ap clients
```

**Description:**

- Shows all devices connected to AP
- Displays MAC addresses and signal strength
- Available only in AP mode

**Example:**

```bash
> ap clients
👥 CONNECTED CLIENTS:
─────────────────────
ID │ MAC Address       │ RSSI
───┼───────────────────┼──────
 1 │ AA:BB:CC:DD:EE:FF │  -45
 2 │ 11:22:33:44:55:66 │  -52

Total clients: 2
```

### `deauth <id|mac|all>`

Disconnect client(s) from Access Point.

**Syntax:**

```
deauth <id>
deauth <mac>
deauth all
```

**Parameters:**

- `id`: Client ID from `ap clients` list (1, 2, 3, etc.)
- `mac`: Client MAC address (with or without colons)
- `all`: Disconnect all clients

**Description:**

- Forces disconnection of specified client(s)
- Available only in AP mode
- Clients may attempt automatic reconnection

**Examples:**

```bash
# Disconnect by ID
> deauth 1
✓ Client disconnected: AA:BB:CC:DD:EE:FF

# Disconnect by MAC
> deauth AA:BB:CC:DD:EE:FF
✓ Client disconnected: AA:BB:CC:DD:EE:FF

# Disconnect all
> deauth all
⚠️  Deauthenticating all 2 connected clients...
✓ Successfully deauthenticated 2 out of 2 clients
```

### `qr`

Display QR code for AP connection.

**Syntax:**

```
qr
```

**Description:**

- Generates QR code for current AP
- Mobile devices can scan to connect automatically
- Available only in AP mode

**Example:**

```bash
> qr
═══════════════════════════════════════════════════════════
                    AP CONNECTION QR CODE
═══════════════════════════════════════════════════════════
Scan this QR code with your mobile device to connect:

██████████████  ██  ██  ██████████████
██          ██  ████    ██          ██
[... QR code pattern ...]

Network Information:
  SSID: ESP32-WiFiScanner
  Security: WPA
  Password: 123456789
```

## Web Server Commands

### `webserver start`

Launch web server interface.

**Syntax:**

```
webserver start
```

**Description:**

- Starts HTTP web server
- Available in both AP and Station modes
- Displays access URL
- Provides browser-based configuration and management

**Example:**

```bash
> webserver start
✓ Web server started successfully
Access the interface at: http://192.168.1.100
Configuration page: http://192.168.1.100/config
```

### `webserver stop`

Stop web server.

**Syntax:**

```
webserver stop
```

**Description:**

- Shuts down HTTP server
- Frees resources
- Web interface becomes inaccessible

**Example:**

```bash
> webserver stop
✓ Web server stopped
```

### `webserver status`

Check web server status.

**Syntax:**

```
webserver status
```

**Description:**

- Shows server state (running/stopped)
- Displays access URL if running
- Shows available pages

**Example:**

```bash
> webserver status
📡 Web Server Status: RUNNING
URL: http://192.168.1.100
Available pages:
  - / (Home)
  - /status (System Status)
  - /config (Configuration)
  - /scanner (Network Scanner)
  - /channels (Channel Analysis)
```

## Signal Strength Monitor Commands (NEW v4.2.1)

### `signal show`

Display real-time signal strength of connected network.

**Syntax:**

```
signal show
signal status
```

**Description:**

- Shows RSSI (dBm) of current connection
- Displays quality percentage and rating
- Visual signal strength meter
- Instant measurement (<100ms)

**Example:**

```bash
> signal show
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Signal Strength Information
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Network:  HomeWiFi [CONNECTED]
RSSI:     -65 dBm
Quality:  70% (Fair)
Signal:   [████████████████████████████░░░░░░░░░░░░]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Signal Quality Ratings:**

- **Excellent** (100%): -30 to -50 dBm
- **Good** (80-100%): -50 to -60 dBm
- **Fair** (60-80%): -60 to -70 dBm
- **Weak** (40-60%): -70 to -80 dBm
- **Very Weak** (<40%): Below -80 dBm

### `signal scan`

Scan and display signal strength of all nearby networks.

**Syntax:**

```
signal scan
```

**Description:**

- Performs WiFi scan (1-3 seconds)
- Shows up to 20 strongest networks
- Displays RSSI, quality, and visual meters
- Indicates connected network

**Example:**

```bash
> signal scan
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Nearby Networks Signal Strength
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

 1. HomeWiFi                      -65 dBm   70%  Fair [CONNECTED]
    [████████████████████████████░░░░░░░░░░░░]
 2. NeighborNetwork               -72 dBm   56%  Weak
    [██████████████████████░░░░░░░░░░░░░░░░░░]
 3. CoffeeShop_Guest              -80 dBm   40%  Very Weak
    [████████████████░░░░░░░░░░░░░░░░░░░░░░░░]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Found 3 networks
```

### `signal monitor`

Start continuous real-time signal monitoring.

**Syntax:**

```
signal monitor
signal monitor start
signal monitor stop
```

**Description:**

- Updates every 5 seconds
- Shows timestamp, RSSI, and quality
- Compact visual meter (10 bars)
- Press any key to stop

**Example:**

```bash
> signal monitor
Signal monitoring active. Press any key to stop.

[00:01:25] HomeWiFi: -65 dBm | 70% | Fair
          Signal: [███████░░░]
[00:01:30] HomeWiFi: -64 dBm | 72% | Fair
          Signal: [███████░░░]
[00:01:35] HomeWiFi: -66 dBm | 68% | Fair
          Signal: [███████░░░]

# Stop monitoring
> signal monitor stop
Monitoring stopped
```

**Use Cases:**

- **Troubleshooting**: Check if signal is adequate
- **Positioning**: Find optimal device/router placement
- **Site Survey**: Map signal coverage
- **Stability Testing**: Monitor for fluctuations

---

## Channel Analysis Commands (Advanced)

### `channel scan [quick|detailed]`

Analyze WiFi spectrum.

**Syntax:**

```
channel scan
channel scan quick
channel scan detailed
```

**Description:**

- **Default/Quick**: 5-second scan of all channels
- **Detailed**: 30-second comprehensive analysis
- Shows congestion levels
- Identifies interference

**Example:**

```bash
> channel scan
Scanning 2.4GHz spectrum...
Channel 1: 8 networks (Heavy congestion)
Channel 6: 12 networks (Severe congestion)
Channel 11: 5 networks (Moderate congestion)
Analysis complete in 5.2 seconds
```

### `channel recommend`

Get AI-powered channel recommendations.

**Syntax:**

```
channel recommend
```

**Description:**

- Analyzes spectrum data
- Provides optimal channel suggestions
- Includes reasoning and alternatives

**Example:**

```bash
> channel recommend
🧠 AI Channel Analysis Results:
Best Channel: 13 (Score: 9.2/10)
└─ Reason: Minimal interference, optimal signal propagation
Alternative: 1 (Score: 8.7/10)
└─ Reason: Low congestion, good compatibility
Avoid: 6 (Score: 3.1/10)
└─ Reason: Severe congestion (12 networks detected)
```

## System Commands

### `status`

Show comprehensive system status.

**Syntax:**

```
status
```

**Description:**

- Current WiFi mode
- Connection status
- IP addresses
- Free memory
- Configuration status

**Example:**

```bash
> status
📊 CURRENT STATUS:
──────────────────
WiFi Mode: 🔍 Station
Connection: Connected to 'HomeWiFi'
IP Address: 192.168.1.105
Signal Strength: -45 dBm (Excellent)
Free Heap: 275KB
Configurations: AP=saved, Station=saved
Web Server: Running at http://192.168.1.105
```

### `help`

Display all available commands.

**Syntax:**

```
help
```

**Description:**

- Shows complete command list
- Categorized by function
- Brief descriptions

### `clear`

Clear console screen.

**Syntax:**

```
clear
```

**Description:**

- Clears serial monitor output
- Redisplays header and prompt
- Useful for clean workspace

### `reset`

Restart device.

**Syntax:**

```
reset
```

**Description:**

- Graceful system restart
- Saved configurations preserved
- Device reboots and applies boot configuration

**Example:**

```bash
> reset
🔄 Restarting device...
[Device reboots]
ESP32 WiFi Utility v4.2.0
...
```

## Boot Behavior

### Configuration Priority

On startup, device checks in this order:

1. **Saved AP config with auto-start** → Starts AP mode
2. **Saved Station config with auto-connect** → Connects to WiFi
3. **No config or auto disabled** → IDLE mode

### Examples

**Scenario 1: Both configs with auto enabled**

```
AP auto-start takes priority
→ Device creates hotspot on boot
```

**Scenario 2: Only Station auto-connect**

```
No AP auto-start
→ Device connects to saved WiFi network
```

**Scenario 3: No auto flags**

```
Configurations saved but not auto
→ Device starts in IDLE mode
→ Manual commands required
```

---

[← Back to Home](Home) | [Next: WiFi Scanning & Analysis →](WiFi-Scanning-Analysis)
