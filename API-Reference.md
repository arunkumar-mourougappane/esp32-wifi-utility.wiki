# API Reference

Complete programming interface documentation for ESP32 WiFi Utility v4.2.0.

## Table of Contents

- [WiFi Manager](#wifi-manager)
- [Web Server](#web-server)
- [Configuration System](#configuration-system)
- [Channel Analysis](#channel-analysis)
- [Latency Testing](#latency-testing)
- [iPerf Integration](#iperf-integration)
- [Performance Monitoring](#performance-monitoring)
- [Error Handling](#error-handling)
- [Logging System](#logging-system)
- [LED Controller](#led-controller)

---

## WiFi Manager

Core WiFi functionality for network management.

### Initialization

```cpp
void initializeWiFi();
```

Initializes WiFi subsystem and loads configuration from NVS.

**Returns:** void

**Example:**

```cpp
void setup() {
    Serial.begin(115200);
    initializeWiFi();
}
```

### Mode Management

```cpp
void startStationMode();
```

Switches ESP32 to Station (client) mode.

**Parameters:** None
**Returns:** void

---

```cpp
void startAccessPoint();
```

Starts Access Point with settings from NVS configuration.

**Parameters:** None
**Returns:** void

---

```cpp
void startAccessPoint(const String& ssid, const String& password);
```

Starts Access Point with custom credentials.

**Parameters:**

- `ssid` - Network name (1-32 characters)
- `password` - Network password (8-63 characters, or empty for open)

**Returns:** void

**Example:**

```cpp
startAccessPoint("ESP32-Hotspot", "password123");
```

---

```cpp
void stopWiFi();
```

Completely disables WiFi radio.

**Parameters:** None
**Returns:** void

---

```cpp
void setIdleMode();
```

Sets WiFi to idle state (radio on, not connected).

**Parameters:** None
**Returns:** void

### Network Connection

```cpp
void connectToNetwork(String ssid, String password);
```

Connects to WiFi network in Station mode.

**Parameters:**

- `ssid` - Target network name
- `password` - Network password (empty for open networks)

**Returns:** void

**Example:**

```cpp
connectToNetwork("HomeWiFi", "mypassword");
```

---

```cpp
void disconnectFromNetwork();
```

Disconnects from current WiFi network.

**Parameters:** None
**Returns:** void

### Scanning

```cpp
void performWiFiScan();
```

Scans for available WiFi networks and displays results.

**Parameters:** None
**Returns:** void

**Output:** Displays scan results to Serial

---

```cpp
void showNetworkDetails(int networkId);
```

Shows detailed information about a specific scanned network.

**Parameters:**

- `networkId` - Network index from scan results (1-based)

**Returns:** void

**Example:**

```cpp
performWiFiScan();
showNetworkDetails(1);  // Show details for first network
```

### QR Code Generation

```cpp
void generateAPQRCode(const String& ssid, const String& password,
                      const String& security = "WPA");
```

Generates QR code for AP connection (displayed on Serial).

**Parameters:**

- `ssid` - Access Point SSID
- `password` - Access Point password
- `security` - Security type: "WPA", "WEP", or "nopass" (default: "WPA")

**Returns:** void

**Example:**

```cpp
generateAPQRCode("ESP32-AP", "password123", "WPA");
```

### Global State Variables

```cpp
extern WiFiMode currentMode;        // Current WiFi mode
extern bool scanningEnabled;        // Continuous scanning state
extern unsigned long lastScan;      // Last scan timestamp
extern String currentAPSSID;        // Current AP SSID
extern String currentAPPassword;    // Current AP password
extern uint8_t currentAPChannel;    // Current AP channel
```

---

## Web Server

HTTP server for web-based configuration interface.

### Initialization & Control

```cpp
void initializeWebServer();
```

Initializes web server subsystem.

**Parameters:** None
**Returns:** void

---

```cpp
bool startWebServer();
```

Starts web server on port 80.

**Parameters:** None
**Returns:** `true` if started successfully, `false` otherwise

**Example:**

```cpp
if (startWebServer()) {
    Serial.println("Web server running");
    Serial.println(getWebServerURL());
}
```

---

```cpp
void stopWebServer();
```

Stops web server and frees resources.

**Parameters:** None
**Returns:** void

---

```cpp
void handleWebServerRequests();
```

Processes incoming HTTP requests. Call in `loop()`.

**Parameters:** None
**Returns:** void

**Example:**

```cpp
void loop() {
    if (webServerEnabled) {
        handleWebServerRequests();
    }
}
```

---

```cpp
void monitorWebServerState();
```

Auto-restarts web server based on WiFi state.

**Parameters:** None
**Returns:** void

### Status Functions

```cpp
bool isWebServerRunning();
```

Checks if web server is active.

**Parameters:** None
**Returns:** `true` if running, `false` otherwise

---

```cpp
String getWebServerURL();
```

Gets full URL of web interface.

**Parameters:** None
**Returns:** URL string (e.g., "http://192.168.1.100")

**Example:**

```cpp
if (isWebServerRunning()) {
    Serial.println("Access web interface at: " + getWebServerURL());
}
```

### Global Variables

```cpp
extern WebServer* webServer;        // Web server instance
extern bool webServerEnabled;       // Web server state
```

---

## Configuration System

NVS-based configuration persistence.

### AP Configuration

```cpp
void initializeAPConfig();
```

Initializes AP configuration from NVS.

**Parameters:** None
**Returns:** void

---

```cpp
bool loadAPConfig();
```

Loads AP configuration from NVS.

**Parameters:** None
**Returns:** `true` if config loaded, `false` if using defaults

---

```cpp
bool saveAPConfig(const String& ssid, const String& password,
                  uint8_t channel);
```

Saves AP configuration to NVS.

**Parameters:**

- `ssid` - Access Point SSID (1-32 chars)
- `password` - Password (8-63 chars, or empty for open)
- `channel` - WiFi channel (1-13)

**Returns:** `true` on success, `false` on failure

**Example:**

```cpp
if (saveAPConfig("MyESP32", "securepass", 6)) {
    Serial.println("AP config saved");
}
```

---

```cpp
void clearAPConfig();
```

Clears AP configuration from NVS (resets to defaults).

**Parameters:** None
**Returns:** void

---

```cpp
void printAPConfig();
```

Displays current AP configuration to Serial.

**Parameters:** None
**Returns:** void

### Station Configuration

```cpp
void initializeStationConfig();
```

Initializes Station configuration from NVS.

**Parameters:** None
**Returns:** void

---

```cpp
bool loadStationConfig();
```

Loads Station configuration from NVS.

**Parameters:** None
**Returns:** `true` if config exists, `false` otherwise

---

```cpp
bool saveStationConfig(const String& ssid, const String& password);
```

Saves Station credentials to NVS with base64 encoding.

**Parameters:**

- `ssid` - Network SSID
- `password` - Network password

**Returns:** `true` on success, `false` on failure

**Example:**

```cpp
saveStationConfig("HomeWiFi", "mypassword");
// Password automatically base64 encoded
```

---

```cpp
void clearStationConfig();
```

Clears Station configuration from NVS.

**Parameters:** None
**Returns:** void

---

```cpp
void printStationConfig();
```

Displays current Station configuration (password masked).

**Parameters:** None
**Returns:** void

---

```cpp
bool hasStationConfig();
```

Checks if Station configuration exists.

**Parameters:** None
**Returns:** `true` if configured, `false` otherwise

**Example:**

```cpp
if (hasStationConfig()) {
    Serial.println("Auto-connecting to saved network...");
    // Station config loaded automatically during init
}
```

---

## Channel Analysis

WiFi spectrum analysis and channel recommendation.

### Channel Scanning

```cpp
void performChannelScan();
```

Performs quick channel scan (congestion only).

**Parameters:** None
**Returns:** void

**Output:** Displays channel congestion to Serial

---

```cpp
void performDetailedChannelScan();
```

Performs comprehensive channel analysis with recommendations.

**Parameters:** None
**Returns:** void

**Output:** Displays detailed analysis and AI recommendations

**Example:**

```cpp
performDetailedChannelScan();
// Shows:
// - Per-channel network count
// - Signal strengths
// - Congestion levels
// - Interference analysis
// - Best channel recommendations
```

---

```cpp
void recommendBestChannel();
```

Analyzes channels and recommends optimal choice.

**Parameters:** None
**Returns:** void

**Output:** Prints recommendations to Serial

---

## Latency Testing

Network latency measurement and quality assessment.

### Test Functions

```cpp
void performLatencyTest(const String& host);
```

Performs TCP latency test to specified host.

**Parameters:**

- `host` - Target hostname or IP address

**Returns:** void

**Output:** Displays test results including min/avg/max latency, jitter, packet loss

**Example:**

```cpp
performLatencyTest("google.com");
performLatencyTest("192.168.1.1");
```

---

```cpp
void startContinuousLatencyMonitoring(const String& host);
```

Starts continuous latency monitoring.

**Parameters:**

- `host` - Target hostname or IP

**Returns:** void

**Usage:** Tests every 10 seconds, press any key to stop

---

```cpp
void generateLatencyReport();
```

Generates summary report of recent latency tests.

**Parameters:** None
**Returns:** void

**Output:** Historical statistics and trends

---

## iPerf Integration

Network throughput testing using iPerf3 protocol.

### Server Mode

```cpp
void startIperfServer(uint16_t port = 5201);
```

Starts iPerf server on specified port.

**Parameters:**

- `port` - Listen port (default: 5201)

**Returns:** void

**Example:**

```cpp
startIperfServer(5201);
// Listen for incoming iPerf tests
// Clients connect: iperf3 -c <esp32-ip> -t 30
```

### Client Mode

```cpp
void startIperfClient(const String& server, uint16_t port = 5201,
                      uint8_t duration = 30);
```

Starts iPerf client test to server.

**Parameters:**

- `server` - Server hostname or IP
- `port` - Server port (default: 5201)
- `duration` - Test duration in seconds (default: 30)

**Returns:** void

**Example:**

```cpp
startIperfClient("192.168.1.100", 5201, 30);
// Run 30-second throughput test
```

### Control Functions

```cpp
void stopIperf();
```

Stops current iPerf test.

**Parameters:** None
**Returns:** void

---

```cpp
void getIperfStatus();
```

Displays current iPerf test status.

**Parameters:** None
**Returns:** void

**Output:** Test state, elapsed time, current throughput

---

## Performance Monitoring

System performance measurement and statistics.

### Monitoring Functions

```cpp
void startPerformanceMonitor(const String& operation);
```

Begins timing an operation.

**Parameters:**

- `operation` - Operation name for identification

**Returns:** void

**Example:**

```cpp
startPerformanceMonitor("NetworkScan");
performWiFiScan();
stopPerformanceMonitor("NetworkScan");
```

---

```cpp
void stopPerformanceMonitor(const String& operation);
```

Ends timing and records statistics.

**Parameters:**

- `operation` - Operation name (must match start)

**Returns:** void

---

```cpp
void printAllPerformanceStats();
```

Displays statistics for all monitored operations.

**Parameters:** None
**Returns:** void

**Output:** Min/avg/max times, call counts

---

```cpp
void resetPerformanceStats();
```

Clears all performance statistics.

**Parameters:** None
**Returns:** void

### Memory Monitoring

```cpp
void logMemoryStats(const String& tag);
```

Logs current memory usage.

**Parameters:**

- `tag` - Log tag for identification

**Returns:** void

**Output:** Free heap, largest block, fragmentation

**Example:**

```cpp
logMemoryStats("STARTUP");
// Later...
logMemoryStats("AFTER_SCAN");
```

---

## Error Handling

Structured error handling with Result<T> type.

### Result Type

```cpp
template<typename T>
class Result {
public:
    Result();                                      // Success
    Result(const T& value);                       // Success with value
    Result(ErrorCode code, const char* message);  // Error

    bool isSuccess() const;
    bool isError() const;
    operator bool() const;  // Implicit success check

    const T& getValue() const;
    ErrorCode getErrorCode() const;
    const char* getMessage() const;
};
```

**Usage:**

```cpp
Result<int> getValue() {
    if (error) {
        return {ErrorCode::INVALID_PARAMETER, "Parameter out of range"};
    }
    return 42;  // Success
}

auto result = getValue();
if (result) {
    int value = result.getValue();
} else {
    Serial.println(result.getMessage());
}
```

### Error Codes

```cpp
enum class ErrorCode {
    SUCCESS = 0,
    WIFI_NOT_INITIALIZED,
    WIFI_CONNECT_FAILED,
    WIFI_INVALID_SSID,
    CONFIG_SAVE_FAILED,
    CONFIG_LOAD_FAILED,
    INVALID_PARAMETER,
    NETWORK_TIMEOUT,
    // ... more codes
};
```

### Macros

```cpp
RETURN_IF_ERROR(expr)
```

Propagates error if expression fails.

**Example:**

```cpp
Result<void> doMultipleSteps() {
    RETURN_IF_ERROR(step1());
    RETURN_IF_ERROR(step2());
    return {};  // All succeeded
}
```

---

## Logging System

Configurable logging with multiple levels.

### Log Levels

```cpp
enum class LogLevel {
    TRACE,    // Most verbose
    DEBUG,
    INFO,
    WARN,
    ERROR,
    FATAL,    // Least verbose
    NONE      // Disable logging
};
```

### Configuration

```cpp
void setLogLevel(LogLevel level);
```

Sets global log level.

**Parameters:**

- `level` - Minimum level to display

**Example:**

```cpp
setLogLevel(LogLevel::DEBUG);  // Show DEBUG and above
```

---

```cpp
void setLogTimestamps(bool enabled);
```

Enables/disables timestamps in logs.

**Parameters:**

- `enabled` - `true` to show timestamps

**Example:**

```cpp
setLogTimestamps(true);
```

### Logging Macros

```cpp
LOG_TRACE(tag, format, ...)
LOG_DEBUG(tag, format, ...)
LOG_INFO(tag, format, ...)
LOG_WARN(tag, format, ...)
LOG_ERROR(tag, format, ...)
LOG_FATAL(tag, format, ...)
```

**Parameters:**

- `tag` - Log tag (usually module name)
- `format` - Printf-style format string
- `...` - Format arguments

**Example:**

```cpp
LOG_INFO(TAG_WIFI, "Connecting to %s", ssid);
LOG_ERROR(TAG_CONFIG, "Save failed: %d", errorCode);
LOG_DEBUG(TAG_PERF, "Scan took %lu ms", duration);
```

### Common Tags

```cpp
#define TAG_WIFI "WiFi"
#define TAG_WEB "Web"
#define TAG_CONFIG "Config"
#define TAG_CHANNEL "Channel"
#define TAG_LATENCY "Latency"
#define TAG_IPERF "iPerf"
#define TAG_PERF "Performance"
#define TAG_SYSTEM "System"
```

---

## LED Controller

NeoPixel RGB LED control for status indication.

### Initialization

```cpp
void initializeLED();
```

Initializes LED subsystem.

**Parameters:** None
**Returns:** void

### Color Control

```cpp
void setLEDColor(uint8_t r, uint8_t g, uint8_t b);
```

Sets LED to specific RGB color.

**Parameters:**

- `r` - Red intensity (0-255)
- `g` - Green intensity (0-255)
- `b` - Blue intensity (0-255)

**Returns:** void

**Example:**

```cpp
setLEDColor(255, 0, 0);    // Red
setLEDColor(0, 255, 0);    // Green
setLEDColor(0, 0, 255);    // Blue
setLEDColor(255, 255, 0);  // Yellow
```

---

```cpp
void setLEDOff();
```

Turns LED off.

**Parameters:** None
**Returns:** void

### Status Patterns

```cpp
void updateLEDStatus();
```

Updates LED based on system state. Call in `loop()`.

**Parameters:** None
**Returns:** void

**Behavior:**

- **Idle**: Cyan
- **Station Connecting**: Blinking Yellow
- **Station Connected**: Green
- **AP Mode**: Blue
- **Error**: Red

**Example:**

```cpp
void loop() {
    updateLEDStatus();
    // ... other loop code
}
```

---

## Complete Example

```cpp
#include <Arduino.h>
#include "wifi_manager.h"
#include "web_server.h"
#include "config.h"
#include "logging.h"
#include "led_controller.h"

void setup() {
    Serial.begin(115200);

    // Configure logging
    setLogLevel(LogLevel::INFO);
    setLogTimestamps(true);

    // Initialize subsystems
    initializeLED();
    initializeWiFi();
    initializeWebServer();

    // Load and apply configuration
    if (hasStationConfig()) {
        LOG_INFO(TAG_MAIN, "Using saved Station config");
        startStationMode();
    } else {
        LOG_INFO(TAG_MAIN, "Starting AP mode");
        startAccessPoint();
    }

    // Start web server
    if (startWebServer()) {
        LOG_INFO(TAG_MAIN, "Web interface: %s", getWebServerURL().c_str());
    }
}

void loop() {
    // Handle web requests
    if (webServerEnabled) {
        handleWebServerRequests();
    }

    // Update LED status
    updateLEDStatus();

    // Periodic tasks
    static unsigned long lastStats = 0;
    if (millis() - lastStats > 60000) {  // Every minute
        logMemoryStats(TAG_SYSTEM);
        printAllPerformanceStats();
        lastStats = millis();
    }
}
```

---

[← Back to Home](Home) | [Next: Development Guide →](Development-Guide)
